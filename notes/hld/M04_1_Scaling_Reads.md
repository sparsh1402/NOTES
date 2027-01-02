# M04.1 · Scaling Reads (Pattern)

**Module 4 of 12 · Scaling Reads · Pattern lesson** · Written 2 Jan 2027

> **Source:** the Hello Interview lesson is Premium. This note follows its topic list (the problem; a three-stage solution: optimize the database, scale it horizontally, add caching; when to use it; four common deep dives) but the content is my own, from general knowledge, with links to my earlier notes.
>
> **The one thing to remember:** reads grow much faster than writes. Scale them **in order**, cheapest first: **(1) make the database do less work per read** (indexes, bigger box, denormalize / precompute), **(2) add more database copies** (read replicas, then sharding), **(3) stop hitting the database** (Redis cache, CDN). Say **why** each step is needed with a number before moving to the next.

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [One-Page Revision Map](#one-page-revision-map)
- [1. The Problem](#1-the-problem)
- [2. The Progression](#2-the-progression)
- [3. Stage 1: Optimize Within the Database](#3-stage-1-optimize-within-the-database)
- [4. Stage 2: Scale the Database Horizontally](#4-stage-2-scale-the-database-horizontally)
- [5. Stage 3: Add Caching Layers](#5-stage-3-add-caching-layers)
- [6. When to Use This Pattern (and When Not)](#6-when-to-use-this-pattern-and-when-not)
- [7. Deep Dive: Queries Get Slower as Data Grows](#7-deep-dive-queries-get-slower-as-data-grows)
- [8. Deep Dive: Millions of Reads for the Same Cached Item](#8-deep-dive-millions-of-reads-for-the-same-cached-item)
- [9. Deep Dive: Many Requests Rebuilding an Expired Entry](#9-deep-dive-many-requests-rebuilding-an-expired-entry)
- [10. Deep Dive: Updates That Must Be Visible Immediately](#10-deep-dive-updates-that-must-be-visible-immediately)
- [11. Worked Example: E-commerce Product Pages](#11-worked-example-e-commerce-product-pages)
- [12. How to Say It in the Interview](#12-how-to-say-it-in-the-interview)
- [13. Common Mistakes](#13-common-mistakes)
- [14. Interview Questions with Answers](#14-interview-questions-with-answers)
- [15. Practice Drills](#15-practice-drills)

---

## Quick Revision

| | |
|---|---|
| **Why** | Read:write is often 10:1, commonly 100:1+ (feeds, catalogues, video). One page load can be 100+ reads |
| **Stage 1: DB does less per read** | Right indexes (composite, covering) · bigger machine · denormalize / precompute (materialized views, counters) |
| **Stage 2: more DB copies** | **Read replicas** (async, replication lag) · **sharding** when data or load outgrows one primary |
| **Stage 3: skip the DB** | **Redis** cache-aside for hot objects and computed results · **CDN** for media and public responses |
| **Replica catch** | Lag → stale reads → read-your-own-writes from the leader |
| **Use when** | Read-heavy: feeds, product pages, profiles, URL redirects, news, search results |
| **Don't when** | Write-heavy, small scale, or every read must be the latest (balances, stock at checkout) |
| **Deep dive 1** | Slow queries as data grows → EXPLAIN, index, partition by time, archive, precompute, cursor pagination |
| **Deep dive 2** | One hot item, millions of reads → in-process cache, replicate the key, CDN, coalesce |
| **Deep dive 3** | Stampede on expiry → request coalescing, early refresh, serve stale while refreshing |
| **Deep dive 4** | Must see updates now → delete on write, read-your-own-writes, versioned keys / URLs, skip cache for that read |

---

## One-Page Revision Map

Everything in this note on one diagram. Revise from this; open the sections below only for what you can't explain.

```mermaid
flowchart LR
    R(("Scaling<br/>Reads"))
    R --> C0["Problem"]
    C0 --> D0["Read:write 10:1 to 100:1+<br/>One page = 100+ reads<br/>DB CPU and disk run out"]
    R --> C1["Stage 1: optimize DB"]
    C1 --> D1["Indexes: composite, covering<br/>Bigger machine<br/>Denormalize, materialized views"]
    R --> C2["Stage 2: more copies"]
    C2 --> D2["Read replicas, async lag<br/>Read-your-own-writes from leader<br/>Shard when one primary is too small"]
    R --> C3["Stage 3: skip the DB"]
    C3 --> D3["Redis cache-aside<br/>In-process for hot keys<br/>CDN for media and public pages"]
    R --> C4["When"]
    C4 --> D4["Feeds, catalogues, redirects, news<br/>Not for write-heavy or<br/>must-be-latest reads"]
    R --> C5["Deep dives"]
    C5 --> D5["Slow queries as data grows<br/>One hot item<br/>Stampede on expiry<br/>Updates visible immediately"]
    R --> C6["Say it"]
    C6 --> D6["Number first, then the cheapest fix<br/>Move to the next stage only when needed"]
    classDef cat fill:#3b3f8f,stroke:#7f77dd,color:#fff
    classDef det fill:#1f2937,stroke:#4b5563,color:#e5e7eb,text-align:left
    class C0,C1,C2,C3,C4,C5,C6 cat
    class D0,D1,D2,D3,D4,D5,D6 det
```

---

## 1. The Problem

- Opening a feed: dozens of posts, each needing metadata, author info, like counts and comment previews. **100+ reads for one screen**, while the user writes maybe once a day.
- Same imbalance everywhere: one tweet → thousands of reads; one product listing → hundreds of views; millions of video uploads → billions of views.
- Typical read:write ratio starts around **10:1** and often exceeds **100:1**.
- Past a point it's physics, not bugs: one machine has only so much CPU, memory and disk I/O.

---

## 2. The Progression

Go **cheapest and simplest first**, and only move on when numbers show the current stage isn't enough.

```mermaid
flowchart LR
    S1["Stage 1<br/>Optimize within the DB<br/>indexes, bigger box,<br/>denormalize, precompute"] --> S2["Stage 2<br/>Scale the DB horizontally<br/>read replicas,<br/>then sharding"]
    S2 --> S3["Stage 3<br/>External caching<br/>Redis, in-process,<br/>CDN"]
```

Interviewers like seeing this order: it shows you won't add Redis, replicas and shards for a load that a missing index explains.

---

## 3. Stage 1: Optimize Within the Database

### Indexing
The first fix for a slow read. (Full detail: [M02.4 · Database Indexing](#hld-m02-4).)
- Every important query gets an index tied to its endpoint.
- **Composite** index for filter + sort: `(user_id, created_at DESC)` for "my latest posts".
- **Covering** index for hot list screens, so the query never touches the table.
- Check with `EXPLAIN ANALYZE`: sequential scan on a big table = missing index.

### Hardware upgrades (vertical scaling)
- More RAM means more of the working set is cached in memory; faster SSDs and more CPUs help the rest.
- Often the cheapest step in engineering time ([M03.5 · Numbers to Know](#hld-m03-5)).

### Denormalization and precomputation
Make reads cheap by doing work at write time (or in the background).

```mermaid
flowchart LR
    subgraph SLOW["Computed on every read"]
        Q1["Feed request"] --> J["Join posts, users,<br/>likes, comments"] --> A1["200 ms"]
    end
    subgraph FAST["Precomputed"]
        W["On write or every minute"] --> MV[("Materialized view /<br/>counter columns")]
        Q2["Feed request"] --> MV --> A2["5 ms"]
    end
```

| Technique | Example |
|---|---|
| **Counter columns** | `posts.like_count` updated asynchronously instead of `COUNT(*)` per view |
| **Copied fields** | Store `author_name` on the post row for the feed (accept rename lag) |
| **Materialized view** | A precomputed "trending" or "top products" table refreshed every minute |
| **Precomputed feeds** | Fan-out on write: each user's feed list prepared ahead (covered with the feed problem) |

Trade-off: more storage and more complex writes; data can be briefly stale. See [M02.3 · Data Modeling](#hld-m02-3).

---

## 4. Stage 2: Scale the Database Horizontally

### Read replicas

```mermaid
flowchart LR
    APP["App servers"] -- "writes" --> L[("Leader")]
    L -- "async replication" --> R1[("Replica 1")]
    L -- "async replication" --> R2[("Replica 2")]
    L -- "async replication" --> R3[("Replica 3")]
    APP -- "reads" --> R1
    APP -- "reads" --> R2
    APP -- "reads" --> R3
```

- All writes go to the **leader**; replicas copy its log and serve **reads**. Read capacity grows roughly with the number of replicas.
- Simple to add; most databases and managed services support it directly.
- **The catch: replication lag.** Replicas are usually milliseconds to seconds behind.

```mermaid
sequenceDiagram
    participant U as User
    participant L as Leader
    participant R as Replica (1 s behind)
    U->>L: post a comment
    U->>R: reload the page
    R-->>U: comment missing (not replicated yet)
    Note over U,R: Fix: read this user's own data from the leader for a short time after they write
```

**Fixes for lag** (from [M03.4 · CAP Theorem](#hld-m03-4)): read-your-own-writes (route a user's own reads to the leader briefly), or only read from a replica that has caught up to the user's last write. For data that must always be current (balances, stock at checkout), read the leader.

### Sharding
When one primary can't hold the data or the load, split it ([M03.2 · Sharding](#hld-m03-2)).

| Kind | How | Example |
|---|---|---|
| **Functional split** | Separate databases per domain | Users DB, Orders DB, Catalogue DB |
| **Horizontal sharding** | Same table split by key | Posts sharded by `user_id` |

For reads, pick the shard key so the **main read** hits one shard; avoid scatter-gather on hot paths.

---

## 5. Stage 3: Add Caching Layers

(Full detail: [M03.1 · Caching](#hld-m03-1).)

```mermaid
flowchart LR
    U["User"] --> CDN["CDN edge<br/>images, video, public pages"]
    CDN --> APP["App server<br/>in-process cache<br/>for very hot keys"]
    APP --> RD[("Redis<br/>objects, computed results")]
    RD -. "miss" .-> DB[("DB + replicas")]
```

| Layer | Use for | Note |
|---|---|---|
| **Application-level cache (Redis)** | Hot objects (profiles, products), expensive computed results (feeds, trending) | Cache-aside, LRU + TTL, delete on write |
| **In-process cache** | Extremely hot keys, config | Seconds-long TTL; each server has its own copy |
| **CDN / edge** | Images, video, static assets, public cacheable API responses | Huge latency and bandwidth savings for far-away users |

A cache with a 95% hit ratio turns 100k reads/s into **5k** reads/s on the database.

---

## 6. When to Use This Pattern (and When Not)

```mermaid
flowchart TB
    Q{"Reads far above writes,<br/>and DB struggling or<br/>latency target missed?"}
    Q -- "No" --> N["Keep it simple:<br/>one DB, good indexes"]
    Q -- "Yes" --> Q2{"Must every read<br/>be the very latest?"}
    Q2 -- "Yes, e.g. balance,<br/>stock at checkout" --> L["Read from the leader<br/>cache only non-critical parts"]
    Q2 -- "No" --> Y["Apply the progression:<br/>indexes, replicas, cache, CDN"]
```

**Typical interview scenarios:** social feeds, product catalogues, user profiles, URL shortener redirects, news aggregators, search results, video metadata, leaderboards.

**When not to use it (or only partly):**
- **Write-heavy** systems (metrics ingestion, logging): the bottleneck is writes, a different pattern.
- **Small scale**: a few hundred reads/s on an indexed DB need nothing extra.
- **Strict freshness on every read**: money, inventory at purchase, seat booking. Cache the browse path, never the decision.

---

## 7. Deep Dive: Queries Get Slower as Data Grows

*"The table went from 10M to 1B rows and the query is now slow. What do you do?"*

```mermaid
flowchart TB
    S["Query slower as data grows"] --> E["EXPLAIN ANALYZE:<br/>seq scan or huge index scan?"]
    E --> I["Add or fix index<br/>composite, covering"]
    E --> P["Partition by time<br/>query touches recent partition only"]
    E --> A["Archive old rows<br/>to cold storage"]
    E --> PC["Precompute results<br/>materialized view, counters"]
    E --> PG["Cursor pagination<br/>instead of deep OFFSET"]
    E --> SH["Still too big: shard"]
```

| Cause | Fix |
|---|---|
| Missing / wrong index | Composite or covering index matched to the query |
| Scanning years of data for "recent" queries | Partition by month; queries hit one partition |
| Deep `OFFSET` pages | Cursor pagination |
| Aggregations on every request | Counters or materialized views refreshed in the background |
| Table simply too large for one node | Archive cold data; shard by the read key |

---

## 8. Deep Dive: Millions of Reads for the Same Cached Item

*"A celebrity post / viral product gets millions of reads per second. Redis is in front. What breaks?"*

Even with a cache, **one key lives on one Redis node**, which can be overwhelmed (a hot key).

```mermaid
flowchart LR
    T["Millions of reads/s"] --> LC["In-process cache<br/>2-5 s TTL on every app server"]
    LC -- "miss" --> PICK["Pick a random replica key"]
    PICK --> K1[("post:42 copy 1")]
    PICK --> K2[("post:42 copy 2")]
    PICK --> K3[("post:42 copy 3")]
    T -. "public content" .-> CDN["CDN caches the response"]
```

| Fix | How |
|---|---|
| **In-process cache** | Each app server keeps the hot value for a few seconds: most reads never leave the server |
| **Replicate the hot key** | Store N copies on different Redis nodes; read a random one |
| **CDN** | If the content is public, cache the whole response at the edge |
| **Request coalescing** | If many servers miss at once, only one fetches |

---

## 9. Deep Dive: Many Requests Rebuilding an Expired Entry

*"The cached homepage expires and thousands of requests hit the DB at once."* This is the **cache stampede** ([M03.1](#hld-m03-1)).

```mermaid
sequenceDiagram
    participant R1 as Request 1
    participant R2 as Requests 2..1000
    participant C as Cache
    participant D as DB
    R1->>C: miss, take lock
    R2->>C: miss, lock busy, wait (or get stale value)
    R1->>D: rebuild once
    D-->>R1: value
    R1->>C: store value, release lock
    C-->>R2: serve new value
```

| Fix | How |
|---|---|
| **Request coalescing (single flight)** | One request rebuilds; others wait for its result (in-process or a short Redis lock) |
| **Serve stale while refreshing** | Keep returning the old value until the new one is ready |
| **Early / probabilistic refresh** | Refresh hot keys a little before they expire |
| **Background refresh** | A job rewrites hot keys on a schedule; nothing expires under load |
| **TTL jitter** | Stop many keys expiring at the same moment |

---

## 10. Deep Dive: Updates That Must Be Visible Immediately

*"A seller changes a price. Users must see it right away, but we cache product pages."*

```mermaid
flowchart TB
    W["Seller updates price"] --> DB[("DB commit")]
    DB --> DEL["Delete cache key<br/>product:123"]
    DB --> CDC["CDC event"] --> INV["Invalidate other caches<br/>and purge CDN path"]
    DB --> VER["Bump version<br/>product:123:v8 / image?v=8"]
    U["Seller views own page"] --> LEAD["Read from leader<br/>read-your-own-writes"]
```

| Technique | When |
|---|---|
| **Delete the key on write** (cache-aside) | Default; next read loads the new value |
| **CDC-driven invalidation** | Many services or caches hold the data |
| **Versioned keys / URLs** (`product:123:v8`, `logo.png?v=8`) | CDN and browser caches you can't purge instantly; new version = new URL |
| **CDN purge API** | Public pages cached at the edge |
| **Read-your-own-writes** | The person who changed it must see it at once |
| **Bypass the cache for this read** | Truly critical reads (checkout price, stock) go to the primary |
| **Short TTL** | Bound the damage if an invalidation is missed |

Be honest in the interview: **instant global freshness and heavy caching pull against each other**; you choose per data path.

---

## 11. Worked Example: E-commerce Product Pages

*100M product views/day, peak 20k reads/s; ~50k price/stock updates/day; p99 page load < 200 ms.*

```mermaid
flowchart LR
    U["Shoppers"] --> CDN["CDN<br/>images, static assets"]
    U --> LB["Load balancer"] --> API["Product API<br/>in-process cache for hot items"]
    API --> RD[("Redis<br/>product:id, TTL 5 min")]
    API -- "miss" --> REP[("Read replicas")]
    SELLER["Seller updates"] --> PRI[("Primary DB")]
    PRI --> REP
    PRI --> CDC["CDC stream"] --> RD
    CHECKOUT["Checkout"] --> PRI
```

- **Numbers first:** 20k reads/s vs ~0.6 writes/s: extremely read-heavy.
- **Stage 1:** product lookups by primary key; listing pages use composite indexes `(category_id, popularity DESC)`.
- **Stage 2:** 3 read replicas serve cache misses.
- **Stage 3:** Redis cache-aside, 95%+ hit rate → ~1k reads/s reach replicas; images on CDN; a viral product gets a 5 s in-process cache.
- **Freshness:** price change → CDC deletes `product:{id}`; **checkout reads the primary**, never the cache.

---

## 12. How to Say It in the Interview

```mermaid
flowchart LR
    A["1. Show read-heavy<br/>with numbers"] --> B["2. Stage 1<br/>indexes, precompute"]
    B --> C["3. Stage 2<br/>read replicas + lag plan"]
    C --> D["4. Stage 3<br/>Redis, CDN"]
    D --> E["5. One deep dive<br/>hot key, stampede,<br/>or freshness"]
```

> *"Reads are ~20k/s against ~1 write/s, so this is read-heavy. First, the product lookup is a primary-key read and listings use a composite index. Misses go to read replicas; for a user's own changes I read the leader. In front I'd put Redis cache-aside with a 5-minute TTL and delete-on-write via CDC, images on a CDN. A viral product is a hot key, so I'd add a short in-process cache and request coalescing."*

---

## 13. Common Mistakes

| Mistake | Fix |
|---|---|
| Jumping straight to Redis / sharding | Indexes and replicas first; justify each stage with a number |
| Read replicas with no word on lag | Read-your-own-writes; leader for critical reads |
| Caching money or stock decisions | Cache browsing; read the primary for the decision |
| "Add a cache" with no key, TTL or invalidation | Name all three |
| Ignoring hot keys | In-process cache, replicated keys, CDN |
| Treating every read as needing fresh data | Decide freshness per data path |
| Sharding to scale reads when replicas + cache would do | Shard for data size or write load |

---

## 14. Interview Questions with Answers

**Q1. What's the order for scaling reads?**
Optimize the database (indexes, hardware, precompute), then add read replicas and shard if needed, then add caches and a CDN.

**Q2. Why not start with a cache?**
A missing index or an expensive query is cheaper to fix, and a cache adds invalidation and consistency problems.

**Q3. What do read replicas cost you?**
Replication lag (stale reads) and some operational overhead; writes still go to one leader.

**Q4. How do you handle stale reads from replicas?**
Read-your-own-writes (route a user's own reads to the leader briefly), read only from a replica caught up to their write, and read the leader for critical data.

**Q5. What is denormalization for reads?**
Storing precomputed or copied data (counters, author names, materialized views) so reads avoid joins and aggregations.

**Q6. When do you shard instead of adding replicas?**
When the data no longer fits one primary or writes exceed it; replicas only scale reads.

**Q7. A single cached item gets millions of reads per second. What do you do?**
In-process cache on app servers, replicate the key across Redis nodes, serve public content from a CDN, and coalesce misses.

**Q8. How do you stop a cache stampede?**
Request coalescing, serving stale while refreshing, early or background refresh, TTL jitter.

**Q9. A price update must show immediately. How?**
Delete the cache key on write (via CDC if many caches), version keys or URLs for CDN assets, read-your-own-writes for the seller, and read the primary at checkout.

**Q10. When is the scaling-reads pattern the wrong tool?**
Write-heavy workloads, small scale, or reads that must always be the latest.

**Q11. A query got slow as the table grew. First step?**
Run `EXPLAIN ANALYZE` to see whether it's scanning; then fix the index, partition by time, archive old data or precompute.

**Q12. What's a materialized view?**
A stored result of a query (e.g. top products) refreshed periodically or on change, so reads are a simple lookup.

---

## 15. Practice Drills

For each, walk through the three stages and pick one deep dive. Answers below.

1. A news site: 50M article views/day, articles rarely change after publishing, breaking news spikes.
2. A user profile service: 30k reads/s, users edit their profile occasionally and expect to see the change at once.
3. A leaderboard for a mobile game: 10M players, top 100 shown on every app open.

**Answers (one acceptable version)**
1. Index by `published_at` / category; read replicas; Redis for article bodies and the front page; **CDN for whole article pages** (public, rarely change). Deep dive: breaking news = hot key + stampede → CDN + request coalescing + early refresh.
2. Primary-key reads; replicas; Redis `user:{id}` cache-aside, delete on edit. Deep dive: immediate visibility → read-your-own-writes from the leader for the editing user.
3. Don't compute top 100 from the DB per open: Redis sorted set updated on score changes (or a job every few seconds); top 100 cached in-process for a few seconds (hot key). Deep dive: millions of reads of the same key.
