# Mock HLD Round — Distributed Key-Value Store

Nov 13, 2026 · @Aniswar

## Round overview

This is a full 45-minute senior-level HLD round: design a distributed key-value store (think Dynamo / Cassandra / Riak). The candidate lands on a leaderless, consistent-hashing design with tunable quorums and an LSM-tree storage engine, and gets a **Strong Hire** in the scorecard.

| Phase | Time | What the interviewer is checking |
| --- | --- | --- |
| Requirements | 0–7 min | Does the candidate scope before drawing? |
| Estimates | 7–12 min | Can they turn "large scale" into numbers that drive choices? |
| API + high-level design | 12–20 min | A clean, end-to-end path for get and put |
| Deep dives | 20–35 min | Partitioning, replication, consistency, conflicts, storage engine |
| Failures + curveballs | 35–43 min | Node loss, partitions, hot keys, a change in requirements |
| Wrap-up | 43–45 min | Trade-off summary and what they would build next |

**How to use it:** cover the Candidate lines and answer each Interviewer prompt out loud first, then compare. Each interviewer turn ends with an **Open:** line listing questions still on the table. The cheat sheet at the end is your 5-minute revision before a real round.

## Part 1 — Requirements (0–7 min)

**Interviewer:** Let's design a distributed key-value store. Assume it's an internal platform that many product teams at a large company will use. Where would you like to start?

*Open: scope of the system.*

**Candidate:** I'd like to pin down functional scope first. Is the interface just `put(key, value)` and `get(key)`, plus `delete`? Or do teams expect range scans, secondary indexes or transactions?

**Interviewer:** Get, put and delete only. No range scans, no multi-key transactions. Values are opaque blobs.

*Open: size limits, consistency, availability targets.*

**Candidate:** What are typical key and value sizes? That decides whether we store values inline or point to blob storage.

**Interviewer:** Keys up to 256 bytes. Values average 10 KB, hard cap 1 MB.

*Open: consistency, availability targets.*

**Candidate:** The big one is consistency versus availability. If a network partition splits the cluster, should writes keep succeeding on both sides, or should one side reject them?

**Interviewer:** The flagship user is a shopping-cart service. They'd rather accept a write than fail it. But some teams want strongly consistent reads for things like config flags.

*Open: latency and availability targets, scale.*

**Candidate:** So we want a system that is **AP by default with tunable consistency per request**. Teams that need strong reads can pay for it in latency. What latency and availability targets should I design for?

**Interviewer:** p99 under 10 ms for both reads and writes within a region. Availability 99.99%. Scale numbers in a moment.

**Candidate:** Let me summarise what I've written down.

**Functional requirements**

- `put(key, value)`, `get(key)`, `delete(key)`
- Per-request consistency level (e.g. ONE, QUORUM, ALL)
- Optional TTL per key

**Non-functional requirements**

- Highly available for writes, including during partitions (AP default)
- p99 latency under 10 ms in-region
- 99.99% availability, durable once acknowledged
- Horizontally scalable: add nodes without downtime
- Multi-tenant, so one noisy team cannot starve others

**Out of scope:** range queries, secondary indexes, multi-key transactions, SQL.

**Interviewer:** Good. That's the right list. Moving on.

> **Why this lands:** the candidate asked about partition behaviour early. That single question decides the whole architecture (leader-based vs leaderless), so asking it in minute 4 shows seniority.

## Part 2 — Back-of-envelope estimates (7–12 min)

**Interviewer:** Here are the numbers. Peak load is 500K reads/sec and 100K writes/sec. We expect about 10 billion live keys. How big is this cluster?

*Open: storage size, node count, bandwidth.*

**Candidate:** I'll do storage first, because I suspect it drives the node count.

