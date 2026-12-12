# 11.10 — ParamSpec and Typing Callable Interfaces

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `11-Python-Typing-and-Interface-Contracts/`  
**Subcategory:** `SC03-Protocols-Interfaces-and-Callable-Contracts/`  
**File:** `10-param-spec-and-typing-callable-interfaces.md`  
**Scheduled design position:** C03 27/69 · M11 09/17  
**Python baseline:** 3.13  
**Suggested study time:** 4–6 hours, including lab and independent work; extend if prerequisites need revision.

## 1. Purpose, prerequisites and learning outcomes

Suppose you have a function that evaluates a model, takes a dataset identifier as a positional argument, accepts an optional threshold and requires a keyword-only configuration. You want to count calls, measure duration or attach execution context without rewriting the evaluation function. An untyped wrapper can forward the arguments, but a caller may lose useful editor completion and static diagnostics. A wrapper that claims to preserve the signature but silently drops an argument is worse: it communicates a promise it does not keep.

This lesson teaches how to describe the relationship between an input callable and an output callable. You will start with an ordinary function passed to another function, progress to a callback protocol, then preserve an arbitrary parameter list with `ParamSpec` and a return type with `TypeVar`. Finally, you will express a change to the leading positional argument using `Concatenate`. The aim is not to make every function generic; it is to retain exactly the information the consumer needs.

| Prerequisite | Owning topic | Revision task |
|---|---|---|
| Parameter kinds, defaults, unpacking | M04.01–05 | Write `f(a, /, b=0, *, c)` and identify valid calls |
| Functions as values and closures | M04.08, M04.11–12 | Return a function that remembers a multiplier |
| Exceptions and cleanup | M06 | Catch a specified error, then re-raise it |
| Annotations, TypeVar and generics | M11.01–02, M11.05 | Explain why a generic identity function preserves the argument type |
| Variance | M11.11 | Explain why a callback accepting `object` can replace a callback accepting `str` |
| Protocols and structural compatibility | M11.06–07 | Define a protocol with one method; pass an unrelated implementation |
| Environment and tests | M08/M09 basics | Create a virtual environment and run one unit test |

The design prompt schedules this file before M11.08–09; the roadmap recommends studying M11.08–09 first and revisiting this lesson after M12.05. Follow the study prerequisites when learning. The closure and decorator explanation here is a small bridge, not a replacement for M12.04–05. Full runtime validation, instrumentation systems, retries, async wrappers and production observability belong to their later modules.

**Admission check (no AI or execution first):** explain the difference between `f` and `f()`, predict the result of `f(*[1], **{'b': 2})` for `def f(a, *, b): return a+b`, describe where a closure gets its remembered value, and identify the parameter and return types in `Callable[[str], int]`. If you cannot explain a result, revise its owning lesson before attempting the lab.

After completing this lesson, you should be able to select a simple callable annotation or a callback protocol; reason about call compatibility and variance; preserve parameter and return relationships with a typed wrapper; bind a leading argument without losing the remaining signature; distinguish static compatibility, introspection and actual runtime argument binding; and independently test success, failures, argument forwarding, result identity and side effects.

For each numbered demonstration, predict the outcome, write it by hand in a disposable directory, run it, trace it, change one assumption and explain what happens. Each D-numbered Python block stands alone. `Expected` comments are predictions; execution evidence is in the separate review report. Some demonstrations intentionally use a weak or incompatible type contract. Do not include them in a passing static-checker fixture. Runtime assertions below are educational tests, not untrusted-input validation.

## 2. Callables and higher-order functions from first principles

A **callable** is an object that can be invoked using call syntax, such as `f(3)`. Ordinary functions, bound methods, classes and objects implementing `__call__` can be callable. A **parameter** is part of the definition; an **argument** is a value supplied at a call site. A **callback** is a callable given to another component so that component can invoke it. A **higher-order function** accepts or returns a callable. A **signature** describes the accepted parameters (including kind, names where relevant, types and default availability) and the result type.

### D01 — Functions are values

```python
from collections.abc import Callable

def double(value: int) -> int:
    return value * 2

def apply(operation: Callable[[int], int], value: int) -> int:
    return operation(value)

print(apply(double, 4))  # Expected: 8
```

`double` is passed without parentheses: the caller supplies the function object, not its result. The parameter `operation` holds a reference to that object. Inside `apply`, `operation(value)` invokes the same callable. `Callable[[int], int]` says that the consumer may supply an integer in one positional argument and receive an integer. It does not claim that the callback is pure, fast, safe, deterministic or exception-free.

### D02 — Callable objects are also accepted

```python
from collections.abc import Callable

class Scale:
    def __init__(self, factor: int) -> None:
        self.factor = factor

    def __call__(self, value: int) -> int:
        return self.factor * value

def evaluate(operation: Callable[[int], int]) -> int:
    return operation(5)

print(callable(Scale(3)), evaluate(Scale(3)))  # Expected: True 15
```

Calling the instance invokes its `__call__` behavior. No inheritance from a custom interface is required. `callable()` only answers whether an object appears callable; it does not check the number of arguments, their types or the result. Detailed special-method mechanics belong to M13.07.

### D03 — A closure remembers configuration

```python
from collections.abc import Callable

def make_multiplier(factor: int) -> Callable[[int], int]:
    def multiply(value: int) -> int:
        return factor * value
    return multiply

triple = make_multiplier(3)
print(triple(4), make_multiplier(2)(4))  # Expected: 12 8
```

The inner function refers to the `factor` binding of its enclosing invocation. When the outer function returns, the callable still has access to the captured binding. Different factory calls create independent bindings. This is the foundation for a wrapper that remembers an original callable. It is a reference relationship, not a deep copy of objects captured by the closure.

```text
factory invocation
    factor = 3
        ↑ captured binding
    multiply ──> returned function object ──> caller
                      │
                      └── multiply(4) produces 12
```

## 3. Ordinary Callable annotations and their limits

Prefer `collections.abc.Callable` on the Python 3.13 baseline; `typing.Callable` is a compatibility alias and appears in older code and the roadmap example. These describe callable types to tools, not a new runtime wrapper. In `Callable[[A, B], R]` the list describes positional argument types and `R` describes the result. An empty list means a zero-argument call. `Callable[..., R]` deliberately leaves the parameter contract gradual/unspecified: it is not a claim that the target can safely accept every possible argument at runtime.

| Annotation | Meaning for the consumer | Example |
|---|---|---|
| `Callable[[], str]` | Can call without arguments | configuration loader |
| `Callable[[str], int]` | Can call with one positional string | token-count estimator |
| `Callable[[int, int], bool]` | Can supply two positional integers | comparison predicate |
| `Callable[[str], None]` | Callback returns no useful result | notification sink |
| `Callable[..., int]` | Parameter details not statically specified | deliberately dynamic integration boundary |

`Callable[[int], int]` does not require an implementation to have exactly one declared parameter: it can also have additional optional parameters if the consumer's permitted call is supported. Conversely, a function requiring an additional mandatory parameter cannot satisfy that contract. A fixed list cannot express keyword-only names, default availability, overloaded relationships or the full complexity of variadic parameters. A callback protocol can describe those details.

### D04 — A callback can have additional optional parameters

```python
from collections.abc import Callable

def length(text: str, extra: int = 0) -> int:
    return len(text) + extra

count: Callable[[str], int] = length
print(count('abc'))  # Expected: 3
```

The assignment intentionally views `length` through a narrower contract. A checker may track a more precise expression type in some situations; callers of an API that accepts only `Callable[[str], int]` should rely on the stated contract rather than the implementation's incidental parameters.

### D05 — Ellipsis loses information

```python
from collections.abc import Callable

def add(a: int, *, b: int) -> int:
    return a + b

def erase(fn: Callable[..., int]) -> Callable[..., int]:
    return fn

operation = erase(add)
print(operation(2, b=3))  # Expected: 5
try:
    operation(2, 3)  # May pass static analysis through the gradual signature.
except TypeError:
    print('argument binding failed')  # Expected: argument binding failed
```

No adapter was created; `erase` returned the original function. The broad annotation erased useful static constraints at the API boundary but did not modify the function's actual argument binding. The second call is invalid because `b` must be passed by name. Never repair a genuine diagnostic by widening an interface to ellipsis unless the interface is intentionally dynamic and independently validated.

### 3.1 Parameter kinds and callable compatibility

