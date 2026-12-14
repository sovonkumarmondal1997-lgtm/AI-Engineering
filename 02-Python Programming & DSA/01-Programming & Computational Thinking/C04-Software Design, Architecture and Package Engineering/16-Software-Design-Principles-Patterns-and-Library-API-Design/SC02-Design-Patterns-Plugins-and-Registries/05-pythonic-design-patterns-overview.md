# 05 — Pythonic Design Patterns Overview

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C04-Software Design, Architecture and Package Engineering/`  
**Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
**Subcategory:** `SC02-Design-Patterns-Plugins-and-Registries/`  
**Lesson:** 16.05 | Module schedule: 06/23 | Category schedule: 25/77  
**Teaching baseline:** Python 3.13; standard library only.  
**Level:** Foundation → intermediate → advanced engineering judgment.

## 1. Purpose, prerequisites and learning progression

You have learned to separate responsibilities, keep domain rules independent of I/O, establish dependency boundaries and supply collaborators explicitly. Now you will learn to recognize recurring software design problems and choose an appropriate solution without unnecessarily increasing the number of classes, interfaces or layers.

This lesson opens SC02. It introduces the language of design patterns and Python's alternatives to elaborate object-oriented structures. You will build the simplest working discount calculator, respond to a real change in requirements, and compare a conditional solution, a function-based Strategy and a callable-object implementation. You will also recognize the three major pattern families. Later lessons own the detailed implementations of factories, builders, structural wrappers, behavioural patterns and plugin registries. This lesson prepares you for the module task-runner project, not for designing a distributed workflow platform.

### 1.1 Learning objectives

By the end, you should be able to:

- Explain a pattern's context, problem, intent, forces, structure, participants and consequences.
- Distinguish a pattern from an algorithm, idiom, principle, framework and architectural style.
- Classify creational, structural and behavioural patterns by the problem they solve.
- Explain why first-class functions, callable objects, composition, duck typing and structural protocols can simplify a design.
- Preserve the same behavioural contract across a direct implementation and interchangeable implementations.
- Choose a plain conditional, function parameter or object based on actual change pressure; justify not choosing a pattern.
- Verify normal, boundary, invalid and failing cases, identify a misleading refactor and compare maintenance costs.
- Transfer the reasoning to configurable preprocessing and model/tool abstractions.

### 1.2 Prerequisites and diagnostic

| Required knowledge | Diagnostic task | Revise if necessary |
|---|---|---|
| C01 Module 04: functions and first-class callables | Pass `len` as an argument and invoke it inside a function | 04.08, 04.13–15 |
| C03 Module 10: classes, composition, polymorphism | Explain how an instance holds a collaborator and calls its method | 10.05–06 |
| C03 Module 11: interface contracts | Explain why a class can satisfy a protocol without inheriting from it | 11.06–07, 11.09 |
| C03 Module 13: callable object awareness | Explain the difference between `obj` and `obj()` when `obj` is callable | 13.07 (targeted revision; no advanced data-model knowledge needed) |
| C04 Module 08; C05 Module 09 | Import a local module and run a unit test | Environment, testing and debugging fundamentals |
| Module 16 SC01, including 16.15 | Draw a service depending on an injected callable; distinguish source dependencies from calls | 16.01–04, 16.15 |

Before continuing, answer without looking up: Does an annotation automatically reject wrong values? Does changing output formatting require changing a pure calculation? Is an ordinary function argument enough for DI? Answers after attempting: no, not in general; no, with separated responsibilities; yes, when it supplies the required collaborator. If you cannot explain them, revisit SC01.

### 1.3 Study and setup

Use a new local scratch folder outside the curriculum tree, with a known Python 3.13 interpreter from Module 08. Run `python --version` and `python -c "import sys; print(sys.executable)"`. On Windows use the intended environment's Python executable in place of `python` if necessary. All commands in this lesson run from the scratch directory. No installation, internet, real customer data, dynamic package loading or credentials are required. A virtual environment isolates dependencies, not malicious code. Review any supplied code before running it. Approximate study time: 3–5 hours plus independent activities; not a mastery threshold.

For each example: predict → execute → trace → test a failure → change one requirement → defend the simplest design. Save the original tests and expected results before editing implementations. Keep the exercises separate from the original curriculum files.

## 2. What is a software design pattern?

### 2.1 Start with the problem, not the pattern

Imagine a small program calculating the payable price of an order. It currently offers one standard discount. The program is correct and simple. A team asks for a member discount too. A conditional is probably sufficient. Later, two other applications need to supply their own pricing rules without editing the calculator. Now a changing behaviour needs a stable boundary. You could pass a function that computes a discount, instead of changing every checkout implementation.

The important change was not that the code became long; it was that **a previously fixed decision became independently variable**. A pattern provides a vocabulary for such a recurring design problem, and a reusable arrangement of responsibilities to solve it. It is not a complete ready-made implementation, not a language construct and not a requirement to use inheritance. Two implementations can express the same pattern while looking very different.

Consider a kitchen: a single cook can read a recipe directly. When several recipes must be chosen by the diner, the cooking workflow can accept a recipe. You need a clear recipe contract, not necessarily a hierarchy of recipe factories, a registry and an event bus. The analogy stops at the boundary: software also needs precise input/output and failure semantics.

### 2.2 Terminology and reading a pattern description

| Term | Meaning | Pricing example |
|---|---|---|
| Context | Conditions under which the problem occurs | Several clients share one checkout calculation |
| Problem | Recurring design difficulty | Different discount rules change independently |
| Intent | The design goal | Allow selecting a rule without rewriting the calculation |
| Forces | Competing constraints and change drivers | Simplicity, extensibility, correctness, support cost |
| Structure | Arrangement of collaborating components | Checkout invokes a supplied rule |
| Participant | A role in the arrangement, not necessarily a class | Caller, checkout, discount rule |
| Collaboration | How participants exchange data and invoke behaviour | Caller supplies a callable; checkout calls it with subtotal |
| Contract | Required behaviour, including valid inputs and errors | Discount in integer cents, between zero and subtotal |
| Consequences | Benefits, costs and new risks | Extension easier; contract and validation become important |
| Alternative | A different design meeting the requirement | Conditional, simple parameter, callable object |

To identify a pattern in unfamiliar code, first read the actual call sites, then determine which component owns the decisions. A name ending in `Factory`, `Strategy` or `Manager` is not evidence that the class serves the corresponding intent. A one-line function may play an important pattern role; a dozen classes may solve no recurring problem at all.

### 2.3 Pattern versus adjacent concepts

| Concept | What it solves | Example |
|---|---|---|
| Algorithm | Steps to compute a result | Binary search or calculating a percentage |
| Data structure | How data is organized | Dictionary of names and callables |
| Language idiom | A conventional way of expressing code in a language | `with` for resource cleanup |
| Design principle | A heuristic for evaluating design | Prefer cohesive responsibilities |
| Design pattern | Reusable collaboration to address recurring design pressure | Select an interchangeable computation |
| Architectural style | Organization of larger components and constraints | Layered application |
| Framework | Executable infrastructure with its own conventions | A web framework invoking application handlers |

These categories can overlap in usage. A dictionary is not automatically a registry pattern; it becomes part of a registry when it plays the role of managing named implementations. An algorithm is not the Strategy pattern; Strategy is the way different algorithms can be supplied or selected. A framework may implement patterns but is not necessary to use one. SOLID, DRY, KISS and YAGNI help evaluate the trade-offs rather than establish mandatory class diagrams.

## 3. Three pattern families: classify by intent

The common creational/structural/behavioural taxonomy comes from object-oriented design-pattern literature. It is useful for reasoning, not exhaustive or mutually exclusive for all real systems. One component can participate in several patterns.

```text
Where is the difficulty?
    |
    +-- choosing or constructing a collaborator? --> creational
    +-- connecting or presenting collaborators?  --> structural
    +-- selecting or coordinating behaviour?     --> behavioural
    +-- none of these is a real problem?         --> ordinary code
