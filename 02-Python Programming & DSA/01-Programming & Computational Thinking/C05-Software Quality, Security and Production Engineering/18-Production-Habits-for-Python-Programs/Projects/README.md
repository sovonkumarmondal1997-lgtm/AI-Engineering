# Module 18 — Projects

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** 18-Production-Habits-for-Python-Programs  
**Directory:** Projects/  
**Runtime:** CPython 3.13 (reference patch 3.13.5)  
**Project type:** Integrated independent local engineering project  
**Status:** Project orientation and specification available; application implementation, acceptance testing, independent review and learner mastery are pending.

## 1. Start here

This directory connects the twelve Module 18 lessons to one practical project: a repeatable inventory receipt batch job. Your task is to build and defend a Python application that validates its configuration, commits business effects without duplicates, publishes a derived report safely, handles bounded transient failures and supports restart and documented recovery.

| Project | Purpose | Entry point |
|---|---|---|
| Project 01 — Idempotent Batch Job with Runbook | Apply configuration, observability, persistence, idempotency, safe writes, retries, graceful shutdown, performance measurement and operational documentation in one local program | [Full project specification](01-idempotent-batch-job-with-runbook.md) |

**Read the full specification before creating code.** It is the normative source for the exact functional contracts R01–R09, fixed input/output formats, S01–S20 expected state scenarios, six implementation milestones M1–M6, and nine mandatory acceptance gates A18-01–A18-09. This README is the orientation and navigation document, not a substitute specification or a runnable repository. No finished application, dependency lock, test suite, benchmark, release artifact, or runbook is supplied by this index. The learner creates those artifacts.

There are two distinct README files: this curriculum `Projects/README.md` explains how to study and undertake the project; the `receipt-batch/README.md` you write later must enable another person to set up, run and verify your actual implementation. The accompanying learner-created `runbook.md` describes operational recovery. Do not copy this index as either of those documents without adapting it to your real application and rehearsing the instructions.

### What you are building and why

A fictional warehouse receives records such as `receipt-001` with quantity 7. When a program commits the receipt and then fails before writing its report, rerunning it must not record quantity 7 twice. Stable operation identity and paired SQLite rows distinguish previous commits from work still to do. The report can be regenerated from verified committed database state. A program exit status, a log message and a file timestamp alone cannot establish the actual business outcome.

On completion you should independently be able to:

- Explain and implement explicit configuration precedence, validation before side effects, and stable CLI outcome contracts.
- Design a pure domain layer, persistent identity and atomic marker/effect transactions; prove same-intent replay and changed-intent conflict handling using independent row queries.
- Publish deterministic report bytes through same-directory staging, file synchronization and replacement; reconcile stale output after a commit.
- Classify failure, retry only a replay-safe simulated preflight with bounded attempts and a monotonic deadline, and test backoff/jitter without waiting in real time.
- Stop admitting new work after a cooperative stop is observed, handle an admitted unit at a safe boundary, release resources and restart from committed state.
- Emit safe structured logs and reconcile metrics, establish measured performance baselines, review dependencies and record operational release evidence.
- Write and defend meaningful tests, diagnose a controlled failure and let an independent reviewer recover the program from your runbook without intervention.

**Non-goals:** real warehouse operations, external side effects, multiple writers or hostile multi-tenant execution, distributed exactly-once delivery, cloud services, asynchronous cancellation, platform orchestration, high availability, hardware/power-loss guarantees, and advanced profiling or enterprise release automation. A local transaction is not an atomic transaction with the filesystem or an external service.

## 2. Prerequisite and lesson navigation

The specification assumes Modules 06–09 (exceptions, resource cleanup, package/environment management, testing and debugging), Module 14 (SQLite and time), Module 16 (domain boundaries), Module 17 (secure Python coding), and introductory concurrency awareness. Complete the twelve Module 18 lessons and their applicable independent mastery activities before the integrated project. Use the links below to remediate particular gaps, not to duplicate lesson content in your repository.

