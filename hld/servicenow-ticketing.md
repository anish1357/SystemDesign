# ServiceNow-Style Ticketing System — Interview HLD

Nov 14, 2026 · @Aniswar

A model answer for the round, in the order you would present it: synchronous ticket writes with an outbox, Kafka fan-out to idempotent consumers, a polled timer table for SLAs, and Elasticsearch for queues and search.

## 1. Requirements (5 min)

**Open with:** "Let me propose the scope and you tell me what to add or cut."

**Functional (core)**

1. Requesters create tickets: title, description, category, priority P1–P4, optional attachments. They get a ticket number back immediately.
2. Lifecycle: New → Assigned → In Progress → On Hold → Resolved → Closed. Requester can reopen within 7 days of resolution.
3. Routing: category maps to an assignment group. Within the group, auto-assign (configurable strategy) or agents pick from the queue.
4. Comments: public (requester sees) and internal work notes (agents only).
5. SLAs per priority: response and resolution deadlines. Clock pauses while On Hold. Warn at 80%, escalate at breach.
6. Notifications on create, assignment, comment, status change, SLA warning.
7. Views: my tickets, my queue, group queue with filters (status, priority, SLA state), keyword search.
8. Full audit history of every field change.

**Non-functional**

| Property | Target |
| --- | --- |
| Availability | 99.95% for create, view, update |
| Latency (p99) | < 200 ms for create, update, fetch; < 500 ms for queues and search |
| Consistency | Strong for a ticket's own state and ownership; search and dashboards may lag a few seconds |
| SLA firing | Within \~1 min of threshold, never missed, never doubled |
| Durability | No ticket or audit record lost |
| Tenancy | Strict isolation; one noisy tenant can't degrade others; EU tenants stay in EU |

**Out of scope:** change management, CMDB and assets, approval workflows, auth internals (assume SSO gives us user and tenant), reporting beyond basic counts.

## 2. Estimates (5 min)

**Inputs:** 2,000 tenants, 50M requesters, 500K agents, 5M tickets/day, \~10 updates per ticket, 20% with a 2 MB attachment, read:write 20:1, peak 3x, 2 years online.

| Quantity | Math | Result |
| --- | --- | --- |
| Creates | 5M / \~86K sec | \~60/sec (peak \~200) |
| Updates | 50M / \~86K sec | \~580/sec |
| Total writes | creates + updates | \~650/sec avg, \~2,000/sec peak |
| Reads | writes × 20 | \~13K/sec avg, \~40K/sec peak |
| Attachments | 5M × 20% × 2 MB | 2 TB/day, \~730 TB/year |
| Structured data | \~15 KB/ticket (row + updates + audit) × 5M | 75 GB/day, \~27 TB/year, \~55 TB online |
| Open tickets | 5M/day × \~2 days open | \~10M |
| Active SLA timers | 10M × 2 (response + resolution) | \~10–20M |
| Timer firings | 10M tickets × 2 timers × 2 (warn + breach), spread over \~2 days | \~230/sec |

**Say what the numbers mean:**

- 2,000 writes/sec at peak fits a sharded SQL tier easily; creates alone (\~200/sec) fit one primary, so **the create stays synchronous**.
- 40K reads/sec of filtered queue views is the real load: **cache plus a search index**, not the primary.
- Blobs and rows differ by \~25x in size: **object storage for files, SQL for records**.
- 55 TB online is too much for one SQL node: **shard by tenant\_id**.
- 10–20M timers rule out in-memory timers: **durable timer table**.

## 3. APIs (5 min)

Tenant and user come from the auth token, never the request body.

