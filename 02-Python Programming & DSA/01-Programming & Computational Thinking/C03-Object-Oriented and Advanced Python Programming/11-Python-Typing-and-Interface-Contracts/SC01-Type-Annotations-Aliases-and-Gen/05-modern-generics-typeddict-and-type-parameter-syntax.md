# 11.05 — Modern Generics, TypedDict and Type-Parameter Syntax

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `11-Python-Typing-and-Interface-Contracts/`  
**Subcategory:** `SC01-Type-Annotations-Aliases-and-Generics/`  
**File:** `05-modern-generics-typeddict-and-type-parameter-syntax.md`  
**Scheduled position:** C03 22/69 · M11 04/17  
**Level:** Foundational to intermediate, with advanced orientation  
**Language baseline:** Python 3.13; core modern syntax requires Python 3.12+  
**Suggested study time:** 5–7 hours including the lab and independent practice; extend as necessary for remediation.

## 1. Purpose, prerequisites and learning outcomes

In M11.01 you learned to describe what values a function expects. In M11.02 you learned to express a relationship between types with `TypeVar` and `Generic`. In M11.04 you learned to distinguish meaning from representation (`NewType`), annotate class-level state and name type expressions. This lesson builds on those skills: express the same generic relationships with Python's newer syntax, and describe dictionary records whose individual fields carry different meanings.

Imagine a data ingestion service that receives an inventory record, a model evaluation result or an inference-job configuration. The application must know which fields exist, which can be absent, and which values can be passed through a reusable transformation without losing static type information. A plain `dict[str, object]` can represent such data, but the checker cannot tell that `row['qty']` is an integer. A generic function that returns `object` similarly loses the specific type of the input. Modern generics and `TypedDict` address these two different problems. Neither is a runtime validator.

The larger curriculum uses these tools to design reusable validation libraries, dataset contracts, service adapters, typed configuration and testable interfaces. This lesson deliberately stays in local Python: it does not teach external JSON schema validators, HTTP APIs, overloads, advanced variance proofs, callable wrappers, or distributed systems. Those have their own lessons.

### 1.1 Prerequisite map

| Prior topic | Required skill | Remediation if uncertain |
|---|---|---|
| C01 M02 dictionaries, lists, tuples, `None`, references | Read, update and distinguish missing keys from present values | Recreate dictionary lookups, membership and alias mutation manually |
| C01 M04 functions, parameters and returns | Trace argument binding, return values and default arguments | Implement a first-element function without annotations |
| C02 M06 validation and exceptions | Reject invalid input explicitly and test error paths | Write a small parser that rejects negative counts |
| M10 classes, inheritance, dataclasses | Distinguish an instance, a class and a generated dataclass constructor | Build a two-field dataclass and inspect its behavior |
| M11.01 annotations and unions | Understand `list[str]`, `str | None` and static versus runtime checks | Revisit nullable parameters and default values |
| M11.02 aliases and TypeVar | Implement `def first(items: list[T]) -> T` and `Box(Generic[T])` | Repeat the positive and negative generic fixtures |
| M11.04 advanced essentials | Distinguish `Any`, `object`, alias metadata, forward references and real types | Explain why neither `NewType` nor `Final` performs validation |
| M08/M09 basic tooling and tests | Run Python and a separate checker in a venv; read a test failure | Revisit environment setup and unit tests |

### 1.2 Admission diagnostic (without AI)

1. Given `def first(items: list[T]) -> T`, explain what `T` represents for `list[int]` and `list[str]` calls, and what happens for an empty list.
2. Write a dictionary with keys `sku` and `qty`; describe the difference between an absent `note` and `note=None`.
3. Explain why a variable annotated `int` can nevertheless contain a string at runtime.
4. Explain the effect of mutating a list referenced by two dictionary records.
5. Explain the difference between a type alias and a distinct nominal type, then describe what a unit test can verify that a checker cannot.

Proceed only when you can defend these answers and produce a short working example. If your checker evidence is unavailable, continue reading as preparation but do not mark the prerequisite or mastery gate complete.

### 1.3 Learning outcomes and method

By the end you should independently be able to:

- Translate traditional generic functions, classes and aliases to the PEP 695 syntax without changing the behavioral contract.
- Explain the scope of type parameters, their runtime metadata and the difference between a type argument and an ordinary argument.
- Choose an unconstrained parameter, upper bound or finite set of constraints for a defensible reason.
- Specify dictionary schemas with required, non-required, nullable, nested and generic fields; explain totality and inheritance.
- Choose among a homogeneous dictionary, `TypedDict`, and a domain dataclass.
- Use a checker to verify legal and illegal usages, separately test behavior, and validate raw data before producing a trusted typed record.
- Document interpreter and checker support, decide whether migration is appropriate and avoid weakening contracts during migration.

Follow this sequence: predict → read the explanation → hand-write each example in its own file → execute → change an input → trace the result → introduce one safe defect → test → explain the mechanism without AI. All demonstrations below are independent Python snippets unless explicitly labelled as part of a multi-file lab. Outputs are expected learning oracles; actual author-side verification belongs in the separate review report. Do not run checker-negative fixtures as normal application code.

## 2. Mental model: type relationships versus dictionary shapes

| Term | Meaning | Example |
|---|---|---|
| Type parameter | A placeholder describing a type relationship | `T` in `def first[T](...)` |
| Type argument | A concrete type supplied to a generic type | `int` in `Box[int]` |
| Value argument | An object passed at runtime | `42` in `Box(42)` |
| Generic | A definition parameterized by one or more types | `Box[T]`, `list[T]` |
| Type alias | A reusable name for a type expression | `type Counts = dict[str, int]` |
| Schema/shape | Named keys, their types and presence requirements | `sku: str`, `qty: int` |
| Totality | The default requiredness of items declared in a TypedDict | `total=False` means those items default to non-required |
| Boundary | A point where data enters a trust domain | JSON decoder, CLI, storage adapter |

Think of a generic definition as a reusable contract template, not a template that Python copies into separately compiled implementations for every type. A `TypedDict` defines the shape of a dictionary for static analysis; it is not a runtime class of record instances. A generic `TypedDict` combines both ideas.

```text
Static layer:  Row shape + Batch[Row] + function annotations
                         | checker reasons about code
Runtime layer: dict objects + list objects + normal function calls
                         | explicit validation checks data
Boundary:      raw object --> parser --> typed, validated Row
```

The three layers answer different questions. A checker asks whether source code is consistent with its annotations. Runtime execution asks what Python actually does. Validation asks whether data is acceptable to the application. A correctly annotated `qty: int` still permits negative integers in the type contract; the business rule `qty >= 0` needs separate enforcement.

## 3. Modern generic functions from first principles

### 3.1 Same relationship, shorter declaration

Traditional syntax, introduced in the prior generic lesson, uses a separate declaration of `T`. Python 3.12 introduced a type-parameter list placed between a function name and its ordinary parameter list.

**Demonstration D01 — migrate a first-element function.**

```python
from typing import TypeVar

T = TypeVar('T')

def first_legacy(items: list[T]) -> T:
    if not items:
        raise ValueError('empty items')
    return items[0]


def first_modern[T](items: list[T]) -> T:
    if not items:
        raise ValueError('empty items')
    return items[0]

print(first_legacy([4, 9]), first_modern([4, 9]))
print(first_legacy(['red']), first_modern(['red']))
try:
    first_modern([])
except ValueError as exc:
    print(exc)
```

Expected output:

```text
4 4
red red
empty items
```

Read `def first_modern[T](items: list[T]) -> T` as: for a type `T` selected consistently by static analysis of the call, accept a list of that type and return an element of the same type. The bracketed `T` is the declaration. The parenthesized `items` is the value parameter. The checker infers `T` from input and context. It does not insert a hidden runtime check or call `T(...)`.

| Call | Static result under the contract | Runtime reasoning |
|---|---|---|
| `first_modern([4, 9])` | `int` | index 0 is 4 |
| `first_modern(['red'])` | `str` | index 0 is `'red'` |
| `first_modern([])` | Context may affect inference | raises `ValueError` by design |

`first_modern[int]([4])` is not how an ordinary generic Python function is called. In contrast, a generic class can generally be parameterized using `Class[int]`. The function's behavior is the same implementation for both calls. Indexing a nonempty list is O(1) in normal list implementations; the annotation adds no per-element verification. The check for emptiness is part of the program, not the generic mechanism. The exception is part of the contract and must be documented.

### 3.2 Multiple type parameters and relationships

Use different names where the inputs or output need independent type choices. Repeating one type parameter communicates a relationship rather than just accepting any two objects. A checker may solve repeated parameters to a common compatible type; it need not require exact runtime class equality.

**Demonstration D02 — preserve two different types.**

```python
def pair[K, V](key: K, value: V) -> tuple[K, V]:
    return key, value

result = pair('batch-1', 3)
print(result)
print(pair(7, ['ready']))
```

Expected output:

```text
('batch-1', 3)
(7, ['ready'])
```

`pair` creates a tuple containing references to its arguments. It does not copy the list deeply. In the first call the checker can infer `tuple[str, int]`; in the second `tuple[int, list[str]]`. An interface such as `dict[str, object]` could represent the pair but would lose positional type information. A two-parameter generic is useful for records whose key and value types vary independently. Prefer meaningful names when they improve clarity (`KeyT`, `ValueT`), and avoid declaring unused parameters.

### 3.3 Input abstraction and collection transformations

A function that only indexes and reads input can accept `Sequence[T]` rather than `list[T]`, allowing tuples as well. A sequence is not guaranteed to be immutable; the annotation limits the operations available through that interface. Avoid pretending that an arbitrary sequence has the same operation costs as a list.

**Demonstration D03 — generic local batching.**

