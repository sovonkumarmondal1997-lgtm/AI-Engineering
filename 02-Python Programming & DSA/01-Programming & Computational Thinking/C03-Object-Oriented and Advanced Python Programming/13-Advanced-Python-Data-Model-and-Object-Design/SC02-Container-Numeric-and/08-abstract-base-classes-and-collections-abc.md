# Abstract base classes and `collections.abc`

**Lesson:** 13.08 · Category position 56/69 · Module position 07/20  
**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**Subcategory:** `SC02-Container-Numeric-and-Callable-Protocols/`  
**File:** `08-abstract-base-classes-and-collections-abc.md`  
**Baseline:** Python 3.13, standard library, synchronous execution  
**Suggested study time:** 4–6 hours plus independent implementation and remediation.

## 1. Purpose, prerequisites and learning outcomes

Suppose a data-processing application accepts records from several sources. One implementation reads synthetic records from memory, another interprets text, and another might eventually use a database. The application should be able to consume them through a consistent interface without knowing each implementation's internal details. However, a class that forgets an essential operation should not accidentally be treated as a finished implementation.

An **abstract base class (ABC)** provides a named family of implementations and can require derived classes to complete selected operations before ordinary instantiation. It can also provide reusable behavior. Python's standard library uses ABCs to describe widely used object interfaces, such as sequences, mappings and iterators. Learning these mechanisms helps you design library components that cooperate with existing Python operations rather than inventing a new vocabulary for every class.

The critical distinction is between declaring a contract, being recognized as a member of an interface, and actually satisfying that contract. They are related, but not interchangeable.

After this lesson, you should be able to:

- Explain the purpose of `abc`, `ABC`, `ABCMeta` and `abstractmethod` and trace why an incomplete concrete implementation cannot normally be instantiated.
- Design an abstract interface with required operations and reusable concrete behavior; correctly reason about inheritance, virtual registration and subclass hooks.
- Distinguish nominal inheritance, runtime ABC membership, structural static typing and duck typing; choose an appropriate mechanism for a real requirement.
- Explain and implement iterable, iterator, sequence, mapping and mutable collection contracts, using inherited operations where their semantics fit.
- Check indexing, missing-key errors, repeatability, membership, mutation and state isolation through independent behavioral tests.
- Measure operation counts for an inefficient inherited sequence traversal, justify an override, and distinguish theoretical complexity from measured timing.
- Review a class that claims an interface but implements it incorrectly, and defend a simpler alternative without AI assistance.

### 1.1 Admission diagnostic

| Prerequisite | Diagnostic before proceeding | Remediation |
|---|---|---|
| M02 data types, references, equality | Explain list vs tuple, identity vs value equality, and two aliases to a mutable dictionary. | Review mutable objects, hashing and dictionaries. |
| M04 functions and signatures | Write a function taking a string and returning an integer. Explain positional and keyword arguments. | Review argument binding and return values. |
| M06 exceptions | Explain `TypeError`, `ValueError`, `IndexError`, `KeyError`, `StopIteration`. | Review error taxonomy and boundary validation. |
| M10 inheritance and composition | Override a method in a child and call a base implementation using `super()`. Explain when composition is clearer. | M10.05–07. |
| M11.06–07 and 11.09 | Write a small `Protocol` and explain what runtime annotations do not verify. | Review interface contracts and runtime validation. |
| M12 iteration | Explain why a list can be traversed twice and an exhausted iterator cannot restart by itself. | M12.01–03. |
| M13.04 and 13.07 | Implement `__getitem__`, `__len__`, and explain `__iter__` and `__call__`. | Review container and callable protocols. |
| M09 basic testing | Write a test with a fixed expected result and one with an expected exception. | Review unit testing and tracebacks. |

An earlier file being present does not prove mastery. Resolve gaps before attempting the dependent exercise. A short preview of abstract properties and simple inheritance lookup is included; full property/descriptor behavior, C3 linearization, cooperative multiple inheritance and metaclass internals belong to their designated later lessons. No advanced ML, web framework, database, or distributed system is needed here.

### 1.2 Study method and local setup

Use a supported Python 3.13 patch release in a disposable workspace outside the curriculum tree. Check `python --version` (or use the equivalent interpreter command for your environment); create a virtual environment with `python -m venv .venv` if needed and activate it according to M08. Examples require only standard-library modules; no account, credentials, GPU, network or package download is needed. Save each numbered Python block in its own temporary `.py` file, run `python filename.py` with the actual filename, and compare with the stated expected results. Run without `-O`. Delete temporary scripts after saving your evidence, not the curriculum files.

For each demonstration, predict first, trace the call, run, explain the difference from your prediction, and create a small variation. `assert` in demonstrations expresses an expected result, not validation of external input. The guided test blocks use `unittest` and are standalone. Later checker exercises require an already installed, compatible checker; keep intentional negative examples separate from the passing suite. If unavailable, record that limitation rather than reporting a pass.

## 2. Abstraction, contracts and ABCs from first principles

A class is a type that groups data and behavior. A base class is a class that another class inherits from. A concrete implementation can be instantiated and used for the behavior promised by its public interface. An abstract operation describes a responsibility that a subclass must complete before it is ordinarily instantiable. An ABC can include both abstract operations and fully implemented methods. The term abstract does not mean that no code can appear inside its methods.

An interface is a set of operations with a meaning. A method named `parse` with a return annotation of `int` describes part of an interface, but a complete contract also tells you what text is accepted, what integer is returned, what exceptions are expected, whether there are side effects, and what must remain unchanged on failure.

For example, two parsers can both return integers but disagree about whether `"0"` is valid. If the application expects zero to be valid, only one of them may satisfy the application contract. A checker examining types alone cannot establish that condition. An ABC does not solve that problem either; tests and explicit semantics are necessary.

```text
                       Parser interface
                      parse(text) -> int
                              |
                     concrete behavior
                 /                            \
          DecimalParser                    OtherParser
                 |                            |
                 +----- same caller contract -+

Caller depends on the contract, not the internal parsing algorithm.
```

### 2.1 Three independent questions

| Question | Mechanism | What still needs checking? |
|---|---|---|
| Is this type part of an explicit implementation hierarchy? | Ordinary inheritance / MRO | Correct signatures, results and effects |
| Does Python recognize it as belonging to a runtime interface? | `isinstance`, `issubclass`, ABC registration or hooks | Actual methods and behavior |
| Can the caller use it according to a static type contract? | Type checker, nominal type or structural `Protocol` | Runtime values, exceptions, invariants, performance |

Duck typing simply attempts the operation on a suitable object; it does not inherently require inheritance or a separate membership check. A class can be useful even if none of the named ABCs recognize it. Conversely, registration can make a nonsensical implementation pass a runtime check. Treat membership as information, not proof.

### 2.2 The `abc` module

`abc` is built into the standard library. `ABC` is a helper base class; its metaclass is `ABCMeta`. A metaclass is the type of a class object, not the type of the ordinary instances constructed by that class. At this stage you only need to know that ABCMeta supplies abstract-class and subclass-checking machinery. You do not need to write your own metaclass.

`@abstractmethod` marks a method as abstract. With an appropriate ABC metaclass, Python records the unresolved abstract members when constructing a class. A derived class can remain abstract, and abstractness prevents normal construction of instances. A class inheriting `ABC` with no unresolved abstract members can be concrete.

**Block 1 — Required and supplied behavior**

```python
from abc import ABC, ABCMeta, abstractmethod

class Parser(ABC):
    @abstractmethod
    def parse(self, text: str) -> int:
        raise NotImplementedError

    def parse_twice(self, text: str) -> tuple[int, int]:
        return self.parse(text), self.parse(text)

class Unfinished(Parser):
    pass

class DecimalParser(Parser):
    def parse(self, text: str) -> int:
        return int(text)

print(type(Parser) is ABCMeta)
print(sorted(Unfinished.__abstractmethods__))
try:
    Unfinished()
except TypeError:
    print("unfinished rejected")
p = DecimalParser()
print(p.parse_twice("12"))
print(isinstance(p, Parser), issubclass(DecimalParser, Parser))
```

Expected output:

```text
True
['parse']
unfinished rejected
(12, 12)
True True
```

Execution trace: Python constructs the class objects when their definitions execute. `Parser` and `Unfinished` retain an abstract member. Calling `Unfinished()` raises `TypeError`. `DecimalParser` supplies an ordinary method under the required name; the unresolved set is empty. The inherited `parse_twice` binds to `p` and calls `p.parse` twice. The caller does not need to duplicate the method. This minimal illustration is not an externally safe parser: `int` accepts several text formats and there is no domain-specific length limit. Lab A adds explicit validation.

### 2.3 Abstract methods can have implementations

A required operation can include a default step which a subclass deliberately delegates to. The requirement is that a concrete subclass must resolve the abstract marker, not that the base body must be empty. `NotImplementedError` is an exception useful in an unavailable method body; it is not what makes the class abstract. `NotImplemented` is a different object used by certain dispatch protocols, including the subclass hook discussed later. Do not substitute one for the other.

**Block 2 — Reusable abstract implementation and abstract classmethod**

