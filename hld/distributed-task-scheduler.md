# Distributed Task Scheduler — High-Level Design

Nov 13, 2026 · @Aniswar

## Overview and scope

A multi-tenant service that runs one-time and cron jobs at their scheduled time, at least once, with every run traceable. The database is the source of truth; Kafka buffers dispatched work; a pool of workers executes it.

**In scope**

- One-time and recurring (cron) jobs, per-job time zone
- Workers call registered handlers or HTTP callbacks
- Configurable retries, dead-lettering and manual replay
- Create, update, pause, resume and cancel jobs
- Full status and history of every execution

**Out of scope**

- Job dependencies (DAGs, Airflow-style); noted as an extension
- Running arbitrary user code (sandboxing)
- Multi-region active-active

**Assumptions (from clarifying questions)**

| Question | Assumed answer |
| --- | --- |
| Job types | One-time and recurring |
| Scale | 10M executions/day, heavy spikes at round times |
| Timing precision | Seconds; p99 lag under 5 s |
| Delivery guarantee | At-least-once, effectively-once via idempotency |
| Job duration | Mostly under 5 min, some up to 1 hour |
| Tenancy and priority | Multi-tenant, 3 priority levels |
| History retention | 30 days hot, then archived |

## Requirements

Durability beats latency: a job may run 10 seconds late, but must never be lost.

**Functional**

1. Create, update, pause, resume and cancel a job (one-time or cron).
2. Execute each job at, or close to, its scheduled time.
3. Retry failed runs per policy, then move them to a dead-letter state.
4. Query job status and the full history of every execution and attempt.

**Non-functional (ranked)**

| Rank | Requirement | Target |
| --- | --- | --- |
| 1 | Reliability | No scheduled job silently lost |
| 2 | Correctness | At-least-once; duplicates minimized and detectable |
| 3 | Availability | 99.9%+, no single point of failure |
| 4 | Scalability | Scheduling and execution scale horizontally |
| 5 | Timeliness | p99 scheduling lag under 5 s |
| 6 | Observability | Every state change recorded with a timestamp |

## Capacity estimates

Average load is trivial at about 120 jobs/s; the design is driven by bursts of 50–100K jobs due in the same second and by correctness under failure.

| Quantity | Calculation | Result |
| --- | --- | --- |
| Average executions | 10M / 86,400 s | \~120 /s |
| Spike at round times | 00:00, top of the hour, 9:00 | 50–100K due in 1 s |
| Active job definitions | 10M × 1 KB | \~10 GB |
| Hot execution history | 10M/day × 30 days × 0.5 KB | \~150 GB |
| Status reads | 2–3× writes | Served by read replicas |

History older than 30 days moves to object storage (S3/GCS).

## API design

Jobs (definitions) and executions (individual runs) are separate resources; that split is the basis of traceability.

| Method | Path | Purpose |
| --- | --- | --- |
| POST | /v1/jobs | Create a job; `Idempotency-Key` header |
| GET | /v1/jobs/{jobId} | Definition and next run time |
| PATCH | /v1/jobs/{jobId} | Update schedule or payload; `If-Match: version` |
| POST | /v1/jobs/{jobId}/pause, /resume | Pause or resume |
| DELETE | /v1/jobs/{jobId} | Cancel (soft delete) |
| GET | /v1/jobs/{jobId}/executions | Run history, filter by status and time, paginated |
| GET | /v1/executions/{executionId} | One run with its event timeline |
| POST | /v1/executions/{executionId}/retry | Manual replay from dead-letter |

Sample create request:

```json
{
  "name": "send-monthly-report",
  "type": "RECURRING",
  "cronExpression": "0 9 1 * *",
  "timezone": "Asia/Kolkata",
  "handler": "report-service.monthly",
  "payload": { "reportId": 42 },
  "priority": "HIGH",
  "retryPolicy": { "maxAttempts": 5, "backoff": "EXPONENTIAL", "initialDelaySec": 10 },
  "timeoutSec": 300,
  "misfirePolicy": "FIRE_ONCE_NOW",
  "flexSeconds": 0
}
```

