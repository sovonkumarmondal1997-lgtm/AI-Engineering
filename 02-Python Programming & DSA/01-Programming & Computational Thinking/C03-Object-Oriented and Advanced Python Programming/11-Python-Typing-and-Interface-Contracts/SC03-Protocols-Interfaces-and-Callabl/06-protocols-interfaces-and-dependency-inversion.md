# 11.06 — Protocols, Interfaces and Dependency Inversion

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `11-Python-Typing-and-Interface-Contracts/`  
**Subcategory:** `SC03-Protocols-Interfaces-and-Callable-Contracts/`  
**File:** `06-protocols-interfaces-and-dependency-inversion.md`  
**Scheduled position:** C03 25/69 · M11 07/17  
**Baseline:** Python 3.13  
**Level:** First principles to practical interface engineering  
**Suggested study time:** 4–6 hours including the lab and independent verification; extend for remediation.

## 1. Purpose, prerequisites and learning outcomes

Suppose an inventory application needs to decide whether a product is available. Today the quantities are stored in a dictionary. Tomorrow they might come from a database. A test might supply quantities from a small deterministic fixture. Should the business rule know how all three sources work? Should it open a database connection, examine a dictionary, or know which storage vendor is installed? It only needs one operation: obtain the quantity of a product by its identifier.

This is the problem that software interfaces solve. A Python `Protocol` allows us to describe such an interface as a static type without requiring every implementation to inherit from a common class. Dependency inversion helps us decide **which component owns the abstraction and which components depend on it**. Injection helps us supply a chosen implementation to the component that needs it. These ideas are related but not interchangeable.

The lesson begins SC03. It uses M10's composition and polymorphism, M11.01–02's annotations and generics, and the variance reasoning from M11.11. It prepares the learner for protocol test doubles (M11.07), callable interfaces (M11.10), and the typed validation contracts module project. Detailed mocking, abstract base class mechanics, enterprise dependency-injection frameworks, packaging and full architecture patterns are deliberately deferred to their owning lessons.

### 1.1 Prerequisite and remediation map

| Topic owner | Required skill | Remediation if uncertain |
|---|---|---|
| C01 M02, M04 | Dictionaries, functions, parameter names, references, return values | Write a function that retrieves a value from a dictionary without changing it |
| C02 M06 | Explicit validation, exceptions, preserving failures | Distinguish a missing key from an invalid quantity |
| M10.05–07 | Composition, inheritance, duck typing, substitutability | Give two unrelated objects the same method; pass each to one caller |
| M10.08–09 | Structured state and ownership | Explain why copying a list may be shallow |
| M11.01 | Parameter, return and optional annotations | Annotate `get(sku: str) -> int` |
| M11.02, .05 | Legacy and modern generic syntax | Read `class Source[T]` and explain the meaning of `T` |
| M11.11 | Input/output variance and mutability | Explain why writable fields cannot generally be narrowed |
| M08/M09 basics | Isolated Python environment, checker setup and unit tests | Run one `unittest` case and record the version |

### 1.2 Admission diagnostic — no AI, no execution first

1. Explain the difference between an object's public method and its private-by-convention state.
2. Predict what happens when a function calls `.get("A")` on an object without a `get` attribute.
3. Explain why a callable accepting `object` can accept a string, but a callable accepting only `int` cannot satisfy a contract that promises to accept strings.
4. Explain why a function annotated to return `int` might return `"3"` at runtime.
5. Write two independent classes implementing a method called `read` returning a string. Explain why no inheritance is necessary to call both.

If you cannot answer, return to the owning lesson and repeat a small implementation. Do not repair gaps by inserting `Any` or a cast.

### 1.3 Learning method and outcomes

For each demonstration: predict its output, write it by hand, run it in isolation, trace the call, change one assumption, and explain the result without AI. D-numbered blocks are standalone; save each separately in a temporary workspace and use Python 3.13 without `-O`. Comments marked `Expected:` identify output or expected exception behavior, not execution evidence. Some blocks intentionally demonstrate a runtime-success/static-failure mismatch. Only the explicitly positive checker fixture and lab modules are expected to pass strict static checks; never merge the negative fixture into them.

By the end you should be able to define a minimal protocol; check implicit conformance at a call or assignment; reason about method signatures and read/write members; separate static shape from behavioral meaning; draw dependency direction before and after inversion; compose two implementations without changing a consumer; design an error contract and bounded test fixture; understand the limits of runtime protocol checks; and defend when an interface is unnecessary.

## 2. Software interfaces from first principles

### 2.1 A contract is a promise to a caller

An **interface** is the surface through which one component interacts with another. It includes available operations, accepted inputs, returned results and other externally observable behavior. It does not necessarily require an interface class. A plain Python function has an interface too. An **implementation** is the code that performs the promised work. A **client** or **consumer** is the code that uses the interface. A **provider** implements it. In this lesson a provider is a local object, not necessarily a network service or a vendor.

An interface contract includes two related dimensions:

| Dimension | Example for `get(sku: str) -> int` | How to verify |
|---|---|---|
| Static shape | Method called `get`, accepts `sku` as a string, returns an integer | Type checker |
| Input precondition | SKU is a nonempty uppercase identifier | Explicit validation and tests |
| Output postcondition | Exact built-in integer, nonnegative | Runtime implementation and tests |
| Error semantics | Unknown SKU raises a documented exception | Runtime tests |
| Side effects | Lookup does not mutate stock | State observations and code review |
| Operational assumptions | Local synchronous lookup, no hidden I/O in lab | Architecture review and integration tests when relevant |

A type declaration alone cannot express all these obligations. For example, `int` permits negative numbers and Python treats `bool` as an `int` subtype. Neither fact automatically matches the business meaning of a stock quantity. An interface without behavioral documentation can appear compatible while remaining unsafe to substitute.

### 2.2 The information-hiding boundary

Think of an interface like a socket on a device: the connector has a physical shape, but it also has electrical and operational requirements. A connector that fits is not proof that the device is suitable. In software the analogous distinction is between a compatible signature and correct behavior. The analogy is not a runtime security model.

```text
             public contract
Consumer -----------------------> Provider
    |                                  |
 decision rule                    internal representation
 needs quantity                   dictionary / sequence / other
```

The caller sees the operation, not how the provider stores data. Changing storage should not require a business-rule rewrite if the provider preserves every relevant contract. The abstraction is useful because the implementation is likely to vary or because the consumer can be tested independently.

### D01 — A function as an interface

```python
# D01
from collections.abc import Mapping


def quantity(records: Mapping[str, int], sku: str) -> int:
    return records[sku]


print(quantity({"A": 3}, "A"))
# Expected: 3
```

`Mapping[str, int]` describes an existing abstraction. `quantity` does not require the caller to construct a custom repository class. It accepts mapping implementations consistent with the operations it uses. The missing-key behavior comes from indexing the supplied mapping; the annotation does not define a nonnegative invariant. If you only need a simple mapping, use this rather than inventing a protocol that duplicates its API. This is our first design rule: abstract the real need, not every line of code.

### 2.3 Public behavior versus representation

If we change a dictionary to a list of pairs, the lookup implementation changes. If we also change a missing product from an error into a zero quantity, the *contract* changes. These are different kinds of refactoring. A caller may interpret zero stock as a known unavailable item and a missing SKU as a bad identifier. Silently merging those cases can cause reporting or purchasing errors. Decide and document the semantics before designing the interface.

## 3. Duck typing and structural subtyping

### 3.1 Runtime duck typing

Python typically evaluates attribute access when the operation is executed. A consumer may call `source.read()` without checking the concrete type. When a suitable method exists, the call can work; if the member is missing or its arguments are incompatible, the call fails at runtime. In ordinary duck typing, the language does not require an explicit relationship between the classes of two such objects.

### D02 — Two unrelated implementations

```python
# D02
class LocalSource:
    def read(self) -> str:
        return "local record"


class FixtureSource:
    def read(self) -> str:
        return "fixture record"


# Intentionally untyped parameter: illustrates runtime duck typing only.
def display(source):
    print(source.read())


display(LocalSource())
display(FixtureSource())
# Expected: local record
# Expected: fixture record
```

Trace the second call: the parameter `source` refers to a `FixtureSource` object; its `read` method is looked up and bound to that object; the method returns a string; `print` writes it. No conversion to `LocalSource` occurs. No shared base class declares the interface. The disadvantage of the untyped `display` function is that a checker has little information about what is required. The intended API is hidden inside the body.

### D03 — A missing operation fails at runtime

```python
# D03
class WrongSource:
    def write(self, value: str) -> None:
        print(value)


# Intentionally untyped duck-typing demonstration.
def read_record(source):
    return source.read()


try:
    read_record(WrongSource())
except AttributeError:
    print("missing read operation")
# Expected: missing read operation
```

Do not catch every `AttributeError` in production to determine interface conformance: a correctly named method can raise `AttributeError` internally, for an entirely different reason. Here the catch is only to make the demonstration predictable.

### 3.2 Nominal and structural reasoning

A nominal class relationship depends on declared type ancestry. Structural compatibility depends on supported members and assignable member types. M11.07 will compare these systems in more depth. For now, the important difference is that a protocol is an explicit static description of the required structure, not a requirement that implementations acquire a particular base class.

```text
Nominal relation (declared):      Structural relation (compatible members):
    Parent                              Readable { read() -> str }
      ^                                  ^                  ^
      | inheritance                     : compatible       : compatible
    Child                           LocalSource       FixtureSource
```

The dotted relations are static compatibility, not runtime inheritance. A class can satisfy several protocols because different consumers may need different subsets of its members. The same object can be used through different static views. Conversely, two objects with the same method names may not be compatible if signatures disagree.

## 4. The `Protocol` mechanism

### 4.1 Declaring an interface

Import `Protocol` from `typing` on the baseline. Define a class that includes `Protocol` in its bases. Declare the required methods with parameter and return annotations. An ellipsis (`...`) marks a method for which the protocol provides no useful implementation. It is a Python expression, not a new method body syntax. The checker interprets this declaration as a contract. Do not instantiate the protocol or rely on calling an ellipsis-only method. Runtime abstract-method enforcement for explicit subclasses is a separate concern.

