# Projects — Advanced Testing and Test Architecture

**Module 20 | Project orientation and implementation guide**  
**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C05-Software Quality, Security and Production Engineering  
**Location:** `20-Advanced-Testing-and-Test-Architecture/Projects/README.md`  
**Scheduled position:** 66/69 (category), 14/17 (module)

## 1. Start here — project index and purpose

| Project | Purpose | Suggested effort |
|---|---|---|
| [01 — Regression, Property and Failure Test Suite](01-regression-property-and-failure-test-suite.md) | Independently build and defend a risk-based test architecture for a local synthetic reconciliation ledger | 25–40 focused hours after prerequisites, as estimated in the brief |

Read the project brief before implementing anything. It owns the normative behavior, exceptions, input grammar, resource limits, implementation milestones and acceptance requirements. This README is the entry point and navigation guide: it tells you **what to prepare, in which order to work, how to verify each boundary and what evidence to submit**. It is not the application repository, a complete implementation, a substitute for the brief, or a record of completed learner work.

The project application ingests synthetic records, validates them before processing, prevents duplicate inserts, retains previously committed records after a later operational failure, and emits a deterministic JSON state report. Your central task is not financial-system development. It is designing tests that detect incorrect behavior despite misleading signals such as 100% execution coverage, a passing round-trip check or an incomplete green CI job.

### Learning goals

By the end, independently demonstrate that you can:

- Convert a precise requirement into meaningful positive, negative, boundary, regression and property checks using independent expected results.
- Organize pytest fixtures and test levels so failures can be reproduced and isolated, including the same repository contract on a fake and a real SQLite adapter.
- Control time, randomness and failure schedules; coordinate concurrent workers with bounded waits and verify cleanup.
- Evaluate coverage gaps and selected mutants; explore malformed inputs using a bounded local fuzzing campaign and actual Hypothesis execution.
- Verify deterministic fixtures and CLI process boundaries, execute a real supported-runtime matrix, audit reports and demonstrate a deliberate quality-gate failure.
- Explain the trade-offs, remaining untested behaviors and a reviewer-selected change without AI assistance.

**Non-goals:** no actual payments, live financial data, customer data, remote services, external databases, production deployment, GPU, native-code fuzzing, distributed exactly-once processing or enterprise CI platform design. Use only code and resources that you own or are explicitly authorized to test. A small pure domain, memory fake, SQLite adapter, CLI and bounded job/retry service suffice.

## 2. Readiness and associated lessons

### 2.1 Prerequisite knowledge

Use this readiness diagnostic before beginning the project. Reading the lessons does not automatically satisfy it. If you cannot complete an action independently, revisit the corresponding prerequisite, then repeat the action on a small example.

| Source | Required demonstration |
|---|---|
| C01 computational thinking and invariants | Write a state table and an independently calculated expected result for three operations. |
| M07 CLI/JSON; M08 packaging and environments | Explain an entry point, inspect interpreter identity, create an isolated environment and distinguish source import from an installed artifact. |
| M09 Testing and Systematic Debugging | Write an assertion, exception test, regression-first reproduction and isolated fixture using `tmp_path`. |
| M11/16 interfaces/contracts; M15 parsing | Explain a public method contract, validate bounded input and distinguish expected rejection from a defect. |
| M14 time/randomness; M19 concurrency | Explain monotonic deadlines, local seeded RNG, worker exceptions and bounded synchronization/cleanup. Complete the relevant M19 prerequisites before P6. |
| M17 Secure Python Coding | Identify trust boundaries, bind SQL parameters, limit inputs and identify unsafe subprocess/dependency practices. |
| M18 Production Habits | Explain idempotency, safe writes, transient versus permanent/ambiguous failure, retry budget, safe logging and recovery. |
| All M20 numbered lessons | Produce their associated practice evidence and explain which technique detects which risk. |

