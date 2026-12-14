# 05 — `pyproject.toml`, Lockfiles and uv

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `08-Modules-Packages-Dependencies-and-Code-Quality/`  
**Subcategory:** `SC02-Project-Layout-Environments-and-Dependency-Management/`  
**File:** `05-pyproject-lock-files-and-uv.md`  
**Sequence:** Category 05/77 · Module 05/19  
**Teaching baseline:** Python 3.13; uv 0.10.0 for the executable examples. These are instructional versions, not claims about the latest releases.  
**Level:** Beginner → intermediate → applied engineering  
**Study estimate:** 4–6 hours, followed by independent practice and the mini-project.

## 1. Purpose and measurable learning objectives

You can now organize an importable Python package, separate a CLI from its computation, build an installable distribution, and verify it from outside its source tree. Imagine that you share the source of an evaluation utility with two engineers. Both install a dependency named `featuretools` from their approved source, but at different times. They might receive different compatible versions, and those versions might in turn require different versions of other packages. The same project source can therefore lead to different execution environments. This is a dependency-engineering problem, not necessarily a Python programming bug.

A maintainable project requires a declaration of its intended requirements, a repeatable selection of compatible dependencies, and an environment that realizes that selection. It also needs verification of the resulting program. These are different jobs.

This lesson teaches the relationship between the project declaration (`pyproject.toml`), the dependency resolver, the uv-specific lockfile (`uv.lock`), the project environment (`.venv`) and executable Python code. You will create a small uv project, inspect its configuration, resolve real synthetic distributions offline, run a CLI, deliberately invalidate the lock, repair the mismatch, and reproduce the installation in a clean environment.

By the end, independently:

1. Explain the roles of `[project]`, `[build-system]` and `[tool.*]` without confusing them.
2. Read basic TOML, identify invalid syntax and distinguish parsing from schema validation.
3. Express Python and package-version requirements and distinguish them from selected versions.
4. Draw a direct/transitive dependency graph and identify an impossible combination of requirements.
5. Initialize a project, add and remove dependencies, create and check the lock, synchronize the environment and run commands through uv.
6. Identify concrete dependencies and their sources in an actual generated lock without modifying it by hand.
7. Explain why locked sync rejects stale metadata and why `--frozen` is not the same safety check.
8. Recreate an environment and verify package versions, interpreter identity, command behavior and error handling.
9. Diagnose a failed configuration, missing artifact or resolver conflict without weakening the requirements merely to obtain success.
10. Explain the limitations of dependency reproducibility, especially for ML and AI systems, and justify the simplest suitable environment workflow.

## 2. Prerequisites, learning progression and boundaries

| Prerequisite | Readiness question | If not ready |
|---|---|---|
| [File 01](../SC01-Modules-Imports-and-Execution/01-imports-modules-and-main.md) | Is an import a package installation? | Repeat the two-module example. |
| [File 02](../SC01-Modules-Imports-and-Execution/02-absolute-relative-imports-module-search-path-and-circular-imports.md) | How do you discover which module is imported? | Inspect `__file__` where available. |
| [File 03](../SC01-Modules-Imports-and-Execution/03-script-vs-module-execution-and-main-guard.md) | Why should a CLI not run when imported? | Repeat the main-guard and exit-status exercise. |
| [File 04](04-project-layout-and-package-structure.md) | Distinguish project root, import name, distribution, wheel and environment. | Revisit the layout and installed CLI examples. |
| C01, Modules 02–05 | Can you write and test a function with a stated contract? | Review functions, exceptions where introduced, and expected values. |
| C02, Modules 06–07 | Can you read a traceback and interpret stdout, stderr and an exit code? | Revisit validation and CLI lessons. |
| Computer Fundamentals | Can you navigate to a new directory and identify the active interpreter? | Review terminal and filesystem lessons. |
| TOML basics | Can you read a string, Boolean, table and array? | Complete §3.2 before executing a tool. |

**Study method:** read §§3–6; predict every command in §7; complete the dependency-free lab (§8); then build the controlled fixture and complete §§9–12. Try the independent exercises and mini-project before consulting an assistant. Finish the closed-book checks and mastery gate. Revisit a fresh variant after 1–2 days.

**Boundaries:** File 05 introduces project metadata and uv project workflows. [File 06](06-dependency-management-and-semantic-versioning.md) owns comprehensive dependency policy, PEP 440 and SemVer; [File 08](08-venv-pip-uv-and-reproducible-install-workflows.md) owns detailed environment and installation workflows; [File 13](13-dependency-groups-extras-environment-markers-and-lockfile-standards.md) owns extras, groups, markers and standardized lock formats. File 11 owns actual quality-tool configuration; Module 09 owns systematic testing; Module 22 owns package building, binary compatibility, publishing, entry-point metadata and supply-chain depth. This lesson uses small real builds to supply an offline lab, not to replace those later lessons.

The integrated exercise is preparation for [the module project](../Projects/01-reproducible-python-cli-package.md). It is not the module project itself. All practical files below are local disposable exercise files, not additional curriculum paths.

## 3. Fundamental terms and the project model

### 3.1 The five different things you must track

| Term | Meaning | Example |
|---|---|---|
| Requirement | A condition the project needs satisfied | `c04-lab-math==1.0.0` |
| Dependency | A distribution required by another project | `c04-lab-math` |
| Resolver | Software that selects a compatible set of distributions | uv's resolver |
| Lockfile | A record of a selected dependency solution and applicable conditions | `uv.lock` |
| Environment | An interpreter plus installed packages and related configuration | `demo/.venv/` |
| Build backend | Software that turns source into distribution artifacts | setuptools |
| Build frontend | Software that invokes a backend | uv or pip in a build workflow |
| Artifact | An installable or buildable distribution file | a `.whl` file |
| Wheelhouse | A directory of approved distribution artifacts used as a local source | `wheelhouse/` |
| Sync | Bring a selected environment into agreement with requested locked packages | `uv sync --locked` |
| Reproducibility | Ability to recreate a specified environment or behavior within documented constraints | same lock, approved artifacts, compatible Python, tested behavior |

Think of a requirements document as a specification, a lock as a selected bill of materials, the wheelhouse as available materials, and the environment as the assembled workspace. An analogy is useful only if you remember that an actual package can execute code during build or use and that a lock is not a safety certificate.

```text
Developer changes source or requirements
                 |
                 v
          pyproject.toml  <--- declares project intent
                 |
                 v
          Resolver (uv)  <--- package metadata + candidate artifacts
                 |
                 v
             uv.lock     <--- selected solution + source/condition information
                 |
                 v
            Sync/install <--- compatible interpreter + available artifacts
                 |
                 v
              .venv      <--- realized local environment
                 |
                 v
       Run CLI / tests / smoke checks ---> record observed behavior
```

A change to Python code need not alter dependency selection. A change to dependency intent may require a new lock. A new environment can be created without changing the declaration or lock. The environment is not a substitute for source control or artifact retention.

### 3.2 TOML from first principles

TOML is a text format for configuration. A key has a value. A table groups keys. A dotted table name creates nested structure. Arrays contain ordered values; an inline table is a compact mapping. A comment begins with `#` outside a string. TOML syntax is not Python syntax.

```toml
[project]
name = "count-app"
version = "0.1.0"
dependencies = []

[tool.example]
enabled = true
paths = ["src", "tests"]
options = { retries = 2 }
```

This is a **syntax-only illustration**. `tool.example` is a fictional configuration namespace, not a real tool. The tables become nested dictionaries when parsed with Python's standard-library `tomllib` (available from Python 3.11). TOML accepts lowercase `true`, not Python's `True`. Quoted versions are strings, not floating-point numbers. Strings must follow TOML quoting rules; for Windows paths, avoid accidentally interpreting backslash escapes by using suitable literal strings or portable paths.

```python
import tomllib

sample = '''
[project]
name = "count-app"
version = "0.1.0"
dependencies = []
'''
data = tomllib.loads(sample)
print(data["project"]["name"])
print(data["project"]["dependencies"])
```

Expected stdout:

```text
count-app
[]
```

A parser answers whether the text has valid TOML structure. It does not verify package names, supported fields, tool settings, compatible versions or even whether the project can build. For example, `requires-python = 3.13` parses as a number, but this standardized project field expects a version-specifier string. Valid TOML can still be invalid metadata.

For a local file, use `with open("pyproject.toml", "rb") as f: ...` with `tomllib.load(f)`. The binary read is required by this API; it returns a Python dictionary. Do not use `eval` or execute a file to inspect TOML. Do not use this small teaching parser on arbitrarily large untrusted inputs.

## 4. `pyproject.toml`: three different consumers

A single file can contain standardized packaging information and tool-specific settings. The presence of a table does not mean every tool understands it.

| Table | Primary purpose | Consumer |
|---|---|---|
| `[project]` | Project metadata and distribution requirements | Packaging tools and build backends supporting the standard |
| `[build-system]` | Build prerequisites and backend selection | Build frontend |
| `[tool.<name>]` | Configuration owned by a named tool | That tool only |
| `[project.scripts]` | Console-command mapping to Python callables | Packaging/build/install tools |
| `[project.optional-dependencies]` | Optional features declared as distribution extras | Packaging tools and users selecting extras |
| `[dependency-groups]` | Local dependency collections for workflows such as development | Tools supporting the standardized group table |

### 4.1 Standardized project metadata

Here is a minimal declaration for an application without third-party runtime dependencies:

```toml
[project]
name = "count-app"
version = "0.1.0"
description = "A local counting utility"
requires-python = ">=3.13,<3.14"
dependencies = []
```