| Endpoint | Request | Response | Notes |
| --- | --- | --- | --- |
| `POST /tickets` | `{title, description, category, priority, attachmentIds[]}` + `Idempotency-Key` header | `201 {ticketNo, id, status: NEW, slaDue}` | Retry with same key returns the same ticket |
| `POST /attachments` | `{fileName, contentType, size}` | `{attachmentId, uploadUrl}` | Presigned S3 URL; client uploads directly |
| `GET /tickets/{id}` | — | Ticket + comments + attachment links | Served from primary or cache |
| `PATCH /tickets/{id}` | `{status?, assigneeId?, priority?, version}` | `200` updated ticket, or `409` on version conflict | Validates the state transition |
| `POST /tickets/{id}/claim` | `{version}` | `200`, or `409` if someone else claimed it | Agent self-assign |
| `POST /tickets/{id}/comments` | `{body, visibility: PUBLIC \| INTERNAL}` | `201 {commentId}` | Internal hidden from requester |
| `GET /queues?group=&status=&priority=&slaState=&cursor=` | — | `{items[], nextCursor}` | Cursor pagination; served from Elasticsearch |
| `GET /tickets/{id}/history` | — | Audit entries, newest first | Compliance |

**Why `version` on writes:** it's how two agents editing the same ticket don't overwrite each other (optimistic locking).

## 4. Data model (5 min)

SQL (Postgres or MySQL), **sharded by `tenant_id`**: every query is scoped to one tenant, so a tenant's data lives on one shard and joins stay local. Very large tenants can get dedicated shards.

| Table | Key columns | Primary key / index | Notes |
| --- | --- | --- | --- |
| `ticket` | tenant\_id, ticket\_no, title, description, category, priority, status, group\_id, assignee\_id, requester\_id, created\_at, updated\_at, version | PK (tenant\_id, id); unique (tenant\_id, ticket\_no) | `version` for optimistic locking |
| `comment` | tenant\_id, ticket\_id, author\_id, body, visibility, created\_at | PK (tenant\_id, id); index (ticket\_id, created\_at) | Append-only |
| `attachment` | tenant\_id, ticket\_id, s3\_key, file\_name, size | PK (tenant\_id, id) | Bytes live in S3 |
| `audit_log` | tenant\_id, ticket\_id, actor\_id, field, old\_value, new\_value, at | PK (tenant\_id, id); index (ticket\_id, at) | Append-only; written in the same transaction as the change |
| `sla_timer` | tenant\_id, ticket\_id, type, state, warn\_at, breach\_at, next\_fire\_at, remaining\_ms, version | PK (timer\_id); **index (next\_fire\_at)** | See deep dive |
| `outbox` | event\_id, aggregate\_id (ticket\_id), type, payload, created\_at | PK (event\_id) | Read by Debezium |
| `id_block` | tenant\_id, next\_value | PK (tenant\_id) | Ticket number allocation |
| `processed_event` | consumer, event\_id | PK (consumer, event\_id) | Consumer idempotency |
| `assignment_group`, `agent` | group config, strategy, skills, open\_count | PK (tenant\_id, id) | Routing |

**Old data:** after 2 years, move closed tickets to cold storage (S3 + Parquet) and delete from SQL. Search index keeps the same 2-year window.

## 5. Architecture (10–15 min)

&#91;embedded content: architecture · synchronous write path, Kafka fan-out, Elasticsearch read path\]

Assignment and SLA Service write back to SQL through the same outbox, so every change is audited and re-published.

**Create flow (walk this end to end):**

1. Client uploads attachments first: `POST /attachments` returns a presigned URL; bytes go straight to S3.
2. `POST /tickets` hits the gateway (auth, tenant, rate limit), then Ticket Service.
3. Ticket Service checks the idempotency key, takes a number from its ID block, and in **one transaction** inserts the ticket, an audit row and a `TicketCreated` outbox row.
4. Returns `201` with the ticket number (\~20–50 ms).
5. Debezium reads the outbox from the DB log and publishes to Kafka, keyed by ticket\_id.
6. In parallel: Assignment routes and assigns, SLA Service creates timers, Notification emails the requester, Search Indexer makes it visible in queues within \~1–2 sec.

**Update flow (e.g., agent sets On Hold):**

1. `PATCH /tickets/{id}` with `version`.
2. Ticket Service validates the transition, then `UPDATE ... WHERE version = ?` + audit row + `TicketStatusChanged` outbox row, in one transaction. 0 rows updated returns `409`.
3. Consumers react independently: SLA pauses the clock, Notification tells the requester, Indexer updates the queue.

