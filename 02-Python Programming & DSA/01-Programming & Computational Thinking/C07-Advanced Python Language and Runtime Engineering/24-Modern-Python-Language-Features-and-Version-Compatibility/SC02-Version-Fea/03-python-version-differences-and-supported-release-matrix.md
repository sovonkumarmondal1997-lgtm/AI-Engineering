# 03 — Python Version Differences and Supported Release Matrix

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C07-Advanced Python Language and Runtime Engineering  
**Module:** 24-Modern-Python-Language-Features-and-Version-Compatibility  
**Subcategory:** SC02-Version-Feature-and-Runtime-Compatibility  
**Lesson:** 24.03 | Core

## 1. Purpose, prerequisites and learning contract

Suppose your team ships an inference-configuration library used by three services. One runs Python 3.13, another wants to migrate to 3.14, and a third is evaluating 3.15. Your library passes all tests on your laptop. Can the team safely promise that all three services will work?

Not yet. You need to know which Python versions are maintained, what changed between them, which features your source code requires, which runtime and dependencies the services actually use, and which configurations have been verified. A version number is a useful identifier; it is not a certificate of correctness.

This lesson develops **version-aware engineering judgment**. You will learn to read release information, inspect runtimes, distinguish documented support from tested behavior, choose a defensible release policy and produce a supported-release matrix. The result will be used as the planning input for syntax verification (24.04), full dependency/runtime compatibility (24.05), and migration (24.06).

### 1.1 Learning outcomes

By the end, you should independently be able to:

- Explain the major, minor and micro components of a Python version, as well as pre-release identifiers.
- Describe development, pre-release, bug-fix, security-only and end-of-life phases; locate current release status and patch releases.
- Identify language, library, behavior and implementation changes using version-specific release notes and PEPs.
- Correctly inspect the running language version, implementation, implementation version, interpreter executable and platform.
- Compare structured versions and explain why a numerical floor is not a complete release policy.
- Distinguish upstream maintenance, package metadata, application policy, environment eligibility and execution evidence.
- Build a dated, bounded support policy and a matrix with explicit unknown and blocked cells.
- Explain when selecting a mature supported release rather than the newest release is justified, and how to revisit that decision.
- Produce a reproducible environment record, tests, and a short architecture decision record (ADR), without depending on AI-generated conclusions.

### 1.2 Prerequisites and entry checks

| Prior curriculum owner | What you should be able to do | Entry check / remediation |
|---|---|---|
| Modules 02, 04, 05 | Tuples, comparisons, functions, conditionals, dictionaries | Explain why `(3, 9) < (3, 13)`; revise tuples and comparison rules if needed |
| Module 06 | Exceptions and explicit input validation | Write a function rejecting a negative integer and a Boolean masquerading as an integer |
| Module 08 | Imports, virtual environments, dependency versions | Identify the executable actually running a script; revise `venv` and environment selection |
| Modules 09, 20 | Unit tests, test boundaries, CI matrices | Write a failing assertion for an excluded value; explain why testing one row is insufficient |
| Modules 16, 22 (initial concepts) | Public contracts, version constraints, packaging | Explain difference between installed dependency and supported dependency |
| Lessons 24.01–02 | f-/t-string availability; warnings and deprecation | State why t-string syntax cannot be parsed by 3.13; distinguish deprecated from removed |

Try the entry checks without AI. Remediate a failed item in its owning module instead of copying a solution. You do not need to know compiler construction, wheel internals or the CPython evaluation loop for this lesson.

### 1.3 Study sequence and setup

Read Sections 2–10, predict and run the examples, then complete the guided lab and independent exercises. Suggested allocation: 3–4 hours, adjustable after prerequisite checks. This is a planning estimate, not a mastery requirement.

Use a local scratch workspace, CPython 3.13 (a current maintained patch from a trusted source for new environments), an editor and terminal. All required lab code uses the standard library and is designed to parse on 3.13. Optional `packaging` examples require the already installed, vetted `packaging` distribution; do not install it solely to fill a test cell. Actual 3.14/3.15 runtimes are needed to verify those rows; if not available, mark them blocked. No obsolete interpreter or production credentials are needed. Use synthetic fixtures only. The examples are independent unless a filename is specified; expected outputs are learning oracles, not your own observed evidence.

Run `python -VV` first and use the explicit executable for later commands. The lab does not download interpreters, change your system Python, publish packages, inspect secrets, or automatically launch arbitrary binaries. Use a disposable workspace on an owned computer, preferably a dedicated virtual environment. Never copy environment paths or raw logs containing personal information into a public report.

## 2. What is a Python release version?

A release is a distributed revision of an implementation of the Python language and its accompanying libraries/tools. The language specification defines behavior; CPython is the reference implementation, and other implementations can implement the same language with different execution strategies and release cycles.

### 2.1 Three numeric components

Consider `3.14.11`:

```text
3        . 14          . 11
major      minor         micro (patch)
```

| Component | Meaning in Python's release process | Example of a change |
|---|---|---|
| Major | Broad language generation | Python 2 to Python 3 involved substantial incompatibilities |
| Minor | Feature-release series | Python 3.13 to 3.14 introduces features, library changes and removals |
| Micro | Revision within one minor series | Python 3.14.10 to 3.14.11 delivers maintenance changes |

A minor number is not a decimal fraction. 3.10 follows 3.9; 3.15 follows 3.14. Python's release numbering should not be treated as a strict guarantee of Semantic Versioning for all APIs. Minor releases can remove previously deprecated APIs. Micro releases generally aim to preserve public behavior while correcting defects, including security defects. A bug fix can still break code that depended on an unintended behavior, an undocumented attribute, a binary artifact assumption or vulnerable input handling.

A library's own release version is separate from the Python version: `inference-config 1.4.0` might support Python 3.13 and 3.14. Changing the library to 1.5.0 does not itself upgrade Python.

### 2.2 Release candidates and final releases

| Illustrative label | Meaning |
|---|---|
| `3.16.0a1` | First alpha of the 3.16.0 release |
| `3.16.0b2` | Second beta |
| `3.16.0rc1` | First release candidate |
| `3.16.0` | Final feature release |
| `3.16.1` | Subsequent micro release |

These labels illustrate ordering, not a claim that the listed builds have been published. Alpha versions are for early experimentation. Beta versions help stabilize an upcoming release after feature freeze. Release candidates are intended to be close to final but can still change. A final release is the starting point of ordinary stable-series support. A development build may also carry additional build identifiers. Do not parse arbitrary build strings with a home-grown splitter and assume every version is stable.

Release maturity and lifecycle status are different: 3.10.0 is final, but the 3.10 series is no longer maintained upstream at the date of this lesson. A 3.16 alpha might be newer but not a supported production release.

### 2.3 Structured comparisons

**Example E01 — numbers versus text.** Predict each result before running.

```python
assert "3.9" > "3.13"  # lexicographic ordering; not version ordering
assert (3, 9) < (3, 13)
assert (3, 13, 5) < (3, 13, 18)
assert (3, 13, 100) < (3, 14, 0)
print("Numeric version comparisons passed")
```

Tuples compare corresponding elements from left to right. The first unequal element determines the ordering. In the first tuple comparison, the majors match and 9 is less than 13. Patch 100 of one series is still below the next minor series. The textual comparison uses the character `9` rather than the integer nine; it is the wrong tool for version ordering.

Do not turn version strings into floats: `float("3.10") == float("3.1")`, even though Python 3.10 and 3.1 are different release series. Do not use a naive tuple of strings for the same reason. For Python's runtime, use `sys.version_info`; for package distribution versions and constraints, use a standards-aware packaging parser rather than inventing a version algorithm (Section 8).

## 3. Python release lifecycle and maintenance policy

### 3.1 From a feature idea to end of life

A release series travels through multiple phases, while the development branch for the next series moves forward independently.

```text
Development (new features, alpha milestones)
          |
          v
Pre-release (beta, release candidates; stabilization)
          |
          v
First final feature release (3.x.0)
          |
          v
Bug-fix maintenance (defects + security fixes; binary releases normally available)
          |
          v
Security-only maintenance (security fixes; irregular source releases)
          |
          v
End of life (no further upstream maintenance of the series)
```

The current annual cadence, described by PEP 602, generally delivers a new feature series in October. The overall upstream support period is typically around five years from the initial final release. Starting with 3.13, the intended ordinary bug-fix phase is about two years, followed by about three years of security-only updates; older series used about 18 months of bug-fix support. Release managers can adjust dates and schedules. The actual status table and series schedule outrank a calculation based on those rules. A release being designated final does not mean its entire series is still maintained.

| Phase | What engineering teams should do |
|---|---|
| Development / pre-release | Run exploratory tests in isolation if useful; report incompatibilities; do not count as stable production support |
| Bug-fix | Track patches, review release notes and test artifacts; consider as a candidate for new deployments |
| Security-only | Track security patches and vendor availability; plan migration before support ends; do not expect regular general fixes |
| End of life (EOL) | Do not start ordinary new deployments; assess exposure, inventory affected systems, migrate or apply an explicitly authorized, time-limited vendor-supported exception |

