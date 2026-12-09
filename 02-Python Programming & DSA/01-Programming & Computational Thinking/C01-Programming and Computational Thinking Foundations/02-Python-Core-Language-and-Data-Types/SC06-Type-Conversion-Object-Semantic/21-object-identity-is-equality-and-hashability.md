# 21 — Object Identity, `is`, Equality and Hashability

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`  
**Subcategory:** `SC06-Type-Conversion-Object-Semantics-and-Builtins/`

## 1. Purpose, learning objectives and prerequisites

Imagine a model-serving system receives two requests. Both describe the same model and request identifier, but each was parsed into a separate dictionary. Are they the same object? Do they describe the same business request? Should the service process both? These are three different questions. Answering them correctly requires a precise understanding of identity, equality and keys.

After this lesson you should be able to:

- Explain an object's identity, type and value, and distinguish aliases from distinct equal objects.
- Use `is`, `is not`, `==`, `!=`, `id()` and `hash()` for their intended purposes.
- Trace identity and equality before execution, including mutable and nested collections.
- Explain the stable-hash and equal-objects/equal-hashes contracts, and why a hash collision is not equality.
- Select valid dictionary keys and set elements; diagnose unhashable nested objects and cross-type numeric equality.
- Separate language guarantees from interpreter caching, interning and memory-address observations.
- Define a business-key contract, detect duplicates and conflicting records, and test normal, empty and invalid inputs independently.

### 1.1 Prerequisites and diagnostic

Review Module 01 input–process–output, state traces, preconditions and postconditions; Files 15–18 on dictionaries and sets; File 19 on conversion and truthiness; and [File 20 — Mutability and Immutability](20-mutability-and-immutability.md) on object references, ownership and nested collections. Reuse computer fundamentals on process address spaces, but do not equate a Python name or a business identifier with a physical memory address.

Before proceeding, predict what happens to `a` after `b = a; b.append(3)` when `a = [1, 2]`. Then explain what changes if `b = a.copy()` instead. If you cannot trace both cases, revisit File 20. Suggested workload: 5–8 hours including labs and independent work; time is not evidence of mastery.

### 1.2 Environment and safe practice

Use Python 3.12 as the instructional baseline. Record your actual interpreter version and operating system. Each `python` fence is a standalone script. Save and run separately, without `-O`, so assertions execute. A comment `EXPECT_ERROR: ExceptionName` marks an intentionally failing script; observe the exception rather than treating the demonstration as a defect. Text fences contain diagrams and pseudocode, not Python. Assertions check learning predictions; validate actual inputs with explicit checks and exceptions.

All examples use synthetic, local data and the standard library. No downloads, credentials, customer data, service changes or network access are needed. Bound exercises to at most 1,000 records. Do not use interpreter identity or raw hashes in persistent or externally visible identifiers. Brief previews of conditionals, loops, functions, exceptions and classes are provided where necessary; their full treatment belongs to later modules.

## 2. The three dimensions of an object

An object has an identity, a type and a value or state. Identity answers which particular object is being referenced. Type determines the operations available. Value describes its represented content. Equality is a comparison operation whose meaning is defined by the participating types, not a universal byte-by-byte test.

| Question | Tool | What it tells you |
|---|---|---|
| Are these references to the same object? | `a is b` | Object identity |
| Are they distinct objects? | `a is not b` | Negated identity |
| Do these objects compare equal? | `a == b` | Type-defined equality |
| Do these objects compare unequal? | `a != b` | Type-defined inequality |
| Which type does this object have? | `type(a)` | Type object |
| What lifetime-local identity token does it have? | `id(a)` | Integer identity token |
| What hash does this hashable object supply? | `hash(a)` | Integer for hash-based lookup |

### 2.1 Mandatory trace: separate equal lists and an alias

Predict all results before executing. Keep the two lists alive simultaneously so lifetime reuse cannot confuse the observation.

```python
a = [10, 20]
b = [10, 20]
c = a
assert a == b
assert a is not b
assert a is c
assert a == c
assert id(a) != id(b)
assert id(a) == id(c)
print(a == b, a is b, a is c)
```

Expected output: `True False True`.

```text
name a ────────┐
               ▼
            List A [10, 20]
name c ────────┘

name b ──────► List B [10, 20]

