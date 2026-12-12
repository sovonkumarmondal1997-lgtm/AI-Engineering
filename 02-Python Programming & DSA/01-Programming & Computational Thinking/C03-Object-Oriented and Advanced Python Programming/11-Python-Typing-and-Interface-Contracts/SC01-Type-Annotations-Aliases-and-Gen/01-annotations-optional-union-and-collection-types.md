# 11.01 — Type Annotations, Optional, Union and Collection Types

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `11-Python-Typing-and-Interface-Contracts/`  
**Subcategory:** `SC01-Type-Annotations-Aliases-and-Generics/`  
**Lesson:** `01-annotations-optional-union-and-collection-types.md`  
**Baseline:** Python 3.13 · standard library plus one optional-for-demonstration, required-for-mastery static checker  
**Level:** Foundational typing → practical interface design  
**Suggested study time:** 3–5 hours, excluding remediation (planning estimate).

## 1. Purpose and learning outcomes

A function is a boundary between the code that calls it and the code that performs the work. If a caller cannot tell what arguments are accepted, whether a result can be absent, or what a returned collection contains, integration becomes guesswork. Type annotations communicate these expectations in a form that humans and static analysis tools can understand.

This lesson turns your existing knowledge of functions, collections and classes into explicit type contracts. It is the first lesson in Module 11, not a complete course in static type theory. It prepares you for reusable type relationships, interface design and the module's typed validation contracts project.

After studying and independently completing the exercises, you should be able to:

- Explain dynamic typing, static analysis, type inference and gradual typing without confusing them with runtime enforcement.
- Annotate variables, function parameters, return values, instance attributes and common collections.
- Use `None`, `Optional[T]`, `Union` and the modern `|` notation; distinguish a nullable value from an omittable argument.
- Choose precise and readable nested collection types, and distinguish an absent collection from one containing absent elements.
- Handle a nullable value using a branch before performing an operation on it.
- Predict runtime behavior separately from checker behavior, execute positive and intentional negative fixtures, and test actual behavior independently.
- Explain annotation evaluation and safe introspection at a foundational level, including version differences.
- Design an annotated boundary with documented semantic constraints rather than using annotations as validation.

### 1.1 Curriculum position and boundaries

The following are prerequisite references, not assumptions that you have passed their gates.

| Upstream owner | Knowledge to recall |
|---|---|
| C01 M02 — Python Core Language and Data Types | Objects, `None`, identity, truthiness, lists, dictionaries, tuples, sets and mutation |
| C01 M03 — Control Flow and Iteration | Conditional branches and iteration |
| C01 M04 — Functions, Scope and Functional Programming | Parameters, defaults, return values, scope and function contracts |
| C02 M06 — Exceptions, Validation and Resource Management | Explicit errors and validating boundaries |
| C03 M10 — Object-Oriented Programming and Data Modelling | Instance attributes, methods, dataclasses and invariants |
| C04 M08 / C05 M09 (bridge prerequisites) | Isolated environments, basic type-checker setup and unit tests; review just in time if not yet studied |

The preceding Computer Fundamentals discipline supplies the distinction between source code, interpreter, process and memory. You do not need interpreter internals to understand this lesson. The later M11.02 owns aliases, `TypeVar` and generic relationships; M11.04 owns advanced typing forms and deeper annotation evaluation; M11.05 owns `TypedDict` and modern type parameters; M11.03 and M11.11 own formal narrowing, overloads and variance; M11.06–07 and M11.10 own protocol and callable contracts; M11.08–09 own checker diagnostics and runtime validation in depth. We use only a small preview of those ideas here. Do not add an abstraction merely to annotate a simple function.

### 1.2 Admission diagnostic (before reading further)

On paper, answer: (a) what is the difference between `0`, `None` and `''`? (b) what happens if a function reaches its end without `return`? (c) how does `dict.get` differ from indexing a missing key? (d) why is a default list argument potentially shared? (e) how do you reject an invalid quantity without using `assert`? Write a function that takes a list of strings and returns their count, and a unit test with a known expected result.

Check your answers by running a small experiment. If you cannot explain the result, revisit M02 for (a), (c), M04 for (b), (d), M06 for (e), and M09 for tests. Do not skip the repair step. Save your answers before consulting AI.

### 1.3 Learning workflow

For each example: predict the type and output, read the code, run it in isolation, explain what happened, change one input, then introduce a controlled defect in a disposable copy. Complete the guided lab before the independent tasks. Record expected and observed results separately. Finish with the mastery gate in Section 15; passing examples alone is not mastery.

## 2. The mental model: objects, names and contracts

### 2.1 Dynamic typing

In Python, objects have runtime types; names can be rebound to objects of different types. The interpreter uses the actual objects to decide what operations mean. It does not consult an ordinary type annotation to reject every incorrect assignment or call.

**D01 — dynamic runtime demonstration (run independently; intentionally rebinds a name):**

```python
value = 7
print(type(value).__name__, value)
value = "seven"
print(type(value).__name__, value)
```

Expected output:

```text
int 7
str seven
```

The integer object does not become a string. Instead, the name refers to a different object. A static checker may object to this reassignment depending on how it inferred the name; this demonstration is for runtime behavior, not a passing checker fixture.

```text
Before:  value ──► int object (7)
After:   value ──► str object ("seven")
```

Dynamic typing does not mean Python is untyped or that every combination of objects works. `7 + 'seven'` raises `TypeError`. Python still enforces the rules of operations at runtime.

### 2.2 Static checking, gradual typing and inference

| Term | Meaning |
|---|---|
| Runtime | The period when the interpreter executes actual program operations. |
| Annotation / type hint | A declaration of intended type information, attached to a variable, parameter or return position. |
| Static type | A type that an analysis tool assigns to a name or expression based on declarations and inference. |
| Static checker | A separate tool (for example, mypy or Pyright) that reasons about compatible types without normally executing the application. |
| Type inference | Deriving type information from expressions and usage without requiring an explicit annotation at every position. |
| Gradual typing | Adding static type checking to a dynamically typed language incrementally; checked and less-checked code can coexist. |
| Type contract | The stated input/output types at an interface; a full behavioral contract also includes constraints, side effects and error policy. |
| Nullable | A value may be `None` in addition to its other allowed type(s). |

Imagine an ingestion function used by three teams. Without a contract, one sends a string, another sends a list, and a third sends `None`. With a declared input type, incompatible calls can be flagged during development before the code is deployed. A static checker can analyze a call even if a particular runtime test never exercises it. However, it cannot prove that all values satisfy business rules.

```text
                       ┌── static checker ──► diagnostics
Python source + hints ─┤
                       └── interpreter ─────► actual behavior / exceptions
                                                   ▲
External input ── explicit validation ─────────────┘
```

These are separate activities. A checker is not part of the normal interpreter execution path. An editor may run it automatically, and a CI pipeline may make passing checks mandatory; that is a team policy, not ordinary Python call semantics. Some frameworks deliberately interpret annotations for validation or conversion. That is behavior provided by the framework, not by annotations alone.

