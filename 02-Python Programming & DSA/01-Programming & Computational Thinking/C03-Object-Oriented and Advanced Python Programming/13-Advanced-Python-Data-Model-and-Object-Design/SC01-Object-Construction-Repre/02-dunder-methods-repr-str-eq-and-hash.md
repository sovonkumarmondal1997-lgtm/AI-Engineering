# Python Special Methods: Representation, Equality and Hashing

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**Subcategory:** `SC01-Object-Construction-Representation-and-Comparison/`  
**Lesson:** 13.02 — `02-dunder-methods-repr-str-eq-and-hash.md`  
**Design inventory:** 51/69 category · 02/20 module  
**Learning baseline:** Python 3.13; standard library only  
**Estimated study time:** 3–4 hours including guided labs (planning estimate; independent remediation may take longer)

## 1. Purpose and learning outcomes

In lesson 13.01 you studied how objects come into existence and acquire valid initial state. Now suppose two separately constructed objects represent the same dataset version. Should a cache treat them as one key or two? Should a log display every field of the object, including a credential? What should happen when the key is compared with an integer? Python's data model gives you the mechanisms to answer these questions consistently.

This lesson develops four connected contracts: developer-oriented display, user-oriented display, value equality, and hashability. These contracts are public behavior, not merely formatting or performance features. A defective key can lead to missed cache hits, incorrect deduplication, and incorrect reuse of results. A defective representation can disclose secrets. Correct design starts with deciding which fields identify the value and which are incidental.

By the end, you should be able to:

- Explain how special methods connect ordinary Python operations to class behavior.
- Implement `__repr__` and `__str__` with clear, bounded, non-sensitive output and correct return types.
- Distinguish identity, aliasing, entity identity and value equality; select suitable equality fields.
- Trace equality dispatch, including `NotImplemented`, subclass priority, and the identity fallback; distinguish the operator from a direct method call.
- Explain reflexivity, symmetry and transitivity for an intended equivalence relation, including relevant counterexamples.
- Derive the equal-values/equal-hashes implication and the lifetime stability requirement; implement a consistent hash or explicitly disable hashing.
- Demonstrate dictionary and set behavior using independently constructed equal keys, unequal colliding keys and deliberately broken mutable keys.
- Compare handwritten methods with dataclass-generated behavior, including field flags and frozen-model limitations.
- Verify contracts independently using normal, boundary, invalid, and defect-injection tests; justify an engineering design choice without AI assistance.

### 1.1 Curriculum connections and admission diagnostic

| Prior knowledge | Predict or implement without AI | Remediation |
|---|---|---|
| C01 M02: references, identity, mutability, strings, dictionaries and sets | Draw `a = []; b = a; c = []`; identify which references alias. Explain why a list cannot be a dict key. | Review 02.11–12, 02.15–21. |
| C01 M04–05: functions, contracts, collections, complexity | Explain why a function can have multiple valid inputs with the same output. Define an independent expected result for deduplication. | Revisit function contracts, grouping and complexity. |
| C02 M06: validation and exceptions | Write checks that reject an integer where text is required and an empty string where nonempty text is required. | Revisit boundary checks and specific exceptions. |
| M10.01–07: classes, instance/class attributes and inheritance | Create two independent instances with a method; override a method in a subclass. | Review method binding and inheritance. |
| M10.08–10: value models, dataclasses and frozen fields | Explain why a frozen object holding a list does not freeze that list. | Review default factories and model validation. |
| M11.01, 11.08–09: annotations, `object`, narrowing | Explain why `other: object` is appropriate for equality and why annotations alone do not validate inputs. | Review static vs runtime checking. |
| M13.01: object construction and invariants | Describe how invalid construction should fail before a value is published. | Revisit construction and validation. |
| M08/M09 basics; Computer Fundamentals | Run a Python script and a unit test; distinguish an object reference from a persistent identifier. | Review local environment, testing and memory basics. |

Do not infer mastery from the file-design sequence. Pass these small diagnostics before proceeding. The next lesson, 13.03, owns ordering, reflected ordering comparisons and `functools.total_ordering`; 13.04 owns container protocols; 13.05 owns numeric operations; 13.11 owns detailed lookup rules; 13.12–14 own memory, reconstruction and lifetime. The M13 custom collection project consumes the contracts taught here. This lesson does not implement that complete project, a distributed cache, a cryptographic identifier scheme or a hash table from scratch.

### 1.2 How to study and run the examples

Use the progression theory → predict → hand-type → run → trace → modify → test → explain. First write the expected observations without executing. Keep a notebook of actual observations and explain any mismatch. Use a user-owned scratch directory outside the curriculum tree; no permanent new curriculum files are required. Save each fenced Python block as a separate `.py` script unless a block explicitly names a shared file. Use a supported Python 3.13 patch release and `python --version` (or `python3` / Windows `py -3.13`, consistently). A virtual environment is optional; all examples use the standard library. Run normally, not `-O`. The printed outputs and test results given in teaching sections are **expected** results, not your measured evidence. Use synthetic data only. No APIs, GPU, database, external packages or elevated permissions are required.

Do not execute `eval(repr(obj))`, unknown code, or install a package supplied by arbitrary input. Keep scripts bounded to the tiny fixtures given here; no real tokens, customer data, production cache contents or raw request logs. After recording evidence, remove only your own scratch files if desired.

## 2. First principles: the data model and special methods

Think of a library catalogue. Two separate catalogue cards may describe the same book edition. You may display a friendly title to a reader and a precise catalogue record to a librarian. The catalogue's lookup key needs a stable definition of sameness. Python objects can support the same separation of responsibilities.

| Term | Meaning |
|---|---|
| Special method (dunder) | A method with a language-recognized name surrounded by double underscores, used to customize a particular operation. |
| Representation | A textual description of an object; not automatically a serialization format. |
| Identity | Whether two references designate the very same object. |
| Value equality | Whether objects count as equal according to their type's comparison semantics. |
| Entity identity | A domain-defined notion of sameness, such as a tenant plus a job ID; not necessarily Python identity. |
| Hash | An integer used by hash-based collections to help find candidate keys. It is not a unique identifier. |
| Hashability | An object can be hashed consistently over its lifetime and obeys the equal-values/equal-hashes rule. |
| Collision | Unequal objects have the same hash. This is permitted. |
| Invariant | A condition that valid objects must preserve under their supported operations. |

| Ordinary syntax | Relevant method | Return contract for this lesson |
|---|---|---|
| `repr(x)` | `__repr__(self)` | `str` |
| `str(x)`, `print(x)` | `__str__(self)` (with ordinary fallback) | `str` |
| `x == y` | `__eq__(self, other)` with comparison dispatch | `bool` for supported scalar comparisons, or `NotImplemented` for unsupported types |
| `x != y` | `__ne__(self, other)` with comparison dispatch | Normally inherited behavior based on equality; avoid contradictory overrides |
| `hash(x)` | `__hash__(self)` | integer, or unhashable type indicated by `__hash__ = None` |

For ordinary instances the interpreter looks up implicitly invoked special methods on the type, not a same-named attribute assigned to the instance. Calling `x.__eq__(y)` yourself is an ordinary method call and bypasses the complete operator protocol. Do not implement your own `__my_dunder__`; use ordinary names for application methods. Explicit special-method calls are useful for small controlled diagnostics, not a substitute for public behavior in application code. Detailed descriptor lookup is deferred to 13.11.

```python
class Example:
    def __repr__(self) -> str:
        return "Example()"

x = Example()
x.__repr__ = lambda: "instance attribute"
print(x.__repr__())
print(repr(x))
print(str(x))
```

Expected output:

```text
instance attribute
Example()
Example()
```