```python
from collections.abc import Sequence

def batches[T](items: Sequence[T], size: int) -> list[list[T]]:
    if isinstance(size, bool) or size <= 0:
        raise ValueError('positive batch size required')
    return [list(items[i:i + size]) for i in range(0, len(items), size)]

print(batches(('A', 'B', 'C'), 2))
print(batches([1, 2, 3, 4], 3))
print(batches([], 2))
```

Expected output:

```text
[['A', 'B'], ['C']]
[[1, 2, 3], [4]]
[]
```

For a list or tuple of length `n`, with valid positive batch size `b`, there are `ceil(n/b)` nonempty batches (zero for `n=0`). The code copies each reference into a new inner list, with temporary slice copies. Total time and output space are O(n) under ordinary list/tuple slicing and amortized allocation assumptions; outer-list space is O(ceil(n/b)). Elements themselves are not deep-copied. With custom sequences, the cost depends on their methods. The returned materialized batches are appropriate for small in-memory data. M12 covers lazy batching later; do not use this example on an unbounded stream. `size` is assumed to be a typed integer from internal code; the check enforces positivity and rejects bool, not every possible runtime type. External values must first be parsed.

## 4. Modern generic classes and type-parameter scope

### 4.1 A generic class keeps a relationship across methods

The older form `class Box(Generic[T])` indicates that methods share a class type parameter. The new form `class Box[T]` declares the parameter directly. In a particular statically typed instance, it can be used consistently in constructor parameters, methods, and attributes.

**Demonstration D04 — a mutable container with an explicit type argument.**

```python
from typing import Generic, TypeVar

T = TypeVar('T')

class LegacyBox(Generic[T]):
    def __init__(self, value: T) -> None:
        self.value = value

    def get(self) -> T:
        return self.value

class Box[T]:
    def __init__(self, value: T) -> None:
        self._value = value

    def get(self) -> T:
        return self._value

    def replace(self, value: T) -> None:
        self._value = value

legacy = LegacyBox('ready')
box = Box[int](3)
box.replace(5)
print(legacy.get(), box.get())
print(type(box) is Box)
```

Expected output:

```text
ready 5
True
```

Trace `Box[int](3)`: the generic subscription represents a specialization for typing and runtime alias machinery, then the call constructs a `Box` object. The initializer stores the integer in `_value`. A checker knows `box.get()` returns `int` and should reject `box.replace('bad')`. At runtime Python would still execute that replacement, because no type validation was added. `type(box) is Box` shows that specialization does not create a separate ordinary runtime class of instances in this example.

`Box` is mutable, so its input and output positions must be considered together. A box accepting only integers is not safely usable as one that may be given any object. With new-style type parameters a checker infers class variance, unlike traditional `TypeVar` declarations that default to invariance unless configured otherwise. M11.11 will analyze the substitution rules; here keep mutable boxes invariant in design and do not assume all migrations preserve assignability.

### 4.2 A method parameter can be independent of a class parameter

**Demonstration D05 — map a value into a new generic result.**

```python
from collections.abc import Callable

class Slot[T]:
    def __init__(self, value: T) -> None:
        self._value = value

    def transform[U](self, operation: Callable[[T], U]) -> U:
        return operation(self._value)

slot = Slot(12)
as_text = slot.transform(str)
as_number = slot.transform(lambda n: n + 1)
print(repr(as_text), type(as_text).__name__)
print(as_number, type(as_number).__name__)
```

Expected output:

```text
'12' str
13 int
```

The output shows the first result is a string `'12'` and the second an integer `13`. `T` comes from the class and `U` comes from the method. This lets a caller transform an input while preserving the type of the returned value. `Callable[[T], U]` simply describes a function that accepts a `T` and returns a `U`; more expressive callable contracts are taught in M11.10. No dynamic overload or dispatcher is created.

### 4.3 Scope: local type parameters are not module-wide globals

Each new-style definition introduces its own type parameters. Unlike `T = TypeVar('T')` at module level, a declared `[T]` is not added as a normal name in the enclosing module. The parameter is visible within the definition's relevant annotation scope and body. Python 3.12 introduces annotation scopes for this purpose. Type parameters can be visible to nested methods of a generic class. They are not class attributes accessible as `Box.T`. Function decorators and ordinary parameter defaults are evaluated in the enclosing scope, not the new type-parameter scope; do not attempt to create a value with `T()` as a default.

**Demonstration D06 — inspect declaration metadata.**

```python
from typing import TypeVar

def left[T](value: T) -> T:
    return value

def right[T](value: T) -> T:
    return value

left_t = left.__type_params__[0]
right_t = right.__type_params__[0]
print(isinstance(left_t, TypeVar))
print(left_t.__name__, right_t.__name__)
print(left_t is right_t)
print('T' in globals())
print(left(8), right('ok'))
```

Expected output:

```text
True
T T
False
False
8 ok
```

The `__type_params__` tuple represents the declared parameters; it is not a per-call record of inferred types. The two type parameter objects are distinct despite sharing a name. A type parameter can be referenced at runtime in its own scope, but it is not an instance of whichever type the checker inferred for a caller. There is no automatic factory and no general reason to call `T()` or to use `isinstance(value, T)`.

For an actual factory, accept a real callable as a normal value argument, such as `def build[T](factory: Callable[[], T]) -> T: return factory()`. For actual runtime class checks, accept a real class and check against it where appropriate. Do not confuse these two kinds of parameter.

## 5. Modern type bounds and constraints

An upper bound says a type must be compatible with a particular upper type. Constraints say the solution must be one of a specified set of alternatives. Both are static relationships, not validation rules.

### 5.1 Upper bounds: preserve compatible subtypes

**Demonstration D07 — subtype preservation.**

```python
class NamedRecord:
    def __init__(self, name: str) -> None:
        self.name = name

class DatasetRecord(NamedRecord):
    def source(self) -> str:
        return 'synthetic'

def retain[T: NamedRecord](record: T) -> T:
    print(record.name)
    return record

record = DatasetRecord('training')
selected = retain(record)
print(selected.source())
print(selected is record)
```

Expected output:

```text
training
synthetic
True
```

The traditional equivalent is `T = TypeVar('T', bound=NamedRecord)`. The function may rely on attributes guaranteed by `NamedRecord`. For a `DatasetRecord` argument a checker can preserve `DatasetRecord` as the result, rather than widening it to `NamedRecord`. The function returns the same object, not a new record. If passed an unrelated object at runtime, attribute access may fail; the bound itself does not reject the call. A bound is unnecessary for a function that only returns its input and uses no capabilities of the bound, unless the API intentionally limits eligible domain types.

### 5.2 Constraints: select from allowed alternatives

**Demonstration D08 — concatenate text with text or bytes with bytes.**

```python
class Label(str):
    pass

def join_same[S: (str, bytes)](left: S, right: S) -> S:
    return left + right

print(join_same('a', 'b'))
print(join_same(b'a', b'b'))
print(type(join_same(Label('x'), Label('y'))).__name__)
```

Expected output:

```text
ab
b'ab'
str
```

The traditional equivalent is `S = TypeVar('S', str, bytes)`. A checker chooses a common allowed alternative. Two string subclass arguments are generally promoted to the declared `str` constraint, not preserved as a subclass. This matches string concatenation here. A mixed `str` and `bytes` call should be rejected by a checker; at runtime `+` would raise `TypeError`. Do not write code that tries to preserve a subclass if its actual operation returns the base type.

| Feature | Unconstrained `[T]` | Bound `[T: Base]` | Constraint `[T: (A, B)]` |
|---|---|---|---|
| Meaning | Any eligible type | Compatible with Base | Choose an allowed alternative |
| Operations available | Only those justified by static knowledge | Base capabilities | Capabilities available for each valid choice |
| Subtype precision | Often preserved | Often preserved | Usually promoted to an alternative |
| Typical use | Selection or identity | Domain base or interface capability | Same-kind text/binary operations |

A union `A | B` means one value can belong to either type. It does not establish that two parameters use the same choice or that the return follows that choice. A bound can itself be a union, but it is not equivalent to a constrained parameter. Do not express a constraint using `[T: str | bytes]` and then assume two arguments will necessarily share a concrete type. Advanced union reasoning follows in M11.03.

## 6. Modern type aliases: syntax, evaluation and migration

### 6.1 Name a type expression, not an instance

**Demonstration D09 — ordinary and parameterized aliases.**

```python
from typing import TypeAlias, TypeVar

U = TypeVar('U')
LegacyRows: TypeAlias = list[U]
type Counts = dict[str, int]
type Rows[T] = list[T]
type Pair[K, V] = tuple[K, V]

counts: Counts = {'ok': 3}
names: Rows[str] = ['A', 'B']
legacy: LegacyRows[str] = ['C']
item: Pair[str, int] = ('ok', 3)
print(counts, names, legacy, item)
print(type(Counts).__name__, Counts.__name__)
print(Rows.__type_params__[0].__name__)
```

Expected output:

```text
{'ok': 3} ['A', 'B'] ['C'] ('ok', 3)
TypeAliasType Counts
T
```

The modern `type` statement is not an assignment to an ordinary class object; it creates a `typing.TypeAliasType` object with alias metadata. A simple assignment such as `Counts = dict[str, int]` or `Counts: TypeAlias = dict[str, int]` has the right-hand-side runtime object instead. The static alias describes the same underlying type. There is no extra nominal identity or runtime validation of the annotated values. Modern aliases may refer to earlier or later type definitions; their value expression is evaluated lazily when requested. The parameters are local to the alias; declare `[T]` explicitly rather than mixing a traditional free `TypeVar` into a new-style alias.

### 6.2 Forward references and lazy evaluation

**Demonstration D10 — define an alias before its target.**

```python
type CurrentRecord = Record

class Record:
    def __init__(self, name: str) -> None:
        self.name = name

record: CurrentRecord = Record('A')
print(record.name)
print(CurrentRecord.__value__ is Record)
```