| Quantity | Working | Result |
| --- | --- | --- |
| Raw data | 10B keys × 10 KB | 100 TB |
| With replication (N = 3) | 100 TB × 3 | 300 TB |
| With LSM overhead (\~1.3× for compaction headroom, tombstones) | 300 TB × 1.3 | \~400 TB |
| Usable per node | 4 TB NVMe, kept at 60% full | 2.4 TB |
| Nodes for storage | 400 TB ÷ 2.4 TB | **\~170 nodes** |
| Write ingress | 100K/s × 10 KB | 1 GB/s (3 GB/s across replicas) |
| Read egress | 500K/s × 10 KB | 5 GB/s |
| Replica reads at QUORUM | 500K/s × 2 replicas | 1M/s → \~6K/s per node |
| Replica writes | 100K/s × 3 replicas | 300K/s → \~1.8K/s per node |

**Candidate:** So storage sets the size at roughly 170 nodes. At that size each node only serves about 6K reads and 2K writes per second, and \~30 MB/s of egress. An NVMe box handles that easily. We have plenty of throughput headroom, which means hot keys, not average load, will be our real throughput problem.

**Interviewer:** Why keep disks only 60% full?

*Open: none beyond this.*

**Candidate:** Compaction in an LSM tree temporarily needs extra space, sometimes as much as the SSTables being merged. Rebalancing after a node loss also pushes data onto survivors. Running near 100% full risks a node falling over during exactly the event we need it for.

> **Why this lands:** the estimate ends in a design conclusion ("storage-bound, so watch hot keys"), not just a number.

## Part 3 — API and high-level architecture (12–20 min)

**Interviewer:** Walk me through the API and the high-level design.

*Open: API, components, read and write path.*

**Candidate:** The API is small. I'd expose it over gRPC for low overhead, with a thin client library.

```
Put(key, value, ttl?, consistency=QUORUM, context?) -> { version_context }
Get(key, consistency=QUORUM) -> { values[], version_context }
Delete(key, consistency=QUORUM, context?) -> { ok }
```

**Candidate:** Two details matter. First, `Get` can return **more than one value** if there are concurrent writes we couldn't order; the client merges them. Second, `context` carries the version (a vector clock) the client last read, so the next `Put` tells us what it is replacing.

**Candidate:** For the architecture, I'll go leaderless, Dynamo-style, because the requirement is writes that succeed during partitions:

1. **Clients** use a smart client library that caches the ring and can call the right node directly.
2. **Any storage node can act as coordinator** for a request. There is no master in the data path.
3. **Consistent hashing ring with virtual nodes** maps each key to N = 3 replicas.
4. **Gossip** spreads membership and ring ownership among nodes.
5. **A small config store** (etcd / ZooKeeper, 3 or 5 nodes) holds the authoritative ring and tenant quotas. It is off the data path.
6. **Each node** runs an LSM-tree storage engine: commit log, memtable, SSTables.

**Write path:** coordinator hashes the key, finds the 3 replicas, sends the write to all 3 in parallel, and acks the client once W = 2 replicas confirm.

**Read path:** coordinator asks R = 2 replicas (or all 3, using digests from 2), returns the newest version, and repairs any stale replica in the background.

The picture below shows the full layout.

&#91;embedded content: KV store architecture · ring of 6 nodes, 3 replicas, LSM engine\]

A key hashes just before A, so A, B and C hold it. The client sends straight to A, which writes to all three and acks after two confirm.

**Interviewer:** Why not a leader per partition, like Raft groups?

*Open: none beyond this.*

**Candidate:** A leader gives strong consistency for free, but during a partition the minority side cannot write, and leader failover takes seconds. The cart team said they'd rather accept a write than fail it. Leaderless with quorums lets any 2 of 3 replicas take a write. I'd keep Raft as the option for a CP tier later (see the curveball in Part 5).

## Part 4 — Deep dives (20–35 min)

### 4a. Partitioning

**Interviewer:** Why consistent hashing with virtual nodes instead of `hash(key) mod N`?

*Open: partitioning; replication, consistency and storage still to come.*

