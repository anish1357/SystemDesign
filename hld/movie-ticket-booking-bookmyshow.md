# Movie Ticket Booking (BookMyShow) — HLD Model Answer

Nov 11, 2026 · @Aniswar

## How to use this doc

This is a senior-level model answer to the BookMyShow HLD question from the 11 Nov mock round: a full transcript with both roles, then the reference design in sections you can revise from. The biggest change from the live round is pacing: the box diagram and APIs are on the board by minute 20, and deep dives come after.

| Minute | Phase | What must be on the board |
| --- | --- | --- |
| 0–5 | Requirements | Functional list incl. hold + payment; NFRs per path |
| 5–8 | Estimates | Browse QPS, booking QPS, peak spike, storage |
| 8–12 | APIs | Search, seat map, hold, payment callback, ticket |
| 12–20 | High-level design | Services, stores, sharding key, booking flow |
| 20–35 | Deep dives | Hold atomicity, expiry, payment idempotency |
| 35–45 | Scale + failure | Waiting room, seat-map cache, partitions, reconciliation |

The candidate lines in the transcript are written to raise the hard problems *before* the interviewer asks, which is what separated Lean Hire from Hire in the live round.

## Model interview transcript

The candidate drives; the interviewer mostly probes. Notice how each hard problem is named by the candidate first.

**Interviewer:** Design a movie ticket booking system like BookMyShow, used across India.

**Candidate:** Let me scope it first. Core flows I'd cover: browse and search movies by city, language and genre; pick a show and see a live seat map; select seats, which places a short hold; pay; get a confirmed ticket. If payment fails or the hold expires, seats go back. Out of scope unless you want them: reviews, F&B add-ons, offers engine, theatre onboarding. Does that match what you want?

**Interviewer:** Yes. Numbers?

**Candidate:** I'll assume \~50M DAU browsing, \~5M bookings a day, \~10k theatres. The interesting part is the spike: a blockbuster opens at 10 AM and \~2M users arrive in minutes for a few hundred shows. Is that the kind of load you care about?

**Interviewer:** That's exactly it.

**Candidate:** Then the NFRs differ per path. Booking: strongly consistent, no seat sold twice, p99 under \~500 ms excluding the payment gateway. Browse: eventually consistent, a seat map a couple of seconds stale is fine because the hold write is the arbiter; p99 \~200 ms, cache-served, highly available. Under a partition the booking path picks consistency and rejects writes; browse picks availability. And 'never lose a booking' I'll define as: once we acknowledge a booking or take money, the outcome is durable and reconciled.

**Interviewer:** Quick estimates?

**Candidate:** Browse \~50M users × \~20 requests ≈ 1B/day ≈ 12k QPS average, \~50k peak. Bookings 5M/day ≈ 60/s average. The spike is what sizes the system: 2M users each polling the seat map is \~100k+ reads/s on a few hundred shows, and hold attempts can hit tens of thousands per second on the same rows. Storage is small: \~250k shows/day × 200 seats = 50M seat rows a day, a few GB. So this is a contention problem, not a data-volume problem.

**Interviewer:** APIs?

**Candidate:** Five matter. GET search with query params so it's CDN-cacheable; GET seat map per show; POST hold with an idempotency key, returning a hold id and expiry or 409; a payment-gateway webhook; GET booking. I'll write them out.

**Interviewer:** Go to the architecture.

**Candidate:** Gateway and a waiting-room service in front. Behind it: search service on Elasticsearch, catalog service for movies and theatres, inventory service owning show\_seats, booking service orchestrating hold → pay → confirm, payment service talking to the gateway, notification service consuming Kafka. Inventory is Postgres sharded by theatre\_id, so every seat of a show sits on one shard and a hold is a single-shard transaction. Seat maps are cached in Redis. All state changes leave via a transactional outbox, CDC into Kafka.

**Interviewer:** Two users click F7 at the same instant. Walk me through it.

**Candidate:** One conditional UPDATE over the seat rows, with the availability check on each row and the hold owner and expiry written in. If rows affected equals seats requested, commit; else roll back and return 409. The check is per row, so the loser re-evaluates after the winner's lock releases and matches zero rows. I'd also use NOWAIT or a short lock timeout so losers fail fast at peak instead of queuing on locks.

