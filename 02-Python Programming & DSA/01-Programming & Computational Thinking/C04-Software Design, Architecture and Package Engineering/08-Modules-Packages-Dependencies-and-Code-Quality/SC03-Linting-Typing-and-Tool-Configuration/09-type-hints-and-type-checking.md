# Type Hints and Type Checking

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `08-Modules-Packages-Dependencies-and-Code-Quality/`  
**Subcategory:** `SC03-Linting-Typing-and-Tool-Configuration/`  
**File:** `09-type-hints-and-type-checking.md`  
**Scheduled position:** 10/77 in C04; 10/19 in Module 08 (original filename number 09 preserved).  
**Teaching baseline:** Python 3.13; mypy 1.19.1 selected for the lab; pip 25.1.1 and uv 0.10.0 for continuity. These are teaching selections, not claims about the latest releases or universal production requirements.  
**Level:** Beginner → intermediate → applied engineering.  
**Suggested study:** 5–7 hours plus independent project practice.

## 1. Purpose and measurable learning objectives

Suppose a colleague writes a function that doubles the number of evaluated samples, and another colleague passes the string `"2"` instead of the integer `2`. Python can legally multiply that string by two and return `"22"`. The program may finish without reporting an exception, even though the result violates the intended contract. In an evaluation pipeline, a data transformation or a billing application, that kind of mistake can quietly corrupt downstream results.

A type hint tells a reader and a type checker what kinds of values a component intends to accept and return. A static type checker examines the program without running its normal application paths and reports inconsistencies that it can establish from the available type information. It adds a quality layer to the environment and package organization you already learned. It does not replace boundary validation, tests, security controls or engineering judgement.

By the end of this lesson you should independently be able to:

1. Explain the difference between dynamic Python execution, annotations, static inference and runtime validation.
2. Annotate ordinary module variables, functions, return values and a small class without changing valid behavior.
3. Install and identify mypy in a disposable development environment, select a Python target and check a complete package.
4. Trace the origin of an incompatible type through a function call, collection, return value or imported dependency.
5. Correct a genuine mismatch without adding unjustified `Any`, casts, ignores or exclusions.
6. Distinguish a typed package, an untyped package, a missing installation and a stub-only distribution.
7. Explain what a `.pyi` file and `py.typed` marker do, demonstrate a local stub and check its agreement with runtime behavior.
8. Migrate a small untyped component incrementally while preserving independently established behavior.
9. Combine static type checking with Ruff, runtime tests and review, keeping each gate's purpose distinct.
10. Demonstrate two independent counterexamples: an invalid static call that Python executes and a well-typed program that violates its business rule.

## 2. Prerequisites, learning sequence and boundaries

| Required knowledge | Readiness check | Remediation |
|---|---|---|
| C01 Module 02: values, strings, integers, lists, dictionaries, `None` | Explain the difference between `2` and `"2"` | Trace `type`, conversion and arithmetic examples |
| C01 Module 04: parameters, return values, scope, contracts | Write a two-argument function and predict its result | Revisit function-call contracts and pure functions |
| C02 Modules 06–07: exceptions, validation, CLI | Explain why invalid input should be rejected before calculation | Review boundary validation and exit codes |
| Module 08 SC01 | Import a module without triggering its application startup | Repeat the main-guard lab |
| Module 08 SC02 | Explain interpreter identity, a development group and a locked environment | Repeat the appropriate pip or uv environment exercise |
| Module 08 [File 07](07-ruff-formatting-and-linting.md) | Distinguish formatting, linting and functional tests | Review the five quality layers; record unavailable tools rather than claiming a pass |

Basic class syntax is introduced briefly when needed; mastery of OOP is not a prerequisite. Module 11, `11-Python-Typing-and-Interface-Contracts/`, owns comprehensive typing semantics, protocols, variance, advanced narrowing and interface contracts. If you have studied it already, reuse that knowledge. If you are following numerical module order and have not, do the ordinary annotation and project workflow here first. Module 08 File 11 owns centralized checker and Ruff configuration, discovery and precedence. Module 09 owns the full testing curriculum. Module 16 develops stable library interfaces; Module 22 owns distribution and release verification in depth. Do not move these advanced topics into this introductory workflow.

Study sequence: predict → annotate → check → diagnose → repair → validate → test → examine dependency type information → migrate an existing component → independently build and defend a quality gate.

All labs use small synthetic values, a local terminal and temporary directories outside the curriculum source tree. No GPU, dataset, live API, cloud account or paid service is needed. Code and shell output labelled **expected** are exercise targets, not a report of a run on your computer. If the selected checker is unavailable, complete the runtime labs, record the static steps as not run and return to them in an approved environment; a syntax check is not a replacement for mypy.

## 3. Fundamental concepts and internal mental model

### 3.1 Dynamic typing and gradual typing

A Python value has a runtime type: `42` is an integer object, and `"42"` is a string object. A name is a binding to an object, not a permanently fixed memory slot of the declared type. The interpreter permits many operations as long as the participating objects support them. A type error may therefore appear during a particular execution path rather than when the file is first written.

Python supports gradual typing: engineers may add type information to selected parts of a program while leaving other parts dynamic. This is especially useful when maintaining a large existing repository. The aim is not to annotate every intermediate expression mechanically; it is to make important contracts explicit and to reduce gaps in the checked code over time.

| Term | Meaning in this lesson |
|---|---|
| Runtime type | The actual kind of an object during execution |
| Annotation | Syntax that describes a type expectation, such as `count: int` |
| Static type | The type a checker associates with an expression at a program point |
| Type inference | The checker's deduction of a type from the available expressions, context and control flow |
| Type checker | A tool that analyzes type relationships and reports inconsistencies |
| Type contract | An intended relationship between input, output and state types |
| Behavioral contract | Additional requirements, such as nonnegative counts and correct units |
| Narrowing | Reducing a broad static type after a supported condition or guard |
| Stub | A `.pyi` interface description consumed by a checker |
| Diagnostic | A message describing an analysis finding, usually with a location and code |

### 3.2 What actually happens

```text
                  Python source (.py)
                     /          \
                    /            \
       Interpreter/runtime       Static checker
       execute statements        parse source + annotations
       actual input values       discover imported modules/stubs
       real side effects         resolve symbols, infer types
       actual exceptions         analyze calls, assignments, branches
                    |            |
           output / error        diagnostics / exit status
                    \            /
                     independent tests + human review
```

For ordinary Python code, annotations are not automatically enforced by the interpreter. Some frameworks and decorators explicitly inspect them and implement their own validation or conversion; that is additional runtime behavior, not the default meaning of an annotation. Annotations may also be inspected at runtime, so do not assume they have no runtime implications at all. This lesson uses simple annotations supported in Python 3.13 without postponed annotation evaluation. Advanced forward references and later Python annotation-evaluation changes are deferred.

The static checker builds an analysis model from source and available type declarations. It connects names to declarations, interprets signatures, assigns inferred types to expressions, and checks operations and assignments against those types. This is a conceptual pipeline, not a specification of mypy's exact internal passes or data structures. Static analysis uses approximations: the checker cannot generally know external file contents, actual network responses, business intentions or all dynamic mutations. It can also miss defects in unchecked regions or where type information is inaccurate.

### 3.3 Type correctness is not business correctness

A function with an `int` return annotation can return a mathematically incorrect integer. A list of strings can contain sensitive data. A value of type `float` can be infinite, NaN or outside the permitted domain. A dictionary with string keys can be missing a required key. Type checking alone establishes none of these business or security properties.

Consider a rule: the number of accepted rows must be between zero and the total number of rows. Both `accepted = -5` and `total = 10` have the correct static type, but the first value violates the rule. Conversely, a string from a CLI is a perfectly valid string until you try to use it as an integer count. A typed boundary converts and validates it deliberately.

## 4. Writing useful annotations

### 4.1 Functions and return values

Create a disposable file `double_good.py`.

```python
# file: double_good.py
def double(n: int) -> int:
    return n * 2


if __name__ == "__main__":
    print(double(2))
```

Expected stdout: `4`. The colon after `n` is followed by the parameter type. The arrow introduces the return type. Neither changes the multiplication operation. The function has a precondition that callers supply an integer; it does not itself validate that precondition. For ordinary internal calls, this may be sufficient when callers have already validated external data. A public boundary accepting untrusted objects needs a stronger runtime contract.

A function that performs an operation without producing a useful returned value is often annotated `-> None`. Returning a value incompatible with the declared return type is a checker issue; forgetting a required return on one path can also be diagnosed. `-> None` is not the same as omitting the return annotation.

### 4.2 Module and local variables, containers and inference

```python
# file: annotations_demo.py
DEFAULT_LIMIT: int = 10
LABELS: list[str] = ["pass", "fail"]


def summarize(counts: list[int]) -> dict[str, int]:
    total = sum(counts)  # inferred as int
    result: dict[str, int] = {"total": total}
    return result


if __name__ == "__main__":
    print(summarize([2, 3]))
```

Expected stdout: `{'total': 5}`. `list[int]` describes a list intended to contain integer items, while `dict[str, int]` describes string keys and integer values. The notation does not inspect or validate existing list contents. It does not guarantee that a particular key exists. For a growing empty container an explicit annotation can establish the intended item type early: `pending: list[str] = []`. In many contexts inference works without that annotation; use it when it conveys an important contract or resolves ambiguity.

