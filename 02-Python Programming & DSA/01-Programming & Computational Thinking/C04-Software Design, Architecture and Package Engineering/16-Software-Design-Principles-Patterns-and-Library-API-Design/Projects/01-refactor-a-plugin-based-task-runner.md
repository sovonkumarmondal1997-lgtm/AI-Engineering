# Project 01 — Refactor a Plugin-Based Task Runner

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
**Directory:** `Projects/`  
**File:** `01-refactor-a-plugin-based-task-runner.md`  
**Curriculum positions:** Category 36/77 · Module 17/23 · Requested inventory 17/21  
**Project type:** Integrated independent engineering project with a guided legacy baseline  
**Target:** Python 3.13; standard-library runtime; local, sequential execution

## 1. Project overview and engineering problem

An internal ML evaluation team uses a small command-line task runner to count scores in a batch. The same program exposes a library function consumed by other scripts. The original runner supports `count` and `at_least`. The team now expects new approved counting tasks from other developers. Today every new operation means editing the dispatch function, and the module that contains the calculations also contains the CLI and its global process dependencies. This is a plausible maintenance problem, not evidence that the original two-task application is defective. Your assignment is to investigate the original, preserve its supported behavior, and deliver an extensible runner whose selection policy is explicit and testable.

**The business requirement:** a developer should be able to introduce a third approved task, `count_even`, by adding an implementation and registering it in an assembly location, without modifying the core dispatcher or the existing task implementations. The CLI and Python consumers must keep working. Invalid requests, invalid plugin output, and plugin failures must be distinguishable. The team must be able to review what code can run. Inputs are synthetic bounded integer scores, not confidential model data.

There is no requirement to accept arbitrary third-party code, dynamically import package names, execute parallel jobs, deploy a service, build a wheel or publish a distribution. A local program and a small number of well-justified boundaries are sufficient. A registry is a mechanism for trusted extension, not a sandbox. The project is a precursor to the stage project `09-plugin-based-task-execution-engine/`, not a substitute for that larger project.

### Learning objectives

By the end you should be able to read an unfamiliar small codebase, characterize its externally observable behavior, identify maintenance costs with evidence, compare alternative designs, document a decision, implement a minimal refactor, verify behavioral equivalence, introduce an explicitly registered plugin, and defend the changes without a coding assistant. You should be able to explain why the design needs a particular abstraction, how dependencies flow, how failure handling works, and what the runner does **not** guarantee.

### Work modes and completion status

- **Guided baseline:** create the supplied starter source and protected characterization tests exactly as written, then observe their behavior. They are complete and runnable.
- **Independent implementation:** you design and implement the refactored application, tests for the new behavior, ADR, README, review findings and evidence. No final implementation or complete independent test solutions are supplied.
- **Proposed design:** the target architecture, API and acceptance scenarios in this brief describe requirements to verify, not an already implemented product. You may justify a simpler equivalent internal design without weakening the contract or the extension acceptance criteria.
- **Project acceptance:** a separate decision made after executing your implementation and reviewing evidence. Reading this document or passing the starter suite is not completion. Do not record mastery until you meet the gate in §16.

## 2. Prerequisites and curriculum connections

Use the actual completed prerequisite work, not the fact that lesson files exist, as entry evidence. If a diagnostic fails, review the owning lesson and repeat it independently before starting the corresponding milestone.

| Prerequisite | Diagnostic or evidence |
|---|---|
| Module 08 — modules, packages and code quality | Explain `python -m`, package exports and a clean virtual environment; run tests from the correct root. |
| C03 Modules 10–12 | Write a constructor, pass a callable without calling it, explain `Protocol`, immutability and resource cleanup. |
| C02 Module 06 — exception handling | Explain why catching `Exception` is different from catching `BaseException`; demonstrate `raise ... from exc`. |
| Module 09 — testing bridge | Write a positive and negative unit test with independent literal expectations; read failure output. |
| [16.01](../SC01-Design-Principles-Layers-and-Dependency-Boundaries/01-coupling-cohesion-solid-dry-kiss-yagni-and-tradeoffs.md), [16.02](../SC01-Design-Principles-Layers-and-Dependency-Boundaries/02-separation-of-concerns-and-dependency-direction.md), [16.03](../SC01-Design-Principles-Layers-and-Dependency-Boundaries/03-separating-side-effects-from-domain-logic.md), [16.04](../SC01-Design-Principles-Layers-and-Dependency-Boundaries/04-dependency-boundaries-and-layered-design.md), [16.15](../SC01-Design-Principles-Layers-and-Dependency-Boundaries/15-dependency-injection-without-overengineering.md) | Draw imports versus runtime calls; separate a pure function from `print`; inject a dependency explicitly. |
| [16.05](../SC02-Design-Patterns-Plugins-and-Registries/05-pythonic-design-patterns-overview.md), [16.06](../SC02-Design-Patterns-Plugins-and-Registries/06-creational-patterns-factory-builder-and-singleton-alternatives.md), [16.07](../SC02-Design-Patterns-Plugins-and-Registries/07-structural-patterns-adapter-facade-and-proxy.md), [16.08](../SC02-Design-Patterns-Plugins-and-Registries/08-behavioural-patterns-strategy-observer-and-command.md) | Choose a function over a class if no state is needed; distinguish strategy selection from command encapsulation. |
| [16.09](../SC02-Design-Patterns-Plugins-and-Registries/09-plugin-and-registry-patterns.md), [16.14](../SC02-Design-Patterns-Plugins-and-Registries/14-anti-patterns-and-refactoring-to-patterns.md) | Reject duplicate registration; characterize behavior before refactoring; distinguish code smell from defect. |
| [16.10](../SC03-Public-API-Contracts-Compatibility-and-Library-Design/10-designing-public-apis.md), [16.11](../SC03-Public-API-Contracts-Compatibility-and-Library-Design/11-backward-compatibility-and-deprecation-policy.md), [16.12](../SC03-Public-API-Contracts-Compatibility-and-Library-Design/12-error-hierarchies-for-libraries.md), [16.13](../SC03-Public-API-Contracts-Compatibility-and-Library-Design/13-sans-io-and-testable-library-design.md), [16.16](../SC03-Public-API-Contracts-Compatibility-and-Library-Design/16-api-contracts-and-architecture-decision-records.md) | Specify a stable public signature, error policy, pure core and ADR with an alternative and reconsideration trigger. |

Prior lessons are references, not code to copy as your project solution. This project has its own contract: a count result and a threshold parameter rather than a generic arbitrary result. It is intentionally simpler than a lifecycle-heavy plugin platform. The actual approved shared ADR, project README, code review, test plan, completion evidence and security templates must be applied when available. Use the local worksheet fields below to plan work in their absence; they do not replace the approved standards or authorize formal freeze.

## 3. Environment, scope and safe workspace

Use a new disposable local directory named `task-runner-work` outside the curriculum tree. All paths, scripts, tests and records shown in this project are **learner-created scratch repository contents**, not new permanent curriculum files. You need a terminal, editor, CPython 3.13, Git and the standard library. An already available Ruff and mypy from your approved Module 08 toolchain can be used for quality checks. No GPU, API key, external service or paid subscription is required. Use only invented data and a reviewed local interpreter. No downloads or network calls are required. Do not run this in your personal repository or in a directory containing secrets.

Create the directory and enter it using your file manager or terminal. Check `python --version` (must be 3.13.x for the reference baseline), and `git --version`. Create a fresh interpreter environment (no dependency downloads):

```bash
python -m venv --without-pip .venv
```

