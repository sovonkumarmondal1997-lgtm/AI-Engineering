# Properties and computed attributes

**Lesson:** 13.06 · Category position 57/69 · Module position 08/20  
**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**Subcategory:** `SC03-Properties-Descriptors-and-Attribute-Lookup/`  
**File:** `06-properties-and-computed-attributes.md`  
**Baseline:** Python 3.13, standard library, synchronous execution  
**Suggested study time:** 4–6 hours, plus independent implementation and remediation.

## 1. Purpose, prerequisites and learning outcomes

Imagine a model-evaluation component that stores the number of correct predictions and the total number of predictions. Other components need the accuracy. If you store all three values separately, every update to either count must also update accuracy. Forgetting that step creates contradictory state. A second problem arises when a caller changes a count to a negative value. How can your object expose a convenient attribute while controlling changes to it?

A Python **property** is a managed attribute. It makes ordinary attribute syntax such as `report.accuracy` or `settings.batch_size = 32` invoke code defined by the class. The code can calculate a value, enforce a constraint, or adapt an existing representation. The key engineering goal is to make an object's public interface reliable without exposing implementation details unnecessarily. This is not a requirement to turn every attribute into a property.

This lesson extends Module 10's class and invariant design and Module 12's decorator knowledge. It prepares you for descriptor lookup in lesson 13.11 and for the custom collection and equality project. It also supports validated configuration models, derived metrics, feature metadata and library APIs in later engineering categories. It does not teach a real model, ORM, distributed cache, GPU allocator or network service.

By the end, you should be able to:

- Explain ordinary attributes, managed attributes, backing fields, computed values, and the `property` object from first principles.
- Implement getter-only, read-write and deletable properties using decorators or the explicit constructor, and trace their behavior for reads, writes and deletion.
- Preserve invariants during initialization, mutation and multi-field updates; distinguish type errors from invalid values.
- Explain the limits of read-only properties, backing-field conventions, annotations and property-based access control.
- Refactor a public attribute into a property while assessing behavioral compatibility and alternative interfaces.
- Compare a normal property, `cached_property`, stored field and explicit method in terms of correctness, state ownership, cost and side effects.
- Design, test, debug and independently defend a small managed-attribute class with predictable public behavior.

### 1.1 Admission diagnostic

| Prerequisite | Quick diagnostic (without AI) | Remediation |
|---|---|---|
| M02 variables, references, mutability | Draw two references to the same list; predict mutation through one. | Revisit identity, aliasing and mutable data. |
| M04 functions | Define a function taking two integers, returning their product. Explain parameter vs return value. | Revisit argument binding and functions. |
| M06 validation and exceptions | Reject a negative integer using `ValueError`; reject a string using `TypeError`. | Review explicit validation and tracebacks. |
| M10.02–05 | Write a class that stores width; explain `self`, instance fields and why `_width` is a convention. | Review initialization, attributes and invariants. |
| M10.07, 13.01 | Explain why an initializer may leave invalid partial state if it publishes an object too early. | Review construction and inheritance. |
| M11.01, 11.09 | Explain why a parameter annotated `int` can still receive a string at runtime. | Review runtime validation. |
| M12.04 | Expand `@decorator` into ordinary assignment. | Review decorator timing. |
| M13.02, 13.08 | Explain why mutable equality state should not be hash-dependent; recognize an abstract property. | Review equality/hash and abstract classes. |
| M09 tests | Write a test for a fixed result and a test for an expected exception. | Review independent test oracles. |

The required foundation is M10 attributes and invariants. Other rows are useful bridges, not requirements to master future mechanisms before beginning. Remediate gaps; do not infer mastery because a file exists. Full descriptor lookup, MRO calculation, metaclasses, slots implementation and concurrency are handled in their designated lessons.

### 1.2 How to study and run examples

Use a supported patch release of Python 3.13. Check `python --version` (use `python3` or the appropriate interpreter command on your OS). Work in a disposable directory outside the original curriculum tree. If isolation is needed, run `python -m venv .venv` there and activate it using the OS-specific steps from M08. Only the standard library is required. Save each fenced Python block independently as a temporary `.py` script and run `python filename.py` using its actual filename. For the two guided labs, each block contains its own class and `unittest` tests; no earlier file is imported. Run without `-O` because demonstrations may use assertions. The actual validation code uses explicit conditions and exceptions.

Predict each outcome before execution. Draw the object's state, trace the property call, then compare expected and actual values. Change one condition, predict the defect, test it, and restore the original. Finally, write a fresh solution to an independent exercise without AI. If an optional checker is installed, run it separately as described in §14; otherwise document the limitation. Never install an arbitrary package just because a generated example suggests it.

All inputs are small synthetic values. No credentials, private data, network, elevated permissions or persistent resources are needed. Stop unexpected long-running scripts, especially a recursion defect; do not raise recursion limits. Remove your temporary scripts only after preserving the necessary evidence.

## 2. Attributes and derived state from first principles

### 2.1 Terminology and mental model

| Term | Meaning | Example |
|---|---|---|
| Attribute | A named value accessible on an object | `r.width` |
| Instance field | Data associated with an individual instance | `r._width` |
| Managed attribute | Attribute whose access is mediated by code | `r.width` with a setter |
| Getter | Function called to obtain an attribute value | `return self._width` |
| Setter | Function called to handle assignment | Validate and store a new width |
| Deleter | Function called to handle deletion | Clear an optional label |
| Backing field | Internal storage used by an accessor | `_width` |
| Computed attribute | Value derived from other state at access time | `r.area` |
| Invariant | Condition required of every valid externally observable object state | width and height are positive |
| Public interface | Supported operations and their contracts | read or assign `width`, read `area` |
| Descriptor | Class-level object that participates in attribute-access behavior | a `property` instance |

A plain instance attribute stores a reference to a value. A managed attribute need not store its own value at all: it may calculate one from other fields or translate a public value into a different representation. A property is one concrete implementation of a descriptor, not a synonym for every descriptor.

An analogy: a bank statement can show a balance computed from transactions; the displayed figure is not necessarily a separate authoritative field. If the figure can be edited independently of transactions, it stops representing the account. The analogy is about consistency, not about implementing banking systems with properties.

### 2.2 The duplicated-state defect

**Block 1 — Demonstration: a stale stored area versus computed area.**

```python
class StoredRectangle:
    def __init__(self, width: int, height: int) -> None:
        self.width = width
        self.height = height
        self.area = width * height

class ComputedRectangle:
    def __init__(self, width: int, height: int) -> None:
        self.width = width
        self.height = height

    @property
    def area(self) -> int:
        return self.width * self.height

old = StoredRectangle(2, 3)
new = ComputedRectangle(2, 3)
old.width = 4
new.width = 4
print(old.area, new.area)
assert old.area == 6 and new.area == 12
```

Expected output:

```text
6 12
```

The first class stores `area` at initialization; later width assignment does not update it. The second performs multiplication whenever `area` is read. This solves stale derived state for the example, but neither class validates dimensions yet. A property is not automatically a validator. In §7 we make both dimensions managed.

Trace `new`:

```text
Instance fields at creation       After width = 4
width  -> 2                       width  -> 4
height -> 3                       height -> 3

Class: ComputedRectangle.area -> property(getter)
new.area -> read width and height -> multiply -> return 12
```

The class stores the property object; the getter runs with the particular instance. There is no `area` field in this instance's dictionary. Another instance has its own dimensions but uses the same getter. Computing rather than storing is a design choice: it avoids invalidation bookkeeping at the cost of repeated work.

### 2.3 Choosing the authoritative state

Suppose an evaluation result stores `correct`, `total`, and `accuracy`. Decide which values are inputs and which are outputs. A natural invariant is `0 <= correct <= total`, and a ratio may be undefined when total is zero. The ratio is derived, so one choice is to return `None` for an empty evaluation. Another is to reject an empty evaluation altogether. Both can be defensible; never silently mix them or divide by zero. The contract must define the empty case before coding.

A general rule: if multiple pieces of data always have a mathematical relationship, prefer one source of truth unless measurement or a domain requirement justifies redundant state. If redundancy is necessary, define when the data refreshes, who owns the invalidation, and what callers observe in the meantime.

## 3. The property mechanism: syntax and execution

### 3.1 A read-only property

**Block 2 — Demonstration: getter and class-level inspection.**

```python
class Run:
    def __init__(self, run_id: str) -> None:
        self._run_id = run_id

    @property
    def run_id(self) -> str:
        """Identifier assigned when the run is created."""
        return self._run_id

r = Run("run-01")
print(r.run_id)
print(isinstance(Run.run_id, property))
print(Run.run_id.fset is None)
try:
    setattr(r, "run_id", "run-02")
except AttributeError:
    print("assignment rejected")
else:
    raise AssertionError("read-only contract violated")
```

Expected output:

```text
run-01
True
True
assignment rejected
```

`@property` consumes a function and returns a `property` object which is bound to the function's name in the class namespace. The getter is not executed at class definition time. Reading `r.run_id` normally invokes it; reading `Run.run_id` accesses the descriptor itself for ordinary class lookup. The latter is useful when inspecting a class contract without constructing or executing the getter. The `fget`, `fset` and `fdel` attributes refer to the configured accessors or `None`. A property can have a docstring; if no explicit documentation is supplied it normally derives from the getter's docstring. Use that to document units, mutation rules or error conditions.