Expected output:

```text
A
True
```

The alias statement succeeds even though `Record` does not exist yet at that point. Its value is evaluated when accessed. Attempting to access `CurrentRecord.__value__` before the class exists can raise `NameError`. Bounds and constraints declared with new syntax also use lazy evaluation; this differs from immediately evaluated ordinary arguments to a traditional `TypeVar(...)` call. This is useful for mutually referring types. For example, `type JsonTree = str | int | None | list[JsonTree]` can describe nested structures in type annotations. This is a deliberately restricted example, not a complete JSON type; a recursive alias does not impose depth limits or prevent cycles. Recursive runtime validation is a separate problem.

Do not evaluate arbitrary annotation strings or alias expressions from unknown source code. Introspection can run evaluation logic, and type metadata is not a security boundary.

### 6.3 An alias is not a constructor or a runtime type test

**Demonstration D11 — separate aliases from classes.**

```python
type Labels = list[str]
labels: Labels = ['a', 'b']
print(type(labels).__name__)
try:
    isinstance(labels, Labels)
except TypeError:
    print('alias is not an isinstance target')
try:
    Labels()
except TypeError:
    print('alias is not a constructor')
```

Expected output:

```text
list
alias is not an isinstance target
alias is not a constructor
```

The last two expressions are intentionally invalid static usages and are executed only to demonstrate runtime failures. Construct with `list()` or a list literal. Inspect the actual runtime class with `isinstance(labels, list)` if needed; this still cannot check element types. A legacy alias to an ordinary class may be usable as that class at runtime, unlike a new `type` alias. Audit code that previously used an alias for construction, inheritance, `isinstance`, decorators or registry keys. Do not perform a search-and-replace migration without checking these behaviors.

## 7. TypedDict from first principles

### 7.1 Why a normal dictionary annotation is not enough

Suppose an ETL job consumes an inventory record with a string SKU and an integer quantity. `dict[str, str | int]` describes all values using the same union: the checker cannot deduce which key maps to which specific type. It also cannot infer which keys must exist. `dict[str, object]` is even more general. These annotations are still good for truly open or homogeneous mappings, but not for this fixed field contract.

**Demonstration D12 — a record with field-specific types.**

```python
from typing import TypedDict, assert_type

class Row(TypedDict):
    sku: str
    qty: int

def describe(row: Row) -> str:
    return f"{row['sku']}: {row['qty'] + 1}"

row: Row = {'sku': 'A', 'qty': 2}
constructed = Row(sku='B', qty=4)
assert_type(row['sku'], str)
assert_type(row['qty'], int)
print(describe(row))
print(constructed)
print(type(row) is dict, type(constructed) is dict)
```

Expected output:

```text
A: 3
{'sku': 'B', 'qty': 4}
True True
```

`TypedDict` comes from `typing`. The class-like syntax declares keys and their associated value types. It gives a checker field-specific information; it does not create a normal domain-object instance. `Row(...)` creates a dictionary, not an object with `row.sku` attributes. `assert_type` asks a checker to verify a static type; at runtime it returns the supplied value unchanged. It is not an assertion of runtime type correctness. The checker can use the declared shape to reject missing required keys, inappropriate values and unrecognized keys in directly constructed literals. Key access is ordinary dictionary lookup.

A record must be supplied in a typed context for the checker to use this shape. For example, `row: Row = {...}` communicates the shape, and a directly passed dictionary literal can receive a contextual type from a `Row` parameter. An unannotated `raw = {'sku': 'A', 'qty': 2}` may be inferred as a plain dictionary, not a `Row`, and may not be assignable to it. A JSON decoder also does not infer a trustworthy `Row` automatically.

### 7.2 Runtime counterexample: missing and wrong fields

**Demonstration D13 — deliberately misuse a TypedDict constructor.**

```python
from typing import TypedDict

class Row(TypedDict):
    sku: str
    qty: int

# Intentional static errors. Execute this isolated demonstration only.
missing = Row(sku='A')
wrong = Row(sku='B', qty='many')
print(missing, wrong)
try:
    print(missing['qty'])
except KeyError:
    print('missing key at runtime')
try:
    isinstance(wrong, Row)
except TypeError:
    print('TypedDict cannot be used as an isinstance target')
```

Expected output:

```text
{'sku': 'A'} {'sku': 'B', 'qty': 'many'}
missing key at runtime
TypedDict cannot be used as an isinstance target
```

These inputs violate the static contract, yet the constructor accepts them in Python's runtime. The error appears when an operation actually requires a missing key or incompatible value. `isinstance(wrong, Row)` is unsupported; `isinstance(wrong, dict)` only checks a container category. This is the reason to keep runtime boundary checks separate from the annotations.

### 7.3 Syntax alternatives and key names

The class form is most readable for conventional identifiers. For fixed keys that cannot be Python identifiers, the functional declaration is useful: `Header = TypedDict('Header', {'content-type': str, 'request-id': str})`. A checker generally requires literal keys for precise field access; it cannot treat an arbitrary string from a user as a known field name. A dynamic field name must be validated/branched into a known key or handled with a more appropriate mapping interface. The functional form does not make these keys attributes or validate their contents.

## 8. Required keys, non-required keys and nullability

Presence and value are independent dimensions. A key can be required or non-required, while its value may or may not permit `None`.

| Declaration | Can be absent? (default `total=True`) | Can be `None` when present? |
|---|---|---|
| `sku: str` | No | No |
| `note: str | None` | No | Yes |
| `note: NotRequired[str]` | Yes | No |
| `note: NotRequired[str | None]` | Yes | Yes |

`Optional[str]` is equivalent to `str | None`. It never means a key may be omitted merely because it has `Optional` in its type. `NotRequired[str]` allows the key to be absent, but if it exists the value must be a string. These are static rules. Requiredness is not a default-value assignment. `TypedDict` does not populate omitted keys.

**Demonstration D14 — distinguish omission, null and empty text.**

```python
from typing import NotRequired, TypedDict

class NoteRow(TypedDict):
    sku: str
    note: NotRequired[str | None]

def note_state(row: NoteRow) -> str:
    if 'note' not in row:
        return 'absent'
    value = row['note']
    if value is None:
        return 'explicit null'
    if value == '':
        return 'empty text'
    return value

print(note_state({'sku': 'A'}))
print(note_state({'sku': 'A', 'note': None}))
print(note_state({'sku': 'A', 'note': ''}))
print(note_state({'sku': 'A', 'note': 'fragile'}))
```

Expected output:

```text
absent
explicit null
empty text
fragile
```

Trace the four branches. First test membership, then obtain the value, then test `None`. `row.get('note')` alone returns `None` for both absent and explicitly null values, which is appropriate only if the contract treats the states identically. `if not row.get('note')` also conflates empty text. In update APIs this can be a serious semantic defect: absence could mean leave the old value unchanged, null could mean clear it, and empty text could be a valid update. Choose and document the policy before coding.

Some checkers permit direct indexing of a non-required key even when no presence guard is written; others diagnose it depending on configuration. Runtime can always raise `KeyError` for an absent key. Do not rely on a checker to enforce the guard.

### 8.1 Total and partial TypedDict definitions

**Demonstration D15 — override default presence rules.**

```python
from typing import NotRequired, Required, TypedDict

class Patch(TypedDict, total=False):
    sku: Required[str]
    qty: int
    note: str | None

class Record(TypedDict):
    sku: str
    qty: int
    note: NotRequired[str]

patch: Patch = {'sku': 'A', 'qty': 0}
record: Record = {'sku': 'A', 'qty': 2}
print(patch, record)
print(Patch.__total__)
print(sorted(Patch.__required_keys__))
print(sorted(Patch.__optional_keys__))
print(sorted(Record.__required_keys__))
```

Expected output:

```text
{'sku': 'A', 'qty': 0} {'sku': 'A', 'qty': 2}
False
['sku']
['note', 'qty']
['qty', 'sku']
```

`total=False` changes the default requiredness of items declared in that class, not the types of their values. `Required[str]` overrides that default for `sku`. In a default-total record, `NotRequired[str]` overrides it for `note`. These can be combined as shown; neither changes the normal dictionary runtime. `__total__` is the local total setting and does not report semantic totality of all items. `__required_keys__` and `__optional_keys__` expose presence metadata, but annotations postponed or expressed as unresolved strings can cause inaccurate introspection. Metadata should not be treated as a full validator.

### 8.2 Inheritance: extend the shape without changing inherited presence

**Demonstration D16 — build a record with additional metadata.**

```python
from typing import TypedDict

class Identity(TypedDict):
    sku: str

class Extended(Identity, total=False):
    warehouse: str
    note: str

record: Extended = {'sku': 'B', 'warehouse': 'north'}
print(record)
print(Extended.__total__)
print(sorted(Extended.__required_keys__))
print(sorted(Extended.__optional_keys__))
```

Expected output:

```text
{'sku': 'B', 'warehouse': 'north'}
False
['sku']
['note', 'warehouse']
```

The base's `sku` remains required. Only the newly declared fields are governed by `total=False`. Do not redeclare inherited mutable fields with incompatible value types or different presence rules. Composition using nested record fields can be clearer than large inheritance hierarchies. `TypedDict` inheritance primarily models static shape reuse, not reusable instance behavior; do not add methods or arbitrary ordinary base classes. A generic TypedDict can also use the supported generic mechanism (see §9).

## 9. Nested and generic structured dictionary contracts

### 9.1 Nested records

**Demonstration D17 — a batch containing multiple typed rows.**

```python
from typing import TypedDict, NotRequired

class Row(TypedDict):
    sku: str
    qty: int
    note: NotRequired[str]

class Batch(TypedDict):
    batch_id: str
    rows: list[Row]

def count_units(batch: Batch) -> int:
    return sum(row['qty'] for row in batch['rows'])

batch: Batch = {'batch_id': 'B1', 'rows': [{'sku': 'A', 'qty': 2}, {'sku': 'B', 'qty': 4}]}
print(count_units(batch))
print(count_units({'batch_id': 'B2', 'rows': []}))
```

