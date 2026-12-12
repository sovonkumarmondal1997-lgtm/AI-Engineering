# Slots and memory layout

**Lesson:** 13.12 · Category position 61/69 · Module position 12/20  
**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**Subcategory:** `SC05-Memory-Layout-Copying-and-Object-Lifecycle/`  
**File:** `12-slots-and-memory-layout.md`  
**Baseline:** Python 3.13; ordinary Python classes, standard library, local synchronous execution  
**Suggested study time:** 4–7 hours including guided labs; additional time for independent exercises and remediation.

## 1. Purpose, prerequisites and learning outcomes

Imagine an evaluation pipeline that produces a small Python record for each token, feature or inference result. Each record has two or three attributes. The pipeline may keep thousands of records alive at once. Even when the actual payloads are shared or small, the objects that refer to them occupy memory. A fixed-shape record might use less memory than a more flexible ordinary class. But introducing a different object layout can break consumers that assume the record has a dictionary, supports arbitrary attributes or supports weak references. The engineering question is not “how do I make everything slotted?” It is “does this representation preserve the required contract and measurably improve this workload?”

This lesson teaches the ordinary instance dictionary, slot declarations, their relationship to descriptors, inheritance constraints, weak-reference support, dataclass options and disciplined memory measurement. It builds on 13.11 (descriptors) and 13.09–10 (inheritance and mixins), as well as the dataclass preview in 10.10. It prepares you to reason about copying, reconstruction and reachability in 13.13–14 without teaching those mechanisms prematurely. The module project will require a correct custom collection and equality contract; slots are a representation choice, not a replacement for that contract.

### 1.1 Admission diagnostic

| Prior knowledge | Independent check | Remediation |
|---|---|---|
| M02 references, identity and mutation | Draw two names referencing one list; show why an attribute assignment can change a reference rather than copy an object. | Revisit aliasing and object identity. |
| M10.02–03 construction and attributes | Create two instances, inspect their attributes and explain class versus instance state. | Revisit initialization and namespaces. |
| M10.08–10 dataclasses | Explain `field(default_factory=list)`, `frozen=True`, and why annotations do not enforce runtime types. | Repeat dataclass labs. |
| 13.06 properties | Show why a setter can reject assignment and leave old state unchanged. | Repeat validation lab. |
| 13.09–11 inheritance and descriptors | Calculate a simple MRO; explain the first class match and precedence of a data descriptor. | Complete MRO and descriptor lessons. |
| M06/M09 testing and resource management | Write a negative unit test and use `finally` to stop a diagnostic tool. | Review exceptions, cleanup and testing. |
| Computer Fundamentals memory and OS basics | Distinguish a reference, an allocated object and process memory. | Review memory and process concepts. |

If any check fails, pause this lesson's corresponding exercise and revisit its owning topic. Weak-reference APIs are introduced locally; M14 standard-library toolkit and 13.14 deepen lifetime behavior. No prior mastery or freeze status is assumed.

### 1.2 Outcomes

After completing this lesson independently, you should be able to explain how slot descriptors store and retrieve per-instance references; predict whether a class hierarchy permits dynamic attributes and weak references; implement valid mutable and immutable-oriented fixed-shape models; distinguish representation from validation and privacy; measure shallow size, traced allocation and peak memory without confusing these metrics; and defend an architecture decision with both compatibility tests and workload evidence.

### 1.3 Study and execution procedure

Use a disposable local directory and a supported Python 3.13 patch release. Run `python --version` and `python -c "import platform; print(platform.python_implementation())"`. All fenced `python` blocks in this lesson are standalone programs: save each in its own temporary script and run it in normal mode, not `-O`. For the memory lab, save the script as `layout_lab.py` and execute from a terminal, not a notebook cell. The script starts fresh child interpreters of the same executable. No network, GPU, real customer data, external package, or cloud account is required.

Predict → draw references and lookup path → hand-write and run → introduce a single defect → observe a meaningful failing test → repair and rerun → implement an independent variant. Expected text in examples is not a claim about your machine. Memory results must be measured; do not copy a reported number. For typed lab implementations, use your already approved checker (M11/M08). Keep deliberately invalid fixtures separate from positive implementation files. Record tool version, configuration, diagnostic and runtime result. Do not install unreviewed tooling or weaken tests to make them pass.

## 2. Object storage from first principles

### 2.1 Vocabulary

| Term | Meaning |
|---|---|
| Object identity | The identity of a live object, independent of its value. |
| Reference | A relationship from a name, attribute or container entry to an object. |
| Instance namespace | The instance-specific attribute bindings exposed by the object, often through a dictionary. |
| Class namespace | Bindings associated with a class; `vars(Class)` exposes a read-only mapping view of that namespace. |
| Slot | A declared attribute location associated with a class layout. It is not a type annotation or a raw numeric array cell. |
| Slot descriptor | Class-level machinery implementing access to a particular instance slot. |
| Shallow size | Memory directly attributed to an object by `sys.getsizeof`, not all objects it references. |
| Retained object graph | Objects kept reachable through a set of roots and references. |
| Weak reference | A reference that does not itself keep its referent alive. |
| Peak traced memory | Maximum amount of currently tracked allocation observed since tracing began or the peak was reset. |

A class is an object. An instance is another object. A field often holds a reference to yet another object. The three are distinct. A reference to a million-element list does not put a million elements inside the referring instance. Both an ordinary attribute and a slot can hold a reference to that same list.

```text
ordinary instance A                ordinary instance B
    │ type                            │ type
    └───────────> Record class <──────┘
    │ attributes                     │ attributes
    └─ id: ──────> "r1"              └─ id: ──────> "r2"
       payload: ─────────┐             payload: ─────┐
                         └───────────> shared list <─┘
```

This is a logical ownership diagram, not a byte-level layout. Ordinary user-defined classes generally permit arbitrary new instance attributes. Modern CPython may optimize dictionary-backed state using shared keys and inline or lazily materialized storage. Do not assume each instance always immediately owns a separately allocated full hash table. The public interface is what matters here.

### 2.2 Inspect instance and class namespaces

```python
class Record:
    kind = 'evaluation'

    def __init__(self, key, payload):
        self.key = key
        self.payload = payload

shared = [1]
a = Record('r1', shared)
b = Record('r2', shared)
a.note = 'local'
a.payload.append(2)
assert a.payload is b.payload
assert vars(a) is not vars(b)
print(sorted(vars(a)))
print(sorted(vars(b)))
print(b.payload, b.kind)
a.kind = 'debug'
print(a.kind, Record.kind)
```

Expected output:

```text
['key', 'note', 'payload']
['key', 'payload']
[1, 2] evaluation
debug evaluation
```

`vars(a)` returns the instance dictionary when one exists. `vars(Record)` exposes the class mapping, which is distinct from the instance. Assigning `a.kind` creates an instance binding in this ordinary example; it does not rewrite `Record.kind`. Two instances can refer to one mutable payload even though their dictionaries are separate. This is the distinction between storage independence and referent independence.

The flexibility is valuable in interactive tools, plugin objects, instrumentation and frameworks that add state dynamically. It is not a defect. The alternative is useful only if a stable shape and high object count justify it.

## 3. `__slots__`: declaration and execution

### 3.1 The minimal roadmap example

```python
class Slotted:
    __slots__ = ('sku',)

    def __init__(self, sku):
        self.sku = sku

s = Slotted('A')
assert s.sku == 'A'
assert not hasattr(s, '__dict__')
s.sku = 'B'
print(s.sku)
try:
    s.extra = 1
except AttributeError:
    print('undeclared attribute rejected')
try:
    vars(s)
except TypeError:
    print('no instance dictionary')
```

Expected output:

```text
B
undeclared attribute rejected
no instance dictionary
```