Note the syntax: `r.run_id` is a value, not a bound getter method. Calling `r.run_id()` would attempt to call that value, which in this example is a string and therefore raises `TypeError`. A property may return a callable in a different design, so parentheses are not universally invalid; they invoke the returned value rather than selecting the getter.

### 3.2 Explicit `property()` construction

The built-in API is `property(fget=None, fset=None, fdel=None, doc=None)`. Arguments are accessor functions or `None`, with documentation optional. It returns a property descriptor to bind as a class attribute.

**Block 3 — Demonstration: equivalent explicit construction with accessors.**

```python
class Setting:
    def __init__(self, value: int) -> None:
        self._value = value

    def get_value(self) -> int:
        return self._value

    def set_value(self, value: int) -> None:
        self._value = value

    value = property(get_value, set_value, doc="A local numeric setting.")

s = Setting(3)
print(s.value)
s.value = 7
print(s.value)
assert Setting.value.fget is Setting.get_value
assert Setting.value.fset is Setting.set_value
```

Expected output:

```text
3
7
```

The explicit form is useful for understanding decorator expansion. It exposes the accessor method names as ordinary methods too, unlike the usual decorated form. This demonstration deliberately omits runtime validation to isolate the syntax. In a real validated setting, the setter or a shared validator would enforce the contract.

### 3.3 Getter, setter and deleter decorators

At class definition time, `@property` builds the first property. `@width.setter` then creates a replacement property with the setter installed while preserving its other configured accessors. Bind the result to the same public name. `@width.deleter` and `@width.getter` work in the same replacement style for their respective components. The original descriptor is not edited in place by these methods.

A common conceptual expansion is:

```text
Define getter function -> width = property(getter)
Define setter function -> width = width.setter(setter)
Define deleter function -> width = width.deleter(deleter)
```

The getter takes `self` and returns the public value. The setter takes `self` and one new value. The deleter takes `self`. Setters and deleters conventionally return `None`; assignment and deletion do not use an accessor's return value. Returning the validated value alone does not store it. Perform the intended state change explicitly.

**Block 4 — Demonstration: accessor replacement and assignment dispatch.**

```python
class Meter:
    def __init__(self) -> None:
        self._reading = 0

    @property
    def reading(self) -> int:
        print("get")
        return self._reading

    @reading.setter
    def reading(self, value: int) -> None:
        print("set")
        self._reading = value

    @reading.deleter
    def reading(self) -> None:
        print("delete")
        self._reading = 0

m = Meter()
m.reading = 5
print(m.reading)
del m.reading
print(m.reading)
p = Meter.reading
q = p.setter(lambda instance, value: None)
print(p is q, p.fget is q.fget)
```

Expected output:

```text
set
get
5
delete
get
0
False True
```

The deleter resets the backing field; it does not remove the descriptor from the class. The replacement `q` is deliberately not installed, so the original class keeps its real setter. The printed messages are instructional traces, not a recommended production logging policy. Avoid I/O in property accessors unless the API explicitly justifies it.

### 3.4 What actually happens during access?

For ordinary instances using standard lookup behavior, think of a property as a class-level handler for a name. It is a data descriptor, even if it only has a getter. Attribute access does not simply search the instance dictionary first and return any matching key.

```text
Read:    obj.width       -> property getter(obj)        -> public value
Write:   obj.width = 8   -> property setter(obj, 8)     -> update backing state
Delete:  del obj.width   -> property deleter(obj)       -> defined effect
```

If the relevant accessor is absent, ordinary access of that kind raises `AttributeError`. A setter does not automatically invoke the getter, nor does a getter automatically invoke the setter. An augmented assignment such as `obj.width += 1` is different: it obtains the current value, performs the operation, and assigns the result back, so both getter and setter participate. A mutable returned value can be modified in place before assignment; failed assignment is not a general rollback of those mutations. The internal descriptor protocol and full class/instance precedence are the focus of 13.11. Here we use the documented observable behavior, not a claim about CPython bytecode or memory allocation.

**Block 5 — Demonstration: a getter-only property takes precedence over an instance dictionary entry.**

```python
class Example:
    @property
    def value(self) -> int:
        return 10

e = Example()
vars(e)["value"] = 99  # controlled lookup experiment, not an application pattern
print(vars(e)["value"], e.value)
try:
    delattr(e, "value")
except AttributeError:
    print("deletion rejected")
else:
    raise AssertionError("missing deleter did not reject deletion")
```

Expected output:

```text
99 10
deletion rejected
```

The dictionary and property coexist, but normal property access wins. This demonstrates precedence only; it does not imply every descriptor is handled this way. The `cached_property` example in §6 shows an important contrasting behavior. Avoid direct dictionary mutation in real object APIs.

## 4. Validation and invariants through managed attributes

### 4.1 Define the contract before writing the setter

Consider a rectangle with integer dimensions. For this lesson choose a simplified domain: both dimensions are exact built-in integers between 1 and 10,000 inclusive. Negative values, zero, out-of-range integers, Boolean values, strings and floats are invalid. Python's `bool` is a subclass of `int`; `isinstance(True, int)` returns `True`, so a deliberate exact-type policy rejects it. This is a design decision, not a requirement for every numeric application. A real geometry library may support decimal or floating-point dimensions and different units.

A **precondition** specifies what a caller must supply. A **postcondition** describes what should be true after successful completion. An **invariant** describes legal object state. A failure contract specifies the error and what state must remain unchanged. For a setter, validate the new value before updating the backing field. When a change touches multiple fields, validate the entire proposed state before committing any of it under the stated synchronous contract.

| Operation | Precondition | Success | Failure |
|---|---|---|---|
| Construct rectangle | both dimensions meet contract | valid instance | `TypeError` or `ValueError` |
| Assign width | accepted dimension | width changes, height unchanged | old state preserved |
| Read area | valid instance | width × height | no hidden I/O |
| Assign area | unsupported | none | `AttributeError` |

A setter's annotations help a checker understand legal calls; they are not a substitute for the checks that reject runtime values. Use a validation helper to centralize the rule and apply it wherever necessary, including construction.

### 4.2 Backing fields and recursion

A common bug is assigning `self.width = value` inside the `width` setter. This triggers the same setter again. The getter has the corresponding mistake if it returns `self.width` inside itself. Under ordinary Python execution such unbounded recursion eventually fails. The fix is not increasing the recursion limit. Use a distinct storage name or compute from other attributes.

**Block 6 — Demonstration: a bounded recursion diagnosis and repair.**

```python
class Broken:
    @property
    def width(self) -> int:
        return self._width

    @width.setter
    def width(self, value: int) -> None:
        # Stop before actual unbounded recursion: this is a diagnostic guard.
        if getattr(self, "_entered", False):
            raise RuntimeError("setter re-entered")
        self._entered = True
        try:
            self.width = value  # incorrect: re-enters the setter
        finally:
            self._entered = False

class Fixed:
    @property
    def width(self) -> int:
        return self._width

    @width.setter
    def width(self, value: int) -> None:
        self._width = value

try:
    Broken().width = 3
except RuntimeError as exc:
    print(str(exc))
else:
    raise AssertionError("expected the diagnostic guard")
f = Fixed()
f.width = 3
print(f.width)
```

Expected output:

```text
setter re-entered
3
```

The artificial guard stops the second entry and is only for teaching. `Fixed` corrects recursion but does not yet establish constructor or validation requirements. In a production class, initialize backing fields before publishing a usable instance and cover both initial and subsequent values. A single leading underscore tells other engineers that storage is not public; it does not prevent deliberate direct modification. Name mangling is also not a security boundary.

### 4.3 Constructor validation and subclass behavior

There are two common initialization styles: assign through a setter (`self.width = width`) or invoke a shared validator and write to `_width`. Both can enforce the same domain rule in a simple class. Calling a public overridable property during initialization introduces a risk: a subclass may replace the setter with logic that expects fields the base initializer has not set yet. Writing directly to the backing field without any validation introduces a different risk: a new instance may violate the contract even though later updates are checked.

In the guided rectangle, the constructor uses a module-level validator for both input values before storing either. Setters reuse the same function. This avoids dynamic dispatch through those public setters during base initialization. It is not a claim that subclassing cannot change the class's behavior. Document supported extension points, prefer composition when a specialized policy differs, and verify inherited behavior independently. Full cooperative initialization belongs to 13.09.

### 4.4 Read-only is not immutable

**Block 7 — Demonstration: returning a mutable alias vs a snapshot.**

```python
class UnsafeTags:
    def __init__(self) -> None:
        self._tags = ["baseline"]

    @property
    def tags(self) -> list[str]:
        return self._tags

class SnapshotTags:
    def __init__(self) -> None:
        self._tags = ["baseline"]

    @property
    def tags(self) -> tuple[str, ...]:
        return tuple(self._tags)

bad = UnsafeTags()
bad.tags.append("extra")
print(bad.tags)
good = SnapshotTags()
snapshot = good.tags
snapshot += ("extra",)
print(good.tags, snapshot)
```

Expected output:

```text
['baseline', 'extra']
('baseline',) ('baseline', 'extra')
```

The getter-only property prevents ordinary rebinding of `bad.tags`, but the list returned by it is the same mutable object used internally. That is an alias, not a copy. A tuple of strings is safe from mutation of its elements; a tuple containing mutable lists does not provide deep immutability. Snapshotting a list costs O(n) time and additional space for n references, so decide whether to expose immutable storage, a defensive copy, or an explicit method such as `get_tags_snapshot()`. For large data, an expensive property can mislead callers. Likewise a getter-only `area` changes whenever valid dimensions change: read-only describes the interface, not a promise that the value never changes. Do not use a mutable derived value as a stable hash key; see 13.02.

