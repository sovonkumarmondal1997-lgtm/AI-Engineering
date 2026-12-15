# Module 24 — Practical Projects

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `24-Modern-Python-Language-Features-and-Version-Compatibility/`  
**Directory:** `Projects/`  
**File:** `README.md`  
**Schedule:** Category 08/44; module 08/11.  
**Purpose:** Project navigation, setup, execution, evidence and acceptance guide.

> This is the curriculum project navigator, not the README of an already implemented package. The project specification is an independent assignment. All expected outputs and planned configurations below must be verified by you. A green local test run, a generated document or a mentor demonstration does not establish your project completion.

## 1. Start here

| Project | Purpose | Planning estimate | Entry status |
|---|---|---|---|
| [01 — Python Version Migration and Compatibility Check](01-python-version-migration-and-compatibility-check.md) | Upgrade a reusable metric-reporting library from a 3.13-only release to a candidate intended for 3.13 and 3.14, while retaining existing consumers | 4–8 hours after prerequisites; environment acquisition, remediation and review excluded | Pending your prerequisite demonstrations |

There is one integrated practical project in this module. Read the linked specification before creating code; it is the authority for the exact FR1–FR10 contracts, source files, T01–T26 test scenarios, eight implementation milestones, M24-A1–A8 gates and independent assessment. This README is a shorter operational route through that specification. If a command or expectation seems inconsistent, stop and reconcile it with the project brief rather than quietly changing its contract.

The project simulates an internal ML evaluation-reporting library. Its old release uses a deprecated UTC conversion and a local dependency whose metadata excludes Python 3.14. Your goal is to produce a migration candidate with a replacement API, a narrowly scoped legacy warning wrapper, updated dependency artifacts, preserved JSON output, real-interpreter verification and a reproducible recovery path. You are not training a model, publishing packages or deploying a service.

### Learning objectives

By the end you should be able to independently inventory a release, justify a supported-version policy, characterize existing behavior before modification, investigate language/API changes and deprecations, qualify dependencies and artifacts, design backward-compatible interfaces, execute real runtime and library matrices, detect regression and packaging failures, measure a bounded workload and defend a release or hold decision. The finished project must demonstrate those abilities, not simply reproduce the command sequence.

## 2. Prerequisites and lesson navigation

Use these links for targeted revision. Complete the brief's entry diagnostics without AI first; document the result in your learning evidence or the stage progress tracker.

| Lesson | Skill needed in this project |
|---|---|
| [24.01 — F-string internals and template strings](../SC01-Modern-String-Features-and-Deprecation-Awareness/01-f-string-internals-and-template-strings.md) | Distinguish rendered `str` from structured t-string values; keep optional 3.14 syntax out of common source. |
| [24.02 — Warnings and deprecations](../SC01-Modern-String-Features-and-Deprecation-Awareness/02-the-warnings-module-and-deprecations.md) | Capture exact warning category, message and caller; escalate unexpected warnings. |
| [24.03 — Python release matrix](../SC02-Version-Feature-and-Runtime-Compatibility/03-python-version-differences-and-supported-release-matrix.md) | Separate upstream support, project policy and observed compatibility. |
| [24.04 — Feature availability and syntax checks](../SC02-Version-Feature-and-Runtime-Compatibility/04-feature-availability-and-version-specific-syntax-checks.md) | Demonstrate parsing precedes runtime guards; use actual interpreters for compilation. |
| [24.05 — Runtime and library compatibility matrix](../SC02-Version-Feature-and-Runtime-Compatibility/05-supported-runtime-and-library-compatibility-matrix.md) | Inspect metadata, tags, hashes, dependency closure, install/import and behavior separately. |
| [24.06 — Migration and backward compatibility](../SC03-Migration-and-Backward-Compatibility-Testing/06-migration-with-deprecation-tests-and-backward-compatibility.md) | Preserve a baseline, implement a narrow shim, test regressions and plan recovery. |

Prior modules: 06 (validation and exceptions), 07 (CLI, files, UTF-8), 14 (UTC and standard library), 15 (text/binary and serialization), 08 (environments, Git and dependencies), 09 (test design/debugging), 16 (public API contracts), 17 (secure coding), 20 (CI matrices), 21 (bounded measurement), and initial 22 (build/distribution metadata). A refresher is enough if you can demonstrate the required capabilities. Advanced metaclasses, interpreter internals, native compilers and cloud infrastructure are not prerequisites.

Before starting, demonstrate a bounded UTF-8 read, exact type/range validation, an independent failing test, warning capture, a local wheel build and an isolated environment install. Explain why a version guard cannot protect unsupported syntax in a parsed file. Record gaps and remediate them before the affected milestone. Reading previous lessons is not a substitute for this entry gate.

## 3. Runtime policy and environment

### 3.1 Planned configurations

