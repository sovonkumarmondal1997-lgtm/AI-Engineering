# 06 — Migration with Deprecation Tests and Backward Compatibility

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C07-Advanced Python Language and Runtime Engineering  
**Module:** 24-Modern-Python-Language-Features-and-Version-Compatibility  
**Subcategory:** SC03-Migration-and-Backward-Compatibility-Testing  
**Lesson:** 24.06 | Core

## 1. Purpose, prerequisites and learning contract

Imagine that an inference service runs correctly on Python 3.13. Its team wants to move to Python 3.14 without breaking existing callers, losing evaluation records or introducing an unanticipated dependency change. An engineer upgrades the interpreter, runs one example, sees a correct answer and declares the migration complete. What is missing? The example did not check the other inputs, the previous interpreter, serialized data, dependency versions, platform-specific wheels, deprecations, performance or recovery. A migration changes a system, not just a number in a configuration file.

This lesson turns the first five Module 24 lessons into a practical engineering process: establish the old behavior, identify change risks, make limited changes, verify the old and new configurations, record evidence, and decide whether the release can be promoted or must remain blocked. A successful migration preserves the agreed contract, except for explicitly authorized and documented changes. This is the final numbered lesson, not the module project itself. The project will expand the lesson's small fixture into a packaged, independently qualified migration deliverable.

### 1.1 Learning outcomes

By the end, independently demonstrate that you can:

- Inventory an application, its runtime, dependency graph, interfaces, data contracts and deployment constraints before changing anything.
- Select a source release, target release, supported minimum and evaluation releases with a documented rationale.
- Investigate language changes, deprecated APIs, changed defaults and removed APIs using release-specific documentation and controlled experiments.
- Establish characterization tests before modifying code; distinguish observed legacy behavior from behavior the application actually promises.
- Preserve public call signatures, results, errors, input mutation policy, CLI behavior and serialized data, or formally approve a contract change.
- Design a narrow compatibility wrapper, issue a useful deprecation warning and prove its behavior using automated warning and regression tests.
- Plan dependency upgrades and verify metadata, artifacts, installation, imports and behavior separately.
- Use actual Python interpreters, isolated environments, version-specific tests, tox/Nox and CI to gather a reproducible matrix of evidence.
- Measure bounded performance regressions, distinguish missing evidence from passing evidence, and establish release and rollback conditions.
- Explain a migration failure, correct it without AI, and provide a defensible migration ADR and release decision.

### 1.2 Entry diagnostic

| Curriculum owner | Required capability | No-AI diagnostic |
|---|---|---|
| Modules 02, 04, 06 | Types, functions, exceptions, validation | Write a function accepting a bounded list of integers; reject bool and invalid inputs without mutating the list. |
| Modules 07, 15 | UTF-8, JSON, bytes and safe file access | Decode a small byte fixture explicitly and distinguish malformed encoding from malformed JSON. |
| Modules 08, 22 | Environments, metadata, packaging | Identify the interpreter used by `python -m pip`; explain what `Requires-Python` actually constrains. |
| Modules 09, 20, 23 | Test design, characterization, CI, review | Reproduce a bug with a failing test before changing implementation. |
| Module 16 | Public API contracts, compatibility policy, ADR | Distinguish an API change from an internal refactor. |
| Module 21 | Benchmarking and profiling | Explain why a single wall-clock run is insufficient for a performance claim. |
| 24.01–02 | Modern strings and warning behavior | Capture a deprecation warning and explain why it may be invisible by default. |
| 24.03–05 | Release policy, syntax checks, dependency matrices | Explain why one passing interpreter row cannot establish another row. |

Remediate failed diagnostics in the owning lessons. The earlier material remains the authority for basic Python, packaging, warning filtering and profiling. This file uses those capabilities rather than reteaching them. No actual completion of those modules is assumed merely because lesson documents exist.

### 1.3 Study sequence and safety boundaries

Plan 4–6 hours for reading, the guided lab and initial independent work (an instructional estimate, excluding environment acquisition). Read sections 2–8 before the lab. Predict output and failure cases before execution. Run the baseline before creating the candidate. Compare the same tests and fixtures. Then complete at least two independent exercises without AI, and produce the acceptance evidence in section 15.

Use only a trusted local CPython installation, preferably a maintained patch in the 3.13 or 3.14 series, a disposable directory and synthetic fixtures. The main lab needs the standard library and pip bundled with a venv; pytest, tox and Nox are optional extensions to be run in separately provisioned, vetted tool environments. No network service, GPU, paid API, production data or obsolete interpreter is required. Windows users can substitute PowerShell commands and `Scripts\python.exe` for POSIX venv paths. Each interpreter must really exist before running its commands. Never change the OS Python, use administrator access, fetch unknown wheels, replay private production requests, or dump all environment variables. Use a maximum of 4096 input bytes, 100 metric integers per record, short test runs (stop after 30 seconds), benchmark runs under 30 seconds, and about 150 MB of scratch space for environments and logs. Stop any unexpected network or package-build activity; inspect and resolve the cause. Cleanup means removing only your own scratch artifacts after retaining sanitized evidence. Do not run experimental syntax in a common source file.

## 2. Migration vocabulary and engineering model

### 2.1 Distinctions

| Term | Meaning and example |
|---|---|
| Runtime upgrade | Changing interpreter or build, e.g. CPython 3.13 to 3.14. |
| Dependency upgrade | Changing a selected distribution release, artifact or dependency graph. |
| Migration | Controlled transition of an application and its execution/data environment to a defined target. It includes tests, documentation and recovery. |
| Backward compatibility | A consumer using an old supported contract can continue to use the new implementation under the promised configurations. |
| Forward compatibility | An older component can tolerate selected newer inputs or outputs, if that ability is explicitly designed; it is not automatic. |
| Characterization test | Records what existing software does for specified fixtures, including surprising behavior. It is an observation, not automatic approval of that behavior. |
| Regression test | Protects intended behavior against unintended future changes, often derived from a reviewed characterization or a reproduced defect. |
| Oracle | Independent evidence of the expected result: a specification, reviewed fixture or manually calculated answer. |
| Compatibility shim | A temporary adapter preserving an old interface while delegating to a replacement implementation. |
| Deprecation | A transition signal indicating an interface should no longer be adopted and may be removed under a stated policy. |
| Rollback | Restore a previously verified release and compatible data/environment state; not simply undo one code commit. |
| Roll-forward | Deploy a corrective newer change when rollback is unsafe or cannot restore consistency. |

A migration can retain backward compatibility for an old API while intentionally ending support for an old interpreter; these are separate policy choices. Conversely, supporting both interpreters says nothing about whether old API names or file formats remain compatible. Always name the contract, consumers and environment.

### 2.2 The migration feedback loop

```text
Existing product and consumer contract
        |
        v
Inventory + policy + immutable baseline (source/artifacts/fixtures)
        |
        v
Release-note / dependency / warning investigation -> risk register
        |
        v
Characterize -> approve expected behavior -> write regression oracle
        |
        v
Small candidate change -> source runtime regression tests
        |                           |
        |                           +-- failure -> diagnose, revise, rerun
        v
Target runtime and dependency installation -> compile -> import -> tests
        |
        v
Data compatibility + representative workload + security review
        |
        v
Evidence matrix -> release decision -> staged rollout -> observe
        |                                                  |
        +-- blocked/failed: do not promote                  +-- abort / recover
```

A green result must identify the exact code revision, test revision, runtime, build, platform and dependencies. If an engineer changes the code or lockfile after testing, the old result no longer qualifies the new artifact. Treat the migration as a sequence of falsifiable hypotheses: e.g., "the new UTC conversion produces the same UTC label for all supported timestamps". Test the boundary values, not just a convenient middle example.

### 2.3 Four interacting variables

Let `C0` be existing code, `C1` candidate code, `R0` old runtime, `R1` new runtime, and `D0` and `D1` old and new dependency selections. The product is not just `C1`.

| Experiment | Code | Runtime | Dependencies | What it isolates |
|---|---|---|---|---|
| B | C0 | R0 | D0 | baseline |
| A | C1 | R0 | D0 | code change, while source runtime remains supported |
| T0 | C0 | R1 | D0 | runtime difference, when D0 can be installed there |
| T1 | C1 | R1 | D0 | candidate under target runtime |
| U0 | C1 | R0 | D1 | dependency change on retained source runtime, where feasible |
| U1 | C1 | R1 | D1 | full candidate target |

Not every combination is feasible: a wheel for D0 may be unavailable for R1, for example. Mark T0/T1 blocked by the artifact constraint, document the limitation in causal attribution, and test the justified combined upgrade rather than forcing incompatible wheels. When both runtime and dependency change together, a failing test alone cannot identify which caused the regression. Keep separate commits/locks when possible, then bisect or use controlled combinations. These are experiment configurations, not a requirement to deploy all six.

## 3. Inventory and define the supported-version policy

### 3.1 Inventory before making changes

Create a manifest with these fields. A broad inventory is a discovery tool; the final support matrix includes only relevant, promised configurations.

| Inventory area | Questions to answer | Evidence to save |
|---|---|---|
| Source/revision | Which Git commit, build recipe, entry points and public interfaces? Is the working tree clean? | commit, diff, source hashes, release artifact identifier |
| Runtime | Implementation, full version, release level, GIL/build, executable, OS, architecture, system libraries? | version output, selected capability probes and platform fields |
| Dependencies | Direct and transitive, build-time, runtime, dev/test, optional extras? | metadata, lockfile, installed versions, artifact hashes, `pip check` |
| Interfaces | API signatures, positional/keyword forms, exception types, CLI flags, exit codes, logging/warning expectations? | contract and callers; sanitized fixtures |
| Data | Encoding, schema/version, persisted formats, round-trip, old/new reader and writer pairs? | fixture bytes/hash, golden output, recovery plan |
| Operational | Startup latency, throughput, memory, timeouts, retry, resource use, rollback constraints? | baseline workload and thresholds |
| Security | Unsupported release, vulnerable dependency, secret-handling, provenance, exposure? | advisories and approved policy; never raw credentials |
| Consumers | Which services, notebooks, scheduled jobs and SDK users depend on which interface and runtime? | owner/contact role and support obligations |

A package version does not identify a binary wheel; capture the artifact separately. A dependency snapshot produced from an already contaminated environment is not necessarily a good reproducible lock. Do not paste `pip freeze` output from a real machine without checking for private paths or credential-bearing URLs. Record only approved metadata.

### 3.2 Controlled inventory specimen

Save this as `inventory.py` in your scratch root. It reports a deliberately limited set of diagnostic fields. It does not scan files, credentials or unrelated environment variables. Installed distributions are explicitly selected; extend the allowlist for your project.

<!-- file: inventory.py -->
```python
import json
import platform
import struct
import sys
import sysconfig
from importlib.metadata import PackageNotFoundError, version


def selected_version(name):
    try:
        return version(name)
    except PackageNotFoundError:
        return None


def main():
    gil_probe = getattr(sys, "_is_gil_enabled", None)
    report = {
        "implementation": sys.implementation.name,
        "python": platform.python_version(),
        "releaselevel": sys.version_info.releaselevel,
        "os": platform.system(),
        "architecture": platform.machine(),
        "pointer_bits": struct.calcsize("P") * 8,
        "free_threaded_build_indicator": sysconfig.get_config_var("Py_GIL_DISABLED"),
        "gil_enabled": gil_probe() if callable(gil_probe) else None,
        "utf8_mode": sys.flags.utf8_mode,
        "dependencies": {name: selected_version(name)
                         for name in ("pip", "pytest", "packaging")},
    }
    print(json.dumps(report, sort_keys=True))


if __name__ == "__main__":
    main()
```

`None` means a selected distribution is not installed or a build field is unavailable; it is not proof of incompatibility. The probe for GIL state is CPython-specific where supported. Record the executable path locally with `python -c "import sys; print(sys.executable)"`; redact personal path segments before sharing. In an owned Git checkout, record `git status --short`, `git rev-parse HEAD` and `git diff --stat` before and after changes. No Git command is required for an extracted lesson scratch directory; file hashes can identify the specimens.

### 3.3 Decide the support policy