## 5. Deletion, public-interface evolution and typed contracts

### 5.1 When a deleter is meaningful

Choose deletion semantics only when they represent a useful domain action. An optional label can be cleared by deleting a managed attribute and setting its backing field to `None`. Another API might instead remove the storage and raise `AttributeError` on subsequent reads. These have different contracts. Deleting required fields such as dimensions would make a valid rectangle impossible; reject deletion by leaving the deleter absent. Many teams prefer an explicit method `clear_label()` rather than `del obj.label` for discoverability. Both choices require documentation.

A deleter does not destroy the instance or automatically close resources. Do not use attribute deletion as an implicit file, socket or GPU resource lifecycle. For those use explicit ownership and context-manager contracts from M06/M12.

### 5.2 Refactoring a public attribute

A class can begin with a plain public attribute and introduce a property later without changing ordinary `obj.field` syntax. This is a useful Python design advantage. However, syntax compatibility is only one dimension of compatibility.

**Block 8 — Demonstration: preserve normal reads and writes, but change rejection and storage.**

```python
class OldSettings:
    def __init__(self, workers: int) -> None:
        self.workers = workers

class NewSettings:
    def __init__(self, workers: int) -> None:
        self.workers = workers

    @property
    def workers(self) -> int:
        return self._workers

    @workers.setter
    def workers(self, value: int) -> None:
        if type(value) is not int:
            raise TypeError("workers must be an integer")
        if not 1 <= value <= 16:
            raise ValueError("workers must be between 1 and 16")
        self._workers = value

old = OldSettings(2)
new = NewSettings(2)
old.workers = new.workers = 4
print(old.workers, new.workers)
print(sorted(vars(old)), sorted(vars(new)))
try:
    new.workers = 0
except ValueError:
    print("invalid workers rejected", new.workers)
else:
    raise AssertionError("invalid configuration accepted")
```

Expected output:

```text
4 4
['workers'] ['_workers']
invalid workers rejected 4
```

The legal public usage remains the same. Invalid writes now fail, which is an intentional behavior change, not a pure refactoring of all inputs. Direct inspection of `__dict__`, serialization that uses `vars()`, subclass extensions, deletion behavior and static typing may also change. Audit existing callers and stored data; test valid uses and agree on the new failure policy. A migration may be needed for durable data; detailed serialization is owned by 13.13 and API compatibility policy by M16. The example is a local integer model, not a worker manager or a recommendation to set real process counts.

### 5.3 Interfaces: inheritance and `Protocol` awareness

A derived class can inherit a property, or replace it at the class level. If you define a new property with the same name, you do not automatically inherit the previous setter. You can explicitly extend one accessor using a base descriptor's `.getter`, `.setter` or `.deleter`, but preserving substitutability still requires tests. A client that expects a writable attribute cannot transparently use a read-only replacement.

**Block 9 — Demonstration: abstract and structural read-only interfaces.**

```python
from abc import ABC, abstractmethod
from typing import Protocol

class HasSize(ABC):
    @property
    @abstractmethod
    def size(self) -> int:
        raise NotImplementedError

class FixedSize(HasSize):
    @property
    def size(self) -> int:
        return 4

class SizeView(Protocol):
    @property
    def size(self) -> int: ...

class Record:
    def __init__(self, size: int) -> None:
        self.size = size

def twice_size(obj: SizeView) -> int:
    return obj.size * 2

try:
    HasSize()  # intentionally abstract; runtime-negative demonstration
except TypeError:
    print("abstract class rejected")
else:
    raise AssertionError("abstract contract not enforced")
print(twice_size(FixedSize()), twice_size(Record(3)))
```

Expected output:

```text
abstract class rejected
8 6
```

The decorator order makes `abstractmethod` apply to the getter before `property` wraps it. ABC enforcement stops ordinary construction of the incomplete abstract base; it does not test the numerical result of an implemented getter. The `SizeView` protocol describes readable `size` for a static checker; an implementation can provide a property or an ordinary compatible attribute. It does not grant security or guarantee that the result is valid. A runtime validation policy belongs in the actual data model and at untrusted input boundaries.

A checker may correctly flag the intentional abstract construction line in Block 9. Do not suppress it merely to obtain a clean result; use this as a negative fixture and place the legitimate usage in a separate passing module. The optional checker exercise in §14 uses the guided classes rather than treating all demonstrations as one clean static suite.

## 6. Computation, caching and cost contracts

### 6.1 A property is not automatically cached

A regular computed property invokes its getter each time normal instance access reaches that property. It may return a stored value, compute a new value, or implement its own caching. Python does not automatically memoize the calculation. For a simple bounded calculation like width × height, recomputing is usually easier to reason about than keeping redundant state. The complexity is constant in the number of records and, under the lab's fixed numeric bounds, bounded in integer size too. Unbounded Python integer arithmetic is not universally constant-time in bit length.

For a property that loops over n data points, reading it r times may require Θ(rn) work. A cached result might require Θ(n) for the first computation and typically constant-time retrieval afterwards, under ordinary dictionary-access and fixed-size-result assumptions. It retains extra state and needs an explicit validity policy. An operation count is a stronger teaching demonstration than an unsupported claim that all properties are slow or fast.

### 6.2 `functools.cached_property`

The standard-library `cached_property` decorator (Python 3.8+) calculates a result on first ordinary access when no same-named instance entry exists, stores the result under that name in the instance dictionary, and subsequently returns it through ordinary lookup. Unlike a normal getter-only property, it permits ordinary assignment, and deleting the stored attribute permits computation again on a future read. It requires an instance `__dict__` that is a mutable mapping. A class with slots and no instance dictionary is unsuitable. Full slot behavior is deferred to 13.12.

**Block 10 — Demonstration: deterministic cache hit, stale value, invalidation and assignment.**

```python
from functools import cached_property

class Totals:
    def __init__(self) -> None:
        self.values = [2, 3]
        self.visits = 0

    @cached_property
    def total(self) -> int:
        result = 0
        for item in self.values:
            self.visits += 1
            result += item
        return result

t = Totals()
print(t.total, t.total, t.visits)
t.values.append(4)
print(t.total)  # stale cached value
# Invalidation is explicit; the cache did not track the list mutation.
del t.total
print(t.total, t.visits)
t.total = 99  # allowed at runtime; no validation is added by caching
print(t.total, t.visits)
del t.total
print(t.total, t.visits)
```

Expected output:

```text
5 5 2
5
9 5
99 5
9 8
```

In this experiment the mutation is intentional to show staleness, not a recommended design. The visit counter is instrumentation; real getters should avoid surprising effects. `cached_property` does not discover dependencies, track in-place changes or supply expiration. An effectively immutable snapshot is an appropriate candidate when the calculation is worth caching and users understand the interface. For mutable state you must invalidate on every relevant mutation, or expose an explicit recomputation API. Deleting an absent cached attribute normally raises `AttributeError`, so an invalidation method should account for the absent case when it promises idempotence. Do not confuse the deletion here with a `property` deleter.

In Python 3.12+, `cached_property` no longer uses the former internal lock. Concurrent readers may execute the getter more than once. Do not rely on it for exactly-once initialization, irreversible effects, or synchronization; use a documented concurrency mechanism where required (M19). Per-instance storage can increase dictionary memory overhead. Avoid putting secrets or large retained results into a cache casually. A cache is not a security feature or a resource manager.

### 6.3 Operation-count comparison

**Block 11 — Demonstration: compare repeated scan cost without measuring wall-clock time.**

```python
from functools import cached_property

class Scan:
    def __init__(self, n: int) -> None:
        self._values = tuple(range(n))
        self.direct_visits = 0
        self.cached_visits = 0

    @property
    def direct_total(self) -> int:
        total = 0
        for value in self._values:
            self.direct_visits += 1
            total += value
        return total

    @cached_property
    def cached_total(self) -> int:
        total = 0
        for value in self._values:
            self.cached_visits += 1
            total += value
        return total

for n in (4, 8, 16, 32, 64):
    scan = Scan(n)
    for _ in range(5):
        assert scan.direct_total == scan.cached_total == n * (n - 1) // 2
    print(n, scan.direct_visits, scan.cached_visits)
```

Expected output:

```text
4 20 4
8 40 8
16 80 16
32 160 32
64 320 64
```

The loop verifies equal results independently with the sum formula for 0 through n−1. The count measures visits only, not total interpreter instructions, seconds or bytes. Under a unit-cost visit model for r reads of a stable n-element snapshot, the first implementation performs rn visits; the cached one performs n visits for r ≥ 1 and no invalidations. For r = 0 both perform zero visits after construction. Construction itself costs Θ(n) time/space here; the cached scalar has additional storage cost, which is not directly measured. On real unbounded integers, addition costs also depend on operand magnitude. For an expensive or slow calculation prefer an explicit `compute_total()` method unless the property interface has a well-documented cost expectation. Full performance benchmarking and profiling belong to M21.

### 6.4 Choosing the appropriate interface