Gradual adoption example: annotate public function boundaries first, then important internal data structures, and finally complex reusable interfaces when needed. Avoid using `Any` as a quick fix: it represents statically unknown information and reduces what the checker can verify. Full discussion belongs to M11.04 and M11.08.

## 3. Variable, parameter and return annotations

### 3.1 Variable annotations

**D02 — annotated data (passing candidate):**

```python
job_id: str = "job-001"
retry_count: int = 3
learning_rate: float = 0.01
is_enabled: bool = True
message: str = "ready"
print(job_id, retry_count, learning_rate, is_enabled, message)
```

Expected: `job-001 3 0.01 True ready`.

In `retry_count: int = 3`, `retry_count` is the name, `int` the annotation and `3` the assigned object. The colon does not allocate a fixed-width integer or constrain future assignments at runtime. `name: str` without `= ...` declares an annotation but does not bind a value; reading an unbound name can fail (`NameError` at module scope; possibly `UnboundLocalError` inside a function). Initialize before use.

Usually `count = 3` is enough for a straightforward local value because a checker can infer `int`. Write explicit types for public APIs, ambiguous empty containers and variables whose intended allowed type differs from their first assigned value. Do not annotate every intermediate expression mechanically.

### 3.2 Function signatures

**D03 — typed function and `None` return (runtime illustration; last line checker-negative):**

```python
def total_units(quantity: int, packs: int) -> int:
    return quantity * packs


def display_status(status: str) -> None:
    print(status)


result: int = total_units(4, 3)
print(result)
print(display_status("ready"))
```

Expected output:

```text
12
ready
None
```

`quantity: int` and `packs: int` describe each parameter. `-> int` declares the result. A return expression is evaluated normally by Python. `-> None` means a function should not return a meaningful value other than `None`, not that the function does nothing. Reaching the end of `display_status` returns `None` implicitly. A checker may diagnose using the result of a `-> None` function as a value; the last line above is a deliberate runtime illustration. For checker-positive code, call `display_status("ready")` as a statement.

For existing `*args` and `**kwargs` syntax, `def f(*values: int, **labels: str) -> None:` describes each positional item and each keyword value, not the outer tuple/dict objects. Callable relationships are deferred to M11.10.

### 3.3 Why ordinary annotations do not enforce types

**D04 — runtime-only counterexample; intentionally invalid static call:**

```python
def double(value: int) -> int:
    return value * 2

print(double(3))
print(double("3"))
```

Expected output: `6` on the first line and `33` on the second. A checker should flag the second call (`str` where `int` is expected); Python performs string repetition and returns a string. It does not convert `"3"` to `3` or verify the declared result. In other examples an invalid argument can instead cause an exception later. The absence of a runtime error does not establish correct typing.

| Operation | What the annotation does | What it does not do |
|---|---|---|
| `count: int = ...` | Communicates intended type | Convert or lock the object type |
| `def f(x: int)` | Describes accepted static arguments | Automatically reject `f('3')` |
| `-> int` | Describes expected static result | Convert or validate the result |
| `list[int]` | Describes intended element type | Scan or protect the list at runtime |

### 3.4 Basic scalar types and precision

| Annotation | Example of intended value | Additional domain rule might be |
|---|---|---|
| `int` | `42` | Nonnegative; reject `bool` if it is not a valid count |
| `float` | `0.75` | Finite, within a stated interval |
| `str` | `'sku-A'` | Nonempty, normalized, bounded length |
| `bool` | `True` | Explicitly a flag, not a count |
| `None` | `None` | No meaningful value |
| `bytes` | `b'abc'` | Correct format and size |

Typing compatibility is not identical to exact runtime class identity. `bool` is a subclass of `int`, and the typing specification also permits an integer argument for a `float` parameter; that allowance does not convert an integer object into a float. For a domain rule such as a count that must not be `True`, add explicit validation. Avoid `type(x) is ...` everywhere as a substitute for thoughtful contracts; exact type checks are useful only when deliberately required by the contract.

## 4. Union types: expressing alternatives

A union describes values belonging to at least one of the listed types. `int | str` means a value may be an integer or a string. It is not a tuple, does not require two values, and does not convert either one to the other.

**D05 — union input with a common result (passing candidate):**

```python
from typing import Union


def normalize_id(identifier: int | str) -> str:
    if isinstance(identifier, int):
        return str(identifier)
    return identifier.strip()


def legacy_label(identifier: Union[int, str]) -> str:
    return normalize_id(identifier)


print(normalize_id(42))
print(legacy_label(" job-42 "))
```

Expected output: `42` and `job-42` on separate lines. For this demonstration the contract permits integers (including their subclasses) and strings; it does not enforce a nonempty result or parse external input. `str(identifier)` is an explicit conversion, not an effect of the annotation.

Trace: when the first argument is an integer, the integer branch executes and returns a string. Otherwise, within the annotated input domain, it is a string, so `strip` is valid. A checker can use the `isinstance` condition to refine the static type in each branch. This is a small preview of *type narrowing* (M11.03), not a comprehensive runtime validator: a list sent by an untyped caller may still fail.

The older spelling `Union[int, str]` and modern spelling `int | str` describe the same static alternatives. Union members are not tried in order for parsing, and their order does not express preference. Prefer the modern spelling on the baseline. For multiple alternatives, use a union only if the same responsibility genuinely supports those inputs. A function that accepts six unrelated types and has six independent policies may need separate functions.

A union return, e.g. `int | str`, means the caller must be prepared to handle either. Avoid it if a stable return type can naturally satisfy the requirement. Do not use unions to silence unresolved diagnostics.

## 5. Optional values, defaults and missing data

### 5.1 What `Optional[T]` means

`Optional[str]` means `str | None` (also `Union[str, None]`). It says nothing about whether the argument may be omitted. Argument omission is controlled by function signature defaults, not the allowed type.

**D06 — four parameter contracts (passing candidate):**

```python
from typing import Optional


def required_text(text: str) -> str:
    return text.upper()


def required_nullable(text: Optional[str]) -> str:
    return "unknown" if text is None else text.upper()


def default_text(text: str = "default") -> str:
    return text.upper()


def label(sku: str | None = None) -> str:
    return "unknown" if sku is None else sku.upper()


print(required_text("a"))
print(required_nullable(None))
print(default_text())
print(label(), label("a"))
```

Expected output:

```text
A
unknown
DEFAULT
unknown A
```

| Parameter | Can omit? | Can pass `None` under static contract? |
|---|---|---|
| `text: str` | No | No |
| `text: str \| None` | No | Yes |
| `text: str = 'default'` | Yes | No |
| `text: str \| None = None` | Yes | Yes |

For example `required_nullable()` raises `TypeError` due to a missing argument even though the type is nullable. `default_text(None)` is a statically invalid call that would fail later on `.upper()` if executed. A default value must also fit the declared type: `def f(n: int = None)` is not an appropriate strict contract; use `int | None` if `None` really is allowed.