- `name` identifies the distribution; it is not necessarily the import name or executable name.
- `version` identifies the project's release, using Python packaging version syntax. It is not the Python interpreter version or a lockfile format revision.
- `description` is a short human-readable description.
- `requires-python` describes compatible Python interpreter versions for this project. It does not itself install an interpreter or verify that the code works on every allowed version.
- `dependencies` is a list of dependency specifier strings. An empty list means no declared third-party runtime requirements; Python's standard library remains available.

The standard permits additional fields, e.g. `readme`, `authors`, `license`, and `urls`. A static `name` is required when using `[project]`; `version` must be provided or declared dynamic for the backend to supply. Do not set a field both statically and dynamically. You do not need dynamic metadata for this lesson. Do not invent author details, license terms or project URLs. File 10 and Module 22 will address public documentation and distribution metadata in greater detail.

`requires-python = ">=3.13,<3.14"` intentionally narrows this lab to Python 3.13. This makes the exercise bounded; it is not a claim that the software cannot run on newer Python. A real library must choose a compatibility range based on support commitments, actual tests and dependency capabilities. A `.python-version` file, if used by uv or another tool, requests a local interpreter selection; it is not equivalent to the distribution's supported-version declaration. A broad support range is not a guarantee of every OS, ABI or hardware combination.

### 4.2 Build-system declarations

```toml
[build-system]
requires = ["setuptools==78.1.1"]
build-backend = "setuptools.build_meta"
```

`requires` names packages needed to start the build system. `build-backend` identifies the backend callable interface's module/object location; the frontend uses standardized build hooks to interact with it. The build backend may request additional build dependencies through its hooks. These are not automatically the application's runtime dependencies. A build frontend may use a separate isolated build environment to satisfy them.

In File 04 and the C04 roadmap's Appendix A, the teaching specimen used setuptools 82.0.1. In §9 we use that version to create the four tiny local wheel fixtures, but pin the application build to 78.1.1 because the latter is available as an approved local wheel in the example setup. The intentionally separate build environments teach an important distinction. Both are examples, not universal version recommendations. The backend need not be installed in the application's runtime environment. A lock of runtime project dependencies does not by itself lock all isolated build requirements or prove reproducible build bytes.

A uv-managed application without a build system can run ordinary scripts and install its dependencies without installing the project itself as a distribution. A packaged CLI with `[project.scripts]` needs its package built/installed appropriately. Do not declare `[build-system]` merely to make every scratch script look like a library. Choose packaging when consumers, public interfaces or installation requirements justify it.

### 4.3 Tool configuration is not standardized project metadata

For our packaged lab, this instructs setuptools where to discover packages:

```toml
[tool.setuptools.packages.find]
where = ["src"]
```

This instructs uv to resolve candidates only through non-index sources such as the explicitly provided local wheelhouse:

```toml
[tool.uv]
no-index = true
find-links = ["../wheelhouse"]
```

The local path is relative to the project configuration in this workflow. Preserve the sibling directory structure. `no-index` tells uv not to consult package indexes; it does not disable all network access in every context. Direct URL dependencies or other configured sources are separate possibilities. The labs additionally use `--offline` and `--no-python-downloads`, and use only local reviewed artifacts. Neither flag is a sandbox preventing code executed by a backend from making network requests. Use trusted source and an appropriately isolated execution boundary when required.

An equivalent policy cannot be assumed for pip or another package manager just because it reads some of the same TOML. `[tool.uv.sources]` can give uv development-specific dependency sources, such as a local path. Other tools need not honor these overrides. Do not publish a library assuming a local source override becomes its consumer's dependency metadata. In the lab we keep dependency specifiers standardized and candidates in a local wheelhouse; no private URL or credential is necessary.

### 4.4 Development groups, extras and markers (orientation)

The following is a **separate illustrative metadata fragment**, not part of the offline lab; package names denote real common tools, but this is not an installation request or a verified selection of their versions.

```toml
[project]
name = "report-example"
version = "0.1.0"
dependencies = ["colorama; sys_platform == 'win32'"]

[project.optional-dependencies]
pretty = ["rich>=13"]

[dependency-groups]
dev = ["pytest", "ruff"]
```

A marker restricts a requirement to matching environments. An extra is an optional feature of the installable distribution, requested by a consumer. A dependency group can hold workflow dependencies that should not be exposed as distribution runtime metadata. uv normally includes the `dev` group during project sync and excludes extras unless requested; selection options are covered in File 13. Do not infer that lock membership implies installation in every environment. Do not confuse development, optional runtime and build requirements. No Ruff/pytest or platform-specific package installation is needed for this lesson.

## 5. Dependency declarations and resolution

### 5.1 Read a requirement as a constraint

| Example | Interpretation |
|---|---|
| `c04-lab-math` | Any eligible version satisfying other constraints |
| `c04-lab-math==1.0.0` | Exactly the specified version for this simple lab |
| `c04-lab-math>=1.0,<2.0` | At least 1.0 and below 2.0, subject to other conditions |
| `c04-lab-math>=2.0` | 2.0 or later eligible versions |

These example packages are locally created synthetic names. Never look for or install them from a public index. Their version numbers do not promise Semantic Versioning behavior; File 06 teaches the distinction between version comparison and compatibility policy. Package constraints apply together, not as an instruction to pick the numerically largest release regardless of compatibility. Quote specifiers containing shell metacharacters when used as command arguments, e.g. `"c04-lab-math>=1.0,<2.0"`.

### 5.2 Direct and transitive dependencies

Our controlled artifact repository contains four wheels, with these relationships:

```text
c04-demo
  └── c04-lab-math==1.0.0    (direct)
        └── c04-lab-scale==1.0.0    (transitive)

Alternative available versions:
c04-lab-math==2.0.0
  └── c04-lab-scale==2.0.0
```

The project imports `c04_lab_math`. That distribution imports `c04_lab_scale`. Both must be installed for the program to run. The application declares the math distribution because it directly uses it. It does not need to declare scale solely because math requires it. If the application begins importing scale directly, declare scale as its own direct dependency instead of depending on accidental transitive availability.

Suppose you add `c04-lab-scale==1.0.0` directly while requiring math 2.0.0. There is no scale version satisfying both `==1.0.0` and `==2.0.0`. This is a resolver conflict, not a missing `import` statement. Installing with dependencies disabled, editing the lock or ignoring diagnostics would bypass the contract rather than satisfy it.

### 5.3 How a resolver reasons (conceptual)

1. Read the project's dependencies and allowed Python range.
2. Find eligible candidates at configured sources, considering version requirements and environment conditions.
3. Read candidate metadata and incorporate dependencies discovered transitively.
4. Select versions that satisfy all relevant constraints; when a choice makes another constraint impossible, reconsider choices or report a conflict.
5. Record the selected solution with applicable conditions and source information.

This is a conceptual description, not executable pseudocode for uv's internal algorithm. Modern solvers have specialized algorithms, pruning and caching. There is no useful universal `O(n)` guarantee for resolution: the number of candidates, conflicting constraints, metadata retrieval, platform branches and retries affect cost. Avoid benchmarking uv or claiming speedup from the tiny lab. A warm cache can avoid some repeated work, but cache presence does not establish artifact integrity or compatibility. A resolver finding a solution proves compatibility of the declared constraints it considered, not functional interoperability of arbitrary software.

**Predict:** If math 2.0.0 requires scale 2.0.0 and scale 2.0.0 is absent from the approved wheelhouse, what should you do? Verify artifact availability and compatibility or choose an approved supported math version through a reviewed declaration change. Do not silently fetch similarly named packages or fabricate a version.

## 6. Lockfiles and the limits of reproducibility

### 6.1 Intent vs selection vs realization

`pyproject.toml` describes what the project wants. `uv.lock` describes uv's selected solution. `.venv` contains what is currently installed for a selected environment. All three may differ if someone edits metadata, runs a package installer manually, or changes the interpreter. Locking is not syncing, and syncing is not testing.

For a normal uv project, `uv.lock` is generated beside `pyproject.toml`. It can encode multiple platform/Python branches and is not just a one-machine package list. Different environments may install different selected subsets. It includes package identities, resolved versions, dependency links and source information; exact fields, artifact records and hashes vary by uv version and source type. For local paths and editable projects the content can change without a new distribution version. In §10 you will see local wheel paths that do not have hash entries. Do not assume every lock record has a cryptographic digest, or that even a recorded digest authenticates its publisher.

Version control both declaration and generated lock for a managed application. Do not commit `.venv`, caches, tokens or unreviewed artifacts. Keep local synthetic fixtures outside production code. If an environment drifts, compare metadata, lock and installed packages instead of modifying the lock manually. A lock can be current while an available artifact is missing, or while the application is defective.

### 6.2 A lockfile format is not universal

| File | Role |
|---|---|
| `pyproject.toml` | Standardized declaration tables plus tool-specific configuration |
| `uv.lock` | uv-managed solution; a uv-specific format |
| `pylock.toml` | Standardized lockfile format specified in Python packaging (PEP 751) |
| `requirements.txt` | Often a pip-compatible list of requirements; may be unpinned, pinned, or generated with hashes/constraints depending on the workflow |
| `.python-version` | Interpreter selection hint in tools that support it |

A pinned text requirements file is not automatically a universal cross-platform lock. A standard lock format does not guarantee all tools support the same subset or semantics. Do not rename `uv.lock` to `pylock.toml`; conversion requires tooling that implements the target format, and compatibility needs verification. File 13 covers format boundaries and selection semantics in more depth.

### 6.3 What can still differ despite the same lock?

Consider two ML inference machines with the same Python source and lock. They can have different OS libraries, CPU instructions, CUDA runtime or driver versions, model weights, dataset revisions, tokenizers, external API responses, floating-point kernels, random seeds and configuration. A native wheel can be absent or incompatible with a target ABI, and a build from source may vary with compiler and build environment. Python version selection may differ within an allowed range. A mutable local path can contain different bytes. A package can be vulnerable even when its version is exactly pinned.