```

| Family | Main question | Representative patterns | Costs to watch |
|---|---|---|---|
| Creational | Who creates an object, and with what configuration? | Factory Method, Builder, Singleton | Hidden creation, invalid configuration, lifetime complexity |
| Structural | How are objects or interfaces connected? | Adapter, Facade, Proxy | Translation bugs, hidden work, unnecessary wrapping |
| Behavioural | How is work selected, distributed or coordinated? | Strategy, Observer, Command | Unclear ordering, exception propagation, mutable shared state |

### 3.1 Creational awareness

Suppose a feature job needs either a memory reader or a file reader. Scattering object construction and configuration validation across the job makes each client repeat the selection. A small creation function can centralize the choice. A **factory function** is an ordinary callable that creates or returns an appropriate object; it is not automatically the formal Factory Method pattern, which provides an overridable creation operation in an object-oriented design. A **Builder** becomes useful when construction requires several meaningful steps or coordinated options. A simple constructor or dataclass is often enough. **Singleton** addresses access to a single instance within a defined scope; shared process state is not a distributed singleton and often hides ownership. Explicitly share an instance if needed. Lesson 16.06 owns their complete designs and lifecycle considerations.

### 3.2 Structural awareness

An existing reader exposes `read_rows()` but a report expects `load()`. An Adapter can translate the interface. A Facade gives a simpler entry point to a complex subsystem. A Proxy mediates access while presenting the expected interface, for example adding instrumentation or caching. These solve different problems: interface mismatch, usability and controlled access respectively. A wrapper that just forwards calls without a reason adds indirection. A proxy does not itself provide a security boundary. Lesson 16.07 develops contracts and tests for these patterns.

### 3.3 Behavioural awareness

Strategy supplies interchangeable algorithms under a shared contract. Observer informs interested subscribers about an event and requires a policy for ordering, lifetime and failures. Command represents a request as a value or callable that can be invoked; it does not by itself provide durable execution or safe retries. Lesson 16.08 develops these patterns. Here we use Strategy to compare Pythonic and conventional object-oriented forms. A later registry lesson owns dynamic extension selection and explicit registration; do not load arbitrary code to make this demonstration look extensible.

### 3.4 A small executable comparison

Save as `families.py`. The examples are deliberately tiny and use trusted synthetic values; they illustrate the kinds of variation rather than claiming complete formal pattern implementations.

```python
# families.py
from collections.abc import Callable


class MemoryReader:
    def read_rows(self) -> tuple[int, ...]:
        return (2, 3)


# Creation choice: plain factory function, not a GoF Factory Method.
def make_reader(name: str) -> MemoryReader:
    if name != "memory":
        raise ValueError("unsupported reader")
    return MemoryReader()


# Interface translation: a small adapter.
class ReaderAdapter:
    def __init__(self, reader: MemoryReader) -> None:
        self._reader = reader

    def load(self) -> tuple[int, ...]:
        return self._reader.read_rows()


# Behaviour variation: a callable acts as a strategy.
def summarize(values: tuple[int, ...], operation: Callable[[tuple[int, ...]], int]) -> int:
    return operation(values)


def main() -> None:
    reader = make_reader("memory")
    data = ReaderAdapter(reader).load()
    print(summarize(data, sum))
    print(summarize(data, max))
    try:
        make_reader("unknown")
    except ValueError as exc:
        print(exc)


if __name__ == "__main__":
    main()
```

Run `python families.py`. Expected stdout:

```text
5
3
unsupported reader
```

Trace: the factory selects creation; the adapter holds the created reader and translates the method name; `summarize` invokes the supplied function on the returned tuple. The client assembles the three operations. `max` would fail for an empty tuple; this example's fixture is nonempty. Do not infer that `max` and `sum` are substitutable for every possible input or that the adapter is required when you control both interfaces. With one reader, direct construction is simpler. Revisit this exact point when studying full patterns.

## 4. Why Python often needs less pattern machinery

Python supports higher-order functions, mutable and immutable objects, runtime attribute lookup, composition, and optional static typing. A pattern role can therefore be represented by a function, callable instance or object with suitable methods. This is a language capability, not evidence that dynamic code is always preferable.

### 4.1 First-class functions and higher-order functions

A function definition creates a function object and binds a name to it. Passing the name as an argument passes a reference to that object; the body is not executed until the callable is invoked. A function that receives or returns another function is called higher-order. Compare `rule` (the object) with `rule(1000)` (the computed value). Calling too early defeats behaviour selection. Functions are often the smallest useful abstraction for stateless computations.

### 4.2 Callable objects, closures and composition

A class defining `__call__` for its instances lets a configured object be invoked as `rule(amount)`. It can keep explicit configuration, expose meaningful methods and validate state at construction. A closure can also capture configuration. Both may capture mutable state; neither is automatically pure, safe or thread-safe. Composition means a consumer uses another object rather than inheriting its implementation. Composition is frequently more direct than subclassing merely to reuse a few lines of code, although legitimate subtype relationships still exist.

### 4.3 Duck typing and protocols

With duck typing, a consumer uses supported behaviour instead of requiring one exact class. If `rule` is called with an integer, a suitable function or callable object may work. A structural `Protocol` describes the shape expected by a type checker without requiring explicit inheritance. A protocol is a contract vocabulary, not automatic runtime validation. `callable(x)` only checks whether the object appears callable; a call can still fail or produce an unacceptable result. Runtime-checkable protocols, when used, are not a substitute for semantic checks or sandboxing. Avoid catching every `TypeError` as proof that a collaborator has the wrong signature: its own code may have a genuine defect.

### 4.4 Dynamic capabilities without hidden magic

A mapping can associate names with trusted callables, a closure can capture an input, a class can configure behaviour, and attributes are resolved at runtime. Those features make extension easy, but they also move some mistakes to runtime unless checked. Avoid dynamic `eval`, arbitrary imports from untrusted strings, monkey-patching production collaborators, implicit global registration and excessive introspection. Explicit selection, contracts, tests and clear error propagation are more maintainable for the small systems in this module.

Save as `callables_demo.py`.

```python
# callables_demo.py
from typing import Protocol


