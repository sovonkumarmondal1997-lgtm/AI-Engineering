# Module 24 — Modern Python Language Features and Version Compatibility

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `24-Modern-Python-Language-Features-and-Version-Compatibility/`  
**File:** `README.md` (module root)  
**Schedule:** Category 09/44; module 09/11.  
**Learning depth:** Core, with modern template-string and runtime-build extensions.  
**Estimated study effort:** 16–26 hours, including the integrated project, excluding prerequisite remediation, environment provisioning and additional review.

> Start here before opening an individual lesson. This document is the module's learning navigator, not an implementation README or proof that you have completed the module. Use the numbered lessons for teaching, the project specification for implementation requirements, and the module completion gate for competency verification.

## 1. Module overview and learning objectives

A Python library can work perfectly on a developer's computer and fail in a customer's environment before a single application statement executes. The customer may use another Python version, a different interpreter build, a different operating system, a missing dependency or an incompatible native wheel. Even when the program runs, a changed default or removed API may alter its behavior. This module teaches you how to reason about those differences, test them, and migrate software without silently breaking its consumers.

You will move from language-level behavior to full compatibility engineering. Start with f-strings and structured template strings, then learn the warning system and how API deprecation communicates a planned change. Next, establish a version-support policy and identify the precise boundary between supported syntax and available runtime capabilities. Finally, qualify dependencies and plan a regression-first migration with a documented recovery route.

### 1.1 What you should be able to do

After completing the lessons, exercises, project and assessments, independently demonstrate the ability to:

- Explain when string interpolation expressions execute, how conversion and formatting work, and how a t-string differs from an f-string and `string.Template`.
- Select an appropriate formatting mechanism and renderer; apply output-context-specific safety rather than assuming that string interpolation sanitizes values.
- Investigate, capture and test warnings, distinguish deprecated functionality from removed functionality, and preserve an existing public interface during a documented transition.
- Interpret Python release information, distinguish upstream maintenance from your own product support policy, and inspect the actual interpreter, version and build.
- Locate parser, compilation, import, runtime and behavior incompatibilities; design a compatible common-source boundary and justify any compatibility wrapper.
- Interpret package metadata, dependency constraints, wheel tags and ABI requirements, and construct runtime and library matrices supported by actual installation and execution evidence.
- Establish characterization tests before modifying an application; preserve API, CLI, data-format and error contracts while changing its runtime and dependencies.
- Build and verify pinned artifacts, execute a multi-environment regression plan, investigate performance risks, rehearse rollback and defend a release or hold decision.
- Independently inspect and verify AI-generated suggestions without weakening tests or fabricating compatibility results.

### 1.2 Position in the curriculum

This is the first module in C07's learning sequence. It extends foundational Python programming and software engineering into version-aware language and package behavior. It uses the earlier modules on functions, objects, typing, exceptions, package management, public APIs, testing, security and profiling. You do not need to know how to implement a compiler or interpreter to complete it.

Module numbers organize the stored curriculum; they are not an assertion that every lower-numbered module is a hard prerequisite. Initial Module 22 distribution knowledge supports the project, and you should revisit Module 24's compatibility checks when doing Module 22 release qualification. Module 25 notebook work is not a hard prerequisite, but use fresh processes rather than hidden notebook state for compatibility experiments.

### 1.3 Central engineering model

```text
Consumer contract and intended support policy
                  |
                  v
Language / parser / compilation checks
                  |
                  v
Runtime, build, dependencies and artifact checks
                  |
                  v
Actual clean installation + import + behavioral tests
                  |
                  v
Per-environment evidence + regression + rollback review
                  |
                  v
Verified within stated scope, or explicit HOLD
```

An upstream-supported version, an installer-eligible configuration, a successful import and a tested application configuration are four different claims. A missing required runtime is an unresolved verification requirement, not an invitation to relabel a local result.

## 2. Complete module tree and file navigator

The following is the exact 11-file execution tree supplied for this module. Retain the names, numbering and directory structure when placing the downloaded Markdown files into your curriculum repository.