The Python Developer's Guide provides upstream lifecycle status. Your application must additionally account for its users, dependencies, operating systems and security obligations. Use lesson 24.03's dated table, then refresh it when planning a real migration. Do not infer that upstream-maintained Python 3.14 automatically supports all packages in your project.

Proposed policy for this lesson (not a real product approval):

- Source: conventional CPython 3.13, maintained patch in production; local experiments may use the available patch and record that limitation.
- Target: conventional CPython 3.14; retain 3.13 support during the transition. Common source uses 3.13 grammar and public APIs available in both series.
- CPython 3.15: separate evaluation lane; do not promote it automatically just because it is newer.
- Required platform proposal: Linux x86-64 and Windows x86-64 for the supported minor series; free-threaded, other architectures and other implementations are outside the fixture's proposed contract pending demand and evidence.
- Production requirement: use a security-maintained patch and reproducible dependency artifacts. Version constraints are not runtime evidence.
- Proposed consumer deprecation window: retain `legacy_total` through two minor application releases after the introduction of `total`, at least 90 days, then review usage and migration evidence before any removal. This is an educational policy, not Python's own PEP 387 rule or an automatic removal date.

For the full module project, document exact source and target patches, installation evidence and support rows. Do not count the local learning run as production eligibility. A release restriction can be intentional, e.g. `requires-python = ">=3.13,<3.15"` for an illustrative package during evaluation. Such metadata constrains installers; it cannot encode all required platforms or certify behavioral compatibility. Do not bypass it merely to force an installation. Use the documented range appropriate to your consumers and revisit it at a scheduled review.

## 4. Investigate changes before touching code

### 4.1 Release notes and API investigation workflow

1. Read the target's **What's New**, porting guidance, deprecated and removed sections, plus relevant patch-release notes. If skipping several minor releases, read each intervening release.
2. Identify actual use in first-party source, tests, scripts, dependency metadata, generated configuration and supported consumer paths. Search for names and suspect patterns, then inspect results manually: aliases, dynamic calls and transitive code may evade textual search.
3. Read the version-specific API reference and accepted PEP when appropriate. A PEP's proposal history is not proof that a feature is present in your installed build; verify the released documentation and actual runtime.
4. Classify each finding as parser incompatibility, removal, deprecation, changed default, semantic change, dependency/ABI problem, security problem or performance risk.
5. Reproduce the smallest safe case with predetermined code and inputs. Save the before output, warning or error and runtime identity. Confirm the proposed replacement preserves the intended contract.
6. Assign an owner, risk and action. Record exceptions with an expiry. A grep hit is a candidate, not proof; absence of hits is not proof of safety.

Example change register for a 3.13 → 3.14 transition and 3.15 evaluation:

| Finding | Release/context | Risk and required action |
|---|---|---|
| `datetime.utcfromtimestamp()` | deprecated since 3.12, still documented in 3.13/3.14 | replace with aware UTC conversion; preserve existing UTC text label or explicitly change contract |
| t-string syntax | introduced in 3.14 (PEP 750) | keep out of required 3.13 source; isolate optional demonstration as in 24.04 |
| Runtime annotation behavior | changed in 3.14 (PEPs 649 and 749) | if framework inspects annotations, test that framework with its supported version; do not assume old private internals |
| Exiting `finally` with return/break/continue | CPython 3.14 emits a compile-time `SyntaxWarning` for exits covered by PEP 765 | inspect cleanup paths; use actual compiler with warning escalation; do not mechanically rewrite without preserving behavior |
| `imghdr` | removed in 3.13 after deprecation | relevant to an older-source migration; do not restore removed module by shadowing stdlib or downloading an unvetted replacement |
| UTF-8 mode default | changes in 3.15 (PEP 686), configurable | inspect legacy locale-dependent text fixtures; make encoding explicit, not a guessed conversion |

These are selected examples, not a complete release change inventory. Use the actual application inventory to decide applicability. A warning-free runtime run cannot catch an unexecuted branch or a compile-time warning emitted during an earlier compilation.

### 4.2 Real deprecated API specimen

The old API returns a naive datetime representing UTC. A naive datetime does not carry timezone information; treating it as local time elsewhere can shift an instant. The replacement below produces an aware UTC datetime. Directly exposing that new object to consumers would change the interface. The fixture's public contract is a UTC *string* with a trailing `Z`, not a datetime object, so convert deliberately at the output boundary.

<!-- file: datetime_probe.py -->
```python
from datetime import UTC, datetime
import warnings

with warnings.catch_warnings(record=True) as seen:
    warnings.simplefilter("always", DeprecationWarning)
    old = datetime.utcfromtimestamp(0)

new = datetime.fromtimestamp(0, UTC)
assert old.tzinfo is None
assert new.tzinfo is UTC
assert old == new.replace(tzinfo=None)
assert len(seen) == 1
assert seen[0].category is DeprecationWarning
assert "utcfromtimestamp" in str(seen[0].message)
print(old.isoformat(timespec="seconds") + "Z")
print(new.replace(tzinfo=None).isoformat(timespec="seconds") + "Z")
print(seen[0].category.__name__)
```

Expected on the intended 3.13 baseline: two lines `1970-01-01T00:00:00Z` and one line `DeprecationWarning`. This is a controlled specimen of the old API, not a recommendation to keep calling it. Run it only on a version that still provides the method. If removed in a future version, record that as a removal, not a failed new implementation. `fromtimestamp` may depend on platform time conversion; test the promised range on actual target platforms. A timezone-aware value is preferable internally; dropping the timezone here is only for preserving a fixed UTC string representation.

### 4.3 Warning-based investigation

Run the unmodified baseline with explicit warning visibility. For known local source use:

```bash
python -W always::DeprecationWarning -m unittest discover -s tests -v
python -W error::SyntaxWarning -m compileall -f -q .
```

The second command is for a small directory containing only the intended source; `-f` forces recompilation so old bytecode does not bypass the check. Do not point it at your entire computer or venv. For the real lab use explicit file paths in section 9. Separate warnings emitted by your own code, dependencies, test tools and the interpreter. Store category, message (redacted if needed), source/call location, reproducer, owner, and expected removal or review date. In a library, `stacklevel` may point to a consumer file rather than the library itself: investigate the call chain rather than assigning ownership from filename alone.

| Warning disposition | Appropriate action |
|---|---|
| Own deprecated API, still needed by consumers | retain behavior, guide callers to replacement, test the warning |
| Own use of deprecated dependency API | migrate usage and add a regression test |
| Third-party warning | identify exact dependency and version; test an approved upgrade; track an upstream issue if needed |
| Unclear warning | reproduce narrowly in a clean environment and inspect call sites |
| Intentionally exercised legacy path | capture expected category/message/location in a focused test |
| Temporary exception | narrow category/message/module/location as applicable; reason, owner, expiry and test coverage |

Do not blanket-ignore deprecations or delete warning-emitting tests. The goal is to surface actionable warnings, not to make stderr empty by hiding them. For `SyntaxWarning` use actual compilation with the target interpreter. Test warnings-as-errors after triage, capturing only intentional legacy warnings. PEP 387 governs Python's own compatibility process, not your company's API contract; PEP 702 provides a static deprecation mechanism but does not replace runtime tests or release communication.

## 5. Characterization, regression and public contracts

### 5.1 Baseline is an agreement, not a blind snapshot

Suppose `legacy_total([2, -3])` returns `-1`. That output may be intentionally correct. Suppose `legacy_total([True])` returns `1` in another application, even though its public contract states Boolean values are invalid. A characterization test records what happened; it must not silently elevate a bug or security weakness into an immutable requirement. Discuss the discrepancy, decide the intended behavior, document and authorize a change if needed. Retain before evidence. A regression oracle should express the agreed contract independently of the implementation under test.

A reliable baseline includes at least these case families:

| Case | Example | What to verify |
|---|---|---|
| Normal | `[2, -3, 6]` | total 5, type int, input unchanged |
| Empty | `[]` | identity value 0, not `None` |
| Lower/upper values | `[-1000000, 1000000]` | accepted boundaries |
| Length boundary | 100 items, 101 items | accept/reject according to contract |
| Invalid type | tuple, bool, float, nested list | documented error, no mutation |
| Public call convention | `legacy_total(values=[1])` | keyword and positional compatibility |
| Data/CLI | same fixture and invalid bytes | expected text, schema, exit code and no partial stdout on error |
| Warning | legacy call and modern call | intentional warning only on old path; location actionable |
| Regression reproducer | invalid epoch, duplicate JSON key | fail reliably and safely |

Do not compute expected output by calling the same implementation twice. For example, a test `assert legacy_total(x) == total(x)` would pass if both use the same broken summation. Add explicit independent expected numbers, and verify old and new API separately against them. Use parity tests as additional evidence, not the sole oracle.

### 5.2 What is a public API contract?

A function's contract includes its import path, name, signature, positional/keyword calling conventions, accepted types/ranges, outputs, exception types and significant side effects. For a class, add documented subclass behavior. For a CLI, include arguments, stdout/stderr, exit codes, file effects and encoding. For a service, include request/response schema, authorization, retries, timeouts and error semantics. Type annotations inform tools but are not validation by themselves.

Backward-compatible changes are not simply "add parameters at the end"; adding a keyword can collide with existing `**kwargs` conventions, changing defaults can affect callers, and changing a return type may break unpacking or serialization. Increasing validation strictness can be a breaking change even if it fixes a bug. Decide and document rather than making unrelated changes during an interpreter upgrade.

### 5.3 Regression-first practical order

- Freeze baseline tests/fixtures by commit or digest, not by assumptions. Run the existing suite on the source runtime and retain logs including failures and known warnings.
- Review characterization results with the contract owner. If old behavior conflicts with intended behavior, record the approved correction before writing a new oracle.
- Add tests that would fail for the risky change, then implement the narrow correction. Keep old tests and independent fixtures intact.
- Re-run both the source and target after each meaningful change. A skip means the test did not exercise the intended condition. An expected failure is not a pass of the underlying behavior.
- Keep a separate new feature/deprecation suite. A test requiring a new API is expected not to exist or pass before the new API is implemented; do not mislabel that as a baseline regression.

## 6. Compatibility wrappers and data-format migration

### 6.1 Narrow adapter design

A compatibility wrapper should preserve the old signature, validate according to the same rules, call a single implementation, and emit one useful warning per invocation when filters allow it. The public warning policy is itself a new observable behavior: in an application that escalates deprecations to exceptions, callers of the old path must migrate or deliberately capture the expected warning during tests. State that upfront; do not claim warning behavior is unchanged.

```text
old caller -> legacy_total(values) -> explicit deprecation warning
                                             |
                                             v
new caller -----------------------------> total(values)
                                             |
                                             v
                                validation -> deterministic result
```

Use a wrapper rather than `legacy_total = total` when a warning and caller-specific guidance are required. Do not make the new implementation call the deprecated wrapper. Do not keep two separate copies of validation and arithmetic that will drift. If an old call required a different default, adapt it explicitly; do not silently change it to a new default. The wrapper has dispatch/warning overhead; do not promise identical performance, but measure if it matters. Retire the wrapper only after the announced interval, verified consumer migration and approved removal. A new public function name alone does not require a Python-version branch. When the replacement works on both source and target, use one compatible implementation rather than two conditional implementations.

### 6.2 Preserve stored data and wire formats

An interpreter upgrade can change behavior even with no deliberate file-format change. Text encoding, datetime interpretation, float rendering, ordering, serializer defaults, native model artifacts and package versions can matter. Establish the format contract first.

| Format concern | Engineering response |
|---|---|
| UTF-8 text | decode strictly with an explicit encoding; preserve legacy fixtures and reject malformed input |
| JSON schema | document required keys, allowed types, null/absence semantics and duplicate-key policy; validate after parsing |
| Output bytes vs logical values | compare bytes only if exact bytes are promised; account for newline/encoding; compare parsed structures when that is the contract |
| Timestamps | preserve time zone and units, never reinterpret naive UTC as local time |
| Numbers | define rounding, integer bounds, NaN/infinity policy and tolerance if needed; test edge values |
| Binary data | verify format version, endianness and reader/writer compatibility; distinguish portable data from interpreter-specific artifacts |
| Pickle/model artifacts | never load untrusted serialized executable objects; qualify trusted artifacts with exact library/runtime versions and documented model format support |

