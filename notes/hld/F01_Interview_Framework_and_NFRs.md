# F01 · Interview Framework, Timeboxing and NFRs

**Phase 1 · Week 1 · Foundations** · Learned 11 Dec 2026 (learn mode score 4.0)

> **Why this is first:** in the baseline round (Price-Drop Alerts, 3/10) requirements took 30 of 50 minutes, so the diagram and the deep dive never happened. The round is judged on whether you can **drive** a vague problem to a defensible design in 45 minutes.

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [1. What the Interviewer Is Checking](#1-what-the-interviewer-is-checking)
- [2. The 45-Minute Time Box](#2-the-45-minute-time-box)
- [3. Functional vs Non-Functional Requirements](#3-functional-vs-non-functional-requirements)
- [4. How to Write NFRs with Numbers](#4-how-to-write-nfrs-with-numbers)
- [5. Closing Requirements in 3 Sentences](#5-closing-requirements-in-3-sentences)
- [6. Drawing the Core Path First](#6-drawing-the-core-path-first)
- [7. Choosing the Deep Dive](#7-choosing-the-deep-dive)
- [8. Failure Walk-through](#8-failure-walk-through)
- [9. Worked Example: Zomato Ordering](#9-worked-example-zomato-ordering)
- [10. Common Mistakes (Mine)](#10-common-mistakes-mine)
- [11. Interview Questions with Answers](#11-interview-questions-with-answers)
- [12. Practice Drills](#12-practice-drills)

---

## Quick Revision

| | |
|---|---|
| **Goal of the round** | Drive a vague prompt to a defensible design in 45 min; every step leaves an output on the board |
| **Time box** | Req 5 · Estimate 5 · API 5 · Data model 5 · Diagram 10 · Deep dive 10 · Failures 5 |
| **FR vs NFR** | FR = what it does (feature). NFR = how well it must do it (scale, latency, availability, consistency, durability, freshness) |
| **NFR rule** | No adjectives. Every NFR has a number: per-second load, p99 ms, uptime %, seconds of staleness |
| **Consistency rule** | Decide **per data path**: money and bookings strong; feeds, locations, alerts eventual |
| **Close requirements** | "I'll assume X/day ≈ Y/s avg, Z/s peak. NFRs: ... If that works, I'll move to the API." |
| **Diagram** | Core path end to end first. Generic boxes (auth, profile) collapse into one |
| **Deep dive** | Where load or correctness is hardest. Name 2 options, compare, pick |
| **Failures** | For each box: dies? slow? duplicates? |
| **Always mention** | Idempotency key on every write that moves money or creates orders |

---

## 1. What the Interviewer Is Checking

At SDE-2 level the bar is not "knows every technology". It is:

1. **You drive.** You propose scope and numbers, the interviewer corrects. Asking "what should the scale be?" and waiting gives the round away.
2. **Every choice has a reason tied to a requirement.** "Kafka, because ingest is 25k/s, spiky, and consumers are slower" beats "I'll add Kafka".
3. **You find the hard part yourself** and go deep on it.
4. **You think about failure** without being asked: retries, duplicates, a box going down.
5. **You manage time.** You say where you are: "minute 10, moving to the API".

---

## 2. The 45-Minute Time Box

```mermaid
flowchart LR
    R["Requirements<br/>0-5 min"] --> E["Estimates<br/>5-10"]
    E --> A["API<br/>10-15"]
    A --> D["Data model<br/>15-20"]
    D --> H["Diagram<br/>20-30"]
    H --> X["Deep dive<br/>30-40"]
    X --> F["Failures<br/>40-45"]
```

| Step | Minutes | What must be on the board when it ends |
|---|---|---|
| Requirements | 5 | 3-4 functional requirements, 2-4 NFRs with numbers, out-of-scope list |
| Estimates | 5 | Avg and peak QPS for the heavy path, storage, one number that drives a design choice |
| API | 5 | 3-5 endpoints, with idempotency key on writes |
| Data model | 5 | Access patterns listed, then tables and keys derived from them |
| Diagram | 10 | Core path end to end, then extra boxes only if a requirement needs them |
| Deep dive | 10 | Hardest component, 2 options, trade-off, choice |
| Failures | 5 | Each box: what if it dies, slows down, or sends duplicates |

**Signposting phrases**
- "I'll spend about 5 minutes on requirements, then estimate."
- "I'm at minute 20, let me draw the end-to-end flow."
- "The hardest part here is X. I'd like to go deep on that, unless you'd prefer something else."

---

## 3. Functional vs Non-Functional Requirements

- **Functional requirement (FR):** a feature. "The customer can see the rider's location on a map."
- **Non-functional requirement (NFR):** a quality the feature must have. "The location is at most 5 s old and tracking is up 99.9% of the time."

**Test:** remove it. Does the product lose a feature (FR), or still have it but become slow, flaky or wrong under load (NFR)?

| NFR | Question it answers | Example with a number |
|---|---|---|
| Scale | How much traffic and data? | 2M orders/day, 3x at dinner peak |
| Latency | How long can a request take? | Status API p99 < 200 ms |
| Availability | How much downtime is OK? | 99.9% ≈ 43 min/month; 99.99% ≈ 4.3 min/month |
| Consistency | Can users see stale or out-of-order data? | Map 5 s stale is fine; "delivered" never before "picked up" |
| Durability | Can we ever lose it? | Payments never; a few location pings fine |
| Freshness | How soon must a change show up? | Price-drop alert within 5 min |
| Security / compliance | Only when the domain needs it | Payments, health data, PII |

> **Latency vs freshness:** latency is how long a request takes. Freshness (staleness) is how old the data on screen is. "Location within 5 s" is freshness.

**Why NFRs matter:** they decide the design. Same feature, different NFRs, different system:
- Rider location at 100 orders/day → one Postgres table, app polls.
- Rider location at 25k pings/s, 5 s freshness → in-memory latest-location store + push over WebSockets.

---

## 4. How to Write NFRs with Numbers

**Step 1. Ask "what would make the user angry?"** Each answer is an NFR.

| Angry user (Ola) | NFR type | Number |
|---|---|---|
| "Tapped Book and waited forever" | Latency | Driver matched within ~5 s |
| "App down when I needed a cab" | Availability | Booking 99.99% |
| "Two of us got the same driver" | Consistency | No double assignment, strong consistency on driver state |
| "Car on the map jumps around" | Freshness | Location ≤ 5 s stale |
| "Charged but no ride" | Durability / correctness | Paid booking never lost; duplicate taps do not double-charge |

**Step 2. Put a common-sense number on each.** Pick the 2-3 that matter most for this product.

**Step 3. Convert daily volume to per second.** 86,400 s/day → round to **10⁵** (1 lakh).

| Per day | ≈ Per second |
|---|---|
| 1M | 10 |
| 10M | 100 |
| 100M | 1,000 |
| 1B | 10,000 |

Peak = average × 2-5 (state why: "orders cluster at lunch and dinner"), ×10 for flash sales.

**Step 4. Find the real load.** Ola: bookings are ~100/s at peak, but 500k online drivers sending location every 5 s = **100k writes/s**. That number, not bookings, shapes the design.

---

## 5. Closing Requirements in 3 Sentences

**Template**
> "I'll assume **[X per day]**, so about **[Y/s average, Z/s peak]**; **[heaviest path]** is the real load. For NFRs: **[latency with number]**, **[consistency rule per data path]**, **[availability %]**. If that works, I'll move to **[next step]**."

**Ola example**
> "I'll assume 2M rides a day, so about 20 bookings/s on average and ~100/s at office peak, plus ~100k driver location updates/s, which is the real load. A rider should be matched within ~5 s, a driver must never be assigned two rides so driver state needs strong consistency, and the map can be 5 s stale. Booking should be 99.99% available. If that sounds right, I'll move to the API."

---

## 6. Drawing the Core Path First

**Trap:** at minute 27 you are still drawing user, auth, profile and settings services. Those exist in every system and show nothing about this one.

**Fix:** collapse them into one "Auth / User (standard)" box (or put auth inside the API gateway), then draw the **one path that delivers the main feature, end to end**. Add other boxes only when a requirement needs them.

> "I'll treat auth and profiles as standard and skip them. Let me draw the order flow end to end."

**Rule:** every box should be traceable to a requirement. If asked "why is this queue here?", point at the NFR.

---

## 7. Choosing the Deep Dive

Pick the component where an NFR is **hardest to meet**: most load, strictest correctness, or both.

| Hard because of | Typical deep dives |
|---|---|
| Load | Fan-out, location ingest, hot keys, feed generation |
| Correctness | Payments, seat booking, inventory, exactly-once notifications |

Then: **name 2 options, compare on the NFRs, pick one, say what you give up.**

> **Not a reason:** "users might see stale data" when the NFR allows staleness. In Price-Drop Alerts the deep dive is fan-out because of **volume** (5M sends, provider rate limits) and **exactly-once delivery**, not consistency.

---

## 8. Failure Walk-through

For each box on the diagram, ask three questions:

| Question | Typical answer |
|---|---|
| What if it **dies**? | Replicas behind a load balancer; queue holds work; leader failover |
| What if it is **slow**? | Timeouts, circuit breaker, backpressure, autoscale consumers |
| What if it **duplicates**? | Idempotency key, dedupe store, unique constraint |

Also: what if a downstream third party (payment gateway, FCM) is down? → retry with backoff, then DLQ, then reconcile.

---

## 9. Worked Example: Zomato Ordering

**Requirements close (minute 5)**
> "1M orders/day, so ~10/s average and ~50/s at lunch and dinner peaks. A paid order must never be lost or duplicated: it reaches the restaurant or is refunded automatically. Rider location can be 5 s stale. Moving to the API."

**Core path**

```mermaid
flowchart TB
    C["Customer app"] --> G["API Gateway<br/>auth, rate limit"]
    G --> O["Order Service"]
    O --> ODB[("Order DB<br/>status PENDING_PAYMENT")]
    O --> P["Payment Service<br/>idempotency key"]
    P --> O
    O --> K[["Kafka: OrderPaid"]]
    K --> RS["Restaurant Service"]
    RS --> RA["Restaurant app<br/>accept / reject"]
    RS -. "reject or 3-min timeout" .-> P
```

Why each box exists:
- **Order DB, saved first:** if anything crashes later, there is a record to fix or refund.
- **Idempotency key on payment:** a double tap on a slow network does not charge twice.
- **Kafka between order and restaurant:** if the restaurant service is down, the paid order waits in the queue instead of disappearing. This is what makes "never lost" true.
- **Refund is an action of Payment Service**, triggered on reject or timeout, not a separate service.

**Deep dive candidates:** the order → payment → restaurant handoff (correctness), or rider location ingest (load).

---

## 10. Common Mistakes (Mine)

| Mistake | Fix |
|---|---|
| Requirements took 30 of 50 min | Hard stop at 5 min with the 3-sentence close |
| "The system should be scalable" | Replace with per-second numbers |
| Guessed latency targets (ms, 1 s, 5 s) | Derive them: 5M pushes ÷ 1k/s per worker = 5,000 worker-seconds → target is minutes |
| Chose strong consistency for alerts | Decide per data path; alerts are eventual |
| Missed double tap / duplicate send | Idempotency key on every order, payment, notification |
| Called staleness "latency" | Latency = request time; freshness = age of shown data |
| Auth drawn as a step | Auth lives in the gateway |
| Deep dive reason = "inconsistency" | Reason = load or correctness the NFR demands |

---

## 11. Interview Questions with Answers

**Q1. The interviewer gives no numbers. What do you do?**
Propose them: "I'll assume 10M DAU and 3x peak; tell me if you want a different scale." Then continue.

**Q2. How many NFRs should you list?**
Two to four that actually change the design. Listing ten generic ones wastes time.

**Q3. Why convert per-day numbers to per-second?**
Capacity of databases, caches and servers is measured per second. A per-second peak tells you whether one Postgres is enough or you need partitioning, caching or a queue.

**Q4. What is the difference between 99.9% and 99.99% availability?**
About 43 minutes vs 4.3 minutes of downtime a month. Each extra nine usually means more redundancy (multi-AZ, multi-region) and more cost.

**Q5. When is strong consistency required?**
When a stale or conflicting read causes real harm: money movement, inventory and seat allocation, assigning one driver to one ride, uniqueness (usernames).

**Q6. When is eventual consistency fine?**
When short staleness is invisible or harmless: feeds, like counts, locations, recommendations, notifications.

**Q7. The interviewer interrupts with a different deep dive. What do you do?**
Follow them. They are telling you what they want to evaluate. Note your planned deep dive in one line and move.

**Q8. You are at minute 35 with no diagram. What now?**
Say so and recover: "I'm behind; let me draw the core path now and come back to details." A rough end-to-end diagram beats a perfect API spec.

**Q9. What is an idempotency key?**
A unique ID the client sends with a write. The server stores it with the result; a retry with the same key returns the stored result instead of repeating the action.

**Q10. Why does the deep dive need two options?**
Comparing options shows you understand the trade-off space. One option with no alternative looks like the only thing you know.

---

## 12. Practice Drills

Close requirements in 3 sentences for each. Answers below.

1. BookMyShow, 5M tickets/day.
2. WhatsApp, 50B messages/day.
3. Instagram likes, 1B likes/day.

**Answers (one acceptable version)**
1. ~50/s avg, ~500/s at a blockbuster release (10x). A seat must never be sold twice (strong consistency on seat state). Seat hold expires after ~10 min. Booking p99 < 1 s.
2. ~500k msgs/s avg (50B ÷ 10⁵), ~1M/s peak. Messages never lost once the sender sees one tick; per-chat ordering preserved; delivery < 1 s when the recipient is online.
3. ~10k/s avg, higher on viral posts (hot keys). Like counts can be a few seconds stale (eventual); a user's own like must show immediately (read-your-writes); a user cannot like twice (idempotent per userId, postId).
