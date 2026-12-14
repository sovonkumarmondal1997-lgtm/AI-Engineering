# Python container protocols — `__getitem__`, `__len__`, `__iter__` and `__contains__`

**Lesson:** 13.04 · Category position 53/69 · Module position 04/20  
**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**Subcategory:** `SC02-Container-Numeric-and-Callable-Protocols/`  
**File:** `04-container-protocols-getitem-len-iter-and-contains.md`  
**Baseline:** Python 3.13 · Standard library only · Synchronous, in-memory examples  
**Suggested study time:** 3–5 hours, excluding independent remediation.

## 1. Purpose, prerequisites and learning outcomes

Python's built-in collections feel natural because you can use the same language operations on different objects: `len(records)`, `records[0]`, `for record in records`, and `record in records`. This lesson teaches you to design your own collection with that same predictable experience. The difficult part is not writing four double-underscore methods. It is deciding what the operations mean, which operations make sense, what happens on invalid input, and whether the methods agree with each other.

A collection may represent an inference batch, a list of evaluation results, a registry of data sources, or a sequence of tasks. A caller should not need to know whether the backing storage is a tuple, a list, a dictionary, or a computed sequence. At the same time, the abstraction must not hide surprising costs or incompatible behavior.

After this lesson you should be able to:

- distinguish sequence-like containers, mapping-like containers, iterables and iterators;
- trace implicit special-method dispatch and implement the four container hooks;
- design correct positional indexing, negative indices, slicing and key lookup;
- distinguish missing keys, invalid index types, out-of-range indices, iterator exhaustion and absent values;
- predict iteration and membership fallback, including explicitly disabled operations;
- explain the relationship between length, emptiness and truth testing;
- design independent traversals, ownership boundaries and consistent membership semantics;
- choose delegation, a plain collection, or a custom wrapper based on requirements and costs;
- verify behavior with independent expected values, negative cases, deliberate defects and an explanation without AI assistance.

### 1.1 Prerequisite diagnostic

Before proceeding, answer each question and perform a small local experiment. Prior files are references, not proof that you have mastered them.

| Check | Owning lesson/module | Expected readiness |
|---|---|---|
| What are the indices of a list of three elements? What does `[-1]` mean? | M02 list, tuple and sequence lessons | Explain zero-based indexing and ordinary slices. |
| How are two names referencing a list different from copying the list? | M02 mutability, identity and copying | Draw the shared reference and predict mutation effects. |
| How does a dictionary differ from a list? | M02 dictionary and membership lessons | Explain key lookup versus position and key membership. |
| How do you distinguish `TypeError`, `ValueError`, `IndexError`, `KeyError`? | M06 exceptions and validation | Catch the intended error narrowly; avoid bare `except`. |
| Can a class keep its own per-instance state? | M10 class and data modelling | Write an initializer, state an invariant, explain composition. |
| Why is a type annotation not runtime validation? | M11 typing and interface contracts | Demonstrate an invalid runtime input separately from a checker diagnostic. |
| What do `iter()` and `next()` return? | M12.01 iteration | Explain exhaustion and repeatability; obtain two independent list iterators. |
| How can equal objects have different identities? | 13.02 representation/equality/hash | Distinguish identity, equality, hashing and membership. |
| Why is ordering not required to iterate a collection? | 13.03 rich comparison | Distinguish iteration order from a mathematical order relation. |

If any check fails, return to the corresponding lesson and implement a minimal experiment before attempting the labs. Module 09 owns basic test design; revisit it if you cannot run a `unittest` suite. The advanced ABC and interface hierarchy is owned by 13.08, descriptor lookup by 13.11, numeric protocols by 13.05 and runtime internals by later modules. We use those concepts only as far as this lesson needs them.

### 1.2 How to study and run the examples

