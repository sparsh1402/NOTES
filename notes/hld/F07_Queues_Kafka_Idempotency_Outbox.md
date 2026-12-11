# F07 · Queues, Kafka, Delivery Semantics, Idempotency and Outbox

**Phase 1 · Week 2 · Foundations**

> **Why this matters for me:** in the baseline round I skipped missed and duplicate notifications three times. This note is the fix. The default reliable design is: **at-least-once delivery + idempotent consumers + retries with backoff + a DLQ**, and the **outbox pattern** so a DB write and its event never diverge.

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [1. Why Use a Queue](#1-why-use-a-queue)
- [2. Queue vs Log (SQS/RabbitMQ vs Kafka)](#2-queue-vs-log-sqsrabbitmq-vs-kafka)
- [3. Kafka Essentials](#3-kafka-essentials)
- [4. Delivery Semantics](#4-delivery-semantics)
- [5. Idempotency](#5-idempotency)
- [6. The Dual-Write Problem and the Outbox Pattern](#6-the-dual-write-problem-and-the-outbox-pattern)
- [7. Retries, Backoff and DLQ](#7-retries-backoff-and-dlq)
- [8. Backpressure and Consumer Lag](#8-backpressure-and-consumer-lag)
- [9. Worked Example: Notification Pipeline](#9-worked-example-notification-pipeline)
- [10. Common Mistakes](#10-common-mistakes)
- [11. Interview Questions with Answers](#11-interview-questions-with-answers)
- [12. Practice Drills](#12-practice-drills)

---

## Quick Revision

| | |
|---|---|
| **Queues give** | Decoupling, buffering spikes, retries, async work, fan-out |
| **Queue (SQS, RabbitMQ)** | Message deleted when acked; per-message ack; good for task distribution |
| **Log (Kafka)** | Append-only, retained for days; consumers track offsets; replayable; ordered per partition |
| **Kafka ordering** | Only **within a partition**. Same key → same partition → ordered |
| **Consumer group** | Each partition read by one consumer in the group; parallelism ≤ partitions |
| **At-most-once** | Ack before processing → may lose |
| **At-least-once** | Ack after processing → may duplicate. **Default** |
| **Exactly-once effect** | At-least-once + idempotent consumer (dedupe key or upsert) |
| **Idempotency key** | Unique ID per logical operation; store processed keys (unique constraint or Redis `SET NX` with TTL) |
| **Outbox** | Write business row + event row in one DB transaction; relay publishes events |
| **Retries** | Exponential backoff + jitter, capped attempts, then **DLQ** |
| **Poison message** | Always fails → goes to DLQ after N tries, does not block the partition |

---

## 1. Why Use a Queue

| Problem | Queue helps by |
|---|---|
| Producer faster than consumer (spiky load) | Buffering, consumers drain at their pace |
| Slow work in the request path (emails, video encode) | Return fast, process async |
| Downstream outage | Messages wait instead of failing the user |
| One event, many reactions | Fan-out to several consumers |
| Need replay or audit | Kafka retains history |

Cost: eventual consistency, more moving parts, and you must handle duplicates and ordering.

---

## 2. Queue vs Log (SQS/RabbitMQ vs Kafka)

| | Message queue (SQS, RabbitMQ) | Log (Kafka, Kinesis, Pulsar) |
|---|---|---|
| After consume | Message removed on ack | Message stays until retention expires |
| Replay | No | Yes, reset offsets |
| Ordering | Best effort (SQS FIFO: per group) | Per partition |
| Consumers | Competing consumers share a queue | Many consumer groups each read everything |
| Per-message retry / delay | Built in (visibility timeout, DLQ) | Build it (retry topics, DLQ topic) |
| Throughput | High | Very high (sequential disk writes, batching) |
| Use when | Task queues, jobs, simple async work | Event streams, many subscribers, high volume, replay |

---

## 3. Kafka Essentials

```mermaid
flowchart LR
    P["Producers"] --> T
    subgraph T["Topic: price-changes"]
        P0["Partition 0"]
        P1["Partition 1"]
        P2["Partition 2"]
    end
    P0 --> C1["Consumer 1"]
    P1 --> C2["Consumer 2"]
    P2 --> C3["Consumer 3"]
    subgraph G["Consumer group: drop-evaluator"]
        C1
        C2
        C3
    end
```

- **Topic** split into **partitions**. Each partition is an ordered, append-only log; each message has an **offset**.
- **Key → partition:** `hash(key) % partitions`. Use the entity ID (productId, orderId) as the key so all its events are in order.
- **Consumer group:** partitions are divided among consumers; one partition → one consumer in the group. Max parallelism = number of partitions.
- **Offsets:** the consumer commits the offset after processing. Crash before commit → messages are re-read (that is at-least-once).
- **Replication:** each partition has a leader and followers (replication factor 3). `acks=all` + `min.insync.replicas=2` → acknowledged writes survive a broker loss.
- **Retention:** by time (e.g. 7 days) or size; **compacted topics** keep the latest value per key.
- **Rebalancing:** when consumers join or leave, partitions move; processing pauses briefly.
- **Hot partition:** one very busy key overloads one partition. Fix: more specific key, or salt the key when strict ordering is not needed.

---

## 4. Delivery Semantics

| Semantics | How | Risk | Use |
|---|---|---|---|
| **At-most-once** | Commit/ack, then process | Lost messages on crash | Metrics, logs where loss is OK |
| **At-least-once** | Process, then commit/ack | Duplicates on crash or retry | **Default for business events** |
| **Exactly-once** | Kafka transactions (read-process-write within Kafka), or at-least-once + idempotent side effects | Complex; external side effects (push, email, payment) are never truly exactly-once | Payments, notifications: achieve **effectively once** via idempotency |

**Interview line:** "The pipeline is at-least-once; consumers are idempotent using key X, so the effect is exactly once."

---

## 5. Idempotency

An operation is idempotent if doing it twice has the same effect as once.

**Where duplicates come from:** user double-taps, client retries after a timeout, consumer crashes before committing an offset, producer retries, rebalances.

**How to implement**

| Technique | Example |
|---|---|
| Client-generated idempotency key | `POST /orders` with header `Idempotency-Key: uuid`; server stores key → result; repeat returns the stored result |
| Unique constraint | `UNIQUE(idempotency_key)` or `UNIQUE(user_id, product_id, price_event_id)` |
| Dedupe store | Redis `SET notif:{key} 1 NX EX 86400`; if it returns false, skip |
| Upsert / conditional write | `INSERT ... ON CONFLICT DO NOTHING`; DynamoDB `attribute_not_exists` |
| Natural idempotency | `SET status = SHIPPED` (not `count = count + 1`) |
| Version check | Apply event only if `event.version > row.version` |

**Choosing the key:** it must identify the **logical operation**, not the attempt. For a price-drop alert: `(userId, productId, priceEventId)`. For a payment: the client's checkout ID.

**Order of operations for a side effect (send a push):**
1. Check-and-reserve the key (`SET NX`) → if exists, skip.
2. Send.
3. On failure, delete or mark the key retryable so the retry can send.

---

## 6. The Dual-Write Problem and the Outbox Pattern

**Problem:** the service writes the DB and then publishes to Kafka. If it crashes between the two, the DB says "PAID" but no event is published (or the event is published but the DB transaction rolled back).

**Outbox pattern:** write the business change **and** an event row in the **same local transaction**. A relay (poller or CDC like Debezium) publishes outbox rows to Kafka and marks them sent.

```mermaid
sequenceDiagram
    participant S as Order Service
    participant DB as Order DB
    participant R as Outbox Relay or CDC
    participant K as Kafka
    participant C as Consumer
    S->>DB: BEGIN, update order PAID, insert outbox event, COMMIT
    R->>DB: read new outbox rows
    R->>K: publish OrderPaid (key orderId)
    K-->>R: ack
    R->>DB: mark rows sent
    K->>C: deliver OrderPaid
    C->>C: dedupe on eventId, then process
```

- Atomic: either both the order change and the event exist, or neither.
- The relay may publish twice (crash after publish, before marking) → consumers must be idempotent on `eventId`.
- **Inbox pattern** on the consumer side: store processed event IDs in the same transaction as the consumer's own DB change.

---

## 7. Retries, Backoff and DLQ

- **Retry only transient errors** (timeouts, 503, throttling). Do not retry validation errors.
- **Exponential backoff with jitter:** wait `base × 2^attempt` plus random jitter, capped. Prevents synchronized retry storms.
- **Cap attempts** (e.g. 5), then send to a **dead-letter queue (DLQ)** with the error.
- **Kafka retry topics:** main topic → `retry-1m` → `retry-10m` → `dlq`, so a failing message does not block its partition.
- **DLQ is not a trash bin:** alert on it, inspect, fix, and replay.
- **Timeouts + circuit breaker** on calls to third parties (payment gateway, FCM) so a slow dependency does not exhaust your threads.

---

## 8. Backpressure and Consumer Lag

- **Consumer lag** = latest offset − committed offset. The key health metric for a pipeline.
- Lag growing → add consumers (up to partition count), batch work, or shed low-priority work.
- **Backpressure:** slow the producer or reject new work when downstream is saturated, instead of letting queues grow forever.
- Plan partitions for peak: if one consumer handles 1k msgs/s and peak is 30k/s, you need ≥ 30 partitions (plus headroom).

---

## 9. Worked Example: Notification Pipeline

Requirements: 5M pushes for a hot product, each user notified exactly once, within minutes.

```mermaid
flowchart LR
    PE[["price-changes"]] --> EV["Drop Evaluator"]
    EV --> FJ[["fanout-jobs<br/>one job per bucket"]]
    FJ --> FW["Fan-out Workers"]
    FW --> NQ[["notify-batches"]]
    NQ --> NW["Notification Workers<br/>dedupe in Redis"]
    NW --> PR["FCM / APNs"]
    NW -. "after 5 failures" .-> DLQ[["notify-dlq"]]
```

- Price service writes price + outbox → `price-changes` (key productId, ordered per product).
- Evaluator emits one job per bucket of watchers (F03 bucketed table).
- Workers send batches; before each send, `SET NX notif:{userId}:{productId}:{priceEventId}`.
- Provider throttling → backoff with jitter; persistent failure → DLQ and alert.
- Lag metric on each topic drives autoscaling.

---

## 10. Common Mistakes

| Mistake | Fix |
|---|---|
| "Kafka guarantees exactly once" for side effects | At-least-once + idempotent consumer |
| No idempotency key on payments / notifications | Always name the key and where it is stored |
| Publishing to Kafka after DB commit with no outbox | Outbox or CDC |
| Global ordering assumption | Ordered only per partition; pick the key accordingly |
| Infinite retries on a poison message | Cap, then DLQ |
| More consumers than partitions | Extra consumers sit idle; add partitions |
| Retries without jitter | Exponential backoff + jitter |

---

## 11. Interview Questions with Answers

**Q1. How does Kafka keep order?**
Only within a partition. Messages with the same key go to the same partition, so per-entity order holds if you key by that entity.

**Q2. At-least-once vs exactly-once?**
At-least-once may deliver duplicates; exactly-once needs coordination. For external side effects you implement exactly-once **effect** with idempotent consumers.

**Q3. What is the outbox pattern and why?**
Writing the state change and the event in one DB transaction, then publishing from the outbox. It removes the crash window between "DB updated" and "event sent".

**Q4. How do you design an idempotency key?**
Identify the logical operation (not the attempt), make it unique, store it with a TTL or as a unique constraint, and check it before the side effect.

**Q5. What is a DLQ?**
A queue for messages that failed after the maximum retries. Monitored, inspected, fixed and replayed.

**Q6. How many partitions?**
At least peak throughput ÷ per-consumer throughput, with headroom; partitions are hard to reduce later.

**Q7. Consumer lag keeps growing. What do you do?**
Scale consumers up to the partition count, batch, optimize the slow step, add partitions for future growth, and apply backpressure or shed non-critical work.

**Q8. SQS or Kafka for sending emails?**
SQS (or RabbitMQ) is enough: task-style work, built-in visibility timeout and DLQ, no replay needed. Kafka if the same events feed many other consumers or need replay.

**Q9. Can a consumer rebalance cause duplicates?**
Yes. Messages processed but not committed before the rebalance are re-delivered to the new owner. Idempotency covers it.

---

## 12. Practice Drills

1. A payment succeeds at the gateway but your service crashes before saving. The client retries. What prevents a double charge?
2. Choose the Kafka key for: (a) order events, (b) chat messages, (c) driver location updates.
3. Your email consumer fails on one malformed message forever. What happens without a DLQ, and how do you fix it?

**Answers**
1. The client resends the same idempotency key; the payment gateway (and your service) dedupe on it and return the original result. Also reconcile with the gateway's records.
2. (a) orderId. (b) chatId (order inside a chat). (c) driverId (latest-wins per driver).
3. The partition is blocked (Kafka) or the message retries forever. Cap retries, move it to a DLQ, alert, fix and replay.
