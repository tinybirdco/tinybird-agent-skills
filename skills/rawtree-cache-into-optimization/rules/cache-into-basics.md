# `CACHE INTO` Basics

## Syntax

```sql
SELECT ...
CACHE INTO [db.]table [EVERY interval | AFTER interval] [TTL interval [FROM LAST READ]]
[SETTINGS ...]
```

Placed after `LIMIT`, before `SETTINGS`. It applies to the `SELECT` it is
attached to: a top-level query, a subquery, a CTE, or one member of a `UNION`.
To cache a whole `UNION`, wrap it: `SELECT * FROM (... UNION ALL ...) CACHE INTO v EVERY 1 HOUR`.

It is a shortcut for:

```sql
CREATE MATERIALIZED VIEW IF NOT EXISTS db.v REFRESH EVERY 1 HOUR
ENGINE = MergeTree ORDER BY tuple() AS SELECT ...;
SELECT * FROM db.v;
```

## Lifecycle

| Situation | Behavior |
|---|---|
| View does not exist | Query creates it and **waits for the first refresh** (cancellable, bounded by `max_execution_time`). |
| View exists and matches | Reads the stored result. While a refresh runs, the previous result is served. |
| Table exists but is a different query/schedule | Fails with `TABLE_ALREADY_EXISTS`. |
| Refreshes keep failing | Last good result is served until `query_cache_views_max_failed_refreshes` (default 3) fail in a row, then queries error. |
| TTL expires | View is dropped; the next execution recreates it (and waits again). |

## Refresh settings

| Setting | Meaning | Default |
|---|---|---|
| `EVERY interval` | Refresh at fixed points aligned to the interval (`1 DAY` => midnight). | none |
| `AFTER interval` | Refresh `interval` after the previous refresh **ended**. | none |
| `TTL interval` | Drop the view `interval` after creation, read or not. | see below |
| `TTL interval FROM LAST READ` | Drop the view when not read for `interval`. | `query_cache_views_default_ttl` |
| `query_cache_views_default_ttl` | Default `TTL ... FROM LAST READ`, in seconds (`0` = never drop). | 3600 |
| `query_cache_views_max_failed_refreshes` | Failed refreshes in a row before reads fail (the last good result is served until then). | 3 |

Intervals are a positive number plus a unit (`30 SECOND`, `5 MINUTE`, `1 DAY`).
The schedule is part of the view's definition: changing it means a new view name or `DROP VIEW`.
With no schedule the result is computed once and never refreshed (use with `TTL` for snapshots).

## Match the refresh frequency to the requirements

Derive the interval from what the consumer needs, not from habit:

1. **Accepted staleness.** The interval must not exceed it. Worst case, a reader
   sees data about one interval plus one refresh duration old.
2. **Refresh duration** (`last_success_duration_ms` in `system.view_refreshes`).
   Rule of thumb: keep the interval several times longer, so refreshes don't
   dominate the cluster. If a refresh is nearly as long as the tolerable
   staleness, `CACHE INTO` is the wrong tool.
3. **Read rate.** It pays off when reads per interval x the original query cost
   clearly exceeds one refresh. Few reads means a longer interval, or no cache.
4. **Data change rate.** Don't refresh more often than the data changes.
5. **Alignment.** `EVERY` for calendar-aligned reports (hourly, daily); `AFTER`
   when only spacing matters and refreshes shouldn't pile up on the same minute.

| Requirement | Suggested settings |
|---|---|
| Closed, historical data | no schedule, `TTL ... FROM LAST READ` |
| Daily report, ready by morning | `EVERY 1 DAY` (or `EVERY 1 HOUR` if intraday data matters) |
| Dashboard tolerating a few minutes | `EVERY` / `AFTER` 1-5 `MINUTE`, with a rolling window |
| Occasional or exploratory use | default TTL, no schedule or a long interval |
| Fresh within seconds of ingestion | caching alone doesn't fit; query the raw table |