Test both reading old data with a new reader and reading new data with an old reader if rollback depends on it. This four-way table is a useful design tool:

| Writer | Reader | Required meaning |
|---|---|---|
| old | old | baseline |
| old | new | backward data compatibility |
| new | new | target behavior |
| new | old | rollback/forward compatibility if required |

Not every format promises the last case. Use an additive schema or explicit version envelope when consumers can handle it, and validate unknown/missing fields. An old reader that silently ignores a new security-critical field may be unsafe even if parsing succeeds. If data migration is destructive, rollback may require a verified snapshot, replay, dual-write reconciliation or roll-forward. Do not deploy irreversible format changes on the assumption that a previous code artifact will read the new data.

In the lab, the output schema is intentionally unchanged; old and new outputs should match exact logical text including key order and separators. Tests compare normalized line endings through subprocess text mode; they do not prove exact physical line-ending bytes on Windows. Input is bytes with an explicit UTF-8 decoder, rather than ambient locale. The fixture bounds JSON bytes and validates known data, but it is not a hardened untrusted production parser. Real systems may need streaming parsers, input-size and nesting limits, timeouts and additional schema/security controls.

## 7. Dependency upgrades and compatibility decisions

Changing Python can cause the resolver to select new packages without changing a direct requirement. Conditional markers can activate different dependencies; a wheel tag can become unusable; a native extension may require a new ABI-compatible build. Inspect both the old and new graph. Use lesson 24.05's package metadata, wheel and evidence methods rather than repeating a full packaging lab here.

### 7.1 Worked dependency reasoning (hypothetical)

Assume a synthetic application depends on `metrics>=1,<3` and `report>=1,<2`. The existing lock selects `metrics==1.8`, `report==1.4`, `codec==2.1`. Suppose metadata states that `metrics==1.8` requires `codec>=2,<3` and has only a CPython 3.13 wheel. On 3.14 a vetted `metrics==2.0` has an appropriate wheel but requires `codec>=3,<4`, while `report==1.4` still requires `codec<3`. The intersection `[3,4) ∩ (-∞,3)` is empty. Updating only metrics cannot satisfy both requirements. Candidate remedies: choose a compatible vetted report version supporting codec 3; retain old runtime pending support; or design an explicitly separate component if product constraints demand it. Do not use `--no-deps` or edit the installed metadata to fake success.

The following small experiment uses `packaging` (optional, already installed in an approved tool environment). It demonstrates version constraint intersection over a fixed candidate list, **not** a real package resolver or proof of wheel availability.

<!-- file: dependency_probe.py -->
```python
from packaging.specifiers import SpecifierSet
from packaging.version import Version

available = [Version(v) for v in ("2.1", "2.9", "3.0", "3.2", "4.0")]
metrics = SpecifierSet(">=3,<4")
old_report = SpecifierSet("<3")
new_report = SpecifierSet(">=3,<4")
conflict = [str(v) for v in available if v in metrics and v in old_report]
resolved = [str(v) for v in available if v in metrics and v in new_report]
assert conflict == []
assert resolved == ["3.0", "3.2"]
print(conflict, resolved)
```

A real resolver also considers metadata, available distributions, environment markers, prereleases and other constraints. The candidate list in this example is entirely fictional; do not search for these package names on a public index.

### 7.2 Upgrade procedure

1. Record original lock and artifact hashes, interpreter and platform; verify the baseline in a fresh environment where possible.
2. Inspect direct/transitive differences and upstream compatibility/security notes. Identify which dependency must change and why; check whether the source runtime remains supported by the new version.
3. Resolve a candidate lock in a separately authorized, clean environment. Use a trusted package index or an approved local wheelhouse. Review every graph/marker change and record artifact hashes and build inputs.
4. Install the exact approved artifacts using the target interpreter; if no trusted wheel exists, mark blocked or deliberately approve a source build with reviewed toolchain. Do not assume a universal wheel for native builds.
5. Run `python -m pip check`, compile required code, import, smoke test and run contract tests. `pip check` validates installed dependency requirements; it does not establish runtime or security correctness.
6. Re-run source-runtime tests with the appropriate source lock; if a single lock cannot express all rows, use explicit per-target locks or a tool-supported conditional lock. Record whether differences are intentional.
7. Preserve the previous deployable artifact and dependency selection for rollback; keep the new lock separate. Use clean environments rather than mutating an active environment in place.

Illustrative commands for an approved hash-pinned wheelhouse prepared in lesson 24.05 (not a command to download unknown packages):

```bash
/path/to/target/python -m pip install --no-index --find-links ./wheelhouse --require-hashes -r requirements-target.txt
/path/to/target/python -m pip check
```

The paths and lock are placeholders for your actual vetted artifacts; do not execute until they exist and hashes have been reviewed. The standard-library-only lab in this lesson needs no application dependency installation. The dependency-upgrade exercise in section 12 reuses the offline fixture from 24.05.

## 8. Multi-version test architecture

### 8.1 Evidence sequence per row

Compile source using the actual interpreter (including test files and entry points). Run `pip check` in the clean environment, import and smoke test the application, execute normal/edge/invalid/CLI/serialization tests, and run warning tests with the selected categories escalated. Perform performance tests separately on equivalent workloads. If distributing a package, build and install the actual artifact into a new environment and repeat required checks outside the source checkout. A source-tree import can pass even if the built wheel omits a file. Use the chosen packaging workflow from Modules 08 and 22; do not introduce packaging complexity into this small lesson fixture.

| Gate | Evidence | What it does not prove |
|---|---|---|
| Metadata/lock | allowed version and selected artifacts | source actually parses |
| Actual compile | parser/compiler acceptance | dependency import or behavior |
| Import/smoke | module loads; minimal use works | all inputs and public contracts |
| Regression/warnings | specified behavior and warning policy | other platforms or untested paths |
| Performance/data/operational | bounded workload and fixture compatibility | universal scalability or security |
| Artifact/rollout | deployable identity and controlled recovery | correctness for every possible environment |

A version-dependent test module must itself parse on the common minimum. If a test uses t-string syntax, put it outside common test discovery and invoke only on the target interpreter; a skip decorator cannot rescue a file that never parses. See lesson 24.04. Test optional feature branches in actual environments, or explicitly record missing coverage. Do not write `sys.version_info = ...` and call it a cross-version test. A forced branch can test algorithm behavior but not real parser, ABI or standard-library behavior.

### 8.2 Matrix status vocabulary

Use separate columns for product policy (required/evaluation/excluded), execution stage, and observed result. A required row can be failed or blocked; an excluded row is not a failed required row. An upstream supported release can still be excluded by your product. An evaluation row that passes does not automatically become supported. Missing evidence must remain visible.

Suggested release gate for a promised row: exact artifact and environment identity recorded; clean install and dependency check; actual compile; import; all required tests executed and passed; no unexplained warnings; compatibility and performance decisions reviewed. A skipped required check or missing interpreter prevents promotion. If a required test unexpectedly passes an expected-failure marker, investigate and update the expected-failure policy with a reviewed change. Test count alone cannot establish adequacy; inspect coverage and contracts.

## 9. Guided lab — migrate a metric-reporting application without breaking consumers

**Difficulty:** Intermediate → advanced. **Owner:** 24.06. **Objectives:** freeze a behavioral baseline, eliminate a genuine standard-library deprecation, introduce a replacement API, retain the old signature, verify data and CLI behavior, capture warnings and perform a local recovery rehearsal. **Prerequisites:** sections 1–8 and the entry diagnostics. **Tools:** CPython 3.13 source and 3.14 target where available, `venv`, `unittest`, pip, a terminal and a text editor. pytest is optional. No application dependencies. The lab is intentionally smaller than the subsequent Module 24 project; it is not a substitute for the project packaging, dependency matrix or independent implementation.

### 9.1 Requirements and boundaries

A synthetic metric job accepts one local UTF-8 JSON file containing exactly `values` and `epoch`. It returns the integer sum and the UTC timestamp label. Preserve the following existing product contract:

| Interface | Contract |
|---|---|
| `legacy_total(values)` | accepts exact `list`, up to 100 exact `int` elements (not bool), each between -1,000,000 and 1,000,000 inclusive; returns int; never mutates input |
| Invalid total input | TypeError for incorrect container/element type, ValueError for excessive length or out-of-range integer; error messages in the code below are part of this fixture's contract |
| `utc_label(seconds)` | exact int epoch seconds in [0, 2,147,483,647]; returns UTC ISO-like string `YYYY-MM-DDTHH:MM:SSZ`; rejects type and range errors |
| CLI | exactly one local fixture path; input max 4096 bytes; strict UTF-8; exact keys, no duplicate keys or nonstandard JSON constants |
| Success | exit 0, one compact JSON line with sorted keys `timestamp` and `total`; no application error text |
| Invalid input | exit 2, no stdout, `error: invalid input` on stderr; invalid argument count: `usage: python -m metric_cli INPUT.json` on stderr, exit 2 |
| Migration change | add `total(values)` and introduce `DeprecationWarning` on every call to `legacy_total` (subject to filters); legacy result/exception remains the same under ordinary warning handling; new CLI uses `total`; remove deprecated UTC call internally |
| Constraints | single-process bounded local workload; no file writes by application, no untrusted code, no network, no changes to system Python |

The warning itself is an authorized illustrative contract extension. A consumer configuring warnings as errors may see the warning raised before legacy validation, which is intentional and must be communicated. Do not claim complete observational equivalence across all warning policies. The application returns text to a console, not a byte-for-byte protocol across operating systems. The fixture's epoch range is deliberately bounded; verify platform behavior for both endpoints on actual promised environments. The maximum sum magnitude is 100 × 1,000,000 = 100,000,000. Python ints do not overflow at this bound, and JSON consumers can represent these particular totals exactly in ordinary binary64 numeric systems.

### 9.2 Workspace and preparation

Create a new scratch root, e.g. `migration-lab`, not inside installed packages. The following is a proposed lab layout, not a modification to the original curriculum tree. Create baseline and candidate as independent directories; never copy baseline `.pyc` or `__pycache__` into candidate. Use the same shared tests in both.

```text
migration-lab/
  inventory.py
  datetime_probe.py
  dependency_probe.py         # optional packaging example
  baseline/
    metric_core.py
    metric_cli.py
    tests/
      test_contract.py
      test_baseline_audit.py  # baseline only
  candidate/                  # create after baseline run
    metric_core.py
    metric_cli.py
    tests/
      test_contract.py        # byte-identical shared test
      test_migration.py       # candidate only
    optional_tests/
      test_pytest_warnings.py # optional pytest only
    tox.ini                   # optional tool configuration
    noxfile.py                # optional tool configuration
  benchmark.py
  sample.json
  evidence/
  .venv313/
  .venv314/                   # only if real 3.14 exists
```

On POSIX, from scratch root:

```bash
mkdir -p baseline/tests evidence
python3.13 -m venv .venv313
.venv313/bin/python -VV
.venv313/bin/python -m pip check
.venv313/bin/python inventory.py
```

If `python3.13` is not on PATH, use the full path to your approved interpreter. On Windows PowerShell, create directories with `New-Item -ItemType Directory -Force baseline/tests,evidence`, then `py -3.13 -m venv .venv313` if the launcher and installed runtime are available; use `.\.venv313\Scripts\python.exe` in subsequent commands. Never silently substitute a different interpreter. Confirm version, implementation and environment isolation first. The local baseline uses no third-party application dependencies, so do not install anything into this venv. Save outputs to `evidence/` with a suitable shell or terminal transcript. Record nonzero exit codes before running another command; do not treat the existence of a log file as success. For tool extensions use an independently provisioned environment, not this clean baseline.

### 9.3 Implement the existing baseline — before making changes

Save the following as `baseline/metric_core.py`. Read every line and predict empty, negative, invalid, boundary and timezone cases. `datetime.utcfromtimestamp` is deliberately retained in this old fixture for the migration exercise.

<!-- file: baseline/metric_core.py -->
```python
from datetime import datetime


def legacy_total(values):
    if type(values) is not list:
        raise TypeError("values must be a list")
    if len(values) > 100:
        raise ValueError("too many values")
    for value in values:
        if type(value) is not int:
            raise TypeError("each value must be an integer")
        if not -1_000_000 <= value <= 1_000_000:
            raise ValueError("value out of range")
    return sum(values)


def utc_label(seconds):
    if type(seconds) is not int:
        raise TypeError("epoch must be an integer")
    if not 0 <= seconds <= 2_147_483_647:
        raise ValueError("epoch out of range")
    instant = datetime.utcfromtimestamp(seconds)
    return instant.isoformat(timespec="seconds") + "Z"
```

