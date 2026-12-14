# 12 — Pinning Supported Python Versions and Dependency Constraints

> **Discipline:** `02-Python Programming & DSA/`  
> **Stage:** `01-Programming & Computational Thinking/`  
> **Category:** `C04-Software Design, Architecture and Package Engineering/`  
> **Module:** `22-Packaging-Distribution-and-Publishing/`  
> **Subcategory:** `SC01-Build-Systems-Distribution-and-Compatibility/`  
> **Scheduled position:** 45/77 (category), 03/18 (module)  
> **Teaching baseline:** CPython 3.13; local pure-Python packages  
> **Suggested study:** 5–7 hours including independent practice (not a completion requirement)

## 1. Purpose, prerequisites and outcomes

You have learned to build a wheel and inspect its metadata and compatibility tags. The next problem is to decide **which interpreters and dependency versions that wheel should admit**, and to demonstrate that the admitted combinations actually work. A resolver can successfully install a package whose metadata is wrong; a program can still fail at import time or produce an incorrect prediction. Conversely, overly restrictive metadata can prevent two perfectly compatible libraries from being installed together. Good dependency engineering aims to avoid both false claims and unnecessary restrictions.

Imagine that one feature-transformation library is used by a training pipeline, a batch scoring job and an inference service. The library calls a function introduced in dependency version 1.2. If it advertises support for dependency 1.0, installation may succeed but a consumer may get an `ImportError`. If it pins version 1.4 exactly despite also working with 1.2 and later patches, a different consumer that needs 1.2 cannot use it. A deployable inference service, however, may deliberately lock every dependency to a tested version and artifact. The two policies solve different problems.

### 1.1 Entry checks and remediation

| Prerequisite | Demonstrate before proceeding | Revise if unable |
|---|---|---|
| Module 08 Files 05, 06, 08, 13 | Explain declared dependency, resolved version, environment, extra and lock | Dependency management, PEP 440 basics, venv, groups and markers |
| Module 22 File 01 | Trace build requirements separately from runtime requirements | Build frontend/backend and build isolation |
| Module 22 File 02 | Read `Requires-Python` and `Requires-Dist` in a wheel and explain `py3-none-any` | Distribution metadata and tag inspection |
| Module 16 Files 10–11, 16 | Identify a public signature, behavior contract and breaking change | Public API design, compatibility and ADR |
| C05 Modules 09 and 17 | Design a meaningful positive and negative test; explain code-execution trust | Testing, debugging and safe dependency installation |
| C07 Module 24 version bridge; Computer Fundamentals | Identify the actual Python interpreter/version and OS; understand a virtual environment and shell working directory | Version compatibility and interpreter/environment fundamentals |

Module numbering is not a guarantee of prerequisite completion. Revise only the relevant version-compatibility bridge now; the full runtime lesson is owned by C07. Do not mistake completion of a generated document for your own mastery or prior lesson approval.

### 1.2 What you will be able to do

By the end, independently:

- Translate a supported Python policy into `requires-python`, explain how tools consume it, and distinguish it from a wheel tag or a development interpreter pin.
- Read and construct PEP 440 version specifiers, including boundaries, compatible-release clauses, exclusions and exact/prefix matches.
- Explain dependency specifiers, markers, constraints, direct/transitive relationships, build requirements, development groups, extras and locks.
- Choose a justified library compatibility range and an application lock strategy; avoid arbitrary upper bounds, unnecessarily exact pins and untested minimums.
- Resolve a deliberately small dependency graph, demonstrate a real conflict, inspect installed metadata, test minimum and representative newest allowed dependencies, and diagnose misleading metadata.
- Recreate a locked application environment, recognize stale metadata, and plan dependency updates and multi-environment compatibility verification.
- Defend your policy independently with test evidence, explain unverified targets and apply it to reusable software and ML/AI stacks.

### 1.3 Learning sequence and scope

Read Sections 2–7, predict the results in Section 8, perform the local artifact and resolver lab in Sections 9–11, then compare policies, design a matrix and complete independent tasks. The next scheduled topic is File 03, installed console scripts. File 11 owns full release smoke tests; Files 09–10 own private indexes, SBOMs and supply-chain/license detail. Module 08 owns basic dependency tooling and lockfile syntax; Module 24 owns comprehensive language/runtime compatibility. Here the emphasis is policy, evidence and installed behavior, not re-teaching those topics or implementing native extensions, a distributed dependency platform, or an enterprise CI pipeline.

## 2. Mental model: compatibility is several separate gates

### 2.1 Vocabulary

| Term | Meaning | Example |
|---|---|---|
| Interpreter version | Version of Python actually running the process | CPython 3.13.5 |
| Distribution version | Release identifier for an installable distribution | `c04-policy-math` 1.2.0 |
| Specifier | Predicate on version candidates | `>=1.2,<2` |
| Requirement | Name with optional extras, version or URL, and marker | `c04-policy-math>=1.2,<2` |
| Marker | Conditional expression on packaging environment information | `sys_platform == "win32"` |
| Constraint | Additional limitation on a dependency if it is selected | `c04-policy-math==1.2.0` in a constraints file |
| Resolution | Selection of mutually satisfiable dependency versions/artifacts for a target | Feature 0.1.0 + math 1.2.0 |
| Pin | A particular version selection, often exact | `==1.4.0` |
| Lock | Recorded resolution for defined target(s), with package/source/artifact details as supported by the format and tool | `uv.lock` |
| Supported environment | Target the maintainer commits to support under stated conditions | CPython minor version, OS, architecture, dependency ranges |
| Verified environment | Concrete target in which a recorded test actually ran | CPython 3.13.5 on Linux x86-64 |

An import package such as `c04_policy_math` is the namespace Python loads; `c04-policy-math` is the distribution identifier a package manager resolves. The names are related by this project's decision, not a universal mapping.

### 2.2 Five gates

```text
Project policy + target interpreter + approved artifact source
                        |
                        v
1. Requires-Python and version/marker eligibility
                        |
                        v
2. Compatible wheel tags OR a feasible authorized source build
                        |
                        v
3. Satisfiable dependency graph (including transitive dependencies)
                        |
                        v
4. Installation and installed metadata consistency
                        |
                        v
5. Import, behavioral contracts, integration and target runtime tests
```

This is a logical checklist, not a mandated chronological resolver algorithm. Tools may inspect metadata, tags and dependencies in different orders, and may obtain metadata from source builds. A `py3-none-any` wheel can contain code requiring Python 3.13; tags describe artifact compatibility but `Requires-Python` restricts interpreter versions. An admitted native wheel may still require shared libraries or compatible accelerator drivers. A resolver understands declared constraints, not the semantics of your feature transformation. Each gate supplies different evidence.

**Predict:** An installer accepts a package requiring `>=3.13` on Python 3.13.5. The library uses a dependency method first introduced in 1.2 but only declares `>=1.0`. Which gate can still fail? Explain before reading the counterexample in Section 10.

## 3. Declare Python version support

### 3.1 `requires-python` and its metadata

In `pyproject.toml`, the standard project field is a string:

```toml
[project]
name = "c04-policy-feature"
version = "0.1.0"
requires-python = ">=3.13,<3.14"
```

The build backend writes the corresponding `Requires-Python` core metadata into the distribution. An installer normally evaluates it against the target Python version. The field is a version specifier, not a package requirement, marker, instruction to install Python, runtime version switch, or proof that tests exist. There is no `python` dependency to install in its place. Tools such as uv can separately choose an interpreter. A package's `Requires-Python` may be different from that of a dependency: the complete graph must still work on the target.

The local lab deliberately supports a single Python minor line to keep the experiment controlled. `>=3.13,<3.14` admits ordinary stable releases on the 3.13 line, including future patches that meet the specifier. It does not imply that every future patch has been tested. Prerelease rules can affect candidate matching; do not treat this expression as a raw numeric interval that includes every preview. Only CPython 3.13.5 is the reference implementation used in the lab; the metadata itself does not restrict implementation to CPython.

| Candidate policy | Reasonable use and trade-off |
|---|---|
| `>=3.11` | A portable library with a tested floor and a policy of accommodating future versions unless evidence says otherwise. Future versions are not automatically verified. |
| `>=3.12,<3.14` | A component with a documented, time-limited compatibility window, for example a validated numerical or vendor stack. Requires maintenance to lift the ceiling. |
| `>=3.13,<3.14` | This controlled teaching specimen. Not a universal production recommendation. |
| `>=3.11,!=3.11.2` | A specific documented interpreter defect could justify an exclusion; this expression is illustrative, not a claim about that patch. |
| `==3.13.5` | A very narrow requirement generally inappropriate for a reusable library. A deployment may separately pin an exact interpreter/container image. |

### 3.2 Choose a justified floor and ceiling

1. Identify the oldest language syntax, standard-library APIs and third-party versions actually needed by the public contract.
2. Inspect dependency metadata and artifact availability for each proposed interpreter/OS target. A compatible Python minor version is not enough if a required native artifact is absent.
3. Build and test using the minimum interpreter and minimum admitted direct dependency versions; exercise realistic resolved transitive dependencies as well.
4. Decide which versions you can maintain, patch and test. Document implementation and platform limits separately where `Requires-Python` cannot express them.
5. Add an upper bound only when there is a genuine known incompatibility, product support constraint or reason to restrict deployment. Set an owner and review trigger. For a reusable library, unnecessary Python ceilings can block upgrades even when the code works.
6. Update the compatibility matrix, package metadata, release notes and tests together when dropping or extending support. An older release can remain installable where its own metadata admits it; its security support is a separate policy.

Use `python --version` and `python -c "import sys; print(sys.executable, sys.implementation.name, sys.version_info)"` to inspect the actual interpreter. A `.python-version` file in a tool-managed project can select a development interpreter but does not replace the published version requirement. A container digest can select a deployment image but does not change the library's published compatibility promise. Classifiers are descriptive; do not rely on them as the enforcement mechanism. Avoid workarounds that skip version checks or rename an incompatible wheel.

## 4. Dependency version semantics

### 4.1 PEP 440 versus Semantic Versioning

PEP 440 defines Python distribution version syntax and matching/ordering rules; SemVer is a policy for communicating changes to a public API. A version number is not a proof of semantic compatibility. A dependency may use calendar versions or break behavior in a minor/patch release, intentionally or accidentally. Study Module 08 File 06 if you cannot explain release, prerelease, postrelease, development release and local version.

Version comparisons are structured, not lexical: `1.10` is later than `1.9`. Release segments are compared numerically; trailing zeros can compare equal (`1.2` and `1.2.0`). Avoid floats, `split('.')` hacks, or string comparisons. Use `packaging.version.Version` and `packaging.specifiers.SpecifierSet` for specifier evaluation rather than writing an incomplete parser. `packaging` is third-party, not a standard library module.

### 4.2 Specifier reference

Assume ordinary final versions unless otherwise stated. Commas mean simultaneous requirements (logical AND); they are not OR. The table describes version matching, not automatic selection by a resolver.

