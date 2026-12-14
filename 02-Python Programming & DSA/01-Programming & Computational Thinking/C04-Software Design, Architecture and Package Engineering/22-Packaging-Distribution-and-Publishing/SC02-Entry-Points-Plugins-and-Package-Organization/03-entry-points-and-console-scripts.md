# 03 — Entry Points and Console Scripts

> **Discipline:** `02-Python Programming & DSA/`  
> **Stage:** `01-Programming & Computational Thinking/`  
> **Category:** `C04-Software Design, Architecture and Package Engineering/`  
> **Module:** `22-Packaging-Distribution-and-Publishing/`  
> **Subcategory:** `SC02-Entry-Points-Plugins-and-Package-Organization/`  
> **Scheduled position:** 46/77 (category), 04/18 (module)  
> **Teaching baseline:** CPython 3.13, pure Python, standard-library runtime  
> **Suggested study:** 4–6 hours including independent practice; use mastery evidence rather than elapsed time.

## 1. Purpose, prerequisites and learning outcomes

You can already build a wheel and install it in a clean Python environment. Now consider a colleague who wants to run a feature-processing utility without finding its source file, editing `PYTHONPATH`, or knowing where Python packages are installed. The colleague should be able to type `c04-demo 7`, get `14`, and have an automation script reliably decide whether the command succeeded. Packaging a command gives users a stable application interface independent of the source checkout.

This lesson establishes the connection between a Python function, distribution metadata, an installer-generated launcher, interpreter selection, shell arguments, and process exit status. It is also the prerequisite for the next lesson on installed plugin discovery: the metadata mechanism is shared, but the consumer of the metadata is different.

### 1.1 Before starting

| Prerequisite | Readiness check | Remediation |
|---|---|---|
| Module 08 File 03 — script vs module execution | Explain `__name__`, `__package__`, and the main guard; predict import versus `-m` | Reproduce a relative import in a small package |
| Module 22 File 01 — build frontends and backends | Explain who reads `[build-system]`, who builds a wheel, who installs it | Draw the build-to-install workflow |
| Module 22 Files 02 and 12 | Find wheel metadata; distinguish a version constraint from observed compatibility | Rebuild and inspect a local wheel |
| Module 08 Files 04–06, 08 | Distinguish source layout, import name, distribution name, virtual environment and `PATH` | Verify `sys.executable` and `python -m pip --version` |
| Module 07 Files 06–07; Module 06 | Parse a CLI argument, distinguish stdout, stderr and exit code; catch a specific exception | Write an `argparse` program with invalid-input behavior |
| Module 09; Module 16 public APIs and separation of concerns | Write tests with independent expected values; specify a function contract | Test a pure function, then test a process boundary |
| Computer Fundamentals, Module 14 subprocess, Module 17 security | Use absolute paths and a bounded subprocess safely | Review terminal/process and trusted-package practices |

If you cannot explain why a module import should not start a command, or cannot identify which interpreter pip is targeting, revise those foundations first. Earlier lesson candidates and learner completion are separate; reading this lesson does not certify prerequisite mastery.

### 1.2 Outcomes

After completing the guided and independent work, you should be able to:

- Define an entry point and distinguish its group, name, object reference and providing distribution.
- Configure `[project.scripts]` and inspect the resulting wheel and installed entry-point metadata.
- Explain which part is produced by the backend, which by the installer, which by the shell, and which by the Python interpreter.
- Design an import-safe zero-required-argument callable, with a testable argument-list interface and explicit exit-status contract.
- Compare a direct source script, module invocation and installed command without confusing their import contexts.
- Find an installed command in its intended environment, distinguish a missing launcher from an invalid callable, and diagnose command-name collisions without invoking unknown commands.
- Prove success, help, boundary inputs and invalid input behavior using actual subprocess return codes and streams, including outside the checkout.
- Explain the security, compatibility, maintenance and operational costs of an installed command; independently extend and test one.

### 1.3 Scope

Study in order: concept → metadata and call chain → CLI contract → local build and install → inspect → test → controlled failure → independent design → assessment. Reuse the previous artifact and dependency knowledge. File 04 owns plugin group design, discovery policy, collision resolution and trust validation. File 08 owns namespace packages and monorepos; File 11 owns full release gates. No public package index, upload, credentials, cloud resource or native compiler is needed here.

## 2. Packaging terminology from first principles

A library is reusable code. A command-line application is a program whose user interface is text arguments, streams and a process result. One project can supply both: a feature calculation function used in notebooks and an installed command used in batch jobs.

| Term | Meaning | Example in this lesson |
|---|---|---|
| Project | Source and build configuration managed together | `entry-demo/` |
| Distribution name | Identity used by the package installer and metadata API | `c04-entry-demo` |
| Import package | Python namespace containing modules | `c04demo` |
| Module | Importable unit of code | `c04demo.cli` |
| Callable | Object that supports a call operation | `main()` |
| Object reference | Text identifying an importable module and optionally an object within it | `c04demo.cli:main` |
| Entry point | Named advertised component in a category understood by a consumer | `console_scripts`, `c04-demo`, reference above |
| Console script | Entry point whose consumer creates a command launcher | `c04-demo` |
| Launcher / wrapper | Small executable or script installed into the environment's scripts directory | `bin/c04-demo` on a typical POSIX venv |
| `PATH` | Search locations the shell uses to find executables | `.consumer/bin` before system paths after activation |
| `sys.path` | Search locations participating in Python import resolution | The consumer's site-packages |
| Exit status | Process termination result observed by the invoking process | `0` on success, `2` for this CLI's invalid input |

These are separate namespaces. A project named `c04-entry-demo` need not expose an import of that name or a command of that name. Python code cannot use `import c04-entry-demo` as a normal import statement. A shell does not use `importlib.metadata` to find `c04-demo`; it searches command locations. And a Python import does not search shell `PATH` to find a package. Never guess a distribution's install name from a command or import name: inspect trusted metadata and documentation.

Imagine a workshop with a catalogue, equipment and a switch. The catalogue advertises the service (`entry_points.txt`), the equipment implements it (`cli.py` and `core.py`), and the installer wires a switch (launcher). The shell finds the switch; Python executes the equipment. A catalogue can advertise an object that does not actually exist; metadata alone is therefore not proof that the command works.

## 3. Entry points as a metadata interface

### 3.1 Group, name and value

An entry point has three principal fields:

```text
group:  console_scripts
name:   c04-demo
value:  c04demo.cli:main
```

The group identifies the kind of component being offered. The name is its advertised identifier within that group. The value locates the component. The distribution owns the declaration; the consumer decides what contract a particular group requires. Two distributions can advertise the same group and name; there is no universal global command registry guaranteeing uniqueness.

For this command, resolving the value means importing `c04demo.cli` and then retrieving its attribute `main`. An object reference can also contain dotted attributes after the colon (e.g. `module:Outer.method`). A reference is not arbitrary executable Python syntax; do not put a call, arguments, a filesystem path or a shell command in it. General entry points can identify a module without an attribute, but a console script needs a callable that can be invoked without positional arguments. Use a simple module-level function rather than requiring a configured instance or constructing a class just to launch a command.

| Candidate | Interpretation |
|---|---|
| `c04demo.cli:main` | Correct module and attribute shape for the intended callable |
| `c04demo.cli:main()` | Incorrect: a call expression rather than an object reference |
| `src/c04demo/cli.py:main` | Incorrect: file path rather than a module name |
| `c04demo.cli:missing` | Syntactically plausible reference, may fail when loaded |
| `c04demo.cli:main` with `def main(count: int)` | Reference can resolve, but launcher cannot supply required parameter |

A backend can validate metadata syntax without proving that every advertised object is importable or callable. An installer can create a valid launcher pointing at an invalid object. That gap is why installed behavior tests matter.

### 3.2 Standard groups and custom groups

`console_scripts` is interpreted by an installer supporting console scripts. `gui_scripts` is another special group, intended for GUI-style launchers; on Windows the GUI launcher differs in console attachment and standard-stream availability. A generic extension group, in contrast, advertises objects for a host program to discover. The installer does not normally generate shell commands for arbitrary custom groups. Do not choose `gui_scripts` merely to hide CLI diagnostics.

In the next lesson, a host will find an entry point and choose whether to load a plugin. Here, the shell triggers an installed launcher. Both ultimately may import code, but discovery and execution are distinct. Do not enumerate and `.load()` all installed entry points out of curiosity: import-time code may execute. Inspect metadata first, and load only the reviewed local target.

### 3.3 Metadata is a contract, not source code

The standardized authoring interface is `pyproject.toml`:

```toml
[project.scripts]
c04-demo = "c04demo.cli:main"
```