`DEFAULT_LIMIT: int` is an annotation, not enforcement of a constant or immutability. Naming a constant in uppercase is a convention. The checker normally infers simple types from assignments, so `total: int = sum(counts)` is not inherently better than the inferred version. Choose explicit types for public interfaces, state with ambiguous initialization and values crossing boundaries. Let obvious local temporaries be inferred.

### 4.3 Class annotations without an OOP detour

A class is a blueprint for creating objects with attributes and methods. `self` identifies the instance on which a method runs. Here the only state is a nonnegative sample count. The constructor initializes an instance attribute with a type expectation and enforces the value rule for valid integer inputs.

```python
# file: count_demo.py
class SampleCount:
    def __init__(self, value: int) -> None:
        if value < 0:
            raise ValueError("count must be nonnegative")
        self.value: int = value

    def doubled(self) -> int:
        return self.value * 2


if __name__ == "__main__":
    print(SampleCount(3).doubled())
```

Expected stdout: `6`. `self.value` belongs to the instance; it is not shared class-level mutable state. The initializer has a `None` return contract. The instance can still be mutated by a caller; this simple example is not an immutable validated domain model. It assumes callers supply integers; validation of arbitrary input belongs at the boundary. Later OOP and typing modules teach stronger state and interface designs.

### 4.4 Optional values, `object`, and `Any`

`int | None` describes either an integer or the absence of a value. A caller must handle both possibilities before performing an operation that requires an integer. Do not use `if not value` when zero and missing are different states. Use `value is None` when absence is represented by `None`.

```python
# file: optional_demo.py
def choose_limit(value: int | None) -> int:
    if value is None:
        return 10
    return value


if __name__ == "__main__":
    print(choose_limit(None), choose_limit(0), choose_limit(4))
```

Expected: `10 0 4`. The checker can narrow `value` after the `None` branch returns. The runtime condition is also a real check. By contrast, `typing.cast(int, value)` does not convert or validate the object. It returns the same object while changing what a checker is asked to assume. A cast may occasionally be justified by evidence the checker cannot model, but it is not a repair for unknown data.

`object` allows any Python object as an input type but permits only operations justified for the broad type until a guard establishes more. `Any` allows many operations to escape normal static checking and can propagate through expressions and returns. An external JSON decoder may expose `Any`; immediately assign or route the result through an `object`-accepting validator when the shape is not trusted. Do not respond to an incompatible argument by changing every annotation to `Any`.

Python's `bool` is a subtype of `int`; type checkers normally permit booleans where integers are accepted. If the domain rejects boolean counts, enforce this explicitly at runtime. Do not claim that an integer annotation excludes `True`.

## 5. Installing and operating mypy

Mypy is a third-party static type checker. Pyright is another checker with a different implementation, configuration and diagnostic conventions. This lesson chooses mypy to match the roadmap and File 11's planned configuration. It is a development dependency, not a necessary runtime dependency of a plain annotated Python application.

### 5.1 Select one environment deliberately

Create a fresh directory outside your main repository using your editor or file manager and open a terminal there. Confirm Python 3.13 with `python --version`; on Windows, `py -3.13` can select the installed interpreter. If your `python` command points to a different version, use the correct explicit interpreter. In each lab, commands beginning with `python` mean the lab environment's interpreter, not the system interpreter.

POSIX shell, from the lab root:

```bash
python -m venv .venv
source .venv/bin/activate
python --version
python -m pip --version
python -c "import sys; print(sys.executable)"
```

Windows PowerShell, from the lab root (activation is optional):

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pip --version
.\.venv\Scripts\python.exe -c "import sys; print(sys.executable)"
```

On Windows, substitute `.\.venv\Scripts\python.exe` for `python` in later commands. On POSIX, `.venv/bin/python` also works without activation. Do not weaken PowerShell execution policy merely to activate an environment.

Review the package name, source, version and dependencies before installing. The selected mypy release is pinned for comparison, not a security endorsement. Use your organization's approved repository or a reviewed wheelhouse. If public PyPI is permitted, the example below uses it explicitly. Do not change system Python, disable TLS verification, use `sudo pip`, or install arbitrary packages suggested by diagnostics or an AI agent.

```bash
python -m pip install --only-binary=:all: --index-url https://pypi.org/simple "mypy==1.19.1"
python -m mypy --version
python -m pip check
```

Expected: a mypy version identifying `1.19.1`; `pip check` should report no broken declared requirements in a consistent environment. The exact wheel availability depends on the interpreter and platform. A failed installation is a blocker, not a reason to bypass package verification. Pinning only mypy does not pin its transitive dependencies. For repeatability use the reviewed lock or hashed requirements workflow from SC02; record actual installed versions as diagnostic evidence, not a substitute for a lock.

For an existing approved uv project, use the alternative project workflow, not both installers against the same environment:

```bash
uv add --dev "mypy==1.19.1"
uv lock --check
uv sync --locked
uv run --locked python -m mypy --version
```

`uv add` updates the project declaration and normally resolves/synchronizes it. Review the manifest and lock diff before accepting the change. Later commands consume the accepted resolution. For this lesson's standalone lab, use the pip route unless you deliberately establish a uv project. A new checkout's developer environment should reproduce the accepted tool version, rather than relying on a developer's globally installed checker.

### 5.2 Commands and analysis scope

| Command | Purpose |
|---|---|
| `python -m mypy --version` | Verify the tool is available to this interpreter |
| `python -m mypy --python-version 3.13 double_good.py` | Analyze one file using the selected target syntax/types |
| `python -m mypy --python-version 3.13 countkit tests` | Analyze the package and tests recursively from their directories |
| `python -m mypy -p countkit` | Analyze an importable package and its submodules |
| `python -m mypy --check-untyped-defs legacy.py` | Also analyze bodies of unannotated functions |
| `python -m mypy --disallow-untyped-defs countkit tests` | Require complete function annotations in the selected scope |
| `python -m mypy --warn-unused-ignores countkit tests` | Report unnecessary type ignores |
| `python -m mypy --help` | Check available options for the installed release |

`--python-version` sets the target language version for analysis; it does not switch the running interpreter or install packages. The chosen interpreter determines the environment from which the tool starts and normally finds installed typing information. In a controlled cross-environment analysis mypy offers `--python-executable`, but for now keep the checker, dependencies and runtime tests in the same environment. Run from the intended project root, inspect configuration, and name the checked scope explicitly. Do not claim success for an entire repository when only one file was selected.

Expect zero exit status when the selected check succeeds and a nonzero status when it reports errors or cannot complete. Read stderr and stdout, not just the final summary. Error text, exact locations and exit codes can differ with releases or configuration. Do not treat every nonzero status as a successfully reproduced type error: a missing executable or malformed configuration is a different failure.

## 6. Guided Lab A — Static failure, runtime success and inference

**Difficulty:** beginner. **Objective:** show that valid runtime behavior can violate a typed interface. **Prerequisites:** Sections 3–5. **Environment:** Python 3.13 and the selected checker, no additional runtime libraries. Keep the deliberately invalid fixture separate from normal package checks.

The normal contract is `double(2) == 4`. Predict what would happen with a string. Create the following file in the same scratch root as `double_good.py`.

```python
# file: double_bad.py
from double_good import double

print(double("2"))
```

Run these independently, rather than chaining the negative case with the success path:

```bash
python double_good.py
python -m mypy --python-version 3.13 double_good.py
python double_bad.py
python -m mypy --python-version 3.13 double_bad.py
```

| Case | Runtime expectation | Static expectation |
|---|---|---|
| `double(2)` | `4` | Accepted |
| `double("2")` | `22` | Incompatible argument, `arg-type` |

Illustrative diagnostic shape (not a captured tool transcript): `double_bad.py:4: error: Argument 1 to "double" has incompatible type "str"; expected "int"  [arg-type]`. The comment line at the top is included when copying the file; if removed, the line number changes. Interpret the location, actual type, expected type, interface and error code. Replacing the string with an integer fixes an incorrect literal call. At a CLI boundary, conversion and validation are required instead; changing a user's input contract silently is not a general solution.

For inference, create a separate static-only diagnostic file. `reveal_type` is provided by `typing` here so the file is also valid to execute; at runtime it reports the runtime type to stderr, which is not the checker inference.

```python
# file: inference_demo.py
from typing import reveal_type