class Rule(Protocol):
    def __call__(self, amount: int, /) -> int: ...


def ten_percent(amount: int) -> int:
    return amount // 10


def make_rate(percent: int) -> Rule:
    if type(percent) is not int or not 0 <= percent <= 100:
        raise ValueError("percent must be an integer from 0 to 100")

    def discount(amount: int) -> int:
        return amount * percent // 100

    return discount


class FixedAmount:
    def __init__(self, cents: int) -> None:
        if type(cents) is not int or cents < 0:
            raise ValueError("cents must be a nonnegative integer")
        self._cents = cents

    def __call__(self, amount: int, /) -> int:
        return min(self._cents, amount)


def apply(amount: int, rule: Rule) -> int:
    # This tiny demonstration assumes a validated, nonnegative amount.
    return rule(amount)


def main() -> None:
    rules: dict[str, Rule] = {
        "ten": ten_percent,
        "fifteen": make_rate(15),
        "fixed": FixedAmount(300),
    }
    for name, rule in rules.items():
        print(name, apply(1000, rule))
    print(callable(rules["fixed"]))


if __name__ == "__main__":
    main()
```

Expected output from `python callables_demo.py`:

```text
ten 100
fifteen 150
fixed 300
True
```

`Rule` expresses a positional-only integer argument and integer result. The slash means the caller can rely on positional invocation without requiring a matching parameter name. A closure created by `make_rate(15)` remembers the validated value 15. `FixedAmount(300)` creates a callable instance with configuration. The dictionary is an explicit, local selection table, not a plugin manager. The example assumes a valid amount; the guided application below establishes a stricter contract. The type annotation does not stop an incorrect callable from returning a string at runtime.

## 5. Guided case: recognize change pressure before introducing Strategy

### 5.1 Problem and contract

Create a reusable pricing calculation for a fictional store. Use integer cents, not floating-point currency, to make the rounding rule explicit. This is a learning example, not a production financial system. The subtotal is an exact built-in `int` between 0 and 1,000,000 cents inclusive; booleans are deliberately rejected. The calculation computes a discount in cents and subtracts it. Percentage discounts use floor division to round down the discount to the nearest cent. Tax, shipping, multi-currency, discount stacking, rounding law, remote promotion services and concurrency are out of scope.

Requirements arrive in order:

- R1: standard discount of 10%; only one policy exists.
- R2: member discount of 20%; the caller selects standard or member.
- R3: a separate application supplies a trusted promotion policy without modifying checkout. A configured threshold rule discounts 25% when subtotal reaches 2,000 cents, otherwise 0. It is an additional policy, not a replacement for R1 or R2.

All implementations that claim the same checkout behaviour must preserve the contract for equivalent inputs. The direct R1 version supports only standard; R2 and R3 support two or more rules. Adding R3 is a feature change. Refactoring the R2 calculations to accept an equivalent callable is a separate behaviour-preserving change for the previously supported cases.

| Input cents | Policy | Discount cents | Payable cents |
|---:|---|---:|---:|
| 1000 | standard | 100 | 900 |
| 1000 | member | 200 | 800 |
| 999 | standard | 99 | 900 |
| 1999 | threshold 2000 | 0 | 1999 |
| 2000 | threshold 2000 | 500 | 1500 |
| 0 | any valid policy in this lesson | 0 | 0 |
| -1 / True / 1000001 | any | rejected | ValueError |

For injected policies the consumer checks that the returned amount is an exact built-in integer within `[0, subtotal]`; invalid results produce `ValueError`. Exceptions raised by a policy propagate unchanged. No automatic retries or fallbacks. A policy is called once for each valid checkout and not called if the subtotal is invalid. The contract does not ensure arbitrary callables are pure or trusted; only trusted local implementations are admitted in the lesson.

### 5.2 Alternatives and structure

```text
R1: caller --> standard_total --> validation + arithmetic
R2: caller --> conditional_total --> selects one fixed rule
R3: caller --> payable(subtotal, rule) --> validates subtotal
                                      --> invokes supplied rule
                                      --> checks result, subtracts

Conventional OO form: caller --> Checkout instance --> DiscountPolicy.discount()
Pythonic form:        caller --> payable function --> Rule(subtotal)
```

Arrows here denote calls/uses, not import edges. The participants in R3 are the selecting caller, the context (checkout), the rule contract and concrete policies. For R2 a two-case conditional is readable. R3's extension requirement justifies moving selection to the caller, keeping result validation in the consumer. An interface alone cannot guarantee semantic interchangeability.

### 5.3 Scratch project layout

```text
pattern-study/          # disposable working directory
    pricing.py          # calculations and example policy implementations
    demo.py             # composition and output
    tests/
        test_pricing.py # contract and regression tests
```

Create these exact files using your editor, in addition to the earlier standalone examples. These are exercise artifacts only, not new files in the curriculum repository. No `__init__.py` or packaging setup is required for this flat local exercise. Use Module 08 for installable packages later.

## 6. Implementation — direct, conditional and interchangeable policies

### 6.1 Complete calculation module

```python
# pricing.py
from dataclasses import dataclass
from typing import Protocol

MAX_SUBTOTAL = 1_000_000


def validate_subtotal(subtotal: int) -> None:
    if type(subtotal) is not int or not 0 <= subtotal <= MAX_SUBTOTAL:
        raise ValueError("subtotal must be an integer from 0 to 1000000")


def standard_total(subtotal: int) -> int:
    """R1: fixed standard discount."""
    validate_subtotal(subtotal)
    return subtotal - subtotal * 10 // 100


def conditional_total(subtotal: int, customer: str) -> int:
    """R2: two known policies; explicit closed selection."""
    validate_subtotal(subtotal)
    if customer == "standard":
        percent = 10
    elif customer == "member":
        percent = 20
    else:
        raise ValueError("unknown customer policy")
    return subtotal - subtotal * percent // 100


class Rule(Protocol):
    def __call__(self, subtotal: int, /) -> int: ...


def standard_discount(subtotal: int) -> int:
    return subtotal * 10 // 100


