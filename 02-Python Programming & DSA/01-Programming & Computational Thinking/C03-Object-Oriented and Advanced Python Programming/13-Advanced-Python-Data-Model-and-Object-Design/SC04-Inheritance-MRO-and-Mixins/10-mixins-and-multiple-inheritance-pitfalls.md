# Mixins and multiple inheritance pitfalls

**Lesson:** 13.10 · Category position 60/69 · Module position 11/20  
**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**Subcategory:** `SC04-Inheritance-MRO-and-Mixins/`  
**File:** `10-mixins-and-multiple-inheritance-pitfalls.md`  
**Baseline:** Python 3.13, synchronous execution, ordinary Python classes and standard library  
**Suggested study time:** 4–7 hours, plus independent implementation and remediation.

## 1. Purpose, prerequisites and learning outcomes

A dataset record and a model-evaluation record both need a short, predictable display label. Neither needs to inherit the other: they represent different concepts. A small reusable behavior might remove duplicated formatting logic. Later, a developer adds a second base that also provides `label()`. Another adds a class-level list for diagnostic events. A fourth changes the order of the bases to fix one bug, inadvertently changing validation behavior. The original convenience has become an implicit architecture.

This lesson teaches you to decide when a mixin is justified, declare the abilities it requires from its host, reason about collisions and state ownership, and replace fragile inheritance with explicit composition. It builds directly on 13.09 rather than repeating the entire C3 algorithm. It also revisits the attribute lookup implications of 13.11. A mixin is an ordinary class with a particular design purpose; Python has no `mixin` keyword, separate mixin object or privileged mixin dispatch rule.

By the end you should be able to design a small reusable capability; identify the host assumptions of a mixin; trace the actual MRO and bound receiver; recognize method, attribute and initializer conflicts; test mixed behavior on at least two hosts; explain cooperation and substitutability; and justify a refactoring to a function, collaborator or composed pipeline. These abilities support maintainable Python libraries, data models, adapters and AI service components. They do not by themselves establish production reliability, secure isolation or framework expertise.

### 1.1 Admission diagnostic

| Knowledge | Independent diagnostic | Remediation |
|---|---|---|
| M10.05 composition and encapsulation | Draw a class owning a formatter versus inheriting one. Explain who owns state. | Revisit composition and delegation. |
| M10.06–07 inheritance and base initialization | Explain why an overridden initializer does not automatically execute every base initializer. | Trace constructor chaining. |
| M02/M04 references and arguments | Predict the effect of appending to a class-level list through two instances. | Review mutable references, defaults and argument binding. |
| M11.06–07 interfaces and protocols | Explain structural compatibility versus inheritance. | Review Protocol and behavioral contracts. |
| M06/M09 validation and testing | Write a test for invalid input and prove existing state remains unchanged. | Review exception selection and unit tests. |
| 13.08 ABCs | Explain what an abstract method prevents and what it cannot verify. | Review abstract base class instantiation. |
| 13.09 MRO and cooperative inheritance | Calculate a diamond order and trace each `super()` call. | Complete the 13.09 guided labs before proceeding. |
| 13.06/13.11 properties and descriptors | Explain why a read-only property may prevent ordinary assignment to a conflicting attribute. | Revisit lookup precedence after the MRO lesson. |

These are diagnostic tasks, not assumptions of completed mastery. Study 13.09 before this lesson; revisit 13.11 after both. Slot layout belongs to 13.12, serialization and lifecycle to 13.13–14, broader design patterns to M16, and advanced metaclass/runtime work to C07. Do not rely on unknown template contents or infer competency from lesson availability.

### 1.2 Learning and execution procedure

Use an isolated local practice directory with a supported Python 3.13 patch release. Run `python --version` and `python -c "import platform; print(platform.python_implementation())"`. Substitute the correct local interpreter executable if needed. No paid services, GPU, network access, private data or third-party packages are required. Each fenced Python block is an independent program: save one block at a time into a temporary script and run `python script.py` in ordinary mode (not `-O`). The two guided labs include self-contained `unittest` suites. The shown outputs are expected results, not records of your own execution.

Predict before running; trace the receiver and state on paper; execute; introduce one controlled defect; observe a failing test; repair and rerun the full suite; independently implement a variation. For static exercises use the checker and version already approved in M11/M08 if available. Record its version and `python -m mypy --strict --python-version 3.13 <actual-file>` (replace the placeholder with your real path) or equivalent approved Pyright command. Do not install a package merely because an AI tool suggests it. Runtime work can proceed without a checker, but static evidence remains pending. For the guided labs, create positive checker fixtures from the implementation portions before the test classes; the tests intentionally include statically invalid calls. Keep negative checker fixtures separate and record the expected diagnostic category and actual checker result.

## 2. From first principles: what a mixin actually is

### 2.1 Vocabulary and a concrete problem

| Term | Meaning in this lesson |
|---|---|
| Host | The concrete class receiving reusable behavior through inheritance. |
| Mixin | A base class designed primarily to contribute a narrow capability to suitable hosts. Often not meaningful as a standalone domain object. |
| Base class | A class named in a class definition's inheritance list; a mixin is one kind of design role for a base. |
| Capability | A small coherent behavior, e.g. formatting a record identifier. |
| Host contract | Required attributes, methods, types, valid values, lifetime and effects assumed by the capability. |
| Collision | Two participants use the same name, but intend different meanings, implementations or ownership. |
| Cooperative method | A method intentionally delegates along the hierarchy under a common protocol. |
| Composition | One object owns or references a collaborator and calls it explicitly. |
| Substitutability | A replacement preserves the promised behavior, not merely the method names or annotations. |

Consider the simplest roadmap example.

```python
class LabelMixin:
    def label(self):
        return f"item:{self.sku}"

class Item(LabelMixin):
    def __init__(self, sku):
        self.sku = sku

assert Item("A").label() == "item:A"
print(Item("A").label())
try:
    LabelMixin().label()
except AttributeError:
    print("missing host attribute")
```

Expected output:

```text
item:A
missing host attribute
```

The mixin contributes the method but does not create `sku`. Calling the method on an `Item` binds the same `Item` instance as `self`; no second mixin instance is constructed. The standalone call succeeds at instantiation but fails at use because `sku` is absent. Naming the class `LabelMixin` does not enforce host suitability.

```text
Item instance ── sku ──> "A"
      │ type
      ▼
    Item ── inherits ──> LabelMixin ──> object
                             │
                             └── label(self) uses the Item receiver
```

Trace `Item("A").label()`:

1. Construction initializes `sku` on an `Item`.
2. Ordinary lookup finds `label` on `LabelMixin` through the MRO.
3. The function binds to the actual item instance.
4. The function retrieves the receiver's `sku` and formats it.
5. A string is returned. No state is changed by this particular method.

The example deliberately has no validation and is not a complete domain model. Ask what `sku=None`, a mutable value or a very long string would mean before using it in a real interface. A reusable capability should have one clear responsibility. A mixin that loads data, authenticates users, formats output and writes files has several unrelated reasons to change.

### 2.2 Is-a versus has-a versus a function

Inheritance expresses that a concrete instance can be treated as an instance of its actual base classes. This is a nominal relationship; it does not prove the logical appropriateness of that relationship. A class `EvaluationRecord(LabelMixin)` is an instance of `LabelMixin`, but should not become a subtype of `DatasetRecord` merely to reuse its identifier formatting.

A function is often sufficient when the behavior is a transformation of explicit inputs. Composition is useful when behavior has configuration, state, dependencies or independently selectable policies. A mixin is most defensible when a stable host capability fits an established inheritance extension contract and putting a method directly on the host is useful. A single base is sufficient when a genuine common domain abstraction owns the state and behavior.

| Requirement | First design to evaluate |
|---|---|
| Format a string using a fixed rule | Pure function |
| Switch formatting rules per record or service | Injected callable or collaborator |
| Share a tiny method across classes in a stable hierarchy | Focused mixin, after considering a function |
| Model a genuine common domain abstraction | Single base class or ABC |
| Assemble ordered validation, telemetry and transformations | Explicit pipeline/composition; use cooperative inheritance only for a documented extension protocol |

