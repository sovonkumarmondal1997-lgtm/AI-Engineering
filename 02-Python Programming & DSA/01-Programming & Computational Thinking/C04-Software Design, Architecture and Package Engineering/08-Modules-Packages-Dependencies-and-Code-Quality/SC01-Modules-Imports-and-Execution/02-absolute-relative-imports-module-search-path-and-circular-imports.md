# 02 — Absolute and Relative Imports, Module Search Path, and Circular Imports

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `08-Modules-Packages-Dependencies-and-Code-Quality/`  
**Subcategory:** `SC01-Modules-Imports-and-Execution/`  
**File:** `02-absolute-relative-imports-module-search-path-and-circular-imports.md`  
**Sequence:** Category 02/77 · Module 02/19  
**Teaching baseline:** Python 3.13, using CPython for the command-line experiments  
**Level:** Foundational → intermediate → applied engineering  
**Suggested study time:** 4–5 hours, excluding remediation and the independent mini-project.

## 1. Purpose and learning objectives

In [File 01](01-imports-modules-and-main.md), you learned how Python imports a module, binds names, executes module-level code and normally reuses an initialized module. A single reusable file is an excellent starting point. A larger application introduces a different set of problems: Which package does a name refer to? Why does an import work from one directory but fail from another? Why can a module that exists on disk be reported as partially initialized? Why do two modules that work separately fail when they import each other?

This lesson teaches you to reason about those failures rather than experiment with random import statements until something happens to work. It connects Python functions, namespaces and filesystem paths to maintainable package boundaries. In AI engineering, the same reasoning helps separate preprocessing rules, model interfaces, provider-specific adapters, training code and inference applications without creating fragile initialization dependencies.

By the end, you should be able to independently:

- Read and write absolute and explicit relative imports in ordinary Python packages.
- Explain package context, module discovery, `sys.path`, `PYTHONPATH`, `sys.modules`, package initialization and the role of a module specification.
- Trace the first import of a package submodule, including what happens if initialization fails.
- Distinguish a missing module, a missing name, shadowing, an incorrect execution context and a circular dependency.
- Draw a source-code dependency graph and identify direct and indirect cycles.
- Reproduce a circular-import failure, repair the dependency structure and verify the repair in both import orders.
- Explain why changing `sys.path`, deleting cache entries or delaying an import is not a universal architectural fix.
- Organize reusable modules so that later package installation, testing and independent execution become easier.
- Defend a small refactor and its tests without AI assistance.

## 2. Prerequisites, learning progression and boundaries

| Required knowledge | Readiness check | Remediation |
|---|---|---|
| File 01: modules, namespace, import and `__main__` | Explain why `import mathutils` and `from mathutils import add` bind different names. | Re-run the calculator example and its fresh-interpreter import check. |
| C01 Module 04: functions, scope and return values | Explain when the body of `def calculate(): ...` runs. | Revisit function definitions, globals and pure functions. |
| C02 Module 07: paths and terminal | Identify a current working directory, a file's parent directory and an absolute filesystem path. | Revisit `pathlib` and terminal navigation. |
| C02 Module 06: exceptions | Locate the first relevant failing import in a traceback. | Revisit exception hierarchy, tracebacks and useful error messages. |
| Computer Fundamentals: processes and environment variables | Explain why launching Python twice creates two independent interpreter sessions. | Revisit processes, shells and environment variables. |

No advanced OOP, protocols, external packages, type checker or build backend is required. If any prerequisite is missing, practice it before the dependent exercise. First predict the small examples, then execute and compare; investigate the failure fixtures; perform the guided refactor; complete independent exercises and the mini-project; finally take the closed-book assessment. Record evidence as you go and repeat a fresh variation after one or two days.

**Ownership:** This file covers practical package import resolution and dependency cycles. [File 03](03-script-vs-module-execution-and-main-guard.md) expands direct-file execution versus `python -m`, execution metadata and entry-point design. [File 04](../SC02-Project-Layout-Environments-and-Dependency-Management/04-project-layout-and-package-structure.md) owns project layouts and installation structure; File 08 covers environment installation workflows. Module 09 owns comprehensive testing; Module 16 owns architectural boundaries, dependency inversion, injection and public APIs; Module 22 owns namespace packaging and installed entry points; C07 owns custom import hooks, deeper runtime and implementation details. We introduce the minimum needed here without requiring those later topics.

## 3. The vocabulary and mental model

| Term | Meaning | Example |
|---|---|---|
| Import name | Name used to locate an importable module or package. | `demo.core` |
| Qualified module name | Dotted name identifying a module within its import hierarchy. | `demo.reports.summary` |
| Top-level package | Package at the root of that hierarchy. | `demo` |
| Regular package | A package normally represented by a directory containing `__init__.py`. | `demo/__init__.py` |
| Namespace package | A package that can combine portions from multiple locations without a conventional `__init__.py`. | Awareness only; Module 22 covers its design. |
| Package context | Information identifying the containing package for a module, needed to resolve leading dots. | `demo.reports` for `demo.reports.summary` |
| Search path | An ordered collection of locations used in path-based module discovery. | `sys.path` for top-level lookup |
| Finder | Import-system component that looks for a matching module specification. | Built-in, frozen and path-based finders |
| Loader | Component responsible for loading a module, including execution as applicable. | Source loader for ordinary `.py` files |
| Module specification | Metadata describing a module's import identity and loading arrangement. | `module.__spec__` |
| Module cache | Mapping from module names to loaded or currently initializing module objects. | `sys.modules` |
| Dependency edge | A directed relationship from importing code to the code it imports. | `cli -> core` |
| Circular dependency | A path of dependencies that returns to its starting module. | `cli -> core -> cli` |
| Partially initialized module | Module object registered but not yet finished executing its initialization. | `demo.cli` before its `DEFAULT_LIMIT` assignment |
| Shadowing | A different module with the same name is selected instead of the intended one. | Local `json.py` selected instead of the standard-library `json` |

Keep three independent questions in mind:

1. **Name:** Which module does the import statement request?
2. **Discovery and execution:** Where does Python find it, and what initialization has happened?
3. **Architecture:** Should the requesting module depend on the target at all?

A change to the first two may make a broken program start, while leaving the third unresolved. In a maintained codebase, fix the actual cause.

## 4. Absolute and explicit relative imports

### 4.1 Absolute imports

An absolute import uses a name starting at the top-level import namespace, not a physical root directory on your disk. `from demo.core import count` requests the object `count` from the module `demo.core`. An absolute import can name a standard-library module, an installed package or your own package. It does not mean that the package has been installed; local source may be discoverable as well.

```python
import demo.core
```

In this form the local name `demo` is bound; use `demo.core.count(...)`. `import demo.core as core` binds `core` to the imported submodule. `from demo.core import count` binds the function name `count` in the current namespace. These are different forms of binding, not different ways to copy the source code.

### 4.2 Explicit relative imports

Relative imports refer to the current module's containing package. Leading dots are meaningful only with the `from ... import ...` syntax. A single leading dot refers to the current package; each additional leading dot goes up one more package level. They do not refer to the shell's working directory, and the module name is not a filesystem path.

Suppose the current module is `demo.reports.summary`:

| Statement | Target |
|---|---|
| `from .formatting import label` | `demo.reports.formatting.label` |
| `from ..core import count` | `demo.core.count` |
| `from demo.core import count` | `demo.core.count` (absolute) |
| `from ...core import count` | `ImportError`: beyond this package hierarchy |
| `import .formatting` | Invalid syntax |

The dot count depends on package nesting, not on how many times you type `cd`. A bare `import core` is an absolute import of the top-level name `core`; it does not automatically mean the sibling `demo.core`. This is a common source of accidental success when running package files directly.

### 4.3 Choosing between them

| Approach | Strength | Limitation | Appropriate use |
|---|---|---|---|
| `from demo.core import count` | Explicit full package name, easier to locate from unfamiliar code. | Renaming the package requires changing references. | Cross-package references or when clarity benefits from full names. |
| `from .core import count` | Makes a nearby internal relationship evident; can survive a package rename. | Requires valid package context; deep dot chains reduce readability. | Close sibling modules within one package. |
| `import demo.core as core` | Preserves module qualification at call sites. | Longer calls or aliases to understand. | Multiple similar functions; diagnostic clarity. |
| `from demo.core import count` | Concise when the name is distinctive. | Collisions and less obvious origin at call sites. | A small, clear API. |

Both absolute and explicit relative imports are legitimate Python. Follow the repository's convention unless there is a concrete reason to change it. Neither form prevents a cycle: `demo.cli -> demo.core -> demo.cli` remains a cycle regardless of whether each arrow is written with dots or full names. Prefer simple module names, shallow organization and a consistent direction of dependencies.