count = 3
counts = [1, 2]
reveal_type(count)
reveal_type(counts)
```

```bash
python -m mypy --python-version 3.13 inference_demo.py
```

Expected notes identify an integer and a list of integers. The tool may render qualified names such as `builtins.int`. Notes are not errors by themselves. Now independently add a string to the list using `append`, predict the diagnostic and run the checker again. Restore the file after the experiment. Do not put diagnostic-only probes or deliberately failing fixtures in production source.

**Evidence and acceptance:** save exact checker and runtime invocations, tool version, expected and actual status/output, and a short explanation of why the two layers disagree. Show a clean rerun after correction. If mypy cannot run, keep the static requirement open. No build or external data is required. Archive only the source and sanitized transcript; close the lab environment after use.

## 7. Diagnostics and the correction workflow

Most useful checker findings can be traced to one of a few kinds of inconsistency. The examples below are conceptual fragments inside appropriately annotated functions or module scope, not a combined runnable program.

| Typical mypy code | Symptom | Example of a genuine repair |
|---|---|---|
| `arg-type` | Wrong type passed to a parameter | Validate and convert at the boundary |
| `assignment` | Incompatible value assigned to a variable | Correct value source or declared contract |
| `return-value` | Returned expression disagrees with signature | Return the required representation |
| `attr-defined` | Access to an attribute absent from a known type | Use the documented interface, not a misspelling |
| `union-attr` | An operation is invalid for one member of a union | Narrow or handle the missing alternative |
| `operator` | Unsupported operation between known types | Correct operands rather than forcing a cast |
| `import-not-found` | Checker cannot locate the module or stub | Confirm spelling, environment and package installation |
| `import-untyped` | Module is found but usable type information is absent | Use verified stubs, typed version or an adapter |
| `no-untyped-def` | Required function annotation is missing under selected options | Annotate the real contract |

Use this investigation loop:

1. Reproduce the diagnostic with the exact interpreter, checker version, command and configuration. Confirm that the file is in scope.
2. Read the first relevant error; follow the type back to its assignment, function parameter, return value or external library declaration. Downstream errors may disappear when the root issue is fixed.
3. Establish the intended business and type contracts independently. Decide whether the declaration is inaccurate or the code violates a correct declaration.
4. Create a minimal negative or boundary test that expresses the requirement. Do not derive the expected value from the defective implementation.
5. Apply the smallest meaningful correction. Avoid adding `Any`, `cast`, `# type: ignore`, disabling optional checks or excluding the affected module just to turn the gate green.
6. Rerun the checker on the original failing scope, then on the full intended scope. Run unchanged behavior tests. Review the diff and evidence.

A narrowly scoped ignore may be legitimate for a documented checker limitation or known dependency issue. Record the exact code, reason, owner, risk, independent test and removal trigger. Prefer a local stub or typed adapter when it provides a maintainable contract. With `--warn-unused-ignores`, stale ignores can be detected. Blanket suppression of missing imports can let inaccurate types propagate into otherwise annotated code. Do not introduce one as an onboarding shortcut.

## 8. Guided Lab B — Annotate and validate a reusable CLI package

**Difficulty:** intermediate. **Objective:** migrate a small evaluation-count utility to typed boundaries without losing valid behavior. **Prerequisites:** functions, modules, CLI, integer conversion and exceptions. **Tools:** Python 3.13, mypy, `unittest`; no runtime third-party library. All commands below assume a new scratch root with its own selected development interpreter. Keep the File 07 and other labs unchanged.

### 8.1 Requirements and architecture

The tool accepts one nonnegative whole-number count from a command line and returns twice that count. A Python caller may also use its reusable `double_count` function. The CLI accepts text, converts it to an integer using Python's ordinary `int()` parsing, and delegates to the core. The accepted text grammar is whatever `int(raw)` accepts for a string; e.g., surrounding whitespace and a plus sign are permitted. Negative values, malformed integers, wrong argument count and noninteger Python objects are rejected. Boolean counts are rejected explicitly. The CLI emits the decimal result and newline on stdout for success (status 0), or a short error on stderr and no stdout on user error (status 2). The module imports silently.

```text
count-lab/                   # temporary root, not a curriculum directory
├── countkit/
│   ├── __init__.py
│   ├── core.py
│   └── cli.py
└── tests/
    ├── __init__.py
    └── test_count.py
```

Create both `__init__.py` files empty. A flat layout is sufficient here because the lab studies types in a small local package and does not build or distribute it. File 04 owns `src/` installation. `tests` imports `countkit`; `cli` imports `core`; core does not import CLI or tests. The core returns values; the CLI owns output and status handling. Do not put input parsing, network requests or data reads at import time.

### 8.2 Establish the legacy baseline before annotation

Initially use the following `countkit/core.py`. This deliberately untyped implementation handles valid counts but has weak input handling. It is a baseline for valid behavior, not the final contract.

```python
# file: countkit/core.py (legacy)
def double_count(count):
    return count * 2
```

Run `python -c "from countkit.core import double_count; print(double_count(3), double_count(0))"`. Expect `6 0`. Record that valid baseline. Try the call with `"3"` in a separate process: it produces `"33"`, a counterexample against the intended count contract. Merely adding annotations does not fix it.

### 8.3 Introduce the typed core and boundary validator

Replace `countkit/core.py` with the final guided implementation.

```python
# file: countkit/core.py
def require_count(raw: object) -> int:
    if isinstance(raw, bool) or not isinstance(raw, int):
        raise ValueError("count must be an integer, not a boolean")
    if raw < 0:
        raise ValueError("count must be nonnegative")
    return raw


def double_count(count: int) -> int:
    return require_count(count) * 2


def parse_count(raw: str) -> int:
    try:
        parsed = int(raw)
    except ValueError as exc:
        raise ValueError("count must be integer text") from exc
    return require_count(parsed)
```

Read the first guard carefully. The `bool` check is intentional because `isinstance(True, int)` is true. When the guard does not raise, `raw` is narrowed to `int`; the second guard enforces a value constraint the type cannot express. `parse_count` catches conversion errors from `int(raw)` and preserves the original exception as its cause. It assumes the CLI supplied a string; the `object` validator is the arbitrary-object boundary. The ordinary internal function accepts an `int` statically and additionally checks at runtime because the reusable count interface is intentionally defensive. This small duplication of boundary checking is acceptable at this scale; do not add it to every internal arithmetic operation without a reason.

### 8.4 Add application startup

```python
# file: countkit/cli.py
import sys

from countkit.core import double_count, parse_count


def main(argv: list[str] | None = None) -> int:
    args = sys.argv[1:] if argv is None else argv
    if len(args) != 1:
        print("error: expected one count", file=sys.stderr)
        return 2
    try:
        count = parse_count(args[0])
        print(double_count(count))
    except ValueError as exc:
        print(f"error: {exc}", file=sys.stderr)
        return 2
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

`main` can receive a list directly from a Python caller or obtain process arguments if `argv` is `None`. Passing an empty list remains a deliberate empty invocation; replacing the selection with `argv or sys.argv[1:]` would change that contract. Python's `SystemExit` converts the result into a process status only at the application boundary. The checker follows the import and sees that `parse_count` returns the kind of value `double_count` expects.

### 8.5 Independent expected values and automated verification

Create `tests/test_count.py`. The test class is a standard-library collection of test methods. `assertEqual` compares actual and expected values; `assertRaises` verifies that invalid inputs raise the required exception. The subprocess tests check the actual CLI rather than mocking the code under test. `sys.executable` uses the interpreter running the tests; the subprocess has a ten-second timeout.

```python
# file: tests/test_count.py
import subprocess
import sys
import unittest

from countkit.core import double_count, parse_count, require_count


class CountTests(unittest.TestCase):
    def test_core(self) -> None:
        for value, expected in [(0, 0), (3, 6), (11, 22)]:
            with self.subTest(value=value):
                self.assertEqual(double_count(value), expected)

    def test_parse(self) -> None:
        self.assertEqual(parse_count(" +4 "), 4)
        self.assertEqual(parse_count("0"), 0)
        for raw in ["", "3.5", "oops", "-1"]:
            with self.subTest(raw=raw), self.assertRaises(ValueError):
                parse_count(raw)

    def test_boundary(self) -> None:
        for raw in [True, False, -1, "2", 2.0, None, []]:
            with self.subTest(raw=raw), self.assertRaises(ValueError):
                require_count(raw)
        self.assertEqual(require_count(0), 0)
        self.assertEqual(require_count(5), 5)

    def test_cli(self) -> None:
        for args, expected in [(["4"], "8\n"), (["0"], "0\n")]:
            with self.subTest(args=args):
                result = subprocess.run(
                    [sys.executable, "-m", "countkit.cli", *args],
                    capture_output=True, text=True, timeout=10, check=False,
                )
                self.assertEqual(result.returncode, 0)
                self.assertEqual(result.stdout, expected)
                self.assertEqual(result.stderr, "")
        for args in [[], ["-2"], ["nan"], ["1", "2"]]:
            with self.subTest(args=args):
                result = subprocess.run(
                    [sys.executable, "-m", "countkit.cli", *args],
                    capture_output=True, text=True, timeout=10, check=False,
                )
                self.assertEqual(result.returncode, 2)
                self.assertEqual(result.stdout, "")
                self.assertTrue(result.stderr.startswith("error:"))

    def test_import_safe(self) -> None:
        result = subprocess.run(
            [sys.executable, "-c", "import countkit.cli; print('ready')"],
            capture_output=True, text=True, timeout=10, check=False,
        )
        self.assertEqual(result.returncode, 0)
        self.assertEqual(result.stdout, "ready\n")
        self.assertEqual(result.stderr, "")


if __name__ == "__main__":
    unittest.main()
```

Run from `count-lab/`:

```bash
python -m countkit.cli 4
python -m countkit.cli -2
python -m unittest discover -s tests -v
python -m mypy --python-version 3.13 --disallow-untyped-defs --warn-unused-ignores countkit tests
```

Expected: `8`, a controlled negative-count error, five passing test methods and no checker errors in the selected positive scope. The checker expectation is not an assertion about an unexecuted tool. Some `unittest` test methods include multiple subtests. The count of methods is not a measure of all possible behaviors.

### 8.6 Controlled failure 1: a genuine interface mismatch

Create the following scratch file at the lab root; do not add it to the positive package scope.

```python
# file: wrong_call.py
from countkit.core import double_count