def member_discount(subtotal: int) -> int:
    return subtotal * 20 // 100


def payable(subtotal: int, rule: Rule) -> int:
    """R3: use an explicit trusted policy; propagate policy exceptions."""
    validate_subtotal(subtotal)
    discount = rule(subtotal)
    if type(discount) is not int or not 0 <= discount <= subtotal:
        raise ValueError("invalid discount returned by policy")
    return subtotal - discount


@dataclass(frozen=True)
class ThresholdDiscount:
    threshold: int
    percent: int

    def __post_init__(self) -> None:
        validate_subtotal(self.threshold)
        if type(self.percent) is not int or not 0 <= self.percent <= 100:
            raise ValueError("percent must be an integer from 0 to 100")

    def __call__(self, subtotal: int, /) -> int:
        # The consumer supplies a validated subtotal.
        if subtotal < self.threshold:
            return 0
        return subtotal * self.percent // 100


# Object-oriented comparison: a named method and a context object.
class DiscountPolicy(Protocol):
    def discount(self, subtotal: int, /) -> int: ...


class StandardPolicy:
    def discount(self, subtotal: int, /) -> int:
        return standard_discount(subtotal)


class MemberPolicy:
    def discount(self, subtotal: int, /) -> int:
        return member_discount(subtotal)


class Checkout:
    def __init__(self, policy: DiscountPolicy) -> None:
        self._policy = policy

    def total(self, subtotal: int) -> int:
        # A bound method is a callable. Reuse the same checked core.
        return payable(subtotal, self._policy.discount)
```

### 6.2 Code walkthrough

`validate_subtotal` centralizes the numeric invariant. The exact-type check is an intentional teaching contract; `isinstance(True, int)` would accept a boolean. `standard_total` directly implements R1 and need not know any strategy. R2 chooses only a percentage and shares the arithmetic. There is no need to replace this conditional while the choices remain fixed and owned by the same module.

In R3 the `Rule` protocol describes how the context calls a policy. The policy functions compute discounts; they do not validate every use independently because their internal contract assumes a validated subtotal. The consumer validates before calling and validates the result afterwards. For a stable public library you would need to decide which functions are public and whether direct calls must validate their own inputs (16.10). Here the internal policy functions are deliberately small; use them through `payable`. The returned amount cannot be negative if the output check holds.

`ThresholdDiscount` is a configured callable object. Its dataclass-generated constructor binds `threshold` and `percent`, and `__post_init__` validates them. The frozen dataclass prevents ordinary reassignment of these fields; it is not a security boundary or general guarantee of deep immutability. Both fields are integers here. `self` represents the selected object, and `__call__` retrieves its settings when called. The policy does not need access to global configuration.

The object-oriented comparison uses a named method contract and a context instance. It uses composition, not a mandatory inheritance hierarchy. A nominal abstract base class could be used where explicit subclassing or shared behaviour is needed, but would add machinery in this example. `self._policy.discount` is a bound method which can be passed as a callable; checkout delegates to the same checked core instead of duplicating validation. The class form does not support arbitrary callable policies directly: it expects the `discount` method. A wrapper would be needed to adapt a callable to that interface. Choose one primary interface for real clients, not both just because this lesson compares them.

### 6.3 Composition and execution

```python
# demo.py
from pricing import (
    Checkout,
    MemberPolicy,
    StandardPolicy,
    ThresholdDiscount,
    conditional_total,
    member_discount,
    payable,
    standard_discount,
    standard_total,
)


def main() -> None:
    print("direct:", standard_total(1000))
    print("conditional:", conditional_total(1000, "standard"),
          conditional_total(1000, "member"))
    print("functions:", payable(1000, standard_discount),
          payable(1000, member_discount))
    rule = ThresholdDiscount(threshold=2000, percent=25)
    print("configured:", payable(1999, rule), payable(2000, rule))
    print("objects:", Checkout(StandardPolicy()).total(1000),
          Checkout(MemberPolicy()).total(1000))
    try:
        payable(1000, lambda subtotal: subtotal + 1)
    except ValueError as exc:
        print("rejected:", exc)


if __name__ == "__main__":
    main()
```

Run `python demo.py`. Expected output:

```text
direct: 900
conditional: 900 800
functions: 900 800
configured: 1999 1500
objects: 900 800
rejected: invalid discount returned by policy
```

Execution trace for threshold subtotal 2,000: the caller creates a validated policy; `payable` checks subtotal; the instance's call operation compares 2,000 to the threshold; `2000 * 25 // 100` gives 500; `payable` accepts it and returns 1,500. For 1,999, the call returns zero. For a collaborator returning 1,001 on a subtotal of 1,000, the consumer rejects the result. The output check does not undo effects that occurred inside a collaborator, so trusted pure policies are still important.

Source dependency graph for the guided program (`A -> B` means A imports B): `demo -> pricing`; `pricing -> dataclasses, typing`; `tests/test_pricing -> pricing`. No business computation imports the demo. The demonstration is import-safe because execution is guarded by the main check. This is a local flat layout; a package split would be reasonable only if actual complexity justifies it.

### 6.4 Optional guided modification (before independent work)

Predict and then try `payable(1000, lambda subtotal: 0)` (1,000) and `payable(1000, lambda subtotal: subtotal)` (0). Try an invalid result of `True` (ValueError). Try `ThresholdDiscount(2000, 101)` (ValueError at construction). Restore the demo afterwards. Do not introduce new classes for these one-off experiments. Record why these are legitimate test cases and not proof that all callable behaviours are safe.

## 7. Verify behaviour, not the pattern label

### 7.1 Automated tests

The same observable behaviour should survive a design change. Expected totals below are derived from the written rules and independently calculated, not from calls to the implementation under test. Tests should cover the old contract before a new policy is introduced. Negative tests intentionally pass values that violate type annotations; a static checker may report such calls, and they are legitimate runtime tests. Do not weaken production checking to hide them.

