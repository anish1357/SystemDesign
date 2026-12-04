# HLD: Dynamic Product Pricing System (Interview Style)

Nov 14, 2026 · @Aniswar

> Format: how you'd walk through this in a 45–60 min system design round. Each section opens with what you'd say to the interviewer.

## 1. Problem statement

Design a system for an e-commerce marketplace (Amazon/Flipkart scale) that changes product prices automatically based on demand, inventory, competitor prices, time and business rules, and serves the current price to every product page, search result, cart and checkout with low latency.

## 2. Clarifying questions (ask these first)

- Who sets prices: fully algorithmic, or algorithm suggests and merchants/category managers approve? (Assume: algorithmic with guardrails, plus manual overrides.)
- How often can a price change? Seconds (airline/ride-hailing style) or minutes/hours (retail)? (Assume: near real-time for hot items, at most every 5 min per SKU; batch for long tail.)
- Is the price personalized per user, or the same for everyone in a region? (Assume: same per region/channel. Per-user pricing is out of scope for legal/fairness reasons; per-user coupons are a separate promotions system.)
- Must the price shown on the product page equal the price charged at checkout? (Yes, within a price-lock window.)
- Scale: number of SKUs, read QPS, regions?

## 3. Requirements

### Functional

1. Compute a price per (SKU, region, channel) from signals: demand (views, add-to-cart, sales velocity), inventory/stock level, competitor prices, time-of-day/seasonality, cost and margin.
2. Enforce business guardrails: min/max price, minimum margin, max % change per window, MAP (minimum advertised price), no price above MRP (India).
3. Serve the current price to PDP, search, cart, checkout with low latency.
4. Manual overrides and scheduled prices (sale events like Big Billion Day) take precedence over the algorithm.
5. Price lock: price seen at add-to-cart/checkout is honoured for N minutes.
6. Full audit history: what price, when, why (which rule/model version).
7. Experimentation: A/B test pricing strategies on a subset of SKUs.

### Non-functional

- Read path: p99 < 20 ms, 99.99% availability. Reads vastly dominate writes.
- Write/compute path: price update visible within \~seconds to a minute of being computed; eventual consistency acceptable on browse, strong correctness at checkout.
- Never show a wildly wrong price (₹1 iPhone bug). Safety > freshness.
- Auditable and reproducible for compliance.

### Out of scope

Coupons/promo engine internals, tax computation, per-user personalized pricing, the ML model training details (treat as a black box with an interface).

## 4. Back-of-the-envelope estimates

- SKUs: 100M SKUs × \~5 regions/channels ≈ 500M price entries.
- Price record \~200 bytes → 500M × 200 B ≈ 100 GB hot data. Fits in a sharded Redis cluster (with replicas \~300 GB RAM total).
- Read QPS: 50M DAU × \~100 price lookups/day (search pages render 20–50 prices) ≈ 5B/day ≈ 60K QPS avg, \~300K–500K QPS peak (sale events 10×).
- Price changes: hot set \~5M SKUs repriced every 5 min ≈ 17K updates/s; long tail repriced hourly/daily in batch ≈ small. Design for \~50K writes/s peak.
- Signal events (views, carts, orders): \~1M events/s at peak → Kafka.
- Audit history: 50K/s × 300 B × 86,400 ≈ \~1.3 TB/day → columnar/cold storage with TTL tiering.

Takeaway: read-heavy, cache-first serving path; a separate streaming compute path; the two connected via events.

## 5. High-level architecture

The key idea to say out loud: **separate the price computation path (write, slow, complex) from the price serving path (read, fast, dumb).** The serving path never computes; it only looks up a precomputed, validated price.