Expected output:

```text
6
0
```

Draw the references:

```text
batch dictionary
  batch_id --> 'B1'
  rows -----> list
              [0] --> row dict --> sku 'A', qty 2
              [1] --> row dict --> sku 'B', qty 4
```

The annotations describe nested shape. The code assumes that every `qty` is already validated according to the domain policy. If a caller mutates a nested dictionary through another alias, the object may no longer match that policy. Static checking does not freeze objects. For `n` rows the sum is O(n) time with O(1) auxiliary accumulation under a bounded integer-size assumption; the input still occupies O(n) references and record storage. No copy is made here. Validation of untrusted nested data requires traversing all relevant records; it cannot be replaced with a shallow check that `rows` is a list.

### 9.2 Generic TypedDict: reuse the envelope, preserve payload precision

A service may produce an envelope with fixed metadata but a payload that differs by operation. Instead of annotating every payload as `object`, define a generic record.

**Demonstration D18 — parameterized response envelope.**

```python
from typing import Generic, TypeVar, TypedDict, assert_type

class Envelope[T](TypedDict):
    request_id: str
    data: T

U = TypeVar('U')
class LegacyEnvelope(TypedDict, Generic[U]):
    request_id: str
    data: U

def wrap[T](request_id: str, data: T) -> Envelope[T]:
    return {'request_id': request_id, 'data': data}

text = wrap('R1', 'ready')
count = wrap('R2', 3)
old: LegacyEnvelope[int] = {'request_id': 'R3', 'data': 9}
assert_type(text['data'], str)
assert_type(count['data'], int)
print(text, count, old)
print(type(count) is dict)
```

Expected output:

```text
{'request_id': 'R1', 'data': 'ready'} {'request_id': 'R2', 'data': 3} {'request_id': 'R3', 'data': 9}
True
```

Here the key `request_id` always has one type, while `data` depends on `T`. The wrapper does not serialize or copy the payload. It stores a reference. The generic relationship is visible to a checker; the runtime object is still a plain dictionary. Only use a generic envelope when it reduces duplication and preserves meaningful type information. If you have one record shape with a fixed payload, an ordinary `TypedDict` is simpler. Generic TypedDict using `Generic[T]` is supported in the standard library starting in 3.11; the new syntax requires 3.12. Older supported environments may need a compatible backport (see §11).

### 9.3 Shape compatibility, mutation and unknown keys

`TypedDict` is structurally typed: compatibility is based on item contracts rather than nominal inheritance. A record can contain extra fields and still be assignable to a compatible narrower shape, subject to presence, value types, mutability and other typing rules. This does not mean an unrecognized key in a literal typed as a narrower shape is automatically accepted. A runtime API can adopt a stricter policy than the static shape.

**Demonstration D19 — use a richer record through a smaller contract.**

```python
from collections.abc import Mapping
from typing import TypedDict

class Row(TypedDict):
    sku: str
    qty: int

class AuditedRow(TypedDict):
    sku: str
    qty: int
    source: str

def summarize(row: Row) -> str:
    return f"{row['sku']}={row['qty']}"

def count_fields(values: Mapping[str, object]) -> int:
    return len(values)

r: AuditedRow = {'sku': 'A', 'qty': 2, 'source': 'fixture'}
print(summarize(r), count_fields(r))
```

Expected output:

```text
A=2 3
```

`AuditedRow` does not inherit from `Row`; the compatible item contracts are sufficient for the call. Why not use `dict[str, object]` as a parameter if you only want to read from a TypedDict? A mutable dictionary interface would allow a consumer to write arbitrary keys or delete required ones. A narrower read-only-in-interface `Mapping[str, object]` usually suits such inspection; it does not make the underlying object immutable. Mutable fields have additional compatibility restrictions because a consumer may overwrite them. M11.11 owns the deeper analysis of variance, and M11.06–07 own structural interfaces. For now distinguish literal construction checks, assignment compatibility, and runtime policy. Python 3.13 has `ReadOnly` for static read-only item contracts; it is not a runtime freeze. Newer typing specifications may describe `closed=True` or `extra_items=` (PEP 728), which are not standard-library TypedDict features in the 3.13 baseline; do not use them in this lesson's fixtures.

## 10. Choose a representation and design the boundary

| Representation | Strength | Limitation | Appropriate use |
|---|---|---|---|
| `dict[str, int]` | Simple homogeneous mapping | Cannot express different per-key types or required fields | Counts by category |
| `dict[str, object]` | Flexible open record | Caller must refine unknown values | Raw metadata or arbitrary field maps |
| `TypedDict` | Named fields and key presence, plain dictionary interoperability | Static only; no method-based domain invariants | Typed ETL rows, transport payloads |
| `@dataclass` | Named attributes and generated methods, useful domain model | Does not validate types automatically; conversion required | Internal state and business rules |
| Explicit validating class or parser | Enforces chosen rules at runtime | More code and testing | Trust boundary and invariant preservation |

**Demonstration D20 — convert a typed transport record into a domain object.**

```python
from dataclasses import dataclass
from typing import TypedDict

class Row(TypedDict):
    sku: str
    qty: int

@dataclass(frozen=True)
class Stock:
    sku: str
    qty: int

    def __post_init__(self) -> None:
        if not isinstance(self.sku, str) or not self.sku.strip():
            raise ValueError('nonempty SKU required')
        if not isinstance(self.qty, int) or isinstance(self.qty, bool) or self.qty < 0:
            raise ValueError('nonnegative integer required')

def to_stock(row: Row) -> Stock:
    return Stock(sku=row['sku'], qty=row['qty'])

print(to_stock({'sku': 'A', 'qty': 0}))
try:
    to_stock({'sku': 'A', 'qty': -1})
except ValueError as exc:
    print(exc)
```

Expected output:

```text
Stock(sku='A', qty=0)
nonnegative integer required
```

`-1` satisfies the static `int` annotation but violates a domain rule. The dataclass's explicit `__post_init__` checks the rule. `frozen=True` prevents ordinary assignment to fields, not arbitrary deep mutation or malicious modification. The conversion function assumes the required dictionary keys are present; raw data must be parsed before it reaches this function. The two representations coexist: a transport payload is useful at an interface, and a domain object is useful where behavior, ownership and invariants matter. Not every record warrants a class. Prefer the simplest representation whose contract matches the actual requirement.

A safe local architecture for the lab is:

```text
Synthetic raw object
        |
        v
parse_row(raw: object) -> Row  -- rejects bad shape and values explicitly
        |
        v
list[Row] --> make_batch[T](items: list[T]) -> Batch[T]
        |
        v
summary function accepting Batch[Row]
```

Data is never considered trusted simply because an annotation is present. A parser constructs a fresh record from checked values. Tests verify real behavior; separate checker fixtures verify source-level compatibility. Complex validation frameworks, serialization policies, versioned API schema evolution and observability are later topics.

## 11. Python and tool compatibility, migration strategy

| Feature | Standard-library/language availability | Migration note |
|---|---|---|
| `TypeVar`, `Generic` | 3.5+ | Traditional syntax still supported; choose it when older interpreters are supported |
| `TypedDict` | 3.8+ | Can use `typing_extensions.TypedDict` for compatible older environments or bug fixes |
| `list[T]`, `dict[K, V]` as ordinary type expressions | 3.9+ | Legacy `typing.List`/`Dict` for earlier runtime compatibility |
| `X | Y`, `TypeAlias` | 3.10+ | `Union[X, Y]` and `Optional[X]` are traditional alternatives |
| `Required`, `NotRequired`, generic TypedDict with `Generic[T]` | 3.11+ | Backport APIs where compatible |
| `def f[T]`, `class Box[T]`, `type Alias = ...`, `TypeAliasType` | 3.12+ | New grammar cannot be backported by a library |
| Type-parameter defaults, e.g. `class Box[T = str]` | 3.13+ | Orientation only here; verify checker support and avoid defaults that hide inference gaps |
| `ReadOnly` TypedDict item qualifier | 3.13+ | Static restriction, optional orientation; not part of core lab |

A package may target a newer language version than a team's oldest deployed interpreter. Decide the *supported minimum* from the deployment matrix and project configuration, not from a developer's local environment. The syntax in this lesson is intentionally modern; your existing files may need to remain traditional. `from __future__ import annotations` can postpone evaluation of ordinary annotations on 3.13; it cannot teach an older parser to recognize `def f[T]` or `type Alias = ...`. An older interpreter cannot import a file that it cannot parse, even if the new syntax is behind an `if` statement.

For older versions, `typing_extensions` provides backported APIs, not grammar. For PEP 655, `Required` and `NotRequired` were introduced there in version 4.0.0; using its `TypedDict` with its qualifiers is important on pre-3.11 Python to keep presence metadata consistent. Generic TypedDict support was added to `typing_extensions` in 4.3.0; use a release that explicitly supports your Python version and the needed behavior. For example, a pre-3.11 codebase can use `from typing_extensions import TypedDict, Required, NotRequired` together with `from typing import Generic, TypeVar` and the legacy `class Envelope(TypedDict, Generic[T])` form. On Python 3.8, ordinary built-in parameterized container expressions and the `|` operator also need compatible legacy replacements such as `List[T]` and `Optional[str]`. `TypeAliasType` was added in `typing_extensions` 4.6.0, but its constructor does not make the new `type` statement parse on older Python. Its explicit value argument also is not identical to lazy evaluation of a modern alias declaration. These introduction versions are not installation recommendations; modern releases may have newer minimum interpreter requirements. Validate package metadata and version-specific docs before pinning.

### 11.1 Migrate deliberately

