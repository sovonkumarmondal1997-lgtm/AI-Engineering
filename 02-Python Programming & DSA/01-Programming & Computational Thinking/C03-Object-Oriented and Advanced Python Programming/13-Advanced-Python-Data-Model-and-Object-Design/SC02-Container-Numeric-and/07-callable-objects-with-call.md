# Callable objects with `__call__` in Python

**Lesson:** 13.07 · Category position 55/69 · Module position 06/20  
**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**Subcategory:** `SC02-Container-Numeric-and-Callable-Protocols/`  
**File:** `07-callable-objects-with-call.md`  
**Baseline:** Python 3.13, standard library, synchronous local execution  
**Suggested study time:** 3–5 hours plus independent practice and remediation.

## 1. Purpose, prerequisites and outcomes

A callable is an object that supports invocation using parentheses. Functions are callables, but they are not the only ones. A configured preprocessing transform, scoring rule, validation policy or accumulator can also expose function-like behavior while keeping its configuration or evolving state in an instance. The caller can use the same invocation interface without knowing how the implementation stores its data.

Imagine a dataset review pipeline. Each incoming score needs to be checked against a threshold. One customer uses 70, another uses 85. Passing the threshold everywhere is possible, but sometimes a configured operation that can be reused by the caller is more convenient. The goal is to create the simplest interface that expresses the real requirement, not to replace ordinary functions with classes indiscriminately.

By the end, you should be able to:

- Explain which objects can be called and how implicit special-method lookup differs from ordinary attribute access.
- Distinguish calling a class to construct an instance from calling an instance to perform an operation.
- Implement `__call__` with meaningful signatures, return values, validation and error contracts.
- Compare ordinary functions, closures, partial application and callable objects for the same requirement.
- Distinguish immutable configuration, mutable per-instance state, shared state and externally visible effects.
- Pass callable objects as callbacks and use `Callable` and callback protocols to express compatible interfaces.
- Verify argument binding, boundary conditions, state transitions, isolation and failure preservation.
- Explain trade-offs in complexity, memory, concurrency, security and maintainability without unsupported performance claims.

### 1.1 Admission diagnostic

| Prerequisite | Diagnostic | Remediation |
|---|---|---|
| M04 function arguments, closures and first-class functions | Pass a function to another function; explain the difference between `f` and `f()`; implement a closure retaining a threshold. | Revisit M04 callables, closures, nonlocal and argument binding. |
| M02 object identity and references | Draw two names referencing one list; distinguish mutation from rebinding. | Revisit aliasing and mutable types. |
| M10 classes, methods and state | Create two instances with different attributes; explain `self` and bound methods. | M10.01–05. |
| M06 validation | Reject a wrong type and out-of-range value using appropriate exceptions. | M06 validation and useful errors. |
| M11 callable contracts | Annotate a consumer of a function taking int and returning bool; explain why annotations do not validate. | M11.06, M11.09 and M11.10. |
| M12 iteration/decorators | Explain when a lazy iterator invokes a callback; distinguish decorating a function from calling it. | M12.01–05. |
| M13.01–05 special methods | Explain initialization vs invocation and implicit hook lookup. | Revisit construction and protocol lessons. |
| M09 basic unit tests | Write one normal and one exceptional-case test. | Revisit unit testing and traceback diagnosis. |

Do not infer mastery from the presence of earlier lesson files. Complete the missing diagnostics before the corresponding exercises. This lesson consumes, but does not re-teach, advanced typing, decorators, generator lifecycle or object construction. ABCs belong to 13.08; properties to 13.06; detailed descriptors and MRO to 13.11 and 13.09; metaclasses, profiling and concurrency to their later modules.

### 1.2 Working method and environment

Predict → hand-write → execute → trace → modify → test → explain without AI. Every fenced `python` block is a separate complete script. Save it to a scratch directory you own, outside the curriculum tree; no additional permanent curriculum files are required. Check `python --version`; use `python example.py` (or the equivalent `python3` or `py -3.13` on your machine). Run in normal mode, not `-O`. Python 3.13 is the learning baseline, not a claim that all environments are identical. No network, paid APIs, GPU, installation or real customer data is required. Expected outputs are predictions for you to compare with actual execution. For unit tests, the summary and timing vary; acceptance depends on test outcomes. Delete only the scratch files you created when finished. Use explicit exceptions at input boundaries, not `assert`.

### 1.3 Compatibility boundaries

| Feature | Baseline compatibility |
|---|---|
| Ordinary `__call__`, closures, `functools.partial`, `unittest` and `Fraction` | Established standard Python mechanisms; examples use the 3.13 baseline. |
| `callable()` | Present in Python 3.2 and later (after removal in 3.0). |
| Positional-only `/` in Python function definitions | Python 3.8+. |
| `typing.Protocol` and `runtime_checkable` | Standard library Python 3.8+; runtime protocol checks changed in 3.12. |
| `collections.abc.Callable[...]`, `list[int]`, `tuple[int, int]` | Ordinary runtime parameterization in Python 3.9+. |
| Frozen dataclasses | Python 3.7+; no third-party modelling dependency. |

The combined scripts target Python 3.13 rather than promising compatibility with every older version. Use a supported patch release and record it; alternative interpreters and platforms may differ in introspection and implementation details. No interpreter-specific optimization is necessary for the exercises. A static checker is a separate tool, not a Python runtime dependency; use the compatible pinned checker from M11 if available.

## 2. Callables from first principles

### 2.1 Vocabulary

| Term | Meaning |
|---|---|
| Callable | Object that can participate in Python's invocation operation; individual calls may still fail. |
| Call expression | Expression such as `operation(3)` that evaluates the target and arguments and attempts invocation. |
| Parameter | Named part of the definition describing accepted arguments. |
| Argument | Actual value supplied at a call site. |
| Callback | Callable passed to another component for that component to invoke. |
| Configuration | State determining the operation's policy, such as a threshold. |
| Working state | Data updated over successive operations, such as a count. |
| Side effect | Observable change besides returning a value, such as mutating a counter or writing a file. |
| Contract | The expected call signature, behavior, valid input domain, output, errors and effects. |

You already know that a function is an object. A variable can refer to that object; assigning it to another variable does not execute it. A class is also normally callable: calling it initiates construction (13.01). A bound method remembers its receiver. A callable instance can use its own state during invocation.

### 2.2 Block 1 — identify callable objects

```python
class Rule:
    def __call__(self, score: int) -> bool:
        return score >= 3

    def description(self) -> str:
        return "minimum 3"

class Plain:
    pass

def check(score: int) -> bool:
    return score >= 3

rule = Rule()
for obj in (check, Rule, rule, rule.description, len, Plain(), 7):
    print(callable(obj))
print(check(2), rule(3), rule.description())
```

Expected output:

```text
True
True
True
True
True
False
False
False True minimum 3
```

The built-in `callable(obj)` returns a Boolean describing whether invocation is supported in principle. False means the object cannot be invoked in its current form; True does not guarantee correct arguments, successful execution, a return type, permission, or lack of side effects. An abstract class or a class whose constructor rejects the input may be callable yet fail to construct. Do not probe a callable by executing arbitrary code to determine whether it is safe. As a particularly useful edge case, on CPython 3.13 a class with `__call__ = None` can still produce `callable(instance) == True` while invocation raises TypeError. A presence or capability check is not a successful call.

### 2.3 Class call versus instance call

```text
Rule()                 rule(3)
   |                      |
   v                      v
construction          instance invocation
   |                      |
   v                      v
Rule instance         Rule.__call__(rule, 3)
                           |
                           v
                         True
```

