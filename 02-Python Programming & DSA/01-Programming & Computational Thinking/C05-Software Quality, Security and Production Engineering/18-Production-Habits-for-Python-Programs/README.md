# Module 18 — Production Habits for Python Programs

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Module:** 18-Production-Habits-for-Python-Programs  
**Directory:** Module root  
**Runtime baseline:** CPython 3.13 (reference patch 3.13.5)  
**Level:** Foundation to intermediate, following core Python, testing and defensive programming  
**Estimated study workload:** 24–38 hours (roadmap estimate; allow additional time for independent implementation, remediation and reviewer availability).

## 1. Start here

This module is about making an ordinary Python application reliable to operate: it starts with explicit validated settings, communicates failures, produces useful and safe operational evidence, limits resource consumption, avoids duplicate business effects, survives recoverable interruption and provides a documented way to restart. It builds on the programming foundations of the stage and on Modules 09 and 17 in this category. The emphasis is not on memorizing tools, but on designing and verifying application behavior at real boundaries such as a file, database, command-line interface or dependency.

**First action:** complete the readiness diagnostic in Section 3, then open [File 01 — Configuration and environment files](SC01-Configuration-Validation-and-Startup/01-configuration-and-env-files.md). Use Section 4 to navigate the remaining lessons. Read the project orientation before beginning the integrated build, but implement the project only after studying all twelve topic files.

| Navigation | What you will find |
|---|---|
| [SC01 — Configuration, Validation and Startup](SC01-Configuration-Validation-and-Startup/) | Configuration resolution, validation, error contracts and resource initialization |
| [SC02 — Logging, Observability and Metrics](SC02-Logging-Observability-and-Metrics/) | Safe diagnostic events, correlation and bounded measurement |
| [SC03 — Idempotency, Safe Writes, Retries and Recovery](SC03-Idempotency-Safe-Writes-Retries-and-Recovery/) | Transactional replay, safe publication, bounded failures and restart |
| [SC04 — Performance, Dependencies and Release Operations](SC04-Performance-Dependencies-and-Release-Operations/) | Measured optimization, reviewed upgrades and operational documentation |
| [Projects/README.md](Projects/README.md) | Project orientation and required evidence |
| [Project 01 specification](Projects/01-idempotent-batch-job-with-runbook.md) | Normative project contracts, milestones and acceptance scenarios |
| [Module completion gate](completion-gate.md) | Scheduled supporting file: consult when available; governs completion |
| [Practice questions](practice-questions.md) | Scheduled supporting file: independent retrieval and applied reasoning |
| [Module roadmap](roadmap-Production-Habits-for-Python-Programs.md) | Scheduled supporting file: sequencing and learning progression |

The last three links are reserved for their original scheduled files; if they have not yet been supplied, use this README and the existing project specification to orient yourself, but do not certify module completion. Store the files in their original directories for the relative links to work. This curriculum README is distinct from the project index and from the application README you will author.

## 2. Outcomes, boundaries and original structure

By the end, demonstrate that you can:

- Define configuration ownership, precedence, typed settings, required values and safe diagnostics; reject invalid startup before opening mutable resources.
- Establish a documented input/output, exception and process-exit contract; keep machine-readable output separate from diagnostics.
- Configure appropriate logging and emit structured, correlated events with bounded, meaningful counts and duration measurements without leaking secrets.
- Design stable business identifiers, detect changed intent, commit a marker and an effect atomically within a database, and explain why a new execution identifier must not trigger another effect.
- Publish complete derived files safely, distinguish atomic visibility from durability and recover an outdated report from committed state.
- Bound retry attempts, individual timeouts and total elapsed budget; classify replay safety, test backoff and jitter with fake time and stop admitting new work on an interruption.
- Establish representative workload measurements, analyze a hot path, compare correctness and performance, and reject an unsupported optimization.
- Review direct and transitive dependency changes, preserve known-good artifacts, test compatibility, assess known vulnerabilities and explain remaining provenance risks.
- Write an executable README, operational runbook and release checklist; demonstrate recovery with an independent reviewer and defend the implementation without AI.