### D04 — Roadmap example: typed availability

```python
# D04
from typing import Protocol


class Store(Protocol):
    def get(self, sku: str) -> int: ...


class MemoryStore:
    def get(self, sku: str) -> int:
        return 3


def available(store: Store, sku: str) -> bool:
    return store.get(sku) > 0


assert available(MemoryStore(), "A")
print(available(MemoryStore(), "A"))
# Expected: True
```

Here `MemoryStore` is only a simple illustration: it always returns three, so it does not implement a realistic unknown-SKU policy. The later lab adds that behavior. `Store` is the static type of the consumer's parameter. It means that every caller should provide a compatible implementation, not specifically a `MemoryStore`. The function body can access the `get` member because it is declared. It cannot assume a member such as `_records` or a concrete class's special administrative method. The return annotation is `bool` because the comparison evaluates to a boolean.

| Step | Static view | Runtime behavior |
|---:|---|---|
| 1 | `MemoryStore()` has type `MemoryStore` | Construct a regular Python instance |
| 2 | Passing the instance requires compatibility with `Store` | Bind the same object to the parameter `store` |
| 3 | `store.get` accepts `str` and returns `int` | Resolve and call the actual object's method |
| 4 | `int > 0` produces `bool` | Return `True` for three |

The checker verifies the annotated calls independently of runtime execution. There is no extra protocol wrapper around the object and no automatic dynamic dispatch table generated by this declaration. Normal Python method lookup performs the call. Descriptor implementation details belong to M13.

### D05 — Explicitly ask for a static conformance check

```python
# D05
from typing import Protocol


class Reader(Protocol):
    def read(self) -> str: ...


class Text:
    def read(self) -> str:
        return "ready"


source: Reader = Text()
print(source.read())
print(type(source).__name__)
# Expected: ready
# Expected: Text
```

An annotated assignment asks the checker to confirm that a `Text` instance can be used as `Reader`. It does not convert its object type or remove its attributes at runtime. Inference after assignment can differ among checkers; if you want to demonstrate the restricted consumer view, use a function parameter annotated as `Reader`. The object remains the same reference.

### D06 — The protocol itself is not a concrete implementation

```python
# D06
from typing import Protocol


class Reader(Protocol):
    def read(self) -> str: ...


try:
    Reader()  # Intentionally invalid static use.
except TypeError:
    print("protocol cannot be instantiated")
# Expected: protocol cannot be instantiated
```

The distinction from an ordinary class matters: a protocol is primarily a description of required members. This runtime instantiation failure does not mean that all annotations are enforced dynamically. We still need a checker for argument compatibility.

## 5. Method compatibility and implicit conformance

### 5.1 Call shape matters

A method implementation is compatible when callers using the protocol can make all promised calls and get compatible results. This includes parameter kinds, parameter names when keyword calls are permitted, defaults and types. Exact signature spelling is not necessary, but compatible calling behavior is. A protocol promising `get(self, sku: str) -> int` permits both `get("A")` and `get(sku="A")`. An implementation declaring `get(self, identifier: str)` cannot support the latter call. Use positional-only parameters (`/`) in a protocol only if that is genuinely your public API; do not rewrite the contract just to silence a diagnostic.

| Protocol requirement | Implementation shape | Static compatibility (assuming other members match) |
|---|---|---|
| `get(sku: str) -> int` | `get(sku: str) -> int` | Yes |
| Same | `get(sku: object) -> int` | Yes, accepts all strings |
| Same | `get(sku: int) -> int` | No, cannot accept arbitrary strings |
| Same | `get(sku: str) -> str` | No, result may be text |
| Same | `get(sku: str, *, region: str) -> int` | No, requires an extra argument |
| Same | `get(identifier: str) -> int` | No, promised keyword call fails |
| Same | `get(sku: str, *, region: str = "local") -> int` | Yes, extra optional argument |

The intuition comes from the previous lesson: method parameters are contravariant in the relevant compatibility relation (implementations cannot narrow what the caller is allowed to send); return values are covariant (an implementation can promise a more specific compatible result). Gradual typing has special assignability rules; the examples here use simple fully annotated types.

### D07 — A wider accepted input type

```python
# D07
from typing import Protocol


class TextSizer(Protocol):
    def size(self, value: str) -> int: ...


class GeneralSizer:
    def size(self, value: object) -> int:
        return len(str(value))


def measure(sizer: TextSizer) -> int:
    return sizer.size(value="cat")


print(measure(GeneralSizer()))
# Expected: 3
```

A caller of `TextSizer` only needs to send strings. `GeneralSizer` can accept those and more. This is static compatibility. If the contract also promised the number of UTF-8 bytes rather than the number of Unicode code points, the implementation would need different behavior for some strings. A broad input type does not guarantee the business rule.

### D08 — Return-type covariance

```python
# D08
from typing import Protocol


class Record:
    pass


class ImageRecord(Record):
    pass


class Source(Protocol):
    def load(self) -> Record: ...


class Images:
    def load(self) -> ImageRecord:
        return ImageRecord()


def consume(source: Source) -> Record:
    return source.load()


print(type(consume(Images())).__name__)
# Expected: ImageRecord
```

Every `ImageRecord` here is a `Record`; the consumer has no reason to demand exactly the base class. A provider producing a plain `Record` could not satisfy the reverse requirement to produce an `ImageRecord`. Use accurate types rather than forcing the most specific implementation type into the public API.

### D09 — Keyword names are part of the promise

```python
# D09
from typing import Protocol


class Store(Protocol):
    def get(self, sku: str) -> int: ...


class Renamed:
    def get(self, identifier: str) -> int:
        return 2


def quantity(store: Store) -> int:
    return store.get(sku="A")


try:
    quantity(Renamed())  # Deliberately static-invalid and runtime-invalid.
except TypeError:
    print("keyword not supported")
# Expected: keyword not supported
```

Do not infer compatibility merely from the fact that two methods have one parameter with type `str`. Keyword names and argument binding are observable parts of the interface. Use the protocol method definition to derive at least one positional and one keyword test.

### 5.2 What implicit conformance does not require

An implementing class may have unrelated extra methods and attributes; these do not usually harm compatibility. It need not import `Protocol`, declare inheritance, or register itself. It needs to fulfill every required member. A checker commonly checks this when the object is assigned to a protocol-typed location or supplied as an argument or return value. If no code asks for a particular protocol, there may be no reason for a checker to report a mismatch. Add real conformance sites in checker tests, not artificial casts. More on the diagnostic workflow in M11.08.

## 6. Protocol attributes, properties and narrow interfaces

### 6.1 Read/write members

A protocol may require instance attributes in addition to methods. A bare annotation such as `name: str` promises a readable **and writable** member. If a client can assign to that member, an implementation has to accept the allowed values. It is not just a guarantee of what can be read. Declare instance members in the class body; declaring a new required attribute only through assignment to `self` inside a method body is not the right way to define a protocol member.

### D10 — Required mutable attribute

```python
# D10
from typing import Protocol


class Named(Protocol):
    name: str


class Job:
    def __init__(self, name: str) -> None:
        self.name = name


def rename(target: Named, new_name: str) -> None:
    target.name = new_name


job = Job("old")
rename(job, "new")
print(job.name)
# Expected: new
```

Because the contract declares a writable string field, a read-only property that returns a string is not sufficient to implement it. If the caller merely needs to display the name, do not make mutability a requirement. A class-level declaration with a value may also provide a default through explicit inheritance, but a structurally compatible class does not inherit it. If the member is intended to be class-wide, `ClassVar` from M11.04 expresses that distinction; do not use an instance variable contract to promise shared class state.

### D11 — Read-only property interface

```python
# D11
from typing import Protocol


class Identified(Protocol):
    @property
    def name(self) -> str: ...


class Task:
    def __init__(self, name: str) -> None:
        self.name = name


def label(task: Identified) -> str:
    return task.name.upper()


job = Task("index")
print(label(job))
# Expected: INDEX
```

The consumer can read `name`, but its static interface does not authorize assignment. A concrete class may have a mutable field; it still provides the read operation. A different implementation can compute the name using a property. In either case the protocol is read-only *from this typed client*. It does not freeze the instance or stop another alias from mutating it. Choose a property here to express the required access, not to introduce an expensive hidden computation.

### D12 — Why writable attributes are invariant

```python
# D12
from typing import Protocol


class ObjectCell(Protocol):
    content: object


class IntCell:
    def __init__(self, value: int) -> None:
        self.content = value


def replace(cell: ObjectCell) -> None:
    cell.content = "text"


cell = IntCell(5)
replace(cell)  # Intentional static incompatibility; runtime does mutate.
print(cell.content)
# Expected: text
```

If the checker allowed this substitution, code expecting `cell.content` to remain an integer might perform integer arithmetic and fail. `object` is a broad type, not permission to write arbitrary objects into an integer-only field. A read-only property returning `object` would remove that problematic write from the interface. This is the same reasoning used for invariant `list[T]` in M11.11. Never use the runtime success of this demonstration as evidence that the static program is correct.

### 6.2 Interface segregation at lesson scope

Consumers should not be forced to know operations they do not use. For a stock reader, a write operation is unrelated. A separate updater can need both. This prevents accidental mutation at the static interface and lets a read-only store participate. It is not an authorization or sandboxing boundary; runtime permissions still need real controls.

### D13 — Split read and write requirements

```python
# D13
from typing import Protocol


class ReadStore(Protocol):
    def get(self, sku: str) -> int: ...


class WriteStore(Protocol):
    def put(self, sku: str, quantity: int) -> None: ...


class MutableStore(ReadStore, WriteStore, Protocol):
    pass


class Local:
    def __init__(self) -> None:
        self._data = {"A": 3}

    def get(self, sku: str) -> int:
        return self._data[sku]

    def put(self, sku: str, quantity: int) -> None:
        self._data[sku] = quantity


def show(store: ReadStore) -> int:
    return store.get("A")


def restock(store: MutableStore) -> None:
    store.put("A", store.get("A") + 2)


local = Local()
restock(local)
print(show(local))
# Expected: 5
```