The right-hand path is the mental model for an ordinary instance method implementation. The left-hand path normally involves the class's metaclass call machinery and construction hooks. `Rule.__call__` here defines behavior for instances of Rule, not a new way of constructing Rule. Detailed metaclass dispatch belongs to M26.

## 3. Implementing `__call__` and understanding execution

### 3.1 Start with a named operation

First define the meaning of the operation: compare a score with a configured limit, accepting scores equal to the limit. Then decide whether a function-like interface is helpful. A class with `accepts(score)` can be perfectly good. `__call__` is appropriate when one dominant action is natural and callers benefit from a uniform callable interface.

**Block 2 — minimal threshold, matching the roadmap's core example.**

```python
class Threshold:
    def __init__(self, limit: int) -> None:
        self.limit = limit

    def __call__(self, score: int) -> bool:
        return score >= self.limit

check = Threshold(3)
print(check(3), check(2))
print(check.__call__(3), Threshold.__call__(check, 3))
print(check.__call__.__self__ is check)
```

Expected output:

```text
True False
True True
True
```

This introductory example omits runtime validation; the lab adds it. Trace the call before running:

| Step | What happens | Relevant state |
|---|---|---|
| 1 | `Threshold(3)` creates and initializes an instance. | `limit = 3` |
| 2 | The name `check` refers to it. | One instance, one reference from check. |
| 3 | `check(3)` uses the type-associated call hook. | Receiver check; score 3. |
| 4 | `score >= self.limit` is evaluated. | `3 >= 3` is True. |
| 5 | The method returns a Boolean. | Limit unchanged. |
| 6 | A later call uses the same instance. | `2 >= 3` is False. |

`self` is not supplied by the caller because ordinary method binding associates the instance with the method. `__call__` is a special method; direct access through `check.__call__` produces a bound method in this example. It is not necessary to write that attribute access at each call site. The three forms agree for this ordinary class, but are not universally identical in lookup behavior.

### 3.2 Special-method lookup versus ordinary lookup

Implicit invocation uses the call behavior defined by the object's type, rather than simply looking for an attribute named `__call__` on the instance. The distinction matters when debugging monkey patches or dynamically attached attributes. Do not build production behavior around replacing special methods at runtime.

**Block 3 — isolated lookup experiment.**

```python
class Action:
    def __call__(self) -> str:
        return "class implementation"

class Plain:
    pass

action = Action()
# Deliberate instance shadowing: runtime demonstration, not a typed design.
setattr(action, "__call__", lambda: "instance attribute")
print(action.__call__())
print(action())
plain = Plain()
setattr(plain, "__call__", lambda: "explicit only")
print(plain.__call__(), callable(plain))
try:
    plain()
except TypeError:
    print("implicit invocation rejected")
```

Expected output:

```text
instance attribute
class implementation
explicit only False
implicit invocation rejected
```

The special hook is not a normal instance attribute convention. The type and its hierarchy provide the relevant special-method behavior. Do not infer a specific C structure, vectorcall optimization, or number of allocations from this model. Those are interpreter-level concerns. Inherited `__call__` also works; overriding it changes the interface for that subclass. Preserve the base contract if consumers rely on substitutability. The comprehensive resolution algorithm is deferred to 13.09 and 13.11.

### 3.3 Parameters and return values

The hook can use ordinary Python parameters: positional-only, positional-or-keyword, keyword-only, defaults, `*args` and `**kwargs`. A narrow interface is often easier to validate and test than accepting everything. `__call__` has no requirement to return `None` like `__init__`; it returns whatever the documented operation promises. A missing return produces `None` under ordinary function semantics.

**Block 4 — signature and binding.**

```python
from inspect import signature

class Scale:
    def __init__(self, factor: int) -> None:
        self.factor = factor

    def __call__(self, value: int, /, *, offset: int = 0) -> int:
        return self.factor * value + offset

scale = Scale(3)
print(scale(4), scale(4, offset=2))
sig = signature(scale)
print(list(sig.parameters))
print(sig.bind(4, offset=2).arguments)
try:
    scale(value=4)
except TypeError:
    print("positional-only argument required")
try:
    sig.bind(4, 2)
except TypeError:
    print("keyword-only argument required")
print(callable(scale))
```

Expected output:

```text
12 14
['value', 'offset']
{'value': 4, 'offset': 2}
positional-only argument required
keyword-only argument required
True
```

`inspect.signature(obj)` describes the signature where introspection is supported; it may raise TypeError or ValueError for unsupported objects, and custom metadata/wrappers can affect what it reports. `Signature.bind` checks argument shape without calling the operation. It does not validate annotations, semantics, state, side effects or trustworthiness. Do not treat introspection as authorization. In the example `value` must be positional; `offset` must be named and may be omitted. The call fails at binding before the method body for a missing or unexpected argument. Type annotations alone do not reject a value with the wrong type.

## 4. Functions, closures, partial application and callable objects

### 4.1 Four implementations of the same requirement

When configuration is needed, start with an ordinary function accepting it explicitly. A closure captures an environment; `functools.partial` binds some arguments to an existing callable; a callable class keeps configuration in an instance. All can satisfy the same caller-facing behavior. Choose based on ownership, readability and requirements rather than the perceived sophistication of the mechanism.

**Block 5 — equivalent threshold policies.**

```python
from collections.abc import Callable
from functools import partial

def accepts(score: int, *, limit: int) -> bool:
    return score >= limit

def make_threshold(limit: int) -> Callable[[int], bool]:
    def check(score: int) -> bool:
        return score >= limit
    return check

class Threshold:
    def __init__(self, limit: int) -> None:
        self.limit = limit

    def __call__(self, score: int) -> bool:
        return accepts(score, limit=self.limit)

closure = make_threshold(70)
bound = partial(accepts, limit=70)
policy = Threshold(70)
for score in (69, 70, 71):
    print(accepts(score, limit=70), closure(score), bound(score), policy(score))
print(make_threshold(80)(70), Threshold(80)(70))
```

Expected output:

```text
False False False False
True True True True
True True True True
False False
```

All four implementations implement the same mathematical predicate for valid scores. Their public APIs are not identical: the original function requires an explicit limit, and the partial's bound keyword can be overridden by a new keyword argument at call time. A partial is not a guarantee of immutable configuration. A closure captures bindings and can retain mutable objects, so it is not inherently pure. A class allows named methods and attributes; that can be useful, or unnecessary overhead in the design.

| Choice | State representation | Prefer when | Cost / risk |
|---|---|---|---|
| Plain function | Explicit arguments, preferably no hidden state | Straightforward calculation or one-time operation | Repeated config arguments may be noisy. |
| Closure | Captured bindings | Small configured callback with minimal public API | State can be less visible; mutable capture and late binding need care. |
| `partial` | Bound callable and arguments | Adapt an existing function without writing a wrapper | Keyword overrides, retained references and less explicit policy. |
| Callable class | Instance attributes | Reusable configuration, named operations, inspectable evolving state | More class design, construction and mutation contracts. |
| Named method | Receiver state with descriptive operation name | Many equally important operations or effects | May need to pass bound method as callback; more explicit is often better. |

No choice universally wins for speed or memory. If the choice matters on a hot path, measure equivalent implementations using representative inputs in M21. Avoid caching a callable's results merely because it is callable: the result may depend on hidden state.

### 4.2 Closure with working state

A closure can also mutate captured state. A class is not required for counters. However, a class makes a reset or snapshot interface easier to express without attaching unrelated functions or returning a complex tuple of operations.

**Block 6 — independent closure state.**

