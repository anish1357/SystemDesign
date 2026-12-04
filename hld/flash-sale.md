# Flash Sale HLD — Interview Walkthrough

Nov 13, 2026 · @Aniswar

## How to use this doc

This is a 45-minute HLD round for a flash sale system, written as interviewer prompts and model candidate answers. The one idea to land: **the system exists to reject 99.98% of requests cheaply, and to never oversell the rest.**

Read each Interviewer line, answer out loud first, then compare with the Candidate answer.

| Phase | Minutes | What the interviewer is checking |
| --- | --- | --- |
| 1. Clarify requirements | 0–5 | Do you scope before drawing? |
| 2. Estimate capacity | 5–9 | Do numbers drive your choices? |
| 3. API design | 9–13 | Clean contracts, idempotency |
| 4. High-level design | 13–22 | A coherent funnel, not a box dump |
| 5. Data model | 22–26 | Source of truth vs. fast path |
| 6. Deep dives | 26–38 | Overselling, hot key, async, timeouts |
| 7. Curveballs | 38–43 | Failure handling under pressure |
| 8. Wrap-up | 43–45 | Trade-offs stated crisply |

## Phase 1 — Clarifying requirements (0–5 min)

**Interviewer:** Design a flash sale system for an e-commerce site.

**Candidate:** Before I design anything, a few questions to pin down scope:

1. How many items and how much stock? One SKU with 1,000 units, or many SKUs?
2. How many users do we expect at the start time?
3. Is there a per-user purchase limit?
4. Once a unit is reserved, how long does the user have to pay?
5. Is "no overselling" a hard requirement, or can we oversell slightly and cancel?
6. Does fairness matter, i.e. roughly first come, first served?
7. Single region or global?

**Interviewer:** Assume a few SKUs, 1,000 units each. About 5M users show up at 12:00. One unit per user. 10 minutes to pay. No overselling, ever. Fairness matters, bots are a real problem. Single region (India).

**Candidate:** Then I'll design for these requirements.

Functional:

- Sale opens at a fixed time T for a fixed stock per SKU
- A user can reserve at most 1 unit per sale
- A reserved unit is held for 10 minutes; unpaid holds go back to stock
- Users see their status: waiting, reserved, sold out, confirmed

Non-functional:

- **Correctness:** zero overselling (the top priority)
- **Scale:** survive a spike of roughly 100× normal traffic within seconds
- **Latency:** reserve or reject in under 200 ms at p99
- **Fairness:** first come, first served, bots filtered out
- **Isolation:** the rest of the site keeps working during the sale

Out of scope: catalog management, search, recommendations, shipping.

> **Why this scores:** you named the hard constraint (no overselling) and the shape of the traffic (a spike) before drawing a single box.

## Phase 2 — Capacity estimation (5–9 min)

**Interviewer:** What kind of load are we talking about?

**Candidate:** These are rough numbers, just to pick the right components.

| Quantity | Estimate | How |
| --- | --- | --- |
| Peak requests | \~500K/s | 5M users, most clicking within \~10 s of T |
| With retries and refreshes | \~1M/s | \~2× amplification |
| Successful reservations | 1,000 per SKU | the stock itself |
| Rejection rate | \~99.98% | 1,000 out of 5M |
| DB writes for orders | \~1K–10K total | only the winners |
| Order row size | \~1 KB | ids, status, timestamps |

**Candidate:** The takeaway: this is a read-and-reject problem, not a write problem. A single relational DB handles 1,000 order inserts easily. What it can't take is 500K/s of requests hitting one inventory row. So the design is a funnel that drops load by orders of magnitude at each layer, and only the \~1,000 winners ever reach the database.

> **Why this scores:** the numbers produce a design decision (keep the DB off the hot path), not just figures on a whiteboard.

## Phase 3 — API design (9–13 min)

**Interviewer:** What APIs does the client call?

**Candidate:** Four endpoints. The important one is reserve.

| Endpoint | Purpose | Notes |
| --- | --- | --- |
| `GET /sales/{saleId}` | Sale details, start time, server time | Served from the CDN; client uses server time to sync its countdown |
| `POST /sales/{saleId}/queue` | Join the waiting room | Returns a signed queue token and a position |
| `POST /sales/{saleId}/reserve` | Try to reserve a unit | Needs a valid admission token and an `Idempotency-Key` header |
| `GET /orders/{orderId}` | Poll order status | Or get a push over WebSocket/SSE |

