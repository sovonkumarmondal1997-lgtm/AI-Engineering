# 01 — Introspection with `inspect` and `dir`

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C07-Advanced Python Language and Runtime Engineering/`  
**Module:** `26-Metaprogramming-and-Dynamic-Python/`  
**Subcategory:** `SC01-Introspection-and-Dynamic-Attributes/`  
**Lesson:** 26.01 — Core  
**Teaching runtime:** CPython 3.13; standard library only  
**Suggested study time:** 3–4 hours, excluding prerequisite revision. Progress is determined by mastery, not elapsed time.

## 1. Purpose and learning outcomes

An engineer often receives an object or callable without knowing its exact implementation. For example, an ML pipeline may receive a preprocessing function from an internal extension package. Before integrating it, the engineer needs to discover its interface, identify accepted arguments and understand what cannot be established by inspection alone.

Introspection is the ability to examine live Python objects and their metadata while a program is running. It is a foundation of dynamic programming, debugging, documentation tools, dependency injection and plugin systems. It is not a requirement to make ordinary programs dynamic. If a function has a known, stable interface, a direct call and an explicit contract are usually simpler.

By the end of this lesson, you should independently be able to:

- Distinguish identity, type, value, namespace, attribute and callable metadata.
- Select and use `type`, `id`, `isinstance`, `issubclass`, `dir`, `vars` and appropriate `inspect` functions.
- Inspect functions, bound methods, classes, modules, callable instances and generator/coroutine state.
- Read all five parameter kinds, default values and return annotations; validate argument shape without invoking the target callable.
- Recognize limitations of native callables, decorators, source retrieval and dynamic attribute discovery.
- Compare ordinary and static lookup; explain descriptor side effects and why inspection is not a security sandbox.
- Implement and test a small developer-only callable interface report without exposing instance values or credentials.

**Scope boundary:** This lesson observes interfaces, not dynamic mutation. Lesson 26.02 owns `getattr`/`setattr` and custom attribute hooks in depth; 26.03 owns advanced decorator implementation; 26.04–07 own class creation; 26.08–11 own ASTs, dynamic execution and declarative design. Module 27 owns interpreter frames, bytecode and runtime instrumentation. Earlier Modules 11–13 own typing, decorators and the data model.

## 2. Prerequisites and entry diagnostic

| Prerequisite | Earlier owner | Check before continuing |
|---|---|---|
| Identity vs equality; collection references | Modules 02, 05 | Explain why two equal lists can be different objects. |
| Functions, positional/keyword arguments and scope | Module 04 | Write a function with a positional-only and keyword-only parameter. |
| Exceptions | Module 06 | Distinguish `TypeError`, `ValueError`, `AttributeError`, `OSError`. |
| Classes, inheritance and bound methods | Module 10 | Explain the role of `self` when calling a method. |
| Annotations and callable contracts | Module 11 | Explain why an annotation does not validate input by itself. |
| Generators, decorators and `wraps` | Module 12 | Predict when a generator body first executes; explain wrapping. |
| Properties, descriptors, MRO and slots | Module 13 | Explain why reading a property can execute a function. |
| Registry design, testing, security and review | Modules 09, 16, 17, 20, 23 | Identify a trust boundary and write a negative test. |
| Runtime/version awareness | Module 24 | Record the actual interpreter and distinguish documented from tested support. |

Attempt the checks without AI. If you cannot explain one, revisit its owning module and write a small example before proceeding. In particular, descriptor lookup and argument binding are essential, not optional prerequisites.

## 3. Environment and study workflow

Use a trusted local interpreter, a text editor and a disposable working directory outside the curriculum tree. No third-party dependency, service, network connection, GPU or privileged permission is required. Use an available maintained CPython 3.13 patch for practice. Linux, macOS and Windows are reasonable intended environments; actual compatibility requires running the examples there.

In a terminal, first run:

```bash
python --version
python -c "import platform,sys; print(sys.implementation.name, platform.python_version(), platform.system(), platform.machine())"
python -c "import sys,sysconfig; print('free-threaded build:',sysconfig.get_config_var('Py_GIL_DISABLED'))"
```

If `python` is not available, use the command for your explicitly selected interpreter (`python3` or Windows `py -3.13`) consistently. If the installed version is different, record it; do not label the run 3.13. Use a fresh process per example. Work with synthetic objects and fixed local code. Never paste real secrets, customer data, environment dumps or production service objects into these experiments.

Each Python block below is a standalone script unless labelled otherwise. Save it under the suggested name in your scratch directory and run `python <filename>.py`. Predict the output first, type the code, run it, explain the outcome, change one condition and add a negative test. Displayed output is an expected outcome to compare against your own run, not your own execution evidence. Do not run with `-O`; assertions are learning checks and can be removed by optimization. They are not production input validation.

## 4. First principles: what is being inspected?

| Term | Meaning |
|---|---|
| Introspection | Examining the structure or state of a live object. |
| Reflection | Broader ability to reason about program structure at runtime, sometimes including dynamic changes; terminology varies. |
| Metaprogramming | Code that works with program structure, constructs or transforms other program components. |
| Identity | Which particular object a reference denotes. |
| Type | The class of the object, which helps determine supported operations. |
| Value | Data or logical state represented by the object. |
| Namespace | A mapping associating names with objects. |
| Attribute | A named member obtained from an object through attribute lookup; not necessarily a stored field. |
| Descriptor | An object that participates in attribute access through special methods such as `__get__`. |
| Callable | An object that can be invoked using call syntax; functions, classes and suitable instances are examples. |
| Signature | A representation of a callable's parameter interface and return annotation. |
| Metadata | Information describing an object, such as its name or argument interface. |

Introspection does not intentionally modify the inspected object. However, inspection can incidentally trigger code that changes state. Dynamic modification intentionally alters program structure or state. This distinction is important: observing is an intention, not a guarantee of purity.

### 4.1 The reference model

```text
name a ──┐
         ├──> one live list object [1, 2] ──> type list
