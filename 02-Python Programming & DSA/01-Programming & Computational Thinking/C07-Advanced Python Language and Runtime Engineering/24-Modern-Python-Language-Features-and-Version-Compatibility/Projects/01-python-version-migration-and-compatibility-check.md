# Project 01 — Python Version Migration and Compatibility Check

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `24-Modern-Python-Language-Features-and-Version-Compatibility/`  
**Directory:** `Projects/`  
**File:** `01-python-version-migration-and-compatibility-check.md`  
**Schedule:** Category 07/44; module 07/11.  
**Type:** Integrated practical project specification — core.  
**Planning estimate:** 4–8 hours after prerequisites, excluding environment acquisition, remediation, Windows/CI access and reviewer availability. Take longer if necessary; evidence, not time spent, determines completion.

> This is an assignment with an existing starter application and local dependency fixtures, not a completed migration or a solution to copy. Build the candidate yourself. Every output described below is an expected result until you reproduce it and retain its evidence. Do not confuse reading this project with passing it.

## 1. Mission and engineering context

You maintain an evaluation-reporting package used by internal ML jobs. Consumers call a legacy aggregation API and run a command-line program to transform a small JSON record into a stable JSON report. Its runtime is CPython 3.13. A new deployment fleet will use CPython 3.14; some existing consumers cannot upgrade immediately. The existing dependency also declares an upper Python-version bound that excludes the target, and the code uses a deprecated standard-library UTC API. Management wants the upgrade without changing what consumers see, except for an announced deprecation warning on the old function.

Your task is not to make the tests green by removing old consumers or relaxing a dependency constraint. It is to deliver an auditable migration candidate with an installed-artifact compatibility matrix, regression tests, a justified dependency change, a safe release decision and a reproducible rollback. Python 3.15 is an evaluation row, not an automatic release target. A newer supported interpreter can still be unsuitable if the fleet, package artifacts or consumers are not ready.

In real engineering, this pattern applies to backend SDKs, training/preprocessing libraries, batch evaluation pipelines, model-serving CLI utilities and MLOps tooling. You will practice maintaining contracts across language, runtime and distribution boundaries. You will not build a model, provision cloud infrastructure, publish a package, or certify a production service.

### 1.1 Learning outcomes

By completion you can independently inventory an existing release; distinguish language syntax, runtime behavior, library metadata and actual installed compatibility; identify warnings and removed APIs from release documentation; establish a source-runtime baseline; migrate one public interface without breaking positional or keyword consumers; replace a real deprecated standard-library call; resolve and install a new dependency version using reviewed local artifacts; test the retained runtime and actual target; quantify an observed performance change; and justify a release or hold decision with evidence and a recovery plan.

### 1.2 Entry diagnostics and remediation

| Prior curriculum | Demonstrate before starting | If you cannot do it |
|---|---|---|
| 24.01 strings | Distinguish `str`, f-string and 3.14 t-string; predict evaluation and parsing | Revisit [File 01](../SC01-Modern-String-Features-and-Deprecation-Awareness/01-f-string-internals-and-template-strings.md) |
| 24.02 warnings | Capture exact category/message/location; escalate unexpected warnings | Revisit [File 02](../SC01-Modern-String-Features-and-Deprecation-Awareness/02-the-warnings-module-and-deprecations.md) |
| 24.03 releases | Explain upstream support versus project support | Revisit [File 03](../SC02-Version-Feature-and-Runtime-Compatibility/03-python-version-differences-and-supported-release-matrix.md) |
| 24.04 syntax | Explain why a false `if` branch cannot protect unsupported syntax | Revisit [File 04](../SC02-Version-Feature-and-Runtime-Compatibility/04-feature-availability-and-version-specific-syntax-checks.md) |
| 24.05 matrix | Inspect `Requires-Python`, wheel tag, dependencies and `pip check`; distinguish install from behavior | Revisit [File 05](../SC02-Version-Feature-and-Runtime-Compatibility/05-supported-runtime-and-library-compatibility-matrix.md) |
| 24.06 migration | Show a baseline regression test, narrow shim and rollback plan | Revisit [File 06](../SC03-Migration-and-Backward-Compatibility-Testing/06-migration-with-deprecation-tests-and-backward-compatibility.md) |
| Modules 06, 07, 14, 15 | Bound a file read, decode UTF-8, handle exceptions, explain UTC and JSON | Revise relevant input/serialization lessons |
| Modules 08, 09, 16, 17, 20, initial 22 | Isolate environments, use Git, test edge cases, define public APIs, review dependencies, design a CI matrix and build a local wheel | Revisit packaging/test/security foundation; no need for a native compiler |
| Module 21 | Explain timing units, repeatability, profiling versus benchmarking | Revisit bounded `timeit` experiments |

Record one small no-AI demonstration for each group. Mark prerequisite mastery pending until you demonstrate it; previous file generation is not proof of your learning. Use the stage overview progress tracker and approved shared templates if available. Where their actual fields are unavailable, use the provisional evidence forms below and reconcile later.

## 2. Product contract and authorized migration changes

The product is `metric-lab-local`, import package `metric_lab`. Its existing dependency is `metric-lab-rules-local`, import package `metric_lab_rules`. Both distribution names are synthetic local fixtures, not packages to search for on a public registry. The supplied starter intentionally extends the File 06 metric example into a packaged application. File 06 used top-level modules and standard library only; this project uses package-qualified import paths and a separate dependency so you must exercise a genuine version transition. Treat the following contract as the authority for this assignment, not an assertion that an external product exists.

### 2.1 Functional requirements

| ID | Interface | Required contract |
|---|---|---|
| FR1 | `metric_lab.core.legacy_total(values)` | Exact `list`, 0–100 elements, each exact `int` (not `bool`) in [-1,000,000, 1,000,000]. Return `int` sum, including empty sum 0. Preserve `(values)` signature and positional/keyword calls. Do not mutate the list. |
| FR2 | Invalid aggregation input | Wrong container: `TypeError("values must be a list")`; too many: `ValueError("too many values")`; wrong element: `TypeError("each value must be an integer")`; out of range: `ValueError("value out of range")`. Check container, length, then elements in original order; first encountered violation wins. |
| FR3 | `metric_lab.core.utc_label(seconds)` | Exact `int` seconds in [0, 2147483647]; `TypeError("epoch must be an integer")` or `ValueError("epoch out of range")` for invalid input. Return UTC string with second precision and trailing `Z`. |
| FR4 | `python -m metric_lab.cli INPUT.json` | Exactly one local regular fixture path; read at most 4097 bytes and reject >4096. Decode strict UTF-8. Require exactly `values` and `epoch` keys in the top-level object. Reject duplicate keys (including escaped equivalent keys), nonstandard JSON constants, extra/missing fields and incorrect types. |
| FR5 | Valid CLI result | Exit 0, one compact JSON line with keys sorted `timestamp`, `total`, no partial output; candidate modern CLI must be warning-free. |
| FR6 | CLI failures | Input/OS/conversion failures in the stated boundary: exit 2, empty stdout, stderr `error: invalid input` plus newline. Wrong argument count: exit 2, empty stdout, stderr `usage: python -m metric_lab.cli INPUT.json` plus newline. Unexpected programming errors must remain diagnosable. |
| FR7 | Candidate `metric_lab.core.total(values)` | Same documented input/output/error contract as legacy aggregation, with a single source of validation and computation. No deprecation warning in modern path. |
| FR8 | Candidate legacy call | Retains `legacy_total(values)` and its ordinary results/exceptions. Issue `DeprecationWarning` with exact message `legacy_total is deprecated; use total(values)` attributed to the external caller. Warn before delegation, including invalid calls; error filters may raise the warning before validation. |
| FR9 | Candidate timestamp/CLI | Use a documented aware UTC conversion internally, preserve textual `Z` suffix; CLI calls the modern API, not the deprecated wrapper. Explicit UTF-8 in both releases. |
| FR10 | Distribution | Baseline 0.1.0 depends on rules 1.0.0; candidate 0.2.0 depends on rules 2.0.0. Install from vetted exact local wheels, record their digests and metadata. Do not edit rules 2.0.0 to reintroduce its removed API. |

The baseline warns about `datetime.utcfromtimestamp` when warning filters reveal it; this is expected. An invalid CLI request that fails validation before timestamp conversion must emit no warning. The candidate should not introduce any unrelated warnings. The explicit change to legacy warning behavior means observational equivalence is conditional on the consumer's warning configuration; it is not an unconditional promise. A warning-as-error consumer must move to `total` or use a narrowly scoped legacy test.

### 2.2 Inputs, outputs and limits

Starter input (UTF-8, one JSON object):

```json
{"values":[2,-3,6],"epoch":0}
```

Expected stdout (one logical line with newline), exit 0:

```text
{"timestamp":"1970-01-01T00:00:00Z","total":5}
```

| Values / epoch | Expected total / timestamp |
|---|---|
| `[]`, 0 | 0 / `1970-01-01T00:00:00Z` |
| `[-5,-6]`, 86400 | -11 / `1970-01-02T00:00:00Z` |
| 100 values of 1,000,000, epoch 2147483647 | 100,000,000 / `2038-01-19T03:14:07Z` |
| 100 values of -1,000,000 | -100,000,000 |
| `[true]`, 0 (JSON) | Invalid input; exit 2 |
| `{"values":[],"epoch":0,"extra":1}` | Invalid input; exit 2 |

The maximum magnitude of the sum is 100 × 1,000,000 = 100,000,000; there is no integer overflow within this contract. These bounded integer totals are exactly representable even in common binary64 JSON consumers. Compare decoded logical text, including key order/separators and one newline. The contract does not promise identical physical line-ending bytes on every OS; if a real consumer requires that, define and test a byte protocol separately. `utc_label` is a textual contract, not an invitation to reinterpret naive UTC as local time. Platform timestamp conversion limits still require endpoint tests in actual environments.