If you lack a required tool or prerequisite, label the affected activity **BLOCKED**, not PASS. Do not silently narrow the project. You may continue an unrelated safe milestone when its prerequisites are satisfied, but do not claim acceptance until all mandatory criteria are verified. Scope changes require recorded reviewer approval.

### 2.2 Study and reuse map

Follow the learning order below, not numerical filename sorting. Each link leads to the original lesson in the module tree; its detailed examples and exercises remain there.

| Order | Associated lesson | Apply during the project |
|---:|---|---|
| 1 | [01 — Coverage: line, branch and meaning](../SC01-Coverage-Mutation-and-Test-Effectiveness/01-coverage-line-branch-and-what-it-really-means.md) | Baseline/final statement and branch measurements; explain omissions (P5). |
| 2 | [02 — Mutation testing](../SC01-Coverage-Mutation-and-Test-Effectiveness/02-mutation-testing.md) | Mutant plan, independent behavioral kills, survivor review and restoration (P5). |
| 3 | [03 — pytest plugins, hooks and conftest architecture](../SC02-Pytest-Architecture-Snapshots-and-Isolation/03-pytest-plugins-hooks-and-conftest-architecture.md) | Fixture scope, inventory, controlled plugin loading, report integrity (P1–P3, P7). |
| 4 | [04 — Snapshot and golden-file testing](../SC02-Pytest-Architecture-Snapshots-and-Isolation/04-snapshot-and-golden-file-testing.md) | Independently calculated report, canonical serialization and reviewed baseline/diff (P3). |
| 5 | [05 — Flaky tests and test isolation](../SC02-Pytest-Architecture-Snapshots-and-Isolation/05-flaky-tests-and-test-isolation.md) | Fresh state, reversed test order, controlled dependencies and cleanup (P3, P6). |
| 6 | [06 — Testing CLI and subprocess programs](../SC03-CLI-Time-Randomness-and-Concurrency-Testing/06-testing-cli-and-subprocess-programs.md) | Actual argv, exit status, stdout/stderr, file effects, child timeout (P3). |
| 7 | [07 — Testing time, randomness and concurrency](../SC03-CLI-Time-Randomness-and-Concurrency-Testing/07-testing-time-randomness-and-concurrency.md) | Fake clocks, deterministic retry traces, seeded input and synchronized workers (P6). |
| 8 | [09 — Fuzzing basics](../SC04-Fuzzing-Properties-and-Contract-Testing/09-fuzzing-basics.md) | Bounded local parser exploration, expected exceptions, replay and minimization (P4). |
| 9 | [10 — Property-based testing with Hypothesis and invariants](../SC04-Fuzzing-Properties-and-Contract-Testing/10-property-based-testing-with-hypothesis-and-invariants.md) | Independently justified generated properties and state traces (P4). |
| 10 | [11 — Contract tests and deterministic fixture data](../SC04-Fuzzing-Properties-and-Contract-Testing/11-contract-tests-and-deterministic-fixture-data.md) | Shared memory/SQLite suite, independent data and exception contracts (P2–P3). |
| 11 | [08 — Test matrices with tox and Nox](../SC05-Runtime-Test-Matrices-CI-and-Failure-Triage/08-test-matrices-with-tox-and-nox.md) | Execute one orchestrator against both required Python versions (P7). |
| 12 | [12 — CI quality gates, test reports and failure triage](../SC05-Runtime-Test-Matrices-CI-and-Failure-Triage/12-ci-quality-gates-test-reports-and-failure-triage.md) | Required statuses, report audit, deliberate local red/green and triage (P7–P8). |

The curriculum files belong in their original folders. If you downloaded individual files into one flat folder, restore the original layout to use these relative links. Do not confuse these study documents with learner-created source files.

## 3. Computing environment and setup

### 3.1 Required and optional tools

Use ordinary CPython on Linux x86-64 for the required matrix. The two required rows are **3.12 and 3.13 with the same reviewed dependency set**; an optional second supported dependency profile expands this to four only if declared. Windows, macOS and free-threaded Python are stretch environments, not supported simply by configuration. A typical local laptop with a few GB of free RAM and disk is sufficient for this small project; actual installation footprint and execution time vary. No paid service or GPU is required.

