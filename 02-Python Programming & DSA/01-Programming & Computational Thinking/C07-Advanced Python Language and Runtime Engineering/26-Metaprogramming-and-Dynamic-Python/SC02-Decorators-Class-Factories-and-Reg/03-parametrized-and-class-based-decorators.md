# 03 — Parametrized and Class-Based Decorators

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `26-Metaprogramming-and-Dynamic-Python/`  
**Subcategory:** `SC02-Decorators-Class-Factories-and-Registries/`  
**Lesson:** 26.03 — Core  
**Teaching runtime:** CPython 3.13; standard library only  
**Suggested study time:** 3–5 hours, excluding prerequisite remediation; advance on evidence, not elapsed time.

## 1. Purpose and learning outcomes

A preprocessing function should concentrate on preprocessing. A caller may also need to measure execution time, attach a diagnostic label, check an argument or record how many times an operation has been attempted. These are cross-cutting concerns: they can affect several functions without being the central purpose of any one function.

A decorator can place such behavior around a callable without rewriting each callable's body. A **parametrized decorator** lets the engineer configure this behavior; a **class-based decorator** uses a callable object to represent decoration policy or the wrapper itself. Both are forms of higher-order programming. They can improve consistency, but they can also conceal control flow, distort interfaces, introduce global state and change failure behavior.

[Lesson 26.01](../SC01-Introspection-and-Dynamic-Attributes/01-introspection-with-inspect-and-dir.md) established how to inspect callables without confusing their advertised interface with actual behavior. [Lesson 26.02](../SC01-Introspection-and-Dynamic-Attributes/02-getattr-setattr-and-dynamic-attribute-access.md) explained method binding, attribute hooks and controlled state changes. Here you use those mechanisms to design decorators you can independently reason about and test.

By the end, you should be able to:

- Trace decorator-expression evaluation, decorator application and wrapped-call execution as distinct events.
- Implement closure-based factories and callable-class factories with validated configuration.
- Distinguish a factory that returns a function wrapper from a class instance used directly as a wrapper.
- Forward positional-only, ordinary, keyword-only and variadic arguments without accidental changes to defaults, return objects or exceptions.
- Explain stacking order, wrapper lifetime, closure state and per-function versus per-instance state.
- Preserve appropriate metadata with `functools.wraps` or `update_wrapper` and inspect the wrapper chain with `inspect.signature` and `inspect.unwrap`.
- Use `ParamSpec`, `Callable` and `TypeVar` to express an interface-preserving decorator, and correctly describe a deliberately changed return contract.
- Design and test synchronous and coroutine-specific wrappers; propagate cancellation and avoid blocking an event loop.
- Explain how descriptors enable method binding and why an ordinary callable instance does not automatically bind `self`.
- Protect shared mutable decorator state under threads, understand remaining race and lifecycle limits, and choose simpler alternatives where possible.
- Implement a bounded tag decorator for a synthetic preprocessing result, compare it with explicit composition, and defend the design independently.

**Scope boundary:** Module 12 owns introductory decorators and the basic use of `wraps`; Module 11 owns the general type system; Module 13 owns the object model and descriptors; Module 19 owns general concurrency and async; Module 21 owns systematic profiling. This lesson integrates those prerequisites for advanced callable decoration. A class-based function decorator is not the same as a decorator that transforms a class (26.04). Subclass hooks, registries, metaclasses, ASTs and dynamic execution belong to 26.05–11. Bytecode and evaluation-loop internals belong to Module 27.

## 2. Prerequisites and entry diagnostic

| Earlier owner | Required knowledge | Check without AI |
|---|---|---|
| 04 — Functions, Scope and Functional Programming | First-class functions, argument binding, closures, `nonlocal` | Return a function from another function; predict two separately captured values. |
| 06 — Exceptions | `try`, `finally`, bare `raise`, exception propagation | Preserve an exception while performing deterministic cleanup. |
| 10 — OOP | Instances, methods, `self`, constructor configuration | Explain a class instance with mutable state versus a shared class attribute. |
| 11 — Typing | `Callable`, `TypeVar`, `ParamSpec`, runtime vs static validation | Describe the type of a function taking an integer and returning a string. |
| 12 — Decorators and generators | Basic wrappers, `wraps`, generator lifecycle | Write a simple forwarding decorator; explain why a generator body is delayed. |
| 13 — Data model | `__call__`, descriptors, method binding | Explain why `obj.method(3)` receives the instance but an ordinary callable stored as an attribute need not. |
| 09, 16, 17, 20, 23 | Tests, API contracts, security, review | Write a negative test that would detect a lost keyword argument. |
| 19, 21 | Threads, locks, coroutines, monotonic clocks | Explain why a shared counter requires synchronization and why timing must include awaiting. |
| 24, 26.01–02 | Compatibility, introspection, dynamic attribute lookup | Inspect a trusted callable's signature and distinguish it from enforcement. |

**Diagnostic answers after attempting:** A closure retains references to captured bindings; each call of a factory can create a distinct closure. A `finally` block runs when control exits the associated `try`, but an exception or return inside `finally` can replace the original outcome. Instance methods are functions participating in descriptor lookup. Type annotations are not automatic validation. Calling a coroutine function returns a coroutine object, not its completed result. A useful test varies a keyword-only argument away from its default and asserts the resulting value. Review the owning module for any missing concept before continuing.

## 3. Environment, study workflow and constraints

Use an existing trusted CPython 3.13 installation and an isolated scratch directory. A conventional GIL-enabled build is sufficient. No network, GPU, external service, production model, secret, or third-party package is required. The examples use a few small synthetic objects and at most four worker threads. On Windows, use the activated environment's `python` (or `py -3.13` when selecting that installed interpreter); on Linux/macOS use the actual selected interpreter. Do not install an unknown package called `decorators`, and do not name your own files `typing.py`, `inspect.py`, `asyncio.py` or `functools.py`.

```bash
python --version
python -c "import sys, platform; print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine())"
```

Record interpreter implementation, exact version, OS, architecture and build where relevant. Use fresh processes instead of notebook hidden state. Save each self-contained demonstration under its suggested filename, then run `python filename.py`. The two guided-lab files must be saved together. Do not run with `-O`: demonstration assertions are learning checks, not business input validation. The lab uses explicit exceptions for actual constraints.

For each experiment: predict the output, type the code yourself, execute it, trace the references and calls, record the actual result, modify one requirement, and write a test that would fail on an incorrect implementation. Expected outputs and assertions below are learning oracles, not your observed execution record. Keep the exercises local and bounded; interrupt a demonstration or test that does not finish promptly (use a 15-second process timeout in your test runner where available). Do not repeat an unexpectedly hanging experiment without diagnosis. Close coroutine objects you intentionally do not await, let executor context managers shut down threads, and delete scratch files when no longer needed.

## 4. Foundations: a decorator changes the object bound to a name

### 4.1 Vocabulary

| Term | Meaning |
|---|---|
| Callable | An object supporting a call expression, such as a function, bound method, class or instance implementing `__call__`. |
| Higher-order function | A function accepting or returning functions/callables. |
| Decorator | A callable receiving the object being decorated and returning its replacement. A function decorator need not return a function, though that is usually needed to preserve a callable API. |
| Wrapper | A replacement callable that delegates to an original callable and adds or changes behavior. |
| Decorator factory | A callable that receives configuration and returns a decorator. |
| Closure | A function retaining access to bindings from an enclosing scope. |
| Cross-cutting concern | A concern shared across operations, such as timing or controlled validation. |
| Contract | The expected call shape, semantics, return value, exceptions and permitted side effects. |
| Metadata | Information describing a callable, such as its name, documentation and annotations. |
| Descriptor | An attribute object whose type supplies managed access; function descriptors provide ordinary method binding. |

Think of a function as a processing station and its wrapper as an additional station before and after it. The wrapper can call the original, but the original does not necessarily know it is wrapped. A decorator is not a new process or thread and does not automatically make a call asynchronous.

### 4.2 Three phases of parametrized decoration

```text
Definition executes (often at module import or class body execution)
    1. evaluate factory(config) -> decorator with captured config
    2. create original function object
    3. apply decorator(original) -> replacement object
    4. bind function name to replacement

Later: each invocation of the bound name
    5. enter wrapper -> optional before behavior
    6. invoke original(*args, **kwargs)
    7. optional after behavior -> return result or propagate failure
```

A factory argument is evaluated when the decorated definition executes, not every time the wrapper is called. If the definition runs twice (for example, inside a function invoked twice), the decoration happens twice. It is not a parse-time action. The original callable can remain reachable through a closure or `__wrapped__`. The public name now refers to the replacement.

`@decorate` passes the function directly to `decorate`. `@decorate()` first calls `decorate` with no explicit arguments and uses its result as the decorator. Do not switch between them without implementing the corresponding contract. Avoid ambiguous optional-parentheses APIs in a first implementation.

**Demonstration A — `demo_a_phases.py`**

```python
from functools import wraps

events = []


def labelled(label):
    events.append(f"factory:{label}")

    def decorate(fn):
        events.append(f"apply:{fn.__name__}")

        @wraps(fn)
        def wrapper(*args, **kwargs):
            events.append(f"enter:{label}")
            result = fn(*args, **kwargs)
            events.append(f"exit:{label}")
            return result

        return wrapper

    return decorate


@labelled("prep")
def double(value):
    events.append("body")
    return value * 2


assert events == ["factory:prep", "apply:double"]
assert double(3) == 6
assert double(4) == 8
assert events == ["factory:prep", "apply:double", "enter:prep", "body",
                  "exit:prep", "enter:prep", "body", "exit:prep"]
print(events)
```

Walkthrough: `labelled("prep")` produces `decorate`; `decorate` receives the original `double`; `wrapper` retains `fn` and `label`; `return wrapper` supplies the replacement. Only calling the decorated `double` reaches its body. There are two executions but only one factory call and one application. The event list is a tiny single-threaded observation fixture, not a production logging design. If `double` fails, `exit:prep` is not appended: this example records success only. Section 6 handles cleanup on failure explicitly.

Conceptual desugaring: `_decorator = labelled("prep")`; construct the original function; `double = _decorator(original_function)`. The usual shorthand `def double(...): ...; double = labelled("prep")(double)` describes the result but not the exact timing or intermediate name binding of the original decorator statement. The decorator expression is evaluated before application, and the original function is not temporarily bound to the decorated name by that statement.

**Experiment:** Move the definition into `make_double()` and call the factory twice. Predict how many `factory` and `apply` events occur before executing. Explain why a module import can have side effects even when none of its decorated functions has been called.

## 5. Closure-based parametrized decorator factories

### 5.1 Design the configuration boundary first

The factory, decorator and wrapper have separate responsibilities:

| Layer | Input | Output | Appropriate validation |
|---|---|---|---|
| Factory | Stable policy/configuration | Decorator | Reject invalid configuration before binding any function. |
| Decorator | Trusted function | Replacement callable | Decide which callable kinds are supported. |
| Wrapper | Call arguments | Result or exception | Preserve the original contract, enforce only explicitly specified additions. |

Keep configuration immutable or snapshot it at creation. A closure holds a reference, not a deep copy of arbitrary captured values. If a captured list is mutated later, a wrapper may observe the change. Copying only the outer list does not freeze nested mutable values. Stable scalars and small frozen configuration records are often easier to reason about.

**Demonstration B — `demo_b_factory.py`**

```python
from functools import wraps


def prefix_text(prefix):
    if type(prefix) is not str:
        raise TypeError("prefix must be a string")
    if not 1 <= len(prefix) <= 16:
        raise ValueError("prefix length must be 1..16")

    def decorate(fn):
        @wraps(fn)
        def wrapper(*args, **kwargs):
            return prefix + fn(*args, **kwargs)
        return wrapper
    return decorate


@prefix_text("job:")
def normalize(text, /, *, upper=False):
    result = text.strip()
    return result.upper() if upper else result


@prefix_text("audit:")
def name(text):
    return text


assert normalize("  parse  ") == "job:parse"
assert normalize("  parse  ", upper=True) == "job:PARSE"
assert name("parse") == "audit:parse"
try:
    prefix_text("")
except ValueError:
    print("invalid configuration rejected at factory time")
else:
    raise AssertionError("empty prefix accepted")
```

The function-specific configuration is captured independently. Prefixing deliberately changes the returned text; it is not a semantically transparent decorator, even though input shape and the result's Python type remain the same. This simple demonstration assumes trusted functions returning strings and does not yet enforce an output contract. The guided lab in Section 11 imposes an explicit bounded tag and checks the result type and length.

Try using a mutable configuration dictionary instead of a string, then mutate it after decoration. Predict whether the wrapper sees the new setting. Refactor to capture only a validated immutable string. Do not use a factory that fetches secrets, starts a service or performs expensive I/O merely because a module is imported.

### 5.2 State and lifetime in closures

A wrapper can remember values from earlier calls. A captured name assigned inside the wrapper normally becomes a new local unless declared `nonlocal`. Mutating a captured list does not require rebinding that name, but creates shared mutable state. State lives as long as the corresponding closure or object remains reachable; Python does not promise a particular garbage-collection moment.

A factory that returns a decorator might create state in either the outer factory or the application function. State created in the factory is shared by all wrappers produced by that specific decorator; state created in the application function is separate per wrapped callable. State on a wrapper used as a method is usually shared across all instances of the containing class, because decoration happened when the class body ran, not in each object's constructor.

**Demonstration C — `demo_c_closure_state.py`**

```python
from functools import wraps


def count_calls():
    def decorate(fn):
        attempts = 0

        @wraps(fn)
        def wrapper(*args, **kwargs):
            nonlocal attempts
            attempts += 1
            return fn(*args, **kwargs)

        def read_attempts():
            return attempts

        wrapper.read_attempts = read_attempts
        return wrapper
    return decorate


shared_decorator = count_calls()
first = shared_decorator(lambda x: x + 1)
second = shared_decorator(lambda x: x * 2)
assert first(4) == 5 and first(9) == 10
assert second(4) == 8
assert first.read_attempts() == 2
assert second.read_attempts() == 1
print("per-wrapper attempts:", first.read_attempts(), second.read_attempts())
```

This is deliberately single-threaded. The extra `read_attempts` attribute is a dynamic extension and is not represented by an ordinary `Callable` type. A production library could instead expose a typed stats object, as in Section 9. Moving `attempts = 0` into `count_calls()` (and removing the inner initialization) would make the same `nonlocal attempts` resolve to the outer factory binding, so both wrappers would share a single counter. Explain when each policy is desired and how a test distinguishes them. Do not capture entire model objects or large datasets unless their lifetime is intentionally tied to that wrapper; a long-lived closure may retain them.

## 6. Forwarding, exceptions, composition and order

### 6.1 Preserve the call contract, not just the successful result

`*args` collects positional arguments into a tuple; `**kwargs` collects keyword arguments into a dictionary. The wrapper uses unpacking at the call site to pass them to the original function. Without unpacking, the tuple and dictionary themselves become positional arguments. Leaving out `**kwargs` may cause wrong defaults to be used, which can produce plausible but incorrect data. Returning the original result preserves object identity where the contract requires it; calling the original without returning discards its result and gives the caller `None` on a successful path.

The original Python function performs its own argument binding when called. A generic wrapper may execute before an invalid call is rejected by the original. If policy must be applied only to valid calls, pre-bind with `inspect.signature(fn).bind(*args, **kwargs)` for trusted and introspectable functions. This validates argument shape, not type annotations, and may add overhead. Do not silently substitute defaults or normalize arguments unless the decorator's stated contract requires it.

**Demonstration D — `demo_d_forwarding.py`**

```python
from functools import wraps


def around(events):
    def decorate(fn):
        @wraps(fn)
        def wrapper(*args, **kwargs):
            events.append("begin")
            try:
                return fn(*args, **kwargs)
            finally:
                events.append("finish")
        return wrapper
    return decorate


events = []
error = ValueError("synthetic failure")


@around(events)
def build(record, /, *extras, strict=True, **options):
    if strict and not record:
        raise error
    return record, extras, strict, options


record = {"id": 1}
result = build(record, "a", "b", strict=False, mode="local")
assert result[0] is record
assert result[1:] == (("a", "b"), False, {"mode": "local"})
try:
    build({})
except ValueError as caught:
    assert caught is error
else:
    raise AssertionError("exception swallowed")
try:
    build(record=record)
except TypeError:
    pass
else:
    raise AssertionError("positional-only rule lost")
assert events == ["begin", "finish"] * 3
print("success, business failure and invalid shape all exit")
```

Trace: `record` is passed positionally; `extras` becomes a tuple; `strict` binds by keyword; `mode` enters `options`. The mutable record is not copied. The result is returned, with `finally` executed on the way out. If the original raises, the wrapper does not convert it or retry. The invalid call also records an attempt because the wrapper begins before the original rejects the call. This is a defined observation policy, not a bug.

`finally` is appropriate for cleanup that must occur on either outcome, but a cleanup failure can mask an existing exception. A `return` in `finally` can even suppress one. Design observability so its failure policy is deliberate: for best-effort metrics, isolate expected sink failures from the business result; for compliance-critical auditing, decide explicitly whether to fail closed. Do not blanket-catch `BaseException`, and do not assume that logging is harmless. The local event append is a bounded fixture; real storage and logging can fail or block.

### 6.2 Stacked decorators: evaluation versus application versus calls

**Demonstration E — `demo_e_order.py`**

```python
from functools import wraps

events = []


def layer(name):
    events.append(f"factory {name}")

    def decorate(fn):
        events.append(f"apply {name}")

        @wraps(fn)
        def wrapper(*args, **kwargs):
            events.append(f"enter {name}")
            try:
                return fn(*args, **kwargs)
            finally:
                events.append(f"exit {name}")
        return wrapper
    return decorate


@layer("outer")
@layer("inner")
def operation():
    events.append("body")
    return 7


assert events == ["factory outer", "factory inner", "apply inner", "apply outer"]
assert operation() == 7
assert events[4:] == ["enter outer", "enter inner", "body", "exit inner", "exit outer"]
print(" -> ".join(events))
```

```text
definition: outer expression -> inner expression -> inner applied -> outer applied
call:       outer enters -> inner enters -> original -> inner exits -> outer exits
```

Both expressions are evaluated top to bottom; the returned decorators are applied bottom to top. `outer(inner(original))` describes the replacement nesting. `@A @B` is not generally equivalent to `@B @A`: validation before metrics means rejected arguments may not be counted, while metrics outside validation includes them. Timing outside a lock includes waiting for the lock; timing inside measures only the work after acquisition. The same observation distinction matters for caches, admission control and rate limiters.

An authorization check must precede any access to protected results, including cached results. Do not blindly put a cache outside authorization. A retry wrapper can replay a charge, email, write or other side effect. Idempotency, error classification, bounded retries, backoff and observability are separate system-design requirements, not automatic benefits of a decorator. This lesson does not implement automatic retry or treat decorators as an authorization boundary.

**Practice:** Write two harmless wrappers around a pure string function: one uppercases the result, the other prefixes `tag:`. Predict and compare `upper(prefix(fn))` with `prefix(upper(fn))`. Use a test whose outputs differ, rather than asserting both produce a string.

## 7. Metadata, signature inspection and static typing

### 7.1 What `wraps` really preserves

A generic wrapper typically has its own name, docstring, annotations, defaults and code. Metadata loss matters to documentation tools, error investigation, dependency injection and framework registration. `functools.update_wrapper(wrapper, wrapped, assigned=..., updated=...)` updates selected metadata and returns the wrapper; `functools.wraps(wrapped, ...)` is the convenient decorator factory for that operation. Defaults on 3.13 assign standard descriptive attributes (`__module__`, `__name__`, `__qualname__`, `__annotations__`, `__type_params__`, `__doc__`) when available, update the wrapper's `__dict__` and set `__wrapped__` to the immediately wrapped object. `__type_params__` copying was added in 3.12. It does not replace the wrapper's actual code, closure or call implementation. The metadata assignment/update is not a deep copy; mutable metadata may be shared. Copying custom attributes may also overwrite a wrapper's own attributes. `updated=()` avoids the default dictionary update when it is not desired.

`inspect.signature(fn)` normally follows `__wrapped__`; `follow_wrapped=False` disables that traversal, not every possible source of signature metadata. For example, a custom `__signature__` can still affect inspection. Do not rely on internal `__signature__` handling as portable enforcement. `inspect.unwrap(fn)` follows the chain and raises `ValueError` on a cycle; it is a debugging tool, not permission to bypass policy. Some native or unusual callables do not expose reliable metadata (`TypeError` or `ValueError` may occur when inspecting signatures). Only inspect trusted objects; dynamic attribute access and annotation resolution can invoke code. In 3.13, use `eval_str=False` unless trusted annotation evaluation is specifically required.

**Demonstration F — `demo_f_metadata.py`**