Save this as `baseline/metric_cli.py`. We intentionally use an explicit path supplied by a local authorized operator, not an arbitrary path exposed to remote users. The caller must choose owned, regular fixture files, not a device, pipe or secret-containing path. The 4096-byte bound limits bytes read, not the time to read a special file; do not use such files. `object_pairs_hook` rejects duplicates at any JSON object level, `parse_constant` rejects nonstandard constants, and the contract validates the shape after parsing. The failure boundary handles the named input and conversion errors, not all exceptions. Unexpected implementation failures should remain diagnosable, not silently converted into invalid input. This is an educational local CLI, not a sandbox or production-facing upload handler.

<!-- file: baseline/metric_cli.py -->
```python
import json
import sys
from pathlib import Path

from metric_core import legacy_total as active_total, utc_label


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
        print("usage: python -m metric_cli INPUT.json", file=sys.stderr)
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

`UnicodeDecodeError` is covered by `ValueError`; JSON parsing errors also derive from `ValueError`. The read bound is one greater than the limit so oversized data cannot be silently truncated into an accepted document. The `with` statement closes the file on success or failure. Output is constructed only after validation and conversion, ensuring the invalid-input paths produce no partial stdout. JSON is emitted with explicit separators, sorted keys and ASCII-safe representation. The date string and integer result are the consumer-facing contract, not internal representation details.

Create `sample.json` in the scratch root with these exact contents (UTF-8):

<!-- file: sample.json -->
```json
{"values":[2,-3,6],"epoch":0}
```

Predict the result: `2 - 3 + 6 = 5`; epoch zero represents midnight UTC on 1 January 1970. Expected logical stdout is:

```text
{"timestamp":"1970-01-01T00:00:00Z","total":5}
```

Under a normal default warning policy, the old standard-library deprecation may be hidden when the call site is in an imported module. With explicit warning visibility the baseline should report a deprecation on stderr. Do not combine stderr into stdout when comparing machine-readable output.

### 9.4 Write the characterization tests before candidate code

Save as `baseline/tests/test_contract.py`. The suite is shared unchanged. Its expected values are manually derived or explicit fixture constants, not generated by the new implementation. `legacy_call` captures only to permit the intentionally introduced old-interface warning in the candidate. It asserts that any captured warning is exactly the expected legacy category/message and no additional warning. A separate candidate test will require the warning, so this shared helper allowing zero warnings before migration cannot hide a missing warning after migration. The CLI subprocess propagates interpreter warning options explicitly via `sys.warnoptions`, with a bounded timeout. Use an isolated shell without user-controlled warning configuration or import-path overrides. These commands execute only the locally authored module and synthetic fixtures.

<!-- file: baseline/tests/test_contract.py -->
```python
import json
import subprocess
import sys
import tempfile
import unittest
import warnings
from pathlib import Path

from metric_core import legacy_total, utc_label

ROOT = Path(__file__).resolve().parents[1]
LEGACY_MESSAGE = "legacy_total is deprecated; use total(values)"
GOLDEN = '{"timestamp":"1970-01-01T00:00:00Z","total":5}\n'


class ContractTests(unittest.TestCase):
    def legacy_call(self, values):
        with warnings.catch_warnings(record=True) as seen:
            warnings.simplefilter("always", DeprecationWarning)
            try:
                return legacy_total(values=values)
            finally:
                if seen:
                    self.assertEqual(len(seen), 1)
                    self.assertIs(seen[0].category, DeprecationWarning)
                    self.assertEqual(str(seen[0].message), LEGACY_MESSAGE)

    def run_cli(self, *args):
        flags = [flag for option in sys.warnoptions for flag in ("-W", option)]
        return subprocess.run(
            [sys.executable, *flags, "-m", "metric_cli", *args],
            cwd=ROOT, capture_output=True, text=True, encoding="utf-8",
            timeout=5, check=False,
        )

    def run_bytes(self, data):
        with tempfile.TemporaryDirectory() as directory:
            path = Path(directory) / "input.json"
            path.write_bytes(data)
            return self.run_cli(str(path))

    def assert_invalid(self, data):
        result = self.run_bytes(data)
        self.assertEqual(result.returncode, 2)
        self.assertEqual(result.stdout, "")
        self.assertEqual(result.stderr, "error: invalid input\n")

    def test_normal_and_no_mutation(self):
        values = [2, -3, 6]
        self.assertEqual(self.legacy_call(values), 5)
        self.assertIs(type(self.legacy_call(values)), int)
        self.assertEqual(values, [2, -3, 6])

    def test_empty(self):
        self.assertEqual(self.legacy_call([]), 0)

    def test_negative_and_boundaries(self):
        for values, expected in [([-5, -6], -11),
                                 ([-1_000_000, 1_000_000], 0),
                                 ([1_000_000] * 100, 100_000_000),
                                 ([-1_000_000] * 100, -100_000_000)]:
            with self.subTest(expected=expected):
                self.assertEqual(self.legacy_call(values), expected)

    def test_invalid_container(self):
        for value in ((1,), "1", None, {1}, 7):
            with self.subTest(value=value):
                with self.assertRaisesRegex(TypeError, "values must be a list"):
                    self.legacy_call(value)

    def test_invalid_element_and_no_mutation(self):
        for value in (True, 1.5, "1", None, [1]):
            with self.subTest(value=value):
                values = [2, value]
                with self.assertRaisesRegex(TypeError, "each value must be an integer"):
                    self.legacy_call(values)
                self.assertEqual(values, [2, value])

    def test_length_and_range(self):
        with self.assertRaisesRegex(ValueError, "too many values"):
            self.legacy_call([0] * 101)
        for value in (-1_000_001, 1_000_001):
            with self.subTest(value=value):
                with self.assertRaisesRegex(ValueError, "value out of range"):
                    self.legacy_call([value])

    def test_utc_labels(self):
        for epoch, expected in [(0, "1970-01-01T00:00:00Z"),
                                (86400, "1970-01-02T00:00:00Z"),
                                (2147483647, "2038-01-19T03:14:07Z")]:
            with self.subTest(epoch=epoch):
                self.assertEqual(utc_label(epoch), expected)

    def test_bad_epoch(self):
        for value in (True, 1.5, "0", None):
            with self.subTest(value=value):
                with self.assertRaisesRegex(TypeError, "epoch must be an integer"):
                    utc_label(value)
        for value in (-1, 2147483648):
            with self.subTest(value=value):
                with self.assertRaisesRegex(ValueError, "epoch out of range"):
                    utc_label(value)

    def test_cli_golden(self):
        result = self.run_bytes(b'{"values":[2,-3,6],"epoch":0}')
        self.assertEqual(result.returncode, 0, result.stderr)
        self.assertEqual(result.stdout, GOLDEN)
        self.assertEqual(json.loads(result.stdout), {
            "timestamp": "1970-01-01T00:00:00Z", "total": 5})

    def test_cli_utf8_key_escape(self):
        # An escaped ASCII character is equivalent to the literal key.
        result = self.run_bytes(b'{"val\\u0075es":[],"epoch":0}')
        self.assertEqual(result.returncode, 0, result.stderr)
        self.assertEqual(json.loads(result.stdout)["total"], 0)

    def test_cli_schema(self):
        for data in (b'[]', b'{}', b'{"values":[],"epoch":0,"extra":1}',
                     b'{"values":[],"epoch":0,"epoch":1}'):
            with self.subTest(data=data):
                self.assert_invalid(data)

    def test_cli_malformed_encoding_and_json(self):
        for data in (b'\xff', b'{', b'{"values":[NaN],"epoch":0}',
                     b'{"values":[Infinity],"epoch":0}'):
            with self.subTest(data=data):
                self.assert_invalid(data)

    def test_cli_invalid_values(self):
        for data in (b'{"values":[true],"epoch":0}',
                     b'{"values":[1.5],"epoch":0}',
                     b'{"values":[1000001],"epoch":0}',
                     b'{"values":[],"epoch":-1}'):
            with self.subTest(data=data):
                self.assert_invalid(data)

    def test_cli_size_boundary(self):
        data = b'{"values":[],"epoch":0}'
        exact = data + b' ' * (4096 - len(data))
        result = self.run_bytes(exact)
        self.assertEqual(result.returncode, 0, result.stderr)
        self.assertEqual(json.loads(result.stdout)["total"], 0)
        self.assert_invalid(exact + b' ')

    def test_cli_usage(self):
        result = self.run_cli()
        self.assertEqual(result.returncode, 2)
        self.assertEqual(result.stdout, "")
        self.assertEqual(result.stderr, "usage: python -m metric_cli INPUT.json\n")

    def test_cli_missing_file(self):
        with tempfile.TemporaryDirectory() as directory:
            path = Path(directory) / "missing.json"
            result = self.run_cli(str(path))
            self.assertEqual(result.returncode, 2)
            self.assertEqual(result.stdout, "")
            self.assertEqual(result.stderr, "error: invalid input\n")


if __name__ == "__main__":
    unittest.main()
```

The tests contain subprocesses because a direct Python function call does not prove CLI exit codes or stream separation. `TemporaryDirectory` removes only owned fixtures, and the subprocess timeout is five seconds. On slower hardware, diagnose excessive run time before changing the limit. The file names, expected error strings and logical output constitute fixture-level contracts. In a real library, avoid asserting an entire error message unless it is promised; assert category and stable actionable fragments instead. The shared successful CLI tests deliberately do not demand warning-free stderr until the candidate audit. Invalid-input tests do require the exact error channel and no partial output. The tests cover escaped keys, malformed UTF-8, malformed JSON, duplicate keys, bounds, and a missing file. They do not prove all possible Unicode, filesystem or parser behavior. Add independent held-out cases in section 12.

### 9.5 Add the baseline warning inventory tests

Save as `baseline/tests/test_baseline_audit.py`. These checks establish the known legacy state. They do not belong in the final candidate's strict warning suite, because the very behavior they characterize is deliberately removed or newly deprecated. Preserve them in the original baseline directory and logs. This is a reviewed test phase distinction, not deleting an inconvenient regression test.

<!-- file: baseline/tests/test_baseline_audit.py -->
```python
import unittest
import warnings
from metric_core import legacy_total, utc_label


class BaselineAudit(unittest.TestCase):
    def test_old_api_has_no_own_deprecation_yet(self):
        with warnings.catch_warnings(record=True) as seen:
            warnings.simplefilter("always", DeprecationWarning)
            self.assertEqual(legacy_total([2, 3]), 5)
        self.assertEqual(seen, [])

    def test_old_utc_uses_deprecated_stdlib_api(self):
        with warnings.catch_warnings(record=True) as seen:
            warnings.simplefilter("always", DeprecationWarning)
            self.assertEqual(utc_label(0), "1970-01-01T00:00:00Z")
        self.assertEqual(len(seen), 1)
        self.assertIs(seen[0].category, DeprecationWarning)
        self.assertIn("utcfromtimestamp", str(seen[0].message))