- **Idempotency-Key** on create: a client retry after a timeout does not create a second job.
- **If-Match: version** on update: two concurrent edits cannot silently overwrite each other (409 on conflict).
- **flexSeconds** (optional): lets the system spread a job within a window to flatten spikes.

## Architecture

Scheduling (when to run) is separated from execution (how to run), with Kafka between them to absorb bursts and the database holding every state.

&#91;embedded content: system architecture · 11 components\]

Schedulers write runs and outbox rows to the DB; the relay publishes them; workers pull, execute and report back; the reaper recovers anything stuck.

| Component | Responsibility | Why separate |
| --- | --- | --- |
| API Gateway | Auth, per-tenant rate limits | Protects the system from write spikes |
| Job Service | CRUD, validation, first `next_run_at` | Stateless, scales independently |
| Job DB | Definitions, runs, audit trail, outbox | Durability; Kafka is not a database |
| Coordinator (etcd/ZK) | Membership, leader election, partition assignment | One scheduler per partition |
| Scheduler nodes | Find due jobs, create runs, advance cron | "When" separated from "how" |
| Outbox relay | Publish outbox rows to Kafka | Solves the dual-write problem |
| Kafka | Priority topics, burst buffer | Decouples scheduler speed from worker speed |
| Worker pool | Claim, execute, heartbeat, report | Scales with execution load |
| Reaper | Expired leases, stuck QUEUED runs | Safety net: nothing is lost |
| DLQ | Dead runs for inspection and replay | Failures stay visible |

## End-to-end flow of one job

A job is written once, fired by the scheduler that owns its partition, and run by whichever worker claims it first; every step is a conditional write.

1. Client calls `POST /jobs`. Job Service validates the cron, computes `next_run_at`, sets `partition_id = hash(job_id) % 1024` and inserts into `jobs`.
2. The scheduler owning that partition pre-fetches jobs due in the next 1–2 minutes into its in-memory delay queue.
3. At fire time, in **one transaction**, it inserts an `executions` row (QUEUED), advances `next_run_at` to the next cron time, writes an `execution_events` row and an `outbox` row.
4. The outbox relay publishes the message to `jobs.high`, `jobs.normal` or `jobs.low`.
5. A worker consumes it and claims it with a conditional update QUEUED → RUNNING, setting `worker_id`, `attempt + 1` and a 60 s lease.
6. The worker runs the handler, heartbeating every 20 s to extend the lease.
7. On success: RUNNING → SUCCEEDED (conditional on `worker_id` and `attempt`), then the Kafka offset is committed.
8. On failure: RETRY\_SCHEDULED with `next_retry_at`, picked up later through the same scheduler path; after max attempts → DEAD and the DLQ.
9. Every transition appends to `execution_events` in the same transaction.

## Data model

PostgreSQL sharded by `partition_id`, chosen for transactions, conditional updates, unique constraints and `SKIP LOCKED`; move to Cassandra or DynamoDB only past billions of runs per day.

| Criterion | PostgreSQL (sharded) | Cassandra / DynamoDB |
| --- | --- | --- |
| Atomic state transitions | Native transactions | Conditional writes, single row |
| Range query "due now" | Index on `next_run_at` | Needs time-bucket partition keys |
| Write scale | Good, manual sharding | Excellent, automatic |
| Ad-hoc history queries | Easy | Needs a secondary store |
| Ops | Familiar | More tuning |

