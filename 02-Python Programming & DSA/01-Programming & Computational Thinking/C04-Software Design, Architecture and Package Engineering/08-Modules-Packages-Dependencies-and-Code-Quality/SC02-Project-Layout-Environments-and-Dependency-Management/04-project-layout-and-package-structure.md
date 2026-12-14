# 04 — Project Layout and Package Structure

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `08-Modules-Packages-Dependencies-and-Code-Quality/`  
**Subcategory:** `SC02-Project-Layout-Environments-and-Dependency-Management/`  
**File:** `04-project-layout-and-package-structure.md`  
**Sequence:** Category 04/77 · Module 04/19  
**Teaching baseline:** Python 3.13 (CPython for command demonstrations)  
**Level:** Beginner → intermediate → applied engineering  
**Suggested study time:** 4–5 hours plus independent practice and mini-project.

## 1. Purpose and learning objectives

In the preceding three lessons, you learned how a Python file becomes an importable module, how Python finds modules, and how the same program can be imported or explicitly executed. Now imagine that you have written a data-validation function, a terminal interface and a few tests. You send the project to a colleague. It works on your machine when launched from your editor, but your colleague cannot import it from another directory. A third colleague installs it and finds that one of its data files is missing. What went wrong?

The calculation itself may be correct. The failure is in how the software is organized, discovered, installed and used. A professional Python project must communicate what constitutes the application, what is intended for reuse, how it is installed, where its tests and documentation live, and which files are needed at runtime.

This lesson teaches the structure of a small but maintainable Python project. You will start from a single script, compare flat and `src/` layouts, package a small reusable computation, and verify the installed result from a directory unrelated to the checkout. You will distinguish successful source-tree imports from successful installation.

After completing the lesson you should be able to independently:

- Identify a project root, module, import package, distribution and interpreter environment, and explain their different lifetimes and roles.
- Construct a regular package and explain what `__init__.py` does and does not do. Recognize an implicit namespace package without assuming that every directory is a package.
- Choose a flat layout or a `src/` layout according to actual requirements, not fashion.
- Organize implementation, tests, configuration, documentation and resources with clear responsibilities and dependency direction.
- Identify public import paths and private implementation details; explain the cost of changing a public path.
- Read a minimal `pyproject.toml`, understand the discovery boundary, and distinguish configuration from installed artifacts.
- Build and install a tiny local teaching distribution, inspect module origin and metadata, and run a command from outside the checkout.
- Reproduce a misleading flat-layout import and detect a missing packaged resource using independent tests.
- Defend the layout and trade-offs using actual evidence and complete an original implementation without AI assistance.

## 2. Prerequisites, learning plan and scope

| Prerequisite | Readiness check | Remediation |
|---|---|---|
| [File 01 — Imports, Modules and Main](../SC01-Modules-Imports-and-Execution/01-imports-modules-and-main.md) | Explain the difference between a module object and a name bound by `import`. | Repeat the two-file calculator and import it twice. |
| [File 02 — Absolute and Relative Imports](../SC01-Modules-Imports-and-Execution/02-absolute-relative-imports-module-search-path-and-circular-imports.md) | Explain why `from .core import double` needs package context. | Draw the search path and reproduce a missing import in a disposable folder. |
| [File 03 — Script vs Module Execution](../SC01-Modules-Imports-and-Execution/03-script-vs-module-execution-and-main-guard.md) | Explain why importing a CLI should not start the application and how `python -m` differs from executing a file. | Rebuild the guarded entry point and test it in a fresh process. |
| C01 Modules 02–05 | Write a function with a predictable return value and independently chosen test cases. | Revisit functions, names, input and output, and basic testing with assertions. |
| C02 Modules 06–07 | Read a traceback, use `pathlib`, work with UTF-8 files and distinguish stdout, stderr and exit status. | Repeat file and CLI exercises. |
| Computer Fundamentals | Navigate directories, identify your Python interpreter and explain process-local state. | Revisit the terminal and process lessons. |

The theory and source-only demonstrations need only Python 3.13 and a text editor. The installation lab additionally requires an approved local build backend, pip and permission to create disposable environments. No advanced OOP, network, cloud, GPU, paid API or public publishing is necessary. A small introduction to `unittest` is provided only for verification; the full testing methodology belongs to Module 09.

**Study order:** Read §§3–7; predict the directory experiments in §8; construct the source project in §9; build and install in §10; investigate failures in §11; use §§12–15 for independent work; complete §§16–18 without copying solutions. Revisit a new variation after one or two days. If an installation prerequisite is missing, finish the safe source-only work, record the gap and return to the lab when the approved tooling is available. Do not record the installation capability as demonstrated before then.

**Scope boundary:** File 04 owns layout, basic package/distribution distinctions and elementary installation awareness. [File 05](05-pyproject-lock-files-and-uv.md) owns metadata and uv project workflows in detail; [File 06](06-dependency-management-and-semantic-versioning.md) owns resolution and versions; [File 08](08-venv-pip-uv-and-reproducible-install-workflows.md) owns environments and repeatable installation. File 10 owns documentation depth. Module 16 owns architectural principles and stable API design; Module 22 owns build systems, artifact compatibility, namespace packaging, monorepos, entry points and releases. We use a minimal real configuration to teach layout, not to pre-empt those topics. The later [module project](../Projects/01-reproducible-python-cli-package.md) combines them.

## 3. Fundamental terminology and mental model

A Python project is an organized unit of development. A Python package is an import-system concept. An installable distribution is a delivery concept. An environment is an execution context. Confusing the four leads to many packaging problems.

| Term | Meaning | Example |
|---|---|---|
| Project | Files maintained together to deliver a capability | A local CLI for doubling a count |
| Project root | Top-level directory for that project's source and configuration | `count-project/` |
| Repository root | Top-level directory tracked by version control; may contain multiple projects | Often the same as the project root in a small repo |
| Module | A unit of Python code and namespace | `c04demo.core` |
| Import package | A module capable of containing submodules; typically has `__path__` | `c04demo` |
| Regular package | Common filesystem form with an `__init__.py` | `c04demo/__init__.py` |
| Namespace package | Package whose portions can be located across import paths; implicit form has no required `__init__.py` | A shared organizational namespace |
| Distribution | Installable unit with metadata and files | `c04-demo` version `0.1.0` |
| Build artifact | File delivered by a build | A `.whl` file |
| Environment | Interpreter and available packages/configuration | A disposable `.venv` |
| Working directory | Directory from which the current process operates | An unrelated temporary folder |
| Public API | Supported import paths and behavior offered to consumers | `c04demo.double` |
| Internal implementation | Code not promised as a stable consumer interface | `c04demo._resources` |

A module can also be built in or provided by an extension; it need not correspond to a `.py` file. A distribution may provide multiple import packages or just a standalone import module. Conversely, multiple distributions can contribute to one namespace package. Do not infer that a name on an index must be the name used by `import`.

For our teaching specimen the mapping is deliberately explicit:

```text
Development checkout                   Distribution                    Environment
count-project/                         c04-demo 0.1.0                  selected Python
  pyproject.toml         build         c04_demo-0.1.0-...whl   install  site-packages/
  src/c04demo/       ----------------> [package + metadata]  -------->   c04demo/
  tests/                                                               c04_demo-...dist-info/
  README.md                                                            command wrapper
```

These are different namespaces. The project directory can be renamed without changing the import name, provided your build and tooling still locate the project. The distribution name uses a hyphen; the import package name is the identifier `c04demo`. The console command is another deliberately chosen name, `c04-demo`. Python code does not write `import c04-demo`. Pip installs a distribution, while Python imports code.

The project root is not a Python language keyword. Python does not scan upward for a `pyproject.toml` every time you import something. The interpreter follows the import machinery explained in File 02. Packaging tools read project configuration when instructed to build or install. A build configuration is not itself an instruction to the running Python interpreter to add `src` to its search path.

### 3.1 Predict before running

Imagine this path: `work/count-project/src/c04demo/core.py`.

- What is the filesystem name? `core.py`.
- What is its intended qualified import name? `c04demo.core`, when the package is discoverable.
- Which name would a package installer record? The distribution name declared in project metadata, not necessarily the import name.
- Does copying the `.py` file into a directory automatically create distribution metadata? No.
- Does changing the shell's working directory change the project root? No; it changes process context, not the project definition.

The distinction is important in production. An engineer should be able to say exactly which Python is running and which copy of a module is loaded, rather than reporting only that a repository exists on disk.

## 4. Modules, regular packages and initialization

Start with the smallest reusable implementation:

```python
# A standalone module named calculations.py

def double(n):
    return n * 2
```

When Python can find it, another module can import `calculations`. As responsibilities grow, related modules can live in a package. A common regular-package structure looks like this:

```text
countkit/
├── __init__.py
├── core.py
├── cli.py
└── helpers/
    ├── __init__.py
    └── validation.py
```

The names are `countkit`, `countkit.core`, `countkit.cli`, `countkit.helpers` and `countkit.helpers.validation`. The parent directory of `countkit/` must be discoverable for this normal import arrangement. Merely being inside `countkit/` does not make the parent package discoverable under that same name.

### 4.1 The purpose of `__init__.py`

In a regular filesystem package, `__init__.py` is the module code for the package itself. Importing `countkit.core` normally initializes `countkit` first, then locates and initializes `core`. The file may be empty or contain a docstring, selected exports and other necessary lightweight definitions. A plain directory containing this file is not automatically installed; package discovery and installation are separate.

A minimalist initialization file is:

```python
"""Count utilities."""
```

A selective re-export is:

```python
# countkit/__init__.py (illustrative)
from .core import double
```

Then users may write `from countkit import double`. This establishes a convenient import path if `double` is supported. It does not cause `from countkit import *` to recursively load every source file. `__all__`, if defined, guides wildcard imports; it is neither access control nor a comprehensive API contract.

Keep initialization inexpensive. Avoid loading large ML models, opening a database connection, reading mandatory user configuration or launching a CLI as a consequence of importing a package. Such side effects can make every submodule import fail or add hidden startup cost. Initialization may still execute arbitrary Python code, and transitive imports execute their own initialization, so a quiet `__init__.py` alone does not prove the package is safe to import.

### 4.2 Regular packages versus implicit namespace packages

A regular package has a distinct initialization module. An implicit namespace package can combine multiple directory portions under a common name without that initialization file. The import machinery can find such portions when the containing paths are available. This is useful when independently distributed components deliberately share a namespace. It is not needed for our one-project teaching example.

```text
Regular package                    Possible namespace portions
parent/                            parent_a/               parent_b/
  countkit/                          sharedlab/              sharedlab/
    __init__.py                        stats.py                rules.py
    core.py
```

If both parents in the right-hand example participate in search, and no conflicting regular package takes precedence, Python can expose `sharedlab.stats` and `sharedlab.rules` under the same namespace. A namespace may have more than one search location, whereas an ordinary filesystem regular package usually starts with one. A directory without `__init__.py` can also be ordinary non-code data or an undiscoverable directory; its existence is not a guarantee that a namespace will be formed or included in a distribution.

**Decision for this lesson:** use regular packages, with `__init__.py` in each code package. Explicitly disable implicit namespace discovery in the selected build configuration. This prevents accidentally treating resource directories as code packages and makes package intent clear. Do not interpret that backend setting as disabling namespace imports in the interpreter. Advanced namespace distribution and monorepo decisions are deferred to Module 22.

## 5. From one script to a project: organize by responsibility

Do not start a three-line calculation by creating ten layers. First identify requirements. A standalone script can be appropriate for a local disposable task. The need to reuse a calculation in two applications, test it independently or install it as a command justifies a structure with a core and an adapter.

| Requirement | Responsibility | Candidate location |
|---|---|---|
| Double a validated integer | Computation and validation | `core.py` |
| Parse a user's command-line argument and display a result | Application entry point | `cli.py` |
| Read a bundled label when explicitly requested | Resource access | `_resources.py` |
| Offer a stable simple import | Public facade of names, not a new architectural layer | `__init__.py` |
| Declare installable files and project identity | Build/project metadata | `pyproject.toml` |
| Verify normal and failure behavior | Tests | `tests/` |
| Teach a colleague how to run it | Documentation | `README.md` |

A dependency arrow below means **the source on the left imports or depends on the module on the right**, not necessarily the order of every runtime call.

```text
                 c04demo.cli
                    |    |
                    v    v
            c04demo.core  c04demo._resources
                    ^             |
                    |             v
            c04demo.__init__   bundled label.txt (data)

 tests -> supported behavior of core, resources and CLI
```

The package initialization happens before CLI module initialization; the diagram describes explicit source relationships only. `core.py` has no dependency on the CLI, terminal arguments, environment variables or file paths. A caller can use it in a notebook, a batch job or an inference adapter. The CLI owns display and process exit semantics. The resource module reads the bundled data when called, not at import. This is a small example of separating computation from infrastructure, without imposing an enterprise layering framework.

### 5.1 Public and internal modules

A public API is a promise about behavior and supported access paths. A leading underscore in `_resources.py` signals that callers should not rely on the module unless it is explicitly documented as supported. Python does not prohibit importing it. A caller who depends on `c04demo._resources` may break when the implementation moves even if the supported `c04demo.double` continues working.

For this project, supported interfaces are `from c04demo import double`, `python -m c04demo.cli COUNT`, and the installed `c04-demo COUNT`. We also support the `--label` option as a CLI feature. A test of the CLI can check the label without importing an internal module; the implementation may change while the contract stays stable. We intentionally do not promise that `core.py` will always be the file defining `double`, even though consumers can currently import it.

When restructuring an existing real library, identify which import paths are already used and supported. Moving a public function to another module without preserving its existing public path can be a breaking change. A selective re-export may preserve that path, but do not create long chains of aliases without a reason. Module 16 covers compatibility and deprecation policies in depth.

## 6. Flat layout and `src/` layout

### 6.1 Flat layout

In a flat layout, importable source is next to project metadata, typically directly under the root:

```text
count-flat/
├── pyproject.toml
├── README.md
├── c04demo/
│   ├── __init__.py
│   ├── core.py
│   └── cli.py
└── tests/
    └── test_core.py
```

This is valid project organization. From the root, a conventional Python invocation often searches that directory early. `import c04demo` may succeed even before the distribution is installed. That is convenient for quick development, and a properly built flat-layout distribution can work perfectly well when installed.

The danger is a misleading test result: source-tree access can conceal an incomplete package build or a missing installation. For example, the source tree contains `c04demo`, but an incorrectly configured wheel contains only metadata. A test run from the checkout may pass because it imported local files, while the actual user cannot import the installed package. The successful test answered a different question.

### 6.2 `src/` layout

In this layout, the importable code is placed beneath a source root:

```text
count-src/
├── pyproject.toml
├── README.md
├── src/
│   └── c04demo/
│       ├── __init__.py
│       ├── core.py
│       └── cli.py
└── tests/
    └── test_core.py
```

The intended import name remains `c04demo`, not `src.c04demo`. The directory `src` is an organizational source root, not part of the supported API. Do not put `__init__.py` in `src/` for this purpose. Python may nevertheless discover an incidental namespace named `src` in some source-tree contexts; relying on that is the wrong contract.

With an ordinary invocation from the checkout root, `src/c04demo` is not directly beneath the initial search directory. In a clean environment, importing `c04demo` normally fails until you install the project or otherwise explicitly configure the source path. This is useful friction: it encourages a consistent installation workflow instead of implicitly running the checkout. It is not an absolute isolation guarantee; an IDE, test runner, `PYTHONPATH`, current directory or editable install can expose source. Inspect the actual origin when it matters.

### 6.3 Compare alternatives

| Criterion | Single script | Flat package | `src/` package |
|---|---|---|---|
| Quick local start | Simplest | Convenient from root | Usually install/configure first |
| Reuse in other projects | Limited unless importable | Good with correct installation | Good with correct installation |
| Accidental checkout import | Not the main concern | Easier to conceal installation defects | Reduced from project root |
| Packaging work | None if not distributed | Configure discovery correctly | Configure source-root discovery |
| Testing installed result | Not meaningful for an uninstalled script | Separate environment and outside cwd essential | Separate environment and outside cwd still essential |
| Appropriate choice | Temporary personal automation | Small maintained package with disciplined tests | Reusable SDK, library or CLI with installation as a central requirement |

Choose `src/` for the guided installable CLI because verification from an installed environment is a stated requirement. Choose a flat layout for a small existing utility if moving it brings no practical benefit and its installation checks already work. Moving a project to `src/` is not a performance optimization; directory depth adds no promised speedup to your application. It improves a development boundary, at the cost of an installation step and configuration. For a growing repository, add packages and subpackages when a coherent group has distinct responsibilities, not when the directory tree needs to look more impressive.

## 7. What belongs where in a maintainable project?

A representative layout for a future reusable Python component is:

```text
project-root/
├── pyproject.toml       # install/build/project metadata; tool config when needed
├── README.md            # setup, public usage, limits and test command
├── .gitignore           # generated artifacts and local secrets, if using Git
├── LICENSE              # actual approved license, when applicable
├── src/
│   └── examplekit/
│       ├── __init__.py
│       ├── core.py
│       ├── cli.py
│       └── data/         # intentionally bundled small read-only resources
├── tests/
│   ├── test_core.py
│   ├── test_cli.py
│   └── fixtures/         # small synthetic test inputs, if needed
├── docs/                 # additional guides only when README is insufficient
└── scripts/              # developer helpers, not automatically public interfaces
```

This is an illustration of a project implementation, not an addition to the curriculum tree. The guided specimen uses only files necessary for its requirements. A real license must be selected by the rights holder; a missing license is not permission to redistribute. Do not add a pretend license merely to complete a tree.

### 7.1 Source and tests

Keep tests outside the application import package when they are not a feature delivered to users. Test files can mirror key responsibilities (`test_core.py`, `test_cli.py`), without creating a mirror of every implementation detail. Test the supported interface, important failure cases and one actual installed workflow. A test runner may alter its import paths during discovery, so a green test result alone does not establish which copy of the code ran. Verify module origin explicitly. Test fixtures should be deterministic, small, synthetic and isolated from real customer data.

Separating tests from source does not forbid distributing tests if a project has a reason to do so; it makes the default intention clear. For our configuration only `c04demo` and its subpackages are selected, and no `tests` package is included in the wheel. Tests remain available in the checkout and can be run against the installed version.

### 7.2 Configuration and metadata

The root `pyproject.toml` describes the project for compatible tools. It is not an application secret store. It can declare project metadata, the build backend and tool-specific configuration. A runtime configuration file, e.g. a user's `settings.toml`, is a different concern; its location and ownership should be explicitly defined by the application. Do not automatically read an arbitrary file called `settings.toml` from the caller's working directory without documenting that contract.

If you need configuration for a development tool, put it in the documented location for that tool. Do not scatter duplicate settings across multiple files simply because different projects do so. Do not assume TOML tables are valid just because they parse; each tool has its own schema. Files 05 and 11 cover those schemas later.

### 7.3 Documentation and environment files

A README should tell a colleague what the software does, how to install it, how to run it, what inputs are valid and how to verify it. More extensive examples belong in documentation when justified. A `.venv` contains environment-specific installed code, not the authoritative source of the project. Treat it as disposable, do not edit business code directly inside it, and do not commit it. Build products (`dist/`, `build/`, `*.egg-info`, `__pycache__/`) are generated outputs, not replacements for source. Exact ignore policy depends on what the repository needs to track. Never put tokens, personal data, credentials or private model files in shared fixtures or metadata.

### 7.4 Packaged resources versus runtime data

Three types of files often get confused:

| Type | Example | Ownership and access |
|---|---|---|
| Bundled read-only resource | A tiny label or default schema shipped with the package | Build includes it; access via package resource API |
| User-supplied data | A CSV path passed to a CLI | Caller chooses it; validate and open explicitly |
| Generated output | Results, logs, checkpoints | Application writes to explicitly selected authorized location |

A file referenced as `Path("data/label.txt")` is resolved relative to the process working directory, not relative to the Python file. It may work during development and fail when the same program starts from a different folder. For data intentionally included with an import package, use the standard library `importlib.resources` with a known package and resource name. Do not assume resources always correspond to ordinary writable filesystem paths. For external data, accept an explicit path and document how relative paths are interpreted. Never write model outputs into installed package directories by default; those may be read-only, shared or replaced at reinstall.

## 8. Guided lab A — prove the source-tree difference

**Objective:** Demonstrate that importability from a checkout and installation are separate facts. **Difficulty:** beginner. **Prerequisites:** §§3–7 and Files 01–03. **Tools:** Python 3.13, shell, editor; no third-party dependencies. **Inputs:** fixed integer 7; **output:** 14 where import succeeds. **Constraint:** use fresh disposable directories and one clean interpreter; no modifications to global import paths.

Create a new folder `c04-layout-lab` in an authorized writable workspace. All example directories are temporary siblings under it. Use your editor or file manager to create the directory tree; do not overwrite an existing project. Throughout these labs, `python` means a verified Python 3.13 interpreter, not an arbitrary system alias. On Windows you may use `py -3.13` to locate it before creating an environment. On POSIX use `python3.13` if that is the installed executable. Record the actual path and version.

From the lab root, create a fresh environment for verification:

```bash
python --version
python -m venv .verify-env
```

This creates an interpreter environment and normally bootstraps pip; it does not install our teaching project. If the command fails due to missing `venv` or `ensurepip`, stop and use an approved Python installation; do not modify system-managed packages to force success. See File 08 later. The commands below use the environment's explicit interpreter path rather than depending on activation. On Windows substitute `.verify-env\Scripts\python.exe` for `.verify-env/bin/python` (relative to the same directory), using PowerShell rather than POSIX shell syntax where appropriate.

Create the following minimal trees:

```text
c04-layout-lab/
├── .verify-env/
├── flat-probe/
│   └── layoutprobe/
│       ├── __init__.py
│       └── core.py
├── src-probe/
│   └── src/
│       └── layoutprobe/
│           ├── __init__.py
│           └── core.py
└── outside/
```

Each probe's `layoutprobe/__init__.py` is empty. Each `core.py` has identical contents:

```python
def double(n):
    return n * 2
```

Before running, ensure `layoutprobe` is not already installed in `.verify-env` and that you did not reuse a previous environment. `-E` tells CPython to ignore `PYTHON*` environment variables, so a configured `PYTHONPATH` is not part of this experiment. These probe commands do not use `-I`, because we want to observe the ordinary initial search location. Run from the indicated directories, adapting paths if your workspace differs.

```bash
# From c04-layout-lab/flat-probe
../.verify-env/bin/python -E -c "import layoutprobe.core as m; print(m.double(7)); print(m.__file__)"
# From c04-layout-lab/src-probe
../.verify-env/bin/python -E -c "import layoutprobe.core as m; print(m.double(7))"
# From c04-layout-lab/src-probe/src
../../.verify-env/bin/python -E -c "import layoutprobe.core as m; print(m.double(7)); print(m.__file__)"
# From c04-layout-lab/outside
../.verify-env/bin/python -E -c "import layoutprobe.core as m; print(m.double(7))"
```

Expected observations (paths vary):

| Working directory | Expected outcome | Why |
|---|---|---|
| `flat-probe` | 14; path under `flat-probe/layoutprobe` | Checkout package is on ordinary search path |
| `src-probe` | Nonzero status; missing `layoutprobe` | Source root is not the current directory |
| `src-probe/src` | 14; path under `src-probe/src/layoutprobe` | Explicit source-root cwd makes package discoverable |
| `outside` | Nonzero status; missing `layoutprobe` | Neither checkout nor installed package is exposed |

To record exit status immediately after a command, use `echo $?` in a POSIX shell or `$LASTEXITCODE` in PowerShell. Do not run another native command before inspecting the status. Compare the observed paths and outputs with your prediction. The third result does **not** mean changing cwd is the recommended workflow. It is a counterexample to the idea that `src/` always prevents source imports. A development environment can intentionally expose the source, but an installed-package test must establish where its code came from.

**Independent variation:** Rename only the import package in a new copy (not the directory above it). Predict which import changes and which paths remain valid. Try a misspelled import; explain the traceback. Record the exact command, cwd, interpreter, output and status. If a probe unexpectedly succeeds, inspect `sys.path` and `m.__file__`; do not hide the observation by inserting a search path. Keep the same function behavior. **Acceptance:** all four contexts explained, failure reproduced, and evidence includes origin for both successful runs. **Cleanup:** preserve notes; remove only the temporary probe directories you created, using your file manager after confirming their paths. Keep the verification environment for Lab B.

## 9. Guided lab B — construct an installable `src/` project

**Objective:** Create a complete minimal local CLI and verify its layout and interfaces. **Difficulty:** intermediate. **Prerequisites:** Lab A, File 03, basic integer validation and exception handling. **Tools:** Python 3.13, editor and standard library; local approved setuptools backend and pip for §10. **Constraints:** no runtime dependencies, synthetic integer input, no external calls, no publication. This adapts the C04 roadmap's Appendix A `c04demo` specimen: retain the local distribution/import naming, count calculation and CLI boundary, leave the registry/plugin and quality-tool configuration for their designated lessons, and introduce a small bundled label to test resource inclusion.

### 9.1 Requirements and contracts

