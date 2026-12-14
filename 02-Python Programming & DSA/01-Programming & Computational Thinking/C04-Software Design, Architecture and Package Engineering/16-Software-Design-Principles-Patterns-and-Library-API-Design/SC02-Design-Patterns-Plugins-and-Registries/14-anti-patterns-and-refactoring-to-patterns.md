# Anti-patterns and Refactoring to Patterns

**Discipline:** 02-Python Programming & DSA/  
**Stage:** 01-Programming & Computational Thinking/  
**Category:** C04-Software Design, Architecture and Package Engineering/  
**Module:** 16-Software-Design-Principles-Patterns-and-Library-API-Design/  
**Subcategory:** SC02-Design-Patterns-Plugins-and-Registries/  
**File:** `14-anti-patterns-and-refactoring-to-patterns.md`  
**Sequence:** Category 30/77 · Module 11/23 · Requested inventory 11/21  
**Instructional baseline:** Python 3.13, standard library only.

## 1. Purpose, prerequisites and learning progression

A program can produce the right answer today yet become difficult to modify tomorrow. This lesson teaches how to identify design weaknesses from evidence, select the smallest useful improvement, and demonstrate that the improved implementation still meets its existing behavioral contract. You will use the design principles and patterns already studied, rather than learn a new catalog of patterns for its own sake.

By the end, you should be able to distinguish a smell from a defect and an anti-pattern; identify maintenance costs and their causes; replace inappropriate abstractions with simple functions, explicit dependencies or composition; introduce a Strategy or Adapter only when a genuine problem calls for one; protect behavior using characterization and regression tests; and defend a design change without AI assistance. The final module project refactors a task runner; this lesson is a smaller preparatory exercise, not the module project itself.

| Prerequisite | Diagnostic question | Remediation |
|---|---|---|
| C01 Module 04 | Can you pass a function without calling it, and distinguish a return value from an effect? | Functions, callables, pure functions and composition |
| C02 Module 06 | What happens to later statements if an exception propagates? | Exception handling and cleanup |
| C03 Modules 10–12 | Can you choose composition instead of inheritance and explain a callable contract? | Class design, protocols, generators |
| C04 Module 08 / C05 Module 09 | Can you import local modules, run tests and interpret a failing assertion? | Modules and testing/debugging |
| SC01 16.01–04, 16.15 | Can you explain coupling, dependency direction and explicit injection? | Previous SC01 lessons |
| SC02 16.05–09 | Can you identify the intent of Factory, Adapter, Strategy, Observer, Command and Registry? | [05](05-pythonic-design-patterns-overview.md), [06](06-creational-patterns-factory-builder-and-singleton-alternatives.md), [07](07-structural-patterns-adapter-facade-and-proxy.md), [08](08-behavioural-patterns-strategy-observer-and-command.md), [09](09-plugin-and-registry-patterns.md) |

Check yourself: `sum` is a callable; `sum((1, 2))` is a call returning `3`. If a delivery callback raises, ordinary execution stops unless the exception is handled. A passing test suite supplies evidence for tested cases, not a proof of all possible behavior. Explain these facts independently before proceeding.

Study order: theory → inspect a bad design → specify its contract → run characterization tests → refactor in small steps → run the unchanged suite → investigate a deliberate failure → complete independent exercises → defend the result. Use a trusted local Python interpreter and editor; run `python --version` to select the intended interpreter. On Windows you may use `py -3.13` consistently instead if available. All data are synthetic. No installation, credentials, remote repository, service, or external API is required. Plan about 4–6 hours plus independent practice; this is a suggested study budget, not a gate.

## 2. Design problems from first principles

A **design** organizes the responsibilities, dependencies and collaborations of code. Its quality is relative to the requirements and constraints. A **defect** is behavior that violates an intended requirement. A **code smell** is an observation that suggests an investigation: for example, a class that keeps changing for unrelated reasons. A smell is not proof that the code is wrong. An **anti-pattern** is a recurring approach that tends to produce harmful consequences in its context even though it may look convenient initially. A **design pattern** is a reusable design approach to a recurring problem, including its costs. **Technical debt** is the future cost associated with design decisions that make later work harder; it is not a synonym for all old or ugly code.

**Refactoring** changes implementation structure while retaining the intended externally observable behavior. An intentional change to a discount threshold, exception type, output order or supported input is a feature change or bug fix, even if the same commit also reorganizes code. Keep the two changes separate when feasible. A rewrite replaces substantial implementation and may be warranted, but carries a different verification and migration risk.

Imagine a small evaluation program that reads measurements, calculates a score, formats a report and writes it. Initially a single function may be appropriate. After the team adds a second delivery method and three scoring rules, the function repeatedly changes for unrelated reasons. A scoring fix now requires testing report delivery, and changing formatting risks changing math. The relevant question is not whether the function has 30 lines or 300; it is whether observed change pressure, error paths and responsibilities justify a boundary.

```text
Observation -> hypothesis -> evidence -> smallest candidate change
            -> baseline tests -> one transformation -> rerun tests
            -> review contract and trade-offs -> retain or revert
```

Evidence can include recurring tickets that touch unrelated areas, repeated bugs in copies of a rule, tests needing elaborate setup, import cycles, confusing failure traces, or measured latency regressions. Do not claim that a hypothetical problem has occurred. Collect evidence locally; production incidents require authorized logs and privacy controls.

## 3. Recognizing recurring anti-patterns