A and B have equal contents but are separate objects.
a and c are two names for the same object.
```

| Expression | Left object | Right object | Result | Reason |
|---|---|---|---|---|
| `a is b` | A | B | False | Separate objects |
| `a == b` | A | B | True | Same list elements in same order |
| `a is c` | A | A | True | Shared object |

The next program changes A. Equality can change even though identity does not.

```python
a = [10, 20]
b = [10, 20]
c = a
before = id(a)
c.append(30)
assert id(a) == before
assert a is c
assert a != b
assert b == [10, 20]
```

Mutation preserves the identity of the list being mutated; reassignment changes a binding, not the identity of the old object.

```python
a = [1]
b = a
b = b + [2]
assert a == [1]
assert b == [1, 2]
assert a is not b
```

## 3. Identity operators and `id()`

`is` and `is not` are identity comparisons and cannot be customized by a class's equality method. They do not compare contents. Use them to verify aliasing, check a singleton or sentinel, or distinguish an exact object in an ownership investigation. For ordinary strings, numbers and collections, compare values with `==` rather than identity.

`id(obj)` supplies an integer that stays the same while that object lives and differs from the IDs of other simultaneously living objects. In CPython, this token is related to the object's memory address; that is an implementation detail, not a portable rule for all Python implementations. Two objects that live at different times may receive the same ID. A name is not an address, and deleting a name does not necessarily destroy its object.

```python
first = object()
second = object()
alias = first
assert first is not second
assert id(first) != id(second)
assert id(first) == id(alias)
assert isinstance(id(first), int)
```

```python
original = {"status": "ready"}
reference = original
before = id(original)
del original
assert id(reference) == before
assert reference == {"status": "ready"}
```

### 3.1 Lifetime, process and persistence boundaries

Do not compare printed identity integers between machines, workers or separate interpreter runs. Even in one process, retaining only an `id()` integer does not keep the object alive. A later object could reuse that integer. The integer therefore cannot substitute for an event ID, a user ID, a database primary key or an idempotency key. If you need to reason about an object's identity, retain a reference during the comparison.

### 3.2 Mandatory trace: `is None`

`None` is a singleton used to express absence in a defined interface. `is None` checks precisely that singleton, whereas truth testing also treats values such as zero, empty text and empty collections as false. Do not accidentally replace valid zero with a default.

```python
measurement = 0
result = 100 if measurement is None else measurement
assert result == 0
assert measurement is not None
assert not measurement
```

```python
values = [None, False, 0, "", [], "ready"]
observed = [value is None for value in values]
assert observed == [True, False, False, False, False, False]
```

For a dictionary with a nullable field, `get()` without a distinct default cannot distinguish an absent key from a present `None`. The full missing-value contract and sentinel lifecycle are File 23; here is a minimal preview.

```python
missing = object()
record = {"score": None, "count": 0}
assert record.get("score", missing) is None
assert record.get("count", missing) == 0
assert record.get("unknown", missing) is missing
assert object() is not missing
```

A sentinel must be the exact object that the caller and callee agreed to use. A fresh `object()` creates another sentinel, not an equivalent reference. Never write `value == object()` as a missingness test.

## 4. Equality: meaning, mechanics and limitations

For common built-in objects, equality compares their represented content according to the type's rules. It is not a guarantee of identical type, layout, identity, or suitability for a business operation. A list compares elements in order; a set compares membership without order; dictionaries compare matching key/value pairs independently of insertion order. Different sequence types need not compare equal even when they contain corresponding elements.

```python
assert [1, 2] == [1, 2]
assert [1, 2] != [2, 1]
assert (1, 2) != [1, 2]
assert {1, 2} == {2, 1}
assert {"a": 1, "b": 2} == {"b": 2, "a": 1}
```

```python
assert "model-A" != "model-a"
assert "ready" != " ready "
assert "7" != 7
assert 7 == 7.0
```

Text normalization is a business decision. Case-sensitive identifiers must not be silently converted to lowercase. For user-facing categories a deliberate normalization policy may be appropriate, but it must specify which differences are meaningful and reject invalid inputs.

### 4.1 Numeric equality across types

Python's built-in numeric types can compare equal across representations. Boolean is a subtype of integer, so `True` and `1` compare equal. Equal numeric values that are hashable also have equal hashes. If the business schema treats Boolean and integer values as different, enforce that schema explicitly.

```python
assert True == 1 == 1.0 == (1 + 0j)
assert False == 0 == -0.0
assert type(True) is bool
assert type(1) is int
assert isinstance(True, int)
assert len({True, 1, 1.0, 1 + 0j}) == 1
```

```python
from decimal import Decimal
from fractions import Fraction
assert Decimal("0.5") == Fraction(1, 2) == 0.5
assert hash(Decimal("0.5")) == hash(Fraction(1, 2)) == hash(0.5)
assert Decimal("0.1") != 0.1
```

The last result reflects the exact binary floating-point representation of `0.1`, not a broken equality operator. For measurement tolerances, use a documented approximate comparison, such as `math.isclose`, with application-defined tolerances. Approximate equality is not generally transitive, so do not turn it directly into a hash-key equality relation.

```python
from math import isclose
assert 0.1 + 0.2 != 0.3
assert isclose(0.1 + 0.2, 0.3, rel_tol=1e-9)
assert isclose(0.0, 0.0, abs_tol=1e-9)
```

### 4.2 Equality methods: a controlled preview

For custom objects, Python's comparison protocol can call `__eq__` and may try the other operand when a method returns `NotImplemented`. If neither operand implements the equality operation for that pairing, equality falls back to identity. An equality method can return a non-Boolean result; when a Boolean context is required Python attempts truth testing. `!=` is not universally just `not (a == b)` if a custom type independently defines inequality. Do not call special methods directly for ordinary comparisons. Full class design is deferred to the OOP curriculum.

```python
class Label:
    def __init__(self, text):
        self.text = text

    def __eq__(self, other):
        if not isinstance(other, Label):
            return NotImplemented
        return self.text == other.text

left = Label("ready")
right = Label("ready")
assert left is not right
assert left == right
assert left != "ready"
```

`NotImplemented` is a special return value for an unsupported operand combination. It is not `NotImplementedError`, which is an exception. Custom equality should usually model a consistent equivalence relation: reflexive (a equals itself), symmetric (a equals b implies b equals a), and transitive (a equals b and b equals c implies a equals c). Some existing values intentionally do not obey these intuitive laws.

### 4.3 NaN and container identity shortcuts

A floating-point NaN (not a number) does not compare equal to itself. Built-in containers can nevertheless treat an element as matching itself by identity. Distinct NaNs may both be stored in a set. If missing measurements are represented using NaN, specify a missingness policy rather than relying on ordinary equality or deduplication.

```python
from math import isnan
nan = float("nan")
other_nan = float("nan")
assert isnan(nan)
assert nan is nan
assert not (nan == nan)
assert nan in [nan]
assert nan in {nan}
assert other_nan not in {nan}
assert len({nan, other_nan}) == 2
```

In typical built-in collection membership, a reference to the exact stored object is sufficient to match, even when its value comparison would be false. String membership tests substrings; bytes membership supports subsequences and individual integer byte values. Neither is a hash-table lookup. Dictionary membership checks keys, not values. Custom containers may implement their own behavior.

```python
record = {"state": "ready"}
assert "state" in record
assert "ready" not in record
assert "ready" in record.values()
assert "ead" in "ready"
assert [1] in [[1], [2]]
```

In later ML code, NumPy arrays and tensor libraries may return elementwise comparison results rather than a single Boolean. Use the appropriate library's equality or tolerance reduction; do not assume the rules for Python lists apply to array objects. No external library is required here.

## 5. Hashing and hashability

A hash is an integer derived from an object's hashing behavior. Dictionaries and sets use this integer to narrow the search for candidate matching keys or elements. Hashing is not encryption, not an object ID, and not proof of equality. A hash function maps many possible objects into a limited range of integers, so distinct values can share a hash.

A hashable object supports a hash that remains stable throughout its lifetime and has compatible equality behavior. The programmer must preserve this contract when implementing custom classes. A single successful call to `hash()` is not sufficient to establish that a badly designed class will keep its hash stable.

For valid hashable objects `a` and `b`:

```text
a == b  implies  hash(a) == hash(b)
hash(a) == hash(b)  does NOT imply  a == b
```

A hash collision occurs when unequal objects have equal hashes. A collision is expected behavior, not necessarily an error. The data structure must still distinguish those objects.

```python
assert hash(1) == hash(1.0) == hash(True)
a = ("tenant-a", "request-1")
b = tuple(["tenant-a", "request-1"])
assert a == b
assert hash(a) == hash(b)
assert a is not b
```

A tuple can be constructed from components that represent a business key. Its hash is determined by its content hashing behavior, but the exact numerical result is not an application contract.

### 5.1 Which objects can be keys?

| Type or value | Hashable? | Explanation |
|---|---|---|
| `int`, `bool`, `float`, `complex` | Yes | Built-in immutable numeric objects with hashing behavior |
| `str`, `bytes` | Yes | Immutable text or byte sequence |
| `None` | Yes | Singleton with hashing support |
| `tuple` of hashable values | Yes | Hashing depends on all elements |
| `tuple` containing a list | No | The list does not support hashing |
| `frozenset` | Yes | Elements must already be hashable |
| `list`, `dict`, `set`, `bytearray` | No | Built-in mutable value-based containers |
| User-defined instance | Depends | Its class defines or inherits the equality/hash behavior |

Immutability is useful for stable keys, but it is not identical to hashability. An immutable outer tuple may contain an unhashable mutable list. Conversely, ordinary user-defined objects can have mutable attributes and still be hashable by identity. Avoid the blanket claim that every mutable object is unhashable.

```python
assert isinstance(hash("model-a"), int)
assert isinstance(hash(("tenant-a", 3)), int)
assert isinstance(hash(frozenset({"read", "write"})), int)
assert isinstance(hash(None), int)
```

```python
# EXPECT_ERROR: TypeError
hash([1, 2])
```

```python
# EXPECT_ERROR: TypeError
records = {[1, 2]: "invalid key"}
```

### 5.2 Mandatory trace: tuple containing a mutable list

Recall that the tuple's slots cannot be replaced, but its list child can change. Predict whether the tuple itself can be a dictionary key, then execute the following blocks separately.

```python
key = ("tenant-a", ["read"])
key[1].append("write")
assert key == ("tenant-a", ["read", "write"])
```

```python
# EXPECT_ERROR: TypeError
key = ("tenant-a", ["read"])
registry = {key: "approved"}
```

```python
# EXPECT_ERROR: TypeError
hash((1, {"status": "ready"}))
```

Repair the data model, not just the exception. If permissions have set semantics (order and repeated entries are irrelevant), choose a `frozenset`. If order and repetitions matter, use a tuple of hashable elements instead. Neither conversion is generally a recursive freeze of arbitrary nested data.

```python
key = ("tenant-a", frozenset(["read", "write", "read"]))
registry = {key: "synthetic-policy-a"}
lookup = ("tenant-a", frozenset(["write", "read"]))
assert registry[lookup] == "synthetic-policy-a"
```

```python
key = ("tenant-a", tuple(["first", "second"]))
registry = {key: "ordered-workflow"}
assert ("tenant-a", ("second", "first")) not in registry
assert ("tenant-a", ("first", "second")) in registry
```

The permission example illustrates equality only; it does not implement an access control system.

### 5.3 Testing whether a specific value supports hashing

`collections.abc.Hashable` checks a type-level hashing interface; it does not recursively validate the contents of a particular tuple, nor prove that a custom hash is stable. If needed, attempt `hash(value)` in a narrow `try` block to detect a `TypeError`. This is useful for diagnostics, not a complete validation strategy. For untrusted input, prefer a known key schema rather than calling user-defined hash or equality code indiscriminately.

```python
from collections.abc import Hashable
value = (1, [2])
assert isinstance(value, Hashable)
try:
    hash(value)