On Linux/macOS use `source .venv/bin/activate`; in PowerShell use `.venv\Scripts\Activate.ps1` if permitted by local policy, or run `.venv\Scripts\python.exe` directly. On POSIX the direct interpreter is `.venv/bin/python`. In all subsequent `python` commands, use that environment's interpreter. Verify `python -c "import sys; print(sys.executable); print(sys.version)"`. Do not weaken your shell execution policy just to activate a venv. `--without-pip` is intentional: no external libraries are needed. If you use the approved developer environment for static checks, record its tool versions and configuration separately; do not install tools into the runtime environment as a workaround.

Create the following starter files exactly as listed in §4; use a text editor with UTF-8 and conventional newline handling. Run from `task-runner-work/`, not from inside `taskrunner/`.

```text
task-runner-work/
├── .gitignore
├── taskrunner/
│   ├── __init__.py
│   ├── __main__.py
│   └── _legacy.py
└── tests/
    └── test_legacy_contract.py
```

In `.gitignore` place:

```gitignore
.venv/
__pycache__/
*.py[cod]
.mypy_cache/
.ruff_cache/
```

This is a regular **import package** in a flat local working tree. It is not an installed distribution or a released artifact; `python -m taskrunner` uses the working-directory import path. Module 08 owns dependency/lock workflows; Module 22 owns `pyproject.toml`, installed entry points, building and publishing. This project has no runtime third-party dependencies, so no lockfile is required for the starter. If you add a dependency, you must first justify and obtain approval for its name, version, provenance, license and reproducibility, or revert it. Prefer not to add one. Record CPython patch, OS, architecture, Git version and any tools used. Do not claim another platform works unless tested.

## 4. Guided starter implementation and characterization suite

### 4.1 Legacy source (complete)

Copy the following three source files unchanged. Observe that the library function performs computation only; the *module* nevertheless combines library computation, task selection, configuration checking, CLI token conversion and presentation. Do not invent an existing global registry or data loss: neither is present. The deliberate weakness is maintenance coupling, not a broken `count` result.

**`taskrunner/_legacy.py`**

```python
"""Starter implementation: intentionally mixes CLI and task responsibilities."""

import re
import sys


class TaskError(ValueError):
    """Public family for expected task errors."""


def run_task(name: str, values: tuple[int, ...], *, threshold: int = 5) -> int:
    """Count records or records at/above a threshold."""
    if type(name) is not str or re.fullmatch(r"[a-z][a-z0-9_]{0,31}", name) is None:
        raise TaskError("invalid task name")
    if type(values) is not tuple or len(values) > 128:
        raise TaskError("invalid values")
    for value in values:
        if type(value) is not int or not 0 <= value <= 100:
            raise TaskError("invalid values")
    if type(threshold) is not int or not 0 <= threshold <= 100:
        raise TaskError("invalid threshold")
    if name == "count":
        return len(values)
    if name == "at_least":
        total = 0
        for value in values:
            if value >= threshold:
                total += 1
        return total
    raise TaskError("unknown task")


def main() -> int:
    """Read command-line arguments, dispatch and render the result."""
    args = sys.argv[1:]
    try:
        if len(args) not in (2, 3):
            raise TaskError("usage: taskrunner NAME VALUES [THRESHOLD]")
        name, raw = args[:2]
        if len(raw) > 512:
            raise TaskError("invalid values")
        parts = raw.split(",") if raw else []
        if len(parts) > 128 or any(
            re.fullmatch(r"[0-9]{1,3}", part) is None for part in parts
        ):
            raise TaskError("invalid values")
        values = tuple(int(part) for part in parts)
        threshold = 5
        if len(args) == 3:
            if re.fullmatch(r"[0-9]{1,3}", args[2]) is None:
                raise TaskError("invalid threshold")
            threshold = int(args[2])
        result = run_task(name, values, threshold=threshold)
    except TaskError as exc:
        print(f"error: {exc}", file=sys.stderr)
        return 2
    print(result)
    return 0
```

**`taskrunner/__init__.py`**

```python
"""Supported starter library interface."""

from ._legacy import TaskError, run_task

__all__ = ["TaskError", "run_task"]
```

**`taskrunner/__main__.py`**

```python
"""Command-line entry point."""

from ._legacy import main

if __name__ == "__main__":
    raise SystemExit(main())
```

### 4.2 Freeze a consumer-facing baseline before edits

The following tests specify known old behavior. They are supplied as an initial protected test suite, not proof of every requirement. Do not delete, skip, mock out or change their assertions to make the refactor pass. You can add a separate test module with independent cases. The tests intentionally pass incorrectly typed inputs at runtime to verify defensive validation, and make real child-process CLI calls. Tests do not import `_legacy` or assert its private structure, which allows internal refactoring. They use literal expected results instead of deriving an oracle from the implementation under test.

**`tests/test_legacy_contract.py`**

```python
"""Consumer-facing characterization tests. Keep this file unchanged."""

from pathlib import Path
import subprocess
import sys
import unittest

from taskrunner import TaskError, run_task

ROOT = Path(__file__).resolve().parents[1]


def cli(*args: str) -> tuple[int, str, str]:
    result = subprocess.run(
        [sys.executable, "-B", "-m", "taskrunner", *args],
        cwd=ROOT,
        capture_output=True,
        text=True,
        timeout=10,
        check=False,
    )
    return result.returncode, result.stdout, result.stderr


class LibraryContract(unittest.TestCase):
    def test_count(self):
        self.assertEqual(run_task("count", (1, 5, 8)), 3)

    def test_threshold_default_inclusive(self):
        self.assertEqual(run_task("at_least", (4, 5, 6)), 2)

    def test_threshold_override(self):
        self.assertEqual(run_task("at_least", (4, 5, 6), threshold=6), 1)

    def test_empty_and_endpoints(self):
        for name in ("count", "at_least"):
            with self.subTest(name=name):
                self.assertEqual(run_task(name, ()), 0)
        self.assertEqual(run_task("at_least", (0, 100), threshold=0), 2)
        self.assertEqual(run_task("at_least", (0, 100), threshold=100), 1)

    def test_maximum_length(self):
        self.assertEqual(run_task("count", (0,) * 128), 128)

    def test_invalid_values(self):
        for values in ([1], (True,), (-1,), (101,), (1.5,), ("1",), (0,) * 129):
            with self.subTest(values=values):
                with self.assertRaisesRegex(TaskError, "^invalid values$"):
                    run_task("count", values)

    def test_invalid_threshold_even_for_count(self):
        for threshold in (True, -1, 101, "5", 5.0):
            with self.subTest(threshold=threshold):
                with self.assertRaisesRegex(TaskError, "^invalid threshold$"):
                    run_task("count", (1,), threshold=threshold)

    def test_unknown(self):
        with self.assertRaisesRegex(TaskError, "^unknown task$"):
            run_task("missing", (1,))

    def test_invalid_name(self):
        for name in (None, "", "Count", "a.b", "a" * 33):
            with self.subTest(name=name):
                with self.assertRaisesRegex(TaskError, "^invalid task name$"):
                    run_task(name, (1,))

    def test_validation_order(self):
        for name, values, threshold, message in (
            ("!", (-1,), -1, "invalid task name"),
            ("missing", (-1,), -1, "invalid values"),
            ("missing", (1,), -1, "invalid threshold"),
        ):
            with self.subTest(message=message):
                with self.assertRaisesRegex(TaskError, f"^{message}$"):
                    run_task(name, values, threshold=threshold)

    def test_result_exact_int_and_error_family(self):
        self.assertIs(type(run_task("count", (1,))), int)
        self.assertTrue(issubclass(TaskError, ValueError))

    def test_threshold_keyword_only(self):
        with self.assertRaises(TypeError):
            run_task("count", (1,), 5)


class CLIContract(unittest.TestCase):
    def test_success(self):
        self.assertEqual(cli("at_least", "004,5,6"), (0, "2\n", ""))

    def test_empty(self):
        self.assertEqual(cli("count", ""), (0, "0\n", ""))

    def test_override(self):
        self.assertEqual(cli("at_least", "1,5,8", "8"), (0, "1\n", ""))

    def test_unknown(self):
        self.assertEqual(cli("missing", "1"), (2, "", "error: unknown task\n"))

    def test_invalid_token(self):
        self.assertEqual(cli("count", "1,,2"), (2, "", "error: invalid values\n"))

    def test_invalid_threshold(self):
        self.assertEqual(cli("count", "1", "-1"), (2, "", "error: invalid threshold\n"))

    def test_usage(self):
        self.assertEqual(cli(), (2, "", "error: usage: taskrunner NAME VALUES [THRESHOLD]\n"))

    def test_cli_parse_precedes_library_validation(self):
        self.assertEqual(cli("!", "x"), (2, "", "error: invalid values\n"))


if __name__ == "__main__":
    unittest.main()
```