```text
24-Modern-Python-Language-Features-and-Version-Compatibility/
├── SC01-Modern-String-Features-and-Deprecation-Awareness/
│   ├── 01-f-string-internals-and-template-strings.md
│   └── 02-the-warnings-module-and-deprecations.md
├── SC02-Version-Feature-and-Runtime-Compatibility/
│   ├── 03-python-version-differences-and-supported-release-matrix.md
│   ├── 04-feature-availability-and-version-specific-syntax-checks.md
│   └── 05-supported-runtime-and-library-compatibility-matrix.md
├── SC03-Migration-and-Backward-Compatibility-Testing/
│   └── 06-migration-with-deprecation-tests-and-backward-compatibility.md
├── Projects/
│   ├── 01-python-version-migration-and-compatibility-check.md
│   └── README.md
├── README.md
├── completion-gate.md
└── practice-questions.md
```

The parent discipline inventory also lists two additional root-level entries: `roadmap-Modern-Python-Language-Features-and-Version-Compatibility.md` (primary module learning plan) and `roadmap-Modern-Python-Language-Features.md` (supplementary feature-oriented plan). Their original bodies are not supplied and neither is in the authorized 11-file schedule. Retain them if already present in your repository; do not create, delete, merge or count them as completed through this README. The supplied C07 category roadmap is the planning reference in the meantime.

### 2.1 SC01 — Modern String Features and Deprecation Awareness

Purpose: learn how modern string expressions and structured templates work before investigating the lifecycle of changing language/library features. This is more than a recap of basic string formatting from Module 02.

| Lesson | What to learn | Evidence to produce |
|---|---|---|
| [24.01 — F-string internals and template strings](SC01-Modern-String-Features-and-Deprecation-Awareness/01-f-string-internals-and-template-strings.md) | Replacement fields, evaluation order, conversions, format mini-language, AST awareness, PEP 498/701, PEP 750 t-strings and restricted rendering | Formatter results and failure cases, evaluation trace, template comparison and isolated 3.14 extension or blocked record |
| [24.02 — The warnings module and deprecations](SC01-Modern-String-Features-and-Deprecation-Awareness/02-the-warnings-module-and-deprecations.md) | Warning categories, filters, caller attribution, capture, strict policy, deprecation and backward-compatible API change | Warning capture and negative tests, preserved old data-loader behavior, intentional warning contract and dependency warning triage |

### 2.2 SC02 — Version, Feature and Runtime Compatibility

Purpose: establish which Python versions and environments a product intends to support, determine which syntax and APIs are available, then collect actual interpreter and dependency evidence instead of inferring compatibility from a version number.

| Lesson | What to learn | Evidence to produce |
|---|---|---|
| [24.03 — Python version differences and supported release matrix](SC02-Version-Feature-and-Runtime-Compatibility/03-python-version-differences-and-supported-release-matrix.md) | Release lifecycle, PEPs and release notes, structured version comparisons, interpreter identity and application-specific policy | Dated support decision, runtime identity report, version-policy tests and proposed release matrix |
| [24.04 — Feature availability and version-specific syntax checks](SC02-Version-Feature-and-Runtime-Compatibility/04-feature-availability-and-version-specific-syntax-checks.md) | Parser vs runtime failures, `compile`, AST limits, capability probes, optional imports, backports and real interpreter checks | Actual compile results, controlled syntax rejection, native/fallback behavior, isolated modern adapter and missing-row status |
| [24.05 — Supported runtime and library compatibility matrix](SC02-Version-Feature-and-Runtime-Compatibility/05-supported-runtime-and-library-compatibility-matrix.md) | Metadata, markers, dependencies, lockfiles, wheel tags, ABI, platforms and free-threaded build awareness | Local hash-pinned artifact experiment, conflict rejection, dependency/runtime matrices and explicit native-backend qualification limits |

### 2.3 SC03 — Migration and Backward Compatibility Testing

Purpose: integrate the previous five lessons into a controlled change that preserves existing consumer behavior and provides recovery evidence.

| Lesson | What to learn | Evidence to produce |
|---|---|---|
| [24.06 — Migration with deprecation tests and backward compatibility](SC03-Migration-and-Backward-Compatibility-Testing/06-migration-with-deprecation-tests-and-backward-compatibility.md) | Inventory, baseline characterization, controlled change, compatibility wrapper, strict warning tests, serialization, matrix testing, performance and recovery | Baseline/candidate comparison, immutable regression evidence, warning and CLI tests, migration ADR, bounded timings and rollback rehearsal |

