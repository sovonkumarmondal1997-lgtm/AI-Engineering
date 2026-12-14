# 10 — Advanced Dataclasses and attrs

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `10-Object-Oriented-Programming-and-Data-Modelling/`  
**Subcategory:** `SC03-Dataclasses-Enums-and-State-Modelling/`  
**Position:** C03 10/69 · Module 10 10/18 · SC03 03/04  
**Baseline:** Python 3.13; comparison library `attrs==26.1.0` · Suggested study time: 3–5 hours, including practice.

## 1. Purpose and learning outcomes

In File 08, you learned that a dataclass generates repetitive methods from field declarations. In File 09, you learned to control mutable defaults, validate state at construction and create immutable value models. Now the problem is more subtle: which parts of a record belong in its constructor, representation, equality, ordering and hash? Should a value be stored at all? Should validation and conversion be written explicitly or delegated to a library?

Imagine an inventory system that must distinguish a product identifier from a stock snapshot. A product's SKU may uniquely identify the product, but two snapshots of that product with different quantities are not necessarily equal. A temporary source label may help diagnose ingestion without becoming part of domain equality. A constructor that accepts four positional integers may be difficult to read and dangerously easy to misuse. All of these are design decisions, not simply syntax choices.

The standard-library `dataclasses` module and the third-party `attrs` distribution both generate class behavior. Neither understands your business rules automatically. The goal here is to choose precise contracts, then verify that generated behavior implements those contracts. `attrs` is a mandatory comparison topic in this lesson; it is not a mandatory runtime dependency for the later inventory project.

After this lesson you should independently be able to:

- Configure dataclass fields with `init`, `repr`, `compare`, `hash`, `metadata`, `kw_only`, defaults and factories, and explain how each affects generated methods.
- Distinguish real fields, `ClassVar`, initialization-only `InitVar` and computed or derived fields; trace the generated initializer and replacement.
- Design keyword-only APIs, predictable ordering and consistent equality/hash contracts; identify unsafe options rather than turning every option on.
- Explain how inherited dataclass fields are collected, when base initializers and hooks run, and why field order and frozen compatibility matter.
- Use `slots` and `weakref_slot` with appropriate limitations, without treating them as validation, security or guaranteed optimization.
- Define equivalent models with `attrs.define`, `attrs.field`, validators, converters, factories, hooks, `attrs.evolve` and deliberate assignment policies.
- Establish version-specific behavior and dependency constraints, write shared behavioral tests and choose a library with a short engineering rationale.

Full typing belongs to Module 11. General decorators belong to Module 12. Detailed descriptors, memory layout, hash dispatch, multiple inheritance and construction mechanisms belong to Module 13. File 11 introduces enums and legal workflow states. This lesson does not implement a production schema framework, serialization engine or state machine.

## 2. Prerequisites and admission diagnostic

Review [File 08 — Dataclasses and Data Models](08-dataclasses-and-data-models.md), [File 09 — Default Factory, Frozen Models and Validation Boundaries](09-dataclass-default-factory-frozen-models-and-validation-boundaries.md), [File 07 — Inheritance and super](../SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/07-inheritance-and-super-constructor-chaining.md), and [File 04 — Class and Static Methods](../SC01-Classes-Objects-Attributes-and-Methods/04-classmethod-staticmethod-and-alternative-constructors.md). Recall C01 M02/M04 references, mutability, equality, argument binding; C02 M06 exceptions and boundary validation; M08 virtual environments/dependency management and basic M09 unit testing. Annotations are used as field declarations; you do not need to know generic type theory.

| Admission check | Independently demonstrate | Remediate if unable |
|---|---|---|
| Field generation | Define a two-field dataclass; show `fields()`, representation and value equality. | File 08 |
| Default ownership | Make two independent list defaults; demonstrate a caller-supplied alias. | File 09 |
| Frozen value | Reject bool as a quantity, create a validated replacement, explain shallow freeze. | File 09 and M06 |
| Initialization | Explain what happens when a subclass overrides a base initializer. | File 07 |
| Environment and tests | Create a disposable virtual environment, identify its interpreter, run a standard-library test expecting an error. | M08/M09 |

A correct verbal definition alone is insufficient. Write and execute a small program for each weak area. Record actual results rather than assuming you passed because the previous file was generated.

## 3. How to study and execute safely

Use a supported Python 3.13 patch version. The examples are designed for the 3.13 feature baseline and the comparison uses attrs 26.1.0. This pin is for reproducibility, not a claim that it is the newest or safest release forever. `attrs` 26.1.0 declares Python >=3.9, but that does not make every example in this lesson compatible with 3.9: several dataclass options require later Python versions.

Create a temporary authorized workspace. Run the following commands from it, using the interpreter name configured for your platform. Activate the environment using the M08 instructions (POSIX `source .venv/bin/activate`; Windows PowerShell `.venv\Scripts\Activate.ps1` if local policy permits; otherwise invoke `.venv\Scripts\python.exe` directly instead of modifying execution policy).

```bash
python --version
python -m venv .venv
# Activate the environment using your platform's procedure first.
python -m pip --version
python -m pip install "attrs==26.1.0"
python -m pip check
python -c "from importlib.metadata import version; print(version('attrs'))"
```

