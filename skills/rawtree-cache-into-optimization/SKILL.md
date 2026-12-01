---
name: rawtree-cache-into-optimization
description: Optimize RawTree queries that repeatedly scan roughly the same data using SELECT ... CACHE INTO, which transparently creates a refreshable materialized view. Use when the same aggregation runs many times, dashboards poll heavy queries, or a query needs fresh results on top of a cached aggregate.
---

# RawTree `CACHE INTO` Optimization

`SELECT ... CACHE INTO [db.]table [EVERY|AFTER interval] [TTL interval [FROM LAST READ]]`
stores the result of a `SELECT` in a **refreshable materialized view** and
recomputes it on a schedule. Queries read the stored result instead of
recomputing it, so results can be stale by up to one refresh period.

Use this skill together with the `rawtree` skill (connection, auth, query and
Dynamic-field rules). This skill only covers *when and how* to apply `CACHE INTO`.

## When to Apply

- The same (or almost the same) aggregation is executed many times, e.g. a
  dashboard or endpoint polled every few seconds over a mostly-unchanged range.
- The query scans a large raw table but returns a small aggregated result.
- Slightly stale results (up to one refresh period) are acceptable, or can be
  made fresh with the watermark pattern.

## When NOT to Apply

- The query runs rarely: every refresh **recomputes the whole `SELECT` from
  scratch**, so caching only pays off when reads per refresh interval are high.
- Results must be exactly current and the watermark pattern doesn't fit.
- The query depends on session-bound values that differ per caller
  (`currentDatabase()`, `currentUser()`, hostname...). Different values make the
  query differ from the view and fail with `TABLE_ALREADY_EXISTS`.
- The result is user-specific (row policies): the view runs with its definer's
  rights and every reader sees that result.
- The query needs `WITH TOTALS`, or `WITH FILL ... TO today()`.

## Rule Files

- `rules/cache-into-basics.md` — syntax, lifecycle, reuse rules, limitations, refresh settings, matching refresh frequency to requirements, `TTL`
- `rules/filters-outside-the-cache.md` — keep request literals out of the cached `SELECT`; worked example and what to expect
- `rules/incremental-watermark-pattern.md` — cache an aggregate state and add only the newest raw rows at read time (**not usable yet**: needs a materialized insert-time column, which can't be added right now; future update)

## Quick Reference

- The view is created by the first execution, which **waits for the first refresh**.
- A table is reused only if its `SELECT` and `REFRESH` clause are identical to the query's; otherwise `TABLE_ALREADY_EXISTS`. Change the query or schedule => use a new table name or drop the view.
- Default lifetime is 1 hour since last read (`query_cache_views_default_ttl`).
- Choose the refresh interval from the query's requirements: the staleness the consumer accepts, how long a refresh takes, and how often the view is read. Don't use a default. See `rules/cache-into-basics.md`.
- Cache **aggregated** results (ideally `-State` columns), not raw rows.
- Don't put request-specific literals (customer id, date range) inside the cached `SELECT`: each distinct literal needs its own view. Cache the general aggregate and filter on read.
- `now()`, `today()` are re-evaluated on every refresh, so rolling windows are fine.
- Inspect with `system.view_refreshes`; force a refresh with `SYSTEM REFRESH VIEW`.