**Scope:** single-process and single-node application reliability, with synthetic local fixtures, single-owner project workspace and explicit assumptions. A successful exercise does not establish production availability, general security, crash durability under power loss, multi-writer correctness or end-to-end exactly-once external processing. Do not introduce Kubernetes, fleet monitoring, distributed tracing infrastructure, cloud deployment, production credentials or distributed transaction mechanisms here. Advanced runtime and memory analysis, asynchronous concurrency, release publication and enterprise operations belong to their designated later coverage.

### Complete original module project tree

```text
18-Production-Habits-for-Python-Programs/
├── SC01-Configuration-Validation-and-Startup/
│   ├── 01-configuration-and-env-files.md
│   ├── 03-validation-errors-and-exit-codes.md
│   └── 12-configuration-precedence-and-validated-startup.md
├── SC02-Logging-Observability-and-Metrics/
│   ├── 02-safe-and-useful-logging.md
│   └── 10-structured-logs-correlation-ids-and-basic-metrics.md
├── SC03-Idempotency-Safe-Writes-Retries-and-Recovery/
│   ├── 04-idempotency-and-repeatable-jobs.md
│   ├── 05-safe-file-writes.md
│   ├── 09-bounded-retries-timeouts-backoff-and-jitter.md
│   └── 11-graceful-shutdown-and-recovery-from-partial-failure.md
├── SC04-Performance-Dependencies-and-Release-Operations/
│   ├── 06-profiling-and-measuring-before-optimizing.md
│   ├── 07-dependency-upgrades-and-supply-chain-awareness.md
│   └── 08-readmes-runbooks-and-release-basics.md
├── Projects/
│   ├── 01-idempotent-batch-job-with-runbook.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Production-Habits-for-Python-Programs.md
```

Inventory: twelve topic files, two project documents and four module-level supporting documents, for eighteen files total. Preserve the exact names, numbering and directory classification. Number prefixes are stable curriculum identifiers, not a requirement to study every file numerically. Learner-created application files, test files, evidence packets and separate review reports are not additional original entries.

## 3. Prerequisites and entry readiness

You need M09 testing and systematic debugging, M14 time and SQLite, M16 software design boundaries and M17 defensive coding. M07 CLI/configuration is required; a focused M19 preview is sufficient for shutdown awareness. The integrated project also relies on M06 exceptions/resource management and M08 dependencies/isolated environments. Use relevant earlier programming, data model and standard-library skills as needed. You are not required to complete advanced concurrency before entering M18.

| Earlier module | Required capability | Readiness demonstration without AI |
|---|---|---|
| M06 — Exceptions, Validation and Resource Management | Exception contracts, context managers and cleanup | Predict normal/failing paths; demonstrate cleanup even when an exception is raised. |
| M07 — Text, Files, Structured Data and CLI Programs | JSON, file paths, argument parsing, env values, streams and process status | Write a small CLI that rejects a malformed value and returns an appropriate nonzero code without creating an output. |
| M08 — Modules, Packages, Dependencies and Code Quality | Interpreter selection, virtual environments, reviewed dependencies and Git | Create an isolated environment, record interpreter identity and explain a pinned dependency. |
| M09 — Testing and Systematic Debugging | Assertions, fixtures, test doubles, regression tests and traceback inspection | Derive a test oracle independently; reproduce a defect and verify a correction without weakening the test. |
| M14 — Standard Library Toolkit | Monotonic duration measurement, SQLite transactions, pathlib/tempfile, config parsing | Roll back a controlled SQLite change and inspect from a new connection; explain elapsed-time measurement. |
| M16 — Software Design Principles, Patterns and Library API Design | Separation of pure logic from I/O, explicit dependencies and boundaries | Draw input → validation → pure transform → effect; explain which functions can be tested without I/O. |
| M17 — Secure Python Coding | Trusted paths, parameterized SQL, secrets and bounded inputs | Describe a path/credential risk and demonstrate a safe synthetic counterexample. |
| M19 — Concurrency, Parallelism and Asynchronous Python (preview only) | Cooperative stop and interruption awareness | Explain why an in-flight operation can finish after a stop request and why forced termination may bypass cleanup. |

