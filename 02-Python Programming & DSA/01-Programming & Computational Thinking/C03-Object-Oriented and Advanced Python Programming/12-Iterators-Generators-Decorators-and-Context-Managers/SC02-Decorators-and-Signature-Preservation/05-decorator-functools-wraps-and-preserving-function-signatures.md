# 12.05 — Decorators, `functools.wraps` and Preserving Function Signatures

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `12-Iterators-Generators-Decorators-and-Context-Managers/`  
**Subcategory:** `SC02-Decorators-and-Signature-Preservation/`  
**File:** `05-decorator-functools-wraps-and-preserving-function-signatures.md`  
**Category position:** 41/69 · **Module position:** 06/14  
**Learning baseline:** Python 3.13 · **Estimated study:** 4–6 hours, excluding remediation.

## 1. Purpose and learning outcomes

Suppose a model-serving library exposes a function `predict(text, *, threshold=0.5)`. You add a timing decorator. Calls still work, but the documentation generator reports a function named `wrapper` with parameters `*args, **kwargs`. The IDE no longer knows which arguments callers may supply. A framework might incorrectly derive its input interface. Worse, a later engineer could restore the displayed signature while accidentally discarding `threshold`. A reassuring signature is not evidence that the callable actually behaves correctly.

A decorator is a transformation of a callable. When the transformation is intended to be transparent, the engineering objective is to retain the original public contract while adding a narrowly defined behavior. There are four distinct dimensions: identifying metadata, introspection, static typing and execution. You will learn to implement and verify each rather than treating `@wraps` as a universal solution.

After this lesson you should be able to:

- Explain function metadata and demonstrate exactly what a naïve wrapper loses.
- Use `functools.wraps` and `update_wrapper`, explain their defaults, and trace `__wrapped__` chains.
- Inspect parameter kinds, annotations, defaults and return annotations using `inspect.signature` and `Signature.bind`.
- Explain why displayed signatures do not alter the actual argument-binding mechanism.
- Use `ParamSpec` and `TypeVar` to express a reusable input/output type relationship without erasing the callable's contract.
- Preserve arguments, result identity and target exceptions; distinguish added side effects and failures from original behavior.
- Implement and test a typed, metadata-preserving synchronous timing adapter; distinguish call timing from deferred generator or coroutine work.
- Review generated wrappers, reproduce failures and defend a design without AI assistance.

## 2. Prerequisites, scope and readiness

The immediate prerequisites are `04-decorators.md` and M11 `10-param-spec-and-typing-callable-interfaces.md`. You also need M04 functions, scope, closures, positional-only and keyword-only arguments; M06 exceptions; M10 bound methods; M11 static versus runtime validation; M09 basic unit tests. The preceding M12 lessons establish generators, lazy consumption and cleanup. This lesson does not assume advanced descriptor or interpreter knowledge.

Before continuing, hand-write a decorator that prints a fixed label and returns `fn(*args, **kwargs)`. Decorate a function accepting a positional-only value and keyword-only flag. Explain why the wrapper runs only when called, why `return` matters, and where an invalid keyword is rejected. Then explain what `Callable[[int], str]` means, what a `TypeVar` relates, and why annotations cannot reject untrusted JSON. If you cannot do so, revisit the owning lesson. Do not substitute a copied wrapper for prerequisite understanding.

| Boundary | Owning lesson |
|---|---|
| Basic decorator syntax, factories, stack order and instrumentation policy | 12.04 |
| Parameter and return relationships, advanced `Concatenate` | M11.10; application here |
| Generator delegation, closure and resource ownership | 12.03, 12.08 |
| Context managers and dynamic cleanup | 12.06–07 |
| Descriptors and method lookup | M13.11 |
| Callable objects and ABCs | M13.07–08 |
| Async wrappers, concurrency and runtime internals | M19, M26–27 |
| Public API compatibility and deeper architecture | M16, M22 |

The original authoring sequence for M12 is 01 → 02 → 03 → 08 → 04 → 05 → 06 → 07, then project and support files. The roadmap study sequence is 01 → 02 → 03 → 06 → 07 → 08 → 04 → 05. For learning, follow prerequisite order, not creation timestamps. The present file is a bridge to the lazy-log-stream and timing-decorator project; it does not implement that complete project.

## 3. Study workflow and environment

Use a supported patch release in the Python 3.13 series. In a disposable workspace, check `python --version`; create a virtual environment with `python -m venv .venv` if needed and activate using the M08 platform-specific instructions. Use standard-library modules for the runtime demonstrations. A compatible, pinned mypy or Pyright installation is required for the static-checker activity; use the approved tooling from M11, record its version, and do not disable diagnostics to make the exercise pass.

Predict first, hand-write, run, compare, alter one variable, write an independent test, and explain. Run examples without `-O`. Assertions in demonstration code check results; they are not runtime validation at a trust boundary. Unless otherwise indicated, each Python block is an independent script. The guided implementation, unit tests and checker fixtures are explicitly named temporary workspace files. No new files need to be added to the curriculum tree.

Use local synthetic data only. Do not log arguments, raw request bodies, model outputs, prompts, headers, access tokens or secrets. Do not introspect arbitrary untrusted plugin objects, evaluate untrusted string annotations, or dynamically generate executable signatures from user text. The examples use bounded loops, no network, no real models, no paid APIs and no persistent background processes. Remove only your own temporary artifacts after saving non-sensitive evidence.

## 4. First principles — function objects and metadata

A function is a callable object. Its code describes the execution; its parameter structure determines binding; its attributes describe it to other software. Metadata is information about that object, not necessarily about the object that was originally intended to occupy its name.

Consider `def scale(value: int, /, *, factor: int = 2) -> int`. The name `scale` is a binding to a function. The function stores the docstring, annotations and defaults. Rebinding `scale` to a wrapper does not turn that wrapper into the original function object.

| Attribute | Meaning for ordinary Python functions |
|---|---|
| `__name__` | Short function name |
| `__qualname__` | Qualified lexical name, including nesting or class context |
| `__module__` | Name of the defining module |
| `__doc__` | Documentation string or `None` |
| `__annotations__` | Annotation mapping, not automatic validation |
| `__type_params__` | Tuple of type parameters for modern generic definitions; empty for ordinary non-generic functions |
| `__dict__` | Additional writable attributes on the function object |
| `__defaults__` | Defaults for trailing positional parameters, or `None` |
| `__kwdefaults__` | Keyword-only defaults, or `None` |
| `__code__` | Code object defining the executable body and its parameter structure |
| `__globals__` | Global namespace used by the function |
| `__closure__` | Captured cell tuple or `None` |

### Demonstration 1 — Inspect an original function

```python
from inspect import signature


def scale(value: int, /, *, factor: int = 2) -> int:
    """Scale a synthetic measurement."""
    return value * factor


print(scale.__name__)
print(scale.__doc__)
print(signature(scale))
assert scale.__kwdefaults__ == {"factor": 2}
assert scale.__annotations__["return"] is int
```

Expected output: `scale`, `Scale a synthetic measurement.`, `(value: int, /, *, factor: int = 2) -> int` on successive lines. The `value` parameter must be positional; `factor` is keyword-only and defaults to 2. The return annotation is a contract for static tools, not an automatic check. `scale(3, factor=4)` returns 12; `scale(value=3)` is an invalid call shape.

## 5. What a naïve decorator loses