```python
from collections.abc import Callable

def make_counter() -> Callable[[], int]:
    count = 0
    def next_count() -> int:
        nonlocal count
        count += 1
        return count
    return next_count

a = make_counter()
b = make_counter()
alias = a
print(a(), alias(), b(), a())
```

Expected output:

```text
1 2 1 3
```

Each call to `make_counter` creates a separate captured binding. The alias refers to the same closure as `a`, not a copy. This transfers directly to callable instances. A loop that constructs closures over a shared changing variable can produce late-binding surprises (M04.12). Snapshot the intended configuration deliberately or use a factory.

## 5. State ownership and effect contracts

### 5.1 Configuration versus history

A threshold with a stable limit should normally return the same result for the same valid score. An accumulator intentionally remembers previous inputs. These are different contracts even if both accept integers. The caller must know whether the callable is deterministic with respect to its explicit inputs, whether it modifies itself, and how long its state survives.

**Block 7 — aliasing and independent state.**

```python
class Counter:
    def __init__(self) -> None:
        self.count = 0

    def __call__(self) -> int:
        self.count += 1
        return self.count

a = Counter()
b = Counter()
alias = a
print(a(), alias(), b())
print(a.count, b.count, a is alias, a is b)
```

Expected output:

```text
1 2 1
2 1 True False
```

```text
a -------+
         +--> Counter A {count: 2}
alias ---+

b ----------> Counter B {count: 1}
```

Avoid treating each variable as a fresh object. Passing a callable into two pipelines passes a reference, not a cloned configuration. If a class attribute holds a mutable list or a default argument is a shared mutable object, apparently independent instances can share history. Use per-instance initialization or explicitly document shared state. If the configuration itself references a mutable object, freezing its attribute binding does not freeze the referenced object.

### 5.2 State transitions and failed calls

A stateful callable needs a state machine, even when it is only two integers. For example, a running mean updates `(count, total)` on each successful sample. Validation failures should not change the state. Define a precise policy for the order of checks: invalid sample errors first, capacity error second, then compute and commit. A retry after success may duplicate an observation, so do not label a stateful operation idempotent unless its contract makes it so.

A class with a counter is not automatically thread-safe. A sequence of reads, validation and writes can interleave; neither the GIL nor `frozen=True` establishes a general concurrent correctness guarantee. This lesson assumes one owner, sequential calls and no reentrant use. Explicit synchronization or isolated state belongs to M19. Also distinguish a read-only configuration from a callable invoking a mutable collaborator; the latter can still have effects.

### 5.3 Callback timing

Callbacks can be invoked immediately, repeatedly, later, or not at all. `filter` calls its predicate as its output iterator is consumed; a callback used by `sorted(key=...)` is a key extractor, not a comparison operator. Prefer effect-free key extractors and predicates. Do not put accounting updates, network requests or other surprising side effects in a predicate whose invocation count depends on consumer behavior.

**Block 8 — lazy invocation.**

```python
class CountingPredicate:
    def __init__(self) -> None:
        self.calls = 0

    def __call__(self, value: int) -> bool:
        self.calls += 1
        return value >= 3

predicate = CountingPredicate()
stream = filter(predicate, [1, 3, 4])
print(predicate.calls)
print(next(stream), predicate.calls)
print(list(stream), predicate.calls)
print(list(stream), predicate.calls)
```

Expected output:

```text
0
3 2
[4] 3
[] 3
```

The call counter is intentional for teaching. `filter` stores the predicate and input iterator; before consumption no predicate call occurred here. Each requested matching item may require several input checks. Exhaustion does not reset the predicate. A consumer's early termination can leave some input unprocessed; state reflects actual calls, not the size of the original input. The production version should prefer a pure predicate with explicit observation at a well-defined processing boundary.

## 6. Callable interfaces and typing

### 6.1 A consumer should depend on behavior

A consumer that only needs `int -> bool` should not demand a specific Threshold class. Functions, closures and callable instances can satisfy that contract. `collections.abc.Callable[[int], bool]` expresses a callable taking one positional integer argument and returning bool. `typing.Callable` is also available; the collections.abc spelling is preferred for this baseline. It does not express named keyword-only parameters or all overload/default relationships. `Callable[..., bool]` leaves the input signature unspecified for static checking; it is not proof that every possible argument list will succeed.

**Block 9 — dependency on a narrow callable contract.**

```python
from collections.abc import Callable

def select(scores: list[int], accepts: Callable[[int], bool]) -> list[int]:
    return [score for score in scores if accepts(score)]

class Minimum:
    def __init__(self, limit: int) -> None:
        self.limit = limit
    def __call__(self, score: int) -> bool:
        return score >= self.limit

def is_even(score: int) -> bool:
    return score % 2 == 0

scores = [1, 2, 3, 4]
print(select(scores, Minimum(3)))
print(select(scores, is_even))
```

Expected output:

```text
[3, 4]
[2, 4]
```

The consumer is decoupled from storage of the policy. It assumes the predicate is appropriate for its inputs and that its result is truth-testable; the annotation promises a bool but runtime Python does not enforce it. A trust boundary may explicitly require `type(result) is bool` to reject a provider that returns an unintended truthy value. Type compatibility is not semantic compatibility: `is_even` and `Minimum(3)` obey the same signature but implement different policies.

For callable subtyping, a replacement must accept every argument pattern promised by the expected interface and produce a compatible result. Parameter types are contravariant and result types covariant in the ordinary subtype model (M11.11). For example, a function accepting `object` and returning `bool` can be used where one accepting `int` and returning `bool` is required, provided the behavioral contract also holds. A function accepting only `str` cannot handle every `int`. Do not confuse these static relationships with conversion or validation of runtime data.

### 6.2 Callback protocols for richer signatures

When named keyword-only arguments or additional attributes are significant, define a structural callback protocol. Implementations need not inherit it. Use a positional-only marker if the parameter name should not constrain compatibility. Required keyword names must match the calling contract (or be accepted by another compatible parameter structure). Keep interfaces narrow and reuse M11 rather than inventing new generic machinery.

**Block 10 — protocol with keyword-only context.**

```python
from typing import Protocol

class Scorer(Protocol):
    def __call__(self, value: int, /, *, offset: int = 0) -> int: ...

class Scale:
    def __init__(self, factor: int) -> None:
        self.factor = factor
    def __call__(self, value: int, /, *, offset: int = 0) -> int:
        return value * self.factor + offset

def identity(value: int, /, *, offset: int = 0) -> int:
    return value + offset

def evaluate(scorer: Scorer, value: int) -> int:
    return scorer(value, offset=1)

print(evaluate(Scale(3), 4))
print(evaluate(identity, 4))
```

Expected output:

```text
13
5
```

`Scorer` describes the interface; it does not supply a production scoring implementation. The class and function are structurally compatible. For a checker exercise, save the block as `good.py`. Use your already configured checker from M11, for example `python -m mypy --strict --python-version 3.13 good.py` if mypy is available. Record its exact version and output. Then make a separate copy `bad.py` and append the following intentionally incompatible declarations (text fence to keep them out of runnable demonstrations):

```text

def wrong(value: int, /, *, bias: int = 0) -> int:
    return value + bias

bad: Scorer = wrong
```

A checker should reject the assignment because the expected interface accepts `offset`, whereas `wrong` does not. A runtime assignment alone will not reject it; the failure emerges when called with the missing keyword. Do not silence the diagnostic using an unjustified cast, `Any`, or blanket ignore. Actual diagnostic wording is tool-dependent. Restore the positive fixture and run it again; keep negative fixtures separate. If the checker is not installed, record the missing verification rather than inventing a pass.

### 6.3 Runtime checks are limited