```python
from abc import ABC, abstractmethod

class Labeler(ABC):
    @abstractmethod
    def label(self, text: str) -> str:
        return text.strip()

    @classmethod
    @abstractmethod
    def name(cls) -> str:
        raise NotImplementedError

class UpperLabeler(Labeler):
    def label(self, text: str) -> str:
        return super().label(text).upper()

    @classmethod
    def name(cls) -> str:
        return "upper"

print(UpperLabeler.name(), UpperLabeler().label(" a "))
print(sorted(UpperLabeler.__abstractmethods__))
```

Expected output:

```text
upper A
[]
```

Here `super().label` reaches the base implementation in this simple hierarchy; the subclass extends it. With `@classmethod`, `@staticmethod`, or `@property`, place `@abstractmethod` nearest the function definition, inside the outer decorator. For example, the pattern for an abstract read-only property is `@property` followed by `@abstractmethod` and a getter. Learn full property behavior in 13.06. If you combine a concrete getter with an abstract setter, every required accessor must ultimately be resolved. Avoid introducing an abstract property merely to make an attribute look sophisticated.

### 2.4 Instantiation is not signature checking

**Block 3 — A misleading concrete implementation**

```python
from abc import ABC, abstractmethod

class Scorer(ABC):
    @abstractmethod
    def score(self, value: int) -> int:
        raise NotImplementedError

class WrongSignature(Scorer):
    def score(self) -> int:
        return 0

class WrongMeaning(Scorer):
    def score(self, value: int) -> int:
        return -1

bad = WrongSignature()
print(isinstance(bad, Scorer))
try:
    bad.score(10)
except TypeError:
    print("signature failed")
print(WrongMeaning().score(10))
```

Expected output:

```text
True
signature failed
-1
```

Assume the interface requires a score between 0 and 100. Both classes can be instantiated, but neither satisfies that contract. The first resolves the abstract member name with an incompatible method; the second returns a semantically invalid integer. A static checker should diagnose the incompatible override; it generally cannot prove the domain bound of the second. Mark Block 3 as deliberately checker-negative. Even replacing an abstract method with a non-callable attribute can remove abstractness; never rely on abstractness as a method-signature verifier.

`__abstractmethods__` is a useful inspection aid for ABCs. Do not manually modify it to force construction. If a framework deliberately alters class definitions after creation, the documented `abc.update_abstractmethods()` operation can recompute abstractness for a class; descendants are not automatically recomputed. That advanced dynamic class modification is not required here. Favor ordinary class declarations. Metaclass conflicts may arise when combining unrelated frameworks with different metaclasses; defer their implementation mechanics to M26.

## 3. Runtime membership, virtual subclasses and hooks

### 3.1 Ordinary vs virtual inheritance

For a normal inheritance relationship, `issubclass(Child, Base)` and `isinstance(Child(), Base)` generally return true and ordinary inherited methods are available through the method resolution order. ABCs additionally permit classes that do not inherit the ABC to be recognized as virtual subclasses. `Base.register(SomeClass)` records the relationship for runtime checks; it returns the registered class, but does not modify that class's inheritance tree or inject methods. This is useful for adapting an existing implementation that has already been verified to satisfy the interface.

**Block 4 — Registration is not adaptation**

```python
from abc import ABC, abstractmethod

class Source(ABC):
    @abstractmethod
    def read(self) -> str:
        raise NotImplementedError

    def label(self) -> str:
        return self.read().upper()

class Legacy:
    def read(self) -> str:
        return "ok"

class Empty:
    pass

Source.register(Legacy)
Source.register(Empty)  # deliberate bad registration in local demonstration
print(issubclass(Legacy, Source), isinstance(Legacy(), Source))
print(Source in Legacy.__mro__, hasattr(Legacy(), "label"))
print(isinstance(Empty(), Source), hasattr(Empty(), "read"))
```

Expected output:

```text
True True
False False
True False
```

The empty class was accepted by registration without proving it can read anything. Unlike normal subclassing, the abstract method instantiation restriction does not apply to virtual subclasses. If clients need `label`, the legacy class must independently supply it or be wrapped in an adapter that does. When registering an existing collection class, verify its entire public ABC interface, including methods that a normal subclass would inherit. Some special operations may work through language-level fallbacks instead of explicitly implemented hooks; that does not automatically supply named methods such as `count` or `index`. The `register` call has process-wide effects for that ABC, so avoid casual registration of built-in or third-party classes in a reusable library. The demo uses only locally defined classes and a locally defined ABC. Do not change private registries or caches to undo it; run such experiments in a separate process.

```text
Normal:  Child -> Base -> ABC -> object     inherited methods available
Virtual: Legacy -> object                   no Base in MRO
         Legacy -- registered with --> Base runtime membership only
```

A runtime relationship established by registration does not automatically establish a nominal relationship for static checkers. Prefer an explicit adapter or a `Protocol` type where you need typed compatibility with independently developed classes. Do not register a class merely to make an assertion pass.

### 3.2 `__subclasshook__` and structural recognition

ABCMeta also supports custom subclass recognition. A hook is a method used by the mechanism performing a check. `__subclasshook__(cls, candidate)` is normally a class method. It returns `True` to accept the candidate, `False` to reject it even when an ordinary check might accept, or `NotImplemented` to leave the decision to the remaining normal machinery. In this context `NotImplemented` is not a Boolean to be tested or an exception to raise. It means the hook declines to decide.

**Block 5 — A deliberately narrow hook**

```python
from abc import ABC, abstractmethod

class Resettable(ABC):
    @abstractmethod
    def reset(self) -> None:
        raise NotImplementedError

    @classmethod
    def __subclasshook__(cls, candidate):
        if cls is Resettable:
            for base in candidate.__mro__:
                if "reset" in vars(base):
                    return True if callable(vars(base)["reset"]) else NotImplemented
        return NotImplemented

class Counter:
    def reset(self) -> None:
        self.total = 0

class BadReset:
    def reset(self, required: int) -> None:
        pass

print(issubclass(Counter, Resettable), Resettable in Counter.__mro__)
print(issubclass(BadReset, Resettable), issubclass(int, Resettable))
```

Expected output:

```text
True False
True False
```

The search above considers class namespaces in their existing lookup order. It is a teaching hook for plain methods, not a general verifier of descriptors, callable signatures or effects. `BadReset` is a false positive by design. Guarding `cls is Resettable` avoids unintentionally accepting classes against more specialized descendants. Returning `NotImplemented` for an undecided candidate lets inherited and registered relationships still be considered. Do not implement a custom hook just to test for one method: normal duck typing or an appropriate standard ABC may be simpler. Do not execute a candidate's methods in a subclass hook: that can cause side effects during type checks. Membership results may be cached; do not design hooks whose answers depend on rapidly changing state or assume arbitrary monkey-patching invalidates those results. `abc.get_cache_token()` is available for code that needs to detect registration changes, not a promise that all dynamic edits are tracked.

## 4. Standard collection ABCs: choose by required semantics

`collections.abc` is the standard-library namespace for many collection and capability ABCs. Prefer it to obsolete imports of these names from `collections`. A collection is an object exposing a group of elements under a contract. A collection ABC can specify minimum primitives and may derive extra methods from them. A **mixin method** is a reusable implementation inherited from a base class that relies on operations supplied by the concrete class. This lesson uses that term for supplied collection methods; designing your own multiple-inheritance mixins is a later topic.

### 4.1 Contract map

The following is a practical selection table, not a complete inheritance graph of every standard ABC. The listed abstract primitives are the minimum to resolve when implementing the indicated family directly; inherited abstract methods count too. Additional operations and semantic constraints still apply.

| ABC | Required operations for direct implementation | Examples of supplied behavior / expectations |
|---|---|---|
| `Sized` | `__len__` | Nonnegative length; truth fallback if no `__bool__` |
| `Container` | `__contains__` | Membership with meaningful semantics |
| `Iterable` | `__iter__` | Can obtain an iterator |
| `Iterator` | `__next__` | `__iter__` returns self; exhaustion by `StopIteration` |
| `Collection` | `__len__`, `__iter__`, `__contains__` | Combines sizing, iteration and membership |
| `Sequence` | `__getitem__`, `__len__` | Iteration, reversal, membership, `index`, `count` |
| `MutableSequence` | `__getitem__`, `__len__`, `__setitem__`, `__delitem__`, `insert` | `append`, `extend`, `pop`, `remove`, `reverse`, `clear`, `__iadd__` plus sequence behavior |
| `Mapping` | `__getitem__`, `__iter__`, `__len__` | Key membership, `get`, `keys`, `values`, `items`, mapping equality |
| `MutableMapping` | mapping primitives plus `__setitem__`, `__delitem__` | `update`, `setdefault`, `pop`, `popitem`, `clear` |
| `Set` | `__contains__`, `__iter__`, `__len__` | Set relationships and operators; constructor assumptions for returned set types |
| `MutableSet` | set primitives plus `add`, `discard` | Set mutation helpers |
| `Callable`, `Hashable`, `Reversible` | `__call__`, `__hash__`, or both `__iter__` and `__reversed__`, respectively | Capability recognition, not proof of valid call or hash semantics |