```python
from inspect import signature


def naive(fn):
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper


def normalize(value: int, *, offset: int = 0) -> int:
    """Subtract an offset."""
    return value - offset


wrapped = naive(normalize)
assert wrapped(7, offset=2) == 5
assert wrapped is not normalize
print(wrapped.__name__, wrapped.__doc__)
print(signature(wrapped))
assert not hasattr(wrapped, "__wrapped__")
```

Expected output: `wrapper None` and `(*args, **kwargs)`. The function call works because the original callable remains in the wrapper's closure. But the new function was created with different metadata and parameter declarations. The original docstring was not transferred, the original annotations are absent, and generic introspection cannot follow a standard link back to the original.

```text
normalize ──> original function (value, *, offset=0)
wrapped   ──> wrapper function (*args, **kwargs)
                  │ captured fn
                  └────────────────> original function
```

The original and wrapper may coexist under different names. Applying `@naive` usually rebinds the public name to the wrapper. The object identity is intentionally different even if the return values are identical. An ordinary direct call does not need metadata; documentation tools, IDEs, dependency-injection systems and frameworks may depend on it. Their exact behavior is tool-specific, so verify the particular integration rather than assuming every framework uses `inspect.signature`.

## 6. Repair metadata with `functools.wraps`

`wraps(wrapped, assigned=WRAPPER_ASSIGNMENTS, updated=WRAPPER_UPDATES)` is a convenience function used as a decorator for the wrapper. It configures `update_wrapper` with the function being wrapped. Apply it to the *new wrapper*, passing the original callable. The wrapper's own code and closure are retained.

### Demonstration 3 — Roadmap example

```python
from functools import wraps
from inspect import signature


def identity_wrap(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        return fn(*args, **kwargs)
    return wrapper


def f(x, *, scale=1):
    return x * scale


g = identity_wrap(f)
assert g(3, scale=2) == 6
assert signature(g) == signature(f)
assert g.__wrapped__ is f
print(g.__name__, signature(g))
```

Expected output: `f (x, *, scale=1)`. Notice that the decorated object's name is now `f`, even though it is still a different function object. Its actual code accepts variadic arguments. The standard `__wrapped__` link gives introspection a route to the original signature. The wrapper still has to call the correct function and return its result.

At decoration time the inner `def` creates a wrapper. `wraps(fn)` constructs a decorator, which updates the new function, returns it, and leaves the enclosing function free to return it to the caller. At invocation time the wrapper body runs. `wraps` does not run the wrapped function and does not insert per-call validation.

## 7. `update_wrapper` — what is copied and what is not

In Python 3.13, the default `WRAPPER_ASSIGNMENTS` includes `__module__`, `__name__`, `__qualname__`, `__doc__`, `__annotations__` and `__type_params__`. The default `WRAPPER_UPDATES` includes `__dict__`. Assignment transfers attribute values; the dictionary update merges entries (original entries win on key conflicts). Neither operation is a deep copy of arbitrary data. `__wrapped__` is then set to the immediate wrapped object, even if the dictionary update copied a pre-existing `__wrapped__` entry.

`update_wrapper(wrapper, wrapped, assigned=..., updated=...)` mutates and returns the supplied wrapper. This makes it useful where the wrapper has already been constructed and the decorator syntax is less convenient. Missing assigned or updated attributes on the wrapped object are tolerated; the wrapper must support the required assignments/updates (for instance, an absent update destination can raise `AttributeError`). Not every arbitrary callable is a suitable mutable wrapper.

### Demonstration 4 — Metadata transfer versus execution state

```python
from functools import WRAPPER_ASSIGNMENTS, WRAPPER_UPDATES, update_wrapper
from inspect import signature


def target(value: int = 3, *, bias: int = 1) -> int:
    """Compute a synthetic total."""
    return value + bias


target.tags = ["synthetic"]


def wrapper(*args, **kwargs):
    return target(*args, **kwargs)


wrapper.tags = ["wrapper"]
wrapper.local_note = "observer"
original_code = wrapper.__code__
assert update_wrapper(wrapper, target) is wrapper
assert wrapper.__code__ is original_code
assert wrapper.__code__ is not target.__code__
assert wrapper.__defaults__ is None
assert wrapper.__kwdefaults__ is None
assert wrapper.__annotations__ is target.__annotations__
assert wrapper.tags is target.tags
assert wrapper.local_note == "observer"
assert wrapper.__wrapped__ is target
assert wrapper() == 4
print(WRAPPER_ASSIGNMENTS)
print(WRAPPER_UPDATES)
print(signature(wrapper))
```

Expected on Python 3.13: the assignments tuple contains the six attributes described above; the updates tuple is `('__dict__',)`; the displayed signature is `(value: int = 3, *, bias: int = 1) -> int`. The actual wrapper has no positional or keyword defaults of its own. Calling without arguments succeeds because the *original* supplies defaults after forwarding. The annotation dictionary and tags list are shared references in this example. Mutating them through the wrapper can affect the original; do not use metadata as private storage or attach secrets to it.

### Demonstration 5 — Selective copying and modern type parameters

```python
from functools import update_wrapper, wraps


def target[T](value: T) -> T:
    """Return its input."""
    return value


def raw(*args, **kwargs):
    return target(*args, **kwargs)


updated = update_wrapper(raw, target, assigned=("__doc__",), updated=())
assert updated.__name__ == "raw"
assert updated.__doc__ == target.__doc__
assert updated.__wrapped__ is target

@wraps(target)
def full(*args, **kwargs):
    return target(*args, **kwargs)

assert full.__type_params__ == target.__type_params__
assert len(full.__type_params__) == 1
assert full("A") == "A"
print(updated.__name__, full.__name__)
```

Expected `raw target`. Customizing the tuples changes metadata policy, not the call behavior. The standard `__wrapped__` reference is still added even with `updated=()`. Modern type-parameter syntax requires Python 3.12 or later; automatic copying of `__type_params__` was added in 3.12. Copying these attributes is not a proof of static generic correctness. If you add an attribute such as `observer_label` before copying, an equally named target attribute can overwrite it. Keep private configuration in a closure, or choose the copy policy intentionally.

## 8. `__wrapped__`, stacked decorators and introspection chains

A wrapper created with `wraps` points to the callable it directly wraps, which may itself be another wrapper. An introspection chain does not by itself determine the actual execution path: a malicious or buggy wrapper can set a misleading `__wrapped__` attribute. It is a convention for tools, not a security boundary.

```python
from functools import wraps
from inspect import unwrap, signature


events = []


def layer(label):
    def decorate(fn):
        @wraps(fn)
        def wrapper(*args, **kwargs):
            events.append(label)
            return fn(*args, **kwargs)
        return wrapper
    return decorate


def original(x, *, multiplier=2):
    return x * multiplier


inner = layer("inner")(original)
outer = layer("outer")(inner)
assert outer.__wrapped__ is inner
assert inner.__wrapped__ is original
assert unwrap(outer) is original
assert signature(outer) == signature(original)
assert outer(3, multiplier=4) == 12
assert events == ["outer", "inner"]
print(events)
```

Expected `['outer', 'inner']`. `unwrap` traverses the chain, but does not call the target. Its optional `stop` predicate can halt at a chosen intermediate wrapper. A cyclic chain is invalid and `unwrap` raises `ValueError`.

```python
from inspect import unwrap


def a():
    return 1


a.__wrapped__ = a
try:
    unwrap(a)
except ValueError:
    print("cycle detected")
finally:
    del a.__wrapped__
```

Expected `cycle detected`. Never set this link to the wrapper itself. Bypassing a wrapper by invoking `unwrap(fn)(...)` may skip authentication, rate limits, validation, audit or resource boundaries. Here it is useful only to inspect trusted local examples. Do not use it to bypass controls in application code.