| Lesson | Project application | Before milestone |
|---|---|---|
| [01 — Configuration and environment files](../SC01-Configuration-Validation-and-Startup/01-configuration-and-env-files.md) | Explicit sources, typed settings and safe handling of environment values | M1 |
| [03 — Validation errors and exit codes](../SC01-Configuration-Validation-and-Startup/03-validation-errors-and-exit-codes.md) | Reject invalid requests, communicate process status | M1 |
| [12 — Configuration precedence and validated startup](../SC01-Configuration-Validation-and-Startup/12-configuration-precedence-and-validated-startup.md) | Merge, validate and report provenance before mutation | M1 |
| [02 — Safe and useful logging](../SC02-Logging-Observability-and-Metrics/02-safe-and-useful-logging.md) | Safe events, severity and stderr | M5 |
| [10 — Structured logs, correlation IDs and basic metrics](../SC02-Logging-Observability-and-Metrics/10-structured-logs-correlation-ids-and-basic-metrics.md) | Run correlation and mutually exclusive counts | M5 |
| [04 — Idempotency and repeatable jobs](../SC03-Idempotency-Safe-Writes-Retries-and-Recovery/04-idempotency-and-repeatable-jobs.md) | Stable keys, fingerprint, transaction and replay | M2 |
| [05 — Safe file writes](../SC03-Idempotency-Safe-Writes-Retries-and-Recovery/05-safe-file-writes.md) | Staging, replace, cleanup and recovery | M3 |
| [09 — Bounded retries, timeouts, backoff and jitter](../SC03-Idempotency-Safe-Writes-Retries-and-Recovery/09-bounded-retries-timeouts-backoff-and-jitter.md) | Fake-clock retry policy and failure escalation | M4 |
| [11 — Graceful shutdown and recovery from partial failure](../SC03-Idempotency-Safe-Writes-Retries-and-Recovery/11-graceful-shutdown-and-recovery-from-partial-failure.md) | Cooperative stop, persistent checkpoint and restart | M4 |
| [06 — Profiling and measuring before optimizing](../SC04-Performance-Dependencies-and-Release-Operations/06-profiling-and-measuring-before-optimizing.md) | Repeatable baseline and correctness-preserving comparison | M6 |
| [07 — Dependency upgrades and supply-chain awareness](../SC04-Performance-Dependencies-and-Release-Operations/07-dependency-upgrades-and-supply-chain-awareness.md) | Approved artifacts, lock, audit status, compatibility and recovery | M6 |
| [08 — READMEs, runbooks and release basics](../SC04-Performance-Dependencies-and-Release-Operations/08-readmes-runbooks-and-release-basics.md) | Reproducible setup, operational procedures and independent rehearsal | M6 |

The table follows the file-generation order; it does not establish an alternate prerequisite order for the module. Consult the module roadmap when studying the lessons; this project begins after all twelve have been studied.

### Readiness diagnostic (without AI)

Before implementation, explain the following in your own words and demonstrate the underlying mechanism in a disposable example. Write the results in your evidence packet, not into this curriculum README.

| Check | What you must demonstrate | If blocked |
|---|---|---|
| Configuration | Resolve default 3, TOML 4, environment 2, CLI 3; reject an empty supplied environment value even if shadowed | Revisit 01/12/03 |
| SQL transaction | Explain why two table inserts must be committed together; roll back a controlled failed unit and inspect both tables from a fresh connection | Revisit 04 and SQLite prerequisites |
| File publication | Explain the difference between replacing a complete file and a durable cross-resource transaction | Revisit 05 |
| Retry | Distinguish max attempts, per-attempt timeout and deadline; derive two capped jitter bounds | Revisit 09 |
| Shutdown | Explain which work can already be committed when a stop is observed, and why a `finally` block is insufficient for forced termination | Revisit 11 |
| Tests and logs | Write an assertion against an independent expected result, and explain why a new run ID is not a new business key | Revisit M09 and 02/10 |
| Operational readiness | Explain why a passing artifact hash and `pip check` do not establish correctness | Revisit 07/08 |

If a prerequisite fails, study it, repeat the diagnostic and record actual evidence. Do not treat this table as an automatically passed checklist.

## 3. Required environment and safe setup

Use a learner-owned, private, single-writer local workspace, an unprivileged account, a supported local filesystem and CPython 3.13. Record the exact patch, OS and architecture; select and verify the approved runtime for your environment rather than assuming all platforms behave alike. SQLite is provided through Python's `sqlite3` module; verify the actual library version. No GPU, cloud account, external API, container or network service is necessary.