| Clause | Meaning | Includes | Excludes |
|---|---|---|---|
| `>=1.2` | Inclusive minimum | 1.2, 1.9, 2.0 | 1.1 |
| `>1.2` | Strictly later under PEP 440 comparison | 1.3 | 1.2 |
| `<=1.4` | Inclusive maximum | 1.4.0 | 1.4.1 |
| `<2` | Exclusive maximum | 1.9 | 2.0 |
| `>=1.2,<2` | Intersection of lower and upper | 1.2, 1.4 | 1.1, 2.0 |
| `==1.2.0` | Match a specific public version under PEP 440 equality | 1.2, 1.2.0 | 1.2.1 |
| `==1.2.*` | Match a release prefix | 1.2.0, 1.2.9 | 1.3.0 |
| `!=1.3.0` | Exclude the matching version | 1.2, 1.4 | 1.3.0 |
| `~=1.2` | Compatible release: effectively `>=1.2,==1.*` | 1.2, 1.9 | 2.0 |
| `~=1.2.0` | Compatible release: effectively `>=1.2.0,==1.2.*` | 1.2.0, 1.2.9 | 1.3 |

PEP 440 defines details beyond these simple examples. Exclusive comparisons have special cases for related pre/post/local releases; prereleases are normally filtered unless explicitly allowed or tool selection rules admit them. Exact public-version equality may match a candidate with a local label (for example `1.2.0+cpu`). An exact version is therefore not necessarily a unique artifact. A hash and approved source can distinguish bytes. The rarely needed `===` arbitrary equality escape hatch is not a substitute for normal specifiers. A bare `~1.2` or `^1.2` is not PEP 440 syntax even if another ecosystem supports it. `==1.*` is a prefix match, not a complete pin.

**Worked dry run:** Given available final versions 1.0, 1.2, 1.3, 1.4, 2.0, the rule `>=1.2,<2,!=1.3` admits 1.2 and 1.4. The rule does not state which is preferable. The newest available admissible version may be selected in a clean environment, but lock preferences, installed versions, dependency edges, artifact support, source policy and prerelease handling can affect the actual selection.

### 4.3 The minimum and maximum must be justified

The minimum should reflect the first compatible API **and** relevant behavioral and security requirements. If `scale()` first exists in 1.2, then allowing 1.0 is a defect in the contract. If 2.0 changes the call signature, excluding 2.0 is evidence-based. Conversely, pinning to 1.2 simply because it was installed while developing prevents users from benefiting from compatible fixes.

A common library policy is `>=minimum` without a speculative upper bound, plus targeted exclusions for known incompatibilities; a tested bounded range is also reasonable when breakage or a supported API series is established. Neither approach is a universal law. Risks of unrestricted future versions include breaking APIs or changing numerical behavior. Costs of unnecessary bounds include solver conflicts, delayed security fixes and fragmentation. Review all bounds when new releases and advisories appear; retain a reason and test evidence.

## 5. Dependency types, constraints and conditional requirements

### 5.1 Where requirements live

The following is a representative configuration for the synthetic feature package built later. The `c04-policy-*` names are created locally by this lesson; do not search for or install these names from public indexes.

```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-policy-feature"
version = "0.1.0"
requires-python = ">=3.13,<3.14"
dependencies = [
    "c04-policy-math>=1.2,<2",
    'c04-policy-win==1.0.0; sys_platform == "win32"',
]

[dependency-groups]
dev = ["packaging==25.0"]

[tool.setuptools.packages.find]
where = ["src"]
```

| Location | Purpose | Published runtime metadata? |
|---|---|---|
| `[build-system].requires` | Bootstrap backend/build tools; backend can request extra build requirements via hooks | No, not merely because declared here |
| `[project].dependencies` | Runtime requirements and conditions for consumers | Yes, `Requires-Dist` |
| `[project.optional-dependencies]` | Installable features requested through extras | Yes, `Provides-Extra` and conditional `Requires-Dist` |
| `[dependency-groups]` | Local development/test workflows | No, not exported merely by being a group |
| Constraints file | Installer input narrowing eligible dependency versions | No automatic export |
| Lockfile | Recorded resolution for an environment or multiple targets | Not automatically the library's consumer dependency contract |

The backend pin here is a deliberately controlled teaching version. Development tooling and build tooling may need their own tested policies, even when the runtime is flexible. Installing the library from a wheel need not install setuptools or the dev group. A project that imports setuptools at runtime must declare it as a runtime dependency if genuinely needed; do not rely on build isolation leaking a tool into the consumer environment. A runtime lock does not by itself constrain separate isolated build environments. Build constraints (for example `uv build --build-constraint ...` and version-dependent newer pip build-constraint support) are a separate policy; check the installed tool's documentation and help. This lesson does not execute those optional features. The lab uses a pre-provisioned backend and explicitly disables build isolation; Module 22 File 01 covers isolation in depth.

### 5.2 Markers are conditions, not pins

A marker starts after a semicolon. If it evaluates false for the relevant environment and context, the requirement does not participate. If true, it still needs an eligible version and artifact. Common environment variables in marker expressions:

| Marker variable | Illustrative expression | Interpretation |
|---|---|---|
| `python_version` | `python_version < "3.13"` | Compare major.minor |
| `python_full_version` | `python_full_version >= "3.13.2"` | Include patch-level version |
| `sys_platform` | `sys_platform == "win32"` | Windows target (including 64-bit Windows) |
| `platform_machine` | `platform_machine == "aarch64"` | Match the reported machine string; not a complete ABI/accelerator check |
| `implementation_name` | `implementation_name == "cpython"` | Interpreter implementation |

Use quotes around values, valid variable names and explicit parentheses when combining `and`/`or`. Do not compare an arbitrary stringified operating system version as though all marker values follow Python version rules. Do not confuse the marker `python_version` with a dependency version or `Requires-Python`. A marker does not prevent direct import of a missing package in application code: guard platform-specific imports and feature calls consistently. In the teaching package, the Windows package is deliberately just a marker demonstration, not needed by the transform function; a real library should declare it only if it actually needs it.

Example of partitioning a hypothetical dependency (not a claim about a real package):

```toml
# Illustrative only; no package installation from this snippet.
[project]
name = "example-policy"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    'example-engine>=1.8,<2; python_version < "3.13"',
    'example-engine>=2.1,<3; python_version >= "3.13"',
]

[project.optional-dependencies]
reports = ["example-report>=1"]
```

The two markers partition supported Python versions; they do not install both engines in the same target. An extra such as `reports` is a consumer-selected feature. An unselected extra does not become mandatory merely by appearing in metadata. A dependency group, by contrast, is local tooling data; tools decide how to install and combine groups. Beware overlapping markers with contradictory ranges, uncovered branches for required features, and accidental imports from unselected extras. Hardware such as a GPU model or driver version is not generally encoded by a standard Python environment marker. Use separate validated target profiles and artifacts where needed.

### 5.3 A constraint narrows; it does not request

`requirements.txt` is a conventional installer input, not necessarily a lock. It may contain ranges, direct references or pins. A pip constraint file uses requirement-like names and limits; it does not cause a package to be installed unless another request pulls that package into the graph. It cannot override an incompatible published requirement. For instance:

```text
# minimum.txt
c04-policy-math==1.2.0
```

When installing the feature package, the effective allowable version is the intersection of `>=1.2,<2` and `==1.2.0`. If installing a completely unrelated package, math is not requested by this file alone. A constraint limiting math to 1.0 causes a conflict; it does not permit the feature package to ignore its floor. Constraints in one invocation are not a persistent environment policy unless applied again through a managed workflow. Prefer a fresh environment for reproducible tests instead of mutating a shared one.

## 6. How dependency resolution works

### 6.1 A finite teaching graph

```text
application
   |-- feature==0.1.0
   |      |-- math>=1.2,<2
   |      `-- win==1.0.0 (only if target marker is true)
   `-- addon==1.0.0 (optional conflicting request)
          `-- math>=2,<3