## 9. Understanding `inspect.signature` and parameter kinds

`inspect.signature(callable, *, follow_wrapped=True, globals=None, locals=None, eval_str=False)` returns a `Signature` object, not a function. It contains an ordered mapping of `Parameter` objects and a return annotation. A parameter has a name, kind, default and annotation. The marker `Parameter.empty` distinguishes an absent default or annotation from an explicit `None`. `Signature` and `Parameter` objects are immutable; `replace` returns a modified representation.

| Kind | Syntax | Example binding rule |
|---|---|---|
| `POSITIONAL_ONLY` | `a, /` | `a` supplied positionally |
| `POSITIONAL_OR_KEYWORD` | `b=1` | Either form, no duplicate binding |
| `VAR_POSITIONAL` | `*args` | Extra positional values as tuple |
| `KEYWORD_ONLY` | `*, limit=5` or after `*args` | Must be named |
| `VAR_KEYWORD` | `**kwargs` | Extra named arguments as dict |

```python
from inspect import Parameter, signature


def combine(a: int, /, b: int = 1, *extras: int,
            limit: int = 10, **labels: str) -> int:
    return min(a + b + sum(extras), limit)


sig = signature(combine)
for name, param in sig.parameters.items():
    print(name, param.kind.name)
assert sig.parameters["a"].default is Parameter.empty
assert sig.parameters["b"].default == 1
assert sig.return_annotation is int
assert combine(2, 3, 4, limit=8, source="lab") == 8
```

Expected parameter order and kinds: `a POSITIONAL_ONLY`, `b POSITIONAL_OR_KEYWORD`, `extras VAR_POSITIONAL`, `limit KEYWORD_ONLY`, `labels VAR_KEYWORD`. The parameter mapping is more robust for tests than relying on exact formatting of a printed signature. `Signature.format(max_width=...)` is available on Python 3.13 for display; the model is unchanged by formatting.

Some built-in or extension callables lack usable introspection metadata. Unsupported types can cause `TypeError`, unavailable signatures can cause `ValueError`. Do not turn an introspection failure into a blanket claim that a callable accepts arbitrary arguments. For trusted integration use a documented explicit adapter if a signature cannot be determined. The CPython `__signature__` hook can override the displayed signature; its precise handling is implementation-specific. Even `follow_wrapped=False` is not an absolute guarantee of the underlying parameter structure when special introspection metadata is present. Do not fabricate a signature to make documentation or tests pass.

Keep `eval_str=False` for ordinary inspection. Resolving string annotations can execute expressions; do not evaluate annotations from untrusted objects. Accessing attributes of arbitrary objects can itself execute custom code. These examples restrict inspection to trusted Python functions.

## 10. The difference between displayed signature and runtime binding

This is the most important distinction in the lesson. Metadata restoration does not rewrite a function definition. In a transparent variadic wrapper there are two binding events:

```text
Caller provides positional and keyword arguments
        │
        ▼
Wrapper's binder: packs *args and **kwargs
        │ executes wrapper body (possibly side effects)
        ▼
Original function's binder: enforces original call shape
        │
        ▼
Original function body runs only if binding succeeds
```

### Demonstration 9 — A wrapper can act before a binding error

```python
from functools import wraps
from inspect import signature


events = []


def original(x: int, /, *, scale: int = 1) -> int:
    events.append("target")
    return x * scale


@wraps(original)
def wrapper(*args, **kwargs):
    events.append("wrapper")
    return original(*args, **kwargs)

assert signature(wrapper) == signature(original)
print(signature(wrapper, follow_wrapped=False))
assert wrapper(4, scale=2) == 8
assert events == ["wrapper", "target"]
events.clear()
try:
    wrapper(x=4)
except TypeError:
    assert events == ["wrapper"]
else:
    raise AssertionError("invalid call accepted")
print(events)
```

Expected `(*args, **kwargs) -> int` and `['wrapper']`. The copied return annotation explains the `-> int` even when unwrapping is disabled. The wrapper accepted the keyword into its dictionary and ran before the original rejected it. If the original had a parameter named `args` or `kwargs`, copied annotations could even make the variadic parameter display misleading. This is why disabling unwrapping is a useful diagnostic, not proof of actual behavior.

### Demonstration 10 — A deceptive wrapper

```python
from functools import wraps
from inspect import signature


def multiply(x: int, *, factor: int = 2) -> int:
    return x * factor


@wraps(multiply)
def broken(*args, **kwargs):
    return multiply(*args)  # defect: keyword arguments discarded

assert signature(broken) == signature(multiply)
assert broken(3, factor=4) == 6  # wrong result, deliberately observed
assert multiply(3, factor=4) == 12
print("metadata agrees; behavior differs")
```

Expected `metadata agrees; behavior differs`. A signature comparison alone cannot catch this defect. The correct test should expect 12 from the decorated callable; the demonstration deliberately asserts the observed incorrect value to expose the counterexample. In the later test suite we assert the actual contract, not the defect. Likewise, a wrapper returning `None`, retrying a side-effecting operation, translating errors or mutating arguments may display the same original signature while breaking behavioral compatibility.

## 11. `Signature.bind`, explicit pre-binding and actual validation

Sometimes an observer should reject wrong call shapes *before* recording an event or starting a timer. `sig.bind(*args, **kwargs)` checks the shape described by the signature and returns `BoundArguments`, whose `.arguments` mapping contains supplied values. `apply_defaults()` inserts default values and empty variadic containers. `bind_partial` permits omission of required arguments; it is unsuitable as a full-call validity gate. Neither method checks annotations or semantic constraints.

```python
from inspect import signature


def choose(value: int, /, *, limit: int = 5) -> int:
    if type(value) is not int or value < 0:
        raise ValueError("nonnegative integer required")
    return min(value, limit)


sig = signature(choose)
bound = sig.bind(7)
assert dict(bound.arguments) == {"value": 7}
bound.apply_defaults()
assert dict(bound.arguments) == {"value": 7, "limit": 5}
assert choose(*bound.args, **bound.kwargs) == 5
assert sig.bind_partial().arguments == {}
assert sig.bind("wrong").arguments["value"] == "wrong"
try:
    choose("wrong")
except ValueError:
    print("shape accepted; semantic validation rejected")
```

Expected `shape accepted; semantic validation rejected`. This is an intentionally invalid runtime call for illustration; a static checker should reject it too. A bound argument mapping is a representation, not a safe substitute for validation. A signature may be inaccurate, especially with custom callables and changed wrappers.

```python
from functools import wraps
from inspect import signature


events = []


def precheck(fn):
    sig = signature(fn)
    @wraps(fn)
    def wrapper(*args, **kwargs):
        sig.bind(*args, **kwargs)  # check shape, not types or values
        events.append("accepted shape")
        return fn(*args, **kwargs)  # forward original arguments unchanged
    return wrapper


@precheck
def calculate(x, /, *, factor=2):
    return x * factor

try:
    calculate(x=3)
except TypeError:
    assert events == []
else:
    raise AssertionError("invalid shape accepted")
assert calculate(3, factor=4) == 12
assert events == ["accepted shape"]
```

Pre-binding changes where errors occur and adds overhead. Cached signatures can become stale if callable defaults or behavior are modified after decoration. Prefer ordinary forwarding if no pre-call shape-dependent action is needed. If a wrapper must enforce the original shape at its own native binding boundary, an explicitly defined wrapper with those exact parameters can be clearer for a fixed interface; `wraps` does not generate it. Do not build code with `exec` from untrusted signatures. An explicit wrapper must still be maintained when its target changes.

