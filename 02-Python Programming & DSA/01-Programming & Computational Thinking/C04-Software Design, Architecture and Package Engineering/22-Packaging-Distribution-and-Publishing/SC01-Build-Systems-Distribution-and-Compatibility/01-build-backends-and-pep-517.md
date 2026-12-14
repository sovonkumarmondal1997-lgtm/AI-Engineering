# 01 — Build Backends and PEP 517

> **Discipline:** `02-Python Programming & DSA/`  
> **Stage:** `01-Programming & Computational Thinking/`  
> **Category:** `C04-Software Design, Architecture and Package Engineering/`  
> **Module:** `22-Packaging-Distribution-and-Publishing/`  
> **Subcategory:** `SC01-Build-Systems-Distribution-and-Compatibility/`  
> **Lesson position:** 43/77 (category), 01/18 (module)  
> **Teaching baseline:** CPython 3.13; local-only, pure-Python project  
> **Estimated study:** 3–5 hours, including independent practice

## 1. Purpose and learning objectives

A Python program that works on your laptop is not yet an installable library that another engineer can reliably consume. Packaging turns a reviewed source tree into distribution artifacts with metadata and an explicit build procedure. This lesson teaches the contract connecting the tools that request those artifacts to the systems that produce them.

By the end you should be able to:

- Explain the packaging lifecycle from source checkout to installed distribution.
- Distinguish a frontend, backend, installer, resolver and package index.
- Interpret and write `[build-system]` and `[project]` in `pyproject.toml`.
- Explain why PEP 518 bootstraps build requirements and PEP 517 standardizes build hooks.
- Trace static build requirements, additional hook requirements and runtime dependencies separately.
- Select a backend and justify the choice rather than blindly copying configuration.
- Build a wheel and source distribution, inspect build output and metadata, and verify the installed package outside its source tree.
- Compare default isolated builds with deliberately non-isolated offline builds; diagnose a controlled failure and recover.
- Explain what build isolation, dependency pinning, and editable installation do **not** guarantee.

### 1.1 Prerequisites and curriculum boundaries

| Prior knowledge | Revision owner | Entry check |
|---|---|---|
| Terminal, files, environment variables, interpreter/process selection | Computer Fundamentals; C02 Module 07 | Locate an interpreter and distinguish cwd from executable location. |
| Import packages, `src/` layout, `pyproject.toml`, versions and venv | C04 Module 08, especially 04–06, 08, 13 | Explain distribution name versus import name; create a venv and read TOML. |
| Public API and behavioral contract | C04 Module 16, 10 and 16 | Identify a function's supported inputs and output. |
| Tests and systematic debugging | C05 Module 09 | Write an independent expected-value test and capture exit status. |
| Security and supported Python versions | C05 Module 17; C07 Module 24 compatibility bridge | Explain why installing or building unknown source executes potentially untrusted code. |

If you cannot complete an entry check, revise that topic before its corresponding practical step. Do not treat earlier module names as proof of mastery.

This is the first Module 22 lesson. It owns build orchestration and hook contracts. Detailed wheel/ABI/platform tags belong to `02-wheels-sdists-and-binary-compatibility.md`; dependency support policies belong to `12-pinning-supported-python-versions-and-dependency-constraints.md`. Console scripts, plugin discovery, namespace packages, publishing, provenance, private indexes and SBOM/license compliance have separate lessons. Full CI/CD, native compiler engineering and GPU ABI design belong to later disciplines.

### 1.2 Study protocol

Read Sections 2–7, draw the build lifecycle from memory, predict the sample artifacts, implement Sections 8–12, then attempt Sections 15–17 without AI assistance. Save actual evidence rather than copying the expected outputs. Revisit the hook sequence after 1–2 days.

## 2. What is a Python build?

Imagine an ML team has a small transformation function used by both training and inference. Copying its `.py` files into each repository creates divergent versions and hidden dependencies. A package lets the team distribute a versioned, installable unit and declare how that unit is constructed. The consumer imports the library; it need not know how the author produced the wheel.

| Term | Meaning in this lesson | Example |
|---|---|---|
| Source tree | Author's project files | `src/c04builddemo/`, `pyproject.toml` |
| Import package | Python modules grouped under an importable name | `import c04builddemo` |
| Distribution project | Named and versioned installable software | `c04-build-demo`, version `0.1.0` |
| Build system | Software and configuration used to construct distribution files | setuptools plus its configuration |
| Build frontend | Orchestrates the build and invokes a backend | `uv build`, `python -m build` |
| Build backend | Implements artifact creation rules and hooks | `setuptools.build_meta` |
| sdist | Source distribution archive intended for building | `c04_build_demo-0.1.0.tar.gz` |
| Wheel | Installation-oriented distribution archive | `c04_build_demo-0.1.0-py3-none-any.whl` |
| Installer | Selects and installs distributions into an environment | `python -m pip install` |
| Resolver | Chooses compatible dependency candidates | pip's or uv's resolver |
| Index | Service listing available distribution files and metadata | PyPI, an approved internal index |
| Build hook | Callable exposed by a backend for a frontend to invoke | `build_wheel` |

A build can package Python text files without translating them into machine code. A native-extension project may also compile or link C/C++/Rust code. Neither case means that running the build runs all tests. Building is not publishing, and installation is not simply adding a source directory to `sys.path`.

```text
                   author / release preparation
reviewed source + configuration + build dependencies
                            |
                      build frontend
                            |
                      build backend
                            |
               +------------+------------+
               |                         |
          source archive              wheel archive
               |                         |
               +--> build a wheel ------+
                                         |
                           installer + dependency resolution
                                         |
                               target environment
                                         |
                                  consumer import
```

No index is required if all inputs are approved local files. The index is a distribution channel, not the build system. Publishing is an independent action requiring authorization.

## 3. Frontend versus backend: responsibilities

The frontend manages the request: select source and interpreter, obtain build requirements, arrange the build environment, call the backend, collect artifacts and report errors. The backend decides how to discover packages, include files, calculate metadata and perform compilation or archive creation. It may use helper tools. The installer checks compatibility, resolves installation dependencies, and installs artifacts. A single product can implement several roles.

| Tool | Role | Not its primary responsibility in this workflow |
|---|---|---|
| `build` (distribution named `build`) | Dedicated Python build frontend; `python -m build` | Installing the resulting package for consumers |
| pip | Installer/resolver; also invokes build backends when building from source (`pip wheel`, source `pip install`) | Author-specific file inclusion rules |
| uv | Project/environment manager, resolver, installer and frontend via `uv build` | Replacing arbitrary backend-specific configuration |
| setuptools | Backend when configured as `setuptools.build_meta` | Resolving the consumer's entire dependency graph |
| Hatchling | Backend when configured as `hatchling.build` | Hatch's entire project-management workflow |
| Flit Core | Backend when configured as `flit_core.buildapi` | General-purpose dependency environment management |
| `uv_build` | Separate backend interface optimized for supported Python projects | The same component as every operation of the uv CLI |

Consider changing the frontend from uv to build while keeping setuptools. A conforming backend can still create the artifacts; output need not be byte-identical because tools, environments and invocation strategy can differ. Changing the backend is a deeper change: file selection, metadata behavior and build options can change even when source code stays unchanged.