Entry diagnostic: in a fresh private workspace, implement a small function accepting a bounded positive integer quantity and returning a deterministic result; write expected valid, invalid and boundary outcomes before implementing; test an invalid value without a side effect; explain any imported dependency and why it is necessary. Use synthetic data only. Record the test command, actual outcomes and remaining gaps. If a check fails, revisit the named prerequisite and repeat it before relying on that skill. This is an entry check, not a substitute for project or module acceptance.

## 4. Recommended study sequence and purpose of each file

The category roadmap records the recommended order **01 → 12 → 03 → 02 → 10 → 04 → 05 → 09 → 11 → 06 → 07 → 08**. It also lists File 03 as a prerequisite of File 12; the actual File 12 lesson assumes the File 03 error/exit contract. To avoid entering a lesson before its stated prerequisite, study File 03 before the full File 12 implementation (or complete a File 03 prerequisite pass before File 12 and return for its full exercises). The practical progression below therefore uses 01 → 03 → 12; this is a documented prerequisite-safe study recommendation, not a change to the original tree, the roadmap text or the file-generation schedule. The remaining sequence is unchanged.

| Step | Topic file | What to learn and independently prove |
|---:|---|---|
| 1 | [01 — Configuration and env files](SC01-Configuration-Validation-and-Startup/01-configuration-and-env-files.md) | Separate defaults, TOML, explicit development dotenv and actual process environment; load typed settings safely; reject missing/invalid data; demonstrate no secret disclosure in tested surfaces. |
| 2 | [03 — Validation errors and exit codes](SC01-Configuration-Validation-and-Startup/03-validation-errors-and-exit-codes.md) | Classify invalid input and operational failure, map exceptions to documented exit statuses, separate stdout/stderr; test the caller's observed exit and no mutation on rejection. |
| 3 | [12 — Configuration precedence and validated startup](SC01-Configuration-Validation-and-Startup/12-configuration-precedence-and-validated-startup.md) | Resolve explicit CLI overrides, provenance and cross-field invariants; show validation precedes dependency checks and resource initialization. |
| 4 | [02 — Safe and useful logging](SC02-Logging-Observability-and-Metrics/02-safe-and-useful-logging.md) | Trace logger, handler, filters and formatter; choose severity; test safe diagnostic messages, redaction boundaries and bounded log volume. |
| 5 | [10 — Structured logs, correlation IDs and basic metrics](SC02-Logging-Observability-and-Metrics/10-structured-logs-correlation-ids-and-basic-metrics.md) | Use JSON events, run identity and context, UTC timestamps and monotonic durations, counters/gauges/histograms; reconcile observations with actual outcomes. |
| 6 | [04 — Idempotency and repeatable jobs](SC03-Idempotency-Safe-Writes-Retries-and-Recovery/04-idempotency-and-repeatable-jobs.md) | Use stable keys, normalized fingerprints and explicit transactions; prove no extra effect on replay and rollback on injected failure. |
| 7 | [05 — Safe file writes](SC03-Idempotency-Safe-Writes-Retries-and-Recovery/05-safe-file-writes.md) | Stage complete content beside the destination, synchronize and replace; distinguish publication failure from durability uncertainty and preserve known-good output. |
| 8 | [09 — Bounded retries, timeouts, backoff and jitter](SC03-Idempotency-Safe-Writes-Retries-and-Recovery/09-bounded-retries-timeouts-backoff-and-jitter.md) | Classify transient and permanent errors, prove capped attempts and deadlines with deterministic fake time; avoid unsafe replay. |
| 9 | [11 — Graceful shutdown and recovery from partial failure](SC03-Idempotency-Safe-Writes-Retries-and-Recovery/11-graceful-shutdown-and-recovery-from-partial-failure.md) | Stop admitting work, close owned resources, use committed checkpoints and verify restart; explain cooperative limits and platform-specific signal behavior. |
| 10 | [06 — Profiling and measuring before optimizing](SC04-Performance-Dependencies-and-Release-Operations/06-profiling-and-measuring-before-optimizing.md) | Measure equivalent workloads with perf_counter/timeit, separately profile with cProfile and check correctness; record raw variation, including regressions. |
| 11 | [07 — Dependency upgrades and supply-chain awareness](SC04-Performance-Dependencies-and-Release-Operations/07-dependency-upgrades-and-supply-chain-awareness.md) | Review release notes and direct/transitive locks, install in clean isolated environments, compare behavioral contracts, document vulnerability assessment and reconstruct a known-good baseline. |
| 12 | [08 — READMEs, runbooks and release basics](SC04-Performance-Dependencies-and-Release-Operations/08-readmes-runbooks-and-release-basics.md) | Reproduce setup and run, verify artifact identity and smoke tests, diagnose failures and safely rehearse rollback using documented commands. |