## 5. Guided lab A — one package, multiple import styles

### 5.1 Common lab environment and safety (all activities)

Use a new, authorized, writable practice folder for each lab, outside real repositories, system installation paths and confidential data. The trees below are **temporary learner-created fixtures**, not additions to the curriculum repository. Save the files in your editor as UTF-8. Work with synthetic data only. No network calls, administrator privileges, package installation, credentials or external services are needed. Avoid existing folders with the same names.

```bash
python --version
python -c "import sys; print(sys.executable)"
```

Use Python 3.13. On Windows, `py -3.13` is an alternative if `python` selects the wrong installation; on Linux/macOS, use `python3.13` or the verified interpreter. Substitute consistently. `-E` in most example commands ignores `PYTHON*` environment variables for that interpreter invocation; it is not a sandbox and does not remove all environment-specific path additions. Use a normal trusted interpreter without unusual startup hooks. If your environment differs, record it and diagnose rather than changing global settings. Paths and some diagnostic wording vary across platforms.

All commands run from the lab root unless explicitly stated. Commands marked as failure demonstrations are intended to fail. Expected outputs are predictions for you to compare with observed outputs. Do not report them as actual until you run them. Use fresh processes when instructed; re-running in one REPL may hide initialization failures behind cached modules. Keep each fixture below 1 MiB, with no unbounded loops or large data. Stop unexpected long runs; the included verifier has a five-second timeout per subprocess. Close processes and remove only your own temporary workspace after retaining evidence, using a file manager or editor. No recursive deletion commands are needed.

### 5.2 Build the package

**Difficulty:** Beginner. **Goal:** Reuse the same function through absolute and relative import styles. **Contract:** `count(items)` takes a list and returns its length; it does not mutate it or print. Other input types are outside this small example's contract. `main()` displays the count of three synthetic records. No configuration or third-party dependencies.

```text
lab_a/
├── demo/
│   ├── __init__.py
│   ├── core.py
│   ├── cli.py
│   └── reports/
│       ├── __init__.py
│       ├── formatting.py
│       └── summary.py
└── run_demo.py
```

`demo/__init__.py` and `demo/reports/__init__.py` are both empty. Their presence makes these regular packages. Keep them minimal for now.

**`demo/core.py`**

```python
# file: demo/core.py
def count(items):
    return len(items)
```

**`demo/cli.py`**

```python
# file: demo/cli.py
from .core import count


def main():
    print(count(["a", "b", "c"]))


if __name__ == "__main__":
    main()
```

**`demo/reports/formatting.py`**

```python
# file: demo/reports/formatting.py
def label(number):
    return f"records={number}"
```

**`demo/reports/summary.py`**

```python
# file: demo/reports/summary.py
from .formatting import label
from ..core import count


def summary(items):
    return label(count(items))
```

**`run_demo.py`**

```python
# file: run_demo.py
from demo.cli import main
from demo.reports.summary import summary


if __name__ == "__main__":
    main()
    print(summary([]))
```

Predict the result, then run:

```bash
python -E run_demo.py
python -E -m demo.cli
python -E -c "import demo.cli; print(demo.cli.count(['a', 'b']))"
```

Expected output, in command order (blank lines separate the commands here):

```text
3
records=0

3

2
```

The `-m` option takes a module name, not a `.py` filename. It lets Python locate the module with package context. We use it here only to exercise the package; the execution-context comparison is developed in File 03.

### 5.3 Walk through the dependencies

```text
run_demo
  | absolute imports
  +-----------------> demo.cli ---------> demo.core
  |                       relative            ^
  +-----------------> demo.reports.summary --+
                               |
                               +-------------> demo.reports.formatting
```

`demo.core` does not import its callers. `demo.cli` asks Python to resolve `.core` inside `demo`; `demo.reports.summary` asks for `formatting` in `demo.reports` and `core` in `demo`. The shared `count` function is imported by two modules but its module normally initializes only once in that interpreter.

Change **only** the first line of `demo/cli.py` containing the import to `from demo.core import count`. Run the same commands. The result should be unchanged. Restore the relative version after recording the comparison. Then change the `..core` import in `summary.py` to `.core`; predict which missing module Python requests, run `run_demo.py`, and restore the correct two dots. The expected diagnostic category is `ModuleNotFoundError`, referring to `demo.reports.core` in this fixture. This negative case isolates the package-relative resolution rule.

| Verification case | Expected |
|---|---|
| `count(["a", "b"])` | `2`, no mutation |
| `count([])` | `0` |
| Absolute and relative forms of the same import | Same function behavior |
| `import demo.cli` without `main()` | No stdout or stderr from the fixture |
| Incorrect `.core` in `summary.py` | Nonzero exit; missing `demo.reports.core` |
| Restore `..core` | Both original outputs restored |

**Evidence and acceptance:** Save your predicted output, actual commands and outputs, the diagram, the incorrect import diagnostic and restored result. Explain why the import is relative to the package, not the current directory. Independently add a `demo/reports/empty.py` module with a function that uses `count([])` from the parent package. The function must return zero without printing. Hint: first write the fully qualified target name, then count the required dots. No complete independent solution is supplied.

## 6. How Python resolves and initializes an import

### 6.1 Ordinary import lifecycle

Imagine a fresh interpreter executing `from demo.core import count`. The conceptual flow below describes ordinary import behavior with the standard machinery, not a complete specification of all possible hooks or customized module objects.

```text
import statement
    |
    v
resolve requested import name (and needed parent packages)
    |
    v
sys.modules has the name?
    | yes                         | no
    v                             v
reuse cached module           consult finders for a specification
(if entry is a module)             |
                                  v
                           no spec? -> ModuleNotFoundError
                                  |
                                  v
                           loader creates/obtains module object
                                  |
                                  v
                           register module in sys.modules
                                  |
                                  v
                           execute initialization as appropriate
                                  |
                    success       |       failure
                       v          |          v
                  return module   |   remove failing module's
                       |          |   cache entry; propagate error
                       v
               bind requested names
```

The diagram omits unusual cache entries and concurrent loading details; in particular, a name explicitly mapped to `None` in `sys.modules` causes a `ModuleNotFoundError` instead of returning a module. Do not create or delete such entries as a debugging strategy.

For a qualified submodule, Python ensures the parent packages are available before locating the child. A regular package executes its `__init__.py` when first loaded under its import name. A package's initializer is not merely a marker; it is code. After successful loading, the child module is also exposed as an attribute on its parent package. A package can import additional modules itself; those operations are nested inside the initialization flow.

For a usual source module, initialization executes top-level statements: imports, assignments, function definitions, class definitions and any top-level calls. Defining a function does not execute its body at that moment, although defaults and other definition-time expressions may be evaluated. The interpreter registers the module object before running its body; otherwise a module importing itself indirectly could cause repeated loading. Early registration is also why another module can observe a partially initialized object.

If a module fails during normal loading, the failing entry is removed from `sys.modules`. Modules that completed loading as side effects of the attempt are not automatically rolled back. Imports are not a database transaction. Do not assume that catching an error leaves the process in the same state as before the attempt. A fresh interpreter provides a cleaner retest.

### 6.2 Finders, loaders and search paths

The import mechanism is extensible. After checking the module cache, standard Python consults a list of meta-path finders (`sys.meta_path`). Some handle built-in or frozen modules. The normal path-based finder searches locations for file modules, packages, extension modules and other supported resources. For top-level names it uses `sys.path`; for submodules it uses the containing package's `__path__`. Other import mechanisms need not search those filesystem locations.

A finder identifies a module and provides a specification; a loader carries out the loading operation. For normal source files the loader may use valid cached bytecode instead of compiling the text again; executing module code and caching the resulting module object are separate concepts. You do not need to implement finders, loaders or import hooks to diagnose an ordinary Python project. We will inspect their metadata but not modify them.

### 6.3 Read-only inspection of the package

From Lab A, run:

```bash
python -E -c "import demo.core; print(demo.core.__name__); print(demo.core.__package__); print(demo.core.__spec__.name); print(demo.core.__spec__.origin)"
python -E -c "import demo; print(list(demo.__path__)); print(demo.__spec__.submodule_search_locations)"
python -E -c "import demo.core; print(demo.core.__spec__.parent)"
python -E -c "import sys; import demo.core; print('demo' in sys.modules, 'demo.core' in sys.modules); print(sys.modules['demo.core'] is demo.core)"
```

