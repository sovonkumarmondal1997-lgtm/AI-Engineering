# 01 — Imports, Modules, and `__main__`

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `08-Modules-Packages-Dependencies-and-Code-Quality/`  
**Subcategory:** `SC01-Modules-Imports-and-Execution/`  
**File:** `01-imports-modules-and-main.md`  
**Sequence:** Category 01/77 · Module 01/19  
**Teaching baseline:** Python 3.13 (CPython recommended for the experiments)  
**Level:** Foundational to applied engineering · **Suggested study time:** 3–4 hours, excluding remediation.

## 1. Purpose and learning objectives

Until now, you may have put input handling, calculations and output in one Python file. That approach works for a small program. But suppose the same calculation is needed by a command-line tool, a data pipeline and a machine learning training program. Copying it into three files creates three places to fix a bug. Putting the calculation in a reusable module gives those callers one implementation to import.

This lesson introduces the unit of code organization that makes Python applications and libraries possible. It connects functions and namespaces (C01), validation and CLI programs (C02), and the later package engineering and design work in C04. You will learn to predict what actually runs when you import code, not merely memorize import syntax.

After completing the lesson independently, you should be able to:

1. Define modules, packages, namespaces, imports and module initialization.
2. Create a local module and use its functions from multiple callers.
3. Select `import`, `from ... import ...` or an alias and predict the names each binds.
4. Recognize built-in, standard-library, third-party and local modules.
5. Trace the first import and subsequent ordinary imports in one interpreter.
6. Inspect `__name__`, `__file__` (when present), and `sys.modules` without changing import machinery.
7. Explain the top-level `__main__` environment and use a basic main guard to prevent unintended startup.
8. Separate reusable computation from application execution; test both successful behavior and unwanted import-time output.
9. Diagnose elementary import mistakes, explain the trade-offs of modularization and defend a small code change without AI.

**Scope boundary:** This file owns introductory import semantics and basic main-guard awareness. File 02 owns detailed search paths, absolute/relative imports, package context and circular imports. File 03 owns direct execution versus `python -m`, `__package__`, `__spec__`, package startup and exit-code conventions. File 04 owns project layouts and package structure. Detailed testing belongs to Module 09; design principles and side-effect architecture to Module 16; installed commands and distribution to Module 22; interpreter internals to C07. None of those are prerequisites for this lesson.

## 2. Prerequisite check and learning plan

| Required skill | Self-check | Remediation if unsure |
|---|---|---|
| Python files and terminal | Create `hello.py` and run it. | C01 Module 02, Python files and interpreter; Computer Fundamentals terminal lessons. |
| Functions and return values | Define `add(a, b)` and call it twice with different arguments. | C01 Module 04, function definitions and call contracts. |
| Names, scopes and identity | Explain the difference between `a = b` and `a == b`; identify a global name. | C01 Modules 02 and 04, object identity and namespaces. |
| Conditionals | Explain when an `if` body executes. | C01 Module 03. |
| Exceptions and CLI basics | Read a traceback and distinguish returned values from printed output. | C02 Modules 06–07; revisit pure functions in C01 Module 04. |

Do the self-check before continuing. No classes, decorators, third-party packages or static type checker are required.

Study in this order: read Sections 3–8; predict each example before running it; build and test the calculator in Sections 9–10; complete Section 11 without copying; then attempt the mini-project and closed-book assessment. Record evidence and revisit missed items after one or two days. The time budget is a suggestion, not a pass criterion.

## 3. From a single file to a module

### 3.1 The mental model

A **module** is an importable unit of Python code or functionality represented at runtime by a module object. An ordinary source module is a `.py` file with definitions and executable statements. Not every module is a Python source file: some are built into the interpreter, some are compiled extension modules, and packages are also modules with additional structure.

A **namespace** associates names with objects. Each module has its own global namespace. A **package** is a kind of module that can contain submodules (including subpackages). An **import** is a request to make a module or objects obtained from it accessible under names in the importing scope.

```text
Source file                 Runtime object                  Caller
mathutils.py  -- import --> module mathutils  <-- name ----- app.py
                            | add (function)                |
                            | subtract (function)           +-- mathutils.add(2, 3)
```

The file contains the program text. The module object contains runtime attributes. The caller uses references to those objects; it does not copy the file into itself.

| Term | Meaning | Example |
|---|---|---|
| Script | Code being executed as an application or top-level program. | `python app.py` |
| Module | Importable code unit and its namespace. | `mathutils` |
| Module attribute | Name available on the module object. | `mathutils.add` |
| Package | Module supporting submodules. | `reports` containing `reports.totals` |
| Library | Reusable functionality, potentially spanning multiple modules or packages. | A validation library |
| Distribution package | Installable software distribution, which may provide import packages or modules. | A published project that supplies an import name |
| Dependency | Code or other requirement on which a component relies. | `app.py` depends on `mathutils` |
| Initialization | Setting up a module on load, including executing its top-level source for ordinary `.py` modules. | Creating functions and constants |
| Side effect | Observable action beyond simply returning a value. | Printing, writing a file or sending a request |

A file can be used both as a script and as an importable module. Its behavior may depend on its execution context. A directory containing Python files is not automatically a well-designed package. The distinction between import packages and installable distributions becomes important in Files 04–06.

### 3.2 Why modular organization matters

Suppose two programs need the same order-total calculation. If they import one function from a shared module, the business rule is defined in one location. The caller decides when to invoke it and how to display its result. That makes changes easier to review and lets you verify calculations without starting a CLI. This is a design recommendation, not a requirement to split every small program into files. A short one-off script can remain in one file if it is readable and has no reuse need.

## 4. Your first user-defined module

### 4.1 Safe local setup (applies to every exercise)

Use an authorized, writable practice location, not a production repository, system Python directory or folder with confidential data. Create a **new empty** folder for each experiment using your editor or file manager. The following temporary practice structures are not additional curriculum files. Run commands in the indicated folder; create files using a plain-text editor and save as UTF-8 with the exact `.py` extension.

```bash
python --version
python -c "import sys; print(sys.executable)"
```