1. Record the minimum Python version from packaging/deployment constraints and the exact approved checker version. Ensure both support the required syntax. A checker setting `--python-version 3.13` does not upgrade the interpreter.
2. Establish baseline tests and static checks for the legacy code; record return types, assignability and runtime alias uses.
3. Convert one small function: remove its now-unused module-level `TypeVar` only after checking references. Compare type inference before and after. Do not change empty-input behavior at the same time.
4. Convert one generic class: check class variance, base classes, generic parameter ordering, attribute/method contracts and runtime introspection. New-style parameters infer variance; traditional declarations may specify it explicitly. Do not blindly rewrite aliases that are used as constructors or classes.
5. Migrate a structured dictionary by listing required fields, non-required fields, nullable values and external input rules. Preserve backwards compatibility where needed; making an existing optional key required is a contract change.
6. Rerun tests, checker fixtures and import checks on every supported Python version. Document decisions, review the diff and retain a rollback path. Prefer legacy syntax if supporting 3.11 is a requirement and dual implementations are unnecessary.

Type-parameter defaults are not ordinary function defaults. They allow a default *type argument* when the type system needs one, not a default runtime value. Similarly, new syntax does not cause generics to be specialized into faster machine code. Performance depends on actual operations; do not claim speedup from annotation migration without measuring it.

### 11.2 Environment and checker commands

Use a disposable folder with a supported Python 3.13 patch release. Confirm `python --version`; if the interpreter is too old, use the legacy examples or install a supported interpreter from your approved source before attempting the new syntax. Create a venv locally and activate it (`.venv\Scripts\Activate.ps1` for PowerShell when permitted; `source .venv/bin/activate` for a Unix shell). Do not modify security policy or run as administrator to force activation; invoke the venv interpreter directly if needed. Record `python -m pip --version` and `python -m pip freeze`.

The earlier M11 lessons selected `mypy==1.15.0` for instructional continuity. Its new generic syntax is documented as supported (enabled by default since 1.12). This is a historical teaching pin, not a latest-version or security recommendation. If available and approved, install it inside the disposable venv from a trusted source using a vetted wheel or authorized package index. The following command requires network access unless a trusted cache is available; do not disable TLS, use an untrusted mirror or retry indefinitely. If installation fails, keep expected diagnostics labelled as predictions and run the runtime work; the static gate remains unverified.

```sh
python --version
python -m venv .venv
# After activating the environment or using its Python executable:
python -m pip install --only-binary=:all: 'mypy==1.15.0'
python -m mypy --version
python -m pip freeze
```

Use an approved newer version instead if your policy requires it, and reverify the fixtures. The pin alone is not a complete dependency lock. Pyright is another checker; if your team chooses it, record its version and configured `pythonVersion`, enable strict checking, and validate its output separately. Checker diagnostics, inference and guard requirements need not be textually identical. This lab's expected diagnostic categories are not a promise of the exact wording from any checker version.

## 12. Guided practical lab G01 — typed inventory ingestion and batch contracts

### 12.1 Scenario, goals and scope

A local inventory-import prototype receives synthetic decoded objects. It needs a stable typed row contract and a reusable batch container. Build a small standard-library module that validates each raw row at the boundary and constructs a typed dictionary; then collect typed rows with modern generics and summarize units. Use no external service, credentials, real data, paid APIs, database or network calls in the implementation. The purpose is type relationships and dictionary shape, not an enterprise ingestion service.

**Prerequisites:** §§3–11; M06 explicit errors, M10 models, M11.01–04, basic unit tests. **Difficulty:** intermediate. **Tools:** Python 3.13, `unittest`, and one approved checker for static fixtures. **Limits:** local synthetic inputs only; no more than 100 rows per batch, SKU length at most 32, note at most 80 characters, integer quantities 0–10,000. These are teaching policies, not business standards. Do not process arbitrary downloaded objects or untrusted pickle. A real JSON boundary must also enforce payload size, depth, resource limits and decoding policy *before* producing decoded objects; the lab starts after that step. It accepts plain built-in dictionaries and exact built-in field types for the trusted record contract; it is not a defense against executing malicious Python objects.

### 12.2 Contract first

| ID | Requirement | Expected result |
|---|---|---|
| G01-01 | `{'sku': ' A ', 'qty': 2}` | Fresh Row `{'sku': 'A', 'qty': 2}`; original unchanged |
| G01-02 | `{'sku': 'B', 'qty': 0}` | Valid zero; omitted note remains absent |
| G01-03 | Present note `None` or `''` | Preserve present value; do not replace with absence |
| G01-04 | Missing SKU or quantity; unknown key | `ValueError` |
| G01-05 | Raw non-dict, blank/long SKU, invalid note, bad quantity type or range | `ValueError`, including bool and numeric string; no coercion |
| G01-06 | `make_batch('B1', rows)` | `Batch[Row]`, new outer list; row objects shared intentionally |
| G01-07 | Empty batch | Total units 0 |
| G01-08 | 100 rows valid; 101 rejected | Enforce local bound without partial output |
| G01-09 | Generic batch with `list[int]` | `Batch[int]`; type information preserved |
| G01-10 | Missing required key or wrong value type in typed code; wrong specialization | Checker must report intended error in separate negative fixture |
| G01-11 | Positive static fixture | No checker errors; asserted types match |

Define the policies explicitly: exact field values for the raw boundary; trim SKU after checking original length; do not trim note; distinguish missing note from null; reject unknown keys rather than silently dropping them; return a fresh dict; never include raw user contents in error messages. A batch copies the outer list, not each payload element. This is a shallow snapshot of membership, not a claim of immutability of nested records. The batch function accepts typed internal inputs and checks the size and batch ID; it does not recursively validate its generic elements. The summary accepts already validated rows. The caller must maintain that assumption when mutating values.

### 12.3 Local layout and core implementation

Create a temporary learner-owned directory (for example `m11_05_lab/` inside your practice workspace) and copy the following files exactly. This is a lab workspace, not a change to the curriculum directory tree. Use no administrator privileges. Each file is independent of the preceding demonstrations. Start with the tests' expected values and write the implementation in small steps.

```text
m11_05_lab/
├── contracts.py
├── test_contracts.py
├── check_positive.py
└── check_negative.py
```

**File: `contracts.py`**

```python
from typing import NotRequired, TypedDict

MAX_ROWS = 100
MAX_QTY = 10_000
MAX_SKU = 32
MAX_NOTE = 80


class Row(TypedDict):
    sku: str
    qty: int
    note: NotRequired[str | None]


class Batch[T](TypedDict):
    batch_id: str
    items: list[T]


type Rows = list[Row]
type RowBatch = Batch[Row]


def parse_row(raw: object) -> Row:
    if not isinstance(raw, dict) or type(raw) is not dict:
        raise ValueError('expected a plain dictionary')
    # Treat values and keys as unknown until checked; do not return raw.
    data: dict[object, object] = raw
    if len(data) > 3:
        raise ValueError('too many fields')
    for key in data:
        if type(key) is not str or key not in ('sku', 'qty', 'note'):
            raise ValueError('unknown field')
    if 'sku' not in data or 'qty' not in data:
        raise ValueError('missing required field')

    sku = data['sku']
    qty = data['qty']
    if not isinstance(sku, str) or type(sku) is not str or len(sku) > MAX_SKU:
        raise ValueError('invalid SKU')
    normalized = sku.strip()
    if not normalized:
        raise ValueError('invalid SKU')
    if not isinstance(qty, int) or type(qty) is not int or not 0 <= qty <= MAX_QTY:
        raise ValueError('invalid quantity')

    row: Row = {'sku': normalized, 'qty': qty}
    if 'note' in data:
        note = data['note']
        if note is None:
            row['note'] = None
        elif isinstance(note, str) and type(note) is str and len(note) <= MAX_NOTE:
            row['note'] = note
        else:
            raise ValueError('invalid note')
    return row


def make_batch[T](batch_id: str, items: list[T]) -> Batch[T]:
    if not isinstance(batch_id, str) or len(batch_id) > 32 or not batch_id.strip():
        raise ValueError('invalid batch ID')
    if len(items) > MAX_ROWS:
        raise ValueError('too many rows')
    return {'batch_id': batch_id, 'items': list(items)}


def head[T](items: list[T]) -> T:
    if not items:
        raise ValueError('empty items')
    return items[0]


def total_units(batch: RowBatch) -> int:
    return sum(row['qty'] for row in batch['items'])
```

Walkthrough:

- `Row` encodes two mandatory fields and one field whose absence and null value differ. `Batch[T]` models the same envelope for rows, integers or other internal payload types. `Rows` and `RowBatch` are modern aliases for reusable specialized shapes, not runtime constructors.
- `parse_row` accepts `object`, not `Row`, because input cannot be presumed valid. It rejects dictionary subclasses, unexpected keys and missing required keys. `isinstance(raw, dict)` permits checker narrowing but the runtime type must be exactly `dict` under the selected policy. After a plain dictionary check, many checkers see a `dict[Any, Any]`; the local `dict[object, object]` annotation deliberately prevents leaking that imprecision into the output. It aliases the raw input for reading only. No cast or blanket ignore is used. This is not a claim that a checker validates all raw contents.
- Each selected value is explicitly checked. `bool` is a subclass of `int`, so the exact-type test excludes `True` and `False`. The `isinstance` checks also give standard checker narrowing evidence. The parser creates a fresh typed literal rather than mutating or returning the raw dictionary. Values are immutable built-in strings/integers/None; the result does not retain a mutable nested input in this flat schema.
- The presence branch preserves null and empty note. The `make_batch` function is generic across element types and copies membership. It intentionally requires a trusted typed list; if an external caller supplies a different runtime object or inconsistent elements, the generic annotation does not protect the function. No network or persistence is performed.
- `head` has an explicit empty policy. `total_units` assumes validated row quantities, so zero is valid; an empty batch returns zero. A checker knows each row's `qty` is an `int`, but does not prove the business range or current validity after mutation.

