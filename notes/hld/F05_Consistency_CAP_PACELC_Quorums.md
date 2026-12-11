# F05 · Consistency Models, CAP, PACELC and Quorums

**Phase 1 · Week 2 · Foundations**

> **Why this matters for me:** in the baseline round I chose consistency for price-drop alerts by mixing up "catalog price display" with "alerting". The fix is a habit: **decide consistency per data path, with a reason.** Money, bookings and uniqueness need strong consistency; feeds, counters, locations and alerts can be eventual.

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [1. What Consistency Means Here](#1-what-consistency-means-here)
- [2. Consistency Models from Strong to Weak](#2-consistency-models-from-strong-to-weak)
- [3. CAP Theorem (Stated Correctly)](#3-cap-theorem-stated-correctly)
- [4. PACELC](#4-pacelc)
- [5. Quorums](#5-quorums)
- [6. Choosing Consistency per Data Path](#6-choosing-consistency-per-data-path)
- [7. Transactions Across Services: 2PC vs Saga](#7-transactions-across-services-2pc-vs-saga)
- [8. Worked Example: Price-Drop Alerts (Redo)](#8-worked-example-price-drop-alerts-redo)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Interview Questions with Answers](#10-interview-questions-with-answers)
- [11. Practice Drills](#11-practice-drills)

---

## Quick Revision

| | |
|---|---|
| **Strong (linearizable)** | Every read sees the latest acknowledged write, as if one copy existed |
| **Eventual** | Replicas converge if writes stop; reads may be stale meanwhile |
| **Session guarantees** | Read-your-writes, monotonic reads: cheap fixes users notice |
| **CAP** | During a **network partition**, choose **C** (refuse some requests) or **A** (answer, maybe stale). Without a partition you can have both |
| **PACELC** | If **P**artition: A or C. **E**lse: **L**atency or **C**onsistency |
| **Quorum** | N replicas, write to W, read from R. **W + R > N** → reads overlap the latest write |
| **Common setting** | N=3, W=2, R=2 |
| **Strong needed** | Payments, balances, inventory, seat booking, driver assignment, unique usernames |
| **Eventual OK** | Feeds, likes, views, locations, recommendations, notifications, search index |
| **Cross-service transactions** | Prefer saga (local transactions + compensations) over 2PC |

---

## 1. What Consistency Means Here

In system design, "consistency" usually means: **when data is copied across machines, what can a reader see?** (Not the "C" in ACID, which is about application invariants.)

The cost of stronger consistency is coordination: more network round trips, more latency, and less availability when nodes cannot talk to each other.

---

## 2. Consistency Models from Strong to Weak

| Model | Guarantee | Example use |
|---|---|---|
| **Linearizable (strong)** | Reads always see the latest write; operations appear in one global order | Bank balance, seat lock, leader election |
| **Sequential / serializable** (transactions) | Transactions behave as if run one at a time | Order + payment state change in one DB |
| **Causal** | If A caused B, everyone sees A before B | Comment replies, chat messages |
| **Read-your-writes** | A user always sees their own writes | Profile edit, posting a comment |
| **Monotonic reads** | A user never sees time go backwards | Refreshing a feed |
| **Eventual** | Replicas converge eventually | Like counts, follower counts, search index |

Interview tip: you rarely need full linearizability everywhere. **Eventual + read-your-writes** satisfies most user-facing features.

---

## 3. CAP Theorem (Stated Correctly)

In a distributed system, a **network partition** (P) is when some nodes cannot reach others. Partitions will happen, so P is not optional. During a partition you must choose:

- **C (consistency):** refuse or block requests that cannot be answered with the latest data. Some users get errors.
- **A (availability):** every non-failed node answers, possibly with stale data, and you reconcile later.

```mermaid
flowchart TB
    P{"Network partition<br/>happening?"} -- "No" --> N["Normal: both C and A<br/>(trade latency, see PACELC)"]
    P -- "Yes" --> Q{"Is stale or conflicting<br/>data harmful?"}
    Q -- "Yes: money, seats, uniqueness" --> CP["Choose C<br/>reject or wait"]
    Q -- "No: feeds, likes, alerts" --> AP["Choose A<br/>serve, reconcile later"]
```

**Common misstatement to avoid:** "pick 2 of 3". You cannot give up P. The real choice is C vs A **when a partition happens**, and it can differ per feature in the same system.

| System type | Usual choice | Examples |
|---|---|---|
| CP | Consistency over availability | ZooKeeper, etcd, HBase, a SQL primary with sync replication |
| AP | Availability over consistency | Cassandra, DynamoDB (default reads), DNS, CDNs |

---

## 4. PACELC

CAP only talks about partitions. Most of the time there is no partition, but there is still a trade-off:

- **If Partition:** Availability or Consistency.
- **Else (normal):** **Latency or Consistency.** Waiting for replicas to confirm (strong) is slower than answering from the nearest copy (fast, maybe stale).

| System | PACELC | Meaning |
|---|---|---|
| Cassandra / Dynamo (default) | PA/EL | Available in partitions, low latency normally |
| Spanner, etcd | PC/EC | Consistent always, pays latency |
| MongoDB (default) | PC/EC-ish | Primary reads are consistent |

PACELC is the better framing in interviews: "Normally I trade a few ms of latency for consistency on payments, but for feeds I read the nearest replica."

---

## 5. Quorums

Leaderless or replicated stores with **N** replicas:
- A write succeeds when **W** replicas acknowledge.
- A read asks **R** replicas and takes the newest version.
- If **W + R > N**, the read set and the write set overlap in at least one replica, so the read sees the latest write (under normal conditions).

| N, W, R | Behaviour |
|---|---|
| 3, 2, 2 | Balanced; tolerates 1 node down for reads and writes |
| 3, 3, 1 | Fast reads, writes fail if any node is down |
| 3, 1, 3 | Fast writes, slow reads |
| 3, 1, 1 | Fastest, eventual consistency only (W + R = 2 ≤ 3) |

Cassandra names: `QUORUM`, `ONE`, `ALL`, `LOCAL_QUORUM` (quorum inside one data center, avoids cross-region latency).

Caveats: sloppy quorums and hinted handoff can break the overlap guarantee during failures; concurrent writes still need conflict resolution (timestamps or versions).

---

## 6. Choosing Consistency per Data Path

Most real systems are **mixed**. Say it per path:

| Data path | Choice | Reason |
|---|---|---|
| Payment, wallet balance | Strong | Double spend or lost money |
| Seat / inventory reservation | Strong (lock or conditional write) | Selling one seat twice |
| Assign driver to ride | Strong on driver state | Two rides for one driver |
| Username / email uniqueness | Strong (unique constraint) | Duplicate accounts |
| Order status shown to user | Read-your-writes + monotonic | User must see their own order |
| Feed, likes, view counts | Eventual | Seconds of staleness invisible |
| Driver location on map | Eventual, ≤ 5 s stale | Freshness, not correctness |
| Notifications / alerts | Eventual + **idempotent delivery** | Late is fine; duplicates are not |
| Search index | Eventual | Seconds of lag acceptable |

> Note: "eventual consistency" does **not** mean "duplicates are fine". Alerts can be late, but each one must be sent once. That is idempotency (F07), a separate concern.

---

## 7. Transactions Across Services: 2PC vs Saga

When one business action touches several services (order, payment, inventory):

| | Two-phase commit (2PC) | Saga |
|---|---|---|
| How | Coordinator asks all to prepare, then commit | Sequence of local transactions; on failure run **compensating** actions (refund, release seat) |
| Consistency | Atomic | Eventual; intermediate states visible |
| Availability | Coordinator failure blocks participants | Each step independent |
| Use | Inside one DB or tightly coupled systems | Microservices (most interview answers) |

Saga styles: **choreography** (services react to events) or **orchestration** (one orchestrator drives the steps). Use the outbox pattern (F07) so each step's DB write and event publish do not diverge.

---

## 8. Worked Example: Price-Drop Alerts (Redo)

| Data path | Choice | Why |
|---|---|---|
| Catalog price shown at checkout | Strong (read from the pricing primary) | The user pays this price |
| Watch list (add / remove) | Read-your-writes | User must see the watch they just added |
| Price-change → alert pipeline | Eventual, alert within minutes | A 1-minute-late alert harms no one |
| Notification send | At-least-once + idempotency key | No duplicates, no misses |

**What I said in the mock:** "consistency first" for the whole system. **What to say:** "Alerting is AP: availability and eventual consistency. Checkout price stays strongly consistent, but that's the catalog service, not this system."

---

## 9. Common Mistakes

| Mistake | Fix |
|---|---|
| "Pick 2 of CAP" | P is given; choose C or A during a partition |
| One consistency choice for the whole system | Per data path |
| Strong consistency for feeds or alerts | Eventual + read-your-writes |
| Eventual consistency for money | Strong, with conditional writes or transactions |
| Equating eventual with "duplicates OK" | Idempotency is separate |
| 2PC across microservices by default | Saga with compensations |

---

## 10. Interview Questions with Answers

**Q1. Explain CAP in one sentence.**
When the network splits, a replicated system must either reject some requests to stay consistent or keep answering and accept possibly stale data.

**Q2. Is Cassandra CP or AP?**
AP by default (tunable): with `QUORUM` reads and writes it behaves more consistently but becomes less available when nodes are down.

**Q3. W + R > N, why does it work?**
Any R replicas you read must include at least one of the W replicas that took the latest write.

**Q4. How do you prevent double booking a seat?**
Strong consistency on seat state: a conditional update (`UPDATE seats SET held_by = ? WHERE id = ? AND held_by IS NULL`), a unique constraint, or a lock with TTL in a CP store. Check the rows affected.

**Q5. What is read-your-writes and how do you implement it?**
A user always sees their own updates. Read from the leader for that user for a short window after a write, or use a session token with the write's log position.

**Q6. Saga vs 2PC?**
2PC is atomic but blocks on coordinator failure and couples services. Sagas use local transactions plus compensations; eventual but available. Microservices usually use sagas.

**Q7. What does PACELC add to CAP?**
Even without partitions, stronger consistency costs latency. It makes you state the everyday trade-off, not just the failure-time one.

**Q8. Like counts: strong or eventual?**
Eventual. Show the user's own like immediately (read-your-writes); the global count can lag seconds.

---

## 11. Practice Drills

Pick C or A (or the exact model) per data path, with a reason.

1. Uber: driver assignment, driver location, trip fare.
2. Twitter: posting a tweet, home timeline, follower count.
3. Amazon: cart, inventory at checkout, product reviews.

**Answers**
1. Assignment: strong (one driver, one ride). Location: eventual, ≤ 5 s. Fare: strong once finalized (money).
2. Post: durable write, read-your-writes for the author. Timeline: eventual. Follower count: eventual.
3. Cart: available, merge conflicts (classic Dynamo choice). Inventory at checkout: strong reservation. Reviews: eventual.
