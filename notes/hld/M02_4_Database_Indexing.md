# M02.4 · Database Indexing

**Module 2 of 12 · Foundations · Lesson 4 of 4** · Read 30 Dec 2026

> **Source:** Hello Interview course, Foundations → Database Indexing. The free part (why indexes, cost, B-trees) is summarised in my own words. The rest of the lesson is Premium, so the sections on **LSM trees, hash, geospatial, inverted, composite and covering indexes** are explained from general knowledge, not from the course text.
>
> **The one thing to remember:** an index is a second, sorted (or hashed) structure that lets the database jump to rows instead of scanning them. **B-tree is the default.** Pick a different index only when the query shape demands it: huge writes → LSM, location → geospatial, text search → inverted.

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [One-Page Revision Map](#one-page-revision-map)
- [1. Why Indexes Exist](#1-why-indexes-exist)
- [2. What Indexes Cost](#2-what-indexes-cost)
- [3. B-Tree Indexes (the Default)](#3-b-tree-indexes-the-default)
- [4. LSM Trees (Write-Heavy Workloads)](#4-lsm-trees-write-heavy-workloads)
- [5. Hash Indexes](#5-hash-indexes)
- [6. Geospatial Indexes](#6-geospatial-indexes)
- [7. Inverted Indexes (Text Search)](#7-inverted-indexes-text-search)
- [8. Composite Indexes](#8-composite-indexes)
- [9. Covering Indexes](#9-covering-indexes)
- [10. Choosing an Index in the Interview](#10-choosing-an-index-in-the-interview)
- [11. Common Mistakes](#11-common-mistakes)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Drills](#13-practice-drills)

---

## Quick Revision

| | |
|---|---|
| **Problem** | Without an index the DB reads every page of the table (full scan) to find one row |
| **What an index is** | A separate structure that points to where matching rows live, so few pages are read |
| **Cost** | Extra disk (sometimes close to the table's size) · every write also updates every index |
| **Skip indexes when** | Write-heavy, rarely-read tables (logs) · tiny tables (a scan is cheaper) |
| **B-tree** | Balanced, sorted, wide nodes (one node = one ~8 KB page), 2-4 page reads per lookup. Equality **and** range **and** ORDER BY. **Default** |
| **Auto-created** | Postgres builds a B-tree for every PRIMARY KEY and UNIQUE constraint |
| **LSM tree** | Writes go to memory + log, flushed as sorted files, merged later. Very fast writes, slower reads. Cassandra, RocksDB, ScyllaDB, HBase |
| **Hash index** | `key → location`, O(1) equality only. No ranges, no sorting |
| **Geospatial** | "Near me" queries. **Geohash** (string prefix = area) · **Quadtree** (split dense areas) · **R-tree** (bounding boxes; PostGIS) |
| **Inverted index** | `word → list of documents`. Full-text search. Elasticsearch, Postgres GIN. `LIKE '%x%'` can't use a B-tree |
| **Composite** | Index on `(a, b, c)`. Works for `a`, `a,b`, `a,b,c` (leftmost prefix). Order: **equality columns first, then range / sort** |
| **Covering** | Index holds every column the query needs → answered from the index alone (index-only scan) |
| **Interview depth** | Product roles: name the index and why. Infra roles: trade-offs between types |

---

## One-Page Revision Map

Everything in this note on one diagram. Revise from this; open the sections below only for what you can't explain.

```mermaid
flowchart LR
    R(("Database<br/>Indexing"))
    R --> C0["Why"]
    C0 --> D0["No index = read every page<br/>Index = jump to the right pages<br/>Random reads still cost more than sequential"]
    R --> C1["Cost"]
    C1 --> D1["Extra disk space<br/>Every write updates every index<br/>Skip for write-heavy logs and tiny tables"]
    R --> C2["B-tree · default"]
    C2 --> D2["Sorted, balanced, wide nodes<br/>2-4 page reads per lookup<br/>Equality + range + ORDER BY<br/>Auto for PK and UNIQUE"]
    R --> C3["LSM tree"]
    C3 --> D3["Memtable + log, flush sorted files<br/>Compaction merges files<br/>Fast writes, slower reads<br/>Cassandra, RocksDB"]
    R --> C4["Hash"]
    C4 --> D4["Exact match in O(1)<br/>No ranges, no sorting<br/>Redis, in-memory lookups"]
    R --> C5["Geospatial"]
    C5 --> D5["Geohash: prefix = area<br/>Quadtree: split dense cells<br/>R-tree: bounding boxes, PostGIS"]
    R --> C6["Inverted"]
    C6 --> D6["Word to list of documents<br/>Full-text search<br/>Elasticsearch, Postgres GIN"]
    R --> C7["Composite and covering"]
    C7 --> D7["Leftmost prefix rule<br/>Equality first, then range or sort<br/>Covering = index-only scan"]
    classDef cat fill:#3b3f8f,stroke:#7f77dd,color:#fff
    classDef det fill:#1f2937,stroke:#4b5563,color:#e5e7eb,text-align:left
    class C0,C1,C2,C3,C4,C5,C6,C7 cat
    class D0,D1,D2,D3,D4,D5,D6,D7 det
```

---

## 1. Why Indexes Exist

- Table data lives on disk as a **heap file**: rows in no particular order, like a notebook filled as entries arrive.
- Data must be loaded from disk into memory, **page by page**, before the database can check it.
- **No index:** to find `email = 'x@y.com'` in millions of rows, the DB loads every page and checks every row (a **full table scan**).
- **With an index:** a small, organised structure says exactly which page holds the row, so only a handful of pages are read.

```mermaid
flowchart TB
    subgraph SCAN["Without index: full table scan"]
        Q1["WHERE email = 'x'"] --> P1["Page 1"] --> P2["Page 2"] --> P3["Page 3"] --> PN["... page 1,000,000"]
    end
    subgraph IDX["With index: 3 page reads"]
        Q2["WHERE email = 'x'"] --> ROOT["Index root"] --> LEAF["Index leaf<br/>x is on page 4821"] --> HP["Heap page 4821"]
    end
```

**SSDs don't remove the need.** Random reads on SSDs are much faster than on HDDs, but still slower than sequential reads, and a scan of millions of pages is slow on any disk.

**Interview depth:** storage internals are rarely asked outside database-internals roles. Product roles need "when and why to index"; infrastructure roles go deeper into index types.

---

## 2. What Indexes Cost

| Cost | Why |
|---|---|
| **Disk space** | Each index is another structure; sometimes close to the table's own size |
| **Slower writes** | An insert or update must change the table **and every index on it**: one write becomes several |
| **Maintenance** | Indexes nobody uses still slow every write. Monitor and drop them |

**When indexes hurt more than help**
- **Write-heavy, rarely-read tables** like an append-only log table.
- **Tiny tables** (a few hundred rows): a sequential scan is cheaper than walking the index.

Memory pressure from many indexes is often overstated: buffer pools cache hot pages well. Still, index for real queries, not "just in case".

---

## 3. B-Tree Indexes (the Default)

A **self-balancing, sorted tree** whose nodes hold **many keys** (often hundreds), so the tree stays very shallow.

```mermaid
flowchart TB
    ROOT["Root page<br/>keys: 100 | 500"]
    ROOT --> I1["Internal page<br/>keys: 20 | 60"]
    ROOT --> I2["Internal page<br/>keys: 200 | 350"]
    ROOT --> I3["Internal page<br/>keys: 700 | 900"]
    I2 --> L1["Leaf: 100-199<br/>key to row location"]
    I2 --> L2["Leaf: 200-349"]
    I2 --> L3["Leaf: 350-499<br/>id 350 is here"]
    L1 -. "next leaf" .-> L2
    L2 -. "next leaf" .-> L3
```

Finding `id = 350`: read the root (350 is between 100 and 500) → the middle internal page (350 ≥ 350) → the leaf. **Three page reads**, even for millions of rows.

**Rules that keep it fast**
- All leaves are at the **same depth** (balanced), so every lookup costs about the same.
- Each node holds between m/2 and m keys (m = the tree's order); a node with k keys has k+1 children.
- Keys inside a node are **sorted**.
- **One node = one disk page** (~8 KB in Postgres), so each step down is one read.
- **B+ tree** (used by most databases, including MongoDB): data pointers live only in the leaves, and leaves are linked, so a **range scan** walks along the leaves.

**Where you meet them**
- **PostgreSQL:** B-tree for nearly everything. `PRIMARY KEY` and `UNIQUE` columns get one automatically:
  ```sql
  CREATE TABLE users (id SERIAL PRIMARY KEY, email VARCHAR(255) UNIQUE);
  -- two B-tree indexes created: one on id, one on email
  ```
- **MongoDB:** `db.users.createIndex({ email: 1 })` builds a B+ tree from email to document location.
- **DynamoDB:** keeps items sorted by **sort key** within a partition (so range queries work), but its storage engine is generally understood to be LSM-style, not a B-tree.

**Why B-tree is the default answer**

| Strength | So you get |
|---|---|
| Sorted | Range queries (`age > 25`) and `ORDER BY` are cheap |
| Self-balancing | Predictable speed as data grows |
| Page-sized nodes | Few disk reads |
| Equality and range | One index type for most queries |
| Stays balanced under random inserts and deletes | No sudden slowdowns |

If you're unsure in an interview: **B-tree**.

---

## 4. LSM Trees (Write-Heavy Workloads)

**Problem:** a metrics system ingesting millions of data points per second. Every B-tree insert updates pages in random places on disk, and that becomes the bottleneck.

**Idea:** never update in place. Buffer writes in memory, write them to disk as **sorted, immutable files**, and merge files in the background.

```mermaid
flowchart LR
    W["Write"] --> WAL["Write-ahead log<br/>append, for crash safety"]
    W --> MT["Memtable<br/>sorted, in memory"]
    MT -- "full: flush" --> S0["SSTable files<br/>sorted, immutable"]
    S0 -- "compaction merges<br/>and drops old versions" --> S1["Larger SSTables"]
    RD["Read"] --> MT
    RD --> BF["Bloom filter per file<br/>skip files without the key"]
    BF --> S0
    BF --> S1
```

**Write path:** append to the log (sequential, fast) + insert into the memtable. When the memtable is full, it's written out as one sorted file (SSTable). All disk writes are **sequential**.

**Read path:** check the memtable, then the newest files, then older ones. A **Bloom filter** per file quickly answers "definitely not here", skipping most files. **Compaction** merges files over time so reads don't have to check too many.

| | B-tree | LSM tree |
|---|---|---|
| Writes | Random page updates, slower | Sequential appends, **very fast** |
| Reads | One tree walk, **fast** | May check several files, slower |
| Background work | Little | Compaction (uses CPU and disk) |
| Best for | Balanced read/write, OLTP | **Write-heavy**: metrics, logs, events, messages |
| Examples | PostgreSQL, MySQL InnoDB, MongoDB | Cassandra, ScyllaDB, RocksDB, LevelDB, HBase |

Interview line: *"Millions of writes per second, append-mostly: an LSM-based store like Cassandra."*

---

## 5. Hash Indexes

A hash table: `hash(key) → location of the row`.

```mermaid
flowchart LR
    K["key: user_42"] --> H["hash function"]
    H --> B3["Bucket 3<br/>row location"]
    H -. "other keys" .-> B1["Bucket 1"]
    H -. "other keys" .-> B7["Bucket 7"]
```

| | Hash | B-tree |
|---|---|---|
| `WHERE id = 42` | O(1), very fast | O(log n), also fast |
| `WHERE id > 42` / `ORDER BY` | ❌ impossible (order is lost) | ✅ |
| Prefix match | ❌ | ✅ |

**Where:** in-memory stores (**Redis** is essentially a giant hash table), Postgres `USING HASH` indexes, internal hash joins.

**Choose it when:** you only ever look up by **exact key** and range queries will never be needed (session tokens, cache keys). In a SQL database a B-tree is usually still fine, and more flexible.

---

## 6. Geospatial Indexes

**The problem:** "restaurants within 2 km of me". Two separate B-tree indexes on `lat` and `lng` don't help much: the lat index returns a whole horizontal strip of the world, the lng index a vertical strip, and the database must intersect huge lists. You need an index that understands **2D closeness**.

### Geohash
- Recursively split the world into a grid; each cell gets a **base-32 string**. Longer string = smaller cell (about 5 characters ≈ 5 km, 7 ≈ 150 m).
- **Nearby places share a prefix**, so a plain B-tree on the geohash string does proximity: `WHERE geohash LIKE 'tdr1w%'`.
- **Edge problem:** two points across a cell border can be close but have different prefixes, so search the **cell plus its 8 neighbours**.
- Used by **Redis GEO** commands, Elasticsearch geo queries.

### Quadtree
- Start with the whole map as one square; **split any square with too many points into 4**. Dense cities get small cells, empty areas stay big.
- Great for uneven data (Uber drivers, Yelp businesses). Often kept **in memory** in a dedicated service.

```mermaid
flowchart TB
    W["World<br/>too many points: split"] --> NW["NW quadrant<br/>few points: leaf"]
    W --> NE["NE quadrant<br/>dense city: split again"]
    W --> SW["SW quadrant<br/>leaf"]
    W --> SE["SE quadrant<br/>leaf"]
    NE --> A["NE-NW leaf"]
    NE --> B["NE-NE leaf"]
    NE --> C["NE-SW leaf"]
    NE --> D["NE-SE leaf"]
```

### R-tree
- Groups nearby objects into **bounding rectangles**, nested like a B-tree of boxes. Handles shapes (delivery zones, polygons), not just points.
- What **PostGIS** uses (via Postgres GiST indexes).

| Approach | Strength | Weakness | Typical use |
|---|---|---|---|
| **Geohash** | Simple; works with any B-tree or key-value store | Cell-edge effects; fixed grid | Redis GEO, simple "near me" |
| **Quadtree** | Adapts to density | Rebuild / rebalance as points move; usually custom, in memory | Ride matching, business search |
| **R-tree** | Points **and** shapes; mature in PostGIS | More complex | Postgres + PostGIS, mapping |

Interview line: *"Store locations in Postgres with PostGIS (R-tree), or keep a geohash per driver in Redis and search the cell plus its neighbours."* Deeper coverage comes in Module 11 (Proximity).

---

## 7. Inverted Indexes (Text Search)

**Problem:** "find posts containing *biryani*". `WHERE text LIKE '%biryani%'` can't use a B-tree (the match isn't at the start), so it scans every row.

**Idea:** flip the mapping. Instead of document → words, store **word → list of documents** (a posting list).

```mermaid
flowchart LR
    D1["Doc 1: best biryani in Pune"] --> T["Tokenize, lowercase,<br/>stem, drop stop words"]
    D2["Doc 2: Pune street food"] --> T
    D3["Doc 3: biryani recipe"] --> T
    T --> I1["biryani → 1, 3"]
    T --> I2["pune → 1, 2"]
    T --> I3["street → 2"]
    T --> I4["recipe → 3"]
```

- Query "pune biryani" → intersect the lists for `pune` and `biryani` → doc 1. Results are ranked (term frequency, BM25).
- Supports full-text search, typo tolerance (with extras), relevance ranking.
- **Where:** **Elasticsearch / OpenSearch / Lucene** (built entirely on inverted indexes), **Postgres GIN** indexes on `tsvector` columns for built-in full-text search.
- **Trade-off:** the index can be large and is usually updated asynchronously (search results lag writes by seconds).

Interview line: *"Text search goes to Elasticsearch, fed from the main DB by CDC; Postgres stays the source of truth."*

---

## 8. Composite Indexes

An index on **several columns**, sorted by the first column, then the second within it, and so on, like a phone book sorted by last name then first name.

**Leftmost-prefix rule:** an index on `(a, b, c)` can serve filters on `a`, `a + b`, `a + b + c`. It **can't** serve `b` alone or `c` alone, just as a phone book sorted by last name can't find everyone named "Rahul".

**Order the columns: equality filters first, then the range or sort column.**

Example query: "a customer's orders in the last 30 days, newest first"

```sql
SELECT * FROM orders
WHERE customer_id = 42 AND created_at > now() - interval '30 days'
ORDER BY created_at DESC;
```

```mermaid
flowchart TB
    subgraph GOOD["Index (customer_id, created_at): one tight range"]
        G1["Jump to customer 42"] --> G2["Its rows are already sorted by created_at"] --> G3["Read the last 30 days, done"]
    end
    subgraph BAD["Index (created_at, customer_id): scattered"]
        B1["Jump to 30 days ago"] --> B2["Read every customer's orders since then"] --> B3["Filter out all but customer 42"]
    end
```

| Index `(customer_id, status, created_at)` | Used? |
|---|---|
| `WHERE customer_id = 42` | ✅ |
| `WHERE customer_id = 42 AND status = 'DELIVERED'` | ✅ |
| `WHERE customer_id = 42 AND status = 'DELIVERED' ORDER BY created_at DESC` | ✅ fully |
| `WHERE status = 'DELIVERED'` | ❌ (not the leftmost column) |
| `WHERE customer_id = 42 ORDER BY created_at` | ⚠️ partly: finds the customer, but `status` sits in between, so the sort isn't free |

One composite index often replaces several single-column ones.

---

## 9. Covering Indexes

Normally an index lookup finds the row's location, then reads the table page to get the other columns (an extra read per row). If the index **already contains every column the query needs**, the database answers **from the index alone**: an **index-only scan**.

```sql
-- feed card needs only these three columns
CREATE INDEX idx_posts_user_time ON posts (user_id, created_at DESC) INCLUDE (title);

SELECT title, created_at FROM posts WHERE user_id = 7 ORDER BY created_at DESC LIMIT 20;
-- served entirely from idx_posts_user_time
```

```mermaid
flowchart LR
    subgraph NORMAL["Normal index"]
        N1["Index: find 20 rows"] --> N2["20 extra table reads<br/>to fetch title"]
    end
    subgraph COVER["Covering index"]
        C1["Index has user_id, created_at, title"] --> C2["Answer directly<br/>no table reads"]
    end
```

**Trade-off:** a bigger index and slower writes. Use for **hot, read-heavy queries** that need few columns.

---

## 10. Choosing an Index in the Interview

```mermaid
flowchart TB
    Q{"What does the query do?"}
    Q -- "Exact match or range on normal columns" --> BT["B-tree<br/>(composite if several filters)"]
    Q -- "Exact key only, in memory" --> HS["Hash / key-value<br/>Redis"]
    Q -- "Millions of writes/s, append-mostly" --> LSM["LSM store<br/>Cassandra"]
    Q -- "Near a location" --> GEO["Geospatial<br/>PostGIS, geohash, quadtree"]
    Q -- "Words inside text" --> INV["Inverted index<br/>Elasticsearch, Postgres GIN"]
    BT --> HOT{"Hot query needing<br/>few columns?"}
    HOT -- "Yes" --> COV["Make it covering"]
```

**How to say it:** tie each index to an endpoint and a query.
> *"`GET /users/me/orders` filters by customer and sorts by time, so a composite B-tree on `(customer_id, created_at DESC)`. Restaurant search by distance uses PostGIS. Dish search goes to Elasticsearch."*

---

## 11. Common Mistakes

| Mistake | Fix |
|---|---|
| Indexing every column "to be safe" | Index the queries you have; each index slows writes |
| Separate indexes on `a` and `b` for `WHERE a = ? AND b = ?` | One composite `(a, b)` |
| Wrong composite order (range column first) | Equality columns first, then range / sort |
| Expecting `(a, b)` to help `WHERE b = ?` | Leftmost-prefix rule |
| `LIKE '%word%'` on a B-tree | Inverted index / full-text search |
| Two B-trees on lat and lng for "near me" | Geospatial index |
| Hash index for range queries | B-tree |
| B-tree store for millions of writes/s | LSM-based store |
| Forgetting PK and UNIQUE are already indexed | Don't add duplicates |

---

## 12. Interview Questions with Answers

**Q1. Why are B-trees the default index?**
They're sorted and balanced with page-sized nodes, so lookups need a few disk reads and they support equality, ranges and ordering.

**Q2. Why is a B-tree only 3-4 levels deep for millions of rows?**
Each node holds hundreds of keys, so each level multiplies capacity by hundreds (100 × 100 × 100 = 1M).

**Q3. What does an index cost?**
Disk space and slower writes, since every insert or update must also update every index.

**Q4. When would you not add an index?**
Tiny tables, or write-heavy tables that are rarely queried, like append-only logs.

**Q5. B-tree vs LSM tree?**
B-tree: fast reads, in-place random writes. LSM: buffers writes and flushes sorted files sequentially, so very fast writes, but reads may check several files (helped by Bloom filters) and compaction runs in the background.

**Q6. What is compaction?**
Merging SSTables in an LSM store to drop old versions and deleted rows, keeping the number of files a read has to check small.

**Q7. When is a hash index the right choice?**
Exact-key lookups only (sessions, cache keys) where you'll never need ranges or sorting.

**Q8. Why don't two B-tree indexes on latitude and longitude work well for "near me"?**
Each returns a huge strip of the map; intersecting them is slow. Geospatial indexes understand 2D closeness.

**Q9. Geohash vs quadtree?**
Geohash is a fixed grid encoded as a string prefix: simple, works on any B-tree or Redis, but needs neighbour cells for edges. Quadtree adapts cell size to density: better for uneven data, but usually custom and in memory.

**Q10. How does full-text search work?**
An inverted index maps each word to the documents containing it; a query intersects posting lists and ranks the results.

**Q11. What is the leftmost-prefix rule?**
A composite index `(a, b, c)` can serve queries filtering on a leading set of its columns (`a`, `a,b`, `a,b,c`), not on later columns alone.

**Q12. How do you order columns in a composite index?**
Equality filters first, then the range or sort column.

**Q13. What is a covering index?**
An index containing every column a query needs, so the database answers from the index without reading the table.

**Q14. Which indexes does Postgres create automatically?**
B-trees for the primary key and every UNIQUE constraint.

**Q15. A query is slow. How do you check if it uses an index?**
Run `EXPLAIN ANALYZE`: look for an index scan vs a sequential scan, and compare estimated with actual rows.

---

## 13. Practice Drills

Name the index (type + columns) for each query. Answers below.

1. `SELECT * FROM rides WHERE driver_id = ? AND status = 'COMPLETED' ORDER BY ended_at DESC LIMIT 20`
2. Find hotels within 3 km of a point, sorted by distance.
3. Search 50M product titles for "wireless earbuds".
4. Ingest 2M IoT sensor readings per second; read the last hour per device.
5. Look up a session by token on every request.

**Answers**
1. Composite B-tree `(driver_id, status, ended_at DESC)`; add `INCLUDE (fare, pickup, drop)` if it's a hot list screen.
2. Geospatial: PostGIS (R-tree / GiST) on a `geography` column, or a geohash prefix search with neighbour cells.
3. Inverted index: Elasticsearch (or Postgres GIN on a `tsvector` for smaller scale).
4. LSM-based wide-column store (Cassandra): partition key `device_id` (bucketed by day), clustering key `reading_time DESC`.
5. Hash / key-value lookup: Redis `session:{token}` with a TTL (or a B-tree on `token` if it stays in Postgres).
