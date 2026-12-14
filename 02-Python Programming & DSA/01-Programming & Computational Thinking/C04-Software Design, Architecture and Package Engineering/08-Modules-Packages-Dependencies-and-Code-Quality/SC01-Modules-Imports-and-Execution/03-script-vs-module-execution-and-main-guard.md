# 03 — Script vs Module Execution and the Main Guard

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `08-Modules-Packages-Dependencies-and-Code-Quality/`  
**Subcategory:** `SC01-Modules-Imports-and-Execution/`  
**File:** `03-script-vs-module-execution-and-main-guard.md`  
**Sequence:** Category 03/77 · Module 03/19  
**Teaching baseline:** Python 3.13 (CPython for interpreter command demonstrations)  
**Level:** Beginner → intermediate → applied engineering  
**Suggested study time:** 4–5 hours, plus independent mini-project and remediation.

## 1. Purpose and learning objectives

You now know how to write reusable functions, import modules, understand module namespaces and diagnose import paths and circular dependencies. The next problem is making the *same code* usable in two different ways: as a library that other Python code can import and as an application that a person or automation system can start.

Suppose you write a feature-calculation function for a machine learning experiment. You also want to run it from the terminal. If importing the function automatically starts the experiment, parses terminal arguments, loads a large model, or writes a file, your inference service and tests can fail merely by importing it. Conversely, a module that imports correctly might fail when launched by its file path because it has lost its package context.

This lesson teaches you to deliberately choose an execution entry point, preserve reusable logic, and verify the difference between importing code and starting a program. This is the final lesson in SC01 and prepares you to organize an installable Python project in File 04.

After completing this lesson independently, you should be able to:

- Distinguish direct source-file execution, `python -m` module execution, package execution, normal imports, and installed console commands.
- Predict when Python executes module-level statements and when a function body executes.
- Explain `__name__`, `__main__`, `__package__`, `__spec__`, `__file__`, `sys.argv` and the relevant differences in `sys.path`.
- Use the main guard correctly, including the distinction between guarding a call and guarding a definition.
- Demonstrate why a package-relative import may work with `-m` but fail during direct file execution.
- Design a small `main()` function that owns command-line interaction and delegates computation to import-safe functions.
- Use return values, stdout, stderr and exit status as separate observable contracts.
- Write tests that detect unwanted import-time behavior in a fresh interpreter, including a deliberate regression.
- Select an execution mode based on the project structure, operational requirements and alternatives rather than memorizing a command.
- Explain and defend your code and evidence without AI assistance.

## 2. Prerequisites, learning sequence and scope

| Prerequisite | Readiness check | Remediation if needed |
|---|---|---|
| [File 01 — Imports, Modules and Main](01-imports-modules-and-main.md) | What executes when a module is imported? What does a repeated ordinary import normally reuse? | Re-create the two-file calculator and inspect `sys.modules`. |
| [File 02 — Absolute and Relative Imports, Module Search Path and Circular Imports](02-absolute-relative-imports-module-search-path-and-circular-imports.md) | Explain `from .core import count`, package context and a missing parent package. | Draw the package tree, reproduce the import failure and inspect the module origin. |
| C01 Module 04: functions, scopes, return values, pure functions | What is the difference between defining `main` and calling `main()`? | Trace a function definition and a function call with two different arguments. |
| C02 Module 06: exceptions | Read a traceback and distinguish a failing import from a bad input. | Repeat the exception and traceback exercises. |
| C02 Module 07: paths, CLI, argparse, stdout/stderr and exit codes | Locate your current directory and explain why a returned integer is not automatically a process exit status. | Revisit CLI streams and exit codes. |
| Computer Fundamentals: terminal, processes, filesystem | Explain why two invocations of Python normally have independent memory. | Revisit process lifecycle and terminal navigation. |

No advanced typing, OOP, third-party library, package installation or build tool is required. Use a small local project and synthetic data. If you cannot explain a prerequisite, remediate that gap before attempting the dependent lab.

**Learning method:** Predict → inspect execution metadata → run small examples → reproduce a failure → repair its cause → test success and failure → complete independent exercises → defend your solution. Do not copy independent exercise answers from AI or a previous project. Record expected results before executing. Revisit a fresh variation after one or two days.

**Technical ownership:** File 02 owns detailed discovery, caching and circular imports. [File 04](../SC02-Project-Layout-Environments-and-Dependency-Management/04-project-layout-and-package-structure.md) owns flat and `src/` layouts, installation awareness and package structure. Files 05–08 own dependency and environment workflows. Module 09 owns full testing methodology; Module 16 owns deeper architectural design; Module 22 owns built distributions and actual installed entry-point workflows; C07 owns deeper runtime implementation. Here we use only the parts needed for execution reasoning. The module project, [Reproducible Python CLI Package](../Projects/01-reproducible-python-cli-package.md), will integrate these capabilities later.

## 3. Fundamentals: what is actually being executed?

### 3.1 The vocabulary

| Term | Meaning | Example |
|---|---|---|
| Script | Code invoked to carry out a task, often by its filename. | `python hello.py` |
| Module | A Python execution and namespace unit, often represented by a source file. | `demo.cli` |
| Package | An importable module capable of containing submodules. | `demo` |
| Entry point (general meaning) | Where an application begins its user-requested work. | `main()` called by a launcher |
| Installed console-script entry point | Packaging metadata mapping a shell command to an importable callable. | `demo-count = "demo.cli:main"` |
| Namespace | Mapping of names to objects in a particular context. | A module's global names |
| Top-level code | Statements outside function/class bodies, executed while the module is initialized or run. | `print("starting")` at indentation level zero |
| Execution context | Information about how and under which name the code is running. | `__name__ == "__main__"` |
| Side effect | An observable action beyond simply returning a value. | Printing, reading a file, changing state |
| Working directory (CWD) | The process's current directory, used for relative filesystem paths. | `/work/demo-lab` |
| Exit status | Integer result reported to the launching process when the program terminates. | `0` for success; `2` for a CLI usage error |

The same source file can play different roles. A file is not permanently classified as a script merely because its filename ends in `.py`. Consider a calculator whose functions may be called from a notebook or whose CLI may be launched from a terminal. The *invocation* determines how its top-level namespace is established.

### 3.2 Definition, import and call are different operations

```text
Source file
    |
    +-- imported --> execute initialization --> bind module/function name
    |                                                 |
    |                                      caller chooses when to call
    |
    +-- run as program --> execute initialization --> guarded startup
```

Importing is not reading code as inert text. Python executes the module's top-level statements on ordinary first import. A `def` statement creates and binds a function; the function body normally waits for a call. However, default argument expressions and decorators can run while defining a function, and a class body executes when defining the class. Guarding only the startup call therefore does not magically remove all import-time effects.

### 3.3 First mental model: ask three questions

1. **Discovery:** Is Python being asked to open a filesystem path or resolve an importable name?
2. **Identity:** Which module namespace and package metadata will the code receive?
3. **Startup:** Which code explicitly calls the application function, and what observable result does it produce?

These questions are distinct. A module can have a valid name and still start undesired work; it can be import-safe and still fail when directly executed with a relative import.

## 4. Direct script execution and the `__main__` name

### 4.1 Prepare a disposable workspace

All labs use a new directory that does not contain existing source files or customer data. Create an empty folder called `c04-08-03-lab` in a location you control; open a terminal there. Use `python --version` and `python -c "import sys; print(sys.executable)"`. If the selected command is not Python 3.13, use the appropriate installed interpreter (`python3` on some POSIX systems, `py -3.13` on Windows if the launcher exists). Replace `python` consistently in later commands. Do not install software or change a system interpreter merely to complete the exercise. Record any version difference.

Commands in this lesson are for a normal shell, with paths relative to the stated workspace. `mkdir demo` creates a directory; create the source files with your editor. On POSIX `pwd` displays your working directory, and in PowerShell `Get-Location` does. In either shell, `cd` changes the working directory. Never overwrite existing files to reproduce a lab. Keep all data synthetic. Do not run any commands against a production repository.

### 4.2 Guided demonstration A — an unguarded script

**Objective:** Observe the same source executed under two different names. **Difficulty:** Beginner. **Requirements:** Python 3.13, standard library only, local workspace. Create this intentionally noisy demonstration:

```python
# file: hello.py
print("initializing:", __name__)


def greet(person):
    return f"Hello, {person}!"


print(greet("Engineer"))
```

Before running, predict the two output lines for both commands:

```text
python hello.py
python -c "import hello"
```

Expected direct run:

```text
initializing: __main__
Hello, Engineer!
```

Expected ordinary import:

```text
initializing: hello
Hello, Engineer!
```

