# 12.04 — Decorators

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `12-Iterators-Generators-Decorators-and-Context-Managers/`  
**Subcategory:** `SC02-Decorators-and-Signature-Preservation/`  
**File:** `04-decorators.md`  
**Category position:** 40/69 · **Module position:** 05/14  
**Learning baseline:** Python 3.13 · **Estimated study:** 4–6 hours, plus remediation if needed.

## 1. Purpose and learning outcomes

Imagine a program with twenty functions. You want to measure how long each takes, or record when a function succeeds or fails. Copying measurement code into every function mixes the actual work with observation. If the instrumentation changes, twenty implementations must change. A decorator lets you express a reusable transformation of a function at its definition boundary.

The goal is not to add `@` to every function. It is to understand functions as objects and design wrappers whose behavior remains predictable. The same reasoning applies to the instrumentation used around data-processing jobs, service handlers, validation libraries and model inference. A wrapper can also change semantics intentionally, so its contract must be explicit. A decorator that hides an expensive operation or silently catches a failure is often worse than a small ordinary function.

After completing this lesson, you should be able to independently:

- Distinguish a function object, a callable, a higher-order function, a closure, a wrapper, a decorator and a decorator factory.
- Explain `@` through ordinary function transformation and name binding, and distinguish definition, decoration and invocation time.
- Implement and trace wrappers that forward positional arguments, keyword arguments, return values and exceptions correctly.
- Configure wrappers using factories; predict evaluation, application and invocation order for stacked decorators.
- Implement bounded logging, duration measurement and explicitly scoped validation decorators; justify when a plain function is preferable.
- Distinguish timing a generator-producing call from measuring the work of consuming its output; respect iterator ownership.
- Write independent tests, introduce a defect, debug it, and explain the contract without AI assistance.

## 2. Prerequisites, dependencies and boundaries

This lesson builds on `04-Functions-Scope-and-Functional-Programming/` (first-class functions, higher-order functions, closures, `nonlocal`, argument binding), `06-Exceptions-Validation-and-Resource-Management/` (specific exceptions and `finally`), M10 class/method binding and M11 callable contracts, particularly `10-param-spec-and-typing-callable-interfaces.md`. Basic M09 unit testing and M07 logging usage are expected. The previous four authored M12 lessons establish iteration, deferred execution, delegation and cleanup. A decorator is not a concurrency mechanism or a substitute for a resource scope.

Before starting, write a function `add(a, b=1)`, assign it to a second name, pass the second name into another function, and demonstrate that both names refer to the same callable before rebinding one. Then implement a closure that adds a captured number and trace two independent closures. Explain why `try/finally` executes when a call raises, and why a call to a generator function normally does not execute its body yet. If you cannot explain any of these, revisit its owning lesson before continuing.

| Concept needed now | Where deeper study belongs |
|---|---|
| Metadata, `wraps`, introspection, static versus actual signatures | `05-decorator-functools-wraps-and-preserving-function-signatures.md` |
| `ParamSpec`, `Callable` | M11.10; application revisited in M12.05 |
| Context-manager implementation and resource composition | M12.06–07 |
| Generator cleanup and exceptions | M12.08; already introduced in the authoring sequence |
| General design patterns, dependency injection and public APIs | M16 |
| Concurrency, async wrappers and async generators | M19 and subsequent concurrency work |
| Class decorators, metaclasses and bytecode internals | M26–27 |
| Profiling, statistical benchmarking and operational observability | M21 and production disciplines |

The authoring order is 01 → 02 → 03 → 08 → 04 → 05 → 06 → 07. The category roadmap's prerequisite-aware study order is 01 → 02 → 03 → 06 → 07 → 08 → 04 → 05. Follow the latter for mastery, even if your files were delivered in the former order. Neither changes the directory tree. The next authored lesson is File 05. The module project will combine a lazy log stream with a timing decorator; this lesson teaches the decorator component, not that complete project.

## 3. Study workflow, environment and safety

For each example: predict output and event order on paper; hand-write the code; execute it; compare the observation; change one assumption; write an independently expected result; explain the mechanism. Do not copy the independent exercise answers from an AI system. Record failing observations as well as passes.