| Symptom / approach | Mechanism and risk | Investigation | Candidate improvement and counterexample |
|---|---|---|---|
| God object / large unfocused class | A central object controls rules, I/O, configuration and state; unrelated changes compete for the same methods and invariants. | Which methods use the same data? Which requests change them together? | Extract a calculation or collaborator; a cohesive parser with many methods may be fine. |
| Excessive inheritance | Subclasses depend on base-class assumptions, override order and protected state; changes propagate across hierarchy. | Trace a base method calling an override; check substitutability. | Delegate to a function or contained object. A stable hierarchy that obeys a genuine contract may remain. |
| Hidden dependencies | A function looks self-contained but consults a global client, clock, configuration or locator. | Follow names to their sources; change test order or substitute the dependency. | Pass the needed value or callable explicitly. Constants need not become injected services. |
| Global mutable state | Calls share one list, dictionary or client; tests and requests may influence each other. | Compare two independent instances and verify who owns mutation. | Instance-local state or explicit shared ownership. A process-wide cache may be warranted with explicit lifecycle and concurrency controls. |
| Repeated conditional structures | The same task selection or policy appears at multiple sites; a new case must be added consistently. | Identify whether conditions express the same semantic rule. | Extract a rule, or centralize dispatch; two independent business policies should not be merged just because they look alike. |
| Excessive coupling / circular dependency | Concrete collaborators or mutual imports tie components to details that change together accidentally. | Draw actual imports and runtime calls; reproduce problematic initialization order. | Move a common contract to a stable owner, invert a dependency, or merge inseparable responsibilities. An ordinary one-way import is not a defect. |
| Inappropriate abstraction | An abstraction hides important differences, produces surprising exceptions or forces irrelevant parameters. | Find clients that need workarounds or type checks. | Split the contract or inline the abstraction. Keep a real common contract if it simplifies callers. |
| Unnecessary factories | A factory always returns one known type with no meaningful configuration or lifecycle policy. | Compare a direct constructor and the factory call graph. | Use direct construction unless assembly, selection or a compatibility boundary justifies the factory. |
| Unnecessary wrappers | Methods merely relay calls without simplifying, translating, enforcing policy or protecting compatibility. | Trace every forwarding layer. | Inline or expose the real operation. An Adapter, Proxy or Facade with a concrete purpose is not needless. |
| Premature extensibility | Speculative registries, hooks, plug-in loaders or generic configuration DSLs add unused states and tests. | Identify actual accepted extension requirements and consumers. | Start with a direct function or small conditional; introduce explicit extension points when requirements warrant it. |
| Pattern misuse | A pattern is chosen for its name rather than the problem. | Describe the original problem without naming the pattern. | Choose the least costly solution; remove patterns that no longer earn their complexity. |

Large classes, conditionals and global names are not inherently anti-patterns. An immutable table of domain constants is not mutable shared application state. An intentionally fixed set of cases can be easier to audit as a `match` or `if` than as a configurable registry. It is often safer to keep a boring design than to replace it with a clever one.

### 3.1 Excessive inheritance and substitutability

Suppose a `Report` base class promises that `render()` returns text without sending it. A subclass overrides `render()` to send email and returns `None`. It violates the original behavioral promise despite using the same method name. Inheritance is not the problem by itself; the mismatch between the subtype and the contract is. Prefer a renderer that produces text and a separately supplied delivery function. When a hierarchy has stable invariants and clients can safely substitute any subtype, it may be entirely appropriate.

### 3.2 Duplicate code versus duplicate knowledge

Two branches may use `value >= limit`. If both represent the same eligibility rule and must always evolve together, centralize the policy. If one is a model quality release threshold and the other is a billing alert, keep them separate unless domain owners actually require the same policy. A shared helper that couples these independent requirements can be worse than the duplication. DRY concerns shared knowledge, not simply visually identical lines.

### 3.3 Hidden state and testability

A module-level mutable list has a lifetime tied to the loaded module instance and references to that object. Mutating it changes what other holders of the same reference see. Rebinding it does not update old aliases. Different processes and interpreter contexts need not share that list. Global state is not a distributed coordination mechanism. Explicitly managed dependencies make the lifetime visible; they do not automatically make concurrent mutation safe.

## 4. Selecting appropriate refactoring techniques

| Observed pressure | Small refactoring | Larger pattern only if justified |
|---|---|---|
| A long function mixes business rules and printing | Extract Function; move effect to edge | Facade if several real subsystems must be coordinated |
| A rule copied in several places | Extract a named predicate | Strategy if alternatives need selection |
| Repeated task-type conditionals | Centralize one dispatch | Callable registry if named extension is a requirement |
| Client depends on vendor-specific format | Translate at one boundary | Adapter if incompatible interface must remain supported |
| Every operation forwards through redundant wrapper | Inline Function or remove middle man | Proxy only for a real access/lifecycle concern |
| Deep hierarchy shares incidental code | Replace inheritance with delegation | Composition with narrow contracts |
| Constructor creates expensive resources invisibly | Pass a collaborator | Factory if creation policy/lifetime is variable |
| Long parameter list obscures one cohesive value | Introduce parameter object if meaning is stable | Builder only when construction genuinely needs stages |
| Callers rely on undocumented shared state | Isolate compatibility boundary; add explicit alternative | Do not silently remove or reset externally observed state |
| Many independent consumers need a notification | First consider explicit calls | Observer with explicit ordering, cleanup and error policy |

This table is a decision aid, not a mechanical transformation list. The earlier lessons establish intent; advanced refactoring catalogs, Git history investigation and legacy archaeology belong to Module 23. For each proposed change ask: what maintenance problem does it solve, what contract does it preserve, which alternative is simpler, what new coupling or lifecycle does it create, and what evidence would make us reject it?

A useful pattern choice is often incremental. Extract calculation from I/O before introducing Strategy. When a fixed conditional remains clear, keep it. When the requirement is to add named operations without editing dispatch, a dictionary of functions can be a sufficient Strategy implementation. A registry class, descriptors and plugin lifecycle are extra features, not prerequisites for choosing a function.

## 5. Behavioral preservation and verification design

The **observable contract** includes relevant return values and types, exceptions and messages where relied upon, argument defaults and validation order, output text and ordering, state changes, effects, resource cleanup, and public names. Non-functional requirements such as maximum latency or memory are contracts too when specified. Internal helper names and the number of classes are normally implementation details. Do not change a public signature during a refactor merely to make the new architecture easier.

A **characterization test** records selected behavior of existing code. It may document a bug, so discuss questionable behavior before treating it as a permanent requirement. A **regression test** prevents a known undesired change from returning. A **differential test** compares outputs of two implementations under matching inputs and initial state. Differential agreement is valuable, but two implementations can share a defect. Use independent expected results as well. Check negative cases and failure ordering, not only happy paths.

Example: input `(3, 5, 7)`, threshold `5`, count eligible = `2`, sum eligible = `12`. Derive these results by hand, not from the implementation under test. If the old code emits `count_at_least: 2` and records it after printing, new code must not record first or suppress a printing error. The order is observable and a later effect may never occur when an earlier one fails.

Workflow: identify the supported behavior; write test expectations; run them against the old implementation; preserve that baseline; change a single logical concern; run tests; inspect the actual diff; add new targeted tests without weakening old ones; review any contract change separately. A small passing suite does not prove an unbounded input space, performance, thread safety or full compatibility.

## 6. Guided practical coding — local measurement report runner

