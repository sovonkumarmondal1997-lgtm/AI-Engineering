# 11.02 — Type Aliases and Generics with TypeVar

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `11-Python-Typing-and-Interface-Contracts/`  
**Subcategory:** `SC01-Type-Annotations-Aliases-and-Generics/`  
**Lesson:** `02-type-aliases-and-generics-with-typevar.md`  
**Baseline:** Python 3.13; traditional `typing.TypeVar` and `typing.Generic` syntax  
**Level:** Foundational type relationships → reusable typed components  
**Suggested study time:** 4–6 hours, excluding remediation (estimate).

## 1. Purpose, prerequisites and learning outcomes

In the preceding lesson, you described what a function accepts and returns. Now imagine a function that takes a list of inventory records, a list of dataset names, or a list of inference scores and returns its first element. Writing three almost identical functions is unnecessary. But simply returning an unknown type loses information that callers already possess. Generics make the relationship between the input and output explicit while keeping one implementation.

A type alias solves a different problem: it gives an existing type expression a useful name. It reduces repetition but does not by itself create a new type or a relationship between otherwise unrelated inputs.

By the end, you should independently be able to:

- Name complex type expressions with implicit and explicit aliases; distinguish aliases, value variables and runtime classes.
- Explain generic programming, type variables, type arguments, specialization, scope and static inference.
- Implement generic functions that preserve element types, generic collection transformations and a class parameterized with `Generic[T]`.
- Use multiple independent type variables, parameterized aliases, and nullable generic return contracts when justified.
- Choose between unconstrained, upper-bounded and constrained type variables; explain their behavior for subtypes and mixed inputs.
- Separate static contracts from runtime execution, conversion, validation and object identity.
- Run passing and intentionally failing checker fixtures separately, design independent runtime tests and defend the resulting interfaces without AI.

### 1.1 Prerequisite map and scope

| Owner | Required knowledge |
|---|---|
| C01 M02, M03, M05 | Lists, dictionaries, tuples, mutation, iteration, indexing, empty inputs, basic complexity |
| C01 M04 | Function signatures, parameter binding, return values, pure transformations |
| C02 M06 | Explicit exceptions and boundary validation |
| C03 M10 | Classes, instances, initialization, methods and independent state |
| C03 M11.01 | Annotations, unions, `None`, collection types, static versus runtime typing |
| C04 M08 and C05 M09 bridge topics | Local environments, checker execution, test design |

The Computer Fundamentals discipline explains the environment in which source analysis and runtime execution occur. This lesson does not require compiler implementation knowledge. Stage projects 05 (inventory), 06 (validation library), 08 (streaming logs) and 09 (plugin task execution) will consume these ideas. Do not build those projects here.

M11.04 owns deeper `Any`, `object`, `NewType`, `Self`, `Final` and forward references; M11.05 owns Python 3.12+ type-parameter syntax and `TypedDict`; M11.03 owns overloads and formal narrowing; M11.11 owns variance and advanced narrowing; M11.06–07 own protocols; M11.10 owns callable contracts; M11.08–09 own detailed checker diagnostics and validation. We preview only what is needed. Iteration machinery, custom object protocols, packaging and architecture remain in their owning modules.

### 1.2 Admission diagnostic

Before looking at any example, write an annotated function `first_number(values: list[int]) -> int` and a test for `[4, 9]`. Explain what should happen for an empty list, why `list[int]` is not a validator, and how two instances of a class can hold independent values. Predict the types of `None`, `0` and an empty list. Explain why a mutable default argument is risky.

If you cannot complete these tasks, revisit M04 (functions), M02 (collections), M10 (objects), M06 (errors) or M11.01 (typing) as appropriate. Passing a diagnostic is not inferred from reading this lesson.

### 1.3 Study method

For each demonstration, predict output and the type a checker should infer, type the program manually into a disposable local script, run it, compare results and change one condition. Runtime output alone does not establish static correctness. Finish the guided lab, then attempt the independent activities without solutions, and use the evidence-based gate in Section 16.

## 2. Why type aliases exist

### 2.1 From a long type expression to a named contract

An alias is a name for a type expression. For example, `dict[str, list[float]]` describes a mapping from strings to lists of floating-point-compatible values. In a metric-processing module this may occur in ten signatures. Calling it `MetricHistory` makes the intent easier to recognize and places the representation in one location.

The following two forms express the same static argument and return contract:

```text
Before: def summarize(history: dict[str, list[float]]) -> dict[str, float]
After:  def summarize(history: MetricHistory) -> dict[str, float]
```

**D01 — implicit alias and reusable signatures (runtime demonstration).**

```python
Record = dict[str, int]


def total(record: Record) -> int:
    return sum(record.values())


def add_count(record: Record, sku: str, count: int) -> Record:
    updated = record.copy()
    updated[sku] = updated.get(sku, 0) + count
    return updated


stock: Record = {"A": 3, "B": 2}
updated = add_count(stock, "A", 4)
print(total(stock), total(updated))
print(stock, updated)
```

Expected output:

```text
5 9
{'A': 3, 'B': 2} {'A': 7, 'B': 2}
```

The type expression is repeated in neither signature. The alias has no responsibility for copying: `record.copy()` produces a shallow copy, sufficient here because the values are integers. The original dictionary is preserved. A checker can catch an incompatible value type, but the annotation does not guarantee positive counts; a domain API must document and enforce that separately.

### 2.2 Explicit aliases and value variables

A module-level assignment `Record = dict[str, int]` can be recognized by a checker as an alias. `TypeAlias` makes intent explicit and avoids confusing an ordinary value assignment with a type definition. In Python 3.13 both forms remain useful, although the modern `type` statement is available and preferred for new code when suitable. The full migration is M11.05.

**D02 — explicit aliases and alias equivalence.**

```python
from typing import TypeAlias

DatasetId: TypeAlias = str
JobId: TypeAlias = str
ScoreRow: TypeAlias = tuple[DatasetId, float]


def dataset_label(identifier: DatasetId) -> str:
    return f"dataset:{identifier}"


job: JobId = "job-17"
row: ScoreRow = ("dataset-4", 0.9)
print(dataset_label(job))
print(row)
print(DatasetId is str, DatasetId is JobId)
```

Expected output:

```text
dataset:job-17
('dataset-4', 0.9)
True True
```

This is an intentional design demonstration: a checker accepts the call because the two aliases are equivalent to `str`. The runtime names in this traditional assignment also refer to the same class. The meaningful difference between dataset IDs and job IDs has not been encoded. If accidental interchange must be rejected statically, investigate `NewType` in M11.04; if runtime validation and distinct behavior are required, consider validated value objects from M10. Neither solution should be chosen solely for fashionable syntax.

| Declaration | Meaning |
|---|---|
| `DatasetId: TypeAlias = str` | Alias for the existing static type `str` |
| `dataset_id: str = "d1"` | A variable holding a value |
| `factory: type[str] = str` | A variable holding a class object assignable to `type[str]` |
| `class DatasetId: ...` | A class definition that introduces a distinct class |

A class-valued variable is not automatically a reusable static type alias. A type expression is not an arbitrary runtime computation: an alias such as `Alias = select_type_from_config()` is not a sound static type alias declaration merely because that function returns a class. Prefer module-level declarations with valid type expressions.

### 2.3 Aliases do not perform runtime conversion or checks

**D03 — parameterized built-in types and runtime behavior (intentional static mismatch).**

```python
from typing import get_args, get_origin

Record = dict[str, int]
print(get_origin(Record) is dict)
print(get_args(Record) == (str, int))
record = Record(A="not an integer")  # intentionally incompatible value
print(record)
try:
    isinstance(record, Record)
except TypeError:
    print("parameterized type is not a runtime isinstance target")
```

