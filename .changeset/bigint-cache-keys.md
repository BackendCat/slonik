---
"@slonik/dataloaders": patch
"slonik-interceptor-query-cache": patch
---

fix: accept `bigint` values where a cache key is computed. The connection loader threw if `where` or `orderBy` bound a `bigint`, and the query cache threw if a cached query bound a `bigint` inside `sql.array` or together with more than 15 other values. Existing cache keys do not change.
