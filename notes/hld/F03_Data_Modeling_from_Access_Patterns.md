# F03 · Data Modeling from Access Patterns

**Phase 1 · Week 1 · Foundations**

> **Why this matters for me:** in the baseline round I picked DynamoDB but gave no partition key, no secondary index for the second access pattern, and no plan for hot partitions. The rule: **list the queries first, then derive the keys.** The database choice comes after.

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [1. The Method](#1-the-method)
- [2. SQL vs NoSQL: How to Choose](#2-sql-vs-nosql-how-to-choose)
- [3. Indexes in SQL](#3-indexes-in-sql)
- [4. Keys in NoSQL (Partition Key and Sort Key)](#4-keys-in-nosql-partition-key-and-sort-key)
- [5. Secondary Indexes and Denormalization](#5-secondary-indexes-and-denormalization)
- [6. Hot Partitions and How to Fix Them](#6-hot-partitions-and-how-to-fix-them)
- [7. Pagination](#7-pagination)
- [8. Worked Example: Price-Drop Watches (Redo)](#8-worked-example-price-drop-watches-redo)
- [9. Worked Example: Zomato Orders](#9-worked-example-zomato-orders)
- [10. Common Mistakes](#10-common-mistakes)
- [11. Interview Questions with Answers](#11-interview-questions-with-answers)
- [12. Practice Drills](#12-practice-drills)

---

## Quick Revision

| | |
|---|---|
| **Order** | Access patterns → keys → tables → database choice |
| **Access pattern** | "Get X by Y, sorted by Z, filtered by W", with its QPS |
| **SQL when** | Relations and joins, transactions across rows, strong consistency, moderate scale |
| **NoSQL when** | Very high write rate, known simple queries, horizontal scale, flexible schema |
| **Partition key** | Decides **which node** holds the row. Must spread load and match the main query's equality filter |
| **Sort key** | Orders rows **inside** a partition. Enables range queries (`time > t`, `price <= p`) |
| **Second access pattern** | Global secondary index, or a second table written together (denormalize) |
| **Hot partition** | One key gets too much traffic → bucket the key (`productId#0..N`), cache, or split |
| **SQL composite index** | Leftmost-prefix rule: index (a, b, c) helps `a`, `a,b`, `a,b,c`, not `b` alone |
| **Pagination** | Cursor (last key seen), not OFFSET |

---

## 1. The Method

```mermaid
flowchart LR
    A["List access patterns<br/>with QPS"] --> B["Pick keys that<br/>serve each pattern"]
    B --> C["Group into tables<br/>or indexes"]
    C --> D["Choose database<br/>that fits"]
    D --> E["Check hot keys<br/>and growth"]
```

Write access patterns like this:

| # | Pattern | Type | QPS (peak) |
|---|---|---|---|
| AP1 | Get order by orderId | Read, point | 5k/s |
| AP2 | List a customer's orders, newest first | Read, range | 1k/s |
| AP3 | List active orders for a restaurant | Read, range | 2k/s |
| AP4 | Create order | Write | 50/s |

Each pattern answers: **what do I filter by exactly (equality), what do I sort or range by, how often?**

---

## 2. SQL vs NoSQL: How to Choose

| Need | Lean SQL (Postgres, MySQL) | Lean NoSQL (DynamoDB, Cassandra) |
|---|---|---|
| Multi-row transactions | ✅ ACID | Limited |
| Ad-hoc queries, joins, reporting | ✅ | ❌ queries must be planned |
| Write rate | Up to a few k/s per primary (more with sharding) | 100k+/s by adding nodes |
| Schema | Fixed, enforced | Flexible |
| Consistency | Strong by default | Often tunable / eventual |
| Typical data | Orders, payments, users, bookings | Events, time series, messages, watches, feeds |

**Good interview phrasing:** "Orders need transactions and are only 50 writes/s, so Postgres. Location pings are 100k/s, append-heavy, queried only by rider and time, so Cassandra or Redis."

You can use both in one system. That is normal.

---

## 3. Indexes in SQL

- **B-tree index:** sorted structure; serves equality, range and ORDER BY on the indexed columns. Default in Postgres and MySQL.
- **Composite index (a, b, c):** works for queries on `a`, `a, b`, `a, b, c` (leftmost prefix). Not for `b` alone.
- **Order columns as: equality filters first, then the range or sort column.** Query `WHERE restaurant_id = ? AND status = 'ACTIVE' ORDER BY created_at DESC` → index `(restaurant_id, status, created_at)`.
- **Covering index:** contains every column the query needs, so the table is not read.
- **Cost:** each index slows writes and uses storage. Index only what the access patterns need.
- **Unique index / constraint:** also a correctness tool, for example `UNIQUE(idempotency_key)` blocks duplicate orders.

---

## 4. Keys in NoSQL (Partition Key and Sort Key)

```mermaid
flowchart TB
    Q["Query: watches for product P<br/>with threshold >= new price"] --> H["hash(partition key = P)"]
    H --> N2["Node 2 holds partition P"]
    N2 --> S["Rows sorted by sort key<br/>threshold + userId"]
    S --> R["Range scan returns<br/>only matching rows"]
```

- **Partition key (PK):** hashed to pick the node. All rows with the same PK live together. Your main query must give it by **equality**.
- **Sort key (SK):** order within the partition. Supports `begins_with`, `between`, `>=`, `<=`, and newest-first reads.
- **Composite sort keys:** encode several fields, e.g. `status#createdAt` lets you query "ACTIVE orders, newest first" with a prefix.

**Choosing a good partition key**
1. It appears as an equality filter in the main query.
2. It has many distinct values (high cardinality).
3. Load is spread fairly evenly across values. If not, see hot partitions.

---

## 5. Secondary Indexes and Denormalization

When a second access pattern filters by a different field:

| Option | How | Trade-off |
|---|---|---|
| **Global secondary index (GSI)** | DB maintains a copy keyed differently | Eventually consistent, extra write cost |
| **Second table, written by the app** | Write both tables (same request or via an event) | You own consistency; use outbox / CDC to keep them in sync |
| **Local secondary index** | Same partition key, different sort key | Only helps queries within one partition |
| **SQL secondary index** | `CREATE INDEX` | Easy, slows writes |

**Denormalization** = storing the same data in the shape each query needs. Normal in NoSQL. Cost: more writes and keeping copies in sync.

---

## 6. Hot Partitions and How to Fix Them

A **hot partition** is one key getting far more traffic than others (a celebrity, a viral product, a flash sale item). One node melts while others idle.

| Fix | How | When |
|---|---|---|
| **Bucket / salt the key** | `productId#0` ... `productId#N`; writes spread across N; reads query all N in parallel | Hot write or large fan-out key |
| **Cache** | Serve hot reads from Redis or a local cache | Hot read key |
| **Split the entity** | Separate tables for heavy and light data | Large rows |
| **Write sharding for counters** | N counter shards, sum on read | Like counts, view counts |
| **Adaptive bucketing** | Only hot keys get buckets (track in metadata) | Most keys are cold |

---

## 7. Pagination

- **OFFSET/LIMIT:** simple, but the DB still scans skipped rows; pages shift when new rows arrive. Bad for large or live lists.
- **Cursor (keyset) pagination:** return the last key seen (`createdAt, id`), next page queries `WHERE (created_at, id) < (?, ?)`. Constant cost per page, stable under inserts. Default answer in interviews.
- In NoSQL the cursor is the last evaluated key.

---

## 8. Worked Example: Price-Drop Watches (Redo)

**Access patterns**

| # | Pattern | QPS |
|---|---|---|
| AP1 | User lists their watches | ~1k/s |
| AP2 | User adds / removes a watch | ~100/s |
| AP3 | Price drops for product P → find users whose threshold ≥ new price | ~500/s avg, 5k/s peak, up to 5M rows for a hot product |

**Tables (DynamoDB or Cassandra)**

| Table | Partition key | Sort key | Serves |
|---|---|---|---|
| `watches_by_user` | userId | productId | AP1, AP2 |
| `watches_by_product` | productId#bucket | thresholdPrice#userId | AP3 |
| `product_watch_meta` | productId | — | bucket count, watcher count |

**Why this works**
- AP3 is a **range query**: `PK = P#b AND SK >= newPrice` returns only users whose alert should fire, not all 5M watchers.
- Hot products are split into buckets; fan-out workers read buckets in parallel.
- `thresholdPrice` is computed **on the server** from the price at watch time (the client never sends the baseline).
- Two tables are kept in sync by writing `watches_by_user` and emitting an event (outbox) that updates `watches_by_product`.

---

## 9. Worked Example: Zomato Orders

Orders need transactions (order + payment state) and only ~50 writes/s → **Postgres**.

```sql
orders(
  order_id        uuid primary key,
  customer_id     uuid not null,
  restaurant_id   uuid not null,
  status          text not null,      -- PENDING_PAYMENT, PAID, ACCEPTED, ...
  amount          numeric(10,2) not null,
  idempotency_key text unique not null,
  created_at      timestamptz not null,
  updated_at      timestamptz not null
)
index (customer_id, created_at desc)             -- AP2
index (restaurant_id, status, created_at desc)   -- AP3
```

- AP1 uses the primary key.
- AP2 and AP3 each get a composite index ordered equality-first, then sort column.
- `idempotency_key unique` stops duplicate orders from double taps.
- If orders grow huge: partition by `created_at` month, archive old partitions.

---

## 10. Common Mistakes

| Mistake | Fix |
|---|---|
| Naming a DB before listing queries | Access patterns first |
| "DynamoDB" with no keys | Always state PK and SK per table |
| One table for two different lookups | GSI or second table |
| Scanning all rows then filtering in code | Put the filter in the sort key and range-query |
| Ignoring the celebrity / viral key | Buckets, cache, counter shards |
| OFFSET pagination for feeds | Cursor pagination |
| Client sends server-owned values (baseline price) | Server looks them up |

---

## 11. Interview Questions with Answers

**Q1. Why not just use Postgres for everything?**
Often you can. Switch when the numbers say so: write rates beyond a sharded SQL comfort zone, huge append-only data, or simple key access at massive scale.

**Q2. What makes a bad partition key?**
Low cardinality (country, status), or skewed values (a celebrity userId) that concentrate traffic on one node.

**Q3. How do you query by a field that is not the partition key?**
A GSI or a second table keyed by that field. Never a full scan in the request path.

**Q4. GSI consistency?**
Usually eventually consistent: a write may not appear in the index for a short time. Fine for most lookups; for strict reads, read the base table.

**Q5. How do you keep two denormalized tables consistent?**
Write one as the source of truth, then update the other from an event (outbox or CDC). Make the update idempotent so retries are safe.

**Q6. Leftmost prefix rule?**
A composite index (a, b, c) can serve filters on a, (a, b) or (a, b, c). It cannot serve b or c alone.

**Q7. Why cursor pagination?**
OFFSET reads and throws away skipped rows (slow for deep pages) and duplicates or skips items when new rows are inserted.

**Q8. How do you store a counter that gets 50k increments/s on one key?**
Shard it into N sub-counters (`likes#postId#0..N`), increment a random one, sum on read, or aggregate in a stream and write periodically.

---

## 12. Practice Drills

For each, list 2-3 access patterns and give PK/SK or indexes. Answers below.

1. Chat messages for 1:1 and group chats.
2. Ride history for riders and for drivers.
3. Product reviews, newest first, plus "my reviews".

**Answers**
1. AP: messages in a chat, newest first; unread count per user. Table `messages`: PK `chatId`, SK `messageTimestamp#messageId` (time-ordered IDs like Snowflake). Cassandra fits (high write rate). Very large group chats: bucket by `chatId#month`.
2. AP: rider's rides newest first; driver's rides newest first. Postgres `rides` with indexes `(rider_id, created_at desc)` and `(driver_id, created_at desc)`, or two NoSQL tables keyed by riderId and driverId.
3. AP: reviews for product newest first; reviews by user. `reviews_by_product` PK productId, SK createdAt#reviewId; `reviews_by_user` PK userId, SK createdAt. Popular products: cache first page.