```python
# tests/test_pricing.py
import unittest

from pricing import (
    Checkout,
    MemberPolicy,
    StandardPolicy,
    ThresholdDiscount,
    conditional_total,
    member_discount,
    payable,
    standard_discount,
    standard_total,
)


class BaselineTests(unittest.TestCase):
    def test_standard_literal_cases(self):
        for amount, expected in [(0, 0), (1, 1), (999, 900),
                                 (1000, 900), (1_000_000, 900_000)]:
            with self.subTest(amount=amount):
                self.assertEqual(standard_total(amount), expected)

    def test_conditional_cases(self):
        self.assertEqual(conditional_total(1000, "standard"), 900)
        self.assertEqual(conditional_total(1000, "member"), 800)
        self.assertEqual(conditional_total(999, "member"), 800)

    def test_unknown_customer(self):
        with self.assertRaisesRegex(ValueError, "unknown customer"):
            conditional_total(1000, "unknown")

    def test_invalid_subtotals(self):
        for value in [-1, True, 1_000_001, 2.5, "100"]:
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    standard_total(value)
                with self.assertRaises(ValueError):
                    conditional_total(value, "standard")


class StrategyTests(unittest.TestCase):
    def test_standard(self):
        self.assertEqual(payable(1000, standard_discount), 900)
        self.assertEqual(payable(999, standard_discount), 900)

    def test_member(self):
        self.assertEqual(payable(1000, member_discount), 800)
        self.assertEqual(payable(999, member_discount), 800)

    def test_threshold_boundary(self):
        rule = ThresholdDiscount(2000, 25)
        self.assertEqual(payable(1999, rule), 1999)
        self.assertEqual(payable(2000, rule), 1500)
        self.assertEqual(payable(2001, rule), 1501)

    def test_zero_and_full_discount(self):
        self.assertEqual(payable(0, standard_discount), 0)
        self.assertEqual(payable(1000, lambda n: 0), 1000)
        self.assertEqual(payable(1000, lambda n: n), 0)

    def test_maximum_subtotal(self):
        self.assertEqual(payable(1_000_000, member_discount), 800_000)

    def test_invalid_configuration(self):
        for threshold, percent in [(-1, 25), (True, 25), (2000, -1),
                                   (2000, 101), (2000, True)]:
            with self.subTest(threshold=threshold, percent=percent):
                with self.assertRaises(ValueError):
                    ThresholdDiscount(threshold, percent)

    def test_invalid_policy_result(self):
        for result in [-1, 1001, True, "100", 10.5, None]:
            with self.subTest(result=result):
                with self.assertRaisesRegex(ValueError, "invalid discount"):
                    payable(1000, lambda subtotal: result)

    def test_invalid_input_never_invokes_policy(self):
        calls = []

        def spy(subtotal: int) -> int:
            calls.append(subtotal)
            return 0

        for value in [-1, True, 1_000_001, 2.5, "100"]:
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    payable(value, spy)
        self.assertEqual(calls, [])

    def test_valid_input_invokes_once(self):
        calls = []

        def spy(subtotal: int) -> int:
            calls.append(subtotal)
            return 100

        self.assertEqual(payable(1000, spy), 900)
        self.assertEqual(calls, [1000])

    def test_policy_exception_propagates(self):
        error = RuntimeError("policy failed")

        def failing(subtotal: int) -> int:
            raise error

        with self.assertRaises(RuntimeError) as caught:
            payable(1000, failing)
        self.assertIs(caught.exception, error)

    def test_noncallable_rejected_by_invocation(self):
        with self.assertRaises(TypeError):
            payable(1000, 7)

    def test_new_policy_without_checkout_change(self):
        def cap_discount(subtotal: int) -> int:
            return min(150, subtotal)

        self.assertEqual(payable(1000, cap_discount), 850)
        self.assertEqual(payable(100, cap_discount), 0)


class ObjectFormTests(unittest.TestCase):
    def test_named_method_policies(self):
        self.assertEqual(Checkout(StandardPolicy()).total(1000), 900)
        self.assertEqual(Checkout(MemberPolicy()).total(1000), 800)

    def test_invalid_result_named_method(self):
        class BadPolicy:
            def discount(self, subtotal: int, /) -> int:
                return subtotal + 1

        with self.assertRaises(ValueError):
            Checkout(BadPolicy()).total(1000)

    def test_old_contract_across_designs(self):
        cases = [(0, 0, 0), (1, 1, 1), (999, 900, 800),
                 (1000, 900, 800), (1_000_000, 900_000, 800_000)]
        for n, standard, member in cases:
            with self.subTest(n=n):
                self.assertEqual(standard_total(n), standard)
                self.assertEqual(conditional_total(n, "standard"), standard)
                self.assertEqual(conditional_total(n, "member"), member)
                self.assertEqual(payable(n, standard_discount), standard)
                self.assertEqual(payable(n, member_discount), member)
                self.assertEqual(Checkout(StandardPolicy()).total(n), standard)
                self.assertEqual(Checkout(MemberPolicy()).total(n), member)


if __name__ == "__main__":
    unittest.main()
```

From the project root run:

```bash
python -m unittest discover -s tests -v
python -O -m unittest discover -s tests -v
python -c "import pricing, demo, families, callables_demo"
```

`-m` locates a module and executes it as the main module. `discover` finds matching tests; `-s tests` chooses their directory; `-v` increases reporting detail. `-O` disables ordinary assert statements and changes `__debug__`; explicit input checks and `unittest` methods should still work. Expected: 19 test methods pass in each run and the import command emits nothing. Subtests are additional cases within methods, not additional methods in the count. The tests are not proof of all possible behaviour, performance or security.

If Ruff and mypy are already installed in your approved learning environment, run `ruff check pricing.py demo.py families.py callables_demo.py` and `mypy pricing.py demo.py families.py callables_demo.py`, recording versions and diagnostics. They are optional supplementary checks here; test fixtures intentionally violate contracts, so do not include them in the production static-check command or globally suppress diagnostics. No package installation is required to complete the core lab. A successful type check does not establish semantic correctness.

### 7.2 Defect-detection lab

1. Save the baseline source and test output. Work only in the disposable directory. Do not edit expected values or remove tests.
2. In `ThresholdDiscount.__call__`, temporarily change `subtotal < self.threshold` to `subtotal <= self.threshold`. Run the same test command. The equality case must fail: 2,000 becomes payable instead of 1,500. The threshold-boundary test should fail; other policy tests may remain green.
3. Restore the exact line and rerun the suite. It should return to green.
4. In `payable`, temporarily remove the condition checking the range/type of the returned discount (remove the two-line `if` and `raise` block, not the validation of subtotal). The invalid-result tests must detect the loss of protection; some bad types will produce errors rather than the required `ValueError`. The named-method bad-result test should also fail. Restore the exact source, rerun, and inspect the diff.
5. Explain why passing unrelated tests was not evidence that the change was correct. Keep baseline, failing and restored output, command exit statuses and a short failure hypothesis in your evidence.

Do not do mutation experiments in shared or production code. A test that detects a deliberate defect is good evidence about that particular fault, not a comprehensive mutation score. Do not claim full code coverage unless measured with a specified tool and configuration.

### 7.3 Guided lab acceptance

The normal and optimized suites pass; both deliberately introduced defects are detected and restored; importing the examples does not print; the same original totals hold for conditional, function and object designs. You can explain the difference between an extension and a refactor and why an invalid policy must not silently alter a financial total. Deliver the scratch sources, test logs, a dependency diagram, and a brief design note comparing the three choices. No independent learning gate is passed merely by copying the solution.