except TypeError:
    failed = True
else:
    failed = False
assert failed
```

## 6. How dictionaries and sets use hashing

Think of a small table containing a number of slots. To insert or search for a key, the implementation computes a hash and uses it to help find potential storage locations. It then checks matching candidates using identity and/or equality as appropriate. This diagram is a conceptual model, not a statement about the exact probing sequence or memory layout in a particular interpreter.

```text
key ──► hash calculation ──► candidate location(s)
                                 │
                        check candidate match
                           /             \
                       matched          not matched
                          │                  │
                   return/update      continue search
                  existing entry     or use free location
```

For a dictionary, an equal key represents the same logical mapping entry. For a set, an equal element represents membership already present. Equal hashes help find the candidates; an unequal key that happens to collide must remain distinguishable. The table is not indexed solely by hash value.

```python
mapping = {1: "integer"}
mapping[True] = "boolean"
mapping[1.0] = "float"
assert len(mapping) == 1
assert mapping[1] == mapping[True] == mapping[1.0] == "float"
```

```python
assert len({0, False, -0.0}) == 1
assert len({1, "1"}) == 2
assert frozenset({1, 2}) == {1, 2}
```

`set` itself is unhashable. Some built-in set lookup/removal methods accept a mutable set as a candidate for a stored `frozenset` by using an equivalent temporary frozen value. This is a specific set API convenience, not permission to use a mutable set as a dictionary key or insert it into another set.

```python
allowed = {frozenset({"read", "write"})}
assert {"write", "read"} in allowed
```

```python
# EXPECT_ERROR: TypeError
mapping = {{"read"}: "invalid"}
```

### 6.1 Demonstrating a deliberate collision

Here is a tiny custom class for observation only. Every instance deliberately returns the same hash. Equality still compares the identifier. Do not copy this hash implementation into a real key class: constant hashes degrade performance. The exercise assumes `code` is not changed after creation; the class is not mechanically immutable.

```python
class CollisionKey:
    def __init__(self, code):
        self.code = code

    def __eq__(self, other):
        if not isinstance(other, CollisionKey):
            return NotImplemented
        return self.code == other.code

    def __hash__(self):
        return 1

first = CollisionKey("A")
second = CollisionKey("B")
assert first != second
assert hash(first) == hash(second)
registry = {first: 10, second: 20}
assert len(registry) == 2
assert registry[CollisionKey("A")] == 10
assert registry[CollisionKey("B")] == 20
assert len({first, second, CollisionKey("A")}) == 2
```

The hash collision did not overwrite the first entry. Compare this with the numeric example: equal keys can overwrite; unequal colliding keys must coexist. Replacing a business key with `hash(key)` throws away this distinction and introduces a correctness defect.

### 6.2 Custom equality and the hashing contract (awareness)

If a class uses the default object equality and hashing, two separate instances generally represent distinct identities. Their attributes can change without redefining that identity. Defining a custom `__eq__` without supplying `__hash__` normally makes instances unhashable. This protects against an accidental mismatch between value-based equality and inherited identity-based hashing.

```python
class Box:
    pass

a = Box()
b = Box()
a.status = "ready"
b.status = "ready"
assert a != b
before = hash(a)
a.status = "stopped"
assert hash(a) == before
assert len({a, b}) == 2
```

```python
# EXPECT_ERROR: TypeError
class Label:
    def __eq__(self, other):
        if not isinstance(other, Label):
            return NotImplemented
        return True

hash(Label())
```

If a class defines equality from mutable fields and computes a hash from those fields, changing them while stored in a table can break lookup. This demonstration deliberately violates the contract. Do not expect a particular post-mutation lookup result across implementations.

```python
class BrokenKey:
    def __init__(self, number):
        self.number = number

    def __eq__(self, other):
        if not isinstance(other, BrokenKey):
            return NotImplemented
        return self.number == other.number

    def __hash__(self):
        return self.number

