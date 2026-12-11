# F06 · Caching

**Phase 1 · Week 2 · Foundations**

> **One-line idea:** keep hot data in memory close to the reader so most requests skip the slow path. The hard parts are **what to cache, when to invalidate, and what happens when the cache misses at scale.**

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [1. Where Caches Live](#1-where-caches-live)
- [2. Caching Patterns](#2-caching-patterns)
- [3. Eviction and TTL](#3-eviction-and-ttl)
- [4. Invalidation and Consistency](#4-invalidation-and-consistency)
- [5. Failure Modes: Stampede, Penetration, Avalanche, Hot Keys](#5-failure-modes-stampede-penetration-avalanche-hot-keys)
- [6. Sizing a Cache](#6-sizing-a-cache)
- [7. Redis Essentials](#7-redis-essentials)
- [8. Worked Example: Product Page](#8-worked-example-product-page)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions with Answers](#10-interview-questions-with-answers)
- [11. Practice Drills](#11-practice-drills)

---

## Quick Revision

| | |
|---|---|
| **Why** | Cut latency (ms → sub-ms) and protect the DB on read-heavy paths |
| **Layers** | Browser/app → CDN → gateway → app local cache → distributed cache (Redis) → DB buffer cache |
| **Default pattern** | **Cache-aside**: read cache → miss → read DB → set cache with TTL. On write: update DB, then **delete** the cache key |
| **Other patterns** | Read-through, write-through (sync both), write-behind (async to DB, risk of loss), write-around |
| **Eviction** | LRU (default), LFU (stable hot sets), TTL on every key |
| **Stampede** | Many misses on one key at once → request coalescing / lock, early refresh |
| **Penetration** | Requests for keys that do not exist → cache negatives, Bloom filter |
| **Avalanche** | Many keys expire together → TTL jitter |
| **Hot key** | One key overloads one node → local cache, replicate key, split key |
| **Sizing** | Hot set (often ~20% of items) × item size |
| **Do not cache** | Money balances for decisions, anything needing strong consistency, rarely read data |

---

## 1. Where Caches Live

```mermaid
flowchart LR
    U["Client app<br/>local cache"] --> CDN["CDN<br/>static and media"]
    CDN --> GW["API Gateway<br/>response cache"]
    GW --> APP["App server<br/>in-process cache"]
    APP --> R[("Redis cluster<br/>shared cache")]
    APP --> DB[("Database<br/>buffer pool")]
```

| Layer | Caches | Notes |
|---|---|---|
| Client | Images, config, last-seen data | Fastest, per user |
| CDN | Images, video, JS, public API responses | Cuts bandwidth and latency globally |
| In-process (Caffeine, Guava) | Very hot, small, rarely changing data | No network hop; each server has its own copy (consistency harder) |
| Distributed (Redis, Memcached) | Sessions, objects, computed results, counters | Shared across servers; ~sub-ms in the same DC |
| DB buffer cache | Pages | Automatic |

---

## 2. Caching Patterns

### Cache-aside (lazy loading), the default

```mermaid
sequenceDiagram
    participant A as App
    participant C as Redis
    participant D as DB
    A->>C: GET product:42
    C-->>A: miss
    A->>D: SELECT product 42
    D-->>A: row
    A->>C: SET product:42 with TTL 10 min
    Note over A,D: On update
    A->>D: UPDATE product 42
    A->>C: DEL product:42
```

- Simple, only caches what is read, cache failure does not break reads (falls back to DB).
- First read after a miss is slow.

| Pattern | Write behaviour | Good for | Risk |
|---|---|---|---|
| **Cache-aside** | App writes DB, deletes cache | General read-heavy data | Brief stale window, stampede on miss |
| **Read-through** | Cache library loads from DB on miss | Same as above, cleaner code | Same |
| **Write-through** | Write cache and DB synchronously | Data read right after write | Slower writes, caches unread data |
| **Write-behind (write-back)** | Write cache, flush to DB async | Very high write rates (counters) | Data loss if cache dies before flush |
| **Write-around** | Write DB only, cache fills on read | Write-once, read-rarely data | First read is a miss |

**Why delete instead of update on write?** Two concurrent writers updating the cache can leave the older value last. Deleting forces the next read to load the current value.

---

## 3. Eviction and TTL

- **LRU:** evict least recently used. Good default.
- **LFU:** evict least frequently used. Better when a stable set is always hot.
- **TTL:** every key should expire. It bounds staleness and cleans up keys you forgot to invalidate.
- **TTL choice comes from the NFR:** "prices can be 1 minute stale" → TTL ≤ 60 s.

---

## 4. Invalidation and Consistency

| Approach | How | Staleness |
|---|---|---|
| TTL only | Let keys expire | Up to TTL |
| Delete on write | App deletes key after DB commit | Small race window |
| Event / CDC driven | DB change stream → consumer deletes or updates keys | Seconds; works across services |
| Versioned keys | `product:42:v7`; readers fetch current version | No stale reads of old versions |

**The classic race (cache-aside):**
1. Reader A misses, reads old value from DB.
2. Writer B updates DB and deletes the cache.
3. Reader A writes the **old** value into the cache.

Mitigations: short TTL, **delayed double delete** (delete again after ~a second), CDC-driven invalidation, or versioned values (only set if version is newer).

**Rule:** do not make correctness decisions (balance checks, seat availability at purchase) from the cache. Use the source of truth.

---

## 5. Failure Modes: Stampede, Penetration, Avalanche, Hot Keys

| Problem | What happens | Fixes |
|---|---|---|
| **Stampede (thundering herd)** | A hot key expires; thousands of requests miss together and hit the DB | **Request coalescing** (single-flight: one loader, others wait), a short lock key (`SET lock NX PX`), **early / probabilistic refresh** before expiry, serve stale while refreshing |
| **Penetration** | Requests for IDs that do not exist always miss and hit the DB (bugs or attacks) | Cache "not found" with short TTL, **Bloom filter** of valid IDs, validate input |
| **Avalanche** | Many keys expire at the same time, or the cache cluster restarts | **TTL jitter** (TTL ± random), warm the cache, circuit breaker / rate limit to the DB |
| **Hot key** | One key (viral post) overloads one Redis shard | In-process cache in front, replicate the key (`post:42#1..N`, read a random one), read replicas |
| **Cache down** | All traffic hits the DB | Redis replicas + automatic failover; DB protected by rate limiting; degrade gracefully |

---

## 6. Sizing a Cache

```
cache size ≈ hot items × bytes per item × overhead (~1.5)
hit ratio target: 80-99% for read-heavy paths
DB load after cache = total reads × (1 − hit ratio)
```

Example: 20k reads/s, 95% hit ratio → DB sees 1k reads/s. 10M products, 20% hot, 2 KB each → 2M × 2 KB = 4 GB × 1.5 ≈ 6 GB: one Redis node (with a replica) is enough.

---

## 7. Redis Essentials

| Feature | Use |
|---|---|
| Strings with TTL | Object cache, idempotency keys, locks (`SET key val NX PX 30000`) |
| Hashes | Objects with fields |
| Sorted sets | Leaderboards, top-K, time-ordered feeds, sliding-window rate limit |
| INCR / atomic ops | Counters, fixed-window rate limit |
| Lua scripts | Atomic multi-step operations |
| Pub/Sub, Streams | Lightweight messaging (Kafka for durable, high-volume) |
| Cluster | 16,384 hash slots spread across shards; each shard has replicas |
| Persistence | RDB snapshots / AOF log; still treat it as a cache unless designed otherwise |

Throughput ballpark: ~100k ops/s per node; latency sub-ms in the same DC.

---

## 8. Worked Example: Product Page

NFRs: 50k reads/s at peak, writes 100/s, price may be ≤ 60 s stale on the product page (checkout re-reads the source).

- **CDN** for images.
- **Redis cache-aside** for product details: key `product:{id}`, TTL 60 s ± 10 s jitter.
- **On price update:** DB commit → CDC event → consumer deletes `product:{id}`.
- **Stampede guard:** single-flight per key in each app server, plus a Redis lock for cross-server coalescing on very hot items.
- **Viral product:** 5-second in-process cache in front of Redis.
- **Checkout** reads price from the pricing DB, never the cache.

---

## 9. Common Mistakes

| Mistake | Fix |
|---|---|
| "Add a cache" with no pattern | Name the pattern, key, TTL and invalidation |
| Caching without TTL | Always set TTL (with jitter) |
| Updating the cache on write | Delete; let the next read load it |
| Deciding money or stock from cache | Source of truth for decisions |
| Ignoring the miss storm | Coalescing, locks, early refresh |
| Caching write-heavy, rarely read data | Cache what is read often |

---

## 10. Interview Questions with Answers

**Q1. Cache-aside vs write-through?**
Cache-aside loads on read and deletes on write: simple, caches only read data. Write-through writes both every time: fresher reads but slower writes and caching of unread data.

**Q2. How do you keep cache and DB consistent?**
Short TTL plus delete-after-commit, or CDC-driven invalidation. Accept a bounded stale window; never use the cache for correctness decisions.

**Q3. What is a cache stampede and how do you prevent it?**
Many concurrent misses on one hot key hammer the DB. Use request coalescing or a lock so one request loads, serve stale data while refreshing, refresh early before expiry.

**Q4. How do you handle a hot key?**
Local in-process cache, replicate the key across shards and read a random copy, or add read replicas.

**Q5. LRU vs LFU?**
LRU favours recent access; LFU favours frequent access. LFU handles stable hot sets better and resists one-off scans that would flush an LRU cache.

**Q6. Redis is down. What happens?**
With cache-aside, reads fall back to the DB, which may overload. Protect it with replicas and failover for Redis, rate limiting and circuit breakers for the DB, and degraded responses.

**Q7. What do you cache for a news feed?**
Precomputed feed ID lists per user (sorted set), post objects by ID, and counters. Hydrate the feed from the ID list.

**Q8. How do you choose a TTL?**
From the freshness NFR, shortened for volatile data, with jitter to avoid synchronized expiry.

---

## 11. Practice Drills

1. 100k reads/s, 98% hit ratio. DB reads/s? If the hit ratio drops to 90%?
2. Design caching for a user profile page that the user edits.
3. Your cache returns "not found" for valid new users for 10 minutes. Why, and fix?

**Answers**
1. 2k/s at 98%; 10k/s at 90%. A small hit-ratio drop is a 5x DB load increase.
2. Cache-aside `user:{id}` with TTL; on edit, delete the key; read-your-writes by reading the DB (or skipping the cache) for that user right after their edit.
3. Negative caching with a long TTL stored "not found" before the user existed. Use a short TTL for negatives, and delete the negative key when the user is created.