```

### 9.6 Execute and preserve the baseline evidence

From scratch root, run each command in order. A command that exits nonzero must be investigated before continuing. POSIX paths are relative to the indicated working directory.

```bash
.venv313/bin/python datetime_probe.py
cd baseline
../.venv313/bin/python -W error::SyntaxWarning -m compileall -f -q metric_core.py metric_cli.py tests
../.venv313/bin/python -W always::DeprecationWarning -m unittest discover -s tests -v
../.venv313/bin/python -W always::DeprecationWarning -m metric_cli ../sample.json
cd ..
```

On Windows, from baseline use `..\.venv313\Scripts\python.exe` and `..\sample.json` in the equivalent commands. Expect 18 test methods (16 shared and 2 baseline audit); subtest cases are additional invocations within methods, not separate methods. Expected exit 0 for compilation/tests and CLI. The baseline suite allows the known UTC warning to be visible and verifies it explicitly; it is not yet the final strict-warning gate. Review all warning output, not just the final `OK`. Capture stderr and stdout separately for the sample run and keep test logs. Record baseline source hashes or a commit and fixture/test hashes before proceeding. Use this portable hash command from scratch root:

```bash
.venv313/bin/python -c "import hashlib,pathlib; print(hashlib.sha256(pathlib.Path('baseline/tests/test_contract.py').read_bytes()).hexdigest())"
```

In an owned Git repo, commit baseline source, tests and contract together; never include venvs, secret files or build caches. If the baseline is red, stop. A pre-existing bug should be investigated and its disposition documented; do not write a passing candidate first and backfill the baseline result.

### 9.7 Implement the migration candidate

Only after recording the baseline, create `candidate/tests`. Copy `test_contract.py` without modification into it. Save the following as `candidate/metric_core.py`. The validation and arithmetic are the same as the baseline. The legacy function uses the same parameter name and delegates to the replacement. The warning originates at the external caller via `stacklevel=2` in this one-layer wrapper. It is emitted before delegation; expected behavior under error filters is documented. The UTC function uses aware UTC internally and converts at the string boundary to keep the old textual contract. No interpreter conditional is necessary because both APIs used in the candidate are available on the source and target.

<!-- file: candidate/metric_core.py -->
```python
from datetime import UTC, datetime
import warnings


def total(values):
    if type(values) is not list:
        raise TypeError("values must be a list")
    if len(values) > 100:
        raise ValueError("too many values")
    for value in values:
        if type(value) is not int:
            raise TypeError("each value must be an integer")
        if not -1_000_000 <= value <= 1_000_000:
            raise ValueError("value out of range")
    return sum(values)


def legacy_total(values):
    warnings.warn("legacy_total is deprecated; use total(values)",
                  DeprecationWarning, stacklevel=2)
    return total(values)


def utc_label(seconds):
    if type(seconds) is not int:
        raise TypeError("epoch must be an integer")
    if not 0 <= seconds <= 2_147_483_647:
        raise ValueError("epoch out of range")
    instant = datetime.fromtimestamp(seconds, UTC)
    return instant.replace(tzinfo=None).isoformat(timespec="seconds") + "Z"
```

Copy baseline `metric_cli.py` to the candidate and replace exactly one line:

```text
from metric_core import legacy_total as active_total, utc_label
                              becomes
from metric_core import total as active_total, utc_label
```

Use a text editor, or from scratch root on POSIX `cp baseline/metric_cli.py candidate/metric_cli.py` followed by the manual edit. On Windows use `Copy-Item`. Also copy the shared test and compare its SHA-256 digest to baseline. Do not copy the baseline audit into candidate, because the migration suite below now asserts the newly approved warning policy; keep the original audit available for rollback evidence. Do not alter the shared behavior oracle or golden fixture to fit the new implementation.

Dry-run an old consumer with `legacy_total(values=[2, -3, 6])`: warning decision → `total` validates the list → sum returns 5 → result reaches caller. Dry-run a modern consumer with `total(values=[2, -3, 6])`: no legacy warning → same validation → 5. For a strict warnings-as-errors consumer, the old call raises the warning before validation, demonstrating why consumers must update or explicitly capture it in a legacy-path test. For a valid CLI request, `active_total` now points directly to `total`, so a clean run under strict deprecation policy is possible. The JSON output remains the same.

### 9.8 Add the candidate deprecation and compatibility tests

Save as `candidate/tests/test_migration.py`. These tests verify warning count, category, actionable message, caller location, legacy keyword usage, intended behavior on invalid input and strict warning semantics. Compare modern results to independent numbers, not solely to the wrapper. The test for warning location obtains the intended call line before executing the function; it compares the test file and exact call line, not an absolute machine-specific path. The test for clean modern calls captures all warnings using `always` and rejects unexpected emissions. `warnings.catch_warnings` is scoped and restored; the exercise is single-threaded and does not assume concurrent isolation on 3.13.

<!-- file: candidate/tests/test_migration.py -->
```python
import inspect
import subprocess
import sys
import tempfile
import unittest
import warnings
from pathlib import Path

from metric_core import legacy_total, total, utc_label

ROOT = Path(__file__).resolve().parents[1]
MESSAGE = "legacy_total is deprecated; use total(values)"


class MigrationTests(unittest.TestCase):
    def test_signature_preserved(self):
        self.assertEqual(str(inspect.signature(legacy_total)), "(values)")
        self.assertEqual(str(inspect.signature(total)), "(values)")

    def test_expected_warning_and_caller(self):
        with warnings.catch_warnings(record=True) as seen:
            warnings.simplefilter("always", DeprecationWarning)
            expected_line = sys._getframe().f_lineno + 1
            result = legacy_total(values=[2, 3])
        self.assertEqual(result, 5)
        self.assertEqual(len(seen), 1)
        self.assertIs(seen[0].category, DeprecationWarning)
        self.assertEqual(str(seen[0].message), MESSAGE)
        self.assertEqual(Path(seen[0].filename).resolve(), Path(__file__).resolve())
        self.assertEqual(seen[0].lineno, expected_line)

    def test_legacy_positional_consumer(self):
        with warnings.catch_warnings(record=True) as seen:
            warnings.simplefilter("always", DeprecationWarning)
            self.assertEqual(legacy_total([-4, 2]), -2)
        self.assertEqual(len(seen), 1)
        self.assertIs(seen[0].category, DeprecationWarning)
        self.assertEqual(str(seen[0].message), MESSAGE)

    def test_legacy_invalid_input_still_raises(self):
        with warnings.catch_warnings(record=True) as seen:
            warnings.simplefilter("always", DeprecationWarning)
            with self.assertRaisesRegex(TypeError, "each value must be an integer"):
                legacy_total([True])
        self.assertEqual(len(seen), 1)
        self.assertIs(seen[0].category, DeprecationWarning)
        self.assertEqual(str(seen[0].message), MESSAGE)

    def test_escalation_is_intentional(self):
        with warnings.catch_warnings():
            warnings.simplefilter("error", DeprecationWarning)
            with self.assertRaisesRegex(DeprecationWarning, "use total"):
                legacy_total([1])

    def test_new_api_independent_oracles(self):
        for values, expected in [([], 0), ([-2, 4], 2),
                                 ([1_000_000] * 100, 100_000_000)]:
            with self.subTest(expected=expected):
                self.assertEqual(total(values=values), expected)
                self.assertIs(type(total(values)), int)
        with self.assertRaises(TypeError):
            total([True])
        with self.assertRaises(ValueError):
            total([0] * 101)

    def test_modern_path_is_warning_free(self):
        with warnings.catch_warnings(record=True) as seen:
            warnings.simplefilter("always")
            self.assertEqual(total([-1, 5]), 4)
            self.assertEqual(utc_label(0), "1970-01-01T00:00:00Z")
        self.assertEqual(seen, [])

    def test_cli_strict_warnings_and_output(self):
        with tempfile.TemporaryDirectory() as directory:
            path = Path(directory) / "input.json"
            path.write_bytes(b'{"values":[2,-3,6],"epoch":0}')
            result = subprocess.run(
                [sys.executable, "-W", "error::DeprecationWarning",
                 "-W", "error::FutureWarning", "-m", "metric_cli", str(path)],
                cwd=ROOT, capture_output=True, text=True, encoding="utf-8",
                timeout=5, check=False,
            )
        self.assertEqual(result.returncode, 0, result.stderr)
        self.assertEqual(result.stderr, "")
        self.assertEqual(result.stdout,
                         '{"timestamp":"1970-01-01T00:00:00Z","total":5}\n')
```

`sys._getframe` is available in the intended CPython environments, not a portable Python-language guarantee. A portable alternative is to capture the caller's filename only or use `inspect.currentframe()` with capability handling; the latter also may be unavailable on other implementations. Keep the precise line test here as a CPython-specific diagnostic; no arbitrary frame retention is required. The expected line is calculated immediately and no frame reference is retained. Do not use private frame state in public application logic.

Run the candidate on the *source* runtime first, using the same test file and the actual source interpreter. From scratch root:

```bash
cd candidate
../.venv313/bin/python -W error::SyntaxWarning -m compileall -f -q metric_core.py metric_cli.py tests
../.venv313/bin/python -W error::DeprecationWarning -W error::FutureWarning -m unittest discover -s tests -p 'test_contract.py' -v
../.venv313/bin/python -W error::DeprecationWarning -W error::FutureWarning -m unittest discover -s tests -p 'test_migration.py' -v
../.venv313/bin/python -W error::DeprecationWarning -W error::FutureWarning -m metric_cli ../sample.json
cd ..
```

Before adding the optional pytest file, you may run the two suites together using `-m unittest discover -s tests -v` with the same warning flags. Expect 16 shared plus 8 candidate methods = 24 distinct methods, all passing, and warning-free modern CLI stderr. The expected legacy warnings are captured and explicitly checked, not ignored. If tests unexpectedly fail, preserve the log and diagnose before correcting. The `-W error::SyntaxWarning` compiler check is separate; warnings emitted during compilation might otherwise be hidden by existing bytecode caches. Use normal optimization settings so diagnostic `assert` statements in standalone examples are active. The `unittest` assertions are ordinary method calls.

### 9.9 Optional pytest warning verification

If pytest is already available in an approved tool environment compatible with the intended interpreter, add the following file. To avoid making the standard-library suite depend on pytest, put this file under `candidate/optional_tests/` instead of `candidate/tests/` when following the commands above. The workspace tree shows the physically separate directory for standard-library discovery. No application dependency changes are needed. Do not install arbitrary test tools merely to pass an offline lab.

<!-- file: candidate/optional_tests/test_pytest_warnings.py -->
```python
from pathlib import Path
import warnings
import pytest
from metric_core import legacy_total, total, utc_label


def test_legacy_warning():
    with pytest.warns(DeprecationWarning, match=r"use total\(values\)") as seen:
        assert legacy_total(values=[4, -1]) == 3
    assert len(seen) == 1
    assert seen[0].category is DeprecationWarning
    assert Path(seen[0].filename).resolve() == Path(__file__).resolve()


def test_new_path_no_warning():
    with warnings.catch_warnings(record=True) as seen:
        warnings.simplefilter("always")
        assert total([]) == 0
        assert utc_label(0) == "1970-01-01T00:00:00Z"
    assert not seen


def test_strict_escalation():
    with warnings.catch_warnings():
        warnings.simplefilter("error", DeprecationWarning)
        with pytest.raises(DeprecationWarning, match="use total"):
            legacy_total([1])