The direct call sees the assigned attribute. The representation protocol still uses the class implementation, and the inherited string representation uses it as a fallback. This is an intentional runtime illustration, not a recommended typed class design.

## 3. Object representation: `__repr__` and `__str__`

### 3.1 Start with two audiences

A developer troubleshooting an inventory job needs an unambiguous record with distinguishing fields. An end user may need a concise status. Neither needs an API key. By default a plain object's representation is mostly diagnostic information about its type and identity; do not parse its exact text or assume an address is portable.

```python
class Dataset:
    def __init__(self, name: str, version: int) -> None:
        self.name = name
        self.version = version

    def __repr__(self) -> str:
        return f"Dataset(name={self.name!r}, version={self.version!r})"

    def __str__(self) -> str:
        return f"{self.name} (v{self.version})"

item = Dataset("train", 2)
print(repr(item))
print(str(item))
print(item)
print([item])
print(f"{item!r}")
print(f"{item!s}")
```

Expected:

```text
Dataset(name='train', version=2)
train (v2)
train (v2)
[Dataset(name='train', version=2)]
Dataset(name='train', version=2)
train (v2)
```

Trace: construction stores two fields; `repr` requests a debugging string; `!r` requests `repr` for a field or an entire object. It retains visible quotes/escapes around strings. `!s` requests `str`. Built-in list display uses element representations, so even `print([item])` exposes `__repr__`. Ordinary f-strings without conversion invoke formatting (`__format__`); the inherited empty-format behavior normally uses `str`. Do not assume a custom `__format__` will always behave that way. Formatting protocols beyond this are out of scope.

### 3.2 Design rules and failure cases

- A useful `repr` identifies the kind of object and safe distinguishing information. A constructor-shaped result is convenient when feasible, not mandatory. Objects holding live resources or redacted data cannot necessarily be reconstructed from that text. Never execute it as code.
- A useful `str` communicates human-readable information appropriate for its audience. It need not be a Python expression. Defining just `__repr__` is often sufficient; the inherited `__str__` delegates to it.
- Both methods must return strings, not print and return `None`, return a dictionary, or return an integer. Keep them free from network calls, writes, expensive traversal, destructive mutation and other surprising side effects.
- Do not print `self` inside `__str__`, or interpolate `{self!r}` inside `__repr__`: this recursively invokes the same method. Cyclic object graphs can also trigger recursion through custom representations. Prefer bounded summaries of safe fields; `reprlib.recursive_repr` is an optional standard-library helper when genuinely needed.
- Use an explicit allowlist rather than `vars(self)` or `self.__dict__` for display. A representation is not an access-control boundary. Avoid sensitive input in exceptions, telemetry and logging arguments as well.

```python
class BadRepr:
    def __repr__(self):
        return 7  # deliberate defect

class BadStr:
    def __str__(self):
        return None  # deliberate defect

for conversion, value in [(repr, BadRepr()), (str, BadStr())]:
    try:
        conversion(value)
    except TypeError:
        print("TypeError")
    else:
        raise AssertionError("invalid representation accepted")
```

Expected: two lines containing `TypeError`. The deliberately invalid return types are intended for runtime diagnosis, not a passing static checker fixture. Catch the exception by type; exact interpreter error wording is not an interface contract.

### 3.3 Safe representation and logging

```python
from dataclasses import dataclass, field

@dataclass
class ClientSettings:
    provider: str
    token: str = field(repr=False)

    def __str__(self) -> str:
        return f"Client for {self.provider}"

settings = ClientSettings("demo", "SYNTHETIC_SECRET")
print(repr(settings))
print(str(settings))
print([settings])
assert "SYNTHETIC_SECRET" not in repr(settings)
assert "SYNTHETIC_SECRET" not in str(settings)
assert "SYNTHETIC_SECRET" not in repr([settings])
```

Expected:

```text
ClientSettings(provider='demo')
Client for demo
[ClientSettings(provider='demo')]
```

`repr=False` omits the field from the generated representation only. The token remains an attribute, and default dataclass equality still compares it. `dataclasses.asdict` would include it; do not use that function blindly as a logging serializer. Provider names must themselves be safe to display; production logging should separately bound and sanitize untrusted text, avoid control-character injection, and follow a data handling policy. A field may be hidden from representation yet important for equality. Conversely, a diagnostic label may be displayed but intentionally ignored for equality. Decide each policy independently. Real credentials should be handled by the appropriate secret-management mechanism, not by trusting an object's display method.

## 4. Identity, equality and domain meaning

```python
class Job:
    def __init__(self, name: str) -> None:
        self.name = name

first = Job("train")
alias = first
second = Job("train")
print(first is alias, first == alias)
print(first is second, first == second)
```

Expected:

```text
True True
False False
```

Reference diagram:

```text
first -----+
           +----> Job object A [name='train']
alias -----+
second ---------> Job object B [name='train']
```

Ordinary classes with the default object comparison effectively compare by identity. Having equal attributes does not automatically create value equality. `is` cannot be overloaded; use it for `None` and identity checks, not text or numeric value comparisons. Interning and reuse of immutable objects may occur, but must not be relied on for equality. `id()` identifies an object during its lifetime, not across processes or after the object has ceased to exist.

### 4.1 Choose the equality policy before writing code

| Object | Candidate equality | Hash decision |
|---|---|---|
| Live worker / file-owning session | Python identity: distinct live resources remain distinct | Default identity hash if suitable |
| Mutable inventory record representing a business entity | Stable business identity or deliberately unhashable value comparison | Prefer an immutable entity-key object rather than hashing the mutable entity |
| Dataset-version key | Canonical dataset ID and version, and any relevant namespace | Stable immutable components, hash those components |
| Mutable feature collection | Content equality, where order and duplication semantics are defined | Usually unhashable |
| Service client settings containing secrets | Explicit semantic policy; never derive cache sharing from display text | Separate validated cache key, include relevant non-secret scope or avoid reuse |

A domain entity can change its state and remain the same entity. A value object represents the meaning of its selected fields. Example: changing an invoice's status should not necessarily change its business identity, while changing a model revision should change a model revision key. Do not compare arbitrary classes by `vars(self)`; that can incorporate transient fields, secret attributes, collaborators, and implementation details.

### 4.2 Equality laws for scalar value objects

For valid objects of a domain with a defined equivalence relation:

1. Reflexive: `a == a`.
2. Symmetric: if `a == b`, then `b == a`.
3. Transitive: if `a == b` and `b == c`, then `a == c`.
4. Stable while the equality-defining state is unchanged; no hidden I/O, mutation or randomness.

These are design requirements for a domain equivalence relation, not promises for all Python objects. `float('nan')` is not equal to itself, even though its identity is unchanged. Approximate numerical closeness is generally not transitive: with a tolerance of 1, 0 is close to 0.75 and 0.75 is close to 1.5, but 0 is not close to 1.5. Do not implement hashable equality as an arbitrary tolerance comparison. Use a separate `is_close_to` operation or a carefully documented canonical quantization scheme if appropriate. Array libraries may return elementwise comparisons rather than scalar booleans; they are not covered here.

## 5. Implementing `__eq__` and understanding dispatch

### 5.1 A correct mutable value model (unhashable)

```python
from types import NotImplementedType

class Count:
    def __init__(self, amount: int) -> None:
        if type(amount) is not int:
            raise TypeError("amount must be an integer")
        if amount < 0:
            raise ValueError("amount must be nonnegative")
        self.amount = amount

    def __eq__(self, other: object) -> bool | NotImplementedType:
        if type(other) is not type(self) or not isinstance(other, Count):
            return NotImplemented
        return self.amount == other.amount

    __hash__ = None

one = Count(2)
two = Count(2)
print(one is two, one == two, one != two)
print(one.__eq__(2) is NotImplemented)
print(one == 2, 2 == one)
two.amount = 3
print(one == two)
try:
    hash(one)
except TypeError:
    print("unhashable")
```