```python
import inspect
from functools import wraps


def original(record: dict, /, *, strict: bool = True) -> bool:
    """Return the selected policy flag for a synthetic record."""
    return strict


def wrong_decorator(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args)  # deliberately drops keyword arguments
    return wrapper


bad = wrong_decorator(original)
assert bad.__name__ == original.__name__
assert bad.__doc__ == original.__doc__
assert bad.__wrapped__ is original
assert inspect.unwrap(bad) is original
assert inspect.signature(bad) == inspect.signature(original)
assert tuple(inspect.signature(bad, follow_wrapped=False).parameters) == ("args", "kwargs")
assert inspect.signature(bad).bind({}, strict=False).arguments["strict"] is False
assert bad({}, strict=False) is True  # observed wrong behavior in this specimen
print("metadata:", inspect.signature(bad))
print("implementation shape:", inspect.signature(bad, follow_wrapped=False))
print("contract defect: caller requested False, wrapper returned True")


def correct_decorator(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper


assert correct_decorator(original)({}, strict=False) is False
```

The deliberately faulty specimen is tested to expose its mismatch; it is not an implementation to reuse. The independent oracle is that the documented `strict=False` must be honored. A signature equality test alone would have passed. The test checks the default override specifically because simply invoking the function with defaults would not expose the defect. `bind` maps provided arguments to parameters without calling the body. `apply_defaults()` on the resulting `BoundArguments` can fill omitted defaults for inspection, but need not be used to change the actual invocation. In particular, don't send positional-only parameters through a `**arguments` call.

### 7.2 Four separate compatibility questions

| Layer | Example evidence | What it cannot prove |
|---|---|---|
| Metadata | Same name/docstring/annotations, `__wrapped__` chain | Correct forwarding, exceptions, descriptor behavior |
| Introspected signature | `inspect.signature` and `bind` on representative inputs | Correct business output, type enforcement or side effects |
| Static type interface | `ParamSpec` + type-checker results | Correct runtime implementation, actual dynamic values |
| Behavioral contract | Normal, invalid, failure and state-isolation tests | Correctness for every possible input or environment |

Always verify all applicable layers. `wraps` can present misleading annotations if the decorator changes the return type. If the actual API changes, design an explicit new interface, update its documented metadata and static types consistently, or prefer an explicit adapter instead. Do not fabricate a matching signature to satisfy a framework check.

### 7.3 Typing interface-preserving decorators

`Callable[..., R]` expresses a return type with an unspecified parameter list, not preservation of the input parameter contract. `ParamSpec` represents the correlated parameters of a callable; `TypeVar` relates types between input and output. `Callable[P, R]` says that the callable accepts parameters described by `P` and returns `R`. `P.args` and `P.kwargs` annotate the corresponding forwarding variables together. The same `P` must describe both the accepted callable and the result. Type variables are not runtime values enforcing types; the type checker uses these declarations to reason about calls. `ParamSpec` was introduced in the standard library in Python 3.10. Python 3.12 also introduced generic type-parameter syntax, but this lesson uses the familiar explicit declarations for compatibility and clarity.

**Demonstration G — `demo_g_typed.py`**

```python
from collections.abc import Callable
from functools import wraps
from typing import ParamSpec, TypeVar

P = ParamSpec("P")
R = TypeVar("R")


def transparent(fn: Callable[P, R]) -> Callable[P, R]:
    @wraps(fn)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        return fn(*args, **kwargs)
    return wrapper


@transparent
def scale(value: int, /, *, factor: int = 2) -> int:
    return value * factor


result: int = scale(4, factor=3)
assert result == 12
print(result)
```

Read the annotation as “for any parameter specification P and result type R, accept a callable of that shape and return a callable of that same shape.” A suitable type checker should accept `scale(4, factor=3)` and reject `scale(value=4)`, `scale(4, 3)` and `scale("4", factor=3)`; the latter can still run at runtime if the underlying operations accept those objects. A runtime annotation is not a validator. To check this statically, create a separate negative fixture containing those calls, and run your already configured Module 11/08 type checker against the positive and negative fixtures. Record tool version and actual diagnostic output; do not add `# type: ignore` to make a negative fixture pass. Static-checker execution is a separate activity from running the Python demonstration.

For a parametrized factory, the generic relation must hold for **each** function the returned decorator receives. Do not accidentally tie the returned decorator to the first callable's signature. A typed closure factory can expose a callable protocol with a generic `__call__`, or use a correctly scoped `Callable[[Callable[P, R]], Callable[P, R]]` pattern as supported by the chosen checker; see the existing typing module for generic scoping. The class factory in the lab uses a generic method explicitly (with `P` bound through the method signature rather than the class). `Concatenate` from `typing` can express adding/removing leading positional parameters in appropriate APIs, but changing arbitrary keyword parameters is not a generic promise of `ParamSpec`. Prefer an explicit adapter when a public callable's signature genuinely changes.

## 8. Class-based function decorators and method binding

### 8.1 Two different patterns

The terminology is often confused. In `@Policy(config)`, constructing `Policy` makes a callable decorator instance; it then receives the original function through `__call__`. It can return a normal function wrapper or a different callable object. In `@Wrapper`, the class itself is the decorator callable: Python constructs `Wrapper(original)`, and the returned instance becomes the replacement. These are different designs, even though both use a class.

```text
Factory-object pattern                       Direct-wrapper-object pattern
Policy(config) -> policy instance            Wrapper(original) -> wrapper instance
policy.__call__(original) -> function        name -> wrapper instance
name -> returned function                    name(args) -> instance.__call__(args)
function descriptor available                no function descriptor by default
```

Do not conflate either with `@decorate_class class Model: ...`, where the object passed to the decorator is a class object. That is 26.04.

**Demonstration H — `demo_h_class_factory.py`**

```python
from functools import wraps


class Prefix:
    def __init__(self, prefix):
        if type(prefix) is not str or not 1 <= len(prefix) <= 16:
            raise ValueError("invalid prefix")
        self._prefix = prefix

    def __call__(self, fn):
        prefix = self._prefix  # snapshot immutable value at application time

        @wraps(fn)
        def wrapper(*args, **kwargs):
            return prefix + fn(*args, **kwargs)
        return wrapper


class Parser:
    def __init__(self, name):
        self.name = name

    @Prefix("job:")
    def describe(self, *, mode="local"):
        return f"{self.name}/{mode}"


first = Parser("a")
second = Parser("b")
assert first.describe(mode="test") == "job:a/test"
assert second.describe() == "job:b/local"
assert first.describe.__self__ is first
assert first.describe.__func__ is Parser.describe
print(first.describe(), second.describe())
```

When the class body executes, `Prefix("job:")` creates a policy instance. Calling that instance with the original `describe` produces a function. Later, attribute access on `first.describe` binds that wrapper function to `first`. The wrapper's first positional argument is now `first`, which is forwarded to the original function; `self` arrives at the correct object. The second instance uses the same class-level wrapper but a different bound instance. Capturing `prefix` at application time avoids repeated lookup of mutable policy configuration. It is a snapshot, not a guarantee that arbitrary external code cannot manipulate private attributes.

**Demonstration I — `demo_i_callable_wrapper.py`**

```python
from functools import update_wrapper
import inspect


class CallableWrapper:
    def __init__(self, fn):
        update_wrapper(self, fn, updated=())
        self._fn = fn

    def __call__(self, *args, **kwargs):
        return self._fn(*args, **kwargs)


@CallableWrapper
def triple(x):
    return x * 3


assert triple(4) == 12
assert inspect.signature(triple) == inspect.signature(triple.__wrapped__)


class BrokenBinding:
    @CallableWrapper
    def method(self, value):
        return value + 1


obj = BrokenBinding()
assert obj.method is BrokenBinding.method
try:
    obj.method(4)
except TypeError:
    print("callable instance did not bind the receiver")
else:
    raise AssertionError("unexpected implicit binding")
assert BrokenBinding.method(obj, 4) == 5
```

Here `@CallableWrapper` is effectively constructing an instance with the original function. `update_wrapper` copies selected metadata and records `__wrapped__`, but it does not add a function's descriptor protocol to the wrapper class. `obj.method` returns the same ordinary callable instance from the class namespace. Calling with `4` alone sends `4` as the first argument to the original method (the `self` slot), leaving `value` missing. Explicitly supplying the receiver works, but forcing users to do that would break the ordinary method API.

The easiest repair is to return a function wrapper as in H. If a callable-instance wrapper has a justified need for descriptor binding, it can implement a suitable `__get__`. This extension demonstrates why the descriptor—not merely `__call__`—is responsible for binding.

**Demonstration J — `demo_j_descriptor_wrapper.py`**

```python
from functools import update_wrapper
from types import MethodType
import inspect


class BindableWrapper:
    def __init__(self, fn):
        update_wrapper(self, fn, updated=())
        self._fn = fn

    def __call__(self, *args, **kwargs):
        return self._fn(*args, **kwargs)

    def __get__(self, instance, owner=None):
        if instance is None:
            return self
        return MethodType(self, instance)


class Worker:
    def __init__(self, offset):
        self.offset = offset

    @BindableWrapper
    def run(self, x, /, *, scale=1):
        return (self.offset + x) * scale


a = Worker(2)
b = Worker(10)
assert a.run(3, scale=2) == 10
assert b.run(3) == 13
assert a.run.__self__ is a
assert a.run.__func__ is Worker.run
assert tuple(inspect.signature(a.run).parameters) == ("x", "scale")
assert Worker.run(a, 3) == 5
print("descriptor binding restored for ordinary instance methods")
```

`MethodType(self, instance)` produces a bound method that supplies the receiver to the wrapper object's `__call__`. This small descriptor supports ordinary instance methods, not every `classmethod`, `staticmethod`, property, coroutine, or arbitrary descriptor composition. It does not automatically create per-instance wrapper state. Each bound method may retain a strong reference to its receiver; storing bound methods indefinitely can extend instance lifetimes. If you require additional protocols, implement and test them explicitly or choose a simpler function wrapper. Do not assign `__get__` on one wrapper instance expecting special lookup to behave as if it were implemented on the wrapper's type.

### 8.2 Combining with `classmethod`, `staticmethod` and `property`

A method descriptor already changes attribute access. For a decorator expecting an ordinary function, apply it closest to `def`, then place the descriptor decorator above it so it receives a function wrapper. Reverse order may give the decorator a descriptor object instead of the expected function. Even a callable descriptor does not necessarily expose an equivalent interface under every composition.

**Demonstration K — `demo_k_method_kinds.py`**

```python
from functools import wraps
import inspect


def function_only(fn):
    if not inspect.isfunction(fn):
        raise TypeError("expected a Python function")

    @wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper


class Calculator:
    @classmethod
    @function_only
    def kind(cls):
        return cls.__name__

    @staticmethod
    @function_only
    def double(x):
        return x * 2

    @property
    @function_only
    def label(self):
        return "calculator"


assert Calculator.kind() == "Calculator"
assert Calculator().kind() == "Calculator"
assert Calculator.double(3) == Calculator().double(3) == 6
assert Calculator().label == "calculator"
try:
    function_only(classmethod(lambda cls: cls))
except TypeError:
    print("unsupported decorator order rejected")
else:
    raise AssertionError("descriptor accepted as ordinary function")
```