Expected output:

```text
True
True
{'A': 'not an integer'}
parameterized type is not a runtime isinstance target
```

This code is for runtime experimentation, not a passing checker fixture. The traditional alias refers to a parameterized built-in type object, which can construct an ordinary dictionary. It does not examine all dictionary entries. `get_origin` and `get_args` inspect type metadata; they do not inspect a value's actual contents. For external data, inspect the outer object and its entries explicitly or use an appropriate validated model later. Do not evaluate annotations from untrusted code.

### 2.4 Naming and abstraction decisions

Use descriptive PascalCase names (`MetricHistory`, `StockCounts`, `DatasetRow`) when they clarify a stable concept. Do not alias every `int`, `str` or `list[int]`. A misleading alias such as `ValidatedRecord = dict[str, int]` suggests an invariant that typing alone cannot deliver. Changing an alias definition may change many callers' static contracts and runtime assumptions; review usages and tests as you would for an API change. Keep individual field constraints in documentation and validation logic, not only in an alias name.

## 3. Generic programming from first principles

### 3.1 The problem: reuse without losing information

Suppose you need a `first` function. A concrete signature `first_int(values: list[int]) -> int` cannot express its use with strings. Duplicating it creates maintenance overhead. A union of concrete element types can work for a fixed set but a union result does not usually tell the caller which member it gets. `Any` is not an effective substitute: it allows unchecked operations, so the checker cannot protect the relationship. `object` can accept values of many types but gives callers only the general `object` contract.

A type variable is a symbol for a type that is resolved through static type relationships. In `first(values: list[T]) -> T`, the same `T` links the list elements to the return value. The implementation still operates on actual objects.

| Term | Meaning | Example |
|---|---|---|
| Generic type | Type that accepts type parameters | `list[T]`, `Box[T]` |
| Type variable | Named placeholder representing a type relationship | `T = TypeVar("T")` |
| Type parameter | Formal parameter of a generic definition | `T` in `Box[T]` |
| Type argument | Actual type supplied in a specialization | `int` in `Box[int]` |
| Inference | Checker derives compatible types from context and arguments | `first([1, 2])` → `int` |
| Specialization | Apply type arguments to a generic type | `Box[str]` |

### 3.2 Declare a type variable and use it

**D04 — roadmap example with explicit empty-input behavior.**

```python
from typing import TypeVar

T = TypeVar("T")


def first(items: list[T]) -> T:
    if not items:
        raise ValueError("first requires a nonempty list")
    return items[0]


numbers: list[int] = [10, 20]
names: list[str] = ["train", "test"]
print(first(numbers))
print(first(names))
try:
    first([])
except ValueError as exc:
    print(exc)
```

Expected output:

```text
10
train
first requires a nonempty list
```

The assignment `T = TypeVar("T")` creates a type-variable object. The string name should match the assigned symbol; declare it once, conventionally at module scope. `items: list[T]` expresses which values the function consumes; `-> T` promises the corresponding element type if it returns normally. Exceptions are part of the behavioral contract and are not represented by `-> T`.

Execution and checking are separate:

```text
Source: first(items: list[T]) -> T
              │                            │
Static analysis                           Runtime
list[int] argument -> T = int             items -> actual list [10, 20]
return type = int                         branch: nonempty
assignment compatibility checked          indexing returns object 10
No runtime call required                  annotation does not coerce or validate
```

The checker can solve `T` independently per call. It is not permanently bound to `int` after the first call. The runtime does not build separately compiled `first_int` and `first_str` functions.

### 3.3 TypeVar is not a value factory

**D05 — runtime metadata only.**

```python
from typing import TypeVar

T = TypeVar("T")
print(T.__name__)
print(T.__bound__ is None, T.__constraints__ == ())
try:
    isinstance(5, T)
except TypeError:
    print("T cannot be used as an isinstance class")
```

Expected output:

```text
T
True True
T cannot be used as an isinstance class
```

This deliberately uses an invalid runtime check inside a controlled exception handler; keep it outside the strict passing fixture. Do not call `T()` to construct a value. When a component needs a runtime constructor, pass an actual class or factory explicitly and document the constructor contract. Type-variable metadata is not evidence of the type of a particular value.

## 4. How static inference works

### 4.1 Follow the input and output relationships

A useful simplified model is constraint solving: the checker gathers information from annotated inputs, inferred expressions and expected context, then chooses types that satisfy the signature. It may use a common supertype, a union or context-dependent solution; exact choices can differ between tools. Do not assume `T` always denotes the exact concrete runtime type or that repeated `T` automatically rejects every mixed-type call.

For `first` in D04:

| Argument's static type | Consistent solution | Return type |
|---|---|---|
| `list[int]` | `T = int` | `int` |
| `list[str]` | `T = str` | `str` |
| `list[str \| None]` | `T = str \| None` | `str \| None` |
| typed empty `list[float]` | `T = float` | `float` if it returns normally; here it raises |

A bare `[]` has insufficient element evidence in many contexts; give empty collections explicit annotations. `list[int]` also does not communicate nonemptiness. That condition belongs to the behavioral contract.

### 4.2 Generic identity versus unknown results

**D06 — preserving caller information.**

```python
from typing import Any, TypeVar

T = TypeVar("T")


def untyped_result(value: Any) -> Any:
    return value


def general_result(value: object) -> object:
    return value


def identity(value: T) -> T:
    return value


print(identity("model-a").upper())
print(identity(7) + 1)
print(untyped_result("model-a"), general_result(7))
```

Expected output:

```text
MODEL-A
8
model-a 7
```

All three functions return their argument at runtime, but the static guarantees differ. `untyped_result(7).upper()` may slip through a checker and fail at runtime. `general_result("model-a").upper()` is not justified by its return annotation without further refinement. `identity("model-a")` preserves the known string-compatible result, so the checker can allow `.upper()`; `identity(7).upper()` should be rejected. Use `Any` only where justified by a boundary or a legacy dependency; M11.08 develops that policy. Do not add a TypeVar that occurs only once in an ordinary parameter when it expresses no useful relationship.

### 4.3 Scope: function-local relationship, class-wide relationship

With traditional syntax, a module-level `T` can appear in several generic functions. Each function can infer it independently at a call. In `class Box(Generic[T])`, that parameter is bound to the class's specialization, so methods using it must agree with that specialization. A method can introduce a separate type variable when its input/output relationship is independent of the class. Avoid name collisions; a type variable used in an annotation must have an appropriate binding context.

### 4.4 Reading and writing collections

If a function only reads and indexes a collection, `Sequence[T]` can accept compatible lists and tuples without promising that mutation is available. If it only iterates, consider `Iterable[T]` (M12 covers consumption and ownership). If it must append or modify a list, use `list[T]` or the appropriate mutable interface. A read-only interface is a restriction on available operations, not a guarantee that the underlying object cannot be mutated elsewhere. Mutable generic types are generally invariant; see M11.11 for the formal rules. In particular, do not assume `list[str]` can be assigned to `list[object]` just because `str` is compatible with `object`.

## 5. Generic functions for collection processing

### 5.1 Nullable generic results

**D07 — an alternate contract for an empty sequence.**

```python
from collections.abc import Sequence
from typing import TypeVar

T = TypeVar("T")


def first_or_none(items: Sequence[T]) -> T | None:
    if not items:
        return None
    return items[0]


names: tuple[str, ...] = ("train", "test")
empty: list[str] = []
for result in (first_or_none(names), first_or_none(empty)):
    print("missing" if result is None else result.upper())
```