Reserve responses:

- `202 Accepted` with `{orderId, status: RESERVED, expiresAt}`: a unit is held
- `409 Conflict` with `DUPLICATE`: this user already has one
- `410 Gone` with `SOLD_OUT`: cacheable for a few seconds at the edge
- `429 Too Many Requests` with `Retry-After`: rate limited

**Interviewer:** Why 202 and not 201?

**Candidate:** The unit is reserved, but the order row is written asynchronously. 202 says "accepted, poll for the final state" honestly. The client never has to wait on the database.

> **Why this scores:** idempotency on the write path, explicit sold-out semantics, and an async contract that matches the architecture.

## Phase 4 — High-level design (13–22 min)

**Interviewer:** Walk me through the architecture.

**Candidate:** I'll build it as a funnel. Each layer cuts traffic by about an order of magnitude, so the expensive parts only see what survives.

| Layer | Job | Traffic out |
| --- | --- | --- |
| Client | Button disabled until T (server-synced); one click; jittered retries | \~500K/s |
| CDN | Serves the static product page; no backend hit for browsing | — |
| Waiting room | Issues signed queue tokens; admits users in batches | \~5K/s |
| API gateway | Per-user and per-IP token buckets, bot checks, token validation | \~5K/s |
| Flash sale service + Redis | Atomic reserve in Redis; local "sold out" flag rejects in under 1 ms | \~1K succeed |
| Kafka → Order service → DB | Writes the winners at a pace the DB can take | \~1K writes |

&#91;embedded content: flash sale architecture · request funnel top to bottom\]

Traffic falls at each layer going down. Only the flash sale service touches stock, and an expired hold puts its unit back in Redis.

**Candidate:** The happy path, step by step:

1. **Before the sale:** load `stock:{saleId}` into Redis, push the page to the CDN, scale up pods, warm connection pools.
2. **At T:** the client joins the waiting room and gets a queue token.
3. **Admitted:** the client calls reserve with its token and an idempotency key.
4. **Reserve:** the flash sale service runs one Lua script in Redis. It checks for a duplicate buyer and checks stock, then decrements stock and records the buyer, all atomically.
5. **On success:** publish `OrderReserved` to Kafka and return 202 with the orderId.
6. **Order service:** consumes the event and inserts the order as `PENDING_PAYMENT` with `expires_at = now + 10 min`.
7. **Payment:** a successful callback moves the order to `CONFIRMED`. On expiry, the order moves to `EXPIRED` and the unit goes back into Redis stock.

**Interviewer:** Why not just let the service write to the database directly?

**Candidate:** The order write is the slowest step and the least urgent one. Kafka absorbs the burst, lets order creation lag a few seconds without hurting users, and keeps DB write load flat. The user already holds the unit once Redis says yes.

> **Why this scores:** a funnel with numbers at each layer reads as a design. A pile of boxes doesn't.

## Phase 5 — Data model (22–26 min)

**Interviewer:** Where does each piece of state live?

**Candidate:** Redis is the fast gate. The relational DB is the source of truth.

**Redis (per sale):**

| Key | Type | Purpose |
| --- | --- | --- |
| `stock:{saleId}` | integer | Units remaining |
| `buyers:{saleId}` | set | userIds that already reserved (dedup) |
| `soldout:{saleId}` | flag, short TTL | Lets the services reject fast |

**Orders DB (MySQL/Postgres):**

| Table | Key columns | Constraints |
| --- | --- | --- |
| `sales` | sale\_id, sku\_id, start\_at, end\_at, total\_stock, price | — |
| `orders` | order\_id, sale\_id, user\_id, status, expires\_at, idempotency\_key | UNIQUE (sale\_id, user\_id); UNIQUE (idempotency\_key) |
| `payments` | payment\_id, order\_id, status, gateway\_ref | UNIQUE (order\_id) |

Order status moves `PENDING_PAYMENT` → `CONFIRMED`, or `PENDING_PAYMENT` → `EXPIRED` / `CANCELLED`.

