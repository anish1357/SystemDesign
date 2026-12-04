# Feature Flag Service — HLD

Nov 14, 2026 · @Aniswar

## 1. Requirements

A feature flag is a remotely controlled if-statement. The service lets teams release a feature to 1%, then 10%, then 100% of users, and switch it off in seconds if it misbehaves.

**Functional**

- Create boolean and multivariate flags per tenant and environment.
- Targeting rules: allow-lists, segments (country, plan, app version), then a percentage rollout.
- Ramp 1% → 10% → 50% → 100%, manually or on a schedule.
- Kill switch: turn a flag off everywhere within seconds.
- Flag-to-flag dependencies: B can be on only if A is on.
- Audit trail: who changed what, when, and why.

**Non-functional**

- Evaluation is on every request's hot path: sub-millisecond, no network call.
- Read-heavy: \~1M+ evaluations/sec across the fleet vs a few hundred writes/day.
- Propagation: changes live on all servers within \~5 seconds normally, \~1 minute in degraded mode.
- Availability over consistency: if the flag system is down, apps keep serving with last-known rules.
- Sticky assignment: the same user always gets the same answer.

**Out of scope:** experiment statistics (A/B analysis), client-side UI for editing rules.

## 2. Back-of-the-envelope

The ruleset is tiny and evaluations never hit our servers, so the hard part is fan-out of changes, not throughput.

| Quantity | Estimate | Design consequence |
| --- | --- | --- |
| Flags | \~5,000 × \~2 KB ≈ 10 MB worst case | Every SDK holds the full ruleset in memory |
| App instances | \~50,000 | Push via SSE; \~10–50K connections per gateway node → a handful of nodes |
| Evaluations | 1M+/sec fleet-wide | Local evaluation; zero load on the flag service |
| Flag writes | Few hundred/day | Single Postgres primary is plenty |
| Exposure events | Up to evaluation rate | Sample / dedupe per user-flag-hour in the SDK before sending |
| Cold start storm | 5,000 servers restart in minutes | Bootstrap from CDN snapshot, never the DB |

## 3. Core idea: deterministic bucketing

Each user gets a fixed bucket per flag from a hash, and is in the rollout if their bucket is below the percentage. No storage, no per-user lookup.

```
bucket = murmur3(flagKey + ":" + salt + ":" + userId) % 10000
in_rollout = bucket < rolloutPercent * 100
```

- **Sticky:** same input → same bucket on every server, every request.
- **Monotonic ramp:** 1% → 10% only raises the threshold; the first 1% stay in.
- **Independent across flags:** `flagKey` in the hash means different flags pick different users.
- **10,000 buckets** allow 0.01% steps.
- **Separator** `:` avoids collisions like `ab`+`c` vs `a`+`bc`.
- **Salt** reshuffles the population for a fresh relaunch.
- **Bucketing key:** `userId` normally; device ID for logged-out users; `accountId` for B2B so a whole company sees one experience.
- Use MurmurHash3, not Java `String.hashCode()` (poor distribution).

**Evaluation order in the SDK:** kill switch (`enabled`) → prerequisites → allow-list → targeting rules (first match wins) → percentage fallthrough → code default on any error.

## 4. High-level architecture

The system splits into a control plane that owns the truth (Postgres) and a data plane that copies it into every app server's memory, over two independent paths.

&#91;embedded content: architecture · push path, pull path, kill lane\]

The SDK never talks to Postgres or Kafka: it only receives pushes from the SSE gateway and pulls from the CDN, so nothing in the flag system sits on a user request.

