# Fresh Results on Top of a Cache: the Watermark Pattern

> **Warning: not usable yet.** This pattern needs an insert-time column
> (`inserted_at`) that is calculated from `now64(3)` when a row is inserted,
> i.e. a materialized column. RawTree tables can't be given such a column right
> now, so the pattern can't be implemented today. A future update to this skill
> will expand on it. Until then, treat this file as a design sketch: don't
> recommend it, and use a plain `CACHE INTO` with an acceptable refresh interval instead.

A plain `CACHE INTO` result is stale by up to one refresh period. If the
consumer needs near-real-time numbers, cache the **aggregate state** together
with a **watermark** (the highest `inserted_at` included in it), then at read
time aggregate only the raw rows newer than the watermark and merge both.

## When to Apply

- A repeated aggregation over a large append-only table (events, logs, orders).
- Fresh results are needed, but a full scan per request is too expensive.
- The aggregate can be expressed with `-State` / `-Merge` functions (`sumState`,
  `countState`, `uniqState`, `quantileState`, ...). `avg` = `avgState`/`avgMerge`.

## Prerequisites

- The table has an **insert-time column** `inserted_at` (a `DateTime64(3)`
  assigned from `now64(3)` when the row is inserted, e.g. a `DEFAULT` /
  `MATERIALIZED` column). It must reflect **ingestion** time, not the event
  time — event timestamps can be late or backdated.
- Rows are never updated or deleted in place (append-only).

## Original query

```sql
SELECT
    product_id,
    toStartOfHour(timestamp) AS ts_bucket,
    sum(amount::Float64) AS total_amount
FROM analytics.events
WHERE ts_bucket <  toStartOfHour(toDateTime('2026-10-18'))
  AND ts_bucket >= toStartOfHour(toDateTime('2026-09-16'))
GROUP BY product_id, ts_bucket
ORDER BY total_amount DESC
LIMIT 100
```

Scans every row in the range on every execution.

## Optimized query

```sql
WITH
    -- 1. Cached: hourly aggregate STATES for the whole table + watermark.
    --    Refreshed in the background every 5 minutes.
    hourly_cache AS (
        SELECT
            toStartOfHour(timestamp) AS ts_bucket,
            product_id,
            sumState(amount::Float64) AS total_amount_state,
            -- Highest inserted_at covered by this refresh. Same value on every row.
            max(max(inserted_at)) OVER () AS max_watermark
        FROM analytics.events
        GROUP BY ts_bucket, product_id
        CACHE INTO analytics.cached_events_product_hourly_stats_watermarked EVERY 5 MINUTE
    ),
    -- 2. Real-time: only rows ingested after the cache's watermark (~ last 5 min of raw data).
    hourly_rt AS (
        SELECT
            toStartOfHour(timestamp) AS ts_bucket,
            product_id,
            sumState(amount::Float64) AS total_amount_state
        FROM analytics.events
        WHERE inserted_at > (SELECT any(max_watermark) FROM hourly_cache)
        GROUP BY ts_bucket, product_id
    ),
    -- 3. Combine both. Select columns explicitly: UNION ALL is positional, so
    --    don't leak the watermark column into the merge.
    merged AS (
        SELECT ts_bucket, product_id, total_amount_state FROM hourly_cache
        UNION ALL
        SELECT ts_bucket, product_id, total_amount_state FROM hourly_rt
    )
-- 4. Filter the requested range and finalize the states.
SELECT
    product_id,
    ts_bucket,
    sumMerge(total_amount_state) AS total_amount
FROM merged
WHERE ts_bucket <  toStartOfHour(toDateTime('2026-10-18'))
  AND ts_bucket >= toStartOfHour(toDateTime('2026-09-16'))
GROUP BY product_id, ts_bucket
ORDER BY total_amount DESC
LIMIT 100
```

Why it works:

- The cached query contains **no request-specific literals**, so every date
  range reuses the same view. The range filter is applied after the cache.
- Aggregate states from the cache and from the real-time slice are merged with
  `sumMerge`, giving the same totals as the original query.
- Rows with `inserted_at <= watermark` are in the cache; rows after it are read raw.
  Nothing is counted twice and nothing is missed (see gotchas for the exceptions).

## Adapting it

1. Keep the cache's `GROUP BY` at the **finest granularity any caller needs**
   (hourly here); coarser buckets (day) can be derived with `toStartOfDay(ts_bucket)` + `-Merge` on read.
2. Include in the cache every dimension used to filter or group on read.
   Filters on columns not in the cache's `GROUP BY` can't be applied afterwards.
3. Name state columns `<name>_state` so the final `-Merge` alias doesn't shadow the column it reads.
4. Optionally push a lower bound on `timestamp` into `hourly_rt` to prune raw
   reads further, if the table is ordered/partitioned by event time.
5. Bound refresh cost on very large tables by restricting the cached `SELECT`
   to a rolling window (`WHERE timestamp >= now() - INTERVAL 90 DAY`). Requests
   outside the window are then incomplete: say so in the query comment.

## Checklist

- [ ] `inserted_at` exists and is set at ingestion time.
- [ ] Cache stores `-State` columns plus a single watermark; no request-specific literals.
- [ ] Real-time branch filters `inserted_at > watermark` (strictly greater).
- [ ] The two `UNION ALL` branches list the same columns in the same order and types.
- [ ] Final query uses the matching `-Merge` functions and re-applies the requested filters.
- [ ] Refresh duration (`system.view_refreshes`) is well below the interval.
- [ ] Results compared with the original query on the same range (allow for rows ingested between the two runs).

## Gotchas

- **Refresh cost is unchanged.** Every refresh re-aggregates the whole table
  (or the rolling window). The pattern removes cost from the *read* path only.
- **The cache is read twice** (watermark subquery and the `UNION`). If a refresh
  completes between the two reads, the watermark and the states can come from
  different refreshes, causing a brief double count or gap. The window is tiny
  but not zero: don't use for billing-grade numbers without verifying.
- **In-flight inserts.** If `inserted_at` is assigned before the insert becomes
  visible, a batch can carry an `inserted_at` older than a refresh's watermark
  yet be invisible to that refresh. It is missed by both the cache and the
  real-time branch until the next refresh recomputes everything. Clock skew
  between servers has the same effect.
- **Empty cache or table**: `any(max_watermark)` over zero rows returns the
  type default (epoch), so the real-time branch scans the full table. Correct
  but slow; it recovers after the first non-empty refresh.
- **Deletes / updates / TTL**: rows removed after being cached stay in the
  cache until the next refresh; this pattern assumes append-only data.
- The first execution after the view is created or dropped waits for a full refresh.
- Changing the cached `SELECT` or schedule requires a new view name or `DROP VIEW`
  (`TABLE_ALREADY_EXISTS` otherwise).
- Not yet validated against a live cluster: run both queries on a real dataset
  and compare results and `statistics` (rows/bytes read) before relying on it.
