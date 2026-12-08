# Reliability Audit

Read this when asked for an exhaustive, read-only architectural and code-level
reliability audit across a codebase, service, worker fleet, or external integration
layer. Use it alongside the [core workflow](../SKILL.md) to trace live production call
sites, verify control wiring, and report evidence-backed gaps without editing code. For
focused local changes or single-function reviews, apply
[code-level design](code-level-design.md) directly instead of running a full five-pillar
audit.

This reference owns audit rules, surface discovery, the five-pillar wiring checklist, and
the default audit report structure. Follow the linked sibling references for deeper
mechanics rather than duplicating them here: [failure taxonomy](failure-taxonomy.md),
[defensive checklists](defensive-checklists.md), [interface contracts](interface-contracts.md),
[code-level design](code-level-design.md), [architecture decisions](architecture-decisions.md),
[architecture adaptation](architecture-adaptation.md),
[secure coding overlay](secure-coding-overlay.md), and
[verification and chaos](verification-and-chaos.md).

**Contents:** [Strict Operating Rules](#strict-operating-rules) · [Phase 1: Surface Area Discovery](#phase-1-surface-area-discovery) · [Phase 2: Five-Pillar Investigation Checklist](#phase-2-five-pillar-investigation-checklist) · [Phase 3: Required Audit Report Format](#phase-3-required-audit-report-format)

## Strict Operating Rules

1. **Read-Only Mode:** Do not modify files, create branches, run mutating migrations, or
   apply fixes. Perform deep inspection and evidence-backed reporting only; leave the
   working tree untouched.
2. **Verify Wiring, Not Just Helpers:** Never mark a pattern implemented merely because a
   helper package, client wrapper, interceptor, or middleware file exists. Trace actual
   production call sites to verify every HTTP/RPC client, vendor SDK wrapper, webhook
   dispatcher and consumer, queue worker, ingress handler, and database boundary wires
   and enforces the control. Explicitly flag bare or default HTTP clients, bypassed
   wrappers, unregistered or misordered middleware, shadowed handlers, and unpropagated
   contexts or deadlines.
3. **Zero Guessing (`file:line` Required):** Every finding — both confirmed gaps and
   verified controls — must cite exact `path/to/file:line` references (and symbol names
   where helpful), plus the inspected revision, exclusions, and unknowns. Search misses
   prove no absence; follow DI wiring, routers, and entrypoints. Keep static wiring
   confirmation strictly distinct from executed runtime proof using the
   [core workflow](../SKILL.md) evidence states: inspection is not execution, so a
   Coverage Matrix status of `Verified` means call-site wiring was confirmed in code,
   while the runtime verification column stays `reasoned_not_run` (`blocked` when runtime
   execution or access is unavailable, `not_applicable` for `N/A` rows) unless a test or
   check actually ran.
4. **Context-Aware Evaluation (`N/A` Discipline):** Distinguish genuinely missing
   protections exposing real production risk from patterns intentionally `N/A` to the
   codebase's architecture, execution model, or consequence tier. Never pad findings with
   irrelevant theoretical advice or demand unnecessary infrastructure (such as circuit
   breakers, message brokers, or distributed locks where no failure amplification or
   cross-process shared state exists). See [architecture decisions](architecture-decisions.md)
   and [architecture adaptation](architecture-adaptation.md).

## Phase 1: Surface Area Discovery

Map every external, asynchronous, and failure-isolation boundary before auditing pillar
rules. Record each boundary's `path/to/file:line`, owning module, and live wiring:

- **Outbound clients:** HTTP, gRPC, GraphQL, WebSocket, TCP, and third-party vendor SDK
  clients — including both shared wrappers and ad hoc or bare default clients created
  inline.
- **Webhooks and callbacks:** Outbound webhook/callback emitters (signing, dispatchers,
  delivery queues) and inbound webhook/event consumers (ingress routes, signature checks,
  deduplication stores).
- **Async and scheduled execution:** Background workers, goroutines/threads/tasks, cron
  and scheduled jobs, message queues/streams, outbox relays, and drift/reconciliation
  loops.
- **Ingress, crash, and transactional boundaries:** API ingress error/recovery middleware,
  panic/crash boundaries, database/pool session wiring, and multi-step transactional or
  cross-system mutation workflows.

Document out-of-scope directories, generated code, dynamic plugins, or inaccessible
runtime/infrastructure configs as explicit exclusions or unknowns.

## Phase 2: Five-Pillar Investigation Checklist

Audit every boundary discovered in Phase 1 against all sub-items below. Verify wiring at
each production call site, not only in utility definitions.

### 1. Error Handling (Fault Trapping and Recovery)

See [failure taxonomy](failure-taxonomy.md), [code-level design](code-level-design.md),
and [errors and degradation](defensive-checklists.md#errors-and-degradation).

- **Typed / Structured Errors:** Domain, validation, authorization, transport, and fatal
  errors are cleanly typed across boundaries instead of matched via fragile string
  parsing or collapsed into `null`/booleans/generic codes. Trusted internal precondition
  bugs fail fast (`contract_violation`); invalid external input produces stable rejection
  (`invalid`).
- **Transient vs. Permanent Classification:** Transient faults (timeouts, connection
  resets, HTTP 429/502/503/504, transient lock/serialization conflicts — automatically
  retryable only when repeat-safe or via whole-transaction semantic retry; post-send
  write timeouts and resets are `unknown_outcome`) are explicitly separated from permanent
  terminal failures (HTTP 400/401/403/404/422, bad credentials, schema errors). Preserve
  contract nuance from
  [policy limit versus overload](failure-taxonomy.md#policy-limit-versus-overload):
  distinguish `policy_limit` from `overloaded` on HTTP 429, and verify the dependency
  contract before classifying 404 as permanent (valid absence vs. lagging replica vs.
  misconfigured endpoint).
- **Global Exception / Error Middleware:** Every ingress route wires a top-level error
  handler that maps unhandled failures into standardized, sanitized payloads (such as
  RFC 9457 / RFC 7807 Problem Details) with stable machine-readable types and correlation
  IDs, leaking no stack traces, SQL errors, host paths, or secrets. Confirm middleware
  registration in the live router and verify it preserves actionable distinctions rather
  than collapsing `unauthorized`, `policy_limit`, or `unknown_outcome` into generic 500s.
  See [expressing it over HTTP](failure-taxonomy.md#expressing-it-over-http) and
  [secure coding overlay](secure-coding-overlay.md).
- **Panic / Crash Isolation (Error Boundaries):** Request handlers, background workers,
  goroutines/threads/tasks, and event consumers trap panics and crashes cleanly without
  terminating unrelated work, leaking handles, or leaving locks, leases, or transactions
  wedged. Recovery records diagnostics and moves work to an explicit failed/quarantined
  state rather than silently continuing in corrupt state.
- **Silent Failures / Error Swallowing:** Inspect every `catch`/`recover`, error return,
  detached async task, callback, and cleanup hook for ignored errors, logged-and-dropped
  failures never surfaced to callers or metrics, or unsafe default/empty returns that
  disguise internal failure as ordinary success.
- **Fallbacks, DLQs & Compensation:** When multi-step mutations or async jobs exhaust
  recovery, failed items route to a bounded, monitored DLQ or quarantine state with
  explicit compensation, saga rollback, or reconciliation so partial writes never leave
  orphaned state. Durable business obligations survive attempt expiry rather than being
  acknowledged and silently dropped, and fallbacks preserve authorization, tenancy,
  privacy, and integrity constraints. See
  [queues, workers, and webhooks](defensive-checklists.md#queues-workers-and-webhooks).

### 2. Retry Logic (Automated Recovery)

See [retries](defensive-checklists.md#retries) and
[repeat safety](failure-taxonomy.md#repeat-safety).

- **Exponential Backoff + Jitter:** Retry loops use capped exponential backoff with
  jitter (with overflow saturation and finite positive bounds) instead of fixed sleeps or
  immediate tight-loop retries that trigger retry storms and thundering herds.
- **Strict Retry Predicates & `Retry-After`:** Automatic retries trigger strictly on
  contract-defined transient signals, never on permanent 4xx/validation/auth failures or
  blind catch-alls. Outbound clients parse and honor upstream `Retry-After` headers on
  HTTP 429/503 as minimum waits — never shortening server delays — and stop retrying when
  the required delay exceeds the remaining budget.
- **Attempt Caps, Wall-Clock Deadlines & Retry Budgets:** Every retry loop is bounded by
  both a max attempt cap and a propagated parent context deadline (plus a shared retry
  budget where failure amplification is plausible) so cascading latency cannot snowball.
  Audit SDK, HTTP wrapper, service, proxy, and worker layers to confirm a single
  automatic transport-retry owner without multiplicative retry nesting.
- **End-to-End Idempotency:** Retried mutations — and effectful operations that bill,
  lease, dequeue, or advance cursors — carry deterministic, scoped, request-bound
  idempotency keys or deduplication tokens claimed atomically and retained across the
  replay window so retries cannot double-charge, double-emit, or duplicate records.
  Verify retries replay the same key rather than minting a fresh key on each attempt. See
  [idempotency and effect-once writes](defensive-checklists.md#idempotency-and-effect-once-writes)
  and [interface contracts](interface-contracts.md).

### 3. Edge Cases (Boundary and Failure Modes)

See [defensive checklists](defensive-checklists.md),
[interface contracts](interface-contracts.md), and
[code-level design](code-level-design.md).

- **Ambiguous Timeouts (Partial Failure):** When an outbound write times out locally or
  drops mid-response after the remote vendor may have committed state
  (`unknown_outcome`), the caller reconciles via status lookup, same-identity replay, or
  a durable reconciliation loop rather than assuming non-commit, blindly repeating
  with a new key, or discarding the obligation. Separate pre-send failures
  (`not_started`) from post-send ambiguity (`unknown_outcome`). See
  [ambiguous outcomes and partial success](defensive-checklists.md#ambiguous-outcomes-and-partial-success).
- **Poison Pills:** A single malformed queue message, corrupt webhook payload, or
  unparseable database row cannot crash or stall a worker loop, consumer group, or
  partition infinitely. Verify bounded delivery attempts, deserialization error trapping,
  and quarantine/DLQ routing that isolates bad inputs without blocking healthy work.
- **Race Conditions & Lost Updates:** Concurrent state transitions and read-modify-write
  paths are enforced at the authoritative store via row locking, atomic conditional
  updates, monotonic state/version ranks, or optimistic concurrency (`ETag` / `If-Match`
  / version columns) — never process-local locks or in-memory check-then-write across
  shared state. Check transaction isolation levels, full-transaction serialization/deadlock
  retries, and resource-checked fencing tokens for leased work. See
  [concurrency and shared state](defensive-checklists.md#concurrency-and-shared-state).
- **Out-of-Order, Duplicate & Resurrected Events:** Inbound webhooks, queue consumers,
  and state projections handle events arriving twice, out of sequence (such as update or
  capture before create, or stale update after delete), or replaying historical state
  using distinct event identity, monotonic entity versions/ranks, and transactional inbox
  deduplication. See
  [make event contracts replayable](interface-contracts.md#make-event-contracts-replayable).
- **Clock Skew & Time Drift:** Webhook signature replay windows, lease expirations, cache
  TTLs, and token validations tolerate realistic minor clock skew, use monotonic clocks
  for local elapsed durations, and do not rely on unvalidated client timestamps for
  security, ordering, or expiry.
- **Payload Anomalies & Schema Drift:** Parsers, validators, and mappers handle truncated
  JSON, unexpected `null` versus omitted fields, empty/single/exact-limit/over-limit
  collections, oversized bodies, invalid UTF-8/encoding edge cases, zero/negative/overflow
  boundary values, and upstream schema evolution. Confirm writes reject unrecognized or
  protected fields while response readers tolerate safe additive drift.
- **Resource Starvation & Leaks:** Inspect all I/O and concurrency call sites for
  unclosed response bodies, streams, files, or DB cursors across every exit path
  (including non-2xx and error branches), unbounded goroutine/thread/task spawning,
  unbounded in-memory slices/buffers/batches, missing pagination or query caps, and
  file-descriptor, socket, or pool exhaustion. See
  [capacity, bounds, and backpressure](defensive-checklists.md#capacity-bounds-and-backpressure).

### 4. Outbound (Egress and External Calls)

See [deadlines and timeouts](defensive-checklists.md#deadlines-and-timeouts),
[capacity, bounds, and backpressure](defensive-checklists.md#capacity-bounds-and-backpressure),
[secure coding overlay](secure-coding-overlay.md), and
[architecture decisions](architecture-decisions.md).

- **Granular Timeouts:** Every outbound client configures explicit DNS, TCP connect, TLS
  handshake, pool-acquisition, response-header/read, write, idle (for streams/long-polls),
  and total request timeouts — zero reliance on infinite default clients or unpropagated
  parent deadlines. Where a runtime couples phases (such as connect + TLS), verify the
  coupled cap fits the remaining operation deadline.
- **Connection Pooling & Keep-Alive:** Outbound transports and clients are constructed
  once and reused as managed singletons with tuned keep-alive, idle-connection,
  idle-timeout, and max-connections-per-host settings rather than instantiated per
  request. Confirm response bodies are drained up to a small bounded byte/time cap (or
  discarded if oversized) and closed on every exit path so connections return safely to
  the pool without leaking sockets or risking unbounded reads.
- **Client-Side Rate Limiting / Throttling:** Outbound calls to rate-limited third-party
  APIs are shaped locally via concurrency caps or token/leaky-bucket throttles before
  tripping vendor 429 bans or exhausting shared quotas. Flag process-local counters
  mistakenly treated as globally enforced across replicas. See
  [policy limits](defensive-checklists.md#policy-limits).
- **Transactional Outbox / Atomic Dispatch:** Domain database commits that must trigger
  outbound API calls, webhooks, or event emissions couple state and dispatch intent
  atomically via a transactional outbox or durable state machine — avoiding network I/O
  inside DB transactions and preventing dual-write crashes between commit and egress from
  losing side effects. Verify relays bound work and consumers remain idempotent against
  redelivery.
- **Webhook & Callback Hardening:** Inbound webhooks preserve the raw body for
  constant-time HMAC signature verification (selecting keys only from trusted context or
  validated key IDs) and enforce timestamp replay guards and deduplication before acting.
  Outbound webhooks sign payloads, bound timeouts/retries, and enforce redirect and SSRF
  protections against private, loopback, link-local, and metadata addresses.
- **Anti-Corruption Layer (ACL) & TLS:** Third-party vendor payloads, SDK structs, and
  error types are translated and validated through an explicit adapter/ACL boundary
  instead of leaking directly into core domain types. Strict TLS/mTLS certificate and
  hostname verification is enforced everywhere, with zero insecure skip-verify flags in
  production code.

### 5. Resilient Design and Cross-Cutting Observability

See [circuit breakers and load shedding](defensive-checklists.md#circuit-breakers-and-load-shedding),
[cancellation and shutdown](defensive-checklists.md#cancellation-and-shutdown),
[observability](defensive-checklists.md#observability), and
[runtime signals that reveal amplification](verification-and-chaos.md#runtime-signals-that-reveal-amplification).

- **Circuit Breakers & Fail-Fast:** Fragile external dependencies trip open to fail fast
  during sustained outages when warranted by failure-amplification or pool-exhaustion
  evidence, using contract-accurate failure classification, cancellation-safe half-open
  probes, and appropriate scoping (host/endpoint/tenant). Omit breakers (`N/A`) where
  failure amplification is absent rather than adding unjustified machinery.
- **Bulkhead Isolation:** Connection pools, worker queues, thread pools, and concurrency
  semaphores are isolated per external provider, critical path, or tenant class so one
  slow vendor, noisy tenant, or bulk background workload cannot starve core service paths.
- **Graceful Degradation, Backpressure & Load Shedding:** Under downstream saturation or
  backlog growth, the service enforces bounded queues, explicit backpressure, priority
  load shedding (dropping stale or low-priority traffic), or labeled graceful degradation
  instead of collapsing. Confirm recovery paths (retries, rebuilds, backlog drains,
  failover) are bounded so overload does not self-sustain.
- **Explicit Fail-Closed vs. Fail-Open Posture:** Security, authentication/authorization,
  tenancy, billing, policy-limit, and compliance boundaries strictly fail-closed on
  error, while non-critical enrichment or optional telemetry fails open intentionally
  with explicit labeling and bounds. Flag any cache, limiter, or fallback error that
  silently grants access or widens authority.
- **Health Probes & Failover:** Readiness and liveness checks accurately separate serving
  readiness (withdrawing before drain on shutdown) from process liveness so flaky
  downstream dependencies cannot trigger cascading restart loops. Verify bounded shutdown
  draining, lease release, and clean recovery from `SIGKILL`.
- **Observability & Trace Continuity:** Correlation IDs and distributed trace contexts
  propagate across outbound headers, async queues, webhooks, and retry attempts (kept
  separate from idempotency keys). Structured logs and bounded-cardinality metrics track
  retry counts/ratios, DLQ depth and age, circuit-breaker state, pool saturation, and
  tail latency (p95/p99), with secrets and PII allowlisted or redacted.

## Phase 3: Required Audit Report Format

Use this four-section format by default for exhaustive read-only reliability audits
unless the user specifies another output shape (for general design or change reviews, use
the optional [assessment template](../assets/assessment-template.md) instead):

### 1. Audited Boundary Inventory

List every inspected outbound client, webhook emitter/consumer, queue/worker/cron job,
database/transactional boundary, and ingress error/crash boundary with exact
`path/to/file:line` and symbol/owner. Record the inspected revision, explicit exclusions,
and material unknowns.

### 2. Coverage Matrix

Score every sub-item across all five pillars in a Markdown table using exact `file:line`
citations and separating static wiring inspection from executed runtime proof:

| Pillar | Sub-item | Status | Evidence (`file:line`) | Runtime Verification | Notes |
|---|---|---|---|---|---|
| Error Handling | Typed / Structured Errors | `Verified` / `Partial / Bypassed` / `Missing` / `N/A` | `path/to/file:line` | `reasoned_not_run` / `blocked` / `not_applicable` (`verified` only if executed) | Call-site scope or `N/A` rationale |

- **`Verified`:** Control confirmed wired and enforced across all inspected production
  call sites (`file:line` cited); static code confirmation, separate from executed runtime
  tests.
- **`Partial / Bypassed`:** Helper or partial guard exists, but one or more live call
  sites bypass, weaken, or misconfigure it (cite both helper and bypass `file:line`).
- **`Missing`:** Applicable production boundary lacks the control (`file:line` cited).
- **`N/A`:** Surface or failure mode does not exist in this architecture (brief
  justification required).

### 3. Confirmed Gaps and Failure Scenarios (Ranked P0 -> P3)

Rank every `Missing` and `Partial / Bypassed` item by consequence (`P0 Critical` ->
`P3 Low`; state likelihood separately when helpful):

- **P0 Critical:** authority, tenancy, or security breach; irreversible data or financial
  loss; silent duplicate billing; or uncontained systemic outage.
- **P1 High:** durable inconsistency, lost side effects, hung/wedged workers, or
  cascading outage on a plausible trigger.
- **P2 Medium:** bounded degradation, missing timeout/pool tuning, or observability gap
  with recoverable impact.
- **P3 Low:** structural hardening or hygiene with no active contract violation.

Include all five fields for each confirmed gap:

- **Severity & Pillar:** `P0 Critical` / `P1 High` / `P2 Medium` / `P3 Low` and pillar.
- **Location:** Exact `path/to/file:line` (and symbol; include bypassed call site and
  helper if `Partial / Bypassed`).
- **What Is Missing or Flawed:** Concrete factual summary of the observed wiring defect.
- **Production Failure Scenario:** Exact sequence leading to data corruption, duplicate
  billing, hung workers, resource exhaustion, or cascading outage.
- **Recommended Design Direction:** 1–3 concise, architecture-proportional bullets; apply
  no code edits.

### 4. Prioritized Remediation Roadmap

Present an ordered execution sequence grouped by blast-radius reduction and
implementation dependencies (for example, Wave 1 P0 invariant/wiring fixes, Wave 2 P1
transactional/idempotency/timeout foundations, Wave 3 P2 resilience and observability
hardening, Wave 4 P3 hygiene and automated fault-injection verification), noting
prerequisites and the executed checks required to mark each wave verified once
implementation is authorized.