## 12. Static callable contracts with `ParamSpec` and return types

Recall M11.10: `Callable[[int, str], bool]` models a particular callable shape and result but does not generally express an arbitrary function's full parameter relationship. `Callable[..., R]` preserves the result relationship if `R` is generic, but the ellipsis permits unconstrained call arguments in static checking. It is too imprecise when a decorator is meant to preserve the input contract.

`P = ParamSpec("P")` represents a parameter specification; `R = TypeVar("R")` represents a result type. A decorator that takes `Callable[P, R]` and returns `Callable[P, R]` communicates that callers may use the same parameter types and call shape and obtain the same result type. In a forwarding function `*args: P.args` and `**kwargs: P.kwargs` are the complementary views of the same specification. They belong together. They are not ordinary tuple and dictionary element types for arbitrary storage or independent reconstruction.

### Demonstration 13 — Typed transparent decorator

```python
from collections.abc import Callable
from functools import wraps
from typing import ParamSpec, TypeVar
from inspect import signature

P = ParamSpec("P")
R = TypeVar("R")


def transparent(fn: Callable[P, R]) -> Callable[P, R]:
    @wraps(fn)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        return fn(*args, **kwargs)
    return wrapper


@transparent
def label(code: int, /, *, prefix: str = "id") -> str:
    return f"{prefix}:{code}"


@transparent
def increment(n: int) -> int:
    return n + 1

assert label(7, prefix="row") == "row:7"
assert increment(2) == 3
assert signature(label).parameters["prefix"].default == "id"
print(label(7))
```

Expected `id:7`. A checker can infer the first decorated callable returns `str` and requires a positional integer, while the second returns `int` and accepts its integer parameter by position or name. The type variables represent separate relationships per decorator application, not one global selected type. The wrapper forwards its actual inputs; it does not perform runtime type checking. Python's call binder checks positional/keyword shape, but e.g. `label("bad")` could still produce a string at runtime despite the type mismatch.

| Annotation | Information communicated |
|---|---|
| `Callable[..., object]` | Some callable with imprecise arguments and broad result |
| `Callable[..., R]` | Result relation, but imprecise arguments |
| `Callable[P, R]` | Parameter relationship and result relationship |
| `Callable[P, str]` | Same parameter specification, changed result type (if behavior actually returns text) |

Use `Callable[P, R]` only for a genuinely preserving adapter. For a decorator that intentionally adds a leading positional parameter or changes the return type, model the new contract (see `Concatenate` in M11.10) and document the actual public signature rather than copying misleading metadata. `ParamSpec` does not generally encode arbitrary insertion/removal of keyword-only parameters, and complicated overloaded or generic callables require checker-specific verification. Do not cast an incorrectly typed wrapper to the desired function type to hide the error.

### Demonstration 14 — Modern syntax and bound methods

```python
from collections.abc import Callable
from functools import wraps
from inspect import signature


def transparent[**P, R](fn: Callable[P, R]) -> Callable[P, R]:
    @wraps(fn)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        return fn(*args, **kwargs)
    return wrapper


class Scaler:
    def __init__(self, factor: int):
        self.factor = factor

    @transparent
    def apply(self, value: int, /, *, bias: int = 0) -> int:
        return self.factor * value + bias


a, b = Scaler(2), Scaler(3)
assert a.apply(4, bias=1) == 9
assert b.apply(4, bias=1) == 13
assert "self" in signature(Scaler.apply).parameters
assert "self" not in signature(a.apply).parameters
print(signature(a.apply))
```

Expected `(value: int, /, *, bias: int = 0) -> int`. The wrapper is an ordinary function on the class, so instance method access binds the receiver as in M10. Passing `*args` forwards that receiver. The bound-method display excludes the already bound parameter; the unbound class access retains it. `wraps` does not implement method binding. Class-based decorators, property/classmethod stacking and descriptor-level abstractions have different constraints and belong in later lessons.

`ParamSpec` is in `typing` from Python 3.10. Modern `def f[**P, R]` syntax requires 3.12 or later and cannot be enabled on an older parser by importing a backport. The conventional spelling remains useful in older compatible projects. Select one consistent style; the guided implementation uses the conventional syntax.

## 13. Guided implementation — typed timing adapter

**Activity G01 (intermediate, 12.05):** build a transparent adapter that instruments invocation of a trusted synchronous callable without changing its argument/return type relationship. Prerequisites: §§4–12 and M12.04. Use local standard-library modules only. This is a deliberately small design, not a full observability framework.

### Requirements and contract

- Inputs: a callable, fixed operation name (trusted configuration; 1–32 ASCII alphanumeric/underscore/hyphen characters), a monotonic nanosecond clock, and an event sink.
- Return: a new callable with the same static parameter specification and result type. Copy standard metadata and link the original. Do not retain supplied arguments or results in telemetry.
- Each call runs the target exactly once. Forward arguments unchanged and return the same object, including falsy values and `None`. Re-raise the original target exception, including interruption, when the ordinary reporting policy succeeds or fails with an `Exception`.
- Emit an event `(operation, elapsed_ns, outcome)` on attempted invocation, including a target binding error. The timer does not pre-bind; it measures the original call plus its binding/dispatch overhead, not decoration or deferred consumption. The injected clock is trusted to be monotonic; a start-clock failure prevents invocation. Ordinary end-clock or sink exceptions are deliberately dropped (best-effort telemetry); a `BaseException` from the reporting path is not suppressed and may replace a result or mask a target error. This is a bounded educational policy, not an audit-grade guarantee. Production must expose observer failure health and choose a separate policy for mandatory auditing.
- No automatic retry, type coercion, argument capture, background threads or dynamic code generation. No async functions are supported as completed-work timing; a generator or coroutine-producing call is timed only until it returns its deferred object. Caller owns any returned resource.

```text
configuration (label, clock, sink) ──> closure
caller ──> typed wrapper ──> original binder and target
              │                          │
              ├─ start tick              ├─ result or exception
              └─ end tick + event <──────┘
                          │
                         sink (no values from caller)
```

Save the following in a temporary workspace as `typed_timing.py`. Do not add it to the curriculum tree. Implement the forwarding function yourself before adding `@wraps`; then compare metadata and add the event policy.

```python
from collections.abc import Callable
from functools import wraps
from time import perf_counter_ns
from typing import Literal, ParamSpec, TypeVar

P = ParamSpec("P")
R = TypeVar("R")
Outcome = Literal["ok", "error"]
Event = tuple[str, int, Outcome]


def timed(
    fn: Callable[P, R],
    *,
    operation: str,
    emit: Callable[[Event], None],
    clock: Callable[[], int] = perf_counter_ns,
) -> Callable[P, R]:
    """Observe a single invocation of a trusted callable."""
    if not isinstance(operation, str):
        raise ValueError("invalid operation label")
    if not (1 <= len(operation) <= 32 and operation.isascii()
            and all(c.isalnum() or c in "_-" for c in operation)):
        raise ValueError("invalid operation label")

    @wraps(fn)
    def wrapper(*args: P.args, **kwargs: P.kwargs) -> R:
        start = clock()
        outcome: Outcome = "error"
        try:
            result = fn(*args, **kwargs)
            outcome = "ok"
            return result
        finally:
            try:
                emit((operation, clock() - start, outcome))
            except Exception:
                # Best-effort observation, not a mandatory audit record.
                pass
    return wrapper
```