Do not introduce multiple inheritance merely to reduce lines of code. Code duplication, coupling and maintenance complexity are separate concerns. An extra base couples the host to its namespace, ordering, construction contract and future changes.

## 3. Method collisions and order-dependent behavior

### 3.1 Which implementation wins?

The default MRO is a C3 linearization of the class graph. It is not a list of every method that will automatically run. Ordinary lookup selects a class entry; subsequent execution depends on the chosen method body and whether it delegates. Calculate the order before running this example.

```python
class ShortLabelMixin:
    def label(self):
        return "short"

class DetailedLabelMixin:
    def label(self):
        return "detailed"

class First(ShortLabelMixin, DetailedLabelMixin):
    pass

class Second(DetailedLabelMixin, ShortLabelMixin):
    pass

print([c.__name__ for c in First.__mro__])
print([c.__name__ for c in Second.__mro__])
print(First().label(), Second().label())
print(isinstance(First(), DetailedLabelMixin))
```

Expected output:

```text
['First', 'ShortLabelMixin', 'DetailedLabelMixin', 'object']
['Second', 'DetailedLabelMixin', 'ShortLabelMixin', 'object']
short detailed
True
```

Here both base linearizations end in `object`. For `First`, C3 selects `ShortLabelMixin` before `DetailedLabelMixin`, then the common tail `object`; the reverse direct-base order produces the reverse precedence. Because neither method calls `super()`, only the first method executes. `isinstance` is true for both inherited bases regardless of which method won. It does not detect semantic disagreement.

Changing the base order is therefore a behavioral change, not an innocuous formatting edit. A caller may rely on the detailed label's information. If two methods intend unrelated meanings, rename the capabilities or delegate explicitly. If the name is a deliberate extension point, document its exact contract and write order-sensitive tests. An explicit override can choose a specific base method, but it couples the host to that base and may bypass cooperative behavior. Do not use direct parent calls casually.

### 3.2 Cooperation is not accidental chaining

When multiple implementations intentionally share a name, they must agree on what input means, output represents, how failure propagates, what state is modified and where the chain terminates. `super()` starts lookup after its defining-class anchor in the actual receiver's MRO. In a cooperative chain, the next participant may be a sibling of the defining class, not its declared parent.

```python
class End:
    def describe(self):
        return ["end"]

class A(End):
    def describe(self):
        return ["A", *super().describe()]

class B(End):
    def describe(self):
        return ["B", *super().describe()]

class Combined(A, B):
    pass

class Broken(A, B):
    def describe(self):
        return ["broken"]

print([c.__name__ for c in Combined.__mro__])
print(Combined().describe())
print(Broken().describe())
```

Expected output:

```text
['Combined', 'A', 'B', 'End', 'object']
['A', 'B', 'end']
['broken']
```

The final list is assembled during return unwinding. The `Broken` override stops the chain before either base is invoked; C3 remains valid. Cooperation requires compatible signatures and deliberate forwarding. A terminal should return a result rather than call a nonexistent method on `object`. A mixin can perform pre-processing, post-processing or both; tests must verify intended execution counts and effects rather than relying on the MRO alone. Short-circuiting can be intentional (e.g. rejecting invalid input before further work); it must be part of the contract.

### 3.3 Inconsistent hierarchies and method compatibility

Some base combinations cannot produce a consistent C3 order. Others can be constructed but fail during method use. Distinguish these errors.

```python
class X:
    pass

class Y:
    pass

class XY(X, Y):
    pass

class YX(Y, X):
    pass

try:
    class Impossible(XY, YX):
        pass
except TypeError:
    print("inconsistent hierarchy")

class End:
    def process(self, text):
        return text

class WrongSignature(End):
    def process(self, text, required_mode):
        return super().process(text)

class Host(WrongSignature):
    pass

try:
    Host().process("ok")
except TypeError:
    print("incompatible call")
```

Expected output:

```text
inconsistent hierarchy
incompatible call
```

`XY` requires `X` before `Y`; `YX` requires the opposite. C3 cannot honor both. The other hierarchy has a valid MRO, but the caller's required one-argument contract is broken. Static checking can help identify incompatible overrides, but it cannot prove all semantic invariants. The deliberately bad examples are runtime demonstrations, not positive checker fixtures.

## 4. Attribute conflicts, hidden dependencies and state ownership

### 4.1 Shared class state is not per-instance state

A common mistake is to add an event list to a mixin and assume every host receives a private copy. A class attribute is found through lookup; it is not copied when the host is instantiated.

```python
class BadEventsMixin:
    events = []
    def add_event(self, event):
        self.events.append(event)

class Alpha(BadEventsMixin):
    pass

class Beta(BadEventsMixin):
    pass

alpha, beta = Alpha(), Beta()
alpha.add_event("synthetic-event")
print(beta.events)
print(alpha.events is beta.events)

class GoodEventsMixin:
    def add_event(self, event):
        self._events.append(event)

class OwnedEvents(GoodEventsMixin):
    def __init__(self):
        self._events = []

first, second = OwnedEvents(), OwnedEvents()
first.add_event("synthetic-event")
print(second._events)
print(first._events is second._events)
```

Expected output:

```text
['synthetic-event']
True
[]
False
```

```text
Bad: Alpha instance ──lookup──┐
                             ├── BadEventsMixin.events ──> one list
     Beta instance ──lookup───┘
Good: first._events ──> list 1
      second._events ──> list 2
```

The repaired example fixes ownership but still has a hidden requirement: a host must initialize `_events`. In production, a dedicated bounded event sink is often a cleaner collaborator than a mixin with an unbounded list. The examples append one synthetic event; do not turn them into an unbounded logging system. Cross-instance leakage can expose one request's data to another. A single underscore is a convention, not privacy enforcement, and name mangling cannot provide secure isolation.

### 4.2 Two attributes, one spelling, different meaning

```python
class TimeoutMixin:
    timeout = 3  # intended seconds
    def timeout_seconds(self):
        return self.timeout

class BatchMixin:
    timeout = 50  # intended milliseconds (badly named)
    def timeout_milliseconds(self):
        return self.timeout

class Worker(TimeoutMixin, BatchMixin):
    pass

worker = Worker()
print(worker.timeout_seconds(), worker.timeout_milliseconds())
worker.timeout = 7
print(worker.timeout_seconds(), worker.timeout_milliseconds())
```

Expected output:

```text
3 3
7 7
```

The second method's name says milliseconds, but its body reads the same attribute spelling as the first. A numeric value can be type-compatible yet wrong in units. The problem is ownership and semantic ambiguity, not arithmetic. Rename to `request_timeout_seconds` and `batch_timeout_milliseconds` if these are genuinely distinct; or choose one explicit unit and policy at the boundary. Do not claim that `BatchMixin.timeout` is always selected within its methods. `self` refers to the actual host.

### 4.3 Properties and descriptors can collide too

```python
class ReadOnlyNameMixin:
    @property
    def name(self):
        return "fixed"

class Named(ReadOnlyNameMixin):
    def __init__(self):
        self.name = "custom"

try:
    Named()
except AttributeError:
    print("property blocks assignment")

class PlainName:
    name = "plain"

class HiddenProperty(PlainName, ReadOnlyNameMixin):
    pass

item = HiddenProperty()
item.name = "instance"
print(item.name)
```

Expected output:

```text
property blocks assignment
instance
```

A property is a data descriptor even when it has no setter. In `Named`, assignment to `name` cannot use that property as a writable attribute. In `HiddenProperty`, the earlier `PlainName.name` class entry is found first; the later property does not win merely because it is a data descriptor. With ordinary instance lookup, descriptor precedence applies to the first matching class entry, not to all entries across the whole MRO. The ordinary instance assignment then shadows the plain class value. Revisit 13.11 for full lookup mechanics. Avoid adding properties to generic mixins without reviewing existing names and initialization paths.