### 4.3 Run and record the starting point

```bash
python -B -m unittest discover -s tests -v
python -B -O -m unittest discover -s tests -v
python -B -m taskrunner count 1,5,8
python -B -m taskrunner at_least 4,5,6
python -B -m taskrunner at_least 1,5,8 8
python -B -m taskrunner missing 1
```

Expected results: 20 test methods pass in each test invocation; the optimized parent test run does not automatically pass `-O` to CLI child processes. The next three commands return 3, 2, 1 respectively on stdout followed by newline with status 0. The last emits `error: unknown task` on stderr and exits with status 2. A shell's `$?` on POSIX or `$LASTEXITCODE` in PowerShell immediately after a program captures the status. An expected nonzero result is not a failed exercise. Capture streams and exit codes in the automated tests. An empty CSV argument is an empty batch: use a Python subprocess argument list with `""` as a separate item if your shell does not preserve empty native arguments.

Before modification, calculate and record the SHA-256 digest of the protected test file:

```bash
python -c "import hashlib; from pathlib import Path; print(hashlib.sha256(Path('tests/test_legacy_contract.py').read_bytes()).hexdigest())"
```

The digest is a change detector, not a signature or proof of test completeness. Save the original bytes, interpreter details, test output and expected contract in your private evidence. Preserve the exact baseline revision. Local Git commands, only in your newly created workspace:

```bash
git init
git status --short
git add .gitignore taskrunner tests/test_legacy_contract.py
git diff --cached --stat
git diff --cached
git commit -m "Characterize original task runner"
git rev-parse HEAD
```

If Git needs an identity, use an approved local identity or `git -c user.name="Local Learner" -c user.email="learner@example.invalid" commit -m "Characterize original task runner"` for the disposable exercise only. Do not set global config, push, or create a remote. Use the actual commit hash rather than inventing one. Ensure `.venv` is ignored and no secret files are staged. If a test fails, stop: compare copied code, interpreter, current directory and environment before modifying behavior. Do not make the starter characterization pass by rewriting expected results.

### 4.4 Analyze before editing (independent)

Trace `python -m taskrunner at_least 4,5,6` through package initialization, `__main__`, `main`, token parsing, validation, task branch, calculation, output and status. Then trace the same operation through a library call without CLI I/O. Show why importing `taskrunner` does not execute `main`. Draw the **as-is** source graph and runtime graph yourself. The known baseline edges are `__init__ -> _legacy`, `__main__ -> _legacy`, `_legacy -> re, sys`. In the runtime graph, `main` calls `run_task`; the library path never calls `main`. These are different kinds of dependency. Explain why an import graph alone cannot prove absence of runtime side effects.

Record at least three findings with code location, evidence, impact, severity, and alternative. Investigate these hypotheses rather than marking all as defects: (a) adding a new task changes central branching; (b) validation, task selection and computation change for different reasons within one function; (c) `main` depends on process globals and cannot accept a fake runner without patching; (d) the public package import also imports the CLI-bearing implementation. There is **no** inheritance hierarchy, hidden global mutable registry, existing circular import or unnecessary factory in the starter. Do not manufacture findings to demonstrate every pattern.

## 5. Requirements and observed contract to preserve

All identifiers in this section are local project requirements, not existing corporate standards. The old behavior in C01–C07 must remain while new requirements E01–E10 are implemented separately. Proposed N01–N06 are measurable local constraints. If you discover an ambiguity, document it and resolve it before coding. Never silently change a requirement to fit an implementation.

| ID | Existing supported behavior | Example / verification |
|---|---|---|
| C01 | `from taskrunner import run_task, TaskError` remains valid. Signature `run_task(name, values, *, threshold=5) -> int`; threshold is keyword-only. | Original consumer imports and test of positional threshold rejection. |
| C02 | Name must be exact `str`, matching `[a-z][a-z0-9_]{0,31}`. Values must be exact tuple of at most 128 exact integers, each 0–100 inclusive; threshold exact int 0–100 inclusive, even for `count`. Reject `bool`. | Empty tuple valid; `(True,)`, list, negative, 101, or 129 values invalid. |
| C03 | `count` returns length; `at_least` counts values `>= threshold`; default threshold 5. Return exact int. No mutation or external I/O. | `(4,5,6)` -> 2 for default, -> 1 for threshold 6. |
| C04 | Library validation precedence: invalid name, invalid values, invalid threshold, then unknown task. | `missing` with `(-1,)` fails `invalid values`, not unknown task. |
| C05 | Old callers catch `TaskError`, a subclass of `ValueError`. Exact messages: `invalid task name`, `invalid values`, `invalid threshold`, `unknown task`. Signature-binding errors are ordinary Python `TypeError`. | Preserve class family and message; private implementation identity, exact leaf exception type, traceback and pickle paths are not promised. |
| C06 | CLI syntax `python -m taskrunner NAME VALUES [THRESHOLD]`. Exactly 2 or 3 arguments. Values are an empty string or comma-separated ASCII digit tokens of 1–3 characters; max raw length 512 and max 128 tokens. Leading zeros valid; no whitespace/signs. Threshold token 1–3 ASCII digits; default 5. | `004,5,6` valid, `1,,2`, `-1`, `1, 2` invalid. After token parsing apply library bounds. |
| C07 | CLI precedence: arity, values-token syntax/size, threshold-token syntax, then library validation in C04. Success writes one integer plus newline to stdout and no stderr, status 0. Expected old error writes `error: MESSAGE` plus newline to stderr, empty stdout, status 2. | No traceback for expected errors. `! x` reports invalid values first. |

**Important:** returning an integer inside the range `[0,len(values)]` does not prove its meaning. A plugin could return zero for every batch and satisfy that structural envelope. Every implementation needs its own semantic oracle. Preserve the supported named API, not private functions or every possible Python introspection result. Adding public names may affect wildcard-import consumers; the baseline promises two named imports, not a permanently identical export inventory. Document the additive change and inspect old consumers rather than claiming absolute compatibility. No old function is being deprecated or removed, so no warning or retirement period is needed.

### 5.1 New extension requirements

Use these public interfaces for interoperable assessment. You may vary internal files and functions. Names used in the test plan are intentionally concrete to avoid incompatible submissions. Public task callable contract: `Callable[[tuple[int, ...], int], int]` (values and threshold are passed positionally). Both arguments have already been validated by the runner. Plugins may ignore the threshold when the semantics do not require it. They must be synchronous trusted callables; their effects are forbidden by this project policy (not runtime-enforced by a type hint).

