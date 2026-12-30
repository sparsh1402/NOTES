# HLD Plan (SDE-2)

**Topic:** High Level Design · **Length:** ~8 weeks, ~6 hrs/week · **Started:** 9 Dec 2026 · **Updated:** 30 Dec 2026 · **Baseline:** 3/10

Goal: score 6-7 (SDE-2 bar) consistently in 45-minute system design rounds. The plan follows the **Hello Interview system design course order**, one module at a time: read the module, practise it here, then its note is written in my own words and the next module starts.

---

## How Each Module Works

1. Read the module's lessons on Hello Interview.
2. Learn session here: questions on anything unclear, then a practice problem I haven't seen.
3. Score and log the practice round.
4. The module note (`M0N`) is written: concepts, my answers, my mistakes, interview questions, drills.
5. Problem walkthroughs in the module become **mocks**; each mock's model answer goes in **Phase 2 Case Studies**.

---

## Gaps to Fix First

From the baseline round ([Price-Drop Alerts](#hld-01), 3/10):

| # | Gap | What fixing it looks like |
|---|---|---|
| 1 | No capacity math | Do the math when a number decides the design, in under a minute |
| 2 | Idempotency and duplicates skipped | Idempotency key, dedupe store, at-least-once + retries + DLQ named unprompted |
| 3 | Wrong CAP call | Explicit consistency choice per data path, with the reason |
| 4 | Keys not driven by access patterns | Partition key, sort key, secondary index and hot-key plan derived from the queries |
| 5 | Pacing | Every FR working on the diagram by minute 27, deep dives after |

---

## Time Box (45 Minutes)

| Step | Minutes |
|---|---|
| Requirements (top 3 FRs + 3-5 quantified NFRs) | ~5 |
| Core entities | ~2 |
| API | ~5 |
| Data flow (only for data-processing systems) | ~5 |
| High-level design (every FR works) | 10-15 |
| Deep dives (meet the NFRs) | ~10 |
| Failures, wrap-up, questions | rest |

Estimation happens inside any step, only when a number decides something.

---

## Modules

| # | Week | Module | Lessons to cover | Practice / mocks | Note | Status | Score |
|---|---|---|---|---|---|---|---|
| 1 | 1 | Orientation | Introduction, Delivery Framework | Parking-lot booking (practice) | [M01](#hld-m01) | ✅ 11 Dec | 5.0 |
| 2 | 1 | Foundations | Networking Essentials ✅, API Design ✅, Data Modeling ✅, Database Indexing | New practice problem | [M02.1](#hld-m02-1) · [M02.2](#hld-m02-2) · [M02.3](#hld-m02-3) | 🔄 3 of 4 lessons | |
| 3 | 2 | Thinking in Scale | Caching, Sharding, Consistent Hashing, CAP Theorem, Numbers to Know | New practice problem | — | ⬜ | |
| 4 | 3 | Scaling Reads | Read patterns, PostgreSQL, Redis | Mock: Bitly · Mock: News Aggregator | — | ⬜ | |
| 5 | 3-4 | Scaling Writes | Write patterns, Kafka, Cassandra | Mock: Ad Click Aggregator | — | ⬜ | |
| 6 | 4 | Real-time Updates | Real-time patterns | Mock: FB Live Comments · Mock: WhatsApp | — | ⬜ | |
| 7 | 5 | Contention | Dealing with contention | Mock: Ticketmaster · Mock: Online Auction | — | ⬜ | |
| 8 | 5 | Multi-step Processes | Workflows, sagas | Mock: Payment System | — | ⬜ | |
| 9 | 6 | Large Blobs | Handling large blobs | Mock: Dropbox · Mock: YouTube | — | ⬜ | |
| 10 | 6 | Long-running Tasks | Job queues, workers | Mock: LeetCode · Mock: Web Crawler | — | ⬜ | |
| 11 | 7 | Proximity | Proximity search, Elasticsearch | Mock: Yelp · Mock: Uber | — | ⬜ | |
| 12 | 8 | Capstone | — | Mock: FB News Feed · Mock: Metrics Monitoring · Retake Price-Drop Alerts | — | ⬜ | |

Already done before this plan: [Price-Drop Alerts](#hld-01) (baseline mock, 3.0).

---

## Draft Notes (Written Ahead, Revised When Their Module Is Done)

| Draft | Will be folded into |
|---|---|
| [F02 · Back-of-envelope estimation](#hld-f02) | Module 3 (Numbers to Know) |
| [F03 · Data modeling from access patterns](#hld-f03) | Mostly folded into [M02.3](#hld-m02-3); index details go into Database Indexing |
| [F04 · Replication, partitioning, consistent hashing](#hld-f04) | Module 3 (Sharding, Consistent Hashing) |
| [F05 · Consistency, CAP / PACELC, quorums](#hld-f05) | Module 3 (CAP Theorem) |
| [F06 · Caching](#hld-f06) | Module 3 (Caching) and Module 4 |
| [F07 · Queues, Kafka, idempotency, outbox](#hld-f07) | Modules 5 and 8 |
| [F08 · Load balancing, API gateway, rate limiting](#hld-f08) | Module 2 (Networking, API Design) |

---

## Weekly Rhythm

- 2 weekday sessions: read the module, then a learn session here (~1 hr each)
- 1 full 45-minute mock on the weekend, scored, logged and written up as a case study

## Exit Bar

Three mocks in a row at **6+**, each with:

- Quantified NFRs in context, and math done where it decides the design
- Keys justified by access patterns
- A stated consistency choice per data path with its reason
- A duplicates and failure story (idempotency, retries, DLQ)
- Every functional requirement working on the diagram by minute 27

## Reading (Optional)

- Hello Interview system design course (module order above)
- *Designing Data-Intensive Applications*, chapters 5-9 (replication, partitioning, transactions, consistency)
