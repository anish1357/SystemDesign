# Real-Time Leaderboard — Model HLD Interview

Nov 12, 2026 · @Aniswar

## How to use this doc

This is a model 45-minute HLD round at a strong-hire bar: the candidate drives, states numbers, and names the trade-off behind every choice. **I** = interviewer, **C** = candidate.

| Phase | Time | What the candidate must land |
| --- | --- | --- |
| Requirements | 0–5 min | Scoring model, the two views, freshness SLA, exact vs approximate rank as an explicit question |
| Estimates | 5–10 min | Peak write and read QPS, ranking memory, and what each number forces on the design |
| API + high-level design | 10–18 min | Endpoints, the boxes, source of truth, a diagram on the board |
| Deep dives | 18–40 min | Write path, exact rank, approximate rank, failures and season reset |
| Wrap-up | 40–45 min | Bottlenecks, extensions, what they would build first |

Read the candidate lines aloud once. The phrasing is the habit: **choice → why → trade-off**, every time.

## Phase 1 — Requirements

The candidate lands scope in five minutes and raises exact vs approximate rank before being asked.

**I:** Design a real-time leaderboard for a popular online multiplayer game.

**C:** I'll go requirements, estimates, API, high-level design, then deep dives on the write path, ranking, and failure modes. First, the scoring model: is a player's score their best single match, or cumulative across matches?

**I:** Cumulative within a season. Mostly increases, can drop slightly on a loss. Seasons reset monthly.

**C:** What views do players need? I'd assume a global top-N and my own rank with neighbours. Do we need friends or regional boards?

**I:** Global only. Top 100, and my rank with 5 players above and below.

**C:** Then functional scope is three things:

1. Ingest a score change when a match ends.
2. Return the global top 100.
3. Return my rank plus 5 above and 5 below.

Out of scope: friends boards, regional boards, anti-cheat detection beyond trusting the game server.

**C:** Non-functional. Is the score authoritative from the game server or the client?

**I:** What would you prefer?

**C:** The game server. A client-reported score is forgeable, so clients never write scores. My NFRs:

- **Durability:** no completed match is ever lost.
- **Freshness:** a player sees their new score and rank within 2 seconds.
- **Read latency:** p99 under 50 ms.
- **Availability:** reads favour availability; a slightly stale board beats an error page.

**C:** One question that changes the architecture: must rank be exact for everyone? Rank 38,402,117 versus 38,402,140 matters to nobody, and exact rank for 200M players constrains how we scale. If approximate is acceptable below some cutoff, I'd show exact rank for the top band and a percentile below it.

**I:** Good question. Design exact first, then show me what approximate buys.

> **Why this scores well:** the candidate stated an agenda, closed scope explicitly, put a number on "eventual consistency", and raised the exact-vs-approximate question before the interviewer did.

## Phase 2 — Estimates

Everything fits on one Redis node, and the candidate says so, because that decides the rest of the design.

**I:** Assume 200M season players, 50M DAU, 10 matches per player per day, 5 leaderboard views per player per day, and peak at 5× average.

**C:** Here are the numbers, and what each one forces:

| Quantity | Average | Peak (5×) | What it forces |
| --- | --- | --- | --- |
| Score updates | 500M/day ≈ 5.8K/s | ≈ 30K/s | Writes are the hot path, 2× reads. One Redis handles 100K+ simple ops/s. |
| Leaderboard reads | 250M/day ≈ 2.9K/s | ≈ 15K/s | Top 100 is the same answer for everyone, so cache it. Rank reads go to replicas. |
| Ranking memory | 200M × 16 B raw ≈ 3.2 GB | \~80–100 B/entry in a sorted set ≈ 16–20 GB | Fits one node, with room for a replica and a rebuild copy. |
| DB writes | 2 rows/update (ledger + totals) | ≈ 60K row writes/s | Needs a horizontally scaled store. The DB can shard freely because it never answers rank queries. |
| Ledger storage | 500M rows/day × \~50 B ≈ 25 GB/day | ≈ 750 GB/season | Partition by season, archive cold seasons. |

**C:** The key point: the ranking structure holds only `playerId → score`. Names and avatars live in the profile store and are fetched only for the 11 or 100 rows we display. If I put 1 KB of metadata per player in the ranking structure, I'd get 200 GB and wrongly conclude I need sharding.

**I:** So no sharding?

**C:** Not for the ranking structure at this scale. One primary plus replicas. I'll come back to when sharding becomes necessary, because it fights exact rank.

