# Delayed Email Notification Service — Reference HLD

Nov 1, 2026 · @Aniswar

The design rests on one idea: a sharded relational store is the source of truth for every scheduled email, sharded pollers turn due rows into Kafka dispatch events, and a compare-and-set on the row's status lets exactly one worker send each email.

## Requirements

**Functional**

- Internal producer services schedule one email to one end user: recipient user ID, template ID with parameters, and either an absolute `send_at` or a delay.
- Create is idempotent: producers retry, and a retried request must not schedule a second email.
- Cancel or reschedule while the email is still pending.
- Query status: scheduled, sent, failed, or cancelled.
- Render the template and hand the email to a third-party provider (SES or SendGrid class). We do not run SMTP.

**Non-functional**

- **Durability:** an accepted request is never lost.
- **Availability:** intake stays up even when the send path is degraded.
- **Timeliness:** sent within about 60 seconds of the due time.
- **Duplicates:** rare and bounded. Systematic duplicates on retry or failover are not acceptable.
- **Scale:** 50M emails per day, delays from zero to 30 days, millions due in the same minute.
- **Fairness:** one noisy producer cannot starve the others.

**Out of scope:** template authoring, SMS and push channels (the design should not block them), marketing campaign tooling, and the mail server itself.

## Capacity estimates

The system is read- and dispatch-heavy at predictable moments, not write-heavy: the send spike is about 17x the intake peak, and finding due rows among 1.5B pending ones is the core problem.

| Quantity | Working | Result |
| --- | --- | --- |
| Intake, average | 50M / 86,400 s | \~580 req/s |
| Intake, peak | 5 × average | \~2,900 req/s |
| Near-immediate share | 40% of 50M | \~20M/day, \~230/s average |
| Pending set | 30 days × 50M | \~1.5B rows, \~3 TB |
| Total stored | 60 days × 50M × 2 KB | \~3B rows, \~6 TB (\~18 TB with 3 replicas) |
| Send spike | 3M due in one minute | \~50K sends/s |
| DB writes at spike | \~4 writes per email (enqueue, outbox, sending, sent) | \~200K writes/s, \~6K/s per shard at 32 shards |
| Dispatch workers at spike | 50K/s at \~2K/s per worker (async I/O, \~100 ms provider call) | \~25–30 workers, more for headroom |

Two takeaways to say out loud:

- The spike is **predictable**. Due times are known days in advance, so we can count the emails due per minute and pre-scale workers before 9:00.
- The real ceiling is probably the **provider's send quota**, not our database. Confirm it early as an open question.

## API design

Four REST endpoints on one resource, `emails`. The create is synchronous: we return 201 only after the row is committed, so the ID we hand back always exists and can be cancelled immediately.

| Method and path | Request | Success | Conflict cases |
| --- | --- | --- | --- |
| `POST /v1/emails` | Header `Idempotency-Key`. Body: `recipient_user_id`, `template_id`, `template_params`, `send_at` or `delay_seconds`, optional `priority` | 201 `{email_id, status: PENDING, send_at}` | Same key, same body: 200 with the original response. Same key, different body: 422 |
| `GET /v1/emails/{id}` | none | 200 `{status, send_at, sent_at, attempts, provider_message_id, failure_reason}` | 404 if unknown or not this producer's |
| `PATCH /v1/emails/{id}` | `{send_at}` | 200 with new `send_at` | 409 with current status if already SENDING, SENT, or CANCELLED |
| `DELETE /v1/emails/{id}` | none | 200 `{status: CANCELLED}` | 409 with current status if already SENDING or SENT |

**Producer identity** comes from service auth (mTLS or a service token), never from the body. The gateway maps it to `producer_id`.

**Idempotency** is enforced by a unique constraint on `(producer_id, idempotency_key)` in the same insert as the email row. Two concurrent retries cannot both succeed: the loser gets a unique violation, reads the winner's row, and returns its response. A check-then-insert would race. We store a hash of the request body to detect key reuse with a different payload.

**Why not Kafka in front of the DB:** peak intake is \~2,900 writes/s, which a sharded database absorbs synchronously. A queue at intake would return an ID before the row exists, break immediate cancel, and push idempotency enforcement after the acknowledgement.

## Architecture

&#91;embedded content: architecture · request path and dispatch path\]

Solid arrows are the request and dispatch path. The dashed line is the workers' conditional status writes back to the email's own shard.

**One email, end to end**