Expected:

```text
False True False
True
False False
False
unhashable
```

`other: object` accepts any Python object; unlike `Any` it requires appropriate narrowing before using subclass-specific attributes in typed code. `type(other) is type(self)` defines a same-concrete-type policy. The additional `isinstance` provides a conventional static narrowing expression. `NotImplementedType` is available in the standard-library `types` module on the baseline. Returning a union expresses the actual method result, but checker treatment of special-method override signatures can vary; checker execution is a separate verification activity. The amount remains publicly mutable; initial checks alone do not enforce nonnegativity after reassignment. This example demonstrates equality changes and unhashability, not a complete invariant-preserving mutable API. A production mutable model would validate updates through its supported operations.

### 5.2 The operator is a negotiation, not one ordinary call

For `a == b`, the interpreter considers comparison methods of the operand types. A strict subclass on the right has priority for the reflected comparison (for equality, this is also `__eq__` with reversed operands). Otherwise the left method has priority. If the attempted method returns `NotImplemented`, another applicable method can be tried. If neither supports equality, the result falls back to identity. `!=` has an analogous identity-inequality fallback; the default `object.__ne__` uses equality and inverts a supported result. Virtual subclass registration does not give comparison priority. Do not use `__req__`: there is no separate reflected equality method.

```text
 a == b
    |
    v
 Choose priority by actual types (right strict subclass first, otherwise left)
    |
    v
 Call selected __eq__(receiver, other)
    |                       |
 supported result       NotImplemented
    |                       v
 return result       try remaining comparison
                         |                |
                    supported       NotImplemented
                         |                v
                      return        identity fallback
```

This is a conceptual decision flow, not pseudocode implementing every interpreter-level detail. Comparison methods may return non-Boolean values; for this lesson scalar classes deliberately return a Boolean or the sentinel. Truth-testing of the final result may occur later depending on the surrounding expression.

```python
class Left:
    def __eq__(self, other):
        print("Left")
        return NotImplemented

class Right:
    def __eq__(self, other):
        print("Right")
        return isinstance(other, Left)

class Child(Left):
    def __eq__(self, other):
        print("Child")
        return NotImplemented

print(Left() == Right())
print(Left() == Child())
left = Left()
print(left == left)
```

Expected:

```text
Left
Right
True
Child
Left
False
Left
Left
True
```

This tracing fixture logs method calls intentionally; ordinary domain equality should not do that. The final two `Left` lines are expected on CPython 3.13.5; the identity fallback result is the semantic point, not a production dependence on exact call counts. Compare the two first cases: with unrelated types, the left attempt declines and the right handles it; with a real subclass on the right, its implementation gets the first opportunity. Both declines then cause the identity fallback.

### 5.3 `NotImplemented`, `False` and exceptions

| Method result | Meaning |
|---|---|
| `True` | Supported comparison, equal. |
| `False` | Supported comparison, unequal. No further equality fallback just because the answer is false. |
| `NotImplemented` | This method declines the operand type or combination; allow protocol dispatch. |
| `raise NotImplementedError` | Raises an exception; does not request the other operand's comparison. Useful for a deliberately unfinished method in a different context, not ordinary heterogeneous equality. |

Return `NotImplemented`, do not call it, raise it, or test it with `bool()`. On Python 3.13 truth-testing this sentinel is deprecated; later versions can reject it. Inspect it with `is NotImplemented`. A direct call may expose the sentinel, whereas `a == b` normally resolves to an operator result. Unrelated types can still intentionally decide that they compare equal in their own method; your same-type policy is not a security guarantee against arbitrary code. Never promise symmetry with uncontrolled third-party comparison implementations; verify the interoperating types you support.

### 5.4 Inheritance trade-offs

Using only `isinstance(other, Base)` may accept subclasses with additional equality-relevant fields. For example a base key defined by dataset name alone and a child key defined by name plus version can disagree about equality. Returning `NotImplemented` for different concrete types is a conservative default for value models. If you intentionally support cross-type equality, define one canonical comparison domain, align hash calculations across it, and test both operand orders and transitivity. If a subclass changes equality, inspect its hash behavior rather than inheriting a now-inconsistent implementation. Comprehensive MRO and cooperative design belong to 13.09.

## 6. Hashability and hash-based collections

### 6.1 Derive the contract

A hash is a compact integer used to narrow the search for keys. A dictionary maps a key to a value; a set keeps unique members according to its key semantics. Conceptually:

```text
 lookup key K
     |
     v
 compute hash(K) ---> choose candidate region(s)
                          |
                          v
                 inspect candidate keys
                      identity / equality
                          |
                          v
                  match or not found
```

This diagram is a conceptual hash-table model, not a promise of bucket layout or a complete description of probing. CPython dictionaries and sets use optimized hash-based mechanisms and can use identity shortcuts. Exact storage, collision resolution and resizing are implementation topics for DSA and M27.

For valid hashable objects `a` and `b`:

```text
 a == b  implies  hash(a) == hash(b)
 hash(a) == hash(b)  does NOT imply  a == b
```

The first direction is required. The converse would wrongly treat collisions as equality. A hashable object's hash must remain stable during its lifetime, and its equality semantics must remain coherent with keys already stored in collections. In practice, hash only stable value components. If `a` and `b` compare equal but yield different hashes, collection lookup can fail even though the comparison succeeds. If fields change after insertion, a stored key can become unreachable by normal lookup. A mutable object can still be hashable when its identity-based equality and hash remain stable; mutability alone is not the whole criterion.

### 6.2 Standard types and identity hashing

| Example | Hashable? | Explanation |
|---|---|---|
| `42`, `"abc"`, `b"abc"` | Yes | Built-in immutable scalar values. |
| `(1, "a")` | Yes | Tuple elements are hashable. |
| `(1, [])` | No | Hashing reaches an unhashable list despite the tuple's immutable references. |
| `[]`, `{}`, `set()` | No | These mutable built-in containers do not support hashing. |
| `frozenset({1, 2})` | Yes | Immutable set of hashable elements. |
| Ordinary object with inherited identity equality/hash | Normally yes | Hash does not depend on mutable application attributes. |
| Class overriding equality but omitting hash | Normally no | Python sets `__hash__` to `None` for such a class. |

```python
from collections.abc import Hashable

class Plain:
    pass

class Value:
    def __eq__(self, other):
        return isinstance(other, Value)

print(isinstance(Plain(), Hashable), isinstance(Value(), Hashable))
for value in [42, "abc", (1, "a"), (1, []), [], frozenset({1})]:
    try:
        hash(value)
    except TypeError:
        print(type(value).__name__, "no")
    else:
        print(type(value).__name__, "yes")
print(1 == True, hash(1) == hash(True), len({1, True, 1.0}))
```

Expected:

```text
True False
int yes
str yes
tuple yes
tuple no
list no
frozenset yes
True True 1
```

Built-in numeric equality crosses types, so the three equal numeric values coalesce as keys. That is why a domain version validator may deliberately reject `bool` even though it is a subclass of `int`. `isinstance(x, Hashable)` checks a type-level interface, not every instance's hashability or behavior; e.g. a tuple containing a list reports the interface but raises `TypeError` when hashed. For valid controlled data, test the actual operation and the equality laws, rather than trusting the ABC alone. The full ABC lesson is 13.08.

### 6.3 Custom hash design