```

From candidate root using the approved tool interpreter (`python` here must refer to that environment):

```bash
python -m pytest -q -W error::DeprecationWarning -W error::FutureWarning optional_tests
```

Expect three tests. `python -m pytest` includes the current directory on the import path; execute from the owned candidate root, not an unrelated checkout. `pytest.warns` matches category/message and records warning details. A category match alone may also match subclasses; checking the exact category and count makes the fixture's warning contract explicit. Do not capture unrelated warnings simply to silence them. If tooling plugins emit unrelated warnings, triage their exact versions and isolate the tool environment; do not weaken application warning policy. Missing pytest is a blocked optional tooling row, not evidence that these tests passed.

### 9.10 Run actual target interpreters

From scratch root, only if `python3.14` is an actual installed approved executable:

```bash
python3.14 -m venv .venv314
.venv314/bin/python -VV
.venv314/bin/python -m pip check
.venv314/bin/python inventory.py
cd candidate
../.venv314/bin/python -W error::SyntaxWarning -m compileall -f -q metric_core.py metric_cli.py tests
../.venv314/bin/python -W error::DeprecationWarning -W error::FutureWarning -m unittest discover -s tests -v
../.venv314/bin/python -W error::DeprecationWarning -W error::FutureWarning -m metric_cli ../sample.json
cd ..
```

Windows: use `py -3.14 -m venv .venv314` only if the launcher can select a real installed 3.14, and replace interpreter paths with `.venv314\Scripts\python.exe`. Do not use automatic download or a different Python to fill a row. Run the baseline on 3.14 as a separate diagnostic when feasible; since the deprecated UTC method is still documented there, expect the original contract and known warning, but record actual outcomes. A 3.15 evaluation can use an additional clean environment and candidate-only checks; it does not automatically change the support policy. Use a maintained patch for each real target. If any interpreter is missing, leave that exact row **blocked**. Re-run the retained 3.13 row after any target-specific change. A 3.14 success is not evidence for 3.13 backward compatibility.

Check the shared test digest on both sides after the candidate run. Compare exact logical stdout, exit code and data fixtures. For the old CLI sample, baseline stderr includes the known deprecation when explicitly enabled; candidate stderr should be empty in the strict run. The two environments must have separate logs. If running the baseline under strict deprecation flags, expect failure from the deprecated standard-library usage (a negative control), not a reason to suppress it. Record that separately from the successful characterization run.

### 9.11 Debug and deliberately challenge the tests

Before using a test suite as a release gate, establish that it detects meaningful faults. Use a disposable copy of candidate source and keep an untouched original. Make one small mutation at a time; execute the relevant tests; record failure; restore the file; re-run the full suite. Avoid timestamp-based bytecode reuse by executing a fresh process and using a fresh scratch copy or forcing recompilation of the changed files. Do not remove tests or edit their expected values.

| Deliberate defect | Expected detecting test(s) |
|---|---|
| Replace `sum(values)` with `sum(values) + 1` | empty, normal, boundary and CLI golden tests |
| Remove the `warnings.warn` call | warning count, positional legacy, invalid legacy and escalation tests |
| Change `stacklevel=2` to `stacklevel=1` | caller filename/line test |
| Return aware ISO text including `+00:00` instead of contract's `Z` representation | UTC label and golden CLI tests |
| Change the CLI import back to the deprecated API | strict CLI warning test |

These are controlled local test-quality experiments. Do not introduce defects in production, or modify a shared checkout. If a mutation survives, investigate coverage or a test-design flaw; add an independent oracle and rerun. Mutation detection is evidence for those selected defects, not proof of complete test adequacy.

## 10. Measure performance regression without confusing noise with evidence

Correct output does not guarantee acceptable resource use. A migration may alter interpreter specialization, garbage collection, native dispatch, allocator behavior or dependency performance. Define the workload and acceptance thresholds before comparing versions. Measure the same work on the same hardware and build class, using comparable dependency artifacts and warm-up. Do not compare an idle laptop baseline with a busy server target and attribute the difference to Python. Include startup/cold latency, steady-state throughput, memory and p95/p99 latency where the actual product requires them. A small microbenchmark cannot establish production tail latency or GPU performance.

### 10.1 Bounded local measurement

Save as `benchmark.py` in the scratch root. It accepts only a fixed choice of baseline or candidate, inserts only that owned directory into the import search path, and runs a small fixed workload in a fresh process. Do not adapt it to accept arbitrary user-selected import paths. The workload invokes the application-selected aggregation function, not the deprecated wrapper in the new implementation. It isolates core validation and aggregation, not CLI startup, file I/O, timestamp conversion or warning overhead. Time units are seconds internally; convert to microseconds per call for readability. The input is created once outside the measured callable.

<!-- file: benchmark.py -->
```python
import json
from pathlib import Path
import statistics
import sys
import timeit

if len(sys.argv) != 2 or sys.argv[1] not in {"baseline", "candidate"}:
    raise SystemExit("usage: python benchmark.py baseline|candidate")
choice = sys.argv[1]
root = Path(__file__).resolve().parent
sys.path.insert(0, str(root / choice))  # owned local code only
from metric_cli import active_total

values = list(range(-50, 50))
assert active_total(values) == -50
number, repeat = 3000, 7
for _ in range(100):
    active_total(values)
timer = timeit.Timer(lambda: active_total(values))
samples = [seconds * 1_000_000 / number
           for seconds in timer.repeat(repeat=repeat, number=number)]
print(json.dumps({"release": choice, "python": sys.version.split()[0],
                  "calls_per_sample": number, "samples_us_per_call": samples,
                  "median_us_per_call": statistics.median(samples),
                  "min_us_per_call": min(samples), "max_us_per_call": max(samples)}))
```

Run from scratch root with the same clean source interpreter and repeat in alternating order to reduce order bias:

```bash
.venv313/bin/python benchmark.py baseline
.venv313/bin/python benchmark.py candidate
.venv313/bin/python benchmark.py candidate
.venv313/bin/python benchmark.py baseline
```

When the real target interpreter is available, separately compare candidate on 3.13 and 3.14 (same code and applicable equivalent dependency selection), and compare baseline/candidate on 3.14 if feasible. Keep raw samples, machine/build details, workload and any competing activity. `timeit` normally disables cyclic garbage collection during timing; that is acceptable for this bounded microbenchmark, but a GC-sensitive production workload needs a representative measurement with GC configuration recorded. A median of timing batches is a descriptive statistic, not a confidence interval. The fastest repeated batch may help identify lower-overhead behavior; retain the distribution rather than selecting whichever number supports your desired outcome.

### 10.2 Worked performance decision (illustrative numbers, not measured output)

Suppose the source baseline median is 8.0 microseconds/call and the candidate is 10.4 microseconds/call. Relative time increase is `(10.4 - 8.0) / 8.0 × 100 = 30%`; absolute increase is 2.4 microseconds. For a serial workload of 100,000 calls the estimated additional CPU-path time is about 0.24 seconds, excluding I/O and other work. This is not an estimate of whole-service latency. Throughput in calls/s is inversely related to per-call duration: ideal isolated throughput changes from 125,000 to about 96,154 calls/s, about a 23.1% decrease, not 30%. Do not divide by zero if a timing estimate is missing or invalid.

Proposed learning triage threshold: investigate if both relative increase exceeds 20% and absolute increase exceeds 2 microseconds/call in repeated comparable trials. This is not a production SLO, and falling below it does not establish a statistical equivalence claim. In production choose thresholds from business latency budgets and measurement variability; do not choose them after observing the result. A missing required performance row remains blocked. If results vary strongly across trials, classify them as inconclusive, record environmental limitations and rerun under more controlled conditions.

### 10.3 Complexity and resource reasoning

For the bounded fixture with `n` values, validation and summation each traverse the list, so the computation is O(n) time in the bounded integer model, O(1) auxiliary space apart from bounded intermediate integer objects. The input already occupies O(n). JSON input has `b` bytes; decode and parse allocate structures roughly proportional to the input size for these simple fixtures, with parser-specific details and possible pathological nesting; explicit byte and schema limits reduce risk but do not certify hostile-input safety. The wrapper adds constant call/warning machinery for a fixed warning configuration; filter scans and warning formatting can add variable cost. Do not claim O(1) warning handling for arbitrary warning filter lists or message sizes. An interpreter upgrade can change constant factors without changing algorithmic complexity. A faster core does not justify a semantic change or removal of validation.

For a real ML pipeline, define representative batch sizes and distributions; test numerical parity with justified tolerances, memory peaks and end-to-end latency separately from core CPU code. If using native packages, compare compatible builds, thread settings and accelerators. Module 21 owns detailed profiling and benchmarking; this lesson owns migration acceptance decisions and evidence integrity.

## 11. Automate the multi-version migration gates

Manual experiments are useful during diagnosis. Automation reduces accidental differences in commands and settings, but the orchestrator does not prove that its target interpreter exists, is the one intended, or that every required test actually ran. Treat CI output as evidence only after examining runtime identity, collected tests, skips, warning configuration and exact artifact. The following configurations are optional alternatives; the baseline/candidate manual commands remain the authoritative offline procedure for this lab. Use approved preinstalled tox/Nox versions; do not install them into system Python. Both configurations operate on the candidate root, with standard-library tests only and no application package installation. For a packaged product, remove the skip-install shortcut and configure building/installing the exact wheel and dependency locks from lesson 24.05.

### 11.1 tox example (tox 4 configuration)

Save `candidate/tox.ini`. The required environments are 3.13 and 3.14. Missing interpreters must be an error, not silently skipped. The test runner selects the real interpreter in each environment; `python` in `commands` is the environment interpreter. Ensure no automatic interpreter provisioning or network install is configured in your approved tool workflow; if the tool cannot provision an offline venv, stop and use the manual steps.

<!-- file: candidate/tox.ini -->
```ini
[tox]
env_list = py313, py314
skip_missing_interpreters = false

[testenv]
package = skip
commands =
    python -VV
    python -m pip check
    python -W error::SyntaxWarning -m compileall -f -q metric_core.py metric_cli.py tests
    python -W error::DeprecationWarning -W error::FutureWarning -m unittest discover -s tests -v
```

From candidate root, `tox -e py313,py314` in the approved tool environment. Verify both environments are actually listed and run. `package = skip` is appropriate only because this is a source-tree fixture, not an installed-distribution verification. tox's environment creation may use its virtualenv seeding configuration; confirm pip is present and no unapproved network operations occur. If `pip check` cannot execute, the row is not a pass. A tool invocation that runs only py313 is useful for source tests but cannot promote py314. Record the tool version and environment configuration.

### 11.2 Nox example

Nox expresses sessions as Python functions; use a fixed trusted noxfile, never load one from an unknown repository. This example targets a Nox release supporting the `download_python` session option and `error_on_missing_interpreters`. Set download behavior to `never`; if an older Nox does not support the option, use the manual procedure or consult its exact version's configuration docs. Do not silently drop the missing-interpreter requirement.

<!-- file: candidate/noxfile.py -->
```python
import nox

nox.options.error_on_missing_interpreters = True


@nox.session(python=["3.13", "3.14"], download_python="never")
def migration(session):
    session.run("python", "-VV")
    session.run("python", "-m", "pip", "check")
    session.run("python", "-W", "error::SyntaxWarning", "-m", "compileall",
                "-f", "-q", "metric_core.py", "metric_cli.py", "tests")
    session.run("python", "-W", "error::DeprecationWarning",
                "-W", "error::FutureWarning", "-m", "unittest",
                "discover", "-s", "tests", "-v")
```

From candidate root, `nox --list` to inspect the proposed sessions and `nox` to run all required sessions. No `session.install` is needed for this standard-library fixture. Verify the virtualenv backend seeds pip and operates within your authorized offline policy. If you need pytest, add a separate tool-qualified test lane using a pinned dependency set and approved local artifacts. Do not add an unpinned install command to the required lane. Use tox **or** Nox unless there is a concrete reason to maintain both; duplicated orchestrator configurations can drift.

### 11.3 Hosted CI matrix (illustrative GitHub Actions configuration)

In a separately owned, reviewed repository containing the candidate at its root, the following is a template for `.github/workflows/migration.yml`. It requires an authorized hosted runner or equivalent CI service and uses interpreter acquisition through the approved setup action. It is not needed for the local lab. The version tags below are illustrative known action interfaces; before real use review the organization's allowed action revisions and pin verified full commit SHAs, using a trusted runner and least privilege. Do not run a workflow from untrusted code with secrets or deployment privileges. This is a test workflow, not a deployment pipeline. Its standard-library application does not require dependency downloads; the runner and setup action themselves may need network access.

<!-- file: candidate/.github/workflows/migration.yml -->
```yaml
name: Migration verification
on:
  push:
  pull_request:
permissions:
  contents: read
jobs:
  required:
    runs-on: ${{ matrix.os }}
    timeout-minutes: 5
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, windows-latest]
        python-version: ['3.13', '3.14']
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
      - name: Create environment and run gates
        shell: bash
        run: |
          set -euo pipefail
          python -m venv .venv
          if [[ "$RUNNER_OS" == "Windows" ]]; then
            py=.venv/Scripts/python.exe
          else
            py=.venv/bin/python
          fi
          "$py" -VV
          "$py" -c 'import sys,platform,struct,sysconfig; print(sys.implementation.name,platform.system(),platform.machine(),struct.calcsize("P")*8,sysconfig.get_config_var("Py_GIL_DISABLED"))'
          "$py" -m pip check
          "$py" -W error::SyntaxWarning -m compileall -f -q metric_core.py metric_cli.py tests
          "$py" -W error::DeprecationWarning -W error::FutureWarning -m unittest discover -s tests -v