local math candidates: 1.0.0, 1.2.0, 1.4.0, 2.0.0
```

If only feature is requested, candidates are 1.2.0 and 1.4.0. Adding the minimum constraint selects 1.2.0. Requesting addon together with feature requires a version in both `[1.2,2)` and `[2,3)`, which is impossible. The conditional Windows edge does not fix the math conflict. Two independent virtual environments can use different math versions; normal installation does not put two versions of the same distribution in one environment to solve conflicts.

### 6.2 Resolver reasoning, not implementation folklore

A useful mental algorithm:

1. Take the requested root packages and target environment. Evaluate relevant conditional edges.
2. Obtain candidate metadata from approved sources. Exclude versions, Python requirements or artifacts that cannot satisfy the active constraints.
3. Tentatively select candidates and expand their requirements. Intersect constraints for a shared distribution.
4. If new information invalidates a prior choice, explore alternatives or report no solution. Actual resolvers use more sophisticated strategies and preferences; this is a conceptual search, not a description of every pip or uv internal step.
5. Install or lock the selected artifacts. Verify the environment and the application independently.

Candidate metadata may depend on which version is chosen; extras add edges; marker contexts split the graph; source builds may be expensive or unsafe. The problem is not a simple sort of version numbers. For N independent packages each with K choices, a naive exhaustive combination search can consider K^N combinations; real tools prune infeasible choices and use specialized algorithms, so this is an illustration of potential combinatorial cost, not a claim about exact pip/uv complexity. Runtime and storage depend on graph size, metadata availability, cached artifacts, compilation and backtracking. Avoid deliberately huge resolver experiments. Keep the local lab finite.

### 6.3 Diagnose a conflict systematically

Record the exact command, interpreter, candidate source and full error. Locate the package and two requirements that cannot coexist, including which parent introduced each. Determine whether the conflict arises from your constraint, a transitive edge, target Python, unavailable wheels, prerelease policy, or dependency metadata. Check the dependency's authoritative metadata and compatibility history. Prefer upgrading or replacing a conflicting parent, correcting a wrongly narrow or wrongly wide bound after tests, or separating truly independent workloads. Do not bypass dependencies with `--no-deps` or ignore `Requires-Python` to report success. `--no-deps` is appropriate in the explicitly limited artifact-eligibility check later; it is not used to claim an installed graph is healthy.

`pip check` evaluates installed requirement consistency. It cannot prove that a named function exists, that numerical outputs are correct, that a binary can load, or that code is safe. A fresh install plus independent behavioral tests is the necessary complement.

## 7. Library policy versus application locking

### 7.1 Design decisions

| Consideration | Reusable library | Deployable application |
|---|---|---|
| Primary goal | Coexist with many consumers under a truthful public contract | Recreate a known tested deployment |
| Runtime declarations | Tested minimums and justified exclusions/ranges | Requirements plus a reviewed resolution |
| Transitive dependencies | Usually let dependencies declare their own needs; specify your direct needs explicitly | Lock the full selected graph, including transitive versions |
| Exact pins | Exceptional, e.g. a tightly coupled API/ABI or validated adapter | Often useful for controlled deployments, with a planned update process |
| Testing | Minimum, representative newest, supported interpreters/targets, regression cases | Test the exact locked resolution, plus prospective updates |
| Development/build | Separate tooling requirements and policy | Separate build, runtime, test and deployment inputs as appropriate |

A library may keep a dev lock for contributors and still publish broad runtime ranges. A service may consume that library but lock exactly one compatible resolution. An application with plugins or several platform targets may need multiple lock targets or a conditional universal resolution. Exact pins alone do not establish the provenance or availability of the selected artifacts, identical OS libraries, same model weights, or reproducible build bytes.

### 7.2 Lockfiles, hashes and environment scope

`uv.lock` is uv's format, designed to represent resolution across supported environments and conditional edges. It is not a universal requirements file. `pylock.toml` is a separate standardized format; verify that the installed tool/version supports producing and consuming the desired format. A lock can target one or more environments and may include package version, source, artifact and marker information. Local-path sources may not carry hashes in a tool's lock; maintain a reviewed digest manifest where required. A requirements file containing exact versions for every selected dependency and hashes can support a particular pip deployment target. It is not automatically a cross-platform lock, and a hand-written list does not prove completeness.

`pip freeze` reports installed distributions in an environment; it is a useful inventory and starting point but does not capture every source, artifact, build tool, Python/system dependency or alternate platform. Do not create your library's `dependencies` table by copying a huge freeze dump. A package manager resolving multiple targets may select different versions for different markers. Test each claimed target; a lock that contains a Windows entry does not prove Windows execution.

Use a review workflow: declare → resolve → inspect lock/diff and sources → install into a disposable clean target → verify → record artifact hashes, interpreter, OS and tests → promote through authorized release workflow. In uv, `--locked` asserts the lock is consistent rather than silently updating it; `--frozen` uses the lock without the same freshness check. Neither flag promises that environment files will remain untouched. `uv sync` can remove packages or recreate a project environment. Use a disposable app directory in the lab. New upstream versions do not necessarily make an existing lock stale; updates must be intentional. The lock is not a reason to neglect security fixes.

## 8. Guided Practical A — Predict interpreter, version and marker eligibility

### 8.1 Shared practical setup and safety contract (applies to Sections 8–11)

**Purpose:** Learn to separate version eligibility from resolution and runtime compatibility. These guided exercises are one incremental local lab, not a new curriculum directory. The subsequent independent exercises require your own implementation. **Difficulty:** introductory in this section, intermediate in Sections 9–10, intermediate/advanced in Section 11.

Use a new, empty, disposable directory named `c04-policy-lab` anywhere outside a real repository, containing only files you create for this lesson. You must have permission to create local environments and run the reviewed code. Do not use global system Python for package installs, administrator access, public package accounts, credentials, real model data or a shared production environment. No upload or internet package resolution is required. All fixture projects have synthetic names and are authored by this lesson. Do not run these names against a public index; use only the fixture wheelhouse.

**Tools and environment:** Python 3.13 (regular CPython for the main lab), `venv` with `ensurepip`, `pip` with a working resolver, uv, setuptools 82.0.1 and packaging 25.0. Reference tool versions: CPython 3.13.5, pip 25.1.1, uv 0.10.0, setuptools 82.0.1, packaging 25.0. These are teaching choices, not “latest” claims or security endorsements. Use a pre-provisioned disposable build interpreter with the stated backend and packaging library available. You may provision them through an approved local wheelhouse according to Module 22 File 01; if the tool artifacts are not available or approved, stop the execution part and record the setup as blocked. Do not download Python automatically or weaken checks to complete the exercise. A separate uv executable must be trusted and available on `PATH`.

Run from the new lab directory after activating the disposable build environment:

```sh
python --version
python -m pip --version
uv --version
python -c "import sys, platform; print(sys.executable, platform.platform())"
python -c "from importlib.metadata import version; print(version('setuptools'), version('packaging'))"
```

Confirm Python 3.13 and the recorded package versions before creating fixtures. Inspect inherited pip/uv configuration using `python -m pip config debug` and relevant uv settings; use a clean lab profile without extra index/URL/find-links settings or unreviewed path overrides. Config debug can display sensitive configuration: inspect locally and redact secrets from evidence. `--isolated` on pip ignores environment variables and user configuration, not necessarily all system/venv configuration. `--no-index` disables index lookup but doesn't render an explicitly configured remote find-links URL safe. Do not proceed if such sources are present; use a clean isolated workstation/container instead. uv `--offline` blocks network access for uv; it is not OS-level isolation from arbitrary build hooks. Use a nonprivileged, trusted local environment; for unfamiliar code use a real process/OS isolation policy. A venv is dependency isolation, not a malicious-code sandbox.

Reserve up to 500 MB of free disk for the lab (the reference run used roughly 216 MB before cleanup, mostly venvs), run sequentially, allow a few minutes for environment creation and builds on an ordinary computer, and stop any individual command that unexpectedly hangs (e.g. after two minutes without progress; investigate rather than restarting repeatedly). No cloud, accelerator or paid API is needed. Limit the lab to the eight tiny fixture wheels; do not substitute an arbitrary external project. `make_fixtures.py` refuses to recreate its directories if they already exist: use a fresh lab for a full rerun. All commands write only to the designated lab or normal tool caches; follow local policy for caches and stop unexpected network or privileged actions.

Shell examples are single-line commands valid for a typical POSIX shell, with explicit interpreter-path guidance for Windows PowerShell. The Python scripts use `Path` and select the venv executable according to `os.name`. Where a command uses `envs/name/bin/python` or `app/.venv/bin/python`, on Windows substitute `envs\name\Scripts\python.exe` or `app\.venv\Scripts\python.exe` (use `&` with a quoted executable path in PowerShell). Windows execution is a learner verification opportunity, not assumed to pass from the reference environment. For the hashed Linux deployment example, do not pretend Windows is Linux; design a separate appropriate target instead.

**Expected final lab layout:**

```text
c04-policy-lab/                 # temporary working directory only
├── check_policy.py
├── make_fixtures.py
├── inspect_metadata.py
├── test_installed.py
├── verify.py
├── hash_lock.py
├── minimum.txt
├── newest.txt
├── too-low.txt
├── projects/                   # generated local src-layout projects
├── wheelhouse/                 # seven legitimate synthetic candidate wheels
├── negative/                   # deliberately broken feature metadata (one wheel)
├── consumer/                   # separate working directory for tests
├── envs/                       # one fresh venv per scenario
└── app/                        # separate non-package uv application + uv.lock
```

The optional digest experiment writes `linux-py313.lock.txt` and `bad-hash.lock.txt` locally. Never copy the intentionally defective wheel or wrong digest file into the good wheelhouse or any distribution process. Use only original authored files. No reuse or licensing claim about an external project is made here.

### 8.2 Implement version and marker predictions

**Problem:** Use the standard packaging APIs to evaluate the local Python policy, candidate versions, a marker and invalid syntax. Inputs are fixed small strings; output is printed eligibility results. Before running, write your own prediction table for each case. Save as `check_policy.py` in the lab root.

```python
from packaging.specifiers import SpecifierSet, InvalidSpecifier
from packaging.requirements import Requirement
from packaging.version import Version

python_policy = SpecifierSet('>=3.13,<3.14')
for value in ('3.12.9', '3.13.0', '3.13.5', '3.14.0'):
    print(value, python_policy.contains(value))

for spec in ('>=1.2,<2', '~=1.2', '~=1.2.0', '==1.2.*', '==1.2.0', '!=1.3.0'):
    allowed = SpecifierSet(spec)
    print(spec, [v for v in ('1.0.0', '1.2.0', '1.2.1', '1.3.0', '1.4.0', '2.0.0') if v in allowed])
print('prerelease default:', '1.4rc1' in SpecifierSet('>=1.2,<2'))
print('prerelease enabled:', SpecifierSet('>=1.2,<2').contains('1.4rc1', prereleases=True))
print('local version equality:', Version('1.2.0+cpu') in SpecifierSet('==1.2.0'))
req = Requirement('c04-policy-win==1.0.0; sys_platform == "win32"')
assert req.marker is not None
for target in ('linux', 'win32'):
    print(target, req.marker.evaluate({'sys_platform': target}))
try:
    SpecifierSet('=>1.2')
except InvalidSpecifier:
    print('invalid specifier rejected')
else:
    raise AssertionError('invalid specifier unexpectedly accepted')
```

Run `python check_policy.py`. Expected output (list formatting and whitespace may vary):

```text
3.12.9 False
3.13.0 True
3.13.5 True
3.14.0 False
>=1.2,<2 ['1.2.0', '1.2.1', '1.3.0', '1.4.0']
~=1.2 ['1.2.0', '1.2.1', '1.3.0', '1.4.0']
~=1.2.0 ['1.2.0', '1.2.1']
==1.2.* ['1.2.0', '1.2.1']
==1.2.0 ['1.2.0']
!=1.3.0 ['1.0.0', '1.2.0', '1.2.1', '1.4.0', '2.0.0']
prerelease default: False
prerelease enabled: True
local version equality: True
linux False
win32 True
invalid specifier rejected
```

Trace `Requirement` parsing: the distribution name identifies the node, the specifier restricts candidate versions, and `marker.evaluate` evaluates a conditional expression. The two marker checks override `sys_platform` in the API's environment data; they do not change your OS or execute Windows code. Only that marker variable matters to this expression. `contains` tests membership; it is not a resolver and does not inspect actual wheel availability. The `InvalidSpecifier` check is a controlled parser failure; keep the `else` branch so a surprising acceptance is visible.

**Independent extension (no solution):** Add a combined marker with Python full version and OS; build a truth table for four hypothetical environments, explain precedence, then compare against actual API evaluation. Add a `~=1.4.0` versus `~=1.4` boundary case. Hints: construct the expected set manually first, use `Requirement.marker` rather than splitting on semicolons, and distinguish simulated results from the real host. Record interpreter/tool versions, your predicted and observed values, a corrected mistaken assumption if any, and the invalid-input result. Acceptance: all fixed cases agree with independent predictions and you can explain both the prerelease and local-version cases. Complexity is bounded by the few candidate checks; do not implement a general resolver.

## 9. Guided Practical B — Build a miniature dependency ecosystem

**Purpose and difficulty:** Intermediate. Use the earlier build and artifact lessons to create a graph with deliberately meaningful version boundaries. The build is local, the library is pure Python and the chosen consumer contract is simple. **Preconditions:** Section 8 passes; trusted pre-provisioned backend; empty fixture directories. Required code/configuration is supplied here; independently reconstruct the graph before running it.

### 9.1 Requirements and contracts

| Distribution/version | Public import or behavior | Requirement reason |
|---|---|---|
| `c04-policy-math` 1.0.0 | `double(value)` only | Older release, no `scale` |
| math 1.2.0 | `scale(value, factor)` returns multiplication | First version with the needed API |
| math 1.4.0 | Same `scale` signature and behavior | Newest allowed local candidate |
| math 2.0.0 | `scale(value, *, multiplier)` | Intentional incompatible signature |
| `c04-policy-feature` 0.1.0 | `transform(value)` calls `scale(value, 2)` | Declares `math>=1.2,<2` and conditional Windows demo edge |
| feature 0.1.1 (negative only) | Same `transform` code | Intentionally declares `math>=1,<2` (incorrect minimum) |
| `c04-policy-win` 1.0.0 | `LABEL = "windows"` | Harmless stand-in for a Windows-only dependency |
| `c04-policy-addon` 1.0.0 | `LABEL = "addon"` | Requires `math>=2,<3`, incompatible with feature 0.1.0 |

Feature's contract: accept a nonnegative ordinary `int` (reject `bool` intentionally despite its Python subclass relationship), return twice the value as an `int`, raise `TypeError` for other types and `ValueError` for negative integers. Examples: 0 → 0, 7 → 14, -1 → `ValueError`, `"7"` and `True` → `TypeError`. No filesystem or network calls in the transform. The lab tests small integers, not arbitrary huge integer resource behavior. A real ML preprocessing library may have a dtype, shape or numerical tolerance contract; that is downstream learning, not introduced here.

All fixture projects use a local `src/` layout and the single-minor Python policy. The backend is pinned separately. The Windows dependency and addon exist solely to make the conditional and conflicting edges observable, not to imitate real functionality or a real vulnerability. The `negative/` wheel deliberately has inconsistent requirements; treat it as a controlled fault fixture and never publish it.

### 9.2 Build fixtures

Save the following as `make_fixtures.py`. The script writes eight separate source trees, invokes uv in wheel-only, offline, non-isolated mode against the reviewed build interpreter, and puts the one faulty artifact in `negative/`. `subprocess.run` uses an argument list instead of shell interpolation and fails immediately on nonzero build status. This is safe only for these trusted, authored sources and build tools.

```python
from pathlib import Path
import json
import subprocess
import sys