`callable`, `isinstance(obj, collections.abc.Callable)` and runtime-checkable protocols are not equivalent to behavioral conformance. The first examines whether invocation is supported; the ABC classification has its own rules (next lesson). A runtime-checkable protocol tests a shallow structural condition rather than verifying full signatures or return types.

**Block 11 — false confidence from runtime checks.**

```python
from typing import Protocol, runtime_checkable
from collections.abc import Callable

@runtime_checkable
class Predicate(Protocol):
    def __call__(self, value: int, /) -> bool: ...

class WrongShape:
    def __call__(self) -> str:
        return "yes"

wrong = WrongShape()
print(callable(wrong), isinstance(wrong, Callable), isinstance(wrong, Predicate))
try:
    wrong(5)
except TypeError:
    print("signature incompatible")
```

Expected output:

```text
True True True
signature incompatible
```

This intentionally invalid call is a runtime demonstration, not a positive static-check fixture. The object advertises call behavior yet cannot accept the promised argument. A callable may also accept arguments but return a semantically invalid result or raise an internal exception. Never assume that arbitrary callables are safe to execute. Use trusted implementations, explicit contracts and meaningful tests. Python 3.12 changed aspects of runtime protocol attribute checks; do not generalize implementation-sensitive edge cases across versions.

## 7. Guided lab A — validated configurable threshold

**Difficulty:** intermediate. **Associated lesson:** 13.07. **Prerequisites:** §§2–6, M10.09 dataclasses, M06 validation, M11 callables and M09 tests. **Objective:** implement a reusable predicate with immutable scalar configuration and test its contract. Use standard library `dataclasses` and `unittest`, Python 3.13. No external data, packages, file I/O or networking.

### 7.1 Requirements and state model

A synthetic review score is an exact built-in integer between 0 and 100 inclusive. Reject bool, integer subclasses, floats, strings and other objects using TypeError; reject out-of-range integers using ValueError. The same rules apply to the configured limit. Inclusive mode is True by default, or False for strict greater-than. Only an actual bool is accepted for mode. The score is positional-only; `inclusive` is keyword-only. A valid call returns an actual bool without mutating the configuration. The frozen dataclass is used for normal assignment protection; it is not a security barrier. All fields are scalar. Callers must not bypass the public API.

| Acceptance ID | Input / condition | Expected |
|---|---|---|
| T01 | limit=70; scores 69,70,71 | False, True, True |
| T02 | limit=70; score=70; inclusive=False | False |
| T03 | limit=0 score=0; limit=100 score=100 | True, True |
| T04 | malformed configuration | TypeError or ValueError per domain |
| T05 | malformed score or mode | TypeError or ValueError per domain |
| T06 | assignment to limit | FrozenInstanceError |
| T07 | policies at 70 and 85 | Independent configuration; distinct boundary outcomes |
| T08 | repeated call, then failure | Same valid result and unchanged configuration |
| T09 | passed into generic consumer | Works without consumer knowing concrete class |
| T10 | incorrect argument shape | TypeError; no state change |

```text
consumer --> callable Threshold(limit=70) --> validation --> comparison --> bool
                         |
                         +-- configuration never changed by __call__
```

Implement validation once in a plain helper. Prefer explicit checks over `assert` because input validation must survive optimized execution. Use `__post_init__` for the generated initializer's validation, then `__call__` for incoming scores. Compute the result only after validation. Verify the contract with a test oracle independent of the implementation. Do not use the predicate itself to calculate expected values.

### 7.2 Block 12 — complete guided implementation and tests

```python
from collections.abc import Callable
from dataclasses import dataclass, FrozenInstanceError
import unittest


def validate_score(value: int, name: str) -> None:
    if type(value) is not int:
        raise TypeError(f"{name} must be an exact int")
    if not 0 <= value <= 100:
        raise ValueError(f"{name} must be between 0 and 100")


@dataclass(frozen=True)
class Threshold:
    limit: int

    def __post_init__(self) -> None:
        validate_score(self.limit, "limit")

    def __call__(self, score: int, /, *, inclusive: bool = True) -> bool:
        validate_score(score, "score")
        if type(inclusive) is not bool:
            raise TypeError("inclusive must be bool")
        return score >= self.limit if inclusive else score > self.limit


def select(scores: list[int], predicate: Callable[[int], bool]) -> list[int]:
    return [score for score in scores if predicate(score)]


class ThresholdTests(unittest.TestCase):
    def test_boundary(self) -> None:
        policy = Threshold(70)
        self.assertIs(policy(69), False)
        self.assertIs(policy(70), True)
        self.assertIs(policy(71), True)

    def test_exclusive(self) -> None:
        policy = Threshold(70)
        self.assertIs(policy(70, inclusive=False), False)
        self.assertIs(policy(71, inclusive=False), True)

    def test_extremes(self) -> None:
        self.assertIs(Threshold(0)(0), True)
        self.assertIs(Threshold(100)(100), True)
        self.assertIs(Threshold(100)(100, inclusive=False), False)

    def test_invalid_config(self) -> None:
        class IntChild(int):
            pass
        for value in (True, "70", 70.0, None, IntChild(70)):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    Threshold(value)  # intentional runtime-negative test
        for value in (-1, 101):
            with self.assertRaises(ValueError):
                Threshold(value)

    def test_invalid_score(self) -> None:
        policy = Threshold(70)
        class IntChild(int):
            pass
        for value in (False, "70", 70.0, None, IntChild(70)):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    policy(value)  # intentional runtime-negative test
        for value in (-1, 101):
            with self.assertRaises(ValueError):
                policy(value)

    def test_invalid_mode(self) -> None:
        with self.assertRaises(TypeError):
            Threshold(70)(70, inclusive=1)  # runtime-negative test

    def test_frozen(self) -> None:
        policy = Threshold(70)
        with self.assertRaises(FrozenInstanceError):
            setattr(policy, "limit", 80)
        self.assertEqual(policy.limit, 70)

    def test_independent_config(self) -> None:
        a, b = Threshold(70), Threshold(85)
        self.assertIs(a(75), True)
        self.assertIs(b(75), False)
        self.assertIs(a(75), True)

    def test_failure_preserves_config(self) -> None:
        policy = Threshold(70)
        self.assertIs(policy(70), True)
        with self.assertRaises(ValueError):
            policy(101)
        self.assertEqual(policy.limit, 70)
        self.assertIs(policy(70), True)

    def test_callback(self) -> None:
        self.assertEqual(select([69, 70, 85], Threshold(70)), [70, 85])

    def test_argument_shape(self) -> None:
        policy = Threshold(70)
        with self.assertRaises(TypeError):
            policy(score=70)  # intentionally incompatible call
        with self.assertRaises(TypeError):
            policy(70, False)  # intentionally incompatible call
        self.assertEqual(policy.limit, 70)


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Expected result: eleven unit tests pass. The number of subtests is not an extra test-method count. The runtime-negative tests intentionally violate the static API; for static checking extract only the production definitions and valid usage into a separate positive fixture rather than suppressing errors in the test suite. `validate_score` advertises an int to typed clients while checking dynamic callers at runtime. At an untyped data boundary, parse or validate raw `object` values before passing them onward (M11.09).

### 7.3 Trace and extend

Trace `Threshold(70)(70, inclusive=False)`: construction validates 70; the hook binds score 70 and mode False; score validation succeeds; bool validation succeeds; the strict comparison yields False; configuration is still 70. Trace `Threshold(70)(True)`: construction succeeds, call validation rejects bool before comparison, configuration remains intact. Explain why `isinstance(True, int)` would accept an input that this deliberately narrower domain forbids.

Hand-write the implementation; run all tests; change the inclusive comparison to `>` and observe a failure; restore it. Then independently add tests for invalid mode `None`, all legal limits, and failure precedence when both score and mode are invalid. Hints: write the expected truth table before coding; separate policy from validation; compare the pre- and post-call limit. No extra library is required. The bounded input makes validation and comparison constant work for this declared domain. The consumer costs linear time in number of scores and may store a linear-size result. Never use real customer scores. Deliver a scratch script, exact interpreter version, expected and actual outcomes, failure evidence, and a short explanation of why immutable configuration is useful here. Acceptance: all T01–T10, independent extension and oral defense; no claims of deep immutability or general thread safety.

## 8. Guided lab B — explicitly stateful bounded running mean

**Difficulty:** intermediate/advanced within scope. **Prerequisites:** lab A, M02 numbers and fractions orientation, M10 state ownership, M06 exceptions. **Objective:** model sequential state transitions, aliases and failure preservation. Use standard library `fractions.Fraction` and `unittest` on Python 3.13. This is an educational local accumulator, not an ML metric framework, concurrency primitive or streaming service.

### 8.1 Contract and design

A running mean is sum divided by number of accepted samples. For example, after samples 2, 4, -3 the totals are 2, 6, 3; counts 1, 2, 3; means 2, 3, 1. A bounded capacity prevents unbounded count and sum growth for this exercise. Constructor capacity is exact int 1–1000; samples are exact ints -100–100. Wrong type (including bool or integer subclasses) raises TypeError; out-of-domain integer raises ValueError. When already full, a valid sample raises OverflowError; invalid samples are rejected first. Successful invocation updates state and returns the exact mean as a Fraction. `snapshot()` returns `(count, total)` as an immutable tuple. `reset()` sets both to zero and returns None. Capacity remains unchanged. A reset before any call is legal. A new instance always begins at `(0,0)`.

For count `n`, total `s`, capacity `c`, the invariant is `0 <= n <= c`, `-100*n <= s <= 100*n`, and if `n == 0` then `s == 0`. Validate before committing. Compute the return value before mutating state so an ordinary calculation failure does not leave an accepted update without a result. This provides sequential failure preservation for documented invalid input and capacity failures, not a transaction guarantee under arbitrary interrupts, concurrent mutation, memory exhaustion or unauthorized field changes.

| Transition | Precondition | Postcondition | Return |
|---|---|---|---|
| Construct | capacity valid | `(0,0)` | instance |
| Invoke with x | valid x and n<c | `(n+1,s+x)` | Fraction(s+x,n+1) |
| Invalid invocation | invalid x | unchanged | exception |
| Full invocation | valid x, n=c | unchanged | OverflowError |
| Reset | any valid state | `(0,0)` | None |
| Snapshot | any valid state | unchanged | tuple copy of scalar references |

### 8.2 Block 13 — runnable implementation and tests

```python
from fractions import Fraction
import unittest