> **Why this scores well:** peak, not average, is the design number. Every row ends with a design consequence, not just arithmetic.

## Phase 3 — API and high-level design

The DB is the source of truth. Redis is a derived, rebuildable view fed by CDC. Clients only ever read.

**C:** Three endpoints. The write endpoint is internal and called only by game servers.

| Endpoint | Caller | Request / response | Notes |
| --- | --- | --- | --- |
| `POST /internal/match-results` | Game server | `{matchId, endedAt, results:[{playerId, delta}]}` → 202 | Idempotent per `(matchId, playerId)`. `endedAt` assigns the season. |
| `GET /v1/seasons/{seasonId}/top?limit=100` | Client | `[{rank, playerId, name, avatar, score}]` | Served from a 1s in-process cache. |
| `GET /v1/seasons/{seasonId}/players/{playerId}?window=5` | Client | `{me:{rank, score}, neighbours:[…11 rows]}` | Two Redis ops in one pipeline. |
|  |  |  |  |

**C:** Walking the diagram:

1. The game server posts results. The score service writes, in **one DB transaction**: a ledger row per player (unique on `matchId, playerId`) and an upsert to the player's season total with `version + 1`.
2. CDC streams the **totals** table into Kafka, keyed by `playerId`.
3. The rank consumer applies each change to the season's Redis sorted set, guarded by version.
4. Reads go to Redis replicas through the read API, which hydrates names from the profile cache.

**I:** Why not write Redis directly from the score service?

**C:** That's a dual write. If the DB commits and the Redis call fails, they diverge with no repair path. With CDC there's one write, and Redis is always catch-up-able from the log. The cost is CDC lag, typically sub-second, inside our 2s budget.

&#91;embedded content: leaderboard architecture · write path top and right, read path bottom\]

Every arrow into Redis passes through the DB first; that single path is what makes rebuilds and replays safe.

## Deep dive 1 — Write path

The write path is idempotent by value and order-safe by version.

**I:** Kafka is at-least-once. What happens on a duplicate?

**C:** Duplicates are handled at two layers:

- **At ingest:** a retried match result hits the unique constraint on `(matchId, playerId)` in the ledger. The transaction fails, the total isn't touched, and the service returns success. A retry is a no-op.
- **At apply:** CDC streams the **totals** row, not the delta. The consumer runs `ZADD season:2026-11 <total> <playerId>`. Setting an absolute value twice gives the same result, so duplicate deliveries are harmless. If I streamed deltas with `ZINCRBY`, I'd need a dedupe store in the consumer.

**I:** And ordering? A player goes 500 → 520 → 510.

**C:** Absolute values are idempotent but not order-safe. A replayed `520` after `510` would show a score the player doesn't have. I can't use `ZADD GT`, because scores legitimately go down. So:

1. Partition Kafka by `playerId`. One player's changes stay ordered on one partition.
2. Carry the totals row's `version` in every event.
3. Apply with a Lua script that compares versions atomically:

```lua
-- KEYS[1]=season zset, KEYS[2]=version hash; ARGV: playerId, composite, version
local cur = tonumber(redis.call('HGET', KEYS[2], ARGV[1]) or '-1')
if tonumber(ARGV[3]) <= cur then return 0 end
redis.call('ZADD', KEYS[1], ARGV[2], ARGV[1])
redis.call('HSET', KEYS[2], ARGV[1], ARGV[3])
return 1
```

**C:** Partitioning handles the normal case. The version check handles rebalances, offset rewinds, and rebuild replays.

**I:** Can the DB take 60K row writes per second?

**C:** Yes, if it's horizontally partitioned by `playerId`: Cassandra, DynamoDB, or sharded Postgres. Sharding is safe here because the DB never answers rank queries; every query is by player. Each match result writes one transaction per player, and players in one match may land on different shards. That's fine because each player's update stands alone.

**I:** What if the score service is slow during a spike?

**C:** Game servers can write match results to a Kafka topic first, and the score service consumes at its own pace. That trades a little latency for absorbing bursts. Idempotency on `(matchId, playerId)` makes the extra hop safe.

> **The sentence to say:** "Idempotent by value with absolute totals, order-safe by version with a Lua compare-and-set."

## Deep dive 2 — Exact rank

Exact rank for 200M players is one Redis sorted set. It stays that way until a single node can't hold it, and then exact rank gets expensive.

### Why a sorted set gives O(log N) rank

