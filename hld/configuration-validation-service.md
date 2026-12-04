# HLD: Configuration Validation Service

Nov 14, 2026 · @Aniswar

## 1. Problem statement

Design a configuration service that blocks invalid configs on write and serves each microservice its resolved config, even when the service itself is down.

**As the interviewer presents it:** we run a few thousand microservices. Each team owns configs (DB settings, timeouts, feature flags, environment overrides). Configs reference other configs: a config can `extend` a parent, `require` a flag, or interpolate a value like `${shared.redis.host}`. Last quarter we had two outages: one config pointed to a deleted parent, and two configs referenced each other so services could not boot. Design a service that lets teams create and update configs, prevents invalid configs from reaching production, and serves resolved configs to every service.

**Round format:** HLD + LLD + problem solving. The core algorithm is dependency-graph cycle detection and topological ordering (close to LC 207 Course Schedule and LC 802 Find Eventual Safe States).

## 2. Requirements

The system has two halves: a write path that must never let an invalid config through, and a read path that must be more available than the services it serves.

**Functional requirements**

1. Create, update and delete configs, including **atomic multi-config changesets** (related configs usually change together).
2. Validate before publishing. A config is invalid if any of these hold:
   1. Schema error: wrong type, missing required key, value out of range.
   2. Missing reference: points to a config that does not exist (outage 1).
   3. Cycle: part of a circular dependency (outage 2).
   4. Transitively invalid: depends on an invalid config.
3. Compute a valid **load order** (topological order) and serve each service its **resolved** config: `extends` merged, `${…}` interpolated, required flags included.
4. Push changes to running services **without a restart**.
5. Version history, audit log and fast rollback.
6. Secrets are referenced by Vault path, never stored.

**Out of scope:** UI, authN/authZ details, flag targeting beyond on/off and percentage.

**Clarifying questions to ask:**

- How many services and instances? How many configs, and how big?
- How often do configs change, and do changes cluster around deploys?
- When do services read: only at boot, or live at runtime too?
- Latency and availability targets for reads versus writes?
- Can instances see a change at slightly different times? Can a pod ever see half a change?

## 3. Scale, NFRs and estimation

Writes are tiny (20/s peak, about 1 GB of data), so the write path optimizes for correctness; the read path is a fan-out problem of 50k live connections, so it stays off the DB.

**Numbers the interviewer gives**

| Dimension | Value |
| --- | --- |
| Services / instances | \~3,000 services, \~50,000 pods |
| Configs | \~200,000, avg 5 KB, max 1 MB |
| Dependencies | \~3 per config, max depth \~10 |
| Writes | \~5,000 updates/day, peak \~20/s, often several configs together |
| Reads | At boot (10k pods restart within 2 min) and live at runtime |
| Read latency | p99 < 50 ms |
| Propagation | \~10 s to all pods, 30 s worst case |
| Availability | Reads 99.99%, services must boot even if config service is down; writes 99.9% |
| Consistency | Eventual across pods; a pod never sees half a changeset; writes validated against latest state |

**Non-functional requirements (say these out loud)**

- Read path: 99.99%, p99 < 50 ms, degrade to last-known-good so a config outage never blocks a boot.
- Write path: 99.9%; validation may take seconds; writes must be serializable with respect to the dependency graph.
- Consistency: eventual across pods, atomic per changeset within a pod.
- Propagation: \~10 s typical, 30 s worst case.

**Back-of-the-envelope**

| Item | Calculation | Result |
| --- | --- | --- |
| Current data | 200k × 5 KB | ≈ 1 GB (graph fits in memory) |
| History | 5k/day × 5 KB | ≈ 25 MB/day, ≈ 9 GB/year |
| Graph edges | 200k × 3 × \~100 B | ≈ 60 MB |
| Writes | given | 20/s peak (one primary DB is plenty) |
| Boot spike | 10k pods ÷ 120 s | ≈ 85 snapshot fetches/s (trivial behind CDN) |
| Live connections | 1 SSE stream per pod | 50k connections (\~10 gateways at 5k each) |
| Poll fallback | 50k ÷ 30 s | ≈ 1.7k QPS, mostly not-modified |