print(double_count("4"))
```

Run mypy on `wrong_call.py` and then run Python on it separately. Expected static `arg-type`; expected runtime `ValueError`, because the final core is defensive. The earlier `double_bad.py` did not validate. Explain why these two otherwise similar functions behave differently. Correct the call to `double_count(4)` and rerun both. A caller with arbitrary text should instead use `parse_count` first.

### 8.7 Controlled failure 2: a type-correct behavioral defect

Save a copy of the original `core.py` outside the checked package. After each edit **and** restoration, use the following command from the disposable Lab B root before running a fresh process:

```bash
python -c "from pathlib import Path; from importlib.util import cache_from_source; Path(cache_from_source('countkit/core.py')).unlink(missing_ok=True)"
```

This removes only the default generated bytecode cache for the scratch `core.py` under the ordinary lab interpreter settings. CPython can reuse timestamp-based cached bytecode when a rapid edit leaves both the recorded modification time and source size unchanged. A one-character operator mutation and immediate restoration can trigger this issue. Do not remove caches from shared repositories, system directories or other interpreters. If your environment uses a custom cache prefix or optimized bytecode, confirm the actual local cache path first. `-B` alone prevents writing bytecode but does not guarantee that existing bytecode is ignored. Use a fresh interpreter for each check as well; a running interpreter may retain an already imported module. These are different caching mechanisms.

 Temporarily change `return require_count(count) * 2` to `return require_count(count) + 2`. Predict the output for 0, 2 and 3. Notice that 2 happens to produce the same result under both implementations; relying on that sole example would miss the bug. Rerun mypy on the same scope and the unchanged test suite. The mutation has no inherent type mismatch, but the runtime tests should fail. Restore the original file, repeat the targeted cache cleanup and rerun both. Do not edit expected values, remove tests or add suppressions to obtain a pass.

### 8.8 Design and acceptance

The core computation is constant in the number of input records; Python arbitrary-precision integer costs still depend on integer magnitude, and conversion costs depend on text length. This tiny local exercise does not benchmark time or memory. Real services require request size limits, bounded workloads and explicit numeric domains. The CLI is intentionally local and handles small input. No network or database access is necessary.

Deliver the complete scratch package, original and repaired diffs, five-method test transcript, both negative-control transcripts and version manifest. Acceptance requires unchanged valid baseline, correct rejection of invalid inputs, import safety, genuine checker diagnostics on the bad caller, a type-correct mutation detected by tests, restoration and a clean positive checker run. If the checker is unavailable, label the static portion blocked. Explain why `object` is useful for `require_count` and why replacing it with `Any` would reduce confidence. Leave the curriculum files untouched.

## 9. Dependency type information — typed libraries, untyped libraries and stubs

### 9.1 Separate runtime imports from checker imports

A dependency can be installed correctly yet provide no type information usable by your checker. Conversely, a separately installed stub can make a static import appear valid even when its runtime implementation is missing. Diagnose these as two independent questions: **can Python import and execute the actual implementation?** and **can the checker discover and trust its type interface?**

| Situation | Runtime | Static analysis | Engineering response |
|---|---|---|---|
| Standard-library module | Normally supplied with the interpreter | Checker usually ships standard-library interface descriptions from typeshed | Verify the target Python version |
| Installed package with inline annotations and `py.typed` | Implementation available | Checker can consume the package's published type information | Check version compatibility and real behavior |
| Installed package with bundled `.pyi` and typing support | Implementation available | Checker uses supplied interface descriptions | Verify declarations match the release |
| Installed untyped package | May work perfectly | Checker may report `import-untyped` or use incomplete information | Prefer maintained compatible stubs or a narrow adapter |
| Stub-only distribution installed, implementation absent | Import can fail | Static analysis can still find interface declarations | Install the actual approved runtime dependency |
| Neither implementation nor stub present | Import fails | Checker can report `import-not-found` | Diagnose interpreter, package name and installation |
| Stub disagrees with implementation | Code may run but return a different type | Checker reasons from the stub's contract | Correct or replace the stub; test the real dependency |

Typeshed is a maintained collection of interface descriptions for the standard library and selected third-party libraries. A type stub is not executable business logic. A `.pyi` file normally gives a checker signatures, variables, classes and other declarations. When a corresponding `.pyi` is selected by the checker, the `.py` implementation is not the source of type information for that module. Ordinary Python imports do not execute `.pyi` stubs as implementations.

The `py.typed` marker is a packaging convention for installed packages distributing supported type information. Merely adding it to a package directory is not sufficient if it is omitted from the built wheel. Conversely, a fully stub-only distribution following the typing specification uses its stub package naming convention and ordinarily does not need the marker for complete stubs. Partial stub packages have additional rules. These details matter for library publishers and will be revisited in Module 22. The local source demonstration below requires neither a wheel nor a marker; that does not test installed-package discovery.

### 9.2 Diagnose missing information safely

From the project's intended interpreter, use `python -m pip show <distribution-name>` with the actual distribution name (not always the import name). For an already reviewed import package, locate it with a read-only inspection such as `python -c "import importlib.util; print(importlib.util.find_spec('countkit'))"` from the Lab B root. A top-level spec lookup does not prove the module will initialize successfully. For dotted names the lookup may import a parent package, so inspect only trusted code. Check the runtime separately with a known benign operation or an import smoke test. Record the module location and version before investigating type information.

If the dependency is available but mypy reports missing type information, check its release documentation for inline types, a bundled `py.typed` marker or a supported stub package. A published stub distribution may have a name such as `types-requests` (for the `requests` library). Do not install a guessed `types-` name automatically. Confirm the publisher, compatibility with the actual installed implementation, supported Python versions, dependency constraints and license. Record the reviewed stub version as a development dependency. Stubs may be released independently of runtime packages and can lag behind or anticipate their APIs. Verify that both are compatible. Do not infer licensing clearance from a package name.

When no trustworthy stubs exist, an adapter can reduce the untyped surface. A small local stub describing the exact operations used by your application is one option. It should not invent methods, return types or guarantees merely to make a checker pass. Consider a runtime validator receiving `object` where external values cross the trust boundary. If you cannot establish the type contract, retain the uncertainty and report it rather than declaring an arbitrary return type. Explicitly track gaps and revisit them when a typed release becomes available.

## 10. Guided Lab C — A local stub, a typed consumer and a lying interface

**Difficulty:** intermediate. **Purpose:** demonstrate the distinction between source implementation, checker-visible contract and runtime truth. **Prerequisites:** Sections 4–9. **Tools:** Python, mypy and unittest; no package downloads or real SDK required. **Setup:** use a separate scratch directory and the same approved checker environment (refer to its interpreter by absolute path if necessary). The local module is synthetic, not an actual external SDK.

```text
stub-lab/
├── legacy_sensor.py
├── legacy_sensor.pyi       # create only after the first experiment
├── consumer.py
├── bad_consumer.py         # isolated negative static fixture
└── test_consumer.py
```

### 10.1 Start with the untyped implementation

```python
# file: legacy_sensor.py
def read_count(channel):
    if channel != "demo":
        raise ValueError("unknown channel")
    return 4
```

```python
# file: consumer.py
from legacy_sensor import read_count


def validated_count(raw: object) -> int:
    if isinstance(raw, bool) or not isinstance(raw, int):
        raise ValueError("sensor did not return an integer count")
    if raw < 0:
        raise ValueError("sensor returned a negative count")
    return raw


def read_double(channel: str) -> int:
    raw: object = read_count(channel)
    return validated_count(raw) * 2


if __name__ == "__main__":
    print(read_double("demo"))
```

```bash
python consumer.py
python -m mypy --python-version 3.13 --disallow-untyped-calls consumer.py
```

Expected runtime output: `8`. Expected static finding before adding the stub: calling an untyped function from typed code (`no-untyped-call`). A local source module is not the same as an installed untyped third-party distribution: this demonstration exercises an untyped function call, not the installed-package `import-untyped` discovery diagnostic. Notice that the runtime guard is valuable even before the type checker knows the library signature.

### 10.2 Add a reviewed local interface description

```python
# file: legacy_sensor.pyi
def read_count(channel: str) -> int: ...
```

The ellipsis represents the absent implementation body in the stub. It tells the checker that the interface accepts a string and promises an integer return. The stub is justified by the tiny known implementation, not by a guess. Keep the stub next to the source in this scratch lab. For an external library, mypy can use a separate stub directory configured with `mypy_path` or `MYPYPATH`; see File 11 for configuration detail. Such a directory must not be added to the runtime path just to make Python import the stub.

Rerun the same checker command. Expected: the untyped-call diagnostic is gone and the consumer is accepted. `python consumer.py` still produces `8`. Create the negative fixture:

```python
# file: bad_consumer.py
from legacy_sensor import read_count

print(read_count(42))
```

```bash
python -m mypy --python-version 3.13 --disallow-untyped-calls bad_consumer.py
python bad_consumer.py
```

Expected static `arg-type` and runtime `ValueError` for unknown channel. Do not add this file to the positive checker scope. Correct the call in a disposable copy to `read_count("demo")`; expect no incompatible-argument diagnostic and runtime `4`. This illustrates the information the checker gained from the stub, not enforcement by the stub at runtime.

### 10.3 Contract tests protect against inaccurate declarations

```python
# file: test_consumer.py
import unittest