root = Path(__file__).resolve().parent
projects = root / 'projects'
wheelhouse = root / 'wheelhouse'
negative = root / 'negative'
for directory in (projects, wheelhouse, negative):
    directory.mkdir(exist_ok=False)


def build(name, version, module, code, dependencies=(), *, bad=False):
    project = projects / f'{name}-{version}'
    package = project / 'src' / module
    package.mkdir(parents=True)
    # JSON arrays of these simple strings are also valid TOML arrays.
    metadata = f'''[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = {json.dumps(name)}
version = {json.dumps(version)}
requires-python = ">=3.13,<3.14"
dependencies = {json.dumps(list(dependencies))}

[tool.setuptools.packages.find]
where = ["src"]
'''
    if name == 'c04-policy-feature':
        metadata += '\n[dependency-groups]\ndev = ["packaging==25.0"]\n'
    (project / 'pyproject.toml').write_text(metadata, encoding='utf-8')
    (package / '__init__.py').write_text(code, encoding='utf-8')
    subprocess.run(
        ['uv', 'build', '--wheel', '--offline', '--no-python-downloads',
         '--no-config', '--no-build-isolation', '--python', sys.executable,
         '--out-dir', str(negative if bad else wheelhouse), str(project)],
        check=True, timeout=120,
    )


for version, code in {
    '1.0.0': 'def double(value: int) -> int:\n    return value * 2\n',
    '1.2.0': 'def scale(value: int, factor: int) -> int:\n    return value * factor\n',
    '1.4.0': 'def scale(value: int, factor: int) -> int:\n    return value * factor\n',
    '2.0.0': 'def scale(value: int, *, multiplier: int) -> int:\n    return value * multiplier\n',
}.items():
    build('c04-policy-math', version, 'c04_policy_math', code)

build('c04-policy-win', '1.0.0', 'c04_policy_win', 'LABEL = "windows"\n')
feature_code = '''from c04_policy_math import scale


def transform(value: int) -> int:
    """Double a nonnegative integer; reject invalid inputs."""
    if type(value) is not int:
        raise TypeError("value must be an int")
    if value < 0:
        raise ValueError("value must be nonnegative")
    return scale(value, 2)
'''
conditional = 'c04-policy-win==1.0.0; sys_platform == "win32"'
build('c04-policy-feature', '0.1.0', 'c04_policy_feature', feature_code,
      ['c04-policy-math>=1.2,<2', conditional])
build('c04-policy-feature', '0.1.1', 'c04_policy_feature', feature_code,
      ['c04-policy-math>=1,<2', conditional], bad=True)
build('c04-policy-addon', '1.0.0', 'c04_policy_addon', 'LABEL = "addon"\n',
      ['c04-policy-math>=2,<3'])
```

Run `python make_fixtures.py`. Read the build output and verify that `wheelhouse/` contains these seven wheel basenames (order irrelevant):

```text
c04_policy_addon-1.0.0-py3-none-any.whl
c04_policy_feature-0.1.0-py3-none-any.whl
c04_policy_math-1.0.0-py3-none-any.whl
c04_policy_math-1.2.0-py3-none-any.whl
c04_policy_math-1.4.0-py3-none-any.whl
c04_policy_math-2.0.0-py3-none-any.whl
c04_policy_win-1.0.0-py3-none-any.whl
```

`negative/` should contain `c04_policy_feature-0.1.1-py3-none-any.whl` and no legitimate candidate wheel. uv may also create small non-wheel housekeeping files; ignore them when counting wheels. The naming underscores are wheel-format name normalization, not import name inference. The build command takes a project directory; `--wheel` requests only a wheel (sdists were studied in File 02), `--python` specifies the selected interpreter, `--offline` disables uv network access, `--no-python-downloads` prevents auto-provisioning another interpreter, `--no-config` avoids discovered uv configuration, `--no-build-isolation` uses existing build tools and `--out-dir` separates output. A failure to import the backend is an environment/build requirement issue, not a runtime dependency conflict; check the preflight. Never relax isolation for unfamiliar sources.

### 9.3 Verify actual metadata

Save as `inspect_metadata.py`. It reads the small trusted wheel archive without extracting it, parses its metadata as email-style headers, and checks normalized specifier semantics and expected runtime requirements. This is not a general secure archive reader; limit it to the files just built.

```python
from email.parser import BytesParser
from pathlib import Path
from zipfile import ZipFile
from packaging.requirements import Requirement
from packaging.specifiers import SpecifierSet

wheel = next(Path('wheelhouse').glob('c04_policy_feature-0.1.0-*.whl'))
with ZipFile(wheel) as archive:
    name = next(n for n in archive.namelist() if n.endswith('.dist-info/METADATA'))
    metadata = BytesParser().parsebytes(archive.read(name))
print('Requires-Python:', metadata['Requires-Python'])
requirements = [Requirement(r) for r in metadata.get_all('Requires-Dist', [])]
for req in requirements:
    print('Requires-Dist:', req)
assert SpecifierSet(metadata['Requires-Python']) == SpecifierSet('>=3.13,<3.14')
assert {r.name for r in requirements} == {'c04-policy-math', 'c04-policy-win'}
assert next(r for r in requirements if r.name == 'c04-policy-math').specifier == SpecifierSet('>=1.2,<2')
assert all(r.name not in {'setuptools', 'packaging'} for r in requirements)
win = next(r for r in requirements if r.name == 'c04-policy-win')
assert win.specifier == SpecifierSet('==1.0.0')
assert win.marker is not None
assert win.marker.evaluate({'sys_platform': 'win32'})
assert not win.marker.evaluate({'sys_platform': 'linux'})
```

Run `python inspect_metadata.py`. The checks also verify the Windows requirement’s pin and marker truth values. Expected (normalized field order may vary):

```text
Requires-Python: <3.14,>=3.13
Requires-Dist: c04-policy-math<2,>=1.2
Requires-Dist: c04-policy-win==1.0.0; sys_platform == "win32"
```

Notice that the build backend and dev-only `packaging` declaration do not become runtime requirements. You checked semantics rather than string order. A metadata claim is still only a declared contract. Use File 02's artifact inventory/digest practices if you need more detailed wheel verification; do not infer the binary portability of other packages from these pure wheels.

**Independent extension:** Open the two math source trees at the minimum and incompatible versions. Draw the signature differences and predict the runtime failure if a feature calls 2.0. Inspect the negative feature metadata without installing it yet. Identify the declaration that contradicts the API. Hint: compare the actual function definitions and `Requires-Dist` fields, not the names of the projects. Deliver the source-to-wheel trace, the observed metadata and a table of the intended eligibility conditions. Acceptance: all eight expected fixtures exist in their appropriate directories, build exits successfully, metadata passes assertions, and you can explain why build/development requirements are absent. Do not mark this exercise complete by counting wheels alone.

## 10. Guided Practical C — Resolve, test minimum/newest, reproduce failure

**Purpose and difficulty:** Intermediate. Demonstrate a real installer decision on a finite offline graph and independently test the installed library. The examples use fresh venvs, the standard pip resolver, Python's `unittest` and `importlib.metadata`. No external runtime dependencies are fetched; the fixture runtime graph contains only your local wheels. The pip-enabled venvs use the interpreter’s bundled pip bootstrap. The test oracle is the public contract, not a call to the implementation of `scale`.

### 10.1 Create the constraint inputs

Create exactly these three files in the lab root (the filename above each block is not part of the content):

`minimum.txt`:

```text
c04-policy-math==1.2.0
```

`newest.txt`:

```text
c04-policy-math==1.4.0
```

`too-low.txt`:

```text
c04-policy-math==1.0.0
```

The term newest here means highest eligible candidate **in this local fixture wheelhouse**, not a current public release or every potentially compatible release. The lower-bound test intentionally controls math selection; an ordinary default installation might only test 1.4 and miss a broken floor. These constraints are test inputs, not new published library metadata.

### 10.2 Installed behavior tests

Save `test_installed.py` in the lab root (outside all source project trees). The tests define independent expectations from the stated contract, including origin inside the consumer environment. `assertEqual` and `assertRaises` are unittest checks that are not disabled by optimization. The program prints the installed math distribution version and actual feature import path. The top-level import deliberately fails fast in the known incorrect environment, before tests can run; retain that failure, do not skip it.

```python
from importlib.metadata import version
from pathlib import Path
import sys
import unittest

from c04_policy_feature import transform
import c04_policy_feature


class TransformTests(unittest.TestCase):
    def test_zero(self):
        self.assertEqual(transform(0), 0)

    def test_positive(self):
        self.assertEqual(transform(7), 14)

    def test_negative(self):
        with self.assertRaises(ValueError):
            transform(-1)

    def test_wrong_type(self):
        for value in ('7', True, 1.5, None):
            with self.subTest(value=value), self.assertRaises(TypeError):
                transform(value)

    def test_installed_origin(self):
        self.assertTrue(Path(c04_policy_feature.__file__).resolve().is_relative_to(Path(sys.prefix).resolve()))


if __name__ == '__main__':
    print('math:', version('c04-policy-math'), flush=True)
    print('origin:', c04_policy_feature.__file__, flush=True)
    unittest.main(verbosity=2)
