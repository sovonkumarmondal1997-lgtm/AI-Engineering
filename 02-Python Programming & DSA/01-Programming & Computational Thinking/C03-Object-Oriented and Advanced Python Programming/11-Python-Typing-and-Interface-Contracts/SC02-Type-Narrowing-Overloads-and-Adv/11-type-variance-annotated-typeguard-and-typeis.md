# 11.11 — Type Variance, Annotated, TypeGuard and TypeIs

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `11-Python-Typing-and-Interface-Contracts/`  
**Subcategory:** `SC02-Type-Narrowing-Overloads-and-Advanced-Type-Semantics/`  
**File:** `11-type-variance-annotated-typeguard-and-typeis.md`  
**Scheduled position:** C03 24/69 · M11 06/17  
**Baseline:** Python 3.13  
**Level:** Foundations to advanced application within the lesson scope  
**Suggested study time:** 5–7 hours, including lab and independent verification; extend for remediation.

## 1. Purpose, prerequisites and learning outcomes

Imagine an inference pipeline that produces image records, a monitoring component that can accept any record, and a validation component that receives a collection of uncertain values. Can a collection of image records be passed to a function accepting general records? Can the monitoring component replace one that only accepts images? If a function reports that a list contains strings, can the next component rely on that statement? These questions are different, but all concern the safety of an interface.

The first two questions involve **variance**, the relationship between types when they are supplied to generic classes or callable signatures. The third concerns **user-defined type narrowing**, a static refinement of knowledge based on a runtime predicate. `Annotated` addresses a separate concern: attaching information to a type for a tool or application that chooses to interpret it. A metadata label is not a proof that a value meets a constraint.

This lesson completes SC02. It prepares you to design protocol-based interfaces in SC03 and to distinguish checker diagnostics from runtime validation in SC04. It is not a lesson in statistics (type variance is unrelated to statistical variance), advanced concurrency, schema libraries, or complete formal type theory.

### 1.1 Prerequisite map

| Owning topic | Required knowledge | Remediation |
|---|---|---|
| C01 M02 | References, lists, tuples, dictionaries, identity and mutability | Draw two names referring to a single list; mutate it through one name |
| C01 M03–04 | Boolean conditions, early return, functions and arguments | Trace an `if/else` function accepting a union |
| C02 M06 | Explicit validation, exceptions, failure handling | Write and test a validator rejecting invalid input |
| M10 | Subclasses, substitutability, dataclasses, state ownership | Implement a base class and one meaningful subclass |
| M11.01 | Annotation vs runtime behavior, union and collection syntax | Explain why `list[str]` is not a runtime element check |
| M11.02 | Generic classes, functions, `TypeVar`, bounds | Implement a generic box and a generic first-element function |
| M11.04 | `object`, `Any`, `Never`, annotation introspection | Explain why `Any` loses information and when `get_type_hints` is appropriate |
| M11.05 | PEP 695 syntax and `TypedDict` | Translate a legacy generic function into modern syntax |
| M11.03 | Built-in narrowing, literals, tagged unions and overloads | Write a `str | int` branch and explain both inferred types |
| M08/M09 basics | Isolated environment, static checker, `unittest` | Run a local test, record interpreter/checker versions |

### 1.2 Admission diagnostic (independent)

Before reading the solutions, explain: (1) why `bool` is an `int` subclass but may be invalid as a quantity; (2) why two list references share mutation; (3) why a tuple cannot have elements appended; (4) how a `TypeVar` preserves a relationship between an input and output; (5) why a successful type check is not a proof of correct runtime behavior. If an answer is uncertain, revisit the owning lesson rather than compensating with casts.

### 1.3 Outcomes and method

After this lesson you should be able to derive the direction of variance from operations that a caller may legally perform; choose read-only, mutable, producer and consumer interfaces deliberately; explain callable parameter/return compatibility; declare variance with legacy type variables and recognize modern inference; attach and inspect metadata without confusing it with validation; implement sound `TypeGuard` and `TypeIs` predicates; test both positive and negative cases; recognize aliasing and temporal invalidation; and defend an immutable snapshot design with runtime and checker evidence.

Study sequence: predict → hand-write → run → trace → deliberately break → test → repair → explain without AI. Each D-numbered Python demonstration is standalone, with expected output in comments. Save each in a separate temporary file and use Python 3.13 without `-O`. Some demonstrations intentionally expose unsound or statically invalid operations; their comments identify them. Never mix negative checker fixtures into a passing checker target. The guided lab later has its own named files. Expected results are oracles to compare against, not proof of execution.

## 2. Subtyping and substitutability from first principles

### 2.1 Types, values and valid operations

A runtime object has a type and supports certain operations. A static type describes what the checker allows code to assume. A subtype can be used in a context expecting its supertype under the relevant type rules. Write `S <: T` to mean S is a subtype of T (this is mathematical notation, not Python syntax). If `ImageRecord <: Record`, a caller expecting a `Record` can accept an `ImageRecord`. The reverse is not guaranteed: a generic `Record` may have no image-specific attributes.

Distinguish subtype compatibility from behavioral substitutability. The former is a static relation. The latter also requires the promised semantics: if a `Record` exposes a method returning an identifier, a subtype should honor that contract, not raise an unrelated error for every call. Passing a checker establishes neither business correctness nor proper resource management. Python's gradual type system also includes `Any` and special assignability rules; the diagrams here use ordinary nominal subtypes, not every relation in the type system.

### D01 — A base and derived record

```python
# D01
from dataclasses import dataclass

@dataclass(frozen=True)
class Record:
    key: str

@dataclass(frozen=True)
class ImageRecord(Record):
    width: int

def label(record: Record) -> str:
    return record.key

image = ImageRecord('img-1', 640)
print(label(image), isinstance(image, Record))
# Expected: img-1 True
```

`label` needs only `key`; the additional width does not invalidate that assumption. `frozen=True` prevents ordinary field assignment, not arbitrary mutation of nested objects. In this small example the fields themselves are immutable scalar values. The base-class relationship comes from inheritance; structural subtyping will be covered in M11.06–07.

### 2.2 What variance describes

Now wrap the types inside another type constructor `G`. Does `S <: T` imply `G[S] <: G[T]`? The answer depends on G's contract. A single type argument can have a different variance from another type argument of the same generic type. Variance belongs to a type parameter in context, not to the name of the element type alone.

```text
Element relation:              ImageRecord <: Record

Covariant G:                  G[ImageRecord] <: G[Record]
Contravariant G:              G[Record] <: G[ImageRecord]
Invariant G:                  Neither substitution follows from ImageRecord <: Record
```

The three words describe whether the relation is preserved, reversed, or not generally available. Invariance does not mean a type accepts no subclasses of its element type when constructing values. It means a parameterized type cannot generally be substituted for a differently parameterized type just because the element types are related.

A useful derivation is to ask two questions: what can the caller retrieve, and what can the caller supply? If a container yields a value, a narrower returned value is usually safe. If it accepts a value, a wider accepted input is usually safe. A mutable container generally has both roles, making a single type parameter invariant. These are design heuristics; the actual declaration and checker rules control the static relation.

## 3. Invariance and mutable containers

### 3.1 Why `list` cannot be covariant

Assume hypothetically that `list[ImageRecord]` could be assigned to `list[Record]`. A function accepting the latter is allowed to append a plain `Record`. The original name would still be annotated as a list of images, so accessing `.width` on the appended record would fail. This contradicts the original element contract.

```text
images: list[ImageRecord] ──┐
                             ├──> same list [ ImageRecord, ... ]
records: list[Record] ───────┘       hypothetical unsafe alias
       append Record('plain') ──> [ ImageRecord, Record ]
       images[-1].width ────────> AttributeError
```

This is the reason for invariance, not a Python runtime restriction on list insertion. The interpreter does not store and enforce the element annotation for an ordinary list.

### D02 — Deliberately invalid static substitution

```python
# D02 — intentionally checker-negative; runtime counterexample
class Record:
    pass

class ImageRecord(Record):
    width = 640

def add_record(records: list[Record]) -> None:
    records.append(Record())

images: list[ImageRecord] = [ImageRecord()]
add_record(images)  # Expected checker rejection: invariant list
try:
    print(images[-1].width)
except AttributeError:
    print('element contract broken')
# Expected: element contract broken
```

Trace: initial length 1; `add_record` receives the same list object; append increases length to 2; the new last object is a base instance; lookup of `width` fails. Do not fix this by silencing the checker, changing an annotation to `Any`, or using a cast. Fix the interface or ownership policy.

### D03 — Copy into a deliberately wider collection

```python
# D03
class Record:
    pass

class ImageRecord(Record):
    pass

images: list[ImageRecord] = [ImageRecord()]
records: list[Record] = list(images)
records.append(Record())
print(len(images), len(records), images[0] is records[0])
# Expected: 1 2 True
```

The list constructor makes a new outer list. The caller chooses a wider element contract for that new list. The elements themselves are shared references, so mutating an element's internal state could still affect both collections. This is a shallow copy, not a deep copy. Copying n elements costs O(n) time and O(n) extra references; appending one element to the new list no longer changes the original list length.

### 3.2 Engineering selection

Use `list[T]` when list-specific mutation is part of the promised API. If you need only reading, use a narrower capability interface (`Sequence[T]`, or `Iterable[T]` if traversal alone suffices). If a caller requires a mutable copy of a broader type, create a new collection and document its ownership. Do not change a mutation API to read-only merely to hide an implementation that still mutates caller data.