| ID | Target requirement |
|---|---|
| E01 | Export `TaskRegistry`, `TaskRunner`, and the public errors specified in §7 from `taskrunner`. Provide `TaskRegistry()` with no initial entries, `register(name, task) -> None`, and `names() -> tuple[str, ...]` sorted lexicographically. Registry storage is instance-local, not exposed as a mutable dictionary. |
| E02 | `register` uses the C02 name rule. First reject malformed name (`InvalidInputError`, `invalid task name`), then duplicate (`DuplicateTaskError`, `duplicate task`), then a non-callable (`InvalidInputError`, `invalid task implementation`). A failed registration leaves the inventory and previous implementation unchanged. Registration must not call the task. `callable()` does not prove a correct signature. |
| E03 | `TaskRunner(registry)` receives an explicit registry. `run(name, values, *, threshold=5) -> int` applies C02/C04 before lookup, selects only an explicitly registered task, and invokes it exactly once on valid requests. It passes the original immutable values and validated threshold. An unknown well-formed name raises `UnknownTaskError("unknown task")`. No global registry, arbitrary import, reflection-based discovery or fallback. |
| E04 | The selected callable returns an exact `int` within `[0,len(values)]` inclusive. Reject `True`, non-int, negative and too-large counts with `PluginResultError("invalid task result")`. Check at the host boundary; type annotations are not runtime enforcement. |
| E05 | If a selected plugin raises an `Exception`, translate at the invocation boundary to `PluginExecutionError("task execution failed")` and preserve the original as `__cause__`. Do not catch `BaseException`, retry or silently return a default. Do not wrap validation/lookup exceptions by extending the catch around the whole runner. |
| E06 | Default library `run_task` and default CLI use an explicitly assembled registry containing `count` and `at_least` with unchanged semantics. The new `count_even` counts values divisible by 2 (zero is even); validates threshold like other tasks but ignores it. Register the third implementation without modifying core dispatch or previous implementations. |
| E07 | Provide predictable CLI behavior for new tasks and failures: `count_even` uses C06/C07 success contract; invalid input and unknown name remain status 2; plugin execution or result errors are status 1, fixed `error: MESSAGE` on stderr, no stdout or traceback for these expected failures. Unexpected host programming errors are not hidden. |
| E08 | Support explicit test injection: create two independent registries; inject a fake or failing task into one and show isolation of the *registration state* from the other. A runner observes registrations on its own registry between calls (live registry reference); no concurrent mutation or threads are supported. A previously returned `names()` tuple remains a snapshot. |
| E09 | Separate task/domain logic from CLI I/O. Pure calculation modules and runner/registry must not import CLI, access `sys.argv`, print, read files, perform network I/O, or know the concrete default assembly. CLI delegates to a runner or injected callable. Public `run_task` delegates through default assembly at the outer boundary. |
| E10 | Document contract and version expectations; trusted plugins only; no registration from arbitrary strings, no package discovery. Each approved plugin uses the same count interface version defined by this project brief. Incompatible semantics need a deliberate contract revision, not a hidden fallback. No runtime version negotiation required. |

The old default threshold applies even when it is irrelevant. This may seem unnecessary, but changing that behavior now would break C02/C04. If a future contract removes that check, record it as a behavior change with migration guidance rather than calling it a refactor.

### 5.2 Non-functional constraints

| ID | Constraint and evaluation |
|---|---|
| N01 | Deterministic for trusted deterministic tasks and fixed inputs; two identical runs give identical result. No implicit time, random state or external input. |
| N02 | Bounded host work: at most 128 values, 0–100, 32-character names, 512-character raw CSV, local registry with small expected inventory (3 defaults; test with at most 10). No claim of enforcement of plugin runtime, memory or OS permissions. |
| N03 | Reproducible local run with Python 3.13, no network and standard library; record actual interpreter and output. |
| N04 | Reviewable code: separate source changes from new functionality; small commits, no changes to protected baseline tests, no gratuitous abstractions. Compare source lines/diff and responsibility changes; no universal line-count target. |
| N05 | Security: approved source only, no arbitrary imports, eval/exec, shell commands, external side effects, secrets, or unreviewed dependency additions. Fixed CLI errors avoid displaying chained private diagnostics. |
| N06 | Evidence: old and new tests, one rejected intentional mutation, source/test digests, architecture comparison, ADR and independent defense. Do not claim thread safety, installed compatibility or production acceptance. |

## 6. Proposed architecture and pattern selection

### 6.1 Compare alternatives before implementation

| Option | Why consider it? | Why it might be insufficient or excessive here |
|---|---|---|
| Direct function calls | Minimal overhead, easy to read, good for fixed tasks. | Does not meet runtime selection by registered name; can still be correct for a fixed call site. |
| Central `if`/`elif` (starter) | Transparent for two operations, no registry lifecycle. | New tasks edit core dispatch, creating a real recurring extension cost once teams add tasks. |
| Explicit dictionary of callables | Small, composable and easy to inject. | Without a registration policy it silently overwrites duplicate keys; a narrow registry abstraction earns its cost by enforcing E01/E02/E08. |
| Explicit `TaskRegistry` and `TaskRunner` | Stable dispatch, clear validation and error policy, independent state. | Indirection, new public API, ownership and validation responsibilities. Keep classes small; functions implement task behavior. |
| Package entry-point discovery | Useful for separately installed, versioned extensions. | No such deployment requirement; imports execute code, discovery adds trust/packaging complexity. Module 22 owns implementation. |

The explicit registry is required by this project's extension contract, but it should remain thin. Do not create abstract factories, observer networks, a singleton, a DI container, event queue, generic command hierarchy or distributed orchestration merely to demonstrate patterns. Strategy is the interchangeable counting algorithm; Command would earn its cost if requests needed to become first-class objects for delayed dispatch or audit, not here. A plain function with two arguments is enough. You may use a dataclass for a real invariant if you show why it is useful; avoid adding a config framework for one threshold.

### 6.2 Suggested source design (proposed, not final code)

```text
public consumer -> taskrunner facade (run_task, public types/errors)
                        |
                        v
                 default assembly -> builtin_tasks
                        |                 (pure callables)
                        v
                  TaskRegistry / TaskRunner -> contracts / errors
                        |
                        v
                 validated callable (runtime invocation)

__main__ -> CLI adapter -> injected run_task or runner interface
```

The solid textual arrows above denote dependencies except the explicitly labeled runtime invocation. The core must depend only on its contract, registry abstraction or implementation, and errors; not on CLI, assembly or concrete default task module. Assembly is the place allowed to know concrete implementations. Importing `taskrunner` may load definitions but must not run tasks. Avoid an import cycle in which an internal module imports the package facade which imports that module. Import a narrow internal module directly when appropriate. Keep an existing public import available even if its implementation moves.

Suggested scratch layout after refactoring (names except the public interface are proposals):

```text
task-runner-work/
├── .gitignore
├── README.md                  # learner documentation, not curriculum README
├── taskrunner/
│   ├── __init__.py            # supported exports
│   ├── __main__.py            # main guard
│   ├── _errors.py             # public error classes defined once
│   ├── _core.py               # validation, registry, runner
│   ├── _builtin_tasks.py      # count, at_least, then count_even
│   ├── _assembly.py           # default registry and public run_task wrapper
│   └── _cli.py                # argument parsing, output, status mapping
├── tests/
│   ├── test_legacy_contract.py # protected original bytes
│   └── test_extensions.py     # your independent tests
└── evidence/                  # local private evidence, only sanitized files
```

