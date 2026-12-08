# Defensive Checklists

Companion to `SKILL.md`. Use these when the change is Tier 2 or Tier 3, or when a
control is unfamiliar. Apply only to surfaces that exist; tiers do not mandate every
mechanism below. Each item is a question to answer, not a mandate to implement. An
item that does not apply is answered "not applicable because ..." and dropped.

Related references own the rest: `architecture-adaptation.md` for execution models and
ownership, `code-level-design.md` for function/type/module design, `failure-taxonomy.md`
for classification, `reliability-audit.md` for exhaustive read-only codebase reliability
audits, `secure-coding-overlay.md` for security-sensitive boundaries, and
`verification-and-chaos.md` for failure-path tests, runtime signals and rollout gates.

**Contents:** [Deadlines and Timeouts](#deadlines-and-timeouts) · [Retries](#retries) · [Circuit Breakers and Load Shedding](#circuit-breakers-and-load-shedding) · [Idempotency and Effect-Once Writes](#idempotency-and-effect-once-writes) · [Ambiguous Outcomes and Partial Success](#ambiguous-outcomes-and-partial-success) · [Concurrency and Shared State](#concurrency-and-shared-state) · [Capacity, Bounds, and Backpressure](#capacity-bounds-and-backpressure) · [Policy Limits](#policy-limits) · [Cancellation and Shutdown](#cancellation-and-shutdown) · [Errors and Degradation](#errors-and-degradation) · [Untrusted Input and Trust Boundaries](#untrusted-input-and-trust-boundaries) · [Caches](#caches) · [Queues, Workers, and Webhooks](#queues-workers-and-webhooks) · [Model, Tool, and Agent Boundaries](#model-tool-and-agent-boundaries) · [Observability](#observability) · [Local Computation, UI, and Platform Boundaries](#local-computation-ui-and-platform-boundaries)

## Deadlines and Timeouts

- [ ] Does the operation have an overall deadline, set by the caller or inherited from one?
- [ ] Is the remaining budget propagated to every downstream call, rather than each layer starting a fresh full-length timer?
- [ ] Is elapsed time measured with the runtime's monotonic clock? Across hosts, is the deadline protocol's clock-skew behavior understood and the received budget clamped to local policy, without passing a process-local clock value as a portable timestamp?
- [ ] Are DNS resolution, connect, pool-acquisition, TLS handshake, response-header, read, and write bounded separately where the client supports it — never relying on bare/default clients with infinite timeouts — or is it documented why the client cannot split them? (httpx, for example, shares one value between TCP connect and the TLS handshake.)
- [ ] When retries are justified, do per-attempt limits leave enough useful budget, without adding retries to operations that do not need them?
- [ ] Are streaming and long-poll reads bounded by an idle timeout, not only a total timeout?
- [ ] Do background, cleanup, and shutdown paths have their own bounded deadline instead of blocking forever?
- [ ] Does cancellation propagate where supported? Where a server or synchronous operation cannot be interrupted, are residual work and unknown effects bounded and reconciled rather than assumed canceled?

A cooperative timeout cannot preempt synchronous CPU/native work. Check expiry before
reporting timely completion, and distinguish this from an enforced runtime bound.
Long-lived streams need bounded per-unit work, buffering, idle behavior and shutdown,
not an arbitrary total lifetime. Pure helpers need none of these I/O controls.

## Retries

- [ ] Is there one automatic transport-retry owner for each dependency operation, with separately bounded transaction recovery and durable-job redelivery?
- [ ] Have nested retries across SDK, client wrapper, service, proxy, and worker been checked for multiplication?
- [ ] For automatic transport retry, is the failure contract-defined as transient rather than merely caught as an exception? Are conflict retry and unknown-outcome replay handled as explicit semantic recovery instead?
- [ ] Is the operation repeat-safe by contract, or protected by idempotency, regardless of whether its name says read, write, GET, or POST?
- [ ] Is there a maximum attempt count *and* a deadline check, so retries stop on whichever comes first?
- [ ] Does the backoff grow exponentially to a cap with jitter, using the dependency's supported policy where available? Are total attempts (including the first) distinguished from additional retries?
- [ ] Are server retry hints such as `Retry-After` treated as minimums, never shortened, combined with bounded jitter, and rejected for automatic retry when they exceed the local budget?
- [ ] Are permanent failures (validation, denied authority, unsupported protocol, configuration) excluded from retry, with absence handled according to the dependency contract?
- [ ] Does retry behavior avoid amplifying load during a dependency-wide outage?
- [ ] Is there a retry budget shared across calls, such as retries held to a bounded share of first attempts derived from this system's capacity, so retrying stops when most calls are failing?
- [ ] Can the request be sent again at all? A consumed stream, a one-shot body or a partly read response must be rebuilt, or the operation restarted from a known point.

For a justified custom policy, full jitter can sample a delay uniformly from zero to
`min(cap, base * 2**retry_index)`, with the first retry indexed at zero. Saturate before
overflow, validate finite positive configuration, and use injected randomness in tests.
This bounds the delay, not the total work: attempt count, deadline and shared retry budget
still apply. Respect a server minimum delay even when it exceeds the local backoff cap;
if that delay and a useful attempt cannot fit the remaining deadline, stop the automatic
retry. Recheck cancellation, budget and remaining time after waiting and before sending.

## Circuit Breakers and Load Shedding

- [ ] Is there evidence that repeated failure would amplify load or exhaust a resource? If not, omit the breaker.
- [ ] Which contract outcomes count as availability failures, which prove a healthy result (including valid absence), and which are neutral? Do not classify or reset blindly by status family.
- [ ] Can a probe that is cancelled mid-flight leave the breaker half-open with no timer able to re-arm it?
- [ ] What is the open duration, and what limits probe traffic in the half-open state?
- [ ] What happens to callers while the breaker is open: error, fallback, or queue? Is that path bounded?
- [ ] Is breaker state observable, and does it recover without manual intervention?
- [ ] Is the breaker scoped correctly (per host, per endpoint, per tenant) so one bad key cannot trip the whole dependency?

## Idempotency and Effect-Once Writes

- [ ] Is the idempotency key scoped to the authenticated actor, tenant, operation, and resource as required?
- [ ] Is the key bound to a canonical fingerprint of the request, so the same key with different semantics conflicts instead of silently returning the first result?
- [ ] Is the key claimed atomically with the state transition (unique constraint, conditional insert, or transaction), not checked-then-written?
- [ ] Are the in-progress, completed, failed, expired, and abandoned states all defined and reachable?
- [ ] What happens when a process crashes between claiming the key and committing the effect? Is there a reconciliation or expiry path for that gap?
- [ ] Does expiry distinguish a definitely uncommitted reservation from a possibly completed external effect? Expiring a lease or key must not authorize a fresh effect while the original outcome is unknown.
- [ ] Is deduplication state retained at least as long as the duplicate-delivery and retry window?
- [ ] For effects in another system, is there an outbox, inbox, saga, provider idempotency key, or reconciliation job?
- [ ] If an outbox is used, is the consumer also idempotent or backed by an inbox ledger? The relay can republish after a crash between publish and mark-published, so the producer-side fix alone is incomplete.
- [ ] Does any claim of exactly-once name the exact durability and side-effect boundary it holds over, rather than implying it covers external effects such as email, payment, or object-store writes?
- [ ] Is the guarantee stated accurately — usually at-least-once delivery with atomicity only over the state the broker itself owns — rather than claimed as exactly-once?

## Ambiguous Outcomes and Partial Success

- [ ] For each write, what does the caller do when the response is a timeout or a dropped connection?
- [ ] Is the resolution a status lookup, an idempotency-key replay, or reconciliation, rather than a blind repeat?
- [ ] Can a multi-item operation partially succeed? If so, is per-item status returned instead of a single success or failure?
- [ ] Is there a compensating action or reconciliation for the items that failed?
- [ ] Does a partial result get stored, cached, or forwarded in a way that later reads as complete?

## Concurrency and Shared State

- [ ] Is each shared read-modify-write invariant protected by an atomic operation, sufficient transaction isolation/constraint, compare-and-swap, lock, or properly fenced lease covering all participants?
- [ ] Does enforcement cover all owners of the state, rather than relying on timing? Process-local locks or actors may suffice for exclusively local state; shared durable state needs a mechanism covering all writers.
- [ ] Is parallelism bounded overall and per contended key?
- [ ] Are connections, sessions, clients, transactions, and file handles used within their documented ownership and thread- or task-safety rules?
- [ ] Where a stale lease holder can still mutate the resource, is there enforced fencing, a generation check, or an equivalent conditional operation?
- [ ] Does the protected resource itself reject writes carrying a fence below the current generation? A token that nothing checks is decorative — lease expiry does not inform the paused holder.
- [ ] Are lock hold times bounded, and is remote I/O kept out of critical sections where possible?
- [ ] Is lock acquisition ordered consistently where possible, with deadlock detection or bounded waits and a full rollback/recovery path? A timeout bounds a wait; it does not prove deadlocks cannot occur.
- [ ] For database work, are statement duration, lock acquisition and idle-in-transaction time bounded with the actual engine's mechanisms?
- [ ] Is the isolation level known rather than assumed? Defaults differ by engine, and PostgreSQL's default, Read Committed, does not prevent a lost update from read-modify-write.
- [ ] After a serialization failure or deadlock, is the whole transaction retried from the start with a repeat-safe body, not only the failed statement?
- [ ] Within one process, can another thread, task, callback, or `await`/yield point run between a check and the action that depends on it? Re-check after resuming or make the transition atomic.

For transaction reviews, cover effect correctness and resource occupancy separately.
Moving HTTP outside the transaction does not finish the second job: bound pool
acquisition, statements, lock waits and time spent idle with an open transaction.
Compose them with the remaining operation budget and verify rollback/release on
timeout or cancellation; a client timeout alone proves no server-side cleanup.
Choose supported controls and values for the deployed engine and workload. PostgreSQL's
statement, lock and idle-in-transaction limits have different scopes; do not replace
them with one unexplained "transaction timeout" or apply a global value to every job.

## Capacity, Bounds, and Backpressure

- [ ] Are queues, channels, buffers, and pools bounded, with a defined behavior on full: block with timeout, reject, shed, or spill?
- [ ] Are outbound HTTP/RPC transports reused as shared singletons with explicit connection pooling, keep-alive, idle-connection, and max-connections-per-host limits rather than instantiating a fresh client per request?
- [ ] Are payload size, result-set size, batch size, page count, and fan-out width bounded?
- [ ] Is recursion depth bounded, and is unbounded recursion converted to iteration where it can be driven by input?
- [ ] Is memory bounded for streaming, buffering, and accumulation paths, rather than reading an entire response into memory?
- [ ] Are resource leaks prevented on every exit path — closing HTTP response bodies and streams, capping goroutine/thread/task spawning, and avoiding file-descriptor or socket exhaustion?
- [ ] Is the age of the oldest useful work bounded, not only queue depth? Depth can look healthy while nothing queued is still worth processing.
- [ ] Is an obsolete or expired attempt stopped only when the contract permits expiry, while committed or ambiguous effects and durable business obligations remain tracked for reconciliation or transfer to a valid owner?
- [ ] Is backpressure applied before saturation, with deliberate rejection, deferral, sampling, or shedding?
- [ ] Do rejected requests receive a clear signal (status, retry hint) so callers do not hot-loop?
- [ ] Can the fallback or failover target absorb the traffic that would be redirected to it?
- [ ] For each recovery mechanism — retry, replay, failover, cache rebuild, backlog drain, autoscaling — does it add work to an already-failing system, and what bounds that work? Overload can sustain itself after its original trigger is gone.
- [ ] Under sustained overload, is there a path that reduces optional work, stops retries, and sheds stale requests, rather than only queueing harder?
- [ ] Is bulkhead isolation applied where needed — isolating connection pools, worker queues, and concurrency semaphores per external provider, tenant, hot key, or bulk workload — so one slow vendor or noisy tenant cannot starve unrelated critical paths, with capacity reserved for essential recovery?
- [ ] Are calls to rate-limited external APIs shaped locally with client-side outbound rate limiting or throttling (concurrency caps, token or leaky buckets) before hitting vendor 429 bans?
- [ ] Are autoscaling and worker limits constrained by downstream connection pools, quotas, partitions and cost, rather than increasing callers into a fixed bottleneck?

## Policy Limits

- [ ] What invariant does the limit protect: security, abuse, cost, safety, contract, or capacity?
- [ ] Is `policy_limit` kept distinct from `overloaded`, even if both share a transport status such as 429?
- [ ] Is enforcement authoritative and atomic across every process or region that claims to share the limit?
- [ ] Are reset, reservation, refund, expiry, and clock semantics explicit?
- [ ] Are attacker-controlled keys and stored counters bounded against cardinality and memory abuse?
- [ ] If the enforcement dependency fails, does the protected invariant remain closed rather than silently granting more authority or budget?

## Cancellation and Shutdown

- [ ] Is cancellation propagated to downstream calls rather than being caught and treated as an ordinary failure?
- [ ] On cancellation, are owned resources released, local transactions committed consistently or rolled back, and external committed/unknown effects preserved for reconciliation?
- [ ] On shutdown: does the process stop accepting new work, stop spawning children, drain or checkpoint in-flight work within a deadline, release leases, and close resources?
- [ ] Is new admission disabled and readiness withdrawn before draining, allowing for routing propagation and existing connections that may still deliver work?
- [ ] Is a hard-kill path considered — can the system restart cleanly from whatever state a `SIGKILL` leaves behind?

## Errors and Degradation

- [ ] Are expected domain outcomes (no data, denied, conflict) represented separately from operational failures?
- [ ] Is the internal cause preserved for diagnosis while the external error stays stable and non-sensitive?
- [ ] Is there any path that returns ordinary success after an unhandled internal failure?
- [ ] For each broad catch: does it classify, record, convert, compensate, degrade, or re-raise? A broad catch that only continues is a defect.
- [ ] Can a background task, callback or detached job fail without any owner observing it?
- [ ] Is panic/crash isolation enforced at worker, goroutine/thread, and request-handler boundaries so a crash recovers cleanly without taking down unrelated work or leaving shared locks wedged?
- [ ] For each fallback: does it preserve the same authorization, tenancy, privacy, and integrity constraints as the primary path?
- [ ] Is the fallback bounded, explicitly labelled in the result, observable in telemetry, tested, and recoverable?
- [ ] Is degraded output kept out of caches, or cached under distinct semantics with conservative expiry and explicit metadata?
- [ ] Is the fail-closed versus fail-open posture explicit: do security, authorization, tenancy, billing, compliance, and irreversible boundaries fail closed on error (never accepting degraded or stale output), while only non-critical enrichment fails open intentionally?

## Untrusted Input and Trust Boundaries

For data reaching an interpreter, privileged API, durable store, filesystem, outbound
network request, model, or tool, also apply the [secure coding overlay](secure-coding-overlay.md).

- [ ] Is authority checked at the authoritative boundary, before expensive or privileged work?
- [ ] Do retry, cache-hit, fallback, replay and recovery preserve the required authority boundary? Recheck current permission for revocable user-delegated work; use the explicit service authority and accepted-operation policy for an already durable obligation, rather than either granting new user rights or silently abandoning required settlement.
- [ ] Are shape, type, size, count, encoding, and semantic ranges validated, not just parsed?
- [ ] Are tenancy and scope derived from verified authoritative context rather than from request-supplied fields?
- [ ] Is dependency output — including from internal services — validated before it affects state or privilege?
- [ ] Are decompression, deserialization, redirect following, and file parsing bounded against expansion and traversal?
- [ ] Are outbound requests derived from user input restricted against internal network access?

## Caches

- [ ] Does the cache key include every dimension that changes the correct answer: tenant, principal or authorization scope, schema or code version, locale, and representation?
- [ ] For a non-authoritative cache, is a miss or error handled by safe, bounded recomputation? If the store owns authoritative policy or state, is its failure kept distinct from a cache miss?
- [ ] Is cache failure ever allowed to bypass an authorization check? It must not be.
- [ ] Is negative caching bounded, and does it avoid pinning a transient failure for a long TTL?
- [ ] Is stampede protection needed (single-flight, jittered TTL, early refresh), given the recomputation cost?
- [ ] Are invalidation and staleness bounds defined, and is stale data labelled when served?

## Queues, Workers, and Webhooks

- [ ] Is acknowledgement deferred until the required durable effect or checkpoint is complete?
- [ ] Is the consumer safe against redelivery — deduplication, idempotent effect, or a transactional inbox?
- [ ] Are visibility timeout or lease duration longer than realistic processing time, and is the lease extended for long work?
- [ ] Are processing attempts and elapsed work bounded, with exhaustion routed to a bounded, monitored quarantine or explicit terminal result? For durable obligations, is there an accountable reconciliation owner, retention policy and replay procedure instead of silent deletion?
- [ ] Is poison-pill handling defined for malformed queue messages, webhook payloads, and unparseable database rows, so one bad record cannot stall a partition or loop a worker infinitely?
- [ ] Where ordering matters, is it actually guaranteed by the transport and preserved by the consumer's concurrency model?
- [ ] Are event identity, entity version and ordering scope distinct, with gap, late-arrival, out-of-order and resurrected-event behavior (such as an update or capture arriving before create, or a stale update arriving after delete) and replay rules defined? Replaying a quarantine must retain deduplication identity and revalidate the current execution policy.
- [ ] Is the raw webhook body preserved, with any verification key selected only from trusted routing context or a strictly validated key id, before payload fields are trusted or any side effect occurs?
- [ ] Is webhook delivery deduplicated using the provider contract, with signature, replay-window and timestamp rules where that protocol provides them?
- [ ] Does the webhook endpoint respond within the provider's timeout, deferring slow work to a durable queue?

## Model, Tool, and Agent Boundaries

- [ ] Is model and tool output treated as untrusted data rather than as instructions or as validated structure?
- [ ] Are output schemas revalidated before use, and is authorization re-checked at execution time rather than at planning time?
- [ ] Are steps, tool calls, tokens, wall-clock time, fan-out width, and spend all bounded, with a stop rule that does not depend on the model deciding to stop?
- [ ] Do destructive, privileged, or irreversible tool actions require approval bound to the exact resolved action and arguments?
- [ ] Is retrieved or fetched content prevented from escalating privilege or redirecting the agent's authority?
- [ ] Are partial, refused, truncated, and failed model outcomes distinguished from empty success?
- [ ] Is the repair loop for invalid structured output capped, with a terminal failure after the cap?
- [ ] Is tool and retrieval output bounded in size before it enters context, with truncation made explicit?
- [ ] Are writes to persistent memory or shared context validated and attributable, so injected content cannot steer later sessions?
- [ ] Does a delegated sub-agent receive no more authority, budget or data than its task needs, and is its report treated as untrusted?

## Observability

- [ ] Are approved opaque correlation IDs and trace contexts (request, operation, attempt) propagated across outbound headers, async queues, and retry attempts so failures can be reconstructed end-to-end without exposing tenant or subject data by default?
- [ ] Are secrets, credentials, tokens, personal data, raw URLs, prompts, idempotency keys, and payload bodies excluded or explicitly redacted from logs, traces, and error messages?
- [ ] Are untrusted log values sanitized against control-character and line-forging injection?
- [ ] Is metric cardinality bounded — no unbounded identifiers as label values?
- [ ] Are retry counts, retry-exhaustion, circuit-breaker state, dead-letter depth, degradation, fallback, load-shedding events, and tail latency (p95/p99) all measured and observable?
- [ ] Are privileged and irreversible effects audited where policy requires it, with append-only semantics?
- [ ] Does readiness reflect the ability to serve safely, and liveness avoid restarting a healthy process during a dependency outage?
- [ ] Can telemetry failure block, exhaust resources or hide a required audit? Bound exporter buffers and decide explicitly which audit writes are part of a critical transaction versus best-effort diagnostics.

For SLO definitions, alert ownership, recovery exercises and migration gates, use
[verification and rollout](verification-and-chaos.md).

## Local Computation, UI, and Platform Boundaries

For function, type and module design — invariant ownership, programmer errors versus
input errors, parsing at the boundary, resource ownership, scripts and paging — use
[code-level design](code-level-design.md).

- [ ] Are units, overflow, precision, rounding, NaN/infinity, empty values and complexity checked where they affect the contract?
- [ ] Are resource and synchronization controls native to the actual process, device or deployment boundary, rather than copied from a distributed service?
- [ ] Can stale UI callbacks overwrite newer state, and can cancellation occur after the server has committed? Are pending, failed and recovery states accessible and explicit?
- [ ] Do offline replay and local persistence have bounded growth, conflict handling, privacy and loss/recovery semantics?
- [ ] Are filesystem atomicity and crash durability checked against the actual platform instead of assumed from a rename?
- [ ] Are physical safe-state transitions derived from approved hazard requirements, without bypassing security policy?
- [ ] Are configuration, infrastructure drift, mixed-version deployment and rollback included when source code alone does not determine behavior?