### 4.4 Declaring a host contract

A usable contract specifies more than names. For a label capability, declare a readable identifier, a bounded canonical form, an exact returned format, absence of mutation, and the expected behavior if the host is invalid. One option is an abstract property (lab A), which detects an unimplemented abstract member at construction time. It does not prove that a concrete property returns a valid string. Another is structural typing with a standalone formatter.

```python
from typing import Protocol

class HasRecordId(Protocol):
    @property
    def record_id(self) -> str: ...

def format_record(record: HasRecordId) -> str:
    return f"item:{record.record_id}"

class ExternalRecord:
    def __init__(self, record_id: str) -> None:
        self.record_id = record_id

print(format_record(ExternalRecord("A")))
```

Expected output:

```text
item:A
```

`ExternalRecord` does not inherit `HasRecordId`. A structural checker can evaluate the required readable member, and normal runtime attribute access supplies it. The formatter here assumes a trusted, already validated identifier. A protocol is not input validation; `@runtime_checkable` would still not verify the value's semantics or all signatures. For a checker exercise, copy only this block into a positive fixture. In a separate negative fixture call `format_record` with an object lacking `record_id` or whose identifier has type `int`. Predict a diagnostic about incompatible protocol members. Run the checker separately; do not add an unjustified cast, `Any` or ignore to conceal a mismatch. Exact messages depend on the selected checker. Lab A also explicitly checks the value contract.

A plain mixin with a documented host attribute may be sufficient within a small, controlled hierarchy. Do not introduce an ABC merely to mimic a private function. Prefer the smallest enforceable contract that catches realistic integration defects.

## 5. Initialization and behavioral compatibility

### 5.1 Why a base initializer may never run

All ordinary methods operate on the same receiver. Initializers may be inherited or overridden, but Python does not independently execute every base initializer for a host. If a method reads state supplied by a skipped base, the error may appear much later than construction.

```python
class CacheMixin:
    def __init__(self):
        self.cache = {}
        super().__init__()
    def count(self):
        return len(self.cache)

class BadHost(CacheMixin):
    def __init__(self):
        self.key = "A"

class GoodHost(CacheMixin):
    def __init__(self):
        super().__init__()
        self.key = "A"

try:
    BadHost().count()
except AttributeError:
    print("cache not initialized")
print(GoodHost().count())
```

Expected output:

```text
cache not initialized
0
```

This simple repair is valid for the shown hierarchy. It does not automatically compose with arbitrary external bases. A stateful mixin's initializer imposes a lifetime contract: every construction path must initialize the state once, and every participating initializer must forward compatible remaining arguments. An explicit owner or injected collaborator often avoids this contract entirely.

### 5.2 Constructor keyword collisions

```python
class Root:
    def __init__(self, **remaining):
        if remaining:
            raise TypeError("unexpected constructor keyword")
        super().__init__()

class RequestPolicy(Root):
    def __init__(self, *, limit, **remaining):
        self.request_limit = limit
        super().__init__(**remaining)

class BatchPolicy(Root):
    def __init__(self, *, limit, **remaining):
        self.batch_limit = limit
        super().__init__(**remaining)

class Combined(RequestPolicy, BatchPolicy):
    pass

try:
    Combined(limit=5)
except TypeError:
    print("second participant is missing its limit")
```

Expected output:

```text
second participant is missing its limit
```

Both participants consume the same keyword but assume ownership of it. Passing two `limit` keywords is not a solution. Give the independent options distinct names (`request_limit`, `batch_limit`) or make a single explicitly validated configuration object with a shared limit if the concepts truly are identical. Forward only unconsumed keywords; terminal validation catches misspellings. The first initializer may already have modified the receiver before the second fails. Construction failure is not a transactional rollback. Do not publish a partially initialized object, acquire external resources casually, or catch errors to silently continue. Resource ownership and cleanup belong to the context-manager mechanisms in M12.

### 5.3 Behavioral substitutability and compatibility

Suppose a formatter promises `format(text: str) -> str` for every text up to 128 characters. A new mixin rejects text longer than eight characters, which narrows the accepted input domain. If callers previously relied on the broader domain, the subtype is not behaviorally substitutable for that public contract even if both annotations match. Likewise, a mixin that changes a pure formatter into one that writes to disk has changed its effect contract. In lab B both concrete policies are separately documented; they are not interchangeable under an assertion that they accept identical inputs.

Check the following before introducing a base:

| Contract dimension | Question |
|---|---|
| Preconditions | What input is valid? Does the extension reject formerly valid input? |
| Postconditions | What is returned, in which units or representation? |
| Invariants | Which object fields must remain valid after success or failure? |
| Effects | Is a call pure, mutating, logging, performing I/O or allocating resources? |
| Failure | What exception type is promised? Does a wrapper hide an unexpected exception? |
| Ordering | Does the next participant see raw or transformed input? |
| Ownership | Which class initializes, writes and cleans up state? |

Do not assume a `Protocol` or ABC establishes these semantic promises. Build a common suite from independent requirements and run it across compatible implementations. Where policies differ intentionally, test their separate contracts and do not advertise unsupported interchangeability.

## 6. Guided lab A — reusable record label with an explicit host contract

**Difficulty:** Intermediate · **Objectives:** focused behavior, abstract host contract, two concrete hosts, boundary validation, state independence and predictable errors. **Prerequisites:** §§2–5, 13.08, 13.09, M06/M09. **Tools:** Python 3.13, `abc`, `unittest`. No external resources or libraries.

### 6.1 Problem, requirements and design

A local dataset catalog and model evaluation record each have an identifier. Both need `label()` returning `item:<identifier>`, using exactly the canonical identifier. The classes should not inherit one another. Use only synthetic identifiers. The identifiers are ASCII uppercase letters, digits and `-`, with length 1–16 after stripping surrounding whitespace and converting ASCII lowercase to uppercase. Reject a raw string longer than 32 characters, non-ASCII text before normalization (no surprise Unicode expansion), invalid characters and empty normalized values. Wrong input type produces `TypeError`; invalid text produces `ValueError`. The identifier property is read-only in the normal public interface. It is not a security boundary or a guarantee that arbitrary Python code cannot modify internals.

The `LabelMixin` contributes formatting and defines an abstract read-only `record_id`. It requires an already canonical identifier; it defensively rejects a host returning a noncanonical identifier rather than silently changing a host's identity. Constructor validation is performed by both concrete hosts through a shared function. `label()` does no I/O, does not cache, and does not mutate state. The separate domain fields `row_count` and `score` are validated to prevent unrelated domain errors (integer excluding `bool`, 0–1,000,000 and 0–100 respectively).

```text
                     LabelMixin (ABC)
                     record_id (abstract property)
                     label() (concrete)
                        ▲        ▲
                        │        │
                 DatasetRecord  EvaluationRecord
                  _record_id     _record_id
                  _row_count     _score

Both constructors call canonical_id(raw); neither owns the other's state.
```

| Input | Expected behavior |
|---|---|
| DatasetRecord(" a-1 ", 0) | `label()` → `item:A-1`; row_count 0 |
| EvaluationRecord("run-1", 100) | `item:RUN-1`; score 100 |
| 16 valid identifier characters | Accepted |
| 17 normalized characters or 33 raw characters | ValueError |
| `None`, `True` or a list as identifier | TypeError |
| Unicode `ß`, empty ID or punctuation | ValueError |
| Abstract host with no property override | TypeError on construction |
| Concrete host returning lowercase | ValueError on `label()` |
| Assign public `record_id` | AttributeError; original value unchanged |

Implementation plan: write the canonicalization function; write the abstract property and label method; create both concrete classes with their own immutable-by-public-interface fields; test the shared behavior and invalid host; only then consider extracting a common base. The duplicated property declaration is deliberate: two small hosts avoid a speculative shared domain hierarchy. A standalone formatter is a viable alternative.

