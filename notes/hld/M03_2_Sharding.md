# M03.2 · Sharding

**Module 3 of 12 · Thinking in Scale · Lesson 2 of 5** · Read 2 Jan 2027

> **Source:** Hello Interview course, Thinking in Scale → Sharding, summarised in my own words, plus the replication part of my earlier draft (F04), worked examples and interview Q&A.
>
> **The one thing to remember:** **don't shard until the numbers prove one database can't cope.** Then say four things: the **shard key** (matches the main query), **hash-based distribution** with consistent hashing, the **trade-off** (cross-shard queries, and how you avoid them), and **how you'll grow**.

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [One-Page Revision Map](#one-page-revision-map)
- [1. Why Shard](#1-why-shard)
- [2. Partitioning vs Sharding](#2-partitioning-vs-sharding)
- [3. Choosing the Shard Key](#3-choosing-the-shard-key)
- [4. Distribution Strategies: Range, Hash, Directory](#4-distribution-strategies-range-hash-directory)
- [5. Challenge: Hot Spots](#5-challenge-hot-spots)
- [6. Challenge: Cross-Shard Queries](#6-challenge-cross-shard-queries)
- [7. Challenge: Consistency Across Shards](#7-challenge-consistency-across-shards)
- [8. Each Shard Is Replicated](#8-each-shard-is-replicated)
- [9. Sharding in Real Databases](#9-sharding-in-real-databases)
- [10. Sharding in the Interview](#10-sharding-in-the-interview)
- [11. Worked Example: Social App](#11-worked-example-social-app)
- [12. Common Mistakes](#12-common-mistakes)
- [13. Interview Questions with Answers](#13-interview-questions-with-answers)
- [14. Practice Drills](#14-practice-drills)

---

## Quick Revision

| | |
|---|---|
| **Why** | One machine hits a ceiling: storage (even Aurora tops out ~256 TiB), write throughput, read throughput |
| **Partitioning** | Split a big table **inside one database** (by year, by hash). Smaller indexes, faster queries, easier maintenance |
| **Horizontal vs vertical** | Horizontal = split **rows** · vertical = split **columns** (hot columns vs big rarely-used ones) |
| **Sharding** | Horizontal partitioning **across machines**. Each shard is a full independent DB |
| **Two decisions** | **What** to shard by (shard key) + **how** to spread it (strategy) |
| **Good shard key** | High cardinality · even distribution · main queries hit **one** shard |
| **Good examples** | `user_id` for user-centric apps · `order_id` for orders |
| **Bad examples** | `is_premium` (2 values) · `country` (skewed) · `created_at` for a growing table (hot newest shard) |
| **Range** | ID or value ranges per shard. Range scans are easy; hot spots likely. Good for multi-tenant |
| **Hash (default)** | `hash(key) % N`. Even spread; `% N` breaks when N changes → **consistent hashing** |
| **Directory** | Lookup table key → shard. Most flexible, but an extra lookup on every request and a single point of failure. Rarely the interview answer |
| **Hot spots** | Celebrity keys, time-based keys → dedicated shard, compound key `hash(user_id + date)`, auto-splitting |
| **Cross-shard queries** | Scatter-gather to all shards = N× calls → cache, denormalize, precompute, or accept for rare admin queries |
| **Cross-shard transactions** | Avoid by keeping one entity's data on one shard · saga with compensations · eventual consistency. 2PC is slow and fragile |
| **Real DBs** | Cassandra, DynamoDB, MongoDB shard for you; Vitess / Citus for MySQL / Postgres; Spanner, Aurora |
| **#1 mistake** | Sharding before proving a single DB can't handle it |

---

## One-Page Revision Map

Everything in this note on one diagram. Revise from this; open the sections below only for what you can't explain.

```mermaid
flowchart LR
    R(("Sharding"))
    R --> C0["When"]
    C0 --> D0["Only after the numbers prove it<br/>Storage, write or read limit<br/>A tuned single DB goes far"]
    R --> C1["Partition vs shard"]
    C1 --> D1["Partition: inside one DB<br/>Shard: across many machines<br/>Horizontal = rows, vertical = columns"]
    R --> C2["Shard key"]
    C2 --> D2["High cardinality<br/>Even distribution<br/>Main query hits one shard<br/>user_id good, created_at bad"]
    R --> C3["Strategy"]
    C3 --> D3["Hash: default, even spread<br/>Range: range scans, hot spots<br/>Directory: flexible, extra hop"]
    R --> C4["Hot spots"]
    C4 --> D4["Celebrities, time-based keys<br/>Dedicated shard<br/>Compound key, auto split"]
    R --> C5["Cross-shard queries"]
    C5 --> D5["Scatter-gather is N times the cost<br/>Cache, denormalize, precompute<br/>Accept only for rare queries"]
    R --> C6["Consistency"]
    C6 --> D6["Keep an entity on one shard<br/>Saga with compensations<br/>Avoid 2PC"]
    R --> C7["Interview steps"]
    C7 --> D7["Prove the bottleneck<br/>Key from access pattern<br/>Hash + consistent hashing<br/>Trade-off and growth plan"]
    classDef cat fill:#3b3f8f,stroke:#7f77dd,color:#fff
    classDef det fill:#1f2937,stroke:#4b5563,color:#e5e7eb,text-align:left
    class C0,C1,C2,C3,C4,C5,C6,C7 cat
    class D0,D1,D2,D3,D4,D5,D6,D7 det
```

---

## 1. Why Shard

```mermaid
flowchart LR
    A["Growing app"] --> B["Vertical scaling<br/>bigger machine"]
    B --> C{"Still too much?<br/>storage, writes, reads"}
    C -- "No" --> D["Stay on one DB<br/>+ read replicas + cache"]
    C -- "Yes" --> E["Shard across machines"]
```

- First fix: **scale up** (more CPU, RAM, disk). Works for a long time.
- Eventually one machine hits its ceiling: storage (cloud DBs like Aurora max out around **256 TiB**), **write throughput**, or reads even with replicas.
- Then the only option left is to **split the data across machines**. That's sharding. It scales, but adds new problems: choosing the key, routing, hot spots, rebalancing.

---

## 2. Partitioning vs Sharding

People use the words loosely. What matters: **is the data on one machine or many?**

```mermaid
flowchart TB
    subgraph P["Partitioning: one machine"]
        T["orders table, 500M rows"] --> P1["orders_2025"]
        T --> P2["orders_2026"]
        T --> P3["orders_2027"]
    end
    subgraph S["Sharding: many machines"]
        RT["Router"] --> S1[("Shard 1<br/>own CPU, disk, connections")]
        RT --> S2[("Shard 2")]
        RT --> S3[("Shard 3")]
    end
```

**Partitioning (same database):** a 500M-row, 2 TB orders table makes "last month's orders" scan everything; indexes are huge; maintenance (vacuum, reindex) locks the whole table. Split it into partitions and a query touches only the relevant one.

| Type | Splits | Example |
|---|---|---|
| **Horizontal partitioning** | Rows | One partition per year of orders (same columns, fewer rows) |
| **Vertical partitioning** | Columns | Hot columns in one table, large rarely-read columns (descriptions, blobs) in another (same rows, fewer columns) |

**Sharding = horizontal partitioning across machines.** Each shard is an independent database with its own CPU, memory, storage and connection pool. Together they hold the full dataset, and both storage and throughput grow as you add shards.

---

## 3. Choosing the Shard Key

In interviews you'll say "I'll shard by *X*". Be ready to defend X.

```mermaid
flowchart TB
    K["Candidate shard key"] --> Q1{"Many unique values?"}
    Q1 -- "No, e.g. boolean" --> BAD["Reject"]
    Q1 -- "Yes" --> Q2{"Values spread evenly?"}
    Q2 -- "No, e.g. country" --> BAD
    Q2 -- "Yes" --> Q3{"Main queries hit one shard?"}
    Q3 -- "No" --> BAD
    Q3 -- "Yes" --> Q4{"New writes spread out?<br/>not all on the newest shard"}
    Q4 -- "No, e.g. created_at" --> BAD
    Q4 -- "Yes" --> GOOD["Good shard key"]
```

| Key | Verdict | Why |
|---|---|---|
| `user_id` (user-centric app) | 🟢 | Millions of values, spreads evenly, "this user's data" is one shard |
| `order_id` (orders table) | 🟢 | High cardinality, queries are per order, evenly spread over time |
| `chat_id` (messaging) | 🟢 | A conversation's messages stay together |
| `is_premium` | 🔴 | Only 2 shards possible; one holds almost everyone |
| `country` | 🔴 | 90% of users in one country → one giant shard |
| `created_at` (growing table) | 🔴 | All new writes hit the newest shard |

A bad key gives uneven data, **hot spots**, and queries that must hit **every** shard.

---

## 4. Distribution Strategies: Range, Hash, Directory

```mermaid
flowchart TB
    subgraph RANGE["Range"]
        R0["user_id"] --> R1["Shard 1: 1 to 1M"]
        R0 --> R2["Shard 2: 1M to 2M"]
        R0 --> R3["Shard 3: 2M to 3M"]
    end
    subgraph HASH["Hash (default)"]
        H0["hash(user_id) % 4"] --> H1["Shard 0"]
        H0 --> H2["Shard 1"]
        H0 --> H3["Shard 2"]
        H0 --> H4["Shard 3"]
    end
    subgraph DIR["Directory"]
        D0["request for user 87"] --> D1[("Lookup table<br/>user 87 is on shard 4")]
        D1 --> D2["Shard 4"]
    end
```

| | Range | Hash | Directory |
|---|---|---|---|
| How | Continuous value ranges per shard | `hash(key) % N` (or consistent hashing) | Lookup table / service: key → shard |
| Good | Simple; range scans hit one shard | **Even spread**; assumed by default | Most flexible: move any key anywhere, isolate heavy users |
| Bad | Real traffic isn't even across ranges (recent data is hot) | Range scans across keys hit all shards; `% N` remaps almost everything when N changes | Extra lookup on **every** request; the directory is a single point of failure |
| Best for | **Multi-tenant SaaS** (each company owns an ID range) | **Most systems: the default** | Special cases; rarely the interview answer |

### Why plain `hash % N` is a problem when you add a shard

```mermaid
flowchart LR
    subgraph N4["4 shards: hash % 4"]
        A1["user 42 → shard 2"]
        A2["user 99 → shard 3"]
        A3["user 123 → shard 3"]
    end
    subgraph N5["5 shards: hash % 5"]
        B1["user 42 → shard 2"]
        B2["user 99 → shard 4 (moved)"]
        B3["user 123 → shard 3"]
    end
    N4 -- "add one shard" --> N5
```

Going from `% 4` to `% 5` moves **most** keys to a different shard: a huge data migration. **Consistent hashing** (next lesson) moves only about 1/N of the keys. Say: *"hash-based, with consistent hashing so adding shards moves little data."*

---

## 5. Challenge: Hot Spots

One shard gets far more traffic than the rest, so it becomes the bottleneck and sharding's benefit is lost.

| Cause | Example |
|---|---|
| **Celebrity problem** | Sharded by `user_id`, one celebrity's shard gets 1000× the traffic (profile views, likes, messages). Even hashing can't fix a key that is simply busier |
| **Time-based key** | Sharded by date: every new write hits the newest shard; old shards only serve occasional history reads |

**Detect:** watch per-shard latency, CPU and request volume; one shard consistently higher = hot spot.

```mermaid
flowchart LR
    subgraph BAD["Hot spot"]
        T1["Celebrity traffic"] --> H1[("Shard 7<br/>overloaded")]
        N1["Everyone else"] --> H2[("Shards 1-6, 8<br/>mostly idle")]
    end
    subgraph FIX["Fixes"]
        T2["Celebrity traffic"] --> DS[("Dedicated<br/>celebrity shard")]
        T3["Very active user's data"] --> CK["Compound key<br/>hash(user_id + date)"] --> SPREAD[("Spread over<br/>several shards")]
    end
```

| Fix | How |
|---|---|
| **Dedicated shard for hot keys** | Move celebrity accounts to their own shard (a small directory of exceptions) |
| **Compound shard key** | `hash(user_id + date)` spreads one user's data across shards over time |
| **Dynamic splitting** | Some DBs split and move chunks automatically (MongoDB's balancer); Vitess supports online resharding but operators trigger it |
| **Cache** | For read-heavy hot keys, serve them from Redis / in-process cache (Caching lesson) |

---

## 6. Challenge: Cross-Shard Queries

A query that doesn't include the shard key must go to **every** shard and merge the answers (**scatter-gather**).

```mermaid
flowchart TB
    subgraph ONE["Aligned with the key: 1 shard"]
        Q1["Get profile of user 12345"] --> S1[("Shard 23")]
    end
    subgraph ALL["Not aligned: all 64 shards"]
        Q2["Top 10 posts globally"] --> SA[("Shard 1")]
        Q2 --> SB[("Shard 2")]
        Q2 --> SC[("... Shard 64")]
        SA --> M["Merge 64 answers"]
        SB --> M
        SC --> M
    end
```

64 network calls, and the response is as slow as the slowest shard.

| Fix | How | Fits |
|---|---|---|
| **Cache the result** | Compute once, cache for minutes | Leaderboards, trending, global stats (eventual consistency OK) |
| **Precompute with a background job** | Job aggregates across shards on a schedule | Trending posts, counts |
| **Denormalize** | Copy the needed data onto the shard that's queried | Frequent queries joining two entities |
| **Accept it** | Let rare queries be slow | Admin dashboards opened a few times a day |

**Interview signal:** if you're saying "query all shards and aggregate" for a **common** request, stop and rethink: cache, denormalize, precompute, or change the key.

---

## 7. Challenge: Consistency Across Shards

On one DB, "deduct stock + create order" is one transaction. If those rows live on different shards, there's no single transaction any more.

| Approach | How | Verdict |
|---|---|---|
| **Two-phase commit (2PC)** | A coordinator asks every shard to prepare, then commit | Correct, but slow and fragile; a failed coordinator or shard can leave everything stuck. Most production systems avoid it |
| **Design to avoid it** | Keep all of one entity's data on its shard (balance, history, profile on the user's shard) | **Best answer**: every transaction is single-shard |
| **Saga** | Sequence of local steps, each with a compensating action | For the cross-shard cases you can't avoid |
| **Eventual consistency** | Let copies converge | Denormalized counters (follower counts) |

### Saga example: transfer between users on different shards

```mermaid
sequenceDiagram
    participant O as Transfer orchestrator
    participant A as Shard 1 (user A)
    participant B as Shard 2 (user B)
    O->>A: deduct 500 from A
    A-->>O: ok
    O->>B: add 500 to B
    alt success
        B-->>O: ok, transfer done
    else step 2 fails
        B-->>O: failed
        O->>A: compensate: refund 500 to A
    end
```

**Rule of thumb:** if your design needs distributed transactions all the time, the shard key or shard boundaries are probably wrong.

---

## 8. Each Shard Is Replicated

(From my F04 draft.) Sharding splits data for **write scale and size**; **replication** copies each shard for **availability and read scale**. Real systems do both.

```mermaid
flowchart LR
    APP["App / router"] --> L1[("Shard 1 leader")]
    APP --> L2[("Shard 2 leader")]
    L1 --> F1a[("Shard 1 follower, zone B")]
    L1 --> F1b[("Shard 1 follower, zone C")]
    L2 --> F2a[("Shard 2 follower, zone B")]
    L2 --> F2b[("Shard 2 follower, zone C")]
```

- **Leader-follower:** writes go to the shard's leader; followers copy its log and can serve reads.
- **Sync vs async:** a synchronous follower means no data loss on failover but slower writes; async is faster but can lose the last few writes. Common: one sync follower, the rest async.
- **Replication lag:** a user may not see their own write on a follower → read their own data from the leader for a short time after writing (**read-your-writes**).
- **Failover:** detect the dead leader, promote the most up-to-date follower, redirect writes. Guard against **split brain** (two leaders) with quorum election and fencing tokens.

---

## 9. Sharding in Real Databases

You rarely build sharding yourself.

| Database | How it distributes | What you choose |
|---|---|---|
| **Cassandra** | Partitioner (Murmur3) + virtual nodes: a form of consistent hashing onto token ranges | Partition key |
| **DynamoDB** | Hashes the partition key to internal partitions; splits and merges them as they grow | Partition key (+ sort key) |
| **MongoDB** | Range-based chunks on the shard key (over the hash space if the key is hashed); a balancer splits and moves chunks | Shard key |
| **Vitess** (MySQL), **Citus** (Postgres) | Sharding layer in front of SQL: routing, cross-shard queries, resharding (Vitess resharding is operator-driven) | Sharding key |
| **Spanner, Aurora** | Distributed SQL with built-in scaling | Schema and keys |

In the interview, one line is enough: *"DynamoDB with `user_id` as the partition key"* or *"Postgres sharded with Citus on `user_id`."*

---

## 10. Sharding in the Interview

**When to bring it up:** only after capacity math shows a single DB won't cope.

| Limit | Example line |
|---|---|
| **Storage** | "500M users × 5 KB = 2.5 TB. One Postgres handles that today; at 10x growth we'd shard." |
| **Write throughput** | "50k writes/s at peak is too much for one primary, so we shard." |
| **Read throughput** | "Even with read replicas, 100M DAU making many queries needs the reads spread across shards." |

Formula: **identify the bottleneck → show why one DB can't scale → propose sharding.** The number one mistake is sharding before proving it's needed.

```mermaid
flowchart LR
    S0["Prove the bottleneck<br/>with numbers"] --> S1["1. Shard key<br/>from access patterns"]
    S1 --> S2["2. Strategy<br/>hash + consistent hashing"]
    S2 --> S3["3. Trade-offs<br/>cross-shard queries"]
    S3 --> S4["4. Growth<br/>start with N shards"]
```

What to say (social app):
1. **Key:** "Most queries are per user (their posts, followers, likes), so I'll shard by `user_id`."
2. **Strategy:** "Hash-based with consistent hashing, so users spread evenly."
3. **Trade-off:** "Global queries like trending posts would hit every shard, so a background job precomputes trending and we cache it."
4. **Growth:** "Start with 64 shards; consistent hashing means adding shards moves only a fraction of the data."

---

## 11. Worked Example: Social App

*100M users, 50k writes/s at peak (posts, likes, comments). Main screens: a user's profile and posts; a feed; a trending page.*

```mermaid
flowchart LR
    C["Clients"] --> API["API servers"]
    API --> RTR["Shard router<br/>consistent hash of user_id"]
    RTR --> S1[("Shard 1<br/>users, posts, likes")]
    RTR --> S2[("Shard 2")]
    RTR --> S64[("... Shard 64")]
    JOB["Trending job<br/>every minute"] --> S1
    JOB --> S2
    JOB --> S64
    JOB --> RD[("Redis<br/>trending cache")]
    API --> RD
```

- **Shard key `user_id`:** a user's profile, posts and likes they made live together → most requests hit one shard.
- **Trending:** scatter-gather once a minute in a job, not per request; readers get it from Redis.
- **Celebrities:** hot read traffic absorbed by the cache; if their writes are hot too, move them to a dedicated shard.
- **Follower counts:** denormalized counters updated asynchronously; eventual consistency is fine.
- **Each shard:** leader + 2 followers across zones.

---

## 12. Common Mistakes

| Mistake | Fix |
|---|---|
| Sharding with no numbers | Prove storage / write / read limits first |
| "Shard it" with no key | Name the key and justify it with the access pattern |
| Sharding by time, boolean or country | High-cardinality, evenly spread key aligned with queries |
| Plain `hash % N` with no growth plan | Consistent hashing |
| Directory-based sharding by default | Hash; a directory only for special cases |
| Scatter-gather on a common request | Cache, precompute, denormalize or rethink the key |
| Cross-shard transactions with 2PC everywhere | Keep an entity on one shard; saga when unavoidable |
| Forgetting replicas per shard | Leader + followers across zones |
| Ignoring celebrities | Dedicated shard, compound key, caching |

---

## 13. Interview Questions with Answers

**Q1. Partitioning vs sharding?**
Partitioning splits a table inside one database; sharding splits data across multiple machines, each an independent database.

**Q2. What makes a good shard key?**
High cardinality, even distribution, and alignment with the main queries so they hit one shard.

**Q3. Why is `created_at` a bad shard key for a growing table?**
All new writes land on the newest shard, creating a write hot spot while old shards sit idle.

**Q4. Range vs hash sharding?**
Range keeps ranges together (easy range scans) but usually creates hot spots; hash spreads load evenly but makes cross-key range queries hit every shard. Hash is the default.

**Q5. When is range sharding a good fit?**
Multi-tenant systems where each tenant owns a range and queries its own range.

**Q6. What's the problem with `hash(key) % N`?**
Changing N remaps most keys, forcing a massive data move. Consistent hashing limits movement to about 1/N.

**Q7. Why is directory-based sharding rarely the interview answer?**
Every request needs a lookup (extra latency) and the directory becomes a single point of failure.

**Q8. How do you handle a celebrity hot spot?**
Move hot keys to a dedicated shard, use a compound key to spread their data, and cache their hot reads.

**Q9. How do you avoid expensive cross-shard queries?**
Cache or precompute global results, denormalize data onto the queried shard, or accept the cost for rare queries.

**Q10. How do you do a transaction across two shards?**
Preferably avoid it by keeping an entity's data on one shard; otherwise a saga with compensating actions. 2PC is slow and can block on failures.

**Q11. How many shards do you start with?**
Enough for projected growth with headroom (e.g. 64 logical shards on fewer machines), so you can move shards to new machines instead of resharding.

**Q12. Does sharding replace replication?**
No. Sharding splits data for write scale and size; each shard is still replicated for availability and read scale.

**Q13. Which databases shard automatically?**
Cassandra, DynamoDB, MongoDB; Vitess and Citus add sharding to MySQL and Postgres; Spanner is distributed SQL.

**Q14. What's vertical partitioning?**
Splitting columns: frequently read columns in one table, large or rarely used ones in another.

**Q15. What's the most common sharding mistake in interviews?**
Sharding before showing that a single database (with indexes, replicas and caching) can't handle the load.

---

## 14. Practice Drills

For each: do you need to shard? If yes, key, strategy and one trade-off. Answers below.

1. A URL shortener: 100M new links/month, 10k redirects/s.
2. A chat app: 50B messages/day.
3. A B2B SaaS invoicing tool: 5,000 companies, each queries only its own invoices.
4. An e-commerce orders table: 20M orders/day, queried by order and by customer.

**Answers (one acceptable version)**
1. Storage: ~1.2B links/year × ~500 B ≈ 600 GB/year; reads mostly cached. One DB (plus cache and replicas) works for a while; shard by `short_code` (hash) when storage or writes demand it. Trade-off: "links by user" needs a secondary table or index keyed by user.
2. ~500k writes/s → definitely shard. Key `chat_id` (hash) so a conversation's messages are together; huge group chats bucketed by time (`chat_id + month`). Trade-off: "all chats for a user" needs a separate `chats_by_user` table.
3. Range or directory by `company_id` (multi-tenant): each company's data on one shard; move a giant customer to its own shard. Trade-off: cross-company reports are scatter-gather (run them in a warehouse).
4. ~230 writes/s average, high storage growth. Shard by `order_id` or `customer_id`; choose `customer_id` if "my orders" is the main screen, with order lookup via a small `order_id → customer_id` map (or encode the shard in the order ID). Trade-off: restaurant / seller views need a secondary index or a separate read model.