**Why events here:** one write fans out to four consumers that fail independently. It's about decoupling, not load; creates are only \~200/sec at peak.

## 6. Deep dive: ticket ID generation

**Requirement:** human-readable, per-tenant (`INC0012345`), unique forever, never blocking creates.

| Option | Problem |
| --- | --- |
| Read last number from a replica, add 1 | Replica lag + read-then-write race = duplicates. Never do this. |
| Redis `INCR` | Async replication; failover can re-issue numbers |
| DB sequence or atomic counter per ticket | Correct, but one extra DB write per ticket and a single point of failure for creates |
| **Block allocation (chosen)** | Correct, \~1,000x fewer DB calls; gaps on crash |

**How it works:**

1. Each Ticket Service instance keeps an in-memory block per active tenant.
2. When empty, it runs on the primary: `UPDATE id_block SET next_value = next_value + 1000 WHERE tenant_id = ? RETURNING next_value`. The row lock serializes concurrent callers.
3. It hands out numbers from memory. If the instance crashes, unused numbers are skipped. **Gaps are fine; duplicates are not.**
4. Backed by `UNIQUE (tenant_id, ticket_no)` as a final safety net.

The internal primary key can be a Snowflake-style ID (time-sortable, generated locally); `ticket_no` is just the display number.

## 7. Deep dive: SLA timers and escalation

**The hard constraints:** 10–20M live timers, fire within \~1 min, exactly once, pause and resume, deadline changes on reprioritization. In-memory timers fail all of these on a restart.

**What we store:** one `sla_timer` row per ticket per SLA type, holding **absolute** times (`warn_at`, `breach_at`), not countdowns. `next_fire_at` is whichever is next, or NULL when paused or finished.

**Lifecycle (driven by ticket events from Kafka):**

- **Created:** `breach_at = now + SLA(priority)`, `warn_at = now + 0.8 × SLA`, `state = RUNNING`.
- **On Hold:** `remaining_ms = breach_at − now`, `state = PAUSED`, `next_fire_at = NULL`. The poller skips it automatically.
- **Resumed:** `breach_at = now + remaining_ms`, recompute `warn_at`, `state = RUNNING`. Works for any number of pauses.
- **Reprioritized:** elapsed active time stays; `breach_at = now + (new SLA − elapsed)`.
- **First agent response / Resolved:** `state = MET`, `next_fire_at = NULL`.

**Finding due timers:** N poller instances, each owning a set of shards, run every \~15 sec:

```sql
SELECT * FROM sla_timer
WHERE next_fire_at <= now() AND state IN ('RUNNING','WARNED')
ORDER BY next_fire_at LIMIT 500
FOR UPDATE SKIP LOCKED;
```

The index on `next_fire_at` means each poll reads only due rows (\~230/sec total), never all 20M.

**Firing exactly once:** in one transaction:

```sql
UPDATE sla_timer SET state = 'BREACHED', next_fire_at = NULL, version = version + 1
WHERE timer_id = ? AND state IN ('RUNNING','WARNED') AND version = ?;
-- if 1 row: INSERT INTO outbox (SlaBreached event)
```

`SKIP LOCKED` stops two pollers grabbing the same row. The version check stops a race with a pause: if the agent put the ticket On Hold after the poller read it, the update hits 0 rows and nothing fires. The outbox makes the state change and the escalation event atomic.

**Escalation:** Notification Service consumes `SlaWarning` (notify assignee) and `SlaBreached` (notify assignee + group manager), deduplicated by event ID.

**Alternatives to mention:** Redis sorted set keyed by deadline (fast, but needs durability care); Kafka delay topics or a scheduler like Quartz. The indexed table wins here because it is durable, transactional with the outbox, and easy to update on pause.

## 8. Deep dive: assignment and concurrent claims

**Routing:** Assignment Service consumes `TicketCreated`, looks up category → group, and reads the group's configured strategy.

**Strategies (pluggable, Strategy pattern):** `LeastLoaded` (fewest open tickets), `RoundRobin`, `SkillBased` (match category to agent skills), `Manual` (leave in the group queue for agents to claim). Agents who are offline or at capacity are excluded.

