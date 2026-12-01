External Caching
An external cache is a stand-alone cache service that your application talks to over the network.

Using external sources to cache data is a powerful mechanism for reducing the time it takes to fetch frequently-used data.

Examples include:
1. Redis
2. Memcached

How it works:
1. A user makes an HTTP request to your app.
2. The app checks the external cache for frequently-accessed content.
3. If cached, the external cache returns it immediately and the origin server returns it back to the user.
4. If not, it fetches the content from the database store as a fallback and stores it into the cache.
5. Returns the cached data back to the user.

External caches scale well because every application server can share the same cache store.
They support eviction policies like LRU and expiration via TTL.

Content-Delivery-Networks (CDN)
CDN's are geographically distributed network of servers that cache content close to users.

Instead of every request travelling to your origin server, a CDN stores copies of your content at edge servers around the world.
Without a CDN, every network request would be sent to your origin server. A CDN solves high-latency requests across distant regions.

The way it works:
1. A user makes an HTTP request to your app.
2. The request goes to the nearest CDN edge server.
3. The CDN checks whether the content required for the request is already stored. If it is, it returns it immediately.
4. If not, the CDN fetches the content from your origin server into the cache store and returns it back to the user.
5. This allows future users in that region to fetch that content instantly from the CDN.

Client-Side Caching
Client-side caching stores data locally to the requester, usually within the user's browser, device, and mobile app.

This helps avoid making unnecessary network requests.

Limitations to client-side caching are stale data and invalidation is harder.

Process Caching
You can use machine memory to cache data directly inside the application process, instead of always calling out to Redis or your database.

This provides blazingly fast data retrieval, at the cost of localised cache (servers cannot share this data). If one instance of a server updates or invalidated a cached value, the others will not know.

Examples of good data to cache in application processes include small pieces of data that rarely change, such as:
1. Config values
2. Feature flags
3. Small reference datasets
4. Hotkeys
5. Rate limiting counters
6. Precomputed values