### How to study a topic

1. Read its objectives and prerequisite diagnostic. Write your own explanation of the problem, contract, failure boundary and assumptions before copying the example.
2. Predict normal and failing outcomes; trace the code by hand and run the complete guided examples in their intended isolated environment. Record the actual result and compare with your prediction.
3. Execute the provided tests from the intended lab directory. Read the assertions, fixture scope and error messages. Introduce one controlled defect in a disposable copy and verify that a meaningful test detects it; discard the copy or restore the original.
4. Implement the independent exercises and mini-project variation without consulting a full solution first. Write a new boundary case and an independent expected result. Explain the resource and security implications.
5. Record mastery evidence and remaining limits; complete the lesson's own mastery checks before the next dependent topic. A passing guided suite is evidence for the supplied implementation, not evidence that you can implement it yourself.

Use the four subcategories as checkpoints: after SC01, show invalid startup cannot mutate state; after SC02, reconcile actual state with safe logs and metrics; after SC03, show repeatability and recovery without duplicates; after SC04, explain an evidenced optimization decision and reproduce a safe release. The roadmap's 24–38 hour estimate is guidance, not a time-based pass. Extend it rather than skip tests, independent practice or recovery evidence.

## 5. Environment, dependencies and reproducible setup

Use CPython 3.13 with a recorded patch version, preferably the reference environment when reproducing examples. The lessons are separate labs; their files named `settings.py`, `demo.py` or `tests/` must not be indiscriminately combined. Create one new private lab directory per lesson, outside shared or production data, and follow that lesson's filenames, commands and configuration. Keep a separate learner project directory. Do not run commands in the curriculum tree that would overwrite original material.

| Tool / capability | Why it is needed |
|---|---|
| CPython, terminal, editor, Git | Execute Python, inspect status and review changes; version the learner source and evidence references. |
| venv, pip and reviewed dependency locks | Isolate runtime and development tooling; reproduce each approved environment. |
| pytest, unittest, unittest.mock, traceback and pdb | Assertions, isolated fixtures, dependency substitution, regression detection and systematic debugging. |
| argparse, dataclasses, tomllib, os, pathlib | Configuration and CLI boundaries. |
| python-dotenv | File 01's explicit development-only dotenv example; not a mandatory runtime dependency of the integrated project. |
| logging, json, uuid, contextvars, time | Safe events, correlation, durations and local metrics. |
| sqlite3, hashlib, tempfile, os | Persistent transactions, fingerprints and safe derived-file publication. |
| random, signal, time | Deterministic retry test seams, cooperative stop and timing. |
| timeit, cProfile, pstats | Foundational performance evidence; deeper memory/runtime tooling is later. |
| uv and pip | File 07's offline synthetic dependency resolution and installation lab; follow that lesson's setup and lock format. |
| pip-audit, Bandit (where approved and available) | Known-vulnerability assessment and static-analysis awareness; missing tools must be recorded, not treated as a successful scan. |