| Component | Responsibility | Typical tech |
| --- | --- | --- |
| Admin API / UI | Create, ramp, kill; RBAC (kill = any on-call, ramp = approval) | React + REST |
| Flag service | Validate rules and dependencies, bump version, write audit | Spring Boot |
| Postgres | Source of truth: flags, edges, plans, audit | Primary + read replicas |
| Debezium CDC | Stream committed changes from the WAL; no dual write | Kafka Connect |
| Kafka | Change log, compacted, keyed by `flagKey` | 3-AZ cluster |
| Redis pub/sub | Kill lane straight to every gateway node | Redis |
| SSE gateway | Hold long-lived connections, fan out deltas | Stateless nodes behind an LB |
| Snapshot builder | Build full ruleset per version from Kafka, and from a replica every 30 s | Small service + S3 |
| S3 + CDN | Serve snapshot and tiny version file | S3 + CloudFront |
| SDK | In-memory rules, local evaluation, resync, metrics | Java library |
| Watchdog | Compare variants, auto-kill or advance rollout | Prometheus + rollout job |

## 5. Data model and APIs

Postgres holds flags, dependency edges and an append-only audit log; the dataset is small and transactional.

| Table | Key columns |
| --- | --- |
| `flags` | `tenant_id, env, key` (unique), `type`, `variants`, `off_variant`, `enabled`, `rules` (JSONB), `rollout`, `salt`, `version`, `owner`, `expires_at` |
| `flag_edges` | `child_key`, `parent_key` (child depends on parent) |
| `rollout_plans` | `flag_key`, `steps` \[1,10,50,100\], `interval`, `guardrails`, `status` |
| `audit_log` | `flag_key`, `old_version`, `new_version`, `diff`, `actor`, `reason`, `ts` |

**Admin APIs** (user auth; identity from the token, never the body)

```
POST   /v1/flags                     Idempotency-Key → 201, ETag "1" | 409 key exists | 400 invalid rules
GET    /v1/flags/{key}               → 200 + ETag "<version>"
PATCH  /v1/flags/{key}               If-Match "5" → 200 ETag "6" | 412 stale | 422 breaks dependency
POST   /v1/flags/{key}/kill          { reason } → 200 (no If-Match: a kill must never fail)
POST   /v1/flags/{key}/dependencies  { dependsOn } → 201 | 422 creates a cycle
GET    /v1/flags/{key}/history       audit trail
DELETE /v1/flags/{key}               archive | 409 if other flags depend on it
```

**SDK APIs** (read-only SDK key, served via CDN / gateway)

```
GET /v1/sdk/snapshot?env=prod   full ruleset
GET /v1/sdk/version?env=prod    tiny file for polling
GET /v1/sdk/stream?env=prod     SSE stream of changes
```

Optimistic locking (`If-Match`) stops two admins silently overwriting each other. Every change carries a `reason` for the audit log.

## 6. Key flows

**A. Flag change (1% → 10%)**

1. Admin PATCHes the flag with `If-Match`.
2. Flag service validates rules, permissions and dependencies, then commits `version 43` + audit row in one transaction.
3. Debezium reads the Postgres WAL and publishes the full flag to a compacted Kafka topic keyed by `flagKey`.
4. SSE gateway nodes consume it and push it to connected SDKs; the snapshot builder rebuilds the CDN snapshot.
5. Each SDK replaces that flag's entry in memory if the event's version is newer. Live everywhere in a few seconds.

**B. Server bootstrap**

1. SDK downloads the full snapshot from S3/CDN (never the DB: avoids a thundering herd, keeps reads alive if the DB is down, needs no DB credentials).
2. Loads it into an `AtomicReference<Map<String, Flag>>`.
3. Opens the SSE stream for deltas.
4. No network at all → last-known-good file on local disk → else code defaults.

**C. Evaluation (hot path)**

Pure in-memory function, microseconds, no network. Reads are lock-free; updates build a new immutable map and swap the reference, so a request never sees half an update.

**D. Delta handling and resync**

- Events carry the whole flag, not a field diff: replace the entry; repeated events are harmless.
- Version ≤ current → ignore (duplicate or out of order).
- SSE dropped, or a version gap (41 → 44) → discard state and reload the snapshot.
- Every 30–60 s the SDK polls the tiny version file; newer → reload.

