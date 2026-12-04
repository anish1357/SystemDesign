# Idempotent Order-Create: HLD

Nov 1, 2026 · @Aniswar

## Problem and requirements

One checkout intent must produce exactly one order and at most one charge, however many times `POST /orders` arrives. Duplicates come from mobile network retries, double taps, and API gateway retries on timeout.

Creating an order reserves inventory at a partner pharmacy, then authorizes payment. Inventory and Payment are existing downstream services; the scope is the idempotency layer around order-create.

**Functional**

1. Retried or cloned requests for the same checkout create one order.
2. Payment is charged at most once per order.
3. If payment fails, the inventory reservation is released.
4. A retry gets back the same response the first attempt produced.
5. A user can legitimately place two separate orders with identical items.

**Non-functional**

- p99 latency under 500 ms for `POST /orders` on the happy path.
- Strong consistency on the key claim: two concurrent requests with the same key must never both proceed.
- Survives a pod crash at any step without a stuck order, a leaked reservation or a double charge.

**Downstream contracts**

| Service | Idempotent? | Contract |
| --- | --- | --- |
| Payment | Yes | Accepts `Idempotency-Key` header, Stripe-style; keys retained 24h |
| Inventory | No | `reserve(items)` returns `reservationId`; calling twice reserves twice. `release(reservationId)` is safe to repeat |

**Out of scope:** notifications, inventory oversell prevention (Inventory owns it), pricing, fulfilment.

## Capacity estimates

Load is small; correctness under concurrency is the hard part, not throughput.

| Quantity | Estimate | Working |
| --- | --- | --- |
| Orders per day | 500K | Given |
| Average QPS | \~6 | 500K / 86,400 s |
| Peak QPS (unique checkouts) | \~60 | Given: refill reminders and promo pushes, \~10x average |
| Peak request QPS incl. duplicates | \~300 | Up to 5 requests per checkout on bad networks |
| Idempotency rows live at once | \~500K | 24h TTL x 500K/day |
| Row size | \~2 KB | Mostly the stored `response_body` |
| Idempotency table size | \~1 GB | 500K x 2 KB; fits in one Postgres/MySQL primary |

A single relational primary handles \~300 inserts/s comfortably, so no sharding or cache is needed for the key store at this scale.

## Architecture

The idempotency layer is an interceptor inside the Order Service, backed by a key table in the same database as orders.

&#91;embedded content: idempotent order-create · request path, downstreams, recovery\]

Requests flow down the left; the interceptor either claims the key and hands off to the orchestrator, or answers the duplicate from the stored row. The sweeper is the safety net for checkouts no client retries.

| Component | Responsibility |
| --- | --- |
| Mobile app | Creates or receives the key per checkout intent; reuses it on every retry |
| API gateway | Auth, rate limiting; may retry on timeout, which is safe because the key travels with the request |
| Idempotency interceptor | Spring filter on write endpoints: hash body, claim key, branch on duplicates |
| Order orchestrator | Reserve, pay, complete or compensate; every write fenced by `attempt` |
| Orders DB | `idempotency_keys` and `orders` in one Postgres/MySQL primary with a replica |
| Sweeper | Recovers expired `IN_PROGRESS` rows; purges keys past 24h |

## Idempotency key design

A key represents one **checkout intent**, not one HTTP request. It is reused on every retry until the client gets a definitive answer.

**Where the key comes from** (preferred first)

1. **Server-issued checkout ID.** The app calls `POST /checkout-sessions` on entering checkout and gets a `checkout_id` bound to a cart snapshot. That ID is the idempotency key. The server owns what one intent means, and it works across devices and reinstalls.
2. **Client UUID persisted with the cart.** Generated on the first tap of Place order, saved to disk next to the cart version, read back on every retry, including after an app restart.
3. **Deterministic hash** of `user_id + cart_id + cart_version`. Only safe if each cart is closed after it becomes an order, otherwise a legitimate repeat order gets swallowed.

**Client rules**

| Situation | Key |
| --- | --- |
| Timeout, network drop, 5xx, 409, app restart, double tap | Reuse |
| 2xx received | Done; clear pending key |
| Non-retryable 4xx (declined, out of stock) | Clear; a new attempt gets a new key |
| Cart edited | New key |
| Pending key older than \~23h | Drop it; server TTL is 24h |

**Server rules**

- Scope the key to the user: uniqueness is on `(user_id, idempotency_key)`. One user can never collide with or probe another's keys.
- Store a `request_hash` (SHA-256 of the canonical body). Same key with a different hash is a client bug and gets `422`.
- Keys expire after 24h, matching the Payment Service's key retention.

