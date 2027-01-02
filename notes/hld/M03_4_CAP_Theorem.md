# M03.4 · CAP Theorem

**Module 3 of 12 · Thinking in Scale · Lesson 4 of 5** · Read 2 Jan 2027

> **Source:** Hello Interview course, Thinking in Scale → CAP Theorem, summarised in my own words, merged with my earlier draft (F05: PACELC, quorums, per-data-path choices), plus my examples and interview Q&A.
>
> **The one thing to remember:** partitions **will** happen, so CAP is really one question: **when the network splits, do we refuse requests (consistency) or answer with possibly stale data (availability)?** Ask it in the **non-functional requirements**, and answer it **per feature**: *"Would it be catastrophic if a user briefly saw stale data?"* Yes → consistency. No → availability.

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [One-Page Revision Map](#one-page-revision-map)
- [1. The Three Properties](#1-the-three-properties)
- [2. Why It's Really C or A](#2-why-its-really-c-or-a)
- [3. Example: A Partition Between Two Regions](#3-example-a-partition-between-two-regions)
- [4. When to Choose Consistency vs Availability](#4-when-to-choose-consistency-vs-availability)
- [5. How the Choice Changes the Design](#5-how-the-choice-changes-the-design)
- [6. Different Choices for Different Features](#6-different-choices-for-different-features)
- [7. Levels of Consistency](#7-levels-of-consistency)
- [8. PACELC: The Trade-off Without a Partition](#8-pacelc-the-trade-off-without-a-partition)
- [9. Quorums](#9-quorums)
- [10. Worked Example: Price-Drop Alerts (Redo)](#10-worked-example-price-drop-alerts-redo)
- [11. Common Mistakes](#11-common-mistakes)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Drills](#13-practice-drills)

---

## Quick Revision

| | |
|---|---|
| **C: Consistency** | Every read after a write, from any node, sees that write. (Not the "C" in ACID) |
| **A: Availability** | Every request to a working node gets a response, maybe not the latest data |
| **P: Partition tolerance** | Keeps working when the network between nodes drops messages or splits |
| **Key insight** | P is not optional in a distributed system, so the real choice is **C or A during a partition** |
| **Test question** | "Would it be catastrophic if users briefly saw inconsistent data?" / "Must every read see the latest write?" |
| **Choose C** | Ticket / seat booking, inventory (last item), money, trading order books, matching |
| **Choose A** | Social profiles and posts, content descriptions, reviews, business hours, DNS (**most systems**) |
| **C-leaning design** | Single source of truth, transactions (2PC where truly needed), Postgres / MySQL, Spanner, DynamoDB strong reads. Cost: latency, less availability |
| **A-leaning design** | Async read replicas, CDC to caches and replicas, Cassandra, DynamoDB multi-AZ, Redis cluster. Cost: staleness |
| **Per feature** | "Strong consistency for booking, availability for browsing" |
| **Consistency levels** | Strong → causal → read-your-own-writes → eventual |
| **PACELC** | If **P**artition: A or C. **E**lse: **L**atency or **C**onsistency |
| **Quorum** | N replicas, write to W, read from R. **W + R > N** → reads see the latest write. Typical N=3, W=2, R=2 |
| **When in the interview** | Start of non-functional requirements |

---

## One-Page Revision Map

Everything in this note on one diagram. Revise from this; open the sections below only for what you can't explain.

```mermaid
flowchart LR
    R(("CAP<br/>Theorem"))
    R --> C0["The three letters"]
    C0 --> D0["C: every read sees the latest write<br/>A: every request gets an answer<br/>P: survives network splits"]
    R --> C1["Real choice"]
    C1 --> D1["P is a given<br/>During a split: refuse or serve stale<br/>Ask it in the NFRs"]
    R --> C2["Choose consistency"]
    C2 --> D2["Seats and tickets, last item in stock<br/>Money, trading, matching<br/>Stale data would be catastrophic"]
    R --> C3["Choose availability"]
    C3 --> D3["Profiles, posts, reviews<br/>Descriptions, business hours<br/>Most systems, eventual consistency"]
    R --> C4["Design impact"]
    C4 --> D4["C: single source of truth, transactions<br/>A: async replicas, CDC, Cassandra<br/>Many DBs let you tune it"]
    R --> C5["Per feature"]
    C5 --> D5["Booking strong, browsing available<br/>Matching strong, profiles available"]
    R --> C6["Consistency levels"]
    C6 --> D6["Strong, causal<br/>Read-your-own-writes<br/>Eventual"]
    R --> C7["Beyond CAP"]
    C7 --> D7["PACELC: else latency vs consistency<br/>Quorum: W + R greater than N"]
    classDef cat fill:#3b3f8f,stroke:#7f77dd,color:#fff
    classDef det fill:#1f2937,stroke:#4b5563,color:#e5e7eb,text-align:left
    class C0,C1,C2,C3,C4,C5,C6,C7 cat
    class D0,D1,D2,D3,D4,D5,D6,D7 det
```

---

## 1. The Three Properties

| Letter | Means | Plain words |
|---|---|---|
| **Consistency** | All nodes see the same data at the same time: after a write, every later read from any node returns it | "Nobody ever sees old data" |
| **Availability** | Every request to a non-failing node gets a response, without a promise that it's the newest data | "Everyone always gets an answer" |
| **Partition tolerance** | The system keeps working when messages between nodes are lost or part of the system is cut off | "It survives the network breaking" |

**Watch out:** CAP's "consistency" is about **replicas agreeing**. ACID's "consistency" is about a transaction keeping the data valid (constraints hold). Same word, different meaning.

---

## 2. Why It's Really C or A

The classic statement is "pick 2 of 3". But in any system spread over a network, **partitions will happen** (cables cut, routers fail, zones disconnect). You can't choose to give up P.

```mermaid
flowchart TB
    P{"Network partition<br/>happening?"} -- "No" --> N["Normal operation<br/>both C and A"]
    P -- "Yes: P is a given" --> Q{"Would briefly stale data<br/>be catastrophic?"}
    Q -- "Yes" --> CP["Choose consistency<br/>reject or wait on some requests"]
    Q -- "No" --> AP["Choose availability<br/>serve possibly stale data, fix later"]
```

So the real decision is: **during a partition, refuse some requests to stay correct, or keep answering and accept staleness?**

---

## 3. Example: A Partition Between Two Regions

A profile service with one server in Mumbai and one in Frankfurt. A user in Mumbai changes their display name; it replicates to Frankfurt. Then the link between the regions goes down.

```mermaid
sequenceDiagram
    participant A as User A (Mumbai)
    participant M as Mumbai server
    participant F as Frankfurt server
    participant B as User B (Frankfurt)
    A->>M: change name to "Sparsh K"
    M--xF: replication fails (partition)
    B->>F: view A's profile
    alt choose consistency
        F-->>B: error: can't confirm latest data
    else choose availability
        F-->>B: old name "Sparsh"
    end
```

For a display name, **availability** is clearly right: an old name is better than an error page.

---

## 4. When to Choose Consistency vs Availability

**The question to ask:** *"Would it be catastrophic if users briefly saw inconsistent data?"* or *"Does every read need the most recent write?"*

| Choose **consistency** | Why |
|---|---|
| Seat / ticket booking | During a split, two people could both book seat 6A |
| Inventory at checkout | One item left could be sold to several buyers |
| Payments, balances | Double spending, wrong balances |
| Stock trading order books | Trades at wrong prices |
| Matching (dating app, ride assignment) | Both sides must agree immediately |

| Choose **availability** (eventual consistency) | Why |
|---|---|
| Social profiles, posts, likes | An old picture for a few minutes harms nobody |
| Content descriptions (streaming catalogue) | A briefly outdated description is fine |
| Reviews, business hours | Slightly old hours beat no page at all |
| Feeds, counters, notifications | Seconds of lag are invisible |
| DNS | Designed around eventual consistency |

**Most systems choose availability.** Eventual consistency means the replicas converge within seconds or minutes.

---

## 5. How the Choice Changes the Design

```mermaid
flowchart LR
    subgraph CC["Consistency first"]
        C1["Single source of truth<br/>one primary DB"] --> C2["Transactions<br/>2PC only where truly needed"]
        C2 --> C3["Postgres, MySQL, Spanner,<br/>DynamoDB strong reads"]
        C3 --> C4["Cost: higher latency,<br/>errors during partitions"]
    end
    subgraph AA["Availability first"]
        A1["Async read replicas"] --> A2["CDC to caches,<br/>search, replicas"]
        A2 --> A3["Cassandra, DynamoDB multi-AZ,<br/>Redis cluster"]
        A3 --> A4["Cost: reads may be stale"]
    end
```

| Prioritize consistency | Prioritize availability |
|---|---|
| **Single-node source of truth** for the critical data (no propagation lag) | **Many replicas** with **asynchronous** replication; read from any of them |
| **Distributed transactions** (2PC) to keep stores in sync, accepting higher latency; use sparingly | **Change data capture (CDC)**: stream DB changes to replicas, caches, search asynchronously |
| Postgres / MySQL, Google Spanner, DynamoDB with strongly consistent reads | Cassandra, DynamoDB across AZs (default reads), Redis cluster |

Most modern databases are **tunable**: the same DB can be configured toward either side per request or per table.

---

## 6. Different Choices for Different Features

Real systems need **both**, for different parts. This is the SDE-2-level answer.

```mermaid
flowchart TB
    APP["Food delivery app"] --> P1["Payment and order placement"]
    APP --> P2["Restaurant menu and photos"]
    APP --> P3["Rider location on the map"]
    APP --> P4["Reviews and ratings"]
    P1 --> S1["Consistency<br/>no double charge, no lost order"]
    P2 --> S2["Availability<br/>slightly old menu is OK"]
    P3 --> S3["Availability<br/>5 seconds stale is OK"]
    P4 --> S4["Availability<br/>eventual consistency"]
```

Lesson-style examples:
- **Ticket booking:** strong consistency for booking a seat; availability for browsing event details.
- **Dating app:** consistency for matching (both users must see the match at once); availability for viewing profiles.

**How to say it:** *"I'll prioritize consistency for booking transactions and availability for browsing."*

---

## 7. Levels of Consistency

"Consistency" in CAP usually means **strong**. There's a spectrum between strong and eventual:

```mermaid
flowchart LR
    S["Strong<br/>every read sees the latest write<br/>bank balances"] --> CA["Causal<br/>related events in order<br/>comment after its post"]
    CA --> RY["Read-your-own-writes<br/>you see your own update<br/>others may lag"]
    RY --> EV["Eventual<br/>converges over time<br/>DNS, most NoSQL defaults"]
```

| Level | Guarantee | Example | Cost |
|---|---|---|---|
| **Strong** | Every read reflects the latest write | Bank balance | Highest latency |
| **Causal** | Causally related events appear in the same order for everyone | A reply never shows before the comment it answers | Moderate |
| **Read-your-own-writes** | You always see your own changes immediately | You update your profile and see it at once | Cheap: route your reads to the leader briefly |
| **Eventual** | All replicas converge if writes stop | DNS, like counts | Cheapest; default when you choose availability |

Read-your-own-writes on top of eventual consistency covers most user-facing features.

---

## 8. PACELC: The Trade-off Without a Partition

(From F05.) CAP only covers partitions, which are rare. **PACELC** adds the everyday trade-off:

```mermaid
flowchart TB
    P{"Partition?"} -- "Yes" --> PA["Choose A or C"]
    P -- "No, Else" --> EL["Choose Latency or Consistency"]
    EL --> L["Low latency: read the nearest replica<br/>may be slightly stale"]
    EL --> C["Consistency: wait for replicas to confirm<br/>slower"]
```

| System | PACELC | Meaning |
|---|---|---|
| Cassandra, Dynamo-style (default) | PA / EL | Available during partitions, fast otherwise |
| Spanner, etcd, ZooKeeper | PC / EC | Consistent always, pays latency |

Interview line: *"Even without partitions, strong consistency costs latency, so payments wait for the primary; feeds read the nearest replica."*

---

## 9. Quorums

(From F05.) Replicated stores with **N** copies tune consistency with quorums:
- A write succeeds when **W** replicas acknowledge it.
- A read asks **R** replicas and takes the newest version.
- If **W + R > N**, the replicas you read always overlap with the ones that took the latest write.

```mermaid
flowchart LR
    W["Write v2<br/>W = 2"] --> A[("Replica A: v2")]
    W --> B[("Replica B: v2")]
    C[("Replica C: v1, missed it")]
    RD["Read<br/>R = 2"] --> B
    RD --> C
    B --> RES["Newest wins: v2<br/>overlap guaranteed because 2 + 2 > 3"]
```

| N, W, R | Behaviour |
|---|---|
| 3, 2, 2 | Balanced; tolerates one node down; **common default** |
| 3, 3, 1 | Fast reads; a write fails if any node is down |
| 3, 1, 3 | Fast writes; slow reads |
| 3, 1, 1 | Fastest; only eventual consistency (1 + 1 is not > 3) |

Cassandra levels: `ONE`, `QUORUM`, `ALL`, `LOCAL_QUORUM` (quorum inside one data centre, avoiding cross-region latency).

---

## 10. Worked Example: Price-Drop Alerts (Redo)

My baseline mistake (Oct): "consistency first" for the whole system, confusing the **checkout price** with the **alert pipeline**.

| Data path | Choice | Why |
|---|---|---|
| Price shown at checkout | Consistency (read the pricing primary) | The user pays this price |
| User's watch list | Read-your-own-writes | They must see the watch they just added |
| Price change → alert pipeline | **Availability**, eventual; alert within minutes | A late alert harms nobody |
| Sending the notification | At-least-once + idempotency key | Late is fine, **duplicates** are not |

**What to say:** *"Alerting is availability-first with eventual consistency. Checkout prices stay strongly consistent, but that's the catalogue service, not this system."*

Note: eventual consistency **does not** mean duplicates are OK. Exactly-once effect comes from idempotency, a separate concern.

---

## 11. Common Mistakes

| Mistake | Fix |
|---|---|
| "I'll pick C and A" | P is a given in distributed systems; choose C or A for the partition case |
| One choice for the whole system | Decide per feature / data path |
| Consistency for feeds, profiles, alerts | Availability + eventual consistency (+ read-your-own-writes) |
| Availability for seats, stock, money | Consistency |
| Mixing CAP consistency with ACID consistency | Replicas agreeing vs constraints holding |
| Skipping CAP in the NFRs | Raise it at the start of non-functional requirements |
| "Eventual consistency, so duplicates are fine" | Staleness and duplicates are different problems |

---

## 12. Interview Questions with Answers

**Q1. Explain CAP in one sentence.**
When the network between nodes splits, a distributed system must either reject some requests to stay consistent or keep answering with possibly stale data.

**Q2. Why can't you give up partition tolerance?**
Network failures are unavoidable across machines; a system that can't handle them isn't really distributed.

**Q3. How do you decide C vs A?**
Ask whether briefly stale data would be catastrophic for that feature. Yes → consistency; no → availability.

**Q4. Give two systems that need consistency and two that don't.**
Seat booking and payments need it; social profiles and reviews don't.

**Q5. How does choosing consistency change the design?**
A single source of truth for critical data, transactions, and databases like Postgres or Spanner, at the cost of latency and errors during partitions.

**Q6. How does choosing availability change the design?**
Async replicas, CDC to caches and search, databases like Cassandra; reads may be briefly stale.

**Q7. Can one system be both?**
Yes, per feature: strong consistency for booking, availability for browsing.

**Q8. What is read-your-own-writes?**
A user always sees their own updates immediately, even if others see them later. Implement by reading from the leader for a short time after the user writes.

**Q9. What is causal consistency?**
Causally related events show in the same order for everyone, e.g. a reply never appears before its comment.

**Q10. Is CAP consistency the same as ACID consistency?**
No. CAP: replicas return the same latest value. ACID: a transaction leaves data valid under its constraints.

**Q11. What does PACELC add?**
Without a partition, you still trade latency against consistency.

**Q12. Explain W + R > N.**
With N replicas, if writes reach W and reads query R, and W + R > N, every read set includes at least one replica with the latest write.

**Q13. Is DynamoDB CP or AP?**
Tunable: default reads are eventually consistent (availability); you can request strongly consistent reads.

**Q14. When in the interview do you bring CAP up?**
At the start of non-functional requirements, because it shapes the database and replication choices.

---

## 13. Practice Drills

Choose C or A (or the exact level) per feature, with a reason. Answers below.

1. Ride-hailing app: assigning a driver, the driver's location on the map, the fare after the trip.
2. Twitter-like app: posting a tweet, the home timeline, follower counts.
3. E-commerce: shopping cart, stock check at checkout, product reviews.

**Answers**
1. Driver assignment: consistency (one driver, one ride). Location: availability, a few seconds stale is fine. Final fare: consistency (money).
2. Posting: durable write + read-your-own-writes for the author. Timeline: availability, eventual. Follower counts: eventual.
3. Cart: availability (merge conflicts, the classic Dynamo choice). Stock at checkout: consistency (reserve the item). Reviews: availability, eventual.