| Kind | Example definition | How the caller supplies it |
|---|---|---|
| Positional-only | `def f(a: int, /)` | `f(1)` |
| Positional-or-keyword | `def f(a: int)` | `f(1)` or `f(a=1)` |
| Keyword-only | `def f(*, a: int)` | `f(a=1)` |
| Variadic positional | `def f(*args: int)` | zero or more positional integers |
| Variadic keyword | `def f(**kwargs: int)` | zero or more named integer values |

A default permits omission; a nullable annotation permits a `None` value. They are separate concepts. For example, `name: str | None` may still be required, and `retries: int = 0` may be omitted without accepting `None`. When evaluating a replacement callable, enumerate every call the consumer is permitted to make and check that the replacement accepts each one and returns a compatible result.

## 4. Callable protocols: express richer interfaces

Use a callback protocol when the contract includes keyword names, parameter kinds, defaults or overloads that a fixed `Callable` list cannot represent. A protocol's `__call__` method describes what the consumer may invoke. The first `self` parameter is the receiver and is not an extra argument the caller supplies. Structural compatibility means a function or callable object can satisfy this protocol without explicitly inheriting from it.

### D06 — A keyword-only callback contract

```python
from typing import Protocol

class Formatter(Protocol):
    def __call__(self, text: str, /, *, upper: bool = False) -> str: ...

def format_text(text: str, /, *, upper: bool = False) -> str:
    return text.upper() if upper else text

def render(formatter: Formatter, text: str) -> tuple[str, str]:
    return formatter(text), formatter(text, upper=True)

print(render(format_text, 'Ab'))  # Expected: ('Ab', 'AB')
```

The protocol permits omitting `upper`; it also permits the named argument `upper=True`. A replacement with a required `upper` fails the first call. A replacement that calls the keyword `capitalize` instead fails the second. The name of the positional-only `text` parameter can differ in an implementation because callers cannot supply it by that name.

### D07 — Generic callback protocol and variance

```python
from typing import Protocol, TypeVar

T_in = TypeVar('T_in', contravariant=True)
T_out = TypeVar('T_out', covariant=True)

class Transform(Protocol[T_in, T_out]):
    def __call__(self, value: T_in, /) -> T_out: ...

def stringify(value: object) -> str:
    return str(value)

operation: Transform[int, object] = stringify
print(operation(42))  # Expected: 42 (a string)
assert isinstance(operation(42), str)
```

The replacement accepts a broader input set (`object` contains `int`) and produces a narrower result set (`str` is a subtype of `object`). This is callable parameter contravariance and return covariance, as introduced in M11.11. In legacy generic protocols, variance declarations must be consistent with member usage. Modern parameter syntax can infer variance for ordinary type variables; do not extrapolate that to arbitrary `ParamSpec` variance flags.

### D08 — Runtime presence checks do not verify call signatures

```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class Reader(Protocol):
    def __call__(self, *, limit: int) -> str: ...

class WrongReader:
    def __call__(self, count: int, /) -> int:
        return count

candidate = WrongReader()
print(isinstance(candidate, Reader))  # Expected: True
try:
    candidate(limit=2)  # Deliberately invalid call for runtime demonstration.
except TypeError:
    print('incompatible call')  # Expected: incompatible call
```

As M11.07 explained, a runtime-checkable protocol can recognize members without verifying their signatures or behavioral correctness. Use a static checker and explicit behavioral tests. Do not treat `callable`, `isinstance(..., RuntimeProtocol)` or successful `inspect.signature` as an authorization or trust decision.

## 5. From ordinary wrappers to parameter specifications

A wrapper is a callable that invokes another callable, possibly adding behavior around the invocation. It often captures the target in a closure. A **transparent wrapper** in this lesson promises to preserve the accepted calls, result type and failure propagation of the target, except for a documented side effect such as counting attempts. This is an engineering contract, not an automatic property of a wrapper.

### D09 — A fixed-signature wrapper

```python
from collections.abc import Callable

def twice_result(fn: Callable[[int], int]) -> Callable[[int], int]:
    def wrapped(value: int) -> int:
        return fn(value) * 2
    return wrapped

print(twice_result(lambda n: n + 1)(4))  # Expected: 10
```

This wrapper works for an integer-to-integer contract only. It intentionally changes the value, though not its type. If asked to wrap arbitrary functions, copying this design for every number of parameters is not maintainable. A `TypeVar` can preserve an unknown return type but cannot by itself capture an arbitrary parameter list. `TypeVarTuple` captures a sequence of types, not the full callable parameter specification including keyword names and defaults.

### D10 — Preserving only the return type is insufficient

```python
from collections.abc import Callable
from typing import TypeVar

R = TypeVar('R')

def loose(fn: Callable[..., R]) -> Callable[..., R]:
    def wrapped(*args: object, **kwargs: object) -> R:
        return fn(*args, **kwargs)
    return wrapped

def describe(value: int, *, prefix: str) -> str:
    return f'{prefix}{value}'

wrapped = loose(describe)
print(wrapped(3, prefix='n='))  # Expected: n=3
try:
    wrapped(3, 'n=')
except TypeError:
    print('invalid call reached runtime')  # Expected: invalid call reached runtime
```

`R` links the original return type to the wrapper result. But the ellipsis does not link the parameter lists. The annotations `*args: object` and `**kwargs: object` describe individual elements/values as objects, not a relationship to `describe`. Python's actual call still fails when the wrapper forwards invalid arguments. `Callable[..., R]` is useful when the callable shape really is unknown, but it is the wrong default for a signature-preserving wrapper.

## 6. ParamSpec: preserve the parameter relationship

`ParamSpec` is a type parameter for a callable's input signature. In legacy syntax:

```text
P = ParamSpec('P')
R = TypeVar('R')
Callable[P, R]  =  callable accepting parameter specification P, returning R
```

In a generic wrapper, the same `P` connects the input callable to the output callable, and the same `R` connects their results. A checker determines the appropriate relationship from the callable supplied at the wrapper's creation. The original parameter names, kinds, types and omission behavior are available to static analysis to the extent represented by the input type. There is no runtime generation of a new signature-specific function. `Callable[P, R]` preserves the described callable relationship; it does not promise to preserve every extra attribute or concrete callable subclass. Overloaded, generic or union-typed inputs can require additional type-checker reasoning; test the particular public calls instead of assuming that every possible overload or type relationship survives wrapping unchanged.

### D11 — The roadmap's typed wrapper

```python
from typing import Callable, ParamSpec, TypeVar
from functools import wraps

P = ParamSpec('P')
R = TypeVar('R')

def traced(fn: Callable[P, R]) -> Callable[P, R]:
    @wraps(fn)
    def wrapped(*args: P.args, **kwargs: P.kwargs) -> R:
        return fn(*args, **kwargs)
    return wrapped

@traced
def add(a: int, *, b: int) -> int:
    return a + b

assert add(1, b=2) == 3
print(add(1, b=2))  # Expected: 3
```

This is a minimal decorator preview: `@traced` corresponds to defining the function and rebinding its name to `traced(add)` (ignoring the temporary binding details of decorator evaluation). `traced` captures the original function. Its `wrapped` function collects and forwards arguments. The `@wraps` line copies relevant metadata and establishes a `__wrapped__` link. The type contract comes from `Callable[P, R]` and the annotations, not from `wraps` itself.

| Step | Runtime event | Static relationship |
|---|---|---|
| 1 | Original `add` function is created | `(a: int, *, b: int) -> int` |
| 2 | `traced(add)` executes, returning a closure | `P` represents the input parameters; `R` is `int` |
| 3 | Caller invokes wrapped `add(1, b=2)` | The resulting callable allows the original call |
| 4 | Wrapper gets `args=(1,)`, `kwargs={'b': 2}` | These are the two components of `P` |
| 5 | Original call returns `3`; wrapper returns it | `R` remains `int` |

```text
Original callable ── Callable[P, R] ──> traced
       ↑                                 │
       │             closure             ▼
       └────────── fn(*args, **kwargs) ← wrapped ──> caller
                                         Callable[P, R]
```

`P.args` annotates `*args`; `P.kwargs` annotates `**kwargs`. They must be used in a matching forwarding context for the same parameter specification. They are not general annotations for local tuples or dictionaries, nor are they separately reusable type variables. A parameter that can be passed either positionally or by keyword can occur in either component depending on the call. Forward them together. Arbitrary edits to the forwarded argument collection can violate the contract even if a particular checker does not diagnose the change.