`MutableStore` combines the requirements; retaining `Protocol` as a base declares a new protocol rather than merely creating a concrete subclass. This example is not a safe transaction for concurrent inventory updates. It has no quantity validation or atomic read-modify-write guarantee. Its only purpose is to demonstrate interface composition and static read/write surfaces. Later modules own transactional and concurrent update behavior.

## 7. Dependency inversion and dependency direction

### 7.1 The problem: direct construction in business logic

A high-level component implements policy: for example, decide whether a stock quantity is positive. A low-level component performs a mechanism: storing or retrieving quantities. When a high-level component imports and constructs a particular storage implementation internally, the policy is coupled to that implementation's identity and initialization details. This can be entirely reasonable for a tiny script. It becomes a maintenance issue if different implementations are needed or tests must avoid an expensive dependency.

### D14 — Direct dependence

```python
# D14
class LocalStore:
    def get(self, sku: str) -> int:
        return {"A": 4}[sku]


class Availability:
    def available(self, sku: str) -> bool:
        store = LocalStore()
        return store.get(sku) > 0


print(Availability().available("A"))
# Expected: True
```

The class above is correct for this small input, but construction is hidden inside the rule. A test wanting to use stock zero must change the storage logic, manipulate internal state, or patch construction. Neither is desirable as the default. It also constructs a fresh collaborator each time, which might become inappropriate if the mechanism becomes a persistent connection. There is no evidence yet of actual performance cost, so do not claim the pattern is always inefficient.

### 7.2 The principle: depend on abstractions

Dependency inversion changes source-level dependencies so the policy is written against the contract that describes what it needs, while mechanisms implement that contract. The low-level adapter may depend on domain types or explicitly import a contract; for structural conformance, it may not need to import the protocol at all. In either case the required *behavior* is determined at the consumer boundary. The principle does not mean reversing all runtime call directions or introducing a base class everywhere.

```text
BEFORE — source-level dependencies
    Availability policy ---> LocalStore implementation

AFTER — source-level design dependencies
    Availability policy ---> Store contract <... LocalStore conforms
                                         <... OtherStore conforms
    Composition root ------> policy and selected implementation

AFTER — runtime call
    Availability policy --get(sku)--> selected store object
```

Here `...` marks structural conformance; it may not be an actual import. A composition root is the small top-level place in which a program selects and connects concrete objects. It could simply be `main()` or a test function. No container, plugin framework or service locator is required.

### 7.3 Inversion versus injection versus composition

| Concept | Question answered | Example |
|---|---|---|
| Composition | Which objects collaborate? | Availability holds a store reference |
| Dependency inversion | What does the policy depend on? | A consumer-owned `Store` abstraction |
| Dependency injection | How does it get its collaborator? | Pass a store in the constructor |
| Protocol | How do we express and statically check the required interface? | `class Store(Protocol)` |

One can inject a concrete type without inverting the dependency, and one can write an interface while still hard-coding the selected implementation. A protocol used as a type annotation is not automatically dependency inversion; evaluate the actual imports, construction sites and ownership of the policy.

### D15 — Constructor injection and substitution

```python
# D15
from typing import Protocol


class Store(Protocol):
    def get(self, sku: str) -> int: ...


class LocalStore:
    def get(self, sku: str) -> int:
        return {"A": 4}[sku]


class EmptyStore:
    def get(self, sku: str) -> int:
        return 0  # Illustrative fixed implementation, not a full repository.


class Availability:
    def __init__(self, store: Store) -> None:
        self._store = store

    def available(self, sku: str) -> bool:
        return self._store.get(sku) > 0


print(Availability(LocalStore()).available("A"))
print(Availability(EmptyStore()).available("A"))
# Expected: True
# Expected: False
```

Now the consumer does not choose the implementation. The constructor receives an existing reference, stores it, and does not copy or own the provider's lifetime. If a store owns a connection, the code that acquires it must arrange cleanup; injection alone does not transfer that obligation. The function `available(store, sku)` from D04 is parameter injection instead of constructor injection. Use the function when no persistent service state is needed. The class is useful when several operations share the same collaborator; it is not required merely to demonstrate dependency inversion.

## 8. Behavioral contracts and safe substitutability

### 8.1 Define semantics before writing adapters

Suppose two independent implementations both have `get(sku: str) -> int`. The first returns zero for a known item with no stock. The second also returns zero when the item does not exist. Are they interchangeable? Only if the contract explicitly permits that policy. We must decide whether an unknown item and a known unavailable item mean the same thing. A sound consumer relies on the documented distinction and tests it with both implementations.

### D16 — A conforming shape with a broken invariant

```python
# D16
from typing import Protocol


class Store(Protocol):
    def get(self, sku: str) -> int: ...


class BrokenStore:
    def get(self, sku: str) -> int:
        return -4


def available(store: Store, sku: str) -> bool:
    quantity = store.get(sku)
    if type(quantity) is not int or quantity < 0:
        raise ValueError("invalid provider quantity")
    return quantity > 0


try:
    available(BrokenStore(), "A")
except ValueError:
    print("behavioral violation detected")
# Expected: behavioral violation detected
```

The signature matches and the returned negative value is an integer. A checker does not prove the quantity invariant. An explicit check at an integration boundary can detect the violation. In a trusted internal implementation, repeated validation might be unnecessary; define the trust boundary and the desired failure policy before deciding. Here the consumer checks the provider's result to teach the separation of type compatibility and semantic validity, not to prescribe validation at every call.

### 8.2 Exception contracts are part of behavior

Python function signatures do not declare checked exceptions. If the lookup raises a documented `UnknownSku` exception, a caller may handle it differently from `StoreUnavailable`. Do not write `except Exception: return False` merely to make tests pass: it would misrepresent infrastructure failure as an unavailable product. Raise explicit errors for invalid input, preserve backend failures or translate them at a deliberate adapter boundary, and record which errors a client can rely on. In distributed systems additional timeouts, consistency and retry semantics matter; those are not solved by protocols and are outside this lab.

### D17 — Failure is not a negative business result

```python
# D17
from typing import Protocol


class StoreUnavailable(RuntimeError):
    pass


class Store(Protocol):
    def get(self, sku: str) -> int: ...


class OfflineStore:
    def get(self, sku: str) -> int:
        raise StoreUnavailable("unavailable")


def available(store: Store, sku: str) -> bool:
    return store.get(sku) > 0


try:
    available(OfflineStore(), "A")
except StoreUnavailable:
    print("provider failed")
# Expected: provider failed
```

The provider's failure propagates through the consumer. The calling program can distinguish it from `False`. Returning a boolean can model a known product state, while an exception signals that the operation could not establish that state. Which policy is appropriate depends on the application; write it explicitly.

## 9. Generic and reusable protocol design

### 9.1 Preserve type relationships when necessary

A protocol can describe a reusable interface rather than just a single concrete return type. Previous lessons taught `TypeVar` and variance. Here a generic source produces a `T`, so the type information can flow through the caller. A consumer that accepts a generic value similarly can be contravariant in its input. If the abstraction reads and writes the same parameter type, expect invariance. Do not add generics to a single-domain store without a real relationship to preserve.

### D18 — Generic reader with legacy syntax

```python
# D18
from typing import Protocol, TypeVar

T_co = TypeVar("T_co", covariant=True)
T = TypeVar("T")


class Source(Protocol[T_co]):
    def read(self) -> T_co: ...


class TextSource:
    def read(self) -> str:
        return "example"


def retrieve(source: Source[T]) -> T:
    return source.read()


text: str = retrieve(TextSource())
print(text.upper())
# Expected: EXAMPLE
```

The class type parameter describes the value produced by the source. The function type parameter connects the argument and result types. The checker can infer `str` from `TextSource`; this is an expected inference, not a runtime inspection. The covariance declaration is appropriate because the class only produces values. If you add a method accepting `T_co`, revisit variance rather than using suppression. `TypeVar` is not an ordinary runtime value passed as an extra argument.

### D19 — Modern generic protocol and input consumer

```python
# D19
from typing import Protocol


class Sink[T](Protocol):
    def write(self, value: T) -> None: ...


class Collector:
    def __init__(self) -> None:
        self.values: list[object] = []

    def write(self, value: object) -> None:
        self.values.append(value)


def emit(sink: Sink[str]) -> None:
    sink.write("ready")


collector = Collector()
emit(collector)
print(collector.values)
# Expected: ['ready']
```

Modern type-parameter syntax introduced in Python 3.12 lets the checker infer variance from usage. Here `Sink` only consumes `T`; a sink accepting objects is suitable for a client emitting strings. This is a static relationship; `Collector` is an ordinary runtime object. The old equivalent is a `TypeVar` declared with `contravariant=True` and used in `Protocol[T_contra]`. Do not combine the modern type-parameter list with `Protocol[T]` or `Generic[T]` in the same declaration. Both syntaxes represent the same intent at the baseline; choose according to minimum supported versions and checker support.

### 9.2 Decide the smallest useful abstraction

Start from the consumer's actual needs. A method-only interface can be easier to substitute than one exposing mutable data. A single operation might be better represented by a callable, particularly if implementations have no relevant state (M11.10 will teach the richer callable shapes). When an existing `Mapping`, `Iterable`, or other standard contract matches, reuse it rather than reimplementing it. If two clients need different operations, consider two narrow protocols rather than a giant one. Balance the overhead of naming and maintaining interfaces against their real variation and testability needs.

## 10. Runtime protocol-checking limitations and version compatibility

### 10.1 Static protocols are not runtime validators