**Problem 1: two agents click Claim at the same moment.** One conditional write decides the winner:

```sql
UPDATE ticket SET assignee_id = ?, status = 'ASSIGNED', version = version + 1
WHERE id = ? AND tenant_id = ? AND assignee_id IS NULL AND version = ?;
```

1 row updated: you own it. 0 rows: return `409` and show the new owner. No distributed lock needed.

**Problem 2: least-loaded picks the same agent for many tickets at once.** Two auto-assignments both read "Priya has 3 open" and both assign to her. Fixes, in order of simplicity:

- Increment the agent's `open_count` with the same compare-and-set (`WHERE open_count = ?`); on 0 rows, re-pick.
- Or partition Kafka by `group_id` for the assignment topic, so one consumer serializes assignments per group.

**Problem 3: the event is delivered twice.** The consumer records `event_id` in `processed_event` in the same transaction as the assignment; a duplicate hits the primary key and is skipped.

## 9. Read path, multi-tenancy, data residency

**Read path (40K reads/sec at peak):**

| Read | Served from | Why |
| --- | --- | --- |
| Queue views with filters, keyword search | Elasticsearch | Multi-field filters + full text; lag of 1–2 sec is allowed |
| Single ticket detail | Redis cache → primary on miss | Hot tickets read often; invalidate on update event |
| Ticket right after its own update | Primary | Read-your-own-writes for the agent who just changed it |
| Attachments | S3 via presigned GET (CDN optional) | Bytes never touch our services |
| Dashboards (MTTR, breach rate) | Analytics store fed from Kafka | Keeps heavy aggregates off the OLTP DB |

The Search Indexer consumes ticket events and upserts documents, using `version` so an older event never overwrites a newer one. ES index per region, routed by `tenant_id` so a query touches one shard.

**Multi-tenancy:**

- `tenant_id` comes from the token and is on every row, every query, every index document; enforced in a shared data-access layer, not per-endpoint.
- Noisy neighbours: per-tenant rate limits at the gateway, per-tenant quotas on consumers; largest tenants get dedicated shards.

**Data residency:** deploy independent **regional cells** (US, EU, India), each with its own DB shards, Kafka, ES and S3 bucket. A global tenant directory maps tenant → cell, and the gateway routes there. EU data never leaves the EU cell.

## 10. Failure handling and wrap-up (5 min)

**"What happens when X fails?"**

| Failure | Effect | Handling |
| --- | --- | --- |
| Ticket Service instance dies | Some in-flight requests fail | Stateless behind a load balancer; client retries with the same idempotency key |
| DB primary fails | Writes stop for that shard briefly | Synchronous replica + automatic failover; other tenants' shards unaffected |
| Kafka down | Events queue in the outbox table | Debezium resumes from its log offset; nothing lost, only delayed |
| A consumer down (e.g., Notification) | Only that function lags | Its partition lag grows; others keep working; it catches up on restart |
| Poison message | One consumer partition stuck | Retry with backoff, then dead-letter topic + alert |
| SLA poller dies | Its rows stay due | Another poller picks them up (`SKIP LOCKED`); firing is still exactly once |
| Elasticsearch down | Queues and search unavailable | Degrade: agent's own tickets from DB by indexed query; rebuild index by replaying Kafka |
| Email provider down | Notifications delayed | Circuit breaker + retry queue; in-app notifications still work |
| Outage-driven ticket storm (one tenant, 50x) | Write spike | Per-tenant rate limit; duplicate detection suggests linking to the open incident |

**Observability:** Kafka consumer lag per service, SLA firing delay (fire time − due time), outbox backlog size, p99 latency per endpoint, breach rate per tenant.

**What I'd add with more time:** duplicate-ticket detection and knowledge-base suggestions on create (embeddings + similarity search), bulk agent actions, a rules engine for routing.

**Close with a one-line summary:** "Synchronous, strongly consistent writes on tenant-sharded SQL; an outbox feeding Kafka for everything else; a durable, indexed timer table for SLAs; and Elasticsearch carrying the read-heavy queue traffic."
