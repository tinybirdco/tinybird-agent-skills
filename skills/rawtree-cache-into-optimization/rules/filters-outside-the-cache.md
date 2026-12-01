# Keep Request Filters Outside the Cache

A cached `SELECT` is reused only when its text is identical. If a request
literal (tenant id, customer id, date range) sits inside the cached query,
every distinct value creates its own view. Cache the **general** aggregate at
the finest useful grain, and apply the request filters in the outer query.

## Before

```sql
WITH
    accurateCastOrNull(data.tenant_id, 'UInt64') AS tenant_id,
    accurateCastOrNull(type, 'String') AS type,
    toStartOfHour(toDateTime(ts)) AS ts_bucket
SELECT count() AS bucket_count
FROM events
WHERE (type = 'chat:message')
  AND (tenant_id = 4242)
  AND (ts_bucket >= '2026-11-01 00:00:00') AND (ts_bucket < '2026-11-08 00:00:00')
```

## After

```sql
WITH hourly_counts AS (
    SELECT
        accurateCastOrNull(type, 'String')            AS event_type,
        accurateCastOrNull(data.tenant_id, 'UInt64')   AS tenant_id,
        toStartOfHour(toDateTime(ts))                 AS ts_bucket,
        count()                                       AS bucket_count
    FROM events
    GROUP BY event_type, tenant_id, ts_bucket
    CACHE INTO default.events_hourly_by_type_tenant TTL 1 HOUR FROM LAST READ
)
SELECT sum(bucket_count) AS bucket_count
FROM hourly_counts
WHERE (event_type = 'chat:message')
  AND (tenant_id = 4242)
  AND (ts_bucket >= '2026-11-01 00:00:00')
  AND (ts_bucket <  '2026-11-08 00:00:00')
```

Notes:

- Define the casts and aliases **inside** the cached `SELECT`. Aliases defined in an outer `WITH` that reference table columns are not visible there.
- Don't alias an expression with the name of a column it reads (`... AS type`); use `event_type`.
- Re-aggregate in the outer query (`sum(bucket_count)`, not `count()`).
- No `EVERY`: with no schedule the view is computed once. Use that for closed
  history; add `EVERY` when the cached range includes the present.

## Measured example (large production events table: billions of rows, tens of GB)

| | Original query | `CACHE INTO` rewrite |
|---|---|---|
| Time | 20.4 s | first run 215 s (waits for the refresh), then **1.6 s** |
| Rows read | 247M | 37.3M (the whole cached table) |
| Bytes read | 22.6 GB | 1.65 GB |
| Result | identical | identical |
| Refresh | n/a | 409 s, ~200 GB read, once |

Reading it:

- **The first warm read is about 13x faster** (1.6 s vs 20.4 s), but not
  instant: the view is `ORDER BY tuple()`, so that read **scanned the whole
  cached table** (37.3M rows here). The more rows the cache holds, the slower a cold read.
- **Repeating the identical query gets much cheaper, and the cause is not
  only the cache.** Over 200 repeats the server time fell to ~10 ms (65,537
  rows read), and to ~5 ms (4 rows read, 0 marks) with
  `use_query_condition_cache = 0`, so that setting does not explain it. Rows read
  fell on each repeat (37.3M, then 1.35M, then 65k). Treat repeated-run timings
  as best-case, not as the cost of a fresh dashboard query. Measure the first
  warm read, and vary the literals (another tenant, another range) between runs.
  CLI wall-clock stayed ~0.9 s per call regardless, which is mostly client and network overhead.
- **Refresh cost was ~9x the original query.** Because the cache had no `WHERE`,
  one refresh scanned the entire table. It only paid off after roughly 10 reads
  of the original-sized query. Don't cache without a window on a large table.
- To shrink both costs, bound the cached `SELECT` coarsely (e.g.
  `WHERE ts >= now() - INTERVAL 30 DAY`, or the event types you actually query) and drop
  dimensions the consumers never filter by. Keep the request-specific
  filters (the tenant, the exact range) outside.

## Checklist

- [ ] The cached `SELECT` contains no request-specific literals.
- [ ] Every dimension used in an outer filter or `GROUP BY` is a column of the cache.
- [ ] The cached `SELECT` is bounded by a coarse window, and you estimated its rows (`count()` of the grouped result) and refresh cost before creating it.
- [ ] Outer query re-aggregates (`sum` of counts, `-Merge` of states).
- [ ] Result matches the original query on the same range.
