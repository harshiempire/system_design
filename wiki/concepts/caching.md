# Caching

**One-line summary:** Caching is a trade — you spend money on RAM and accept the risk of stale data in exchange for speed at scale.

## Why It Matters
Caching is not a "speed button." It's an architectural decision. Done right, it's the reason the internet feels fast. Done wrong, it's the reason your users see wrong data, or your database crashes when a cache server goes down.

## How It Works

The core idea: identify the hot 10% of data (see [[locality_of_reference]]), pull it out of the slow storage (disk, network), and put it in fast storage (RAM) closer to where it's needed.

A cache has two possible outcomes for every request:
- **Cache hit** — data is in the cache, served fast, database never touched
- **Cache miss** — data not in cache, go to the real source, optionally populate cache

**Cache hit rate** is the key metric. At 95% hit rate, only 5% of requests touch the database. That's what makes the system feel fast.

## The Cost

The moment you cache something, you have **two copies of the truth**: the real data in the database, and the snapshot in the cache. The second they diverge — and they will — you have a consistency problem.

Other costs:
- RAM is 10–50x more expensive per GB than SSD
- RAM is volatile — power cut = cache gone
- Added architectural complexity

There is no free lunch. Every cache decision is a trade.

## Three Caching Strategies

### 1. Cache-Aside (Lazy Loading)
The most common pattern. The app manages the cache explicitly.

**Read flow:**
1. Check cache for the data
2. Cache hit → return immediately
3. Cache miss → fetch from DB, write to cache, then return

**Write flow:**
- Write directly to DB. Cache is NOT updated (it gets populated on the next read miss, or invalidated).

**Pros:** Cache is optional, not load-bearing. If Redis dies, app falls back to DB.
**Cons:** First request is always a miss (cold start). Stale data possible between DB writes and cache expiry.

**Best for:** Read-heavy workloads where occasional staleness is acceptable.

---

### 2. Write-Through
The cache sits in front of the database. Every write goes through the cache to the DB synchronously.

**Write flow:**
1. App writes to cache
2. Cache immediately writes to DB and waits for confirmation
3. Only then: success returned to app

**Pros:** Cache and DB are always in sync. No stale data.
**Cons:** Writes are slow — every write waits for the DB. You improved reads but not writes.

**Best for:** Systems where read speed matters and write speed is acceptable, and consistency is critical.

---

### 3. Write-Back (Write-Behind)
The cache accepts writes immediately and asynchronously flushes to the DB later.

**Write flow:**
1. App writes to cache
2. Cache immediately returns success (DB not touched)
3. Cache marks the entry as "dirty"
4. Periodically (or when full), cache flushes dirty entries to DB in batches

**Pros:** Writes are extremely fast — limited by RAM speed, not disk.
**Cons:** If the cache crashes before flushing, those writes are permanently lost.

**Real-world example:** When Word says "saved," the OS has put it in the page cache (RAM) and hasn't hit the SSD yet. This is why you safely eject USB drives — you're giving the OS time to flush write-back buffers.

**Best for:** High-write-throughput systems that can tolerate potential data loss (e.g., metrics, counters, session data).

## Cache Invalidation

The hardest problem. How do you ensure the cache and DB don't diverge in a way that causes real damage?

**Three tools:**

### TTL (Time to Live)
Every cache entry gets an expiration time. After it expires, it's evicted and fetched fresh on the next request.

- Simple, predictable, always works eventually
- You're wrong for at most TTL seconds
- Choose TTL based on your **staleness tolerance** — a product decision as much as a technical one
  - Social media feed: 60s TTL is fine
  - Bank balance: TTL might need to be 0 (don't cache at all)

### Eviction Policies
What happens when the cache is full and new data needs to come in?

- **LRU (Least Recently Used)** — evict what hasn't been accessed in the longest time. Default choice. Aligns with temporal locality.
- **LFU (Least Frequently Used)** — evict what's accessed least often overall. Better for stable access patterns, worse for bursty ones.

Redis uses LRU. Most browser caches use LRU.

### Manual Invalidation
When the DB is updated, explicitly delete the cache entry.

- Fast and precise when it works
- **Failure mode in distributed systems:** What if the delete message is lost? What if you have 10 cache servers and only reach 6? The other 4 are now permanently wrong until TTL expires.

**No strategy is perfect:**

| Strategy | Failure mode |
|---|---|
| TTL | Wrong for up to TTL seconds |
| Manual invalidation | Only as reliable as your network |
| Write-through | Traded write speed for consistency |

## Failure Modes

### Thundering Herd
**Scenario:** Cache goes cold (crash, restart, deploy). All traffic that was hitting the cache now hits the DB simultaneously. DB is sized for cache-filtered load, not raw load. DB crashes. Cache is still cold on restart. Loop.

**Fix: Cache warming.** Before routing real traffic to a server, pre-populate the cache with the hot 10% of data. Build the shield before opening the gate.

### Cache Penetration (Attack)
**Scenario:** Attacker sends requests for keys that don't exist (user ID 99999999). Every request misses the cache, every request hits the DB. Cache provides zero protection.

**Fix: Bloom filter.** Before hitting the cache, a Bloom filter can tell you in nanoseconds if a key *definitely doesn't exist*. If it doesn't, reject immediately — DB never sees the query.

See [[bloom_filter]] for how Bloom filters work.

## Caching is Fractal

There isn't one cache in your system — there are caches at every layer:
- **Browser** — static assets (CSS, JS) cached locally
- **CDN** — geographic cache, serves from edge nodes near users (see [[cdn]])
- **Application layer** — Redis/Memcached absorbing DB queries
- **Database buffer pool** — Postgres/MySQL maintain RAM caches of hot pages internally
- **OS page cache** — kernel caches recently accessed files in unused RAM

Your job as an architect: look at the path of a single request and ask **where is the longest wait?** Then add a cache at that layer.
- User in Sydney, server in New York → bottleneck is the Pacific → CDN
- User and server same city, queries take 2s → bottleneck is disk IO → Redis

## When NOT to Cache

Don't add a cache just because you can. A small app with 100 users on a well-indexed Postgres instance doesn't need Redis. The cache will just give you invalidation bugs with no upside.

Add caching when:
- A single machine can't handle the load
- The hot 10% is clearly identifiable
- The workload is read-heavy
- You've measured the bottleneck and it's disk/network, not CPU or query logic

## Connections
- [[memory_hierarchy]] — the physical reason caching exists
- [[locality_of_reference]] — why caching is effective
- [[cdn]] — geographic caching layer
- [[bloom_filter]] — defense against cache penetration
- [[redis]] — the most common application-layer cache
- [[async_systems]] — write-back caching and message queues are the same pattern: accept immediately, persist later. Write-back = the cache is the queue.

## Open Questions
- How do you handle cache invalidation in a microservices architecture where multiple services can update the same data?
- What's the right strategy for caching data that changes frequently but staleness is expensive? (e.g., inventory counts)
- How does write-back interact with database transactions? If you batch dirty writes, do you risk transaction ordering issues?