This decorator demonstrates a narrow *object-kind* policy, not a complete synchronous function detector. In particular `inspect.isfunction` is also true for Python coroutine and generator functions. Use additional checks when the intended wrapper performs synchronous work around a completed result. Never evaluate properties just to discover their callable shape; inspect the trusted descriptor or known class definition as appropriate.

## 9. Shared mutable state, concurrency and lifetime

### 9.1 Choose what state means before adding a lock

Stateful decorators can count attempts, record an immutable configuration, or retain a reference to a diagnostics sink. Decide its scope explicitly: one application, one wrapped function, one instance, one request or one process. A counter inside a wrapper is not automatically isolated per request. A process-local counter is not a distributed total and a lock in one process does not synchronize other processes. Do not retain arguments or outputs in an ever-growing list; they can contain training records, credentials or large tensors. Use bounded aggregates with a defined reset or replacement lifecycle.

A read-modify-write operation such as `count += 1` is a logical compound update. Python does not provide a portable atomicity guarantee for arbitrary such operations. Do not rely on a particular CPython version, GIL scheduling or apparent success of a stress test. A free-threaded build makes these concerns particularly visible, but synchronization is required by the state contract even on a conventional build. Protect both updates and reads that must be consistent. Keep critical sections short; do not execute arbitrary business callbacks while holding a non-reentrant lock, because they can call back into the wrapper and deadlock. Use context managers to release locks on exceptions.

**Demonstration L — `demo_l_thread_state.py`**

```python
from collections.abc import Callable
from concurrent.futures import ThreadPoolExecutor
from functools import wraps
from threading import Lock
from typing import ParamSpec, TypeVar

P = ParamSpec("P")
R = TypeVar("R")


class AttemptCounter:
    def __init__(self):
        self._attempts = 0
        self._lock = Lock()

    def snapshot(self) -> int:
        with self._lock:
            return self._attempts

    def __call__(self, fn: Callable[P, R]) -> Callable[P, R]:
        @wraps(fn)
        def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
            with self._lock:
                self._attempts += 1
            return fn(*args, **kwargs)  # outside the lock
        return wrapper


counter = AttemptCounter()


@counter
def twice(x: int) -> int:
    return x * 2


@counter
def fail() -> None:
    raise ValueError("synthetic error")


with ThreadPoolExecutor(max_workers=4) as pool:
    results = list(pool.map(twice, range(100)))
assert results == [2 * x for x in range(100)]
try:
    fail()
except ValueError:
    pass
else:
    raise AssertionError("failure hidden")
assert counter.snapshot() == 101
assert AttemptCounter().snapshot() == 0
print("shared policy attempts:", counter.snapshot())
```

This design intentionally aggregates attempts from every function decorated with the same policy object. The definition of attempt is entry into the wrapper, even if argument binding or the body fails. It is not a success counter and not a guarantee that work is complete. `snapshot` is consistent at a point under the lock; other calls may change the number immediately after the lock is released. The result list is bounded at 100; the counter retains only an integer and lock. A separate `AttemptCounter()` starts at zero. The wrapped functions can still contain their own races; this lock protects only the aggregate. Do not expand its scope to serialize model inference inadvertently.

This test exercises concurrent use and checks exact observed count. It cannot prove the absence of races on all schedules, runtimes or builds. The correctness argument is mutual exclusion of every read/write of `_attempts` in the stated contract. The sample is intended for trusted synchronous callables; if applied to an async function it would count coroutine creation, not awaited execution. Do not hold a threading lock across `await`; use an async-aware design if the state requires it. A short non-awaiting event-loop operation is not a guarantee of thread safety when threads also access it.

### 9.2 State ownership design exercise

For an inference service, compare three designs: one `AttemptCounter` per worker process (local metric); a separate counter per decorated operation (isolated labels); request-scoped explicit context (no shared request data). Which information is actually needed? If you need per-instance state, storing a single counter in the decorator created inside a class body is incorrect. Prefer explicit instance composition or a typed instance-owned dependency. Weak references and descriptor-backed per-instance state introduce their own cleanup, equality, and synchronization issues; defer such complexity unless required.

## 10. Synchronous, asynchronous and lazy execution

### 10.1 Select a wrapper matching the callable's lifecycle

| Original callable | When substantive work occurs | Suitable wrapping strategy |
|---|---|---|
| Ordinary synchronous function | During the call | `def wrapper` and direct call |
| Native coroutine function (`async def` without `yield`) | When its coroutine is executed/awaited | `async def wrapper` and `await fn(...)` |
| Generator function | During iteration/resumption | Generator wrapper or explicit iterator instrumentation preserving protocol and cleanup |
| Async generator function | During async iteration | Async-generator-aware implementation; not a coroutine wrapper |
| Sync function returning an awaitable | The call and later awaiting may each do work | Explicit contract and separate policy; don't infer behavior only from syntax |

A synchronous wrapper around an `async def` can return a coroutine object and allow a caller to await it, but code before/after `fn(...)` measures coroutine construction rather than completion. It may also break framework coroutine detection. `inspect.iscoroutinefunction`, `isgeneratorfunction` and `isasyncgenfunction` are useful detection tools for trusted objects; wrappers, partials and marked functions can affect classification. Detection is not a complete guarantee of semantics, nor does it authorize calling a function merely to discover its return kind. This lesson uses distinct decorators for known sync and async contracts. A generic wrapper that calls every function and then decides whether to await is easy to get wrong: the returned object type, cancellation and scheduling contract can change.

**Demonstration M — `demo_m_async.py`**

```python
import asyncio
import inspect
from collections.abc import Callable, Coroutine
from functools import wraps
from time import perf_counter
from typing import Any, ParamSpec, Protocol, TypeVar

P = ParamSpec("P")
R = TypeVar("R")


class AsyncDecorator(Protocol):
    def __call__(self, fn: Callable[P, Coroutine[Any, Any, R]]) -> Callable[P, Coroutine[Any, Any, R]]: ...


def observe_async(events: list[tuple[str, float]]) -> AsyncDecorator:
    def decorate(fn: Callable[P, Coroutine[Any, Any, R]]) -> Callable[P, Coroutine[Any, Any, R]]:
        if not inspect.iscoroutinefunction(fn):
            raise TypeError("expected a coroutine function")

        @wraps(fn)
        async def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
            start = perf_counter()
            try:
                result = await fn(*args, **kwargs)
            finally:
                events.append(("finished", perf_counter() - start))
            return result
        return wrapper
    return decorate


async def main():
    events = []
    started = asyncio.Event()
    release = asyncio.Event()

    @observe_async(events)
    async def step(value, /, *, fail=False):
        if fail:
            raise ValueError("synthetic failure")
        return value * 2

    @observe_async(events)
    async def waiting():
        started.set()
        await release.wait()

    assert inspect.iscoroutinefunction(step)
    coro = step(3)
    assert events == []  # wrapper body has not yet run
    assert await coro == 6
    try:
        await step(1, fail=True)
    except ValueError:
        pass
    else:
        raise AssertionError("business exception swallowed")

    task = asyncio.create_task(waiting())
    try:
        await asyncio.wait_for(started.wait(), timeout=2)
        task.cancel()
        try:
            await task
        except asyncio.CancelledError:
            pass
        else:
            raise AssertionError("cancellation swallowed")
    finally:
        if not task.done():
            task.cancel()
            try:
                await task
            except asyncio.CancelledError:
                pass
    assert task.cancelled()
    assert len(events) == 3 and all(kind == "finished" and seconds >= 0
                                    for kind, seconds in events)
    print("observed completed, failed and cancelled await paths")


asyncio.run(main())
```

The generic `AsyncDecorator` protocol lets the returned policy accept separate parameter/result shapes on each application, just as the text decorator protocol in Section 11 does. The `Coroutine[Any, Any, R]` annotation describes a coroutine whose awaited result is `R`; `Any` is used for low-level yield/send channels that are not part of this example's contract. An `async def wrapper` annotated `-> R` returns a coroutine when called, producing an `R` when awaited. The timer starts inside the executed wrapper and includes the await duration, including time waiting for scheduling or I/O. It is elapsed wall time from a monotonic performance clock, not CPU time, GPU kernel time or exclusive model compute. No fixed time threshold is asserted. The event synchronization avoids guessing how long to sleep before cancellation. `finally` records exit for success, failure and cancellation; cancellation is not swallowed. `CancelledError` is a `BaseException` subclass in modern asyncio; propagate it after cleanup. The event list is only a bounded local fixture; a production sink needs concurrency, backpressure and failure policies. No lock is held across the await and no blocking sleep is used. An async cancellation request cannot forcibly stop arbitrary synchronous code; this demonstration uses cooperative suspension.

A sync `def` wrapper around a generator also sees generator creation rather than iteration. `yield from` can delegate to an ordinary generator in a specifically designed wrapper, but preserve `send`, `throw`, `close`, return value and cleanup semantics; async generators have different operations. For this module, explicitly reject unsupported callable kinds rather than claiming universal transparency. Revisit Module 12 for lazy execution contracts before designing such instrumentation.

## 11. Guided engineering lab — Bounded preprocessing tag decorators

**Goal:** implement the roadmap's prefix/tag exercise using both a closure-based factory and a class-based factory. Compare the decorator with explicit composition. Verify metadata, actual forwarding, deliberately changed return semantics, state separation, configuration validation, and failure propagation.

**Difficulty:** intermediate; prerequisites Sections 4–10, Module 11 callable typing and Module 09 test design. Use CPython 3.13, standard library only, a local CPU and scratch directory. No production data, framework, dependency installation or remote access. The synchronous function and tag contracts are narrow by design, rather than a general-purpose wrapper framework.

### 11.1 Requirements and contracts