Normally a protocol type is not intended as the second argument of `isinstance` or `issubclass`. The standard library provides `@runtime_checkable` as an opt-in limited structural check. It is a runtime feature, not necessary for static conformance. Such a check looks for required members, not their complete types, signatures or behavior. Do not use it as a schema validator, authorization check, or proof of correctness. Even the presence of a suitably named method does not guarantee that an operation will succeed. Subscripted generic protocols cannot be used in an `isinstance` check; `issubclass` is restricted to method-only runtime protocols rather than protocols requiring data attributes.

### D20 — Non-decorated protocol check

```python
# D20
from typing import Protocol


class Reader(Protocol):
    def read(self) -> str: ...


class Local:
    def read(self) -> str:
        return "ready"


try:
    isinstance(Local(), Reader)  # Intentional invalid static/runtime use.
except TypeError:
    print("runtime checking not enabled")
# Expected: runtime checking not enabled
```

This behavior is independent of whether `Local` statically conforms to `Reader`. It can conform even if runtime checking is not enabled.

### D21 — A runtime check that accepts an incompatible signature

```python
# D21
from typing import Protocol, runtime_checkable


@runtime_checkable
class Reader(Protocol):
    def read(self) -> str: ...


class Wrong:
    def read(self, count: int) -> int:
        return count


# Runtime experiment: use an object-typed parameter to avoid relying on
# a checker's static handling of this known-incompatible concrete class.
def looks_like_reader(value: object) -> bool:
    return isinstance(value, Reader)


wrong = Wrong()
print(looks_like_reader(wrong))
try:
    wrong.read()  # Intentionally missing required argument.
except TypeError:
    print("presence was not signature compatibility")
# Expected: True
# Expected: presence was not signature compatibility
```

`Wrong` has a method with the required name, but callers of `Reader` should not need to supply `count`, and the promised return type is different. Runtime presence checking can succeed even when structural static compatibility fails. Some checkers also reject unsafe narrowing situations involving known incompatible types; do not rely on a runtime protocol test as a substitute for correct static design. M11.07 will cover runtime-checkable protocol subtleties and test doubles in greater depth.

### 10.2 Explicit implementation awareness

An implementation may explicitly inherit a protocol to declare intent or reuse a real default method body. This is ordinary inheritance and can introduce coupling. `@abstractmethod` can make a required method abstract at runtime for explicit subclasses, but it does not inspect unrelated classes. Static and runtime abstractness are not identical in all cases; an ellipsis-only method by itself is not a general runtime enforcement mechanism. Prefer implicit conformance for the lab. The next file and M13.08 cover abstract base classes and nominal comparison in depth.

### D22 — Explicit versus implicit default behavior

```python
# D22
from typing import Protocol


class Named(Protocol):
    def name(self) -> str: ...

    def label(self) -> str:
        return self.name().upper()


class Explicit(Named):
    def name(self) -> str:
        return "alpha"


class Implicit:
    def name(self) -> str:
        return "beta"

    def label(self) -> str:
        return self.name().upper()


def render(item: Named) -> str:
    return item.label()


print(render(Explicit()))
print(render(Implicit()))
# Expected: ALPHA
# Expected: BETA
```

`Explicit` inherits the real `label` implementation. `Implicit` has no such inheritance; it must supply `label` itself because the protocol includes it as a required member. Extra default methods expand the interface. Do not assume an implicitly compatible implementation receives protocol methods for free.

### 10.3 Version baseline and tooling

| Feature | Standard Python availability / behavior | Recommendation |
|---|---|---|
| `typing.Protocol`, `runtime_checkable` | 3.8+ | Import from `typing` at the 3.13 baseline |
| Built-in collection generics | 3.9+ in normal runtime expressions | Use current syntax at baseline; review old target compatibility |
| `X \| Y` union expressions | 3.10+ in normal runtime use | Keep consistent with M11.01 |
| Modern `class Source[T](Protocol)` | 3.12+ syntax | Legacy `TypeVar` if older parsers must support the file |
| Runtime-checkable member lookup | Changed in 3.12 to static attribute lookup; required member set fixed at protocol creation for runtime checking | Do not generalize results to all Python versions |
| `typing_extensions` | Third-party backport; supported interpreters/features depend on version | Verify a compatible version if supporting an older interpreter; not required here |
| mypy or Pyright | Third-party static checker | Pin a compatible version, configure target 3.13, record diagnostics; one checker is sufficient for this lab |

Do not use `from __future__ import annotations` expecting it to make a Python 3.11 interpreter parse PEP 695 class syntax. A backport of an API cannot backport parser syntax. Use a supported Python 3.13 patch release. The lab uses no third-party runtime dependencies; the checker is a development dependency only. The curriculum's historical mypy pin is retained for reproducibility in section 12, not a recommendation that it is the newest or most secure release.

## 11. Guided practical lab G01 — Protocol-based inventory availability

### 11.1 Brief and objective

**Associated lesson:** M11.06. **Difficulty:** Intermediate (first interface boundary). **Prerequisites:** sections 1–10, M10 composition, M06 validation and basic M09 tests. **Tools:** Python 3.13, standard-library `typing`, `unittest`; optional isolated mypy installation for the required static evidence. **Time:** approximately 75–120 minutes for the guided implementation and tests, plus independent variations.

A stock service must answer whether a known SKU has stock. The rule must work unchanged when one implementation uses a dictionary and another uses immutable pairs. A failing provider must not turn a failure into a negative business result. Build a consumer-owned interface, two real local implementations, a consumer service and a minimal composition point. Use synthetic data only. This is not a complete inventory system, CLI, database, HTTP endpoint or module capstone.

### 11.2 Functional and behavioral requirements

| ID | Contract | Observable expectation |
|---|---|---|
| P01 | `Store.get(sku: str) -> int` | Accept positional and `sku=` keyword calls; no required extra arguments |
| P02 | Valid SKU | Exact built-in string, length 1–32, ASCII uppercase letters, decimal digits or hyphen; no normalization |
| P03 | Valid quantity | Exact built-in integer (not `bool` or subclasses), 0–1,000,000 inclusive |
| P04 | Known SKU | Return its quantity; zero is a valid known quantity |
| P05 | Unknown valid SKU | Raise `UnknownSku`, not return zero |
| P06 | Invalid caller SKU | Raise `ValueError` before looking up or invoking the selected provider |
| P07 | Initial entries | At most 1,000 entries; duplicate SKUs and invalid entries rejected; empty list allowed |
| P08 | Snapshot ownership | Subsequent changes to caller's list do not alter a constructed store; stored keys and values are immutable built-ins |
| P09 | Availability | `True` iff the known quantity is strictly greater than zero |
| P10 | Provider contract violation | Invalid returned quantity raises `ContractViolation` at service boundary |
| P11 | Provider failure | `UnknownSku` and `StoreUnavailable` propagate; no blanket catch and false result |
| P12 | Dependency direction | Consumer imports contract and rules only; no dependency on concrete adapters; composition chooses provider |
| P13 | Lookup behavior | No mutation of the snapshot; repeat lookup gives the same value under stated assumptions |

**Input and output examples:** `[('A', 3), ('B', 0)]` is a fixture list. Query `A` yields `3` and availability `True`; query `B` yields `0` and `False`; `C` raises `UnknownSku`; `a` raises `ValueError`. A provider returning `True` is statically compatible with an `int` return annotation but violates P03. An unavailable provider raises a distinct exception. These are independent expected outcomes, not computed from the implementation under test.

**Scope and assumptions:** one process, no concurrent mutation during initial copying, trusted local Python objects and code, no external storage, no credentials or personal data. The fixture is typed `list[tuple[str, int]]`; the caller is expected to supply that structure. Constructors check relevant domain values but are not general parsers of arbitrary malformed or hostile nested objects. The service validates its input and provider output in the stated domain; it does not sandbox the provider, enforce latency, enforce access control, or prove all behavior. The quantity and record limits are teaching constraints, not universal production requirements.

### 11.3 Object relationships and source-level structure

Create the following files **only inside a disposable exercise directory outside the official curriculum tree**. These are local learning artifacts, not additions to the supplied project tree. Each named block below is complete. Do not put demonstration blocks or negative checker files into the normal passing test discovery path.

```text
protocol_exercise/                  (temporary workspace)
    contracts.py                    (policy-facing API and shared errors)
    service.py                      (availability policy)
    stores.py                       (two local storage mechanisms)
    main.py                         (composition)
    test_inventory.py               (independent runtime oracles)
    typing_positive.py              (strict passing target)
    typing_negative.py              (intentionally failing target; do not execute)
```

```text
source dependencies:
 main.py ---> stores.py -------> contracts.py
       |                             ^
       +----> service.py ------------+

runtime relationships:
 AvailabilityService instance
       _store ----------------> MemoryStore instance ---> snapshot dict
                            OR PairStore instance -----> snapshot tuple
```

The arrows in the first drawing are source import dependencies, not a required runtime inheritance chain. `contracts.py` contains the minimal domain interface and validation rules shared by policy and adapters. The adapter classes have no `Store` base and do not need to import the protocol itself. Their class-level signature compatibility is checked at the composition site and positive fixture. Neither store exposes write methods. No explicit resource cleanup is needed for these in-memory objects. The caller owns the selected collaborator and its lifetime.

### 11.4 Step 1 — Define the domain contract

Save as `contracts.py`. Write the protocol before the provider code, based on what the policy needs. Choose exception names that communicate what failed. Keep input validation separate from the lookup abstraction so a malformed SKU is rejected before any provider side effect.

```python
# G01 contracts.py
from typing import Protocol

MAX_ROWS = 1_000
MAX_QUANTITY = 1_000_000


class UnknownSku(LookupError):
    """A valid SKU is absent from the selected snapshot."""


class StoreUnavailable(RuntimeError):
    """The provider could not perform the lookup."""


class ContractViolation(RuntimeError):
    """A provider produced a value outside the promised quantity domain."""


class Store(Protocol):
    def get(self, sku: str) -> int:
        """Read a known quantity; raise UnknownSku if absent."""
        ...


def validate_sku(sku: str) -> None:
    if type(sku) is not str or not 1 <= len(sku) <= 32:
        raise ValueError("invalid SKU")
    if not all(ch in "ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-" for ch in sku):
        raise ValueError("invalid SKU")


def validate_quantity(quantity: int) -> None:
    if type(quantity) is not int or not 0 <= quantity <= MAX_QUANTITY:
        raise ValueError("invalid quantity")
```