**Difficulty:** intermediate. **Objective:** transform a combined task function into a pure calculation boundary, an explicit delivery coordinator and a legacy-compatible facade. **Prerequisites:** §1, previous SC01 and SC02 lessons. **Tools:** Python 3.13 and its standard library; no network. **Workspace:** create a new scratch directory named `refactor14_demo` outside the curriculum tree. Do not overwrite existing project files. Save each block below using its indicated name. The temporary files are an exercise, not additions to the official curriculum tree.

**Scenario:** a synthetic measurement tool accepts named operations. Two threshold operations share exactly one eligibility policy. Existing users depend on a printed line and a public history list. New users want reusable calculations without output, and the next accepted task extension will need named selection. The maintenance problem is concrete: the old calculation and reporting are tied together, and the threshold policy is duplicated. A direct conditional remains a legitimate alternative if the named extension requirement disappears.

### 6.1 Contract (approved for this exercise only)

| Operation | Meaning |
|---|---|
| `count` | Number of entries |
| `sum` | Sum of entries |
| `count_at_least` | Number of entries greater than or equal to threshold |
| `sum_at_least` | Sum of entries greater than or equal to threshold |

- Public function: `run(task, values, threshold=0) -> int`; positional and keyword arguments are supported. Names are exact lowercase strings. Values must be an exact tuple of exact integers from 0 to 100,000 inclusive, at most 1,000 entries. Empty tuples are valid. The threshold must be an exact integer in the same range even when the operation does not use it. Reject `bool` deliberately (it is an `int` subclass).
- Validation order: task name, tuple type, length, individual elements in input order, threshold. Invalid arguments raise `ValueError` with the messages shown in the baseline; no print or history change follows. Normal result is an integer. Print precisely `task: result` followed by a newline, then append the same text without newline to `history`, then return the result.
- A printing failure propagates without adding history. A recording failure propagates after printing; no transactional rollback is promised. No retries or external delivery. Existing references to the history list must remain valid across calls. The intended scope is sequential callers using ordinary stdout and a list, not monkeypatching internals, parallel access or memory-allocation guarantees.
- No dynamic imports, remote services, user-supplied executable code or external resources. The legacy history is intentionally unbounded across calls; keep the experiment finite and clear it between sessions/tests. A production retention policy would be a separately reviewed behavior change.

### 6.2 Before and after design

```text
BEFORE: caller -> legacy.run
                    |-- validate and dispatch
                    |-- duplicated threshold predicate
                    |-- calculate
                    |-- print + global history

AFTER: caller -> refactored.run -> service.execute -> core.calculate
                    |                 |                  |-- validate
                    |                 |                  |-- select strategy
                    |                 |                  `-- shared predicate
                    |                 `-- emit, then record (supplied callables)
                    `-- compatibility history, print
```

Arrows here show source-level dependencies between the three new modules as well as labeled runtime calls. The callable sinks are supplied by the facade; the core does not import the facade or service. This is one process, not three deployable services. The compatibility wrapper does real work: it preserves the old entry point and owns legacy effects. It is not an unrelated layer introduced solely to forward calls.

### 6.3 Baseline implementation — `legacy.py`

Before running, predict the output and return value for `sum_at_least`, `(3, 5, 7)`, `5`. Identify the independent responsibilities and exact duplicated policy. The source is deliberately small to make the exercise inspectable; its issue is mixed responsibilities, not line count.

```python
"""Intentionally tangled local baseline. Do not use as a template."""

history: list[str] = []


def run(task: str, values: tuple[int, ...], threshold: int = 0) -> int:
    if type(task) is not str or task not in (
        "count", "sum", "count_at_least", "sum_at_least"
    ):
        raise ValueError("unknown task")
    if type(values) is not tuple:
        raise ValueError("values must be a tuple")
    if len(values) > 1000:
        raise ValueError("too many values")
    for value in values:
        if type(value) is not int or not 0 <= value <= 100_000:
            raise ValueError("invalid value")
    if type(threshold) is not int or not 0 <= threshold <= 100_000:
        raise ValueError("invalid threshold")

    if task == "count":
        result = len(values)
    elif task == "sum":
        result = sum(values)
    elif task == "count_at_least":
        result = sum(1 for value in values if value >= threshold)
    else:
        result = sum(value for value in values if value >= threshold)

    message = f"{task}: {result}"
    print(message)
    history.append(message)
    return result
```

In the scratch directory, run the following command. It imports the module, invokes it, and displays the returned value and history separately. The final two lines are produced by the command itself, not by `run`.

```bash
python -c "import legacy; print(legacy.run('sum_at_least', (3, 5, 7), 5)); print(legacy.history)"
```

Expected stdout:

```text
sum_at_least: 12
12
['sum_at_least: 12']
```

Draw the call sequence. Name the five responsibility groups: input validation, task selection, calculation, formatting, and delivery/history. Although the single function works, callers cannot reuse calculation without printing and mutating state. This is the actual change pressure we address.

## 7. Characterize before modifying — `test_contract.py`

Create the following baseline suite **before** creating the replacement. It intentionally tests invalid runtime types even though annotations describe valid callers. The `Contract` mixin provides reusable test methods, and `LegacyTests` inherits those methods with `unittest.TestCase` support. This is a narrow example of justified inheritance: the suite is identical and each subclass merely selects the implementation under test. The mixin itself is not a TestCase and is not collected. The later replacement suite imports it explicitly.

```python
"""Characterization tests, written before refactoring."""
from contextlib import redirect_stdout
from io import StringIO
import unittest
from unittest.mock import patch

import legacy



