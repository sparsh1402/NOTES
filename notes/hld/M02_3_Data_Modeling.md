# M02.3 · Data Modeling

**Module 2 of 12 · Foundations · Lesson 3 of 4** · Read 30 Dec 2026

> **Source:** Hello Interview course, Foundations → Data Modeling, summarised in my own words, merged with my earlier draft note on access-pattern-driven keys (F03), plus my worked examples and interview Q&A.
>
> **The one thing to remember:** a "good enough" schema that fits the access patterns, sketched next to the database box in a couple of minutes. **Default to PostgreSQL**, normalize first, index for your API endpoints, and only reach for another database when a requirement clearly calls for it.

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [One-Page Revision Map](#one-page-revision-map)
- [1. Where Data Modeling Shows Up in the Interview](#1-where-data-modeling-shows-up-in-the-interview)
- [2. Choosing the Database Model](#2-choosing-the-database-model)
- [3. Start From Three Requirements](#3-start-from-three-requirements)
- [4. Access Patterns First: The Method](#4-access-patterns-first-the-method)
- [5. Entities, Keys and Relationships](#5-entities-keys-and-relationships)
- [6. Constraints](#6-constraints)
- [7. Indexes for Your Endpoints](#7-indexes-for-your-endpoints)
- [8. Normalization vs Denormalization](#8-normalization-vs-denormalization)
- [9. Keys in NoSQL: Partition Key and Sort Key](#9-keys-in-nosql-partition-key-and-sort-key)
- [10. Sharding and Hot Partitions](#10-sharding-and-hot-partitions)
- [11. The Six-Step Checklist](#11-the-six-step-checklist)
- [12. Worked Example: Food Ordering](#12-worked-example-food-ordering)
- [13. Worked Example: Price-Drop Watches (Redo)](#13-worked-example-price-drop-watches-redo)
- [14. Common Mistakes](#14-common-mistakes)
- [15. Interview Questions with Answers](#15-interview-questions-with-answers)
- [16. Practice Drills](#16-practice-drills)

---

## Quick Revision

| | |
|---|---|
| **Bar in a system design round** | Clear, working schema aligned with requirements. Not full normalization, not a complete ER diagram |
| **When** | Core entities in requirements; schema sketched beside the DB box during high-level design |
| **Default DB** | **PostgreSQL** (relational, ACID). Change only for a clear reason |
| **Document DB** | Rapidly changing or very uneven structures, deep nesting. Rare in interviews (requirements are fixed) |
| **Key-value** | Cache, sessions, feature flags, lookups by one ID. Usually **alongside** SQL (Redis in front of Postgres) |
| **Wide-column** | Huge write volume, time series, append-and-aggregate (telemetry, logs, IoT). Cassandra, HBase |
| **Graph DB** | Almost never. Even Facebook's social graph is on MySQL |
| **Three drivers** | **Data volume** (where it can live) · **access patterns** (most important) · **consistency** (what must sit together under ACID) |
| **Primary key** | System-generated ID (`order_id`), never business data like email |
| **Relationships** | 1:N (FK on the "many" side) · N:M (join table) · 1:1 (rare; often merge the tables) |
| **Foreign keys** | Prevent orphan rows; cost write performance. Some huge systems drop them and enforce in the app |
| **Constraints** | NOT NULL, UNIQUE, CHECK: correctness in the DB, small write cost. UNIQUE also blocks duplicates |
| **Indexes** | One per important query; tie each to an endpoint. Composite `(user_id, created_at)` for "user's recent X" |
| **Normalize first** | Each fact stored once. Denormalize only for analytics, snapshots (audit logs, order line prices), or read-heavy search, or put a denormalized **cache** in front |
| **Sharding** | Shard by the **main access pattern** (posts by user → `user_id`). Avoid time-range sharding for heavy writes (hot shard). Avoid cross-shard queries. Shard key is close to permanent |

---

## One-Page Revision Map

Everything in this note on one diagram. Revise from this; open the sections below only for what you can't explain.

```mermaid
flowchart LR
    R(("Data<br/>Modeling"))
    R --> C0["When"]
    C0 --> D0["Core entities in requirements<br/>Schema next to the DB box in HLD<br/>A few minutes, key fields only"]
    R --> C1["Pick the database"]
    C1 --> D1["PostgreSQL by default<br/>Key-value as a cache next to SQL<br/>Wide-column: huge writes, time series<br/>Document: shapes change a lot<br/>Graph: almost never"]
    R --> C2["Three drivers"]
    C2 --> D2["Data volume<br/>Access patterns (most important)<br/>Consistency needs"]
    R --> C3["Build the schema"]
    C3 --> D3["System IDs as primary keys<br/>1:N = FK on the many side<br/>N:M = join table<br/>NOT NULL, UNIQUE, CHECK"]
    R --> C4["Indexes"]
    C4 --> D4["One per important query<br/>Tie each to an endpoint<br/>Equality columns first, then sort column"]
    R --> C5["Normalize first"]
    C5 --> D5["Each fact stored once<br/>Copy only for snapshots, analytics, search<br/>Or cache a denormalized view"]
    R --> C6["Scale"]
    C6 --> D6["Shard by the main access pattern<br/>Time-based shards get hot<br/>Avoid cross-shard queries<br/>Hot keys: buckets, cache, counter shards"]
    classDef cat fill:#3b3f8f,stroke:#7f77dd,color:#fff
    classDef det fill:#1f2937,stroke:#4b5563,color:#e5e7eb,text-align:left
    class C0,C1,C2,C3,C4,C5,C6 cat
    class D0,D1,D2,D3,D4,D5,D6 det
```

The six steps you actually say in the interview, in order:

```mermaid
flowchart LR
    S1["1. Pick DB<br/>Postgres"] --> S2["2. Columns<br/>only relevant ones"]
    S2 --> S3["3. PK and FK"]
    S3 --> S4["4. Indexes<br/>per endpoint"]
    S4 --> S5["5. Denormalize?<br/>or cache"]
    S5 --> S6["6. Shard?<br/>by main pattern"]
```

---

## 1. Where Data Modeling Shows Up in the Interview

1. **Requirements step:** you list **core entities**. They usually become tables or collections one-to-one.
2. **High-level design step:** when a request reaches the database, you write the **key fields, keys, relationships, and how you'd index or partition** next to the DB box.

That's enough for most interviewers to see the model won't fall over under load. The schema still matters: it decides how you'll scale reads and writes, where you get consistency, and whether "how do we audit this?" or "what if data grows 10x?" forces you to backtrack.

Dedicated data-modeling interviews (common for data engineers) go much deeper. A system design round does not.

---

## 2. Choosing the Database Model

**Resist exotic choices.** Relational is the default. Unless you have deep experience and strong opinions about another database, pick **PostgreSQL**. Knowing when the others fit still shows you understand trade-offs.

```mermaid
flowchart TB
    A{"Need transactions,<br/>relations or flexible queries?"} -- "Yes, or not sure" --> PG["PostgreSQL<br/>default"]
    A -- "No" --> B{"What does the data look like?"}
    B -- "Lookups by one key,<br/>hot data, sessions" --> KV["Key-value: Redis<br/>usually in front of Postgres"]
    B -- "Huge append-only writes,<br/>time series, logs" --> WC["Wide-column: Cassandra"]
    B -- "Shapes change a lot,<br/>deep nesting" --> DOC["Document: MongoDB"]
    B -- "Deep relationship<br/>traversal" --> G["Still Postgres<br/>graph DB almost never"]
```

| Model | Shape of data | Pick over SQL when | Modeling effect | Examples |
|---|---|---|---|---|
| **Relational (SQL)** | Tables, fixed schema, foreign keys, ACID | Default. Clear entities and relationships; strong consistency (payments, inventory) | Normalized tables, joins, indexes | PostgreSQL, MySQL, SQLite |
| **Document** | JSON-like documents, flexible schema | Schema changes often · deep nesting that would need many joins · records differ a lot (profiles with long vs empty work histories) | Embed related data, denormalize more; an update may rewrite a big document | MongoDB, Firestore, CouchDB |
| **Key-value** | `key → value`, exact lookups only | Cache, sessions, feature flags, single-ID lookups, very high writes with no complex queries | Flat, heavily duplicated across keys; great reads, hard consistency | Redis, Memcached, DynamoDB |
| **Wide-column** | Rows grouped by partition key, ordered inside | Massive writes, time series, append-mostly analytics | Design per query; time is a first-class key; duplicate data per access pattern | Cassandra, HBase |
| **Graph** | Nodes and edges | Almost never in interviews | — | Neo4j, Neptune |

**Notes**
- **SQL scales further than people think:** read replicas, sharding, connection pooling, caching. Facebook and Airbnb run on relational foundations. Scale comes from the architecture around the database, not just the database type.
- **Watch multi-table joins** like "posts from everyone I follow, newest first". Fine in SQL at small scale, a trap at large scale. Mention denormalized views, caching or precomputed feeds when the numbers get big.
- **Key-value is usually "and", not "instead of":** Postgres as the source of truth, Redis in front for hot data.
- **Document DBs:** interview requirements are deliberately fixed, so "evolving schema" rarely applies. Use only if the interviewer stresses changing structures.
- **Graph DBs** are a common interview mistake: they sound sophisticated and add operational complexity. LinkedIn and Twitter keep core relationship data in SQL.

---

## 3. Start From Three Requirements

Every schema choice (keys, normalization, indexes, sharding) is a tool for one of these:

| Driver | Question | Effect on the schema |
|---|---|---|
| **Data volume** | Does it fit on one machine? | Huge data may be split across stores or shards, which forces separate schemas and careful cross-references |
| **Access patterns** (most important) | What queries does each endpoint run? | Indexes, denormalization, which table holds what, shard key |
| **Consistency** | What must be correct together, right now? | Money and inventory stay in one ACID database; feeds and like counts can be spread across systems and be eventually consistent |

**Say the link out loud:** *"Feeds must load fast and like counts can be a few seconds stale, so I'll keep a `like_count` on the post row, updated asynchronously."*

---

## 4. Access Patterns First: The Method

```mermaid
flowchart LR
    A["List access patterns<br/>from the API"] --> B["Pick keys and indexes<br/>for each one"]
    B --> C["Group into tables"]
    C --> D["Check consistency needs<br/>and volume"]
    D --> E["Shard key and<br/>hot-key plan if needed"]
```

Write the patterns as a small table, straight from your endpoints:

| # | Endpoint | Query | Type |
|---|---|---|---|
| AP1 | `GET /orders/{id}` | Order by ID | Point read |
| AP2 | `GET /users/me/orders` | My orders, newest first | Range read |
| AP3 | `GET /restaurants/{id}/orders?status=PREPARING` | Active orders for a restaurant | Filtered range |
| AP4 | `POST /orders` | Create order | Write |

For each one ask: **what do I filter on exactly, what do I sort or range on, and how often?**

---

## 5. Entities, Keys and Relationships

**Primary keys:** use **system-generated IDs** (`user_id`, `order_id`, UUIDs or time-ordered IDs), not business data. Emails and phone numbers change; IDs don't. One line in the interview is enough: *"`order_id` is the primary key; payments and reviews reference it."*

**Relationships**

| Type | Example | How it's stored |
|---|---|---|
| **One-to-many (1:N)** | A customer has many orders | `orders.customer_id → customers.id` (FK on the "many" side) |
| **Many-to-many (N:M)** | Users like many posts; posts are liked by many users | Join table `likes(user_id, post_id)` with primary key `(user_id, post_id)` |
| **One-to-one (1:1)** | User ↔ settings | Rare; usually merge into one table |

```
users:     id (PK), username, email (UNIQUE)
posts:     id (PK), user_id (FK → users.id), content, created_at
comments:  id (PK), post_id (FK → posts.id), user_id (FK → users.id), content, created_at
likes:     user_id (FK), post_id (FK), created_at      PK (user_id, post_id)
```

The same schema as a diagram. The crow's feet show "many"; `likes` is the join table for the many-to-many between users and posts:

```mermaid
erDiagram
    USERS ||--o{ POSTS : writes
    USERS ||--o{ COMMENTS : writes
    POSTS ||--o{ COMMENTS : has
    USERS ||--o{ LIKES : gives
    POSTS ||--o{ LIKES : receives
    USERS {
        bigint id PK
        string username
        string email UK
    }
    POSTS {
        bigint id PK
        bigint user_id FK
        text content
        timestamp created_at
    }
    COMMENTS {
        bigint id PK
        bigint post_id FK
        bigint user_id FK
        text content
    }
    LIKES {
        bigint user_id PK
        bigint post_id PK
        timestamp created_at
    }
```

**Foreign keys** keep **referential integrity**: no post pointing at a user who doesn't exist, no comment on a deleted post. The cost: every insert and update is checked. At very large scale some companies drop them and enforce integrity in application code. Mentioning that trade-off is a good signal.

**Name things in the domain** (users, tweets, follows), not "entity A".

---

## 6. Constraints

| Constraint | Protects | Example |
|---|---|---|
| `NOT NULL` | Required fields | `orders.customer_id NOT NULL` |
| `UNIQUE` | No duplicates | `users.email`, `orders.idempotency_key`, `likes(user_id, post_id)` |
| `CHECK` | Valid values | `price > 0`, `rating BETWEEN 1 AND 5` |

They enforce correctness inside the database (even if app code has a bug) at a small write cost. **`UNIQUE` is also a concurrency tool:** two racing requests can't both insert the same idempotency key or the same like.

---

## 7. Indexes for Your Endpoints

An index lets the database jump to matching rows instead of scanning every row, like a book's index.

**Rule: every important query gets an index, and you say which endpoint it serves.**

| Endpoint | Query | Index |
|---|---|---|
| `GET /users/{id}/posts` | Posts by a user | `posts(user_id)` |
| Recent posts globally | Newest first | `posts(created_at)` |
| A user's recent posts | Filter by user, sort by time | Composite `posts(user_id, created_at DESC)` |

**Composite index order:** equality filters first, then the range or sort column. `(user_id, created_at)` serves "user's posts by time"; it can't serve "all posts by time" alone (leftmost-prefix rule). How indexes work inside (B-trees, hash, etc.) is the next lesson, Database Indexing.

Interview line: *"`GET /users/{id}/posts` needs an index on `(user_id, created_at)`."*

---

## 8. Normalization vs Denormalization

**Normalized:** each fact lives in one place. Username is only in `users`; posts store `user_id`.

**Denormalized:** copies data where it's read. Each post row also stores `username` and `email`.

```mermaid
flowchart LR
    subgraph N["Normalized: rename touches 1 row"]
        U1["users<br/>id 1, john_doe"]
        P1["posts<br/>user_id 1"] --> U1
        P2["posts<br/>user_id 1"] --> U1
        P3["posts<br/>user_id 1"] --> U1
    end
    subgraph D["Denormalized: rename touches every post"]
        Q1["post 1<br/>username john_doe"]
        Q2["post 2<br/>username john_doe"]
        Q3["post 3<br/>username john_doe"]
    end
```

Normalized reads need a join, but a username change is one update. Denormalized reads are one row, but a rename must rewrite every post, and missing one leaves data that disagrees.

| | Normalized | Denormalized |
|---|---|---|
| Reads | May need joins | Faster, no joins |
| Writes | Update one row | Update every copy (rename a user → update all their posts) |
| Risk | Slower complex reads | **Anomalies:** miss one copy and data disagrees |

**Interview default: start normalized, denormalize only when a requirement needs it.** Duplicated data creates consistency problems that are harder than the performance problem you were solving.

**Good reasons to denormalize**
- **Analytics / reporting** on data that rarely changes.
- **Snapshots:** event logs, audit trails, and order line items that keep **the price at the time of order** (you want the old value, not the current one).
- **Read-optimized systems** like search, where speed beats strict consistency.

**Often better than denormalizing the source of truth:** keep the database normalized and put a **cache** in front holding the denormalized, precomputed shape (joined, aggregated). Clean source of truth, fast reads.

---

## 9. Keys in NoSQL: Partition Key and Sort Key

When the numbers do push you to DynamoDB or Cassandra, the access-pattern method gets stricter: you can't add an ad-hoc query later.

- **Partition key:** hashed to choose the node. All rows with the same partition key are stored together. The main query must give it by **equality**. Needs high cardinality and even load.
- **Sort key (clustering key):** orders rows **inside** a partition. Enables ranges (`>=`, `between`), prefixes, newest-first reads.
- **Second access pattern** with a different filter: a **global secondary index** (maintained by the DB, eventually consistent) or a **second table** you write too (keep it in sync with an event / outbox).

```mermaid
flowchart LR
    Q["Query: my posts, newest first"] --> H["hash(partition key = user_id)"]
    H --> N["Node holding that user's partition"]
    N --> S["Rows ordered by sort key created_at"]
    S --> R["Read the first 20: one contiguous range"]
```

This is the wide-column model from the lesson: a new post is a row keyed by `(user_id, timestamp)`; writes append to the user's partition, reads scan a contiguous range.

---

## 10. Sharding and Hot Partitions

**Sharding** splits data across machines when one database is too small or too slow.

```mermaid
flowchart TB
    subgraph GOOD["Shard by user_id: writes spread evenly"]
        W1["New posts"] --> H["hash of user_id"]
        H --> SA["Shard A<br/>users 1, 4, 7"]
        H --> SB["Shard B<br/>users 2, 5, 8"]
        H --> SC["Shard C<br/>users 3, 6, 9"]
    end
    subgraph BAD["Shard by month: one hot shard"]
        W2["New posts"] --> T["created_at"]
        T --> M1["Shard Oct<br/>idle"]
        T --> M2["Shard Nov<br/>idle"]
        T --> M3["Shard Dec<br/>ALL writes"]
    end
```

"My posts" on the left hits one shard. On the right, every new write lands on the newest shard while the others sit idle.

| Rule | Why | Example |
|---|---|---|
| **Shard by the main access pattern** | Related data stays on one shard | "Posts by user" → shard by `user_id` |
| **Avoid time-range shards for write-heavy data** | All current writes hit the newest shard (hot shard) | Fine for archives and analytics, bad for live writes |
| **Avoid cross-shard queries** | Fan out to many shards and merge: slow and complex | A timeline of many followed users on a `user_id`-sharded table hits many shards (that's why feeds get precomputed) |
| **Choose carefully, early** | The shard key is nearly permanent and shapes every query | Re-sharding is a big migration |

**Hot partitions:** one key gets far more traffic (a celebrity, a viral product, a flash-sale item).

| Fix | How |
|---|---|
| Bucket / salt the key | `product_id#0..N`; spread writes, read buckets in parallel |
| Cache | Serve hot reads from Redis or an in-process cache |
| Counter shards | N sub-counters for a hot like/view count, summed on read |
| Buckets only for hot keys | Track which keys are hot in metadata |

---

## 11. The Six-Step Checklist

When you put a database on the diagram:

1. **Pick the database type** (Postgres unless there's a reason).
2. **List the columns** each entity needs to meet the functional requirements (only the relevant ones; skip name/email/password hash).
3. **Mark primary and foreign keys** for each relationship.
4. **Name the indexes**, each tied to an endpoint.
5. **Decide whether to denormalize** (or cache a denormalized view) for performance.
6. **Decide whether to shard**; if yes, shard key = main access pattern.

---

## 12. Worked Example: Food Ordering

Orders need transactions (order + payment state) and are ~50 writes/s → **PostgreSQL**.

```
customers    id (PK), name, phone (UNIQUE)
restaurants  id (PK), name, city, lat, lng
menu_items   id (PK), restaurant_id (FK), name, price CHECK (price > 0), is_available
orders       id (PK), customer_id (FK), restaurant_id (FK), status, total_amount,
             idempotency_key (UNIQUE), created_at
order_items  order_id (FK), menu_item_id (FK), qty, price_at_order     PK (order_id, menu_item_id)
payments     id (PK), order_id (FK), status, gateway_ref, idempotency_key (UNIQUE)
```

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    RESTAURANTS ||--o{ ORDERS : receives
    RESTAURANTS ||--o{ MENU_ITEMS : offers
    ORDERS ||--|{ ORDER_ITEMS : contains
    MENU_ITEMS ||--o{ ORDER_ITEMS : "appears in"
    ORDERS ||--o{ PAYMENTS : "paid by"
    ORDERS {
        uuid id PK
        uuid customer_id FK
        uuid restaurant_id FK
        string status
        string idempotency_key UK
        timestamp created_at
    }
    ORDER_ITEMS {
        uuid order_id PK
        uuid menu_item_id PK
        int qty
        int price_at_order
    }
    PAYMENTS {
        uuid id PK
        uuid order_id FK
        string status
        string idempotency_key UK
    }
```

| Endpoint | Index |
|---|---|
| `GET /orders/{id}` | Primary key |
| `GET /users/me/orders` | `orders(customer_id, created_at DESC)` |
| `GET /restaurants/{id}/orders?status=PREPARING` | `orders(restaurant_id, status, created_at)` |
| `GET /restaurants/{id}/menu-items` | `menu_items(restaurant_id)` |

Why it's shaped this way:
- `order_items.price_at_order` is a **deliberate snapshot**: menu prices change, but an old order keeps what the customer paid.
- `UNIQUE(idempotency_key)` blocks duplicate orders and payments from retries.
- `order_items` is the join table for the N:M between orders and menu items.
- At large scale: shard orders by `customer_id` (main pattern "my orders"), and serve restaurant dashboards from a secondary index or a replicated read model.

---

## 13. Worked Example: Price-Drop Watches (Redo)

Baseline mistake (Oct): chose DynamoDB with no keys and no plan for the second access pattern.

| # | Access pattern | Peak |
|---|---|---|
| AP1 | User lists their watches | ~1k/s |
| AP2 | User adds / removes a watch | ~100/s |
| AP3 | Price of product P drops → users whose threshold ≥ new price | ~5k/s events; up to 5M watchers on a hot product |

| Table | Partition key | Sort key | Serves |
|---|---|---|---|
| `watches_by_user` | user_id | product_id | AP1, AP2 |
| `watches_by_product` | product_id#bucket | threshold_price#user_id | AP3 |

- AP3 becomes a **range query** (`threshold_price >= newPrice`) that returns only the users to alert, not all watchers.
- Hot products are **bucketed**, so fan-out workers read buckets in parallel.
- `threshold_price` is computed **on the server** from the price at watch time.
- The second table is kept in sync from an event (outbox), with idempotent writes.

---

## 14. Common Mistakes

| Mistake | Fix |
|---|---|
| Picking MongoDB, Cassandra or a graph DB to look advanced | Postgres unless a requirement says otherwise, and say why |
| Naming a DB but no keys or indexes | PK, FKs, and one index per important query |
| Email or phone as primary key | System-generated ID |
| Denormalizing everything "for speed" | Normalize first; cache a denormalized view |
| Forgetting snapshot fields (price at order time) | Copy values that must not change later |
| Join-heavy feed query at huge scale | Precompute or cache; mention fan-out |
| Sharding by time for live writes | Shard by the main access pattern |
| Shard key that makes the main query cross-shard | Shard by what the main query filters on |
| No plan for celebrity / viral keys | Buckets, caching, counter shards |
| Spending 10 minutes on the schema | A few minutes, only relevant columns |

---

## 15. Interview Questions with Answers

**Q1. Why default to PostgreSQL?**
It handles most product problems: relationships, transactions, constraints, flexible queries, and it scales a long way with replicas, sharding and caching.

**Q2. When would you choose a document database?**
When structures change often or differ a lot between records, or data is deeply nested and read together. Rare in interviews because requirements are fixed.

**Q3. When would you choose Cassandra?**
Very high write volume, time-series or append-mostly data, queries known in advance by partition key (messages per chat, events per device).

**Q4. Why not use email as the primary key?**
It can change and it's business data. A system-generated ID stays stable and is cheaper to reference.

**Q5. How do you model a many-to-many relationship?**
A join table with both foreign keys and a composite primary key, e.g. `likes(user_id, post_id)`.

**Q6. What do foreign keys give you, and what do they cost?**
Referential integrity (no orphan rows) at the price of checks on every write. Some very large systems drop them and enforce integrity in code.

**Q7. Normalize or denormalize?**
Start normalized. Denormalize for analytics, snapshots and read-optimized search, or keep the DB normalized and cache a denormalized view.

**Q8. Give a case where duplicating data is correct.**
Order line items storing the price at order time; audit logs capturing the state at that moment.

**Q9. Which index for "a user's latest 20 posts"?**
Composite `(user_id, created_at DESC)`: equality column first, sort column second.

**Q10. How do you choose a shard key?**
The field your main query filters on, with high cardinality and even load, so most queries hit one shard.

**Q11. Why is sharding by time a problem?**
All new writes land on the newest shard, making it hot while the others sit idle.

**Q12. What is a hot partition and how do you fix it?**
One key gets disproportionate traffic. Bucket the key, cache hot reads, or shard counters.

**Q13. How do you support a second access pattern in DynamoDB?**
A global secondary index, or a second table keyed by the other field, kept in sync by an idempotent event consumer.

**Q14. When is a 1:1 relationship worth a separate table?**
Rarely: when one side is large and rarely read, or has different access or security needs. Otherwise merge.

**Q15. How do you keep a precomputed like count correct?**
Update it asynchronously from like events (idempotent, so retries don't double-count), and accept a few seconds of lag; the `likes` table stays the source of truth.

---

## 16. Practice Drills

List access patterns, then tables with PK/FK, indexes, and a shard key if needed. Answers below.

1. BookMyShow-style movie seat booking.
2. WhatsApp-style chat messages (1:1 and groups).
3. A hotel review site (reviews per hotel newest first, "my reviews", helpful votes).

**Answers (one acceptable version)**
1. Postgres (strong consistency). `shows(id, movie_id, screen_id, start_time)`, `seats(id, screen_id, row, number)`, `show_seats(show_id, seat_id, status, held_by, hold_expires_at)` PK `(show_id, seat_id)`, `bookings(id, user_id, show_id, status, idempotency_key UNIQUE)`, `booking_seats(booking_id, show_id, seat_id)` with `UNIQUE(show_id, seat_id)` so a seat can't be booked twice. Index `shows(movie_id, start_time)`, `bookings(user_id, created_at)`. Shard by `show_id` if needed (all seats of a show together).
2. High write volume, known queries → Cassandra. `messages` partition key `chat_id` (bucketed by month for huge groups), sort key `message_id` (time-ordered). `chats_by_user` partition `user_id`, sort `last_message_at`. `chat_members(chat_id, user_id)`.
3. Postgres. `reviews(id, hotel_id FK, user_id FK, rating CHECK 1-5, text, helpful_count, created_at)`, `UNIQUE(hotel_id, user_id)` for one review per stay or user, `review_votes(review_id, user_id)` PK both. Indexes `reviews(hotel_id, created_at DESC)`, `reviews(user_id, created_at DESC)`. `helpful_count` updated asynchronously from `review_votes`.