The `try` surrounds the actual target call. Initialize `outcome` to `error`, then change it only after the call returns. The `finally` executes both after a return and when an exception propagates. No `return` inside `finally`: that would overwrite a pending return or suppress an exception. `wraps` runs at decoration time; `ParamSpec` relates the static type at each use. Label validation rejects invalid configuration without relying on `assert` or annotations. The target still owns its domain validation; this generic adapter cannot decide whether arbitrary inputs are semantically valid. The `emit` callable's return value is ignored.

### Trace the first call

Use `scale(value, /, *, factor=2)` and scripted ticks 100 and 107, with `value=4`, `factor=3`. Predict: original result 12, event `('scale', 7, 'ok')`.

| Step | State / observable action |
|---|---|
| 1 | Decorator application creates closure; no clock reads or target execution |
| 2 | Wrapper receives `(4,)` and `{'factor': 3}` |
| 3 | Clock returns 100; outcome begins as `error` |
| 4 | Original binds `value=4`, `factor=3`, computes 12 |
| 5 | Outcome becomes `ok`; return pending |
| 6 | Finally reads 107; reports 7 nanoseconds |
| 7 | Caller receives the original result |

If target raises a specific `ValueError`, outcome remains `error`, finally reports, and the same exception object propagates unless a non-suppressed reporting failure interrupts it. If sink raises an ordinary `RuntimeError`, that error is suppressed as a declared best-effort observation policy. Test this explicitly; do not hide target errors with a broad catch around the target.

## 14. Behavioral testing — check all four contracts

Save the following as `test_typed_timing.py` in the same temporary workspace. The test doubles are a finite sequence of ticks and an event list; there are no sleeps or flaky real-clock thresholds. Expected values come from the contract, not from the implementation. Some intentionally invalid calls belong to runtime tests; do not include this entire negative-behavior suite in a strict positive static fixture.

```python
import unittest
from inspect import signature, unwrap, Parameter
from typed_timing import timed


def ticks(*values):
    return iter(values).__next__


class TimingTests(unittest.TestCase):
    def test_metadata_and_signature(self):
        def scale(value: int, /, *, factor: int = 2) -> int:
            """Scale a sample."""
            return value * factor
        scale.label = "sample"
        decorated = timed(scale, operation="scale", emit=lambda event: None,
                          clock=ticks(0, 1))
        self.assertIsNot(decorated, scale)
        for name in ("__name__", "__qualname__", "__doc__", "__module__",
                     "__annotations__", "__type_params__"):
            self.assertEqual(getattr(decorated, name), getattr(scale, name))
        self.assertEqual(decorated.label, "sample")
        self.assertIs(decorated.__wrapped__, scale)
        self.assertIs(unwrap(decorated), scale)
        self.assertEqual(signature(decorated), signature(scale))
        raw = signature(decorated, follow_wrapped=False)
        self.assertEqual([p.kind for p in raw.parameters.values()],
                         [Parameter.VAR_POSITIONAL, Parameter.VAR_KEYWORD])

    def test_keyword_forwarding(self):
        events = []
        def scale(value, /, *, factor=2):
            return value * factor
        decorated = timed(scale, operation="scale", emit=events.append,
                          clock=ticks(100, 107))
        self.assertEqual(decorated(4, factor=3), 12)
        self.assertEqual(events, [("scale", 7, "ok")])

    def test_defaults_and_variadic_arguments(self):
        def combine(a, b=1, *extra, **labels):
            return a, b, extra, labels
        decorated = timed(combine, operation="combine", emit=lambda e: None,
                          clock=ticks(0, 1, 2, 3))
        self.assertEqual(decorated(4), (4, 1, (), {}))
        self.assertEqual(decorated(4, 5, 6, source="lab"),
                         (4, 5, (6,), {"source": "lab"}))

    def test_result_identity_and_falsy_results(self):
        for value in ([], {}, None, False, 0, "", object()):
            with self.subTest(value_type=type(value)):
                decorated = timed(lambda: value, operation="identity",
                                  emit=lambda e: None, clock=ticks(0, 1))
                self.assertIs(decorated(), value)

    def test_target_called_once_and_no_decoration_effects(self):
        calls, events = [], []
        def target():
            calls.append("call")
            return 7
        decorated = timed(target, operation="target", emit=events.append,
                          clock=ticks(2, 6))
        self.assertEqual((calls, events), ([], []))
        self.assertEqual(decorated(), 7)
        self.assertEqual(calls, ["call"])
        self.assertEqual(events, [("target", 4, "ok")])

    def test_binding_error_is_observed_without_target_body(self):
        calls, events = [], []
        def target(x, /, *, flag):
            calls.append(x)
            return flag
        decorated = timed(target, operation="target", emit=events.append,
                          clock=ticks(0, 1, 2, 3, 4, 5))
        for args, kwargs in [((), {"x": 1, "flag": True}),
                             ((1,), {}), ((1, True), {})]:
            with self.subTest(args=args, kwargs=kwargs):
                with self.assertRaises(TypeError):
                    decorated(*args, **kwargs)
        self.assertEqual(calls, [])
        self.assertEqual(events, [("target", 1, "error")] * 3)

    def test_exception_identity(self):
        events = []
        error = ValueError("synthetic")
        def target():
            raise error
        decorated = timed(target, operation="target", emit=events.append,
                          clock=ticks(5, 8))
        with self.assertRaises(ValueError) as caught:
            decorated()
        self.assertIs(caught.exception, error)
        self.assertEqual(events, [("target", 3, "error")])

    def test_interruption_propagates(self):
        events = []
        error = KeyboardInterrupt()
        def target():
            raise error
        decorated = timed(target, operation="target", emit=events.append,
                          clock=ticks(0, 1))
        with self.assertRaises(KeyboardInterrupt) as caught:
            decorated()
        self.assertIs(caught.exception, error)
        self.assertEqual(events, [("target", 1, "error")])

    def test_ordinary_sink_error_preserves_result(self):
        def sink(event):
            raise RuntimeError("sink failed")
        result = object()
        decorated = timed(lambda: result, operation="target", emit=sink,
                          clock=ticks(0, 1))
        self.assertIs(decorated(), result)

    def test_ordinary_sink_error_preserves_target_error(self):
        error = ValueError("target failed")
        def target():
            raise error
        def sink(event):
            raise RuntimeError("sink failed")
        decorated = timed(target, operation="target", emit=sink,
                          clock=ticks(0, 1))
        with self.assertRaises(ValueError) as caught:
            decorated()
        self.assertIs(caught.exception, error)

    def test_end_clock_error_preserves_result(self):
        decorated = timed(lambda: 4, operation="target", emit=lambda e: None,
                          clock=ticks(0))  # second read raises StopIteration
        self.assertEqual(decorated(), 4)

    def test_start_clock_error_prevents_call(self):
        calls = []
        decorated = timed(lambda: calls.append(1), operation="target",
                          emit=lambda e: None, clock=ticks())
        with self.assertRaises(StopIteration):
            decorated()
        self.assertEqual(calls, [])

    def test_reporting_base_exception_is_not_suppressed(self):
        error = KeyboardInterrupt()
        def sink(event):
            raise error
        decorated = timed(lambda: 3, operation="target", emit=sink,
                          clock=ticks(0, 1))
        with self.assertRaises(KeyboardInterrupt) as caught:
            decorated()
        self.assertIs(caught.exception, error)

    def test_invalid_operation(self):
        for invalid in ("", "x" * 33, "a b", "a\n", "é", None, 1):
            with self.subTest(invalid=invalid):
                with self.assertRaises(ValueError):
                    timed(lambda: 1, operation=invalid, emit=lambda e: None)

    def test_label_boundaries(self):
        for valid in ("a", "a" * 32, "A_1-2"):
            with self.subTest(valid=valid):
                events = []
                decorated = timed(lambda: 1, operation=valid,
                                  emit=events.append, clock=ticks(0, 1))
                self.assertEqual(decorated(), 1)
                self.assertEqual(events, [(valid, 1, "ok")])

    def test_bound_method(self):
        class Scaler:
            def __init__(self, factor):
                self.factor = factor
            def apply(self, value, /, *, bias=0):
                return self.factor * value + bias
        a, b = Scaler(2), Scaler(3)
        wrapped = timed(Scaler.apply, operation="apply", emit=lambda e: None,
                        clock=ticks(0, 1, 2, 3))
        Scaler.apply = wrapped
        self.assertEqual(a.apply(3, bias=1), 7)
        self.assertEqual(b.apply(3, bias=1), 10)
        self.assertNotIn("self", signature(a.apply).parameters)

    def test_stacked_wrappers(self):
        events = []
        def target(x):
            return x + 1
        inner = timed(target, operation="inner", emit=events.append,
                      clock=ticks(2, 5))
        outer = timed(inner, operation="outer", emit=events.append,
                      clock=ticks(1, 7))
        self.assertIs(outer.__wrapped__, inner)
        self.assertIs(unwrap(outer), target)
        self.assertEqual(outer(3), 4)
        self.assertEqual(events, [("inner", 3, "ok"), ("outer", 6, "ok")])

    def test_generator_creation_not_consumption(self):
        events, body = [], []
        def source():
            body.append("started")
            try:
                yield 3
            finally:
                body.append("closed")
        decorated = timed(source, operation="create", emit=events.append,
                          clock=ticks(0, 1))
        rows = decorated()
        try:
            self.assertEqual(body, [])
            self.assertEqual(events, [("create", 1, "ok")])
            self.assertEqual(next(rows), 3)
            self.assertEqual(events, [("create", 1, "ok")])
        finally:
            rows.close()
        self.assertEqual(body, ["started", "closed"])


if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v test_typed_timing`. Expected: 18 passing test methods. The tests intentionally keep invalid-input cases in the runtime suite. Note the falsy result checks use `is`, not just `==` (which could pass for different objects). A TypeError message is not compared verbatim; wording can vary by Python version. The metadata test and the keyword-forwarding test are independent because one can pass while the other fails.