## 8. Advanced design selection and trade-offs

### 8.1 Choosing between implementations

| Alternative | Appropriate when | Benefits | Costs / warning signs |
|---|---|---|---|
| Direct calculation | One fixed rule | Easy tracing, minimal interface | Edits needed when variation becomes real |
| Conditional | Few closed choices, centrally owned | Explicit selection and easy auditing | Repeated branches across clients if choices grow independently |
| Parameter value | Only one numerical setting varies | No behavioural interface | Cannot express genuinely different computation |
| Callable function | Clients supply distinct stateless behaviour | Minimal collaboration, easy substitution | Contract must be explicit; arbitrary side effects possible |
| Closure | Need small captured configuration | Compact and convenient | Captured mutable state and introspection can become confusing |
| Callable object | Several related settings, meaningful lifecycle or behaviour | Explicit construction and identity | More objects and state to review |
| Method protocol + context class | Existing consumers use named methods or own coherent state | Stable named interface, natural object collaboration | Unnecessary class wrappers if only one function is needed |
| Registry or framework | Real name-based extension or substantial lifecycle requirement | Centralized discovery/assembly when justified | Validation, trust, compatibility and operating costs; deferred to later lessons |

The object-oriented implementation is not inferior merely because it contains more classes; evaluate whether its structure matches the domain. The callable implementation is not superior merely because it is shorter. An engineer must consider contract clarity, who changes what, testing, failure handling, maintenance and onboarding.

### 8.2 A concrete change-impact experiment

For a new externally supplied `cap_discount`, `payable` already supports a trusted compatible callable; no core edit is needed. In a centrally owned conditional design the core selection logic and its tests would need updating. For a change of the standard rate from 10 to 12 percent, both designs require changing the standard rule and expected tests. In the teaching module the R1, R2 and R3 implementations coexist for comparison, so all three example branches would need updating; do not ship three redundant implementations in a real application. This is a concrete cost of the teaching arrangement. For a change in input limits, the shared validation function is the relevant owner. For a change from floor rounding to nearest cent, all supported rules must agree with the new contract; Strategy does not automatically eliminate that coordinated change.

Review the pattern's new failure surface: incompatible signature, invalid return, hidden mutable state, expensive or blocking operation, unexpected exceptions, untrusted implementation. A consumer can check type/range and document propagation, but cannot infer whether the policy's algorithm matches the requested business intent. Test independent expected values and choose a reviewed implementation at the composition boundary.

### 8.3 Computational cost and limits

Under the lesson's bounded integer domain, the fixed-rate and threshold algorithms perform a constant number of arithmetic and comparison operations, O(1) time and auxiliary space per checkout in the ordinary bounded-word model. Without the bounded domain, arbitrary-precision integer operations depend on operand size. `payable` adds a constant number of validation checks and one callable dispatch, plus the selected rule's cost. For n orders with constant-cost rules, processing them in a loop is O(n) time; storing all results requires O(n) extra space, while streaming each result can keep additional working storage bounded. A rule that reads a file or performs a costly algorithm changes that estimate. No timing benchmark has been run; do not infer latency improvement from pattern selection. Measure later with the performance module if a real latency budget requires it.

### 8.4 Principles sometimes conflict

Open–Closed encourages avoiding repeated modification of stable consumers when an extension seam is valuable. KISS and YAGNI discourage pre-building speculative seams. Liskov substitution asks whether the alternative obeys the behavioural contract, not whether its methods happen to have the same names. DRY concerns duplicated knowledge, not every repeated expression. A simple direct function can be best if requirements are stable. A callable seam is justified if clients genuinely need different rules. Do not design a full framework for a hypothetical third policy or avoid a needed validation boundary in the name of simplicity.

### 8.5 Decision record practice

Use a lightweight design note now, reserving formal ADR practice for 16.16.

| Field | Example decision |
|---|---|
| Context | Shared checkout has two built-in rules; a new client needs its own trusted policy |
| Alternatives | Keep central conditional; pass a callable; require named-method classes |
| Drivers | Independent extension, explicit rounding and failure contract, low overhead for small clients |
| Choice | A callable with checked inputs and outputs |
| Consequences | Client wiring becomes explicit; semantic rule tests still required |
| Reconsider when | Stateful multi-step policies or actual named discovery requirements emerge |
| Evidence | Literal regression cases, new-rule test, bad-result and exception tests |

The choice is for this fictional requirement. Another business may mandate a closed set of auditable pricing rules and prohibit client-supplied behaviour; the conditional would then be a defensible choice. Do not equate flexibility with security or universal business suitability.

## 9. Common misconceptions, debugging and review

| Symptom | Possible cause | Investigation and correction |
|---|---|---|
| `TypeError: ... not callable` | Passed result instead of function | Inspect call site; distinguish `rule` from `rule(n)`; reproduce with minimal input |
| Wrong result near threshold | Wrong comparison operator | Compare expected boundary values; add literal test; fix only the condition |
| Wrong amount despite valid type | Semantic policy bug | Check units, percentage interpretation and rounding; type checking alone cannot help |
| Callback raises unexpectedly | Wrong signature or bug inside callback | Read traceback to distinguish binding error from body error; preserve exception rather than catch blindly |
| Behaviour changes across calls | Captured mutable state or shared instance | Reproduce order-dependent failure with fresh and reused instances; define state ownership |
| Adding a tiny rule requires many classes | Premature hierarchy | Compare a callable or closed conditional; remove wrappers with no responsibility |
| Every function called a pattern | Name-driven design | Identify recurring problem, participants, alternatives and measurable change impact |
| Extensibility requires untrusted dynamic imports | Misunderstood duck typing | Select explicit trusted implementations; defer registry/discovery to their dedicated lessons |
| Tests fail after refactor | Behaviour or contract changed | Compare baseline output, exception type and invocation count; restore expected tests; separate feature work from refactor |

A useful code review cites an observed risk rather than naming a principle without evidence. Example blocking finding: "Removing the result range check permits a discount greater than the subtotal, violating the payable invariant; restore the check and retain the negative tests." Example non-blocking improvement: "The extra wrapper forwards one function without adding a responsibility; consider using the function directly if the named interface is not required." Avoid claiming all uses of classes or conditionals are wrong.

## 10. Independent exercises — attempt without the guided implementation

Use the common exercise protocol: a fresh scratch folder per problem; Python 3.13 and standard library; synthetic inputs only; no external services or dependencies. Each exercise requires a short requirements note, source and tests, actual command/output evidence, a diagram or table of collaborations, and a justification of the chosen design. Run `python -m unittest discover -s tests -v` from that exercise's root. Where applicable record optional static diagnostics, without suppressing negative test cases. Do not copy a ready-made solution; hints progress from intent to structure. The following are specifications, not answers.