**Interviewer:** What releases a hold if the user walks away?

**Candidate:** Expiry is enforced lazily inside the same WHERE clause: an expired HELD row counts as available. So correctness never depends on a sweeper. I'd still run one to tidy rows and refresh the cache, but it's housekeeping.

**Interviewer:** Payment succeeds but the hold already expired and someone else took the seat.

**Candidate:** That's the case I was worried about. payment\_id is the idempotency key, with a unique constraint in a payments table. On the webhook I look it up first; if it has an outcome I return it, because gateways retry and a retry must not refund a successful booking. Otherwise, in one transaction: conditional confirm on the seats, payment row set to BOOKED or REFUND\_PENDING, and an outbox event for the ticket or the refund. If the seats are still free I honour the late payment. And since a webhook can also never arrive, a reconciliation job polls the gateway for unresolved holds.

**Interviewer:** Now 10 AM, 2M users, one blockbuster.

**Candidate:** Three layers. First, admission control: a virtual waiting room issues signed tokens per show, letting in roughly as many users as there are seats times a small factor; everyone else waits in a queue with a position. That bounds load on the hot shard. Second, seat-map reads never touch the primary: Redis per show with a 1–2 s refresh, pushed to clients over SSE, so the read storm hits cache. Third, the hold path stays tiny and fails fast, plus per-user rate limits and a max-seats-per-booking cap. If one show is still too hot, its rows can live on a dedicated shard.

**Interviewer:** What would you improve with more time?

**Candidate:** Multi-region with region-pinned writes per theatre, a fairness policy for the waiting room against bots, and observability: hold success rate, hold-to-booking conversion, refund rate and webhook lag as the alerting signals.

**Interviewer verdict:** Hire at senior. The candidate scoped, sized, drew and then raised every failure mode before being prompted.

## Requirements

Booking is strongly consistent and must never double-sell a seat; browse is eventually consistent and optimised for latency and availability.

**Functional**

1. Search movies by city, language, genre, format and theatre; list shows by date.
2. View a show's seat map with live-ish availability.
3. Select up to N seats (say 10), which places an all-or-nothing hold with a fixed expiry.
4. Pay for the hold; on success the seats become booked and a ticket is issued.
5. Hold releases on payment failure, user cancel or expiry.
6. Notify the user (SMS, email, push) with booking id and ticket.
7. View and cancel a booking (refund per policy).

**Non-functional**

| Concern | Booking path | Browse path |
| --- | --- | --- |
| Consistency | Strong, linearizable per seat | Eventual, seconds of staleness OK |
| Under partition (CAP) | Choose C: reject writes | Choose A: serve cached data |
| Normal case (PACELC) | Pay latency for consistency | Low latency over freshness |
| Latency target | p99 < 500 ms (excl. gateway) | p99 < 200 ms |
| Durability | Acknowledged booking or captured payment never lost | Rebuildable from source |
| Peak | \~2M users in minutes on one release | \~100k+ reads/s on hot shows |

**Out of scope:** reviews and ratings, food and beverage, offers and coupons engine, theatre onboarding, dynamic pricing.

## Back-of-the-envelope estimates

Average load is modest; the 10 AM release spike on a few hundred shows is what sizes the design, making this a contention problem rather than a data-volume problem.

| Quantity | Working | Result |
| --- | --- | --- |
| Browse requests | 50M DAU × \~20 requests/day | \~1B/day ≈ 12k QPS avg, \~60k QPS peak (5×) |
| Bookings | 5M/day ÷ 86,400 s | \~60/s avg, \~600/s busy evening |
| Spike seat-map reads | 2M users polling every \~10 s | \~200k reads/s on a few hundred shows |
| Spike hold attempts | 2M users, most try within the first minutes | tens of thousands/s on the same rows |
| Shows per day | 10k theatres × 5 screens × 5 shows | 250k shows/day |
| Seat rows | 250k shows × 200 seats × \~100 B | 50M rows ≈ 5 GB/day |
| Booking records | 5M × \~1 KB | \~5 GB/day, \~1.8 TB/year |