## 4. Covariance, read-only views and immutable containers

### 4.1 A producer can return a more specific object

`Sequence[ImageRecord]` is assignable to `Sequence[Record]`. The interface lets the consumer read elements as records without supplying replacement elements. A list can implement a sequence interface; annotating it as `Sequence` neither freezes the object nor removes its runtime methods. It limits the operations promised to the typed consumer. Other aliases can still mutate the list.

### D04 — A read-only collection interface

```python
# D04
from collections.abc import Sequence

class Record:
    def __init__(self, key: str) -> None:
        self.key = key

class ImageRecord(Record):
    pass

def keys(records: Sequence[Record]) -> list[str]:
    return [record.key for record in records]

images: list[ImageRecord] = [ImageRecord('a'), ImageRecord('b')]
print(keys(images), keys(tuple(images)))
# Expected: ['a', 'b'] ['a', 'b']
```

No elements are inserted by `keys`. A list and tuple both satisfy the required sequence interface. The resulting list is new and owned by the caller. For n records, the loop performs n reads and allocates n output references; under ordinary list/tuple iteration and constant-time attribute access, time and output space are O(n). An arbitrary user-defined sequence need not have those costs.

### D05 — Read-only view is not immutability

```python
# D05
from collections.abc import Sequence

source: list[str] = ['a']
view: Sequence[str] = source
snapshot: tuple[str, ...] = tuple(source)
source.append('b')
print(len(view), len(snapshot), view is source)
# Expected: 2 1 True
```

The sequence view shares identity; the tuple has a separate immutable outer structure. The tuple cannot be extended in place, but if it contained lists those lists could still be mutated. Read-only capability, immutable outer structure, deep immutability and ownership are distinct concepts.

### 4.2 Collection variance reference

| Interface | Type-parameter variance | Meaning for design |
|---|---|---|
| `list[T]`, `set[T]`, `MutableSequence[T]` | Invariant T | Reads and writes must agree |
| `dict[K, V]`, `MutableMapping[K, V]` | Invariant K and V | Both keys and values participate in mutable operations |
| `Sequence[T]`, `Iterable[T]`, `Iterator[T]` | Covariant T | Values are produced through the declared interface |
| `tuple[T, ...]`, `frozenset[T]` | Covariant T | Outer structure immutable; not a promise of deep immutability |
| `tuple[A, B]` | Covariant in each element position | Fixed-length positions can have different types |
| `Mapping[K, V]` | Invariant K, covariant V | Keys are both supplied to lookup and exposed by iteration; values are read |
| `Callable[[A], R]` | Contravariant A, covariant R | Accept at least the inputs promised; return at least the specificity promised |

Do not infer variance from the spelling of a class name or from immutability alone. `Mapping` is the useful counterexample to the shortcut that every parameter of a read-only generic must be covariant. A custom class may impose a stricter declaration. Variance is a static rule, not the result of running `issubclass(list[str], list[object])`: parameterized built-in generics are generally not valid targets for runtime subclass/instance checks.

### D06 — Covariant mapping values and tuple positions

```python
# D06
from collections.abc import Mapping

class Record:
    pass

class ImageRecord(Record):
    pass

images: dict[str, ImageRecord] = {'a': ImageRecord()}
view: Mapping[str, Record] = images
pair: tuple[ImageRecord, str] = (images['a'], 'ok')
wide_pair: tuple[Record, object] = pair
print(len(view), isinstance(wide_pair[0], Record), wide_pair[1])
# Expected: 1 True ok
```

The mapping is still mutable through `images`; it has not become a new dictionary. Keep key type unchanged when widening values. The tuple can be viewed with wider element types, while the actual object remains the same. If a function only traverses elements and does not index or call `len`, `Iterable` may be the simpler contract; if it needs repeated traversal, do not silently promise it for all iterables (M12 owns iteration lifecycle).

## 5. Contravariance and callable contracts

### 5.1 A consumer can accept a broader object

A function that consumes any `Record` can safely substitute for one required to consume `ImageRecord`, because every image is a record. The reverse fails if callers provide plain records. This relation runs in the opposite direction to the element relation.

For a function type with one positional argument, `Callable[[A], R]`, if `S <: T`, then `Callable[[T], R] <: Callable[[S], R]`. Returns go in the ordinary direction: `Callable[[A], S] <: Callable[[A], T]`. For actual signatures, optional/default parameters, keyword names, positional-only arguments and variadic shapes also matter; those details are owned by M11.10. Here use one positional argument and one return type so the direction is visible.

```text
Caller promises to send ImageRecord and receive Record
    │
    ├── candidate A: accepts Record, returns ImageRecord  SAFE
    └── candidate B: accepts only ImageRecord, returns object
         cannot promise Record return                    UNSAFE
```

### D07 — Contravariant input

```python
# D07
from collections.abc import Callable

class Record:
    pass

class ImageRecord(Record):
    pass

def audit(record: Record) -> str:
    return 'record seen'

image_handler: Callable[[ImageRecord], str] = audit
print(image_handler(ImageRecord()))
# Expected: record seen
```

The assignment does not wrap or change `audit`. The typed contract of the caller is narrower than the original callable's ability to accept inputs.

### D08 — Covariant output and both directions together

```python
# D08
from collections.abc import Callable

class Record:
    pass

class ImageRecord(Record):
    pass

def make_image(value: Record) -> ImageRecord:
    return ImageRecord()

adapter: Callable[[ImageRecord], Record] = make_image
print(type(adapter(ImageRecord())).__name__)
# Expected: ImageRecord
```

The actual callable accepts a broader argument and returns a narrower result, so both substitutions are safe. An interface promising a record cannot be implemented by a function that sometimes returns an unrelated string. These rules support callback and model-provider adapters, but the type signature alone cannot prove that the returned image belongs to the input record or that the operation is deterministic.

### D09 — Runtime counterexample to the reverse substitution

```python
# D09 — intentionally checker-negative
from collections.abc import Callable

class Record:
    pass

class ImageRecord(Record):
    width = 640

def only_image(image: ImageRecord) -> int:
    return image.width

handler: Callable[[Record], int] = only_image  # Expected rejection
try:
    handler(Record())
except AttributeError:
    print('input contract broken')
# Expected: input contract broken
```

The error occurs because the caller was promised it could pass any record. The annotation does not change the function's parameter behavior. Review callable types by tracing the complete call, not by reading arrows from left to right without checking the direction.

## 6. Variance in user-defined generics and variance inference

### 6.1 Legacy syntax: declare the intended relationship

A legacy `TypeVar('T')` used as a generic class parameter is invariant by default. `covariant=True` or `contravariant=True` declares the respective relationship. Do not mark both true. The checker must verify that the declared relationship is consistent with how the type parameter is used. Variance flags describe class parameters; a free type variable in a generic function establishes a type relationship for a call, not a covariant or contravariant function specialization simply because its name ends in `_co` or `_contra`.

### D10 — Explicit covariant producer

```python
# D10
from typing import Generic, TypeVar

T_co = TypeVar('T_co', covariant=True)

class Source(Generic[T_co]):
    def __init__(self, value: T_co) -> None:
        self._value = value

    def read(self) -> T_co:
        return self._value

text_source: Source[str] = Source('ready')
object_source: Source[object] = text_source
print(object_source.read())
# Expected: ready
```

The constructor initializes a new object. The declared public instance API only produces values; adding a public `write(value: T_co)` method would undermine covariance. The underscore is a convention, not runtime protection. A public writable attribute of type `T_co` also creates a type-safety problem; use a read-only property or a non-public implementation detail, and don't mutate it through broader aliases. Constructor initialization is not the same as exposing an instance mutation method to an already widened caller.

### D11 — Explicit contravariant consumer

```python
# D11
from typing import Generic, TypeVar

T_contra = TypeVar('T_contra', contravariant=True)

class Sink(Generic[T_contra]):
    def write(self, value: T_contra) -> None:
        print(value)

any_sink: Sink[object] = Sink()
text_sink: Sink[str] = any_sink
text_sink.write('accepted')
# Expected: accepted
```

This class offers no method returning `T_contra`. A generic sink can consume a wider set than a text-only sink. Returning a consumed value as `T_contra` would not necessarily meet the narrow result expectation of a caller using the object as `Sink[str]`.

### D12 — An invariant read/write cell

```python
# D12
from typing import Generic, TypeVar

T = TypeVar('T')

class Cell(Generic[T]):
    def __init__(self, value: T) -> None:
        self._value = value

    def get(self) -> T:
        return self._value

    def put(self, value: T) -> None:
        self._value = value

cell: Cell[str] = Cell('old')
cell.put('new')
print(cell.get())
# Expected: new
```

Because both `get` and `put` are exposed, neither direction of widening is generally safe. This is an example of justified invariance: the class needs both operations and should not be redesigned solely to obtain covariance. If a consumer only needs to read, provide a separate read-only interface; in M11.06 you will learn how a `Protocol` can express it without unnecessary inheritance.

### 6.2 Modern syntax (PEP 695)