- Tag is an exact `str` containing 1–16 ASCII letters, ASCII digits, `_` or `-`. A colon is automatically appended, never supplied by the caller. Reject non-strings with `TypeError`; reject empty, overlong or malformed strings with `ValueError` when configuring the factory.
- Supported inputs to decoration are **trusted ordinary Python synchronous functions** whose contract returns an exact `str`. Reject objects not detected as Python functions, declared coroutine functions, generator functions and async generator functions with `TypeError`. This is a developer-facing guard, not a security sandbox, exhaustive detection of disguised wrappers, or proof of return behavior. A synchronous function returning an awaitable or other object violates the contract and is rejected as an invalid result. Do not intentionally pass such callables; the lab does not take ownership of or clean up arbitrary returned resources.
- The result contract: original function is invoked exactly once per wrapper invocation; all parameters forwarded unchanged. Its successful output must be an exact `str` no longer than 128 characters. A non-string causes `TypeError`, too-long output causes `ValueError`. On success the result is `tag + ':' + original_result`, at most 145 characters. Empty original output is allowed. Exceptions from the original propagate unchanged; no retry, conversion or suppression.
- Validation of tag at factory construction does not validate function input; the domain function owns its own input semantics. Validation of the output occurs **after** invoking the original and cannot undo its side effects. Use pure preprocessing functions here. The output limit bounds the added formatting/result, not the original callable's computation or its allocations.
- Preserve advertised argument shape and appropriate metadata with `wraps`. The original function's semantic output changes deliberately. Its result remains a string, but callers expecting the old raw text must not silently switch APIs. Document the tag policy at registration or declaration. No untrusted user-supplied callable, module, attribute name or executable source is accepted.
- Class-based factory returns a function wrapper so normal instance-method binding continues to work. Reusing one factory applies the same configuration, not shared mutable request state. No global registry or unbounded history.

Examples:

| Tag | Original result | Outcome |
|---|---|---|
| `job` | `parse` | `job:parse` |
| `audit_1` | empty string | `audit_1:` |
| `x` repeated 16 times | `a` repeated 128 times | success, length 145 |
| empty, `a:b`, whitespace, Unicode non-ASCII letters, or 17 chars | not invoked | configuration `ValueError` |
| integer tag | not invoked | configuration `TypeError` |
| valid tag | 129 chars | output `ValueError` |
| valid tag | integer | output `TypeError` |
| valid tag | function raises | same exception propagates |

### 11.2 Decomposition and architecture

```text
configuration -> validate_tag -> validated immutable str
                                  |
                closure factory OR callable-class factory
                                  |
                    trusted callable-kind check
                                  |
                     wrap with metadata preservation
                                  |
request -> forward arguments -> original pure preprocessing
                                  |
                     check output contract -> prefix -> return
                     failure -> propagate (never retry)
```

Keep the domain logic independent of decoration. Share one output formatter so two decorator implementations do not drift. Return a typed decorator protocol whose call method is generic in parameters, so one factory can decorate different functions. Do not add class creation hooks or a registry here: the module project will compose explicit registrations later.

Before reading the solution, write the interface and three tests: one valid keyword-only call, one invalid tag, and one original failure. Predict the expected type of each exception and ensure the original does not execute on invalid configuration.

**Guided file 1 — `tagging.py`**

```python
import inspect
import re
from collections.abc import Callable
from dataclasses import dataclass
from functools import wraps
from typing import ParamSpec, Protocol

P = ParamSpec("P")


class TextDecorator(Protocol):
    def __call__(self, fn: Callable[P, str]) -> Callable[P, str]: ...


def validate_tag(tag: str) -> str:
    if type(tag) is not str:
        raise TypeError("tag must be str")
    if not 1 <= len(tag) <= 16 or re.fullmatch(r"[A-Za-z0-9_-]+", tag) is None:
        raise ValueError("invalid tag")
    return tag


def _format_tagged(tag: str, result: str) -> str:
    if type(result) is not str:
        raise TypeError("operation must return str")
    if len(result) > 128:
        raise ValueError("result exceeds 128 characters")
    return f"{tag}:{result}"


def tag_result(tag: str, result: str) -> str:
    """Explicit composition alternative, with the same formatting contract."""
    return _format_tagged(validate_tag(tag), result)


def _decorate(tag: str, fn: Callable[P, str]) -> Callable[P, str]:
    if (not inspect.isfunction(fn) or inspect.iscoroutinefunction(fn)
            or inspect.isgeneratorfunction(fn) or inspect.isasyncgenfunction(fn)):
        raise TypeError("expected an ordinary synchronous Python function")

    @wraps(fn)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> str:
        return _format_tagged(tag, fn(*args, **kwargs))
    return wrapper


def tagged(tag: str) -> TextDecorator:
    checked_tag = validate_tag(tag)

    def decorate(fn: Callable[P, str]) -> Callable[P, str]:
        return _decorate(checked_tag, fn)
    return decorate


@dataclass(frozen=True)
class Prefix:
    tag: str

    def __post_init__(self) -> None:
        validate_tag(self.tag)

    def __call__(self, fn: Callable[P, str]) -> Callable[P, str]:
        return _decorate(self.tag, fn)


def normalize(text: str, /, *, upper: bool = False) -> str:
    """Normalize a synthetic job label."""
    if type(text) is not str or type(upper) is not bool:
        raise TypeError("expected str and bool")
    if len(text) > 128:
        raise ValueError("input exceeds 128 characters")
    value = text.strip()
    return value.upper() if upper else value


@tagged("job")
def job_label(text: str, /, *, upper: bool = False) -> str:
    """Return a tagged normalized job label (job prefix)."""
    return normalize(text, upper=upper)


if __name__ == "__main__":
    class_label = Prefix("audit")(normalize)
    print(job_label("  parse  ", upper=True))
    print(class_label("  parse  "))
    print(tag_result("job", normalize("  parse  ", upper=True)))
```

The public factory `tagged` validates once and returns a generic decorator. `Prefix` is a frozen dataclass representing immutable policy under its normal interface; frozen dataclasses are not a security boundary. Its `__call__` applies the same private wrapping function used by the closure factory. The private helper accepts only previously validated tags; public entry points validate them. Both factories snapshot the tag when creating the wrapper. `TextDecorator` is a static protocol, not a runtime authorization check. `P` occurs in the generic call method and function parameter/return types, so the relationship is preserved separately for each decorated function. The callable result is still `str`, although content now follows the tagged contract. The domain function owns text validation and normalization; uppercase conversion can expand some Unicode text, so the wrapper independently enforces the result length. The exact-type checks intentionally disallow subclasses to avoid invoking overridden behavior in this narrow teaching contract; this is not a default policy for every API.

Note a subtle point: `tag_result("bad tag", normalize(...))` evaluates `normalize(...)` before entering `tag_result`. If an explicit composition must reject invalid policy before any work, validate the tag first or configure it in advance. The provided domain function is pure; both paths are compared only for valid tags. Compare exception timing as well as output when selecting an architecture.

**Guided file 2 — `test_tagging.py`**

```python
import inspect
import unittest
from dataclasses import FrozenInstanceError
from tagging import Prefix, tagged, tag_result, normalize, job_label


class TaggingTests(unittest.TestCase):
    def factories(self):
        return (tagged, Prefix)

    def test_normal_and_keyword_override(self):
        for factory in self.factories():
            with self.subTest(factory=factory):
                fn = factory("job")(normalize)
                self.assertEqual(fn("  parse  "), "job:parse")
                self.assertEqual(fn("  parse  ", upper=True), "job:PARSE")

    def test_argument_shape_and_forwarding(self):
        for factory in self.factories():
            def collect(first, /, *parts, suffix, **options):
                return f"{first}|{parts}|{suffix}|{options['mode']}"
            fn = factory("x")(collect)
            self.assertEqual(fn("a", "b", suffix="c", mode="d"), "x:a|('b',)|c|d")
            with self.assertRaises(TypeError):
                fn(first="a", suffix="c", mode="d")
            with self.assertRaises(TypeError):
                fn("a", mode="d")

    def test_metadata_and_actual_behavior(self):
        for factory in self.factories():
            fn = factory("job")(normalize)
            self.assertEqual(fn.__name__, normalize.__name__)
            self.assertEqual(fn.__doc__, normalize.__doc__)
            self.assertIs(fn.__wrapped__, normalize)
            self.assertIs(inspect.unwrap(fn), normalize)
            self.assertEqual(inspect.signature(fn), inspect.signature(normalize))
            self.assertEqual(tuple(inspect.signature(fn, follow_wrapped=False).parameters),
                             ("args", "kwargs"))
            self.assertEqual(fn("a", upper=True), "job:A")

    def test_invalid_configuration(self):
        for factory in self.factories():
            for value in ("", "a:b", "x" * 17, "a b", "a\n", "é", "\x00"):
                with self.subTest(factory=factory, value=value):
                    with self.assertRaises(ValueError):
                        factory(value)
            for value in (1, True, None, ["job"]):
                with self.subTest(factory=factory, value=value):
                    with self.assertRaises(TypeError):
                        factory(value)

    def test_boundary_and_empty_output(self):
        for factory in self.factories():
            fn = factory("x" * 16)(lambda: "a" * 128)
            self.assertEqual(fn(), "x" * 16 + ":" + "a" * 128)
            self.assertEqual(len(fn()), 145)
            self.assertEqual(factory("audit_1")(lambda: "")(), "audit_1:")

    def test_rejected_output(self):
        for factory in self.factories():
            with self.assertRaises(ValueError):
                factory("job")(lambda: "x" * 129)()
            with self.assertRaises(TypeError):
                factory("job")(lambda: 3)()

    def test_domain_validation_and_unicode_expansion(self):
        for factory in self.factories():
            fn = factory("job")(normalize)
            with self.assertRaises(TypeError):
                fn(4)
            with self.assertRaises(TypeError):
                fn("a", upper=1)
            with self.assertRaises(ValueError):
                fn("x" * 129)
            with self.assertRaises(ValueError):
                fn("ß" * 65, upper=True)

    def test_original_failure_identity_and_no_retry(self):
        for factory in self.factories():
            calls = []
            error = RuntimeError("synthetic failure")
            def fail():
                calls.append("called")
                raise error
            with self.assertRaises(RuntimeError) as caught:
                factory("job")(fail)()
            self.assertIs(caught.exception, error)
            self.assertEqual(calls, ["called"])

    def test_original_called_once_on_success(self):
        for factory in self.factories():
            calls = []
            def operation(value):
                calls.append(value)
                return value
            fn = factory("job")(operation)
            self.assertEqual(fn("a"), "job:a")
            self.assertEqual(calls, ["a"])

    def test_policy_independence_and_reuse(self):
        for factory in self.factories():
            policy = factory("a")
            first = policy(normalize)
            second = factory("b")(normalize)
            third = policy(lambda: "run")
            self.assertEqual((first("v"), second("v"), third()), ("a:v", "b:v", "a:run"))
        fixed = Prefix("a")
        with self.assertRaises(FrozenInstanceError):
            fixed.tag = "b"

    def test_method_binding(self):
        class Parser:
            def __init__(self, label):
                self.label = label

            @Prefix("job")
            def parse(self, /, *, mode):
                return f"{self.label}/{mode}"

            @tagged("audit")
            def report(self):
                return self.label

        one, two = Parser("a"), Parser("b")
        self.assertEqual(one.parse(mode="local"), "job:a/local")
        self.assertEqual(two.parse(mode="remote"), "job:b/remote")
        self.assertEqual(one.report(), "audit:a")
        self.assertEqual(two.report(), "audit:b")
        self.assertIs(one.parse.__self__, one)
        self.assertEqual(tuple(inspect.signature(one.parse).parameters), ("mode",))

    def test_reject_unsupported_callable_kinds(self):
        async def coroutine():
            return "x"
        def generator():
            yield "x"
        async def async_generator():
            yield "x"
        class CallableObject:
            def __call__(self):
                return "x"
        for factory in self.factories():
            for fn in (coroutine, generator, async_generator, CallableObject(), 3):
                with self.subTest(factory=factory, fn=fn):
                    with self.assertRaises(TypeError):
                        factory("job")(fn)

    def test_direct_composition_equivalence(self):
        for text, upper in (("  parse  ", False), ("data", True), ("", True)):
            expected = tag_result("job", normalize(text, upper=upper))
            self.assertEqual(tagged("job")(normalize)(text, upper=upper), expected)
            self.assertEqual(Prefix("job")(normalize)(text, upper=upper), expected)
            self.assertEqual(job_label(text, upper=upper), expected)
        self.assertEqual(tag_result("job", "parse"), "job:parse")
        with self.assertRaises(ValueError):
            tag_result("bad tag", "parse")
        with self.assertRaises(ValueError):
            tag_result("job", "x" * 129)


if __name__ == "__main__":
    unittest.main()
```