name b ──┘
name c ─────> another list object [1, 2] ──> type list
```

`a is b` asks about identity; `a == c` asks about equality. `id()` yields an integer identifying an object for its lifetime. An identifier may be reused once an object is gone. CPython uses an address-derived identity (the object's address); Python does not require that representation in other implementations. Never persist an `id` as a database key or infer object size from it.

### 4.2 Type and inheritance inspection

| API | Result and use | Caveat |
|---|---|---|
| `type(obj)` | Actual class object | Exact type check excludes subclasses. The three-argument form is deferred to 26.06. |
| `id(obj)` | Integer identity | Lifetime-local; not a stable cross-process identifier. |
| `isinstance(obj, classinfo)` | Boolean instance relationship | Includes subclasses and applicable virtual/structural checks; custom hooks may execute. |
| `issubclass(cls, classinfo)` | Boolean class relationship | Reflexive for ordinary classes; invalid class arguments can raise `TypeError`. |
| `callable(obj)` | Boolean callability indication | Does not establish which arguments work or that a call succeeds. |

`classinfo` may be a type, tuple of accepted types or applicable union type. Avoid invalid parameterized generics such as `list[int]` in runtime checks. ABC registration and runtime-checkable protocols can have special semantics; do not infer a complete contract from these checks.

**Demo A — `demo_a.py`:**

```python
class Processor:
    pass

class TextProcessor(Processor):
    pass

x = TextProcessor()
a = [1, 2]
b = a
c = [1, 2]
print(type(x).__name__)
print(type(x) is Processor, isinstance(x, Processor))
print(issubclass(TextProcessor, Processor))
print(a is b, a == c, a is c, id(a) == id(b))
print(isinstance(True, int), type(True) is int)
try:
    issubclass(x, Processor)
except TypeError:
    print("expected class, not instance")
```

Expected:

```text
TextProcessor
False True
True
True True False True
True False
expected class, not instance
```

`type(x)` returns the precise class `TextProcessor`, but `isinstance` recognizes inheritance. `bool` is a subclass of `int`; if a domain specifically rejects booleans, exact-type validation can be justified. Do not use exact-type comparisons indiscriminately because they can break polymorphism.

## 5. Discovering namespaces and attributes

### 5.1 `dir`: a discovery aid, not an interface specification

`dir()` with no argument lists names in the current local scope. `dir(obj)` attempts to list relevant attribute names in sorted order. Typical ordinary instances include names from their class and inherited classes as well as instance members. Modules and classes have their own discovery behavior. The object may customize discovery using `__dir__`. A name may be listed but fail on access, and a dynamically generated name may be absent. The exact list can differ between Python releases or implementations.

### 5.2 `vars` and `__dict__`: the stored namespace

`vars(obj)` retrieves the object's `__dict__` when available; ordinary instance and module dictionaries are live mappings, not copies. A class exposes a read-only mapping proxy over its own namespace; the proxy can reflect subsequent class changes. Inherited names are not necessarily stored there. Some objects (including many built-ins and slotted instances) have no instance dictionary, causing `vars(obj)` to raise `TypeError`. A custom `__dict__` lookup can also execute code.

`vars()` without an argument behaves like `locals()`. In CPython/Python 3.13 optimized scopes, the local dictionary is a fresh snapshot rather than a supported mechanism for changing local variable bindings; module/class namespace behavior differs. Do not use it to change local variables. The lesson treats mappings as read-only for observation. A shallow copy still contains references to values and may contain secrets.

**Demo B — `demo_b.py`:**

```python
import inspect
import math
from types import MappingProxyType

class Base:
    category = "processor"

class Processor(Base):
    def __init__(self):
        self.batch_size = 8

    @property
    def label(self):
        return "demo"

class Slotted:
    __slots__ = ("count",)

    def __init__(self):
        self.count = 1

p = Processor()
print(sorted(vars(p)))
print("category" in dir(p), "category" in vars(Processor))
print("label" in dir(p), "label" in vars(p))
print(isinstance(vars(Processor), MappingProxyType))
print(inspect.ismodule(math), "sqrt" in vars(math))
try:
    vars(Slotted())
except TypeError:
    print("no instance dictionary")
print("count" in dir(Slotted()))
```

Expected:

```text
['batch_size']
True False
True False
True
True True
no instance dictionary
True
```

### 5.3 How the lookup relates to stored namespaces

Conceptual diagram for ordinary instance lookup (not a universal implementation algorithm):

```text
p.label
  |
  v
class/MRO data descriptor? ---> yes ---> invoke descriptor
  | no
  v
instance dictionary? ---------> yes ---> stored value
  | no
  v
class/MRO member? ------------> yes ---> bind descriptor if needed
  | no
  v
__getattr__ fallback if defined, otherwise AttributeError
```

This explains why `dir`, `vars` and a resolved attribute are different views. A class property exists in a class namespace, not necessarily in an instance dictionary. A bound method is produced during lookup; the underlying function is typically stored in the class. Custom `__getattribute__` can alter ordinary behavior; class and metaclass lookup have additional rules. Review Module 13 rather than memorizing this diagram as a complete algorithm.

### 5.4 Dynamic discovery can be incomplete

**Demo C — `demo_c.py`:**

```python
class Virtual:
    def __dir__(self):
        return ["advertised"]

    def __getattr__(self, name):
        if name == "virtual":
            return 42
        raise AttributeError(name)

obj = Virtual()
print(dir(obj))
print(obj.virtual)
try:
    obj.advertised
except AttributeError:
    print("advertised name cannot be read")
```

Expected: `['advertised']`, then `42`, then `advertised name cannot be read`. This is a deliberately synthetic example: it demonstrates how a discovery list may omit an accessible member and include an inaccessible one. Do not implement custom attribute behavior merely to make an object appear sophisticated.

## 6. The `inspect` module: identify the object before inspecting details

`inspect` is a standard library module that provides structured inspection APIs. Use targeted predicates instead of guessing from string representations.

| Predicate | Intended classification |
|---|---|
| `ismodule` | Module object |
| `isclass` | Class object |
| `isfunction` | Python function object |
| `ismethod` | Bound Python method |
| `isbuiltin` | Built-in function or bound built-in method |
| `isroutine` | Common function/method-like objects, including supported descriptor types |
| `isgeneratorfunction` / `isgenerator` | Generator function / generator object |
| `iscoroutinefunction` / `iscoroutine` | Coroutine function / native coroutine object |
| `isawaitable` | Object usable with `await` |
| `isasyncgenfunction` / `isasyncgen` | Async-generator function / async-generator object |

Not every callable is a function. A class and an instance with `__call__` can be callable without satisfying `isfunction` or `ismethod`. The specific classification of wrapped functions can be version-dependent. A coroutine function produces a coroutine object, whereas an async-generator function produces an async iterator.

**Demo D — `demo_d.py`:**

```python
import inspect
import math