| Tool or library | Role |
|---|---|
| `argparse`, `dataclasses`, `tomllib` | CLI, typed configuration and TOML input |
| `json`, `sqlite3`, `hashlib` | Strict JSON data, transactional store and fingerprints |
| `pathlib`, `tempfile`, `os` | Fixed-path access, secure staging, sync and replacement |
| `logging`, `uuid`, `datetime` | Safe correlated operational events |
| `time`, `random`, `signal` | Monotonic time, jitter and cooperative stop |
| `pytest`, `subprocess` | Approved development dependency and isolated process verification |
| `cProfile`, Git, `venv`, pip | Measurement, source identity and reproducible environment |

The runtime can use only the standard library. pytest is a development dependency, not a runtime requirement. An optional scanner must be approved and its scope and advisory freshness recorded. No implicit dotenv loader is required; `.env.example` documents non-secret policy settings. The program accepts environment injection according to the specification.

### 3.1 Bootstrap an independent repository

Create a new private `receipt-batch/` repository, distinct from the curriculum. Follow the project specification's proposed tree. Start in that new empty repository with a verified Python 3.13 interpreter, not in a shared or production directory. Use `python` below only if it points to that interpreter; otherwise select the correct executable first.

```bash
python --version
python -m venv .venv
```

Create `.venv` only when absent; do not recreate or overwrite an existing environment. Activate it with `source .venv/bin/activate` on a compatible POSIX shell or `.\.venv\Scripts\Activate.ps1` on PowerShell. If activation is restricted, use `.venv/bin/python` or `.venv\Scripts\python.exe` directly instead of changing execution policy. On Windows PowerShell invoke a relative executable with the `&` call operator if necessary. Do not use global package installation or administrator permissions.

With the intended interpreter selected, record the following:

```bash
python --version
python -m pip --version
python -c "import sqlite3; print(sqlite3.sqlite_version)"
python -c "import platform, sys; print(platform.system(), platform.machine(), sys.prefix)"
```

Review the development dependency graph and generate a complete, compatible, reviewed lock using the Module 08 workflow. Do not invent hashes. For a **pip-format** fully hashed lock with approved wheel artifacts available locally, the documented installation is:

```bash
python -m pip install --no-index --find-links ./approved-wheelhouse --require-hashes -r requirements-dev.lock
python -m pip check
python -m pytest --version
```

These installation commands are conditional: the learner or authorized operator must supply the approved wheelhouse and lock first, ensure the lock contains only reviewed artifact references and excludes unapproved URL/source entries, and use an isolated environment. If these inputs are absent, mark setup blocked or follow the approved Module 08 source procedure; never improvise a package name, bypass hashes or fall back to an unreviewed public index. `pip check` verifies declared installed dependency compatibility, not runtime behavior, absence of vulnerabilities or artifact authenticity. Retain lock digest, source provenance, versions, setup transcript and actual compatibility/scan status.

### 3.2 Prepare synthetic fixtures

From the specification, create the three exact JSON fixtures and TOML file under `fixtures/`. Use only the synthetic input defined there. Create a new private execution workspace, e.g. `scratch/demo`, outside tracked source or in an ignored scratch directory. Copy `fixtures/receipts-initial.json` to the fixed name `receipts.json` in the new workspace and optionally the reviewed `settings.toml` to its fixed name. The database and output file must not be precreated for an initial-run test. Never copy onto an existing workspace without verifying ownership, intent and state. For separate failure cases, create separate disposable workspaces; for replay or recovery, reuse only the explicitly designated scenario workspace.

Only after you implement the specified CLI are the following commands meaningful (they are not commands against a supplied application). Execute from the learner repository root using the approved environment:

```bash
python -m receipt_batch --help
python -m receipt_batch --workspace scratch/demo run
python -m receipt_batch --workspace scratch/demo run
python -m receipt_batch --workspace scratch/demo recover-report
python -m pytest -q
```

The global `--workspace` option precedes the subcommand; do not substitute arbitrary DB or output paths. Capture exit status immediately (`$?` in a POSIX shell, `$LASTEXITCODE` in PowerShell), stdout and stderr separately. Stop and investigate unexpected outcomes before the next command; this is a procedure, not an unconditional shell script. Do not infer a pass from seeing a report. Compare the exact report bytes/digest and independently reopened database rows. Repeat clean-environment setup and document failures or missing prerequisites rather than claiming success.