Direct file execution tells the interpreter to open the file and execute its code in the top-level program namespace. Python uses the special name `__main__` for that environment. `python -c` executes the quoted Python statements as top-level code; the `hello` module imported by those statements gets its own ordinary module name. The greeting is printed in both cases because the final `print` is unconditional.

`__main__` is a string value assigned to `__name__`, not a function, a filename requirement or a Python keyword. The name of your file can be `hello.py`, `train.py` or `report.py`; when run as the main program, its `__name__` is `"__main__"`. Python does not automatically seek or invoke a function named `main`. Interactive sessions and code supplied through `-c` or standard input also have a main namespace. `import __main__` accesses the current top-level environment, not an instruction to discover or launch a package’s `__main__.py`.

### 4.3 Guided correction — make the greeting reusable

Create a second file (leave the intentionally noisy original for comparison):

```python
# file: guarded_hello.py
def greet(person):
    return f"Hello, {person}!"


def main():
    print(greet("Engineer"))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

```text
python guarded_hello.py
python -c "import guarded_hello"
python -c "from guarded_hello import greet; print(greet('Sovon'))"
```

Expected respectively: `Hello, Engineer!` followed by a newline, no output, and `Hello, Sovon!` followed by a newline. Each command should exit with status 0. Verify that the function exists when imported and remains usable. Changing the input to `""` returns `"Hello, !"`: this function has no nonempty-name validation contract. Do not invent one in the test.

Walk through the correction: Python defines `greet` and `main` regardless of the mode. The equality expression compares the current module's name with a particular string. During direct execution the condition is true; Python calls `main()`, prints once, returns zero and raises `SystemExit(0)`. During import, the condition is false and the function call is skipped. The caller of `greet` decides when to invoke it. The guard is an ordinary `if` statement, not special parser syntax.

**Independent variation:** Add a new greeting function that you can import without causing the old greeting to print. Record output and exit code in each mode. Deliberately add an unconditional `print` above the guard in a temporary copy; observe the extra output, then restore it. Hint: guarding a single call cannot prevent other top-level statements from running.

## 5. The main guard and program exit semantics

### 5.1 A disciplined entry point

```python
if __name__ == "__main__":
    raise SystemExit(main())
```

The previous code illustrates the typical form. `main()` is an ordinary function: give it a clear responsibility, a predictable interface, and as little hidden process state as practical. For a CLI, it normally reads arguments, validates the user request, calls reusable logic, presents results and returns an exit code. Keep core algorithms outside it so tests and other clients can invoke those algorithms without starting a CLI.

An equivalent launcher can use `import sys` and `sys.exit(main())`. Both raise `SystemExit`; in ordinary uncaught top-level execution, that exception ends the interpreter, subject to normal cleanup behavior. Do not call `sys.exit()` from every reusable function just because an input is invalid. Raise an appropriate exception or return a documented value and let the application boundary decide what to report. `SystemExit` inherits from `BaseException`, not `Exception`; catching it or calling `main()` directly is not the same as observing a terminated child process.

| Expression at the application boundary | Meaning in a normal Python process |
|---|---|
| `raise SystemExit(0)` | Successful termination |
| `raise SystemExit(2)` | Termination with status 2; commonly CLI usage error |
| `raise SystemExit(None)` | Successful termination |
| `raise SystemExit("failed")` | Failure message on stderr and status 1 |
| `main()` without using its return value | A returned integer is discarded; it does not by itself set process exit status |
| `return 0` inside `main()` | Returns an integer to the caller, not necessarily the OS |

Use small nonnegative documented exit codes for portability; large or negative values can be represented differently by platforms and shells. The shell may also report a signal termination differently from normal application exit. Do not try to assign a universal meaning to all possible exit codes.

### 5.2 Guided observation — a return value is not an exit status

Run each command separately and capture the shell status immediately. For Bash or a similar POSIX shell run `echo $?`; for PowerShell use `$LASTEXITCODE`; in cmd.exe use `echo %ERRORLEVEL%`. A successful intervening command can overwrite the status you wanted to record.

```text
python -c "def main(): return 2
main()"
```

Some shells handle multi-line arguments differently. For a portable one-line equivalent use:

```text
python -c "main = lambda: 2; main()"
python -c "main = lambda: 2; raise SystemExit(main())"
python -c "raise SystemExit('failed')"
```

For the three one-line commands, the expected statuses are 0, 2 and 1. Only the last emits `failed` on stderr. The lambda is merely a compact no-argument function for this demonstration; prefer a named `def main()` in real CLI source code. This lab is not asking you to use lambda for an application entry point.

### 5.3 Common incorrectly placed guards

| Mistake | Consequence | Correction |
|---|---|---|
| `if __name__ == "main":` | Ordinary direct run does not satisfy the condition. | Compare to `"__main__"` (two underscores on each side). |
| `if __name__ == "__main__": main` | Refers to the function without calling it. | Use `main()` and handle its return value. |
| Put reusable definitions inside the guard. | They are absent during ordinary import. | Define reusable functions outside the guard. |
| Call `main()` unconditionally before the guard. | Import starts the program; direct run may start twice. | Remove unconditional startup. |
| Put a large program in the guarded block. | More code runs in module globals and is difficult to reuse or test. | Move startup into a short function. |
| Assume the guard makes imported code trustworthy. | Other top-level expressions and imported dependencies still execute. | Review code and control its execution environment. |

## 6. Module execution with `python -m` and metadata

### 6.1 Why `-m` exists

`python path/to/file.py` names a filesystem target. `python -m demo.cli` names an importable module. Python locates the latter using its normal import machinery, loads parent package context as needed, then runs the target's code in the main namespace rather than initializing it as an ordinary imported `demo.cli` module. Supply dotted names without `.py`, without a slash and without a leading relative-import dot. The target must be discoverable by the selected interpreter. Not every built-in or extension module can be executed with `-m`.

```text
python demo/cli.py                 python -m demo.cli
         |                                    |
  open specified source file          resolve import name demo.cli
         |                                    |
  set up __main__ namespace           initialize parent package as needed
  without normal package spec                 |
         |                            set up __main__ namespace
         |                            with target module spec
         +--------------------+---------------+
                              |
                       execute module code
                              |
                      guarded main() call
```

This diagram is for direct Python source files and ordinary package modules. Executing a directory or ZIP archive containing `__main__.py` follows separate rules; do not generalize direct source-file metadata to those cases.

### 6.2 Attributes to inspect, not manually change

| Attribute | What it tells you | Limitations |
|---|---|---|
| `__name__` | The active module namespace name. | `__main__` does not uniquely identify how the program was invoked. |
| `__package__` | Legacy package-context attribute, normally matching `__spec__.parent` when a spec is present. | May be `None` or an empty string for code without a containing package; Python 3.13 import resolution prefers `__spec__.parent`, with `__package__` only as a deprecated fallback. Do not set it manually as a routine repair. |
| `__spec__` | Import specification describing a module's identity and loading context. | `None` for ordinary direct source-file execution; not proof that the file is unimportable. |
| `__spec__.name` | Canonical import name when a spec is present. | Can differ from `__name__` under `-m`. |
| `__spec__.parent` | Parent package context recorded in the spec. | For a package spec, parent refers to the package itself. |
| `__file__` | Origin file attribute for many source-based modules. | Not all modules have it, and it need not be a normal filesystem path. |
| `sys.argv` | List of invocation arguments. | `argv[0]` differs between modes; do not hard-code an absolute filename from it. |
| `sys.path` | Search entries for path-based imports. | Not a list of all finders; `sys.path[0]` depends on invocation and startup options. |

Python 3.13 still sets the `__package__` attribute in these experiments; its use as an import-resolution fallback is deprecated, and the 3.13 data model documents removal from import-system use in 3.15. The probe deliberately reads it on the stated 3.13 baseline. For new diagnostic code that also runs on newer versions, use `getattr(module, "__package__", None)` when inspecting a module object or `globals().get("__package__")` in its body, and prefer `__spec__.parent` when a spec is present. Do not write code that relies on manually modifying legacy metadata. Inspect `__spec__` safely with a `None` check. Do not confuse `__file__` with the working directory.

### 6.3 Guided demonstration B — inspect the same source in three contexts

**Objective:** Record actual execution metadata, streams and status for direct execution, module execution and importing. **Difficulty:** Intermediate. **Prerequisite:** File 02. **Tools:** Python standard library and a local editor. Create this tree inside your empty workspace (retain earlier files):

```text
c04-08-03-lab/
├── hello.py
├── guarded_hello.py
└── demo/
    ├── __init__.py
    └── probe.py
```

```python
# file: demo/__init__.py
"""A small package for execution-context experiments."""
```

```python
# file: demo/probe.py
import sys
from pathlib import Path