Takeaways to say out loud: browse needs a cache tier, not a bigger database; seat inventory fits comfortably on a few shards; the hot spot is one show's \~200 rows, so admission control matters more than raw throughput.

## API design

Reads are GETs so they cache at the CDN and Redis; every write carries an idempotency key; the booking path is hold → pay → confirm, never a single "book" call.

| Method + path | Purpose | Key inputs | Responses |
| --- | --- | --- | --- |
| GET /v1/movies?city&language&genre&format&date | Search movies | Query params, cursor | 200 list + next cursor |
| GET /v1/movies/{movieId}/shows?city&date&theatreId | Shows for a movie | Query params | 200 shows grouped by theatre |
| GET /v1/shows/{showId}/seats | Seat map | — | 200 seats + status + version |
| POST /v1/shows/{showId}/holds | Hold seats | seatIds\[\], Idempotency-Key, waiting-room token | 201 holdId + expiresAt; 409 seats taken; 429 not admitted |
| DELETE /v1/holds/{holdId} | User cancels before paying | — | 204 |
| POST /v1/holds/{holdId}/payments | Start payment | method | 201 gateway order/redirect |
| POST /v1/payments/webhook | Gateway callback | payment\_id, status, signature | 200 always once recorded |
| GET /v1/bookings/{bookingId} | Booking + ticket | — | 200 |
| POST /v1/bookings/{bookingId}/cancel | Cancel booking | Idempotency-Key | 202 refund initiated |

Example hold exchange:

```json
POST /v1/shows/sh_9812/holds
Idempotency-Key: 6f1c…
{ "seatIds": ["F7", "F8", "F9", "F10"] }

201 Created
{ "holdId": "h_51a2", "expiresAt": "2026-11-11T10:10:00Z", "amount": 1200 }
```

Design notes:

- The hold returns 409 with the conflicting seats so the UI can redraw them without a refetch.
- The webhook verifies the gateway signature and returns 200 as soon as the payment row is durably recorded; processing is idempotent on payment\_id.
- Search uses cursor pagination; offset pagination drifts as shows sell out.

## Data model

Inventory and bookings live in Postgres sharded by theatre\_id, so one show's seats, holds and bookings commit in a single-shard transaction; catalog and search data are read-mostly and replicated freely.

| Table | Key | Important columns | Store / shard |
| --- | --- | --- | --- |
| movie | movie\_id | title, languages, genres, duration, cert | Catalog DB + Elasticsearch |
| theatre | theatre\_id | city\_id, name, geo | Catalog DB + Elasticsearch |
| screen | screen\_id | theatre\_id, seat\_layout | Catalog DB |
| show | show\_id | theatre\_id, screen\_id, movie\_id, start\_time, prices | Inventory, shard = theatre\_id |
| show\_seats | (show\_id, seat\_id) | status AVAILABLE / HELD / BOOKED, hold\_id, held\_by, hold\_expires\_at, booking\_id, version | Inventory, shard = theatre\_id |
| hold | hold\_id | show\_id, user\_id, seat\_ids, amount, expires\_at, idempotency\_key (unique) | Inventory, shard = theatre\_id |
| payment | payment\_id (unique) | hold\_id, amount, status RECEIVED / BOOKED / REFUND\_PENDING / REFUNDED, gateway\_ref | Inventory, shard = theatre\_id |
| booking | booking\_id | hold\_id, user\_id, show\_id, seat\_ids, ticket\_code, status | Inventory, shard = theatre\_id |
| outbox | event\_id | aggregate\_id, type, payload, created\_at | Same shard as the write |

Schema for the hot table:

```sql
CREATE TABLE show_seats (
  show_id         BIGINT      NOT NULL,
  seat_id         VARCHAR(8)  NOT NULL,
  theatre_id      BIGINT      NOT NULL,   -- shard key
  status          VARCHAR(10) NOT NULL DEFAULT 'AVAILABLE',
  hold_id         UUID,
  held_by         BIGINT,
  hold_expires_at TIMESTAMPTZ,
  booking_id      UUID,
  price_paise     INT         NOT NULL,
  PRIMARY KEY (show_id, seat_id)
);
CREATE INDEX ON show_seats (hold_id);
CREATE INDEX ON show_seats (status, hold_expires_at) WHERE status = 'HELD';
```

