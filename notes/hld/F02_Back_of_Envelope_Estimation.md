# F02 · Back-of-Envelope Estimation

**Phase 1 · Week 1 · Foundations**

> **Why this matters for me:** in the baseline round I never computed QPS, storage or worker counts, so every latency target was a guess. Estimation is not about exact numbers. It is about finding the **one number that forces a design decision**.

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [1. What Estimation Is For](#1-what-estimation-is-for)
- [2. Numbers to Memorize](#2-numbers-to-memorize)
- [3. The 5-Step Method](#3-the-5-step-method)
- [4. Formulas](#4-formulas)
- [5. Worked Example: Price-Drop Alerts (Redo)](#5-worked-example-price-drop-alerts-redo)
- [6. Worked Example: Photo Sharing App](#6-worked-example-photo-sharing-app)
- [7. Turning Numbers into Decisions](#7-turning-numbers-into-decisions)
- [8. How to Say It in the Interview](#8-how-to-say-it-in-the-interview)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions with Answers](#10-interview-questions-with-answers)
- [11. Drills (10)](#11-drills-10)

---

## Quick Revision

| | |
|---|---|
| **Seconds per day** | 86,400 → use **10⁵** |
| **Per day → per second** | 1M/day ≈ 10/s · 100M/day ≈ 1k/s · 1B/day ≈ 10k/s |
| **Peak** | avg × 2-5 (daily pattern), × 10 for sales or viral events. Say why |
| **Storage** | items/day × size × retention days × 3 (replication) |
| **Servers / workers** | peak load ÷ capacity of one box, + headroom |
| **Fan-out time** | total sends ÷ (workers × sends per worker per second) |
| **Units** | KB 10³ · MB 10⁶ · GB 10⁹ · TB 10¹² · PB 10¹⁵ |
| **Rough box capacity** | App server ~1-5k req/s · Postgres ~1-5k writes/s, ~10k+ simple reads/s · Redis ~100k ops/s per node · Kafka partition ~10 MB/s |
| **Goal** | Get to a decision: "100k writes/s, so not a single SQL primary" |
| **Time budget** | 5 minutes. Round aggressively |

---

## 1. What Estimation Is For

Estimation answers three design questions:

1. **Does it fit on one machine?** If peak writes are 50/s, one Postgres is fine. If they are 100k/s, you need partitioning, an in-memory store or a log like Kafka.
2. **How much storage over time?** Decides whether you need sharding, cold storage (S3), or TTLs.
3. **How long does a batch take?** Decides latency targets for fan-out, notifications and re-indexing.

Only estimate what changes a decision. Skip numbers that will not.

---

## 2. Numbers to Memorize

### Time and volume

| Fact | Value |
|---|---|
| Seconds in a day | 86,400 ≈ 10⁵ |
| Seconds in a month | ~2.6M ≈ 2.5 × 10⁶ |
| Seconds in a year | ~31.5M ≈ 3 × 10⁷ |
| 1 million per day | ≈ 12/s → say **~10/s** |
| 1 billion per day | ≈ 12k/s → say **~10k/s** |

### Sizes

| Item | Size |
|---|---|
| ASCII char | 1 B |
| int / long / timestamp | 4 B / 8 B / 8 B |
| UUID | 16 B binary, 36 B as text |
| Short text row (id, user, timestamp, small text) | ~100-500 B |
| Tweet-like post with metadata | ~1 KB |
| Compressed photo | ~200 KB - 2 MB (use 500 KB) |
| 1 minute of 720p-1080p video | ~10-50 MB |

### Latency (orders of magnitude)

| Operation | Time |
|---|---|
| Main memory reference | ~100 ns |
| Read 1 MB sequentially from memory | ~10-100 µs |
| SSD random read | ~100 µs |
| Round trip inside a data center | ~0.5 ms |
| Read 1 MB sequentially from SSD | ~1 ms |
| HDD seek | ~10 ms |
| Round trip India ↔ US | ~150-250 ms |

Takeaway: memory ≫ SSD ≫ network across regions. Cache reads in memory; avoid cross-region calls in the request path.

### Rough capacity of one box (planning numbers, not benchmarks)

| Component | Ballpark |
|---|---|
| Stateless app server (simple JSON API) | 1k-5k req/s |
| Postgres / MySQL primary | ~1k-5k writes/s, ~10k+ simple indexed reads/s |
| Redis node | ~100k ops/s |
| Kafka partition | ~10 MB/s; a broker hundreds of MB/s |
| WebSocket server | ~50k-100k open connections |
| Push provider per worker (FCM/APNs, batched) | ~1k sends/s (assume and state it) |

### Availability

| SLA | Downtime / month | Downtime / year |
|---|---|---|
| 99% | ~7.2 h | ~3.65 days |
| 99.9% | ~43 min | ~8.8 h |
| 99.99% | ~4.3 min | ~53 min |
| 99.999% | ~26 s | ~5.3 min |

---

## 3. The 5-Step Method

```mermaid
flowchart LR
    A["1. Users or events<br/>per day"] --> B["2. Per second<br/>avg and peak"]
    B --> C["3. Read vs write<br/>ratio"]
    C --> D["4. Storage and<br/>bandwidth"]
    D --> E["5. Decision<br/>from the number"]
```

1. **Start from users or events per day.** DAU × actions per user.
2. **Divide by 10⁵** for average per second. Multiply by a peak factor and say why.
3. **Split reads and writes.** Feeds are read-heavy (100:1); location tracking is write-heavy.
4. **Storage** = writes/day × size × retention × 3. **Bandwidth** = per-second × size.
5. **State the decision** the number forces.

---

## 4. Formulas

```
avg QPS        = events per day / 100,000
peak QPS       = avg QPS × peak factor (2-5, or 10 for sales)
storage/day    = writes per day × bytes per write
total storage  = storage/day × retention days × replication (3)
bandwidth      = QPS × bytes per request
servers        = peak QPS / QPS per server (× 1.3 headroom)
workers        = items / (seconds allowed × items per worker per second)
time to drain  = items / (workers × items per worker per second)
cache memory   = hot items × bytes per item   (often 20% of daily reads)
```

---

## 5. Worked Example: Price-Drop Alerts (Redo)

Assumptions (say them out loud): 100M products, 50M users with watches, 10 watches each, a hot product has 5M watchers, prices change ~50M times/day.

| Quantity | Math | Result |
|---|---|---|
| Price updates avg | 50M / 10⁵ | ~500/s (~600/s exact) |
| Price updates peak (sale) | × 10 | ~5k/s |
| Watch rows | 50M × 10 | 500M rows |
| Watch storage | 500M × ~100 B | ~50 GB (×3 replication = 150 GB) |
| Hot product fan-out | 5M pushes ÷ 1k/s per worker | 5,000 worker-seconds |
| With 50 workers | 5,000 / 50 | ~100 s |

**Decisions:**
- 5k updates/s at peak → put price changes on **Kafka**, do not process synchronously in the pricing write path.
- 50 GB of watches fits in a partitioned NoSQL table easily; the issue is **access pattern**, not size.
- 5,000 worker-seconds → the alert NFR should be **"within a few minutes"**, not milliseconds. This replaces the guessed "ms, 1 s, 5 s" from my baseline.

---

## 6. Worked Example: Photo Sharing App

Assumptions: 10M DAU, each uploads 0.2 photos/day and views 50 photos/day, 500 KB per photo, keep forever.

| Quantity | Math | Result |
|---|---|---|
| Uploads/day | 10M × 0.2 | 2M/day |
| Upload QPS | 2M / 10⁵ | ~20/s avg, ~100/s peak |
| Views/day | 10M × 50 | 500M/day |
| View QPS | 500M / 10⁵ | ~5k/s avg, ~20k/s peak |
| Read:write | 5k : 20 | ~250:1 → read-heavy |
| New storage/day | 2M × 500 KB | 1 TB/day |
| Storage/year | 1 TB × 365 | ~365 TB (object store handles replication) |
| Egress bandwidth peak | 20k/s × 500 KB | ~10 GB/s |

**Decisions:**
- Photos go to **object storage (S3)**, metadata to a DB.
- 10 GB/s egress → **CDN** in front of images is mandatory.
- 250:1 read-heavy → cache feeds and metadata.

---

## 7. Turning Numbers into Decisions

| If you see | It usually means |
|---|---|
| Writes < ~1k/s | Single SQL primary is fine |
| Writes 10k-100k+/s | Partitioned store (Cassandra, DynamoDB), Redis, or Kafka in front |
| Reads ≫ writes (100:1) | Cache, read replicas, CDN |
| Storage in TB/day | Object storage, tiering, TTLs, partition by time |
| Fan-out in millions | Async queue, batch jobs, many workers; latency target in minutes |
| Open connections in millions | Many WebSocket servers + a connection registry |
| Bandwidth in GB/s | CDN, compression |

---

## 8. How to Say It in the Interview

> "Let me spend two minutes on numbers. 50M price changes a day is about 500 per second, maybe 5k at a sale. The hot product case is 5M watchers; at about 1,000 pushes a second per worker that's 5,000 worker-seconds, so with 50 workers about 2 minutes. So the alert NFR is minutes, and fan-out has to be async and parallel. Storage is ~50 GB, not a concern. Moving to the API."

Write the numbers on the board as you go. Round every number. State each assumption once.

---

## 9. Common Mistakes

| Mistake | Fix |
|---|---|
| Skipping estimation entirely | Always do it; 3-5 minutes |
| Exact arithmetic (86,400) | Use 10⁵; nobody grades precision |
| Estimating everything | Only what drives a decision |
| Numbers with no conclusion | End each number with "so ..." |
| Forgetting peak | avg × factor, with a reason |
| Forgetting replication | × 3 for storage |
| Guessing latency targets | Derive them from work ÷ throughput |

---

## 10. Interview Questions with Answers

**Q1. Why round 86,400 to 100,000?**
It makes division instant and the error (~15%) never changes a design decision.

**Q2. How do you choose a peak factor?**
From the usage pattern: 2-3x for steady global traffic, 3-5x for daily peaks (commute, meals), 10x+ for flash sales or live events. Say the reason.

**Q3. Read-heavy vs write-heavy, why does it matter?**
Read-heavy → caching, replicas, CDN, denormalized reads. Write-heavy → partitioning, log-structured stores, batching, queues.

**Q4. How do you estimate cache size?**
Cache the hot set: often ~20% of items get ~80% of reads. Hot items × size. Example: 20% of 10M daily-read posts × 1 KB = 2 GB, fits in one Redis node.

**Q5. How do you estimate number of servers?**
Peak QPS ÷ per-server QPS, plus ~30% headroom and at least 2-3 for redundancy.

**Q6. What if your estimate is off by 2x?**
It does not matter. Estimates are for order of magnitude. Being off by 100x matters.

**Q7. Storage: why multiply by 3?**
Typical replication factor for durability (three copies across zones).

**Q8. How do you estimate bandwidth?**
QPS × payload size. Separate ingress (uploads) and egress (downloads); egress is usually what needs a CDN.

---

## 11. Drills (10)

Do each in under 2 minutes. Answers below.

1. 100M DAU, each sends 20 chat messages/day. Avg and peak write QPS?
2. Same app, 200 B per message, kept 5 years. Total storage with replication?
3. URL shortener: 100M new URLs/month. Writes per second?
4. Same shortener, 100:1 read:write. Reads per second?
5. 5M drivers online, location every 4 s. Writes per second?
6. Video app: 500k uploads/day, 50 MB each. Storage per day?
7. Notification blast to 20M users, 1k/s per worker, 100 workers. How long?
8. Feed reads 50k/s at peak; one app server does 2k/s. How many servers?
9. 10M products, 1 KB each. Can the catalog be cached in one Redis node?
10. 1B log lines/day, 500 B each. Ingest bandwidth in MB/s?

**Answers**
1. 2B/day ÷ 10⁵ = 20k/s avg; ×3 ≈ 60k/s peak.
2. 2B × 200 B = 400 GB/day; × 365 × 5 ≈ 730 TB; × 3 ≈ 2.2 PB.
3. 100M / 2.5M s ≈ 40/s.
4. ~4k/s.
5. 5M / 4 = 1.25M writes/s → in-memory, partitioned, no SQL row per ping.
6. 500k × 50 MB = 25 TB/day → object storage.
7. 20M / (100 × 1k) = 200 s ≈ 3.5 min.
8. 50k / 2k = 25, + headroom ≈ 33 servers.
9. 10M × 1 KB = 10 GB → yes, comfortably (a node can hold tens of GB).
10. 1B / 10⁵ = 10k lines/s × 500 B = 5 MB/s avg.