### D12 — Same wrapper, different concrete signatures

```python
from collections.abc import Callable
from typing import ParamSpec, TypeVar

P = ParamSpec('P')
R = TypeVar('R')

def preserve(fn: Callable[P, R]) -> Callable[P, R]:
    def call(*args: P.args, **kwargs: P.kwargs) -> R:
        return fn(*args, **kwargs)
    return call

def label(text: str, /, *, prefix: str = 'id:') -> str:
    return prefix + text

def empty() -> list[int]:
    return []

print(preserve(label)('A'), preserve(label)('A', prefix='item:'))
print(preserve(empty)())
# Expected: id:A item:A
# Expected: []
```

One generic wrapper works for a zero-argument function and a function with positional-only and keyword-only parameters. The call-site result type is linked to the input callable. `P` and `R` are solved for each generic function application, not once for the whole process. This is similar to using `TypeVar` for `first(items: list[T]) -> T` in M11.02, except that `P` captures a richer relationship.

### D13 — A different return type with the same input parameters

```python
from collections.abc import Callable
from typing import ParamSpec, TypeVar

P = ParamSpec('P')
R = TypeVar('R')

def as_pair(fn: Callable[P, R]) -> Callable[P, tuple[R, R]]:
    def call(*args: P.args, **kwargs: P.kwargs) -> tuple[R, R]:
        result = fn(*args, **kwargs)
        return result, result
    return call

def parse(text: str) -> int:
    return int(text)

print(as_pair(parse)('8'))  # Expected: (8, 8)
```

`ParamSpec` preserves the input parameters, while the output type changes explicitly. The original callable executes once, not twice. If `result` is mutable, the returned tuple contains two references to the same object, not two independent copies. A typed return relationship does not specify ownership or mutation rules; document them.

### D14 — Runtime introspection of a ParamSpec object

```python
from typing import ParamSpec, get_origin

P = ParamSpec('P')
print(get_origin(P.args) is P, get_origin(P.kwargs) is P)
# Expected: True True
```

The runtime typing objects carry information that tooling can inspect, but they do not contain the values passed to the wrapper or automatically implement runtime checking. A `ParamSpec` is not an argument collection to unpack into a call. The actual argument values live in the runtime `args` tuple and `kwargs` dictionary.

## 7. Generic callable interfaces beyond one wrapper

Sometimes a component needs to store a callable and expose its same call contract repeatedly, rather than returning a closure. A generic class can carry `P` and `R` and forward calls through `__call__`. This is useful only when the component has real responsibilities or state that justify a class.

### D15 — Generic callable class

```python
from collections.abc import Callable
from typing import Generic, ParamSpec, TypeVar

P = ParamSpec('P')
R = TypeVar('R')

class Operation(Generic[P, R]):
    def __init__(self, fn: Callable[P, R]) -> None:
        self._fn = fn

    def __call__(self, *args: P.args, **kwargs: P.kwargs) -> R:
        return self._fn(*args, **kwargs)

def describe(n: int, /, *, prefix: str) -> str:
    return f'{prefix}{n}'

operation = Operation(describe)
print(operation(3, prefix='n='))  # Expected: n=3
```

In generic class syntax, a concrete positional-only parameter specification may be expressed with a list of argument types, for instance `Operation[[int], str]`. Such an explicit list cannot encode all keyword-only names and default details. Let the checker infer a richer parameter specification from a callable when that is useful; avoid replacing it with a less precise list unnecessarily.

### D16 — Generic callback protocol

```python
from typing import ParamSpec, Protocol, TypeVar

P = ParamSpec('P')
R_co = TypeVar('R_co', covariant=True)

class Callback(Protocol[P, R_co]):
    def __call__(self, *args: P.args, **kwargs: P.kwargs) -> R_co: ...

def invoke(fn: Callback[P, R_co], *args: P.args, **kwargs: P.kwargs) -> R_co:
    return fn(*args, **kwargs)

def greet(name: str, /, *, loud: bool = False) -> str:
    return name.upper() if loud else name

print(invoke(greet, 'Ada', loud=True))  # Expected: ADA
```

A callback protocol may also declare other members when a consumer needs them. Do not add unrelated attributes or methods solely to make an interface appear more sophisticated. A simple `Callable[P, R]` is often sufficient. The supported standard relationship here is generic parameter forwarding; avoid relying on experimental or unspecified `ParamSpec` variance/bound semantics.

### D17 — Modern type-parameter syntax (3.12+)

```python
from collections.abc import Callable

def preserve[**P, R](fn: Callable[P, R]) -> Callable[P, R]:
    def call(*args: P.args, **kwargs: P.kwargs) -> R:
        return fn(*args, **kwargs)
    return call

type Callback[**P, R] = Callable[P, R]

def total(a: int, *, b: int = 0) -> int:
    return a + b

print(preserve(total)(2, b=4))  # Expected: 6
```

The `**P` in the type parameter list declares a parameter specification. It is not the same syntax as `**kwargs` in a function's runtime parameter list. The modern alias provides a reusable name; it does not construct a function or validate arguments. The generic class equivalent uses `class Operation[**P, R]: ...` rather than inheriting from `Generic[P, R]` explicitly. Keep the lab in traditional syntax so that its main mechanisms are directly comparable with the original roadmap and legacy code. Modern syntax requires a parser that supports it.

## 8. Concatenate: adapt a leading positional argument

Some wrappers intentionally change the input contract. Suppose an internal function requires a context object plus arbitrary other arguments, but callers should not repeatedly provide that context. `Concatenate` describes a fixed positional prefix followed by a parameter specification. In `Callable[Concatenate[Context, P], R]`, the first argument is supplied positionally and the remaining call parameters are described by `P`.

### D18 — Bind a leading context value

```python
from collections.abc import Callable
from dataclasses import dataclass
from typing import Concatenate, ParamSpec, TypeVar

P = ParamSpec('P')
R = TypeVar('R')

@dataclass(frozen=True)
class Context:
    prefix: str

def bind(fn: Callable[Concatenate[Context, P], R], context: Context) -> Callable[P, R]:
    def call(*args: P.args, **kwargs: P.kwargs) -> R:
        return fn(context, *args, **kwargs)
    return call

def format_value(context: Context, value: int, /, *, suffix: str = '') -> str:
    return f'{context.prefix}{value}{suffix}'

public = bind(format_value, Context('n='))
print(public(7, suffix='!'))  # Expected: n=7!
```

`Context` is the leading positional input consumed by the adapter. The original function accepts `(context, value, /, *, suffix='')`. The caller of `public` supplies only `value` and optionally `suffix`. Declaring the original context positional-only is a useful design: it cannot collide with a keyword passed to the wrapper. An input function that requires context exclusively by keyword cannot satisfy this positional-prefix contract.

```text
public caller: (value, suffix=...)
             │ P
             ▼
           wrapper  ── captured Context('n=')
             │ prepends context positionally
             ▼
  original: (context, value, /, *, suffix=...)
             │ R
             ▼
            result
```

`Concatenate` can represent a fixed number of leading positional arguments (and its final component is a parameter specification or ellipsis). It is not general-purpose signature surgery. It cannot directly express removal of an arbitrary keyword-only parameter or an inserted keyword-only name whose collision with `P` is unknown. It is also not a runtime tuple concatenation function. When an API must alter arbitrary named parameters, prefer a concrete callback protocol, explicit adapter function or overloads where appropriate rather than lying about the result type.

### D19 — Expose a new leading positional argument

```python
from collections.abc import Callable
from typing import Concatenate, ParamSpec, TypeVar

P = ParamSpec('P')
R = TypeVar('R')

def with_label(fn: Callable[P, R]) -> Callable[Concatenate[str, P], tuple[str, R]]:
    def call(label: str, /, *args: P.args, **kwargs: P.kwargs) -> tuple[str, R]:
        return label, fn(*args, **kwargs)
    return call

def score(value: int, *, scale: int = 1) -> int:
    return value * scale

print(with_label(score)('run-a', 3, scale=2))  # Expected: ('run-a', 6)
```

This adapter adds a public prefix instead of consuming one. `label` is positional-only; the remaining parameters come from `P`. The return type is deliberately changed to a labelled tuple. A genuine signature change should be explicit in the public contract, not concealed behind an identity-like annotation.

## 9. Four separate contracts: typing, binding, metadata and behavior

A major source of confusion is the word "signature". Four separate properties matter:

| Property | Evidence | What it cannot establish |
|---|---|---|
| Static call compatibility | `Callable[P, R]`, checker tests | That forwarding is correct at runtime |
| Physical argument binding | Actual call and runtime parameter kinds | That annotations are enforced |
| Introspection and metadata | `inspect.signature`, name/docstring, `__wrapped__` | That the wrapper implements the advertised behavior |
| Behavioral contract | Independent tests of results, effects and exceptions | Every possible untested behavior |

`functools.wraps` helps with metadata preservation. On ordinary Python wrapper functions, `inspect.signature` usually follows the `__wrapped__` chain by default. Passing `follow_wrapped=False` lets us inspect the wrapper rather than following that link. This is not a universal guarantee for all callable types or custom `__signature__` metadata. For a wrapper physically accepting `*args` and `**kwargs`, Python initially binds to that broad shape; the target's binding happens when it is invoked. A wrapper may therefore perform a side effect before the original function rejects an invalid call.

### D20 — Compare the two introspected signatures

```python
from collections.abc import Callable
from functools import wraps
from inspect import signature, Parameter
from typing import ParamSpec, TypeVar

P = ParamSpec('P')
R = TypeVar('R')

def preserve(fn: Callable[P, R]) -> Callable[P, R]:
    @wraps(fn)
    def call(*args: P.args, **kwargs: P.kwargs) -> R:
        return fn(*args, **kwargs)
    return call

def add(a: int, /, *, b: int) -> int:
    """Add two integers."""
    return a + b

wrapped = preserve(add)
public = signature(wrapped)
physical = signature(wrapped, follow_wrapped=False)
print(list(public.parameters), list(physical.parameters))
print(physical.parameters['args'].kind is Parameter.VAR_POSITIONAL)
print(wrapped(2, b=3))
# Expected: ['a', 'b'] ['args', 'kwargs']
# Expected: True
# Expected: 5
```

The metadata copied by `wraps` does not make the wrapper physically declare parameters `a` and `b`. It also does not make a weak `Callable[..., R]` contract precise. When changing a signature intentionally (as in `bind`), blindly using `wraps` can make introspection advertise the hidden argument. In this lesson the binder does not promise the original metadata or a reconstructed public signature. Advanced signature-preservation policies belong to M12.05.

### D21 — Valid static annotations do not enforce runtime values

```python
from collections.abc import Callable
from typing import ParamSpec, TypeVar

P = ParamSpec('P')
R = TypeVar('R')

def preserve(fn: Callable[P, R]) -> Callable[P, R]:
    def call(*args: P.args, **kwargs: P.kwargs) -> R:
        return fn(*args, **kwargs)
    return call

def identity(value: int) -> int:
    return value

# Deliberately weak view simulates a dynamic caller.
operation: Callable[..., int] = preserve(identity)
print(operation('not an int'))  # Expected: not an int
```

The target function does not validate `value`, so a string can be returned despite the promised `int`. Neither `ParamSpec` nor `TypeVar` performs conversion or validation. Application boundaries must validate runtime data using explicit rules; type checking catches many defects earlier but is not a security barrier. A runtime test that checks only a successful integer call does not establish correctness for arbitrary untrusted input.

### D22 — Exception propagation and exact forwarding

```python
from collections.abc import Callable
from typing import ParamSpec, TypeVar

P = ParamSpec('P')
R = TypeVar('R')

def preserve(fn: Callable[P, R]) -> Callable[P, R]:
    def call(*args: P.args, **kwargs: P.kwargs) -> R:
        return fn(*args, **kwargs)
    return call

failure = ValueError('synthetic failure')

def fail(*, name: str) -> int:
    raise failure

try:
    preserve(fail)(name='demo')
except ValueError as error:
    print(error is failure)  # Expected: True
```

The original exception propagates to the caller; it is not silently converted to a sentinel or retried. The traceback will include the wrapper frame. The exception identity can be preserved while the traceback gains a frame. For production code, avoid logging arbitrary exception messages or arguments that may contain sensitive values; design logging, retry and cancellation policies in their owning modules.

## 10. Guided lab — Typed call accounting and context binding

**Difficulty:** intermediate. **Objective:** design two reusable higher-order functions whose contracts can be statically checked and whose runtime behavior is independently tested. **Prerequisites:** sections 2–9; closure and exception basics. **Tools:** Python 3.13, standard library `dataclasses`, `functools`, `collections.abc`, `typing`, `inspect`, `unittest`; optional authorized mypy installation for the static gate. No network, model, credentials, framework or production system is required.

### 10.1 Requirements and contract

An offline evaluation pipeline executes synthetic scoring and formatting operations. It should count attempts, successful returns and ordinary exceptions without knowing the operation's concrete parameter list or result. Some operations require a fixed immutable execution context; consumers should supply only the remaining parameters. The goal is a reusable interface component, not a production monitoring platform.

| ID | Requirement | Expected evidence |
|---|---|---|
| L01 | `count_calls` accepts a callable with `P, R` and returns `Callable[P, R]` | Type assertions and valid calls |
| L02 | Forward all positional and keyword arguments exactly once | Call record and result |
| L03 | Keep default and keyword-only behavior | Valid omission and explicit keyword tests |
| L04 | Return original result, including `None` and mutable identity | Equality and identity checks |
| L05 | Increment `started` before forwarding; `succeeded` only on normal return | Count snapshot |
| L06 | Increment `failed` on `Exception`, re-raise original exception | Failure identity and count |
| L07 | Do not catch `BaseException` subclasses outside `Exception` | Propagation and documented counts |
| L08 | Invalid argument binding propagates `TypeError` and counts as an ordinary failed attempt | Runtime negative case |
| L09 | Independent count objects do not share state | Two wrappers, independent counts |
| L10 | Preserve relevant metadata for the transparent wrapper | `inspect.signature`, `__name__`, documentation |
| L11 | `bind_context` supplies the exact captured leading context once | Context identity and call record |
| L12 | Preserve remaining parameter and result relationship; support composition | Type assertions and execution |
| L13 | No argument logging, retries, external I/O or arbitrary execution | Source review and call-count tests |

**Assumptions:** trusted Python callables, synchronous single-threaded calls, finite local examples, fresh counters initially zero. The counter is a mutable data object owned by the caller; sharing it intentionally aggregates counts. No concurrency, locking, overflow budget, persistence, security validation or monitoring durability is promised. The target may raise exceptions. `BaseException` subclasses outside `Exception` propagate without incrementing `failed`; after such an interruption, `started` can exceed `succeeded + failed`. Do not treat the counts as business transaction guarantees. `RunContext` is a frozen record with immutable strings; it carries no secrets. The wrapper does not validate arbitrary target arguments or results. That responsibility remains at the application boundary. Neither the counter nor the binder should acquire resources.

**Architecture:**

```text
                           CallCounts (caller-owned)
                                   ↑
Caller ──> count_calls(target, counts) ──> returned wrapper
                                               │
                                               ▼
                                       target callable

Caller ──> bind_context(operation, context) ──> returned callable
                                               │
                                    context + original arguments
                                               ▼
                                          operation
```

The two functions are composable but have separate purposes. The first wraps a call without changing the static call interface; the second transforms that interface by supplying a leading argument. A wrapper should not contain business-specific formatting or scoring logic. Keep composition at the caller. If the only need is one fixed operation, an explicit function may be easier to maintain than a generic adapter.

### 10.2 Workspace and implementation sequence

Create a disposable directory outside the preserved curriculum tree. The following Python files are temporary exercise material, not additional scheduled curriculum files. Use a supported patch release in the Python 3.13 series. Run `python --version`, `python -m venv .venv`, then activate the environment (`source .venv/bin/activate` on Linux/macOS, `./.venv/Scripts/Activate.ps1` in PowerShell where permitted), or invoke its interpreter directly. Do not disable system execution policies. Record interpreter version, OS and dependency versions. The runtime lab needs no third-party libraries.

```text
callable_lab/
    contracts.py
    main.py
    test_contracts.py
    typing_positive.py
    typing_negative.py    # separate intentionally invalid static fixture
```

Before copying the implementation, write the generic signatures from memory and sketch how arguments flow. Implement the normal return path first, then the ordinary-exception path, and finally the binder. Write the expected counter values before running each test. Keep the negative fixture separate from runtime tests and from the passing checker command. Run all examples without `-O`.

### 10.3 Reference implementation — `contracts.py`

