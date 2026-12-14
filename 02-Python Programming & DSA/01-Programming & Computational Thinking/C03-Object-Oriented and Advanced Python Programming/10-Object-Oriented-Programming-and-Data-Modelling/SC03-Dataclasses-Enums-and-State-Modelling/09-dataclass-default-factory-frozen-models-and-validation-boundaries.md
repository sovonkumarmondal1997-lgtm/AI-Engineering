# 09 — Dataclass Default Factory, Frozen Models and Validation Boundaries

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `10-Object-Oriented-Programming-and-Data-Modelling/`  
**Subcategory:** `SC03-Dataclasses-Enums-and-State-Modelling/`  
**Position:** C03 09/69 · Module 10 09/18 · SC03 02/04  
**Python baseline:** 3.13 · Standard library only · Suggested study time: 2.5–4 hours including practice (adjust after the diagnostic).

## 1. Purpose and learning outcomes

In the previous lesson, you learned to turn a class containing mostly data into a dataclass. Python generated much of the repetitive initialization, representation and equality code. But an inconvenient fact remained: a record could contain a negative quantity, and a caller could change it after successful construction. A generated initializer is not a business-rule engine.

Consider a machine-learning inference configuration. Two jobs should normally have separate mutable lists of enabled features. A job's approved token limit should not change accidentally after admission. A malformed configuration must not become an apparently valid model just because it has an annotation. These problems involve three distinct engineering questions:

| Question | Mechanism studied here |
|---|---|
| Who owns a mutable object used as a default? | `field(default_factory=...)`, explicit ownership policy |
| Which parts of a model may change? | `frozen=True`, immutable nested representations, controlled replacement |
| What makes a state valid? | Explicit validation, `__post_init__()`, contracts at entry and update boundaries |

A factory is a creation policy, not a validation policy. Freezing is an assignment policy, not a recursive conversion or security policy. Validation is a correctness policy, not a guarantee that subsequent unrestricted mutation is impossible. You often need all three decisions.

By the end of this lesson you should be able to:

- Reproduce shared mutable defaults in ordinary classes, explain why modern dataclasses reject many of them, and construct independent defaults using a zero-argument factory.
- Explain when factories execute, what happens when a value is supplied, and why a factory can still return a shared object.
- Design mutable drafts and frozen value models, trace their references, and distinguish a frozen outer object from a recursively immutable object graph.
- Implement initialization-time validation and derived fields using `__post_init__()`; explain its relationship to generated and manually written initializers.
- Distinguish structural input checks, semantic validation, normalization, ownership conversion and invariant-preserving updates.
- Explain generated equality and hash behavior for mutable and frozen dataclasses; select a stable value key rather than forcing hashability onto mutable data.
- Implement and test a small inventory snapshot with valid quantities, nested immutable tags and nonmutating failed updates.
- Independently debug, test and defend these design choices for data, software and AI components.

This is an object-modelling lesson, not a complete serialization, static typing, database, concurrency or workflow-orchestration lesson. Advanced `field` options, `InitVar`, `attrs`, inheritance configuration and slots receive dedicated treatment in File 10. Explicit legal workflow states follow in File 11. Full equality, hashing, descriptors and object lifecycle belong to Module 13.

## 2. Prerequisites and admission diagnostic

Review [08 — Dataclasses and Data Models](08-dataclasses-and-data-models.md), [03 — Class and Instance Attributes](../SC01-Classes-Objects-Attributes-and-Methods/03-class-and-instance-attributes.md), [02 — Self and Initialization](../SC01-Classes-Objects-Attributes-and-Methods/02-self-instance-methods-and-init-from-first-principles.md) and [05 — Encapsulation, Abstraction and Composition](../SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/05-encapsulation-abstraction-and-composition.md). From C01 M02/M04 recall references, mutability, `is`, `==`, function defaults and argument binding; from C02 M06 recall exceptions and explicit boundary checks. Basic M09 unit testing is assumed. No checker or third-party package is required.

Before continuing, independently answer and demonstrate these five admission checks.

| Diagnostic | Evidence of readiness | If you struggle |
|---|---|---|
| Two names point to one list. Mutate through one. | Draw the two arrows; explain why both names see the change. | Revisit references, aliasing and mutable class attributes. |
| Define `@dataclass class Item` with a required string and default integer. | Create two equal-valued instances; distinguish equality from identity. | Revisit File 08 and generated methods. |
| Validate a quantity. | Reject negative values and booleans using explicit checks. | Review M06 and integer/bool semantics. |
| Write a function that accepts a list and returns a tuple. | Explain which container changed identity and what happens to nested objects. | Review list, tuple and shallow copying. |
| Write a test expecting an exception. | Make a correct validation test pass; deliberately weaken validation and observe a failure. | Review basic `unittest` and independent expected results. |

Do not count reading the answer as completing a diagnostic. Remediate a failed item with a small program before moving on.

## 3. How to study and run the examples