**E. Kill switch**

1. `POST /kill` sets `enabled=false` and pauses the flag's rollout plan; any on-call can do it, no approval.
2. Flag service commits to the DB **first**, then publishes on the Redis kill lane directly to all SSE gateway nodes (skips CDC lag, works even if Kafka is down).
3. The CDC event arrives later with the same version and is ignored as a duplicate.
4. Snapshot is rebuilt and the CDN cache invalidated, so new servers don't revive the feature.
5. SDKs report their applied version, so the dashboard shows "4,982 / 5,000 servers on v44".
6. The old code path must stay deployed until the flag is fully rolled out, or the kill switch is useless.

**F. Guardrails / auto-rollback**

SDKs emit exposure events and errors per variant. The watchdog compares treatment vs control (error rate, p99 latency, business metrics); on regression it calls the kill API, otherwise the scheduler advances to the next step.

## 7. Flag dependencies

Dependencies are stored as edges and enforced at write time in the flag service, so the graph is always a DAG and the SDK never runs graph logic.

- **Storage:** `flag_edges(child_key, parent_key)`; the flag service keeps an in-memory graph, re-reading the relevant edges inside each transaction.
- **Cycle check:** adding "B depends on A" is rejected if A can already reach B (DFS). Topological sort gives the same answer and a valid order.
- **Enable B:** allowed only if every parent is on, else 422 "Enable A first".
- **Disable A:** a normal change is blocked or warned ("B, C depend on this"); a kill cascades to all descendants in **reverse** topological order.
- **Enable a group:** in topological order (A, then B, then C).
- **Delete A:** blocked while any edge points to it.
- **Atomicity:** a multi-flag change is one DB transaction and one published version, so servers never see B on with A off.
- **Concurrency:** two admins (one disables A, one enables B) are serialised with `SELECT … FOR UPDATE` on both rows, or optimistic versions + retry.
- **Safety net:** prerequisites ship inside each flag's definition; the SDK treats a child as off if a parent is off or missing in its copy.
- **Dashboard:** shows the graph and the impact before a change ("disabling A also disables B and C").

## 8. Failure modes and disaster recovery

No component of the flag system is on the request path, so every failure below slows or freezes flag changes but never breaks the product.

| What fails | User impact | What keeps working |
| --- | --- | --- |
| Flag service / Postgres primary | None | SDKs serve in-memory rules; only writes stop |
| Kafka cluster | None | Debezium waits at its WAL offset (no loss); snapshot builder rebuilds from a DB replica every 30 s; SDKs poll → changes land in \~1 min; kill lane is Redis, not Kafka |
| SSE gateway | None | SDKs fall back to polling the CDN version file |
| Redis kill lane | None | Kill still flows via CDC + Kafka, and via polling |
| CDN / S3 | None for running servers | New servers use local last-known-good file or code defaults |
| Bad rule pushed | Limited to rollout % | Write-time validation, version history revert, watchdog auto-kill |
| Reconnect storm | None | Jittered backoff; snapshots served from CDN, not origin |

**Two independent delivery paths**

- **Push (fast, seconds):** DB → Debezium → Kafka → SSE gateway → SDK.
- **Pull (slower, \~1 min, no Kafka):** DB replica → snapshot builder (timer) → S3/CDN → SDK polls version.

Kafka decides how fast changes arrive, never whether they arrive.

**Kafka outage details**

- Watch the Postgres WAL retained for Debezium; a long outage can fill the DB disk, so alert and cap it.
- Exposure metrics also flow through Kafka, so the watchdog goes blind: **pause automatic rollout steps**, show "propagation degraded" in the dashboard, keep the kill switch available.
- SDKs buffer exposure events locally and drop the oldest; they never block a request.
- On recovery Debezium replays missed changes; SDK version checks drop anything already applied via polling.