### 6.2 Complete guided implementation and tests

Copy this entire block into `lab_a.py` in your temporary learning directory. Run `python lab_a.py`. The invalid-input tests intentionally exercise runtime contracts; some calls would be inappropriate in a statically typed client. Every `TestCase` uses independent expected values.

```python
from abc import ABC, abstractmethod
import unittest


def canonical_id(raw: object) -> str:
    if not isinstance(raw, str):
        raise TypeError("record ID must be a string")
    if len(raw) > 32 or not raw.isascii():
        raise ValueError("invalid raw record ID")
    value = raw.strip().upper()
    if not 1 <= len(value) <= 16:
        raise ValueError("invalid record ID length")
    if any(ch not in "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-" for ch in value):
        raise ValueError("invalid record ID character")
    return value


def bounded_int(raw: object, maximum: int) -> int:
    if type(raw) is not int:
        raise TypeError("integer required")
    if not 0 <= raw <= maximum:
        raise ValueError("integer out of range")
    return raw


class LabelMixin(ABC):
    @property
    @abstractmethod
    def record_id(self) -> str:
        raise NotImplementedError

    def label(self) -> str:
        value = self.record_id
        if canonical_id(value) != value:
            raise ValueError("host record ID must be canonical")
        return f"item:{value}"


class DatasetRecord(LabelMixin):
    def __init__(self, raw_id: object, row_count: object) -> None:
        self._record_id = canonical_id(raw_id)
        self._row_count = bounded_int(row_count, 1_000_000)

    @property
    def record_id(self) -> str:
        return self._record_id

    @property
    def row_count(self) -> int:
        return self._row_count


class EvaluationRecord(LabelMixin):
    def __init__(self, raw_id: object, score: object) -> None:
        self._record_id = canonical_id(raw_id)
        self._score = bounded_int(score, 100)

    @property
    def record_id(self) -> str:
        return self._record_id

    @property
    def score(self) -> int:
        return self._score


class NoncanonicalHost(LabelMixin):
    @property
    def record_id(self) -> str:
        return "lowercase"


class LabelTests(unittest.TestCase):
    def test_two_hosts(self) -> None:
        self.assertEqual(DatasetRecord(" a-1 ", 0).label(), "item:A-1")
        self.assertEqual(EvaluationRecord("run-1", 100).label(), "item:RUN-1")

    def test_domain_fields(self) -> None:
        self.assertEqual(DatasetRecord("A", 1_000_000).row_count, 1_000_000)
        self.assertEqual(EvaluationRecord("B", 0).score, 0)

    def test_id_bounds(self) -> None:
        self.assertEqual(DatasetRecord("A" * 16, 1).label(), "item:" + "A" * 16)
        self.assertEqual(canonical_id(" " * 16 + "B" * 16), "B" * 16)
        for value in ("", " ", "A" * 17, " " * 32 + "A"):
            with self.subTest(value=value), self.assertRaises(ValueError):
                canonical_id(value)

    def test_id_types_and_characters(self) -> None:
        for value in (None, True, 3, ["A"]):
            with self.subTest(value=value), self.assertRaises(TypeError):
                canonical_id(value)
        for value in ("A B", "A/B", "ß", "A\nB"):
            with self.subTest(value=value), self.assertRaises(ValueError):
                canonical_id(value)

    def test_domain_validation(self) -> None:
        for cls, maximum in ((DatasetRecord, 1_000_000), (EvaluationRecord, 100)):
            for bad in (-1, maximum + 1):
                with self.subTest(cls=cls, bad=bad), self.assertRaises(ValueError):
                    cls("A", bad)
            for bad in (True, 1.0, "1"):
                with self.subTest(cls=cls, bad=bad), self.assertRaises(TypeError):
                    cls("A", bad)

    def test_abstract_host(self) -> None:
        class Incomplete(LabelMixin):
            pass
        with self.assertRaises(TypeError):
            Incomplete()  # deliberately invalid construction

    def test_semantic_host_contract(self) -> None:
        with self.assertRaises(ValueError):
            NoncanonicalHost().label()

    def test_public_read_only(self) -> None:
        record = DatasetRecord("A", 2)
        with self.assertRaises(AttributeError):
            setattr(record, "record_id", "B")
        self.assertEqual(record.label(), "item:A")

    def test_independent_state(self) -> None:
        a = DatasetRecord("A", 2)
        b = DatasetRecord("B", 3)
        self.assertIsNot(a, b)
        self.assertEqual((a.label(), b.label(), a.row_count, b.row_count),
                         ("item:A", "item:B", 2, 3))

    def test_behavior_has_no_mutation(self) -> None:
        record = EvaluationRecord("A", 80)
        before = vars(record).copy()
        self.assertEqual(record.label(), record.label())
        self.assertEqual(vars(record), before)


if __name__ == "__main__":
    unittest.main()
```

Expected result: ten tests run successfully; unittest displays `OK` (timing and output formatting vary). A failure is evidence to investigate, not permission to weaken the test.

### 6.3 Walkthrough, edge cases and practice

When `DatasetRecord(" a-1 ", 0)` is called, `canonical_id` verifies the raw input before creating a normalized value. The constructor stores that string; `bounded_int` rejects booleans explicitly because `bool` subclasses `int`. An invalid count raises before returning the constructed object; there is no publication or external resource acquisition. On `label()`, the abstract property has been implemented by the concrete host, so normal binding supplies the string. The label method checks canonical form and returns a new string. The original host identifier remains unchanged.

An ABC enforces unresolved abstract member names, not the complete type or semantic contract. `NoncanonicalHost` supplies a property and can be instantiated, but fails the behavior test. `NotImplementedError` in the abstract property is an exception for an unimplemented operation, not the `NotImplemented` sentinel used by binary operator dispatch. The concrete class controls its own state. Do not bypass the public API to claim that a read-only property is deep immutability.

For raw length n ≤ 32 and canonical length m ≤ 16, validation and formatting require O(n + m) character work and O(n + m) temporary string storage in this model; fixed caps bound the workload. The class has constant field count. No specific object byte size, lookup latency or interpreter allocation behavior is implied. For malformed inputs, rejection may occur earlier. No cleanup beyond deleting your temporary scripts is required.

After the guided run, predict what happens if `canonical_id` uses `isinstance(raw, str)` (as written) with a string subclass that customizes methods. The lab is for trusted local objects, not hostile Python object execution; a real external boundary should decode bounded plain data and avoid invoking arbitrary plugin methods without authorization. The caps are not a substitute for upstream request-size limits. Then perform these changes one at a time, restoring the original after each: omit `.upper()`; drop the canonical-host check; change the numeric validation to `isinstance(raw, int)`. Predict which test fails and observe the failure. Add a test with an independently chosen identifier and domain field. Your evidence: code, original test output, failure output, corrected full-suite output, and a short explanation of when a function would be simpler.

## 7. Guided lab B — order-sensitive mixins versus explicit composition

**Difficulty:** Intermediate–advanced · **Objectives:** common hook contract, MRO-dependent validation, composition refactoring, test preservation, explicit policy selection. **Prerequisites:** lab A, 13.09, M10.05/M11.06. **Tools:** Python 3.13 and unittest. Use only bounded synthetic text.

### 7.1 Problem and explicit contracts

An offline evaluation record includes a short display field. It must be a string with at most 128 raw characters; the final representation must contain at most eight characters. Two policies are required:

- **Trim-first:** trim leading/trailing whitespace, then enforce the eight-character limit.
- **Limit-first:** enforce the eight-character limit on raw text, then trim.

Both return an empty string if input is empty or all whitespace and it satisfies the policy. Both reject non-strings with `TypeError` and raw strings longer than 128 characters with `ValueError`. Length means Python `len(str)` (Unicode code points), not encoded bytes, visual width or grapheme clusters. A display label might need a different policy in a real system. Do not confuse this field with lab A's identifier. No policy performs external I/O or mutates state; validation failure must not produce partial output. The caller intentionally chooses the policy. `"  ABCDEFGH  "` is accepted by trim-first and rejected by limit-first.