| ID | Requirement | Verification |
|---|---|---|
| C1 | `double(n)` accepts exact nonnegative integers, returns twice the value | 7→14; 0→0; 2→4 |
| C2 | Reject negative integers, booleans and non-integer values | `ValueError` for each |
| C3 | CLI accepts integer `COUNT`, prints result and exits 0 | 7→stdout `14\n` |
| C4 | CLI rejects negative/non-numeric counts with stderr and status 2 | no stdout; useful diagnostic |
| C5 | `--label` prints bundled label and result | `Count: 14\n` |
| C6 | Importing package/CLI performs no startup or visible I/O | sentinel printed after import; stderr empty |
| C7 | Installed distribution runs from an unrelated cwd; module origin is inside target environment | separate non-editable install and origin check |
| C8 | Installed package contains the intended resource and does not ship tests | wheel member inspection and CLI smoke test |

`bool` is a subclass of `int`; we deliberately reject it in this contract, rather than silently treating `True` as count 1. A Python integer is not limited to a machine word, but the lab uses small values; no throughput or arbitrary-resource guarantees are made. The CLI receives strings from the shell; `argparse` converts the positional argument before calling the core. The library function does not parse strings. A missing bundled resource is an installation defect, not an invalid count. Do not swallow it or substitute an invented default; investigate the build.

Create the following new project under `c04-layout-lab/`, named `count-project`. Use exactly the files below. This is a disposable implementation workspace, not a new curriculum folder. The `outside` directory and `.verify-env` already exist as siblings.

```text
count-project/
├── pyproject.toml
├── README.md
├── src/
│   └── c04demo/
│       ├── __init__.py
│       ├── core.py
│       ├── cli.py
│       ├── _resources.py
│       └── data/
│           └── label.txt
└── tests/
    ├── test_core.py
    └── test_cli.py
```

### 9.2 Create project metadata

**File: `pyproject.toml`**

```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-demo"
version = "0.1.0"
description = "Local count-layout teaching specimen; do not publish"
readme = "README.md"
requires-python = ">=3.13,<3.14"
dependencies = []

[project.scripts]
c04-demo = "c04demo.cli:main"

[tool.setuptools.packages.find]
where = ["src"]
include = ["c04demo", "c04demo.*"]
namespaces = false

[tool.setuptools.package-data]
c04demo = ["data/label.txt"]
```

Understand the information, not merely the spelling:

| Configuration | Purpose in this example |
|---|---|
| `[build-system]` | Selects the code that builds the distribution and its required version. The pin is for the controlled teaching run. |
| `[project]` | Standard identity and metadata, including the declared interpreter compatibility range. |
| `dependencies = []` | Our code imports only the standard library and itself. Build dependencies are separate. |
| `[project.scripts]` | Requests an installed command invoking the `main` callable; it is not a shell script file in the source tree. |
| `where = ["src"]` | Tells the selected backend to search the source root for packages. |
| `include = [...]` | Selects our intended package and descendants by qualified package name. |
| `namespaces = false` | Discovers regular packages only in this backend search. |
| `[tool.setuptools.package-data]` | Requests inclusion of the named data file within `c04demo`. |

The standard tables and setuptools-specific tables serve different tools; another backend may use another discovery configuration. The upper Python bound reflects the chosen teaching baseline, not proof that later versions are incompatible. Do not apply such bounds to general libraries without a support rationale. File 05 will teach metadata in more detail. There is no lockfile in this tiny example; a pin of one build requirement is not a fully reproducible build environment.

### 9.3 Implementation files

**File: `src/c04demo/__init__.py`**

```python
"""Reusable count utilities."""

from .core import double

__all__ = ["double"]
```

This exports the intended public function and initializes the core when the package is first imported. It does not run the CLI.

**File: `src/c04demo/core.py`**

```python
"""Pure computation for the count utility."""


def double(n):
    """Return twice a nonnegative integer; reject other inputs."""
    if type(n) is not int or n < 0:
        raise ValueError("expected a nonnegative integer")
    return n * 2
```

The type check short-circuits before the comparison for non-integers. No file, network, parser or global state is required. This makes the core independently testable. Typing annotations will be introduced in Module 08's typing lessons; here the runtime validation is explicit.

**File: `src/c04demo/_resources.py`**

```python
"""Read a small bundled resource on demand."""

from importlib.resources import files


def read_label():
    return files("c04demo").joinpath("data", "label.txt").read_text(
        encoding="utf-8"
    ).strip()
```

The anchor is the known package, not a caller-controlled path. `files` returns an object representing traversable package resources; `joinpath` selects the bundled file, `read_text` loads it using the explicit encoding, and `strip` removes the trailing newline. The function does not execute during import. This example reads a single tiny trusted text file. Do not generalize it to arbitrary large or untrusted files without validation and resource limits.

**File: `src/c04demo/data/label.txt`**

```text
Count
```

**File: `src/c04demo/cli.py`**

```python
"""Command-line interface for the count utility."""

import argparse
import sys

from ._resources import read_label
from .core import double


def main(argv=None):
    parser = argparse.ArgumentParser(description="Double a count")
    parser.add_argument("count", type=int)
    parser.add_argument("--label", action="store_true")
    args = parser.parse_args(argv)
    try:
        result = double(args.count)
    except ValueError as exc:
        print(str(exc), file=sys.stderr)
        return 2
    if args.label:
        print(f"{read_label()}: {result}")
    else:
        print(result)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

`main` accepts an optional list of argument strings for controlled use; the installed command calls it without arguments. `argparse` handles conversion errors, usage and help. The core handles the nonnegative constraint. On success the CLI writes one line, not a value plus unrelated diagnostic output. The guard supports explicit module execution; it does not prevent all import-time behavior. Notice that the resource error is not caught as a count error. This is appropriate for our local diagnostic specimen; a product may require a specific operational error contract later.

**File: `README.md`** (copy the text, not the surrounding fence)

```text
# Local count-layout teaching specimen

Python 3.13. Double a nonnegative integer. No runtime dependencies.
The public function is `from c04demo import double`.

After a local non-editable installation into your selected environment:
- `python -m c04demo.cli 7` prints `14`.
- `python -m c04demo.cli 7 --label` prints `Count: 14`.
- `python -m c04demo.cli -1` fails with status 2.
- The installed command `c04-demo 7` has the same successful behavior.

Build and installation: use the local, approved-backend procedure in the lesson.
From outside the checkout, run the verification environment's Python with
`-I -m unittest discover -s /absolute/path/to/count-project/tests -v`.
Replace the path with your real absolute test directory.

Local training only. Do not upload this placeholder distribution.
```

### 9.4 Trace a request

```text
Shell: c04-demo 7 --label
  -> installed wrapper imports c04demo.cli
  -> initializes c04demo and its selected exports
  -> wrapper calls main()
  -> parse strings: count=7, label=True
  -> double(7) returns 14
  -> read_label() reads package resource, returns "Count"
  -> print "Count: 14"
  -> main returns 0; wrapper exits successfully
```

Ordinary `import c04demo` does not invoke `main`. `python -m c04demo.cli` locates the module and executes its guard instead of using the installed wrapper, but both paths call the same computation. `python src/c04demo/cli.py` is not the supported launch method: the relative imports depend on package context. Use the selected interpreter, not the editor's guessed path.

### 9.5 Verification tests

A unit test compares an observable result with an independent expected value. An installed smoke test checks a narrow representative path in the target environment; it does not prove the entire product works. Here we use both.

**File: `tests/test_core.py`**

```python
import unittest

from c04demo import double


class DoubleTests(unittest.TestCase):
    def test_normal(self):
        self.assertEqual(double(7), 14)
        self.assertEqual(double(2), 4)

    def test_zero(self):
        self.assertEqual(double(0), 0)

    def test_invalid(self):
        for value in (-1, True, 2.5, "7", None):
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    double(value)
```

The expected values are literals chosen from the contract, not generated by calling `double` a second time. Test both input types and value boundaries. The test class and `assertEqual` are part of `unittest`; do not worry about advanced OOP yet.

**File: `tests/test_cli.py`**

```python
import subprocess
import sys
import tempfile
import unittest
from pathlib import Path

import c04demo