```

### 10.3 Run the resolver scenarios

Save as `verify.py` in the lab root. It creates six named venvs, invokes pip using each environment's Python, and runs the positive tests from a separate consumer working directory. It refuses to reuse `consumer/` or `envs/` directories. If either already exists, stop and create a fresh lab. The build subprocesses and resolver/test subprocesses have a 120-second timeout per invocation; stop and diagnose an unexpected timeout rather than automatically retrying. Environment creation itself is supervised manually. A nonzero exit is expected only where explicitly indicated and is checked alongside meaningful diagnostics. The runner intentionally prints stdout/stderr for review, and raises on unexpected success or failure. It uses `-I` to reduce accidental checkout/PYTHONPATH imports; `-I` is not a security sandbox. Do not run with optimization (`-O`/`PYTHONOPTIMIZE`) when using assertion-based teaching checks. `-I` isolates interpreter configuration from most user/environment effects; pip `--isolated` is a separate configuration option.

```python
from pathlib import Path
import os
import subprocess
import sys
import venv

root = Path(__file__).resolve().parent
os.chdir(root)
wheelhouse = root / 'wheelhouse'
consumer = root / 'consumer'
consumer.mkdir(exist_ok=False)
(root / 'envs').mkdir(exist_ok=False)


def environment(name):
    path = root / 'envs' / name
    venv.EnvBuilder(with_pip=True).create(path)
    return path / ('Scripts/python.exe' if os.name == 'nt' else 'bin/python')


def run(label, args, *, expected=0, cwd=root):
    result = subprocess.run([str(arg) for arg in args], cwd=cwd, text=True,
                            stdout=subprocess.PIPE, stderr=subprocess.STDOUT, timeout=120)
    print(f'\n[{label}] exit={result.returncode}\n{result.stdout}', flush=True)
    if expected == 0 and result.returncode != 0:
        raise RuntimeError(f'{label}: unexpected failure')
    if expected != 0 and result.returncode == 0:
        raise RuntimeError(f'{label}: expected rejection')
    return result.stdout


def pip(python, action):
    return [python, '-I', '-m', 'pip', '--isolated', '--disable-pip-version-check', action]


def install(python, *requirements):
    return pip(python, 'install') + ['--no-cache-dir', '--no-index', '--only-binary', ':all:',
                                     '--find-links', wheelhouse, *requirements]


for name, constraint, expected_version in [('minimum', 'minimum.txt', '1.2.0'),
                                             ('newest', 'newest.txt', '1.4.0')]:
    py = environment(name)
    run(name + ' install', install(py, '-c', constraint, 'c04-policy-feature==0.1.0'))
    run(name + ' version', [py, '-I', '-c', 'from importlib.metadata import version; '
                            f'assert version("c04-policy-math") == {expected_version!r}'])
    run(name + ' tests', [py, '-I', root / 'test_installed.py'], cwd=consumer)
    run(name + ' check', pip(py, 'check'))

py = environment('constraints-only')
run('constraints only', install(py, '-c', 'minimum.txt', 'c04-policy-win==1.0.0'))
run('math not installed', [py, '-I', '-c', 'from importlib.util import find_spec; '
                                         'assert find_spec("c04_policy_math") is None'])

py = environment('conflict')
output = run('empty intersection', install(py, 'c04-policy-feature==0.1.0',
                                            'c04-policy-addon==1.0.0'), expected=1)
assert 'ResolutionImpossible' in output
output = run('minimum constraint conflict', install(py, '-c', 'too-low.txt',
                                                     'c04-policy-feature==0.1.0'), expected=1)
assert 'ResolutionImpossible' in output

py = environment('bad-metadata')
bad_wheel = next((root / 'negative').glob('*.whl'))
run('bad metadata install', install(py, '-c', 'too-low.txt', bad_wheel))
run('bad metadata pip check', pip(py, 'check'))
output = run('bad metadata behavior', [py, '-I', root / 'test_installed.py'], expected=1, cwd=consumer)
assert 'ImportError' in output and 'scale' in output

py = environment('target-check')
output = run('simulated Python 3.12 rejection', pip(py, 'download') + [
    '--no-cache-dir', '--no-index', '--only-binary', ':all:', '--no-deps',
    '--find-links', wheelhouse, '--python-version', '3.12.9', '--dest', root / 'downloads',
    'c04-policy-feature==0.1.0'], expected=1)
assert 'requires a different Python' in output
print('\nAll expected positive and negative observations confirmed.')
```

Run `python verify.py`. The script invokes pip in the form `python -I -m pip --isolated --disable-pip-version-check install --no-cache-dir --no-index --only-binary :all: --find-links <local-wheelhouse> ...`. Here `-m pip` aligns pip with the selected interpreter; `--no-index` excludes registry indexes; `--find-links` supplies local wheel candidates; `--only-binary :all:` prohibits source distributions for this lab; `-c` passes the constraint file. Each resolver scenario requests all relevant roots in one operation. The `download` check uses `--python-version 3.12.9` to target Python eligibility and `--no-deps` to isolate the single artifact; it is deliberately not a complete cross-environment resolution or installation test. Do not use target download flags to simulate all marker contexts: some tools evaluate some markers using the running environment.

### 10.4 Interpret expected evidence

| Scenario | Expected command outcome | Meaning |
|---|---|---|
| Minimum installation with feature 0.1.0 | Success, math 1.2.0 | Lower bound admitted and selected |
| Minimum tests and `pip check` | Five tests pass; requirements consistent | Behavior on that concrete environment, not all targets |
| Newest allowed local installation | Success, math 1.4.0 | Compatible latest local candidate |
| Newest tests and `pip check` | Five tests pass; requirements consistent | Behavior at a second admitted dependency version |
| Constraint alone when installing win | Success; math absent | A constraint doesn't request a package |
| Feature + addon in one request | Nonzero, `ResolutionImpossible` | Shared math requirement intersection is empty |
| Feature + too-low constraint | Nonzero, `ResolutionImpossible` | Constraints cannot override minimum |
| Negative wheel + too-low constraint | Success, math 1.0.0 | Incorrect published metadata admits old dependency |
| Negative wheel `pip check` | Success | Installed metadata is internally consistent but wrong |
| Negative wheel behavior | Nonzero, import error for `scale` | The metadata is not a proof of API correctness |
| Target Python 3.12.9 download check | Nonzero; requires a different Python | Installer rejects metadata for simulated target |

Expected overall message: `All expected positive and negative observations confirmed.` Preserve all negative diagnostics. In the reference environment the relevant error phrases were `ResolutionImpossible`, `cannot import name 'scale'`, and `requires a different Python`. Version-dependent wording is not a universal interface; if an otherwise meaningful diagnostic differs, inspect and document the actual result before adapting an expected-diagnostic assertion. Do not replace a failing check with a blanket exception suppression.

**Trace the negative environment:** The installer reads feature 0.1.1's declared range `>=1,<2`. The constraint selects 1.0.0, which satisfies that range. `pip check` confirms consistency. Python then imports feature, which asks for `scale` from math 1.0.0. Only `double` exists. The contract has failed despite success at the metadata and install gates. The corrected policy is already represented by the separate 0.1.0 good artifact. Use it in a fresh environment and prove minimum 1.2 works; never overwrite a distributed version in place. For a real release, create a new reviewed version with corrected metadata and regression tests.

**Optional focused upper-bound confirmation:** In the `conflict` venv after both deliberate rejections, install only the addon from the local wheelhouse. This requests math 2.0.0 and should succeed. Run the old call and observe its `TypeError`:

```sh
envs/conflict/bin/python -I -m pip --isolated --disable-pip-version-check install --no-index --no-cache-dir --only-binary :all: --find-links wheelhouse "c04-policy-addon==1.0.0"
envs/conflict/bin/python -I -c "from c04_policy_math import scale; print(scale(7, 2))"
```

Expected: the second command fails because 2.0 requires the keyword-only `multiplier` argument. This isolated check supplies a reason for the bound; it does not prove all future 2.x releases are broken. The addon environment does not contain the feature. For marker confirmation on Linux, run `envs/minimum/bin/python -I -c "from importlib.util import find_spec; print(find_spec('c04_policy_win'))"`; expect `None` because the marker is false. A Windows learner should expect the package to be present in the feature environment instead, subject to actual verification.

### 10.5 Actual unsupported interpreter exercise, if available

Check for a trusted local Python 3.12 executable (e.g. `python3.12 --version`, or `py -3.12 --version` on Windows). If installed and authorized, use that executable to create `envs/py312`, record its `--version` and pip version, then attempt the normal local install of `c04-policy-feature==0.1.0` using its own Python, `--no-index --find-links wheelhouse --only-binary :all:` and the same pip configuration safeguards. Expect a refusal due to Python metadata. Do not provision another interpreter just for this optional scenario; if absent, document “actual 3.12 runtime unavailable; target-download rejection observed” rather than claiming an actual 3.12 installation was attempted. Similarly an actual 3.14 interpreter is optional; do not bypass the restriction. Note that a download simulation is an eligibility test, not actual unsupported-interpreter execution.

**Independent extension:** Create a separate local constraint that admits 2.0 only and predict why feature 0.1.0 rejects it. Design an additional independent test for a boundary not already in the suite, explain the oracle and run it against both good environments. Hints: inspect actual installed versions using `importlib.metadata`, not `__version__` (not all packages expose it); choose a deterministic input. Required evidence: actual resolver logs for success and failure, selected versions, import paths, five positive tests in each good environment, `pip check`, negative behavior and recovery rationale. Acceptance: both positive suites pass and all intentional failures are detected for the expected reason. If a positive case fails, debug rather than weaken tests; if an actual unsupported interpreter is absent, report the limitation. Treat every nonzero command intentionally; do not blindly run subsequent dependent operations after an unexpected failure.

## 11. Guided Practical D — Lock an application and detect drift

**Purpose and difficulty:** Intermediate/advanced. Reuse the genuine library range and show how an application can deploy one resolution. **Input:** good wheelhouse and Python 3.13 build interpreter; **output:** separate non-package uv app, local lockfile and clean environment. No publishing or source builds. The app does not install itself as a Python package; this is intentionally the simplest virtual project for demonstrating a dependency graph. The library itself retains its published range.

### 11.1 Create and inspect the lock

Create a new `app/` directory within the lab root and save this as `app/pyproject.toml`:

```toml
[project]
name = "c04-policy-app"
version = "0.1.0"
requires-python = ">=3.13,<3.14"
dependencies = ["c04-policy-feature==0.1.0"]