```sql
-- Job definition: one row per job
CREATE TABLE jobs (
  job_id           UUID PRIMARY KEY,
  tenant_id        VARCHAR(64) NOT NULL,
  partition_id     INT NOT NULL,              -- hash(job_id) % 1024, never changes
  name             VARCHAR(255),
  job_type         VARCHAR(16) NOT NULL,      -- ONE_TIME | RECURRING
  cron_expression  VARCHAR(64),
  timezone         VARCHAR(64) DEFAULT 'UTC',
  handler          VARCHAR(255) NOT NULL,
  payload          JSONB,
  priority         SMALLINT DEFAULT 1,        -- 0 HIGH, 1 NORMAL, 2 LOW
  max_attempts     INT DEFAULT 3,
  backoff_policy   JSONB,
  timeout_sec      INT DEFAULT 300,
  misfire_policy   VARCHAR(32) DEFAULT 'FIRE_ONCE_NOW',
  status           VARCHAR(16) NOT NULL,      -- ACTIVE | PAUSED | COMPLETED | CANCELLED
  next_run_at      TIMESTAMPTZ,
  idempotency_key  VARCHAR(128),
  version          BIGINT NOT NULL DEFAULT 0, -- optimistic locking
  created_at       TIMESTAMPTZ DEFAULT now(),
  updated_at       TIMESTAMPTZ DEFAULT now(),
  UNIQUE (tenant_id, idempotency_key)
);
CREATE INDEX idx_jobs_due ON jobs (partition_id, next_run_at) WHERE status = 'ACTIVE';

-- Execution: one row per scheduled run; attempts update it
CREATE TABLE executions (
  execution_id     UUID PRIMARY KEY,
  job_id           UUID NOT NULL REFERENCES jobs(job_id),
  partition_id     INT NOT NULL,
  scheduled_time   TIMESTAMPTZ NOT NULL,      -- logical fire time
  status           VARCHAR(20) NOT NULL,
  attempt          INT NOT NULL DEFAULT 0,    -- fencing token + retry count
  worker_id        VARCHAR(64),
  lease_expires_at TIMESTAMPTZ,
  cancel_requested BOOLEAN DEFAULT false,
  next_retry_at    TIMESTAMPTZ,
  started_at       TIMESTAMPTZ,
  finished_at      TIMESTAMPTZ,
  last_error       TEXT,
  version          BIGINT NOT NULL DEFAULT 0,
  UNIQUE (job_id, scheduled_time)            -- one run per fire time
);
CREATE INDEX idx_exec_retry ON executions (partition_id, next_retry_at) WHERE status = 'RETRY_SCHEDULED';
CREATE INDEX idx_exec_lease ON executions (lease_expires_at) WHERE status = 'RUNNING';
CREATE INDEX idx_exec_job   ON executions (job_id, scheduled_time DESC);

-- Append-only audit trail
CREATE TABLE execution_events (
  event_id      BIGSERIAL PRIMARY KEY,
  execution_id  UUID NOT NULL,
  attempt       INT,
  from_status   VARCHAR(20),
  to_status     VARCHAR(20) NOT NULL,
  actor         VARCHAR(64),                 -- scheduler-3, worker-17, reaper, user
  details       JSONB,
  created_at    TIMESTAMPTZ DEFAULT now()
);

-- Transactional outbox
CREATE TABLE outbox (
  id            BIGSERIAL PRIMARY KEY,
  topic         VARCHAR(64),
  message_key   VARCHAR(64),
  payload       JSONB,
  created_at    TIMESTAMPTZ DEFAULT now(),
  published_at  TIMESTAMPTZ
);

-- Partition ownership, for epoch fencing
CREATE TABLE partition_owners (
  partition_id  INT PRIMARY KEY,
  owner         VARCHAR(64),
  epoch         BIGINT NOT NULL
);
```

**Why these choices**

- `UNIQUE (job_id, scheduled_time)` stops duplicate runs in the database itself, whatever the application does.
- Partial indexes keep the hot paths small; completed rows never enter them.
- `partition_id` on every row lets a scheduler scan only its own slice.
- `execution_events` is insert-only, so it is never contended.
- `executions` is partitioned by month; archiving to S3 (Parquet) is a cheap `DROP PARTITION`.

## Due-job discovery

The database stays the source of truth; each scheduler pre-fetches the next 1–2 minutes of due jobs into an in-memory delay queue and fires them at the exact second.

| Approach | How it works | Pros | Cons |
| --- | --- | --- | --- |
| DB polling | Every 1 s, select rows with `next_run_at <= now()` | Simple, durable | Constant DB load, one huge query at spikes |
| Pre-fetch + delay queue (chosen, with polling as fallback) | Every 30 s load the next 1–2 min into a `DelayQueue` or timing wheel | Precise, DB load smoothed | In-memory state lost on crash; reloaded from DB |
| Redis sorted set | Score = fire timestamp; `ZRANGEBYSCORE`, claim with `ZREM` | Very fast | Second source of truth with weaker durability |
| Kafka delay topics | One topic per delay bucket | Fully streaming | Coarse precision, complex |