def show_context():
    print("name:", __name__)
    print("package:", repr(__package__))
    print("spec name:", None if __spec__ is None else __spec__.name)
    print("spec parent:", None if __spec__ is None else repr(__spec__.parent))
    print("file:", __file__)
    print("cwd:", Path.cwd())
    print("path0:", repr(sys.path[0]) if sys.path else "<empty>")
    print("argv:", sys.argv)


def main():
    show_context()
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

From the **workspace root**, run the four commands:

```text
python demo/probe.py sample
python -m demo.probe sample
python -c "import demo.probe"
python -c "import demo.probe as probe; probe.show_context()" sample
```

Expected behavior under ordinary CPython 3.13 startup with no interfering environment settings:

| Observation | Direct source file | `-m demo.probe` | Import via `-c` then explicit `show_context()` |
|---|---|---|---|
| `__name__` | `__main__` | `__main__` | `demo.probe` |
| `repr(__package__)` | `None` | `'demo'` | `'demo'` |
| `__spec__` | `None` | Present | Present |
| Spec name | `None` | `demo.probe` | `demo.probe` |
| Spec parent | `None` | `'demo'` | `'demo'` |
| `__file__` | Path to `demo/probe.py` | Path to same file | Path to same file |
| CWD | Workspace root | Workspace root | Workspace root |
| First path entry | Directory `demo` | Workspace root | `''` (represents current directory) |
| `argv[0]` | `demo/probe.py` as supplied | Resolved module file path | `-c` |
| `argv[1:]` | `['sample']` | `['sample']` | `['sample']` |
| Exit status | 0 | 0 | 0 |

The third command, import alone, is expected to emit nothing and exit successfully. The fourth calls `show_context()` explicitly; the output is from that call, not from importing. Exact path strings, separators and interpreter-specific formatting depend on your environment; compare their meaning, not a copied absolute path. CPython's `-P`, `-I`, `PYTHONSAFEPATH`, environment variables and startup customization can change the initial search path. Inspect them when comparing different environments.

**Trace:** In the direct case Python did not need to import the parent package to locate `probe.py`. In the `-m` case the parent is part of module discovery; Python initializes it if needed and uses the resolved spec for `demo.probe`. In both runs, the guard is true. In ordinary import, `__name__` is the qualified module name; the guard is false. `show_context()` reads the current process state at the time of the call, not necessarily only values at import time.

**Evidence:** Record the exact command, interpreter path/version, current directory, complete stdout/stderr, exit status, file origin, package and spec attributes. Include the silent import as a separate observation. Write two sentences explaining the observed difference. An unexpected output or status is a debugging task, not a reason to change the expected value.

### 6.4 A deeper implication: the same file can produce two module identities

An execution via `-m` usually creates main-module state under `sys.modules["__main__"]`; it is not automatically an alias under the normal module name. If the running code imports its own canonical name, its top-level definitions can be executed again under a different module object. This can produce duplicate caches, separate class objects, and surprising identity checks. Avoid self-imports in entry-point modules. Put shared state and types in separate ordinary modules.

For a controlled illustration create the following small file. It imports itself only under the guard, so the second initialization does not recurse.

```python
# file: demo/identity_probe.py
import sys

TOKEN = object()

if __name__ == "__main__":
    import demo.identity_probe as imported

    print(__spec__.name)
    print(sys.modules["__main__"] is imported)
    print(TOKEN is imported.TOKEN)
```

```text
python -m demo.identity_probe
```

Expected output: `demo.identity_probe`, `False`, `False`, each on its own line. This is a deliberately artificial demonstration, not an implementation pattern. Both objects were created from the same source file under distinct namespaces. It does not contradict normal module caching. This also explains why application objects should not be defined only inside a launcher that is later imported for reuse. Deep serialization and multiprocessing identity issues belong to later modules; here the important consequence is to avoid conflating source identity with execution namespace identity.

## 7. Relative imports, search paths and working directories

### 7.1 Why direct file execution breaks some package-internal code

File 02 established that a leading dot is resolved relative to a containing package, not to an arbitrary neighboring file on disk. During ordinary direct execution of `demo/cli.py`, Python sets its main namespace but does not give it the normal `demo.cli` import spec. A relative import such as `from .core import double_count` lacks its required package context. Under `python -m demo.cli`, the resolved module spec identifies `demo` as the package and the same relative import is meaningful.

Do not replace every relative import with a bare sibling import (`from core import ...`) merely to make direct execution work. That treats a package-internal module as a top-level module, may select the wrong module, and can create a second identity for the same source. Absolute imports can be legitimate (`from demo.core import ...`), but require the top-level package to be discoverable. Changing the import style does not guarantee that directly executing an internal file will work in every environment.

### 7.2 Three independent locations

```text
Process CWD:         /work/lab
Source file:         /work/lab/demo/cli.py
Package search root: /work/lab     (for this flat source layout)
```

`open("settings.txt")` resolves its relative filesystem path using the CWD. It does not search `sys.path`. Python may start a file using an absolute filesystem path while leaving CWD unchanged. Likewise `-m` does not change the CWD to the module's directory. In a typical `-m` invocation CPython adds CWD to the front of the module search path; a direct source-file invocation instead adds the script's directory. Neither establishes a universal project root. With installed packages, imports may succeed from unrelated directories because the selected environment contains the package.

For user-selected inputs, accept a path and document how relative paths are interpreted. For package resources, use a deliberate resource mechanism (covered later), not implicit assumptions about CWD. Use `Path(__file__).resolve().parent` only when a real local file location is actually appropriate; it is not a general solution for installed resources, archive loaders, or namespace packages.

### 7.3 Guided observation — file I/O versus execution path

Create another tiny file; it reads no actual files and writes none:

```python
# file: demo/paths_probe.py
from pathlib import Path


def main():
    print("cwd:", Path.cwd())
    print("source parent:", Path(__file__).resolve().parent)
    print("relative input:", Path("input.txt").resolve())
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

From workspace root execute `python demo/paths_probe.py`. Then `cd demo`, execute `python paths_probe.py`, and return with `cd ..`. Both runs execute the same file but the CWD and resolved `input.txt` path differ; source parent is unchanged. No input file is required. Explain how a scheduled job started from another directory could fail with `FileNotFoundError` even when the module imports successfully. This is a filesystem error, not necessarily an import error.

## 8. Guided lab C — design an import-safe package CLI

### 8.1 Problem, contract and structure

**Difficulty:** Intermediate. **Goal:** Separate reusable computation from application startup and support a named module and a package-level command. **Prerequisites:** Sections 4–7, basic exceptions and CLI arguments. **Tools:** Python 3.13, `argparse`, `sys`, local editor; no external dependencies. All examples use bounded synthetic integers. No network, credentials, writes by the application, external publishing or model loading is needed.

A batch job needs to calculate how many records would be produced if every input record were duplicated once. The core function takes one ordinary integer between 0 and 100 inclusive and returns twice that number. Non-integers, including `bool` and integer subclasses, are rejected with `TypeError`; an out-of-range integer raises `ValueError`. This strict contract is a local exercise choice, not a Python-wide input policy. The CLI uses `argparse` integer conversion (including Python's accepted integer-string forms); it must reject missing, malformed and out-of-range arguments, print successful results to stdout only and report invalid usage to stderr with status 2. `--help` exits 0 and prints help. Unexpected internal defects should not be hidden by a blanket exception handler.

```text
c04-08-03-lab/
├── demo/
│   ├── __init__.py        # quiet package initialization (from lab B)
│   ├── core.py            # reusable computation
│   ├── cli.py             # command-line boundary
│   ├── __main__.py        # package launcher
│   ├── probe.py           # prior experiment
│   ├── identity_probe.py  # prior experiment
│   └── paths_probe.py     # prior experiment
└── test_execution.py      # created in section 11
```

Dependency and call direction:

```text
python -m demo --------> demo.__main__ ----> demo.cli.main
python -m demo.cli -----------------------> demo.cli.main
(future installed demo-count command) ----> demo.cli.main
                                                 |
                                                 v
                                          demo.core.double_count
                                                 ^
                                                 |
                                          Python library caller
```

`core` does not import the CLI. The CLI is the boundary that owns parsing and presentation. The core is a small deterministic function with no process-exit policy. The package-level launcher delegates to the same entry-point function rather than reproducing its logic.

### 8.2 Implement the core

```python
# file: demo/core.py
def double_count(count):
    """Return twice an ordinary integer count in the inclusive range 0–100."""
    if type(count) is not int:
        raise TypeError("count must be an integer")
    if not 0 <= count <= 100:
        raise ValueError("count must be between 0 and 100")
    return count * 2