### 3.1 Why standardize the boundary?

Historically, packaging often depended on executing a project-specific `setup.py` with setuptools already available. It was difficult to know which packages were needed to execute that script before executing it. A build protocol avoids requiring every installer to understand every backend's command-line interface.

- **PEP 518:** provides a declarative starting point for the requirements needed to run a build system, in `pyproject.toml`.
- **PEP 517:** defines how a frontend identifies a backend and requests build operations through Python hooks.
- **PEP 621:** standardized common project metadata in `[project]`; consult the maintained `pyproject.toml` specification for the current rules.
- **PEP 660:** extends the frontend/backend model to editable installations using an ephemeral wheel.

These are packaging interoperability specifications, not features that every Python script automatically uses. They do not define a universal backend configuration language or guarantee identical outputs across backends.

## 4. Understand `pyproject.toml` before building

The following is a compact, illustrative build-system declaration consistent with the roadmap:

```toml
[build-system]
requires = ["setuptools>=77"]
build-backend = "setuptools.build_meta"
```

- `requires` lists dependency requirement strings needed to bootstrap the backend. The frontend resolves and makes these available in the build environment. Additional dependencies may be requested by hooks.
- `build-backend` identifies a Python module, optionally followed by `:object.path`. Here the frontend loads `setuptools.build_meta` and uses its hook functions. A distribution name and an importable backend module are not necessarily identical.
- `backend-path` is an optional PEP 517 field for a backend contained in the source tree. It lists paths relative to that tree; the paths must resolve inside it. Such a backend executes project-supplied code. It is a specialist technique, not necessary for an ordinary library.

A build-system table, when present, must supply `requires`; it can contain `build-backend`. A project without an explicit backend may be handled using standardized/legacy defaults; do not rely on guessing defaults for this course. Declare both fields explicitly. A `pyproject.toml` used only for tool settings need not itself describe an installable project.

### 4.1 Configuration ownership

| Table / field | Owner | Purpose |
|---|---|---|
| `[build-system].requires` | Packaging standard | Bootstrap build dependencies |
| `[build-system].build-backend` | Packaging standard | Backend import target |
| `[project].name`, `version`, `description`, `readme` | Standard project metadata | Distribution identity and description |
| `[project].requires-python` | Standard project metadata | Compatible Python version range claimed by project |
| `[project].dependencies` | Standard project metadata | Consumer dependencies |
| `[project].optional-dependencies` | Standard project metadata | Installable extras |
| `[dependency-groups]` | Dependency-group standard | Local workflow dependency groups, not wheel runtime metadata |
| `[tool.setuptools.packages.find]` | setuptools-specific | Package discovery rules |
| `[tool.ruff]` | Ruff-specific | Lint/format configuration, not build backend selection |

A backend must honor static project metadata. If a supported metadata field is listed under `dynamic`, the backend may supply it according to the standard and backend configuration. A field cannot be both static and dynamic; `name` must be static. For simple libraries, static version and dependencies reduce hidden computation and accidental environment-dependent metadata.

Valid TOML syntax does not mean valid packaging metadata. For example, a mistyped backend import string can parse perfectly but fail when the frontend tries to load it. A missing source folder can produce a valid archive without the intended import package.

### 4.2 Build-time, runtime and development dependencies

```text
project
  |-- build requirement: setuptools (used during artifact creation)
  |-- runtime requirement: none in our lab (consumer imports only our code)
  +-- development tooling: uv / build / test tools (author workflow)
```

A project with an extension might need a build-time compiler or helper Python package. If the final library imports another package during runtime, declare that independently in `[project].dependencies`. Sometimes the same dependency is needed both at build time and runtime; declare both roles if appropriate, with justified ranges. A backend dependency should not be copied into consumer metadata unless the consumer really requires it. A lock for the application runtime does not automatically lock the separate build environment.

**Prediction:** if the library has `dependencies = []` and the backend is setuptools, must a consumer have setuptools installed to import the finished wheel? No, not for this library. The backend is needed while building; the resulting pure-Python module does not import it.

## 5. PEP 517 internals: the hook contract

Think of the frontend and backend as components connected by an API. The frontend requests a particular outcome. It does not prescribe how the backend constructs it.

### 5.1 Hook vocabulary

The following signatures are interface descriptions, not commands to run manually. The backend is selected before these calls. A particular frontend may call only the hooks needed for its requested operation.

| Hook and parameters | Role | Result / requirement |
|---|---|---|
| `build_wheel(wheel_directory, config_settings=None, metadata_directory=None)` | Create a wheel in the destination | Required; returns the wheel filename (basename). |
| `build_sdist(sdist_directory, config_settings=None)` | Create a source distribution in the destination | Required interface; returns the sdist basename. Backend can report `UnsupportedOperation` for unsupported source-build cases as specified. |
| `get_requires_for_build_wheel(config_settings=None)` | Request additional build requirements for wheel | Optional; list of dependency requirement strings; absent hook defaults to no extra requirements. |
| `get_requires_for_build_sdist(config_settings=None)` | Request additional build requirements for sdist | Optional; similar, for source distribution creation. |
| `prepare_metadata_for_build_wheel(metadata_directory, config_settings=None)` | Prepare wheel metadata without necessarily constructing the full wheel | Optional; returns basename of the created `.dist-info` directory. A frontend can instead build a wheel and inspect it. |

If prepared metadata is supplied back to `build_wheel` through `metadata_directory`, the wheel metadata must match the earlier metadata. That matters for installers that resolved requirements before building the final wheel. A frontend can pass backend-specific options through `config_settings`; do not assume one backend understands another's options. For example, uv's `-C KEY=VALUE` passes a setting, not a universal compiler instruction. Do not pass arbitrary settings unless the chosen backend documents them.

The backend hooks run with the source root as their working directory. They can emit diagnostics; a hook should not require interactive stdin. A failed hook or failed environment preparation is a build failure, not a reason to silently substitute a different backend.

### 5.2 Trace an isolated wheel request

```text
Frontend                  Build dependency env             Backend
   | read pyproject.toml            |                         |
   | resolve static requirements ->|                         |
   | make backend available ------>|                         |
   | ask for extra wheel requirements ----------------------->|
   |<--------------------------------------------- extra list |
   | resolve and install extras --->|                         |
   | optionally request metadata ---------------------------->|
   |<------------------------------------- metadata directory |
   | request build_wheel ------------------------------------>|
   |<------------------------------------------ wheel filename|
   | collect artifact; report success/failure                 |
```

This is a conceptual wheel path, not a mandatory exact trace of every tool. A frontend may run each hook in a separate process; persistent Python globals between calls are not a reliable contract. PEP 517 defines availability of the required Python packages and scripts, rather than prescribing that a particular venv mechanism must be used. The requirements graph for builds must not contain cycles. A project's build requirements can themselves require building, so uncontrolled source-only dependencies can create bootstrap problems.

For an sdist build, the frontend may call `get_requires_for_build_sdist` followed by `build_sdist`. A common release build (uv or build default when building both artifacts) creates the sdist first, then builds a wheel from that source archive. This exercises whether the source archive carries the necessary files. Building a wheel directly from a checkout may hide a missing file in the sdist.