Expected output:

```text
TRAIN
missing
```

The caller must handle the `None` branch. If `T` already includes `None`, this interface cannot distinguish an actual first element of `None` from absence. If the distinction matters, choose an exception or an explicit result model (later lessons). Do not use `if not result` to test absence: zero, false and empty strings may be valid values.

### 5.2 Multiple independent type variables

**D08 — dictionary lookup and a fallback of the same value type.**

```python
from collections.abc import Mapping
from typing import TypeVar

K = TypeVar("K")
V = TypeVar("V")


def lookup(mapping: Mapping[K, V], key: K, default: V) -> V:
    return mapping.get(key, default)


counts: dict[str, int] = {"A": 2}
labels: dict[int, str] = {1: "ready"}
print(lookup(counts, "A", 0), lookup(counts, "Z", 0))
print(lookup(labels, 1, "unknown"))
```

Expected output:

```text
2 0
ready
```

`K` relates the key to the mapping's key type, and `V` relates values, fallback and return. They are not required to be the same type. A checker may infer a wider compatible `V` for mixed fallback values depending on context, so this is not a guarantee that runtime value classes match exactly. A mapping's actual key operations require appropriate hash/equality behavior for its implementation; the static contract here is about the interface, not a full runtime invariant. Use a dictionary explicitly when that is part of the design.

### 5.3 Transformations preserving shape and element type

**D09 — batching a sequence into new lists.**

```python
from collections.abc import Sequence
from typing import TypeVar

T = TypeVar("T")


def batches(items: Sequence[T], size: int) -> list[list[T]]:
    if type(size) is not int or size <= 0:
        raise ValueError("size must be a positive built-in int")
    return [list(items[i:i + size]) for i in range(0, len(items), size)]


print(batches([1, 2, 3, 4, 5], 2))
print(batches(("a", "b", "c"), 2))
print(batches([], 3))
try:
    batches([1], 0)
except ValueError as exc:
    print(exc)
```

Expected output:

```text
[[1, 2], [3, 4], [5]]
[['a', 'b'], ['c']]
[]
size must be a positive built-in int
```

For a built-in list or tuple of length 5 and size 2, the start indices are 0, 2, 4; the final slice is shorter. The result contains new outer and inner list containers, but element references are shared (shallow copying). Mutating an inner mutable element can affect the source. The generic annotation does not promise immutability or ownership. For ordinary list/tuple input with constant-time element access and ordinary slicing, total copied references are O(n), output memory is O(n + ceil(n/size)), and temporary slice storage is O(min(n,size)); arbitrary `Sequence` implementations may have different costs. Streaming and lazy batching belong to M12, rather than assuming this eagerly materialized function is memory-bounded.

`size` is validated explicitly. The exact built-in integer policy intentionally excludes `bool` and integer subclasses; this is a teaching contract, not a universal rule. A checker treats `bool` as a subtype of `int` and does not enforce this policy. Validate external inputs before they become trusted typed data.

## 6. Generic classes using Generic[T]

### 6.1 A typed container that owns one value

A generic function relates one call's input/output. A generic class relates several fields and methods for the lifetime of an instance. A `Box[int]` is intended to store and return integers, while `Box[str]` is intended to store and return strings. We need not implement the container twice.

**D10 — generic class with independent object state.**

```python
from typing import Generic, TypeVar

T = TypeVar("T")


class Box(Generic[T]):
    def __init__(self, value: T) -> None:
        self._value: T = value

    def get(self) -> T:
        return self._value

    def set(self, value: T) -> None:
        self._value = value


count = Box[int](3)
label: Box[str] = Box("ready")
count.set(8)
print(count.get(), label.get())
print(type(count) is Box, type(label) is Box)
```

Expected output:

```text
8 ready
True True
```

`Generic[T]` declares a parameterized class to the typing system. `Box[int](3)` expresses an explicit specialization; `Box("ready")` can infer a specialization from its initializer and the assignment context. A checker should reject `count.set("bad")`. Python ordinarily executes it anyway because `set` merely assigns an object reference. A generic class is not a validator.

```text
Static contract                        Runtime state after count.set(8)
count : Box[int] ────────────────► Box instance A ── _value ──► int 8
label : Box[str] ────────────────► Box instance B ── _value ──► str "ready"
                                    both instances use Box methods
```

Because `Box` accepts and returns `T`, treating a `Box[int]` as `Box[object]` would allow a caller to insert a string and break the original contract. Traditional generic classes are invariant by default unless variance is explicitly specified or inferred using supported mechanisms. Do not bypass this using casts. Full variance reasoning comes in M11.11.

### 6.2 Type erasure and introspection limits

**D11 — intentional runtime violation, not a passing checker example.**

```python
from typing import Generic, TypeVar, get_args, get_origin

T = TypeVar("T")


class Box(Generic[T]):
    def __init__(self, value: T) -> None:
        self.value = value


box = Box[int](4)
print(get_origin(Box[int]) is Box, get_args(Box[int]) == (int,))
box.value = "wrong"  # intentional static violation
print(type(box).__name__, box.value)
```

Expected output:

```text
True True
Box wrong
```

The parameterized expression retains metadata while instances normally have the original class at runtime. This is often called type erasure of generic instance types. Some generic instances may expose metadata such as `__orig_class__`, but it is not reliably available for every construction path or during initialization and is not a trustworthy validator. Do not implement a security boundary using it. `isinstance(box, Box)` checks the ordinary class; do not use `isinstance(box, Box[int])` for an element check.

### 6.3 A two-parameter in-memory repository

**D12 — typed storage and missing-key policy.**

```python
from collections.abc import Hashable
from typing import Generic, TypeVar

K = TypeVar("K", bound=Hashable)
V = TypeVar("V")


class MemoryStore(Generic[K, V]):
    def __init__(self) -> None:
        self._items: dict[K, V] = {}

    def put(self, key: K, value: V) -> None:
        self._items[key] = value

    def get(self, key: K) -> V:
        return self._items[key]


store = MemoryStore[str, int]()
store.put("A", 4)
print(store.get("A"))
try:
    store.get("missing")
except KeyError:
    print("missing key")
```

Expected output:

```text
4
missing key
```

`K` and `V` model the key and value independently; explicitly specialize the empty store because its constructor arguments give no type evidence. `Hashable` expresses an intended key capability. It does not guarantee correct or stable hashing, and a composite key may still raise a runtime error. Actual dictionary access enforces runtime hashing; M13 covers hash contracts. `put` intentionally overwrites existing keys. `get` raises `KeyError` for absent keys, preserving the distinction between absence and an actual stored `None`. Each instance owns a separate dictionary; values are references, not deep copies. This is a small teaching component, not a persistent or concurrent production repository. For typical dictionary keys, lookup and insertion are expected/amortized O(1) excluding key hash/equality cost, with worst-case degradation and O(n) storage. Do not promise constant time in every case.

## 7. Bounds, constraints and permissible operations

### 7.1 An unconstrained TypeVar is not permission to do everything

A generic function must behave correctly for every type covered by its contract. Returning an argument, storing it and exchanging references require no specialized operation. Calling `.upper()` assumes a text operation; multiplying two arbitrary objects assumes numeric behavior. An unconstrained `T` does not provide either guarantee. If an operation requires a capability, either use a concrete type, restrict the type variable, or later use an appropriate protocol.

### 7.2 Upper bounds: preserve a compatible subtype

An upper bound tells a checker that the type substituted for `T` must be assignable to a specified type. It is not a limit on a numeric value. `bound=ModelConfig` means a compatible type, not a maximum batch size. The checker can use the bound's known operations in the function body, while retaining a more specific input type in the return type when the call permits it.