The inheritance variant uses a small shared core with public `format()` enforcing the raw boundary and a protected-by-convention `_format()` hook. The two mixins are anchored to this core so their `super()._format` calls have a known terminal and signature. This ties the mixins to the hierarchy; they are not general-purpose standalone mixins. The core itself is not a public concrete formatting policy. Its terminal hook returns text; it does not enforce the eight-character constraint. Do not expose intermediate bases as if they implement a full policy.

```text
           FormatCore: format(raw) → _format(text), terminal identity
                  ▲                        ▲
             TrimMixin                 LimitMixin
                   ▲                     ▲
                   └──── TrimFirst ──────┘

TrimFirst MRO: TrimFirst → TrimMixin → LimitMixin → FormatCore → object
LimitFirst MRO: LimitFirst → LimitMixin → TrimMixin → FormatCore → object
```

Trace a padded eight-character string:

| Step | TrimFirst | LimitFirst |
|---|---|---|
| Public boundary | raw length 12, accepted | raw length 12, accepted |
| First hook | trim to 8 | limit check at 12, raise ValueError |
| Second hook | limit check at 8 | not reached |
| Core terminal | returns eight characters | not reached |
| Caller | result `ABCDEFGH` | exception |

In the composition variant, a runner owns an ordered immutable tuple of callable collaborators; these functions use the same simple transformation contract. It does not depend on the class hierarchy or `super()`. A constructor argument chooses policy. Public callers should see the same outputs and exception categories for the corresponding policy. This is a refactor preserving the selected behavior, not a claim that the two policies are equivalent to each other.

### 7.2 Complete guided implementation and tests

Save as `lab_b.py` and run independently. First read the tests, then trace the implementation. The public entry validates raw input before either hook, not after it. The callable tuple is configured once; no untrusted plugin lookup or dynamic imports are involved.

```python
from collections.abc import Callable
import unittest


def raw_text(raw: object) -> str:
    if not isinstance(raw, str):
        raise TypeError("text required")
    if len(raw) > 128:
        raise ValueError("raw text too long")
    return raw


def trim(text: str) -> str:
    return text.strip()


def limit(text: str) -> str:
    if len(text) > 8:
        raise ValueError("display text too long")
    return text


class FormatCore:
    def format(self, raw: object) -> str:
        return self._format(raw_text(raw))

    def _format(self, text: str) -> str:
        return text


class TrimMixin(FormatCore):
    def _format(self, text: str) -> str:
        return super()._format(trim(text))


class LimitMixin(FormatCore):
    def _format(self, text: str) -> str:
        return super()._format(limit(text))


class TrimFirst(TrimMixin, LimitMixin):
    pass


class LimitFirst(LimitMixin, TrimMixin):
    pass


class ComposedFormatter:
    def __init__(self, *, trim_first: bool) -> None:
        if type(trim_first) is not bool:
            raise TypeError("trim_first must be bool")
        self._steps: tuple[Callable[[str], str], ...] = (
            (trim, limit) if trim_first else (limit, trim)
        )

    def format(self, raw: object) -> str:
        text = raw_text(raw)
        for step in self._steps:
            text = step(text)
        return text


class FormatterTests(unittest.TestCase):
    def test_mro(self) -> None:
        self.assertEqual(TrimFirst.__mro__,
                         (TrimFirst, TrimMixin, LimitMixin, FormatCore, object))
        self.assertEqual(LimitFirst.__mro__,
                         (LimitFirst, LimitMixin, TrimMixin, FormatCore, object))

    def test_trim_first(self) -> None:
        for formatter in (TrimFirst(), ComposedFormatter(trim_first=True)):
            self.assertEqual(formatter.format("  ABCDEFGH  "), "ABCDEFGH")
            self.assertEqual(formatter.format(" " * 128), "")

    def test_limit_first(self) -> None:
        for formatter in (LimitFirst(), ComposedFormatter(trim_first=False)):
            self.assertEqual(formatter.format("  ABCDEF"), "ABCDEF")
            with self.assertRaises(ValueError):
                formatter.format("  ABCDEFGH  ")

    def test_length_boundary(self) -> None:
        for formatter in (TrimFirst(), LimitFirst(),
                          ComposedFormatter(trim_first=True),
                          ComposedFormatter(trim_first=False)):
            self.assertEqual(formatter.format("12345678"), "12345678")
            with self.assertRaises(ValueError):
                formatter.format("123456789")

    def test_raw_boundary(self) -> None:
        for formatter in (TrimFirst(), LimitFirst(),
                          ComposedFormatter(trim_first=True),
                          ComposedFormatter(trim_first=False)):
            with self.assertRaises(ValueError):
                formatter.format(" " * 129)
            for bad in (None, 2, False, b"a"):
                with self.subTest(bad=bad), self.assertRaises(TypeError):
                    formatter.format(bad)

    def test_empty_and_unicode(self) -> None:
        for formatter in (TrimFirst(), LimitFirst(),
                          ComposedFormatter(trim_first=True),
                          ComposedFormatter(trim_first=False)):
            self.assertEqual(formatter.format(""), "")
            self.assertEqual(formatter.format("é" * 8), "é" * 8)

    def test_policy_flag(self) -> None:
        with self.assertRaises(TypeError):
            ComposedFormatter(trim_first=1)  # deliberately invalid type

    def test_failure_does_not_change_policy(self) -> None:
        formatter = ComposedFormatter(trim_first=True)
        with self.assertRaises(ValueError):
            formatter.format("X" * 9)
        self.assertEqual(formatter.format("  ABCDEFGH  "), "ABCDEFGH")

    def test_core_called_once(self) -> None:
        class Probe(FormatCore):
            def __init__(self) -> None:
                self.calls = 0
            def _format(self, text: str) -> str:
                self.calls += 1
                return super()._format(text)
        class Instrumented(TrimMixin, LimitMixin, Probe):
            pass
        formatter = Instrumented()
        self.assertEqual(formatter.format(" A "), "A")
        self.assertEqual(formatter.calls, 1)
        with self.assertRaises(ValueError):
            formatter.format("A" * 9)
        self.assertEqual(formatter.calls, 1)

    def test_same_policy_contract(self) -> None:
        fixtures = [(" A ", "A"), ("", ""), ("12345678", "12345678")]
        for concrete, flag in ((TrimFirst, True), (LimitFirst, False)):
            for raw, expected in fixtures:
                self.assertEqual(concrete().format(raw), expected)
                self.assertEqual(ComposedFormatter(trim_first=flag).format(raw), expected)


if __name__ == "__main__":
    unittest.main()
```

Expected result: ten unit tests pass and the runner reports `OK`. `Probe` is a test-only cooperative participant. Its MRO position is after both mixins and before `FormatCore`, allowing its hook to count calls reaching the terminal chain without changing the result. The test detects accidentally skipped or duplicated forwarding on this path. On failed length validation, the probe is never called. This is a local controlled observation, not a guarantee about arbitrary subclasses.

### 7.3 Compare and refactor

The inheritance design declares the order in its base list; the composed design declares the order in a tuple. The two use the same validation functions, so the policy contract and exception messages can remain stable. Composition makes policy selection visible at instance construction and does not introduce the helpers' namespaces into the host's MRO. Inheritance may be a reasonable choice in a framework that explicitly provides `_format` as a supported extension hook, if its cooperative contract is stable and tested. Outside such a requirement, the composed design has fewer inheritance coupling points.

The public `format` method is the boundary; `_format` is not a security boundary. Trusted code could call it directly or replace internal fields. The lesson assumes ordinary Python objects in a single synchronous process; it neither isolates hostile extensions nor promises thread safety. A caller supplying arbitrary functions could introduce I/O, unbounded runtime or side effects. The lab deliberately selects two local known functions, not user-controlled executable code. No secrets or real requests are processed.