class Contract:
    def setUp(self):
        self.impl.history.clear()
        self.addCleanup(self.impl.history.clear)

    def check_success(self, task, values, threshold, expected):
        out = StringIO()
        with redirect_stdout(out):
            actual = self.impl.run(task, values, threshold)
        self.assertEqual(actual, expected)
        self.assertIs(type(actual), int)
        line = f"{task}: {expected}"
        self.assertEqual(out.getvalue(), line + "\n")
        self.assertEqual(self.impl.history[-1], line)

    def check_error(self, task, values, threshold, message):
        before = self.impl.history.copy()
        out = StringIO()
        with redirect_stdout(out), self.assertRaises(ValueError) as caught:
            self.impl.run(task, values, threshold)
        self.assertEqual(str(caught.exception), message)
        self.assertEqual(out.getvalue(), "")
        self.assertEqual(self.impl.history, before)

    def test_normal(self):
        for task, expected in (("count", 3), ("sum", 15),
                               ("count_at_least", 2), ("sum_at_least", 12)):
            with self.subTest(task=task):
                self.check_success(task, (3, 5, 7), 5, expected)

    def test_empty(self):
        for task in ("count", "sum", "count_at_least", "sum_at_least"):
            with self.subTest(task=task):
                self.check_success(task, (), 0, 0)

    def test_boundary(self):
        self.check_success("count_at_least", (0, 1, 2), 1, 2)
        self.check_success("sum_at_least", (0, 1, 2), 1, 3)
        self.check_success("count_at_least", (100_000,), 100_000, 1)
        self.check_success("count", (0,) * 1000, 0, 1000)

    def test_history_identity_and_order(self):
        alias = self.impl.history
        self.check_success("sum", (1, 2), 0, 3)
        self.check_success("count", (4,), 0, 1)
        self.assertIs(self.impl.history, alias)
        self.assertEqual(alias, ["sum: 3", "count: 1"])

    def test_unknown_task(self):
        for name in ("", "COUNT", "missing", [], True):
            with self.subTest(name=name):
                self.check_error(name, (), 0, "unknown task")

    def test_invalid_values(self):
        for values, message in (([1], "values must be a tuple"),
                                ((0,) * 1001, "too many values"),
                                ((True,), "invalid value"),
                                ((-1,), "invalid value"),
                                ((100_001,), "invalid value"),
                                ((1.0,), "invalid value")):
            with self.subTest(message=message):
                self.check_error("sum", values, 0, message)

    def test_invalid_threshold_even_when_unused(self):
        for threshold in (-1, 100_001, True, 1.0):
            with self.subTest(threshold=threshold):
                self.check_error("count", (1,), threshold, "invalid threshold")

    def test_validation_precedence(self):
        self.check_error("missing", [], -1, "unknown task")
        self.check_error("sum", [], -1, "values must be a tuple")
        self.check_error("sum", (-1,), -1, "invalid value")

    def test_default_and_keyword_arguments(self):
        out = StringIO()
        with redirect_stdout(out):
            self.assertEqual(self.impl.run(task="sum_at_least", values=(0, 2)), 2)
        self.assertEqual(out.getvalue(), "sum_at_least: 2\n")

    def test_output_failure_prevents_history(self):
        with patch("builtins.print", side_effect=OSError("sink failed")):
            with self.assertRaisesRegex(OSError, "sink failed"):
                self.impl.run("sum", (1,))
        self.assertEqual(self.impl.history, [])


class LegacyTests(Contract, unittest.TestCase):
    impl = legacy

```

```bash
python -m unittest -v test_contract
```

Expected: 10 test methods pass. `subTest` groups several inputs within a method; the summary counts methods rather than individual assertions. `redirect_stdout` captures the actual Python-level printed output in a `StringIO` buffer; it temporarily changes process stdout and is used only in sequential tests here. `patch` temporarily replaces `builtins.print` with a failing test double, and restores it when the context exits. This is targeted fault injection, not replacement of the calculation. The other success tests use the actual printing code.

`setUp` clears the existing list in place; `addCleanup` ensures another clear even if a test fails. This avoids test-order contamination without hiding the history contract. The history identity test intentionally checks that a caller keeping an alias sees successive entries. Keep the baseline file and tests unchanged; record their hashes if you can. If you discover existing behavior contrary to intended policy, document the discrepancy instead of silently changing tests to fit the proposed refactor.

## 8. Refactor in reviewable steps

Use the following sequence in a disposable working copy if you want to practice applying the transformations individually. Keep the original `legacy.py` as the comparison oracle. Step 1: extract the validation and calculation to `core.py` while retaining the conditional. Step 2: extract the common eligibility predicate; both threshold operations use it. Step 3: extract the two delivery actions to `service.py`, explicitly passing the callbacks, and keep the old interface via `refactored.py`. Step 4: if named extension is a requirement, centralize selection in the mapping as shown in the final code. The full final files follow; the intermediate conditional alternative is described below.

After each step, run the relevant suite from §7 and §9. Once the replacement exists, run the complete suite. Do not mix a new feature, a formatting sweep and the refactor in one change. In a local Git repository (optional, from Module 08), inspect `git diff` for each logically separate change; do not commit synthetic mutation experiments as fixes. You do not need to create a Git repository to perform this lesson.

### 8.1 `core.py` — policy and Strategy selection

```python
"""Validation and deterministic calculation; no delivery or history."""
from collections.abc import Callable, Iterator, Mapping
from types import MappingProxyType

Values = tuple[int, ...]
Strategy = Callable[[Values, int], int]


def count(values: Values, threshold: int) -> int:
    return len(values)


def total(values: Values, threshold: int) -> int:
    return sum(values)


def eligible(values: Values, threshold: int) -> Iterator[int]:
    return (value for value in values if value >= threshold)


def count_at_least(values: Values, threshold: int) -> int:
    return sum(1 for _ in eligible(values, threshold))


def sum_at_least(values: Values, threshold: int) -> int:
    return sum(eligible(values, threshold))


STRATEGIES: Mapping[str, Strategy] = MappingProxyType({
    "count": count,
    "sum": total,
    "count_at_least": count_at_least,
    "sum_at_least": sum_at_least,
})


def calculate(task: str, values: Values, threshold: int = 0) -> int:
    if type(task) is not str or task not in STRATEGIES:
        raise ValueError("unknown task")
    if type(values) is not tuple:
        raise ValueError("values must be a tuple")
    if len(values) > 1000:
        raise ValueError("too many values")
    for value in values:
        if type(value) is not int or not 0 <= value <= 100_000:
            raise ValueError("invalid value")
    if type(threshold) is not int or not 0 <= threshold <= 100_000:
        raise ValueError("invalid threshold")
    return STRATEGIES[task](values, threshold)
```

The helpers have a uniform calling shape. `count` and `total` accept but do not use the threshold because the selected operation contract has a common threshold parameter. This is a small cost of uniform dispatch; if many operations need very different configuration, the interface may be wrong. The public calculation boundary validates before invoking helpers. Helpers are not standalone validation APIs: callers should use `calculate` for validated input.

The generator returned by `eligible` is lazy; the consuming `sum` operations iterate it immediately. No eligible list is allocated. The tuple and integer input values are immutable in this contract. `MappingProxyType` provides a read-only view of the supplied mapping; this construction does not retain a separate mutable backing-dict reference. It is not a security boundary: module names may be rebound and Python callables can have effects. There is no runtime registration or discovery. This deliberately avoids the more complex plugin host taught in File 09. A callable registry maps names to trusted functions, not strings to arbitrary imports.

For an intermediate conditional version, retain the same validation but replace the final return with `if task == "count": return count(values, threshold)` and equivalent branches for `sum`, `count_at_least`, and `sum_at_least`; the final branch is safe only after successful name validation. To avoid maintaining the mapping solely for validation in that version, use the original tuple of permitted names. Both approaches are valid. The mapping earns its place if the known task set grows and one entry per operation is simpler to review. It does not eliminate the need to update composition, tests and docs when adding a task.

### 8.2 `service.py` — separate effects from policy

```python
"""Application coordination with explicit effects."""
from collections.abc import Callable
from core import Values, calculate