## 4. Architecture, contracts and implementation path

```text
validated CLI + configuration + whole manifest
                    |
          stop/admission boundary
                    |
          bounded replay-safe preflight
                    |
   per-receipt SQL transaction (marker + effect)
                    |
         verified committed-state snapshot
                    |
         render -> stage -> fsync -> replace
                    |
          explicit outcome + safe evidence

recover-report -> verify existing DB -> snapshot -> publish
                  (no receipt mutations)
```

The specification defines both the implementation contract and the normative expected state. The database is authoritative; the report is derived. A valid run can commit earlier units before a later unit fails. A report export can fail after every database unit commits. `recover-report` restores the report from verified committed state, but does not finish unprocessed input. A same-key/same-payload replay is a no-op; a same-key/different-payload request conflicts, whereas a distinct key with equal quantity is new intent. Keep code responsibilities separate so you can test pure validation, real SQL and real file publication without relying on one giant end-to-end test.

### Implementation milestones

Use Section 8 of the [specification](01-idempotent-batch-job-with-runbook.md) for complete instructions. Plan evidence before each milestone; do not optimize or implement optional features while a mandatory behavior is failing.

| Milestone | Build and verify | Required evidence before moving on |
|---|---|---|
| M1 — Contracts, configuration and pure domain | Immutable settings, source precedence, bounded strict parsing, whole-input validation and startup gate | A18-01 expected/actual state, precedence matrix, pure tests and contract notes |
| M2 — Transactions and idempotency | Persistent marker/effect constraints, digest plus quantity comparison, explicit SQL transaction and rollback | A18-02–04 ordered row sets from separate connections/processes, rollback trace, schema ADR |
| M3 — Report publication and recovery | Deterministic renderer, same-directory staging, sync/replace, owned cleanup, read-only recovery export | A18-05–06 exact report digests, old-byte preservation, recovery state matrix |
| M4 — Retry and interruption | Single replay-safe preflight adapter, bounded controller, injected clock/sleep/jitter, cooperative stop | A18-07 traces, exact attempt/allowance/wait values, stop/restart tests |
| M5 — Operational evidence and integration | Structured events, run IDs, counters, subprocess CLI, output failure and sentinel protection | A18-08 safe logs, independent metric reconciliation, integration and cleanup evidence |
| M6 — Measurement, dependency and release | Comparable baseline, reviewed lock, clean-environment regression, README, runbook, release packet and operator rehearsal | Raw benchmark samples, artifact identity, regression results, A18-09 independent operator record or blocker |

Use the exact expected states S01–S20 in specification Section 9.2. R01–R09 are functional/operational requirements, A18 identifiers are mandatory acceptance gates, and S identifiers are scenarios. They are not interchangeable. A failed gate requires revisiting its milestone and rerunning relevant regressions.

### Small orientation oracle (expected, not executed application results)

| Scenario | Marker/effect counts | Total quantity in DB | Report | Exit |
|---|---:|---:|---|---:|
| S01 invalid startup, fresh | DB absent | — | Absent | 2 |
| S02 initial receipts 7 and 5 | 2/2 | 12 | H2, 150 bytes | 0 |
| S03 repeat same manifest | 2/2 | 12 | Same H2 | 0 |
| S04 changed payload for existing key | 2/2 | 12 | H2 unchanged | 2 |
| S09 extension commits but known pre-replacement failure | 3/3 | 19 | Old H2, stale | 1 |
| S10 recover report from S09 | 3/3 | 19 | H3, 189 bytes | 0 |
| S12 stop between first and second receipt | 1/1 | 7 | Absent | 3 |
| S13 restart S12 with original manifest | 2/2 | 12 | H2 | 0 |

These rows are a selected subset of the specification. Use its complete state matrix, literal fixtures and hashes as your independent oracle. Exit 0 requires verified intended behavior, exit 2 signals invalid input or conflict (earlier units may already be committed on conflict), exit 1 signals operational failure, and exit 3 is the project's handled-stop convention. An abrupt termination may give a different status or no terminal event. Do not generalize the 0/1/2/3 policy to all programs.

## 5. Safety, resource limits and operational discipline