**Delay queue.** Items carry a "not before" time and `take()` blocks until the earliest is due (Java `java.util.concurrent.DelayQueue`). A **timing wheel** is the same idea for very large volumes: slots per second on a ring, a pointer ticking round.

**Redis sorted set.** If used as a cache of due-soon jobs, `ZREM` doubles as the claim: it returns 1 to exactly one caller. Larger read-and-remove steps go in a Lua script so they stay atomic.

**Crash safety.** A crashed scheduler loses only its in-memory window. The new owner re-reads the same window from the DB, and the unique constraint stops any double fire.

## Scheduler partitioning and rebalancing

Jobs map to 1024 fixed logical partitions; only the small partition-to-scheduler map changes when schedulers join or leave, the same model as Kafka consumer groups.

**Two layers of mapping**

1. Job → partition: `hash(job_id) % 1024`, stored on the row, fixed forever.
2. Partition → scheduler: a map in etcd/ZooKeeper, changed on every rebalance.

**Why not `hash(job_id) % N`.** Going from 4 to 5 schedulers would move about 80% of jobs and force a rewrite of millions of rows mid-flight. With fixed partitions, adding a fifth scheduler moves about 20% of partitions and rewrites no job rows.

**Why 1024.** It must exceed the largest scheduler count you will ever run, spread evenly (1024 over 3 = 342/341/341) and stay cheap to track. It is effectively fixed once chosen, so over-provision. Consistent hashing is a valid alternative.

**Coordination keys (etcd)**

- `/schedulers/members/<id>`: leased, renewed every 3 s, expires after 10 s
- `/schedulers/leader`: created only-if-absent; one winner
- `/schedulers/assignment`: partition map plus an epoch number

**Rebalance scenarios**

| Event | What happens | Gap for moved partitions |
| --- | --- | --- |
| Scheduler joins | Leader sees new member, computes a sticky split, bumps epoch; old owners release, then new owner acquires | \~1–2 s |
| Graceful leave | Shutdown hook stops polling, deletes member key; leader reassigns | \~1–2 s |
| Crash | Member lease expires after \~10 s; leader reassigns; new owner reloads window and fires overdue jobs | \~10 s, jobs late, not lost |
| Leader crash | Leader key expires; another scheduler wins election and reads the stored assignment | No data lost |

**Safety rules**

- Sticky assignment: move the minimum number of partitions.
- Release before acquire: a gap is acceptable, an overlap is not.
- Epoch fencing: every dispatch transaction checks `partition_owners` for owner and epoch, so a scheduler waking from a GC pause cannot act.
- Debounce membership changes by 5–10 s to avoid rebalance storms.
- The unique constraint is the last safety net.

**Alternative: self-claiming.** No leader; each scheduler computes its fair share (1024 / N) and claims free partitions with create-if-absent leased keys, releasing extras when N grows. Simpler logic, briefly uneven.

## Concurrency and race conditions

Never read, decide, then write in separate steps: the database checks the condition at the moment of writing, and every external action is idempotent.

**Five tools**

| Tool | What it does | Example |
| --- | --- | --- |
| Conditional update (compare-and-set) | Write only if a condition still holds; rows updated = 1 means you won | `... WHERE status = 'QUEUED'` |
| Row lock + `SKIP LOCKED` | Lock a batch; others skip locked rows instead of waiting | Scheduler batch claim |
| Unique constraint | Database refuses duplicates regardless of code | `UNIQUE (job_id, scheduled_time)` |
| Optimistic locking | `version` column; stale writer updates 0 rows | User edits via `If-Match` |
| Idempotency key | Downstream ignores a repeat of the same key | `execution_id` passed to handlers |

**Scheduler batch claim**