Here and throughout, `python` means the interpreter you just checked. On Windows use `py -3.13` in place of `python` if necessary; on Linux/macOS use `python3.13` or `python3` if it selects the intended version. These are alternatives, not additional commands you must run. In PowerShell or POSIX shells, the displayed commands using double quotes around a short `-c` program work as written. `-c` executes the supplied Python string. The interpreter path may contain personal directory names; redact them if sharing evidence.

No installations, network calls, elevated privileges or paid services are needed. Use only the source you have read and created. Normal import may write small bytecode caches in `__pycache__`. Keep experiments small (a few files, under 1 MiB of source; normally each command finishes within seconds). Stop a stuck command with Ctrl+C, investigate the cause, and do not keep retrying a failing program blindly. Do not overwrite existing files with the same names; create another folder if necessary. When finished, close interpreter sessions and retain only the evidence and source you want; remove your own disposable folder via the file manager after checking its contents. No recursive shell deletion is needed.

### 4.2 Guided demonstration A — local module and caller

**Purpose / level:** Beginner; reuse a function and inspect its module. **Prerequisites:** Sections 2–4.1. **Contract:** `add` accepts two integers in this demonstration and returns their sum; it does not print. Other input types are outside this simple example's contract; Python's `+` is not restricted to integers. No external libraries or configuration required.

```text
first_module/
├── mathutils.py
└── app.py
```

Create `mathutils.py`:

```python
# file: mathutils.py
DESCRIPTION = "Basic arithmetic"


def add(a, b):
    return a + b
```

Create `app.py`:

```python
# file: app.py
import mathutils
from mathutils import add

print(mathutils.add(2, 3))
print(add(2, 3))
print(mathutils.DESCRIPTION)
print(mathutils.__name__)
print(mathutils.__file__)
```

Predict all five lines, then run from `first_module/`:

```bash
python app.py
```

Expected output (the last line is environment-dependent):

```text
5
5
Basic arithmetic
mathutils
<path to your first_module/mathutils.py>
```

The angle-bracketed line is a placeholder, not literal output. `__file__` is a module attribute describing a file location when provided; built-in modules and some other modules need not have it. The `print()` calls belong to the caller, not the reusable function.

Trace the execution:

| Step | Statement or event | Result |
|---|---|---|
| 1 | Python starts `app.py`. | The top-level module has name `__main__`. |
| 2 | `import mathutils` | Python finds and initializes the local module, then binds `mathutils`. |
| 3 | Assignment and `def` in the module | `DESCRIPTION` and the function object `add` become module attributes. The function body has not been called. |
| 4 | `from mathutils import add` | Python obtains `add` from the already loaded module and binds it in `app.py`. |
| 5 | `mathutils.add(2, 3)` | The caller invokes the function; the function returns 5. |
| 6 | `add(2, 3)` | The same function is invoked through another reference. |
| 7 | Attribute inspection | Names and file location are displayed. |

**Try:** use `python -c "import mathutils; print(mathutils.add(-4, 4))"` and predict the output (0). Test zero plus zero, a negative input and a large integer using independently calculated sums. Then run `python -c "from mathutils import missing_name"`; expect a nonzero exit and `ImportError`, because the module exists but the requested name does not. Do not alter the module just to hide the error. Confirm the original `app.py` still works. If the first import fails, confirm filenames and interpreter before changing code.

**Evidence and acceptance:** Keep the file contents, commands, expected versus actual outputs and the failure diagnostic. Explain why importing a definition is not the same as calling it. Then without copying, create a second caller that uses `add` with two new integer pairs. No output should appear just from importing `mathutils`.

## 5. Import syntax and name binding

### 5.1 Four useful forms

For a simple top-level module, the forms below request the same module but give your code different local names. Assume `mathutils.py` from Section 4 is available. Treat each row as a separate example in a fresh scope.

| Form | Name bound in caller | Example call | When useful |
|---|---|---|---|
| `import mathutils` | `mathutils` | `mathutils.add(2, 3)` | Makes the source of a function explicit; useful with several module members. |
| `from mathutils import add` | `add` | `add(2, 3)` | Concise for a small, clearly identified interface. |
| `import mathutils as mu` | `mu` | `mu.add(2, 3)` | Shorten a long name or disambiguate imports. |
| `from mathutils import add as plus` | `plus` | `plus(2, 3)` | Resolve a local name clash or clarify a role. |

An alias changes the caller's binding, not the module's actual name or the function's implementation. An explicit import can also request more than one attribute: `from mathutils import add, DESCRIPTION`. Prefer readable names, one ordinary module import per line and imports near the top of the file unless a concrete need justifies another placement.

Try this complete caller from `first_module/`:

```python
# file: aliases_demo.py
import mathutils as mu
from mathutils import add as plus

print(mu.add(3, 4))
print(plus(3, 4))
print(mu.__name__)
print(plus is mu.add)
```

Run `python aliases_demo.py`. Expected output:

```text
7
7
mathutils
True
```

`is` compares object identity. Both names refer to the same function object here; no new function is created by the alias.

### 5.2 Module namespace versus importing namespace

Suppose a module defines `DESCRIPTION`. Another file can have its own variable named `DESCRIPTION` without changing that module's name binding.

```python
# file: names_demo.py
import mathutils
from mathutils import DESCRIPTION

DESCRIPTION = "Caller description"
print(DESCRIPTION)
print(mathutils.DESCRIPTION)
```

Run `python names_demo.py`. Expected output:

```text
Caller description
Basic arithmetic
```

The `from` form initially binds the object obtained from the module. Assigning a new object to the caller's `DESCRIPTION` changes only that binding. Conversely, `mathutils.DESCRIPTION = "New"` would change the module attribute itself. Avoid changing imported module globals as a normal application configuration strategy.

Importing a function does not relocate its global namespace: names used by that function still resolve in the namespace where it was defined. Likewise, the `from` form is not a continuously synchronized link to an attribute if that attribute is later rebound. If a referenced object is mutable, two names may still refer to the same object, so a mutation through one can be visible through the other. Use explicit function arguments instead of relying on hidden shared state.

### 5.3 Wildcard imports

`from mathutils import *` binds many names at once. At module level, Python normally uses the names specified by `__all__` if present, otherwise eligible names that do not start with `_`. It does not mean “install every package,” nor does it create an access-control boundary. Leading underscores are conventions for internal names, not security enforcement.