### Guided activity G02 — Mutation and independent review

Using a temporary copy, change `result = fn(*args, **kwargs)` to `result = fn(*args)` and run the *unchanged* tests. Predict which assertions fail before running. Then restore it and change only the `return result` to `return None`. Again run unchanged tests. Restore the correct implementation and rerun. Do not change, skip, mock away or weaken the tests to pass a mutant. Record actual failing test names, tracebacks, expected versus actual results and the restored outcome. If a mutation survives, identify a missing assertion and add a test justified by the contract before rechecking both original and mutant. This is a small mutation exercise, not a complete measure of suite adequacy.

## 15. Static verification — positive and negative fixtures

**Activity G03 (intermediate):** verify that the public contract remains precise at a call site. You need the approved M11 checker environment; the following commands use mypy as one example. Record installed version with `python -m mypy --version`. Use a pinned compatible release from your trusted environment. Do not run intentionally checker-negative fixtures as scripts. Do not include them in the ordinary passing checker invocation.

Create `typing_positive.py`:

```python
from collections.abc import Callable
from typing import assert_type
from typed_timing import Event, timed


def sink(event: Event) -> None:
    pass


def scale(value: int, /, *, factor: int = 2) -> int:
    return value * factor


def label(value: int, *, prefix: str = "id") -> str:
    return f"{prefix}:{value}"


def clear() -> None:
    pass


scaled = timed(scale, operation="scale", emit=sink)
labelled = timed(label, operation="label", emit=sink)
cleared = timed(clear, operation="clear", emit=sink)
assert_type(scaled(3, factor=4), int)
assert_type(labelled(value=2, prefix="row"), str)
cleared_contract: Callable[[], None] = cleared
cleared_contract()
```

Run `python -m mypy --strict --python-version 3.13 typed_timing.py typing_positive.py`. Expected: no diagnostics. `assert_type` informs a static checker; at runtime it returns its input, not a runtime type assertion. The positive fixture can also run normally, but a successful execution does not prove static precision.

Create `typing_negative.py` separately; this intentionally contains invalid static calls. It is not a runnable exercise.

```text
from typed_timing import Event, timed


def sink(event: Event) -> None:
    pass


def scale(value: int, /, *, factor: int = 2) -> int:
    return value * factor


scaled = timed(scale, operation="scale", emit=sink)
scaled("3")                 # wrong argument type
scaled(value=3)              # positional-only violation
scaled(3, 4)                 # keyword-only violation
scaled(3, unknown=4)         # unknown keyword
wrong: str = scaled(3)       # wrong result type
```

Run `python -m mypy --strict --python-version 3.13 typing_negative.py` separately. Expected: a nonzero exit with diagnostics identifying the five distinct invalid expressions. Exact diagnostic codes, text and number of emitted messages can vary. A failure solely from an import problem does not count. If using Pyright, apply the equivalent strict configuration from M11 and use the same separate positive and negative files. Do not remove `ParamSpec`, add `Any`, blanket `# type: ignore`, or cast the result to force agreement. If the checker is unavailable, record the gate as outstanding; do not manufacture output.

### Four dimensions of evidence

| Contract | Evidence to collect | What it cannot establish |
|---|---|---|
| Metadata | Compare selected names, docs, annotations and custom attributes | Actual call correctness |
| Introspection | `signature`, parameter kinds, `unwrap`, `follow_wrapped=False` | True binding or correct forwarding |
| Static typing | Positive fixture passes; negative expressions rejected | Runtime data validity or every side effect |
| Runtime behavior | Valid calls, rejected shapes, result identity, errors and event traces | Checker precision or every possible input |

A release review needs appropriate evidence from all four. The static and runtime tests intentionally address different questions. No one green check replaces the others.

## 16. Deferred execution, complexity and engineering trade-offs

A synchronous wrapper surrounds a call. For generator functions, calling creates an iterator object without running its body to completion; for coroutine functions, calling normally creates a coroutine object without awaiting its work. A copied name, annotation or signature cannot change a synchronous wrapper into a generator or coroutine function. `inspect.isgeneratorfunction` and `iscoroutinefunction` have their own recognition rules, which may differ from signature unwrapping. Some frameworks rely on these classifications. Do not assume that a generic `@wraps` makes an async adapter correct.

```python
from functools import wraps
from inspect import isgeneratorfunction, signature


events = []


def source(n):
    events.append("body")
    yield n


@wraps(source)
def wrapper(*args, **kwargs):
    events.append("call")
    return source(*args, **kwargs)

assert signature(wrapper) == signature(source)
assert isgeneratorfunction(source)
assert not isgeneratorfunction(wrapper)
rows = wrapper(4)
try:
    assert events == ["call"]
    assert next(rows) == 4
    assert events == ["call", "body"]
finally:
    rows.close()
print(events)
```

Expected `['call', 'body']`. Timing the wrapper call measures creation, not consumption. For the module project, wrap a normal function that consumes a borrowed stream under its caller-owned resource scope; measure that complete invocation. Do not add `list()` to a lazy source merely to simplify measurement. If a consumer stops early, measure the portion actually consumed and retain the ownership contract from File 08. Dedicated generator wrappers that preserve delegation and cleanup, or async wrappers that await execution, require further design; they are outside this lesson.