`__slots__` is a class declaration interpreted during class creation. The one-element tuple needs a trailing comma. A string is also accepted as one slot name, but prefer an explicit tuple for clarity and predictable editing. An iterable of names may be used; a mapping can additionally supply descriptor documentation. Do not use a one-shot iterator if you later need the original names for introspection. Use valid identifier strings, distinct names, and reserve the special names `__dict__` and `__weakref__` for their intended purposes.

In this ordinary class without a dictionary-bearing base, the declaration provides storage for `sku` and avoids the usual instance dictionary and weak-reference facility. The class itself still has a namespace. The object is still mutable: changing `s.sku` succeeds. A slot is not a type restriction, access-control policy or guarantee of immutable state.

### 3.2 Logical representation and attribute dispatch

```text
Slotted class namespace
    sku ──> slot descriptor (knows where/how to access sku)
              │
              │ reads/writes on the supplied receiver
              ▼
    s1: [sku reference] ───> "A"
    s2: [sku reference] ───> "B"
```

Conceptually each instance has fixed named locations. In conventional CPython instances, member descriptors use layout information to access reference-sized storage locations. The actual header, GC bookkeeping, pointer width, alignment, allocator rounding, dictionary implementation and weak-reference metadata depend on the interpreter and build. Do not derive exact offsets or byte counts from the diagram. A slot holding an `int` stores a reference to an integer object; it does not automatically store a C integer inline. An array of primitive numeric values needs a different representation, such as `array.array` or a numerical library taught later.

For default lookup, Python finds the first matching name through the class MRO. A slot's descriptor handles the instance access. In CPython these member descriptors are data descriptors: their get, set and delete behavior is available on the descriptor type. An instance dictionary, if deliberately allowed, does not override a matching data descriptor in ordinary lookup. A subclass can nevertheless hide a base descriptor by defining a competing class attribute; the first matching class entry matters. See 13.11 for the complete precedence model.

### 3.3 Initialization, missing values and deletion

```python
class Sample:
    __slots__ = ('value', '__private')
    value: int

    def __init__(self):
        self.__private = 'internal'

s = Sample()
print(type(vars(Sample)['value']).__name__)
print(hasattr(s, 'value'))
s.value = 7
print(vars(Sample)['value'].__get__(s, Sample))
s.value = 'not an integer'  # intentional: annotations are not runtime checks
print(s.value)
del s.value
print(hasattr(s, 'value'))
print(s._Sample__private)
```

Expected CPython output:

```text
member_descriptor
False
7
not an integer
False
internal
```

A slot declaration reserves a location, not an initialized value. An uninitialized or deleted slot normally raises `AttributeError` on read. The annotation does not create the value or enforce the type; here the intentionally wrong assignment illustrates this runtime fact. The descriptor can be obtained from the class namespace for debugging. Name mangling avoids some accidental naming collisions, but a knowledgeable caller can access the mangled spelling. Never put a secret in a slot expecting secrecy.

### 3.4 Defaults and collisions

```python
try:
    class Broken:
        __slots__ = ('score',)
        score = 0
except ValueError:
    print('slot/default conflict')

class Good:
    __slots__ = ('score',)
    score: int

    def __init__(self, score=0):
        self.score = score

assert Good().score == 0
assert Good(5).score == 5
print('defaults initialized per instance')
```

Expected output on the baseline:

```text
slot/default conflict
defaults initialized per instance
```

A class attribute with the same name as a manual slot would compete with its descriptor; CPython rejects that declaration at class creation. Assign defaults during initialization, or use dataclass-generated initialization. Do not overwrite the class's installed slot descriptor after construction. Do not duplicate a base slot name in a subclass: this may hide the inherited slot and creates an unsupported/undefined layout situation according to the language reference. Define new names or reuse the inherited one normally. Modifying `Class.__slots__` after class creation does not rebuild storage; design the shape at definition time.

## 4. Inheritance and layout compatibility

### 4.1 Dictionaries can reappear

```python
class Plain:
    pass

class SlottedChild(Plain):
    __slots__ = ('key',)

class Base:
    __slots__ = ('key',)

class OpenChild(Base):
    pass

class ClosedChild(Base):
    __slots__ = ('score',)

class SameShape(Base):
    __slots__ = ()

class Hybrid(Base):
    __slots__ = ('__dict__',)

for cls in (SlottedChild, Base, OpenChild, ClosedChild, SameShape, Hybrid):
    obj = cls()
    obj.key = 'A'
    print(cls.__name__, hasattr(obj, '__dict__'))
```

Expected output:

```text
SlottedChild True
Base False
OpenChild True
ClosedChild False
SameShape False
Hybrid True
```

| Situation | Storage consequence for these ordinary classes |
|---|---|
| A plain base already provides a dictionary | A slotted descendant still has access to the inherited dictionary. |
| A slotted base, descendant omits `__slots__` | The ordinary descendant normally adds a dictionary and weak-reference support if not already inherited. |
| A slotted base, descendant declares new slots | Existing slots are inherited; new locations are added. |
| A descendant declares `__slots__ = ()` | No additional slots or ordinary instance dictionary are introduced by that class. Inherited facilities remain. |
| A class explicitly declares `__dict__` | Dynamic attributes are allowed through the dictionary, if it is not already provided. |

The layout is a property of the whole class hierarchy, not merely the last declaration. Examine bases before concluding that a class is dictionary-free. `__slots__ = ()` is useful for a stateless mixin that should not itself add instance fields or a dictionary to a compatible host. It does not remove inherited capabilities or automatically make all hosts slotted.

### 4.2 A dictionary and a slot can coexist

```python
class Hybrid:
    __slots__ = ('score', '__dict__')

h = Hybrid()
h.score = 7
h.note = 'dynamic'
h.__dict__['score'] = 99
print(h.score, h.__dict__['score'], h.note)
del h.score
try:
    print(h.score)
except AttributeError:
    print('slot missing; dictionary entry does not replace it')
```

Expected output:

```text
7 99 dynamic
slot missing; dictionary entry does not replace it
```

The manually inserted dictionary value demonstrates why inspecting only `vars(h)` is insufficient. There can be two different storage locations with the same logical name. Ordinary attribute access chooses the descriptor, and deleting the slot does not delete the dictionary entry. Do not create such collisions in application code. A public serialization interface should select declared domain fields, not guess from `vars()` or enumerate raw slots.

### 4.3 Multiple inheritance: MRO validity does not imply layout compatibility

```python
class Left:
    __slots__ = ('left',)

class Right:
    __slots__ = ('right',)

try:
    class Conflict(Left, Right):
        __slots__ = ()
except TypeError:
    print('incompatible instance layouts')

class LabelMixin:
    __slots__ = ()

    def label(self):
        return f'left:{self.left}'

class Combined(LabelMixin, Left):
    __slots__ = ('score',)

c = Combined()
c.left = 'A'
c.score = 3
print(c.label(), c.score, hasattr(c, '__dict__'))
```

Expected output:

```text
incompatible instance layouts
left:A 3 False
```

The two unrelated storage-bearing bases cannot simply be merged by adding an empty slot tuple to their subclass. A consistent C3 order is necessary but not sufficient for class creation. In ordinary multiple inheritance, use at most one independent nonempty slotted layout base; empty-layout mixins can contribute behavior. Shared inherited layouts have additional nuances: do not generalize this example to every possible combination. If in doubt, compose separate objects rather than combine storage layouts. Built-in variable-sized types such as `tuple`, `bytes` and `int` also restrict nonempty slots in subclasses. Avoid implementation-dependent tricks with `__class__` reassignment or manual layout changes. Those are outside this lesson.

## 5. Weak references, dataclasses and public contracts

### 5.1 Weak references are an independent layout capability

A strong reference keeps an object reachable while its owner is reachable. A weak reference does not. Call `weakref.ref(obj)()` to obtain the referent if it still exists, or `None` once it has been cleared. Save the returned object in a local variable before using it; checking and fetching the referent separately can be unsafe if its lifetime changes. Weak references are useful in certain caches, observer registries and metadata associations. They are not a general eviction policy and do not replace explicit resource cleanup.