Avoid wildcard imports in ordinary application code. They hide the origin of names, increase the chance of accidentally overwriting a binding and make reviews harder. Prefer explicit imports. Detailed public export design belongs to Module 16.

## 6. Where modules come from

| Kind | Description | Example | Installation for this lesson |
|---|---|---|---|
| Built-in module | Functionality compiled into the interpreter; no ordinary `.py` file is required. | `sys` in CPython | None |
| Standard-library module | Part of Python's supplied library; implementations can be Python, built-in or extension code. | `statistics`, `pathlib`, `math` | None on a normal full desktop Python install |
| Third-party module/package | Provided independently of Python's standard library. | NumPy's `numpy` import package | Not required |
| User-defined module | Code you or your team create. | `mathutils.py` | None for the same-folder example |

Built-in and standard-library are not mutually exclusive categories: `sys` is both built-in and part of the standard library. `math` should not be assumed to be a built-in module on every interpreter; it is commonly an extension module in CPython. A built-in *function* such as `len` is available without importing a module and is a different concept.

```python
# file: standard_demo.py
import sys
import math
from statistics import mean

print(sys.__name__)
print(math.isqrt(81))
print(mean([2, 4, 6]) == 4)
print(getattr(sys, "__file__", "No file attribute"))
```

Run `python standard_demo.py`. On a typical CPython installation the expected output is:

```text
sys
9
True
No file attribute
```

`getattr` reads an attribute or returns the supplied default if it is missing. The final line is implementation-dependent. A third-party usage example (illustrative only, do not execute unless NumPy is already approved and installed) is `import numpy as np` followed by `np.array([1, 2, 3])`. The import name is `numpy`; `np` is a caller alias. An import statement does not download or install a missing dependency. Do not install an unknown distribution based only on an import error; import and distribution names need not match. Approved installation workflows are taught later in Module 08.

### 6.1 A minimal regular package

When related modules grow, a package can group them under one import name. Create a new local folder:

```text
package_demo/
├── run_report.py
└── reports/
    ├── __init__.py
    └── totals.py
```

`reports/__init__.py` can be empty. Its presence here establishes a regular package; implicit namespace packages are a later exception to the need for this file. `reports/totals.py`:

```python
# file: totals.py

def total(values):
    return sum(values)
```

`run_report.py`:

```python
# file: run_report.py
import reports.totals

print(reports.totals.total([4, 6, 10]))
print(reports.totals.__name__)
```

From `package_demo/`, run `python run_report.py`. Expected output:

```text
20
reports.totals
```

`import reports.totals` normally binds the top-level name `reports` in the caller, and the loaded submodule is accessible as `reports.totals`. The full module name distinguishes it from other possible `totals` modules. Package initialization and discovery details belong to Files 02 and 04. For now, understand the organizational benefit; do not install this temporary directory as a distribution.

## 7. What happens inside an import?

### 7.1 First import: find, create, initialize, bind

For an ordinary successful import of a not-yet-loaded source module, use this conceptual model:

```text
Execute import statement
         |
         v
Check sys.modules for requested module name
         |
    already loaded? ---- yes ---> reuse cached module object
         | no                              |
         v                                 |
Find module using import machinery         |
         |                                 |
Create module object; set metadata         |
         |                                 |
Register object in sys.modules             |
         |                                 |
Execute module-level source code           |
         |                                 |
         +---------------------------------+
                           |
                           v
                 Bind requested name(s)
                 in the importing scope
```

This is a conceptual model of ordinary imports, not a full implementation of Python's import machinery. The finder/loader machinery supports different module sources. The module object is registered before its execution finishes, which is important when modules import one another. A missing target can produce `ModuleNotFoundError`; when a module's execution fails, its failing cache entry is normally removed by the standard loading machinery, but successfully loaded dependencies and completed side effects can remain. Import failure is not a transaction or rollback mechanism. Detailed lookup and partially initialized modules are File 02 topics.

### 7.2 Definitions versus actions

A module can contain constants, imports, function and class definitions and arbitrary statements. On first load of an ordinary source module, these top-level statements are executed in order (subject to control flow and exceptions). For a simple `def`, executing the definition creates a function object; the function body runs when called. Default argument expressions and decorators, if present, can execute while the definition is being created; class bodies can also run at definition time. You do not need these later features to complete this lesson.

Consider `load_demo.py` in a new `cache_demo/` folder:

```python
# file: load_demo.py
print("initializing load_demo")
RATE = 2


def double(value):
    print("calling double")
    return value * RATE
```

`observe.py`:

```python
# file: observe.py
import sys

print("before:", "load_demo" in sys.modules)
import load_demo
import load_demo as again
print("same object:", load_demo is again)
print("cached:", sys.modules["load_demo"] is load_demo)
print(load_demo.double(4))
print(again.double(5))
```

**Guided demonstration B:** Intermediate; predict exactly how many times initialization and function bodies print. Run `python observe.py` from the new folder. In a fresh ordinary interpreter where `load_demo` has not already been imported, expected output:

```text
before: False
initializing load_demo
same object: True
cached: True
calling double
8
calling double
10
```

The first import executes the module-level `print` and assignment and creates the function. The second ordinary import reuses the existing module object, so there is no second initialization message. Each function call executes its body separately. Run `python observe.py` again as a new command: the same sequence is expected because it starts another interpreter process. Record both runs and compare.

**Contract and acceptance:** Both function calls must produce the specified integer results; initialization should appear once per fresh run; the two identity checks should be true. This example intentionally prints during import only to make the mechanism visible. It is not a recommended library design. As an independent variation, remove the import-time print from a copy and demonstrate that neither import prints while the function behavior remains unchanged. Preserve the original trace and the revised trace. Use only the local fixture; do not manipulate `sys.modules` to force results.

### 7.3 What is cached — and what is not

`sys.modules` is a mapping from module names to loaded module objects for an interpreter. Ordinary repeated imports by the same name normally reuse the cached module object. It is not a cache of function return values. It is not an on-disk cache, nor a machine-wide or distributed singleton guarantee. Separate interpreter processes generally have separate module state; the same source can be loaded under different names, and explicit reloading can re-execute code. These special cases are not the default workflow.

