# 08 — Dataclasses and Data Models

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `10-Object-Oriented-Programming-and-Data-Modelling/`  
**Subcategory:** `SC03-Dataclasses-Enums-and-State-Modelling/`  
**Position:** Category 08/69 · Module 08/18 · SC03 01/04  
**Learning baseline:** Python 3.13; standard library only.  
**Suggested study time:** 2–3 hours, plus remediation if required. Work at your own pace; evidence matters more than hours.

## 1. Purpose and learning outcomes

In previous lessons you learned to build classes manually: define an initializer, store instance attributes, add methods, enforce business rules and collaborate with other objects. A recurring problem is that many objects primarily represent structured information. For example, a dataset manifest entry may contain a dataset identifier, a row count and a schema version. Most of its implementation may consist of assignments and predictable representations rather than complex algorithms.

A dataclass is a regular Python class processed by a standard-library class decorator. It can generate common methods from a declared set of fields. The benefit is not that it makes Python statically typed or magically guarantees correctness. The benefit is that it makes a record's shape visible and removes repetitive implementation when the generated behavior matches the intended contract.

At the end of this lesson you should be able to:

- Translate a small domain requirement into fields, field types, defaults and behavior.
- Implement a manual data-oriented class, then compare it with a dataclass.
- Explain when `@dataclass` runs and when the generated initializer runs.
- Predict generated initialization, representation and equality, including different concrete classes.
- Inspect field declarations and distinguish class attributes, instance attributes and field metadata.
- Use `fields()` and `asdict()` on appropriately bounded models; explain their limitations.
- Demonstrate that annotations do not convert or validate runtime inputs.
- Separate a validated boundary from a simple data record, and choose a regular class when state must be protected through operations.
- Test defaults, equality, independent instances, malformed inputs and explicit projections.

**Scope:** ordinary mutable dataclasses with scalar defaults, a metadata introduction, and simple nested data. M10.09 owns default factories, frozen models and `__post_init__` validation; M10.10 owns advanced configuration and `attrs`; M10.11 owns enums and state machines. M11 owns formal typing; M12 owns full decorator mechanics; M13 owns custom equality, hashing and construction protocols. These later topics are not prerequisites for this lesson.

## 2. Prerequisites and admission diagnostic

Revisit [10.02 — self and initialization](../SC01-Classes-Objects-Attributes-and-Methods/02-self-instance-methods-and-init-from-first-principles.md), [10.03 — class and instance attributes](../SC01-Classes-Objects-Attributes-and-Methods/03-class-and-instance-attributes.md), [10.04 — alternative constructors](../SC01-Classes-Objects-Attributes-and-Methods/04-classmethod-staticmethod-and-alternative-constructors.md) and [10.05 — encapsulation and composition](../SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/05-encapsulation-abstraction-and-composition.md). Lessons 10.06–07 support the short inheritance caution. Review M02 object identity and mutability, M04 function signatures, M06 explicit validation and M09 basic unit tests as necessary.

| Diagnostic (without AI) | Evidence of readiness | Remediation |
|---|---|---|
| Build a class `Record` with `key` and `count=0` | Two instances have independent scalar attribute bindings | 10.02–03 |
| Explain `a is b` and `a == b` for separate lists | Distinguish object identity from value comparison | M02 |
| Write a function with required and optional parameters | Explain missing, extra and duplicate arguments | M04 |
| Validate an exact nonnegative integer | Reject `True`, `-1`, `"3"` with suitable exceptions | M06, 10.05 |
| Write one independent test with a literal expected value | Show failing behavior and then a passing correction | M09 |

If a diagnostic fails, implement another small example and explain it before moving forward. This lesson assumes no formal knowledge of type annotations or decorators; their minimal syntax is explained locally.

## 3. How to study and run the examples

Create a disposable local workspace outside the curriculum repository. Use the interpreter from your prepared M08 environment. `python --version` should report a supported Python 3.13 patch release; `python3` or `py -3.13` may be appropriate on your operating system. Record the actual interpreter and OS using `python -c "import platform; print(platform.python_implementation(), platform.platform())"`. Do not install `dataclasses` from a package index: it is part of the baseline standard library.

Every Python fence D01–D10 is a complete standalone script. Save one at a time as `demo08.py` in your temporary workspace, then run `python demo08.py`. Run D10 with `python demo08.py -v`. Avoid naming your script `dataclasses.py`, `typing.py`, `inspect.py`, `json.py` or `unittest.py`, as it may shadow the intended module. Do not run with `-O`: D02 uses teaching assertions. Expected-output fences describe predictions, not your execution evidence. Record actual outputs, deviations, test results and explanations yourself.