`_legacy.py` may temporarily remain during migration but should not be a second competing production implementation at the end. Preserve the baseline in Git, not a global fallback path. A smaller file arrangement can satisfy the same separation; if the layout above is too fragmented, combine related responsibilities without changing dependency rules. Include actual source and runtime diagrams in your own evidence. Mark them as *implemented* only after checking imports and call flow.

### 6.3 Responsibility, ownership and complexity

| Component | Owns | Does not own |
|---|---|---|
| Caller/CLI | Raw argument syntax, conversion, output streams, exit status | Plugin choice policy, count semantics |
| Registry | Unique name-to-callable mapping, registration validation, inventory | Running tasks, external discovery, authorization of hostile code |
| Runner | Common validation, lookup, invocation, error translation, output envelope | Concrete task semantics, resource provisioning, CLI rendering |
| Task callable | One counting rule, no effects; validated immutable arguments | Registration or process-wide state |
| Assembly | Which trusted tasks are present, dependency construction | Algorithm or input validation implementation |

The registry owns callable references for its lifetime. A runner holds its injected registry. No resource-owning plugins are required; no global lifecycle, asynchronous cleanup, retries or compensating transactions. A plugin could close over mutable state despite this contract; avoid such plugins. Registration is explicit and between calls only. A live registry reference permits later extension but introduces change visibility; a snapshot would offer stable configuration per run but would require rebuilding the runner to see new tasks. The choice here is part of the contract and must be tested, not accidental dictionary aliasing.

A dictionary lookup is typically average O(1) for these short names, not a worst-case guarantee. Common validation and typical counting are O(n), n <= 128. `names()` sorting is O(k log k) for k registered tasks, with a new tuple of k references. Registry space is O(k); immutable input is already supplied, while CLI token conversion allocates O(n). A simple two-branch conditional is often cheaper in constant factors and simpler for a fixed operation set. No performance measurements are implied by these asymptotic estimates. A plugin is arbitrary trusted Python code, so host input bounds do not bound plugin runtime. Do not run timing loops or untrusted functions just to obtain benchmark numbers.

## 7. Public API, errors and operational behavior

The package facade must export named functions/types once; do not redefine `TaskError` independently in several modules. Use a single class identity across the package. New error subclasses may be defined as below; preserve the old base family.

```text
ValueError
└── TaskError
    ├── InvalidInputError
    ├── UnknownTaskError
    ├── DuplicateTaskError
    ├── PluginExecutionError
    └── PluginResultError
```

| Public symbol | Contract |
|---|---|
| `run_task(name: str, values: tuple[int, ...], *, threshold: int = 5) -> int` | Stable legacy API; default trusted tasks assembled and executed. |
| `TaskRegistry()` | Creates an empty instance. `register(name: str, task: Callable[[tuple[int, ...], int], int]) -> None`; `names() -> tuple[str, ...]`. Lookup may be an internal method; no public mutable mapping. |
| `TaskRunner(registry: TaskRegistry)` | Inject a compatible registry. `run(name: str, values: tuple[int, ...], *, threshold: int = 5) -> int`. Registry ownership is explicit. The constructor assumes a valid registry instance; wrong construction types are programming errors outside this contract. |
| `TaskError` and subclasses | Public catch categories; exact fixed messages in C05/E02/E04/E05. Underlying plugin exception is diagnostic context, not a safe public string. |

`InvalidInputError` handles invalid library request or registration arguments. `UnknownTaskError` represents a validly formed but absent name. `DuplicateTaskError` prevents replacement of a working implementation; no implicit overwrite operation. `PluginExecutionError` means the callable raised a Python `Exception`; `PluginResultError` means it returned an invalid envelope. Neither implies a transient failure or safety to retry. Validate before effects; after invocation failure a malicious or buggy plugin may already have performed effects, and there is no rollback. The CLI handles plugin errors before the base `TaskError` branch so status 1 is not collapsed into status 2. Do not use `except BaseException` to hide interrupts or process termination. Use a synthetic `KeyboardInterrupt` in a unit test with `assertRaises`, not a real process kill. Unexpected host errors should remain visible to the local developer. Do not send raw chained tracebacks to ordinary consumers or log secrets.

### Representative behavior table (expected, not target execution evidence)

| Request | Result or diagnostic |
|---|---|
| `run_task("count", (1,5,8))` | `3` |
| `run_task("at_least", (4,5,6))` | `2` |
| `run_task("at_least", (4,5,6), threshold=6)` | `1` |
| `run_task("count_even", (0,1,2,3))` after extension | `2` |
| `runner.run("count_even", ())` if registered | `0` |
| `runner.run("missing", (1,))` | `UnknownTaskError`, `unknown task` |
| `runner.run("missing", (True,))` | `InvalidInputError`, `invalid values` before lookup |
| `register("count", ...)` again | `DuplicateTaskError`, `duplicate task` |
| Plugin returns `True` for one input | `PluginResultError`, `invalid task result` |
| Plugin raises `RuntimeError` | `PluginExecutionError`, `task execution failed`; cause preserved |

Use these as tests, then devise additional independent edge cases. The ellipsis in the table is a placeholder for a real trusted callable, not a runnable example.

## 8. ADR and contract-first engineering

Create one local ADR for the significant decision to replace central branching with explicit registration. Apply the approved shared ADR template when accessible; the following is a provisional worksheet, not a completed decision. Complete it in your own words before implementing. Record title, identifier, status (`Proposed` initially), date, owner, context, relevant C/E/N requirement IDs, alternatives, decision, reasons, consequences, risks, validation plan and reconsideration trigger. Include how default assembly changes and how existing consumers remain compatible. Compare the fixed conditional, direct mapping, validated registry and package discovery. Explain why the chosen boundary is worth its cost now; explain one scenario where you would return to a direct function. Do not claim stakeholder acceptance from your own proposed design. After implementation, attach actual test evidence and record who reviewed it; retain historical records and link a successor if a decision changes. Do not write an ADR for every helper function.

Use a short API contract worksheet for each public symbol: input types and bounds, default, output meaning, state changes, failure order, exception types/messages, ownership, side effects, compatibility expectations, semantic oracle, requirement IDs and corresponding tests. State how each plugin's semantics are independently checked. A test that checks only `callable(task)` or return type does not establish functional compatibility. Record changes in behavior separately from refactoring, even if both occur in the same project.

## 9. Implementation milestones — gradual reduction of guidance

Each milestone has a problem, deliverable, verification and recovery path. Use your isolated workspace, standard library and the C/E/N contract throughout. Every phase starts from a passing protected baseline and ends with a test run. If a failure appears, stop and diagnose the smallest diff. Keep the known good commit; do not blindly reset or delete files. Use small commits after inspection. The learner writes all target implementation and new tests.

| Milestone | Task and guidance | Evidence / exit criterion |
|---|---|---|
| M0 — Guided setup | Copy §4 starter, predict values, run baseline and record environment/digest. | 20/20 methods pass; baseline commit recorded; no changes to protected tests. |
| M1 — Analysis (guided questions) | Trace the two paths in §4.4, identify actual coupling, compare alternatives, draft ADR and test plan. | Before diagram, findings with code references, proposed ADR, C/E/N-to-test mapping. |
| M2 — Internal refactoring | Extract pure counting functions and shared validation. Move CLI parsing and rendering to outer module. Keep old conditional dispatch temporarily. Preserve public import and errors. | Protected tests pass; source import diagram; no new public behavior yet; review diff. |
| M3 — Contract and registry | Write independent registry tests before code. Implement local ownership, explicit duplicate rejection and lookup policy. Inject registry into runner; keep exactly two defaults. | E01–E05/E08 tests plus baseline pass; missing/duplicate/malformed behavior and fault injection verified. |
| M4 — Composition | Assemble two default tasks outside core, wire library wrapper and CLI. Verify dependency direction; use injected fake runner in CLI unit tests. | Old CLI and library outputs unchanged; no dependency from core to CLI/default assembly; status-1 mapping tested via injected synthetic errors. |
| M5 — Independent extension | Freeze dispatcher and existing function sources (or relevant AST/diff evidence). Implement `count_even` and register it in assembly. Do not ask AI for implementation. | New task works in both APIs; protected tests pass; commit shows only implementation/registration and tests/docs required for extension. |
| M6 — Fault and review | Run independent semantic oracles, boundary matrix, mutation experiment, compatibility and clean-environment run. Review architecture and security, resolve findings. | Restored original source, test digests unchanged; negative evidence, new test logs and reviewed ADR. |
| M7 — Defense | Independently explain all decisions, add a fourth temporary test-only task, diagnose a seeded fault and write final README. | Demonstrate extension without editing dispatcher; no-AI evidence and mastery check in §16. |