**D13 — bounded type variable and subtype preservation.**

```python
from typing import TypeVar


class ModelConfig:
    def __init__(self, name: str) -> None:
        self.name = name


class GPUConfig(ModelConfig):
    def __init__(self, name: str, device: str) -> None:
        super().__init__(name)
        self.device = device


C = TypeVar("C", bound=ModelConfig)


def require_name(config: C) -> C:
    if not config.name.strip():
        raise ValueError("model name is empty")
    return config


cfg = GPUConfig("demo-model", "cuda:0")
verified = require_name(cfg)
print(verified.name, verified.device)
print(verified is cfg)
```

Expected output:

```text
demo-model cuda:0
True
```

The code does not access a GPU or call a model. The string `cuda:0` is only synthetic configuration data. Because `C` is bounded by `ModelConfig`, the implementation can read `name`. The return expression returns the actual object. At the call site, a checker can preserve `GPUConfig`, which has `device`. An annotation `def require_name(config: ModelConfig) -> ModelConfig` would not communicate that precise return relationship. The explicit name check validates one business condition, not the device or model; it does not validate the input type itself. A caller from untyped code could still pass an incompatible object.

A bounded function cannot create an arbitrary subtype simply by constructing the bound class. For example, returning `ModelConfig("replacement")` would violate `-> C` for a `GPUConfig` call. Similarly, `S = TypeVar("S", bound=str)` permits string-compatible operations, but `return value.upper()` generally returns `str`, not an arbitrary subclass `S`. Return `str` if the operation loses the subtype.

### 7.3 Constraints: choose from listed alternatives

A constrained variable requires a consistent choice from two or more explicitly listed types. For text and bytes, the available operation `+` is supported for matching pairs, but not for a text/bytes mixture.

**D14 — constrained text or bytes concatenation.**

```python
from typing import TypeVar

Text = TypeVar("Text", str, bytes)


def join_pair(left: Text, right: Text) -> Text:
    return left + right


class TaggedText(str):
    pass


print(join_pair("model-", "a"))
print(join_pair(b"ab", b"cd"))
combined = join_pair(TaggedText("a"), TaggedText("b"))
print(combined, type(combined).__name__)
```

Expected output:

```text
model-a
b'abcd'
ab str
```

Static predictions: two `str` arguments yield `str`; two `bytes` arguments yield `bytes`; a `TaggedText` subtype is promoted to the matching constraint `str`. The checker rejects `join_pair("a", b"b")` because no single listed choice satisfies both parameters. At runtime ordinary `+` raises `TypeError` for that mixture. No checker is needed for the runtime error, and no runtime check is inserted by `TypeVar`.

Do not mistake `Text = TypeVar("Text", str, bytes)` for `Text = str | bytes`. In an ordinary union-annotated signature, each argument is allowed to be either member independently, so the implementation must handle mixed combinations or narrow them explicitly. Constraints are useful when one listed family must be selected consistently across positions. Subclasses can be promoted to a listed base, not necessarily preserved. Do not mix a bound and constraints on the same TypeVar, or declare a single positional constraint; use a bound for a one-type restriction.

### 7.4 Comparison and decision framework

| Form | Main purpose | Typical result contract | Important limitation |
|---|---|---|---|
| `T = TypeVar("T")` | Relate types without requiring special operations | Inferred compatible type | No arbitrary type-specific operations |
| `C = TypeVar("C", bound=ModelConfig)` | Require an interface/base and preserve compatible subtype | Can retain a specific subtype | Cannot manufacture arbitrary subtype |
| `Text = TypeVar("Text", str, bytes)` | Require one of a finite set of choices across positions | One listed constraint | Subtypes may be promoted to a listed base |
| `str \| bytes` | Express alternatives at each position | Union unless narrowed | Does not correlate separate arguments |
| `ModelConfig` | Require base interface only | Concrete base annotation | No subtype-specific output promise |

With multiple arguments, a bound does not always require the inputs to share their exact runtime class: the checker may find a common compatible type. For operations that genuinely require equal runtime classes, express and test that runtime rule separately. Avoid using overly broad bounds simply to silence diagnostics.

## 8. Generic aliases and design choices

### 8.1 Reusable parameterized type expressions

**D15 — a traditional generic alias.**

```python
from typing import TypeAlias, TypeVar

T = TypeVar("T")
Pair: TypeAlias = tuple[T, T]


def duplicate(value: T) -> Pair[T]:
    return value, value


numbers: Pair[int] = duplicate(3)
labels: Pair[str] = duplicate("ok")
print(numbers, labels)
mutable: list[int] = [1]
left, right = duplicate(mutable)
left.append(2)
print(right, left is right)
```

Expected output:

```text
(3, 3) ('ok', 'ok')
[1, 2] True
```

`Pair[T]` is equivalent to the corresponding tuple type; `Pair[int]` means `tuple[int, int]`. It does not create a tuple subclass or clone the elements. The two tuple positions deliberately reference the same mutable object. The alias and type variable do not specify independent ownership; document this behavior in the API. A bare generic alias can lose its element information, often by defaulting to `Any` when no type-parameter default is available. Always supply arguments at public boundaries unless an intentional default is specified and supported.

### 8.2 Select the simplest useful abstraction

Start from the requirement, not the generic syntax. Ask whether different callers require different types, whether the return type or stored state must preserve a relationship, and whether operations work for all admitted types. Prefer `def count_items(items: Sequence[object]) -> int` over an unconstrained type variable used only in the input when counting is the only responsibility. Prefer `list[float]` for a score-normalization function that deliberately always produces floats. Use `TypeVar` for genuinely reusable contracts such as selecting or batching typed records. If a reusable container duplicates ordinary list or dict behavior without adding a meaningful contract, use the built-in collection.

A generic alias is useful for a long repeated representation; a generic class is useful when multiple methods share state and invariants. A protocol is useful when a caller needs interchangeable behavior independent of concrete implementation; defer protocol design to M11.06. Do not create a generic repository abstraction merely to make a small one-off script look like an enterprise application.

## 9. Version compatibility and development environment

| Feature | Standard availability | Recommendation |
|---|---|---|
| `typing.TypeVar`, `typing.Generic` | Python 3.5+ | Core traditional syntax used here |
| Built-in `list[T]`, `dict[K, V]`, subscriptable collection ABCs | Python 3.9+ for ordinary runtime expressions | Prefer modern collection forms on baseline |
| `typing.TypeAlias` | Python 3.10+ | Explicit traditional alias; implicit aliases work earlier |
| `T \| None` | Python 3.10+ for ordinary runtime expressions | Use on baseline; older compatibility may require `Optional[T]` |
| `type Pair[T] = ...`, `def f[T]`, `class Box[T]` | Python 3.12+ | Preview only; M11.05 teaches it |
| `TypeVar(..., default=...)` | Python 3.13+ | Advanced compatibility awareness; not required here |

Python 3.13 is the curriculum baseline, not a claim that a particular patch is the latest or recommended security release. Use a supported patch and record the actual version. For older supported projects, consult their compatibility policy. `typing_extensions` can backport some typing APIs but cannot make an old interpreter parse new syntax. A checker must also support the feature and target version. Deferred annotation evaluation does not make every ordinary runtime expression compatible with older versions. In particular, type-alias right-hand expressions are ordinary assignments in traditional syntax.

The runtime does not automatically specialize function execution based on type arguments. The Python typing specification defines static rules, the language/library docs define runtime behavior, and checker documentation describes a particular tool's analysis and diagnostics. Treat them as different sources of guarantees.