For set-like interfaces, uniqueness and set algebra are additional semantic requirements. The inherited set operators may construct a new instance using an iterable; if your constructor takes different arguments, the documented `_from_iterable` hook can adapt that creation policy. A set interface does not by itself provide a usable hash. Implementing advanced set algorithms is outside this lesson.

`Sequence` is a read-only interface: it does not promise that the underlying object is immutable. A list is a mutable sequence and can be passed through a read-only sequence annotation. Other code holding the list may mutate it. A `Mapping` can similarly be backed by a mutable dictionary. Choose `Iterable` if traversal is sufficient; choose `Sequence` if positions, length or repeated access are part of the contract; choose `Mapping` for key-based access; choose mutable variants only when you need to modify the collection. `Generator`, asynchronous collection ABCs and `Buffer` describe other specialized protocols. Their mechanisms belong to their own lessons; avoid confusing them with ordinary repeatable synchronous containers.

```text
Iterable -----+
Sized --------+--> Collection --> Sequence --> MutableSequence
Container ----+               \-> Mapping  --> MutableMapping
                              \-> Set      --> MutableSet
Iterable ----------------------> Iterator
```

This simplified diagram shows conceptual dependencies; it intentionally omits intermediary bases such as `Reversible` and `MappingView`.

### 4.2 What `isinstance` can and cannot establish

For standard ABCs, the runtime may recognize direct subclasses, registered classes, or certain simple structural interfaces. Complex collections such as `Sequence` and `Mapping` are not distinguished by the presence of `__getitem__`, `__len__`, and `__iter__` alone: both have those methods but different semantics. `Sequence` uses positional indexing and yields elements; `Mapping` interprets keys and yields keys. An arbitrary class with indexing and length should not be assumed to be a sequence ABC member.

**Block 6 — Iteration capability vs ABC membership**

```python
from collections.abc import Iterable, Iterator, Sequence, Mapping

class LegacyItems:
    def __getitem__(self, index: int) -> str:
        return ("a", "b")[index]

class InvalidIterable:
    def __iter__(self):
        return []  # wrong: a list is iterable, not an iterator

legacy = LegacyItems()
print(isinstance(legacy, Iterable), list(legacy))
print(isinstance(InvalidIterable(), Iterable))
try:
    iter(InvalidIterable())
except TypeError:
    print("invalid iterator return")
print(isinstance([], Sequence), isinstance({}, Mapping))
print(isinstance(iter([]), Iterator), isinstance([], Iterator))
```

Expected output:

```text
False ['a', 'b']
True
invalid iterator return
True True
True False
```

`iter(legacy)` can fall back to retrieving successive integer positions until `IndexError`, even though the simple `Iterable` membership rule does not recognize that object. The invalid iterable has the required name but its implementation fails. Calling `iter(obj)` establishes whether an iterator can be obtained at that moment; it does not establish termination, correctness of future values or safety. A broken implementation might raise a different exception or never finish. Treat the operation itself as potentially effectful for arbitrary user-supplied objects.

### 4.3 Iterator ABC and exhaustion

**Block 7 — Implement the next-value primitive**

```python
from collections.abc import Iterator

class Countdown(Iterator[int]):
    def __init__(self, start: int) -> None:
        if type(start) is not int:
            raise TypeError("start must be an integer")
        if not 0 <= start <= 100:
            raise ValueError("start out of range")
        self._remaining = start

    def __next__(self) -> int:
        if self._remaining == 0:
            raise StopIteration
        current = self._remaining
        self._remaining -= 1
        return current

it = Countdown(3)
print(iter(it) is it, next(it))
print(list(it), list(it))
```

Expected output:

```text
True 3
[2, 1] []
```

`Iterator` supplies the `__iter__` implementation, so there is no need to return a fresh iterator from it. The object stores a cursor as `_remaining`, and once the cursor reaches zero it remains exhausted. Two independent countdown objects have independent state; two names for one countdown share its cursor. A repeatable container should instead construct a fresh iterator each time. A class implementing the `Iterator` ABC incorrectly can still claim membership, so test both `iter(it) is it` and stable exhaustion. This example performs constant work per step for the bounded integers, stores only one counter, and owns no external resources.

## 5. Sequences, mappings and mutable interfaces

### 5.1 Deriving sequence operations

When you implement a sequence, the caller expects positions and length to agree. Valid positions cover 0 through `len(x)-1`; ordinary sequence conventions include negative indexing, slicing where supported, and `IndexError` for out-of-range positions. A sequence ABC does not automatically implement your `__getitem__` normalization or slice handling. Inherit helpers only if your primitives obey their assumptions.

**Block 8 — The roadmap's minimal sequence, extended**

```python
from collections.abc import Sequence

class Batch(Sequence[int]):
    def __init__(self, values: list[int]) -> None:
        self._values = tuple(values)

    def __len__(self) -> int:
        return len(self._values)

    def __getitem__(self, index):
        return self._values[index]

batch = Batch([4, 7, 4])
print(isinstance(batch, Sequence), list(batch))
print(batch[-1], batch[1:], batch.count(4), batch.index(7))
print(7 in batch, list(reversed(batch)))
try:
    batch.index(9)
except ValueError:
    print("value not found")
```

Expected output:

```text
True [4, 7, 4]
4 (7, 4) 2 1
True [4, 7, 4]
value not found
```

The instance delegates storage to a tuple and uses inherited `count`, `index`, membership, iteration and reversal. The inherited iteration repeatedly requests positions starting at zero until an `IndexError`. If your implementation returned a dummy value forever instead of raising, iteration could run without termination. For `batch.count(4)`, the implementation encounters the first and third elements; for `batch.index(7)`, it stops at the first matching position. This code is a minimal runtime example with an unannotated indexing parameter; Lab B supplies fully specified overloads, input validation and tests. It is not a universal immutable value object: Python permits deliberate rebinding of the private-by-convention attribute.

### 5.2 Mapping primitives and supplied views

A mapping associates unique keys with values. Its `__iter__` must yield keys, not values or pairs. `__getitem__` should raise `KeyError` for an absent key; returning `None` for missing keys is not equivalent to a present key with value `None`. For mapping operations built on `__getitem__`, that distinction matters. A dictionary-backed wrapper can delegate to the built-in rather than recreate hashing or key lookup algorithms.

**Block 9 — Mapping example and missing-key policy**

```python
from collections.abc import Mapping, Iterator

class Scores(Mapping[str, int]):
    def __init__(self, values: dict[str, int]) -> None:
        self._values = dict(values)

    def __getitem__(self, key: str) -> int:
        return self._values[key]

    def __iter__(self) -> Iterator[str]:
        return iter(self._values)

    def __len__(self) -> int:
        return len(self._values)

original = {"a": 0, "b": 9}
scores = Scores(original)
original["a"] = 5
print(list(scores), list(scores.values()), list(scores.items()))
print(scores.get("a", -1), scores.get("missing", -1))
print("a" in scores, 0 in scores, scores == {"a": 0, "b": 9})
try:
    scores["missing"]
except KeyError:
    print("missing key")
```

Expected output:

```text
['a', 'b'] [0, 9] [('a', 0), ('b', 9)]
0 -1
True False True
missing key
```

`keys()`, `items()` and `values()` are mapping views, not necessarily materialized lists. A view refers to its mapping; subsequent changes in a mutable mapping can be reflected in the view. The example snapshots input with a shallow dictionary copy. The scalar values are integers; for nested mutable values, a shallow copy does not isolate those values. The illustration assumes trusted small inputs. Domain validation, ownership and limits are separate requirements. Inherited mapping equality concerns mapping contents, not class identity. The wrapper has no public mutation operations and should not be treated as a security barrier or assumed hashable.

### 5.3 Mutable ABCs: additional responsibilities

Mutation introduces stronger obligations. A mutable sequence must preserve order and length consistency after insertion, replacement and deletion. A mutable mapping must preserve key uniqueness and keep keys, items and length synchronized. Supplied methods may call your primitives repeatedly, so mistakes propagate to many operations. An inherited `extend` or `update` may make partial progress before an exception; the ABC does not promise transaction semantics.

**Block 10 — Mutable sequence and mutable mapping**

```python
from collections.abc import MutableSequence, MutableMapping, Iterator

class EditableList(MutableSequence[int]):
    def __init__(self) -> None:
        self._items: list[int] = []

    def __len__(self) -> int:
        return len(self._items)

    def __getitem__(self, index):
        return self._items[index]

    def __setitem__(self, index, value):
        self._items[index] = value

    def __delitem__(self, index):
        del self._items[index]

    def insert(self, index: int, value: int) -> None:
        self._items.insert(index, value)

class EditableMap(MutableMapping[str, int]):
    def __init__(self) -> None:
        self._items: dict[str, int] = {}

    def __len__(self) -> int:
        return len(self._items)

    def __getitem__(self, key: str) -> int:
        return self._items[key]

    def __setitem__(self, key: str, value: int) -> None:
        self._items[key] = value

    def __delitem__(self, key: str) -> None:
        del self._items[key]

    def __iter__(self) -> Iterator[str]:
        return iter(self._items)

seq = EditableList()
seq.extend([1, 2, 3])
seq[1:2] = [8, 9]
print(seq.pop(), list(seq))
seq.reverse()
print(list(seq), list(EditableList()))
mp = EditableMap()
mp.update({"a": 1, "b": 2})
view = mp.keys()
print(mp.setdefault("a", 9), mp.pop("b"))
mp["c"] = 3
print(list(view), list(mp.items()))
mp.clear()
print(len(mp), len(view))
```