The classic failure this prevents: the order succeeds, the gateway times out and returns `503`, and a client that mints a new key on retry creates a second order and a second charge.

## Data model

A separate `idempotency_keys` table lives in the **same database as `orders`**, so claiming a key and creating the order, and later completing both, are single local transactions.

```sql
CREATE TABLE idempotency_keys (
  user_id           BIGINT       NOT NULL,
  idempotency_key   UUID         NOT NULL,
  request_hash      CHAR(64)     NOT NULL,  -- SHA-256 of canonical body
  status            VARCHAR(16)  NOT NULL,  -- IN_PROGRESS | COMPLETED | FAILED
  order_id          UUID         NOT NULL,  -- minted at claim time
  reservation_id    VARCHAR(64),            -- step progress for recovery
  payment_status    VARCHAR(16),            -- NULL | AUTHORIZED | DECLINED
  attempt           INT          NOT NULL DEFAULT 1,  -- fencing token
  lease_expires_at  TIMESTAMP    NOT NULL,
  response_code     INT,
  response_body     JSONB,
  created_at        TIMESTAMP    NOT NULL,
  expires_at        TIMESTAMP    NOT NULL,  -- created_at + 24h
  PRIMARY KEY (user_id, idempotency_key)
);
CREATE INDEX idx_idem_sweep ON idempotency_keys (status, lease_expires_at);
CREATE INDEX idx_idem_expiry ON idempotency_keys (expires_at);

CREATE TABLE orders (
  order_id    UUID PRIMARY KEY,
  user_id     BIGINT      NOT NULL,
  status      VARCHAR(16) NOT NULL,  -- PENDING | CONFIRMED | FAILED
  items       JSONB       NOT NULL,
  created_at  TIMESTAMP   NOT NULL
);
```

**Why a separate table rather than a column on `orders`:** keys live 24h while orders live for years; the replay data (`request_hash`, `response_body`, lease, attempt) is retry machinery, not order data; a request rejected before any order exists still needs a stored result; one table and one Spring interceptor serve every write endpoint; and the table can be partitioned by `user_id` even if `orders` is later sharded by `order_id`. At 60 QPS with one endpoint, a unique key column on `orders` is a defensible simpler alternative.

## Request flow

The happy path is one claim transaction, two downstream calls with progress saved after each, and one completion transaction.

1. **Validate** the body and compute `request_hash`.
2. **Claim (one transaction):** insert the key row and the order row together.

   ```sql
   BEGIN;
   INSERT INTO idempotency_keys (user_id, idempotency_key, request_hash, status,
     order_id, attempt, lease_expires_at, created_at, expires_at)
   VALUES (:uid, :key, :hash, 'IN_PROGRESS', :newOrderId, 1,
     now() + interval '30 seconds', now(), now() + interval '24 hours');
   INSERT INTO orders (order_id, user_id, status, items, created_at)
   VALUES (:newOrderId, :uid, 'PENDING', :items, now());
   COMMIT;
   ```

   A duplicate-key error on the first insert means another request owns this key: go to Duplicate handling.
3. **Reserve inventory** with `reserve(items, ref = order_id)`, then save progress with a fenced update:

   ```sql
   UPDATE idempotency_keys SET reservation_id = :rid
   WHERE user_id = :uid AND idempotency_key = :key AND attempt = :myAttempt;
   ```
4. **Authorize payment** with header `Idempotency-Key: pay-{order_id}`, then save `payment_status` the same fenced way.
5. **Complete (one transaction):** order to `CONFIRMED`; key to `COMPLETED` with `response_code = 201` and the response body. Return `201 Created`.
6. **Payment declined:** `release(reservation_id)` (safe to repeat), order to `FAILED`, key to `FAILED` with a stored `402`. Return `402`.
7. **Out of stock at reserve:** order to `FAILED`, key to `FAILED` with a stored `409 OUT_OF_STOCK`.

Every write after the claim carries `AND attempt = :myAttempt`. If it updates zero rows, this worker lost ownership to a takeover and must stop.

Latency budget: two small DB transactions (\~10 ms) plus Inventory and Payment calls, comfortably inside 500 ms p99 if each downstream has a \~150 ms timeout.

## Duplicate handling

The unique constraint on `(user_id, idempotency_key)` decides the winner atomically at any isolation level; the loser reads the row and branches on it.

Why not check-then-insert or optimistic locking: under Read Committed both requests can `SELECT` and see no row, then both insert. A version column only works for rows that already exist. The insert itself must be the check.