| Tool | Role and policy |
|---|---|
| Python 3.12, 3.13, `venv`, pip | Isolated development and actual compatibility checks. Record patch versions. |
| Git | Track requirements, implementation, test assertions, reviewed golden and configuration changes. |
| pytest (proposed 9.0.2) | Required test suite, collection and JUnit results. |
| Coverage.py (proposed 7.13.3) | Required statement/branch measurement, JSON and human-readable report. |
| Hypothesis (proposed 6.165.2) | Required generated tests; finite enumeration is complementary, not a substitute. |
| tox **or** Nox | Required actual runtime orchestration; select and review one supported version. |
| `sqlite3`, `unittest.mock`, `subprocess`, `random`, `threading`, `time` | Standard-library storage, controlled doubles, actual processes, RNG and coordination. |
| Manual selected mutations | Required evidence of selected mutation effectiveness; automated mutmut is optional. |
| Ruff/mypy, relevant security checks | Apply prior module policies and reviewed configuration; record findings and actual execution. |
| Authorized hosted CI | Desirable; local equivalent and explicit hosted disposition as specified in A20-09. |

The versions above are inherited teaching targets, not guarantees of availability, security or cross-runtime compatibility. Check release metadata, interpreter support, dependency provenance and approved version constraints first. Record all actual versions and reviewed changes. Do not install an unreviewed plugin or bypass TLS verification. A dependency consistency check is not a vulnerability scan. Prefer a reviewed lock or constraints and an approved artifact source; top-level pins alone do not lock transitives.

### 3.2 Prepare the learner workspace

Create a new private repository named `quality-ledger-lab` or another clearly designated local directory. The project brief §4.1 describes its suggested layout. Do not run project commands from the curriculum documentation directory. Avoid committing `.venv`, `.tox`, `.nox`, `.pytest_cache`, `.coverage`, large generated evidence, local SQLite files or secrets. Keep reviewed synthetic fixtures and requirements under version control.

From the new learner repository root, create a reviewed `requirements-dev.txt` before installing. On POSIX, with CPython 3.13 available, the setup sequence is:

```sh
python3.13 -m venv .venv
. .venv/bin/activate
python -VV
python -m pip install -r requirements-dev.txt
python -m pip check
python -m pytest --version
python -m coverage --version
```

Run commands individually and stop at an unexpected nonzero exit; do not let a later successful command overwrite the earlier status. Installation may require approved package-index access; no application test needs live network. Use an approved offline wheelhouse if required by your environment. Record any setup failure with the interpreter, version, command and sanitized diagnostic. Do not install globally or alter system Python. Do not use an existing `.venv` unless its identity and dependencies are verified. For Windows exploration the interpreter is `.venv\Scripts\python.exe`; use the shell-appropriate activation command or invoke it directly. Windows is outside the required project matrix.

Check identity and SQLite availability (run in the chosen environment):

```sh
python -c "import sys, sqlite3; print(sys.executable); print(sys.prefix != sys.base_prefix); print(sqlite3.sqlite_version)"
```

The boolean should be `True` in a standard venv. Record the actual executable and runtime rather than assuming its name proves identity. Use the orchestration environment separately from the application environments; review its own dependencies. Verify installed versions and collect the expected test inventory under the same plugin policy in every row. If disabling plugin autoload, explicitly allow only reviewed plugins needed for your Hypothesis and reporting configuration, and verify their behavior. Do not silently suppress health checks or warnings to make collection green.

### 3.3 Two distinct execution routes

**Guided specimen:** In a separate temporary private workspace, copy exactly `specimen.py` and `tests/test_specimen.py` from §8 of the brief. In an approved environment with pytest and coverage available, use:

```sh
python -m pytest -q tests/test_specimen.py
python -m coverage run --branch --source=specimen -m pytest -q tests/test_specimen.py
python -m coverage report -m
```