In Python 3.12+, a class written as `class Source[T]: ...` uses type parameters whose variance is inferred by static checkers based on their use. Conceptually, the checker compares generic specializations with broader and narrower type arguments, while holding other parameters fixed. If the narrower specialization can substitute for the broader, it can infer covariance; if the broader can substitute for the narrower, contravariance; if neither works, invariance. This is a conceptual explanation of the assignability tests, not a runtime inspection algorithm. Parameters such as `ParamSpec` and `TypeVarTuple` have special rules and are outside this lesson's inference exercise. A traditional `TypeVar` with `infer_variance=True` can request inference on supported versions; do not assume all older checkers implement it.

### D13 — Modern producer, consumer and mutable cell

```python
# D13
class Producer[T]:
    def __init__(self, value: T) -> None:
        self._value = value

    @property
    def value(self) -> T:
        return self._value

class Consumer[T]:
    def put(self, value: T) -> None:
        print(value)

class MutableCell[T]:
    def __init__(self, value: T) -> None:
        self.value = value

source: Producer[str] = Producer('data')
wide: Producer[object] = source
consumer: Consumer[object] = Consumer()
narrow: Consumer[str] = consumer
cell: MutableCell[str] = MutableCell('old')
cell.value = 'new'
print(wide.value, cell.value)
narrow.put('received')
# Expected:
# data new
# received
```

For a checker supporting PEP 695 inference and recognizing the non-public `_value` attribute, expect `Producer` covariant, `Consumer` contravariant, and `MutableCell` invariant due to the public writable attribute. The observed runtime output cannot establish those static conclusions. Compare a checker assignment for each class (see section 12). Changing private/public attribute visibility or adding a setter can change inferred variance. This means a public API change can break downstream type compatibility even when runtime tests remain green. Review the declaration rather than treating inference as an automatic design guarantee.

## 7. Annotated: metadata alongside a type

### 7.1 What it is and what it is not

`Annotated[T, metadata1, metadata2, ...]` associates one or more metadata objects with the type T. A static checker without special knowledge of the metadata treats the annotation as T. The metadata can be a string, a number, or an application-defined marker object. It is interpreted only by a library or application explicitly designed to understand it. A number annotated as positive can still be negative at runtime. `Annotated` does not create a nominal subtype, enforce a range, convert input, or reject unknown data.

The roadmap's `PositiveInt = Annotated[int, 'positive']` is a helpful contract label. It is not equivalent to a type whose values are exactly the positive integers. A framework may implement runtime validation or documentation generation based on its own conventions; those conventions are not built into Python.

### D14 — Metadata does not enforce a range

```python
# D14
from typing import Annotated

PositiveInt = Annotated[int, 'positive']

def quantity(value: PositiveInt) -> PositiveInt:
    return value

print(quantity(-5))
# Expected: -5
```

`quantity(-5)` is ordinarily acceptable to a checker that treats `PositiveInt` as `int`. The interpreter returns -5. If positive values are a business requirement, enforce them with an explicit runtime check and test the boundary. This is especially important for batch sizes, timeouts and resource budgets.

### D15 — Inspecting metadata safely

```python
# D15
from typing import Annotated, get_args, get_origin, get_type_hints

Quantity = Annotated[int, 'positive', 'units']

def consume(value: Quantity) -> None:
    pass

plain = get_type_hints(consume)['value']
rich = get_type_hints(consume, include_extras=True)['value']
print(plain is int, get_origin(rich) is Annotated)
print(get_args(rich))
# Expected:
# True True
# (<class 'int'>, 'positive', 'units')
```

`get_type_hints` resolves annotations and by default removes `Annotated` metadata. `include_extras=True` retains it. `get_origin` returns `Annotated` for a direct annotated type; `get_args` returns a tuple containing its underlying type and metadata. Use these utilities on trusted local definitions only: resolving annotations can execute code, and unresolved references may raise errors. Avoid `eval` of user-supplied annotation text. Do not assume a modern `type` alias is automatically unwrapped by every introspection utility; aliases have their own evaluation behavior.

### D16 — Metadata ordering and nesting

```python
# D16
from typing import Annotated, get_args

first = Annotated[Annotated[int, 'inner'], 'outer']
second = Annotated[int, 'outer', 'inner']
print(get_args(first), first == second)
# Expected: (<class 'int'>, 'inner', 'outer') False
```

Direct nested annotations flatten in order from inner to outer. Metadata order matters for equality, and duplicate metadata is not automatically deduplicated. This flattening does not necessarily cross a modern type-alias boundary, which avoids forcing alias evaluation. Metadata equality is not evidence that an application knows how to interpret the annotations. A tool should specify its supported markers, precedence and behavior for unknown metadata rather than assume every marker has universal semantics.

### D17 — Explicit metadata policy and runtime validation

```python
# D17
from dataclasses import dataclass
from typing import Annotated

@dataclass(frozen=True)
class Range:
    minimum: int
    maximum: int

COUNT_RANGE = Range(1, 16)
Count = Annotated[int, COUNT_RANGE]

def parse_count(raw: object) -> Count:
    if not isinstance(raw, int) or isinstance(raw, bool):
        raise ValueError('count must be an integer')
    if not COUNT_RANGE.minimum <= raw <= COUNT_RANGE.maximum:
        raise ValueError('count outside range')
    return raw

print(parse_count(16))
for candidate in (0, True):
    try:
        parse_count(candidate)
    except ValueError as exc:
        print(str(exc))
# Expected:
# 16
# count outside range
# count must be an integer
```

This example explicitly applies the same trusted policy object used in the annotation. It does not inspect arbitrary metadata dynamically, and no external library is required. The type checker still understands the return as `int`, not a mathematically restricted integer type. Excluding `bool` is a semantic policy because `bool` is an `int` subtype. The example handles ordinary synthetic data, not arbitrary hostile Python objects with custom methods. In a real input pipeline impose request size limits before deserialization and define which decoded types are accepted. M11.09 develops full boundary validation.

## 8. TypeGuard: positive user-defined narrowing

### 8.1 Why a plain boolean is often insufficient

In M11.03, `isinstance(x, str)` narrows the checker's understanding of x. Moving the same check into a helper returning `bool` is convenient, but a checker generally cannot infer a custom narrowing contract from that signature alone. It can know the result is boolean, yet may not know what that result implies about the argument. A specialized return annotation expresses the relationship between a predicate's result and the type of the argument.

A `TypeGuard[T]` predicate promises that a true result justifies treating its first explicit positional argument as T. False ordinarily leaves the original static type unchanged. It is legal for a guard to accept a broad type and narrow to a target that is not a subtype of the original parameter type; this flexibility is useful for invariant mutable containers but requires special care. The predicate returns an ordinary boolean at runtime, not a wrapper or a converted object.

### D18 — The roadmap's list guard

```python
# D18
from typing import TypeGuard

def all_text(values: list[object]) -> TypeGuard[list[str]]:
    return all(isinstance(item, str) for item in values)

values: list[object] = ['a', 'b']
if all_text(values):
    print(','.join(values))
else:
    print('not all text')
print(all_text(['a', 2]), all_text([]))
# Expected:
# a,b
# False True
```

A checker can treat `values` as `list[str]` in the true branch even though `list[str]` is not a subtype of `list[object]`. A false result does not imply there are no strings in the list; it means the guard did not establish the promised list type. `all` is true for an empty iterable (vacuous truth), so this predicate accepts the empty list. Nonempty input, string length, encoding and business rules are separate decisions. Use explicit tests for all of them where relevant.

For n list elements this guard uses O(n) worst-case time, stops at the first non-string, and holds O(1) additional working space for the generator expression and current element. It neither copies the list nor locks it. Its promise is about the checked state at that time.

### D19 — A one-way predicate for a semantic subset

```python
# D19
from typing import TypeGuard

def is_nonempty_text(value: object) -> TypeGuard[str]:
    return isinstance(value, str) and bool(value)

print(is_nonempty_text('a'), is_nonempty_text(''), is_nonempty_text(3))
# Expected: True False False
```

Every accepted value is a string, but not every string is accepted. The true result is enough to establish a string type; a false result must not exclude strings, because the empty string is one counterexample. This is a sound use of `TypeGuard[str]`. It does not encode nonemptiness in the type system after return; that requirement is a semantic property established by the runtime predicate, and a later string operation might produce an empty string again.

### 8.2 What checkers can and cannot verify

A checker can verify that a function annotated `TypeGuard[T]` returns booleans and that its declaration has the appropriate form. It generally cannot prove that the body returns true only for T. Type narrowing affects the argument expression understood by the checker, not all references to the same object. Additional predicate parameters do not independently narrow, and a method's implicit `self` or `cls` is not the narrowed explicit argument. Prefer simple local variables and small pure predicates over complex expressions or hidden state. The exact handling of aliases and complex expressions can vary between checkers.

## 9. TypeIs: positive and negative narrowing

### 9.1 The two-way contract

`TypeIs[T]` also describes a boolean predicate. Unlike `TypeGuard`, its target must be assignable to the input parameter type under the typing rules; in the ordinary non-gradual examples here this means a subtype. Its true branch retains the intersection of the original argument type and T, rather than replacing all prior information with T; its false branch removes T where the checker can represent that exclusion. In other words, the predicate must correctly distinguish membership in T for the declared input domain. It must not merely recognize a convenient subset of T. Checkers approximate intersections and complements that Python's annotation syntax cannot fully express.