Dependency reproducibility is a necessary part of many engineering workflows but is not experiment reproducibility, build reproducibility, application correctness or supply-chain assurance. Record the Python implementation and exact version, operating system and architecture, uv version, lock checksum, approved artifact provenance and hashes where available, build requirements, source revision and relevant environment settings. For ML, additionally version the data/model artifacts, evaluation logic and hardware-dependent assumptions. Reproduce a meaningful test with independently expected results rather than stopping at `uv sync` success.

For small local one-off scripts that use only the standard library, using the known Python interpreter without a dependency manager can be entirely reasonable. For reusable libraries, consumer requirements should communicate supported compatibility, not arbitrarily force every dependency to an exact application-wide version. A library may still maintain a locked development environment. For a deployed application, a reviewed lock is valuable, but cannot replace secure sources and runtime checks.

## 7. uv: command model, environment selection and safety

uv is an external package and project-management tool; it is not a built-in Python command or a packaging standard. Its project workflow manages declarations, dependency resolution, project environments and execution. It also offers a pip-compatible interface for other workflows. Do not mix `uv pip install` or `pip install` into a uv-managed project environment as your ordinary dependency change procedure: doing so can create state not represented in the project declaration or lock.

| Command (ordinary form) | Purpose | Important consequence |
|---|---|---|
| `uv --version` | Display the uv version | Does not resolve dependencies |
| `uv init` | Initialize a project | Creates files; choose a disposable directory |
| `uv add "package>=1"` | Declare a requirement and normally lock/sync | Can install and change dependencies |
| `uv remove package` | Remove a direct requirement and normally lock/sync | Package may still be required transitively |
| `uv lock` | Create/update dependency solution | Does not by itself install runtime dependencies |
| `uv lock --check` | Check existing lock against declaration | Nonzero if missing/stale; does not fix it |
| `uv sync --locked` | Check lock currency and synchronize | Default exact sync can remove extraneous packages |
| `uv run --locked COMMAND` | Check existing lock, prepare environment and run | Default sync is inexact; it may leave unrelated installed packages |
| `uv tree --locked` | Inspect resolved dependency relationships | Check currency rather than silently regenerate |

The command table is a conceptual guide. Use the offline flags and approved artifacts specified below for the practical work. `uv run` ordinarily checks lock/environment before executing; `uv sync` ordinarily locks if needed and installs. The `--locked` option forbids a required lock change; it is not a promise that `.venv` already exists or that installation cannot fail. `--frozen` uses an existing lock without checking that it matches the declaration. `--no-sync` skips environment synchronization; do not confuse this with stronger verification. These bypass modes can have legitimate controlled uses but are unsafe substitutes for stale-lock checks. Do not use them to pass this lesson's gate.

A metadata edit need not require selection of a different version; uv decides freshness using the declaration and lock semantics. In particular, retaining an eligible selected version does not necessarily require an upgrade. Do not equate an arbitrary byte difference in `pyproject.toml` with staleness, or an unchanged locked version with every metadata field being unchanged. Our deliberate edit excludes the currently selected math version so the mismatch is unambiguous.

### 7.1 Safe preflight

Use a new workspace owned by you, outside any actual project, not a system directory or company repository. The core labs are offline; they make no paid API calls, need no GPU and require no administrator rights. Allocate modest disk space for a few tiny wheels, two virtual environments and a disposable cache (allow a few hundred MB). Stop if the available space or permissions are insufficient. Do not execute unreviewed repository instructions or use a cache shared with untrusted code. Do not print environment variables containing secrets. Review inherited uv configuration and path settings privately; use a clean approved shell and no activated unrelated environment. Never replace a corporate environment or alter global package policies.