Walkthrough: `Protocol` describes the callable member; the body is a declaration, not an implementation. `validate_sku` checks the exact type before length and contents; the `or` short-circuit prevents accidental use of string operations on an incorrectly typed input. The second condition uses an explicit permitted alphabet, so characters that merely look similar to ASCII are not accepted. `validate_quantity` deliberately excludes boolean values despite the language's subtype relation. Both functions return `None` when no validation error occurs. Exception class definitions carry meaning through their names and docstrings. Python does not infer these exception obligations from the `get` signature. P02–P11 provide the behavioral part of the API.

### 11.5 Step 2 — Implement two local adapters

Save as `stores.py`. Use a shared validation function to avoid divergent input policies. `MemoryStore` keeps a private-by-convention dictionary and `PairStore` stores a tuple of pairs. Both own new outer containers; the exact built-in `str` and `int` values do not require deep copying. `PairStore` performs a different lookup algorithm and does not call `MemoryStore.get`.

```python
# G01 stores.py
from contracts import MAX_ROWS, UnknownSku, validate_quantity, validate_sku


def checked_entries(entries: list[tuple[str, int]]) -> dict[str, int]:
    if len(entries) > MAX_ROWS:
        raise ValueError("too many entries")
    result: dict[str, int] = {}
    for sku, quantity in entries:
        validate_sku(sku)
        validate_quantity(quantity)
        if sku in result:
            raise ValueError("duplicate SKU")
        result[sku] = quantity
    return result


class MemoryStore:
    def __init__(self, entries: list[tuple[str, int]]) -> None:
        self._records = checked_entries(entries)

    def get(self, sku: str) -> int:
        validate_sku(sku)
        if sku not in self._records:
            raise UnknownSku("unknown SKU")
        return self._records[sku]


class PairStore:
    def __init__(self, entries: list[tuple[str, int]]) -> None:
        self._pairs = tuple(checked_entries(entries).items())

    def get(self, sku: str) -> int:
        validate_sku(sku)
        for key, quantity in self._pairs:
            if key == sku:
                return quantity
        raise UnknownSku("unknown SKU")
```

For `MemoryStore`, after validation the dictionary records the quantity under each unique key. `PairStore` transforms a validated dictionary into an immutable outer sequence of pairs, then scans that sequence for the key. Both adapters raise the same exception for a valid but missing key. Notice that the snapshot representation is not in the protocol: the caller cannot assume a dictionary or a tuple. This is a simple implementation/contract separation. A real repository could have different error handling at an I/O boundary, but would need to honor the promised observable behavior.

Trace initial entries `[('A', 3), ('B', 0)]`: after the first iteration `result == {'A': 3}`; after the second `result == {'A': 3, 'B': 0}`. Attempting to add a second `A` would raise before creating a usable store. The constructor does not mutate the input list. A client changing that list after construction does not rewrite either snapshot. `_records` and `_pairs` are non-public by convention; no security mechanism prevents a caller with a concrete reference from tampering with them.

### 11.6 Step 3 — Implement the policy against the abstraction

Save as `service.py`. The availability function is the simplest form of parameter injection. The class form composes a store with a service that can be reused for multiple calls. Neither needs to know which adapter is selected. Both use the same business rule.

```python
# G01 service.py
from contracts import ContractViolation, Store, validate_quantity, validate_sku


def available(store: Store, sku: str) -> bool:
    validate_sku(sku)
    quantity = store.get(sku)
    try:
        validate_quantity(quantity)
    except ValueError as exc:
        raise ContractViolation("provider returned invalid quantity") from exc
    return quantity > 0


class AvailabilityService:
    def __init__(self, store: Store) -> None:
        self._store = store

    def available(self, sku: str) -> bool:
        return available(self._store, sku)
```

The first validation call rejects invalid input without consulting the provider. The provider lookup is **outside** the `try` around the output check. This keeps failures raised by the provider distinct from a violation of the returned quantity domain. If a provider returns `-1`, the validation error is translated to `ContractViolation` with exception chaining; if the provider raises `StoreUnavailable`, it propagates. The comparison `quantity > 0` is the business decision; do not allow an invalid value to reach it. No `isinstance(store, Store)` check is necessary for the static interface, and a runtime-checkable protocol would not enforce these semantics anyway.

### 11.7 Step 4 — Compose concrete objects outside the policy

Save as `main.py`. The caller chooses each adapter and injects it. The assignment to the typed `stores` list supplies a concrete checker conformance site.

```python
# G01 main.py
from contracts import Store, UnknownSku
from service import AvailabilityService
from stores import MemoryStore, PairStore


def main() -> None:
    entries = [("A", 3), ("B", 0)]
    stores: list[Store] = [MemoryStore(entries), PairStore(entries)]
    for store in stores:
        service = AvailabilityService(store)
        print(type(store).__name__, service.available("A"), service.available("B"))
        try:
            service.available("C")
        except UnknownSku:
            print("unknown SKU")


if __name__ == "__main__":
    main()
```

Run `python main.py` in the exercise workspace. Expected output:

```text
MemoryStore True False
unknown SKU
PairStore True False
unknown SKU
```

The use of `type(store).__name__` in the demo is only for displaying which adapter is selected; the policy must not branch on the concrete class. To trace the `PairStore` query for `B`: the service validates `B`, calls `get`, which checks `A` then `B` and returns zero; the service validates zero and returns `False`. For `C`, both implementations raise a domain error and the composition point prints the documented outcome. This trace demonstrates behavior; it does not prove static conformance until the checker runs.

### 11.8 Step 5 — Independent contract tests shared across providers

Save as `test_inventory.py`. A test uses the same behavioral cases against each adapter. This is an introductory reusable contract test pattern, not a replacement for integration testing against a future database. An offline provider and deliberately invalid provider are local examples of substitute objects; detailed test-double taxonomy and mocking are deferred to M11.07 and later testing modules. Keep the tests independent of implementation internals.

```python
# G01 test_inventory.py
import unittest

from contracts import ContractViolation, Store, StoreUnavailable, UnknownSku
from service import AvailabilityService, available
from stores import MemoryStore, PairStore


class InvalidProvider:
    def __init__(self, result: int) -> None:
        self._result = result

    def get(self, sku: str) -> int:
        return self._result


class OfflineProvider:
    def get(self, sku: str) -> int:
        raise StoreUnavailable("offline")


class ObservedProvider:
    def __init__(self) -> None:
        self.calls: list[str] = []

    def get(self, sku: str) -> int:
        self.calls.append(sku)
        return 2


class InventoryTests(unittest.TestCase):
    def providers(self) -> list[Store]:
        return [MemoryStore([("A", 3), ("B", 0)]),
                PairStore([("A", 3), ("B", 0)])]

    def test_known_positive(self) -> None:
        for store in self.providers():
            with self.subTest(store=type(store).__name__):
                self.assertEqual(store.get("A"), 3)
                self.assertTrue(available(store, "A"))

    def test_zero_is_known(self) -> None:
        for store in self.providers():
            with self.subTest(store=type(store).__name__):
                self.assertEqual(store.get(sku="B"), 0)
                self.assertFalse(available(store, "B"))

    def test_missing_sku(self) -> None:
        for store in self.providers():
            with self.subTest(store=type(store).__name__):
                with self.assertRaises(UnknownSku):
                    store.get("C")
                with self.assertRaises(UnknownSku):
                    available(store, "C")

    def test_invalid_sku_before_provider_call(self) -> None:
        store = ObservedProvider()
        for sku in ("", "lower", "A B", "Ａ", "A" * 33):
            with self.subTest(sku=sku):
                with self.assertRaises(ValueError):
                    available(store, sku)
        self.assertEqual(store.calls, [])

    def test_adapters_reject_invalid_sku(self) -> None:
        for store in self.providers():
            with self.subTest(store=type(store).__name__):
                with self.assertRaises(ValueError):
                    store.get("a")

    def test_duplicate_rejected(self) -> None:
        for factory in (MemoryStore, PairStore):
            with self.subTest(factory=factory.__name__):
                with self.assertRaises(ValueError):
                    factory([("A", 1), ("A", 2)])

    def test_invalid_initial_quantity(self) -> None:
        for factory in (MemoryStore, PairStore):
            for qty in (-1, True, 1_000_001):
                with self.subTest(factory=factory.__name__, qty=qty):
                    with self.assertRaises(ValueError):
                        factory([("A", qty)])

    def test_invalid_initial_key(self) -> None:
        for factory in (MemoryStore, PairStore):
            with self.subTest(factory=factory.__name__):
                with self.assertRaises(ValueError):
                    factory([("a", 1)])

    def test_snapshot_independent_of_input(self) -> None:
        for factory in (MemoryStore, PairStore):
            with self.subTest(factory=factory.__name__):
                entries = [("A", 3)]
                store = factory(entries)
                entries[0] = ("A", 0)
                entries.append(("B", 1))
                self.assertEqual(store.get("A"), 3)
                with self.assertRaises(UnknownSku):
                    store.get("B")

    def test_empty_snapshot(self) -> None:
        for factory in (MemoryStore, PairStore):
            with self.subTest(factory=factory.__name__):
                with self.assertRaises(UnknownSku):
                    factory([]).get("A")

    def test_boundary_limits(self) -> None:
        entries = [(f"S{i}", 1_000_000) for i in range(1_000)]
        for factory in (MemoryStore, PairStore):
            with self.subTest(factory=factory.__name__):
                self.assertEqual(factory(entries).get("S999"), 1_000_000)
                self.assertEqual(factory([("A" * 32, 1)]).get("A" * 32), 1)
                with self.assertRaises(ValueError):
                    factory(entries + [("LAST", 0)])

    def test_invalid_provider_quantity(self) -> None:
        for value in (-1, True, 1_000_001):
            with self.subTest(value=value):
                with self.assertRaises(ContractViolation) as caught:
                    available(InvalidProvider(value), "A")
                self.assertIsInstance(caught.exception.__cause__, ValueError)

    def test_provider_failure_propagates(self) -> None:
        with self.assertRaises(StoreUnavailable):
            available(OfflineProvider(), "A")

    def test_service_uses_injected_reference(self) -> None:
        store = ObservedProvider()
        service = AvailabilityService(store)
        self.assertTrue(service.available("A"))
        self.assertTrue(service.available("B"))
        self.assertEqual(store.calls, ["A", "B"])

    def test_repeated_lookup_and_isolation(self) -> None:
        for store in self.providers():
            with self.subTest(store=type(store).__name__):
                self.assertEqual(store.get("A"), 3)
                self.assertEqual(store.get("B"), 0)
                self.assertEqual(store.get("A"), 3)
        self.assertEqual(MemoryStore([("A", 5)]).get("A"), 5)
        self.assertEqual(MemoryStore([("A", 3)]).get("A"), 3)


if __name__ == "__main__":
    unittest.main()
```