Expected first four lines: `demo.core`, `demo`, `demo.core`, and the actual location of your `demo/core.py`. The second command prints your package's search locations (representations and path separators vary). The third prints `demo`. The fourth prints `True True` followed by `True`.

| Attribute | Useful question | Caution |
|---|---|---|
| `__name__` | Under what name is this module executing? | Can be `__main__` for top-level execution. |
| `__package__` | What package context is exposed for this module? | In Python 3.13, use `__spec__.parent` as the preferred metadata reference for normally imported modules; reliance on `__package__` as a fallback is deprecated. |
| `__spec__.name` | What is the module's qualified import name according to its specification? | Some execution contexts have no specification. |
| `__spec__.origin` | Where does the loader say the module originates? | May be `None` or a non-path description such as `built-in`. |
| `__file__` | Is there a source or binary location associated with the module? | Optional; not every module corresponds to a file. |
| `__path__` | Where are submodules searched for this package? | A package attribute, not present on ordinary non-package modules. |

Never assume that `__file__` or `__spec__` is present for every module or that origin metadata establishes code trust. These are useful diagnostic observations in a trusted environment, not proof that code is safe.

## 7. Package initialization and the module cache

### 7.1 Guided lab B — initialization order and identity

**Difficulty:** Intermediate. **Goal:** Observe the difference between initializing a regular package, initializing a child, and reusing a cached module. **Contract:** The fixture deliberately prints a diagnostic at initialization so the event is visible; ordinary production library code should not print merely because it is imported. All other shared setup and cleanup rules in Section 5 apply.

```text
lab_b/
└── init_demo/
    ├── __init__.py
    └── child.py
```

**`init_demo/__init__.py`**

```python
# file: init_demo/__init__.py
print("initialize package")
```

**`init_demo/child.py`**

```python
# file: init_demo/child.py
print("initialize child")
VALUE = 7
```

```bash
python -E -c "import sys; import init_demo; print('child loaded:', 'init_demo.child' in sys.modules); import init_demo.child as first; import init_demo.child as second; print(first is second, init_demo.child is first, first.VALUE)"
```

Expected output:

```text
initialize package
child loaded: False
initialize child
True True 7
```

Predict before running. The first import initializes the parent only because this parent has no child import. Importing the child initializes it and attaches it to the parent. The second child import binds a reference to the same cached object. Re-run the command: each new interpreter should print the initialization messages again. A package's existence does not imply all submodules are automatically loaded.

For a controlled variation, add `from . import child` after the print in `__init__.py`, rerun the command and explain why `child loaded:` changes. Restore the original file afterward. Expected order: package initialization, child initialization, `child loaded: True`, then the identity/value line. Avoid eager package-level re-exports when they introduce unnecessary imports, expensive setup or cycles; export public objects intentionally after considering their costs. Deep API design belongs to Module 16.

### 7.2 Guided lab C — failure is not a complete rollback

**Difficulty:** Intermediate. **Goal:** Verify that successful side-effect imports can survive a failed import. Create another fresh folder, `lab_c/`, with the following two files. No external input, no filesystem writes in module bodies and no actual failing service are involved.

**`helper_init.py`**

```python
# file: helper_init.py
VALUE = 42
```

**`fail_init.py`**

```python
# file: fail_init.py
import helper_init

raise RuntimeError("controlled initialization failure")
```

Run from the folder:

```python
# file: inspect_failure.py
import sys

try:
    import fail_init
except RuntimeError as error:
    print(type(error).__name__, str(error))

print("failed cached:", "fail_init" in sys.modules)
print("helper cached:", "helper_init" in sys.modules)
```

Save this block as `inspect_failure.py` and run `python -E inspect_failure.py`.

Expected output:

```text
RuntimeError controlled initialization failure
failed cached: False
helper cached: True
```

The caught exception intentionally lets the observation program continue; it is not evidence that the import succeeded. Do not catch broad exceptions just to hide a broken dependency. Remove the deliberate `raise` in `fail_init.py` and rerun in a fresh process. The expected cache observations are now `True` for both names and no error line. Restore the deliberate failure if you want to retain the fixture.

### 7.3 Cache rules that matter in engineering

- `sys.modules` tracks loaded and in-progress imports by qualified name in an interpreter. Two names can refer to different module objects even if their source comes from the same file. Normal imports under one stable name reuse the cached object; they are not a distributed singleton mechanism.
- A `.pyc` file in `__pycache__` is cached compiled code, not the in-memory module. Restarting a Python process clears that interpreter's module cache; it may still reuse valid bytecode on disk.
- Editing a source file does not normally refresh an already imported module in a running process. Restart during this lab; avoid mutating `sys.modules` or attempting ad hoc reloads, which can leave old references and duplicate state.
- Repeated imports normally avoid rerunning initialization, but that does not make every import free. Initializing code may read resources, initialize native libraries or import many dependencies. Avoid import-time model loading, credential access, network I/O and command-line parsing. Do those deliberately at application startup.

**Evidence:** Record both Lab B runs and the variation, and both states of Lab C. Explain the difference between cache identity, bytecode caching, module initialization and exception handling. No fixed import-latency or memory claim is required: cost depends on search locations, loader and code executed. A cold import may execute an entire dependency chain; a cached import ordinarily avoids that work but still performs lookup/binding. Measure performance only under a defined workload in later performance lessons.

## 8. `sys.path`, working directories and `PYTHONPATH`

### 8.1 Where Python looks

`sys.path` is a list of search locations initialized during interpreter startup. For ordinary CPython invocation, the first location is generally the directory containing the input script, or a representation of the current directory for interactive and `-c` execution; `-m` normally uses the current directory at startup. This behavior can be changed by flags and environment settings. Additional locations may come from the standard library, extension directories, `PYTHONPATH`, the active environment's site-packages and site configuration. Exact contents depend on installation and startup mode.

```text
Top-level import: demo
    -> cache / finders
    -> path-based finder (if reached)
    -> ordered entries in sys.path
    -> selected module/package specification

Submodule import: demo.core
    -> parent demo already imported or loaded first
    -> cache / finders
    -> path-based finder (if reached)
    -> locations in demo.__path__
```

Do not treat this as a universal search order for every import. Built-in/frozen and custom mechanisms can find names without using `sys.path`. Namespace packages also complicate a simplistic "first matching directory always wins" rule. For a normal path-based source module, order often decides between competing candidates. A cached module can bypass that search on a repeated import.

`os.getcwd()` (or `Path.cwd()`) tells you the working directory. It is not necessarily the script directory. `Path(__file__).resolve().parent` tells you the parent of a normal source file. Confusing those two is especially common in IDEs, notebooks, CLI entry points and scheduled jobs. A notebook's current directory and kernel interpreter may differ from the terminal you just used.

### 8.2 Guided lab D — observe script and command lookup

**Difficulty:** Intermediate. **Goal:** Compare working directory, script location and path-based lookup without modifying global settings. Create `lab_d/` and an empty subdirectory `empty/` inside it. Create only these files at the lab root:

```text
lab_d/
├── path_probe.py
├── local_rules_c04.py
├── probe_env.py
└── empty/                (intentionally empty)
```

**`local_rules_c04.py`**

```python
# file: local_rules_c04.py
MARKER = "local rules"
```

**`path_probe.py`**

```python
# file: path_probe.py
import sys
from pathlib import Path

print("cwd:", Path.cwd())
print("script directory:", Path(__file__).resolve().parent)
print("path[0]:", repr(sys.path[0]))
import local_rules_c04

print("module:", local_rules_c04.MARKER)
```

Run from the lab root, then from the empty directory:

```bash
python -E path_probe.py
cd empty
python -E ../path_probe.py
python -E -c "import local_rules_c04; print(local_rules_c04.MARKER)"
cd ..
```

Expected: the two script runs both print `module: local rules`; the second shows different `cwd` and script directory. The `-c` command in `empty/` should fail with `ModuleNotFoundError` because there is no installed `local_rules_c04` and the root is not on its normal search path. A differing environment may expose another copy. Record `__spec__.origin` if that happens; do not delete or overwrite it.

Inspect the path entries from the lab root:

```bash
python -E -c "import sys; print(repr(sys.path[0])); print(*sys.path, sep='\n')"
```

In an ordinary `-c` invocation, the first entry is typically the empty string, which the path-based mechanism interprets as the current directory. Do not assume that every entry corresponds to an existing directory. Path lists can contain archives or other supported locations, and exact formatting varies. Avoid sharing personal paths without redaction.

### 8.3 `PYTHONPATH`: scope matters