The package installation requires a configured trusted package index or preapproved local wheel. Do not install the similarly named `attr` distribution as a substitute. `attrs` exposes both the modern `attrs` import namespace and the older `attr` namespace; this lesson uses modern APIs consistently. In an organizational repository follow approved dependency, lockfile, index and vulnerability-review procedures. Do not modify system Python, use administrator privileges, bypass verification or send credentials to a package server. The only additional package directly required here is attrs. The functional API references are [Python 3.13 dataclasses](https://docs.python.org/3.13/library/dataclasses.html), [attrs 26.1.0 API](https://www.attrs.org/en/26.1.0/api.html) and [package metadata](https://pypi.org/project/attrs/26.1.0/). If you cannot install the package, complete D01–D05 first and mark the comparison activities pending, not passed.

Each D01–D09 block is a standalone script. Save one at a time as `demo10.py` and run `python demo10.py`. D10 is a self-contained suite: save as `test_models10.py` and run `python -m unittest -v test_models10`. No API keys, external data, GPUs, paid APIs or database are needed. Use ordinary Python (not `-O`); assertions illustrate expectations, not validation of external inputs. Keep examples to small synthetic records, no more than 100 per exercise and short bounded strings. Stop any unexpectedly long run. No destructive commands, package changes outside the environment or untrusted deserialization are required.

For each demonstration: predict → hand-write → run → compare expected output → explain each field option → introduce a meaningful defect → run unchanged tests → restore → defend the solution independently. Record version, inputs, output, exceptions and reasoning. Author verification is separate from your learning evidence.

## 4. Field configuration: one record, several contracts

### 4.1 Class options versus field options

A class option sets the general generation policy. A field option decides whether an individual stored value participates in a generated operation. The declaration is configuration processed when the class is decorated, not an ordinary method call every time you access a field.

| Dataclass class option (3.13 default) | Purpose and limitation |
|---|---|
| `init=True` | Generate initialization unless a local initializer already exists. |
| `repr=True` | Generate representation unless locally defined. |
| `eq=True` | Generate value equality unless locally defined. |
| `order=False` | Opt in to generated rich ordering only when it is meaningful. |
| `unsafe_hash=False` | Let hash generation follow the default equality/freeze policy; not a guarantee of hashability. |
| `frozen=False` | Ordinary field rebinding is allowed. |
| `kw_only=False` | Parameters normally permit positional or keyword arguments. |
| `match_args=True` | Provide positional pattern matching information from non-keyword-only initialization parameters, unless already defined. |
| `slots=False`, `weakref_slot=False` | Ordinary instance storage by default; opt in to slots and weak references as appropriate. |

`field()` supports the following common choices. `MISSING` is the library's sentinel for unspecified values; `None` is a valid explicit value. Do not use `MISSING` as a business-level missing-data marker.

| Field option | Default / effect | Example design motivation |
|---|---|---|
| `default` | Unspecified; one supplied default value | A fixed immutable unit label |
| `default_factory` | Unspecified; zero-argument callable when a default is needed | Independent list per instance |
| `init` | True; include in generated initializer | False for derived data computed by hook |
| `repr` | True; include in generated representation | False for a synthetic diagnostic string |
| `compare` | True; include in generated equality and ordering | False for nonsemantic ingestion metadata |
| `hash` | None; follow `compare` for generated hash | Rarely False for expensive hash input |
| `metadata` | Empty read-only mapping interface | Unit, description or application-specific tag |
| `kw_only` | Follow class policy unless overridden | Prevent positional confusion |

`default` and `default_factory` cannot both be specified. A factory does not validate or copy explicitly supplied values. `init=False` means the generated initializer has no parameter for this field, not that it cannot be changed later or that the field cannot appear in equality or serialization. For a field without a default, arrange initialization explicitly before reading it. Do not assume metadata enforces a constraint: it is descriptive data for your own tools. The mapping interface is read-only, but a referenced mutable mapping or nested value is not deeply frozen; use small immutable values and avoid mutating the original mapping.

### D01 — Configure field visibility, comparison and metadata

```python
from dataclasses import dataclass, field, fields, asdict

@dataclass
class Measurement:
    value: int = field(metadata={"unit": "ms"})
    trace: str = field(default="local", repr=False, compare=False)
    doubled: int = field(init=False)

    def __post_init__(self):
        self.doubled = 2 * self.value

first = Measurement(12, "trace-A")
second = Measurement(12, "trace-B")
print(first)
print(first == second)
print([(f.name, f.init, f.compare) for f in fields(first)])
print(fields(Measurement)[0].metadata["unit"])
print(asdict(first)["trace"])
try:
    Measurement(12, doubled=24)
except TypeError as exc:
    print(type(exc).__name__)
assert first == second and first is not second
```

Expected output:

```text
Measurement(value=12, doubled=24)
True
[('value', True, True), ('trace', True, False), ('doubled', False, True)]
ms
trace-A
TypeError
```

Walkthrough: `value` participates in all normal generated operations, `trace` is stored but excluded from representation and comparison, and `doubled` is computed after assignment of input fields. The two objects compare equal because the differing trace is ignored. `asdict()` still includes it, proving `repr=False` is not a redaction or security policy. This example has a deliberately simple arithmetic contract; it does not validate incoming `value`. In a real mutable model, changing `value` later would make the stored derived field stale. Prefer a computed method/property or a frozen model when derived data must remain consistent.

A useful mental model is a projection: an object contains a set of fields, but each generated operation sees only its selected projection. Document those projections in code review. For a snapshot, equality should include all values that change domain meaning. For audit labels that do not change meaning, exclusion may be defensible. Exclusion does not remove data from memory or prevent another caller from accessing it.

## 5. Initialization contracts: keyword-only, ClassVar and InitVar

### 5.1 Why keyword-only construction matters

Consider `Request(2048, 128, 3)`. A reviewer cannot know which number is a token budget or retry limit without inspecting the definition. `Request(input_budget=2048, output_budget=128, retries=3)` communicates intent. Keyword-only parameters prevent positional calls that could swap meanings. This does not prevent wrong named values: validation still matters.

Use `@dataclass(kw_only=True)` for an all-keyword constructor, `field(kw_only=True)` for a single field, or the `KW_ONLY` pseudo-field to mark subsequent fields. A field-level setting can override class policy. The generated initializer places ordinary parameters before keyword-only parameters, preserving relative order inside each group. Field definition order still controls generated representation and comparison. A keyword-only field is omitted from generated positional pattern matching information. This is relevant to M03 pattern matching; do not expose positional matching unintentionally when evolving a public API.

### 5.2 Three ways to declare a name

| Kind | Example | Constructor input? | Stored as a normal dataclass field? |
|---|---|---|---|
| Normal field | `sku: str` | Yes by default | Yes |
| Class variable | `schema: ClassVar[str] = 'v1'` | No | No; class-level name |
| Init-only variable | `scale: InitVar[int]` | Yes | No; passed to hook |
| Derived field | `total: int = field(init=False)` | No | Yes, once set |

`ClassVar` signals shared class-level intent; it is not immutable and is omitted from `dataclasses.fields()`. `InitVar` denotes input that goes to `__post_init__()` when generated initialization calls it. It is not automatically persisted as instance state; an `InitVar` with a class default may still appear through ordinary class attribute lookup. Do not use `hasattr` as the only test of whether it is a real stored field. Avoid passing secrets through hooks simply because they are not stored: they still exist during the call and can leak through traces or custom logic.

### D02 — Roadmap example, keyword-only construction and inspection

```python
from dataclasses import dataclass, field, replace, KW_ONLY
from inspect import signature

@dataclass(kw_only=True, slots=True)
class Item:
    sku: str
    qty: int

a = Item(sku="A", qty=1)
assert replace(a, qty=2).qty == 2
print(a.qty, replace(a, qty=2).qty)
try:
    Item("A", 1)
except TypeError as exc:
    print(type(exc).__name__)

@dataclass
class Limits:
    name: str
    _: KW_ONLY
    input_budget: int = 2048
    output_budget: int = field(default=128)

print(list(signature(Limits).parameters))
print(Limits.__match_args__)
print(Limits("demo", output_budget=256))
```

Expected output:

```text
1 2
TypeError
['name', 'input_budget', 'output_budget']
('name',)
Limits(name='demo', input_budget=2048, output_budget=256)
```

The original roadmap's `Item` example deliberately focuses on construction shape and replacement. It accepts invalid quantities because it has no validation. Do not copy it into a domain boundary unchanged. The `Limits` class illustrates a mixed positional/keyword interface: only `name` can be supplied positionally. `signature()` is useful to inspect generated parameter names and kinds (inspect each parameter's `kind` during practice); listing names alone does not show which are keyword-only. The exception test demonstrates the actual call contract.

### D03 — Initialization-only input, derived fields and replacement

```python
from dataclasses import dataclass, field, fields, InitVar, replace
from typing import ClassVar

@dataclass(frozen=True, kw_only=True)
class Batch:
    schema: ClassVar[str] = "batch-v1"
    units: int
    multiplier: InitVar[int]
    total: int = field(init=False)

    def __post_init__(self, multiplier):
        if type(self.units) is not int or type(multiplier) is not int:
            raise TypeError("exact integers required")
        if not 1 <= self.units <= 100 or not 1 <= multiplier <= 10:
            raise ValueError("outside batch bounds")
        object.__setattr__(self, "total", self.units * multiplier)

b = Batch(units=4, multiplier=3)
print(b)
print([f.name for f in fields(b)])
print(b.schema, "multiplier" in vars(b))
print(replace(b, units=5, multiplier=3))
try:
    replace(b, units=5)
except (TypeError, ValueError) as exc:
    print(type(exc).__name__)
assert b.total == 12
```

Expected output:

```text
Batch(units=4, total=12)
['units', 'total']
batch-v1 False
Batch(units=5, total=15)
TypeError
```

Trace: the generated initializer accepts two keyword-only inputs. It stores `units`, passes the multiplier to the hook, and the hook checks both before setting `total` once. `object.__setattr__` bypasses ordinary frozen assignment and is used only to establish the derived value during construction. The class-wide schema string is not a normal field. The replacement creates another `Batch` through initialization, so the nondefault `InitVar` must be supplied again. The shown `TypeError` is the observed CPython 3.13.5 exception; focus on the required-input contract rather than an exact exception type across versions. If a defaulted `InitVar` is omitted on replacement, the default may be used instead of the original input. When a value is necessary for reconstructing the model consistently, storing a validated value can be a better design than using `InitVar`.

```text
call Batch(units=4, multiplier=3)
  -> generated initializer stores units
  -> hook receives multiplier (temporary input)
  -> validate both -> compute total
  -> return initialized object: {units:4, total:12}
class namespace: schema = "batch-v1"
```

`replace(obj, **changes)` returns a new object of the same dataclass type through initialization. `init=False` fields cannot be passed as changes, and are not copied from the old object by this utility; they must be established by the new initialization path. Avoid relying on an exact error type for this rejection across 3.13 patch releases (File 09 explained the observed difference). Replacement does not promise deep copying. A custom initializer may have different behavior from the generated one; a hook is not invoked automatically by every possible construction path.

## 6. Equality, ordering and hashing as engineering contracts

### 6.1 Select semantic fields before enabling comparison

Recall the difference between identity (`is`) and equality (`==`). Dataclass generated equality compares selected fields for objects of the same concrete class. Python 3.13 changed the generated field-comparison implementation from tuple comparison to individual comparisons; unusual values such as NaN or custom equality objects can differ from earlier versions. Do not infer equivalence for arbitrary numeric or mutable values. A value model should specify a domain where its comparisons make sense.

`order=True` generates `__lt__`, `__le__`, `__gt__`, `__ge__` by lexicographic comparison of included fields in declaration order, with the same concrete-type requirement. Lexicographic means the first differing field decides; subsequent fields are only relevant when earlier fields compare equal. It is not automatically ordering by the field named `priority`, nor is it ordering by a business status or time unless you explicitly model that choice. `order=True, eq=False` is invalid; defining an ordering method locally and asking the decorator to generate ordering is also invalid. Prefer `sorted(items, key=...)` if different callers need different ordering policies.

Hashing is a separate decision. Equal hashable objects must have equal hashes; unequal objects can have equal hashes. Hash values should remain stable while the object is used in a dictionary or set. For ordinary dataclass defaults, assuming no explicit hash implementation or special inherited behavior:

| eq | frozen | Default hash treatment |
|---|---|---|
| True | False | Unhashable (`__hash__ = None`) |
| True | True | Generated hash from selected fields, if their values support hashing |
| False | Either | Leave inherited hash behavior unchanged |

`unsafe_hash=True` requests a generated hash despite some otherwise-unhashable configurations. It does not make mutable data safe. A field's `hash=None` follows `compare`; excluding a compared field from hashing is permitted when justified (more collisions possible), but including a field in hashing that equality ignores can break the contract. Do not make this change to fix a failing dictionary insertion. Choose a stable identifier or a validated immutable value instead. Do not store process-dependent hash values as persistent database identifiers or cross-process cache keys.

### D04 — Ordering, equality exclusions and hash consistency

