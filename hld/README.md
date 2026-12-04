# High-Level Design (HLD) Notes

Interview-style high-level designs, each written as a walk-through of a 45–60 minute system design round: requirements, estimates, APIs, data model, architecture, deep dives, failure modes and trade-offs.

| Design | Core ideas |
| --- | --- |
| [Distributed Task Scheduler](distributed-task-scheduler.md) | DB as source of truth, partitioned schedulers, outbox → Kafka, leases + fencing, retries/DLQ |
| [Delayed Email Notification Service](delayed-email-notification-service.md) | Sharded store, `SKIP LOCKED` pollers, status CAS for effectively-once send |
| [Idempotent Order-Create](idempotent-order-create.md) | Idempotency keys, unique-constraint claim, lease takeover, resume-not-restart |
| [Feature Flag Service](feature-flag-service.md) | Deterministic bucketing, in-SDK evaluation, CDC push + CDN pull, kill switch |
| [Configuration Validation Service](configuration-validation-service.md) | Dependency-graph cycle detection, write-skew CAS, immutable resolved snapshots |
| [ServiceNow-Style Ticketing System](servicenow-ticketing.md) | Tenant-sharded SQL, outbox fan-out, durable SLA timer table, Elasticsearch queues |
| [Dynamic Product Pricing](dynamic-pricing.md) | Separate compute vs serving paths, guardrails, signed price quotes at checkout |
| [Flash Sale](flash-sale.md) | Load-shedding funnel, waiting room, atomic Redis Lua reserve, async orders |
| [Movie Ticket Booking (BookMyShow)](movie-ticket-booking-bookmyshow.md) | Conditional seat holds, lazy expiry, payment idempotency, spike handling |
| [Real-Time Leaderboard](real-time-leaderboard.md) | Redis sorted sets, CDC from DB, version-guarded apply, approximate rank via histograms |
| [Distributed Key-Value Store](distributed-key-value-store.md) | Consistent hashing, tunable quorums, vector clocks, LSM storage engine |

> Architecture diagrams were interactive widgets in the source docs and appear here as text placeholders.