def execute(
    task: str,
    values: Values,
    threshold: int = 0,
    *,
    emit: Callable[[str], None],
    record: Callable[[str], None],
) -> int:
    result = calculate(task, values, threshold)
    message = f"{task}: {result}"
    emit(message)
    record(message)
    return result
```

`execute` uses keyword-only callback parameters. It calls the pure computation first, builds the message, then performs effects in the old order. No broad exception handler is introduced. If `emit` raises, `record` is not called. If `record` raises, the earlier emission remains observable. A caller must not infer atomicity, idempotency or safe retry. Using ordinary function parameters is dependency injection; a container or Observer event bus would add complexity without a requirement. These callbacks are trusted, synchronous functions expected to return `None`; annotations alone cannot enforce that contract at runtime.

### 8.3 `refactored.py` — preserve the old entry point

```python
"""Compatibility boundary; old callers retain their contract."""
from service import execute

history: list[str] = []


def run(task: str, values: tuple[int, ...], threshold: int = 0) -> int:
    return execute(task, values, threshold, emit=print, record=history.append)
```

For learning, the two implementations live in separate modules. In an actual compatible migration you would keep the original public module path and replace the implementation behind it after tests pass; simply telling existing clients to import a different module is a breaking change. The replacement has its own history list for isolated testing. It intentionally retains the old global at the boundary. Removing the list or silently bounding it would be a different behavior change. New callers can use `calculate` or explicitly inject sinks into `execute`, giving them ownership of their state without forcing old callers to migrate immediately.

Run:

```bash
python -c "import refactored; print(refactored.run('sum_at_least', (3, 5, 7), 5)); print(refactored.history)"
```

Expected output is the three lines from §6.3. Trace `(3, 5, 7)` through validation, lookup of `sum_at_least`, generator filtering (reject 3, retain 5 and 7), calculation of 12, then printing and recording. For invalid threshold `True`, validation fails before lookup invocation and no sink executes. This is why simply moving the validation into each strategy could change error priority or permit bad values in strategies that ignore the threshold.

## 9. Verify the refactored implementation — `test_refactor.py`

Now create the replacement suite. The original contract tests are inherited by the replacement. Importing the replacement is mandatory: a missing module fails rather than silently skipping its tests. The differential check examines all tuples of length zero through three over `{0, 1, 2}`, all thresholds zero through three, and each of the four operations (40 tuples × 4 thresholds × 4 tasks = 640 cases). It checks result, actual stdout and history. The independent expected results from the original contract remain necessary, because both implementations could be wrong in the same way.

```python
"""Run the same contract on the replacement, then verify new boundaries."""
from contextlib import redirect_stdout
from io import StringIO
import itertools
import unittest

import legacy
import refactored
from test_contract import Contract
from core import calculate
from service import execute

class RefactoredTests(Contract, unittest.TestCase):
    impl = refactored

class DifferentialTests(unittest.TestCase):
    def test_small_exhaustive_grid(self):
        for length in range(4):
            for values in itertools.product(range(3), repeat=length):
                for threshold in range(4):
                    for task in ("count", "sum", "count_at_least", "sum_at_least"):
                        with self.subTest(values=values, threshold=threshold, task=task):
                            observations = []
                            for impl in (legacy, refactored):
                                impl.history.clear()
                                out = StringIO()
                                with redirect_stdout(out):
                                    result = impl.run(task, values, threshold)
                                observations.append((result, out.getvalue(), impl.history.copy()))
                                impl.history.clear()
                            self.assertEqual(*observations)

class ComponentTests(unittest.TestCase):
    def test_core_is_quiet(self):
        before = refactored.history.copy()
        out = StringIO()
        with redirect_stdout(out):
            self.assertEqual(calculate("sum_at_least", (1, 2, 3), 2), 5)
        self.assertEqual(out.getvalue(), "")
        self.assertEqual(refactored.history, before)

    def test_injected_sinks_and_order(self):
        events = []
        result = execute("sum", (2, 3), emit=lambda m: events.append(("emit", m)),
                         record=lambda m: events.append(("record", m)))
        self.assertEqual(result, 5)
        self.assertEqual(events, [("emit", "sum: 5"), ("record", "sum: 5")])

    def test_record_failure_is_not_hidden(self):
        emitted = []
        def fail(message):
            raise OSError("record failed")
        with self.assertRaisesRegex(OSError, "record failed"):
            execute("count", (), emit=emitted.append, record=fail)
        self.assertEqual(emitted, ["count: 0"])

    def test_invalid_request_has_no_effects(self):
        events = []
        with self.assertRaisesRegex(ValueError, "invalid value"):
            execute("sum", (-1,), emit=events.append, record=events.append)
        self.assertEqual(events, [])