| Choice | Appropriate when | Main risk |
|---|---|---|
| Plain field | direct storage; no special behavior | callers can write invalid state if not otherwise controlled |
| Validated property | a small, predictable state update must enforce an invariant | hidden side effects; bypass through other mutation paths |
| Computed property | inexpensive derived value, no parameter needed | repeated hidden computation |
| Cached property | stable snapshot, repeated computation worth retention | stale value, mutable cache, retained memory |
| Explicit method | parameters, expensive calculation, clear action, I/O or failure policy | less concise syntax, but a clearer contract |

A method is not inferior because it requires parentheses. For example, `model.refresh_weights()` clearly signals work; a property named `model.weights` should not quietly download gigabytes. A property that provides a documented lazy-loading API may be legitimate, but it requires careful cost, failure and lifetime design. In a beginner domain model choose an explicit method for expensive or effectful behavior.

## 7. Guided practical lab A — Validated rectangle

**Difficulty:** Foundational to intermediate. **Associated theory:** §§2–4, 6. **Prerequisites:** M10 attributes and invariants, M06 exceptions and basic unit testing. **Purpose:** Replace stored derived state with inexpensive computed properties, preserve valid dimensions through construction and assignment, and test the public contract. **Environment:** Python 3.13, standard library `unittest`, one local temporary script. No external data or network. Suggested time: 45–60 minutes.

### 7.1 Problem and contract

Represent a rectangle with two positive integer dimensions in the same arbitrary unit. Each dimension is in [1, 10,000]. The public dimensions are readable and writable; `area` (square units) and `perimeter` (units) are read-only computed properties. Required dimensions cannot be deleted. No automatic conversion of strings, floats or Boolean values. Exact built-in integer type is required; integer subclasses are excluded by choice. The constructor must validate both dimensions. A failed assignment must preserve the previous state. This lab does not model orientation, fractional dimensions, physical units conversion or concurrency.

| ID | Input or action | Expected outcome |
|---|---|---|
| RECT-01 | `Rectangle(2, 3)` | width 2, height 3, area 6, perimeter 10 |
| RECT-02 | set width to 4 | area 12, perimeter 14, height 3 |
| RECT-03 | set height to 5 | for a fresh (2,3), area 10, perimeter 14 |
| RECT-04 | dimensions 1 and 10,000 | accepted; area 10,000 |
| RECT-05 | zero, negative, 10,001 | `ValueError`; previous state unchanged |
| RECT-06 | `True`, `2.0`, `'2'`, `None` | `TypeError`; previous state unchanged |
| RECT-07 | invalid constructor argument | corresponding exception, no successful result |
| RECT-08 | assign `area` or `perimeter` | `AttributeError`; no mutation |
| RECT-09 | delete width or height | `AttributeError`; no mutation |
| RECT-10 | modify one of two instances | second unchanged |

Object relationship diagram:

```text
Rectangle class
  width: property(get_width, set_width)
  height: property(get_height, set_height)
  area: getter-only property
  perimeter: getter-only property

instance r1                   instance r2
  _width  -> 2                  _width  -> 2
  _height -> 3                  _height -> 3

validate_dimension(value) -> valid integer or exception
area -> width * height (no stored area)
```

### 7.2 Guided implementation and tests

1. Write the validation helper. First check type, then range. Validate before storage.
2. Write the constructor using the same helper for both dimensions. Avoid public setter dispatch during initialization.
3. Expose width and height properties backed by `_width` and `_height`. Reuse the helper in setters.
4. Implement `area` and `perimeter` by reading the validated public dimensions. No separate cached copy is necessary.
5. Write expected results from the table, not from the implementation formula alone. Test read-only behavior and invalid changes through the public interface.

**Block 12 — Standalone implementation and guided tests.**

```python
import unittest


def validate_dimension(value: object) -> int:
    """Return a dimension in [1, 10_000], rejecting coercion."""
    if type(value) is not int:
        raise TypeError("dimension must be a built-in integer")
    if not 1 <= value <= 10_000:
        raise ValueError("dimension must be between 1 and 10000")
    return value


class Rectangle:
    def __init__(self, width: int, height: int) -> None:
        checked_width = validate_dimension(width)
        checked_height = validate_dimension(height)
        self._width = checked_width
        self._height = checked_height

    @property
    def width(self) -> int:
        return self._width

    @width.setter
    def width(self, value: int) -> None:
        self._width = validate_dimension(value)

    @property
    def height(self) -> int:
        return self._height

    @height.setter
    def height(self, value: int) -> None:
        self._height = validate_dimension(value)

    @property
    def area(self) -> int:
        """Area in square units, computed from current dimensions."""
        return self.width * self.height

    @property
    def perimeter(self) -> int:
        """Perimeter in the same unit as the dimensions."""
        return 2 * (self.width + self.height)


class RectangleTests(unittest.TestCase):
    def test_initial(self) -> None:
        r = Rectangle(2, 3)
        self.assertEqual((r.width, r.height, r.area, r.perimeter), (2, 3, 6, 10))

    def test_width_change(self) -> None:
        r = Rectangle(2, 3)
        r.width = 4
        self.assertEqual((r.width, r.height, r.area, r.perimeter), (4, 3, 12, 14))

    def test_height_change(self) -> None:
        r = Rectangle(2, 3)
        r.height = 5
        self.assertEqual((r.width, r.height, r.area, r.perimeter), (2, 5, 10, 14))

    def test_boundaries(self) -> None:
        r = Rectangle(1, 10_000)
        self.assertEqual((r.area, r.perimeter), (10_000, 20_002))
        r.width = 10_000
        self.assertEqual(r.area, 100_000_000)

    def test_invalid_range_does_not_mutate(self) -> None:
        r = Rectangle(2, 3)
        for name in ("width", "height"):
            for value in (0, -1, 10_001):
                with self.subTest(name=name, value=value):
                    with self.assertRaises(ValueError):
                        setattr(r, name, value)
                    self.assertEqual((r.width, r.height, r.area), (2, 3, 6))

    def test_invalid_type_does_not_mutate(self) -> None:
        r = Rectangle(2, 3)
        for name in ("width", "height"):
            for value in (True, 2.0, "2", None):
                with self.subTest(name=name, value=value):
                    with self.assertRaises(TypeError):
                        setattr(r, name, value)
                    self.assertEqual((r.width, r.height, r.area), (2, 3, 6))

    def test_constructor_rejects_invalid_input(self) -> None:
        with self.assertRaises(ValueError):
            Rectangle(0, 3)
        with self.assertRaises(ValueError):
            Rectangle(2, 10_001)
        with self.assertRaises(TypeError):
            Rectangle(True, 3)

    def test_computed_values_are_read_only(self) -> None:
        r = Rectangle(2, 3)
        for name in ("area", "perimeter"):
            with self.assertRaises(AttributeError):
                setattr(r, name, 100)
            self.assertEqual((r.area, r.perimeter), (6, 10))

    def test_dimensions_cannot_be_deleted(self) -> None:
        r = Rectangle(2, 3)
        for name in ("width", "height"):
            with self.assertRaises(AttributeError):
                delattr(r, name)
            self.assertEqual((r.width, r.height), (2, 3))

    def test_instance_isolation(self) -> None:
        a, b = Rectangle(2, 3), Rectangle(2, 3)
        a.width = 9
        self.assertEqual((a.area, b.area), (27, 6))


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Expected test result: 10 tests pass (`OK`); the execution duration is environment-specific. Subtests are additional cases, not separately counted unit-test methods. The tests intentionally exercise invalid runtime values. Dynamic `setattr` is used in several tests to verify the public runtime interface; it is not a pattern for accepting arbitrary user-controlled attribute names in an application.

### 7.3 Trace and verify

For `r = Rectangle(2, 3); r.width = 4; r.area`, trace the old backing state (2, 3), type/range validation for 4, assignment of `_width`, then the computed read (4 × 3). For `r.width = 0`, validation fails before the assignment evaluates successfully; storage is untouched. Record before and after `(width, height, area, perimeter)`. The fixed bounds imply constant work and space for each valid read or assignment with respect to record count; no duplicate area or perimeter field is retained. Arbitrary external objects and integers may have costs outside the small synthetic domain; this is not a resource-security boundary for hostile Python code.

### 7.4 Independent variation and debugging

Without copying the completed class, implement a rectangle whose maximum dimension is 100 and whose API has an explicit `resize(width, height)` method. Both proposed values must pass validation before either changes. Provide at least one test where the second value is invalid. First hint: separate validation from commit. Second hint: keep old values until both candidate values are known valid. Third hint: after a failed resize, assert equality of the whole public snapshot, not just one field. Do not modify the original guided expectations to match a defective solution.

If a test fails with `RecursionError`, inspect getter and setter names. If `area` remains stale, search for a stored derived field. If an invalid value changes state, move validation ahead of assignment. Deliver the original lab results, independent variation, public contract, before/after snapshots, and one explained defect with its regression test. You have mastered the lab when you can reimplement the class and justify which values are stored versus computed without AI.

## 8. Guided practical lab B — Validated score window and optional label

**Difficulty:** Intermediate to advanced within this lesson. **Associated theory:** §§3–5. **Prerequisites:** lab A, M10 invariants, optional types in M11. **Purpose:** Preserve a relational invariant, implement explicit two-field update and meaningful deletion, and reason about public API state. **Environment:** Python 3.13, standard library only, one independent local script. Suggested time: 60–90 minutes.

### 8.1 Problem and domain contract

An offline evaluation policy accepts integer scores between 0 and 100, inclusive. The policy stores a lower and an upper bound. Its invariant is `0 <= lower <= upper <= 100`. The bounds are individually writable; a proposed individual update that would invert the window must fail. A method `set_bounds(lower, upper)` validates the entire proposed pair before replacing the state. `span` is the difference, not the number of included integers. A window with equal bounds is legal and accepts exactly one integer. `accepts(score)` is an explicit parameterized method.

An optional label starts as `None`, can be set to an exact built-in string of raw length 1–32, and can be cleared with `del window.label`. Strip surrounding whitespace, reject an empty result, then store the stripped label. The setter does not accept `None`; deletion is the defined clearing operation and is idempotent. This is an illustrative API decision. No real evaluation platform, persistence, parallel access or sensitive label is needed.

| ID | Scenario | Expected outcome |
|---|---|---|
| WIN-01 | `(20, 80)` | span 60; endpoints accepted; 19 and 81 rejected |
| WIN-02 | `(0, 100)` and `(40, 40)` | legal; spans 100 and 0 |
| WIN-03 | `(80, 20)`, invalid score types/ranges | appropriate exception |
| WIN-04 | update lower 20→30, upper 80→70 | bounds (30,70), span 40 |
| WIN-05 | set lower above upper or upper below lower | `ValueError`; unchanged |
| WIN-06 | `set_bounds(90, 95)` | succeeds from (20,80) without an illegal intermediate bound |
| WIN-07 | failed `set_bounds(10, -1)` or reversed pair | both original bounds unchanged |
| WIN-08 | set label `'  baseline  '`, then delete twice | `'baseline'`, then `None`, then `None` |
| WIN-09 | blank, too-long or wrong-type label | reject and keep old label |
| WIN-10 | write `span` or delete a bound | `AttributeError` |
| WIN-11 | mutate a second instance | first instance unchanged |

Represent the pair using one tuple in a backing field. Replacing the tuple keeps the pair internally coherent in ordinary synchronous execution. This is not a promise of thread-safe transactions, atomic read-modify-write across threads, or database isolation. The class has no concurrent-use contract. The tuple contains integers only.

### 8.2 Implementation and independent public tests

**Block 13 — Standalone score-window implementation and guided tests.**

```python
import unittest