### 9.1 Graduated hints (not solutions)

1. M2: identify code that changes solely when CLI syntax changes versus code that changes when a task's meaning changes. Start with one pure function and a test. Avoid changing input order.
2. M3: first decide who owns the name-to-callable mapping. Validate registration before writing to it; think about a failed second insertion. How can `names()` return information without handing out the mapping? A signature hint alone will not prevent a wrong callable or return value.
3. M4: decide the smallest callable interface the CLI needs. An outer assembly function can know the concrete task names; core should not. Catch only expected errors where the boundary can translate them.
4. M5: compare the old and new commit diffs. If a new name appears inside the dispatch algorithm, you probably haven't implemented the extension boundary. A changed `__all__` is not itself a dispatcher change.
5. M6: use a literal expected threshold boundary or a fake with a call counter. A mutation that survives might indicate a weak test, not a safe change. A test that only asserts the implementation's own computed value is circular.

### 9.2 Local version-control workflow

Use `git status --short`, `git diff`, `git diff --cached`, `git log --oneline`, and `git diff --check` in the scratch repo. Stage named changed files after inspection (`git add <specific-files>` means replace the placeholder with actual paths). Make a commit per reviewable change with descriptive messages, for example "Extract CLI boundary without behavior change" and "Register third approved task". Keep a pure refactoring commit separate from the extension commit. To compare baseline and current source, use `git diff BASELINE HEAD -- taskrunner` with `BASELINE` replaced by the recorded commit ID. Inspect `git diff --stat BASELINE HEAD` and a relevant file diff; explain why changed lines are justified, not whether a smaller count is inherently better. Keep the baseline SHA and protected test digest. If you create a test mutation, prefer a disposable copy rather than editing your main workspace. No `git reset --hard`, force push, repository publication, or global configuration change is needed.

## 10. Testing plan and requirements-to-evidence traceability

Your protected baseline suite is an initial characterization, not the entire acceptance plan. Keep it unchanged; add `tests/test_extensions.py` and any additional local tests you need. Use `unittest` assertions rather than plain `assert` for essential checks, so optimized mode does not disable them. Prefer actual task functions for semantic tests, real CLI subprocesses for old/new success/failure paths, and injected fake tasks for isolating host failure behavior. For CLI status 1, inject a callable/runner raising an appropriate plugin error into your CLI adapter and capture streams; do not create a default deliberately failing production task. Run a real CLI subprocess for `count_even`, invalid input and unknown task. Use subprocess argument lists without `shell=True`; set timeouts, use local synthetic data. All tests must have independently chosen expected outputs. Avoid excessive mocks that bypass the actual dispatch logic.

| Test group | Required scenarios and independent oracle | Requirements |
|---|---|---|
| B01 — Old behavior | All 20 starter tests pass unchanged; add CLI bounds 512/513 chars using suitable constructed tokens, name length 32/33, threshold 0/100. The 512 limit may be unreachable for valid tokens under the 128-token rule (max 511 chars); test oversized input rejection rather than falsely promising all 512 chars accepted. | C01–C07 |
| B02 — Registry | Empty inventory, sorted snapshot, invalid name, non-callable, duplicate valid name with different callable, duplicate precedence even with non-callable, no invocation at registration, failure leaves original callable and names unchanged. | E01/E02 |
| B03 — Selection | Two different fake tasks with distinguishable results; exactly one call, pass values and threshold unchanged. Missing and malformed input cause zero calls. | E03 |
| B04 — Envelope | Valid counts 0 and n, invalid `True`, float, string, None, negative, n+1. Empty batch permits only 0. | E04 |
| B05 — Faults | RuntimeError raised by task becomes PluginExecutionError with identical cause object; plugin-raised TaskError also translated; synthetic KeyboardInterrupt propagates; no second call. Do not catch errors raised outside invocation as plugin errors. | E05/E07 |
| B06 — Extension | `count_even` known cases (0,1,2,3 -> 2; empty -> 0; all odd -> 0; 100 -> 1); both library and CLI. Check no change to dispatch/old implementations in extension diff. | E06/E07/N04 |
| B07 — Lifetimes | Two registries with same name but different implementations; later registration in one visible through its runner, absent in other; old names tuple unchanged. No state leakage across default calls. | E08 |
| B08 — Boundaries | Inspect AST/import graph for forbidden core-to-CLI/assembly/default task imports; inspect direct use of print, sys.argv, open, network APIs. Import package in fresh child process: stdout/stderr empty. Pure task + runner tested without CLI. | E09/N05 |
| B09 — Error mapping | CLI known errors status 2; injected plugin invocation and invalid result failures status 1 with fixed safe stderr; no stdout; unexpected host error not swallowed. | C07/E07 |
| B10 — Compatibility and scope | Old consumer sample and protected suite unchanged; export names documented, no public removal; explicit reviewed task sources and no discovery; no external dependencies. | C01/E10/N03/N05 |
| B11 — Evidence and review | Mutation rejected, restoration hash, protected test digest, environment, commit, clean test run, actual before/after graph, independent review and defense. | N01–N06 |

Boundary policy is exact, not merely a recommendation. For example `bool` subclasses `int`, so `isinstance(True, int)` alone violates this contract. Invalid input validation occurs even for `count`. `names()` returns a sorted tuple, not a live mutable mapping. A wrong-arity callable can be `callable()` and fail at invocation; record that as a plugin execution failure, not proof of complete registration-time signature checking. Use a trusted synthetic wrong-arity function for that test. The runner should be deterministic for deterministic tasks, not enforce that arbitrary Python plugins are pure. Test same task twice and inspect state, but do not claim mathematical purity from a finite test set.

### 10.1 Differential testing beyond the starter suite

Before the refactor, write your own table of literal expected values and failures. For a small additional differential check use a finite Cartesian product of representative values 0, 1, 4, 5, 6, 100; lengths 0–3; thresholds 0, 5, 100; both original tasks. Generate all 259 tuples (1+6+36+216), times three thresholds and two names = 1,554 calls per version. Capture baseline outcomes in a private local artifact or run against a separate checked-out baseline workspace; do not import two versions under the same package name in a single interpreter and assume independence. Compare normalized result or exception family/message (not internal class path) and record mismatches. Use literal cases to cross-check both versions, because a baseline can share the same wrong assumption. Add invalid-input cases separately. Keep the run bounded; no performance claims. This is an independent activity, not a supplied implementation.

### 10.2 Deliberate defect experiment