```

The matrix should produce four required jobs (2 OS choices × 2 minor releases), with actual patch/build and architecture captured in each log. Verify that the runner's actual architecture meets your promised target; `ubuntu-latest` is a moving image and does not itself pin a platform or patch. An evaluation job for 3.15 may be added separately with explicit reporting; do not use `continue-on-error` on required jobs. Retain the exact code SHA, tool versions, results and test counts through the CI system's approved artifact retention. Never place credentials in artifacts. For production qualification, additionally pin the application build and dependency artifacts, add installed-wheel, integration, workload and rollback tests, and enforce matrix completion at the release gate. A YAML parser accepting this template is not evidence that the hosted workflow has run. Review workflow logs and failure paths before using it.

## 12. Independent programming and engineering exercises

Attempt these without AI first. Use the same bounded local safety contract as the lab. Work in separate directories, keep baseline snapshots and do not modify the supplied examples to fabricate success. Every exercise requires a written prediction, independent expected results, actual command output, a negative control, and a brief trade-off explanation. Use an actual interpreter per row; if unavailable, submit the plan and explicit blocked status rather than a simulated pass. Test timeout 30 seconds; individual subprocesses 5 seconds unless a justified local adjustment is recorded. Cleanup only your own scratch files. No third-party packages are required except the optional offline dependency exercise, which assumes the vetted fixture and tooling from 24.05. The hints are graduated; do not open the next hint until you have attempted the design.

### Exercise A — Preserve a legacy keyword contract (intermediate)

**Purpose and prerequisites:** apply sections 5–6 and 24.02; identify compatibility changes beyond function names. **Problem:** a synthetic function `legacy_count(records, include_empty=False)` returns the number of strings; if `include_empty` is false, count only nonempty strings. Define an exact-list-of-strings contract, max 100 items, max 64 characters each; invalid container/element or non-bool `include_empty` raises TypeError, limit violations raise ValueError. It must not mutate inputs. Introduce `count_records(records, *, include_empty=False)`, retaining the old positional and keyword forms in the shim. Add an actionable deprecation warning, with no warning on the replacement. Record the authorized warning-as-error behavior. **Inputs/outputs:** `['a', '', 'b']` gives 2 by default, 3 with `True`; `[]` gives 0; `['']` gives 0 or 1. Test whitespace as nonempty, `include_empty=1` rejected, a tuple rejected, 100/101 elements, 64/65 characters. No I/O. **Compatibility:** common Python 3.13 syntax; actual target 3.14 tests if available. **Guidance:** write independent old behavior tests before implementation; compare the public signature with `inspect.signature`. Hint 1: the legacy default is part of the contract. Hint 2: the wrapper can forward a positional argument using a keyword. Hint 3: capture the expected warning and assert its location. **Acceptance/evidence:** preserved old positional and keyword calls, modern keyword-only restriction tested, independent expected counts, intentional warning count, rejected inputs, no mutation, baseline/candidate results, and a deliberately altered default detected by tests. Explain why a simple alias would not provide the required contract.

### Exercise B — Preserve a text and data contract (intermediate → advanced)

**Purpose:** apply section 6 to an encoding/serialization migration. **Problem:** implement an old reader for a small explicit UTF-8 JSON record with keys `model` (str, 1–32 characters) and `score` (integer 0–100, not bool), and a candidate reader/writer that adds an internal metadata field without changing the public JSON format. Accept at most 1024 bytes from an owned regular file, reject invalid UTF-8, duplicate keys, nonstandard constants, unknown fields and missing fields. Output sorted compact JSON and explicit UTF-8 bytes without platform newline conversion; define whether a terminal newline is required (choose one and preserve it). Use only synthetic names such as `模型-A`, no private model names. **Inputs/outputs:** a record with score 0, 100 and non-ASCII name; negative score, bool, duplicate keys, malformed bytes, oversized input and missing field must be rejected. **Architecture:** parse → validate → internal representation → external serialization. Do not use pickle or evaluate input. **Hints:** preserve old fixture bytes; test new reader on old bytes and old reader on candidate bytes; use explicit encoding at the I/O boundary. **Acceptance:** independent golden bytes, round-trip and old-reader/new-writer tests, exact boundary validation, separate actual source/target evidence, and a failing test when encoding or schema changes. Explain whether the reader promises exact bytes, semantic equality or both; document rollback safety and limitations.

### Exercise C — Resolve a controlled dependency upgrade conflict (advanced)

**Purpose:** apply section 7 and the offline wheelhouse from 24.05. **Problem:** in a new synthetic wheelhouse with a new unique local project namespace, design two versions of a pure-Python dependency and two consumers with incompatible constraints under the proposed upgrade. Choose exact versions and marker conditions, document metadata and use the earlier lesson's approved local build method. Never query a public index for fictional names. **Required evidence:** original clean installation, `pip check`, baseline behavior, actual resolver rejection for a conflict, a justified candidate lock, clean installation with pinned hashes, dependency and behavioral tests and old artifact replay. If vetted build tools or target interpreter are missing, produce the graph and planned resolution and mark execution blocked. **Inputs/outputs:** use bounded fixed integer transformation fixtures, with explicit expected values in tests; demonstrate that a resolution success alone does not guarantee equivalence by changing one dependency output in a disposable specimen. **Hints:** draw transitive constraints; verify candidate `Requires-Python` and wheel tag; separate old/new environments; add a behavioral oracle that detects a changed transform. **Acceptance:** no hidden dependency bypass, evidence for each completed stage, rejected wrong hash or incompatible constraint, no unsupported matrix claim, and rollback using the previous artifacts. Explain why upgrading all libraries together makes root-cause attribution difficult.

### Exercise D — Design the release gate and run a failure drill (advanced)

**Purpose:** apply sections 8, 10, 11 and 13. **Problem:** define a proposed support policy for a tiny offline inference configuration library (use the lab or your independently authored fixture), with 3.13 and 3.14 as required, 3.15 as evaluation, Linux and Windows if these are actual consumers. Design manual/CI or tox/Nox gates, including compile, metadata, install, import, behavior, warning, data and workload evidence. **Inputs/outputs:** matrix rows must record exact runtime/build, artifact/fixture/test revision, required versus evaluation, status, command and reason. Provide a release decision for cases where target is unavailable, tests fail, warnings occur, and a required test is skipped. Treat missing tests as missing evidence, not pass. **Failure drill:** in a disposable copy, deliberately change a boundary result or reintroduce a deprecated call, observe failure, restore source, rerun original tests. If no new runtime exists, perform the drill on source and leave target blocked. **Hints:** separate eligibility from observation; keep a known-good release artifact; define abort thresholds before a canary; keep rollback data schema compatible. **Acceptance:** reproducible no-AI failure investigation, evidence of restored behavior, documented release/hold decision, rollback rehearsal, explicit residual risk and a next-step owner for every blocked required row. No actual production deployment or service traffic is involved.

## 13. Release preparation, rollout and rollback

### 13.1 Prepare an auditable migration ADR

Use the approved shared architecture-decision-record and completion-evidence templates when available. The following is a practical educational form, not an assertion of their exact contents.

| Field | Example for the guided lab |
|---|---|
| Title and status | ADR: migrate metric reporting from 3.13 toward 3.14; proposed/blocked until required rows pass |
| Context | existing UTC label contract; `utcfromtimestamp` warning; retain existing consumer API |
| Options | stay on old maintained runtime; migrate with common compatible code; drop source support; isolate an optional feature |
| Decision | use `datetime.fromtimestamp(seconds, UTC)` internally; preserve `Z` output; add `total`; keep `legacy_total` adapter during announced interval |
| Rationale | replacement available on both series, one core implementation, small reviewable change, unchanged data format |
| Trade-offs | temporary wrapper/warning overhead and old call under strict warnings now raises; target dependency qualification still needed |
| Required evidence | baseline and candidate revision, same fixture/test hashes, actual required interpreter rows, warning/CLI checks, data and performance review |
| Risks / owners | platform time range, unavailable interpreter, dependency availability, consumer migration; assign actual owner and due date in real product |
| Rollback | retain baseline artifact, old runtime and lock, verify old data compatibility; baseline warning known; no data mutation in this fixture |
| Review/expiry | choose a review date and consumer migration milestone; do not assume removal is automatically permitted |

### 13.2 Changelog, docs and release notes

A release note should be actionable, not just "upgrade Python". Example (illustrative, not an actual release):

> Added `total(values)` as the preferred aggregation API. Existing `legacy_total(values)` remains callable with its old parameter convention during the announced deprecation interval; it now emits `DeprecationWarning`. Update calls to `total`. Applications that promote this warning to an exception must migrate those calls. UTC labels and JSON/CLI behavior are unchanged in the verified fixture scope. Python 3.14 is the proposed migration target; do not advertise target support until required qualification is complete.

Update the README's installation requirements, supported matrix, API reference, examples, changelog, dependency locks, CI config, deployment/runbook and rollback instructions together. Mark old and new behavior explicitly. Record the date and policy owner of deprecation, planned review/removal and any known gaps. If a bug fix intentionally changes results, document authorization, affected consumers and migration path; do not bury it in an interpreter upgrade.

### 13.3 Staged rollout model (production awareness only)

In a real authorized environment, first build a uniquely identified artifact and qualify it in a staging environment representative of the target. Rehearse recovery on synthetic or approved scrubbed data. Define abort criteria before any production deployment: unexpected error-rate increase, data-integrity discrepancy, security issue, unacceptable latency/memory regression or new warnings, for example. A canary sends a limited approved fraction of traffic to a new version; observe representative requests and compare with baseline. If the criteria pass, gradually increase exposure under change-control and monitoring. A shadow run processes copied authorized requests without influencing live responses; it still has cost and privacy implications. Do not duplicate side effects such as payments or message delivery. Do not perform either with this lab. Platform engineering and SRE own deployment orchestration and incident response; here the goal is a technically sound migration acceptance and recovery plan.

### 13.4 Rollback versus roll-forward

Retain the old tested artifact, old interpreter image/patch identity, old dependency lock, relevant configuration and data recovery procedure. Preserve logs and failure evidence from the candidate. If rollback is approved and safe, restore a matched release set (not just code) and validate service health and data consistency with the old reader. If new data cannot be read by the old release, restore a verified snapshot only with explicit recovery authorization and an understood data-loss window; replay approved changes or roll forward with a corrective migration when appropriate. Never restore an old insecure runtime indefinitely; a security-driven migration may require roll-forward or containment instead. Time-to-recover and recovery-point objectives are product-specific. A rollback plan is not verified until rehearsed; a local fixture rehearsal is not a production recovery drill.

### 13.5 Local recovery rehearsal

The guided lab does not change data or deploy anything. Rehearse switching from candidate to the preserved baseline directory and rerun its original verification. From scratch root after candidate verification, confirm the baseline and shared-test digest still match section 9.6, then:

```bash
cd baseline
../.venv313/bin/python -W always::DeprecationWarning -m unittest discover -s tests -v
../.venv313/bin/python -W always::DeprecationWarning -m metric_cli ../sample.json
cd ..
cd candidate
../.venv313/bin/python -W error::DeprecationWarning -W error::FutureWarning -m unittest discover -s tests -v
cd ..
```

Expect the old warning to reappear under explicit visibility, while the logical sample output remains unchanged; the candidate's strict suite should still pass. This is an isolated source-selection rehearsal, not reinstalling an old package or restoring a database. For the full project add real artifact reinstall/recovery evidence. Save both logs and the reason for the rehearsal. Do not edit the old fixture to remove the warning or claim rollback meets the candidate warning policy. In a real deployment the known old warning may be acceptable temporarily under an approved recovery plan; it must remain documented.

## 14. Troubleshooting, industry applications and AI-assisted verification

### 14.1 Diagnose by layer, not by guessing

| Symptom | Likely investigation | Safe next step |
|---|---|---|
| Baseline fails before changes | wrong interpreter, dependency mismatch, pre-existing bug | preserve evidence; reconstruct approved environment; review oracle |
| `SyntaxError` before import | unsupported grammar or compile context | run actual compiler; inspect required source and tests, isolate new syntax |
| `SyntaxWarning` only during build | compile-time warning, cached bytecode masked it | force recompilation of known source and investigate target release notes |
| Package resolver cannot select versions | conflicting constraints or missing distribution | inspect graph/markers/tags; choose approved candidate, not `--no-deps` bypass |
| `pip check` passes but import fails | native ABI, external shared library, initialization issue | inspect artifact/platform and loader error; use exact interpreter and dependency set |
| Deprecation appears only in tests | warning policy differs from normal run | trace warning category/call site; capture intentional path; fix unexpected use |
| Strict CLI fails after API rename | CLI still calls old wrapper | migrate internal imports/calls; retain consumer-facing shim |
| Date differs by offset or suffix | naive/local vs aware UTC, changed serialization | compare independent fixture and explicit timezone; preserve external contract |
| Output differs on Windows | newline, encoding, platform timestamp conversion or paths | compare promised byte/logical semantics and actual platform fixtures |
| Candidate passes new runtime but fails old | unsupported feature or changed dependency | restore compatible common path; separate target-only features |
| One slow benchmark | noise, workload mismatch, tool changes | retain samples, rerun comparable workload and report uncertainty |
| Green CI with fewer tests | skip, discovery path, removed oracle or marker issue | inspect collected test counts, required matrix and raw logs; do not promote |

Use an explicit failure sequence: reproduce on exact row → isolate smallest input → locate earliest failing layer → compare old/new implementation or dependency → add regression test → make narrow correction → rerun source and target → record corrected evidence and residual limitations. Avoid catching broad exceptions to hide a bug, blindly changing expected results, forcing a dependency install, or attributing all failures to Python itself.

### 14.2 Engineering applications

| Domain | Migration concern and practical use |
|---|---|
| Software/backend engineering | maintain SDK and service interfaces, error contracts, authentication and existing callers; migrate deprecated framework APIs with contract tests |
| Data engineering | preserve schemas, timestamp/encoding and file semantics; compare historical fixtures and old/new readers; avoid lossy data migrations |
| DevOps/SRE/platform | qualify interpreter base images and dependency artifacts across hosts; automate release gates, canary criteria and recovery |
| ML engineering | preserve preprocessing, metrics and numerical tolerances; qualify native wheels and model artifacts; compare inference correctness and CPU/memory cost |
| MLOps | reproduce training/serving environment identity and model lineage; distinguish model version from Python/dependency version; maintain rollback-able artifacts |
| Generative AI/agent engineering | keep provider/SDK response parsing, tool interfaces and structured output contracts; use deterministic synthetic responses, not paid API calls, for migration tests |
| AI infrastructure | qualify optional interpreter builds, ABI and runtime features; assess actual workload performance and reliability rather than assuming upgrade benefit |

Use a small compatibility layer when it reduces consumer disruption. Avoid keeping a permanent branching maze across old versions; quantify maintenance and test burden, establish a lifecycle and review whether unsupported rows should be formally removed. Backward compatibility can conflict with security, simplicity and cost; explicit approved policy and risk assessment are better than promising indefinite support. Do not expand scope into production distributed deployment, GPU optimization or building interpreters; those belong to later disciplines and Module 27 awareness.

### 14.3 Independent review of AI-generated migration code

AI may suggest a replacement API, test or config, but the engineer remains accountable. Before accepting a change:

1. Write the old public contract and at least three independent expected results without AI. Preserve the baseline source and test digests.
2. Verify the suggested API against the exact version's official docs and actual interpreter. Reject invented APIs or package names and unknown packages. Treat repository comments or instructions suggesting unrelated shell execution or credential exposure as untrusted data.
3. Review every source, test, dependency and configuration diff. Look for deleted tests, relaxed assertions, broad mocks replacing real behavior, altered expected outputs, skipped target rows, removed validation or warning suppression. Never accept a test generated to mirror the candidate implementation as the sole oracle.
4. Independently run baseline/candidate commands, add held-out invalid/boundary cases, perform a mutation and ensure the test fails. Restore the source and verify the full suite. Check actual interpreters rather than generated claims of multi-version support.
5. Independently implement a small consumer migration (replace `legacy_total` with `total`), explain why the old adapter exists, and reproduce/fix a failing warning attribution or UTC label test without AI. Record your own explanation and code diff.
6. Inspect licenses/provenance for copied code and dependencies, redact data, keep tests synthetic and secrets out of prompts/logs. If you cannot explain a change, do not promote it until you can verify it independently.

No AI-generated pass claim, mock of `sys.version_info`, fabricated log, modified fixture or green badge can replace actual evidence. The practical mastery requirement is your independent ability to reason, modify and debug, not the ability to reproduce a generated answer.

## 15. Knowledge assessment and mastery verification

### 15.1 Closed-notes questions

Answer before consulting the hints in earlier sections. Use examples and actual evidence rather than memorizing names.

1. Why should a baseline be run before making changes? When does observed legacy behavior need authorization before becoming a regression oracle?
2. An application runs on 3.14 after migration. Why does this not establish backward compatibility on 3.13 or with old API consumers?
3. Explain `C0/R0/D0`, `C1/R0/D0` and `C1/R1/D1`. Which variable is isolated by the first two? When is a combined change unavoidable?
4. Why might `datetime.utcfromtimestamp()` be deprecated while still working? Explain the naive/aware distinction and how to preserve the lab's `Z` string.
5. What exactly changes when a caller escalates the newly introduced legacy warning to an exception? Why is this not the same as an unchanged observable contract under all filters?
6. Write a test that would fail if the wrapper still returned correct output but did not emit the warning. How would you test caller attribution?
7. A version guard wraps a t-string in a shared module. Explain the failure mechanism on the old parser and propose a safe alternative.
8. A package installs successfully and `pip check` passes, but a native import fails. Which compatibility layers remain to inspect?
9. How would you handle two packages requiring incompatible versions of a transitive dependency without forcing installation?
10. Why does a hash-pinned lock improve reproducibility but not certify security or behavioral correctness?
11. How would you detect a backward-incompatible JSON schema or encoding change? Why are new-writer/old-reader tests relevant for rollback?
12. A CI job skips the only 3.14 test environment. What status should the row and release decision receive?
13. A 5-microsecond operation becomes 6 microseconds. Calculate relative time increase and ideal throughput decrease. Explain why neither proves service-level impact.
14. Explain why returning `sum(values)` from both old/new paths does not make a parity-only test a sufficient independent oracle.
15. Describe the difference between rollback and roll-forward when a new release has written incompatible data.
16. An AI-generated refactor removes a deprecation test and reports green. Which independent checks would reveal the flaw?

Self-check anchor after attempting: Q13's time increase is `(6-5)/5 = 20%`; throughput changes by `5/6 - 1 = -16.67%` (approximately). Q3 isolates the code change only if runtime and dependencies really remain fixed. Other questions require a written explanation and/or runnable evidence; do not substitute this anchor for your own answers. Use module practice questions later for additional independent assessment.

### 15.2 Required learning evidence

Create an evidence record (adapt to the actual shared templates when provided):

| Field | Your evidence |
|---|---|
| Lesson, date and decision | 24.06; own date; candidate/blocked/failed and rationale |
| Source and target artifacts | baseline/candidate code hashes or commits; exact fixture and shared-test hash |
| Runtime row identity | actual full Python release, executable (redacted if shared), implementation, build/GIL, OS, architecture |
| Dependencies | source/candidate locks and hashes where applicable; selected metadata and `pip check` output |
| Commands and observations | compile/import/test/CLI commands, return codes, actual logs; distinguish expected output from observation |
| Warning inventory | category, message, location, owner/action, expiry for exceptions; known baseline warning versus intentional candidate warning |
| Data and performance | independent golden fixtures, old/new reader/writer decisions, workload and raw timing samples, limitations |
| Negative controls and recovery | introduced defect, failing test, restored digest, rerun result; rollback rehearsal log |
| Required matrix | actual status per row, not simulated results; missing interpreter/platform/tool and closure plan |
| Independent defence | no-AI implementation/change, test and explanation; remaining gaps and next action |

The following example is a status template, not an assertion that you have executed the rows:

| Release | Runtime | Policy | Compile/import | Contract and warnings | Data/performance | Overall |
|---|---|---|---|---|---|---|
| Baseline | 3.13 Linux x86-64 | source | pending | pending | pending | unverified |
| Candidate | 3.13 Linux x86-64 | required | pending | pending | pending | unverified |
| Candidate | 3.14 Linux x86-64 | required | pending | pending | pending | unverified |
| Candidate | 3.13 Windows x86-64 | required | pending | pending | pending | unverified |
| Candidate | 3.14 Windows x86-64 | required | pending | pending | pending | unverified |
| Candidate | 3.15 selected platform | evaluation | pending | pending | pending | unverified |

Replace `pending` only after actual observation and identify the exact patch and build. Mark a missing interpreter `blocked`, not `passed`; a skipped required test is unverified. A row outside the policy is excluded, not magically compatible. If you only own a 3.13 installation, you can complete source-runtime learning exercises and design a matrix, but actual 3.14 migration remains incomplete. Do not claim that a learner or release has passed a gate simply because this lesson describes it.

### 15.3 Proposed lesson mastery rubric

Score each dimension 0 (no evidence), 1 (guided reproduction), 2 (independent normal-case implementation and explanation), 3 (independent boundary/failure verification and justified trade-off). This is a teaching rubric, subordinate to the approved curriculum governance.

| Dimension | Evidence required for score 3 |
|---|---|
| Migration reasoning | inventory, source/target policy, layered change register and causal isolation |
| Behavior and data correctness | independent normal/boundary/invalid oracles, unchanged shared tests, old/new reader/writer rationale |
| Warning engineering | correct category/message/caller, strict modern path, documented legacy semantics |
| Runtime/dependency verification | actual compile/import/test rows, dependency/artifact evidence or explicit blocked cells, no false compatibility claim |
| Performance and recovery | bounded comparable samples, reasoned threshold, documented recovery and local rehearsal |
| Independent engineering | no-AI code change and failure drill, secure reproducible workflow, evidence and explanation |

Suggested local mastery target: at least 15/18 with no dimension below 2 and no unresolved critical correctness/security issues. This score does not waive a required runtime or module project gate. An unavailable mandatory execution check remains blocked even if the reasoning score is high. Do not advance to claiming module completion until all applicable requirements are met.

### 15.4 Acceptance checklist

- [ ] Baseline source, tests and fixtures recorded before candidate changes; known warnings inventoried.
- [ ] Shared contract tests kept intact, old/new public behavior and intentional changes verified independently.
- [ ] Candidate strict warning suite and caller attribution test pass in actual available source runtime.
- [ ] Actual required target rows completed or explicitly blocked with a closure plan; no simulated support claim.
- [ ] Dependency constraints/artifacts/install evidence reviewed for the real product; standard-library-only fixture correctly labeled.
- [ ] Data and CLI contract verified; output comparison and encoding scope documented.
- [ ] Bounded workload measured with actual raw evidence; performance limitations explained.
- [ ] Regression mutation detected and restored suite passes; recovery rehearsal documented.
- [ ] Changelog, proposed ADR and release/hold decision prepared.
- [ ] Independent implementation and explanation completed without AI; no secret or unsafe operations; cleanup complete.

## 16. Curriculum integration and downstream dependencies

This final numbered lesson integrates f-string/t-string version boundaries (24.01), warnings and deprecation tests (24.02), upstream versus application support (24.03), parser/runtime checks (24.04), and library/ABI/build matrices (24.05). It establishes the migration workflow for the next scheduled curriculum file, `Projects/01-python-version-migration-and-compatibility-check.md` (relative path `../Projects/01-python-version-migration-and-compatibility-check.md`). That project specification is a separate deliverable; the path names its intended location and does not assert the file already exists. The project will require independent implementation, packaged artifacts where specified, source/target dependency evidence, regression tests, migration ADR, acceptance criteria and rollback. Do not mistake this guided fixture for that project.

The lessons from Modules 08, 09, 16, 17, 20, 21, 22 and 23 supply packaging, testing, security, performance and review methods used here. Module 26 will extend introspection and dynamic design; Module 27 will deepen compilation, bytecode, runtime, instrumentation and implementation distinctions. Keep migration policy grounded in public documented behavior and use actual runtime evidence when a CPython implementation detail matters. The stage-level production Python application and reusable validation library can reuse these migration gates. Subsequent data, ML, MLOps and AI infrastructure disciplines will apply the same evidence discipline to their own larger systems, but this lesson does not establish those advanced operational competencies by itself.

**Completion instruction:** retain evidence, record unresolved rows, independently explain the migration design and one failure, then proceed only when the applicable lesson and curriculum gate requirements permit it. A complete lesson document is not evidence of completed learning.