Use a supported patch release in the Python 3.13 series and an isolated local learning workspace. Check `python --version`; if needed, use `python -m venv .venv` in your own workspace and the activation instructions from M08. On Windows PowerShell the usual activation script is `.venv\Scripts\Activate.ps1` (follow your organization's policy; do not bypass security controls); POSIX shells use `source .venv/bin/activate`. No external packages are required for the runtime exercises. Every fenced Python demonstration is independently runnable unless explicitly identified as the guided implementation/test pair. Save scripts in a temporary exercise folder, not inside the frozen curriculum tree. Run ordinary examples without `-O`; illustrative assertions are verification, not validation.

Use only synthetic inputs and local CPU operations. Do not decorate a real payment, network, credential or production workflow. Do not log passwords, request bodies, prompts, authentication headers, model outputs or personally identifying data. Avoid arbitrary code from unknown repositories, paid APIs and real service dependencies. The experiments use at most a few calls or a tiny local iterator; stop if a modified example hangs or grows output unexpectedly. Close generators according to their ownership contracts and remove only your own temporary scripts after saving non-sensitive evidence. The lesson uses no background workers, network calls or external services.

## 4. First principles: a function is an object

A function definition creates a callable object when the definition statement executes. Its name is a reference to that object, not the object itself. A function can be assigned to a variable, stored in a collection, received as an argument, or returned from another function. Those are the properties meant by *first-class functions*.

A callable is any object that supports being called, such as a function, bound method or callable instance. A higher-order function takes a callable as an input and/or returns one as an output. A decorator is a callable that receives a function (in our scope) and returns the object that replaces its binding. Most of our decorators return another callable. A wrapper is a callable that adds behavior around another callable. Not every higher-order function is a decorator and not every decorator wraps: some register a function and return it unchanged, or replace it entirely. Replacing it with a noncallable is legal but generally unsuitable for a function-shaped public API.

### Demonstration 1 — Passing a function versus calling it

```python
def double(value: int) -> int:
    return value * 2


def apply(operation, value):
    return operation(value)

alias = double
assert alias is double
assert apply(alias, 5) == 10
print(callable(double), callable(double(5)))
```

Expected output: `True False`. The first expression inspects a function object; the second computes the integer `10` and inspects that value. `apply` receives the function, not the integer returned by calling it. If you accidentally use `apply(double(5), 5)`, the `operation(value)` line attempts to call an integer, producing `TypeError`. This distinction is the basis of decoration: pass `fn`, invoke `fn(...)` only when the wrapper is called unless the definition-time behavior is intentional.

## 5. Closures and the first wrapper

A closure is a function that uses bindings from an enclosing function scope. The inner function can retain access to those bindings after the outer function has returned. It does not automatically take an immutable snapshot of every outer variable. If a binding is changed, the closure observes the relevant binding when it runs; if the referenced object is mutable, changes to that object may be visible.

### Demonstration 2 — Independent captured configuration

```python
def make_multiplier(factor: int):
    def multiply(value: int) -> int:
        return factor * value
    return multiply

triple = make_multiplier(3)
quadruple = make_multiplier(4)
assert triple(5) == 15
assert quadruple(5) == 20
print(triple(2), quadruple(2))
```

Expected: `6 8`. Each outer call establishes its own `factor` binding. The returned functions refer to their respective environments. The local call has completed, but the captured bindings remain accessible as long as needed.

```text
triple ──> multiply function A ──> captured factor = 3
quadruple ──> multiply function B ──> captured factor = 4
```

### Demonstration 3 — A manually wrapped function

```python
def greet(name):
    return name


def announce(fn):
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs) + '!'
    return wrapper

original = greet
greet = announce(greet)
assert greet('A') == 'A!'
assert original('A') == 'A'
assert greet is not original
print(greet('Ada'))
```

Expected: `Ada!`. `announce` takes the original function, creates a new function capturing `fn`, and returns the new function. Assignment changes the name `greet`; it does not edit the original function's code. `original` still points to the unmodified callable. This particular decorator intentionally changes the returned text; it is appropriate only for functions whose result supports that operation. It is not a generic transparent wrapper.

Trace:

| Step | Expression | Effect |
|---|---|---|
| 1 | `def greet...` | Bind a function object to `greet`. |
| 2 | `original = greet` | Preserve another reference. |
| 3 | `announce(greet)` | Create a wrapper with the original callable captured. |
| 4 | `greet = ...` | Rebind `greet` to the wrapper. |
| 5 | `greet('A')` | Enter wrapper; call captured original; append `!`; return. |

A wrapper retains references, not just source text. Avoid accidentally capturing large datasets, request objects, or secrets in long-lived decorated functions. The interpreter manages closure lifetime; deterministic file release still requires an explicit resource scope.

## 6. Decorator syntax and execution timing

Python offers a compact notation for placing function transformations alongside their definitions. A simple decorator expression is evaluated as the definition is executed, and its callable result receives the newly created function. The result of this application becomes the public binding.

### Demonstration 4 — The roadmap example

```python
def announce(fn):
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs) + '!'
    return wrapper

@announce
def greet(name):
    return name

assert greet('A') == 'A!'
print(greet('A'))
```

Expected: `A!`. Conceptually, `@announce` is like defining the function and then assigning `greet = announce(greet)`. This is a useful explanatory model, not a literal rewrite of every observable detail: Python does not first bind the undecorated function to its public name. With multiple decorators, evaluate their expressions before applying them, as shown in §9.

Distinguish three phases:

1. **Definition:** execute `def`, including the applicable definition-time expressions (such as default values); the function body does not run simply because it is defined.
2. **Decoration:** evaluate the decorator expressions and apply the resulting callables as part of executing that definition; the final object is bound to the name. Decorator code itself can run at this stage.
3. **Invocation:** the caller invokes the bound object. For a conventional function wrapper, its body calls the captured original and returns the result.

The phases are not three separate source statements; decoration is part of executing the definition. An import usually executes module-level definitions once per module execution, so decorator factories and applications there can run during import. A definition in a function or loop is executed again whenever control reaches it. Reloading or separate processes can execute definitions again. Do not interpret “runs once” as a system-wide lifetime guarantee.

### Demonstration 5 — Definition versus call

```python
events = []

def observe(fn):
    events.append('decorate')
    def wrapper(*args, **kwargs):
        events.append('enter')
        result = fn(*args, **kwargs)
        events.append('exit')
        return result
    return wrapper

@observe
def work():
    events.append('body')
    return 7

assert events == ['decorate']
assert work() == 7
assert work() == 7
assert events == ['decorate', 'enter', 'body', 'exit', 'enter', 'body', 'exit']
print(events)
```

The assertions distinguish the one executed definition from the two calls. The first wrapper records exit only on successful return; if `fn` raises, its final append is skipped. We will correct that for timing in §11. The list is deliberately tiny and local to this script; a real service must not accumulate every event in an unlimited list.

A common defect is `return fn()` in `observe` rather than `return wrapper`. That invokes the original prematurely, perhaps before application configuration exists, and may replace the public name with an integer or `None`. Another defect is to forget the final `return wrapper`, leaving the decorated name bound to `None`. Diagnose by examining whether the decorated name is callable and whether the body was executed before the first intended call.

## 7. Forwarding arguments and results

The wrapper is a function with its own parameter binding. `*args` gathers extra positional arguments into a tuple; `**kwargs` gathers extra keyword arguments into a dictionary. At the call site, `fn(*args, **kwargs)` unpacks those values into the original callable's call. The original function still applies its own argument rules and default values.

| Syntax in wrapper definition | Syntax at call site | Purpose |
|---|---|---|
| `*args` | `*args` | Collect, then expand positional arguments. |
| `**kwargs` | `**kwargs` | Collect, then expand keyword arguments. |
| `return result` | — | Preserve the returned value, including `None` or the same object. |

Do not use `fn(args, kwargs)` unless the wrapped contract specifically expects a tuple and dictionary as two values. Do not mutate a forwarded argument merely to make the decorator simpler. Passing objects forwards their references; the wrapper does not clone them. Original argument binding may still reject a missing required parameter, excess positionals, invalid keyword or duplicate assignment. A generic wrapper may enter and perform observation before that original binding error is detected. It therefore cannot promise identical failure timing or identical stack traces.

### Demonstration 6 — Positional-only, defaults and keyword-only

```python
def forward(fn):
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper

@forward
def fee(amount, /, units=1, *, surcharge=0):
    return amount * units + surcharge

assert fee(5) == 5
assert fee(5, 3, surcharge=2) == 17
assert fee(5, units=3, surcharge=2) == 17
try:
    fee(amount=5)
except TypeError:
    print('positional-only rule enforced')
else:
    raise AssertionError('expected TypeError')
```

The slash marks positional-only parameters; the star before `surcharge` marks keyword-only parameters. The wrapper receives the call, then `fee`'s original parameter layout decides validity. Do not test the exact interpreter error wording because it can differ across implementations and versions. Test the type of the exception and the relevant behavioral effect.

### 7.1 Method forwarding (M10 bridge)

An ordinary function wrapper stored as a class attribute still participates in normal instance-method binding. `self` arrives as the first positional argument, so `*args` can carry it to the captured unbound function. Do not inject a second `self`. This works for ordinary Python functions; descriptors such as `classmethod` and `staticmethod` have different binding behavior, and the order in which a decorator encounters them matters. Do not assume arbitrary descriptors or callable objects behave like plain functions.

```python
from functools import wraps

def observe(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper

class Meter:
    def __init__(self, factor):
        self.factor = factor

    @observe
    def scale(self, value, *, offset=0):
        return self.factor * value + offset

first, second = Meter(2), Meter(3)
assert first.scale(5, offset=1) == 11
assert second.scale(5, offset=1) == 16
assert Meter.scale(first, 5) == 10
print('method binding preserved for an ordinary wrapper')
```

The two instances have separate state. The wrapper belongs to the class, and each bound invocation receives the relevant receiver. Do not capture a particular receiver at class-definition time. Review M10.02 and M10.04 if the explicit `Meter.scale(first, 5)` call is unclear. Advanced descriptor mechanics remain in M13.11.

### Demonstration 7 — Preserve object identity and legitimate `None`

```python
def forward(fn):
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper

@forward
def identity(value):
    return value

record = {'latency_ms': 0}
assert identity(record) is record
assert identity(None) is None
assert identity(0) == 0
assert identity(False) is False
print('return contract preserved')
```

Do not use `return result or fallback` in a transparent wrapper. Valid falsy values such as zero, empty lists, `False` and `None` can have distinct meanings. Preserving identity does not mean a decorator can never transform a result; it means transformation must be a documented choice, not an accidental truthiness check.

## 8. Decorator factories and captured state

A decorator factory is a function that receives configuration and returns a decorator. There are three function layers: the factory captures configuration; the decorator captures the target callable; the wrapper handles each invocation. The common confusion is to call the decorator factory without applying its result, or to omit the factory parentheses when configuration is required.

### Demonstration 8 — Configure before decoration

```python
def add_suffix(suffix: str):
    def decorate(fn):
        def wrapper(*args, **kwargs):
            return fn(*args, **kwargs) + suffix
        return wrapper
    return decorate

@add_suffix(' ms')
def describe(value):
    return str(value)

@add_suffix(' items')
def count_label(value):
    return str(value)

assert describe(12) == '12 ms'
assert count_label(3) == '3 items'
print(describe(12), count_label(3))
```

Expected: `12 ms 3 items`. The conceptual expansion is `describe = add_suffix(' ms')(describe)` with the definition-time binding caveat from §6. The factory returns `decorate`, not `wrapper`; the decorator returns the wrapper, not the result of calling it.

```text
add_suffix(' ms') -> decorate  [captures suffix]
decorate(original) -> wrapper [captures original and uses suffix]
wrapper(12) -> original(12) -> '12' -> '12 ms'
```

Validate fixed configuration at factory time when possible, rather than failing unexpectedly on the first live call. If you capture a mutable configuration object, document whether callers can modify it and whether updates affect existing wrappers. Prefer simple immutable values for stable configuration.

### Demonstration 9 — A stateful closure

```python
def count_calls(fn):
    calls = 0
    def wrapper(*args, **kwargs):
        nonlocal calls
        calls += 1
        return calls, fn(*args, **kwargs)
    return wrapper

@count_calls
def a():
    return 'a'

@count_calls
def b():
    return 'b'

assert a() == (1, 'a')
assert a() == (2, 'a')
assert b() == (1, 'b')
print('independent wrapper state')
```

This illustrative decorator changes the return shape and counts attempted calls, not only successes. The counter is per application of the decorator because each application creates a closure. `nonlocal` rebinds the enclosing variable. A mutable global counter would couple otherwise independent wrappers. This example provides no atomicity guarantee under threads or concurrent processes; a separate concurrency lesson owns synchronization. For a public instrumentation decorator, prefer reporting the count without changing the function's return type.

### Guided activity G01 — Trace and modify a factory

**Level:** foundation; **prerequisites:** §§4–8 and M04. **Goal:** implement a configured text decorator with clear definition-time behavior. Use Demonstration 8, then add explicit validation rejecting a non-string suffix at factory time with `TypeError`. Keep a suffix that is an empty string valid. Draw the references for two independently decorated functions and predict their outputs before running. Use a separate local script and no dependencies.

Inputs: strings `'!'`, `''`, `' ms'`, and an invalid integer `5`; the target returns text. Expected: unchanged text for empty suffix; `12 ms` for `' ms'`; invalid config rejected even before the target runs. Add a target that raises `ValueError('bad')` and verify the same error reaches the caller, not a placeholder string. Do not attempt to make every arbitrary callable compatible: state the text-returning contract. For this toy fixed-length text, wrapper time is dominated by target plus string concatenation; concatenation copies characters proportional to combined length. Avoid unlimited string accumulation. No resources are acquired; clean up your temporary script. Deliver the modified function, a trace, test observations for both independent instances, and a short explanation of why the factory and wrapper have different responsibilities. Pass only when all stated cases hold and you can rebuild it without the example open.

## 9. Stacking: evaluation, application and invocation are different

Stacking decorators creates nested transformations, not simultaneous execution. Consider `@outer` above `@inner`. The expressions are evaluated in source order (top to bottom); application to the newly defined function starts with the innermost decorator. If both decorators return wrappers that call their captured targets, the outer wrapper runs first at invocation and the inner wrapper runs next. The inner finishes before the outer on a successful call. This description assumes ordinary cooperating wrappers; a decorator can instead return an object that skips the target, changes its arguments or executes it several times.

### Demonstration 10 — Trace all three orders

```python
events = []

def trace(label):
    events.append(f'factory:{label}')
    def decorate(fn):
        events.append(f'apply:{label}')
        def wrapper(*args, **kwargs):
            events.append(f'enter:{label}')
            try:
                return fn(*args, **kwargs)
            finally:
                events.append(f'exit:{label}')
        return wrapper
    return decorate

@trace('outer')
@trace('inner')
def task():
    events.append('body')
    return 4

assert events == ['factory:outer', 'factory:inner', 'apply:inner', 'apply:outer']
assert task() == 4
assert events == [
    'factory:outer', 'factory:inner', 'apply:inner', 'apply:outer',
    'enter:outer', 'enter:inner', 'body', 'exit:inner', 'exit:outer',
]
print('\n'.join(events))
```

Expected events are listed in the assertion. Conceptual expansion: evaluate the factory expressions into temporary callables `d_outer`, `d_inner`; create the original function object; apply `d_inner(original)`; apply `d_outer(the_inner_result)`; bind `task` to the final result. An ordinary assignment such as `task = trace('outer')(trace('inner')(task))` illustrates nesting but would already have bound the original name. The event trace gives the more precise model.

```text
caller
  -> outer wrapper enter
      -> inner wrapper enter
          -> original task
      <- inner wrapper exit
  <- outer wrapper exit
caller receives return value or exception
```

Order affects meaning. Timing outside validation includes time spent validating and may observe rejected calls; timing inside validation sees only calls accepted by the outer validator. Logging outside an authorization check can leak metadata about rejected requests; logging inside might omit those attempts. Decide explicitly which events are required and which data is safe. This lesson does not implement authentication, retry, caching or framework middleware; these comparisons explain why changing decorator order is a behavioral change.

## 10. Exception propagation and failure contracts

A transparent wrapper normally calls its target once and allows errors to propagate. Exceptions are control flow; catching them without a deliberate recovery policy can convert a failure into apparent success. `try/finally` supports work that must occur after the attempt, regardless of return or exception. If cleanup or reporting itself raises, it can replace the pending outcome. An unconditional `return` in `finally` can discard the original exception or result. Avoid both patterns unless an explicit contract requires them.

### Demonstration 11 — Preserve the original exception

```python
events = []

def observe(fn):
    def wrapper(*args, **kwargs):
        events.append('enter')
        try:
            return fn(*args, **kwargs)
        finally:
            events.append('exit')
    return wrapper

failure = ValueError('invalid sample')

@observe
def reject():
    raise failure

try:
    reject()
except ValueError as exc:
    assert exc is failure
else:
    raise AssertionError('failure was lost')
assert events == ['enter', 'exit']
print('same exception propagated')
```

The test checks the very same exception object, not merely a similar message. The traceback includes the wrapper frame, which is expected. The demonstration assumes the list appends complete successfully. A robust production reporting strategy must decide how it handles sink failures, and whether the business outcome or reporting guarantee is more important.

Use a bare `raise` in an `except` block when re-raising the caught failure; do not replace it with a generic exception or reconstruct it unnecessarily. Do not catch `BaseException` indiscriminately: `KeyboardInterrupt`, `SystemExit` and generator termination are not ordinary business failures. If you use `except Exception` to contain a reporting failure, scope it only around that reporting call, not the business function. For a mandatory audit (for example, policy-controlled recording before a regulated operation), silently continuing may be unacceptable. That requires a different designed contract and review, not a blanket rule that logging always succeeds or always fails open.

### Demonstration 12 — Reproduce a reporting failure that masks business failure

```python
def broken_observer(fn):
    def wrapper():
        try:
            return fn()
        finally:
            raise OSError('reporting failed')
    return wrapper

@broken_observer
def operation():
    raise ValueError('business failed')

try:
    operation()
except OSError as exc:
    assert isinstance(exc.__context__, ValueError)
    print('reporting error replaced the outward business error')
else:
    raise AssertionError('expected failure')
```

This is intentionally defective and uses synthetic exceptions only. It shows why a test that merely checks that some exception occurred is weak. Preserve error type, identity when appropriate, and the intended outcome. In a real program report failures separately when possible; never attempt to repair a broken reporter by recursively invoking it from its own failure handler.

## 11. Representative logging, timing and validation decorators

### 11.1 Logging — record a bounded event, not raw arguments

Logging is a side effect. A wrapper can record a stable operation label and outcome. Use the standard `logging` module for real integration rather than embedding a `print()` inside domain functions. The application owns logging configuration and handlers. The following small demo is a standalone script, not library configuration. It intentionally assumes the logger's calls succeed; §12 treats a failing instrumentation sink explicitly.

```python
import logging

logging.basicConfig(level=logging.INFO, format='%(message)s')
logger = logging.getLogger('lesson.decorator')

def log_calls(label):
    def decorate(fn):
        def wrapper(*args, **kwargs):
            logger.info('operation=%s start', label)
            try:
                result = fn(*args, **kwargs)
            except Exception:
                logger.info('operation=%s failed', label)
                raise
            logger.info('operation=%s returned', label)
            return result
        return wrapper
    return decorate

@log_calls('normalize')
def normalize(text):
    return text.strip().lower()

assert normalize(' A ') == 'a'
```

Expected on the configured logging stream: `operation=normalize start` then `operation=normalize returned`. Logging output generally goes to stderr under the usual basic configuration; don't assume it shares stdout. Log records contain a developer-chosen label rather than the raw text input. The `%s` form lets logging perform message formatting when it needs the formatted message; argument expressions still evaluate before the logging call. For expensive optional construction, guard it with `logger.isEnabledFor(...)`. A handler, formatter or custom logger can fail; the example intentionally exposes that limitation. It also does not record a failed event for `BaseException` subclasses. Do not use this code unchanged for mandatory audit or regulated workloads.

### 11.2 Timing — duration rather than wall-clock timestamp

Elapsed time is the difference between two readings of an appropriate clock. `time.monotonic_ns()` provides monotonic clock readings in integer nanoseconds; `time.perf_counter_ns()` provides a high-resolution counter suitable for elapsed-time measurement. Both are available from Python 3.7, and in the 3.13 CPython baseline the performance counter uses the same clock as `monotonic()`. The starting origin is unspecified, and the nanosecond unit does not imply nanosecond hardware resolution. Do not use calendar timestamps for elapsed duration: system clock adjustments can distort them. Elapsed time includes waiting and scheduling, not just CPU execution.

```python
from time import perf_counter_ns

def measure(fn):
    def wrapper(*args, **kwargs):
        start = perf_counter_ns()
        try:
            return fn(*args, **kwargs)
        finally:
            elapsed_ns = perf_counter_ns() - start
            print(f'elapsed_ns={elapsed_ns}')
    return wrapper

@measure
def total():
    return sum(range(100))

assert total() == 4950
```

Expected: a line `elapsed_ns=<nonnegative integer>` on this baseline; the actual number varies. The measured interval includes the call and wrapper overhead inside the clock boundaries; it excludes the subsequent printing. It is not a statistical benchmark. Even printing can fail or dominate fast workloads. Use the deterministic testing approach next rather than asserting `elapsed_ns > 1000` or comparing two single samples. Prefer aggregate measurements, sampling and bounded telemetry buffers in real services.

### 11.3 Validation — an intentional input contract

A validation decorator is a gate, not a transparent observer. It may reject a call before the target runs. Start with a deliberately narrow interface: one positional-only, nonnegative integer latency in milliseconds, excluding `bool` (because `bool` is a subclass of `int`). Do not silently coerce floats or strings. In this example the contract accepts built-in `int` values and rejects subclasses as well.

```python
from collections.abc import Callable
from typing import TypeVar

R = TypeVar('R')

def require_latency(fn: Callable[[int], R]) -> Callable[[int], R]:
    def wrapper(value: int, /) -> R:
        if type(value) is not int:
            raise TypeError('latency must be a built-in int')
        if value < 0:
            raise ValueError('latency must be nonnegative')
        return fn(value)
    return wrapper

@require_latency
def to_microseconds(value: int, /) -> int:
    return value * 1000

assert to_microseconds(0) == 0
assert to_microseconds(2) == 2000
try:
    to_microseconds(True)
except TypeError:
    print('bool rejected')
else:
    raise AssertionError('bool accepted')
```

The type annotation expresses a static callable relationship and does not enforce the runtime rule. Even a checker that accepts `bool` as an `int` cannot establish the business invariant. `type(value) is int` is intentional here; use `isinstance` where subclasses are permitted. `Callable[[int], R]` does not convey rich keyword or default contracts. The decorator is meant for one positional argument; do not apply it to methods with `self`, variadic APIs, or targets requiring keyword-only arguments. A function with multiple fields often reads better with an ordinary explicit parser/validator. Do not use `assert` to validate external data because optimized mode can remove assert statements.

## 12. Guided implementation G02 — Testable timing of a synchronous function

**Level:** intermediate to applied; **prerequisites:** M11.10, §§4–11, M06 and M09. **Goal:** build a reusable duration decorator with explicit failure and measurement semantics. This is the timing component for the later module project, not the completed project itself. Use standard library only, Python 3.13, an isolated local directory, and synthetic records. No external resources are acquired by this decorator.

### 12.1 Requirements and contract

`timed(label, *, emit, clock=monotonic_ns)` returns a decorator. `label` is a trusted, static, nonempty operation identifier of at most 48 ASCII letters, digits, underscores or hyphens. No input values, exception messages, or result contents are included in its telemetry. A clock returns monotonic integer readings in ns and must not raise (trusted dependency). An emitter receives `(label, status, elapsed_ns)`. It should be fast and bounded; the injected emitter in tests simply appends to a finite list. It is optional instrumentation, not durable audit. A normal `Exception` from the emitter is suppressed locally so the original return or exception remains observable; a `BaseException` is not suppressed and can replace the outcome. The decorator does not recover from a broken clock, forcibly interrupt a hanging emitter, promise event delivery or perform resource cleanup on behalf of the target.

Each invocation reads the clock before and after the target call, invokes the target exactly once with the supplied arguments, and returns the exact result or allows the original exception to propagate, assuming clock success and no `BaseException` from the emitter. Status is `'returned'` if the call returned normally (including `None` or a generator object); otherwise `'raised'`. Invalid original arguments can be observed as failed attempts even when the target body did not start. The label is validated during factory execution, not each invocation. This wrapper is synchronous only. If the target returns an iterator, the interval ends when the iterator is returned, not when it is consumed.

| Input or situation | Expected |
|---|---|
| Label `'sum_latency'`, clock 100 then 140, target returns 5 | Return 5; one event `('sum_latency', 'returned', 40)` |
| Same clock, target raises a `ValueError` | Same exception reaches caller; one event with `'raised'` |
| Emitter raises ordinary `OSError` | Business return/error preserved; event delivery not guaranteed |
| Empty label or label with newline | Reject at configuration time |
| Target returns a generator | Event covers creation call only; no iteration forced |

### 12.2 Implementation

Create `timing_lab.py` in your temporary workspace. Use `ParamSpec` and `TypeVar` from M11.10 to describe the input and result relationships. `P` stands for the target's parameter specification, and `R` its result type. Use `@wraps(fn)` as a small metadata-preservation preview; it does not alter the actual `*args, **kwargs` parameter layout of this wrapper. The full distinction between metadata, introspection, static types and runtime argument binding belongs to File 05.

```python
# timing_lab.py
from collections.abc import Callable, Iterable
from functools import wraps
from time import monotonic_ns
from typing import ParamSpec, TypeVar

P = ParamSpec('P')
R = TypeVar('R')


def timed(
    label: str,
    *,
    emit: Callable[[str, str, int], None],
    clock: Callable[[], int] = monotonic_ns,
) -> Callable[[Callable[P, R]], Callable[P, R]]:
    if (
        not isinstance(label, str)
        or not 1 <= len(label) <= 48
        or not label.isascii()
        or not all(c.isalnum() or c in '_-' for c in label)
    ):
        raise ValueError('invalid operation label')

    def decorate(fn: Callable[P, R]) -> Callable[P, R]:
        @wraps(fn)
        def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
            start = clock()
            status = 'raised'
            try:
                result = fn(*args, **kwargs)
                status = 'returned'
                return result
            finally:
                elapsed = clock() - start
                try:
                    emit(label, status, elapsed)
                except Exception:
                    # Optional telemetry only; do not alter the business outcome.
                    pass
        return wrapper
    return decorate


def sum_latency(values: Iterable[int], /, *, limit_ms: int = 1000) -> int:
    """Sum values within an inclusive bound; borrow the input iterable."""
    if type(limit_ms) is not int:
        raise TypeError('limit_ms must be a built-in int')
    if limit_ms < 0:
        raise ValueError('limit_ms must be nonnegative')
    total = 0
    for value in values:
        if type(value) is not int:
            raise TypeError('latency must be a built-in int')
        if value < 0:
            raise ValueError('latency must be nonnegative')
        if value <= limit_ms:
            total += value
    return total


if __name__ == '__main__':
    readings = iter((100, 140))
    events: list[tuple[str, str, int]] = []

    def collect(label: str, status: str, elapsed: int) -> None:
        events.append((label, status, elapsed))

    measured = timed('sum_latency', emit=collect, clock=lambda: next(readings))(sum_latency)
    assert measured([0, 5, 8], limit_ms=5) == 5
    assert events == [('sum_latency', 'returned', 40)]
    print(events)
```

Run `python timing_lab.py`. Expected output: `[('sum_latency', 'returned', 40)]`. The number is a deterministic synthetic clock difference, not a real performance observation. For a real call, omit the `clock` argument and emit to an approved bounded logging or metrics interface. Do not store every event in a list in an unbounded worker. Do not label metrics using arbitrary request IDs or user strings: high-cardinality labels can exhaust telemetry budgets.

### 12.3 Execution trace and responsibilities

| Step | State | Explanation |
|---|---|---|
| 1 | Factory checks `'sum_latency'` | No input iteration, no clock reads. |
| 2 | Decorator captures target | Metadata preview via `wraps`; no target call. |
| 3 | `measured([0, 5, 8], limit_ms=5)` | Clock reads 100; default status raised. |
| 4 | Target receives list and limit | Validate limit, then each value; 0 and 5 included, 8 excluded. |
| 5 | Target returns 5 | Status changes to returned; return value is pending. |
| 6 | Finally executes | Clock reads 140; emitter receives duration 40; then caller gets 5. |

The factory owns configuration, wrapper owns measurement, and target owns business validation. `sum_latency` borrows the iterable and consumes it once until exhaustion or first invalid record. It does not own or close a caller's file or generator. If it fails after consuming a prefix, the source remains partly consumed; do not assume rollback or retry is safe. The caller should establish the resource scope, using the `closing` or file-context patterns from the prior lessons as appropriate. No data is accumulated except the total; this is one-pass processing.

The `finally` body only guards ordinary exceptions from `emit`. A failed injected clock could prevent the target from running or replace a pending exception. That is why clock reliability is a precondition, not a promise that the wrapper preserves all outcomes under arbitrary dependencies. The deliberate fail-open emitter policy is appropriate for this optional toy metric, not an audit requirement. A real service should monitor telemetry loss independently; avoid trying to recursively emit a metric about the same failing emitter. This design is not a security boundary: callable code is already executable in the process, and a caller with access to the original function may bypass a wrapper. Actual authorization and validation must be enforced at the trusted boundary.

## 13. Guided activity G03 — Generator creation is not consumption

**Level:** intermediate; **prerequisites:** M12.01–03 and 08, §12. **Objective:** verify that ordinary timing wrappers do not silently change generator behavior. Use synthetic finite iterators and an event trace in place of a clock; no sleeps, files or network. Predict the event list before each assertion. Do not consume an unbounded iterator.

```python
from functools import wraps

def trace_call(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        events.append('call:start')
        try:
            return fn(*args, **kwargs)
        finally:
            events.append('call:end')
    return wrapper

events = []

@trace_call
def source():
    events.append('source:body')
    yield 3
    events.append('source:resume')
    yield 4

rows = source()
assert events == ['call:start', 'call:end']
try:
    assert next(rows) == 3
    assert events == ['call:start', 'call:end', 'source:body']
    assert sum(rows) == 4
    assert events[-1] == 'source:resume'
finally:
    rows.close()
print(events)
```

Expected: `['call:start', 'call:end', 'source:body', 'source:resume']`. The ordinary wrapper runs when called; the target's generator body runs later. An exception in that later body is not caught by the already completed wrapper. `inspect.isgeneratorfunction(source)` may now see an ordinary wrapper rather than a generator function; introspection and framework classification matter and are treated in the next lesson. A naive wrapper that turns the result into `list(...)` changes laziness, memory, exception timing, return type and possibly resource behavior. A wrapper implemented with `yield from` is itself a generator function and defers its own body; closing and delegation introduce additional control-protocol contracts. Do not use that as a transparent replacement without designing those semantics explicitly.

For the module project, the simplest safe choice is to decorate the ordinary consumer function (for example `sum_latency`), so its measured call covers actual iteration and processing. If resource acquisition/closure occurs outside that function, it is outside its measurement scope too. If the consumer stops early, the measured interval covers only the consumed prefix. Different measurements answer different questions: first-record latency, full stream duration, per-record processing time, and wall time including waiting are not interchangeable.

**Independent variation:** adapt this event trace to a generator that raises after one yield. Confirm creation reports success, then a later `next` raises. Decorate an ordinary consuming function instead; it must report failure on the same input sequence. Close any generator you own in `finally`. Deliver both traces, the exception types, and a diagram of the measured interval. Pass if no wrapper forces materialization or consumes an extra record.

## 14. Automated testing and static contract verification

Write tests using expected values from requirements, not by repeating the implementation. Test the public behavior plus the instrumentation contract; avoid testing private closure internals. A deterministic clock makes tests reproducible. If a test uses two exact readings, extra calls produce an observable failure. Keep the real timing demo separate. Copy the following into `test_timing_lab.py` beside the implementation. Run `python -m unittest -v test_timing_lab` from that folder.

```python
# test_timing_lab.py
import unittest
from timing_lab import timed, sum_latency


class TimingTests(unittest.TestCase):
    def setUp(self):
        self.events = []
        self.readings = iter((100, 140))

    def collect(self, label, status, elapsed):
        self.events.append((label, status, elapsed))

    def decorate(self, label='work'):
        return timed(label, emit=self.collect, clock=lambda: next(self.readings))

    def test_definition_does_not_execute_target(self):
        calls = []
        def task():
            calls.append('body')
            return 1
        wrapped = self.decorate()(task)
        self.assertEqual(calls, [])
        self.assertEqual(self.events, [])
        self.assertTrue(callable(wrapped))

    def test_mixed_arguments_and_return(self):
        calls = []
        @self.decorate()
        def task(x, /, y=2, *, z=0):
            calls.append((x, y, z))
            return x * y + z
        self.assertEqual(task(3, y=4, z=1), 13)
        self.assertEqual(calls, [(3, 4, 1)])
        self.assertEqual(self.events, [('work', 'returned', 40)])

    def test_default_arguments(self):
        @self.decorate()
        def task(x, /, y=2, *, z=0):
            return x * y + z
        self.assertEqual(task(3), 6)

    def test_identity(self):
        value = []
        wrapped = self.decorate()(lambda: value)
        self.assertIs(wrapped(), value)
        self.assertEqual(self.events, [('work', 'returned', 40)])

    def test_none(self):
        wrapped = self.decorate()(lambda: None)
        self.assertIsNone(wrapped())
        self.assertEqual(self.events, [('work', 'returned', 40)])

    def test_same_exception(self):
        original = ValueError('bad synthetic value')
        @self.decorate()
        def task():
            raise original
        with self.assertRaises(ValueError) as caught:
            task()
        self.assertIs(caught.exception, original)
        self.assertEqual(self.events, [('work', 'raised', 40)])

    def test_target_base_exception_propagates(self):
        original = KeyboardInterrupt()
        @self.decorate()
        def task():
            raise original
        with self.assertRaises(KeyboardInterrupt) as caught:
            task()
        self.assertIs(caught.exception, original)
        self.assertEqual(self.events, [('work', 'raised', 40)])

    def test_bad_call_is_failed_attempt(self):
        calls = []
        @self.decorate()
        def task(x, /):
            calls.append(x)
        with self.assertRaises(TypeError):
            task(x=1)
        self.assertEqual(calls, [])
        self.assertEqual(self.events, [('work', 'raised', 40)])

    def test_report_failure_preserves_return(self):
        def broken(*_):
            raise OSError('synthetic report failure')
        wrapper = timed('work', emit=broken, clock=lambda: next(self.readings))(lambda: 8)
        self.assertEqual(wrapper(), 8)

    def test_report_failure_preserves_original_error(self):
        original = LookupError('synthetic business failure')
        def broken(*_):
            raise OSError('synthetic report failure')
        @timed('work', emit=broken, clock=lambda: next(self.readings))
        def task():
            raise original
        with self.assertRaises(LookupError) as caught:
            task()
        self.assertIs(caught.exception, original)

    def test_report_base_exception_not_swallowed(self):
        def interrupted(*_):
            raise KeyboardInterrupt
        wrapper = timed('work', emit=interrupted, clock=lambda: next(self.readings))(lambda: 8)
        with self.assertRaises(KeyboardInterrupt):
            wrapper()

    def test_invalid_labels(self):
        for label in ('', 'a\nb', 'a b', 'a' * 49, 'é', None):
            with self.subTest(label=label):
                with self.assertRaises(ValueError):
                    self.decorate(label)
        self.assertEqual(self.events, [])

    def test_label_boundary_and_zero_duration(self):
        label = 'A' * 48
        wrapped = timed(label, emit=self.collect, clock=lambda: 100)(lambda: 0)
        self.assertEqual(wrapped(), 0)
        self.assertEqual(self.events, [(label, 'returned', 0)])

    def test_generator_creation_does_not_consume(self):
        reads = []
        @self.decorate()
        def source():
            reads.append('read')
            yield 3
        rows = source()
        try:
            self.assertEqual(reads, [])
            self.assertEqual(self.events, [('work', 'returned', 40)])
            self.assertEqual(next(rows), 3)
            self.assertEqual(reads, ['read'])
        finally:
            rows.close()

    def test_consumption_error_observed_by_consumer(self):
        def source():
            yield 2
            raise ValueError('bad record')
        measured = self.decorate()(sum_latency)
        rows = source()
        try:
            with self.assertRaises(ValueError):
                measured(rows)
            self.assertEqual(self.events, [('work', 'raised', 40)])
        finally:
            rows.close()

    def test_borrowed_iterator_not_closed_on_validation_failure(self):
        def source():
            yield 2
            yield -1
            yield 8
        rows = source()
        measured = self.decorate()(sum_latency)
        try:
            with self.assertRaises(ValueError):
                measured(rows)
            self.assertEqual(next(rows), 8)
            self.assertEqual(self.events, [('work', 'raised', 40)])
        finally:
            rows.close()

    def test_sum_boundaries(self):
        self.assertEqual(sum_latency([]), 0)
        self.assertEqual(sum_latency([0, 5, 6], limit_ms=5), 5)
        self.assertEqual(sum_latency([0], limit_ms=0), 0)
        self.assertEqual(sum_latency(iter([2, 3])), 5)

    def test_sum_validation(self):
        for value, error in ((True, TypeError), (1.5, TypeError), ('1', TypeError), (-1, ValueError)):
            with self.subTest(value=value):
                with self.assertRaises(error):
                    sum_latency([value])
        for limit, error in ((False, TypeError), (1.5, TypeError), (-1, ValueError)):
            with self.subTest(limit=limit):
                with self.assertRaises(error):
                    sum_latency([], limit_ms=limit)

    def test_multiple_calls_and_labels(self):
        ticks = iter((10, 20, 30, 50, 60, 90))
        clock = lambda: next(ticks)
        first = timed('first', emit=self.collect, clock=clock)(lambda: 1)
        second = timed('second', emit=self.collect, clock=clock)(lambda: 2)
        self.assertEqual((first(), second(), first()), (1, 2, 1))
        self.assertEqual(self.events, [
            ('first', 'returned', 10), ('second', 'returned', 20), ('first', 'returned', 30),
        ])


if __name__ == '__main__':
    unittest.main()
```

Expected: 19 tests pass. The test file intentionally makes invalid runtime calls and uses some unannotated teaching fixtures; it is not a strict positive checker fixture. The implementation uses `ParamSpec` and `TypeVar` to model a call-preserving decorator. If an approved checker is available in your isolated environment, record its exact version and run `python -m mypy --strict --python-version 3.13 timing_lab.py` (or the equivalent configured Pyright check). This command requires mypy to be installed; it is not part of the standard library. Use only the approved pinned version from M08/M11; do not install packages from unknown URLs. If no checker is available, run the runtime suite and mark static verification outstanding rather than treating successful execution as checker evidence.

For a separate checker exercise, create a positive fixture that assigns the result of `measured([1], limit_ms=2)` to an `int` and a negative fixture that tries `measured(values=[1])`, or assigns the result to a `str`. The latter must be separate from the passing suite. Define `measured` locally using `timed(...)(sum_latency)` with a properly typed emitter. Expected diagnostics concern the positional-only parameter or incompatible assignment, depending on checker version. Execute the checker and capture actual diagnostics; do not insert `Any`, casts, or ignores to force success. Full metadata/signature and checker verification is the next lesson's focus.

### Mutation and test strength

First save a passing baseline. In a temporary copy, change `status = 'returned'` to `'raised'`. Rerun unchanged tests and identify which successful-call event assertions fail. Restore. Next replace `except Exception:` around the emitter with `except BaseException:` and verify the interrupt test fails. Restore again and rerun all tests. These controlled mutations test whether the suite detects a meaningful semantic defect. Do not delete tests, edit expected values, or suppress exceptions to achieve a green run. The sample suite does not prove all possible decorator behavior: for example, it assumes a trusted clock and does not test concurrent calls or a real logging transport.

## 15. Correctness, complexity, memory and trade-offs

A decorator's correctness depends on both the target's interface and the wrapper's contract. For a transparent timing wrapper, the preconditions include a compatible callable and dependable clock. The postcondition is the same return value or original exception, subject to the stated telemetry policy. The invariant during each call is that the target is invoked exactly once and the wrapper neither mutates nor consumes arguments by itself. The validation decorator deliberately changes acceptance conditions, which must be stated separately.

Let `k` be the number of wrappers, `p` and `q` the number of supplied positional and keyword arguments, and `T` the target's cost. A simple chain adds call and bookkeeping overhead roughly proportional to `k`; packing/unpacking and forwarding can add work proportional to `p + q` per wrapper, depending on the implementation. Each active wrapper adds execution state and holds references; for fixed argument arity and fixed `k`, simple observation has constant auxiliary overhead relative to the number of records processed by the target. Actual clock and emitter costs are additional, not magically constant if the sink blocks or performs heavy serialization. Returning a list, capturing a large object or appending every event to a global list can increase memory with data size or call count. Do not infer exact byte counts from language semantics.

`sum_latency` scans at most `n` values once: under a bounded-integer cost assumption, O(n) time and O(1) auxiliary record storage, excluding the source, returned scalar and telemetry. Python integers have arbitrary precision, so the total's bit size and arithmetic cost can grow; these asymptotic claims are not fixed-byte guarantees for arbitrary integers. If the source is unbounded, the function can run forever; the caller must provide a finite or explicitly limited input. If a single source item is huge, bounded record counts do not imply bounded bytes. Actual performance measurement is separate from the deterministic tests. For a tiny target, wrapper overhead can dominate. For a large target, timing may be proportionally cheaper, but logging can still dominate high-frequency calls.

| Choice | Benefit | Cost or limitation |
|---|---|---|
| Ordinary function call | Visible control flow, easy debugger trace | Repeated cross-cutting behavior if many callers need it |
| Decorator | Reusable policy near definition | Indirection, hidden side effects, ordering concerns |
| Explicit caller-side instrumentation | Precise ownership and measurement scope | Caller must consistently apply it |
| Context manager | Clear lifetime of a code block | Not automatically reusable across every call; M12.06–07 |
| Framework interceptor/middleware | Central boundary for request policies | Framework semantics, async and error rules require separate study |

Prefer decorators when the same well-defined policy genuinely applies to multiple functions. Use explicit logic when control flow is domain-specific, especially when a wrapper would obscure error recovery, resource lifetime, security checks or expensive I/O. Decorators are an abstraction, not a performance optimization by default.

## 16. Systematic debugging, review and refactoring

Debug in phases. Is the name callable after decoration? Was the target body invoked at definition time? Is the factory returning a decorator and the decorator returning a wrapper? Is the correct function captured? Does the wrapper forward the same positional and keyword arguments? Does the target run exactly once? Is the original result or exception preserved? Does stacking change the observation boundary? Does the consumer of a generator own the resource? Check these questions with minimal independent probes rather than rewriting the entire design.

| Symptom | Likely cause | Verification and repair |
|---|---|---|
| `'NoneType' object is not callable` | Missing `return wrapper` | Inspect binding after definition; return the intended callable. |
| Work executes during import | Premature `fn()` in decorator/factory | Trace events; defer call to wrapper. |
| Function receives a tuple and dict | `fn(args, kwargs)` instead of unpacking | Test mixed argument forms; use `fn(*args, **kwargs)`. |
| Caller receives `None` unexpectedly | Missing `return` in wrapper | Test non-None results and identity. |
| Infinite recursion | Wrapper calls public rebound name, not captured original | Trace first call; stop immediately; call captured target. |
| Error disappears | Broad catch or return in `finally` | Test the same original exception; separate telemetry from domain work. |
| Logs leak secrets | Raw `args`, `kwargs`, exception text or results are logged | Replace with trusted labels and safe bounded fields. |
| Wrapper reports implausibly small stream duration | Generator creation timed, not consumption | Trace body events; instrument consumer explicitly. |
| Names/docstrings become `wrapper` | New function has its own metadata | Use minimal `wraps` preview; verify fully in File 05. |
| Different counters share unexpectedly | Mutable global or shared captured object | Test independent applications; define ownership. |
| Tests pass despite slow or broken reporter | Tests only check returned value | Inject reporter failure, verify event status and policy. |

### Demonstration 13 — Refactor repeated instrumentation without changing business behavior

```python
from functools import wraps

def observed(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        events.append('start')
        try:
            return fn(*args, **kwargs)
        finally:
            events.append('end')
    return wrapper

events = []

def before(value):
    events.append('start')
    try:
        return value + 1
    finally:
        events.append('end')

@observed
def after(value):
    return value + 1

expected = before(5)
expected_events = events.copy()
events.clear()
assert after(5) == expected == 6
assert events == expected_events == ['start', 'end']
print('specified behavior preserved')
```

The example keeps a baseline oracle for valid input. Before claiming a refactor preserved behavior, also test failed input, call count, return identity where relevant, and expected event ordering. Verify the public name and introspected contract if callers depend on them. The wrappers still change traceback frames and introduce instrumentation, so “transparent” always means transparent with respect to a specified contract, not identical implementation.

## 17. Independent practical exercises

Attempt these without AI or a complete worked answer. All exercises use Python 3.13, standard library only, the isolated workspace from §3, synthetic data and small workloads. Use the requirements as the test oracle. Record expected outputs before execution, actual test results, one failing counterexample, a corrected implementation, an explanation of complexity/resource behavior and a no-AI defense. Do not create additional curriculum directories; temporary exercise scripts are local to your workspace. If static typing is required but unavailable, record the blocked check separately. Each exercise is accepted only after its specified cases pass; a successful sample alone is not enough.

### E01 — Transparent trace decorator (foundation)

**Purpose/prerequisites:** practice §§4–7 and 10; implement a decorator accepting a callable and returning a wrapper. **Problem:** record `'enter'` and `'exit'` once per call in a bounded test list. Target must execute exactly once and receive the original argument forms; return the same object or propagate the original exception. A `None` result is valid. No class is necessary. Assume the test list's append succeeds. **Examples:** target adding two ints returns 5 for `(2, 3)`; a target returning a supplied list returns that very object; an error `ValueError('bad')` remains the same instance and event order is enter then exit. **Hints:** (1) draw the name binding; (2) capture target; (3) use a scoped exit operation. Test no work at definition, defaults, keyword-only args, rejected call, identity and failures. Don't log raw data. For fixed arity, the event work per call is constant but the test list grows with calls; limit to 20 and clear it. Deliver code, at least six tests and a trace. Mastery: reimplement from memory and explain why returning `fn()` is wrong.

### E02 — Factory for a bounded numeric policy (intermediate)

**Purpose/prerequisites:** §§8–11, M06/M11. **Problem:** implement `require_range(low, high)` that decorates a function accepting one positional-only built-in integer. Factory rejects non-integers (including bool) with `TypeError`, `low > high` with `ValueError`; equal bounds are valid. Wrapper rejects non-built-in-int input and out-of-range values, forwarding valid values unchanged. Original result and exceptions are preserved. **Examples:** bounds 0..10 accept 0 and 10, reject -1 and 11; bounds 3..3 accept only 3; invalid config fails at factory time; target returning 0 must return 0. Two factory instances must not share configuration. **Hints:** (1) validate constants before returning decorator; (2) draw factory/decorator/wrapper; (3) use a spy with a call list to detect execution for rejected input. Use explicit runtime checks and a narrow typed callable contract. Test normal, boundary, bool, string, invalid bounds and original failure. O(1) comparisons under bounded-int assumptions, no external resources. Deliver eight or more tests and independent trace; stop if an invalid call reaches target. Explain why this is a policy transformation rather than a transparent observer.

### E03 — Stack order and exception review (intermediate)

**Purpose/prerequisites:** §§9–11 and prior error handling. **Problem:** implement two event-recording factories (validation and timing simulation), each with a label. One validates a nonnegative integer before calling its target; the other logs begin/end in an event list. Construct both stack orders over identical pure target functions. Use `ValueError` for negatives and `TypeError` for non-integers. **Expected:** for a rejected call, outer timing records begin/end and validation rejects, while outer validation prevents inner timing from running; accepted calls in both orders return the same result. Record exact factory/apply/enter/exit ordering before running. **Hints:** (1) model evaluation and application separately; (2) specify whether a validator has an exit event, then apply that rule consistently; (3) count target calls independently. No real clock or log sink; at most ten calls. Test valid zero, invalid negative, target-raised error, both stacks, and no accidental target call during decoration. Deliver an event matrix and at least six tests. Explain why reordering is a semantic change and which order you would choose for monitoring rejected calls.

### E04 — Independent mini-project: timing a lazy synthetic record processor (applied)

**Purpose/prerequisites:** all lesson sections, M12.01–03 and 08; M09 tests. **Problem:** write a finite synthetic generator yielding latency integers, a pure processing stage and an ordinary consumer that calculates count and total without materializing the source. Implement your own configurable timing decorator with injected clock and emitter, then measure the consumer, not source creation. Keep the caller responsible for closing the source. This is a small independent integration task, not the later module project. **Requirements:** valid records are built-in ints from 0 through 1000 inclusive; invalid types raise `TypeError` and out-of-range values `ValueError`; empty source produces `(0, 0)`; source `[0, 7, 3]` produces `(3, 10)`; `[1, -1, 9]` fails before consuming 9. One event per consumer invocation, duration nonnegative with scripted readings, fixed label, returned/raised status; optional emitter ordinary failure must not replace the result/error. No raw record content in events. Explicitly close an owned source under early exit and failure. Use a fake clock yielding exactly two readings per call; no timing thresholds. **Hints:** (1) separate source, validation, consumer, reporter; (2) draw resource owner and borrowed boundary; (3) use a side-effect trace to prove unread tail; (4) use a `try/finally` resource scope. Test empty, boundary 0/1000, invalid negative/bool, producer error, reporter error, early stop, no extra consumption, two calls, and event content. Keep data at most 100 records; O(n) time and constant auxiliary record storage under bounded numeric assumptions. Do not add network, files, retry, caching, threads or deployment. Deliver implementation, contract table, tests, one mutation result, a short design decision explaining why timing the consumer measures useful work, and recorded source closure. Pass when all required scenarios succeed and you can modify the label and validation rule independently without weakening tests.

## 18. Industry applications and architectural judgment

| Engineering domain | Relevant use | Important boundary |
|---|---|---|
| Software and backend engineering | Request handler tracing, repeatable validation | Framework decorator order, method binding, authentication at trusted boundary |
| Data engineering | Time an ETL consumer, measure batch transformation | Don't confuse generator creation with consumption; preserve invalid-record failures |
| ML engineering | Measure a preprocessing or inference callable | A GPU submission may return before device work completes; actual synchronization and profiling are later topics |
| MLOps and platform engineering | Stable operation labels, job-state metrics | Avoid unbounded metric cardinality, distinguish failures from success |
| GenAI and agent engineering | Observe a provider call or tool invocation | Streaming responses may be consumed later; never record raw prompts, credentials or tool outputs by default |
| AI infrastructure | Instrument bounded processing stages, inspect overhead | Latency, throughput, token cost and memory are separate; no unsupported savings claim |
| DevOps/SRE | Reusable diagnostics and error counts | Logging sink reliability, sampling and operational policy matter |

A decorator that captures all exceptions and returns `None` may make an orchestrator believe a failed task succeeded. A retry decorator can repeat a non-idempotent operation. A caching decorator can retain sensitive results or produce stale behavior. These are not reasons to avoid decorators entirely; they are reasons to design the behavioral contract and measure the effect before applying a policy. Do not implement automatic retries, auth, caching or external instrumentation in this lesson. For an AI pipeline, prefer explicit lifecycle and data boundaries, then introduce wrappers for cross-cutting concerns when repeated code and tested contracts justify them.

## 19. Knowledge assessment and AI-assisted coding verification

Answer without running code first. Then verify with the smallest experiment possible. Do not request a solution until you have written your own explanation and tests.

1. What is the difference between passing `fn` and passing `fn()`?
2. Why does a function remain usable after its original name is rebound?
3. What does a closure retain access to? Is it necessarily an immutable snapshot?
4. Distinguish a higher-order function, a decorator, a wrapper and a factory.
5. Explain `@decorate` using an ordinary assignment and name-binding caveat.
6. When does a factory execute? When does a target body execute?
7. Trace evaluation, application and call order for two stacked factory decorators.
8. Why is `fn(args, kwargs)` usually wrong in a general wrapper?
9. What happens to positional-only and keyword-only restrictions in a forwarding wrapper?
10. Why is returning `result or fallback` unsafe for a transparent observer?
11. Why might a missing return in a decorator differ from a missing return in a wrapper?
12. Why can reporting from `finally` change the business outcome?
13. Explain the difference between `except Exception` and `except BaseException` for optional telemetry.
14. When should a validation decorator reject configuration versus reject an input?
15. Why use a monotonic counter rather than calendar time for durations?
16. What is the measured interval of an ordinary wrapper around a generator function?
17. What changes if timing wraps the consuming function instead?
18. What does `@wraps` help with, and what does it not guarantee about runtime binding?
19. Why is a decorator not a security or concurrency boundary?
20. Describe a test that detects double target invocation, and a mutation that detects an incorrect failure status.

### Independent AI-code review drill

Suppose an AI proposes this *pseudocode*:

```text
make_timer(fn):
    result = fn()                # executes during decoration
    wrapper(args, kwargs):
        try: return result or [] # loses falsy values; not a new call
        except: return None      # masks failures
        finally: log(args)       # raw data exposure, potential masking
    return wrapper
```

Do not execute pseudocode. Identify each defect, state the intended contract, write tests before fixing it, and implement a correct version without AI. Include a target requiring arguments, a target returning zero, a target raising an ordinary exception, and a reporter raising a synthetic failure. Test event order, exact call count and argument forwarding. If you use AI afterward for review, provide only synthetic code and data; do not execute suggested shell commands, install unknown packages, delete tests, or accept an unsupported claim about performance. Compare every recommendation with your independent oracle. Review the full diff and rerun the unchanged suite. Record what you disagreed with and why.

## 20. Evidence record and lesson completion gate

Maintain evidence in your local workspace using the approved completion template when available. Record the date, interpreter version and implementation, OS, actual commands, dependencies (runtime: standard library), exact input fixtures, expected and actual outputs, test counts, failure details, restoration results, static checker/version if used, and any unverified claims. Record elapsed time as a measured observation only for real clock runs; the scripted clock's values are simulated deterministic test inputs. Do not expose real credentials or sensitive request data in evidence. Separate completion of this lesson from approval of the full module project.

| Gate | Observable evidence |
|---|---|
| D01 First principles | Draw captured callable/reference diagram; explain rebinding and closure lifetime independently. |
| D02 Timing phases | Predict the complete stacked event sequence; verify with code. |
| D03 Forwarding | Implement a wrapper and test mixed parameter forms, result identity, falsy returns and invalid calls. |
| D04 Failure semantics | Prove original exception propagation and documented telemetry failure policy. |
| D05 Practical implementation | Complete G01–G03; guided test suite passes, mutation causes a failure, restore and retest. |
| D06 Stream measurement | Prove no eager consumption by a call wrapper; measure an ordinary consumer; explain resource ownership. |
| D07 Independent exercises | E01–E04 satisfy their acceptance requirements; explain code and one modified requirement unaided. |
| D08 Static verification | Run approved checker where available; record actual positive and expected-negative diagnostics; otherwise mark outstanding. |
| D09 Review and safety | No unbounded event accumulation or secret logging; no blanket suppression of business exceptions. |
| D10 Knowledge assessment | Answer all questions; correct mistaken predictions through independent experiments. |

All critical behavioral requirements must pass. A failing test, unexpected suppression, duplicate call, invalid input accepted against contract, secret logging, wrong measurement scope, or missing evidence blocks completion. Revisit the smallest failed concept, correct it, and rerun the full relevant suite. Do not claim mastery based on reading the file or copying the implementation. The next authored file, `05-decorator-functools-wraps-and-preserving-function-signatures.md`, will deepen preservation of metadata, introspected signatures, static call relationships and runtime behavior. Do not proceed to it as a learner until this lesson's applicable mastery criteria are satisfied.