### Cost model

Let `p` be positional arguments, `q` keyword arguments, `m` copied metadata entries, `d` wrapper depth, and `T` the target runtime. In ordinary variadic forwarding, constructing/forwarding argument containers has work and temporary storage proportional to argument count in the conceptual model; exact allocations and optimizations depend on interpreter and call form. Copying metadata occurs at decoration time; dictionary merging is proportional to the number of copied entries under ordinary hash-table assumptions. Shared references do not duplicate the referenced object graph. A wrapper introduces a call frame and captured references; stacking `d` wrappers adds `d` levels and their per-call costs. A target retained by a closure remains reachable as long as the wrapper needs it. Unwrapping traverses the chain; obtaining a signature also has parameter and callable-specific costs. Pre-binding inspects parameter and argument structures and adds overhead to the call path.

For the guided adapter, the target runs once, with two clock reads and one attempted sink call after a successful start read. Thus total time is target time plus argument forwarding, timing and sink costs, not simply `O(1)` irrespective of argument count or sink behavior. The adapter itself keeps constant-sized event state for bounded label and fixed-size conventional ticks; a sink that stores every event can grow linearly with calls. Avoid claiming bounded *system* memory from a single wrapper. No wall-clock speedup or absolute overhead is asserted: scripted nanoseconds in tests are synthetic ticks, not measured performance. Measure actual workloads in M21 with warmups and repeated runs; compare identical semantics, including success and failure paths.

## 17. Debugging, review and refactoring

When a decorator breaks a public API, first reproduce with a minimal function and the same call shape. Keep a reference to the original before decoration. Compare original and wrapped output, error and side effects, then inspect metadata and signature. Inspect immediate links rather than invoking untrusted unwrapped functions. Verify the wrapper source, and run a strict positive and negative static fixture.

| Symptom | Likely cause | Evidence and corrective action |
|---|---|---|
| Docs show `wrapper` | Missing or misapplied `wraps` | Compare names/docstrings; apply to the wrapper at definition time |
| Displayed signature is right but keyword ignored | Forwarding defect | Direct call with non-default keyword; verify `**kwargs` is forwarded |
| Result becomes `None` | Missing `return` or `finally` return | Identity test and inspect all exits |
| Invalid call emits an event | Wrapper acts before original binder | Decide whether attempted-call instrumentation is correct or use explicit shape precheck |
| Signature lookup raises | Unsupported callable or cyclic metadata | Inspect trusted chain; do not invent a broad signature |
| Checker accepts arbitrary arguments | Ellipsis or `Any` erased precision | `ParamSpec` + precise result type; negative call fixtures |
| Original doc/type annotations unexpectedly change | Shared reference copied | Avoid mutation or explicitly copy chosen metadata with documented policy |
| Failure disappears | `except` or `finally` suppresses target error | Test exception identity, interruption and reporter failure separately |
| Framework treats generator/async function as sync | Wrapper changes callable classification | Verify integration; use an appropriate explicit adapter, not fabricated metadata |
| Nested layer missing | Incorrect `__wrapped__` assignment or skipped invocation | `unwrap`, immediate-link tests, actual event order |

Review checklist: Is this intended to preserve or intentionally change the public API? Are metadata, introspected and static contracts truthful? Are defaults, keyword-only names and positional-only rules tested? Does it call the target once, preserve result identity, and avoid mutating inputs? Are errors and telemetry failures handled separately? Does the closure capture only needed configuration? Is the wrapper cheaper and clearer than explicit instrumentation? Are secrets excluded and resource ownership documented? Does the framework actually inspect the same metadata the tests examine?

Refactor only after documenting intended behavior. For example, a legacy `return str(fn(*args, **kwargs))` wrapper is not transparent: it changes result type and possibly exceptions. Decide whether string conversion is a genuine public requirement. If yes, type and document the new return; if no, remove conversion with independently specified tests. Changing `__name__` alone does not fix either version. Separate behavior changes from metadata refactoring and keep changes reviewable.

## 18. Independent programming exercises

Use the setup in §3 and the four-contract evidence table in §15 for every exercise. Submit temporary implementation, independent tests, checker evidence, expected/actual outcomes and a short design rationale. Do not read a complete AI-generated solution before attempting these. All workloads are synthetic, finite and local; no credentials, external packages beyond approved checker, or real network calls. The only resource in E04 is a local temporary file owned by a context scope. Record cleanup evidence. Suggested hints are deliberately incomplete.

### E01 — Recover a callable's identity (foundation)

**Objective/prerequisites:** §§4–8, closures. A naïve decorator around `format_record(record_id: int, /, *, prefix: str = "rec") -> str` changes its identity metadata. Build a transparent decorator with `update_wrapper` rather than `@wraps` syntax. Preserve ordinary call shape, result identity for a generic callable, and exceptions. Use a synthetic function with docstring and custom tag list. Example: `format_record(8, prefix="row")` → `row:8`; omission of prefix → `rec:8`. Calling with `record_id=8` must fail. Test metadata, `__wrapped__`, alias behavior of the tag list, and raw/default signatures. For an error case use a specific error object. Annotate the decorator using `ParamSpec` and result type after the runtime behavior works. Hint 1: keep a reference to the original. Hint 2: return the object you updated, not the original. Acceptance: all four dimensions checked, exact error identity, no duplicate execution, no deep-copy claims. Deliver a diagram of the two function objects and the reference relationship. Explain one limit of metadata copying.

### E02 — Typed fixed-label observation factory (intermediate)

**Objective/prerequisites:** §§9–15, M11.10. Implement a decorator factory configured by an operation label and a sink. When a decorated function succeeds, emit only the fixed label and outcome; on failure, preserve the original exception under a documented reporter policy. Reject an empty or control-character-containing label at factory creation. Add no timing code. A function `make_id(n: int, /, *, prefix: str) -> str` called as `make_id(2, prefix="r")` returns `r:2` and emits one success event; omitted prefix is an invalid call. A second callable returns `list[int]`; preserve object identity. Demonstrate independent factory configuration, stack order and no decoration-time target invocation. Model a typed generic decorator returned by the factory; verify using the M11 checker, with one valid and at least three invalid call shapes/types in separate fixtures. Hint 1: keep the configuration in a closure. Hint 2: distinguish the outer factory's type from the inner callable's type; consult the M11 generic decorator pattern. Acceptance: actual tests detect a dropped keyword mutation, no test weakening, metadata and parameter relationship retained, errors propagate according to explicit policy. Discuss storage growth if the sink collects all events.

### E03 — Design a truthful signature boundary (intermediate/advanced)

**Objective/prerequisites:** §§9–12, runtime validation. Implement an adapter for a trusted function `limit(value: int, /, *, cap: int) -> int` that must reject invalid call shapes *before* recording an accepted-shape event. The function rejects negative input and negative cap with `ValueError`; annotations alone cannot implement that. Use `Signature.bind` at invocation and record only a fixed event label after binding. Example: `limit(7, cap=5)` returns 5 and records an accepted shape; `limit(value=7, cap=5)` raises TypeError with no event; `limit(-1, cap=5)` has a valid shape, records one event, then raises ValueError. Treat configuration as stable; describe what happens if the original signature changes. Do not use `eval`, `exec`, arbitrary `__signature__` assignment or log bound values. Hint: distinguish shape accepted from work succeeded; use separate event names if needed. Acceptance: verify missing/extra/duplicate keywords and semantic-invalid cases, valid boundaries 0 and cap=0, actual error propagation and typed positive/negative fixtures. Submit a trace proving why the added pre-binding step changes side-effect ordering and its cost trade-off.