```python
import weakref

class NoWeak:
    __slots__ = ('key',)

class Weakable:
    __slots__ = ('key', '__weakref__')

class Descendant(Weakable):
    __slots__ = ()

for cls in (NoWeak, Weakable, Descendant):
    obj = cls()
    obj.key = 'A'
    try:
        reference = weakref.ref(obj)
    except TypeError:
        print(cls.__name__, 'not supported')
    else:
        assert reference() is obj
        print(cls.__name__, 'supported')
```

Expected output:

```text
NoWeak not supported
Weakable supported
Descendant supported
```

Include `__weakref__` if clients require weak references and the capability is not inherited. A base that already supports it does not need another declaration. `__weakref__` is not a normal application field to initialize yourself. Supporting weak references is not the same as being hashable: weak-key containers have additional key and equality requirements (13.02). Do not infer immediate destruction from deleting a name. Other owners may keep an object alive, and collection timing differs across interpreters. In 13.14 you will investigate lifetime with controlled evidence.

### 5.2 Dataclass-generated slots

```python
from dataclasses import dataclass, field, fields
from weakref import ref

@dataclass(slots=True, weakref_slot=True)
class Entry:
    key: str
    tags: list[str] = field(default_factory=list)

@dataclass(slots=True)
class Scored(Entry):
    score: int = 0

a = Scored('A', score=3)
b = Scored('B')
a.tags.append('review')
print([f.name for f in fields(Scored)])
print(Scored.__slots__)
print(a.tags, b.tags)
print(hasattr(a, '__dict__'), ref(a)() is a)
assert a == Scored('A', ['review'], 3)
```

Expected output (Python 3.13):

```text
['key', 'tags', 'score']
('score',)
['review'] []
False True
```

`@dataclass(slots=True)` asks the decorator to create and return a class with slots, rather than merely adding generated methods to the original class. Available since Python 3.10. `weakref_slot=True` was added in 3.11 and requires `slots=True`; it supplies weak-reference support. Inherited slot names are excluded from newly generated slots starting in 3.11; use `dataclasses.fields` for field enumeration, not a class's own `__slots__`. Do not combine an explicit manual `__slots__` declaration with `@dataclass(slots=True)` on the same class. A dictionary-bearing parent still changes the result. Use per-instance default factories for mutable fields regardless of layout.

The new class identity matters for decorators, class registries and inheritance. Python's 3.13 documentation warns about zero-argument `super()` inside slotted dataclasses: a method can retain the original class in its closure even though the decorator returns a different class. Test inherited behavior on the target patch; explicit two-argument `super(ActualClass, self)` can resolve that particular problem when the name refers to the final class. A base `__init_subclass__` requiring arguments can also conflict with class creation by the decorator; prefer compatible hooks or avoid that combination. Do not infer that every use of `super` is broken.

### 5.3 Immutability, types and cached properties are separate decisions

```python
from dataclasses import dataclass, field
from functools import cached_property

@dataclass(slots=True, frozen=True)
class Frozen:
    tags: list[str] = field(default_factory=list)

f = Frozen()
f.tags.append('mutable referent')
print(f.tags)

class Total:
    __slots__ = ('values',)

    def __init__(self):
        self.values = (1, 2)

    @cached_property
    def total(self):
        return sum(self.values)

try:
    print(Total().total)
except TypeError:
    print('cached_property requires a mutable instance dictionary')
```

Expected output:

```text
['mutable referent']
cached_property requires a mutable instance dictionary
```

A frozen dataclass restricts ordinary field assignment but does not freeze a referenced list. Hashability still depends on the generated policy and field values, not on slots. A normal property can read from a slot; `functools.cached_property` in its usual implementation needs a mutable instance dictionary for cache storage. A slot-only class can instead store an explicitly managed cached value in a separate slot, with a clear invalidation contract, or compute it on demand. Do not introduce hidden caching without evidence. Type annotations, validators, slots, freezing, caching and equality are distinct dimensions. Changing one does not automatically implement the others.

## 6. Measuring memory correctly

### 6.1 Three different questions

| Question | Tool or measurement | Limitation |
|---|---|---|
| How large is this individual object according to its interpreter? | `sys.getsizeof(obj)` | Shallow; excludes referents and may omit associated allocations. Interpreter-dependent. |
| How much tracked allocation is alive and what peak occurred during this bounded operation? | `tracemalloc.get_traced_memory()` | Only traced blocks; excludes many native allocations, process overhead and tracing overhead itself. |
| How much resident memory does the whole process use? | OS-specific RSS measurement | Includes interpreter, libraries, shared pages and allocator effects; not equivalent to object size or traced bytes. |

`sys.getsizeof` invokes the object's size reporting and accounts for GC overhead if applicable on the interpreter. It may raise `TypeError` for unsupported objects if a default is not supplied. In the next example, inspecting `__dict__` itself may materialize a dictionary on CPython; the numbers are consequently not a fair population benchmark. They are useful diagnostic observations.

```python
import sys

class Plain:
    def __init__(self, value):
        self.value = value

class Fixed:
    __slots__ = ('value',)
    def __init__(self, value):
        self.value = value

payload = list(range(100))
a, b = Plain(payload), Fixed(payload)
assert a.value is b.value is payload
for label, obj in (('plain', a), ('fixed', b)):
    print(label, sys.getsizeof(obj))
print('plain dictionary', sys.getsizeof(vars(a)))
print('payload shallow', sys.getsizeof(payload))
```

Expected observation: four lines with nonnegative byte counts; the two objects share the same payload. No fixed numerical result is required. Adding dictionary and object sizes may still omit class-level structures, shared keys and allocator overhead. Counting each object's payload size separately would double-count the shared list. A full deep-size tool would require graph traversal, deduplication by identity and an ownership policy. It is not necessary for this lesson; later memory/runtime topics cover deeper investigation.

### 6.2 Design a fair population experiment before executing it

Our experiment compares two data classes with identical fields and generated operations, both retaining the same pre-existing payload objects. The independent variable is the `slots` setting. The dependent variables are traced retained bytes and peak bytes above the starting baseline while the records are alive. Hold constant the interpreter executable, platform, object count, payloads, class definitions' field count, list allocation method, tracing setup and test sequence. Use a fresh process per variant and trial. A warm-up instance is created before tracing; it helps avoid some first-instance effects and is part of the disclosed methodology. Do not touch `__dict__` in the population loop. Count the list of references as a common cost in both variants.

```text
child interpreter → definitions and common payloads → warm-up → start tracing
                  → record baseline → reset peak → allocate n records
                  → sample current and peak while records are retained
                  → verify record values → stop tracing → exit child
```

For each variant and count, repeat three times. Use the median current delta, not the best run. Define:

- `D_plain`, `D_slots`: median current traced bytes minus baseline for the equivalent populations.
- `delta = D_plain - D_slots`: observed absolute difference in bytes.
- `delta / n`: average difference per record in this workload; includes common collection effects and is not an exact object header size.
- `100 * delta / D_plain`: percent reduction relative to the plain variant if `D_plain > 0`. A negative value indicates an increase. Report sign, raw bytes and trial variability.

Example arithmetic only: if a hypothetical 10,000-record population has deltas 1,200,000 and 800,000 bytes, the difference is 400,000 bytes, 40 bytes per record and about 33.33% relative to the plain variant. These are invented numbers solely to demonstrate calculation. They are not expected measurements. The actual result depends on the environment and workload.

Under a fixed field count and fixed-size payload references, populating a list of `n` records has Θ(n) record/list storage and Θ(n) construction work in the simple model. Slots change constants, not the order of growth. The number of objects retained may dominate the layout choice. Streaming records rather than retaining them can change live memory growth under suitable downstream requirements, but streaming is not equivalent if consumers need random access or the complete population. Do not optimize until a bottleneck is identified. No time-speedup claim follows from measuring allocated bytes.