class Scaler:
    def scale(self, value):
        return value * 2

    def __call__(self, value):
        return self.scale(value)

obj = Scaler()
method = obj.scale
print(inspect.ismodule(math), inspect.isclass(Scaler))
print(inspect.isfunction(Scaler.scale), inspect.ismethod(method))
print(method.__self__ is obj, method.__func__ is Scaler.scale)
print(callable(obj), inspect.isfunction(obj), inspect.isbuiltin(len))
print(inspect.signature(Scaler.scale), inspect.signature(method))
```

Expected:

```text
True True
True True
True True
True False True
(self, value) (value)
```

The bound method carries the instance and underlying function. The caller does not supply `self` again. For ordinary functions you can inspect `__name__`, `__qualname__`, `__doc__`, `__module__`, `__defaults__`, `__kwdefaults__`, `__annotations__` and `__code__`. These are metadata or live references, not universally available on all callable objects. Defaults may contain mutable objects or secrets; never dump them for arbitrary callables. Code objects and execution frames are revisited in Module 27. For classes use `__bases__`, `__mro__` or `inspect.getmro(cls)`; for modules, names and explicitly known public exports are useful, while `__file__` can be absent and `__all__` is not a security boundary.

## 7. Callable signatures and argument binding

A callable signature answers a structural question: what argument shape does this callable advertise? It can support developer tooling and contract checks, but it cannot prove behavioral correctness, absence of side effects, annotation validity or security.

### 7.1 Read the signature

`inspect.signature(obj, *, follow_wrapped=True, globals=None, locals=None, eval_str=False)` is the Python 3.13 interface. It returns a `Signature` object containing ordered parameter metadata and a return annotation. `follow_wrapped` controls following wrapper metadata, not actual invocation. `globals` and `locals` can be supplied for annotation resolution when required; keep `eval_str=False` for ordinary inspection of trusted examples. Signature retrieval can fail with `ValueError` (metadata unavailable) or `TypeError` (unsupported object). Additional exceptions can arise from user-defined hooks or annotation evaluation; do not indiscriminately swallow them.

| Parameter kind (`inspect.Parameter`) | Syntax example | Binding behavior |
|---|---|---|
| `POSITIONAL_ONLY` | `record, /` | Supply by position. |
| `POSITIONAL_OR_KEYWORD` | `limit=10` | Position or named argument. |
| `VAR_POSITIONAL` | `*tags` | Collect remaining positional arguments in a tuple. |
| `KEYWORD_ONLY` | `strict=True` after `*` or `*args` | Supply by name if provided. |
| `VAR_KEYWORD` | `**options` | Collect remaining keyword arguments in a dictionary. |

Each `Parameter` exposes `name`, `kind`, `default`, and `annotation`. The sentinel `Parameter.empty` distinguishes absent metadata from a real default such as `None`; `Signature.empty` indicates no return annotation. Use identity comparisons against these sentinels. Annotations describe intent; no automatic validation of argument or return types occurs in normal function invocation merely because annotations exist.

**Demo E — `demo_e.py`:**

```python
import inspect

def transform(record: dict, /, limit: int = 10, *tags,
              strict: bool = True, **options) -> dict:
    return record

sig = inspect.signature(transform, eval_str=False)
print(sig)
for p in sig.parameters.values():
    print(p.name, p.kind.name, p.default is not inspect.Parameter.empty)
print(sig.return_annotation is dict)
```

Expected on the teaching runtime:

```text
(record: dict, /, limit: int = 10, *tags, strict: bool = True, **options) -> dict
record POSITIONAL_ONLY False
limit POSITIONAL_OR_KEYWORD True
tags VAR_POSITIONAL False
strict KEYWORD_ONLY True
options VAR_KEYWORD False
True
```

`*tags` and `**options` have no explicit default in parameter metadata, but callers may supply zero additional arguments. A parameter is required only if it has no default and is not variadic. The slash and asterisk are interface separators, not parameter names.

### 7.2 Bind without executing the function

`sig.bind(*args, **kwargs)` returns a `BoundArguments` object or raises `TypeError` when the supplied shape cannot bind. `bind_partial` allows missing required parameters but still enforces other shape rules; it is not a substitute for full validation. `.arguments` maps bound parameter names to supplied values; `.apply_defaults()` adds defaults and empty variadic containers. `.args` and `.kwargs` expose a reconstructed positional and keyword call representation. Binding does not invoke the target body. Signature acquisition itself may execute hooks.

**Demo F — `demo_f.py`:**

```python
import inspect

calls = []

def preprocess(record: dict, /, *, strict: bool = True) -> dict:
    calls.append("executed")
    return record

sig = inspect.signature(preprocess)
bound = sig.bind({"row": 1})
print(tuple(bound.arguments))
bound.apply_defaults()
print(bound.arguments["strict"])
print(sig.bind("not a dict").arguments["record"])
for args, kwargs in [((), {}), ((), {"record": {}}), (({}, False), {})]:
    try:
        sig.bind(*args, **kwargs)
    except TypeError:
        print("shape rejected")
print(tuple(sig.bind_partial().arguments))
print(calls)
assert calls == []
```

Expected:

```text
('record',)
True
not a dict
shape rejected
shape rejected
shape rejected
()
[]
```

Trace: signature acquisition identifies `record` as positional-only and `strict` as keyword-only; binding associates provided values with parameters; defaults are populated only when requested; the function body never runs in this example. The string passes shape binding even though it violates the annotation. Actual validation and behavior tests remain separate.

### 7.3 Decorators and the advertised interface

A wrapper can replace a function's visible interface with `(*args, **kwargs)`. `functools.wraps` preserves selected metadata and creates a `__wrapped__` reference; `inspect.signature` ordinarily follows this chain. `inspect.unwrap` follows wrapper links to the underlying object and raises `ValueError` on a detected wrapper cycle. Do not blindly invoke an unwrapped implementation: doing so may bypass intended application controls. `follow_wrapped=False` shows the wrapper's own signature in ordinary cases; a custom `__signature__` may still affect the result under CPython. Exact interpretation of custom `__signature__` is implementation-dependent.

**Demo G — `demo_g.py`:**

```python
import inspect
from functools import wraps