Run from the scratch directory containing both files:

```bash
python tagging.py
python -m unittest -v test_tagging
```

Expected program output:

```text
job:PARSE
audit:parse
job:PARSE
```

The test suite contains 13 test methods (with additional subtests). Read every failed assertion if anything differs. Several negative fixtures intentionally violate type annotations to test runtime boundaries; if you use a static checker, keep those fixtures separate from the positive type-checking target. Do not remove these tests or reinterpret expected values to match an incorrect implementation.

### 11.3 Walkthrough and verification strategy

1. `Prefix("audit")` validates the tag at construction. `Prefix.__call__` receives the function without calling it. `_decorate` rejects unsupported callable kinds before wrapper creation.
2. `@wraps(fn)` updates metadata on the new wrapper. Both the tag and function remain reachable via closure references. `class_label` is a normal function, not a `Prefix` object.
3. `class_label("  parse  ")` enters the wrapper. The domain function validates its input, strips whitespace and returns `parse`. `_format_tagged` checks result type/size and returns `audit:parse`.
4. `job_label("  parse  ", upper=True)` forwards the keyword unchanged. The domain returns `PARSE`; the wrapper prefixes it. The explicit composition path has the same valid result.
5. If the original raises, `_format_tagged` is not entered. If the original returns invalid output, the formatting boundary rejects it; any original side effects have already occurred. No retry is attempted.
6. A single tag policy can create multiple wrappers with different signatures; static generic method typing and runtime tests address different parts of the contract. Independent policy tests ensure no tag leaks between operations.

Test the contract with independent expected literals, not just equality between two implementations that share `_decorate`. Equivalence tests are useful but can miss shared defects. In a disposable copy, deliberately drop `**kwargs` from `_decorate` and predict which tests will fail. Restore it; then remove the result-length guard and predict the boundary/Unicode tests. Restore it; then invoke the original twice (before formatting) and predict the exact-once test failure. Never change the reference expectations to accommodate these faults. Re-run the correct implementation after restoration. Keep original evidence and corrected evidence clearly separated.

### 11.4 Lab deliverables and acceptance criteria

Deliver your independently typed `tagging.py`, `test_tagging.py`, a brief design note, and raw command/test output with environment details. The design note should explain why tags are validated before decoration, why text output validation comes after the original invocation, why ordinary function wrappers preserve binding, why annotation metadata alone is insufficient, and why the prefix changes content even though the type stays `str`. Explain when explicit composition is better. Add at least one negative test not listed above (for example, invalid variadic call or additional output-type failure). Run the existing and added tests and demonstrate that at least one controlled mutation is caught without AI. Restore the implementation and confirm tests pass. All mandatory tests, no uncontrolled code execution, exact-once contract, state independence and exception propagation are non-negotiable. The exercise is complete only after you can independently explain the three phases and reproduce a bug fix.

## 12. Independent exercises — progressive mastery

Complete these without copying the demonstrations or asking AI to generate the solution. All use the Section 3 environment, trusted local Python functions, synthetic data, and standard library only. Each exercise must have a separate implementation and test file, a short design decision, raw outputs and an explanation of at least one failure. Run `python -m unittest -v` from each exercise's scratch directory. Use at most 100 operations per concurrency exercise and four worker threads, 15-second process limits, no external I/O, and deterministic test oracles. Close executors and coroutines on completion. The hints are graduated: attempt the design first, use hint 1 only if blocked, then hint 2. No full solutions are supplied.

### E1 — Configurable observation decorator (foundation/intermediate)

**Objective:** construct a parametrized closure decorator that accepts a synthetic label and event sink; preserve the original's result and failures. Reuse Sections 4–6 and your earlier function and exception knowledge.

**Problem:** implement `observe(label, events)` returning a decorator for trusted synchronous functions. Use a nonempty label of at most 16 ASCII letters/digits/underscore/hyphen, validated at configuration. The sink is a local list supplied by the developer; append `(label, "begin")` on entry, `(label, "end")` when exiting (including failure). Do not record arguments, results, or exception messages. Preserve object identity of successful returns and exception identity. Do not hold references to any invocation arguments beyond the call. The list is a bounded test fixture, not a production sink.

**Tests and acceptance:** valid return (including a mutable object), keyword-only override, missing argument, original `ValueError`, two separately configured labels, invalid label, two wrappers composed in both orders. Verify no events at factory/application time and exactly two events per attempted call. Test that the event order reflects nesting and that exceptions are not suppressed. Show the original body ran once on success and once on body failure.

**Hint 1:** draw the three layers and place validation in the outer layer. **Hint 2:** put the original call in `try`, with completion observation in `finally`; return the original result.

### E2 — Callable-class configuration policy (intermediate)

**Objective:** implement a class-based decorator factory preserving method binding, static callable shape and state independence. Reuse Sections 7–8.

**Problem:** design an immutable `Suffix` policy accepting a 1–8 character ASCII digit string, then appending `#` and the suffix to successful exact-string results of at most 32 characters. Reject invalid configuration or result with explicit exceptions, and reject declared asynchronous/generator callable kinds. Preserve positional-only and keyword-only forwarding. Return a normal function wrapper, not a direct callable instance. No shared mutable state. Write an explicit `suffix_result` alternative; document the change in returned content.

**Tests and acceptance:** tag `"7"` + result `"parse"` gives `parse#7`; tag `"00"` + empty output gives `#00`; maximum output length 41; reject non-string config and non-ASCII/non-digit strings, 9 digits, and output of length 33. Test two different `Worker` instances with different fields, function metadata, both bound and unbound calls, independent policy objects, exceptions, and exact-once invocation. Add a typed protocol or generic `__call__` using `ParamSpec`. If the existing Module 11 checker is available, verify a positive fixture and a deliberately invalid call separately; otherwise record it as unverified and explain the expected diagnostics. Do not claim a type-checker result from runtime success.

**Hint 1:** implement validation and formatting as small pure functions. **Hint 2:** `__call__` should build and return a function, which is a descriptor when assigned to a class.

### E3 — Repair the misleading signature (intermediate/advanced)

**Objective:** independently debug a wrapper whose metadata looks correct but whose execution is wrong. Reuse Section 7 and Lesson 26.01.

The following is a deliberately faulty specimen to save as `broken_forwarding.py`. It is safe to run on fixed synthetic values; do not reuse it in real code.

```python
from functools import wraps
import inspect


def broken(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args, **{k: v for k, v in kwargs.items() if k != "strict"})
    return wrapper


@broken
def policy(record, /, *, strict=True):
    return strict


print(inspect.signature(policy))
print(policy({}, strict=False))  # intentionally wrong: True
```

**Tasks:** predict both lines; write a regression test expecting `False` for the explicit override, demonstrate that it fails, and repair the implementation without changing the public interface. Add positional-only and missing-required-parameter tests against a second trusted function. Verify name, docs, annotations, `__wrapped__`, and both forms of signature inspection. Explain why `bind` accepted the call but the original returned the wrong flag. Record red-to-green evidence and independently explain every changed line.

**Hint 1:** trace the keyword dictionary just before forwarding. **Hint 2:** the repair does not require `__signature__` manipulation or a new wrapper class.

### E4 — Thread-safe outcome accounting (advanced)

**Objective:** explicitly define state ownership and protect shared counters while preserving business behavior. Reuse Section 9 and Module 19.

**Problem:** create `OutcomeCounter`, a callable-class factory returning normal synchronous function wrappers. Maintain immutable snapshot values for `attempts`, `succeeded`, `failed`, `in_flight`. Entry increments `attempts` and `in_flight`; normal exit increments `succeeded` and decrements `in_flight`; exceptional exit increments `failed` and decrements `in_flight`, including `BaseException` exits if you define every non-return as failure. Never swallow a failure. Protect related updates and snapshot reads under a single lock; execute original functions outside it. Document the chosen counting policy, including calls rejected by the original binding. The local fixture assumes trusted functions and no asynchronous interruption during bookkeeping itself.

**Tests and acceptance:** run 100 fixed tasks with four workers: 80 return their input and 20 deliberately raise a `ValueError`; collect every future result/exception. After completion expect `(100, 80, 20, 0)`. At each snapshot verify `attempts == succeeded + failed + in_flight`, all nonnegative. Use `Event` synchronization to observe a blocked operation and check in-flight state, release the event in `finally`, and shut down the executor; use bounded waits, not sleep-based assertions. Demonstrate isolation between two counter objects and deliberate sharing when applying one policy to two functions. Test a nested call through the same policy so lock misuse is detectable under the process timeout. Explain why one successful run does not prove race freedom, why the lock does not protect business state, and why these totals are process-local.

**Hint 1:** transitions, not separate unrelated counters, define the invariant. **Hint 2:** do the short state update under the lock, release before invoking the function, and account for the outcome in exception/else paths or a carefully designed `finally`.

### E5 — Async instrumentation and architectural comparison (advanced)

**Objective:** design an async-only policy without changing awaitability, cancellation or business results. Reuse Section 10 and Module 19.

**Problem:** implement `observe_async(label, sink)` for trusted native coroutine functions, with validated label and a bounded synthetic sink. Record start and terminal outcome (`success`, `error` or `cancelled`) but no argument values or secrets. Do not execute the underlying function before awaiting. Do not suppress cancellation. Reject sync and async-generator functions at decoration time. No blocking sleeps or locks across awaits. Include an elapsed duration if desired, but make no numeric performance promise.