`PYTHONPATH` is a process environment variable used to add import search locations when Python starts. Multiple entries are separated with the platform's path separator (`:` on typical POSIX systems, `;` on Windows). It is not a package manager, dependency resolver, lockfile, installation record or isolation mechanism. A globally exported value can unintentionally affect unrelated projects and interpreters. Prefer a proper installation and a documented environment rather than relying on an inherited global setting.

We will use a subprocess-local environment only, not set `PYTHONPATH` globally. Create the following **`probe_env.py`** in Lab D. `subprocess.run` launches a bounded new Python process; `env` passes a chosen environment to that child, `cwd` sets its working directory, and `capture_output=True` captures both streams. `text=True` returns strings. The list of command arguments avoids invoking a shell. This script is scaffolded; full subprocess engineering is in C02 Module 14.

```python
# file: probe_env.py
import os
import subprocess
import sys
from pathlib import Path

root = Path(__file__).resolve().parent
child_dir = root / "empty"
command = "import local_rules_c04; print(local_rules_c04.MARKER)"
base_env = os.environ.copy()
for key in list(base_env):
    if key.upper().startswith("PYTHON"):
        base_env.pop(key)

added_env = base_env.copy()
added_env["PYTHONPATH"] = str(root)

for label, flags, env in [
    ("without path", [], base_env),
    ("with child-only path", [], added_env),
    ("ignore Python environment", ["-E"], added_env),
]:
    result = subprocess.run(
        [sys.executable, *flags, "-c", command],
        cwd=child_dir,
        env=env,
        capture_output=True,
        text=True,
        timeout=5,
    )
    print(label, "exit:", result.returncode)
    if result.stdout:
        print(result.stdout.strip())
    if result.stderr:
        print(result.stderr.strip().splitlines()[-1])
```

```bash
python -E probe_env.py
```

Expected in a clean environment:

```text
without path exit: 1
ModuleNotFoundError: No module named 'local_rules_c04'
with child-only path exit: 0
local rules
ignore Python environment exit: 1
ModuleNotFoundError: No module named 'local_rules_c04'
```

The first and third cases should be nonzero; exact exit number and diagnostic presentation are implementation-dependent. The second should be zero. `-E` ignores the Python-specific environment settings for the interpreter; it does not remove them from the operating-system environment or disable all path customization. No parent environment variable has been changed by this code. Environment variables are inherited by default, so explicitly setting a child environment gives a controlled comparison. Do not print `os.environ` or include confidential values in evidence.

**Acceptance:** Record the first path location and both directories from the two script invocations, the failed `-c` lookup and the three child runs. Explain why environment-specific discovery is different from having an installed, declared dependency. Independently predict what happens if you remove the `PYTHONPATH` assignment; then verify and restore the code. This lab's expected missing-module case presumes the unique local fixture name is not installed elsewhere.

## 9. Discovery failures, name collisions and safe diagnosis

### 9.1 A systematic debugging workflow

```text
Read the whole traceback and identify the innermost failing import
  -> confirm interpreter and working directory
  -> check requested qualified name and package context
  -> inspect expected package tree and initialization order
  -> compare actual module origin and relevant search locations
  -> check whether a cache entry or wrong module is involved
  -> draw dependency arrows if initialization fails
  -> fix the smallest structural cause
  -> rerun success and failure tests in fresh interpreters
```

`ModuleNotFoundError` is a subclass of `ImportError`. A missing module error may refer to a dependency imported by your target, rather than the target itself. `ImportError: cannot import name ...` may mean the module exists but the requested name is absent, or that the module is still initializing. `AttributeError` may mean that a selected module lacks an expected attribute. A syntax or runtime exception from a module body can propagate even when the module was discovered correctly. Always read the full traceback; exception class alone does not establish the root cause.

| Symptom | Plausible cause | Evidence to inspect | Appropriate corrective action |
|---|---|---|---|
| `No module named 'demo'` | Root package unavailable to interpreter | Interpreter, working dir, package tree, `sys.path` | Correct invocation or properly install project in selected environment. |
| Missing `demo.reports.core` | Wrong relative level | Import statement, containing package, actual tree | Correct dots or use full absolute name. |
| `attempted relative import with no known parent package` | File executed without a containing package context | Execution method, `__spec__`, module name | Run the documented package/module entry route; File 03 explains. |
| `attempted relative import beyond top-level package` | Too many leading dots | Qualified module name | Reduce dots or use a full absolute name. |
| `cannot import name ...` | Missing symbol or incomplete initialization | Traceback, source definition, dependency graph | Correct name/API or remove circular dependency. |
| `partially initialized module` | Re-entrant initialization, often a cycle or shadowing | Cycle in traceback, module origin | Break cycle or rename conflicting module. |
| Works only from repository root | Discovery relies on accidental current directory | Compare invocation and module origins | Adopt deliberate layout and install workflow. |
| Works in REPL but not new process | Warm cache, previous changes or altered paths | Fresh interpreter result and cache identity | Reproduce cleanly; fix original initialization cause. |
| Third-party import fails | Wrong interpreter, distribution absent, incompatible or missing transitive dependency | `sys.executable`, error name, declared environment | Verify trusted package metadata and environment; do not guess installation names. |

### 9.2 Guided lab E — a shadowed standard-library module

**Difficulty:** Intermediate. **Goal:** Reproduce a wrong-module selection safely and correct it. Create a disposable `lab_e/` containing **only your own** `json.py` file (not the actual standard library). Do not create it in your home directory, a real repository or installed packages.

```python
# file: json.py
ORIGIN_MARKER = "training fixture, not the standard library"
```

```bash
python -E -c "import json; print(json.__spec__.origin); print(json.ORIGIN_MARKER)"
python -E -c "import json; print(json.dumps({'n': 1}))"
```

In a normal clean CPython process, path-based lookup selects the local `json.py`. The first command should show its location and marker. The second should fail with `AttributeError` because that fixture lacks `dumps`. This does not mean the genuine `json` module lacks the method. If a startup hook has already loaded the standard library module, this exact shadowing may not reproduce; inspect actual origin and use a clean authorized interpreter instead of forcing cache changes.

Rename only your fixture from `json.py` to `json_training_fixture.py` using your editor/file manager. Start a fresh interpreter:

```bash
python -E -c "import json; print(json.__spec__.origin); print(json.dumps({'n': 1}))"
```

Expected origin now points to the real standard-library module and the final line is `{"n": 1}`. Normal cached bytecode in the disposable `__pycache__` directory is not evidence that the renamed source still wins. Retain the diagnostic, then clean up your own workspace.

**Additional reasoning:** A local `typing.py`, `logging.py`, `requests.py` or same-name package can cause similar issues. Choosing an absolute import does not bypass shadowing of a top-level name. Do not rename the actual standard library, clear global caches, install a random package from the internet or modify paths merely to force a preferred result. Importing code can execute it; inspect source and provenance before importing unfamiliar local repositories. Do not use diagnostics on untrusted code as a security check.

### 9.3 Optional read-only verbosity

For a small trusted fixture, `python -E -v -c "import demo.core"` (from Lab A) emits import diagnostics, usually to stderr. `-v` is useful when the origin or sequence remains unclear; it can be noisy and include private paths. Prefer the short targeted commands above, and do not mistake verbose output for proof of which business rule ran. Stop if unexpected output is large. `python -E -c "import sys; print(sys.executable); print(*sys.path, sep='\n')"` helps compare environments but must be interpreted with package context. If a diagnostic requires importing suspect code, inspect the file first; even discovery APIs can import parent packages in some cases.

## 10. Circular imports from first principles

### 10.1 Dependency graphs

A dependency graph has a vertex for each module and a directed edge `A -> B` when A imports B. A directed cycle exists when following edges can return to the original vertex. The simplest cycle has two modules; larger cycles may run through package initializers, configuration modules, public re-export modules or adapter implementations. A graph helps you reason about architecture without running the application.

```text
Acyclic:                          Cyclic:
  cli --> core --> rules          cli --> core
           |                       ^       |
           v                       |       v
         config                    +--- config
```

A cyclic graph does **not** guarantee an import exception. The failure depends on which initialization statements run and when an attribute is accessed. Even a cycle that happens to work can be fragile, order-dependent and harder to test. A stable, one-directional import graph is a useful design goal, not a requirement that no mutually collaborating functions can exist. Runtime call direction and source import direction are different. Later modules teach formal design principles and graph algorithms.

### 10.2 Guided lab F — reproduce the roadmap's `cli -> core -> cli` failure