```sql
BEGIN;
SELECT job_id, next_run_at, cron_expression, timezone
FROM jobs
WHERE partition_id = ANY(:myPartitions)
  AND status = 'ACTIVE'
  AND next_run_at <= now() + interval '60 seconds'
ORDER BY next_run_at
LIMIT 500
FOR UPDATE SKIP LOCKED;

INSERT INTO executions (...) VALUES (...)
ON CONFLICT (job_id, scheduled_time) DO NOTHING;

UPDATE jobs SET next_run_at = :nextCronTime, version = version + 1
WHERE job_id = :id AND next_run_at = :oldNextRunAt;

INSERT INTO execution_events (...);
INSERT INTO outbox (...);
COMMIT;
```

**Worker claim and fenced completion**

```sql
-- Claim: exactly one worker gets rows updated = 1
UPDATE executions
SET status = 'RUNNING', worker_id = :me, attempt = attempt + 1,
    lease_expires_at = now() + interval '60 seconds', started_at = now()
WHERE execution_id = :id AND status = 'QUEUED'
RETURNING attempt;

-- Complete: rejected if ownership moved on
UPDATE executions SET status = 'SUCCEEDED', finished_at = now()
WHERE execution_id = :id AND worker_id = :me AND attempt = :myAttempt
  AND status = 'RUNNING';
```

**Race catalogue**

| # | Race | What goes wrong | Fix |
| --- | --- | --- | --- |
| 1 | Two schedulers fire the same job | Job runs twice | Partition ownership, `SKIP LOCKED`, unique constraint |
| 2 | Two workers get the same message | Kafka redelivery runs it twice | Conditional claim on `status = 'QUEUED'` |
| 3 | Zombie worker (GC pause past lease) | Stale worker overwrites the new owner's result | Fencing on `worker_id` and `attempt`; idempotency key downstream |
| 4 | User edit during dispatch | Lost update | Optimistic locking; 409 Conflict |
| 5 | Cancel during run | Job keeps running | Scheduler selects only ACTIVE; `cancel_requested` checked at heartbeat |
| 6 | Next run advanced twice | A cron run is skipped | Conditional advance on old `next_run_at`, same transaction |
| 7 | Clock skew | Servers disagree on what is due | DB `now()` as the only clock; NTP |
| 8 | Dual write DB + Kafka | Run saved but never published, or the reverse | Transactional outbox and relay |

**Why `attempt` and not just `worker_id`.** The same worker can reclaim a job after its own lease expired, for example another thread or a restarted pod with the same name. `worker_id` then looks unchanged (the ABA problem). `attempt` changes on every claim, so it is the fencing token; it also drives retry counts and backoff. A random lease token per claim is an equivalent alternative.

**Transactional outbox.** The execution row and the outbox row commit together. A relay (or Debezium CDC) publishes outbox rows to Kafka and marks them published. A relay crash causes a duplicate publish, never a lost one, and duplicates are absorbed by the conditional claim.

## Execution guarantees, leases and worker failure

The system guarantees at-least-once delivery and makes execution effectively-once; true exactly-once of an external side effect is impossible, because a worker can crash after the side effect but before recording it.

**Effectively-once comes from three layers**

1. `UNIQUE (job_id, scheduled_time)`: no duplicate runs created.
2. Conditional claim plus fencing: never two concurrent owners.
3. `execution_id` as an idempotency key to every handler: downstream deduplicates.

**Leases.** A lease is a lock with an expiry. A worker claims with a 60 s lease and heartbeats every 20 s (`lease_expires_at = now() + 60 s`), about one third of the lease, so one missed heartbeat does not cause a takeover. Hour-long jobs simply keep heartbeating.

**Reaper (every \~10 s, partitioned)**

```sql
UPDATE executions
SET status = 'RETRY_SCHEDULED', next_retry_at = now(), worker_id = NULL
WHERE status = 'RUNNING' AND lease_expires_at < now()
RETURNING execution_id;
```

- Also re-publishes executions stuck in QUEUED longer than a threshold (lost messages).
- Writes an event with reason `LEASE_EXPIRED`.
- `timeout_sec` is separate from the lease: a worker that heartbeats but overruns its timeout is cancelled and marked TIMED\_OUT.

**Kafka offsets.** Workers pull (natural backpressure) and commit the offset only after the final status is durable. A crash before commit means redelivery, and the conditional claim skips it.

**Crash timeline**