## 10. Guided practical lab G01 — Typed selection and batching toolkit

### 10.1 Problem, goals and contracts

**Difficulty:** Intermediate within Module 11; **prerequisites:** Sections 1–9, M11.01, M10 class basics and M09 test basics. **Purpose:** Refactor a synthetic data-ingestion helper into a reusable generic toolkit without weakening static contracts or assuming annotations validate data. **Tools:** CPython 3.13, standard library `unittest` and `typing`, and one compatible static checker. Use mypy for the common reproducible exercise; Pyright may be used for comparison if authorized, with its own configuration and evidence. No external APIs, databases, GPUs or real datasets.

The toolkit is intentionally local and has three operations: select first element, partition a sequence into batches, and hold one replaceable value in a box. It also contains a bounded configuration check and constrained pair concatenation as checker exercises. This is not a production ingestion service.

| Operation | Input contract | Result / failure contract |
|---|---|---|
| `first(items)` | Trusted `Sequence[T]`, nonempty | First existing element, same reference; empty raises `ValueError` |
| `batches(items, size)` | Trusted `Sequence[T]`, exact positive built-in int size | New outer and inner lists, order preserved, no dropped/duplicated elements, last batch may be short; empty returns `[]`; invalid size raises `ValueError` |
| `Box[T]` | Value compatible with chosen `T` | Independent instance state; `get` returns current value; `set` replaces reference |
| `require_name(config)` | Trusted `ModelConfig` or compatible subtype | Same object if nonblank name; blank raises `ValueError` |
| `join_pair(left, right)` | Same listed family `str` or `bytes` | Concatenation result of that family |

`Sequence` inputs must obey their normal indexing/slicing behavior. Strings also satisfy `Sequence[str]`; callers should wrap a complete string in a list if they want it treated as one record. The toolkit does not validate arbitrary external sequence elements or enforce `Box`'s specialization at runtime. The size rule is explicit; the checker cannot express its full semantic restriction. Use at most 100 synthetic items and no concurrent mutation. If you need stronger isolation or runtime validation, design that boundary in M11.09, not by casting.

### 10.2 Setup and execution boundaries

Create a new, disposable folder outside the canonical curriculum tree. These files are temporary exercise files, not additions to the roadmap. Use a normal user account, not elevated permissions. Confirm that the current directory is the intended exercise folder before creating files. Keep it free of credentials, personal data and downloaded executable examples. Do not run code from a third party without reviewing it. No network is needed for runtime examples or unit tests.

Run `python --version` (Windows: use your configured `py -3.13` launcher if required), create a virtual environment with `python -m venv .venv`, and activate it using the procedure from M08: POSIX shells use `source .venv/bin/activate`, PowerShell uses `.venv\Scripts\Activate.ps1` if allowed by local policy, or invoke the environment's Python directly. Do not weaken system execution policies merely for activation. Confirm `python -m pip --version` points into the environment. Run without `-O` so demonstration assertions are not removed.

For checker work only, use an authorized trusted package source. The prior lesson uses the instructional pin `mypy==1.15.0`; keep it for this exercise when approved, not as a current-version/security recommendation. If organizational policy requires another version, record the difference and independently revalidate the expected diagnostics. Install only after checking package provenance and compatibility. The command below downloads and installs code from the configured package index; it requires network access and permission. Stop if the index, package or certificate verification is unexpected. Prefer a vetted offline wheelhouse when available. Do not disable TLS or run arbitrary setup commands. If unavailable, continue with runtime work and record static mastery as pending.

```bash
python -m pip install --only-binary=:all: "mypy==1.15.0"
python -m mypy --version
python -m pip freeze
```

Record Python version, OS, checker version, dependencies, configuration and command output. Pin transitive dependencies in a reviewed lockfile if incorporating the exercise into a reproducible repository later (M08/M22). The pin above alone is not a complete lock. Limit local exercises to small fixtures; stop unexpected hangs rather than increasing resources. Use the same interpreter for all lab commands.

```text
Temporary exercise folder (not a curriculum-tree change)
  generic_toolkit.py       implementation
  test_generic_toolkit.py  independent runtime assertions
  positive.py              valid static fixture; also runnable
  negative.py              intentional static errors; do not execute as a program
  inference.py             checker-only assert_type/reveal_type fixture
```

### 10.3 Implement the typed core

Before copying the worked code, write pseudocode and a table of expected results. Preserve `T` across the collection operations and `Box`; do not use `Any`, `cast` or ignores. The following is the guided reference implementation for the lab, not the solution to the independent exercises.

**G01-A — `generic_toolkit.py` (implementation).**

```python
from collections.abc import Sequence
from typing import Generic, TypeVar

T = TypeVar("T")
Text = TypeVar("Text", str, bytes)


def first(items: Sequence[T]) -> T:
    if not items:
        raise ValueError("first requires a nonempty sequence")
    return items[0]


def batches(items: Sequence[T], size: int) -> list[list[T]]:
    if type(size) is not int or size <= 0:
        raise ValueError("size must be a positive built-in int")
    return [list(items[i:i + size]) for i in range(0, len(items), size)]


class Box(Generic[T]):
    def __init__(self, value: T) -> None:
        self._value: T = value

    def get(self) -> T:
        return self._value

    def set(self, value: T) -> None:
        self._value = value


class ModelConfig:
    def __init__(self, name: str) -> None:
        self.name = name


class GPUConfig(ModelConfig):
    def __init__(self, name: str, device: str) -> None:
        super().__init__(name)
        self.device = device


C = TypeVar("C", bound=ModelConfig)


def require_name(config: C) -> C:
    if not config.name.strip():
        raise ValueError("model name is empty")
    return config


def join_pair(left: Text, right: Text) -> Text:
    return left + right
```

Trace the call `batches(["a", "b", "c"], 2)`: length = 3; starts = 0 and 2; slices = `['a', 'b']` and `['c']`; two independent list containers are created. Trace `Box(3)` then `set(5)`: the object stays the same, the value reference is replaced. Trace `require_name(GPUConfig(...))`: the name is checked and the same subclass instance is returned. Draw these on paper and predict what the caller can safely access.

### 10.4 Positive, negative and inference fixtures

**G01-B — `positive.py` (must pass strict static checking).**

```python
from generic_toolkit import Box, GPUConfig, batches, first, join_pair, require_name

names: list[str] = ["a", "b"]
score: int = first([3, 4])
name: str = first(names)
chunks: list[list[str]] = batches(names, 1)
box: Box[int] = Box(3)
box.set(9)
number: int = box.get()
config: GPUConfig = require_name(GPUConfig("demo", "cpu"))
label: str = join_pair("a", "b")
payload: bytes = join_pair(b"a", b"b")
print(score, name, chunks, number, config.device, label, payload)
```

Expected runtime output:

```text
3 a [['a'], ['b']] 9 cpu ab b'ab'
```

**G01-C — `negative.py` (intentionally invalid; checker only).**

```python
from generic_toolkit import Box, batches, first, join_pair, require_name

names: list[str] = ["a", "b"]
wrong_first: int = first(names)                # N01 wrong return assignment
wrong_chunks: list[list[int]] = batches(names, 1)  # N02 incompatible elements
box = Box[int](3)
box.set("bad")                                # N03 wrong stored type
wrong_box: Box[object] = box                  # N04 unsafe mutable specialization
require_name("not a config")                   # N05 bound violation
join_pair("text", b"bytes")                   # N06 constraint violation
batches(names, "2")                           # N07 wrong size type
```