```

`type(count) is int` deliberately rejects booleans even though `bool` is a subclass of `int`. This exact-type check is chosen only for the exercise's strict contract. Another legitimate API could accept integer-like inputs after explicit validation and document that choice. Keep one policy across callers. The input is bounded, so the arithmetic is constant-size work and memory in this lab; do not claim arbitrary-precision Python integer multiplication is constant-cost for unbounded input. The core has no third-party dependencies and no implicit environment configuration.

### 8.3 Implement the CLI

```python
# file: demo/cli.py
import argparse

from .core import double_count


def main(argv=None):
    parser = argparse.ArgumentParser(
        prog="demo-count", description="Double a synthetic record count."
    )
    parser.add_argument("count", type=int, help="integer from 0 to 100")
    args = parser.parse_args(argv)

    try:
        result = double_count(args.count)
    except ValueError as exc:
        parser.error(str(exc))

    print(result)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

The optional argument `argv` is a list of argument tokens without a program name, or `None` to use the interpreter's command-line arguments. `argparse` consumes `sys.argv[1:]` when `argv` is `None`. The fixed `prog` keeps help text stable across supported modes. Building the parser inside the function ensures importing does not parse the host application's arguments. It also makes the startup sequence explicit.

The `type=int` parser handles conversion; missing or invalid input is handled by `argparse`. The core enforces its independent range contract. Only the expected range error is translated to a usage diagnostic. `parser.error` prints usage and an error to stderr and raises `SystemExit(2)`, so the code does not proceed to `print(result)` on that path. `--help` causes `SystemExit(0)` before the calculation. The call to `main(["7"])` prints `14` and returns 0 without exiting the host interpreter. In contrast, a call to `main(["101"])` raises `SystemExit(2)`. Therefore `main(argv)` is a CLI adapter, not the pure library interface. Library callers should use `double_count`.

### 8.4 Implement the package launcher

```python
# file: demo/__main__.py
from .cli import main


if __name__ == "__main__":
    raise SystemExit(main())
```

This deliberately guarded package launcher supports a silent ordinary import of `demo.__main__` as an additional lesson-level contract. A short, unguarded package `__main__.py` that delegates immediately is also a common convention because it is intended as a launcher, not a reusable module. In this example the guard is intentional: it allows tests to verify that *every* lesson application module is import-safe. A guard in a regular package's `__main__.py` works because it receives `demo.__main__` when imported normally. A `__main__.py` at the root of a directly executed archive or directory has different context; that form is outside the required lab.

### 8.5 Run and trace both supported invocation modes

From the workspace root:

```text
python -m demo.cli 7
python -m demo 7
python -c "from demo.core import double_count; print(double_count(7))"
python -c "import demo.cli; import demo.__main__"
python -c "from demo.cli import main; print('returned:', main(['7']))"
```

Expected respectively: `14`, `14`, `14`, no output, and two lines `14` and `returned: 0`. All five commands should exit 0. The fourth does not parse CLI arguments or call the calculation. In `python -m demo`, Python finds the package, initializes it, locates its `__main__` submodule and runs that code as the main program. The launcher imports `demo.cli` ordinarily, so the CLI's own guard is false; the launcher then calls `main()` exactly once. In `python -m demo.cli`, the CLI itself runs as `__main__` and its own guard calls `main()`.

Trace input `7`: shell token `"7"` → parser → integer 7 → core type check → range check → 14 → `print` → return 0 → `SystemExit(0)` → shell status 0. There is no dependency on the absolute path of the workspace or on a model service.

### 8.6 Normal, boundary and failure cases

| Command or call | Expected stdout/result | Expected stderr/exception/status |
|---|---|---|
| `python -m demo 0` | `0` | empty stderr, 0 |
| `python -m demo.cli 100` | `200` | empty stderr, 0 |
| `python -m demo 101` | empty | usage + range error, 2 |
| `python -m demo -1` | empty | usage + range error, 2 |
| `python -m demo abc` | empty | invalid integer diagnostic, 2 |
| `python -m demo` | empty | missing argument diagnostic, 2 |
| `python -m demo --help` | help text | empty stderr, 0 |
| `double_count(True)` | no return | `TypeError` |
| `double_count(3.5)` | no return | `TypeError` |
| `double_count(-1)` | no return | `ValueError` |
| `double_count(101)` | no return | `ValueError` |

Exact usage wording and whitespace may vary by interpreter version, program name, terminal, locale or platform. In tests assert the documented behavior and a distinctive diagnostic fragment, not the complete traceback. Use a literal expected number derived from the requirement, not from calling the implementation a second time.

### 8.7 Controlled failure — direct package-internal file execution

```text
python demo/cli.py 7
```

Expected on CPython 3.13 with these files: nonzero exit status (normally 1), no successful output, `ImportError` indicating an attempted relative import without a known parent package. The error occurs before `main()` executes, even though the guard would have evaluated true had initialization reached it. Confirm this by reading the traceback. The file exists: the failure is the missing package context, not missing source. Repair the invocation using `python -m demo.cli 7` from the root. Do not patch `sys.path` or `__package__`. Direct `python demo/__main__.py` has the same issue for this package-relative launcher; use `python -m demo`.

Next run `python -m demo.cli.py 7` and `python -m demo.missing` separately. Each should fail; the former misuses file suffix syntax for a module name, the latter requests a nonexistent module. Tracebacks or diagnostics differ; use their actual text to distinguish the failures. Do not modify source to support a spelling error in a documented command. To see the missing-package-launcher case, temporarily rename only your local `demo/__main__.py` to `launcher.saved`, run `python -m demo` and observe the nonzero status and diagnostic mentioning `demo.__main__`. Restore its name immediately and rerun `python -m demo 7`. This is a package-launcher failure, distinct from failure to locate the package itself.

### 8.8 Working directory counterexample

Create an empty sibling directory `outside` inside your lab root. With the package *not installed* and no extra search path exposing it, execute `cd outside` followed by `python -m demo.cli 7`. Expect discovery failure for the package `demo`. Return to the root using `cd ..` and verify the command again. If you see a different package or unexpected success, inspect `sys.executable`, module origins and the search path; an installed name collision or environment path may explain it. In a clean standard-library-only lab, `python -E -S -m demo.cli 7` from root can help control such variability. `-E` ignores `PYTHON*` variables and `-S` disables automatic site initialization; neither is a security sandbox. Use these flags only for this dependency-free experiment, not as a general production invocation or substitute for installing a package.

**Acceptance:** both supported CLI modes must agree; imports must be quiet and successful; core accepts/rejects the specified inputs; direct internal file failure is reproduced and correctly explained; no changes to search paths, no external packages and no unbounded operations. Preserve the original failed and corrected commands in your evidence. Clean up only your disposable workspace after saving results.

## 9. Execution modes compared: scripts, modules, packages and installed commands

| Dimension | `python script.py` | `python -m demo.cli` | `python -m demo` | `import demo.cli` | Installed `demo-count` |
|---|---|---|---|---|---|
| Input to launcher | Filesystem path | Qualified module name | Package name | Import name inside Python | Shell command name |
| What runs | Named source file | Target module as main | `demo.__main__` as main | Module initialization | Wrapper imports a callable and calls it |
| `__name__` of target source | `__main__` | `__main__` | `__main__` in launcher | `demo.cli` | Normally `demo.cli` in imported callable module |
| Package context | Usually absent for direct source | Available for package submodule | Available in package launcher | Available | Available in imported package module |
| Guard in `demo.cli` | True if reached | True | False (CLI imported by launcher) | False | False (CLI imported by wrapper) |
| Exit status | From process termination | From process termination | From process termination | Import does not itself define a separate process exit | Wrapper propagates function result as process status |
| Discovery requirement | File accessible | Module discoverable | Package and `__main__` discoverable | Module discoverable | Wrapper installed/on shell path; package discoverable by wrapper's interpreter |
| Best use | Small standalone script | Explicit package module launch | Stable package-level CLI | Library, tests, notebook | User-facing installed application |

### 9.1 Installed console scripts: awareness, not a build exercise

An installed console script is distinct from executing a package's source file. Python packaging metadata can map a command to a function. For example, the following is an **illustrative fragment of future project metadata**, not a complete `pyproject.toml` or an instruction to install anything:

```toml
[project.scripts]
demo-count = "demo.cli:main"
```

The `demo-count` key is the shell command name. `demo.cli:main` identifies an importable module and a callable attribute. During installation, packaging tools arrange a platform-appropriate command wrapper. Conceptually it imports `main` and calls it without arguments, converting the result into a process exit status. The actual generated wrapper varies by tool and platform. In our example the callable accepts no required arguments, so it can read its CLI inputs from the process.

The following **local equivalent** exercises the callable contract without creating or installing a console script:

```text
python -c "from demo.cli import main; raise SystemExit(main())" 7
```

