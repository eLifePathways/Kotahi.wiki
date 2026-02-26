The [query cache](https://github.com/eLifePathways/Kotahi/blob/main/packages/server/services/queryCache.service.js) is a short-lived cache of certain database queries kept in server memory. It drastically reduces DB queries, typically during the period of a single page load. Queries are cached for a maximum of 10 seconds, and this could perhaps be reduced to 1, 2 or 3 seconds while still getting most of the benefits.

The cache is a compromise to improve performance. Downsides are:
- increase in code complexity.
- a short delay in data propagation when using multiple servers with a single DB.
- a short delay at the start of each cypress test to allow the cache to clear.

Some caching is provided by graphql shield, but I didn't find it alone to be very effective in reducing DB load. By caching queries for both `permissions.js` and resolvers, I was able to drastically reduce load and speed up the application. The knex connection timeouts that were plaguing us have all but disappeared.

It uses a LRU cache which holds a maximum of 500 recent queries, deleting the Least Recently Used if space is exceeded. It also deletes each item once it's 10 seconds old.

The query cache is keyed with a string, rather than a structured object. The string should contain the query function name and its parameters, separated by colons. E.g.:
- `userIsGM:ac9da7c9-f8ba-4b2e-9942-a7471adb64c0:b6c1c340-cbaf-4752-938b-2813c1828a06`

If the cache holds a value for that key, that value is returned. Otherwise, it populates a new value in the cache using the named query function within [`queryFunctions`](https://github.com/eLifePathways/Kotahi/blob/main/packages/server/services/queryCache.service.js#L10), passing the parsed arguments; then it returns that value.

Two functions are supplied for evicting from the cache, in case a data mutation requires it: `evictFromCache` and `evictFromCacheByPrefix`. The latter is especially used when teams are modified, to evict all queries relating to team membership/roles. It doesn't matter that this evicts more cached items than are strictly required, and it keeps the eviction logic fairly simple.

The query cache was introduced in [this commit](https://github.com/eLifePathways/Kotahi/commit/3e8918cf747206ff12e6c43d0412944ef1dc2fa8), alongside other improvements to limit simultaneous queries.