Follow theory → predict → hand-write → trace → execute → change one assumption → test → repair → independently explain. Each numbered Python block is a separate runnable script unless the instructions explicitly say otherwise. Use a user-owned scratch directory outside the curriculum tree. Do not add permanent lab directories or install third-party packages. Run `python --version`, then `python example.py` (or your environment's `python3` / `py -3.13`). Use normal mode, not `-O`; assertions in examples check observations, not untrusted data. All output shown is expected output, not a claim that you have executed it. Synthetic data only; no network, GPU, credentials, files or database services required.

## 2. Containers from first principles

Imagine a tray holding four numbered cards. You can ask how many cards exist, retrieve the card at a position, inspect all cards, or ask whether a particular number appears. That describes a sequence. A locker directory instead associates a locker identifier with a value: the key `"model-a"` has meaning independent of its position in the directory. That describes a mapping. A set models membership without positional retrieval. Each can be a collection, but the same collection operations need not make sense for all of them.

| Term | Meaning | Example |
|---|---|---|
| Container | Broadly, an object representing or holding members. | List, set, dictionary, custom batch. |
| Sequence-like object | Collection addressed by positions in a meaningful order. | Tuple, range, batch of record IDs. |
| Mapping-like object | Association of keys with values. | Dictionary of model IDs to versions. |
| Iterable | Object from which `iter()` can obtain an iterator. | List, generator, custom sequence. |
| Iterator | Object with a traversal position, supplying successive values via `next()` until exhausted. | `iter([1, 2])`. |
| Protocol | Behavioral convention that allows language operations to cooperate with a type. | `__iter__` returns an iterator. |
| Contract | Promised meaning, result, failure behavior and cost assumptions of an interface. | Index `0` retrieves the first item; absent index raises `IndexError`. |
| Invariant | Condition intended to hold throughout the object's supported lifetime. | Reported length equals stored item count. |
| Snapshot | Collection whose structure is captured at a point in time. | Tuple created from a list. |
| View | Object exposing data backed by another object, often reflecting changes to it. | Dictionary keys view. |

These are semantic distinctions, not interchangeable `isinstance` tests. For instance, a generator is iterable and is an iterator, but need not be sized or indexable. A dictionary is ordered by insertion in modern Python, but is not a positional sequence. A range describes a computed sequence rather than storing all its members. ABC recognition is a separate concern; 13.08 develops it.

### 2.1 Choose the model before writing methods

| Operation | Sequence | Mapping | Set-like collection |
|---|---|---|---|
| `len(c)` | Number of positions | Number of keys | Number of distinct members |
| `c[key]` | Integer-like position or supported slice | Key lookup | Normally unsupported |
| `iter(c)` | Elements in sequence order | Keys by normal mapping convention | Members, no positional contract |
| `value in c` | Normally element membership | Normally key membership | Member membership |
| Duplicate values | Usually allowed | Values may repeat; keys unique | Distinct members |
| Missing lookup | `IndexError` for invalid position | `KeyError` for absent valid key | Not applicable |

A string is a notable special case: string membership means substring membership, not merely matching a single character. A custom collection may define a different membership contract, but if it claims to be sequence-like, surprising departures from element membership need strong justification. Do not assume every iterable supports length, slicing or efficient membership.

**Block 1 — same syntax, different contracts**

```python
batch = [10, 20, 10]
registry = {"encoder": 10, "ranker": 20}
unique = {10, 20}
print(len(batch), batch[0], 10 in batch)
print(len(registry), registry["encoder"], 10 in registry)
print(list(registry), 10 in registry.values())
print(len(unique), 10 in unique)
print("en" in "encoder")
```

Expected output:

```text
3 10 True
2 10 False
['encoder', 'ranker'] True
2 True
True
```

Notice that the value 10 exists in the registry's values, but it is not a key. Iterating the registry yields names. The batch retains duplicates; using a set to represent it would discard information. A method named `has_id()` might be more appropriate than changing mapping membership to search values.

## 3. How Python dispatches container operations

When you write `batch[1]`, Python does not know what a batch is in business terms. It follows the object's type's special-method machinery. The class translates Python syntax to a storage operation or domain-specific operation. For ordinary classes, the following approximations give a useful mental model; they are not literal interpreter implementations.

| Expression | Hook and result |
|---|---|
| `c[key]` | Roughly `type(c).__getitem__(c, key)`; return the selected value or slice result. |
| `len(c)` | Invoke `__len__` on the type; return a nonnegative integer length. |
| `iter(c)` | Invoke `__iter__` on the type, or use the old sequence iteration fallback. |
| `x in c` | Use `__contains__` if supplied; otherwise fall back to traversal. |
| `x not in c` | Negate the membership result. There is no separate `__not_contains__`. |
| `bool(c)` | Prefer `__bool__`; otherwise use `__len__`; otherwise true by default. |

Special methods should be declared on the class. Assigning an instance attribute named `__len__` does not generally alter implicit length dispatch. Explicitly calling that attribute is not the same operation. The runtime may bypass ordinary attribute lookup for implicit special methods; detailed slots and descriptor resolution are out of scope here.

```text
caller                         custom wrapper                    storage
batch[1]  ------------------>  __getitem__(1)  ---------------->  tuple[1]
len(batch) ----------------->  __len__()       ---------------->  len(tuple)
iter(batch) ---------------->  __iter__()      ---------------->  iter(tuple)
10 in batch ---------------->  __contains__(10) --------------->  10 in tuple
                                   |
                              public contract
```

**Block 2 — class versus instance special method lookup**

```python
class Size:
    def __len__(self):
        return 3

value = Size()
value.__len__ = lambda: 99
print(value.__len__())
print(len(value))
```

Expected output:

```text
99
3
```

The explicit call resolves the instance attribute; the implicit built-in uses the special method on the type. Do not monkey-patch production objects to fix a container contract. Repair the class and regression-test its public operations.

## 4. `__getitem__`: retrieval, indexing and slicing

### 4.1 Positional lookup

In an ordinary sequence of length `n`, valid nonnegative indices are `0` through `n - 1`. Conventional negative indices count from the end. For a negative index `i`, normalize by adding `n` once, then require `0 <= i < n`. Do not clamp an invalid single index, and do not normalize repeatedly with modulo arithmetic: `-4` is invalid for a length-three sequence, even though `-4 % 3` is `2`.

Python sends the supplied index to your `__getitem__`; it does not automatically normalize negative values for arbitrary user-defined classes. If you delegate to a tuple, its implementation supplies the expected behavior. For manual normalization use `operator.index(key)` rather than `int(key)`: the latter would silently truncate a float or parse a string. An object implementing `__index__` can be valid as a lossless integer-like index. `bool` is an integer subtype and works for built-in indexing (`True` selects 1). A domain API may explicitly reject booleans, but that choice needs documentation.

| Request on `[10, 20, 30]` | Expected result |
|---|---|
| `c[0]` | `10` |
| `c[2]` or `c[-1]` | `30` |
| `c[-3]` | `10` |
| `c[3]` or `c[-4]` | `IndexError` |
| `c[1.0]` or `c['1']` | `TypeError` for ordinary built-in indexing |
| `c[True]` | `20` for built-in indexing |

**Block 3 — implement single-position normalization**

```python
from operator import index

class Positions:
    def __init__(self, values):
        self._values = tuple(values)

    def __getitem__(self, key):
        i = index(key)
        n = len(self._values)
        if i < 0:
            i += n
        if not 0 <= i < n:
            raise IndexError("position out of range")
        return self._values[i]

class Last:
    def __index__(self):
        return -1

p = Positions([10, 20, 30])
print(p[0], p[-3], p[Last()], p[True])
for invalid in (3, -4, 1.2, "1"):
    try:
        p[invalid]
    except (IndexError, TypeError) as error:
        print(type(error).__name__)
```

Expected output:

```text
10 10 30 20
IndexError
IndexError
TypeError
TypeError
```

This deliberately narrow introductory wrapper does not support slices yet. Trace `p[-3]`: `index(-3)` returns `-3`, `n` is `3`, normalization returns `0`, the bounds check passes, and tuple index `0` returns `10`. For `-4`, normalization returns `-1`; the check fails before indexing. In production code, delegate to an existing well-tested sequence unless you need to compute or translate positions yourself.

### 4.2 Slice objects

The syntax `c[start:stop:step]` supplies a `slice` object to `__getitem__`, not a ready-made collection of positions. Omitted components are represented as `None`. The stop is excluded in conventional sequences. A step may be negative, in which case the direction is reversed; zero is invalid. Ordinary built-in slices clamp out-of-range endpoints instead of raising `IndexError` just because endpoints exceed the length. An invalid component type may still raise `TypeError`.

`slice.indices(n)` is useful when manually implementing a finite sequence: it normalizes a slice for length `n` and returns `(start, stop, step)` suitable for `range`. Do not use the normalized result to build a second slice for built-in indexing; a normalized negative stop sentinel can be interpreted again as an ordinary negative index and produce a different result. For delegation, pass the original slice object directly.

**Block 4 — trace slice normalization and delegation**

```python
class Window:
    def __init__(self, values):
        self._values = tuple(values)

    def __getitem__(self, key):
        if isinstance(key, slice):
            print("normalized", key.indices(len(self._values)))
        return self._values[key]

w = Window([10, 20, 30, 40, 50])
print(w[1:4:2])
print(w[::-1])
print(w[20:30])
print(w[-100:100:2])
try:
    w[::0]
except ValueError as error:
    print(type(error).__name__)
```

Expected output:

```text
normalized (1, 4, 2)
(20, 40)
normalized (4, -1, -1)
(50, 40, 30, 20, 10)
normalized (5, 5, 1)
()
normalized (0, 5, 2)
(10, 30, 50)
ValueError
```

Dry-run `w[1:4:2]`: positions generated by `range(1, 4, 2)` are 1 and 3. The result references those elements. Dry-run `w[::-1]`: positions 4, 3, 2, 1, 0 are traversed in that order. No additional element at -1 is included. The diagnostic print is for learning only; routine indexing should not print or disclose data.

### 4.3 Choose slice return types explicitly

A custom sequence can return a tuple, list, another instance of its class, or a view, depending on its public contract. Returning the same class preserves methods and domain invariants but can require revalidation, metadata propagation, and a clear subclass policy. Returning a tuple is simpler for a read-only snapshot but callers lose custom methods. A view can avoid copying references, but now callers must understand backing-store lifetime, mutation, and bounds. Returning an iterator changes repeatability and size semantics; it is usually not a good default for conventional slicing.

For the guided batch below, choose tuple slices. We want a small predictable read-only selection, not another validated batch. It is a design decision, not a Python requirement. The existing elements are referenced rather than recursively cloned. Whole-tuple and empty-tuple slices may be reused by an implementation; do not assert distinct identities for all slices.

### 4.4 Mapping key access

Mapping lookup answers a different question: "What value corresponds to this key?" A mapping can have an integer key such as 0 or -1, with no positional meaning. Key 0 is not the first entry. A slice is just another object passed to `__getitem__`; it has no automatic sequence meaning for a mapping. If your mapping accepts only string keys, explicitly reject other types. A generic dictionary allows hashable keys (including hashable slices in Python 3.12+ when their components are hashable), but a custom mapping is free to establish a narrower contract. Missing valid key → `KeyError`, not `IndexError`.

Mutation is a separate protocol: `c[key] = value` invokes `__setitem__`, and `del c[key]` invokes `__delitem__`. A read-only wrapper can omit both. Mutating a sequence requires maintaining its index, length and iteration contracts; mutable mapping operations must preserve key semantics. Full mutable collection interfaces are deferred to 13.08.

Never return `None` to signal absent keys if `None` could be a legitimate stored value. If optional lookup is helpful, provide an explicit `get`-style method with a default; avoid silently changing the subscription contract.

**Block 5 — simple mapping-like registry**

```python
class Registry:
    def __init__(self, versions: dict[str, str | None]) -> None:
        # This demo accepts a small, already trusted dictionary.
        self._versions = dict(versions)

    def __getitem__(self, key: str) -> str | None:
        if not isinstance(key, str):
            raise TypeError("registry key must be a string")
        return self._versions[key]

    def __len__(self) -> int:
        return len(self._versions)

    def __iter__(self):
        return iter(self._versions)

    def __contains__(self, key: object) -> bool:
        return isinstance(key, str) and key in self._versions

r = Registry({"encoder": "v1", "ranker": None})
print(len(r), list(r))
print(r["ranker"], "ranker" in r, "v1" in r)
try:
    r["missing"]
except KeyError:
    print("KeyError")
try:
    r[0]
except TypeError:
    print("TypeError")
```

Expected output:

```text
2 ['encoder', 'ranker']
None True False
KeyError
TypeError
```

The annotation describes intended dictionary content; this minimal demonstration does not validate arbitrary incoming dictionary entries. The boundary in an actual service must validate both keys and values. Here membership deliberately returns false for unsupported key types while direct lookup rejects them. The caller knows a string key may have a stored `None`. This is a mapping-like interface, not a claim that it implements the entire `Mapping` ABC. If a standard mapping API is needed, use `dict` directly or study 13.08.

## 5. `__len__`, emptiness and truth-value testing

`__len__` reports a count; it must return a nonnegative integer. It should not return the last index, total byte size, capacity, or number of remaining iterator items unless that is explicitly what the collection represents. A length-three collection has last position two. A stable read-only collection should report the same length before and after traversal.

The interpreter checks the return contract when calling `len()`. A float result produces `TypeError`; a negative result produces `ValueError`. CPython uses a bounded native size for `len`, so returning a value beyond `sys.maxsize` raises `OverflowError` in this implementation. An ordinary custom container should avoid claiming sizes it cannot represent; for huge computed domains a separate count method and explicit truth hook may be appropriate. Do not treat the size limit as a guarantee about all interpreters.

Truth testing prefers `__bool__` if defined. Otherwise it tests the length if available. If neither exists, the object is considered true. `__bool__` must return an actual boolean, not an arbitrary integer; it can deliberately express something other than emptiness. For a conventional collection, avoid inconsistency between truth testing and size. `len` is not a prerequisite for iteration. Some consumers such as `list()` may use length hints for allocation, but a hint does not govern how many values actually get yielded. Do not confuse `__length_hint__` with the length contract.

**Block 6 — length and truth contracts**

```python
class Counted:
    def __init__(self, size):
        self.size = size

    def __len__(self):
        return self.size

class AlwaysReady(Counted):
    def __bool__(self):
        return True

for obj in (Counted(0), Counted(2), AlwaysReady(0)):
    print(len(obj), bool(obj))
for invalid in (-1, 1.5):
    try:
        len(Counted(invalid))
    except (ValueError, TypeError) as error:
        print(type(error).__name__)
print(bool(object()))
```

Expected output:

```text
0 False
2 True
0 True
ValueError
TypeError
True
```

`AlwaysReady` intentionally violates ordinary collection emptiness expectations; it demonstrates precedence, not a recommended collection design. The constructor also permits invalid sizes solely to expose the runtime error. Prefer explicit validation before such state reaches an application object.

### 5.1 Length must agree with traversal

For a finite, stable sequence, define `n = len(c)`. If there are no mutations or exceptions during traversal, `len(list(c)) == n` should hold. However, `list(c)` may use a size hint, so during debugging also count manually with `sum(1 for _ in c)` to avoid relying on a particular length optimization. A correct length method is not enough to prove correct iteration: the sequence could skip or duplicate an element. Test exact values and order as well as count.

If finding the number of items requires reading a stream, a database scan, or draining an iterator, consider not implementing `__len__`. Expose an explicit `count_records()` method and document its cost, or pass known metadata separately. Hidden remote calls in `len()` can create expensive surprises when callers use truth testing or materialize a collection.

## 6. `__iter__`, iteration fallback and container state

M12 introduced the iterator protocol. We now apply it to collection design. A repeatable container usually stores data, not a traversal cursor. Each call to `iter(c)` should create a fresh independent traversal over the stored sequence. The iterator owns its cursor. An iterator's `__iter__` returns itself, and its `__next__` supplies a value or raises `StopIteration` when exhausted. The container need not implement `__next__` at all.

```text
                   tuple-backed container
                          |
                    stored tuple
                     /         \
            iterator A       iterator B
             cursor 0         cursor 0
                 |               |
             next -> 10      next -> 10
             cursor 1         cursor 1
```

**Block 7 — independent traversal**

```python
class Repeatable:
    def __init__(self, items):
        self._items = tuple(items)

    def __iter__(self):
        return iter(self._items)

c = Repeatable([10, 20, 30])
a = iter(c)
b = iter(c)
print(a is b, iter(a) is a)
print(next(a), next(a), next(b))
print(list(a), list(b), list(c))
try:
    next(a)
except StopIteration:
    print("exhausted")
try:
    next(c)
except TypeError:
    print("container is not an iterator")
```

Expected output:

```text
False True
10 20 10
[30] [20, 30] [10, 20, 30]
exhausted
container is not an iterator
```

Notice that the two traversals do not interfere. After exhausting one iterator, the underlying collection remains available. A nested loop `for x in c: for y in c:` can therefore visit every pair. Returning `self` from a repeatable container's `__iter__` and advancing a shared position would break that expectation, even if a single traversal seems correct.

### 6.1 Old-style sequence fallback

If an object lacks `__iter__` but provides `__getitem__`, Python can use sequential integer indexing starting at 0. The fallback advances the index and stops when indexing raises `IndexError`. A length hook is not required, and the reported length is not the stopping rule. Returning `None` instead of raising at the end makes `None` another yielded value; returning a constant forever can create an unbounded traversal. A mapping-like class should implement iteration explicitly so that it yields keys rather than triggering accidental integer lookups.

If `__iter__` exists but returns a list instead of an iterator, that is an error, not a request to try indexing. If you explicitly set `__iter__ = None`, iteration is disabled; Python does not fall back to `__getitem__`. This distinction is important in design reviews.

**Block 8 — fallback, invalid and disabled iteration**

```python
from collections.abc import Iterable
from itertools import islice

class Legacy:
    def __getitem__(self, i):
        return (10, 20, 30)[i]

    def __len__(self):
        return 1  # Intentional inconsistency for demonstration.

class Disabled(Legacy):
    __iter__ = None

class WrongIterator(Legacy):
    def __iter__(self):
        return [10, 20, 30]

class NeverEnds:
    def __getitem__(self, i):
        return None  # Deliberate defect. Never use this in a real sequence.

c = Legacy()
print(len(c), list(c), isinstance(c, Iterable))
for value in (Disabled(), WrongIterator()):
    try:
        iter(value)
    except TypeError:
        print(type(value).__name__, "TypeError")
# The limit is essential: never materialize NeverEnds without a bound.
print(list(islice(NeverEnds(), 4)))
```

Expected output:

```text
1 [10, 20, 30] False
Disabled TypeError
WrongIterator TypeError
[None, None, None, None]
```

The legacy object is iterable at runtime despite failing the `Iterable` ABC recognition check. The latter detects certain interface declarations; it does not recognize every legacy sequence. Try `iter(obj)` to establish whether the object can supply an iterator; even success does not establish finiteness, correct behavior, or repeatability. `islice` bounds the number of items requested, not the execution time of arbitrary iterator code. Do not execute unknown hooks to investigate malicious objects.

### 6.2 Trace the fallback without inventing interpreter internals

| Step | Legacy iterator request | Observation |
|---|---|---|
| 1 | `iter(c)` | No explicit `__iter__`; sequence fallback available. |
| 2 | index 0 | 10 |
| 3 | index 1 | 20 |
| 4 | index 2 | 30 |
| 5 | index 3 | `IndexError` from tuple; traversal terminates. |

The table describes observable behavior, not a bytecode trace or the exact C implementation. Implement normal sequence bounds with `IndexError`, not `StopIteration` in `__getitem__`. `StopIteration` belongs to the iterator's `__next__` contract. Other exceptions such as `KeyError`, a database exception, or a validation exception should not be assumed to signal ordinary end-of-sequence. Never wrap all errors in `IndexError`: that would silently truncate a traversal when a real defect occurs.

## 7. `__contains__`, membership fallback and equality

A membership test answers whether the supplied object belongs to the collection. For a conventional sequence that means matching a stored element, typically by identity or equality. For a mapping it means matching a key. `__contains__(self, value)` should return a boolean; the `in` operator interprets its result in a truth context. Do not return an index (zero would be false), a matching object (its truth value may be false), or `NotImplemented` to ask for fallback. In Python 3.13, truth testing `NotImplemented` is deprecated and evaluates true; Python 3.14 changes it to an error. It is a comparison/arithmetic dispatch sentinel, not a container membership sentinel.

For ordinary supported membership operations the priority is:

```text
x in c
  |
  +-- __contains__ supplied? --> call hook, interpret result as truth
  |
  +-- otherwise obtain iterator (explicit __iter__ or legacy sequence fallback)
       |
       +-- visit elements; identity/equality match --> True
       +-- normal exhaustion --> False
       +-- error --> propagate, not silently False
```

The diagram assumes operations are enabled; explicitly setting a special method to `None` disables the corresponding operation rather than requesting its fallback. A failing custom membership hook is not replaced by an iteration scan. `not in` negates the result, it does not invoke a different membership method.

**Block 9 — observe membership precedence**

```python
class Indexed:
    def __getitem__(self, i):
        print("index", i)
        return (10, 20)[i]

class Iterated(Indexed):
    def __iter__(self):
        print("iterator")
        return iter((10, 20))

class Direct(Iterated):
    def __contains__(self, item):
        print("contains")
        return item in (10, 20)

print(20 in Indexed())
print(99 in Iterated())
print(10 not in Direct())
```

Expected output:

```text
index 0
index 1
True
iterator
False
contains
False
```

Indexed membership visits positions until a match or the end. Iterated membership obtains an iterator rather than indexing. Direct membership avoids both public traversal hooks. It still scans its internal tuple; having a dedicated method does not imply a constant-time search. The prints show dispatch only, not execution speed.

### 7.1 Equality and identity matter

Suppose a batch contains a record object whose equality compares a record identifier rather than object identity. Two different instances may be equal. A test such as `record in batch` should follow the chosen equality contract (13.02). Delegating membership to a tuple uses ordinary tuple membership semantics, including identity matches. Testing `value == element` alone can differ for unusual objects such as NaN, for which equality with itself is false. Numeric cross-type equality can also make `True in [1]` true. Membership is not a runtime validation function.

**Block 10 — equal value versus identical object**

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Record:
    record_id: str

stored = Record("A")
query = Record("A")
print(stored is query, stored == query, query in (stored,))
nan = float("nan")
print(nan == nan, nan in (nan,), float("nan") in (nan,))
print(True in (1,), 1.0 in (1,))
```

Expected output:

```text
False True True
False True False
True True
```

Hash-based membership has a different mechanism: a dictionary or set typically narrows candidates by hashing and then checks matching keys. A member must satisfy the hash/equality requirements of that storage. If you add a set-based membership index to a sequence, ensure that equal objects have consistent hashes, that their hash-relevant state does not change, and that the sequence's contract for unhashable queries is preserved. A tuple scan can accept an unhashable query; a direct set lookup may raise `TypeError`. Do not blindly swap implementations for performance.

### 7.2 Membership can consume an iterator

If the right operand is an iterator with no independent membership implementation, the membership test consumes elements as it searches. A successful search consumes through the match; a failed search can consume all remaining elements. Searching a never-ending source for an absent value may never terminate. This is not a defect in iteration; it is a mismatch between your intended operation and the source's lifecycle.

**Block 11 — consumption versus repeatability**

```python
stream = iter([10, 20, 30, 40])
print(20 in stream)
print(list(stream))
stream = iter([10, 20])
print(99 in stream, list(stream))
batch = (10, 20, 30)
print(20 in batch, list(batch))
```

Expected output:

```text
True
[30, 40]
False []
True [10, 20, 30]
```

In a streaming ingestion pipeline, a preflight membership check might accidentally discard records before normal processing. Use a bounded materialized collection for repeated lookup, or design a one-pass filtering algorithm when streaming is required. M12 owns generator cleanup; if a source owns an open resource, manage it with its documented context manager or explicit close policy. A collection wrapper must not silently assume resource ownership.

## 8. Guided lab A — a validated, repeatable record-ID batch

### 8.1 Problem, requirements and decisions

**Difficulty:** intermediate. **Associated lesson:** 13.04. **Prerequisites:** §§2–7, M06, M10, M11 and M12.01. **Tools:** Python 3.13, `itertools`, `collections.abc`, `typing`, `unittest` (all standard library). Work in the temporary scratch directory described in §1; no dependencies, network or external data.

A local evaluation tool accepts an ordered batch of synthetic integer record IDs. Duplicates matter because repeated observations may be meaningful. The application requires repeatable traversal, positional access, slices and membership. Do not implement a full dataset framework. No model training, tensor storage, automatic device transfer, persistence, concurrent mutation, or equality/hash override is needed. We design a single cohesive wrapper with composition.

| Contract ID | Requirement |
|---|---|
| B01 | Accept a finite, trusted iterable of exact built-in integers from 0 through 1,000,000 inclusive; reject booleans, strings, floats and other types. |
| B02 | Accept at most 1,024 IDs; empty input allowed; consume at most 1,025 yielded items while attempting construction. Reject overflow with `ValueError`. |
| B03 | Capture the ordered sequence as a tuple; preserve duplicates; later mutation of the caller's list must not alter the batch structure. |
| B04 | `len` reports number of IDs; truth testing is true iff nonempty. |
| B05 | Integer-like indexing delegates to tuple; negative positions work; invalid index types raise `TypeError`, out-of-range positions raise `IndexError`. |
| B06 | Slices return a tuple; conventional clipping, direction, step and empty results apply; step zero raises `ValueError`. |
| B07 | Every iteration returns a fresh iterator, preserving all values and order. No `__next__` on the container. |
| B08 | Membership delegates to tuple equality/identity semantics; missing value returns false; numeric equivalents such as `True` for `1` may match. |
| B09 | No public mutation methods or item assignment; no claim of security-grade immutability. |
| B10 | Errors from the source iterator propagate. The batch does not close a caller-owned source. No publication of partial state on ordinary failed construction. |

Why accept 0 as an ID but not `False`? Their types are distinct for this domain, despite numeric equality. Why can `True in batch` still be true? Construction validation and query equality are separate contracts. This is intentionally aligned with ordinary tuple membership. If your domain requires strict query types, specify and test an explicit named query or a deliberately different container contract.

**Inputs and outputs:** `Batch([3, 1, 3, 0])` represents four positions in that order. `b[-1]` → `0`; `b[1:3]` → `(1, 3)`; `3 in b` → `True`; `list(b)` → `[3, 1, 3, 0]`. `Batch([True])` raises `TypeError`; `Batch([-1])` raises `ValueError`; `Batch(range(1025))` raises `ValueError`. The limit is a teaching constraint, not a universal production batch size.

### 8.2 Decomposition and state model

1. Decide storage ownership: materialize up to one item beyond the limit, validate, then publish `_items` once.
2. Delegate length and indexing to that tuple. No need to rewrite negative-index or slice arithmetic.
3. Delegate iteration and membership. Each iterator receives its own cursor.
4. Separate type annotations for single-index and slice results using `@overload` and `SupportsIndex`, building on M11. These are static descriptions, not extra runtime dispatch methods.
5. Test boundary behavior through the public interface; introduce a defect and check that an unchanged test detects it.

```text
caller list --(bounded materialization)--> candidate tuple --(validate)--> Batch._items
    |                                                                   |
 later append does not change Batch                                     +-- iter A
                                                                        +-- iter B
                                                                        +-- slice tuple
```

`Batch` has one state field by convention. Its elements are exact integers, so normal use does not expose nested mutable members. `_items` is not a security boundary: Python allows deliberate reassignment of the attribute. We promise no public mutation API, not a frozen instance. Do not add `__hash__` or value equality merely because storage is tuple-backed; they are separate design decisions.

### 8.3 Complete implementation and guided unit tests

**Block 12 — save as `batch_lab.py` and run `python batch_lab.py`.** It contains the implementation, an illustrative output, and a self-contained suite. A normal test run should report 12 tests and `OK`; exact timings and stream ordering may vary. Read the requirements before reading the implementation. Try writing your own four hooks from the contract, then compare.

```python
from collections.abc import Iterable, Iterator
from itertools import islice
from typing import SupportsIndex, overload
import unittest


class Batch:
    MAX_ITEMS = 1024
    MAX_ID = 1_000_000

    def __init__(self, items: Iterable[int]) -> None:
        candidate = tuple(islice(items, self.MAX_ITEMS + 1))
        if len(candidate) > self.MAX_ITEMS:
            raise ValueError("too many record IDs")
        for item in candidate:
            if type(item) is not int:
                raise TypeError("record ID must be an exact integer")
            if not 0 <= item <= self.MAX_ID:
                raise ValueError("record ID outside allowed range")
        self._items = candidate

    def __len__(self) -> int:
        return len(self._items)

    @overload
    def __getitem__(self, key: SupportsIndex) -> int: ...

    @overload
    def __getitem__(self, key: slice) -> tuple[int, ...]: ...

    def __getitem__(self, key: SupportsIndex | slice) -> int | tuple[int, ...]:
        if isinstance(key, slice):
            return self._items[key]
        return self._items[key]

    def __iter__(self) -> Iterator[int]:
        return iter(self._items)

    def __contains__(self, value: object) -> bool:
        return value in self._items


class BatchTests(unittest.TestCase):
    def test_order_duplicates_and_length(self):
        b = Batch([3, 1, 3, 0])
        self.assertEqual(len(b), 4)
        self.assertEqual(list(b), [3, 1, 3, 0])
        self.assertTrue(b)

    def test_empty(self):
        b = Batch([])
        self.assertEqual(len(b), 0)
        self.assertFalse(b)
        self.assertEqual(list(b), [])
        self.assertEqual(b[:], ())
        self.assertNotIn(0, b)
        with self.assertRaises(IndexError):
            b[0]

    def test_index_boundaries(self):
        b = Batch([3, 1, 3, 0])
        self.assertEqual(b[0], 3)
        self.assertEqual(b[-1], 0)
        self.assertEqual(b[-4], 3)
        for index in (-5, 4, 10**100):
            with self.subTest(index=index):
                with self.assertRaises(IndexError):
                    b[index]

    def test_index_protocol_and_type_errors(self):
        class Position:
            def __index__(self):
                return 2

        b = Batch([3, 1, 9])
        self.assertEqual(b[Position()], 9)
        self.assertEqual(b[True], 1)
        for index in (1.0, "1", None):
            with self.subTest(index=index):
                with self.assertRaises(TypeError):
                    b[index]

    def test_slices(self):
        b = Batch([3, 1, 3, 0])
        self.assertIsInstance(b[:], tuple)
        self.assertEqual(b[:], (3, 1, 3, 0))
        self.assertEqual(b[1:3], (1, 3))
        self.assertEqual(b[::-1], (0, 3, 1, 3))
        self.assertEqual(b[::2], (3, 3))
        self.assertEqual(b[-100:100], (3, 1, 3, 0))
        self.assertEqual(b[10:20], ())
        with self.assertRaises(ValueError):
            b[::0]
        with self.assertRaises(TypeError):
            b[1.5:]

    def test_independent_iterators(self):
        b = Batch([3, 1, 3, 0])
        left, right = iter(b), iter(b)
        self.assertIsNot(left, right)
        self.assertEqual(next(left), 3)
        self.assertEqual(next(left), 1)
        self.assertEqual(next(right), 3)
        self.assertEqual(list(left), [3, 0])
        self.assertEqual(list(right), [1, 3, 0])
        with self.assertRaises(StopIteration):
            next(left)
        self.assertEqual(list(b), [3, 1, 3, 0])

    def test_membership_contract(self):
        b = Batch([3, 1, 3, 0])
        self.assertIn(3, b)
        self.assertIn(0, b)
        self.assertIn(True, b)
        self.assertIn(1.0, b)
        self.assertNotIn(99, b)
        self.assertNotIn("3", b)
        self.assertNotIn([], b)
        self.assertEqual(list(b), [3, 1, 3, 0])

    def test_snapshot_and_no_public_item_assignment(self):
        source = [3, 1]
        b = Batch(source)
        source[0] = 99
        source.append(7)
        self.assertEqual(list(b), [3, 1])
        with self.assertRaises(TypeError):
            b[0] = 7

    def test_validation(self):
        self.assertEqual(list(Batch([0, 1_000_000])), [0, 1_000_000])
        for item in (True, 1.0, "1", None):
            with self.subTest(item=item):
                with self.assertRaises(TypeError):
                    Batch([item])
        for item in (-1, 1_000_001):
            with self.subTest(item=item):
                with self.assertRaises(ValueError):
                    Batch([item])

    def test_size_limit(self):
        self.assertEqual(len(Batch(range(1024))), 1024)
        seen = []

        def source():
            for i in range(2000):
                seen.append(i)
                yield i

        with self.assertRaises(ValueError):
            Batch(source())
        self.assertEqual(len(seen), 1025)

    def test_iterator_failure_propagates(self):
        def source():
            yield 1
            raise RuntimeError("synthetic source failure")

        with self.assertRaisesRegex(RuntimeError, "synthetic source failure"):
            Batch(source())

    def test_protocol_consistency(self):
        b = Batch([3, 1, 3, 0])
        expected = [3, 1, 3, 0]
        self.assertEqual(sum(1 for _ in b), 4)
        self.assertEqual([b[i] for i in range(len(b))], expected)
        self.assertEqual(list(reversed(b)), [0, 3, 1, 3])
        self.assertEqual([(x, y) for x in b for y in b],
                         [(x, y) for x in expected for y in expected])
        self.assertEqual(len(b), 4)


if __name__ == "__main__":
    b = Batch([3, 1, 3, 0])
    print(len(b), b[-1], b[1:3], 3 in b, list(b))
    unittest.main(verbosity=2)
```

The demonstration line should contain `4 0 (1, 3) True [3, 1, 3, 0]`. The unit tests deliberately exercise inputs that conflict with the annotated interface. They are negative runtime cases, not a strict static-checker fixture; keep them separate from positive checker tests. The constructor's annotated input can still contain booleans because `bool` is an `int` subtype in Python's typing model; our explicit `type(item) is int` check is a stricter domain rule. A passing type checker would not prove the value bounds or exact-type restriction.

### 8.4 Execution walkthrough and correctness reasoning

Trace the example `Batch([3, 1, 3, 0])` line by line. `islice` obtains an iterator, requests up to 1,025 items, and stops normally when the source ends. `tuple` captures the four integers. The count check passes. Each element passes the type and range checks. Only then does the initializer publish the tuple. This construction is eager, not lazy: we consume the source now, in return for repeatability later. If input raises midway, the construction fails; earlier consumption of the caller's iterator is not rolled back. A supplied iterator remains caller-owned, and islice cannot guarantee termination if an iterator blocks inside `next()`. The limit bounds yielded-item count, not total execution time, memory held by the source, or arbitrary user code.

For any valid batch with stored tuple `t`, the methods delegate to the same `t`:

- `len(b) = len(t)` and `bool(b) = (len(t) != 0)`;
- for every valid integer index `i`, `b[i] = t[i]`;
- for every valid slice `s`, `b[s] = t[s]`;
- iteration yields exactly the elements of `t` in order, including duplicates;
- for ordinary query values, `x in b` has the same result as `x in t`.

These relationships are stronger than just asserting that the methods exist. The tuple's tested behavior provides a simple reference model. `reversed(b)` works through Python's sequence fallback (`__len__` plus integer `__getitem__`), even without a custom `__reversed__`. This is a useful consequence, not a requirement to implement every sequence convenience method.

### 8.5 Guided independent variations and defect checks

Before changing any code, save the passing suite and record its output. In your scratch copy, change one thing at a time, predict the failed test, run the unchanged tests, restore the original implementation, and rerun the complete suite. Do not delete assertions or skip failing tests.

| Defect to introduce | Expected symptom | Evidence to retain |
|---|---|---|
| Return `len(self._items) - 1` | Wrong length and negative empty length | Actual failing test and repaired result |
| Deduplicate using insertion-order keys | Duplicate record lost | Failure in exact sequence expectation |
| Return a list instead of an iterator from `__iter__` | `TypeError` | Failing iteration test |
| Treat integer indices as modulo length | Out-of-range positions unexpectedly succeed | Boundary failure |
| Always return `False` in `__contains__` | Existing ID reported absent | Membership failure |
| Replace exact integer test with `isinstance(item, int)` | Boolean accepted | Validation failure |

Independent extension (no full solution): implement a named `contains_exact_id(value)` method that returns true only for exact integer query values already present. Preserve `in` behavior. Add tests for `True`, `1.0`, `1`, missing and out-of-range values. Explain why this named method avoids silently changing ordinary container semantics. Then independently explain why moving `len` computation into traversal would violate its predictable cost.

### 8.6 Static checking exercise

After M11, if your chosen checker is installed in the isolated environment, create a separate positive fixture that imports `Batch` from `batch_lab`. Assign `b[0]` to an `int` variable and `b[:]` to `tuple[int, ...]`. Create a separate negative fixture that assigns `b[:]` to `int`, calls `b['0']`, and passes a list of strings to `Batch`. Predict argument/assignment diagnostics. Run your configured checker (for example `python -m mypy --python-version 3.13 positive.py` and separately the negative fixture); record exact tool version, flags, expected diagnostics, observed diagnostics, and exit status. The example test module contains deliberate invalid calls and is not designed as an all-pass strict-checker suite. If needed, extract the unchanged Batch definition to its own scratch module and reference that from both fixtures. Do not silence diagnostics using blanket `Any`, casts or ignores. If no checker is available, record unverified rather than claiming success. Runtime validation and tests remain mandatory.

### 8.7 Cost, safety and acceptance

The lab limits the number of records and allowed numeric values. It assumes trusted local Python iterable code; executing `__iter__`, `__next__`, `__index__` or custom equality can run user-defined behavior. Do not feed arbitrary executable objects or deserialized untrusted pickles into the wrapper. For genuine untrusted data, parse bounded inert data at a separate boundary. No external resources are acquired here; caller-owned resources remain with the caller. Keep synthetic inputs and sanitized evidence; remove only the scratch files you created after retaining required evidence.

Acceptance: all 12 tests pass, every deliberate defect produces a failure before restoration, the exact-query extension has independent tests, and you can explain the four hooks and the limit without AI. Deliver the script, test output, defect results, version record, and a short decision note explaining the slice type and membership policy. Do not submit the displayed expected output as observed evidence.

## 9. Guided lab B — mapping versus sequence design

**Difficulty:** intermediate. **Purpose:** choose an interface based on user requirements rather than available dunder names. **Prerequisites:** §§2–8, dictionary lookup, type annotations, exception contracts. **Environment:** same scratch directory and Python baseline, no third-party dependencies. Use a small dictionary of synthetic model identifiers to integer revision numbers; no real model files or credentials.

An evaluation service has a directory of model names, not a positional batch. A model can be located by name, two names may point to the same revision, and enumeration should produce names. Keep source dictionary changes separate from the directory snapshot. For this guided demonstration the source is already a small validated dict. Production ingestion would validate keys, values and count before constructing the snapshot.

**Block 13 — mapping contract and test observations**

```python
from collections.abc import Iterator

class ModelDirectory:
    def __init__(self, source: dict[str, int]) -> None:
        self._records = dict(source)

    def __len__(self) -> int:
        return len(self._records)

    def __getitem__(self, name: str) -> int:
        if not isinstance(name, str):
            raise TypeError("name must be a string")
        return self._records[name]

    def __iter__(self) -> Iterator[str]:
        return iter(self._records)

    def __contains__(self, name: object) -> bool:
        return isinstance(name, str) and name in self._records

source = {"encoder": 1, "ranker": 1, "router": 2}
d = ModelDirectory(source)
source["encoder"] = 99
assert len(d) == 3 and d["encoder"] == 1
assert list(d) == ["encoder", "ranker", "router"]
assert "ranker" in d and 1 not in d
assert list(d) == list(d)
for key, expected in (("missing", KeyError), (0, TypeError)):
    try:
        d[key]
    except expected:
        pass
    else:
        raise AssertionError("expected lookup failure")
print(list(d), d["encoder"], "router" in d)
```

Expected output:

```text
['encoder', 'ranker', 'router'] 1 True
```

The directory stores a copied dict; its string keys are immutable and values are integers. Iterators traverse insertion order. Key lookup and membership use dictionary storage. A caller can still deliberately mutate `_records`; that is outside the supported public interface. No slice contract is promised. The example is not a complete `Mapping` implementation: it lacks the usual `keys`, `items`, `values`, and `get` methods. We intentionally defer ABC integration to 13.08. If plain dict suffices, choose it instead of a wrapper.

**Independent guided extension:** enforce at most 128 entries, exact nonempty string names of at most 32 characters, integer revisions 1–1,000 excluding bool, no coercion. Decide and document whether leading/trailing whitespace is invalid or meaningful (do not silently normalize). For this extension accept an exact built-in dictionary only, check size before copying, and assume no concurrent mutation. Write `unittest` tests for valid lookup, stored duplicate revision values, absent and invalid keys, empty directory, source mutation, 128/129 entries, repeated key iteration and membership. Preserve the original public lookup behavior. Include separate checker-positive and checker-negative fixtures if available. Hint 1: validate at the boundary. Hint 2: iteration and membership should use keys. Hint 3: do not swallow `KeyError` in `__getitem__` to make an optional lookup feature work.

Acceptance: your tests distinguish values from keys and prove the contract; a version with `return iter(self._records.values())` must fail; all tests pass after repair. Record code, commands, results and a short comparison to Lab A. Expected workload: 30–45 minutes. Keep data bounded and local, with no resource ownership changes.

## 10. Engineering trade-offs, costs and systematic debugging

### 10.1 Theoretical operation costs

Use `n` for number of stored members, `k` for the number selected by a slice, `p` for number visited during a membership scan, and `e` for cost of one equality comparison. These are standard data-structure models for the storage choices, not universal language guarantees. Assume bounded integer IDs or bounded keys, normal local execution and no concurrent mutation. Arbitrary-size integers, custom comparisons or hashes, collision patterns, remote I/O and memory allocation can change costs. No benchmark results are claimed.

| Operation | Tuple-backed batch | Dict-backed directory | Notes |
|---|---|---|---|
| Construct from n items | O(n) time, O(n) stored references; cap enforced | O(n) expected time and space for copy | For batch attempt bounded by cap+1 yielded items; input work itself may be unbounded. |
| Length | O(1) | O(1) | Stored size in common implementation. |
| Single lookup | O(1) for normal bounded index | Expected O(1) for bounded hash/equality cost; worst-case O(n) under collisions | Different lookup semantics. |
| Iterate all | O(n) total; O(1) additional cursor state | O(n) total for this fresh, stable dictionary | Output materialization is separate. |
| Slice k values | O(k) time and additional references, general case | Unsupported | Some tuple slices may reuse the original object. |
| Membership | O(p × e) scan, p ≤ n | Expected O(1) for bounded keys, collision worst case O(n) | Scan stops at first match. |
| Materialize with list | O(n) time and additional references | O(n) time and additional key references | No recursive element copy. |

`__getitem__` fallback is particularly important for linked data structures. If locating position `i` requires walking `i` links, then iterating by repeated indexing costs `0 + 1 + ... + (n-1) = n(n-1)/2` link steps, hence O(n²). A direct iterator moving along links can visit n nodes in O(n). Do not claim O(1) lookup just because the interface uses brackets. Later DSA modules own implementation of linked structures, trees, and hash tables. Later performance modules own controlled profiling.

**Block 14 — count modeled link visits, not elapsed time**

```python
class SlowPositions:
    def __init__(self, size):
        self.size = size
        self.steps = 0

    def __getitem__(self, i):
        if i < 0 or i >= self.size:
            raise IndexError
        # Simulated link traversal count, not a real linked-list implementation.
        self.steps += i
        return i

class DirectTraversal(SlowPositions):
    def __iter__(self):
        for i in range(self.size):
            self.steps += 1
            yield i

for n in (4, 8, 16):
    slow = SlowPositions(n)
    direct = DirectTraversal(n)
    assert list(slow) == list(direct) == list(range(n))
    print(n, slow.steps, direct.steps)
```

Expected output:

```text
4 6 4
8 28 8
16 120 16
```

The counter is intentionally a model: it counts the number of conceptual link advances for indexed access versus one modeled unit per emitted item for direct traversal. It is not an implementation of linked storage or a timing measurement. Doubling n makes the indexed sum roughly four times larger, whereas direct traversal doubles its count. Real costs depend on implementation and allocation. Before adding a secondary hash index, quantify the number of repeated membership queries. Building a set costs extra memory and work up front; it may be worthwhile for many queries if semantics and ownership can be preserved. For a one-time scan of a small batch, delegation is often simpler.

### 10.2 Design decision matrix

| Requirement | Candidate | Important trade-off |
|---|---|---|
| No additional domain rules | Built-in list/tuple/dict | Less code to maintain and test. |
| Validate and capture a repeatable finite batch | Composition around tuple | Eager allocation; stable structural snapshot; no mutation API. |
| Large one-pass input | Iterator or generator pipeline | Lower materialization pressure; no automatic random access or repeatable membership. |
| Lookup by identifier | Mapping wrapper or dict | Key contract; no positional access. |
| Many equality queries on stable hashable elements | Sequence plus membership index | O(n) extra references, equality/hash consistency and duplicate semantics. |
| Very large computed positions | Range-like object | Can compute a value without storing each member; length limits still matter. |
| Live backing store | Explicitly documented view | Mutation, lifetime, synchronization and invalidation complexity. |

In backend or data services, avoid arbitrary remote calls in `__len__`, `__getitem__`, or `__contains__`. A named method like `fetch_page()` communicates cost, failure and authorization requirements better than surprising subscription syntax. Do not imply an in-memory collection provides transactional or distributed consistency. If the consumer expects an entire ABC contract, implement it deliberately later rather than relying on structural appearances.

### 10.3 Debugging playbook

Start by writing a failing test based on the public contract. Inspect the traceback, identify which operation failed, construct the smallest reproducible input, trace the hook, inspect the stored state only as a diagnostic, repair the cause, and rerun the entire suite. Distinguish an invalid query from broken internal state. Test an empty collection, a one-element collection, repeated elements and a multi-element collection.

| Symptom | Likely cause | Investigation and correction |
|---|---|---|
| `TypeError: object of type ... has no len()` | No usable length hook on class | Decide if sized semantics are appropriate; add a special method to the class only if meaningful. |
| Empty object is true | No size/bool hook or explicit bool override | Compare `len`, `bool`, intended emptiness. |
| `IndexError` on a valid negative position | Wrong normalization | Trace `i += n` once and bounds; prefer tuple delegation. |
| Bad negative index returns last element | Modulo or double normalization | Test -n-1; reject out-of-range positions. |
| Slice returns wrong shape | Inclusive stop or double-normalized slice | Check slice fields and reference tuple results. |
| `TypeError: iter() returned non-iterator` | `__iter__` returned a container | Return `iter(storage)` or yield values; do not return the list. |
| Nested loops produce too few pairs | Shared traversal cursor | Interleave two iterators in a test. |
| Iteration never ends | Missing `IndexError` in fallback | Use bounded `islice` for a known safe synthetic object; fix end contract. |
| `in` reports present index 0 as false | Returning the index instead of boolean | Return the result of actual membership. |
| `in` raises unexpected exception | Equality or hash hook failed | Reproduce with minimal values, preserve error unless contract says otherwise. |
| Mapping membership matches values | Confusion between key and value membership | Return key membership; expose value search separately. |
| `len` differs from traversal count | Incorrect or stale cached count | Delegate to authoritative backing state; test complete traversal. |
| One batch changes after source update | Retained reference instead of snapshot | Decide ownership; copy structure intentionally; test aliases. |

### 10.4 Review and refactor a weak collection

Consider a collection whose initializer retains a caller's list, `__len__` returns its capacity, `__getitem__` returns `None` when out of range, `__iter__` returns a single cached iterator, and `__contains__` searches a separate set. This design has five independent issues: ambiguous ownership, incorrect size, nonterminating fallback risk, shared cursor, and potential inconsistency between storage and index. Before refactoring, decide the actual domain contract. Do not preserve accidental broken behavior just because a legacy test expects it. Establish characterization tests for existing behavior and separately agree to contract corrections; then write acceptance tests for the intended behavior. A tuple-backed snapshot can remove most complexity if live updates are not required.

When reviewing AI-generated code, inspect the public semantics first. Require explicit failure tests for out-of-bounds access and bad slice steps. Verify actual code rather than trusting an agent's claim that it implemented a "Pythonic sequence". Check that it has not changed test expectations, introduced broad exception catches, silently converted inputs, replaced ordered data with a set, or added an unrequested dependency. Independently reproduce a failing case with a few lines. Never run generated commands or unknown packages without reviewing them.

### 10.5 Applications across engineering disciplines

- **Software/backend engineering:** a finite collection of validated request records, or a key-addressed registry of supported handlers. Choose the simplest standard collection whenever it already meets the contract.
- **Data engineering:** immutable-by-interface batches of record references support repeatable validation and deterministic local tests; streaming data should retain explicit consumption semantics.
- **DevOps/SRE:** bounded event snapshots can expose `len`, iteration and slicing for diagnostics. Do not confuse the snapshot count with the total number of events in a remote logging system.
- **ML engineering:** a local batch of dataset IDs can support indexing and selection. Tensor shapes, advanced indexing, batching, devices and data loaders are separate library/domain contracts.
- **MLOps:** a registry of model IDs or evaluation report snapshots may use key lookup. Persistence, model version policy and access control belong to application boundaries.
- **Generative AI and agents:** a finite list of tool-result records can be iterated repeatedly, while a stream of partial tokens is one-pass. Do not consume a token stream for membership before forwarding it. Avoid hidden API calls on `in` or `len`.
- **AI infrastructure:** bounded request IDs or cached result identifiers can support local inspection. Hash indexing adds memory overhead; do not introduce it until access patterns justify it. Concurrency and distributed ownership remain later topics.

## 11. Independent programming exercises (no complete solutions)

Do these after the guided labs. All exercises use Python 3.13 and the standard library in the scratch environment. Use synthetic inputs, no external resources, no untrusted Python objects. Every exercise requires a small public contract, typed positive implementation, explicit validation at the required boundary, tests for normal and failure cases, a trace, an operation-cost explanation and a decision note. Use separate checker-negative examples where applicable. Stop after a bounded local input size; if experimenting with faulty iteration, cap it with `islice`. Retain only your own scratch artifacts and evidence. Suggested hints are graduated; try the task before reading them. No completed solution is supplied.

### E1 — Read-only temperature sample sequence (beginner/intermediate)

Design a wrapper accepting at most 64 exact integers in the range -100..100; preserve order and duplicates. Input is a trusted local iterable; stop requesting after at most 65 values. Reject wrong types with `TypeError`, bounds and excess items with `ValueError`. Implement the four hooks; slices return tuples. Do not silently convert strings. Normal tuple membership applies. Empty input allowed.

Examples: `Samples([-2, 0, -2])` has size 3, `[-1]` returns -2, `[::-1]` returns `(-2, 0, -2)`, `0 in samples` is true. Index -4 raises `IndexError`; step 0 raises `ValueError`; `Samples([False])` raises `TypeError`.

Acceptance: tests cover empty, limits 64/65, out-of-range temperature, wrong type, negative boundaries, repeated and interleaved iterators, source list mutation and membership. Predict the result of a nested loop over two samples. Hint 1: reuse the existing backing protocol. Hint 2: validate before publishing the storage. Hint 3: use one immutable tuple, not a second length field. Deliver implementation and tests; explain why no custom `__bool__` is needed.

### E2 — Computed arithmetic index window (intermediate)

Implement a finite sequence of integers described by `start`, `step` and `count`, rather than storing each element. Inputs exact integers, with start and step in -100..100, nonzero step, count 0..256; wrong types raise `TypeError`, invalid ranges `ValueError`. Value at position i is `start + i*step`. Integer-like indices accepted; normalize negatives once and reject out-of-range positions. Slices return tuples. Implement fresh iteration; membership may scan initially. A zero-length window is valid.

Examples: `Window(4, 3, 4)` emits `[4, 7, 10, 13]`; `[-2]` returns 10; `[1:4:2]` returns `(7, 13)`; reverse slice returns `(13, 10, 7, 4)`. `Window(4, -3, 3)` emits `[4, 1, -2]`. `Window(1, 0, 3)` is invalid.

Acceptance: compare results with independently calculated reference lists for positive/negative steps, empty and maximum counts, negative indices and slices, `__index__` support and incorrect key types. Test `len` without traversing and repeated iteration. Analyze O(1) stored parameters, O(k) slice output, O(n) membership scan and O(n) full traversal under bounded integer assumptions. Hint 1: normalize index manually using integer index protocol. Hint 2: use slice normalization to generate positions, not to re-slice an already normalized negative stop. Hint 3: keep a pure position calculation separate from bounds checks. Explain whether a built-in `range` would already solve the problem in production.

### E3 — Mapping of synthetic job names to retry budgets (intermediate)

Build a read-only mapping-like wrapper from a trusted exact dict of at most 128 entries. Keys are exact nonempty strings of length ≤32; values exact integers 0..5. Copy the structure. Reject incorrect types and invalid values distinctly. Key iteration and key membership must agree. Direct lookup with unsupported key type raises `TypeError`, unknown valid key raises `KeyError`; membership for unsupported key types returns false. Provide `has_budget(value)` for searching values separately, with a documented exact-type query policy. Do not add positional indexing or slices.

Examples: `Jobs({'load': 0, 'score': 2, 'report': 2})` returns 0 for key `'load'`; `0 in jobs` is false; `'load' in jobs` true; list iteration yields the three keys in input insertion order. Invalid source `{'load': True}` is rejected. Test duplicate value retention and empty input.

Acceptance: independently test all stated cases, key count, unknown names, exact type validation, source mutation, repeatability and capacity. Deliberately iterate values and verify that the tests fail; repair. Hint 1: distinguish keys and values before coding. Hint 2: use backing dict's error semantics. Hint 3: do not add an ABC just to make an `isinstance` test pass. State expected dictionary lookup cost assumptions and cost of value search.

### E4 — Diagnose a broken fallback sequence (advanced reasoning)

A teammate's sequence-like class only implements `__getitem__`. It returns `None` for invalid positions, accepts string keys by converting them with `int`, and uses modulo to normalize negative indices. Another teammate adds `__iter__` that returns the backing list. Write a minimal bounded reproduction of each failure. Use at most 8 items from any deliberately broken fallback traversal. Do not materialize an unbounded broken sequence or test an infinite source without a limit.

Acceptance: report the precise contract violations, expected exception types, a trace for index -4 on a three-element sequence, a failing test for each issue, repaired behavior, and a review explanation. Repair through one backing storage source, and prove repeated iteration and slice behavior. Hint 1: fallback ends on the intended exception, not on a sentinel value. Hint 2: a list is iterable but not an iterator. Hint 3: ordinary indexing is not numeric coercion. Do not modify the tests to match the broken behavior.

## 12. Integrated mini-application — local evaluation result collection

**Difficulty:** advanced within this lesson, approximately 60–90 minutes. This is a temporary practice activity, not the full module project. The module project `Projects/01-custom-collection-and-equality-contract.md` follows all M13 lessons and adds deliberate equality/hash and collection design requirements. Do not create new permanent curriculum directories. Use an in-memory standard-library implementation and local synthetic data only.

### 12.1 Business problem and architecture

A local ML evaluation tool receives a bounded ordered sequence of evaluation records. Each record has a synthetic identifier and integer score in basis points (0–10,000). Two evaluation records may have equal IDs and scores; preserve duplicates and input order because repeated trials can be meaningful. The report consumer needs positional selection, repeatable traversal, membership and identifier lookup. Positional indexing and identifier lookup have different contracts; avoid one overloaded subscript that ambiguously accepts both. Keep record construction validation, collection behavior and pure report generation separate.

Suggested object relationships:

```text
trusted synthetic inputs --> validate Record values --> EvaluationResults
                                                        | tuple of Record
                                                        +-- integer/slice lookup
                                                        +-- independent iterators
                                                        +-- equality membership
                                                         
report function --> traverse results --> summary counts and score total
                  \--> explicit find_by_id(identifier) --> all matching records
```

Choose a record value model (e.g. validated frozen dataclass from M10 and 13.02) with exact nonempty string IDs of length ≤32, integer basis points excluding bool, and both fields included in equality. Define stable validation errors without exposing sensitive payloads. `EvaluationResults` accepts at most 128 record objects from trusted local code, requests at most 129 yielded items, captures the tuple, and rejects other types. Do not take ownership of caller resources. `find_by_id` returns a tuple of matching records, not a single value with silent duplicate loss. This is not a model inference service or external API.

### 12.2 Acceptance table

| ID | Input or condition | Independently expected behavior |
|---|---|---|
| ER01 | Records A/8000, B/9000, A/8000 | length 3, order and duplicates preserved |
| ER02 | Integer index -1, slice [1:] | last A/8000; tuple containing B/9000, A/8000 |
| ER03 | Index 3, index -4, index 'A' | `IndexError`, `IndexError`, `TypeError` respectively |
| ER04 | Step 0 | `ValueError` |
| ER05 | Separate equal Record A/8000; A/7999 | membership true for former, false for latter |
| ER06 | Two interleaved iterators | each starts with A/8000 and advances independently |
| ER07 | find_by_id('A'), find_by_id('Z') | two records in original order; empty tuple |
| ER08 | Summary of sample | count 3; total 25,000 basis points; if reporting average, specify rounding or exact fraction |
| ER09 | Empty collection | length 0, false, empty traversal, explicit average policy (choose and test) |
| ER10 | Invalid record ID, score bool/out of bounds, invalid member type, excess size | documented `TypeError` or `ValueError`; no silently accepted bad data |
| ER11 | Caller list changed after construction | captured structure unchanged |
| ER12 | Source failure during construction | original failure propagates; no returned partial batch |

### 12.3 Implementation and verification plan

First write the public contracts and independent test expectations; then design the record model and collection. Validate before publishing state. Implement retrieval and traversal independently of summary computation. Use exact expected values in tests rather than computing expected results through the implementation under test. Add a deliberate membership defect and a duplicate-loss defect, verify both are detected, then restore and run the full suite. Explain O(n) scanning of `find_by_id` and when a secondary identifier index might be worthwhile; do not implement it unless justified as an optional extension. Keep count and total operations separate from real inference metrics; a mean of these scores is only an arithmetic teaching example, not an evaluation methodology.

Deliver code, tests, example output, design note about snapshot ownership and slice type, a table of acceptance outcomes, environment/version information and a short review. Include an explicit security boundary note: trusted local code and bounded synthetic data, no actual customer IDs, credentials or unsafe serialization. No extra packages, GPU or network. Static checker evidence is required where applicable; if the tool is unavailable, explicitly record the unresolved verification limitation. The solution is intentionally not provided. This activity prepares the full custom collection project without duplicating it.

## 13. Knowledge assessment — answer without code first

1. What is the difference between a collection, iterable and iterator?
2. Why is a mapping with insertion order still not a positional sequence?
3. Which special methods are involved in `len(c)`, `c[2]`, `iter(c)` and `x in c`?
4. Why can assigning `obj.__len__` fail to change `len(obj)`?
5. For a length-four sequence, which negative indices are valid? Why is modulo normalization incorrect?
6. Why use `operator.index` instead of `int` for integer-like positions?
7. Trace `c[4:0:-2]` for `[0, 1, 2, 3, 4]`.
8. What does an ordinary sequence do when slice endpoints exceed bounds? What about step zero?
9. When should direct lookup raise `KeyError`, `IndexError`, or `TypeError`?
10. What is the difference between omitted `__iter__` and `__iter__ = None`?
11. Why does returning a list from `__iter__` fail even if the list is iterable?
12. How does the old indexing fallback determine when traversal ends? Is `__len__` required?
13. What is the membership fallback order, and what happens when a supplied hook raises?
14. Why is `NotImplemented` not a correct membership fallback signal?
15. Can a failed membership test consume a whole iterator? Demonstrate after predicting.
16. Why can `True in batch` be true even if a constructor rejects booleans?
17. How does truth testing relate to `__bool__` and `__len__`?
18. Why does snapshotting a tuple of lists not produce deeply immutable data?
19. When can indexed fallback iteration become O(n²)? Derive the sum of link visits.
20. Why might a secondary hash index break the original membership contract for unhashable queries?
21. What risks arise from invoking remote I/O through `len()` or `in`?
22. What can a passing type checker not prove about a custom collection?

After answering, verify with a small experiment or derive a trace. For each wrong answer identify the underlying lesson section and correct the explanation. Do not use AI to produce your initial answers. Ask for review only after you have attempted the assessment.

## 14. Mastery gate, reproducibility and completion evidence

The following are proposed lesson-level gates, not a substitute for the module completion gate or approved shared governance. Do not mark yourself complete merely because the lesson file exists or the supplied tests pass.

| Gate | Required evidence |
|---|---|
| G1 — Mechanism | Independently explain all four hooks, type-level dispatch, fallback and truth precedence, including two exception examples. |
| G2 — Implementation | Write a repeatable sequence wrapper from a blank file, with correct bounds, slicing, membership and ownership policy. |
| G3 — Mapping contract | Implement E3 or lab B extension, defend key iteration/membership and direct lookup errors. |
| G4 — Correctness | Pass guided and independent tests, including empty, bounds, slices, duplicates, aliases, interleaved iterators and invalid inputs. |
| G5 — Debugging | Detect at least the six guided defects, demonstrate bounded fallback investigation and restore the complete passing test suite. |
| G6 — Engineering reasoning | Explain storage vs iterator cursor, shallow snapshot, operation costs, resource limits, security and why no unnecessary abstraction is needed. |
| G7 — Independent defense | Complete the mini-application and explain each public operation, every validation decision and the test oracle without AI; record checker outcome or limitation. |

Before completion, verify that you can implement a different wrapper with different constraints, not merely reproduce `Batch`. A failed critical gate (incorrect end-of-sequence behavior, invalid-input handling, shared iterator state, hidden unbounded consumption, missing tests or unsupported claims) is a blocker. Revisit the smallest failed topic, add a regression test, fix the implementation, and rerun the relevant and full suites. Do not average critical failures into a score. No independent learner work has been performed merely by reading this document.

Record evidence in your existing completion evidence workflow. If the approved shared template is available, use it. Otherwise capture the following information without treating this suggested format as an approved replacement:

```text
Lesson ID: 13.04
Date/time and environment: <actual>
Python version/implementation: <actual>
Dependencies: standard library; optional checker <name/version or unavailable>
Scratch paths and commands executed: <actual>
Implementation contract and assumptions: <your decisions>
Expected output/test IDs: <independent expected results>
Observed output and exit status: <actual results>
Failure reproduction, repair and regression evidence: <actual>
Positive/negative checker results or unverified status: <actual>
Complexity reasoning and limitations: <theoretical or measured, clearly labeled>
AI assistance received and independent verification performed: <actual>
Unresolved blockers and remediation plan: <actual>
Mastery gates: <pass/fail with evidence>
```

Do not copy expected values into the observed field unless you actually observed them. Retain an unchanged test baseline before experimenting. Keep logs free of tokens, private records and personal identifiers. Keep optional tool installations and versions separate from the standard-library run. Python 3.13 is the curriculum baseline, not a claim about the latest version or security patch. Use a supported patch release. Other implementations may differ in timing, size limits and object allocation; the documented container protocol semantics are the intended portable behavior. No performance or cross-platform test claims should be made without evidence.

## 15. Summary and next lesson

A Python collection is an interface plus a behavioral contract. A sequence provides positional retrieval; a mapping provides key retrieval. `__getitem__` controls retrieval and error semantics, `__len__` count and default truth value, `__iter__` traversal, and `__contains__` membership. Fallback mechanisms make small implementations possible, but incorrect exceptions or shared cursors can make them unsafe or surprising. Prefer composition around established collections unless a new abstraction solves a real problem. Distinguish the cost of an operation from its syntax. Test the interactions, not just each method in isolation.

Next scheduled file: [`05-operator-overloading-and-numeric-protocols.md`](05-operator-overloading-and-numeric-protocols.md). It builds on type-level dispatch, equality contracts, and thoughtful operator semantics. Later, 13.07 develops callable objects and 13.08 develops ABCs and collection interfaces. The full module project integrates this lesson with later material. Proceed only after the applicable learning and review gates are satisfied.