| Time | Event |
| --- | --- |
| 10:00:00 | worker-5 claims, lease to 10:01:00 |
| 10:00:20 | Heartbeat, lease to 10:01:20 |
| 10:00:25 | worker-5 crashes |
| 10:01:20 | Lease expires |
| 10:01:25 | Reaper marks RETRY\_SCHEDULED |
| 10:01:26 | worker-9 claims attempt 2 and runs it |

## Retries and failed jobs

Retries are durable state changes picked up by the scheduler, never `Thread.sleep` inside a worker; after max attempts a run goes to DEAD and the DLQ for replay.

**Classify the error first**

- Retryable: timeouts, 5xx, connection refused, throttling.
- Non-retryable: 4xx validation errors, bad payload, unknown handler → FAILED\_PERMANENT, straight to DEAD.

**Backoff with full jitter**

```latex
\text{delay} = \text{random}\left(0,\ \min\left(\text{maxDelay},\ \text{initialDelay} \cdot 2^{\text{attempt}}\right)\right)
```

Without jitter, thousands of jobs that failed together retry together and knock the downstream over again (retry storm).

**Flow**

1. Worker writes RETRY\_SCHEDULED with `next_retry_at = now() + delay`.
2. Scheduler picks it up through the same due-job path; it is visible and survives crashes.
3. After `max_attempts`: DEAD, message to `jobs.dlq`, alert on per-handler thresholds.
4. Operator or user inspects the attempt history and calls `POST /executions/{id}/retry`.

**Protecting downstreams**

- Circuit breaker per handler (e.g. Resilience4j): when failures cross a threshold, reschedule instead of calling.
- Retry budget: retries capped at, say, 20% of a handler's traffic.
- Poison messages cannot loop: each claim increments `attempt`.

## Traffic spikes

Two different spikes need different fixes: a write spike of job creations, and a fire spike of jobs due in the same second.

| Spike | Example | Mitigations |
| --- | --- | --- |
| Write spike | A campaign creates millions of jobs at once | Stateless autoscaled API; per-tenant token-bucket rate limits; batch create endpoint; sharded DB; optionally accept into a Kafka ingest topic and return 202 |
| Fire spike | 100K jobs due at 00:00:00 | Pre-fetch window spreads DB reads; Kafka absorbs the burst; workers autoscale on consumer lag (KEDA) and are pre-scaled before known peaks; priority topics with dedicated workers; per-tenant concurrency caps; optional `flexSeconds`; backpressure on low priority when lag is high |

The SLA metric is **scheduling lag** = actual start − scheduled time, tracked at p50 and p99 per priority.

## Recurring jobs and misfires

Missed runs after an outage are handled by a per-job misfire policy; `next_run_at` advances in the same transaction that creates the run.

| Policy | Behaviour after missed runs | Use case |
| --- | --- | --- |
| FIRE\_ONCE\_NOW (default) | Run once immediately, then resume | Report refresh |
| FIRE\_ALL | Catch up every missed run | Billing periods |
| SKIP | Wait for the next scheduled run | Health pings, cache warming |

Cron times are computed in the job's time zone with a proper library. On DST days a 02:30 run may not exist or may occur twice; the rule chosen is documented.

## Traceability and observability

Every run follows one state machine, and every transition writes an `execution_events` row in the same transaction as the status change, so history can never disagree with current state.

&#91;embedded content: execution state machine · 8 states\]

Retries loop back through QUEUED; only SUCCEEDED, CANCELLED and DEAD are terminal, and DEAD can be replayed by hand.

**How every task stays traceable**

1. Status change and event row commit together.
2. `execution_id` is the correlation ID: in Kafka headers, the SLF4J MDC and the handler call.
3. OpenTelemetry spans run scheduler → Kafka → worker → downstream.
4. `GET /jobs/{id}/executions` and `GET /executions/{id}` show the timeline: scheduled, picked, which worker, each attempt's error, outcome.
5. A reconciliation job proves nothing is lost: every ACTIVE recurring job has a future `next_run_at`, and no run sits non-terminal past its timeout plus margin. Anomalies alert.

**Metrics and alerts**