```python
from collections.abc import Callable
from dataclasses import dataclass
from functools import wraps
from typing import Concatenate, ParamSpec, TypeVar

P = ParamSpec('P')
R = TypeVar('R')

@dataclass
class CallCounts:
    started: int = 0
    succeeded: int = 0
    failed: int = 0

@dataclass(frozen=True)
class RunContext:
    run_id: str
    prefix: str

def count_calls(fn: Callable[P, R], counts: CallCounts) -> Callable[P, R]:
    """Count synchronous attempts; preserve calls and ordinary failures."""
    @wraps(fn)
    def wrapped(*args: P.args, **kwargs: P.kwargs) -> R:
        counts.started += 1
        try:
            result = fn(*args, **kwargs)
        except Exception:
            counts.failed += 1
            raise
        else:
            counts.succeeded += 1
            return result
    return wrapped

def bind_context(
    fn: Callable[Concatenate[RunContext, P], R], context: RunContext
) -> Callable[P, R]:
    """Bind context positionally; no original-signature introspection promise."""
    def wrapped(*args: P.args, **kwargs: P.kwargs) -> R:
        return fn(context, *args, **kwargs)
    return wrapped

def score(value: int, /, *, scale: int = 1) -> int:
    """Return a synthetic scaled score."""
    return value * scale

def format_score(
    context: RunContext, value: int, /, *, suffix: str = ''
) -> str:
    return f'{context.run_id}:{context.prefix}{value}{suffix}'
```

`except Exception` is deliberate: every ordinary error from the call is counted, then immediately re-raised using bare `raise`. It is not a broad recovery policy. The `else` branch runs only if the call completes normally. Do not place a `return` in `finally`, which could suppress the target's exception. Do not retry automatically; the target might already have performed a side effect. The binder does not use `wraps` because it deliberately changes the public call interface and does not advertise an introspected reconstructed signature.

### 10.4 Driver — `main.py`

```python
from contracts import CallCounts, RunContext, bind_context, count_calls, format_score, score


def main() -> None:
    counts = CallCounts()
    observed_score = count_calls(score, counts)
    print(observed_score(3), observed_score(3, scale=2))
    context = RunContext('demo', 'score=')
    public_format = count_calls(bind_context(format_score, context), counts)
    print(public_format(6, suffix='!'))
    print(counts.started, counts.succeeded, counts.failed)


if __name__ == '__main__':
    main()
# Expected: 3 6
# Expected: demo:score=6!
# Expected: 3 3 0
```

Trace the shared counter: initially `(0,0,0)`, after first score `(1,1,0)`, after second `(2,2,0)`, after formatted result `(3,3,0)`. `public_format` is the transparent wrapper around an already context-bound callable. It observes the public operation without changing which context is supplied. If the opposite composition order were used, the counter would observe the internal operation; in this simple success case counts match, but the placement of validation and failure accounting can differ. Specify what boundary your metric represents.

### 10.5 Runtime and resource considerations

The counter and context closure hold a bounded number of references (constant additional object count per wrapper); the original callable and captured objects remain alive while references are reachable. Per call, forwarding accepts `p` positional arguments and `k` keyword arguments, with ordinary tuple/dictionary construction and forwarding costs that depend on argument counts. The wrapper performs a constant number of counter operations besides forwarding and the target's own work. Under usual small-integer assumptions these are constant-time operations; arbitrary-size integers and allocation details make exact machine costs implementation-dependent. Do not assert that wrapper overhead is zero or negligible without measurement. No extra result copy is made. Recursion, concurrent calls, generators and async functions have different lifecycle and accounting semantics: a function returning a coroutine or generator may return normally before its deferred work runs. This lab measures synchronous call returns, not completion of deferred execution. Defer those policies to M12 and M19.

## 11. Runtime verification — independent test oracle

Write expected results from L01–L13 before looking at the implementation. The tests below are a reference suite, not a proof of all possible behavior. Use `unittest`, which is available in the standard library. Intentionally invalid runtime calls are made through a deliberately gradual callable view, not by suppressing a real checker error in production code. Only the test uses that view.

### `test_contracts.py`

```python
import inspect
import unittest
from collections.abc import Callable
from contracts import CallCounts, RunContext, bind_context, count_calls, format_score, score


class Interrupted(BaseException):
    pass


class ContractTests(unittest.TestCase):
    def test_keyword_and_default(self) -> None:
        counts = CallCounts()
        wrapped = count_calls(score, counts)
        self.assertEqual(wrapped(4), 4)
        self.assertEqual(wrapped(4, scale=3), 12)
        self.assertEqual(counts, CallCounts(2, 2, 0))

    def test_forward_once(self) -> None:
        seen: list[tuple[int, str, bool]] = []
        def target(a: int, /, text: str, *, flag: bool) -> str:
            seen.append((a, text, flag))
            return text * a if flag else text
        wrapped = count_calls(target, CallCounts())
        self.assertEqual(wrapped(2, text='x', flag=True), 'xx')
        self.assertEqual(seen, [(2, 'x', True)])

    def test_variadics(self) -> None:
        def target(*args: int, **kwargs: str) -> tuple[tuple[int, ...], dict[str, str]]:
            return args, kwargs
        wrapped = count_calls(target, CallCounts())
        self.assertEqual(wrapped(1, 2, label='x'), ((1, 2), {'label': 'x'}))

    def test_return_identity(self) -> None:
        result: list[int] = [7]
        def target() -> list[int]:
            return result
        self.assertIs(count_calls(target, CallCounts())(), result)

    def test_none_return(self) -> None:
        counts = CallCounts()
        def target() -> None:
            return None
        self.assertIsNone(count_calls(target, counts)())
        self.assertEqual(counts, CallCounts(1, 1, 0))

    def test_exception_identity(self) -> None:
        counts = CallCounts()
        failure = ValueError('fixture')
        def target(*, value: int) -> int:
            raise failure
        wrapped = count_calls(target, counts)
        with self.assertRaises(ValueError) as caught:
            wrapped(value=2)
        self.assertIs(caught.exception, failure)
        self.assertEqual(counts, CallCounts(1, 0, 1))

    def test_interruption(self) -> None:
        counts = CallCounts()
        def target() -> int:
            raise Interrupted('fixture')
        with self.assertRaises(Interrupted):
            count_calls(target, counts)()
        self.assertEqual(counts, CallCounts(1, 0, 0))

    def test_invalid_binding(self) -> None:
        counts = CallCounts()
        dynamic: Callable[..., int] = count_calls(score, counts)
        with self.assertRaises(TypeError):
            dynamic(2, 3)
        with self.assertRaises(TypeError):
            dynamic(scale=2)
        self.assertEqual(counts, CallCounts(2, 0, 2))

    def test_independent_counts(self) -> None:
        a, b = CallCounts(), CallCounts()
        first, second = count_calls(score, a), count_calls(score, b)
        first(1)
        second(2)
        second(3)
        self.assertEqual(a, CallCounts(1, 1, 0))
        self.assertEqual(b, CallCounts(2, 2, 0))

    def test_transparent_metadata(self) -> None:
        wrapped = count_calls(score, CallCounts())
        self.assertEqual(wrapped.__name__, score.__name__)
        self.assertEqual(wrapped.__doc__, score.__doc__)
        self.assertEqual(inspect.signature(wrapped), inspect.signature(score))
        physical = inspect.signature(wrapped, follow_wrapped=False)
        self.assertEqual(list(physical.parameters), ['args', 'kwargs'])

    def test_context_identity(self) -> None:
        context = RunContext('A', 'x=')
        seen: list[tuple[RunContext, int, str]] = []
        def target(ctx: RunContext, value: int, /, *, suffix: str = '') -> str:
            seen.append((ctx, value, suffix))
            return ctx.prefix + str(value) + suffix
        wrapped = bind_context(target, context)
        self.assertEqual(wrapped(9, suffix='!'), 'x=9!')
        self.assertEqual(len(seen), 1)
        self.assertIs(seen[0][0], context)
        self.assertEqual(seen[0][1:], (9, '!'))

    def test_context_default(self) -> None:
        public = bind_context(format_score, RunContext('R', 'v='))
        self.assertEqual(public(0), 'R:v=0')
        self.assertEqual(public(2, suffix='?'), 'R:v=2?')

    def test_composition(self) -> None:
        counts = CallCounts()
        public = count_calls(bind_context(format_score, RunContext('R', 'v=')), counts)
        self.assertEqual(public(5, suffix='!'), 'R:v=5!')
        self.assertEqual(counts, CallCounts(1, 1, 0))

    def test_bind_failure(self) -> None:
        failure = LookupError('fixture')
        def target(ctx: RunContext, /) -> str:
            raise failure
        public = bind_context(target, RunContext('R', ''))
        with self.assertRaises(LookupError) as caught:
            public()
        self.assertIs(caught.exception, failure)

    def test_shared_counts(self) -> None:
        counts = CallCounts()
        a = count_calls(score, counts)
        b = count_calls(score, counts)
        a(1)
        b(2)
        self.assertEqual(counts, CallCounts(2, 2, 0))


if __name__ == '__main__':
    unittest.main()
```