```python
from dataclasses import dataclass, field

@dataclass(frozen=True, order=True)
class WorkKey:
    priority: int
    job: str
    trace: str = field(default="", compare=False, repr=False)

x = WorkKey(1, "A", "trace-1")
y = WorkKey(1, "A", "trace-2")
z = WorkKey(2, "B")
print(x == y, hash(x) == hash(y))
print([j.job for j in sorted([z, x])])
print({x: "ready"}[y])

@dataclass(eq=False)
class MutableIdentity:
    amount: int

print(MutableIdentity(1) == MutableIdentity(1))
try:
    @dataclass(order=True, eq=False)
    class BadOrder:
        n: int
except ValueError as exc:
    print(type(exc).__name__)

@dataclass(unsafe_hash=True)
class UnsafeKey:
    quantity: int

key = UnsafeKey(1)
old = UnsafeKey(1)
key.quantity = 2
print(key == old)
# Do not place this mutable value in a hash-based collection.
```

Expected output:

```text
True True
['A', 'B']
ready
False
ValueError
False
```

`x` and `y` are equal because their compared fields match. They must have equal hashes; a lookup using either works. `trace` can differ without changing the domain key. Here the example assumes priority and job together define the ordering/equality policy. If a scheduler has changing priority, use a separate immutable identifier and an explicit scheduling key. `UnsafeKey` demonstrates that a generated hash does not freeze data; changing its equality-relevant field is already sufficient reason not to use it as a key. Do not depend on a particular numeric hash or a particular broken lookup outcome, since collisions and hash-table behavior vary.

## 7. Inherited dataclass fields and slots

### 7.1 Inheritance and initialization

For ordinary dataclass inheritance, the decorator examines dataclass bases in reverse method resolution order and then adds the current class fields. A subclass can override the type/default of a field while retaining its position in the combined field order. Generated initialization includes inherited dataclass fields; it does not automatically call each base initializer. If the base is not a dataclass and its initializer is required, call it explicitly from an appropriate hook or use composition. If a subclass overrides `__post_init__`, it must arrange any required base-hook work (e.g. in simple non-slotted inheritance `super().__post_init__()` when that method exists). Never call a base generated initializer just to initialize fields again: duplicated state updates and validation can result. A base `InitVar` and subclass hook signature must be compatible.

A nondefault positional field cannot follow a defaulted positional field in a generated constructor, including inherited fields. Solve the actual API design problem by selecting keyword-only fields or restructuring the model, rather than assigning meaningless defaults. Frozen and nonfrozen dataclass bases/subclasses cannot be mixed freely; in ordinary single inheritance the frozen settings must agree. Do not infer the same rules for attrs or arbitrary ordinary base classes.

### 7.2 Slots and weak references

A regular user-defined class often has an instance dictionary that permits adding attributes dynamically. `@dataclass(slots=True)` creates a replacement class with slot-based attribute storage rather than the usual per-instance dictionary in a simple class with no dict-bearing base. A slot describes storage for a declared attribute; it is not a guarantee of immutability, privacy or validation. Inheritance from a class with an instance dictionary can retain dynamic attributes. Python 3.11+ avoids regenerating slots already present in bases; use `fields()` instead of `__slots__` to discover dataclass fields. `weakref_slot=True` adds weak-reference support in the simple slotted case and requires `slots=True`; a weak reference does not keep the referent alive. Full lifecycle and memory measurements come later.

```text
Regular instance (conceptual): record -> instance dictionary -> field values
Simple slotted instance: record -> declared storage positions -> field values
Both still reference Python objects; neither recursively compresses those values.
```

Slots can reduce per-instance overhead for many small objects, but exact savings depend on interpreter, class hierarchy, workload and referenced values. A shallow `sys.getsizeof()` number does not count every object reachable from a model. Do not optimize on that number alone. Python's 3.13 dataclass documentation also warns about zero-argument `super()` in slotted dataclasses because the decorator returns a new class; use explicit two-argument `super(CurrentClass, self)` where relevant, or choose non-slotted classes when simpler. Full descriptor and replacement-class mechanics are deferred.

### D05 — Inheritance, hooks, field order and weak references

```python
from dataclasses import dataclass, field, fields
import weakref

@dataclass
class BaseRecord:
    sku: str
    quantity: int = 0

    def __post_init__(self):
        if type(self.quantity) is not int or self.quantity < 0:
            raise ValueError("invalid quantity")

try:
    @dataclass
    class Broken(BaseRecord):
        warehouse: str
except TypeError as exc:
    print(type(exc).__name__)

@dataclass
class LocatedRecord(BaseRecord):
    warehouse: str = field(kw_only=True)

    def __post_init__(self):
        super().__post_init__()
        if not self.warehouse:
            raise ValueError("empty warehouse")

print(LocatedRecord("A", warehouse="W1"))
print([f.name for f in fields(LocatedRecord)])
try:
    LocatedRecord("A", -1, warehouse="W1")
except ValueError as exc:
    print(type(exc).__name__)

@dataclass(slots=True, weakref_slot=True)
class Compact:
    qty: int

c = Compact(1)
c.qty = 2
print(c.qty, hasattr(c, "__dict__"), weakref.ref(c)() is c)
try:
    c.other = 3
except AttributeError as exc:
    print(type(exc).__name__)
```

Expected output:

```text
TypeError
LocatedRecord(sku='A', quantity=0, warehouse='W1')
['sku', 'quantity', 'warehouse']
ValueError
2 False True
AttributeError
```

The failing class definition demonstrates that parameter-order errors can happen before object creation. The keyword-only subclass field fixes the signature without changing the requirement. The subclass hook deliberately preserves the base quantity invariant. Slots are demonstrated in an unrelated simple class to avoid implying that adding slots to a dict-bearing parent removes the dictionary. `c.qty` remains mutable. The weak reference is alive because `c` remains strongly referenced; this is not a garbage-collection experiment.

## 8. Introducing attrs: similar intent, different defaults

`attrs` is an external library. Its modern class decorator is `@define` (or `@frozen` for a frozen model), and `attrs.field()` configures generated attributes. It supports annotations, but annotations alone do not enforce runtime values. You can also declare fields without annotations using `field()`. Avoid mixing annotated implicit fields and unannotated explicit fields indiscriminately: automatic detection may choose the non-annotation mode. Use consistent annotated declarations for this curriculum.

| Design choice | Standard dataclass (Python 3.13) | Modern attrs 26.1.0 |
|---|---|---|
| Decorator | `dataclass` | `define` / `frozen` |
| Default slot policy | False | True |
| Weakref slot policy | False | True, relevant with slots |
| Equality | Generated by default for ordinary classes | Generated by default for ordinary classes |
| Ordering | False | False |
| Frozen | False | False with define; true with frozen |
| Per-instance default | `field(default_factory=list)` | `field(factory=list)` |
| Field comparison | `compare=False` | `eq=False` (and appropriate order policy) |
| Per-field validator/converter | Explicit code | Built-in configuration mechanisms |
| Assignment validation | None generated by ordinary dataclass | Default mutable `define` hooks convert/validate configured fields |
| Replace | `dataclasses.replace` | `attrs.evolve` |
| Inspect fields | `dataclasses.fields` | `attrs.fields` / `fields_dict` |
| Dependency | Bundled with Python 3.7+ | External package, pin and review |

These are ordinary defaults, not universal across all flags, decorators or versions. `@attr.s` is the older API with different defaults; do not apply modern `define` assumptions to it. A library version can change behavior without changing your source syntax. Test the effective generated interfaces.

### D06 — Roadmap attrs example, validators and default factories

```python
from attrs import define, field, validators, fields

@define
class Count:
    value: int = field(validator=validators.ge(0))

assert Count(1).value == 1
print(Count(1), Count(1.5).value, Count(True).value)

@define
class TypedCount:
    value: int = field(validator=[validators.instance_of(int), validators.ge(0)])
    notes: list[str] = field(factory=list)

first = TypedCount(2)
second = TypedCount(2)
first.notes.append("synthetic")
print(first.notes, second.notes, hasattr(first, "__dict__"))
print(TypedCount(True).value)
print([f.name for f in fields(TypedCount)])
for invalid in ("2", -1):
    try:
        TypedCount(invalid)
    except (TypeError, ValueError) as exc:
        print(type(exc).__name__)
```

Expected output:

```text
Count(value=1) 1.5 True
['synthetic'] [] False
True
['value', 'notes']
TypeError
ValueError
```

`ge(0)` checks the lower bound using comparison; it does not require integer type. `instance_of(int)` uses instance semantics, and bool is an int subclass. Combining the two satisfies a broad integer contract but still accepts bool; for exact domain integers write a custom validator (D09). A list of validators is composed by the library; failed checks raise exceptions. The separate default lists come from `factory=list`, not from slots or validation. A caller-provided list can still be shared. The annotations on `Count` and the notes list do not validate nested contents. For bounded nested structures, check container type, size and every element before admitting a value.

## 9. Converters, validators and initialization lifecycle

A converter transforms a representation into the stored value. A validator checks whether an admitted value satisfies a contract, usually raising an exception on failure. Conversion can be helpful for text parsing, but implicit coercion can also hide invalid data. For example `int(3.8)` becomes `3` and `int(True)` becomes `1`. A rule requiring an exact integer must reject these before they are silently normalized. Decide which input representations the model may accept; do not assume a converter is a security filter.