def raw(record, *, strict=True):
    return strict

@wraps(raw)
def wrapped(*args, **kwargs):
    return raw(*args)  # deliberately defective: keyword arguments discarded

def plain(*args, **kwargs):
    return raw(*args, **kwargs)

print(inspect.signature(wrapped))
print(inspect.signature(wrapped, follow_wrapped=False))
print(inspect.signature(plain))
print(inspect.unwrap(wrapped) is raw)
assert inspect.signature(wrapped).bind({}, strict=False)

# Demonstrate the mismatch without weakening the expected contract.
print(raw({}, strict=False), wrapped({}, strict=False))
assert raw({}, strict=False) is False
assert wrapped({}, strict=False) is True  # observed defect, not desired behavior
print("advertised signature did not prove argument forwarding")
```

Expected:

```text
(record, *, strict=True)
(*args, **kwargs)
(*args, **kwargs)
True
False True
advertised signature did not prove argument forwarding
```

The wrapper drops keywords, so its target receives the default `True` instead of `False`. Its advertised signature accepts the intended shape, but the observed return differs. A regression test for the desired contract would assert `wrapped({}, strict=False) is False` and fail until the wrapper is repaired. Advanced wrapper design is reserved for 26.03. This example is a deliberately broken implementation for review, not a decorator recommendation.

### 7.4 Annotation safety and compatibility

On 3.13 a stringized annotation can be kept as a string with `eval_str=False`. Evaluation of annotations can execute Python code and raise exceptions. Do not resolve arbitrary annotations simply to generate a report. Starting in Python 3.14 annotation evaluation semantics changed and `inspect.signature` accepts `annotation_format` (from `annotationlib`). `eval_str=False` alone is not a guarantee that deferred annotation expressions cannot run. Even requesting string form is not a sandbox against hostile objects. Treat the callable and annotation provider as trusted code; prefer explicit schema metadata at an external trust boundary. Use the actual version's documentation and tests before adopting these APIs.

## 8. Member inspection: ordinary versus static access

| API | Returns | Trade-off |
|---|---|---|
| `inspect.getmembers(obj, predicate=None)` | Name/value pairs ordered by name | Ordinary attribute reads may run getters and custom lookup; exceptions other than lookup-related `AttributeError` may propagate. |
| `inspect.getmembers_static(obj, predicate=None)` | Name/raw-member pairs ordered by name | Avoids normal dynamic member resolution, but enumerates names using `dir()`; custom discovery and predicates may run. |
| `inspect.getattr_static(obj, name[, default])` | Raw attribute or supplied default | Does not invoke ordinary descriptor or dynamic lookup; may return a descriptor, omit a virtual attribute or miss members when `__dict__` is shadowed. Missing name without default raises `AttributeError`. |

`predicate` is a callable that receives each retrieved member and returns a truth value; it is not a pre-lookup filter. Even filtering for methods does not prevent properties being fetched by ordinary `getmembers`. No API in the table guarantees safe inspection of arbitrary hostile objects. Prefer targeted static lookup of a known attribute on trusted objects when its value is not needed.

**Demo H — `demo_h.py`:**

```python
import inspect

class Device:
    def __init__(self):
        self.reads = 0

    @property
    def status(self):
        self.reads += 1
        return "ready"

    def run(self):
        return "done"

d = Device()
raw = inspect.getattr_static(d, "status")
print(isinstance(raw, property), d.reads)
static = dict(inspect.getmembers_static(d))
print(isinstance(static["status"], property), d.reads)
normal = dict(inspect.getmembers(d))
print(normal["status"], d.reads)
methods = inspect.getmembers(d, inspect.ismethod)
print(any(name == "run" for name, _ in methods), d.reads)
marker = object()
assert inspect.getattr_static(d, "missing", marker) is marker
```

Expected:

```text
True 0
True 0
ready 1
True 2
```

The ordinary lookup invoked the property even when a predicate subsequently excluded it. The static lookup returns a `property` object, not the value `"ready"`. `getmembers_static` still needs an enumeration of names. A targeted lookup generally avoids that broad scan.

**Demo I — `demo_i.py`:**

```python
import inspect

class Discovery:
    def __init__(self):
        self.discoveries = 0

    def __dir__(self):
        self.discoveries += 1
        return ["discoveries", "broken", "virtual"]

    @property
    def broken(self):
        raise AttributeError("internal getter failure")

    def __getattr__(self, name):
        if name == "virtual":
            return 99
        raise AttributeError(name)

obj = Discovery()
static = dict(inspect.getmembers_static(obj))
print(obj.discoveries, "broken" in static, "virtual" in static)
normal = dict(inspect.getmembers(obj))
print(obj.discoveries, "broken" in normal, "virtual" in normal)
```

Expected on CPython 3.13: `1 True False`, then `2 False True`. Normal retrieval omits the failing property in this specimen, while static retrieval sees its descriptor. An `AttributeError` raised inside a property is not proof that the attribute was never declared. Lesson 26.02 examines this further.

## 9. Source-code inspection and diagnostic metadata

Use source retrieval when a trusted Python implementation needs review. `inspect.getsource(obj)` returns source text if available; `getsourcelines(obj)` returns a list of source lines and the starting line number; `getfile(obj)` may identify the defining file and `getsourcefile(obj)` may identify a Python source file or return `None`. `getmodule(obj)` attempts to determine the defining module and may return `None`. `getdoc(obj)` retrieves a cleaned docstring or `None`, with inheritance behavior for applicable objects. These are tools for investigation, not a guarantee of provenance.

Native/built-in functions may not have Python source. Interactive definitions, generated code, stripped distributions and missing files can also prevent retrieval. Expect `OSError` for unavailable source and `TypeError` for unsupported objects. Source on disk might not match code already loaded in a long-running process. Do not print source paths, source bodies or exception text into public logs; they can expose proprietary code and environment details.

**Demo J — `demo_j.py` (save to an actual file, not a REPL):**

```python
import inspect

def square(value):
    """Return a squared value."""
    return value * value