```
                     ┌──────────────────── SIGNAL INGESTION ────────────────────┐
Clickstream ──┐      │                                                         │
Orders ───────┼──►  Kafka (signals.*) ──► Stream Processor (Flink) ──► Feature Store (Redis/Cassandra)
Inventory ────┤      │                    windowed demand, velocity            │
Competitor ───┘      └─────────────────────────────────────────────────────────┘
 crawler                                        │
                                                ▼
                     ┌──────────────── PRICE COMPUTATION ───────────────┐
 Scheduler/Trigger ─►│ Pricing Engine workers                           │
 (event + periodic)  │  1. fetch features  2. strategy/ML model         │
                     │  3. Guardrail/Rule engine  4. anomaly check      │
                     └──────────────────────┬───────────────────────────┘
                                            │ PriceChanged event
                                            ▼
                     Price DB (source of truth, versioned) ──► Kafka (price.updates)
                                                                  │
                         ┌───────────────┬────────────────────────┼──────────────┐
                         ▼               ▼                        ▼              ▼
                  Price Cache        Search index            Audit store      Notifications
                  (Redis cluster)    updater (ES)            (S3/ClickHouse)  (price-drop alerts)
                         ▲
 Clients ──► API GW ──► Price Service (stateless, local L1 cache) ──► Cart/Checkout (price lock)
```

### Components

| Component | Responsibility |
| --- | --- |
| Signal ingestion (Kafka) | Collect clickstream, orders, inventory changes, competitor prices as events. |
| Stream processor (Flink) | Windowed aggregates per SKU: views/5 min, conversion rate, sales velocity, stock-out ETA. Writes to feature store. |
| Feature store | Latest features per SKU for the pricing engine (Redis for online, warehouse for training). |
| Competitor price service | Crawler/feeds, normalizes and matches competitor listings to our SKUs. |
| Pricing engine | Stateless workers. For a SKU: load features + config → run strategy → produce candidate price. |
| Rule/guardrail engine | Clamps candidate to floor/ceiling, margin, max-delta, MRP; applies overrides and scheduled sale prices. |
| Anomaly detector | Blocks suspicious changes (e.g. >30% drop, price below cost) → human approval queue. |
| Price DB | Source of truth, versioned price records. |
| Price cache + Price Service | Low-latency reads for all consumers. |
| Price lock service | Issues a signed price quote at cart/checkout. |
| Audit/analytics | Immutable history for compliance, debugging, model training. |
| Admin console | Category managers set rules, overrides, experiments, approve flagged changes. |

## 6. Price computation flow (deep dive #1)

### When do we reprice? Hybrid triggers

- **Event-driven** for hot SKUs: a demand spike, stock dropping below threshold, or competitor price change emits a `RepriceRequested(sku)` event.
- **Periodic** sweep for the long tail: scheduler enqueues SKUs in batches (hourly/daily) so every SKU is refreshed.
- **Debounce / coalesce**: many events for the same SKU within a window collapse into one reprice job (key Kafka by SKU; keep a `last_repriced_at` and skip if < 5 min). This avoids price thrash and wasted compute.

### Steps for one SKU

1. Load features (demand, inventory, competitor min price, cost, elasticity estimate).
2. Load pricing config for the SKU's category: strategy, experiment bucket.
3. Run strategy → candidate price. Strategies are pluggable (Strategy pattern):
   - Rule-based: e.g. `price = base × demandMultiplier × inventoryMultiplier`.
   - Competitor-matching: beat lowest competitor by 1% but stay above margin floor.
   - ML: model predicts demand at candidate prices; pick price that maximizes expected revenue/profit (elasticity curve).
4. Guardrails, in fixed precedence order:
   1. Manual override / scheduled sale price → wins outright (still validated against hard floors).
   2. Hard limits: ≥ cost × (1 + minMargin), ≤ MRP, ≥ MAP.
   3. Rate limit on change: |Δ| ≤ X% per hour, ≤ Y% per day.
   4. Rounding rules (₹499 not ₹503.17).
5. Anomaly check: if Δ exceeds a threshold or confidence is low → park in approval queue instead of publishing.
6. If new price == current price (after rounding), do nothing (avoid write amplification).
7. Write versioned record to Price DB, emit `PriceChanged` to Kafka (transactional outbox so DB and event never disagree).

### Example formula (good to write on the whiteboard)

```
demandFactor    = clamp(currentVelocity / baselineVelocity, 0.8, 1.3)
inventoryFactor = stock < safetyStock ? 1.10 : (daysOfCover > 60 ? 0.92 : 1.0)
candidate       = basePrice × demandFactor × inventoryFactor
candidate       = min(candidate, competitorMin × 0.99) if strategy == MATCH
final           = clamp(candidate, floor, ceiling) then limit Δ, then round
```