**Difficulty:** Intermediate. **Scenario:** A CLI displays a count capped at a shared default limit. The reusable core must accept a list and an optional nonnegative integer limit and return `min(len(items), limit)`. The teaching policy deliberately rejects `bool`, strings, floats and negative integers as limits. The list contract is an assumption for this lab; runtime validation of arbitrary item containers is not required. The CLI is responsible for displaying a fixed synthetic sample. Neither module should execute application startup on ordinary import.

The first implementation is intentionally broken, even though both modules are ordinary valid Python files. Create a new `lab_f/` (do not edit Lab A) with:

```text
lab_f/
└── demo/
    ├── __init__.py    (empty)
    ├── cli.py
    └── core.py
```

**Broken `demo/cli.py`**

```python
# file: demo/cli.py
from .core import count

DEFAULT_LIMIT = 3


def main():
    print(f"limit={DEFAULT_LIMIT} count={count(['a', 'b', 'c', 'd'])}")


if __name__ == "__main__":
    main()
```

**Broken `demo/core.py`**

```python
# file: demo/core.py
from .cli import DEFAULT_LIMIT


def count(items, limit=DEFAULT_LIMIT):
    if type(limit) is not int or limit < 0:
        raise ValueError("limit must be a nonnegative integer")
    return min(len(items), limit)
```

The `type(limit) is int` check is a deliberately strict teaching contract; it rejects `bool` (a subclass of `int`) and integer subclasses. This is not a universal recommendation for numeric API design. `limit=DEFAULT_LIMIT` evaluates the default at function definition time, so the constant must exist when the module executes that definition.

Run these commands separately from `lab_f/` (each starts a fresh interpreter):

```bash
python -E -c "import demo.cli"
python -E -c "import demo.core"
```

Expected: both exit nonzero. The first normally reports that `DEFAULT_LIMIT` cannot be imported from partially initialized `demo.cli`; the second normally reports `count` cannot be imported from partially initialized `demo.core`. Exact traceback lines, diagnostic wording and paths vary. Capture the whole traceback. Do not run `python -m demo.cli` as the primary cycle diagnosis: executing a module as `__main__` can introduce a separate name and complicate the example; File 03 addresses that distinction.

### 10.3 Dry run: why `import demo.cli` fails

| Step | Executing module | Event | Important state |
|---:|---|---|---|
| 1 | `demo` | Empty initializer completes | `demo` is available. |
| 2 | `demo.cli` | Module object is registered | `demo.cli` exists, `DEFAULT_LIMIT` not assigned. |
| 3 | `demo.cli` | Executes `from .core import count` | Requests `demo.core`. |
| 4 | `demo.core` | Module object registered; body starts | `count` not defined yet. |
| 5 | `demo.core` | Executes `from .cli import DEFAULT_LIMIT` | Requests already-present `demo.cli` object. |
| 6 | `demo.core` | Requested name missing | Import fails; CLI cannot resume. |
| 7 | Both | Exceptions unwind their initialization | Both failing module entries are normally removed; `demo` may remain. |

Nothing about the syntax is incorrect. Both files exist. The exception originates from a dependency that is unavailable at the moment its name is requested. Reversing the initial import order just changes which name is missing. A code reviewer should identify the architectural concern: `core` is reusable logic but knows the CLI's internal constant, while the CLI knows the core.

## 11. Correct the architecture instead of hiding the cycle

### 11.1 Guided refactor — extract a shared contract

**Problem:** Both modules need a default limit; the reusable counting function must not depend on the CLI. **Decision:** Place the shared rule/default and its validation in a small module with no imports of application code. This is a simple shared-policy boundary, not a dependency-injection framework or formal interface library. Preserve the intended output and validation contract; do not weaken tests or duplicate the constant in both callers.

```text
Before:                        After:
 demo.cli --> demo.core         demo.cli --> demo.core
    ^           |                   |            |
    +-----------+                   v            |
                               demo.contracts <--+

                               contracts has no imports of cli/core
```

Modify only the disposable Lab F. Keep `demo/__init__.py` empty. Create **`demo/contracts.py`**:

```python
# file: demo/contracts.py
DEFAULT_LIMIT = 3


def validate_limit(limit):
    if type(limit) is not int or limit < 0:
        raise ValueError("limit must be a nonnegative integer")
```

Replace **`demo/core.py`**:

```python
# file: demo/core.py
from .contracts import DEFAULT_LIMIT, validate_limit


def count(items, limit=DEFAULT_LIMIT):
    validate_limit(limit)
    return min(len(items), limit)
```

Replace **`demo/cli.py`**:

```python
# file: demo/cli.py
from .contracts import DEFAULT_LIMIT
from .core import count


def main():
    print(f"limit={DEFAULT_LIMIT} count={count(['a', 'b', 'c', 'd'])}")


if __name__ == "__main__":
    main()
```

Predict both import orders and the application output, then run:

```bash
python -E -c "import demo.cli; import demo.core"
python -E -c "import demo.core; import demo.cli"
python -E -m demo.cli
python -E -c "from demo.core import count; print(count([], 0), count(['a', 'b'], 5))"
python -E -c "from demo.core import count; count(['a'], -1)"
```

The first two should exit successfully with no output. The third should print `limit=3 count=3`. The fourth should print `0 2`. The last should raise `ValueError` with the message from the contract. A fresh process matters: the first tested import order must not seed the cache for the next one.

### 11.2 Reasoning about alternatives

| Approach | When it is appropriate | Risk or limitation |
|---|---|---|
| Move shared policy to `contracts.py` (chosen here) | Multiple components share an independently meaningful rule. | Extra module; do not turn it into a miscellaneous dumping ground. |
| Keep the default inside `core.py`; CLI imports it from core | The default belongs exclusively to the reusable counting API. | Good simpler alternative here if no separately useful shared policy exists. |
| Make `count(items, limit)` require an explicit limit | Caller should choose policy; eliminates hidden default. | Changes the public calling contract; must update callers intentionally. |
| Merge small, tightly related files | No meaningful independent responsibility or reuse boundary. | A larger file may become harder to maintain if responsibilities diverge. |
| Delay a genuinely optional import until a function is called | Expensive or optional backend is needed only on a certain path. | Failure moves to runtime; a required dependency cycle may remain. |
| Reorder top-level statements | May avoid this specific early name lookup. | Fragile to future changes; cycle remains. Not a structural fix. |
| Modify `sys.path` or use global `PYTHONPATH` | Controlled diagnostics or an explicitly documented special deployment only. | Does not remove graph cycles and can select unintended code. |

For this small sample, moving the constant into `core.py` could be the simplest correct solution. The roadmap specifically asks you to practice extracting a third shared module, so we use `contracts.py` to demonstrate the mechanism. In real engineering, justify the extra boundary rather than copying the layout blindly. Keep the public `count` contract and output stable. Avoid mutable configuration stored globally; default arguments capture the objects evaluated when the function is defined, not a live configuration lookup. If dynamic policy is required, pass it explicitly and test it.

### 11.3 Counterexample — a cycle that imports successfully

Create `lab_g/` with two modules to understand why detecting a cycle is different from predicting a failure. This is an illustrative experiment, not a recommended layout.

```python
# file: cycle_ok_a.py
import cycle_ok_b


def value():
    return 7


def report():
    return cycle_ok_b.read_value()
```

```python
# file: cycle_ok_b.py
import cycle_ok_a


def read_value():
    return cycle_ok_a.value()
```

```bash
python -E -c "import cycle_ok_a; print(cycle_ok_a.report())"
python -E -c "import cycle_ok_b; print(cycle_ok_b.read_value())"
```

Expected `7` for both. Both modules hold references to the other module, but attribute access occurs only after initialization finishes. Add `print(cycle_ok_a.value())` at the top level of `cycle_ok_b.py` after its function definition. Now the first import order should fail with an attribute error involving the partially initialized module. The second order can behave differently. Restore the original file and verify both commands again. This demonstrates the actual timing dependency rather than the inaccurate rule that all cycles fail immediately.

A function-local import can be useful to defer optional dependencies or break a specific timing constraint. It does not prove the architecture is sound. If two functions call each other forever, fixing their import timing does not fix infinite runtime recursion. That is a separate control-flow issue.

## 12. Verification lab — check the refactor without hiding defects

### 12.1 Test plan and expected results

**Difficulty:** Intermediate to advanced. **Prerequisites:** Labs A and F, exceptions, functions, subprocess scaffold in Lab D. **Goal:** Verify successful imports, order independence, import safety, count behavior and the error contract. Use a standalone standard-library verification script; a full testing framework is not required until Module 09. Keep the assertions and expected values independent of the implementation. Tests must fail when the behavior is wrong.