key = BrokenKey(10)
registry = {key: "value"}
before = hash(key)
key.number = 11
assert hash(key) != before  # contract violation; lookup not tested
assert len(registry) == 1
```

For now prefer plain immutable tuples of validated primitive values. Later class-design lessons can introduce immutable value objects, dataclasses, generated equality methods and carefully designed hashing. Even a frozen dataclass can contain mutable children; do not assume the decorator recursively freezes data.

## 7. Language guarantees versus implementation observations

CPython is one implementation of the Python language. It may reuse certain immutable objects, intern strings, cache small integers, or reuse constants compiled together. Another implementation or compilation context can make a different choice. An optimization is not an application contract.

```python
x = int("257")
y = int("257")
assert x == y
print("Observed identity:", x is y)
```

The identity result is intentionally not prescribed. It may vary across versions or implementations. The equality result must be true. The same caution applies to string construction:

```python
a = "model_registry"
b = "".join(["model", "_registry"])
assert a == b
print("Observed identity:", a is b)
```

A common CPython optimization caches a small range of integer objects. Do not memorize a cache range as a universal language rule. Avoid `is` with numeric or string literals; CPython may also emit a syntax warning for some literal identity comparisons. Use equality and, where required, explicit type checks instead.

```python
from sys import intern
a = intern("".join(["model", "_registry"]))
b = intern("model_registry")
assert a == b
assert a is b  # both interned references are retained
```

Explicit `sys.intern()` is a specialized optimization for strings, not a requirement for normal string equality or dictionary lookups. Retain references if deliberately using it. Do not introduce it without profiling and an ownership plan, especially for unbounded input.

### 7.1 Hash randomization and process boundaries

Python normally salts hashes of strings and bytes, so their numeric hash values can differ between interpreter invocations while remaining stable during a given process. Hashes can also depend on platform bit width and implementation. Never persist raw `hash()` as a distributed partition key, cache identifier, unique record ID or secure digest. If a stable digest is necessary, define a canonical byte serialization, a versioned algorithm and collision policy (covered in later data/system design lessons).

```python
text = "model_registry"
assert hash(text) == hash(text)
print("Observed hash:", hash(text))
```

Run this script twice in separate processes. Record the values but do not require them to differ. A fixed seed or a collision could produce the same value. In a disposable test shell, a controlled experiment may use `PYTHONHASHSEED=1 python example.py` and `PYTHONHASHSEED=2 python example.py` on POSIX shells; on PowerShell use `$env:PYTHONHASHSEED='1'` before launching Python, then remove it with `Remove-Item Env:PYTHONHASHSEED` if it was not previously set. Do not change production hash randomization to obtain persistent identifiers. If a seed was already configured, preserve and restore it or use a fresh shell.

| Behavior | Status | Engineering rule |
|---|---|---|
| `is` checks object identity | Language guarantee | Use for singletons and alias checks |
| IDs distinguish simultaneously living objects | Built-in contract | Retain references when comparing |
| `id()` is an address | CPython detail | Do not depend on memory layout |
| Equal hashable objects have equal hashes | Hash/equality contract | Use valid keys |
| Same hash proves equality | False | Compare keys, not only hashes |
| Small integers and strings share identity | May happen | Never rely on implicit interning |
| String/bytes hash values stable across processes | Not guaranteed | Never persist raw hashes |
| Set iteration order fixed by insertion | Not guaranteed | Use explicit ordered representation |

## 8. Business identity: the bridge from language to engineering

Object identity identifies a particular live Python object; business identity identifies an entity according to a domain contract. A service can reconstruct the same request in a new object, or change an object's fields without changing its Python identity. Neither object identity nor full dictionary equality alone necessarily tells you whether a request should be considered a replay.

```python
first = {"tenant": "A", "request": "r1", "model": "small"}
second = {"tenant": "A", "request": "r1", "model": "small"}
conflict = {"tenant": "A", "request": "r1", "model": "large"}
assert first is not second
assert first == second
assert first != conflict
assert (first["tenant"], first["request"]) == (
    conflict["tenant"], conflict["request"]
)
```

A real request may have a tenant identifier, request identifier, payload, timestamp, authentication context, and expiration. For this lesson we intentionally use a tiny synthetic schema. The business key is `(tenant, request)`; the model field is payload. Two records with the same key and equal payload are repeats; two records with the same key and different payload are conflicts. Records from different tenants do not share a business key even if their request IDs coincide.

| Situation | Correct mechanism |
|---|---|
| Verify two names alias a list | `is` |
| Check expected list contents | `==` |
| Distinguish absent field from zero | Explicit singleton or presence check |
| Find whether an event has already been recorded | Validated business key in dictionary or set |
| Identify conflicting duplicate request | Compare payload under the same business key |
| Represent an unordered capability combination | `frozenset` if that matches the domain |
| Store type-sensitive identities | Validate exact types or use an explicit type tag |

A real idempotency service must also consider atomic writes, concurrent workers, durable state, retention, authorization and reconciliation. The following local, single-process algorithm does not provide any of those guarantees.

## 9. Guided lab A — Classify repeated and conflicting requests

### 9.1 Problem and input/output contract

Build a local request audit that classifies each record as `NEW`, `REPEAT` or `CONFLICT`. It must not mutate input, must not replace the first accepted payload on conflict, and must preserve record order. This is a classification exercise only; no request is executed.

Input: exact built-in list, at most 1,000 entries. Each entry must be an exact dictionary with precisely three string field names: `tenant`, `request`, `model`. Each field value is an exact string of 1–32 ASCII characters drawn from letters, digits, hyphen and underscore. Case is significant; whitespace is invalid. Empty input is valid. All malformed inputs raise `ValueError`; no partial result escapes the function. Input is assumed stable during execution, not concurrently mutated. Reject arbitrary custom objects and subclasses; this keeps the teaching interface bounded.

Output: list of strings, one per input record in input order. For each key, retain the first model. A conflict does not change it. Repeating a conflicting payload later still yields `CONFLICT`, unless it matches the original model. No private data or identities are printed.

### 9.2 Prediction and decomposition

Consider these synthetic records before coding:

| Position | Tenant | Request | Model | Predicted status |
|---:|---|---|---|---|
| 0 | A | r1 | small | NEW |
| 1 | A | r1 | small | REPEAT |
| 2 | A | r1 | large | CONFLICT |
| 3 | B | r1 | large | NEW |
| 4 | A | r1 | large | CONFLICT |
| 5 | A | r1 | small | REPEAT |

Trace the dictionary after each step. At the end it should contain only `("A", "r1"): "small"` and `("B", "r1"): "large"`. The output has six values because every occurrence matters even though there are only two distinct keys.

```text
START → Validate input container and bound
      → Initialize empty first_payload dictionary and statuses list
      → For each record: validate exact schema and field values
      → Construct tuple business key
      → Key absent? yes → store model, append NEW
                 no  → same original model? yes → append REPEAT
                                            no  → append CONFLICT
      → Continue until records exhausted
      → Return statuses
