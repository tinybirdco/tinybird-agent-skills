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

## What to expect

- **The first read after creation waits for the whole first refresh.** With an
  unbounded cached `SELECT` on a large table this can take minutes and can
  outlast a client timeout (see the pitfalls in `cache-into-basics.md`).
- **Each refresh costs roughly one full run of the cached `SELECT`.** Because
  the cache above has no `WHERE`, a refresh scans the entire table, which is much
  more than the original filtered query reads. The cache only pays off after
  enough reads, so don't cache without a window on a large table.
- **A cold read scans the whole cached table.** The view is `ORDER BY tuple()`,
  so a lookup by `tenant_id` has no index. The more rows the cache holds, the
  slower a cold read.
- **Repeating the identical query gets much cheaper, and not only because of
  the cache.** The server read fewer and fewer rows on each repeat, and
  `use_query_condition_cache = 0` did not remove the effect. Treat repeated-run
  timings as best-case. Measure the first warm read, and vary the literals
  (another tenant, another range) between runs.
- To shrink both refresh and read cost, bound the cached `SELECT` coarsely
  (e.g. `WHERE ts >= now() - INTERVAL 30 DAY`, or the event types you actually
  query) and drop dimensions the consumers never filter by. Keep the
  request-specific filters (the tenant, the exact range) outside.

## Checklist

- [ ] The cached `SELECT` contains no request-specific literals.
- [ ] Every dimension used in an outer filter or `GROUP BY` is a column of the cache.
- [ ] The cached `SELECT` is bounded by a coarse window, and you estimated its rows (`count()` of the grouped result) and refresh cost before creating it.
- [ ] Outer query re-aggregates (`sum` of counts, `-Merge` of states).
- [ ] Result matches the original query on the same range.