For `A = str | int`, and a valid `TypeIs[str]` predicate, the conceptual true type is `A ∩ str = str`; false is `A ∩ not str = int`. These are set-reasoning notations, not new Python syntax. A predicate narrowing `object` to `str` may leave the false branch as `object`, because `object except str` has no general annotation syntax. This is not evidence that negative narrowing failed conceptually.

### D20 — Two-way narrowing on a union

```python
# D20
from typing import TypeIs

def is_text(value: object) -> TypeIs[str]:
    return isinstance(value, str)

def render(value: str | int) -> str:
    if is_text(value):
        return value.upper()
    return str(value + 1)

print(render('a'), render(4))
# Expected: A 5
```

Predict the checker type of `value` on entry, in the true branch and after the early return. The true branch is `str`; the remaining reachable path is `int`. The runtime behavior comes from `isinstance` and normal control flow, not from the return annotation. Compare to a `TypeGuard[str]` helper: in the false branch the checker would ordinarily retain `str | int`.

### D21 — Preserve narrower information in the true branch

```python
# D21
from typing import TypeIs

class Record:
    pass

class ImageRecord(Record):
    width = 640

class TextRecord(Record):
    text = 'ready'

def is_record(value: object) -> TypeIs[Record]:
    return isinstance(value, Record)

def show(value: ImageRecord | str) -> str:
    if is_record(value):
        return str(value.width)
    return value.upper()

print(show(ImageRecord()), show('ok'))
# Expected: 640 OK
```

The positive type is `ImageRecord`, not merely `Record`, because the argument could originally only be an image or a string. A guard with target `Record` would ordinarily replace the positive type with `Record` and lose the known width attribute. This distinction matters when a generic or overloaded API has already established more precise information about a value.

### D22 — Generic TypeIs for a fixed-length tuple

```python
# D22
from typing import TypeIs

def is_pair[T](values: tuple[T, ...]) -> TypeIs[tuple[T, T]]:
    return len(values) == 2

values: tuple[str, ...] = ('a', 'b')
if is_pair(values):
    left, right = values
    print(left, right)
print(is_pair(('a',)))
# Expected:
# a b
# False
```

The fixed-length tuple is a compatible subtype of the variadic homogeneous tuple. The predicate checks exactly the length condition within the declared domain. It does not inspect arbitrary runtime values to prove that they are tuples or that their elements satisfy T: callers are assumed to meet the input contract. For raw untrusted input first check the shape. The false branch generally cannot be expressed as a single tuple type for all lengths other than two, so a checker may retain the original tuple type there.

### 9.2 Comparison and choice

| Question | `TypeGuard[T]` | `TypeIs[T]` |
|---|---|---|
| Runtime return | Boolean | Boolean |
| Standard-library availability | 3.10+ | 3.13+ |
| Target relation to parameter | Need not be assignable to the input type | Must be assignable to the input type (subtype in ordinary non-gradual cases) |
| True branch | Target T (generally replaces prior type) | Intersection with original type |
| False branch | Original type, generally no exclusion | Exclude T where expressible |
| Predicate obligation | True implies T; false may still be T | True iff membership in T within input domain |
| Invariant list of objects to list of strings | Possible, with soundness risks | Not a valid declaration |
| Nonempty string as semantic subset | Appropriate | Incorrect for target `str` |
| Exact string membership | Works one-way | Prefer when both branches matter |

`TypeGuard` is not a deprecated API merely because `TypeIs` exists. Choose by the actual logical implication, not by which annotation is newer. Neither annotation changes the returned boolean, validates values automatically, nor provides a stable proof across arbitrary mutation.

## 10. Soundness, aliases and incorrect narrowing assumptions

### 10.1 Why an incorrect predicate is dangerous

Soundness in this lesson means that a predicate's runtime truth agrees with the static facts it promises within its stated input domain. The checker accepts a custom predicate as a statement about those facts. It cannot generally establish that the implementation actually satisfies the statement. A `TypeIs[str]` that always returns false may cause the checker to regard an actual string as an integer in an else branch. A `TypeGuard[list[str]]` that checks only the first element may let a later non-string reach a string operation.

### D23 — False negative violates TypeIs

```python
# D23 — deliberately unsound predicate
from typing import TypeIs

def bad_is_text(value: str | int) -> TypeIs[str]:
    return isinstance(value, str) and bool(value)

def process(value: str | int) -> str:
    if bad_is_text(value):
        return value.upper()
    return str(value + 1)

try:
    process('')
except TypeError:
    print('false branch promise broken')
# Expected: false branch promise broken
```

The declaration may pass a checker; the empty string proves it is unsound. To repair, use `isinstance(value, str)` with `TypeIs[str]`, or keep the nonempty test with `TypeGuard[str]` and explicitly handle remaining strings in the false path. Do not change the annotation solely to make the caller type-check. Write the truth table first.

### D24 — Alias mutation invalidates a successful TypeGuard

```python
# D24 — deliberate temporal counterexample
from typing import TypeGuard

def all_text(values: list[object]) -> TypeGuard[list[str]]:
    return all(isinstance(item, str) for item in values)

def demonstrate(values: list[object]) -> None:
    other = values
    if all_text(values):
        other.append(42)
        try:
            print(','.join(values))
        except TypeError:
            print('alias invalidated narrowing')

demonstrate(['a'])
# Expected: alias invalidated narrowing
```

Before the check, both references point to the same mutable list. The guard succeeds. The checker may narrow `values` but not `other`, which still has a contract permitting integers. Appending through `other` changes the actual list. A later use of the narrowed name is no longer justified. The guard is correct at check time, yet the overall program is unsafe. No concurrency is necessary for this bug. Callback calls, shared state, asynchronous suspension and external code can create the same class of problem; advanced synchronization is deferred to M19.

### D25 — Immutable snapshot plus a compatible TypeIs

```python
# D25
from typing import TypeIs

def all_text_tuple(values: tuple[object, ...]) -> TypeIs[tuple[str, ...]]:
    return all(isinstance(item, str) for item in values)

source: list[object] = ['a', 'b']
snapshot = tuple(source)
if all_text_tuple(snapshot):
    source.append(42)
    print(','.join(snapshot), len(source))
# Expected: a,b 3
```

The outer snapshot is immutable. All its elements are strings, which have immutable text content. Mutation of the original list cannot insert a new element into the tuple. `tuple[str, ...]` is a compatible subtype of `tuple[object, ...]`, so `TypeIs` is appropriate. This is a shallow snapshot; nested mutable records would require additional ownership or copying decisions. Building a tuple from a list costs O(n) time and O(n) references. A snapshot is not a universal thread-safety guarantee: concurrent changes during copying, hostile custom containers and mutable element state need separate controls. Use stable, bounded inputs and explicit ownership assumptions.

### 10.2 Safety rules for narrowing

- Test true and false cases independently; include empty collections, later invalid elements, subclasses and boundary values.
- For `TypeIs`, test both false positives and false negatives against an independently defined membership oracle.
- For `TypeGuard`, verify the implication `True ⇒ target membership`; false may still contain valid target values.
- Avoid predicates that conflate membership with business rules (`positive int`, `nonempty str`, `approved user`). Such rules are commonly one-way, not exact type membership.
- Validate or snapshot immediately before use, avoid mutation through aliases, and keep external callbacks outside the checked interval where possible.
- Avoid treating `Sequence` as proof of deep immutability. Prefer immutable value objects or explicit ownership when stability matters.
- Do not use parameterized generics in `isinstance`; check the outer shape and then inspect elements deliberately.
- A broad cast, `Any`, or suppressing a diagnostic does not make a predicate sound.

## 11. Guided practical lab — Safe typed text-batch ingestion

### 11.1 Problem, scope and prerequisites

**Level:** intermediate; associated lesson M11.11. Build a local synthetic input adapter for a model evaluation pipeline. It accepts a decoded batch of text prompts and an integer output limit, validates the shape and semantic rules, creates a stable batch, and dispatches text to a typed consumer. This is a teaching-scale synchronous library, not a production LLM gateway. It makes no network requests, stores no credentials, runs no external models, and reads no user files.

**Goals:** demonstrate a covariant read interface, contravariant callback input, `Annotated` policy metadata, a one-way guard and a two-way predicate, immutable snapshot ownership, and independent runtime/typing checks. Reuse the concepts from M11.01–05 and M11.03. Use Python 3.13, stdlib `unittest`, and one checker in an isolated environment. No external runtime dependencies.

### 11.2 Functional and behavioral contract

Inputs are decoded, ordinary Python values from a trusted decoder or synthetic fixture, not arbitrary Python objects executing hostile methods. The API receives `object` so invalid shapes can be rejected. Accept exactly built-in list or tuple containers; subclasses and arbitrary iterables are rejected. Assume exclusive ownership during copying (no simultaneous mutation); mutation after return must not affect the snapshot. Items must be exact built-in strings, each nonblank after stripping, at most 80 Unicode code points *before* stripping. Preserve text exactly, including surrounding whitespace, rather than normalize silently. The batch must have 1–8 items. The output limit must be a built-in `int` (not `bool` or an `int` subclass), in the range 1–32 inclusive. This is an illustrative item-count limit, not a token budget. All invalid inputs raise `ValueError` with the documented category message. Validate limit before batch in `dispatch_batch`; validate shape, count, element types, then text semantics in that order.