**Tests and acceptance:** verify `inspect.iscoroutinefunction` on the wrapper, no events after creating a coroutine before awaiting, correct keyword forwarding, original exception identity, cancellation after an `Event` confirms the body has started, exactly one terminal event, and task cleanup. Use `asyncio.wait_for` on synchronization events and bounded process execution. Compare with an explicit `async with` or caller-level `try/finally` observation scope. Write a short ADR: if only one call site needs observation, prefer explicit composition; if many trusted callables require the same uniform policy, justify decoration with the real contract and tests. Do not benchmark network or model calls.

**Hint 1:** use `async def wrapper`, not a synchronous function returning a coroutine. **Hint 2:** handle `asyncio.CancelledError` distinctly and re-raise it; place deterministic local cleanup where it cannot silently replace the original outcome.

## 13. Systematic debugging and failure analysis

Start with a reproducible input and the smallest failing contract. Identify whether the failure happened during decoration or invocation. A failure at import time usually indicates configuration validation, unsupported callable kind, missing returned decorator, or a decorator application error. A failure during a call may be in forwarding, original business logic, post-processing, descriptor binding or cleanup.

| Symptom | Likely investigation | Corrective direction |
|---|---|---|
| Decorated name is `None` | Missing `return wrapper` at application time | Return the replacement; test `callable` and behavior. |
| Function unexpectedly runs at import | Wrapper body called rather than returned | Separate definition/application/call; trace events. |
| `TypeError` missing `self` or argument | Callable instance lacks descriptor binding; misplaced decorator | Inspect `type`, static class member and bound method; use function wrapper. |
| Correct signature but wrong output | Dropped or changed `kwargs`, default override lost | Verify against independent contract literals. |
| Correct output but wrong return identity | Copied or transformed result unintentionally | Return exact object for transparent contracts. |
| Exception disappears | Broad catch, fallback return, return from `finally` | Narrow catch, propagate or explicitly specify a new error contract. |
| Async caller receives coroutine from wrong wrapper or framework treats it as sync | Inspect wrapper kind; trace await timing | Native async wrapper; reject unsupported callable kinds. |
| Unawaited coroutine warning | Coroutine created without await/close | Fix ownership and execution path; do not hide warning. |
| Counter differs across requests | Shared class/factory state or unsynchronized updates | Define ownership, use lock or explicit request dependency. |
| Deadlock/hang | Lock spans callback or await | Move arbitrary work outside lock; bounded reproduction. |
| Docs show surprising signature/annotation | `wraps` copied stale metadata, custom `__signature__`, wrapper chain | Compare actual calls and chain; correct public contract. |
| Large memory retention | Wrapper closure, bound methods or event history holds objects | Remove unneeded captured data; use bounded metrics and explicit lifecycle. |

Debugging workflow:

1. Run the original pure function independently on the same synthetic data, then compare with the public decorated path. Access `__wrapped__` only in an authorized test, never as a production policy bypass.
2. Inspect `inspect.signature` with and without unwrapping, `inspect.unwrap`, and the type of the class attribute using `inspect.getattr_static` when investigating descriptors. Do not dump closure values, object dictionaries or arguments from real services.
3. Write the smallest negative or regression test first. Include an explicit non-default keyword and an error case, not only a default success path.
4. Trace entry, forwarding, return and exit; for async operations include scheduling/await/cancellation events. For concurrency use deterministic events rather than random delay guesses.
5. Change one cause, re-run the failing test and full suite. Check that no test was deleted, weakened or converted into a mock of the behavior being verified. Record the fix and residual limits.

## 14. Performance, resource management and engineering trade-offs

### 14.1 Cost model

Suppose a synchronous function has cost `T(n)` for input size `n`; a wrapper forwarding `a` positional and `k` keyword arguments introduces a forwarding cost depending on argument handling, a call overhead and its extra work. An ordinary single wrapper that does constant bookkeeping adds bounded per-call logic; do not claim that tuple/dict handling is always constant in argument count. With `d` nested wrappers, the logical extra call depth grows with `d`; argument forwarding overhead may repeat at each layer. A tag decorator creates a new string of length `t + 1 + m` for tag length `t` and output length `m`, so its formatting time and result allocation are proportional to the produced text (under the ordinary string cost model). In our lab `t <= 16`, `m <= 128`, hence at most 145 characters, not necessarily 145 bytes. The original work is not bounded by this output-size check. Unicode case conversion can expand the input and must be treated as separate work.

A decorator is often created once per executed definition, then called many times. Closures, class instances, metadata, locks and retained objects have memory costs. Holding a large model reference or a bound method can extend lifetime. A process-local counter holds a small aggregate, not a history proportional to the number of calls, although arbitrary-precision integers may grow with magnitude. Caching, queues or event buffers require explicit size bounds and eviction policies. Exact allocation sizes, frame representations and specialization are CPython implementation details deferred to Module 27; don't reason from fixed byte counts without measurement.

### 14.2 Measure without drawing universal conclusions

**Demonstration N — `demo_n_benchmark.py`**

```python
from functools import wraps
from statistics import median
from timeit import repeat


def direct(x):
    return x + 1


def passthrough(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper


wrapped = passthrough(direct)
assert direct(3) == wrapped(3) == 4
number = 50_000
runs = 5
# Small warm-up: do not include it in the measured repetitions.
for _ in range(1_000):
    direct(3)
    wrapped(3)

samples_direct = repeat("direct(3)", globals=globals(), repeat=runs, number=number)
samples_wrapped = repeat("wrapped(3)", globals=globals(), repeat=runs, number=number)
ns_direct = median(samples_direct) * 1e9 / number
ns_wrapped = median(samples_wrapped) * 1e9 / number
print("direct seconds per batch:", samples_direct)
print("wrapped seconds per batch:", samples_wrapped)
print(f"median ns/call: direct={ns_direct:.1f}, wrapped={ns_wrapped:.1f}")
print(f"estimated median difference ns/call: {ns_wrapped - ns_direct:.1f}")
```

The units: `timeit` reports seconds for a batch; multiply by one billion and divide by 50,000 to obtain average nanoseconds per iteration in that batch. The median across five such averages is the reported estimate. This includes loop/measurement context and is not a precise decomposition of interpreter costs. `timeit` normally disables garbage collection during measurement; that can change behavior relative to real workloads. The two runs are sequential and not interleaved; scheduling, CPU frequency, interpreter warm-up and other effects may differ. There is no assertion that one is faster or a fixed overhead. Negative differences are possible from noise. This is a bounded teaching microbenchmark, not a production latency measurement. If you need an engineering decision, use representative workloads and the benchmarking methods of Module 21, document repeatability, and profile the whole service. Compare timing of actually awaited operations, not just creation of coroutine objects.

### 14.3 Design choices

| Approach | Good fit | Main trade-off |
|---|---|---|
| Direct function call | One operation, no cross-cutting behavior | Most explicit, but repeated concerns may proliferate. |
| Explicit composition | Call-site-specific policy and visibly changed output | More explicit arguments, easier tracing. |
| Closure-based factory | Small stable policy applied to many functions | Hidden captured state, lifetime, wrapper stack. |
| Callable-class factory returning function | Structured configuration, reusable state ownership | More code and state discipline; normal method binding retained. |
| Callable-instance wrapper with descriptor | Justified object identity or specialized binding requirements | Harder interoperability, typing, introspection and lifecycle. |
| Context manager or explicit dependency | Scope-based resource management, request context, async cleanup | More explicit call-site code, less implicit wrapping. |

Prefer the least powerful mechanism satisfying the actual requirement. An advanced decorator is not inherently an architectural improvement. If an engineer cannot explain where a policy begins, ends and fails, or how to test it without mocking away the behavior, the abstraction needs revision.

## 15. Version, runtime, security and production considerations

### 15.1 Compatibility and evidence

| Feature | Documented availability / scope | What to verify in your environment |
|---|---|---|
| Function decorator syntax | Python 2.4 onward; expression grammar generalized in Python 3.9 | Actual parsing in supported interpreters; lesson uses ordinary forms. |
| `functools.wraps` / `update_wrapper` | Python 3 standard library; modern `__wrapped__` behavior and type-parameter metadata evolved over releases | Verify metadata actually used by framework; `__type_params__` assignment default from 3.12. |
| `inspect.signature` / `follow_wrapped` | 3.3 / 3.5 respectively; `eval_str` added 3.10 | Native callable coverage and trusted inspection; inspect actual wrapper. |
| `ParamSpec` | 3.10 standard library | Type checker/version support separately; no runtime enforcement. |
| Generic type-parameter syntax | 3.12; not required in this lesson | Older parsers reject new syntax; choose a documented floor. |
| Coroutine functions and `await` | 3.5; `asyncio.run` 3.7 | Framework coroutine detection and cancellation; async generator is not a coroutine. |
| `asyncio.CancelledError` | Subclass of `BaseException` since 3.8 | Correct cleanup and propagation; do not catch it as an ordinary business error. |
| `dataclass(frozen=True)` | 3.7 standard library | Ordinary assignment rejection; not a security boundary. |
| Conventional versus free-threaded CPython | Experimental optional free-threaded build introduced in 3.13 | Test actual build and synchronization; do not extrapolate from GIL-enabled execution. |

The common teaching baseline is CPython 3.13. Language-level decorator application, closures, functions, and descriptors are documented Python behavior; CPython's implementation, optimization, metadata details for native callables and performance costs can vary. Standard-library availability does not prove an application is portable. Test the exact interpreters and operating systems promised by your application. No alternative implementation, free-threaded build, or cross-version support is asserted here. Use a security-maintained release and your Module 24 compatibility policy for actual production deployment. No need for a debug or JIT build for this lesson.

### 15.2 Security and reliability rules

- Decorator configuration at import/definition time must be predictable, bounded, and side-effect conscious. Do not dynamically import a module, evaluate a string, or execute arbitrary code selected by untrusted config. Use explicit allowlisted operations in later lessons.
- Only decorate trusted callables. Inspecting `__wrapped__`, annotations, callable attributes or custom metadata may trigger code. Never let a request choose arbitrary attribute names to discover, unwrap, or invoke. `__wrapped__` is convenient for debugging but is not a protected security capability; access control belongs at a trusted service boundary.
- Never log all `args` or `kwargs`, return values, local state or raw exceptions by default. Synthetic fixed labels and aggregate metrics are safer; define retention, access control and redaction for real diagnostics. Avoid exposing secrets in docstrings or defaults when publishing metadata.
- Preserve exceptions or intentionally document a new exception contract. Ensure observer failures do not accidentally mask business results; don't turn unexpected failures into successful results. If a security check fails, do not fall back to unprotected execution.
- Validate configuration and actual runtime inputs at the appropriate boundary. An annotation, `wraps`, a frozen object or a successful signature check does not establish trust. Prefixing a string is not output escaping or sanitization for HTML, SQL, shell or other contexts. Use correct encoding, parameterization and destination-specific validation.
- No automatic retries on arbitrary operations; retrying model requests may consume additional tokens or repeat tool calls and writes. No uncontrolled queue growth, unbounded diagnostic history, or locks spanning unknown work. Check thread/task ownership and resource cleanup. Treat instrumentation as part of the reliability budget.

