# M01 · Orientation: The Delivery Framework

**Module 1 of 12 · Orientation** · Completed 11 Dec 2026 · Practice score 5.0 (parking-lot booking)

> **What this module is about:** how to run a 45-minute system design round so that every step leaves something on the board, every box has a reason, and the hard part gets enough time.
>
> **Source:** Hello Interview course, Module 1 (Introduction, Delivery Framework), summarised in my own words, plus my practice answers and mistakes.

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [One-Page Revision Map](#one-page-revision-map)
- [1. What the Interviewer Is Checking](#1-what-the-interviewer-is-checking)
- [2. The Framework at a Glance](#2-the-framework-at-a-glance)
- [3. Step 1: Requirements](#3-step-1-requirements)
- [4. Non-Functional Requirements: In Context and Quantified](#4-non-functional-requirements-in-context-and-quantified)
- [5. Step 2: Core Entities](#5-step-2-core-entities)
- [6. Step 3: API Design](#6-step-3-api-design)
- [7. Step 4: High-Level Design](#7-step-4-high-level-design)
- [8. Step 5: Deep Dives](#8-step-5-deep-dives)
- [9. Estimation: Only When a Number Decides](#9-estimation-only-when-a-number-decides)
- [10. Worked Example: Parking-Lot Booking](#10-worked-example-parking-lot-booking)
- [11. Worked Example: Zomato Ordering](#11-worked-example-zomato-ordering)
- [12. My Mistakes and Fixes](#12-my-mistakes-and-fixes)
- [13. Interview Questions with Answers](#13-interview-questions-with-answers)
- [14. Practice Drills](#14-practice-drills)

---

## Quick Revision

| | |
|---|---|
| **#1 reason mid-level candidates fail** | They don't deliver a **working system** in time. Usually not slowness but focusing on the wrong things |
| **Rubric (4 areas)** | Problem navigation · Solution design · Technical excellence · Communication and collaboration |
| **Steps** | Requirements → Core entities → API → (Data flow, optional) → High-level design → Deep dives. Estimate only when it decides something |
| **Time box** | Req ~5 · Entities ~2 · API ~5 · Data flow ~5 (optional) · HLD 10-15 · Deep dives ~10 |
| **FR** | "Users should be able to ...". Prioritise the **top 3**; a long list hurts |
| **NFR** | How well. **In context** (which part) + **quantified** (number). "Search p99 < 500 ms", not "low latency". Pick the top 3-5 |
| **NFR checklist** | CAP · Environment · Scalability (bursts, read/write ratio) · Latency · Durability · Security · Fault tolerance · Compliance. Mnemonic: **"Cats Eat Sweet Lemons, Drinking Sugar-Free Coffee"** |
| **API protocol** | REST by default · GraphQL for many client types with different data needs · gRPC for fast internal service calls · WebSockets/SSE for real-time, added later |
| **Consistency** | Per data path: browsing can be stale, the write that matters must be strict |
| **Core entities** | The nouns from the FRs. Every FR's noun must appear (Book → Booking, Pay → Payment) |
| **API** | One endpoint per FR. Nouns in URLs, HTTP method is the verb. User from the auth token. Idempotency key on writes that create or charge |
| **HLD** | Boxes until every **functional** requirement works. Walk each API call through the diagram |
| **Deep dives** | Fix the design for each **NFR**: caches, queues, locks, sharding go here, each with its reason |
| **Estimation test** | "If this number were 100x bigger, would my design change?" Yes → do the math now. No → skip |
| **Say early** | "I'll skip upfront estimates and do the math where it decides something." |

---

## One-Page Revision Map

Everything in this note on one diagram. Revise from this; open the sections below only for what you can't explain.

```mermaid
flowchart LR
    R(("Delivery<br/>Framework"))
    R --> C0["Requirements · 5 min"]
    C0 --> D0["Top 3 functional requirements<br/>3-5 NFRs: which part + a number<br/>Checklist: CAP, environment, scale, latency,<br/>durability, security, fault tolerance, compliance"]
    R --> C1["Core entities · 2 min"]
    C1 --> D1["Nouns from the FRs<br/>First draft only, fields later"]
    R --> C2["API · 5 min"]
    C2 --> D2["REST by default, one endpoint per FR<br/>User from the auth token<br/>Idempotency key on create and pay"]
    R --> C3["Data flow · optional"]
    C3 --> D3["Only for pipelines and crawlers"]
    R --> C4["High-level design · 10-15 min"]
    C4 --> D4["Every FR works end to end<br/>Walk each endpoint through the boxes<br/>Note caches and queues, then move on<br/>Key fields next to the DB"]
    R --> C5["Deep dives · 10 min"]
    C5 --> D5["Meet each NFR, hardest first<br/>Two options, compare, choose<br/>Failures: dies, slow, duplicates"]
    R --> C6["Estimation"]
    C6 --> D6["Only when a number decides<br/>Would 100x change the design?"]
    R --> C7["Rubric"]
    C7 --> D7["Problem navigation · Solution design<br/>Technical excellence · Communication"]
    classDef cat fill:#3b3f8f,stroke:#7f77dd,color:#fff
    classDef det fill:#1f2937,stroke:#4b5563,color:#e5e7eb,text-align:left
    class C0,C1,C2,C3,C4,C5,C6,C7 cat
    class D0,D1,D2,D3,D4,D5,D6,D7 det
```

---

## 1. What the Interviewer Is Checking

A system design round tests whether you can take a vague, high-level problem and break it into the infrastructure needed to solve it. There is **no single right answer**: the interviewer is watching how you navigate the problem, reason about trade-offs, and explain your thinking.

**Interview types:** most rounds are **product design** ("design Uber") or **infrastructure design** ("design a rate limiter"): services, load balancers, databases, queues. Class-structure design is a different round (Low-Level Design).

**By level:** everyone must finish a full design that meets the requirements. A mid-level candidate covers the basics well without much depth. A senior candidate gets through the basics quickly and spends the saved time on deep dives. For SDE-2: finish the full design, then show depth on 1-2 parts.

### The rubric: four areas and how candidates fail them

| Area | What it means | Common ways to fail |
|---|---|---|
| **Problem navigation** (often the most important) | Break the vague problem into pieces, prioritise, keep moving | Too little requirement gathering · time on trivial parts · getting stuck on one piece · **no working system at the end** |
| **Solution design** | Solve each piece and fit the pieces together cleanly | Weak fundamentals · ignoring scale and performance · "spaghetti design" that's hard to follow |
| **Technical excellence** | Know current technologies and patterns and apply them | Not knowing the tools · outdated assumptions about hardware · not recognising standard patterns |
| **Communication and collaboration** | Explain clearly, take feedback, work with the interviewer | Unclear explanations · defensive about feedback · lost in details · talking over the interviewer |

Interviewers probe for memorised answers: they push back, doubt your choice, or ask for trade-offs. Real understanding of the fundamentals is what survives that.

### What this means in practice

1. **You drive.** You propose scope and numbers; the interviewer corrects you.
2. **Every choice has a reason tied to a requirement.**
3. **You find the hard part** and spend real time on it.
4. **You handle failure** without being asked: duplicates, retries, a box going down.
5. **You manage time** and say where you are. Structure is your fallback when nervous.

At SDE-2 level, a simple working design with clear reasons beats a complex unfinished one.

---

## 2. The Framework at a Glance

```mermaid
flowchart LR
    R["1. Requirements<br/>FRs + NFRs"] --> E["2. Core entities<br/>the nouns"]
    E --> A["3. API<br/>one per FR"]
    A --> H["4. High-level design<br/>makes FRs work"]
    H --> D["5. Deep dives<br/>meet the NFRs"]
    M["Estimation<br/>only when it decides"] -.-> R
    M -.-> D
```

| Step | Minutes | On the board when it ends |
|---|---|---|
| Requirements | ~5 | Top 3 FRs, 3-5 NFRs in context with numbers, out-of-scope list |
| Core entities | ~2 | Bulleted list of nouns (first draft) |
| API | ~5 | One endpoint per FR with method, path, body, response |
| Data flow (optional) | ~5 | Numbered steps, only for data-processing systems (crawler, pipeline) |
| High-level design | 10-15 | Diagram where every FR works end to end, key fields beside the DB |
| Deep dives | ~10 | NFRs met, edge cases, bottlenecks, interviewer's probes |

Leave a few minutes at the end for the failure walk-through and questions.

**Signposting:** "Requirements done, I'll list core entities." · "Every feature works now; let me go deep on double booking."

---

## 3. Step 1: Requirements

**Functional requirements (FRs):** features, written as "Users/Clients should be able to ...". Arrive at them by asking targeted questions as if the interviewer were a product manager: "Does it need to do X?", "What happens if Y?"

- Real products have hundreds of features. Your job is to **pick the top 3**; the whole rest of the round is about meeting them, so a long list costs you time and signals poor focus.
- Example, Twitter: post tweets · follow users · see tweets from people you follow.
- Example, a cache (infra problem): insert items · set expirations · read items.

**Ask in four groups:**
- **Who** uses it? (riders and drivers, buyers and sellers)
- **What** do they do? (the core actions)
- **How much?** (users, events per day, peaks)
- **What must never break?** (money, double booking, lost messages)

Then propose and move on: "I'll assume X; if that works, I'll move on."

---

## 4. Non-Functional Requirements: In Context and Quantified

"The system should be low latency" says nothing: every system should be. A useful NFR answers **which part** and **how much**.

| Vague | In context + quantified |
|---|---|
| Low latency | Search results p99 < 500 ms |
| Highly available | Booking flow 99.99%; admin dashboard 99% is fine |
| Scalable | Ingest 100k driver location updates/s at peak |
| Consistent | A spot is never double-booked; the availability view can be 10 s stale |
| Reliable | A paid order is never lost: it reaches the restaurant or is refunded |

**Why "in context" matters:** different parts need different treatment. Search may need caching and an index; the confirmation email can be slow and async.

**Why "quantified" matters:** the number changes the design. Search under 500 ms → a good index is enough. Under 50 ms → precomputed results in memory.

**p99** = 99% of requests are faster than this. Preferred over averages, which hide slow requests.

**Latency vs freshness:** latency = how long a request takes. Freshness = how old the data shown is.

**Each quantified NFR becomes a deep dive later.** Vague NFRs give you nothing to deep dive on.

**Trap: "no stale data anywhere".** It forces strong consistency on every read. Instead, let the browse path be a little stale and make the write path strict (the booking re-checks and rejects).

### NFR checklist: pick the 3-5 that matter for this system

| Area | Question to ask yourself | Example |
|---|---|---|
| **CAP** | Consistency or availability when the network splits? (Partition tolerance is a given) | Feed: availability. Booking: consistency |
| **Environment** | Limits of where it runs: mobile battery, low memory, slow networks? | Video on a weak 3G connection |
| **Scalability** | Bursty traffic, special events, read-heavy or write-heavy? | Sale days, New Year's Eve messages |
| **Latency** | Which requests must be fast, especially compute-heavy ones? | Search in Yelp < 500 ms |
| **Durability** | How bad is losing data? | Social posts: some tolerance. Bank: none |
| **Security** | Data protection, access control | Payments, personal data |
| **Fault tolerance** | Redundancy, failover, recovery | Booking stays up if one zone fails |
| **Compliance** | Laws and standards | Payment card rules, data-protection laws |

**Mnemonic:** *Cats Eat Sweet Lemons, Drinking Sugar-Free Coffee* → CAP, Environment, Scalability, Latency, Durability, Security, Fault tolerance, Compliance.

**Twitter-style NFRs as a model:** availability over consistency · scale to 100M+ DAU · feed renders in < 200 ms.

**Worth adding yourself:** observability. Say how you'd know the system works (metrics, alerts, dashboards) and where you'd look for bottlenecks.

---

## 5. Step 2: Core Entities

List the **nouns** the system stores and moves. Names only; fields come later. Say it's a first draft.

**Why not the full data model now?** You don't yet know what you'll need. New entities and relationships show up while designing. Add fields once you are in the high-level design and can see what state each request changes.

**Two questions that find entities:**
1. Who are the **actors**? Do they overlap (a user who is both buyer and seller)?
2. What **nouns or resources** do the functional requirements need?

**Name them well.** Interviewers notice clear naming. Twitter: User, Tweet, Follow.

- They come from the FRs: "driver books a spot and pays" → Driver, Spot, Booking, Payment.
- **Check:** every FR's main noun appears. Missing "Booking" in a booking system is a red flag.
- They become the request and response types of the API.
- Writing one down often surfaces a hidden problem early (Payment → idempotency; PriceEvent → duplicate alerts).

---

## 6. Step 3: API Design

The API is the **contract** between the system and its users. It usually maps to the FRs, and it guides the high-level design.

**Pick a protocol quickly**

| Protocol | When |
|---|---|
| **REST** | Default for almost every interview. HTTP methods on resources |
| **GraphQL** | Many client types needing different shapes of data (avoids over- and under-fetching) |
| **RPC (gRPC)** | Internal service-to-service calls where speed matters |
| **WebSockets / SSE** | Real-time pushes. Design the core REST API first, add these after |

**Twitter example**
```
POST /v1/tweets          body: { text }          → Tweet
GET  /v1/tweets/{tweetId}                        → Tweet
POST /v1/follows         body: { followeeId }    → Follow
GET  /v1/feed                                    → Tweet[]
```
No `userId` anywhere: the current user comes from the auth token in the header.

**Rules**
1. **One endpoint per functional requirement.**
2. **URLs name resources (nouns); the HTTP method is the verb.** `POST /bookings`, not `/book/spot`.
3. **Plural nouns, IDs in the path:** `/bookings/{bookingId}`.
4. **The user comes from the auth token**, never from the body. Otherwise anyone can act as anyone.
5. **The server owns server facts:** prices, availability, baselines are looked up, never trusted from the client.
6. **Idempotency key** (header) on writes that create things or move money.
7. **Pagination** with a cursor on list endpoints.

| Method | Meaning | Idempotent? |
|---|---|---|
| GET | Read | Yes |
| POST | Create / action | No → add an idempotency key |
| PUT | Replace | Yes |
| PATCH | Partial update | Depends |
| DELETE | Remove | Yes |

---

## 7. Step 4: High-Level Design

- Goal: **every functional requirement works**, even if it would be slow or fragile at scale. Don't overthink it.
- Go **endpoint by endpoint**: draw the path each API call takes (gateway → service → database) and build the design up one endpoint at a time.
- **Narrate the state changes:** for each request, say what changes in which database, cache or queue, from request to response.
- Generic pieces (auth, profiles) collapse into the gateway or one "standard" box.
- **Don't add complexity too early.** It's the most common way candidates never finish. When you spot a place for a cache or queue, **say it and write a one-line note**, then move on. Come back in the deep dives.
- **Fields next to the database:** when a request reaches storage, write the entity's important fields beside the DB box. Only the fields that matter to the design (skip obvious ones like name, email, password hash). Types aren't needed.
- Practise on the whiteboard tool your interview will use (often Excalidraw) so you don't fumble with it.

### Optional: data flow (~5 min)

For data-processing systems, list the pipeline as numbered steps before drawing. Skip it for normal request/response products.

Web crawler example: fetch seed URLs → parse HTML → extract URLs → store data → repeat.

---

## 8. Step 5: Deep Dives

Use the remaining time to **harden** the design:
1. Make sure it meets **every NFR**.
2. Handle **edge cases**.
3. Find and fix **bottlenecks**.
4. Answer the interviewer's **probes**.

How to run them:
- Start with the hardest NFR: **most load** or **strictest correctness**.
- For each: state the problem, give 2 options, compare on the NFR, pick one, say what you give up.
- **Seniority decides who leads.** Junior candidates get pointed to problems. At SDE-2 and above, find the problems yourself and lead.
- **Don't talk over the interviewer.** Leave room for questions; they have specific signals to collect, and steamrolling hurts the communication score.
- Then the failure walk-through: for each box, what if it **dies**, is **slow**, or **duplicates**? And how would you **know** (metrics, alerts)?

**Twitter example:** the simple design reads the feed by querying every followed user's tweets, which is far too slow. Deep dives: horizontal scaling, caches and sharding for 100M+ DAU, and **fan-out on write vs fan-out on read** for the < 200 ms feed.

**When the interviewer pulls you into a deep dive early:** answer their questions first. They may already have seen enough of the basics and want to test depth. Ask once, briefly, whether you can sketch the rest end to end first; if they say no, follow them, and come back to finish the design in the last minutes.

**Sanity-checking a latency target** (rough, simple requests in one data center): cache read ~single-digit ms, simple relational DB query ~tens of ms, simple web-server work ~10-20 ms. Add them up along the request path; without heavy processing you're usually inside ~100 ms.

---

## 9. Estimation: Only When a Number Decides

Say early: *"I'll skip detailed estimates up front and do the math during the design where it decides something."*

**Test:** "If this number were 100x bigger or smaller, would my design change?"

**Example: Top-K trending topics.** Counts per topic in a hash map + a min-heap of size K.
- ~1M distinct topics × ~100 B = 100 MB → one in-memory instance.
- ~1B distinct topics × ~100 B = 100 GB and millions of updates/s → shard counts by `hash(topic)`, each shard keeps a local top-K, merge into the global top-K.
- The heap holds only K items; the **count table** is what grows and decides sharding.

| Estimate | Changes design? |
|---|---|
| Distinct topics for Top-K | ✅ single node vs sharded |
| Driver location writes/s | ✅ SQL vs in-memory store |
| Concurrent bookers for the same spot | ✅ optimistic lock vs holds/queue |
| Storage of 10M profiles (~10 GB) | ❌ any DB |
| Total bookings stored per year (~5 GB) | ❌ any DB |

Numbers to know are in [F02 · Back-of-Envelope Estimation](#hld-f02).

---

## 10. Worked Example: Parking-Lot Booking

*Prompt: drivers find a mall's parking lot, book a slot for a time window, and pay.*

**Functional requirements**
1. Drivers can see available spots in a lot for a chosen time window.
2. Drivers can book a spot for a time window.
3. Drivers can pay for a booking.

**Non-functional requirements**
- No double booking: two bookings for the same spot never overlap in time (strong consistency on booking writes).
- Availability view may be ~10 s stale; the booking step re-checks.
- Search p99 < 500 ms.
- A paid booking is never lost; a double tap never books or charges twice.

**Core entities:** Driver, Vehicle, ParkingLot, ParkingSpot, **Booking**, **Payment**.

**API**
```
GET  /v1/lots?lat=..&lng=..                       → ParkingLot[] near the driver
GET  /v1/lots/{lotId}/spots?start=..&end=..       → available ParkingSpot[]
POST /v1/bookings  {spotId, start, end}           → Booking {status: HELD, expiresAt}
     header Idempotency-Key
POST /v1/bookings/{bookingId}/payment {method}     → Booking {status: CONFIRMED}
     header Idempotency-Key
```

**High-level design**

```mermaid
flowchart LR
    D["Driver app"] --> G["API Gateway<br/>auth"]
    G --> S["Search Service"]
    G --> B["Booking Service"]
    S --> DB[("Bookings DB<br/>Postgres")]
    B --> DB
    B --> P["Payment Service"]
    P --> PG["Payment gateway"]
```

**Deep dive 1: preventing double booking**

| Option | How | Trade-off |
|---|---|---|
| Pessimistic lock | `SELECT ... FOR UPDATE` on the spot row, check overlaps, insert | Simple and correct; blocks under contention |
| Optimistic check | Insert, then a DB constraint rejects overlaps (Postgres exclusion constraint on spot + time range), or version check | No blocking; retries on conflict |
| Fixed time slots | Split the day into 30-min slots; `UNIQUE(spot_id, slot_start)` per slot row | Simplest constraint; less flexible windows |

Choice: database-enforced (exclusion constraint or unique slot rows), because it stays correct even with app bugs and races.

**Deep dive 2: hold, pay, release**
- `POST /bookings` saves the booking as **HELD** with `expiresAt = now + 10 min` before any charge.
- Payment success → **CONFIRMED**. No payment by expiry → a job marks it **EXPIRED** and the spot frees up.
- Payment uses the idempotency key → no double charge. Payment succeeded but our service crashed → reconcile with the gateway's records.

**Estimate that matters:** concurrent bookers for the same spot. Normal mall: low contention → optimistic is fine. Concert night: 5,000 drivers for 500 spots → holds with expiry, maybe a queue.

---

## 11. Worked Example: Zomato Ordering

- **Requirements close:** "1M orders/day ≈ 10/s avg, ~50/s at meal peaks. A paid order must never be lost or duplicated. Rider location may be 5 s stale."
- **Entities:** Customer, Restaurant, MenuItem, Order, Payment, Rider.
- **Core path:** Customer app → API Gateway → Order Service → Order DB (save as PENDING_PAYMENT) → Payment Service (idempotency key) → mark PAID → Kafka `OrderPaid` → Restaurant Service → restaurant app; reject or 3-min timeout → refund.
- **Why Kafka:** if the restaurant side is down, the paid order waits instead of disappearing.

---

## 12. My Mistakes and Fixes

| Round | Mistake | Fix |
|---|---|---|
| Price-Drop (Oct) | Requirements took 30 of 50 min | 5-min hard stop, then propose and move on |
| Price-Drop | Strong consistency for alerts | Per data path; alerts are eventual |
| Price-Drop | Client sent the baseline price | Server owns server facts |
| F01 learn (Dec 11) | "System should be scalable" | In context + number |
| F01 learn | Missed double-tap duplicates | Idempotency key on create/charge writes |
| F01 learn | Called staleness "latency" | Latency vs freshness |
| Parking lot (Dec 11) | "No stale data" for availability | Browse can be stale; the booking write is strict |
| Parking lot | No numbers in NFRs | Every NFR gets a number |
| Parking lot | Missed **Booking** and **Payment** entities | Every FR's noun must appear |
| Parking lot | Verbs in URLs, no methods or responses | Nouns + HTTP methods + response type |
| Parking lot | Payment attached to a spot | Payment belongs to a booking |
| Parking lot | "Idempotency prevents data loss" | Idempotency prevents duplicates; saving first + reconciliation prevents loss |

---

## 13. Interview Questions with Answers

**Q1. Why list core entities before the API?**
They give the API its request and response types, and missing nouns reveal missing features early.

**Q2. Why shouldn't the client send `userId` in the body?**
The identity must come from the verified auth token; trusting the body lets users act as others.

**Q3. What goes in the high-level design vs the deep dives?**
HLD makes every functional requirement work. Deep dives change the design to meet the NFRs: caching, queues, locks, sharding.

**Q4. When do you estimate?**
When a number decides between designs: single node vs sharded, SQL vs in-memory, one worker vs many. Skip numbers that change nothing.

**Q5. What makes an NFR useful?**
It names the part of the system and gives a measurable target.

**Q6. Can browsing data be stale in a booking system?**
Yes, if the booking write re-checks and rejects conflicts. Strong consistency is needed on the write, not on every read.

**Q7. Why is POST not idempotent, and how do you fix it?**
Repeating a POST creates another resource. Send an idempotency key; the server stores it and returns the first result on repeats.

**Q8. The interviewer says "skip the API". What do you do?**
Skip it. They are telling you what they care about; move to the design.

**Q9. You're at minute 30 with no diagram. What now?**
Say you're behind and draw the core path immediately. An end-to-end rough design beats a perfect API spec.

**Q10. How do you choose which deep dive to do first?**
The NFR that is hardest to meet: most load or strictest correctness, and the one the interviewer hints at.

**Q11. What are the four areas of the system design rubric?**
Problem navigation, solution design, technical excellence, and communication and collaboration.

**Q12. Why only the top 3 functional requirements?**
The rest of the round is spent meeting them. More requirements mean less depth and a risk of not finishing, and interviewers grade your ability to focus.

**Q13. When would you use GraphQL or gRPC instead of REST?**
GraphQL when many clients need different shapes of the same data. gRPC for fast internal service-to-service calls. REST otherwise.

**Q14. You notice a cache would help during the high-level design. What do you do?**
Say so, write a one-line note, and keep building the basic flow. Add the cache in the deep dives, tied to the NFR it serves.

**Q15. When do you add a data flow step?**
Only for data-processing systems (crawlers, pipelines, ETL), where the order of processing stages shapes the design.

---

## 14. Practice Drills

For each prompt, write FRs, 2 quantified NFRs, core entities, and the API. Answers below.

1. Hotel room booking (like OYO).
2. Food delivery rating and review.
3. Cab sharing where riders split a fare.

**Answers (one acceptable version)**
1. FRs: search hotels by city and dates, book a room, pay. NFRs: a room is never double-booked for overlapping nights (strong); search p99 < 500 ms. Entities: Guest, Hotel, RoomType, Room, Booking, Payment. API: `GET /hotels?city&checkIn&checkOut`, `POST /bookings {roomTypeId, checkIn, checkOut}` + Idempotency-Key, `POST /bookings/{id}/payment`.
2. FRs: rate an order, write a review, see a restaurant's reviews. NFRs: one review per order (unique constraint); restaurant rating may lag ~1 min (eventual). Entities: Customer, Order, Review, Restaurant. API: `POST /orders/{orderId}/review`, `GET /restaurants/{id}/reviews?cursor=`.
3. FRs: request a shared ride, match co-riders, split the fare. NFRs: a seat is never assigned twice; match within ~10 s. Entities: Rider, Driver, Trip, Seat, FareSplit, Payment. API: `POST /ride-requests`, `GET /trips/{tripId}`, `POST /trips/{tripId}/payment`.