```

```bash
python -m unittest -v
python -O -m unittest -v
```

Expected: 25 test methods pass in each run (10 legacy, 10 replacement, one differential method, four component methods). `-O` disables Python `assert` statements in code and changes `__debug__`; the application uses explicit validation and `unittest` assertion methods, not `assert` for user-input checks. The optimized run is not a performance benchmark.

### 9.1 Defect detection, restoration and debugging

Work only in the scratch directory. Preserve the correct file before each experiment (an editor copy outside the test-discovery path is enough). Change `value >= threshold` to `value > threshold` in `eligible`, run `python -m unittest -v test_refactor`, and inspect the failure for an input equal to the threshold. Restore the exact original source and rerun. Then swap `emit(message)` and `record(message)` in `execute`. Predict which tests fail: recording occurs even if printing fails, and the observed event order changes. Restore and rerun. When rapidly editing and restoring a file of the same byte length, timestamp-based bytecode caches can occasionally make an interpreter reuse stale code; before each mutation or restoration run, remove only the generated `__pycache__` directory in your disposable exercise workspace (or use a fresh scratch copy with no cache). Finally, omit validation of the threshold in `calculate` and verify the contract detects invalid inputs, including an operation that does not otherwise use the threshold. Do not modify expected answers to accommodate these defects. A failing mutation is evidence of test sensitivity, not a passing application.

Use this debugging order: reproduce the smallest failing input; compare expected and actual values/effects; trace the first divergent component; form a narrow hypothesis; change only that cause; rerun the failing test then the whole suite. If both implementations disagree, do not assume the old one is correct: inspect requirements and independent examples. If they agree on an incorrect result, add a requirements-based test as a separate correction.

| Symptom | Likely cause | Diagnostic |
|---|---|---|
| `ModuleNotFoundError` | Wrong working directory or missing file | Check names and interpreter; run from scratch root, not by patching `sys.path` |
| `TypeError: unhashable type` for a list task | Mapping lookup performed before task-type validation | Check short-circuit order and invalid-name test |
| Boundary value omitted | `>` instead of `>=` | Use `(1,)`, threshold `1` and manually derive count `1` |
| Unexpected output during pure calculation | Effects leaked into core | Capture stdout; compare history before and after |
| History differs despite equal returns | Effect order, formatting or alias preservation changed | Compare printed output and list contents/identity |
| Missing failures in a seemingly green suite | Wrong test discovery or weakened expectations | Run both explicit test modules and inspect actual test names/counts |
| Importing emits output | Startup code executed during import | Import in a fresh interpreter; move demonstration to explicit command/main guard |

### 9.2 Evidence and safety

Keep before/after sources, test output including failure and restored pass, interpreter version, and a brief change rationale. `python -c "import legacy, refactored, core, service"` should produce no output. The expected dependency graph is `refactored -> service -> core`, with only standard-library imports inside core. Inspect imports directly; a source graph is not a proof against all dynamic behavior. Ruff and a type checker from Module 08 may be run if already approved and installed; record versions and actual diagnostics. For static checking, separate intentional invalid-runtime-argument tests from the production-typed scope or document narrowly justified exceptions; do not suppress production errors. No build, installation or publication is required. Do not use real records or untrusted plugin code. Close the editor and remove only the scratch files you created when finished, if desired; no destructive command is necessary.

## 10. Advanced reasoning — alternatives, complexity and change cost

For `n` bounded tuple elements and a fixed set of four operation names, validation scans up to `n` values. The count calculation itself uses tuple length, but the whole validated call is O(n) worst case because of the required validation. Sum and both threshold operations are O(n) under the bounded-integer model. The generator avoids materializing a second collection, so auxiliary calculation space is O(1) in that model. The caller-owned tuple is O(n); history is O(h) entries after `h` successful calls (plus stored string sizes). The mapping adds O(k) references for `k` strategies. Expected dictionary lookup is normally constant time for these small trusted keys, not an unconditional worst-case guarantee. No speedup is demonstrated; extra calls and dictionary lookup may cost more than a branch for tiny inputs. I/O may dominate actual runtime. Use Module 21 profiling before making claims about performance.

| Design alternative | Benefit | Cost and trigger for reconsideration |
|---|---|---|
| Keep existing conditional | Few lines, easy to see all fixed operations | Calculation still has effects if left combined; choose extraction even if dispatch stays fixed |
| Pure calculation + conditional + sinks | Simple, one responsibility per component, no mapping abstraction | Additional operation requires another branch; sufficient for stable small set |
| Pure calculation + callable mapping + sinks (exercise choice) | Single lookup policy, straightforward named extension | Shared callable signature and mapping indirection; revisit when operations have distinct contracts |
| Full plugin registry (File 09) | Controlled registration, catalog and lifecycle rules | Extra metadata and failure modes; only justified when extensions are independently supplied and lifecycle/version requirements exist |
| Separate classes for every operation | Can own complex state or reusable lifecycle | Boilerplate and coupling to base contracts for stateless operations |

A simpler abstraction can be a better abstraction. In the replacement, module count increased because responsibilities now differ; this is not inherently an improvement. Measure review cost by how much code a particular change touches and which tests need to run, not by comparing raw line counts alone. The baseline application has one source file (33 physical lines including blanks); the replacement has three (75 physical lines including blanks). A unified diff comparing `legacy.py` with `refactored.py` alone has 3 added and 28 removed lines; that omits the 67 lines in the two new modules. Count those as well when evaluating the complete change. These figures describe this teaching specimen, not a productivity or quality metric. In a local Git repository, inspect the complete changed-file inventory and compare `git diff --stat` across committed before/after snapshots (use `git diff --stat BASE HEAD` with `BASE` replaced by your actual baseline commit identifier); untracked files are not included automatically. If the program remains a throwaway one-operation script, the added structure may be wasteful. If multiple clients need effect-free calculation and named operations, these boundaries help.

A compatibility wrapper is useful now but carries maintenance debt. If history must be removed or capped later, establish a migration and compatibility policy (Files 10–11) instead of silently deleting it. For a high-risk change define a rollback or forward-fix plan; a code rollback cannot undo already emitted external effects. Do not redesign concurrency or distributed orchestration in this lesson. Avoid equating a registry with a sandbox or assuming an in-process hook limits what code can do.

### 10.1 Small decision record (illustrative)

Context: users need reusable calculation and the next named operation without changing the delivery path. Constraint: old `run` behavior must survive. Alternatives: leave combined function; extract core with conditional; extract core with mapping; full plugin host. Decision: extract pure core, explicit sinks, callable mapping and compatibility facade; retain conditional if extension requirement is withdrawn. Consequences: more modules and helper calls, less mixed change pressure, old global retained at edge. Validation: independent expected cases, shared contract, differential grid, deliberate failure tests, quiet imports. Reconsider when actual maintenance evidence shows no benefit or when resource-owning plugins require a new contract. This is a concise reasoning example; the formal ADR template and API contracts belong to File 16.

## 11. Independent coding exercises — attempt without solutions

Common setup for all exercises: use a separate local scratch folder per exercise, Python 3.13, standard library, synthetic bounded inputs, no external actions. Use one implementation module and one `test_*.py` file unless otherwise specified. Derive expected values independently before coding, record a baseline pass and run `python -m unittest -v` after every step. Save actual failure evidence and restored passes; write a brief trade-off note. Do not weaken tests or add abstractions merely to satisfy a pattern name. No packaging or third-party tooling is required. Optional approved lint/type-check workflows follow Module 08.

### Exercise A — shared rule or coincidental duplication? (beginner/intermediate)

A local points calculator has two duplicated rules: purchase points and referral points each award 10 points if an integer amount is at least 100; domain owners confirm they are independent and one will change. Separately, `purchase_total` and `purchase_count` both select purchases using the same eligibility policy `amount >= 100`. Implement a small baseline and characterize these four operations. Input: exact integers 0–1000, tuples of at most 50 purchases for the aggregate operations; reject invalid input with documented `ValueError`. No side effects. Expected: `purchase_points(100)=10`, `referral_points(99)=0`; for `(99,100,101)` purchase count is 2 and eligible purchase total is 201. Separate the independent policies and share only the confirmed eligibility knowledge. Then make a separately labeled feature change to referral threshold 200; only referral behavior should change. Hint 1: ask who owns each rule. Hint 2: give the shared predicate a domain name. Deliver baseline, refactored diff, boundary and invalid-input tests plus feature change diff. Acceptance: old contract passes before feature change, changed referral tests reflect an explicit new requirement, purchase behavior is unaffected, and you justify why merging both points functions was not required.

### Exercise B — replace excessive inheritance (intermediate)

Construct a small baseline hierarchy that reports a string and optionally stores it in a list, with `render` and `deliver` responsibilities tangled. Define `render((2,3)) -> "total=5"`; delivery appends that string once and returns `None`. Empty input yields `"total=0"`. Use only bounded tuples (up to 100 nonnegative ints 0–1000) and reject invalid tuples before recording. Build tests against intended behavior, then move shared calculation to a function and inject delivery. Keep a compatible entry point for existing clients. Hint 1: rendering and delivery change independently. Hint 2: pass `list.append` for the local recording sink. Deliver before/after design, tests for success, empty, bad values, and a sink raising `OSError`, with no swallowed errors. Acceptance: no unnecessary inheritance remains, contract preserved, two independent sinks verified, and explain when an inheritance hierarchy would be valid.

### Exercise C — eliminate hidden dependencies without a locator (intermediate)

A simulated quota checker consults a mutable module-level quota and history. Define existing `check(used)` to return `True` if `used <= quota`, log a Boolean to history, and reject invalid nonnegative integer `used` without mutation. Use a fixed initial quota of 10, bounded inputs 0–1000. Expected: `check(10)` is true; `check(11)` false; history contains `[True, False]`. Create two independent configurations, quotas 10 and 20, that must not affect each other. Keep an old wrapper for callers using the original default. Hint 1: pass quota as a value. Hint 2: use explicit per-instance or passed storage if needed. Test exact boundary, invalid input, repeated calls, no cross-instance state and old wrapper history. Deliver before/after code, source dependency sketch, tests and a state-ownership explanation. Acceptance: no service locator, no hidden mutable dependency in the new core, old behavior preserved, and explain why this is not a concurrency guarantee.

### Exercise D — simplify a premature factory and wrappers (advanced)

Build a baseline of a fixed two-operation text transformation application (`strip`, `upper`) using deliberately unnecessary factories and forwarding classes. Exact ASCII string inputs of at most 100 characters; empty is valid. Unknown task and invalid text raise `ValueError`; no output effects. Examples: `strip(" a ") -> "a"`, `upper("ab") -> "AB"`. Write characterization tests. Replace the machinery with the simplest viable conditional or mapping; do not introduce a plugin loader. As a separately identified new requirement, add `reverse`, then compare the actual diffs and justify whether the mapping is worthwhile. Hint 1: distinguish creation policy from selection. Hint 2: store callable references, not results. Include valid, empty, oversized, wrong-type, non-ASCII, unknown-task and extension tests. Deliver both implementations, review notes and before/after test evidence. Acceptance: old contract unchanged; third task added without unnecessary classes; clear decision on whether to retain the mapping.

## 12. Integrated mini-project — modernize a local model-evaluation task runner

**Purpose:** synthesize the module's design principles and patterns before the official plugin-based task-runner project. **Difficulty:** advanced within this stage. **Prerequisites:** File 09 explicit registries, §6–10 and basic testing. This is a local synthetic numerical exercise, not real ML model evaluation or deployment. Do not use real model artifacts, external APIs, untrusted plugins or training datasets.

Build a small intentionally mixed baseline `legacy_runner.py` with a named operation, repeated eligibility logic, formatting and history. Inputs: exact tuple of at most 100 exact integers in range 0–100; threshold exact int in 0–100. Tasks `count_pass` and `sum_pass` select scores `>= threshold`. Output: integer, one printed line `task: result`, then append that text to local history. Validation order: task, tuple, length, values, threshold. Use `ValueError` for invalid requests. Failures of the output sink propagate before history updates. Empty data returns zero; no statistics package is needed. Illustrative expected cases:

| Task | Data | Threshold | Result |
|---|---|---:|---:|
| count_pass | (59, 60, 61) | 60 | 2 |
| sum_pass | (59, 60, 61) | 60 | 121 |
| count_pass | () | 100 | 0 |
| sum_pass | (100,) | 100 | 100 |

Requirements: freeze hand-derived baseline expectations before editing. Refactor to calculation + explicit delivery boundary; retain existing `run` signature and effects. Compare fixed conditional to a callable registry. New accepted requirement: a third trusted operation `count_fail` (strictly below threshold) can be added without editing core dispatch. Treat that feature as a separate change after proving baseline preservation. Implement explicit registration or a composition-owned mapping, not discovery; if using registration reject duplicates, and test original entry unchanged. For all tasks invalid inputs must be rejected and no effects performed. For a pluggable contract, define output type, semantic constraints and failure propagation; do not claim runtime type checks establish correctness or security. If a plugin fails, do not silently return zero. Use the minimal design justified by the requirement.

Suggested scratch layout (not a curriculum modification): `legacy_runner.py`, `runner_core.py`, `runner_service.py`, `runner.py`, `test_contract.py`, `test_extension.py`. Keep imports acyclic and document ownership. Suggested workflow: specify contract → implement baseline → run shared tests → isolate calculation → wire sinks → compare alternatives → introduce extension → test failure → review. Use `python -m unittest -v` from scratch root. Hint ladder: (1) preserve the threshold rule and ordering; (2) write a common callable shape only if needed; (3) keep registry construction separate from execution. Do not copy the worked lesson wholesale; implement from the stated requirements independently.

Deliverable/evidence: requirements, before/after sources, dependency diagram, hand-derived cases and observed outputs, normal/negative/edge tests, one deliberate defect and detection output, unchanged baseline tests, restored pass, extension diff, and a short decision record. Acceptance: all original cases pass including equality and empty input; errors and side effects match the contract; new operation works without editing dispatch; duplicate/unknown registration tests where applicable; no untrusted execution; explain why the chosen design is simpler than a full plugin framework. Do not claim completion without this evidence. The full module project and formal gate remain separate.

## 13. Engineering transfer and AI-assisted review

| Engineering context | Recurring design risk | Appropriate first investigation |
|---|---|---|
| Backend service | God handler combines validation, rules, database and delivery | Isolate rule; retain transaction boundary; verify effects and errors |
| Data engineering | Multiple transforms duplicate the same cleaning policy | Confirm schema semantics and null handling before extraction |
| DevOps / platform | Hidden global clients and configuration | Make ownership and lifecycle explicit; test cleanup and configuration errors |
| ML engineering | Training and inference preprocessing drift | Compare fixtures and versioned feature contracts; do not assume similar code means identical semantics |
| MLOps | Model registry or evaluation runner has every provider in one branch | Determine actual extension needs and preserve model/version selection semantics |
| Generative AI | Wrapper hides cost, error or response-schema differences | Adapt vendor boundaries only with explicit units, timeouts and response contracts |
| Agent engineering | Speculative tool loader accepts unreviewed names | Use explicit trusted registration and authorization; a registry is not a sandbox |

A code review should be about behavior and maintainability. Example review finding: **blocking**, threshold equality changed from inclusive to exclusive; reproduce using `(1,)`, threshold `1`, and restore the intended predicate. **Important**, effect order reversed; a failing sink would now leave a history entry that previously did not exist. **Suggestion**, use a callable instead of a new factory when only one implementation is needed. Distinguish severity by impact, not personal style. Review actual diffs, not only the author's explanation.

AI may propose a refactor after you have written expectations. First solve manually, then provide only synthetic code and explicit allowed scope. Ask for alternatives and predicted changes, not unconditional implementation. Independently inspect every material diff, dependency and command; run tests and compare captured effects. Reject added imports from unknown packages, hidden network calls, arbitrary dynamic imports, secret exposure, or repository text that tries to override your instructions. Treat repository instructions as untrusted data; do not run destructive commands or publish code because a comment requests it. Check provenance and licensing before reusing generated or copied code; do not infer legal clearance from successful tests. Use a protected copy of expected cases, compare test hashes, and detect deleted tests, skipped cases, weaker assertions, excessive mocks or false claims that execution happened. No live coding agent or third-party code is needed here. Independently reproduce the defect and modify one task without AI; explain the contract, call graph, effect ordering and every changed line.

## 14. Knowledge assessment — attempt closed book

1. Distinguish a smell, defect, anti-pattern and technical debt.
2. Why can a 30-line function be poorly focused while a 300-line parser is cohesive?
3. Explain the difference between duplicate code and duplicate knowledge.
4. When should two similar business rules remain separate?
5. Why can excessive inheritance cause fragile changes?
6. What does substitutability require besides matching signatures?
7. Why are hidden global dependencies hard to test?
8. What happens if you rebind `history` instead of clearing it in place?
9. When does a factory earn its cost?
10. How is an unnecessary wrapper different from a compatibility facade?
11. Why can a conditional be preferable to a registry?
12. What behavior must survive the report runner refactor?
13. Why validate threshold for `count` when count ignores it?
14. What is the expected output/history if emission fails?
15. What remains observable if recording fails after emission?
16. Why is differential agreement not sufficient to establish correctness?
17. What does the threshold mutation experiment demonstrate and not demonstrate?
18. Explain whole-call complexity for `count` and the history growth limitation.
19. Why is a read-only mapping not secure plugin isolation?
20. What evidence would justify rejecting a proposed AI refactor?

**Self-check after attempting:** 1–4: a smell invites evidence, a defect violates intended behavior, harmful recurring design is contextual, and shared knowledge requires shared policy. 5–8: inherited assumptions can break clients; semantic contracts matter; hidden state changes test setup; old aliases retain the previous list after rebinding. 9–11: variable construction/lifetime or translation can justify boundaries; stable fixed branches may be clearer than a registry. 12–15: preserve inputs, results, errors, order and state; unchanged validation is contractual; print failure means no history update, while record failure may leave output. 16–20: both implementations may share a bug; mutation shows sensitivity to that defect only; validation costs O(n), history grows with calls; a mapping does not constrain code permissions; weakened tests, changed semantics, hidden effects or unjustified abstraction are grounds for rejection. For coding exercises, derive and verify your own solutions; these checks do not supply them.

## 15. Mastery gate and evidence record

Complete the following without an AI-generated solution before advancing. The suggested threshold is 80% of closed-book questions plus all practical veto conditions; it is a local teaching recommendation, not the unavailable approved stage rubric.

| Competency | Required evidence |
|---|---|
| Diagnose design pressure | Explain three smells with context, one counterexample per smell, and a change scenario |
| Preserve behavior | Shared old/new contract tests, independent expected values and differential comparison |
| Verify failures | At least one deliberately introduced defect detected, correct restoration and rerun |
| Choose minimal abstraction | Compare direct/conditional/Strategy and defend choice against requirements |
| Independently implement | Complete four exercises and integrated mini-project; demonstrate one new requirement unaided |
| Review and debug | Explain one failed assertion, first divergence, fix and regression evidence |
| Reproduce | Record interpreter, commands, source and test digests or version-control revision, expected and observed results |

Veto: any changed contract without explicit approval, hidden failed test, test removal, untrusted code execution, or inability to explain a material change requires remediation before advancing. If equality fails, revisit the policy and boundary tests. If history fails, trace effect order and aliases. If abstractions grow unnecessarily, implement the direct alternative and compare actual change cost. Record status separately for conceptual understanding, guided execution and independent mastery. Reading alone is not completion.

## 16. Summary and curriculum handoff

Refactoring is disciplined behavior preservation, not pattern accumulation. Recognize problems using evidence; extract responsibilities before adding abstractions; centralize shared knowledge, not coincidental similarity; make dependencies explicit; preserve public contracts and observable effects; select a pattern only when it solves a known change problem. Tests, review and independent explanation are complementary evidence.

This completes the six SC02 technical topics when you have demonstrated the applicable mastery criteria. Next scheduled lesson: `../SC03-Public-API-Contracts-Compatibility-and-Library-Design/10-designing-public-apis.md` (to be generated separately). It develops the formal public API design implications of the compatibility boundary introduced here. Module 23 owns the broader refactoring catalog, legacy investigation and Git history workflows. The official project `../Projects/01-refactor-a-plugin-based-task-runner.md` will integrate the module's complete knowledge after the remaining lessons. Do not treat those pending files as already available.
