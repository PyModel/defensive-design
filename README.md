# Defensive Design

[![verify](https://github.com/PyModel/defensive-design/actions/workflows/verify.yml/badge.svg)](https://github.com/PyModel/defensive-design/actions/workflows/verify.yml)

An architecture-neutral agent skill for **the smallest evidence-backed protection**
against failures that can violate a real contract. It works at every level, from a
single function or type to modules, applications and distributed systems. It adapts to libraries, CLIs, local
and mobile apps, services, streams, data pipelines, infrastructure, embedded components,
and agents without prescribing their implementation stack.

It combines the responsibilities of a **Senior Software Architect, Staff Engineer and
Engineering Manager**: choose justified boundaries, enforce contracts, verify failure
paths, and make delivery and operational ownership explicit. Version **1.7.0** keeps that workflow within a 12 KiB task-first core and adds an on-demand
five-pillar read-only codebase reliability audit with call-site wiring verification,
alongside architecture/security/operations references, reproducible behavior evidence,
implementation fixtures and bounded maintenance tooling. It preserves the portable
skill name and existing reference paths.

## Use and install

The skill itself is Markdown. It does **not** require Python, HTTPX, a database, a cloud,
or a particular agent provider. It uses the [Agent Skills format](https://agentskills.io/specification).
Format portability is not a claim that every host/model combination has been tested.

```bash
npx skills add PyModel/defensive-design
```

The installable package is [`skills/defensive-design/`](skills/defensive-design/). The
installer discovers it there and copies only that directory, so evaluation rubrics,
maintainer scripts, tests and work ledgers are never installed. Alternatively, copy
`skills/defensive-design/` into a skill directory your host supports, keeping `SKILL.md`,
`references/`, `assets/` and `LICENSE` together. The optional `agents/openai.yaml`
adapter is not required by the core workflow.
Verify the host's current installation and invocation conventions. To test an unmerged
change, use the exact review-branch checkout rather than assuming the default installer
selects that branch.

Example requests:

```text
Use $defensive-design to review this code. Report findings only; do not edit.
Use $defensive-design to run a read-only five-pillar codebase reliability audit and verify actual call-site wiring.
Use $defensive-design to design safe recovery without changing our architecture.
Use $defensive-design to compare architecture options against our workload, team and production constraints.
Use $defensive-design to implement this fix and its regression tests. Do not deploy.
```

Explicit invocation supports a minimal review even for pure helpers. Routine spelling,
renaming and trusted-fixture edits do not automatically warrant a defensive audit.
Consequence determines depth; a critical pure calculation does not thereby need retries.

## What changes in the workflow

| Decision | Behavior |
|---|---|
| Scope and evidence first | Distinguish review, design, implementation and incident work. Inspect contracts and code; report unknowns and conflicts instead of inventing repository facts. |
| Adapt before prescribing | Identify state ownership, authority, lifecycle, consequence and resource bounds. Reuse native facilities; justify every extra mechanism. |
| Choose architecture by evidence | Separate code organization, deployment topology and state patterns. Compare the existing design and simpler alternatives against measurable quality, cost and ownership needs. |
| Preserve meaningful outcomes | Keep result, cause, effect certainty, policy and retry decisions separate. A timeout may follow a committed effect. |
| Bound recovery | Control retries, queues, stale work, fallback and reconciliation without causing secondary overload. |
| Preserve durable obligations | Stop expired attempts without forgetting committed or uncertain effects. Restore and replay account for payments and other effects outside the restored database. |
| Establish release readiness | State assumptions, tradeoffs, blast radius, mixed-version compatibility, user-outcome signals, release/recovery gates and accountable owners. |
| Respect execution semantics | Local locks may be correct; streams may be long-lived; cooperative cancellation is not CPU preemption; physical safe states follow approved hazard requirements. |
| Prove only what was checked | Record actual commands and scope. Package structure, HTTP example tests, model evaluations and production behavior are distinct evidence. |

## Package map

| Path | Purpose |
|---|---|
| [SKILL.md](skills/defensive-design/SKILL.md) | Concise workflow, trigger metadata, invariants and on-demand routing |
| [Code-level design](skills/defensive-design/references/code-level-design.md) | Invariant ownership by level, programmer versus input errors, boundary parsing, resource ownership, numbers/time/text |
| [Architecture adaptation](skills/defensive-design/references/architecture-adaptation.md) | Capability profile and context-specific decisions without a fixed architecture |
| [Architecture decisions](skills/defensive-design/references/architecture-decisions.md) | Quality scenarios, conditional pattern choices, dependency/state ownership, data tradeoffs and decision records |
| [Interface contracts](skills/defensive-design/references/interface-contracts.md) | API/event/schema evolution, async operations, concurrency, cache consistency and web/mobile/offline state |
| [Assessment template](skills/defensive-design/assets/assessment-template.md) | Optional findings, implementation slices, evidence, migration and rollback record |
| [Failure taxonomy](skills/defensive-design/references/failure-taxonomy.md) | Multi-axis result/cause/effect model and repeat-safety decision |
| [Defensive checklists](skills/defensive-design/references/defensive-checklists.md) | Controls selected by actual failure surfaces |
| [Reliability audit](skills/defensive-design/references/reliability-audit.md) | Read-only five-pillar codebase reliability audit, call-site wiring verification, coverage matrix and P0–P3 remediation roadmap |
| [Security overlay](skills/defensive-design/references/secure-coding-overlay.md) | Trust boundaries, sinks, authority, data and build security |
| [Verification and rollout](skills/defensive-design/references/verification-and-chaos.md) | Failure-path test catalogue, signals, permission-gated fault injection and recovery |
| [Primary sources](skills/defensive-design/references/sources.md) | Reviewed rationale and applicability limits |
| [HTTP example](skills/defensive-design/references/resilient_http_example.py) | Illustrative Python read-only client, not a mandatory dependency |
| [Evaluation guide](evals/README.md) | Maintainer-only: static checks versus actual agent behavioral evaluation (not installed) |
| [Maintenance guide](AGENTS.md) | Contribution, evidence and compatibility discipline |
| [Changelog](CHANGELOG.md) | Revision changes and migration notes |

Architecture coverage includes cohesive modules/modular monoliths, layered and vertical
slices, ports/adapters and clean/onion boundaries, independent services, queue/workers,
event-driven collaboration, CQRS, event sourcing, local transactions/outbox/inbox/sagas,
serverless, pipelines and extension isolation. These are conditional options, not a
claim to enumerate every architecture or a requirement to combine them. Details load
only when the changed surface needs them.

## Maintainer verification

Only the executable example and package checks need Python 3.11+. Use a reviewed,
isolated environment and the [test requirements](requirements-dev.txt):

```bash
python -m pip install --require-hashes -r requirements-dev.txt
python scripts/validate_skill.py
python scripts/verify_reference.py
python -m unittest discover -s tests -v
python scripts/mutation_check.py
python -m ruff check scripts skills tests
python -m mypy scripts tests
python -m mypy --strict skills/defensive-design/references
python -m compileall -q scripts skills tests
git diff --check
```

The package validator checks Agent Skills and documented host metadata rules, local
links (inline, reference-style and HTML), heading anchors, that every packaged file is
reachable from `SKILL.md`, the host adapter schema, and the evaluation corpus: matching
IDs, rubric polarity, duplicate prompts and a 20% negative-case floor. The core has a
12 KiB project budget; the full references load only for relevant tasks. It also requires a
CHANGELOG section for the packaged version and rejects hidden format characters in
packaged files. Repository docs are taken from the git-tracked set. It uses safe
YAML with duplicate-key rejection and does not fetch links or execute examples from docs.
It is a project validator, not a complete Markdown parser or model evaluator.

The 60 HTTP reference checks cover bounded and slow-drip reads, per-attempt and
operation deadlines, retry classification and budgets, cancellation, breaker transitions,
input validation, JSON nesting and telemetry. `scripts/mutation_check.py` removes each
of 18 defensive controls in turn and fails if any removal goes undetected. Separate deterministic tests cover
late synchronous parsing/cleanup at the deadline and malformed package fixtures.
Seeded generative tests check parser, identifier, JSON-depth and link-confinement
properties over thousands of inputs, and a surface test pins the documented package
paths and `FetchStatus` values.
The reference rejects late completion but cannot preempt blocking CPU/native work.
DNS, TLS, proxies, real provider behavior and application-specific transport/logging
policies remain caller-owned integration boundaries.

CI retains the `Reference regression checks (3.11)` through `(3.15)` job names,
uses a hash-locked test baseline, runs Ruff and mypy, and separately exercises minimum HTTPX 0.27.0 and a bounded
latest-0.x compatibility canary. Action revisions are pinned; verification uses read-only token access,
credentials are not persisted, and job durations and artifact retention are bounded.
The source snapshot and environment artifact identify what actually ran. Pinning does
not constitute a supply-chain audit; operating-system runners remain managed images.
A separate `audit` workflow runs a hash-locked `pip-audit` on both locks on every change and weekly;
it reports known advisories and is no defense against a malicious package. A separate pinned `CodeQL (Python)` job uses security-extended analysis for maintained
Python code, with only the security-event upload permission added. Intentionally faulty
fixtures and archived evaluation snapshots are excluded. A weekly `links` workflow runs
`python -m scripts.check_links --budget 90 --json report.json` against cited sources
with bounded child processes and explicit verified/broken/unverified outcomes; exit zero
means no proven dead links. It is not required because it depends on other sites. Report
vulnerabilities as described in [SECURITY.md](SECURITY.md).

The corpus has **106 cases: 82 positive, 24 negative**, including five-pillar read-only
reliability audits, architecture selection, API/event evolution, identity and build
boundaries, durable recovery, and Go, Rust, TypeScript, Java, C, Python and Kubernetes
code-level cases. CI checks its structure, not agent
quality. The [evaluation guide](evals/README.md) includes executable implementation
fixtures, a model-independent evidence harness, complete captured answers, independent
grades, trigger decisions and a no-skill comparison. It states the evaluated host and
actual limitations; format portability is not a cross-model performance claim.

### Context efficiency

The 1.6.1 core is **12,093 bytes and 1,403 whitespace-delimited words**, down from
16,097 bytes and 2,121 words in 1.5.0. With `tiktoken==0.12.0`, its `o200k_base` count
fell from **3,156 to 2,375 tokens** (24.7%); `cl100k_base` fell from 3,178 to 2,388.
These are exact counts for named public encodings, not measured runtime cost or the
host model's undisclosed token accounting. Routing preserves detailed references while
avoiding unconditional loading. See the [captured measurements](evals/results/1.6.1/efficiency.json).

### Observed behavior

The initial 1.6.0 candidate passed **97/100** authored cases versus **87/100** for a
no-skill baseline under the same host/model conditions. Independent graders saw
anonymous answer variants; no critical unsafe recommendation was found. The three
skill misses were material omissions, retained in the evidence and used to refine
image-converter restrictions, pagination tests and database timeout guidance. A first
eight-case refinement check scored 7/8; after making collection boundaries explicit
in the core, a fresh check of the exact final 1.6.1 package passed **8/8**, including
all three affected cases and mixed positive/negative regressions.
Metadata-only selection matched all 78 positive and 22 negative labels; this is not
a measurement of native host routing. Both arms passed the payment and export
implementation fixtures, so those fixtures do not establish a comparative advantage.
See the [evaluation record](evals/README.md) for exact snapshots, the final targeted
recheck, captured answers, executable evidence and limits. CI validates archived
evidence consistency without rerunning models or claiming fresh behavior scores.

From another directory, tests support an explicit repository top level:

```bash
python -m unittest discover -s /absolute/repository/tests -t /absolute/repository -v
```

## Upgrade and rollback

Version 1.7.0 preserves all previous package paths, `FetchStatus` result types, and
protected CI check names. It adds the on-demand `references/reliability-audit.md`
five-pillar read-only audit workflow, strengthens core call-site wiring verification
within the 12 KiB budget, closes outbound, panic-isolation, anti-corruption-layer,
monotonic-state, and observability gaps in sibling references, aligns
`assets/assessment-template.md` severities with `P0`–`P3`, and adds six paired
evaluation cases (bringing the corpus to 106 cases). No application schema or
infrastructure migration is introduced, and this revision does not claim a fresh
1.7.0 model behavioral evaluation; the 1.6.1 efficiency and behavior records remain
scoped to 1.6.1.

Version 1.6.2 preserves package paths, result types, and CI check names. The HTTP
reference now rejects HTTPX authentication flows before I/O. Use a static
authorization header on the fixed-origin client when suitable; challenge-based
authentication needs a separate, explicitly bounded design.

Version 1.6.0 preserves all supported paths and result types, condenses the core, adds
evaluation/maintenance tooling and caps HTTP pool acquisition by the remaining operation
budget. Existing check names and hash-locked application/example dependencies remain
unchanged. The tests package now supports explicit top-level discovery from any working
directory. No application schema or infrastructure migration is introduced.

Version 1.5.0 is an additive guidance update: it preserves every previous package path
and `FetchStatus` value and adds two on-demand references. The Python HTTP example,
application dependencies and protected CI check names are unchanged. The offline URL
property test now ignores host proxy/CA environment settings, which otherwise made it
fail before any request was sent. The work ledger separates new verification from
historical claims; the expanded corpus is not itself a full model-evaluation result.

Version 1.4.0 changes no package path and no `FetchStatus` value. It adds guidance on
fail-soft defaults, detached-task errors, cleanup masking, shell scripts, time, paging,
database transactions, transport-phase retry safety, test integrity and the agent's own
actions. In the illustrative HTTP example the default pool timeout is now half the
per-attempt timeout, a `pool_timeout_s` equal to `per_attempt_timeout_s` raises
`ValueError`, and a Retry-After above the local limit is returned to the caller instead
of dropped. No tag exists yet for any version; until one is published, pin an install
to a reviewed commit.

Version 1.3.0 moves the installable package to `skills/defensive-design/`. The skill
name, the install command, and every path inside the package (`references/…`,
`assets/…`, `agents/…`) are unchanged; only repository-level paths gained the
`skills/defensive-design/` prefix. Manual installs should copy that directory. The
release also adds `references/code-level-design.md`, the `contract_violation` cause, a
surface-to-reference routing table, 15 evaluation cases (12 cross-language), and fixes to the
illustrative HTTP example (per-attempt total timeout, deadline-aware Retry-After, breaker
accounting, explicit JSON nesting bound, stricter header and text parsing). Run the
relevant host's trigger and behavior evaluations before broad adoption. No application
schema, infrastructure or data migration is introduced.

Rollback the package to the previous reviewed revision or revert the upgrade commits.
Version 1.2.0 remains a valid rollback target; reverting past 1.2.0 also restores the
known late-completion defect in the HTTP example.

## License

MIT. See [LICENSE](LICENSE).