| ID | Input | Expected result |
|---|---|---|
| B01 | `['a', ' b ']`, limit 2 | `('a', ' b ')` snapshot; output limit 2 |
| B02 | `('a',)`, limit 1 | accepted, one item |
| B03 | list with 8 items, limit 32 | accepted |
| B04 | empty list or 9 items | `ValueError('batch size out of range')` |
| B05 | string or dict or arbitrary iterable | `ValueError('batch must be a list or tuple')` |
| B06 | `['a', 7]` | `ValueError('batch items must be strings')` |
| B07 | `['']` or `['  ']` or text of length 81 | `ValueError('invalid text length or blank text')` |
| B08 | `True`, 0, 33 or `'2'` as limit | type or range error; no callback |
| B09 | change original list after preparation | prepared tuple remains unchanged |
| B10 | callback can accept `object`, returns `str` | callable is valid for a string consumer |
| B11 | callback raises | original exception propagates; earlier side effects not rolled back |
| B12 | both limit and batch invalid | limit error takes precedence; no callback |

The lab does not claim that arbitrary callbacks are side-effect free. A callback can allocate memory, block, raise or perform external work. We assume authorized local deterministic callbacks for these tests. The result contains only the first `limit` items of the batch (if the limit exceeds batch length, all items). It does not retry or roll back side effects on failure.

```text
raw: object ── shape/size check ── shallow tuple snapshot
                      │                       │
                      └── failure            TypeIs[tuple[str, ...]]
                                              │
                                     explicit text policy
                                              │
                         prepared immutable tuple[str, ...]
                                              │
                        Sequence[str] + Callable[[str], str]
                                              │
                                       tuple of outputs
```

### 11.3 Workspace and execution

Create a disposable folder `typing-variance-lab` outside your curriculum files. Use a supported Python 3.13 patch release. On Windows, use the `py -3.13` launcher if `python` is not the desired interpreter. On macOS/Linux, use `python3.13` where needed. Activate a virtual environment using the M08 method; commands below assume `python` points to that environment. Record the version, executable and checker version. If package installation is restricted, do not bypass policy. The historical checker pin from previous lessons is a reproducibility target, not a latest/security recommendation.

```text
python --version
python -m venv .venv
# Activate using your platform's approved method.
python -m pip --version
python -m pip install mypy==1.15.0
python -m mypy --version
```

Install only from an approved index or verified offline package source. Keep installation optional for runtime work, mandatory for completing the static-checking evidence. Do not execute unknown commands supplied by an AI tool or untrusted repository. Save the following named files in the workspace.

### 11.4 Implement `batch_contracts.py`

Before copying the implementation, write the validation order and acceptance table yourself. Then build predicates, test them independently, add a stable snapshot, add the semantic checks and finally the callable boundary.

```python
# batch_contracts.py
from collections.abc import Callable, Sequence
from dataclasses import dataclass
from typing import Annotated, Final, TypeGuard, TypeIs

@dataclass(frozen=True)
class Bounds:
    minimum: int
    maximum: int

LIMIT_BOUNDS: Final = Bounds(1, 32)
MAX_ITEMS: Final = 8
MAX_TEXT_LENGTH: Final = 80
OutputLimit = Annotated[int, LIMIT_BOUNDS]

def is_text(value: object) -> TypeIs[str]:
    return isinstance(value, str)

def all_text(values: list[object]) -> TypeGuard[list[str]]:
    return all(is_text(item) for item in values)

def is_text_tuple(values: tuple[object, ...]) -> TypeIs[tuple[str, ...]]:
    return all(is_text(item) for item in values)

def parse_limit(raw: object) -> OutputLimit:
    if not isinstance(raw, int) or type(raw) is not int:
        raise ValueError('limit must be an integer')
    if not LIMIT_BOUNDS.minimum <= raw <= LIMIT_BOUNDS.maximum:
        raise ValueError('limit out of range')
    return raw

def prepare_batch(raw: object) -> tuple[str, ...]:
    if not isinstance(raw, (list, tuple)) or type(raw) not in (list, tuple):
        raise ValueError('batch must be a list or tuple')
    # A broad read-only element contract after checking the outer shape.
    items: Sequence[object] = raw
    if not 1 <= len(items) <= MAX_ITEMS:
        raise ValueError('batch size out of range')
    snapshot: tuple[object, ...] = tuple(items)
    if not is_text_tuple(snapshot):
        raise ValueError('batch items must be strings')
    # Type membership allows subclasses; the boundary's policy is stricter.
    if any(type(item) is not str for item in snapshot):
        raise ValueError('batch items must be strings')
    for text in snapshot:
        if len(text) > MAX_TEXT_LENGTH or not text.strip():
            raise ValueError('invalid text length or blank text')
    return snapshot

def apply_consumer(
    texts: Sequence[str],
    consumer: Callable[[str], str],
    limit: OutputLimit,
) -> tuple[str, ...]:
    # Internal helper: validated limit and stable sequence are preconditions.
    result: list[str] = []
    for index, text in enumerate(texts):
        if index >= limit:
            break
        result.append(consumer(text))
    return tuple(result)

def dispatch_batch(
    raw: object,
    limit: object,
    consumer: Callable[[str], str],
) -> tuple[str, ...]:
    checked_limit = parse_limit(limit)
    batch = prepare_batch(raw)
    return apply_consumer(batch, consumer, checked_limit)

if __name__ == '__main__':
    def describe(value: object) -> str:
        return f'[{value}]'

    source: list[object] = ['a', ' b ']
    stable = prepare_batch(source)
    source.append(99)
    print(stable)
    print(dispatch_batch(['a', 'b'], 1, describe))
```

Expected output:

```text
('a', ' b ')
('[a]',)
```

### 11.5 Walkthrough and invariants

`is_text` uses `isinstance` deliberately: rejecting string subclasses in this predicate would violate its two-way type-membership promise. The boundary separately requires exact built-in strings. `all_text` permits a list to be narrowed temporarily; it is included as a contrast and not used in the safety-critical snapshot path. `is_text_tuple` works on an immutable tuple and is compatible with tuple covariance. The `Sequence[object]` annotation expresses what the parser reads; the outer runtime check controls actual accepted shapes. It is not a proof that all elements are valid. `tuple(items)` makes a snapshot from a list; if `items` is already an exact tuple, returning the same immutable object is fine. No deep-copy promise is made.

`parse_limit` checks both type and range explicitly. `Annotated` supplies the policy metadata without magical enforcement. Both the annotation and validation reference the same frozen bounds value. `apply_consumer` is an internal helper operating on already checked inputs. Calling it directly with an invalid limit violates its precondition; it is not an external validation boundary. `dispatch_batch` validates all inputs before the first callback, then invokes at most `min(batch length, limit)` callbacks. The callback's typed result is trusted under this lab's typed-internal boundary. If callbacks came from untrusted plugins, separate capability isolation and runtime output validation would be required; a `Callable` annotation is not a sandbox.

Trace B01: `parse_limit(2)` returns 2; input list length is 2; snapshot is `('a', ' b ')`; membership succeeds; exact-string check succeeds; nonblank and length checks succeed; consumer receives each of two strings. All original whitespace is preserved. Trace B06: membership returns false at 7; a `ValueError` occurs before any callback.

Complexity for n items, total input character count L, and k = min(n, limit): snapshot and membership checks O(n) worst-case; string checks O(L) upper bound for scanning (oversized strings short-circuit before stripping); additional O(n) references and at most O(max permitted text length) transient stripping space for accepted-length strings. The callback phase has k calls, plus at most one additional sequence read for the break check, and O(k) result references, excluding the callback's work and output sizes. The input is already materialized; these bounds do not limit decoder allocation, output byte sizes, or callback execution time. At the production transport boundary bound bytes before decoding. No actual benchmark is claimed.

## 12. Independent static and runtime verification

### 12.1 Runtime tests — `test_batch_contracts.py`

Tests must derive expected outputs from the requirements, not from the implementation. Use `unittest` checks rather than external input assertions. The negative checker cases later must not be imported by these tests.