Use your approved installed Python 3.13 and uv. Installation instructions for uv, if needed, are available at [the official installation guide](https://docs.astral.sh/uv/getting-started/installation/). Installing tools from the internet is not required by this exercise; obtain authorized local artifacts through your approved process. Do not run an unknown bootstrap script or upgrade solely because a tool suggests it.

Check:

```bash
python --version
uv --version
python -c "import sys, platform; print(sys.executable); print(platform.system(), platform.machine())"
```

Use `py -3.13` instead of `python` on Windows if that is your approved launcher. You need a local compatible interpreter visible to uv. The command demonstrations request 3.13 at initialization; the packaged project metadata constrains the selected interpreter. If uv selects a different compatible interpreter from the one used to create wheels, record both paths and versions. If the Python version is unavailable, stop; the flags prevent automatic Python downloads. Use a shell's `Get-Location` (PowerShell) or `pwd` (POSIX) to check the current directory.

Create an empty directory named `c04-uv-lab` and enter it. In a POSIX shell, set a private cache for this lab:

```bash
export UV_CACHE_DIR="$PWD/cache"
```

In PowerShell:

```powershell
$env:UV_CACHE_DIR = Join-Path (Get-Location).Path "cache"
```

Use this setting only in the dedicated shell. For every uv operation in §§8–12 we use `uv --offline --no-python-downloads ...`. Even with these flags, review the code you execute; offline uv resolution is not OS-level network isolation. Do not reuse a directory already containing a project, workspace, `.venv` or similarly named wheels. The labs assume no configuration overriding the project environment or dependency sources. If such overrides exist, use a clean authorized workspace and record the limitation rather than changing organization-wide settings.

## 8. Guided Lab A — a minimal dependency-free project

**Difficulty:** beginner. **Objective:** separate initialization, locking, synchronization and execution without any third-party build or runtime requirement. **Prerequisites/tools:** §7 preflight, Python 3.13, uv, editor. **Input/output:** no command-line input, exactly `Hello, locked project` followed by a newline. **Constraints:** local source only, no publishing, no arbitrary external sources. **Deliverables:** declaration, generated lock, command transcript, interpreter/version record and explanation.

From `c04-uv-lab/`:

```bash
uv --offline --no-python-downloads init --bare --no-workspace --vcs none --python 3.13 intro
cd intro
```

`--bare` requests a minimal `pyproject.toml`; `--no-workspace` prevents automatic workspace membership; `--vcs none` avoids initializing a repository; `--python 3.13` selects the interpreter request used to determine the initial requirement. In a standalone directory a warning about no workspace is harmless. Inspect the generated metadata instead of assuming it matches a particular template. In uv 0.10.0 this created a `name`, `version`, `requires-python` and empty dependencies. The generated lower bound is not necessarily the upper-bounded range we use in the next lab. No actual install has yet been requested.

Create `main.py`:

```python
print("Hello, locked project")
```

Predict which files exist after each command:

```bash
uv --offline --no-python-downloads lock
uv --offline --no-python-downloads sync --locked
uv --offline --no-python-downloads run --locked python main.py
uv --offline --no-python-downloads lock --check
```

The program's expected stdout is `Hello, locked project`. uv's progress messages, if present, are separate diagnostics. Inspect `uv.lock`: it should represent a project without external runtime dependencies. The generated format might contain a virtual project record; that is not an installed package. The script can execute directly from the project root; there is no packaged console command in this exercise.

If you stop here because no build artifacts are available, you have practiced only the minimal workflow. Mark the transitive dependency, packaged CLI and stale-lock labs pending. Do not declare the full lesson mastered. If `uv lock --check` fails, inspect whether the lock exists, the project directory is correct and the declaration still matches. Do not use `--frozen` to hide the issue.

**Independent variation:** change the printed message to a new predetermined string. Predict whether the dependency selection must change. Run the locked command and compare lock bytes before/after. Show that code behavior and dependency selection are separate. Return to `c04-uv-lab/` (`cd ..`). Keep the evidence; no global cleanup is needed.

## 9. Guided Lab B — construct a local dependency graph and packaged CLI

**Difficulty:** intermediate. **Objective:** observe real resolution and installation without relying on public registries or moving package versions. **Prerequisites:** Lab A, File 04, approved build tools, a local wheel of the chosen application backend. **Inputs:** synthetic integer counts and two sets of local package versions. **Contract:** `double(n)` accepts only nonnegative plain Python integers (including zero, excluding `bool`); returns `2*n`; invalid values raise `ValueError`. The CLI prints the result and returns zero on success, reports invalid counts on stderr and returns 2. Importing the CLI must not run startup. **Non-functional requirements:** small, deterministic local operations, explicit dependency declaration, no credentials, no network, no public release.

The lab intentionally adds two very small dependencies to an operation that could have been written without them. The educational goal is to see transitive dependency selection and conflicts, not to recommend adding packages to double an integer. The fixture package versions share behavior to let us distinguish dependency changes from functional changes. The app preserves the earlier `c04demo`/`c04-demo` names and `double` contract, but is a new exercise, not a replacement for File 04's resource-handling example. Its `--label` option is not carried into this focused specimen.

### 9.1 Required tools and directory layout

In the **approved build interpreter**, which may be separate from uv's project interpreter, verify:

```bash
python -m pip --version
python -c "from importlib.metadata import version; print(version('setuptools'))"
```

The fixture generator below expects setuptools **82.0.1** already installed in that build interpreter, as in File 04, and pip with wheel-building support. Its `--no-build-isolation` flag intentionally uses those preinstalled tools. This is not advice to disable build isolation in ordinary production builds. If the versions are unavailable, do not install into system Python. Obtain approved tooling in a disposable build environment or defer this lab. Record actual versions, provenance and any additional backend requirements. Use a distinct Python executable for the build script if needed.

You also need an approved `setuptools-78.1.1-py3-none-any.whl` accessible locally for the application's **isolated** build through uv. In the reference setup this wheel was already available from the local system's approved wheel directory; it is not assumed to be present on your computer. Copy that exact reviewed artifact into `wheelhouse/` using your file manager. Do not download it from an unknown source or substitute an arbitrary wheel. If your approved backend differs, adapt the pin deliberately and record/retest the modified lab; the exact version-specific results below no longer apply unchanged.

```text
c04-uv-lab/                      temporary workspace, not curriculum tree
├── intro/                       Lab A
├── cache/                       uv cache (disposable)
├── make_fixtures.py              create four synthetic wheels
├── fixture-src/                  generator output
├── wheelhouse/                   local reviewed wheels + approved backend
└── demo/                         app root
    ├── pyproject.toml
    ├── README.md
    ├── uv.lock                   generated later
    ├── .venv/                    generated later
    ├── src/c04demo/
    │   ├── __init__.py
    │   ├── core.py
    │   └── cli.py
    └── tests/test_core.py
```

### 9.2 Create the wheelhouse

Save the following as `make_fixtures.py` at the workspace root. Read it before running. It writes only four new source trees under its own directory, uses fixed synthetic package names, and invokes pip with an argument list and no shell. It fails if a fixture directory already exists rather than silently overwriting it. It builds with no index and no dependency installation, using the reviewed preinstalled backend; trusted backend code still executes. Keep the source and wheel hashes as evidence. Do not run in a real repository.

```python
from pathlib import Path
import subprocess
import sys

root = Path(__file__).resolve().parent
wheelhouse = root / 'wheelhouse'
wheelhouse.mkdir(exist_ok=True)
for name, version, dependencies, code in (
    ('c04-lab-scale', '1.0.0', [], 'def scale(n):\n    return n * 2\n'),
    ('c04-lab-scale', '2.0.0', [], 'def scale(n):\n    return n * 2\n'),
    ('c04-lab-math', '1.0.0', ['c04-lab-scale==1.0.0'],
     'from c04_lab_scale import scale\n\ndef double(n):\n    return scale(n)\n'),
    ('c04-lab-math', '2.0.0', ['c04-lab-scale==2.0.0'],
     'from c04_lab_scale import scale\n\ndef double(n):\n    return scale(n)\n'),
):
    package = name.replace('-', '_')
    source = root / 'fixture-src' / f'{name}-{version}'
    module_dir = source / 'src' / package
    module_dir.mkdir(parents=True, exist_ok=False)
    dep_text = ', '.join(f'"{dep}"' for dep in dependencies)
    (source / 'pyproject.toml').write_text(f'''[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "{name}"
version = "{version}"
requires-python = ">=3.13,<3.14"
dependencies = [{dep_text}]

[tool.setuptools.packages.find]
where = ["src"]
''', encoding='utf-8')
    (module_dir / '__init__.py').write_text(code, encoding='utf-8')
    subprocess.run([sys.executable, '-m', 'pip', '--isolated', 'wheel', '--no-index',
                    '--no-deps', '--no-build-isolation', '--no-cache-dir',
                    '--disable-pip-version-check', '--wheel-dir', str(wheelhouse), str(source)],
                   check=True, timeout=120)
```

Run from the workspace root with the approved build interpreter:

```bash
python make_fixtures.py
```

The script creates four local source packages with explicit `[project]` metadata. Each `module_dir` is an ordinary package, discovered under `src/`. The call to `pip wheel` builds from a directory, uses no index, skips dependency wheels (`--no-deps`), skips the isolated build environment for this controlled fixture generator, disables pip's cache and update check, and writes the resulting wheel to the wheelhouse. `check=True` stops on a nonzero exit; `timeout=120` bounds each child build. Neither setting proves the build is harmless. If a build fails, save the error, inspect the build interpreter and backend, and start again in a new disposable root rather than overwriting half-completed artifacts. `--no-deps` here is used to generate separate wheels intentionally, not to bypass actual application dependency verification.

The expected four fixture filenames are:

```text
c04_lab_math-1.0.0-py3-none-any.whl
c04_lab_math-2.0.0-py3-none-any.whl
c04_lab_scale-1.0.0-py3-none-any.whl
c04_lab_scale-2.0.0-py3-none-any.whl
```

The filename tags describe pure-Python distribution compatibility; `Requires-Python` metadata still limits these fixtures to 3.13. Inspect wheels without executing them using Python's standard library `zipfile` or an approved archive viewer. The fifth file in the wheelhouse must be the reviewed setuptools wheel named above. The local wheelhouse is deliberately not a public package index. Do not publish these names or upload the generated wheels.

For provenance, record SHA-256 of each locally generated wheel and the approved backend artifact using the following bounded local inspection from the workspace root:

```python
from hashlib import sha256
from pathlib import Path

for path in sorted(Path("wheelhouse").glob("*.whl")):
    if path.stat().st_size > 10_000_000:
        raise ValueError(f"unexpectedly large artifact: {path.name}")
    print(path.name, sha256(path.read_bytes()).hexdigest())
```

A digest records the bytes you inspected. Verify any external artifact against your approved source's expected integrity/provenance record, not merely against a digest you computed after receiving it. Builds on different machines need not produce identical wheel hashes. The program is intentionally limited to the handful of small local artifacts; do not run it over unknown bulk downloads.

### 9.3 Initialize the application and write its metadata

From the workspace root:

```bash
uv --offline --no-python-downloads init --bare --no-workspace --vcs none --python 3.13 demo
cd demo
```

Replace **only this newly generated disposable** `pyproject.toml` with the following configuration. Create `src/c04demo/` and `tests/` using your editor or file manager. Do not copy the already-installed `.venv` from File 04.

**File: `pyproject.toml`**

```toml
[build-system]
requires = ["setuptools==78.1.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-demo"
version = "0.1.0"
description = "Local locking demonstration; do not publish"
requires-python = ">=3.13,<3.14"
readme = "README.md"
dependencies = ["c04-lab-math==1.0.0"]

[project.scripts]
c04-demo = "c04demo.cli:main"

[tool.setuptools.packages.find]
where = ["src"]

[tool.uv]
no-index = true
find-links = ["../wheelhouse"]
```

`readme` refers to a file that must be present for this build configuration. `project.scripts` maps the console command `c04-demo` to the importable callable `c04demo.cli:main`; the installer provides the command wrapper. Source discovery matches the chosen `src` layout. The app initially requires math 1.0.0, while scale 1.0.0 is discovered through its metadata. Do not add scale merely to make the package appear in a lockfile. Note that the backend pin is different from the fixture builder pin because we explicitly supplied a different available build wheel. Neither is a claim that these are the only usable backend versions.

**File: `README.md`**

```markdown
# c04-demo
Local synthetic teaching project; do not publish.
```

The README is minimal for this exercise; the integrated independent project will require full reproduction instructions. The next four files form a complete runnable implementation.

**File: `src/c04demo/__init__.py`**

```python
"""Count utility."""
from .core import double
```

**File: `src/c04demo/core.py`**

```python
"""Validated count calculation."""
from c04_lab_math import double as dependency_double


def double(n):
    if type(n) is not int or n < 0:
        raise ValueError("expected a nonnegative integer")
    return dependency_double(n)
```

`dependency_double` is an alias for the direct dependency's function. The validation short-circuits before comparing invalid types; Python treats `bool` as a subclass of `int`, so checking `type(n) is int` intentionally excludes it. After validation, the pure calculation delegates to the synthetic math distribution. Neither importing the module nor calling this pure function makes network requests or opens files in this specimen. The logical guarantee is `2*n`, not that every version of an arbitrary dependency implements it correctly. For very large Python integers, computation cost depends on integer size, so do not call it a constant-time operation for arbitrary input sizes.

**File: `src/c04demo/cli.py`**

```python
"""Command-line adapter."""
import argparse
import sys

from .core import double


def main(argv=None):
    parser = argparse.ArgumentParser(description="Double a count")
    parser.add_argument("count", type=int)
    args = parser.parse_args(argv)
    try:
        result = double(args.count)
    except ValueError as exc:
        print(str(exc), file=sys.stderr)
        return 2
    print(result)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

The command-line parser accepts integer text and reports invalid text before calling the core. The core handles invalid negative values. The explicit `main` returns 0/2; the main guard supports module execution. The console wrapper invokes the callable on installation. CLI and reusable computation remain separate.

**File: `tests/test_core.py`**

```python
import unittest

from c04demo import double


class DoubleTests(unittest.TestCase):
    def test_values(self):
        for value, expected in [(0, 0), (7, 14), (19, 38)]:
            with self.subTest(value=value):
                self.assertEqual(double(value), expected)

    def test_reject_invalid(self):
        for value in [-1, True, "7", 1.5, None]:
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    double(value)
```

The test oracle uses explicitly chosen expected numbers, not the same dependency function used by the implementation. The invalid-input cases test types that might otherwise slip through. The two methods contain several subtests. A count of test methods is not a proof of exhaustive coverage. Full test design belongs to Module 09. Preserve these tests unchanged across dependency changes.

## 10. Guided Lab C — resolve, inspect, synchronize and execute

**Objective:** compare declaration, lock and environment. **Difficulty:** intermediate. **Prerequisites:** complete Lab B with all approved artifacts. **Tools:** uv, Python 3.13, `tomllib`, `importlib.metadata`, `unittest`. **Success contract:** selected math and scale both 1.0.0, console output `14` for `7`, `0` for `0`, and correct error status for invalid input. **Evidence:** generated lock, actual versions, command outputs, test results and graph. The main workflow below uses the exact configuration and local artifacts from §9.

### 10.1 Lock first, then inspect

From `demo/`:

```bash
uv --offline --no-python-downloads lock
uv --offline --no-python-downloads lock --check
uv --offline --no-python-downloads tree --locked
```

Predict: the resolver has three project graph entries: the root application and the two runtime distributions. It should choose version 1.0.0 of both dependencies, despite the available 2.0.0 versions. A successful lock does not mean the runtime environment is synchronized. Build requirements may be obtained during metadata preparation where necessary, and build caches may exist; this is distinct from runtime installation. Read the actual lock rather than relying on a package count from progress output.

Here is an excerpt of the **example lock structure**, adapted to the lab's local wheelhouse. Your generated file is authoritative; do not paste this excerpt into it.

```toml
version = 1
revision = 3
requires-python = "==3.13.*"

[[package]]
name = "c04-demo"
version = "0.1.0"
source = { editable = "." }
dependencies = [
    { name = "c04-lab-math" },
]

[package.metadata]
requires-dist = [{ name = "c04-lab-math", specifier = "==1.0.0" }]

[[package]]
name = "c04-lab-math"
version = "1.0.0"
source = { registry = "../wheelhouse" }
dependencies = [
    { name = "c04-lab-scale" },
]
wheels = [
    { path = "c04_lab_math-1.0.0-py3-none-any.whl" },
]

[[package]]
name = "c04-lab-scale"
version = "1.0.0"
source = { registry = "../wheelhouse" }
wheels = [
    { path = "c04_lab_scale-1.0.0-py3-none-any.whl" },
]
```

The top-level `version` and `revision` are lock-format details for the example uv version, not the application's version. The `requires-python` normalization can differ textually from the declaration while retaining its intended meaning. The root's editable source points to the local project. The wheel records identify local artifacts; they do not embed the wheel bytes. This particular local-source lock does not record hashes in these records. Keep the actual artifacts available and record their digests separately. Do not write custom tools that assume uv's internal lock schema is an unchanging public standard.

Create a temporary read-only inspection snippet or run the following from a Python REPL in `demo/` (Python 3.13):

```python
import tomllib
from pathlib import Path

with Path("uv.lock").open("rb") as handle:
    lock_data = tomllib.load(handle)
for package in lock_data.get("package", []):
    print(package["name"], package.get("version", "<not recorded>"))
```

Expected in this simple graph (order is not the test):

```text
c04-demo 0.1.0
c04-lab-math 1.0.0
c04-lab-scale 1.0.0
```

This snippet is a teaching inspection of the observed uv 0.10.0 structure, not a general-purpose lock parser or installer. It neither validates provenance nor decides which conditional packages apply to a platform. The graph command provides a more useful human-readable dependency relationship view. A lock file is not merely a list of import names.

### 10.2 Synchronize the environment

```bash
uv --offline --no-python-downloads sync --locked
```

The command should create `.venv` if absent, confirm the lock is current, build/install the application using its declared backend and install the selected runtime distributions. In this configuration uv's default project installation is editable: the package is installed with a link to development source. Source edits can therefore affect execution without rebuilding the entire application. This is useful for development but not proof of a self-contained non-editable release artifact. For deployment packaging, Module 22 will verify an installed wheel independently.

`uv sync` normally uses an exact sync for the selected project packages; extra manually installed packages can be removed. Run it only against the intended disposable environment. Build isolation prepares the required backend separately in this lab, using the approved wheelhouse. Do not expect the backend to be an entry in the application's runtime dependency lock or installed in `.venv`.

### 10.3 Execute commands through the project environment

```bash
uv --offline --no-python-downloads run --locked c04-demo 7
uv --offline --no-python-downloads run --locked c04-demo 0
uv --offline --no-python-downloads run --locked c04-demo -1
uv --offline --no-python-downloads run --locked c04-demo oops
uv --offline --no-python-downloads run --locked python -m unittest discover -s tests -v
```

| Input | Expected application stdout | Expected application error | Expected exit status |
|---|---|---|---:|
| `7` | `14` | None | 0 |
| `0` | `0` | None | 0 |
| `-1` | Empty | expected a nonnegative integer | 2 |
| `oops` | Empty | parser's invalid integer diagnostic | 2 |

In a POSIX shell inspect `$?` immediately after each command; in PowerShell use `$LASTEXITCODE` for the last native command. uv can emit setup diagnostics independently of the application. When examining a failure, decide whether uv rejected the environment or the application's parser rejected input. The `unittest` command should report both methods passing. `uv run` does not execute every possible test automatically; it only executes the requested command.

Check which packages and interpreter actually ran:

```bash
uv --offline --no-python-downloads run --locked python -c "import sys; print(sys.executable); print(sys.version)"
uv --offline --no-python-downloads run --locked python -c "from importlib.metadata import version; print(version('c04-lab-math'), version('c04-lab-scale'))"
```

The second command should print `1.0.0 1.0.0`. This queries installed distribution metadata, unlike reading only `uv.lock`. If a module import name differs from a distribution name, `importlib.metadata.version()` takes the distribution name. Use `__file__` where available to diagnose an unintended import origin.

### 10.4 Trace one execution

```text
uv run --locked c04-demo 7
  |-- checks the project lock / prepares selected environment
  |-- invokes installed command wrapper
       |-- imports c04demo.cli:main
       |-- main parses "7" as integer 7
       |-- core.double validates plain nonnegative int
       |-- math.double calls scale.scale
       |-- receives 14
       |-- prints 14 and returns 0
```

The application logic is unchanged if the dependency implementation preserves the contract. Dependency versions are part of the system's configuration and must be tested, not treated as invisible details. The cost of an installation depends on available artifacts, filesystem, build work and cache; this tiny arithmetic program does not measure packaging-tool performance.

## 11. Guided Lab D — stale lock, add/remove, and genuine conflict

**Difficulty:** intermediate to advanced. **Purpose:** practice deliberate change management instead of blindly running a sync or editing generated metadata. **Prerequisites:** Lab C, a known passing test suite and a copy of the original declaration/lock. **Constraints:** modify only the disposable project; keep tests unchanged; use the same approved sources and local interpreter. **Evidence:** before/after requirement and lock differences, installed versions, actual exit statuses, diagnostics, recovery and tests.

### 11.1 Break declaration-to-lock consistency on purpose

Save a copy of the known-good `pyproject.toml` and `uv.lock` outside `demo/` for comparison (for example, use your file manager and name the copies `baseline-pyproject.toml`, `baseline-uv.lock`). Record the lock digest:

```bash
python -c "from hashlib import sha256; from pathlib import Path; print(sha256(Path('uv.lock').read_bytes()).hexdigest())"
```

Using your editor, change the existing dependency string only:

```toml
dependencies = ["c04-lab-math==2.0.0"]
```

This is a fragment replacing the field within `[project]`; keep all other fields unchanged. Do not edit `uv.lock`. Predict what happens when the lock still selects math 1.0.0:

```bash
uv --offline --no-python-downloads lock --check
uv --offline --no-python-downloads sync --locked
uv --offline --no-python-downloads run --locked c04-demo 7
```

All three should report a stale lock and return nonzero. The application command must not be treated as successfully executed; its expected result is no application `14`. The exact exit code/diagnostic may vary by uv version and command: record what you observe, not an invented transcript. Recompute the lock digest and compare against your recorded value. The refused operations should not silently regenerate the lock.

Why is this the desired failure? The project declaration explicitly excludes the old version. Allowing an implicit lock update at this point would undermine review. A developer is allowed to make changes, but the workflow must make the new resolution visible and intentional. A build pipeline that merely asks for a successful command can miss a changed dependency graph if it updates the lock automatically.

### 11.2 Resolve explicitly and review before installation

```bash
uv --offline --no-python-downloads lock
uv --offline --no-python-downloads tree --locked
uv --offline --no-python-downloads sync --locked
uv --offline --no-python-downloads run --locked python -c "from importlib.metadata import version; print(version('c04-lab-math'), version('c04-lab-scale'))"
uv --offline --no-python-downloads run --locked python -m unittest discover -s tests -v
```

Expected versions: `2.0.0 2.0.0`. Math 2.0.0 requires scale 2.0.0, so the transitive dependency changes even though you edited only a direct requirement. Compare the old lock with the new lock before synchronization in a real review workflow; inspect new versions and sources, not just the total line count. The tests should remain passing because both versions of our synthetic fixture preserve the arithmetic behavior. In a real update, check release notes, supported environments, source integrity, behavior and performance where required. Do not equate a higher version with a safer package.

### 11.3 Add and remove a declared dependency

This exercise deliberately adds a redundant direct dependency to demonstrate graph semantics. In normal engineering work you would add it only if the project directly requires it. Predict the difference between declaration and installed environment.

```bash
uv --offline --no-python-downloads add "c04-lab-scale==2.0.0"
uv --offline --no-python-downloads tree --locked
uv --offline --no-python-downloads remove c04-lab-scale
uv --offline --no-python-downloads tree --locked
```

`uv add` changes the project declaration and ordinarily resolves and synchronizes. `uv remove` removes the direct declaration and ordinarily resolves and synchronizes. Inspect `pyproject.toml` after each operation. The direct scale entry should appear and then disappear, but scale 2.0.0 remains transitively necessary for math 2.0.0. Re-run the installed-version check from §11.2. This is not a bug in removal. A package's absence from the project's immediate dependency list does not establish that it is absent from the environment or solution graph.

For real updates, use exact explicit constraints or reviewed compatible ranges according to the policy you learn in File 06. uv's ordinary locking can retain compatible previously locked selections rather than upgrading everything. Its targeted and broad upgrade options can request new resolutions; use them deliberately with a diff and tests. No broad upgrades are required in this offline exercise.

### 11.4 Cause an unsatisfiable graph

After restoring the normal math 2.0.0-only declaration, save that declaration and lock as your new known-good baseline. Change the dependency field within `[project]` to:

```toml
dependencies = ["c04-lab-math==2.0.0", "c04-lab-scale==1.0.0"]
```

Run:

```bash
uv --offline --no-python-downloads lock
```

Expected: nonzero result with a resolution-conflict explanation. Both required versions are locally available, but no single scale version satisfies the simultaneous constraints for this environment. Preserve the diagnostic and compare lock bytes with your saved baseline. Do not use `--no-deps`, `--frozen`, or an unreviewed index as a fix. Restore the known-good declaration (math 2.0.0 only), check the existing lock and run the test suite again:

```bash
uv --offline --no-python-downloads lock --check
uv --offline --no-python-downloads sync --locked
uv --offline --no-python-downloads run --locked python -m unittest discover -s tests -v
```

If a different tool version changed the lock unexpectedly, compare with the saved known-good declaration, deliberately re-lock, inspect and verify the result. Avoid unexplained overwrites of real projects. The important property is that the conflict is exposed and corrected by a justified change, not concealed.

### 11.5 Test the tests: a controlled mutation

Save the known-good `core.py`, then temporarily change only its last line:

```python
    return dependency_double(n) + 1
```

Run the unchanged test command. Expected: the positive/zero value subtests fail (the invalid-input test may still pass). `uv run --locked` has a current lock, yet the application is incorrect. Restore the exact original line and run the same test suite again. All tests should pass. This is a miniature example of checking test sensitivity; it does not establish that every possible defect is detected. Never remove assertions or change expected values to fit a broken implementation. Save the before/fail/restore evidence.

## 12. Guided Lab E — clean reconstruction and troubleshooting

**Difficulty:** advanced beginner engineering. **Objective:** show that the declaration and lock can reproduce this local application on the tested environment without depending on an already-populated `.venv` or cache. **Prerequisites:** corrected Lab D, known good lock, wheelhouse and local interpreter. **Constraints:** only the lab's own environment and cache, no destructive deletion. **Acceptance:** fresh environment, same lock digest, expected resolved versions and tests, successful command from an unrelated working directory. This checks the stated local reproducibility contract, not universal cross-platform support.

### 12.1 Fresh environment and fresh cache

Close any process using the lab's `.venv`; do not activate it. In `demo/`, ensure `.venv-first` does not exist, then rename the disposable `.venv` to `.venv-first` using your file manager. Never rename a system environment. The renamed environment is only a retained comparison artifact; do not execute it because virtual environments are generally not portable after relocation. If the rename is blocked, create a new disposable project copy with the same sibling wheelhouse layout and no environment; record the different test setup. Retain the lock digest.

Set `UV_CACHE_DIR` to a new, empty sibling cache. From `demo/` on POSIX:

```bash
export UV_CACHE_DIR="$(cd .. && pwd)/cache-fresh"
```

PowerShell equivalent, from `demo/`:

```powershell
$env:UV_CACHE_DIR = Join-Path (Resolve-Path ..).Path "cache-fresh"
```

Now run:

```bash
uv --offline --no-python-downloads sync --locked
uv --offline --no-python-downloads run --locked c04-demo 7
uv --offline --no-python-downloads run --locked python -m unittest discover -s tests -v
```

The fresh sync must be able to use the approved backend wheel and dependency wheels. The same lock bytes and version selection should remain. Repeat the installed-version check from §11.2 and digest check from §11.1. A new cache prevents success from depending solely on artifacts retained in the old uv cache. A single-machine result does not verify another platform or an interpreter not tested.

Return to the workspace root (`cd ..`, now outside `demo/`) and run:

```bash
uv --offline --no-python-downloads run --project demo --locked c04-demo 7
```

`--project demo` selects the project relative to the current directory; it does not make all arbitrary application resource paths independent of the working directory. The expected result remains `14`. This checks installed command discovery from outside the app root, with uv explicitly selecting the managed project. It is not a claim that the command is globally installed on the system PATH.

### 12.2 Systematic troubleshooting method

Start with an observable symptom and one hypothesis. Record exact command, cwd, interpreter, uv version, exit status, and relevant redacted diagnostic. Determine which layer failed before changing anything:

```text
TOML parsing -> metadata validation -> resolver -> artifact/build -> install
             -> interpreter/import -> program behavior -> acceptance tests
```

| Symptom | Likely layer | First investigation | Appropriate correction |
|---|---|---|---|
| TOML parser rejects the file | Syntax | Read exact line, check quotes/commas/tables | Fix syntax; reparse |
| Valid TOML but invalid metadata | Schema | Check field type and specifier | Correct declaration |
| `No solution found` | Resolution | Draw direct/transitive constraints; inspect source candidates | Choose a compatible supported set or revise requirements with evidence |
| Lock needs update under `--locked` | Freshness | Compare declaration with saved lock | Review, explicitly lock, inspect diff |
| Locked but missing local wheel | Artifact availability | Check sibling wheelhouse and locked path | Restore reviewed artifact; do not fetch unknown replacement |
| Backend build fails | Build | Check backend wheel and Python/build requirements | Restore approved toolchain, inspect traceback |
| Python 3.13 not found | Interpreter selection | Identify compatible local interpreter | Provision through authorized process; don't modify global Python |
| Distribution installed but import fails | Import/installation | Compare import name, `sys.executable` and module origin | Fix package structure or select correct environment |
| Manual install disappears after sync | Environment drift | Compare declaration/lock with installed state | Declare genuine direct dependency and lock/sync; don't repeatedly patch `.venv` |
| Same versions, incorrect result | Application contract | Run known tests; inspect code and behavior | Fix defect or review compatible dependency selection |
| Native wheel missing for target | Platform/ABI | Check Python/OS/architecture and available artifacts | Use supported artifact or approved alternative environment |

Never diagnose a resolver conflict by blindly upgrading all packages. Never remove the supported-version bound merely because the interpreter is missing. Never globally suppress errors to get a green check. A local wheelhouse prevents public-index ambiguity in this lab, but does not itself prove all files inside it are trusted. Avoid dependency confusion in real systems by following approved source policy, using expected package identities, verifying provenance and reviewing lock diffs. Keep tokens out of TOML, lock URLs, terminal history and logs. A private registry requires separate credential and access management, which is outside this lesson.

### 12.3 Resource cleanup and evidence retention

Keep the two good lock snapshots, artifact provenance/digests, command transcript, small source files, test results and remediation notes. When finished, close the dedicated shell so its cache override is not reused. Delete only your own disposable workspace using your normal authorized file-management process after retaining necessary evidence; no recursive shell deletion is required. Do not commit generated environments or caches. The old renamed `.venv-first` is not a recovery environment; recreate environments from known metadata and artifacts instead. Use a fresh directory for a second attempt rather than rerunning fixture generation into existing trees.

## 13. Independent programming exercises (no complete solutions)

Attempt these without AI-generated implementations. You may consult the official tool documentation for command semantics; independently justify every action. All use disposable copies of the locally reviewed fixtures, not public packages. If prerequisites are missing, record the gap and return later. Preserve the original guided specimen and tests. The goals, expected outcomes and hints below are specifications, not evidence that you have completed them.

### Exercise 1 — Metadata detective

**Difficulty:** beginner to intermediate. **Purpose:** distinguish syntax, schema, requirement and installed state. **Prerequisites:** §§3–7, Lab A, basic dictionaries, Python 3.13. **Tools:** uv, `tomllib`, editor, local fixture wheels for the final task. **Problem:** a colleague has combined application metadata and tool configuration incorrectly. Build a minimal project from your own configuration rather than copying the guided one.

You are given these independent fragments; each represents a different possible mistake:

```toml
# Fragment A (intentionally invalid TOML)
[project]
name = "metadata-probe
version = "0.1.0"
```

```toml
# Fragment B (valid TOML but incorrect metadata type)
[project]
name = "metadata-probe"
version = "0.1.0"
requires-python = 3.13
```

```toml
# Fragment C (valid TOML but wrong location for project dependencies)
[project]
name = "metadata-probe"
version = "0.1.0"
requires-python = ">=3.13,<3.14"

[tool.example]
dependencies = ["c04-lab-math==1.0.0"]
```

`tool.example` is a fictional tool namespace. Diagnose each independently. Do not try to install these malformed configurations on your real project.

**Requirements:** create a disposable project, predict and observe parser behavior, classify each defect, write corrected project metadata declaring math 1.0.0, configure the approved sibling wheelhouse and lock/sync it offline. Write a simple script that calls the installed math function and prints the result for a hard-coded integer `11`. The output must be `22`. The script can remain unpackaged; do not introduce a build system for the sake of the exercise. Verify the transitive scale version in the lock and environment.

**Cases:** missing quotation mark must trigger a parser diagnostic; numeric `requires-python` must be rejected by appropriate metadata validation; incorrectly placed dependencies must not be treated as standardized runtime requirements; corrected file should lock, sync and run. For the incorrect metadata, use the local uv tool's actual diagnostics and distinguish a parser result from a tool result. If the wrong-location example is accepted as TOML, verify that it did not actually declare math as a project dependency. Do not assume every unknown `[tool.*]` field is rejected.

**Hints (use in order):** (1) start with the table headings; (2) compare the type returned by `tomllib` with the field's specified type; (3) inspect the `[project]` dependency list and `uv tree --locked`. 

**Evidence and acceptance:** before/after config, classified diagnostics, actual lock and installed versions, successful script output and explanation of why the original fragments do not express the desired project. No fake package or global install. Close the shell and retain only the evidence required.

### Exercise 2 — Dependency graph change request

**Difficulty:** intermediate. **Purpose:** understand compatible selection, stale-lock checks and the difference between a direct requirement and transitive availability. **Prerequisites:** Labs B–D. **Tools:** uv 0.10.0 baseline or documented compatible version, local wheelhouse, editor, standard library. **Problem:** a project starts with `c04-lab-math>=1.0,<3.0`. A product requirement subsequently demands math 1.0.0 exactly, then a proposed change demands scale 2.0.0 directly while retaining math 1.0.0.

**Requirements:** create a new local application or disposable copy. Use `uv lock` to record the initial selection without assuming it must be the highest version; inspect the actual selected graph. Narrow the requirement to math 1.0.0. If the existing lock already satisfies it, first deliberately exclude that selection with math 2.0.0 and capture the stale-lock failure before returning to the required 1.0.0 baseline. Predict whether the direct scale 2.0.0 proposal is satisfiable; demonstrate resolution behavior in the disposable copy. Present two engineering alternatives and justify which is appropriate given the specified need for math 1.0.0. Do not approve an incompatible resolution.

**Test matrix:** initial graph satisfies the range; explicit 1.0.0 baseline selects scale 1.0.0; stale lock is refused when the current version is excluded; math 1.0.0 plus scale 2.0.0 cannot resolve; corrected baseline yields `double(11) == 22`. Test zero, negative and invalid types if you reuse the validated core. The expected numerical values must come from the contract, not from the dependency's output.

**Hints:** (1) express the requirements as a graph; (2) compute the intersection of constraints on scale; (3) separate a metadata change from a lock update, and check both lock and installed metadata. 

**Deliverables:** diagram, two declarations, generated lock snapshots, actual diagnostic, a short decision note and unchanged regression tests. The decision note must state what would have to change before accepting the scale 2.0.0 requirement. No full solution is supplied. Recreate the final environment using the local artifacts; record whether the fresh run passes. Keep the original fixture wheelhouse unmodified.

### Exercise 3 — A lock is not a test

**Difficulty:** advanced for this lesson. **Purpose:** defend the distinction between locked environment and behavioral correctness; practice test design. **Prerequisites:** Labs C–E and basic test design. **Tools:** Python 3.13, uv, `unittest`, local approved artifacts. **Problem:** a reviewer says, "The lock did not change, therefore my refactoring cannot change behavior." Independently demonstrate a counterexample in a disposable application copy.

**Requirements:** write your own pure function using the approved local math dependency with a stated precondition and a simple nonnegative integer output contract. Write tests covering at least three normal values, zero, two invalid inputs and a command-line invocation if you provide a CLI. Obtain a passing baseline. Then introduce exactly one intentional semantic mutation of your choosing (not the guided `+1` mutation). The lock must remain current. Run the tests unchanged; at least one meaningful test must fail. Restore the original implementation, rerun the same tests, and explain the observed evidence.

**Hints:** (1) separate function behavior from dependency selection; (2) consider a boundary condition or an omitted validation check; (3) record the source diff and lock hash before and after. Do not manufacture a test failure by deleting an import, damaging the test suite or supplying meaningless inputs. No test-count target beyond the cases specified is a substitute for behavior checks.

**Deliverables and acceptance:** your own code and tests, successful baseline, observed mutation failure, unchanged test suite, restored passing state and an explanation of why the same lock digest is insufficient to assert correctness. If the mutation is undetected, improve the test oracle before the final fresh retest; preserve the original failed evidence. Close any lab processes before cleanup. Full testing, mutation-analysis tools and CI are deferred to later lessons.

## 14. Integrated independent mini-project — reproducible evaluation-count CLI

### 14.1 Problem and context

A small ML evaluation team needs a local command that converts a supplied number of synthetic records into the number of evaluation operations when each record requires two checks. Engineers must be able to recreate the local dependency graph and run the command after a controlled dependency update. The problem is deliberately small: no actual model, data download, API key, GPU or customer data is required. This is an environment and package-management exercise, not a model-evaluation framework.

**Difficulty:** intermediate applied engineering. **Prerequisites:** Labs A–E, File 04, validation and CLI basics. **Tools:** Python 3.13, uv, local fixture wheels, the approved build backend, standard library tests and an editor. **Suggested effort:** 2–3 hours after guided work. **Scope:** one packaged application, one deliberately chosen direct runtime dependency, one transitive dependency. No unnecessary frameworks or layers. Build and install only locally.

### 14.2 Requirements and contracts

Use a new application name such as `c04-eval-lab` **only locally**. Choose import package `c04_eval_lab` and installed command `c04-eval-lab`. Start with math 1.0.0; later move to math 2.0.0 through a reviewed change. If you choose different names, document the mappings and ensure tests use the real names.

| Requirement | Acceptance evidence |
|---|---|
| R1 — `operations(count)` accepts a plain nonnegative integer, returns twice the count | Direct unit tests with explicit expected numbers |
| R2 — invalid input raises a useful `ValueError` in the reusable function | Tests for negative, bool, string and fractional value |
| R3 — CLI prints only the integer on success, exits 0; reports invalid input to stderr, exits 2 | Actual subprocess transcript with both streams and status |
| R4 — importing the module causes no CLI execution or unsolicited output | Fresh-process import probe with a sentinel printed after import |
| R5 — project metadata includes correct supported Python, package discovery, entry point, direct dependency and build backend | Reviewed TOML and successful editable installation |
| R6 — generated uv lock represents the transitive dependency | Actual lock inspection and dependency tree |
| R7 — a stale lock is detected rather than updated implicitly | Nonzero locked sync, diagnostic and unchanged lock bytes |
| R8 — revised requirement is explicitly resolved and reviewed | Before/after declaration and lock, actual installed versions and tests |
| R9 — conflict is exposed and repaired | Unsatisfiable constraint diagnostic and corrected lock/sync |
| R10 — installation is reproducible within the documented local environment | Fresh environment and cache, same lock digest, passing tests and CLI outside root |
| R11 — technical evidence is complete and safe | Version manifest, local artifact provenance/digests, no secrets, no publication |

The contract intentionally covers only integer counts. Do not add a maximum without explaining it as a separate requirement and verifying the changed contract. Use small inputs in the lab; no resource-intensive computation is necessary.

### 14.3 Architecture and implementation constraints

```text
Command wrapper -> cli.main -> core.operations -> c04_lab_math.double
                                                    |
                                                    v
                                             c04_lab_scale.scale

pyproject.toml -> uv resolver -> uv.lock -> .venv -> above command
```

Suggested temporary workspace structure (the actual curriculum tree remains unchanged):

```text
independent-workspace/
├── wheelhouse/                   approved copies of local artifacts
└── evaluation-app/
    ├── pyproject.toml
    ├── README.md
    ├── uv.lock                   generated by uv
    ├── src/c04_eval_lab/
    │   ├── __init__.py
    │   ├── core.py
    │   └── cli.py
    └── tests/
        ├── test_core.py
        └── test_cli.py
```

The CLI handles argument parsing, streams and status; the core validates and calculates; dependencies remain explicit. This architecture is a suggestion, not the full implementation. A plain function is sufficient. Do not introduce new factories, classes, orchestration frameworks or remote dependencies. Test from a fresh process; choose safe subprocess invocation with an argument list and a timeout if you write subprocess tests. Use the environment's interpreter to run tests, not an unrelated Python. The README must describe prerequisites, the exact offline command sequence, supported environment, expected results, and limitations.

### 14.4 Implementation milestones and verification

1. Write the problem in your own words, specify inputs/outputs, draw dependencies and write expected test cases before coding.
2. Initialize the new local project; construct metadata and source files independently. Lock and inspect the initial graph; sync and test.
3. Review the proposed dependency update. Modify only the declared direct version, demonstrate stale lock refusal, then deliberately resolve and review. Sync and test again.
4. Produce one incompatible constraint combination, record the actual error, restore the last reviewed declaration, and verify the good lock/environment.
5. Recreate the environment from scratch using a new cache and the same local artifacts. Verify interpreter, distribution versions, CLI and tests. Run the command with explicit project selection from outside the application root.
6. Write a short decision record: why uv's project workflow rather than a standard-library-only script or a manually managed pip environment? What would change if this were a real reusable library? Why is the lock insufficient for ML reproducibility? Identify a trigger for reconsidering the decision.

**Independent test oracle:** use at least `count=0 -> 0`, `count=3 -> 6`, `count=12 -> 24`; invalid negative, `True`, string and fractional Python input. CLI cases include valid `3`, invalid `-1` and invalid text. Add at least one new positive case not supplied here; derive the expected value yourself. Use exact application stdout checks and the CLI exit code, not just substring presence or zero process status. For the import probe, a sentinel after import ensures silent process termination does not masquerade as successful import.

### 14.5 Project acceptance and remediation

Provide the implementation, test code, generated lock and metadata, version and artifact manifest, reproduction instructions, dependency diagram, review diff and actual logs for every requirement. Keep the dependency conflict diagnostic even after fixing it. Do not claim success based on a successful build alone. The mandatory acceptance conditions are all R1–R11 with evidence, no unresolved critical defect, and the ability to explain every material change without AI. If an approved backend or local interpreter is unavailable, complete the design and unit reasoning, record the blocked installation requirement, and return when the tool is available. Do not present expected output as actual output. Formal grading belongs to the curriculum's approved completion gates when available.

## 15. Engineering applications and design trade-offs

### 15.1 Where this knowledge transfers

| Area | Real engineering use | Additional controls beyond this lesson |
|---|---|---|
| Software engineering | Repeatable local onboarding and CLI tooling | Tests, code review, release policy |
| Data engineering | Consistent transformations and pipeline dependencies | Dataset version, schema contracts, orchestration environment |
| Backend engineering | Compatible service dependencies and deployment environments | OS image, API contracts, integration tests, deployment checks |
| DevOps and platform engineering | Enforce reviewed lock changes before CI installation | Approved artifact mirrors, deployment identity, secrets management |
| ML engineering | Shared preprocessing and evaluation code across training/inference | Model/data revisions, numeric and hardware compatibility, metric checks |
| MLOps | Recreate evaluation and packaging environments | Model lineage, environment image, CI validation and deployment rollback |
| GenAI engineering | Control client-library and tokenizer changes | External model/version behavior, prompt and evaluation versioning, cost limits |
| AI agents | Reproducible tool adapters and client APIs | Tool authorization, untrusted-input controls and process isolation |
| AI infrastructure | Versioned Python components interacting with native runtimes | GPU driver, accelerator ABI, compiler and system-library management |

In each case the same distinction applies: dependency selection is only one layer of a larger system. An API SDK version can be locked while the remote service changes behavior. A model's inference stack can be locked while model weights or GPU kernels change. An agent's dependencies can be fixed while its tool permissions remain unsafe. Do not represent a local CLI exercise as production readiness for those systems.

### 15.2 Select the simplest appropriate workflow

| Situation | Reasonable baseline | Trade-off |
|---|---|---|
| Small one-off script, standard library only | Known Python interpreter; record version | Minimal setup; less standardized project metadata |
| Small reusable CLI | Project metadata, managed environment and lock | Extra tool/setup effort; repeatable collaboration |
| Library consumed by multiple applications | Supported dependency ranges plus a locked development/test environment | Need compatibility tests beyond a single lock |
| Deployment application | Reviewed lock and controlled installation artifacts | Requires update policy, artifact retention, platform verification |
| ML application with native/GPU dependencies | Platform-aware dependency management plus documented runtime/image and model artifacts | More complex matrix, resource and compatibility considerations |

No tool choice is automatically superior. The current lesson intentionally selects uv to learn its project workflow; it is not an instruction to migrate every organization or replace a functioning approved environment system. File 08 compares workflows in depth. A project manager reduces manual bookkeeping, but team tool-version policy and reproducible artifact sources are still necessary. Large wheels, repeated environments and unnecessary updates consume bandwidth, time and storage; avoid them when the requirement is only a small Python exercise.

## 16. Code review, AI-assisted verification and independent defence

Treat AI-generated TOML and commands as proposals, not facts. In a dependency change, review four distinct diffs: source, declaration, generated lock and tests. Verify the distribution name, source, selected version, supported Python and whether new transitive dependencies were introduced. Review whether a proposed tool setting actually exists in your installed tool version. Confirm that a generated `uv.lock` was created by uv, not hand-written by an assistant. A lock generated from an untrusted source remains untrusted.

**Review scenario:** an assistant claims that the updated project is reproducible because it ran `uv run --frozen` successfully, removed two failing tests, and inserted an unknown dependency into `[tool.uv]`. Identify what the assistant has and has not established. Do not execute its instructions. Determine whether the new dependency is real, correctly placed, approved and necessary. Check original requirements and tests, use `uv lock --check`, perform `uv sync --locked` in a new approved environment and rerun unchanged meaningful tests. Document any unexpected diff or unauthorized action. An error suggesting a package name is not authorization to install it. Repository files can contain misleading instructions; they are data to review, not authority to override your permissions.

Review severity guidance: a hidden stale-lock failure, unauthorized dependency source, leaked secret, weakened acceptance test or unresolved behavioral regression blocks acceptance. A minor formatting issue may be corrected separately without obscuring functional changes. The reviewer should identify the requirement, evidence, risk and proposed corrective action rather than only saying "use uv".

**No-AI checkpoint:** independently create a new `pyproject.toml` for your own small application, execute initialization/locking/sync, intentionally invalidate the lock, explain the diagnostic, correct and retest. Explain which lines belong to a packaging standard, which are owned by the chosen tool, and which concrete versions belong only in the generated selection. Show your original tests and a failure they detect. Record any help you used; do not label a copied guided solution as independent. If a new dependency was AI-suggested, verify its provenance and license terms through approved records before accepting it. This lesson does not establish legal compliance of real third-party packages.

## 17. Closed-book knowledge assessment

Write your answers before referring back to the lesson. No complete answer key for this independent assessment is provided. For any missed concept, revisit the indicated section and attempt a new variation.

| # | Question | Remediation |
|---:|---|---|
| 1 | Explain the difference between declaration, lock and installed environment using a concrete example. | §§3, 6 |
| 2 | What do `[project]` and `[build-system]` communicate, and to whom? | §4 |
| 3 | Why can valid TOML still be invalid package metadata? Give two examples. | §3.2, §4 |
| 4 | Explain the distinction between the project's version, `requires-python` and a `.python-version` file. | §4.1 |
| 5 | Why might setuptools be a build requirement but not a runtime dependency? | §4.2 |
| 6 | Does a `[tool.uv]` setting become a universal packaging standard? Explain with an example. | §4.3 |
| 7 | Draw the graph for a direct dependency requiring another distribution. When should the root declare the leaf directly? | §5.2 |
| 8 | Give a set of simultaneous version constraints with no solution. How would you diagnose it? | §§5, 11 |
| 9 | Explain why `uv lock` does not establish that the application can run. | §§6, 7 |
| 10 | Compare `uv sync --locked`, `uv run --locked` and `uv run --frozen`. | §7 |
| 11 | Why does a changed requirement sometimes preserve the same selected version? | §§5, 7 |
| 12 | Why can `uv remove` leave a package installed? Show a graph. | §11.3 |
| 13 | Explain why a local wheel path in a lock does not guarantee its bytes are unchanged. | §§6, 10 |
| 14 | Distinguish `uv.lock` from `pylock.toml` and an ordinary requirements file. | §6.2 |
| 15 | A locked project works in a warm cache but fails in a new cache. What evidence do you collect before fixing it? | §12 |
| 16 | How can the same lock select different installation subsets on different platforms? | §§4.4, 6 |
| 17 | Give three examples of non-Python factors that can change ML evaluation results despite identical Python dependency selections. | §§6.3, 15 |
| 18 | Explain why passing lock verification is not equivalent to passing tests or a security review. | §§11.5, 16 |
| 19 | Explain why disabling build isolation or skipping dependency installation is acceptable only in the controlled fixture-build context here. | §9 |
| 20 | A teammate proposes editing the generated lock, deleting tests and suppressing dependency errors to make CI pass. What do you require before accepting the change? | §§12, 16 |

For code prediction, draw a timeline of `uv lock`, `uv sync --locked`, metadata edit, refused locked run, explicit re-lock and final sync. At each step write what should happen to the declaration, lock, installed versions and application output. Then verify your prediction in a new disposable project. This is separate from repeating the supplied commands without reasoning.

## 18. Completion evidence and mastery gate

This gate is a lesson-level learning aid, not a claim that you have already passed the curriculum's official completion criteria. Record evidence rather than filling every box automatically.

| Competency | Required evidence | Learner status |
|---|---|---|
| Metadata and TOML | Correctly classified syntax/schema/requirement errors; own TOML explanation | Not yet assessed |
| Resolution and graph | Direct/transitive graph and real unsatisfiable case | Not yet assessed |
| Lock generation and checking | Generated lock; stale-lock refusal; unchanged bytes on refusal | Not yet assessed |
| Synchronization and execution | Installed versions; CLI success and failure; correct interpreter | Not yet assessed |
| Add/remove and updates | Declaration diff, inspected lock and graph, regression tests | Not yet assessed |
| Reproducibility | Fresh environment and cache, same lock, approved artifacts, outside-root run | Not yet assessed |
| Independent implementation | Exercise/mini-project code, meaningful tests and mutation detection | Not yet assessed |
| Independent technical defence | Closed-book explanation, no-AI modification and decision justification | Not yet assessed |
| Safe engineering | No external publication, no secrets, no unapproved dependency or destructive action | Not yet assessed |

Use the following compact evidence record for each attempt:

```text
Exercise / requirement:
Date and local workspace (redact private paths in shared records):
Source revision or source-file digest:
Python implementation, exact version, executable:
Operating system and architecture:
uv version; build tools and versions:
Approved artifact origins and SHA-256 digests:
Relevant declaration and lock snapshots / digest:
Command and working directory:
Expected stdout, stderr, status or behavior:
Actual stdout, stderr, status or behavior:
Test oracle and actual results:
Failure hypothesis, corrective action and retest:
Assumptions, untested platforms or unavailable tooling:
AI/help used, independent explanation:
Status: Pass / Failed / Not run / Not applicable (reason)
```

A proposed self-assessment rubric: metadata and graph reasoning 25 points; uv workflow and stale-lock handling 25; reproducibility and evidence 20; independent test/debugging 20; safety and technical defence 10. Aim for at least 80/100 and all mandatory competencies demonstrated. Missing or fabricated evidence, unapproved sources, weakened tests, unresolved critical defects or inability to explain material changes are blocking regardless of score. This rubric is provisional; reconcile with the authorized stage policy when available. If any mandatory capability is missing, do not advance based on reading alone. Revisit the relevant subsection, solve a fresh variant without copying, and retain the actual result.

**Final mental model:** Declare requirements, select compatible dependencies, preserve the generated selection, realize it in a controlled environment, execute meaningful tests, and review the evidence. Do not confuse a reproducible dependency solution with a secure, functionally correct or fully reproducible production system.

**Next lesson:** [06 — Dependency Management and Semantic Versioning](06-dependency-management-and-semantic-versioning.md). It develops the version-policy and constraint reasoning introduced here. Later File 08 will deepen the choice of environment/install workflow; File 13 will deepen groups, extras, markers and lock standards.