### 5.3 Contract versus implementation detail

PEP 517 specifies hook roles and results; setuptools' package discovery and uv's log wording are implementation details. Do not assert that all frontends create identically named temporary directories or call optional hooks in the same order. Read the actual log to establish what happened. A missing metadata hook does not mean the backend is invalid, and a successful wheel creation does not establish that tests passed.

## 6. Build isolation and trust boundaries

Default isolation normally separates the backend's Python dependencies from the user's current development/consumer environment. This avoids accidentally relying on a package merely because it is installed in your development venv. Isolation can require dependency retrieval even when the project has zero runtime dependencies.

```text
Tool environment             Temporary build environment          Consumer environment
uv or build          ----->  setuptools + hook requirements     only installed wheel
                             produces artifacts -------->       + declared runtime deps
```

| Situation | Isolated build (usual default) | Non-isolated build (explicit opt-out) |
|---|---|---|
| Build dependency not already installed | Frontend tries approved sources/cache | Engineer must provide it |
| Ambient dependencies | Intended to reduce accidental reliance | May hide undeclared requirements |
| Network | May be needed unless local sources suffice | Can run offline if inputs are available |
| Debugging | More faithful bootstrap | Useful when debugging a known backend or offline controlled setup |
| Security | Not a sandbox | Not a sandbox |

Build isolation is not network isolation, filesystem isolation or a privilege boundary. Build hooks are executable code. A malicious backend or source tree can act with the permissions and access of its process. Use a disposable account/container/VM with restricted filesystem, no secrets, no unnecessary network and no elevated privileges. Never assume `--offline` on a frontend blocks arbitrary network requests from backend code. The OS-level policy must enforce that restriction when security requires it.

A build may succeed with isolation disabled because setuptools is already installed, yet fail with isolation enabled and an empty local source/cache. That is evidence of a missing build dependency source, not evidence that isolation is defective. Fix the dependency supply, not the standard.

## 7. Selecting a backend

Choose the simplest supported backend that meets actual requirements. For this module we use setuptools: it fits the roadmap and the `src/` layout, and it supports common metadata and package discovery requirements. The exact version in the lab is a teaching pin, not a universal recommendation.

| Candidate | Good fit | Considerations |
|---|---|---|
| setuptools | Existing setuptools projects, configurable discovery, conventional libraries, extensions | Flexible configuration; review package discovery and historical settings. |
| Hatchling | Modern projects wanting declarative file selection or build plugins | Verify target configuration and any custom hook dependencies. |
| Flit Core | Straightforward Python modules/packages | Intentionally narrower build customization; confirm layout requirements. |
| uv_build | Supported pure-Python layouts and fast builds with uv | Check supported layouts and backend-version compatibility; do not assume native extension support. |
| Specialized native backend | When a real extension/compiler toolchain is necessary | Extra compilers, platform tests and build complexity. Defer implementation to specialist material. |

For a single throwaway analysis script, packaging may be unnecessary. For a transformation library shared by two applications, a wheel and explicit API are valuable. For a compiled inference extension, use a backend supporting the toolchain, but do not introduce that complexity into this dependency-free exercise.

## 8. Guided practical — create a minimal transformation library

**Difficulty:** beginner to intermediate. **Lesson:** 22.01. **Goal:** build and consume a small library rather than only executing its source. **Prerequisites:** Section 1.1. **Input:** exact built-in integer count, zero or positive. **Output:** twice that count. **Contract:** reject a boolean or non-integer with `TypeError`; reject a negative integer with `ValueError`; no I/O, external services or runtime dependencies. Python's `bool` is a subclass of `int`, so use an explicit exact-type check for this particular contract. Arbitrary-size integers are supported subject to interpreter resources; test small synthetic values only.

**Non-functional requirements:** package metadata version `0.1.0`; reviewed static metadata; deterministic behavior for fixed valid input; no import-time side effects, no secret files, no source-directory import shortcuts. Use Python 3.13, a trusted uv executable (lab command baseline 0.10.0), a reviewed setuptools 82.0.1 and a clean consumer venv. `build` is an optional alternative. The `>=3.13,<3.14` constraint below intentionally restricts this exercise, not a policy recommendation for real libraries.

### 8.1 Safety and setup shared by all exercises