**Interviewer:** If Redis and the DB disagree, which one wins?

**Candidate:** The DB. Its unique constraint on (sale\_id, user\_id) is the last line of defense against duplicates. A reconciliation job checks `count(non-expired orders) ≤ total_stock` and that Redis stock matches. Any unit that leaked gets put back.

> **Why this scores:** you separated the fast path from the source of truth and named the invariant that keeps them honest.

## Phase 6 — Deep dives (26–38 min)

### 6.1 How do you guarantee no overselling?

**Interviewer:** Two requests read stock = 1 at the same moment. What stops both of them from succeeding?

**Candidate:** The check and the decrement happen in one atomic step. Redis runs Lua scripts single-threaded, so nothing can interleave:

```lua
-- KEYS[1]=stock:{saleId}  KEYS[2]=buyers:{saleId}  ARGV[1]=userId
if redis.call('SISMEMBER', KEYS[2], ARGV[1]) == 1 then return -2 end  -- DUPLICATE
local s = tonumber(redis.call('GET', KEYS[1]) or '0')
if s <= 0 then return -1 end                                          -- SOLD_OUT
redis.call('DECR', KEYS[1])
redis.call('SADD', KEYS[2], ARGV[1])
return s - 1                                                          -- RESERVED
```

**Interviewer:** Why not `UPDATE inventory SET stock = stock - 1 WHERE stock > 0` in the DB?

**Candidate:** It's correct, but every request locks the same row. At thousands of requests per second they all queue on that lock, latency explodes, and the connection pool drains. Redis does roughly 100K ops/s on one key, in memory, with no locks.

### 6.2 The single stock key is a hot key

**Interviewer:** One Redis key on one shard is taking all the traffic. Is that a problem?

**Candidate:** The waiting room already caps admissions at about 5K/s, well within one Redis node. If we needed more headroom, I'd split the stock: 10 keys of 100 units each, with users routed by `hash(userId) % 10`. When one bucket empties, the user falls through to a neighbour, and each service caches a per-bucket sold-out flag. On top of that, once a pod sees `SOLD_OUT` it sets a local flag and stops calling Redis at all.

### 6.3 Async order creation

**Interviewer:** What if the Kafka publish fails after the Redis decrement succeeds?

**Candidate:** Then the unit is gone from stock with no order behind it, a leak. Two fixes:

- **Outbox-style write:** have the Lua script also push the reservation onto a Redis stream. A relay moves it to Kafka with retries, so the decrement and the record of it are atomic.
- **Reconciler:** periodically diff `buyers:{saleId}` against the orders table and put orphaned units back.

Kafka is at-least-once, so the order consumer is idempotent through the UNIQUE (sale\_id, user\_id) constraint. A duplicate insert is simply ignored.

### 6.4 Payment timeout and stock release

**Interviewer:** A user reserves and never pays. Then what?

**Candidate:** The order carries `expires_at`. A delayed message (a Kafka delay topic, or a Redis sorted set scored by expiry) fires at 10 minutes. The handler does a conditional update: `UPDATE orders SET status='EXPIRED' WHERE id=? AND status='PENDING_PAYMENT'`. Only if that changes a row do we `INCR` Redis stock and clear the sold-out flag. The condition handles the race where a payment lands at 9:59: whichever update wins, the other becomes a no-op.

### 6.5 Idempotency end to end

| Hop | Protection |
| --- | --- |
| Client → reserve | `Idempotency-Key` header, cached with its response for 10 min |
| Reserve → Redis | `buyers` set rejects a second reservation by the same user |
| Kafka → Order service | UNIQUE (sale\_id, user\_id) |
| Payment callback | UNIQUE (order\_id) on payments; conditional status update |

> **Why this scores:** you went straight to the race condition, wrote the atomic primitive, and closed every gap between the systems involved.

## Phase 7 — Curveballs and failure modes (38–43 min)

**Interviewer:** The Redis primary dies 3 seconds into the sale. What happens?

**Candidate:** Replication is async, so the replica we promote may be missing the last few decrements. It would then believe there's more stock than there is, and we could oversell by a handful of units. Options, from cheapest to strongest:

1. Run `WAIT 1 50` after the Lua script so each reservation is on a replica before we return 202. That costs a few milliseconds per reserve.
2. Accept the risk and rely on the DB: the order service counts confirmed orders against `total_stock` and cancels any extras with an apology and a coupon.
3. For strict guarantees, put stock in a Raft-backed store (etcd, or Redis with a consensus layer) and accept higher latency.

I'd pick option 1 plus the DB check as a backstop.

**Interviewer:** Bots are grabbing all the stock.

**Candidate:** Make the waiting room the choke point. CAPTCHA or a proof-of-work challenge on entry, device fingerprinting, minimum account age, and a phone-verified account for high-value sales. Per-user and per-device token buckets at the gateway. Admission order comes from the queue position, so hammering the reserve endpoint buys nothing.

**Interviewer:** Stock sells out in 2 seconds, but 5M clients keep retrying.

**Candidate:** Return `410 SOLD_OUT` with `Cache-Control: max-age=5` so the CDN answers. Push a sold-out event over the WebSocket so clients stop. Clients use exponential backoff with jitter. The waiting room switches to a static "sold out" page.

**Interviewer:** How do you keep the rest of the site alive?

**Candidate:** Bulkheads. The flash sale service gets its own pods, its own Redis cluster, its own Kafka topic and its own DB connection pool. Normal checkout never shares a pool with it. A circuit breaker on the sale path fails fast instead of piling up threads.

**Interviewer:** Now make it multi-region.

**Candidate:** Two ways. Pin each sale to a home region and route every reserve there, which is simple and gives one stock counter. Or split the stock per region (say 600 India, 400 SEA) and rebalance leftovers near the end. I'd start with the home-region approach: a sale lasts minutes, and the extra cross-region latency is acceptable.

| Failure | Impact | Mitigation |
| --- | --- | --- |
| Redis failover | Possible small oversell | `WAIT` on replica + DB count check |
| Kafka publish fails | Stock leaks | Outbox via Redis stream + reconciler |
| Order consumer lag | Status shows "processing" | Fine: the unit is held; scale consumers |
| Payment gateway down | Holds expire unpaid | Extend `expires_at` during the outage |
| Retry storm | Load stays high after sell-out | Edge-cached 410, push notice, backoff |
| Bots | Unfair sale | Waiting-room challenge, fingerprinting, limits |

> **Why this scores:** each failure gets a cost-ranked set of options and a decision, not just a list of risks.

## Phase 8 — Wrap-up (43–45 min)

**Interviewer:** Summarize your design and its main trade-offs.

**Candidate:** A funnel: CDN, then waiting room, then gateway, cuts 500K/s down to about 5K/s. An atomic Lua reserve in Redis guarantees no overselling on the fast path. Kafka moves the roughly 1,000 winners into the orders DB asynchronously, and the DB's unique constraints are the source of truth. Unpaid holds expire after 10 minutes and go back to stock.

| Decision | Gain | Cost | When I'd change it |
| --- | --- | --- | --- |
| Redis for stock, not the DB | \~100K ops/s, no row locks | Failover can lose a few writes | Strict audit needs → Raft-backed store |
| Async orders via Kafka | DB load stays flat; fast 202 | Eventual status; outbox needed | Very low volume → synchronous insert |
| Waiting room | Fairness, load cap, bot defense | Users wait; one more component | Small sales → rate limiting alone |
| Single home region | One counter, simple | Higher latency for far users | Global sale → per-region stock split |

**Observability I'd ship on day one:** stock remaining, reservations/s, rejects by reason, waiting-room depth, Kafka consumer lag, payment conversion, and a Redis-vs-DB stock drift alert.

### What the interviewer is scoring

- [ ] Asked about stock, users, the per-user limit, the payment window and the oversell tolerance before designing
- [ ] Used the estimate to justify keeping the DB off the hot path
- [ ] Described a layered funnel with a traffic number at each layer
- [ ] Wrote the atomic check-and-decrement and explained why a DB row lock fails
- [ ] Covered idempotency at every hop
- [ ] Handled payment-timeout release, including the race with a late payment
- [ ] Gave a real answer for Redis failover, not "it's replicated"
- [ ] Named bulkheads so the sale can't take down the main site
- [ ] Stated trade-offs as gain / cost / when to change