**Common mistake:** the 1 MB is the max, not 20% of configs. Applying Pareto to an average double-counts (41 GB instead of ≈ 1 GB). Always compute peak read QPS and connections, not just storage.

## 4. API design

The only write path is a changeset; the server assigns all versions; pods read per-service immutable snapshots through the CDN.

| Endpoint | Caller | Purpose |
| --- | --- | --- |
| `POST /v1/changesets` | CI / UI | Atomic multi-config change; single edits are a one-op changeset |
| `POST /v1/changesets:validate` | CI on every PR | Dry run: same checks, no commit |
| `GET /v1/configs/{configId}?version=N` | Engineers / UI | Raw (unresolved) config, with ETag |
| `GET /v1/configs/{configId}/dependents` | UI before publish | Reverse graph: what breaks if I change or delete this |
| `POST /v1/configs/{configId}:revert?to=56` | On-call | Roll forward: copy v56's content into a new version |
| `GET /v1/services/{serviceName}/latest` | Pod SDK | Tiny pointer `{version, hash}`, no-cache or 5 s TTL |
| `GET /v1/services/{serviceName}/snapshots/{N}` | Pod SDK via CDN | Full resolved config, immutable, cached forever |

**Changeset request**

```json
POST /v1/changesets
Idempotency-Key: 7f3a-...
If-Match: 4182
{
  "namespace": "payments",
  "reason": "Enable v2 flow",
  "ops": [
    { "op": "upsert", "id": "flag-payments-v2", "values": {"enabled": true} },
    { "op": "upsert", "id": "payments-api", "extends": "payments-base",
      "requires": ["flag-payments-v2"], "values": {"timeout_ms": 5000} },
    { "op": "delete", "id": "old-payments-flag" }
  ]
}
```

**Responses:** `201 {changeset_id, graph_version: 4183}` · `409 DEPENDENCY_CYCLE | MISSING_REF | STALE_VERSION` with details · `422 SCHEMA_ERRORS [{id, field, message}]`.

**Resolved snapshot (what a pod receives)**

```json
{ "service": "payments-api", "version": 4183,
  "values": {"timeout_ms": 5000, "pool": 20, "redis_host": "redis-1.int"},
  "flags": {"payments-v2": {"enabled": true}},
  "secret_refs": {"db_password": "vault://payments/db"},
  "load_order": ["base-db", "payments-base", "flag-payments-v2", "payments-api"] }
```

**Design notes**

- The client never sends a version: client-chosen versions cannot define order, and two clients could pick the same number.
- Idempotency key makes retries safe; `If-Match` gives optimistic "fail if the graph moved past what I reviewed".
- Config ID (`payments-base`) is a document teams write; service name (`payments-api`) is a consumer pods read as. Write `{serviceName}`, not `{svc}`, in the interview.
- Teams never call the read endpoints directly: each pod's SDK does, at boot, on an SSE hint, and on the 30 s poll.

## 5. Data model

Current state plus immutable history, one version counter per namespace, and one outbox event per commit, all in one relational DB (Postgres).

```sql
configs(id PK, namespace, current_version, deleted, owner_team)

config_versions(config_id, version, values JSONB, extends, requires TEXT[],
                secret_refs JSONB, schema_ref, changeset_id, created_by, created_at,
                PRIMARY KEY (config_id, version))          -- append-only

edges(namespace, from_id, to_id, kind)                     -- EXTENDS | REQUIRES | INTERPOLATES
                                                           -- index on from_id and to_id
graph_meta(namespace PK, graph_version BIGINT)             -- the row every writer collides on

changesets(id PK, namespace, graph_version, idempotency_key UNIQUE,
           author, reason, ops JSONB, edges_added JSONB, edges_removed JSONB, created_at)

outbox(id, changeset_id, namespace, graph_version, changed_ids TEXT[], created_at)
```

| Table | Why it exists |
| --- | --- |
| `configs` | "What is this config right now?" without scanning history |
| `config_versions` | Audit trail and the source rollback copies from; never updated |
| `edges` | Load the graph (≈ 60 MB) without reading 1 GB of values; forward index for cycle checks, reverse for impact |
| `graph_meta` | Serializes commits per namespace; its version orders everything downstream |
| `changesets` | Who changed what, why, together with what; the edge diff lets in-memory caches catch up |
| `outbox` | Written in the same transaction, so there is never "committed but event lost" |

