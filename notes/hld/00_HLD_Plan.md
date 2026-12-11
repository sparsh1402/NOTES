# HLD Plan (SDE-2)

**Topic:** High Level Design · **Length:** 8 weeks, ~6 hrs/week · **Started:** 9 Dec 2026 · **Baseline:** 3/10

Goal: score 6-7 (SDE-2 bar) consistently in 45-minute system design rounds. Each problem is ticked off with its score when the round is done, and links to its case-study note.

---

## Gaps to Fix First

From the baseline round ([Price-Drop Alerts](#hld-01), 3/10):

| # | Gap | What fixing it looks like |
|---|---|---|
| 1 | No capacity math | QPS, storage and worker counts computed with numbers in under 5 minutes |
| 2 | Idempotency and duplicates skipped | Idempotency key, dedupe store, at-least-once + retries + DLQ named unprompted |
| 3 | Wrong CAP call | Explicit consistency choice per data path, with the reason |
| 4 | Keys not driven by access patterns | Partition key, sort key, secondary index and hot-key plan derived from the queries |
| 5 | Pacing | Diagram by minute 25, deep dive started by minute 30 |

---

## 45-Minute Time Box

| Step | Minutes |
|---|---|
| Requirements and scope | 5 |
| Capacity estimate | 5 |
| API | 5 |
| Data model | 5 |
| High-level diagram | 10 |
| Deep dive (1-2 components) | 10 |
| Bottlenecks and failures | 5 |

---

## Phase 1: Foundations (Weeks 1-2)

Learn mode: concept, real example, diagram, then 3 interview questions.

| Week | Topic | Status |
|---|---|---|
| 1 | Interview framework, timeboxing and NFRs (11 Dec, learn mode: 4.0) | ✅ |
| 1 | Back-of-envelope estimation (numbers to memorize, 10 drills) | ⬜ |
| 1 | Data modeling from access patterns: SQL vs NoSQL, partition/sort keys, indexes, GSI, hot keys | ⬜ |
| 2 | Replication, partitioning, consistent hashing | ⬜ |
| 2 | Consistency models, CAP / PACELC, quorums | ⬜ |
| 2 | Caching: patterns, invalidation, stampede | ⬜ |
| 2 | Queues and Kafka, delivery semantics, idempotency, outbox, retries, DLQ | ⬜ |
| 2 | Rate limiting, load balancing, API gateway | ⬜ |

---

## Phase 2: Problems (Weeks 3-7)

Two per week: learn one, mock the other.

| # | Week | Problem | Mode | Trains | Status | Score |
|---|---|---|---|---|---|---|
| 1 | — | [Price-Drop Alerts](#hld-01) | Mock | Fan-out, notifications | ✅ Baseline | 3.0 |
| 2 | 3 | URL Shortener | Learn | Estimates, key design | ⬜ | |
| 3 | 3 | Distributed Rate Limiter | Mock | Counters, Redis, consistency | ⬜ | |
| 4 | 4 | Notification System | Learn | Fan-out, idempotency, provider limits, DLQ | ⬜ | |
| 5 | 4 | News Feed | Mock | Push vs pull, celebrity problem | ⬜ | |
| 6 | 5 | Chat (WhatsApp) | Learn | WebSockets, ordering, presence, offline delivery | ⬜ | |
| 7 | 5 | Ticket Booking (BookMyShow) | Mock | Strong consistency, seat locks, double-booking | ⬜ | |
| 8 | 6 | Payment / Billing Ledger | Learn | Ledger, exactly-once effects, reconciliation | ⬜ | |
| 9 | 6 | Ride Matching (Uber) | Mock | Geo-index, location updates | ⬜ | |
| 10 | 7 | Top-K Trending | Learn | Stream aggregation, count-min sketch | ⬜ | |
| 11 | 7 | Distributed Job Scheduler | Mock | Leases, at-least-once, failover | ⬜ | |

**Reserve:** Typeahead, Dropbox file sync, YouTube upload and streaming, Web crawler.

---

## Phase 3: Exam Mode (Week 8)

| # | Round | Status | Score |
|---|---|---|---|
| 1 | Timed mock, no hints: retake Price-Drop Alerts | ⬜ | |
| 2 | Timed mock, no hints: unseen problem | ⬜ | |
| 3 | Design a system you built at Amdocs ("design something you built" round) | ⬜ | |

---

## Weekly Rhythm

- 2 weekday "teach me" sessions (~1 hr each)
- 1-2 estimation or quiz drills
- 1 full 45-minute mock on the weekend, scored, logged and written up as a case study

## Exit Bar

Three mocks in a row at **6+**, each with:

- A numeric estimate in under 5 minutes
- Keys justified by access patterns
- A stated consistency choice with its reason
- A duplicates and failure story (idempotency, retries, DLQ)
- Deep dive started by minute 30

## Reading (Optional)

- *Designing Data-Intensive Applications*, chapters 5-9 (replication, partitioning, transactions, consistency)
- Alex Xu, *System Design Interview* vol. 1-2 (problem walkthroughs)