| Row found | Condition | Response to the duplicate |
| --- | --- | --- |
| Any | `request_hash` differs | `422 Unprocessable Entity`, key reused for a different request |
| `COMPLETED` | Hash matches | Replay stored `response_code` and `response_body` exactly |
| `FAILED` | Hash matches | Replay stored error (`402`, `409 OUT_OF_STOCK`); retry needs a new key |
| `IN_PROGRESS` | Lease valid | Poll the row up to \~300 ms; if still running, `409 Conflict` + `Retry-After: 1` |
| `IN_PROGRESS` | Lease expired | Take over the key and resume (Failure handling) |

**Status transitions:** `IN_PROGRESS` goes to `COMPLETED` or `FAILED`. Both end states are final; only `IN_PROGRESS` can be taken over.

**In-flight duplicates, options considered**

| Option | Trade-off |
| --- | --- |
| `409` + `Retry-After` (Stripe's approach) | Simple, non-blocking; client owns the retry loop |
| Bounded wait, then `409` (chosen) | Better UX for double taps; holds a thread up to \~300 ms |
| `202 Accepted` + `GET /orders/{id}` | Cleanest for slow flows; changes the API contract |

Only deterministic outcomes are stored as `FAILED`. A transient internal error leaves the row `IN_PROGRESS`, so it becomes claimable once its lease expires.

## Failure handling

A crash at any step is recovered by a lease takeover that **resumes** from saved progress, never restarts, plus a sweeper for checkouts nobody retries.

**Lease and takeover.** The claimant holds a 30 s lease, longer than the worst-case processing time. A retry that finds `IN_PROGRESS` with an expired lease takes over with a compare-and-set on the existing row:

```sql
UPDATE idempotency_keys
SET attempt = attempt + 1,
    lease_expires_at = now() + interval '30 seconds'
WHERE user_id = :uid AND idempotency_key = :key
  AND status = 'IN_PROGRESS' AND lease_expires_at < now();
-- 1 row updated: you own it now. 0 rows: someone else does.
```

**Fencing.** A pod that only paused (long GC, network blip) may wake up after losing its lease. Every later write carries `AND attempt = :myAttempt`, so its writes match zero rows and it stops.

**Resume by step**

| Crash point | State found | Recovery |
| --- | --- | --- |
| After claim, before reserve | No `reservation_id` | Call reserve (see Inventory below for the leak risk) |
| After reserve returned, before saving id | No `reservation_id`, stock held | Reservation leaks unless Inventory dedupes on `ref` or holds expire |
| After reserve, before payment | `reservation_id` set | Authorize with `pay-{order_id}` |
| During or after payment, before save | `payment_status` NULL | Re-call payment with the same key; Payment returns the original result, never a second charge |
| After payment saved | `AUTHORIZED` | Run the completion transaction |

**The non-idempotent Inventory call** is the hardest gap. Fixes in order of preference:

1. Inventory accepts a client reference, `reserve(items, ref = order_id)`, and dedupes on it. This is the real fix; ask the owning team.
2. Reservations auto-expire (e.g. 10 min) unless confirmed with the `order_id`.
3. A reconciler releases reservations that have no matching `CONFIRMED` order.

**Payment is safe by construction.** `order_id` is fixed at claim time, so the payment key `pay-{order_id}` is the same across every retry and takeover.

**Sweeper for abandoned checkouts.** A job runs every minute over `IN_PROGRESS` rows whose lease expired more than 2 min ago. It takes the lease the same way, checks payment status by key, then completes the order or compensates: release the reservation, mark the order and key `FAILED`. It also deletes rows past `expires_at` in batches.

## API contract

`Idempotency-Key` is a required header on `POST /orders`; a request without it gets `400`.

```http
POST /orders
Idempotency-Key: 6f1c2e9a-4b7d-4f0e-9a3c-1d2e3f4a5b6c
Authorization: Bearer <token>
Content-Type: application/json

{ "cart_id": "c_123", "items": [{"sku": "rx_881", "qty": 1}], "address_id": "a_9", "payment_method_id": "pm_4" }
```

| Status | Meaning | Client action |
| --- | --- | --- |
| `201 Created` | Order placed (first time or replayed) | Done; clear key |
| `400 Bad Request` | Missing or malformed key | Fix the client |
| `402 Payment Required` | Card declined (stored, replayed) | New key for a new attempt |
| `409 Conflict` + `Retry-After` | Same key still in progress | Retry with the same key |
| `409 OUT_OF_STOCK` | Inventory unavailable (stored, replayed) | New key after cart changes |
| `422 Unprocessable Entity` | Key reused with a different body | Client bug; new key |
| `5xx` / timeout | Outcome unknown | Retry with the same key, with backoff |

Replayed responses add header `Idempotent-Replayed: true` so clients and logs can tell them apart.

## Key decisions and trade-offs

| Decision | Chosen | Alternative | Why |
| --- | --- | --- | --- |
| Key store | Postgres/MySQL, same DB as `orders` | Redis `SET NX` | Claim and order commit atomically; durable. Redis adds a second store that can disagree with the orders DB after a crash |
| Claim mechanism | Unique constraint on insert | Read-then-insert, optimistic version | Only the insert is atomic for a row that doesn't exist yet |
| Key placement | Separate table | Column on `orders` | Different TTL, stores replay data, reusable across endpoints; the column is fine at this scale |
| Key origin | Server-issued checkout ID | Client UUID | Server defines the intent; works across devices. Client UUID is the fallback |
| In-flight duplicate | Bounded wait, then `409` | Pure `409`, or `202` async | Smooths double taps without changing the contract |
| Crash recovery | Lease + fencing + resume | Delete row on failure | Deleting risks a second charge if payment already went through |
| Orchestration | Synchronous in the request | Saga over Kafka | 60 QPS and a 500 ms budget fit sync; a saga adds latency and moving parts. Revisit if fulfilment steps grow |
| Key TTL | 24h | Longer | Matches Payment's key retention; client drops pending keys before 24h |

**Where Redis could still help:** as a fast-path cache of `COMPLETED` responses for very hot replays. The database stays the source of truth for the claim.

## Observability

The metrics that prove the layer works are duplicate rate, stuck keys, and any double charge.

| Signal | Type | Alert when |
| --- | --- | --- |
| Replay rate (`Idempotent-Replayed: true` / all) | Metric | Sudden jump: client or gateway retry storm |
| `409` in-progress rate | Metric | Sustained rise: slow downstream or stuck leases |
| `422` hash-mismatch count | Metric | Any spike: a client release reusing keys |
| `IN_PROGRESS` rows older than 5 min | Gauge | Greater than 0 after a sweeper run |
| Takeovers per minute | Metric | Rising: pods crashing or leases too short |
| Leaked reservations found by reconciler | Metric | Greater than 0 |
| Orders per user with same `cart_id` in 10 min | Daily audit | Any: possible double order slipped through |
| Claim insert and downstream latency p99 | Histogram | Over 500 ms end to end |

Log every request with `user_id`, `idempotency_key`, `order_id` and `attempt`, and trace across Order, Inventory and Payment with the same `order_id`.

## Interview cheat sheet

Lead with the four ideas that decide this round: the key is an intent, the insert is the claim, the lease handles crashes, and recovery resumes rather than restarts.

**45-minute plan**

1. **0 to 5 min: clarify.** Who generates the key, what counts as the same request, can a user repeat an identical order, scale, latency budget, downstream idempotency guarantees.
2. **5 to 8 min: estimate.** \~60 QPS peak, up to 5x duplicates, \~1 GB of keys: one DB primary is enough.
3. **8 to 15 min: key semantics.** Intent-scoped key, reuse until definitive, scoped to user, request hash, 24h TTL.
4. **15 to 25 min: claim and replay.** Schema, unique constraint, the duplicate branch table.
5. **25 to 38 min: failures.** In-flight `409`, lease takeover, fencing, resume table, non-idempotent Inventory, sweeper.
6. **38 to 45 min: trade-offs and metrics.**

**Lines worth saying out loud**

- "The key identifies a checkout intent, not an HTTP request. The client reuses it until it gets a definitive answer, because it can't tell a lost response from a lost request."
- "A unique constraint on `(user_id, key)` makes the insert itself the check. Read-then-insert races, and a version column needs a row that already exists."
- "Claim and order creation commit in one local transaction, which is why the key table lives in the orders database rather than Redis."
- "A crashed attempt might have charged the card, so takeover resumes from saved progress. Payment is keyed by `order_id`, minted at claim time."
- "Inventory isn't idempotent, so I'd ask for a reference-based reserve; failing that, expiring holds plus a reconciler."

**Traps from the mock**

- [ ] Never mint a new key on `503` or timeout
- [ ] Never "reject" a duplicate with an error when the first attempt succeeded; replay its result
- [ ] Answer the in-progress case explicitly
- [ ] Don't claim CAS or versioning for the first insert
- [ ] When unsure, give a partial answer aloud instead of moving on