**Candidate:** With `mod N`, adding one node remaps almost every key, which means moving \~100 TB. With consistent hashing, a new node only takes the key ranges next to its tokens, about 1/N of the data.

Virtual nodes fix two more problems. With one token per node, ranges are uneven and a dead node dumps its whole load on one neighbour. With \~256 tokens per node, load spreads within a few percent, and a failed node's work spreads across the whole cluster. Bigger machines can simply get more tokens.

**Interviewer:** How does a new node actually join?

*Open: replication, consistency, storage.*

**Candidate:** The operator registers it in the config store. It picks tokens, gossip spreads the new ring, and it **streams** the affected ranges from current owners. During streaming, writes for those ranges go to both old and new owners, and reads stay on the old owners. Once streaming finishes we flip ownership and the old owners clean up. Streaming is throttled so it doesn't hurt p99.

### 4b. Replication and quorums

**Interviewer:** Explain your choice of N, W and R.

*Open: consistency, conflict handling, storage.*

**Candidate:** N = 3 replicas, placed on 3 different racks or availability zones, so one AZ loss keeps 2 copies. The rule is:

```latex
R + W > N \implies \text{every read quorum overlaps the latest write quorum}
```

With N = 3, W = 2, R = 2, we tolerate one replica down for both reads and writes, and reads see the latest acknowledged write. Teams tune it per request:

| Setting | Gives you | Costs you |
| --- | --- | --- |
| W = 1, R = 1 | Fastest, always available | Stale reads possible |
| W = 2, R = 2 (default) | Read-your-writes in normal operation | Fails if 2 of 3 replicas are down |
| W = 3, R = 1 | Fast reads, latest data | Any replica down blocks writes |
| W = 1, R = 3 | Fast writes | Any replica down blocks strong reads |

**Interviewer:** Does R + W > N give you linearizability?

*Open: conflict handling, storage.*

**Candidate:** No, and that's an important caveat. With **sloppy quorums** and hinted handoff, a write can land on nodes outside the key's 3 home replicas, so the overlap guarantee breaks during failures. Even with strict quorums, concurrent reads and writes can see values out of order. If a team needs true linearizability, that's the CP tier, not this path.

### 4c. Versioning and conflicts

**Interviewer:** Two clients update the same cart on opposite sides of a partition. What happens?

*Open: storage engine.*

**Candidate:** Each value carries a **vector clock**: a list of (node, counter) pairs. When the partition heals, we compare clocks:

- If one clock descends from the other, the newer one wins and the older is discarded.
- If neither descends, the writes were concurrent. We keep **both siblings** and return both on the next `Get`.

The cart client merges the siblings (union of items) and writes back with the merged context, which collapses them. For teams that don't want to merge, we offer **last-write-wins** using hybrid logical timestamps. LWW is simpler but silently drops one of two concurrent writes. For counters and sets we could offer CRDTs later.

To stop vector clocks growing forever, we cap them at \~10 entries and prune the oldest by timestamp.

### 4d. Storage engine

**Interviewer:** Why an LSM tree and not a B-tree?

*Open: none beyond this.*

**Candidate:** We're write-heavy at 100K writes/sec, and LSM turns random writes into sequential ones. The write path is:

1. Append to the **commit log** and fsync (group commit every few ms for throughput).
2. Insert into the **memtable**, an in-memory sorted structure. Ack.
3. When the memtable reaches \~64 MB, flush it to an immutable **SSTable** on disk.
4. Background **compaction** merges SSTables and drops overwritten values and expired tombstones.

Reads check memtable, then SSTables newest to oldest. A **Bloom filter** per SSTable skips files that can't hold the key, and a block cache holds hot data. I'd use leveled compaction since our reads outnumber writes 5:1; it costs more write amplification but keeps reads to \~1–2 disk lookups.

Deletes write a **tombstone**. We must keep tombstones longer than the maximum repair interval (say 10 days); otherwise a replica that missed the delete could resurrect the value during repair.