Expected: checker exits nonzero, rejecting each of the seven marked statements for the specified reason. Actual error wording and codes vary by version; a contextual inference conflict may be reported at an argument rather than the assignment. Do not run this file or add it to a passing test collection. Verify every line and not just an exit code; a missing import, syntax error or unrelated configuration failure is not evidence of correct type enforcement. If several errors interact, temporarily isolate each marked statement with its required setup and run again. Restore the complete fixture afterwards.

**G01-D — `inference.py` (checker only).**

```python
from typing import assert_type, reveal_type
from generic_toolkit import Box, GPUConfig, batches, first, join_pair, require_name

names: list[str] = ["train", "test"]
assert_type(first(names), str)
assert_type(first([1, 2]), int)
assert_type(batches(names, 1), list[list[str]])
assert_type(Box(1).get(), int)
assert_type(require_name(GPUConfig("demo", "cpu")), GPUConfig)
assert_type(join_pair("a", "b"), str)
assert_type(join_pair(b"a", b"b"), bytes)
reveal_type(first(names))
```

Seven `assert_type` statements should be accepted by the configured checker, and the revealed type should correspond to `str`. `typing.assert_type` and `typing.reveal_type` are standard from Python 3.11; at runtime the former returns its argument and the latter reports its runtime type, so executing this file cannot prove static inference. Keep the checker run separate from runtime execution.

```bash
python positive.py
python -m mypy --strict --python-version 3.13 generic_toolkit.py positive.py
python -m mypy --strict --python-version 3.13 inference.py
python -m mypy --strict --python-version 3.13 negative.py
```

Use an isolated folder with no inherited project-specific checker configuration (or record it explicitly). If the checker fails to resolve imports or reports missing tool/dependencies, repair the environment first. Never treat predicted diagnostics as observed. No broad ignores or weakening annotations to make the negative fixture pass. M11.08 covers systematic diagnostic resolution in more depth.

## 11. Runtime tests, controlled defects and review

### 11.1 Build the test oracle from requirements

Static success does not verify nonempty handling, output order, identity, isolation, semantic size constraints or runtime failures. Use independent expected values. Do not compute the expected result using the same batching algorithm under test; both can share the same bug. The following table is the acceptance oracle.

| ID | Case | Expected |
|---|---|---|
| G01-01 | first `[0, 4]`, tuple of strings, empty list | `0`, first string, `ValueError` |
| G01-02 | batches `[1,2,3,4,5]`, size 2 | `[[1,2],[3,4],[5]]` |
| G01-03 | empty, exact divisor, oversized batch | `[]`, exact groups, one group |
| G01-04 | size 0, negative, True, False, int subclass | `ValueError` for each |
| G01-05 | two boxes; update first | second unchanged |
| G01-06 | mutate a returned batch container | source list unchanged; nested element reference still shared |
| G01-07 | valid subclass name, blank name | same subclass instance; blank rejected |
| G01-08 | matching text and bytes | exact expected results |
| G01-09 | external wrong-typed size | explicit `ValueError` (runtime-only fixture below) |

**G01-E — `test_generic_toolkit.py` (runtime tests; strict core check intentionally excludes this test module because of its runtime-only wrong-type case).**

```python
import unittest
from generic_toolkit import Box, GPUConfig, batches, first, join_pair, require_name


class DerivedInt(int):
    pass


class ToolkitTests(unittest.TestCase):
    def test_first(self) -> None:
        self.assertEqual(first([0, 4]), 0)
        self.assertEqual(first(("train", "test")), "train")
        empty: list[int] = []
        with self.assertRaises(ValueError):
            first(empty)

    def test_partial_batch(self) -> None:
        self.assertEqual(batches([1, 2, 3, 4, 5], 2), [[1, 2], [3, 4], [5]])

    def test_batch_boundaries(self) -> None:
        empty: list[int] = []
        self.assertEqual(batches(empty, 3), [])
        self.assertEqual(batches([1, 2, 3, 4], 2), [[1, 2], [3, 4]])
        self.assertEqual(batches([1, 2], 9), [[1, 2]])

    def test_invalid_sizes(self) -> None:
        for size in (0, -1, True, False, DerivedInt(2)):
            with self.subTest(size=size), self.assertRaises(ValueError):
                batches([1, 2], size)

    def test_box_independence(self) -> None:
        a, b = Box(1), Box(2)
        a.set(0)
        self.assertEqual(a.get(), 0)
        self.assertEqual(b.get(), 2)

    def test_shallow_ownership(self) -> None:
        source = [[1], [2]]
        result = batches(source, 1)
        self.assertIs(result[0][0], source[0])
        result[0].append([3])
        self.assertEqual(source, [[1], [2]])
        result[0][0].append(4)
        self.assertEqual(source, [[1, 4], [2]])

    def test_bound_identity_and_blank(self) -> None:
        config = GPUConfig("demo", "cpu")
        self.assertIs(require_name(config), config)
        with self.assertRaises(ValueError):
            require_name(GPUConfig("  ", "cpu"))

    def test_constrained_pair(self) -> None:
        self.assertEqual(join_pair("a", "b"), "ab")
        self.assertEqual(join_pair(b"a", b"b"), b"ab")

    def test_wrong_runtime_size(self) -> None:
        # Deliberate wrong-typed call simulates an untyped caller.
        with self.assertRaises(ValueError):
            batches([1, 2], "2")


if __name__ == "__main__":
    unittest.main()
```

`test_wrong_runtime_size` intentionally violates the static signature to establish an independent boundary observation. Do not silence its diagnostic; keep runtime-negative test code outside the strict core fixture. `test_invalid_sizes` demonstrates a distinction between a static integer-compatible value and the exact built-in-int domain policy. `unittest` assertions test behavior; they are not external-input checks.

```bash
python -m unittest -v test_generic_toolkit
```

Expected: nine tests pass. These examples are bounded demonstrations, not exhaustive proof. The expected output is a target to compare with your observed evidence.

### 11.2 Introduce defects deliberately, then restore

Save the clean implementation or commit it in a disposable local repository. Keep the tests unchanged. Introduce exactly one defect at a time:

1. Change the batch range's stop from `len(items)` to `(len(items) // size) * size`. Predict that the partial-batch test will detect the lost final item, and oversized batch will also fail. Run the full suite, record the specific failures, and restore the original.
2. Replace `type(size) is not int` with `not isinstance(size, int)`. Predict that `True` and the integer subclass may now pass the incorrect guard; the invalid-size test should detect this. Run and record, restore, and rerun all tests.
3. Optional checker exercise: change `first`'s return annotation to `object` without altering the implementation. Predict that a caller expecting `int` or `str` loses the guarantee, while many runtime tests still pass. Run the positive checker fixture if installed; restore.

Do not edit the tests, weaken the expected values, or add blanket suppressions to make the mutated version pass. If a mutant passes unexpectedly, analyze the test oracle before changing production logic. These controlled defects affect only synthetic files and should be restored before other work.

### 11.3 Debugging and code review

Trace the first bad result from input to output, not just the final error. Inspect the static type at the failing call, the generic declaration and the return contract. If runtime failure is involved, inspect actual values and their types, keeping synthetic data only. Distinguish incorrect inference, an invalid generic relationship and a business invariant failure.

| Symptom | Likely cause | Correction |
|---|---|---|
| `Type variable ... is unbound` or related diagnostic | Type variable used outside a generic binding context | Put it in the signature or appropriate generic class; use a concrete type otherwise |
| Need annotation for empty `Box`/store | Insufficient evidence to infer parameter | Specialize explicitly or annotate target |
| Return type incompatible with `T` | Implementation changes concrete type or constructs bound base | Return the actual type guaranteed, or redesign |
| Wrong list/box specialization | Mutation would violate caller's original type | Preserve specialization; choose read-only interface where appropriate |
| Cannot add arbitrary `T` | Type variable lacks operation guarantee | Choose a concrete type, bound, constraints or later a protocol |
| `isinstance` with parameterized generic raises | Runtime check misuses static generic expression | Validate outer type and values explicitly |
| Strict checker exits successfully despite bad code | Fixture omitted, Any leaked or incorrect setup | Inspect actual invocation and source; restore precise annotations; test negative cases |