Expected output:

```text
3 [1, 8, 9]
[9, 8, 1] []
1 2
['a', 'c'] [('a', 1), ('c', 3)]
0 0
```

The sequence delegates slice assignment and deletion to the list; `append` and `extend` use insertion, while other methods use the retrieval/deletion/replacement primitives. The map uses its dictionary for all key operations. `view` refers to `mp`, so new keys appear and cleared keys disappear. This is a trusted-input, unbounded general collection illustration; the annotations describe intent but do not validate. It is not a strict-checker-ready example (indexing and slice overloads are omitted for readability). For a production domain container, decide allowed element types, max size, ownership, error policy and bulk-operation atomicity explicitly. A general mutable-sequence implementation should support the expected indexing and mutation operations, including appropriate slice behavior, or choose a narrower custom interface instead of claiming broader substitutability.

### 5.4 Operation-count experiment: inherited iteration can be quadratic

For a tuple-backed `__getitem__`, each fixed-size index lookup is approximately constant work in the usual algorithmic model. If retrieving index `i` requires traversing `i+1` items from the beginning, the inherited sequence iteration may require roughly `1 + 2 + ... + n = n(n+1)/2` item visits, plus the final failed lookup. This grows as Θ(n²). Direct traversal can reduce it to Θ(n) when the underlying storage permits a cursor.

**Block 11 — Count work, not wall-clock time**

```python
from collections.abc import Sequence, Iterator

class SlowSequence(Sequence[int]):
    def __init__(self, n: int) -> None:
        self._data = tuple(range(n))
        self.visits = 0

    def __len__(self) -> int:
        return len(self._data)

    def __getitem__(self, index):
        if isinstance(index, slice):
            return self._data[index]
        if index < 0:
            index += len(self._data)
        if not 0 <= index < len(self._data):
            raise IndexError(index)
        for pos, value in enumerate(self._data):
            self.visits += 1
            if pos == index:
                return value
        raise IndexError(index)

class FastTraversal(SlowSequence):
    def __iter__(self) -> Iterator[int]:
        for value in self._data:
            self.visits += 1
            yield value

for n in (4, 8, 16):
    slow, fast = SlowSequence(n), FastTraversal(n)
    assert list(slow) == list(fast) == list(range(n))
    print(n, slow.visits, fast.visits)
```

Expected output:

```text
4 10 4
8 36 8
16 136 16
```

The slow class deliberately simulates linear-time indexed access on small tuple storage; it is not an actual linked-list implementation. The instrument counts successful element visits; the out-of-range check is made before scanning, so the final failed lookup adds zero visits. Both implementations produce identical data. Overriding `__iter__` fixes traversal, but other inherited algorithms such as `index` or `__reversed__` can still use repeated indexing. Test each operation you care about before claiming an entire interface is fast. The result is deterministic operation counting, not a claim that one implementation is a specific number of seconds faster. Total space is Θ(n) for storage and also Θ(n) for the materialized result; iteration alone uses bounded auxiliary state in this model. To measure real timings later, control input sizes and hardware and compare repeat runs as taught in M21.

## 6. ABCs, Protocols and ordinary duck typing

A class that inherits an ABC expresses nominal participation in an implementation family. A static `typing.Protocol` expresses a structural contract: a type checker can accept a class with compatible members even if it never inherited the protocol. A protocol can also have explicit subclasses and default implementations, but an implicit structural implementation does not inherit those implementations. Python's runtime iteration protocol (operations on objects) is not the same thing as `typing.Protocol` (a construct for describing static interfaces).

**Block 12 — One consumer, different interface choices**

```python
from abc import ABC, abstractmethod
from typing import Protocol, runtime_checkable

class ReaderABC(ABC):
    @abstractmethod
    def read(self) -> str:
        raise NotImplementedError

@runtime_checkable
class Reader(Protocol):
    def read(self) -> str: ...

class LocalReader(ReaderABC):
    def read(self) -> str:
        return "local"

class ForeignReader:
    def read(self) -> str:
        return "foreign"

class BadReader:
    def read(self, required: int) -> int:
        return required

def load(reader: Reader) -> str:
    return reader.read().upper()

print(load(LocalReader()), load(ForeignReader()))
print(isinstance(ForeignReader(), ReaderABC))
print(isinstance(ForeignReader(), Reader), isinstance(BadReader(), Reader))
```

Expected output:

```text
LOCAL FOREIGN
False
True True
```

`load` accepts the compatible classes statically even though `ForeignReader` is unrelated to `ReaderABC`. Decorating a protocol with `runtime_checkable` enables limited runtime recognition; it does not verify the signatures or return values of the members. A protocol that contains data attributes has additional restrictions on `issubclass` checks. Without the decorator, using a protocol in `isinstance` normally raises `TypeError`. Starting with Python 3.12, runtime protocol checks use static attribute lookup and freeze the required member set when the protocol class is created; do not rely on dynamic attribute generation or monkey-patching for recognition. Keep the example's invalid signature out of real consumers.

For annotations, `Sequence[int]` and `Mapping[str, int]` describe element/key/value type expectations. They do not enforce contained types at runtime. `isinstance(x, Sequence)` is valid; `isinstance(x, Sequence[int])` raises `TypeError` because parameterized generics are not valid second arguments in that check. In static typing, a read-only producer such as `Sequence[T]` is covariant in `T`; writable sequence interfaces are invariant. For `Mapping[K, V]`, values are covariant and keys invariant; mutable mappings are invariant in both. Review M11 for the reasoning. Do not infer immutability or safe concurrent access from the read-only interface.

### 6.1 Selection guide

| Situation | Prefer | Reason / cost |
|---|---|---|
| One small local operation, no family or public typed API | Ordinary function or duck typing | Least boilerplate; define errors and tests anyway |
| Typed consumer of independently developed implementations | Small Protocol | No mandatory base; structural compatibility checked statically |
| Required operations plus reusable methods in a controlled implementation family | ABC | Enforces unresolved abstract markers at construction; explicit shared implementation |
| Collection already matches an established standard interface | Appropriate `collections.abc` annotation or direct subclass | Interoperability and supplied behavior; must honor all semantics |
| Foreign implementation needs normalization or translation | Composition adapter | Explicit boundary, behavior and errors; slight forwarding overhead |
| Existing class already implements full runtime interface and cannot be changed | Carefully considered virtual registration | Recognition only; no method injection, global effects for the ABC |

Do not make every interface an ABC. If all a consumer needs is `read`, a one-method protocol or a function may suffice. If several methods rely on common validated primitives, ABC inheritance may reduce duplication. A class can implement both a runtime ABC and a static protocol naturally; you do not have to inherit both. A library should also preserve documented behavioral contracts, including exceptions and effect guarantees, across implementations. For expensive I/O choose a visible operation, not a misleading container whose `len()` or `__getitem__` hides remote calls.

### 6.2 Static verification activity

Use Block 12 as the positive typed-consumer case. In a separate temporary copy, add `load(BadReader())` and `load(123)` at the end. Do not execute that negative copy as a normal program. With a configured mypy version that supports Python 3.13, run `python -m mypy --strict --python-version 3.13 actual_path.py` replacing `actual_path.py`. Expect the incompatible arguments to be rejected in the negative fixture. Also annotate `x: ReaderABC = ForeignReader()`; expect nominal incompatibility. Record checker version and actual diagnostics, not an assumed wording. If Pyright is your configured checker, use its equivalent strict configuration. No broad suppressions, unsupported casts, or `Any` to silence a failing contract. Block 3 is another expected negative fixture. Verify the runtime tests separately because static success cannot establish value ranges or semantics.

## 7. Guided lab A — Validated parser family

**Difficulty:** intermediate. **Associated lesson:** 13.08 ABCs. **Prerequisites:** §§2–3, M06, M10, M09. **Goal:** design an abstract parser with a concrete reusable operation and verify both implementation and interface contract. **Tools:** Python 3.13, `abc`, `unittest`; no external resources. Suggested time 45–60 minutes.

### 7.1 Problem and contract

Implement a parser for small synthetic scores, not real production inputs. A score is an integer in [0,100]. `parse` receives text; `parse_pair` accepts two text values and returns an ordered tuple of two scores. The concrete parser accepts only exact built-in `str` values with one to three ASCII decimal digits. Leading zeros are allowed. Whitespace, signs, non-ASCII digits, empty strings and more than three characters are invalid. Wrong runtime types raise `TypeError`, invalid text or domain values raise `ValueError`. No input is logged or included in errors. Parsers are stateless and have no resource ownership. The pair operation calls parse on the left then the right; on failure there is no partially returned pair. This does not promise rollback of effects for arbitrary stateful subclasses; the family contract explicitly requires stateless parsing.

| Input | Expected |
|---|---|
| `"0"`, `"100"`, `"007"` | 0, 100, 7 |
| `"101"`, `""`, `"-1"`, `" 1"`, `"１２"` | `ValueError` |
| `True`, `1`, `None` | `TypeError` |
| pair `("3", "2")` | `(3, 2)` |
| pair `("3", "x")` | `ValueError` |