For 1 MB values, I'd split large values from keys (WiscKey-style value log) so compaction doesn't rewrite big blobs over and over.

## Part 5 — Failures and curveballs (35–43 min)

**Interviewer:** Node B dies in the middle of a write. Walk me through it.

*Open: failure detection, recovery, hot keys, curveball.*

**Candidate:** There are three layers of defence, from fast to slow:

| Mechanism | When it runs | What it fixes |
| --- | --- | --- |
| **Hinted handoff** | During the outage | Coordinator writes B's copy to a healthy node D with a hint "belongs to B". W = 2 is still met. D replays the hint when B returns. |
| **Read repair** | On every read | If replicas disagree, the coordinator writes the newest version back to the stale one. |
| **Anti-entropy (Merkle trees)** | Background, e.g. daily per range | Replicas compare hash trees per token range and sync only the differing branches. Catches keys nobody reads. |

Failure detection is by gossip with a **phi-accrual detector**, which turns heartbeat gaps into a suspicion score instead of a fixed timeout. Short blips use hinted handoff. If B stays down past a threshold (say 3 hours), operators replace it and the new node streams its ranges from the other replicas.

**Interviewer:** What if the node crashes after acking but before flushing the memtable?

*Open: hot keys, curveball.*

**Candidate:** The commit log was fsynced before the ack, so on restart we replay it into a fresh memtable. With group commit there's a few-millisecond window. Since W = 2, the other replica still has the write, so we don't lose acknowledged data unless both fail in that window.

**Interviewer:** One key — a flash-sale config — is getting 200K reads/sec. What breaks?

*Open: curveball.*

**Candidate:** Those reads all land on 3 replicas, which is \~65K per node versus our \~6K average. Fixes, in order:

1. **Detect it:** nodes report per-key heat with a count-min sketch; the client library learns which keys are hot.
2. **Client-side cache** with a short TTL (say 1 s) for keys marked hot. This absorbs most of it.
3. **Read from any replica** (R = 1) for that key, spreading over all 3.
4. For extreme cases, **replicate hot keys** to extra nodes (key salting for reads).

For hot *write* keys, like a counter, I'd shard the key into sub-keys (`counter#0..#15`) and sum them on read.

**Interviewer:** Curveball: a payments team now wants compare-and-set with strong consistency on some keys. Does your design survive?

*Open: none — wrap-up next.*

**Candidate:** Not on the leaderless path. Quorums can't give a safe compare-and-set. I'd add a **CP keyspace**: same storage engine and ring, but each token range is a **Raft group** of its 3 replicas, with one leader serialising writes. The client chooses the keyspace when creating a table. CP keyspaces can't accept writes on the minority side of a partition, and the payments team accepts that. The other option is Paxos-based lightweight transactions per key (as Cassandra does), which costs \~4 round trips per CAS. I'd only pick that if CAS is rare.

**Interviewer:** Last one. How do you protect tenants from each other?

**Candidate:** Per-tenant quotas for QPS and storage, kept in the config store and enforced with token buckets on each coordinator. Over-quota requests get a fast `429` with retry-after. Compaction and streaming run with I/O priority below foreground traffic. Big tenants can get dedicated keyspaces with their own vnode placement.

**Interviewer:** Good. We're at time. Give me a 30-second summary.

**Candidate:** Leaderless Dynamo-style store: consistent hashing with vnodes, N = 3 across AZs, tunable W/R per request. Vector clocks with client merge or LWW for conflicts. Hinted handoff, read repair and Merkle anti-entropy for convergence. LSM engine with Bloom filters for a write-heavy workload. A Raft-backed CP keyspace for teams that need CAS. Next I'd build multi-region async replication and observability on repair lag and p99 per tenant.

## Interviewer scorecard

**Verdict: Strong Hire (Senior).** The candidate drove the round, tied every choice to a stated requirement, and named the limits of their own design before being asked.