Review the code for the minimal abstraction needed, class state ownership, documented errors and the accuracy of each return relationship. Confirm that changing the type signature did not change observable runtime behavior except for explicit documented validation. The lesson is not a substitute for M16 software design or M20 test architecture.

### 11.4 Evidence and acceptance for guided lab

Submit the five temporary source files, test plan, actual version and dependency record, exact commands and exit statuses, outputs and specific expected-vs-observed diagnostics, two mutation/restoration results, and a short design note. Record the input assumptions, chosen exact-int rule, shallow-reference policy, error policy, and one rejected alternative (e.g., `Any`). Save evidence locally; remove unnecessary environment caches using your normal file manager only after confirming the disposable folder. Do not delete system directories or the curriculum itself. If the checker is unavailable, mark G01 static criteria blocked; do not substitute runtime success.

## 12. Independent implementation exercises

Attempt these after the guided lab. The hints are graduated; read only the first hint initially. Do not consult complete AI solutions. All exercises use the same Python 3.13 environment, local synthetic data, standard library, strict checker for positive/negative fixtures, and `unittest` or equivalent. Save your initial design, then implement and test. Limit each example to 100 elements, use no secrets, network or external services, and clean up only your own disposable files. Define failure policies before coding. Each exercise is linked to this lesson, not a new project-tree entry. Exact expected static diagnostics are predictions until executed in your environment.

### I01 — Last observation (foundational)

**Goal:** Preserve element type while handling an empty collection without ambiguity about the API. Implement a generic `last` function taking a `Sequence[T]` and returning the last existing element. It must raise `ValueError` on empty input; `None` is allowed as an element, and a stored `None` must be returned normally. Use no mutation or copying. The operation should use one index access after a length/truth check; typical list/tuple cost O(1) and constant extra memory, custom sequence costs may differ.

| Input | Expected |
|---|---|
| `[3, 5]` | `5` |
| `("train", "test")` | `"test"` |
| `[0]` | `0` |
| `[None]` | `None`, no exception |
| `[]` annotated as `list[int]` | `ValueError` |

**Plan:** Describe the type relationship and empty policy, implement, then test boundary, normal and failure cases. Hints: (1) what is the last legal index? (2) bind a type variable in both input and output; (3) an explicit emptiness branch separates absence from stored values. Negative fixture: assign the result of `last` on a typed string list to an `int`; positive fixtures should include ints and strings. Invalid outer data is outside the trusted-sequence contract; do not imply arbitrary objects are validated. Deliver code, tests, inference/negative output, complexity explanation and a one-minute independent defense. Accept only if all expected runtime results, static rejections and no-mutation assertions hold.

### I02 — Generic typed lookup registry (intermediate)

**Goal:** Implement a `Registry[K, V]` for synthetic dataset IDs and score records. Use a hashable-key bound (or explain an equivalent narrower type), an independently typed value, and a separate dictionary for each instance. Methods: `add(key, value)` rejects duplicate keys with `ValueError`; `get(key)` returns stored value or raises `KeyError`; `contains(key)` returns `bool`. A stored `None` must not be mistaken for a missing entry. No implicit coercion or mutation of supplied values. Use a named alias for one concrete specialization's record type (e.g., `dict[str, float]`). Keep classes generic; do not copy a complete implementation from D12, which uses different overwrite semantics.

| Scenario | Expected |
|---|---|
| Add `"dataset-a"` with `{"accuracy": 0.9}` | Exact value returned |
| Add same key again | `ValueError`; original value unchanged |
| Query missing key | `KeyError`; contains is false |
| A `Registry[str, int \| None]` stores `None` | contains true; get returns `None` |
| Add to one of two registries | Other registry unaffected |

**Implementation plan:** Draw the object/reference diagram, define key and value policies, implement minimal methods, then test. Hints: (1) check membership before writing; (2) `K` and `V` bind different dimensions; (3) the return contract of `get` is `V`, not always a nullable union. The static bound does not certify hash behavior; invalid external keys need validation outside this trusted component, and runtime dictionary failures must not be hidden. Document expected/amortized lookup cost and O(n) references, with hash/equality assumptions. Create positive and negative fixtures for wrong key/value and wrong returned assignment. Acceptance: all scenarios pass; unchanged state after rejected duplicates; intended static errors occur; no Any/casts; explain when a plain dictionary would be sufficient. Deliver source, tests, evidence and a short architecture decision record (ADR).

### I03 — Generic subtype and constrained text processing (challenging)

**Goal:** Implement two small functions. First, create a base `DatasetConfig` with a string identifier and a derived class with a synthetic local format field. Implement `ensure_identifier(config: D) -> D` with a bounded type variable. Reject blank/whitespace-only identifiers; return the same instance unchanged. Second, implement `repeat_pair(value: Text, separator: Text) -> Text` for text and bytes, yielding value + separator + value; enforce the relationship statically with constraints. Do not use runtime model services. Use same-family built-in operations; mixed runtime families are outside the trusted static contract and should fail normally if invoked by untyped code. Explicitly test that failure in a runtime-only fixture, rather than treating a checker as enforcement.

| Case | Expected |
|---|---|
| Valid derived config | Same object, derived field available to checker |
| Blank identifier | `ValueError`, no state change |
| `repeat_pair("a", "-")` | `"a-a"` |
| `repeat_pair(b"a", b"-")` | `b"a-a"` |
| Mixed text and bytes | Static rejection; `TypeError` for the deliberate runtime call |

**Plan:** Design the two distinct relationships, implement, then write independent tests and positive/negative fixtures. Hints: (1) bounds and constraints express different promises; (2) returning a new base object breaks the bounded contract; (3) a union does not force the two input positions to choose the same family. Discuss subclass promotion and why the text implementation should not promise an arbitrary subclass. Time/space for concatenation scales with output length; config validation scales with identifier length; use bounded synthetic strings. Deliver source, class diagram, tests, checker evidence and reasoning. Accept only if the subtype and identity guarantees, invalid-name policy and mixed-family diagnostics are demonstrated and defended without AI.

## 13. Engineering trade-offs, complexity and real applications

### 13.1 How to reason about correctness and cost

Types constrain shapes and permissible operations; they do not express every invariant. For a batch result, require that flattening (conceptually) reproduces the original order, no batch is empty, each length is at most the size, and every element reference belongs to the source at the corresponding position. Test exact outputs and independently count elements. For the in-memory registry, require that adding a duplicate leaves state unchanged. For a `Box`, the invariant is a static value relationship, not runtime type enforcement. Tests must establish state and identity separately from inferred types.

| Operation | Typical runtime time | Extra memory | Assumption |
|---|---|---|---|
| Identity/Box get or set | O(1) | O(1) reference | No copy or validation beyond assignment |
| first on list/tuple | O(1) | O(1) | Constant-time indexing and length |
| batches on list/tuple | O(n) | O(n + ceil(n/size)) output references and containers | Positive size, ordinary slices, shallow copy |
| Dictionary-backed store access | Expected/amortized O(1), worst-case degradation | O(n) total store | Typical hashing; key hash/equality costs separate |
| Concatenation of text/bytes | O(a+b) | O(a+b) result | Ordinary built-in strings/bytes |

