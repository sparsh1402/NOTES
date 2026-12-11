# F04 · Replication, Partitioning and Consistent Hashing

**Phase 1 · Week 2 · Foundations**

> **One-line idea:** **replication** = same data on several machines (for availability and read scale). **Partitioning (sharding)** = different data on different machines (for write scale and size). Real systems do both.

---

## Table of Contents

- [Quick Revision](#quick-revision)
- [1. Replication](#1-replication)
- [2. Replication Lag and the Problems It Causes](#2-replication-lag-and-the-problems-it-causes)
- [3. Failover](#3-failover)
- [4. Partitioning (Sharding)](#4-partitioning-sharding)
- [5. Consistent Hashing](#5-consistent-hashing)
- [6. Rebalancing and Secondary Indexes](#6-rebalancing-and-secondary-indexes)
- [7. Putting It Together](#7-putting-it-together)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions with Answers](#9-interview-questions-with-answers)
- [10. Practice Drills](#10-practice-drills)

---

## Quick Revision

| | |
|---|---|
| **Replication** | Copies of the same data. Gives availability, durability, read scale |
| **Leader-follower** | All writes to leader, followers copy. Most common (Postgres, MySQL, Mongo) |
| **Sync vs async** | Sync: no data loss on failover, slower writes. Async: fast, may lose last writes |
| **Replication lag** | Followers behind leader → stale reads. Fix: read-your-writes from leader, monotonic reads (stick to one replica) |
| **Multi-leader / leaderless** | Writes in several places → conflicts. Resolve with last-write-wins, versions, CRDTs. Leaderless uses quorums (Cassandra, Dynamo) |
| **Partitioning** | Split data by key so each node owns a subset. Gives write scale |
| **Range partitioning** | Good for range scans, risk of hot ranges (e.g. today's timestamps) |
| **Hash partitioning** | Even spread, no efficient range scan across keys |
| **Consistent hashing** | Ring of hash space; adding a node moves only ~1/N of keys. Virtual nodes smooth the spread |
| **Mod-N hashing problem** | `hash % N` remaps almost every key when N changes |
| **Interview line** | "Partition orders by orderId hash for even writes; 3 replicas each, leader-follower, async with one sync follower" |

---

## 1. Replication

### Leader-follower (single leader)

```mermaid
flowchart LR
    W["Writes"] --> L[("Leader")]
    L -- "replication log" --> F1[("Follower 1")]
    L -- "replication log" --> F2[("Follower 2")]
    R["Reads"] --> F1
    R --> F2
    R --> L
```

- Writes go to the leader, which streams changes to followers.
- Reads can be spread across followers → **read scaling**.
- **Synchronous** follower: leader waits for its ack. No loss if the leader dies, but writes are slower and block if the follower is down.
- **Asynchronous**: leader does not wait. Fast, but the last few writes can be lost on failover.
- **Semi-sync (common):** one sync follower, the rest async.

### Multi-leader

Several leaders accept writes (for example one per region). Useful for multi-region writes and offline clients. Cost: **write conflicts** (two regions edit the same row). Resolution: last-write-wins (loses data), version vectors, application merge, CRDTs.

### Leaderless (Dynamo style)

Client writes to several replicas and reads from several. Uses quorums (`W + R > N`, covered in F05). Examples: Cassandra, DynamoDB internally, Riak. Repairs stale replicas via read repair and anti-entropy.

---

## 2. Replication Lag and the Problems It Causes

With async replication, a follower may be seconds behind.

| Problem | Example | Fix |
|---|---|---|
| **Read-your-writes** | User edits profile, refreshes, sees old version | Read the user's own data from the leader for a short time after a write, or track the write's position and wait for a follower that has it |
| **Monotonic reads** | User refreshes and sees newer then older data | Pin a user to one replica (hash userId) |
| **Consistent prefix** | Sees an answer before the question | Keep causally related writes in the same partition |

---

## 3. Failover

When the leader dies:
1. **Detect** (missed heartbeats, timeout).
2. **Elect** a new leader (most up-to-date follower; consensus via Raft, ZooKeeper, etcd).
3. **Reconfigure** clients to write to the new leader.

Risks:
- **Lost writes** if async followers were behind.
- **Split brain:** two nodes think they are leader. Prevent with fencing tokens / epoch numbers and quorum-based election.
- **Timeout tuning:** too short → needless failovers; too long → longer outage.

---

## 4. Partitioning (Sharding)

| Strategy | How | Good | Bad |
|---|---|---|---|
| **Range** | Key ranges per node (A-F, G-M ...; or by time) | Range scans are efficient | Hot spots (all new writes hit "today") |
| **Hash** | `hash(key)` decides the node | Even spread | Range scans across keys hit every node |
| **Directory / lookup** | A service maps key → shard | Flexible moves | Extra hop; the directory must be highly available |
| **Compound** | Hash on first part, range on second (Cassandra PK + clustering key) | Even spread plus ordered data inside a partition | Must design keys carefully |

**Choosing the partition key:** same rules as F03. High cardinality, present in the main query, even load. Queries that do not include the partition key become **scatter-gather** (ask every shard, merge results): slower, use sparingly.

---

## 5. Consistent Hashing

**Problem with `hash(key) % N`:** add one server (N → N+1) and almost every key maps to a different server. Caches go cold; data must move everywhere.

**Consistent hashing:** place servers and keys on the same hash ring (0 to 2³² − 1). A key belongs to the **first server clockwise** from its position.

```mermaid
flowchart LR
    K1["key: user42<br/>hash 120"] --> A["Server A<br/>at 150"]
    K2["key: order9<br/>hash 400"] --> B["Server B<br/>at 520"]
    K3["key: prod7<br/>hash 800"] --> C["Server C<br/>at 900"]
```

- Add a server D at 300: only keys between 150 and 300 move (from B to D). About **1/N** of keys move.
- Remove a server: only its keys move to the next one.
- **Virtual nodes:** each physical server gets many points on the ring (e.g. 100-200). Spreads load evenly and lets bigger machines own more points.
- **Replication on the ring:** store each key on the next R distinct servers clockwise.

**Used by:** Cassandra, DynamoDB, Riak, memcached clients, load balancers with sticky routing, CDNs.

---

## 6. Rebalancing and Secondary Indexes

**Rebalancing approaches**
- **Fixed number of partitions** (many more than nodes, e.g. 1,000 partitions on 10 nodes). Move whole partitions when nodes join. Simple and common (Elasticsearch, Kafka, Couchbase).
- **Dynamic splitting:** split a partition when it grows too large (HBase, MongoDB).
- **Consistent hashing with vnodes** (Cassandra).

Rebalance slowly and in the background; a sudden mass move can overload the cluster.

**Secondary indexes on partitioned data**
- **Local (document-partitioned):** each shard indexes its own rows. Writes are cheap; reads by the indexed field must query every shard (scatter-gather).
- **Global (term-partitioned):** the index itself is partitioned by the indexed value. Reads hit one shard; writes touch several and are usually async.

---

## 7. Putting It Together

Example: an orders store at large scale.

- Partition by `hash(orderId)` into 64 shards → even write spread.
- Each shard: 1 leader + 2 followers across availability zones, one sync follower.
- Reads of "my order right after placing it" go to the leader (read-your-writes); history pages can read followers.
- "Orders by customer" handled by a separate table or global index keyed by `customerId` (F03).
- Adding capacity: move some of the 64 logical shards to new machines.

**Interview phrasing**
> "I'll partition by hash of orderId for even writes. Each partition has three replicas across zones, leader-follower with one synchronous follower so we don't lose paid orders on failover. Reads right after a write go to the leader."

---

## 8. Common Mistakes

| Mistake | Fix |
|---|---|
| Saying "shard it" with no key | Name the partition key and why |
| Mixing up replication and partitioning | Replication = copies; partitioning = split |
| `hash % N` for a growing cluster | Consistent hashing or fixed logical partitions |
| Ignoring replication lag | Mention read-your-writes where it matters |
| Range partitioning by timestamp for heavy writes | Hash first, or compound key (bucket + time) |
| Forgetting split brain on failover | Fencing tokens, quorum election |

---

## 9. Interview Questions with Answers

**Q1. Replication vs partitioning?**
Replication copies the same data for availability and read scale. Partitioning splits data so each node handles a subset, for write scale and storage.

**Q2. Sync or async replication for payments?**
At least one synchronous replica (or a quorum write) so an acknowledged payment survives leader loss.

**Q3. How does consistent hashing reduce data movement?**
Only keys in the arc between the new node and its predecessor move, about 1/N of keys, instead of almost all with mod-N.

**Q4. Why virtual nodes?**
With few physical nodes, ring positions are uneven. Many virtual points per server average out the load and allow weighted capacity.

**Q5. What is a scatter-gather query?**
A query without the partition key is sent to every shard and results are merged. Latency is set by the slowest shard; avoid in hot paths.

**Q6. What is split brain and how do you prevent it?**
Two nodes both acting as leader and accepting writes. Prevent with quorum-based election and fencing tokens that storage checks before accepting writes.

**Q7. How do you handle a user reading their own write from a lagging replica?**
Route that user's reads to the leader for a short window after writing, or include the write's log position and read only from a replica that has caught up.

**Q8. Why is range partitioning by time risky?**
All current writes land on the newest partition, creating a hot spot. Use hash + time or bucketed keys.

---

## 10. Practice Drills

1. A cache cluster grows from 10 to 11 nodes with mod-N hashing. Roughly what fraction of keys move? With consistent hashing?
2. Choose partition keys for: (a) chat messages, (b) driver locations, (c) payments ledger.
3. A follower is 3 s behind. A user posts a comment and refreshes. What can go wrong and how do you fix it?

**Answers**
1. Mod-N: ~90%+ of keys move (most keys change bucket). Consistent hashing: ~1/11 ≈ 9%.
2. (a) chatId (bucketed by time for huge groups). (b) driverId for latest location; geo-cell for "drivers near me". (c) accountId, so one account's entries are ordered together.
3. The comment is missing after refresh. Read the user's own data from the leader for a few seconds after writing, or wait for a replica at that log position.