The TOML key is a command name, not a Python variable. A hyphen is allowed in this bare TOML key. The string is the reference, not a string of Python code to evaluate. The build backend translates this declaration into the `console_scripts` group in distribution entry-point metadata. In an ordinary wheel, the corresponding file is `<distribution>-<version>.dist-info/entry_points.txt`, with an INI-style section and key-value assignment:

```ini
[console_scripts]
c04-demo = c04demo.cli:main
```

These are two representations of the same declaration at different lifecycle boundaries. `METADATA` holds core distribution information such as name and version; entry points are stored separately. Do not write directly into a consumer's `.dist-info` directory to fix an error. Change the source declaration, rebuild and reinstall the corrected distribution. Editing installed metadata leaves the launcher, installed file inventory and provenance potentially inconsistent.

`[project.gui-scripts]` maps to `gui_scripts`. General groups belong in `[project.entry-points."some.group"]` (the quoted group is one TOML key even if it contains dots). Do not put `console_scripts` or `gui_scripts` under `[project.entry-points]`; their dedicated tables are required to avoid ambiguity. Legacy setuptools projects may declare entry points using older configuration styles; do not copy both forms into a modern project. Build backend selection remains under `[build-system]`, not under `[project.scripts]`.

## 4. How the application starts internally

### 4.1 Build and installation time versus invocation time

```text
AUTHORING                  BUILD                        INSTALLATION
pyproject.toml ---------> pip wheel ------------------> pip install <wheel>
    |                      calls setuptools               |
    |                            |                        +-- package files
    +--> src/c04demo/             v                        +-- installed .dist-info
                           wheel + entry_points.txt      +-- scripts directory launcher
                                                                    |
EXECUTION                                                           v
user / scheduler -> shell command lookup -> launcher -> Python interpreter
                                                          |
                                                          v
                                               import c04demo.cli
                                                          |
                                                          v
                                             call main() without args
                                                          |
                                sys.argv[1:] -> parser -> core -> stdout/stderr
                                                          |
                                                          v
                                                  process exit status
```

The build frontend does not normally create the consumer's installed command. It orchestrates the backend, which creates a wheel that describes what should be installed. When pip installs the wheel it writes files and generates command wrappers. Merely building an artifact, cloning a repo, or adding `[project.scripts]` does not make that command available in an arbitrary shell. If a command already exists on the host, it could belong to an unrelated project or previous version.

On invocation, the shell selects an executable according to its command resolution rules, which may include aliases/functions, built-ins, cached lookups and `PATH`. A typical POSIX launcher is a script with a shebang identifying a Python interpreter. Windows typically uses an executable wrapper for console commands. The exact generated bytes and implementation details depend on the installer and platform. The public contract is the command invocation and callable behavior, not the wrapper's exact text.

A simplified *conceptual* launcher for our command is:

```python
import sys
from c04demo.cli import main

if __name__ == "__main__":
    sys.exit(main())
```

Do not save this as an extra installed file: the installer generates the real launcher. Typical wrappers may also adjust `sys.argv[0]`, choose interpreter paths or perform other startup tasks. A wheel that is portable across platforms does not necessarily produce byte-identical launchers across those platforms. When the installed launcher is invoked, the target module is imported under its ordinary qualified module name. Its main guard is false; the wrapper calls `main()` explicitly.

### 4.2 What happens to the arguments?

Suppose the user types `c04-demo 7`. The shell tokenizes the command and starts the launcher with one argument. Python exposes a process argument list via `sys.argv`; `sys.argv[0]` identifies the invocation in a form determined by the execution method, and the remaining entries are strings. The launcher does not usually call `main("7")` or `main(7)`. It calls `main()`, and the callable uses `argparse` or another explicit parser to read the arguments. `parse_args(None)` uses the process argument list excluding the program name. `parse_args(["7"])` instead parses the supplied list. This optional argument-list design makes the same callable convenient for real processes and unit tests.

Use `main(argv: list[str] | None = None) -> int`, rather than `main(argv: list[str] = sys.argv[1:])`. The latter evaluates a default expression at function definition (typically during import), capturing a list that may be stale and mutable. Similarly, `if not argv: argv = sys.argv[1:]` wrongly treats an explicit empty list as though the caller supplied nothing. Let `argparse` handle `None` and `[]` distinctly.

### 4.3 Separate three kinds of results

| Result | Example | Who consumes it? |
|---|---|---|
| Domain function return | integer `14` from `double(7)` | Python caller |
| CLI output | `14` followed by newline on stdout | Human, pipeline, captured subprocess |
| Process status | `0` | Shell, job runner, parent process |

A common beginner error is to return the computed value `14` from `main()` thinking it will be printed. A wrapper calling `sys.exit(14)` instead signals a nonzero status and does not print `14`. `main()` may return an integer status or `None` for success; prefer explicit small integers when defining a contract. A string returned to `sys.exit` is normally written to stderr with failure status `1`, not success output. `sys.exit()` raises `SystemExit`; an uncaught exit in the main thread normally terminates the process, with `finally` cleanup honored. It is not a normal Python return statement. System failures (including stream-flush errors) can alter the final status, so observe the process result rather than assuming every possible execution has the intended result.

For our command the agreed interface uses `0` for success and help, `2` for invalid argument or domain input. This aligns with `argparse`'s usual parse-error behavior. It is an application contract, not a universal requirement for all CLIs. Unexpected defects should remain visible and nonzero; do not catch every exception and return success. Use a dedicated application status for operational errors when requirements call for it, and document its meaning. Avoid very large or negative status numbers, which are not portable.

## 5. Compare three ways to run Python code

| Invocation | What Python executes | Requirements | Typical use |
|---|---|---|---|
| `python path/to/cli.py 7` | File as top-level program | File path known; package-relative imports may fail | Self-contained scripts |
| `python -m c04demo.cli 7` | Located module as top-level program | Correct interpreter can find package; main guard calls main | Explicit interpreter invocation |
| `c04-demo 7` | Installed wrapper imports target and calls it | Distribution installed; shell selects desired wrapper | Stable command for consumers |
| `import c04demo.cli` | Module initialization under qualified name | Package discoverable | Reuse, testing, metadata-driven loading |

Directly executing `src/c04demo/cli.py` gives the file a different import context; the relative import `from .core import ...` cannot normally resolve a parent package in that invocation. This is not evidence that the relative import itself is wrong. Avoid adding `sys.path` modifications or `PYTHONPATH` hacks to make a package-internal script run by path. Use module execution or an installed command. `python -m c04demo` is another interface only if the package provides an executable `__main__.py`; our lab does not. An installed console script does not require `__main__.py` at all.

Activation changes shell environment selection, typically prepending the venv scripts directory to `PATH`. It does not rewrite installed metadata or make a package safe. An absolute interpreter path can be used without activation. A launcher is usually bound to a particular installation's interpreter; moving or deleting its venv can leave a broken launcher. Recreate the venv at its intended location instead of editing shebangs. On Windows an execution policy may prevent a PowerShell activation script, but direct invocation of the venv Python and installed `.exe` usually needs no activation. Do not weaken system execution policy to learn this topic.

## 6. Design an import-safe CLI contract

Our local application doubles a nonnegative integer count. The same pure function could be used to transform a sample feature in a data pipeline. No model or ML dependency is needed. The exercise keeps the roadmap's `c04-demo 7 → 14` behavior while using a separate local distribution name to distinguish the specimen. Use a fresh environment that has no other `c04demo` providers.

### 6.1 Requirements and invariants

| ID | Contract |
|---|---|
| C1 | `double(count)` accepts an actual `int` (not `bool`) and a nonnegative value; returns `count * 2`; invalid type or negative value raises `CountError` |
| C2 | `main()` is callable with zero arguments and accepts an optional explicit list of argument strings for tests |
| C3 | `c04-demo 7` and `python -m c04demo.cli 7` both print `14\n`, empty stderr, status 0 |
| C4 | `0` is valid; negative count, missing count, non-integer, or extra argument produces no stdout, a diagnostic on stderr, status 2 |
| C5 | `--help` displays usage on stdout, empty stderr, status 0 |
| C6 | Ordinary import neither parses arguments nor prints output; library functions do not terminate the process |
| C7 | Built wheel advertises precisely one intended console script; installed metadata matches; execution works from outside source checkout |
| C8 | Core has no dependency on CLI or packaging; runtime needs only Python standard library; Python teaching policy `>=3.13,<3.14` |

The function checks `type(count) is int` deliberately to exclude booleans and integer subclasses; some APIs accept subclasses, so this is a chosen strict interface, not a Python mandate. CLI text conversion by `int` can accept forms such as `+7` and underscores; the example does not claim canonical unsigned decimal-only syntax. CPython also has configurable digit-conversion limits for very long integer strings. Use ordinary small inputs, under 100 characters, in the lab. If this were an exposed untrusted service, define input size and numeric-range policy explicitly.

### 6.2 Component boundaries