Any invalid input → raise ValueError; no partial output returned
```

The validation for one record happens before its key is used. An exception after earlier valid entries discards the local partial structures from the caller's perspective; no input or external state was modified.

### 9.3 Implementation

```python
# LAB_A_IMPLEMENTATION
ALPHABET = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-_"


def valid_identifier(value):
    if type(value) is not str or not 1 <= len(value) <= 32:
        return False
    for character in value:
        if character not in ALPHABET:
            return False
    return True


def classify_requests(records):
    if type(records) is not list or len(records) > 1000:
        raise ValueError("invalid request collection")
    first_payload = {}
    statuses = []
    for record in records:
        if type(record) is not dict or len(record) != 3:
            raise ValueError("invalid request record")
        for field in record:
            if type(field) is not str:
                raise ValueError("invalid field name")
        if set(record) != {"tenant", "request", "model"}:
            raise ValueError("invalid request fields")
        for field in ("tenant", "request", "model"):
            if not valid_identifier(record[field]):
                raise ValueError("invalid identifier")
        key = (record["tenant"], record["request"])
        model = record["model"]
        if key not in first_payload:
            first_payload[key] = model
            statuses.append("NEW")
        elif first_payload[key] == model:
            statuses.append("REPEAT")
        else:
            statuses.append("CONFLICT")
    return statuses


sample = [
    {"tenant": "A", "request": "r1", "model": "small"},
    {"tenant": "A", "request": "r1", "model": "small"},
    {"tenant": "A", "request": "r1", "model": "large"},
    {"tenant": "B", "request": "r1", "model": "large"},
    {"tenant": "A", "request": "r1", "model": "large"},
    {"tenant": "A", "request": "r1", "model": "small"},
]
assert classify_requests(sample) == [
    "NEW", "REPEAT", "CONFLICT", "NEW", "CONFLICT", "REPEAT"
]
assert sample[0]["model"] == "small"
assert classify_requests([]) == []
```

`valid_identifier` limits the schema to simple primitives and makes key construction predictable. `type(value) is str` is an intentional exact-type policy; it is not the default recommendation for polymorphic code. The tuple preserves field boundaries: `("ab", "c")` differs from `("a", "bc")`. Avoid concatenating components without an unambiguous encoding. The dictionary stores original payloads rather than just membership, so it can distinguish an exact repeat from a conflict.

### 9.4 Correctness reasoning

Invariant after processing the first `i` valid records: the status list has length `i` and classifies those records against their first occurrence; the dictionary contains exactly the keys encountered, each mapped to the first model seen for that key. Initially the structures are empty, so the invariant holds. On a new key, insertion establishes the first model. On an existing key, equality determines the status and the dictionary remains unchanged. Thus the invariant holds after each iteration and implies the required output at termination. If an invalid record is encountered, explicit validation raises before returning any result; input ownership stays with the caller.

### 9.5 Test fixtures — write predictions first

Let `R(t,r,m)` denote a record with tenant, request and model respectively. Let `A=R("A","r1","small")`, `B=R("A","r1","large")`, `C=R("B","r1","small")`. Each use of a symbol means a record with those values, not necessarily the same object.

| Test | Input | Expected |
|---|---|---|
| A01 | `[]` | `[]` |
| A02 | `[A]` | `[NEW]` |
| A03 | `[A, separate copy of A]` | `[NEW, REPEAT]` |
| A04 | `[A, A]` sharing the same object | `[NEW, REPEAT]` |
| A05 | `[A, B, B, A]` | `[NEW, CONFLICT, CONFLICT, REPEAT]` |
| A06 | `[A, C]` | `[NEW, NEW]` |
| A07 | `R("ab","c","x"), R("a","bc","x")` as list | `[NEW, NEW]` |
| A08 | Case difference in tenant | `[NEW, NEW]` |
| A09 | Missing model field | `ValueError` |
| A10 | Extra field | `ValueError` |
| A11 | Boolean or integer request ID | `ValueError` |
| A12 | Empty tenant, whitespace or non-ASCII | `ValueError` |
| A13 | 33-character identifier | `ValueError` |
| A14 | 32-character identifier | `[NEW]` |
| A15 | Valid record followed by malformed record | `ValueError`; unchanged input |
| A16 | 1,001 records | `ValueError` |
| A17 | Tuple instead of input list | `ValueError` |
| A18 | 1,000 valid repeated records | One `NEW`, 999 `REPEAT` |

For each successful fixture check the exact ordered output and verify input preservation. For failing fixtures catch only the expected exception type and record the original input after the call. Do not make a failed test pass by deleting its assertion.

### 9.6 Fault injection and changed assumption

In a disposable copy, replace the business key with `record["request"]`. Predict which test fails (different tenants share request IDs). Run A06, restore the code, and verify the test passes again. Next change the conflict branch to overwrite `first_payload[key]`. A05 must expose the defect. Finally use `id(record)` as a key and explain why A03 fails despite A04 appearing correct.

Independent variation: business policy now treats tenant IDs as case-insensitive ASCII but request and model IDs remain case-sensitive. Preserve the existing validation before normalizing tenant only; revise A08 and add a test where a case-only model change is still a conflict. Do not apply this policy to real identifiers without agreement from their owner. Explain the migration implications for previously distinct tenants. Record expected versus observed outcomes and justify discrepancies.

## 10. Guided lab B — Build a type-sensitive identifier index

### 10.1 Problem and decision

Suppose a synthetic import contains identifiers `True`, `1`, `1.0`, and `"1"`. A plain dictionary can merge the first three because of Python's numeric equality rules. The import contract, however, treats Boolean, integer and textual identifiers as different categories, and prohibits floats altogether. Rejecting floats is intentional: they are not suitable identifiers in this exercise and may introduce precision, NaN and signed-zero issues.

Input is an exact list of up to 1,000 values. Valid values are exact `bool`, exact `int` in the range -1,000,000 to 1,000,000 inclusive, and exact `str` containing 1–32 characters from the ASCII alphabet defined in Lab A. Reject all other values, including floats, empty strings, `None`, subclasses and containers, with `ValueError`. The input must remain unchanged. Output is a new dictionary mapping tagged keys to occurrence counts. Its keys are two-element tuples, with first component `"bool"`, `"int"` or `"str"` and second component the original validated value. Case matters; no text-to-number conversion occurs. The dictionary follows ordinary insertion-order behavior; the contract is based on counts, not output display order.

```python
raw = {True: "Boolean", 1: "Integer", "1": "Text"}
assert len(raw) == 2
assert raw[True] == "Integer"
tagged = {("bool", True): "Boolean", ("int", 1): "Integer",
          ("str", "1"): "Text"}