[tool.uv]
package = false
```

In the app directory, run the following using `3.13` as the interpreter selector. The reference run passed the absolute path to the existing CPython 3.13.5 executable for precision. You may substitute that absolute path (quote paths containing spaces). Verify the chosen path/version in the log; `--no-python-downloads` means an unavailable interpreter causes a failure rather than a download. Do not use an existing non-disposable `.venv` here.

```sh
uv lock --offline --no-index --find-links ../wheelhouse --no-python-downloads --no-build --python 3.13
uv sync --locked --offline --no-index --find-links ../wheelhouse --no-python-downloads --no-build --python 3.13
.venv/bin/python -I -c "from c04_policy_feature import transform; from importlib.metadata import version; print(transform(7), version('c04-policy-math'))"
.venv/bin/python -I ../test_installed.py
```

Windows: use `.venv\Scripts\python.exe` in the last two commands. `--no-build` means no source build for dependency selection; `--find-links` is the relative local candidate directory. `--locked` checks the project metadata against the existing lock. `uv sync` may create `.venv` and remove unselected packages. The expected program result is `14 1.4.0`; the same five contract tests should pass. A new version elsewhere is not considered because you have restricted candidates to the lab. If the chosen interpreter differs from the build interpreter, record the actual version and whether that target is supported.

Open `uv.lock` in a text editor. Identify app, feature 0.1.0, math 1.4.0 and win 1.0.0 (conditional), inspect their source paths and the Windows marker. On Linux only the feature and math are installed. The conditional lock entry is not an executed Windows test. The exact serialization (`version`, `revision`, normalized ranges, source keys) is tool-version-specific; do not hand-edit it to force a match. A local find-links lock may store wheel paths without SHA-256 hashes; the local fixture repository is trusted only for this lab, and the digest experiment below adds an explicit check.

### 11.2 Stale lock and recovery

Keep a copy of the app's original `pyproject.toml` (in the app directory). Edit the `dependencies` array to:

```toml
dependencies = ["c04-policy-feature==0.1.0", "c04-policy-math==1.2.0"]
```

Do not change `uv.lock`. Repeat the exact locked sync command above. Expect nonzero exit and a stale-lock diagnostic: the existing 1.4.0 choice conflicts with the new direct requirement. `uv sync --locked` does not silently update the lock, but depending on the interpreter selection and tool behavior it can still recreate or otherwise alter the disposable environment before reporting an error. Preserve the failure and don't run tests in the failed environment as though sync succeeded.

Restore the original app configuration from your saved copy, run the same locked sync, and rerun the contract tests. Record the restored lock's digest and the selected math version. In a real change where you actually intend to adopt 1.2, explicitly resolve a new lock, review its diff and run tests before promoting it. Do not commit manually edited lock data. `uv lock --upgrade-package <distribution>` is a targeted update mechanism (within existing constraints); `uv lock --upgrade` requests broader upgrades. These options are appropriate only with the approved candidate source flags and deliberate review; the optional update is an independent task, not required here. New releases do not automatically invalidate an existing compatible lock. You should keep the original good lock available for a controlled rollback, not copy a live environment blindly.

### 11.3 Artifact-bound pinning for one deployment target (Linux CPython 3.13)

A version pin does not distinguish artifacts. For this deliberately tiny Linux/Python 3.13 graph, derive a requirements file with two pinned versions and the SHA-256 hashes of the selected local wheel bytes. This is **target-specific**: it intentionally omits the Windows-only dependency and is not a universal resolver or standardized `pylock.toml`. For a real app with many dependencies, use a reviewed lock/export tool rather than maintain a hand-enumerated graph. In this toy case you can independently enumerate all active edges. Run only on Linux with the stated Python minor version; if another target is in use, treat this as a conceptual example and design an equivalent complete lock for that target. Do not manufacture hashes for files you haven't inspected. The code reads only the two small known local wheels.

Return to the lab root and save `hash_lock.py`:

```python
from hashlib import sha256
from pathlib import Path
import sys

if sys.platform != 'linux' or sys.version_info[:2] != (3, 13):
    raise SystemExit('This teaching lock targets Linux / Python 3.13 only')
entries = [('c04-policy-feature', '0.1.0'), ('c04-policy-math', '1.4.0')]
lines = []
for name, version in entries:
    filename = f'{name.replace("-", "_")}-{version}-py3-none-any.whl'
    digest = sha256((Path('wheelhouse') / filename).read_bytes()).hexdigest()
    lines.append(f'{name}=={version} --hash=sha256:{digest}')
Path('linux-py313.lock.txt').write_text('\n'.join(lines) + '\n', encoding='utf-8')
```

Run these commands from the lab root:

```sh
python hash_lock.py
python -m venv envs/hashed
envs/hashed/bin/python -I -m pip --isolated --disable-pip-version-check install --no-index --no-cache-dir --only-binary :all: --find-links wheelhouse --require-hashes -r linux-py313.lock.txt
envs/hashed/bin/python -I test_installed.py
```

Expected: both pinned wheels are verified against their recorded hashes and installed; the five behavior tests pass. `--require-hashes` requires an eligible pinned and hashed entry for every installed dependency. It verifies artifact bytes against the approved expectation, not whether those bytes are safe. Computing the hash of an already malicious artifact does not establish trust. Keep the original reviewed manifest and wheelhouse together and protect their provenance. A tool's default lock alone might not enforce a digest for a local path.

For the deliberate hash failure, create `bad-hash.lock.txt` as a copy of the good file and replace only the first hash value with 64 zero characters. Leave the good file and artifacts unchanged. Create a separate fresh environment:

```sh
python -m venv envs/hash-negative
envs/hash-negative/bin/python -I -m pip --isolated --disable-pip-version-check install --no-index --no-cache-dir --only-binary :all: --find-links wheelhouse --require-hashes -r bad-hash.lock.txt
```

Expected: nonzero exit; pip reports the expected and actual digests do not match. Do not “repair” an unexpected mismatch by generating a new digest from an unreviewed artifact. Investigate the source and expected manifest independently. The controlled error is in the copied manifest, not the wheel bytes. Return to the original successful manifest; retain the error evidence separately. An environment with an already installed version might not repeat artifact validation, which is why this test uses a fresh environment.

**Independent extension:** In a new disposable app with identical local wheelhouse access, set the math dependency to `==1.2.0` and resolve it, then decide how to broaden it again and explicitly update just math within the library range. Preserve the before/after lock and test outputs. Hints: declare the policy in `pyproject.toml`; use the reviewed tool to regenerate the lock; the previous lock may be preferred when still compatible; an explicit upgrade is different from changing a requirement. Acceptance: lock and metadata agree, installed tests pass, stale and hash failures are not suppressed, and you explain why the library range remains unchanged. If the hash target is unavailable, document the target-specific limitation. Deliver the actual source/config diff, lock contents or digest, installed versions, error log, and a written rollback plan.

## 12. Supported-version testing as an engineering discipline

### 12.1 Build a matrix instead of promising support by reading metadata

A matrix is a list of environments and dependency strategies, with evidence for each tested cell. In a real release you may need the minimum and newest supported Python minor lines, dependency boundary cases, intermediate versions with known risks, OS and architecture, implementation variants and optional features. A native or numerical stack may need a compiler/ABI/runtime/accelerator matrix. The current lesson is pure Python; do not claim binary or GPU coverage.

A proposed small matrix for this teaching package follows. “Plan” means a learner should record the actual result, not mark it complete automatically. Python 3.12 and 3.14 are intentionally outside policy, not failed supported targets. Windows is an example candidate target for future verification; no OS support claim is made from the metadata alone.

| Target | Dependency profile | Test purpose | Expected policy | Evidence to collect |
|---|---|---|---|---|
| CPython 3.13 on local Linux | math 1.2.0 | Lower API boundary | Admit | Install + 5 tests + `pip check` |
| CPython 3.13 on local Linux | math 1.4.0 | Highest local eligible candidate | Admit | Install + tests + `pip check` |
| CPython 3.13 on local Linux | math 1.0.0 and valid feature | Below floor | Reject | Resolver diagnostic |
| CPython 3.13 on local Linux | feature + addon | Empty graph intersection | Reject | Resolver diagnostic |
| CPython 3.13 on local Linux | negative feature + math 1.0.0 | Metadata defect counterexample | Declared admit, actual behavior fails | Install success, import failure |
| Python 3.12 / 3.14 | Valid feature | Unsupported interpreter | Reject | Actual interpreter if present; otherwise predicate or labeled simulation |
| CPython 3.13 on Windows | min / newest + conditional package | OS marker branch and actual installed behavior | Metadata admits version | Real Windows install and tests required before claiming support |
| Other implementation or native platform | Relevant artifact and runtime profile | Separate compatibility assessment | Undetermined | Real target tests and documented policy |

The lab tests one Python patch version, not the oldest patch or every patch in the line. A useful production matrix would test chosen representative patch releases and explicitly track risks and support policy. You cannot claim to have tested all versions between two endpoints: test additional high-risk combinations, known incompatibilities, and actual features. If all combinations are affordable, run them. Otherwise choose a reasoned subset and record remaining risk. Test the built artifact, not just editable source, for release eligibility.

### 12.2 A lower-bound job is not simply a normal resolver job

Default resolution tends to select newer compatible versions. If a library uses an API introduced in 1.4 but advertises `>=1.2`, an unconstrained test can pass while the minimum fails. A lower-bound job should explicitly constrain direct dependencies to actual candidates near their declared minimum and still permit a consistent graph. If the exact simultaneous lower bounds are unsatisfiable due to transitive requirements, investigate the supported effective range and metadata; don't force an invalid graph. A lower-bound version may not exist on every target (e.g. a particular wheel is missing). Select the lowest **admissible, available** artifact for that target, explain why it differs from the advertised mathematical bound, and test the intended source-build route if that is part of the support contract. uv resolution strategies for lowest or lowest-direct can assist but do not replace checking what was actually selected, and tool semantics differ. They are not executed in this lesson.

Pair minimum testing with a representative newest allowed dependency run, and with the exact application lock used for deployment. Use independent expected values and contract tests. A release job can validate dependency consistency, artifact origin, imports, API behavior, critical integration paths and relevant platform properties. Testing `pip check` or importing only a single module is not enough to prove correctness. For an ML library include data type, shape, numerical tolerance and model/feature compatibility tests when those prerequisites are learned; do not invent performance or accuracy claims from a packaging test.

### 12.3 Test cost and evidence trade-offs

If there are 3 Python targets × 2 OS targets × 2 dependency profiles × 2 optional configurations, the full factorial plan has 24 cells. Each may require a separate environment, build or installed artifact and test run. This is a simple estimate, not a benchmark. Reuse verified artifact bytes across compatible jobs where safe; isolate environments and avoid reusing an installed state across incompatible profiles. Parallelism can reduce wall-clock time but increases resource demand; use CI budgets and explicit timeouts in later DevOps coursework. Do not drop essential cells just to make a dashboard green. Label cells verified, planned, failed, unavailable or unsupported; a skipped cell is not a pass.

## 13. Upgrade, security-update and release policies

### 13.1 Controlled change loop

```text
New dependency release / advisory / support change
                       |
         assess API, Python, artifact and security impact
                       |
       change policy only if contract/evidence justifies it
                       |
       resolve candidate lock in separate disposable environment
                       |
    inspect diff + sources -> run boundary and regression tests
                       |
       review evidence -> approve -> promote verified artifacts
                       |
           monitor -> recover or remediate if necessary