### 2.3 Non-functional constraints and out-of-scope items

- Correctness first: no removed validation, broadened exception catches, warning suppression or changed golden output merely to pass tests.
- Portability: common source and mandatory tests must parse on 3.13 and 3.14; no t-string in the installed source tree. Only separately scoped optional experiments may use 3.14 syntax.
- Maintainability: simple functions and explicit dependencies; no metaclasses, dynamic execution, plugins, custom build backend or unnecessary compatibility abstraction.
- Reproducibility: exact source revision, dependency wheel hashes, actual interpreter/build, test revision, commands, exit status, stdout/stderr and known limitations.
- Security: owned synthetic files only; no network, external API, GPU, administrator access, untrusted package, production secret or public publishing. A virtual environment is not a sandbox. Local build code executes with your permissions.
- Resources: one input ≤4096 bytes; ≤100 integers; subprocess timeout 5 seconds per CLI specimen; investigate a test suite exceeding 30 seconds or a local build/install exceeding 120 seconds. Use a disposable workspace and allow about 300 MB for several small environments/artifacts, depending on platform; clean owned temporary environments after retaining approved evidence. This is a planning allowance, not a hard measured upper bound.
- No actual production deployment, external service traffic, arbitrary filesystem access, database migration, native-extension compilation or performance certification. The CLI accepts only operator-selected ordinary local files, not devices, pipes, confidential files or attacker-controlled remote uploads. The parser is bounded for this learning workload, not a general hostile-input sandbox.

## 3. Runtime policy and toolchain

### 3.1 Proposed support policy