assert len(tagged) == 3
```

The type tag makes the complete tuple unequal even though the second components may compare equal. This is distinct from object identity: two separately constructed strings with equal contents produce the same key. Tags are stable schema values, not addresses or `id(type(value))` results. Do not substitute `str(value)` for a tag, because it would merge integer `1` with string `"1"`.

### 10.2 Algorithm and trace

```text
START → Validate list type and length
      → Initialize empty count mapping
      → Read next value
      → Exact Boolean? → tag bool
        Exact integer? → check range, tag int
        Exact string?  → check length/alphabet, tag str
        Otherwise      → reject input
      → Construct (tag, value)
      → Increment previous count, default zero
      → Repeat until input exhausted
      → Return mapping
```

| Value read | Tagged key | Updated count |
|---|---|---:|
| `True` | `("bool", True)` | 1 |
| `1` | `("int", 1)` | 1 |
| `"1"` | `("str", "1")` | 1 |
| `True` | `("bool", True)` | 2 |
| `False` | `("bool", False)` | 1 |
| `0` | `("int", 0)` | 1 |

The invariant after processing `i` accepted values: the dictionary contains exactly the tagged keys observed so far, with each count equal to its frequency in the processed prefix. The sum of the counts is `i`. New keys start at one; existing keys increase by one. Invalid input yields no returned partial mapping.

### 10.3 Implementation

```python
# LAB_B_IMPLEMENTATION
ALPHABET = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-_"


def typed_key(value):
    if type(value) is bool:
        return ("bool", value)
    if type(value) is int:
        if -1000000 <= value <= 1000000:
            return ("int", value)
        raise ValueError("integer identifier out of range")
    if type(value) is str:
        if not 1 <= len(value) <= 32:
            raise ValueError("invalid text identifier length")
        for character in value:
            if character not in ALPHABET:
                raise ValueError("invalid text identifier character")
        return ("str", value)
    raise ValueError("unsupported identifier type")


def count_typed_identifiers(values):
    if type(values) is not list or len(values) > 1000:
        raise ValueError("invalid identifier collection")
    counts = {}
    for value in values:
        key = typed_key(value)
        counts[key] = counts.get(key, 0) + 1
    return counts