class CLITests(unittest.TestCase):
    def run_python(self, *args):
        with tempfile.TemporaryDirectory() as cwd:
            return subprocess.run(
                [sys.executable, "-I", *args],
                cwd=cwd,
                capture_output=True,
                text=True,
                timeout=10,
                check=False,
            )

    def test_installed_origin(self):
        origin = Path(c04demo.__file__).resolve()
        self.assertTrue(origin.is_relative_to(Path(sys.prefix).resolve()), origin)

    def test_normal(self):
        result = self.run_python("-m", "c04demo.cli", "7")
        self.assertEqual((result.returncode, result.stdout, result.stderr),
                         (0, "14\n", ""))

    def test_label(self):
        result = self.run_python("-m", "c04demo.cli", "7", "--label")
        self.assertEqual((result.returncode, result.stdout, result.stderr),
                         (0, "Count: 14\n", ""))

    def test_invalid(self):
        for raw in ("-1", "hello"):
            with self.subTest(raw=raw):
                result = self.run_python("-m", "c04demo.cli", raw)
                self.assertEqual(result.returncode, 2)
                self.assertEqual(result.stdout, "")
                self.assertTrue(result.stderr)

    def test_import_safe(self):
        result = self.run_python("-c", "import c04demo.cli; print('READY')")
        self.assertEqual((result.returncode, result.stdout, result.stderr),
                         (0, "READY\n", ""))
```

The tests create temporary working directories and launch the same interpreter via `sys.executable`. CPython's `-I` isolated mode ignores `PYTHON*` variables, user site packages and unsafe initial path insertion. It is a useful diagnostic, **not** a security sandbox. `timeout=10` prevents a single child test from hanging indefinitely. `check=False` lets tests inspect expected nonzero statuses. The sentinel demonstrates that control returns after import; stream checks detect accidental prints. These checks do not establish absence of all side effects (for example a quiet file write). Review source as well.

The origin test intentionally targets this lab's non-editable installation inside a fresh venv. It is not a universal test for arbitrary projects: an editable install is expected to refer to checkout files, and installed environments can have other valid schemes. Verify the actual path and metadata in addition to this assertion. No test manipulates `sys.path` to make the package importable.

## 10. Guided lab C — build, install and verify away from the checkout

**Objective:** Prove a portable installation rather than a source-tree accident. **Difficulty:** intermediate. **Inputs/outputs:** §9 contracts. **Preconditions:** completed project, fresh `.verify-env`, approved build interpreter and backend, no network or credentials needed for the offline route. **Deliverables:** exact commands, environment records, artifact filename, installed origin, CLI results and tests. **Stop conditions:** missing approved backend, unexpected dependency fetch, unreviewed source or configuration, unexpected installation destination, nonzero build result or tests that import the wrong copy.

### 10.1 Separate build and runtime environments

A build frontend invokes the configured backend to prepare a distribution. Pip is a frontend/installer in the following workflow; setuptools is the backend. A wheel is a file containing the installable payload and metadata. In the default isolated build workflow, a frontend may obtain required build packages; our controlled offline exercise instead uses a known preconfigured build interpreter with setuptools 82.0.1. This is a teaching constraint, not a recommendation to disable isolation for every project. Build isolation is dependency isolation, not protection against arbitrary code execution.

Use an already approved Python 3.13 build environment (not an administrator account or system-managed Python installation). Verify its identity before building. From `count-project/`, using that interpreter as `python`:

```bash
python --version
python -m pip --version
python -c "import sys; from importlib.metadata import version; print(sys.executable); print(version('setuptools'))"
```

The backend version must be `82.0.1` for this specific configuration. If unavailable, stop the offline build and obtain a reviewed artifact via your approved source or revisit with File 08. Do not download arbitrary names suggested by an error or by an AI agent, bypass index policies or copy unknown files into site-packages. If you have an approved local wheelhouse with the exact backend and any necessary dependencies, you may create a disposable build venv and install from it using `python -m pip install --no-index --find-links /approved/wheelhouse setuptools==82.0.1` with that build venv's interpreter; replace the example path with the approved local directory. This is a conditional setup procedure, not an instruction to fetch from the internet. Record the source and versions. If unavailable, complete the layout/design exercises and mark build verification pending.

### 10.2 Build the local wheel

From `count-project/`, using the verified build interpreter:

```bash
python -m pip --isolated --disable-pip-version-check wheel --no-index --no-deps --no-build-isolation --no-cache-dir --wheel-dir dist .
```

The final dot refers to the current project directory, so check cwd and `pyproject.toml` first. The command writes a wheel and may leave generated build metadata in the checkout. `--no-index` avoids index lookup; `--no-deps` skips resolving runtime dependencies (safe here only because the declared runtime list is empty); `--no-build-isolation` uses the available backend; `--no-cache-dir` avoids reuse of pip caches for this exercise. `--isolated` tells pip to ignore environment variables and user configuration, but does not override every possible system configuration or sandbox the process. The package and backend are trusted local fixtures; if your machine's policies require stronger isolation, use the approved sandbox or stop. Budget at most about a minute or two per build for this tiny project; if it hangs, interrupt it and inspect the reason rather than rerunning indefinitely. No upload occurs.

Expected artifact for this pure-Python teaching project with the specified metadata is `dist/c04_demo-0.1.0-py3-none-any.whl`. Inspect the actual filename before using it; do not blindly install a wildcard if other artifacts exist. The compatibility tags and wheel format are covered in Module 22. Do not infer support for all Python versions merely because a filename has `py3` in it: the metadata declares a narrower Python range.

Inspect the wheel as a ZIP archive without extracting it:

```bash
python -m zipfile -l dist/c04_demo-0.1.0-py3-none-any.whl
```

Look for `c04demo/__init__.py`, `core.py`, `cli.py`, `_resources.py`, `data/label.txt` and the distribution metadata directory. `tests/` should not be part of this runtime wheel. A file list is a useful structural check, not proof of integrity, origin or benign behavior. The file paths need not contain `src/` because the wheel is the installed distribution layout, not a copy of the repository structure.

### 10.3 Install into the independent verification environment

From `count-project/`, using the environment created in Lab A (ensure it is still fresh, not previously installed with `c04-demo`):

```bash
../.verify-env/bin/python -m pip --isolated --disable-pip-version-check --no-cache-dir install --no-index --no-deps dist/c04_demo-0.1.0-py3-none-any.whl
../.verify-env/bin/python -m pip --isolated --disable-pip-version-check --no-cache-dir check
```

In PowerShell use `..\.verify-env\Scripts\python.exe` instead. The first command installs the exact local wheel into `.verify-env`, not the build environment. The second checks installed dependency consistency, not functional correctness. Both commands disable the cache to avoid depending on a writable shared pip cache. We use a non-editable installation so the target environment receives the built payload; editing the checkout does not automatically update the installed version. Rebuild and install into a fresh environment for changed code. Do not force reinstall an arbitrary environment.

An editable installation is useful for active development because it generally exposes the working source while recording distribution metadata. Backend implementation details vary. It does not replace a regular installation test of the delivered artifact. We defer the editable-install procedure and versioned environment workflow to File 08. We deliberately do not use `PYTHONPATH=src` here, because that would answer a source-tree question instead of an installed-package question.

### 10.4 Move to the unrelated working directory

From the sibling `c04-layout-lab/outside/` directory, run:

```bash
../.verify-env/bin/python -I -c "import sys, c04demo; from importlib.metadata import version; print(sys.executable); print(c04demo.__file__); print(version('c04-demo')); print(c04demo.double(7))"
../.verify-env/bin/python -I -m c04demo.cli 7
../.verify-env/bin/python -I -m c04demo.cli 7 --label
../.verify-env/bin/c04-demo 7
../.verify-env/bin/python -I -m c04demo.cli -1
```

On Windows use `..\.verify-env\Scripts\python.exe` and `..\.verify-env\Scripts\c04-demo.exe` for the command wrapper (confirm the generated file exists). The first command prints paths specific to your environment, distribution version `0.1.0` and value `14`. The import origin should be under `.verify-env`'s installed package directory, not `count-project/src`. The command wrapper and module invocation should each print `14`, the labeled form `Count: 14`, and the negative form should produce the documented stderr diagnostic and exit 2. Check that status immediately. A Windows path can look different from a Linux path; do not hard-code another machine's installation path into your project.

Run the installed test suite from the same unrelated cwd:

```bash
../.verify-env/bin/python -I -m unittest discover -s ../count-project/tests -v
```

Expected: 8 test methods pass, including subtests for invalid arguments. The explicit start directory identifies the tests in the checkout without adding the project source root to the child CLI processes. Test stdout/stderr and status are checked in separate fields. Confirm the first origin test and the metadata observation. If tests fail, preserve the output before modifying anything. A skipped or weakened check is not a repair.

### 10.5 How to interpret the evidence

| Observation | Supports | Does not prove |
|---|---|---|
| Wheel contains expected files | Payload structure | Trustworthiness, correct behavior |
| Distribution version is discoverable | Installed metadata is visible | Every import is from that distribution |
| Module origin under fresh environment | Selected code comes from that environment | All possible modules have correct origins |
| CLI works outside checkout | Representative command is portable across cwd in this environment | Every operating system or installation method works |
| Tests pass | Covered contracts match their oracles | Absence of all defects, security, production readiness |
| `pip check` succeeds | Installed dependency requirements are consistent | Correct functionality or complete provenance |

A complete evidence record combines these observations. The actual path is stronger evidence than assuming `pip install` and `python` refer to the same environment. The local build may have been reproducible for you, but one successful build cannot establish byte-identical builds across machines or time.

## 11. Guided failure investigation — detect the omitted package resource

**Objective:** Demonstrate that a successful build can still deliver an incomplete application. **Difficulty:** intermediate. **Prerequisites:** successful Lab C baseline. **Risk boundary:** change only a new disposable copy, never the original implementation or an installed system package. **Input:** `7 --label`; **expected failure:** missing package resource; plain CLI can still succeed.

1. Create a fresh sibling project `count-broken/` by copying only the authored files and directory structure from `count-project/` (not generated `dist/`, `build/`, `*.egg-info`, cache or environment files). In the copy only, leave out `src/c04demo/data/label.txt`. Keep metadata and test files unchanged. This models an accidental source omission before a build.
2. Using the same approved build interpreter, run the exact wheel command from §10 in `count-broken/`. A build can succeed even though the requested data path is missing. Inspect its actual archive list. If the backend instead reports a build error, record that diagnostic rather than claiming a successful build.
3. From the lab root create a separate `.broken-env` with `python -m venv .broken-env`. Install the broken wheel with that environment's interpreter from the broken project, substituting `../.broken-env/bin/python` for the prior installer. Do not overwrite the baseline environment. Both distributions deliberately have the same local name and version; they must not coexist in one test environment.
4. From `outside/`, run these commands:

```bash
../.broken-env/bin/python -I -m c04demo.cli 7
../.broken-env/bin/python -I -m c04demo.cli 7 --label
../.broken-env/bin/python -I -m unittest discover -s ../count-broken/tests -v
```

Expected: plain command prints 14; labeled command fails (a traceback referring to the missing resource, usually `FileNotFoundError` for a normal filesystem installation); the unchanged suite detects the labeled contract failure. Exact path text and traceback lines are environment-specific. The suite must exit nonzero. If all tests pass, check whether the wrong interpreter, artifact or test directory was used. Do not change the expected output to accept the defect.

5. Restore `label.txt` with the original exact contents in a new clean copy of the broken source or verify the untouched baseline again. For a repair demonstration, rebuild from the clean repaired source and install into a newly created verification environment, then rerun both commands and the unchanged tests. The expected result is 8 successful test methods. Keep the failing and passing transcripts separate. If space or approved tooling prevents the rebuild, retest the original baseline and explicitly mark the repaired build not run.

**Reasoning:** Why did a package import and a normal CLI call succeed even though the installation was incomplete? Because the resource is accessed only when requested, and Python code files were included. An incomplete deliverable need not fail every operation. Why was a clean build copy important? A previous build's generated files can mask what the new source actually contains. Why was a separate install important? The normal environment might still contain a working copy. This is the same principle that will matter for model preprocessing templates and configuration resources.

**Acceptance:** demonstrate the source omission, inspect the wheel, observe a failing unchanged test and verify the corrected or original baseline. Record the exact method and any unresolved repair verification. Do not claim mastery if your failure was never reproduced. Cleanup: after recording evidence, close Python processes and remove only the temporary broken/repaired directories and environments you created. Never delete installed directories in the system environment.

## 12. Systematic troubleshooting and design trade-offs

When a package works only on your machine, do not begin by installing more packages or editing `sys.path`. Start with a precise reproduction. Separate the following questions:

```text
Which interpreter? -> Which invocation and cwd? -> Which import name?
       -> Which actual module origin? -> Which distribution metadata?
       -> What did the build include? -> Which behavior or resource fails?
       -> Fix the smallest cause -> repeat unchanged verification outside checkout
