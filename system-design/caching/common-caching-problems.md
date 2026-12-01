Cache Stampede (Thunderering Herd)
On heavy-traffic platforms, a cache-miss can introduce a problem within a very short window,leading to an overwhelming abuse on reads from the database. This is called a cache stampede.

A cache stampede happens when a popular cache expires and many requests try to rebuild it at the same time. There is a brief window where every request misses the cache and goes straight to the database.

Instead of one query, you have hundreds or thousands, which can overload the database.

Example:
Imagine your system caches the homepage feed with a TTL of 60 seconds. When that cache expires, every request at that moment misses the cache and queries the database. If traffic is high, this spike can overwhelm the database and cause cascading failures.

How to handle it:
1. Request coalescing: Allow one request through to rebuild the cache, force the others to wait for the result.
2. Cache warming: Refresh popular keys proactively before they expire. This only helps when using TTL-based expiration. If you invalidate cache on writes instead, warming does not prevent stampedes.

Cache Consistency
Cache consistency problems are when data stored in the cache is misaligned with the data stored in the database.

This is common because most systems read from the cache but write to the database first. This creates a window where the cache still holds stale data.

Example:
If a user updates their profile picture, the new value is written to the database but the old value might still be in the cache. Other users may see the old profile picture until the cache eventually refreshes.

There is no perfect solution. You choose a strategy based on how fresh the data must be.

How to handle it:
1. Cache invalidation on writes: Delete the cache after writes to the database so it gets repopulated with fresh data.
2. Short TTL's for stale tolerance: Let slightly stale data live temporarily if eventual consistency is acceptable.
3. Accept eventual consistency: For feeds, metrics, and analytics, short delays are usually fine.

Hot Keys
A hot key is a cache entry that receives a huge amount of traffic compared to everything else.
Even if the cache hit rate is high, a single hot key can overload one cache node or one Redis shard and become a bottleneck.

Example:
If you are building Twitter and everyone is viewing Taylor Swift's profile, the cache key for her user data (user:taylorswift) may receive millions of requests per second. That one key can overload a single Redis node even though everything is working correctly.

How to handle it:
1. Replicate hot keys: Store the same value on multiple cache nodes and load balance reads across them.
2. Add a local fallback cache: Keep extremely hot values in-process to avoid pounding Redis.
3. Apply rate limiting: Slow down abusive traffic patterns on specific keys.