The validation pass checks raw length before trimming, so a long whitespace-only input is rejected even though it would normalize to empty. The test cases independently specify this. A comparison test alone could miss a shared defect in both implementations because both use the same functions; tests against explicit expected values remain necessary. For an input length n ≤ 128, trimming is O(n) character work and may allocate a string; `len(str)` is constant time on the tested CPython but the exact complexity of language operations is not universally specified by Python. The pipeline has two steps, so its orchestration overhead is bounded. Neither a particular latency nor memory savings is claimed.

### 7.4 Practical extensions and acceptance

Predict the MRO for the instrumented class before running. Add a second probe that records the text it receives without printing raw text. Use length or synthetic values only. Verify the number of calls and failure behavior, then remove instrumentation. Replace `LimitMixin._format` temporarily with a direct call to `FormatCore._format` or omit its check; predict the failures and restore the implementation. Change the composition order accidentally, observe the order-sensitive tests, then repair it. Add an independently specified padded case and a 129-character failure. The exercise is complete when the two policies pass their documented contracts, all original tests are retained, and you can explain the order difference without AI assistance. Record the commands, outputs and your design decision. No new curriculum directories are required; keep transient lab scripts in your own temporary workspace.

## 8. Engineering analysis: maintainability, complexity and resource ownership

### 8.1 Review a capability before inheritance

A reusable base increases the number of interactions that must be reasoned about. With k independent optional capabilities, there can be up to 2^k subsets; if order matters, a fixed subset of k distinct participants has k! permutations. Not all combinations are legal or supported, and tests should not attempt unbounded exhaustive generation. Instead declare the supported combinations and representative cross-interaction risks. For three optional capabilities, there are eight possible subsets including none, and six possible permutations when all three are present. The count illustrates the combinatorial risk, not an assertion that Python constructs every possible class or that each arrangement is semantically unique.

A cooperative chain with k participants and one `super()` delegation each performs k participant calls plus a terminal call. If each contributes constant application work, the application call count grows linearly with k. If each participant performs a full n-item transformation, work may be O(kn) and temporary allocation depends on the individual operation. Actual MRO construction, lookup caches, call overhead and object layouts are implementation-specific; do not infer them from an abstract call count. Multiple inheritance does not create a separate base instance for each ancestor. It can add behavior and state but is not by itself an optimization.

```python
class End:
    def visit(self, trace):
        trace.append("end")

class A(End):
    def visit(self, trace):
        trace.append("A")
        super().visit(trace)

class B(End):
    def visit(self, trace):
        trace.append("B")
        super().visit(trace)

class Both(A, B):
    pass

for cls, expected in ((End, ["end"]), (A, ["A", "end"]),
                      (Both, ["A", "B", "end"])):
    trace = []
    cls().visit(trace)
    assert trace == expected
    print(cls.__name__, len(trace))
```

Expected output:

```text
End 1
A 2
Both 3
```

This verifies only the application events for three controlled hierarchies. It is not a timing experiment. Do not confuse the trace list's storage with the object's instance memory or CPython's internal method cache. For larger performance work, profile the real workload in M21. Slot layout restrictions, including multiple nonempty slotted layouts, belong to 13.12; do not add `__slots__` to a hierarchy just to address a speculative memory problem.

### 8.2 Industry transfer without overengineering

| Context | Reasonable small capability | Prefer explicit collaborators when… |
|---|---|---|
| Backend/library components | Stable display or formatting hook | Request policies, authentication or authorization vary independently. |
| Data engineering | Canonical display of validated record IDs | Parsers, storage or validation policies depend on data source and schema. |
| ML and MLOps | Local metadata formatting for model/run records | Evaluation logic, feature transformation, model loading or resource ownership changes separately. |
| Generative AI and agent engineering | Pure offline formatting of structured tool/run metadata | Provider selection, retries, credentials, tool permissions or safety policies are configured per request. |
| DevOps and platform engineering | Framework-supported diagnostic hook with clear effect contract | Observability sinks, rate limits and lifecycle policies require explicit dependencies and bounded resources. |
| DSA | Reuse a narrow display operation on a custom collection | The algorithm requires a different representation or cost model; use an explicit abstraction. |

These are design examples, not claims about a named framework's internal implementation. A security decision must not be accidentally bypassable by moving a base class in a list. Keep authentication, authorization, policy checks and external resource acquisition explicit at the application boundary. Mixin state is ordinary Python state and is not process isolation. Never execute untrusted extensions just because they match a host protocol. No production deployment or paid API is required for this lesson.

### 8.3 Decision record example

Context: two display policies need to be selectable in an offline evaluator. Decision: use `ComposedFormatter` as the application implementation, retaining the mixin variant as a learning comparison. Alternatives: duplicate two small functions, use a strategy collaborator, or retain the anchored cooperative mixins. Rationale: policy order is explicit and per-instance selection is straightforward; the public behavior is already covered by common tests. Consequences: a tuple and a loop are added; the class hierarchy no longer supplies extension hooks automatically. Reconsider if an established framework requires inheritance hooks and demonstrates compatibility. Evidence: boundary tests, policy-specific outputs, unchanged failure behavior, no real I/O. This is an instructional ADR, not a previously approved architecture standard.

## 9. Systematic debugging and design review

### 9.1 A reproducible investigation procedure

When a mixed-in method behaves unexpectedly, reproduce the smallest synthetic case before editing the hierarchy. Record the actual `type(obj)`, `type(obj).__mro__`, the relevant class dictionaries and the known instance state. Check whether the first matching entry is a data descriptor, ordinary method or plain attribute. `vars` is suitable for these ordinary classes, but slotted objects may not have an instance dictionary. Avoid printing entire instance dictionaries in real systems because they can contain confidential values. Trace the chosen method and its next delegation, inspect signatures, distinguish failure in initialization from failure in method use, then write a test that captures the expected contract. Change one cause at a time. Rerun all tests and explicitly compare before/after behavior.

```python
import inspect

class First:
    def label(self):
        return "first"

class Second:
    def label(self):
        return "second"

class Host(First, Second):
    pass

host = Host()
owner = next(cls for cls in type(host).__mro__ if "label" in vars(cls))
print(owner.__name__)
print(inspect.getattr_static(host, "label") is vars(First)["label"])
print(host.label.__self__ is host)
```

Expected output:

```text
First
True
True
```

The `owner` search finds the first class defining the name, not necessarily the final effective attribute for every object. An instance attribute may shadow a non-data descriptor; custom lookup hooks can change ordinary behavior. `inspect.getattr_static` is useful for inspecting many attributes without executing normal descriptor access, but can return a descriptor rather than its resolved value and has limitations with dynamic attributes. For full descriptor analysis return to 13.11. Do not rely on introspection as a security boundary, and do not invoke a property merely to discover its owner if it may have effects.

### 9.2 Symptom-to-cause table

| Symptom | Likely cause | Evidence to collect | Corrective direction |
|---|---|---|---|
| Class creation fails | Contradictory C3 precedence or incompatible bases | Class definition and TypeError | Simplify hierarchy; avoid arbitrary reordering. |
| Wrong label or policy | Same-name method collision | MRO and first defining class | Distinct names, intentional hook or delegation. |
| Missing field | Hidden host assumption or skipped initializer | Constructor trace and state | Declare requirement; initialize in a known owner. |
| One request sees another's data | Mutable class attribute or shared dependency | Two-instance identity/behavior test | Allocate per-instance state or explicitly scope shared collaborator. |
| TypeError at call | Incompatible override or keyword forwarding | Method signature and test inputs | Unify contract and reject unexpected arguments. |
| AttributeError on assignment | Data descriptor or read-only property | First class entry and initialization path | Respect managed interface; rename or redesign ownership. |
| Duplicate side effect | Direct base calls or repeated delegation | Instrument actual calls | Cooperate once, or move behavior to a single explicit owner. |
| No exception but wrong domain result | Semantic contract violation | Independent oracle and boundaries | Fix units, conditions or effects; strengthen contract tests. |
| Exception disappears | Wrapper swallows failure | Negative test and traceback | Catch only specified errors and preserve propagation. |