1. A producer calls `POST /v1/emails` with an idempotency key. The gateway authenticates it and applies its rate limit.
2. The Email API inserts the row as PENDING on its shard and returns 201 after commit.
3. When the row becomes due, a poller claims it with `SKIP LOCKED`, marks it ENQUEUED, and writes an outbox row in the same transaction.
4. Debezium tails the outbox and publishes a dispatch event to Kafka.
5. A worker claims the email with a CAS from ENQUEUED to SENDING, resolves the address and template, takes a rate-limit token, and calls the provider.
6. The worker records SENT. If it crashed mid-send, the reaper returns the row to ENQUEUED once the lease expires.

## Data model and storage

Use sharded Postgres (or Aurora/MySQL): 32 logical shards keyed by `hash(email_id)`, each with a synchronous standby. We need three things a relational store gives cheaply: unique constraints, conditional updates, and `FOR UPDATE SKIP LOCKED`.

**`emails` table** (one per shard)

| Column | Purpose |
| --- | --- |
| `email_id` (PK) | Time-sortable ID with the shard number embedded, so any request routes to the right shard |
| `producer_id`, `idempotency_key`, `request_hash` | Unique on `(producer_id, idempotency_key)` |
| `recipient_user_id` | Resolved to an address at send time, so address changes and unsubscribes are honoured |
| `template_id`, `template_params` (JSON) | The \~2 KB payload |
| `scheduled_at` | When it becomes due |
| `status` | PENDING, ENQUEUED, SENDING, SENT, FAILED, CANCELLED |
| `attempts`, `lease_until` | Retry count and the SENDING lease |
| `sent_at`, `provider_message_id`, `failure_reason` | Outcome, for the status API |
| `created_at`, `updated_at` | Audit |

**Making "what is due" cheap**

- **Range-partition each shard by `scheduled_at` day.** About 60 daily partitions live at once. The due query touches only today's partition plus any overdue rows.
- **Partial index** on `(scheduled_at) WHERE status = 'PENDING'`. It indexes only the \~47M pending rows per shard, not the 3B total, and rows leave it once they are enqueued.
- **Retention is a partition drop.** A day's partition is dropped 30 days after that day, with no row-by-row deletes.

**Idempotency across shards:** the unique key must live where the row lives. Derive the shard from `hash(producer_id, idempotency_key)` and embed that shard in the generated `email_id`, so both lookups land on the same shard.

**`outbox` table** (same shard): `email_id`, `event_type`, `payload`, `created_at`. It is written in the same transaction as the status change, and Debezium tails it into Kafka.

## Scheduler: finding what is due

A pool of stateless pollers, several per shard, claims due rows in batches of about 1,000 with `SKIP LOCKED`. Sharding plus the partial index lets 3M due rows drain in seconds, well inside the 60-second budget.

**One poll cycle** (every 1–2 seconds per shard):

```sql
BEGIN;
SELECT email_id FROM emails
 WHERE status = 'PENDING' AND scheduled_at <= now()
 ORDER BY scheduled_at
 LIMIT 1000
 FOR UPDATE SKIP LOCKED;
UPDATE emails SET status = 'ENQUEUED' WHERE email_id IN (...);
INSERT INTO outbox (email_id, event_type, payload) VALUES (...);
COMMIT;
```

- **`SKIP LOCKED`** lets several pollers work the same shard without blocking or double-claiming. There is no leader election and no single point of failure.
- **Crash safety:** if a poller dies mid-batch, the transaction rolls back and the rows stay PENDING for the next poll.
- **Throughput:** 3M rows across 32 shards is \~94K rows per shard, or \~94 batches. At a few pollers per shard and tens of milliseconds per batch, a shard drains in a few seconds.
- **Short delays:** with a 1–2 second poll, the 40% of near-immediate emails need no separate path. As an optimisation, a create due within the poll interval can be inserted directly as ENQUEUED with its outbox row in the same transaction.

**The 9 AM spike**

- The database is not the bottleneck. Sending at \~50K/s and the provider quota are.
- **Pre-scale:** a job counts PENDING rows per due minute for the next 24 hours and scales dispatch workers ahead of each spike.
- **Spread inside the SLA:** the contract is "not before `send_at`, within about 60 seconds". The dispatcher's rate limiter drains the backlog evenly across that minute instead of stampeding the provider in the first second.
- **Priority:** transactional email (refill reminders) goes on a high-priority topic, bulk nudges on a low one, so a bulk spike cannot delay a reminder.