class RunningMean:
    def __init__(self, capacity: int = 1000) -> None:
        if type(capacity) is not int:
            raise TypeError("capacity must be an exact int")
        if not 1 <= capacity <= 1000:
            raise ValueError("capacity must be in [1, 1000]")
        self._capacity = capacity
        self._count = 0
        self._total = 0

    def __call__(self, sample: int, /) -> Fraction:
        if type(sample) is not int:
            raise TypeError("sample must be an exact int")
        if not -100 <= sample <= 100:
            raise ValueError("sample must be in [-100, 100]")
        if self._count == self._capacity:
            raise OverflowError("sample capacity exhausted")
        next_count = self._count + 1
        next_total = self._total + sample
        result = Fraction(next_total, next_count)
        self._count, self._total = next_count, next_total
        return result

    def snapshot(self) -> tuple[int, int]:
        return self._count, self._total

    def reset(self) -> None:
        self._count, self._total = 0, 0


class RunningMeanTests(unittest.TestCase):
    def test_initial_state(self) -> None:
        self.assertEqual(RunningMean().snapshot(), (0, 0))

    def test_sequence(self) -> None:
        mean = RunningMean()
        self.assertEqual(mean(2), Fraction(2, 1))
        self.assertEqual(mean(3), Fraction(5, 2))
        self.assertEqual(mean(-2), Fraction(1, 1))
        self.assertEqual(mean.snapshot(), (3, 3))

    def test_extremes(self) -> None:
        mean = RunningMean(2)
        self.assertEqual(mean(-100), Fraction(-100, 1))
        self.assertEqual(mean(100), Fraction(0, 1))

    def test_independent_instances_and_alias(self) -> None:
        a, b = RunningMean(), RunningMean()
        alias = a
        a(4)
        self.assertEqual(alias(2), Fraction(3, 1))
        self.assertEqual(a.snapshot(), (2, 6))
        self.assertEqual(b.snapshot(), (0, 0))

    def test_invalid_capacity(self) -> None:
        for value in (False, 1.0, "1", None):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    RunningMean(value)  # runtime-negative test
        for value in (0, -1, 1001):
            with self.assertRaises(ValueError):
                RunningMean(value)

    def test_invalid_sample_preserves_state(self) -> None:
        mean = RunningMean(2)
        mean(3)
        class IntChild(int):
            pass
        for value in (True, 1.5, "1", None, IntChild(1)):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    mean(value)  # runtime-negative test
                self.assertEqual(mean.snapshot(), (1, 3))
        for value in (-101, 101):
            with self.assertRaises(ValueError):
                mean(value)
            self.assertEqual(mean.snapshot(), (1, 3))

    def test_capacity_and_precedence(self) -> None:
        mean = RunningMean(1)
        mean(3)
        with self.assertRaises(OverflowError):
            mean(2)
        with self.assertRaises(ValueError):
            mean(101)
        self.assertEqual(mean.snapshot(), (1, 3))

    def test_reset(self) -> None:
        mean = RunningMean(1)
        mean(3)
        self.assertIsNone(mean.reset())
        self.assertEqual(mean.snapshot(), (0, 0))
        self.assertEqual(mean(9), Fraction(9, 1))
        with self.assertRaises(OverflowError):
            mean(1)

    def test_snapshot_not_live_state(self) -> None:
        mean = RunningMean()
        old = mean.snapshot()
        mean(3)
        self.assertEqual(old, (0, 0))


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Expected result: nine unit tests pass. `Fraction` accepts an integer numerator and nonzero integer denominator; it represents the reduced exact rational result rather than a rounded binary floating-point approximation. The algorithm guarantees a positive denominator before the call. The underscore attributes are non-public by convention, not protected against arbitrary code. We deliberately do not expose setters. Detailed numeric APIs and property design belong to M14 and 13.06. As with lab A, run positive type-checking fixtures separately from runtime-negative tests.

### 8.3 Trace and independent modification

| Input | Before | After | Result |
|---|---|---|---|
| construct(2) | absent | (0,0) | instance |
| call(2) | (0,0) | (1,2) | 2 |
| call(True) | (1,2) | unchanged | TypeError |
| call(3) | (1,2) | (2,5) | 5/2 |
| call(9) | (2,5) | unchanged | OverflowError |
| reset() | (2,5) | (0,0) | None |

Introduce an incorrect update that increments count before validation, then demonstrate that the unchanged suite detects it. Restore the original. Independently add a test that fills capacity 1000 using bounded samples; verify total 100000 and mean 100, then capacity rejection. Add a test for reset on an empty instance. Hints: take a snapshot before the operation; compare independent expected total; distinguish call count from accepted samples. Complexity: fixed number of state variables and no history retained, O(1) auxiliary state relative to sample count under the bounds; processing n accepted samples uses O(n) calls. Without numeric bounds, Python integer bit length and Fraction reduction costs matter. No timing or memory-size guarantee follows from these statements. Deliver scratch implementation, tests, state table, a defect and repair diff, and an explanation of the non-idempotent retry risk. Acceptance: all documented transitions, nine guided tests plus independent tests, no state leak across instances. No external resources are acquired; remove scratch files only when finished.