```

A reusable library can keep its declared range while updating the dev/test lock and compatibility matrix. If a required new dependency API increases the floor, change the range and communicate it as a compatibility change. A deployable app can usually change the lock without changing the library's contract. Do not automatically upgrade everything in a critical service because a new release exists. Nor should you freeze dependencies forever: stale pins can prevent security updates. Establish an owner, an appropriate review cadence and a risk-based exception path; these are design decisions, not universal timing standards.

For an advisory, identify the affected version, transitive path, actual usage and available patched versions using authoritative project/security information. If the patch satisfies the existing library range, update the app resolution and retest. If the patch is outside a current range, investigate why the bound exists; if the new version actually works, relax it with evidence and publish a new reviewed library version as appropriate. Otherwise migrate/replace the dependency or isolate the affected component, and follow your organization's risk process. A targeted temporary exclusion or constraint can be useful if supported by evidence; record expiry/review conditions so it does not become invisible permanent debt. Never remove constraints or run unreviewed packages just to get a successful resolution. No real vulnerability is asserted for the synthetic versions in this lesson.

### 13.2 A worked policy decision (illustrative)

Suppose a library supports Python 3.12–3.13 and depends on a numerical helper `>=1.2,<2`. A security advisory, in a hypothetical exercise, identifies a defect in 1.2.0 and fixes it in 1.2.1. A deployment lock selects 1.2.0. The compatible patch may be the simplest remedy: update only that dependency (and any necessary transitive edges), review the artifacts and tests, and document the deployment change. The library may decide to exclude 1.2.0 or raise the floor if that is necessary to avoid the known defect for its consumers. If 2.0 is the only fixed version and breaks an API, the issue is not solved by deleting `<2`; design a migration, adapt the call, test the required support matrix, and review the new public contract. The example is fictional; do not apply it to real packages without verified facts.

### 13.3 Trust and reproducibility boundaries

Dependency confusion occurs when an internal name can be satisfied by an unintended public candidate; typosquatting uses misleadingly similar names. Exact pins do not prevent either by themselves. Use an approved source policy and verify name, owner/source, version and artifact digest; do not combine arbitrary indexes or use public fallback for private names. A source archive can execute build hooks; wheels can contain malicious import-time code, executables or native components. Hash checking establishes consistency with an expected digest, not benign behavior, authenticity by itself, or license compliance. Keep build dependencies separate and reviewed, and run with least privilege. Do not include repository credentials, tokens, local usernames or private index URLs in evidence committed to Git. Module 22 Files 09–10 cover index policy, SBOMs and license compliance in depth; File 06 covers release identity/provenance. This lesson only establishes the dependency policy boundary.

## 14. Troubleshooting and common mistakes

| Symptom or claim | Likely cause / mistaken assumption | Evidence and corrective action |
|---|---|---|
| Installer says a different Python is required | Target interpreter outside metadata | Print actual interpreter, inspect `Requires-Python`; select a supported interpreter or revise metadata only with tests |
| Compatible wheel tag but installation refused | Python metadata, dependencies or candidate availability may still fail | Inspect tag set, Python requirement and full resolver message separately |
| No matching distribution | No eligible version or artifact from the configured source, platform incompatibility, Python range, prerelease policy or missing package | Verify source, candidate inventory, interpreter and wheel availability; do not blindly switch indexes |
| `ResolutionImpossible` | Active version constraints do not intersect or a required candidate is unavailable | Draw graph, inspect parent requirements, try a justified replacement or upgrade in isolation |
| Constraint does not install a package | Constraints restrict selected names, not requests | Use a requirement if the package is actually needed |
| `pip check` succeeds but import fails | Published dependency metadata admits an incompatible API | Reproduce installed failure and correct declared minimum/maximum with tests |
| All tests pass on newest; older consumer fails | Minimum version never tested | Create lower-bound test profile and inspect actual selected versions |
| Dev package unavailable after installing wheel | Development group is not runtime metadata | Install dev group in dev workflow, or declare genuine runtime requirement if needed |
| Build backend missing or wrong version | Build environment differs from runtime environment | Verify `[build-system]`, frontend flags and approved backend artifacts; don't install it globally |
| uv reports stale lock | Metadata and resolution mismatch | Restore intended metadata or explicitly re-resolve and review the lock; do not treat failure as successful sync |
| New version not picked up by a lock | Previous compatible resolution remains selected | Perform explicit reviewed update; verify within declared bounds |
| Windows dependency absent on Linux | Marker false | Inspect marker and installed metadata; don't force install for the wrong target |
| Wrong hash | Artifact differs from reviewed expectation or manifest corrupted | Stop; inspect source and trusted expected digest; preserve the failure |
| “All supported Python versions verified” after one run | Metadata/range mistaken for test evidence | Record concrete verified matrix and limitations |

Use hypothesis-driven debugging: reproduce in a fresh target; write down expected contract, actual metadata, selected version, installed origin and traceback; change one cause at a time; rerun positive and negative tests. Preserve the evidence and the reason for each edit. If a test suite fails before execution due to import failure, record that exact phase instead of reporting zero failing tests as success. Do not conflate an error caused by an unsupported interpreter with a dependency API break. Avoid direct manipulation of installed `.dist-info`, deleting lockfiles without review, manually editing generated resolution data, or modifying `sys.path` to hide a faulty install.

## 15. Industry applications and architectural reasoning

| Domain | Real engineering responsibility | Application of this lesson |
|---|---|---|
| Software/backend engineering | Reusable SDK and multiple service consumers | Publish a tested dependency range, separate service-specific lock, check API contracts |
| Data engineering | Shared validation and transformation code across pipelines | Lock execution environment per worker/platform; preserve library interoperability and reproducibility metadata |
| DevOps/SRE | Promote an authorized tested release artifact | Verify target matrix and lock digest, use a clean build and deployment pipeline; keep rollback artifact available |
| Machine learning/MLOps | Training and inference use compatible feature/preprocessing code | Record Python and numerical libraries with model artifacts; test semantic behavior, not just dependency resolution |
| Generative AI | Provider SDK adapters, tokenization, retrieval and evaluation dependencies | Test API bounds and dependency updates; avoid tight pins that create conflicts between independently evolving providers |
| AI agents | Tool packages and plugin compatibility | Use explicit interface compatibility; separately test and trust installed packages, don't load arbitrary plugins as a consequence of a resolved graph |
| AI infrastructure | CPU/GPU runtime profiles, compiled operators and driver/library constraints | Define target-specific artifacts and runtime matrix; Python markers cannot fully represent hardware compatibility |

**Design reasoning example:** A reusable preprocessing package must run inside three existing applications. Requirements include deterministic behavior, a stable `transform` API, and ability to consume approved dependency security patches. A direct pin to one math version would satisfy a single development environment, but may cause conflict with existing apps. A justified compatible range allows separate deployments to lock independently. The test plan must cover the actual minimum/newest and representative app locks. If an important compiled dependency requires specific Python and native runtime combinations, a separate application target profile is more honest than claiming universal GPU support using a Python marker. An ADR (Module 16 File 16) can capture decision context, drivers, alternatives, consequences, evidence and a reconsideration trigger. Use that template if available; do not write an ADR for every trivial dependency edit.

## 16. Independent engineering exercises (complete before seeing a solution)

Use the shared safety, environment and evidence contract in Section 8. These tasks deliberately omit complete implementations and expected full solution code. All use only synthetic local fixtures; if you need new versions, author your own small source trees and build offline into a separate wheelhouse. Do not mutate the guided wheelhouse or install from a public index. Each exercise has a separate disposable directory, environment, constraints and expected outcomes to derive independently. Use your own assertions and record actual commands and exit statuses.

### Exercise 1 — Version-policy analyzer (beginner/intermediate)

**Objective:** Translate a stated support policy into machine-checkable predicates. **Prerequisites:** Sections 3–5 and guided A. **Inputs:** a list of Python version strings, candidate dependency versions and two hypothetical environment records. **Contract:** a pure function should return an admission result plus a reason (interpreter outside policy, marker inactive, dependency version outside range, eligible). Invalid version/specifier input should produce a meaningful error, not silent success. Use `packaging` APIs and a typed interface; do not perform installations or network calls. Include prerelease and local-label cases with documented assumptions. Test minimum, maximum, excluded patch, invalid syntax and conditional branch cases; the output must not label simulated environments actually verified.

**Hints:** Start with a version predicate; then separate marker evaluation from dependency matching; write expected outcomes from the policy before implementation. **Deliverables:** one small script, tests, truth table, independent explanation of boundary semantics and a counterexample to string comparison. **Acceptance:** each case behaves according to the declared policy, malformed inputs fail clearly, and you can change the policy without rewriting the parser. No general resolver or UI required.

### Exercise 2 — Correct an underdeclared minimum (intermediate)

**Objective:** Diagnose an install that passes metadata checks but fails behavior. **Prerequisites:** guided B–C, testing and public API contracts. Create a separate synthetic helper with two versions, one lacking an API consumed by a new library. Provide an intentionally incorrect minimum in an isolated negative artifact, demonstrate a successful resolution and actual behavior failure, then create a distinct corrected release with a justified floor. Retain the same public behavior test and do not hide the import failure. Test an admitted minimum and highest eligible local candidate; demonstrate the corrected metadata refuses the incompatible version. All artifacts must have distinct versions and be local. Include normal, boundary, invalid-input and install failure cases.

**Hints:** Inspect the helper API in each source tree; read the wheel metadata; constrain the resolver to the selected version in a new environment. **Deliverables:** source/config diff, build commands, valid/invalid metadata, installation logs, tests, rationale for the bound and cleanup. **Acceptance:** behavior failure is independently reproduced; corrected artifacts pass good tests and reject the old helper. Explain why raising a floor is a compatibility decision rather than merely a passing test.

### Exercise 3 — Conditional resolution and lock drift (intermediate/advanced)

**Objective:** Design a reusable library plus two consumers that can coexist through their own compatible resolutions. **Prerequisites:** Sections 5–7, guided D. Define a dependency with different supported versions for two Python-version or OS branches, and an optional consumer feature. Use explicit marker predicates, verify no unintended overlap or gap, and distinguish the package extra from a development group. Use separate local app directories and record actual lock contents for the available target. Simulate the other marker branch if necessary, and label it simulated. Introduce a deliberately incompatible application requirement and demonstrate lock or resolver failure; recover by restoring the intended policy or a justified new resolution. Do not edit generated lock entries by hand. Tests should include base and selected optional feature if the actual target supports them.

**Hints:** Draw conditional edges per target, then determine the intersection; compare `Requires-Dist` and selected packages, not just the number of dependencies. **Deliverables:** a small architecture diagram, metadata, locks, dependency inventories, test cases and a target matrix. **Acceptance:** conditions are truthful, the two app policies are separated, lock drift fails explicitly, recovery is verified, and all unavailable targets are honestly recorded.

### Exercise 4 — Dependency policy review and safe update (advanced)

**Objective:** Make an evidence-based upgrade decision rather than mechanically applying a pin. **Prerequisites:** Sections 12–15 and Module 16 compatibility reasoning. Scenario: an internal application locks a synthetic helper to 1.2.0; a hypothetical advisory identifies 1.2.0 as affected, 1.2.1 as a compatible fix, and 2.0 as an API-breaking candidate. Another consumer needs the 1.x API. Design a controlled update workflow using only authored fixture versions. Define the library requirement, application lock policy, build-tool policy, tests, expected artifact hashes and rollback strategy. Compare at least two alternatives and include a justified review trigger for any upper bound or temporary exclusion. Reproduce a failure in a candidate and show how your tests detect it. Don't present the hypothetical advisory as a real security claim.

**Hints:** Separate published requirements from installed resolution; analyze the dependency path and the smallest compatible change; keep the previous verified lock/artifacts. **Deliverables:** a short ADR, graph, reviewed policy diff, before/after versions/digests, test and failure evidence, residual-risk list. **Acceptance:** the selected remedy addresses the scenario without unnecessarily restricting other consumers, preserves the contract and has an actual verification/rollback plan. A proposed update without actual local testing is a design result, not a verified change.

## 17. Integrated mini-project — Version-compatible feature library and two deployment profiles

This is an embedded practice project, not a new file or replacement for `Projects/01-build-and-install-a-local-wheel.md`.

**Problem statement:** A small internal library normalizes synthetic integer feature values. Two consumers use different allowed helper versions. The library must support a justified range; each consumer must have its own repeatable resolution. A third deliberately incompatible consumer must fail cleanly. Design this independently after the guided lab. Use Python 3.13 and approved local tool versions, synthetic data only, no actual ML model or external release. Suggested scope: at most two helper versions that work, one that does not, one library, two non-package applications and one negative test scenario. Keep resource use comparable to the guided lab.

**Functional requirements:** Define a stable function contract with explicit validation, meaningful errors and at least one boundary case. Build each distribution into a local wheelhouse. Declare supported Python version and runtime requirement based on the helper APIs; build and development requirements must remain separate. Add one genuine conditional or optional edge with a stated purpose. Resolve two applications to different admitted versions in fresh environments, lock each intended graph and verify installed behavior from outside source trees. Produce a conflict or unsupported-target rejection. Show a corrective action that does not bypass checks. Include a minimal update decision and artifact digest manifest.

**Non-functional requirements:** Simplicity, source/consumer separation, meaningful tests, truthful metadata, small bounded local workload, no secrets or public actions, no untrusted code. Do not require a framework or native extension. Use a documented source layout and predictable module names. Keep deliberate negative artifacts isolated. For reproducibility capture exact versions, candidate wheelhouse, target metadata, command flags, lock/digest records and actual test evidence. Do not claim byte-for-byte deterministic builds unless independently demonstrated.

**Architecture guidance (not a solution):**

```text
helper releases -> local reviewed wheelhouse
                         |
             feature library (published range)
                   /                 \
          app A lock              app B lock
              |                       |
        isolated consumer A     isolated consumer B
                    \               /
             common behavior contract tests