If equality compares stable fields `(namespace, name, version)`, a natural hash implementation is `hash((self.namespace, self.name, self.version))`. A tuple is a convenient composition of the components. Do not include equality-ignored fields if they can differ between equal values. Excluding a field that equality uses is legal if equal values still have equal hashes; it can increase collisions. The integer returned by a custom `__hash__` is subject to runtime width/normalization, so avoid exact numeric expectations. `hash()` is not encryption, a security digest, a persistent ID or a distributed partition contract. Strings and bytes use randomized hashes by default across process runs; composite hashes including them inherit that limitation. Use stable, explicitly specified canonical data for persistence; cryptographic digest design and security are covered elsewhere. Do not turn off randomized hashing to obtain a durable identifier.

### 6.4 Collision experiment: unequal values can share a hash

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class CollisionKey:
    name: str
    def __hash__(self) -> int:
        return 0  # deliberately terrible distribution, valid equality implication

a, b, c = CollisionKey("a"), CollisionKey("b"), CollisionKey("a")
print(hash(a) == hash(b), a == b)
print(len({a, b, c}))
cache = {a: "first", b: "second"}
print(cache[c], cache[b])
```

Expected:

```text
True False
2
first second
```

A collision does not remove the need to compare keys. Constant hashing obeys the logical implication but is unacceptable for ordinary large hash collections because many candidates may need comparison. The small experiment is deliberately bounded. Never construct an adversarial load against a real service.

### 6.5 Broken mutable key: reproduce and repair

```python
class BrokenKey:
    def __init__(self, version: int) -> None:
        self.version = version
    def __eq__(self, other):
        if not isinstance(other, BrokenKey):
            return NotImplemented
        return self.version == other.version
    def __hash__(self) -> int:
        return self.version

key = BrokenKey(1)
cache = {key: "old"}
print(hash(key), cache[key])
key.version = 2
print(hash(key), key in cache, len(cache))
print(next(iter(cache)) is key)
```

Expected observation on CPython 3.13.5 for this fixture:

```text
1 old
2 False 1
True
```

The mapping still holds the key reference but its new hash no longer follows the insertion lookup. Once you break the contract, exact failure behavior is not portable: some mutations or layouts may appear to work. Never write business logic that relies on the failure taking this exact form. Repair by removing hash support (`__hash__ = None`) from mutable value objects or, preferably for a cache, separate immutable key from mutable record. Do not merely use `object.__hash__` alongside custom value equality: that produces identity-oriented hashing which may differ for distinct equal objects.

### 6.6 Cost and resource reasoning

Let `n` be the number of stored keys, `k` the number of equality/hash fields, and `L` the total character or nested-element length examined. For typical hash distribution, dictionary lookup/insertion is expected amortized constant time in `n` (assuming bounded cost of hashing and comparison); worst-case lookup can require O(n) candidate comparisons. Building a pathological collection can take O(n²) comparisons. For our fixed-field key, field-count overhead is O(k); initial string hashing and equality can cost O(L) in the length of strings, and CPython may cache string hashes. Do not promise unconditional O(1) for arbitrary user-defined methods. Each temporary tuple of `k` references takes O(k) auxiliary space; a collection of `n` entries holds O(n) references/entries plus the object data and implementation overhead. A representation that builds text of length `L` requires at least O(L) output space. Avoid representations that traverse huge datasets, equality that does I/O, and unbounded data in key fields. These are theoretical cost models, not measured speed or memory claims. Profile only realistic workloads in the designated performance module.

## 7. Dataclass-generated contracts

The roadmap introduces a frozen dataclass `Key` as the smallest useful value-key example. Compare the following behavior with the manual `Count` implementation. A frozen dataclass is a good default for validated immutable values, but it does not automatically validate field annotations or make nested data immutable.

```python
from dataclasses import dataclass, field, FrozenInstanceError

@dataclass(frozen=True)
class Key:
    sku: str

a, b = Key('A'), Key('A')
assert a == b and hash(a) == hash(b)
assert {a: 1}[b] == 1
print(repr(a), a is b, a == b)

@dataclass(frozen=True)
class TaggedKey:
    sku: str
    note: str = field(compare=False, repr=False)

first = TaggedKey('A', 'note one')
second = TaggedKey('A', 'note two')
print(repr(first), first == second, hash(first) == hash(second))
try:
    first.sku = 'B'  # intentional rejected assignment
except FrozenInstanceError:
    print('frozen')

@dataclass
class MutableKey:
    sku: str

@dataclass(eq=False)
class IdentityKey:
    sku: str

@dataclass(frozen=True)
class NestedKey:
    tags: list[str]

print(MutableKey.__hash__ is None)
print(IdentityKey('A') == IdentityKey('A'))
try:
    hash(NestedKey(['A']))
except TypeError:
    print('nested list is unhashable')
```

Expected:

```text
Key(sku='A') False True
TaggedKey(sku='A') True True
frozen
True
False
nested list is unhashable
```

The failed assignment is an intentional runtime demonstration. The frozen wrapper does not change the list's mutability; a tuple of validated immutable values would be a more suitable key component. In ordinary dataclasses (without explicit conflicting overrides) the default rules are:

| `eq` | `frozen` | Default hash behavior (`unsafe_hash=False`) |
|---|---|---|
| True | True | Generate a field-based hash. Calling it still fails if included field values are unhashable. |
| True | False | Set hash to `None`; instances cannot be hashed. |
| False | Either | Leave hash behavior inherited/unchanged. With `object` as the base and no custom equality/hash, this is identity behavior. |

Generated equality requires identical concrete types and compares the fields selected for comparison. Python 3.13 changed generated equality from tuple comparison to individual field comparisons; this can matter for exceptional values such as NaN, so avoid extrapolating exact comparison behavior across versions. A manually defined equality or representation is not replaced merely because the corresponding generation flag is true. `eq=False` prevents generating equality, not necessarily inheriting it. `repr=False` on the decorator disables generating the method; `field(repr=False)` excludes just that field. `field(compare=False)` excludes a field from generated equality and ordering; with default `hash=None` it is also omitted from the generated hash. Setting `hash=False, compare=True` can be legitimate for costly fields if the remaining hash still obeys the required implication. Avoid `hash=True, compare=False` for fields that can differ among equal objects. `unsafe_hash=True` forces hash generation, not immutability or safe behavior, and conflicts with an explicitly supplied hash method. Do not use it simply to silence an unhashable error. Do not assume a hand-written `__eq__` agrees with generated hashing; check both together.

### 7.1 Version-sensitive comparison experiment

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Measurement:
    value: float

nan = float('nan')
a, b = Measurement(nan), Measurement(nan)
print(nan == nan)
print((nan,) == (nan,))
print(a == b)
```

Expected on CPython 3.13.5: `False`, `True`, `False` on separate lines. The built-in tuple comparison uses identity-aware element matching; the 3.13 generated dataclass comparison compares the float field directly for distinct instances. Earlier dataclass generation can yield a different final result. This is a diagnostic, not an endorsement of NaN-based cache keys. Define a validation or canonicalization policy for your domain instead.

## 8. Guided lab A — Construct a manual immutable dataset key

**Level:** intermediate. **Purpose:** connect representation, equality and hashing to a usable key. **Prerequisites:** sections 2–7, M10–11 and 13.01. **Tools:** Python 3.13 standard library, text editor, terminal. **Scope:** synthetic local in-memory data only; no external systems. Estimated 30–45 minutes.

### 8.1 Problem and requirements

A local dataset summary cache stores a computed row count for a dataset in a namespace at a particular positive version. We want two independently constructed keys with the same normalized namespace, dataset name and version to retrieve the same entry. Different namespace, name or version represents a different key. An optional diagnostic label is deliberately excluded from equality, hashing and display; it is not a credential field and should never contain real secrets.