## 9. Engineering applications and design trade-offs

### 9.1 Industry patterns, within this lesson's scope

| Domain | Natural callable | Design considerations |
|---|---|---|
| Software/backend | Configured validation policy, routing predicate | Explicit errors, narrow input domain, no hidden I/O. |
| Data engineering | Configured record transform | Document schema, avoid mutable cross-batch history, make failure policy clear. |
| ML engineering | Feature normalization transform with fixed parameters | Separate fitting from transformation; do not update fitted parameters during evaluation unless explicit. |
| MLOps | Offline acceptance predicate or metric accumulator | Immutable thresholds, reset metric state per evaluation; report rejected samples. |
| Generative AI | Local response-length policy or synthetic cost estimate transform | No model/API call hidden inside a cheap predicate; explicit token and cost units. |
| Agent engineering | Deterministic local tool-input validator | Calling behavior does not establish permissions; enforce tool allowlists separately. |
| DevOps/SRE | Local threshold checker for synthetic monitoring values | Avoid hidden side effects; distinguish classification from alert delivery. |
| AI infrastructure | Configured batch-size or admission policy | State ownership, capacity constraints, concurrency and distributed correctness handled in owning modules. |

These are illustrative architectural roles, not claims that real frameworks have identical APIs. A model class may be callable, but its framework may execute hooks, device-specific code or costly computations around its forward path. Do not assume a custom `__call__` reproduces a framework's full dispatch semantics. Those APIs belong to the ML disciplines.

### 9.2 Decision procedure

1. Write the operation contract in plain language and choose a descriptive function or method.
2. Identify state: explicit inputs, fixed configuration, evolving state, external collaborators. If none, prefer a function.
3. If only a few parameters need binding, compare closure or partial; choose a class when named lifecycle or configuration operations are justified.
4. Define a narrow callable interface only if there is a consumer that benefits. Avoid a protocol with attributes that callers do not need.
5. Decide whether invocation is cheap or effectful; document expensive operations or choose an explicit method name.
6. Specify ownership, reset semantics, failure preservation, repeated-call behavior and concurrency assumptions before implementation.
7. Test the consumer with alternate implementations and test each implementation against the behavioral contract. Optimize only after measurement.

A class that exposes `__call__`, `reset`, `snapshot` and `configure` should have a coherent reason for each operation. Adding a call hook to every class obscures intent. For operations with several equally important actions, named methods make call sites easier to review. Stateful objects with hidden effects can break memoization, reproducible tests and replay. If a consumer may retry, decide whether the operation must be idempotent or whether duplicate effects are acceptable. Do not silently retry on every exception.

### 9.3 Cost and lifetime model

If a callable retains k configuration items or a captured array of size k, its retained data can be O(k). Both closures and partials may keep referenced objects alive; callable classes do the same through attributes. Creating many configured instances can retain substantial data even when each call is cheap. A streaming consumer's memory depends on retained state, its input source and output materialization, not solely on the call hook. A callable accumulating every sample has O(n) retained history; lab B retains two bounded integers instead. A threshold call has constant arithmetic/comparison work under its bounds. `select` visits n items, using O(n) time if the predicate is bounded work, and O(m) output space for m retained items. With a callback of cost C_i for item i, total work includes the sum of C_i; assuming O(1) for arbitrary callable objects is unjustified.

No universal dispatch speed ranking among functions, closures, partials and instances is asserted. Measure using representative inputs, warmup and repeated trials in M21 if needed. Record interpreter/build/version and do not equate a CPython observation with language law.

### 9.4 Trust and resource boundaries

A callback is executable behavior. Never invoke a callable from untrusted code, dynamic imports, untrusted serialized input or an arbitrary user-supplied string. An allowlist mapping approved policy names to trusted constructors is different from evaluating the supplied text. `callable` and typing checks do not sandbox execution, enforce authorization or prevent access to secrets. Use synthetic records, bounded loops and no credentials in logs. Validate input before state mutation, avoid logging raw sensitive arguments and prefer explicit resource acquisition/cleanup using M12 context managers rather than relying on object destruction. All required exercises use in-memory resources only. Do not add a network call to test the interface.

## 10. Systematic debugging and code review

| Symptom | Likely cause | Diagnostic / correction |
|---|---|---|
| `'X' object is not callable` | Missing type-level call hook or accidentally replaced callable name | Inspect `type`, `callable` and where the name was rebound; restore a proper interface. |
| `callable(obj)` is True yet invocation fails | Incorrect arguments, missing kw-only parameter, abstract class or internal error | Inspect supported signature; bind arguments; read complete traceback, not just exception type. |
| Direct `obj.__call__()` differs from `obj()` | Instance shadowing or lookup behavior | Inspect `vars(obj)` for ordinary instances and class definition; remove dynamic patch. |
| Return is None | Missing return, or a mutating operation was not meant to return data | Check documented contract and all branches. |
| Second call unexpectedly changes output | Mutable working state or configuration | Trace snapshot/aliases; decide whether state belongs to each call or the object. |
| Two policies share history | Mutable class attribute, shared default or collaborator | Construct separately, compare identity and test isolated state. |
| Static checker rejects keyword argument | Interface does not advertise keyword or implementation cannot accept it | Use a callback protocol with precise signature; avoid casts to hide mismatch. |
| Runtime check passes but result invalid | Presence check only; annotations not enforced | Test actual behavior and validate data at the boundary. |
| Test passes alone, fails in suite | Shared fixture or order-dependent state | Fresh instance per test; avoid test order dependence. |
| Retry counts same sample twice | Non-idempotent call | Define retry/deduplication policy at the owning workflow boundary. |

### 10.1 Refactoring exercise — from hidden shared state to owned configuration

**Block 14 — reproduce an actual state leak and repair it.**

```python
class SharedHistory:
    history: list[int] = []  # intentional defect
    def __call__(self, value: int) -> int:
        self.history.append(value)
        return len(self.history)

class OwnedHistory:
    def __init__(self) -> None:
        self.history: list[int] = []
    def __call__(self, value: int) -> int:
        self.history.append(value)
        return len(self.history)

bad_a, bad_b = SharedHistory(), SharedHistory()
print(bad_a(1), bad_b(2), bad_a.history is bad_b.history)
good_a, good_b = OwnedHistory(), OwnedHistory()
print(good_a(1), good_b(2), good_a.history is good_b.history)
```

Expected output:

```text
1 2 True
1 1 False
```

The corrected design deliberately changes incorrect cross-instance behavior to the intended per-instance contract. This is a bug fix, not a behavior-preserving refactoring relative to every observed behavior. If existing consumers intentionally relied on shared history, a migration decision would be required. The corrected history still grows unboundedly if used indefinitely; for count-only requirements, store a count instead. This demonstration uses only two synthetic values. Independently write a characterization test for the intended behavior, reproduce the defect, change only state placement, then rerun all tests. Do not delete the test to make the implementation appear correct.

### 10.2 Review checklist

Check that constructor and invocation roles are clear; callable argument kinds are documented; config and working state ownership are explicit; mutable defaults are avoided; all validation is before documented state changes; input types and semantic constraints are distinct; errors propagate rather than being hidden; return values have the right type; stateful callbacks are not used where a pure predicate is expected; no unexpected I/O or unbounded retention occurs; alternative implementation choices are documented; tests exercise boundaries, aliases and failure preservation. A reviewer should be able to explain each state variable and each special method. If not, simplify the implementation.