### 2.4 Project and supporting documents

| File | Purpose and when to use it |
|---|---|
| [Project specification](Projects/01-python-version-migration-and-compatibility-check.md) | Independent integrated assignment: exact FR1–FR10 contracts, starter package and local dependencies, eight milestones, T01–T26 scenarios, M24-A1–A8 acceptance and defence. Read before implementing. |
| [Projects/README.md](Projects/README.md) | Operational project navigator: workspace, setup, build, install, test, evidence, troubleshooting and recovery commands. Use alongside the specification, not instead of it. |
| `README.md` (this file) | Module overview, original inventory, prerequisite checks, learning order and evidence handoff. |
| [completion-gate.md](completion-gate.md) | Module-wide competency and evidence verification. Use to decide whether all mandatory requirements are satisfied. |
| [practice-questions.md](practice-questions.md) | Closed-notes conceptual, prediction, debugging and engineering assessment. Attempt independently and remediate gaps before final acceptance. |

The last two links are scheduled paths. If those documents have not yet been delivered, retain the paths and use each lesson's own assessment in the interim; do not infer an approved module gate or treat a missing assessment as passed. The directory layout describes curriculum documents; the project implementation belongs in a separate practice workspace, not in these folders.

## 3. Prerequisite knowledge and entry diagnostic

You are expected to have covered the relevant preceding curriculum concepts, not to have memorized every API. Use the following no-AI diagnostic before starting; review the corresponding modules if you cannot complete a task or explain its failure. These are entry checks for learning readiness, not a replacement for earlier completion gates.

| Earlier curriculum owner | Knowledge needed | Demonstration before proceeding |
|---|---|---|
| Computer Fundamentals; terminal/Linux foundations | Files, processes, architecture, executable selection and shell exit status | Start an owned process using a chosen interpreter; identify its executable and distinguish shell status from stdout. |
| 02 — Python core language and data types; 03 — Control flow and iteration; 04 — Functions, scope and functional programming | Text, expressions, scope, functions, control flow | Format a number and a label; predict evaluation order and explain a function that raises on invalid input. |
| 06 — Exceptions, validation and resource management; 07 — Text files, structured data and CLI; 14 — Standard library toolkit; 15 — Bytes, binary data and advanced text processing | Explicit validation, UTF-8, JSON, UTC, subprocess I/O and resource lifetime | Read a bounded UTF-8 fixture, reject a malformed record, and state the CLI exit and output contract. |
| 10 — Object-oriented programming; 11 — Python typing and interface contracts; 12 — Iterators, generators, decorators and context managers; 13 — Advanced Python data model | Object formatting protocols, contracts, iteration and context managers | Explain the difference between `str`, `repr`, and a format specification; distinguish a type annotation from actual validation; use a context manager. |
| 08 — Modules, packages, dependencies and code quality; 16 — Software design principles, patterns and library API design; initial 22 — Packaging, distribution and publishing | Imports, environment isolation, version metadata, dependency and public API contracts | Create a clean venv, distinguish distribution name from import name, inspect metadata, and explain an API change that would break a caller. |
| 09 — Testing and systematic debugging; 17 — Secure programming; 18 — Production engineering; 20 — Advanced testing | Regression tests, safety, evidence and CI matrices | Create an independent expected result and failing test, then fix the failure without changing the oracle; explain a skipped matrix row. |
| 21 — Performance engineering | Bounded profiling/benchmarking and memory awareness | Identify a fixed workload, record timing repetitions and explain why one timing sample does not establish a speed improvement. |

Record each diagnostic as demonstrated, remediation required or blocked, together with the evidence and date. Revisit the exact earlier lesson relevant to the gap. For the integrated project, complete the more specific entry diagnostics in its specification §1.2, including a local wheel build and isolated installation. Do not claim to have passed a prerequisite merely because a generated example or a course note exists.

## 4. Recommended learning sequence and time allocation

The category roadmap proposes the following workload. It is a planning estimate, not a deadline or assessment score; the detailed files contain additional exercises and optional investigations that may take longer.