## 7. Guided lab A — A validated fixed-shape record

**Difficulty:** Intermediate. **Purpose:** Separate object storage from the public state contract and verify weak-reference support. **Prerequisites:** Sections 2–5, property validation, M09 testing. **Tools:** Python 3.13 and `unittest`, standard library only.

### 7.1 Requirements and design

Implement a small evaluation result with a nonempty canonical ASCII identifier (1–16 characters, uppercase letters and digits), a score in the inclusive integer range 0–100, and an optional weak-reference facility. Input identifiers must be exact strings; trim surrounding whitespace and uppercase ASCII input after checking that the trimmed original contains only ASCII letters/digits. Scores must be exact integers (reject `bool` and subclasses under this deliberately strict domain policy). Wrong type raises `TypeError`; invalid value raises `ValueError`. The identifier is read-only through the supported public interface. The score is mutable through its setter. Reject an invalid update without changing previously valid state. No arbitrary attributes on the base record or the intended closed descendant. A specialized record adds a validated attempt number in 1–3; its identifier and score behavior stay compatible. An open descendant that omits slots is intentionally shown in tests as a counterexample, not part of the supported domain interface.

| Input or operation | Expected result |
|---|---|
| `Result(' a1 ', 0)` | key `A1`, score `0` |
| `r.score = 100` | score becomes 100 |
| `r.score = True` | TypeError, score unchanged |
| `r.score = 101` | ValueError, score unchanged |
| `r.key = 'B'` | AttributeError |
| `r.note = 'x'` | AttributeError on Result |
| `AttemptResult('a', 50, 3)` | key `A`, score 50, attempt 3 |
| `weakref.ref(r)()` | the same live object |

```text
Result class                    AttemptResult class
slots: _key, _score, __weakref__     slots: _attempt
property key (read only)            property attempt (read only)
property score (get/set)                  │ inherits
         ▲────────────────────────────────┘
         │
instance: references to key/score; descendant adds attempt
```

The backing fields are not a security boundary. Contract compliance is evaluated through public operations; direct writes to `_score` are deliberately outside the contract. The constructor uses the same explicit validation as the setter rather than an assertion. Validate every argument before assigning the base state. The descendant validates its own argument before invoking the base constructor. This is a single-threaded teaching example with no transaction or concurrency guarantee.

### 7.2 Implement and execute

Hand-write the validators first. Predict each boundary behavior. Then write the record and descendant. Finally run the suite below. Keep the test expected values independent of the implementation's calculations.

```python
import unittest
import weakref


def canonical_key(value: object) -> str:
    if type(value) is not str:
        raise TypeError('key must be a string')
    key = value.strip()
    if not 1 <= len(key) <= 16 or not key.isascii() or not key.isalnum():
        raise ValueError('invalid key')
    return key.upper()


def bounded_int(value: object, low: int, high: int) -> int:
    if type(value) is not int:
        raise TypeError('exact integer required')
    if not low <= value <= high:
        raise ValueError('outside permitted range')
    return value


class Result:
    __slots__ = ('_key', '_score', '__weakref__')

    def __init__(self, key: str, score: int) -> None:
        normalized = canonical_key(key)
        validated = bounded_int(score, 0, 100)
        self._key = normalized
        self._score = validated

    @property
    def key(self) -> str:
        return self._key

    @property
    def score(self) -> int:
        return self._score

    @score.setter
    def score(self, value: int) -> None:
        self._score = bounded_int(value, 0, 100)


class AttemptResult(Result):
    __slots__ = ('_attempt',)

    def __init__(self, key: str, score: int, attempt: int) -> None:
        validated = bounded_int(attempt, 1, 3)
        super().__init__(key, score)
        self._attempt = validated

    @property
    def attempt(self) -> int:
        return self._attempt


class ResultTests(unittest.TestCase):
    def test_normalization_and_bounds(self):
        self.assertEqual((Result(' a1 ', 0).key, Result('a', 100).score), ('A1', 100))
        self.assertEqual(Result('a' * 16, 1).key, 'A' * 16)

    def test_bad_keys(self):
        for key in ('', 'a b', 'a' * 17, 'ß', 'a-b'):
            with self.subTest(key=key), self.assertRaises(ValueError):
                Result(key, 0)
        with self.assertRaises(TypeError):
            Result(1, 0)

    def test_bad_scores(self):
        for score in (True, 1.0, '1', None):
            with self.subTest(score=score), self.assertRaises(TypeError):
                Result('A', score)
        for score in (-1, 101):
            with self.subTest(score=score), self.assertRaises(ValueError):
                Result('A', score)

    def test_update_and_failed_update(self):
        r = Result('A', 10)
        r.score = 100
        for score, error in ((-1, ValueError), (101, ValueError), (True, TypeError)):
            with self.subTest(score=score), self.assertRaises(error):
                r.score = score
            self.assertEqual(r.score, 100)

    def test_public_key_read_only(self):
        r = Result('a', 0)
        with self.assertRaises(AttributeError):
            r.key = 'B'
        self.assertEqual(r.key, 'A')

    def test_no_dynamic_state(self):
        for r in (Result('A', 0), AttemptResult('A', 0, 1)):
            self.assertFalse(hasattr(r, '__dict__'))
            with self.assertRaises(AttributeError):
                r.note = 'x'

    def test_weakref(self):
        for r in (Result('A', 0), AttemptResult('A', 0, 1)):
            self.assertIs(weakref.ref(r)(), r)

    def test_independent_instances(self):
        a, b = Result('A', 1), Result('A', 1)
        a.score = 2
        self.assertEqual(b.score, 1)
        self.assertIsNot(a, b)

    def test_descendant_contract(self):
        r = AttemptResult(' a ', 50, 3)
        self.assertEqual((r.key, r.score, r.attempt), ('A', 50, 3))
        r.score = 0
        self.assertEqual(r.score, 0)
        for attempt in (0, 4):
            with self.assertRaises(ValueError):
                AttemptResult('A', 0, attempt)
        with self.assertRaises(TypeError):
            AttemptResult('A', 0, True)

    def test_open_descendant_counterexample(self):
        class Open(Result):
            pass
        r = Open('A', 0)
        r.note = 'allowed'
        self.assertEqual(vars(r), {'note': 'allowed'})
        self.assertEqual(r.key, 'A')


if __name__ == '__main__':
    unittest.main()
```

Expected: ten passing tests. Observe both the public attribute contract and layout capability. These tests are not a proof against all possible direct manipulation or malicious subclassing. They intentionally contain invalid operations to test runtime errors. Copy only the implementation (before `ResultTests`) into the positive static-checker fixture, and verify that a separate `Result('A', 'bad')` call is rejected by the configured checker. Boolean rejection is runtime-specific here: a checker may accept `bool` where `int` is annotated. Do not change that annotation to `Any` to conceal diagnostics.

### 7.3 Trace and debug

Trace `AttemptResult(' a ', 50, 3)`: the subclass validates 3, invokes the base initializer through `super`, normalizes the key and validates the score, assigns base slots and then assigns `_attempt`. The caller gets the constructed object only if initialization completes normally. `r.score = 101` invokes the class's property setter, whose validator raises before writing `_score`. Attribute access does not need a dictionary; the property reads the installed slot descriptor. If a new descendant forgets to initialize a slot, `hasattr` is false even though the slot declaration exists. If a base initializer is omitted, the descendant may expose uninitialized inherited state. Trace MRO and actual assignments before guessing at an allocator issue.

Introduce one deliberate fault: change the score setter's upper bound from 100 to 99. Predict which test should fail. Restore the code and rerun every test. Next, temporarily remove the base's `__weakref__` name and observe the weak-reference failure. Do not modify the test expectations to accommodate either defect.

### 7.4 Acceptance and deliverables