def validate_score(value: object) -> int:
    if type(value) is not int:
        raise TypeError("score must be a built-in integer")
    if not 0 <= value <= 100:
        raise ValueError("score must be between 0 and 100")
    return value


def validate_bounds(lower: object, upper: object) -> tuple[int, int]:
    low = validate_score(lower)
    high = validate_score(upper)
    if low > high:
        raise ValueError("lower must not exceed upper")
    return low, high


class ScoreWindow:
    def __init__(self, lower: int, upper: int) -> None:
        self._bounds = validate_bounds(lower, upper)
        self._label: str | None = None

    @property
    def lower(self) -> int:
        return self._bounds[0]

    @lower.setter
    def lower(self, value: int) -> None:
        self._bounds = validate_bounds(value, self.upper)

    @property
    def upper(self) -> int:
        return self._bounds[1]

    @upper.setter
    def upper(self, value: int) -> None:
        self._bounds = validate_bounds(self.lower, value)

    @property
    def span(self) -> int:
        low, high = self._bounds
        return high - low

    def set_bounds(self, lower: int, upper: int) -> None:
        """Validate the proposed pair before replacing the current pair."""
        self._bounds = validate_bounds(lower, upper)

    def accepts(self, score: int) -> bool:
        checked = validate_score(score)
        low, high = self._bounds
        return low <= checked <= high

    @property
    def label(self) -> str | None:
        return self._label

    @label.setter
    def label(self, value: str) -> None:
        if type(value) is not str:
            raise TypeError("label must be a built-in string")
        if not 1 <= len(value) <= 32:
            raise ValueError("label length must be between 1 and 32")
        cleaned = value.strip()
        if not cleaned:
            raise ValueError("label must not be blank")
        self._label = cleaned

    @label.deleter
    def label(self) -> None:
        self._label = None


class ScoreWindowTests(unittest.TestCase):
    def test_initial_and_membership(self) -> None:
        w = ScoreWindow(20, 80)
        self.assertEqual((w.lower, w.upper, w.span), (20, 80, 60))
        self.assertTrue(w.accepts(20))
        self.assertTrue(w.accepts(80))
        self.assertFalse(w.accepts(19))
        self.assertFalse(w.accepts(81))

    def test_full_and_single_point(self) -> None:
        full = ScoreWindow(0, 100)
        self.assertEqual(full.span, 100)
        self.assertTrue(full.accepts(0))
        self.assertTrue(full.accepts(100))
        single = ScoreWindow(40, 40)
        self.assertEqual(single.span, 0)
        self.assertTrue(single.accepts(40))
        self.assertFalse(single.accepts(41))

    def test_bad_construction(self) -> None:
        for pair in ((80, 20), (-1, 80), (0, 101)):
            with self.subTest(pair=pair):
                with self.assertRaises(ValueError):
                    ScoreWindow(*pair)
        with self.assertRaises(TypeError):
            ScoreWindow(0, True)

    def test_individual_updates(self) -> None:
        w = ScoreWindow(20, 80)
        w.lower = 30
        w.upper = 70
        self.assertEqual((w.lower, w.upper, w.span), (30, 70, 40))

    def test_invalid_individual_update(self) -> None:
        w = ScoreWindow(20, 80)
        for name, value in (("lower", 81), ("upper", 19), ("lower", -1), ("upper", 101)):
            with self.subTest(name=name, value=value):
                with self.assertRaises(ValueError):
                    setattr(w, name, value)
                self.assertEqual((w.lower, w.upper, w.span), (20, 80, 60))
        with self.assertRaises(TypeError):
            setattr(w, "lower", "30")
        self.assertEqual((w.lower, w.upper), (20, 80))

    def test_pair_update(self) -> None:
        w = ScoreWindow(20, 80)
        w.set_bounds(90, 95)
        self.assertEqual((w.lower, w.upper, w.span), (90, 95, 5))

    def test_failed_pair_preserves_both(self) -> None:
        w = ScoreWindow(20, 80)
        for pair in ((10, -1), (90, 40)):
            with self.assertRaises(ValueError):
                w.set_bounds(*pair)
            self.assertEqual((w.lower, w.upper, w.span), (20, 80, 60))

    def test_invalid_score(self) -> None:
        w = ScoreWindow(20, 80)
        with self.assertRaises(TypeError):
            w.accepts(True)
        with self.assertRaises(ValueError):
            w.accepts(101)
        self.assertEqual((w.lower, w.upper), (20, 80))

    def test_label_lifecycle(self) -> None:
        w = ScoreWindow(20, 80)
        self.assertIsNone(w.label)
        w.label = "  baseline  "
        self.assertEqual(w.label, "baseline")
        del w.label
        self.assertIsNone(w.label)
        del w.label
        self.assertIsNone(w.label)

    def test_invalid_label_keeps_previous(self) -> None:
        w = ScoreWindow(20, 80)
        w.label = "baseline"
        for value in ("", "   ", "x" * 33):
            with self.assertRaises(ValueError):
                w.label = value
            self.assertEqual(w.label, "baseline")
        with self.assertRaises(TypeError):
            setattr(w, "label", None)
        self.assertEqual(w.label, "baseline")
        w.label = "x" * 32
        self.assertEqual(w.label, "x" * 32)

    def test_read_only_and_required_attributes(self) -> None:
        w = ScoreWindow(20, 80)
        with self.assertRaises(AttributeError):
            setattr(w, "span", 7)
        with self.assertRaises(AttributeError):
            delattr(w, "lower")
        with self.assertRaises(AttributeError):
            delattr(w, "upper")
        self.assertEqual((w.lower, w.upper, w.span), (20, 80, 60))

    def test_instance_isolation(self) -> None:
        a, b = ScoreWindow(20, 80), ScoreWindow(20, 80)
        b.set_bounds(0, 1)
        b.label = "other"
        self.assertEqual((a.lower, a.upper, a.label), (20, 80, None))


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Expected test result: 12 tests pass (`OK`). All invalid paths must remain nonmutating under the declared single-threaded contract. The public label type intentionally differs by operation: reading may produce `None`, writing takes `str`, and deletion resets it. The runtime tests use Boolean inputs to exercise a domain rule that a static `int` annotation alone may not express. This class uses neither `eval` nor external string interpolation into code.

### 8.3 Execution and state trace

| Step | Operation | Candidate | Observed valid state to expect |
|---|---|---|---|
| 1 | construct | (20,80) | (20,80), span 60 |
| 2 | lower = 90 | (90,80) | rejected; (20,80) |
| 3 | set_bounds(90,95) | (90,95) | (90,95), span 5 |
| 4 | set_bounds(10,-1) | (10,-1) | rejected; (90,95) |
| 5 | label = '  test  ' | 'test' | bounds unchanged, label 'test' |
| 6 | delete label | None | bounds unchanged, label None |

Trace each row independently using the original implementation. The crucial difference between steps 2 and 3 is that the pair operation can validate a new pair that would be inaccessible through one particular sequence of individual setters. Repeatedly trying different setter orders is not a robust general solution for relational invariants. Validate the full state and commit together.

Both bound validation and span computation require bounded constant work under the chosen numeric limits. Trimming a label costs O(m) for input length m, with an upper bound of 32 characters; string length is in Python characters/code points, not bytes or displayed graphemes. The length check avoids trimming oversized strings, but the caller already holds that string in memory; a real API must enforce input-size limits at ingestion too. The class keeps one tuple and one optional string per instance. No resource release is necessary beyond temporary file cleanup.