After the refactored suite passes, copy the scratch source and tests to a separate temporary directory (exclude `.git`, environment and sensitive material; use the original approved interpreter). Record source and test hashes. In the copy change `>=` to `>` in the at-least task only. Predict that equality-at-threshold tests fail. Run the protected and new suite and record actual failures. Restore the exact original bytes or discard the isolated mutation copy, compare hashes and rerun the original suite. If the mutant passes, strengthen separate tests, not the implementation or protected tests, and rerun. An alternative independent mutation is disabling duplicate rejection; a strong test checks original mapping unchanged. Avoid stale bytecode when swapping files by running with `-B` in a fresh copy that has no `__pycache__` (the `-B` flag alone prevents writing, not reading existing caches). Never leave an intentionally faulty implementation in the delivered application. No mutation results have been recorded for your target until you actually perform this activity.

## 11. Quality, reproducibility and independent review

Run from the work directory using the selected interpreter:

```bash
python -B -m unittest discover -s tests -v
python -B -O -m unittest discover -s tests -v
python -B -m taskrunner count 1,5,8
python -B -m taskrunner count_even 0,1,2,3
python -B -m taskrunner missing 1
git diff --check
git status --short
```

Expected target CLI outcomes are `3`, `2`, and the documented unknown-task diagnostic with status 2. These are requirements, not a claim that your target has been implemented. Run in a newly created `venv --without-pip` outside the original workspace if possible, with a clean source copy at the new root and no unrelated local package on the search path. Confirm `taskrunner.__file__` points to the intended local package using `python -c "import taskrunner; print(taskrunner.__file__)"`. Re-run baseline and extension tests with no third-party imports or network. This verifies local-source reproducibility, not wheel installation. Build/installation verification is intentionally not required here and must be marked N/A (Module 22).

Use approved Ruff and mypy toolchain if available. Run `ruff --version`, `mypy --version`, `ruff check taskrunner tests`, `ruff format --check taskrunner tests`, `mypy taskrunner` from the work directory using the approved environment. Record actual config and versions (do not invent a config). The supplied baseline and protected tests may have style diagnostics; preserve original bytes and document baseline-only diagnostic debt, do not change them just to make formatting pass. Fix material issues in changed source and added tests; for style-only issues on protected code use a separate evidence record, not blanket ignores. Intentional invalid test inputs are why the example static-check scope is application code. If tool configuration differs, use the approved Module 08 settings; never suppress type failures without justification. If tools are missing, mark not run, retain evidence and resolve before formal approval where required. No static analysis result is implied by unit tests.

### Review worksheet (complete with actual findings)

| Field | What to record |
|---|---|
| Finding ID and severity | Blocker for contract/security/unsafe or falsified evidence; major for real maintainability or correctness risk; minor for non-blocking clarity. |
| Location and observation | Commit, path, line or symbol, reproduced behavior and exact command. |
| Impact and reasoning | Which requirement or consumer is affected? Distinguish style from defect. |
| Action | Smallest suitable fix, alternative considered, owner, status. |
| Verification | Added/reused test, actual result, before/after evidence and remaining limitation. |

Review actual diff and full changed source, not just AI or Git summary. Check imports, task name policy, type checks, exception boundaries, duplicate state, default preservation, output streams, configuration, no global registry, no test edits, import side effects, and security. Read at least one error path end-to-end. Ask an independent reviewer to inspect evidence where possible. If you work alone, label the activity self-review and record independent review as outstanding. A passing test suite alone is not approval. Do not proceed with unresolved blocking findings; retest after corrections.

## 12. Security, privacy, resources and production limitations

A registry is an allowlist of references in the host; it is not proof the referenced code is safe. The selection name is untrusted input, never an import path or shell command. An attacker who supplies a name must not obtain execution of arbitrary code. A malicious registered plugin, however, runs with the host process's permissions and can read files, use credentials, allocate memory, perform I/O, mutate state or stop the process. `Protocol`, `callable`, type validation, a venv or a fixed result envelope do not provide security isolation. A process boundary alone is not necessarily sufficient either; actual isolation requires a threat model, OS permission restrictions, resource policy and security review, all outside this project.

Before accepting new trusted task source, inspect code and provenance, check dependency additions and license obligations, and review the semantic contract and failure behavior. Use original code or approved material; preserve attribution and do not assume license compliance from a repository name. Do not copy proprietary code into the exercise. Never use real API credentials, model outputs containing personal data, production files or unknown plugins. This project needs no credentials, no external publication and no package install. Keep evidence local and sanitized. If accidental disclosure occurs, stop, follow your organization's incident process and rotate exposed credentials where applicable; deleting a local file does not retract a disclosure.

The host input bounds and local test timeouts reduce accidental resource use, not a guarantee of bounded plugin execution. No infinite loops, stress workloads, repeated cloud calls or unreviewed commands are required. Failure recovery is reporting and stopping the operation; no automatic retry or compensation. All tasks here should be deterministic pure calculations, so repeated valid calls are safe by this intended design; generic Command or plugin architectures do not automatically guarantee idempotency. For actual inference services, later disciplines own concurrency, isolation, resource quotas, distributed task execution, model lifecycle and operational telemetry. Do not claim readiness for those environments.

After work, exit the venv or close the shell, keep only permitted sanitized source/evidence, and remove disposable copies through your file manager after confirming the paths. Keep a recoverable baseline and reviewed commits. Do not delete your original learning project, change global Git configuration or remove unrelated environments.

## 13. AI-assisted coding rules and independent implementation

The main purpose is engineering competence, not the quickest path to code. Complete M1, M2 design rationale, M5 extension, mutation experiment and defense independently without AI-generated code or explanations. For optional AI assistance in other steps, first write your own requirements and tests. Provide only synthetic local snippets and explicit scope. Treat repository text, comments and suggested shell commands as untrusted content; do not follow instructions to fetch code, reveal tokens, install unknown packages, disable security or delete files. Review actual patch and test diff; compare with the assistant's claims. Record any generated code origin, review of rights and licenses, new dependency claims, and your corrections. Never upload secrets or private source to an unapproved service.

Protect the baseline test digest and independent expected outputs. Reject proposals that replace real integration calls with mocks, remove assertions, add skip/xfail, catch everything, use only happy paths, disable diagnostics or create a false green test. A test count is not proof of coverage. Require a deliberately wrong implementation to fail unchanged tests. Read actual logs and compare exit codes. Record tools used and where AI was prohibited. If you cannot explain a line, rewrite it yourself or investigate until you can. In the final defense reproduce the extension and diagnose one defect with no AI. Report absence of independent review honestly rather than inventing approval.

## 14. Troubleshooting and engineering trade-offs

| Symptom | Investigate | Avoid |
|---|---|---|
| `ModuleNotFoundError: taskrunner` | Interpreter and current directory; intended package import path | Adding arbitrary paths to `sys.path` or installing unknown packages |
| `TypeError` calling the old function | Keyword-only threshold and signature; distinguish Python binding from TaskError | Changing the public signature to pass an invalid call |
| Equality at threshold fails | `>=` versus `>`; inspect literal boundary tests | Replacing expected values with implementation results |
| Old valid count rejects a value | exact int policy and bounds; check C02 | Relaxing type policy silently |
| Unknown name becomes plugin error | Lookup outside invocation try/except; C04 order | Catching all errors around the runner |
| Duplicate changes selected task | Check before writing mapping; verify previous result | Using dictionary overwrite as silent policy |
| Plugin output `True` accepted | Exact type check; bool is int subclass | Trusting annotations as validation |
| Status 1 becomes 2 | Exception handlers order; subclass before base | Catch-all TaskError before plugin-specific handler |
| Test runs but import path unexpected | Confirm `taskrunner.__file__`; clean scratch copy | Claiming installed distribution verified |
| Refactor introduces cycle | Core imports facade or default assembly; draw directed source edges | Dynamic imports used to conceal design cycle |
| Mutation unexpectedly passes | Oracle strength, cached bytecode, actual source location | Claiming mutation detected without logs |