From the exercise directory run:

```bash
python main.py
python -m unittest -v test_contracts
```

Expected: the driver prints the three lines specified in section 10.4 and the 15 tests pass. A green test suite is not evidence of static-checker success. Test coverage also does not guarantee that every production callable or concurrency scenario is safe. The tests deliberately cover valid calls, default behavior, variadics, empty/no-result cases, failure identity, invalid binding, state ownership, metadata and composition. The test oracle for exact-once execution uses a separate call record; merely comparing returned values would miss duplicate calls.

## 12. Static verification — preserve the actual type relationships

Use a checker as a separate verification layer. For consistency with earlier lessons, the historical lab pin is `mypy==1.15.0`; it is not a claim about the latest or most secure release. If authorized, install from your approved package index in the isolated environment with `python -m pip install "mypy==1.15.0"`, and record `python -m mypy --version`. If installation fails, record the blocker rather than declaring that the fixtures passed. Pyright is an alternative, not a requirement to run both; record the exact version, Python target and strictness settings if you use it. Diagnostic text and some inference details differ among checkers. The following static expectations must be verified on the selected checker before the gate is complete.

### Passing fixture — `typing_positive.py`

```python
from collections.abc import Callable
from typing import Protocol, assert_type
from contracts import CallCounts, RunContext, bind_context, count_calls, format_score, score


class Score(Protocol):
    def __call__(self, value: int, /, *, scale: int = 1) -> int: ...


class Format(Protocol):
    def __call__(self, value: int, /, *, suffix: str = '') -> str: ...


def check() -> None:
    wrapped = count_calls(score, CallCounts())
    compatible: Score = wrapped
    assert_type(compatible(2), int)
    assert_type(wrapped(2, scale=3), int)
    public = bind_context(format_score, RunContext('R', 'n='))
    compatible_format: Format = public
    assert_type(compatible_format(2, suffix='!'), str)
    assert_type(public(2), str)
    assert_type(count_calls(public, CallCounts())(3, suffix='!'), str)

    def text() -> list[str]:
        return ['fixture']

    zero: Callable[[], list[str]] = count_calls(text, CallCounts())
    assert_type(zero(), list[str])


if __name__ == '__main__':
    check()
```

`assert_type(expression, ExpectedType)` asks a checker to verify the inferred static type of the expression; at runtime it returns the expression's value. It is not a runtime `isinstance` check. `reveal_type(wrapped)` can be added to a separate checker-only experiment to inspect the inferred callable signature. The exact display format is not part of the Python language specification. The positive fixture checks that the wrapper can be assigned to protocols requiring the correct keyword name and default, and that the return types do not collapse to an unspecified type.

### Negative fixture — `typing_negative.py` (do not execute)

```python
from collections.abc import Callable
from typing import Protocol, ParamSpec, TypeVar
from contracts import CallCounts, RunContext, bind_context, count_calls, format_score, score

wrapped = count_calls(score, CallCounts())
public = bind_context(format_score, RunContext('R', 'n='))

wrapped(1, 2)                        # N01: keyword-only scale
wrapped(value=1)                     # N02: positional-only value
wrapped(1, scale='2')                # N03: incompatible scale type
wrapped()                            # N04: missing required value
bad_result: str = wrapped(1)         # N05: int result, not str
public(RunContext('R', 'n='), 1)     # N06: hidden context is not public
public(1, scale=2)                   # N07: unknown keyword

class RequiredScale(Protocol):
    def __call__(self, value: int, /, *, scale: int = 1) -> int: ...

def mandatory(value: int, /, *, scale: int) -> int:
    return value * scale

bad_callback: RequiredScale = mandatory  # N08: default availability mismatch

def keyword_context(value: int, *, ctx: RunContext) -> int:
    return value

bad_bind = bind_context(keyword_context, RunContext('R', ''))  # N09: no leading context
bad_arity: Callable[[int, int], int] = wrapped  # N10: cannot accept two positionals

P = ParamSpec('P')
R = TypeVar('R')

def broken(fn: Callable[P, R]) -> Callable[P, R]:
    def inner(*args: P.args, **kwargs: P.kwargs) -> R:
        return fn(*args)              # N11: kwargs component missing
    return inner
```

Each numbered case is intentionally invalid according to the intended contract. Check the actual diagnostic location and reason, not just the exit code. A checker may emit more than one diagnostic for one case, or attach an error to a related expression; it may also have limitations. Do not count unrelated import errors as evidence. N11 is important: `P.args` alone does not promise that all required arguments are present. The two components belong together.

Run the following commands independently:

```bash
python -m mypy --strict --python-version 3.13 contracts.py main.py typing_positive.py
python -m mypy --strict --python-version 3.13 typing_negative.py
python typing_positive.py
```

Expected first checker result: no diagnostics. Expected second: diagnostics for N01–N11; nonzero exit status. The runtime command should complete normally. Test code is intentionally kept outside the required strict-checker target because runtime negative calls and introspection assertions serve a different purpose. Do not run the negative fixture. If a checker misses a case, isolate it in a minimal reproducible example, record the version and investigate the supported rule; do not add a fabricated diagnostic to the evidence. If the positive fixture fails, determine whether the source or the tool is wrong and preserve the failure until resolved.

## 13. Controlled defects, systematic debugging and code review

### 13.1 Test sensitivity experiment

First run the unmodified suite and retain its output. In a disposable copy of `contracts.py`, introduce one mutation at a time, run the complete tests, restore the source, and rerun the complete suite. Do not modify expected assertions to make the mutant pass. The following experiments are intentionally wrong:

| Mutation | Contract broken | Tests expected to detect it |
|---|---|---|
| Replace `result = fn(*args, **kwargs)` with `result = fn(*args)` | Keyword forwarding | keyword/default, forward-once, variadics, exception and composition cases |
| Insert a second `fn(*args, **kwargs)` immediately after assigning result | Exactly-once execution | `test_forward_once` (observed call record) |
| Replace bare `raise` in the ordinary-exception handler with `raise RuntimeError('replacement')` | Original failure propagation | `test_exception_identity`, invalid binding tests |
| Replace the binder's `context` with `RunContext(context.run_id, context.prefix)` | Exact object identity | `test_context_identity` (even though output text remains correct) |

The last mutation is a useful engineering test: value equality alone cannot establish that a dependency received the exact captured object. The reference contract explicitly promises identity, so the test is justified. If you change the requirement to permit copying, revise the contract and tests as an explicit design decision, not a hidden fix.

A failure caused only by a syntax error is not evidence that a behavioral test detects a meaningful defect. Confirm that the mutant can be imported, examine the actual failing test and restore the exact original file. Retain the final successful run. If a defect survives, add a test based on an independent requirement and repeat; do not celebrate the surviving mutation as success.

### 13.2 Debugging workflow

| Symptom | First investigation | Corrective action |
|---|---|---|
| Checker permits invalid calls after wrapping | Inspect the return annotation and inference | Preserve `P` instead of erasing it with `...` |
| Checker reports wrong keyword name | Compare consumer-permitted calls with callback definition | Use the correct keyword name or explicit adapter |
| Unexpected missing keyword at runtime | Trace `args` and `kwargs` using synthetic values | Forward both components unchanged |
| Wrapper result has broad union or unknown type | Check relationship between input and output return annotations | Use `R` if identity-like, or an explicit transformed type |
| `Concatenate` reports incompatibility | Locate the actual leading positional parameter | Make the injected argument positional-only or redesign adapter |
| `inspect.signature` shows hidden context | Check `__wrapped__` and metadata strategy | Do not claim an unchanged public signature for a signature-changing adapter |
| Tests show incorrect count on exceptions | Trace try/except/else and side-effect order | Count attempts and outcomes at the documented boundary |
| Calls happen twice | Inspect all target invocations and retry paths | Enforce exact-once contract with an independent call record |
| `TypeError` occurs before the target body runs | Review argument binding rules and supplied keywords | Fix the call rather than catching and suppressing the error |
| Import or syntax error on an older Python | Check interpreter version and imports | Use compatible legacy syntax and an approved backport where applicable |