Use a disposable local directory, with a supported Python 3.13 patch release and normal execution (not `-O`). Check `python --version`; use the interpreter command configured in M08 (`python`, `python3` or Windows `py -3.13`, as appropriate). If using a virtual environment, activate it with the OS-specific procedure from M08. No package installation, admin access, external service, credentials, GPU or paid API is needed. The [Python 3.13 dataclasses documentation](https://docs.python.org/3.13/library/dataclasses.html) is the functional API reference. `dataclasses` arrived in Python 3.7; the built-in generic annotations used here require 3.9+ in ordinary evaluated syntax, and mutable-default rejection changed in 3.11. Use the baseline rather than assuming older versions behave identically.

Save each D01–D09 Python block separately as a temporary script (for example `demo09.py`) and run `python demo09.py`. Do not concatenate demonstrations: they deliberately redefine classes. D10 is self-contained; save as `test_models09.py` and run `python -m unittest -v test_models09` in that directory. Its direct script invocation is also supported. Before execution predict the output, then compare it to the expected text. The review report contains author execution evidence; your own results must be recorded separately. Expected-output blocks are not commands. Controlled failures are caught so you can inspect the exception type. A traceback from an unexpected failure is a reason to investigate, not to hide errors.

Each activity uses small synthetic local values. Keep manual test inputs at most 100 small records, avoid deliberate memory exhaustion, and stop a script if it unexpectedly runs longer than ten seconds. Do not point any script at real inventory, model inputs, personal data or network resources. Close your editor and remove only the temporary files you created when finished, or retain them in your authorized practice area as evidence. No actual business or deployment state is modified.

Study sequence: predict → hand-write → execute → trace references → introduce a defect → test → repair → explain without AI → record evidence. Assertions in examples are checks of expected results, not validation of untrusted data; Python can remove assertions in optimized mode.

## 4. Mutable defaults from first principles

### 4.1 A default is not automatically a new object

A default is a value (or a policy for obtaining a value) used when a caller omits an argument. A **mutable object** can change its contents without changing its identity. A **reference** connects a name, attribute or container slot to an object. An **alias** is another reference to the same object. Object assignment creates bindings, not copies.

You already saw this in class attributes: a list defined on the class is shared until an instance receives its own binding. The same issue appears with a mutable function default. Python evaluates the default expression when the function definition is executed, not at every later function call. When the same default list is assigned to each instance, the instances are distinct but their attribute values refer to one list.

In an inventory system, this could cause one product to inherit another product's tags. In an inference worker, one job might append a feature flag which then appears in an unrelated job. These are state ownership defects, even when both instances have different identities and valid types. A static type checker may see two correctly typed `list[str]` attributes and still miss the alias.

```text
Unsafe ordinary-class initializer with tags=[]

    item_a ──> Instance A ── tags ──┐
                                    ├──> List L ["fragile"]
    item_b ──> Instance B ── tags ──┘

A and B are different instances. The list is one object.

After creating independent defaults:

    item_a ──> Instance A ── tags ──> List L1 ["fragile"]
    item_b ──> Instance B ── tags ──> List L2 []
```

### 4.2 D01 — Reproduce the bug and observe dataclass protection

```python
from dataclasses import dataclass


class BadBag:
    def __init__(self, tags=[]):  # Intentional defect for this demonstration
        self.tags = tags


a = BadBag()
b = BadBag()
a.tags.append('fragile')
print(a is b, a.tags is b.tags)
print(b.tags)

try:
    @dataclass
    class InvalidBag:
        tags: list[str] = []  # Intentionally invalid field declaration
except ValueError as exc:
    print(type(exc).__name__)
```

Expected output:

```text
False True
['fragile']
ValueError
```

Trace: the first function definition creates a list once; both calls omit `tags`, so the same reference is assigned. The append mutates the list, not the instance binding. The attempted dataclass declaration fails during decoration, before an `InvalidBag` instance is constructed. This is distinct from a `ValueError` raised during instance validation.

Modern dataclasses use unhashability as an approximation for detecting problematic defaults. Python 3.7–3.10 rejected common list, dict and set defaults; from 3.11 the check is broader. It is not a general proof of immutability. A mutable custom object that retains identity hashing can pass the check, and a factory returning a shared object bypasses this particular default-value check entirely. Do not design against the approximation; design for ownership. If you want intentional shared class configuration, declare and document class-level state (File 03), not an accidental per-instance field.

## 5. `field()` and default factories

### 5.1 Syntax and behavior

`dataclasses.field()` returns a field configuration used by the decorator. It does not directly create a new list for every object. The generated initializer uses the configuration to decide how to obtain the value later. Compare:

| Declaration | Meaning |
|---|---|
| `name: str` | Required initializer argument |
| `count: int = 0` | Ordinary default value |
| `count: int = field(default=0)` | Equivalent default with explicit field configuration |
| `tags: list[str] = field(default_factory=list)` | Call `list()` when an omitted value needs a default |
| `tags: list[str] = field(default_factory=lambda: ['new'])` | Call a small zero-argument function which returns a new list |
| `field(default_factory=list())` | Incorrect: calls `list` at definition time; the resulting list is not callable |

A **factory** is a callable that produces a value. `list`, `dict` and `set` can each be called with zero arguments to create empty containers. You can also use a named function, usually clearer than a complex lambda. Do not specify both `default` and `default_factory` on the same field. The library uses an internal missing-value sentinel to distinguish omitted configuration from a legitimate value such as `None`; you do not need to manipulate it.

A normal generated initializer invokes the factory when no argument is supplied. If the caller supplies a list, the initializer generally stores that reference instead. Supplying `None` is not omission; it is a supplied value, and the annotation alone will not reject it. A factory on an `init=False` field is called by the generated initializer even though there is no caller parameter for that field. We'll demonstrate this narrowly; advanced field configuration belongs to File 10.

### 5.2 D02 — Original roadmap example: separate defaults and validated frozen quantity

```python
from dataclasses import dataclass, field


@dataclass
class Bag:
    tags: list[str] = field(default_factory=list)


@dataclass(frozen=True)
class Quantity:
    value: int

    def __post_init__(self):
        if type(self.value) is not int or self.value < 0:
            raise ValueError('invalid quantity')


a, b = Bag(), Bag()
a.tags.append('x')
assert b.tags == [] and Quantity(0).value == 0
print(a.tags, b.tags, a.tags is b.tags)
print(Quantity(0))
for invalid in (-1, True):
    try:
        Quantity(invalid)
    except ValueError:
        print('rejected', repr(invalid))
```

Expected output:

```text
['x'] [] False
Quantity(value=0)
rejected -1
rejected True
```

The first class is intentionally mutable: separate defaults are useful for each bag's tags. The second is a value model, representing a nonnegative count, and has explicit validation. The `Quantity` example preserves the roadmap's unified `ValueError` policy for invalid quantities; later examples distinguish invalid types from invalid values. Neither annotation nor `frozen=True` performs the check. `bool` is a subclass of `int`; `type(value) is int` is a deliberate domain restriction to built-in integers, rejecting `True` and `False`. The `assert` checks the expected behavior of the example, while the `if`/`raise` implements validation.

### 5.3 Internal execution model

For a plain dataclass with a factory, you can imagine a generated initializer with a private sentinel default, approximately:

```text
function initialize(self, tags=OMITTED):
    if tags is OMITTED:
        self.tags = list()
    else:
        self.tags = tags
    if the generated initializer includes a post-init call:
        self.__post_init__()
```

This is conceptual pseudocode, not the actual private implementation or a program to execute. At class definition time, the decorator inspects fields and prepares initialization behavior. At construction time, argument binding determines whether the factory is needed; each default-producing call returns a value that becomes the instance attribute. The `field()` expression is not re-evaluated for every instance. If a factory raises, initialization fails; Python does not promise to undo arbitrary side effects already made by the factory or initializer.

For simple factory calls, an empty list takes constant work and constant container storage relative to its contents. A factory that generates a list of `n` elements takes at least O(n) work/storage if all are materialized. Factory work is part of construction; it is not necessarily cheap. Prefer small, deterministic, side-effect-free factories, particularly for configurations. Avoid network calls, opening files and allocating models in a default factory; separate resource acquisition from data modelling.

## 6. Factory timing, caller-owned values and intentional sharing

### D03 — Count factory calls and expose supplied aliases

```python
from dataclasses import dataclass, field


calls = []


def make_tags():
    calls.append('called')  # Teaching trace only
    return ['new']


@dataclass
class Draft:
    tags: list[str] = field(default_factory=make_tags)


print(len(calls))
a = Draft()
b = Draft()
provided = ['manual']
c = Draft(provided)
d = Draft(provided)
print(len(calls))
a.tags.append('extra')
print(a.tags, b.tags)
provided.append('external')
print(c.tags, d.tags, c.tags is d.tags)
print(Draft(None).tags is None)  # Intentional runtime contract violation
print(len(calls))
```

Expected output:

```text
0
2
['new', 'extra'] ['new']
['manual', 'external'] ['manual', 'external'] True
True
2
```

The trace list is only for demonstration; it is not a recommended side effect in a configuration factory. Note that the supplied values `c`, `d` and `None` caused no factory calls. The distinction is fundamental: defaults decide what happens when no value arrives; ownership determines what happens when a value does arrive. `Draft(None)` demonstrates a possible runtime violation of a type annotation, not a valid application model.

If a mutable object must be owned by the new model, choose an explicit policy: create a fresh copy at entry, transfer ownership by documented convention, or intentionally share a collaborator. A shallow `list(existing)` copies the container but not its nested members. If input consists exclusively of exact strings, a shallow copy suffices for a separate list; if it contains lists/dicts, deeper policy is required. The proper strategy depends on the object graph and how it will be used. Copying is not validation.

### D04 — A factory is not proof of freshness

```python
from dataclasses import dataclass, field


shared = []


@dataclass
class StillShared:
    tags: list[str] = field(default_factory=lambda: shared)


@dataclass
class Fresh:
    tags: list[str] = field(default_factory=list)
    history: list[str] = field(init=False, default_factory=list)


x, y = StillShared(), StillShared()
x.tags.append('leaked')
print(y.tags, x.tags is y.tags)
a, b = Fresh(), Fresh()
a.history.append('created')
print(a.tags is b.tags, a.history is b.history, b.history)
try:
    Fresh(history=[])
except TypeError as exc:
    print(type(exc).__name__)
try:
    field(default=[], default_factory=list)
except ValueError as exc:
    print(type(exc).__name__)
try:
    @dataclass
    class WrongFactory:
        tags: list[str] = field(default_factory=list())

    WrongFactory()
except TypeError as exc:
    print(type(exc).__name__)
```

Expected output:

```text
['leaked'] True
False False []
TypeError
ValueError
TypeError
```

The first factory executes but returns the same list. The correct version creates new objects, including an internal `history` field that callers cannot supply as an initializer keyword. That does not make `history` private or unmodifiable after construction. `init=False` only affects the generated initialization interface. The final error occurs because the provided factory value is a list, not a callable. In these examples that failure is triggered by an omitted default during construction.

### Design choice: defaults versus required fields

Do not supply an arbitrary default simply because a factory makes it easy. If an ML model identifier must be chosen explicitly, require it. If empty tags are a valid absence of metadata, a default is appropriate. Defaults are policy: they affect all callers who omit a field. A factory that uses the current time, random values or external configuration can be legitimate, but introduces variability. Document the behavior and test against controlled inputs rather than hiding nondeterminism inside a model.

## 7. Frozen dataclasses and immutability

### 7.1 What freezing protects

A frozen dataclass uses `@dataclass(frozen=True)`. For the directly constructed frozen model, normal attribute assignment and deletion are blocked by generated special methods; an attempted change raises `dataclasses.FrozenInstanceError`, a subclass of `AttributeError`. The initializer still needs to write fields during construction, so frozen initialization uses a lower-level assignment mechanism. That is why a frozen model can be created at all.

An **immutable value model** represents a value intended not to change after construction. New values replace old ones rather than editing the old object's fields. This is useful for SKU identifiers, configuration snapshots, feature specifications, version keys and audit observations. It is less useful for a long-lived aggregate that intentionally changes through controlled methods.

The decorator emulates immutability of normal attribute bindings. It does not guarantee complete protection against mutation by arbitrary Python code, prevent access to internal references, encrypt fields, make the model safe to share across all concurrent contexts, or enforce its annotations. There is a small additional initialization mechanism compared with ordinary assignment; actual timing and memory layout depend on runtime and workload. Do not adopt freezing as a performance optimization without measurement.

### D05 — Normal assignment, deletion, and a deliberately bypassed guard

```python
from dataclasses import dataclass, FrozenInstanceError


@dataclass(frozen=True)
class Limit:
    value: int


limit = Limit(5)
print(limit)
try:
    limit.value = 8  # Intentional rejected assignment
except FrozenInstanceError as exc:
    print(type(exc).__name__)
try:
    del limit.value  # Intentional rejected deletion
except FrozenInstanceError as exc:
    print(isinstance(exc, AttributeError))
print(Limit('wrong').value)  # Intentional invalid type; no validator
# Demonstration only: do not use this to change an admitted model.
object.__setattr__(limit, 'value', 8)
print(limit.value)
```

Expected output:

```text
Limit(value=5)
FrozenInstanceError
True
wrong
8
```

The last operation deliberately violates the model's normal assignment policy on a disposable local instance. It demonstrates why freezing is not a security boundary. Never use it to mutate an admitted domain value, especially one used as a dictionary key. The legitimate, limited use of `object.__setattr__()` inside a frozen model's initialization hook is discussed next. A Python process running arbitrary untrusted code cannot be made safe just by using frozen models.

### 7.2 Shallow versus deep immutability

A frozen outer object holds references. Freezing that object does not change the mutability of the objects it references. A tuple prevents rebinding its element slots, but a tuple can contain a list. A list inside a frozen dataclass remains a list. A tuple of exact strings has immutable elements, so it is a suitable representation for immutable textual tags. A tuple of arbitrary objects is not sufficient by itself.

```text
Frozen wrapper with mutable contents:

    frozen A ── tags ──> list L ["initial"] <── caller's list name
                     binding protected; contents mutable

Frozen value with immutable contents:

    frozen B ── tags ──> tuple T ──> string "initial"
    caller's list ────> list L     ──> same string (safe to share)

A caller can append to L without altering tuple T.
```

A **deeply immutable representation** in this lesson means that all relevant reachable state is composed of immutable values under ordinary use, not that Python prevents all possible privileged manipulation. To obtain one, validate every relevant element and deliberately select immutable containers and immutable leaf types. For nested records, inspect their invariants and fields. For mappings, a read-only view may still reflect changes to a backing dictionary; it is not automatically an immutable snapshot. Avoid arbitrary recursive conversion of unknown graphs: cycles, custom objects and resource handles require separate policy.

### D06 — Compare a frozen list, tuple of strings and tuple of lists

```python
from dataclasses import dataclass, field


@dataclass(frozen=True)
class ShallowBag:
    tags: list[str] = field(default_factory=list)


@dataclass(frozen=True)
class TextTags:
    tags: tuple[str, ...] = ()


source = ['red']
a = ShallowBag(source)
b = TextTags(tuple(source))
source.append('blue')
a.tags.append('green')
print(a.tags)
print(b.tags)
inner = ['nested']
outer = (inner,)
inner.append('changed')
print(outer)
x, y = ShallowBag(), ShallowBag()
x.tags.append('local')
print(y.tags, x.tags is y.tags)
```

Expected output:

```text
['red', 'blue', 'green']
('red',)
(['nested', 'changed'],)
[] False
```

`tuple[str, ...]` expresses a variable-length tuple of strings to readers and static tools; it does not enforce the element types. The second object's source list is not its stored container. Converting a list to a tuple creates a tuple containing references to the original elements; it is safe here because the demonstrated elements are strings. If they were nested lists, the outer tuple would not solve aliasing of those lists. Validate the elements before treating the converted result as a value. Also notice that a frozen dataclass can benefit from a default factory for separate mutable internals, yet still not be a good immutable value key.

Do not confuse `copy.deepcopy()` with deep immutability. A deep copy attempts to produce a separately owned graph while preserving relationships within that copy, subject to type-specific behavior. Its result may still be fully mutable. It may be expensive, copy more than needed, or invoke custom hooks. For a known simple schema, explicit bounded conversion to appropriate value types is often clearer. Full copying and lifecycle hooks are covered in Module 13.

## 8. `__post_init__()` and model initialization requirements

### 8.1 The generated initialization lifecycle

A **precondition** is a requirement for entering an operation. A **postcondition** is a condition that should hold after successful completion. A **class invariant** is a property the design promises to maintain at observable stable points in the object's life. For a quantity, the invariant might be `type(value) is int and value >= 0`. A richer invariant might require `0 <= reserved <= total`.

The dataclass decorator can generate `__init__()`, assigning values from required arguments, provided arguments and defaults. If a post-init method is defined and the initializer is generated to call it, `self.__post_init__()` then runs. It is a normal method, not a separate interpreter lifecycle stage. It is useful for checks involving several fields, normalization (if your contract permits it), and computing fields that depend on other fields. `InitVar` parameters can also be forwarded to it; their detailed design is reserved for File 10.

```text
Call Model(...)
    │
    ├─ Bind arguments (missing required argument → TypeError)
    ├─ Obtain defaults / run required factories (may raise)
    ├─ Assign fields in the generated initializer
    ├─ Invoke defined __post_init__()
    │       ├─ validate types and individual values
    │       ├─ validate relationships between fields
    │       ├─ compute any derived values, if necessary
    │       └─ invalid → raise; no successful result
    └─ Return the successfully initialized model
```

The temporary instance exists before its validation finishes. Avoid publishing `self`, registering it in shared structures, or starting external operations before validation. If initialization raises, caller assignment does not complete; it does not undo side effects or guarantee no other reference to the incomplete object exists. Keep construction local and inexpensive.

`__post_init__()` is automatically invoked by the generated initializer, not by every possible route to constructing or copying an object. A manually written `__init__()` must call it explicitly if that is the intended design. Inherited dataclass fields and manually initialized base classes have separate rules; generated initialization does not automatically invoke an arbitrary base initializer. Do not assume overriding the hook automatically calls a base hook. File 07 introduced explicit delegation; File 10 treats dataclass inheritance. Do not add or monkey-patch an initialization hook after class decoration and expect the already generated initializer to change its call structure.

### D07 — Validate, derive a frozen field, and compare a custom initializer

```python
from dataclasses import dataclass, field


@dataclass(frozen=True)
class BatchPlan:
    batch_size: int
    batches: int
    capacity: int = field(init=False)

    def __post_init__(self):
        if type(self.batch_size) is not int or type(self.batches) is not int:
            raise TypeError('batch values must be integers')
        if not 1 <= self.batch_size <= 128 or not 1 <= self.batches <= 100:
            raise ValueError('batch values out of range')
        object.__setattr__(self, 'capacity', self.batch_size * self.batches)


@dataclass
class Manual:
    count: int

    def __init__(self, count):
        self.count = count  # Deliberately omits hook call

    def __post_init__(self):
        if self.count < 0:
            raise ValueError('negative count')


print(BatchPlan(4, 3))
for values in ((True, 3), (0, 3), (4, 101)):
    try:
        BatchPlan(*values)
    except (TypeError, ValueError) as exc:
        print(type(exc).__name__)
print(Manual(-1).count)  # Demonstrate the missing validation call
```

Expected output:

```text
BatchPlan(batch_size=4, batches=3, capacity=12)
TypeError
ValueError
ValueError
-1
```

`capacity` is derived from validated fields, not provided by callers. In an ordinary mutable dataclass, assigning `self.capacity` inside the hook is sufficient. For a frozen class, the normal assignment path would reject this even during the hook, so the narrowly scoped `object.__setattr__()` initializes the derived field. Do this only while constructing the model and only after validation, never as a public update strategy. Consider a simple computed method or property instead if storing the derived value is unnecessary; properties receive full treatment in Module 13.

`BatchPlan(4, 3)` satisfies `capacity = 4 × 3 = 12`. The maximum permitted capacity is `128 × 100 = 12,800`; the multiplication does not allocate that many objects. The numbers are teaching policies, not model-server recommendations. Checks are explicit, and negative or Boolean inputs fail before the derived field is assigned. By contrast `Manual(-1)` shows that a hook is not magic. Repair by using the generated initializer or calling the hook from the custom initializer; do not duplicate validation unnecessarily.

## 9. Validation boundaries and preserving domain invariants

### 9.1 Separate the external representation from the domain model

A boundary is where a value passes from one context or trust level to another. Incoming JSON-shaped data, a CLI argument, an experiment manifest, a configuration file and a model/provider response are examples. Even when an API provides type hints, external values require actual checks. Separate the stages of an input pipeline:

| Stage | Example responsibility |
|---|---|
| Transport/parser boundary | Enforce byte and nesting limits before decoding; reject malformed representation and define duplicate-key policy. |
| Shape boundary | Require appropriate container, required fields and recognized names. |
| Type boundary | Check exact strings and integer quantities, not `bool` for counts. |
| Normalization/ownership | Normalize a SKU if the contract permits; convert a bounded list of strings to a tuple. |
| Model construction | Verify all canonical values and cross-field invariants, including when someone calls the constructor directly. |
| Public operations | Validate proposed change and preserve invariants or reject without changing the original value. |
| Outbound boundary | Produce only the documented representation; revalidate if the trust or mutation policy requires it. |

For this lesson we accept an already parsed, bounded, local dictionary, not bytes or arbitrary Python objects from an external system. A production parser must separately limit input before allocating large objects. No model check can undo memory already consumed by an incoming payload. Reject unexpected fields rather than silently hiding mistakes. Do not load untrusted pickle data; do not use `eval` or dynamic object reconstruction to turn text into models.

### 9.2 Decide where rules belong

A normalized identifier has one canonical internal representation. Either reject noncanonical data at the model boundary, or explicitly normalize there if all callers expect that behavior. Prefer one source of truth for semantic checks. The adapter may convert transport shapes, but must not be the only place that enforces essential model validity. Direct constructors, alternative constructors and replacement operations should agree on the invariant.

In a mutable model, checking only initialization leaves later mutation paths unchecked. Example: `Quantity(5)` with a mutable field could become `value=-2` via assignment. A validated `receive()` method cannot protect against a caller replacing a public list that it relies on. Use a regular class with a small mutation interface, and document or prevent relevant aliasing through ordinary API design. If a model is best represented as a value, frozen fields plus immutable nested values and reconstruction through validated initialization are simpler.

For an inventory snapshot, write the invariant as:

```text
I(snapshot) ≡ 0 ≤ reserved ≤ total ≤ MAX_UNITS
              AND sku is a valid canonical identifier
              AND tags is a bounded tuple of unique valid strings
```

A reserve operation of `amount` is permitted only when the amount is a positive integer and `amount <= total - reserved`. Its postcondition is `new.reserved = old.reserved + amount`, with unchanged total, SKU and tags. The old snapshot is not modified. An exception must leave the original unchanged. This follows because the operation creates a new model only after checking the amount and the new model runs its own validation. It is not a database transaction or concurrency protocol: two callers can independently derive competing snapshots from the same old value. The eventual storage layer must decide which state change is committed.

### 9.3 Error semantics

Choose and document a consistent policy. In the integrated example, `TypeError` indicates an unexpected type; `ValueError` indicates an unacceptable value or record shape (including missing/unknown fields). The original roadmap `Quantity` uses a single `ValueError` for invalid quantities; either can be defensible if explicit and consistent within an API. Do not catch broad exceptions and return a fabricated valid value. Catch specific expected boundary failures where the application can act (e.g. reject a bad record). Avoid including raw external values in exception text or logs when they might be sensitive. Validation is not authentication, authorization or sanitization for every downstream context.

## 10. Equality, hashing and safe replacement

### 10.1 Equality and stable keys

By default, dataclasses generate equality based on participating fields when the concrete classes match. Equality compares the represented values, not the identity of the model. Hashing supplies a value used by hash-based collections to locate candidates for equality checks. The required contract for hashable objects is: if `a == b`, then `hash(a) == hash(b)`. The reverse is not required because different objects can share a hash. A key's hash and equality behavior must remain suitable for lookup while the key is in a dictionary or set.

For ordinary dataclasses without explicit hash overrides, the common generated defaults are:

| `eq` | `frozen` | Default hashing behavior |
|---|---|---|
| True | False | Sets `__hash__ = None`; instances are unhashable |
| True | True | Generates a field-based hash; calling it still requires hashable participating fields |
| False | Either | Leaves existing/inherited hashing behavior alone; does not guarantee hashability or identity semantics |

A frozen dataclass containing a list in its hash-participating fields can still raise `TypeError` when `hash()` is called. Conversely, a hashable object can be mutable (for example, a normal identity-based object). Therefore hashability is not proof of deep immutability. Do not set `unsafe_hash=True` merely to suppress an error; an unstable field hash can make a dictionary key difficult to retrieve. Advanced field-level equality/hash configuration belongs in File 10 and full data-model contracts in Module 13. A stable normalized SKU or purpose-built immutable value is often a better key than a complete mutable aggregate.

### D08 — Hash contracts and `replace()` through initialization

```python
from dataclasses import dataclass, field, replace


@dataclass
class MutableCount:
    value: int


@dataclass(frozen=True)
class FrozenList:
    tags: list[str] = field(default_factory=list)


@dataclass(frozen=True)
class Count:
    value: int

    def __post_init__(self):
        if type(self.value) is not int or self.value < 0:
            raise ValueError('invalid count')


for item in (MutableCount(1), FrozenList()):
    try:
        hash(item)
    except TypeError:
        print('unhashable', type(item).__name__)
a, b = Count(2), Count(2)
print(a is b, a == b, hash(a) == hash(b))
print({a: 'stored'}[b])
c = replace(a, value=3)
print(a.value, c.value, a is c)
try:
    replace(a, value=-1)
except ValueError:
    print('invalid replacement', a.value)
```

Expected output:

```text
unhashable MutableCount
unhashable FrozenList
False True True
stored
2 3 False
invalid replacement 2
```

`dataclasses.replace(obj, **changes)` creates a new instance of the same type by calling its initializer with the resulting arguments. If the initializer is generated and includes a post-init call, the new object is checked again. It does not generally deep-copy unchanged fields. If a mutable list is passed through, the old and new records may share it. Fields with `init=False` cannot be supplied as changes and are not copied from the old object; they must be initialized appropriately in the new object. The exact exception category for supplying such a change has differed between documented and observed 3.13 behavior; test the rejection on your installed patch release (the local CPython 3.13.5 probe raised `TypeError`). A manually written initializer may have different behavior, as D07 demonstrated. Full replacement and advanced fields are treated in File 10.

In this example, `Count` contains a single exact integer. Dictionary lookup using another equal value works. We test the relationship between hashes, not a particular numeric hash, because numeric hash values of some types can depend on process, implementation or other details. Do not use Python's built-in `hash()` as a persistent identifier, integrity signature or cryptographic digest.

## 11. D09 — Build a validated immutable inventory snapshot

### 11.1 Requirements and design

We now combine the previous mechanisms. The inventory project later includes mutable stock aggregates, reservation release, repositories and legal transitions. This lesson deliberately models only a small immutable snapshot and one pure operation. It is not the entire project. The data is synthetic.

| Field or operation | Contract |
|---|---|
| `sku` | Exact string, canonical ASCII uppercase letters/digits/hyphens, length 1–32. Parser trims and uppercases an ASCII source no longer than 32 characters. Direct constructor requires canonical form. |
| `total` | Required exact integer, 0–1,000,000 inclusive. |
| `reserved` | Exact integer, defaults to 0; 0 ≤ reserved ≤ total. |
| `tags` | Constructor takes a tuple of at most 8 unique exact strings, each 1–24 lowercase ASCII letters/digits/hyphens; defaults to empty tuple. Parser accepts a list, converts it into a tuple. |
| `parse_snapshot(row)` | Exact built-in dict, 2–4 keys, only `sku`, `total`, `reserved`, `tags`; SKU/total required; no unbounded recursive object traversal. |
| `reserve(amount)` | Positive exact integer not exceeding available stock; returns a new validated snapshot, original remains unchanged. |
| `available()` | Returns `total - reserved` without mutation. |
| `export_snapshot(snapshot)` | Exact admitted model type; returns explicit dict with fresh tags list. Reconstruct a checked snapshot before exporting to reject an accidentally corrupted model. |
| Errors | Type errors for unexpected types, value errors for invalid ranges, schema or canonical form; no silent coercion of numeric strings or Boolean counts. |

Exact built-in type checks are intentional for this teaching contract; they reject subclasses rather than attempting to safely execute arbitrary object behavior. They are not a general recommendation for all polymorphic Python APIs. This code assumes trusted execution and no concurrent mutation of the incoming dictionary/list. For an external transport, the parser must additionally limit bytes and nesting; this sample does not implement that protocol.

Architecture:

```text
synthetic dict ── parse_snapshot ──> StockSnapshot (frozen)
                  shape, normalize,       │
                  list → tuple            ├─ sku: str
                                          ├─ total, reserved: int
                                          └─ tags: tuple of str
                                                  │
                                      reserve(amount) ──> new StockSnapshot
                                                  │
                                      export_snapshot ──> fresh dict/list
```

The canonical model validates essential semantics regardless of how it was constructed. The adapter owns conversion of transport shapes. The immutable graph contains only validated primitive values; no caller-owned mutable containers are retained. The export operation explicitly projects public fields rather than recursively serializing arbitrary attributes. This example uses `replace` for the normal new-state operation, not as a general deep-copy tool. A mutable draft can still use `default_factory=list`; we deliberately use an immutable empty tuple as the default here because an empty immutable value is safe to share.

### 11.2 Complete implementation

Save the following block as a temporary script and predict the result. The final test block repeats this implementation so it can be run in isolation.


```python
from dataclasses import dataclass, replace

MAX_UNITS = 1_000_000
MAX_TAGS = 8


def validate_sku(sku):
    if type(sku) is not str:
        raise TypeError('sku must be a string')
    if not 1 <= len(sku) <= 32 or not sku.isascii():
        raise ValueError('invalid sku length or alphabet')
    if any(ch not in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-' for ch in sku):
        raise ValueError('sku must be canonical')


def validate_tags(tags):
    if type(tags) is not tuple:
        raise TypeError('tags must be a tuple')
    if len(tags) > MAX_TAGS:
        raise ValueError('too many tags')
    for tag in tags:
        if type(tag) is not str:
            raise TypeError('tag must be a string')
        if not 1 <= len(tag) <= 24 or any(
            ch not in 'abcdefghijklmnopqrstuvwxyz0123456789-' for ch in tag
        ):
            raise ValueError('invalid tag')
    if len(set(tags)) != len(tags):
        raise ValueError('duplicate tag')


@dataclass(frozen=True)
class StockSnapshot:
    sku: str
    total: int
    reserved: int = 0
    tags: tuple[str, ...] = ()

    def __post_init__(self):
        validate_sku(self.sku)
        if type(self.total) is not int or type(self.reserved) is not int:
            raise TypeError('quantities must be integers')
        if not 0 <= self.reserved <= self.total <= MAX_UNITS:
            raise ValueError('invalid stock quantities')
        validate_tags(self.tags)

    def available(self):
        return self.total - self.reserved

    def reserve(self, amount):
        if type(amount) is not int:
            raise TypeError('amount must be an integer')
        if not 0 < amount <= self.available():
            raise ValueError('invalid reservation amount')
        return replace(self, reserved=self.reserved + amount)


def parse_snapshot(row):
    if type(row) is not dict:
        raise TypeError('row must be a dictionary')
    if not 2 <= len(row) <= 4:
        raise ValueError('invalid row size')
    for key in row:
        if type(key) is not str:
            raise TypeError('field name must be a string')
        if key not in ('sku', 'total', 'reserved', 'tags'):
            raise ValueError('unknown field')
    if 'sku' not in row or 'total' not in row:
        raise ValueError('missing required field')
    raw_sku = row['sku']
    if type(raw_sku) is not str:
        raise TypeError('sku must be a string')
    if not 1 <= len(raw_sku) <= 32 or not raw_sku.isascii():
        raise ValueError('invalid raw sku')
    raw_tags = row.get('tags', [])
    if type(raw_tags) is not list:
        raise TypeError('raw tags must be a list')
    if len(raw_tags) > MAX_TAGS:
        raise ValueError('too many tags')
    return StockSnapshot(
        raw_sku.strip().upper(), row['total'], row.get('reserved', 0),
        tuple(raw_tags),
    )


def export_snapshot(snapshot):
    if type(snapshot) is not StockSnapshot:
        raise TypeError('expected StockSnapshot')
    checked = replace(snapshot)
    return {
        'sku': checked.sku, 'total': checked.total,
        'reserved': checked.reserved, 'tags': list(checked.tags),
    }


row = {'sku': ' a-1 ', 'total': 5, 'tags': ['fragile']}
a = parse_snapshot(row)
row['tags'].append('external')
b = a.reserve(3)
print(a.sku, a.available(), a.tags)
print(b.reserved, b.available(), a.reserved)
try:
    b.reserve(3)
except ValueError:
    print('rejected oversell', b.available())
result = export_snapshot(b)
result['tags'].append('exported')
print(b.tags, result['tags'])
print({a: 'snapshot'}[StockSnapshot('A-1', 5, tags=('fragile',))])
try:
    parse_snapshot({'sku': 'B', 'total': True})
except TypeError:
    print('rejected bool')
```

Expected output:

```text
A-1 5 ('fragile',)
3 2 0
rejected oversell 2
('fragile',) ['fragile', 'exported']
snapshot
rejected bool
```

### 11.3 Walkthrough and correctness reasoning

First, validate the row's shape and reject unknown names. This is distinct from deciding whether total is nonnegative. Normalize only the SKU representation, after the input size and ASCII checks; the model still checks the normalized result. Check raw tag count before constructing the tuple. The constructor validates both quantity types before comparing the values, then validates the tag container and each element before using a set for uniqueness. Doing this in the right order avoids comparing invalid types or hashing unvalidated mutable objects. No code converts `'5'` into `5`; numeric coercion was not authorized by the contract.

| Operation | Old state `(total, reserved, available)` | New result or failure |
|---|---|---|
| Parse valid row | No model | `(5, 0, 5)` |
| Append to original tags list | `(5, 0, 5)` | Snapshot tags still `('fragile',)` |
| Reserve 3 from a | `(5, 0, 5)` | New b `(5, 3, 2)`; a unchanged |
| Reserve 3 from b | `(5, 3, 2)` | ValueError; b unchanged |
| Append to exported list | `(5, 3, 2)` | Only exported list changes |

Proof sketch: assume `I(a)` holds. Then `total - reserved >= 0`. For permitted `amount`, `0 < amount <= total - reserved`. Adding reserved to both sides yields `reserved < reserved + amount <= total`. Thus the new reserved value satisfies its range. The other fields are preserved by `replace`, and the generated initialization rechecks the entire invariant. For failure, the original object has not been assigned to or mutated; no side effect occurs outside this local computation. The proof is about this bounded pure operation, not concurrent stock updates. A caller using low-level mutation can violate assumptions; the code is not a sandbox. The export path defensively rechecks the model by replacement before producing a dictionary, not by assuming the frozen flag alone certifies validity.

### 11.4 Operation cost and memory considerations

Define `s` as SKU length, `k` as number of tags, and `t` as the total length of all tags. Here `s ≤ 32`, `k ≤ 8`, and `t ≤ 192`. Let `m` be the number of accepted dictionary keys (≤4). Ignore input creation cost and assume ordinary built-in values, typical hash-table performance, and bounded integer sizes. The validation scans strings and tags; duplicate checks use a temporary set. `parse_snapshot` is O(m + s + k + t) expected time, with O(s + k) additional container/string storage for normalization, tuple and set (the tag strings are shared safely). Direct construction performs the same semantic scans without row conversion. `reserve` does O(1) arithmetic for bounded integers plus a full model validation, not necessarily O(1) if schema bounds are generalized. `available()` does constant work for the given bounded integers. `export_snapshot` revalidates and allocates a small dictionary and list, with O(s + k + t) expected time including validation and O(k) extra references and temporary set storage. Immutable strings are not copied by simply placing their references in a tuple/list.

Because the schema bounds are fixed, these operations are bounded relative to arbitrary upstream payload sizes after input has been constructed, but they do not prevent the upstream parser from allocating huge data. Hashing and comparison of longer strings or tuples can cost more as content grows; set operations have expected, not guaranteed constant-time behavior. The fixed alphabet tests search constant-size strings. These are analytical estimates, not measured timing, allocation or byte-layout claims. Recreating many snapshots can increase allocation pressure; only measure and optimize if a real workload requires it. Slots, interpreter memory and concurrency are later topics.

## 12. D10 — Automated behavioral verification

A successful printout is not enough. Test distinct normal, boundary, invalid-input and aliasing cases. Verify original objects after a failed operation. Expected values must come from the contract, not from asking the implementation to compute its own expected value. The following independent `unittest` suite repeats D09's implementation and includes direct constructor, adapter, replacement and outbound-boundary tests. No external services or mocks are required.


```python
from dataclasses import dataclass, replace

MAX_UNITS = 1_000_000
MAX_TAGS = 8


def validate_sku(sku):
    if type(sku) is not str:
        raise TypeError('sku must be a string')
    if not 1 <= len(sku) <= 32 or not sku.isascii():
        raise ValueError('invalid sku length or alphabet')
    if any(ch not in 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-' for ch in sku):
        raise ValueError('sku must be canonical')


def validate_tags(tags):
    if type(tags) is not tuple:
        raise TypeError('tags must be a tuple')
    if len(tags) > MAX_TAGS:
        raise ValueError('too many tags')
    for tag in tags:
        if type(tag) is not str:
            raise TypeError('tag must be a string')
        if not 1 <= len(tag) <= 24 or any(
            ch not in 'abcdefghijklmnopqrstuvwxyz0123456789-' for ch in tag
        ):
            raise ValueError('invalid tag')
    if len(set(tags)) != len(tags):
        raise ValueError('duplicate tag')


@dataclass(frozen=True)
class StockSnapshot:
    sku: str
    total: int
    reserved: int = 0
    tags: tuple[str, ...] = ()

    def __post_init__(self):
        validate_sku(self.sku)
        if type(self.total) is not int or type(self.reserved) is not int:
            raise TypeError('quantities must be integers')
        if not 0 <= self.reserved <= self.total <= MAX_UNITS:
            raise ValueError('invalid stock quantities')
        validate_tags(self.tags)

    def available(self):
        return self.total - self.reserved

    def reserve(self, amount):
        if type(amount) is not int:
            raise TypeError('amount must be an integer')
        if not 0 < amount <= self.available():
            raise ValueError('invalid reservation amount')
        return replace(self, reserved=self.reserved + amount)


def parse_snapshot(row):
    if type(row) is not dict:
        raise TypeError('row must be a dictionary')
    if not 2 <= len(row) <= 4:
        raise ValueError('invalid row size')
    for key in row:
        if type(key) is not str:
            raise TypeError('field name must be a string')
        if key not in ('sku', 'total', 'reserved', 'tags'):
            raise ValueError('unknown field')
    if 'sku' not in row or 'total' not in row:
        raise ValueError('missing required field')
    raw_sku = row['sku']
    if type(raw_sku) is not str:
        raise TypeError('sku must be a string')
    if not 1 <= len(raw_sku) <= 32 or not raw_sku.isascii():
        raise ValueError('invalid raw sku')
    raw_tags = row.get('tags', [])
    if type(raw_tags) is not list:
        raise TypeError('raw tags must be a list')
    if len(raw_tags) > MAX_TAGS:
        raise ValueError('too many tags')
    return StockSnapshot(
        raw_sku.strip().upper(), row['total'], row.get('reserved', 0),
        tuple(raw_tags),
    )


def export_snapshot(snapshot):
    if type(snapshot) is not StockSnapshot:
        raise TypeError('expected StockSnapshot')
    checked = replace(snapshot)
    return {
        'sku': checked.sku, 'total': checked.total,
        'reserved': checked.reserved, 'tags': list(checked.tags),
    }


import unittest
from dataclasses import FrozenInstanceError, field


class ModelTests(unittest.TestCase):
    def test_factory_isolation(self):
        @dataclass
        class Draft:
            tags: list[str] = field(default_factory=list)

        a, b = Draft(), Draft()
        a.tags.append('local')
        self.assertIsNot(a.tags, b.tags)
        self.assertEqual(b.tags, [])

    def test_valid_parse_and_boundaries(self):
        self.assertEqual(parse_snapshot({'sku': ' a ', 'total': 0}), StockSnapshot('A', 0))
        self.assertEqual(StockSnapshot('Z', MAX_UNITS, MAX_UNITS).available(), 0)
        self.assertEqual(StockSnapshot('A' * 32, 1).total, 1)
        tags = tuple('t' + str(i) for i in range(8))
        self.assertEqual(StockSnapshot('A', 1, tags=tags).tags, tags)

    def test_wrong_quantity_types(self):
        for wrong in (True, False, '5', 2.0, None):
            with self.subTest(wrong=wrong):
                with self.assertRaises(TypeError):
                    StockSnapshot('A', wrong)
                with self.assertRaises(TypeError):
                    StockSnapshot('A', 5, wrong)
        with self.assertRaises(TypeError):
            parse_snapshot({'sku': 'A', 'total': True})

    def test_quantity_invariants(self):
        for total, reserved in ((-1, 0), (1, -1), (2, 3), (MAX_UNITS + 1, 0)):
            with self.subTest(total=total, reserved=reserved):
                with self.assertRaises(ValueError):
                    StockSnapshot('A', total, reserved)

    def test_bad_schema(self):
        with self.assertRaises(TypeError):
            parse_snapshot([])
        with self.assertRaises(TypeError):
            parse_snapshot({'sku': 'A', 'total': 1, 3: 4})
        for bad in ({'sku': 'A'}, {'sku': 'A', 'tags': []},
                    {'sku': 'A', 'total': 1, 'extra': 0}):
            with self.subTest(bad=bad):
                with self.assertRaises(ValueError):
                    parse_snapshot(bad)

    def test_bad_sku(self):
        for bad in ('', 'a', 'A B', 'A' * 33, 'Ａ'):
            with self.subTest(bad=bad):
                with self.assertRaises(ValueError):
                    StockSnapshot(bad, 1)
        for bad in ('  ', 'a' * 33, 'é'):
            with self.assertRaises(ValueError):
                parse_snapshot({'sku': bad, 'total': 1})
        with self.assertRaises(TypeError):
            StockSnapshot(1, 1)

    def test_bad_nested_fields(self):
        for bad in (('x', 'x'), ('X',), ('',), ('a' * 25,), ('x',) * 9):
            with self.subTest(bad=bad):
                with self.assertRaises(ValueError):
                    StockSnapshot('A', 1, tags=bad)
        for bad in (['x'], (['x'],), (1,), None):
            with self.subTest(bad=bad):
                with self.assertRaises(TypeError):
                    StockSnapshot('A', 1, tags=bad)
        with self.assertRaises(TypeError):
            parse_snapshot({'sku': 'A', 'total': 1, 'tags': ('x',)})
        with self.assertRaises(ValueError):
            parse_snapshot({'sku': 'A', 'total': 1, 'tags': ['x'] * 9})

    def test_input_and_output_ownership(self):
        source = ['first']
        a = parse_snapshot({'sku': 'A', 'total': 2, 'tags': source})
        source.append('second')
        out = export_snapshot(a)
        self.assertEqual(out, {'sku': 'A', 'total': 2, 'reserved': 0, 'tags': ['first']})
        out['tags'].append('third')
        self.assertEqual(a.tags, ('first',))
        self.assertEqual(export_snapshot(a)['tags'], ['first'])

    def test_frozen_assignment_and_deletion(self):
        a = StockSnapshot('A', 2)
        with self.assertRaises(FrozenInstanceError):
            a.total = 4
        with self.assertRaises(FrozenInstanceError):
            del a.total
        self.assertEqual(a.total, 2)

    def test_reserve_new_value_and_reject_without_mutation(self):
        a = StockSnapshot('A', 5, tags=('x',))
        b = a.reserve(3)
        self.assertIsNot(a, b)
        self.assertEqual((a.reserved, a.available()), (0, 5))
        self.assertEqual((b.total, b.reserved, b.available(), b.tags), (5, 3, 2, ('x',)))
        for wrong in (0, -1, 3):
            with self.assertRaises(ValueError):
                b.reserve(wrong)
            self.assertEqual((b.reserved, b.available()), (3, 2))
        with self.assertRaises(TypeError):
            b.reserve(True)
        self.assertEqual(b.reserve(2).available(), 0)

    def test_replace_revalidates_and_equality_hash(self):
        a = StockSnapshot('A', 2, tags=('x',))
        b = StockSnapshot('A', 2, tags=('x',))
        self.assertEqual(a, b)
        self.assertEqual(hash(a), hash(b))
        self.assertEqual({a: 'ok'}[b], 'ok')
        with self.assertRaises(ValueError):
            replace(a, reserved=3)
        self.assertEqual(a.reserved, 0)

    def test_export_rechecks_corrupted_model(self):
        a = StockSnapshot('A', 2)
        # Authorized fault simulation on an isolated object, never a hash key.
        object.__setattr__(a, 'reserved', 3)
        with self.assertRaises(ValueError):
            export_snapshot(a)
        with self.assertRaises(TypeError):
            export_snapshot({'sku': 'A', 'total': 2})


if __name__ == '__main__':
    unittest.main(verbosity=2)
```

Expected result: 12 test methods run successfully with `OK`. The runner also reports elapsed time and may format output differently. The subtests cover multiple input cases. Do not count subtests as additional methods or assume a passing suite proves all possible inputs. Observe that D10 tests model behavior and ownership rather than depending on implementation-private dataclass sentinels or generated code strings.

**Controlled defect experiment:** in your own disposable copy of the D10 script, change both quantity checks in `StockSnapshot.__post_init__` to `isinstance(..., int)` checks. Do not alter the tests. Predict that Boolean input will be accepted incorrectly and `test_wrong_quantity_types` will fail. Restore the implementation and rerun the suite. Next, change the quantity inequality to `(0 <= self.reserved and 0 <= self.total <= MAX_UNITS)`, retaining the outer `not` and omitting `reserved <= total`. Predict failures from invalid construction/replacement and export tests. Restore and rerun. Do not use these variants outside the exercise. A test that still passes after a defect it should detect needs investigation. Preserve the independent expected values and do not weaken assertions simply to obtain a green test result.

The deliberately corrupted model in the final test is never put in a hash collection or passed to another component. It only tests defensive export. The normal model contract remains frozen field bindings and immutable values; the test is not a recommended public mutation pattern.

## 13. Model selection, industry application and systematic debugging

### 13.1 Choose the smallest design that protects the required contract

| Representation | Good fit | Limitation / cost |
|---|---|---|
| Ordinary dictionary and pure functions | Short-lived transformations and raw transport data | Shape and mutation rules must be checked at relevant boundaries |
| Mutable dataclass with default factories | Owned drafts, in-memory staging records | Factories only address omitted defaults; caller aliases and later writes need policy |
| Regular class with controlled operations | Long-lived mutable domain aggregate | More explicit implementation; APIs and mutation paths need tests |
| Frozen dataclass with immutable fields and validation | Value objects, stable configuration snapshots and feature specs | Reconstruction costs; nested representations must be checked; no security isolation |

Avoid making all objects frozen because immutability sounds sophisticated. A draft is designed for editing, a configuration value may be designed for replacement, and a stock aggregate may require controlled state changes. All can be valid approaches. State ownership and contract clarity matter more than maximizing decorator use. Do not add a validation framework if explicit bounded checks are sufficient. If future requirements justify a library with converters/validators, compare its actual behavior and dependency costs in File 10. Likewise, do not make a hashable key out of a mutable business record simply because it has a SKU. A separate stable SKU value or string can identify the aggregate while its other state changes.

### 13.2 Engineering transfer (illustrative scenarios, not complete production designs)

| Discipline | Example and practical benefit | Additional system-level requirements |
|---|---|---|
| Software engineering | Immutable product identifier; mutable shopping draft with independent lines | Domain errors, persistence and business identity |
| Backend engineering | Parsed request configuration, bounded list of flags, validated canonical values | Transport/schema limits, access control, request lifecycle |
| Data engineering | Per-job draft list of partitions and frozen dataset manifest identifiers | Data contracts, schema evolution, data volume and orchestration |
| DevOps/SRE | Deployment configuration snapshot used for an approved change | Secrets handling, audit trail, rollout and rollback |
| ML engineering | Frozen feature specification or hyperparameter value, independent experiment notes | Reproducibility of datasets/model versions and training code |
| MLOps | Validated job configuration rather than arbitrary mutable dictionary | Scheduling, resource quotas, registry and deployment policy |
| Generative AI | Request configuration containing token limits and enabled tools as a tuple | Provider-specific limits, token accounting, untrusted prompt handling, cost enforcement |
| Agent engineering | Immutable tool-permission specification and separate mutable task state | Authorization and tool execution isolation; workflow transitions later |
| AI infrastructure | Frozen admission limits and resource descriptors | Actual enforcement by scheduler/runtime, concurrency and measured cost/performance |

A frozen model that says `max_tokens=1000` does not enforce an API provider's token use. It expresses a checked value that must still be consumed correctly by the component responsible for execution. A model specifying tool permissions is not itself a permission system. Avoid substituting data modelling for security, distributed coordination or resource management.

### 13.3 Debugging workflow

| Symptom | Investigation | Corrective direction |
|---|---|---|
| A second instance contains first instance's changes | Inspect `a is b` and `a.tags is b.tags`; draw arrows; examine factory result and supplied arguments. | Create fresh defaults, copy or deliberately choose ownership. |
| ValueError on defining a dataclass | Locate whether failure happens at class decoration; inspect direct mutable defaults and field order. | Use a factory for mutable defaults; correct declaration order/config. |
| TypeError when constructing a defaulted model | Check whether factory is callable without arguments and whether both default mechanisms were specified. | Pass the callable, not its result; use a named zero-argument factory. |
| `FrozenInstanceError` | Read traceback; determine if assignment is inside a legitimate initialization hook or an ordinary update. | For updates construct a new checked value; for derived initialization use narrowly scoped assignment or a computed value. |
| Frozen model's contents changed | Inspect nested references and their types, including tuples containing lists. | Validate and convert the actual graph to immutable values or choose a mutable model explicitly. |
| Hook did not run | Check whether initializer was generated; examine custom initializer or subclass hook delegation. | Generate initializer or explicitly call the intended hook; test direct construction. |
| Hash raises TypeError | Inspect equality policy and participating field types. | Prefer a stable value key; do not force an unsafe hash. |
| Invalid data passes a validator | Check type ordering, Boolean-as-int, exact bounds, unknown keys and direct constructor paths. | Add explicit checks and tests before modifying code. |
| Failed operation changes original state | Compare snapshots before and after; inspect validation order and aliases. | Validate before mutation or derive a new immutable value; test rejection behavior. |

Start with the smallest reproducible input. Capture the exact exception type, stack location, expected state and actual state. Check class definition separately from instantiation. Use a few focused `print` statements or the debugger from M09; avoid logging real model payloads or sensitive identifiers. Record whether the failing path was direct construction, parsing, replacement, or export. Do not fix a symptom by catching every exception or inserting a low-level assignment bypass. Change one cause at a time, rerun the failing test first, then the full suite. Preserve the stated behavior of valid inputs. For a reference-ownership defect, draw the before/after graph and include a test that mutates the source container after construction.

## 14. Guided practical coding exercises

### Shared exercise contract (applies to §§14–15)

Use Python 3.13, `dataclasses` and `unittest` only, the local environment from §3, synthetic data, bounded input and no privileged operations. Each task supplies its own expected behavior and tests; use exact error categories where stated. Work in temporary scripts, not new curriculum folders or repositories. No actual static checker is required at this stage; annotate intended interfaces and explain any deliberately invalid runtime fixtures. Full static-checker setup belongs to Module 11. Observe the 100-record and ten-second limits. For each exercise, submit the script, independent expected-results table, observed outputs/tests, a reference or state diagram, explanation of time/space assumptions, one controlled failing case and its repair. Record versions and commands. Delete only learner-created temporary artifacts after recording evidence if you do not need them. A pass requires every listed acceptance condition, not merely executing successfully. No real credentials or personal data.

### G01 — Fix default ownership (beginner)

**Purpose and prerequisites:** §§4–6, mutable references and function defaults. Learn to distinguish caller-owned input from a generated default. Start with D01 and D03 in separate scripts. Problem: a dataset manifest draft contains a `name: str` and a mutable `columns: list[str]`. Omitted columns should be fresh; explicit input must be independently owned. A valid name is a nonempty exact string of length ≤32; columns are a list of at most 8 exact nonempty strings, each at most 16 characters. No duplicate columns. Wrong type → TypeError, wrong value → ValueError. An empty columns list is permitted.

**Guided steps:** (1) Reproduce a bad shared-list implementation with an ordinary class; record alias identity. (2) Define the dataclass with `field(default_factory=list)`. (3) Write a `__post_init__` that checks shape, elements and duplicates, and takes an owned list copy after validation. (4) Create two omitted-default instances and two instances using the same supplied list; draw their reference graph. (5) Append a valid synthetic column to one and to the source list separately; check that the other instances are unaffected. The draft is mutable; document that direct arbitrary later list mutations are not automatically validated. If the application needs stronger invariants at all mutation points, use a different interface. (6) Change factory to a shared factory and remove the ownership copy in separate trials; verify the relevant tests. The final copy can mask a shared factory, so isolate the factory-only check before applying the ownership repair.

**Representative behavior:** `Draft('run-a')` and `Draft('run-b')` both start with `[]`; after appending `'id'` to the first, the second remains `[]`. Supplied `['text']` remains independent after caller append; `['x','x']`, blank/oversized values and nested lists fail. Hints: validate element types before using a set; compare reference identity as well as values; a shallow copy suffices because exact strings are immutable. Expected cost O(k+t) for k columns and total character length t. Acceptance: all four instances' lists independently owned, invalid initial values rejected, explicit mutation-policy limitation explained. Show the corrected program and evidence; no claim of universal invariant protection.

### G02 — Derive and freeze a batch plan (intermediate)

**Purpose and prerequisites:** §§7–8, D06–D07 and M06. Add `workers` to `BatchPlan`. The plan represents exact positive integers: batch size 1–128, batches 1–100, workers 1–8. `capacity = batch_size * batches * workers` is computed, not an initializer argument. Invalid types including bool → TypeError; out of range → ValueError. Use `frozen=True`, a derived `field(init=False)` and a hook. No actual training or process creation.

**Guided steps:** Predict the initialization order; first implement the checks and a normal assignment to `capacity`, observe why it fails on the frozen model, then replace that one initialization assignment with `object.__setattr__`. Use D07 as the model. Compare a computed method approach that does not store capacity. Verify replacement through `replace(plan, workers=2)` reconstructs and recalculates. Test a supplied `capacity` keyword is rejected, and `replace(plan, capacity=...)` is rejected. Draw which fields are bound before the hook. Hints: validate all three before computing; use `init=False`; do not use object-level assignment outside initialization. Example `(4, 3, 2)` gives 24; `(4, 3, 8)` gives 96; zero or 9 workers invalid. Acceptance: correct value and boundary tests, assignment/deletion rejected, invalid types rejected, no modification of original after replacing or failure. Explain the trade-off between storing and recomputing a cheap derived value; arithmetic is constant work for the bounded integers here.

### G03 — Verify inventory snapshot boundary (intermediate)

**Purpose and prerequisites:** §§9–12 and D09/D10. Recreate the model and tests manually. Add a `release(amount)` operation that returns a new snapshot with the reserved count reduced. Exact positive integer, at most the amount currently reserved. TypeError for wrong type, ValueError for invalid quantity. Old snapshot remains unchanged. Existing `reserve` semantics must remain intact. All existing bounds apply. Input `StockSnapshot('A', 5, 3, ('fragile',))` with release 2 returns reserved 1, available 4, original reserved 3. Full release returns reserved 0; over-release, zero, negative and bool must fail.

**Guided steps:** Write the tests before the implementation. Express the inequality needed for valid new state; implement using `replace`, with a precondition check. Verify that all unrelated fields remain equal. Run the unchanged original suite plus new tests, including an independent direct constructor test and invalid replacement. Introduce one controlled defect (permit over-release), observe detection by either operation or constructor validation. To test the specific precondition independently, examine whether the public error contract distinguishes errors; if the invariant still rejects the operation, note the redundancy rather than claiming a killed defect. Then deliberately change subtraction to addition and test a valid release so behavior is incorrect even if the result is otherwise valid. Restore and retest. Hint: the result must reduce reserved, not reduce total. Acceptance: independent output expectations, unchanged original state, all valid/invalid cases and a clear proof that `0 <= new_reserved <= total`. Complexity includes reconstruction and full validation, not just arithmetic.

## 15. Independent coding exercises

Apply the shared contract in §14. Do these without AI-generated implementations. Design the objects and independent tests before coding; no complete solutions are provided. The hints become less specific as difficulty increases.

### I01 — Evaluation notes and immutable evaluation result (beginner)

**Purpose:** Choose different representations for editable observations and finalized values. **Prerequisites:** §§4–8 and equality from File 08. Build an `EvaluationDraft` with `run_id: str` and `notes: list[str]` defaulted to a new empty list. Supplied notes must be copied after validation. Build frozen `EvaluationResult` with `run_id: str`, `correct: int`, `total: int`, `notes: tuple[str, ...] = ()`. Require exact nonempty run ID of length 1–32; exact integers with `1 <= total <= 1000`, `0 <= correct <= total`; notes at most 5 exact nonempty strings of length 1–80. TypeError for unexpected type, ValueError for invalid value. A plain function or method converts a valid draft and counts into a result; revalidate notes at the conversion boundary because the draft remains mutable. Do not calculate floating-point scores or access evaluation services.

Example: draft with `['reviewed']`, correct 3, total 4 → immutable notes `('reviewed',)`, counts 3/4. Appending to the draft afterward must not alter the result. Two empty drafts are independent. A Boolean count, correct > total, total 0, oversized notes and a draft mutated with an invalid note are rejected. Result assignment must fail; two equal results must have equal hashes and work as equivalent dictionary keys. Trace the reference graph from caller list to draft list to result tuple. Hints: first choose mutable vs immutable representations, then enforce constructors and conversion; do not rely on a factory to copy input. Acceptance: at least eight independently chosen test cases including rejection and aliasing, unchanged source after failure, intentional validation defect detected by unchanged tests, bounded construction cost explanation. Deliver code, tests, diagram and design defense.

### I02 — Dataset feature specification and manifest boundary (intermediate)

**Purpose:** Model nested immutable data with explicit validation rather than assuming an immutable wrapper protects nested values. **Prerequisites:** §§7–10, File 08 nesting and M06. Implement frozen `FeatureSpec(name, width)` where name is exact ASCII lowercase letters/digits/underscore, length 1–24, and width is exact integer 1–256. Implement frozen `FeatureManifest(dataset_id, features)` where dataset_id is an exact nonempty string of length 1–32, and features is a tuple of 1–8 exact `FeatureSpec` objects with unique names and sum of widths at most 1024. Define a parser for exact dictionaries with exactly `dataset_id`, `features`; features is a list of dictionaries with exactly `name`, `width`. Check list count before conversion, validate each record shape and type before constructing specs. The manifest constructor must validate direct inputs and nested semantic validity. Treat deliberately low-level-corrupted nested values as invalid if provided to the manifest; use a shared validator or checked reconstruction instead of trusting only the outer type. No generic recursive deserialization. TypeError for wrong types, ValueError for schema/value failures.

Representative row `{'dataset_id':'D1','features':[{'name':'age','width':1},{'name':'tokens','width':4}]}` produces two feature specs and total width 5. Subsequent mutation of the original nested dictionary/list does not alter the manifest. Duplicate names, width 0, bool, width 257, nine specs, width sum >1024, malformed nested dictionaries and mutable containers passed directly to the model must fail. `replace` a feature width and create a new manifest only if valid; original remains unchanged. Test equal manifests as keys without asserting a concrete hash. Hints: validate primitive leaf fields and count bounds before computing aggregate checks; a tuple of frozen objects can be a good value representation if those objects themselves contain immutable validated state. Acceptance: at least ten tests, including independent nested alias and total-width checks, proof of invariant, one deliberately weakened aggregate check detected, and a discussion of O(k+t) scans for k features and total text length t. No data files, model training or external service.

### I03 — Validated local inference request specification (challenge)

**Purpose:** Design a boundary suitable for a later model adapter without implementing a service. **Prerequisites:** all lesson sections, previous class design and validation lessons. Design frozen `InferenceRequestSpec` with `model_id` (exact ASCII lowercase letters/digits/hyphen, 1–32), exact integer `input_budget` (1–2048), exact integer `output_budget` (1–1024), and immutable `enabled_tools: tuple[str, ...] = ()`. Total budget must be ≤2500. Tools: at most 3 unique exact strings, each in the synthetic allowlist `('search_local', 'summarize_local', 'format_local')`. No real tool calls or API traffic. Raw adapter accepts an exact dictionary with required model ID and budgets, optional list of tool names; reject unknown fields and malformed types. Direct constructor checks canonical invariants, adapter converts the bounded list. A `with_output_budget(n)` operation returns a new validated specification; reject invalid change without mutation. Outbound projection returns fresh list and explicit fields; no credentials or prompts. Decide and document consistent TypeError/ValueError policy before implementation, including forbidden values and shape errors.

Example `{'model_id':'demo-1','input_budget':1500,'output_budget':500,'enabled_tools':['format_local']}` → total 2000, immutable tool tuple. Updating output to 1000 gives total 2500; use input 1800/output 800 as an invalid aggregate case even though both individually fit. Updating output to 1001 from 1500 violates the aggregate bound; original stays intact. Missing/unknown keys, bool, unsupported names, duplicated tools and caller mutation must be tested. Hash/equality should be safe for the validated immutable fields. Do not treat the specification as actual enforcement of budget or authorization: explain what future execution component must enforce and why the tuple alone cannot prevent a malicious program from calling tools. Hints: design the invariant first, then derive the boundary and replacement operations; keep all I/O outside the model. Acceptance: at least twelve independently designed tests including exact boundary, direct vs parsed invalid cases, unchanged originals and nested ownership; at least two meaningful injected defects detected by unchanged tests; model selection rationale and bounded cost analysis. Produce a short design decision comparing a dict, mutable class and immutable model; defend the final choice independently.

## 16. Knowledge assessment and AI-assisted coding verification

Answer without AI or code execution first, then verify with small independent scripts. Do not ask for a complete solution before attempting the questions.

1. Why can two different instances share a mutable default? What differs between `a is b` and `a.tags is b.tags`?
2. When does a normal default expression execute? When does `field(default_factory=list)` call `list`?
3. Why can a factory still return a shared object? What happens if you explicitly supply `None`?
4. Why does Python 3.13 reject an ordinary list default? Why is the rejection not a complete immutability check?
5. What exactly does `frozen=True` protect, and which exception represents a normal rejected assignment?
6. Explain why a frozen dataclass containing a list remains mutable through that list. Why does a tuple of lists not solve the problem?
7. At what point does the generated initializer invoke `__post_init__()`? What changes if you define your own initializer?
8. Why might a frozen derived field use `object.__setattr__()` in the hook, and why should you not use it for normal changes?
9. Distinguish shape, type, semantic validation, normalization and ownership conversion. Where does the cross-field invariant belong?
10. Explain why `isinstance(True, int)` can be insufficient for a domain quantity. When might exact built-in checks be inappropriate?
11. What is the equality/hash contract? Why can `hash()` fail on a frozen dataclass, and why is forcing a hash dangerous?
12. How does `replace()` support valid new values? Why does it not guarantee a deep copy or universal validation of manually initialized models?

**Independent reference and execution-tracing challenge:** Consider a mutable dataclass `Draft` with `tags: list[str] = field(default_factory=list)` and a frozen dataclass `Spec` with `tags: tuple[str, ...] = ()`. Create a caller list `source = ['a']`, drafts `d1 = Draft()`, `d2 = Draft()`, `d3 = Draft(source)`, `d4 = Draft(source)`, and `s1 = Spec(tuple(source))`. Append `'b'` to `d1.tags`; append `'c'` to `source`; construct `s2 = replace(s1)`; append `'d'` to `d4.tags`. Draw the full reference graph, predict each object's contents and identity/equality relationships where relevant, and identify which objects can be used as hash keys under default dataclass behavior. Then consider `Spec((['bad'],))` (intentional annotation violation); predict normal attribute assignment and nested mutation behavior, and what happens when hashing it. Verify in your own script; propose a constructor validation policy that rejects it. No answer key is supplied.

**AI-assisted verification protocol:** first produce your own requirements, model diagram, implementation and expected outcomes. Ask AI for specific counterexamples or review rather than complete replacement code. Look for AI claims that `default_factory` copies explicit arguments, frozen implies deep immutability, `__post_init__` always runs, or a generated hash is safe regardless of field types. Reject any change that deletes tests, mocks away validation, adds broad exception handling or bypasses frozen guards to mutate existing values. Keep at least one independent holdout test private from the assistant until after its suggestions are applied. Compare the proposed diff against the original contract, run the unchanged suite, then run the holdout test. Deliberately weaken one meaningful check and observe the failure before restoring it. Explain every accepted change and reproduce the defect without AI. Verify new library suggestions against the official documentation before installation; no library is needed for this lesson.

## 17. Mastery gate and downstream learning

The following local mastery criteria must be supported by your own evidence. They do not replace the module's separate completion gate. Do not claim readiness simply because the provided code or assistant review has passed.

| Gate | Required evidence |
|---|---|
| L10.09-01 | Reproduce ordinary shared defaults, explain dataclass rejection and prove per-instance factory ownership. |
| L10.09-02 | Trace factory timing, demonstrate explicit supplied aliases and repair ownership for a mutable draft. |
| L10.09-03 | Show normal frozen assignment/deletion failure, explain limitations and draw a nested mutable reference graph. |
| L10.09-04 | Validate primitive and nested fields; use generated initialization hook; explain custom initializer and derived field behavior. |
| L10.09-05 | Explain equality/hash contract, show stable key lookup and unsafe/unhashable cases; justify model choice. |
| L10.09-06 | Implement and test D09 boundary, preserving invariant under successful and rejected updates and export. |
| L10.09-07 | D10 suite passes, two meaningful deliberate defects detected by unchanged tests, restored suite passes. |
| L10.09-08 | Independently complete I01–I03 with stated acceptance cases, original tests, reference diagrams and cost assumptions. |
| L10.09-09 | Answer assessment and tracing challenge without AI; explain domain vs transport checks and safe programming limits. |

Record date, interpreter/version, OS, commands, dependency list, inputs and predictions, actual outputs, test logs before/after defect, assumptions, design decision, independently written holdout evidence and remaining gaps. Use the curriculum's shared exercise/completion-evidence standards where available. A critical validation, ownership or invariant failure blocks mastery. Revisit the smallest failed prerequisite or demonstration, repair it independently, then rerun the affected and complete tests. Record any unsupported environment or unexecuted check honestly.

**Next lesson:** [10.10 — Advanced Dataclasses and attrs](10-advanced-dataclasses-and-attrs.md) expands field configuration, replacement, initialization-only fields, inheritance and library selection. [10.11 — Enums and State Machines](11-enums-and-state-machines.md) adds legal workflow transitions. The [inventory domain-model project](../Projects/01-inventory-domain-model.md) will combine stable identifiers, mutable aggregates, composition and invariant-preserving operations. This lesson supplies the validated value-model and ownership foundation; it does not implement the project repository, persistence, complete workflow or production service. Proceed only after you have independently demonstrated the required skills.