### 8.4 Extend independently

Add a separate policy object whose inclusive lower bound is optional (`None` means unbounded below within the 0–100 domain) and whose upper bound remains mandatory. Define the semantics of `span` before coding. Do not modify the existing lab contract. Hints: begin with a truth table for legal pairs; separate static annotation from runtime validation; test transition from absent to present and back, and a failed transition. This extension is unsolved intentionally. Deliver a diagram, implementation, acceptance tests, one negative test with an unchanged-state assertion, and a short decision explaining why a pair method is safer than implicit mutation through a computed property.

## 9. Engineering applications and architecture decisions

Managed attributes are common in domain models and libraries because callers can use a stable interface while the implementation changes. Nevertheless, every accessor is code, so review its responsibilities. A property named `accuracy` should mean a value, not an operation that sends a request or consumes an iterator. It should have predictable latency, failure modes and side effects. A setter may intentionally mutate state, but should not hide unrelated effects (such as updating other services) behind assignment.

| Domain | Example use | Important boundary |
|---|---|---|
| Software engineering | rectangle area, validated inventory count, read-only identifiers | keep invariants at every supported mutation path |
| Backend engineering | configuration `timeout_ms`, computed request-size metadata | opening connections and remote fetches should be explicit operations |
| Data engineering | record count of a materialized batch, immutable schema summary | counting a streaming source can consume it; prefer explicit computation |
| DevOps/SRE | local configuration range, derived capacity estimate | refresh metrics from services explicitly; never conceal network calls |
| ML/MLOps | evaluation accuracy, feature dimensions, run metadata | define empty metrics, units and refresh consistency; do not retrain in getters |
| Generative AI | derived local token-budget remainder | actual tokenization/API calls can be expensive; model them explicitly |
| Agent engineering | computed local step budget, validated policy limits | tool calls and workflow transitions should be explicit and auditable |
| AI infrastructure | local resource specification and derived memory estimate | estimate is not live GPU utilization; resource acquisition and cleanup require explicit contracts |

These are design applications, not claims about the implementation of particular frameworks. A property's suitability depends on the actual cost and ownership contract. For a model adapter, separate validated configuration from transport and inference. A small example architecture:

```text
raw synthetic configuration
          |
    boundary parser (M11)
          |
   validated configuration object -- cheap computed attributes
          |
   explicit service operation (later discipline)
          |
   resource ownership / context manager (M12)
```

This keeps domain calculation separate from I/O. In later M16, expand into layered design and stable API contracts; M17/M18 add security and production operation; M19/M21 cover concurrency and profiling. For the module custom collection project, a cheap computed summary may be appropriate if the data structure already stores the required counts; a `len()` implementation and a duplicate `size` property should not contradict each other. The stage validation library and plugin execution engine can reuse explicit validation and failure-state tests. In DSA, avoid wrapping every loop operation in elaborate properties unless a measured or semantic reason warrants it.

### 9.1 Small architecture decision record (ADR) exercise

For each design, write the context, options, decision, consequences and evidence. Example decision: a local rectangle computes area from validated dimensions. Storing it would duplicate state; caching multiplication would add invalidation without a demonstrated benefit. The selected design reads cheaply and remains consistent after accepted updates. An explicit method remains a reasonable alternative if dimensions are no longer locally available. This is an illustration, not the approved shared ADR template. Use the actual approved template if available.

For a production decision, consider backwards compatibility, mutation paths, validation ownership, caller expectations, observability, result staleness, CPU/memory costs and failure recovery. Avoid drawing a large architecture merely to justify a single property. A simple object with clear contracts is usually easier to test.

## 10. Systematic debugging, review and refactoring

### 10.1 Debugging workflow

When an attribute behaves unexpectedly, identify whether the operation is read, write or deletion. Reproduce with one small instance. Write down the expected state and error policy. Inspect the class descriptor through the class (for example `Rectangle.width.fset`), then inspect relevant backing state if the class supports `vars()`. Do not assume every class has `__dict__`. Read the accessor implementation and the traceback; look for recursion, wrong storage name, absent setter, accidental replacement in a subclass or stale cached data. Add a failing public-contract test, repair the smallest cause, and rerun the complete suite.

`getattr(obj, name)` normally performs attribute access, including a property's getter. `hasattr(obj, name)` also attempts access and interprets `AttributeError` as absence; an `AttributeError` inside a broken getter can therefore look like a missing attribute. Other exceptions may propagate. Do not use either function as a general safe or side-effect-free introspection mechanism on untrusted objects. For ordinary class-level property inspection use the class or a known class namespace; advanced static introspection and custom lookup are covered later.

| Symptom | Likely cause | Corrective action |
|---|---|---|
| `RecursionError` | getter or setter accesses its own public name | use distinct storage; trace repeated frames |
| `AttributeError` on write | no setter, or setter accidentally lost in subclass | inspect descriptor and contract; implement only intended capability |
| `AttributeError` on read | backing field not initialized, missing getter or defect within getter | verify constructor and property trace |
| Setter appears to do nothing | function returns a new value without storing it | validate then assign backing storage |
| Constructor accepts invalid values | bypassed validation | share validation helper with setters |
| Invalid input partly changes object | mutation before all checks | validate candidate state, then commit |
| Derived value remains stale | stored duplicate or stale cached result | compute from source or define invalidation |
| A list changes through read-only property | returned mutable alias | clarify ownership or return appropriate snapshot |
| Unexpectedly slow reads | expensive computation hidden in getter | document and measure; use explicit operation |
| Cached property fails with slots | no mutable instance dictionary | choose another design; review 13.12 |
| Class-wide changes affect instances | shared mutable storage or descriptor replaced | separate per-instance state; avoid modifying class namespace |
| Setter defined under wrong name | `@x.setter` return value assigned to another name | use the intended name; inspect `Class.x.fset` |

### 10.2 Code-review checklist

- Does a plain field suffice? Is the property justified by a small computation, an invariant or public interface compatibility?
- Is the public contract explicit about type, units, bounds, mutability, errors, cost and deletion?
- Are constructor, setters and bulk methods consistent? Are candidate values validated before mutation?
- Can the getter expose mutable internal state or secrets? Are snapshots shallow or deep, and is their cost justified?
- Does the setter avoid recursive public assignment? Do inherited properties preserve the intended getter/setter contract?
- Is expensive or irreversible behavior clearly expressed through an explicit operation rather than hidden behind attribute syntax?
- If a cached property exists, is the result stable, bounded, invalidatable, and not used as a synchronization primitive?
- Are expected outcomes derived independently from requirements rather than copied from current code? Do tests verify both normal and invalid updates, and state after failures?
- Does the design avoid security claims based on underscore fields, read-only syntax or type annotations?
- Are all unsupported assumptions, version requirements, and untested deployment conditions recorded?

### 10.3 Refactoring exercise (guided reasoning, not complete implementation)

Review a legacy class that stores `correct`, `total` and `accuracy`, with a method `update_correct()` that writes `correct` before verifying it is within bounds. First write characterization tests for legitimate existing behavior. Then define an independent target contract for invalid cases. Remove duplicate derived state and implement a computed property that handles zero totals. Use a dedicated update method for changing both counts; validate the entire pair. Treat changed invalid-input behavior as an explicit contract change, not just structural refactoring. Test every public mutation path, then inspect the diff for unrelated changes. If legacy callers use `vars()` to serialize data, record the migration impact instead of quietly changing it.

### 10.4 Controlled defect-injection review

Make a temporary copy of the lab scripts and their tests. Change exactly one implementation condition at a time: change the rectangle area formula, accept Boolean dimensions, bypass range checks, invert the score-window relation, make endpoint checks exclusive, or clear the label before validation. Run the original tests unchanged. A defect that survives indicates a test gap or an equivalent mutation; investigate rather than declaring success. Restore the original implementation and rerun. Never delete tests, weaken expectations, or modify unrelated code to obtain a passing status. Do not perform the experiments in an installed library or a primary project repository.

## 11. Independent programming exercises (unsolved)

Complete in a temporary workspace without AI assistance for the first attempt. All exercises use Python 3.13 and the standard library, small synthetic inputs, and no external I/O. Use explicit type/value checks at the boundary and annotations for public interfaces. Record positive, boundary and negative results. Each exercise builds on the previous ones. The contracts and hints are given; full solutions are intentionally withheld.

### Exercise 1 — Temperature value with converted attribute

**Difficulty:** Foundational. **Goal:** Distinguish authoritative storage and computed representation. **Prerequisites:** §§2–4, lab A. **Time:** 30–45 min.

Build a `Temperature` class whose authoritative state is an exact built-in integer Celsius value in [-50, 100]. Public `celsius` is a read-write property; public `fahrenheit` is a getter-only computed property returning a float (`C * 9 / 5 + 32`). This is a bounded exercise domain, not a general scientific temperature model. Use a floating-point closeness check for nonintegral results, and exact known examples where appropriate. Reject Boolean, string and float input rather than coercing.

| Input/action | Expected result |
|---|---|
| construct 0 | fahrenheit 32.0 |
| change to 100 | fahrenheit 212.0 |
| change to -40 | fahrenheit -40.0 |
| change to -51 or 101 | `ValueError`; unchanged state |
| assign `True` or `'20'` | `TypeError`; unchanged state |
| assign or delete fahrenheit | `AttributeError` |