## 7. Price serving path (deep dive #2)

### API

```
GET  /v1/prices?skus=A,B,C&region=BLR&channel=app
  → [{sku, price, currency, mrp, priceVersion, validUntil}]

POST /v1/price-quotes            (cart/checkout)
  body: {userId, items:[{sku, qty}], region}
  → {quoteId, items:[{sku, price, priceVersion}], expiresAt, signature}

PUT  /v1/admin/overrides/{sku}   (category manager)
GET  /v1/prices/{sku}/history    (audit)
```

Batch reads matter: a search page needs 50 prices in one call (Redis MGET / pipelining).

### Caching layers

1. **Local L1 cache** in each Price Service pod (Caffeine, TTL 5–10 s, size-bounded) for ultra-hot SKUs. Absorbs hot-key load during sales.
2. **Redis cluster (L2)**, sharded by hash(sku, region), with replicas. This is effectively the read model; populated by consuming `price.updates`, not by read-through.
3. **Price DB** as fallback on cache miss (read-through, then populate).
4. CDN is *not* used for prices themselves (too dynamic, region-specific); product content can be CDN'd separately and price fetched client-side.

### Freshness / invalidation

- Writes push to Redis via the `price.updates` consumer (write-behind from the event stream). Use `priceVersion` and only overwrite if incoming version > stored version (handles out-of-order events).
- L1 TTL bounds staleness to a few seconds; for a critical change (e.g. error correction) broadcast an invalidation over pub/sub.

## 8. Consistency: browse vs checkout (deep dive #3)

This is the question interviewers push on most.

- **Browse (PDP/search):** eventual consistency is fine. A few seconds stale is acceptable.
- **Cart/checkout:** must be correct and honoured. On add-to-cart or checkout start, the Price Lock Service reads the price **from the source of truth (or cache with version check)** and issues a **signed quote** (`quoteId, sku, price, version, expiresAt`, HMAC-signed).
- Order service accepts the quoted price if the signature is valid and not expired. If expired, re-quote; if price went up, show the user a "price changed" notice before payment.
- Quote stored in Redis with TTL (e.g. 15–30 min) so it's verifiable and cheap.

This decouples a fast-moving price from a user mid-checkout and avoids charging a different amount than displayed.

## 9. Data model

### Price DB (source of truth)

Choice: a sharded relational DB (Postgres/MySQL with Vitess) or a wide-column store (Cassandra/DynamoDB). Access is by key (sku, region, channel); need versioning and conditional writes. **DynamoDB/Cassandra** fits the scale; Postgres works if sharded by SKU. I'd pick a key-value/wide-column store for the current price and send history to an append-only store.

```
current_price
  PK: (sku_id, region, channel)
  price, currency, mrp, cost_snapshot
  version (monotonic), source (ALGO|OVERRIDE|SCHEDULED)
  strategy_id, model_version, experiment_id
  effective_from, updated_at

price_history (append-only; ClickHouse / S3+Parquet)
  sku_id, region, channel, old_price, new_price, version,
  reason_codes[], features_snapshot, actor (system|user_id), ts

pricing_rule
  rule_id, scope (category|brand|sku), type (FLOOR|CEILING|MAX_DELTA|MARGIN),
  params (json), priority, active_from, active_to

price_override / scheduled_price
  sku_id, region, price, start_ts, end_ts, created_by, approved_by

price_quote (Redis, TTL)
  quote_id → {user_id, items[{sku, price, version}], expires_at, sig}
```

## 10. Scaling

- **Read path:** stateless Price Service behind LB, horizontally autoscaled; Redis sharded by SKU; L1 cache for hot keys; replicas for read fan-out. Pre-warm the cache before sale events.
- **Hot keys:** a flash-sale SKU gets millions of reads → L1 cache + Redis read replicas, or replicate hot keys with suffixes (`sku#1..#N`) and read a random copy.
- **Compute path:** Kafka partitioned by SKU ensures one worker processes a SKU at a time (no concurrent conflicting reprices, natural ordering). Scale workers with partition count.
- **Batch long tail:** Spark job writes candidate prices; goes through the same guardrail + publish pipeline so there's one way prices get published.
- **Multi-region:** prices are region-specific, so each region owns its writes; replicate read models per region; global Kafka mirror for analytics.