### 5.2 Distinguish `None` from falsy but valid data

**D07 — explicit absence (passing candidate):**

```python
def resolved_limit(limit: int | None = None) -> int:
    if limit is None:
        return 100
    return limit

print(resolved_limit())
print(resolved_limit(0))
print(resolved_limit(20))
```

Expected: `100`, `0`, `20` on separate lines. Here 0 means no items, not unspecified. `limit or 100` incorrectly replaces 0 with 100. Similarly `if not text` conflates `None` and the empty string. Use `is None` or `is not None` for precise absence checks.

Execution trace:

| Call | Bound `limit` | `limit is None` | Return |
|---|---:|---|---:|
| `resolved_limit()` | `None` | True | 100 |
| `resolved_limit(0)` | 0 | False | 0 |
| `resolved_limit(20)` | 20 | False | 20 |

If `None` is a valid stored value, using `dict.get(key)` alone cannot distinguish an absent key from a present key holding `None`. Use membership (`key in data`) when the distinction matters. A missing-key sentinel or structured payload contract is a later design topic.

### 5.3 Nullable return values

**D08 — caller handles absence (passing candidate):**

```python
def find_quantity(stock: dict[str, int], sku: str) -> int | None:
    return stock.get(sku)

stock: dict[str, int] = {"A": 0, "B": 5}
for sku in ["A", "C"]:
    quantity = find_quantity(stock, sku)
    if quantity is None:
        print("missing")
    else:
        print(quantity + 1)
```

Expected: `1`, then `missing`. The caller cannot safely add 1 until the `None` possibility has been excluded. `stock[sku]` would raise `KeyError` for a missing key; `stock.get(sku)` here returns `None`. Choose the missing-data policy according to the API contract, not merely to avoid an exception.

Use `None` for an expected absence that a caller can handle. Use an explicit exception for a violated required precondition. Do not silently replace invalid values with defaults. If the result must carry details about a failure, a later lesson can introduce a structured result instead of inventing an ambiguous sentinel.

## 6. Built-in collection annotations

A collection annotation describes the expected contents as well as the container. The notation `list[str]` uses a built-in generic type with one concrete element type. It does not teach generic function definitions yet.

| Type | Meaning | Example |
|---|---|---|
| `list[str]` | Mutable ordered list of strings | `['A', 'B']` |
| `dict[str, int]` | Mapping with string keys and integer values | `{'A': 2}` |
| `set[str]` | Set of string elements | `{'A', 'B'}` |
| `frozenset[str]` | Immutable set of strings | `frozenset({'A'})` |
| `tuple[str, int]` | Exactly two positions with specified types | `('A', 2)` |
| `tuple[int, ...]` | Zero or more integer elements | `(1, 2, 3)` or `()` |
| `tuple[()]` | Exactly the empty tuple | `()` |
| `list[int \| str]` | A list whose individual items may be integers or strings | `[1, 'A']` |

`tuple[int]` describes a one-element tuple, not any number of integers. `tuple[int, ...]` is the homogeneous variable-length form. Lists and dicts are mutable; their annotations do not make them immutable. Set elements and dict keys must actually be hashable (M02, M13). Annotations do not guarantee uniqueness beyond the runtime collection behavior or constrain collection size.

**D09 — typed collections (passing candidate):**

```python
from collections.abc import Mapping, Sequence


def sum_counts(values: Sequence[int]) -> int:
    return sum(values)


def count_for(stock: Mapping[str, int], sku: str) -> int:
    return stock.get(sku, 0)


names: list[str] = ["A", "B"]
counts: dict[str, int] = {"A": 2, "B": 3}
unique: set[str] = set(names)
pair: tuple[str, int] = ("A", 2)
measurements: tuple[int, ...] = (2, 3, 4)
empty: list[int] = []
empty.append(1)
print(sum_counts(measurements), sum_counts(empty))
print(count_for(counts, "A"), len(unique), pair)
```

Expected output:

```text
9 1
2 2 ('A', 2)
```

Use `list[int]` if a function actually needs list-specific mutable behavior, e.g. `append`. If it only needs a read-only sequence interface, `Sequence[int]` can accept lists and tuples. `Mapping[str, int]` exposes a mapping interface without requiring mutation. These annotations describe what the callee is expected to use; they do not guarantee that the underlying objects cannot be mutated by another alias. Broader iterable and collection contracts are revisited in M12 and M13, with variance in M11.11. A `Sequence[str]` may include `str` itself (characters are strings); if a bare string is semantically invalid, document and enforce the extra constraint. Do not use a broad type simply to avoid designing the boundary.

### 6.1 Empty containers and nested annotations

An empty list contains no evidence of an element type. `pending: list[str] = []` declares the intended future items. Likewise `totals: dict[str, int] = {}`. Bare `list`/`dict` omit important static information, and strict checker configurations may reject them. Annotate at construction when inference is ambiguous.

**D10 — nested records (passing candidate):**

```python
def total_by_model(batches: dict[str, list[int]]) -> dict[str, int]:
    totals: dict[str, int] = {}
    for model, token_counts in batches.items():
        totals[model] = sum(token_counts)
    return totals

samples: dict[str, list[int]] = {"model-A": [10, 20], "model-B": []}
print(total_by_model(samples))
```

Expected: `{'model-A': 30, 'model-B': 0}`.

Read from the outside inward:

```text
dict[str, list[int]]
 ├─ key: str                 "model-A"
 └─ value: list[int]          [10, 20]
      ├─ element: int         10
      └─ element: int         20
```

Trace: the first iteration sums two integers and inserts the total under `model-A`; the second sums an empty list to zero. The function creates a new dictionary and does not mutate the input. The annotation does not require nonnegative values; that is a separate domain constraint. A `dict[str, int | str]` cannot say which particular keys require which type. For a fixed JSON-shaped record, a later lesson introduces `TypedDict` (M11.05). Do not mistake a typed mapping for a schema.

### 6.2 Placement of a union changes the contract

| Type | Allows | Does not express |
|---|---|---|
| `list[int] \| None` | `None`, `[]`, `[1, 2]` | Nullable individual elements |
| `list[int \| None]` | `[]`, `[1, None]` | An absent list |
| `list[int] \| list[str]` | A list of integers or a list of strings | Arbitrarily mixed items |
| `list[int \| str]` | A list whose elements individually may be integers or strings | A guarantee of homogeneous contents |
| `dict[str, int \| None]` | Existing keys with integer or absent values | Guaranteed presence of any particular key |
| `dict[str, list[int \| None]]` | Named lists with nullable elements | Missing outer dict |

These distinctions are especially important with mutable containers. For example a function accepting `list[int | str]` may append a string, so a `list[int]` cannot generally be passed as that mutable list type. M11.11 owns the formal variance rules. Use a newly created collection or an appropriate read-only interface when needed, not a cast.

### 6.3 Runtime containers do not enforce their element types

**D11 — runtime-only negative fixture:**