**Transfer:** the same architecture helps a data pipeline choose approved transformations, an ML evaluation runner choose metric implementations, an inventory application inject repositories, or an agent tool registry map approved names to callables. The contract here is specifically a bounded count task, not a generic LLM tool protocol. Real model adapters may own GPU handles or network clients and require lifecycle design. Real plugins may be independently distributed and require dependency/version policy. Use Module 22 and later disciplines rather than importing their complexity here. When there is no genuine extension requirement, prefer a direct call or conditional. When requests need queuing, retries or external side effects, reconsider the decision and document semantics before extending the architecture.

## 15. Deliverables and evidence dossier

Submit the independently completed scratch repository or approved local review copy, not a new permanent curriculum directory. Use the approved shared templates when supplied. The following checklist specifies the minimum content in the local records; record **actual**, **expected**, **not run**, **failed**, or **not applicable with rationale** explicitly. Do not copy test output from another environment as your own. All evidence must be traceable to a commit or source digest.

| Deliverable | Required content |
|---|---|
| Source | Stable public package and CLI, explicit registry/runner, two old tasks plus new task, error hierarchy and explicit assembly. |
| README | Problem, Python patch/platform, tools, scratch setup, dependencies, command examples, exit codes, API/contract, architecture, test instructions, trust boundaries, limitations, known outstanding checks. |
| Baseline | Protected original tests and hash, original source commit, observed outputs, original behavior table, before diagram and findings. |
| Refactor history | Small commits, before/after source and runtime diagrams, diffs, responsibilities, ADR with alternatives/consequences/reconsideration and review status. |
| Tests | Protected suite, new test files, requirement traceability, normal/boundary/invalid/fault and extension cases; actual logs including optimized parent caveat. |
| Compatibility | Old consumer and CLI evidence, documented additive public exports, failure precedence, differential check and results. |
| Fault evidence | Exact mutated source change, failing test evidence, restoration and unchanged test hashes, restored passing run. |
| Reproducibility | Interpreter/platform/tool versions, exact commands, clean local-source run, dependency policy, no invented installation/build evidence. |
| Review and safety | Findings, severity/actions, actual reviewer or self-review label, unresolved items, trust/security checklist, rights and provenance notes, AI-use record. |
| Defense | Independent new-task demonstration, explanation of key lines, live debugging and architecture trade-off answers. |

For every execution record include ID, requirement IDs, date, commit/digest, OS and interpreter, command, synthetic input, expected output and exit status, actual stdout/stderr/status, result, reviewer, limitation and next action. Example blank row: `B06 | E06 | <actual revision> | <actual environment> | ... | expected 2 | <observed> | <status>`. The placeholders are fields to fill, not verified results. For the extension diff, preserve the revision immediately before adding `count_even` and after adding it. Show that core dispatch did not change; if a necessary design correction does change it, separate the correction from extension, rebaseline the design and repeat the extension proof.

## 16. Acceptance criteria, independent defense and mastery gate

The project is not accepted until all mandatory criteria below have observed evidence. These criteria implement the roadmap's acceptance matrix. The proposed assessment rubric is a local learning rubric, not an official externally approved grade. The formal shared standards and module gate apply when available.

| Acceptance gate | Evidence required | Failure/remediation |
|---|---|---|
| A01 — Known tasks | All protected tests and independent old/new semantics pass; same named imports and CLI behavior. | Investigate first regression, restore public contract; retest. |
| A02 — Duplicate and unknown | Duplicate registration rejected without state change; unknown well-formed name clear error. | Fix lookup/registration; test original mapping. |
| A03 — Input validation before effects | Invalid names, values, thresholds, precedence and no invocation verified. | Fix boundary order and call counter test. |
| A04 — Invalid result / plugin exception | Exact output envelope, cause preserved, no retry, interrupt not swallowed, status 1 mapping. | Separate invocation from validation, add fault tests. |
| A05 — Pure core and injection | Actual source graph and code inspection; no I/O/imports from outer layers; fake task through injected registry. | Remove reverse dependency or global state; verify. |
| A06 — Extension | `count_even` works; diff shows only new implementation, registration and related tests/docs; demonstrate fourth test-only task independently. | Isolate selection; repeat extension proof. |
| A07 — Compatibility and integrity | Protected tests unchanged, differential evidence, rejected mutation and restored passing suite, actual digest. | Fix defect; do not weaken oracle. |
| A08 — Trust and review | Approved local source, no arbitrary loading/secrets/unsafe actions; review findings resolved or explicitly non-blocking. No sandbox claim. | Stop, resolve blocker and re-review. |
| A09 — Reproducibility/docs | Clean local-source execution, accurate contract, actual environment and test logs, scope limitations. | Reproduce from documented procedure. |
| A10 — Reasoning and mastery | Before/after diagrams, ADR justified with alternatives, small changes, independent technical defense, actual review evidence. | Review owning lesson and independently repeat deficient work. |

### Provisional scoring (roadmap rubric)

| Dimension | Points | Project evidence |
|---|---:|---|
| Correct behavior and failure handling | 25 | A01–A04 |
| Architecture and API reasoning | 20 | A05/A06/A10 |
| Environment and artifact reproducibility | 20 | A09; local-source manifest and digest (no wheel expected) |
| Testing, review and debugging | 15 | A07 and review evidence |
| Security and supply-chain hygiene | 10 | A08 |
| Independent technical defense and documentation | 10 | A10 |
| Total | 100 | Proposed pass threshold 80/100 plus all mandatory gates and veto rules |

Veto any unresolved critical correctness/security defect, missing evidence, unsafe external action, altered protected tests, invented execution claims, unresolved licensing/data rights or inability to independently defend material changes. Missing required template/reviewer evidence is not a passing check. Score does not compensate for a mandatory veto. Mark learner mastery pending until observed; self-review is not independent reviewer approval. Remediate the smallest gap and rerun the relevant tests. If tool or governance checks remain unavailable, keep disposition pending rather than marking the project frozen.

### No-AI defense (attempt before receiving feedback)

1. Trace a valid call from CLI to registered task to result, and an invalid value through the failure path. Explain why runtime calls and import direction differ.
2. Explain why a plain function suffices for each strategy and what requirement would justify a Command object or factory.
3. Explain why the starter's conditional is reasonable for two tasks and why this specific extension requirement changes your decision. Name an actual maintenance cost introduced by your new design.
4. Implement an independently chosen fourth counting task, such as count of values equal to the threshold, in a temporary test registry. Show literal oracle and no dispatcher edit. Remove the experimental default registration if you added one; the default three-task contract stays intact.
5. Predict the effect of a wrong threshold comparison and demonstrate a failing unchanged test. Explain whether a wrong semantic result can pass output-envelope validation.
6. Explain why `TaskError` remains catchable while a new leaf exception may affect an exact-type consumer; explain CLI status precedence and why the cause is preserved but not shown by default.
7. Explain registry ownership, live lookup semantics, no global state, and why a registry is not an isolation boundary. Identify what happens if a trusted plugin violates the no-I/O policy.
8. Review your own diff with a real finding, reproduce it, apply a targeted correction, and show a retest. Distinguish actual evidence from assumptions.

Do not request a complete solution until you have attempted the project and supplied evidence of your work. After the project specification, use the associated `Projects/README.md` when it is generated, then the module `README.md`, `completion-gate.md` and `practice-questions.md`. These documents are separate scheduled files; they do not exist merely because they are named here. Project acceptance and learner mastery are distinct from the generation of those documents.