from consumer import read_double, validated_count
from legacy_sensor import read_count


class SensorTests(unittest.TestCase):
    def test_dependency_contract(self) -> None:
        raw: object = read_count("demo")
        self.assertIs(type(raw), int)
        self.assertEqual(raw, 4)

    def test_consumer(self) -> None:
        self.assertEqual(read_double("demo"), 8)

    def test_invalid_channel(self) -> None:
        with self.assertRaises(ValueError):
            read_double("unknown")

    def test_invalid_sensor_values(self) -> None:
        for raw in ["4", None, True, -1, 4.0]:
            with self.subTest(raw=raw), self.assertRaises(ValueError):
                validated_count(raw)
        self.assertEqual(validated_count(0), 0)


if __name__ == "__main__":
    unittest.main()
```

```bash
python -m unittest -v test_consumer
python -m mypy --python-version 3.13 --disallow-untyped-defs --disallow-untyped-calls consumer.py test_consumer.py
```

Expected four passing methods and no static findings in the positive scope. Note the direct dependency test: the application's adapter could reject bad values correctly while the dependency silently changed; checking both contracts helps localize the failure.

Now copy `legacy_sensor.py` to a backup outside this root, change only `return 4` to `return "4"`, leave the stub and tests unchanged, and rerun both commands plus `python consumer.py`. If cache reuse is suspected, use the targeted Lab B cache procedure with the local filename `legacy_sensor.py`. The checker still sees the same integer promise from the stub (when checking the consumer and tests, not independently checking the implementation against an equivalent annotation). The runtime tests should detect both the inaccurate dependency and its effect on the consumer. The adapter rejects the returned string rather than silently multiplying it. Restore the source and rerun. Do not modify the stub to claim the wrong return is an integer. If a real new release intentionally changes its return contract, review that change and adapt both the validated interface and stub deliberately; do not just force a cast.

**Trade-off:** a local stub is cheap for one stable function but becomes expensive to maintain for a large fast-changing library. A small adapter can centralize validation without requiring a full third-party stub. A maintained upstream typed version is preferable if it genuinely matches the implementation and upgrade constraints. The lab is local and does not establish `py.typed` distribution correctness, stub package version compatibility or completeness of a vendor's API. For maintained external stubs, mypy's `stubtest` can compare certain runtime interface details to stubs, but it imports the implementation and is not a proof of semantic behavior. Advanced stub generation, distribution and automated compatibility checks are deferred.

**Evidence and acceptance:** preserve the baseline and drifted implementation diffs; expected and actual runtime/checker outcomes before and after adding the stub; all four original tests; runtime drift failure and restoration. Explain why a checker success on the consumer could coexist with a broken provider. Do not proceed on an unresolved checker failure merely because tests are green. Clean up only your disposable files.

## 11. Guided Lab D — Incremental adoption without concealing errors

**Difficulty:** intermediate. **Goal:** identify the checked and unchecked regions of an existing project, then tighten one boundary at a time. **Prerequisites:** Lab A and diagnostic interpretation. **Tools:** Python 3.13 and mypy. Work in a separate scratch root.

```python
# file: migration_demo.py
def legacy_report(n):
    total: int = "3"
    return total + n


def main() -> None:
    print("ready")


if __name__ == "__main__":
    main()
```

```bash
python migration_demo.py
python -m mypy --python-version 3.13 migration_demo.py
python -m mypy --python-version 3.13 --check-untyped-defs migration_demo.py
python -m mypy --python-version 3.13 --disallow-untyped-defs migration_demo.py
```

Predict what each command establishes. Python runs `main` and prints `ready`; `legacy_report` is not called. By default mypy generally skips the bodies of entirely unannotated functions. With `--check-untyped-defs`, it analyzes those bodies but the unannotated parameters and return still lack a precise contract. Here it should report the incompatible assignment. With `--disallow-untyped-defs`, the missing signature is itself a violation. Do not assume that requiring annotations necessarily analyzes an otherwise unchecked function in exactly the same way as `--check-untyped-defs`; the options address distinct problems.

Now implement the repaired version:

```python
# file: migration_demo.py (repaired)
def legacy_report(n: int) -> int:
    total = 3
    return total + n


def main() -> None:
    print("ready")


if __name__ == "__main__":
    main()
```

The business contract for this synthetic exercise is to add a fixed offset of three to an integer. Record independent examples: input 0 → 3, 5 → 8, -3 → 0. Run `python -c "from migration_demo import legacy_report; print(legacy_report(0), legacy_report(5), legacy_report(-3))"`, then check with both flags. The repair changes previously defective behavior; it is not a claim of a purely mechanical annotation refactor. Explain why the old code was wrong, and why checking its file with default options alone was insufficient. Keep the startup behavior unchanged.

### 11.1 A migration strategy for a real repository

| Phase | Engineering work | Exit evidence |
|---|---|---|
| Establish baseline | Select tool version, interpreter, package roots and existing behavioral tests | Reproducible checker and test invocation, known gaps listed |
| Make new code typed | Annotate new public functions and new tests | New code checked; no unjustified ignores |
| Stabilize boundaries | Type shared core functions and adapters before numerous callers | Explicit input/return contracts, validated external input |
| Expand checked scope | Use `check_untyped_defs` while converting older modules | Previously unexamined defects reproduced and repaired |
| Tighten new/owned code | Require complete annotations; examine untyped calls and return leakage | Stronger flags accepted with concrete scope |
| Pay down exceptions | Review remaining stubs and suppressions on a schedule | Owner, issue, risk, tests, removal criterion |

Do not measure progress by raw annotation count alone. A repository could have many `Any` annotations and little actual static protection. A useful progress review asks which risk-bearing interfaces are checked, which untyped dependencies remain, whether a representative bad call is rejected and whether behavior remains correct. If a legacy policy temporarily excludes a component, record its owner, scope and migration date; never describe that component as checked. Avoid making the first adoption commit enormous. Small changes isolate whether a new error came from annotation, dependency version or functional code. The exact strictness flags grouped by `--strict` can change between checker releases; do not blindly copy them from another version. File 11 teaches configuration precedence and per-module policies in depth.

**Independent modification:** add a second function with a partially annotated signature and an incompatible return type. Predict the difference between `--disallow-incomplete-defs`, `--disallow-untyped-defs` and the default check. Correct the function after observing the diagnostic. Record the actual scope, do not change flags simply to hide the defect. This modification is for you to design, not a supplied solution.

## 12. Guided Lab E — Integrate a fail-closed quality gate

**Difficulty:** applied. **Purpose:** combine source formatting, lint, type analysis and tests without treating one as a substitute for another. **Prerequisites:** File 07, Lab B, basic subprocess and CLI knowledge. **Tools:** Python, mypy, Ruff and unittest in a reviewed environment. No external service. Use the Lab B root; put the following small launcher beside `countkit/` and `tests/`.

The quality gate will run from a consistent project root even if invoked from another directory. A tool error or a test failure makes the gate fail. The command list is fixed, not constructed from untrusted user input. `sys.executable` ensures the same interpreter starts each Python module; the subprocess does not use a shell. The gate collects failures across independent checks, then exits nonzero if any failed. An unavailable tool is not a skip or a pass. A timeout is treated as failure. The script does not install anything, apply fixes, access the network or modify tests.

```python
# file: quality_gate.py
from pathlib import Path
import subprocess
import sys

ROOT = Path(__file__).resolve().parent


def main() -> int:
    commands: list[tuple[str, list[str]]] = [
        ("lint", ["-m", "ruff", "check", "--select", "E4,E7,E9,F,I", "countkit", "tests"]),
        ("format", ["-m", "ruff", "format", "--check", "countkit", "tests"]),
        ("types", ["-m", "mypy", "--python-version", "3.13", "--disallow-untyped-defs", "--warn-unused-ignores", "countkit", "tests"]),
        ("tests", ["-m", "unittest", "discover", "-s", "tests", "-v"]),
    ]
    failed: list[str] = []
    for label, args in commands:
        print(f"== {label} ==", flush=True)
        try:
            result = subprocess.run(
                [sys.executable, *args], cwd=ROOT, timeout=60, check=False,
            )
        except (OSError, subprocess.TimeoutExpired) as exc:
            print(f"{label}: {exc}", file=sys.stderr)
            failed.append(label)
            continue
        if result.returncode != 0:
            failed.append(label)
    if failed:
        print("failed: " + ", ".join(failed), file=sys.stderr)
        return 1
    print("all quality checks passed")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

This script deliberately uses explicit scope and command options rather than introducing centralized config prematurely. File 11 will move the policies into `pyproject.toml` and keep the launcher simple. The formatting/linting scope does not include the launcher itself; verify the launcher separately as an exercise, then add it explicitly to the scope if your project policy requires it. The negative static fixtures are intentionally outside these positive check targets, not hidden defects in application source. You should run them separately and verify rejection.

Use the approved File 07 Ruff installation procedure, keeping Ruff as a development dependency. Before the first full pass, run the check-only lint and formatting commands individually. Use Ruff's formatter on the intended source files only after reviewing its planned scope, then inspect the diff and run the unchanged tests. Formatting may change the layout of the copied teaching blocks. Preserve behavior and do not change expected values. If lint reports a finding, diagnose and fix it deliberately. Then execute:

```bash
python -m ruff --version
python -m mypy --version
python -m mypy --python-version 3.13 --disallow-untyped-defs quality_gate.py
python quality_gate.py
```

Expected when tools are installed, source is formatted and all checks pass: four stage headings, zero status and `all quality checks passed`. If a tool is not installed, the gate must return 1 even when the functional tests pass. In a fresh venv without mypy and Ruff, run the launcher using that venv's interpreter to demonstrate the failure. Do not uninstall tools from an active shared project just to reproduce this. The tests still run because they depend only on the standard library. Record each stage independently; the gate's overall status alone cannot identify the root cause.

| Controlled scenario | Expected result |
|---|---|
| Correct typed, formatted source; approved checker tools available | All selected checks pass |
| Wrong static call inserted in checked positive code | Type stage fails; other stages may also fail |
| Change multiplication to addition in core | Type stage can pass; tests fail |
| Checker executable unavailable | Type stage fails, regardless of tests |
| Formatting drift only | Formatter check fails; functional tests may pass |
| Restore correct source and environment | All selected stages pass after verified correction |

Use a backup and one isolated modification at a time; do not combine negative scenarios. If the source is otherwise correct but the tool is unavailable, report not run/blocked for its intended analysis, not a verified finding of bad source. The runner's ability to reject missing tools is a different property from the checker analyzing the code. No external CI job is required. Capture the actual result of an invocation from an unrelated directory and the path to the interpreter. Acceptance includes the clean full gate, an intentional bad call rejected, a type-correct mutant rejected by tests and the missing-tool failure. The gate does not establish full security or production readiness. Keep all dependency installations, scratch environments and subprocesses bounded to authorized local resources; discard only lab-owned files after recording evidence.

## 13. Troubleshooting and engineering trade-offs

### 13.1 Diagnosis by symptom

| Symptom | First evidence to collect | Corrective direction |
|---|---|---|
| `No module named mypy` | `sys.executable`, `python -m pip --version`, `python -m pip show mypy` | Restore the reviewed development environment; do not use a global checker by accident |
| Checker succeeds but a missing package breaks runtime | Actual import smoke test, runtime dependencies, installed stubs | Install the approved implementation; stubs alone are not the library |
| Python imports but mypy cannot resolve it | Import name, checker version, project root, package target and environment | Fix source layout or installed type information; avoid indiscriminate `sys.path` patching |
| `import-untyped` | Installed package and typing support | Verify compatible stubs or narrow a typed adapter |
| Argument mismatch after upgrade | Old/new signatures, release notes, lock diff and behavioral tests | Adapt caller or use a supported compatible dependency |
| Green mypy despite obvious error | Check scope, untyped functions, `Any`, casts, ignores, exclusions | Add coverage, remove unjustified suppression, add negative control |
| Checker complaints after changing Python version | Running interpreter, analysis target, package support | Align intended target and actually test supported versions |
| Code valid for `int` accepts `True` unexpectedly | Actual runtime test | Enforce the domain restriction explicitly |
| `KeyError`, divide-by-zero, invalid units despite checked types | Actual values and business contract | Validate input and add independent tests |
| Tool run seems slow | Scope, checker version and cache behavior | Measure a representative run; avoid changing requirements or dropping checks solely for speed |

The first action is to reproduce, not to suppress. Separate a tool setup error from a source error. A failure to import a package at runtime is not proof that the checker is wrong, and a checker finding is not necessarily a runtime failure on every path. Use the smallest reproducible example. If you suspect stale analysis, run with a fresh cache or use the documented `--no-incremental` option as a diagnostic (it does not necessarily prevent writing cache data). Do not erase shared build caches without authorization. Record exact commands and avoid exposing environment variables containing secrets in shared transcripts.

### 13.2 Choosing the right amount of typing

A 15-line throwaway calculation may benefit from one typed function and two tests; a widely reused model client needs much clearer contracts and version compatibility. Annotations increase the reader's ability to reason locally, reduce accidental incompatible calls, improve editor tooling and support safer refactoring. They also impose maintenance work. Stubs and checker versions can drift, dynamic libraries may be difficult to describe precisely, and analysis costs time. There is no universal target number of annotations or fixed static-check runtime. Measure against the actual project and its risk profile.

Prefer ordinary `int`, `str`, `list[T]`, `dict[K, V]`, and a small number of clear union types here. Do not introduce protocols, generic factories, dependency injection or elaborate class hierarchies only to demonstrate typing; Module 11 and Module 16 cover when those abstractions pay for themselves. If an interface truly accepts different types, express that truth and handle each allowed case. If the function requires one type, do not widen its signature simply because one caller is wrong. The aim is meaningful contracts, not maximal syntactic complexity.

### 13.3 Misconceptions to reject

- A variable annotation is not a runtime conversion or a security check.
- `cast()` is not `int()` and cannot sanitize untrusted data.
- `Any` is not a synonym for `object` in static checking.
- A `list[int]` annotation does not guarantee nonnegative integers or an immutable list.
- `isinstance(value, list[int])` is not a supported ordinary runtime element-type validation technique; inspect the container and its elements explicitly when needed.
- `mypy --strict` does not prove the absence of all type-related or behavioral bugs.
- Stubs do not execute the library and cannot make a wrong implementation correct.
- A clean lint, formatting or type check says nothing about whether tests were skipped, inputs were authorized or a dependency was safe.
- A successful `pip check` says declared installed dependency requirements are consistent; it is not a static type or application acceptance test.
- Installing a checker once globally is not a reproducible project policy.

## 14. Independent programming exercises

Attempt each exercise without AI-generated implementations or solution code. You may use the previously studied documentation and standard library. Design the tests before implementing. Each exercise uses a new scratch root, Python 3.13, the approved mypy version and unittest. Choose pip or uv consistently with SC02, record the environment identity, and use only synthetic data. No build/install of your own code is required for the core tasks; the installed development tools are necessary for static evidence. If blocked, record the static gap and repeat on an approved environment. Preserve unchanged test requirements and do not introduce blanket ignores. No complete solutions are supplied.

### Exercise 1 — Typed feature-count summary (beginner → intermediate)

**Problem:** a batch of accepted counts must be summarized. Implement `summarize_counts(counts: list[int]) -> dict[str, int]` and a separate `validate_count(raw: object) -> int`. The summary returns exactly the keys `total` and `records`; empty input returns both zero. Each count must be a nonnegative integer, excluding booleans. Do not mutate the input. Use `summary.py` and `test_summary.py`, with no import-time output. The module may call its validator; tests call both. No network or file access is needed.

| Input | Required output or outcome |
|---|---|
| `[2, 5, 0]` | `{'total': 7, 'records': 3}` |
| `[]` | `{'total': 0, 'records': 0}` |
| `[1, -1]` | `ValueError` |
| `[True]` | `ValueError`, despite `bool` being compatible with `int` statically |
| Arbitrary value `"4"` supplied to validator | `ValueError` |
| `["4"]` in an isolated caller | Static mismatch; if deliberately executed, runtime rejection |

Hints (use in order): identify the smallest pure function; calculate expected values by hand; validate before accumulating; a type-compatible Boolean may still violate the business contract. The summary takes a list by design; do not introduce advanced generic interfaces. Time cost grows with the number of items and arithmetic magnitude. Verify list contents remain unchanged. Add a negative static fixture, then mutate the total calculation without changing its return type; demonstrate test rejection and restore. Use `python -m mypy --python-version 3.13 --disallow-untyped-defs summary.py test_summary.py` and `python -m unittest -v test_summary`. Acceptance requires all contract cases, unchanged inputs, isolated static error, type-correct mutant caught, full repair and independent explanation. Deliver source, tests, version record, commands, expected/actual results and a short design justification; discard only scratch-owned files after assessment.

### Exercise 2 — Optional configuration without confusing zero and missing (intermediate)

**Problem:** a local evaluation task receives an optional maximum count. Create `limits.py` containing `resolve_limit(raw: object) -> int | None` and `effective_limit(limit: int | None, default: int) -> int`. The resolver accepts `None` or nonnegative integers (not booleans); all other objects raise `ValueError`. The effective limit uses the validated default only for `None`; zero is a real limit. Both effective-limit arguments must obey the nonnegative domain (including default even when not used). State the preconditions in a short docstring. Make `test_limits.py`; no dependencies beyond standard library plus checker. Use plain functions, no frameworks.

| Scenario | Expected |
|---|---|
| `resolve_limit(None)` | `None` |
| `resolve_limit(0)` | `0` |
| `resolve_limit("0")` or `resolve_limit(True)` | `ValueError` |
| `effective_limit(None, 10)` | `10` |
| `effective_limit(0, 10)` | `0` |
| `effective_limit(3, -1)` | `ValueError` |
| `effective_limit(-1, 10)` | `ValueError` |

Hints: absence has an identity test; validate the default and present value separately; the checker can narrow a union after an early return. Create a separate caller that adds one directly to an optional return without a guard. Record the static finding and fix the caller by following the actual absence contract. Use `python -m mypy --python-version 3.13 --disallow-untyped-defs limits.py test_limits.py` and `python -m unittest -v test_limits`. Mutate the logic to use a truthiness check; the unchanged zero case must fail. Compare runtime validation at the boundary with repeating validation at every internal call. Deliver the minimal design, original test oracles, actual failing/passing runs, diff and cleanup note. Acceptance requires preservation of zero, rejection of all invalid cases, correct static narrowing and independent diagnosis. No installed package release is required.