Why theatre\_id and not show\_id as the shard key: shows of one theatre share screens and pricing rules, cancellations and admin ops touch them together, and it keeps a user's multi-show browsing of one theatre on one shard. Either keeps the hold single-shard; show\_id spreads a hot theatre more evenly and is a fair alternative to mention.

User lookups ("my bookings") need a secondary index by user\_id: a small user\_bookings table sharded by user\_id, populated from the outbox stream.

## High-level architecture

Writes go through the waiting room to one Postgres shard per theatre; reads are served by the CDN, Elasticsearch and Redis; every state change leaves through an outbox into Kafka.

&#91;embedded content: BookMyShow architecture · services, stores, event flow\]

Read it top down: users hit the CDN for cached search and the gateway for everything else; hot shows pass through the waiting room before the booking service will accept a hold. The inventory DB is the only place seat state is decided.

**Booking flow, end to end**

1. User gets a waiting-room token for the show (hot shows only).
2. Seat-map service returns the map from Redis.
3. Booking service runs the conditional hold UPDATE on the theatre's shard; 201 with holdId, or 409.
4. Payment service creates a gateway order; the user pays.
5. Gateway webhook → payment service records payment\_id, confirms seats, writes booking and outbox event in one transaction.
6. CDC publishes to Kafka; the notification service sends the ticket and the cache updater refreshes the seat map.
7. Reconciliation job (not drawn) polls the gateway for any payment whose webhook never arrived.

## Deep dives

Five problems carry the interview: atomic multi-seat hold, expiry, payment idempotency, the 10 AM spike, and the browse read storm. Sections 6 and 7 cover the flash-sale variant with Redis holds and which design to lead with.

### 1. Atomic, race-free multi-seat hold

Put the availability check on every row and compare rows affected with seats requested. Do not use a COUNT subquery: it is evaluated once, so two transactions can both pass it and the second overwrites the first.

```sql
BEGIN;
SET LOCAL lock_timeout = '100ms';
UPDATE show_seats
SET    status = 'HELD', hold_id = :holdId, held_by = :userId,
       hold_expires_at = now() + interval '8 minutes'
WHERE  show_id = :showId
  AND  seat_id = ANY(:sortedSeatIds)
  AND  (status = 'AVAILABLE'
        OR (status = 'HELD' AND hold_expires_at < now()));
-- rows_affected = cardinality(:sortedSeatIds) → INSERT hold row, COMMIT
-- otherwise → ROLLBACK, 409 with the conflicting seats
```

- Each row's condition is re-checked after its lock is acquired, so the loser matches fewer rows and rolls back.
- Sorted seat ids and a short lock timeout stop deadlocks and lock queues at peak.
- Alternatives worth naming: SELECT … FOR UPDATE NOWAIT then UPDATE (same guarantee, two round trips); optimistic version column (more retries under contention); Redis SETNX per seat as a fast pre-filter, with Postgres still the source of truth.

### 2. Hold expiry

Expiry is enforced at write and read time, not by a job. The hold query above treats an expired HELD row as available, and the seat-map read applies the same rule. A sweeper runs every \~30 s to flip expired rows to AVAILABLE and refresh the cache, but correctness never depends on it.

Confirmation is conditional for the same reason:

```sql
UPDATE show_seats SET status = 'BOOKED', booking_id = :bookingId
WHERE hold_id = :holdId AND status = 'HELD';
```

The hold can be confirmed slightly after expiry if nobody took the seats, which is exactly the late-payment case below.

### 3. Payment and idempotency

payment\_id is the idempotency key; the unique constraint on payment.payment\_id is what makes retries safe.

