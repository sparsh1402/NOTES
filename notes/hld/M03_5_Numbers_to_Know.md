# M03.5 · Numbers to Know

**Module 3 of 12 · Thinking in Scale · Lesson 5 of 5** · Written 2 Jan 2027

> **Source:** the Hello Interview lesson is Premium, so this note follows its topic list (modern hardware limits; caches, databases, app servers, message queues; cheat sheet; common mistakes; cost) but the content is my own, from general knowledge and the classic "latency numbers" references. It also folds in my earlier estimation draft (F02). **All numbers are ballpark planning figures, not benchmarks.** Round them, state them, move on.
>
> **The one thing to remember:** **modern hardware is much bigger than old textbooks assume.** One good database or Redis node handles far more than most candidates think. Use numbers to **avoid over-engineering** (sharding, queues, caches) as much as to justify it.

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [One-Page Revision Map](#one-page-revision-map)
- [1. Why Numbers Matter (and Why Old Ones Hurt)](#1-why-numbers-matter-and-why-old-ones-hurt)
- [2. The Latency Ladder](#2-the-latency-ladder)
- [3. Modern Hardware Limits](#3-modern-hardware-limits)
- [4. Component Numbers: Cache, Database, App Server, Queue](#4-component-numbers-cache-database-app-server-queue)
- [5. Scale Thresholds: When Each Tool Earns Its Place](#5-scale-thresholds-when-each-tool-earns-its-place)
- [6. Estimation Toolkit](#6-estimation-toolkit)
- [7. Worked Examples](#7-worked-examples)
- [8. Common Mistakes in Interviews](#8-common-mistakes-in-interviews)
- [9. What About Cost?](#9-what-about-cost)
- [10. Cheat Sheet](#10-cheat-sheet)
- [11. Interview Questions with Answers](#11-interview-questions-with-answers)
- [12. Drills](#12-drills)
- [13. Free Resources](#13-free-resources)

---

## Quick Revision

| | |
|---|---|
| **Memory vs disk vs network** | RAM ~100 ns · SSD read ~100 µs · same-datacenter round trip ~0.5 ms · cross-continent ~100-150 ms |
| **One big server** | ~100+ vCPUs, hundreds of GB to several TB of RAM, fast NVMe SSDs, 10-25+ Gbps network |
| **Redis node** | ~100k+ ops/s, sub-ms latency, tens to hundreds of GB in memory |
| **Single Postgres / MySQL** | Tens of TB of data · ~tens of thousands of simple indexed reads/s · thousands to ~10k+ writes/s · indexed lookups in ~1-10 ms |
| **App server** | ~1k-10k+ simple req/s · many thousands of open connections · CPU usually runs out first |
| **Kafka** | Hundreds of MB/s per broker; ~hundreds of thousands to ~1M small messages/s per cluster is routine · ms latency · days-weeks of retention |
| **Per day → per second** | 1M/day ≈ 10/s · 100M/day ≈ 1k/s · 1B/day ≈ 10k/s (divide by 10⁵) |
| **Shard when** | Data heads past ~tens of TB, or sustained writes beyond what one primary handles (~10k+/s) |
| **Cache when** | Reads exceed what the DB serves comfortably, or the latency target is below DB latency |
| **Big mistakes** | Sharding 2 TB · "DB reads take 100 ms" · Kafka + sharding for 1k writes/s |
| **Cost** | Bigger machines are often cheaper than the engineering time of a distributed design |

---

## One-Page Revision Map

Everything in this note on one diagram. Revise from this; open the sections below only for what you can't explain.

```mermaid
flowchart LR
    R(("Numbers<br/>to Know"))
    R --> C0["Latency ladder"]
    C0 --> D0["RAM 100 ns, SSD 100 us<br/>Same DC round trip 0.5 ms<br/>Cross-continent 100-150 ms"]
    R --> C1["One server"]
    C1 --> D1["100+ vCPUs<br/>Hundreds of GB to TBs of RAM<br/>10-25+ Gbps network"]
    R --> C2["Cache"]
    C2 --> D2["Redis 100k+ ops/s per node<br/>Sub-ms reads<br/>Tens to hundreds of GB"]
    R --> C3["Database"]
    C3 --> D3["Single Postgres: tens of TB<br/>Tens of k reads/s, ~10k writes/s<br/>Indexed lookup 1-10 ms"]
    R --> C4["App server and queue"]
    C4 --> D4["App: 1k-10k+ req/s<br/>Kafka: hundreds of MB/s per broker<br/>Millisecond latency"]
    R --> C5["Estimation"]
    C5 --> D5["Divide per-day by 100,000<br/>Peak = 2-10x average<br/>Storage x 3 for replicas"]
    R --> C6["Mistakes"]
    C6 --> D6["Sharding too early<br/>Overestimating latency<br/>Over-engineering writes"]
    R --> C7["Cost"]
    C7 --> D7["Bigger box often cheaper<br/>than distributed complexity"]
    classDef cat fill:#3b3f8f,stroke:#7f77dd,color:#fff
    classDef det fill:#1f2937,stroke:#4b5563,color:#e5e7eb,text-align:left
    class C0,C1,C2,C3,C4,C5,C6,C7 cat
    class D0,D1,D2,D3,D4,D5,D6,D7 det
```

---

## 1. Why Numbers Matter (and Why Old Ones Hurt)

- Design choices (shard or not, cache or not, queue or not) depend on **what one machine can handle**.
- Hardware keeps getting bigger and faster. Numbers from older books (a database that "can only handle 1,000 writes/s", servers with "8 GB of RAM") are often **off by 10x or more**.
- A candidate using outdated limits over-engineers: shards a 2 TB table, adds Kafka for a few hundred writes a second. Interviewers notice; it signals book knowledge without hands-on experience.
- Good candidates use numbers in **both directions**: to justify complexity **and** to say *"one Postgres handles this; no sharding needed yet."*

```mermaid
flowchart LR
    N["Estimate the load"] --> Q{"Fits one well-sized<br/>machine or DB?"}
    Q -- "Yes" --> S["Keep it simple<br/>replicas + cache if needed"]
    Q -- "No" --> D["Now justify sharding,<br/>queues, more caches"]
```

---

## 2. The Latency Ladder

Orders of magnitude, from the classic "latency numbers every programmer should know", updated to be roughly right today.

```mermaid
flowchart LR
    A["L1 cache<br/>~1 ns"] --> B["RAM<br/>~100 ns"] --> C["SSD random read<br/>~100 us"] --> D["Same-DC round trip<br/>~0.5 ms"] --> E["Cross-AZ<br/>~1-2 ms"] --> F["HDD seek<br/>~10 ms"] --> G["Cross-continent<br/>~100-150 ms"]
```

| Operation | Time | Takeaway |
|---|---|---|
| L1 / L2 cache | ~1-5 ns | Free |
| Main memory | ~100 ns | In-process cache is essentially free |
| Read 1 MB sequentially from RAM | ~10-100 µs | |
| SSD random read | ~100 µs | ~1,000x slower than RAM |
| Read 1 MB sequentially from SSD | ~0.2-1 ms | SSDs stream at GB/s |
| Round trip inside a data centre (same AZ) | ~0.5 ms | One Redis call ≈ 0.5-1 ms end to end |
| Round trip across availability zones | ~1-2 ms | Multi-AZ replication costs a little |
| HDD seek | ~10 ms | Why HDDs are for archives |
| Cross-continent round trip (India ↔ US) | ~150-250 ms | Keep cross-region calls out of the request path |

**Rules of thumb:** memory ≫ SSD ≫ network hop ≫ cross-region. Each network hop in a request costs about a millisecond; a cross-region hop costs a hundred.

---

## 3. Modern Hardware Limits

What a single large cloud server offers today (ballpark):

| Resource | One big machine | Meaning for design |
|---|---|---|
| **CPU** | ~64-192 vCPUs | One app server or DB can do a lot of parallel work |
| **Memory** | Hundreds of GB common; several TB on memory-optimized machines | Whole working sets, even whole databases, can sit in RAM |
| **Disk** | Many TB of NVMe SSD per machine; GB/s throughput | Tens of TB on one DB node is realistic |
| **Network** | 10-25+ Gbps per machine (more on large instances) | ~1-3 GB/s per machine before the network is the limit |

**Consequence:** "it won't fit on one machine" should come from arithmetic, not instinct.

---

## 4. Component Numbers: Cache, Database, App Server, Queue

```mermaid
flowchart LR
    C["Client"] --> APP["App server<br/>1k-10k+ req/s"]
    APP --> RD[("Redis<br/>100k+ ops/s, sub-ms")]
    APP --> PG[("Postgres<br/>tens of k reads/s<br/>~10k writes/s, 1-10 ms")]
    APP --> K[["Kafka<br/>hundreds of MB/s per broker"]]
```

### Caching (Redis / Memcached)
| | Ballpark |
|---|---|
| Throughput | ~100k+ ops/s per node (more with pipelining / multi-threaded engines) |
| Latency | Sub-millisecond inside the server; ~0.5-1 ms end to end in the same zone |
| Memory | Tens to hundreds of GB per node; clusters go to TBs |

**Interview use:** one Redis node often covers an entire product's hot reads. A cluster is for memory size or hot-key spreading, not because "Redis is slow".

### Databases (single Postgres / MySQL primary on good hardware)
| | Ballpark |
|---|---|
| Storage | Comfortable into **tens of TB** (managed services go to ~100+ TB) |
| Reads | **Tens of thousands** of simple indexed reads/s (more with read replicas) |
| Writes | **Thousands to ~10k+** simple writes/s (batching raises it) |
| Latency | **~1-10 ms** for an indexed lookup; complex joins / aggregations much more |
| Connections | Hundreds to a few thousand (use a connection pool such as PgBouncer) |

**Interview use:** 2-5 TB and a few thousand writes/s **fit on one primary** with replicas. Sharding starts to make sense well beyond that.

### Application servers
| | Ballpark |
|---|---|
| Requests | ~1k-10k+ req/s for simple handlers (less for heavy CPU work) |
| Connections | Tens of thousands of concurrent connections (WebSockets: 50k-100k+ per server with tuning) |
| Memory | Rarely the limit; CPU or downstream calls usually are |

**Interview use:** servers are stateless, so scale horizontally behind a load balancer; you rarely need to estimate them precisely: peak req/s ÷ ~5k per server, plus headroom.

### Message queues (Kafka)
| | Ballpark |
|---|---|
| Throughput | Hundreds of MB/s per broker; a modest cluster handles hundreds of thousands to ~1M small messages/s |
| Latency | A few ms end to end |
| Retention | Days to weeks, TBs per broker |
| Parallelism | Partitions × consumers; one partition ≈ one consumer in a group |

**Interview use:** Kafka is for **decoupling, buffering and fan-out**, not because one DB "can't take" a few thousand writes.

---

## 5. Scale Thresholds: When Each Tool Earns Its Place

```mermaid
flowchart TB
    S{"What grows?"}
    S -- "Reads, beyond tens of k/s<br/>or latency target under ~5 ms" --> CA["Add a cache<br/>and read replicas"]
    S -- "Data, toward tens of TB" --> SH["Plan sharding"]
    S -- "Writes, sustained 10k+/s" --> SW["Shard or use a write-optimized store<br/>Cassandra, batching"]
    S -- "Spiky work, slow consumers,<br/>many subscribers" --> Q["Add a queue / log<br/>Kafka, SQS"]
    S -- "Users far away" --> CDN["CDN, regional deployment"]
```

| Signal | Probably fine on one | Time to scale out |
|---|---|---|
| Data size | Up to a few TB | Tens of TB and growing fast |
| Writes | Up to a few thousand/s | ~10k+/s sustained |
| Reads | Tens of thousands/s with replicas | Beyond that, or sub-ms targets → cache |
| Message rate | Hundreds/s can go straight to the DB | Spikes, fan-out, replay needs → queue |

---

## 6. Estimation Toolkit

(From my F02 draft.)

### Conversions

| Fact | Value |
|---|---|
| Seconds per day | 86,400 → use **10⁵** |
| Seconds per month | ~2.6M |
| Seconds per year | ~3 × 10⁷ |
| 1M per day | ~10/s |
| 1B per day | ~10k/s |
| KB, MB, GB, TB, PB | 10³, 10⁶, 10⁹, 10¹², 10¹⁵ bytes |

### Sizes

| Item | Size |
|---|---|
| int / long / timestamp | 4 / 8 / 8 B |
| UUID | 16 B binary, 36 B as text |
| A typical row (ids, timestamps, short text) | ~100-500 B |
| A post with metadata | ~1 KB |
| Compressed photo | ~200 KB - 2 MB (use 500 KB) |
| 1 minute of HD video | ~10-50 MB |

### Availability

| SLA | Downtime / month |
|---|---|
| 99% | ~7 h |
| 99.9% | ~43 min |
| 99.99% | ~4.3 min |
| 99.999% | ~26 s |

### The method

```mermaid
flowchart LR
    A["Events per day"] --> B["Per second:<br/>divide by 100,000"]
    B --> C["Peak:<br/>x 2-5, x 10 for sales"]
    C --> D["Storage:<br/>size x count x retention x 3"]
    D --> E["Compare with<br/>component limits"]
    E --> F["Decision:<br/>simple or scale out"]
```

```
avg QPS      = events per day / 100,000
peak QPS     = avg × peak factor (say why)
storage      = writes/day × bytes × retention days × 3 (replicas)
servers      = peak QPS / per-server QPS × ~1.3 headroom
drain time   = items / (workers × items per worker per second)
DB load      = reads × (1 − cache hit ratio)
```

Only do the math when the answer could change the design (Module 1).

---

## 7. Worked Examples

**1. Is sharding needed? (user profiles)**
500M users × 5 KB = **2.5 TB**. Fits one Postgres with replicas. *"No sharding yet; revisit past ~10x growth."*

**2. Is a cache needed? (product pages)**
50k reads/s at peak. A single primary plus a few replicas might manage it, but a Redis layer with a 95% hit rate cuts DB reads to **2.5k/s** and gives ~1 ms latency. *"Cache: yes, for latency and headroom."*

**3. Is Kafka needed? (order events)**
1M orders/day ≈ **10/s**, peak ~50/s. The DB can take that directly. Use a queue only for **decoupling** (notify restaurant, send emails) and retries, not for throughput.

**4. Fan-out time (price-drop alerts, from my baseline)**
5M pushes ÷ (50 workers × 1k/s each) = **100 s**. *"Alerts within a few minutes is the right NFR; milliseconds is impossible and unnecessary."*

**5. Location ingest (ride-hailing)**
500k drivers × 1 update / 4 s = **125k writes/s**. Beyond one SQL primary → in-memory store (Redis geo) partitioned by region.

---

## 8. Common Mistakes in Interviews

```mermaid
flowchart TB
    M1["Premature sharding<br/>2 TB is sharded"] --> F1["Show the math first<br/>one DB handles tens of TB"]
    M2["Overestimating latency<br/>DB read = 100 ms"] --> F2["Indexed read ~1-10 ms<br/>Redis ~1 ms"]
    M3["Over-engineering writes<br/>Kafka + shards for 1k/s"] --> F3["One primary handles<br/>thousands of writes/s"]
```

| Mistake | Reality | Say instead |
|---|---|---|
| **Premature sharding** | A single modern DB holds tens of TB | "2.5 TB fits on one primary; I'd shard only past ~tens of TB or ~10k writes/s." |
| **Overestimating latency** | Indexed DB read ~1-10 ms; Redis ~1 ms; same-DC hop ~0.5 ms | "Three hops and a DB read is ~10-20 ms, well within a 200 ms target." |
| **Over-engineering for writes** | Thousands of writes/s is normal for one primary; batching helps | "50 writes/s goes straight to Postgres; a queue only for async side effects." |
| **Using numbers with no conclusion** | Numbers only matter if they change a choice | End every number with "so ..." |
| **Precise arithmetic** | Nobody grades 86,400 vs 100,000 | Round aggressively |

---

## 9. What About Cost?

- Interviews rarely ask for exact prices, but cost is a valid **trade-off argument**.
- **Vertical scaling is often the cheaper option**: one bigger database costs less than the engineering time to build and operate sharding, cross-shard queries and resharding.
- Things that genuinely cost a lot at scale: **egress bandwidth** (video, images → CDN), **storing raw data forever** (→ tiering to object storage, TTLs), and **over-provisioned clusters** nobody needed.
- Interview line: *"A larger instance is cheaper than sharding complexity at this size; we'll shard when the data approaches tens of TB."*

---

## 10. Cheat Sheet

| Thing | Number to say |
|---|---|
| RAM access | ~100 ns |
| SSD read | ~100 µs |
| Same-DC round trip | ~0.5 ms |
| Cross-region round trip | ~100-150 ms |
| Redis op | ~1 ms end to end, 100k+ ops/s per node |
| Indexed DB read | ~1-10 ms |
| Single Postgres | tens of TB, tens of k reads/s, ~10k writes/s |
| App server | ~1k-10k+ req/s |
| WebSocket server | ~50k-100k+ connections |
| Kafka broker | hundreds of MB/s |
| Server RAM | hundreds of GB to TBs |
| Network per server | 10-25+ Gbps |
| 1B/day | ~10k/s |
| 99.99% | ~4 min down per month |

---

## 11. Interview Questions with Answers

**Q1. Why do outdated numbers hurt in an interview?**
They make you over-engineer (sharding, queues) for loads one modern machine handles, which suggests you haven't worked with current systems.

**Q2. How much data can a single Postgres instance hold comfortably?**
Tens of TB on modern hardware; managed services go higher.

**Q3. How many writes per second can one primary handle?**
Thousands to around ten thousand simple writes per second, more with batching. Beyond that you shard or use a write-optimized store.

**Q4. How fast is an indexed database read vs a Redis read?**
DB: roughly 1-10 ms. Redis: around 1 ms end to end, sub-ms inside the server.

**Q5. 2.5 TB of user data: shard or not?**
Not yet. It fits on one primary with replicas; shard when growth heads toward tens of TB or writes exceed a primary.

**Q6. When does a cache earn its place?**
When reads exceed what the DB serves comfortably, queries are expensive, or the latency target is below what the DB can deliver.

**Q7. Is Kafka needed for 100 events per second?**
Not for throughput. Use it only for decoupling, buffering spikes, fan-out to many consumers, or replay.

**Q8. How many WebSocket connections per server?**
Tens of thousands to 100k+ with tuning, so a few dozen servers cover millions of connected users.

**Q9. How long is a cross-region round trip?**
About 100-150 ms (more across very long distances), so keep it out of the synchronous request path.

**Q10. How do you check a latency NFR is achievable?**
Add up the hops: a few ~1 ms network hops, a ~1 ms cache read or ~5 ms DB read, plus processing. If that's well under the target, it's achievable.

**Q11. Vertical or horizontal scaling first?**
Vertical first when it fits: simpler and often cheaper. Go horizontal when one machine can't hold the data or load, or for availability.

**Q12. What's one cost argument you can make in an interview?**
A bigger instance is cheaper than the people-time of operating a sharded system at this size.

---

## 12. Drills

Decide "one machine is fine" vs "scale out", with the number. Answers below.

1. 100M users × 2 KB profile. Shard?
2. 20k profile reads/s at peak, 99% cacheable. Cache?
3. IoT: 1M devices, one reading every 10 s. One Postgres?
4. Chat: 5M concurrent users on WebSockets. How many servers?
5. Logging 500 events/s. Kafka?

**Answers**
1. 200 GB: one primary + replicas, no sharding.
2. Yes, Redis: DB load drops to 200 reads/s and latency to ~1 ms. (One DB with replicas could survive 20k/s, but the cache is cheap and fast.)
3. 100k writes/s → beyond one SQL primary. Write-optimized store (Cassandra / time-series DB) partitioned by device, or batch writes.
4. At ~100k connections per server: ~50 servers, plus headroom → ~70.
5. Not for throughput (a DB or log file takes it). Use it if several consumers need the stream or you need replay.

---

## 13. Free Resources

- **"Latency Numbers Programmer Should Know" (ByteByteGo, System Design Crash Course #1)** on YouTube: a short visual walk through the latency ladder.
- **Jeff Dean's "Latency Numbers Every Programmer Should Know"** GitHub gist (the original list; some numbers are dated, but the ratios still hold).
- **Hello Interview's free YouTube mock interviews**: watch how they drop numbers into a design in one sentence.