Expected: all 15 named test methods pass. The loops contain multiple subtests; count them as cases within their method, not as extra named tests. `test_invalid_provider_quantity` deliberately uses values that type-check as integers, but that violate the policy. This is why runtime tests must exist separately from the checker. `test_service_uses_injected_reference` verifies which object receives the calls without reading `_store`. If the implementation secretly created a new store, this test would detect the missing observations.

### 11.9 Trace, variation and resource analysis

Before changing any code, draw the object graph for two `AvailabilityService` instances sharing one `MemoryStore`. Are they sharing data or copying it? What if they use different stores? Predict how the current tests would detect accidentally shared class-level state. Run the original test suite, add a holdout test for a maximum-length SKU containing a hyphen, then replace the dictionary adapter with another compatible implementation independently (do not edit `available`). Compare exact outputs and error types.

Assuming `n` entries of SKU length at most `L`, validation scans at most `L` characters per key; construction uses expected `O(nL)` time and `O(n)` container storage, excluding the existing immutable key/value objects and their bytes. With `L <= 32` fixed, this is expected linear construction time in `n`. Dictionary lookup has expected constant table access count under typical hashing assumptions, not a strict worst-case guarantee; hashing/equality may depend on key length. The tuple implementation performs up to `n` comparisons, at most `O(nL)` time, but no extra lookup index. Both validate the SKU in `O(L)`. `PairStore` temporarily builds a dictionary and then creates a tuple, so peak storage includes both; asymptotically `O(n)` additional storage. `available` adds constant bookkeeping and result checks under these bounded values, besides the provider's cost. It performs no retry, no caching and no batching. No measured latency or memory superiority is claimed. Evaluate actual workloads before replacing simple structures; a `Protocol` does not make an operation faster.

Security and cleanup: work offline with synthetic entries, use a local temporary directory, do not install arbitrary code from provider payloads, do not log secrets in exceptions. If the caller supplies arbitrary Python objects, the typed container assumption is not a security guarantee. The private names are conventions; immutable snapshot refers only to the owned representation and declared API, not resistance to hostile reassignment. Dispose of temporary exercise files and the virtual environment after saving evidence; do not delete the official curriculum directory. No files, sockets, processes or remote accounts are opened by the lab implementation.

## 12. Independent static and runtime verification

### 12.1 Reproducible environment

Use the M08 setup workflow. In a fresh exercise directory create and activate a virtual environment using the appropriate command for your operating system:

```bash
python --version
python -m venv .venv
# POSIX shell:
source .venv/bin/activate
# Windows PowerShell alternative (run instead of the POSIX command):
# .\.venv\Scripts\Activate.ps1
python -m pip --version
python main.py
python -m unittest -v test_inventory
```

If permitted to install development dependencies, use the approved package index and the historical curriculum pin:

```bash
python -m pip install mypy==1.15.0
python -m mypy --version
python -m pip freeze
```

Record the actual Python version, OS, checker version, configuration and command exit status. A pin does not guarantee current security or availability; use organizational policy for dependency resolution. If an approved supported newer checker is chosen instead, record the change and verify all fixtures anew. Never treat an installation failure as a checker pass. Runtime verification can proceed without a checker but the static requirement stays outstanding.

### 12.2 Positive fixture — `typing_positive.py`

Save this separately. `assert_type` asks the checker to confirm an inferred type. At runtime the function returns its argument and does not enforce type equality. This is a static oracle only when a checker actually executes. The positive fixture also runs as a normal Python script to confirm that its imported code is callable; those are different checks.

```python
# G01 typing_positive.py
from typing import Protocol, TypeVar, assert_type

from contracts import Store
from service import AvailabilityService, available
from stores import MemoryStore, PairStore


class BroadStore:
    def get(self, sku: object) -> int:
        return 2


class NamedView(Protocol):
    @property
    def name(self) -> str: ...


class NamedTask:
    def __init__(self, name: str) -> None:
        self.name = name


T_co = TypeVar("T_co", covariant=True)
T = TypeVar("T")


class Source(Protocol[T_co]):
    def read(self) -> T_co: ...


class TextSource:
    def read(self) -> str:
        return "ready"


def retrieve(source: Source[T]) -> T:
    return source.read()


def inspect_name(view: NamedView) -> str:
    return view.name


class Sink[TValue](Protocol):
    def write(self, value: TValue) -> None: ...


class Collector:
    def write(self, value: object) -> None:
        pass


def emit(sink: Sink[str]) -> None:
    sink.write("A")


def verify() -> None:
    stores: list[Store] = [MemoryStore([("A", 1)]), PairStore([("A", 1)]), BroadStore()]
    for store in stores:
        assert_type(store.get(sku="A"), int)
        assert_type(available(store, "A"), bool)
        assert_type(AvailabilityService(store).available("A"), bool)
    assert_type(inspect_name(NamedTask("ready")), str)
    assert_type(retrieve(TextSource()), str)
    emit(Collector())


if __name__ == "__main__":
    verify()
```

`BroadStore` is for signature verification only; it is not a complete implementation of G01's missing-SKU contract. The `stores` variable and the function call to `emit` exercise conformance; the `retrieve` example tests preservation of the generic return relationship. The fixture is not a substitute for the runtime tests in section 11. The expected outcome is a successful checker run with exit code 0 and no unexpected diagnostics. Execute:

```bash
python typing_positive.py
python -m mypy --strict --python-version 3.13 contracts.py service.py stores.py main.py test_inventory.py typing_positive.py
```

### 12.3 Intended negative checker fixture — `typing_negative.py`

Save this file but **do not execute it with Python**. It intentionally contains incorrect static assumptions and runtime operations. Each N-numbered line is expected to be rejected for the stated reason. Use it separately from the positive target, so a failure in one category cannot mask another.

```python
# G01 typing_negative.py — checker only; do not execute
from typing import Protocol, TypeVar

from contracts import Store
from service import available
from stores import MemoryStore


class Missing:
    pass


class WrongReturn:
    def get(self, sku: str) -> str:
        return "1"


class NarrowInput:
    def get(self, sku: int) -> int:
        return sku


class ExtraRequired:
    def get(self, sku: str, *, region: str) -> int:
        return 1


class Renamed:
    def get(self, identifier: str) -> int:
        return 1


class ObjectCell(Protocol):
    content: object


class IntCell:
    def __init__(self) -> None:
        self.content: int = 2


def write_cell(cell: ObjectCell) -> None:
    cell.content = "new"


class WritableName(Protocol):
    name: str


class ReadOnlyName:
    @property
    def name(self) -> str:
        return "ready"


def rename(value: WritableName) -> None:
    value.name = "new"


class NamedView(Protocol):
    @property
    def name(self) -> str: ...


def wrong_write(view: NamedView) -> None:
    view.name = "new"  # N08: read-only protocol view


def wrong_operation(store: Store) -> None:
    store.put("A", 1)  # N09: not part of the required interface


T_co = TypeVar("T_co", covariant=True)


class Source(Protocol[T_co]):
    def read(self) -> T_co: ...


class TextSource:
    def read(self) -> str:
        return "text"


def consume_ints(source: Source[int]) -> None:
    pass


def invalid_examples() -> None:
    available(Missing(), "A")  # N01: required member absent
    available(WrongReturn(), "A")  # N02: str return is incompatible
    available(NarrowInput(), "A")  # N03: parameter cannot accept str
    available(ExtraRequired(), "A")  # N04: extra required parameter
    available(Renamed(), "A")  # N05: keyword sku not supported
    write_cell(IntCell())  # N06: mutable attribute invariance
    rename(ReadOnlyName())  # N07: writable member is required
    consume_ints(TextSource())  # N10: generic producer result mismatch
    Store()  # N11: protocol instantiation
    isinstance(MemoryStore([]), Store)  # N12: no runtime_checkable decorator
```

Run separately:

```bash
python -m mypy --strict --python-version 3.13 typing_negative.py
```

**Expected diagnostics by contract:** N01–N05 incompatible argument due to missing or incompatible protocol method; N06 incompatible writable member type; N07 incompatible writable versus read-only member; N08 assignment to read-only property; N09 unknown attribute on protocol; N10 generic result mismatch; N11 cannot instantiate protocol; N12 runtime checks require a runtime-checkable protocol. Wording and error codes can vary by checker version. A nonzero exit code alone is insufficient. Inspect each marked line and its explanatory notes, ensure imports succeed, and ensure no unrelated errors. For isolation, temporarily copy one N-case and the definitions needed for it to a fresh file, run that single case, record its result, then discard the copy. Do not suppress diagnostics with broad `# type: ignore`, casts or `Any` merely to make the passing target green. For positive fixtures use the real implementations and assignments, not dummy casts pretending to be instances.

### 12.4 Controlled defects — tests must demonstrate sensitivity

