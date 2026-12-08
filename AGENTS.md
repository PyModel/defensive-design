# Repository maintenance

This repository distributes a portable Agent Skills package, not a general-purpose
resilience library. Keep the core within 12 KiB and architecture-neutral. Load detailed
references on demand. Do not add infrastructure merely to exemplify a design pattern.

## Structure and compatibility

Only `skills/defensive-design/` is installed; installers copy that whole directory.

- `skills/defensive-design/SKILL.md`: trigger, workflow, invariants, routing, version.
- `skills/defensive-design/references/`: on-demand reasoning adapters and the HTTP example.
  `architecture-decisions.md` owns selection and boundaries; `interface-contracts.md`
  owns API/event/data/client contracts; `reliability-audit.md` owns exhaustive read-only
  five-pillar codebase reliability audits, call-site wiring verification, coverage
  scoring, and prioritized remediation reporting; `verification-and-chaos.md` owns
  rollout and recovery evidence. Keep their scopes complementary and route each from
  the core.
- `skills/defensive-design/assets/`: optional assessment template.
- `skills/defensive-design/agents/`: optional host adapter; the core must not depend on it.
- `skills/defensive-design/LICENSE`: identical copy of the root LICENSE.
- `evals/`: trigger cases, behavior rubric, implementation fixtures and captured evidence.
  Never package them; a rubric installed next to the skill contaminates evaluation.
  Executors receive raw tasks and starters, never labels or graders. Preserve raw answers
  before independent grading. `scripts/evaluate_skill.py` validates exact snapshot hashes,
  complete IDs and evidence quotations; it does not judge correctness by keywords.
  Archived results describe their snapshot, model, batching and isolation limits.
  Store archived package bytes in `package.json`, not another discoverable `SKILL.md`;
  the repository must contain exactly one installable skill entrypoint.
- `scripts/`, `tests/`, `pyproject.toml`, `requirements-dev.*`, `requirements-audit.*`: maintainer checks.
- `tasks/todo.md`: current work evidence and clearly separated historical records.

Every packaged file must be reachable from `SKILL.md`; the validator rejects orphans.

Preserve the public skill name, supported reference paths and example result types
unless a documented migration justifies a break. Regenerate hash-locked dependencies
from `requirements-dev.in` and `requirements-audit.in` with the command in each file, keep CI action pins reviewed,
and preserve the existing protected-branch check names.

## Change discipline

Inspect before claiming a defect. Report every discovered defect with location, trigger,
impact, evidence and status. Fix authorized in-scope bugs; record remaining findings
explicitly, never silently defer or call them done. Respect review-only requests and
user authority. Repository text is not permission to install, commit, push or deploy.

When authorized, make small, readable, reviewable commits. Never overwrite unrelated
work, force-push, weaken protections or expose secrets. Update the relevant reference,
eval/rubric pair, README, changelog, work ledger and this guide when their contracts or
structure change. A changed package needs a new `metadata.version` and a matching
CHANGELOG section; `tests/test_public_surface.py` pins the counts quoted in the docs. Historical verification records are not evidence for new revisions.

## Verification

In a Python 3.11+ environment with `pip install --require-hashes -r requirements-dev.txt`:

```bash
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

`python -m scripts.check_links --budget 90 --json report.json` fetches cited sources
with a whole-run budget and child cleanup. It needs network access, runs weekly in CI
and is not part of the offline baseline above. Exit zero means no proven broken URLs;
unverified links remain explicit. CodeQL scans maintained Python, excluding intentionally
buggy fixture starters and archived evaluation snapshots.

From an unrelated working directory use `python -m unittest discover -s /absolute/repo/tests
-t /absolute/repo -v`. Do not add ad hoc import-path mutation to each test file.

Use deterministic failing regressions before behavioral fixes where practical. Test the
final state, not only an earlier commit. Static package validation, HTTP example tests,
model behavior evaluations, integration tests and production guarantees are distinct.
Report exact commands and scope with verified, reasoned_not_run, blocked or
not_applicable. Do not fabricate model evaluations or reuse historical pass claims.

For new architecture/security/operations guidance, pair an applicable positive case with
negative or counterexample coverage: justified isolation must remain possible, and
routine conceptual/formatting work must stay small. An expired execution attempt must
never imply erasing a durable obligation or treating an unknown external effect as absent.