Use a maintained CPython patch from an approved installation source. Do not download an obsolete patch solely to reproduce an author observation. The baseline series is 3.13, the proposed target 3.14. As of the December 2026 lifecycle snapshot used in File 03, 3.13 receives security fixes and 3.14/3.15 are in bug-fix maintenance. Refresh the official [Python versions table](https://devguide.python.org/versions/) at execution time. Justify why 3.14 balances deployment demand and compatibility; record the rationale even if your local environment has only 3.13. The baseline package intentionally declares `>=3.13,<3.14`; this is fixture metadata, not a universal claim that the old source cannot run on 3.14. Candidate metadata `>=3.13` permits future evaluation, but its proposed product support policy is narrower: only conventional CPython 3.13/3.14 on Linux x86-64 and Windows x86-64 after full required evidence. 3.15 is evaluation-only. If you choose a stricter distribution bound in a later policy decision, a 3.15 test would need a separately labeled experimental artifact; do not bypass metadata to claim release compatibility.

| Row | Release/runtime | Platform/build | Policy |
|---|---|---|---|
| B-L | 0.1.0 / 3.13 | Linux x86-64 conventional | Required reference baseline |
| B-W | 0.1.0 / 3.13 | Windows x86-64 conventional | Required platform-specific baseline |
| C-L13 | 0.2.0 / 3.13 | Linux x86-64 conventional | Required retained-source compatibility |
| C-L14 | 0.2.0 / 3.14 | Linux x86-64 conventional | Required target |
| C-W13 | 0.2.0 / 3.13 | Windows x86-64 conventional | Required retained-source compatibility |
| C-W14 | 0.2.0 / 3.14 | Windows x86-64 conventional | Required target |
| E-L15 | 0.2.0 / 3.15 | Linux x86-64 conventional | Evaluation only |
| E-W15 | 0.2.0 / 3.15 | Windows x86-64 conventional | Evaluation only |
| N | Free-threaded, PyPy, other OS/architecture, native optional configurations | Actual identity required if investigated | Excluded from required scope; optional documented assessment |

All rows begin pending. Run available required rows; missing ones become blocked, not passed. You may finish local activities without a Windows or 3.14 runner, but the full project acceptance and release qualification remain blocked. Do not narrow the support policy merely because a runner is missing; formally approve a changed policy before measuring a different denominator. Exact tested patch and build are recorded per row; a minor-series support intent is broader than one observed patch. Keep upstream support status, application support intent, installer eligibility and observed qualification distinct.

### 3.2 Tools and workspace preflight

Use a terminal (POSIX or PowerShell), text editor, Git, approved CPython installations, `venv`, `pip`, `setuptools` build backend (82.0.1 is the known fixture builder), standard-library `unittest`, and preferably an approved pytest tool environment for the warning test. Use `packaging` for tag intersection if available. Choose Nox or tox if already provisioned, or manually execute the identical gates; implement a CI job plan independently. No new service or subscription is needed. Keep build/test tooling separate from installed-product environments. `pip wheel --no-build-isolation` is used only with the trusted locally authored sources and a separately prepared builder that already satisfies the exact backend pin; if missing, stop and obtain it through a vetted offline artifact source rather than relaxing the pin or allowing an unknown download. The runtime environments contain only the two application distributions plus their normal pip tooling. Do not use `--system-site-packages`. Pin and review pytest and its transitive dependencies separately if installed for tests. Check actual tool versions and interpreter paths before running commands.

For example, verify `python -VV`, `python -m pip --version`, `python -c "import importlib.metadata as m; print(m.version('setuptools'))"` in your approved 3.13 builder. In this document `python` means that confirmed builder unless an explicit venv executable is shown. On Windows use the approved path or `py -3.13` (only if installed) to create each venv, and `& .\.venv-baseline\Scripts\python.exe` instead of `.venv-baseline/bin/python`. PowerShell redirection and newline handling differ; use terminal transcripts or a Python subprocess collector. Check `$LASTEXITCODE` after each native command; on POSIX check `$?` immediately or use a controlled fail-fast script. A shell pipeline can hide the exit code of the original command. Capture the original code before any further command. No command here authorizes a system Python upgrade.

## 4. Architecture and proposed practice repository

The original curriculum tree contains this brief and a separate project README. Create the following implementation files in an owned *separate practice workspace*, not as new curriculum files. The next scheduled project README is not generated here.

```text
metric-migration-workspace/
  baseline/                         # preserve unchanged release 0.1.0
    pyproject.toml
    src/metric_lab/
      __init__.py
      core.py
      cli.py
  deps/                             # synthetic vendor artifacts
    v1/pyproject.toml
    v1/src/metric_lab_rules/__init__.py
    v2/pyproject.toml
    v2/src/metric_lab_rules/__init__.py
  candidate/                        # create only after baseline evidence
    pyproject.toml
    src/metric_lab/{__init__,core,cli}.py
  tests/
    test_contract.py                # immutable shared baseline/candidate oracle
    test_baseline_audit.py          # original warning policy only
    test_migration.py               # candidate-only assertions, authored by you
  optional_tests/test_pytest_warnings.py
  fixtures/sample.json
  fixtures/                        # additional small fixtures, expected outputs
  experiments/tstring_probe.py     # optional, never shipped
  wheelhouse/                      # preserved approved artifacts, no overwrites
  locks/{baseline,candidate}.txt    # hash-pinned requirements; not universal locks
  evidence/<row-id>/               # actual outputs, command records, hashes
  inventory.py
  make_lock.py
  benchmark.py
  compatibility.md
  migration-adr.md
  CHANGELOG.md
  README.md                        # implementation workspace documentation
  review.md
  .gitignore
  noxfile.py                       # or tox.ini, optional automation
  .github/workflows/compatibility.yml  # when using approved GitHub CI
```

```text
local JSON fixture --bounded bytes--> CLI --strict UTF-8 + schema validation--+
                                                                               |
old consumer --> legacy_total (deprecated wrapper) --+                        |
                                                     v                        v
new consumer -------------------------------------> total <-------------- modern CLI
                                                     |
                                                     v
                                            metric_lab_rules v2
                                            validation (pure Python)
                                                     |
                                                     v
                                               integer sum
CLI --> utc_label (aware UTC conversion) --> stable JSON result --> stdout
```

Baseline differs: CLI uses `legacy_total`; that function calls rules v1 `check_values` and `sum`; timestamp uses `utcfromtimestamp`. Components: core owns business contract and conversion, dependency owns list validation, CLI owns I/O and error translation, build metadata declares dependencies and eligibility, tests and fixtures are external behavior oracles, evidence/ADR records what is and is not supported. Avoid a circular dependency: dependency must never import `metric_lab`. The candidate has one aggregation implementation; a compatibility wrapper is justified only by existing consumers and is scheduled for future review. `string.Template` or t-strings are not needed for a machine-readable JSON protocol; use `json.dumps` rather than interpolating JSON manually. This is an explicit architectural choice.

## 5. Starter application — reproduce the old release

Create the files below exactly in the scratch root. The source is intentionally old, not a recommended final solution. Do not implement the candidate yet. The vendor fixture has no network or native code; v2 is a supplied upstream simulation with an intentional API break and wider Python metadata. Treat both dependency versions as read-only once created.

### 5.1 Source files and package metadata

Save as `deps/v1/pyproject.toml`:

<!-- file: deps/v1/pyproject.toml -->
```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "metric-lab-rules-local"
version = "1.0.0"
requires-python = ">=3.13,<3.14"

[tool.setuptools.packages.find]
where = ["src"]
```

Save as `deps/v1/src/metric_lab_rules/__init__.py`:

<!-- file: deps/v1/src/metric_lab_rules/__init__.py -->
```python
def check_values(values):
    if type(values) is not list:
        raise TypeError("values must be a list")
    if len(values) > 100:
        raise ValueError("too many values")
    for value in values:
        if type(value) is not int:
            raise TypeError("each value must be an integer")
        if not -1_000_000 <= value <= 1_000_000:
            raise ValueError("value out of range")
```

Save as `deps/v2/pyproject.toml`:

<!-- file: deps/v2/pyproject.toml -->
```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "metric-lab-rules-local"
version = "2.0.0"
requires-python = ">=3.13"

[tool.setuptools.packages.find]
where = ["src"]
```

Save as `deps/v2/src/metric_lab_rules/__init__.py`:

<!-- file: deps/v2/src/metric_lab_rules/__init__.py -->
```python
def validate_values(values):
    if type(values) is not list:
        raise TypeError("values must be a list")
    if len(values) > 100:
        raise ValueError("too many values")
    for value in values:
        if type(value) is not int:
            raise TypeError("each value must be an integer")
        if not -1_000_000 <= value <= 1_000_000:
            raise ValueError("value out of range")
```

Save as `baseline/pyproject.toml`:

<!-- file: baseline/pyproject.toml -->
```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "metric-lab-local"
version = "0.1.0"
requires-python = ">=3.13,<3.14"
dependencies = ["metric-lab-rules-local==1.0.0"]

[tool.setuptools.packages.find]
where = ["src"]
```

Save as `baseline/src/metric_lab/__init__.py`:

<!-- file: baseline/src/metric_lab/__init__.py -->
```python
"""Local metric reporting exercise."""
```

Save as `baseline/src/metric_lab/core.py`:

<!-- file: baseline/src/metric_lab/core.py -->
```python
from datetime import datetime
from metric_lab_rules import check_values


def legacy_total(values):
    check_values(values)
    return sum(values)


def utc_label(seconds):
    if type(seconds) is not int:
        raise TypeError("epoch must be an integer")
    if not 0 <= seconds <= 2_147_483_647:
        raise ValueError("epoch out of range")
    instant = datetime.utcfromtimestamp(seconds)
    return instant.isoformat(timespec="seconds") + "Z"
```

Save as `baseline/src/metric_lab/cli.py`:

<!-- file: baseline/src/metric_lab/cli.py -->
```python
import json
import sys
from pathlib import Path

from metric_lab.core import legacy_total as active_total, utc_label


def unique_object(pairs):
    result = {}
    for key, value in pairs:
        if key in result:
            raise ValueError("duplicate JSON key")
        result[key] = value
    return result


def reject_constant(value):
    raise ValueError("nonstandard JSON constant")


def read_report(path):
    with Path(path).open("rb") as stream:
        raw = stream.read(4097)
    if len(raw) > 4096:
        raise ValueError("input too large")
    data = json.loads(raw.decode("utf-8", errors="strict"),
                      object_pairs_hook=unique_object,
                      parse_constant=reject_constant)
    if type(data) is not dict or set(data) != {"values", "epoch"}:
        raise ValueError("unexpected input schema")
    total = active_total(data["values"])
    stamp = utc_label(data["epoch"])
    return {"total": total, "timestamp": stamp}


def main(argv=None):
    args = sys.argv[1:] if argv is None else argv
    if len(args) != 1:
        print("usage: python -m metric_lab.cli INPUT.json", file=sys.stderr)
        return 2
    try:
        result = read_report(args[0])
    except (OSError, ValueError, TypeError, OverflowError, RecursionError):
        print("error: invalid input", file=sys.stderr)
        return 2
    print(json.dumps(result, sort_keys=True, separators=(",", ":"),
                     ensure_ascii=True, allow_nan=False))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Save as `fixtures/sample.json`:

<!-- file: fixtures/sample.json -->
```json
{"values":[2,-3,6],"epoch":0}
```

### 5.2 Build and evidence helpers

The following helper pins the exact two artifacts for each release. It refuses to overwrite a lock; inspect and approve artifacts before generating a lock, and preserve the original. This is a deliberately small hash-pinned requirements file for the named two pure wheels, not a general dependency solver or cross-platform lock format. Build the two versions in separate commands.

Save as `make_lock.py`:

<!-- file: make_lock.py -->
```python
from pathlib import Path
import hashlib
import sys
choices = {'baseline': [('metric_lab_local','0.1.0'), ('metric_lab_rules_local','1.0.0')], 'candidate': [('metric_lab_local','0.2.0'), ('metric_lab_rules_local','2.0.0')]}
if len(sys.argv) != 2 or sys.argv[1] not in choices:
    raise SystemExit('usage: python make_lock.py baseline|candidate')
phase = sys.argv[1]
lines = []
for pkg, version in choices[phase]:
    files = list(Path('wheelhouse').glob(f'{pkg}-{version}-py3-none-any.whl'))
    if len(files) != 1:
        raise SystemExit(f'missing or ambiguous artifact: {pkg} {version}')
    digest = hashlib.sha256(files[0].read_bytes()).hexdigest()
    lines.append(f'{pkg.replace("_", "-")}=={version} --hash=sha256:{digest}')
Path('locks').mkdir(exist_ok=True)
with (Path('locks') / f'{phase}.txt').open('x', encoding='utf-8', newline='\n') as stream:
    stream.write('\n'.join(lines) + '\n')
```

Save as `inventory.py`:

<!-- file: inventory.py -->
```python
import json
import platform
import struct
import sys
import sysconfig
from importlib.metadata import distribution

names = ("metric-lab-local", "metric-lab-rules-local")
row = {"python": platform.python_version(),
       "implementation": sys.implementation.name,
       "os": platform.system(), "os_release": platform.release(),
       "arch": platform.machine(), "bits": struct.calcsize("P") * 8,
       "free_threaded_build": sysconfig.get_config_var("Py_GIL_DISABLED"),
       "gil_enabled": (sys._is_gil_enabled()
                       if hasattr(sys, "_is_gil_enabled") else None),
       "distributions": {}}
for name in names:
    dist = distribution(name)
    row["distributions"][name] = {
        "version": dist.version,
        "requires_python": dist.metadata.get("Requires-Python"),
        "requires_dist": dist.requires or [],
        "wheel": dist.read_text("WHEEL"),
    }
print(json.dumps(row, indent=2, sort_keys=True))
```

Do a line-by-line walkthrough: find the old vendor function and UTC call, follow the validation order and identify each I/O boundary. `read(4097)` permits detecting one byte beyond the maximum; strict decoding and JSON hooks prevent specified malformed input from reaching aggregation. The error boundary intentionally does not catch every `Exception`. `inventory.py` reads distribution metadata, not assumed import names. It raises if the distributions are missing; that is a failed inventory, not an empty success report. `sysconfig` reports build configuration; the optional CPython GIL-state probe reports runtime state, which can differ on free-threaded builds. Do not publish raw machine names, private paths or full environment variables in shared evidence.

### 5.3 Build the original artifacts

From the workspace root after reviewing every file, ensure `wheelhouse`, `locks`, and `evidence` exist. Add `.venv*/`, `__pycache__/`, `.pytest_cache/`, build/ and `*.egg-info/` to `.gitignore`; decide whether to store approved wheels as controlled release artifacts rather than in Git. Do not ignore contract tests or evidence manifests. Execute each command separately and retain logs. The explicit `./` prevents pip treating a local directory name as a registry package. Do not build both versions of the same distribution in one resolution invocation.

```bash
python -m pip wheel --no-cache-dir --no-index --no-deps --no-build-isolation --wheel-dir wheelhouse ./deps/v1
python -m pip wheel --no-cache-dir --no-index --no-deps --no-build-isolation --wheel-dir wheelhouse ./deps/v2
python -m pip wheel --no-cache-dir --no-index --no-deps --no-build-isolation --wheel-dir wheelhouse ./baseline
```

Expected wheel names: `metric_lab_rules_local-1.0.0-py3-none-any.whl`, `metric_lab_rules_local-2.0.0-py3-none-any.whl`, `metric_lab_local-0.1.0-py3-none-any.whl`. If your reviewed backend produces a different legitimate tag, stop and investigate; adapt the lock generation only after a documented review. Check archive contents (ZIP listing only; no arbitrary extraction), `METADATA`, `WHEEL`, package file names and SHA-256 hashes. Use `python -m pip hash wheelhouse/metric_lab_local-0.1.0-py3-none-any.whl` as an independent digest check. Build hashes will vary across environments/build times; record the actual artifact, not someone else's hash. A checksum matches approved bytes but does not establish code trust or independent reproducible building. Archive these original wheels and reviewed lock, do not overwrite the same release filename. `--no-deps` here is solely a build step; dependency installation below must use the actual resolver.

```bash
python make_lock.py baseline
python3.13 -m venv .venv-baseline
.venv-baseline/bin/python -VV
.venv-baseline/bin/python -m pip --isolated install --no-index --only-binary=:all: --find-links wheelhouse --require-hashes -r locks/baseline.txt
.venv-baseline/bin/python -m pip check
.venv-baseline/bin/python inventory.py
.venv-baseline/bin/python -W always::DeprecationWarning -m metric_lab.cli fixtures/sample.json
```

Expected: install 0.1.0 and 1.0.0, `pip check` exits 0, inventory shows `Requires-Python` bounds and wheel tags, sample stdout matches FR5, stderr contains a warning mentioning `utcfromtimestamp`. Prove the import comes from the installed package (`python -c "import metric_lab.core as m; print(m.__file__)"` using the venv interpreter). Do not set `PYTHONPATH` to baseline source during installed-artifact verification. Build logs and filenames alone are not enough. Run in an isolated shell without user-controlled pip configuration, import-path overrides or warning filters. `--isolated` ignores environment/user configuration; still inspect trusted system configuration and ensure no index is accessed. If an interpreter cannot bootstrap pip or the trusted builder is absent, record a blocker.

## 6. Milestone 1 — characterize before changing implementation

**Deliverable:** original source, dependency metadata, exact locks and fixture/test hashes, a baseline test log and Git revision. Do this before touching `candidate/`. If the original is red, stop and diagnose. Do not retrospectively make the baseline green by copying candidate code or rewriting the requirement. Record known defects separately and obtain an explicit decision whether they are bugs to fix or behavior to preserve.

### 6.1 Build an independent oracle

Write `tests/test_contract.py` from the functional requirements, not by generating expected output from the implementation. Use `unittest` methods (or an equivalent pinned pytest suite). The shared contract tests must run unchanged for baseline and candidate. Use a helper to capture intentional wrapper warnings around legacy calls: allow zero before migration or exactly one warning matching FR8 afterwards; reject any unrelated warning, including a wrong category/message. Use `try/finally` so unexpected warnings are checked even when validation raises. Candidate-only tests must require the warning (the shared test allowing zero is not sufficient). Use `warnings.catch_warnings(record=True)` and an `always` filter scoped to the call; do not globally ignore warnings. Use `sys.executable` and `subprocess.run([...], capture_output=True, text=True, encoding="utf-8", timeout=5, check=False)` for CLI tests, forwarding explicitly chosen `-W` flags from the parent or setting the expected phase-specific flags. Compare exit status and both streams. Use `TemporaryDirectory` for owned test fixtures, close handles, and remove files only inside the workspace. A small example of two *baseline-only* checks follows; write all other cases independently.

Save as `tests/test_baseline_audit.py` (do not include it in the candidate test phase):

```python
import unittest
import warnings
from metric_lab.core import legacy_total, utc_label


class BaselineAudit(unittest.TestCase):
    def test_original_legacy_result_and_no_own_warning(self):
        with warnings.catch_warnings(record=True) as seen:
            warnings.simplefilter("always")
            self.assertEqual(legacy_total([2, -3, 6]), 5)
        self.assertEqual(seen, [])

    def test_real_stdlib_deprecation(self):
        with warnings.catch_warnings(record=True) as seen:
            warnings.simplefilter("always")
            self.assertEqual(utc_label(0), "1970-01-01T00:00:00Z")
        self.assertEqual(len(seen), 1)
        self.assertIs(seen[0].category, DeprecationWarning)
        self.assertIn("utcfromtimestamp", str(seen[0].message))
```

These are examples of phase-specific tests, not the shared contract suite. The baseline audit characterizes an intentionally changed property; keep it in version control and run it again on rollback. It must not be run as though the candidate is supposed to remain deprecated internally. Keep the shared behavior tests byte-identical. Baseline shared tests may permit the known UTC warning in success paths; assert that any visible warnings match the known baseline behavior and verify count/category separately. The candidate strict suite must reject it.

### 6.2 Test-plan table — minimum independent cases

Use independent expected constants; add at least two held-out cases not in guided lessons. Tests may group cases via subtests, but log both test method count and important boundary coverage. Do not mock the aggregation, the dependency API, the UTC conversion or the actual CLI interpreter in qualification tests.

| ID | Case | Expected result | Phase |
|---|---|---|---|
| T01 | `[2,-3,6]`, keyword `values=`; positional call; original list after call | Exact int 5; same input | Both |
| T02 | `[]`, negative list `[-5,-6]` | 0, -11 | Both |
| T03 | Endpoints ±1,000,000 and 100 maximal/minimal elements | Correct integer totals | Both |
| T04 | 101 elements | Exact length error | Both |
| T05 | Tuple, string, None, dict, list subclass | Exact container error | Both |
| T06 | bool, float, str, nested list, int subclass | Exact element error; no mutation | Both |
| T07 | ±1,000,001, multiple different invalid items | Range/type errors in documented order | Both |
| T08 | Epoch 0, 86400, 2147483647 | Exact FR3 strings | Both |
| T09 | bool epoch, -1, upper bound+1 | Exact type/range errors | Both |
| T10 | Valid fixture via real installed CLI | Exit 0, expected logical stdout | Both |
| T11 | Missing/extra keys, non-object JSON | Exit 2, FR6 | Both |
| T12 | Duplicate keys including escaped duplicate (`"epoch"` and `"\u0065poch"` in raw JSON) | Exit 2 | Both |
| T13 | Malformed UTF-8, malformed JSON, `NaN`, `Infinity`, `-Infinity` | Exit 2 | Both |
| T14 | Valid JSON with invalid values/epoch | Exit 2, no partial stdout | Both |
| T15 | Valid JSON padded to exactly 4096 bytes, then 4097 | Success, then rejection | Both |
| T16 | No args, two args, missing file | Exact exit and stderr contract | Both |
| T17 | Original warning inventory | Known UTC deprecation, no legacy API warning | Baseline only |
| T18 | Legacy signature, warning count/category/message/caller filename and line | Exact FR8 | Candidate |
| T19 | Legacy invalid input under capture and strict filters | Old exception under ordinary capture; warning exception under error filter | Candidate |
| T20 | Modern API all FR1–FR2 cases | Same independent oracles; no warnings | Candidate |
| T21 | CLI strict warnings, valid input and all invalid paths | Strict success or normal FR6 errors, no unexpected deprecations | Candidate |
| T22 | Installed version, requires, import origin, dependency API | Actual matching artifact; new API present, old absent in v2 | Both, phase-aware |
| T23 | Mixed candidate 0.2.0 and rules 1.0.0 | Resolver rejects incompatible constraints | Packaging negative control |
| T24 | Tampered hash, absent wheel | Installer rejects without changing accepted environments | Packaging negative control |
| T25 | Modern syntax in common source (temporary copy) | Actual 3.13 compilation rejects | Negative control |
| T26 | Legacy replay after rollback | Baseline old API, original warning, exact output | Rollback |

A missing file test should use a non-existent path inside a temporary directory. Do not test protected system directories or special files. Boundary JSON padding uses ASCII spaces after a complete JSON value. Include a fixture path with a non-ASCII name on each actual OS (e.g. `métric.json`) and check logical output; do not use a real user filename. Two deliberately new holdouts could test competing type/range errors and escaped duplicate keys, but design at least two more yourself before reviewing the reference behavior. Any fixed expected answer must be justified from the contract. Preserve tests even if a failure is inconvenient.

### 6.3 Execute and preserve baseline

From workspace root, only after implementing your independent `tests/test_contract.py` and the audit above:

```bash
.venv-baseline/bin/python -W error::SyntaxWarning -m compileall -f -q baseline/src tests/test_contract.py tests/test_baseline_audit.py
.venv-baseline/bin/python -W always::DeprecationWarning -m unittest discover -s tests -p 'test_contract.py' -v
.venv-baseline/bin/python -W always::DeprecationWarning -m unittest discover -s tests -p 'test_baseline_audit.py' -v
.venv-baseline/bin/python -W always::DeprecationWarning -m metric_lab.cli fixtures/sample.json
```

Do not proceed until baseline tests pass, the actual known warning is captured and unrelated warnings investigated. Record separate stdout/stderr logs and exit codes. Compute and record SHA-256 for source, wheel files, lock, fixture and shared tests (e.g. `python -c "import hashlib,pathlib; print(hashlib.sha256(pathlib.Path('tests/test_contract.py').read_bytes()).hexdigest())"`). Commit baseline sources, test oracles and evidence manifest in your owned local Git repo (configure identity locally if needed). Retain a baseline tag or commit ID and immutable artifacts. No Git remote required. On Windows repeat the baseline row with the same approved wheels and real 3.13; do not infer its behavior from Linux. Mark it blocked if unavailable.

## 7. Milestone 2 — perform the compatibility investigation

**Deliverable:** inventory, research log, library matrix and migration ADR proposal, before implementation. A candidate must be a justified response to specific findings, not a broad rewrite. Work through this table; fill the actual observations and source/version in your own investigation record.

| Investigation | What to verify | Decision question |
|---|---|---|
| Upstream support | Current release schedule and maintained patch policy | Why 3.14, not automatically 3.15? |
| Language syntax | AST inspection of trusted source, compiler on actual runtimes | Which files must parse on 3.13? Which syntax is optional? |
| Standard library | 3.13 and 3.14 release notes and datetime docs | When was the UTC method deprecated? Is it removed or merely deprecated in your target? |
| Warnings | Source-run warning log, category, message, caller, trigger | Which warning is intentional? Which must be eliminated? |
| Dependencies | `METADATA`, `WHEEL`, `Requires-Python`, `Requires-Dist`, API surface and import tests | Why does v1 exclude 3.14? Why is v2 not a drop-in API replacement? |
| Build / OS | Interpreter version, implementation, OS, CPU, GIL build and state | What must be separately tested on Windows or other builds? |
| Encoding / serialization | Explicit UTF-8, compact logical JSON, UTC suffix, old fixtures | What data must survive rollback? What is platform-specific? |
| Packaging / CI | Actual wheel selection, installer, tests, required rows | What evidence would make release admissible? |

Use PEP 387 as an example of upstream compatibility policy, not as your application's mandatory deprecation schedule. Read the official 3.14 release notes and 3.15 notes for the optional evaluation, including annotation evaluation and UTF-8 mode changes; decide which affect this code rather than copying a list of all features. The baseline UTC method has been deprecated since 3.12. An aware `datetime.fromtimestamp(seconds, UTC)` is its documented replacement. Verify status rather than assuming a future removal date. Ensure the migration does not append `Z` to a string that already contains `+00:00`; an internal aware representation and external representation are separate contracts.

### 7.1 Dependency matrix and native-extension assessment

Record the actual metadata read from artifacts and installed distributions. The proposed fixture inventory is below; confirm these values rather than filling "pass" from this table.

| Distribution | Version | Declared Python | Required dependency | Expected artifact tag | Role |
|---|---|---|---|---|---|---|
| metric-lab-local | 0.1.0 | >=3.13,<3.14 | metric-lab-rules-local==1.0.0 | py3-none-any | Baseline |
| metric-lab-rules-local | 1.0.0 | >=3.13,<3.14 | None | py3-none-any | Baseline validation |
| metric-lab-local | 0.2.0 | >=3.13 | metric-lab-rules-local==2.0.0 | py3-none-any | Proposed candidate |
| metric-lab-rules-local | 2.0.0 | >=3.13 | None | py3-none-any | Upgraded validation |

Add fields per artifact: file name/hash/provenance, actual compatible tag intersection on each row, installer version, resolution result, installation result, `pip check`, import/API result, behavioral test result, reviewer and known gaps. `py3-none-any` is a declared pure-Python tag; it does not override `Requires-Python` or prove execution. Inspect both wheels using `zipfile.ZipFile` in read-only mode; use `importlib.metadata` after install. The fixture deliberately includes a direct dependency but no additional transitive package; do not invent a transitive graph. In a larger system the full dependency closure and every selected artifact must be locked and reviewed. `pip freeze` is useful inventory, not by itself a hash-pinned, multi-environment lock.

Native extensions are not required for this fixture. Explicitly record "none in selected application dependency closure" after inspecting metadata, tags and archive contents. The interpreter itself may contain native modules; this statement is about the project's application artifacts. Demonstrate the decision method using prior File 05 knowledge: compare these *hypothetical* names, not downloads:

```text
metric_demo-1.0-cp313-cp313-manylinux_2_28_x86_64.whl
metric_demo-1.0-cp314-cp314-win_amd64.whl
metric_demo-1.0-cp314-cp314t-manylinux_2_28_x86_64.whl
```

For each, explain implementation/version, ABI (including free-threaded ABI), OS/architecture and relevant system-library constraints. If the trusted `packaging` tool is present, parse fixed filenames with `packaging.utils.parse_wheel_filename`, compare their tag sets to `set(packaging.tags.sys_tags())` on the actual tool runtime, and label results as *tag feasibility only*. A conventional CPython 3.13 environment does not accept a CPython 3.14-only tag simply because the source is Python. A tag match does not establish that a wheel exists, installs, loads or performs correctly. No fake distribution should be downloaded or installed. If a real product later chooses NumPy or another compiled dependency, inspect official supported builds, wheel availability and system dependencies, pin the actual vetted artifacts and run numerical parity on each target. A separately observed native test from File 05 cannot qualify this project. Missing native configuration is optional awareness evidence here, not a required native build.

### 7.2 Syntax investigation and isolation experiment

Find `ast.Call` nodes and imported names in the small trusted baseline core with `ast.parse`. Record suspicious APIs and inspect them against docs. Static matching can miss dynamic calls and report false positives; never claim a complete migration inventory from AST alone. Do not evaluate input-supplied expressions. Actual source compilation is a separate gate.

For an optional 3.14 demonstration, create `experiments/tstring_probe.py` outside `candidate/src` and the required test discovery tree:

```python
from string.templatelib import Template

score = 0.875
result = t"score={score:.1%}"
assert isinstance(result, Template)
assert result.values == (0.875,)
assert result.interpolations[0].format_spec == ".1%"
```

It illustrates structured interpolation, not an automatically rendered string or security guarantee. With actual 3.13, compile only this disposable file and expect a nonzero syntax rejection (`python -m py_compile experiments/tstring_probe.py` using the 3.13 interpreter). If 3.14 exists, run this file separately with 3.14 and record output/exit. Do not import it from the common package or place it in the wheel. Keep this file out of common test collection. Also use a trusted temporary source string with a false version guard around the t-string; compile it on 3.13 and explain why parsing happens first. The 3.13 rejection is real evidence for that file, not a 3.14 success; an AST `feature_version` approximation is not an alternate interpreter. The optional modern syntax path is not required for normal CLI behavior. Use ordinary f-strings for trusted diagnostics when useful, and keep JSON serialization separate.

### 7.3 Record the change plan before implementation

Write `migration-adr.md` with: title; status proposed; date/review date; old/target versions and supported rows; context and consumer obligations; source evidence; options (stay on 3.13, target 3.14 retaining 3.13, jump to 3.15, split artifacts); decision and why; dependency/API/encoding changes; exact intentional behavior change; compatibility and performance risk; acceptance criteria; rollback plan; owner and next review. No actual manager or production approval is implied by this educational ADR. The proposed fixture is deliberately small enough that one shared implementation and a narrow warning wrapper is less complex than per-version implementations. If your ADR differs, document the trade-off and obtain review before changing the contract.

## 8. Milestone 3 — independently implement the migration

Only begin after baseline evidence exists. Make a copy of the **source files** and `pyproject.toml` under `candidate/` (not build output, `.pyc`, `.egg-info` or installed files). The following are requirements and hints, not a complete candidate implementation. Do not read a reference solution, or ask AI to produce the whole migration. Keep separate commits for changes and tests; use a small diff with an explicit purpose. Retain the baseline source/artifact without rewriting history.

| Step | Required change | Independent verification / hint |
|---|---|---|
| 1 | Record original dependency metadata and exact vendor API | Inspect v1 and v2 source and `METADATA`; old name is absent in v2. Do not edit vendor artifacts. |
| 2 | Select candidate dependency and update application package metadata | Candidate version `0.2.0`, `requires-python = ">=3.13"`, dependency `metric-lab-rules-local==2.0.0`. Keep build backend pin; metadata admits evaluation but does not declare tested support. |
| 3 | Introduce modern public aggregation `total(values)` | Use v2 validation once and preserve FR1/FR2; one arithmetic implementation, no version check required. |
| 4 | Retain old public entry point | Exact original parameter name; use a one-layer warning wrapper, caller attribution and delegation. Preserve ordinary result and exceptions. |
| 5 | Replace UTC conversion | Aware UTC API, same validation and `Z` representation. Independent known date endpoints are oracles. |
| 6 | Update CLI to modern path | Do not send a warning to every new CLI consumer; preserve error handling, UTF-8 and output contract. |
| 7 | Add migration tests | Phase-specific warning tests, modern API edge cases, strict warnings CLI, installed dependency version/absence of old vendor API. Keep existing shared contract unchanged. |
| 8 | Review candidate source boundary | No new syntax unsupported by retained runtime; exclude optional experiment from wheels. Review `git diff` and wheel archive. |

Implement steps 2–6 yourself. A useful design constraint: there must not be two separate implementations of sum/validation. Do not add compatibility monkeypatching or suppress the dependency error to hide a missing vendor API. An import or missing function failure with v2 is the evidence for adjusting your call site, not a reason to bypass the dependency resolver.

Write `tests/test_migration.py` based on T18–T22. In the warning test determine the next call's expected source line (e.g. CPython `sys._getframe().f_lineno + 1` just before the call); capture exactly one warning and compare resolved filename and line, category and message. Frame inspection is a CPython-specific diagnostic, not application logic; do not retain frames. Under `error::DeprecationWarning` the legacy call intentionally raises before delegation. Test this explicitly. Verify `total` with normal/boundary/error inputs and no warning. Execute subprocess CLI under strict deprecation/future warning options. For pytest, add an optional separate test using `with pytest.warns(DeprecationWarning, match="legacy_total is deprecated; use total") as seen:` and verify return value, count and call site; do not rely on regex matching alone because the warning could have been emitted more than once. Also reject warnings from the modern API. This optional pytest test complements the standard-library suite, it does not replace it or justify requiring external packages for normal installation.

**Definition of ready for artifact build:** baseline hashes preserved; changes limited to approved scope; source, metadata and tests reviewed; actual candidate source compiles on current 3.13; new tests target independent oracles; planned warning behavior documented; no unsupported feature added to common source.

## 9. Milestone 4 — build, resolve and install the candidate

Build candidate from workspace root using the approved builder; compare the wheel source/package metadata to the intended diff. The dependency v2 wheel is already reviewed and available. Record new artifact hashes rather than modifying the baseline lock.

```bash
python -m pip wheel --no-cache-dir --no-index --no-deps --no-build-isolation --wheel-dir wheelhouse ./candidate
python make_lock.py candidate
python3.13 -m venv .venv-candidate313
.venv-candidate313/bin/python -VV
.venv-candidate313/bin/python -m pip --isolated install --no-index --only-binary=:all: --find-links wheelhouse --require-hashes -r locks/candidate.txt
.venv-candidate313/bin/python -m pip check
.venv-candidate313/bin/python inventory.py
```

Verify the actual versions are 0.2.0 and 2.0.0. Check `Requires-Python`, dependency version and `WHEEL` against the artifact and lock. Metadata generators may normalize the order of equivalent version-specifier terms; compare their semantics (or parsed specifier sets), not just the raw comma-separated text. Use an installed import smoke test in the isolated environment: import `metric_lab.core`, import `metric_lab_rules`, assert `validate_values` is callable and `check_values` absent; verify the core module comes from that environment's installed package. These are API shape checks, not yet behavioral qualification. Do not mix candidate and baseline artifacts within the same venv or modify accepted environments during a negative test. Use `--no-index` and explicit local artifact paths; no production access. Do not use `--no-deps` for this installation.

### 9.1 Dependency rejection drills

Run on a disposable copy or use `pip install --dry-run --ignore-installed` with actual resolver. The following command must fail because 0.2.0 requires 2.0.0, not 1.0.0:

```bash
.venv-candidate313/bin/python -m pip --isolated install --dry-run --ignore-installed --no-index --only-binary=:all: --find-links wheelhouse metric-lab-local==0.2.0 metric-lab-rules-local==1.0.0
```

Make a *separate* copy of the candidate requirements (e.g. `locks/bad-hash.txt`) changing one SHA-256 to 64 zeroes. Use the same dry-run with `--require-hashes -r locks/bad-hash.txt`; expect nonzero hash rejection. For a missing-wheel drill use an empty local wheel directory in a disposable configuration; resolver must fail rather than fall back to an unreviewed index. Verify original locks and environments remain unchanged. If you run a real install instead of dry-run, use a fresh disposable venv, never the accepted one. Preserve the failing command/status and sanitized diagnostic. A nonzero caused by a wrong command is not evidence that the intended security control detected the defect; inspect the error type/reason. Do not regenerate an accepted digest merely to make a mismatch disappear.

### 9.2 Candidate source-runtime regression gate

Use the actual retained 3.13 interpreter from the candidate environment; from workspace root:

```bash
.venv-candidate313/bin/python -W error::SyntaxWarning -m compileall -f -q candidate/src tests/test_contract.py tests/test_migration.py
.venv-candidate313/bin/python -W error::DeprecationWarning -W error::FutureWarning -m unittest discover -s tests -p 'test_contract.py' -v
.venv-candidate313/bin/python -W error::DeprecationWarning -W error::FutureWarning -m unittest discover -s tests -p 'test_migration.py' -v
.venv-candidate313/bin/python -W error::DeprecationWarning -W error::FutureWarning -m metric_lab.cli fixtures/sample.json
```

The explicit test patterns keep baseline-only audit out of the candidate run without deleting it. Compile shared candidate files and required candidate tests, not optional t-string experiments or baseline-only tests. Compare exact logical CLI output with baseline and expected fixture. Candidate stderr should be empty for valid input; error paths must match FR6. Review all warnings including categories not escalated by these flags; record intentional warnings and investigate unknown ones. Do not broaden suppression. If using pytest in a separately provisioned approved tool environment for candidate, first install the same candidate artifacts and the reviewed pinned test closure, then run only the candidate-specific pytest file with strict warning policy. Record tool versions and artifact identity; do not mistake a test in the builder's inherited environment for a clean product row.

## 10. Milestone 5 — actual runtime and library matrix qualification

Create a separate new venv for each available row; use the **actual** installed interpreter, not a changed `sys.version_info` variable, container label or AST feature version. On Linux x86-64, for the target row if available:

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

Use the same approved wheels because this fixture's tags are pure Python; still verify metadata and behavior on every actual row. In Windows PowerShell use `py -3.14 -m venv .venv-candidate314` if the real interpreter exists, `& .\.venv-candidate314\Scripts\python.exe` for every command, and capture the actual OS/architecture/build. Run B-W and both candidate Windows rows on real Windows x86-64. A Linux runner cannot become Windows because its label says so. If 3.14 or Windows is unavailable, stop that row and record blocked with the specific missing prerequisite, responsible person and evidence required; do not substitute 3.13. The baseline 0.1.0 metadata intentionally excludes 3.14, so do not install it there by bypassing `Requires-Python`. You may document the expected metadata restriction using a specifier check, separately from actual installer behavior. Test 3.15 only in its own clean environment (including UTF-8 legacy fixtures and strict warning policy), without changing required scope. Optional experimental t-string code is independently run only on 3.14+.

After every target-specific change, rebuild candidate with a new unique release version or a clearly segregated trial artifact directory and regenerate its reviewed lock; retain previous evidence and rerun all required rows with the final same artifact set. The initial candidate version 0.2.0 is the required exercise target; during iterations use separate trial directories until the final artifact is approved, and never overwrite an approved wheel with different bytes under the same filename. If changing version, align both lock helper and manifest. Source compilation and actual installed import/contract tests both matter; source passing does not prove packaging contains the right files. Inspect wheel archive and run tests outside source path. Never claim target behavior from source-runtime test results.

### 10.1 Evidence matrix template

Use `compatibility.md` with one row per exact configuration and artifact revision. Start with these planned rows, then replace PENDING with actual evidence and reasons. `N/A` requires a reason, not a shortcut. Report baseline warning policy separately from candidate strict policy. The matrix is intentionally blank of execution results; fill it from your own work.

| Row | Actual Python/build, OS/arch | Wheel hashes / lock | Install & pip check | Compile & import | Regression & warning | CLI & workload | Outcome / blocker |
|---|---|---|---|---|---|---|---|
| B-L | PENDING | PENDING | PENDING | PENDING | PENDING | PENDING | PENDING |
| B-W | PENDING | PENDING | PENDING | PENDING | PENDING | PENDING | PENDING |
| C-L13 | PENDING | PENDING | PENDING | PENDING | PENDING | PENDING | PENDING |
| C-L14 | PENDING | PENDING | PENDING | PENDING | PENDING | PENDING | PENDING |
| C-W13 | PENDING | PENDING | PENDING | PENDING | PENDING | PENDING | PENDING |
| C-W14 | PENDING | PENDING | PENDING | PENDING | PENDING | PENDING | PENDING |
| E-L15 | PENDING | PENDING | PENDING | PENDING | PENDING | PENDING | Evaluation |
| E-W15 | PENDING | PENDING | PENDING | PENDING | PENDING | PENDING | Evaluation |

For each phase add a library matrix from 7.1 with actual distribution version, metadata, tags, selected wheel and each gate's evidence reference. Keep baseline and candidate runtime qualification separate: **candidate required coverage = number of verified C rows / 4**; baseline readiness = verified B rows / 2. Example (illustration only): one C row verified, three blocked = 25% of required candidate rows, not 100% of executed rows. A required skip is blocked/unverified; it never counts as pass. A required failed gate means FAILED even if another scoped test passes. Use `VERIFIED` only if every required gate for that specific row/revision passed and evidence is complete; `FAILED` if a required gate actually failed; `BLOCKED` if execution cannot proceed for a stated prerequisite; `UNVERIFIED` if incomplete or not attempted; `OUT OF SCOPE` only if policy excludes it. Missing evidence is not evidence of incompatibility. `EVALUATION` is a policy classification, not an execution outcome. Keep optional results distinct.

### 10.2 Record commands and audit reproducibility

For each gate create a structured entry with row ID, phase, exact command (including interpreter), working directory, timestamp, duration if measured, exit status, source revision, wheel/lock/test/fixture hashes, actual test count and skip/failures, sanitized stdout/stderr reference, limitation and next step. Example blank record:

```text
row_id: C-L14
phase: strict regression
runtime_identity: [actual]
source_revision: [actual]
artifact_digests: [actual]
lock_digest / test_digest / fixture_digest: [actual]
command / cwd: [actual]
start_time_utc / duration: [actual]
exit_status: [actual or NOT RUN]
collected / passed / failed / skipped: [actual or NOT RUN]
stdout_log / stderr_log: [path]
outcome: [status]
reason / reviewer / next action: [fill]
```

Use actual output. Never fabricate target logs or substitute an expected example. Do not store credentials, private machine paths or proprietary consumer inputs in shared evidence; redact copies while retaining the original locally where appropriate. If a log includes unexpected data, do not publish it. A peer should reproduce at least one verified row from the preserved artifact and exact commands without relying on the original venv.

## 11. Milestone 6 — automation and CI design

Use manual gates first to understand failures. Then automate without concealing the actual runtime, installs, missing interpreters or tests. Nox is an optional tool if already approved and provisioned; tox is an acceptable alternative (e.g. `env_list = py313,py314` with missing interpreters not skipped). Neither tool's environment name proves the Python version. This configuration is a guided starting point for Nox on an owned workspace root and a tool version supporting `download_python`; review installed Nox docs. It is not evidence of a hosted CI run. It creates fresh sessions, requires Python already installed and uses local reviewed artifacts only. If Nox/its virtualenv backend attempts to fetch anything, stop and use the manual procedure. Run required sessions with `--error-on-missing-interpreters` if supported, otherwise treat missing session as blocked in the external evidence checker. Verify both session identities before qualification.

```python
# noxfile.py (optional orchestrator; run from workspace root)
import nox


@nox.session(python=["3.13", "3.14"], reuse_venv=False,
             download_python="never")
def candidate(session):
    session.run("python", "-VV")
    session.run("python", "-m", "pip", "--isolated", "install",
                "--no-index", "--only-binary=:all:", "--find-links", "wheelhouse",
                "--require-hashes", "-r", "locks/candidate.txt")
    session.run("python", "-m", "pip", "check")
    session.run("python", "inventory.py")
    session.run("python", "-W", "error::SyntaxWarning", "-m", "compileall",
                "-f", "-q", "candidate/src", "tests/test_contract.py",
                "tests/test_migration.py")
    for pattern in ("test_contract.py", "test_migration.py"):
        session.run("python", "-W", "error::DeprecationWarning", "-W",
                    "error::FutureWarning", "-m", "unittest", "discover",
                    "-s", "tests", "-p", pattern, "-v")
    session.run("python", "-W", "error::DeprecationWarning", "-W",
                "error::FutureWarning", "-m", "metric_lab.cli",
                "fixtures/sample.json")
```

Check that both required test files exist and that test counts are nonzero and match your reviewed plan before accepting a run. `unittest discover` can report success with zero tests; verify logs and add an explicit collection/count gate. The Nox example does not generate the evidence manifest or benchmark; your automation/CI must add those checks or link separate records. Use the actual `nox --version` and `nox --help`, and the approved tool's configuration docs. Do not install a new orchestrator just to claim automation; a missing one is a documented optional-tool gap.

### 11.1 CI assignment (independent implementation)

Author a workflow for an approved CI platform, or a local runner script and CI job specification if hosted access is not available. Follow Module 20's standards. The required candidate matrix is the Cartesian product of `[3.13, 3.14]` and `[Linux x86-64, Windows x86-64]`, conventional GIL-enabled builds. Baseline jobs B-L/B-W use Python 3.13, and evaluation jobs 3.15 are reported separately. Use vetted runner images, exact maintained interpreter patches at execution time and pinned reviewed CI actions or local scripts. Never put write credentials in a test workflow; no publishing. Set minimal permissions, isolate untrusted changes, restrict artifact access and use no external production data. Provision the approved artifact bundle via your controlled CI artifact mechanism; do not pull these synthetic names from public indexes. The following is a job plan, not an executable platform-specific workflow; write the actual workflow yourself.

```text
job: candidate_required
matrix: python = [3.13, 3.14], platform = [linux-x86_64, windows-x86_64]
fail-fast: false (preserve all available evidence)
permissions: read-only source and approved artifact retrieval
steps:
  checkout immutable reviewed source/test revision
  select approved real interpreter; verify actual minor/OS/arch/build
  retrieve exact reviewed wheelhouse + lock; verify digests
  create clean venv; use its explicit interpreter
  install offline with hashes and dependency resolution; pip check
  capture inventory and import origin
  compile shared source and required tests with SyntaxWarning as error
  run both required test suites with strict deprecation/future warning policy
  verify nonzero expected test counts and required cases (no hidden skips)
  execute real CLI smoke and compare expected output/exit
  attach logs even on failed jobs, plus revision/row identity
aggregate:
  require all 4 unique candidate rows + 2 baseline rows for same approved revisions
  reject missing, skipped, stale, failed or mismatched artifacts
  attach performance/recovery records and make explicit release/hold decision
```

For a platform-specific implementation, use its official Python matrix documentation; avoid copying unsafe shell snippets. Report YAML/schema review separately from actual CI execution. An unavailable hosted runner is blocked, not passed. Keep expected-failure experiments in separately labeled jobs (never turn all errors into allowed failures). An optional evaluation failure need not block the release unless it exposes a bug in a required contract; record and triage it. CI job status alone is not a qualification result without verified test collection and artifact identity.

## 12. Milestone 7 — performance and resource checks

Use the same small deterministic aggregation workload on installed baseline and candidate with actual interpreter identities. Avoid timing warning output (baseline CLI calls the legacy aggregation without its own warning, candidate CLI calls `total` directly). Compare the active modern path to the original active path; a warning-heavy legacy consumer is a separate workload. No new model or GPU is needed. Save this bounded harness as `benchmark.py`:

<!-- file: benchmark.py -->
```python
import json
import platform
import statistics
import timeit
from importlib.metadata import version
from metric_lab.cli import active_total

values = list(range(-50, 50))
if active_total(values) != -50:
    raise RuntimeError("incorrect benchmark result")
for _ in range(100):
    active_total(values)
number, repeat = 3000, 7
samples = [t * 1_000_000 / number for t in
           timeit.Timer(lambda: active_total(values)).repeat(repeat, number)]
print(json.dumps({"python": platform.python_version(),
                  "app": version("metric-lab-local"),
                  "rules": version("metric-lab-rules-local"),
                  "calls_per_batch": number, "samples_us": samples,
                  "median_us": statistics.median(samples)}))
```

Run on the same source-runtime machine in alternating order: baseline, candidate, candidate, baseline. Use `.venv-baseline/bin/python benchmark.py` and `.venv-candidate313/bin/python benchmark.py` (or Windows equivalent). On 3.14 run the candidate in its actual target environment, compare with candidate 3.13 on the same machine where possible, and retain actual differences in interpreter/dependencies/OS. Do not force-install the excluded old artifact on 3.14. Each process measures seven batches of 3,000 calls with warm-up; record all samples and median, units, runtime/build, machine, tool version, workload and background activity. `timeit` normally disables cyclic GC during timing; this workload is not a production memory benchmark. For CLI workload measure end-to-end separately, including process startup and I/O, with a fixed fixture; never infer CLI latency from the core microbenchmark.

Calculate relative change `(candidate_median - baseline_median) / baseline_median × 100%` and absolute change in microseconds (ensure positive baseline). Illustrative values 8.0 → 10.4 microseconds: +2.4 µs, +30%; throughput for isolated serial calls would fall from 125,000 to about 96,154 calls/s, not 30%. For 100,000 calls the isolated extra time estimate is 0.24 s, excluding other operations. Proposed learning triage threshold (from File 06): investigate if both relative increase >20% and absolute increase >2 µs/call in repeatable comparable trials. Choose thresholds before running, not after observing data. Do not claim statistical equivalence or universal improvement if the threshold is not triggered. If noisy, repeat within resource bounds and label inconclusive. Record missing target workload evidence as blocked. Compare baseline vs candidate on the same source runtime to isolate code/dependency changes; compare candidate across runtimes separately to study runtime changes.

Complexity: for n bounded integers, validation and sum each traverse the list, giving O(n) time and O(1) auxiliary space aside from bounded integer objects; the caller already owns O(n) input. Input bytes b are capped; parsing generally allocates O(b)-scale storage for this simple bounded schema, with implementation and nesting caveats. Warning machinery and filter configuration have extra costs. A faster candidate cannot be accepted if it drops validation, changes output or hides warnings. Do not impose optimization or native dependencies merely to change a microbenchmark result. Report resource usage qualitatively and measure peaks only if relevant using prior Module 21 skills.

## 13. Milestone 8 — failure investigation, review and rollback

### 13.1 Regression challenge (independent and no AI)

Make disposable copies of the candidate source, keeping original tests, wheels and accepted venv intact. Change exactly one behavior per trial. At minimum test three faults: incorrect aggregation or boundary, missing/misattributed warning, and incompatible syntax in common source. Additional recommended drills: `Z` replaced with `+00:00Z`, CLI calls deprecated wrapper, Boolean values accepted, incompatible dependency pin or malformed wheel hash. Run the appropriate test/compile/resolve gate against that *mutated specimen* (ensure the mutated source or a newly built trial wheel actually loads; record import origin), expect the specific failure, explain why it matters, then discard the copy and rerun the original installed candidate. Do not mutate approved wheels or edit tests to make a mutant pass. A failing test because the mutant cannot be imported is not proof of the intended behavioral assertion; inspect the diagnostic. Keep logs of both failing and restored runs. Ask a peer to introduce one unseen defect if available; solve without AI and add an independent regression test.

| Symptom | Likely layer | First diagnostic | Avoid |
|---|---|---|---|
| SyntaxError before import | Grammar/compiler | Actual interpreter `-VV`, compile exact file and inspect syntax | Guarding unsupported syntax with `if` inside same file |
| No matching distribution / conflict | Metadata, wheel tags, resolver | Inspect candidate artifacts, version pins, `Requires-Python`, tag intersection | `--ignore-requires-python`, `--no-deps` or public unknown downloads |
| ImportError after installation | Runtime or dependency API | Import origin, installed metadata, narrow smoke test | Swallow every ImportError or monkeypatch vendor |
| Legacy warning absent | Filter/caller or missing wrapper | Scoped `always` capture and exact warning test | Ignoring all warnings or treating silent default as proof |
| Legacy warning points inside library | Attribution | Compare captured filename/line to call site | Hardcoding path or weakening assertion |
| CLI output differs | Data/encoding/timezone/line ending | Compare expected logical text, bytes where contract requires, UTC endpoints | Changing fixture to fit new output |
| Benchmark slower | Workload or environment | Compare same workload, repeat, inspect versions and raw timings | Dropping validation or claiming speedup from noisy measurements |
| Tests pass too quickly or count zero | Test discovery or skipped suite | Compare collected test IDs/counts with frozen plan | Counting zero tests or skipped required paths as pass |

### 13.2 Release and documentation preparation

Write `CHANGELOG.md`: describe new `total`, old signature retained, intentional warning and filter interaction, removal of internal deprecated UTC usage, dependency upgrade, exact supported intent vs verified patches, unchanged schema, unresolved rows, and migration instructions for old consumers. Example consumer change is replacing the function name while keeping values and keyword arguments; the old call remains until an approved removal decision. Propose retaining the old interface for at least the next planned release cycle and reviewing it after 90 days; do not promise removal on a particular date without consumer inventory/approval. This interval is a project policy proposal, not Python's policy. The README in the separate practice workspace must include clean setup, run/test commands, architecture, data contract, actual verified matrix, warning policy, security constraints and recovery steps. This is not the upcoming curriculum `Projects/README.md`.

Define a release checklist: immutable baseline/candidate artifacts and reviewed locks; full required rows on actual interpreters; no unresolved unexpected warnings or correctness/security failures; all tests and negative controls; reproducible install/import; performance investigation disposition; review and rollback evidence. If any required check fails or is blocked, outcome is HOLD. A local specimen may be used to learn but is not production-approved. In a real rollout use a staging environment and a bounded canary with business-approved error, latency and data-quality limits, then promote only after observation; no real deployment here.

### 13.3 Rehearse rollback using actual baseline artifacts

Do not uninstall individual candidate packages into the accepted environment or try to reuse a venv across interpreter minors. Use a fresh baseline runtime environment and archived exact artifacts/lock, not freshly rebuilt lookalikes. Verify the same hashes and original test revision before replay:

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

Confirm original versions 0.1.0/1.0.0, old behavior and original UTC warning, same logical JSON, and no unexpected errors. Re-run the accepted candidate gate after the rehearsal to confirm the candidate artifact and tests remain intact. Repeat rollback on each promised platform when available; preserve old runtime provisioning instructions as well as wheels. This read-only fixture needs no schema reverse migration or database restore; in a stateful product document backward-readable data formats, backup restore tests, idempotency, irreversible operations and recovery-time objectives before release. The rollback target must still be acceptable under security/support policy; rolling back does not justify permanently deploying an unsupported version.

### 13.4 Independent review and AI-assisted coding controls

Conduct a review against the original contract and baseline diff. Reviewer checks: exact public signature and error order; no duplicated validation; intentional warnings scoped; modern CLI path; UTC/encoding/schema; dependency pin and artifact hashes; no unsupported syntax in shared package; test oracles unchanged; real runner identity and test counts; no broad catches or unbounded inputs; recovery instructions and unresolved evidence. Record author/reviewer, date, finding, severity, correction, rerun and residual risk. If no independent reviewer is available, mark peer review pending; a self-review is useful but not the same as independent verification.

Complete initial contract/test design, candidate implementation and one debugging drill without AI. If using AI afterward for review, record what it suggested and which changes you accepted/rejected. Never give secrets, production code, private data or full environment dumps to a tool. Read every line, verify against official docs and actual tests; inspect diffs for weakened assertions, test removal, fake mocks, hidden skips, fabricated outputs, inappropriate dependency suggestions or silent broad suppression. Add at least two independently designed holdout tests and run them without AI. Defend and modify code without AI, including a change from legacy to modern consumer call and one diagnostic of a failure. Keep the private test expectations independent of the implementation. No untrusted code execution or public publishing is necessary.

## 14. Required deliverables and acceptance gate

Submit the workspace as a local Git repository or approved archive of source, tests, fixtures, metadata, documentation and sanitized evidence. Exclude venvs, build caches, secrets, external data and unrelated files. Keep immutable wheels and lock in a controlled artifact bundle with digest manifest; do not send a system-wide package inventory. Include baseline commit/revision, candidate revision, shared test digest, old/new metadata and dependency inventories, release/hold decision, and a recovery transcript. The original curriculum directory is unchanged; this is your independent implementation.

### 14.1 Eight roadmap acceptance checks (mandatory)

All eight IDs below are preserved from the project roadmap. Each criterion is binary with evidence status (pass/fail/blocked/unverified). Passing a subset is learning progress, not project completion.

| ID | Observable condition | Required evidence |
|---|---|---|
| M24-A1 | Actual 3.13 baseline on required platforms established before candidate implementation; original outputs, environment, dependencies and known warning recorded | Immutable baseline revision, locks/wheel hashes, original contract-test digest, baseline logs and inventory |
| M24-A2 | Old and replacement APIs produce agreed normal/empty/negative/boundary results, exact errors and unchanged input; both source and actual target qualified | Unchanged shared tests plus candidate-only independent modern API tests in all required rows |
| M24-A3 | Intentional deprecation has exact category/message/count/actionable caller and strict policy behavior; unexpected warnings not suppressed; deprecated UTC path removed from candidate | Scoped warning tests, strict CLI and test logs, review diff and old/new warning inventory |
| M24-A4 | Common source and required tests compile on advertised runtimes, optional syntax isolated from package and collection | Actual per-row `compileall` logs, wheel contents and controlled 3.13 syntax-negative experiment; AST heuristic labeled separately |
| M24-A5 | Pinned application and upgraded dependency resolve/install cleanly; actual metadata, wheel tags, imports, `pip check` and artifact hashes recorded; incompatible version/hash rejected | Per-row install/resolution and smoke logs, library matrix, approved artifacts/locks, negative controls; native dependency absence and optional tag assessment |
| M24-A6 | CLI logical stdout/stderr, exit codes, explicit UTF-8, malformed/duplicate JSON and size/epoch boundaries agree on required platforms | Actual subprocess tests and fixture logs on source/target; non-ASCII local path test; no hidden skips |
| M24-A7 | No unknown row declared verified; release/hold decision follows matrix, performance review and recovery plan | Actual runtime/library matrix, ADR, documentation, timing samples/disposition, artifact-based rollback replay |
| M24-A8 | Independent no-AI defence: migrate a deprecated consumer call, explain parse versus runtime difference, reproduce and fix one failing test, explain support decisions | Review record, unseen/held-out tests, before/after failure logs, written or oral defence |

Mandatory gates also require zero unresolved critical correctness/security findings, no hidden skips or weakened tests, correct source/target identities and retained source compatibility. Actual approval of the curriculum's shared standards remains separate from these proposed project criteria. If a required interpreter or reviewer is unavailable, keep that criterion blocked; a high score cannot compensate for it. Do not count author demonstration or source documentation as your own execution.

### 14.2 Practical evidence checklist

| Deliverable | Required content |
|---|---|
| Baseline and candidate source | Reviewed diffs, explicit local dependency versions, build configuration, Git revisions, immutable baseline |
| Test plan and code | Shared characterization suite, separate audit/migration tests, independent holdouts, real CLI tests, negative controls |
| Artifact bundle | All four approved local wheels, baseline/candidate hash-pinned requirements, provenance and metadata manifest |
| `compatibility.md` | Required/evaluation/excluded runtime rows, actual per-gate results, library metadata and tag analysis, unresolved cells |
| `migration-adr.md` | Choice of target, alternatives, risk, compatibility contract, deprecation interval, performance criteria, decision and next review |
| `README.md` and `CHANGELOG.md` | Setup, usage, architecture, migration steps, warning change, supported vs tested policy, recovery instructions |
| Evidence directory | Command/status logs, hashes, raw benchmark data, warning audit, mutation failures, restored tests, rollback and CI or blocked status |
| `review.md` | Independent reviewer findings or pending status, AI use record, remediation and oral/written defence |

Save evidence before deleting owned scratch environments. Do not delete baseline artifacts, original test revision or failure logs merely to make a report look clean.

## 15. Assessment and independent defence

Answer these questions without reading your implementation or using AI first, then cite actual evidence where relevant. Your explanations should be concise but technically specific. These questions are project-specific, not the forthcoming module practice-question file.

1. Which documented support phase applies to your baseline and target? Why is 3.14 selected even though 3.15 exists?
2. Explain why v1's pure wheel tag does not permit installation on 3.14 under its metadata. What changes in v2's public API and dependency constraint?
3. Which facts are established by a successful `pip check`, import smoke test, `compileall`, and full behavioral suite? Which facts are not established by each?
4. Draw the baseline and migrated call paths. Explain why the wrapper warns before validation and why a consumer using warnings as errors sees a different outcome.
5. Explain why an aware UTC conversion must still preserve the `Z` serialization contract. Name two independent oracles and one platform-specific risk.
6. Why does an unsupported t-string literal fail even inside a false version guard? What exactly did your real 3.13 experiment establish?
7. Identify actual interpreter/build/OS/dependency/hash for one verified row and one blocked row. Calculate required candidate coverage and explain the release decision.
8. Show one independently created mutation/held-out test, the failing result, the fix and the restored test evidence. Why does a high test count alone not prove correctness?
9. Separate code/dependency and interpreter performance comparisons. Interpret your timing distribution, thresholds and limitations.
10. Explain how the archived baseline wheel set and lock enable recovery and which conditions would make rollback unsafe in a real stateful service.

### 15.1 Proposed project mastery rubric (not a substitute for gates)

Score each dimension 0 (no evidence), 1 (reproduces guided step), 2 (independent implementation and correct explanation), 3 (also verifies edge cases, diagnoses failures and justifies trade-offs). The roadmap proposes at least 15/18 with no dimension below 2 and no critical unresolved issue; adapt its cross-category dimensions to this specific project rather than requiring metaclasses or bytecode analysis that belong later. Apply actual approved stage governance if available.

| Dimension | Evidence for score 3 |
|---|---|
| Language and version reasoning | Predict and demonstrate real syntax/API differences, justify 3.14 selection and optional feature isolation |
| Maintainable design and contracts | Independent narrow wrapper, one shared implementation, preserved signature and data/exception contracts |
| Security and correctness | Bounded local input, reviewed artifact source, hash/conflict negative controls, independent edge cases |
| Runtime and dependency comprehension | Accurate actual matrix, metadata/tag/API distinctions and dependency upgrade explanation |
| Tool use and lifecycle | Clean installs, strict test gates, CI design, bounded benchmarks, rollback replay |
| Evidence and independent defence | Honest blocked rows, reproducible logs, no-AI modification/debugging, review and clear release/hold decision |

A passing rubric does not override a mandatory blocked or failed row. Record conceptual mastery and local practical progress separately from full migration acceptance. Do not certify production readiness or claim that optional interpreter/native features were tested when they were not.

## 16. Curriculum handoff

This project integrates Module 24.01–06 and prepares later stage-level work in reusable validation libraries, metric/data transformation pipelines, plugin task runners and the production Python application. Transfer the ADR, metadata and artifact reproducibility discipline into Module 22 packaging/release work and Module 20 CI. Module 26 later owns introspection, dynamic APIs and registries; Module 27 owns CPython internals, bytecode, allocation and monitoring. Do not add those mechanisms to this small project unless required by a later assignment. Stage 2 DSA owns formal algorithms and complexity depth; compatibility awareness supports reproducible workloads but is not a substitute for algorithm correctness.

Next curriculum file: `Projects/README.md` (08/44, 08/11); it will serve as project navigation and setup documentation. Afterward the module README, completion gate and practice questions remain scheduled. Read the practice questions and perform independent mastery checks before declaring the module complete. Your current project status is pending until you produce and review the evidence. Keep the original curriculum names and paths; no additional curriculum files are introduced by the practice workspace.