Draw the state diagram; implement and run at least seven tests, including separate instances and constructor invalid input. Hints in increasing specificity: store one representation; share validation; calculate the other only when read. The getter has bounded work; no caching or resources needed. Deliver annotated class, tests, a trace and explanation of why a stored duplicate is unnecessary. Mastery: modify the domain range without breaking the conversion contract.

### Exercise 2 — Validated inference budget counters

**Difficulty:** Intermediate. **Goal:** Preserve cross-field invariants. **Prerequisites:** lab B, integer validation. **Time:** 45–60 min.

Implement `TokenBudget` with exact integer `limit` in [1, 100,000] and exact integer `used` in [0, limit]. Expose them through validated read-write properties. Computed `remaining` is read-only and equals `limit - used`. An explicit `set_usage(limit, used)` validates the full proposed pair before changing it. `consume(amount)` accepts an exact positive integer no larger than the remaining budget, updating `used`; reject any rejected operation without changing the budget. No tokenization or actual LLM/API costs are modeled.

| Input/action | Expected result |
|---|---|
| limit=100, used=30 | remaining 70 |
| consume 70 | used 100, remaining 0 |
| consume 1 at full | `ValueError`; unchanged |
| reduce limit below used | `ValueError`; unchanged |
| set_usage(200, 150) from (100,100) | remaining 50 |
| set_usage(1,2), consume True | reject; unchanged |

Before coding, create a valid/invalid transition table and decide what happens to each field. Use a shared validator and test all mutation routes. Hints: define a snapshot pair; compute candidate `used` before commit; distinguish invalid types from invalid numeric values. At least nine independent tests, including zero used, maximum allowed limit, and invalid second argument. Constant work under bounded integer domain; no threads, hidden costs or resource acquisition. Deliver implementation, trace, test log and one failing defect demonstration. Mastery: explain why properties alone do not provide a transaction or concurrency guarantee.

### Exercise 3 — Snapshot and caching design

**Difficulty:** Intermediate. **Goal:** Understand aliasing, repeated computation and cache lifetime. **Prerequisites:** §6, tuples and loops. **Time:** 45–60 min.

Implement an `EvaluationSnapshot` accepting a tuple of 1–64 exact integer scores, each 0–100. Reject other container types; ensure all elements satisfy the domain. Store the tuple as internal immutable data by the public contract. Provide read-only `count`, `scores`, and a computed `mean`. Define a separate experimental variant with `cached_property` for mean and count the visits. Document that the cache variant permits ordinary assignment and deletion of the cached value, so it is not an identical read-only public API; do not present it as such. Keep instrumentation outside real metrics or clearly label it. Use an explicit method if the calculation grows expensive.

| Scenario | Expected observation |
|---|---|
| `(10, 20, 30)` | count 3; mean 20.0 |
| `(0, 100)` | mean 50.0 |
| empty tuple, 65 elements, -1, 101 | `ValueError` |
| list, float element, Boolean element | `TypeError` |
| three normal reads with n=4 | 12 visits |
| three cached reads with n=4, no invalidation | 4 visits |
| delete cached mean after a first read | next read recomputes |

Draw the data ownership and cache lifetime. Hints: validate tuple size before traversal; derive the result from one immutable sequence; measure visits, not time. Use no more than 64 values and 10 reads per run. Do not cache real private data or perform I/O. Deliver the two variants, eight or more tests, a cost table and decision record. Mastery: independently explain why fewer visits do not prove faster runtime in every workload and why a cached property is not a security boundary.

### Exercise 4 — Public API migration and property review

**Difficulty:** Advanced within this lesson. **Goal:** Assess compatibility and prevent mutable alias leaks. **Prerequisites:** §§4–5, M10 class review, 13.02. **Time:** 60–90 min.

Create a small legacy `RunMetadata` model with a public `run_name` string and list of labels. It accepts any values initially; use only local synthetic inputs. Define the new target contract: `run_name` is a nonempty trimmed string with raw length at most 32; labels are at most eight nonblank strings of raw length at most 16; caller-visible labels are a tuple of strings; explicit `add_label` and `remove_label` methods handle mutation. Duplicate labels are allowed, removal removes the first matching label, missing label raises `ValueError`. The name becomes a validated property, and labels a read-only snapshot property. Define whether you normalize labels (choose trimming consistently for both add and removal). Accept initial labels only as a bounded tuple. Wrong types raise `TypeError`, invalid values raise `ValueError`. Preserve existing valid public name reads/writes; acknowledge that mutable label alias behavior and invalid values intentionally change.

Example: name `'  run  '` becomes `'run'`; adding `' baseline '` stores `'baseline'`; removing a missing label leaves the original tuple unchanged. Reject a ninth label. Snapshot remains unchanged when later labels are added. Test old/new valid name behavior and new invalid behavior; inspect any difference in `vars()` but do not depend on that internal layout for the domain tests. Hints: first establish old behavior; define new acceptance separately; implement validation before mutating. Keep tests that capture intended valid behavior, document intentionally changed contracts, and do not simply weaken old tests. With a maximum of eight labels, list traversal and snapshots are bounded; describe their O(n) general cost. Deliver old and revised classes, focused diff, at least ten tests, migration note, and review checklist. Mastery: defend where an explicit method is clearer than property assignment and show a counterexample to deep immutability.

## 12. Integrated mini-application — Offline evaluation summary

This is an independent lesson-level practical application, not the official Module 13 project and not an expansion of the original curriculum tree. **Difficulty:** Advanced within current scope. **Suggested time:** 2–3 hours. **Prerequisites:** §§2–10 and basic collection processing and tests. Build a reusable object and local reporting function from the following requirements; do not connect real model providers.

### 12.1 Problem, scope and architecture

A local evaluation run receives a sequence of synthetic classification results (correct or incorrect). Create a small validated `EvaluationSummary` that records counts, exposes a derived accuracy and optional label, and can be updated safely through an explicit method. It is not a metric store, model-serving system, experiment tracker or distributed pipeline. Use only local standard-library code and no file/network access in property getters.

```text
synthetic tuple of bool outcomes (<= 100)
          |
   summarize(outcomes)  -- validate shape and values, count results
          |
   EvaluationSummary
      _counts: tuple[int, int]
      correct, total: readable and individually validated writable properties
      accuracy: read-only float | None
      label: optional managed text with deletion
      update_counts(correct, total): explicit pair update
          |
   render_summary(summary): ordinary function producing text
```

Define invariants `0 <= correct <= total <= 100`. Both count values must be exact integers; unlike counts, outcome elements must be exact Boolean values, not integers. A tuple of outcomes is the only accepted input representation; check size before traversal. Empty runs are legal; accuracy returns `None` when total = 0, otherwise `correct / total`. Expose `error_count` as a read-only computed integer `total - correct`. Optional label starts absent; setter accepts a trimmed nonblank exact string with raw length at most 32, and deletion clears it idempotently. The reporting function formats ratio to two decimal places or `n/a` for empty. It returns a string; it does not print implicitly, mutate the summary, or reveal internal storage. Use the declared order correct, total, errors, accuracy, label; label `None` renders as `-`. Caller controls when to print.

Example synthetic fixture: `(True, False, True, True)` produces `correct=3 total=4 errors=1 accuracy=0.75 label=-`. Setting label to `'  baseline  '` produces the same counts and `label=baseline`. `update_counts(0, 0)` then yields `correct=0 total=0 errors=0 accuracy=n/a label=baseline`. Do not label this ratio as a percentage. The application models a local binary correctness summary only; no statistical confidence or model-quality conclusion is implied.

### 12.2 Implementation plan (guidance only)

Write acceptance tests before coding. Separate the pure tuple-to-count function from the class and from rendering. Design shared validators for counts and label. Choose a backing pair and keep derived values computed. Define explicit multi-field update before setters. Add read-only computed attributes and meaningful deletion. Trace one successful and one failed update. Then implement reporting using only the public interface. Finally introduce a controlled mutation defect and make sure the tests catch it. Avoid adding an unnecessary ABC, network client, framework or cache for these bounded scalar calculations.

### 12.3 Acceptance criteria

| ID | Input or condition | Required behavior |
|---|---|---|
| APP-01 | `(True,False,True,True)` | correct=3, total=4, error_count=1, accuracy=0.75 |
| APP-02 | `()` | all counts zero, accuracy `None`, `n/a` in rendered output |
| APP-03 | tuple length 100 and 101 | accept 100; reject 101 with `ValueError` |
| APP-04 | list or tuple containing `1`, `'True'`, `None` | `TypeError`, no coercion |
| APP-05 | construction `(5,4)`, negative or over-limit | `ValueError`; no valid instance returned |
| APP-06 | invalid count type including `True` | `TypeError` |
| APP-07 | accepted single-field update | derived ratio and errors reflect current state |
| APP-08 | failed single or pair update | public snapshot and label unchanged |
| APP-09 | pair update from (3,4) to (7,8) | success without invalid intermediate state |
| APP-10 | assignment/deletion of accuracy or error_count; deletion of required counts | `AttributeError` |
| APP-11 | label set, reject blank/too long/wrong type, delete twice | normalizes, preserves previous on failure, then clears idempotently |
| APP-12 | two distinct runs, repeated rendering | isolated state; deterministic output with no mutation |

Resource bounds: at most 100 Boolean inputs, one bounded count pair and one short optional label. Counting is Θ(n) in tuple length, with bounded counter arithmetic; the count representation uses constant extra state. The local reporting operation is bounded under the chosen limits. State is synchronous and in-memory; no guarantee for concurrent updates. Input values are not instructions to execute. Use a disposable script, avoid real data and clean up after recording results.