These are theoretical estimates under stated assumptions, not measured benchmarks. Type hints are not an optimization switch. Generic reuse may reduce maintenance costs, but performance, CPU, memory and latency require measurement and careful runtime design (M21). Do not use generics to claim lower cloud or model-serving cost without evidence.

### 13.2 Where the concepts transfer

| Engineering area | Example of appropriate use | Boundary that still needs separate verification |
|---|---|---|
| Software/backend engineering | Typed repositories, cached values, request/result wrappers | Request validation, authorization, concurrency, error contracts |
| Data engineering | Generic typed batching of validated rows, named row representations | Schema validation, null policy, missing fields, resource limits |
| DevOps/SRE/platform | Reusable configuration checks preserving config subtype | Config parsing, permissions, safe execution and secrets |
| ML/deep learning | Batch validated dataset records, reuse dataset selection utilities | Tensor shape, dtype, device, label alignment and numerical properties |
| MLOps | Typed metadata and artifact-registry helper contracts | Storage durability, model versioning, concurrency and audit |
| LLM/GenAI/agents | Reusable request/result containers, typed tool-result adapters | Validate tool responses, enforce authorization, handle failures |
| AI infrastructure | Shared typed configuration and job description utilities | Resource availability, scheduling, budgets, actual telemetry |

The code here does not implement these systems. It teaches one mechanism needed inside them. Treat external JSON, environment variables, logs, API responses and model outputs as untrusted values until validated. A generic parameter does not prove they satisfy a declared schema. Type aliases do not protect sensitive IDs, and type introspection is not a security boundary.

### 13.3 AI-assisted coding verification

A coding assistant may generate `first(items: list[Any]) -> Any` to make a checker quiet, silently use `cast(T, ...)`, replace an exact-int guard with a permissive one, or drop a failing test. Reject these changes unless independently justified. Protect your original tests; record their expected values before examining generated code. Inspect the diff for deleted tests, broad ignores, `Any`, unsubstantiated casts, changed error contracts, shared mutable state, and misleading claims of checker success. Run the actual commands and inspect exact diagnostics. Introduce a controlled mutation to check whether tests detect the bug, then restore. Use only synthetic inputs in prompts and never execute unreviewed commands or package installs suggested by generated code.

After each exercise, independently reimplement one function without AI, alter a requirement (for instance, change empty-input policy with explicit tests), and explain the resulting type relationship, runtime behavior and trade-off. If you cannot defend it, repeat the prerequisite rather than asking for an entire solution.

## 14. Common misconceptions and corrective reasoning

| Misconception | Correction |
|---|---|
| An alias creates a new nominal type | Aliases are statically equivalent to the underlying type; use appropriate distinct models when needed |
| TypeVar is the same as Any | TypeVar preserves a relationship; Any can suppress static knowledge |
| T is a runtime class or constructor | It is a typing construct; pass actual runtime factories when needed |
| Two parameters annotated T must have exactly identical runtime types | A checker may choose a compatible supertype or union; no runtime enforcement |
| A bound is a constraint list | Bounds admit compatible subtypes; constraints select a listed type |
| A constrained variable preserves a subclass | It usually promotes a subtype to its matching listed constraint |
| A bounded function can always create the bound and return T | It may violate the caller's more specific subtype |
| A generic class automatically validates its fields | It uses ordinary runtime assignment unless explicit validation is added |
| A read-only Sequence makes the underlying data immutable | It only limits the exposed static operations |
| Typing makes copies independent | Reference sharing and ownership are runtime design decisions |
| All checker success proves correctness | Runtime tests, business validation, input safety and review are independent |

## 15. Knowledge assessment — attempt before reviewing

Answer in your own words; then create a tiny program or static fixture to verify your reasoning. No complete assessment solutions are supplied here. Score yourself only after obtaining feedback and evidence.

1. Why can aliases named `DatasetId` and `JobId` both accept the same string?
2. What is the difference between a module-level `TypeAlias` and a variable annotated `type[str]`?
3. Draw the static and runtime paths of `first([10, 20])`.
4. Explain why `def first(items: list[T]) -> T` is more informative than an `Any` return.
5. What should happen if the list is empty? Why is that separate from `T`?
6. When can a nullable generic return lose the distinction between absence and a valid value?
7. Why does `T` resolve independently across two generic calls but remain consistent across a single `Box[int]`'s methods?
8. Why is `Box[int]` not safely assignable to a mutable `Box[object]`?
9. What happens if untyped code calls `Box[int](3).set("bad")`? What does a checker say?
10. Compare `TypeVar("S", bound=str)` with `TypeVar("S", str, bytes)` for a string subclass. Which return promise is safer when concatenation returns a built-in string?
11. Why may a bound allow two different compatible subclasses in a call rather than requiring exact runtime equality?
12. Explain the role of two type variables in a mapping or registry.
13. What does a parameterized alias inspect at runtime, and why is that not validation?
14. Explain the shallow ownership of a batched list of mutable elements.
15. Which Python versions introduced built-in collection generic expressions, `TypeAlias`, and the `type` statement?
16. Design one negative checker fixture and one runtime boundary test for a function that accepts a positive integer size. Why do both matter?

## 16. Lesson mastery gate, evidence and downstream handoff

This is a proposed lesson-level gate, not a replacement for the approved stage or module gate. All critical items must have evidence. No self-reported percentage substitutes for execution. Reading the file does not demonstrate skill.

| ID | Independent criterion | Required evidence |
|---|---|---|
| L02-01 | Define and use meaningful implicit/explicit aliases | Code and explanation of alias equivalence, one counterexample |
| L02-02 | Explain the static/runtime distinction and generic inference | Trace for two calls; verified `assert_type` fixture |
| L02-03 | Implement generic function including empty-input policy | I01 source, runtime tests and positive/negative checker results |
| L02-04 | Implement generic class with independent state | I02 source, diagram, duplicate/missing-key tests |
| L02-05 | Explain and use bounds vs constraints | I03 tests, subtype inference, invalid-call diagnostics |
| L02-06 | Preserve shallow ownership and type relationships | G01 exact outputs and reference tests; documented limitations |
| L02-07 | Separate passing and failing checker fixtures | Actual versions, commands, exit statuses and line-level results |
| L02-08 | Detect defects and restore working state | Two controlled mutation failures and restored passing tests |
| L02-09 | Independently defend design, trade-offs and compatibility | Oral/written defense without AI, revised code for changed requirement |
| L02-10 | Maintain safe and reproducible evidence | Synthetic inputs, no secrets, environment/dependency record and limitations |

Record the date, lesson ID, actual interpreter and OS, checker version and configuration, commands, fixture names, test and diagnostic outputs, expected vs observed results, defect and correction, design decision, remaining gaps, and independent explanation. Use the shared completion-evidence template when available. Keep actual results and predictions separate. If a required checker is unavailable, mark static evidence blocked; if tests fail, mark incomplete and remediate; if an independent explanation is missing, mark pending. Revisit the owning section, repair only the smallest failed concept, rerun the full relevant gate, and submit evidence for review before treating the lesson as mastered.

**Next scheduled lesson:** `04-advanced-typing-essentials.md` (M11.04), followed by M11.05 under the roadmap's prerequisite-aware order. M11.04 will deepen `Any`, `object`, `NewType`, `Self` and other forms; M11.05 will translate the traditional generic syntax into modern type-parameter syntax and introduce dictionary-shaped contracts. The M11 typed validation contracts project will later integrate these relationships with explicit runtime validation and interface tests. Do not start the integrated project or skip prerequisite review on the strength of this lesson alone.