Define the contract before writing the code:

| Field | Type and rules | Equality/hash | Display |
|---|---|---|---|
| namespace | Exact built-in `str`, trimmed, lowercased, ASCII letters/digits/hyphen, 1–32 characters after normalization; raw limit 64 | Yes | Yes |
| name | Same as namespace | Yes | Yes |
| version | Exact built-in `int`, 1–1,000,000; bool rejected | Yes | Yes |
| label | Exact built-in `str`, length 0–64; synthetic metadata | No | No |

The grammar permits any nonempty combination of those characters, including a hyphen alone; do not silently add restrictions. Canonicalization is case-insensitive ASCII slug normalization, not universal Unicode identity policy. Reject malformed raw input at the boundary. The key must be immutable via supported public assignment, not a tamper-proof security object. There is no concurrency or persistence guarantee. A frozen dataclass with `eq=False, repr=False` provides normal assignment protection while letting you implement the methods manually. This reuses M10 instead of inventing an ad hoc `__setattr__` mechanism. Mark the class `final` for static intent; Python does not enforce `final` at runtime.

### 8.2 Decomposition and object design

```text
 raw fields -> validation + normalization -> DatasetKey (frozen value)
                                                 |
                            hash + equality -----+----> dict[DatasetKey, int]
                                                 |
                               safe repr / str --+----> developer / user
```

Write the normalizer first, then frozen construction, then display methods, then equality, then hashing. Predict the result for `(" DEMO ", "Train", 2)` and `("demo", "train", 2)` before running. Keep label policy separate from value identity. The method `_identity` is a small helper centralizing the fields used by equality and hashing; it is not a persistent serialization schema.

Save this complete guided implementation as `dataset_key.py` in your scratch directory. It deliberately combines explicit methods with generated initialization and frozen behavior.

```python
from dataclasses import dataclass, field
from types import NotImplementedType
from typing import final
import re


def normalize_slug(value: str, field_name: str) -> str:
    if type(value) is not str:
        raise TypeError(f'{field_name} must be a string')
    if len(value) > 64 or not value.isascii():
        raise ValueError(f'invalid {field_name}')
    normalized = value.strip().lower()
    if re.fullmatch(r'[a-z0-9-]{1,32}', normalized) is None:
        raise ValueError(f'invalid {field_name}')
    return normalized


@final
@dataclass(frozen=True, eq=False, repr=False)
class DatasetKey:
    namespace: str
    name: str
    version: int
    label: str = field(default='', compare=False, repr=False)

    def __post_init__(self) -> None:
        namespace = normalize_slug(self.namespace, 'namespace')
        name = normalize_slug(self.name, 'name')
        if type(self.version) is not int:
            raise TypeError('version must be an integer')
        if not 1 <= self.version <= 1_000_000:
            raise ValueError('version outside allowed range')
        if type(self.label) is not str:
            raise TypeError('label must be a string')
        if len(self.label) > 64:
            raise ValueError('label too long')
        # Controlled normalization during initialization only.
        object.__setattr__(self, 'namespace', namespace)
        object.__setattr__(self, 'name', name)

    def _identity(self) -> tuple[str, str, int]:
        return self.namespace, self.name, self.version

    def __repr__(self) -> str:
        return (f'DatasetKey(namespace={self.namespace!r}, '
                f'name={self.name!r}, version={self.version!r})')

    def __str__(self) -> str:
        return f'{self.namespace}/{self.name}@{self.version}'

    def __eq__(self, other: object) -> bool | NotImplementedType:
        if type(self) is not DatasetKey or type(other) is not DatasetKey:
            return NotImplemented
        return self._identity() == other._identity()

    def __hash__(self) -> int:
        return hash(self._identity())


if __name__ == '__main__':
    a = DatasetKey(' DEMO ', 'Train', 2, 'SYNTHETIC_NOTE')
    b = DatasetKey('demo', 'train', 2)
    cache = {a: 420}
    print(repr(a))
    print(str(a))
    print(a is b, a == b, hash(a) == hash(b))
    print(cache[b], len({a, b}))
```

Expected from `python dataset_key.py`:

```text
DatasetKey(namespace='demo', name='train', version=2)
demo/train@2
False True True
420 1
```

Walkthrough: `__post_init__` validates before assigning canonical fields. Explicit `object.__setattr__` is used only during frozen-model initialization; do not expose it as a mutation API. Frozen behavior is not a security boundary against deliberate bypass. `repr` uses only canonical public identifiers; output is bounded by field constraints. `str` offers an unambiguous human label under this restricted grammar but is not a contract for persistent storage. The equality guard declines operands outside the exact supported type, including an inherited call on a subclass receiver; a static `final` marker expresses no-subclass intent, not runtime protection. Subclasses are outside the supported API and can still override these methods. The manual hash derives from the same identity tuple. A separate object with an equal tuple can retrieve the stored count. Do not inspect or expect a particular numeric hash. Annotations express intent, and explicit checks enforce runtime boundary rules. The example assumes no user-controlled code execution, reflection or malicious monkey-patching in the trusted application process.

### 8.3 Guided test design, execution and acceptance

Create `test_dataset_key.py` beside the implementation. The two files are temporary learning artifacts, not new curriculum entries. Write expected outputs before running. Test behavior through `==`, `hash`, `dict`, `set`, `repr` and `str`, with one direct call to test the sentinel contract. Do not assert that unequal keys must have different hashes.

```python
import unittest
from dataclasses import FrozenInstanceError
from dataset_key import DatasetKey


class KeyTests(unittest.TestCase):
    def test_normalization_and_display(self) -> None:
        key = DatasetKey(' DEMO ', 'Train', 2, 'SYNTHETIC_NOTE')
        self.assertEqual((key.namespace, key.name, key.version), ('demo', 'train', 2))
        self.assertEqual(str(key), 'demo/train@2')
        self.assertEqual(repr(key), "DatasetKey(namespace='demo', name='train', version=2)")
        self.assertNotIn('SYNTHETIC_NOTE', repr([key]))
        self.assertNotIn('SYNTHETIC_NOTE', str(key))

    def test_equivalence(self) -> None:
        a = DatasetKey('demo', 'train', 2, 'a')
        b = DatasetKey(' DEMO ', 'TRAIN', 2, 'b')
        c = DatasetKey('demo', 'train', 2, 'c')
        self.assertIsNot(a, b)
        self.assertEqual(a, a)
        self.assertEqual(a, b)
        self.assertEqual(b, a)
        self.assertEqual(b, c)
        self.assertEqual(a, c)
        self.assertEqual(hash(a), hash(b))
        self.assertEqual(hash(b), hash(c))

    def test_distinct_components(self) -> None:
        a = DatasetKey('demo', 'train', 2)
        for b in (DatasetKey('other', 'train', 2),
                  DatasetKey('demo', 'test', 2),
                  DatasetKey('demo', 'train', 3)):
            with self.subTest(b=b):
                self.assertNotEqual(a, b)
                self.assertNotEqual(b, a)
        self.assertEqual(len({a, DatasetKey('demo', 'train', 3)}), 2)

    def test_hash_collection(self) -> None:
        a = DatasetKey('demo', 'train', 2)
        b = DatasetKey('DEMO', 'TRAIN', 2)
        data = {a: 420}
        self.assertEqual(data[b], 420)
        data[b] = 421
        self.assertEqual(len(data), 1)
        self.assertEqual(data[a], 421)
        self.assertEqual(len({a, b}), 1)

    def test_unsupported_type(self) -> None:
        key = DatasetKey('demo', 'train', 2)
        self.assertIs(key.__eq__('demo/train@2'), NotImplemented)
        self.assertFalse(key == 'demo/train@2')
        self.assertFalse('demo/train@2' == key)

    def test_boundary_values(self) -> None:
        for version in (1, 1_000_000):
            key = DatasetKey('a' * 32, '-', version, 'x' * 64)
            self.assertEqual(key.version, version)
            self.assertEqual(key.namespace, 'a' * 32)
        self.assertEqual(DatasetKey(' ' * 63 + 'a', 'n', 1).namespace, 'a')

    def test_invalid_slug(self) -> None:
        for value in ('', ' ', 'a b', 'a/b', 'a' * 33, ' ' * 64 + 'a', 'é', 'a\nB'):
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    DatasetKey(value, 'train', 1)
                with self.assertRaises(ValueError):
                    DatasetKey('demo', value, 1)

    def test_invalid_version(self) -> None:
        for value in (0, -1, 1_000_001):
            with self.assertRaises(ValueError):
                DatasetKey('demo', 'train', value)
        # Deliberately wrong types supplied to verify runtime rejection.
        for value in (True, 1.5, '1', None):
            with self.assertRaises(TypeError):
                DatasetKey('demo', 'train', value)

    def test_invalid_text_types_and_label(self) -> None:
        with self.assertRaises(TypeError):
            DatasetKey(1, 'train', 1)
        with self.assertRaises(TypeError):
            DatasetKey('demo', None, 1)
        with self.assertRaises(TypeError):
            DatasetKey('demo', 'train', 1, 2)
        with self.assertRaises(ValueError):
            DatasetKey('demo', 'train', 1, 'x' * 65)

    def test_frozen_stability(self) -> None:
        key = DatasetKey('demo', 'train', 2)
        old_hash = hash(key)
        data = {key: 7}
        with self.assertRaises(FrozenInstanceError):
            key.version = 3
        self.assertEqual(key.version, 2)
        self.assertEqual(hash(key), old_hash)
        self.assertEqual(data[key], 7)


if __name__ == '__main__':
    unittest.main()
```

