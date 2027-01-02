# M03.1 · Caching

**Module 3 of 12 · Thinking in Scale · Lesson 1 of 5** · Read 2 Jan 2027

> **Source:** Hello Interview course, Thinking in Scale → Caching, summarised in my own words, merged with my earlier draft caching note (F06), plus worked examples and interview Q&A.
>
> **The one thing to remember:** bring up a cache only after you've **named the bottleneck with a number**. Then say: what you cache (and the key), **cache-aside with Redis**, **LRU + TTL**, how you **invalidate**, and one failure case (stampede, Redis down, or hot key).

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [One-Page Revision Map](#one-page-revision-map)
- [1. Why Cache](#1-why-cache)
- [2. Where to Cache](#2-where-to-cache)
- [3. Cache Patterns](#3-cache-patterns)
- [4. Eviction Policies and TTL](#4-eviction-policies-and-ttl)
- [5. Problem: Cache Stampede](#5-problem-cache-stampede)
- [6. Problem: Cache Consistency](#6-problem-cache-consistency)
- [7. Problem: Hot Keys](#7-problem-hot-keys)
- [8. More Failure Modes: Penetration, Avalanche, Cache Down](#8-more-failure-modes-penetration-avalanche-cache-down)
- [9. Sizing a Cache](#9-sizing-a-cache)
- [10. Redis Essentials](#10-redis-essentials)
- [11. How to Introduce Caching in the Interview](#11-how-to-introduce-caching-in-the-interview)
- [12. Worked Example: User Profiles and Trending Feed](#12-worked-example-user-profiles-and-trending-feed)
- [13. Common Mistakes](#13-common-mistakes)
- [14. Interview Questions with Answers](#14-interview-questions-with-answers)
- [15. Practice Drills](#15-practice-drills)

---

## Quick Revision

| | |
|---|---|
| **Why** | DB read ~50 ms vs Redis ~1 ms: faster reads and much less load on the DB |
| **Default cache** | **External cache (Redis)**, shared by all app servers |
| **CDN** | Static media close to users (India ↔ Virginia ~250-300 ms → edge ~20-40 ms). Bring it up when serving images/video at scale |
| **Client-side** | Browser/app cache, client libraries caching metadata. Little backend control |
| **In-process** | Memory inside each app server: config, feature flags, hot keys. Fastest, but not shared; an **add-on** after Redis |
| **Default pattern** | **Cache-aside:** check cache → miss → read DB → store in cache → return |
| **Write-through** | Write goes to cache, cache writes DB synchronously. Fresh reads, slower writes, still a dual-write risk |
| **Write-behind** | Write to cache, flush to DB later in batches. Fastest writes, **can lose data** (metrics, analytics) |
| **Read-through** | Cache fetches from DB on a miss itself. A CDN works this way |
| **Eviction** | **LRU** default · LFU for steadily popular keys · FIFO rarely · **TTL** always, alongside |
| **Stampede** | Hot key expires, thousands hit the DB at once → **request coalescing (single flight)**, cache warming / early refresh |
| **Consistency** | Write DB, then **delete** the cache key · short TTL · accept eventual consistency for feeds |
| **Hot key** | One key overloads one node → replicate it across nodes, in-process cache, rate limit |
| **Redis down** | Fall back to DB behind a **circuit breaker**; small in-process cache as last resort |
| **Interview order** | Bottleneck with numbers → what + key → pattern → eviction + TTL → 1-2 downsides |

---

## One-Page Revision Map

Everything in this note on one diagram. Revise from this; open the sections below only for what you can't explain.

```mermaid
flowchart LR
    R(("Caching"))
    R --> C0["Why"]
    C0 --> D0["DB ~50 ms vs Redis ~1 ms<br/>Cuts latency and DB load<br/>Only after naming the bottleneck"]
    R --> C1["Where"]
    C1 --> D1["Redis external cache: default<br/>CDN: static media near users<br/>Client-side: browser, app<br/>In-process: tiny hot data, add-on"]
    R --> C2["Patterns"]
    C2 --> D2["Cache-aside: default<br/>Write-through: fresh, slower writes<br/>Write-behind: fast, can lose data<br/>Read-through: CDN style"]
    R --> C3["Eviction"]
    C3 --> D3["LRU default<br/>LFU for steady favourites<br/>TTL always, with jitter"]
    R --> C4["Stampede"]
    C4 --> D4["Hot key expires, DB flooded<br/>Request coalescing<br/>Warm or refresh early"]
    R --> C5["Consistency"]
    C5 --> D5["Write DB then delete key<br/>Short TTL for tolerance<br/>Never decide money from cache"]
    R --> C6["Hot keys"]
    C6 --> D6["One key melts one node<br/>Replicate key, local cache<br/>Rate limit abuse"]
    R --> C7["Interview steps"]
    C7 --> D7["Bottleneck with numbers<br/>What to cache and key<br/>Pattern, eviction, TTL<br/>One or two failure cases"]
    classDef cat fill:#3b3f8f,stroke:#7f77dd,color:#fff
    classDef det fill:#1f2937,stroke:#4b5563,color:#e5e7eb,text-align:left
    class C0,C1,C2,C3,C4,C5,C6,C7 cat
    class D0,D1,D2,D3,D4,D5,D6,D7 det
```

---

## 1. Why Cache

- Reading a user profile from Postgres: **~50 ms** (disk, query work). From Redis: **~1 ms** (memory, simple lookup). That's about **50x faster**.
- Databases pay for disk access on every query; memory sits right next to the CPU.
- A cache gives **lower latency** and **less database load**.
- The price: **invalidation** (keeping it fresh) and **failure handling** (what if it's empty or down?).

In interviews, the cache shows up almost every time reads are heavy and the DB becomes the bottleneck.

---

## 2. Where to Cache

```mermaid
flowchart LR
    U["Client<br/>browser / app cache"] --> CDN["CDN edge<br/>images, video, public pages"]
    CDN --> APP["App server<br/>in-process cache"]
    APP --> RD[("Redis<br/>external cache")]
    APP --> DB[("Database<br/>own buffer cache")]
```

| Layer | What it holds | Strength | Limitation | Bring it up when |
|---|---|---|---|---|
| **External (Redis, Memcached)** | Objects, query results, sessions, counters | Shared by all servers; LRU + TTL built in | One network hop; needs HA | **Any high-read system: the default** |
| **CDN** (Cloudflare, Fastly, Akamai) | Images, video, static files; can also cache public API responses, HTML, run edge logic | Content near the user | Only for cacheable, mostly public content | Serving **static media at scale** |
| **Client-side** | Browser HTTP cache, localStorage, app storage; client libraries (Redis clients cache cluster slot maps) | No network call at all | Backend can't control or invalidate easily | Offline apps (Strava syncs runs later), repeat downloads |
| **In-process** | Config, feature flags, small reference data, hot keys, rate-limit counters, precomputed values | Fastest: no network | Each server has its own copy; invalidation doesn't spread | As an **extra layer** after Redis |

### How a CDN request works

```mermaid
sequenceDiagram
    participant U as User in India
    participant E as CDN edge, Mumbai
    participant O as Origin, Virginia
    U->>E: GET /img/42.jpg
    alt cached at edge
        E-->>U: image (20-40 ms)
    else first request in the region
        E->>O: fetch image (250-300 ms)
        O-->>E: image
        E-->>U: image, and keep a copy
    end
```

---

## 3. Cache Patterns

### Cache-aside (lazy loading): the default

```mermaid
sequenceDiagram
    participant A as App
    participant C as Redis
    participant D as Database
    A->>C: GET user:123
    alt hit
        C-->>A: profile
    else miss
        C-->>A: nothing
        A->>D: SELECT profile 123
        D-->>A: row
        A->>C: SET user:123 with TTL 10 min
    end
    Note over A,D: On update: write the DB, then DELETE user:123
```

- Only data that's actually read gets cached, so the cache stays lean.
- A miss costs an extra round trip.
- If Redis fails, the app can still read the DB.
- **If you remember one pattern, remember this one.**

### The other three

```mermaid
flowchart TB
    subgraph WT["Write-through"]
        A1["App writes"] --> C1["Cache"] --> D1[("DB, synchronously")]
    end
    subgraph WB["Write-behind"]
        A2["App writes"] --> C2["Cache"] -. "later, in batches" .-> D2[("DB")]
    end
    subgraph RT["Read-through"]
        A3["App reads"] --> C3["Cache"] -- "on miss, cache fetches" --> D3[("DB")]
    end
```

| Pattern | How | Good | Bad | Use when |
|---|---|---|---|---|
| **Cache-aside** | App manages cache and DB | Simple, lean, survives cache failure | Miss latency, stale window | **Default** |
| **Write-through** | App writes to cache; cache writes DB before acknowledging | Reads always fresh | Slower writes; caches unread data; **dual-write** can still leave them out of sync (needs retries); needs a library, Redis doesn't do it natively | Reads must be fresh, slower writes OK |
| **Write-behind (write-back)** | App writes to cache; cache flushes to DB asynchronously | Very fast, batched writes | **Data loss** if the cache dies before flushing | High-volume metrics, analytics, counters |
| **Read-through** | Cache sits in front and loads from DB on a miss | Caching logic in one place | Needs special library or service | CDNs; rarely worth proposing otherwise |

**Why delete instead of update on write?** If two writers update the cache at nearly the same time, the older value can land last and stay there. Deleting means the next read loads the current value from the DB.

---

## 4. Eviction Policies and TTL

Memory is limited, so when the cache is full something must go.

| Policy | Evicts | Good for | Note |
|---|---|---|---|
| **LRU** (least recently used) | The key unused for longest | Most workloads | **Safe default answer** |
| **LFU** (least frequently used) | The key read least often | Steadily popular items (top playlists, trending videos) | Often approximated to save memory |
| **FIFO** | The oldest inserted | Very simple caches | Can throw out hot items; rarely used |
| **TTL** (time to live) | Keys older than their expiry | Anything that must refresh (API responses, sessions) | Not an eviction policy on its own; **combine with LRU/LFU** |

**Choosing a TTL:** from the freshness NFR ("profile can be 10 minutes stale" → TTL 10 min). Add **random jitter** (±10%) so many keys don't expire at the same moment (see avalanche).

---

## 5. Problem: Cache Stampede

Also called **thundering herd**. A popular key expires; for a moment every request misses and goes to the DB: one query becomes thousands, and the DB can fall over (and drag other services with it).

Example: the homepage feed is cached with a 60 s TTL. At 12:01:00 it expires and every request in that second hits the database.

```mermaid
flowchart LR
    subgraph BAD["Without protection"]
        R1["1,000 requests"] --> M1["all miss"] --> DB1[("DB: 1,000 queries")]
    end
    subgraph GOOD["Request coalescing (single flight)"]
        R2["1,000 requests"] --> L["first one gets the lock,<br/>others wait"]
        L --> DB2[("DB: 1 query")]
        DB2 --> F["value stored,<br/>all 1,000 served"]
    end
```

| Fix | How | Note |
|---|---|---|
| **Request coalescing / single flight** | One request rebuilds the value; the others wait for its result (in-process, or a short Redis lock `SET lock:key NX PX 3000`) | **Most effective** |
| **Cache warming / early refresh** | Refresh hot keys shortly before they expire (background job, or probabilistic early expiration) | Only helps with TTL expiry, not with delete-on-write invalidation |
| **Serve stale while refreshing** | Keep returning the old value until the new one is ready | Good when slightly stale data is fine |

---

## 6. Problem: Cache Consistency

Cache and DB disagree. Most systems write to the DB and read from the cache, so there's a window where the cache still holds the old value (a user changes their profile picture; others see the old one until it refreshes).

**There's no perfect fix; pick by how fresh the data must be.**

| Strategy | How | Fits |
|---|---|---|
| **Invalidate on write** | Update DB, then delete the cache key | Profiles, product details |
| **Short TTL** | Stale data lives for seconds or minutes at most | When brief staleness is OK |
| **Accept eventual consistency** | Let it refresh naturally | Feeds, counters, analytics |
| **CDC-driven invalidation** | DB change stream → consumer deletes keys | Many services writing the same data |

### The classic race with cache-aside

```mermaid
sequenceDiagram
    participant R as Reader
    participant W as Writer
    participant C as Cache
    participant D as DB
    R->>C: GET user:1 (miss)
    R->>D: read old value
    W->>D: update to new value
    W->>C: DELETE user:1
    R->>C: SET user:1 = old value
    Note over C: cache now holds the old value until the TTL expires
```

Mitigations: short TTL so the damage is bounded · **delayed double delete** (delete again ~1 s after the write) · versioned values (only set if newer) · CDC-based invalidation.

**Rule:** never make correctness decisions (balance checks, seat availability at purchase) from the cache. Read the source of truth.

---

## 7. Problem: Hot Keys

One key gets far more traffic than all others. Even with a 99% hit rate, **one Redis node** can be overwhelmed. Example: millions of fans opening one celebrity's profile (`user:celebrity`) at the same moment.

```mermaid
flowchart LR
    subgraph BAD["One hot key, one node"]
        T1["Millions of reads"] --> N1[("Redis node 3<br/>overloaded")]
    end
    subgraph GOOD["Spread the load"]
        T2["Millions of reads"] --> LC["In-process cache<br/>on each app server"]
        LC -- "miss" --> K["pick a random copy"]
        K --> N2[("user:celeb copy 1")]
        K --> N3[("user:celeb copy 2")]
        K --> N4[("user:celeb copy 3")]
    end
```

| Fix | How |
|---|---|
| **Replicate the hot key** | Store copies under several keys (`user:celeb#1..N`) on different nodes; read a random one |
| **Local fallback cache** | Keep very hot values in-process for a few seconds |
| **Rate limiting** | Slow abusive traffic on specific keys |

This is a preview of the Scaling Reads pattern (Module 4): viral content breaks normal caching assumptions.

---

## 8. More Failure Modes: Penetration, Avalanche, Cache Down

(From my F06 draft; common follow-ups.)

| Problem | What happens | Fix |
|---|---|---|
| **Penetration** | Requests for IDs that don't exist always miss and hit the DB (bugs or attacks) | Cache "not found" with a short TTL · Bloom filter of valid IDs · validate input |
| **Avalanche** | Many keys expire together, or the cache restarts empty | **TTL jitter** · warm the cache on start · rate limit DB access |
| **Cache down** | All traffic falls to the DB | Redis replicas with automatic failover · **circuit breaker** in front of the DB · small in-process cache as last resort · serve degraded responses |

```mermaid
flowchart LR
    A["App"] --> Q{"Redis up?"}
    Q -- "Yes" --> RD[("Redis")]
    Q -- "No" --> CB{"Circuit breaker:<br/>DB healthy?"}
    CB -- "Yes" --> DB[("DB")]
    CB -- "Overloaded" --> DEG["Degraded answer<br/>stale local copy or error"]
```

---

## 9. Sizing a Cache

```
cache size     ≈ hot items × bytes per item × ~1.5 overhead
DB load after  = total reads × (1 − hit ratio)
```

- 20k reads/s with a 95% hit ratio → the DB sees **1k reads/s**. Drop to 90% → **2k reads/s**. Small hit-ratio changes are big DB changes.
- 10M products, 20% hot, 2 KB each → 2M × 2 KB = 4 GB × 1.5 ≈ **6 GB**: one Redis node (plus a replica).

---

## 10. Redis Essentials

| Feature | Use |
|---|---|
| Strings + TTL | Object cache, sessions, idempotency keys, locks (`SET key val NX PX 30000`) |
| Hashes | Objects with fields |
| Sorted sets | Leaderboards, top-K, time-ordered feeds, sliding-window rate limits |
| `INCR` | Counters, fixed-window rate limits |
| Lua scripts | Atomic multi-step logic |
| Cluster | 16,384 hash slots across shards, each with replicas; clients cache the slot map |
| Persistence | RDB snapshots / AOF log; still design it as a cache unless you say otherwise |

Ballpark: ~100k+ operations/s per node, sub-millisecond inside one data center. Memcached: simpler, pure key-value, multi-threaded.

---

## 11. How to Introduce Caching in the Interview

**Don't jump straight to "add a cache".** First show *why*, with a number.

**When it's justified**
- **Read-heavy:** 10M DAU × 20 requests = 200M reads/day; 20-50 ms each from the DB vs under 2 ms from cache.
- **Expensive query:** a personalised feed joining posts, follows and likes takes 200 ms; cache the result for 60 s.
- **DB CPU high:** 80% CPU at peak serving the same reads again and again; caching can cut 70-80% of that load.
- **Latency target:** API must answer in under 10 ms; DB queries take 30-50 ms.

```mermaid
flowchart LR
    S1["1. Bottleneck<br/>with numbers"] --> S2["2. What to cache<br/>and the key"]
    S2 --> S3["3. Pattern<br/>cache-aside"]
    S3 --> S4["4. Eviction<br/>LRU + TTL"]
    S4 --> S5["5. Downsides<br/>pick 1-2"]
```

1. **Bottleneck:** "Profile reads hit the DB 500 times/s at peak, 30 ms each."
2. **What + key:** read often, change rarely, costly to fetch. Keys like `user:123:profile`, `trending:posts:global`.
3. **Pattern:** "Cache-aside with Redis." Mention CDN for media, in-process for extreme hot keys.
4. **Eviction:** "LRU, TTL 10 minutes, delete the key when the user edits their profile."
5. **Downsides (pick 1-2 that matter here):** invalidation · Redis down → circuit breaker · stampede → coalescing or early refresh.

Staff-level candidates skip the obvious and go straight to the non-obvious risks; at SDE-2, covering these five steps cleanly is what's expected.

---

## 12. Worked Example: User Profiles and Trending Feed

*Social app, 10M DAU. Profiles are read on every page view but rarely edited; a trending feed comes from an expensive aggregation.*

```mermaid
flowchart LR
    C["Client"] --> CDN["CDN<br/>profile photos"]
    C --> API["API servers<br/>in-process cache for feature flags"]
    API --> RD[("Redis<br/>user:id:profile TTL 10 min<br/>trending:posts:global TTL 60 s")]
    API --> PG[("Postgres<br/>source of truth")]
    JOB["Trending job<br/>every 60 s"] --> RD
```

- **Profiles:** cache-aside, key `user:{id}:profile`, TTL 10 min, delete on edit. Read-your-writes: after editing, the user's own read goes to the DB once (or the delete makes the next read fresh).
- **Trending:** a background job recomputes every 60 s and **overwrites** the key (no stampede, because no expiry-driven rebuild under load).
- **Photos:** CDN.
- **Failure:** Redis replica + failover; circuit breaker so the DB isn't crushed if Redis disappears.
- **Celebrity profile:** 5 s in-process cache + replicated keys.

---

## 13. Common Mistakes

| Mistake | Fix |
|---|---|
| "Add a cache" with no reason | Name the bottleneck with a number first |
| No key, no TTL, no invalidation plan | Say all three |
| Updating the cache on write | Delete the key after the DB write |
| Proposing write-through or read-through by default | Cache-aside; others only with a clear reason |
| Write-behind for money or orders | Only for data you can afford to lose |
| Using the cache for balance / stock decisions | Check the database |
| Ignoring what happens when Redis is down | Fallback + circuit breaker |
| All keys with the same TTL | Add jitter |
| Caching everything | Only hot, rarely changing, expensive data; a good index may be enough |
| Listing every possible problem | Pick the 1-2 relevant to this system |

---

## 14. Interview Questions with Answers

**Q1. Why is Redis faster than Postgres for reads?**
It serves from memory with a simple key lookup; Postgres may hit disk and run query planning and execution.

**Q2. Cache-aside vs write-through?**
Cache-aside: the app loads on miss and deletes on write; lean and survives cache failure. Write-through: writes go through the cache to the DB synchronously; fresher reads but slower writes, needs special support, and can still diverge on partial failure.

**Q3. When is write-behind acceptable?**
High-volume writes where losing a little data is OK: metrics, view counts, analytics.

**Q4. LRU vs LFU?**
LRU keeps recently used data; LFU keeps frequently used data, better for steady favourites and resistant to one-off scans.

**Q5. Is TTL an eviction policy?**
No. It's expiry; combine it with LRU or LFU so memory stays bounded and data refreshes.

**Q6. What is a cache stampede and how do you stop it?**
Many requests rebuild an expired hot key at once and flood the DB. Use request coalescing so one request rebuilds, plus early refresh or serve-stale.

**Q7. How do you keep the cache consistent with the database?**
Write the DB then delete the key; bound staleness with a TTL; use CDC for invalidation across services; accept eventual consistency where it's fine.

**Q8. Why delete rather than update the cache on write?**
Concurrent updates can leave an older value last; deleting forces a fresh load.

**Q9. How do you handle a hot key?**
Replicate it across nodes and read a random copy, add an in-process cache, and rate limit abuse.

**Q10. What happens if Redis goes down?**
Reads fall through to the DB, which may overload. Use Redis replicas with failover, a circuit breaker to protect the DB, and a small local cache or degraded response.

**Q11. When do you add a CDN?**
When serving static media (images, video, files) to users far from your servers; it cuts latency and origin load.

**Q12. When does in-process caching make sense?**
Small, very hot, rarely changing data (config, flags, a celebrity profile for a few seconds). It's not shared, so not a Redis replacement.

**Q13. What is cache penetration?**
Repeated lookups of keys that don't exist, always missing to the DB. Cache the "not found" result briefly or use a Bloom filter.

**Q14. How do you pick a TTL?**
From the freshness requirement, shorter for volatile data, with jitter to avoid mass expiry.

**Q15. When should you *not* add a cache?**
When the DB already meets the latency and load targets with good indexes, or the data changes constantly and must be exact.

---

## 15. Practice Drills

For each, say: cache or not, what key, pattern, TTL / invalidation, and one failure risk. Answers below.

1. A product page on an e-commerce site: 50k reads/s, price changes a few times a day.
2. A bank account balance shown before a money transfer.
3. Live view counter on a viral video.

**Answers (one acceptable version)**
1. Cache-aside in Redis, key `product:{id}`, TTL ~60 s with jitter, delete on price change (via CDC). Images on a CDN. Risk: hot product → in-process cache + replicated keys; checkout re-reads the price from the DB.
2. Show it from a short-lived cache if you like, but the **transfer** must check the balance in the database inside a transaction. Never decide from the cache.
3. Write-behind style: increment a Redis counter (`INCR views:{videoId}`), flush to the DB every few seconds; losing a few counts is fine. Hot key → shard the counter (`views:{id}#0..N`) and sum on read.