```python
values: list[int] = [1, 2]
values.append("bad")
print(values)
print(isinstance(values, list))
try:
    print(isinstance(values, list[int]))
except TypeError:
    print("parameterized list is not an isinstance target")
```

Expected output:

```text
[1, 2, 'bad']
True
parameterized list is not an isinstance target
```

A checker should reject the `append` and may flag the invalid parameterized `isinstance` call. The actual list stores references to its elements. `list[int]` is a type expression, not a new list class whose instances enforce integer contents. `isinstance(value, list)` only checks the outer type; validating elements requires examining them. Python 3.10+ supports unions of valid runtime check targets such as `isinstance(value, int | str)`, but parameterized generic types are not generally valid `isinstance` targets. Do not rely on a union short-circuit hiding an invalid member. For nested external data, explicit validation belongs at the boundary.

## 7. Typing classes and instance methods

M10 established class responsibilities and state. Annotations now make those responsibilities clearer to callers and checkers.

**D12 — configuration class (passing candidate):**

```python
class JobConfig:
    def __init__(self, name: str, retries: int = 2) -> None:
        if retries < 0:
            raise ValueError("retries must be nonnegative")
        self.name: str = name
        self.retries: int = retries
        self.tags: list[str] = []

    def add_tag(self, tag: str) -> None:
        self.tags.append(tag)

    def description(self) -> str:
        return f"{self.name}:{self.retries}"

first = JobConfig("job-A")
second = JobConfig("job-B", 0)
first.add_tag("local")
print(first.description(), first.tags)
print(second.description(), second.tags)
```

Expected:

```text
job-A:2 ['local']
job-B:0 []
```

`self` is the instance and its type is normally inferred in an ordinary method. The initializer returns `None`. Each instance obtains its own list inside `__init__`. The negative retry check enforces one semantic constraint, not every external-data requirement: a caller bypassing typing can still pass inappropriate values; a strict boundary parser is needed if the constructor receives untrusted data. In particular `True` is not rejected by this example's nonnegative comparison. Its intended internal contract permits integer subclasses; do not advertise it as a fully validated configuration parser.

```text
first ──► JobConfig('job-A') ──► tags list ['local']
second ─► JobConfig('job-B') ──► tags list []
```

A dataclass field annotation similarly describes a field's type and supports generated methods; a dataclass does not automatically validate ordinary field types. The M10 modeling rules still apply. Do not confuse class attribute annotations with per-instance initialization; use a per-instance default factory in a dataclass where needed. Deeper static distinctions such as `ClassVar` belong to M11.04.

## 8. Annotation evaluation and runtime introspection

Annotations have both a static interpretation and a runtime representation. The checker analyzes source or stubs; the runtime representation can be inspected by documentation tools and frameworks. The runtime metadata is not evidence that the actual call obeyed the contract.

On the Python 3.13 baseline, ordinary function annotations and simple module/class variable annotations are evaluated when their definitions/annotated statements execute, unless postponed using the future import. Function-local variable annotations are not evaluated or saved in the function's `__annotations__`. Attribute annotations on instance assignments do not create a per-instance annotations dictionary. Evaluation rules differ for non-simple assignment targets; do not extrapolate from a simple variable to all annotation forms.

**D13 — introspection of trusted code (passing candidate):**

```python
from typing import get_type_hints, get_origin, get_args

name: str = "A"


def read_labels(labels: list[str]) -> int:
    local_count: int = len(labels)
    return local_count

hints = get_type_hints(read_labels)
print(hints["return"] is int)
print(get_origin(hints["labels"]) is list)
print(get_args(hints["labels"]) == (str,))
print("local_count" in read_labels.__annotations__)
print("name" in __annotations__)
```

Expected: `True`, `True`, `True`, `False`, `True` on separate lines. `get_type_hints` resolves type hints for supported objects (a module, class or callable); `get_origin` identifies an underlying origin where applicable and `get_args` returns type arguments. Here these operations inspect the declared `list[str]`, not actual list elements. `__annotations__` is raw annotation metadata; it may contain strings, and its representation can differ by version.

**D14 — forward reference awareness (run in a separate script):**

```python
from __future__ import annotations
from typing import get_type_hints


def display(config: Config) -> str:
    return config.name


class Config:
    def __init__(self, name: str) -> None:
        self.name = name


print(isinstance(display.__annotations__["config"], str))
print(get_type_hints(display)["config"] is Config)
print(display(Config("job-A")))
```

Expected on 3.13: `True`, `True`, `job-A` on separate lines. The future import belongs near the start of a module (after a module docstring if present). It postpones evaluation by storing string forms on this baseline, allowing a name defined later to appear in the annotation. Resolving hints before `Config` exists could raise `NameError`. Quoted references such as `'Config'` are another approach. Python 3.14 changes the default annotation evaluation to deferred evaluation; do not assume raw metadata on that version behaves exactly as on 3.13. Detailed forward references and `TYPE_CHECKING` are deferred to M11.04.

**Security:** annotation expressions and their resolution can execute code. Inspect only trusted definitions; do not import unknown modules or call `get_type_hints` on untrusted code as a way to validate data. There is no need for `eval`, dynamic imports, or external input in these experiments.

## 9. Version compatibility and choosing readable syntax

| Feature | Standard availability / ordinary runtime use |
|---|---|
| Function annotation syntax | Python 3.0+; static typing standardization and `typing` module arrived in 3.5 |
| `typing.Optional`, `typing.Union`, legacy `typing.List`, `typing.Dict` | Python 3.5+ |
| Variable annotation syntax | Python 3.6+ |
| `from __future__ import annotations` | Python 3.7+; stringized annotations on 3.13 |
| Built-in parameterized `list[T]`, `dict[K, V]`, `tuple[T, ...]` and collection ABC generics | Python 3.9+ in ordinary evaluated type expressions |
| Modern union `T \| U` | Python 3.10+ in ordinary evaluated type expressions |
| Default deferred annotation evaluation | Python 3.14+ (not the 3.13 default) |

Postponing annotation evaluation can allow some newer-looking expressions to appear in annotation positions on older Python versions, but runtime evaluation and introspection may still fail. This is not general backporting. For an older supported application, choose the style supported by the interpreter, runtime consumers and checker. The legacy `typing.List` and `typing.Dict` aliases remain available on 3.13 but prefer `list` and `dict` for new baseline code. Do not introduce new syntax from later lessons before verifying the project's declared Python floor.

### Design selection checklist

| Requirement | Preferred starting annotation |
|---|---|
| Always returns text | `-> str` |
| May return text or no value | `-> str \| None` |
| Argument omittable with a valid text default | `name: str = 'default'` |
| Mutable integer collection needed | `list[int]` |
| Read-only sequence operations needed | `Sequence[int]` |
| Lookup from string keys to integers | `Mapping[str, int]` when no mutation is required |
| Fixed two-position result | `tuple[str, int]` |
| Many differently shaped fields | Consider a dataclass or later `TypedDict`, not increasingly broad unions |