## Dispatch: sending exactly once in practice

End-to-end exactly-once is impossible with an external provider. We get "effectively once" by making a single row transition the gate for every send, and we name the one narrow window that remains.

**Dispatch topic:** Kafka, partitioned by `email_id` (about 256 partitions), replication factor 3, `min.insync.replicas = 2`. Debezium publishes each outbox row here.

**Worker steps per message**

1. **Claim:** `UPDATE emails SET status = 'SENDING', attempts = attempts + 1, lease_until = now() + 2 min WHERE email_id = ? AND status = 'ENQUEUED'`. If 0 rows are updated, the email was cancelled, rescheduled, or is already claimed: commit the offset and skip.
2. **Resolve:** look up the recipient's address and suppression/unsubscribe status from the user service (cached), and the template from the template service (cached).
3. **Rate limit:** take a token from a shared bucket sized to the provider quota. Separate buckets per priority, so transactional mail keeps flowing.
4. **Send:** call the provider, passing `email_id` as an idempotency or dedupe reference wherever the provider supports one.
5. **Record:** on success, `UPDATE ... SET status = 'SENT', sent_at, provider_message_id WHERE email_id = ? AND status = 'SENDING'`. Then commit the Kafka offset.

**Failures**

- **Retryable** (timeout, 5xx, throttling): set `status = 'PENDING'` and `scheduled_at = now() + backoff` (1 min, 5 min, 30 min, with jitter). The scheduler becomes the retry mechanism, with no separate retry topics.
- **Permanent** (invalid address, suppressed, bad template) or past max attempts: set FAILED, publish to a DLQ topic, and alert the owning producer.
- **Provider outage:** a circuit breaker stops calls and lets work back up as PENDING. Optionally fail over to a second provider account or vendor.

**Where duplicates are stopped**

| Duplicate source | Guard |
| --- | --- |
| Producer retries the create | Unique `(producer_id, idempotency_key)` |
| Two pollers grab the same row | `FOR UPDATE SKIP LOCKED` |
| Kafka redelivers a message | Claim CAS: status is no longer ENQUEUED, so skip |
| Two workers get the same message | Claim CAS: only one update succeeds |
| Worker crashes after the provider accepted, before SENT is written | **Not fully preventable.** The lease expires, the reaper re-enqueues, and the email may go twice. The window is milliseconds wide; the provider-side dedupe reference narrows it further where supported. |

**Lease without heartbeats:** a send takes seconds, so a fixed 2-minute lease is enough. A reaper moves SENDING rows with an expired lease back to ENQUEUED and writes an outbox row. This recovers crashed sends without a heartbeat write per in-flight email, which at 50K/s would be a large extra load.

## Cancel, reschedule, and races

Every transition is a conditional update on the current status, so cancel, reschedule, and send can race freely and exactly one of them wins.

&#91;embedded content: email state machine · 6 states\]

Cancel works until the worker's claim. The SENDING box is the point of no return.

| Race | Who wins | Result |
| --- | --- | --- |
| Cancel while PENDING | Cancel | 200, never sent |
| Cancel while ENQUEUED (message already in Kafka) | Cancel | 200. The worker's claim finds CANCELLED, updates 0 rows, and skips |
| Cancel while SENDING or SENT | Send | 409 with the current status. The producer knows it may have gone out |
| Reschedule while PENDING | Reschedule | Row stays PENDING with a new `scheduled_at` |
| Reschedule while ENQUEUED | Reschedule | Row goes back to PENDING with the new time. The stale Kafka message fails its claim and is skipped |
| Two workers claim the same message | First update | The second updates 0 rows and skips |

No version column is needed: the status itself is the guard, because every write names the status it expects to replace.

## Failure modes and recovery

Every failure either leaves the row in a state the scheduler or reaper will pick up again, or ends in an explicit FAILED. Nothing silently disappears.