**I:** How does `ZREVRANK` find position 38 million without scanning?

**C:** A Redis sorted set is a skip list plus a hash map. Each skip-list link stores its **span**, the number of elements it jumps over. To find a rank, Redis walks down from the top level and sums spans along the way. That's about log₂(200M) ≈ 28 hops, sub-millisecond. The hash map gives O(1) score lookup by member.

### Serving the two views

- **Top 100:** `ZREVRANGE season:2026-11 0 99 WITHSCORES`, hydrated with names and cached in-process on each API node for 1s. Redis sees about one call per API node per second, so there's no hot key.
- **My rank ± 5:** pipeline `ZREVRANK key playerId` → r, then `ZREVRANGE key max(0, r−5) r+5 WITHSCORES`. Two O(log N) ops in one round trip. Edge cases: r < 5, and a player with no score yet returns "unranked".
- **Names:** one batched `MGET` on the profile cache for the 11 or 100 ids.

The two pipelined calls aren't atomic, so the window can shift by a row between them. Wrapping both in a Lua script fixes it if the product cares.

### Ties

**I:** 40,000 players are on exactly 1,000 points. Whoever got there first should rank higher.

**C:** Redis breaks ties by member bytes, which is arbitrary. I'll pack two sort keys into one double, which holds integers exactly up to 2⁵³:

```latex
\text{composite} = \text{score} \times 2^{22} + \left( 2^{22} - 1 - t \right)
```

Here t is seconds since season start, taken from the DB commit time of the totals row. A month is about 2.6M seconds, which fits in 22 bits. Earlier t gives a larger tail, so it sorts higher under `ZREVRANGE`. The score decodes as floor(composite / 2²²), and 31 bits remain for it, about 2.1B points. Millisecond precision would cost about 10 more bits of score range.

### When one node stops being enough

**I:** Say we grow to 2B players or 500K writes per second. Now what?

**C:** First, buy headroom without sharding:

- **Coalesce writes.** The consumer keeps only the latest total per player within a 100–200 ms window. A player can't finish two matches that fast, but a burst of replays can, so this mostly cuts rebuild and replay load.
- **Bigger box, more replicas.** Reads scale out on replicas. Memory is the real ceiling, roughly 100 B per player.

If that still isn't enough, every sharding scheme makes exact rank cost something. Redis Cluster can't help on its own, because one key lives on one slot.

| Option | How rank is computed | Top 100 | Main cost |
| --- | --- | --- | --- |
| Single sorted set (baseline) | `ZREVRANK`, O(log N) | `ZREVRANGE 0 99` | Bounded by one node's memory |
| Shard by `hash(playerId)` | Sum of `ZCOUNT key (score +inf` across all N shards, plus local position among ties | Merge each shard's top 100 | Every rank read fans out to N shards; p99 = slowest shard |
| Shard by score range | Count of players in all higher ranges (cached per shard) + local `ZREVRANK` | Top shard only | Hot top shard; players migrate between shards as scores cross boundaries; ranges need rebalancing |
| Exact top band + approximate tail | Sorted set for top K, histogram for the rest | Sorted set | Rank below K is a percentile, not exact (next section) |

**C:** The score-range option is the classic answer for exact rank at huge scale. The migration step is the hard part: removing from one shard and adding to another isn't atomic. The version guard keeps it eventually correct, but for a moment a player can appear in neither shard or in both. That's why I'd push the product toward the last row before building score-range sharding.

> **The sentence to say:** "Exact rank is cheap on one node and expensive across nodes. I'd shard only when memory forces me, and I'd ask whether the tail really needs to be exact first."

## Deep dive 3 — Approximate rank

A score histogram of about 10K counters replaces a 20 GB sorted set for the long tail. It scales writes horizontally, at the cost of rank error bounded by bucket size.

**I:** Product agrees the tail doesn't need exact rank. What do you build?

**C:** Rank is just "how many players have a higher score than me." I don't need every player in order to answer that, only the **distribution** of scores.

### The histogram

1. Split the score range into B buckets, say 10K. Store `count[b]` = players whose total falls in bucket b.
2. On each total change, CDC gives me the before and after values. Decrement the old bucket, increment the new one. If both land in the same bucket, do nothing.
3. Every second, a job computes `above[b]` = sum of counts in all buckets higher than b. That's 10K additions, trivial.
4. Rank for score s in bucket b, with linear interpolation inside the bucket:

```latex
\text{rank}(s) \approx \text{above}[b] + \frac{\text{hi}_b - s}{\text{hi}_b - \text{lo}_b} \times \text{count}[b] + 1
```

**I:** How wrong can it be?

**C:** The error is at most `count[b]`, the size of the player's own bucket, and interpolation usually does much better. Scores are skewed, so most players crowd the middle. With 200M players, a dense bucket might hold 200K. At rank 38M, ±100K is about 0.3%. To keep error even, I'd size buckets by **quantile, not width**: narrow where players crowd, wide where they're sparse. Bucket edges get recomputed from the distribution between seasons, or daily.

**I:** What does it cost to run?

**C:** Almost nothing, and it scales out:

- **Memory:** 10K counters, a few hundred KB, versus about 20 GB for the full sorted set.
- **Writes:** each consumer partition keeps its own local histogram. A merger sums them every second. Adding consumers adds write capacity linearly, so there's no single hot structure.
- **Hot buckets:** middle buckets take most increments. Per-partition histograms already spread that load.

**C:** If even "top 19%" is all the product shows, a mergeable quantile sketch (t-digest, KLL, DDSketch) is an alternative to fixed buckets. It gives bounded relative error and merges across shards the same way.

### The hybrid I'd actually ship

**C:** Keep exact rank where people care, approximate where they don't:

- **Exact band:** a sorted set holding only the top K players, say 100K. That's about 10 MB. A player enters when their total beats the band's minimum. `ZREMRANGEBYRANK` trims the set back to K every few seconds.
- **Everyone:** the histogram covers all 200M.
- **Read:** if the player is in the band, return exact rank and ±5 neighbours from the sorted set. Otherwise return "#38.4M" or "top 19%" from the histogram.

**I:** What about the ±5 neighbours in the tail?

**C:** The histogram can't name neighbours. Three choices, in order of cost:

1. Drop neighbours below the band and show the percentile with "N points to reach the next tier." That's what most games do.
2. Show players with **similar scores**, not exact neighbours: keep a small sample of player ids per bucket.
3. Keep a small sorted set per bucket to get exact local order. That's score-range sharding again, with exact rank back and its migration costs too.

| Approach | Memory | Write scaling | Rank accuracy | Tail neighbours | Complexity |
| --- | --- | --- | --- | --- | --- |
| Exact: one sorted set | \~20 GB | One node, \~100K+ ops/s | Exact | Exact | Low |
| Exact: score-range shards | \~20 GB spread | Horizontal, hot top shard | Exact | Exact | High: migration, rebalancing |
| Approximate: histogram | \~100s of KB | Horizontal, mergeable | ± bucket size | None | Low |
| Hybrid: top-K set + histogram | \~10 MB + histogram | Horizontal | Exact in band, approximate below | Exact in band, similar-score below | Medium |

> **The sentence to say:** "Rank is a count of players above me, so for the tail I store the distribution, not the order. Exact where players care, approximate where they don't."

## Deep dive 4 — Failures, rebuild, season reset

Redis can be lost entirely without losing a score, because it is a projection of the DB that can be rebuilt online in 10–30 minutes.

**I:** Walk me through what breaks.

**C:** Here's each failure, what players see, and how it recovers:

| Failure | What players see | Recovery |
| --- | --- | --- |
| Redis primary dies | Nothing; reads continue on replicas | Sentinel or managed failover promotes a replica in seconds. The consumer resumes from its Kafka offset; replayed events are harmless. |
| Redis fully lost or corrupted | Last top-100 snapshot, labelled "updating"; own score from DB, rank hidden | Rebuild online (below). |
| Consumer lag spike | Rank a few seconds stale | Alert on consumer lag vs the 2s SLO; scale consumers up to the partition count. |
| CDC connector down | Board freezes; scores keep committing | Connector resumes from its stored log position. Nothing is lost. |
| Score service or DB shard down | Affected matches retry | Game servers retry with the same `(matchId, playerId)`. Optional Kafka buffer in front absorbs the outage. |

### Online rebuild

**C:** Only when every Redis copy is gone or corrupt:

1. Create a new key `season:2026-11:v2`, or a fresh instance if memory is tight. Keep serving the old key if it's still usable.
2. Bulk-scan the totals table from a DB read replica in parallel `playerId` ranges. Write in pipelined batches through **the same version-CAS Lua script**.
3. Point the live consumer at the new key **at the same time**. Because both writers go through the version check, they commute: for each player, the higher version wins regardless of arrival order.
4. When the scan finishes, `RENAME` over the live key or flip the endpoint.

