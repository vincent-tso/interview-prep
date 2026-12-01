Caches have limited memory, so they must implement strategies when deciding which entries to remove when full.

Least Recently Used (LRU)
LRU evicts the item that was least recently used.

It tracks access order using a linked list or a ring buffer so the least recently used item can be removed in constant time.

It adapts well to most workloads where recently used data is likely to be used again.

Least Frequently Used (LFU)
LFU evicts the item that has been accessed the least.

It maintains a counter for each key and removes the one with the lowest frequency. Some implementations use approximate LFU to avoid the cost of precise frequency tracking.

This works well when certain keys are consistently popular over time, like trending videos or top playlists.

First-In-First-Out (FIFO)
FIFO evicts the oldest item in the cache based on insertion time.

Because it evicts items that may still be hot, it is rarely used in real systems beyond simple caching layers.

Time To Live (TTL)
TTL sets an expiration time for each key and removes entries that are too old. It is often combined with LRU or LFU to balance freshness and memory usage.

TTL is a must when data must eventually refresh, like API responses or session tokens.