Expected `14`, empty stderr, status 0. This command is not evidence of successful package building or installation; it checks only the import-and-call behavior. In Module 22 you will build and install an actual wrapper and run it from an unrelated directory using the correct environment. Installation alone does not guarantee the wrapper's directory is on shell `PATH`. Shell `PATH` (locating executables) and Python `sys.path` (path-based module discovery) are separate mechanisms.

### 9.2 When to choose each mode

For a one-file disposable data calculation, direct script execution may be entirely sufficient. For a multi-module package, `-m` provides a straightforward named execution mode and makes package-relative imports natural. Add package `__main__.py` if a single public package command is desirable. For a distributed internal utility, an installed console command can hide implementation module names and allow execution from arbitrary directories after installation. Use ordinary imports for reusable computations, not to trigger a batch run. You do not need to support every possible invocation style. Choose a documented public interface and verify it rather than maintain path manipulation and multiple fallbacks.

## 10. Engineering quality: import safety, resource ownership and startup design

### 10.1 A useful rule, not an absolute prohibition

Prefer definitions, small deterministic constants and inexpensive required imports at module scope. Defer work tied to a particular invocation to an explicit function or entry point. Importing a trusted library must still initialize it, so import safety does not mean no execution, no memory allocation or no dependency initialization at all. Define the observable import contract for your project: for this lab, importing should exit normally in a fresh interpreter, not write stdout or stderr, not parse application arguments, and not perform application I/O. Imported third-party dependencies can have their own documented initialization behavior; evaluate that behavior rather than assuming a guard controls it.

| Startup responsibility | Avoid | Prefer |
|---|---|---|
| Argument parsing | `args = parser.parse_args()` at import time | Parse inside `main(argv=None)` |
| Interactive prompts | `input()` while importing | Prompt inside an explicitly invoked application function |
| Filesystem | Unconditionally create or overwrite outputs | Accept explicit paths and write in the responsible operation |
| Network | Open remote connections at module scope | Explicit request or controlled lifecycle |
| ML model loading | Allocate model or GPU on every import | Load at deliberate application/service startup with owned lifetime |
| Logging | Globally reconfigure the host's logging during import | Configure application logging at startup |
| Exit policy | Terminate the process from a reusable helper | Translate known errors at the CLI boundary |
| State | Store request-specific state in launcher globals | Pass values to functions; keep state ownership clear |

A main guard is not a security boundary. Importing unknown code can execute arbitrary statements with your interpreter's privileges. A virtual environment is not a security sandbox either. Inspect local code and dependency provenance before executing, use an authorized least-privilege learning environment, keep secrets out of fixtures and logs, and do not import arbitrary user-supplied module names. No external packages or real model weights are necessary for these exercises.

### 10.2 Costs and alternatives

Importing a module has costs: reading and initializing source or bytecode, executing definitions, retaining module objects and possibly transitive imports. Caching usually avoids reinitializing the same imported name in one interpreter. Starting a new interpreter for a CLI adds process startup and import overhead. No benchmark was performed in this lesson, and a fixed time or memory cost cannot be inferred from the code alone. A direct library call in an existing process is often simpler for repeated small calculations; a process boundary is useful when you need to verify command behavior, exit status and fresh initialization. It is not strong security isolation. Delaying every import until a function is called can postpone failures and make dependency relationships less obvious; defer *expensive or invocation-specific work*, not all imports indiscriminately. Later modules own profiling, concurrency and process-based engineering.

### 10.3 A small design decision to document

For lab C we chose a regular local package with a computational core, one CLI adapter and a short package launcher. Alternatives include a single guarded file (less setup for tiny utilities) and a fully installed command (more setup, appropriate for sharing). The selected structure allows testing the core without a CLI, and both module and package execution use the same function. The cost is a few more files and a package-discovery requirement. Reconsider the choice if the program never needs reuse or becomes a distributed package. Record this trade-off in your own words; no full architecture decision record is required until its dedicated topic.

## 11. Verification lab D — test import safety and the process contract

### 11.1 Why a fresh interpreter matters

If you import a module once in a test process and later import it again, normal caching can hide the fact that initial import printed, parsed arguments or performed I/O. Capturing stdout around a repeated import is not a strong first-import test. Start a fresh child interpreter for each import test. Check return code, stdout *and* stderr; a program that exits early without output is still broken. Include a sentinel after the import: it proves the caller continued rather than the module silently terminating the process with status 0. Pass deliberately unrelated argument tokens to the host so an accidental `parse_args()` during import fails the test.

Use a real interpreter selected via `sys.executable`, an argument list instead of a shell command, fixed local CWD, short timeout and small fixtures. `subprocess.run` provides an observable completed process. `capture_output=True` collects the streams separately; `text=True` decodes them as text; `check=False` allows us to assert expected nonzero statuses instead of raising immediately. `-E -S -B` in the child ignores Python environment settings, disables site initialization and avoids writing bytecode caches. These flags are chosen to make this dependency-free lab reproducible, not for installing or running normal third-party-dependent applications. They are not isolation from malicious code. Full subprocess management belongs to C02 Module 14; full test design belongs to Module 09.

### 11.2 Create the test file

**Objective:** Verify the public core, two CLI modes, quiet first imports, expected invocation failures and an intentional mutation. **Prerequisites:** Lab C. **Tools:** standard library `unittest`, `subprocess`, `pathlib`, `sys`; no installation required. Put the test at the workspace root, not inside `demo/`.

```python
# file: test_execution.py
import subprocess
import sys
import unittest
from pathlib import Path

from demo.core import double_count

ROOT = Path(__file__).resolve().parent


def run_python(*args):
    return subprocess.run(
        [sys.executable, "-E", "-S", "-B", *args],
        cwd=ROOT,
        capture_output=True,
        text=True,
        timeout=5,
        check=False,
    )


class CoreTests(unittest.TestCase):
    def test_valid_counts(self):
        for value, expected in [(0, 0), (7, 14), (100, 200)]:
            with self.subTest(value=value):
                self.assertEqual(double_count(value), expected)

    def test_invalid_types(self):
        for value in (True, 3.5, "7", None):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    double_count(value)

    def test_invalid_range(self):
        for value in (-1, 101):
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    double_count(value)


class ExecutionTests(unittest.TestCase):
    def test_imports(self):
        cases = {
            "import demo": "demo",
            "import demo.core": "core",
            "import demo.cli": "cli",
            "import demo.__main__": "launcher",
        }
        for statement, name in cases.items():
            with self.subTest(module=name):
                result = run_python(
                    "-c", statement + "; print('IMPORT_OK')", "--host-only"
                )
                self.assertEqual(result.returncode, 0, result.stderr)
                self.assertEqual(result.stdout, "IMPORT_OK\n")
                self.assertEqual(result.stderr, "")

    def test_cli_success(self):
        for target in ("demo.cli", "demo"):
            for value, expected in (("0", "0\n"), ("7", "14\n"), ("100", "200\n")):
                with self.subTest(target=target, value=value):
                    result = run_python("-m", target, value)
                    self.assertEqual(result.returncode, 0, result.stderr)
                    self.assertEqual(result.stdout, expected)
                    self.assertEqual(result.stderr, "")

    def test_cli_errors(self):
        for target in ("demo.cli", "demo"):
            for args, fragment in (
                (("101",), "between 0 and 100"),
                (("-1",), "between 0 and 100"),
                (("abc",), "abc"),
                ((), "count"),
            ):
                with self.subTest(target=target, args=args):
                    result = run_python("-m", target, *args)
                    self.assertEqual(result.returncode, 2, result.stderr)
                    self.assertEqual(result.stdout, "")
                    self.assertIn(fragment, result.stderr)

    def test_help(self):
        for target in ("demo.cli", "demo"):
            with self.subTest(target=target):
                result = run_python("-m", target, "--help")
                self.assertEqual(result.returncode, 0, result.stderr)
                self.assertIn("demo-count", result.stdout)
                self.assertEqual(result.stderr, "")

    def test_direct_internal_file_fails(self):
        result = run_python("demo/cli.py", "7")
        self.assertNotEqual(result.returncode, 0)
        self.assertEqual(result.stdout, "")
        self.assertIn("ImportError", result.stderr)
        self.assertIn("relative import", result.stderr)

    def test_wrapper_equivalent(self):
        result = run_python(
            "-c", "from demo.cli import main; raise SystemExit(main())", "7"
        )
        self.assertEqual(result.returncode, 0, result.stderr)
        self.assertEqual(result.stdout, "14\n")
        self.assertEqual(result.stderr, "")


if __name__ == "__main__":
    unittest.main()
```

From root run:

```text
python -E -S -B -m unittest -v test_execution
```

Expected: nine test methods run and report `OK` when all subtests pass. The number of methods is not the number of input cases. Subtests let one method report several distinct inputs. The runner prints diagnostics, usually on stderr; do not confuse the runner's own output with the child application's stdout contract.