## 16. Real-world engineering applications

| Domain | Concrete use | Engineering boundary |
|---|---|---|
| Software/backend engineering | Measure a service function's elapsed time or attach a bounded diagnostic label | Preserve public shape, return and exception contract; use explicit middleware if request policy belongs there. |
| Data engineering | Record stage-level completion for trusted transformation functions | Do not capture records or turn failed jobs into apparent successes; lazy generators require separate observation. |
| ML engineering | Wrap a pure feature transform or metric computation with scoped instrumentation | Do not alter tensor/array identity or numerical semantics accidentally; avoid copying huge outputs. |
| MLOps / platform engineering | Shared callable interface checks or aggregate worker metrics | Counters are local, not fleet totals; deployment compatibility and distributed metrics need independent design. |
| DevOps / SRE | Attach bounded timing or operation outcome signals to trusted handlers | Control overhead and cardinality; distinguish application elapsed time from host/system measurements. |
| Generative AI engineering | Measure awaited LLM-call duration or count attempts using metadata-safe wrappers | Token count and cost must come from actual usage data; retry policy can duplicate costs. |
| Agentic AI | Observe an approved tool adapter's invocation and failure | Never make a decorator the sole authorization mechanism or execute an arbitrary discovered callable. |
| AI infrastructure | Wrap a local inference adapter to count requests under a defined contract | CPU/GPU timing, queue wait, batching and worker boundaries require more than a function timer. |

These are architectural applications, not claims that the small exercises provide production-ready middleware, a secure plugin system or an observability platform. Stage project 06 (reusable Python validation library) benefits from well-typed wrappers and negative tests; project 09 (plugin-based task execution engine) benefits from clear callable contracts and explicit registration; project 10 (production Python application) benefits from controlled, testable observation. The Module 26 explicit-registry/declarative API lab will reuse signature and callable-contract verification rather than hiding registration behind unnecessary metaprogramming.

## 17. Independent knowledge assessment and answer guide

Answer first without notes or AI. For code reasoning, predict before running. Score each response 0 (incorrect), 1 (partially correct), or 2 (correct with explanation). Review the guide only after completing your first attempt.

1. What does `@factory("x")` evaluate, and when? Distinguish factory evaluation, application and invocation.
2. What is the order of expressions, application and calls for `@outer("a")` above `@inner("b")`?
3. Why is `@deco` not interchangeable with `@deco()`?
4. What happens if a factory captures a mutable dictionary and another function later changes it?
5. How do you create separate call counters per wrapped function instead of shared counters per decorator object?
6. Why can a wrapper silently use the wrong default even when `inspect.signature` reports the original signature?
7. What does `functools.wraps` preserve? What does it not preserve?
8. What do `inspect.signature(...).bind` and `inspect.unwrap` do? Why are they not behavioral or authorization checks?
9. Explain `ParamSpec`, `Callable[P, R]` and `TypeVar` using a forwarding example. Are they runtime validators?
10. Compare a class factory `@Prefix("job")` returning a function with `@CallableWrapper` returning a callable instance.
11. Why does a normal function wrapper bind `self`? How can a callable object support ordinary instance binding?
12. Which order is appropriate for `@classmethod` and a decorator accepting ordinary functions, and why?
13. When is `try/finally` useful in observation? How can it change an exception outcome?
14. Why does a synchronous wrapper around an async function not measure actual awaited execution? How should cancellation be handled?
15. Why is `count += 1` not a portable thread-safety guarantee? What should a lock protect?
16. What is the upper result-length bound for the guided lab, and why is it not an execution or memory limit for the original function?
17. Why is a class-level decorator counter not necessarily per-instance? What simpler design would make state ownership explicit?
18. When should you use direct composition instead of a decorator? Give a concrete preprocessing example.

<details>
<summary>Answer guide — open only after independent attempt</summary>

1. Factory receives `"x"` while the definition executes, returns a decorator; decorator receives the new function; returned replacement is bound to the name. The wrapper is invoked later.
2. Evaluate outer then inner; apply inner then outer; call enters outer then inner then body and exits in reverse for normal nesting. Failure handling depends on wrappers.
3. `@deco` calls `deco(original)`; `@deco()` evaluates `deco()` first and then calls the returned decorator with the original.
4. The closure retains a reference, so mutation can be visible. Snapshot the validated immutable settings if that is the desired policy.
5. Allocate the counter inside the application function or create a separate policy per function. Factory- or class-level state can be shared deliberately.
6. `wraps` can expose the original through `__wrapped__`, even when implementation drops kwargs. Test an explicit keyword value differing from its default.
7. Copies selected descriptive metadata and sets `__wrapped__`; does not copy runtime argument enforcement, function body, result semantics, static types or descriptor behavior onto an arbitrary object.
8. `bind` maps arguments to parameters or rejects shape; `unwrap` follows wrapper references. Neither validates types/business behavior nor authorizes bypassing a wrapper.
9. `P` describes callable parameters, `R` the result type, and forwarding keeps the same relationship for input and output callable. Runtime Python does not automatically enforce annotations.
10. The former constructs a configured decorator and returns a function wrapper; the latter constructs a replacement callable instance using the original function. They have different descriptor behavior.
11. Functions implement `__get__`; ordinary callable instances need an appropriate descriptor implementation (or should return a function wrapper). `__call__` alone is insufficient.
12. Place `@classmethod` above the ordinary function decorator; the latter receives a function and classmethod wraps the returned function to bind the class.
13. `finally` executes on normal and exceptional exits for cleanup. A new exception or return in cleanup can replace/suppress the original outcome.
14. Calling an async function creates a coroutine; the original work occurs on execution. An `async def` wrapper should await the callable, perform cleanup and propagate cancellation.
15. Compound updates are not promised atomic by Python. Protect all consistent reads/updates of shared state with a lock and execute arbitrary business code outside it.
16. `16 + 1 + 128 = 145` characters. The function can do arbitrary work or allocate a larger value before rejection; Unicode bytes differ from character counts.
17. The decorator is created at class-body execution and reused by bound methods across instances. Use an instance-owned typed dependency or explicit context if state must be independent.
18. Direct `tag_result("job", normalize(text))` is clearer when one call site needs a changed result. A uniform validated policy across many trusted functions may justify a factory.

</details>

## 18. Mastery verification, AI-assisted coding and curriculum handoff

### 18.1 Evidence and independent defence

Before declaring the lesson mastered, produce a local learning evidence record (use the approved shared template when available; the following fields describe lesson-specific evidence). Include exact commands, Python implementation/version/build, OS/architecture, source version or local commit, actual stdout/stderr, test names and outcomes, timeouts, any failures and repairs, and compatibility configurations not run. Keep synthetic data only. Label expected behavior, actual observation, inference and unverified assumption distinctly. Do not upload secrets, environment dumps, unrelated source or real request payloads. Report optional static-checker version and diagnostics separately. Microbenchmark results must include raw repeats and environment, not only a claimed percentage improvement.

Perform these independent checks:

- From an empty file, implement a new parametrized decorator preserving argument/return/exception behavior. Predict factory and application order, then demonstrate the trace.
- Implement a class-based factory and demonstrate method binding with two instances. Explain the difference from a callable object lacking `__get__`.
- Diagnose a broken decorator using a failing regression test, not metadata alone. Verify one controlled mutation is detected, restore the correct implementation, and run the full suite.
- Implement the async exercise and counter exercise independently; explain cancellation, lock scope, state ownership and what the tests cannot prove.
- Explain a simpler explicit alternative, including the difference in configuration validation timing and semantic return contract. Identify the trust boundary and why introspection is not authorization.

AI can be used **after** your independent attempt for review or explanation, not as a substitute for engineering reasoning. Save the original tests and baseline. Compare every proposed diff; verify actual commands, inspect changed wrapper behavior, require a negative test for each changed contract, and reject test deletion, overbroad mocking, swallowed exceptions, weakened assertions, fabricated compatibility claims and unnecessary dependency installation. Ask AI to explain a suggested fix, then reproduce it without AI, alter the requirement, and defend every line. Maintain a short record of AI assistance, independently verified findings and rejected suggestions; never let AI-generated test success replace actual execution.

### 18.2 Lesson completion gate

| Requirement | Observable acceptance evidence |
|---|---|
| Prerequisites | Independently demonstrate Section 2 concepts or complete remediation. |
| Theory and execution | Predict and execute every demonstration; explain all expected failures and actual deviations. |
| Guided lab | All 13 test methods and at least one independent negative test pass; raw evidence retained. |
| Independent exercises | E1–E5 implemented and tested against their stated acceptance criteria, with no-AI defence. |
| Metadata, typing and behavior | Show signature and unwrap evidence, explain static contract, execute actual checker fixtures when required by available governance; unresolved checker evidence must be recorded. |
| Safety and correctness | No untrusted callable execution, uncontrolled side effects, hidden cancellation, lost errors, unsafe shared state, or privacy leaks. |
| Quality assurance | Red-to-green regression and controlled mutation detection; no deleted/weakened tests. |
| Assessment | Suggested threshold 30/36 (at least 83.3%), with full answers to questions 1, 6, 9, 11, 14 and 15 after remediation. |
| Reproducibility and defence | Exact environment/commands/results, one independent bug fix, clear decision comparing a decorator and explicit composition. |

The numerical threshold is a proposed lesson-level learning aid, not a replacement for the stage's approved requirements. Any correctness, security, cancellation, synchronization, or mandatory evidence blocker overrides the score. If an interpreter, approved template or checker required by the governing curriculum is missing, record the gap and seek remediation; do not claim verified compatibility or complete mastery. Do not mark the stage project or module completed merely because the supplied examples run.

### 18.3 Downstream lesson

Continue only after the applicable learning and curriculum gates are satisfied. The next scheduled topic is [26.04 — Class Decorators and Class Factories](04-class-decorators-and-class-factories.md). It moves from decorating **functions using a class** to decorating **class objects** and generating classes when justified. Keep these concepts separate: a function wrapper does not construct a new class, and a class factory does not necessarily instantiate the class it returns. Later lessons compare subclass hooks, dynamic classes and metaclasses with explicit registration and ordinary composition.