text = inspect.getsource(square)
lines, start = inspect.getsourcelines(square)
print("def square" in text, start > 0)
print("".join(lines) == text)
print(inspect.getdoc(square))
print(inspect.getmodule(square).__name__)
try:
    inspect.getsource(len)
except (OSError, TypeError) as exc:
    print(type(exc).__name__)
try:
    inspect.signature(dict)
except (ValueError, TypeError):
    print("dict signature unavailable")
else:
    print("dict signature available on this runtime")
```

Expected on the teaching runtime:

```text
True True
True
Return a squared value.
__main__
TypeError
dict signature unavailable
```

Do not treat `dict` as guaranteed uninspectable across runtimes. In a diagnostic tool, record a missing signature honestly and require an explicit contract or a verified adapter rather than inventing one. A signature failure and a source failure are independent: `len` has a signature on the teaching runtime despite lacking Python source.

## 10. Runtime state of generators and coroutines

A generator function and its returned generator object are different. State inspection is useful for controlled lazy pipelines and asynchronous debugging. It does not advance the generator or coroutine. A state is a snapshot; concurrent execution may change it before your next operation.

| State | Generator | Coroutine |
|---|---|---|
| Not started | `GEN_CREATED` | `CORO_CREATED` |
| Executing | `GEN_RUNNING` | `CORO_RUNNING` |
| Suspended | `GEN_SUSPENDED` | `CORO_SUSPENDED` |
| Finished/closed | `GEN_CLOSED` | `CORO_CLOSED` |

**Demo K — `demo_k.py`:**

```python
import asyncio
import inspect

def rows():
    yield 10

async def fetch():
    return 20

print(inspect.isgeneratorfunction(rows), inspect.iscoroutinefunction(fetch))
g = rows()
try:
    print(inspect.isgenerator(g), inspect.getgeneratorstate(g))
    print(next(g), inspect.getgeneratorstate(g))
finally:
    g.close()
print(inspect.getgeneratorstate(g))

c = fetch()
try:
    print(inspect.iscoroutine(c), inspect.getcoroutinestate(c))
    print(asyncio.run(c))
finally:
    c.close()
print(inspect.getcoroutinestate(c))
```

Expected:

```text
True True
True GEN_CREATED
10 GEN_SUSPENDED
GEN_CLOSED
True CORO_CREATED
20
CORO_CLOSED
```

`getgeneratorstate` and `getcoroutinestate` observe state; `next`, `close`, `await` and `asyncio.run` change execution state. `inspect.getasyncgenstate` is available from 3.12 for asynchronous generators. Generator/coroutine local-variable inspection also exists (`getgeneratorlocals`, `getcoroutinelocals`) on implementations exposing the required frames. Avoid collecting locals in diagnostics: they may contain sensitive data and keep object references alive. The returned mappings and precise frame behavior are version/implementation dependent; detailed frames and stack investigation belong to Module 27.

## 11. Engineering decision framework and cost

```text
Need to inspect an interface?
  |
  +-- Known stable interface? --> use direct API / explicit schema
  |
  +-- Trusted callable, argument shape needed? --> signature + bind
  |
  +-- Known member, value unnecessary? --> getattr_static
  |
  +-- Broad exploration in controlled development? --> dir / member tools
  |
  +-- Need actual behavior? --> isolated contract test with synthetic input
  |
  +-- Untrusted object or unknown code provenance? --> do not introspect
      in the trusted process; use declared metadata and separate trust controls
```

Examples of applied engineering:

| Domain | Appropriate use | What still needs verification |
|---|---|---|
| Backend / software engineering | Inspect a trusted callback during initialization; compare bound vs unbound signatures. | Integration tests, authorization, exception behavior. |
| Data engineering | Developer report of known transformations and expected argument names. | Data schema, null handling, idempotency. |
| ML / MLOps | Check a trusted preprocessing function can bind an input record and keyword options. | Feature validation, model behavior, dependency versions. |
| GenAI / AI agents | Compare approved tool callables against a separately maintained tool schema. | Authentication, authorization, input and output validation, injection resistance. |
| DevOps / distributed / AI infrastructure | Local debugging of trusted package interfaces, generators or callbacks. | Deployment-specific runtime behavior, telemetry and security boundaries. |

**Do not** let an LLM choose arbitrary attribute names, import paths or callables for execution; use a reviewed explicit registry and validate structured requests. A callable signature is not an agent tool authorization policy. Do not auto-register all functions returned by member scanning.

### 11.1 Cost model

Let `n` be the number of candidate names collected for an ordinary object and `p` the number of declared parameters of a simple Python function. A materialized `dir`/member list requires storage proportional to the names or pairs. Sorting `n` arbitrary names has an O(n log n) comparison bound under the usual comparison-sort model, with actual work dependent on data and string lengths. Member enumeration adds the sum of attribute retrieval costs and optional predicate costs. A getter may perform I/O or arbitrary computation, so no universal finite upper bound follows from `n` alone. For an ordinary simple signature, metadata and binding generally scale with parameters and supplied arguments; wrapper depth, native metadata and custom hooks add costs. These are reasoning models, not public API complexity guarantees.

Prefer known-name access when possible. Cache inspected metadata only for stable trusted callables with an explicit invalidation policy; changing wrappers, defaults or registration can make a cached result stale. Strong-reference caches may retain objects. Inspect once during initialization rather than repeatedly inside a high-throughput inference loop, but measure first. Never optimize away input validation or behavioral testing.

**Optional guided measurement — `demo_l.py`:** compare name discovery, broad static enumeration and targeted static lookup on the same synthetic class. Use a fixed count and measure multiple runs. Do not compare operations as interchangeable (they return different information).

```python
import inspect
import statistics
import timeit

class Sample:
    value = 1

obj = Sample()
operations = {
    "names": lambda: dir(obj),
    "all_static": lambda: inspect.getmembers_static(obj),
    "one_static": lambda: inspect.getattr_static(obj, "value"),
}
for name, operation in operations.items():
    times = timeit.repeat(operation, number=1000, repeat=5)
    print(name, round(statistics.median(times) * 1e6 / 1000, 2), "us/op")