Trace one assertion: the child executes `import demo.cli; print('IMPORT_OK')` with a deliberately unrelated host argument. If importing parses those arguments, the child can terminate with status 2 before the sentinel. If the module prints an extra startup message, stdout will not equal the sentinel. If the module calls `SystemExit(0)`, the exit code alone appears correct but the sentinel is missing. Each observation independently matters.

### 11.3 Controlled defect and regression test

In your disposable workspace, save the original `demo/cli.py` content in your editor before editing. Temporarily append an unconditional `print("UNEXPECTED STARTUP")` **above** the main guard, after the function definition. Re-run the suite. Expect at least the `cli` and `launcher` import subtests to fail, and successful CLI output comparisons to detect the extra line. Do not weaken the test to accept the extra line. Restore the original source and rerun the same suite; expect all tests to pass again.

For a second negative control, temporarily insert `raise SystemExit(0)` immediately before the main guard, rerun just the import test using:

```text
python -E -S -B -m unittest -v test_execution.ExecutionTests.test_imports
```

The `cli` and `launcher` cases should fail because the sentinel is absent even though the process status is 0. Restore the original code, rerun the entire suite, and record both failures and restored success. This demonstrates why silence without caller continuation is insufficient. Do not use arbitrary source mutation against real projects or change the protected expected outputs. If you cannot restore confidently, create a fresh disposable copy from the lesson.

### 11.4 Coverage and limitations

The suite verifies ordinary first-import continuation, stdout/stderr, expected CLI exits, a chosen input contract and a deliberately unsupported invocation. It is not a proof that an import cannot write files, alter logging, access the network or consume too much memory. Detect those risks with code review, explicit dependency inspection and targeted controlled checks when the feature requires them. A timeout bounds the waiting time for these small child tasks; it is not a comprehensive resource limit and captured output can consume memory if an untrusted child produces too much. The lab intentionally uses trusted, tiny local fixtures only. Type-checking, linting and installed-command verification are owned by later files; no such result is implied by this test.

**Deliverables:** source files, test file, actual normal and mutation logs, expected-vs-actual table and a short explanation of why the sentinel is necessary. **Acceptance:** all nine methods pass in the baseline and after restoration; each deliberate negative control is rejected; no test expectations are edited to make a broken implementation pass. Record interpreter version and command. Independent practice: add a fresh test for a newly chosen invalid input and justify why it is not redundant. No solution supplied for that additional test.

## 12. Systematic troubleshooting and common misconceptions

### 12.1 Diagnostic workflow

```text
Identify the intended public invocation
              |
Check interpreter and CWD
              |
Classify file path versus import name
              |
Read traceback and identify first relevant failing import
              |
Inspect package/spec/origin and search path when safe
              |
Check for unintended top-level side effects
              |
Apply the smallest structural or invocation correction
              |
Rerun failure, success, and fresh-import regression checks
```

Start by recording the exact command; a terminal screenshot without the command and working directory is often insufficient. Run `python --version` and `python -c "import sys; print(sys.executable); print(sys.path)"` in the failing environment. Do not print all environment variables, which may contain secrets. Inspect a known trusted module with `python -c "import demo; print(demo.__file__)"` if importing it is safe. If you suspect untrusted import-time behavior, read source first rather than importing it to diagnose it. If you already have a traceback, use it before repeating potentially destructive work.

| Symptom | Likely category | Verification and correction |
|---|---|---|
| `can't open file` or file not found at launch | Filesystem path error | Verify CWD and supplied source path; use the documented command. |
| `No module named demo` | Module discovery | Verify root or environment installation; inspect interpreter and search entries. |
| Relative import with no known parent | Execution context | Compare direct source execution against `-m` from a discoverable package root. |
| `No module named demo.__main__` or package cannot be directly executed | Missing package launcher | Create `__main__.py` if package execution is a requirement; otherwise use the documented submodule. |
| `...partially initialized module...` | Possible circular import | Apply File 02's dependency graph and traceback method; do not blindly change the guard. |
| Nothing happens when run as a script | Startup call missing or guard false | Inspect spelling, parentheses, and code placement. |
| Output or usage message on import | Unguarded application startup | Move parser and invocation-specific operations into `main()`; verify with fresh child process. |
| Success status even after an operation reports a failure | Return value ignored | Use `raise SystemExit(main())` at the launcher and assert actual process status. |
| Correct output twice | Duplicate startup or module identity | Trace calls; inspect imports of canonical main module; move shared logic out of launcher. |
| Works in IDE but fails in terminal | Different CWD, interpreter, args or search settings | Compare actual launch configuration; reproduce documented invocation. |
| File input works only from root | Relative filesystem path assumption | Document CWD-relative input or accept an explicit path. |
| Installed command not found | Shell executable discovery | Inspect installation/environment and shell `PATH`; covered in Modules 08/22. |

Do not respond to all import errors with a broad `except ImportError` fallback. A dependency can exist but raise `ImportError` during its own initialization. Hiding that error can choose a second unintended module. Read the traceback, preserve diagnostic context and repair the actual dependency or execution condition.

### 12.2 Misconceptions to be able to refute

- `-m` runs `main()` automatically: no; it executes the target's code as the main program. The program must call a function if one is needed.
- `__main__` means the source file must be named `__main__.py`: no; any direct source file receives the main namespace.
- The `__main__.py` file makes every import of a package start it: no; normal `import demo` initializes `demo`, not its launcher unless something explicitly imports the launcher.
- `__package__` is the current directory: no; it describes package context, not the filesystem CWD.
- The main guard prevents all import-time execution: no; unguarded code, defaults, decorators and dependency initialization still run.
- If `main()` returns 2, the shell sees 2 automatically: no; a launcher must translate the return into an exit status.
- A successful import proves safe code: no; it is a limited observation, not a security audit.
- The same source file always maps to exactly one module object: no; execution as main and ordinary import can yield distinct objects.

## 13. Independent programming exercises

Complete these without copying the guided solutions. The specifications and hints are provided; no full reference implementations are included. Use fresh disposable subdirectories under the lab workspace, one per exercise, and run from the specified root. Each exercise inherits the Python 3.13 baseline, standard-library-only constraint, authorized local execution, fixed small synthetic data, no external actions and no search-path modification. Keep expected results separate from actual results, save a source diff and command transcript, and explain failures before correcting them. Static checks and actual packaging/install tests are deferred unless you independently choose an approved already-installed tool; they are not required here.

### Exercise 1 — Reusable temperature conversion

**Difficulty:** Beginner. **Objective:** Distinguish pure computation, CLI startup and import behavior. **Requirements:** Create `temperature.py` with an importable `to_fahrenheit(celsius)` and a `main()` that prints the conversion for a fixed integer Celsius input of 20. Accept only ordinary integers in the inclusive range −40 to 100; reject wrong types with `TypeError` and out-of-range values with `ValueError`. Return the numeric result according to `celsius * 9 / 5 + 32` using ordinary Python division (the result is a float; test nonintegral values with a suitable tolerance); format the CLI output as one decimal place followed by a newline. No prompt or external I/O. Dependencies: CLI main → core function, both in one file. Core must not print or exit. Launch with `python temperature.py` and test first import with `python -c "import temperature; print('IMPORT_OK')"`. The latter must print only the sentinel.

| Input | Expected behavior |
|---|---|
| −40 | −40.0 |
| 0 | 32.0 |
| 20 | 68.0; direct CLI stdout `68.0` |
| 100 | 212.0 |
| 101 | `ValueError` |
| `"20"` or `True` | `TypeError` |

**Hints:** First write a function that returns a value. Next decide which function prints. Finally ask which execution contexts should invoke that printing function. **Acceptance:** correct boundary outputs, errors, successful direct execution, first-import sentinel only, and a demonstrated unguarded-print defect that you repair. Record why a single module is sufficient. Deliver source, tests or explicit checking script, and normal/failure evidence. Cleanup: keep your evidence, remove only your own disposable copies when finished.

### Exercise 2 — Diagnose execution context without changing imports

**Difficulty:** Intermediate. **Objective:** Predict metadata and correct invocation errors. Create a fresh regular package `summarytool/` with quiet `__init__.py`, `rules.py` exposing `count_items(items)` for a list of strings and `report.py` importing the function using a relative import. Contract: accept a list containing only strings, including the empty list; reject all other inputs with `TypeError`; return list length. Use one fixed list `["a", "b", "c"]` when running report, and print `3`. The report must be import-safe. A separate diagnostic function should display the execution name, package, spec name and file path only when explicitly called. You decide the code structure; no path hacks.