The project requires Python standard-library runtime modules and pytest for development verification. No real external service, cloud account or paid infrastructure is required. Do not install unrelated packages just because they appear in this table. `tomllib` and explicit SQLite autocommit controls require sufficiently recent Python versions; use 3.13 rather than assuming an older interpreter works. POSIX-specific signals, directory synchronization and file permission cases require platform-specific checks. On Windows/macOS follow the relevant lesson's alternatives and document any untested or skipped behavior.

### Safe interpreter bootstrap

In a **new, empty, private learner-owned lab directory**, with an approved Python 3.13 interpreter selected, run:

```bash
python --version
python -m venv .venv
```

On POSIX, select the environment directly (activation is optional):

```bash
.venv/bin/python --version
.venv/bin/python -m pip --version
.venv/bin/python -m pip check
.venv/bin/python -c "import platform, sqlite3, sys; print(platform.system(), platform.machine(), sys.prefix, sqlite3.sqlite_version)"
```

On Windows PowerShell, use:

```powershell
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -m pip --version
& .\.venv\Scripts\python.exe -m pip check
& .\.venv\Scripts\python.exe -c "import platform, sqlite3, sys; print(platform.system(), platform.machine(), sys.prefix, sqlite3.sqlite_version)"
```

The selected environment is initially a bootstrap, not a fully provisioned lesson. Obtain and review the specific dependency declarations and lock for the intended lab using M08 and File 07. Do not invent versions or hashes, bypass security checks, install globally or run arbitrary network package commands. After selecting the environment and installing its reviewed dependencies, verify actual versions and collect tests before running them:

```bash
python -m pytest --version
python -m pytest --collect-only -q
python -m pytest -q
```

Use the environment's interpreter in place of `python` if it is not activated. The pytest commands apply only to a lab with pytest and a real suite; File 07 uses standard-library unittest in its offline dependency experiment. `pip check` examines installed metadata compatibility, not business correctness or vulnerability status. Record the lock identity, tool versions, OS/architecture, input fixture and command results. A blocked dependency or missing test suite is not a pass. For full project setup use [the project README](Projects/README.md) and reproduce the setup in your own application documentation.

## 6. Safety, authorization and resource management

Treat local experiments as controlled engineering work. Use only synthetic fixtures in an authorized private workspace; never run exercises against production databases, shared directories, actual customer data, third-party hosts or credentials. Explicitly bound inputs, generated data, file sizes, retry counts, elapsed time, subprocess lifetimes and logs as defined by the relevant lesson or project. Validate configuration and allowed paths before effects. Use parameterized database operations, controlled temporary directories and least privilege. Do not log or paste real tokens, environment dumps, raw sensitive records or unsafe exception content into logs, screenshots, evidence or AI tools.

Use test-local environment patches and disposable database copies. Simulate write, timeout, contention, interruption and output failures only on authorized test resources. Check child process identity before sending a signal; never target unrelated processes. A signal or timeout is not proof of a rollback. Avoid blocking I/O in signal handlers; check cooperative stop at safe boundaries, then finish or roll back admitted work according to the documented budget. Close connections and owned handles even on failure when possible, but never depend exclusively on `finally`, finalizers or shutdown hooks for critical data consistency. Forced termination and hardware failure can bypass cleanup.

At the end of each lab, ensure no owned subprocesses or connections remain, preserve sanitized evidence, inspect expected and unexpected temporary artifacts, and remove only known learner-owned disposable files after confirming they are not required for recovery. Never delete database state, reports or sidecars simply to make a test pass. Stop on uncertain ownership, uncertain commit, failed integrity check, unexpected symlink or unsupported recovery action; use the runbook or escalate. Do not generalize local verification into claims about actual power-loss recovery, remote filesystems or distributed transactions.

## 7. Integrated project: Idempotent Batch Job with Runbook

Open [Projects/README.md](Projects/README.md) for orientation and [the project specification](Projects/01-idempotent-batch-job-with-runbook.md) for all normative requirements, fixture values, resource limits, CLI contracts, implementation milestones, test matrix and deliverables. Implement independently; no complete application is supplied by this curriculum README. Use the specific project contract rather than assuming every standalone lesson has identical settings, validation policy or exit codes.