### 9.3 Before-and-after refactoring

The following complete example preserves the documented short formatting behavior while avoiding an unrelated inheritance hierarchy. It uses a pure helper as the first, smallest alternative. This refactor does change nominal inheritance; if callers depend on `isinstance`, subclass extension points, pickling paths or introspection, that would be a compatibility concern requiring a separate migration. Only the output behavior is promised here.

```python
class BadLabelMixin:
    def label(self):
        return f"item:{self.sku}"

class Before(BadLabelMixin):
    def __init__(self, sku):
        self.sku = sku

def label_for(sku: str) -> str:
    return f"item:{sku}"

class After:
    def __init__(self, sku: str) -> None:
        self.sku = sku
    def label(self) -> str:
        return label_for(self.sku)

for sku, expected in (("A", "item:A"), ("B-2", "item:B-2")):
    assert Before(sku).label() == expected
    assert After(sku).label() == expected
print("documented labels preserved")
print(isinstance(After("A"), BadLabelMixin))
```

Expected output:

```text
documented labels preserved
False
```

The tiny example deliberately assumes trusted strings; for external identifiers use the validated contract in lab A. The last result is the nominal compatibility change. Do not call a refactor behavior-preserving until you have identified all supported observations, not just the two successful examples. Tests should check public outcomes rather than freeze private attributes unnecessarily; test MRO when order is itself part of a supported extension contract.

## 10. Independent programming exercises

All exercises use a local Python 3.13 standard-library environment, bounded synthetic data, no untrusted code and no external resources. They are intentionally unsolved. Use `unittest`, annotations for public contracts, and the approved checker if available. Each exercise requires an independent expected result before running, a class/object diagram, normal and negative cases, one controlled defect and full-suite restoration. Record environment, commands, expected/actual results, and an explanation. If the checker is unavailable, record the static part as pending. Never suppress a diagnostic solely to obtain a passing result.

### Exercise 1 — Focused unit label capability (beginner–intermediate)

**Goal:** extract a label capability for two unrelated record classes using an explicit host contract. Implement `UnitLabelMixin.label()` returning `<unit>:<name>` for hosts `TemperatureReading` and `LatencyReading`; their units are `C` and `ms` respectively. Names must be nonempty ASCII alphanumeric strings of length 1–12; reject wrong type with TypeError and invalid text with ValueError. Preserve the original name; no case normalization. The label must be pure and must not access numeric reading data. Define whether the units are class-level constants or read-only properties and justify it. Test `TemperatureReading("A") → "C:A"` and `LatencyReading("B2") → "ms:B2"`, empty, 12/13 characters, punctuation and missing host requirement. Do not add a second base just to share a field. Hints: list required names; choose a documented or abstract property contract; test two hosts before introducing a base. Deliver a runnable implementation, at least six meaningful test cases, one missing-host counterexample, and a short comparison with a function. Acceptance: correct results, rejected invalid inputs, unchanged host state after label calls and an independent explanation of ownership.

### Exercise 2 — Collision investigation (intermediate)

**Goal:** diagnose same-name methods and attribute conflicts. Create `CompactMixin` and `FullMixin`, each defining `render()` and reading a host field named `prefix`. The compact contract returns `prefix + id`; the full contract returns `prefix + "record=" + id`. Give the bases deliberately different prefix strings, each at most four characters; ID is a trusted two-character ASCII synthetic string. Make two hosts with reversed base order and predict each MRO and result. Demonstrate a normal instance assignment overriding a plain prefix; then introduce a read-only property on one base and reason about whether it is the first matching entry. Do not rely on exception message text. Refactor to separate `render_compact()` and `render_full()` with explicit prefix ownership. Hints: trace receiver, class entry and descriptor status independently; create one test per policy; avoid monkey-patching a production class. Deliver before/after code, traces, expected failures and a regression test for both original supported outputs. Acceptance: both variants are explained and new names remove unintended collisions; disclose the API change and migration needs rather than claiming identical interfaces.

### Exercise 3 — Cooperative initialization repair (intermediate–advanced)

**Goal:** repair a diamond where two branches consume an option named `size`. Design a common root, `BatchOptionsMixin` and `QueueOptionsMixin`, and a concrete host. Each option must be an integer excluding bool, in 1–32. First reproduce the conflicting keyword problem in a disposable script. Then implement distinct keyword ownership, forwarding, terminal rejection of unexpected keywords and no duplicate root calls. Do not introduce resources or publish partial objects. Record actual root calls using a test-only counter, not a mutable global or merely a final state value. Test both 1 and 32, values 0, 33 and True, unexpected keyword, both base orders where intentionally supported, and two instances with independent state. Hints: calculate C3; have each participant consume only its own keyword; terminal rejects leftovers; avoid explicit direct base calls. Deliver code, a class diagram, initialization trace, and tests demonstrating once-only behavior and invalid-input rejection. Acceptance: valid options preserved, invalid construction fails, root called once on success, no shared mutable state, documented failure semantics.

### Exercise 4 — Replace a mixed-in transformation pipeline (advanced)

**Goal:** preserve a specific policy's behavior while removing unnecessary inheritance. Build a two-stage transformation using a cooperative hook (e.g. normalize ASCII letters to lowercase and reject any result containing a space). Public input is a plain string of length 0–32, with non-ASCII rejected explicitly; decide whether surrounding spaces are stripped before validation and write the contract. Implement a composed version with a fixed ordered tuple of two trusted functions. Specify exact accepted examples, e.g. `" A "` accepted as `"a"` only under a trim-then-check policy; `"A B"` always rejected. Treat empty input consistently and record the decision. Write the same contract tests for both implementations; compare error categories, outputs, invocation order, failure propagation and unchanged configuration. Hints: separate public validation from transformations; test independent expected values rather than only equivalence; avoid dynamically executing user input. Deliver code, at least eight test cases, a before/after dependency diagram and an ADR. Acceptance: no hidden collaborator requirements, no weakened tests, explicit nominal compatibility limitation, no real I/O. Complexity discussion: for bounded n and fixed step count, explain cost in terms of scans and temporary strings, not invented benchmarks.

## 11. Integrated mini-application — local evaluation display policy

**Purpose:** integrate validated objects, a focused capability, deliberate policy composition, testability and design review. **Difficulty:** advanced within Module 13. This is an independent exercise inside the lesson, not a new project directory or replacement for `Projects/01-custom-collection-and-equality-contract.md`.

### 11.1 Scenario and architecture

Build a tiny offline presentation component for synthetic evaluation summaries. A dataset record and an evaluation record each expose a canonical ID, a record kind and a numeric metric. The display layer formats an identifier and a short title according to the selected trim-first or limit-first policy. Do not implement model inference, file persistence, real user data or deployment. All objects and input fixtures are local and bounded.

```text
trusted synthetic input → validation / record model
                                  │
                                  ▼
                      label capability or pure formatter
                                  │
            configured display service → selected title policy
                                  │
                                  ▼
                        immutable tuple of display strings
```

Define a public record contract (readable ID, kind, metric); decide whether a label mixin or standalone helper is simpler and justify it. Use a small explicit display service containing a policy collaborator rather than inheriting unrelated domain classes. Keep the policy selection fixed during an operation. A display operation must not modify the input records. Do not accept arbitrary user-provided code as a policy. For scope, use at most 32 records per batch; accept an already materialized list or tuple and reject oversize input before iterating. A list can already occupy memory before validation, so this cap is not an upstream memory guarantee. Titles are raw strings of at most 128 code points and final titles at most eight. Use lab A's canonical ID and metric rules. Duplicate record IDs are allowed only if your contract explicitly permits them; choose and document a rule (recommended for this exercise: reject duplicates within the supplied batch). No actual external resource cleanup is necessary.