| Dimension | Score (1–4) | Evidence |
| --- | --- | --- |
| Requirements & scoping | 4 | Asked about partition behaviour in minute 4; set explicit out-of-scope |
| Estimation | 4 | Found the design was storage-bound and drew a conclusion from it |
| High-level design | 4 | Clean read and write paths; config store kept off the data path |
| Depth: replication & consistency | 4 | Quorum maths, and admitted sloppy quorums break the overlap guarantee |
| Depth: storage engine | 3 | Solid LSM and tombstone answer; compaction tuning stayed shallow |
| Failure handling | 4 | Three repair layers, phi-accrual, commit-log replay |
| Adaptability (curveball) | 4 | Added a Raft CP keyspace without rewriting the system |
| Communication | 3 | Clear and structured; a few answers ran long |

**What would have lowered the score**

- Jumping straight to boxes without asking about partition behaviour
- Claiming R + W > N means "strongly consistent" with no caveat
- Picking a leader-based design and never addressing write availability
- Forgetting tombstone expiry and resurrected deletes

**What to tighten next time**

- Compare size-tiered and leveled compaction in one sentence each, with when to use each
- Say a number for p99 under each consistency level (e.g. ONE \~2 ms, QUORUM \~5 ms in-region)
- Bring up multi-region (async replication, per-region quorum like LOCAL\_QUORUM) before the interviewer does
- Keep each answer to about 60–90 seconds, then check in

## Cheat sheet

The whole design, its trade-offs, and the follow-ups you're most likely to get, in 5 minutes of reading.

**Design in one breath:** consistent hashing + vnodes → N = 3 across AZs → tunable W/R → vector clocks or LWW → hinted handoff + read repair + Merkle trees → LSM engine with Bloom filters → gossip + phi-accrual → optional Raft CP keyspace.

| Decision | Chosen | Alternative | Pick the alternative when |
| --- | --- | --- | --- |
| Topology | Leaderless (Dynamo) | Leader per shard (Raft, Spanner) | Strong consistency matters more than write availability |
| Partitioning | Consistent hashing + vnodes | Range partitioning | You need range scans |
| Conflicts | Vector clocks + client merge | Last-write-wins | Losing a concurrent write is acceptable and simplicity wins |
| Storage engine | LSM tree | B-tree (InnoDB, BoltDB) | Read-heavy, few writes, need predictable read latency |
| Compaction | Leveled | Size-tiered | Write-heavy and reads are rare |
| Membership | Gossip | Central coordinator | Small cluster, simpler ops |
| Big values | Separate value log | Inline in SSTables | Values are small (under \~1 KB) |

**Numbers to quote**

- Replication: N = 3, W = 2, R = 2; tolerates 1 replica down
- Vnodes: 128–256 tokens per node
- Memtable flush: \~64 MB
- Disk fill target: \~60% (compaction + rebalance headroom)
- Tombstone grace: longer than the repair interval (e.g. 10 days)
- Phi-accrual threshold: \~8 (suspect the node)

**Likely follow-ups and one-line answers**

- *How do you go multi-region?* Async replication between regions, LOCAL\_QUORUM inside each, conflicts resolved by the same vector clocks or LWW.
- *How do you do backups?* SSTables are immutable, so snapshot by hard-linking them and ship to object storage; replay commit logs for point-in-time.
- *How do you implement TTL?* Store expiry with the value; reads hide expired values; compaction drops them as tombstones.
- *What do you monitor?* p99 per tenant and consistency level, hinted-handoff queue size, pending compactions, repair lag, disk fill.
- *How does a client find the right node?* Smart client caches the ring from gossip or the config store; on a stale ring, any node forwards the request.
- *What's the difference between strict and sloppy quorum?* Strict only counts the key's home replicas; sloppy counts stand-ins too, trading consistency for write availability.

**Real systems to name-drop:** Amazon Dynamo paper (2007), Apache Cassandra, Riak, DynamoDB, ScyllaDB; RocksDB / LevelDB for the LSM engine; etcd and TiKV for the Raft-based CP alternative.