Use synthetic identifiers and counts only. No real files from a company, credentials, network, GPU, database or model inference are required. Keep collections small (at most 20 records in exercises), input strings bounded, and work local. Clean up only files that you created. The [Python dataclasses API documentation](https://docs.python.org/3.13/library/dataclasses.html) is the functional reference for this lesson.

Study in this order: draw the data model → implement the manual form → predict the generated methods → run a minimal example → change one input → trace equality and mutation → validate data entering the application → write regression tests → complete independent exercises. Do not start by memorizing every decorator option.

## 4. From domain requirements to data-oriented classes

### 4.1 Why a dictionary is sometimes not enough

Suppose a warehouse needs to report the stock count of two products. A dictionary such as `{"sku": "A", "qty": 2}` is already a useful record. It is compact, compatible with many data-processing tools, and suitable for an intermediate mapping. But two unrelated producers might use `quantity` and `qty` for the same field, omit a key, or attach unrelated data. A class gives a named type and a conventional place to declare the fields, defaults and related behavior. That is an opportunity to define a contract, not automatic enforcement of every contract.

A data model describes the information an application needs, its meaning, constraints and relationships. It is a deliberate simplification of reality. A Python data model in this lesson means an application-level representation, not the interpreter's special-method protocol system (the subject of Module 13).

| Term | Meaning | Inventory example |
|---|---|---|
| Record | Named group of related data | SKU and observed quantity |
| Field | Declared part of a dataclass model | `sku`, `qty` |
| Attribute | Name accessed through an object | `item.qty`, including non-field attributes |
| Annotation | A declaration of intended type | `qty: int` |
| Default | Value used when caller omits an argument | Quantity defaults to zero |
| Entity | Domain concept distinguished by a stable business identity | A stock item associated with a SKU in an inventory |
| Value-oriented model | A representation compared by meaningful contents | A snapshot of SKU and quantity at a particular observation |
| Invariant | Condition that must hold for valid state | Quantity is an integer, nonnegative, within an agreed range |

The same SKU may appear in two snapshots with different quantities. They represent observations of the same business item, but are different values. Two separate Python instances may represent equal observations. The system must specify whether equality means same observation, same business identifier, or same object; do not let accidental default behavior decide an identity contract.

A strict value object is typically designed to be immutable and to compare by value. Here we start with mutable **value-oriented records**. They are not yet strong immutable value objects. An entity with evolving state may be better served by a regular class with operations such as `reserve()` than a mutable dataclass with unrestricted quantity assignment.

### 4.2 D01 — A manual data-oriented class

Start with a requirement: represent a SKU and its observed quantity, defaulting to zero, and provide a display label. The manually implemented class exposes both attributes. This is a trusted teaching record, not an inventory aggregate enforcing stock invariants.

```python
class ManualItem:
    def __init__(self, sku: str, qty: int = 0):
        self.sku = sku
        self.qty = qty

    def label(self) -> str:
        return f"{self.sku}: {self.qty}"


a = ManualItem("A", 2)
b = ManualItem("A", 2)
print(a.label())
print(vars(a))
print(a is b, a == b)
b.qty = 4
print(a.qty, b.qty)
```

Expected output:

```text
A: 2
{'sku': 'A', 'qty': 2}
False False
2 4
```

The initializer creates attributes for each receiver. A string or integer can be referenced by more than one object, but rebinding `b.qty` does not rebind `a.qty`. The class inherits the ordinary identity-oriented equality behavior of `object` because it defines no comparison method. Its default representation is not a useful stable data display. To make value comparison and developer-friendly representation available in this manual class, you would have to define them explicitly. The lesson does not require you to implement special methods yet.

Imagine repeating that implementation for twenty record types. Field names appear in signatures, assignments, representation code and comparisons. If you add a field but forget one of those places, the code can silently disagree about what an object contains. A dataclass reduces some of that repetition.

## 5. Your first dataclass

### 5.1 Syntax and field declaration

The `dataclasses` module has been in the standard library since Python 3.7. The examples use the Python 3.13 baseline; in particular, built-in generic annotations such as `list[str]` require Python 3.9 or later in the ordinary runtime syntax used here. Do not assume identical representations or generated comparisons across all versions. `from dataclasses import dataclass` imports the decorator. Place `@dataclass` immediately above the class definition. Inside the class, `sku: str` declares a field with the intended type `str` and no default; `qty: int = 0` declares a field with intended type `int` and default zero. `:` is an annotation, while `=` gives a value to the name in the class body. The annotation and default perform different jobs.

The normal decorator settings create an initializer, representation and equality method if the corresponding methods have not already been defined by the class. Ordinary methods that you write remain usable. Nothing requires all logic to be generated; a dataclass is not a separate object system. The normal settings correspond to `init=True`, `repr=True` and `eq=True`; ordering is off (`order=False`), and instances are mutable (`frozen=False`). You may see these options in existing code. For now leave them at their defaults rather than changing behavior without a contract. Advanced configuration, including `compare=False` and `repr=False` on individual fields, is treated in File 10.

### 5.2 D02 — Original roadmap example

Predict the two assertions before executing the example.

```python
from dataclasses import dataclass, asdict


@dataclass
class Item:
    sku: str
    qty: int = 0


assert Item('A', 2) == Item('A', 2)
assert asdict(Item('A')) == {'sku': 'A', 'qty': 0}
print(Item('A'))
print(Item('A', 2) == Item('A', 2))
print(asdict(Item('A')))
```

Expected output:

```text
Item(sku='A', qty=0)
True
{'sku': 'A', 'qty': 0}
```

There is no handwritten initializer here, yet the call works. The first assertion compares two distinct objects using generated value equality. The second tests the dictionary conversion against a literal expected record. A teaching assertion can disappear in optimized mode; it is not a substitute for rejecting malformed input in an application.

The equivalent *conceptual* initializer for these two ordinary fields is `def __init__(self, sku: str, qty: int = 0): self.sku = sku; self.qty = qty`. This describes observable assignment behavior for this example; it is not a promise about the source text of generated functions. The real dataclass can have more options and different initialization behavior.

### 5.3 Class and object diagram

```text
                       class object Item
              fields: sku (str), qty (int, default 0)
                 generated init, repr, eq methods
                         /                 \
             instance of/                   \instance of
                       v                     v
                 Item object A          Item object B
                 sku --> 'A'            sku --> 'A'
                 qty --> 2              qty --> 2
                    ^                       ^
                    a                       b
```

For two separately constructed `Item('A', 2)` instances, the generated methods belong to the class, while each instance has its own attribute bindings. The diagram does not imply that Python makes unique copies of immutable strings and integers or that these are literal memory addresses. The two object identities differ even when their fields compare equal.

## 6. What happens when Python executes `@dataclass`?

A decorator is a callable applied to a definition. A simple class decorator receives the newly created class, can inspect or modify it, and returns the object that becomes bound to the class name. Here, with normal settings, `dataclass` adds behavior to the original class and returns it. Class creation and the construction of instances are separate events.

```text
Load module
  -> execute class body (annotations, defaults, ordinary methods)
  -> create class object
  -> apply dataclass decorator
  -> inspect declared fields and supply selected methods
  -> bind resulting class to its name
Later: Item('A', 2)
  -> normal object construction and generated initialization
  -> instance with sku and qty bindings
```

The decorator does not run again for every instance. The generated initializer binds the arguments at each call and assigns the field values. Field declaration order is meaningful: it affects ordinary positional parameters and the default generated representation and comparison. Full decorator evaluation and more advanced options are studied later.

### D03 — Inspect the transformed class

```python
from dataclasses import dataclass, fields, is_dataclass
from inspect import signature
from typing import ClassVar


class Record:
    key: str
    count: int = 0
    source: ClassVar[str] = "warehouse"
    note = "not a field"

    def label(self) -> str:
        return f"{self.key}: {self.count}"


original = Record
Record = dataclass(Record)
r = Record("A", 2)
print(Record is original)
print(is_dataclass(Record), is_dataclass(r))
print(signature(Record))
print([f.name for f in fields(r)])
print(vars(r))
print(r.source, r.note, r.label())
```

Expected output on the lesson baseline:

```text
True
True True
(key: str, count: int = 0) -> None
['key', 'count']
{'key': 'A', 'count': 2}
warehouse not a field A: 2
```

`Record = dataclass(Record)` demonstrates the basic transformation without `@` syntax. `original` still refers to the same class object for these settings. Do not generalize this identity behavior to every decorator configuration: advanced `slots=True`, for example, returns a new class. That is outside today's implementation scope.

`is_dataclass()` accepts a dataclass class or instance and returns a Boolean. `fields()` returns a tuple of field-description objects for a dataclass class or instance; invalid inputs raise `TypeError`. Use the documented `.name`, `.type`, `.default` and `.metadata` attributes, not private dataclass internals. `inspect.signature()` is a diagnostic tool for the callable's parameters; the printed formatting can vary across versions. The ability to inspect a signature does not make runtime values conform to annotations.

The unannotated `note` is a normal class attribute, not a field. `ClassVar[str]` explicitly communicates that `source` is class-level; the dataclass excludes it from its ordinary fields. `ClassVar` is not a runtime immutability mechanism. There is also a special init-only declaration (covered in M10.10); for this introductory lesson, ordinary annotated variables are the fields. A function like `label` is ordinary class behavior, not a field.

## 7. Defaults and the generated initializer

### 7.1 Required versus optional arguments

A field without a default generally becomes a required argument in the normal generated initializer. A field with a scalar default becomes an argument that may be omitted. Use keyword arguments when several fields have similar types, so the meaning of values is clear at the call site.

For the plain positional-or-keyword case, a required field cannot follow a defaulted field in the effective initializer parameter order. Python rejects such a dataclass at decoration time. Keyword-only configuration changes some of the rules; that is M10.10, not a reason to complicate a beginner's model.

A scalar default such as `0`, `False` or a short immutable string is appropriate when a genuine application default exists. A default is a decision about omission, not a rule that missing values should always become zero. For example, a failed sensor reading is not necessarily a measurement of zero; choose a representation that preserves meaning. Do not introduce mutable list or dictionary defaults using `=[]` or `={}`. Python 3.13 dataclasses reject unhashable defaults as an approximation for mutable-default detection, not a proof that every accepted default is safe. M10.09 handles per-instance defaults and nested state properly.

### D04 — Defaults, argument binding and an invalid declaration

```python
from dataclasses import dataclass
from inspect import signature


@dataclass
class ManifestRow:
    dataset: str
    rows: int
    schema_version: int = 1


print(signature(ManifestRow))
a = ManifestRow("train", 20)
b = ManifestRow(rows=0, dataset="holdout", schema_version=2)
print(a)
print(b)
print(vars(a))
try:
    ManifestRow("train")
except TypeError:
    print("missing rows: TypeError")
try:
    @dataclass
    class Broken:
        qty: int = 0
        sku: str
except TypeError:
    print("default before required: TypeError")
ManifestRow.schema_version = 9
print(a.schema_version, ManifestRow("new", 0).schema_version)
```

Expected output:

```text
(dataset: str, rows: int, schema_version: int = 1) -> None
ManifestRow(dataset='train', rows=20, schema_version=1)
ManifestRow(dataset='holdout', rows=0, schema_version=2)
{'dataset': 'train', 'rows': 20, 'schema_version': 1}
missing rows: TypeError
default before required: TypeError
1 1
```

Trace the last line carefully. The generated initializer captured the default argument when it was created. Editing the class attribute after decoration does not rewrite that function's stored default or the existing instance's attributes. This is not a recommended configuration technique. Change source definitions deliberately, test the new contract, and create new records. The missing argument and broken declaration are two different failure times: the first occurs at construction, the second during decoration.

An explicit `__init__` defined by the class is not replaced by the ordinary dataclass initializer generation. If you write it manually, you own the assignments and must preserve the declared fields. A generated dataclass initializer also does not automatically call a non-dataclass base initializer. Do not blindly convert a hierarchy from File 07 into dataclasses; revisit this integration in M10.09–10.

## 8. Generated representation, equality and identity

### 8.1 Developer-facing representation

`repr(x)` provides a developer-facing representation. The normal dataclass representation displays the class name and fields included in representation order, using their representations. `print(x)` uses the string protocol; for a plain dataclass without a custom string method, the representation is normally used. A representation helps debugging but is not a wire format, security filter or guaranteed reconstructible expression. A sensitive field can leak via the default representation. Use synthetic data; choose deliberate log projections instead of logging arbitrary objects. Advanced `repr=False` field configuration is introduced later and does not make a secret inaccessible.

### 8.2 Equality versus business identity

Normal generated equality checks that the objects have the same concrete class and that their participating field values compare equal. For Python 3.13, the generated comparison operates on individual fields (earlier versions commonly used a tuple comparison). With ordinary strings and integers the results are straightforward; unusual equality behavior, including some non-reflexive numeric values, can differ. Do not treat tuple expansion as an exact implementation across versions. Full comparison dispatch is M13.02–03.

| Question | Mechanism | Meaning |
|---|---|---|
| Same object? | `a is b` | Identity, never a business comparison |
| Same declared snapshot values? | `a == b` | Generated comparison for these dataclasses |
| Same inventory product? | `a.sku == b.sku` | Explicit domain identifier comparison |
| Can a record be a dict key? | `hash(a)` | Default mutable dataclasses with generated equality are unhashable |

### D05 — Test equality, class identity and mutation

```python
from dataclasses import dataclass


@dataclass
class Item:
    sku: str
    qty: int = 0


class SpecialItem(Item):
    pass


a = Item("A", 2)
b = Item("A", 2)
alias = a
print(a is b, a == b)
print(a is alias)
print(a == SpecialItem("A", 2))
print(a.__eq__(SpecialItem("A", 2)) is NotImplemented)
b.qty = 3
print(a == b, a.sku == b.sku)
print(repr(b))
try:
    hash(a)
except TypeError:
    print("unhashable: TypeError")
```

Expected output:

```text
False True
True
False
True
False True
Item(sku='A', qty=3)
unhashable: TypeError
```

The different-type comparison uses a subclass that inherits the same generated method. Both sides decline the cross-type comparison (the sentinel `NotImplemented`), so the `==` expression here falls back to inequality between distinct objects. Other types can implement their own comparison behavior; do not claim that every comparison to another type must always return `False`. `NotImplemented` is not the exception `NotImplementedError`.

`b.qty = 3` changes an equality-participating field. The same object is still `b`, but it no longer equals `a`. This is a reason not to use mutable value comparisons as stable identity. In an inventory mapping, use the normalized SKU string as the key, not the mutable snapshot. Do not force hashing merely to make a set accept the record. M10.09 and M13.02 develop the correct equality/hash contract.

## 9. Type annotations: shape is not validation

### 9.1 What the colon means

When you write `qty: int`, you communicate an intended type. IDEs and external static checkers can use this information to detect suspicious code. By default, Python runtime annotations do not enforce types, convert arguments or impose numeric limits. The dataclass uses annotations to discover fields but does not ordinarily check that assigned values match the annotated type. It treats special annotation categories such as `ClassVar` differently for field discovery; that is not general validation.

Type validity and domain validity are different: `-3` is an integer but not a valid quantity; `True` is a Boolean and a subclass of `int` in Python, but the inventory rule explicitly rejects it. A type checker alone cannot prove those business rules. A JSON or CSV value from an application boundary requires explicit parsing and validation.

### D06 — Construct a wrong value on purpose

```python
from dataclasses import dataclass


@dataclass
class Item:
    sku: str
    qty: int = 0

    def total_with(self, extra: int) -> int:
        return self.qty + extra


bad = Item("A", "bad")
print(type(bad.qty).__name__, bad.qty)
print(Item("A", -1))
print(Item("A", True))
try:
    bad.total_with(1)
except TypeError:
    print("delayed TypeError")
valid = Item("A", 2)
valid.qty = "bad"
print(type(valid.qty).__name__)
```

Expected output:

```text
str bad
Item(sku='A', qty=-1)
Item(sku='A', qty=True)
delayed TypeError
str
```

The deliberately incorrect lines are runtime demonstrations, not static-checker-ready code. A checker may diagnose the string arguments or assignments; we are not running a checker in this lesson. The initializer stores values without checking them, so failure can appear later when a method attempts an incompatible operation. Successful construction is not proof of valid data. This counterexample is an essential part of mastering dataclasses.

One possible boundary design is a normal parsing function that validates a mapping and then creates a trusted record. Another is validation inside the object itself, using initialization and mutation policies. File 09 will show why validation at creation alone does not necessarily prevent invalid state later. For now keep unvalidated construction explicit, and avoid calling a mutable record a protected domain aggregate.

## 10. Field metadata and nested records

### 10.1 D07 — Inspect field metadata without confusing it with validation

Sometimes a field needs descriptive information, such as its unit or an external label. The `field()` helper can declare this metadata. A `Field` is a descriptor of the dataclass field's configuration in the broad informational sense; it is not the descriptor protocol implementation you will study in Module 13. Metadata is exposed through a read-only mapping view, is not interpreted as validation by dataclasses, and is not a guarantee of deep immutability. Use simple immutable metadata values here.

```python
from dataclasses import dataclass, field, fields, asdict


@dataclass
class SampleCount:
    dataset: str
    rows: int = field(default=0, metadata={"unit": "rows", "minimum": 0})


s = SampleCount("train", -1)
rows_field = fields(s)[1]
print(rows_field.name, rows_field.type.__name__, rows_field.default)
print(rows_field.metadata["unit"], rows_field.metadata["minimum"])
print(s.rows)
print(asdict(s))
try:
    rows_field.metadata["minimum"] = 10
except TypeError:
    print("read-only metadata mapping")
```

Expected output:

```text
rows int 0
rows 0
-1
{'dataset': 'train', 'rows': -1}
read-only metadata mapping
```

The metadata says that the intended minimum is zero, yet the instance contains `-1`. A validator would have to read and implement that rule or use an explicit check. Metadata itself is omitted from `asdict()` because it is field configuration rather than stored instance data. Do not build a generic metadata-validation framework for this lesson. Understand the separation of description and enforcement first.

### 10.2 D08 — Convert a nested model with `asdict()`

Composition allows a record to contain another record instead of inheriting from it. A dataset manifest may contain its source description and a list of labels. The caller supplies the list explicitly: there is no mutable default. This example also illustrates that generated initialization stores the provided reference, not a defensive copy.

```python
from dataclasses import dataclass, asdict
from decimal import Decimal
import json


@dataclass
class Source:
    name: str
    cost: Decimal


@dataclass
class Manifest:
    source: Source
    labels: list[str]


labels = ["train"]
m = Manifest(Source("local", Decimal("1.25")), labels)
print(m.labels is labels)
snapshot = asdict(m)
print(snapshot)
snapshot["labels"].append("holdout")
print(m.labels, snapshot["labels"])
try:
    json.dumps(snapshot)
except TypeError:
    print("Decimal is not JSON-serializable by default")
public = {"source": m.source.name, "labels": list(m.labels)}
print(json.dumps(public, sort_keys=True))
```

Expected output:

```text
True
{'source': {'name': 'local', 'cost': Decimal('1.25')}, 'labels': ['train']}
['train'] ['train', 'holdout']
Decimal is not JSON-serializable by default
{"labels": ["train"], "source": "local"}
```

Object relationships before conversion:

```text
m --> Manifest instance
       source --> Source instance --> name, cost
       labels -----------------------> list ['train']
labels ------------------------------^

asdict(m) --> new dictionary
               source --> new nested dictionary
               labels --> new list ['train']
```

`asdict()` requires a dataclass instance, not the class itself. It recursively converts nested dataclasses and traverses dictionaries, lists and tuples; other objects are handled using deep copying. It includes actual fields even when they are not appropriate for export. The original and converted list are separate for this ordinary example. Do not assume the function preserves all alias relationships, supports arbitrary cyclic graphs or succeeds for every custom object. Cycles can cause recursion failure; custom objects can customize copying; resource handles may not be copyable. Do not use it on untrusted arbitrary Python objects or objects containing live resource handles. This is a structural conversion, not schema validation, a universal deep-copy guarantee or JSON serialization.

JSON encoding is a separate step with its own supported types. The Decimal example is deliberately not silently converted to float: a financial representation may need exact decimal strings, minor-unit integers or another explicit schema. In this demonstration the public representation intentionally omits cost; whether that is appropriate is a contract decision. Neither `asdict()` nor `json.dumps()` automatically implements data minimization, redaction or access control. Use an explicit allowlist of fields and conversions before crossing a trust boundary. For shallow field projections, a comprehension over `fields(record)` and `getattr(record, f.name)` merely copies references; nested mutable values remain aliased.

## 11. D09 — Build a bounded inventory snapshot boundary

### 11.1 Requirements and design

We need a small data-oriented class for an observed inventory snapshot, not the full inventory domain model project. A snapshot reports an observation, and is not authorized to receive or reserve stock. A separate function accepts a decoded synthetic row, validates it and returns a dataclass. A second function produces an explicit outbound dictionary. Keep I/O outside the model. This prepares you for the later inventory project and ML dataset-record processing without claiming production readiness.

Chosen instructional contract:

| Rule | Meaning |
|---|---|
| Input container | Exact built-in `dict`; keys must be exact strings; only `sku`, `qty` allowed |
| SKU | Required, exact string, raw length 1–32, surrounding whitespace trimmed, nonempty after trimming; case preserved; no restricted-character policy in this teaching model |
| Quantity | Optional, default 0; exact integer excluding `bool`; range 0–1,000,000 inclusive |
| Type error | Unsupported container, key type, SKU type or quantity type raises `TypeError` |
| Value error | Missing SKU, unknown keys, length/empty violations or out-of-range quantity raises `ValueError` |
| State | `InventorySnapshot` is mutable and not self-validating; trusted code must respect the contract |
| Export | Validate current field values again; return only `sku` and `qty`; do not silently normalize an already constructed noncanonical SKU |

Check the input size before more work. The validation order is intentional: container type, number of fields, key types, required/allowed keys, SKU, then quantity. If a row has multiple problems, the first failed check determines the reported error; for example, a row with three keys is rejected for size before key types are inspected. A raw mapping is already materialized; the boundary is not a JSON parser and cannot protect upstream allocation. In production the decoder needs separate byte limits, duplicate-key policy, and depth/shape controls. No external requests are made here. Real identifiers may need a restricted-character policy, Unicode normalization and control-character rejection; do not print arbitrary untrusted identifiers into logs. The teaching model only enforces the stated length and blankness rules. The defaulted quantity is an explicit application choice, not a universal rule about missing data.

```text
untrusted decoded mapping --> parse_snapshot --> InventorySnapshot
                                |                     |
                                | rejects             | trusted local use
                                v                     v
                            exception          snapshot_payload
                                                      |
                                            valid outbound dictionary
```

### 11.2 Complete implementation

```python
from dataclasses import dataclass

MAX_QTY = 1_000_000
MAX_SKU_LENGTH = 32


@dataclass
class InventorySnapshot:
    sku: str
    qty: int = 0

    def label(self) -> str:
        return f"{self.sku}: {self.qty}"


def normalize_sku(value):
    if type(value) is not str:
        raise TypeError("sku must be a string")
    if not 1 <= len(value) <= MAX_SKU_LENGTH:
        raise ValueError("invalid sku length")
    sku = value.strip()
    if not sku:
        raise ValueError("sku must not be blank")
    return sku


def validate_qty(value):
    if type(value) is not int:
        raise TypeError("qty must be an integer, not bool")
    if not 0 <= value <= MAX_QTY:
        raise ValueError("qty out of range")
    return value


def parse_snapshot(row):
    if type(row) is not dict:
        raise TypeError("row must be a dict")
    if len(row) > 2:
        raise ValueError("too many fields")
    if any(type(key) is not str for key in row):
        raise TypeError("field names must be strings")
    if "sku" not in row or set(row) - {"sku", "qty"}:
        raise ValueError("missing sku or unknown field")
    sku = normalize_sku(row["sku"])
    qty = validate_qty(row.get("qty", 0))
    return InventorySnapshot(sku, qty)


def snapshot_payload(snapshot):
    if type(snapshot) is not InventorySnapshot:
        raise TypeError("expected InventorySnapshot")
    sku = normalize_sku(snapshot.sku)
    if sku != snapshot.sku:
        raise ValueError("noncanonical sku")
    qty = validate_qty(snapshot.qty)
    return {"sku": sku, "qty": qty}


raw = {"sku": " A ", "qty": 2}
a = parse_snapshot(raw)
b = parse_snapshot({"sku": "B"})
print(a.label(), b.label())
print(a == InventorySnapshot("A", 2))
print(snapshot_payload(a))
print(raw)
try:
    parse_snapshot({"sku": "A", "qty": True})
except TypeError:
    print("bool rejected")
a.qty = -1
try:
    snapshot_payload(a)
except ValueError:
    print("invalid mutated record rejected at export")
print(b.qty)
```

Expected output:

```text
A: 2 B: 0
True
{'sku': 'A', 'qty': 2}
{'sku': ' A ', 'qty': 2}
bool rejected
invalid mutated record rejected at export
0
```

### 11.3 Execution trace and correctness

| Step | Raw input | Local values and objects | Result |
|---|---|---|---|
| 1 | `{"sku": " A ", "qty": 2}` | Shape checked | No object created yet |
| 2 | Same mapping | `sku='A'`, `qty=2` validated | New `a` constructed |
| 3 | `{"sku": "B"}` | Omitted quantity becomes 0 | Distinct `b` constructed |
| 4 | `a` | Read two current fields | New outbound dictionary |
| 5 | Boolean quantity row | Validation fails | TypeError; no record returned |
| 6 | `a.qty=-1` | Direct assignment succeeds | `a` is invalid according to business rules |
| 7 | Export `a` | Quantity check fails | ValueError; no outbound record returned |

The parser's postcondition is that a returned snapshot has a normalized valid SKU and in-range exact integer quantity. The parser does not modify its input. The export function establishes the same validity for emitted values, does not modify the snapshot, and emits only explicitly selected fields. No claim is made that every constructed instance is valid: direct construction and mutation can bypass the parser. A protected stock aggregate should expose controlled transitions rather than allow arbitrary assignment. This model assumes ordinary trusted local code, no concurrent mutation during export, and no custom attribute hooks; it is not a sandbox for adversarial in-process code.

Use `type(value) is int` because this domain wants exact integers. Other systems may accept subclasses or explicitly convert numeric strings; that must be documented. Do not automatically convert `True` using `int(True)` or coerce `"2"` without a defined input format. A CSV adapter, for example, would explicitly parse the string under a different contract before calling this boundary.

### 11.4 Complexity and memory

Let `f` be the number of fields and `k` the length of a SKU. Here `f=2` and `k<=32` after validation. Shape inspection is bounded by two keys (with ordinary built-in string hashing/comparison costs); normalization is proportional to string length and can allocate a new string. With bounded scalar fields the remaining work is constant in record count. Processing `n` independent rows takes O(n) time under these bounds for ordinary bounded accepted inputs (no guarantee for arbitrary malformed keys or large raw input); retaining all `n` records requires O(n) record storage, apart from input and output storage. For a generalized dataclass with `f` ordinary fields, initialization performs O(f) assignments, and generated equality may examine up to `f` field pairs (the field comparisons themselves may have nonconstant cost). Representation cost depends on field representations and output length, not just the number of fields.

For acyclic ordinary nested record/list/tuple/dict data, `asdict()` traverses the visited structure and allocates converted containers. With `N` total visited entries (count repeated occurrences) and bounded leaf operations, time and result space are O(N); additional stack use depends on nesting depth. Arbitrary deep-copy hooks, large leaf values, shared graphs or cycles invalidate that simple estimate. These are analytical estimates, not benchmarks. Dataclasses do not inherently reduce instance memory compared with an ordinary class of the same shape. Exact CPython layout and optional slots belong to later lessons.

## 12. D10 — Automated behavioral verification

Test the intended contract, not the syntax of the decorator. The following standalone file copies the D09 implementation and adds independent expected values. The tests include both valid and deliberately invalid dataclass instances because the boundary is responsible for validation. Save the complete fence as `demo08.py` and run `python demo08.py -v`. `unittest` is in the standard library. Full independent exercises later require your own tests.

```python
from dataclasses import dataclass
import unittest

MAX_QTY = 1_000_000
MAX_SKU_LENGTH = 32


@dataclass
class InventorySnapshot:
    sku: str
    qty: int = 0

    def label(self) -> str:
        return f"{self.sku}: {self.qty}"


def normalize_sku(value):
    if type(value) is not str:
        raise TypeError("sku must be a string")
    if not 1 <= len(value) <= MAX_SKU_LENGTH:
        raise ValueError("invalid sku length")
    sku = value.strip()
    if not sku:
        raise ValueError("sku must not be blank")
    return sku


def validate_qty(value):
    if type(value) is not int:
        raise TypeError("qty must be an integer, not bool")
    if not 0 <= value <= MAX_QTY:
        raise ValueError("qty out of range")
    return value


def parse_snapshot(row):
    if type(row) is not dict:
        raise TypeError("row must be a dict")
    if len(row) > 2:
        raise ValueError("too many fields")
    if any(type(key) is not str for key in row):
        raise TypeError("field names must be strings")
    if "sku" not in row or set(row) - {"sku", "qty"}:
        raise ValueError("missing sku or unknown field")
    sku = normalize_sku(row["sku"])
    qty = validate_qty(row.get("qty", 0))
    return InventorySnapshot(sku, qty)


def snapshot_payload(snapshot):
    if type(snapshot) is not InventorySnapshot:
        raise TypeError("expected InventorySnapshot")
    sku = normalize_sku(snapshot.sku)
    if sku != snapshot.sku:
        raise ValueError("noncanonical sku")
    qty = validate_qty(snapshot.qty)
    return {"sku": sku, "qty": qty}


class SnapshotTests(unittest.TestCase):
    def test_default_and_label(self):
        a = InventorySnapshot("A")
        self.assertEqual(a.qty, 0)
        self.assertEqual(a.label(), "A: 0")

    def test_value_equality_and_identity(self):
        a = InventorySnapshot("A", 2)
        b = InventorySnapshot("A", 2)
        self.assertEqual(a, b)
        self.assertIsNot(a, b)
        self.assertNotEqual(a, InventorySnapshot("A", 3))
        self.assertNotEqual(a, InventorySnapshot("B", 2))

    def test_concrete_class_equality(self):
        class Other(InventorySnapshot):
            pass
        self.assertNotEqual(InventorySnapshot("A", 2), Other("A", 2))

    def test_parse_normalization_and_input_unchanged(self):
        raw = {"sku": " A ", "qty": 2}
        a = parse_snapshot(raw)
        self.assertEqual((a.sku, a.qty), ("A", 2))
        self.assertEqual(raw, {"sku": " A ", "qty": 2})

    def test_boundary_values(self):
        for qty in (0, 1_000_000):
            with self.subTest(qty=qty):
                a = parse_snapshot({"sku": "X" * 32, "qty": qty})
                self.assertEqual(a.qty, qty)
        self.assertEqual(parse_snapshot({"sku": "B"}).qty, 0)

    def test_invalid_quantity_types(self):
        for qty in (True, False, "2", 2.0, None):
            with self.subTest(qty=qty):
                with self.assertRaises(TypeError):
                    parse_snapshot({"sku": "A", "qty": qty})

    def test_invalid_quantity_values(self):
        for qty in (-1, 1_000_001):
            with self.subTest(qty=qty):
                with self.assertRaises(ValueError):
                    parse_snapshot({"sku": "A", "qty": qty})

    def test_invalid_sku(self):
        for sku in ("", "  ", "X" * 33):
            with self.subTest(sku=sku):
                with self.assertRaises(ValueError):
                    parse_snapshot({"sku": sku})
        with self.assertRaises(TypeError):
            parse_snapshot({"sku": 12})

    def test_invalid_shape(self):
        for raw in ({}, {"sku": "A", "extra": 1},
                    {"sku": "A", "qty": 1, "extra": 1}):
            with self.subTest(raw=raw):
                with self.assertRaises(ValueError):
                    parse_snapshot(raw)
        with self.assertRaises(TypeError):
            parse_snapshot([("sku", "A")])
        with self.assertRaises(TypeError):
            parse_snapshot({"sku": "A", 1: 2})

    def test_export_and_independent_state(self):
        a = parse_snapshot({"sku": "A", "qty": 2})
        b = parse_snapshot({"sku": "B", "qty": 3})
        payload = snapshot_payload(a)
        self.assertEqual(payload, {"sku": "A", "qty": 2})
        payload["qty"] = 8
        self.assertEqual(a.qty, 2)
        a.qty = 5
        self.assertEqual(b.qty, 3)
        self.assertEqual(snapshot_payload(a), {"sku": "A", "qty": 5})

    def test_export_rejects_invalid_state(self):
        for qty, error in ((-1, ValueError), (True, TypeError),
                           ("2", TypeError)):
            with self.subTest(qty=qty):
                a = InventorySnapshot("A", 2)
                a.qty = qty
                with self.assertRaises(error):
                    snapshot_payload(a)
                self.assertIs(a.qty, qty)
        with self.assertRaises(ValueError):
            snapshot_payload(InventorySnapshot(" A ", 2))
        with self.assertRaises(TypeError):
            snapshot_payload({"sku": "A", "qty": 2})


if __name__ == "__main__":
    unittest.main()
```

Expected result: eleven tests pass (`OK`); elapsed time varies. A failure message or unexpected exception is evidence to investigate, not a reason to weaken the assertion. `assertEqual` checks value equality, while `assertIsNot` checks identity. The suite intentionally tests a valid field default, both upper and lower boundary values, incorrect types, invalid values, shape errors, export behavior and independent state. The test that compares payload to a literal dictionary avoids using `asdict()` as an oracle for itself.

**Test effectiveness experiment:** make a temporary copy of the entire D10 script. Change only `if type(value) is not int:` in `validate_qty` to `if not isinstance(value, int):` and run unchanged tests. Predict which Boolean inputs will escape. Restore it. Then change the quantity check in `snapshot_payload` from `qty = validate_qty(snapshot.qty)` to `qty = snapshot.qty`. Run the unchanged tests; invalid mutated records should no longer raise the expected errors. Restore and rerun all tests. Do not change the tests to fit the defective implementation. Record the actual failing test names and the repaired results.

## 13. Choosing an appropriate data model and debugging it

### 13.1 Representation choice is an engineering decision

| Representation | Choose when | Trade-off |
|---|---|---|
| Plain function + dictionary | Small transformation, transient structured mapping, JSON-shaped data | Flexible but easy to disagree about keys |
| Ordinary class | Stateful operations must enforce invariants, explicit lifecycle or custom identity | More code, greater control |
| Plain dataclass | Named record with mostly predictable initialization, display and value comparison | Generated behavior may not match domain identity; no automatic validation |
| Immutable value design (next lesson) | Value must not normally change after construction | Requires an explicit nested mutability and validation policy |

In File 05 the `Stock` object is responsible for valid transitions. Do not replace it with an unrestricted `Stock(qty)` dataclass simply to save lines. A snapshot of its state can be a dataclass, returned by a public operation. The snapshot and the authoritative aggregate have different responsibilities. Similarly, a dataset configuration record can be a dataclass, while the actual data loader owns resources, retries, and progress. A record should not unexpectedly allocate a GPU, connect to a database or trigger inference in its initializer.

### 13.2 Industry transfer (illustrative local designs)

| Discipline | Example record | What still requires engineering work |
|---|---|---|
| Software/backend | Request DTO (data transfer object), response summary | Schema and authorization, error mapping, API compatibility |
| Data engineering | Dataset manifest, row count, source identifier | Parsing, data quality checks, lineage and persistence |
| DevOps/SRE | Deployment configuration snapshot, observed status | Configuration validation, secrets, rollout and concurrency |
| ML/MLOps | Experiment parameters or evaluation summary | Numeric ranges, reproducibility, artifact tracking, model lifecycle |
| GenAI | Synthetic inference request parameters | Token limits, provider contract, cost and sensitive prompt handling |
| Agent engineering | Tool-call result record | Tool permissions, validation, legal transitions, reliable execution |
| AI infrastructure | Resource-allocation observation | Scheduler ownership, distributed state and resource limits |

These are uses of the modelling concept, not claims that a dataclass solves the full systems problem. Avoid mixing data records, external effects, authentication, and policy in one oversized class. Choose data models at application boundaries based on explicit contracts and downstream consumers. Adding a field can change positional construction, representations, equality and external projection; treat those changes as compatibility decisions and test consumers.

### 13.3 Debugging checklist

| Symptom | Likely cause | Investigation and correction |
|---|---|---|
| `TypeError` while importing the module | Required field after default, invalid configuration | Inspect the field order; correct the declaration |
| Missing argument at call | Required field omitted | Inspect `signature(Model)` and actual caller |
| Attribute missing later | Field unannotated, manual initializer incomplete or class shadowed | Inspect `fields(Model)`, `vars(instance)`, actual import; initialize properly |
| Wrong type stored | Annotation mistaken for enforcement | Reproduce with minimal bad input; validate before construction or use deliberate model validation |
| Different records compare equal unexpectedly | Equality includes fields, not identity; important data absent from fields | Specify the equality contract, compare intended key or redesign |
| Same SKU compares unequal | Other field values differ | Distinguish observation equality from domain identity |
| List unexpectedly changes | Input alias retained | Draw references; define ownership and copy policy (M10.09/M13) |
| JSON encoding fails | Unsupported nested value after `asdict()` | Design explicit conversion; test actual output types |
| Secret or large value appears in logs | Generated representation includes fields | Do not print raw record; allowlist safe log fields |
| `TypeError: unhashable type` | Mutable dataclass with generated equality | Key mapping by stable identifier, not mutable object |

Systematic method: reproduce with minimal synthetic values; identify whether failure occurred during definition, construction, later use or export; read the first relevant traceback frame; inspect the type, field declarations and actual values without printing secrets; write a failing test; repair the smallest responsible boundary; rerun the suite. Never suppress a failure because a model is described as “typed.”

## 14. Guided practical coding exercises

### Shared exercise contract

All activities are associated with 10.08 and assume the admission diagnostic. Use the Python 3.13 standard library and a disposable workspace; no third-party installation or external service. Keep data synthetic, strings short and collections at most 20 elements. Use normal execution (not `-O`), trace field values and identity explicitly, and test expected values chosen before execution. Unless stated otherwise, do not add mutable defaults, `frozen`, custom equality or inheritance. Static-checker execution is deferred to M11; document intentional runtime-invalid examples rather than treating them as checker successes. Each activity requires a temporary script, observed outputs, at least one test independent of the implementation, one defect/recovery record, and a short explanation without AI. Remove your own scratch files after recording evidence.

### G01 — From manual record to dataclass (beginner)

**Purpose and problem:** reduce repetition without silently changing the required behavior. Model a synthetic reading with `sensor: str`, `count: int = 0` and `label()` returning `"<sensor>: <count>"`. Use D01–D03 as guidance. The record is trusted and mutable, not validated; describe how a wrong type can be constructed.

**Procedure:** implement `ManualReading` with explicit initialization and label; construct two records with sensor `S1` and count 3; predict equality. Implement `Reading` with the decorator and identical label. Inspect `fields()` and `signature()`, draw two objects referencing one class, construct default and explicit count records, then change a count in only one instance. Compare identity and value equality. Deliberately omit a required sensor and explain the failure.

| Case | Expected observation |
|---|---|
| Reading `S1`, omitted count | `S1: 0` |
| Two separate `Reading("S1", 3)` | Equal values, distinct identities |
| Change one to 4 | Other remains 3, no longer equal |
| Missing sensor | TypeError |
| String count | Constructible; not valid under intended type |

**Hints:** start with two assignments; keep the label method unchanged; inspect field names rather than generated source; check `is` separately from `==`. Do not use runtime-invalid examples as accepted application records. Cost is constant for these bounded scalar fields; no resources are acquired. Acceptance: both implementations return the same specified labels, demonstrate the intentional equality difference, identify all fields and reproduce the missing-argument error. Submit a small before/after contract note stating why this is not automatically a behavior-preserving refactor.

### G02 — Metadata and safe record conversion (intermediate)

**Purpose and problem:** distinguish descriptive metadata, nested object ownership and explicit output contracts. Adapt D07–D08 into a `Dataset` class with `name` and `rows` (metadata unit `rows`, minimum 0); a `Manifest` contains that object and an explicitly supplied list of labels. No default list. Input: `Dataset("train", 2)`, labels `["review"]`. Desired external payload contains only `dataset` and `rows` (no labels).

**Procedure:** inspect `fields()` metadata, trace the reference from caller's list to manifest, convert using `asdict()`, mutate the converted list and compare the source. Build an explicit payload with the two allowed keys. Supply a negative row count, observe that the metadata does not reject it, then explicitly validate at the payload boundary using exact integer and nonnegative checks; reject `True`, a string, and `-1`, without mutating the model. Compare zero, 2 and malformed inputs. Preserve the labels internally but exclude them from output. Do not export raw object dumps or real data.

**Hints:** metadata is a mapping, not an executable rule; `asdict()` traverses nested values; direct `manifest.dataset.rows` access is sufficient for the two-field payload. Draw before/after references. Analyze conversion O(N) for the small acyclic structure versus direct bounded projection. Acceptance: explicit output is exactly `{"dataset": "train", "rows": 2}`; invalid count raises a suitable error; converted list mutation leaves source unchanged; direct caller-list mutation affects the original manifest; learner can explain the difference. Include normal, zero, invalid-type and invalid-value test evidence and cleanup of scratch files.

### G03 — Verify the inventory boundary (intermediate)

**Purpose and problem:** discover whether a passing test suite detects a meaningful defect. Use D09–D10 with their unchanged contracts. Predict the failing tests before introducing each of the two defects from §12. Run D10, record eleven passing tests, run each mutation separately in a copy, restore and rerun. Add independent cases for SKU of 32/33 characters and quantity `0`, maximum, and one above maximum. Test that a mutated noncanonical SKU is rejected on export. Verify the source mapping remains equal to a literal expected mapping.

**Hints:** compare `isinstance(True, int)` to `type(True) is int`; follow the data into the outbound dictionary; make one modification per run. Test invalid outputs by checking exceptions, not just printing values. Complexity and memory follow §11.4; there are no resources to release. Acceptance: unchanged tests detect both faults, restored implementation passes, and additional tests check the stated boundaries. Record exact commands, failing names, observed values and explanation of the limitations of the model. Do not claim tests prove all possible behavior.

## 15. Independent coding exercises

Solve these without copying the demonstrations. Requirements define intended behavior; choose names and decomposition where not specified. Do not use a complete AI-generated solution. A hidden assessment is not provided here; design at least one additional case for each class of failure. Shared environment, safety, evidence and cleanup requirements in §14 apply. Submit your own code, tests, brief object diagram, complexity reasoning and one defect/repair record for each exercise.

### I01 — Evaluation result record (beginner)

**Goal:** design a data-oriented record, predict defaults and equality, separate data representation from validated entry. Implement `EvaluationResult` with `run_id: str`, `correct: int`, `total: int`, and `split: str = "validation"`. Implement `summary()` returning `"<run_id>: <correct>/<total> (<split>)"`. No division is needed. Input is a synthetic mapping passed to a parser of your design: require `run_id`, `correct` and `total`; allow only optional `split`; identifiers are exact strings of length 1–24 and not blank; use exact nonnegative integers no larger than 1000, require `correct <= total`; split must be `validation` or `test`. Reject unsupported types with TypeError and invalid values/shape with ValueError (non-dict is TypeError). No coercion. The parser must not mutate inputs. Direct construction is trusted and not self-validating; state that limitation.

| Case | Expected behavior |
|---|---|
| `R1`, 3, 5, omitted split | `R1: 3/5 (validation)` |
| Two identical valid records | Equal values, distinct objects |
| 0, 0 | Accepted; no accuracy calculation |
| Correct 6, total 5 | ValueError |
| `True` for correct | TypeError |
| Unknown split or missing key | ValueError |

**Hints, increasing specificity:** identify required fields and default; decide which checks belong in the parser; independently write expected strings; compare two records after changing one field. Acceptance: all cases plus at least three additional tests; explain why generated equality does not identify a unique training run, why type annotations do not prove business validity and why this record is not a model evaluator. Estimate bounded construction and comparison costs.

### I02 — Dataset manifest with nested metadata (intermediate)

**Goal:** design composition, field metadata and explicit projection. Implement a `DatasetIdentity` with `name: str`, `version: int = 1`; implement a `DatasetManifest` containing `identity`, `rows: int`, and `tags: list[str]` supplied explicitly. Give `rows` unit metadata. Build a factory function taking a name (1–24 characters, nonblank), version (exact integer 1–100), rows (exact integer 0–1000) and a built-in list of up to 5 nonempty exact strings of at most 16 characters. Reject whitespace-only tags/name, wrong types (TypeError) and invalid ranges/lengths (ValueError); copy the validated tag list on entry, since caller mutation must not change stored tags. No implicit trimming or coercion. Return the dataclass; direct construction remains trusted. Export the valid factory-produced model through a function allowing only `name`, `version` and `rows` as keys; scope the export to unmodified trusted models and document this restriction.

| Input or operation | Expected behavior |
|---|---|
| `train`, 1, 20, `["review"]` | Payload `{"name": "train", "version": 1, "rows": 20}` |
| Original caller list appended after factory | Stored tags unchanged |
| Mutate list in `asdict()` result | Stored tags unchanged |
| Zero rows and empty tags | Accepted |
| `True` version or nested list tag | TypeError |
| 6 tags, empty name or negative rows | ValueError |

**Hints:** model a has-a relationship; validate the container and each element before copying; compare an explicit shallow list copy to recursively converted `asdict()` output; choose literal expected payload fields. Acceptance: demonstrate ownership with identities and values, metadata does not enforce constraints, invalid inputs rejected, all expected output keys tested and no external I/O. Discuss O(t) tag checking/copying for `t<=5`, relative to whole-graph conversion, and why export revalidation would be required if untrusted mutation were possible.

### I03 — Local inference-request configuration boundary (challenge)

**Goal:** design a small configuration type that a future inference adapter could consume, not an actual model or network client. Implement `InferenceConfig` with `model_id: str`, `max_tokens: int`, `stream: bool = False`. Factory `parse_config(raw)` accepts an exact dictionary containing required `model_id` and `max_tokens`, optional `stream`, with exact-string keys and no unknown fields; reject non-dict and wrong types with TypeError, missing/extra keys or invalid values with ValueError. To bound work reject more than three keys first. Model ID length 1–32, trim surrounding whitespace, reject blank; max_tokens exact integer 1–4096, stream exact bool. Explicit payload function `config_payload(config)` must revalidate current values, require the exact model class and reject a noncanonical model ID rather than silently normalize. It returns only the three specified keys. Do not log actual prompts, API keys, provider responses or user data. No API calls, paid usage or model installation.

| Case | Expected behavior |
|---|---|
| `{"model_id": " demo ", "max_tokens": 16}` | Payload `{"model_id": "demo", "max_tokens": 16, "stream": False}` |
| 1 and 4096 tokens | Accepted |
| `0`, `4097` | ValueError |
| `True` or `"16"` for tokens | TypeError |
| `stream=1` | TypeError |
| Unknown key `api_key` (synthetic field name only) | ValueError; don't echo its value |
| Valid config later mutated to invalid tokens | Export rejects, original config remains invalid |
| Separate equal configurations | `==` true and `is` false |

**Hints:** first write boundary contracts and test table; isolate normalization and exact type checks; build an ordinary dataclass only after deciding the output shape; separate explicit allowlist export from any debugging `asdict()` operation. Do not use annotations as validators. Add a test proving an invalid mutable record cannot be exported, and a test that an added non-field attribute is not emitted. Acceptance: all cases, at least three original edge cases, two unchanged tests that catch intentionally weakened validation, bounded local execution, short design explanation comparing a plain function/dict, dataclass and protected class. Explain why stronger immutable or stateful design may be needed in a real system. Keep downstream model-provider interfaces in later modules.

## 16. Knowledge assessment and AI-assisted coding verification

Answer without AI and without running code first. Then validate predictions with a minimal script of your own. Do not request answer keys until attempting the questions.

1. What problem does a dataclass solve compared with the manual data-oriented class?
2. At what time does a class decorator run? At what time does its generated initializer run?
3. What is the difference between `qty: int` and `qty: int = 0`?
4. Why is an unannotated class attribute not an ordinary dataclass field? What does `ClassVar` communicate?
5. Why is `Item('A', 2) == Item('A', 2)` true but identity false?
6. How can two snapshots refer to the same domain item but not be equal?
7. Why does the plain mutable dataclass with generated equality reject `hash(item)`?
8. Why is a dataclass annotation not runtime validation? Give one incorrect-type and one incorrect-value example.
9. What is the difference between a field's metadata and its stored instance value?
10. How does `asdict()` handle an ordinary nested list? Why is it not a universal JSON encoder or safe exporter?
11. Why must a direct assignment to a mutable dataclass be considered a possible invariant violation even after successful parsing?
12. When is a regular class or ordinary dictionary preferable to a dataclass?

**Independent execution-tracing challenge:** without executing, sketch the class and instance state for a dataclass `Run` with `name: str`, `count: int = 0`; create `a = Run('R')`, `b = Run('R')`, `c = a`. Record all identity and equality relationships. Then assign `b.count = 1`, change `Run.count = 5`, construct `d = Run('R')`, and predict the values for all four names. Finally construct `e = Run('R', 'bad')`. Predict `type(e.count)`, whether construction raises and whether it satisfies the intended contract. Verify using your own script and explain each difference between field default, class attribute, instance assignment and alias. No answer key is supplied here.

**AI-assisted verification:** use AI only after your initial design, implementation, and test expectations. Ask for review findings, not a wholesale solution. Reject suggestions that claim dataclasses validate types or freeze fields by default, use `asdict()` to redact credentials, delete a failing test, or introduce a dependency without a reason. Inspect every proposed code change, run unchanged tests first and compare failing cases. Preserve an independently written test not shown to the assistant; run it after applying any accepted change. If a proposed test only checks the same implementation via a second call, replace the oracle with a literal expected value. Be prepared to explain the diff and reproduce a failure without assistance.

## 17. Mastery gate and downstream learning

The lesson is complete for learning purposes only when you supply evidence, not when you finish reading. The following local gate prepares the module completion gate; it is not a substitute for it.

| Gate | Required evidence |
|---|---|
| L10.08-01 | Manual and dataclass implementations, identical stated labels, intentional equality distinction |
| L10.08-02 | Explain class-time decorator vs call-time initialization; inspect signature and fields |
| L10.08-03 | Correct identity/equality/class-type trace and reason for default unhashability |
| L10.08-04 | Required/default field experiment, missing-argument and invalid-order explanation |
| L10.08-05 | Demonstrate annotations and metadata do not validate types or ranges |
| L10.08-06 | Nested reference diagram; prove original/converted list behavior and explicit export |
| L10.08-07 | D10 passes; both deliberate defects detected with unchanged tests and repaired suite passes |
| L10.08-08 | Independent exercises pass stated acceptance and original tests; explain resource and safety limits |
| L10.08-09 | Answer assessment and trace independently; justify model choice and scope without AI |

Record date, Python version, implementation and OS, commands, synthetic inputs, predicted and actual outputs, failing/passing test logs, modifications, source consulted, evidence location, limitations and a short rationale for the representation chosen. Use the curriculum's completion-evidence and exercise standards where available. Any unresolved critical validation, equality or state-ownership failure blocks this gate. Revisit the smallest relevant example, make a fresh independent attempt, then rerun the affected tests and full suite. Do not self-report mastery based on an assistant's execution results.

**Next lesson:** [10.09 — Dataclass default factories, frozen models and validation boundaries](09-dataclass-default-factory-frozen-models-and-validation-boundaries.md). It strengthens the model by addressing mutable defaults, initialization hooks, shallow versus deep immutability and validation at the object boundary. [10.10](10-advanced-dataclasses-and-attrs.md) expands configuration options and comparison with `attrs`; [10.11](11-enums-and-state-machines.md) adds legal application states. These skills combine in [the inventory domain-model project](../Projects/01-inventory-domain-model.md), then in the stage inventory-management system. Keep the project boundary clear: this lesson supplies data-record foundations, not a complete repository, state machine or production inventory application.