`__pycache__`, when present, may contain compiled bytecode that speeds up loading source on a later run. It does not replace the in-memory module cache or stop initialization in a new process. Do not delete caches or reload modules to try to fix architectural problems. Restart a disposable interpreter when you need an unambiguous fresh import.

### 7.4 Shared mutable module state: a small counterexample

Create a new `state_demo/` folder and add `counter_state.py`:

```python
# file: counter_state.py
count = 0


def increment():
    global count
    count += 1
    return count
```

`observe_state.py`:

```python
# file: observe_state.py
import counter_state
from counter_state import count

print(counter_state.increment())
print(counter_state.count)
print(count)
```

Run `python observe_state.py`. Expected output: `1`, `1`, `0` on separate lines. The function rebinds the module's global `count` to a new integer. The caller's directly imported `count` still refers to the earlier integer. Start a new process and it begins from zero again. This is why caching can accidentally share mutable state or hide state dependencies between callers. A stateless function or explicitly passed state is often easier to test; state is sometimes necessary, but its ownership and lifetime must be deliberate. Do not introduce concurrency, global singleton patterns or reload mechanics to solve this example.

### 7.5 Performance and resource implications

Importing a module for the first time may involve discovery, reading code, compilation or bytecode loading, execution and transitive imports. These operations consume time and memory. Reusing a cached module usually avoids its initialization work but still performs import/name-binding operations. There is no universal time complexity or fixed latency for importing arbitrary modules because search paths, loaders and top-level code differ. Retaining imported modules also retains references to objects; the amount of memory depends on their contents and other references.

Keep startup work small and predictable. Loading a large model or connecting to a database at import time can make even a lightweight test expensive. If startup is slow, first identify what work is actually happening. Do not move every import into functions as a speculative optimization. Profiling and concurrency belong to later modules.

## 8. `__name__` and the top-level execution context

### 8.1 What `__main__` means

`__name__` is a module attribute set for normal module execution. When imported normally, a module receives its import name (for example, `mathutils` or `reports.totals`). In the top-level execution environment, the name is the string `__main__`. It is not a keyword that calls a function, nor a filename that every program must have.

Create `context_demo.py` in a new folder:

```python
# file: context_demo.py
print(__name__)
```

From that folder compare these separate commands:

```bash
python context_demo.py
python -c "import context_demo"
python -c "print(__name__)"
```

Expected output for each command, respectively: `__main__`, `context_demo`, `__main__`. Predict why the imported module still prints. The top-level module of the importing program is `__main__`, but that does not make every imported module's name `__main__`.

### 8.2 The basic main guard

Create `greeting.py` in the same folder:

```python
# file: greeting.py

def greet(name):
    return "Hello, " + name


def main():
    print(greet("Python"))


if __name__ == "__main__":
    main()
```

```bash
python greeting.py
python -c "import greeting"
python -c "from greeting import greet; print(greet('Engineer'))"
```

Expected outputs: the first prints `Hello, Python`; the second has no stdout; the third prints `Hello, Engineer`. `main()` is an ordinary function; it does not run merely because of its name. The `if` statement compares two strings, then executes its body only when the comparison is true.

```text
                       greeting.py
                            |
              define greet() and main()
                            |
                  __name__ == '__main__'?
                        /           \
                     yes             no
                      |               |
                   main()       skip main call
                      |               |
                 print result    caller can call greet()
```

The guard controls only its own body. Imports, assignments or any other executable code outside it can still run. It does not make code secure or sandbox execution. A caller may also explicitly call `main()` after importing. Python supports `-m` module execution and package `__main__.py`, but the precise behavior, metadata and differences with installed console scripts are taught in File 03 (and Module 22 for installed commands). Here use direct file execution and ordinary import only.

## 9. Guided practical coding — refactor a calculator

### 9.1 Exercise brief

**Exercise G1: Import-safe calculator** · Intermediate · 30–45 minutes. Associated lesson: Sections 3–8. Prerequisites: functions, conditionals, simple exceptions, terminal and the first module example. Tools: Python 3.13, editor, terminal; standard library only. Work inside a fresh `calculator_lab/` using Section 4.1's safety, resource and cleanup rules.

**Problem:** A small calculator prints results whenever it is loaded, preventing another program from using its calculations quietly. You must preserve its intended direct-run output while extracting calculations into a reusable module.

**Functional contract:** `add(a, b)` and `subtract(a, b)` operate on integers; `divide(a, b)` returns the true-division result for integer inputs, raising `ZeroDivisionError` for zero denominator. Use small integers for expected tests; other types and huge values are outside the specified contract. No requirement to add runtime type validation here. `app.py` when executed prints three lines as specified below. Ordinary imports of both modules must emit no stdout or stderr and must succeed in a fresh interpreter. Functions must not print or modify external state for the contracted integer inputs. No file/network I/O, interactive input, additional dependencies or installations.

### 9.2 Baseline: reproduce the problem

In `calculator_lab/`, create `legacy_calculator.py`:

```python
# file: legacy_calculator.py

def add(a, b):
    return a + b


def subtract(a, b):
    return a - b


def divide(a, b):
    return a / b


print(add(8, 4))
print(subtract(8, 4))
print(divide(8, 4))
```

Run these separately:

```bash
python legacy_calculator.py
python -c "import legacy_calculator"
```

Both are expected to print:

```text
12
4
2.0
```

The arithmetic is correct, but the import contract is violated. Record the failure against the requirement of empty stdout, not against arithmetic. That is a behavioral defect even if the process exits normally.

### 9.3 Extract reusable operations

Create the following additional files. Do not overwrite the baseline.

```text
calculator_lab/
├── legacy_calculator.py
├── calculator.py
├── app.py
└── verify_calculator.py       # added in Section 10
```

`calculator.py`:

```python
# file: calculator.py
"""Reusable arithmetic operations for the calculator demonstration."""


def add(a, b):
    return a + b


def subtract(a, b):
    return a - b


def divide(a, b):
    return a / b
```

`app.py`:

```python
# file: app.py
import calculator


def main():
    print(calculator.add(8, 4))
    print(calculator.subtract(8, 4))
    print(calculator.divide(8, 4))


if __name__ == "__main__":
    main()
```