The supplied specimen contains 24 test items. It illustrates parsing, duplicate behavior, finite-domain traces and a single retry seam. It intentionally does not implement the whole ledger, full deadline policy, capacity, SQLite, CLI, actual Hypothesis, concurrency or CI. Passing it is not project acceptance. Do not expand or weaken its expected outcomes to compensate for a failure. If you adapt it into the project, re-establish the full contract independently.

**Full learner project:** Follow the next section and the brief. The application modules, scripts, tests and report paths exist only after you create them. All project commands assume the learner repository root, a controlled environment and the files described in the brief. No complete project implementation is distributed in this README.

## 4. Implementation sequence and scope boundaries

The recommended layout separates `quality_ledger/` domain, repository, SQLite adapter, job, report and CLI responsibilities; `tests/unit/`, `tests/integration/`, `tests/contract/`, `tests/e2e/` and reviewed `tests/fixtures/`; plus `scripts/`, `docs/`, runtime configuration, optional hosted workflow and `evidence/`. Refer to the precise proposed tree in the brief. These are learner-created files in a separate working repository, not additional original curriculum entries.

Before coding, review §3 of the brief (R01–R12) and write your own state model and independent expected results. Important distinctions:

- Record grammar and amount limits are exact. Whole-batch syntax validation happens before writes, while valid records commit individually; a subsequent operational failure does not undo earlier commits.
- Same key/same amount is a no-op even at capacity; conflicting duplicates raise without changing state. The 100-key bound is on persistent state, not each individual batch. Do not conflate insert status with state equality.
- The JSON report uses stable keys, exact integer types, sorted records, canonical UTF-8 and one final LF. `--help` is a documented exception. CLI status 0 means success; 2 represents argument/input/domain rejection and 1 a controlled operational failure, per the brief.
- Only explicitly known pre-commit transient errors are retried. An ambiguous or late outcome requires reconciliation; do not assume rollback. The guided specimen is deliberately smaller than the required retry policy.

Use the following milestones **in the brief's original order**. At each checkpoint, independently explain the requirement, test oracle and negative case before declaring readiness for the next.

| Milestone | Implement / investigate | Evidence to retain |
|---|---|---|
| P0 | Inventory existing adapters/tests, read R01–R12, map risks, establish baseline revision | Requirements and test-plan draft, known gaps, reuse/replace decisions |
| P1 | Pure domain validation and independent state model | Normal, boundary and invalid examples; expected exceptions; reviewed collection |
| P2 | Memory and real SQLite repository plus job service | Shared contract on both, persistence after reopen, partial failure/replay and no double count |
| P3 | Deterministic report, golden, CLI, fixture isolation and doubles | Reviewed golden and semantic check, real process statuses, reversed order and cleanup evidence |
| P4 | Actual Hypothesis, finite-domain model, supervised local fuzz campaign | Generated properties/replay, exact bytes, budgets and documented findings or no finding |
| P5 | Coverage and selected mutation analysis | Baseline/final coverage, mutation outcomes and surviving-mutant dispositions |
| P6 | Fake monotonic clock, local RNG and controlled concurrent wrapper | Deadline/attempt trace, invariants, bounded synchronization, worker results/cleanup |
| P7 | Execute tox or Nox, implement CI gate and independent report audit | Runtime identities, every required row, deliberate failure and restored green |
| P8 | Review evidence, complete unseen requirement change without AI, defend decisions | Evidence index, reviewer disposition, remediation and remaining limitations |

At P0–P2, reference earlier labs but own the code. At P3–P6, decide fixture scope, independent expected data and failure schedule yourself. At P7–P8, design your verification and defence independently. Reuse only adapters whose behavior matches the current requirements; document changed assumptions instead of assuming prior acceptance transfers automatically.

## 5. Testing and verification workflow

### 5.1 Select the test boundary by risk