A custom validator normally has parameters `(instance, attribute, value)`; `attribute.name` identifies the declaration. It raises on rejection, and its return value is not used to transform the field. A common converter accepts one argument and returns the transformed value. `attrs.Converter` supports additional context when necessary, but avoid complex dependencies between conversion steps. Conversion may run before later fields exist. Validators during generated initialization run after field assignments, and the post-init hook runs after validation. For mutable `define` models, configured setters normally run conversion and validation on ordinary field rebinding; this does not happen when a nested list is mutated in-place. Custom `on_setattr` can change or disable hooks, and validators can be disabled through library facilities. Do not disable them to make tests pass.

```text
Generated attrs initialization (normal enabled validators):
  __attrs_pre_init__ (if defined)
  for each field in order:
      select supplied value or evaluate default/factory
      convert if configured
      assign
  run configured validators
  __attrs_post_init__ (if defined)
  return initialized instance
```

Hooks are optional. A pre-init hook can arrange an ordinary base initializer; a post-init hook can compute a derived value or check cross-field invariants. When defining a custom initializer, attrs may generate `__attrs_init__` as a helper (consult versioned API); manually initialized models must arrange their own required steps. Hooks are not magic transactions. Failure does not undo previous side effects. Keep initializers, validators and converters free of network, database and irreversible effects. A post-init cross-field rule does not automatically run after every later assignment. Use frozen values or explicit update methods for cross-field consistency.

### D07 — Trace conversion, validation, assignment and nested mutation

```python
from attrs import define, field, validate

steps = []

def convert_count(raw):
    steps.append("convert")
    if type(raw) is int:
        return raw
    if type(raw) is str and 1 <= len(raw) <= 3 and raw.isascii() and raw.isdecimal():
        return int(raw)
    raise TypeError("integer or short ASCII digits required")

def validate_count(instance, attribute, value):
    steps.append("validate")
    if type(value) is not int or not 0 <= value <= 100:
        raise ValueError("count outside bounds")

def validate_notes(instance, attribute, value):
    if type(value) is not list or len(value) > 4 or any(type(x) is not str for x in value):
        raise ValueError("invalid notes")

@define
class Counter:
    count: int = field(converter=convert_count, validator=validate_count)
    notes: list[str] = field(factory=list, validator=validate_notes)

    def __attrs_pre_init__(self):
        steps.append("pre")

    def __attrs_post_init__(self):
        steps.append("post")

c = Counter("12")
print(c.count, steps)
steps.clear()
c.count = "9"
print(c.count, steps)
try:
    c.count = "999"
except ValueError as exc:
    print(type(exc).__name__, c.count)
c.notes.append(42)  # intentional nested mutation violating the contract
print(c.notes)
try:
    validate(c)
except ValueError as exc:
    print(type(exc).__name__)
```

Expected output:

```text
12 ['pre', 'convert', 'validate', 'post']
9 ['convert', 'validate']
ValueError 9
[42]
ValueError
```

The digit converter accepts only an exact int or bounded ASCII decimal text, not arbitrary objects, signs or floats. The range validator checks the normalized value. The example intentionally accepts both types for its constructor and assignments; a static checker may require a more precise converter input annotation (M11). Rejected assignment leaves the old scalar value unchanged in this simple pure-validator example. Nested mutation bypasses assignment hooks; the explicit `attrs.validate(c)` runs configured validators on current fields, not converters or post-init hooks. It detects the invalid list but does not undo mutation. The global `steps` list is a local trace device, not a recommended production logger. Keep real validators side-effect-free.

## 10. attrs inheritance, evolve and version-dependent interfaces

`attrs.evolve(instance, **changes)` constructs a new instance using initialization parameters. It uses initializer argument names, not necessarily the stored attribute names (e.g. private names may have aliases). It does not deep-copy existing values, does not accept `init=False` fields as normal arguments and does not guarantee that a custom initializer implements validation. Converters may run again on already converted values. Therefore a converter used with `evolve` should accept the stored canonical value and preserve its meaning, or you need an explicit replacement policy. A frozen attrs value rejects normal rebinding but can contain mutable objects; the same shallow-freeze and ownership caveats apply. Generated equality and hash policy for simple ordinary attrs classes follows similar principles to dataclasses; do not rely on a forced hash or mix incompatible equality and hash exclusions.

The attrs 25.4.0 change is especially important when reading older examples: with modern `define` in 26.1.0, `kw_only=True` applies to fields defined in that class and respects explicit field-level `kw_only=False`; it does not make inherited positional fields keyword-only. `force_kw_only=True` with class-wide keyword-only restores the earlier all-field behavior. Do not automatically migrate old constructors using only a search-and-replace. `attrs` and dataclasses also have different field-collection details for complex inheritance. Keep hierarchies small, inspect signatures and avoid mixing the decorators within one hierarchy without a separately tested design.

### D08 — Compare keyword-only inheritance and frozen replacement

```python
from attrs import define, field, frozen, evolve, validators
from inspect import signature, Parameter

@define
class Root:
    sku: str

@define(kw_only=True)
class Child(Root):
    quantity: int = field(validator=validators.ge(0))

@define(kw_only=True, force_kw_only=True)
class AllNamed(Root):
    quantity: int

for cls in (Child, AllNamed):
    print([p.name for p in signature(cls).parameters.values()
           if p.kind is Parameter.KEYWORD_ONLY])
print(Child("A", quantity=2))

@frozen
class Key:
    sku: str
    label: str = field(default="", repr=False, eq=False)

k = Key("A", "first")
other = evolve(k, label="second")
print(k == other, hash(k) == hash(other), k is other)
try:
    k.sku = "B"
except AttributeError as exc:
    print(type(exc).__name__)
```

Expected output:

```text
['quantity']
['sku', 'quantity']
Child(sku='A', quantity=2)
True True False
FrozenInstanceError
```

The first two lines demonstrate the actual version-specific contract, not just a general claim that keyword-only applies everywhere. The frozen `Key` ignores the nonsemantic label for equality; the label is not removed from the instance. `evolve` returns a distinct object, and unchanged equality fields result in an equal value. Neither `Key` nor `Child` validates the SKU in this demonstration; the next case study does.

## 11. D09 — Implement the same inventory contract with both libraries

### 11.1 Design before selecting a decorator

Build two immutable inventory snapshot implementations, both representing the same conceptual contract. A SKU identifies a stock item in the domain. A snapshot additionally captures quantities and tags; it is not a mutable inventory service. Do not make one library more permissive than the other simply to make its code shorter.

| Rule | Contract |
|---|---|
| SKU | Exact string of 1–16 ASCII uppercase letters, digits or hyphens; first character not restricted beyond this set |
| Quantity | Exact int excluding bool; 0–10,000 inclusive |
| Reserved | Exact int; same range, and no greater than quantity |
| Tags | Exact tuple, at most 4 unique exact strings, each 1–16 ASCII lowercase letters, digits or hyphens |
| Source | Exact string of 1–16 ASCII letters/digits/hyphens; diagnostic only, defaults to `local` |
| Available | `quantity - reserved`, a computed method rather than stored stale data |
| Equality | Same concrete implementation class and same SKU, quantity, reserved, tags; source excluded |
| Update | Return new validated instance; invalid changes leave original unchanged |
| Export | Explicit dictionary with SKU, quantity, reserved, tags as fresh list; omit source |

The accepted domain types are already canonical. The external adapter accepts an exact dictionary with required `sku` and `quantity`, optional `reserved`, `tags` (list) and `source`; rejects unknown keys. No implicit numeric coercion or text normalization. It checks type and bounds before converting a list to a tuple, and lets the domain constructor enforce canonical invariants. All fields are keyword-only, and the two implementations explicitly opt into slots and freezing. Shared validation functions express the domain contract once; the library-specific wiring is what differs. This is a comparison, not a recommendation to ship two production model classes.

```text
raw synthetic dict -> parse_row -> bounded constructor arguments
                               -> DataStock (dataclasses)
                               -> AttrStock (attrs)
                                      |
                          shared domain rules
                                      |
                   computed available / explicit export
                          checked new snapshot
```

### 11.2 Complete implementation

The implementation is kept identical in the regression suite in §12 so you can copy either block independently. The helper functions avoid embedding library-specific details in core rules. A `TypeError` signifies an incorrect type or shape; a `ValueError` signifies a correctly typed value outside the admitted domain. Unknown/missing keys are invalid record shape and use `ValueError` here. The bounds are lesson-specific, not universal inventory standards.