Use a maintained CPython patch from an approved installation source. Consult the [Python release status table](https://devguide.python.org/versions/) when provisioning rather than relying on an old patch number. This project retains 3.13 and targets 3.14; 3.15 is evaluation-only. All required builds are conventional GIL-enabled, x86-64. These are proposed application-support targets, not pre-certified environments.

| Row ID | App | Actual interpreter series required | Platform | Policy |
|---|---|---|---|---|
| B-L | 0.1.0 | 3.13 | Linux x86-64 | Required baseline |
| B-W | 0.1.0 | 3.13 | Windows x86-64 | Required baseline |
| C-L13 | 0.2.0 | 3.13 | Linux x86-64 | Required retained-source |
| C-L14 | 0.2.0 | 3.14 | Linux x86-64 | Required target |
| C-W13 | 0.2.0 | 3.13 | Windows x86-64 | Required retained-source |
| C-W14 | 0.2.0 | 3.14 | Windows x86-64 | Required target |
| E-L15 | 0.2.0 | 3.15 | Linux x86-64 | Evaluation only |
| E-W15 | 0.2.0 | 3.15 | Windows x86-64 | Evaluation only |
| N | As documented | Other build/implementation | Other environments | Outside required scope; optional assessment |

Record exact patch, implementation, OS/release, machine, pointer width, build configuration and GIL state where supported. A version label or virtual environment name does not establish actual interpreter identity. If you have only one OS or one interpreter, perform the available row, record the missing row as BLOCKED with reason and next action, and leave full acceptance on HOLD. An AST grammar probe is not an actual older interpreter. Free-threaded builds, PyPy, ARM64 and native-extension installations are not required here; optional investigation is documented separately.

### 3.2 Tools and computing resources

| Component | Required role |
|---|---|
| CPython 3.13 | Builder and reference baseline; use existing approved executable |
| CPython 3.14 | Actual target; separately provisioned |
| CPython 3.15 | Optional evaluation, never silently substituted for 3.14 |
| `venv`, pip | Separate clean environment per row; offline dependency resolution, wheel installation and checks |
| `setuptools==82.0.1` | Exact trusted fixture build backend, provisioned in the separate builder before the build |
| Standard library | `unittest`, `warnings`, `datetime`, `json`, `pathlib`, `importlib.metadata`, `sysconfig`, `timeit`, `hashlib` |
| Git, terminal and text editor | Small reviewed commits, documented commands and independent implementation |
| pytest | Optional approved separately pinned test environment; not a normal application dependency |
| `packaging` | Optional metadata/specifier/tag inspection |
| Nox or tox | Optional approved orchestration; manual gates remain the reference |
| CI | Independently authored job plan/workflow on approved runners; no publishing or deployment |

No GPU, cloud API, database, external dataset, administrator access or native build toolchain is needed. Allow roughly 300 MB for a few small environments/artifacts, as a planning allowance, not a measured maximum; extra rows and tool environments may require more. Check available disk space first. The project contract limits each input to 4096 bytes and 100 integers, each CLI subprocess test to 5 seconds. Investigate a test suite exceeding 30 seconds or a local build/install exceeding 120 seconds. Save diagnostics before stopping a stalled owned process. Do not time an unbounded workload or consume external service credits.

## 4. Architecture and workspace layout

The baseline and candidate have different release artifacts. The caller contract is kept stable except for the intentional legacy warning. The candidate replaces the deprecated UTC conversion internally and delegates old and new aggregation entry points to one validated implementation. The CLI owns input/output and error translation, not a duplicate computation. The local rules dependency owns list validation; it must not depend on the application.

```text
baseline:  metric_lab 0.1.0 -> metric_lab_rules 1.0.0 (check_values)
           CLI -> legacy_total -> validation + sum
           UTC conversion -> original Z timestamp representation

candidate: metric_lab 0.2.0 -> metric_lab_rules 2.0.0 (validate_values)
           old consumer -> legacy_total -> deprecation warning -> total
           modern consumer / CLI -------------------------------> total
           total -> validation + sum
           aware UTC conversion -> same Z timestamp representation

both:      bounded local UTF-8 JSON -> CLI -> stable logical stdout/exit
```

The two distribution names are `metric-lab-local` and `metric-lab-rules-local`. Their import packages are `metric_lab` and `metric_lab_rules`. These are synthetic local fixtures; do not search for or install packages with those names from a public index. Baseline application/dependency metadata restricts Python to `>=3.13,<3.14`; candidate metadata permits `>=3.13`, which allows evaluation but is broader than the required product matrix. Pure wheel tags do not override the Python-version or dependency requirements.

Create the following in a **separate owned practice workspace**, not inside the curriculum's `Projects/` directory. This overview groups files for readability; use the exact file paths and starter contents in the specification §4–5.

```text
metric-migration-workspace/
├── baseline/
│   ├── pyproject.toml
│   └── src/metric_lab/ (__init__.py, core.py, cli.py)
├── deps/
│   ├── v1/ (pyproject.toml, src/metric_lab_rules/__init__.py)
│   └── v2/ (pyproject.toml, src/metric_lab_rules/__init__.py)
├── candidate/ (create only after baseline evidence)
│   ├── pyproject.toml
│   └── src/metric_lab/ (__init__.py, core.py, cli.py)
├── tests/
│   ├── test_contract.py
│   ├── test_baseline_audit.py
│   └── test_migration.py
├── optional_tests/test_pytest_warnings.py
├── fixtures/sample.json
├── experiments/tstring_probe.py
├── wheelhouse/
├── locks/ (baseline.txt, candidate.txt)
├── evidence/ (one directory per row ID)
├── inventory.py
├── make_lock.py
├── benchmark.py
├── compatibility.md
├── migration-adr.md
├── CHANGELOG.md
├── README.md (your implementation README, not this file)
├── review.md
├── .gitignore
├── noxfile.py or tox.ini (optional)
└── .github/workflows/compatibility.yml (if approved hosted CI is used)
```

Keep `baseline/` and its shared contract test revision immutable after characterization. Create `candidate/` from reviewed source, not installed files or cached build artifacts. Keep every accepted wheel and lock immutable, segregate trial artifact directories, and do not overwrite an approved filename with new bytes. The optional t-string experiment must remain outside the installed source and mandatory test discovery scope. Never compile the entire workspace indiscriminately: it includes syntax-negative experiments and may include venvs.

### Consumer contract checkpoint

The exact list/type/range/validation-order rules and errors are in FR1–FR3; the input schema, strict decoding, duplicate-key rejection, file limits, logical stdout/stderr and exits are in FR4–FR6. The replacement API, legacy warning, modern UTC/CLI path and dependency versions are in FR7–FR10. In particular, Boolean values are not accepted as integers; the legacy wrapper must retain the `values` parameter name, emit exactly the specified warning before delegation, and preserve ordinary behavior. With a warnings-as-errors filter the intentional warning can raise before validation. JSON must be serialized structurally, not built with interpolated source strings.

The starter `fixtures/sample.json` is:

```json
{"values":[2,-3,6],"epoch":0}
```

Expected stdout, exit 0, one logical line (newline convention may differ by OS):

```text
{"timestamp":"1970-01-01T00:00:00Z","total":5}
```

The baseline emits the known `utcfromtimestamp` deprecation when explicitly enabled; a valid candidate CLI must emit no such warning and have empty stderr. Wrong arguments or invalid input must follow the exact exit-2/error-message contracts in the brief. Do not replace the detailed test-plan table with this single happy path.

## 5. Execution quickstart — baseline first

The commands below are a navigation aid to the detailed brief, not a script that creates a solved project. Copy the **starter** files from §5.1–5.2, write your own shared contract tests following §6.2, and save the guided `BaselineAudit` from §6.1 as `tests/test_baseline_audit.py`. Do not create the migrated application yet. Save the benchmark helper from §12 as `benchmark.py` when reaching milestone 7. In commands below, `python` means the verified approved 3.13 builder; `python3.13` means the actual separately installed 3.13 interpreter. All commands run from the practice workspace root; POSIX examples assume the builder is selected. Run each command separately, inspect exit status before the next, record logs, and stop on unexpected failure. Expected failures are separately identified. Do not blindly paste a whole block and treat the last exit code as evidence of the preceding commands.

### 5.1 Preflight

```bash
python -VV
python -m pip --version
python -c "import importlib.metadata as m; print(m.version('setuptools'))"
python3.13 -VV
python -c "import sys, platform, sysconfig; print(sys.implementation.name, platform.system(), platform.machine(), sysconfig.get_config_var('Py_GIL_DISABLED'))"
git --version
```

Require actual CPython 3.13 and the exact builder backend pin. If the backend, pip, interpreter or permissions are missing, document the blocker and obtain approved artifacts via a vetted source; do not relax pins or use system-wide installs. Use a clean shell with no `PYTHONPATH`, user-supplied warning filters or unreviewed pip configuration. `--isolated` limits user/environment pip settings but does not eliminate the need to inspect trusted system configuration. `venv` isolates installed packages; it is not a security sandbox. Do not use `--system-site-packages` or create files inside a system Python directory.

### 5.2 Build local baseline artifacts and install

Create `wheelhouse`, `locks`, `evidence` and the source/fixture/test directories first. Preserve approved release artifacts. For this fresh, empty wheelhouse, run the exact local builds from the brief (§5.3):

```bash
python -m pip wheel --no-cache-dir --no-index --no-deps --no-build-isolation --wheel-dir wheelhouse ./deps/v1
python -m pip wheel --no-cache-dir --no-index --no-deps --no-build-isolation --wheel-dir wheelhouse ./deps/v2
python -m pip wheel --no-cache-dir --no-index --no-deps --no-build-isolation --wheel-dir wheelhouse ./baseline
python -m pip hash wheelhouse/metric_lab_local-0.1.0-py3-none-any.whl
```

The two dependency versions are built separately, not in one resolver invocation. Review archive contents, metadata, tags and provenance for all three wheels before authorizing lock creation. These are expected filenames; if legitimate tags differ, review the cause and reconcile the lock helper, not the hash. `--no-build-isolation` is appropriate only for these reviewed local sources with the pre-provisioned backend. `--no-deps` is for building wheels, **not** for installing the application. Verify actual hashes; do not copy example digests from someone else's build.

```bash
python make_lock.py baseline
python3.13 -m venv .venv-baseline
.venv-baseline/bin/python -VV
.venv-baseline/bin/python -m pip --isolated install --no-index --only-binary=:all: --find-links wheelhouse --require-hashes -r locks/baseline.txt
.venv-baseline/bin/python -m pip check
.venv-baseline/bin/python inventory.py
.venv-baseline/bin/python -c "import metric_lab.core as m; print(m.__file__)"
```

Confirm version 0.1.0 / 1.0.0, origin inside the isolated environment, expected metadata and wheel tags. Do not add source directories to `PYTHONPATH` to rescue an install/import failure. Compare semantically equivalent version constraints, not their comma ordering. The lock helper refuses to overwrite an existing file: use a new scratch workspace for a replay or an approved preserved lock as-is. A successful install and `pip check` do not establish behavioral compatibility.

### 5.3 Establish baseline evidence before candidate changes

```bash
.venv-baseline/bin/python -W error::SyntaxWarning -m compileall -f -q baseline/src tests/test_contract.py tests/test_baseline_audit.py
.venv-baseline/bin/python -W always::DeprecationWarning -m unittest discover -s tests -p 'test_contract.py' -v
.venv-baseline/bin/python -W always::DeprecationWarning -m unittest discover -s tests -p 'test_baseline_audit.py' -v
.venv-baseline/bin/python -W always::DeprecationWarning -m metric_lab.cli fixtures/sample.json
```

Verify expected output, known UTC warning, nonzero planned test counts, no unexpected warnings and no mandatory skips. Capture actual stdout and stderr separately where possible. The baseline intentionally runs with warnings visible rather than with the candidate's strict policy; a strict run exposing the known UTC deprecation is an expected diagnostic, not evidence of a passing baseline. Preserve the original shared test bytes, fixture bytes, artifact hashes, lock and test logs; record the original Git revision before creating the candidate. Review required Windows baseline B-W separately; if unavailable, explicitly mark it blocked and do not claim baseline readiness across both platforms.

## 6. Migration implementation route

The specification defines eight milestones. Use the following navigation map, not an alternate set of requirements.

| Milestone | Brief location | Exit evidence |
|---|---|---|
| 1 — Baseline characterization | §§5–6 | Original contracts, test/fixture digests, baseline wheel/lock, runtime inventory and warning audit |
| 2 — Compatibility investigation | §7 | Release changes, dependency/ABI assessment, syntax-negative experiment, migration ADR before changes |
| 3 — Independent implementation | §8 | Reviewed candidate source/metadata, one aggregation path, retained old signature and new warning tests |
| 4 — Artifact qualification | §9 | Candidate wheel, approved hashes, resolver/installer logs, smoke and strict retained-runtime tests |
| 5 — Actual runtime matrix | §10 | Baseline and candidate evidence for each required row, separate evaluation rows and blockers |
| 6 — Automation and CI | §11 | Real interpreter identity, explicit gates, nonzero collection and per-row logs, reviewed job plan |
| 7 — Performance checks | §12 | Raw timing samples, comparison rationale, threshold disposition and target evidence or blocker |
| 8 — Review and rollback | §13 | Negative controls, restored tests, changelog, original artifact replay, independent defence and release decision |

### 6.1 Independent work before building

Compare old and target release notes; inventory the actual deprecated UTC call, local dependency metadata, public API names and explicit encoding. In a scratch experiment, use the brief's `experiments/tstring_probe.py` to demonstrate actual 3.13 syntax rejection and 3.14+ behavior where the interpreter exists. Keep that file outside the normal package and test tree. Record a failed or blocked probe separately from the shared build. Write `migration-adr.md` before changing source. Compare remaining on 3.13, retaining 3.13 while targeting 3.14, jumping to 3.15, and splitting artifacts. Record rationale, authorized behavior change, compatibility and performance risks, review date, deprecation policy, owner and rollback plan. The brief proposes at least the next planned release cycle and a 90-day review for the old API, not a guaranteed removal date.

Now implement §8 independently: the application version becomes 0.2.0, dependency pin becomes 2.0.0, new public entry point is `total(values)`, old entry point is a narrow warning wrapper, UTC path is modernized while preserving `Z`, and CLI uses the new API. Do not edit the dependency v2 to restore the removed v1 name. Write candidate-only tests based on T18–T22 and independent oracles. No full solution is supplied here. Preserve T01–T17 coverage and create at least two additional holdouts of your own. Use the original shared contract suite unchanged, even when a test exposes a defect. Review the diff before building.

### 6.2 Build, install and qualify the candidate on the retained runtime

Only after the previous milestones are complete, run in the same reviewed workspace; use separate trial directories for unapproved rebuilds. Inspect the candidate wheel before generating the candidate lock.

```bash
python -m pip wheel --no-cache-dir --no-index --no-deps --no-build-isolation --wheel-dir wheelhouse ./candidate
python -m pip hash wheelhouse/metric_lab_local-0.2.0-py3-none-any.whl
```

```bash
python make_lock.py candidate
python3.13 -m venv .venv-candidate313
.venv-candidate313/bin/python -VV
.venv-candidate313/bin/python -m pip --isolated install --no-index --only-binary=:all: --find-links wheelhouse --require-hashes -r locks/candidate.txt
.venv-candidate313/bin/python -m pip check
.venv-candidate313/bin/python inventory.py
.venv-candidate313/bin/python -c "import metric_lab.core as m; import metric_lab_rules as r; print(m.__file__); assert callable(r.validate_values) and not hasattr(r, 'check_values')"
```

Confirm 0.2.0 / 2.0.0. The simple import probe establishes API availability and import origin only. Review the complete behavior under strict deprecation/future-warning policy:

```bash
.venv-candidate313/bin/python -W error::SyntaxWarning -m compileall -f -q candidate/src tests/test_contract.py tests/test_migration.py
.venv-candidate313/bin/python -W error::DeprecationWarning -W error::FutureWarning -m unittest discover -s tests -p 'test_contract.py' -v
.venv-candidate313/bin/python -W error::DeprecationWarning -W error::FutureWarning -m unittest discover -s tests -p 'test_migration.py' -v
.venv-candidate313/bin/python -W error::DeprecationWarning -W error::FutureWarning -m metric_lab.cli fixtures/sample.json
```

Use narrow capture contexts for intentionally deprecated legacy calls. Verify category, message, count, filename/line and preserved normal/error contract. The new API and modern CLI must not emit unexpected warnings. Do not run unfiltered discovery of `tests/` on both releases: the baseline audit intentionally expects an old warning and migration tests require the new API. Check the actual test counts against your reviewed plan; a successful zero-test discovery is not a pass. Optional pytest warning tests belong in `optional_tests/` and require the approved pinned test-tool closure in a separate environment with the same candidate artifacts. Do not substitute that environment for a clean required product row.

### 6.3 Negative controls and regression integrity

Follow §§9.1 and 13.1. Run the following conflict check as a non-installing resolver drill; nonzero is expected **for the specified dependency conflict**. Read the diagnostic rather than treating any error as success.

```bash
.venv-candidate313/bin/python -m pip --isolated install --dry-run --ignore-installed --no-index --only-binary=:all: --find-links wheelhouse metric-lab-local==0.2.0 metric-lab-rules-local==1.0.0
```

Also create a disposable bad-hash lock, run a non-installing hash check and a missing-wheel drill per §9.1; preserve the original lock and artifacts unchanged. Test at least the regression challenges in §13.1 in independent disposable copies (wrong sum, omitted warning, incorrect caller attribution, changed UTC serialization, wrong CLI API), save actual failing evidence, correct the implementation and rerun the original tests. A rejected command due to an unrelated missing file or tool is not evidence of the intended control. No `--ignore-requires-python`, blanket warning ignores, `--no-deps` on installation, deleted tests, mocked-out business logic or changed expected outputs to make the matrix green.

## 7. Target-runtime and platform execution

For Linux x86-64 C-L14, provision actual approved 3.14, then use the same approved candidate wheels/lock and same shared tests. If `python3.14` is unavailable, do not run this block with 3.13; record the exact row as blocked. Repeat on the required Windows configurations using their actual interpreters, and evaluation 3.15 rows separately if available.

```bash
python3.14 -m venv .venv-candidate314
.venv-candidate314/bin/python -VV
.venv-candidate314/bin/python -m pip --isolated install --no-index --only-binary=:all: --find-links wheelhouse --require-hashes -r locks/candidate.txt
.venv-candidate314/bin/python -m pip check
.venv-candidate314/bin/python inventory.py
.venv-candidate314/bin/python -W error::SyntaxWarning -m compileall -f -q candidate/src tests/test_contract.py tests/test_migration.py
.venv-candidate314/bin/python -W error::DeprecationWarning -W error::FutureWarning -m unittest discover -s tests -p 'test_contract.py' -v
.venv-candidate314/bin/python -W error::DeprecationWarning -W error::FutureWarning -m unittest discover -s tests -p 'test_migration.py' -v
.venv-candidate314/bin/python -W error::DeprecationWarning -W error::FutureWarning -m metric_lab.cli fixtures/sample.json
```

### Windows PowerShell adaptation

Run from the owned workspace root. Use the approved full executable path, or `py -3.13` / `py -3.14` only when the corresponding launcher and real runtime exist. Use a new venv on the actual Windows machine. Example retained-source candidate row C-W13:

```powershell
py -3.13 -m venv .venv-candidate313
& .\.venv-candidate313\Scripts\python.exe -VV
& .\.venv-candidate313\Scripts\python.exe -m pip --isolated install --no-index --only-binary=:all: --find-links wheelhouse --require-hashes -r locks/candidate.txt
& .\.venv-candidate313\Scripts\python.exe -m pip check
& .\.venv-candidate313\Scripts\python.exe inventory.py
& .\.venv-candidate313\Scripts\python.exe -W error::SyntaxWarning -m compileall -f -q candidate/src tests/test_contract.py tests/test_migration.py
& .\.venv-candidate313\Scripts\python.exe -W error::DeprecationWarning -W error::FutureWarning -m unittest discover -s tests -p 'test_contract.py' -v
& .\.venv-candidate313\Scripts\python.exe -W error::DeprecationWarning -W error::FutureWarning -m unittest discover -s tests -p 'test_migration.py' -v
& .\.venv-candidate313\Scripts\python.exe -W error::DeprecationWarning -W error::FutureWarning -m metric_lab.cli fixtures/sample.json
```

For B-W, use `.venv-baseline\Scripts\python.exe`, baseline lock, baseline compile scope, `test_contract.py` and `test_baseline_audit.py` with baseline warning policy. For C-W14, create `.venv-candidate314` with actual 3.14 and replace the executable path in the candidate commands. For rollback use a fresh `.venv-rollback` on 3.13. Build commands still use the approved 3.13 builder. Check `$LASTEXITCODE` immediately after each native command; on POSIX check `$?` immediately. Avoid pipelines that hide the status of the original command. Compare logical text/newline semantics across OSes, test a synthetic non-ASCII fixture path and save actual per-platform results. Never label Linux logs as Windows evidence. Use the same approved final artifacts and repeat all affected required rows after any candidate revision change. In every candidate row, repeat the installed import-origin and vendor-API smoke probe from §6.2 with that row’s explicit interpreter; do not rely solely on compilation or CLI success.

## 8. Testing, automation and performance

Use the complete T01–T26 table in the specification §6.2. Minimum coverage includes exact types and boundaries (including Boolean/subclass errors), invalid JSON/encoding, duplicate keys, length and byte limits, stable timestamp/exit behavior, intentional warnings and strict modern behavior, metadata and import origins, resolver/hash failure, real syntax rejection and rollback. Tests must invoke the real installed CLI with a bounded timeout; compare independent expected constants, not implementation-generated answers. Never hide a required test skip. Add held-out cases, keep baseline tests unchanged and record negative-control failures and restored runs.

Manual gates are authoritative while learning. Use optional Nox/tox only if approved and installed; §11 contains the Nox starting point and independent CI job plan. Your automation must record actual interpreter identity, dependency resolution/installation, compilation, nonzero expected test collection, behavioral tests, CLI and per-row evidence. Missing interpreters must not silently skip required rows. If hosted CI is unavailable, deliver a reviewed local runner/job plan and explicit blocked status. Use minimum permissions, no publishing credentials, no untrusted package retrieval and approved artifacts only. A CI job name is not proof of the environment it ran on.

### Performance checks

Save the bounded `benchmark.py` from §12, which checks correctness before timing and exercises the CLI's active aggregation function without warning-output timing. Run on the same machine in alternating order, two baseline and two candidate processes:

```bash
.venv-baseline/bin/python benchmark.py
.venv-candidate313/bin/python benchmark.py
.venv-candidate313/bin/python benchmark.py
.venv-baseline/bin/python benchmark.py
```

Retain all seven batches of 3,000 calls per process, median duration in microseconds, actual version/build/dependency and machine context. Compare baseline versus candidate on 3.13 to isolate application/dependency changes; compare candidate 3.13 versus 3.14 separately on comparable hardware. Do not force-install the excluded baseline on 3.14. Calculate `(candidate - baseline) / baseline * 100` for relative change with positive baseline. The proposed learning triage threshold is both >20% relative increase and >2 µs/call absolute increase in repeatable comparable trials; choose it before observing results and investigate rather than automatically accepting/rejecting based on noise. Record CLI end-to-end measurements separately as required by the brief. A small same-runtime benchmark cannot certify service latency or throughput; if target workload is unavailable, report that gap.

## 9. Recovery and release preparation

Prepare `CHANGELOG.md`, `migration-adr.md`, the implementation workspace README and release checklist per §13.2. Preserve archived baseline wheels, lock, source/test revision and approved interpreter provisioning information. Rehearse rollback in a **new** environment using the exact baseline artifact bytes and original lock. Do not rebuild lookalikes, overwrite the candidate environment or uninstall packages in place to imitate recovery.

```bash
python3.13 -m venv .venv-rollback
.venv-rollback/bin/python -VV
.venv-rollback/bin/python -m pip --isolated install --no-index --only-binary=:all: --find-links wheelhouse --require-hashes -r locks/baseline.txt
.venv-rollback/bin/python -m pip check
.venv-rollback/bin/python inventory.py
.venv-rollback/bin/python -W always::DeprecationWarning -m unittest discover -s tests -p 'test_contract.py' -v
.venv-rollback/bin/python -W always::DeprecationWarning -m unittest discover -s tests -p 'test_baseline_audit.py' -v
.venv-rollback/bin/python -W always::DeprecationWarning -m metric_lab.cli fixtures/sample.json
```

Confirm original 0.1.0/1.0.0 versions, warning behavior, exact logical output, dependency consistency and original contract. Re-run the candidate gate after rollback; the accepted artifact/lock and shared test hashes must be unchanged. Repeat recovery on promised platforms when available. This read-only fixture requires no database rollback, but real services may need backward-readable data, backups and explicit recovery-time requirements. Release decision is HOLD if any required gate fails, is blocked or lacks evidence, if performance risks are unresolved, or if critical correctness/security/review requirements are unmet.

## 10. Evidence storage and compatibility reporting

Write evidence into `evidence/<row-id>/` under the practice workspace; keep evaluation and deliberate-failure evidence separate. The exact filename layout below is a suggested organizational convention, not new curriculum paths or an approved shared template.

```text
 evidence/C-L13/
   identity.json          # actual inventory output
   manifest.sha256        # artifact, lock, test and fixture digests
   commands.md            # actual command, cwd, timing, status, revision
   install.log
   pip-check.log
   compile.log
   contract-tests.log
   migration-tests.log
   cli.stdout.txt
   cli.stderr.txt
   review.md              # per-row outcomes and unresolved items
```

Record actual source/test revision, artifact hashes, lock digest, fixture digest, interpreter identity, start time/duration, exit code, collected/passed/failed/skipped tests and log path for every gate. For an unexecuted gate use `NOT RUN`, not a fabricated exit 0. Follow §10.2 for the full record fields. Review and sanitize logs before sharing; do not dump credentials, environment variables, personal machine paths or unrelated package inventory. Keep private raw logs locally as appropriate. A second person should be able to reproduce at least one verified row using the preserved artifacts and commands without reusing your venv.

In `compatibility.md` use the full §10.1 runtime matrix and §7.1 library matrix. Start each required row as pending work, then assign an evidence-backed outcome. For each library row record distribution/version, `Requires-Python`, dependencies, wheel tag/selected hash, install, import and test evidence. Record native-extension absence in this fixture and the optional hypothetical tag assessment, not a claim of native ABI testing.

| Outcome | Meaning |
|---|---|
| VERIFIED | Every required gate for that exact row/revision passed with retained evidence |
| FAILED | A required gate actually failed, even if other scoped tests passed |
| BLOCKED | A required prerequisite prevented execution; record owner/reason/next step |
| UNVERIFIED | Not attempted or evidence incomplete; do not count as passed |
| OUT OF SCOPE | Explicitly excluded by policy, with rationale |

Evaluation is a policy classification rather than an execution result. Report candidate coverage = verified required candidate rows / 4; baseline readiness = verified required baseline rows / 2. For example, one verified candidate row and three blocked rows means 25% required candidate coverage, not 100% of the executed subset. Do not change the denominator to hide missing platforms. A documentation or author-specimen pass is not your verified row.

## 11. Troubleshooting and practical safety

| Symptom | Investigate first | Do not do |
|---|---|---|
| Missing runtime or backend | Actual executable, maintained patch, build pin and vetted availability | Substitute a different runtime and rename the row |
| Syntax error before import | Exact source file, actual parser, optional syntax boundary | Put new syntax behind a runtime guard in common source |
| Wheel or resolver failure | Distribution metadata, expected version, approved filename/tag, local paths and dependencies | Relax `Requires-Python`, bypass resolver or fetch synthetic packages online |
| Hash mismatch | Exact archived bytes, trusted provenance and approved manifest | Regenerate hash merely to pass |
| Import error after installation | Actual `m.__file__`, venv, installed version, vendor API and missing dependency | Set `PYTHONPATH` to source to mask packaging defects |
| Warning absent or wrong location | Category, filter, exact call site and expected count | Suppress all warnings |
| Tests pass but no cases ran | Pattern, expected files, planned count and skip details | Accept zero tests or weaken assertions |
| Wrong output or exit code | Baseline golden fixture, exact type/UTC/encoding/CLI contract, one controlled change | Edit expected output to match a regression |
| Noisy benchmark or slow build/test | Fixed workload, identities, background activity, time/resource limits | Run an unbounded loop or claim production speedup |
| Missing platform or CI runner | Record blocked row and evidence needed | Copy logs from another OS or mark skipped row verified |

Operate only on trusted locally authored source, ordinary synthetic fixture files and approved tools. Local build hooks execute code with your permissions; hashes protect against unexpected byte changes, not unsafe source. Do not process arbitrary user-supplied Python, remote uploads, device files, pipes, protected paths, production credentials or live service inputs. Use no administrator commands, public package publishing, external traffic or destructive system cleanup. Store artifacts and evidence securely; delete only disposable environments/cache paths you created after retaining needed evidence. Never remove original baseline evidence just to tidy a report. Do not upload unreviewed logs to an AI assistant or external service.

## 12. Deliverables and mandatory acceptance

Submit the independent workspace as a local Git repository or approved archive, excluding venvs, caches, credentials and unrelated data. Include approved four-wheel artifact bundle and hash manifest, both lock files, immutable baseline and candidate source/revisions, tests and fixtures, `compatibility.md` (runtime and library matrix), `migration-adr.md`, `CHANGELOG.md`, implementation `README.md`, raw and sanitized evidence as appropriate, `review.md` and recovery transcript. The brief §14.2 gives the exact deliverable contents. Do not submit this navigator as the implementation README.

### Acceptance checklist (all required)

| ID | Gate | Evidence to retain |
|---|---|---|
| M24-A1 | Original 3.13 baseline on required platforms, established before migration | Original revisions, outputs, warning inventory, environment, lock and hashes |
| M24-A2 | Old and new API contract preserved across required source and target | Immutable shared tests plus independent modern tests, exact errors and no input mutation |
| M24-A3 | Intentional deprecation category/message/count/caller correct; no unexpected deprecations | Warning tests, strict modern CLI, old/new audit and diff |
| M24-A4 | Actual common-source/test compilation and isolated optional syntax | Per-row compilation, wheel content checks and actual 3.13 negative probe |
| M24-A5 | Reproducible approved dependency install and metadata/import qualification | Lock/hashes, resolver, `pip check`, tags and negative controls |
| M24-A6 | CLI data-format, UTF-8, logical stdout/stderr, exits and boundary behavior preserved | Actual platform/fixture/subprocess results including non-ASCII path |
| M24-A7 | Honest matrix, release decision, performance disposition and recovery | Per-row evidence, ADR, timing logs and artifact rollback replay |
| M24-A8 | Independent no-AI implementation, diagnosis and technical defence | Unseen tests, before/after failure evidence, independent modification and review record |

Use the full observable conditions in §14.1; this table is a navigation summary and does not relax them. A gate with a failed/blocked/unverified mandatory component remains incomplete. No unresolved critical correctness or security issue, hidden test skip or weakened assertion is acceptable. The proposed rubric in §15 scores six dimensions 0–3, with a suggested threshold of 15/18 and no dimension below 2. A high score cannot override an unmet mandatory gate. Apply actual approved stage governance/shared templates when available; record any unavailable template or reviewer rather than claiming compliance.

### Independent implementation and AI-assisted verification

Before requesting help, explain the baseline, write the shared test plan, implement the candidate and diagnose at least one failure independently. Do not ask AI for the full migration or private holdout solutions. After your independent attempt, AI may help critique a small diff, suggest edge cases or identify relevant documentation. Verify each suggestion yourself, including dependency authenticity, command safety, warning handling and test integrity. Preserve a small review record of the suggestion, your decision and actual verification. Do not accept generated tests that merely echo implementation, remove edge cases or mock the behavior under test. Defend a change without AI: update a consumer to the new API, explain parser versus runtime behavior, reproduce and fix a regression, and justify the release/hold decision using your actual logs. Use the ten project-specific defence questions in §15.

## 13. Completion and curriculum handoff

| Item | Initial learner status |
|---|---|
| Six preceding lesson entry demonstrations | Pending |
| Project baseline and candidate implementation | Pending |
| Required runtime and library evidence | Pending |
| Independent review/defence | Pending |
| Project acceptance | Pending; do not release until evidence is complete |

After implementation, return to the module [README](../README.md), [completion gate](../completion-gate.md) and [practice questions](../practice-questions.md). These module-level documents are scheduled curriculum files; if not yet present in your local tree, use the project specification for the current assignment and revisit the links once those files are delivered. They are not additional projects. Complete the independent module assessments before advancing; project documentation completion is distinct from learner mastery.

Transfer the compatibility matrix, regression-first workflow, artifact and rollback discipline into future reusable validation libraries, data pipelines, plugin systems and production Python projects. Module 26 owns metaprogramming and dynamic registry design; Module 27 owns interpreter internals and runtime instrumentation. Do not add those advanced mechanisms to this assignment without an actual requirement. Keep the original curriculum tree unchanged.