| Boundary / technique | Critical verification |
|---|---|
| Unit and example tests | R01/R02 invalid syntax and exact bounds, independent expected exceptions; pure report values and retry decisions. |
| Integration / shared contract | R03/R04/R07 apply identical requirements to memory and actual SQLite, preserve state after rejection, reopen storage. |
| Golden and semantic verification | R05 independently calculate expected report and exact units; compare structured data and stable bytes. |
| CLI / actual process | R08 verify exit status, streams and file effects separately from directly calling `main`. |
| Isolation and deterministic failure | R06/R09/R10/R11 verify clock/budget, one retry only, seeded replay, bounded worker waits and cleanup. |
| Generated properties and local fuzzing | R01/R03–R05/R12 independent semantic oracles, valid and malformed cases, bounded workload, exact replay. |
| Coverage, selected mutation and CI | R12 protect test inventory/status, identify gaps and evaluate sensitivity to deliberate defects. |

This is a navigation map, not an exhaustive R/T matrix. The detailed test requirement families and 12 behavioral requirements in the brief remain authoritative. Build the actual mapping to collected test node IDs and risks in your learner test plan.

Make a test fail for the intended reason on a disposable faulty implementation before the fix; retain that negative evidence separately from the final suite. A caught exception is a pass only when it is the required exception for the documented rejection. Do not blanket-catch errors, mock the system under test, remove a mandatory test, weaken an assertion or automatically update a golden to obtain green. A round trip can pass when both endpoints are wrong; use literal independently derived examples and provider/consumer assertions.

### 5.2 Local command sequence (after implementation)

The following commands illustrate collection, execution and reporting for the full project. Use a fresh private evidence directory for each run and a clean coverage data file. They are individual diagnostic commands, not a complete gate implementation. Use reviewed pytest configuration (including plugin policy) consistently, capture each exit status, and stop on unexpected failure unless explicitly collecting diagnostics. Retain red artifacts without replacing the failed status with a subsequent reporting success.

```sh
mkdir -p evidence
run_dir=$(mktemp -d evidence/run.XXXXXXXX)
export COVERAGE_FILE="$run_dir/.coverage"
python -m pytest --collect-only -q --strict-markers tests
python -m coverage run --branch --source=quality_ledger -m pytest --strict-markers -q --junitxml="$run_dir/junit.xml" tests
python -m coverage report -m
python -m coverage json -o "$run_dir/coverage.json"
```

Keep the collection output and exact process exit status as well as JUnit and coverage JSON. Review the expected inventory independently; collected tests alone are not executed tests. For debugging run an exact failing node ID from the recorded collection (quote it if parametrized), then the related suite and finally the entire required suite. Do not treat a report's existence as a successful gate. Do not assume coverage of a parent process includes separate child processes; configure and measure child coverage separately if needed and explain the actual source set.

The brief proposes 90% for each of statement, branch and combined coverage as a local guard subject to reviewed risk and baseline. A single `--fail-under` total is not three independent checks. Verify numerator and denominator in the report and explain exclusions; zero branch opportunities are N/A for the branch metric, not fabricated 100%. Require independent tests for critical paths regardless of the percentage. The actual gate must reject absent or stale reports, missing/duplicate required node IDs, unapproved skipped or expected-failure tests, nonzero required process status, insufficient required coverage or missing required runtime evidence. See lesson 12 and brief §12 for the full design. Hashes and report cross-checking cannot establish authenticity if the runner is compromised.

### 5.3 Required negative experiments and tool-specific evidence