| ID | Case | Expected result |
|---|---|---|
| T1 | CLI first, then core | Exit 0; both streams empty |
| T2 | Core first, then CLI | Exit 0; both streams empty |
| T3 | Execute `demo.cli` using `-m` | Exit 0; exact expected application output |
| T4 | Default count of four elements | `3` |
| T5 | Empty list; zero limit; limit exceeds length; input unchanged | `0`, `0`, `2`, `True` |
| T6 | Invalid limits -1, `True`, `2.5`, `'2'` | Four `ValueError` outcomes with the documented message |
| T7 | Reintroduce a dependency from `core` to the CLI before `count` is defined | Import-order verification rejects the cycle |
| T8 | Add unintended output during module initialization | Import-safety verification rejects the change |
| T9 | Restore original refactor | Entire normal suite passes again |

The default fixture does not validate arbitrary objects for `items`, so do not claim otherwise. The test script is a check of these contracts, not a proof that all inputs, import mechanisms or platforms are correct.

### 12.2 Implement the verifier

Save **`verify_imports.py`** in the Lab F root, next to `demo/`. Use exactly this initial test set before attempting mutations or improvements. It checks the child's exit code, stdout and stderr independently. `-E` reduces unexpected `PYTHONPATH` interference but does not provide security isolation. `sys.executable` is the currently selected Python interpreter. Each check is a separate process; timeout and unexpected exceptions propagate rather than being suppressed. The output comparisons normalize platform newlines via text mode.

```python
# file: verify_imports.py
import subprocess
import sys
from pathlib import Path

ROOT = Path(__file__).resolve().parent


def check(label, args, expected_stdout=""):
    result = subprocess.run(
        [sys.executable, "-E", *args],
        cwd=ROOT,
        capture_output=True,
        text=True,
        timeout=5,
    )
    if (
        result.returncode != 0
        or result.stdout != expected_stdout
        or result.stderr != ""
    ):
        raise RuntimeError(
            f"{label}: exit={result.returncode}; "
            f"stdout={result.stdout!r}; stderr={result.stderr!r}"
        )
    print(f"PASS {label}")


def main():
    check("CLI first", ["-c", "import demo.cli; import demo.core"])
    check("core first", ["-c", "import demo.core; import demo.cli"])
    check("CLI execution", ["-m", "demo.cli"], "limit=3 count=3\n")
    check(
        "default limit",
        ["-c", "from demo.core import count; print(count([1, 2, 3, 4]))"],
        "3\n",
    )
    boundaries = (
        "from demo.core import count\n"
        "items = [1, 2]\n"
        "print(count([], 3), count(items, 0), count(items, 5), "
        "items == [1, 2])\n"
    )
    check("boundaries", ["-c", boundaries], "0 0 2 True\n")
    invalid_limits = (
        "from demo.core import count\n"
        "for limit in (-1, True, 2.5, '2'):\n"
        "    try:\n"
        "        count([1], limit)\n"
        "    except ValueError as error:\n"
        "        print(type(error).__name__, str(error))\n"
        "    else:\n"
        "        raise RuntimeError('invalid limit accepted')\n"
    )
    check(
        "invalid limits",
        ["-c", invalid_limits],
        "ValueError limit must be a nonnegative integer\n" * 4,
    )


if __name__ == "__main__":
    main()
```

Run `python -E verify_imports.py`. Expected output:

```text
PASS CLI first
PASS core first
PASS CLI execution
PASS default limit
PASS boundaries
PASS invalid limits
```

### 12.3 Prove the tests detect failures

Use one mutation at a time in your local fixture. Keep the original source in your notes/editor so you can restore it exactly. Do not change `verify_imports.py` during these experiments.

1. Insert `from .cli import DEFAULT_LIMIT` as the first line in `demo/core.py` (before the real contract import). The `core -> cli` edge returns. `python -E verify_imports.py` should reject the mutation. **Predict the failing order:** in the CLI-first case, `cli` binds `DEFAULT_LIMIT` *before* importing core, so the new lookup can succeed. In the core-first case, `cli` requests `count` before core has defined it. The second check should therefore fail. This is why testing both orders matters. Record the actual failing check, not your original guess. Remove the inserted line and retest.
2. Add `print("unexpected startup")` at the top of `demo/core.py`. The verifier should reject import output even if the import returns exit code 0. Restore the file and rerun.
3. As an independent variation, temporarily alter `count` so it ignores the limit (returns `len(items)`), and predict which check catches it. Restore the correct contract. Never remove the default-limit or boundary test to make a defective implementation pass.

The normal suite must pass again after each restoration. The first mutation is particularly valuable: a cycle can appear to work from one import order and fail from the other. A test that only exercises the application's usual path could miss it. Record a short before/after diff and your explanation. A passing suite is necessary for this exercise but does not establish full production readiness.

**Engineering trade-off:** A structural dependency check that parses source can detect some forbidden imports without executing code. It is harder to handle dynamic imports, conditional branches and aliases comprehensively; simple import-graph reasoning and fresh-process behavior tests are enough here. We defer dedicated static architecture checks to Module 16 and advanced test policy to Module 09. No lint or type checker is required for this lab. No builds or installations are part of these tests.

## 13. Project organization and installation awareness

### 13.1 Why a local script can work while an installed program fails

A package can be importable because you happen to be in the repository root, because a tool added an entry to `sys.path`, or because it was properly installed in the selected interpreter's environment. These are not equivalent states. A codebase that works only in a developer's editor may fail when run by a scheduler, test runner, CI job, inference worker or another engineer.

```text
Accidental discovery               Intentional project workflow
repository root on sys.path       declared project and environment
           |                                  |
           v                                  v
source found in one invocation    installed import package available
                                              |
                                              v
                                  run from unrelated working directory
```

An import package is what code imports; an installable distribution is the unit installed by packaging tools, with metadata and dependencies. Their names need not match. A regular package with `__init__.py` does not automatically constitute an installable project. Proper installation may put modules in site-packages or configure editable discovery, depending on the installation method. A flat layout may be appropriate for a small local script. A `src/` layout commonly requires installation before normal imports from the project work and helps reveal accidental repository-root assumptions. File 04 and File 08 will develop this workflow; do not add a packaging configuration solely to complete this import lesson.

If your package only works with a `sys.path.append(...)` workaround, ask what the real deployment and invocation contract should be. Appending or inserting paths can hide missing setup, select a second checkout, shadow a trusted module, leak environment-specific directory assumptions and make tests pass against the wrong copy of the code. A well-documented temporary path experiment such as Lab D is different from embedding path manipulation in a library. Do not globally add your repository to `PYTHONPATH`, use `sudo pip`, copy source into system package directories or install guessed distributions. Instead verify the selected interpreter, intended import name, project layout and approved environment setup.

### 13.2 Package initialization guidelines

- Keep regular package initializers small, especially for foundational utility packages.
- Expose intentional public names when useful, but trace any extra imports introduced by re-exports.
- Do not load ML weights, open connections, read secrets or run CLI parsing simply because another module imports a package.
- Pass required configuration and collaborators explicitly when startup is the appropriate owner. The deeper dependency-injection lesson comes later.
- Choose the simplest organization that preserves reuse, clear responsibility and reliable import behavior.

## 14. Independent practice — no completed solutions supplied

Complete each task without copying the guided implementation. Use Python 3.13 and local fixtures only, with the environment, safety, resource and cleanup rules in Section 5. Save your own implementation, dependency diagram, predicted outcomes, observed transcripts and a short explanation of trade-offs. Work in separate scratch folders. Do not add these files to the official curriculum tree.

### Exercise 1 — relative name resolution (beginner)

**Problem:** Build a package named `orders_demo` with `core.py` and a nested `reports/formatting.py`, `reports/daily.py`. The top-level core exposes `total(values)` for a list of integers; `daily` calls a formatter and the core to return `total=<number>` (a string). Package initializers are empty. No application startup or output when imported. Implement both relative and absolute imports of the core in successive versions; preserve the API. You may use `sum` and f-strings only for the computation and formatting. A list of integers is the input contract; malformed lists are outside this exercise's contract.

| Input | Expected return |
|---|---|
| `[3, 8]` | `total=11` |
| `[]` | `total=0` |
| `[-2, 2]` | `total=0` |

**Failure task:** Make `daily.py` request the wrong sibling module using one too few dots; capture and interpret the diagnostic. Restore correct imports. **Hints (use in order):** write the qualified names; identify the containing package; count parent levels. **Acceptance:** Normal and boundary outputs match; wrong-dot failure explained; restore success and no import output in a fresh process. Explain which style you would choose in a small internal package and why. No build/type checks required.

### Exercise 2 — search-path incident (intermediate)