At 100K–300K CAS writes per second, 200M rows takes about 10–30 minutes. Writes are never paused.

### Season reset

**I:** It's midnight UTC on December 1. What happens?

**C:** Nothing is wiped, because the season is part of every key:

- **Boundary:** one global cutoff in UTC. The season is assigned from the game server's `endedAt`, the **event time**, never arrival time. A match ending at 23:59:59 that retries at 00:00:07 still counts for November.
- **Keys:** DB totals are keyed `(playerId, seasonId)`, and Redis has one set per season. The read API simply resolves "current" to `season:2026-12`.
- **Lockout and grace:** ranked queueing closes a few minutes before the cutoff, as most games do. Late November events are accepted for one hour after it.
- **Freeze and archive:** after the grace window, November is read-only. Final standings are written to the DB or blob storage for rewards and history, and the Redis key expires after a few days.

> **The sentence to say:** "Redis is a rebuildable projection. The version-guarded apply lets a bulk rebuild and the live stream run together without stopping writes."

## Wrap-up and scorecard

The candidate closes by naming the bottleneck, ranking extensions by cost, and saying what they'd build first.

**I:** Five minutes left. Where does this break first, and what would you add?

**C:** The first ceiling is **Redis memory** for exact rank, at around 1B+ players on one node. My answer there is the hybrid, not score-range sharding. Extensions, cheapest first:

1. **Friends leaderboard:** fetch friends' scores with `ZMSCORE` on the season set and sort a few hundred in the API. No new storage.
2. **Regional boards:** one more sorted set per region, fed by the same consumer. Memory grows with the number of boards each player sits on.
3. **Daily and weekly boards:** short-lived sets with TTLs, the same pattern as seasons.
4. **Live rank push:** a WebSocket service subscribes to rank changes for players currently viewing the board. Only worth building if the product needs it.

**C:** I'd build the single sorted set, CDC pipeline and read API first. The hybrid comes when memory or write growth demands it, because that's the change product has to sign off on.

### Interviewer scorecard

| Signal | What earned it | Rating |
| --- | --- | --- |
| Drove the round | Stated an agenda, moved between phases unprompted | Strong |
| Requirements | Asked about the scoring model; raised exact vs approximate early | Strong |
| Estimation | Used peak numbers; each one tied to a decision; sized only `id → score` | Strong |
| Core design | DB as source of truth, CDC over dual writes, server-authoritative scores | Strong |
| Depth | Version-CAS ordering, composite ties, histogram error bounds | Strong |
| Trade-offs | Compared four ranking options on cost, accuracy, and complexity | Strong |
| Operations | Failure table, online rebuild, event-time season boundary | Strong |

**Verdict: Strong Hire at senior level.** The difference from a mid-level pass is not more components. It's that every choice came with its reason and its cost, before the interviewer asked.

## Cheat sheet

Revise from this the night before.

| Topic | Remember |
| --- | --- |
| Numbers | 30K writes/s peak, 15K reads/s peak, \~20 GB for 200M players. One Redis node is enough. |
| Sizing trap | The ranking structure holds `id → score` only. Metadata goes in the profile cache. |
| Trust | The game server reports scores; clients never write them. |
| Source of truth | DB ledger + totals in one transaction. Redis is a derived view. |
| Propagation | CDC on the **totals** table → Kafka keyed by `playerId`. No dual writes. |
| Idempotency | Ingest: unique `(matchId, playerId)`. Apply: `ZADD` of the absolute total. |
| Ordering | Version-CAS in Lua. Never compare scores, because they can drop. |
| Top 100 | `ZREVRANGE 0 99`, 1s in-process cache on each API node. |
| Rank ± 5 | Pipelined `ZREVRANK` + `ZREVRANGE r−5 r+5` on a replica, plus a batched `MGET` for names. |
| Ties | composite = score × 2²² + (2²² − 1 − t), t from DB commit time. |
| Why not shard | Hash shards make every rank read a fan-out; score-range shards mean hot top shard and migrations. |
| Approximate rank | Histogram of \~10K quantile buckets; error ≤ bucket size; mergeable across partitions. |
| Hybrid | Exact sorted set for top K, histogram for everyone, percentile below K. |
| Rebuild | New key, bulk scan + live consumer through the same CAS, then `RENAME`. 10–30 min, no write pause. |
| Season reset | UTC cutoff, event time, season in every key, ranked lockout + 1h grace, then freeze and archive. |