Keep the experiment in authorized disposable local directories. Reject symlinks and unexpected target types, avoid arbitrary filenames and shell commands, and never use a real database, production log, real credential or live service. Use fixed synthetic input and test-only narrow fault injection; do not add a fault command to the ordinary CLI. Inspect after exclusive ownership is established. Do not delete a database, SQLite sidecars, shared files or unrelated temporary files to make a test pass. Preserve an inconsistent database and escalate. File ownership and containment checks do not make a hostile shared directory safe.

| Resource or boundary | Binding limit or rule from specification |
|---|---|
| Configuration file | 8 KiB UTF-8 TOML; explicit precedence; reject unknown or invalid supplied values |
| Input manifest | 16 KiB UTF-8 JSON, 1–100 valid receipts; no duplicate keys or Boolean quantities |
| Receipt identity / quantity | ASCII key up to 32 characters, integer quantity 1–1000; reject changed intent |
| Persisted state / output | At most 1000 distinct keys; total quantity ≤ 1,000,000; report ≤ 128 KiB |
| Retry | 1–5 attempts, 1–1000 ms attempt timeout, 1–5000 ms per-unit retry deadline, configured capped delays; no blanket retry of transaction or publisher |
| Shutdown | 0–5000 ms cooperative budget from first observation; default 2000 ms; do not extend it on repeated requests |
| Telemetry | Explicit finite field allowlist and bounded event count/size; run IDs are not metric labels; define and test concrete caps (spec suggests 1200 lines, each ≤ 2048 bytes) |
| Resource ownership | One running process per workspace; close owned connection/file handles and clean only owned staging; finite lock wait and test timeouts |

The nominal upper preflight allowance for 100 units is 100 × 5 s = 500 s at the maximum policy, or 40 s at the default 400 ms deadline, excluding other work. Neither is a hard process-time guarantee. The operation must cooperate with its allowance and shutdown flag; blocking OS calls can overrun it. Do not use real waits to demonstrate retry limits in unit tests. Stop if uncertain commit, schema mismatch, corrupt state, unresolved cleanup or authorization issues occur. Use the specification's recovery decision table, not destructive reset instructions.

No real secrets are needed. Never record complete environment dumps, raw SQL parameters, raw input or uncontrolled exception strings. Use a synthetic sentinel to verify exclusion from public streams and sanitized evidence. Preserve the original cause privately when appropriate, without exporting sensitive context. Keep `.venv/`, `.env`, scratch state, raw logs, database/sidecar files and generated reports out of version control. Version only reviewed synthetic fixtures, source, dependency records and sanitized evidence.

## 6. Testing, verification and independent recovery

Start with exact expected states, then implement. Test the domain parser with independent fixtures; use pytest `tmp_path` for isolated real database/filesystem integration, scoped `monkeypatch` and injected clocks for controlled faults. Use `sys.executable`, argument lists, `shell=False`, explicit cwd/env, captured output and finite timeouts for subprocess tests. Inspect actual persistent state through a fresh connection, not only application return values. Test both normal and optimized Python (`-O`) execution where specified; input validation must not depend on assertions.