Draw: `client -> ScoreParser.parse_pair -> self.parse(left), self.parse(right)`. The base defines a requirement; the derived class owns validation and conversion. If several implementations later need the same validator, extract a helper; do not invent a hierarchy to avoid three lines of duplicate code.

### 7.2 Implement and run

First write the abstract declaration, then an incomplete subclass and predict construction behavior. Implement the concrete parser using checks before conversion; bounded text prevents unnecessarily expensive integer parsing. Write the tests independently from the contract table, then compare with the supplied tests. Save the following as `lab_a.py` in your scratch workspace and run `python lab_a.py`.

**Block 13 — Guided implementation and tests**

```python
from abc import ABC, abstractmethod
import unittest

class ScoreParser(ABC):
    @abstractmethod
    def parse(self, text: str) -> int:
        raise NotImplementedError

    def parse_pair(self, left: str, right: str) -> tuple[int, int]:
        return self.parse(left), self.parse(right)

class DecimalScoreParser(ScoreParser):
    def parse(self, text: str) -> int:
        if type(text) is not str:
            raise TypeError("score text must be str")
        if not 1 <= len(text) <= 3 or not text.isascii() or not text.isdecimal():
            raise ValueError("invalid score text")
        value = int(text)
        if not 0 <= value <= 100:
            raise ValueError("score out of range")
        return value

class ParserTests(unittest.TestCase):
    def setUp(self) -> None:
        self.parser = DecimalScoreParser()

    def test_abstract_base(self) -> None:
        with self.assertRaises(TypeError):
            ScoreParser()

    def test_incomplete_subclass(self) -> None:
        class Incomplete(ScoreParser):
            pass
        with self.assertRaises(TypeError):
            Incomplete()

    def test_membership(self) -> None:
        self.assertIsInstance(self.parser, ScoreParser)
        self.assertTrue(issubclass(DecimalScoreParser, ScoreParser))

    def test_boundaries(self) -> None:
        for text, value in [("0", 0), ("100", 100), ("007", 7), ("09", 9)]:
            with self.subTest(text=text):
                self.assertEqual(self.parser.parse(text), value)

    def test_invalid_text(self) -> None:
        for text in ("", "101", "999", "0000", " 1", "1 ", "+1", "-1", "１２", "1.0"):
            with self.subTest(text=text), self.assertRaises(ValueError):
                self.parser.parse(text)

    def test_wrong_type(self) -> None:
        for value in (None, True, 7, b"7"):
            with self.subTest(value=value), self.assertRaises(TypeError):
                self.parser.parse(value)

    def test_pair_order(self) -> None:
        self.assertEqual(self.parser.parse_pair("3", "2"), (3, 2))

    def test_pair_failure_and_reuse(self) -> None:
        with self.assertRaises(ValueError):
            self.parser.parse_pair("3", "x")
        self.assertEqual(self.parser.parse_pair("5", "0"), (5, 0))

if __name__ == "__main__":
    unittest.main()
```

Expected: eight tests run and all pass. The elapsed time printed by the runner depends on the environment. The abstract construction and wrong-type test calls deliberately violate static expectations; keep those tests as runtime-negative fixtures. The implementation classes themselves have explicit annotations. To verify with a static checker, extract just the implementation and a well-typed caller into a separate temporary positive fixture, then add a wrong call in a separate negative fixture. This avoids weakening the runtime tests. Type annotations do not replace the explicit checks in `parse`.

### 7.3 Trace, extend and review

Trace `parse_pair("007", "100")`: the left is validated and converted to 7; the right is validated and converted to 100; the base returns `(7, 100)`. If the second input fails, no tuple result is returned. Trace `"１２"`: it passes some Unicode digit tests but is rejected by `isascii`. `type(text) is str` is a deliberate strict boundary decision excluding subclasses; in a generic text interface you might accept subclasses, but you must document and test that decision.

| Acceptance ID | Required evidence |
|---|---|
| PAR-01 | Base and incomplete construction fail; concrete member is recognized. |
| PAR-02 | Valid values and inclusive bounds exactly match the table. |
| PAR-03 | Invalid type, Unicode digits and long input are rejected without exposing contents. |
| PAR-04 | Pair preserves order; after failure the parser is reusable. |
| PAR-05 | Student implements an additional compatible parser or adapter independently and uses unchanged common tests. |

For PAR-05, implement an independent parser using a character loop instead of `int(text)` while keeping the same accepted grammar. Hints: validate type and length; compare each character to ASCII `0`–`9`; accumulate a value; then validate range. Do not change the tests to fit your implementation. Add an independently generated set of expected values and verify both parsers. Deliberately change the upper limit to 99 and confirm a failing test; restore and rerun. The algorithm scans at most three characters, so work and auxiliary storage are bounded by policy, not by arbitrary input lengths. No external resources need cleanup. Record the original and repaired diff, test output, explanation and one alternative design using an ordinary function.

## 8. Guided lab B — Validated repeatable `Sequence`

**Difficulty:** intermediate to advanced. **Associated lesson:** 13.08 collection ABCs. **Prerequisites:** §§4–5, 13.04 indexing and slicing, M11 overloads. **Goal:** implement minimum primitives, test derived methods and understand which decisions belong to the domain. **Tools:** Python 3.13, `collections.abc`, `typing`, `unittest`. Suggested time 60–90 minutes.

### 8.1 Requirements and model

Create `RecordBatch`, a read-only sequence of synthetic integer record identifiers. Accept an exact list or tuple containing at most 256 items; each identifier must be an exact int between 1 and 10,000 inclusive. Reject wrong outer or element type with `TypeError`, length or range violations with `ValueError`. Preserve order and duplicates. Copy the input into a tuple; changes to an original list after construction must not change the batch. Slicing returns a tuple of selected IDs (not a new RecordBatch). Integer-like indices implementing `__index__` are supported through tuple delegation, including built-in Boolean index semantics; Boolean **elements** are not allowed. Out-of-range indices raise `IndexError`, unsupported index type raises `TypeError`, zero slice step raises `ValueError`. Expose read-only sequence operations, but do not claim deep immutability, security against attribute reassignment or value-based equality/hash behavior.

```text
input list [4, 7, 4] ---> validated tuple (4, 7, 4)
                              ^
                              | _values
                        RecordBatch object
                         /           \
                    iterator 1     iterator 2  (independent cursors)
```

| Operation on `[4,7,4]` | Expected |
|---|---|
| `len(batch)` | 3 |
| `batch[-1]`, `batch[1:]` | 4, `(7,4)` |
| `batch.count(4)`, `batch.index(4,1)` | 2, 2 |
| `list(reversed(batch))` | `[4,7,4]` |
| `batch.index(9)` | `ValueError` |
| `batch[3]` | `IndexError` |
| `list(batch)` twice | `[4,7,4]` both times |

### 8.2 Implementation and test suite

The two overload signatures express distinct static result types for index and slice. The implementation delegates to tuple, using its indexing and slicing rules. `SupportsIndex` is a standard typing protocol for integer-like indexing. Do not convert indices with `int(index)` because it could silently accept floats and strings. Inherited `Sequence` methods are intentional; no custom `__iter__`, `__contains__`, `count`, `index` or `__reversed__` is needed for this tuple-backed implementation at this scale. Copy after checking the outer type and length. This sequential trusted-container model assumes the caller does not concurrently mutate the input during construction.

**Block 14 — Guided implementation and tests**