1. Webhook arrives → verify signature → INSERT payment ON CONFLICT DO NOTHING.
2. If the payment already has an outcome → return 200, do nothing else. A retried callback must never trigger a refund.
3. Otherwise, in one transaction on the show's shard: conditional confirm of the seats (held by this hold, or free again); set payment to BOOKED or REFUND\_PENDING; insert booking if booked; write the outbox event (TicketIssued or RefundRequested).
4. CDC (Debezium) streams the outbox to Kafka; notification and refund workers consume it, each idempotent on event\_id.
5. A reconciliation job polls the gateway every few minutes for holds that started payment but never resolved, and feeds them through step 3.

Partial availability (2 of 4 seats free) is treated as a failure: refund in full, never a partial booking.

### 4. Surviving the 10 AM spike

Admission control is the main lever; caching and fast failure handle the rest.

- **Virtual waiting room.** Users of a hot show join a queue (Redis sorted set by arrival). The waiting-room service admits batches at a rate tied to remaining seats and shard capacity, issuing short-lived signed tokens. The hold API rejects requests without a valid token (429).
- **Hot-shard isolation.** A known blockbuster's theatres can be moved to a dedicated shard before release.
- **Fail fast.** Short lock timeout, small transactions, per-user rate limits, max seats per booking.
- **Bot and fairness controls.** One token per user per show, CAPTCHA at queue entry, device fingerprinting.

### 5. Browse and the seat-map read storm

- Search and show listings: Elasticsearch fed from the catalog via CDC, responses cached at the CDN by query string for 30–60 s.
- Seat map: Redis hash per show, updated from the inventory outbox stream, with a 1–2 s staleness budget. Clients get updates via SSE or WebSocket instead of polling, which cuts reads by an order of magnitude.
- The primary is never on the read path; replicas serve cache rebuilds only.

### 6. Flash sale: Redis holds, Postgres as arbiter

For a blockbuster release, move holds to Redis so the database load is bounded by seat count, not by demand. Postgres still decides every booking.

**Why pure-DB holds struggle.** A hot show has \~200 seats but may get 50,000 hold attempts. Only \~200 can win; the losers still open transactions, take connections and contend on locked rows of one shard. The losers, not the winners, are what hurt latency.

**Layered design**

| Layer | Sees | Job |
| --- | --- | --- |
| Waiting room | \~2M users | Admits a few thousand per show per minute; the rest queue |
| Redis hold (Lua, TTL) | Admitted users only | Atomic multi-seat SET NX PX; losers get 409 in under 1 ms and never reach the DB |
| Postgres confirm | Only holders who paid | Conditional write + unique (show\_id, seat\_id); the final arbiter |

The DB now sees roughly one write per booking, a few hundred per hot show over several minutes. Redis absorbs the contention in memory (\~100k ops/s per node) and can be sharded by show.

**What Redis holds add, and how each is handled**

- Multi-seat atomicity: SET NX is per key, so a Lua script checks all seats and sets all with the TTL, or none.
- Expiry is automatic via TTL; no sweeper or expiry clause needed for holds.
- Redis replication is async: a failover can lose a hold and let a second user hold the same seat. Redlock narrows this but is not safe under process pauses and clock drift.
- A hold can expire mid-payment: the same late-payment case as before, resolved by the idempotent confirm and refund flow.
- Two stores: the seat map merges booked seats (Postgres, via the cache updater) with held seats (Redis); if they disagree, booked wins.

**How Postgres stays the source of truth**

Redis decides who gets to try to pay; Postgres decides who owns the seat. A hold is temporary and nothing irreversible happens on it. The only irreversible step is the booking insert:

```sql
INSERT INTO booked_seats (show_id, seat_id, booking_id)
VALUES (9812, 'F7', 'B-51');   -- unique (show_id, seat_id)
```

Failure walk-through:

1. User A holds F7 in Redis; the primary crashes before replicating, and the replica takes over without A's key.
2. User B now also gets a hold on F7: Redis has two holders.
3. Both pay; both webhooks attempt the insert.
4. Postgres accepts the first; the second hits the unique constraint, its payment goes to REFUND\_PENDING, and the refund flows through the outbox.

One booking, one refund, no double sale. A Redis error costs one user a refund, never a correctness bug. The confirm still runs in the same transaction as the payment row and the outbox event; only the hold moved. Optionally, the hold value carries a fencing token that the DB checks on confirm.