**Problem:** In a disposable project, create `score_rules_c04.py` containing a function that adds one to an integer score. Create a `tools/` directory with a caller `run_score.py` that attempts `from score_rules_c04 import adjust`. There is no installed package. Without a global path override or source-file copying, investigate why direct execution of the caller can fail. Record interpreter, cwd, path entries and the requested name. Then choose and demonstrate a documented invocation that finds the module from the project root (hint: use a regular package for `tools`, consider `-m`). The root module must remain at the root for this exercise. An installation-based solution is a later extension, not required.

**Contracts:** `adjust(5)` returns `6`; `adjust(-1)` returns `0`; `adjust(0)` returns `1`. Inputs are integers. Caller prints only when executed. **Negative case:** From an unrelated empty directory a fresh `-c` import should fail in an unmodified environment; explain why a root-only success does not prove installability. **Hints:** compare script directory versus cwd; inspect `sys.path[0]`; choose the command based on intended package context. **Acceptance:** Reproduce the initial failure (or explain a verified path difference), correct the invocation, test all three cases, and justify an installed-layout alternative. Record actual evidence and limitations; no modifying site-packages.

### Exercise 3 — remove a three-module cycle (advanced within this file)

**Problem:** Build a small `metrics_demo` package with modules named `cli.py`, `metrics.py`, `settings.py`, and empty `__init__.py`. Model the intentionally broken graph `cli -> metrics -> settings -> cli`. Arrange a name lookup so that at least one fresh import order fails. Your repaired version must keep a pure `accepted_count(values, threshold)` function, a default threshold of 5 in an appropriate reusable module and a CLI that prints a count for a synthetic list. Count the integers greater than or equal to the threshold. A negative threshold is allowed; a non-integer threshold (including bool) must raise `ValueError`. Do not require formal OOP or typing.

| Input, threshold | Expected |
|---|---:|
| `[1, 5, 8]`, `5` | 2 |
| `[]`, `5` | 0 |
| `[-2, 0, 2]`, `0` | 2 |
| `[5, 5]`, `5` | 2 |
| `[1]`, `'5'` | `ValueError` |

**Independent tasks:** Draw the broken graph; predict the unavailable name; run each of the three modules as the first imported module in fresh processes; refactor the shared requirement so the reusable code never imports CLI; preserve the specified function contract and test all three import orders. Use no path mutation, `sys.modules` deletion or broad error suppression. **Hints:** find the edge from reusable policy to the caller; move shared constants/rules below both consumers; test the negative case against the same independent expected results. **Acceptance:** all orders succeed silently, expected values/errors match, graph has no cycle among these modules, and a deliberate cycle mutation is rejected by your unchanged verification procedure. Restore and retest. Compare a three-module solution with a simpler two-module solution and defend the trade-off.

## 15. Integrated mini-project — shared model contract and local inference adapter

### 15.1 Scenario and requirements

A training/evaluation utility and a command-line inference tool must use the same input normalization contract and threshold. A developer has placed the model policy inside application startup; another module imports it, producing an initialization dependency cycle. Design a small dependency-free replacement that demonstrates the correct direction of imports, stable behavior and independent verification. This is a **synthetic rule-based model simulation**, not a trained ML system, a deployable service or a production AI platform. No model weights, API calls, GPU, personal data, framework or paid service are required.

**Difficulty:** Applied engineering. **Prerequisites:** guided labs, C01 functions, C02 validation, CLI basics, and all earlier sections. **Required tools:** Python 3.13 and an editor. Reuse the fresh-process verifier approach; no build tools, linter or external packages are mandatory.

Suggested temporary structure (you may simplify the internal design if the required responsibilities remain explicit):

```text
model_contract_lab/
├── model_demo/
│   ├── __init__.py       (empty)
│   ├── contracts.py      (shared rules and default)
│   ├── features.py       (normalization)
│   ├── adapter.py        (local scoring and decision)
│   ├── evaluate.py       (uses the same normalization/decision)
│   └── cli.py            (startup and presentation)
└── verify_model.py       (your independent verifier)
```

The contract is deliberately small and deterministic:

- `normalize(raw)` accepts a Python string containing ASCII decimal digits after trimming surrounding whitespace with `strip()`. Leading zeros are permitted. Reject any other type, empty text, internal spaces, signs, decimal points and non-ASCII digits with `ValueError`. Reject stripped input longer than three characters and integer values greater than 100. The function returns an integer in `[0, 100]` without printing or mutating state.
- `predict(raw, threshold=60)` normalizes the raw value, then returns the string `review` if the normalized value is greater than or equal to the threshold and `accept` otherwise. The threshold must be a built-in integer in `[0, 100]`; reject bool and other types or out-of-range thresholds with `ValueError`. Both application routes must use the same contract and prediction implementation. Do not duplicate threshold or normalization policy in the CLI and evaluator.
- `evaluate(raw_values)` accepts a list of raw strings, uses `predict` with its default policy, and returns the number of `review` decisions. For an empty list return `0`. If an invalid record is encountered, propagate `ValueError` rather than silently dropping it. The list itself is assumed valid as a container. No external I/O.
- `cli.main()` prints exactly `decision=review` for the fixed synthetic input `" 060 "`. Importing any package module must not print, read data files, parse process arguments, load resources or start the application. Use the ordinary main guard for the local CLI.

`contracts.py` should not depend on application or adapter modules. `features.py` should not depend on the CLI or evaluator. `adapter.py` may depend on the reusable contracts/features, not the CLI/evaluator. `cli.py` and `evaluate.py` are consumers. Draw the actual graph for your design and check there is no cycle among your own modules. This is a practical preview of the dependency-boundary lessons, not a requirement to implement formal layers or interfaces.

### 15.2 Plan before coding

1. Write the contracts, expected input/output cases and dependency graph before implementing functions.
2. Start with a single pure function if necessary to verify the normalization contract; split the implementation only when a responsibility is clear.
3. Define the shared constant and validation policy independently of application startup. Decide whether a separate contract module is warranted. Explain why your chosen layout is not overengineered.
4. Implement feature transformation, scoring and the evaluation/CLI consumers. Avoid circular imports and path manipulation. Do not introduce external dependencies to simulate sophistication.
5. Write independent tests using the table below and fresh Python processes for import-order checks. The tests must not derive expected values by calling the implementation under test to calculate them.
6. Deliberately add one circular edge in a scratch copy and arrange a failing name access; confirm that at least one fresh-process test rejects it. Also insert a harmless print at import time and confirm the unchanged test suite rejects it. Restore the correct code and rerun the suite. A graph check alone or a passing test that never touches the faulty path is insufficient.
7. Review the source diff, explain why the defect occurred, and record the actual commands and outcomes. Demonstrate a small independent change, such as making a separately tested caller request a threshold of 70 without changing default behavior.

### 15.3 Test and acceptance specification

| Case | Expected |
|---|---|
| `normalize(" 060 ")` | `60` |
| `normalize("0")`, `normalize("100")` | `0`, `100` |
| `normalize("101")`, `normalize("0000")` | `ValueError` |
| `normalize(60)`, `normalize("")`, `normalize("-1")` | `ValueError` |
| `normalize("6 0")`, `normalize("6.0")`, `normalize("６０")` | `ValueError` |
| `predict("59")`, `predict("60")`, `predict("100")` | `accept`, `review`, `review` |
| `predict("0", 0)`, `predict("99", 100)` | `review`, `accept` |
| `predict("60", 70)` | `accept` |
| Thresholds `True`, `"60"`, `-1`, `101` | `ValueError` for each |
| `evaluate(["59", "060", "100"])` | `2` |
| `evaluate([])` | `0` |
| `evaluate(["60", "oops"])` | `ValueError` |
| Each submodule imported first in separate processes; import remaining modules | Exit 0, empty stdout/stderr |
| `python -E -m model_demo.cli` from the lab root | Exit 0, exactly `decision=review` plus newline |
| Deliberate import-time output / failing cycle | Verifier rejects; restored implementation passes |

**Non-functional requirements:** deterministic behavior, clear names and responsibilities, bounded inputs and process timeouts, no real model/network/filesystem dependencies, no modifications outside your lab. Do not claim this toy validation policy applies to arbitrary ML data or satisfies enterprise security requirements. Build/install and unrelated-directory execution are future Module 08 project requirements; here record why imports depend on discovery from the lab root. Static typing, linting, dependency locks and CI are deferred until their scheduled lessons.