**Trace one batch:** input raw `{'sku': ' A ', 'qty': 2, 'note': None}` → parser creates `{'sku': 'A', 'qty': 2, 'note': None}` → `make_batch('B1', [row])` creates an envelope with copied list membership → `head(batch['items'])` returns the row → `total_units(batch)` returns 2. Draw two separate dictionary objects for raw and parsed row; draw two list objects sharing the same parsed row after the batch is built. Mutating the raw dictionary after parsing should not change the new row. Mutating the parsed row afterward may change totals, because the batch references it. A production design would require a stronger ownership policy if that is unacceptable.

### 12.4 Static fixtures: verify relationships separately from execution

**File: `check_positive.py`** — intended to pass strict static checking and safe to run as a normal smoke test. `assert_type` is a static expectation, not a runtime check of the argument.

```python
from typing import Required, TypedDict, assert_type
from contracts import Batch, Row, Rows, RowBatch, head, make_batch, parse_row, total_units

rows: Rows = [parse_row({'sku': 'A', 'qty': 2})]
batch: RowBatch = make_batch('B1', rows)
assert_type(head(rows), Row)
assert_type(head([1, 2]), int)
assert_type(batch['items'][0]['qty'], int)
assert_type(total_units(batch), int)
number_batch = make_batch('N1', [1, 2])
assert_type(number_batch, Batch[int])
assert_type(number_batch['items'][0], int)
def check_note(row: Row) -> None:
    if 'note' in row:
        assert_type(row['note'], str | None)

row: Row = {'sku': 'B', 'qty': 0, 'note': None}
check_note(row)
assert total_units(batch) == 2

# Verify the modern generic mechanisms as well as the ingestion API.
class Named:
    def __init__(self, name: str) -> None:
        self.name = name

class Special(Named):
    pass

def retain[T: Named](value: T) -> T:
    return value

def same_kind[S: (str, bytes)](left: S, right: S) -> S:
    return left + right

class Cell[T]:
    def __init__(self, value: T) -> None:
        self._value = value

    def get(self) -> T:
        return self._value

    def set(self, value: T) -> None:
        self._value = value

type Duet[T] = tuple[T, T]

class Patch(TypedDict, total=False):
    sku: Required[str]
    qty: int

assert_type(retain(Special('A')), Special)
assert_type(same_kind('a', 'b'), str)
assert_type(same_kind(b'a', b'b'), bytes)
cell = Cell[int](1)
assert_type(cell.get(), int)
cell.set(2)
duet: Duet[int] = (1, 2)
assert_type(duet[0], int)
patch: Patch = {'sku': 'A'}
assert_type(patch['sku'], str)
```

**File: `check_negative.py`** — deliberately invalid source. Do not execute or import this file at runtime. It imports generic definitions from the positive fixture for static analysis only. The comments describe expected diagnostic purposes, not observed output. One error may produce multiple diagnostics in some checker versions.

```python
from contracts import Batch, Row, Rows, RowBatch, head, make_batch, total_units
from check_positive import Cell, Duet, Patch, retain, same_kind

bad_missing: Row = {'sku': 'A'}  # N01 missing required qty
bad_type: Row = {'sku': 'A', 'qty': 'many'}  # N02 wrong value type
bad_extra: Row = {'sku': 'A', 'qty': 2, 'extra': 3}  # N03 unknown literal key
bad_null: Row = {'sku': None, 'qty': 2}  # N04 non-null sku
bad_note: Row = {'sku': 'A', 'qty': 2, 'note': 1}  # N05 bad optional value
bad_rows: Rows = [{'sku': 'A', 'qty': False, 'note': 1}]  # N06 bad nested note; bool is statically int-compatible
wrong_batch: Batch[str] = make_batch('N1', [1])  # N07 incompatible specialization
wrong_head: str = head([1, 2])  # N08 result mismatch
wrong_total = total_units(make_batch('N2', [1, 2]))  # N09 wrong row batch
valid: Row = {'sku': 'A', 'qty': 2}
del valid['sku']  # N10 deletion of required key
bad_row_batch: RowBatch = {'batch_id': 'N3', 'items': [3]}  # N11 nested item mismatch
bad_bound = retain(3)  # N12 argument outside upper bound
bad_constraint = same_kind('a', b'b')  # N13 mixed constrained alternatives
cell = Cell[int](1)
cell.set('bad')  # N14 generic class method argument mismatch
bad_duet: Duet[int] = (1, 'bad')  # N15 specialized alias mismatch
bad_patch: Patch = {'qty': 3}  # N16 Required key in partial shape
```

N06 is important: `bool` is compatible with `int` in Python's type hierarchy. The intended error there is the integer-valued `note`, not the bool value. The parser rejects bool explicitly as a runtime domain policy. A checker cannot express the full nonnegative range in these annotations. Do not claim a diagnostic against `True` unless the actual code and checker produce one for another reason.

Run each static fixture independently, after confirming interpreter and checker versions:

```sh
python -m mypy --strict --python-version 3.13 contracts.py check_positive.py
python -m mypy --strict --python-version 3.13 check_negative.py
python check_positive.py
```

Expected: first checker command exit code 0, second nonzero for the deliberately invalid cases, smoke test exit code 0. Inspect the actual diagnostic lines and compare each with N01–N16. A syntax failure, missing import, bad configuration or broken checker is not a successful negative test. Do not suppress errors or weaken a signature to make a checker green. If the positive command fails, diagnose the true cause, repair the appropriate contract, rerun both commands, and retain the original negative cases. If the checker is unavailable, document it and do not claim static gate completion.

## 13. Runtime tests, debugging and engineering verification

### 13.1 Independent test oracle

**File: `test_contracts.py`** — execute with the standard library. Expected results are derived from the contract table, not from whatever the implementation happens to return. Use `unittest` to check actual behavior and errors. Tests use synthetic fixtures only.

```python
import unittest
from contracts import Row, head, make_batch, parse_row, total_units


class ContractTests(unittest.TestCase):
    def test_normal_and_fresh_record(self) -> None:
        raw = {'sku': ' A ', 'qty': 2}
        row = parse_row(raw)
        self.assertEqual(row, {'sku': 'A', 'qty': 2})
        self.assertEqual(raw, {'sku': ' A ', 'qty': 2})
        self.assertIsNot(row, raw)
        raw['qty'] = 8
        self.assertEqual(row['qty'], 2)

    def test_zero_and_absent_note(self) -> None:
        row = parse_row({'sku': 'B', 'qty': 0})
        self.assertEqual(row['qty'], 0)
        self.assertNotIn('note', row)

    def test_null_empty_and_nonempty_note(self) -> None:
        for note in (None, '', 'fragile'):
            with self.subTest(note=note):
                row = parse_row({'sku': 'A', 'qty': 2, 'note': note})
                self.assertIn('note', row)
                self.assertEqual(row['note'], note)

    def test_missing_and_unknown_keys(self) -> None:
        for raw in ({}, {'sku': 'A'}, {'qty': 2}, {'sku': 'A', 'qty': 2, 'x': 1},
                    {'sku': 'A', 'qty': 2, 9: 'x'}, {'sku': 'A', 'x': 1},
                    {'sku': 'A', 9: 'x'}):
            with self.subTest(raw=raw):
                with self.assertRaises(ValueError):
                    parse_row(raw)

    def test_reject_non_dictionary(self) -> None:
        for raw in (None, [], 'row', 2):
            with self.subTest(raw=raw):
                with self.assertRaises(ValueError):
                    parse_row(raw)

    def test_exact_builtin_policy(self) -> None:
        class DictSubclass(dict[str, object]):
            pass

        class TextSubclass(str):
            pass

        for raw in (DictSubclass(sku='A', qty=2),
                    {'sku': TextSubclass('A'), 'qty': 2},
                    {'sku': 'A', 'qty': 2, 'note': TextSubclass('x')}):
            with self.subTest(raw=raw):
                with self.assertRaises(ValueError):
                    parse_row(raw)

    def test_reject_invalid_sku(self) -> None:
        for sku in ('', '   ', 'A' * 33, None, 4):
            with self.subTest(sku=sku):
                with self.assertRaises(ValueError):
                    parse_row({'sku': sku, 'qty': 2})

    def test_reject_bad_quantity(self) -> None:
        for qty in (-1, 10_001, True, False, '2', 2.5, None):
            with self.subTest(qty=qty):
                with self.assertRaises(ValueError):
                    parse_row({'sku': 'A', 'qty': qty})

    def test_reject_bad_note(self) -> None:
        for note in (1, [], 'x' * 81):
            with self.subTest(note=note):
                with self.assertRaises(ValueError):
                    parse_row({'sku': 'A', 'qty': 2, 'note': note})

    def test_inclusive_boundaries(self) -> None:
        row = parse_row({'sku': 'A' * 32, 'qty': 10_000, 'note': 'x' * 80})
        self.assertEqual(row, {'sku': 'A' * 32, 'qty': 10_000, 'note': 'x' * 80})

    def test_batch_membership_snapshot(self) -> None:
        rows = [parse_row({'sku': 'A', 'qty': 2})]
        batch = make_batch('B1', rows)
        self.assertIsNot(batch['items'], rows)
        self.assertIs(batch['items'][0], rows[0])
        rows.append(parse_row({'sku': 'B', 'qty': 4}))
        self.assertEqual(total_units(batch), 2)
        rows[0]['qty'] = 3
        self.assertEqual(total_units(batch), 3)

    def test_empty_batch_and_head_policy(self) -> None:
        rows: list[Row] = []
        self.assertEqual(total_units(make_batch('B1', rows)), 0)
        with self.assertRaises(ValueError):
            head(rows)

    def test_batch_limits_and_id(self) -> None:
        self.assertEqual(len(make_batch('B1', list(range(100)))['items']), 100)
        with self.assertRaises(ValueError):
            make_batch('B1', list(range(101)))
        with self.assertRaises(ValueError):
            make_batch(' ', [1])
        with self.assertRaises(ValueError):
            make_batch('x' * 33, [1])

    def test_generic_runtime_behavior(self) -> None:
        numbers = make_batch('N1', [1, 2])
        words = make_batch('W1', ['a', 'b'])
        self.assertEqual(head(numbers['items']), 1)
        self.assertEqual(head(words['items']), 'a')


if __name__ == '__main__':
    unittest.main()
```