During security-only maintenance, the upstream project normally provides source releases as needed, not the usual new binary installers. A Linux distributor, cloud provider or commercial vendor may build and backport fixes under a different contract. A vendor-maintained runtime must be identified by its actual distribution, build, advisories and support end date; the same Python version string alone cannot establish its patch status.

### 3.2 Why EOL is an engineering risk

End of life does not mean the interpreter suddenly stops executing. It means the upstream series no longer receives normal maintenance, including future security fixes. Consequences can include vulnerabilities without upstream patches, dependencies dropping support, unavailable build artifacts, incompatibility with new OS releases, and contractual or audit failures. Reproducibility also degrades as old build tools and dependencies disappear.

A private network or passing test suite does not prove an unsupported runtime is safe. A vendor exception needs documented remediation controls, a named owner, a migration plan, review dates and an expiry. Do not download unofficial legacy binaries just to reproduce an exercise. Do not confuse the end of support of a Python branch with that of an application, operating system or library.

### 3.3 Patch selection and maintenance

A current minor branch can still contain old, vulnerable micro releases. For example, having `3.13.5` installed does not establish that you have all current 3.13 security fixes. A production patch policy specifies how patches are acquired, verified, tested, deployed and tracked. A permitted range such as `>=3.13,<3.15` is not a patch-management policy. Pin actual deployment artifacts, follow relevant advisories, test the replacement and retain a recoverable prior approved artifact. An application library may declare a broad metadata range while deployments pin a narrower version and build.

## 4. Current upstream supported-release matrix

### 4.1 Dated lifecycle snapshot

**Snapshot date: 13 December 2026.** This table describes the upstream CPython release series, not verified support by this course's specimen library. The first-release dates are historical; future EOL months are scheduled and may change. Refresh the table at each release-policy review.

| Python series | First final release | Upstream status on snapshot date | End of upstream support |
|---|---|---|---|
| 3.16 (development) | 2027-10-06 (planned) | Feature development; not a stable series | 2032-10 (planned) |
| 3.15 | 2026-10-09 | Bug-fix | 2031-10 (scheduled) |
| 3.14 | 2025-10-07 | Bug-fix | 2030-10 (scheduled) |
| 3.13 | 2024-10-07 | Security-only | 2029-10 (scheduled) |
| 3.12 | 2023-10-02 | Security-only | 2028-10 (scheduled) |
| 3.11 | 2022-10-24 | Security-only | 2027-10 (scheduled) |
| 3.10 | 2021-10-04 | EOL | 2026-10-01 |
| 3.9 | 2020-10-05 | EOL | 2025-10-31 |
| 3.8 | 2019-10-14 | EOL | 2024-10-07 |
| 3.7 | 2018-06-27 | EOL | 2023-06-27 |
| 3.6 | 2016-12-23 | EOL | 2021-12-23 |
| 3.5 | 2015-09-13 | EOL | 2020-09-30 |
| 3.4 | 2014-03-16 | EOL | 2019-03-18 |
| 3.3 | 2012-09-29 | EOL | 2017-09-29 |
| 3.2 | 2011-02-20 | EOL | 2016-02-20 |
| 3.1 | 2009-06-27 | EOL | 2012-04-09 |
| 3.0 | 2008-12-03 | EOL | 2009-06-27 |
| 2.7 | 2010-07-03 | EOL | 2020-01-01 |
| Earlier 2.x and 1.x | Historical | EOL | Historical; not relevant to a modern support policy |

There are five stable upstream-maintained minor series at the snapshot: 3.11 through 3.15. The Developer’s Guide describes the future 3.16 branch as feature development, while the downloads page groups it under pre-release; neither designation is stable production support. The Python 3.15.3 and 3.14.11 maintenance releases were announced on 8 December 2026. Do not infer the latest patch in every other series from this table, and do not select an installer from a stale screenshot. Read the current release listings and security advisories before obtaining a runtime.

### 4.2 How to read official release information

Use these operational entry points:

- [Python Developer's Guide — status of versions](https://devguide.python.org/versions/): current branch phase and support dates.
- [Python downloads](https://www.python.org/downloads/): release files, patch releases, source and binary distribution information.
- [Documentation by version](https://www.python.org/doc/versions/): select the actual interpreter series and patch documentation where available.
- [Python Enhancement Proposals](https://peps.python.org/): specifications, motivations and release schedules.

For a release decision, record the review date, branch, phase, scheduled EOL, exact candidate artifact, source page, and outstanding checks. The stable branch table tells you the state of the series; the patch release page tells you what was published. A historical What’s New document may describe its own series as the latest release even after a newer series exists. A PEP may retain a planned date that was subsequently adjusted. Use the latest applicable official release announcement and live status table to resolve conflicts; preserve the dated evidence instead of silently choosing the most convenient date.

**Practice prompt:** Find the schedule PEP for your planned target series, read the actual final-release announcement, and compare the planned EOL month with the current status table. If a source cannot be reached, mark the lookup unverified; do not fabricate dates.

### 4.3 Support horizon as a decision constraint

Suppose a service needs at least 24 calendar months of upstream security support from December 2026. Using scheduled months only, a 3.13 horizon to October 2029 is `(2029 - 2026) * 12 + (10 - 12) = 34` months. 3.11's October 2027 horizon is 10 months. The first satisfies this simplified requirement; the second does not. This is month-level planning, not a precise deadline or guarantee.

**Example E02 — month-granularity horizon.**

```python
def months_until(start_year, start_month, end_year, end_month):
    return (end_year - start_year) * 12 + end_month - start_month


assert months_until(2026, 12, 2029, 10) == 34
assert months_until(2026, 12, 2027, 10) == 10
assert months_until(2026, 12, 2026, 10) == -2
```

The function assumes valid integer calendar components; it is not a calendar-date validator. A negative number indicates a past month. Use exact official dates when a precise cutoff is required. Set an earlier internal migration deadline with a safety buffer, rather than waiting until EOL. If a vendor has a separate support horizon, evaluate it separately.

## 5. PEPs, release notes and compatibility changes

A Python Enhancement Proposal (PEP) is a design, specification, process or informational document. It can explain motivation, alternatives, semantics and compatibility considerations. A PEP's number is an identifier, not the release version. Read its status and target version, then confirm what actually shipped in the release-specific documentation. A draft is not an implemented guarantee; a final PEP is not automatically proof that an optional runtime capability is enabled everywhere. Process PEPs such as 387 and 602 describe project practices, not your library's own policy.

### 5.1 Classify the change before choosing a response

| Change layer | Example | Typical failure or impact |
|---|---|---|
| Grammar / syntax | t-string literal on 3.13 | `SyntaxError` before code runs |
| Language semantics | Deferred annotation evaluation | Reflection sees different timing or behavior |
| Standard library addition | `tomllib` on a version before 3.11 | Import unavailable unless an explicit compatible alternative exists |
| Standard library removal | `imghdr` in 3.13 | Import failure for code expecting the old stdlib module |
| Default behavior | UTF-8 mode by default in 3.15 | Implicitly decoded legacy text may differ or fail |
| Interpreter/build feature | Free-threaded CPython | Different extension compatibility and concurrency assumptions |
| Dependency/tooling | A package drops an older Python series | No compatible distribution, resolver failure or failed tests |
| Performance implementation | Interpreter specialization | Different warm-up, memory or throughput behavior; not automatically faster for a particular workload |

A feature can be available in one version, changed in another and removed in a later version. A successful import is not proof that all behavior is preserved. Distinguish the initial introduction from later expansion. For example, f-strings are available from 3.6; the grammar changes in 3.12 allow forms that earlier versions reject.

### 5.2 Selected feature and behavior timeline

This is a selective engineering map, not an exhaustive changelog. A version below is the introduction or transition for the specified feature, not a recommendation to install that release. Optional CPython features depend on build and platform.

| Version | Selected introduction / transition | Engineering consequence |
|---|---|---|
| 3.6 | F-strings (PEP 498) | Ordinary modern interpolation; later grammar changes separate |
| 3.10 | Structural pattern matching (PEP 634); `zip(strict=True)` (PEP 618) | New syntax or API may exclude older parsers or builtins |
| 3.11 | Exception groups and `except*` (PEP 654); `tomllib` (PEP 680); adaptive interpreter specialization (PEP 659) | New error-handling and configuration APIs; implementation optimization is version-specific |
| 3.12 | F-string grammar (PEP 701); generic/type alias syntax (PEP 695); `distutils` removed | Audit modern syntax and legacy build tooling |
| 3.13 | `warnings.deprecated` (PEP 702); `locals()` semantics (PEP 667); legacy modules removed (PEP 594); experimental optional free-threaded CPython | Warning tests, reflection assumptions, removed imports and build-specific compatibility |
| 3.14 | T-strings (PEP 750); deferred annotations (PEPs 649/749); standard library subinterpreters (PEP 734); supported optional free-threaded CPython | Parser floor, annotation introspection behavior, isolation and extension constraints |
| 3.15 | Default UTF-8 mode (PEP 686); new language/stdlib capabilities | Audit implicit encoding and retest serialization/configuration paths |

For 3.15 UTF-8 mode, the default is configurable; `-X utf8=0` or `PYTHONUTF8=0` can disable it. Explicit encodings are the better contract for known file formats. Do not promise all Python processes use UTF-8 regardless of configuration, nor assume a legacy dataset already uses UTF-8.

### 5.3 Reading a What's New page as an engineer

For a 3.13 → 3.14 upgrade, read 3.14's What's New, especially changes to language semantics, new and removed library APIs, deprecations, porting notes, and implementation/build changes. For a 3.12 → 3.15 migration, read all three intervening releases (3.13, 3.14, 3.15), then patch-level changes and advisories for the actual artifacts. Looking only at the destination may miss an API removed in an intermediate series.

Turn each relevant item into an investigation record:

| ID | Change | Does our code depend on it? | Test / decision |
|---|---|---|---|
| C01 | Removed `imghdr` | Image type detection in legacy ingestion? | Inspect actual imports; select vetted replacement if used; characterize accepted formats |
| C02 | New t-string syntax | Optional presentation renderer? | Keep it out of 3.13 common source; evaluate separately on 3.14+ |
| C03 | UTF-8 default | File reads without explicit encoding? | Test real-format synthetic bytes; specify encoding at boundary |
| C04 | Deferred annotations | Framework consumes function annotations? | Test supported framework introspection APIs on actual target |
| C05 | Optional free-threaded build | Native inference dependencies? | Verify build-specific artifacts and behavior before support |

These are candidate investigation entries for a hypothetical library, not findings about any real repository. A search finding zero direct imports does not exclude transitive dependency use. A PEP's design rationale may not capture subsequent fixes, so confirm release documentation and test behavior.

## 6. Runtime inspection: what is actually running?

### 6.1 Language version and implementation version

Use `sys.version_info`, not a substring of `sys.version`, to make runtime version decisions.

| Field | Example value | Meaning |
|---|---|---|
| `sys.version_info.major` | `3` | Major language generation |
| `.minor` | `13` | Feature series |
| `.micro` | `5` | Micro release |
| `.releaselevel` | `'final'` | `'alpha'`, `'beta'`, `'candidate'`, or `'final'` |
| `.serial` | `0` | Sequence number within release level (normally zero for final CPython) |

`sys.implementation.name` identifies the interpreter family (for example, `cpython` or `pypy`). `sys.implementation.version` describes the implementation's own version, which is the same as the language version for CPython but need not be for another implementation. `platform.python_implementation()` provides a display-oriented name. An implementation can conform to a Python language series while using different bytecode, garbage collection, memory allocation, native-extension compatibility and optimization mechanisms.

**Example E03 — runtime identity.**

```python
import platform
import sys

v = sys.version_info
print("Language:", v.major, v.minor, v.micro, v.releaselevel, v.serial)
print("Implementation:", sys.implementation.name)
print("Implementation version:", tuple(sys.implementation.version))
print("Display version:", platform.python_version())
print("Platform:", platform.system(), platform.machine())
print("Executable:", sys.executable or "unavailable")
assert tuple(v[:2]) == (v.major, v.minor)
```

On a CPython 3.13.5 final runtime, the language row should include `3 13 5 final 0`; platform and executable vary. Print the executable locally to resolve PATH and environment confusion; redact personal path segments before sharing. `sys.executable` may be empty or unavailable in unusual embedded configurations, so do not blindly run it.

`sys.version` and `python -VV` provide readable build information (useful in a reproducibility log). `sys.hexversion` is a documented encoded version integer; prefer structured fields for readable policy checks. `sys.implementation.cache_tag` is an import-cache naming tag, not a complete ABI or compatibility declaration. Do not infer platform support solely from a cache tag.

**Example E04 — compare the floor and check final status.**

```python
import sys

series = sys.version_info[:2]
meets_floor = series >= (3, 13)
is_final = sys.version_info.releaselevel == "final"
print("At least language series 3.13:", meets_floor)
print("Final language release:", is_final)
```

This checks a numeric series floor, not an approved platform or actual feature. A future 3.16 development interpreter might pass the floor even though it is not stable. If policy requires a stable release, check the release level explicitly. If the tested policy also has a maximum series or exact allowlist, enforce that separately. Avoid `sys.version_info >= (3, 14, 0, 'final', 0)` as a generic ordering of release levels: the strings are compared lexicographically, not by a release-stage ordering.

### 6.2 Environment selection and reproducibility

A computer can have several Python installations. `python`, `python3`, an IDE, a notebook kernel and CI may select different executables. A virtual environment is built on an existing interpreter, so creating a 3.13 virtual environment does not install 3.14. Recreate environments for new series instead of copying virtual environments across interpreter or machine boundaries.

**Example E05 — inspect environment, build and runtime flags.**

```python
import sys
import sysconfig

print("Virtual environment indicator:", sys.prefix != sys.base_prefix)
print("Build flag (CPython, where defined):",
      sysconfig.get_config_var("Py_GIL_DISABLED"))
probe = getattr(sys, "_is_gil_enabled", None)
print("Runtime GIL enabled:", probe() if callable(probe) else "unknown")
print("UTF-8 mode:", sys.flags.utf8_mode)
```

`sys.prefix != sys.base_prefix` is a standard `venv` indicator in normal execution, not a detector for every environment manager or embedded runtime. The GIL flag is a CPython-specific build setting; a free-threaded-capable build may still have the GIL enabled at runtime. The private, version-dependent probe is optional and its availability must not be assumed on other implementations. An absent probe is unknown, not `False`. ABI tags and optional build behavior are handled in 24.05 and Module 27.

**Local terminal inspection (no installs):**

```bash
python -VV
python -c "import sys; print(sys.executable); print(sys.implementation.name, sys.version_info)"
python -m pip --version
```

On Linux/macOS, `command -v python3.13` can help locate an existing interpreter; on Windows PowerShell, `Get-Command python -All` and, if installed, `py -0p` can help identify runtimes. These are discovery aids, not support checks. `python -m pip` binds pip invocation to that interpreter; if pip is absent, record it instead of silently installing tools. On Windows use a verified absolute path and PowerShell's call operator `&` if needed. Do not publish personal paths.

A CI record should contain interpreter implementation, full language/implementation version, build flags where relevant, OS and architecture, executable identifier (redacted or relative), dependency lock identifier, source commit, commands and actual exit status. Module 27.08 expands diagnostic tooling. This lesson needs only enough identity to make a release decision reproducible.

## 7. Version-specific behavior: controlled experiments

These examples connect the version timeline to observable behavior. A version inspection is a starting point; later lessons deepen actual syntax and compatibility verification. Do not substitute a simulated runtime for a real one.

### 7.1 Library additions and removals

**Example E06 — a standard-library feature available from 3.11.**

```python
import tomllib

config = tomllib.loads('model = "demo"\nbatch_size = 8\n')
assert config == {"model": "demo", "batch_size": 8}
print(config)
```

This fixed TOML string is decoded into a dictionary by `tomllib.loads`. The example does not claim that arbitrary untrusted TOML is safe or bounded. Earlier Python versions cannot rely on the standard-library module. If supporting such a series is necessary, consider a vetted compatible backport with a documented dependency constraint and actual tests, not an arbitrary import selected by input.

**Example E07 — module discovery is narrower than compatibility.**

```python
import importlib.util

for module in ("tomllib", "imghdr", "distutils"):
    found = importlib.util.find_spec(module) is not None
    print(module, found)
```

In CPython 3.13 the standard library contains `tomllib`, but no longer contains `imghdr` or `distutils`. Your environment may nevertheless provide a third-party module of the same name. `distutils` can, for example, be supplied by packaging tooling. The experiment reports discoverability on the current import path, not standard-library provenance, successful import or functional support. Restrict discovery to trusted fixed module names; imports and custom discovery hooks can have side effects. Never use presence of `distutils` as evidence that 3.12+ still ships it in the standard library. PEP 594 deprecated `imghdr` in 3.11 and removed it in 3.13; `distutils` was removed in 3.12 following PEP 632. Do not install unreviewed replacements to suppress import errors.

### 7.2 Default behavior and explicit data contracts

**Example E08 — predictable decoding across environments.**

```python
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / "sample.txt"
    path.write_bytes(b"caf\xc3\xa9\n")
    text = path.read_text(encoding="utf-8")
    assert text == "caf\u00e9\n"
    assert path.read_text(encoding="latin-1") != text
print("Explicit encoding contract verified")
```

The byte sequence is held constant. UTF-8 decodes `c3 a9` into one character, `é`; Latin-1 decodes those bytes into two characters. Both decodings can succeed while producing different text. That is why a successful migration without exceptions is not necessarily correct. Test the actual intended file encoding, including malformed bytes, rather than choosing an encoding simply because it does not raise an error. The context manager cleans up the temporary directory. This demonstrates a portable contract, not a measurement of 3.15 default behavior on a 3.15 interpreter.

### 7.3 Changes in grammar and release floors

The following fixed source snippets are data for the current compiler. They are not executed. Treat `compile` as a local syntax/compilation probe; it neither changes the current Python version nor verifies all runtime behavior.

**Example E09 — compile controlled source only.**

```python
samples = {
    "ordinary f-string": 'f"score={0.875:.1%}"',
    "same quote f-string": 'f"{ {"key": 3}["key"] }"',
    "template string": 't"hello {name}"',
}
for label, source in samples.items():
    try:
        compile(source, "<lesson-sample>", "eval")
    except SyntaxError:
        print(label, "rejected")
    else:
        print(label, "compiled")
```

Expected on 3.13: the first two compile, and the last is rejected. On 3.14+ all three should compile according to the documented syntax. The latter is an expectation until executed there. Even if the third sample compiles, running it would require a bound `name`. This is a direct example of compilation acceptance not establishing execution success.

A guard such as `if sys.version_info[:2] >= (3, 14)` in a module does not generally protect unsupported literal syntax inside that module: the parser must accept the source before the branch is evaluated. Use syntax compatible with the minimum supported series in shared source and keep optional demonstrations isolated. File 24.04 owns the systematic treatment of version-specific compilation and import boundaries.

## 8. Package metadata, tooling and version constraints

### 8.1 A distribution has its own compatibility declaration

A project's `Requires-Python` metadata constrains candidate interpreter versions during package selection. In a `pyproject.toml` project metadata section, `requires-python` specifies that constraint. For example, the following is a metadata excerpt for an imaginary package; it is not a complete build configuration and is not intended for publication.

```toml
[project]
name = "inference-config-local"
version = "0.1.0"
requires-python = ">=3.13,<3.15"
```

This declares a numeric range whose lower bound includes 3.13.0 and upper bound excludes 3.15.0. It does not promise all patches, builds, operating systems and dependency combinations have been tested. Python packaging uses standardized version-specifier rules, including pre-release handling, rather than a simple numeric comparison on strings. Do not rely on package metadata as the only place to enforce an explicitly final-only or implementation-specific policy. A candidate resolver may have additional rules, and source execution outside an installer can bypass metadata altogether.

A broad library constraint such as `>=3.13` may be intentional for future adoption, but must not be described as evidence of verified support for all future versions. For a bounded deployment-oriented example, `>=3.13,<3.15` expresses the planned stable minor series while the policy and matrix document exact tested rows. A project can choose an open upper bound for a reusable library to avoid unnecessarily blocking future resolution, or a justified upper bound for a controlled application; neither approach removes the need for testing and review. Don't use broad exclusions simply because a runtime hasn't been tried without considering library consumer needs.

### 8.2 Optional standards-aware example

**Example E10 — package version ordering and specifiers.** If the vetted `packaging` library is already present, run this in its environment. Otherwise record the optional demonstration as blocked; the remaining lesson does not require it.

```python
from packaging.specifiers import SpecifierSet
from packaging.version import Version

assert Version("3.13.0rc1") < Version("3.13.0")
assert Version("3.9") < Version("3.13")
allowed = SpecifierSet(">=3.13,<3.15")
assert allowed.contains("3.13.5")
assert allowed.contains("3.14.11")
assert not allowed.contains("3.12.9")
assert not allowed.contains("3.15.0")
assert not allowed.contains("3.14.0rc1", prereleases=False)
print("Specifier checks passed")
```

`Version` orders normalized distribution-style versions according to packaging rules. Invalid strings raise `InvalidVersion`; malformed constraints raise `InvalidSpecifier`. `SpecifierSet.contains()` evaluates membership, and its `prereleases` argument controls pre-release consideration. It is not the pip resolver, which also considers candidate availability and other metadata. Use `sys.version_info` for live interpreter inspection instead of assuming `Version` parses a whole `sys.version` build string. Never treat example versions as assertions that these exact patches are all approved for deployment.

### 8.3 Discover installed tooling without changing it

**Example E11 — metadata and import-name distinction.**

```python
from importlib.metadata import PackageNotFoundError, metadata, version

for distribution in ("pip", "pytest", "packaging"):
    try:
        installed = version(distribution)
        constraint = metadata(distribution).get("Requires-Python")
    except PackageNotFoundError:
        print(distribution, "not installed")
    else:
        print(distribution, installed, constraint or "not declared")
```

A distribution name is the installed project identifier; an import name may differ. A missing metadata field does not establish unlimited compatibility. An installed distribution's constraint is evidence about what that distribution declares, not about every available version of that project or every transitive dependency. Avoid dumping all installed distributions or sensitive metadata in a shared report; this example reads only selected names and fields.

When selecting a new runtime, also check build tools, test runners, type checkers, lint tools, dependency managers, native libraries and deployment images. They may support different version ranges. Numerical and ML dependencies frequently include compiled code, which means interpreter family, ABI, operating system, CPU architecture and optional build flavor matter. File 24.05 will teach full artifact/wheel and dependency-resolution matrices; here you only need to recognize those constraints as part of version selection.

## 9. Design a supported-release policy

### 9.1 Separate the five questions

```text
Upstream maintenance: does the Python project maintain this release series?
        |
Application decision: does our product intend to support this series?
        |
Declared eligibility: do version ranges, implementation and build rules allow it?
        |
Environment readiness: do dependencies, artifacts and tools work here?
        |
Verified compatibility: did the agreed tests run and pass on this exact row?
```

A positive answer at one layer does not automatically imply a positive answer at the next. An upstream-maintained version may be outside your policy because dependencies are not compatible. A version allowed by metadata may fail on a specific platform. A release can pass tests while being EOL or excluded by policy, so pass and support must be recorded separately.

Define these terms for this lesson:

| Term | Meaning |
|---|---|
| Minimum language series | Oldest series permitted for the shared source contract; 3.13 in the lab |
| Maximum intended series | Highest series within the bounded planned policy; 3.14 in the lab |
| Minimum tested version | Smallest exact interpreter version with applicable recorded passing evidence, not automatically the source floor |
| Maximum tested version | Largest exact version with applicable passing evidence, not a promise of all intermediate versions or future patches |
| Target release | Version intended for a migration or new deployment, pending verification |
| Evaluation-only | Not a production support commitment; used to collect exploratory evidence |
| Supported environment | Configuration actually approved under the product's policy, evidence, maintenance and dependency requirements |

A minimum tested value of 3.13.5 does not prove 3.13.0 works. A maximum tested value of 3.14.11 does not prove 3.14.12 works. An older locally tested patch might fail current security policy even though tests pass. For new patches, maintain a qualification and update process. For wide library support, explicitly select minimum and newest supported rows and justify any representative patch sampling rather than claiming all patches are verified.

### 9.2 Selection workflow

1. Inventory consumers, their runtime versions and business support commitments; decide whether existing consumers must be retained.
2. Establish required language/stdlib features and identify removable optional features. Select the lowest feasible shared-source floor rather than choosing syntax solely because it is new.
3. Reject or explicitly escalate EOL series; consider support horizons and patch distribution channels. Set migration dates before upstream support ends.
4. Check dependency and tooling constraints, vetted artifacts, CI availability, native extension and OS/build requirements. Identify blockers before changing the deployment.
5. Propose supported, evaluation-only and excluded versions. Decide whether pre-releases are allowed in exploratory tests but excluded from production.
6. Run actual clean-environment install, import and behavior tests on each intended supported row. Plan rollback to a previously approved artifact if adoption fails.
7. Record evidence, owner, support boundaries, review date and conditions for approval. Refresh the policy after a new feature release, critical patch, dependency EOL or major platform change.

Do not pick 3.15 automatically because it has more features. Consider a fictional inference service with a verified 3.14-compatible numerical stack, a 3.15 wheel gap for a required package, and a 24-month support horizon. A current 3.14 patch could be a stronger initial candidate, while 3.15 remains evaluation-only. These are scenario assumptions, not a statement about actual current numerical packages. Once the dependency gap closes and tests pass, revisit the decision. Conversely, if the project needs an essential 3.15 feature and all dependencies are verified, using 3.15 may be justified.

### 9.3 Example policy for the learning specimen

- Scope: reusable inference-configuration library; existing fictional 3.13 consumers; desired 3.14 target; 3.15 evaluation only.
- Shared source: minimum 3.13; stable CPython 3.13 and 3.14 only in the planned policy. Pre-release interpreters and alternative implementations are excluded from this planned commitment; they may be evaluated separately.
- Deployment: only approved maintained patches from trusted channels; build/platform and dependency approval are separate gates. Conventional GIL-enabled CPython is the initial build target.
- Platform candidates: Linux x86-64 and Windows x86-64; actual support requires per-row tests. No implicit macOS, ARM, container base-image, free-threaded or GPU commitment.
- Documentation: bounded metadata excerpt in Section 8; explicit release policy outside metadata; record exact patches rather than inventing a security minimum.
- Review: illustrative date 13 March 2027 (or earlier on a security advisory, upstream phase change, dependency change or new business constraint). The date is a proposal for this fictional policy.

The 3.13.5 local teaching baseline is evidence for an experiment, not a deployment approval. 3.12 remains upstream-maintained but outside the specimen's scope; add it only when a real consumer requirement justifies lowering the source floor and paying the testing/maintenance cost. Do not change the roadmap's 3.13 instructional baseline silently.

## 10. Construct and interpret a release matrix

### 10.1 Row dimensions and status vocabulary

A matrix row is a particular test configuration and scope. At minimum identify implementation, language and implementation version, OS, architecture, build flavor, dependency set, application version/commit, test scope, policy designation and evidence. Use distinct status columns instead of a single ambiguous “supported” flag.

| Evidence state | Definition |
|---|---|
| Not run | Defined check has not been performed |
| Blocked | A prerequisite for the check is unavailable; include exact blocker |
| Pass | All defined checks for this scope ran successfully; attach actual command, output or log and exit status |
| Fail | At least one required check ran and failed; attach reproduction evidence |

For policy designation use `planned`, `approved`, `evaluation-only` or `excluded`. An approved row needs more than a passing example; policy, release, artifact and security checks must be satisfied. Do not write `pass` for an unexecuted target because its version is listed in a PEP. Do not equate `blocked` with `fail` or `excluded` with upstream EOL.

### 10.2 Worked matrix before running the lab

| Interpreter series / candidate | Platform/build | Upstream phase (2026-12-13) | Designation | Evidence at planning time |
|---|---|---|---|---|
| CPython 3.13.5 | Linux x86-64, conventional | Security-only series | Teaching baseline; not deployment-approved | Run lab locally; record actual result |
| CPython 3.13 current approved patch | Linux x86-64, conventional | Security-only | Planned | Not run; select exact artifact |
| CPython 3.14 current approved patch | Linux x86-64, conventional | Bug-fix | Planned migration target | Not run; select and provision runtime |
| CPython 3.13/3.14, each separate row | Windows x86-64, conventional | As above | Planned | Not run; split before execution |
| CPython 3.15 current patch | Linux x86-64, conventional | Bug-fix | Evaluation-only | Not run |
| CPython 3.12 | Not selected | Security-only | Excluded | Not run; outside language-floor policy |
| CPython 3.10 | Not selected | EOL | Excluded | Not run; no reason to install |
| Free-threaded CPython / PyPy | Specify exact version/build/platform if studied | Check applicable upstream/vendor policy | Excluded from initial scope | Not run |

The grouped Windows planning entry must become two independent rows before any claim is made. A row labelled “current patch” is a planning placeholder, not an exact reproducible row. Replace it with the concrete full version, artifact and test scope when provisioned. Record blocked when the missing prerequisite is confirmed; otherwise leave not run. Use evidence from actual execution, not the example matrix, to change the state.

### 10.3 Matrix size, test cost and risk

Suppose there are two supported minor series, two OSes, two architectures and two dependency profiles, with one chosen patch and one build flavor per series. A full Cartesian product has `2 × 2 × 2 × 2 = 16` candidate rows. With an extra evaluation series and the same dimensions, there are 24 candidate rows. Some combinations may be excluded or impossible; count only after documenting the exclusions. A count of jobs is not the same as a count of passed checks.

**Example E12 — planning arithmetic.**

```python
from itertools import product

rows = list(product(("3.13", "3.14"), ("Linux", "Windows"),
                    ("x86_64", "arm64"), ("minimal", "full")))
assert len(rows) == 16
assert len(set(rows)) == 16
# Add 3.15 only as an evaluation axis, not as an approved release.
assert 3 * 2 * 2 * 2 == 24
```

With `R` rows and `T` tests per row, a simple fully repeated suite performs approximately `R × T` test invocations, excluding setup, retries and conditional cases. Materializing all rows uses space proportional to row count, while generating them lazily can avoid storing the whole Cartesian product. Use risk-based selection to control CI cost: run critical supported configurations on every change, wider patch or optional evaluation rows on a scheduled process if warranted. Skipping a required row is a coverage decision, not a successful test. Use actual CI timings before claiming savings or speed improvements.

## 11. Guided lab — inference-configuration release policy

### 11.1 Problem, objectives and operating constraints

**Difficulty:** Intermediate. **Prerequisites:** Sections 2–10, functions, validation, tuples, dictionaries, unit tests. **Target:** Design a small release-policy classifier, capture a real interpreter observation, and produce a dated support decision. This is preparation for the integrated Module 24 migration project, not a replacement for its API/dependency/behavior tests.

The fictional inference-configuration library needs to preserve its 3.13 consumers and evaluate a 3.14 migration. The organization also wants to investigate stable 3.15 without advertising it as supported. Its initial product scope excludes other interpreter implementations. You are responsible for recording this policy precisely and avoiding accidental claims about untested configurations.

Use the current available conventional CPython 3.13 runtime; run other rows only if already available from trusted channels. Standard library only, no special hardware, no internet or GPU required for the implementation. Research lookups in the release table activity require internet access or an existing dated official snapshot. Do not use this code as a security boundary or an installer. The classifier receives locally constructed facts, not arbitrary untrusted external data. It has no side effects, no dynamic imports from input, no shell execution and no automatic package installation. Keep test inputs small; each policy decision is a fixed-size comparison.

### 11.2 Define the contract before coding

The function `classify_release(implementation, version)` receives an implementation name and a five-element version tuple matching the shape of `sys.version_info`. The first three items are nonnegative exact integers, release level is one of the four documented values, and serial is a nonnegative exact integer. Reject malformed records with `ValueError`, including Boolean components (because `bool` subclasses `int`). Implementation identifiers are restricted to nonempty lower-case ASCII alphanumeric strings of at most 32 characters for this lab; this is a teaching input convention, not an exhaustive restriction on all real implementation names.

The function returns one of three strings:

| Result | Meaning | Example |
|---|---|---|
| `eligible-series` | Matches the intended stable language-series and implementation rule only | CPython 3.13.5 final |
| `evaluation-only` | Stable CPython 3.15, outside planned support | CPython 3.15.0 final |
| `excluded` | Valid facts outside the rule | CPython 3.12, PyPy, a 3.14 release candidate, future 3.16 |

`eligible-series` does **not** mean the environment is approved. It does not evaluate security patch level, architecture, optional interpreter builds, dependencies, or library behavior. In particular, a free-threaded CPython 3.13 build would still be eligible at the series layer, while remaining outside the initial build policy. Use the report and actual matrix to resolve those other dimensions. Keep the classifier independent of global interpreter state so its rules can be tested with synthetic inputs without pretending to execute other runtimes.

Define the following expected outcomes **before** implementation:

| Scenario | Expected |
|---|---|
| 3.13.0 / 3.13.5 / 3.14.0 final CPython | `eligible-series` |
| 3.15.0 final CPython | `evaluation-only` |
| 3.12.9, 3.16.0, 4.0.0 final CPython | `excluded` |
| 3.13 alpha, 3.14 beta or release candidate | `excluded` |
| 3.15 release candidate | `excluded` |
| PyPy reporting language 3.13.0 | `excluded` (policy example only) |
| Boolean minor, negative micro, unsupported release level, malformed tuple | `ValueError` |

### 11.3 Workspace and implementation

Create a new scratch directory named `release_policy_lab` in a location you own. The following names are lab artifacts, not additions to the original curriculum tree.

```text
release_policy_lab/
├── release_policy.py
├── test_release_policy.py
├── release-matrix.md       # learner-produced evidence table
└── runtime-decision.md     # learner-produced ADR
```

Before typing the implementation, design pseudocode: validate both arguments; extract the first two numeric fields; reject alternative implementations and pre-releases; select the planned or evaluation series; exclude everything else. Separate the observation of the real runtime from the decision logic.

**Example E13 — save as `release_policy.py`.**

```python
import json
import platform
import sys
import sysconfig

LEVELS = ("alpha", "beta", "candidate", "final")
PLANNED_SERIES = ((3, 13), (3, 14))
EVALUATION_SERIES = (3, 15)


def classify_release(implementation, version):
    """Classify release eligibility only, not actual environment support."""
    if (type(implementation) is not str
            or not 1 <= len(implementation) <= 32
            or not implementation.isascii()
            or not implementation.isalnum()
            or implementation != implementation.lower()):
        raise ValueError("invalid implementation identifier")
    if type(version) is not tuple or len(version) != 5:
        raise ValueError("expected a five-element version tuple")
    major, minor, micro, level, serial = version
    if any(type(n) is not int or n < 0 for n in (major, minor, micro, serial)):
        raise ValueError("invalid numeric version component")
    if type(level) is not str or level not in LEVELS:
        raise ValueError("invalid release level")
    if implementation != "cpython" or level != "final":
        return "excluded"
    series = (major, minor)
    if series in PLANNED_SERIES:
        return "eligible-series"
    if series == EVALUATION_SERIES:
        return "evaluation-only"
    return "excluded"


def observe_runtime():
    """Read selected local runtime facts, with no support claim."""
    version = tuple(sys.version_info)
    implementation = sys.implementation.name
    gil_probe = getattr(sys, "_is_gil_enabled", None)
    return {
        "implementation": implementation,
        "language_version": version,
        "implementation_version": tuple(sys.implementation.version),
        "os": platform.system(),
        "architecture": platform.machine(),
        "free_threaded_build_flag": sysconfig.get_config_var("Py_GIL_DISABLED"),
        "gil_enabled": gil_probe() if callable(gil_probe) else None,
        "series_decision": classify_release(implementation, version),
        "support_approval": "not-established",
    }


if __name__ == "__main__":
    print(json.dumps(observe_runtime(), indent=2))
```

The version tuple is converted from the runtime's tuple-like object into an ordinary tuple before validation. The strict shape checks make ambiguous inputs fail instead of silently coercing strings. The `any` expression checks the four numeric fields; the release-level string is validated independently. Exact implementation and final status are required before looking up the minor pair. The 3.15 branch can never accidentally become `eligible-series` unless the declared rules change. The observation routine reads the process's actual version and build metadata; it does not overwrite or monkeypatch `sys.version_info`. JSON converts tuples into arrays and `None` into `null`, which indicates missing information for optional probes. The output intentionally omits executable and environment-variable values to reduce path/secret exposure; collect the executable locally if diagnosing the environment.

**Execution trace for a synthetic `('cpython', (3, 15, 0, 'final', 0))`:**

```text
Validate name and version shape -> valid
Implementation CPython and final? -> yes
Series (3,15) in planned {(3,13),(3,14)}? -> no
Series equals evaluation (3,15)? -> yes
Return evaluation-only
```

The function performs constant numbers of comparisons on fixed-size version data; with the bounded identifier and usual machine-size version fields its time and additional space are effectively constant. Python integers in general can be arbitrarily large, so this is not a formal bound for arbitrary unbounded external numeric input. No claim is made that an eligible environment is secure or that it can execute the library's actual behavior. The program reports the observation even for an excluded series; it is a diagnostic tool, not the library's startup guard. A production entry point could explicitly reject excluded configurations with a documented error or exit code, after the interpreter has successfully parsed it. That cannot protect unsupported syntax at parse time or replace packaging restrictions.

### 11.4 Verify normal, boundary and invalid inputs

**Example E14 — save as `test_release_policy.py` in the same directory.**

```python
import sys
import unittest

from release_policy import classify_release, observe_runtime


class ReleasePolicyTests(unittest.TestCase):
    def classify(self, major, minor, micro=0, level="final", serial=0,
                 implementation="cpython"):
        return classify_release(implementation, (major, minor, micro, level, serial))

    def test_floor(self):
        self.assertEqual(self.classify(3, 13), "eligible-series")

    def test_baseline_patch(self):
        self.assertEqual(self.classify(3, 13, 5), "eligible-series")

    def test_target(self):
        self.assertEqual(self.classify(3, 14), "eligible-series")

    def test_target_patch(self):
        self.assertEqual(self.classify(3, 14, 11), "eligible-series")

    def test_evaluation(self):
        self.assertEqual(self.classify(3, 15), "evaluation-only")

    def test_below_floor(self):
        self.assertEqual(self.classify(3, 12, 99), "excluded")

    def test_future_minor(self):
        self.assertEqual(self.classify(3, 16), "excluded")

    def test_future_major(self):
        self.assertEqual(self.classify(4, 0), "excluded")

    def test_alpha(self):
        self.assertEqual(self.classify(3, 13, level="alpha", serial=1), "excluded")

    def test_beta(self):
        self.assertEqual(self.classify(3, 14, level="beta", serial=2), "excluded")

    def test_release_candidate(self):
        self.assertEqual(self.classify(3, 14, level="candidate", serial=1), "excluded")

    def test_evaluation_candidate(self):
        self.assertEqual(self.classify(3, 15, level="candidate", serial=1), "excluded")

    def test_other_implementation(self):
        self.assertEqual(self.classify(3, 13, implementation="pypy"), "excluded")

    def test_bool_component(self):
        with self.assertRaises(ValueError):
            self.classify(3, True)

    def test_negative_component(self):
        with self.assertRaises(ValueError):
            self.classify(3, 13, -1)

    def test_text_component(self):
        with self.assertRaises(ValueError):
            self.classify(3, "13")

    def test_bad_level(self):
        with self.assertRaises(ValueError):
            self.classify(3, 13, level="rc")

    def test_bad_shape(self):
        with self.assertRaises(ValueError):
            classify_release("cpython", (3, 13))

    def test_bad_identifier(self):
        with self.assertRaises(ValueError):
            self.classify(3, 13, implementation="CPython")

    def test_actual_version_identity(self):
        row = observe_runtime()
        self.assertEqual(row["language_version"], tuple(sys.version_info))
        self.assertEqual(row["implementation"], sys.implementation.name)
        self.assertEqual(row["implementation_version"], tuple(sys.implementation.version))

    def test_observation_does_not_claim_approval(self):
        self.assertEqual(observe_runtime()["support_approval"], "not-established")


if __name__ == "__main__":
    unittest.main()
```

The test data are independent expected policy outcomes, not a replay of the function's conditions. `assertRaises` verifies that invalid input is rejected rather than accepted or silently cast. The two observation tests compare output to actual runtime facts and ensure the diagnostic never declares support. The suite intentionally does not assert that the live runtime is eligible: evaluation on 3.15 should still be able to test this classifier's own behavior. It has no test proving any external inference package works.

Run from the scratch directory using the actual selected interpreter:

```bash
python -VV
python release_policy.py
python -B -m unittest -v test_release_policy
```

Expected for the unchanged specimen: 21 passing tests. These include synthetic classifications and two live observation tests; they do not execute every represented interpreter. Save the actual output and return code. Do not report this number before running the command. If the classifier rejects a local implementation identifier because it violates the narrow teaching input convention, record that limitation instead of changing the tests to pretend that all interpreters are supported.

`-B` prevents writing new bytecode cache files; it does not stop reading existing ones. Use a new scratch directory with no old caches, especially when making quick test mutations. In a reused directory, remove only the known lab's generated `__pycache__` after inspecting it, or run the modified copy in a fresh directory. Do not remove global caches or other project files.

### 11.5 Repeat on a real target interpreter (when available)

On a Linux/macOS terminal with approved existing interpreters, in the scratch directory:

```bash
python3.13 -VV
python3.13 -B -m unittest -v test_release_policy
python3.14 -VV
python3.14 release_policy.py
python3.14 -B -m unittest -v test_release_policy
```

For evaluation, substitute the actual 3.15 executable and preserve its evaluation-only designation. For PowerShell, locate the trusted paths with `Get-Command python -All` or the installed Python launcher, then run e.g. `& $python314 -VV`, where `$python314` is an already verified absolute executable path. Run the same test module with that executable. If no interpreter exists, stop that row; do not auto-install runtimes or execute commands returned by an untrusted document. Do not run these lab commands in a production environment.

If using dedicated environments, create one from each already installed interpreter. For a standard-library-only lab, a temporary venv without pip is sufficient: `python3.13 -m venv --without-pip .venv313`; use its `bin/python` (POSIX) or `Scripts\python.exe` (Windows) rather than assuming shell activation. Repeat independently for 3.14 only if available. Close the shell and remove only the disposable lab environment after saving sanitized evidence. Module 08 covers provisioning and dependencies; 24.05 covers full environment resolution.

### 11.6 Evidence and decision deliverables

Create `release-matrix.md` with the following fields. A real row needs exact observed values, not a series placeholder.

| Row ID | Planned candidate | Observed implementation/version | OS/arch/build | Test scope | Evidence state | Approval state | Blocker or log |
|---|---|---|---|---|---|---|---|
| L1 | 3.13 baseline | Fill from actual report | Fill from actual report | Release-policy lab only | Fill after running | Teaching only | Local log |
| L2 | 3.14 target | Not observed until run | Planned Linux x86-64 conventional | Same suite | Not run | Planned | Provisioning check |
| L3 | 3.15 evaluation | Not observed until run | Planned Linux x86-64 conventional | Same suite | Not run | Evaluation-only | Provisioning check |
| W1 | 3.13 Windows | Not observed until run | Planned Windows x86-64 conventional | Same suite | Not run | Planned | Provisioning check |
| W2 | 3.14 Windows | Not observed until run | Planned Windows x86-64 conventional | Same suite | Not run | Planned | Provisioning check |

Attach the exact command, interpreter full version/build, dependency scope (standard library), source identifier (commit or SHA-256 of the lab files), test result, timestamp and assumptions for each actual run. A blocked row needs its missing prerequisite and a plan to obtain it, not fabricated output. Keep actual observations separate from the dated upstream release facts. If the artifact's source changes, invalidate or rerun its relevant evidence.

Write `runtime-decision.md` as a small ADR using the approved ADR template when available. Include: context and consumers, requirements and support horizon, alternatives (3.13 retained, 3.14 target, 3.15 evaluated), decision and reasoning, constraints, minimum and maximum intended series, exact tested version range and its limitations, patch acquisition/qualification process, open dependency/OS risks, rollout/rollback implications, owner and review date. This lab does not require deploying anything.

### 11.7 Acceptance and debugging

| ID | Measurable acceptance criterion |
|---|---|
| L01 | Fresh baseline run identifies actual runtime and reports no support approval |
| L02 | All 21 specimen tests pass on the chosen baseline, with exact command/output retained |
| L03 | A pre-release, alternative implementation and future series are excluded; malformed input raises `ValueError` |
| L04 | Every actual target row is tested on its own executable; unavailable rows are recorded as blocked, never pass |
| L05 | Matrix distinguishes upstream status, planned scope, exact test evidence and approval |
| L06 | ADR justifies 3.14 target and 3.15 evaluation in the fictional scenario without asserting unsupported dependency facts |
| L07 | Learner independently changes one policy rule, writes a failing test first, restores original policy and reruns the suite |

If a test unexpectedly passes, inspect whether it exercises the intended branch and whether the interpreter imported the correct local file. If the wrong runtime is selected, inspect `sys.executable` locally and rerun by absolute path. If `ModuleNotFoundError` occurs for the lab file, check the current directory and filenames before changing import paths. If target runtime cannot parse the file, capture the failure and inspect the source floor, not just the version guard. Do not edit expected outputs to hide a regression.

The lab completion means you have demonstrated a release-policy decision and evidence capture process, not that a real ML service is compatible across all planned environments.

## 12. Independent exercises (no supplied solutions)

Use the same safety and execution constraints as the guided lab: trusted local runtimes, fixed synthetic inputs, bounded fixtures, no legacy interpreter installation solely for testing, no arbitrary external execution or production credentials. For each exercise, first write your requirements and expected outcomes, then implement or investigate without AI. The following deliverables and acceptance criteria are the test plan; record actual results. Reuse the shared exercise and completion-evidence templates when available. If a prerequisite fails, revisit the relevant theory before asking for a hint.

### Exercise 1 — Release lifecycle analyst (beginner/intermediate)

**Objective and prerequisites:** Apply Sections 2–5 to independently distinguish lifecycle and release maturity. **Scenario:** A fictional service inventory lists 3.10, 3.11, 3.13, 3.14 and 3.15. The team needs 24 months of upstream support from the date of your review. **Input:** the listed minor series, live official status table, schedule PEPs and review date; use the lesson snapshot if offline and label it historical. **Output:** a dated Markdown table with phase, support end date/month, remaining month-level horizon, risk and proposed action. Tools: browser or dated reference, editor, optional standard-library arithmetic.

Requirements: classify all five series, separate current status from scheduled future EOL, flag already EOL, classify 3.11 as inside/outside the horizon based on your date, and document vendor-support uncertainty. Include one hypothetical pre-release row without claiming it is stable. Negative scenario: a stale source calls 3.15 pre-release; describe how you resolve conflicting dates. Another scenario: exact EOL date is missing; record month-level precision rather than inventing a day.

Hints: (1) Identify authoritative branch status before comparing dates. (2) Use year/month arithmetic and a separate release-maturity column. (3) Recheck the actual final release announcement when a planned schedule conflicts. Acceptance: five complete stable-series rows, one separately labelled hypothetical pre-release, reproducible date calculation, source links in the learner's evidence, no unsupported claim. Deliver the table and a two-paragraph explanation; defend why maintained does not mean approved.

### Exercise 2 — Build a runtime-policy guard (intermediate)

**Objective and prerequisites:** Sections 6, 8–11; functions and exceptions. **Scenario:** A different reusable pipeline package wants final CPython 3.12–3.14, with 3.15 evaluated but not eligible. **Input:** fixed implementation/version records, including 3.12.0, 3.14.9, 3.15.0, 3.16.0, candidate and invalid records. **Output:** a pure decision function with explicit rejected status or error, and a small test suite. Use the standard library on the 3.13 baseline; all other language versions are synthetic facts until executed separately.

Requirements: keep allowed series explicit, reject pre-releases and malformed inputs, do not equate `eligible` with approval, and preserve a function that can be tested without changing global `sys` state. Create at least 12 test cases covering both boundaries, a future major, alternate implementation, Boolean and negative components, missing fields and unknown release level. Independently write the expected outputs before implementing. Reject unbounded external input as out of scope; never call `eval` on version strings.

Hints: (1) Separate validation from classification. (2) Inspect the documented `releaselevel` field. (3) Use tuples of numbers or an explicit allowed-series set, not strings. Acceptance: tests fail for at least one deliberate incorrect policy rule and pass after correction; no global runtime monkeypatch; actual report includes full local interpreter information. Deliver implementation, tests, output, correction explanation and a short statement of which compatibility dimensions remain unverified.

### Exercise 3 — Version-change investigation (intermediate/advanced)

**Objective and prerequisites:** Sections 5–8, prior string and warning lessons. **Scenario:** A data ingestion library on 3.12 is considering 3.15; it uses file decoding, runtime annotation inspection, and optional image detection. **Input:** imaginary module inventory (`tomllib`, `imghdr`, `open()` calls without encoding, annotation consumers), official What's New pages for 3.13–3.15, and synthetic UTF-8/Latin-1 byte fixtures. **Output:** a change-impact register containing at least four relevant changes, categorized by syntax, API/removal, semantics or defaults; expected tests and migration implications. Tools: browser, local Python, temporary files.

Requirements: inspect intervening releases, describe a documented replacement-selection process for removed functionality, write a bounded explicit-encoding experiment with both valid and malformed bytes, and use fixed compile-only examples to compare available grammar where possible. Do not install an obsolete interpreter; do not automatically install a replacement image detector; do not execute arbitrary source or claim successful annotation behavior on an unavailable 3.14 runtime. Distinguish documentation evidence from actual experiments. Failure paths: wrong decoding may succeed but corrupt data; missing module may be supplied by third-party package; older parser rejects a feature before a conditional executes.

Hints: (1) Read porting sections and identify first affected release. (2) Keep source and data fixtures constant, change one variable at a time. (3) If no target exists, specify exactly which runtime observation is needed. Acceptance: four classified changes with explicit test ideas; one executable encoding contract test with a negative case; honest target evidence state; decision note explaining why no universal compatibility claim is justified. Deliver the register, actual outputs and unresolved row plan.

### Exercise 4 — Make a release policy decision for an ML component (advanced)

**Objective and prerequisites:** Sections 8–11, package engineering, public contracts and CI fundamentals. **Scenario:** A fictional inference preprocessor uses a pure-Python configuration component and an optional native numerical library. Existing Linux users require 3.13; new deployments need Windows support; 3.14 is the planned target and 3.15 is evaluation-only. A stakeholder wants to add free-threaded support. **Input:** synthetic consumer list, upstream snapshot, hypothetical dependency documents, and local installed runtime observations. Treat all dependency compatibility assumptions as hypotheses until checked. **Output:** an ADR and release matrix with independent rows for each intended series/OS/build and evidence.

Requirements: document minimum source series and highest tested patch separately; propose `requires-python` and justify any upper bound; record pre-release policy, support horizon, patch-update procedure, native compatibility questions, approved/deferred scope, CI job count and review date. Use a standard-library-only smoke test of a deterministic synthetic config transformation (specify expected result and error path). For installed dependencies, inspect selected metadata but do not claim actual package support solely from metadata. Native wheels and optional builds are awareness only here; 24.05 performs the detailed checks. Security: no real model weights, GPU jobs, API keys, network services or automatic installs. Limit fixtures to at most 100 small records and each lab test run to a few seconds; investigate a hang instead of increasing limits indefinitely. Cleanup disposable files only.

Hints: (1) List hard constraints before ranking options. (2) Separate policy from exact row evidence, and expand grouped rows before running. (3) Calculate the Cartesian product, then justify exclusions, retaining required failures and blocked rows. Acceptance: a reproducible actual baseline; all planned rows have explicit evidence states; no unverified support claims; costs calculated correctly; decision explains both advantages and risks of a newer release; explicit blockers have closure criteria. Deliver the ADR, matrix, smoke-test code and logs, plus a no-AI defence of one rejected alternative. The lab is complete as a planning exercise even when target rows are blocked, but the target support approval itself remains blocked.

## 13. Systematic troubleshooting and engineering practice

| Symptom | Likely layer | First diagnostic | What not to do |
|---|---|---|---|
| `python -V` differs from IDE output | Runtime selection | Inspect `sys.executable` inside both processes | Change system Python blindly |
| Version floor passes on development build | Maturity policy | Inspect `releaselevel` and intended series | Treat numeric floor as stable support |
| `SyntaxError` on target import | Parser/compiler | Confirm executable and source grammar floor | Put the invalid literal inside a runtime `if` |
| Missing `imghdr` | Standard-library removal or environment | Check version-specific removal and actual import provenance | Install an unknown similarly named package |
| Metadata accepts version but install fails | Resolver/artifacts | Check all dependency constraints and available artifacts | Disable version checks to force installation |
| Install succeeds but tests fail | Behavior/ABI/config | Reproduce with exact environment and inputs | Mark supported because install completed |
| Unexpected Unicode difference | Default encoding/data contract | Preserve fixture bytes; inspect explicit encoding and UTF-8 mode | Drop malformed input or suppress errors silently |
| Local patch tests pass but security audit fails | Patch qualification | Check vendor advisory and exact build provenance | Claim a maintained minor series guarantees patch security |
| Optional CPython build fails | Build/extension layer | Record build flags, runtime GIL state and wheel support | Assume same `sys.version_info` means same ABI |
| Target cannot be provisioned | Environment availability | Record exact blocker and owner | Copy baseline results into target row |

Version-policy work is an engineering feedback loop. First reproduce the failure on the actual interpreter; record the expected contract and environment; change one variable; compare results; add a regression test; update the support evidence. If a dependency is responsible, coordinate its upgrade or replacement instead of widening metadata without testing. If a patch fixes security-sensitive behavior, preserve the intended secure contract rather than restoring a vulnerable legacy behavior to make a characterization test pass.

Avoid performance assumptions: a new CPython version may optimize some workloads and regress others; startup, memory use, native-kernel execution and throughput are distinct. An ML workload dominated by accelerator kernels may see little change from a Python interpreter improvement. Benchmark a representative workload using the profiling practices from Module 21 and record actual hardware, dependencies and warm-up. Do not infer a percentage improvement from a release headline or the number of bytecode instructions.

## 14. Real-world applications and engineering trade-offs

| Domain | Version-compatibility responsibility | Practical consequence |
|---|---|---|
| Backend services | Align interpreter, web framework and deployment image | Avoid startup failures and preserve request/response contracts |
| Data engineering | Track stdlib removals, dependency wheels and text encoding | Maintain reproducible ETL and data-format behavior |
| ML engineering | Qualify preprocessing, training and inference dependencies | Prevent environment drift and failed model-serving releases |
| MLOps/platform engineering | Publish tested runtime images and update policies | Control patch rollout, CI coverage and reproducibility |
| Generative AI / agents | Qualify SDKs, orchestration packages and structured output handling | Avoid deployment failures caused by unsupported runtime/dependency combinations |
| AI infrastructure | Evaluate interpreter build, native integration and worker isolation | Distinguish language support from extension/runtime capability |
| Reusable libraries | Preserve public API and version metadata for consumers | Balance broad compatibility against maintenance burden |

A broad support matrix benefits consumers but increases CI, investigation and release burden. A narrow matrix can simplify operations but exclude legitimate customers. Staying on a security-only branch may preserve dependency compatibility while increasing upgrade urgency. Moving to a new feature release may extend the support horizon but introduce dependency, behavioral and artifact risks. Pick a version for documented product needs, not novelty; document what must change before a previously excluded row is approved.

For example, an inference platform might maintain two runtime images temporarily. If the old one is approaching EOL, the team needs a migration deadline, evidence for the new image and a rollback policy. It should not make unsupported assumptions about a dependency because an application starts successfully. The following lessons will turn this high-level decision into a dependency matrix and a regression-first migration workflow.

## 15. AI-assisted coding verification and independent defence

AI can suggest release changes, write test cases, or generate a compatibility table. It can also confuse current and historical release status, invent support dates, treat draft PEPs as implemented features, compare versions as strings, or fabricate successful target execution. Use AI only after completing an independent first attempt.

1. Write the intended policy, version boundaries and expected negative cases without AI; preserve them as an independent test oracle.
2. Verify every lifecycle claim against the current official status and applicable release documentation; capture the date. Do not accept an undated AI-generated release table.
3. Review the generated code line by line. Explain each validation check and distinguish actual interpreter inspection from simulated data.
4. Independently test a holdout: a future major, release candidate, alternative implementation, malformed numeric component, or valid eligible row whose dependencies fail. A test suite that mocks away the interpreter or changes expected outputs cannot establish cross-version execution.
5. On a disposable copy, deliberately remove the final-release check, broaden the allowed series, or replace validation with permissive coercion. The relevant tests must fail. Restore the correct implementation and rerun. Retain before/after logs; do not delete failing tests, weaken assertions or count skipped tests as passed.
6. Verify actual target rows using their own executable. A simulated `sys.version_info`, AST probe, metadata lookup or AI claim is not execution evidence. Reject AI-suggested unknown downloads, shell commands, packages and unverified artifacts.
7. Defend the chosen policy without AI: explain why the newest branch was or was not selected, what evidence would change the decision, and independently modify one rule and one test.

A source/version register should record the official sources used, date, applicable version, actual evidence and unresolved claims. The learner's evidence may include functional documentation references; do not embed confidential paths, credentials or full environment dumps. Use a separate review record for decisions and corrections.

## 16. Knowledge assessment and mastery verification

Answer these questions without opening the implementation or asking AI. Predict the code behavior before testing. For applied questions, write a small example or matrix row as evidence rather than merely repeating terminology.

1. Why is `3.10` not a decimal version number? Give a failing textual comparison and a correct structured comparison.
2. What is the difference between a feature release and a micro release? Can a micro release change observable behavior?
3. Distinguish alpha, beta, candidate and final status from upstream maintenance phases.
4. What does security-only support mean for source releases, binary availability and patch qualification?
5. Why does EOL matter even when all current tests pass? How can a vendor exception be documented responsibly?
6. Which stable minor series are maintained at your review date? Show how you verified each branch without relying solely on the lesson's snapshot.
7. What distinguishes `sys.version_info` from `sys.implementation.version`? Why is `sys.version` not the best comparison API?
8. A numeric floor permits `(3, 14)` on a release candidate. Which additional check is required?
9. Does `Requires-Python: >=3.13` establish support for 3.15, alternative interpreters or free-threaded builds? Explain each limitation.
10. How can a removed stdlib module still be discoverable? What should be recorded before treating that as supported behavior?
11. Explain how a 3.15 default-encoding change could affect old datasets without changing the source code.
12. Why does passing the syntax probe not prove a full application works on the target?
13. What is the difference between minimum intended series and minimum tested full version? Why does an upper tested patch not prove all versions below it?
14. A target interpreter is unavailable but the policy includes it. What states should appear in the matrix?
15. A service uses two OSes, two supported series and three dependency profiles. How many candidate rows exist with one build and patch per series? Explain what changes if a third evaluation series is added.
16. A vendor-supported 3.10 build has backports after upstream EOL. What evidence would be required to approve an exception?
17. Why might a team choose a maintained 3.14 patch over 3.15? Provide an engineering decision that could later be reversed based on evidence.
18. Explain why an ordinary virtual environment cannot install a new minor interpreter simply by being created from an older one.

For self-check, use these evaluation criteria rather than a prewritten solution: questions 1–5 require accurate definitions and ordering; 6 requires dated official evidence; 7–12 require a runnable or reasoned example with the relevant compatibility layer; 13–18 require documented policy judgment and correct matrix arithmetic. For each incorrect response, revisit the owning section and reattempt independently. Do not treat recognizing an answer as mastery.

### Lesson-level completion evidence

- [ ] I can independently classify versions and release phases, including pre-release and EOL distinctions.
- [ ] I refreshed the upstream snapshot or explicitly recorded that only a historical snapshot was available.
- [ ] I recorded the real runtime identity and explained the language/implementation difference.
- [ ] I reproduced relevant feature, module and encoding examples and identified their scope limits.
- [ ] I ran the guided test suite on an actual interpreter and retained the output, including a deliberate failing test and restoration.
- [ ] I completed the independent exercises, including a release policy, evidence matrix and ADR with justified exclusions.
- [ ] I identified dependency, OS, build and patch requirements not established by the lab.
- [ ] I explicitly marked missing target evidence; no unsupported row is labelled passed or approved.
- [ ] I independently explained the decision and modified a policy rule without AI assistance.

These are lesson-level proposed learning checks; the approved stage standards and module completion gate determine formal curriculum completion. Learner results must be recorded separately from the file's authoring and testing evidence. A missing mandatory environment is a verification blocker, not proof of failure or permission to claim completion. Continue remediation if you cannot independently reproduce or explain a result.

## 17. Curriculum integration and next lesson

The earlier lessons [01 — F-string Internals and Template Strings](../SC01-Modern-String-Features-and-Deprecation-Awareness/01-f-string-internals-and-template-strings.md) and [02 — The Warnings Module and Deprecations](../SC01-Modern-String-Features-and-Deprecation-Awareness/02-the-warnings-module-and-deprecations.md) supply examples of grammar changes and API lifecycles. This lesson turns them into version-selection and support decisions.

The next scheduled lesson is [04 — Feature Availability and Version-Specific Syntax Checks](04-feature-availability-and-version-specific-syntax-checks.md). It will investigate parse-time versus runtime compatibility, capability detection, `compile()`, AST grammar restrictions, optional implementations and actual interpreter tests. Lesson 24.05 owns dependency matrices, ABI, wheels, lockfiles and optional builds; lesson 24.06 owns baseline-first migration, deprecation/regression tests, rollout and rollback. Module 27 owns detailed runtime inspection and CPython internals. Do not expand this release-policy exercise into a full package publishing or interpreter construction project.

Transfer your dated release matrix, exact baseline version, policy ADR and unresolved target rows into the [Module 24 migration project](../Projects/01-python-version-migration-and-compatibility-check.md) when assigned. These artifacts also support the stage-level reusable validation library, reproducible CLI package and production Python application projects. Future linked curriculum files are scheduled deliverables; their presence and approval must be verified in your repository before relying on their contents.