When a checker error occurs, first read its complete message. Distinguish the callable the consumer expects from the callable supplied. Write a concrete call that the consumer may make but the supplied callable cannot accept. If the mismatch is in the return type, write a consumer operation that requires the expected result. This helps identify whether the problem is missing input compatibility, default availability, contravariance, covariance or a different relationship. M11.08 develops this diagnostic process in detail.

For a runtime defect, reduce the failing call to one synthetic example. Inspect the argument collections, record the target call count, compare the target's own behavior to the wrapper's and examine the traceback. Do not print real prompts, API keys, private dataset contents or user records. Logs should contain only deliberately selected synthetic information. `inspect.signature` can help explain call shapes, but a displayed signature may be misleading; use actual calls and tests to confirm behavior.

### 13.3 Design decision matrix

| Need | Prefer | Why not the more complex form? |
|---|---|---|
| One function taking one positional input | `Callable[[A], R]` | No parameter relationship needs preserving |
| Specific named/defaulted callback | `Protocol` with `__call__` | Rich concrete interface is clearer than an arbitrary `P` |
| Arbitrary transparent wrapper | `Callable[P, R]` + `ParamSpec` | Fixed signatures and ellipsis lose information |
| Arbitrary input, deliberately transformed result | `Callable[P, NewResult]` | Do not pretend the result is still `R` |
| Bind or prepend a positional prefix | `Concatenate` | Explicit transformation, no hidden arbitrary keyword surgery |
| Unknown dynamic plugin interface | Explicit validation and narrow adapter | Gradual typing alone cannot establish trust |
| One known target with a small signature change | Explicit function | Generic machinery may be unnecessary |

Prefer fewer abstractions and a small public surface. The generic signatures make dependencies easier to substitute and document, but they increase the cognitive load of code review. A new wrapper can affect stack traces, latency, debugging and object lifetimes. Evaluate the value of the abstraction against its cost. Do not automatically wrap every function.

### 13.4 AI-assisted coding review

Write the forwarding wrapper and its tests without AI first. If you later ask a coding assistant to improve it, inspect every changed signature and call. Reject changes that replace a precise type relationship with `Any`, `Callable[..., Any]`, unchecked `cast`, broad ignores or removed tests merely to achieve a green checker. Ask the assistant to explain its assumptions, then verify against the actual source and run your own independently designed failure cases. Do not let generated code install unknown packages, read credentials, call paid services or alter the approved curriculum files. Record which tests and diagnostics you personally reproduced. You should be able to rebuild the wrapper without AI and explain exactly where runtime binding occurs.

## 14. Independent practice and engineering applications

Complete these exercises in temporary local Python files. Do not copy the guided implementation line by line. For all exercises use synthetic data, Python 3.13, the same checker protocol and `unittest`; no external I/O or third-party packages beyond the authorized checker. Record source, independently written tests, execution commands, environment, expected versus actual outputs and diagnostics. Delete the disposable files when no longer needed, retaining only non-sensitive evidence. Each exercise has an explicit contract and graduated hints; consult hints only after an independent attempt.

### E01 — Typed transformation pipeline (beginner/intermediate)

**Objective:** choose a concrete callback protocol over an unnecessarily generic one. A normalizer accepts a positional-only text input, plus a keyword-only `strip: bool = True`, and returns a string. Implement two unrelated normalizers and a consumer that applies one to a list of strings. One normalizer lowercases, the other uppercases; both honor `strip`. The consumer accepts `list[str]` and the protocol, exposes its own keyword-only `strip: bool = True`, passes that flag unchanged, returns a new `list[str]` in original order, does not mutate input and calls the chosen normalizer once per element. No external input or I/O; do not claim automatic runtime validation.

| Input and selected implementation | Expected output |
|---|---|
| `[' A ', 'b']`, lower, default strip | `['a', 'b']` |
| `[' A ', 'b']`, upper, `strip=False` | `[' A ', 'B']` |
| `[]`, either | `[]` |
| Callback with required `strip` instead of default | Static rejection when assigned to the protocol |
| Callback raises `ValueError` on a fixture | Error propagates; no retry |

**Decomposition:** define the contract, implement normalizers, implement consumer, then test both implementations, identity/nonmutation, order and exact calls with a spy-like call recorder from M11.07. The output list requires O(n) element references; text transformation work depends on total text length and Unicode operations. Do not assert that output strings always have the same length as input. Hint 1: use `Protocol.__call__`; hint 2: place `/` and `*` intentionally; hint 3: use a loop and append exactly once per input. Deliver a passing checker fixture, a negative fixture, and a test suite. Acceptance requires all cases, no cast/ignore workaround, and a written explanation of why `Callable[[str, bool], str]` does not express this named keyword contract.

### E02 — Return-transforming envelope (intermediate)

**Objective:** retain arbitrary input parameters while changing the result type. Implement `envelope(fn)` returning a callable that invokes `fn` once and returns a frozen generic dataclass `Result[R]` with one field `value: R`. Do not catch or convert exceptions. Use `ParamSpec` and `TypeVar` (or equivalent modern syntax); don't hard-code `int` or `str` in the generic wrapper. The envelope holds the original reference, so a frozen outer record does not imply deep immutability. Test zero-argument functions, positional-only plus keyword-only functions, mutable results, `None` and errors.

Example target `def label(value: int, /, *, prefix: str='n=') -> str` produces `Result(value='n=4')` after `wrapped(4)`. A mutable list returned by another target must satisfy `wrapped().value is original_list`. An invalid `wrapped(value=4)` must be rejected by a checker and fail at runtime if forced through a dynamic test boundary. A function raising a specific `ValueError` must propagate that same instance. Use an independent call record to detect duplicate invocation.

Hint 1: solve the input and output relationships separately; hint 2: the public return annotation is `Callable[P, Result[R]]`; hint 3: keep the target result in one local variable. Complexity: one additional envelope allocation and constant references beyond the target and ordinary forwarding. Acceptance requires both concrete result types verified statically, original result identity verified at runtime, failure cases and independent evidence. Explain why the original result type alone is not a sufficient public return contract.

### E03 — Context-bound scoring with two providers (advanced within this lesson)

**Objective:** combine `Concatenate`, structural compatibility and contract testing. Define an immutable `EvaluationContext` with `run_id` and `offset: int`. Implement a binder that accepts a callable whose first positional argument is that context and preserves the remaining signature. Two local scorers share a public call shape `(value: int, /, *, factor: int = 1) -> int`. Scorer A returns `(value + offset) * factor`; scorer B returns `value * factor + offset`. They are intentionally different algorithms, not equivalent results. The consumer depends on the shared callable interface, not their implementations; the tests verify both each provider's own expected results and the common call contract. No network, models or credentials.

For `offset=2`, `value=3`, `factor=4`, A returns 20 and B returns 14; with `factor` omitted, both return 5. Verify a zero value with `factor=0` (A returns 0; B returns 2), exact context identity, one call per invocation, independent contexts, exception propagation, and rejection of a provider requiring context only by keyword. Decide whether an invalid domain input (e.g., negative factor) is permitted; document and test the chosen policy consistently in both providers, with explicit checks if rejecting. Do not confuse type compatibility with semantic equivalence.

Hint 1: type the bound public operation first; hint 2: `Callable[Concatenate[EvaluationContext, P], R]` describes the internal callable; hint 3: a common consumer protocol can describe the final positional/keyword call. Deliver two providers, binder, passing and negative checker fixtures, shared test cases plus provider-specific oracles and a short architectural decision note. Acceptance requires independent expected calculations, failure and ownership tests, no hidden context supplied by callers, and an unaided explanation of why a keyword-only context does not satisfy the positional prefix.

### 14.1 Transfer to engineering work

| Domain | Example application | Limit of the lesson |
|---|---|---|
| Software/backend | Typed middleware around a synchronous service method | Full request lifecycle and async server middleware later |
| Data engineering | Typed transform callbacks and validation stages | Distributed execution and schema enforcement later |
| ML engineering | Wrap a scoring function without losing threshold or keyword contracts | No model training or numerical correctness guarantee |
| MLOps | Count synchronous evaluation attempts, attach a run context | Real metrics, tracing and durable storage need separate design |
| Generative AI and agents | Type tool callbacks and provider adapters | Static signatures do not make untrusted tool arguments safe |
| DevOps and AI infrastructure | Bind immutable configuration to operational functions | Authorization, process safety and concurrency are distinct requirements |