Run inside the lab directory using the selected Python environment, without `-O`:

```sh
python -m unittest -v test_contracts
```

Expected: 14 tests pass. Subtests cover additional inputs; they are not separate top-level test counts. The tests distinguish static validity, runtime type enforcement, semantic rules and object ownership. The checker fixture verifies relationships that are not measured by this suite. For example, `head` returning an int today does not prove its annotation is correctly linked to the input; `assert_type` in a checker provides complementary evidence.

### 13.2 Controlled failure exercises

Keep a clean copy of `contracts.py` in your disposable lab, or use a small local version-control commit. Run the baseline suite first. Make one controlled change at a time, never both together. Do not edit the tests to match broken behavior.

| Fault | Temporary modification | Test expected to catch it | Reason |
|---|---|---|---|
| F01 — bool leak | Remove `type(qty) is not int or` from the quantity check | `test_reject_bad_quantity` | Bool now passes the `int` and numeric range checks |
| F02 — lost key presence | Replace `if 'note' in data:` with `if data.get('note') is not None:` | `test_null_empty_and_nonempty_note` | Explicit null is silently dropped |
| F03 — membership alias | Replace `list(items)` with `items` in the returned envelope | `test_batch_membership_snapshot` | Later append changes batch membership |

For each fault: predict result → execute tests → verify failure is the intended assertion → restore original → rerun the complete suite. If the fault survives, add an independently justified test case, do not hide the failure. Never perform fault injection on a real service. Keep the clean version; remove temporary mutation copies and caches from your own lab after recording evidence. Do not delete other people's files or use destructive commands.

### 13.3 Systematic debugging table

| Symptom | Likely cause | Correct investigation |
|---|---|---|
| `SyntaxError` near `def f[T]` | Interpreter older than 3.12 | Check `python --version`, PATH, venv; use legacy form if support is required |
| Checker rejects new syntax | Checker version/configuration mismatch | Check tool version and target Python, consult version-specific support |
| `NameError` resolving alias value | Lazy target unavailable or import cycle | Inspect declaration scope and availability; do not evaluate untrusted hints |
| `TypeError` calling alias | New alias metadata object, not class | Instantiate the underlying intended class/container directly |
| Checker missing-key diagnostic | Required item absent | Fix producer shape or justify a genuine contract change |
| Checker incompatible item type | Value and field contract differ | Check source data, preserve correct type; parse/convert explicitly if allowed |
| Non-required key fails at runtime | Access without presence guard | Guard by membership or document a default; preserve null distinction |
| `isinstance(row, Row)` raises | TypedDict is not a runtime class of records | Use explicit container and field validation |
| `bool` accepted where quantity expected | `bool` subclasses `int` | Add an explicit runtime policy and tests |
| Batch contents change unexpectedly | Reference aliasing | Distinguish outer-list copies from deep copies; define mutation ownership |
| Negative checker command nonzero but all intended cases missing | Syntax/import/configuration failure | Inspect full diagnostics; repair environment before accepting evidence |

### 13.4 Cost, memory and security review

For `parse_row`, at most three fields are traversed after the size check. String length checks limit processing; normalization copies at most 32 code points under the selected policy. Counts are bounded. With these limits, local validation has bounded work and output storage; without them, validating fields and normalizing a string cost depends on input size. No general claim about security or total request cost follows. `make_batch` takes O(n) time and O(n) auxiliary/output references for the list copy, at most 100 elements. It does not copy nested objects. `total_units` takes O(n) time and a constant number of accumulator variables, with bounded integer sizes for validated rows. `head` is O(1) for built-in lists. These are theoretical cost analyses, not benchmark results. A checker operates on source and may have its own analysis cost, independent of processing a batch.

Use explicit errors rather than `assert` for validation (assertions may be removed by optimized mode). Do not print raw sensitive data. Do not pass arbitrary unknown code to annotation introspection, dynamically generate Python from untrusted keys, or import unknown packages to solve typing issues. No external schema or server is required here. In real systems, use authorized ingestion, enforce input limits at decoding time, reject or deliberately handle unknown fields, and decide ownership for mutable records. Do not infer a production security guarantee from a local lab.

### 13.5 Lab deliverables and acceptance evidence

Retain your local implementation, tests, positive and negative checker fixtures, a short README with commands, exact Python/checker versions and dependency record, and a one-page contract decision record (why strict unknown-key rejection, why TypedDict, why a shallow list copy). Include actual outputs, exit statuses, all test cases, before/after mutation evidence and known limitations. Record each G01 requirement as pass/fail/blocked with evidence. You must independently explain one valid call, one missing-key path, one explicit-null case and one rejected static assignment. A passing runtime suite alone is insufficient for the static criteria. A blocked checker means the relevant competency is not yet verified.

## 14. Independent implementation exercises and real-world transfer

Do these without copying the lab solution or asking AI for a completed implementation. Use the same local safety boundaries, environment setup and evidence rules as §12. Each exercise is small, uses synthetic data, and requires a positive checker case and a separately executed intended-negative case. Test normal, boundary and invalid data independently. Do not use blanket ignores or unchecked casts. If a checker is unavailable, mark the static part blocked and revisit when available. No exercise requires network, paid tools, external files or large data. Clean up only learner-owned temporary files after recording evidence.

### I01 — migrate a generic selection API (foundational/intermediate)

**Purpose:** show that a syntax migration preserves behavior and static relationships. **Prerequisites:** §§3–6, M11.02. **Problem:** implement a legacy `last` using `TypeVar` and a modern version using `[T]`, accepting `list[T]` and returning `T`. Both must reject an empty list with `ValueError`. Add a generic alias for a pair of values of the same type using the new syntax. Then define a modern generic `Buffer[T]` with a per-instance list and `add(item: T)`, `last() -> T` methods. Do not introduce a mutable default list shared by instances. Use bounded local samples (max 20 elements in your test fixtures); no concurrency or persistence.

| Case | Input | Expected |
|---|---|---|
| I01-A | `[1, 5]` | Both functions return 5, static `int` |
| I01-B | `['a', 'b']` | Both return `'b'`, static `str` |
| I01-C | `[]` | Both raise `ValueError` |
| I01-D | Two independently created `Buffer[int]` | Adding to one does not affect the other's state |
| I01-E | Add a string to a `Buffer[int]` in a checker-only fixture | Intended incompatible argument diagnostic |

Guidance: write tests before migration; write the two signatures side by side; trace the last index and empty policy; decide whether `last` should expose a broader sequence capability. Hints in order: declare the parameter at definition, use the same name in input/output, initialize per-instance state in `__init__`. Verify costs: built-in list last lookup O(1), append amortized O(1), buffer storage O(n). Avoid claiming every append has constant worst-case cost. Deliver runnable legacy/modern functions and class, static fixtures, tests and a brief migration rationale (minimum Python version, type argument versus value argument, variance review). Acceptance: all cases verified, behavior preserved, and an independent explanation of why no runtime type enforcement was added.

### I02 — design a typed configuration patch (intermediate)

**Purpose:** distinguish absence, null and empty values. **Prerequisites:** §§7–8 and validation. **Problem:** design `Config` with required `name: str`, `retries: int`, and `description: str | None`. Design a partial `Patch` using `total=False` with optional `retries: int` and `description: str | None`; do not permit a name change. Write `parse_patch(raw: object) -> Patch` and `apply_patch(config: Config, patch: Patch) -> Config`. Use exact built-in dictionaries/field types, retries 0–5 excluding bool, description max 80 characters; reject unknown keys and invalid types. Return a new config without mutating inputs. Assume the initial config is a validated internal object; no persistence.

| Case | Patch (initial retries=2, description='old') | Expected |
|---|---|---|
| I02-A | `{}` | Values unchanged; distinct result dictionary |
| I02-B | `{'description': None}` | Description cleared explicitly |
| I02-C | `{'description': ''}` | Empty string retained |
| I02-D | `{'retries': 0}` | Zero retained |
| I02-E | `{'retries': True}`, `{'retries': 6}`, `{'name': 'other'}` | Reject at boundary |
| I02-F | Typed literal with description integer | Intended checker rejection |

Hints: draw a presence/value table; use membership rather than truthiness; avoid returning the raw dictionary. Test all cases plus non-dict input, long description and original state unchanged. With bounded fields, time/space costs are bounded; if constraints change, account for input and string lengths. Deliver schema, parser, application function, tests, static fixtures, and an ADR comparing a TypedDict patch with a dataclass patch. Explain why a dataclass field with default `None` may lose the difference between omission and null without another mechanism. Acceptance: separate presence semantics and runtime checks, no accidental mutation, and no unsupported checker claims.

### I03 — typed ML metric envelope (challenging)