```

Record medians and environment. The calculation is seconds per 1,000 operations × 1,000,000 / 1,000 = microseconds per operation. Do not assert exact timings or claim a universal speedup. Stop an unexpected long run; no large workload is needed. The benchmark is local, synthetic and uses no third-party packages.

## 12. Guided engineering exercise — signature shape probe

**Difficulty:** Intermediate. **Purpose:** separate metadata acquisition, binding and execution. **Prerequisites:** Sections 4–8 and Module 09 tests. **Environment:** Section 3; standard library. **Input:** explicitly selected trusted callable and a local tuple/dict of synthetic sample arguments (`args` is a tuple, `kwargs` is a dictionary with string keys). **Output:** one of four status strings; never return or print argument values. **Constraints:** no callback invocation, automatic module discovery or untrusted inputs. Unexpected inspection errors outside the documented `ValueError`/`TypeError` categories must remain visible rather than being mislabeled as binding failures. These two exception types can also originate from broken hooks; the unavailable status does not diagnose the root cause.

Decompose into: select callable → acquire signature → handle unavailable metadata → attempt binding → return status. The target is not called. The caller supplies the trust decision before inspection. `shape_accepted` is not `validated`.

**Demo M — `shape_probe.py`:**

```python
import inspect

def probe_shape(fn, args, kwargs):
    if not callable(fn):
        return "not_callable"
    try:
        sig = inspect.signature(fn, eval_str=False)
    except (ValueError, TypeError):
        return "signature_unavailable"
    try:
        sig.bind(*args, **kwargs)
    except TypeError:
        return "shape_rejected"
    return "shape_accepted"
```

Save the following separately as `test_shape_probe.py` in the same scratch directory. Run `python -m unittest -v test_shape_probe` there. This is a guided fixture, not a solution to the independent report in Section 13.

**Demo N — `test_shape_probe.py`:**

```python
import unittest
from shape_probe import probe_shape

class ShapeTests(unittest.TestCase):
    def setUp(self):
        self.calls = 0

        def handler(record, /, *, strict=True):
            self.calls += 1
            return record

        self.handler = handler

    def test_valid_shape(self):
        self.assertEqual(probe_shape(self.handler, ({},), {}), "shape_accepted")

    def test_required_argument(self):
        self.assertEqual(probe_shape(self.handler, (), {}), "shape_rejected")

    def test_positional_only(self):
        self.assertEqual(probe_shape(self.handler, (), {"record": {}}), "shape_rejected")

    def test_keyword_only(self):
        self.assertEqual(probe_shape(self.handler, ({}, False), {}), "shape_rejected")

    def test_unknown_keyword(self):
        self.assertEqual(probe_shape(self.handler, ({},), {"other": 1}), "shape_rejected")

    def test_annotation_not_validation(self):
        def numeric(value: int):
            raise AssertionError("must not invoke target")
        self.assertEqual(probe_shape(numeric, ("text",), {}), "shape_accepted")

    def test_not_callable(self):
        self.assertEqual(probe_shape(123, (), {}), "not_callable")

    def test_unavailable_signature(self):
        class UnsupportedMetadata:
            @property
            def __signature__(self):
                raise ValueError("synthetic unavailable metadata")

            def __call__(self):
                raise AssertionError("must not invoke target")

        self.assertEqual(probe_shape(UnsupportedMetadata(), (), {}), "signature_unavailable")

    def test_unexpected_inspection_failure(self):
        class BrokenMetadata:
            @property
            def __signature__(self):
                raise RuntimeError("synthetic bug")

            def __call__(self):
                raise AssertionError("must not invoke target")

        with self.assertRaises(RuntimeError):
            probe_shape(BrokenMetadata(), (), {})

    def tearDown(self):
        self.assertEqual(self.calls, 0)

if __name__ == "__main__":
    unittest.main()