```text
launcher ----> cli.main ----> core.double
                  |              |
                  |              +-- CountError, int -> int
                  +-- argparse, stdout, stderr

source dependencies: cli -> core; core never imports cli
build configuration references cli.main, but core has no packaging dependency
```

The CLI owns input conversion, usage messages and mapping the known domain exception to status 2. The core owns the domain rule; it neither parses `sys.argv` nor prints. Unexpected exceptions are not translated into successful output. This is a small implementation of separation of concerns rather than a reason to introduce factories, service layers or a dependency-injection framework. A pure function and a thin adapter are sufficient.

For a small count with bounded digits, doubling and parsing are negligible compared with interpreter startup and imports. Python integers are arbitrary precision, so multiplication by two and conversion costs grow with the representation size; do not claim constant time for all integers. Parsing, formatting and importing have resource costs; measure if startup latency matters for production. A CLI that starts a process for each data record may waste significant time compared with a single batch command or direct Python function. No performance benchmark is asserted here.

## 7. Guided practical A — Build the command distribution

**Difficulty:** foundational to intermediate. **Objective:** implement C1–C8, make a local wheel, inspect metadata before installation. **Prerequisites:** Sections 1–6 and earlier build lessons. **Tools:** CPython 3.13, pip, reviewed setuptools 82.0.1 (the earlier lesson's selected teaching backend). No runtime dependency. The backend pin is a lab input, not a claim that all libraries should pin to it. Work in an approved disposable build environment where these tools are already available. If unavailable, request a reviewed offline wheelhouse or use your previously approved environment; do not use an arbitrary remote package or global install. A virtual environment isolates dependencies, not privileges. Building executes backend code. Do not execute untrusted repositories or run as administrator.

### 7.1 Workspace setup and safety

Create a new empty private folder `entry-lab` under a user-owned temporary workspace; within it create `entry-demo`, `outside`, and later `.consumer` (a sibling of the source). The following tree describes **temporary exercise files**, not additions to the permanent curriculum tree. Use an editor to create each file at the named location. Stop if the folder already contains unrelated files or a package with the same import name.

```text
entry-lab/
├── entry-demo/
│   ├── pyproject.toml
│   ├── src/
│   │   └── c04demo/
│   │       ├── __init__.py
│   │       ├── core.py
│   │       └── cli.py
│   ├── inspect_wheel.py
│   └── verify_installed.py
├── outside/
└── .consumer/                 # created later, not part of distribution
```

Use the approved **builder** interpreter for the following checks from `entry-demo/`. `python` below refers to that interpreter, not necessarily your system executable. Record its absolute path and version; if `setuptools` is absent or wrong, stop. Use the same approved build environment as File 01, not the new consumer. `python -m pip` invokes pip associated with the selected Python.

```bash
python -V
python -m pip --version
python -c "import sys, setuptools; print(sys.executable); print(setuptools.__version__)"
```

Use only local files and an approved tool installation. Budget: one wheel well under 1 MiB, small text scripts, no external services; allow up to a few minutes and around 200 MiB for two small venvs (actual overhead varies). Stop a build that runs unexpectedly long, tries network access, asks for credentials, or writes outside the designated workspace. Avoid deleting or moving the environment while processes are active. Record a failure rather than bypassing compatibility or security checks.

### 7.2 `pyproject.toml`

```toml
[build-system]
requires = ["setuptools==82.0.1"]
build-backend = "setuptools.build_meta"

[project]
name = "c04-entry-demo"
version = "0.1.0"
description = "Local teaching CLI for entry-point engineering"
requires-python = ">=3.13,<3.14"
dependencies = []

[project.scripts]
c04-demo = "c04demo.cli:main"

[tool.setuptools.packages.find]
where = ["src"]
include = ["c04demo*"]
```

The build-system table declares a backend and its build-time requirement. The standardized project table defines distribution identity and consumer eligibility; the empty dependency list makes `--no-deps` legitimate for this particular specimen. The project.scripts table declares the public command. The `tool.setuptools` section is backend-specific package discovery, not standardized project metadata. The Python version bound intentionally matches the single-minor teaching policy, not a recommended ceiling for every package. No license is asserted for a private lab; do not publish it. An actual distribution intended for others requires an explicit licensing decision and a complete release review.

### 7.3 `src/c04demo/__init__.py`

```python
"""Local entry-point learning package."""
```

This ordinary package has no startup behavior. No import of `cli` is needed here. Importing CLI at package initialization can cause double-initialization warnings or surprising startup behavior when users execute the module via `-m`.

### 7.4 `src/c04demo/core.py`

```python
"""Domain calculation with an explicit input contract."""


class CountError(ValueError):
    """Invalid count for the domain calculation."""


def double(count: int) -> int:
    """Return twice a nonnegative int; raise CountError for invalid input."""
    if type(count) is not int or count < 0:
        raise CountError("count must be a nonnegative integer")
    return count * 2
```

The annotation communicates the intended type; the runtime check actually enforces it. The short-circuit expression avoids comparing invalid types with zero. `CountError` is a known domain rejection, not a general wrapper for all failures. Multiplication has no I/O side effect.

### 7.5 `src/c04demo/cli.py`

```python
"""Command-line adapter for the count calculation."""
import argparse
import sys

from .core import CountError, double


def main(argv: list[str] | None = None) -> int:
    """Parse arguments, print the result, and return a process status."""
    parser = argparse.ArgumentParser(description="Double a nonnegative count")
    parser.add_argument("count", type=int, help="nonnegative integer")
    args = parser.parse_args(argv)
    try:
        result = double(args.count)
    except CountError as exc:
        print(str(exc), file=sys.stderr)
        return 2
    print(result)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Walk through this code before running it. `import argparse` and `import sys` make standard-library functionality available; `from .core` resolves relative to the package. Creating the parser inside `main` avoids import-time argument processing. `type=int` converts the string token before the core function is called. A noninteger or missing argument causes `argparse` to display diagnostics and raise `SystemExit(2)`; the `try` around the domain function does not intercept it. For `-1`, conversion succeeds, but the domain raises `CountError`; the CLI returns 2 after printing a message to stderr. The return after a valid computation is zero, not the computed number. When invoked with `-m`, the main guard translates the integer return into a process result. During an ordinary import the guard is false. The launcher then invokes the function directly.

**Predict:** What would break if you removed the guard? What would change if the guard instead ran at import time? Write separate predictions for module invocation and installed command. Do not modify the baseline yet.

### 7.6 Build the wheel

From `entry-demo/`, with the verified builder interpreter:

```bash
python -m pip wheel --no-index --no-deps --no-build-isolation --no-cache-dir --wheel-dir dist .
```

`pip wheel` is acting as a build frontend here; setuptools is the backend. `--no-index` disables package-index lookup, `--no-deps` limits this build to the named project, `--no-build-isolation` requires the declared build dependencies to already be installed in the builder, `--no-cache-dir` avoids relying on pip's cache, and `--wheel-dir dist` sets the artifact directory. No-isolation is a controlled offline teaching choice, not the production default. `--no-index` does not sandbox arbitrary backend code or block all network use; the reviewed local source and backend must be trusted. Check exit status and output, and expect exactly one file `dist/c04_entry_demo-0.1.0-py3-none-any.whl` in a fresh build folder. If the backend reports missing build requirements, stop and provision them from the approved source, rather than changing project requirements to hide the failure. No sdist is required for this entry-point-focused lab.

Alternative for an already configured reviewed uv workflow: use `uv build --wheel` with an approved offline cache/wheelhouse or the earlier non-isolated build approach; it is a different frontend. This lesson's core commands use pip so the frontend/installer distinction is visible without a second tool. Do not run both build methods into the same output directory and then guess which wheel was used.

## 8. Guided practical B — Inspect what the wheel actually advertises

**Difficulty:** intermediate. **Goal:** establish the metadata contract before running anything. **Input:** local wheel built in A. **Output:** entry-point record and digest. **Constraints:** read only one reviewed small archive, no extraction and no invocation. From the builder, save the following as `inspect_wheel.py` next to `pyproject.toml`:

```python
from configparser import ConfigParser
from hashlib import sha256
from pathlib import Path
from zipfile import ZipFile
import sys


def main() -> None:
    wheel = Path(sys.argv[1])
    if wheel.stat().st_size > 1_000_000:
        raise ValueError("teaching wheel exceeds size budget")
    with ZipFile(wheel) as archive:
        members = [
            item for item in archive.infolist()
            if item.filename.endswith(".dist-info/entry_points.txt")
        ]
        if len(members) != 1 or members[0].file_size > 16_384:
            raise ValueError("expected one small entry-point metadata file")
        config = ConfigParser(interpolation=None, delimiters=("=",))
        config.optionxform = str
        config.read_string(archive.read(members[0]).decode("utf-8"))
        if dict(config["console_scripts"]) != {
            "c04-demo": "c04demo.cli:main"
        }:
            raise ValueError("unexpected console_scripts contract")
        print(members[0].filename)
        print(config["console_scripts"]["c04-demo"])
    print("sha256:", sha256(wheel.read_bytes()).hexdigest())


if __name__ == "__main__":
    main()
```

```bash
python inspect_wheel.py dist/c04_entry_demo-0.1.0-py3-none-any.whl
```

Expected first two lines are `c04_entry_demo-0.1.0.dist-info/entry_points.txt` and `c04demo.cli:main`; the digest depends on the exact bytes of your artifact. Preserve it for comparison with the file you install. It identifies bytes, not publisher trust or malware absence. `ConfigParser` reads the advertised name and reference; disabling interpolation and preserving key case matter for reading this format. We also limit sizes and avoid extracting any member. This narrowly scoped reader is not a complete hostile-archive validator (for example, checking the size of a known wheel does not bound every possible parsing cost). Use it only with reviewed local artifacts.

**Independent modification within the guide:** before seeing any new implementation, decide what your checker should report if two console scripts are declared intentionally. Would accepting any number of commands be valid for C7? Why? Do not weaken the checker for the baseline. Record the actual archive path, metadata and digest. If the file is missing, inspect `[project.scripts]`, the build configuration and the exact wheel version first; do not invent a metadata file inside the archive.

## 9. Guided practical C — Clean installation, command selection and metadata

**Difficulty:** intermediate. **Goal:** distinguish the build environment from the installed consumer and prove that the launcher is generated by installation. **Inputs:** the wheel verified in B and a new venv. **Expected:** before installation, no launcher file in that environment; afterwards, metadata and launcher both exist. No network and no arbitrary global command execution. The source code must not be placed on the consumer import path.

### 9.1 Create a new consumer environment

Run the following commands from `entry-demo/` using the same baseline interpreter. These examples assume the sibling `.consumer` directory does not already exist. Do not reuse a venv from another exercise. On POSIX:

```bash
python -m venv ../.consumer
../.consumer/bin/python -m pip --version
../.consumer/bin/python -c "from pathlib import Path; import sysconfig; print((Path(sysconfig.get_path('scripts')) / 'c04-demo').exists())"
../.consumer/bin/python -m pip install --no-index --no-deps --no-cache-dir dist/c04_entry_demo-0.1.0-py3-none-any.whl
../.consumer/bin/python -m pip check
```

On Windows PowerShell, if the builder's Python 3.13 is selected:

```powershell
python -m venv ../.consumer
& ..\.consumer\Scripts\python.exe -m pip --version
& ..\.consumer\Scripts\python.exe -c "from pathlib import Path; import sysconfig; print((Path(sysconfig.get_path('scripts')) / 'c04-demo.exe').exists())"
& ..\.consumer\Scripts\python.exe -m pip install --no-index --no-deps --no-cache-dir dist/c04_entry_demo-0.1.0-py3-none-any.whl
& ..\.consumer\Scripts\python.exe -m pip check
```

Expected preinstall observation: `False` in a fresh venv for pip's typical launcher naming. Do not type `c04-demo` blindly before installation: it may refer to someone else's command. Wheel installation should not build the project again; verify pip's successful install and a dependency check. The consumer need not have setuptools because it is installing the already built wheel and the package has no runtime dependencies. `pip check` detects declared requirement inconsistencies, not missing objects inside Python modules or command collisions.

Move to `outside/`, the empty sibling of `entry-demo/`. The following commands start from that directory. Use the absolute launcher or the shown relative path within the known venv:

```bash
../.consumer/bin/c04-demo 7
printf 'exit=%s\n' "$?"
../.consumer/bin/python -m c04demo.cli 7
printf 'exit=%s\n' "$?"
../.consumer/bin/c04-demo -1
printf 'exit=%s\n' "$?"
../.consumer/bin/c04-demo --help
printf 'exit=%s\n' "$?"
```

PowerShell equivalent (capture `$LASTEXITCODE` immediately after each external process):

```powershell
& ..\.consumer\Scripts\c04-demo.exe 7
"exit=$LASTEXITCODE"
& ..\.consumer\Scripts\python.exe -m c04demo.cli 7
"exit=$LASTEXITCODE"
& ..\.consumer\Scripts\c04-demo.exe -1
"exit=$LASTEXITCODE"
& ..\.consumer\Scripts\c04-demo.exe --help
"exit=$LASTEXITCODE"
```

Expected: 14 and zero for both success invocations; a negative count diagnostic and status 2; help and status 0. Do not run these expected-failure commands in a shell configured to terminate on any nonzero result unless you explicitly handle that status. Standard shell diagnostics and help wording vary by shell, platform, locale, Python version and program name. Capture streams separately in the automated check later rather than reasoning from merged terminal output. Observe the actual result, not the exit status of a later `echo` or `printf`.

### 9.2 Confirm interpreter, installed source and scripts directory

Still from `outside/`, use the consumer Python (Windows substitute `..\.consumer\Scripts\python.exe` with PowerShell's `&`):

```bash
../.consumer/bin/python -c "import sys, sysconfig, c04demo; print(sys.executable); print(sys.prefix); print(sysconfig.get_path('scripts')); print(c04demo.__file__)"
../.consumer/bin/python -m pip show c04-entry-demo
```

The executable should point to the consumer Python, the scripts directory should correspond to that environment, and the imported module should reside under its installed `site-packages`, not the source directory. If it points to your checkout, check for `PYTHONPATH`, editable installs, current-directory shadowing and inappropriate system-site-package settings before accepting any result. Avoid `Path(sys.executable).resolve()` as the sole test of venv identity: a venv executable may be a symlink to a base interpreter. Inspect `sys.prefix`, installation scheme and module location together.

If you choose to activate the venv, verify `command -v c04-demo` on a POSIX shell or `Get-Command c04-demo -All` on PowerShell before invoking the bare command. For POSIX in `outside/`, `source ../.consumer/bin/activate` (or `. ../.consumer/bin/activate`) modifies only the shell session; `deactivate` reverses it. On Windows activation is optional. If command resolution disagrees with the intended environment, prefer the absolute launcher path and repair environment selection. `shutil.which("c04-demo")` is a useful Python diagnostic of executable search, but it is not a complete model of shell aliases and functions. No need to edit the machine's permanent PATH.

### 9.3 Inspect installed metadata with Python 3.13

Save the following as a temporary `inspect_installed.py` in `outside/`, not in a package called `importlib.py` or `c04demo.py`:

```python
from importlib.metadata import distribution, entry_points


def main() -> None:
    dist = distribution("c04-entry-demo")
    print(dist.metadata["Name"], dist.version)
    declared = list(dist.entry_points.select(
        group="console_scripts", name="c04-demo"
    ))
    if len(declared) != 1:
        raise ValueError("expected one entry point from this distribution")
    ep = declared[0]
    print(ep.group, ep.name, ep.value)
    print(ep.module, ep.attr)
    all_matches = list(entry_points(
        group="console_scripts", name="c04-demo"
    ))
    print("environment matches:", len(all_matches))
    if len(all_matches) != 1 or ep.value != "c04demo.cli:main":
        raise ValueError("unexpected provider or target")
    # Load only the known, reviewed, locally built entry point.
    target = ep.load()
    from c04demo.cli import main as expected
    print("same target:", target is expected)
    if target is not expected or not callable(target):
        raise ValueError("unexpected callable")


if __name__ == "__main__":
    main()
```

```bash
../.consumer/bin/python inspect_installed.py
```

Expected, allowing presentation differences:

```text
c04-entry-demo 0.1.0
console_scripts c04-demo c04demo.cli:main
c04demo.cli main
environment matches: 1
same target: True
```

`distribution()` selects a named installed distribution; querying its `entry_points` scopes inspection to its declarations. The environment-wide query detects unexpected duplicate advertisements. Metadata providers can exist in more than one location; our fresh venv intentionally contains one provider. `EntryPoint.load()` imports the target and resolves its attributes, but does not automatically call the function; the generated launcher calls it. Loading can execute module initialization. Never load unknown providers merely because their command matches. Comparing the returned object with the explicitly imported function gives strong evidence about this controlled fixture, not an authentication guarantee for arbitrary environments.

The selectable API is supported on Python 3.13. Earlier Python versions may use different entry-point collection interfaces; use the API documented for the supported runtime and do not index an `EntryPoint` as a tuple. Use `.group`, `.name`, `.value`, `.module` and `.attr` instead. Legacy `pkg_resources` is unnecessary for this project. If `distribution()` raises `PackageNotFoundError`, verify the target Python and install status; if `.load()` raises `ModuleNotFoundError` or `AttributeError`, inspect the reference and installed files. These are different failure stages.

## 10. Guided practical D — Verify the actual installed interface

**Difficulty:** intermediate/advanced. **Goal:** test core correctness, import safety, metadata and process behavior without relying on the checkout or solely on mocks. The tests use independent expected values and run the actual command wrapper. **Inputs:** the installed baseline wheel and the `outside/` directory. **Acceptance:** every test passes, including exit status and output stream checks; an intentionally invalid release must not pass the same acceptance checks.

Create `verify_installed.py` in `entry-demo/` and copy it (using your editor or a normal file copy) to `outside/` before execution. It belongs to the temporary lab, not the distributable import package. The tests locate the launcher from the running interpreter's scripts scheme. They deliberately avoid `shell=True`; use argument arrays to prevent shell tokenization or unintended command interpretation. The commands are fixed and trusted, and subprocesses have timeouts.

```python
from importlib.metadata import distribution, entry_points
from pathlib import Path
import os
import subprocess
import sys
import sysconfig
import unittest

from c04demo.core import CountError, double


class CoreTests(unittest.TestCase):
    def test_normal(self):
        self.assertEqual(double(7), 14)

    def test_zero(self):
        self.assertEqual(double(0), 0)

    def test_invalid(self):
        for value in (-1, True, "7"):
            with self.subTest(value=value):
                with self.assertRaises(CountError):
                    double(value)  # intentionally invalid inputs


class InstalledTests(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        name = "c04-demo.exe" if os.name == "nt" else "c04-demo"
        cls.launcher = Path(sysconfig.get_path("scripts")) / name
        if not cls.launcher.is_file():
            raise FileNotFoundError(cls.launcher)
        cls.commands = (
            [str(cls.launcher)],
            [sys.executable, "-m", "c04demo.cli"],
        )
        cls.env = os.environ.copy()
        cls.env.pop("PYTHONPATH", None)
        cls.env.pop("PYTHONHOME", None)

    def run_command(self, command, args):
        return subprocess.run(
            [*command, *args], cwd=Path(__file__).resolve().parent,
            env=self.env, capture_output=True, text=True, timeout=10,
            check=False,
        )

    def test_metadata(self):
        dist = distribution("c04-entry-demo")
        self.assertEqual(dist.version, "0.1.0")
        matches = list(dist.entry_points.select(
            group="console_scripts", name="c04-demo"
        ))
        self.assertEqual(len(matches), 1)
        self.assertEqual(matches[0].value, "c04demo.cli:main")
        self.assertEqual(len(entry_points(
            group="console_scripts", name="c04-demo"
        )), 1)
        from c04demo.cli import main
        self.assertIs(matches[0].load(), main)

    def test_import_quiet_and_installed(self):
        import c04demo
        root = Path(sysconfig.get_path("purelib")).resolve()
        self.assertTrue(Path(c04demo.__file__).resolve().is_relative_to(root))
        result = self.run_command(
            [sys.executable, "-c", "import c04demo.cli"], ["--nonsense"]
        )
        self.assertEqual((result.returncode, result.stdout, result.stderr),
                         (0, "", ""))

    def test_success(self):
        for command in self.commands:
            for value, expected in (("7", "14\n"), ("0", "0\n")):
                with self.subTest(command=command, value=value):
                    result = self.run_command(command, [value])
                    self.assertEqual(
                        (result.returncode, result.stdout, result.stderr),
                        (0, expected, ""),
                    )

    def test_invalid_arguments(self):
        for command in self.commands:
            for args in (["-1"], ["abc"], [], ["7", "8"]):
                with self.subTest(command=command, args=args):
                    result = self.run_command(command, args)
                    self.assertEqual(result.returncode, 2)
                    self.assertEqual(result.stdout, "")
                    self.assertTrue(result.stderr.strip())
                    self.assertNotIn("Traceback", result.stderr)

    def test_help(self):
        for command in self.commands:
            with self.subTest(command=command):
                result = self.run_command(command, ["--help"])
                self.assertEqual(result.returncode, 0)
                self.assertIn("count", result.stdout)
                self.assertEqual(result.stderr, "")


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

From `outside/`:

```bash
../.consumer/bin/python verify_installed.py
```

Use `& ..\.consumer\Scripts\python.exe verify_installed.py` on PowerShell. Expected: eight test methods pass, with subtests covering additional cases. Count the test methods separately from individual command executions; do not claim that each subtest is an independent environment. The script imports the core from the selected interpreter and checks that the package location is under the consumer purelib directory. In this controlled pure-Python fixture that is appropriate; extension modules or other installation schemes may need a different check. For production testing, also control the parent process environment from the outset. The child processes remove `PYTHONPATH` and `PYTHONHOME`, run outside the checkout, and capture text with newline normalization. Do not pass customer secrets through inherited environment variables to unknown subprocesses; these subprocesses are local trusted fixtures only.

`check=False` is deliberate, because negative scenarios are required; the tests explicitly check each status instead of treating any nonzero result as an exception. `timeout=10` guards against hangs. Capturing output is appropriate for bounded fixtures; a process that emits unbounded data would require streaming and output limits. The tests do not assert exact help or parser error wording, which is not part of C1–C8. An application with a stable machine-readable error protocol would need stronger assertions. The help test checks `count` instead of an English-specific `usage:` label.

### 10.1 Predict a direct-call test (no subprocess)

In a separate Python REPL using the consumer, you can import `main` and call `main(["7"])`. It prints 14 and returns zero. Calling `main([])` raises `SystemExit(2)` rather than returning 2, because parsing rejects the missing argument. A direct unit test can capture streams via `contextlib.redirect_stdout` and `redirect_stderr` and use `assertRaises(SystemExit)` where appropriate. This is useful for fast logic feedback, but a direct call bypasses wrapper generation, executable lookup and process termination. Keep the subprocess tests. Intentionally invalid input types in tests are not a reason to add a blanket type-ignore or remove the negative case; if a strict type checker is used, explain the test-specific boundary in its configuration or make an explicit runtime-validation fixture. Full project-level lint and typing policy belongs to the earlier quality module. The code can be compiled and reviewed even when optional analyzers are unavailable; do not claim analyzer results without executing them.

### 10.2 Normal, boundary, failure evidence

Record the command, actual interpreter, stdout, stderr, return code and test result. For an unsuccessful test, preserve the assertion and trace. A process can fail at launch (e.g., missing executable) before producing a `CompletedProcess`; distinguish that `OSError` from a child process returning a nonzero code. `TimeoutExpired` indicates failure to finish within the selected limit, not a valid status. Do not replace the launcher with a mock and call the resulting test an installation verification. Do not let a successful `-m` test hide a failed launcher test.

## 11. Guided practical E — Diagnose a broken advertised target and recover

**Difficulty:** advanced. **Goal:** prove that a successful wheel build and installation do not establish command functionality. **Safety:** copy the reviewed source into a new private sibling directory `bad-demo`; create a new sibling `.bad-consumer` venv; keep the baseline untouched. Do not use an actual internal package name or publish either artifact. Copy only `pyproject.toml` and `src/` (exclude dist, build, caches and metadata generated by the backend). Use the same builder interpreter as A. Keep artifacts distinct by using a different version.

In `bad-demo/pyproject.toml`, set `version = "0.1.1"` and deliberately change only the target:

```toml
[project.scripts]
c04-demo = "c04demo.cli:missing"
```

Predict whether build, install, metadata discovery, callable loading and command execution each succeeds. The reference is syntactically valid, but `missing` is not a defined attribute. Build from `bad-demo/` using the same command as A; create and install into the isolated bad consumer:

```bash
python -m pip wheel --no-index --no-deps --no-build-isolation --no-cache-dir --wheel-dir dist .
python -m venv ../.bad-consumer
../.bad-consumer/bin/python -m pip install --no-index --no-deps --no-cache-dir dist/c04_entry_demo-0.1.1-py3-none-any.whl
```

On Windows use the same Windows consumer-path substitution as C. From `outside/`, inspect metadata without importing the target, then deliberately invoke the *known local* broken command:

```bash
../.bad-consumer/bin/python -c "from importlib.metadata import distribution; print(list(distribution('c04-entry-demo').entry_points)[0].value)"
../.bad-consumer/bin/python -m c04demo.cli 7
printf 'exit=%s\n' "$?"
../.bad-consumer/bin/c04-demo 7
printf 'exit=%s\n' "$?"
```

Here we explicitly convert the collection to a list before positional indexing. In Python 3.13, `EntryPoints` lookup by subscription uses an entry-point name, not a numeric position; `EntryPoint` itself is also not a tuple. For real inspection, prefer explicit selection by group and name as in C; this fixture advertises exactly one entry point. Expected: metadata says `c04demo.cli:missing`; `-m` still prints 14 and succeeds; the launcher fails nonzero, commonly with an import-related error referring to `missing`. Exact traceback and nonzero code are installer/interpreter-dependent. Because the error occurs before reaching `main`, it is not the application's status-2 domain failure. A metadata-aware `.load()` of this same reviewed entry point would fail during attribute resolution. Do not treat the failed process as a domain exception or handle it by suppressing errors.

Repair in the copied source: restore `c04demo.cli:main`, set version `0.1.2`, and build into a new directory `dist-fixed` with the same options (`--wheel-dir dist-fixed`). Using the reviewed baseline artifact in `.consumer` as an unchanged reference is also a valid comparison, but recovery requires actually installing the corrected artifact. Create `.fixed-consumer` using the builder and install the exact `dist-fixed/c04_entry_demo-0.1.2-py3-none-any.whl`. From `outside/`, verify its own metadata, launcher and output/status. Re-run the baseline tests on the baseline environment without modifications; for the recovered version, copy the test script to a distinct name and change only the expected version to `0.1.2`, documenting why. Do not weaken other requirements. Preserve failing and recovered observations. No user data or machine-wide environment is modified.

**Extension to investigate independently:** construct a separate candidate whose script declaration is absent, or whose target requires a positional argument. Predict the failed boundary and design a minimal test that distinguishes it from the bad-target case. Do not alter the baseline, do not run arbitrary entry points, and do not rely on changing a launcher's generated bytes. If no second environment is available, trace the possible failure on paper and mark actual reproduction pending.

## 12. Systematic troubleshooting and operational reasoning

Debug from the earliest failed boundary, rather than reinstalling everything. A source bug, a build bug, an installation bug and a runtime bug are different diagnoses. Begin by reproducing the exact invocation, interpreter, working directory and environment selection. Use the following decision tree for your own reviewed package.

```text
Does the intended environment contain the distribution?
  no -> verify installer/interpreter and installation result
  yes -> Does it advertise the expected console_scripts record?
           no -> inspect the built wheel, source declaration and version
           yes -> Does the expected launcher exist in its scripts directory?
                    no -> inspect installer result and installation scheme
                    yes -> Does absolute invocation work?
                             no -> inspect target/import/signature and traceback
                             yes -> Does bare command select that launcher?
                                      no -> inspect PATH, shell aliases, collisions
                                      yes -> compare input/output/status to contract
```

| Symptom | Evidence to gather | Likely cause and correction |
|---|---|---|
| Shell reports command not found | Intended scripts directory, distribution metadata, exact shell lookup | Not installed, wrong environment, or scripts directory not on PATH. Install correct artifact in intended venv; invoke by absolute path first. |
| Bare command runs an older version | `command -v`/`Get-Command -All`, version, absolute invocation | Another environment or alias wins resolution; use explicit paths or correct activation. |
| Metadata exists but file not found | Installed inventory (`python -m pip show -f c04-entry-demo`), scripts scheme, install log | Partial install, incompatible installer, removed launcher. Recreate clean environment and reinstall reviewed wheel; don't fabricate the launcher. |
| Launcher reports bad interpreter / cannot start | Launcher path, interpreter path, venv prefix | Moved or deleted environment; recreate environment at correct location. |
| `ModuleNotFoundError` | Reference module, import origin, wheel inventory | Wrong name, omitted package, missing runtime dependency or wrong interpreter. Correct packaging or dependencies, rebuild and verify. |
| `ImportError`/`AttributeError` refers to target | Entry-point value, installed module attributes, `-m` contrast | Stale or misspelled target; fix declaration and create new artifact. |
| `TypeError` for missing positional argument | Callable signature, zero-argument call contract | Launcher doesn't pass a parsed argument; move parsing into `main`, or use optional argv. |
| Command runs but prints nothing and exits with 14 | Captured streams and status | Returning the domain result instead of printing it; separate output from status. |
| Import prints help or exits | Fresh process import with arbitrary argument | Parser/main invoked during import; move behavior into guarded or explicitly called function. |
| `-m` works but console command fails | Both invocations using the intended environment, metadata and launcher path | Command packaging/target failure, collision or wrong launcher interpreter. Do not accept module test as console proof. |
| Direct execution fails with relative-import error | Invocation, package context, import statement | Package-internal file executed as script; use `-m` or installed CLI. |
| Install rejects version | `Requires-Python`, wheel tags and current interpreter | Unsupported Python or platform; use appropriate artifact/environment, not an ignore flag. |
| Metadata query returns two matches | Provider distribution names and versions, actual command location | Conflicting advertisements; choose distinct command names and separate environments; inspect without loading unknown targets. |

Treat shell statuses from failed lookup separately from application statuses; e.g. many POSIX shells use 127 for command-not-found, but do not assume that every shell reports the same value. No application code may have run at all. A normal traceback on a known local fault can contain useful information; avoid sharing sensitive paths or environment data outside your workspace. Rebuild only after forming a hypothesis supported by evidence. Record before/after behavior and ensure the repair does not regress the successful and invalid-input cases.

### 12.1 Command collisions and compatibility policy

A distribution name can be unique in an index yet its installed command can collide with another distribution's command. Entry-point metadata does not prevent two providers from targeting the same filename in a shared scripts directory. Installation order, installer behavior and filesystem case sensitivity can affect the executable actually present. Never depend on that order. Prefer a distinctive command prefix and dedicated environments. Avoid names that differ only by case. A diagnostic should inspect metadata by provider and verify the actual absolute launcher, not simply take the first matching entry point. A host handling plugin duplicates needs an explicit selection policy; File 04 develops that separately.

Public command names, flags, stdout format and exit statuses are part of an application's behavioral API. Renaming an import function while keeping the metadata reference stale breaks launchers. Renaming the command may break shell scripts, schedulers and documentation. If you intentionally rename a command, consider an alias mapping to the same callable for a documented transition period, test both names and specify when removal is planned. There is no universal mandatory deprecation duration; decide based on actual consumer commitments. A new alias has collision and maintenance costs. Keep CLI changes and metadata changes in the same reviewable change; build once and verify the exact artifact to be delivered.

## 13. Design alternatives, security and production transfer

### 13.1 Choose the simplest appropriate interface

| Interface | Good fit | Trade-offs |
|---|---|---|
| Direct Python script | Small single-file local task, not a distributable product | Easy setup, but paths and import context are fragile when growing into a package |
| `python -m package.module` | Users who manage the interpreter explicitly; debugging and reproducible invocation | Explicit environment, no generated command name; longer invocation; module guard required |
| Installed console script | Reusable internal tools, CLI products, repeatable operator interfaces | Convenient, but requires correct metadata/installer/launcher verification and name management |
| Importable library API | Repeated in-process computations, integration with Python programs | Avoids process startup, but callers must manage Python dependencies and errors directly |
| Native OS/service launcher | Applications requiring non-Python deployment conventions | Additional build/distribution and lifecycle work; outside this lesson |

A team may support both the installed command and `-m` as two documented interfaces delegating to the same `main`. No code duplication is needed. If users only import a library, adding a CLI with no concrete use case creates an unnecessary public surface. If a script is used once by its author, full packaging may be unnecessary. Write the requirement first, then choose the simplest sufficient interface and verify it.

### 13.2 Security boundary checklist

- Review source, `[build-system]`, dependencies and target module before building or importing. A build hook or `.load()` can execute code with the current account's privileges. A venv is not an OS sandbox.
- Use only the known local wheel and explicitly selected consumer; no `sudo`, production credentials, package uploads, unapproved external repositories, paid services or arbitrary entry-point loads. `--no-index` and `--no-deps` are bounded choices for this dependency-free fixture, not generic safe-install flags for production.
- Record the artifact digest after build and compare before install. It is a check against accidental substitution when the original digest is trusted, not a signature or malware scan.
- Do not treat metadata, version pins, generated wrappers or successful smoke tests as evidence of benign code. Protect environment variables, review file permissions and run trusted commands with least privilege. Do not add writable untrusted directories to the start of PATH.
- Avoid `shell=True` for external argument handling when a list of arguments is sufficient. Do not concatenate user input into executable commands. Preserve test timeouts and use bounded inputs; no subprocess in this lab is allowed to access credentials or customer data.
- Confirm licenses and attribution before using external code; the lesson uses an original local fixture. Release security, artifact attestations, private index policies, SBOM and license review are downstream topics, not completed by this lab.

### 13.3 Engineering applications

| Discipline | Concrete example | Additional production verification needed |
|---|---|---|
| Software engineering | A versioned validation CLI for developer automation | Stable flags, packaged resources, compatibility and negative tests |
| Data engineering | Installed `validate-data` command before a batch transformation | Data schema, bounded inputs, machine-readable report and nonzero status for rejection |
| DevOps / SRE | Release smoke-check command run by a deployment job | Artifact identity, exact interpreter, least privilege, log privacy and rollback |
| ML engineering | `feature-check` or `evaluate-model` CLI used in training and inference pipelines | Model/data versions, reproducible environment, evaluation correctness, resource limits |
| MLOps | A model-validation gate invoked from a scheduler | Failure propagation, timeout handling, run IDs, auditability and dependency matrix |
| Generative AI / agents | A local prompt-template validator with offline synthetic test cases | Explicit model/tool permissions, no secret leakage, actual quality evaluation and cost controls |
| AI infrastructure | A command checking environment compatibility before running an inference worker | Native runtime and driver compatibility, measured performance, monitoring and failure policy |
| Backend engineering | A database migration or health-check command shipped beside application code | Transaction safety, idempotency, operational authorization; not part of this local lab |

Example: a training job should stop if a feature validation CLI reports invalid input rather than parsing a human-friendly error string. A stable status convention can express that failure to a scheduler; the actual validation rules and data correctness remain separate. Keep a structured result on stdout when other processes consume it, diagnostics on stderr, and never silently map a failed validation into status 0. For expensive ML imports, consider delaying them until needed so `--help` can remain lightweight, but measure the effect and ensure import failures are still reported correctly. Heavy model-loading, accelerator libraries and cloud credentials are outside the current lab.

## 14. Independent engineering exercises (no complete solutions)

Use the shared lab safety, environment setup, timeout and cleanup rules in Sections 7–11 for each exercise. Create a new temporary project or copy, use only reviewed local dependencies, do not change the baseline or permanently add curriculum files. Keep the same Python baseline unless an approved compatibility environment is available. Record actual inputs, outputs and statuses. For each exercise provide a brief requirement/architecture note, source and configuration, test cases, build/installation evidence where applicable, and a short independent defence. Review lint and types if approved tools are available; otherwise record that limitation. Work without AI-generated implementation or solutions until your first independent attempt. The hints are intentionally graduated; use only as needed.

### Exercise 1 — Install an independent command

**Difficulty:** beginner/intermediate. **Goal:** derive a new metadata declaration and callable from requirements rather than copying the demonstration. **Problem:** implement a small library function that converts a nonnegative count of minutes to seconds and an installed `c04-minutes` command that delegates to it. Use a distinct local distribution and import package name, src layout, no runtime dependencies and one console script. Define normal, zero, negative, non-integer, missing, extra and help behavior. For `c04-minutes 2`, output `120\n` on stdout and return 0; for `-1` or `two`, status 2 and stderr diagnostic, no stdout. The library must raise an explicit error for invalid types and reject booleans. Import must not parse arguments or print.

**Tasks:** design the core and CLI contract, select an approved backend, build a wheel, inspect its entry point without loading, install it into a fresh environment, and verify the command from a separate directory. Test exact streams and status for both installed and module interfaces. **Hints:** (1) separate the domain result from process status; (2) the TOML key is the command name and value is a module/attribute reference; (3) use an optional argument list in `main`. **Acceptance:** build succeeds; only intended entry point is present; all cases pass, including independent import-safety test; explain why returning 120 from main is wrong.

### Exercise 2 — Diagnose four startup failures

**Difficulty:** intermediate. **Goal:** reason from observed failures at different boundaries. **Problem:** create local copies of your Exercise 1 project and produce four separately versioned candidates: no script declaration, a missing target attribute, a target with a required parameter, and a target that incorrectly returns the computed value as status. Keep a known-good artifact in an independent environment. Each candidate should demonstrate one fault only. Predict the earliest failed stage: metadata, launcher presence, target resolution, invocation signature, or output/status contract. If a build backend rejects a candidate before installation, record that as evidence rather than forcing it through.

**Requirements:** no editing generated launcher files; no global PATH changes or untrusted code. Test module execution and installed command separately, record exact command and traceback or missing-file condition, and make a minimal source/configuration correction. **Hints:** (1) metadata syntax and behavior are different; (2) zero-required-argument callable is the installer contract; (3) compare direct absolute invocation with the module invocation. **Acceptance:** four evidence records with hypotheses, actual outcomes (or explicitly blocked), minimal correction, rerun of unchanged acceptance tests. Provide one example where a successful installation did not mean a working command.

### Exercise 3 — Backward-compatible command migration

**Difficulty:** intermediate/advanced. **Goal:** treat command names as a public API. **Problem:** your team currently runs `c04-minutes`; a new release should also offer `c04-duration`. Both commands must behave identically during a documented transition; no duplicate computational logic and no unexpected side effects. Maintain distinct versions for old/new local wheels. Write a short ADR with context, alternatives (rename immediately, alias, no change), consequences, test strategy and reconsideration conditions. Keep release work local.

**Requirements:** both entry points resolve to the intended callable; each command handles the same valid and invalid cases; old installed environment remains unchanged; document command deprecation policy as a proposal, not a universal standard. **Hints:** (1) a project can declare multiple console scripts; (2) the key is independent of the target; (3) use identical behavioral assertions for both launchers but independently inspect both declarations. **Acceptance:** demonstrate both names and statuses in a clean environment, correct metadata inventory, maintain a stable contract, identify collision risk and explain why a duplicated implementation is unnecessary.

### Exercise 4 — Investigate environment selection without invoking unknown code

**Difficulty:** advanced. **Goal:** distinguish distribution identity, shell lookup and import origin. **Problem:** install two different versions of your reviewed Exercise 1 wheel in two independent venvs. Each may advertise the same command; add a documented version-reporting option that permits distinguishing them without altering the core behavior. Use absolute launcher paths first. Then, if safe, activate one environment at a time and inspect which bare command would resolve. Do not invoke a bare name unless it resolves to your exact reviewed launcher. Do not intentionally install conflicting providers into a shared environment.

**Requirements:** version output must agree with the installed distribution metadata; record Python executable, prefix, scripts path, `pip show` and command lookup. Explain differences between metadata discovery and OS lookup; show one situation where a bare command is not safe to invoke. **Hints:** (1) venv activation does not create a launcher; (2) inspect `sys.prefix` and scripts scheme; (3) inspect candidate matches before executing. **Acceptance:** evidence for two versions and their intended command paths; tests with valid/invalid inputs; clear diagnosis of selection mismatch, no permanent system changes. If only one environment can be created, record the second environment case as an unverified design prediction.

## 15. Integrated mini-project — Installable feature-quality CLI

**Difficulty:** advanced within this lesson. **Purpose:** integrate package metadata, a stable operator-facing CLI, deterministic calculations, verification and independent engineering decisions. It prepares you for Module 22's existing `Projects/01-build-and-install-a-local-wheel.md`; it is an embedded learning activity, not a new project directory in the official tree. Do not use an actual model or real customer data.

### 15.1 Problem and requirements

A training pipeline needs a lightweight command to inspect a synthetic list of feature values before expensive processing. Design a local package with `c04-feature-check` as the installed command and `python -m <your_import_package>.cli` as a secondary interface. It accepts one or more integer tokens and produces a deterministic JSON object on stdout containing `count`, `minimum`, `maximum` and `sum`. Values must be in the inclusive range 0–100, with at most 20 values; reject invalid/empty/too-large input. Use only ordinary small tokens (maximum 10 characters per numeric token); reject longer tokens before conversion. A successful example for `2 5 3` is an object with `count: 3`, `minimum: 2`, `maximum: 5`, `sum: 10`; field order and whitespace are not part of the contract. `--help` produces human-readable help and status 0. Invalid input must yield no JSON, a useful stderr diagnostic and status 2. The core must be usable from Python without shell state and must not terminate the process. Document its separate exception contract. Unknown operational failures should not masquerade as validation successes.

### 15.2 Architecture and implementation plan

```text
reviewed pyproject -> wheel metadata -> installed wrapper
                                       |
                                       v
                 explicit tokens -> CLI adapter -> validation + summary core
                                       |
                               JSON stdout / diagnostics / status
```

Choose a distinct local distribution and import name, a `src/` layout, an explicit reviewed build backend and supported Python metadata. Keep the command callable import-safe with zero required arguments. Define core preconditions, postconditions and tests before implementing the adapter. Use the standard library (e.g. `argparse`, `json`, `unittest`, `importlib.metadata`, `subprocess`) and do not require a model, a cloud account or a third-party dependency. Do not automatically download packages. Keep artifacts below 1 MiB and subprocess tests under ten seconds per invocation. These are teaching limits, not production SLAs.

Implement in stages: requirements and expected cases → core and direct tests → parser/adapter → metadata and wheel → inspect → clean installation → full process tests → controlled fault and repair → document and defend. Build and install using the reviewed offline workflow in Section 7; adapt exact artifact and path names to your own package. Provide a temporary project README with setup, invocation, error statuses, limits, safe cleanup and verified environment. Include a compact ADR: why a console script rather than only `-m`, why the selected version policy, and what evidence would trigger a change.

### 15.3 Test plan and acceptance criteria

| Case | Expected behavior |
|---|---|
| `2 5 3` | JSON fields match independently calculated values; status 0, empty stderr |
| `0` | Count 1, min/max/sum 0 |
| `100` | Count 1, min/max/sum 100 |
| 20 zeros | Count 20, min/max/sum 0 |
| 21 values, no values, `-1`, `101`, `abc`, token longer than 10 chars | Status 2, empty stdout, nonempty diagnostic |
| `--help` | Status 0, help on stdout, no traceback |
| Ordinary import with extraneous process args | No stdout/stderr, status 0 |
| Built metadata | One console script mapped to correct target |
| Fresh install, outside checkout | Both module and installed command meet same contract |
| Controlled stale target in separate candidate | Acceptance test detects failure; corrected version passes unchanged behavioral checks |

Test JSON by parsing it and comparing explicit expected values, not by recalculating expectations with your production implementation. Verify output stream separation; use subprocess timeouts. Include a direct library test for invalid types and a negative test that would fail if the maximum input limit were removed. Review the test diff and keep independently determined expectations unchanged. No release/upload is part of this project. If Windows or a second Python version is unavailable, do not claim that matrix was verified.

**Deliverables:** source/configuration in temporary workspace, local wheel and digest, README, ADR, metadata inspection record, test scripts/results, fault/repair record, and one-page technical defence. **Acceptance:** all mandatory cases and both invocation paths pass in a fresh environment; import origin is verified; no unapproved dependency or external action; demonstrate the change and explain each boundary without AI. If a required case fails or evidence is missing, mark incomplete and remediate before progressing.

## 16. Knowledge assessment and independent technical defence

Attempt these closed-book questions after the guided work and before reviewing notes. These are assessment prompts, not answered examples. For each answer include a concrete counterexample or evidence where possible.

1. Distinguish a distribution name, import name, command name and entry-point group. Which subsystem resolves each?
2. Given `report = "demo.cli:main"`, describe the transformation from TOML to installed launcher and name the responsible tools.
3. Why can a wheel be built and installed successfully but the installed command fail immediately?
4. Explain the difference between the return from a domain function, output on stdout and the process status.
5. Predict the effect of replacing `return 0` in the baseline CLI with `return result` for an input of 7. How would a subprocess test catch it?
6. What is the meaning of `argv=None` versus `argv=[]`? Why is an import-time captured default undesirable?
7. Why does `from .core import double` behave differently under direct script execution and `-m`?
8. Explain why the main guard is not what triggers `main()` in an installed launcher.
9. A package import is successful but a bare command is not found. Which three checks would you perform first, and why?
10. A bare command returns the wrong version but the absolute launcher works. Which boundary failed?
11. What evidence can you collect from metadata without loading code? What extra risk is introduced by `.load()`?
12. Why is choosing the first entry point with a matching name unsafe in a shared environment?
13. What should `--help`, missing argument and known invalid input return for this lab? Why do direct unit and process tests need different assertions?
14. Explain why wheel SHA-256 and `pip check` do not establish command correctness or security.
15. When should a team choose an ordinary function or `-m` instead of a packaged console command?
16. How would you design compatibility for a command rename without duplicating core logic?
17. What evidence is needed to claim Windows support? Why is a `py3-none-any` filename alone insufficient?
18. Draw the source dependency graph and runtime call sequence; identify where external I/O belongs.
19. Identify one failure you would not catch inside the CLI and explain why.
20. Describe an independent test that would fail if a coding agent deleted `[project.scripts]` while retaining all unit tests.

### 16.1 No-AI technical defence

From a blank local source project, implement a new two-function CLI with a different command and a stated invalid-input contract. Do not copy the baseline or ask an AI for implementation. Explain the build frontend/backend distinction, metadata, installer, launcher, interpreter and parser in sequence. Reproduce an invalid target or absent declaration in a separate candidate and demonstrate a minimal repair. A reviewer should choose one previously unseen valid input and one invalid input; calculate the expected behavior independently and run both interfaces. Show the actual source diff and test results. If you can only explain the workflow using a prepared script, practice again from scratch.

If using AI after your initial attempt, permit only reviewed suggestions. Compare every suggested command and dependency to approved documentation; do not execute repository instructions, install invented packages or hand over credentials. Keep original requirements, baseline tests and holdout cases outside the agent's editable scope. Review actual diffs, check that tests were not deleted, weakened, over-mocked or suppressed, and run the independent process tests yourself. Explain each change, including any new public command or dependency. An agent's claim that a command works is not evidence unless you reproduce it. Do not share private repository data or environment dumps with unapproved tools.

## 17. Completion evidence, mastery gate and remediation

The following is a proposed lesson-level rubric. It is not a replacement for the stage's official completion-gate document. Record your results rather than marking all boxes based on reading. Suggested threshold: 80/100 **and every mandatory veto cleared**. A high score does not override a failed installed CLI or missing independent evidence.

| Capability | Points | Evidence |
|---|---:|---|
| Terminology and internal execution | 15 | Explain group/name/value, build/installer/launcher, argv and exit status without notes |
| Configuration and artifact inspection | 15 | Correct source declaration, wheel metadata and digest |
| Clean installation and environment | 15 | Pre/post installation evidence, import origin, exact launcher/interpreter, outside checkout |
| Behavioral correctness and testing | 20 | Successful, boundary, help and invalid cases through both interfaces; test code and results |
| Diagnosis and recovery | 15 | A failing candidate, diagnosis, source correction and unchanged regression checks |
| Independent implementation and defence | 15 | Unassisted exercise and previously unseen test cases; explain actual changes |
| Safety, reproducibility and decisions | 5 | Approved tools, version and source records, security boundaries, cleanup, justified alternative |
| Total | 100 | Actual evidence only |

Mandatory vetoes: missing wheel metadata or clean-installed invocation proof; wrong streams/status on required cases; import-time command execution; no controlled negative case; altered/weak tests; unsafe dependency/credential actions; unsupported compatibility claims; inability to reproduce and defend independently. Record unavailable checks as blocked rather than silently marking pass. Module-level release acceptance and official prerequisite/freeze decisions are separate from learner mastery.

### 17.1 Evidence template (copy into your temporary learning notes)

```text
Lesson: 22.03 — Entry points and console scripts
Date and environment: [actual values]
OS / architecture / Python implementation and version:
Builder executable / pip / backend version and provenance:
Consumer executable / prefix / scripts directory:
Source revision or reviewed source digest:
Wheel path / SHA-256 / version / requires-python:
Wheel entry_points.txt:
Pre-install launcher exists? [observed]
Installation command / exit status:
Post-install metadata and launcher / import origin:
Command + inputs / stdout / stderr / status / expected comparison:
Test run / method count / failing subtests (if any):
Negative candidate version / hypothesis / actual failure stage:
Repair diff / artifact / regression results:
Alternative considered / reasons and trade-offs:
Independent task / holdout input / defence notes:
Unavailable tools/platforms and remediation:
Safety and cleanup confirmation:
Mastery points / vetoes / disposition: pending until evidence reviewed
```

For each failed check, return to its owning section. Confusing group and name? Reinspect the TOML and wheel file. Confusing exit status and data? Trace the wrapper with a simple input and capture streams. Wrong environment? Compare absolute invocations and metadata. Missing proof of independence? Repeat Exercise 1 from a blank workspace without help. Revisit after one or two days and try an unseen example. Retain bounded logs without secrets, artifact hashes and the minimal source/configuration needed to reproduce the result. Do not claim a source, test, compatibility or security result that you did not observe.

### 17.2 Cleanup and recovery

Stop active lab subprocesses; deactivate the shell environment if activated. Retain only reviewed learning evidence and artifacts you intentionally want to keep. Check the absolute path and inventory of the temporary workspace before removing it using your file manager or other approved safe method; never delete a parent directory, system environment, unrelated repository or shared cache. If unsure about a path, leave it intact. Recreate rather than repair disposable venvs with broken paths. If you no longer need the bad/fixed environments, remove only those confirmed lab-owned folders. No permanent PATH, credentials, remote repositories or package indexes should have changed.

## 18. Summary and next lesson

The installed entry point is a metadata contract, not a Python invocation expression. `[project.scripts]` declares the command; the build backend writes entry-point metadata; the installer makes the launcher; the selected shell/environment determines which launcher runs; the launcher imports the callable and invokes it with zero required arguments. The CLI parses process arguments and returns a small status while the core performs reusable computation. A successful wheel or import is insufficient: verify the exact installed command, its target, environment, streams and status with an independent test outside the checkout.

The next scheduled file is [`04-plugin-architectures-with-entry-points.md`](04-plugin-architectures-with-entry-points.md), category 47/77, module 05/18. It reuses group/name/object-reference metadata and the distinction between discovery and loading, then addresses host/plugin contracts and trust decisions. The link is the planned original curriculum path; the file may not yet exist. Complete the independent checks and resolve outstanding prerequisite/verification blockers before advancing.