```python
from collections.abc import Sequence
from typing import SupportsIndex, overload
import unittest

class RecordBatch(Sequence[int]):
    def __init__(self, values: list[int] | tuple[int, ...]) -> None:
        if type(values) not in (list, tuple):
            raise TypeError("expected list or tuple")
        if len(values) > 256:
            raise ValueError("too many records")
        for value in values:
            if type(value) is not int:
                raise TypeError("record ID must be int")
            if not 1 <= value <= 10_000:
                raise ValueError("record ID out of range")
        self._values = tuple(values)

    def __len__(self) -> int:
        return len(self._values)

    @overload
    def __getitem__(self, index: SupportsIndex) -> int: ...
    @overload
    def __getitem__(self, index: slice) -> tuple[int, ...]: ...
    def __getitem__(self, index: SupportsIndex | slice) -> int | tuple[int, ...]:
        return self._values[index]

class BatchTests(unittest.TestCase):
    def test_membership_and_length(self) -> None:
        batch = RecordBatch([4, 7, 4])
        self.assertIsInstance(batch, Sequence)
        self.assertEqual(len(batch), 3)
        self.assertTrue(7 in batch)
        self.assertFalse(9 in batch)

    def test_empty(self) -> None:
        batch = RecordBatch([])
        self.assertFalse(batch)
        self.assertEqual(list(batch), [])
        with self.assertRaises(IndexError):
            batch[0]

    def test_index(self) -> None:
        batch = RecordBatch([4, 7, 4])
        self.assertEqual(batch[0], 4)
        self.assertEqual(batch[-2], 7)
        for index in (3, -4):
            with self.assertRaises(IndexError):
                batch[index]

    def test_index_protocol(self) -> None:
        class One:
            def __index__(self) -> int:
                return 1
        batch = RecordBatch([4, 7, 4])
        self.assertEqual(batch[One()], 7)
        self.assertEqual(batch[True], 7)
        with self.assertRaises(TypeError):
            batch[1.0]

    def test_slices(self) -> None:
        batch = RecordBatch([4, 7, 4, 9])
        self.assertEqual(batch[1:3], (7, 4))
        self.assertEqual(batch[::-1], (9, 4, 7, 4))
        self.assertEqual(batch[100:], ())
        with self.assertRaises(ValueError):
            batch[::0]

    def test_inherited_helpers(self) -> None:
        batch = RecordBatch([4, 7, 4, 9])
        self.assertEqual(batch.count(4), 2)
        self.assertEqual(batch.index(4, 1), 2)
        self.assertEqual(list(reversed(batch)), [9, 4, 7, 4])
        with self.assertRaises(ValueError):
            batch.index(9, 0, 2)

    def test_independent_iteration(self) -> None:
        batch = RecordBatch([4, 7, 4])
        a, b = iter(batch), iter(batch)
        self.assertIsNot(a, b)
        self.assertEqual(next(a), 4)
        self.assertEqual(list(b), [4, 7, 4])
        self.assertEqual(list(a), [7, 4])
        self.assertEqual(list(batch), [4, 7, 4])

    def test_input_ownership(self) -> None:
        raw = [4, 7, 4]
        batch = RecordBatch(raw)
        raw[0] = 9
        raw.append(10)
        self.assertEqual(list(batch), [4, 7, 4])

    def test_invalid_element(self) -> None:
        for value in (True, 1.0, "1", None):
            with self.subTest(value=value), self.assertRaises(TypeError):
                RecordBatch([value])
        for value in (0, -1, 10_001):
            with self.subTest(value=value), self.assertRaises(ValueError):
                RecordBatch([value])

    def test_size_and_outer_type(self) -> None:
        self.assertEqual(len(RecordBatch((1,) * 256)), 256)
        self.assertEqual(RecordBatch([10_000])[0], 10_000)
        with self.assertRaises(ValueError):
            RecordBatch([1] * 257)
        with self.assertRaises(TypeError):
            RecordBatch("123")

if __name__ == "__main__":
    unittest.main()
```

Expected: ten tests run and all pass. Save as `lab_b.py` and run `python lab_b.py`. The float index, wrong outer type and mixed invalid elements are intentional runtime-negative tests; use a separate positive fixture with implementation plus ordinary valid calls for strict static checking, and a separate negative fixture for expected static errors. Do not remove runtime-negative tests merely because a checker flags them. `bool` is a subtype of `int` statically, so the stricter runtime element policy still needs explicit checks.

### 8.3 Trace the derived behavior and analyze cost

`count(4)` asks the sequence to iterate, which invokes indexed retrieval until out of range, compares elements with 4 and totals matches. `index(4, 1)` begins at position 1, finds 7, then finds 4 at position 2. `reversed(batch)` walks the sequence backwards through length and indexing; the list in the test materializes its output. Two calls to `iter(batch)` construct independent iterator objects via inherited behavior. The tuple is an internal snapshot of references to immutable integer IDs, so modifying the input list cannot alter the copied sequence.

For n records, construction checks each element and stores a tuple, requiring O(n) time and O(n) worst-case additional reference storage (an exact tuple can be reused by the built-in constructor). Length and ordinary indexed retrieval are O(1) in the usual CPython model for bounded scalar inputs; a slice of k elements costs O(k) time/storage in the general case, with possible reuse for special slices. A full iteration, count or unsuccessful membership costs O(n) time given constant-cost integer comparison. `index` and successful membership may stop early. The iterator needs only a cursor and a reference to its sequence, but `list(batch)` stores n elements. The imposed cap limits work per batch, not total application memory or concurrent request volume.

| Acceptance ID | Required evidence |
|---|---|
| BAT-01 | Minimal abstract primitives resolve; sequence membership and length correct. |
| BAT-02 | Preserve order/duplicates, negative and integer-like indices, slices and exceptions. |
| BAT-03 | Repeatable iteration, independent cursors, membership, count, index, reversal. |
| BAT-04 | Boundary and invalid values/size, including exact int policy and empty batch. |
| BAT-05 | Input ownership isolation; no accidental mutators; no unsupported hash/equality promise. |
| BAT-06 | Independent tuple oracle and operation-cost explanation. |

For BAT-06, compare `RecordBatch(values)` against `tuple(values)` on at least six distinct input patterns, including duplicates and empty, and compare a grid of slice starts, stops and nonzero steps. Expected results come from the built-in tuple, not from the implementation's private attributes. Then add a direct `__iter__` override returning `iter(self._values)`; rerun all tests. Explain whether it improves clarity or performance, and what you have actually measured. Deliberately remove the out-of-range exception from a small local indexing example (do **not** run unbounded iteration on it); use a direct indexed test to detect the failure. Restore immediately. No external resources are owned. Retain evidence, not additional curriculum folders.

## 9. Engineering applications and design trade-offs

### 9.1 Where these abstractions fit

| Domain | Example | Contract to defend |
|---|---|---|
| Software engineering | Reusable collection or parser library | Public operations, failure behavior, compatibility across implementations |
| Backend engineering | Repository returning records by stable key | Distinguish missing keys from present null values; do not disguise remote latency as ordinary dictionary access |
| Data engineering | Repeatable in-memory batch versus streaming source | Choose Sequence only when position and length are meaningful; choose Iterable for single-pass input |
| DevOps and platform engineering | Plugin implementation family for local configuration readers | Define required operations and independently verify third-party behavior before enabling a plugin |
| ML engineering / MLOps | Dataset metadata, evaluation records and metric providers | Use a bounded batch and stable record IDs; distinguish static compatibility from actual data integrity |
| Generative AI and agent engineering | Policy, model-adapter or tool interface | Small contract with explicit errors and effects; a passing ABC check is not authorization or sandboxing |
| AI infrastructure | Local resource-inventory or request-count interface | Avoid hidden I/O, expensive indexed access and shared mutable-state assumptions |

These are design scenarios, not claims that a particular ML framework adopts the exact examples in this lesson. Actual framework interfaces may impose additional semantics, such as tensor shapes, batching, device placement, concurrency and resource lifetimes; those belong to later disciplines. An ABC cannot prove a dataset is unbiased, a model returns a correct prediction, a tool is safe to execute or a service meets latency requirements.

### 9.2 Choose the contract before choosing the class

Start with the caller's needs. For example, a function that calculates the sum of an iterable of bounded integers does not require random access, so a Sequence parameter would unnecessarily exclude a stream. A function that needs the first and last elements may require a sequence or explicit buffering. A service that fetches records by key may need a named `fetch` method instead of a Mapping because network failures, retry policy and variable latency are meaningful parts of the contract. Do not declare every object a container merely because it stores records internally.

Composition gives an implementation freedom to change storage: a `RecordBatch` wraps a tuple rather than inheriting tuple directly. The public ABC provides a standard API, while the storage object supplies tested primitives. If the class later changes storage, the public tests must continue passing; performance claims may need to be revised. Keep the narrowest interface that meets requirements. A nominal family can be useful where the project controls implementations and shares methods. A structural protocol is particularly useful when outside classes cannot inherit your base. Both can coexist, but unnecessary inheritance adds coupling and may introduce method collisions.

### 9.3 Behavioral substitution and invariants

A substitutable implementation must not require callers to know its internal storage. For a sequence of IDs, all valid positions must agree with iteration order; repeated reads from a stable snapshot should not change state; duplicates must be preserved; missing positions must raise the documented exception. For a mapping, key lookup and membership must agree, and iteration must yield keys from which values can be obtained. For a mutable mapping, after deleting an existing key, the length must decrease by one and membership become false; deleting an absent key must fail as documented. A test suite should check these relationships rather than simply comparing `isinstance` results.

For any abstract operation, identify its preconditions, postconditions, invariants and effect policy. A concrete implementation that changes an established contract is not substitutable merely because it has the right name. Where the interface intentionally permits implementation-dependent differences (e.g. ordering for an unordered mapping), tests should not demand guarantees beyond that contract. Our guided mapping uses a dict and therefore preserves its insertion order, but `Mapping` by itself is not a universal insertion-order promise.

### 9.4 Security, resources and version awareness

Use Python 3.13-compatible standard-library imports. ABC is available from 3.4, the `collections.abc` namespace from 3.3, parameterized collection ABC annotations such as `Sequence[int]` from 3.9, `typing.Protocol` and `runtime_checkable` from 3.8, and the `|` union syntax used here from 3.10. Python 3.13 is the selected curriculum baseline, not a recommendation to use an obsolete patch release. Exact cache implementation, object size and operation timing are interpreter-specific; do not infer them from language semantics.

Runtime membership is not a trust check. Do not register or execute classes supplied by untrusted text, dynamically import arbitrary plugins from user-controlled names, or deserialize untrusted pickle data. Even `iter`, `len`, membership, descriptors and equality can execute user-defined code. Validate trusted boundary data explicitly, bound sizes before copying or parsing, and keep private or sensitive records out of tests and logs. Use approved code and local synthetic input only. A read-only wrapper is not a sandbox. Iterators may hold references to resources; an `Iterator` ABC does not require a `close()` method or guarantee deterministic release. Use context managers for external resource ownership as taught in M12. For mutable collections, distinguish single-owner sequential behavior from thread safety, atomicity and transactions; those require separate designs and verification. No network, files, devices or secrets are needed by the required examples.