| Failure | What happens | Recovery |
| --- | --- | --- |
| API instance dies | In-flight requests fail | Stateless behind the load balancer; producer retries with the same idempotency key |
| Shard primary fails | Writes to 1/32 of emails fail briefly | Synchronous standby promoted, so no committed row is lost; producers retry |
| Poller crashes mid-batch | Transaction rolls back | Rows stay PENDING; other pollers claim them |
| Debezium or Kafka Connect down | Outbox rows pile up, sends go late | Outbox is durable; CDC resumes from its log position; alert on CDC lag |
| Kafka broker lost | Partitions fail over | RF 3, `min.insync.replicas = 2`, `acks = all` |
| Worker crashes before the provider call | Row stuck in SENDING | Lease expires, reaper re-enqueues, sent once |
| Worker crashes after the provider call | Possible duplicate | Accepted residual risk (see Dispatch) |
| Provider outage or throttling | Sends fail | Backoff via PENDING + new `scheduled_at`; circuit breaker; optional second provider |
| Poison message (bad template, invalid address) | Repeated failure | FAILED after max attempts, DLQ, alert to owning producer |
| Noisy producer floods intake | Others delayed | Per-producer rate limits at the gateway; priority topics on dispatch |
| AZ outage | One zone gone | Multi-AZ for DB standbys, Kafka, and workers |
| Region outage | Service down | Async cross-region DB replica as disaster recovery; small RPO accepted |

## Observability and trade-offs

The one metric that matters most is **due-to-sent lag**. SLO: p99 under 60 seconds.

**Metrics and alerts**

- Due-to-sent lag p50/p99, per priority.
- Overdue PENDING count: rows past `scheduled_at` and still unclaimed. This is the earliest sign that pollers are falling behind.
- PENDING count per due minute for the next 24 hours, to forecast spikes and drive pre-scaling.
- CDC lag and Kafka consumer lag.
- Provider error rate and throttle rate; circuit breaker state.
- Rows with `attempts > 1` that ended SENT, as an upper bound on duplicates.
- 409 rate on cancel, so we can tell producers how often they cancel too late.

**Alternatives considered**

| Option | Why not chosen (or when it fits) |
| --- | --- |
| Kafka in front of the DB at intake | Returns an ID before the row exists, breaks immediate cancel, and moves idempotency after the ack. Not needed at \~2,900 writes/s. |
| Redis sorted set as the timer store | Fast range reads, but \~3 TB pending does not fit in RAM economically, and durability is weaker. Fits as a hot tier for the next few minutes. |
| Queue-native delays (for example SQS delay) | Maximum delays are far shorter than 30 days. Fits for retry backoff only. |
| Cassandra or DynamoDB, keyed by due-minute bucket | Viable, but the 9 AM bucket becomes a hot partition unless you add many suffixes, and conditional writes cost more at 50K/s. |
| In-memory timing wheel | Very efficient, but not durable on its own. Needs the DB behind it anyway. |
| Heartbeat-renewed leases | Unnecessary for second-long sends. A fixed lease plus a reaper costs far fewer writes. |

**Open questions to raise:** the provider's send quota and whether it supports an idempotency reference; whether marketing-style bulk email should share this service at all; and the data-residency rules for recipient addresses.

## 45-minute interview script

Reach the diagram by minute 15. Spend the middle of the round on finding due rows and on duplicates, because that is where the interviewer will push.

| Minutes | Phase | What to say or draw |
| --- | --- | --- |
| 0–5 | Requirements | Producers schedule one email to one user via template ID and params. Cancel and reschedule while pending. Status query. Never lose, rare duplicates, within \~60 s. Write every number you are given in a notes column. |
| 5–8 | Estimates | \~580/s average, \~2,900/s peak intake. 1.5B pending, \~6 TB total. 3M due in a minute is \~50K/s. Then say: "This is dispatch-heavy and the spike is predictable." |
| 8–11 | API | `POST/GET/PATCH/DELETE /v1/emails`. Idempotency-Key header with a unique constraint on producer plus key. 409 on late cancel. |
| 11–15 | Diagram | Gateway, API, sharded DB, pollers, outbox and CDC, Kafka, workers, provider, reaper. Walk one email from create to sent. |
| 15–28 | Core deep dive | Partition by day plus partial index on PENDING, `SKIP LOCKED` pollers, spike pre-scaling, rate-limited drain inside the SLA. |
| 28–38 | Duplicates and failures | Claim CAS, the duplicate table, lease plus reaper, and the one residual window named out loud. Retries reuse the scheduler. |
| 38–45 | Wrap-up | Observability (due-to-sent lag), alternatives rejected and why, open questions. |

**Lines worth having ready**

- "The hard parts are finding what is due without scanning 1.5 billion rows, and sending each email once with an external provider."
- "Exactly-once to an external provider is impossible. I make one status transition the gate, and I can tell you the one window where a duplicate can still happen."
- "Every component here answers one question. If I can't say what it is for in one sentence, I remove it."