After passing the original runtime suite, introduce exactly one change at a time in the temporary lab, predict the failing test, run the targeted test and then the full suite if feasible. Save the observed diagnostic. Restore the original source and rerun. These are deliberate local experiments, not modifications to the curriculum file or a production system.

| Defect | Temporary change | Expected detection |
|---|---|---|
| M01 | In `MemoryStore.get`, replace the absent-key `raise UnknownSku(...)` with `return 0` | `test_missing_sku` fails; unknown and zero were merged |
| M02 | In `available`, change `return quantity > 0` to `return quantity >= 0` | `test_zero_is_known` fails |
| M03 | In `validate_quantity`, replace `type(quantity) is not int` with `not isinstance(quantity, int)` | `test_invalid_initial_quantity` and `test_invalid_provider_quantity` fail for `True` |
| M04 | In `AvailabilityService.available`, replace `self._store` with a new fixed collaborator (e.g. `MemoryStore([('A', 3), ('B', 1)])` and add its import for the experiment only; both availability results stay true) | `test_service_uses_injected_reference` fails; collaborator selection no longer respects injection |

A failing test in an unrelated area does not prove the intended mutation was detected. The expected reason must match the failure. Never change the tests to accept a defect just to recover a passing suite. Record baseline, mutated and restored outcomes. The fourth experiment also violates P12 even if a test happens to return the same value; inspect imports independently.

## 13. Systematic debugging, design review and refactoring

### 13.1 Investigate static failures from the call outward

1. Identify the exact diagnostic location: assignment, function argument or method override.
2. Find the protocol used by the consumer and enumerate its required members.
3. Compare actual call shapes: positional/keyword, names, optional versus required parameters and return types.
4. Check whether an attribute must support writes. If the consumer never writes, consider a read-only property as a deliberate interface change, not a suppression.
5. Look for lost static information from untyped code or overly broad types; fix annotations at the appropriate boundary.
6. Run the positive target after the repair, and rerun any intended-negative case independently. Check runtime behavior with tests because static compatibility is not behavioral correctness.

For a runtime failure, inspect the actual traceback and error type. Identify whether validation, the provider lookup, the output check or the comparison failed. Preserve the original error and exception chain when relevant. A `TypeError` at the keyword call can reveal a signature mismatch that escaped static checking; a valid type with an invalid value can indicate a broken invariant; an `UnknownSku` may be an expected domain outcome. Do not guess solely from the type annotation.

| Symptom | Likely investigation | Corrective approach |
|---|---|---|
| `get` attribute missing | Does object expose required method? | Select or implement the correct adapter |
| Unexpected keyword `sku` | Compare method signature to protocol | Align names or intentionally specify positional-only API and update callers |
| Protocol argument rejected despite same names | Parameter/return type mismatch, default/required argument or writable field | Fix the contract or add a real translating adapter |
| Property assignment rejected | Protocol promised only reads | Remove caller mutation or introduce a genuine write interface |
| `isinstance(x, Store)` raises | Not runtime-checkable | Avoid unnecessary check; do not use it as a validation strategy |
| Runtime protocol check passes but operation fails | Presence does not prove signature or behavior | Static fixtures and targeted runtime tests |
| Known zero and missing SKU indistinguishable | Error policy mismatch | Preserve documented exception and test both branches |
| Provider returns negative or boolean | Semantic invariant violated | Explicit check and error propagation |
| Test succeeds only with real provider | Hidden direct dependency | Move construction to composition point and inject |
| Excessive interfaces | Speculative abstraction, not a real variation | Use a concrete class, mapping or function if it is sufficient |

### 13.2 Review the before/after design

Take D14 and D15. Draw the before/after dependency graph and annotate each arrow as import, object reference or call. Verify that the business rule `get(sku) > 0` did not change for valid known quantities. The lab then adds input and output validation plus explicit error semantics as a separate contract change. A refactor should preserve agreed observable behavior; new domain rules must be specified and tested deliberately. Do not claim a pure refactor when the public behavior changed.

Use this small architecture decision record outline in your temporary notes (not a new curriculum file): **Context:** two local lookup mechanisms and offline tests; **Decision:** consumer-owned one-method protocol with constructor/parameter injection; **Alternatives:** direct dictionary, callable, concrete injected class, inheritance hierarchy; **Consequences:** no mechanism imports in policy, extra named interface and contract tests, runtime behavior still independently verified; **Evidence:** positive/negative typing and runtime cases; **Revisit trigger:** only one simple mechanism remains, or requirements expand to include writes, async or resource ownership. Justify the choice using actual requirements, not slogans.

### 13.3 Trade-offs and common misconceptions

- A protocol is not always necessary. A pure function with a `Mapping[str, int]` parameter may be the clearest solution. A custom interface is valuable when the dependency has a distinct business contract or multiple implementations.
- Structural typing lowers nominal coupling but can make accidental compatibility possible. Clear names and semantics, explicit conformance sites and contract tests reduce this risk.
- Dependency inversion helps isolate policy changes and tests, but additional abstraction has documentation and maintenance cost. It does not eliminate coupling to a contract.
- Injecting a collaborator does not make it stateless or thread-safe, nor does it establish a resource-ownership policy. If it owns an external resource, arrange deterministic cleanup outside this lesson's scope.
- The protocol limits the statically permitted surface, not runtime permissions. It does not protect secrets, forbid mutation through another reference or validate malicious code.
- Static type success is not proof of semantic validity, latency, numerical accuracy, correctness under concurrent changes or robustness against malformed input. Separate tests and explicit validation remain essential.

### 13.4 AI-assisted coding verification

If a coding assistant proposes a protocol, inspect the consumer requirements first. Ask whether every required member is used, whether the signatures include promised keyword calls, whether the actual concrete objects meet them, and whether an abstraction obscures a simple function. Reject broad `Any`, blanket casts, unchecked fake outputs, new dependencies, test deletion or weakened assertions used merely to pass a gate. Run the actual files, inspect output and exit codes, and record exactly what was observed. Keep the held-out case private from the code-generating step. Be able to reimplement the rule and one provider without AI and explain every code change. Never execute arbitrary installation commands or provider code suggested by untrusted input. A generated claim of passing tests is not evidence without the observed command result.

## 14. Independent practice and industry transfer

Attempt these tasks without reading generated solutions. Record your initial design and predicted results, then execute and revise. No full solutions are provided. All exercises use the temporary environment from section 12, synthetic data, the existing checker configuration, bounded inputs and no real network or filesystem I/O. Apply the exercise-specific error policy. Clean up temporary files after preserving the evidence. For each, provide a short design decision, typed code, a passing runtime test suite, a positive conformance fixture and a separate negative fixture where indicated. If checker execution is blocked, label it as pending; do not declare full mastery. Explain complexity in terms of actual algorithms and stated input sizes.

### E01 — Read-only feature lookup (beginner/intermediate)

**Purpose:** design a minimal read interface and use structural conformance. **Prerequisites:** sections 2–6, M11.01 and basic tests. A service needs one named feature value. Create a protocol with a `lookup(name: str) -> float` operation, two independent in-memory implementations and a pure function that compares a returned feature against a threshold. A lookup returning a float is not automatically valid: restrict values to finite nonnegative floats (decide and document whether integers may be accepted at runtime; keep that policy consistent). A known value of `0.0` must remain distinguishable from a missing feature. Missing names raise a custom error; invalid returned values raise a separate error. Restrict fixtures to at most 100 entries, feature names to nonempty strings of at most 32 characters. Do not silently coerce malformed values.

| Case | Expected |
|---|---|
| `latency=0.5`, threshold `1.0` | Below threshold |
| Known value `0.0` | Valid, not missing |
| Missing feature | Documented exception |
| Nonfinite `float('nan')` or `float('inf')` | Rejected |
| Provider with `lookup(name: str) -> str` | Static rejection expected |

**Implementation guidance:** start from the client signature; write tests from the table before implementing; choose two small data representations, and pass both to the same function. Hint 1: decide what the client needs rather than listing all feature-store operations. Hint 2: standard-library `math.isfinite` can express the finiteness part of the rule. Hint 3: test the error path without catching unrelated exceptions. **Acceptance:** both providers satisfy identical functional cases; no concrete-type branch in consumer; invalid return detection and expected negative checker case; explain lookup complexity and static versus runtime validation. Deliver source, tests, diagnostic record and an object/dependency diagram.

### E02 — Separate read and write job interfaces (intermediate)

**Purpose:** reason about mutable members, interface segregation and ownership. **Prerequisites:** sections 5–7 and M10 state modelling. Create an in-memory job status store with statuses `queued` and `done` (use `Literal` or an enum from prior lessons). One client needs only `get(job_id: str)` and another performs `set_status(job_id: str, status: ...)`. A read-only snapshot should work for the first client but not the second. Define the two protocols and a combined interface if both methods are genuinely needed. Unknown IDs raise a custom error; restrict IDs to 1–32 ASCII characters from an explicitly stated alphabet, up to 100 jobs. Document whether transition to `done` is idempotent and reject invalid status changes. Invalid input must not alter existing state. No concurrent update guarantee.

| Case | Expected |
|---|---|
| Known queued job read via mutable store or snapshot | `queued` |
| Set to `done` through writable implementation | Read returns `done` |
| Snapshot created before update | Its documented snapshot state is preserved |
| Unknown job | Documented error, no insertion |
| Read-only implementation supplied to writer | Expected checker rejection |

**Guidance:** draw who owns each container before coding. Hint 1: separate read/write operations rather than exposing a whole dictionary. Hint 2: distinguish an object reference from a snapshot. Hint 3: if you combine protocols, explicitly declare the combined protocol. **Acceptance:** both read providers pass a shared read contract suite; rejected writes leave state unchanged; the negative case targets the missing write member rather than an unrelated error; explain memory and copying cost. Deliver a small design note, implementation, tests and no-AI explanation.

### E03 — Offline model-provider boundary (intermediate/advanced within lesson scope)