Deliver the script, normal and invalid case results, independent explanation of per-instance storage, a failing-and-repaired test log, and a short typed-contract report. All ten tests must pass after restoration; add one independent test for deleting a public attribute and one for a subclass with empty slots. Explain why the deliberately open descendant is not a failure of Python slots. The fixed number of references makes base state O(1) for the bounded domain, excluding referenced payloads and class metadata; validation cost is O(k) in the unbounded input string length due to trimming, so a real untrusted transport must impose a size limit before parsing. All data are synthetic, no I/O is performed, and no external resources need releasing. Exit the process when done.

## 8. Guided lab B — Measure equivalent dataclass populations

**Difficulty:** Intermediate to advanced. **Purpose:** Decide whether a representation change is useful using reproducible measurements and behavioral parity tests. **Prerequisites:** Dataclasses, Sections 5–6, local scripts, command-line arguments, basic unit testing. **Tools:** `dataclasses`, `tracemalloc`, `subprocess`, `statistics`, `json`, `platform`, `unittest`; standard library only.

### 8.1 Contract and bounded experiment

Both model variants contain `key: str` and `score: int`, with identical generated dataclass behavior for same-class equality, repr and mutability. The synthetic population uses exactly the same shared string and small integer for all records. This is a controlled storage-overhead experiment, not realistic inference memory use. The payload is trusted fixture data; annotations do not validate it. We deliberately keep default plain-class weak-reference support and do not opt into weak references in the slotted class; this is a comparison of those exact configurations, not a claim of identical feature support. If weak references are required, add `weakref_slot=True` in an independent variant and rerun the measurement. Distinguish field behavior parity from complete API compatibility.

| Experiment parameter | Policy |
|---|---|
| Population | 1,000, 5,000 and 10,000 objects by default |
| Maximum per worker | 20,000 objects |
| Trials | 3 fresh processes per count and representation |
| Shared payload | `('record-A', 7)` created before tracing |
| Result | JSON per worker: kind, n, retained delta, peak delta |
| Success | Exact count and endpoint values verified; peak ≥ current ≥ 0; compare medians |
| Safety | Sequential workers, 30-second per-child timeout, no shell, no network |

The list is retained until sampling; no object escapes the measurement function. Stop tracing in `finally`, including on errors. A worker that is already tracing is rejected to avoid disrupting an existing tracing session. The script rejects arbitrary worker kinds and counts before allocation; the CLI accepts only the fixed modes shown. Save this block as `layout_lab.py`. Run `python layout_lab.py --test` for the embedded tests and `python layout_lab.py` for the actual population measurements. The no-argument mode runs the experiment; `--worker plain 1000` is an internal/debugging mode. Use the same interpreter for all runs; do not start this script with `-X tracemalloc` or a tracing environment variable.

```python
from dataclasses import dataclass, fields
import json
import platform
import statistics
import subprocess
import sys
import tracemalloc
import unittest
import weakref


@dataclass
class PlainRecord:
    key: str
    score: int


@dataclass(slots=True)
class SlottedRecord:
    key: str
    score: int


CLASSES = {'plain': PlainRecord, 'slots': SlottedRecord}
COUNTS = (1000, 5000, 10000)
TRIALS = 3
MAX_COUNT = 20000


def measure(kind: str, n: int) -> dict[str, str | int]:
    if kind not in CLASSES:
        raise ValueError('unknown layout')
    if type(n) is not int:
        raise TypeError('exact integer count required')
    if not 1 <= n <= MAX_COUNT:
        raise ValueError('count outside lab bounds')
    if tracemalloc.is_tracing():
        raise RuntimeError('use a fresh non-tracing interpreter')
    cls = CLASSES[kind]
    key, score = 'record-A', 7
    warmup = cls(key, score)
    assert (warmup.key, warmup.score) == (key, score)
    del warmup
    tracemalloc.start(1)
    try:
        baseline, _ = tracemalloc.get_traced_memory()
        tracemalloc.reset_peak()
        records = [cls(key, score) for _ in range(n)]
        current, peak = tracemalloc.get_traced_memory()
        if len(records) != n or any(
            (record.key, record.score) != (key, score) for record in records
        ):
            raise RuntimeError('population contract violated')
        return {'kind': kind, 'n': n,
                'current': current - baseline, 'peak': peak - baseline}
    finally:
        tracemalloc.stop()


def compare() -> None:
    print(platform.python_implementation(), platform.python_version(), platform.machine())
    print('n plain_current slots_current plain_peak slots_peak difference percent')
    for n in COUNTS:
        samples: dict[str, list[dict[str, str | int]]] = {'plain': [], 'slots': []}
        for trial in range(TRIALS):
            order = ('plain', 'slots') if trial % 2 == 0 else ('slots', 'plain')
            for kind in order:
                run = subprocess.run(
                    [sys.executable, __file__, '--worker', kind, str(n)],
                    check=True, capture_output=True, text=True, timeout=30,
                )
                row = json.loads(run.stdout)
                if (row['kind'], row['n']) != (kind, n):
                    raise RuntimeError('worker identity mismatch')
                if not 0 <= row['current'] <= row['peak']:
                    raise RuntimeError('inconsistent measurement')
                samples[kind].append(row)
        # Each worker emits integer byte counts. Compute from raw measurements.
        p = statistics.median(int(r['current']) for r in samples['plain'])
        s = statistics.median(int(r['current']) for r in samples['slots'])
        pp = statistics.median(int(r['peak']) for r in samples['plain'])
        sp = statistics.median(int(r['peak']) for r in samples['slots'])
        difference = p - s
        percent = f'{100 * difference / p:.2f}%' if p > 0 else 'undefined'
        print(n, p, s, pp, sp, difference, percent)
        print('  raw:', json.dumps(samples, sort_keys=True))


class LayoutTests(unittest.TestCase):
    def test_field_parity(self):
        self.assertEqual([f.name for f in fields(PlainRecord)], ['key', 'score'])
        self.assertEqual([f.name for f in fields(SlottedRecord)], ['key', 'score'])
        for cls in CLASSES.values():
            r = cls('x', 3)
            self.assertEqual((r.key, r.score), ('x', 3))
            self.assertEqual(r, cls('x', 3))
            r.score = 4
            self.assertNotEqual(r, cls('x', 3))

    def test_layout_difference(self):
        a, b = PlainRecord('x', 3), SlottedRecord('x', 3)
        self.assertTrue(hasattr(a, '__dict__'))
        self.assertFalse(hasattr(b, '__dict__'))
        a.note = 'x'
        with self.assertRaises(AttributeError):
            b.note = 'x'

    def test_weakref_difference(self):
        a, b = PlainRecord('x', 3), SlottedRecord('x', 3)
        self.assertIs(weakref.ref(a)(), a)
        with self.assertRaises(TypeError):
            weakref.ref(b)

    def test_independent_objects(self):
        for cls in CLASSES.values():
            a, b = cls('x', 3), cls('x', 3)
            a.score = 9
            self.assertEqual(b.score, 3)
            self.assertIsNot(a, b)

    def test_measure_structure(self):
        for kind in CLASSES:
            result = measure(kind, 16)
            self.assertEqual((result['kind'], result['n']), (kind, 16))
            self.assertIs(type(result['current']), int)
            self.assertIs(type(result['peak']), int)
            self.assertLessEqual(0, result['current'])
            self.assertLessEqual(result['current'], result['peak'])
            self.assertFalse(tracemalloc.is_tracing())

    def test_bad_kind(self):
        with self.assertRaises(ValueError):
            measure('unknown', 1)

    def test_bounds(self):
        for n in (0, -1, MAX_COUNT + 1):
            with self.assertRaises(ValueError):
                measure('plain', n)
        for n in (True, 1.0):
            with self.assertRaises(TypeError):
                measure('plain', n)

    def test_existing_tracer_preserved(self):
        tracemalloc.start()
        try:
            with self.assertRaises(RuntimeError):
                measure('plain', 1)
            self.assertTrue(tracemalloc.is_tracing())
        finally:
            tracemalloc.stop()


if __name__ == '__main__':
    args = sys.argv[1:]
    if args == ['--test']:
        unittest.main(argv=[sys.argv[0]])
    elif len(args) == 3 and args[0] == '--worker':
        if not args[2].isascii() or not args[2].isdigit() or len(args[2]) > 5:
            raise SystemExit('invalid count')
        print(json.dumps(measure(args[1], int(args[2]))))
    elif not args:
        compare()
    else:
        raise SystemExit('use no arguments, --test, or --worker KIND COUNT')
```