Use the narrowest accurate contract, not the narrowest imaginable one. Do not promise a concrete list return if an implementation only guarantees a different interface; do not accept a broad union simply because one caller has bad input. Names, short docstrings, meaningful defaults and explicit semantic rules complement annotations. Alias extraction for repeated or unreadable type expressions belongs to the next lesson.

## 10. Guided lab — typed stock lookup and explicit validation

**Exercise G01 — beginner to intermediate.** Learn to translate a requirement into an annotated function, validate external data separately, and prove both the static and behavioral contracts. Prerequisites: Sections 2–9, M04 functions, M06 errors, M09 basic tests. Tools: CPython 3.13, `unittest`, mypy for checker exercises. No external service, dataset, credentials or GPU is required.

### 10.1 Safe local environment

Create a new disposable directory named `typing_lesson_01` outside the curriculum tree. Do not overwrite existing files. The following commands are run from that directory in a normal user account, not as administrator. Use a supported Python 3.13 patch release; check that `python` points to that interpreter (on Windows, use `py -3.13` to create the environment if needed). On Linux/macOS, `python3.13` may be the executable name.

```bash
python --version
python -m venv .venv
```

Activate on Linux/macOS with `source .venv/bin/activate`; on Windows PowerShell with `.venv\Scripts\Activate.ps1`. If activation is blocked, do not weaken execution policy: use `.venv\Scripts\python.exe` on Windows or `.venv/bin/python` on Unix in place of `python` in subsequent commands. Verify `python --version` and `python -m pip --version` again.

