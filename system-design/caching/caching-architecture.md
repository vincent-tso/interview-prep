Cache-Aside (Lazy Loading)
The most common caching pattern. This only caches the data when needed, which keeps the cache lean. The downside is that a cache-miss causes extra latency.

How it works:
1. Application checks the cache.
2. If the data is there, return it.
3. If the data is not there, fetch it from the database, store it in the cache, and then return it.

Write-Through Caching
The application writes only to the cache. The cache then synchronously writes to the database before returning to the application.
The write operation does not complete until both the cache and database are updated.

Write-through suffers from dual-write problems. If the cache update succeeds but the database write fails, or vice-versa, the systems can end up inconsistent.
You need retry logic, error handling, or eventually accept that perfect consistency is difficult without distributed transactions.

Redis does not natively support write-through caching. This requires a caching library with a data store plugin.

The trade-off is slower writes and can pollute the cache with data that may never be read again.
You use this when reads must always return fresh data and your system can tolerate slightly slower writes.

Write-Behind (Write-Back) Caching
With write-behind caching, the application writes only to the cache. The cache batches the writes asynchronously to the database in the background.

This makes writes very fast, but introduces risk. If the cache crashes before flushing, you can lose data.

This is best for workloads where occasional data loss is acceptable.

Use this when you need high write throughput and eventual consistency is acceptable.
Common in analytics and metrics pipelines.

Read-Through Caching
With read-through caching, your cache acts as a smart proxy. Your application nevery reads from the database.

On a cache miss, the cache itself fetches data from the database, stores the data, and returns it.
This is the read-equivalent concept of write-through.

CDN's are a form of read-through cache.