- Mutate one disposable baseline copy at a time using the brief's M1–M6 plan. Preserve diff, detecting test or survivor explanation, classification and restored baseline; manual selected mutants are acceptable but not a full automated campaign. Do not change tests while evaluating a mutant. Equivalent/invalid/timeout cases need separate accounting.
- Execute Hypothesis for at least the three property families specified in brief §10; instantiate fresh state per generated example and constrain inputs. Retain actual counterexample/replay where observed, version and settings. A finite-domain fallback is useful but A20-05 stays blocked without actual Hypothesis and real contract results. Shrinking does not guarantee a globally smallest input.
- Run a bounded local parser fuzz campaign using synthetic bytes and known expected rejections. Stop on unexpected behavior; record seed, exact bytes, classification, replay and regression. Do not mistake no crash for correct output.
- For both required runtime rows, use the selected tox or Nox configuration from the brief and lesson 08, adapted to the verified installed version. Record actual interpreter, dependency profile and status per row. A missing runtime or unexecuted configuration is BLOCKED, not green. A second dependency profile is optional, not silently required.
- Implement the local CI equivalent, including an independent required-result audit. Demonstrate deliberate failure and restored green. If hosted CI is used, require permission, reviewed immutable action references, least privilege, bounded jobs and explicit merge policy. YAML alone cannot enforce branch protection. If hosted CI is unavailable, record it as outstanding and obtain review of local A20-09 scope.

## 6. Security, authorization and resource management

### 6.1 Safety checklist before each run

- [ ] Owned local code, synthetic records only; no real identities, tokens, accounts or public service fuzzing.
- [ ] Private temporary workspace, regular fixture files and bounded reads; no uncontrolled symlinks or real system paths. Path checks in this toy lab are not a complete defense against adversarial filesystem races.
- [ ] Parameterized SQLite queries, unique key and explicit transaction ownership; close connections even after failure.
- [ ] Explicit child argument list and interpreter, no shell interpolation, timeout and direct-child termination/reaping. No spawned descendants in teaching tests; direct-child cleanup is not general process-tree containment.
- [ ] Reviewed dependencies and plugins; no privileged CI jobs or secrets with untrusted changes; no blanket health-check suppression.
- [ ] Sanitized logs, narrowly scoped evidence paths and no full environment dumps. Stop and report any unexpected sensitive data exposure.
- [ ] Independent oracles and reviewed test changes; no rerun-until-green, hidden skips, forged reports or unsafe AI-proposed commands.

### 6.2 Project-specific limits

These are inherited from the brief, not universal performance or security guarantees. Implement and verify the relevant limits before running generated/concurrent tests. Stop if containment cannot be enforced. Where a budget is an illustrative watchdog or evidence limit, record actual values and obtain review for changes; never silently disable a limit.

| Resource or operation | Policy in the brief |
|---|---|
| Batch and record | Maximum 4,096 input bytes / 100 records; max 24 bytes per record; bounded read before parse. |
| Persistent state | Max 100 unique keys, each 0–10,000 cents inclusive. |
| Retry | Max 2 attempts total, 100 ms fixed backoff, 500 ms monotonic budget; no new attempt at deadline equality. |
| CLI child | 5-second timeout; controlled local child only. |
| Local fuzz campaign | Max 300 initial cases plus 60 minimization calls; worker 5 s wall, 2 s CPU, 128 MiB virtual address space on supported Linux; core dumps disabled. |
| Hypothesis | Target `max_examples=80` per property, bounded strategies, 200 ms diagnostic deadline; not hard wall-clock or exact call-count guarantees. |
| Outer watchdogs | Illustrative 60 s local suite, 5 min CI job, 10 min mutation budget; measure and review changes. |
| Logs and evidence | Example limits 64 KiB diagnostic file, 10 MiB per run; redact and exclude bulk from Git. |

Use function-scoped resources where state may mutate. Avoid real sleeps for synchronization, and check event waits, joins/futures, cancellation and worker exceptions. A future timeout does not terminate a running thread. Use cooperative stop and outer process supervision where needed; do not intentionally exhaust host memory/CPU. Enforce OS resource limits in the disposable worker (or reviewed equivalent); a venv or `tracemalloc` is not a sandbox or hard memory cap. Remove only owned known temporary resources after preserving required sanitized evidence. Never perform broad recursive deletion or modify global dependencies as a cleanup shortcut.

## 7. Deliverables and evidence navigation