Run `python -m unittest -v test_dataset_key` in the scratch directory. Expected: 10 test methods pass. Subtests check multiple inputs within those methods. The tests include intentionally invalid calls and assignment; do not treat the runtime-negative suite as a passing strict static-checker fixture. If the chosen checker from M11 is already available, check `dataset_key.py` separately with the pinned 3.13 configuration, record actual diagnostics and fix real type issues without blanket ignores. A clean checker report is separate from runtime evidence. For intended negative typing experiments, put the invalid call or assignment in a separate temporary script and confirm a relevant diagnostic; no package installation is required for this lesson's runtime work.

| Acceptance ID | Independent expectation | Test |
|---|---|---|
| KEY-01 | Trim and lowercase allowed ASCII slugs; bounded safe display | `test_normalization_and_display` |
| KEY-02 | Equal distinct objects, reflexivity, symmetry and transitivity, equal hashes | `test_equivalence` |
| KEY-03 | Every identity field distinguishes values | `test_distinct_components` |
| KEY-04 | Equal key retrieves and updates one dictionary entry, one set member | `test_hash_collection` |
| KEY-05 | Unsupported types decline at method level; ordinary operator resolves | `test_unsupported_type` |
| KEY-06 | Boundaries accepted, bad slugs/versions/labels rejected | Four boundary and invalid test methods |
| KEY-07 | Ordinary field assignment rejected and lookup remains valid | `test_frozen_stability` |

### 8.4 Debugging and independent variation

Temporarily change `_identity` to omit version. Predict which test fails. Restore it. Temporarily include `label` in `__hash__` using a deterministic controlled defect such as returning `ord(self.label[0])` for nonempty labels, `0` otherwise. Predict which hash implication test fails; restore it. Temporarily return `False` instead of `NotImplemented` for unsupported types; predict the direct sentinel assertion. Restore and rerun all tests. Do not alter expected results, delete tests, or broaden exception catches just to pass. Record the failing test ID and the restored run. Optional further variation: alter `repr` to expose label, then detect the leak with the representation tests. These experiments use no real data.

Independent task: add a distinct `split` component (`train`, `validation`, `test`) to a new scratch key design. Specify whether the split is part of dataset identity, decide before coding, and independently add tests for that decision. Hint 1: write the identity tuple on paper; hint 2: test equal canonical keys and a pair differing only in split. Do not change the guided baseline. Deliver the modified script, independent tests, defect evidence and short rationale. Complexity is bounded by the small validated fields; no resource acquisition or cleanup other than scratch-file management is needed.

## 9. Guided lab B — Compare the handwritten and generated designs

**Level:** intermediate. **Purpose:** choose the smallest reliable design, not maximize dunder code. **Prerequisites:** lab A and dataclasses M10. **Tools:** Python 3.13; same scratch environment. **Inputs:** valid ASCII IDs, positive version and synthetic label. Reuse `normalize_slug` from the guided implementation. **Constraints:** preserve the exact input validation, public output and identity behavior within the new class; no cross-class equality promise. Estimated 25–35 minutes.

Write a second frozen dataclass in a scratch file using generated equality and hash; exclude label via `field(compare=False, repr=False)`. Preserve normalized validation in `__post_init__`, and explicitly define `__str__`. Decide whether its generated representation is suitable: class name will be different. Compare the values *within each type*, not equality between distinct classes. For every lab A acceptance criterion, define an equivalent test fixture for the second type. Verify invalid values independently; don't simply reuse the first class as the oracle.

A smaller fully guided demonstration of the generation policy appears in section 7. Do not copy the entire manual implementation unchanged; the challenge is to reduce method count without weakening behavior. Hints: (1) generated equality requires matching types, (2) `frozen=True` with default `eq=True` generates a hash, (3) default `hash=None` on a field follows `compare`. Remember that field flags only influence generated methods. Test `label` changes between equal instances and ensure representations do not reveal it. Compare the number of maintained methods and the risks of adding a new field. If the explicit equality policy needs different logic, retain manual methods; otherwise favor generation. Document a small decision record: context, alternatives, chosen policy, consequences, and trigger for reconsideration. A type checker, if available, should validate the positive model separately from intentional negative fixtures. Use the same tiny fixtures and scratch cleanup procedure as lab A. Deliver both within-type contract tests, a reproducible command, and the decision record. Acceptance: both designs meet all mapped behavioral criteria, no label leaks, invalid construction fails, frozen assignment is rejected, and the rationale explains why simpler is not always equivalent. Full solutions are intentionally not provided.

## 10. Systematic debugging, code review and refactoring

| Symptom | Likely cause | Small diagnostic | Repair |
|---|---|---|---|
| `TypeError` in `repr` / `str` | Method returned non-string | Call built-in on synthetic object | Return a string, not `print(...)` |
| `RecursionError` while displaying | Self-referencing display | Read `__repr__` and `__str__` for calls back into themselves | Format bounded safe fields |
| Two equivalent keys are unequal | Missing equality override or wrong field selection | Compare independent inputs and canonical fields | Define the intended equivalence contract first |
| Equality unexpectedly asymmetric | Broad subclass comparison or incompatible reflected method | Test both operand orders and method return values | Explicit type policy and `NotImplemented` |
| `TypeError: unhashable type` | Equality override disabled hash, or nested unhashable field | Inspect `type(x).__hash__`, test actual `hash(x)` | Use immutable key, or intentionally leave value unhashable |
| Equal keys miss in a dictionary | Hash includes ignored fields or unstable state | Compare hashes of independent equal keys and trace mutation | Derive hash from stable identity fields |
| Slow dictionary with custom keys | Excessive collisions or expensive comparison/hash | Bound a local workload; count comparisons, not just elapsed time | Improve hash distribution and reduce expensive work |
| Unexpected deduplication | Key omitted tenant, revision or other domain field | Compare independently expected distinct pair | Correct identity scope and invalidate/version any affected cache |
| Secret in logs | Generated representation or unsafe serializer included field | Search synthetic sentinel in representation and nested output | Allowlist safe fields; review other log paths |