```python
# test_batch_contracts.py
import unittest
from typing import Annotated, get_args, get_origin, get_type_hints

from batch_contracts import (
    all_text, dispatch_batch, is_text, is_text_tuple,
    LIMIT_BOUNDS, parse_limit, prepare_batch,
)

class BatchTests(unittest.TestCase):
    def test_predicate_membership(self) -> None:
        class TextSubclass(str):
            pass
        for item, expected in [('', True), ('a', True), (TextSubclass('x'), True),
                               (0, False), (True, False), (None, False)]:
            with self.subTest(item=item):
                self.assertEqual(is_text(item), expected)

    def test_list_guard_late_failure_and_empty(self) -> None:
        self.assertTrue(all_text(['a', 'b']))
        self.assertTrue(all_text([]))
        self.assertFalse(all_text(['a', 7]))
        self.assertFalse(all_text([7, 'a']))

    def test_tuple_predicate(self) -> None:
        self.assertTrue(is_text_tuple(()))
        self.assertTrue(is_text_tuple(('a', '')))
        self.assertFalse(is_text_tuple(('a', None)))
        self.assertFalse(is_text_tuple((False,)))

    def test_metadata(self) -> None:
        plain = get_type_hints(parse_limit)['return']
        rich = get_type_hints(parse_limit, include_extras=True)['return']
        self.assertIs(plain, int)
        self.assertIs(get_origin(rich), Annotated)
        self.assertEqual(get_args(rich), (int, LIMIT_BOUNDS))

    def test_limit_boundaries(self) -> None:
        self.assertEqual(parse_limit(1), 1)
        self.assertEqual(parse_limit(32), 32)
        for invalid in (0, 33, -1):
            with self.subTest(invalid=invalid):
                with self.assertRaisesRegex(ValueError, '^limit out of range$'):
                    parse_limit(invalid)

    def test_limit_type(self) -> None:
        class IntSubclass(int):
            pass
        for invalid in (True, False, '2', 2.0, None, IntSubclass(2)):
            with self.subTest(invalid=invalid):
                with self.assertRaisesRegex(ValueError, '^limit must be an integer$'):
                    parse_limit(invalid)

    def test_valid_batch_preserves_text(self) -> None:
        self.assertEqual(prepare_batch(['a', ' b ']), ('a', ' b '))
        self.assertEqual(prepare_batch(('a',)), ('a',))
        self.assertEqual(prepare_batch(['x' * 80] * 8), ('x' * 80,) * 8)

    def test_invalid_shapes(self) -> None:
        class ListSubclass(list[str]):
            pass
        for invalid in ('a', {'x': 'a'}, iter(['a']), None, ListSubclass(['a'])):
            with self.subTest(invalid=invalid):
                with self.assertRaisesRegex(ValueError, '^batch must be a list or tuple$'):
                    prepare_batch(invalid)

    def test_invalid_sizes(self) -> None:
        for invalid in ([], ['a'] * 9):
            with self.subTest(invalid=invalid):
                with self.assertRaisesRegex(ValueError, '^batch size out of range$'):
                    prepare_batch(invalid)

    def test_invalid_members(self) -> None:
        class TextSubclass(str):
            pass
        for invalid in (['a', 7], [False], [None], [TextSubclass('a')]):
            with self.subTest(invalid=invalid):
                with self.assertRaisesRegex(ValueError, '^batch items must be strings$'):
                    prepare_batch(invalid)

    def test_invalid_text_semantics(self) -> None:
        for invalid in ([''], ['  '], ['x' * 81]):
            with self.subTest(invalid=invalid):
                with self.assertRaisesRegex(ValueError, '^invalid text length or blank text$'):
                    prepare_batch(invalid)

    def test_snapshot_ownership(self) -> None:
        raw: list[object] = ['a', 'b']
        batch = prepare_batch(raw)
        raw[0] = 99
        raw.append('c')
        self.assertEqual(batch, ('a', 'b'))
        self.assertIsInstance(batch, tuple)

    def test_dispatch_and_wide_consumer(self) -> None:
        seen: list[object] = []
        def consume(value: object) -> str:
            seen.append(value)
            return str(value).upper()
        self.assertEqual(dispatch_batch(['a', 'b', 'c'], 2, consume), ('A', 'B'))
        self.assertEqual(seen, ['a', 'b'])
        self.assertEqual(dispatch_batch(['z'], 32, consume), ('Z',))

    def test_validation_before_callbacks_and_precedence(self) -> None:
        seen: list[str] = []
        def consume(value: str) -> str:
            seen.append(value)
            return value
        with self.assertRaisesRegex(ValueError, '^limit out of range$'):
            dispatch_batch([], 0, consume)
        with self.assertRaisesRegex(ValueError, '^batch items must be strings$'):
            dispatch_batch(['a', 7], 2, consume)
        self.assertEqual(seen, [])

    def test_callback_failure_propagates(self) -> None:
        seen: list[str] = []
        def consume(value: str) -> str:
            seen.append(value)
            if value == 'b':
                raise RuntimeError('callback failed')
            return value
        with self.assertRaisesRegex(RuntimeError, '^callback failed$'):
            dispatch_batch(['a', 'b', 'c'], 3, consume)
        self.assertEqual(seen, ['a', 'b'])

if __name__ == '__main__':
    unittest.main()
```

Run:

```text
python batch_contracts.py
python -m unittest -v test_batch_contracts
```

Expected: 15 tests pass. This is a reproducible expectation, not a substitute for observing and recording the actual run. The tests check exact boundary behavior, predicate semantics and ownership separately from static assignability.

### 12.2 Static-positive fixture — `typing_positive.py`

`assert_type` is a checker directive that asks the checker to compare the inferred type with the expected type. At runtime it returns its first argument unchanged; it does not validate it. The fixture also includes `reveal_type` in a function that is never called by the runtime suite. Its static output is a predicted type; formatting can differ across checker versions.

```python
# typing_positive.py
from collections.abc import Callable, Sequence
from typing import TypeGuard, TypeIs, assert_type, reveal_type
from batch_contracts import all_text, is_text, is_text_tuple, prepare_batch

class Record:
    pass

class ImageRecord(Record):
    pass

def consume(record: Record) -> ImageRecord:
    return ImageRecord()

images: list[ImageRecord] = [ImageRecord()]
view: Sequence[Record] = images
callback: Callable[[ImageRecord], Record] = consume

class Producer[T]:
    def __init__(self, value: T) -> None:
        self._value = value
    @property
    def value(self) -> T:
        return self._value

class Consumer[T]:
    def put(self, value: T) -> None:
        pass

producer: Producer[str] = Producer('a')
wide: Producer[object] = producer
consumer: Consumer[object] = Consumer()
narrow: Consumer[str] = consumer

def text_guard(value: object) -> TypeGuard[str]:
    return isinstance(value, str)

def show_branches(value: str | int) -> None:
    if text_guard(value):
        assert_type(value, str)
        reveal_type(value)
    else:
        assert_type(value, str | int)
        reveal_type(value)

def show_both(value: str | int) -> None:
    if is_text(value):
        assert_type(value, str)
        reveal_type(value)
    else:
        assert_type(value, int)
        reveal_type(value)

def guard_list(values: list[object]) -> None:
    if all_text(values):
        assert_type(values, list[str])
    else:
        assert_type(values, list[object])

def guard_tuple(values: tuple[object, ...]) -> None:
    if is_text_tuple(values):
        assert_type(values, tuple[str, ...])

def is_record(value: object) -> TypeIs[Record]:
    return isinstance(value, Record)

def preserve(value: ImageRecord | str) -> None:
    if is_record(value):
        assert_type(value, ImageRecord)
    else:
        assert_type(value, str)

assert_type(prepare_batch(['a']), tuple[str, ...])
```

Run `python -m mypy --strict --python-version 3.13 batch_contracts.py test_batch_contracts.py typing_positive.py`. Expected: no errors and four reveal notes, describing `str`, `str | int`, `str`, and `int` respectively. The exact representation may vary. Run `python typing_positive.py` separately; expected no output or errors because the reveal functions are not invoked at runtime. A successful runtime import cannot confirm inferred types.

### 12.3 Static-negative fixture — `typing_negative.py`

This file is intentionally checker-invalid. Do not execute it. Each N identifier names a specific expected error. Verify that each diagnostic is caused by the intended contract and not by a missing dependency or syntax incompatibility. A nonzero exit code alone is insufficient.

```python
# typing_negative.py — checker only; do not run
from collections.abc import Callable, Mapping, Sequence
from typing import Generic, TypeGuard, TypeIs, TypeVar
from batch_contracts import is_text_tuple

class Record:
    pass

class ImageRecord(Record):
    pass

images: list[ImageRecord] = [ImageRecord()]
records: list[Record] = images  # N01: invariant list

def image_only(value: ImageRecord) -> str:
    return 'image'

handler: Callable[[Record], str] = image_only  # N02: parameter too narrow

def broad_result(value: Record) -> Record:
    return value

narrow_result: Callable[[Record], ImageRecord] = broad_result  # N03: result too broad

view: Sequence[Record] = images
view.append(Record())  # N04: read-only interface has no append

mapping: Mapping[str, ImageRecord] = {'a': ImageRecord()}
wrong_keys: Mapping[object, Record] = mapping  # N05: invariant key

T_co = TypeVar('T_co', covariant=True)
class InvalidProducer(Generic[T_co]):
    def write(self, value: T_co) -> None:  # N06: covariant parameter consumed
        pass

T_contra = TypeVar('T_contra', contravariant=True)
class InvalidConsumer(Generic[T_contra]):
    def read(self) -> T_contra:  # N07: contravariant parameter produced
        raise NotImplementedError

class Cell[T]:
    def __init__(self, value: T) -> None:
        self.value = value

cell: Cell[str] = Cell('a')
wrong_cell: Cell[object] = cell  # N08: inferred invariance

def invalid_list_guard(values: list[object]) -> TypeIs[list[str]]:  # N09: incompatible target
    return all(isinstance(item, str) for item in values)

def invalid_return(value: object) -> TypeGuard[str]:
    return 'yes'  # N10: predicate must return bool

def one_way(value: object) -> TypeGuard[str]:
    return isinstance(value, str)

def false_branch(value: str | int) -> int:
    if one_way(value):
        return len(value)
    return value + 1  # N11: false branch may still be str

def wrong_tuple_use(values: tuple[object, ...]) -> str:
    if is_text_tuple(values):
        return ','.join(values)
    return ','.join(values)  # N12: elements not proven strings
```

Run `python -m mypy --strict --python-version 3.13 typing_negative.py` separately. Expected: nonzero exit status, with diagnostics at N01–N12 (some may produce multiple diagnostics; line numbers and wording vary). If a checker fails to report a planned error, investigate its version, supported rules, import resolution and settings. Do not delete cases or add ignores to force a result. Do not infer a checker run from runtime compilation.