Deliver implementation, at least one test per acceptance ID, a public API description with units and errors, a short ADR on computed vs stored state, a state trace, run commands, test output, and a review note identifying limitations. No fully solved application is supplied. You must be able to write a smaller equivalent class from memory and explain every access path. Transfer the design reasoning to `01-custom-collection-and-equality-contract.md` without implementing that separate project prematurely.

## 13. Knowledge assessment

Attempt all questions without running code or consulting AI first. Afterwards validate uncertain answers using minimal experiments. Write the rationale, not only the final output. No answer key is supplied before the attempt.

| # | Level | Question/task |
|---:|---|---|
| 1 | Basic | What is a managed attribute, and how does it differ from a plain instance field? |
| 2 | Basic | What object does `@property` place in a class namespace? When does the getter run? |
| 3 | Basic | Explain the four arguments of `property()` and the purpose of `fget`, `fset`, `fdel`. |
| 4 | Basic | Expand the getter and setter decorator syntax into ordinary assignments. |
| 5 | Basic | Why does `r.area()` usually fail if `area` returns an integer? |
| 6 | Basic | What happens when assignment or deletion targets a getter-only property under ordinary lookup? |
| 7 | Basic | Trace the old and new area in Block 1 after changing width. |
| 8 | Intermediate | Draw the class property and two instance backing fields; explain why fields are independent. |
| 9 | Intermediate | Explain why `return self.width` inside the `width` getter is a defect. |
| 10 | Intermediate | Why does the rectangle reject Boolean dimensions even though `bool` is an `int` subclass? |
| 11 | Intermediate | Design a test that proves an invalid setter call leaves all relevant state unchanged. |
| 12 | Intermediate | Compare initialization through setters with shared validation and direct backing-field assignment. |
| 13 | Intermediate | Explain how a getter-only property can still expose mutable internal state. Give a shallow-immutability counterexample. |
| 14 | Intermediate | What public and internal behaviors can change when a plain field becomes a property? |
| 15 | Intermediate | Why is `del window.label` not equivalent to deleting its class property or destroying its instance? |
| 16 | Intermediate | Describe why a pair-update method is useful for the invariant `lower <= upper`. |
| 17 | Advanced | What is the normal lookup result if an ordinary instance dictionary contains the same key as a getter-only property? Why? |
| 18 | Advanced | Compare normal property and cached_property writes, reads and invalidation; identify the slots restriction. |
| 19 | Advanced | For n=50 and r=6, calculate direct and cached visit counts with no invalidation. State what this does not measure. |
| 20 | Advanced | Explain why a cached getter must not be treated as an exactly-once initialization mechanism under Python 3.13 concurrency. |
| 21 | Advanced | Explain how an abstract property and a read-only Protocol member differ; which behaviors require runtime tests? |
| 22 | Advanced | Review a hypothetical `model.weights` getter that performs a remote fetch every time. Propose a clearer API, explain cost/error/lifetime trade-offs, and design one test. |

Independent code-reading assessment: select any guided implementation and predict what would happen if the backing field and property share a name, a setter is accidentally omitted, or the validation check is moved below the mutation. Implement a bounded reproduction in a temporary copy. Explain the trace and write a new independent regression test before fixing it.

## 14. Mastery verification and completion evidence

The following lesson-level gates are proposed measurable criteria, not proof of stage completion. Do not advance based on self-reported confidence alone. Complete the activities and keep evidence. If any critical correctness or safety check fails, return to the corresponding concept and repair it, then rerun the tests.

| Gate | Required evidence | Pass condition |
|---|---|---|
| G1 — Theory | assessment answers and a diagram from memory | correctly explain getter/setter/deleter, read-only vs immutability, and property vs method; no unresolved core misconceptions |
| G2 — Execution tracing | predictions and actual results for Blocks 1–11 | explain every difference; reproduce dispatch and cache invalidation |
| G3 — Guided implementation | lab A and B code/test output | all original required tests pass; no rejected update corrupts state |
| G4 — Independent implementation | four exercises, independent tests and a short defense | all stated acceptance criteria satisfied, explain every mutation without AI |
| G5 — Integrated application | completed app and APP-01–12 evidence | every required behavior verified independently; no hidden I/O or mutable alias defect |
| G6 — Debugging and review | original tests, at least one deliberate defect, repair and new test | unchanged tests catch defect or gap documented and corrected; restored suite passes |
| G7 — Engineering decision | ADR, version record, type/runtime distinction and limitations | justify property, method and cache choices; no invented results or unaddressed correctness blockers |

### 14.1 Static checking and runtime evidence

Type annotations describe expected interfaces, not runtime restrictions. If mypy is already installed in the isolated environment, record `python -m mypy --version`, create a `models.py` containing the two guided implementations and their helpers (not the demonstration or test code), and run `python -m mypy --strict --python-version 3.13 models.py`. Use the actual path. Avoid running all fenced examples as one file because classes and deliberate negative examples are isolated. Record the actual output and any diagnostics. If using Pyright instead, use its documented strict mode and Python version configuration from M11 and record its version/configuration; do not claim equivalent diagnostics without observing them.

Create a separate positive fixture importing `Rectangle` and `ScoreWindow` from your temporary module, assigning valid integer dimensions, calling `set_bounds(0, 100)`, reading `span: int` and narrowing the `str | None` label with an explicit `None` check. Create a separate negative fixture attempting `r.area = 10`, `r.width = "3"`, `w.label = None`, and `w.set_bounds("20", 30)`. Expected checker outcomes: the positive fixture is accepted if the tool supports the annotations and code; negative operations should produce diagnostics for read-only property or incompatible argument/assignment types. Diagnostics and exact wording depend on checker/version. These are expected checks, not claims of executed static analysis. A type checker may accept Boolean values for an `int` annotation; runtime policy must still reject them. Run negative fixtures separately; never suppress errors just to pass. If a checker is unavailable, record that static verification remains incomplete and manually reason through types; runtime tests do not replace a static gate.

### 14.2 AI-assisted coding verification

First write the requirements and independent tests yourself. Then, if you use AI for review, ask it to identify which state can become inconsistent and to justify every proposed property. Compare the proposal with the documented contract. Review the actual diff; reject invented APIs, blanket casts, unsafe input conversion, hidden I/O and unsupported performance promises. Run your original tests and additional holdout cases that the proposed implementation has not been designed around. Do not upload real credentials, personal records or proprietary configuration. Reject changes that remove checks, weaken test assertions or make mocks bypass the behavior under test.

Then close the AI tool and reimplement the minimal rectangle or score-window pattern from memory. Explain which accessor executes for each action, why validation occurs before commit, what happens on deletion, and how cached state can become stale. Independently change a requirement (for example, permit a different dimension range) and update both the implementation and tests for that declared contract change. A passing copied solution is insufficient evidence of skill.

### 14.3 Completion evidence record

Use the approved shared completion-evidence and test-plan templates when available. The following compact record describes the evidence needed for this lesson; do not claim it is the official template.

| Item | Record |
|---|---|
| Lesson identifier and exact file | 13.06, `06-properties-and-computed-attributes.md` |
| Environment | OS, interpreter implementation, `python --version`, venv path |
| Dependencies/checker | standard library, checker name/version/configuration or unavailable |
| Inputs | synthetic fixture list, constraints and expected outcomes |
| Commands | actual script and test commands, exit codes |
| Actual outputs | saved run logs, test names/counts and failure traces |
| Independent evidence | exercise source, APP acceptance results, hand-written diagrams |
| Mutation check | exact changed condition, observed failing test, restored run result |
| Design decision | selected attribute form, alternatives, cost model, caveats |
| Limitations | unexecuted checks, unresolved errors, unsupported platform/concurrency |
| Status | incomplete, blocked, or completed only when evidence supports it |

Distinguish theoretical complexity from measured visits, expected output from actual output, and a runtime pass from a static-check pass. Do not record memory or timing improvements unless you measure the specified workload and environment. Preserve the scope of the results: local single-threaded synthetic tests do not establish production readiness or universal language-implementation performance. Clean up temporary files after retaining evidence.

## 15. Summary and subsequent lesson

A property lets a class control attribute access without forcing callers to use explicit getter/setter method syntax. Getters can compute derived values; setters should protect invariants before changing state; deleters should represent intentional domain behavior. A regular property is a data descriptor and can reject ordinary writes and deletion; that does not make the instance immutable or protect it from untrusted Python code. A cached property has different storage, write and invalidation behavior, and does not synchronize exactly-once initialization. Use an ordinary method for an explicit operation or expensive/effectful calculation. Test public contracts and failure-state preservation rather than memorizing decorators.

The next file in the generation schedule is `11-descriptors-and-attribute-lookup-order.md` (category position 58/69, module position 09/20). The roadmap's recommended learning sequence instead studies `09-mro-super-and-cooperative-inheritance.md` before 13.11 (and 13.10 in between), because descriptor resolution through class hierarchies depends on MRO. Preserve that learning prerequisite: study the MRO lesson when available or review its prerequisite concepts before attempting the full descriptor exercises. Do not treat file generation order as proof of prerequisite mastery or change the original numbering. For now complete this lesson's independent work; the later descriptor lesson explains `__get__`, `__set__`, `__delete__`, `__set_name__`, and full attribute lookup.