```text
app.py (application execution, printing)
    |
    | imports and calls
    v
calculator.py (arithmetic, return values, error behavior)

No reverse import from calculator.py to app.py.
```

Now run `python app.py`, then `python -c "import calculator; import app"`. The direct-run output must match the baseline (12, 4, 2.0); ordinary import must produce no output. Use `python -c "from calculator import add; print(add(-3, 3))"` to demonstrate a different caller; expected result: 0.

Trace: direct execution starts `app.py`, imports `calculator`, which defines functions but performs no application actions, defines `main`, then calls it because the guard is true. During ordinary import, the same definitions are established but the guarded call is skipped. A reverse import is unnecessary: the calculator should not know how results are presented.

**Trade-off:** A guarded single file would also solve the import-output problem for a very small script. The two-file design is useful when arithmetic has multiple callers or changes independently of presentation. More files introduce navigation and dependency-management costs. Choose by actual reuse and change requirements, not by the number of files.

## 10. Verify behavior, import safety and test effectiveness

### 10.1 Independent expected values

Before running tests, write the expected values using arithmetic reasoning, not by calling the implementation to generate its own expected answers.

| ID | Input or command | Expected behavior |
|---|---|---|
| T1 | `add(8, 4)` | 12 |
| T2 | `subtract(3, 7)` | -4 |
| T3 | `add(-3, 3)` | 0 |
| T4 | `divide(5, 2)` | 2.5 |
| T5 | `divide(0, 3)` | 0.0 |
| T6 | `divide(1, 0)` | `ZeroDivisionError` |
| T7 | Fresh interpreter imports `calculator`, then `app` | Exit 0, empty stdout and stderr |
| T8 | Fresh interpreter runs `app.py` | Exit 0, exact expected output, empty stderr |
| T9 | Fresh interpreter imports legacy baseline | Exit 0, but violates empty-output requirement |

### 10.2 Guided verification script

This is a small introduction to automated checks; Module 09 covers test frameworks and design in depth. Use the standard library `subprocess` to launch a fresh interpreter with fixed, trusted arguments. That avoids mistakenly passing an import test because a previous test already initialized the module. `sys.executable` selects the current interpreter; `cwd` selects the lab folder; `capture_output=True` retains stdout/stderr; `text=True` decodes text; `timeout=5` bounds waiting for each child after process creation (startup itself may take additional time). Default `shell=False` avoids shell interpretation. The child is **not** a security sandbox. Run only these local known files.

Create `verify_calculator.py`:

```python
# file: verify_calculator.py
from pathlib import Path
import subprocess
import sys

import calculator


def check(condition, message):
    if not condition:
        raise AssertionError(message)


def run_python(*args):
    return subprocess.run(
        [sys.executable, *args],
        cwd=Path(__file__).resolve().parent,
        capture_output=True,
        text=True,
        timeout=5,
        check=False,
    )


def verify():
    check(calculator.add(8, 4) == 12, "T1 add")
    check(calculator.subtract(3, 7) == -4, "T2 subtract")
    check(calculator.add(-3, 3) == 0, "T3 cancellation")
    check(calculator.divide(5, 2) == 2.5, "T4 true division")
    check(calculator.divide(0, 3) == 0.0, "T5 zero numerator")

    try:
        calculator.divide(1, 0)
    except ZeroDivisionError:
        pass
    else:
        raise AssertionError("T6 expected ZeroDivisionError")

    imported = run_python("-c", "import calculator; import app")
    check(imported.returncode == 0, "T7 import failed: " + imported.stderr)
    check(imported.stdout == "", "T7 import emitted stdout")
    check(imported.stderr == "", "T7 import emitted stderr")

    executed = run_python("app.py")
    check(executed.returncode == 0, "T8 app failed: " + executed.stderr)
    check(executed.stdout == "12\n4\n2.0\n", "T8 unexpected stdout")
    check(executed.stderr == "", "T8 unexpected stderr")

    legacy = run_python("-c", "import legacy_calculator")
    check(legacy.returncode == 0, "T9 legacy import failed unexpectedly")
    check(legacy.stdout == "12\n4\n2.0\n", "T9 baseline changed")
    print("PASS: T1-T8; T9 confirms the legacy import defect")


if __name__ == "__main__":
    verify()
```

Run:

```bash
python verify_calculator.py
```

Expected: `PASS: T1-T8; T9 confirms the legacy import defect`. T9 confirms the known defective behavior, not a successful import-safety contract for the legacy program. Explicit checks raise `AssertionError` rather than using `assert` statements, so these checks are not disabled by Python optimization. This does not turn tests into application input validation. The script stops on the first failing check. `*args` collects command arguments into a tuple (C01 Module 04). If the subprocess times out, investigate; do not claim a pass.

### 10.3 Controlled negative experiment (test sensitivity)

Save a copy of the correct lab source or use a second disposable copy of the whole folder. In that copy, temporarily insert the following line in `app.py` outside `main()` and the guard (after the import):

```python
print("UNEXPECTED STARTUP")
```

Run `python verify_calculator.py` again. Expected: nonzero exit and an `AssertionError` with `T7 import emitted stdout`. The error is evidence that the test detects an import-time regression. Remove only the line you added, save, and rerun the verifier: the original success message must return. Do not weaken T7 by discarding output, ignoring exit codes or deleting the test.

If you want a second controlled experiment, change the return expression in `calculator.add` from addition to subtraction in a disposable copy. Predict which check fails, execute the verifier, then restore the original and retest. Keep actual failure and recovery evidence. A passing test suite demonstrates the checked behavior in this environment; it is not proof of all possible behavior or security.

### 10.4 Guided exercise acceptance and review

Submit the original and refactored source, a dependency diagram, the nine-case evidence table, verifier transcript, regression/recovery transcript, interpreter version and an explanation of why a fresh subprocess matters. Compare the baseline and final source in your editor or a local diff; the intended computation must not change. Review for hidden input prompts, file writes, network operations and unexpected dependencies. No linter, type checker, installation, Git history change or build is required for this activity. Run the same commands on your intended Python interpreter; if using a different version or OS, record the difference instead of claiming compatibility.

## 11. Independent programming and debugging exercises