```

The two metadata fixtures deliberately use CPython's `__signature__` lookup to exercise failure handling. They are trusted synthetic code, not a portable promise about custom signature hooks. Expected: nine tests pass on the teaching runtime. The unavailable-metadata fixture proves the error branch without relying on a particular built-in lacking metadata. The counter proves the ordinary target was not executed. An annotation mismatch is accepted deliberately because this is a shape probe. This fixture does not enforce the full production contract.

**Acceptance and evidence:** record the test command, actual outcome and interpreter. Explain which step may execute inspection hooks and which avoids executing the target body. Add an independent test for multiple positional arguments or a variadic signature. Change a required parameter and predict which case fails. If a test fails, inspect the signature, isolate the binding step, compare the original contract, then fix the cause rather than removing a test. Clean up the temporary scripts after saving non-sensitive evidence.

## 13. Independent exercises — no AI-generated solutions before an attempt

All exercises use Section 3's local environment, trusted fixed code, a separate scratch directory and the standard library. Use `unittest` for verification; save only synthetic metadata and results. Stop if a property unexpectedly executes, the runtime differs from your declared baseline, or a script hangs (interrupt it and investigate). Keep each input small (at most 20 entries, names at most 64 characters, at most 20 parameters per fixture). These are exercise limits, not security protections against hostile code.

### Exercise 1 — Compare object views (foundation)

**Goal:** distinguish type, instance state and inherited names. Create a base class, subclass, ordinary instance, slotted instance without an instance dictionary and a function. For each, inspect category/type, selected name presence in `dir`, and namespace availability; do not dump values.

**Contract:** write `describe_fixture(label, obj)` returning a dictionary with a supplied label, kind, selected names present, and `has_namespace` status. Use only known local fixtures. Distinguish missing namespace (`TypeError`) from unexpected failure; no arbitrary input-selected attribute access.

**Cases:** inherited name in `dir` but not subclass's own namespace; empty ordinary instance dictionary; slotted instance; function with no custom attributes; two references to same object and two distinct equal lists (verify separately). **Hints:** compare selected memberships first; use `vars` only on controlled objects; use `inspect` predicates for classification. **Acceptance:** at least five cases with expected outcomes specified before running; no instance values in report; explain why slotted fields can appear in `dir` but not `vars`. **Evidence:** code, test results and a short explanation.

### Exercise 2 — Signature contract investigator (intermediate)

**Goal:** identify required/default/variadic parameters and distinguish annotations from actual checks. Create three fixed functions with positional-only, keyword-only, and variadic arguments; include a default of `None` and a function with no return annotation.

**Contract:** `parameter_report(fn)` returns a list of dictionaries containing only name, kind, has-default and has-annotation booleans, plus separate return-annotation-presence status (choose a documented enclosing record). For unavailable metadata, return an explicit unavailable status. Add a separate binding check accepting synthetic arguments. Do not print defaults or annotation objects. Do not call the target.

**Cases:** required argument absent, duplicate argument, positional-only supplied by name without `**kwargs`, keyword-only supplied positionally, valid variadic call, missing annotation, `None` default, and shape-compatible wrong value type. **Hints:** compare against the `empty` sentinels; use `bind` rather than manually counting arguments; variadic parameters are optional even without explicit defaults. **Acceptance:** at least eight meaningful cases; demonstrate counter unchanged; independently explain `bind_partial` limitation. **Evidence:** structured output and test log.

### Exercise 3 — Investigate inspection side effects (intermediate/advanced)

**Goal:** reproduce and diagnose a getter side effect. Build a local class with a counter-incrementing property, a property raising `RuntimeError` and a custom `__dir__` in separate fixtures. Compare targeted static lookup with ordinary enumeration and static enumeration.

**Contract:** document whether the getter and discovery hooks ran, what the returned object represents and what exception occurred. Catch the expected `RuntimeError` only in the controlled demonstration; do not suppress all failures. Do not manually resolve raw descriptors. **Cases:** known property, absent member with sentinel, dynamically provided member, custom `__dir__`, predicate-based enumeration with a getter. **Hints:** use fresh objects for each experiment; observe counters before/after; differentiate returned descriptors and values. **Acceptance:** prove targeted static lookup leaves the property counter unchanged for the fixture; prove broad ordinary scanning can run a getter even with filtering; show static enumeration may run discovery code; at least five observations with tests. **Evidence:** before/after table and regression checks.

### Exercise 4 — Source and decorator diagnosis (advanced)

**Goal:** debug metadata that does not match behavior. Define a function whose return depends on a keyword-only flag. Write a deliberately defective wrapper that drops the flag, then repair it after a failing regression test. Compare `signature` with and without wrapper following. Inspect the source of the fixed local function, and try a trusted built-in.

**Contract:** the repaired wrapper must preserve return and exception behavior for your fixture, not just the name and signature. Source retrieval failure must be explicitly represented. **Cases:** default flag, non-default flag, target exception, wrapped/unwrapped signatures and unavailable source. **Hints:** derive expected behavior from the original function; do not test only `__name__`; use `wraps` and verify argument forwarding; handle `OSError`/`TypeError` in source inspection. **Acceptance:** show at least one actual regression failure before repair, then passing tests without changing expectations. **Evidence:** before/after test logs and a minimal diff. Full decorator patterns follow in 26.03.

### Exercise 5 — Developer-only plugin interface report (integrated independent mini-lab)

**Scenario:** an internal ML preprocessing team maintains several trusted Python handlers. A developer wants a deterministic report of known handler names and argument interfaces to support review before explicit registration. This is a report generator, not a plugin loader, executor or security scanner.

**Architecture:**

```text
explicit trusted fixture list
      -> validate local report metadata/size
      -> inspect selected callable signatures
      -> extract structural metadata only
      -> deterministic report rows
      -> tests of shape and no target execution
