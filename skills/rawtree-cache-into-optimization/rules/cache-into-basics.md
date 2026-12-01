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
| `TTL interval [FROM LAST READ]` | Drop the view after `interval` since creation, or since the last read. | `query_cache_views_default_ttl` |
| `query_cache_views_default_ttl` | Default `TTL ... FROM LAST READ`, in seconds (`0` = never drop). | 3600 |
| `query_cache_views_max_failed_refreshes` | Failed refreshes in a row before reads fail (the last good result is served until then). | 3 |

Intervals are a positive number plus a unit (`5 MINUTE`). The schedule is part
of the view's definition: changing it means a new view name or `DROP VIEW`.

## Match the refresh frequency to the requirements

Derive the interval from the query's needs, not from a default:

- **Accepted staleness:** the interval must not exceed it. Worst case, a reader
  sees data about one interval plus one refresh duration old.
- **Refresh duration** (`last_success_duration_ms` in `system.view_refreshes`):
  keep the interval several times longer (rule of thumb). If a refresh is nearly
  as long as the tolerable staleness, `CACHE INTO` doesn't fit.
- **Read rate:** reads per interval x original query cost should clearly exceed one refresh.
- **Data change rate:** don't refresh more often than the data changes.
- **Alignment:** `EVERY` for calendar-aligned reports, `AFTER` to spread load.

| Requirement | Settings |
|---|---|
| Closed, historical data | no schedule, `TTL ... FROM LAST READ` |
| Daily report | `EVERY 1 DAY` |
| Dashboard tolerating minutes | `EVERY`/`AFTER` 1-5 `MINUTE`, rolling window |
| Occasional use | default TTL, no schedule or a long interval |
| Fresh within seconds | caching alone doesn't fit; query the raw table |

After rollout, check `system.view_refreshes`: refresh duration vs interval,
`status`/`failed_refreshes`/`exception`, and `reads`.

## Refresh cost

- No schedule: computed once, never refreshed (use with `TTL` for snapshots).
- Every refresh recomputes the **entire** `SELECT`, so its cost is about that of
  the original query. To bound it, restrict the cached query with a rolling
  window (`WHERE ts >= now() - INTERVAL 90 DAY`); `now()` is re-evaluated per
  refresh and the same view is reused.

## Choosing `TTL`

- Default: `TTL query_cache_views_default_ttl FROM LAST READ` (1 hour). Unused caches clean themselves up.
- `TTL x FROM LAST READ`: keep while read. Dropped up to ~1.1x TTL + one period after the last read.
- `TTL x` (no `FROM LAST READ`): dropped x after creation regardless of reads.
- For caches that must always exist (dashboards), set a generous
  `TTL ... FROM LAST READ`, or `query_cache_views_default_ttl = 0` to disable auto-drop.
  Remember a dropped view makes the next reader wait for a full first refresh.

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