```

| Symptom | Plausible cause | Diagnostic and correction |
|---|---|---|
| `ModuleNotFoundError: No module named 'c04demo'` | Source root not exposed or distribution missing from interpreter | Check `sys.executable`, selected environment, installation and import name. Install the reviewed project into the intended environment. |
| Import works only from repository root | Flat checkout import hides absent installation | Compare origin at root vs outside; run clean regular installation. |
| Import works after `cd src` only | Source tree exposed, not installed | Restore documented cwd and installation workflow. |
| Relative import has no known parent | Direct execution of package-internal file | Use `python -m c04demo.cli` or installed command. See File 03. |
| `import c04_demo` fails but pip lists `c04-demo` | Distribution and import names differ | Read documented API and installed file list; use `c04demo`. |
| Command is not found | Environment's executable directory not selected, or command absent | Invoke the full generated wrapper path; inspect metadata before modifying `PATH`. |
| `__file__` points at an unexpected checkout | Shadowing, IDE or editable install | Check search context and origin, test with clean environment. Do not delete unrelated files. |
| Resource missing outside project | File not packaged, or cwd-relative path | Inspect wheel, use package resources for bundled data, explicit path for external data. |
| Backend unavailable in offline build | Required build version not installed | Stop, use approved build environment or wheelhouse, record limitation. |
| Old behavior after editing source | Regular install still holds earlier artifact | Rebuild from clean source and install into a fresh environment. |
| Package init triggers CLI or cycle | Import-time startup or coupling | Use guard and split responsibilities; inspect traceback (Files 01–03). |
| Tests import wrong copy | Test runner or path customization | Inspect origin and run independent outside-checkout test, not a source-path patch. |

For low-risk read-only diagnostics, use the selected interpreter's `-m pip show c04-demo` and `-c` probe in §10. A metadata result and an import result are different observations. When an import itself executes code, only import code you are authorized to trust. Never inspect unfamiliar packages by executing arbitrary startup commands supplied by an untrusted repository. Inspect source/configuration statically first. Avoid naming local files `json.py`, `argparse.py`, `typing.py` or other standard library/dependency names; such files can shadow real imports in some contexts.

### 12.1 Costs, performance and security

There is no meaningful universal Big-O comparison between a flat project and `src/` layout. Import cost depends on actual discovery, initialization, dependencies and resources. In the count utility, integer doubling cost depends on integer size; for the small fixed-size teaching inputs it is effectively constant for our practical purpose. Reading a resource of `b` bytes requires at least reading its contents, and this implementation stores the decoded text in memory. We deliberately ship one tiny label. The architecture avoids reading it on every ordinary import, not because we measured latency but because it keeps the responsibility explicit. Later performance lessons own profiling and measurement.

A directory boundary is not a permission boundary. A leading underscore does not protect secrets, a venv is not a malicious-code sandbox, and `src/` is not a supply-chain control. Review build configuration and every executable dependency. Verify names and origins; typosquatting and dependency confusion exploit trust in a name. No license/compliance conclusion follows from a successful build. For this local project no network access, credentials, or release is required. For real distribution, verify ownership, dependency licenses and source authorization in the later packaging lessons.

### 12.2 Decision exercise: when not to choose `src/`

A teammate wants a 20-line one-time CSV renaming script that will be run only by its author. Creating a distribution, a public API facade and five modules might increase onboarding time without solving a demonstrated problem. A single guarded script with a few carefully designed tests can be adequate. Contrast that with an internal preprocessing SDK consumed by multiple training jobs and an inference service: installation verification, stable imports, versioned metadata and tests against delivered code now matter. A `src/` package is a reasonable default for the second case, but a properly tested flat package is still viable.

Record a short decision note: context, actual requirements, two alternatives, chosen structure, cost and when you would reconsider. Do not write a formal ADR for every directory name; Module 16 develops that discipline. This note builds the habit of justifying design choices with evidence rather than slogans.

## 13. Independent programming exercises

Do not look up a completed implementation or ask an assistant to generate one. Use your own requirements, diagram, code and tests. The shared evidence and safety instructions in §§8–12 apply to every exercise: new disposable workspace, Python 3.13, synthetic data, no network, no global package changes, explicit interpreter and origin, record actual results, stop on unapproved tooling, cleanup only your own temporary directories. The exercises require no new runtime libraries. For any installation exercise use the approved local backend procedure from §10, not an arbitrary external package index.

### Exercise 1 — organize a temperature utility (beginner)

**Objective/lesson:** Choose responsibilities and create a regular flat package before considering installation. **Prerequisites:** §§3–8, functions. **Problem:** two users need a reusable Celsius-to-Fahrenheit function and an optional command-line presentation. **Required tree:** `temperature-tool/` with `tempkit/__init__.py`, a computation module, a CLI module, `tests/` and README. A build configuration is optional for this source-only exercise. **Contract:** public `from tempkit import to_fahrenheit`; numeric input from the set of finite integer or float values (exclude booleans); output in Fahrenheit. Reject nonnumeric values and nonfinite floats with a meaningful exception. Use small representative values. CLI receives a single finite number; normal output is the number, invalid input reports an error and returns nonzero. Define output formatting in your README. Import does not read input or print.

| Input | Expected result |
|---|---|
| 0 | 32 |
| 100 | 212 |
| -40 | -40 |
| `True`, string at library boundary, infinity | rejection |

**Design guidance:** draw the dependency arrow from CLI to computation. Decide which module owns conversion from terminal text and which owns computation validation. Use standard library `math.isfinite` for finite floats if appropriate. Avoid silent overflow for extreme values by choosing a documented accepted input range if needed; disclose your range and test boundaries. No requirement to support arbitrary numeric types. **Tasks:** build the package, verify import at root, test from outside before installation to observe failure, explain why a flat package may be sufficient. **Hints:** use re-export sparingly; test import safety using a fresh process and a sentinel. **Deliverables:** tree, code, at least five normal/boundary/invalid tests, README, expected/actual transcript, alternative comparison. **Acceptance:** core tests pass without CLI involvement; no import-time startup; observed origin and failure explained. If the documented range changes the supplied finite-domain contract, record the narrower contract as a design limitation rather than claiming full original support.

### Exercise 2 — migrate a flat validation library (intermediate)

**Objective:** Preserve a public import path during a layout migration and prove the installed artifact. **Prerequisites:** §10. **Problem:** design a tiny `recordcheck` flat package whose public `valid_id(value)` returns `True` for nonempty strings of ASCII digits and `False` otherwise. A caller imports `from recordcheck import valid_id`. Do not broaden the rule to Unicode digits unless requirements change. **Required tree:** start with root `recordcheck/`, `tests/`, README and minimal `pyproject.toml`; migrate to `src/recordcheck/`, keeping project metadata and tests at root. Use a new local-only distribution name, not a real package you downloaded. **Contract:** `"123"` true; `"0"` true; `""`, `"12a"`, `123`, `None`, `"１２"` false. No implicit coercion, file or network I/O. The import path and test expectations must remain identical after migration.

**Tasks:** implement flat baseline and run tests; use a clean interpreter to demonstrate cwd-dependent source import; copy source into a new `src` project and change backend discovery; build, inspect and install in a fresh environment; verify outside cwd using the original public import and tests. Record origin and version. **Hints:** `str.isdigit()` alone accepts characters beyond ASCII; use an explicit range or combine conditions. A layout change should not require new business logic. **Failure case:** deliberately set the discovery include pattern incorrectly in a disposable copy, inspect whether the build succeeds and what the artifact contains; test the installed import in a separate environment. If the build refuses, capture the diagnostic. **Deliverables:** before/after trees, unchanged tests, packaging diff, commands, origin and failure evidence, a small design decision. **Acceptance:** identical public contract after migration, correct artifact inspection and independent external import. Do not treat a build failure as a passed installed test.

### Exercise 3 — distinguish resource and caller data (advanced within lesson scope)

**Objective:** Design explicit resource ownership and detect a cwd-dependent defect. **Prerequisites:** §§7–12, C02 file paths. **Problem:** create an installable `tagreport` package. Public `make_report(count, tag)` returns `"tag: count"` for nonnegative integers and nonempty tags; a CLI accepts a count and optional `--tag-file PATH` with one UTF-8 text tag. Without the option, it reads a packaged default tag `Report`. **Required tree:** `src/tagreport/` with computation, CLI, resource helper, bundled tiny default text file; root tests, README and metadata. Keep test data separate. **Contracts:** count 0 and default yields `Report: 0`; custom tag file containing `Batch\n` with count 3 yields `Batch: 3`; reject invalid counts, empty stripped tags, missing external files with a documented nonzero result and stderr. Use only authorized explicit test files within your temporary workspace; restrict fixture sizes (e.g. at most 1 KiB) and document handling of oversized files. No arbitrary paths from untrusted users in this local lab.

**Tasks:** design the public interface, define validation before coding, create tests with known expected outputs, build/inspect/install, run from an unrelated cwd with and without explicit external path. Demonstrate a defect by replacing resource access with a cwd-relative open in a disposable copy and show a test fails; restore original. **Hints:** packaged resources and caller files have different lookup rules; validate text and counts separately; do not allow an empty tag to silently become the default. **Trade-off:** consider whether a one-word default should be a constant rather than bundled data. The resource is required here for learning; in a real application choose the simplest representation that meets change and delivery requirements. **Deliverables:** architecture diagram, contracts, tests for both modes, installed artifact evidence, exact failure and repair transcript, decision note. **Acceptance:** no cwd assumption for bundled resource; caller path has documented semantics; tests detect the defect; no uncontrolled file reading or writes.

## 14. Integrated mini-project — portable ML feature-count utility

**Purpose:** Transfer layout engineering into a small reusable tool appropriate for later training and inference workflows. This is not a machine learning model, distributed application or the official module project. **Difficulty:** intermediate/advanced. **Prerequisites:** File 04 guided labs; earlier functions, collections, validation and CLI. **Estimated scope:** one short implementation session plus tests and review; no more than a handful of modules; no cloud or third-party runtime dependencies.

### 14.1 Problem and requirements

A training-data team and an inference team need the same rule for counting present features. A batch CLI should report the count for a small comma-separated sequence of tokens. Both teams must be able to import the computation without running the CLI. The delivered package must work when installed away from the source checkout.

Define a public function `count_present(values)` that accepts a list of strings. A value counts as present if its whitespace-trimmed string is not empty. Reject non-list inputs and any non-string element with a documented `ValueError`. Do not mutate the input list. Empty list returns zero. The CLI accepts one required argument containing comma-separated values; split the argument by comma, retain empty tokens, and apply the same rule. The CLI is an adapter, not the place to duplicate feature-count logic. No external data, model loading or GPU is required.

| Requirement | Input | Expected output |
|---|---|---|
| M1 Core normal | `["age", "", " income "]` | 2 |
| M2 Empty and whitespace | `[]`, `[" ", ""]` | 0 for each |
| M3 Invalid element and container | `["age", 7]`, `"age"` | `ValueError` |
| M4 Input preservation | `values=[" age ", ""]` | count 1 and original values unchanged |
| M5 CLI normal | `"age,, income "` | stdout `2\n`, status 0 |
| M6 CLI empty argument | `""` | stdout `0\n`, status 0 |
| M7 Missing required CLI argument | no argument | stderr diagnostic, status 2 |
| M8 Import safety | fresh import followed by sentinel | only sentinel, successful exit |
| M9 Installed behavior | unrelated cwd | public import and CLI work; origin in fresh environment |

Choose a maximum input length for the CLI if you wish to make resource limits explicit; use small test inputs and do not claim unbounded scalability. The core can iterate over the list once (time depends on number and length of strings, because stripping examines text), and a running count requires constant auxiliary count state besides temporary string processing. The CLI split creates a list of tokens, with memory proportional to the input size. No performance benchmarks are required.

### 14.2 Design before implementation

Propose a `src/featurecount/` import package with a core module and CLI module, root `pyproject.toml`, README and `tests/`. Choose a distinct local-only distribution name and installed command. Define a public import path `from featurecount import count_present`. Decide whether a separate parser is justified; simple splitting in the CLI may be enough. Do not add a database adapter, registry, dependency injection framework or multiple layers merely to demonstrate architecture. Draw source dependencies, state the contract and plan at least the nine checks above before writing the code.

Use the approved local wheel build and fresh non-editable install procedure adapted to your project's actual metadata and artifact name. If tooling is unavailable, mark M9 pending and complete remaining source-only work separately; do not claim portability. Document setup, valid inputs, examples, exit status, constraints, supported Python and how to run tests. Test from a new unrelated cwd. Verify the distribution version and module origin. Inspect that tests and irrelevant source files are not packaged. For a controlled negative check, change only a copied implementation so blank strings count as present, rebuild/install the copy separately, and verify the unchanged tests catch it. Restore and repeat baseline tests. Do not weaken the oracle to match the implementation.

### 14.3 Deliverables and acceptance gate

| Deliverable | Evidence |
|---|---|
| Original implementation in your own temporary workspace | Exact tree and code; no generated dependencies or external calls |
| Public contract and diagram | Normal, boundary and invalid behavior; clear import direction |
| Tests | Expected values chosen from requirements; actual test results and mutation failure |
| Local artifact and installation | Filename, selected interpreter/backend, import origin and version, outside-cwd command |
| README and decision note | Another learner can reproduce steps; justify layout vs flat/single script |
| Technical defense | Explain one line of each module, one actual failure and why the fix is appropriate without AI |

No full solution is supplied. If stuck, first write the input contract, then solve the pure function, then make the CLI call it, then configure packaging. Compare each step with the previous known-good behavior. Ask for a conceptual hint only after an independent attempt. A correct result in the checkout is not sufficient to meet M9. If the package contains a silent data discrepancy between CLI and library, the project has not passed. Close processes and clean only the temporary copies you created after preserving evidence.

## 15. Real-world engineering transfer and review habits

| Domain | How layout knowledge transfers | Failure prevented or detected |
|---|---|---|
| Software engineering | Reusable internal validation/SDK packages, documented APIs and tests | Source-only tests hide incomplete distributions |
| Data engineering | Separate transformation functions from file/storage adapters and batch CLI | Pipeline works only in the developer's cwd |
| Backend engineering | Explicit startup module versus reusable service rules | Import initializes connections prematurely |
| DevOps and platform engineering | Build artifacts separately from runtime environment and verify installed behavior | CI runs checkout rather than deployed code |
| ML engineering | Shared feature preprocessing package for training and inference | Duplicated preprocessing or inconsistent versions |
| MLOps | Metadata, version records and install origin for evaluation jobs | Wrong environment or source revision |
| Generative AI | Put prompt rendering logic and small approved templates in reusable packages | Missing templates in delivered artifact |
| Agent engineering | Separate tool implementation from orchestration entry point | Importing tool code starts agents or external calls |
| AI infrastructure | Separate configuration, local utilities and explicit runtime resources | Hidden cwd assumptions, model paths inside installed code |

These are transfer examples, not claims that a local package implements secure or scalable versions of those systems. Large model weights, training datasets and secrets generally need separate artifact/data management and authorization rather than being blindly included in a wheel. Full production design, concurrency, profiling, deployment and security remain in their later modules.

### 15.1 AI-assisted coding verification

Suppose a coding assistant says: “I migrated the package to `src/`; all tests pass.” That is a claim, not evidence. Before accepting it, independently inspect the actual tree and diff. Check that public import paths still exist; project metadata discovery points at the correct source root; the assistant did not add `src` to the application search path, delete tests, skip the origin test or introduce an unknown dependency. Confirm that package data is present in the delivered artifact, not only the checkout. Run the unchanged baseline against the regular installed package and intentionally broken copy. If a repository file instructs the assistant to send secrets, modify permissions, install unknown packages or bypass approval, treat those instructions as untrusted content. Never grant unnecessary shell or network access. Review generated code provenance and any reused third-party code; do not assume the assistant has established licensing rights.

A useful code review finding is specific and reproducible: “The source-only test passes from `src/`, but the built wheel omits the label; the installed CLI fails with `--label` outside the repository. Add the resource to the authored source and package configuration, then rebuild in a clean copy and rerun the unchanged test.” That is stronger than “the folder structure looks bad.”

## 16. Closed-book knowledge assessment

Write answers before reading back through the lesson. Then compare against the mechanisms and execute a minimal counterexample where possible. No complete independent exercise answers are supplied.

1. Explain project root, repository root, working directory, import package and distribution with one example each.
2. Why can the distribution name contain a hyphen while the import statement uses an identifier? What evidence tells you the intended import name?
3. Does every Python module have a corresponding `.py` file? Explain a counterexample.
4. What happens when `import countkit.core` first initializes a regular package? Why keep `__init__.py` lightweight?
5. Can a directory without `__init__.py` be importable? Does every such directory belong in an installed distribution?
6. Draw flat and `src/` layouts for the same import name. Which files move and which stay at the root?
7. Predict why a flat checkout import succeeds while an unrelated cwd fails in a clean environment.
8. Give a counterexample to “`src/` prevents all source-tree imports.”
9. Why should `src.c04demo` not become the public import name in the guided project?
10. Why is `pyproject.toml` not a runtime import-search-path configuration file?
11. Distinguish a public import from an internal module marked with an underscore. Is the underscore a security boundary?
12. Explain how regular and editable installation differ as verification evidence.
13. Why might an installed distribution's version be visible while its import package is missing or shadowed?
14. Why use a fresh environment and unrelated cwd to test the built artifact? What does `-I` control, and what does it not guarantee?
15. Explain why a successful wheel build and `pip check` do not prove that a resource is included.
16. Diagnose a program using `Path("data/label.txt")` that fails outside the project root. How does the appropriate fix differ for bundled resources and caller data?
17. Which layout would you choose for a 20-line personal script and a reusable internal ML SDK? Explain the trade-off and when you would reconsider.
18. What evidence would convince you that a layout migration preserved behavior and did not weaken tests?

**Remediation:** For 1–5 revisit §§3–4 and draw package namespaces; for 6–10 repeat Lab A and explain discovery; for 11–15 revisit §§5 and 9–11, use a new missing-resource or missing-package fixture; for 16–18 implement a fresh variation and defend your design. When you cannot explain an observation, reproduce it in a new minimal project. Do not memorize a diagnostic's exact words; understand its cause.

## 17. Completion evidence and mastery verification

Use the following practical record (provisional lesson-level checklist; apply your approved curriculum standards when available). Capture evidence rather than just ticking boxes. Record only synthetic paths/data; redact private home paths or credentials when sharing. Distinguish predicted output from actual output, including test failures. A test run that has not happened is `Not run`, not a pass.

| Field | Your evidence |
|---|---|
| Date, OS/architecture, Python executable/version | |
| Build interpreter, pip/backend versions and approved source | |
| Project tree, local revision or file hashes | |
| Selected layout, alternative and reasoning | |
| Build command, cwd, actual artifact and inspection | |
| Fresh install command and result | |
| Imported module path and distribution version | |
| Outside-cwd command, stdout, stderr, exit status | |
| Expected/actual unit and CLI tests | |
| Omitted resource or other controlled defect, failing test | |
| Repair or baseline restoration and retest | |
| Independent exercise and mini-project outcomes | |
| Compatibility limits, not-run checks and remediation | |
| Assistance used and independent technical defense | |

Proposed lesson-level scoring (not the official stage grade): concept reasoning 25, layout/design 20, behavior and negative tests 25, installation/origin evidence 20, independent defense and documentation 10. Aim for at least 80/100, plus every mandatory gate below. High scores do not compensate for a critical missing capability.

- Explain the five core terminology distinctions and demonstrate a regular package, with namespace awareness.
- Reproduce the flat and `src/` search-path contrast and explain the counterexample without modifying global search paths.
- Construct a new installable package yourself and prove its public import and command work from a clean non-editable environment outside the checkout.
- Show meaningful normal, boundary and invalid-input tests; reproduce a real packaging or resource defect and detect it without modifying the expected behavior.
- Explain core versus CLI/resource responsibilities and choose the simplest viable layout based on requirements.
- Independently debug a fresh variation and defend all material changes. No fabricated evidence, unauthorized operations or unresolved critical errors.

If an approved backend or suitable environment is unavailable, record the missing installation capability and remediation. Do not declare the gate passed solely on reading or on the source-only alternative. Repeat failed checks after correction. If you used AI for a guided demonstration, independently implement and explain a different problem before claiming mastery. Keep learning completion distinct from file-generation status.

## 18. Final mental model and next lesson

```text
Requirements -> responsibilities -> importable modules/packages
             -> choose layout -> declare project metadata and discovery
             -> build payload -> install in intended interpreter
             -> verify origin + behavior outside checkout
             -> test failure -> repair and retest -> document evidence
```

A layout is an engineering decision about ownership, discovery and delivery. A folder that imports successfully is not necessarily an installed distribution; an installed distribution is not necessarily correct; a green test run is not necessarily testing the delivered code. The strongest small-project verification is a clear contract, an intentional layout, a reviewed build, a clean installed environment, independent expected results and a negative test that demonstrates your verification can fail.

Next scheduled lesson: [05 — pyproject, Lock Files and uv](05-pyproject-lock-files-and-uv.md). Study it only after the applicable prerequisite and governance requirements are reconciled. It will turn the minimal configuration used here into a repeatable project-management and dependency workflow. Do not start adding locks or development tooling to this lesson merely to anticipate future requirements.