## 11. Reliability and safety

- **Price serving must not fail:** if Redis is down, fall back to DB; if DB is down, serve last-known price from L1 / stale cache (stale price beats no price). Circuit breakers around dependencies.
- **Pricing engine down:** prices simply stop changing; the last published price stays valid. Fail static, not fail open.
- **Bad price protection (most important):** hard floors/ceilings, max delta per window, anomaly detection with human approval, a global **kill switch** per category to freeze algorithmic pricing and revert to last-approved prices.
- **Idempotency:** reprice jobs and `PriceChanged` consumers are idempotent using `(sku, version)`.
- **Exactly-once-ish publishing:** transactional outbox from Price DB to Kafka; consumers dedupe on version.
- **Replays:** keep Kafka retention so the cache/search index can be rebuilt from events.

## 12. Observability

- Serving: p50/p99 latency, cache hit ratio (L1/L2), error rate, stale-read rate.
- Compute: reprice lag (signal → published), jobs/sec, guardrail clamp rate, anomaly-block rate, approval queue depth.
- Business: price change frequency per SKU, conversion and revenue per experiment bucket, margin health, # SKUs priced below cost (should be 0 → page on-call).
- Tracing with correlation id from signal → reprice → publish for debugging "why did this price change?"

## 13. Trade-offs to call out

| Decision | Chosen | Alternative | Why |
| --- | --- | --- | --- |
| Compute at read time vs precompute | Precompute | Compute per request | Reads are 100×+ writes; read path must be fast and safe. Cost: prices are seconds stale. |
| Event-driven vs batch repricing | Hybrid | Either alone | Events for hot items (freshness), batch for long tail (cost). |
| Push cache updates vs read-through TTL | Push via events + short L1 TTL | Pure TTL | Lower staleness and fewer DB hits; more moving parts. |
| Checkout price | Signed quote with TTL | Re-read live price | Guarantees displayed = charged; slight revenue loss if price rose. |
| Store | KV/wide-column + append-only history | Single RDBMS | Scale and key-based access; history is analytical. |
| Personalized pricing | Not done | Per-user price | Legal/fairness/trust risk; use coupons instead. |

## 14. Follow-up questions interviewers ask (with short answers)

- **How do you stop a competitor-matching price war / race to the bottom?** Margin floor, max delta per day, and detect oscillation (if two bots keep undercutting, freeze and alert).
- **Search results show price A, PDP shows price B?** Both read the same Price Service; search index stores price only for sorting/filtering and is refreshed from `price.updates`; final displayed price is always fetched live from Price Service.
- **How to A/B test pricing fairly?** Bucket by SKU (not user) so all users see the same price for a product; compare revenue/margin between SKU cohorts.
- **A wrong price went live for 10 minutes. What now?** Kill switch → revert to last approved version from history; honour or cancel affected orders per policy; audit trail shows the rule/model version responsible.
- **How do sale events (scheduled prices) work?** Scheduled price records with start/end; a scheduler publishes them at start time (pre-warm cache a few minutes early with `effective_from`), they override the algorithm, and revert at end.
- **Why Kafka partitioned by SKU?** Ordering per SKU and single-writer semantics without distributed locks.

## 15. 60-second summary (close with this)

Signals flow through Kafka into a Flink feature pipeline. A stateless pricing engine, triggered by events for hot SKUs and periodic sweeps for the long tail, computes a candidate price via pluggable strategies, clamps it with a guardrail engine, blocks anomalies for human review, and publishes a versioned price to the source-of-truth DB with an outbox event. That event updates a sharded Redis read model, the search index and the audit store. Clients read through a stateless Price Service with an in-process cache for sub-20 ms p99. Checkout uses signed, time-boxed price quotes so the charged price matches what the user saw. Safety rails (floors, max delta, anomaly approval, kill switch) matter more than freshness.