For the checker activity choose a compatible, explicitly pinned mypy release from the trusted project package distribution (official project: <https://mypy-lang.org/>; package: <https://pypi.org/project/mypy/>). A teaching pin is mypy 1.15.0, which supports targeting Python 3.13; it is not a recommendation that this old release be used for production. If your approved environment requires a newer compatible pin, record it and verify the intended diagnostic meanings rather than exact text.

```bash
python -m pip install --timeout 15 --retries 1 mypy==1.15.0
python -m mypy --version
python -m pip freeze
```

Installing third-party software changes the virtual environment and may use the network. Only install with permission, from an approved index, and review package provenance and your organization's dependency policy first. Do not run commands from untrusted repositories or change system Python. For repeatable installations retain the resolved versions and use approved locked dependencies in subsequent runs; a single top-level pin does not lock transitive dependencies. If installation is unavailable, run the standard-library experiments and tests, predict the checker results, and mark static verification pending rather than treating those predictions as evidence. Stop if the interpreter is wrong, downloads fail, a package is unexpected, or a command requests elevated privileges. Use fewer than 100 synthetic records; each local experiment should finish promptly, with no long-running processes. Stop a hanging process with Ctrl+C and investigate. After recording evidence, deactivate the environment if activated and remove only your disposable workspace when it is no longer needed, using your file manager. Never delete the curriculum or another project's environment.

### 10.2 Requirements and contract

A stock lookup maps an SKU (a string) to a nonnegative integer quantity. Unknown SKUs are expected absence; zero is a valid quantity. The raw quantity parser accepts exactly built-in nonnegative integers, rejecting Boolean values, strings, floats, negative integers and `None` with `ValueError`. No coercion, I/O or mutation. The lookup assumes an already valid dictionary; it does not silently validate every entry. For this exercise, the SKU may be any string (no normalization), and a missing key means `None`.

```text
untrusted value ──► parse_quantity ──► int (validated)
                                         │
                          caller builds typed stock dict
                                         │
                 SKU ──► find_quantity ──► int | None
                                         │
                                 describe_quantity ──► str
```

The boundaries are small pure functions; classes are unnecessary because no stateful participant is needed. Write the expected results first: `A -> 0`, `B -> 5`, `C -> None`, `True -> ValueError`, `-1 -> ValueError`. Then create the following files inside your scratch directory only.

**G01a — `stock_contracts.py` (passing fixture, runnable module):**

```python

def parse_quantity(raw: object) -> int:
    """Return a built-in nonnegative int, or raise ValueError."""
    if not isinstance(raw, int) or isinstance(raw, bool):
        raise ValueError("quantity must be a nonnegative integer")
    if type(raw) is not int or raw < 0:
        raise ValueError("quantity must be a nonnegative integer")
    return raw


def find_quantity(stock: dict[str, int], sku: str) -> int | None:
    """Read a trusted stock mapping; return None when the key is absent."""
    return stock.get(sku)


def describe_quantity(quantity: int | None) -> str:
    """Represent missing stock separately from zero stock."""
    if quantity is None:
        return "unknown"
    return f"{quantity} units"


def main() -> None:
    stock: dict[str, int] = {"A": parse_quantity(0), "B": parse_quantity(5)}
    for sku in ["A", "B", "C"]:
        quantity = find_quantity(stock, sku)
        print(f"{sku}: {describe_quantity(quantity)}")


if __name__ == "__main__":
    main()
```

Expected output from `python stock_contracts.py`:

```text
A: 0 units
B: 5 units
C: unknown
```

Walk through `parse_quantity`: `object` means the boundary can accept an arbitrary Python object; `isinstance` establishes enough static knowledge for integer operations. The explicit `bool` check rejects flags and the exact-class check rejects integer subclasses under this deliberately strict policy. The negative comparison is performed only on an exact built-in integer. If an error is raised, no caller state has been changed. A simpler `isinstance(raw, int) and not isinstance(raw, bool)` policy would accept other integer subclasses; choose and document the intended domain contract. The type annotation alone cannot express nonnegativity or exact-class-only constraints.

The lookup result is nullable; the formatter handles it before interpolation. The formatter does not validate arbitrary objects. The caller is responsible for passing the validated domain. For a more general API accepting arbitrary nested input, wait for M11.09 instead of treating this one-field parser as a complete schema validator.

### 10.3 Runtime verification — separate test oracle

**G01b — `test_stock_contracts.py` (passing test fixture):**

```python
import unittest

from stock_contracts import describe_quantity, find_quantity, parse_quantity


class StockContractsTests(unittest.TestCase):
    def test_present_zero_and_positive(self) -> None:
        self.assertEqual(parse_quantity(0), 0)
        self.assertEqual(parse_quantity(5), 5)
        self.assertIs(type(parse_quantity(5)), int)

    def test_invalid_quantity(self) -> None:
        invalid: list[object] = [True, False, -1, "2", 2.0, None, []]
        for raw in invalid:
            with self.subTest(raw=raw):
                with self.assertRaises(ValueError):
                    parse_quantity(raw)

    def test_int_subclass_rejected(self) -> None:
        class SpecialInt(int):
            pass

        with self.assertRaises(ValueError):
            parse_quantity(SpecialInt(2))

    def test_lookup_and_no_mutation(self) -> None:
        stock: dict[str, int] = {"A": 0, "B": 5}
        self.assertEqual(find_quantity(stock, "A"), 0)
        self.assertEqual(find_quantity(stock, "B"), 5)
        self.assertIsNone(find_quantity(stock, "C"))
        self.assertEqual(stock, {"A": 0, "B": 5})
        self.assertIsNone(find_quantity({}, "A"))

    def test_description(self) -> None:
        self.assertEqual(describe_quantity(None), "unknown")
        self.assertEqual(describe_quantity(0), "0 units")
        self.assertEqual(describe_quantity(5), "5 units")


if __name__ == "__main__":
    unittest.main()
```

```bash
python -m unittest -v test_stock_contracts
```

Expected: five test methods pass (including seven invalid-input subtests within one method). The expected values are independently derived from the requirement, not generated by calling the implementation under test. Tests exercise a bounded synthetic domain, not all Python values or all possible system failures. Actual output and exit codes must be captured by the learner.

### 10.4 Static verification — passing and intentional failing fixtures

Use `--strict` and explicitly target Python 3.13. Check the ordinary code and tests first:

```bash
python -m mypy --strict --python-version 3.13 stock_contracts.py test_stock_contracts.py
```

Expected: exit code 0, no errors. Next create a completely separate file that is never imported by passing code or executed as a script.

**G01c — `typing_negative.py` (checker only; deliberately invalid):**

```python
from stock_contracts import describe_quantity, find_quantity

stock: dict[str, int] = {"A": 0}
count: int = "five"  # N1: incompatible assignment
find_quantity(stock, 7)  # N2: incompatible argument
quantity = find_quantity(stock, "A")
print(quantity + 1)  # N3: nullable result used without a guard
values: list[int] = [1]
values.append("bad")  # N4: invalid element type
wrong: dict[str, list[int]] = {"A": ["bad"]}  # N5: invalid nested type

def broken() -> int:
    return "five"  # N6: incompatible return


def needs_note(note: str | None) -> str:
    return describe_quantity(None) if note is None else note

needs_note()  # N7: nullable but required argument
```

```bash
python -m mypy --strict --python-version 3.13 typing_negative.py
```

Expected: nonzero exit status, with diagnostics at each labeled defect. Typical mypy codes are `[assignment]`, `[arg-type]`, `[operator]`, `[list-item]`, `[return-value]` and `[call-arg]`; exact wording and some code choices can vary by version. Do not count unrelated import/configuration failures as success. Match each of N1–N7 to the intended error and verify no unrelated diagnostics. Record the actual checker version and output. Never run this negative script through Python: it intentionally contains invalid operations.

To observe inference, use a separate checker-only fixture, not normal test discovery:

**G01d — `typing_inference.py` (checker only; expected informational notes):**

```python
from typing import reveal_type
from stock_contracts import find_quantity

stock = {"A": 0}
quantity = find_quantity(stock, "A")
reveal_type(stock)
reveal_type(quantity)
if quantity is not None:
    reveal_type(quantity)
```

```bash
python -m mypy --strict --python-version 3.13 typing_inference.py
```

Expected: success with information equivalent to `dict[str, int]`, `int | None`, then `int`. `typing.reveal_type` also exists at runtime on Python 3.11+ and prints the runtime type; these checker notes are not runtime outputs. Checker inference can differ in formatting or precision. Static fixtures and runtime tests must be assessed separately.

### 10.5 Debug, mutate and restore

In a disposable copy of `stock_contracts.py`, change the formatter condition from `quantity is None` to `not quantity`. Predict which independent expected result fails. Run the runtime tests and confirm the zero-case regression is caught. Restore the original and rerun the full suite; keep the original assertions intact. Repeat with the `bool` rejection removed **and** exact-class guard replaced by `raw < 0`; the Boolean cases should now fail. Do not mutate the original curriculum file.

Guided hints: inspect the signature first; trace actual `None` versus zero; use a test case that distinguishes the two policies. A static check alone will not catch either semantic regression. This proves why behavioral tests are complementary.

| ID | Case | Independent expectation |
|---|---|---|
| G-01 | `0`, `5` | Accepted, exact `int` |
| G-02 | `True`, `False`, `-1`, `'2'`, `2.0`, `None`, `[]`, integer subclass | `ValueError` |
| G-03 | Known zero, positive and missing SKU; empty map | `0`, `5`, `None`, `None` |
| G-04 | Formatter zero versus missing | `0 units` versus `unknown` |
| G-05 | Lookup input snapshot | Unchanged |
| G-06 | Passing checker fixture | Exit 0, no unexpected diagnostics |
| G-07 | Negative fixture N1–N7 | All intended diagnostics, no unrelated errors |
| G-08 | Inference fixture | Three informative notes, no errors |
| G-09 | Injected defects | Relevant tests fail, then all pass after restoration |

Deliverables: the scratch scripts, independent expected table, command logs, checker output, failure/restoration evidence, version record, and a short explanation of how the raw value becomes a validated integer. Pass every row before claiming this exercise complete. No exact time target or benchmark score is required.

## 11. Correctness, design trade-offs and operational costs

### 11.1 Four layers of correctness

| Layer | Question | Evidence |
|---|---|---|
| Syntax | Can the interpreter parse this code? | Compile/run or syntax error |
| Static type contract | Are declared/inferred types compatible? | Positive and negative checker output |
| Runtime behavior | Does it produce specified results? | Independent tests, including exceptions |
| Domain and boundary validity | Do actual values meet business constraints? | Explicit validation and boundary cases |

An annotation is not a proof of all four. For instance `int` cannot express all of `0 <= retry_count <= 5` or guarantee a valid external identifier. A checker passing is useful evidence, not proof of correctness or security.

### 11.2 Cost and resource reasoning

For `total_by_model` (D10), let `m` be the number of model keys and `n` the total number of integer elements. Under the usual bounded-integer arithmetic and average-case dictionary assumptions, the work is O(m + n) and the new output dictionary takes O(m) entries; the existing input is excluded from auxiliary space. Arbitrary precision integer addition has operand-size-dependent cost, and worst-case dict behavior is not promised constant time. For the stock lookup, average-case lookup is O(1) in the number of entries assuming ordinary hash behavior and bounded-length keys; hashing a new long string costs more. `parse_quantity` has no loop or growing collection; its operations have constant count, not necessarily constant bit complexity for arbitrary large integers. No network, file handles or persistent state are acquired by these functions.

Type annotations do not make a nested list smaller, vectorize numeric operations, or automatically accelerate execution. On 3.13, evaluating/storing annotations and performing introspection can incur work and memory; third-party tools also have separate analysis costs. Do not infer performance improvements or claim measured timings without measuring. Later M21 owns profiling. For a boundary that validates all elements of a list of length `n`, a full successful scan is O(n) element checks, and allocating a validated copy costs O(n) references; enforce application size limits before processing external input. Those are theoretical estimates, not benchmarks.

### 11.3 A small design review and refactor

**D15 — before/after behavioral preservation (passing candidate):**

```python
from collections.abc import Mapping


def before(stock: dict[str, int], sku: str) -> int | None:
    if sku in stock:
        return stock[sku]
    return None


def after(stock: Mapping[str, int], sku: str) -> int | None:
    return stock.get(sku)

stock: dict[str, int] = {"A": 0, "B": 5}
for sku in ["A", "B", "C"]:
    print(before(stock, sku), after(stock, sku))
```

Expected: `0 0`, `5 5`, `None None`. The refactor broadens the accepted read-only interface, removes redundant lookup for ordinary dictionaries, and preserves the stated missing-key policy in the tested cases. It does not prove all custom mapping implementations behave the same way; they must honor the mapping contract. Keep separate tests from requirements, not just a comparison to old code. If the public API needs mutation, a read-only interface would be inadequate.

## 12. Troubleshooting and common mistakes

| Symptom / mistake | Reason | Corrective action |
|---|---|---|
| `Optional[int]` but argument omitted raises `TypeError` | Nullable type is not a default | Add a valid default only when omission is intended |
| `x: int = None` | Type contract and initial value disagree | Initialize correctly or explicitly include `None` |
| Zero disappears | Truthiness conflated with absence | Use `x is None` and add a zero test |
| `list[int]` still accepts a string at runtime | Container annotation is not a guard | Run checker and validate at untrusted boundary |
| `isinstance(x, list[int])` raises `TypeError` | Parameterized generic is not a normal runtime check target | Check outer list, then contents explicitly |
| `list` without element type | Insufficient static precision | Choose meaningful element type |
| Fixed pair annotated `tuple[int, ...]` | Allows arbitrary length | Use `tuple[int, int]` if exactly two |
| A checker flags `int \| None` arithmetic | `None` not eliminated | Add a branch that respects the absence policy |
| A checker flags assignment of a mutable collection | Mutable element contract can be violated by another writer | Revisit annotation and read/write needs; defer formal variance |
| `NameError` in annotation resolution | Referenced class not defined/resolvable | Use a forward reference and resolve only after definition |
| Old interpreter rejects evaluated `list[str]` or `int \| str` | Runtime compatibility mismatch | Check version, use compatible forms if needed |
| `mypy` not found | Checker absent or wrong environment | Check interpreter/pip paths and approved install; mark pending if unavailable |
| Checker says success while negatives are not found | Wrong files/config or unchecked code | Confirm exact path, strict settings and diagnostic locations |
| Checker passes but tests fail | Semantic bug outside static type constraints | Trace inputs, add independent behavioral tests, correct logic |

Debug procedure: reproduce the smallest failing call; record whether the error is a checker diagnostic or Python traceback; inspect the declaration and actual value separately; trace branches; correct the contract or logic (not blindly both); rerun both suites. Avoid unnecessary `Any`, `cast`, and broad ignores. A cast does not validate or convert a value. M11.08 owns their detailed treatment.

## 13. Independent practice — no complete solutions supplied

Complete the following without AI-generated implementation. Use the G01 workspace conventions and environment, create separate scratch files, use synthetic data only, and keep each input under 100 records. Use `unittest` and a strict checker. Predict first, then implement, run, intentionally break a disposable copy, restore and explain. The examples below are independent expected values, not solutions. No file/network I/O or classes are required unless a task explicitly asks for one. If a checker is unavailable, record that limitation and do not declare static mastery.

### I01 — Optional configuration resolution (beginner)

**Objective / prerequisites:** Sections 3–5; function arguments, branching and `None`. Implement `choose_timeout` accepting a required nullable integer and returning an integer; `None` selects 30, zero remains zero, positive values are preserved, negative values raise `ValueError`. The function operates on trusted typed values and deliberately permits integer subclasses; validation of raw data is not its responsibility. Also design an omittable variant with default `None`. Do not add conversion or use truthiness to implement absence.

**Input/output and acceptance:** `None -> 30`, `0 -> 0`, `7 -> 7`, `-1 -> ValueError`; missing argument for the required version must be diagnosed statically and must raise a binding `TypeError` at runtime (observe with a separate runtime-only snippet or an untyped caller); the omittable version returns 30. Include separate negative fixtures for wrong argument type and missing required argument. Show a unit test detecting the zero-vs-missing regression and record expected/actual outputs and checker logs.

**Guidance/hints:** First write a signature, then a table of distinct states. Hint 1: identity check. Hint 2: omission depends on a default. Hint 3: check the semantic range after handling absence. O(1) operation count, no growing collection, no resource acquisition. Debug a failing test by tracing the branch taken for zero. Deliver both functions, tests, negatives and an explanation of why the signatures differ.

### I02 — Nested metric aggregation (intermediate)

**Objective / prerequisites:** Sections 4–6, loops and dictionaries. Design `summarize_metrics` taking a `dict[str, list[int | None]]` of synthetic model metrics and returning `dict[str, int | None]`. For each key, sum only present integers; if none are present, return `None` for that key (including empty lists). Keep original keys, do not mutate the input, and accept negative integers because this exercise describes signed differences, not token counts. No external data validation is required for the trusted typed inputs.

**Acceptance cases:**

| Input | Expected output |
|---|---|
| `{'a': [0, None, 2], 'b': [], 'c': [None]}` | `{'a': 2, 'b': None, 'c': None}` |
| `{'x': [0]}` | `{'x': 0}` |
| `{'x': [-2, 2]}` | `{'x': 0}` |
| `{}` | `{}` |

Add separate negative checker cases for a string inside a metric list and treating a nullable output as definitely integer. Include a mutation test proving the source lists are unchanged; construct an independent expected snapshot. A mistaken `if value` must be detectable with the `[0]` case. Hint 1: separate the presence flag/count from total; hint 2: distinguish zero observations from a zero sum. Trace each item in the first input. Target O(m+n) operations and O(m) output entries under the assumptions in Section 11. No need for a class, type alias, or external package. Deliver source, normal/boundary/negative tests, checker logs and complexity justification.

### I03 — Typed configuration boundary (intermediate to advanced within this lesson)

**Objective / prerequisites:** Sections 3–8 and G01, M10 basic classes. Design a `BatchConfig` class holding an annotated `model: str`, `batch_size: int`, and `tags: list[str]`. Model must be nonempty after trimming; batch size must be an exact built-in integer in 1–64; reject booleans; tags may be absent or a list of strings. Preserve duplicates and order, and own a fresh copy of the tags. A method returns a fixed pair `(model, batch_size)`.

Separate the typed constructor or factory from a raw boundary function accepting a model and batch size as `object`; for this exercise tags are supplied by trusted typed code as `list[str] | None`. Explicitly check raw model and batch size before constructing the class. Do not claim that the tags annotation validates external lists; do not accept untrusted tags until you implement a full runtime validator in M11.09. The constructor should also check its domain range and normalized nonempty model; document the trusted caller assumption for types. Use `ValueError` for invalid raw model or batch size. No coercion of numbers, no shared mutable defaults, no credentials.

**Acceptance:** model `' m '` and size `1` produce `('m', 1)`; size 64 passes, size 0 or 65, `True`, `'4'`, `4.0` and `None` fail; model `''`, whitespace or integer fails at raw boundary. With absent tags, two instances have independent empty lists. Mutating the caller's original tags does not change the constructed instance. No invalid raw input creates a returned instance. Negative checker fixtures for wrong constructor argument and nonstring tag must produce intended diagnostics. Normal and failure tests must not depend on AI-generated output as oracle.

**Hints:** draw caller → parser → instance and two independent tag lists; then choose an absence policy and copy once. Use explicit runtime checks, not casts. Trace one rejection before construction. If unexpected mutation appears, inspect aliases and verify object identity. String trimming and copying have linear cost in text length/tag count; list copy is shallow and the string elements are immutable. No I/O or cleanup beyond the scratch environment. Deliver source, tests, diagram, checker logs, a one-paragraph design decision explaining why a class is warranted here and the limitations of the boundary.

## 14. Transfer to real engineering work

| Discipline | Where these contracts help | What annotations alone cannot establish |
|---|---|---|
| Software / backend engineering | Function/service request and response signatures | Request validation, authorization, business rules |
| Data engineering | Column-name maps and nested record processing | Schema conformity, missingness, data quality |
| ML and deep learning | Configuration, feature preprocessing and prediction interfaces | Tensor shape, dtype, device, finite values, statistical validity |
| MLOps / platform engineering | Job status, retry policy and deployment configuration | Valid state transitions, availability and concurrency guarantees |
| GenAI / LLM engineering | Prompt options, model identifier, token-count metadata | Provider limits, actual API responses, prompt security |
| Agent engineering | Tool parameters and optional results | Permission checks, safe tool actions and schema validation |
| DevOps / AI infrastructure | Typed resource configuration and metric aggregation | Capacity, cost, reliability or correctness of deployment |

These are applications of the concept, not claims that this lesson builds or verifies a production system. For Module 11's `Projects/01-typed-validation-contracts.md`, this lesson supplies nullable and collection annotations, a small explicit parser pattern, separate checker and runtime evidence. The project later adds `TypedDict`, generics, protocols, error representation and test doubles. The stage-level `06-reusable-python-validation-library/` can reuse those contracts after its own implementation and packaging prerequisites. The inventory, risk-review, log, data-quality, collector, streaming, plugin, ledger and production stage projects similarly consume typed interfaces where appropriate; no project is being completed here. The next lesson will address repeated type definitions and reusable input/output type relationships rather than adding more unions indiscriminately.

## 15. Knowledge assessment and mastery gate

First answer the following without running code or asking AI. Then verify with a small experiment where applicable. No answer key is provided until you attempt these.

1. Are Python variable names permanently attached to runtime types? Explain with a reference diagram.
2. Does an ordinary `-> int` declaration prevent a string result? Construct a counterexample.
3. What are the four combinations of nullable/nonnullable and required/omittable parameters? Write a signature for each.
4. What is different about `list[int] | None` and `list[int | None]`? Give a valid and invalid example for each.
5. Why is `if x is None` different from `if not x`? Give two distinct values that prove it.
6. What is the difference between `tuple[str, int]` and `tuple[int, ...]`?
7. Why can a checker accept `True` where an `int` is expected? How can a domain reject it?
8. Why is `isinstance(values, list[int])` not an element-validation technique?
9. What type does a checker infer after guarding a nullable integer against `None`? Why is the original annotation still nullable?
10. Why might a read-only sequence annotation be preferable to `list[int]`? What does it not guarantee?
11. Explain `__annotations__`, `get_type_hints`, and the risk of resolving untrusted annotations. How does 3.14 differ from the 3.13 baseline?
12. Why are positive checker results insufficient to prove a runtime validation contract? Design one static and one runtime negative test that demonstrate distinct failures.
13. A function accepts `dict[str, list[int]]` and returns aggregate values. Explain the operation and space costs using the definitions in Section 11, including assumptions.
14. Identify one place in an AI pipeline where a precise annotation helps and another where explicit validation is still needed.

### 15.1 AI-assisted coding verification

Before using an assistant for review, independently write the contracts, expected outputs and tests. Ask for critique of a small diff rather than a full solution. Reject changes that replace precise types with `Any`, hide errors with blanket ignores, remove negative tests, use unsafe casts, change expected values to match broken code, or weaken validation. Keep independent tests unchanged, inspect every proposed line, and run the checker and runtime tests yourself. For a review drill, compare an AI suggestion using `quantity or 100` with the explicit `None` branch and demonstrate the zero regression. Record the evidence and explain each change without AI. Use only synthetic values, never upload private code or credentials without authorization. Module 23 will deepen this workflow.

### 15.2 Lesson gate (proposed local assessment, subordinate to approved stage standards)

| Criterion | Required evidence | Critical? |
|---|---|---|
| L01 | Explain dynamic/static/gradual typing and no enforcement using D04 | Yes |
| L02 | Correctly annotate scalar, parameter, return, nested collection and class attribute | Yes |
| L03 | Distinguish absence/omission and zero; show four signatures | Yes |
| L04 | All G01 runtime cases pass; negative mutations detected then restored | Yes |
| L05 | Strict passing fixture and N1–N7 diagnostics plus inference notes actually observed | Yes |
| L06 | Independent I01–I03 implementation with required tests and checker evidence | Yes |
| L07 | Explain trusted boundary policy, Python version and introspection safety | Yes |
| L08 | Explain at least one type-interface trade-off and resource cost | Yes |
| L09 | Independently defend every code change and retain evidence | Yes |

Mark each criterion `passed`, `failed`, `pending`, or `blocked` with evidence. A missing checker, unverified prerequisite or unattempted independent task means the related criterion is not passed. Do not proceed based on a percentage or merely by reading. For a failed criterion, revisit the corresponding section, implement a new variant from memory, and rerun all relevant tests; then repeat the failed gate. The module completion gate and project acceptance remain separate and require later lessons.

### 15.3 Completion evidence to record

Use the approved stage evidence template when available. For this exercise capture:

```text
Lesson ID: 11.01
Learner / date:
Workspace / source revision:
Prerequisite diagnostic / remediation:
Interpreter version and implementation, OS:
Checker and exact version / configuration / resolved dependency record:
Expected vs actual runtime results and test exit code:
Positive checker output / exit code:
Negative checker output / locations N1–N7 / exit code:
Inference notes:
Mutation failure / restoration pass:
Independent I01–I03 acceptance and evidence:
Security and resource assumptions:
AI assistance used / changes independently defended:
L01–L09 statuses and evidence locations:
Outstanding limitations / remediation:
Overall learner mastery: pending until every critical criterion passes
```

These are learner evidence fields, not an assertion that you have completed the lesson. If a fixture fails unexpectedly, preserve the failure log instead of deleting it. Distinguish expected diagnostic text from actual observed text. A checker process failing to start is not a negative type-test pass. Do not store secrets in logs.

## 16. Next lesson

After completing this lesson and resolving its learning prerequisites, continue to `02-type-aliases-and-generics-with-typevar.md` in the same subcategory. Learn to name repeated type expressions and preserve relationships between input and output types. Keep this lesson's three verification layers—static compatibility, runtime behavior and semantic validity—separate throughout Module 11.