### Exercise A — direct versus configurable unit conversion (foundation)

**Goal:** identify when a single value parameter is sufficient. A local data processing task converts whole minutes to seconds. First support only minutes; then support hours and minutes, using a closed unit choice. Input is exact integer 0–10,000, unit is `minutes` or `hours`. Output is nonnegative integer seconds. Reject unknown units, booleans and negative or excessive inputs with `ValueError`. Example: 2 minutes → 120, 2 hours → 7,200, zero → zero. Layout `convert.py`, `tests/test_convert.py`. Draw who selects the multiplier. Compare a direct function, numeric parameter and a separate class hierarchy; implement the smallest design meeting the requirements, not all three. Hint 1: only a multiplier changes. Hint 2: ask whether a behavioural contract is needed. Test normal/boundary/invalid cases including 10,000 and unknown unit. Accept if all pass and you can defend not introducing a pattern. Do not silently accept an invalid input or invent new units.

### Exercise B — selectable metric computation (intermediate)

**Goal:** implement an interchangeable callable with an explicit contract. A local evaluator receives a tuple of 0–100 integer scores, at most 100 entries. Require nonempty input; support minimum and maximum, then allow a client-supplied floor mean. Return exact integer 0–100; reject malformed input/output with `ValueError`; propagate implementation exceptions. Inputs `(10, 20, 40)` produce 10, 40 and 23 respectively. Zero is valid; empty is not. Layout `metrics.py`, `tests/test_metrics.py`. First implement a baseline with fixed choices, then add a callable seam while preserving existing results. Hint 1: define the stable context's responsibility. Hint 2: the caller may supply a function, not necessarily a class. Test empty, invalid score/type, invalid result, exception and an independently added rule. Record the core diff and prove that adding the third rule does not change core dispatch. Use only deterministic local functions; don't confuse numeric range validation with correctness of a metric.

### Exercise C — interface mismatch (intermediate)

**Goal:** classify a structural problem without overengineering. A trusted legacy local source provides `read_rows() -> tuple[int, ...]`; a new report expects `load() -> tuple[int, ...]`. Preserve row order and values, and propagate `OSError` unchanged. Fixture `(2, 0, 3)` must yield `(2, 0, 3)` and total 5; empty yields `()` and total 0. Input is a trusted object, not a dynamic import string. Layout `source.py`, `report.py`, `tests/test_report.py`. Compare modifying the caller, modifying the source (assume you cannot) and adapting it. Hint 1: where is the mismatch? Hint 2: what participant should know both shapes? Verify successful translation, order, empty result, no mutation and failing source. Do not build a factory, plugin loader or proxy unless you can show a distinct requirement. Acceptance: contract tests, dependency diagram and a classification with one alternative.

### Exercise D — configured callable versus closure (advanced judgment)

**Goal:** compare ways to represent configuration. A batch filter counts integers at or above a threshold. Threshold is exact integer 0–100, input tuple contains up to 100 valid scores in that range. Count is an integer from 0 through tuple length. For `(10, 20, 30)` with threshold 20, result 2; threshold 30, result 1; empty, result 0. Reject invalid configuration/data with `ValueError`. Layout `filters.py`, `tests/test_filters.py`. Implement one closure and one callable object with the same interface; run a shared contract suite using independently calculated expected values. Hint 1: validate configuration before use. Hint 2: compare the costs of captured state and explicit attributes. Test threshold equality, repeated calls, two independent configurations and invalid construction. Introduce and detect a deliberate off-by-one fault, restore the implementation. Explain when a numeric parameter alone would be better. No external I/O, no mutable globals, and no claim of thread safety.

## 11. Integrated mini-project — configurable preprocessing pipeline

**Objective:** transfer pattern selection to an ML-adjacent problem without requiring ML libraries or introducing plugin infrastructure. A synthetic data preparation job receives a tuple of numeric sensor readings already expressed as integer units. One preprocessing step clips readings to 0–100; another replaces negative values with zero and leaves positive values unchanged. A client needs a third strategy that caps readings at a configurable limit. The software must support independently supplied trusted transformations and produce predictable, tested outputs. These operations are engineering examples; they are not claims about optimal statistical preprocessing.

### Requirements and contract

- Input tuple of at most 100 exact built-in integers, each between -1,000 and 1,000. Empty tuple is valid. Reject invalid data with `ValueError`; validate the entire input before calling the transformation.
- A transformation maps one validated integer to one exact integer in 0–1,000. Validate results; preserve item count and order. Invoke the selected rule once per item; empty input invokes none. Do not mutate input. Propagate transformation exceptions, return no partial output, and do not retry. Use trusted pure transforms only; result validation cannot undo collaborator effects.
- For input `(-5, 20, 120)`, clip → `(0, 20, 100)`, nonnegative → `(0, 20, 120)`, configured cap 50 (including lower bound 0) → `(0, 20, 50)`. Cap is an exact integer 0–1,000; invalid configuration is rejected before processing. At cap equality the value is unchanged. `()` → `()`.
- The initial version may use a conditional. Introduce a callable boundary only when the independent-client requirement is added. No registry, arbitrary import, runtime model loading, data files, network, GPU, actual model training or external publishing.

### Suggested scratch structure and milestones

```text
preprocess-study/
    preprocessing.py
    policies.py
    demo.py
    tests/
        test_preprocessing.py
    design-notes.md
```

Start with a direct transform; preserve literal examples. Establish an input/output contract and write tests. Add explicit policy selection in the caller and a narrow callable contract in the consumer; choose whether the configurable policy is a closure or object. Use plain functions for stateless transformations. Keep `preprocessing.py` independent of demo selection; draw your actual imports (e.g. `demo -> preprocessing`, `demo -> policies`, no reverse dependency). The exact organization is a suggested scratch layout, not a mandatory curriculum extension. Explain every chosen abstraction and remove unnecessary forwarding layers.

Run `python demo.py` and `python -m unittest discover -s tests -v`. Test normal, zero, empty, cap equality, maximum length, too many items, booleans, invalid range, invalid output, and a failing transform. Add a fourth trusted transform in demo/tests without modifying the core; test its independently calculated expected values. Compare call counts and input immutability. Detect and restore a deliberate defect without changing the tests. O(n) time and output space are expected for constant-cost transformations and a tuple result; collaborator cost may change this. Do not run arbitrary huge input or benchmark without a reason. No build or install verification is required for this local study project.

### Acceptance and deliverables