### 12.4 Controlled defects and test sensitivity

Use a disposable copy of `batch_contracts.py` for each defect. Make one change at a time; run the unchanged test suite, record failing test names, restore and rerun. Never mutate the curriculum file itself. These deliberately incorrect changes model errors an AI coding assistant might introduce.

| Mutation | Replace the original behavior with | Expected detector |
|---|---|---|
| M1 | In `is_text`, require `bool(value)` in addition to `isinstance(value, str)` | `test_predicate_membership` (empty string false negative), `test_tuple_predicate`, blank text error-category test |
| M2 | In `is_text_tuple`, check only `values[0]` if nonempty, treating empty as true | `test_tuple_predicate` (late invalid element); independent guard oracle |
| M3 | Remove `type(raw) is not int` restriction in `parse_limit` | `test_limit_type` (True accepted and subclass accepted; False produces wrong category) |
| M4 | Return `tuple(text.strip() for text in snapshot)` rather than the original snapshot | `test_valid_batch_preserves_text` |

The defective M2 may still be caught by subsequent exact-string checks in the final parser. The predicate itself must have independent tests, otherwise a defect in a lower-level interface can remain hidden while end-to-end tests pass. Do not weaken the downstream checks merely to make a mutation fail. Correcting a mutation means restoring the original contract, not editing the expected result to match faulty code.

## 13. Systematic debugging, design review and engineering trade-offs

Use a repeatable investigation rather than guessing. First classify the problem: incompatible static type, unsupported checker construct, runtime exception, semantic invalidity, or stale narrowing due to mutation. Reproduce with the smallest deterministic input. Trace the declared argument type, the actual object, the checker's narrowed type at the failing line, and any alias or callback that could change the value. Use `reveal_type` or `assert_type` in checker fixtures and `type`, `isinstance`, lengths and explicit unit tests in runtime code. Do not confuse an annotation object with a runtime object.

| Symptom | Likely cause | Corrective reasoning |
|---|---|---|
| `list[str]` rejected where `list[object]` expected | Invariance protects element write contract | Need only reads? use `Sequence[object]`; need wider mutation? copy into a new list |
| callback rejected although both functions return str | Input contract is narrower than required | Accept a broader input, adapt with explicit validation, or narrow caller requirements legitimately |
| inferred generic variance differs from expectation | Type parameter appears in a writable public field or consumer method | Trace allowed operations; inspect checker support; split capabilities if justified |
| `Annotated[int, ...]` accepts negative integer | Metadata is not enforced by ordinary typing | Implement explicit runtime policy and boundary tests |
| `get_type_hints` removes metadata | Default `include_extras=False` | Use trusted definitions and `include_extras=True` when metadata is required |
| TypeIs declaration rejected | Target not compatible with input type | Use a valid subtype target, immutable covariant snapshot, or justified TypeGuard |
| false branch still has union type after TypeGuard | One-way narrowing | Handle both alternatives or use a logically correct TypeIs |
| checker green, runtime failure after successful predicate | False promise, alias mutation or incorrect input assumption | Test membership, inspect object ownership, snapshot or revalidate |
| old interpreter cannot import TypeIs or parse generic syntax | Version mismatch | Backport special forms if supported; use legacy syntax when parser is older |

### 13.1 Design decision record (mini ADR)

**Context:** batch ingestion must prevent invalid text from reaching the callback and avoid retaining mutable caller data. **Options:** retain `list[object]` and trust a TypeGuard; accept a read-only sequence without copying; snapshot bounded built-in list/tuple and narrow the tuple. **Decision:** snapshot, validate every element and apply separate semantic rules. **Consequences:** O(n) extra references when copying a list; stable outer shape after return; no deep-copy guarantee for arbitrary elements; exclusive ownership during copying; type contracts still require runtime tests. If very large batches make copying unacceptable, define ownership or bounded streaming in a later module and prove its invariants. Do not remove validation for a hypothetical performance improvement without measurements and a revised threat model.

### 13.2 Review checklist for AI-generated code

Ask AI only after attempting implementation and tests. Review every signature for actual caller capabilities. Require independently authored tests for both branches, edge cases and mutation. Check that the implementation returns booleans rather than truthy objects, never claims a subset predicate is exact TypeIs, and does not weaken `TypeGuard` tests to only inspect the first item. Check all changes for casts, `Any`, broad ignores, skipped/deleted tests, mocked-away validation and metadata claims unsupported by runtime code. Keep one independent holdout case that was not shown to the generator: for instance `['valid', None]` for an all-string predicate, or a subclass with empty text. Run tests before and after reviewing changes, and explain the difference without AI. Do not share real customer prompts, tokens or credentials in the review log.

### 13.3 Industry applications and limits

| Domain | Example interface decision | Important limitation |
|---|---|---|
| Backend/API engineering | read-only request views and typed handler inputs | schema validation and authorization remain independent |
| Data engineering | `Sequence[Row]` read paths and immutable validated batch snapshots | schemas, null policies and large-data streaming require their own design |
| ML/DL engineering | producer of specialized model outputs passed to a general record consumer | type compatibility does not prove tensor shape, dtype or numerical correctness |
| MLOps/platform engineering | metadata for batch or resource budgets plus explicit range checks | runtime admission control must enforce actual limits |
| Generative AI | model-provider adapters and narrow typed response variants | external JSON, model outputs and tool arguments remain untrusted |
| Agent engineering | predicates distinguish tool success/failure types | successful narrowing does not imply user authorization or safe tool execution |
| DevOps/SRE | configuration metadata and validation of bounded settings | semantic checks do not guarantee rollout safety |

Choose the least powerful abstraction that states the contract. Generic variance is valuable when multiple implementations or caller types really vary. A simple concrete function is preferable when only one input type is supported. Avoid custom narrowing if an inline `isinstance` is clearer. Use `Annotated` when metadata has an actual consumer or provides a meaningful local contract, not as ornamental decoration.

## 14. Independent implementation exercises

Do these without copying the worked lab. Use a new subfolder for each exercise, Python 3.13, `unittest`, and the same checker configuration. Save source, tests, positive and negative checker fixtures separately. For each, include a short design decision, input/output examples, expected versus actual results, complexity assumptions, a mutation experiment and an independent explanation. Use synthetic inputs and no network, credentials or external services. Remove temporary working files only after preserving evidence and verifying their exact location.

### Exercise A — Read/write interface separation (intermediate)

**Purpose:** derive variance from actual operations. Prerequisites: M10, M11.02/05, sections 2–6. Build `Document`, `ImageDocument(Document)`, a covariant read-only `Source[T_co]`, a contravariant `Sink[T_contra]`, and an invariant `Buffer[T]` with `get`/`put`. Use ordinary classes or frozen dataclasses for records; no unnecessary inheritance among source/sink/buffer. Choose legacy syntax for this exercise so variance declarations are visible. Requirements: `Source[ImageDocument]` can serve a `Source[Document]` caller; `Sink[Document]` can serve a `Sink[ImageDocument]` caller; `Buffer[ImageDocument]` cannot be widened to `Buffer[Document]`; successful operations preserve the expected object identity. Inputs are constructed documents, output is a document or recorded key. State is local; do not expose a public mutable attribute in the source. Example: read image with id `'i1'` through broad source; output id `'i1'`. A sink can collect keys in its own list. Test empty key policy if you choose one; otherwise document it as accepted. Test two separate buffers; mutation of one must not change the other. Complexity is O(1) per simple read/write (append amortized O(1) for built-in list), O(n) for retained sink history. Acceptance: positive checker assignments pass; reverse/invariant assignments fail at intended lines; 5+ independent runtime tests pass; explain why adding a public setter changes the type safety. Hint 1: list operations imply both input and output. Hint 2: constructor input is different from a mutating public method. Hint 3: the sink does not return its type parameter.

### Exercise B — Predicate truth table and exact membership (intermediate)

**Purpose:** learn two-way predicate soundness. Prerequisites: sections 7–10, union narrowing. Implement `is_number(value: str | int) -> TypeIs[int]` using exact membership in the type-system sense (bool is an int subtype), and `is_positive_quantity(value: object) -> TypeGuard[int]` with the semantic requirement of positive built-in integers excluding bool. Define `normalize(value: str | int) -> str` with both branches; no coercion of arbitrary objects. Demonstrate `Annotated[int, ...]` for the business policy but enforce it explicitly. Inputs: `True`, `False`, `0`, `-1`, `1`, `''`, `'42'`, `None` for broad guard; for TypeIs use only values in its declared union. Example: `is_number(True)` is true; `is_positive_quantity(True)` false. Write a table of expected membership and semantic validity before coding. Verify both branches with `assert_type`. Deliberately introduce a TypeIs implementation that excludes bool or zero and detect the false negative using the table. A checker may accept the incorrect implementation; the runtime test must fail. Acceptance: all table cases pass after correction, no unsupported casts, and you can explain why `TypeIs[int]` is not appropriate for positive quantities. Complexity: constant number of checks for normal scalar input, ignoring unbounded integer/string representation costs. Hints: `isinstance` is not exact `type` identity; membership and business validity are different predicates.

### Exercise C — Stable feature-record batch (advanced)