## 11. Independent programming exercises (no complete solutions)

All exercises use Python 3.13, standard library, synthetic data, local scratch scripts and normal execution mode. No packages, network, credentials or real records. Start by writing a contract and expected values, then implement and test; use the common evidence template in §14. Run static positive fixtures if your M11 checker is available; record missing verification otherwise. Invalid runtime tests belong separately from checker-positive examples. Close any resources you explicitly acquire; no file handles are needed for required solutions. Do not copy the guided implementations verbatim. Use graduated hints only after a genuine attempt.

### E1 — Configured text prefix checker (foundational/intermediate)

**Purpose:** select a suitable representation for fixed configuration and implement a callable with a clear string contract. **Prerequisites:** §§2–4, M02 strings, M06 validation. Build a callable `PrefixCheck` configured with a nonempty exact str prefix of at most 16 characters; input must be exact str of at most 64 characters, empty allowed. Check case-sensitive prefix matching; return bool. Reject wrong types with TypeError and size violations with ValueError; no state change. Example prefix `ml-`: `ml-job` → True, `ML-job` → False, empty → False. Provide a plain function alternative and justify class vs function. Decide and document the public configuration mutation policy (must not allow invalid configuration via supported API). Decompose validation, construction, operation and tests. Hints: first write a two-argument function; then store config; finally express the one-argument callable. Test minimum/maximum length, empty prefix, empty input, wrong types, repeated calls and independent configs. Reason about string comparison cost relative to prefix length and the bounded domain. Deliver both alternatives, test results and a short design decision. Acceptance: expected examples, boundary and failure tests pass, no unintended shared state, explain call binding without AI.

### E2 — Keyword-aware score adapter (intermediate)

**Purpose:** design a structural callback contract and substitute independently implemented policies. **Prerequisites:** §6, M11 protocols. Define a protocol for `score(value: int, /, *, adjustment: int = 0) -> int` expressed as `__call__`. Implement a configured multiplier accepting exact integer factor 1–5, input value -10–10 and adjustment -3–3. Wrong types raise TypeError, out-of-domain values ValueError; result is factor*value+adjustment. Implement a plain identity-plus-adjustment function with the same input rules. A consumer calls each using `adjustment=2`. For value 3 and factor 4 expect 14; identity expect 5. Both implementations must be effect-free for supported operations. Hints: write caller first, then protocol; test keyword omission and incorrect keyword; build separate incompatible fixture with renamed keyword. Verify argument binding, constructor bounds, mode defaults, runtime validation, result type and both implementations. Complexity under bounds O(1) per call. Deliver consumer, two implementations, tests, expected negative checker case and actual checker evidence if available. Acceptance: both valid implementations work; incompatible call shape is rejected; explain why runtime protocol membership alone does not prove correctness.

### E3 — Bounded acceptance counter (advanced within lesson)

**Purpose:** design evolving callable state without retaining history. **Prerequisites:** §§5,8; M10 state. Build a callable with fixed capacity 1–100 and an injected trusted predicate `Callable[[int], bool]`. It accepts exact ints 0–100, rejects wrong types with TypeError and range violations with ValueError. For each valid invocation below capacity, call predicate exactly once, require actual bool, and increment processed and accepted counters only after a valid result; return that bool. At capacity, valid input raises OverflowError without invoking predicate. Validation errors occur before capacity checks. Predicate exceptions propagate and the counter's own state is unchanged; cannot roll back collaborator side effects, so the supported collaborator contract is pure/non-reentrant. Provide a snapshot `(processed, accepted)` and reset. With an even predicate, inputs 2,3,4 produce True,False,True and snapshot (3,2). Invariant `0<=accepted<=processed<=capacity`. Hints: table of transitions; test with a locally defined deterministic recording test double solely to observe invocation count; snapshot before invalid call; compute next state before committing. Tests: both outcomes, capacity, invalid input, wrong result type, collaborator exception, reset, aliases and independent owners. O(1) bounded counter state excluding collaborator; invocation cost includes predicate. Deliver contract, implementation, tests and review note on rollback limits. Acceptance: all transitions and call-count expectations verified with an independent oracle. Do not claim thread safety or automatic exactly-once processing.

### E4 — Simplify an overengineered callback (intermediate/advanced)

**Purpose:** evaluate whether a callable class is justified. **Prerequisites:** §§4,9–10; M10.12. A class `Offset` stores no history and always adds 2 to an exact int between -10 and 10. It also contains an unused global registry and three unnecessary layers of delegation. Design two minimal alternatives: plain function and configured partial or closure. Preserve the documented domain, returned int and error policy (TypeError wrong type, ValueError out-of-range). For -10,0,10 expect -8,2,12. Do not recreate the registry. Design tests before refactoring and explain which public contracts, including signature, need preservation versus which internals are irrelevant. Hints: isolate calculation from validation; if selecting partial, document bound keyword override policy or use a positional fixed interface. Compare state ownership and retained references, not speculative timing. Deliver baseline contract, tests, alternatives and design decision. Acceptance: independent tests confirm valid/invalid inputs; demonstrate one intentionally defective alternative and correction; defend why a class may be unnecessary. If you cannot preserve the public call shape, document the compatibility issue explicitly instead of calling it a transparent refactor.

## 12. Integrated mini-application — local evaluation policy runner

This practical problem transfers callable design to model evaluation without requiring ML models or API services. It is not an additional permanent curriculum project. The module's actual `Projects/01-custom-collection-and-equality-contract.md` remains unchanged. The runner consumes small synthetic records and an injected trusted predicate. It must not teach distributed orchestration or external provider integrations.

### 12.1 Requirements and architecture

Input: an ordinary list of at most 100 pairs `(record_id, score)`. Each ID is a nonempty exact str of at most 32 characters; score exact int 0–100. Require actual tuple of length 2 for each record and actual list for input; IDs unique (case-sensitive); invalid types/shapes TypeError, invalid values or duplicate IDs ValueError. Validate the complete bounded batch before invoking any policy. A policy accepts one positional int and returns actual bool; configuration threshold 70 in first run and 85 in second. Policy is trusted, pure and non-reentrant for this application. If a callback raises or returns wrong type, propagate exception (TypeError for non-bool result) and do not return a partial report. No external effects are owned by the runner. Do not promise rollback of a collaborator's internal effects; that violates the supported policy contract.

Output: ordered accepted ID list and two counts, total and accepted, e.g. `(accepted_ids, total, accepted_count)`. Empty batch gives `([],0,0)`. For `[('r1',69),('r2',70),('r3',85)]`, policy 70 gives `(['r2','r3'],3,2)`; policy 85 gives `(['r3'],3,1)`. Do not mutate input. Duplicate records reject before policy invocation. Do not sort or silently discard any input.

```text
synthetic batch --> validate all shapes, bounds, unique IDs
                              |
                              v
                       validated records
                              |
                    trusted policy(score)
                              |
                              v
                     local result builder
                              |
                              v
                      ordered final report
```

### 12.2 Implementation plan (independent)