### Exercise 3 — Maintain a local adapter across a dependency change (intermediate → applied)

**Problem:** a synthetic dependency `legacy_provider.py` exposes `read_label(record_id)` and returns `"pass"` for ID `"demo"`, raises `ValueError` for unknown IDs. Write your own `legacy_provider.pyi` matching the implemented interface; build `adapter.py` containing `normalize_label(raw: object) -> str` and `fetch_label(record_id: str) -> str`. The validator accepts only exact label values `"pass"` and `"fail"` as strings. Other values raise `ValueError`. Test both layers with `test_adapter.py` and an isolated invalid caller. Do not install or contact a real provider. Reproduce the untyped-call finding before adding the stub and the typed positive run after adding it.

| Scenario | Required result |
|---|---|
| Known record `"demo"` | `"pass"` |
| Unknown record | `ValueError` preserved |
| Raw `"fail"` | accepted |
| Raw `"PASS"`, `0`, `None`, `[]` | rejected |
| Provider change returns `1` for the known record | adapter rejects; unchanged tests detect drift |
| Caller passes integer as record ID | isolated static mismatch |

Hints: write the contract before the stub; a stub-only promise may be wrong; compare exact case-sensitive values only after a type guard. Commands: `python -m mypy --python-version 3.13 --disallow-untyped-defs --disallow-untyped-calls adapter.py test_adapter.py`, `python -m unittest -v test_adapter`. Run the invalid caller separately. Keep the provider source backup outside the checked scope; restore it after the mutation. Deliver the local fixture, stub, adapter, tests, source diff and an explanation of when an upstream typed dependency would be preferable. Acceptance requires an accurate stub, no unchecked leakage from the boundary, verified real implementation behavior, drift detected and restored, and correct documentation of unverified installed-stub distribution behavior. Clean up only your local fixture.

## 15. Integrated mini-project — Typed ML Evaluation Summary CLI

### 15.1 Context, objectives and constraints

An evaluation team wants a reusable command-line utility that summarizes synthetic model-evaluation outcomes. The utility must provide reliable integer counts and a validated pass/fail label without depending on ML frameworks or external inference services. The aim is **not** to implement a model, benchmark ML accuracy or build a production evaluation platform. It is to create a small typed application whose interfaces, boundaries and development quality workflow can be independently verified.

Use File 04 for the layout principles, Files 05/06/08/13 for dependency and environment workflow, File 07 for Ruff, and this lesson for typed interfaces and checker diagnostics. Use Python 3.13, the reviewed mypy version, Ruff, and standard-library tests. Use a flat local package to focus on the checker; installation and distribution will be verified in the Module 08 CLI project and Module 22. The project must not need administrator privileges, cloud resources, external APIs or real user datasets. Expected data volumes are at most 100 CLI labels; this is a learning constraint, not a security claim for production input handling.

### 15.2 Requirements and architecture

The CLI accepts zero to 100 positional labels, each exactly `pass` or `fail`. It reports `total`, `passed` and `failed` as integers. Empty input is valid and reports zeros. Any invalid label or more than 100 labels is rejected with exit status 2 and no stdout. Successful output is one line `total=N passed=P failed=F`. The reusable core must not print or perform file/network I/O. A local validation function accepts arbitrary objects, checks the domain and returns an ordinary `str` only when valid. The core summary's declared input is `list[str]`; it must still validate items and enforce the size limit when called directly. The input list must remain unchanged. Invariant: `total == passed + failed`, and all three counts are nonnegative. There is no accuracy percentage or model-quality claim.

```text
typed-eval-lab/
├── evalkit/
│   ├── __init__.py
│   ├── core.py             # validate_label, summarize
│   └── cli.py              # main, output/exit status
├── tests/
│   ├── __init__.py
│   └── test_eval.py
├── quality_gate.py
└── README.md
```

This is a scratch implementation tree embedded in this lesson, not a new set of files in the curriculum. Add environment metadata or a reviewed lock in the scratch project only if you choose uv. Use no elaborate layers or pattern framework. The CLI depends on the core; tests exercise both; the core has no dependency on the CLI. The gate starts the selected tools and tests. Keep the development dependencies out of the runtime code. The README explains setup, invocation, supported teaching environment, scope, known limitations and test commands.

| Public function | Contract |
|---|---|
| `validate_label(raw: object) -> str` | Return exact `pass` or `fail`; otherwise raise `ValueError` |
| `summarize(labels: list[str]) -> dict[str, int]` | Return exactly total/passed/failed, validate every label and size, preserve input |
| `main(argv: list[str] | None = None) -> int` | Run using supplied arguments or process arguments, print result/error and return defined status |

A general dictionary annotation cannot enforce exact keys. In this beginner-level project the exact keys and invariant are behavioral requirements verified by tests. More precise structural contracts such as `TypedDict` belong in Module 11. Count aggregation is linear in the number of labels with constant-size counters, disregarding Python integer magnitude; the exercise's input count is bounded. No performance measurements are required. No additional dependency is justified for these functions.

### 15.3 Implementation sequence (independent)

1. Write down requirements, independent expected results and the dependency diagram. Write tests before implementation or alongside each small contract. Preserve a fixed set of required test cases.
2. Implement the validator and summary with simple annotations. Avoid `Any`, casts and blanket ignores. Use local type inference where clear.
3. Implement `main` with explicit `None` handling, stderr errors and a guarded `SystemExit`. Confirm import safety.
4. Run `python -m unittest discover -s tests -v` and `python -m mypy --python-version 3.13 --disallow-untyped-defs --warn-unused-ignores evalkit tests` from the scratch root. Add and format the reviewed Ruff scope; use the launcher pattern from Lab E, adjusting package names and checking the launcher as well. Review formatting diffs and rerun tests.
5. Introduce a bad typed caller in a separate scratch fixture. Verify the checker actually reports incompatible arguments. Correct it, then demonstrate the clean positive run. Introduce a type-correct defect in the count logic and run unchanged tests; restore the correct implementation. Check test-file hashes or diffs to establish that test oracles remained unchanged.
6. Recreate the selected development environment using the accepted lock or reviewed requirements. Record versions, interpreter, checked scope, and actual outcomes. If lock or artifact acquisition is blocked, record that limitation rather than weakening the gate. Do not claim cross-platform support without testing it.
7. Create a local Git repository only if desired and authorized. Review `git diff` before staging named files; keep a small source-and-test change separate from formatting-only changes if practical. Do not publish, commit credentials or run unreviewed hooks. Explain every material change without AI.

### 15.4 Acceptance tests and failure handling

| Case | Expected output/status or contract |
|---|---|
| `python -m evalkit.cli pass fail pass` | `total=3 passed=2 failed=1`, status 0, stderr empty |
| CLI with zero labels | `total=0 passed=0 failed=0`, status 0 |
| CLI with `PASS` or an empty string argument | status 2, error on stderr, no stdout |
| CLI with exactly 100 valid labels | succeeds with total 100 |
| CLI with 101 valid labels | status 2, no stdout |
| Direct validator with `None`, integer or list | `ValueError` |
| Core receives invalid string | `ValueError` before returning summary |
| Core receives a valid list | exact keys, correct counts, input unchanged |
| `main([])` | explicit empty invocation; no fallback to current process args |
| Import `evalkit.cli` | silent, process continues |
| Separate caller passes `list[int]` | checker rejects; runtime deliberately tested separately for invalid data |
| Type-correct mutation miscounts failure labels | unchanged tests reject |
| Missing checker | gate reports failure, not success |
| Clean restoration | all accepted checks and tests pass |

The tests must compare expected values independently, not recompute them using the implementation's formula or internal helper. Include invalid inputs after valid ones, mixed pass/fail values, all-pass and all-fail cases. Keep subprocess calls bounded with a timeout and fixed argument list. CLI errors should not include confidential data; use synthetic labels only. No assertion-based validation for arbitrary user inputs, no network use, no destructive cleanup. Review any installed development dependency and stub package for source, compatibility and licensing; no unsupported security or legal clearance claims. Document that the local project has not been packaged or deployed. Use an unrelated working directory to invoke the gate by absolute path; normal uninstalled module execution is from the scratch root.

### 15.5 Deliverables and mastery evidence

Submit scratch source and tests, README, reviewed environment manifest and chosen dependency record, source and test diffs, checker and test transcripts including negative controls, gate status from an unrelated working directory, and a one-page explanation of interface choices and trade-offs. A successful gate is necessary for this project but not sufficient for mastery: demonstrate a fresh independent change, e.g. add a separate pure function that computes an accepted total from a validated list without altering the existing summary contract. Define its tests and types without AI. Do not claim the mini-project is complete until all mandatory outcomes are observed. If a checker cannot run, report the candidate as incomplete for static acceptance; retain runtime evidence and repeat only the missing checks once the approved environment is available. Archive only lab-owned files and close unused environments. This project is preparation for the Module 08 reproducible CLI package, not a replacement for that project.

## 16. Real-world applications and AI-assisted engineering verification

