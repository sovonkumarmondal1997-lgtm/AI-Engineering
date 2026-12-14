# Module 20 — Advanced Testing and Test Architecture

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C05-Software Quality, Security and Production Engineering/`  
**Location:** `20-Advanced-Testing-and-Test-Architecture/README.md`  
**Scheduled position:** 67/69 (category), 15/17 (module)  
**Document role:** Module entry point and learning navigation

## 1. Start here — purpose and outcomes

Start with the [coverage lesson](SC01-Coverage-Mutation-and-Test-Effectiveness/01-coverage-line-branch-and-what-it-really-means.md) **after** completing the readiness check in §3. This module teaches how to construct a risk-based automated verification system that detects behavioral failures across code, interfaces, processes and environments. Its focus is not a large number of tests or a visually green dashboard: it is the ability to decide which risks matter, design meaningful checks, reproduce a defect, correct it and defend the resulting evidence.

Module 09 established test levels, assertions, fixtures, doubles, isolation and systematic debugging. Module 17 added secure coding and trust boundaries; Module 18 added operational reliability, configuration, idempotency and recovery. Here you combine those skills into advanced test architecture. The same principles later support production Python, data and AI engineering; an accurate schema or retry contract is a different question from whether a model makes accurate predictions.

### 1.1 Learning outcomes

On completion you should independently be able to:

- Design a requirement-to-test mapping with independent expected values, normal, boundary, invalid and failure cases; distinguish unit, integration, contract and process-level verification.
- Interpret statement and branch coverage, detect misleading green tests through selected mutations, and reason about survivors without manipulating the denominator.
- Organize pytest fixtures, collection, configuration, plugins and reports with controlled scope and cleanup.
- Establish deterministic golden files and justify semantic changes; detect flaky state, order and environment dependencies rather than hide them with reruns.
- Test the actual CLI process, control clocks and randomness, reproduce a selected race, propagate worker errors and clean up resources within reviewed bounds.
- Use small, authorized, bounded fuzzing campaigns; write independently justified properties and run Hypothesis, retain reproducible counterexamples and regressions; check a shared contract against different implementations.
- Execute and audit a runtime matrix using tox or Nox, enforce meaningful local CI gates, interpret failure reports and preserve trustworthy evidence.
- Independently implement a changed requirement and defend your tests, design choices and limitations without AI.

**Exit outcome:** demonstrate a requirement-mapped suite, selected mutant detection, deterministic fixtures and failure triage; record actual runtime-matrix evidence and defend assertions independently. The module owns testing architecture and evidence, not mathematical proof of all software behavior, advanced scheduling theory, native-code security fuzzing, enterprise CI infrastructure or production certification.

**Workload:** the category roadmap estimates 28–44 focused hours for Module 20. The detailed capstone brief estimates 25–40 focused hours after prerequisites for that project. These are planning estimates from different documents, not a promise of elapsed time or two confirmed additive allocations. Schedule enough time for the labs, independent drills, capstone and reassessment; extend if a prerequisite or required tool is missing.

## 2. Original module structure and navigation

The scheduled curriculum contains five technical subcategories, twelve numbered lessons and five supporting/project files (17 Markdown files in total). This is the supplied execution tree, not the separate learner application repository. Preserve its filenames and paths. The numbering of the filenames is intentionally not the study order.

```text
20-Advanced-Testing-and-Test-Architecture/
├── SC01-Coverage-Mutation-and-Test-Effectiveness/
│   ├── 01-coverage-line-branch-and-what-it-really-means.md
│   └── 02-mutation-testing.md
├── SC02-Pytest-Architecture-Snapshots-and-Isolation/
│   ├── 03-pytest-plugins-hooks-and-conftest-architecture.md
│   ├── 04-snapshot-and-golden-file-testing.md
│   └── 05-flaky-tests-and-test-isolation.md
├── SC03-CLI-Time-Randomness-and-Concurrency-Testing/
│   ├── 06-testing-cli-and-subprocess-programs.md
│   └── 07-testing-time-randomness-and-concurrency.md
├── SC04-Fuzzing-Properties-and-Contract-Testing/
│   ├── 09-fuzzing-basics.md
│   ├── 10-property-based-testing-with-hypothesis-and-invariants.md
│   └── 11-contract-tests-and-deterministic-fixture-data.md
├── SC05-Runtime-Test-Matrices-CI-and-Failure-Triage/
│   ├── 08-test-matrices-with-tox-and-nox.md
│   └── 12-ci-quality-gates-test-reports-and-failure-triage.md
├── Projects/
│   ├── 01-regression-property-and-failure-test-suite.md
│   └── README.md
├── README.md
├── completion-gate.md
└── practice-questions.md
```

| Subcategory | Purpose |
|---|---|
| [SC01 — Coverage, Mutation and Test Effectiveness](SC01-Coverage-Mutation-and-Test-Effectiveness/) | Measure execution, then challenge behavioral assertions with controlled faults. |
| [SC02 — Pytest Architecture, Snapshots and Isolation](SC02-Pytest-Architecture-Snapshots-and-Isolation/) | Design maintainable fixture architecture, reviewed output baselines and reproducible isolated tests. |
| [SC03 — CLI, Time, Randomness and Concurrency Testing](SC03-CLI-Time-Randomness-and-Concurrency-Testing/) | Exercise external interfaces and control sources of nondeterminism; use bounded synchronization. |
| [SC04 — Fuzzing, Properties and Contract Testing](SC04-Fuzzing-Properties-and-Contract-Testing/) | Explore input spaces safely; verify invariants and shared behavior using independent oracles. |
| [SC05 — Runtime Test Matrices, CI and Failure Triage](SC05-Runtime-Test-Matrices-CI-and-Failure-Triage/) | Verify actual runtime compatibility, aggregate required results and investigate failures. |
| [Projects](Projects/) | Integrate the techniques into an independent practical assignment. |

The parent discipline and category roadmap also identify `roadmap-Advanced-Testing-and-Test-Architecture.md`. It is not listed in the supplied 17-file schedule. No separate roadmap is assumed available here; use the recommended sequence in §4 and the authoritative category roadmap. Do not create or count the extra file unless the curriculum owner authorizes the inventory change.

| Supporting file | Role |
|---|---|
| [Project specification](Projects/01-regression-property-and-failure-test-suite.md) | Normative assignment requirements, architecture, test families, milestones and acceptance IDs. |
| [Project README](Projects/README.md) | Setup, implementation navigation and evidence workflow for the assignment. |
| [Module README](README.md) | This entry point: prerequisites, sequence, module-wide assessment and transfer. |
| [Completion gate](completion-gate.md) | Module-wide competency and evidence assessment; next scheduled document (68/69). |
| [Practice questions](practice-questions.md) | Independent retrieval, applied reasoning and coding assessment; scheduled 69/69. |

The last two documents are scheduled separately. Their links are intended for the original curriculum location when supplied; they are not claims that those assessments have already been delivered. For individual downloaded files, restore the original folder layout to navigate relatively. The detailed content and expected outcomes live in the linked lessons, not in this index.

## 3. Prerequisites and entry readiness

Module numbers identify curriculum content, not necessarily the order in which categories were authored. In particular Module 19 belongs to the next category C06 but its relevant concurrency knowledge is needed here. Preview only what is required before learning advanced testing, then return to the full concurrency module when appropriate. Likewise the M24 compatibility preview is not a requirement to finish all of advanced runtime engineering first.

| Upstream knowledge | What to verify before using it here | Remediation if missing |
|---|---|---|
| C01 computational thinking, invariants and Python fundamentals | Implement a small pure function, write preconditions and expected results independently; trace state before/after. | Revisit the relevant foundational exercises. |
| M07 CLI and JSON; M08 package engineering, environments and Git | Explain `python -m`, args, stderr/exit codes, JSON types, imports and dependency isolation; create venv. | Run a small local CLI and record identity; distinguish package install from source import. |
| M09 testing and systematic debugging | Write normal, boundary and exception cases; reproduce a regression before fixing; use fixtures and test doubles. | Revisit 09.02–04, 09.07–10, in particular temporary paths and isolated state. |
| M11 interfaces / M16 software design | State the behavioral and exception contract, identify seams and know fake versus real adapter. | Write a two-implementation interface and verify literal expected results. |
| M14 time/randomness | Explain wall time versus monotonic elapsed duration and local seeded RNG. | Preview clocks and reproducibility before lesson 07. |
| M15 parsing | Validate small bounded text/bytes; distinguish malformed input from an unexpected exception. | Write a small parser with a length guard before lesson 09. |
| M17 Secure Python Coding | Identify trust boundaries, safe local files/commands, SQL binding, secret handling and dependency provenance. | Revisit input validation, resource limits and authorized local testing. |
| M18 Production Habits | Explain startup validation, safe logs, idempotency, retry classification, deadlines and recovery. | Model a repeated operation and show why an ambiguous commit cannot be blindly retried. |
| M19 concurrency (C06) | Explain threads/tasks, shared state, locks/events, bounded waits, exceptions and cleanup. | Use the lesson 07 prerequisite bridge; complete required M19 concepts before the full concurrency project work. |
| M23 review preview / M24 compatibility preview | Review a diff of a golden and recognize runtime/dependency compatibility boundaries. | Learn just the review/compatibility concepts; defer their full depth to the owning modules. |

### 3.1 Readiness diagnostic (independent, before references)

Use only synthetic inputs and a private workspace. Write a simple function that returns the total of a list of nonnegative exact integer counts and rejects invalid input. State an empty-list policy, a negative-value exception contract and whether `bool` is acceptable before coding. Write independent expected results for `[]`, `[0]`, `[2,3]`, negative and boolean cases. Make one boundary defect, show the relevant test fails, then restore and rerun. Explain why executing the line of code is not sufficient to detect a wrong result.

Then make a local venv, print its Python identity, collect the tests, and explain how a fixture or temporary directory prevents state from leaking between tests. State which effects are outside the test boundary. Record the actual command, exit status, test IDs and sanitized diagnostics. Do not make the diagnostic a new mandatory project with extra infrastructure. It is a check that you can start the lessons; remediation is to revisit the relevant prerequisite and repeat with a different case.

For lesson 07, separately explain why a waiting future cannot forcibly terminate a running thread and why scheduler order is not fixed by a random seed. If you cannot explain these, use the lesson's prerequisite bridge and M19 before attempting concurrent work. Mark any missing prerequisite pending rather than guessing mastery.

## 4. Recommended learning sequence and lesson outcomes

Study **01 → 02 → 03 → 04 → 05 → 06 → 07 → 09 → 10 → 11 → 08 → 12**, not filename sorting. First measure and challenge tests, then build reliable test structures, then control external behavior and input variation, then verify runtime and CI integration. The project follows the twelve lessons; it is not a substitute for them.

| Study order / category position | Lesson | Prerequisite | Theory to understand | Practical evidence to retain |
|---|---|---|---|---|
| 01 / 53 | [01 — Coverage: line, branch and meaning](SC01-Coverage-Mutation-and-Test-Effectiveness/01-coverage-line-branch-and-what-it-really-means.md) | M09; M08 test tools | Execution opportunities, statement and branch destinations; coverage is not an oracle. | Measure baseline, explain missing transitions, add boundary checks; demonstrate a covered defect that survives a weak assertion. |
| 02 / 54 | [02 — Mutation testing](SC01-Coverage-Mutation-and-Test-Effectiveness/02-mutation-testing.md) | 20.01; M09 regression | Selected changes to implementation; killed, surviving, equivalent, invalid and timeout outcomes. | Test baseline green, apply one mutant in a disposable copy, retain failure or survivor analysis and restore; justify score denominator. |
| 03 / 55 | [03 — pytest plugins, hooks and conftest architecture](SC02-Pytest-Architecture-Snapshots-and-Isolation/03-pytest-plugins-hooks-and-conftest-architecture.md) | 09.02/09; M08 packaging | Collection and fixture lookup, scope/dependencies, hooks, markers, plugin trust. | Shared fixture across subdirectories, reversed ordering, strict marker selection and collection; detect a missing required test. |
| 04 / 56 | [04 — Snapshot and golden-file testing](SC02-Pytest-Architecture-Snapshots-and-Isolation/04-snapshot-and-golden-file-testing.md) | 09.03; M07 JSON; M23 review preview | Reviewed expected data, exact bytes versus semantic equality, deterministic normalization. | Calculate baseline independently, show wrong total/order diff; update only for an approved requirement and preserve review. |
| 05 / 57 | [05 — Flaky tests and test isolation](SC02-Pytest-Architecture-Snapshots-and-Isolation/05-flaky-tests-and-test-isolation.md) | 09.09; 20.03 | Shared state, environmental dependencies, timing and resource interference; failure reproduction. | Reproduce order-sensitive test, reverse order, isolate scope and rerun; record counts and remaining untested conditions. |
| 06 / 58 | [06 — Testing CLI and subprocess programs](SC03-CLI-Time-Randomness-and-Concurrency-Testing/06-testing-cli-and-subprocess-programs.md) | M07 CLI; M08 import execution; 18.03 | Actual argv, streams, exit status, working directory, environment and installed artifact. | Check success/error stdout and stderr, files, direct-child timeout and cleanup; distinguish function from process result. |
| 07 / 59 | [07 — Testing time, randomness and concurrency](SC03-CLI-Time-Randomness-and-Concurrency-Testing/07-testing-time-randomness-and-concurrency.md) | M14; M19; 18.09 | Wall versus monotonic time, injected clocks/sleeper/RNG; coordination and worker errors. | Assert deadline boundaries, replay seed, use checked Event/Barrier waits and bounded cleanup; verify an invariant, not all schedules. |
| 08 / 60 | [09 — Fuzzing basics](SC04-Fuzzing-Properties-and-Contract-Testing/09-fuzzing-basics.md) | 09.04; 17.10; M15 parsing | Bounded local random, structured and mutation-based input exploration; failure oracle and corpus. | Use synthetic bytes, enforce input/iteration/time/memory bounds, replay failure bytes, minimize and retain regression. |
| 09 / 61 | [10 — Property-based testing with Hypothesis and invariants](SC04-Fuzzing-Properties-and-Contract-Testing/10-property-based-testing-with-hypothesis-and-invariants.md) | 09.04; C01 invariants; 20.09 | Strategies, constraints, generated properties, shrinking, example database and replay. | Execute real Hypothesis with independent invariants and regression; finite enumeration separately labelled if blocked. |
| 10 / 62 | [11 — Contract tests and deterministic fixture data](SC04-Fuzzing-Properties-and-Contract-Testing/11-contract-tests-and-deterministic-fixture-data.md) | M11 interfaces; M16 API design; 09.07 | Shared requirements across implementations, exception/data semantics and independent fixture data. | Run same contract on memory fake and real SQLite adapter; detect broken fake and coupled encoder/decoder defect. |
| 11 / 63 | [08 — Test matrices with tox and Nox](SC05-Runtime-Test-Matrices-CI-and-Failure-Triage/08-test-matrices-with-tox-and-nox.md) | M08 environments; M24 compatibility preview | Isolated interpreters and dependency sets; environment identity, missing rows and evidence. | Execute configured rows with actual versions, audit required inventory and failures; unavailable interpreter/tool is BLOCKED. |
| 12 / 64 | [12 — CI quality gates, test reports and failure triage](SC05-Runtime-Test-Matrices-CI-and-Failure-Triage/12-ci-quality-gates-test-reports-and-failure-triage.md) | 09.10; 20.01–11; M08 Git | Local gates, machine-readable reports, CI aggregation and systematic failure classification. | Produce actual red/green gate runs; reject omitted or skipped tests and low coverage; document hosted status and reviewed triage. |

### 4.1 Learning method for every lesson

1. Read the lesson and explain the mechanism, applicability and a counterexample in your own words. Predict the behavior of the guided code before running it.
2. Create an isolated lab in a private learner workspace; run the original baseline and record versions and observed outputs, not merely the expected transcript.
3. Produce an independent failing example that is allowed by the lesson's safe-execution policy. Reproduce it with the smallest relevant setup, check the failure reason, implement the correction and rerun the affected and broader required suite.
4. Complete each lesson's independent exercises and mastery checks. Write expected results from the requirement, not from running the implementation. Save code, diffs, failure and restoration evidence; explain untested conditions.
5. After each subcategory, explain how the techniques complement one another. For example, a green round-trip test may hide a shared encoding defect; a full coverage report may hide a wrong boundary; a skipped matrix row is missing evidence. Use the appropriate technique, not a tool for its own sake.

A lesson's observed author-side demonstration may help you learn, but it is not your execution. Do not treat a copied result, an AI-generated explanation, or a reference test count as your competency. Where a tool is unavailable, complete independent safe fallback exercises and label the actual tool outcome BLOCKED. Keep mandatory tool verification open rather than treating fallback as equivalent.

## 5. Tools, environments and reproducibility

### 5.1 Scope and tool roles

The project brief requires ordinary CPython **3.12 and 3.13 on Linux x86-64**, with the same reviewed dependency set in the two mandatory rows. A second dependency profile is optional, and creates four rows only if explicitly declared. The lessons include other illustrative matrices; those do not silently change the project contract. Windows/macOS/free-threaded builds are stretch cases, not implicitly supported. Record interpreter patch version, implementation, platform, architecture, executable, dependency set, plugin loading and actual import origin per environment. A normal laptop with a few GB free RAM and disk suffices as a planning assumption for the small lab; actual limits and installation footprint vary. No GPU, production service or paid cloud account is needed.

| Tool / dependency | Role | Scope |
|---|---|---|
| `venv`, pip, Git | Isolated environments, package identity and reviewed changes | Required; virtual environments are not security sandboxes. |
| pytest (teaching target 9.0.2) | Assertions, fixtures, collection, strict markers and JUnit reports | Required; controlled plugin list. |
| Coverage.py (7.13.3) | Statement/branch and combined opportunity counts | Required; measure intended source/processes. |
| Hypothesis (proposed 6.165.2) | Strategies, actual generated properties, shrinking and replay | Required for A20-05; finite-domain checks complementary only. |
| tox or Nox | Runtime orchestration and per-row evidence | One actual orchestrator required for capstone; study both in lesson 08. |
| `sqlite3`, `unittest.mock`, `subprocess`, `threading`, `concurrent.futures`, `time`, `random` | Local adapter, controlled failures, processes, synchronization, clocks and RNG | Standard library; verify platform differences. |
| Manual selected mutations; optional mutmut | Challenge assertions against explicit implementation defects | Selected manual mutants sufficient for project; automated tool optional and separately reported. |
| Optional snapshot/time-freezing plugins | Alternative tooling | Not a replacement for independent expected data or clock injection. Review provenance/compatibility before use. |
| Ruff, mypy, relevant security tools (Bandit, pip-audit) | Prior quality and security checks as applicable | Apply prior reviewed policy and record actual status; a clean scan is limited evidence. |
| Local CI and authorized hosted CI | Red/green gate, report aggregation, failure triage | Local evidence required; hosted desirable, actual hosted status explicitly recorded. |

These version targets are inherited from the project, not assurances of current availability, security, or compatibility. Verify approved artifact source, release metadata, dependency versions and actual imports first. Use a reviewed requirements/constraints or lock and record transitives; pins alone do not provide a complete reproducible dependency set. Do not silently change versions after a failure. No global installation, unknown package index, disabled certificate verification, real credentials or untrusted plugin.

### 5.2 Workspace preparation (POSIX example)

Create a new private learner workspace, separate from the curriculum Markdown directory. Use the file layout in the lesson being studied or the [project guide](Projects/README.md) for the capstone. The following commands assume CPython 3.13 is installed, a new `.venv` path, and a learner-created reviewed `requirements-dev.txt` before the install command. Run individually and stop on unexpected nonzero exit; capture exit status rather than letting the next successful command mask it.

```sh
python3.13 -m venv .venv
. .venv/bin/activate
python -VV
python -c "import sys, sqlite3; print(sys.executable); print(sys.prefix != sys.base_prefix); print(sqlite3.sqlite_version)"
python -m pip install -r requirements-dev.txt
python -m pip check
python -m pytest --version
python -m coverage --version
```

The identity boolean is expected to be `True` in the standard venv; check actual version and executable. The installer may require approved package-index access, or a reviewed offline wheelhouse. `pip check` validates declared dependency consistency, not vulnerability freedom. A clean environment without the required packages is not a completed setup. Use a dedicated orchestration environment for tox/Nox; actual matrix interpreters must exist or be obtained by an approved reviewed mechanism. A session label is not runtime evidence. Windows users exploring beyond the required Linux matrix can invoke `.venv\Scripts\python.exe` directly or use the appropriate shell activation; do not claim Windows compatibility from that command alone.

Keep environment directories, temporary DBs, `.coverage`, `.pytest_cache`, `.hypothesis`, `.tox`, `.nox`, large reports and secrets out of source control by policy; retain reviewed fixtures, source and test configuration. Do not delete unfamiliar paths. Use unique private run directories, explicit resource budgets and safe cleanup. Freeze the approved dependency configuration only after checking the required runtime rows.

### 5.3 Core local verification workflow

After you create the appropriate package and test suite, follow the project README's precise commands. These commands refer to the proposed `quality_ledger` package and `tests/` in the learner repository, not to an already supplied application:

```sh
mkdir -p evidence
run_dir=$(mktemp -d evidence/run.XXXXXXXX)
export COVERAGE_FILE="$run_dir/.coverage"
python -m pytest --collect-only -q --strict-markers tests
python -m coverage run --branch --source=quality_ledger -m pytest --strict-markers -q --junitxml="$run_dir/junit.xml" tests
python -m coverage report -m
python -m coverage json -o "$run_dir/coverage.json"
```

Preserve collection inventory, process exit status, JUnit output and coverage counts. Run from the reviewed root with the same plugin policy in each row. A missing package/test directory is a setup error, not a reason to generate a passing placeholder. For an expected red experiment preserve its nonzero status and diagnose; never overwrite evidence with a later green run. These individual commands do not by themselves implement the aggregate gate. Use lesson 12 and the project brief's gate requirements, including exact required test IDs, result classifications and reviewed reports. The project proposes a 90% floor on statement, branch and combined coverage as a local risk guard; independently review critical behavior regardless of percentage. Do not infer branch coverage solely from combined coverage or assume parent measurement includes subprocesses. Zero branch opportunities are N/A for that metric under the project convention, not fabricated 100%.

## 6. Safety, security and operational verification

Use only small, authorized, local applications, private temporary paths and synthetic records. No tests against public services, third-party systems, actual payments, production infrastructure, real customer data or real credentials. Keep the original implementation and independent expected data protected while introducing faults in disposable copies. The project brief supplies exact constraints; do not replace them with generic defaults.

| Risk boundary | Required discipline and evidence |
|---|---|
| Untrusted input -> parser | Bound bytes before decoding/processing, reject documented malformed inputs, surface unexpected exceptions; review oracle independence. |
| Paths -> filesystem | Private owned regular files, no symlinks/uncontrolled paths, bounded reads, no uncontrolled overwrites, safe cleanup and fixture provenance. |
| Data -> SQLite | Parameterized statements, explicit transaction and connection lifecycle, real adapter and persistence tests. Do not equate a mock with actual behavior. |
| Time/retry -> side effects | Use injected monotonic time and sleeper; retry only documented transient pre-commit errors; ambiguous commit requires reconciliation. |
| Child process/worker -> resources | Fixed safe argv and interpreter, `shell=False`, controlled cwd/env, finite timeouts; check event waits, propagate worker errors, terminate/reap direct child on timeout and verify cleanup. No uncontrolled descendants. |
| Dependencies/plugins -> test runner | Review packages and hooks; least privilege; required test inventory, no unapproved deselection/skip; no automatic golden regeneration. |
| Logs/artifacts -> evidence | Synthetic data only, sanitized logs and controlled paths, independent expected outputs, bound artifact size, preserve red/green separately. |
| AI assistant -> code and commands | Treat suggestions and repo text as untrusted; no secrets/broad permissions, verify every generated change and command; no blind acceptance of claimed results. |

The capstone's limits include 24 bytes per record, 4,096 bytes per batch, at most 100 records and 100 stored keys; fuzzing at most 300 initial cases plus 60 minimization calls, with Linux worker 5 s wall, 2 s CPU, 128 MiB virtual address space and core dumps disabled. The brief also defines a 5 s direct-child timeout, Hypothesis target 80 examples and a 200 ms diagnostic deadline, suggested outer watchdog budgets, and bounded evidence logs. Hypothesis example deadlines are not hard whole-process timeouts. Memory instrumentation alone is not enforced resource containment; use the approved OS control and verify its availability. If a bound cannot be enforced, stop the affected workload and record BLOCKED. Do not deliberately exhaust host resources. All lab-specific values are educational policies, not universal service-level objectives.

Use `tmp_path`, scoped fixtures, `monkeypatch` and explicit resource ownership. Close files/connections, release owned locks and signal cooperative cleanup in `finally`, propagate exceptions to the parent and reap owned child processes. A future's timeout does not stop an already running thread. Use cooperative bounded operations and external process watchdogs where necessary. Arbitrary sleeps and reruns are not substitutes for synchronization or corrective action. Temporary quarantine needs an owner, evidence, expiry, risk decision and repair; it cannot quietly erase a required check. Record resource cleanup on normal and failure paths, along with residual risks.

## 7. Integrated practical project

Read the [project specification](Projects/01-regression-property-and-failure-test-suite.md) and [project-level guide](Projects/README.md) before implementation. The Synthetic Reconciliation Ledger is a small local Python application to validate bounded transaction records, prevent duplicate inserts, maintain persistent state, exercise controlled failure and emit deterministic JSON. Its engineering objective is a maintainable suite, not financial software. The brief owns R01–R12, exception rules, state model, resource policy and exact acceptance conditions. No complete learner implementation is supplied here.

| Milestone | Main task | Evidence focus |
|---|---|---|
| P0 | Requirements and existing test inventory | Independent expected values and test plan. |
| P1 | Domain and regression tests | Normal, boundary, rejection and state behavior. |
| P2 | Repository and job service | Memory and real SQLite shared contract, rollback/reopen, replay and partial failure. |
| P3 | Deterministic fixtures and CLI | Reviewed JSON golden, exact streams/status and installed/source distinction. |
| P4 | Properties and bounded fuzzing | Actual Hypothesis, independent invariants, bounded local campaign and exact replay. |
| P5 | Coverage and selected mutations | Statement/branch denominators, mutant outcome table and restored suite. |
| P6 | Time, randomness and concurrency | Clock trace, deterministic local RNG, worker errors and cleanup. |
| P7 | Runtime matrices and CI gates | Actual required rows, report audit, deliberate gate failure and restored pass. |
| P8 | Independent assessment and defence | Unseen requirement change, test-first correction, no-AI evidence and reviewer decision. |

The two-file reference specimen in the project brief is intentionally smaller than the learner assignment. It covers parser validation, a dictionary transition and one retry seam only. It omits the full batch, capacity, persistence, CLI, deadline, Hypothesis, concurrency and CI behavior. To rehearse it, extract exactly the two named files from §8 into a separate private workspace with pytest and Coverage.py installed; follow the project guide. Reference tests passing does not mean any A20 acceptance ID is complete. Do not substitute the specimen for the project or copy its oracle from the implementation. Preserve the full project scope and progressive independence.

### 7.1 Acceptance requirements (all mandatory, brief owns detail)

| ID | Required competency/evidence | Initial learner status |
|---|---|---|
| A20-01 | Critical requirements mapped to meaningful positive/negative tests and independent oracle. | Not assessed |
| A20-02 | Reviewed expected collection; no unapproved skips/omissions. | Not assessed |
| A20-03 | Explain coverage gaps and denominators; do not hide excluded behavior. | Not assessed |
| A20-04 | Selected meaningful mutants detected or survivor explained; baseline restored. | Not assessed |
| A20-05 | Actual Hypothesis and shared memory/SQLite contract tests demonstrate failure detection. | Not assessed |
| A20-06 | Independently justified golden and explicitly reviewed changes. | Not assessed |
| A20-07 | Bounded retry/time/concurrency verification, errors and cleanup. | Not assessed |
| A20-08 | All required actual runtime rows executed and identities checked; blocked rows recorded. | Not assessed |
| A20-09 | Deliberate CI gate failure and local red/green evidence; hosted execution separately identified. | Not assessed |
| A20-10 | Independent no-AI holdout and technical defence. | Not assessed |

Manual selected mutation experiments are allowed; they are not a full automated campaign. Actual Hypothesis and chosen tox/Nox orchestration are required. Finite enumeration and manual isolated environments provide useful partial evidence, not replacements. For hosted CI, apply the reviewed local-equivalent policy in the brief and record any hosted limitations. Safety and evidence integrity are preconditions; a critical failure cannot be averaged away.

## 8. Assessment, completion and remediation

Use the [completion gate](completion-gate.md) and [practice questions](practice-questions.md) when available. The module gate is broader than project acceptance: demonstrate each lesson mastery check, all mandatory project criteria, safe execution and independent explanation. Do not treat reading, copying code, passing the small reference suite, high coverage, a successful install or a clean static scan as mastery.

### 8.1 Required evidence packet

Maintain an independently reviewable record using the project brief's documentation guidance and approved shared standards when available. The shared directory at `../../00-Shared_Standards_and_Templates/` contains the designated `test-plan-and-edge-case-template.md`, `architecture-decision-record-template.md`, `code-review-checklist.md`, `security-and-data-handling-checklist.md`, `project-readme-template.md` and `completion-evidence-template.md` in the original tree; use the actual approved versions, not inferred template content. Suggested organization: requirement/test IDs and risks; test plan and reviewed expected values; code/configuration revision and diffs; actual test collection, statuses and JUnit output; statement/branch counts and gap explanations; mutation plan, result classes and restoration; golden provenance and diff; seed, generator settings, exact failing input and regression; clock/retry traces and worker lifecycle; per-row runtime/dependency identities; local gate red/green and hosted status; triage ticket with root cause, corrective action and residual risk; no-AI challenge and reviewer decision. Record actual commands, versions, environment, failures/skips/untested behavior, review date and disposition. Avoid secrets and avoid unnecessary large artifacts.

### 8.2 Review procedure

| Status | Meaning | Next action |
|---|---|---|
| NOT ASSESSED | No learner evidence evaluated. | Attempt independently and submit actual evidence. |
| BLOCKED | Required prerequisite, interpreter, tool, authorization or evidence unavailable. | Resolve dependency; record blocker and safe partial results separately. |
| NEEDS REWORK | A mandatory check or explanation failed, or evidence is insufficient. | Reproduce, identify cause, revise, rerun the affected and full required checks. |
| PASS | Applicable mandatory requirements satisfied by independently reviewable evidence. | Record reviewer and remaining limitations; proceed only after all required gates pass. |

A module-wide PASS requires every critical criterion and the independent assessment, not an average percentage. If a test fails, classify product regression, oracle/fixture defect, environment/setup issue, timing/resource interference, or evidence/gate defect. Record the first failure without retry masking; reduce to a reproducer, verify requirements, correct the appropriate layer and rerun. If a tool is unavailable, do not invent results or mark a skipped environment as successful. A missing reviewer means independent verification is pending, even if self-practice is useful.

Attempt practice questions in writing before consulting the lessons; give an example or counterexample for conceptual answers and write runnable tests for coding tasks. For the independent defence, explain coverage versus effectiveness, an equivalent mutant, when a golden may change, why a clock is injected, contracts versus properties, and why a skipped matrix row is not a pass. These are orientation prompts from the roadmap, not answers to the future assessment. Retain independent holdout cases outside the AI context. Use AI for explanation or review in permitted practice, never during the no-AI holdout; independently validate code, assertions, commands and evidence. Reject test deletion, weakened oracles, automatic snapshot updates, unapproved skips and untrusted plugin additions. Reassess after targeted revision on a different case to demonstrate transfer.

## 9. Curriculum relationships and progression

This is the final technical module in C05. Complete its project, practice and competency gate before recording the category as complete. Other C05 modules remain the authority for foundational pytest/debugging (M09), secure coding (M17) and production habits (M18); apply those controls here rather than re-teaching their complete theory. Relevant M19 knowledge may be learned early because concurrency testing depends on it. Continue the full C06 Concurrency, Parallelism and Performance Engineering track (including M19 and M21 performance engineering) after closing the applicable prerequisites; performance tests need explicit measurement design rather than timing assertions that flake. C07 Advanced Python Language and Runtime Engineering develops deeper language/runtime and compatibility knowledge, including the later full M24 material. These category relationships do not renumber modules or imply all downstream prerequisites are already satisfied.

Transfer the same requirement-mapped verification discipline to stage projects `03-data-quality-and-transformation-pipeline` (schema and transformation invariants), `06-reusable-python-validation-library` (input contracts and boundary properties), `08-streaming-log-processing-toolkit` (bounded parser, local failure replay and deterministic fixtures) and `10-production-python-application` (compatibility, operational failures, reports and CI gates). In AI engineering, use the same techniques for deterministic ingestion, evaluation-record integrity, inference-job idempotency, API contracts and resource cleanup. Model quality and probabilistic evaluation require their own metrics, datasets and evaluation procedures; passing software tests is not a model-quality claim.

**Your next learning action:** complete the readiness diagnostic, then open [01 — Coverage: line, branch and what it really means](SC01-Coverage-Mutation-and-Test-Effectiveness/01-coverage-line-branch-and-what-it-really-means.md). Work in the study order in §4, integrate the capstone, then complete the module gate and independent practice. Curriculum file-design progress and learner mastery are distinct; no learner completion is recorded by this README.