| Study phase | Order | Estimated hours | Advance when you can show |
|---|---|---:|---|
| Preflight | Entry checks and applicable standards | Separate estimate | Prerequisites demonstrated or a remediation plan in progress |
| Modern strings and warnings | 24.01 → 24.02 | 4–6 | Formatting and warning behavior explained and independently tested |
| Version policy through migration | 24.03 → 24.04 → 24.05 → 24.06 | 8–12 | Release policy, actual syntax checks, compatibility matrix and baseline-first migration evidence |
| Integrated project | Project 01 with its project README | 4–8 | Independent implementation, artifact and runtime matrix, regression and recovery evidence |
| **Total** | All core lessons and project | **16–26** | Project acceptance and module assessment reviewed; further work if blocked |

Complete the prerequisite review first. Then read the numbered lessons in order; the `SC` directories group related knowledge, rather than representing optional tracks. Attempt the module practice questions after studying the six lessons and before the final independent project defence. Use them again after remediation and at the completion gate. The project requires integration of all six lessons, not a copy of the guided migration in 24.06.

### 4.1 Repeatable method for every lesson

1. Read the explanation and applicable version-specific documentation. Identify what is a language guarantee, a library contract, a CPython-specific observation or an expected example result.
2. Predict the result and at least one failure case before executing the example. Explain why the result follows from the stated mechanism.
3. Type or implement the example in a fresh owned scratch workspace, using the intended interpreter. Do not concatenate unrelated examples or execute a newer-syntax file on the baseline by accident.
4. Modify one input or behavior, add an independent edge-case test and intentionally reproduce a controlled failure. Diagnose the failure before changing the implementation.
5. Complete the guided lab and independent exercises, then answer the lesson's assessment without AI first. Preserve command results, test status, limitations and a short explanation.
6. Transfer the skill into the integrated project. Revisit earlier lessons if you cannot independently defend the design.

## 5. Required environments and tools

### 5.1 Runtime selection