The shared lesson is separation of callable compatibility from behavior and environmental effects. A precise static type is valuable when integrating many independent components, but never sufficient to prove reliability or security. Later modules turn these local mechanisms into tested, monitored systems.

## 15. Knowledge assessment — answer before reading the key

Use paper or a local Markdown note. Explain your reasoning, predict results, then execute a minimal experiment. Do not use an AI answer as evidence of your own understanding.

1. What is the difference between passing `f` and `f()`?
2. What does `Callable[[int], str]` promise to a consumer?
3. Can a function with an extra defaulted parameter satisfy that type? Why?
4. Why does `Callable[..., R]` not preserve keyword-only parameters?
5. What is the difference between `Callable[[], R]` and `Callable[..., R]`?
6. Can `Callable[[int], int]` express an input that must be called `value` by keyword?
7. What is a callback protocol, and when is it preferable?
8. Why can a function taking `object` and returning `str` satisfy a consumer needing `Callable[[int], object]`?
9. Does `callable(obj)` establish return type or signature compatibility?
10. Why can't an ordinary `TypeVar` describe an arbitrary parameter list?
11. In `Callable[P, R]`, what is captured by `P` and what by `R`?
12. Why must the `P.args` and `P.kwargs` components be forwarded together?
13. What does `Callable[P, tuple[R, R]]` express? Does it guarantee two independent values?
14. What is the modern syntax for declaring a parameter specification in a generic function?
15. What does `Callable[Concatenate[Context, P], R]` describe?
16. Can a callable requiring context exclusively by keyword satisfy that positional-prefix contract?
17. Can `Concatenate` remove any arbitrary keyword-only parameter?
18. What is the difference between `@wraps(fn)` and `Callable[P, R]`?
19. Why can `inspect.signature(wrapped)` differ from `inspect.signature(wrapped, follow_wrapped=False)`?
20. When does original argument binding occur in a wrapper accepting `*args, **kwargs`?
21. Does an ordinary `ParamSpec` annotation prevent an untrusted caller passing the wrong value type?
22. Why is a call recorder useful when testing an exactly-once wrapper?
23. In the lab, what are counts after one normal return and one `ValueError`?
24. What are counts after a fresh wrapper receives a `BaseException` outside `Exception`? Why?
25. Can a synchronous call counter prove an async operation completed successfully?
26. Why must intentionally invalid checker fixtures be separated from passing files?
27. Is a checker-approved callback necessarily a behaviorally safe substitute?
28. When should you prefer a plain explicit adapter to `ParamSpec` and `Concatenate`?

### Review key

1. `f` references a callable; `f()` invokes it. 2. One positional integer can be supplied and a string result is expected. 3. Yes, if the extra parameter can be omitted and all consumer calls are supported. 4. The ellipsis leaves input constraints gradual rather than linking them to the original. 5. The empty list requires a callable that can be invoked with no arguments; ellipsis does not statically specify the call shape. 6. Not directly; use a callback protocol. 7. A protocol declaring `__call__`; useful for named/defaulted parameters or richer interfaces. 8. It accepts every required input and its return is assignable to the expected return (contravariance/covariance). 9. No. 10. It represents a type relationship, not names, kinds and argument omission rules. 11. Input signature and result type respectively. 12. Position-or-keyword parameters may be passed through either component; separate forwarding loses call information. 13. Same input signature and a pair of results of type `R`; no ownership or copying guarantee. 14. `def f[**P, R](...)`. 15. A leading positional context followed by the remaining `P`, returning `R`. 16. No. 17. No. 18. The former preserves metadata and links to a wrapped object; the latter communicates a static type relationship. 19. Default inspection follows `__wrapped__`; disabling it exposes the wrapper's own signature in the ordinary example. 20. When the wrapper invokes the original callable. 21. No; explicit runtime validation remains necessary. 22. Repeated calls can produce the same value but duplicate effects. 23. `(2, 1, 1)` in `(started, succeeded, failed)` order. 24. `(1, 0, 0)` because the wrapper does not catch that interruption. 25. No; deferred execution has its own lifecycle. 26. Otherwise intentional errors pollute the passing gate; they also should not be run at runtime. 27. No; test the behavioral contract. 28. When the target signature is known and the generic abstraction offers no meaningful reuse or flexibility.

## 16. Compatibility, mastery gate and downstream handoff

| Feature | Standard-library or syntax availability | Practical guidance |
|---|---|---|
| `typing.Callable` | Python 3.5+ | Legacy compatibility alias; prefer `collections.abc.Callable` in current code |
| `typing.Protocol` | Python 3.8+ | Backports exist; verify chosen library and checker |
| `collections.abc.Callable[...]` | Python 3.9+ | Preferred annotation spelling on baseline |
| `ParamSpec`, `Concatenate` | Python 3.10+ | Backported by `typing_extensions`; verify selected version and older-interpreter limitations |
| `typing.assert_type` | Python 3.11+ | Static assertion, not runtime validation |
| `def f[**P, R]`, generic `type` aliases | Python 3.12+ | Parser feature; a library import or future annotations cannot backport the grammar |
| `ParamSpec` defaults | Python 3.13+ in standard typing | Orientation only; omit defaults here to avoid unnecessary complexity |
| `functools.wraps` / `inspect.signature` | Available on baseline | Metadata and inspection, not static or runtime validation |

`typing_extensions` is a third-party package. On earlier supported interpreters one may import `ParamSpec` and `Concatenate` from it, using the legacy `TypeVar`/`ParamSpec` declarations. Select a package version supporting the target interpreter and feature; avoid assuming every modern introspection API behaves identically on backported typing objects. If supporting Python 3.9 or older, review all syntax and imports (including `assert_type`) and use a compatible `Callable` spelling. Test the real interpreter and selected checker target in separate environments; a parser probe on a newer Python is not a substitute for executing an older interpreter. `ParamSpec` variance/bound flags are not needed for this lesson; avoid relying on undefined semantics or experimental checker behavior.

### 16.1 Evidence and mastery gate

Keep a small evidence record for this lesson: exact source path and revision, interpreter and OS, checker version/configuration, the actual commands and exit statuses, input/output oracles, failures and corrections, and a brief explanation of remaining limitations. Separate predicted from observed evidence. Do not enter a passing status if a required tool or approved prerequisite is unavailable. Use shared approved templates when accessible; the fields here are a minimal local record and do not replace them.

| Gate | Independent evidence required |
|---|---|
| G01 | Explain callable objects, parameter kinds and higher-order functions without AI |
| G02 | Select between fixed `Callable`, ellipsis and callback protocol and justify the selection |
| G03 | Demonstrate callable parameter contravariance and return covariance with one counterexample |
| G04 | Implement an arbitrary wrapper using `ParamSpec` and `TypeVar` from memory |
| G05 | Implement context binding with `Concatenate` and explain positional-prefix limits |
| G06 | Show passing positive checker fixture and intended negative diagnostics; record tool version |
| G07 | Pass all 15 independent runtime tests and explain exception/count policies |
| G08 | Detect all four controlled mutants and rerun the restored passing suite |
| G09 | Explain metadata, physical signature, static contract and behavioral evidence separately |
| G10 | Complete E01–E03 independently, including your own additional edge case and verification evidence |
| G11 | Review compatibility and security assumptions; defend the design and identify one simpler alternative |

A gate is incomplete when any required evidence is missing. Correct the smallest failed prerequisite, rerun the affected experiments and then the complete gate. A successful file-generation review is not evidence of learner completion. A green runtime suite cannot waive required static-checker verification.

### 16.2 What comes next

In the mandatory file-design sequence the next file is `../SC04-Type-Checker-Diagnostics-and-Runtime-Validation/08-type-checker-diagnostics-any-object-and-cast.md`, followed by M11.09. In the recommended learning sequence those lessons may already have been studied before M11.10. M12.04 expands decorator construction and execution order; M12.05 revisits metadata preservation, introspected and physical signatures, and typed decorators. M13.07 develops callable objects in greater depth. M16 develops library interfaces and architectural boundaries, and later concurrency/production modules own async, instrumentation and retry policies. Use the generic contracts and independent tests from this lesson when those modules require them, instead of re-teaching the same mechanism.