### E04 — Instrument a bounded streaming consumer (advanced integration)

**Objective/prerequisites:** M12.01–05, 12.08, M06 `with` and M07 file reading. Build a small consumer of an `Iterable[str]` that parses synthetic integer latency records, rejects malformed/negative values with `ValueError`, and returns the sum of at most a caller-provided positive record limit. The source is borrowed and must not be closed by the consumer. Wrap the consumer with your typed timing adapter, not its generator-producing source. Use a temporary directory and a UTF-8 file of at most 100 short synthetic lines. Example: `['0','3','7','bad']`, limit 3 → 10 without parsing the fourth item; limit 4 → ValueError. Define empty behavior (sum 0), reject invalid limit including `bool`, preserve original error and caller-owned resource lifetime. If you use `islice`, specify exactly when it requests data. No full materialization; no extra lookahead beyond the limit. Use scripted ticks for tests, then one optional real-clock run without performance claims. Hint 1: scope the source in `with` outside the wrapped call. Hint 2: test an iterator with a consumption counter; do not test laziness only using list results. Acceptance: correct zero/negative/malformed/empty cases, no overread, caller closes the resource on success and failure, correct telemetry outcome, preserved metadata and static signature, no claim of timing generator creation as processing. Deliver a resource ownership diagram and a one-paragraph architectural decision comparing direct timing with a decorator. This prepares for the module project without replacing it.

## 19. Industry transfer, knowledge assessment and AI-assisted coding verification

| Engineering area | Appropriate use | Boundary to remember |
|---|---|---|
| Backend/API libraries | Instrument stable handler interfaces | Framework registration and async classification need integration tests |
| Data engineering | Measure synchronous parsing or aggregation stages | Do not consume or close a borrowed iterator unexpectedly |
| ML engineering | Observe model adapter invocation and preprocessing | GPU or deferred work may outlive the call; call time is not device time |
| MLOps/SRE | Add timing and success/error metrics with low-cardinality labels | Best-effort metrics are not durable audit logs; protect critical failures |
| GenAI and agents | Observe tool calls while keeping typed parameter contracts | Never derive trustworthy authorization from copied metadata or log private arguments |
| AI infrastructure | Wrap cost/accounting boundaries with explicit semantics | Metering accuracy, streaming duration and concurrency require dedicated designs |

Choose a decorator when a cross-cutting concern truly applies to several stable interfaces. A plain call or explicit context manager may be simpler when the observation scope is local, or when an operation intentionally spans generator consumption. Avoid wrapping every function. `wraps` does not turn an arbitrary decorator into a secure, correct, faster, thread-safe or production-ready component.

### Knowledge assessment (answer without running code first)

1. Why does an ordinary closure wrapper retain the target even after the original name is rebound?
2. List six default assigned attributes and the default updated attribute in Python 3.13.
3. Why are `__defaults__` and `__kwdefaults__` not copied by default? How can defaults still work?
4. What happens if both wrapper and target have the same custom metadata key? What about mutable values?
5. How do `wraps` and `update_wrapper` relate? When does each run?
6. In a two-layer decorator chain, what should each `__wrapped__` refer to?
7. How do `unwrap` and `signature` differ? What happens for a cycle?
8. Explain the five parameter kinds and the meaning of `Parameter.empty`.
9. Why can default `signature(wrapper)` display the target shape while the wrapper's binder accepts extra keywords?
10. Is `follow_wrapped=False` an unconditional view of the actual binder? Explain the caveat.
11. Why might an invalid keyword still cause instrumentation side effects?
12. How do `bind`, `bind_partial` and `apply_defaults` differ? Do they validate a value's type?
13. Why is `Callable[..., R]` weaker than `Callable[P, R]` for preserving argument contracts?
14. Explain `P.args`, `P.kwargs` and `R` using a concrete function.
15. Why is a runtime check of the return value insufficient evidence that static typing is correct?
16. What happens if a wrapper returns from `finally` after the target raises?
17. How can an ordinary telemetry error be handled without suppressing the target's error? What limitation remains for BaseException?
18. Why is measuring a generator-creation call not measuring its full processing? Who owns the returned iterator?
19. When should a decorator that intentionally changes the return type avoid advertising the original signature unchanged?
20. Give one example of a test that can pass on broken code, and an independent behavioral test that detects it.

After writing your own answers, verify using a minimal experiment and explain any mismatch. Full solutions to independent assessment activities are deliberately not supplied. A mentor or reviewer can evaluate the reasoning against the contracts in this lesson.

### Independent AI-code verification drill

Ask an AI coding assistant only after your first implementation to propose a metadata-preserving timing decorator. Treat the output as untrusted code, not as a reference solution. Before running it, inspect imports, hidden network or file writes, metadata mutation, argument logging, runtime annotation evaluation, exception suppression, retries and `Any`/cast/ignore use. Reject unsafe or unrelated changes. In a disposable local copy, compare the diff to your known specification. Design independent holdout cases: keyword-only non-default value, falsy object identity, original exception instance, and rejected static call. Do not give the holdout expected values to a code-generating agent if testing its independent correctness. Ensure it does not delete tests, alter test discovery, lower checker strictness, mock the actual target or redefine expected values. Run the original tests unchanged and separate static fixtures. Introduce a missing-kwargs defect yourself and verify detection. Without AI, fix one failing case and explain every line of the wrapper and its four contracts. Save a non-sensitive review note showing the defect, correction and evidence.

## 20. Evidence record and lesson completion gate

Record interpreter/version, OS, virtual environment, dependency/checker version, exact commands, input sizes, actual outputs, test counts and failures, static positive and negative diagnostics, mutation outcomes, and assumptions. Keep synthetic labels and omit arguments that could be sensitive. Record an unavailable tool or unexecuted exercise as outstanding, not as pass. The lesson authoring status does not establish your mastery.

| Gate | Required independent evidence |
|---|---|
| D01 | Explain original/wrapper object identity and copied versus retained attributes; draw references |
| D02 | Recreate `wraps` and `update_wrapper` examples, inspect immediate links and stacked chain |
| D03 | Compare default and non-unwrapping signatures, parameter kinds and actual binding trace |
| D04 | Show a metadata-correct wrapper with broken behavior and a test that detects it |
| D05 | Use `Signature.bind`, distinguish partial binding, runtime type/semantic validation |
| D06 | Implement a `Callable[P, R]` decorator from memory; actual positive checker pass and intended negative diagnostics |
| D07 | Run guided suite, detect both mutations, restore passing suite; preserve result and error identity |
| D08 | Complete E01–E04 with independent tests, ownership and bounded-processing evidence |
| D09 | Explain deferred timing scope, observer failure policy, security and cost trade-offs |
| D10 | Independently answer all 20 questions, correct misconceptions and defend one change without AI |

Any failed critical behavioral test, incorrect static contract, unsafe action, unresolved metadata/binding misconception, missing resource-cleanup evidence, or unavailable required checker blocks the learner gate. Revisit the smallest failed topic, repair, rerun and record the actual result. Do not move forward merely because examples were read. The module project later integrates these skills with context-managed log streams. The next scheduled authoring file is `SC03-Context-Managers-and-Resource-Composition/06-context-managers.md`; do not assume it has been authored or approved yet.