```python
from dataclasses import dataclass, field as dc_field, replace
from attrs import frozen, field as at_field, evolve
from typing import ClassVar

UPPER = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-"
LOWER = "abcdefghijklmnopqrstuvwxyz0123456789-"


def check_text(value, alphabet, name):
    if type(value) is not str:
        raise TypeError(f"{name} must be an exact string")
    if not 1 <= len(value) <= 16 or any(c not in alphabet for c in value):
        raise ValueError(f"invalid {name}")


def check_qty(value):
    if type(value) is not int:
        raise TypeError("quantity must be an exact integer")
    if not 0 <= value <= 10000:
        raise ValueError("quantity outside bounds")


def check_tags(tags):
    if type(tags) is not tuple:
        raise TypeError("tags must be a tuple")
    if len(tags) > 4:
        raise ValueError("too many tags")
    for tag in tags:
        check_text(tag, LOWER, "tag")
    if len(set(tags)) != len(tags):
        raise ValueError("duplicate tag")


def check_relation(quantity, reserved):
    if reserved > quantity:
        raise ValueError("reserved exceeds quantity")


def check_source(value):
    check_text(value, UPPER + LOWER, "source")


def sku_validator(instance, attribute, value):
    check_text(value, UPPER, "sku")


def qty_validator(instance, attribute, value):
    check_qty(value)


def tags_validator(instance, attribute, value):
    check_tags(value)


def source_validator(instance, attribute, value):
    check_source(value)


@dataclass(frozen=True, slots=True, kw_only=True)
class DataStock:
    schema: ClassVar[str] = "stock-v1"
    sku: str = dc_field(metadata={"role": "identifier"})
    quantity: int
    reserved: int = 0
    tags: tuple[str, ...] = ()
    source: str = dc_field(default="local", repr=False, compare=False)

    def __post_init__(self):
        check_text(self.sku, UPPER, "sku")
        check_qty(self.quantity)
        check_qty(self.reserved)
        check_tags(self.tags)
        check_source(self.source)
        check_relation(self.quantity, self.reserved)

    def available(self):
        return self.quantity - self.reserved

    def with_reserved(self, reserved):
        return replace(self, reserved=reserved)


@frozen(slots=True, kw_only=True)
class AttrStock:
    schema: ClassVar[str] = "stock-v1"
    sku: str = at_field(validator=sku_validator, metadata={"role": "identifier"})
    quantity: int = at_field(validator=qty_validator)
    reserved: int = at_field(default=0, validator=qty_validator)
    tags: tuple[str, ...] = at_field(default=(), validator=tags_validator)
    source: str = at_field(default="local", repr=False, eq=False, validator=source_validator)

    def __attrs_post_init__(self):
        check_relation(self.quantity, self.reserved)

    def available(self):
        return self.quantity - self.reserved

    def with_reserved(self, reserved):
        return evolve(self, reserved=reserved)


def parse_row(model, row):
    if model is not DataStock and model is not AttrStock:
        raise TypeError("unsupported model class")
    if type(row) is not dict:
        raise TypeError("row must be an exact dictionary")
    allowed = {"sku", "quantity", "reserved", "tags", "source"}
    if len(row) > len(allowed) or any(type(k) is not str for k in row):
        raise ValueError("invalid keys")
    if not {"sku", "quantity"} <= row.keys() or not row.keys() <= allowed:
        raise ValueError("missing or unknown keys")
    tags = row.get("tags", [])
    if type(tags) is not list:
        raise TypeError("raw tags must be a list")
    if len(tags) > 4:
        raise ValueError("too many raw tags")
    for tag in tags:
        check_text(tag, LOWER, "tag")
    return model(sku=row["sku"], quantity=row["quantity"],
                 reserved=row.get("reserved", 0), tags=tuple(tags),
                 source=row.get("source", "local"))


def export_row(stock):
    if type(stock) not in (DataStock, AttrStock):
        raise TypeError("unsupported model")
    # Recheck the outbound contract explicitly, including possible corrupted state.
    check_text(stock.sku, UPPER, "sku")
    check_qty(stock.quantity)
    check_qty(stock.reserved)
    check_relation(stock.quantity, stock.reserved)
    check_tags(stock.tags)
    check_source(stock.source)
    return {"sku": stock.sku, "quantity": stock.quantity,
            "reserved": stock.reserved, "tags": list(stock.tags)}


row = {"sku": "A-1", "quantity": 5, "tags": ["fragile"], "source": "batch1"}
a = parse_row(DataStock, row)
b = parse_row(AttrStock, row)
row["tags"].append("new")
print(a)
print(b)
print(export_row(a) == export_row(b), a == b)
for stock in (a, b):
    updated = stock.with_reserved(3)
    print(stock.available(), updated.available(), updated.tags)
    try:
        updated.with_reserved(6)
    except ValueError as exc:
        print(type(exc).__name__, updated.reserved)
    same = type(stock)(sku="A-1", quantity=5, tags=("fragile",), source="other")
    print(stock == same, {stock: "ok"}[same])
```

Expected output:

```text
DataStock(sku='A-1', quantity=5, reserved=0, tags=('fragile',))
AttrStock(sku='A-1', quantity=5, reserved=0, tags=('fragile',))
True False
5 2 ('fragile',)
ValueError 3
True ok
5 2 ('fragile',)
ValueError 3
True ok
```

### 11.3 Execution trace and correctness reasoning

| Step | Operation | Observable state |
|---|---|---|
| 1 | Parse the raw dict | Check key shape and bounded tag list; no mutation of caller data |
| 2 | Build both objects | Each has immutable primitive fields and a tuple of strings |
| 3 | Append to raw tags | Caller list changes; neither model changes |
| 4 | Compare exports | Same admitted business fields; class-specific equality still false across implementations |
| 5 | Reserve three | A distinct instance now has reserved=3 and available=2; original remains at 5 available |
| 6 | Attempt reserve six | Raises; no successful new object returned; original updated snapshot unchanged |
| 7 | Compare different source | Same semantic fields; dictionary lookup with equal key succeeds |

The invariant is `0 <= reserved <= quantity <= 10000`. Both classes first establish primitive validity and then the cross-field relation. `with_reserved` sets the absolute reserved quantity, not a delta; the name and examples make this explicit. If an application needs increment, release, idempotency or concurrent reservation rules, those are additional operations and requirements. This snapshot cannot by itself prevent concurrent oversell at a database boundary. File 11 handles state transitions; later modules handle transactions/concurrency.

Why not compare only the SKU? That would make snapshots with different quantities compare equal and hide a material change. Why not include source? It is a diagnostic label, not business state, under this chosen contract. If the business requires source provenance as part of identity, change the equality contract and associated tests explicitly. Why keep export separate? Generated representations and generic serializers may contain fields irrelevant to the consumer. A projection declares exactly what leaves the boundary. Even with `repr=False`, neither library is a secrets vault.

Why no converter in the final attrs model? We already convert the raw list in the adapter, leaving both constructors strict and predictable. Converters are useful when a deliberate input policy justifies them (D07). Using them here would blur the comparison or make direct constructor contracts differ. Shared functions also avoid duplicating the business rules. The methods are deliberately small; no generic factory hierarchy is needed.

### 11.4 Cost reasoning

For a model with `f` compared/stored fields and a total of `t` characters in inspected text, primitive validation and equality are bounded by the inspected fields and values; the worst-case scan is proportional to `f+t` for these short primitive fields and tag elements. A tuple conversion for `k` tags takes O(k) time and additional references; checking uniqueness with a set typically takes O(k) expected time and O(k) extra storage under ordinary hash-table behavior. String hashing/comparison also depends on text lengths; the supplied small limits bound the work. The generated initializer invokes each configured field operation, so a validator performing a large scan or external I/O could dominate cost. `available()` performs one bounded integer subtraction. Replacement and export repeat validation; export allocates a dictionary and a fresh tag list. No speed superiority of one library is asserted. Profile equivalent validated workloads later using M21, with fixed interpreter/build, equal contracts, warmup, repeated runs and memory measurements that account for referenced objects. Slots alone cannot justify a dependency.

## 12. D10 — Automated behavioral verification

The following suite intentionally embeds exactly the D09 implementation so it can run independently. In a real package, import the implementation from its module; do not maintain duplicate definitions in production. Tests use explicit expectations derived from the contract, not from the implementation. Each test runs the same checks for both libraries using `subTest`, so a parity failure identifies which implementation failed. The tests also distinguish cross-class equality from equivalent projections. Save this block as `test_models10.py`.