1. Write a contract table and expected outputs from the examples, including invalid paths.
2. Define `Callable[[int], bool]` consumer type. Reuse the threshold behavior from lab A or hand-write a minimal equivalent with the same contract; compare a closure implementation.
3. Separate batch validation from policy execution. Use a bounded set of IDs to check duplicates. Build a fresh output list per run.
4. Run the policy only after all input validation succeeds. Explicitly reject non-bool results. Let implementation exceptions propagate rather than returning misleading partial success.
5. Test with independent expected values and a local recording test double. A test double may record calls for verification even though real supported policies are pure. Use a fresh test double each time.
6. Measure neither model accuracy nor throughput; this is an interface exercise. Complexity O(n) expected time for validation using bounded string keys and a hash set, plus sum of policy call costs; O(n) space for unique IDs and report (bounded n≤100). Worst-case hash lookup is not guaranteed O(1). If inputs were larger, batch prevalidation and streaming failure policies would need reconsideration.

| ID | Scenario | Required result |
|---|---|---|
| RUN-01 | Sample with threshold 70 | r2,r3 in order; counts 3,2 |
| RUN-02 | Sample with threshold 85 | r3; counts 3,1; first report unchanged |
| RUN-03 | Empty batch | No callbacks; empty result |
| RUN-04 | Wrong shape, invalid score, bool or duplicate ID | Error; no callbacks |
| RUN-05 | Policy returns truthy non-bool | TypeError; no report |
| RUN-06 | Policy raises on second record | Error propagates; no report returned |
| RUN-07 | 100 valid distinct records | Correct count and order; input unchanged |
| RUN-08 | 101 records | ValueError before callback |
| RUN-09 | Function and callable instance implementing same rule | Identical output and correct separate execution |

**Deliverables:** scratch implementation, tests for all acceptance IDs, brief design note comparing function/closure/class, validation and failure policies, checker evidence where available, exact Python version, execution commands and one deliberate defect caught by original tests. No complete solution is supplied. Do not proceed until you can independently explain the state graph and why full prevalidation differs from a streaming policy. The subsequent module project will use coherent collection contracts from earlier lessons; this problem demonstrates how a consumer can depend on behavior instead of concrete implementation.

## 13. Knowledge assessment — answer before running code

Use these as closed-notes questions first. Verify your answers by writing small experiments after committing predictions. Do not ask AI to provide complete independent solutions before attempting them.

1. What is a callable? Name four different categories of callable objects.
2. What is the difference between `Threshold(70)` and `Threshold(70)(75)`?
3. Why does `callable(obj)` not guarantee success of `obj(3)`?
4. Draw the binding and invocation trace of `check(3)` in block 2.
5. Why can assigning `obj.__call__` change explicit calls but not implicit `obj()` for an ordinary instance?
6. Can an instance inherit `__call__`? What contract should an override preserve?
7. What are the roles of `/` and `*` in block 4?
8. What does `inspect.signature(...).bind(...)` verify and what does it not verify?
9. Compare a function, closure, partial and callable class for a configured threshold.
10. Can a partial's keyword-bound argument be overridden? Why does this matter?
11. Can a closure have evolving state? Explain the role of nonlocal.
12. What is the difference between an alias and a fresh callable instance?
13. Explain the class-level shared list defect and how to catch it with a two-instance test.
14. Why is a stateful callback unsuitable for some lazy filters or sorting keys?
15. What is the static meaning of `Callable[[int], bool]`? Does it perform runtime validation?
16. When is a callback protocol more useful than Callable? Explain keyword compatibility.
17. Why does a runtime-checkable protocol not verify behavioral correctness?
18. Which exceptions should the threshold raise for True and 101, and why?
19. Trace RunningMean through valid, invalid, full and reset transitions.
20. Why should the mean be computed before the state update? What failures are not covered by this guarantee?
21. Explain the time and retained-state complexity of the running mean compared with retaining a list of all samples.
22. Why is a callable object not automatically thread-safe or safe to execute? Give a design choice that avoids hidden effects.

For self-review, consult the relevant sections only after answering. A strong answer distinguishes documented semantics, observed behavior and design policy. The knowledge check is not sufficient without practical evidence.

## 14. Mastery gate, reproducibility and evidence

| Gate | Required independent evidence | Blocking condition |
|---|---|---|
| G1 — semantics | Trace construction vs invocation, bound method, and implicit/explicit lookup on a new example. | Cannot distinguish class call, instance call or lookup. |
| G2 — alternatives | Implement a function, closure and callable instance for an unseen policy; defend the simplest choice. | Cannot explain configuration and state ownership. |
| G3 — interfaces | Write a Callable consumer and callback protocol; show a valid and invalid interface. Record checker outcomes if available. | Runtime checks treated as full verification; required checker evidence missing remains pending. |
| G4 — validation | Pass normal/boundary/wrong-type tests and show invalid state is not committed. | Any critical validation or failure-preservation test fails. |
| G5 — state | Demonstrate aliases, isolated instances, snapshot/reset and capacity invariants. | Shared state leak or incorrect accepted count. |
| G6 — engineering | Complete E1–E4 and RUN-01–09; explain complexity and safe trust boundary. | Incomplete acceptance or unbounded/unsafe operation. |
| G7 — independent defense | Introduce and detect a defect with unchanged tests; repair; implement a small variation without AI; explain every changed line. | Weakened tests, unsupported claims or inability to reproduce. |

Pass each critical requirement independently. A self-reported percentage is not evidence. If a gate fails, revisit the relevant section, implement the smallest correction, rerun all related tests and record the outcome. These are proposed lesson-level thresholds; module and stage completion still require their own gates. Do not mark the learner complete merely because this file exists. Missing checker availability is a documented verification limitation rather than an excuse to claim a static pass.

### 14.1 Evidence record to fill in

```text
Lesson: 13.07
Date:
Interpreter/version/build and operating system:
Dependencies and checker version (or unavailable):
Commands used:
Input fixtures and independently predicted outcomes:
Observed outputs and test results:
Positive static fixture and expected negative diagnostics:
Actual static outcomes / pending checks:
Object/reference and state-transition diagrams:
Deliberate defect, unchanged test that detects it, restored result:
Exercise E1–E4 and RUN-01–09 evidence:
Design decision: function vs closure vs partial vs callable class:
Constraints, security and ownership assumptions:
AI assistance used, independently reviewed changes and no-AI evidence:
Remaining failures, remediation and re-test status:
```

### 14.2 AI-assisted coding verification

Attempt independent implementation before using assistance. If an AI proposes a class, ask what state actually requires a class, what signature callers rely on, and whether the code mutates shared data. Read every line and compare against the specification. Write tests from the contract before accepting generated code; maintain independent expected values. Do not allow an agent to remove failing tests, replace assertions with mock-only checks, broaden exceptions, introduce blanket `Any` or casts, or claim checker/benchmark execution without actual evidence. Keep at least one holdout case you design yourself (for example invalid input at full capacity or two distinct callables sharing a collaborator). Run the original suite after corrections and a variation without assistance. Never execute commands or install dependencies just because generated code requests them. Review the code in a local sandbox, keep sensitive inputs out, and record exactly what was verified.

## 15. Summary and handoff

A callable class is a useful abstraction when a reusable operation needs configuration or explicit working state. `__call__` integrates instances with ordinary call expressions, but does not automatically confer valid signatures, purity, safe execution, correct typing or thread safety. Use ordinary functions for simple stateless work; select a closure or partial for small bound configurations; choose an instance when it makes ownership or lifecycle clearer. Prefer a narrow callable interface and a tested behavioral contract to clever syntax. Verify the caller, implementation, error behavior and state independently.

The next scheduled lesson is `08-abstract-base-classes-and-collections-abc.md` in the same subcategory, at 56/69 category and 07/20 module. It develops explicit ABC and collection contracts and compares them with structural protocols. File 06 (properties) follows it in the prerequisite-aware schedule. No filename or directory order is changed. Continue only after the relevant prerequisite and completion requirements are met.