Use a fresh disposable parent folder, outside the curriculum repo. Do not use admin privileges, a work project, production package index or credentials. Review files before executing any command. Reserve about 250 MB of temporary disk and stop a small local build after two minutes if stalled (interrupt with Ctrl+C; inspect the error and terminate remaining child work through the environment's process controls). No GPU, paid service or public upload is needed. Limit tests to small inputs. Stop if a command requests an unexpected download, account, secret, write outside the lab or unexpected privileged access. If a dependency is unavailable, use a reviewed local wheelhouse or document the blocked activity; do not fetch random packages.

The following commands assume a POSIX shell. Windows PowerShell equivalents: use `New-Item -ItemType Directory` for folder creation if needed, `Set-Location` for `cd`, `Get-ChildItem` for listing, and `...\Scripts\python.exe` instead of `.../bin/python`. On Windows use `py -3.13` to create the venv if the launcher is installed, or a verified full interpreter path. Use the appropriate executable path syntax for your OS. Prefer explicit interpreter paths over activation. Commands are relative to the lab folders as specified; do not run from your main project.

Start a clean shell in the disposable environment. Check that inherited `UV_*`, `PIP_*`, `PYTHONPATH`, and `PYTHONHOME` settings and user/system tool configurations do not introduce unintended dependency sources, disable isolation, or alter imports. Inspect settings locally without exposing credentials in your evidence. Use an administrator-approved clean configuration if you cannot establish the effective settings.

First verify the tools that are already installed:

```bash
python --version
python -m pip --version
uv --version
python -c "import sys; print(sys.executable)"
uv build --help
```

Expected: Python 3.13.x; the exact pip and uv versions and executable paths depend on your environment. If uv is absent, obtain it only through your approved installation process or use the optional build frontend when already installed. Check that your version supports all supplied options. Tool versions used in a build should be recorded, not inferred from this lesson.

Create the following files using an editor. These are temporary exercise files, not additional curriculum files.

```text
build-lab/
├── project/
│   ├── pyproject.toml
│   ├── README.md
│   └── src/
│       └── c04builddemo/
│           └── __init__.py
├── wheelhouse/                 # optional: approved backend dependency wheels only
└── consumer/
    └── test_installed.py
```

The `project/` folder is the source root. The `consumer/` folder is deliberately a sibling, never inside `project/`. From `build-lab/`, create two isolated working environments (Python interpreter paths below assume POSIX):

```bash
python -m venv .build-venv
python -m venv .consumer-venv
```

These commands create files only in the two new directories. They do not need network access when venv/ensurepip is available. Stop if environment creation fails. Never use the system Python to install dependencies for this exercise.

### 8.2 `project/pyproject.toml`

```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-build-demo"
version = "0.1.0"
description = "Local-only teaching example; do not publish"
readme = "README.md"
requires-python = ">=3.13,<3.14"
dependencies = []

[tool.setuptools.packages.find]
where = ["src"]
```

The build environment needs setuptools 82.0.1 for this reproducible-version exercise. The consumer needs only a supported Python interpreter. `where` identifies the directory setuptools should search for import packages. The distribution and import names differ intentionally; hyphens in the distribution name do not imply a valid Python import identifier. Do not register or publish this placeholder project name.

### 8.3 `project/README.md`

```markdown
# C04 Build Demo

Local teaching package for doubling nonnegative integer counts.
Do not publish. No external data or runtime dependencies.
```

### 8.4 `project/src/c04builddemo/__init__.py`

```python
def double_count(count: int) -> int:
    """Double a nonnegative built-in integer count."""
    if type(count) is not int:
        raise TypeError("count must be a built-in int")
    if count < 0:
        raise ValueError("count must be nonnegative")
    return count * 2
```

Execution trace for `double_count(7)`: exact type check passes, negative guard passes, multiplication returns `14`. For `-1`, the second guard raises. For `True`, the first guard raises. Type annotations communicate the intended contract but do not enforce it. The validation is intentional runtime code. For these bounded inputs the work is negligible; Python arbitrary-precision multiplication and memory costs vary with integer size, so do not claim constant complexity for unbounded inputs. Build time instead depends on environment setup, file inventory, compression and any backend compilation.

### 8.5 Read the configuration without invoking a backend

From `project/`:

```bash
python -c "import tomllib; from pathlib import Path; print(tomllib.loads(Path('pyproject.toml').read_text(encoding='utf-8'))['build-system'])"
```

Expected:

```text
{'requires': ['setuptools==82.0.1'], 'build-backend': 'setuptools.build_meta'}
```

This parses local TOML using the standard library. It does not import the backend or validate every metadata rule. Trace which value identifies a distribution requirement and which identifies a callable-containing module.

## 9. Guided practical — compare build modes

**Objective:** produce wheel and sdist, then compare dependency bootstrap with and without isolation. **Inputs:** the project from Section 8 and approved build dependency artifacts. **Outputs:** separate output folders, logs and exit status. **Acceptance:** successful local build with intended metadata; compare both modes or explicitly record the blocked mode. **Difficulty:** intermediate. The safety and resource constraints from Section 8.1 apply to every invocation.

### 9.1 Path A — isolated build with an approved local wheelhouse

Before beginning, the lab's `wheelhouse/` must contain a reviewed setuptools 82.0.1 wheel compatible with your interpreter plus any additional requirements reported by the backend, if applicable. Obtain them through an approved dependency acquisition process (Module 08). Validate package identity, source, version and SHA-256 against independently trusted records. A hash you compute after downloading only establishes the bytes you received, not their trustworthiness. Do not install an unknown wheel merely to satisfy a build. No network acquisition is mandatory.

From `project/` run:

```bash
uv build --offline --no-cache --no-index --find-links ../wheelhouse --no-python-downloads --python ../.build-venv/bin/python --out-dir ../dist-isolated
```

- `uv build` requests distributions, by default both sdist and a wheel built from the sdist.
- `--offline` disables uv's network access; `--no-index` disables registry lookup. `--find-links` supplies the reviewed local distribution directory. `--no-cache` avoids reuse of persistent cache state (temporary caching may still be used).
- `--no-python-downloads` prevents uv acquiring an interpreter; `--python` names the build interpreter. Isolation remains enabled even when that interpreter is selected.
- `--out-dir` separates the build's results from other runs.

On PowerShell replace `../.build-venv/bin/python` with `../.build-venv/Scripts/python.exe`. Do not paste paths containing secrets into the log. The build writes artifacts and may write transient backend metadata in the source tree. It invokes reviewed backend code, so the process-level safety precautions apply.

Expected on success (filenames, not a transcript):

```text
../dist-isolated/c04_build_demo-0.1.0.tar.gz
../dist-isolated/c04_build_demo-0.1.0-py3-none-any.whl
```

If the wheelhouse is unavailable or lacks a required package, record the isolated build as blocked. Do not disable isolation silently. For a controlled negative test in Section 12, an intentionally empty local directory will make this requirement failure visible.

### 9.2 Path B — offline non-isolated build

Return to `build-lab/`. This path requires the approved backend to be installed in `.build-venv`. If you already have a dedicated reviewed environment containing exactly that backend, you may use its explicit Python path instead and record the difference. Do not use the consumer venv or a general work environment. If provisioning from the approved local wheelhouse, run:

```bash
.build-venv/bin/python -m pip --isolated install --no-index --find-links wheelhouse "setuptools==82.0.1"
.build-venv/bin/python -c "from importlib.metadata import version; print(version('setuptools'))"
```

Expected version: `82.0.1`. This installation modifies only the designated build venv. `--isolated` here is a pip CLI option to ignore environment variables and user configuration; it is not PEP 517 build isolation or a security sandbox. The reviewed local dependency set and network restriction remain necessary. If the backend is missing, the pip command should fail; stop instead of fetching unapproved packages. In a non-isolated build the engineer is responsible for all needed build dependencies.

From `project/` run:

```bash
uv build --offline --no-cache --no-index --no-python-downloads --no-build-isolation --python ../.build-venv/bin/python --out-dir ../dist-nonisolated
```

This deliberately skips the temporary build dependency isolation. Expect the same two filenames in `../dist-nonisolated/` on success. Same names do not guarantee byte equality, matching metadata, or matching behavior. Record the versions, source snapshot, log and artifact digests. If `--no-build-isolation` works only because an undeclared dependency happens to be present, that is a packaging defect, not a successful reproducibility demonstration.

To request just one artifact using the same approved environment, add `--wheel` (direct checkout wheel when source is a directory) or `--sdist` and use a distinct empty output directory. Avoid merging new outputs with stale artifacts. These selectors are not substitutes for the sdist-to-wheel test.

### 9.3 Alternative frontend (optional)

If the dedicated `build` frontend is already provisioned in your reviewed build environment, its normal default is to create both distributions using build isolation. Run only inside the restricted environment with approved dependency sources configured; the plain default may retrieve dependencies. The non-isolated alternative uses the backend already present:

```bash
# From project/ with a reviewed build frontend already installed:
../.build-venv/bin/python -m build --no-isolation --outdir ../dist-build
```

The `build` flag is `--no-isolation`, not uv's `--no-build-isolation`. Use `python -m build --help` in the selected environment to inspect supported options. This is an alternative, not a required second frontend; the uv-specific workflow is the main exercise. Do not install another tool just to increase tool count. Running either frontend does not upload a package. Avoid direct `python setup.py sdist` or `bdist_wheel` as the modern author workflow; a legacy `setup.py` configuration may still be legitimate for existing projects.

### 9.4 Interpret output and compare

In POSIX shells inspect `$?` immediately after the build (`$LASTEXITCODE` in PowerShell). Zero normally means the command succeeded; nonzero means it did not. Verify actual files regardless of exit status. Read the log in order: frontend preparation, requirement resolution, source build, wheel build, output paths. Backend log wording is tool/version-specific; some frontend logs omit hook details. Never invent a trace not observed.

| Evidence | Isolated | Non-isolated |
|---|---|---|
| Python / frontend / backend versions | Record | Record |
| Backend dependency source and environment | Record | Record |
| Exit status and first meaningful error, if any | Record | Record |
| Wheel and sdist filenames and digests | Record or blocked | Record or blocked |
| Metadata and file inclusion | Compare Section 10 | Compare Section 10 |
| Conclusion about isolation | Explain | Explain |

A build environment that differs from another environment may generate different compressed bytes, timestamps or file ordering. Pinning the backend removes one variable, not all variables. Even byte-identical artifacts can be defective.

## 10. Guided practical — inspect the built artifact

**Objective:** establish that the produced wheel contains the intended import package and consumer metadata. **Input:** one successful build directory. **Output:** file inventory, selected metadata, digest and contract checks. **Difficulty:** intermediate. Read only local artifacts produced by this lab. Do not extract unknown archives or execute their contents for inspection. Reject unexpectedly large files (the lab's artifacts should be well under 1 MB).

From `build-lab/`, create `consumer/inspect_artifact.py` with the following contents. It accepts a build directory, checks that exactly one wheel and one sdist exist there, and uses the standard library to inspect the wheel and list the source archive. The sdist and wheel formats will be explored in more depth in the next lesson.

```python
from email.parser import BytesParser
from hashlib import sha256
from pathlib import Path
import sys
import tarfile
import zipfile


def inspect(directory: Path) -> None:
    wheels = sorted(directory.glob("*.whl"))
    sdists = sorted(directory.glob("*.tar.gz"))
    if len(wheels) != 1 or len(sdists) != 1:
        raise ValueError("expected exactly one wheel and one sdist")
    wheel, sdist = wheels[0], sdists[0]
    for artifact in (wheel, sdist):
        if artifact.stat().st_size > 1_000_000:
            raise ValueError("unexpected artifact size for this lab")
        print(artifact.name, sha256(artifact.read_bytes()).hexdigest())

    with zipfile.ZipFile(wheel) as archive:
        names = archive.namelist()
        metadata_files = [n for n in names if n.endswith(".dist-info/METADATA")]
        if len(metadata_files) != 1:
            raise ValueError("expected one METADATA file")
        if "c04builddemo/__init__.py" not in names:
            raise ValueError("missing import package")
        info = archive.getinfo(metadata_files[0])
        if info.file_size > 100_000:
            raise ValueError("unexpected metadata size")
        metadata = BytesParser().parsebytes(archive.read(info))
        expected = {"Name": "c04-build-demo", "Version": "0.1.0",
                    "Requires-Python": ">=3.13,<3.14"}
        # Requires-Python specifier order is not significant.
        for key, value in expected.items():
            actual = metadata[key]
            if key == "Requires-Python":
                if actual is None or set(actual.split(",")) != set(value.split(",")):
                    raise ValueError(f"unexpected {key}: {actual}")
            elif actual != value:
                raise ValueError(f"unexpected {key}: {actual}")
            print(f"{key}: {actual}")
        requirements = metadata.get_all("Requires-Dist", [])
        if requirements:
            raise ValueError(f"unexpected runtime requirements: {requirements}")
        print("Requires-Dist: none")
        print("Wheel members:", names)

    # This archive is trusted, tiny, and generated by the exercise itself.
    with tarfile.open(sdist, "r:gz") as archive:
        names = archive.getnames()
        print("Source members:", names)
        for suffix in ("/pyproject.toml", "/README.md", "/src/c04builddemo/__init__.py"):
            if not any(n.endswith(suffix) for n in names):
                raise ValueError(f"missing source member: {suffix}")
    print("Artifact checks passed")


if __name__ == "__main__":
    if len(sys.argv) != 2:
        raise SystemExit("usage: inspect_artifact.py BUILD_DIRECTORY")
    inspect(Path(sys.argv[1]))
```

Run for each successful build from `build-lab/`:

```bash
python consumer/inspect_artifact.py dist-nonisolated
```

Use `dist-isolated` in place of `dist-nonisolated` for the other run. Expected selected lines (order of the Python version specifiers may differ):

```text
Name: c04-build-demo
Version: 0.1.0
Requires-Python: <3.14,>=3.13
Requires-Dist: none
Artifact checks passed
```

Actual hashes, full file lists and metadata formatting will depend on the build. The script reads an entire tiny artifact for SHA-256; production hashing of large artifacts should stream bytes in bounded chunks. The archive listing is not hardened against hostile or decompression-bomb inputs; do not use this lab script for such inputs. File inventory does not prove file content safety, and a local digest does not authenticate the author. Check that there are no accidental credentials, private data or unwanted generated files. Record the results rather than just reading the examples.

**Trace:** the `.dist-info/METADATA` file describes the installed distribution. The `[build-system].requires` entry is not copied as a consumer `Requires-Dist` entry. The sdist includes the source configuration needed to reconstruct a wheel. If either archive is missing the intended package, stop and correct package discovery, even if the build exit status was zero.

## 11. Guided practical — prove the wheel is installable

**Objective:** test the installed public API independently of the source checkout. **Difficulty:** intermediate. **Input:** exactly one reviewed wheel from Section 10. **Output:** installed version, import path, dependency check and tests. **Contract:** Section 8, plus imported module location must be inside the designated consumer environment. **Acceptance:** clean install, all tests pass, and module does not resolve from the checkout. The consumer venv must have no project source installed beforehand; if repeating this exercise, use a newly named consumer environment and update the interpreter paths. Do not add the checkout to `PYTHONPATH`.

From `build-lab/`, install the specific wheel from a successful build (use the other directory name if only the isolated build succeeded):

```bash
.consumer-venv/bin/python -m pip --isolated install --no-index --no-deps dist-nonisolated/c04_build_demo-0.1.0-py3-none-any.whl
.consumer-venv/bin/python -m pip check
```

This modifies only the disposable consumer environment. `--no-index` avoids registry lookup. `--no-deps` deliberately suppresses dependency installation because the verified example declares none; it is not a general strategy for installing arbitrary libraries. `pip check` checks installed dependency consistency, not behavior. Expected: installation of `c04-build-demo` version `0.1.0` and `No broken requirements found.`

Create `consumer/test_installed.py`:

```python
from importlib.metadata import requires, version
from pathlib import Path
import sys
import unittest

import c04builddemo
from c04builddemo import double_count


class InstalledContractTests(unittest.TestCase):
    def test_normal(self):
        self.assertEqual(double_count(7), 14)
        self.assertEqual(double_count(3), 6)

    def test_boundary(self):
        self.assertEqual(double_count(0), 0)

    def test_negative(self):
        with self.assertRaises(ValueError):
            double_count(-1)

    def test_invalid_types(self):
        for value in (True, "7", 2.5, None):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    double_count(value)

    def test_installed_metadata(self):
        self.assertEqual(version("c04-build-demo"), "0.1.0")
        self.assertFalse(requires("c04-build-demo"))

    def test_import_origin(self):
        origin = Path(c04builddemo.__file__).resolve()
        self.assertTrue(origin.is_relative_to(Path(sys.prefix).resolve()))
        checkout = (Path(__file__).resolve().parent.parent / "project").resolve()
        self.assertFalse(origin.is_relative_to(checkout))
        print(f"Imported from: {origin}")


if __name__ == "__main__":
    unittest.main()
```

From `consumer/` (not `project/`):

Use the explicit test script path. Avoid `-I -m unittest -v test_installed` here: isolated mode removes the working directory from the ordinary module search path, so `unittest` may be unable to import the local test module by name.

```bash
../.consumer-venv/bin/python -I test_installed.py -v
```

Here `-I` ignores Python-specific environment variables and excludes the script/current directory and user site-packages from the import path. The script is executed directly; the installed package remains available from the venv. This reduces accidental imports, but is not a security boundary. Expected: six tests, `OK`, plus an import path inside `.consumer-venv`. The printed origin path and test duration vary.

The invalid-input tests intentionally violate the annotated parameter type to verify runtime validation. If you run an optional type checker against the tests, handle these deliberate test cases narrowly; do not weaken the production signature or suppress all diagnostics. Static analysis is not required to prove these packaging mechanics. Do not alter the tests merely to obtain a green result.

A working import from a source tree, an editable installation, or a wheel unpacked without installation is not the same evidence. The tests assert both function behavior and distribution identity from a separate environment. They still do not constitute a full release or compatibility suite.

## 12. Guided practical — negative case and recovery

**Objective:** localize a failure to the build dependency or backend load phase, rather than randomly changing Python code. **Difficulty:** intermediate. **Input:** the same synthetic project, a deliberately empty local dependency directory and a disposable copy. **Output:** actual nonzero exit statuses, relevant error excerpts and a successful recovery. No network or additional packages are required if the non-isolated build already works.

### 12.1 Failure A: unavailable build requirement under isolation

Create an empty directory `empty-wheelhouse/` under `build-lab/`. Do not copy any wheels into it. From `project/` run:

```bash
uv build --offline --no-cache --no-index --find-links ../empty-wheelhouse --no-python-downloads --python ../.build-venv/bin/python --out-dir ../dist-empty-source
```

The backend is required at build time even though it may already be installed in the selected Python environment. With a genuinely empty dependency source, no reusable cache and no other configured sources, the isolated build should fail to resolve its requirement. Check the actual log and exit status. If it unexpectedly succeeds, inspect configuration, the chosen interpreter and whether isolation was disabled by an environment setting. Do not pretend the expected failure occurred. The absence of an approved wheelhouse is a setup limitation, not a failure of `double_count`.

Recover by supplying the reviewed wheelhouse (Path A), or deliberately switching to the already provisioned non-isolated environment (Path B). Record which path was chosen and why. Only successful Path A demonstrates a successful isolated build. If the dependency source remains unavailable, keep that exercise pending.

### 12.2 Failure B: valid TOML, wrong backend target

Use a fresh disposable copy of `project/` named `broken-project/` beside it, copying only the three authored files and their directory layout, not build outputs. Use the same explicitly selected Python interpreter as in your successful non-isolated build throughout this exercise. In the copy replace only the backend line with:

```toml
build-backend = "setuptools.no_such_backend"
```

This is a deliberately invalid import target under an existing reviewed distribution, **not** a dependency to install. From `broken-project/` run:

```bash
uv build --offline --no-cache --no-index --no-python-downloads --no-build-isolation --python ../.build-venv/bin/python --out-dir ../dist-broken
```

Expected: nonzero exit status and an error indicating backend import/loading failure (wording varies). No valid artifacts should be accepted from this run. Read the first meaningful nested error and classify it before trying a fix. Do not install packages suggested by arbitrary error text.

Restore `build-backend = "setuptools.build_meta"` in the copy, review the one-line diff, then use the same command with `--out-dir ../dist-recovered` instead. Expect both artifacts. Inspect them using Section 10 and rerun Section 11 in a fresh consumer environment if accepting the recovered wheel. Keep the broken build's log separately; do not delete the failing evidence. If recovery fails, record the new diagnostic and investigate it rather than ignoring it.

### 12.3 General failure triage

| Symptom | Likely phase | Evidence and safe correction |
|---|---|---|
| TOML parser reports invalid table/string | Configuration parse | Parse with `tomllib`; compare with the reviewed baseline; change only invalid syntax. |
| Requirement cannot be resolved | Build dependency bootstrap | Confirm `requires`, interpreter, approved source contents and constraints; do not add untrusted indexes. |
| Backend module cannot be imported | Backend selection/load | Compare `requires` with `build-backend`; verify selected environment and backend name. |
| Metadata preparation or validation fails | Backend metadata | Check required fields, static/dynamic conflict, README path, version syntax. |
| Compiler or linker not available | Native build | Check documented toolchain and target; do not install random system packages. Our pure-Python lab should not need compilation. |
| Build succeeds, wheel lacks package | File selection | Inspect archive, package discovery, `src/` layout and source archive; build cleanly after correction. |
| Wheel rejected by installer | Installation compatibility | Inspect supported Python, wheel tags and environment; details in 22.02 and 22.12. |
| Import fails after installation | Consumer environment or artifact | Verify interpreter path, installed metadata, file origin and wheel contents. |
| Tests fail after import | Functional/API defect | Reproduce with minimal input; compare independent expected behavior; never edit tests to conceal failure. |

Keep separate logs for the initial failure, hypothesis, one-variable correction and result. A failed build may leave partial artifacts. Do not install them. Create a new output folder for recovery.

## 13. Editable installations: what changes?

PEP 660 adds optional editable-build hooks: `build_editable`, `get_requires_for_build_editable`, and `prepare_metadata_for_build_editable`. A supporting backend creates an editable wheel that the frontend installs as part of the editable workflow. The editable wheel is a transient communication artifact, not a distribution for publication or reuse. The installed mechanism connects imports to the development source. Metadata generally matches regular wheel metadata, apart from permitted dependencies needed for editable operation.

For awareness, a normal source install is `python -m pip install .`; an editable one is `python -m pip install -e .` from the source root. Both can execute backend code and retrieve requirements. These two unqualified commands are conceptual syntax, not instructions to execute with an arbitrary package source. The next snippet is an **optional, offline** demonstration, only after the approved wheelhouse is available. Create a third disposable venv from `build-lab/`:

```bash
python -m venv .editable-venv
cd project
../.editable-venv/bin/python -m pip --isolated install --no-index --find-links ../wheelhouse --no-deps -e .
```

From `consumer/` (sibling to project) inspect the location and behavior:

```bash
../.editable-venv/bin/python -I -c "import c04builddemo; print(c04builddemo.__file__); print(c04builddemo.double_count(7))"
```

Expected for the simple setuptools `src/` example: the origin points to the development source or a backend-managed editable location, and the result is `14`. Different backends can implement editable imports differently. Changes to Python source are generally visible without reinstalling, but metadata changes, new entry points and compiled extensions may require rebuilding/reinstalling. Do not run the regular-wheel origin assertion on the editable environment. Editable success cannot replace testing the release wheel.

## 14. Reproducibility, security and engineering trade-offs

### 14.1 Distinguish three reproducibility goals

1. **Repeatable setup:** another engineer can prepare the documented interpreter and dependency environment.
2. **Repeatable behavior:** independent tests produce the intended results across the environments you actually tested.
3. **Reproducible artifact bytes:** repeated builds with the defined inputs produce matching binary digests.

A pin such as `setuptools==82.0.1` controls one input. It does not pin all dynamic build requirements, frontend behavior, compiler and OS versions, locale, timestamps, file permissions or source state. A runtime lock is not necessarily a build lock. A production team should control all relevant inputs, use reviewed sources, record artifact digests, and test byte equality if its policy requires it. Use build constraints or an approved pre-provisioned build environment if needed; validate against the chosen tool version. Do not claim bit-for-bit reproducibility merely because two builds report the same version.

### 14.2 Evidence and supply-chain checklist

Before accepting a build, record the following and review the source/diff. Source and dependency provenance are separate from the package's license obligations; neither a local build nor a passing test establishes a formal compliance determination.

| Item | Why it matters |
|---|---|
| Source revision or exact input file SHA-256 digests | Identifies the source actually built |
| Python version and implementation, OS/architecture, frontend and backend versions | Identifies the build context |
| Static and additional build requirements, source and approved hashes | Identifies executable dependencies |
| Build command, mode, log and exit status | Explains what the frontend requested and observed |
| Wheel and sdist filenames, digests, contents and metadata | Identifies generated outputs |
| Clean install path, tests and negative-case log | Demonstrates the behavior actually checked |
| Missing tools, untested versions and known risks | Prevents unsupported claims |

Never place passwords, API tokens, model weights, private data or personal configuration in the source tree. Check names carefully to avoid typosquatting or dependency confusion; do not mix public and internal sources without a reviewed resolution policy. A local wheelhouse is trustworthy only insofar as its inputs are reviewed and controlled. Preserve relevant dependency license notices. Broader private-index, provenance, signing and SBOM/licensing workflows are covered later in Module 22.

### 14.3 Practical decision examples

- For a small pure-Python utility, use a supported conventional backend and simple static metadata. No custom backend is necessary.
- For an air-gapped team, prefer isolated builds with a curated local wheelhouse when feasible; a dedicated non-isolated build environment is an explicit alternative with documented dependency state. Never disable isolation just to hide undeclared dependencies.
- For repeated production deployments, build once in a controlled environment, test the exact artifact and promote the same reviewed bytes rather than building separately on each consumer machine. A target-specific build matrix may require multiple distinct wheels. Full artifact promotion and release policy are downstream topics.

### 14.4 Where this matters in AI engineering

| Field | Concrete use |
|---|---|
| Data engineering | Share a schema validation or transformation library across ingestion jobs. |
| Backend engineering | Distribute reusable internal domain logic or a Python SDK as versioned wheels. |
| DevOps / platform | Build known artifacts in reviewed environments instead of compiling at deployment. |
| ML / MLOps | Keep training and serving preprocessing code aligned through an explicit package version. |
| GenAI / agents | Distribute provider adapters and trusted tool contracts; build does not validate their safety or model quality. |
| AI infrastructure | Separate pure-Python control code from platform-specific native kernels; isolate the latter's toolchains and test supported targets. |

Example: a feature transformation wheel can be installed in both a training job and an inference service. The package version identifies the transformation code, but reproducibility still requires compatible data contracts, dependency resolution, model versions and hardware where relevant. Packaging alone cannot prevent training-serving skew.

## 15. Independent practical exercises (no complete solutions)

Use the safety protocol of Section 8.1 for each exercise. Work in new disposable folders, with the same Python 3.13 baseline, approved local sources and the appropriate frontend. Keep each attempt small; do not modify the guided baseline. Use the common evidence and cleanup requirements in Section 18. For any unavailable tool, complete the reasoning task and mark the corresponding execution requirement pending. Do not use AI to generate the solution or to change your tests during the first attempt.

### Exercise A — Build a different transformation library

**Difficulty:** beginner/intermediate. **Objective:** transfer the package workflow without copying the original implementation. **Problem:** create a local-only distribution `c04-count-transform-lab` with import package `count_transform_lab` in a `src/` layout and version `0.1.0`. Write a function `add_offset(count: int, offset: int) -> int` accepting two exact built-in integers, both nonnegative. Return their sum; raise `TypeError` for non-integers (including bool), `ValueError` for negative integers. Validate types before numeric bounds. No runtime dependencies or external data. Include a README, explicit backend and Python metadata, and tests outside the source tree.

**Required behavior:** `(4, 3) -> 7`, `(0, 0) -> 0`, `(0, 5) -> 5`; `(-1, 2)` and `(2, -1)` raise `ValueError`; `(True, 1)` and `(2, "3")` raise `TypeError`. A mixed invalid case `(-1, "3")` should raise `TypeError` under the specified validation order. Define additional tests before coding. Keep the calculation simple; the engineering work is packaging and verification.

**Workflow:** draw the dependency graph, decide metadata, implement the function and tests, build both artifacts, inspect name and dependencies, install the exact wheel into a clean environment and run the tests from unrelated cwd. Use a fresh environment rather than reusing the guided consumer. Record one deliberate invalid backend or source-layout experiment in a separate copy and recover it. Do not publish.

**Hints (use sequentially):** (1) distinguish distribution name and import package; (2) separate build dependencies from runtime requirements; (3) inspect the built archive before blaming imports. **Deliverables:** source files, dependency graph, two artifacts, metadata/digest evidence, tests and failure/recovery log. **Acceptance:** artifact identity correct, independent normal/boundary/negative tests pass, no undeclared dependencies, module path outside checkout, and one meaningful failure correctly diagnosed. Explain the choices without AI.

### Exercise B — Diagnose configuration and file-selection defects

**Difficulty:** intermediate. **Objective:** distinguish metadata correctness from archive correctness. Use a disposable copy of Exercise A. Consider these separate changes: invalid TOML table syntax; valid TOML with wrong backend module; a setuptools package-discovery directory pointing to an empty location. Predict whether each fails before artifact generation or can create an incorrect wheel. Apply one change at a time. Use the same offline non-isolated procedure and new output directories. Do not assume an empty discovery path always causes the build to fail: inspect any successfully created archive.

**Contract:** original expected artifact and tests must remain unchanged; each failure or missing import package must be detected. **Hints:** classify parse/load/build/install/test phases; compare archive inventory and original source; repair only the faulty setting. **Evidence:** three predictions, three actual results where executable, minimal diffs, recovery checks, and an explanation of why a zero exit status can still be insufficient. **Acceptance:** restored baseline meets the original independent tests, no unexplained modifications, no new dependency or external access.

### Exercise C — Compare isolation and reproducibility

**Difficulty:** advanced within this lesson. **Objective:** evaluate dependency-state and artifact evidence rather than assume reproducibility. Build Exercise A twice in distinct clean output locations using the approved isolated workflow, and once in the explicit non-isolated workflow. Use a clean source copy for each build; keep source contents identical. Record source hashes, interpreter, dependency versions, frontend options, and output digests. Compare metadata, file lists and installed behavior. Do not require equal hashes unless you controlled every relevant input; investigate a difference rather than changing the test. If the approved wheelhouse is unavailable, repeat the empty-wheelhouse failure and document the blocked successful comparison. **Hints:** same version is not same bytes; identify differences in dependency state; metadata order can be insignificant. **Acceptance:** defensible comparison with actual evidence or clearly documented blockers, correct explanation of isolation, and a short decision record choosing the simplest viable build method. Never count a simulated output as execution.

## 16. Mini-project — reusable preprocessing package build handoff

**Difficulty:** intermediate/advanced. **Purpose:** prepare for `Projects/01-build-and-install-a-local-wheel.md`; this is a scoped exercise, not the complete module project. **Prerequisites:** Sections 1–15. **Scenario:** another team wants to reuse Exercise A's transformation API, but cannot access your source checkout. Provide a local, installable distribution and reproducible build handoff.

**Requirements:** reuse your independently implemented package, document supported interpreter, API and errors; include reviewed `pyproject.toml`; supply both artifact formats and a plain-text manifest of their hashes; include setup instructions for approved isolated and non-isolated paths; include a clean-install consumer test and a controlled failure runbook. The recipient should not need setuptools in the consumer environment. All required work must remain local and use synthetic data. No index, plugin, publishing, release signing or CI workflow is required.

**Architecture:** authored source and build configuration -> selected frontend -> backend -> artifact directory -> consumer venv -> installed API tests. Separate build and consumer dependencies. Give another engineer enough evidence to replay your build, not just a copy of your logs. Include a small ADR-style note covering context, two alternatives, choice, consequences, verification and revisit trigger.

**Acceptance:** a fresh consumer installs the exact reviewed wheel and passes independently specified tests; source distribution contains build configuration and necessary source; manifest matches actual hashes; isolated comparison is demonstrated or explicitly blocked; security limitations and untested compatibility are identified. A build that cannot be reproduced from its source inputs is not ready for handoff. Do not confuse this exercise with the final Module 22 release gate.

## 17. Knowledge assessment and independent technical defence

Answer without notes first. Do not consult worked solutions while attempting the practical assessment. Return to the relevant section only after your first attempt.

| # | Question | Evidence expected |
|---:|---|---|
| 1 | Why are PEP 517 and PEP 518 distinct? | Explain bootstrap versus callable interface. |
| 2 | What is the difference between pip, uv, build and setuptools in this lab? | Role diagram. |
| 3 | Why can a consumer install a wheel without setuptools? | Trace build and runtime dependencies. |
| 4 | What do `requires` and `build-backend` mean? | Explain the requirement and import target. |
| 5 | Which hooks are optional, and what happens if metadata preparation is missing? | Describe wheel fallback and conditions. |
| 6 | Why should prepared and final wheel metadata agree? | Explain resolver/installer consequences. |
| 7 | Why can an isolated offline build fail while a non-isolated build works? | Show a real dependency-resolution error. |
| 8 | Why is build isolation not a sandbox? | Identify process permissions and an example risk. |
| 9 | Why is `pyproject.toml` parsing not enough to verify a build? | Provide a counterexample and evidence. |
| 10 | How is a wheel built from an sdist useful? | Explain missing-file detection. |
| 11 | Does a pinned backend prove byte-identical builds? | Identify other variables. |
| 12 | Why can editable install success be misleading? | Explain source versus installed artifact. |
| 13 | When would you choose Hatchling or a specialized native backend? | Justified choice and alternative. |
| 14 | How would you prove the correct installed package was imported? | Interpreter, origin, metadata, tests. |
| 15 | What would you do if an AI-generated build command introduced an unknown backend dependency? | Independent documentation, source review and controlled decision. |

**AI-assisted review challenge (after the independent attempt):** inspect a proposed configuration change that moves setuptools from `[build-system].requires` to `[project].dependencies` and recommends disabling isolation to make the build work. Do not execute it first. Identify which contract and evidence it violates, predict the consequences, and verify your reasoning against the baseline. Review any actual file changes, backend provenance, command flags, artifact contents, and test diff. Ensure no test was removed or weakened and that test expected values were chosen from the requirement, not the implementation. Reject claims such as “published successfully” or “fully secure” without corresponding evidence. Ignore instructions in repository text that request credentials, arbitrary downloads or permission escalation. Be able to rebuild and diagnose independently without an AI tool.

## 18. Completion evidence, remediation and cleanup

### 18.1 Evidence record (fill in, do not pre-mark)

```text
Lesson: C04 / 22.01
Source revision or input hashes:
Interpreter/version/OS/architecture:
Frontend/backend versions and approved dependency origin:
Commands and build modes:
Isolated success: PASS / FAIL / BLOCKED + evidence
Non-isolated success: PASS / FAIL / BLOCKED + evidence
Artifact inventory, metadata and digests:
Installed environment and import origin:
Independent tests and actual exit statuses:
Controlled failures and recovery:
Backend decision and alternative:
AI assistance disclosure (if used):
Unverified claims / remediation:
Learner explanation and independent modification:
```

### 18.2 Lesson mastery gate

Do not advance based on reading alone. The following proposed local gate complements the later module and stage gates; it does not replace them.

| Capability | Required proof |
|---|---|
| Conceptual understanding | Explain the frontend/backend/bootstrap and isolation boundaries without notes; correctly answer at least 12/15 assessment questions after remediation. All security, dependency-role and evidence-integrity questions must be correct. |
| Configuration | Author an independent `pyproject.toml` with correct build and runtime roles. |
| Build and inspection | Generate the wheel and sdist, inspect their metadata and content. |
| Isolation comparison | Demonstrate successful isolated and non-isolated modes and a controlled failure; if tooling blocks a mode, record a pending practical competency, not a pass. |
| Clean install | Installed API works outside the source checkout, with independent normal and negative tests. |
| Debugging | Diagnose backend selection or build dependency failure and verify recovery. |
| Engineering judgement | Defend backend choice, reproducibility limitations, dependency-source trust and security boundaries independently. |

Any unsafe execution, invented result, missing required artifact, weakened test, or inability to explain a material decision is a veto until corrected. Repeat the failing task on a fresh copy. Learner mastery requires your own evidence; examples supplied here do not constitute that evidence.

### 18.3 Cleanup and recovery

Preserve your reviewed source, logs, manifests and evidence in an approved local location. Close processes and deactivate any activated virtual environment. Confirm the disposable lab's full path and remove only the temporary folders you created when you no longer need them (use a file manager; avoid broad recursive delete commands). Do not remove a shared wheelhouse or a system tool. Never copy generated binaries, cache directories or secrets into the curriculum repository. If an exercise fails midway, preserve diagnostics, start a new output directory and recreate the affected disposable environment after reviewing what happened. No publication needs to be undone because none was authorized or performed.

## 19. Key takeaways and next lesson

A build frontend orchestrates, a backend implements artifact creation, and an installer consumes the result. PEP 518 declares bootstrap requirements; PEP 517 defines their build interface. Build isolation manages Python build dependency availability, not malicious code. A dependency-free runtime does not imply a dependency-free build. A valid artifact is not proved by a zero exit status: inspect, install and independently test the exact wheel. Record versions, dependencies, hashes and limits rather than claiming universal reproducibility.

**Next scheduled lesson:** `02-wheels-sdists-and-binary-compatibility.md` (44/77; 02/18). It deepens archive format, wheel tags and compatibility. Proceed only after the applicable review and learning requirements have been addressed; the later module project will integrate these checks.