```python
from dataclasses import dataclass, field as dc_field, replace
from attrs import frozen, field as at_field, evolve
from typing import ClassVar

UPPER = "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-"
LOWER = "abcdefghijklmnopqrstuvwxyz0123456789-"


def check_text(value, alphabet, name):
    if type(value) is not str:
        raise TypeError(f"{name} must be an exact string")
    if not 1 <= len(value) <= 16 or any(c not in alphabet for c in value):
        raise ValueError(f"invalid {name}")


def check_qty(value):
    if type(value) is not int:
        raise TypeError("quantity must be an exact integer")
    if not 0 <= value <= 10000:
        raise ValueError("quantity outside bounds")


def check_tags(tags):
    if type(tags) is not tuple:
        raise TypeError("tags must be a tuple")
    if len(tags) > 4:
        raise ValueError("too many tags")
    for tag in tags:
        check_text(tag, LOWER, "tag")
    if len(set(tags)) != len(tags):
        raise ValueError("duplicate tag")


def check_relation(quantity, reserved):
    if reserved > quantity:
        raise ValueError("reserved exceeds quantity")


def check_source(value):
    check_text(value, UPPER + LOWER, "source")


def sku_validator(instance, attribute, value):
    check_text(value, UPPER, "sku")


def qty_validator(instance, attribute, value):
    check_qty(value)


def tags_validator(instance, attribute, value):
    check_tags(value)


def source_validator(instance, attribute, value):
    check_source(value)


@dataclass(frozen=True, slots=True, kw_only=True)
class DataStock:
    schema: ClassVar[str] = "stock-v1"
    sku: str = dc_field(metadata={"role": "identifier"})
    quantity: int
    reserved: int = 0
    tags: tuple[str, ...] = ()
    source: str = dc_field(default="local", repr=False, compare=False)

    def __post_init__(self):
        check_text(self.sku, UPPER, "sku")
        check_qty(self.quantity)
        check_qty(self.reserved)
        check_tags(self.tags)
        check_source(self.source)
        check_relation(self.quantity, self.reserved)

    def available(self):
        return self.quantity - self.reserved

    def with_reserved(self, reserved):
        return replace(self, reserved=reserved)


@frozen(slots=True, kw_only=True)
class AttrStock:
    schema: ClassVar[str] = "stock-v1"
    sku: str = at_field(validator=sku_validator, metadata={"role": "identifier"})
    quantity: int = at_field(validator=qty_validator)
    reserved: int = at_field(default=0, validator=qty_validator)
    tags: tuple[str, ...] = at_field(default=(), validator=tags_validator)
    source: str = at_field(default="local", repr=False, eq=False, validator=source_validator)

    def __attrs_post_init__(self):
        check_relation(self.quantity, self.reserved)

    def available(self):
        return self.quantity - self.reserved

    def with_reserved(self, reserved):
        return evolve(self, reserved=reserved)


def parse_row(model, row):
    if model is not DataStock and model is not AttrStock:
        raise TypeError("unsupported model class")
    if type(row) is not dict:
        raise TypeError("row must be an exact dictionary")
    allowed = {"sku", "quantity", "reserved", "tags", "source"}
    if len(row) > len(allowed) or any(type(k) is not str for k in row):
        raise ValueError("invalid keys")
    if not {"sku", "quantity"} <= row.keys() or not row.keys() <= allowed:
        raise ValueError("missing or unknown keys")
    tags = row.get("tags", [])
    if type(tags) is not list:
        raise TypeError("raw tags must be a list")
    if len(tags) > 4:
        raise ValueError("too many raw tags")
    for tag in tags:
        check_text(tag, LOWER, "tag")
    return model(sku=row["sku"], quantity=row["quantity"],
                 reserved=row.get("reserved", 0), tags=tuple(tags),
                 source=row.get("source", "local"))


def export_row(stock):
    if type(stock) not in (DataStock, AttrStock):
        raise TypeError("unsupported model")
    # Recheck the outbound contract explicitly, including possible corrupted state.
    check_text(stock.sku, UPPER, "sku")
    check_qty(stock.quantity)
    check_qty(stock.reserved)
    check_relation(stock.quantity, stock.reserved)
    check_tags(stock.tags)
    check_source(stock.source)
    return {"sku": stock.sku, "quantity": stock.quantity,
            "reserved": stock.reserved, "tags": list(stock.tags)}


import unittest


class StockTests(unittest.TestCase):
    models = (DataStock, AttrStock)

    def test_defaults_and_boundary(self):
        for cls in self.models:
            with self.subTest(model=cls.__name__):
                zero = cls(sku="A", quantity=0)
                full = cls(sku="A", quantity=10000, reserved=10000)
                self.assertEqual((zero.available(), zero.tags, zero.source), (0, (), "local"))
                self.assertEqual(full.available(), 0)

    def test_integer_types(self):
        for cls in self.models:
            for value in (True, False, 1.0, "1", None):
                with self.subTest(model=cls.__name__, value=value):
                    with self.assertRaises(TypeError):
                        cls(sku="A", quantity=value)
                    with self.assertRaises(TypeError):
                        cls(sku="A", quantity=5, reserved=value)

    def test_ranges_and_relation(self):
        for cls in self.models:
            for kwargs in ({"quantity": -1}, {"quantity": 10001},
                           {"quantity": 5, "reserved": 6},
                           {"quantity": 5, "reserved": -1}):
                with self.subTest(model=cls.__name__, kwargs=kwargs):
                    with self.assertRaises(ValueError):
                        cls(sku="A", **kwargs)

    def test_sku_and_source(self):
        for cls in self.models:
            for sku in ("", "a", "A " , "A" * 17, "é"):
                with self.subTest(model=cls.__name__, sku=sku):
                    with self.assertRaises(ValueError):
                        cls(sku=sku, quantity=1)
            with self.assertRaises(TypeError):
                cls(sku=1, quantity=1)
            with self.assertRaises(ValueError):
                cls(sku="A", quantity=1, source="bad source")

    def test_tag_contract(self):
        for cls in self.models:
            for tags in (("x", "x"), ("a", "b", "c", "d", "e"), ("A",), ("",)):
                with self.subTest(model=cls.__name__, tags=tags):
                    with self.assertRaises(ValueError):
                        cls(sku="A", quantity=1, tags=tags)
            for tags in (["a"], (1,), (("a",),)):
                with self.subTest(model=cls.__name__, tags=tags):
                    with self.assertRaises(TypeError):
                        cls(sku="A", quantity=1, tags=tags)

    def test_constructor_keyword_only(self):
        for cls in self.models:
            with self.subTest(model=cls.__name__):
                with self.assertRaises(TypeError):
                    cls("A", 1)

    def test_shape_rejection(self):
        for cls in self.models:
            for row in ({}, {"sku": "A", "quantity": 1, "extra": 1},
                        {"sku": "A", 1: 2, "quantity": 1}):
                with self.subTest(model=cls.__name__, row=row):
                    with self.assertRaises(ValueError):
                        parse_row(cls, row)
            for row in ([], {"sku": "A", "quantity": 1, "tags": ("x",)}):
                with self.assertRaises(TypeError):
                    parse_row(cls, row)

    def test_boundary_ownership_and_projection(self):
        for cls in self.models:
            with self.subTest(model=cls.__name__):
                row = {"sku": "A", "quantity": 5, "tags": ["x"], "source": "batch"}
                model = parse_row(cls, row)
                row["tags"].append("y")
                expected = {"sku": "A", "quantity": 5, "reserved": 0, "tags": ["x"]}
                exported = export_row(model)
                self.assertEqual(exported, expected)
                exported["tags"].append("z")
                self.assertEqual(export_row(model), expected)
                self.assertNotIn("batch", repr(model))

    def test_replacement_and_failure_atomicity(self):
        for cls in self.models:
            with self.subTest(model=cls.__name__):
                original = cls(sku="A", quantity=5)
                changed = original.with_reserved(3)
                self.assertIs(type(changed), cls)
                self.assertIsNot(original, changed)
                self.assertEqual((original.available(), changed.available()), (5, 2))
                before = export_row(changed)
                with self.assertRaises(ValueError):
                    changed.with_reserved(6)
                self.assertEqual(export_row(changed), before)

    def test_equality_hash_and_cross_class(self):
        for cls in self.models:
            with self.subTest(model=cls.__name__):
                a = cls(sku="A", quantity=1, source="one")
                b = cls(sku="A", quantity=1, source="two")
                self.assertEqual(a, b)
                self.assertEqual(hash(a), hash(b))
                self.assertEqual({a: "ok"}[b], "ok")
                self.assertNotEqual(a, cls(sku="A", quantity=2))
                self.assertNotEqual(a, cls(sku="A", quantity=1, tags=("x",)))
        a = DataStock(sku="A", quantity=1)
        b = AttrStock(sku="A", quantity=1)
        self.assertNotEqual(a, b)
        self.assertEqual(export_row(a), export_row(b))

    def test_frozen_assignment(self):
        for cls in self.models:
            with self.subTest(model=cls.__name__):
                a = cls(sku="A", quantity=1)
                with self.assertRaises(AttributeError):
                    a.quantity = 2
                self.assertEqual(a.quantity, 1)

    def test_export_defensive_check(self):
        for cls in self.models:
            with self.subTest(model=cls.__name__):
                a = cls(sku="A", quantity=1)
                # Deliberate corruption for a local negative test only.
                object.__setattr__(a, "reserved", 2)
                with self.assertRaises(ValueError):
                    export_row(a)


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Expected result: all 12 named tests pass (each includes multiple cases); runner timing varies. A passing suite proves only the selected behavior under this environment. It is not proof of every possible library API or hostile interpreter behavior. The corruption test is not a normal update technique; it demonstrates why freeze is not a security boundary. It never touches external state.

**Mutation experiment A:** in a disposable copy of the suite, change `if type(value) is not int:` in `check_qty` to `if not isinstance(value, int):`. Keep tests unchanged. Predict which bool cases fail, run the suite and retain the failure log. Restore the exact check.

**Mutation experiment B:** remove the raise from the `check_relation` rule (use a temporary no-op body). Predict which constructor/update/export tests fail. Run the same suite, then restore and rerun. Never alter expected values to accommodate the defect. The shared tests deliberately exercise both implementations: if a shared rule is weakened, both must be detected. The purpose is to demonstrate test sensitivity, not to claim a complete mutation score.

## 13. Library selection, compatibility and troubleshooting

### 13.1 Select the smallest sufficient model

| Requirement | Appropriate starting choice | Trade-off |
|---|---|---|
| A temporary JSON-shaped record | Dictionary plus explicit boundary parser | Minimal declaration, weak discoverability of domain operations |
| A record with stable fields and value equality | Standard dataclass | No added dependency, explicit validation code |
| Repeated converter/validator configuration across an existing codebase | Modern attrs | Declarative reusable checks; dependency and version policy |
| Complex lifecycle, resource ownership, custom mutation operations | Ordinary class or composed domain service | More explicit code, often clearer control |
| External schema, nested parsing and useful structured errors | Separate schema/boundary mechanism (later modules) | Do not mistake either decorator for a full schema or transport framework |

A migration must preserve the public contract: constructor parameter names/kinds, accepted inputs, conversion, error behavior, validation on construction and update, field visibility, equality, ordering, hashing, replacement, subclass behavior and output projection. Check the existing callers before changing a decorator. A package already used transitively in your environment is still a direct dependency if your code imports it; declare it properly. Prefer dependency-free code where it is sufficient, but do not duplicate a tested library's capabilities merely to avoid a small dependency in a project that already has approved policies.

### 13.2 Version and environment matrix

| Capability | Minimum/version-specific notes |
|---|---|
| Standard dataclass, `field`, `InitVar`, `replace` | Python 3.7+ |
| Built-in generic annotations as evaluated expressions | Python 3.9+ |
| `kw_only`, `KW_ONLY`, `slots`, `match_args` | Python 3.10+ |
| `weakref_slot`, inherited-slot duplicate avoidance | Python 3.11+; mutable-default rejection heuristic also changed in 3.11 |
| Generated dataclass equality implementation change | Python 3.13 |
| Modern attrs `define`, `field` | Introduced in 20.1.0; modern `attrs` import namespace in 21.3.0 |
| attrs keyword-only inheritance/override behavior | Changed in 25.4.0; `force_kw_only` restores old policy |
| Comparison environment | attrs 26.1.0, declared Python >=3.9; lesson baseline Python 3.13 |

Do not equate a supported minimum Python version with all feature combinations being tested. Use a maintained Python patch and approved dependency versions. For a library upgrade run all existing normal and negative tests, inspect generated signatures and audit release notes. Keep exact version metadata with test evidence; no claim is made about other interpreters or operating systems without running them. This lesson does not require a static checker; intentional annotation violations in demonstrations teach runtime behavior, not type-correct production use. Complete typing and checker configuration are M11 topics.

### 13.3 Industry application map

| Domain | Application of this lesson | Boundary not solved here |
|---|---|---|
| Software/backend | Stable domain identifiers, inventory snapshots, explicit construction arguments | Persistence, concurrent transactions, authentication |
| Data engineering | Dataset manifest with unit metadata and independent conversion rules | Distributed schema evolution, pipeline execution |
| ML engineering | Immutable training/evaluation configuration with validated counts | Tensor validation, actual training and numerical correctness |
| MLOps/platform | Versioned job descriptors and explicit resource requests | Scheduling, quotas, deployment, access control |
| GenAI/agents | Model request specifications, strict token-budget and tool allowlist configuration | Actual enforcement, tool authorization, untrusted prompt handling |
| AI infrastructure | Comparable resource keys and small per-request records | Actual GPU allocation, cost telemetry, performance guarantees |
| DevOps/SRE | Local typed incident/configuration records and safe diagnostic projections | Monitoring, alert delivery, infrastructure provisioning |

Use synthetic values in learning. Never include credentials, private datasets or real request content in repr or test fixtures. Validation errors can include raw input, depending on the library and exception formatting; avoid logging raw exception payloads at external boundaries. Explicit export of allowed fields is not complete authorization. Metadata is neither encryption nor an enforcement mechanism.

### 13.4 Debugging guide

| Symptom | Inspect first | Repair / verify |
|---|---|---|
| Unexpected constructor argument | `inspect.signature`, `init`, keyword-only policy, attrs alias | Match documented interface; test actual call |
| Missing derived value | `init=False`, hook signature, custom initializer | Ensure derived field assigned or compute on demand |
| Type annotation accepted invalid value | Which validator actually ran? | Add explicit rule and negative test |
| `ge(0)` accepted float/bool | Type rule before range check | Choose exact or subclass policy deliberately |
| New assignment accepted or nested mutation leaked | Mutable model setter hooks; object references | Freeze validated nested values or use controlled update method |
| Unexpected comparison | Declaration order, field flags, concrete class | Write expected comparison tests; prefer explicit sort key |
| Dictionary lookup unstable | Mutable equality fields, unsafe hash | Use immutable key; do not force hash |
| Unexpected `AttributeError` | Slots, class hierarchy, weak-reference option | Check field list and exact class; avoid relying on `vars()` for all models |
| Base validation missing | Generated initializer vs base hook | Trace hook chain and test inherited constraints |
| Change after upgrade | Interpreter and attrs version; signature, hooks | Reproduce with pinned environment and run contract suite |

Systematic investigation: reproduce the smallest failure; write the expected behavior independently; inspect parameters/fields and state before and after; identify whether declaration, conversion, validation or assignment failed; fix the smallest cause; run regression and holdout tests. Do not silence an exception with a broad catch, disable validators, or downgrade the test to a representation assertion. Preserve the documented contract during refactoring.

## 14. Guided practical coding exercises

Shared requirements for G01–G03 and I01–I03: use Python 3.13 in the authorized local workspace; use attrs 26.1.0 only where required, standard-library `unittest`, no external data/services. Use explicit validation, bounded input and synthetic values. Produce a small module, test file, reference or execution diagram, expected/actual results, version/command log and brief design rationale. First predict, then hand-write. Include ordinary, boundary, invalid, failure and aliasing cases as relevant. Independent exercises have no full solutions. Static checking is deferred to M11; do not use casts or blanket ignores to hide defects. No resource handles are opened by the models; remove only your own temporary artifacts after preserving evidence.

### G01 — Improve an initialization interface (beginner)

**Objective/associated lesson:** §§4–5, configure `field`, metadata, keyword-only and `InitVar` without changing business meaning. **Prerequisite:** File 08 and D01–D03. Build frozen `ScaledCount` with keyword-only `units` (exact int 1–100), `scale` (InitVar exact int 1–10), derived `result` (`init=False`), `schema: ClassVar[str]`, and an optional synthetic `note` omitted from repr and comparison. Add metadata for units. Ensure both types and ranges are checked before derived assignment. Given units=3, scale=2, result is 6; different notes with identical inputs compare equal. Reject positional construction, bool, zero and unexpected `result` input. Show `fields()` excludes schema and scale. Replace with units=4, scale=2 → 8; explain why scale must be resupplied and the original stays unchanged. Draw input-to-hook-to-state arrows. Hint 1: use D03; hint 2: think whether result belongs in equality when scale is not stored. Acceptance: six or more independent tests plus exact field list and comparison checks, one detected mutation of validation, restored test success. Explain the derived-field cost and why note exclusion cannot guarantee secrecy. If hook fails, inspect the signature and whether generated initialization calls it.

### G02 — Compare a converter with explicit boundary parsing (intermediate)

**Objective:** §§8–10, understand declared validators/converters, assignment policy and version-specific generated APIs. **Prerequisite:** D06–D08. Implement mutable `BatchSize` using `@define`, `field(converter=..., validator=...)` and independent list factory for notes. Accept only exact int or 1–3 ASCII decimal digits, normalize to exact int, range 1–128; reject bool, float, signs, whitespace, excessive length. Rebinding `size='32'` stores 32; setting `'129'` fails and leaves prior value. Define a standard dataclass counterpart with strict canonical constructor and a separate parsing function for text. Compare admitted domain values, document the intentionally different assignment contract. Demonstrate two independent defaults and one supplied list alias; either copy supplied lists or explicitly document borrowing for this exercise. Hints: converter must accept already-canonical values; use a custom exact-type check, not only `instance_of(int)`. Acceptance: at least eight tests covering both parse pathways, assignment rejection, bool, bounds, aliasing and evolution; a trace showing converter before validator; no hidden conversion of `3.5`. Note that validation of outer list rebinding does not validate nested mutation. Analyze bounded text scan O(n) and list copying if chosen.

### G03 — Review and modify the dual inventory model (intermediate)

**Objective:** §§6–12, prove library parity under a contract change. **Prerequisite:** D09/D10, File 09. Add keyword-only immutable `location` string of 1–8 uppercase ASCII alphanumeric characters (required), include it in equality/hash/export and validate both implementations. Update callers and tests explicitly; do not introduce a default that masks missing information. Raw row `{'sku':'A','quantity':5,'location':'W1'}` exports location and has available 5; different location makes snapshots unequal; absent or lowercase location rejected. Existing source exclusion remains unchanged. Preserve aliasing and replacement behavior. Hint: write expected failing tests before modifying constructors, adapter and projections; inspect the generated field order. Acceptance: unchanged original behavioral assertions adapted only for the new required input, plus at least five new tests for location, including direct and parsed invalid values and replacement retention; both model suites pass and an intentionally omitted location validator fails. Produce a small diff and explain every modified interface. Use a short rationale on whether two implementations should be retained outside comparison exercises.

## 15. Independent coding exercises

### I01 — Comparable evaluation record (beginner)

Design a standard frozen dataclass `EvalResult` with keyword-only `run_id` (1–16 ASCII letters/digits/hyphen), `correct` and `total` (exact integers, total 1–1000, 0<=correct<=total), and optional diagnostic label (same allowed characters, defaults to `local`). Include run_id and counts in equality/hash; exclude label from equality/hash/repr; add metadata to count fields and a computed `accuracy()` returning correct/total. Do not enable natural ordering: implement a separate sort key for descending accuracy, tie-break by run_id. Input example R1 with correct=8,total=10 produces accuracy 0.8; same counts/different label are equal, same run with different counts is unequal. Require exact int and reject bool. Return a new validated result via replace, and test rejected replacement preserves old value. Decide a policy for raw records (either canonical constructor only, or explicit strict adapter; state it). Hints: first write the invariant, then configure field flags; keep computed accuracy out of stored fields. Acceptance: at least eight tests, including zero correct, full score, zero total, bool, differing labels and stable dictionary lookup; test deterministic ordering on ordinary finite values. Explain why floating ratio is not a persistent identifier and how large repeated sorts cost O(n log n) comparisons in typical worst-case comparison sorting. No actual model evaluation needed.

### I02 — Dataset feature specification parity (intermediate)

Implement equivalent immutable `FeatureSpec` models with standard dataclasses and attrs. Required keyword-only `name` (1–16 ASCII lowercase letters/digits/hyphen), `width` exact int 1–256, `tags` tuple of at most four unique strings using same name rule. `source` optional nonsemantic label (`local` default, same rule). Metadata declares width unit `elements`. A raw dictionary accepts a tag list, rejects unknown keys, validates all nested elements, converts to tuple. For attrs, independently implement a deliberate reusable validator chain with exact type and range; use a converter only if you document accepted canonical and raw representations and preserve equivalent behavior. For example name `tokens`, width 4, tags `[text]` (string `text` as the sole element) → canonical tuple `('text',)`. Changing caller list after construction has no effect; `evolve`/`replace` width 256 succeed, width 257 and bool fail. Explicit export must omit source and create a fresh list. Explain same-class equality vs equivalent cross-library output. Hints: share domain predicates, not library-specific class internals; test converters independently if used. Acceptance: at least ten shared tests with both implementations, field inspection, ownership, exact bounds, invalid nested tags, hash consistency, rejection without mutation, and at least one meaningful defect caught by unchanged tests. Record the dependency pin and a short design decision comparing maintenance cost. Do not process actual datasets.

### I03 — Local inference configuration family (challenge)

Design a small frozen configuration family using one library of your choice; justify it against the other. A base descriptor stores keyword-only `model_id` (1–24 ASCII lowercase letters/digits/hyphen), `input_budget` exact int 1–2048, `output_budget` exact int 1–1024, total<=2500. A subclass adds `batch_size` exact int 1–8 and required keyword-only `profile` (1–16 same character rule). An optional synthetic request label is excluded from comparison and repr. Compute total budget rather than store mutable derived state. Preserve base validation when extending the subclass; demonstrate effective signature and explain the exact inheritance semantics for your selected version. Create a named update method returning a same-class validated value. A boundary parser accepts exact dictionary with required fields, rejects unknown and malformed fields; a projection exports only canonical contract fields. No model loading or calls. Example model demo-1 with input=1500, output=500, batch=2, profile=local gives total 2000; update output to 1000 gives 2500; update to 1001 fails, preserving old state. Reject bool and invalid base rules even when subclass-specific fields are valid. Consider using composition instead of inheritance and defend the choice. Hints: decide which class owns each invariant, test the base through the derived constructor, compare slots behavior for simple classes only. Acceptance: at least twelve independently designed tests including inherited rules, positional rejection, both valid limits and forbidden aggregate, type preservation, equal hash for equal values, export and failure behavior; two meaningful defects caught, restored tests pass. Explain theoretical bounded costs and why a configuration is not actual quota enforcement. Do not introduce a workflow engine, credentials or GPU usage.

## 16. Knowledge assessment and AI-assisted coding verification

Answer these questions without AI or executing examples first, then confirm with small independent scripts.

1. Explain how `init=False`, `repr=False`, `compare=False` and `hash=False` affect different generated operations. Why are they not access controls?
2. What is metadata? Why does `metadata={'min': 0}` not validate an integer?
3. Compare class-wide keyword-only, per-field keyword-only and `KW_ONLY`. How does `__match_args__` relate to them?
4. Distinguish `ClassVar`, `InitVar`, a normal field and a derived field. What must replacement do with a nondefault `InitVar`?
5. Why is `order=True, eq=False` invalid for dataclasses? When is a sorting key preferable?
6. Explain the default hash matrix, the role of compare flags and the danger of unsafe hash on mutable state.
7. What happens to field order when a subclass introduces a required positional field after an inherited default? How is a hook chain preserved?
8. What does slots restrict in a simple class? Why can an inherited dict remain, and what does `weakref_slot` do?
9. How does modern attrs differ from standard dataclasses in slot defaults, assignment hooks and default factory syntax?
10. Why do `ge(0)` and `instance_of(int)` together still admit bool? Design an exact integer policy.
11. Trace the attrs initialization lifecycle. Explain why a converter runs before validation and why nested mutation bypasses assignment hooks.
12. Compare `replace` and `evolve`, including aliasing and cross-field validation. Which dependency choice would you defend for D09 and why?

**Independent tracing challenge:** define a frozen keyword-only dataclass with `units`, `scale: InitVar[int]`, `total` derived in post-init and `label` excluded from comparison; define an equivalent attrs model that stores canonical units and scale, validates both, computes total via a method and ignores label for equality. Construct two of each with equal values/different labels. Predict their stored field lists, representations, equality, dictionary key behavior and effect of a replacement changing units without supplying scale. Now compare two configurations with units=4 and scale=2 vs units=4 and scale=3, and explain what happens if scale is not stored but total is included in equality. Draw reference graphs for a mutable draft with factory list and a frozen value storing a tuple. Predict what changes if the list contains mutable nested elements. Verify with independently written scripts. Do not supply a complete implementation to AI before attempting it.

**AI-assisted review protocol:** create requirements, accepted/rejected cases and holdout tests first. Ask an assistant to critique a narrow diff, not generate a full replacement. Inspect every proposed dependency, field flag and conversion. Watch for claims that attrs automatically validates annotations, `slots` is a security mechanism, `repr=False` hides secrets, `unsafe_hash=True` ensures stability, `InitVar` is stored, or `evolve` deep-copies state. Check package name/version against approved sources before installing. Reject changes that disable validators, suppress diagnostics without justification, delete tests or mock validation to pass. Keep at least one holdout case private until after review; run unchanged baseline and holdout tests. Introduce a meaningful contract defect deliberately, verify failure, restore and rerun. Explain every accepted change without AI. Record actual results and do not report a guessed output as an executed one.

## 17. Mastery gate and downstream learning

These lesson-local criteria are evidence requirements, not a substitute for the module completion gate. The author executing supplied examples does not establish your mastery.

| Gate | Evidence required |
|---|---|
| L10.10-01 | Explain field-level projections; implement and verify metadata, initialization and repr exclusions. |
| L10.10-02 | Inspect keyword-only signatures, demonstrate rejected positional calls and trace ClassVar/InitVar/derived field replacement. |
| L10.10-03 | Show ordering, equality/hash consistency and a counterexample to unsafe hash; justify an explicit key. |
| L10.10-04 | Reproduce inherited default ordering failure and repair; preserve base hook, demonstrate simple slots and weakref behavior. |
| L10.10-05 | Pin and identify attrs version; independently implement factory, exact validator, separate converter and assignment checks. |
| L10.10-06 | Explain attrs hooks, nested mutation, frozen replacement and keyword-only inheritance behavior at the pinned version. |
| L10.10-07 | Implement D09 both ways; D10 suite passes, both injected defects fail unchanged tests, restored tests pass. |
| L10.10-08 | Complete I01–I03 independently with tests, diagrams, cost reasoning and a documented library choice. |
| L10.10-09 | Answer assessment and tracing challenge without AI; explain limits of validation, serialization, dependency and security policies. |

Record date, interpreter, operating system, dependency version, commands, test inputs, predictions, outputs, failure logs and restored results, contract assumptions, design choice, holdout evidence and remaining gaps. If an applicable critical invariant, ownership or testing check fails, stop progression, remediate the smallest failed topic and rerun the complete applicable suite. Mark unexecuted checks as pending; do not invent evidence. Use approved shared templates where available.

**Next lesson:** [11 — Enums and State Machines](11-enums-and-state-machines.md) introduces named legal states and validated transitions. [12 — Class Design Review and Refactoring](../SC04-Class-Design-Review-and-Refactoring/12-class-design-review-and-refactoring-checklist.md) integrates design trade-offs. The [inventory domain-model project](../Projects/01-inventory-domain-model.md) uses a stable value identifier and mutable stock aggregate, with a comparative attrs extension optional. The current snapshot example supplies model contracts, not a complete project implementation. Later Module 11 deepens typing; Module 13 owns detailed data-model and slots internals. Proceed after your own mastery evidence is complete.