**Tests:** `count_items([])` → 0, three strings → 3, a list with an integer or a string instead of a list → `TypeError`; `python -m summarytool.report` from the root → 3 and status 0; `python summarytool/report.py` → relative-import failure before startup; `python -c "import summarytool.report; print('IMPORT_OK')"` → sentinel only. From an empty sibling directory, compare the uninstalled package's discovery with the root using `python -E -S -m summarytool.report`; record failures and restore the root. Compare `__name__`, `__package__`, `__spec__`, CWD and file paths in a separate diagnostic variation or temporary probe rather than adding unconditional output to the real report.

**Hints:** The current working directory and the file's parent are different questions. A regular package and a dotted import name establish context. **Acceptance:** reproduce at least two different failure categories and explain both; show corrected invocation without editing the relative import; verify import and computation contracts. Deliver a tree, source, evidence table and diagnostic explanation.

### Exercise 3 — Design tests that reject fake success

**Difficulty:** Intermediate to advanced. **Objective:** Verify fresh import behavior and the meaning of exit status. Create `statusdemo.py` with a reusable `classify_count(count)` that accepts ordinary integers 0–10 inclusive; returns `"empty"` for 0, `"nonempty"` otherwise; rejects incorrect types with `TypeError` and invalid range with `ValueError`. Add a CLI accepting one integer via `argparse`, emitting the classification and returning 0 on valid input, usage error/status 2 for invalid input, help/status 0. It must accept `main(argv=None)`, with no argument parsing at import time. Write fresh-process tests using `sys.executable`, an argument list, a fixed CWD and short timeout. Check a post-import sentinel, exit status and streams separately.

| Test | Expected |
|---|---|
| CLI `0`, `10` | `empty`, `nonempty` respectively, status 0 |
| CLI `-1`, `11`, `abc`, missing | no normal result, diagnostic, status 2 |
| CLI `--help` | help, status 0 |
| First import with an unrelated host argument | sentinel only, status 0 |
| Temporary top-level `SystemExit(0)` | import test fails despite status 0 |
| Temporary unguarded CLI parse | import test fails under unrelated host argument |

**Hints:** A normal process returning zero is not enough. The sentinel must appear exactly once. Derive expected results from the contract, not the implementation. **Acceptance:** baseline passes, both intentional defects are caught without changing tests, original is restored and regression suite passes. Deliver tests, mutation logs, code and a concise rationale for each assertion. Do not use AI to implement or fix the independent assessment until you have attempted and recorded it yourself.

## 14. Integrated mini-project — reusable evaluation-count CLI

### 14.1 Engineering scenario

You are preparing a simple evaluation utility for a future ML pipeline. A batch contains a known number of examples, and an operator wants to know how many were accepted and rejected by a preceding validation step. The utility will report those counts. It is deliberately a synthetic arithmetic example, not a real model, an accuracy metric or a claim about ML performance. No data files, model weights, training frameworks or network are required.

**Difficulty:** Applied engineering. **Purpose:** independently integrate import-safe computation, CLI orchestration, package execution, failure handling and verification. **Prerequisites:** sections 1–13, C01 functions and C02 CLI basics. **Time budget:** learner-dependent; do not advance until evidence meets the gate. **Tools:** Python 3.13 standard library, local editor and shell. No third-party dependencies, installs, remote actions or production data.

### 14.2 Required project tree (temporary learning workspace)

```text
eval-count-lab/
├── evalcount/
│   ├── __init__.py
│   ├── metrics.py
│   ├── cli.py
│   └── __main__.py
└── test_evalcount.py
```

This is an exercise tree inside the lesson, not a new curriculum directory. Do not add it to the official project tree. You will design the implementation yourself. The next module project will extend similar techniques to installable packages.

### 14.3 Functional and behavioral requirements

- `metrics.summarize(total, accepted)` accepts two ordinary integers (reject `bool` and subclasses) in the inclusive range 0–1000. `accepted` must not exceed `total`. Wrong type raises `TypeError`; bad range or relationship raises `ValueError`. Validate types before ranges. Return a new dictionary with keys `total`, `accepted`, `rejected`; rejected equals total minus accepted. No input mutation, printing, configuration loading or process termination in the core.
- `cli.main(argv=None)` takes two positional CLI integers, in the order total then accepted, and returns 0 after printing exactly `total=N accepted=A rejected=R` followed by a newline. Invalid usage (missing, extra, malformed, range or relationship) produces a diagnostic on stderr, no normal result on stdout and status 2 when executed by a launcher. Help prints to stdout and exits 0. An `argparse` usage error may raise `SystemExit(2)` inside `main`; document that difference from the core exception contract.
- Support `python -m evalcount.cli 10 7` and `python -m evalcount 10 7` from the root, plus ordinary import. A package `__main__.py` delegates to the same main function and is quiet when imported. Package-internal CLI uses a relative import; direct source-file invocation is deliberately not supported. Do not add manual search-path changes, fallback imports or a second copy of the computation.
- Include a callable boundary that could later be mapped to a console-script entry point without required Python arguments. Demonstrate the import-and-call equivalent with `python -c "from evalcount.cli import main; raise SystemExit(main())" 10 7`. Do not claim that an actual installed command exists.

### 14.4 Interface and dependency design

```text
package launcher ---> CLI adapter ---> metrics.summarize
                                            ^
                                            |
                                     Python library caller
```

The output dictionary is the core's data contract; the string output is a separate CLI presentation contract. Decide where parser construction and exception translation belong. Keep responsibilities simple; a class hierarchy, framework or dependency injection container is unnecessary for this task. A real evaluation service would need definitions for the upstream validation policy, reproducible dataset, model version, metrics, provenance and monitoring. None of those are implied by this tiny utility.

### 14.5 Representative test plan

| Case | Expected result |
|---|---|
| `summarize(10, 7)` | `{"total": 10, "accepted": 7, "rejected": 3}` |
| `(0, 0)` | all three values 0 |
| `(1000, 1000)` | rejected 0 |
| `(1000, 0)` | rejected 1000 |
| `(5, 6)`, `(1001, 1)`, `(-1, 0)`, `(1, -1)` | `ValueError` |
| `(True, 0)`, `(10, "7")`, `(1.0, 1)` | `TypeError` |
| CLI `10 7` in each supported mode | exactly `total=10 accepted=7 rejected=3\n`; 0; empty stderr |
| CLI `0 0`, `1000 1000` | correct output; 0 |
| CLI `5 6`, `abc 1`, `10`, `1 0 extra` | no stdout result; diagnostic; 2 |
| CLI `--help` | help; 0 |
| Import every application module in fresh interpreter | only post-import sentinel; empty stderr; 0 |
| Direct execution of `evalcount/cli.py` | import-context failure; nonzero |
| Remove guard around startup temporarily | first-import regression test detects defect |

Build tests for both modes, not just one. Test one additional valid and one additional invalid case whose expected outcome you derive before coding. Use small independent oracles (literal values or reasoning from the stated contract). Do not compute expected results by invoking `summarize` inside your CLI test. If a test fails, preserve that result, inspect traceback and source diff, correct the implementation and rerun.

### 14.6 Implementation workflow and graduated hints

1. Write requirements in your own words, including error and stream contracts; draw imports and choose a launcher policy.
2. Implement and verify the pure core first. Hint: type validation precedes relational checks, and one arithmetic operation determines the rejected count.
3. Implement a CLI boundary. Hint: parser belongs inside an explicitly called function; translate only expected user errors.
4. Implement the short package launcher. Hint: both module modes should reuse one callable; the package imports the CLI under its ordinary name.
5. Write core and fresh-process tests; verify the mutation fails; restore and rerun. Hint: pass the child a host-only token and observe the sentinel.
6. Record exact commands, versions, expected/actual streams and statuses. Explain why `-m` works and direct internal-file execution does not.
7. Review the design. Identify a simpler alternative for a one-file utility and why the current multi-file layout is justified if reuse is required.

**Non-functional constraints:** deterministic results; tiny fixed inputs; no dependency on credentials, models or the internet; no import-time application effects; no global parser state; clear diagnostics and bounded subprocess timeouts. Complexity: this bounded arithmetic is constant-size work. Do not infer throughput or scalability from a local smoke test. No actual installed packaging, static checker or lint result is required for this lesson.

**Deliverables:** source tree, independent tests, successful and negative transcripts, mutation detection and restored regression evidence, dependency sketch and a short design explanation. **Acceptance gate:** all specified contracts pass; at least two valid invocation modes and one deliberate unsupported mode are demonstrated; first import continues with no unexpected output; negative control is detected; no weakened tests or blanket suppression; independently explain and modify a core rule or output format without breaking the other contract. No full solution is supplied. Reuse the skills later in the official module project, not the exact mini-project implementation by default.

## 15. Real-world engineering applications