Expected: eight unit tests in `--test` mode. In measurement mode there are three summary rows and three sets of raw samples, with six raw samples per count. All 18 workers use the same executable and terminate. Numerical observations vary; the acceptance criterion is not that slots must win. Do not add `assert s < p` to the behavioral tests. That would convert a hypothesis about a workload into a misleading universal correctness assertion. The program uses a fixed-size local JSON protocol between its own workers. It is not a hardened remote JSON service and assumes the temporary script and local interpreter are trusted. A failure in a worker, invalid JSON, or timeout stops the experiment rather than silently dropping a trial.

### 8.2 Reading the results

Create an evidence table with one row per `n`, columns for each raw current/peak triplet, median, absolute delta, per-record delta and percentage. Report min–max variation across runs. Distinguish the two medians: current allocation at the sample and peak before it. The records' validation traversal happens after sampling, so the measured phase is allocation, not the whole workload. Some diagnostic instrumentation and temporary list growth are included. `tracemalloc` does not measure its own tracking structures in the reported traced bytes and does not capture all process allocations. Do not interpret the result as saved RSS, GPU memory, system cost or guaranteed savings in every interpreter.

Now design a controlled extension: introduce `weakref_slot=True` on the slotted variant, change the weak-reference expectation intentionally to reflect the new public requirement, and retain the original baseline results. Run the same counts and compare. This is a change to the experiment's contract, not weakening tests to hide a defect. In a second experiment create a unique payload per record using the same procedure for both layouts. Explain why the overhead fraction may change when payloads dominate. Keep the cap; if the machine is resource constrained use a smaller documented cap and identical counts for both variants. Do not stress the machine until it runs out of memory.

### 8.3 Debugging and completion

A surprisingly small or negative reduction is not automatically a failed lab. Check whether a dictionary-bearing base was introduced, whether you materialized dictionaries in one variant only, whether payload construction was moved inside tracing for one variant, and whether process environments differ. Record the actual measurement even if it contradicts your expectation. For static checking, extract the two dataclasses and `measure` implementation as a positive fixture; type the test inputs as appropriate in separate negative fixtures. The orchestration's decoded JSON is a dynamic boundary and intentionally not a strict static fixture. In production, parse and validate the complete response schema before trusting it. Do not claim this lab verifies a whole external interface.

Deliver raw trial data, calculated table, test results, version/platform/build, documented experiment limits, a one-paragraph recommendation and a comparison with a weak-reference-compatible variant. Run the original tests and introduce a controlled defect, such as removing `slots=True`; verify that the layout test fails even if the field tests still pass. Explain why behavioral parity and representation compatibility are separate. Exit all child processes and stop tracing on every path. No generated files are required beyond local temporary script/evidence; remove or retain those only as authorized.

## 9. Engineering analysis and appropriate use

### 9.1 When fixed-shape records make sense

| Scenario | Consider | Reasoning |
|---|---|---|
| Thousands of small, homogeneous in-memory feature or token metadata records | Slotted dataclass or manual slotted class | Shape is stable; measure allocation differences and confirm consumers. |
| A few service objects, model clients, adapters | Ordinary class first | Storage optimization is unlikely to dominate network, model or native memory. |
| Framework objects receiving dynamic instrumentation | Ordinary class or documented compatible hybrid | Dynamic attributes, weakrefs, introspection and decorators may be required. |
| Read-only configuration record | Frozen dataclass with optional slots | Mutability policy and layout chosen separately; nested state still needs review. |
| Dense numerical data | Array/column-oriented representation | Python slots still hold references; vectorized or primitive storage may be more suitable. |
| A large collection held only to process it once | Streaming/bounded batching | Lifetime and materialization may dominate per-object overhead. |
| Weak-reference-backed observer or identity registry | Explicit weakref capability | Test exact host layout and key semantics; do not accidentally make referents immortal by other references. |

These are illustrative engineering contexts, not claims that any particular external framework implements these layouts. Data engineering uses many small records for parsing and transformation; backend services may model request metadata; ML/MLOps evaluation can hold results and sample metadata; agent systems can store local step descriptors; AI infrastructure needs to understand whether pressure is Python heap, native library, accelerator or process memory. Reducing Python object overhead does not reduce an LLM's token usage, GPU tensor sizes or remote model charges by itself. DevOps/SRE operators monitor service RSS and allocation trends; a lab trace is only one part of their evidence. Later M21 and runtime engineering modules own systematic profiling, build-level details and production optimization.

### 9.2 Cost model and architecture decision

For a fixed number `f` of fields and `n` live instances, a simplified representation cost is `class_metadata + n * per_instance_overhead + n * reference_storage + shared_or_unique_payload_cost + container_cost`. It is a reasoning model, not an exact CPython formula. An ordinary class may share dictionary keys; slot descriptors themselves occupy class-level storage. For small `n`, class overhead and compatibility costs may outweigh any per-instance reduction. For large `n`, the common payload and retention strategy still matter. Allocation and attribute access timings depend on optimization, hardware and workload; this lesson measures memory only. The appropriate decision requires an observed budget and comparable workload, not a slogan that slots are faster.

A design-review sequence: first define domain invariants and field interfaces; second inventory consumers (`vars`, dynamic fields, weak references, caching, subclassing, serialization and generated classes); third write characterization tests that express supported behavior; fourth implement the candidate and compare like-for-like; fifth measure under a fixed workload; sixth decide and document trade-offs. If public consumers rely on dictionary export, provide an explicit mapping method based on declared fields (or dataclass field metadata) and version the interface where needed. Do not simply remove `__dict__` and declare all failures irrelevant. Copy and serialization compatibility receive a deeper treatment in 13.13; do not use untrusted pickle data as a shortcut.

### 9.3 Design review questions for a migration

| Review item | Evidence required |
|---|---|
| Are attributes fixed and initialized on all successful construction paths? | Constructor and missing/deletion tests. |
| Does a base class add unexpected layout capabilities? | MRO, per-class declarations, actual instances. |
| Do dependent APIs use dictionaries, weakrefs or cached properties? | Tests on actual supported consumers. |
| Is a layout optimization conflated with immutability or security? | Explicit public mutation contract and boundary validation. |
| Are memory measurements fair and reproducible? | Raw repeated samples, same input, same executable, separate processes. |
| Is the benefit material for the service objective? | Workload-specific target, measured delta and compatibility cost; no fixed universal threshold. |

## 10. Systematic debugging and refactoring

Start with a small failing object and a specific operation, not a large production heap. Capture the exception type, requested attribute, actual receiver type and minimal input. Inspect `type(obj).__mro__`, the class mappings via `vars(cls)`, slot declarations per defining class and whether the particular instance has a dictionary. For descriptors, use `inspect.getattr_static` when the objective is inspection without invoking getters. `hasattr` performs normal attribute access and can execute user code; only use it on trusted lab objects. Never dump whole instance contents of a service containing credentials or user records. For a failing property, trace setter validation and backing slot name. For memory, repeat the exact allocation phase before changing more than one factor.