**Deliverables:** your source files, diagram before/after, test plan and actual transcripts, normal/failure/restored results, concise design decision (chosen structure versus simpler alternative), interpreter/version/platform and an explanation of each change. Preserve evidence in your own notes; temporary code does not create new curriculum paths. **Mastery:** independently implement and debug the project, explain the graph and failure timing, demonstrate a fresh threshold variation, and show that the tests detect rather than mask an introduced defect. The complete solution is intentionally withheld.

## 16. Real-world engineering transfer and trade-offs

| Discipline | Example | Why dependency direction matters |
|---|---|---|
| Software/backend engineering | Validation module reused by a CLI and HTTP service. | A reusable rule should not import the application that calls it. |
| Data engineering | Parser, transformation and data-quality functions shared by batch and notebook workflows. | Independent imports avoid startup of external connectors during local computation. |
| ML engineering | Shared feature contract and separate model-specific adapter. | Training and inference can import the same transformation without loading each other's applications. |
| MLOps/platform engineering | Installed worker starts an evaluation task in a clean environment. | Explicit package installation and stable import names reduce directory-dependent failures. |
| Generative AI engineering | Core prompt/response validation separate from provider SDK clients. | Pure validation can be imported without reading provider credentials or initializing network connections. |
| Agentic AI | Tool contract module independent of a tool registry or application startup. | Avoid circular registration and hidden execution while importing interfaces; explicit discovery is a later topic. |
| AI infrastructure | Model configuration and resource lifecycle separate from reusable calculation code. | Avoid loading large models, GPU contexts or services simply because a module is imported. |
| DevOps/SRE | CI starts independent processes in predictable environments. | Import smoke tests expose shadowing, invalid installation assumptions and order-sensitive startup. |

These are design illustrations, not measured production case studies. Splitting code can improve reviewability and testability, but every extra module adds navigation, interface and maintenance cost. Loading optional dependencies later may reduce startup work if they are never used; it may also shift latency and failures into the first request. Measure the actual cost when that becomes a requirement. A cycle-free import graph alone does not guarantee runtime correctness, concurrency safety or low memory use. Appropriate module design is necessary but not sufficient for production readiness.

## 17. AI-assisted debugging and code review discipline

Use AI assistance only after forming your own hypothesis and creating independent expected results. Consider this proposed assistant fix: "Change both imports to absolute imports, move one into a function, append the repository root to `sys.path` and suppress `ImportError` so the tests pass." Review that advice against the actual graph and the intended contract. Absolute syntax cannot remove a dependency cycle. A delayed import may merely postpone a failure. A path change can select the wrong code. Catching errors without a justified recovery contract may conceal a broken application.

A reasonable review workflow is to inspect the diff, list imports added/removed, trace their target names, inspect side effects and public behavior, run fresh-process tests in both orders, check the actual module origin, exercise invalid input and verify the known-bad mutation still fails. Reject test deletion, fabricated results, mock-only verification that bypasses imports and unauthorized dependency additions. Treat imported code, unknown repositories and external dependencies as executable code. Do not paste secrets or private paths into AI tools. No external action is needed for this lesson.

**Independent defense:** After reviewing an AI-suggested change, close the assistant and reconstruct the repair in a fresh scratch project with different names. Explain why each source dependency is present, which initialization step failed, what changed and what your tests actually prove. If you cannot explain or debug a line independently, revisit the relevant section. Full AI-assisted programming verification is taught later in Module 23.

## 18. Closed-book assessment and remediation

Do not look up a completed solution until you have written your own prediction. For code-prediction questions, reason first, then create a small trusted fixture to confirm. The prompts below are independent assessments, not additional guided programs.

| # | Question | Expected form of evidence |
|---:|---|---|
| 1 | Distinguish an absolute import from an absolute filesystem path. | Explanation with two concrete names. |
| 2 | In `a.b.c`, what is the target of `from ..x import f`? What additional package level would be needed for three dots to be valid? | Qualified-name trace. |
| 3 | Why is `import sibling` not an explicit relative import? | Explain name lookup and one collision example. |
| 4 | What runs when you import a regular package with an empty `__init__.py` versus one that imports a child? | Execution trace. |
| 5 | Why is `sys.path` not the complete import search mechanism? | Explain cache, finders and package `__path__`. |
| 6 | Contrast `sys.path[0]` for a normal script and a normal `-c` invocation. | Predicted result and observation from different cwd. |
| 7 | What does `PYTHONPATH` affect, and why is globally setting it a poor default? | Child-only experiment and engineering explanation. |
| 8 | Explain `__spec__.name`, `.origin`, `.parent` and `__file__`; which can be absent? | Metadata inspection. |
| 9 | Why is a module registered before initialization completes? What can go wrong? | Import lifecycle diagram. |
| 10 | A module imports helper H and raises during initialization. Which cache entries might remain? | Prediction and controlled trace. |
| 11 | A valid local `json.py` exists and `json.dumps` fails. How do you identify the selected module without editing installed code? | Origin diagnosis and safe repair. |
| 12 | A traceback says `No module named 'backend'` while importing `project.core`. Why is installing a distribution named `backend` not automatically the correct fix? | Traceback-based root-cause reasoning. |
| 13 | Explain how a cycle can fail in one import order but succeed in another. | Fresh-process counterexample and explanation. |
| 14 | Draw a three-module cycle and propose two structurally different repairs. | Before/after graph and trade-off comparison. |
| 15 | Why does moving imports into functions not necessarily remove a cycle? | Distinguish import timing, source dependencies and runtime recursion. |
| 16 | Why can a project that works from its repository root fail in CI or an inference worker? | Layout/invocation diagnosis and later install plan. |
| 17 | How would you detect a circular-import regression and unwanted initialization output without relying on one warmed interpreter? | Independent test design. |
| 18 | Given a new model adapter and CLI, where should a shared validation rule live? What is the simplest adequate organization? | Contract, graph and defended alternative. |

If you miss a definition, return to Sections 3–4. If you cannot predict resolution, reproduce Labs A and D with a different package name. If your traceback reasoning is weak, repeat the controlled failure and shadowing labs. If you cannot independently break a cycle, solve a new three-module problem with different constants, not the copied solution. Retest the specific missed capability after remediation and retain the new evidence. An exact answer key is not required for completing the independent exercises; evaluate against the stated contracts and verify predictions through controlled behavior.

## 19. Completion gate, evidence and next lesson

Use this lesson-level self-assessment before advancing. It is a capability gate, not a replacement for the module's official completion gate. Do not mark a box merely because you read the section or saw expected outputs.

- [ ] I can choose absolute or explicit relative imports, predict the target from the containing package and explain the trade-off.
- [ ] I can trace initialization, inspect a module's metadata, explain `sys.modules` and demonstrate cache reuse and failed-import behavior.
- [ ] I can distinguish working directory, script directory, top-level path search, submodule search and the effect of child-scoped `PYTHONPATH`.
- [ ] I can reproduce and fix shadowing, a wrong relative import and a circular dependency without globally editing paths or deleting module-cache entries.
- [ ] I can explain the `cli -> core -> cli` failure and test a third-module contract repair in both import orders.
- [ ] My independent exercise and mini-project outputs match the stated contracts; I have verified boundary and invalid cases and restored all deliberate mutations.
- [ ] I can explain why my tests reject the defective implementation; I have not removed or weakened the negative checks.
- [ ] I can defend the design and modify it without AI, explain the simpler alternative and state what is still unverified.

Record actual evidence (use your approved evidence template when available):

| Evidence field | Your record |
|---|---|
| Date; environment, Python implementation/version, interpreter path (redact private details) | |
| Lab/project source revision or local copy identifier; fixture tree | |
| Command, working directory and applicable environment assumptions | |
| Expected result or diagnostic; actual result/exit status/streams | |
| Dependency graph before and after repair; why the fix works | |
| Known bad mutation, unchanged test outcome, restored outcome | |
| Independent task and technical defense; help received | |
| Remaining limitations; remediation and fresh retest evidence | |
| Status: Pass / Failed / Not run / Not applicable (justify) | |

Advance only when the mandatory capabilities above are independently demonstrated. Missing evidence, a concealed error, an unsafe change or inability to defend the refactor requires remediation. Local exercise success does not certify every Python version, OS, packaging configuration or a production system.

**Next topic:** [03 — Script vs Module Execution and Main Guard](03-script-vs-module-execution-and-main-guard.md). You now have the import-resolution and cycle reasoning necessary to compare `python file.py`, `python -m package.module`, imports and later installed entry points in depth. The module project [Reproducible Python CLI Package](../Projects/01-reproducible-python-cli-package.md) will reuse these boundaries with a proper layout and install workflow. Follow the approved curriculum sequence; links to future files refer to their scheduled locations.