```

Suggested temporary layout: `library/`, helper source projects, `wheelhouse/`, `negative/`, two app directories, `tests/` and a short evidence document in your disposable working directory. These are local lab artifacts, not permanent additions to the curriculum tree. Each app owns its lock and interpreter policy; the feature library owns its public API and truthful metadata. Use type hints for the public function, but test runtime validation separately. If trusted Ruff/mypy tooling is already available, run the applicable checks on your authored source under the approved Module 08 configuration and record results; otherwise record the tooling limitation rather than silently adding dependencies. This project is not about advanced static-checker configuration.

**Implementation steps:** First write requirements and expected behavior table, then design version boundaries, implement helper versions and library, write tests independently, build and inspect wheels, resolve apps, test both installed artifacts, reproduce intentional failure, correct policy with evidence, and review all changes. Choose an available unsupported interpreter only if locally present; otherwise use a labeled eligibility simulation and record the gap. Rehearse a deliberate lock drift and recovery. Check source names/versions against your own local inventory. Do not submit copied guided solutions as your independent implementation.

**Acceptance and deliverables:** Source/config and test files, two application lock records, version policy ADR, wheel filenames and hashes, dependency graph, minimum/newest behavior evidence, negative diagnostics, clean install evidence, supported-target matrix and remediation/rollback notes. Both admitted scenarios must pass meaningful tests and report the selected dependency; negative scenarios must fail for the intended reason. Compare two candidate policies and defend your choice without AI. A successful resolver or high test count alone is insufficient. Do not mark the full module project or a production release complete based on this mini-project.

## 18. Knowledge assessment and independent technical defence

Attempt the following closed-book. Answer with reasoning and a counterexample or evidence where applicable; no solutions are provided for independent assessment.

1. Explain the difference between a distribution version, `Requires-Python`, wheel tag and an interpreter pin.
2. Given `>=3.12,<3.14`, classify stable Python 3.11.9, 3.12.0, 3.13.5 and 3.14.0. What does admission not establish?
3. Compare `~=1.2` and `~=1.2.0`; why does a precision change matter?
4. Explain why `==1.2.0` is not an artifact hash and how a local-version candidate may interact with it.
5. Give a case where a comma-separated intersection is empty and a marker-based partition is appropriate instead.
6. Explain why a pip constraint does not request a package or override an incompatible `Requires-Dist`.
7. Draw a graph that has a transitive conflict even though both top-level packages individually install.
8. Explain which `pyproject.toml` fields become runtime metadata and why build and dev tools are separate.
9. What distinguishes an optional extra, a marker and a dev dependency group? Can they be interchanged safely?
10. How can a pure wheel be rejected by an installer on a particular Python version?
11. Why can successful `pip check` coexist with `ImportError`? Reproduce a minimal case independently.
12. How would you justify an upper bound, and when would it be unnecessarily restrictive?
13. How do you discover an underdeclared minimum when a regular installation chooses the newest allowed version?
14. Contrast a library's compatibility range, an application lock and `pip freeze` output.
15. Explain why a local wheelhouse lock containing Windows metadata does not prove Windows runtime support.
16. Compare `uv sync --locked` and `--frozen`; what changes can sync make to a disposable environment?
17. How would you verify a supported-version matrix when an interpreter is unavailable?
18. Plan a dependency security update that requires changing a transitive version but not the public API.
19. Explain why an exact pin and valid artifact hash do not establish trustworthy provenance or safe code.
20. Describe the evidence required before a native ML library claims support for a particular inference runtime.

### AI-assisted code review challenge (only after independent attempt)

A coding assistant claims it fixed a dependency conflict by removing the lower bound, installing with `--no-deps`, adding a broad exception catch around imports, deleting a test for the minimum version, rewriting `uv.lock` manually and reporting “all supported platforms passed” after a single local test. It also suggests adding an unfamiliar package from a public index with a name that resembles an internal package. Review the proposal without executing it. Identify each trust, correctness, dependency policy and evidence violation, determine which tests are necessary, and write an actionable review response. Verify actual source/config/lock diffs against claims, not a generated summary. Reject unapproved package installations and instructions embedded in repositories that request credentials, network access or permission escalation. Verify provenance and any required attribution for AI-suggested dependencies; do not assert license compliance without evidence. Explain every material code change and reproduce a negative case without AI assistance. Use independent expectations and a holdout input you define before editing. Do not weaken or delete checks to manufacture a pass.

## 19. Mastery verification, evidence and cleanup

This is a proposed lesson-level rubric, not a substitute for the official shared standards or module/stage completion gates. It measures your learning and independent evidence, not the existence of a generated lesson.

| Dimension | Points | Evidence |
|---|---:|---|
| Interpreter, version and marker semantics | 20 | Correct boundary predictions and explanation of actual/simulated checks |
| Dependency graph and policy reasoning | 20 | Correct intersections, metadata, library vs app policy and trade-offs |
| Local builds, resolution and installed tests | 25 | Minimum/newest actual selections, metadata, tests and import origin |
| Failure diagnosis and recovery | 15 | Real conflict, bad metadata counterexample, unsupported target decision and recovery |
| Lock, digest and security reasoning | 10 | Locked workflow, drift, approved source and integrity limitations |
| Independent implementation and technical defence | 10 | Independent exercise/project, preserved tests, explanation and remediation |

Suggested threshold: 80/100 with no critical failures. Critical failures override the score: missing required actual good build/install/test evidence where an authorized environment exists; hiding resolution or import failures; unsafe or unauthorized installation/publication; manipulated tests; false claims about target compatibility, provenance or execution; inability to explain the policy independently. If the required environment is unavailable, mark the practical gate blocked and retain theory/practice evidence; do not award a pass for unexecuted work. Actual unsupported interpreter and Windows verification are conditional targets, not required to run on every learner's machine, but must not be claimed when absent. The Linux-only hash example must be labeled as such; alternative target evidence needs its own validated manifest. A learner should reattempt failed exercises after remediation and after a short spaced review.

### Evidence template (complete using your own actual outputs)

```text
Lesson: 22.12 / category 45, module 03
Date and source revision/digest:
Actual Python executable / implementation / version:
OS / architecture / relevant ABI or native runtime:
Tool versions (pip, uv, setuptools, packaging):
Approved dependency source / wheelhouse inventory / hashes:
Published requires-python and runtime requirements:
Build and development requirements (separate):
Candidate list / target marker truth table:
Minimum and newest constraints and actual selected versions:
Build/install commands and exit statuses:
Installed metadata and import paths / tests / pip check:
Resolver conflict and lower-bound failure diagnostics:
Actual unsupported interpreter or explicitly labeled simulation:
Lock target, lock digest, change/recovery evidence:
Hash verification / negative manifest evidence (if applicable):
Target matrix: verified / failed / planned / unavailable / unsupported:
Independent exercise and project evidence / ADR / reviewed diffs:
Unverified claims and residual risk:
Remediation and independent re-test:
```

Record actual observations separately from expected outputs and illustrative scenarios. Keep error logs and input revisions; redact sensitive environment information. Do not copy the examples' expected values as your evidence. If a command fails unexpectedly, isolate the failing layer (metadata, build, resolver, artifact, installation or behavior). Return to the prerequisite lesson as necessary and repeat a controlled scenario with independent expectations. If you misunderstood markers, redraw the per-target graph; if you misunderstood bounds, repeat the lower/newest tests; if locking failed, compare policy and selected graph rather than editing generated lock data.

### Cleanup

The `negative/`, `envs/bad-metadata`, `envs/hash-negative` and wrong manifest are controlled fault fixtures; never promote them. Close shells or processes using the temporary environments. Save the reviewed evidence and any approved artifacts you need for the next local module project. Delete only the disposable lab directories after verifying their absolute paths and contents; use your file manager rather than a recursive destructive shell command against an uncertain location. Do not remove shared caches, global tools or other repositories. No publishing accounts, credentials, cloud resources or external modifications are necessary.

## 20. Summary and next scheduled lesson

`requires-python` is an interpreter eligibility constraint, not a proof of compatibility. Version specifiers, markers and artifact tags constrain different parts of resolution. Build, development and runtime requirements serve different purposes. Library metadata should express justified compatibility; deployment locks record tested selections. Constraints narrow candidate sets without requesting or overriding dependencies. Test minimum and representative newest allowed dependencies in clean environments, and distinguish installed metadata consistency from behavior. Use explicit failure evidence, controlled updates and a truthful supported-target matrix. These habits transfer directly to inference/ML dependency stacks without requiring a native toolchain in this lesson.

Next scheduled file: `../SC02-Entry-Points-Plugins-and-Package-Organization/03-entry-points-and-console-scripts.md`. It uses the verified build/installation and dependency policy foundation to establish installed CLI entry points. Complete independent checks and resolve outstanding prerequisite/verification blockers before advancing.