## 10. Systematic debugging, code review and refactoring

### 10.1 Troubleshooting by symptom

| Symptom | Likely cause | Investigation and correction |
|---|---|---|
| `TypeError` during construction | Unresolved abstract method | Inspect `__abstractmethods__`; check spelling, decorator order and inherited declarations. Implement the missing contract rather than removing the marker. |
| Object passes ABC check but lacks required method | Virtual registration or simplistic hook | Inspect `type(obj).__mro__`; review registrations; implement an adapter and test actual methods. |
| Runtime call fails despite concrete class | Wrong method signature or non-callable override | Compare base and derived signatures, run static checking and a normal call test. |
| Iterable check false but `for` works | Legacy integer indexing fallback | Attempt `iter(obj)` in controlled conditions; avoid rejecting useful objects solely based on membership. |
| Iteration hangs or returns extra items | Indexing fails to raise `IndexError` or iterator does not exhaust | Test boundary indexing or a bounded number of `next` calls before materializing; use a process timeout. |
| `get` or membership returns unexpected results | Mapping returns a sentinel instead of raising `KeyError` | Test absent key and present falsey values separately. |
| Inherited method unexpectedly expensive | Repeated expensive primitive operations | Count primitive invocations/visits at increasing sizes; implement direct traversal or use a narrower interface. |
| A read-only view changes unexpectedly | Caller still owns mutable source or nested references | Document ownership; copy only what must be isolated; test external mutation. |
| Mutable operation partially completes | Bulk helper applies primitive updates incrementally | Define atomicity requirements; validate before mutation or use transactional design where appropriate. |

A reproducible debugging procedure: record input, expected outcome and actual traceback; isolate the smallest operation; inspect relevant state and the class hierarchy; establish a failing independent test; repair one implementation defect; rerun all tests and compare behavior. Never clear abstract markers, monkey-patch an unrelated ABC, weaken test assertions or add blanket exception handling merely to silence the symptom.

### 10.2 Refactor a broken mapping