The project processes synthetic inventory receipts. Its SQLite marker and effect are committed in one transaction for each admitted unit. A stable key with the same intent produces no duplicate effect; changed intent under a reused key is rejected. A JSON report is derived from committed data and published via safe file replacement. The database and file are not one atomic transaction: after a successful commit and failed publication the report may remain stale. Recovery regenerates the report from verified persistent state, without reapplying receipts. Logs and metrics must agree with independent database and output evidence. Use bounded retries only for permitted replay-safe operations; stop and reconcile rather than blindly retry an uncertain commit.

| Milestone | Required work and evidence |
|---|---|
| M1 | Contracts, configuration and pure domain: independent input oracle, precedence and no-effect startup tests. |
| M2 | Transactional processing and idempotency: real SQLite rows, same-key replay, changed intent and rollback evidence. |
| M3 | Report publication and recovery: known replacement fault, previous bytes/digest, owned temporary-file cleanup and regenerated report. |
| M4 | Retry and graceful interruption: fake-clock schedule, exhaustion/permanent error tests and stop/restart state evidence. |
| M5 | Observability and integration: safe structured events, exact metric reconciliation, security checks and subprocess outcomes. |
| M6 | Performance, dependencies and release: repeated baseline measurements, reviewed lock and compatibility evidence, README, runbook and independent recovery rehearsal. |

All nine mandatory project acceptance identifiers are preserved below. These are requirements to execute, not successful tests or a substitute for the complete specification.

| Gate | Required outcome | Starting status |
|---|---|---|
| A18-01 | Invalid startup creates no output or DB effect. | NOT RUN |
| A18-02 | Initial commit then same-intent replay leaves exactly one effect per key. | NOT RUN |
| A18-03 | Reused key with changed payload is rejected. | NOT RUN |
| A18-04 | Failure before commit leaves both tables unchanged for the failed unit. | NOT RUN |
| A18-05 | Known pre-effect replacement failure preserves old output and cleans owned temporary files. | NOT RUN |
| A18-06 | Rerun or recovery regenerates the report from committed DB state without duplicates. | NOT RUN |
| A18-07 | Bounded retries, no permanent failure retry, and exhaustion are verified. | NOT RUN |
| A18-08 | Safe structured logs and correct operational counts are verified. | NOT RUN |
| A18-09 | An independent reviewer completes recovery using the runbook. | NOT RUN |

If independent reviewer access is unavailable, self-rehearse and record A18-09 as blocked. Do not substitute self-rehearsal for independent verification. Keep the database's committed state as the authoritative source and document exact restart assumptions. The project-specific exit statuses 0, 1, 2 and 3 have meanings defined in the specification; they are not universal conventions.

## 8. Assessment, evidence and remediation

After all twelve lesson checks and project milestones, answer the [practice questions](practice-questions.md) independently in writing, explain a mechanism and limitation with an example or counterexample, and implement a changed requirement without AI. Use the relevant lesson only after making an initial attempt. Revisit incorrect answers, then repeat a delayed retrieval and a focused implementation/test task. The assessment file will supply its own detailed requirements when delivered.

The [completion gate](completion-gate.md) is the designated policy file. Until it is available and applicable governance has been reviewed, the requirements here are orientation, not final approval. Completion is not awarded for reading, generating files, completing a guided solution, a percentage of test passes or a score alone. Require all lesson mastery checks, all critical project acceptance gates, no unauthorized or unsafe exercise, independent explanation of code and test results, and a reviewed evidence packet. The module demonstration must include two executions of the job, pre-commit and pre-replace fault injection, duplicate-free recovery, and runbook diagnosis of configuration and execution failure. The project specification proposes an 80/100 rubric plus all nine gates; approved stage/module completion policies take precedence and critical failures cannot be compensated with marks.