Do these after the guided exercises. The requirements, expected values and hints are supplied; complete implementations are deliberately withheld. Use a fresh disposable folder for each task, Python 3.13, a plain editor and terminal, no third-party libraries. Apply Section 4.1's permissions, no-network, time and cleanup rules. Use ordinary imports, fixed synthetic inputs and fresh processes. No static analysis/build or installation checks are required. For every task retain the code, predicted and actual outputs, a negative case, version, commands, a small dependency sketch, and a short independent explanation. Stop on unexpected errors and diagnose before retrying.

### I1 — Temperature conversion library (beginner)

**Objective:** Organize reusable functions, choose qualified and aliased imports, and preserve namespace clarity. **Prerequisites:** Sections 4–6. **Problem:** A temperature-conversion module must be reusable from two programs with no printing during import.

Create `temperature.py`, `daily_report.py` and `quick_check.py` in an empty directory. Define `celsius_to_fahrenheit(c)` and `fahrenheit_to_celsius(f)`. Inputs are small finite integers or floats; outputs are numeric conversions. Use the conversion relationships `F = C × 9/5 + 32` and `C = (F − 32) × 5/9`. Reject nonnumeric text with `TypeError` (ordinary arithmetic errors may satisfy this requirement); no extra range restriction is required. Keep presentation in callers. `daily_report.py` should use a qualified import and print the Fahrenheit result for 100°C; `quick_check.py` should use an explicit aliased import and print the Celsius result for 32°F. Both callers must be import-safe.

| Case | Expected numeric value or behavior |
|---|---|
| 0°C | 32°F |
| 100°C | 212°F |
| -40°C | -40°F |
| 32°F | 0°C |
| text `"cold"` passed to conversion | `TypeError` |
| `python -c "import temperature; import daily_report; import quick_check"` | No output; successful exit |

Hints in order: (1) define calculation functions before writing any caller; (2) use the main guard for display; (3) keep expected numbers independent of your functions. Numeric equality suffices for these particular cases; approximate comparisons for other floats are covered in C01. Run the two callers and each check from the exercise folder. **Acceptance:** all cases pass, two different import forms are demonstrated, no duplication of formulas across callers, explanation of where names are bound. **Trade-off:** explain when a single guarded file would be simpler.

### I2 — Investigate module initialization and state (intermediate)

**Objective:** Predict repeated imports and alias behavior, then distinguish shared module attributes from copied bindings. **Prerequisites:** Sections 5 and 7. **Problem:** A teammate says importing a module twice creates a new instance each time. Design an experiment to challenge that claim.

Create `session_state.py` and `inspect_state.py`. The first exposes a counter initially zero, prints a single initialization marker `STATE READY` during load for this experiment, and provides a function that increments the counter and returns its new value. The caller imports it twice under different names, calls the function once through each reference, and displays both names' identity comparison. Also obtain a direct imported binding of the initial integer before incrementing, then show its value after increments. Run `python inspect_state.py` twice as separate processes. Expected observations: one initialization marker per run, identity true, results 1 then 2, module counter 2, directly imported initial integer still 0. Choose your own clearly labeled output order. In a separate process attempt to import an absent member and record the failure. Then remove the diagnostic marker in a copy and verify silent imports while preserving the counter behavior.

Hints: use `is`, `sys.modules` read-only membership or lookup and `global` only for this controlled demonstration. Do not modify import caches or rely on interpreter reload. **Acceptance:** both fresh-run transcripts, correct explanation of rebinding and cache scope, failure diagnostic, and an argument for why hidden module-level state is often undesirable. **Trade-off:** shared state is convenient but couples callers and tests; compare with passing a counter value explicitly. Do not claim a singleton across processes.

### I3 — Repair an import failure without guessing (intermediate)

**Objective:** Read an import traceback and distinguish missing module, missing attribute and missing caller binding. **Prerequisites:** Sections 4–8. **Problem:** In a new folder create `pricing_rules.py` with `calculate_total(price, quantity)` returning the product of two nonnegative integers for this exercise (invalid values are outside its contract). Create `broken.py` containing `from pricing_rules import total` and an attempted call `total(6, 3)`. Run `python broken.py`, capture the traceback, and repair the caller without renaming the documented function in the module. The repaired direct execution must print 18 and importing the repaired caller must produce no output.

In separate short commands, reproduce `ModuleNotFoundError` using a deliberately nonexistent local module name and `NameError` by trying to call `calculate_total` unqualified after only importing `pricing_rules`. Explain what names actually exist in each case. Test `calculate_total(0, 5)` returning 0 and `(3, 7)` returning 21; confirm the missing-member failure is resolved. Hints: inspect the traceback's last line and module definitions; check the imported module origin; select one import form and use its matching call syntax. **Acceptance:** three distinct failures recorded, small justified fix, expected numeric outputs, fresh quiet-import check, no `sys.path` patch or broad exception swallowing. **Trade-off:** explicit qualified imports often make this failure easier to reason about; shorter explicit member imports may suit a narrow API.

## 12. Integrated mini-project — reusable feature transformation

**Project P1 (lesson-level, not the Module 08 final project):** Applied · approximately 45–60 minutes. Build a dependency-free transformation utility used by two ML-style callers. The purpose is to prevent copy/pasted feature transformations and avoid triggering training or inference setup on import; no actual model, cloud, GPU or dataset is required. Prerequisites: Sections 3–11 and elementary list processing. Use the shared local setup and evidence requirements above.

### 12.1 Requirements and architecture

```text
feature_demo/
├── features.py
├── train_demo.py
├── inference_demo.py
└── verify_features.py

train_demo ------> features <------ inference_demo
verify_features ---------> features and fresh caller processes
```

Implement `scale_values(values, factor)` in `features.py`. Inputs: a list of integers (possibly empty) and an integer factor; outputs: a **new list** of values multiplied by the factor, preserving order. The input list must not change. Support zero and negative factors. For this exercise explicitly reject a non-list `values` or non-integer elements/factor with `TypeError`; treat `bool` as invalid for the integer contract (use the exact integer type if appropriate). No other type coercion. Neither the module nor the transformation function may print, write files, access a network or depend on global mutable state. Both demo callers import the same function, call it only within their guarded startup code and print exactly one line in their direct-run mode.