| Symptom | Likely reason | Investigation / repair |
|---|---|---|
| `AttributeError` assigning a new field | No instance dict and no matching writable slot/descriptor | Add a deliberate field at class definition, or use a flexible representation if required. |
| `AttributeError` reading a declared slot | Not initialized, deleted, shadowed, or wrong receiver | Trace initialization and MRO; test deletion contract. |
| `TypeError` from `vars(obj)` | No instance dictionary | Use explicit supported field export, not `vars` on every object. |
| Dictionary still exists after adding slots | Plain ancestor, omitted slots in child, or explicit `__dict__` | Inspect all bases and test real instances. |
| `TypeError` creating multiple-inheritance class | Incompatible layout or MRO | Separate the two issues; use stateless empty slots or composition. |
| `TypeError` from `weakref.ref` | No weak-reference facility | Add support at the appropriate class, not twice. |
| `TypeError` on cached property | No mutable instance dictionary | Use explicit bounded cache or ordinary property; test invalidation. |
| Slotted dataclass `super` failure | Returned class differs from closed-over class | Verify target version and use compatible explicit delegation. |
| Memory result differs from expectation | Payload, warmup, dictionary materialization or process variation | Keep raw trials, repeat controlled experiment, report uncertainty. |

### 10.1 Small before-and-after refactor

A dictionary-exporting API cannot keep its old implementation unchanged when moved to a dictionary-free class. Instead keep the contract at the domain boundary.

```python
from dataclasses import dataclass

@dataclass
class OldRecord:
    key: str
    score: int

    def export(self) -> dict[str, str | int]:
        return {'key': self.key, 'score': self.score}

@dataclass(slots=True)
class NewRecord:
    key: str
    score: int

    def export(self) -> dict[str, str | int]:
        return {'key': self.key, 'score': self.score}

for cls in (OldRecord, NewRecord):
    r = cls('A', 7)
    out = r.export()
    assert out == {'key': 'A', 'score': 7}
    out['score'] = 99
    assert r.score == 7
print('explicit export contract preserved')
```

Expected output: `explicit export contract preserved`. This preserves the supported export behavior for the demonstrated field types, not nominal class identity or arbitrary extension attributes. If the original documented contract was `vars(record)` exposing all extra fields, this refactor would be a breaking change. Do not pretend otherwise. In an actual project, first capture the original behavior with tests, then make a focused change and run the full suite. For mutable nested fields, the export ownership/copying policy needs its own specification (13.13).

## 11. Independent programming exercises (unsolved)

Attempt these without AI-generated solutions. All exercises use Python 3.13, the standard library, local synthetic inputs and bounded populations. Start by writing a contract and expected cases, then implement, run tests, introduce one fault, restore, and record evidence. Use a separate positive checker fixture and separate negative fixture where applicable. No external resources are acquired except those explicitly needed for the measurement experiment; stop tracers and wait for child processes. No new curriculum directories are required.

### Exercise 1 — Layout detective (foundational)

**Purpose:** Predict the effect of inherited layout before execution. **Prerequisites:** Sections 3–5; 13.09. Create a slotted base with one declared field, a descendant with one additional field, an empty-slot descendant, an ordinary descendant, and a hybrid descendant explicitly allowing a dictionary. Create a stateless mixin with empty slots and a method returning the base field. Compose it through multiple inheritance with the base. Use only small literal values. For each class, record whether arbitrary attribute assignment, `vars`, inherited-field read/write and `weakref.ref` succeed or fail. Include an instance with an uninitialized slot and one with a deleted slot. Repeat the hierarchy with weak-reference support added to the base. Predict each row before writing the code. Hint 1: class declarations describe additions, not removal of inherited facilities. Hint 2: distinguish absence of a field value from absence of the descriptor. Acceptance: a table of predicted and actual outcomes, matching observations or explained corrections, tests for instance state isolation and a valid empty-slot mixin. Explain one incompatible layout example without depending on exact error message text.

### Exercise 2 — Slotted mutable counter (intermediate)

**Purpose:** Separate validation and storage. **Prerequisites:** lab A and 13.06. Model a `BatchCounter` with read-only `batch_id`, mutable `processed`, and read-only capacity 1–1,000. ID must be nonempty ASCII alphanumeric, at most 12 characters after trimming; preserve uppercase canonical form. Count starts at zero; `add(amount: int)` accepts exact positive integers only, rejects overflow without mutation, returns new count. No dict, weakref enabled. `reset()` explicitly sets count to zero. Example: capacity 3, add 2 → 2, add 2 → ValueError and count still 2; reset → 0. Hint 1: validate before assignment. Hint 2: use backing slot names distinct from property names. Acceptance: tests for 1 and 1,000 capacity, exact capacity, overflow, wrong type, bool, invalid ID, repeated reset, no dynamic attribute, weakref, independent objects. Document O(1) bounded count state and the input-length cost of ID normalization. No security claims about private backing fields.

### Exercise 3 — Compatible dataclass alternatives (intermediate)

**Purpose:** Compare generated fields, equality, shallow immutability and weak-reference support. **Prerequisites:** M10.08–10 and 13.02. Design plain and slotted dataclasses for a synthetic `FeatureSpec` with name and a per-instance list of tags. An optional frozen variant must explicitly state whether nested mutation is allowed. Add a slotted derived class with one extra field and inspect `dataclasses.fields`. Demonstrate same-class equality and compare distinct classes without assuming cross-class value equality. Use weakrefs in the variant that requires them. Example: adding a tag to A does not change B; an ordinary assignment to a frozen field is rejected, but a mutable referenced list may still change. Hint: default factories, `slots=True`, `weakref_slot=True` and freezing are independent settings. Acceptance: valid/invalid field-operation tests, explicit field-export contract, no accidental shared defaults, a compatibility table and static/runtime distinction. Do not invent an unsafe hash for a model with mutable equality fields.

### Exercise 4 — Measurement and decision under constraints (advanced)

**Purpose:** Independently design a controlled experiment rather than copy a benchmark. **Prerequisites:** lab B and M05 complexity. Build a fresh script comparing equivalent two-field records under two workloads: shared payload and separately created short payloads. Use 100, 1,000 and 5,000 instances; three independent trials per variant/count. Cap at 10,000 per process, execute sequentially, use a timeout and release tracers. Measure shallow object size separately from population traces. In each comparison ensure the same data, ownership, feature support and validation policy; either enable weakrefs in both or explain why a variant differs. Example output columns: variant, n, trial, current delta, peak delta, interpreter, workload. Hint 1: precreate payloads for the shared case, create both sets identically for the unique case. Hint 2: vary one factor at a time and compare median rather than minimum. Acceptance: all trials and raw numbers preserved, independently calculated differences, a bounded reproducible command, at least one compatibility test that catches missing slots, and a justified decision even if savings are negligible. No required positive percentage; do not extrapolate to accelerator or RSS memory. Record deviations and cleanup evidence.

## 12. Integrated mini-application — Local evaluation metadata buffer

**Difficulty:** Advanced within the lesson. **Status:** Independent specification; implementation intentionally not supplied. **Purpose:** Integrate correct object layout, data modelling, state isolation, bounded memory, public export and evidence-based engineering decisions. This is not the module's custom collection project, which remains in its designated `Projects/` file.

### 12.1 Requirements and architecture

Build a local in-memory buffer that stores at most 256 synthetic evaluation rows. Each row contains a canonical identifier (ASCII alphanumeric, 1–16 uppercase characters after trimming) and a score in the inclusive range 0–100 (exact integer). Define a plain record and a slotted record with equivalent public field values, validation and an explicit export method; both should support weak references for the diagnostic registry. Choose either immutable value records or controlled mutation and specify the policy. The buffer accepts one record at a time, preserves insertion order and duplicates, rejects over-capacity before mutation, and exposes a snapshot as a tuple of exported fresh dictionaries (not references to internal dictionaries). A rejected record or append must leave the previous buffer contents unchanged. No private data, disk persistence, network or concurrency. The buffer owns strong references to its rows; an optional weak-reference diagnostic holds only weak references and must not keep rows alive itself. The observer is not an eviction system.

