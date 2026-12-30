# Caching without promising fresh data

Find the expensive read in a trace, its write paths (including imports), and the longest delay a reader can tolerate. A cache is a copy of a price list at the counter. If the cashier must charge today's price, check the authoritative record at checkout. Skip caching for cheap or rarely repeated reads.

Use bounded in-memory entries when separate copies per process are acceptable. Prefer the project's Redis store when replicas need a shared copy. Check memory limits, eviction policy, access credentials and connection timeout before adding traffic. Avoid a second local layer unless you can invalidate it too.

**Example.** Tenant 7 accepts one minute of lag on product 42's catalog page. After authorization, look up `catalog:v2:7:42:USD`. On a miss, read the database and store the projection with a 60-second absolute time to live (TTL). Include every dimension that changes the result. Sliding expiry alone can keep a popular stale price alive.

After a committed edit, invalidate all affected variants. A slow read that started before the edit can refill the old value after deletion. For a strict freshness guarantee, bypass the cache or key by an authoritative revision.

**Verify.** Warm two replicas, pause a miss across an edit, then resume it. Check expiry, tenant isolation and checkout price. Disconnect Redis: bound concurrent fallback reads so a burst of misses cannot swamp the database.

[In-memory caching](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/memory) · [Redis cache-aside](https://redis.io/docs/latest/develop/use-cases/cache-aside/)