Use the [test plan and acceptance matrix](01-idempotent-batch-job-with-runbook.md#9-proposed-test-plan-fault-injection-and-acceptance-gates) for complete case requirements. Include invalid final manifest item, duplicate/replay/conflict, failure between both table inserts, failure before replacement, restart, retry exhaustion, stop before commit, and output delivery failure after commit/publication. Test real adapters alongside narrow doubles; do not replace the entire transaction or publisher with a fake that reports success. Run an unchanged relevant test against a deliberately introduced defect in a disposable copy, restore the implementation and rerun. No pass count, coverage percentage or scanner result substitutes for state-based assertions. Advanced mutation tools, fuzzing, property-based and CI architecture belong to designated modules; apply relevant invariant and boundary reasoning now without claiming those tools were executed.

### Mandatory acceptance tracker

All nine original gates are required. The following is a blank progress tracker. `NOT RUN` means no executed learner evidence, not failure or pass. Only update statuses in your own evidence record after execution. See the full specification for detailed subcases and proof obligations.

| Gate | Required outcome | Minimum evidence | Status |
|---|---|---|---|
| A18-01 | Invalid startup creates no output or DB effect; existing state preserved | Precedence matrix, exit 2, paths/rows/bytes before and after | NOT RUN |
| A18-02 | Initial commit and replay yield exactly one effect per key | Independent row sets across processes, H2, exact replay | NOT RUN |
| A18-03 | Same key with changed payload is rejected | Exit 2, conflict reason, prior committed state and no changed effect | NOT RUN |
| A18-04 | Failure before commit rolls back both tables for the failed unit | Narrow fault trace and reopened row sets | NOT RUN |
| A18-05 | Known no-effect replacement failure preserves old bytes and removes owned temp | Old/new digest, directory listing, exit 1 | NOT RUN |
| A18-06 | Rerun or recovery regenerates report from verified DB without duplicate effects | Cross-process row sets and exact recovered digest | NOT RUN |
| A18-07 | Bounded retries, no permanent-error retry, exhaustion and deadline behavior | Fake-clock calls, timeout allowances, sleep trace and cause | NOT RUN |
| A18-08 | Logs are safe and counts reconcile | Safe JSON events, sentinel exclusion, exact unit partition and independent DB evidence | NOT RUN |
| A18-09 | Independent reviewer completes recovery using runbook | Attributed setup/recovery transcript, exact rows/hash/status and disposition | NOT RUN |

Use `PASS`, `FAIL`, `BLOCKED` or `NOT RUN` in your actual evidence. Record expected versus actual separately, along with revision, environment, test command, initial state, fault, raw evidence location, date, reviewer and remediation. If a case is skipped or a required scanner is unavailable, record why; do not treat it as passed. Preserve failing test output rather than changing the oracle to match a defect.

### Independent operator drill (A18-09)

Read [Section 11 of the specification](01-idempotent-batch-job-with-runbook.md#11-operational-runbook-and-independent-reviewer-rehearsal). Build the learner-owned `tools/prepare_recovery_demo.py` helper that refuses existing target directories and injects one known pre-effect replacement error through the actual adapters. The prepared state must have three committed rows in each table (7, 5, 7; total 19), the older H2 report (total 12), exit 1 and no owned staging residue. The reviewer performs the clean setup and smoke test in a separate workspace, then creates the new reviewer workspace through the helper.

After the program is implemented and the documented preparation succeeds, the reviewer follows the learner runbook to independently verify state, invoke `python -m receipt_batch --workspace scratch/reviewer-01 recover-report`, check exit 0, exact H3 (189 bytes), zero receipt mutations, and cleanup. Repeat recovery and compare exact bytes/rows, then replay the stored extension only after confirming intended identity. The full drill defines when to stop and escalate. Do not manually fabricate the stale report or edit database rows to pass. If the reviewer is unavailable, self-rehearse but mark A18-09 blocked or not run. Independent verification cannot be replaced by an AI-generated transcript or the author's own execution.

## 7. Submission and navigation to learner artifacts

The [project specification](01-idempotent-batch-job-with-runbook.md) defines the exact proposed implementation tree. The files below are **to be created in your separate learner repository**, not additional original curriculum files. The links to specification sections explain what to create; do not expect nonexistent learner files to open from this index.

| Artifact to create | Navigation to requirements |
|---|---|
| `receipt_batch/`, `tests/`, `fixtures/`, `tools/` | [Architecture and responsibilities](01-idempotent-batch-job-with-runbook.md#4-proposed-architecture-and-boundaries) and [test plan](01-idempotent-batch-job-with-runbook.md#9-proposed-test-plan-fault-injection-and-acceptance-gates) |
| `docs/test-plan.md` | [Test design, isolation, fault matrix and acceptance](01-idempotent-batch-job-with-runbook.md#9-proposed-test-plan-fault-injection-and-acceptance-gates) |
| `docs/architecture-decision.md` | [Architecture and boundaries](01-idempotent-batch-job-with-runbook.md#4-proposed-architecture-and-boundaries) and [submission requirements](01-idempotent-batch-job-with-runbook.md#12-required-deliverables-and-assessment) |
| `docs/security-checklist.md` | [Observability, security and resource contracts](01-idempotent-batch-job-with-runbook.md#7-observability-security-and-resource-contracts-r08-r09) |
| `docs/release-checklist.md`, `requirements-dev.lock`, `.env.example`, `.gitignore` | [Submission requirements](01-idempotent-batch-job-with-runbook.md#12-required-deliverables-and-assessment) and specification Section 10 (performance and release verification) |
| `README.md`, `runbook.md` | [Operational runbook and independent reviewer rehearsal](01-idempotent-batch-job-with-runbook.md#11-operational-runbook-and-independent-reviewer-rehearsal) |
| `evidence/` | [Required deliverables and assessment](01-idempotent-batch-job-with-runbook.md#12-required-deliverables-and-assessment) |

Use the approved shared standards in the stage's `00-Shared_Standards_and_Templates/` directory when available: `project-readme-template.md`, `test-plan-and-edge-case-template.md`, `architecture-decision-record-template.md`, `security-and-data-handling-checklist.md`, `code-review-checklist.md`, `completion-evidence-template.md`. These are curriculum references, not bundled files in this project directory. If unavailable, use the required minimum evidence fields in the specification provisionally and record the missing approval requirement.

Suggested evidence organization (learner-created, optional filenames, not new curriculum files):

| Evidence record | Contents |
|---|---|
| `environment.md` | OS, architecture, interpreter, SQLite, pytest/pip, reviewed lock and installation/scan status |
| `acceptance.md` | A18 gate, scenario, expected versus actual, status, evidence reference, date and reviewer |
| `state-and-recovery.md` | Before/after rows, expected/actual report SHA-256, trace, cleanup, restart and recovery point |
| `retry-and-shutdown.md` | Fake-clock timeline, attempt allowances, stop boundary and actual result |
| `telemetry-and-security.md` | Sanitized event sample, metric reconciliation, sentinel checks, residual risks |
| `performance.md` | Raw repeated samples, workload, environment, baseline/candidate equivalence, trade-off and decision |
| `operator-review.md` | Independent commands, results, confusion/blockers, disposition and remediation |
| `independent-defence.md` | AI assistance record, unseen cases, independent reasoning, changes and regression outcomes |

Use approved templates instead where they define a different organization. The learner's final packet includes the real source revision, exact dependency versions and hashes, fixture files, test plan, actual execution results with skips/limitations, decisions, operational documents, release checks and reviewer record. Do not include fabricated measurement results or copied expected values as actual observations. A performance report may conclude no optimization is justified. A release candidate is not eligible if a mandatory gate fails, is unsafe or lacks evidence.

## 8. Independent work and progression

Design interfaces, schema, transaction boundaries, oracles and retry timelines without AI before asking for assistance. Implement the domain parser, one real transaction integration test, one fake-clock retry test and one recovery test independently, as required by the specification. AI may then help explain or review, but inspect every diff, preserve independent test oracles, authorize only safe commands and rerun verification. Never send secrets, production state or unrestricted execution permissions to an AI tool. Do not accept skipped assertions, widened exception catches, artificial green tests, or whole-adapter mocks as substitutes for correctness.

Complete the specification's first two independent extension challenges (C1 changed order and identity; C2 stop/recover/resume) in isolated variations; C3 retry-budget boundary and C4 versioned report contract are reviewer-selected transfer/remediation challenges. Do not overwrite the original contract or acceptance tests. For final defence, close AI tools, explain the mechanisms in your own words, predict outcomes of an unseen valid fixture, invalid boundary and controlled failure, and implement or diagnose a focused change before rerunning regression tests. Record actual evidence. A numerical score cannot excuse a missing mandatory gate or unsafe behavior.

The specification provides a provisional rubric (25 correctness/test reasoning, 20 debugging, 20 defensive security, 20 reliability/recovery, 15 evidence/independent explanation; suggested 80/100 plus all nine gates and critical safety/accuracy requirements). Approved module/stage governance takes precedence. Do not declare mastery from document generation or reading, a self-assigned score, or tests that have not run. Use the forthcoming module completion policy and practice questions after completing the project. The module-level README, completion gate, practice questions and module roadmap are separate original curriculum entries; this index does not supply or finalize them. If a required tool, independent reviewer, acceptance result or governance requirement is missing, record the blocker and remediate before claiming completion.

**Next learner action:** open [Project 01](01-idempotent-batch-job-with-runbook.md), complete the readiness diagnostic, create the authorized learner repository and begin M1 with independent test oracles. Do not start the next module on the basis of generated documentation alone.