The teaching baseline is **conventional CPython 3.13**. Use an approved maintained patch, record the exact version you actually run, and do not downgrade merely to match an earlier demonstration. The prior local specimens used 3.13.5; this is an observation, not a deployment recommendation. Python 3.14 is needed for actual template-string demonstrations and the target project rows; Python 3.15 is an evaluation target. Use the current [Python release status](https://devguide.python.org/versions/) and [official downloads](https://www.python.org/downloads/) when provisioning. As of 13 December 2026, 3.13 is security-only, while 3.14 and 3.15 are in bug-fix maintenance; the application's proposed support policy is separate from those upstream phases.

| Environment | Role | Rule |
|---|---|---|
| CPython 3.13 conventional | Common lessons and source-runtime baseline | Common package and required tests must remain parseable and correct. |
| CPython 3.14 conventional | Modern t-string experiments, target qualification | Keep syntax-specific experiments separate from common source; execute with actual 3.14. |
| CPython 3.15 conventional | Evaluation | Record independently; never count as a replacement for required 3.14 evidence. |
| Optional free-threaded builds, PyPy, other platforms | Awareness and separately documented experiments | Inspect capability, tags and dependencies; no general support claim from a conventional CPython result. |

The integrated project requires conventional CPython on Linux x86-64 and Windows x86-64. Other operating systems, including macOS, may be useful for individual portable lessons if their required APIs are available, but cannot substitute for the project's required rows. No GPU, cloud account, paid API, external dataset, database server, administrator access or native compiler is required for the integrated project. The string lesson's SQLite demonstration needs a Python build with `sqlite3`; the optional NumPy lesson needs a vetted compatible artifact. Neither adds a runtime dependency to the integrated package.

### 5.2 Tools and dependencies

| Tool or library | Usage |
|---|---|
| Terminal, editor, Git | Scratch source files, reviewed changes, baseline and candidate revisions |
| `sys`, `platform`, `sysconfig`, `struct`, `importlib.metadata` | Interpreter/build/platform and dependency identity |
| `string`, `string.templatelib` (3.14+), `ast`, `warnings`, `datetime`, `json`, `pathlib`, `sqlite3` where available | Lesson demonstrations and controlled fixture handling |
| `compile`, `py_compile`, `compileall`, `importlib`, `itertools` | Parser, compiler and runtime capability experiments |
| `venv`, pip, local wheel artifacts | Isolated installation, dependency resolution and reproducibility |
| `unittest`, `subprocess`, `hashlib`, `timeit` | Independent behavioral tests, subprocess gates, artifact integrity and bounded measurement |
| `pytest` (9.0.2 teaching reference) | File 02 warning exercises and additional optional project warning tests; use approved separately pinned test environment |
| `packaging` | Metadata, specifier and wheel-tag inspection where the lesson requests it |
| `setuptools==82.0.1` | Exact trusted builder pin for project fixture wheels; provision in a separate approved builder |
| NumPy 2.3.5 | Optional native-backend comparison in 24.05 only; actual compatible wheel and dependency consistency must be verified |
| tox or Nox, approved CI runners | Optional orchestration and required project automation design; manual per-row gates remain the evidence reference |

Use the tool versions specified in each individual file where it pins a reproducible example. The integrated application uses the standard library and its two-version synthetic local dependency fixture; its installed release must not depend on pytest, NumPy, packaging or the build backend just because they are used in lessons or tests. Do not search public package indexes for the synthetic distribution names. Follow the project README and specification for exact build and install commands, including hash-pinned artifacts and separate environments.

### 5.3 Safe preflight before opening the lessons

Run these commands using the approved interpreter in a new owned practice workspace. `python` below means your chosen executable, not necessarily the default interpreter on the operating system.

```bash
python -VV
python -c "import sys, platform, sysconfig, struct; print(sys.executable); print(sys.implementation.name, platform.python_version()); print(platform.system(), platform.machine(), struct.calcsize('P') * 8); print('free-threaded build:', sysconfig.get_config_var('Py_GIL_DISABLED'))"
python -m venv .venv-module24
```

Use an unused directory name for a fresh environment. If the proposed directory already exists, choose a new one instead of assuming it is clean. On POSIX shells, verify the newly created interpreter directly:

```bash
.venv-module24/bin/python -VV
.venv-module24/bin/python -c "import sys, platform, sysconfig, struct; print(sys.executable); print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine(), struct.calcsize('P') * 8); print('free-threaded build:', sysconfig.get_config_var('Py_GIL_DISABLED')); print('venv:', sys.prefix != sys.base_prefix)"
.venv-module24/bin/python -m pip --version
```

On Windows PowerShell use the approved interpreter path or `py -3.13` if that launcher and version actually exist, then invoke the new environment directly:

```powershell
& .\.venv-module24\Scripts\python.exe -VV
& .\.venv-module24\Scripts\python.exe -c "import sys, platform, sysconfig, struct; print(sys.executable); print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine(), struct.calcsize('P') * 8); print('free-threaded build:', sysconfig.get_config_var('Py_GIL_DISABLED')); print('venv:', sys.prefix != sys.base_prefix)"
& .\.venv-module24\Scripts\python.exe -m pip --version
```

Check `$?` immediately after a native command in POSIX or `$LASTEXITCODE` in PowerShell; record failure rather than continuing blindly. Compare the base and newly created environment identities, including the full `-VV` output and build indicator. Even identical version numbers can describe different builds. If the selected executable or build differs from your intended environment, investigate and record the actual identity before assigning a matrix row. `venv: True` confirms a different environment prefix, not a complete dependency or security audit. Record exact executable paths locally; redact personal path components before sharing. The build indicator is not identical to runtime GIL state; use the version-specific checks taught in 24.05 if needed. If `venv` or pip is missing, use an approved installation procedure or mark setup blocked. Do not modify the system Python. Use separate environments for the actual 3.14 runtime, builder, optional tooling and each project qualification row. A venv is not a security sandbox and does not turn one Python version into another.

## 6. Theoretical and practical requirements

The lessons own the detailed syntax, API explanations, examples and exercises. The following is the minimum integration map: do not stop after recognizing terminology.

| Competency | Explain without notes | Demonstrate independently |
|---|---|---|
| Strings | Eager evaluation; format vs conversion; structured template data vs final rendering | Predict an expression trace and test format errors, escaping and a bounded renderer |
| Warnings | Filters, category, caller attribution, default visibility, policy vs removal | Capture expected warning and prove an unexpected warning fails a strict gate |
| Version policy | Release phase, implementation, supported series vs tested patch | Inspect an actual runtime and make a dated, defensible support decision |
| Feature compatibility | Parse/compile/import/call distinctions, limitations of simulated grammar checks | Reproduce actual syntax rejection and test an isolated or fallback path without hiding unrelated errors |
| Dependency compatibility | Requirements, tags/ABI, lock and installation vs behavior | Resolve and install vetted local wheels in a clean environment; reject an incompatible artifact or constraint |
| Migration | Characterization vs regression, authorized contract change, recovery | Preserve old and new API behavior, compare fixture output, show failure detection and artifact-based rollback |

For each independent activity, record normal, boundary and invalid cases; for runtime-specific activities record whether the interpreter or dependency actually exists. Do not treat the expected results in a lesson or a mentor's earlier execution report as your own practical evidence. The goal is transferable engineering capability, not completing a fixed number of examples.

## 7. Integrated project — Python Version Migration and Compatibility Check

Open the [project specification](Projects/01-python-version-migration-and-compatibility-check.md) and [operational project README](Projects/README.md). You will maintain an installable synthetic ML metric-reporting package, preserve its public and CLI contracts, and move from a 3.13-only baseline to a candidate intended for both 3.13 and 3.14. The starter source and exact contracts are supplied; the migrated implementation and private test oracle are intentionally not supplied.

| Project element | Baseline | Candidate objective |
|---|---|---|
| Application distribution `metric-lab-local` | 0.1.0 | 0.2.0 |
| Rules distribution `metric-lab-rules-local` | 1.0.0 (`check_values`) | 2.0.0 (`validate_values`) |
| Public API | `legacy_total(values)` | `total(values)` plus legacy compatibility wrapper with intentional warning |
| UTC and data | Old UTC conversion; stable `Z` timestamp and UTF-8 JSON | Modern UTC API while preserving the agreed serialization and CLI behavior |
| Metadata | `>=3.13,<3.14` | `>=3.13`; eligibility broader than the required product matrix |
| Recovery | Original pinned local release | Restore original approved artifacts in a fresh compatible environment |

The project's functional contract bounds input to 4096 bytes and 100 integers. Its exact values, errors, deprecation policy and 26 test scenarios are defined in File 07; the README is not an alternative contract.

### 7.1 Required runtime rows

All listed rows start pending for your own implementation. Each row has its own actual interpreter, installed dependency set, build/platform, commands and evidence. Do not silently reduce the required set.

| Row ID | Release / Python series | Platform (conventional, x86-64) | Policy |
|---|---|---|---|
| B-L | 0.1.0 / 3.13 | Linux | Required baseline |
| B-W | 0.1.0 / 3.13 | Windows | Required baseline |
| C-L13 | 0.2.0 / 3.13 | Linux | Required retained-source |
| C-L14 | 0.2.0 / 3.14 | Linux | Required target |
| C-W13 | 0.2.0 / 3.13 | Windows | Required retained-source |
| C-W14 | 0.2.0 / 3.14 | Windows | Required target |
| E-L15 | 0.2.0 / 3.15 | Linux | Evaluation only |
| E-W15 | 0.2.0 / 3.15 | Windows | Evaluation only |
| N | As documented | Other build, implementation or platform | Outside required scope; optional assessment |

If a required row cannot be exercised, mark it BLOCKED with the exact missing environment and next verification step. Evaluation rows are not in the required denominator. For example, one verified candidate row out of four is 25% candidate-row coverage, not 25% of Python's runtime compatibility or a passing migration. Record baseline coverage separately (two required rows). A required row with an unsuccessful dependency check, missing tests or failed behavioral gate cannot count as verified.

### 7.2 Implementation path

Follow the eight milestones exactly as described in the specification:

1. Establish the baseline and freeze its evidence before making candidate changes.
2. Investigate version, warning, dependency and syntax risks.
3. Independently implement the narrow migration and compatibility wrapper.
4. Build, resolve, install and verify the candidate artifacts.
5. Qualify actual source and target runtime rows, and classify evaluation rows separately.
6. Create an automation/CI plan and execute available supported environments, preserving statuses.
7. Measure performance with a fixed bounded workload and distinguish code/dependency changes from interpreter changes.
8. Review failures, prepare documentation and rehearse rollback from archived artifacts before deciding release or hold.

Retain all four approved local wheels, both hash-pinned requirements files, the baseline and candidate revisions, independent tests and fixtures, `compatibility.md`, `migration-adr.md`, implementation `README.md`, `CHANGELOG.md`, `review.md`, raw timing samples, warning/negative-control logs and recovery evidence. The exact workspace layout and requirements are in File 07 §4 and §14.2. Do not submit this curriculum README as your implementation's README.

## 8. Practical safety, resource management and engineering discipline

Work in disposable directories with trusted source and synthetic inputs. Inspect code, commands, dependency names and provenance before execution. Use reviewed local artifacts and avoid public indexes for the fixture distributions. A matching hash establishes byte identity against a trusted expected digest, not that the artifact is safe or behaviorally correct. Build hooks execute code under your account; virtual environments are package isolation, not security isolation.

Avoid executing arbitrary source or evaluating untrusted templates. Output encoding and validation depend on the destination (e.g. parameterized SQL rather than interpolating data into queries). Do not expose secrets, full environment dumps, production datasets or personal paths in diagnostics or AI prompts. Use bounded regular files and controlled test inputs, not arbitrary special files or live services. Escalate unexpected deprecations in tests; never hide all warnings to achieve a green run. Keep original fixtures and expected behavior independent from the implementation.

Follow the project README's resource guidance: roughly 300 MB as a planning allowance for a few small environments/artifacts (not a guaranteed upper bound); more rows/tooling may require more. Keep CLI subprocess tests within 5 seconds, investigate a suite exceeding 30 seconds or a local build/install exceeding 120 seconds. Use bounded measurement loops. Preserve relevant evidence before stopping owned stalled processes or cleaning disposable environments. Do not remove baseline artifacts or logs. No package publishing, production deployment, paid API calls or privileged system changes are required.

## 9. Assessment, completion and evidence

### 9.1 Assessments in order

- Complete each lesson's independent exercises, knowledge assessment and mastery checklist. Use failed predictions to identify prerequisite gaps.
- Attempt [practice questions](practice-questions.md) closed-notes and without AI before checking explanations. Reattempt errors after remediation.
- Independently implement the project and verify all mandatory acceptance checks; demonstrate one independently diagnosed and fixed regression and defend the result against unseen cases.
- Review the [completion gate](completion-gate.md) and applicable approved stage governance. If a required artifact, environment, test or reviewer is missing, record the status as blocked rather than assuming completion.

### 9.2 Project acceptance overview

These IDs are inherited from the project specification §14.1. The full observable conditions there remain controlling; the table below is a navigation summary.

| ID | Evidence required |
|---|---|
| M24-A1 | Original 3.13 baseline on required platforms, immutable revision, outputs, warnings, dependency and artifact evidence before candidate changes |
| M24-A2 | Old/new API contract including edge cases, exact errors and no input mutation, on required source and target rows |
| M24-A3 | Expected deprecation category, message, count and caller; strict warning policy and removal of deprecated UTC path |
| M24-A4 | Actual common-source and required-test compilation on supported runtimes; isolated optional syntax and controlled negative probe |
| M24-A5 | Approved pinned artifacts, clean installation, metadata/tags/imports, `pip check`, incompatible-version and hash rejection |
| M24-A6 | Stable CLI logical output, errors/exits, UTF-8, malformed/duplicate JSON, size and epoch boundaries, non-ASCII path |
| M24-A7 | Honest runtime/library matrices, ADR, performance review, documentation and artifact rollback evidence; justified release/hold |
| M24-A8 | No-AI consumer migration, parse/runtime explanation, failing-test reproduction and fix, held-out cases and independent defence |

The project rubric has six dimensions, each scored 0–3 (none, guided reproduction, independent normal implementation and explanation, independent edge-case verification plus justified trade-offs). Its suggested threshold is 15/18 with no dimension below 2 and zero critical unresolved security/correctness issues. Use the exact project-specific dimensions in File 07 §15.1. This is a proposed educational rubric, not confirmed stage governance. A high score cannot override an unmet mandatory gate.

### 9.3 Evidence organization and integrity

Use approved shared standards from `00-Shared_Standards_and_Templates/` and the governance under `00-Stage-1-Overview/` where available: learning plan, progress tracker, source/version register, project acceptance/evidence standard, AI-assisted coding verification rules and stage completion gates. If an approved template or policy is unavailable, use the lesson/project evidence requirements as a provisional learning record and identify the missing reference. Do not invent template contents or claim approval.

A reproducible record includes date, task, actual interpreter and environment identity, exact dependency versions, source/revision or artifact hash, commands, original exit codes, actual stdout/stderr or sanitized logs, expected vs observed outcome, test/skip counts, limitations and next action. Keep the raw record securely and use a redacted copy when sharing. Distinguish documentation-supported facts, implementation-specific observations, local executions and illustrative expected results.

| Status | Meaning |
|---|---|
| PASS / verified within scope | Required evidence for the specific test or matrix row is complete and successful |
| FAIL | Executed requirement did not meet the contract |
| BLOCKED | A required prerequisite, runtime, dependency, artifact or reviewer is unavailable |
| UNVERIFIED / pending | No sufficient execution or review evidence yet |
| Outside scope | Explicitly excluded or optional configuration; not counted as a required pass |

Keep three decisions distinct: **curriculum file readiness** (review/freeze of learning material), **learner mastery** (your independent competency), and **application release qualification** (actual project evidence). None implies the others. Do not proceed to Module 26 until the module's applicable mandatory review, finalization and learner requirements have been satisfied; partial local progress remains useful and can be recorded without declaring the module complete.

### 9.4 AI-assisted coding and independent defence

Use AI only after making an independent attempt on the designated exercises. You may ask for clarification of a small concept, critique of a diff, or additional edge-case suggestions. Verify each proposal against the actual runtime and official documentation. Keep tests independent from generated implementations, review dependency provenance and licenses, and reject hidden skips, deletion of failing tests or mocks that bypass the intended behavior. Maintain a small record of suggestions accepted/rejected and the evidence for your decision. During the no-AI defence, modify a consumer, explain syntax versus runtime, reproduce a failure, fix it and justify the support decision using your own evidence.

## 10. Curriculum handoff and scope boundaries

Module 24 supplies the compatibility foundation for the rest of C07, earlier release work and subsequent engineering disciplines.

| Destination | Transfer capability |
|---|---|
| Module 26 — Metaprogramming and Dynamic Python | Identify when dynamic features are supported; keep public contracts stable, choose explicit maintainable alternatives and verify behavior. Module 26 owns reflection, decorators, class creation, AST transformations and safe declarative APIs. |
| Module 27 — CPython Internals and Runtime Behaviour | Separate language guarantees from implementation/build observations; supply versioned experimental evidence. Module 27 owns detailed bytecode, frames, allocator, specialization, GIL, subinterpreters and runtime instrumentation. |
| Modules 20 and 22 | Reuse actual environment matrices, dependency metadata, artifact provenance and release/rollback checks; do not equate installation with qualification. |
| Stage 1 integrated projects | Transfer explicit encoding, warnings and version policy to `01-personal-expense-ledger-cli/` and `02-log-investigation-and-reliability-cli/`; preserve transformation output for `03-data-quality-and-transformation-pipeline/`; apply installed-package and deprecation tests to `06-reusable-python-validation-library/`; document runtime/build compatibility in `07-concurrent-api-data-collector/`, plugin contracts in `09-plugin-based-task-execution-engine/`, and release evidence in `10-production-python-application/`. These are proposed integrations, not claims about existing project code. |
| Stage 2 — Data Structures & Algorithms | Use a reproducible interpreter and correct behavioral tests for algorithms. Formal complexity, proof, data structures and interview patterns remain owned by Stage 2. |
| Later software, data, DevOps, ML, MLOps and AI engineering | Qualify preprocessing/inference packages, dependency migrations and model-serving runtime fleets; maintain stable external APIs and recovery plans. Distributed orchestration, GPU kernels and production infrastructure are outside this module. |

## 11. Start or resume learning

If this is your first visit, complete §3, prepare the environments in §5, and open [24.01](SC01-Modern-String-Features-and-Deprecation-Awareness/01-f-string-internals-and-template-strings.md). If you are resuming, consult your evidence tracker, return to the first unresolved lesson competency and complete remediation before moving on. When the six lessons are independently demonstrated, attempt the module assessment and begin the [integrated project](Projects/01-python-version-migration-and-compatibility-check.md). Return to the module completion gate after the project and independent defence. The expected result of this learning process is a defensible, version-aware engineering decision, not a claim that every Python environment will work.