**Kafka high availability and DR**

- **AZ failure:** one cluster spans 3 AZs; `broker.rack` places one replica of each partition per AZ, replication factor 3, `min.insync.replicas=2`. KRaft controllers (ZooKeeper in older Kafka) are also spread across 3 AZs for quorum, and elect new partition leaders when an AZ dies.
- **Region or whole-cluster failure:** a standby cluster in another region, synced by MirrorMaker 2 (asynchronous, so the last few seconds may be missing — fine, since Debezium and polling re-deliver from the DB).
- **Failover:** clients use a logical bootstrap address (`kafka-flags.internal`) via DNS or a config service. On-call confirms the outage and repoints it (manual or semi-automatic, to avoid flapping), then restarts Debezium on the standby Connect cluster and reconnects consumers. Consumers start from latest and do a full resync from the DB, so no offset translation is needed. Mind MirrorMaker's topic prefixing (`A.flag-changes`). App servers are untouched: they never talk to Kafka.
- **Is a second cluster worth it?** For flags alone, multi-AZ + polling is usually enough; a standby cluster pays off if Kafka is shared with more critical systems or fast propagation is needed during a regional outage.

## 9. Trade-offs and interview Q&A

| Decision | Chosen | Alternative | Why |
| --- | --- | --- | --- |
| Where to evaluate | Locally in SDK | Remote API per check | Zero latency, survives outages; remote kept for mobile/web via a proxy that returns only that user's flags |
| Change capture | Debezium CDC | Transactional outbox | No dual-write and no outbox table; outbox is simpler if CDC isn't available |
| Delta format | Full flag per event | Field diff / "doorbell" | Idempotent replace; doorbell causes a fetch storm |
| Bootstrap source | S3/CDN snapshot | Direct DB read | DB isolation, consistency per version, no DB creds on app servers; DB read is fine at 20 servers |
| Consistency | Eventual, versioned | Strong | A few seconds of disagreement is fine for flags; strict needs → it's config/entitlements, not a flag |
| Kill delivery | Redis lane + CDC | CDC only | Seconds even when Kafka lags or is down |

**Likely follow-ups**

- *Why not read rules from the DB?* Thundering herd on deploys, DB becomes a startup dependency, mixed-version reads, credentials on every server.
- *Re-read S3 on every SSE event?* No: apply the delta in memory; resync only on disconnect, version gap or a failed poll check.
- *What if Kafka is down?* Pull path via timer snapshot + polling; Redis kill lane; pause auto-ramps.
- *How do you switch Kafka clusters?* Logical bootstrap address, repoint, restart Kafka-facing services, consumers resync from the DB.
- *Dependent flags at 10% each?* Gated by write-time rules here; if prerequisites were per-user, independent hashing would make the child live for \~1%, fixed by sharing the bucketing key.
- *Flag debt?* Owner + expiry on every flag; report flags at 100% with no change for 30 days; CI lint for stale keys.
- *A/B tests?* Same bucketing + exposure events + a stats layer; never change an experiment's split mid-run; layers for mutually exclusive experiments.
- *Multi-region?* Single Postgres primary (writes are rare), Kafka mirrored, SSE gateways and CDN in every region.

**60-second summary**

> A feature flag is a remotely controlled if-statement. I hash flag key plus user ID into a bucket from 0 to 9,999; the user is in if the bucket is below the rollout percentage, so assignment is sticky, stateless and monotonic as we ramp. Rules live in Postgres with versions and an audit log. Debezium streams changes into Kafka; SSE gateways push them to an SDK in every app server, and a snapshot builder publishes the full ruleset to a CDN for bootstrap and polling. The SDK evaluates in memory, so checks take microseconds and never touch the network. The kill switch commits to the DB and pushes on a Redis lane, and a watchdog auto-kills on regressions. If any part of the flag system fails, apps keep running on their last-known rules.