Review a proposed change in this order: (1) state the public semantic contract, (2) write tests for existing intended behavior, (3) identify the change in equality and hashing fields, (4) check the representation policy, (5) check invariants, (6) run normal and deliberately failing tests, (7) examine downstream compatibility. Changing what counts as equal is often a behavioral change rather than a pure refactor. Do not silently change dictionary/cache identity in a release. If an existing live cache uses an old key policy, consider invalidation or a separately versioned namespace according to the application contract; distributed migration is outside this lesson.

### 10.1 AI-assisted code review exercise

Suppose an assistant suggests the following change (read-only intentionally defective fragment): `def __hash__(self): return hash((self.namespace, self.name, self.version, self.label))`. It claims this improves uniqueness. Before using AI again, identify the violated implication, specify two equal objects with different labels, and write a deterministic test that can distinguish the correct contract from an incorrect one. Hash collisions are possible, so use a guaranteed discriminatory mutation for the defect-injection check (as in lab A), and do not claim arbitrary hash inequality is guaranteed. Then review the unchanged original implementation and explain the fix in your own words. Also review the suggestions `__hash__ = object.__hash__`, `unsafe_hash=True`, and comparing `repr` strings. Reject claims that tests passed unless actual logs show the relevant test, and verify that the assistant did not delete tests or hide exceptions. Do not paste proprietary code or real logs into an AI tool. A learner must be able to repeat the correction and defend every line without AI.

## 11. Independent programming exercises

Attempt each without looking up a solution. The contracts, examples and hints below are specifications, not solutions. Common environment: Python 3.13 standard library, isolated scratch scripts, synthetic bounded input (no more than 100 objects per test), local unittest tests, no external I/O or dependencies. Use explicit runtime validation for input requirements, annotations for static intent, and assertions only in controlled tests. If a checker is available use its pinned configuration on positive code, record negative fixtures separately. Each exercise requires code, independent tests, expected/actual results, one defect and restored test run, a short design rationale, and explanation without assistance. Remove only your own temporary files after recording evidence.

### Exercise E1 — Two representations for a job record (beginner)

**Goal:** implement human and diagnostic views; prerequisite section 3. Model a `JobSummary` with job ID (ASCII letters/digits/hyphen, 1–24 characters), status (`queued`, `running`, `done`), and a synthetic internal note (string up to 32 characters). Reject wrong types with `TypeError`, invalid values with `ValueError`. Both views show job ID and status; `repr` uses constructor-like named fields, `str` is `J-7: queued`. Never include the note in either view. Example input `('J-7', 'queued', 'SYNTHETIC_NOTE')` → `JobSummary(job_id='J-7', status='queued')` and `J-7: queued`. No value equality requested; retain ordinary identity behavior. Decompose validation, storage, then display. Hint 1: construct expected output before methods; hint 2: use `!r` for diagnostic field values. Test empty/maximum/overlong ID, invalid status and type, nested list display, note redaction, and return types. Acceptance: all valid outputs match exactly, invalid inputs fail with specified type, independent jobs remain distinct, note never leaks through these views. State that ordinary public attributes do not enforce later mutation unless you choose a read-only design; justify the policy. Time/space bounded by small fields.

### Exercise E2 — Immutable model revision (intermediate)

**Goal:** design same-type scalar equality and hash; prerequisite sections 4–7. Define `ModelRevision` with model ID (1–32 ASCII lowercase letters/digits/hyphen), revision (exact integer 1–999), and a display-only label (string length up to 32). IDs must already be canonical; no normalization. Use a frozen model, handwritten or generated methods. Wrong type → `TypeError`; invalid value → `ValueError`. Equal iff model ID and revision match within the supported type; label ignored. `('m1', 1, 'a')` and `('m1', 1, 'b')` compare equal and retrieve the same dictionary entry. `('m1', 2, 'a')` differs. Provide safe bounded representation. Hint 1: choose identity fields first; hint 2: never assert distinct hashes for unequal keys. Test reflexivity/symmetry/transitivity, unrelated operands, all identity fields, label independence, dict/set behavior, version 0/1/999/1000, bool, invalid IDs, frozen assignment. Acceptance: all tests and mutation checks pass; explain frozen limitations. Compare manual vs generated trade-offs and complexity as in section 6.

### Exercise E3 — Mutable value vs immutable key (intermediate)

**Goal:** avoid broken hash keys; prerequisite sections 4–6. Model `FeatureBatch` with name (nonempty ASCII string ≤32 characters) and list of feature IDs (0–8 nonempty ASCII strings ≤16 characters each). Make a defensive copy of incoming lists; values compare by name and ordered feature contents including duplicates. Reject wrong container/element types with `TypeError` and bad bounds with `ValueError`. Expose a method to append a validated feature without exceeding 8. Provide no hash for the mutable batch. Design a separate immutable snapshot key whose fields are stable and whose equality represents the snapshot; changing the batch must not change an earlier snapshot. Example `('b', ['x','x'])` differs from `('b',['x'])`; two equal snapshots retrieve one cached value. Hint 1: `tuple` is suitable for validated immutable strings; hint 2: define snapshot creation as an explicit method. Test independent source mutation, order, duplicates, empty/max, invalid update without mutation, rejected hash on batch, frozen snapshot, and old cache lookup after updating batch. Acceptance: no source aliasing, equal snapshot keys work in dictionaries, invalid operations leave state intact. Complexity O(k) for a snapshot of k features; explain extra storage vs correctness.

### Exercise E4 — Diagnose an inheritance comparison defect (advanced)

**Goal:** trace dispatch and repair inconsistent equality. Start from the conceptual design: `Base` compares only ID using `isinstance(other, Base)`; `Versioned` compares ID and version only with `Versioned`, returning `NotImplemented` for others. All IDs are synthetic nonempty strings; versions are positive exact integers. Create a controlled reproducer with `Base('a')`, `Versioned('a',1)`, `Versioned('a',2)`. Before running, predict both operand orders and transitivity. Do not hash broken objects. Choose a corrected explicit same-concrete-type policy or a documented common identity policy; if choosing the latter, justify why version is ignored across all participants. Hint 1: reflected equality gets subtype priority; hint 2: a declined child comparison can still be accepted by the base. Test the three-object relationship, both orders, unrelated objects, and appropriate hash policy (prefer unhashable unless you establish stable equality fields). Acceptance: reproduce a specific counterexample, demonstrate corrected law checks, explain why merely returning `NotImplemented` in the subclass did not fix the base policy. Keep hierarchy tiny; full MRO design is deferred.

## 12. Integrated mini-application — Local model-result deduplication

**Level:** advanced integration within this lesson, 45–60 minutes. **Purpose:** apply construction, representations and equality/hash to a realistic ML infrastructure boundary without building an actual serving system. **Prerequisites:** labs A/B and E2/E3. Use only synthetic in-memory data. This is a lesson-scale mini-application, not the module's existing custom collection project and not a new curriculum folder.

### Requirements and architecture

A mock inference-result index receives a bounded batch of requests with tenant, model revision, canonical synthetic input ID and diagnostic trace label. Store one deterministic integer result per distinct `(tenant, model, revision, input_id)`; the trace label is nonsemantic. No real prompt, credential, network, hashing of private input, or external ML model. Use a frozen validated key and a small pure function for deduplication. Each text ID must be canonical lowercase ASCII alphanumeric/hyphen 1–24 characters; revision 1–999 exact integer, label string 0–32 characters. Process at most 100 records; choose a clear reject policy for an invalid record (for example validate all records before indexing, with no partial result published). A result must be an exact nonnegative integer; no coercion. For two records with the same key and conflicting results, raise a specific `ValueError`; do not silently overwrite. The tenant is critical: no equality between keys belonging to different tenants.