**Two kinds of version:** `config_versions.version` counts edits to one config (history, revert). `graph_version` counts commits to the namespace (ordering, concurrency, snapshots).

**One write traced** (`payments-api.timeout_ms = 5000`):

1. Validate in memory: no edges changed, so schema only (cycle check skipped).
2. One transaction: `graph_meta` 4182 → 4183 (CAS), insert `config_versions` (payments-api, 8), set `configs.current_version = 8`, insert `changesets` and `outbox`.
3. Debezium → Kafka: one event.
4. Snapshot Builder: reverse graph says only `payments-api` is affected; write `v4183.json`, set `latest = 4183`.
5. SSE notifies only pods subscribed to `payments-api`; each fetches, swaps, saves to disk.

## 6. High-level architecture

The write path validates and commits once to Postgres; the read path never touches the DB, so pods keep booting from the CDN or local disk during any outage.

&#91;embedded content: architecture · write path on top, read path below\]

**End-to-end flow**

1. CI or UI sends a changeset to the stateless Config API.
2. Config API validates the final state against its in-memory graph: schema → missing refs → cycles → resolution.
3. One transaction: `graph_meta` CAS, new `config_versions`, `edges`, `changesets`, and one `outbox` row.
4. Debezium reads the outbox and publishes one event per changeset to Kafka (partitioned by namespace).
5. Snapshot Builder finds affected services via the reverse graph, resolves each once, writes immutable `vN.json` to object store + CDN, and moves each service's `latest` pointer.
6. It publishes `{serviceName, version}`; SSE gateways forward the hint only to pods subscribed to that service.
7. The pod's SDK compares versions, fetches the snapshot from the CDN, swaps it atomically, and saves it to disk. The 30 s poll of `latest` covers missed hints.

## 7. Deep dives

Each deep dive below is a question the interviewer pushes on, with the answer to give.

### 7.1 Concurrent writes (write skew)

**Interviewer:** Team X adds `A → B` on server 1 while team Y adds `B → A` on server 2. Both validate against the current state, see no cycle, and commit. How do you stop this?

**Answer:** This is **write skew**. Each transaction reads a consistent snapshot and writes a *different* row, so per-row optimistic locking never conflicts. Make every graph change collide on one row:

```sql
BEGIN;
  SELECT graph_version FROM graph_meta WHERE namespace = 'payments';      -- v
  -- load graph (in-memory cache tagged by version), apply ops, validate
  UPDATE graph_meta SET graph_version = v + 1
   WHERE namespace = 'payments' AND graph_version = v;                   -- CAS
  -- 0 rows → ROLLBACK, re-read, re-validate, retry (max 3, jitter)
  INSERT config_versions ...; UPSERT edges ...; INSERT changesets, outbox ...;
COMMIT;
```

- Y's retry sees `A → B`, finds the cycle, and returns a real `409`. A CAS miss means "the graph changed", never "cycle" by itself.
- **Cost:** writes per namespace are serialized. At 20/s with millisecond validation, contention is negligible.
- **Alternatives:** `SERIALIZABLE` isolation (more aborts, harder to reason about); locking every node traversed (works only with the transitive closure, deadlocks become routine, hot base configs get locked constantly); single-writer leader per namespace if contention grows.
- **Why direct-dependency locks fail:** existing `B → C`, `D → A`; X adds `A → B` (locks A, B), Y adds `C → D` (locks C, D). No overlap, and `A → B → C → D → A` is committed.

### 7.2 Atomic changesets on the read side

**Interviewer:** Debezium emits one event per row. A pod could see new A, then F, then B, running on half a change for 350 ms.