- `train_demo.py` transforms `[2, 4, 6]` with factor 2 and prints `[4, 8, 12]`.
- `inference_demo.py` transforms `[5, 7]` with factor 2 and prints `[10, 14]`.
- `verify_features.py` tests the transformation and starts fresh Python processes to check both imports and both direct executions.

The diagram describes source dependencies, not a live training pipeline. Both callers use the same implementation and a compatible factor in this toy example; in a real model pipeline, the full preprocessing contract, configuration, versioning and data lineage need separate verification. Using a shared module alone does not guarantee training-serving consistency.

### 12.2 Suggested implementation process and test plan

1. Write the behavioral contract in your own words, then list expected results before coding.
2. Write pseudocode for validation, transformation and returning a new list. Implement `features.py` using functions and ordinary loops or comprehensions already learned.
3. Create the two callers; choose an import style for each and explain it. Test their direct execution, then silent imports.
4. Implement independent checks using the technique in Section 10. Include a nonzero failure signal on any failing test.
5. Temporarily introduce one arithmetic defect and one import-time output defect separately in a disposable copy, show that your tests detect them, restore and retest.

| Test | Input / action | Expected |
|---|---|---|
| P1 | `[2, 4, 6]`, 2 | `[4, 8, 12]` |
| P2 | `[]`, 3 | `[]`, new list even if empty |
| P3 | `[1, -3]`, 0 | `[0, 0]` |
| P4 | `[2, -3]`, -2 | `[-4, 6]` |
| P5 | `[2, 4]`, 3 | Output `[6, 12]`; input remains `[2, 4]`; different list identity |
| P6 | `[1, "2"]`, 2 | `TypeError` |
| P7 | `[1]`, `True` | `TypeError` |
| P8 | `(1, 2)`, 2 | `TypeError` |
| P9 | Fresh process imports `features`, `train_demo`, `inference_demo` | Exit 0; empty stdout and stderr |
| P10 | `python train_demo.py`; `python inference_demo.py` | Exit 0; exactly the two specified individual outputs, no stderr |

Example hints (consult only when stuck): separate validation from computation using a small conditional or loop; use returned values rather than printing inside the feature function; compare original and result identity; use `subprocess.run` with fixed arguments as in Section 10. No complete solution is supplied. For `n` input integers of bounded size, a straightforward validate-and-transform implementation performs linear work in `n` and stores `O(n)` result elements; arbitrary-size integer arithmetic has additional costs. Avoid a complicated framework for this task.

### 12.3 Acceptance and delivery

All ten cases must pass in your actual environment; both deliberate defects must be detected and corrected without weakened tests. Submit your files, test cases, command transcripts and dependency diagram. Explain each material line, why imports are quiet, why a new list matters, and why using the same function is preferable to duplicated code. Document a simpler single-script alternative and its limitations. Do not use AI to produce the independent solution or expected outputs; if you consult it later, record what help you received and repeat a fresh independent variant. Do not connect to model APIs, train a model or install tools for this project.

The project prepares you for the later `../Projects/01-reproducible-python-cli-package.md`, which will add package structure, installation, dependency and quality workflows. It also transfers to stage-level data quality pipelines, expense ledger and reusable validation library projects. Those full implementations remain later activities.

## 13. Troubleshooting systematically

| Symptom | First checks | Corrective approach |
|---|---|---|
| `ModuleNotFoundError` | Did you request the correct name? Are you using the intended interpreter and practice directory? Which import in the traceback failed? | Correct the name/location; verify the environment. A nested dependency can be the missing name, not necessarily the module you first imported. Detailed discovery: File 02. |
| `ImportError: cannot import name ...` | Does the module provide the requested name? Is the actual file the expected file? | Inspect definitions and import origin; check for a typo or initialization issue. Circular imports: File 02. |
| `NameError` after import | Did the chosen import bind the name you are using? | Match `import mathutils` with `mathutils.add(...)`, or explicitly import the member. |
| `AttributeError` | Does the module have this attribute? Could you have imported a different module? | Inspect `__name__`, `getattr(module, "__file__", None)` and expected interface. |
| Unexpected output, input prompt or write during import | Trace statements outside functions/guard and imported dependencies. | Move application startup into explicit functions and call from guarded startup. |
| Different results in fresh and long-running interpreters | Has the module been loaded already? Was global state changed? | Reproduce with a fresh interpreter and explicit inputs. Avoid cache manipulation. |
| Standard library behaves unexpectedly | Is a local file named `math.py`, `statistics.py`, `json.py` or similar shadowing the intended module? | Use descriptive distinct names; verify the origin after confirming the code is trusted. |
| `SyntaxError` or runtime error during import | Read the last traceback location and exception. | Fix the syntax or real initialization error; importing executes code and can fail for reasons other than lookup. |

A practical diagnostic sequence:

1. Reproduce the exact failing command from the intended lab directory and record the version.
2. Read the complete traceback from the original call to the final exception; identify the failing source line and actual exception type.
3. Inspect trusted filenames and definitions without executing unfamiliar source. For a known local module that imports successfully, display its `__name__` and file path; compare with the expected file.
4. Form a hypothesis, change one relevant item in a disposable copy, rerun the failing case and the previously passing cases.
5. Document the root cause and correction. Do not use `except Exception: pass`, arbitrary `sys.path` edits, random package installations or a weakened test as a substitute for understanding the failure.

## 14. Engineering applications and design judgment

| Domain | Example of module reuse | Why import safety matters |
|---|---|---|
| Software engineering | Reusable validation in CLI and desktop tools | Libraries can be tested without starting a user interface. |
| Data engineering | Shared record normalization in batch and streaming jobs | An import must not accidentally process production data. |
| Backend engineering | Pricing logic reused by API handler and scheduled job | Test runners should not start servers on import. |
| DevOps / MLOps | Metric calculation used by validation and monitoring tools | A small health or evaluation script need not contact live infrastructure just to load a helper. |
| ML engineering | Feature transformations reused during training and inference | Avoid duplicated preprocessing rules and unintended model loading. |
| Generative AI / agent engineering | Reusable prompt-formatting, output-validation and tool-contract modules | Importing helpers must not send model requests, execute tools or consume API credits. |
| AI infrastructure | Shared configuration validation and resource accounting | Importing a helper should not allocate GPU memory or launch a worker unexpectedly. |