sample = [True, 1, "1", True, False, 0]
assert count_typed_identifiers(sample) == {
    ("bool", True): 2, ("int", 1): 1, ("str", "1"): 1,
    ("bool", False): 1, ("int", 0): 1,
}
assert count_typed_identifiers([]) == {}
assert sample == [True, 1, "1", True, False, 0]
```

Exact type checks are a deliberate schema restriction here. For a polymorphic API, `isinstance()` may instead be desirable. Do not use `isinstance(value, int)` alone for this contract, because it accepts Booleans as integers. Type checks are not authorization and do not replace domain checks. Count accumulation reuses File 16; the new contribution is defining equality via a validated tagged-key representation.

### 10.4 Fixture table

| Test | Input | Expected |
|---|---|---|
| B01 | `[]` | Empty mapping |
| B02 | `[True, 1, "1"]` | Three distinct keys, count one each |
| B03 | `[False, 0, "0"]` | Three distinct keys, count one each |
| B04 | `[True, True, 1]` | Boolean count two, integer count one |
| B05 | `["A", "a"]` | Two string keys |
| B06 | `[-1000000, 1000000]` | Two valid integer keys |
| B07 | `[1000001]` | `ValueError` |
| B08 | `[-1000001]` | `ValueError` |
| B09 | `[1.0]` | `ValueError` |
| B10 | `[float("nan")]` | `ValueError` |
| B11 | `[None]` | `ValueError` |
| B12 | `[[]]` | `ValueError` |
| B13 | `[""]` | `ValueError` |
| B14 | `["a b"]` | `ValueError` |
| B15 | `["a" * 32]` | One valid string key |
| B16 | `["a" * 33]` | `ValueError` |
| B17 | `[True, 1.0]` | `ValueError`; no partial result |
| B18 | `[1] * 1001` | `ValueError` |
| B19 | `[1] * 1000` | Integer key count 1000 |
| B20 | `(1, 2)` | `ValueError` |
| B21 | `["é"]` | `ValueError` |
| B22 | `[str subclass instance]` | `ValueError` |

In addition to dictionary equality, inspect the exact types of tagged key components. A misleading assertion such as `[("bool", 1)] == [("bool", True)]` can pass even if the implementation accidentally substituted an integer for a Boolean. Verify schema invariants explicitly.

### 10.5 Negative checks and independent variation

In a scratch copy, replace `key = typed_key(value)` with `key = value`. B02 must fail. Restore the correct implementation. Next change the first condition to `isinstance(value, int)` and return the integer tag; B02 and B03 must expose the Boolean misclassification. Restore the code and repeat the fixtures.

Change the contract to accept only canonical string IDs and reject all numeric and Boolean values, even if they could be converted. Write a new oracle before editing the function. Show that `"1"` is accepted, `1` is rejected, and `True` is rejected. Do not silently stringify existing stored identifiers or claim the change is backward-compatible.

## 11. Independent coding exercises — no AI during the first attempt

These tasks are deliberately not solved here. Use the same progression each time: write requirements and predicted results, choose a key representation, draw a trace, implement, test, explain and review. Keep inputs synthetic and bounded. If you use AI after your first attempt, preserve the original tests and record what assistance changed.

### Exercise A — Alias versus duplicate object (beginner)

Given a list of small lists, return two counts: the number of distinct live objects referenced and the number of distinct list contents. Inputs are lists of at most 50 lists of integers, at most 10 integers per inner list. Use `is` or `id()` only for the lifetime-local identity count; keep the references alive throughout the call. For value-based uniqueness, convert validated inner lists to tuples. Reject nonconforming input, including Boolean elements if you choose the exact-int policy; state the policy. Do not modify input.

Fixtures: with `a = [1, 2]`, `b = [1, 2]`, input `[a, a, b]` has two distinct objects and one distinct value. `[a, [2, 1]]` has two objects and two values. Empty input yields `(0, 0)`. A nested list element violates the integer contract. Changed assumption: count order-insensitive values only after explicitly deciding how repetitions matter; explain why a set would lose frequency.

Acceptance: tests distinguish aliasing and equality, include empty and invalid inputs, and verify exact results after the input is changed in a separate call. Explain why object IDs must not escape as durable keys.

### Exercise B — Detect conflicting inventory records (beginner → intermediate)

Given synthetic `(warehouse, sku, quantity)` records, identify each first occurrence, repeat and conflict by `(warehouse, sku)` with the first quantity as reference. Enforce nonempty ASCII identifiers, exact integer quantity in 0–1000 inclusive, a 100-record limit, and reject invalid rows. Preserve zero quantity. Return ordered statuses, without mutating the source. Write your own implementation rather than copying Lab A.

Fixtures: `[("W1", "A", 0), ("W1", "A", 0), ("W1", "A", 2), ("W2", "A", 2)]` gives `NEW, REPEAT, CONFLICT, NEW`; empty input gives empty output; a Boolean or negative quantity is invalid. For a policy change, classify any different quantity as `UPDATE` and update the stored quantity. Write a new sequence test `[0, 2, 2, 0]` under the same business key to distinguish the two policies.

Acceptance: compound keys prevent cross-warehouse collision, tests detect replacement of the first-value rule, and input remains unchanged.

### Exercise C — Ordered and unordered capability keys (intermediate)

Represent two catalogs: unordered unique capabilities and ordered execution stages. Accept only lists of nonempty strings from `read`, `write`, `review`. Reject other types and unknown values; limit inputs to 20 elements. Use immutable representations as keys in separate registries. Preserve repeated stages in the ordered registry; repeated capabilities do not change the unordered key.

Fixtures: `['read', 'write']` and `['write', 'read', 'read']` yield equal capability keys but unequal stage keys. Two empty inputs produce equal empty keys in their respective registry. An embedded list or unknown capability is rejected. Changed assumption: capabilities become an ordered workflow; redesign the key and explain why the previous mapping cannot be safely reused without migration.

Acceptance: use tuples/frozensets according to semantics, demonstrate lookup using independently constructed equal keys, test invalid input, and explain what information each conversion discards. Do not present a registry match as permission to perform an action.

### Exercise D — Collision-safe lookup investigation (intermediate)

Design a toy lookup of at most 20 validated text keys. First use a list of `(key, value)` pairs as a linear-search reference. Then implement a dictionary-based equivalent. Simulate a deliberately poor toy hash `len(key) % 2`; show why a dictionary indexed only by this integer loses unequal keys. Use `"ab"` and `"cd"` to force a collision. No custom class is required. The correct design must use the full text key or retain collision buckets and compare full keys.

Fixtures: empty lookup, two unequal colliding keys, an equal key update, missing key and an invalid input. Changed assumption: use composite `(tenant, key)` pairs and repeat the collision investigation. Acceptance: the correct implementation agrees with the independent linear-search oracle, the defective implementation fails at least one retained test, and you can explain why equal hashes are not proof of equality.

## 12. Time, space and engineering trade-offs

The cost of equality depends on type and content. Comparing two lists can stop at the first unequal element, but equal lists may require comparison of all corresponding elements. Nested equality can be more expensive; custom comparison code may perform arbitrary work or raise exceptions. Identity testing does not traverse contents. In normal implementations, identity comparisons have constant work with respect to object content size; this is an engineering model, not a timing guarantee.

| Operation | Typical cost model | Qualification |
|---|---|---|
| `a is b` | O(1) | Does not compare contents |
| Equality of two flat lists of length n | O(n) worst case | Assumes constant-cost element comparisons |
| Hashing a newly examined length-L string | O(L) content work | Implementations may cache a hash |
| Hashing a tuple of k primitive elements | O(k) element-hash operations | Element hash cost matters |
| Dict/set lookup by short, well-behaved key | Expected O(1) | Collisions and equality costs can degrade it |
| Linear scan for a matching key | O(n) worst case | Per-comparison cost matters |

Hash-based collections trade additional storage for efficient expected lookup. Do not promise hard constant latency or ignore costs of input validation, tuple construction, key hashing and equality. Pathological collision behavior can make a lookup examine many stored keys. Normal hash randomization mitigates some adversarial string/byte workloads but is not a complete defense. Set iteration and dictionary storage are separate issues: dictionaries preserve insertion order; set iteration order is not guaranteed.

For Lab A with n records, u distinct business keys and maximum field length L, validation and key construction/comparison typically require O(nL) total work assuming normal hash behavior and bounded primitive keys. Under the fixed 32-character policy this is expected O(n). Output storage is O(n), and the first-payload dictionary uses O(u) entries. If string storage is counted rather than just references, include their lengths. For Lab B, the count mapping uses O(u) entries; expected O(nL) work, with fixed L and integer bound giving expected O(n). These are not guaranteed worst-case bounds for arbitrary inputs or custom objects. Both labs bound n to 1,000. There is no wall-clock benchmark claim.

When deciding between a set and dictionary, ask whether you need membership alone or a value for each key. When deciding between tuple and frozenset, ask whether position and repetition are meaningful. When designing distributed systems, choose an explicit serialized identity rather than a local hash or address. A stable digest alone still has a collision policy; it does not prove equality.

## 13. Systematic debugging and misconception review

Use the smallest reproducible input. Keep the original objects alive, write the expected equivalence policy, and compare `type`, equality, identity, and hashability separately. Avoid logging real keys, raw identities or confidential payloads. Catch specific exceptions around the operation under investigation, not the entire program. Retain the failing case as a regression test.

| Symptom | Likely cause | Diagnostic | Repair |
|---|---|---|---|
| Separate equal lists treated as different business records | `is` used instead of value or business-key equality | Test two equal fresh lists | Compare a validated key or values |
| Valid zero replaced with default | Truthiness used for missingness | Test `0`, `None`, empty and absent | Use explicit presence/sentinel rules |
| `TypeError: unhashable type` | Mutable built-in or nested unhashable element | Trace key components | Choose a domain-correct immutable representation |
| Count unexpectedly drops for `True` and `1` | Numeric equality and compatible hashes | Inspect types and key count | Validate or tag key types |
| Unrelated records merged | Hash used as entire identity | Deliberately collide keys | Retain full equality-compatible keys |
| Lookup fails after object mutation | Invalid custom key contract | Compare pre/post hash and equality fields | Use stable key state and rebuild index safely |
| Different worker reports different hash | Runtime hash randomization | Compare separate synthetic runs | Define a versioned durable key |
| `a == a` is false for NaN | Special numerical semantics | Test `math.isnan(a)` | Apply explicit missing/invalid measurement policy |

### 13.1 Debug a defective repeat detector

```python
# Deliberate logical defect: identity used for business equality.
a = ["tenant-a", "r1"]
b = ["tenant-a", "r1"]
assert a is not b
assert a == b
incorrect_repeat = a is b
correct_repeat = tuple(a) == tuple(b)
assert incorrect_repeat is False
assert correct_repeat is True
```

A successful run of this demonstration confirms the defect exists in the first expression; it is not evidence that the defective expression is acceptable. The repair still requires validating the fields and choosing the right business key.

### 13.2 Debug a hash-only index

```python
def toy_hash(text):
    return len(text) % 2