### 7. Which design to propose in the interview

Propose both, in sequence: the DB design as the baseline, then Redis as the scaling step.

1. **Baseline (minute 15–20):** conditional UPDATE in Postgres, sharded by theatre, lazy expiry. One store, one truth.
2. **Name the limit yourself:** a blockbuster sends tens of thousands of hold attempts to the same \~200 rows; the losers saturate the shard.
3. **Evolve:** add the waiting room and move holds to Redis with Lua + TTL; Postgres only sees confirms, bounded by seat count.

Leading with Redis invites "what if Redis loses the lock?" before a correct design is on the board; leading with the DB means that question is already answered. Exception: if the prompt is framed as a flash sale from the start, go straight to the layered design, stating in the same breath that the DB is the source of truth.

Lines to say:

- "DB for correctness, Redis for contention, waiting room for load."
- "Redis grants holds, Postgres grants bookings. A lost hold costs a refund, never a double sale."
- "DB load should be bounded by inventory, not by demand."

## Failure modes and trade-offs

Every failure resolves to one of two safe outcomes: the user is told to retry before money moves, or money that moved is reconciled into a booking or a refund.

| Failure | What happens | Mitigation |
| --- | --- | --- |
| Inventory shard primary down | Holds and confirms on that shard fail | Reject with 503 (choose C); automatic failover to a sync replica; browse keeps serving cache |
| Webhook retried | Duplicate processing risk | Unique payment\_id; existing outcome returned |
| Webhook never arrives | Money taken, hold unresolved | Reconciliation job polls the gateway |
| Service crashes after DB commit | Notification or refund not sent | Outbox in the same transaction; CDC replays it |
| Kafka consumer redelivers | Duplicate SMS or refund | Consumers idempotent on event\_id |
| Payment after hold expiry, seats taken | Paid but no seats | Payment set to REFUND\_PENDING; refund via outbox |
| Redis seat-map cache down | Read storm hits DB | Serve from replicas behind a rate limit; waiting room tightens admission |
| Sweeper falls behind | Expired holds still marked HELD | No impact on correctness: lazy expiry in the WHERE clause |
| Bots flood a release | Seats hoarded via holds | Waiting-room tokens, per-user limits, CAPTCHA |

Trade-offs to state explicitly:

- **Hold length.** Longer holds help slow payers but lock inventory at peak; 8–10 minutes is a product choice, shorter for hot shows.
- **Pessimistic vs optimistic.** The conditional UPDATE is effectively pessimistic per row; optimistic versioning causes retry storms under this contention.
- **Shard by theatre vs show.** Theatre keeps related ops together; show spreads one hot theatre better.
- **Freshness vs load.** A 1–2 s stale seat map means some users click seats that just went; the 409 path handles it cheaply.

## Interview cheat sheet

Say these lines unprompted; each one answers a probe before it is asked.

**Lines that score**

- "Booking is strongly consistent, browse is eventually consistent; the hold write is the arbiter."
- "CAP only applies under partition; in the normal case it's PACELC, and booking trades latency for consistency."
- "The hold is one conditional UPDATE, checked per row, committed only if rows affected equals seats requested."
- "Expiry is enforced at write and read time; the sweeper is only housekeeping."
- "payment\_id is the idempotency key, so a retried webhook can never refund a successful booking."
- "State changes leave through a transactional outbox and CDC, so nothing is acknowledged without being published."
- "A huge spike on one thing means admission control first, caching second, replicas last."

**Traps from the live round**

- [ ] COUNT subquery in the hold UPDATE: not race-free.
- [ ] Hold with no owner or expiry column.
- [ ] Reaper as the only expiry mechanism.
- [ ] "0 rows updated means refund": breaks on webhook retries.
- [ ] POST for search: kills cacheability.
- [ ] Booking endpoint keyed on movie instead of show; no hold endpoint.
- [ ] Answering the spike with sharding and replicas: sharding concentrates a hot show on one shard.
- [ ] Reaching APIs and architecture after minute 45.