| Metric | Why |
| --- | --- |
| Scheduling lag p50/p99 per priority | The SLA |
| Success and failure rate per handler | Downstream health |
| DLQ depth | Unresolved failures |
| Kafka consumer lag | Worker capacity, autoscaling signal |
| Expired leases per minute | Worker crashes or GC pauses |
| Outbox backlog | Relay health |

## Failure scenarios

Every failure ends with jobs late at worst, never lost; correctness is held by leases, fencing and the unique constraint.

| Failure | Effect | Recovery |
| --- | --- | --- |
| Scheduler node dies | Its partitions idle \~10 s | Lease expiry, reassignment, window reloaded from DB |
| Scheduler frozen (GC pause) | Thinks it still owns partitions | Epoch fencing; unique constraint |
| Worker crashes | Execution stuck RUNNING | Lease expiry, reaper re-queues |
| Worker frozen | Zombie write after takeover | Fencing on `worker_id` + `attempt` |
| Coordinator (etcd/ZK) down | No rebalances | Owners continue until leases expire; 3–5 node quorum |
| Kafka broker down | Publishes fail | RF 3, `acks=all`, `min.insync.replicas=2`; outbox retries |
| Message lost after publish | Execution stuck QUEUED | Reaper re-publishes |
| DB primary down | Scheduling pauses | Failover to synchronous replica |
| Downstream handler down | Failures | Backoff, circuit breaker, DLQ with replay |
| Poison message | Fails every time | Max attempts → DEAD |
| Region down | Outage | Out of scope; active-passive DR as an extension |

## Scaling evolution and trade-offs

The first bottleneck is the `executions` write rate; the design scales in stages without changing the core model.

| Stage | Bottleneck | Response |
| --- | --- | --- |
| 10M/day | Single DB write load | Shard by `partition_id`, monthly table partitions, archive to S3 |
| Large tenants | Hot partitions | Sub-partition big tenants, per-tenant quotas |
| 100× scale | Relational write ceiling | Cassandra/DynamoDB with time-bucket keys; status cache; history via CDC into Elasticsearch or ClickHouse |
| Extensions | Feature scope | DAG dependencies, job chaining, per-tenant SLAs, multi-region |

**Key trade-offs**

- Durability over latency: DB as source of truth adds a little lag, but nothing is lost.
- Gaps over overlaps: during rebalances, partitions briefly idle rather than risk double ownership.
- At-least-once plus idempotency instead of a false exactly-once claim.
- Pull-based workers for natural backpressure, at the cost of a queue hop.

**Reference systems:** Quartz (clustered via DB row locks, limited past a few DB nodes), Airflow, Temporal, AWS EventBridge Scheduler.

## Interview quick reference

Run the round as clarify (5 min), requirements and estimates (5), API and data model (5–8), HLD (10–15), deep dives (15–20), LLD if asked (10), wrap-up (3).

| Interviewer asks | One-line answer |
| --- | --- |
| Why not Kafka for everything? | Kafka cannot deliver at time T or answer status queries; it is the buffer, the DB is the truth. |
| Why not Redis sorted sets? | Fine as a cache of due-soon jobs; not the source of truth for durable jobs. |
| How do you avoid a double run? | Unique `(job_id, scheduled_time)`, conditional claim, fencing, idempotency key. |
| Why `attempt` and not `worker_id`? | The same worker can reclaim a job (ABA); the token must change on every claim. |
| Why 1024 partitions? | Job → partition is fixed; only partition → scheduler moves, so scaling rewrites no rows. |
| How does rebalancing work? | Leased membership in etcd, elected leader, sticky assignment with epochs, release before acquire. |
| How do you handle a 1-hour job? | Heartbeat-extended leases; timeout separate from lease. |
| How do you know nothing was lost? | Outbox, reaper, reconciliation job and alerts. |
| Push or pull workers? | Pull: workers self-regulate, natural backpressure. |
| How would you test it? | Chaos: kill schedulers and workers mid-run, inject GC pauses, verify no duplicates and no losses. |

**Avoid:** designing before clarifying, claiming exactly-once, sleeping inside workers to retry, ignoring the dual-write problem, and having no answer to "how would you know it is broken?"