Submit an independently implemented learner repository with an evidence index. The following proposed paths are **learner-created artifacts**, not files delivered by this README. Create and link them inside your learner repository once they exist. The project brief §13 owns the detailed evidence requirements.

| Suggested relative learner path | Purpose and review contents |
|---|---|
| `docs/requirements.md` | R01–R12, independent examples, failure semantics and scope changes. |
| `docs/test-plan.md` | Requirement/test mapping, risks, levels, node IDs and meaningful oracles. |
| `docs/architecture-and-decisions.md` | ADR: storage and fixture boundaries, orchestration selection, trade-offs and rejected alternatives. |
| `docs/security-checklist.md` | Trust boundaries, authorization, package review, resource limits, actual findings. |
| `docs/runbook.md` | Clean setup, exact commands, runtime identities, failure reproduction and safe cleanup. |
| `docs/failure-triage.md` | Red evidence, root cause, regression, correction, restored verification and disposition. |
| `docs/independent-defence.md` | Reviewer-selected holdout, no-AI evidence, explanation and limitations. |
| `evidence/index.md` | Link actual per-run collection, JUnit, coverage, golden review, Hypothesis/fuzz, mutation and runtime/CI artifacts. |
| `tests/fixtures/` | Reviewed version-controlled synthetic records and golden expected data, separate from generated reports. |

For the evidence index, use relative links **to actual files within the learner repository**, not fabricated paths. Include the following fields for each result:

```text
Run ID / UTC timestamp:
Revision and configuration:
Requirement / test ID / selection:
Exact command and actual exit status:
Interpreter, dependency versions and OS:
Expected vs observed result, pass/fail/error/skip counts:
Artifact links and scope:
Known gaps / blocker / corrective action / reviewer:
```

Record original failures before correction. Store each negative experiment in a separate run directory and identify the corresponding source diff and restoration. Re-run after a revision change; do not reuse stale evidence. Include actual runtime row results and hosted CI status separately. Attach a golden diff and approval or initial independently reviewed baseline. Do not publish private reports or claim results for tools not run.

### Shared curriculum references

The original parent tree designates these shared files. Use the approved versions when accessible; the paths below are tree references, not proof that templates have been supplied or reviewed. If unavailable, request the actual approved file or record a blocker rather than inventing its contents. The project brief and the explicit requirements in this README remain usable for planning.

| Shared reference (relative to this curriculum README) | Apply to |
|---|---|
| `../../../00-Shared_Standards_and_Templates/project-readme-template.md` | README and learner setup orientation |
| `../../../00-Shared_Standards_and_Templates/test-plan-and-edge-case-template.md` | Requirement coverage and boundary test plan |
| `../../../00-Shared_Standards_and_Templates/architecture-decision-record-template.md` | ADR and trade-off documentation |
| `../../../00-Shared_Standards_and_Templates/security-and-data-handling-checklist.md` | Authorization, data and resource safety |
| `../../../00-Shared_Standards_and_Templates/code-review-checklist.md` | Independent code/test review |
| `../../../00-Shared_Standards_and_Templates/completion-evidence-template.md` | Reviewable evidence and completion record |

## 8. Acceptance checklist and status policy

Use this checklist for project orientation and final review. The full definitions, evidence and remediation for A20-01 through A20-10 are in §14 of the brief. All are mandatory; no averaging compensates for a failed critical requirement. Every row starts at NOT RUN because no learner implementation or acceptance has been demonstrated here.

| ID | Evidence to review before marking PASS | Initial status |
|---|---|---|
| A20-01 | R01–R12 mapped to meaningful positive and relevant negative tests with independent oracles | NOT RUN |
| A20-02 | Reviewed exact collection, actual JUnit and no unapproved skips/hidden omissions | NOT RUN |
| A20-03 | Actual statement and branch counts, explained gaps and reviewed local guard | NOT RUN |
| A20-04 | Meaningful selected mutants evaluated, detected or explained with survivor review and restoration | NOT RUN |
| A20-05 | Actual Hypothesis and shared memory/SQLite contract results with failure detection | NOT RUN |
| A20-06 | Independently justified golden baseline and explicit review of any change | NOT RUN |
| A20-07 | Deterministic/bounded retry, time and concurrency, worker error and cleanup evidence | NOT RUN |
| A20-08 | Actual tox or Nox execution of all declared required runtime rows and verified identities | NOT RUN |
| A20-09 | Deliberate local gate failure/restored green, audit results and separate hosted disposition | NOT RUN |
| A20-10 | Reviewer-selected unseen no-AI change passes with independent technical defence | NOT RUN |