```text
synthetic input → validation → plain OR slotted row
                                │
                                ▼
                         bounded buffer (≤256)
                                │
                         snapshot/export
                                └─ optional weak-reference observer (no ownership)
```

Use explicit composition for the buffer rather than inheriting the record layout. The storage strategy is chosen during construction. Build contract tests using each implementation. Separately benchmark larger synthetic populations (up to 10,000 records in each worker) so the tiny buffer cap is not misrepresented as a production-scale memory experiment. Reuse the methodology of lab B, not its unvalidated toy payload contract. Document the feature differences between representations and ensure the benchmark compares the same validation and weakref policy. No fixed performance result is required.

### 12.2 Acceptance tests

| ID | Condition | Required behavior |
|---|---|---|
| META-01 | Both variants, `(' a ', 0)` and `('B', 100)` | Same canonical field export. |
| META-02 | Missing/invalid identifier, score -1/101/True | Explicit errors, no accepted state change. |
| META-03 | Two equivalent rows inserted, including duplicate keys | Both preserved in insertion order. |
| META-04 | Append 256 valid rows, then another | First 256 retained, next rejected without mutation. |
| META-05 | Mutate exported dictionary | Existing stored state unaffected for primitive fields. |
| META-06 | Two buffers | Operations in one leave the other unchanged. |
| META-07 | Layout introspection | Slotted record lacks dict and both variants support weakrefs. |
| META-08 | Measurement | Same workload, separate processes, three trials each, raw data and correct arithmetic. |
| META-09 | Deliberate layout or validation defect | Original tests fail; restored tests pass. |

### 12.3 Implementation sequence and deliverables

First write record contracts and tests without choosing storage. Then implement both representations and confirm parity. Next implement the buffer with a private list, explicit capacity check and snapshot operation; test independent state and invalid append. Add weak-reference capability tests without depending on immediate collection. Design and run bounded measurements in separate processes; document the result and any compatibility gap. A list append is amortized O(1) in the ordinary list model, snapshot generation is Θ(n) for `n` bounded primitive records, and retained memory grows with live rows and references. Write an ADR describing whether the measured difference justifies changing representation and what clients would need to migrate. Deliver implementation, tests, raw trace data, a short local run guide, ADR and completion evidence. This project is single-process domain logic; no enterprise deployment or persistence claims are made. Use the actual approved templates when available.

## 13. Knowledge assessment

Answer independently before consulting the lesson again. For reasoning questions, provide a prediction and an experiment or counterexample. For measurement questions, use raw data rather than assumed savings. These questions are intentionally unsolved.

1. Distinguish class namespace, instance namespace, attribute and referent.
2. Why is `__slots__ = ('key',)` different from an annotation `key: str`?
3. Why is `('key')` not a one-element tuple, and why does a single string nevertheless work as a slot declaration?
4. What happens when a declared slot is read before assignment or after deletion?
5. Explain the descriptor lookup path for reading a slot and what is shared between instances.
6. Why can a mutable list be shared by two distinct slotted instances?
7. Why does `vars` fail on an object without a dictionary?
8. Predict the effect of adding slots to a subclass of a plain base.
9. Predict the effect of omitting slots in a subclass of a slotted base.
10. When is `__slots__ = ()` appropriate for a mixin?
11. Why can two independent storage-bearing bases fail class creation even with a valid MRO?
12. What happens if a matching slot descriptor and dictionary entry coexist in a hybrid instance?
13. Why should a manual slot not share its name with a class default?
14. What does `__weakref__` provide, and why does it not guarantee hashability?
15. Why is deleting a local variable insufficient evidence of destruction?
16. Contrast manual slots, `dataclass(slots=True)`, `weakref_slot=True` and `frozen=True`.
17. Why use `dataclasses.fields` rather than `__slots__` to enumerate dataclass fields?
18. Why can class replacement by a dataclass decorator affect `super()` or a registration hook?
19. Why is `cached_property` not normally compatible with a dict-free instance?
20. Explain the distinction between shallow size, traced peak and RSS.
21. Given measured current deltas of 1,500,000 and 1,000,000 bytes at 10,000 records, calculate the absolute and per-record differences and percentage relative to plain.
22. Why should both layout variants run in fresh processes with identical payloads? What does the experiment exclude?
23. Describe a case in which slots are a poor design choice even when measured memory is lower.
24. Design a test that would catch an unintended return of `__dict__` without relying on machine-specific byte sizes.

## 14. Mastery verification and reproducible completion evidence

The following seven lesson-level gates are proposed instructional criteria. They do not replace the approved shared or stage-level completion policies. A failed correctness or safety gate blocks learner completion until remediation. Completing the reading alone is not evidence of mastery.

| Gate | Independent evidence | Pass condition / remediation |
|---|---|---|
| G1 Concepts | Explain reference diagrams, dictionary storage, slots and descriptors aloud without AI. | Correctly distinguish logical storage from implementation details; revisit §§2–3 if confused. |
| G2 Inheritance | Exercise 1 prediction table and actual hierarchy tests. | Explain dictionary/weakref inheritance and layout conflicts; revisit §§4–5 for discrepancies. |
| G3 Public contract | Lab A and independent counter implementation. | All required boundary, mutation and isolation tests pass; no validation hidden in assertions. |
| G4 Compatibility | Dataclass exercise and parity tests. | Explain layout, frozen behavior, weakrefs and generated class replacement; document breaking interfaces. |
| G5 Measurement | Lab B plus independent repeated experiment. | All samples preserved, fair controls, correct deltas, no universal speed/size claim. |
| G6 Integrated design | Mini-application acceptance IDs and ADR. | Each required ID passes; bounded resources, explicit ownership and supported interfaces. |
| G7 Independent defense | Reimplement one variation without AI, inject defect and repair; answer assessment. | Explain all changes and diagnose a new failure from evidence; target at least 20/24 correct with no unresolved critical misconception. |

Record for each run: date, interpreter implementation and patch, platform/machine, debug/free-threaded build status if known, interpreter flags, dependency list (standard library only for runtime), checker version/configuration if used, exact input/cap, script revision or hash, command, expected output, observed output, exit code, tests, actual raw memory samples, calculations, controlled defect and failing test, restoration result, and remaining limitations. Use the approved completion-evidence and test-plan templates when available. Never put real records or credentials into a report. A runtime pass does not prove static type correctness; a checker pass does not prove an invariant. A measurement in one environment is not evidence for another.

For AI-assisted review, first design independent expected results. If AI proposes `__slots__` as a blanket fix, require it to identify consumer assumptions and offer a testable baseline. Inspect every change, especially inherited layout, deletion and mutable defaults. Reject fabricated benchmark numbers, assertions tied to a single runtime's header size, hidden weakening of tests or dropped trials. Hold out an independent test for missing weak-reference capability or invalid updates. After the review, defend the actual code and measurements yourself without AI. Record what was not measured instead of claiming readiness. No expensive services or tools are necessary.

## 15. Summary and subsequent lesson

Slots are a class-level storage declaration implemented through descriptors, not a different kind of Python object, not a type-enforcement mechanism and not a sandbox. A compatible hierarchy can avoid the ordinary instance dictionary, but inherited facilities, weakrefs and dataclass configuration matter. The memory effect depends on the interpreter, payload, retention pattern, population and measurement method. Choose representation only after correctness, public API compatibility and actual evidence are clear.

Next scheduled lesson: `13-copying-pickling-and-object-lifecycle-hooks.md` in the same subcategory. There you will distinguish aliasing and copying, reconstruct object state through documented hooks and assess serialization safety. Keep the reference diagrams and explicit export policy from this lesson. Later `14-python-object-model-and-garbage-collection.md` deepens reachability and lifecycle behavior. Full runtime profiling, allocator internals and interpreter-specific optimization are deferred to their owning later modules. Do not proceed on the basis of an unchecked prerequisite or unverified mastery claim.