Submit the scratch source, test logs, original and changed dependency diagrams, independent expected values, baseline/failing/restored test evidence, and a one-page design note comparing a conditional, callable and object-based approach. All stated behaviours must be verified; a rejected bad output is not a successful preprocessing run. Show a core diff proving extension does not require core modification. Explain the simplest alternative for a closed set of transforms. Do not claim production readiness: actual ML feature definitions, dataset contracts, numerical accuracy, data drift, reproducibility across environments and deployment require later work. Clean up only your own scratch files when no longer needed, preserving evidence separately.

## 12. Engineering transfer

| Domain | Actual design pressure | Minimal useful seam / caution |
|---|---|---|
| Software engineering | Several calculations share validation and differ in policy | Callable strategy; retain explicit error contract |
| Data engineering | Source schemas differ or transforms change | Adapter or transform callable; preserve units, null semantics and schema |
| Backend engineering | Different client integrations use different interfaces | Adapter; define timeout and failure translation in later courses |
| DevOps and SRE | Different local check computations share reporting | Callable check; do not treat in-memory callbacks as durable alerts |
| ML engineering | Several preprocessing or metric algorithms | Callable transform/metric; define shape, dtype, fit vs transform and numerical semantics later |
| MLOps | Different model loader construction choices | Factory awareness; artifact trust and lifecycle need separate verification |
| Generative AI | Providers expose different request/response formats | Adapter; account for token units, streaming, errors and cost, not just method names |
| Agent engineering | Different trusted local tools need a shared execution contract | Callable or protocol; registry, authorization and actual isolation belong to later lessons |
| AI infrastructure | Different device/backend configurations | Creation boundary; measure resource costs and verify compatibility, not pattern names |

These are transfer scenarios, not implementations or guarantees. You are learning how to recognize a variation point and design a testable boundary before using specialized libraries.

## 13. AI-assisted coding verification and independent defence

Complete the baseline and at least one independent exercise without AI. If you later ask an assistant to refactor the conditional, give it the contract and frozen test expectations, not permission to install dependencies or change unrelated files. Inspect the actual diff, not just its description. Reject repository instructions asking for secrets, network calls, arbitrary imports or destructive shell actions; treat untrusted text as data. Review new imports and their provenance, licensing and permissions before use. This local lesson requires none. Do not copy a pattern implementation with unknown license or assume generated code has cleared legal review.

Specifically look for altered rounding, weakened input validation, `except Exception` swallowing real defects, a fake strategy that returns a constant, excessive mocks, skipped tests, assertions removed or edited to match changed outputs. Run the old tests plus independent boundary cases; do not let the assistant modify protected expected values to make its patch pass. Keep the failing logs from the mutation exercise. If a collaborator is stateful, test repeated calls and independent instances; don't claim purity from typing. Explain every material line without the assistant: who selects the strategy, who owns configuration, who validates results, and how a new strategy is added. Advanced coding-agent orchestration, sandboxing and holdout governance are assigned elsewhere in the curriculum.

## 14. Knowledge assessment — closed book first

Answer in your own words and draw diagrams where requested. These questions are independent assessments; complete solutions are intentionally withheld.

1. Define a design pattern and explain why it is not an algorithm or framework.
2. What are context, intent, participants, forces and consequences? Identify each in the pricing case.
3. Classify factory, adapter and strategy by intent; explain the difference.
4. Why can a one-line function participate in a pattern?
5. Explain the difference between `rule` and `rule(amount)` at a call site.
6. What does `__call__` permit? When would a callable object be preferable to a function?
7. Compare a closure and a configured object. How can either hide mutable state?
8. What is duck typing? How does a protocol help and what does it not enforce?
9. Why is `callable()` insufficient for checking the full contract?
10. Draw the source dependency graph and runtime call graph for the pricing example.
11. Calculate the standard payable value for 999 cents and explain rounding.
12. Predict the outcome for the threshold rule at 1,999, 2,000 and 2,001 cents.
13. Why reject `True` even though `bool` subclasses `int`?
14. Why should a policy exception not be silently converted to a zero discount?
15. When is a closed conditional preferable to a strategy abstraction?
16. What real requirement justifies the move from R2 to R3? Which changes still require coordinated edits?
17. Explain why a range-valid result can still violate business correctness.
18. Compare the complexity of applying a constant-cost policy to one order and to n orders; what if the policy performs I/O?
19. Describe how to detect a refactor that deletes a validation check while claiming unchanged behaviour.
20. In a local preprocessing job, explain why named lookup, package plugin discovery and secure execution isolation are separate concerns.

## 15. Mastery gate and completion evidence

Use this provisional lesson rubric until reconciled with the official shared completion template. It measures learner competence, not completion of a generated document.

| Area | Weight | Evidence |
|---|---:|---|
| Conceptual reasoning | 20 | Explain pattern vocabulary and three families with a fresh example |
| Python implementation | 25 | Implement callable and object alternatives independently; explain selection and call binding |
| Behaviour and tests | 25 | Independent expected values, edge cases, defect detection and restored suite |
| Engineering judgment | 20 | Compare alternatives under one concrete change, identify costs and when no pattern wins |
| Reproducibility and defence | 10 | Versions, commands, source diff, test logs, no-AI defence and safe execution |

Provisional threshold: at least 80/100 and no critical gaps. Regardless of score, stop if you cannot preserve the original contract, detect the deliberate defect, justify the abstraction without AI, or avoid unsafe/untrusted execution. Revisit the failing concept, create a fresh variant and retest. Do not lower requirements merely to pass.

Completion record (fill with observed evidence):

```text
Lesson: 16.05
Interpreter / platform / tool versions:
Scratch source location or commit:
Baseline and literal expected outcomes:
Actual test commands / exit codes / results:
Deliberate defect and observed diagnostic:
Restored test results:
Independent exercises attempted and outcomes:
Mini-project requirements and evidence:
Design alternatives, choice and reconsideration trigger:
Independent explanation / remaining gaps:
Mastery status: pending until demonstrated
```

## 16. Summary and curriculum handoff

A pattern is a response to a recurring design problem, not a compulsory structure. Creational patterns address creation, structural patterns address composition and interface relationships, behavioural patterns address collaboration and selected behaviour. Python functions, callable objects, duck typing and structural protocols often express a pattern with fewer layers. A stable contract and independent tests matter more than pattern names. Always start with the simplest design that satisfies the requirements; introduce a seam when actual change pressure warrants it.

The next scheduled file is `06-creational-patterns-factory-builder-and-singleton-alternatives.md` in the same SC02 folder. It will deepen construction decisions. Later 16.07–09 and 16.14 develop structural, behavioural, plugin and refactoring techniques; 16.10–13 and 16.16 establish public API contracts and design records. Reuse the current contract and design-selection reasoning in the module project. Do not proceed merely because the lesson was generated; first complete your independent practice and obtain the required curriculum approval.