**Answer:** Write **one outbox row per changeset**, carrying `graph_version` and the changed IDs, so there is one event per commit. (Debezium's transaction metadata, BEGIN/END with counts, is the alternative.) Pods never apply deltas: they swap a complete resolved snapshot at version N in one atomic reference swap, so a pod is always on exactly one version.

### 7.3 Ordering and "am I on the latest?"

**Interviewer:** Changeset 2 reaches a pod before changeset 1.

**Answer:** Do not depend on transport order. `graph_version` is assigned at commit, strictly increasing and gap-free. The SDK rule:

| Pod holds | Event says | Action |
| --- | --- | --- |
| v41 | v42 or v43 | Fetch the latest full snapshot and swap; gaps do not matter |
| v42 | v41 or v42 | Drop: stale or duplicate (delivery is idempotent) |
| any | nothing (SSE dropped) | 30 s poll of `latest` catches up |

**Why dropping an older event loses nothing:** snapshot v42 is the complete state as of 42, which already contains everything v41 changed.

| Version | Full state |
| --- | --- |
| v40 | A = 3s, C = old |
| v41 (changeset 1) | A = 5s, C = new |
| v42 (changeset 2) | A = 10s, C = new (carried forward) |

**Rejected alternatives:** wall-clock timestamps (clock skew across servers; Postgres `now()` is transaction start, not commit); per-key last-writer-wins (converges, but creates states that never existed in the DB); swapping Kafka for a traditional MQ (RabbitMQ only orders a single queue with a single consumer, and you lose replay). Kafka partitioned by namespace gives commit order at this volume anyway.

**One-liner:** events are hints, versioned snapshots are the truth.

### 7.4 Resolved snapshots and CDN layout

**Interviewer:** Who builds the resolved config, and how do you avoid stale CDN caches?

**Answer:** A **Snapshot Builder** resolves once, server-side, per version. Client-side SDK resolution would mean 50k pods each fetching transitive dependencies during the boot spike, and several language implementations of `extends` and `${…}` that can drift apart.

- For each `graph_version`, rebuild full snapshots for affected services only, from the DB state at that version (incremental "previous snapshot + delta" is an optimization; verify with periodic full rebuilds).
- Write `/snapshots/{serviceName}/v{N}.json`: immutable, content-hashed, cached forever. It can never be stale because it never changes.
- Write `/snapshots/{serviceName}/latest → {version, hash}`: a few bytes, no-cache or 5 s TTL.
- Secrets stay as references; the SDK resolves them from Vault with the pod's own identity, so secrets never reach the CDN.
- The SDK persists the last snapshot to local disk. Boot order: CDN → origin → disk. That is how 99.99% and "boot even if we are down" are met.
- The SDK stays thin: fetch, cache, version and gap logic, flag evaluation. No resolution logic.

### 7.5 Delivering only to services that need the change

1. **Affected set:** BFS on the reverse graph from every changed config. Only those services get a new snapshot.
2. **Per-service pointer and version:** a service's version is the `graph_version` at which its resolved config last changed (still monotonic, so the stale/newer rule holds per service).
3. **SSE subscriptions per service:** the SDK subscribes with `(serviceName, haveVersion)`; gateways keep `service → connections` and forward only matching hints.
4. **Skip no-ops:** if the new snapshot's content hash equals the previous one, move nothing and notify no one.

A widely shared config like `base-db` legitimately fans out to every dependent; use staged rollout there.

### 7.6 Cycle detection and the in-memory graph

- Each Config API instance caches only the **graph structure** (≈ 600k edges, ≈ 60 MB), forward and reverse, tagged with the `graph_version` it reflects. Values are fetched only for configs being changed.
- On a write, if the cache is behind, apply edge diffs from `changesets` (or reload the namespace), then validate.
- **Incremental check:** adding `u → v` creates a cycle only if `u` is reachable from `v`, so DFS from `v`. Edge removals never create cycles; value-only changes skip the graph check.
- A stale cache can only cost a retry: its CAS fails and it catches up. It can never cause a wrong commit.
- Cold start loads `edges` in seconds. If the graph outgrew memory: partition by namespace; recursive CTE as a fallback.

## 8. Rollback and cycle handling

Roll forward with a new version, and always reject cycles with an actionable error rather than trying to break them.

### 8.1 Rollback

**Interviewer:** v57 is valid but wrong (timeout 50 ms instead of 5000) and error rates are spiking.

- `POST :revert?to=56` copies v56's content into a **new v58**. History stays append-only and auditable; no one hand-types values during an incident.
- The revert goes through **full validation and the CAS path**: the graph may have changed since v56 (a parent it extended may be gone).
- Dependents are re-resolved via the reverse graph and propagate in \~10 s like any change.
- **Emergency lever:** pin a service's `latest` pointer to an older snapshot. Instant, and independent of the write path.
- **Prevention beats rollback:** CI runs `:validate` on every PR; risky changes use a **staged rollout** (canary pods' pointer moves first, auto-promote or auto-revert on error-rate SLOs).
- If dependency edges did not change, skip the cycle check; schema checks still run.

### 8.2 Handle or reject a cycle?

**Interviewer:** Do you ever break a cycle, load it partially, or pick an order?

**Answer:** No, **reject**.

- A cycle in `extends` or `requires` has no correct meaning. Any automatic break silently chooses whose values win, which is worse than a failed write.
- "Ask the team to pick an order" is rejection: the only way to pick an order is to change the config.
- Rejection is cheap: it happens on the write path with a human or CI waiting, while production stays on the last valid version.

```json
409 Conflict
{ "error": "DEPENDENCY_CYCLE",
  "cycle": ["payments-api", "payments-base", "shared-db", "payments-api"],
  "introduced_by": { "config": "shared-db", "edge": "shared-db -> payments-api" },
  "hint": "Move the shared keys into a new base config both can extend.",
  "graph_version": 4182 }
```

The only "handling" is for **legacy imports** that already contain a cycle: quarantine them (mark invalid, do not publish, alert owners) and keep serving last-known-good.

## 9. Failure modes, observability and interview cheat sheet

Every component can fail without blocking a boot, because pods always have a CDN, origin or disk copy of their last valid snapshot.

| Failure | Effect | Mitigation |
| --- | --- | --- |
| DB primary down | Writes fail | Reads unaffected (CDN + disk); fail over to replica |
| Kafka or Snapshot Builder lag | Propagation slows | Alert on DB `graph_version` minus published version |
| SSE gateway dies | Pods miss hints | Reconnect with backoff; 30 s poll covers the gap |
| CDN down | Boot falls back | Origin, then local disk |
| Boot storm (10k pods) | Fetch spike | Immutable objects, so the CDN absorbs nearly all of it |
| Stale in-memory graph cache | Wasted validation | CAS fails, catch up, retry; never a wrong commit |

**Metrics to name:** validation rejects by reason, CAS retry rate, propagation latency (commit → 95% of pods on new version), version-skew distribution across pods, SDK disk-fallback boots.

### One-liners to memorize

- **Concurrency:** "Serialize graph commits on one `graph_version` row per namespace; a CAS miss means re-read, re-validate, retry."
- **Ordering:** "Events are hints, versioned snapshots are the truth; a newer snapshot contains every older change."
- **Read path:** "Resolve once server-side, write immutable per-service snapshots plus a tiny `latest` pointer, keep last-known-good on disk."
- **Targeting:** "Reverse-graph BFS gives affected services; only their pointers move and only their pods are notified; hash compare drops no-ops."
- **Cycles:** "DFS from the new edge's target; reject with the cycle path and the offending edge."

### Common mistakes (from the mock)

| Mistake | Better answer |
| --- | --- |
| Pareto on top of an average for storage | Use the given average: ≈ 1 GB now, ≈ 9 GB/year history |
| Skipping read QPS and connections | Boot spike ≈ 85/s, 50k SSE connections, ≈ 1.7k QPS poll |
| Per-row CAS or locking only written rows | Single `graph_version` CAS (write skew) |
| Timestamps to order changesets | DB-assigned monotonic version + gap detection |
| Swapping Kafka for an MQ to get order | Design so order does not matter |
| SDK resolves configs on each pod | Snapshot Builder resolves once, server-side |
| Auto-breaking cycles | Reject with an actionable error |
| One-sentence answers | Mechanism, then how it fails, then its cost |

**Opening structure (first 2 minutes):** functional requirements → NFRs → numbers → API → diagram, before diving into any one piece.