```text
 synthetic records -> validate -> immutable result key -> dictionary index
                                \-> safe representation for debugging
```

| Record (tenant, model, rev, input, label, result) | Expected effect |
|---|---|
| `('t1','m1',1,'i1','a',12)` | One entry |
| `('t1','m1',1,'i1','b',12)` | Still one entry |
| `('t2','m1',1,'i1','a',12)` | Second entry |
| `('t1','m1',2,'i1','a',15)` | Third entry |
| `('t1','m1',1,'i1','c',99)` | Conflict error; no returned partial index |

Implement in stages: specify key identity, choose model style, define validation, create the index function, design independent tests, then review safety. Hints: (1) separate immutable value from record and result; (2) use membership to distinguish missing from zero result; (3) include tenant and revision in identity, not in a secret-bearing representation; (4) build a local dictionary and return only on success. No implementation solution is supplied. Complexity: expected O(n) construction for n bounded-cost records, worst-case collisions can cause quadratic candidate checks; O(n) index storage; validation costs depend on field lengths. Do not claim cache correctness beyond these synthetic contracts: real inference caches need model/config/tokenization/sampling/versioning, authorization and privacy review; trace IDs alone do not determine result reuse.

### Acceptance and evidence

| ID | Condition | Expected |
|---|---|---|
| MINI-01 | Same key, label differs, same result | One entry; retrieve with independently constructed key |
| MINI-02 | Tenant, model, revision or input ID differs individually | Separate entries |
| MINI-03 | Conflicting result under same key | `ValueError`, no returned partial index |
| MINI-04 | Invalid field, bool revision/result, negative result, >100 records | Reject per documented exception policy |
| MINI-05 | Empty input, zero result, boundary sizes | Correct empty index / preserve zero / accept valid bounds |
| MINI-06 | Equality laws, hash implication, frozen stability, foreign types | Pass controlled tests |
| MINI-07 | Synthetic label sentinel | Absent from both key representations and nested display |
| MINI-08 | Deliberately omit tenant or version from identity | Test catches defect; restored run passes |

Deliver a scratch implementation, unit tests, a one-page decision record and evidence table. No extra project directory or permanent curriculum files are required. Explain exactly how this skill transfers to tenant-aware cache keys and why this simple index does not establish production security. Runtime tests are mandatory; static checks where the pinned checker is available. No resource cleanup beyond scratch data; retain no real logs or secrets.

## 13. Knowledge assessment (no solutions before attempting)

Answer on paper before running code. Then build a minimal diagnostic for any answer that is uncertain. Do not use AI to generate your answers before completing the assessment.

1. Explain special-method lookup and why assigning `x.__repr__` to an instance can affect a direct call but not `repr(x)`.
2. Distinguish `repr(x)`, `str(x)`, `print([x])`, and `f'{x!r}'`; what must each representation method return?
3. Why is constructor-shaped `repr` optional, and why is evaluating it unsafe?
4. Draw the reference diagram for two independently constructed equal objects and one alias.
5. State and explain the three equivalence laws. Give a numerical counterexample to approximate equality transitivity.
6. Predict `a.__eq__(b)` and `a == b` when both methods decline and `a` and `b` are different objects.
7. Explain why `False`, `NotImplemented`, and `NotImplementedError` have different effects.
8. Which method receives priority if the right operand is a strict subclass? Why does a same-type check in the child alone not guarantee symmetry or transitivity?
9. Write the hash implication in both directions, indicating which is not required. Explain collisions.
10. Why can a mutable identity object be hashable while a mutable value object is usually unsuitable as a key?
11. What does Python ordinarily do when `__eq__` is defined without `__hash__`? How should a class explicitly disable hashing?
12. Why is `hash((1, []))` invalid? Why does a `Hashable` check not suffice?
13. Explain the dict/set consequences when an equality-relevant field mutates after insertion. Can you rely on one exact failure result?
14. Predict the default hash policy for mutable dataclass, frozen dataclass, and `eq=False`. Explain the distinction between `repr=False` and `compare=False` on a field.
15. Why should neither `hash()` nor `repr()` be used as a durable cross-process key? Describe an alternative contract at a high level.
16. If a cache key omits tenant scope, why is the resulting error more than a performance defect?
17. Explain expected and worst-case lookup cost, including cost of a custom hash and comparison.
18. Review a suggested `unsafe_hash=True` fix for an unhashable mutable dataclass. What facts must you establish first?

## 14. Mastery verification and completion evidence

Completion is evidence-based, not a claim based on reading time. This provisional lesson gate is subordinate to the approved stage policy. A failed critical criterion cannot be compensated by other correct answers.

| Criterion | Required independent evidence |
|---|---|
| Representation (critical) | Correct return types, safe output in direct and nested display, synthetic sentinel tests, explanation of non-serialization |
| Equality (critical) | Working scalar value comparison, both operand orders, equality laws, direct sentinel and operator tests |
| Hashing (critical) | Equal hashes, collision example, working dict/set lookup, stable identity or explicit unhashability |
| Validation (critical) | Independent invalid/boundary cases, explicit runtime checks, no assertion-as-input-validation |
| Dataclass reasoning | Explain generation flags, frozen limitations and why `unsafe_hash` is not a default fix |
| Debugging (critical) | At least one intentionally broken key contract and representation defect detected, original restored, full suite rerun |
| Integration | Mini-application acceptance criteria met with tenant isolation and conflict policy |
| Independent defense | Recreate a new value key and tests from a changed requirement without AI, explain each method and trade-off |
| Reproducibility | Record Python implementation/version, dependency/checker status, commands, actual outputs, test IDs, failures and limitations |

Suggested local threshold: all critical criteria pass, all guided labs and mini-application acceptance tests pass, and at least 15 of 18 knowledge questions answered correctly with explanations. Any unavailable mandatory evidence must be marked pending; do not claim a checker pass without execution. If a critical check fails, revisit the relevant section, implement a fresh variant, rerun the failing test and the full affected suite, and explain the repair. Do not copy the guided implementation as proof of independent mastery. A mentor or reviewer can assess your explanation later; self-reported completion is not independent review.

Evidence record (fill in, do not copy expected results as actual observations):

| Field | Your record |
|---|---|
| Lesson and exercise/test IDs | |
| Date, learner, reviewer if any | |
| Python version/implementation, OS, checker version/config or unavailable | |
| Source revision/commit or local file identifier | |
| Exact execution commands and exit status | |
| Independent expected output and actual result | |
| Failed cases, injected defect and restoration evidence | |
| Security/privacy and complexity rationale | |
| Remaining gaps and remediation plan | |
| Mastery status: pending / pass with evidence / needs remediation | |

## 15. Summary and next lesson

Representation answers how an object should be displayed, equality answers what counts as the same value, and hashing supports efficient lookup under a stable equivalence contract. Define the meaning before implementing the methods. Use `NotImplemented` for unsupported equality, test both operand orders, hash stable equality components or explicitly disable hashing, and use frozen dataclasses where their generated behavior matches the intended model. Never confuse a hash with a unique persistent ID or redaction with a security boundary. Verify correctness independently before optimizing.

Proceed to [03-rich-comparison-and-total-ordering.md](03-rich-comparison-and-total-ordering.md) only after the lesson mastery gate and applicable curriculum requirements have been satisfied. That lesson extends equality into ordering; it does not replace the equivalence and hash contract developed here.