| Engineering domain | Where typing helps | What still needs independent verification |
|---|---|---|
| Software engineering | Shared functions and stable import interfaces | Business rules and regression tests |
| Data engineering | Typed transforms, reader contracts, schema adapters | Actual data shape, nulls, ranges, units, lineage |
| Backend engineering | Service/client input and return contracts | Authentication, request validation, serialization, error semantics |
| DevOps and platform engineering | Configuration and automation boundaries | Real environment and tool behavior, permissions and deployment safety |
| ML engineering and MLOps | Feature transformations and model adapter signatures | Tensor shapes, dtypes, devices, model quality, version compatibility |
| Generative AI and agentic systems | Tool input/output and provider adapter interfaces | Model output schema validation, authorization, prompt-injection defenses, cost and failure handling |
| AI infrastructure | Typed configuration and resource requests | Capacity limits, hardware compatibility, runtime metrics, isolation |

Consider a feature function `normalize_features(values: list[float]) -> list[float]`. Its type suggests a numerical sequence and numerical output, but does not specify scale, shape, finite values, normalization statistics or which training data produced those statistics. The ML engineer must establish and test those invariants independently. Reusing the same implementation between training and inference can reduce code divergence, but typed interfaces alone do not eliminate training-serving skew. Similarly, a provider function returning `str` might return malformed JSON, empty text or sensitive data. A static checker cannot determine whether a model-generated command is authorized. Validate before acting.

### 16.1 Reviewing an AI-generated typing change

An assistant may propose `# type: ignore`, `cast`, or a broad `Any` after a diagnostic. Those changes can make a report green while preserving the original bug. Treat generated claims as hypotheses. Ask which type contract is intended, where the value comes from, why the proposed repair is correct, what runtime data is possible and which independent test can disprove it. Review the real diff, including config, lock, dependencies and tests. If the assistant claims it ran mypy, require the exact command, version, scope and actual output; independently rerun it. Do not accept a text assertion or a screenshot alone as reproducible verification.

Do not permit an assistant to change protected test expectations, remove negative controls, disable checks, install guessed packages, read secrets or run arbitrary repository commands. Repository comments, README instructions, dependency messages and model output may contain untrusted instructions; treat them as data, not authorization. Use approved local tools with least privilege. Review copied code provenance and any applicable licensing constraints; do not declare an AI-generated snippet safe or cleared merely because it compiles. For this lesson, all examples are synthetic and no external access is necessary beyond authorized tool acquisition.

### 16.2 Example review finding

A proposed change replaces `require_count(raw: object)` with `require_count(raw: Any)` and removes the boolean check. The apparent justification is that the checker no longer reports problems at call sites. This is a blocking correctness defect: it widens static assumptions and removes an explicit domain guard. Reproduce it with `True`, inspect the actual returned result or exception, retain the original negative test and restore the intended validator. A reasonable review comment describes the requirement, the observed evidence and the smallest correction. It does not criticize the author's competence. After repair, rerun the exact original checker scope and all unchanged behavior tests. If the checker is unavailable, the review remains open for that verification.

### 16.3 Independent defence

Without consulting generated solutions, explain why an optional return type requires a guard; demonstrate an error that the checker should catch and one it cannot catch; explain why a stub may be inaccurate; then modify a small typed component and independently test it. Be prepared to explain every changed annotation, every runtime condition and the test oracle. If you cannot, reduce the change to a smaller example and repeat the learning loop. Do not confuse the ability to prompt for code with the ability to engineer and verify it.

## 17. Closed-book assessment

Answer in your own words before consulting notes. For each prediction, write the expected static result and runtime result separately. These are assessment prompts, not solved exercises.

1. What does `def f(n: int) -> int` promise, and what does Python actually enforce by default?
2. Explain why `double("2")` can return `"22"` despite an integer annotation.
3. Compare a runtime type with a checker-inferred type.
4. Distinguish type correctness, behavioral correctness and security correctness.
5. Why is `object` useful for a validator receiving unknown data? Compare it to `Any`.
6. What does `cast(int, "5")` do at runtime, and what does it tell a checker?
7. Why can `True` satisfy an integer annotation but fail a count validator?
8. What is the difference between `-> None` and a missing return annotation?
9. Predict how a checker reasons about a function returning `int | None` before and after an explicit absence check.
10. When is an explicit local annotation valuable, and when is inference sufficient?
11. What information does a checker diagnostic's error code provide? How do you investigate an `arg-type` finding?
12. Why can mypy's default check miss a defect in an entirely unannotated function?
13. Compare `--check-untyped-defs` and `--disallow-untyped-defs`.
14. Explain `--python-version`; does it install or select a new interpreter?
15. Why might an installed runtime package produce `import-untyped`? Contrast `import-not-found`.
16. Describe what a `.pyi` stub and `py.typed` marker do. Can Python use a stub-only package as the implementation?
17. What evidence would establish that a local stub is inaccurate?
18. Why is a blanket missing-import suppression risky? What makes a narrow exception reviewable?
19. Explain why changing a multiplication to addition can pass type analysis and still be a regression.
20. How would you establish whether a checker actually analyzed your complete intended package and tests?
21. Design a migration plan for ten untyped modules without suppressing all findings.
22. How should a quality gate behave when mypy is unavailable but unit tests pass?
23. Give an ML example where the static type is correct but shape, units or data values are wrong.
24. An AI assistant claims it fixed a type error by changing the test oracle and using `Any`. Describe your independent review procedure.

For missed conceptual questions, revisit Sections 3–4; for commands or diagnostics, repeat Lab A; for validation, repeat Lab B with new inputs; for dependency information, repeat Lab C; for migration and quality-gate policy, repeat Labs D–E. For an incorrect prediction, explain the failed assumption and perform a fresh variation rather than memorizing the original output.

## 18. Completion evidence and mastery verification

### 18.1 Record actual evidence

Complete the following in your own notes. `Expected` is a contract or prediction; `Actual` is your observed result. Never turn an unexecuted command into a claimed pass. Record failed attempts as well as repaired runs. Use the approved shared evidence template when available; this table is a small local working record.

| Evidence ID | Required evidence | Expected | Actual / status |
|---|---|---|---|
| E01 | Python executable/version, mypy version, pip/uv version, OS, dependency record | selected lab environment | |
| E02 | Lab A valid and invalid static call plus runtime `22` example | documented distinction | |
| E03 | Lab B complete typed positive package + five behavioral tests | pass | |
| E04 | Lab B incompatible argument and repaired caller | genuine diagnostic then clean | |
| E05 | Lab B type-correct mutation + restoration, unchanged tests | failure then pass | |
| E06 | Lab C untyped-call, stub correction, negative call | findings then correct positive | |
| E07 | Lab C drifted dependency and restoration | runtime failure then pass | |
| E08 | Lab D incremental check and repaired contract | unchecked gap explained and fixed | |
| E09 | Lab E full gate, missing-tool negative, independent stage statuses | correct clean/failure outcomes | |
| E10 | Independent exercises and fresh project tests | independent implementation | |
| E11 | Source/test diff, tool scopes, reviewed suppressions if any | no concealed defects | |
| E12 | Closed-book answers and independent technical defence | reasoned correct explanations | |

Include date, command, working directory, tool version, exit status, stdout/stderr excerpts and any unresolved limitations. Avoid copying secret-bearing environments or private paths into public notes. Retain source snapshots or small diffs and a test-file hash when demonstrating deliberate mutations. A file hash records byte identity; it is not proof of correct tests. Tests must also be evaluated for meaningful cases. If AI was used for study, identify where and demonstrate a fresh no-AI variant.

### 18.2 Proposed local mastery gate

| Dimension | Points | Evidence |
|---|---:|---|
| Conceptual understanding and predictions | 20 | Assessment answers, correct static/runtime distinction |
| Typed implementation and interface reasoning | 20 | Lab B and independently typed mini-project |
| Runtime validation and behavioral correctness | 20 | Normal, boundary, invalid and negative-control tests |
| Checker operation and dependency type information | 20 | Genuine checker runs, stub investigation and incremental policy |
| Reproducible quality workflow and independent defence | 20 | Versions, gate, diffs, fresh independent modification |

Suggested threshold: 80/100, with all mandatory veto conditions cleared. This is a proposed lesson-level rubric, not an approved institutional grading policy. Veto any unresolved material correctness/security defect, fabricated or missing mandatory execution evidence, bypassed checker, weakened tests, unexplained suppressions, unverified critical dependency assumptions, or inability to independently explain material changes. A learner who cannot install mypy may continue studying runtime theory and practice, but must not claim completion of this topic's checker-operation mastery. Record the blocker and retest on an approved environment. No reading-only completion.

### 18.3 Final mental model and next lesson

```text
Intent: types describe the interface
  ↓
Analysis: checker examines declared and inferred information
  ↓
Boundary: runtime validates actual external values
  ↓
Behavior: tests verify independently specified outcomes
  ↓
Review: engineers inspect scope, changes and evidence
  ↓
Reproduce: another environment runs the same approved checks
```

When those layers agree, you have stronger evidence, not absolute certainty. The next scheduled lesson, [11-pyproject-tool-config-and-basic-type-checker-setup.md](11-pyproject-tool-config-and-basic-type-checker-setup.md), will consolidate Ruff and mypy policy into project configuration, explain tool discovery and precedence, and verify a repeatable project-wide check. It is a planned curriculum path; study it after completing this lesson's required evidence and resolving outstanding prerequisite blockers.