bad = {}
for key in ["ab", "cd"]:
    bad[toy_hash(key)] = key
assert len(bad) == 1  # demonstrates data loss
correct = {"ab": 1, "cd": 2}
assert len(correct) == 2
assert correct["ab"] == 1
assert correct["cd"] == 2
```

Do not fix this by changing the test data to avoid the collision. Restore complete keys and verify unequal colliding inputs. Review code produced by AI for similar shortcuts, especially `id()`-based deduplication and `hash()`-based persistence.

## 14. Real-world engineering applications and boundaries

| Discipline | Example | Lesson contribution | Additional requirements outside this lesson |
|---|---|---|---|
| Software engineering | Compare domain objects | Separate ownership from value equality | Class invariants, interface contracts, testing |
| Data engineering | Deduplicate event batches | Composite natural keys; conflicts vs repeats | Durable uniqueness constraints, late arrivals, reconciliation |
| Backend engineering | Request replay detection | Tenant-scoped keys | Authorization, atomicity, expiry, concurrency |
| ML engineering | Dataset split ID overlap | Validated sample identities | Data lineage, leakage controls, group/time splitting |
| MLOps | Model/config registry | Stable semantic keys | Versions, artifact digests, provenance, rollback |
| AI infrastructure | Cache request classification | Equality of validated key fields | Canonical serialization, model revision, privacy, eviction |
| Agentic AI | Repeated tool invocation | Distinguish logical action from object identity | Action authorization, replay safety, human approval |

For example, checking overlap between train and test record IDs can detect one class of leakage but does not detect duplicate content under different IDs or correlated records. Similarly, a tuple key identifying a model request is insufficient for a real response cache unless it also captures every output-relevant field and the relevant security/tenant boundary. These are downstream engineering design problems, not claims that the tiny labs implement production services.

## 15. Knowledge checks, mastery and independent verification

Answer before reading the key below:

1. Can two live objects have equal values but distinct identities? Give a counterexample to the claim that equality implies identity.
2. Can an object's `id()` change while it is alive? Can it be reused later?
3. Why is `is None` different from `not value`?
4. Why does a tuple containing a list fail hashing even though the tuple is immutable?
5. Is `hash(a) == hash(b)` enough to establish equality? Why?
6. Why does `{True, 1, 1.0}` contain one member?
7. Can a user-defined object with mutable attributes be hashable? Under what contract?
8. Why can a `Hashable` ABC test succeed for a tuple whose `hash()` raises?
9. What changes when a class overrides `__eq__` but not `__hash__`?
10. Why should numeric and string `is` observations not be used as correctness tests?
11. Why is a fresh equal dictionary not necessarily a new business request?
12. What is the difference between an exact repeat and a conflict in Lab A?
13. Why must a typed-key test inspect the actual type of a stored value?
14. Why is NaN unsuitable as an ordinary equality-based business identifier?
15. Why should hashes and object IDs not be persisted as unique distributed identifiers?

### 15.1 Self-check answer key (after the attempt)

1. Two separate `[1]` lists are equal but not identical. 2. It stays constant during the lifetime; the token may be reused after the lifetime ends. 3. Zero and empty collections are false too. 4. Tuple hashing requires hashable elements; the list is unhashable. 5. No; unequal objects can collide. 6. The values compare equal across numeric types and their hashes agree. 7. Yes, for example inherited identity-based equality and hashing; the hash must stay stable and equal objects must share hashes. 8. The ABC checks interface presence, not nested values or semantic correctness. 9. Normally instances become unhashable unless a compatible hash is explicitly supplied or restored. 10. Object reuse is an implementation choice, not a portable value-comparison contract. 11. The domain key can match even if memory objects are distinct. 12. Repeat matches the first model, conflict differs without replacing the first model. 13. Python equality may mask type substitutions, e.g. `1 == True`. 14. NaN is not equal to itself; identity-aware containers may behave differently for the same reference versus different NaNs. 15. IDs are lifetime/process-local; hashes may collide and vary across processes or platforms.

### 15.2 Evidence record

For every guided lab and independent exercise, record interpreter version, OS, filename, input contract, paper predictions, actual output or exception, input-preservation check, changed assumption, defect injected, test that detected it, restoration result and a brief explanation in your own words. Keep the evidence local and synthetic. A failed test is useful evidence when faithfully documented; never fabricate a successful run.

Suggested gate (provisional pending approved curriculum standards): at least 13/15 correct knowledge answers, all required lab fixtures passing, all four independent exercises implemented and defended, and no unresolved correctness errors involving identity/equality, hashing, data loss, invalid input or ownership. If a critical misconception persists, revisit the relevant section and solve a new fixture before progressing. Do not claim completion just because a supplied example executed.

### 15.3 AI-assisted coding verification

First complete the trace, key policy, test oracle and an independent implementation without AI. Afterwards you may request a code review, not an answer-only replacement. Inspect each proposed change for type conflation, mutable keys, hash-only indexes, accidental use of `is` for values, and lost conflict detection. Run your original tests plus a new independently written holdout. If the assistant claims a test was executed, require actual command/output evidence. Do not allow test deletion, changed expected results or broad exception swallowing to conceal a bug. Explain the algorithm and modify one rule without AI before signing off your own learning evidence.

## 16. Summary and downstream handoff

Identity answers whether references refer to the same object; equality answers whether objects compare equal according to their types. Hashability is a stable contract that supports hash-based membership and lookup. Equality implies equal hashes for valid hashable objects, but equal hashes do not imply equality. Immutable containers can have unhashable children, and some mutable user-defined objects can remain identity-hashable. Use domain-defined keys, not implementation addresses or cached object identities, to identify business records.

You should now be able to predict, implement and verify all required comparisons and key policies without depending on a specific integer cache, string interning pattern or raw hash value. The next lesson, `22-builtins-len-sum-min-max-abs-round-and-type.md`, develops the common built-in functions. File 23 owns the deeper absence/sentinel contract; Module 03 owns formal control flow; Module 04 owns function design; later OOP and DSA material owns custom value classes, formal hashing algorithms and advanced data structure analysis. Do not advance until your own evidence and applicable curriculum gates are satisfied.