After rollout, check `system.view_refreshes` and retune by recreating the view:
refresh duration vs interval (`last_success_duration_ms`), health (`status`,
`failed_refreshes`, `exception`), usage (`reads`, `last_read_time`), and `ttl_seconds`.

**Refresh cost.** Every refresh recomputes the **entire** `SELECT`, so it costs
about as much as the original query; savings = (reads per interval - 1) x that
cost. Bound it with a rolling window (`WHERE ts >= now() - INTERVAL 90 DAY`):
`now()` is re-evaluated per refresh and the same view is reused.

## Choosing `TTL`

- Default is 1 hour since last read, so unused caches clean themselves up.
- `TTL x FROM LAST READ` keeps the view while it's read; dropped up to ~1.1x TTL + one period after the last read.
- `TTL x` drops it `x` after creation regardless of reads.
- For caches that must always exist, use a generous TTL or `query_cache_views_default_ttl = 0`.
  A dropped view makes the next reader wait for a full first refresh.

## Making the cache reusable

- Same view name must always come with the **same query text after analysis**.
  Keep request-specific filters (dates, ids) *outside* the cached subquery.
- Output columns must have distinct names (alias `SELECT 1, 1`).
- With `ORDER BY` inside the cached query the view gets an extra `_row` column.
- Settings in the creating query are stored in the view's `SELECT`; later queries with other settings still read the same view.
- Nested `CACHE` clauses are supported: the outer refresh reads/creates the inner views.

## Limitations & security

- No `WITH TOTALS`; requires the new analyzer (`enable_analyzer = 1`).
- `WITH FILL` bounds must be constants (no `today()`).
- A query with `CACHE` can't be shipped to other servers (non-`GLOBAL` subqueries on `Distributed`, parallel-replica subqueries) => `NOT_IMPLEMENTED`. Put `CACHE` in the outer query.
- Creating needs view/table-create grants (read-only users cannot create). Via the RawTree MCP `run-query`, `CACHE INTO` needs an **admin API key or signed-in session**, and the destination must be in the selected database.
- Readers need `SELECT` on the view only, and see the result computed with the **definer's** access rights. Grant `SELECT` only to users allowed to see it.

## Pitfalls seen in practice

- **The first run can take minutes on a big table, and clients time out.** The
  creating query waits for the whole first refresh. A client or MCP timeout does
  *not* cancel the refresh; the view keeps building. Poll `system.view_refreshes`
  (`status`, `progress`, `read_rows`) instead of re-sending the query, and set a
  long client timeout (e.g. `curl --max-time 900`) when using the API.
- **A cached table is read in full.** The view is `ORDER BY tuple()`, so there
  is no index for a point lookup. Reads cost time proportional to the cache's row count.
- **Estimate before creating.** Check the cached `SELECT` as a plain query
  (its `rows_read`, and the row count of its grouped result) before putting `CACHE INTO` on it.
- **`TTL` is also the drop check.** With no `EVERY`, `next_refresh_time` in
  `system.view_refreshes` is the next TTL check, not a recompute.
- **`EXPLAIN` around `CACHE INTO` is rejected by the RawTree MCP/API** (`Unsupported cached query`).
  Only a plain `SELECT ... CACHE INTO` is accepted there, so validate syntax in a dev database.
- Create views in a scratch name (`skilltest_...`) and give them a short `TTL ... FROM LAST READ` when experimenting.

## Operating

```sql
SELECT * FROM system.view_refreshes WHERE database = 'db' AND view = 'v';  -- status, duration, errors, reads
SYSTEM REFRESH VIEW db.v;   -- force refresh
SYSTEM WAIT VIEW db.v;      -- wait for it
DROP VIEW db.v SYNC;        -- needed after changing the query or schedule
EXPLAIN <query>;            -- shows a read from the view's target table once it exists
```