**Purpose:** combine ownership, covariance, metadata and predicate contracts. Prerequisites: entire lesson; M11.05 records and M10 frozen dataclasses. Implement a synthetic feature ingestion library using a frozen dataclass `Feature(name: str, value: int)`, a covariant `Sequence[Feature]` read path, a callable accepting `object` and returning a text audit message, a two-way predicate `is_feature(value: object) -> TypeIs[Feature]`, and `Annotated` for a batch-size policy. Accept only exact built-in list/tuple of already-constructed feature objects; explicitly validate nonblank names, name length ≤40, integer value 0–100 (exclude bool), maximum 16 elements and nonempty batch. Decide and document whether subclasses are permitted at the boundary independently of the TypeIs membership predicate; for this exercise reject subclasses so there is no hidden method behavior. Build a tuple snapshot then validate every member; because dataclass annotations alone do not validate fields, reject malformed synthetic instances before any callback. Example: `[Feature('age_bucket', 3)]` returns a tuple containing that feature; a list with a string in the last position raises a documented `ValueError`. Test the empty batch, maximum batch, overlimit, bad type/value, alias mutation of the original list, callback failure and no callback on invalid data. State the assumed exclusive ownership during copy and the limits of frozen objects. Use explicit type checks for field values at runtime (a typed field can still be incorrectly constructed in dynamic code); do not use `Any` to evade checker fixtures. Complexity: O(n) snapshot and item checks plus name scanning, O(n) extra references, callback cost separate. Acceptance: 10+ runtime tests, positive and intended-negative fixtures, one failing mutation that checks only the first record, and an independent ADR explaining why a stable snapshot is preferred. Hints: narrow the outer container first, then membership, then semantics; a metadata marker does not validate the fields; a callback receives only fully validated data.

## 15. Knowledge assessment (answer before checking)

1. What does S <: T mean, and how is it different from behavioral substitutability?
2. Define covariance, contravariance and invariance with a single subtype pair.
3. Why is `list[ImageRecord]` not assignable to `list[Record]`?
4. Why can `Sequence[ImageRecord]` substitute for `Sequence[Record]`?
5. Does a `Sequence` annotation make a list immutable?
6. What is the difference between an immutable tuple and deep immutability?
7. Why are mapping values covariant but keys invariant in `Mapping`?
8. A caller accepts `Callable[[ImageRecord], Record]`. Is a callable accepting `Record` and returning `ImageRecord` valid?
9. Why does a function accepting only images not satisfy a general-record consumer contract?
10. When is a type variable of a legacy generic class invariant by default?
11. How does Python 3.12 generic class syntax change variance declarations?
12. Can runtime execution of a generic assignment prove inferred variance?
13. What does `Annotated[int, 'positive']` promise to an ordinary checker?
14. How do you retrieve metadata with `get_type_hints`?
15. Why must annotation introspection be limited to trusted definitions?
16. What happens in the false branch of a TypeGuard predicate?
17. What happens in both branches of a sound TypeIs predicate?
18. Why is `TypeIs[list[str]]` invalid for `list[object]`?
19. Why is `isinstance(x, str) and bool(x)` a bad implementation of `TypeIs[str]`?
20. What is the positive branch type when a `TypeIs[Record]` predicate accepts an argument originally typed `ImageRecord | str`?
21. Why does an empty list satisfy an all-string guard?
22. Why can an alias invalidate an otherwise correct guard without another thread?
23. What does a snapshot protect and what does it not protect?
24. Why should business rules for nonblank text be tested separately from type membership?
25. Why can a checker approve a lying predicate?
26. Which tests prove the lab has not silently altered valid whitespace?
27. How do you independently verify an intended-negative checker fixture?
28. When is ordinary inline `isinstance` preferable to a custom predicate?

### Review answers (open after independent attempt)

1. A subtype is statically substitutable in a supertype context; behavioral compatibility also requires fulfilling promised semantics.
2. Covariance preserves the relation, contravariance reverses it, invariance does not allow the substitution generally.
3. The broad alias could append a base record without image fields.
4. The consumer reads records; more specific returned elements are valid.
5. No; other aliases can mutate it.
6. A tuple cannot change its element slots but its elements may be mutable.
7. Keys are supplied to lookup and produced by iteration; values are produced through the read interface.
8. Yes, both input and output directions are safe.
9. The caller may supply a plain record.
10. Without a variance declaration or supported inference request.
11. A checker infers variance from parameter usage in the class.
12. No, annotations are not generally runtime-enforced.
13. The underlying int type, with extra metadata a tool may interpret.
14. Use `include_extras=True`.
15. Resolving annotations can execute code and fail on unresolved names.
16. Generally the original type remains.
17. True intersects with the target; false excludes it where representable.
18. Mutable lists are invariant; the target is not a compatible subtype.
19. Empty strings are strings but the function returns false.
20. `ImageRecord`.
21. No element violates the universal predicate.
22. The alias can mutate the same object after the check.
23. Outer structure stability after copying; not deep immutability, safe concurrent copying, or trustworthy arbitrary objects.
24. Nonblankness is a semantic constraint on strings, not exact string membership.
25. The checker trusts the declared logical implication and generally cannot prove the body.
26. The independent expected tuple containing `' b '` and the M4 defect experiment.
27. Run the fixture separately with the recorded checker version/config, check each intended location and reason, and distinguish missing-tool/import errors.
28. When the check is local, clear and not reused enough to justify a helper.

## 16. Compatibility, mastery and downstream dependencies

### 16.1 Version compatibility

| Feature | Stdlib/language introduction | Older-version consideration |
|---|---|---|
| `TypeVar`, `Generic`, legacy variance flags | Python 3.5 typing | Use version-compatible syntax and checker; do not target unsupported environments for new work |
| Built-in collection generic syntax and subscriptable `collections.abc` generics | Python 3.9 ordinary runtime usage | Legacy `typing.List`, `typing.Sequence`, etc. where required |
| `Annotated`, `get_type_hints(include_extras=True)` | Python 3.9 | Compatible `typing_extensions` backports on supported older versions; verify introspection behavior |
| `TypeGuard`, union `X | Y` syntax | Python 3.10 ordinary runtime use | `typing_extensions.TypeGuard` (introduced in 3.10.0.0 release family); use legacy union expressions when required |
| `assert_type`, `reveal_type` runtime helpers | Python 3.11 | Compatible backports or checker-only directives |
| PEP 695 class/function parameter syntax and `TypeVar(infer_variance=True)` | Python 3.12 | Use `Generic[T]`, legacy type variables and explicit flags for earlier parsers |
| `TypeIs` | Python 3.13 | `typing_extensions.TypeIs` introduced in 4.10.0; choose a release supporting your interpreter and checker |

A future-annotations import does not backport the Python 3.12 generic-class or function grammar. A backport provides a runtime typing object, not a new Python parser or an upgraded checker. Checkers must understand the relevant feature for static behavior to be verified. Use one explicit configuration and record actual versions, not an assumption that installing a newer runtime package fixes an old checker. For this lab use stdlib imports with Python 3.13. If you need a compatibility branch, explicitly test it in each supported interpreter; do not assume an import success proves feature parity. M08 and M24 own environment and version-management details.

### 16.2 Completion evidence and mastery gate

| Gate | Independent evidence required |
|---|---|
| G01 | Draw and explain all three variance directions for a subtype pair |
| G02 | Reproduce list alias counterexample and repair without `Any` or casts |
| G03 | Demonstrate valid Sequence/Mapping substitutions and explain key invariance |
| G04 | Verify callable input/output direction with positive and negative checker cases |
| G05 | Declare legacy variance and explain inferred variance of a producer, consumer and mutable cell |
| G06 | Inspect Annotated metadata and show that explicit validation, not metadata, rejects invalid data |
| G07 | Predict and verify both branches of TypeGuard and TypeIs; preserve narrower original information |
| G08 | Test correct membership and incorrect subset predicates, including false negatives and late invalid elements |
| G09 | Demonstrate alias invalidation and repair using stable snapshots; justify complexity and ownership limits |
| G10 | Run all lab runtime tests and static fixtures, record intended diagnostic locations, detect controlled defects and rerun restored suite |
| G11 | Complete independent exercises and explain design, tests, limitations and every code change without AI |

Record: date, actual interpreter and checker versions, operating system, file hashes or commit, commands and exit statuses, expected/observed outputs, failures, repairs, assumptions and unresolved requirements. Keep evidence free of real credentials and sensitive records. Do not mark a gate passed if a tool is missing or the result is only expected; document blocked status and rerun when authorized tooling is available. Learner completion is distinct from file authoring and review. A failed critical test or unresolved incorrect predicate is blocking; revisit the smallest owning section and repeat the full verification after repair.

### 16.3 Next scheduled dependency

Next: `../SC03-Protocols-Interfaces-and-Callable-Contracts/06-protocols-interfaces-and-dependency-inversion.md`. It builds on variance and substitutability to define minimal collaborator contracts. M11.07 develops nominal vs structural typing and test doubles; M11.10 develops complete callable signatures; M11.08 and M11.09 own diagnostics and runtime validation; the module project `../Projects/01-typed-validation-contracts.md` integrates these skills. M12 uses typed lazy sequences and wrappers; M13 extends collection protocols; M16 develops architecture and dependency boundaries. Do not treat the current lab as the final module project or a replacement for those later lessons.