Suppose an early version of a configuration wrapper implements `__getitem__` as `return self._values.get(key)`. Its `get("absent", 42)` might return `None` because inherited `Mapping.get` sees a normal return rather than a missing-key exception; `"absent" in wrapper` may be true. This is not a failure of the ABC: the required primitive violated the mapping contract. Create characterization tests for the intended public behavior (missing lookup raises `KeyError`, missing `get` returns the caller's default, present `None` remains `None`, membership follows key presence). Replace the primitive with dictionary indexing. Retest the inherited operations, not just the repaired method. If old consumers actually relied on silent `None`, changing that behavior is a contract correction rather than a strictly behavior-preserving refactor; record the compatibility impact and communicate it.

### 10.3 Review checklist

Before accepting an implementation, ask whether the caller needs the abstraction; whether the base class has a clear single responsibility; whether primitive signatures match; whether each documented error and invariant is tested; whether virtual registration has an explicit reason; whether inherited helpers can safely use the primitives; whether state is isolated; whether static expectations are separated from runtime validation; whether performance is characterized with the correct input model; and whether the abstraction hides I/O or introduces unnecessary security assumptions. Document unresolved findings. A single concrete class often needs only a small protocol or function. Introduce an ABC when the family or shared implementation is a real requirement.

## 11. Independent programming exercises

Do these without AI-generated implementations. They are not additional files in the curriculum tree. Work in your scratch workspace, use Python 3.13 and standard-library unittest. Each exercise requires a short written contract, implementation, independent tests (normal, boundary, invalid and failure), actual outputs, one intentional defect and corrected test evidence. If a static checker is installed, run a well-typed positive fixture and a separate negative one. No external resources are required; delete temporary files after recording results. Do not expose private data or run untrusted plugins. Hints are intentionally incomplete. Complete the guided labs before attempting these.

### 11.1 Exercise A — Abstract normalization service (intermediate)

Purpose: compare shared concrete methods and abstract primitives. Define an ABC `Normalizer` with abstract `normalize(text: str) -> str` and concrete `normalize_pair(left, right)` which returns two normalized values in order. A first implementation accepts exact strings of at most 32 characters, strips surrounding ASCII space, converts ASCII letters to uppercase and rejects empty normalized text or non-ASCII input. Reject wrong types with `TypeError`, invalid values with `ValueError`. A second implementation may use a different algorithm but must satisfy the same contract. Both are stateless. Example: `(" ab ", "c")` produces `("AB", "C")`; `" "` is invalid. Plan how you will handle tabs and punctuation and explicitly include that choice in the public contract. Test incomplete-class rejection, both implementations through the base interface, order preservation, invalid input, length 32 and 33, and a valid call after failure. Acceptance: at least six independently specified cases per implementation and unchanged shared contract tests. Hint 1: separate common operation from variant implementation. Hint 2: check type and length before transformations. Explain why a function might be simpler if there is only one implementation. Time and storage are bounded by input length.

### 11.2 Exercise B — Read-only mapping of optional scores (intermediate)

Purpose: distinguish missing key, present `None` and present zero. Implement `Mapping[str, int | None]` using a copied exact dictionary of at most 32 entries, exact nonempty string keys of length at most 16 and exact integer values in [0,100] or `None`. Wrong types raise `TypeError`; invalid length/range raises `ValueError`. Preserve input insertion order in this implementation. Expose no public mutators; use documented dictionary lookup semantics for absent keys and no additional lookup-key validation. Given `{"A": None, "B": 0}`, `get("A", 9)` returns `None`, `get("missing", 9)` returns 9 and `"A" in x` is true. Test `items`, equality to a dict, absent lookup, key iteration, mutation of the original source, empty and full capacity. Hint 1: implement the three required primitives. Hint 2: identify which exception inherited `get` relies on. Acceptance: mapping contract tests and a proof-by-counterexample that returning a sentinel for missing keys breaks a helper. Record O(n) snapshot cost and typical dictionary lookup versus worst-case collision behavior. No hashability promise.

### 11.3 Exercise C — Bounded mutable collection (advanced)

Purpose: understand the relationship between mutable primitives and derived operations. Implement `MutableSequence[int]` over a private list, capacity 16, exact integers 0–100. Implement indexed/slice reading, assignment and deletion and `insert`. Ordinary list index and slice semantics apply. Define wrong input types as `TypeError`, invalid element/range or capacity overflow as `ValueError`; preserve state for rejected single primitive calls. For slice assignment accept only list or tuple replacements, bound and validate all replacement elements before committing; document this intentional restriction and assess whether it is suitable for a public general-purpose MutableSequence. Override `extend` if necessary to implement the additional requirement that a rejected bulk extension leave the sequence unchanged; accept only bounded list/tuple input for this exercise. Example: starting `[1,2]`, extension `[3,4]` produces `[1,2,3,4]`; extension `[5,101]` raises and leaves state unchanged. Test insertion at ends, negative index, deletion, empty/full size, extended slice length errors, inherited append/pop/reverse, duplicate preservation and state isolation. Hint 1: compute a candidate state without changing the live list. Hint 2: validate before assigning candidate storage. Hint 3: review how inherited `__iadd__` delegates. Acceptance: tests for every primitive and bulk failure preservation; explain API restrictions and contrast with a smaller custom mutable interface. No concurrent mutation guarantee. Bound candidate storage and report time/space costs.

### 11.4 Exercise D — Interface review and efficient traversal (advanced)

Purpose: choose a structural interface, recognize false-positive runtime membership and measure primitive cost. Design a `ReadIds` Protocol with `read_ids() -> tuple[int, ...]`, and an ordinary compatible object not inheriting it. Separately design a local ABC with the same method and an intentionally incomplete legacy object; demonstrate virtual registration in a separate script without registering built-in types. Do not use that registration in the final consumer. Show a bounded sequence whose indexed access simulates a linear scan and compare inherited iteration with direct iteration by counting visits for n=0, 1, 8, 16 and 32. Explain the expected formula independently. Test output agreement, missing-index behavior and independent iterators. Hint 1: isolate the operation counter from correctness assertions. Hint 2: use an ordinary tuple as the oracle. Acceptance: show runtime membership without method injection, compatible protocol consumption, checker-positive/negative fixtures if possible, and measured counts matching your prediction. Do not time or allocate large data. Record when an ABC adds value and when a Protocol or function is sufficient.

## 12. Integrated mini-application — Offline evaluation record catalog

**Difficulty:** advanced integration. **Purpose:** combine a validated parser family, a repeatable collection contract and a narrow consumer interface without a framework. **Prerequisites:** guided labs, M10–12, M13.01–07. **Tools:** Python 3.13, standard library, unittest. **Estimated effort:** 2–3 hours. This is a local learning exercise, not the module's formal project or a production AI evaluation system. It uses synthetic scores only; do not add files to the original project tree.

### 12.1 Requirements and architecture

Accept a list or tuple of at most 64 pairs of `(record_id, score_text)`; pairs must be exact two-element tuples, record IDs exact integers in [1,10000], score text must follow Lab A. Reject duplicate IDs before returning a catalog; preserve input order. Invalid outer or field type raises `TypeError`; invalid range, length, malformed score or duplicate ID raises `ValueError`. Define a consistent validation order and document it. The input is trusted built-in containers containing untrusted scalar data, with no concurrent edits. The result is a read-only mapping from IDs to scores, with a separate repeatable sequence of IDs. Use a `ScoreParser` ABC for the controlled parsing family, and a `Protocol` for a consumer that only needs `get_score(id)` and `record_ids()`. The sequence and mapping APIs should not perform parsing or remote I/O. Implement a small adapter from the catalog to that consumer if necessary. Do not register unrelated objects as a shortcut.

```text
synthetic rows --> validate/build (local candidate state)
                        | uses ScoreParser.parse
                        v
              catalog: Mapping[int, int]
                        |
                  IDs: Sequence[int]
                        |
                 consumer Protocol
                        v
             summary of count and score total
```

The build operation is all-or-nothing from the caller's perspective: either return a complete catalog or raise without publishing a partial result; stateless parser implementations are assumed. Input `[(4,"007"),(9,"100")]` gives ID order `(4,9)`, `catalog[4] == 7`, count 2 and total 107. Empty input yields an empty catalog, count and total zero. Missing `catalog[3]` raises `KeyError`; missing inherited `get(3, -1)` returns -1. An additional consumer method `get_score` must use the same missing-key policy. Validate input before publication; build temporary local structures and do not mutate caller data. Document that no equality/hashing guarantee for the sequence is implied by the ABC. No real models, inference, datasets, secrets, databases, or APIs are used.

### 12.2 Acceptance and evidence

| ID | Scenario | Required behavior |
|---|---|---|
| CAT-01 | Normal two rows | Correct order, values, total and count |
| CAT-02 | Empty input | Empty mapping/sequence, count and total zero |
| CAT-03 | Duplicate IDs or invalid score | `ValueError`, no partial catalog returned |
| CAT-04 | Invalid outer container, malformed pair or Boolean ID | `TypeError` for type, `ValueError` for tuple length |
| CAT-05 | 64 rows vs 65 rows | Accept boundary, reject overflow |
| CAT-06 | Missing key and present zero | `KeyError` vs legitimate zero; inherited `get` correct |
| CAT-07 | Mutate source list after success | Catalog and IDs unaffected |
| CAT-08 | Two simultaneous iterators over IDs | Independent cursors and repeatable results |
| CAT-09 | Alternate compatible parser and consumer | Same contract tests pass; incomplete ABC rejected |

Implementation steps: write contract tests and a fixed oracle first; build validators; implement the parser dependency; use local dictionary and tuple storage; expose collection primitives; connect the consumer; run all tests; introduce a duplicate-overwrite or missing-key defect and detect it using unchanged tests; restore. Record the class diagram, why each interface exists, alternatives using a plain dict and functions, actual outputs, and a short decision record. Expected complexity for n bounded rows is O(n) time under typical hash-table behavior and O(n) additional storage; do not claim unconditional constant-time dictionary lookup. Bounded scalar text keeps parsing cost limited. No resources need deterministic cleanup except temporary workspace files. No code solution is supplied until an independent attempt has been reviewed.

## 13. Knowledge assessment

Answer closed-notes first, then verify with a minimal controlled experiment. Do not use AI-generated answers. For reasoning questions, explain the mechanism and one counterexample; for design questions, justify the smallest interface that meets the requirement. Mark uncertainty and revisit the relevant section before repeating.

1. What is the difference between an abstract class, a concrete class and an abstract method?
2. Why can a subclass remain abstract after the class definition succeeds?
3. What relationship exists between `ABC` and `ABCMeta`?
4. Does raising `NotImplementedError` make a method abstract? What does `NotImplemented` mean in a subclass hook?
5. Why can an abstract method contain an implementation? How can a subclass use it?
6. In what order are `@classmethod` and `@abstractmethod` applied?
7. Can a concrete subclass have an incompatible method signature? How would you detect it?
8. What changes after `Base.register(Foreign)`? What does not change?
9. What are the three possible `__subclasshook__` results? When should the hook decline to decide?
10. Why might `isinstance(x, Iterable)` be false even when `for item in x` works?
11. Which primitive does `Iterator` require you to supply? What must happen after exhaustion?
12. What minimum primitives does `Sequence` require, and which inherited helpers depend on them?
13. Why does a missing sequence index raise `IndexError` rather than return a sentinel?
14. What does iterating a Mapping yield? Why must missing lookup raise `KeyError`?
15. Compare `MutableSequence` and `MutableMapping` required operations and derived methods.
16. Does read-only ABC membership imply immutability, hashability or thread safety? Explain.
17. Derive the total visits for inherited iteration with linear indexed access over 16 elements.
18. Why does a direct `__iter__` override not necessarily make `index` and reversal efficient?
19. Compare nominal ABC inheritance and structural Protocol checking; when is a simple function better?
20. Why can a runtime-checkable protocol accept a class that cannot actually be called with the expected signature?
21. Why is `isinstance(x, Sequence[int])` not a runtime validator for integer elements?
22. Design a test that catches an inherited `get` bug, and explain why testing only `isinstance(x, Mapping)` would fail to detect it.

## 14. Mastery verification and reproducible completion evidence

Complete all required gates before claiming lesson mastery. Do not report a percentage merely based on reading or executing copied examples. Each criterion needs independent evidence; where a tool is unavailable, record the outstanding check rather than fabricating a result. These lesson-level criteria supplement, not replace, the stage and module completion gates.

| Gate | Independent evidence required |
|---|---|
| G1 — Conceptual mechanics | Explain abstract member tracking, normal construction and decorator order; reproduce incomplete and incorrectly concrete examples. |
| G2 — Runtime recognition | Predict direct, virtual and hook-based membership and explain the missing methods counterexample. |
| G3 — Collection contracts | Implement Sequence and Mapping from minimal primitives, verify inherited helpers, indexing/key errors, repeatability and read-only vs immutable distinction. |
| G4 — Mutation and cost | Explain mutable primitives and failure preservation; reproduce the visit-count experiment with a new size and an independently derived formula. |
| G5 — Static and runtime distinction | Write nominal and structural interface examples, identify expected negative checker cases, perform actual checking where available, and verify runtime separately. |
| G6 — Practical integration | Complete the catalog independently and pass all acceptance IDs, with at least one defect caught by unchanged tests. |
| G7 — Independent defense | Explain every class, operation, exception and design trade-off without AI; implement an unfamiliar variation and debug a failing test from its traceback. |

### 14.1 Evidence record

In your existing learning-notes or completion-evidence location record: lesson ID, date, exact Python implementation and version, OS, dependency and optional checker versions, commands actually executed, expected vs observed outcomes, normal and invalid test cases, test suite results before/after defect injection, visit counts and formula, code diff, design decision, limitations, remediation, and the remaining gate criteria. Do not insert sensitive records or credentials. Record whether checker fixtures actually ran, and whether a result was conceptual reasoning rather than observed execution. Compare before/after behavior, not just test totals. Do not claim successful compilation or execution of an unsolved exercise.

### 14.2 AI-assisted coding verification

After your own attempt, use AI only for focused review, alternative designs or explanations. Require it to explain proposed changes, inspect the diff, and run tests independently; do not trust a claim that tests passed without logs from your actual environment. Keep your original independent test suite and a few holdout cases outside generated changes. Reject changes that remove abstract checks, alter the interface to match a defective implementation, swallow errors, weaken assertions, fabricate benchmark results, or register an incomplete class solely to pass membership. Do not install an unverified dependency or execute an arbitrary command suggested by generated code. Reimplement a variant without assistance (for example, a mapping with present null and an absent key), explain why its helpers work, and demonstrate a failing test for a deliberate defect. If unable to explain the code, revisit the corresponding concept before advancing.

## 15. Summary and subsequent lesson

An ABC is a named runtime abstraction and, for ordinary subclasses, can prevent construction while abstract requirements remain unresolved. It may provide concrete methods derived from primitives, but it cannot certify signature compatibility or semantic correctness. Virtual registration and hooks affect recognition, not implementation inheritance. Standard collection ABCs are valuable when the required behavior matches the collection contract; inherited methods are only as correct and efficient as the primitives they use. Read-only is an interface restriction rather than a universal immutability guarantee. Static protocols allow structural compatibility independently of inheritance; type checks, runtime validation and independent tests address distinct questions.

The formal Module 13 collection/equality project will reuse these concepts with the object contracts from 13.02–04. The stage validation library and plugin-based task execution engine can also reuse narrow interfaces and tested implementation families. Advanced design patterns, plugin discovery, multiple inheritance, runtime internals and performance profiling remain in their designated modules. The next scheduled file is `../SC03-Properties-Descriptors-and-Attribute-Lookup/06-properties-and-computed-attributes.md`, which covers managed attributes and computed values. Preserve the curriculum numbering; 06 follows 08 in the provided generation prompt's sequence. Do not proceed in your learning until the relevant prerequisite and mastery gaps are addressed.
