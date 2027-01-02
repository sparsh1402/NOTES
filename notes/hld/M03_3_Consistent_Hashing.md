# M03.3 · Consistent Hashing

**Module 3 of 12 · Thinking in Scale · Lesson 3 of 5** · Read 2 Jan 2027

> **Source:** Hello Interview course, Thinking in Scale → Consistent Hashing, summarised in my own words, merged with the ring and rebalancing parts of my earlier draft (F04), with my own examples and interview Q&A.
>
> **The one thing to remember:** put servers and keys on a **ring**; a key belongs to the **first server clockwise**. Adding or removing a server moves only the keys next to it, not everything. **Virtual nodes** spread that load evenly. In most interviews, one sentence is enough: *"DynamoDB / Cassandra use consistent hashing under the hood."* Go deep only when asked to design a distributed cache, database or message broker.

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [One-Page Revision Map](#one-page-revision-map)
- [1. The Problem: Modulo Hashing](#1-the-problem-modulo-hashing)
- [2. The Hash Ring](#2-the-hash-ring)
- [3. Adding and Removing a Node](#3-adding-and-removing-a-node)
- [4. Virtual Nodes](#4-virtual-nodes)
- [5. Hot Spots: Keys vs Traffic](#5-hot-spots-keys-vs-traffic)
- [6. Replication on the Ring](#6-replication-on-the-ring)
- [7. Alternatives: Fixed Slots and Fixed Partitions](#7-alternatives-fixed-slots-and-fixed-partitions)
- [8. Where It's Used](#8-where-its-used)
- [9. When to Go Deep in an Interview](#9-when-to-go-deep-in-an-interview)
- [10. Worked Example: Distributed Cache](#10-worked-example-distributed-cache)
- [11. Common Mistakes](#11-common-mistakes)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Drills](#13-practice-drills)

---

## Quick Revision

| | |
|---|---|
| **Problem** | `hash(key) % N`: change N (add or lose a server) and **almost every key moves** → load spike, slow or missing data |
| **Ring** | Hash space as a circle (0 to 2³² − 1). Hash each server onto it. A key goes to the **first server clockwise** |
| **Add a server** | Only keys in the arc between the new server and the one before it move (about 1/N of data) |
| **Remove a server** | Only that server's keys move, to the next server clockwise |
| **Virtual nodes** | Each server sits at many points (`DB1-vn1`, `DB1-vn2` ...). A lost server's keys spread across **many** servers; a new server takes a bit from many. Bigger machines can get more points |
| **Hot spots** | Consistent hashing spreads **keys**, not **traffic**. Hot keys need replication, key salting, or adaptive rebalancing |
| **Key distinction** | Virtual nodes fix **structural** imbalance; replication and salting fix **workload** imbalance |
| **Replication** | Store each key on the next N distinct servers clockwise (Cassandra). On failure a replica serves it: **no data moves** |
| **When data moves** | Planned changes: adding capacity, permanently replacing a node |
| **Alternative** | **Fixed slots**: Redis Cluster uses `CRC16(key) mod 16384`, slot ranges assigned to nodes |
| **Used by** | Cassandra, DynamoDB, CDNs, distributed caches, load balancers with sticky routing |
| **Interview depth** | Usually one sentence. Deep dive for "design a distributed cache / DB / message broker" |

---

## One-Page Revision Map

Everything in this note on one diagram. Revise from this; open the sections below only for what you can't explain.

```mermaid
flowchart LR
    R(("Consistent<br/>Hashing"))
    R --> C0["Problem"]
    C0 --> D0["hash % N<br/>Change N and almost every key moves<br/>Load spike, slow or missing data"]
    R --> C1["Ring"]
    C1 --> D1["Servers and keys on one circle<br/>Key goes to first server clockwise<br/>Space 0 to 2^32 - 1"]
    R --> C2["Add or remove"]
    C2 --> D2["Add: only the neighbouring arc moves<br/>Remove: only that server's keys move<br/>About 1/N of data"]
    R --> C3["Virtual nodes"]
    C3 --> D3["Each server at many points<br/>Lost load spreads to many servers<br/>Weight big machines higher"]
    R --> C4["Hot spots"]
    C4 --> D4["Spreads keys, not traffic<br/>Replicate hot keys, salt keys<br/>Adaptive rebalancing"]
    R --> C5["Replication"]
    C5 --> D5["Key on next N servers clockwise<br/>Failure: replica serves, no data moves<br/>Data moves only on planned changes"]
    R --> C6["Alternatives"]
    C6 --> D6["Redis: 16,384 fixed slots<br/>Fixed logical partitions<br/>Same goal: move little data"]
    R --> C7["Interview"]
    C7 --> D7["Usually one sentence<br/>Go deep for distributed cache,<br/>database or message broker"]
    classDef cat fill:#3b3f8f,stroke:#7f77dd,color:#fff
    classDef det fill:#1f2937,stroke:#4b5563,color:#e5e7eb,text-align:left
    class C0,C1,C2,C3,C4,C5,C6,C7 cat
    class D0,D1,D2,D3,D4,D5,D6,D7 det
```

---

## 1. The Problem: Modulo Hashing

You shard restaurant data across 3 databases with `db = hash(restaurant_id) % 3`. It spreads data evenly, until the number of databases changes.

```mermaid
flowchart LR
    subgraph N3["3 databases: hash % 3"]
        A1["restaurant 1234 → DB 1"]
        A2["restaurant 5678 → DB 0"]
        A3["restaurant 9012 → DB 2"]
    end
    subgraph N4["4 databases: hash % 4"]
        B1["restaurant 1234 → DB 0 (moved)"]
        B2["restaurant 5678 → DB 2 (moved)"]
        B3["restaurant 9012 → DB 2"]
    end
    N3 -- "add a database" --> N4
```

- **Adding a database:** `% 3` becomes `% 4` and **most keys map to a different database**, not just the ones that should move to the new one. Every database is suddenly busy copying data; users see slow or failed requests.
- **Losing a database:** `% 3` becomes `% 2`, and the same mass reshuffle happens at the worst possible time.

---

## 2. The Hash Ring

1. Treat the hash space as a **circle** (in real systems 0 to 2³² − 1; use 0-100 to picture it).
2. **Hash each server** onto the ring: four databases at positions 0, 25, 50, 75.
3. **Hash each key** onto the same ring, then **walk clockwise** to the first server. That server owns the key.

```mermaid
flowchart LR
    P0["DB1 at 0"] --> K1["key at 12"] --> P25["DB2 at 25"] --> K2["key at 40"] --> P50["DB3 at 50"] --> K3["key at 68"] --> P75["DB4 at 75"] --> K4["key at 88"]
    K4 -. "wraps around to 0" .-> P0
```

Here: key 12 → DB2, key 40 → DB3, key 68 → DB4, key 88 → wraps past 100 → DB1.

No modulo by server count, so the number of servers can change without changing where most keys go.

---

## 3. Adding and Removing a Node

```mermaid
flowchart TB
    subgraph ADD["Add DB5 at position 90"]
        A0["Keys 75 to 90 used to go to DB1"] --> A1["Now they go to DB5"]
        A2["Every other key: unchanged"]
    end
    subgraph REM["DB2 at 25 fails"]
        R0["Keys 0 to 25 used to go to DB2"] --> R1["Now they go to DB3 at 50"]
        R2["Every other key: unchanged"]
    end
```

- **Add DB5 at 90:** only keys between 75 and 90 move (from DB1 to DB5): about 15% of all data, instead of almost all of it with modulo.
- **Remove DB2:** only DB2's keys move, to the next server clockwise (DB3).
- In general about **1/N** of the keys move.

---

## 4. Virtual Nodes

**Problem left over:** when DB2 fails, **all** its keys go to DB3. DB3 now carries double the load of the others. And a new server only relieves the single neighbour before it.

**Fix:** put each server at **many points** by hashing variations of its name (`DB1-vn1`, `DB1-vn2`, `DB1-vn3` ...). The points of all servers interleave around the ring.

```mermaid
flowchart TB
    subgraph NOV["Without virtual nodes"]
        X["DB2 fails"] --> Y["All its keys go to DB3<br/>DB3 load doubles"]
    end
    subgraph V["With virtual nodes"]
        F["DB2 fails"] --> G1["DB2-vn1 keys go to DB1"]
        F --> G2["DB2-vn2 keys go to DB3"]
        F --> G3["DB2-vn3 keys go to DB4"]
        G1 --> H["Load spreads evenly"]
        G2 --> H
        G3 --> H
    end
```

- **On failure:** the lost server's keys spread over many servers.
- **On adding a server:** its points are scattered, so it takes a small slice from **many** servers, balancing the cluster immediately.
- **More virtual nodes per server → more even spread** (often 100-200 per server).
- **Weighting:** a machine with twice the capacity gets twice as many virtual nodes.

---

## 5. Hot Spots: Keys vs Traffic

Consistent hashing spreads **keys** evenly, not **requests**. One very popular key (a blockbuster movie's seats, a celebrity's profile) still lands on one server.

```mermaid
flowchart LR
    subgraph STRUCT["Structural imbalance: uneven keys"]
        S1["Few ring points per server"] --> S2["Fix: virtual nodes"]
    end
    subgraph WORK["Workload imbalance: uneven traffic"]
        W1["One key gets 100x reads"] --> W2["Fix: replicate the hot key"]
        W1 --> W3["Fix: salt the key<br/>movie-42-0 .. movie-42-9"]
        W1 --> W4["Fix: adaptive rebalancing<br/>DynamoDB does it automatically"]
    end
```

| Fix | How | Note |
|---|---|---|
| **Read replicas for hot keys** | Copy the popular key to several nodes, load-balance reads | Most common |
| **Key salting** | Add a suffix (`movie-42-{0..9}`) so copies hash to different nodes; reads fan out and combine | Good for hot counters and writes too |
| **Adaptive rebalancing** | Watch traffic and move busy key ranges off overloaded nodes | Complex to run yourself; DynamoDB does it automatically |

**Say it this way:** *"Virtual nodes fix uneven key distribution; replication and key salting fix uneven traffic."*

---

## 6. Replication on the Ring

Consistent hashing says **where** a key lives; it doesn't move terabytes instantly when a node dies. Real systems combine it with **replication** so a failure needs no data movement at all.

```mermaid
flowchart LR
    K["key hashes here"] --> N1["Node A<br/>replica 1"] --> N2["Node B<br/>replica 2"] --> N3["Node C<br/>replica 3"] --> N4["Node D"]
```

- **Cassandra:** each key is stored on the next **N** distinct nodes clockwise (replication factor 3 → A, B, C). If A dies, B and C keep serving it.
- **DynamoDB:** each partition is replicated across **three availability zones**; if the leader fails, a replica is promoted by consensus (Raft-style). No data moves.
- **Data moves only during planned membership changes:** adding capacity, or permanently replacing a node to restore the replication factor. Even then only a bounded slice of keys.

---

## 7. Alternatives: Fixed Slots and Fixed Partitions

(Partly from my F04 draft.) Not every system uses a ring, but they share the goal: **move little data when the cluster changes.**

```mermaid
flowchart LR
    subgraph RING["Consistent hashing ring"]
        R1["key"] --> R2["hash onto ring"] --> R3["first node clockwise"]
    end
    subgraph SLOTS["Fixed hash slots: Redis Cluster"]
        S1["key"] --> S2["CRC16(key) mod 16384"] --> S3["slot 5021"] --> S4["node owning slots 5000-5460"]
    end
```

| Approach | How | Trade-off | Used by |
|---|---|---|---|
| **Consistent hashing ring + vnodes** | Keys go to the first node clockwise | Automatic; fine-grained | Cassandra, Dynamo-style stores, CDNs |
| **Fixed hash slots** | Key → one of 16,384 slots; slot ranges assigned to nodes; rebalancing = moving slots | Simple to reason about; moving slots needs coordination | **Redis Cluster** |
| **Fixed number of partitions** | Create many more partitions than nodes (e.g. 1,000 on 10 nodes); move whole partitions when nodes join | Simple; partition count chosen up front | Elasticsearch, Kafka, Couchbase |
| **Dynamic splitting** | Split a partition when it grows too big | Adapts to data | HBase, MongoDB (chunks) |

"Consistent hashing" is used loosely in practice. Some systems that claim it actually use fixed slot ranges. What matters is the principle: **bounded data movement when the cluster changes.**

---

## 8. Where It's Used

Anywhere data or requests are spread across a changing set of servers:
- **Databases:** Cassandra, DynamoDB (partition placement).
- **Caches:** distributed cache clients choose the cache node by ring, so adding a node invalidates only ~1/N of the cache.
- **CDNs:** which edge server caches which object.
- **Message brokers and app servers:** routing a user or topic to the same server consistently (sticky sessions, WebSocket servers, stateful workers).

---

## 9. When to Go Deep in an Interview

```mermaid
flowchart TB
    Q{"What are you asked to design?"}
    Q -- "A product: Uber, feed, Ticketmaster" --> A["One line:<br/>DynamoDB or Cassandra handle it<br/>with consistent hashing"]
    Q -- "Infrastructure: distributed cache,<br/>database or message broker" --> B["Deep dive"]
    B --> B1["Why not modulo"]
    B --> B2["Ring and clockwise lookup"]
    B --> B3["Virtual nodes"]
    B --> B4["Node failure and addition"]
    B --> B5["Hot keys: replicate, salt"]
    B --> B6["Replication on the ring"]
```

Most interviews are the first kind. Spend the time on the problem's real bottleneck, not on re-explaining the ring.

---

## 10. Worked Example: Distributed Cache

*Design a cache cluster in front of the database, 20 nodes, adding nodes at peak season without losing most of the cache.*

```mermaid
flowchart LR
    APP["App servers<br/>client library holds the ring"] --> RING{"hash(key) on ring<br/>with 150 vnodes per node"}
    RING --> C1[("Cache node 1")]
    RING --> C2[("Cache node 2")]
    RING --> C20[("... Cache node 20")]
    CFG[("Cluster config<br/>ZooKeeper or etcd")] -. "membership changes" .-> APP
```

- **Routing:** the client library hashes each key onto the ring and talks to the owning node directly (client-side load balancing, no extra hop).
- **Adding node 21:** only ~1/21 of keys get new owners, so only ~5% of the cache goes cold (vs ~95% with modulo).
- **Node failure:** its keys spread across the others via virtual nodes; with replication (key also on the next node), reads hit the replica immediately.
- **Membership:** a config service (ZooKeeper / etcd) announces node changes to all clients.
- **Hot key:** replicate it on several nodes or add a short in-process cache.

---

## 11. Common Mistakes

| Mistake | Fix |
|---|---|
| Using `hash % N` for a cluster that grows | Consistent hashing or fixed slots |
| Explaining the ring in a product interview nobody asked about | One sentence, move on |
| Forgetting virtual nodes | Without them, a failed node dumps all its load on one neighbour |
| Claiming consistent hashing solves hot keys | It balances keys, not traffic: replicate or salt hot keys |
| Saying data moves when a node fails | With replication, replicas serve; data moves only on planned changes |
| Saying Redis Cluster uses a ring | It uses 16,384 fixed hash slots |

---

## 12. Interview Questions with Answers

**Q1. Why not just use `hash(key) % N`?**
Changing N remaps almost every key, causing a huge data move and load spike whenever you add or lose a server.

**Q2. How does consistent hashing decide where a key goes?**
Servers and keys are hashed onto the same ring; a key belongs to the first server clockwise from its position.

**Q3. How much data moves when you add a server?**
Only the keys in the arc it takes over, roughly 1/N of the data.

**Q4. What are virtual nodes and why use them?**
Each server is placed at many ring positions, so load is even, a failed server's keys spread across many servers, and a new server takes a little from many. You can also weight bigger machines.

**Q5. Does consistent hashing fix hot keys?**
No. It spreads keys, not traffic. Hot keys need replication, key salting or adaptive rebalancing.

**Q6. A node fails. Does data move?**
Not if data is replicated: the replicas on the next nodes keep serving it. Data is re-replicated later to restore the replication factor.

**Q7. How does Cassandra replicate on the ring?**
It stores each key on the next N distinct nodes clockwise (the replication factor).

**Q8. How does Redis Cluster distribute keys?**
`CRC16(key) mod 16384` gives a slot; ranges of slots are assigned to nodes, and rebalancing moves slots.

**Q9. Consistent hashing vs fixed partitions?**
Both limit data movement. Fixed partitions create many partitions up front and move whole partitions between nodes; consistent hashing places keys by ring position with virtual nodes.

**Q10. Where besides databases is it used?**
Distributed caches, CDNs choosing edge servers, load balancers for sticky routing, message brokers and stateful services.

**Q11. When should you deep dive on it in an interview?**
When designing infrastructure: a distributed cache, database or message broker. Otherwise one sentence.

**Q12. How do clients learn about ring changes?**
A membership / config service (ZooKeeper, etcd, or gossip as in Cassandra) broadcasts node additions and removals.

---

## 13. Practice Drills

1. A cache cluster has 10 nodes using `hash % 10`. You add one node. Roughly what fraction of keys now miss? With consistent hashing?
2. A cluster has 4 nodes and no virtual nodes. One node dies. What happens to the load, and how do virtual nodes change it?
3. One movie's seat map gets 100x the reads of any other key. Does adding more nodes to the ring help? What does?

**Answers**
1. With modulo, about 90% of keys change owner (cache mostly cold). With consistent hashing about 1/11 ≈ 9%.
2. All of the dead node's keys go to its clockwise neighbour, which now has double load. With virtual nodes the dead node's keys spread across all three survivors (about 1/3 extra each).
3. No, because the key still maps to one node. Replicate the hot key across several nodes (or salt it: `movie-42-0..9`) and cache it in-process for a few seconds.