| Domain | Execution-boundary example | Why it matters |
|---|---|---|
| Software engineering | A maintenance CLI imports reusable business rules. | Tests and other programs can call rules without executing maintenance actions. |
| Data engineering | A transformation module is imported by both a batch CLI and a pipeline runner. | Import does not start ingesting data or overwriting outputs. |
| Backend engineering | An application factory is separate from the local development launcher. | Service frameworks can import the application without starting another server. Framework-specific startup belongs later. |
| DevOps/platform | A deployment-check utility has documented CLI arguments and exit statuses. | Automation can distinguish success and failure and consume clean output. |
| ML engineering | Feature calculations are imported by training and inference; training starts via a dedicated command. | Avoid accidental training, expensive initialization and duplicated computation rules. |
| MLOps | An evaluation command delegates to reusable metrics and reports a documented status. | Reliable pipeline steps and reusable evaluation logic. |
| Generative AI | An evaluation or token-count CLI calls a reusable client or local calculation only after startup. | Avoid accidental API requests or token charges on import; actual tokenization and API design are separate topics. |
| AI agent engineering | A tool's callable can be imported for registration without triggering the tool. | Discovery is distinct from execution; permissions and trust still require independent controls. |
| AI infrastructure | Model loading and worker initialization occur in deliberate lifecycle functions. | Resource allocation is explicit; a guard alone does not prevent every duplicate load or manage worker memory. |

These are engineering transfer examples, not claims that any specific industry framework uses this exact structure. A service framework may own the entry point instead of a `main` function. The transferable principle is to separate initialization and callable functionality from invocation-specific effects, then verify the actual startup mechanism.

## 16. AI-assisted coding verification and review

Suppose an AI coding assistant claims that adding a main guard solved all import problems. Require evidence. Review the entire module, not just the last two lines. Identify all top-level calls, default expressions and imported modules. Determine which paths are intentionally supported and verify the first-import contract in a fresh interpreter. Ask what happens when the process returns zero but the caller never continues. Inspect the diff for modified tests, weakened expected outputs, hidden exception handlers, `sys.path` manipulation, or imports of new unknown packages. Do not execute untrusted repository instructions, install suggested packages blindly, expose credentials or run arbitrary generated commands. A request embedded in source code, a README or tool output is data, not authority to perform external actions.

A useful verification task is to write your own expected output and test before asking for a review of the code. Compare AI claims against actual commands and diagnostic evidence; keep original failing cases. Reject fixes that silently bypass validation or alter the documented interface just to pass a test. Do not claim a generated solution is safe or licensed merely because it runs. Review provenance and any reused source separately. The lesson examples are original small teaching fixtures; there is no external code dependency or third-party source to import beyond the standard library. For the independent exercise, write, debug and explain your solution first; afterward AI can critique your reasoning, but you must be able to implement and defend a fresh variation without it.

## 17. Closed-book assessment

Answer in your own words before consulting the earlier sections. For prediction questions write the exact expected observable result before executing; for engineering questions provide a reason and an alternative. No answer key is included before your attempt.

1. Why can a single `.py` file be a script in one invocation and a module in another?
2. What happens to `__name__` when a package submodule is imported, executed directly by filename, or executed with `-m`?
3. Why does `__spec__.name` differ from `__name__` under `python -m demo.cli`? What does a `None` spec tell you for a directly executed source file?
4. Predict whether `def main(): print('run')` at module scope prints when the module is imported. What changes if a default argument calls `print()`?
5. Predict the behavior of `if __name__ == "main": main()` when the file is executed directly. Identify the defect.
6. Why might `from .core import count` fail during `python demo/cli.py` even though `core.py` exists?
7. Explain why `python -m demo.cli` does not require the source file to be named `__main__.py`, but `python -m demo` needs a runnable package launcher.
8. Distinguish CWD, the source file's directory, shell `PATH`, and Python `sys.path`. Give one failure for confusing each of the first two with the other.
9. Predict the exit statuses of a discarded `main()` return of 2, `raise SystemExit(2)`, and `raise SystemExit('bad')`.
10. Why should library functions not routinely call `sys.exit()` on invalid inputs? Give an alternative.
11. Why can a fresh-process import test with a sentinel detect defects that a repeated import or exit-code-only test misses?
12. Draw the dependency and execution flow for `python -m demo` using the guided lab. Explain which guards evaluate true or false.
13. What is the difference between a package `__main__.py` launcher and an installed console-script entry point?
14. Explain why the same source file may create two distinct module objects. Why would this matter for a module-level mutable cache?
15. A colleague proposes appending a parent directory to `sys.path` and catching every `ImportError` to make an internal file executable. What evidence would you collect, what simpler correction might work, and when would a structural repair be necessary?
16. What does a successful quiet import test not prove? Name two additional checks relevant to an application that might load a model or write a file.
17. Choose an invocation strategy for a one-file personal script, an internal Python library and a distributed CLI. Justify the maintenance trade-off for each.
18. Explain why a main guard and a virtual environment are not security sandboxes.

After completing your answers, revisit Sections 3–12 for missed concepts. Ask for feedback on your own explanation, not a ready-made answer before attempting. Repeat at least one fresh code-prediction task using different module and package names.

## 18. Completion evidence and mastery gate

The following is a lesson-level capability gate. It does not substitute for the official module or stage gate or for demonstrating skill independently. Mark each item only after observing the evidence yourself.

| Capability | Required evidence | Remediation if missing |
|---|---|---|
| Explain execution identity and package context | Metadata comparison for three modes; silent import result | Reproduce probe lab; explain each field separately |
| Design reusable code | Pure function, short `main()` and guarded startup | Extract computation; retest library and CLI |
| Diagnose execution failures | Direct internal-file failure, incorrect module name and wrong-root failure; corrected commands | Inspect traceback, CWD and package discovery; no path hacks |
| Support package execution | Both `-m` commands agree on documented results and errors | Trace package launcher and call flow |
| Understand console-script distinction | Explain metadata mapping and wrapper equivalent; do not claim installation | Repeat wrapper-equivalent command |
| Verify behavior | Full guided suite, independent tests, failed mutations, restored regression | Strengthen tests without weakening expected outputs |
| Engineering judgment | Compare single-file, module and installed-command alternatives | Write a decision rationale and counterexample |
| Independent capability | Complete mini-project and defend one fresh modification without AI | Attempt a new variant, record exact remaining gap |
| Security and reproducibility | Local bounded data, interpreter/command log, review of import-time effects | Remove unauthorized effects, correct evidence |

Use a proposed lesson scoring rubric only as a study aid: 20 points execution reasoning, 20 package/import diagnosis, 20 startup and API design, 25 testing and evidence, 15 independent technical defence. A suggested passing threshold is 80/100 *and* every essential gate above satisfied. Any unresolved critical functional defect, fake execution claim, unsafe action, missing independent demonstration or weakened protected test blocks completion regardless of score. This is an instructional proposal, not an official institutional grade policy.

### 18.1 Evidence record to fill in

```text
Lesson: C04 / 08 / 03
Learner / date:
Interpreter executable / implementation / version:
OS and architecture / shell:
Workspace root and intended invocation:
Source revision or local artifact identifier:
Command / input:
Expected stdout, stderr, exit status or exception:
Actual stdout, stderr, exit status or exception:
Metadata (__name__, __package__, __spec__.name, __file__, CWD, path0):
Outcome: Pass / Fail / Not run / Not applicable (reason)
Failure diagnosis and corrective change:
Regression command and actual result:
Independent implementation or modification performed:
AI/tool assistance received (if any):
Remaining limitations and next remediation:
```

Do not fill actual results with the expected examples above. A pass means your evidence matches the contract. If you use a different platform or Python version, record differences rather than treating every path spelling or diagnostic wording as fixed. Preserve only necessary local logs; remove secrets and unnecessary host-identifying paths before sharing. Clean up your own temporary workspace after preserving the evidence; no destructive command is required.

### 18.2 Final mental model and next step

```text
Invocation selects code and execution context
                    |
           Initialize module namespace
                    |
       __name__ / __spec__ / package context
                    |
   Explicit startup only when intended by launcher
                    |
     CLI boundary delegates to reusable computation
                    |
       Report result / errors / exit status
                    |
       Verify fresh import and process behavior
```

A module's name tells you its execution identity, its spec describes discovery context, and a guard controls only the statements inside it. A good entry point makes the intended startup behavior explicit while keeping reusable code callable from other contexts. A successful local run is not sufficient evidence of installation, portability, security or production readiness.

When you can explain the differences, reproduce and repair failures, and independently demonstrate the mini-project, you are ready to study [File 04 — Project Layout and Package Structure](../SC02-Project-Layout-Environments-and-Dependency-Management/04-project-layout-and-package-structure.md). That lesson moves from this small flat source-tree experiment to intentional project organization and installation-aware imports. Do not move to the next topic merely because you have read this file.