Collect an evidence packet in the learner repository (use the approved shared completion-evidence, test-plan, code-review, security, ADR and project README templates when available). Suggested minimum record:

| Evidence area | What to retain |
|---|---|
| Identity and environment | Source revision, interpreter/tool versions, lock/artifact identity, OS, configuration provenance without values that disclose secrets. |
| Per-lesson mastery | Independent implementation, predicted and actual outcomes, test/negative-control results, explanation and limitations. |
| Project acceptance | Acceptance ID, test ID, initial state, command, expected and actual status/rows/report digest, observed logs and metric reconciliation, reviewer and disposition. |
| Recovery and operational documentation | Before/after state, controlled failure trace, retry timeline, recovery steps, output verification, runbook walkthrough and independent operator record. |
| Performance and dependency review | Representative workload, raw timing samples, correctness comparison, variance, upgrade/rollback evidence, actual scan status and residual risks. |
| Independent defence | Changed requirement, unseen boundary, failure diagnosis, independently written test and explanation of AI-assisted changes. |

Record actual test counts, failures, skips, untested platforms, missing tools, reviewer, date, ownership and remaining remediation. Preserve raw evidence privately; share sanitized records only. Do not change assertions or expected results to match a faulty implementation. Never copy a provided expected state into an actual-results column without executing the required test. If a template or mandatory tool is missing, record BLOCKED; if observed behavior fails the contract, record NEEDS REWORK. Use the approved status taxonomy when available.

### Remediation route

| Observed gap | Return to | Repeat before progressing |
|---|---|---|
| Invalid configuration causes work or ambiguous status | 01, 03, 12 | Startup no-effect tests, precedence and subprocess status. |
| Secrets, misleading severity or metric mismatch | 02, 10 and M17 | Sanitized event tests and independent state reconciliation. |
| Duplicate or orphan effect | 04 and M14 | Real DB rollback, replay/conflict and invariant tests. |
| Incomplete or stale output mishandled | 05, 11 | Inject replacement fault, preserve output, recover from DB. |
| Unbounded retry or unsafe interruption | 09, 11 | Fake-clock budgets, permanent failures, stop/restart and cleanup. |
| Unsupported optimization or unsafe dependency upgrade | 06, 07 | Correctness oracle, raw comparable timings, clean dependency reconstruction. |
| Runbook unusable or release failure not detected | 08 and project docs | Rehearse in clean workspace, correct ambiguity and repeat independent recovery. |
| Inadequate tests or evidence | M09 and associated topic | Independent oracle, regression, negative control, raw evidence and defence. |

For AI-assisted work, first design, implement and test a bounded task without AI; then review any suggested changes and permissions, compare diffs, retain assertions and verify on independent inputs. Do not disclose secrets or grant an agent unrestricted access. Defend the final architecture and diagnose an unseen failure independently. If you cannot explain the transaction or recovery boundary, repeat the relevant exercise rather than memorizing an answer.

## 9. Curriculum relationships and next steps

M18 builds on M09 (test discipline) and M17 (defensive security) and supplies local reliability contracts for later study. M19 extends the single-owner model to concurrency, parallelism and asynchronous behavior; do not infer concurrent-writer or cancellation guarantees from this project. M20 develops risk-based test architecture, coverage/mutation reasoning, deterministic fixtures, compatibility matrices and test evidence. M21 deepens profiling, memory and runtime performance beyond the basic timing and cProfile work here. M22 covers packaging, distribution and publishing; M24 develops version compatibility. Broader DevOps, SRE, data and AI engineering disciplines address their own infrastructure, deployment, distributed processing and operational concerns. Apply the same boundaries to later stage projects such as the personal expense ledger, data-quality pipeline, concurrent API collector and production Python application; do not expand the current capstone to implement them.

Use the [module roadmap](roadmap-Production-Habits-for-Python-Programs.md) when available, then follow the approved completion gate and stage governance. Advance on verified evidence, not elapsed time or document-generation progress. If a required document or evidence is missing, record it as pending or blocked and remediate before declaring mastery.