```

**Interface:** implement `build_report(entries)` where `entries` is a local list of `(label, callable)` pairs. Return a list of records ordered by label, with `label`, `status`, `parameters` and `has_return_annotation` keys. Status must distinguish `available`, `signature_unavailable`, `not_callable`. For non-available status, use an empty parameter list and `None` for return-annotation presence. Available parameters contain `name`, `kind`, `has_default`, `has_annotation`. A structural rendering of the signature is acceptable using names, kinds and boolean indicators only; do not use raw `str(signature)` in this report because it can expose defaults and invoke representations. Reject duplicate labels, malformed entries, empty names or names outside the documented local policy (ASCII letters, digits and underscores, starting with an ASCII letter, 1–64 characters), and more than 20 entries with `ValueError`. Reject more than 20 declared parameters for an available signature. Choose and document whether unexpected metadata failures abort the report (recommended) or produce a separate explicit error category; never silently call the handler to infer its interface.

**Fixtures:** at least a positional-only handler, keyword-only handler, decorated trusted function, non-callable sentinel, unavailable-metadata synthetic callable, and a callable instance. Include a synthetic default marker like `"DEMO_PRIVATE_VALUE"`; ensure no occurrence appears in serialized report output. Use a target invocation counter and a default object with a representation method that raises an exception to ensure reporting does not stringify defaults. No third-party plugins, arbitrary imports, production secrets, network or execution of user-provided code.

**Implementation guidance (not a solution):**

1. Define the report contract and expected fixtures before coding.
2. Validate all labels and entry structure before inspection; choose deterministic ordering.
3. Classify trusted callables and handle documented metadata failures in a narrow exception scope.
4. Use parameter and signature sentinel checks; report only structural fields.
5. Write independent tests, then run the report twice and compare results.
6. Record limitations: wrappers may misrepresent behavior, annotation values may trigger code during acquisition, untrusted inspection is outside the threat model.

**Acceptance matrix:**

| Case | Required result |
|---|---|
| Empty entries | Empty list |
| Two valid labels out of order | Sorted report |
| Positional-only and keyword-only | Correct kinds |
| Explicit `None` default | `has_default=True` |
| Unannotated return | `has_return_annotation=False` |
| Non-callable | Explicit status, no metadata |
| Unavailable signature | Explicit status, no fabricated signature |
| Malformed entry / duplicate / invalid label / >20 entries | Reject with `ValueError` |
| >20 parameters | Reject with `ValueError` |
| Synthetic default marker and raising `repr` | No value disclosed or representation invoked by report formatting |
| Target counters | Unchanged |
| Unexpected metadata bug | Visible according to documented policy |

**Evidence:** save implementation and tests in the scratch area, `python -m unittest discover -v` output, sanitized report and a short design note explaining why an explicit list was chosen over discovery by `getmembers`. Explain how this report could be used by the later [registry and declarative API lab](../Projects/01-explicit-registry-and-declarative-api-lab.md) without replacing its own registration and validation rules. This exercise intentionally does not implement a registry or dynamic execution engine.

## 14. Systematic debugging and common misconceptions

| Symptom / misconception | Investigation and correction |
|---|---|
| `dir(obj)` does not list an accessible field | Inspect documented interface; check custom discovery and dynamic lookup; do not assume absence. |
| `vars(obj)` fails | Check whether an ordinary instance dictionary exists; slots and built-ins may lack one. |
| `vars(cls)` cannot be written | Class mapping proxy is read-only; observation does not require mutation. |
| `type` and `isinstance` disagree | Check exact type, inheritance, ABC/protocol behavior and custom hooks. |
| Signature unavailable | Isolate metadata acquisition; distinguish `TypeError` and `ValueError`; choose explicit contract or vetted adapter. |
| Signature shows original interface, call fails | Inspect wrapper and run behavioral tests; metadata can be misleading. |
| `bind` accepts wrong type | Binding checks call shape; add explicit runtime validation where necessary. |
| Property executed during member listing | Ordinary retrieval resolves descriptors before filtering; choose targeted static lookup if value unnecessary. |
| Static inspection returns descriptor | Expected raw metadata; do not invoke arbitrary `__get__`. |
| `getmembers_static` ran code | Custom name discovery or predicate may run; avoid broad scanning of untrusted objects. |
| Source unavailable | Check object category, source installation and definition context; record unavailable rather than inventing source. |
| Coroutine warning / suspended object left alive | Close or await owned coroutine; close generator in `finally`; avoid retaining frame/local references. |
| Metadata includes secrets | Remove value/representation output, rotate actual exposed credentials via approved processes, and review access and retention. |

## 15. Version and portability awareness

| Feature | Documented availability / distinction |
|---|---|
| `inspect.signature` | Added 3.3; `follow_wrapped` 3.5; annotation-resolution parameters 3.10. |
| `inspect.getattr_static` | Added 3.2. |
| `inspect.getmembers_static` | Added 3.11; do not call on older versions without a verified alternative. |
| Generator / coroutine state inspection | Generator state API 3.2; coroutine state API 3.5. |
| Async-generator state inspection | Added 3.12. |
| `vars()` / optimized local scope | Local snapshot semantics updated in 3.13. |
| `inspect.signature(annotation_format=...)` | Added in 3.14; use version-appropriate annotation handling. |
| Native callable metadata and custom `__signature__` | Implementation-dependent; do not assume every native callable exposes a signature. |
| `id` as address | CPython implementation detail, not portable language requirement. |

This lesson's primary baseline is CPython 3.13. Do not infer Windows, macOS, 3.14+, alternative interpreters or free-threaded build support from one passing Linux run. No interpreter-specific optimization or experimental build is required. Record actual environment evidence rather than unsupported claims. If the interpreter exposes a capability, that alone does not establish identical semantics.

## 16. Independent knowledge assessment

Answer without running code first; then verify with a minimal trusted experiment. No answer key is supplied for the independent assessment.

1. Explain why object introspection differs from dynamic modification, even though introspection may change state.
2. Predict `type(True) is int` and `isinstance(True, int)`. Explain the contract implication.
3. Why can a field exist in `dir(instance)` and not in `vars(instance)`? Give two distinct cases.
4. Explain why `dir` cannot certify the completeness of a plugin interface.
5. What distinguishes a class-level function from a bound method? Explain the different signatures.
6. Write down all five parameter kinds and give one valid and one invalid call shape.
7. Why is `Parameter.empty` different from a default of `None`?
8. Can `bind` validate annotations, guarantee correct output, or authorize execution? Explain each.
9. Predict what `getmembers(obj, inspect.ismethod)` does when a property raises `RuntimeError`.
10. Why is targeted static lookup useful, and why is `getmembers_static` not a sandbox?
11. How can `wraps` preserve a signature while the wrapper remains incorrect?
12. When might source retrieval fail despite a successful signature query?
13. How do generator/coroutine functions differ from their returned objects? How do you clean them up?
14. Explain the different costs of targeted lookup versus full enumeration. Why can't a universal cost be inferred from the member count alone?
15. Design an AI tool-registration boundary in which signature inspection is useful but cannot authorize a tool or validate its input values.

## 17. AI-assisted coding verification and mastery gate

First complete Exercises 1–5 and the knowledge assessment without AI. Afterwards, compare any AI-generated alternative to your written contract. Review every change; reject unnecessary reflection, broad exception suppression, automated plugin execution, sensitive data dumps, invented signatures and tests that merely mirror the implementation. Preserve original tests and independently write a holdout test for a property side effect and a misleading decorator. Demonstrate a manual modification (for example, add a new keyword-only parameter) without AI and explain the resulting test changes. Never alter requirements just to turn a failing result green.

### Required completion evidence

| Evidence | Pass condition |
|---|---|
| Entry diagnostic | Prerequisite concepts explained with independent examples or remediated. |
| Guided demonstrations | Predictions and actual output for A–K; optional L recorded if performed; M/N test log with all nine tests passing. |
| Independent implementation | Exercises 1–5 meet their acceptance criteria; no unexplained failure or missing required test. |
| Knowledge assessment | Answer all questions; correct mistakes and reattempt independently. |
| Security review | No arbitrary execution or unsafe introspection claims, no sensitive values in reports, no unauthorized access. |
| Engineering defense | Explain signature vs behavior, static vs dynamic lookup and explicit vs discovery-based design without AI. |
| Reproducibility | Interpreter/OS/architecture/build, commands, actual output, tests, and limitations recorded. |

Keep the following evidence record in your learning notes (scratch area or existing stage tracker as appropriate):

```text
Lesson: 26.01
Date:
Interpreter / exact version / OS / architecture / build:
Command and fixture:
Prediction:
Actual output or exception:
Tests (passed / failed / blocked):
Observed side effects:
Documented vs observed claims:
Independent change and defense:
Open gaps and remediation:
Learner status: pending / blocked / demonstrated
```

A passing demonstration is not proof of learner mastery. Do not advance until you can independently explain and reproduce the core behavior, correct failures and defend your design. Optional benchmarking is not a mandatory blocker; unresolved essential correctness or security issues are.

## 18. Handoff

You now have the conceptual foundation for inspecting trusted Python interfaces. The next lesson, [02 — `getattr`, `setattr` and dynamic attribute access](02-getattr-setattr-and-dynamic-attribute-access.md), extends this understanding from observation to controlled lookup and modification. Later lessons will use the signature and inspection concepts for advanced decorators and class/registry design. Keep explicit, maintainable interfaces as the default.