**Status meanings:** PASS requires actual reviewable evidence and independent explanation; NEEDS REWORK means observed behavior/evidence fails; BLOCKED identifies missing required prerequisites, tools, authorization or evidence; NOT RUN means activity is pending. N/A requires an explicitly reviewed noncritical scope justification and cannot substitute for a mandatory ID. A blocked or failed critical requirement prevents acceptance. Unauthorized tests, unsafe resource usage, secrets exposure or fabricated evidence also block acceptance; remediate before continuing. Keep historical failures and blocked rows visible. A local equivalent does not imply hosted CI or merge policy verification.

Before submission, check the complete requirements and project evidence index. The reviewer should be able to reproduce setup, execute the required commands in a clean environment or identify an explicit blocker, examine original red results and verify restoration. Mark each criterion only after review, not because a document or green badge exists.

## 9. Independent implementation and mastery

After completing P0–P7, conduct P8 according to the brief. Have a reviewer select a precise, previously unseen requirement change, withhold any hidden checks from AI and solve the change without AI assistance. Independently identify impacted requirements, write a failing test first, calculate expected results, implement the minimal fix, review diffs and rerun the required tests and gate. Do not discard unaffected tests or silently accept new goldens. Retain actual commands, failing and passing evidence and a written or spoken defence. Self-practice is useful if no reviewer is available, but A20-10 remains pending review.

Be able to explain without assistance:

1. Which failure would a high-coverage suite with weak assertions miss, and which independent oracle detects it?
2. Why can the memory fake pass while real SQLite persistence fails? What does reopening prove and not prove?
3. Why does replay preserve persistent state but not necessarily per-run insert counts?
4. Why is a golden file or round-trip check insufficient to establish correctness?
5. Why does an elapsed deadline or timed-out future not prove that work stopped?
6. How do you know an actual required Python environment executed, rather than being silently skipped or mislabeled?
7. What precise input reproduced one observed defect, and what remaining cases or schedules are untested?

Outside the no-AI assessment, you may use AI to explain a traceback or suggest cases. Keep an assistance record, review code and test diffs, distrust claims of success without execution and do not give coding agents secrets or broad shell permissions. Never permit an agent to weaken independent assertions, remove required tests, forge reports, run unauthorized fuzzing or blindly accept baseline changes. The independent holdout remains outside the agent context.

## 10. Next steps and module completion

Use the [project brief](01-regression-property-and-failure-test-suite.md) as the detailed implementation specification. Finish and review the evidence packet, resolve failed or blocked criteria, and retain the independent defence. Transfer the approach to later stage projects for data quality/transformation, validation libraries, streaming/log processing and production Python applications, as described in §16 of the brief. The same evidence principles apply to AI engineering data and job pipelines; deterministic software tests do not by themselves establish model quality.

The following module-level documents are separate scheduled curriculum files, not part of this project README. Their links will work once they are supplied in the original tree:

- [Module entry point](../README.md) — module scope and full study navigation (scheduled 67/69).
- [Module completion gate](../completion-gate.md) — assessment of module-wide competencies, evidence and remediation (scheduled 68/69).
- [Module practice questions](../practice-questions.md) — independent retrieval and applied assessment (scheduled 69/69).

The project is accepted only after the specified implementation, all mandatory evidence and independent review; module completion additionally requires its own gate. Keep documentation design, project implementation, project acceptance and learner competency as distinct statuses.