**Purpose:** apply modern generic syntax and nested record contracts to a small AI engineering example. **Prerequisites:** §§4–10 and the guided lab. **Problem:** define a `Metric` TypedDict with `name: str`, `value: float`, and `unit: NotRequired[str]`. Define `Envelope[T]` containing `run_id: str`, `payload: T`; define `type Metrics = list[Metric]` and `type MetricEnvelope = Envelope[Metrics]`. Implement a generic envelope constructor, explicit parser for raw metric rows, and a summary function that returns a dictionary mapping metric names to values. No model training, no GPU, no external metrics provider. Limit input to 25 records per batch, name/unit to 32 characters, reject empty names, bool, non-finite numeric values and duplicates; specify whether you accept int values and explicitly convert allowed values to float. To avoid overflow from giant ints, choose and document a bounded magnitude (e.g. absolute value <= 1,000,000) before conversion. Unknown fields are errors. No missing required fields. For internal envelope construction copy only what the contract promises; document ownership.

| Case | Input | Expected |
|---|---|---|
| I03-A | `{'name': 'accuracy', 'value': 0.9}` | Valid normalized metric; omitted unit absent |
| I03-B | `{'name': 'latency', 'value': 2.0, 'unit': 'ms'}` | Present unit preserved |
| I03-C | Empty metrics list | Empty summary |
| I03-D | Duplicate names, NaN/infinity, bool, unknown key, missing value | Reject according to explicit policy |
| I03-E | Generic envelope with `str` payload | Static `Envelope[str]`, not metric envelope |
| I03-F | `Envelope[int]` passed to metric summary | Intended checker rejection |

Hints: implement the raw parser first; check numeric type before range, then finite status using `math.isfinite`; keep the envelope constructor separate from parsing; use a set or output dictionary to detect duplicate names. Use independent tests including exact 25/26 record limits and a huge integer fixture of modest allocation (e.g. `10**1000`), not resource exhaustion. Expected O(n) time and O(n) result space for bounded field lengths and ordinary dict operations, with a small bounded workload. Deliver source, tests, checker fixtures, trace of one nested record, an explanation of duplicate detection and a design note on whether to use a domain dataclass internally. Acceptance: typed and validated payload, correct metrics summary, explicit missing-versus-present policy, independent evidence for all cases. Do not claim this local exercise is a production ML evaluation pipeline.

### 14.1 Industry application map

| Area | Concrete application | What this lesson contributes | What it does not solve |
|---|---|---|---|
| Software/backend | Request and response shapes | Per-field contracts and typed envelopes | API authentication, schema validation or transport |
| Data engineering | Typed ETL rows and batch transforms | Nested row shape, generic processing | Data quality at scale, database transactions |
| ML engineering | Dataset manifests and evaluation results | Typed metric records and reusable result types | Tensor shapes, model correctness, statistical validity |
| MLOps/DevOps | Run configuration, status payloads, artifact metadata | Distinguish absence and defaults across updates | Deployment, orchestration, distributed state |
| GenAI/agent engineering | Tool argument/result records, provider adapters | Explicit payload contracts and preserved types | Tool authorization, prompt injection defense, model output validation |
| AI infrastructure | Job and resource configuration envelopes | Maintainable shared schemas and generics | GPU scheduling, capacity planning, cost measurement |

Use these skills first in the M11 module project `Projects/01-typed-validation-contracts.md`, then the stage-level reusable validation library `06-reusable-python-validation-library/`. Later interfaces can consume these records, later runtime-validation lessons can validate more complicated shapes, and later architecture modules can establish versioning and dependency boundaries. Do not reimplement those larger projects during this lesson.

### 14.2 AI-assisted coding verification

Attempt each task independently first. If an AI tool suggests a type migration, inspect the exact diff: does it change alias runtime use, variance, nullable semantics or key presence? Does it preserve the same external contract? If it suggests `Any`, `cast`, `# type: ignore`, or broad suppression, ask what evidence justifies that change and reject convenience-only weakening. Do not share credentials or real payloads. Re-run protected tests and intended-negative fixtures; verify actual diagnostics rather than trusting an agent's claim that a check passed. Ask for a counterexample, then build your own different counterexample. Independently reproduce one fix, explain each modified line, and write a new holdout test not derived from the generated implementation. A test deleted or weakened to make the suite pass is a failure of the review, not evidence of mastery.

## 15. Knowledge assessment (attempt before review)

Write explanations and small snippets without running them first. Then verify with an independent experiment or checker. These are questions, not completed answers; keep your own answers and corrections in your evidence notes.

1. What problem does `def first[T](items: list[T]) -> T` solve that `-> object` does not?
2. Translate a traditional `TypeVar` generic function into modern syntax. Which syntax requires 3.12?
3. Why is `first[int]([1])` not the normal way to call a generic function? Contrast `Box[int](1)`.
4. Draw two functions declaring `[T]` independently. Are their type parameter objects the same? Does inference bind a global variable?
5. Explain the difference between a class's type parameter and a method's own parameter.
6. Why can a mutable `Box[int]` not safely act as a box whose consumer can replace its value with any object?
7. Compare `[T: Base]` and `[T: (str, bytes)]`. Explain subtype preservation and constraint promotion.
8. Why is a bound using `str | bytes` not the same as finite constraints?
9. How does `type Rows[T] = list[T]` differ from a traditional alias with respect to runtime metadata and scope?
10. What happens if a lazy alias target is not defined when its value is accessed? Why should alias evaluation only be done on trusted code?
11. Why can `dict[str, str | int]` not encode the exact fields of a row?
12. What type of object does `Row(sku='A', qty=2)` create? Why does `isinstance(row, Row)` fail?
13. Explain the four combinations of required/non-required and nullable/non-nullable. Give one concrete business case where they matter.
14. Given a `total=False` subclass of a total TypedDict, which base fields become optional? What do `Required` and `NotRequired` override?
15. Why can `__total__` be `False` while there are required keys? What can make introspection of key sets unreliable?
16. Design a nested record and a generic envelope. Explain how `assert_type` would verify the payload type statically.
17. Why can a structurally richer record sometimes be accepted as a narrower record while an extra-key literal is rejected?
18. Why is `Mapping[str, object]` generally a safer inspection interface than `dict[str, object]` for a TypedDict?
19. When would you choose a dataclass instead of a TypedDict? Why does neither automatically enforce arbitrary types at runtime?
20. Why does `qty: int` not prohibit `True` or negative integers? How does the guided parser enforce a narrower rule?
21. What does a shallow copy of a list of rows protect? What does it leave shared?
22. How would you migrate a project that still supports 3.11? What can and cannot be backported with `typing_extensions`?
23. How would you prove that the negative fixture failed for the intended typing reasons rather than a broken environment?
24. Given a field of `NotRequired[str | None]`, write a function that distinguishes omission, null and empty text; design a test that catches conflating them.

Practical review: choose one of questions 7, 14 or 17 and create a minimal positive/negative checker pair with fresh names and data. Then demonstrate a runtime counterexample that static checking alone cannot prevent. Compare the two kinds of evidence in your own words. Do not advance solely because you can recite syntax.

## 16. Mastery verification and downstream dependencies

### 16.1 Lesson gate

Complete the table independently. A criterion must have inspectable evidence; a percentage or an AI-generated explanation alone is not sufficient. Mark each Verified / Pending / Blocked / Failed, record the artifact and command, and remediate failures. Learner gate and author-side file verification are distinct.

| Gate | Required evidence | Passing criterion |
|---|---|---|
| M05-01 | Hand-written legacy and modern function | Same runtime behavior including empty policy; correct type relationship |
| M05-02 | Generic class and independent variation | Explain type scope, class/method relationship and state ownership |
| M05-03 | Bound and constrained examples | Correct predicted inference and observed checker acceptance/rejection |
| M05-04 | Modern aliases and introspection exercise | Explain runtime metadata, lazy evaluation, and constructor limitation |
| M05-05 | Presence matrix and independent patch implementation | Required/non-required/null/empty cases are distinguished and tested |
| M05-06 | Nested and generic TypedDict fixtures | Correct specialized types and missing/wrong-key diagnostics |
| M05-07 | Guided lab G01 | All 14 tests pass and each G01 requirement has evidence |
| M05-08 | Static verification | Positive fixture passes; N01–N16 intended failures confirmed with actual diagnostics |
| M05-09 | Controlled defects and restoration | All three faults detected for intended reason, original restored, full suite passes |
| M05-10 | Independent I01–I03 tasks and holdout test | All acceptance cases pass; no weakened contracts, explain own work without AI |
| M05-11 | Compatibility and engineering review | Document supported Python/checker versions, representation and migration trade-offs, theoretical costs, security limits and evidence gaps |

Any missing static evidence, unsafe validation behavior, incorrect shape/relationship or unresolved test failure blocks the corresponding criterion. Retest after corrections. Do not mark a blocked criterion as passed. For unresolved prerequisites revisit the owning lesson, not an unrelated advanced topic. The formal module completion gate and stage standards retain authority; this local gate is a practice aid and not a replacement.

### 16.2 Evidence template for your own learning record

```text
Lesson: M11.05
Date / environment / Python / checker / dependency versions:
Workspace and exact code revision:
Admission diagnostic results:
Requirement ID -> command/input -> expected -> observed -> status:
Positive checker exit status and actual output:
Negative checker diagnostic lines mapped to N01–N16:
Runtime suite output:
F01/F02/F03 defect failures and restored suite output:
Independent exercise files, acceptance IDs and holdout test:
Chosen representation and migration rationale:
Known limitations, failed assumptions, remediation and next check:
Independent explanation (without AI):
```

### 16.3 Next lesson (after the applicable gate)

This concludes `SC01-Type-Annotations-Aliases-and-Generics/`. The next scheduled file is `../SC02-Type-Narrowing-Overloads-and-Advanced-Type-Semantics/03-type-narrowing-overloads-and-literal-types.md` (C03 23/69, M11 05/17). It develops the reasoning you previewed when distinguishing union alternatives and presence checks. Subsequent M11.11 covers variance and safe custom narrowing; M11.06–07 cover structural interfaces; M11.08–09 cover checker diagnostics and runtime validation in depth. The module project will integrate these skills. Do not treat those topics as completed merely because they were mentioned here.