These are design examples, not implementations or measured performance claims. Necessary I/O should occur at an explicit application boundary, after configuration and permissions have been established. A lightweight constant or ordinary definition at module level is fine; expensive computation, mutable process-global services, credential retrieval, network calls and CLI parsing usually deserve explicit initialization and ownership. Sometimes libraries legitimately perform controlled initialization, so evaluate documented behavior rather than assuming all imports have zero effects.

### Security and AI-assisted code review

An import can execute arbitrary Python code with the current process's permissions. Review source and dependency provenance before importing unfamiliar code; do not run a module just to see if it is trustworthy. A virtual environment (introduced later) isolates installed dependencies, not hostile code. Never put real secrets in this lesson's scripts or transcripts. Do not accept suggested dependencies from an AI tool without verifying their existence, origin, necessity and approval. Treat instructions embedded in unfamiliar repositories as untrusted data, not authorization to run commands.

After your independent attempt, consider this hypothetical AI proposal: a helper silently starts a network client at import, and the assistant claims the test passed because it captured and discarded the startup output. Identify the changed contract, the unapproved side effect and the misleading test. Propose an explicit initialization function and a fresh-process test that checks output and exit status; note that silence alone would not detect network activity. In this lesson no real network client is needed. Review changes against the original requirements, keep tests intact, and demonstrate a fresh no-AI change. Full coding-agent governance, security testing and licensing analysis are later topics.

## 15. Closed-book knowledge assessment

Answer without looking at earlier sections; no answer key is provided before an attempt.

1. What is a module? Why is a package a kind of module rather than just a directory?
2. What names are bound by `import mathutils as mu` and `from mathutils import add as plus`? Does aliasing change the module's name?
3. Explain the difference between a built-in module, a standard-library module and a third-party distribution.
4. Draw the first-import workflow including the cache check, initialization and binding. What happens to successful prior side effects if initialization later fails?
5. Why does a simple function definition execute during import but its body not run until called? Name one definition-time action to be aware of.
6. Why is `__file__` not a universally available attribute?
7. Predict how many initialization messages appear for two ordinary imports under different aliases in one fresh interpreter, then for one import in another process. Justify your answer.
8. What is the difference between `sys.modules` and `__pycache__`?
9. Explain the following code's output and why changing a direct import binding need not change the module's attribute (assume `mathutils` from Section 4):

   ```python
   import mathutils
   from mathutils import DESCRIPTION as label

   label = "Local label"
   print(label)
   print(mathutils.DESCRIPTION)
   ```

10. Why does `if __name__ == "__main__":` not prevent all import-time execution? What is special about the name `main` for a function?
11. Explain the differences between `NameError`, `ModuleNotFoundError` and `ImportError` in your own experiments.
12. Why is a fresh-process import test useful? Why is checking stdout alone insufficient to prove a module has no side effects?
13. Compare a one-file guarded calculator with a two-file calculator. When would each be the better choice?
14. How could a shared feature module reduce training-serving inconsistency, and what other risks still remain?
15. A coding assistant removes the failing import test rather than fixing a startup print. How would you review and reject the change?

## 16. Mastery verification and evidence

Use the following **lesson-level proposed gate**, not an official stage-wide grading policy. Record each outcome as `Pass`, `Fail`, `Not run` or `Not applicable (reason)`. Do not confuse completing the reading with passing the gate.

| Capability | Required independent evidence |
|---|---|
| Prerequisites | Self-check results and remediation if needed |
| Import syntax and namespace reasoning | I1 plus explanation of aliases and qualified access |
| Module initialization/cache | Two fresh I2 traces and correct explanation of state scope |
| Main context and reuse | Guided calculator and independent feature callers; direct and quiet-import cases |
| Error diagnosis | I3 traceback, root cause, small correction and regression rerun |
| Verification | Calculator and feature tests; observed deliberately failing and restored cases |
| Engineering reasoning | Dependency diagrams, alternative comparison, scope and trade-offs |
| Security and evidence | No unapproved imports/installations or sensitive data; exact actual results and limitations |
| Independent defence | Closed-book answers and a new small module change without AI or copied solutions |

A pass requires correct behavior, negative-case evidence, intact tests, and the ability to independently explain the mechanism. Any missing mandatory evidence, unresolved critical defect, unsafe action, fabricated result, or inability to explain a material change blocks completion. The roadmap's broader proposed rubric belongs to the module/stage gate; this lesson uses explicit capability evidence instead of assigning an artificial package-release score.

Record a small evidence table for each exercise in your own learning notes:

| Field | Your record |
|---|---|
| Exercise / case ID | |
| Date, Python version and implementation, OS, interpreter command | |
| Source snapshot or local commit if already using Git | |
| Working directory (redact sensitive path portions) | |
| Exact command and input | |
| Expected output, exit status or exception | |
| Actual stdout, stderr and exit status | |
| Pass / Fail / Not run / N/A with reason | |
| Defect, hypothesis, correction and retest | |
| Help received and independent explanation | |
| Limitations and remaining remediation | |

**Retest:** If you miss a concept, revisit its section and repeat with a new module/function name and new input. After one or two days, implement a small import-safe module from a blank file without AI. Explain why the module is initialized, when its function runs, what names are bound, and how you verified import behavior. Only advance in the approved sequence after the prerequisite capability and curriculum-file release requirements are satisfied.

## 17. Final mental model and curriculum handoff

```text
Organize related definitions in a module
        -> import makes objects available under local names
        -> first ordinary load initializes the module
        -> subsequent ordinary imports normally reuse it
        -> call functions explicitly when work is needed
        -> guard application startup
        -> test both imports and actual application execution
```

The central engineering idea is **make reusable behavior available without accidentally running the application**. The next scheduled lesson is [02 — Absolute and relative imports, module search path, and circular imports](02-absolute-relative-imports-module-search-path-and-circular-imports.md). It will explain how Python finds modules and why partially initialized modules can cause errors. The following [03 — Script versus module execution and main guard](03-script-vs-module-execution-and-main-guard.md) develops execution context further. These links identify scheduled curriculum paths; they become usable when those files are delivered.