### 11.2 Suggested implementation sequence and acceptance tests

1. Write a requirements table including error types and duplicate policy; draw the domain and collaborator relationship.
2. Implement validated models with two hosts and a pure label mechanism; test boundary values and no shared state.
3. Implement the policy collaborator with known order; test expected results and raw rejection before formatting.
4. Implement batch display returning a tuple of strings `item:<ID>|<title>`. Construct local results and return only on full success; do not emit partial output on error. Treat these strings as display-only, not a reversible serialization format: a title may contain the separator `|`. If a downstream parser is required, define a separate structured representation and escaping contract.
5. Verify repeated calls, invalid input, unchanged data, duplicate policy and failure propagation. Review architecture; remove an unnecessary mixin if one was introduced.
6. Document a reproducible command, the exact inputs, expected/actual output, checker results if available, and the design decision.

| ID | Synthetic fixture / condition | Expected behavior |
|---|---|---|
| DISP-01 | ID `a`, title `  ABCDEFGH  `, trim-first | `("item:A|ABCDEFGH",)` |
| DISP-02 | Same padded title, limit-first | ValueError; no returned partial batch |
| DISP-03 | ID `b`, title `ok`, both policies | `("item:B|ok",)` |
| DISP-04 | Empty list | Empty tuple |
| DISP-05 | 32 distinct records with valid titles | 32 ordered strings |
| DISP-06 | 33 records | Reject before formatting |
| DISP-07 | Wrong type or invalid ID/title/metric | Documented error category; no mutation |
| DISP-08 | Duplicate ID | Documented chosen policy, independently tested |
| DISP-09 | Second record invalid | No partial output; original records unchanged |
| DISP-10 | Two display services with distinct policies | Results follow each independent configuration |

Deliver a temporary source script and test script, a small usage note, architecture decision, and evidence. Do not create permanent extra folders in the curriculum tree. For b ≤ 32 records and bounded title/ID lengths, the work is proportional to b under constant-time ID/metric validation at fixed limits; duplicate detection with a set typically has expected constant-time membership per item under normal hash assumptions, or a simple list scan is quadratic. State your actual choice. The materialized result costs O(b) entries, plus strings; do not claim streaming or constant total memory. The exercise succeeds only if you can explain and modify the implementation independently. It prepares you for the module's custom collection and equality contract project, without requiring that project to be complete here.

## 12. Knowledge assessment

Answer without running code or consulting AI. Then verify answers using small controlled experiments. No complete answer key is included; discuss your attempts before remediation.

1. Is a mixin a special Python runtime construct? Explain its design role.
2. Why does `Item(LabelMixin)` not create a second LabelMixin instance?
3. What is a host contract, and why is naming an attribute insufficient?
4. When is a pure function simpler than a mixin?
5. When does composition allow policies to vary more independently?
6. Calculate the MRO of `First(ShortLabelMixin, DetailedLabelMixin)` and its reversed variant.
7. Why does membership in both bases not guarantee both methods execute?
8. In the diamond `Combined(A, B)`, both inherit `End`. Why may `super()` in A find B?
9. Explain the difference between a valid MRO and a valid behavioral contract.
10. What is the cause of the contradictory `XY`/`YX` hierarchy?
11. Why can a class-level mutable list leak state across different host subclasses?
12. Explain why the two timeout methods in §4.2 return the same attribute but represent different units.
13. Why does a later data descriptor not always override an earlier ordinary class entry?
14. What happens when a read-only property collides with initialization assignment?
15. Which failures can an abstract property prevent, and which remain possible?
16. Explain how a static Protocol differs from runtime behavior verification.
17. What happens when a child overrides `__init__` without calling a required base initializer?
18. Why is consuming the same keyword in two cooperative initializers a problem?
19. Why does a successful MRO calculation not prove a root initializer runs once?
20. Trace `"  ABCDEFGH  "` through both lab B policies. Where does failure occur?
21. Why is testing both implementations against a shared helper insufficient by itself?
22. What compatibility changes when replacing an inherited method with delegation?
23. Explain why the operation-count experiment is not a wall-clock benchmark.
24. Give one example of a mixin you would reject in an AI service and justify a safer design.

## 13. Mastery verification and reproducible completion evidence

A lesson is not mastered because the supplied code runs. Complete each independent criterion and record evidence; if a critical criterion fails, revisit the owning section, repair, and rerun all tests. These are proposed lesson-specific thresholds, not previously approved shared gate rules. A stage completion gate may impose additional requirements.

| Gate | Demonstrable outcome | Evidence / remediation |
|---|---|---|
| G1 — conceptual | Explain mixin, host, capability, composition and substitution without notes | Answer questions 1–5 and 9; revisit §§2–3 if incomplete. |
| G2 — execution tracing | Predict both collision orders and a diamond cooperative chain, then match `__mro__` and actual trace | Diagram, predicted and actual outputs; revisit 13.09 if mismatch. |
| G3 — contract design | Implement a narrow capability on two hosts and detect an unsuitable host | Exercise 1 or equivalent independent implementation; tests for invalid input and isolation. |
| G4 — conflict diagnosis | Independently reproduce method, attribute and initialization problems and explain causes | Exercises 2–3; before/after traces and unweakened regression tests. |
| G5 — architecture | Replace order-sensitive inheritance with explicit composition and defend the choice | Exercise 4 ADR and same-policy tests, compatibility limits. |
| G6 — practical integration | Implement the mini-application and satisfy DISP-01–10 with safe bounded execution | Code, full test results, failure recovery, no partial output and no untrusted code. |
| G7 — independent defense | Without AI, implement a variant, introduce and repair a defect, explain all changes and evaluate type-checker status | Recorded diff, failing then passing full suite, explanation and static evidence or explicit pending status. |

### 13.1 Evidence record

Use the approved completion-evidence template when it is available. Until then record, at minimum: lesson ID; date; Python version and implementation; OS; dependency/checker version or unavailable; script names and commands; expected and actual outputs; test names and pass/fail counts; mutation and restoration evidence; known limitations; your ADR; and your independent explanation. Separate observed results from predicted results and learner-generated evidence from the author's demonstrations. Do not mark a missing checker or unattempted exercise as passed. Do not include credentials, full environment dumps or private data.

### 13.2 Independent review of AI-generated code

Before accepting a suggested mixin, write the host contract and a negative test yourself. Identify which method is selected and which fields it reads or mutates; predict behavior on two hosts. Inspect the proposed diff for altered base ordering, duplicated initializer calls, class-level lists, broadened exception catches, deleted tests and unsupported casts or ignores. Run the unchanged tests and add a held-out boundary case that was not supplied to the generator. Intentionally introduce a small defect in your local copy to make sure the test detects it. Restore the correct implementation and run the complete suite again. If the change is not explainable without the tool, do not treat it as independently verified. Never run an agent's shell commands or suggested package installation without understanding and authorizing the effects. No external access is necessary for this exercise.

## 14. Summary and handoff

A mixin is ordinary inheritance used for focused behavior. It shares the host receiver and participates in the same MRO as other bases. The first matching class entry, descriptor semantics and the actual method body determine what runs. `super()` enables cooperation only when participants deliberately honor compatible contracts. Class-level mutation, hidden host attributes, conflicting names, skipped initialization, duplicate forwarding and ambiguous behavioral guarantees can make convenient reuse fragile. Prefer a function when explicit inputs suffice, or composition when policies and dependencies vary independently. Validate the actual contracts with multiple hosts, order-sensitive cases, failure behavior and tests that detect real defects.

Revisit `11-descriptors-and-attribute-lookup-order.md` now that MRO and mixin interactions are understood. The next scheduled topic is `SC05-Memory-Layout-Copying-and-Object-Lifecycle/12-slots-and-memory-layout.md` (61/69, 12/20). It examines attribute storage and inheritance-related layout constraints, not another way of enforcing security or automatic immutability. Complete the independent evidence above before treating this lesson as mastered.