**Purpose:** apply dependency inversion to a realistic AI integration seam without building an actual inference system. **Prerequisites:** all sections and M11.03–05 (typed structured results). Define a `TextProvider` protocol with `predict(prompt: str) -> str` and two independent deterministic local implementations. The consumer cleans nothing automatically: choose an explicit prompt policy (for example 1–80 characters, preserve whitespace), accepts only exact built-in nonempty strings as results, and distinguishes invalid result from `ProviderUnavailable`. One provider may uppercase the prompt and another may prefix a label. Document the different result behavior: the common contract is valid nonempty output, not identical text unless you choose that requirement. Supply a third failing local implementation for testing only. Never call paid APIs, model endpoints or execute generated text. Limit fixtures to a few short strings; no performance benchmark claim.

| Case | Expected |
|---|---|
| Prompt `cat` to uppercase implementation | `CAT` |
| Prompt `cat` to prefix implementation | The documented prefixed result |
| Empty prompt | Rejected before provider call |
| Provider returns `''` | Invalid-result exception |
| Provider raises unavailable error | Propagated, not a fabricated output |
| Provider requires an extra mandatory argument | Expected static rejection |

**Guidance:** name the consumer-facing contract from the policy rather than a specific model vendor. Hint 1: use ordinary constructor or parameter injection. Hint 2: make provider selection in a composition function. Hint 3: record calls with a simple local observation object to prove invalid input never reaches the provider. **Acceptance:** replace the provider without changing consumer policy; assert correct provider-specific outputs and common contract behavior; detect invalid output, failure and missing signature; defend the boundaries around code execution, security, costs and resource lifetime. Deliver implementation and tests, separate checker fixtures, dependency diagram, and one held-out input test. Do not implement retries, batching, network authentication or orchestration in this exercise.

### 14.1 Real-world engineering application map

| Domain | Candidate interface | Why it is useful | Additional contracts beyond annotations |
|---|---|---|---|
| Backend engineering | `CustomerLookup.get(id)` | Replace storage with test/local/remote implementation | Missing record, auth, consistency, latency |
| Data engineering | `RecordSource.read()` or standard iterable | Decouple transform from ingestion source | Schema, encoding, ordering, ownership |
| DevOps / SRE | `MetricReader.read(name)` | Substitute offline fixtures for telemetry backends | Units, freshness, missing data, availability |
| ML engineering | `FeatureLookup.lookup(name)` | Separate feature consumers from feature retrieval | Version, valid range, missingness, data leakage |
| MLOps | `ArtifactStore.fetch(key)` | Separate lifecycle logic from storage technology | Integrity, authorization, cleanup, immutability |
| GenAI | `TextProvider.predict(prompt)` | Keep application policy separate from model adapters | Token/cost limits, timeout, safety, evaluation |
| Agent engineering | `ToolExecutor.run(request)` | Isolate tool access from orchestration logic | Authorization, argument validation, side-effect policy |
| AI infrastructure | `ResourceInventory.get(node_id)` | Allow scheduling policy to depend on a resource view | Units, stale state, atomic reservation, concurrency |

These are interface design examples, not complete production APIs. A model-provider interface must not hide different safety, pricing or correctness semantics behind a common name. Later modules own production design, integration testing, security, distributed execution and platform architecture. The current transferable skill is to define a narrow contract from the consumer, separate concrete implementations and verify the boundary.

## 15. Knowledge assessment — attempt before review

Answer in writing without AI or executing code. Then build a minimal experiment for any uncertain result. Use the review notes only after attempting the questions. Independent exercises in section 14 remain unsolved.

1. What is an interface, and why is a class not always required to create one?
2. What is the difference between static shape and behavioral contract?
3. What occurs at runtime if duck-typed code calls a missing member?
4. What does `class Store(Protocol)` communicate?
5. Must a structurally compatible class inherit `Store`?
6. Does assigning a `MemoryStore` to `store: Store` create a different object?
7. Why is a provider returning `str` incompatible with `get(...) -> int`?
8. Why can `get(sku: object) -> int` satisfy `get(sku: str) -> int`?
9. Why does changing `sku` to `identifier` sometimes break compatibility?
10. What happens when an implementation adds a new mandatory keyword-only argument?
11. Why is `content: object` a more demanding writable member than a getter returning `object`?
12. Can a mutable concrete field satisfy a read-only property protocol? Does that freeze it?
13. Why split read and write requirements?
14. What is a source-level dependency? How does it differ from a runtime call?
15. Explain dependency inversion, injection and composition separately.
16. Can injecting a concrete class still leave a dependency on that class?
17. What is the composition root in the guided lab?
18. Why should a missing SKU not silently become zero in this lab?
19. Why can `bool` pass an integer static contract yet violate the stock policy?
20. What does the consumer do if a provider raises `StoreUnavailable`?
21. What advantage does a generic source have over a source returning `object` in the text example?
22. Why is a pure producer covariant and a pure consumer contravariant in the simple cases here?
23. What does `@runtime_checkable` check, and what does it not check?
24. Can an implicit implementation inherit a protocol's default method without declaring inheritance?
25. What must be checked after a negative checker fixture exits with a nonzero status?
26. What is the worst-case number of pair comparisons for `PairStore` with `n` entries?
27. When is a protocol an unnecessary abstraction?
28. How would you demonstrate that code actually uses its injected dependency rather than creating a new one?

<details>
<summary>Review notes — open only after completing the assessment</summary>

1. An interface is the public interaction contract; a function or existing collection abstraction may suffice.
2. Static shape describes allowed members and types; behavior includes semantics, errors, side effects and invariants.
3. Ordinarily `AttributeError` at access time; an existing member can also fail for unrelated reasons.
4. It declares a type describing compatible required members, not a concrete store instance.
5. No; compatible members and signatures are sufficient for implicit static conformance.
6. No; the object retains its identity and runtime class.
7. Clients may perform integer operations; text is not an assignable integer return type.
8. Every promised string call is accepted by the broader input type.
9. The original name may be used as a keyword; a different name may not accept that call.
10. The implementation cannot fulfill calls that omit that additional argument.
11. A writable member must accept values clients can assign, not merely supply narrower values when read.
12. Yes if its readable type is compatible; the property protocol does not freeze other access paths.
13. Readers should not require write support; narrower requirements reduce coupling and accidental mutation.
14. Source dependency describes which definitions/imports policy relies upon; runtime call describes actual object interaction.
15. Inversion chooses abstraction dependency direction; injection supplies collaborators; composition assembles collaborating objects.
16. Yes, if the consumer's API or implementation directly depends on that concrete type.
17. `main.py` selects the concrete stores and creates services.
18. The documented policy distinguishes absent record from a known item with zero stock.
19. `bool` is an `int` subtype, but the business rule requires exact built-in integer values.
20. It propagates the failure; it does not pretend stock is zero.
21. The generic parameter connects input source type and returned value, preserving useful type information.
22. Producers may return more specific results; consumers must accept all values the caller is promised.
23. Limited presence of required members, not full signatures, value types, business behavior or safety.
24. No. Structural conformance does not create inheritance; provide the default's required operation independently.
25. Check exact diagnostic location/reason for each intended case; unrelated failures are not evidence.
26. At most `n` comparisons for missing key or last matching key; key comparison itself has a cost.
27. When a concrete function, mapping or class already expresses the actual need clearly and no useful variation or seam exists.
28. Supply an observation provider recording calls, execute the consumer and assert the exact calls and returned business behavior.

</details>

## 16. Lesson mastery gate and downstream handoff

The lesson is not mastered merely because the code was copied or the text was read. Complete the following gates independently; a failure requires remediation and rerun. Record actual evidence, not a self-assessed percentage.

| Gate | Required evidence | Pass condition |
|---|---|---|
| G01 | Explain interface vs implementation | Accurate distinction, includes semantic and static contracts |
| G02 | Write minimal `Protocol` from memory | Two unrelated compatible implementations supplied at real call sites |
| G03 | Signature exercise | Explain and repair wrong return, narrow input and keyword mismatch |
| G04 | Read/write exercise | Correct writable versus read-only member design, no unauthorized static write |
| G05 | Dependency graph | Correct source/runtime arrows and composition point, explain inversion vs injection |
| G06 | Guided lab | P01–P13 satisfied within stated scope, baseline 15 tests pass |
| G07 | Static positive fixture | Actual strict checker passes; version/configuration recorded |
| G08 | Static negative fixture | Actual expected diagnostics N01–N12 independently established, no unrelated failures hidden |
| G09 | Controlled defects | Detect M01–M04 for intended reasons, restore code and rerun |
| G10 | Independent exercise | At least one complete E-task plus held-out test, defended without AI |
| G11 | Limits and review | Explain why runtime checkability and static compatibility are insufficient for behavioral correctness; document resource/security assumptions |

Use this evidence template within your temporary learning notes (or the approved shared completion evidence template if available):

```text
Lesson and date:
Python version / implementation / OS:
Checker version and configuration:
Fixture and implementation paths:
Commands / exit codes / observed results:
Expected vs observed output and diagnostics:
Independent oracle and held-out case:
Baseline / mutated / restored test outcomes:
Assumptions, limitations and remediation:
No-AI explanation of protocol, behavior and dependency direction:
Gate decisions (pass / fail / blocked) and supporting evidence:
```

If static checking is unavailable, record G07–G08 as blocked rather than claiming a pass. If a preceding prerequisite or approved module gate remains unresolved, do not claim verified curriculum completion. Use the shared stage-level evidence rules when available. The learning material specifies what to demonstrate; it does not certify that the learner has done it.

**Next lesson:** `07-structural-vs-nominal-typing-and-protocol-test-doubles.md` in SC03. It deepens nominal versus structural comparisons, ABC relationships, runtime-checkable protocol limitations and contract testing with fakes/stubs. Preserve the provider separation and tests from this lesson as prerequisites. `10-param-spec-and-typing-callable-interfaces.md` will generalize callable contracts; M11.08 and .09 will deepen diagnostic and runtime validation workflows. The module project integrates typed validator interfaces, structural conformance and explicit validation. M16 owns larger-scale architecture, patterns and dependency injection. No need to introduce these advanced topics now.
