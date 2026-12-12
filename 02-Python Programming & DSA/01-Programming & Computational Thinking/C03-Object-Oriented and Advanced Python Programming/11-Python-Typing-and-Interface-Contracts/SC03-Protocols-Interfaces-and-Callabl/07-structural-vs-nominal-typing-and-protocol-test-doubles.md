# 11.07 — Structural vs Nominal Typing and Protocol Test Doubles

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `11-Python-Typing-and-Interface-Contracts/`  
**Subcategory:** `SC03-Protocols-Interfaces-and-Callable-Contracts/`  
**File:** `07-structural-vs-nominal-typing-and-protocol-test-doubles.md`  
**Scheduled position:** C03 26/69 · M11 08/17  
**Baseline:** Python 3.13  
**Suggested study time:** 3–5 hours including verification and independent practice; extend for remediation.

## 1. Purpose, prerequisites and learning outcomes

Imagine a document-processing application that reads text before extracting features. A production adapter reads a file; an offline test uses an in-memory document. Both expose `read() -> str`. Should the test implementation have to inherit from the production file reader? Does matching the method signature prove that both behave correctly? What does `isinstance` actually establish? This lesson answers these three different engineering questions.

M11.06 established consumer-owned protocols and dependency inversion. Here we compare declared class relationships with structural compatibility, then independently verify interchangeable implementations using test doubles and contract tests. You will deliberately construct objects that appear compatible but are not safe substitutes. This is important in AI engineering because a fake inference adapter can make a pipeline test inexpensive and deterministic, while hiding defects that occur only at the real provider boundary.

### 1.1 Prerequisites

| Owner | Required capability | Remediation |
|---|---|---|
| C01 M02, M04 | Objects, references, strings, arguments and return values | Write a function that returns the length of a string |
| C02 M06, M07 | Exceptions, text encoding, bounded file access and cleanup | Read a small UTF-8 file inside `with`; distinguish missing file from empty file |
| M10.05–07 | Composition, overriding, inheritance and polymorphism | Draw a caller and two composed collaborators |
| M11.01–02 | Annotations and generic types | Annotate a list and a function returning an optional value |
| M11.06 | Protocol definitions and injected dependencies | Implement two unrelated stores satisfying one protocol |
| M11.11 | Variance and read/write contracts | Explain why changing a writable field type is unsafe |
| M08/M09 basics | Virtual environments and independent unit tests | Run one `unittest` test and explain the difference between error and assertion failure |

### 1.2 Admission check

Before running code or asking AI, answer these questions: What is the difference between `class Child(Parent)` and two unrelated classes with matching methods? Can a type annotation cause automatic data conversion? What happens when a dependency raises `OSError`? What makes a test expectation independent of the implementation? If uncertain, review the corresponding prerequisite. A test that merely copies the algorithm being tested is weak evidence.

### 1.3 Outcomes and method

You should be able to distinguish nominal and structural assignability; compare ABCs and protocols; explain explicit and implicit conformance; investigate runtime protocol-checking limits; construct a stub, a fake and a spy; define behavioral contracts and reuse independent cases across real and fake adapters; verify static compatibility separately from runtime behavior; and choose the smallest interface that serves a real consumer.

For every demonstration, predict before running, hand-write it in a disposable workspace, run it independently, trace the result, introduce one intentional change, and explain the outcome unaided. Each D-numbered block is self-contained. `Expected:` comments describe predictions, not a record of observed execution. Some demonstrations deliberately violate static rules to expose runtime behavior. Do not put them into the passing checker fixture. Full mocking frameworks and large test architectures belong to M20; full ABC mechanics belong to M13.08; runtime schema validation belongs to M11.09.

## 2. Three different meanings of compatibility

A **type** describes a set of values and operations. A **subtype** can be used in a context requiring its supertype under the relevant type rules. A **contract** is a promise about an operation, including accepted inputs, results, errors and effects. A **consumer** uses a contract; an **implementation** supplies the behavior. **Substitutability** means replacing one implementation with another without violating the consumer's legitimate expectations.

Consider the following distinction:

| Question | Mechanism | What it establishes |
|---|---|---|
| Is this object related to the declared base class? | Nominal typing; ordinary class inheritance | A declared type relationship |
| Does this object have the required compatible members? | Structural static typing; `Protocol` | Interface shape and assignable member types |
| Can this object actually fulfill the documented operation? | Execution, independent tests and review | Evidence for specific behavioral cases |

Neither kind of static relationship proves the third. A declared subclass might return a nonsensical result; an unrelated class might be a perfect implementation. A passing test suite provides evidence under the tested conditions, not a proof over every environment and possible input.

```text
             Type relationship                 Behavioral relationship
          ┌──────────────────────┐           ┌─────────────────────────┐
          │ nominal / structural │           │ preconditions, outputs, │
          │ compatibility        │           │ errors and effects      │
          └──────────┬───────────┘           └────────────┬────────────┘
                     │                                    │
              static checker                     independent tests
                     └──────────────┬─────────────────────┘
                                    ▼
                          confidence in substitution
```

### D01 — A shape is not a behavioral guarantee

```python
from typing import Protocol

class Counter(Protocol):
    def count(self) -> int: ...

class BrokenCounter:
    def count(self) -> int:
        return -1

def remaining(counter: Counter) -> int:
    return counter.count()

print(remaining(BrokenCounter()))
# Expected: -1
```

If the contract requires a nonnegative count, the class violates it. Its signature alone cannot encode that restriction. Do not strengthen the result by inserting a cast; implement and test the semantic rule. In a code review, ask what negative values mean and which layer owns the guarantee.

## 3. Nominal typing and explicit inheritance

### 3.1 Ordinary nominal relationships

In Python's static type system, annotating a parameter with an ordinary class generally requires an instance of that class or a compatible subclass. The name and declared hierarchy matter. Matching methods on a separate class does not normally create this static relationship.

### D02 — Declared subtype versus unrelated class

```python
class ReaderBase:
    def read(self) -> str:
        return "base"

class ChildReader(ReaderBase):
    def read(self) -> str:
        return "child"

class UnrelatedReader:
    def read(self) -> str:
        return "unrelated"

def consume(reader: ReaderBase) -> str:
    return reader.read()

print(consume(ChildReader()))
print(isinstance(UnrelatedReader(), ReaderBase))
print(consume(UnrelatedReader()))  # deliberately static-invalid
# Expected: child | False | unrelated
```

The final call succeeds in Python because it performs ordinary attribute access and a call. A static checker should reject the nominally incompatible argument. The annotation does not cause runtime dispatch or an automatic `isinstance` check. `ChildReader` inherits from `ReaderBase`; `UnrelatedReader` does not. The runtime result illustrates duck typing, not a license to ignore the declared interface.

### 3.2 When inheritance makes sense

Use a nominal abstraction when a framework controls a family of implementations, requires base behavior or initialization, or deliberately exposes a named type relationship. Do not inherit from a file adapter simply to make an in-memory test implementation type-check. Inheritance creates dependencies and may introduce initialization, state or side effects that a test does not need. M10 taught that a valid is-a relationship includes behavior, not just code reuse.

## 4. Abstract base classes and protocols

An **abstract base class (ABC)** can declare abstract methods and supply shared implementations. Python's `abc.ABC` and `abstractmethod` allow a regular subclass to remain abstract until its abstract members are implemented. This is a runtime restriction on instantiation, not automatic verification of signatures or business rules.

### D03 — Abstract operation and shared implementation

```python
from abc import ABC, abstractmethod

class ReaderBase(ABC):
    @abstractmethod
    def read(self) -> str:
        raise NotImplementedError

    def size(self) -> int:
        return len(self.read())

class Reader(ReaderBase):
    def read(self) -> str:
        return "data"

print(Reader().size())
try:
    ReaderBase()  # intentionally abstract
except TypeError:
    print("abstract")
# Expected: 4 | abstract
```

`size` calls the subclass's `read`. An abstract method can have a body, but a regular subclass still has to satisfy abstractness before instantiation. `NotImplementedError` is an exception, not the `NotImplemented` sentinel used in special-method dispatch.

### D04 — ABC checks are not signature checks

```python
from abc import ABC, abstractmethod

class ReaderBase(ABC):
    @abstractmethod
    def read(self) -> str: ...

class WrongReader(ReaderBase):
    def read(self, size: int) -> int:  # deliberately incompatible override
        return size

reader = WrongReader()
try:
    reader.read()  # type-invalid call, runtime failure
except TypeError:
    print("wrong signature")
# Expected: wrong signature
```

The override removes the abstract method restriction, but cannot accept the promised call. A checker should report an incompatible override. This separates the ABC's construction rule from static checking and behavioral testing.

### D05 — Virtual registration does not inherit behavior

```python
from abc import ABC, abstractmethod

class ReaderBase(ABC):
    @abstractmethod
    def read(self) -> str: ...

class Empty:
    pass

ReaderBase.register(Empty)
print(isinstance(Empty(), ReaderBase))
print(hasattr(Empty(), "read"))
print(ReaderBase in Empty.__mro__)
# Expected: True | False | False
```

This is an intentional counterexample. ABCs can customize runtime class tests, including registration and subclass hooks. Registration does not insert the ABC into the registered class's MRO or verify required operations. Static checkers need not treat dynamically registered classes as nominal subtypes. Do not use registration to repair type errors. Comprehensive virtual subclassing and collection ABC behavior are deferred to M13.08.

### 4.1 Choosing ABC versus Protocol

| Criterion | Ordinary ABC | Protocol |
|---|---|---|
| Common design use | Controlled family with shared implementation or abstract construction rule | Consumer-facing capabilities across unrelated classes |
| Conformance | Normally explicit inheritance for static nominal checks | Compatible members, with or without inheritance |
| Runtime restriction | Regular subclasses with unimplemented abstract members cannot instantiate | A protocol itself cannot be instantiated; concrete implementations are not automatically checked |
| Sharing code | Derived classes may inherit methods | Explicit subclasses may inherit concrete default methods; implicit implementers must supply required members |
| Validation | Separate tests required | Separate tests required |

Both can appear in one architecture: internal plugin classes may inherit a nominal base, while application policy accepts a narrow protocol. Neither is universally superior. Avoid two definitions of the same contract unless they serve distinct needs.

## 5. Structural compatibility and implicit conformance

### D06 — The roadmap's reader example

```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class Reader(Protocol):
    def read(self) -> str: ...

class FakeReader:
    def read(self) -> str:
        return "fixture"

def consume(reader: Reader) -> str:
    return reader.read()

assert isinstance(FakeReader(), Reader)
assert consume(FakeReader()) == "fixture"
print(consume(FakeReader()))
# Expected: fixture
```

No inheritance, registration or conversion is required for static structural compatibility. `Protocol` defines the required member types; `runtime_checkable` is optional and independent of the static relationship. A checker reasons about the call before execution; at runtime the consumer invokes the actual method on the supplied object. The fake here supplies only a canned result, so more precisely it plays the role of a stub despite its name in the roadmap example.

### D07 — Explicit conformance and inherited defaults

```python
from typing import Protocol

class Reader(Protocol):
    def read(self) -> str: ...
    def size(self) -> int:
        return len(self.read())

class ExplicitReader(Reader):
    def read(self) -> str:
        return "abc"

class ImplicitReader:
    def read(self) -> str:
        return "xyz"
    def size(self) -> int:
        return 3

def length(reader: Reader) -> int:
    return reader.size()

print(length(ExplicitReader()), length(ImplicitReader()))
# Expected: 3 3
```

Both implement the protocol. An explicit subclass can inherit the concrete default; an implicit implementation must have all required members itself. A protocol method body with only `...` expresses a signature; it is not a substitute for a working implementation. When you require runtime abstractness for explicit subclasses, use `@abstractmethod`; do not assume every protocol declaration creates that runtime guard. Explicitly inheriting may help catch missing members during static development, but also couples the implementation to the protocol module.

### D08 — Signature compatibility is directional

```python
from typing import Protocol

class Lookup(Protocol):
    def get(self, key: str) -> object: ...

class FlexibleLookup:
    def get(self, key: object) -> str:
        return str(key)

def query(source: Lookup) -> object:
    return source.get(key="A")

print(query(FlexibleLookup()))
# Expected: A
```

The implementation accepts at least every required input and returns a value permitted by the protocol. This is the callable variance reasoning from M11.11: a broader accepted input and narrower result can be compatible. Names, positional/keyword restrictions and default arguments also matter. For instance, a method `get(self, code: str)` may work positionally but cannot fulfill the keyword call `get(key="A")`. A method requiring an extra argument is likewise incompatible. Use the documented protocol as the source of truth rather than the current caller's incidental call syntax.

### D09 — Writable attributes and read-only views

```python
from typing import Protocol

class Labelled(Protocol):
    @property
    def label(self) -> object: ...

class Item:
    def __init__(self) -> None:
        self.label: str = "sample"

def label_text(item: Labelled) -> str:
    return str(item.label)

print(label_text(Item()))
# Expected: sample
```

A consumer that only reads can accept a narrower result type. If `Labelled` declared a writable `label: object`, a caller could assign an integer, invalidating `Item`'s `str` field. The read-only property contract prevents that assignment through the static interface; it does not make the underlying object immutable. This is why narrow interfaces improve both flexibility and safety.

## 6. Runtime-checkable protocols: what the check really means

`@runtime_checkable` permits runtime structural checks against a protocol's members. It does not execute each method or validate type signatures, data values, exception behavior, authorization or invariants. Use it as a limited capability probe when a dynamic boundary genuinely needs one, not as a substitute for a static checker or explicit adapter validation. There is normally no need to repeatedly check an already trusted typed collaborator inside every method call.

### D10 — A protocol without runtime opt-in

```python
from typing import Protocol

class Reader(Protocol):
    def read(self) -> str: ...

class LocalReader:
    def read(self) -> str:
        return "ok"

try:
    print(isinstance(LocalReader(), Reader))  # intentionally invalid
except TypeError:
    print("not runtime-checkable")
# Expected: not runtime-checkable
```

A checker can already accept `LocalReader` for a parameter of type `Reader`. The decorator is not necessary for static conformance.

### D11 — Wrong signature, positive runtime check

```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class Reader(Protocol):
    def read(self) -> str: ...

class WrongReader:
    def read(self, count: int) -> int:
        return count

candidate: object = WrongReader()
print(isinstance(candidate, Reader))
try:
    if isinstance(candidate, Reader):
        candidate.read()
except TypeError:
    print("call failed")
# Expected: True | call failed
```

The method's presence is sufficient for this check, but the actual call fails. A checker may narrow an `object` variable after this test; that refinement is not proof of a trustworthy implementation. If the checker knows `WrongReader`'s incompatible signature, an unsafe overlap may itself produce a diagnostic. Unsafe overlap means a type is not assignable to a protocol, but would match if the protocol member types were erased to `Any`; a union with an unsafely overlapping member is also unsafe. The presence probe cannot distinguish that case. The typing specification calls for rejecting known unsafe overlaps; exact checker behavior varies. The runtime experiment does not rely on the checker accepting it.

### D12 — Wrong return value, positive runtime check

```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class Reader(Protocol):
    def read(self) -> str: ...

class WrongResult:
    def read(self) -> int:
        return 7

candidate: object = WrongResult()
if isinstance(candidate, Reader):
    print(candidate.read())
# Expected: 7
```

The result is an integer despite the protocol's return annotation. The interpreter has not validated it. In production, select trusted adapters at composition time and apply appropriate runtime validation to external data. Never let a successful presence check establish that an untrusted plugin is safe to execute.

### D13 — Method-only and data protocols

```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class Reader(Protocol):
    def read(self) -> str: ...

@runtime_checkable
class Named(Protocol):
    name: str

class Local:
    def __init__(self) -> None:
        self.name = "local"
    def read(self) -> str:
        return "ok"

print(issubclass(Local, Reader))
print(isinstance(Local(), Named))
try:
    issubclass(Local, Named)  # data protocol
except TypeError:
    print("data protocol restriction")
# Expected: True | True | data protocol restriction
```

Instance tests may be used with opted-in data and method-only protocols; subclass tests are limited to method-only runtime protocols. Data may only be assigned during initialization and not exist on the class itself. Neither check establishes the correctness of the actual attribute type.

### D14 — Parameterized generics are not instance-test targets

```python
from typing import Protocol, TypeVar, runtime_checkable

T_co = TypeVar("T_co", covariant=True)

@runtime_checkable
class Source(Protocol[T_co]):
    def read(self) -> T_co: ...

class Text:
    def read(self) -> str:
        return "text"

print(isinstance(Text(), Source))
try:
    isinstance(Text(), Source[str])  # intentionally invalid
except TypeError:
    print("parameterized check rejected")
# Expected: True | parameterized check rejected
```

A runtime test against the unparameterized protocol cannot establish the type argument. Do not confuse type parameters with runtime schemas. Use static generics and explicit data validation where needed.

### D15 — Dynamic attributes on Python 3.13

```python
from collections.abc import Callable
from typing import Protocol, runtime_checkable

@runtime_checkable
class Reader(Protocol):
    def read(self) -> str: ...

class Dynamic:
    def __getattr__(self, name: str) -> Callable[[], str]:
        if name == "read":
            return lambda: "dynamic"
        raise AttributeError(name)

obj = Dynamic()
print(obj.read())
print(isinstance(obj, Reader))
# Expected on Python 3.13: dynamic | False
```

Starting in Python 3.12, runtime protocol instance checks use static attribute lookup via `inspect.getattr_static` rather than the earlier `hasattr`-based approach. The member set used by those checks is also fixed when the protocol class is created; later monkey-patching does not expand the checked contract. Do not build application validation around implementation-dependent edge cases or assume all Python versions give the same answers. Detailed descriptor lookup belongs to M13.11.

## 7. Test doubles from first principles

A **test double** is a replacement collaborator used to exercise a component under controlled conditions. The following terminology is useful for communicating test intent; actual projects sometimes use the names differently. A double can play more than one role depending on the test.

| Role | Purpose | Example |
|---|---|---|
| Stub | Supply predetermined outputs or failures | Return a fixed document or raise a timeout |
| Fake | Working simplified implementation | In-memory document storage with lookup and absence semantics |
| Spy | Record interactions for later assertions | Record how often `read()` is invoked |
| Dummy | Satisfy an argument that is unused in a particular test | Placeholder dependency in a path that exits before using it |
| Mock | Check prescribed interactions/expectations | Expect one model request with a specified argument |

A mock framework is not required to create a double. Ordinary classes and functions are enough for this lesson. Avoid mocking every internal call; such tests often fail after harmless refactors and may pass while business behavior is wrong. Prefer checking observable outputs and documented effects. Use interaction assertions when the interaction itself is part of a requirement, such as avoiding repeated billed API calls.

### D16 — Stub a successful result and a failure

```python
from typing import Protocol

class Reader(Protocol):
    def read(self) -> str: ...

class TextStub:
    def read(self) -> str:
        return "two words"

class FailureStub:
    def read(self) -> str:
        raise OSError("synthetic failure")

def word_count(reader: Reader) -> int:
    return len(reader.read().split())

print(word_count(TextStub()))
try:
    word_count(FailureStub())
except OSError:
    print("failure propagated")
# Expected: 2 | failure propagated
```

A stub is designed around a scenario. It is not necessarily a faithful model of every possible input. Use it to test a specific path such as failure propagation, not to conclude that production I/O works.

### D17 — A stateful fake

```python
from typing import Protocol

class Reader(Protocol):
    def read(self) -> str: ...

class MemoryReader:
    def __init__(self, text: str | None) -> None:
        self._text = text
    def replace(self, text: str | None) -> None:
        self._text = text
    def read(self) -> str:
        if self._text is None:
            raise FileNotFoundError("fixture absent")
        return self._text

def count(reader: Reader) -> int:
    return len(reader.read())

reader = MemoryReader("abc")
print(count(reader))
reader.replace("")
print(count(reader))
reader.replace(None)
try:
    count(reader)
except FileNotFoundError:
    print("missing")
# Expected: 3 | 0 | missing
```

The fake maintains state and differentiates empty from missing documents. It has a `replace` operation useful for tests; the consumer need not depend on it. A fake need not simulate permissions, filesystem races or all real performance characteristics. Its shortcuts should be documented.

### D18 — A spy wrapping a collaborator

```python
from typing import Protocol

class Reader(Protocol):
    def read(self) -> str: ...

class TextStub:
    def read(self) -> str:
        return "hello world"

class ReaderSpy:
    def __init__(self, inner: Reader) -> None:
        self._inner = inner
        self.calls = 0
    def read(self) -> str:
        self.calls += 1
        return self._inner.read()

def report(reader: Reader) -> tuple[int, int]:
    text = reader.read()
    return len(text), len(text.split())

spy = ReaderSpy(TextStub())
print(report(spy), spy.calls)
# Expected: (11, 2) 1
```

The spy makes an interaction observable without changing the consumer. It increments before delegating, so failed attempts count too. A test must assert the documented number of attempts, not a guessed internal implementation detail. Avoid recording sensitive document content; recording an integer count is enough.

## 8. Substitutability, contract tests and integration boundaries

A protocol controls the shape of a collaboration; a **contract test** exercises the behavior promised by that shape. For a document reader, the contract might distinguish an empty document, unavailable document, malformed encoding and oversize data. The tests should be designed from those requirements before examining adapter internals.

```text
                       shared contract cases
                  /                             \
                 v                               v
         MemoryReader (fake)             FileReader (real local adapter)
                 \                               /
                  +---- Reader.read() -> str ----+
                                  |
                                  v
                           report policy
```

The same input scenario should produce equivalent promised observations. It is not necessary to force the adapters to use the same algorithms or class hierarchy. Independently test the production adapter's special concerns, including I/O and decoding. Test the fake's own invariants, including fixture isolation. Do not create a contract test that simply calls the real adapter and treats its output as the expected value for the fake: a defect in the real implementation would become the oracle. An **oracle** is the independently determined expected result.

### 8.1 Error contracts and preconditions

Define the operation's permitted inputs, valid outputs, and documented failures. If `read` promises to raise `SourceUnavailable` for missing data, a fake that returns an empty string when missing is not a substitute. A consumer may legitimately interpret empty input as a successful document. Replacing a failure with an empty value turns operational trouble into apparently valid business data. Be careful not to catch all exceptions and silently continue; unexpected programming defects should remain visible.

### 8.2 Which test answers which question?

| Test | Target | Limitation |
|---|---|---|
| Static conformance | Provider assigned to `Reader` | Cannot prove meaningful outputs |
| Consumer unit test | Report function with a stub/spy | Does not exercise filesystem code |
| Shared contract test | Both fake and actual local adapter | Covers enumerated scenarios only |
| Adapter-specific test | File decoding, size limit and missing path | Local filesystem, not remote service |
| Later integration test | Deployed provider and its environment | Requires authorization, credentials, resources and cleanup |

Example: an offline AI model stub returns a fixed label. This verifies how application code handles the label. It does not verify model accuracy, tokenizer compatibility, endpoint authentication, latency, quota behavior or safety. Those need separate evaluations and integration checks. A faithful fake should not grow into an untested copy of the full production service.

## 9. Guided practical lab — Bounded document reading and offline reports

**Level:** Intermediate. **Goal:** independently verify one structural contract across an actual local file adapter and a fake, plus consumer-only tests using stubs and a spy. Prerequisites: Sections 2–8, M07 file encoding, M09 unit tests. Tools: Python 3.13, standard library `typing`, `abc`, `pathlib`, `dataclasses`, `tempfile`, `unittest`; optional pinned mypy for static verification. No network, external API, model download, dependency framework or persistent user data.

### 9.1 Requirements and constraints

The source supplies one document per call. Text must be valid strict UTF-8 and at most 256 bytes encoded, not 256 characters. Empty text is valid. Text is returned unchanged; preserve newlines, Unicode and whitespace. The real adapter accepts an already selected trusted local `Path` from the composition root; never resolve a user-supplied path in this exercise. Use only synthetic files inside a temporary directory. No concurrency, file locking, external permissions enforcement, attacker-controlled filesystem or network calls are in scope. A file can change between calls; there is no promise of a multi-call snapshot.

| ID | Contract / testable requirement |
|---|---|
| P01 | `Reader.read(self) -> str` is the consumer's complete interface |
| P02 | Empty input returns `""`; missing input raises `SourceUnavailable` |
| P03 | ASCII, Unicode and whitespace are preserved exactly |
| P04 | 256 UTF-8 bytes accepted; 257 or more raises `InvalidDocument` |
| P05 | Invalid UTF-8 bytes raise `InvalidDocument`; no lossy decoding |
| P06 | Ordinary filesystem I/O failures are translated to `SourceUnavailable` with chained cause |
| P07 | Fake can replace its fixture independently; absent value is `None` |
| P08 | Fake rejects unencodable text and oversize input; does not emulate raw invalid byte files |
| P09 | Consumer returns immutable report with character and whitespace-separated word counts |
| P10 | Consumer makes exactly one read attempt per report, including failure |
| P11 | Source failures propagate; do not fabricate success or retry automatically |
| P12 | Both implementations pass identical applicable contract cases; local-only cases are separate |
| P13 | No input data printed by infrastructure, no hidden I/O by fake, temporary files cleaned up |

Representative cases: `" hi\nworld "` yields 10 characters and 2 words; `"é" * 128` is exactly 256 UTF-8 bytes and 128 Python characters; `"é" * 129` is 258 bytes and invalid. Python's `len(str)` counts Unicode code points, not grapheme clusters or UTF-8 bytes. `split()` without a separator groups whitespace; this is not a linguistic tokenizer or LLM token counter. The report deliberately has no numeric token estimate.

### 9.2 Workspace and dependency direction

Create a temporary learning workspace outside the official curriculum tree. The following files are snippets to save there, not new permanent curriculum files:

```text
contracts.py          # protocol and error vocabulary
adapters.py           # actual local adapter + fake + simple doubles
report.py             # consumer policy
main.py               # composition root and demonstration
test_documents.py     # independent runtime cases
typing_positive.py    # passing static fixture
typing_negative.py    # intentionally failing checker-only fixture
```

`report.py` depends only on `contracts.py`; `adapters.py` implements its contract. `main.py` selects collaborators. Tests can select a different one. No inherited implementation state is required.

### 9.3 Step 1 — Define the contract (`contracts.py`)

```python
from typing import Protocol

MAX_BYTES = 256

class SourceUnavailable(Exception):
    """The selected source cannot supply a document."""

class InvalidDocument(Exception):
    """The document violates encoding or size requirements."""

class Reader(Protocol):
    def read(self) -> str:
        """Return unchanged UTF-8 text within MAX_BYTES or raise a domain error."""
        ...
```

Why no runtime decorator? The composition root controls implementations and the checker checks their types; nothing requires a dynamic `isinstance` test here. The explicit errors keep policy independent of underlying `OSError` variants. `MAX_BYTES` is a module-level constant by convention; no mutation is intended.

### 9.4 Step 2 — Implement independent adapters and doubles (`adapters.py`)

```python
from pathlib import Path
from contracts import MAX_BYTES, InvalidDocument, Reader, SourceUnavailable

class FileReader:
    def __init__(self, path: Path) -> None:
        self._path = path

    def read(self) -> str:
        try:
            with self._path.open("rb") as stream:
                data = stream.read(MAX_BYTES + 1)
        except OSError as exc:
            raise SourceUnavailable("document unavailable") from exc
        if len(data) > MAX_BYTES:
            raise InvalidDocument("document exceeds byte limit")
        try:
            return data.decode("utf-8", errors="strict")
        except UnicodeDecodeError as exc:
            raise InvalidDocument("invalid UTF-8") from exc

class MemoryReader:
    def __init__(self, text: str | None) -> None:
        self._text = text

    def replace(self, text: str | None) -> None:
        self._text = text

    def read(self) -> str:
        text = self._text
        if text is None:
            raise SourceUnavailable("document unavailable")
        # Avoid encoding an arbitrarily large string: each code point of a
        # valid UTF-8 string requires at least one byte.
        if len(text) > MAX_BYTES:
            raise InvalidDocument("document exceeds byte limit")
        try:
            encoded = text.encode("utf-8", errors="strict")
        except UnicodeEncodeError as exc:
            raise InvalidDocument("invalid UTF-8") from exc
        if len(encoded) > MAX_BYTES:
            raise InvalidDocument("document exceeds byte limit")
        return text

class TextStub:
    def __init__(self, text: str) -> None:
        self._text = text

    def read(self) -> str:
        return self._text

class FailureStub:
    def __init__(self, error: SourceUnavailable | InvalidDocument) -> None:
        self._error = error

    def read(self) -> str:
        raise self._error

class ReaderSpy:
    def __init__(self, inner: Reader) -> None:
        self._inner = inner
        self.calls = 0

    def read(self) -> str:
        self.calls += 1
        return self._inner.read()
```

The real implementation opens binary mode to measure bytes and avoid universal-newline transformations. It reads one extra byte to distinguish the inclusive limit from excessive input without loading the entire file. The `with` block closes the stream even when reading fails. Size is checked before decoding: a document both malformed and too large is rejected as oversized. Error category is public; diagnostic message text is not a stable public contract. Chaining preserves debugging context but logs should not expose raw paths or document data to unauthorized recipients.

The fake uses a string representation, immutable at the value level, and replaces a reference when requested. It encodes only to test its data contract, returning the original string. It is not a complete filesystem simulator. The early character limit bounds the temporary encoding allocation to at most four bytes per code point on valid strings, with small constant overhead. The real adapter's read buffer has at most 257 bytes, not counting library buffering. Both inputs are assumed trusted fixtures or trusted path selections. No claim about protection from malicious custom Python objects or special files is made. `TextStub` is used only with valid small synthetic text; it is a scenario double, not a general validating adapter. `FailureStub` raises the specified object for one test scenario. Do not reuse exception objects across concurrent operations or retain tracebacks indefinitely.

### 9.5 Step 3 — Consumer policy (`report.py`)

```python
from dataclasses import dataclass
from contracts import Reader

@dataclass(frozen=True)
class DocumentReport:
    characters: int
    words: int

def summarize(reader: Reader) -> DocumentReport:
    text = reader.read()
    return DocumentReport(characters=len(text), words=len(text.split()))
```

The consumer reads once and computes two derived values. It relies on a trusted implementation's promised text. Do not add a fallback `except Exception: return DocumentReport(0, 0)`; that hides failures. `frozen=True` prevents ordinary field reassignment, and the two fields are immutable integers. It is not a security mechanism. This small value model avoids returning a loosely structured dictionary. No storage-specific type, path or fake is imported here.

### 9.6 Step 4 — Compose and execute (`main.py`)

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from adapters import FileReader, MemoryReader, ReaderSpy
from contracts import Reader
from report import summarize

with TemporaryDirectory() as directory:
    path = Path(directory) / "sample.txt"
    path.write_bytes(" hi\nworld ".encode("utf-8"))
    sources: list[Reader] = [FileReader(path), MemoryReader(" hi\nworld ")]
    for source in sources:
        spy = ReaderSpy(source)
        print(summarize(spy), spy.calls)
```

Expected output (two identical lines):

```text
DocumentReport(characters=10, words=2) 1
DocumentReport(characters=10, words=2) 1
```

Trace: `main` constructs each source; `ReaderSpy.read` increments count and delegates; `FileReader` obtains bytes, closes stream, checks length and decodes; the fake checks its stored text; `summarize` computes counts; temporary directory cleanup removes the sample. The two classes are structurally compatible even without a common base class. They are not automatically behaviorally equivalent; establish that next.

## 10. Guided lab — Independent runtime verification

### 10.1 Step 5 — Write tests from requirements (`test_documents.py`)

Before copying this reference suite, write a table with input, expected output/error and rationale. Calculate expected counts by hand. The shared suite uses a temporary file and a fresh fake for every scenario, not one adapter's result as an oracle for the other. Both implementations must be exercised. Use `subTest` so a failing scenario identifies the implementation involved.

```python
import unittest
from pathlib import Path
from tempfile import TemporaryDirectory
from adapters import FileReader, MemoryReader, TextStub, FailureStub, ReaderSpy
from contracts import Reader, InvalidDocument, SourceUnavailable
from report import DocumentReport, summarize

class DocumentTests(unittest.TestCase):
    def test_shared_valid_contract(self) -> None:
        cases = ("", "plain text", " hi\r\nworld ", "বাংলা", "é" * 128, "a" * 256)
        for text in cases:
            with TemporaryDirectory() as directory:
                path = Path(directory) / "sample.txt"
                path.write_bytes(text.encode("utf-8"))
                readers: tuple[Reader, ...] = (FileReader(path), MemoryReader(text))
                for reader in readers:
                    with self.subTest(text_length=len(text), adapter=type(reader).__name__):
                        self.assertEqual(reader.read(), text)
                        self.assertEqual(reader.read(), text)

    def test_shared_missing_contract(self) -> None:
        with TemporaryDirectory() as directory:
            path = Path(directory) / "absent.txt"
            readers: tuple[Reader, ...] = (FileReader(path), MemoryReader(None))
            for reader in readers:
                with self.subTest(adapter=type(reader).__name__):
                    with self.assertRaises(SourceUnavailable):
                        reader.read()

    def test_shared_oversize_contract(self) -> None:
        for text in ("a" * 257, "é" * 129, "a" * 4096):
            with TemporaryDirectory() as directory:
                path = Path(directory) / "large.txt"
                path.write_bytes(text.encode("utf-8"))
                readers: tuple[Reader, ...] = (FileReader(path), MemoryReader(text))
                for reader in readers:
                    with self.subTest(adapter=type(reader).__name__, size=len(text)):
                        with self.assertRaises(InvalidDocument):
                            reader.read()

    def test_invalid_utf8_bytes(self) -> None:
        with TemporaryDirectory() as directory:
            path = Path(directory) / "invalid.txt"
            path.write_bytes(b"\xff")
            with self.assertRaises(InvalidDocument) as error:
                FileReader(path).read()
            self.assertIsInstance(error.exception.__cause__, UnicodeDecodeError)

    def test_unencodable_fake_string(self) -> None:
        with self.assertRaises(InvalidDocument):
            MemoryReader("\ud800").read()

    def test_missing_file_preserves_cause(self) -> None:
        with TemporaryDirectory() as directory:
            with self.assertRaises(SourceUnavailable) as error:
                FileReader(Path(directory) / "absent.txt").read()
            self.assertIsInstance(error.exception.__cause__, FileNotFoundError)

    def test_directory_is_not_document(self) -> None:
        with TemporaryDirectory() as directory:
            with self.assertRaises(SourceUnavailable):
                FileReader(Path(directory)).read()

    def test_fake_independent_state(self) -> None:
        a, b = MemoryReader("old"), MemoryReader("old")
        a.replace("new")
        self.assertEqual(a.read(), "new")
        self.assertEqual(b.read(), "old")
        a.replace(None)
        with self.assertRaises(SourceUnavailable):
            a.read()
        a.replace("")
        self.assertEqual(a.read(), "")

    def test_real_adapter_reloads_on_each_call(self) -> None:
        with TemporaryDirectory() as directory:
            path = Path(directory) / "sample.txt"
            path.write_bytes(b"old")
            reader = FileReader(path)
            self.assertEqual(reader.read(), "old")
            path.write_bytes(b"new")
            self.assertEqual(reader.read(), "new")

    def test_temporary_fixture_cleanup(self) -> None:
        with TemporaryDirectory() as directory:
            path = Path(directory) / "sample.txt"
            path.write_bytes(b"ok")
            self.assertEqual(FileReader(path).read(), "ok")
        self.assertFalse(path.exists())

    def test_report_from_stub(self) -> None:
        self.assertEqual(summarize(TextStub(" hi\nworld ")), DocumentReport(10, 2))

    def test_empty_report(self) -> None:
        self.assertEqual(summarize(TextStub("")), DocumentReport(0, 0))

    def test_unicode_report(self) -> None:
        self.assertEqual(summarize(TextStub("é é")), DocumentReport(3, 2))

    def test_one_read_attempt(self) -> None:
        spy = ReaderSpy(TextStub("a b"))
        self.assertEqual(summarize(spy), DocumentReport(3, 2))
        self.assertEqual(spy.calls, 1)

    def test_unavailable_failure_propagates(self) -> None:
        failure = SourceUnavailable("synthetic")
        spy = ReaderSpy(FailureStub(failure))
        with self.assertRaises(SourceUnavailable) as error:
            summarize(spy)
        self.assertIs(error.exception, failure)
        self.assertEqual(spy.calls, 1)

    def test_invalid_failure_propagates(self) -> None:
        failure = InvalidDocument("synthetic")
        spy = ReaderSpy(FailureStub(failure))
        with self.assertRaises(InvalidDocument) as error:
            summarize(spy)
        self.assertIs(error.exception, failure)
        self.assertEqual(spy.calls, 1)

if __name__ == "__main__":
    unittest.main()
```

From the temporary workspace, run `python main.py` and `python -m unittest -v test_documents`. Expected baseline: 16 test methods pass; each shared test method runs additional subcases. A subtest is not counted as another independently discovered test method. Test counts do not prove line or branch coverage. If you receive a failure, record the scenario and adapter, then reproduce it directly. Do not modify the expected value simply because the implementation disagrees.

### 10.2 Guided variation and trace

1. Before running, predict the report for `"a\tb\n"`: four code points and two words. Add a consumer test with that explicit expectation.
2. Create a 256-byte document containing 127 two-byte characters and two trailing ASCII characters. Design exact boundary data before running. Verify a one-byte increase is rejected by both implementations.
3. Replace a file with invalid bytes after one successful read. Predict the second call and add an independent adapter-specific regression case.
4. Replace a fake's fixture with an empty value after a missing state. Confirm that the error and empty success are distinguishable.

### 10.3 Complexity, memory and cleanup

Let `n` be the number of input bytes for an accepted document; `n ≤ 256`. The real adapter reads at most 257 bytes into its explicit result buffer. Decoding takes linear work in the data read; the library and OS can perform additional buffering and I/O. The fake's early length check prevents encoding more than 256 code points; it does not restrict the memory already held by the caller's fixture. Encoding valid text is linear in the encoded size. `len(text)` is constant-time in ordinary CPython strings, but `split()` scans text and materializes a list and strings, taking linear work and up to linear auxiliary storage in text length. This is theoretical analysis, not a benchmark or a general latency guarantee. At a larger scale, streaming and bounded parsing deserve separate design (M12 and C06). The 256-byte limit is an exercise choice, not a general production threshold.

Close streams deterministically with `with`; temporary directories clean up after each test even on assertion failures under ordinary context-manager exit. Never use actual customer documents or a real service account. Do not execute untrusted plugin classes just to inspect their methods. A protocol is not a sandbox.

## 11. Independent static verification

### 11.1 Set up a reproducible environment

Use a supported patch release in the Python 3.13 series. In a disposable directory run `python --version`, `python -m venv .venv`. Activate on PowerShell with `.\.venv\Scripts\Activate.ps1` (follow your organization's execution-policy rules; do not disable protections); on Linux/macOS with `source .venv/bin/activate`. Alternatively invoke the environment interpreter directly. Record `python -m pip --version`. The checker is not part of Python. For reproducibility with earlier lessons, the historical exercise pin is `mypy==1.15.0`, not a recommendation that it is the newest or most secure version. Install from an approved repository using `python -m pip install "mypy==1.15.0"` only if authorized; record `python -m mypy --version`. If unavailable, mark static verification blocked. If using Pyright instead, record its exact version, Python target and configuration; do not assume identical diagnostic wording or inference.

### 11.2 Positive fixture (`typing_positive.py`)

This fixture exercises nominal and structural compatibility, explicit conformance and the lab providers. `assert_type` communicates the expected static result; it returns its argument unchanged at runtime, so running this file is not a type-checker test.

```python
from abc import ABC, abstractmethod
from pathlib import Path
from tempfile import TemporaryDirectory
from typing import Protocol, assert_type
from contracts import Reader
from adapters import FileReader, MemoryReader, TextStub, ReaderSpy
from report import DocumentReport, summarize

class NominalReader(ABC):
    @abstractmethod
    def read(self) -> str: ...

class DeclaredReader(NominalReader):
    def read(self) -> str:
        return "declared"

class IndependentReader:
    def read(self) -> str:
        return "independent"

class ExplicitReader(Reader):
    def read(self) -> str:
        return "explicit"

class Lookup(Protocol):
    def get(self, key: str) -> object: ...

class WideLookup:
    def get(self, key: object) -> str:
        return str(key)

class Labelled(Protocol):
    @property
    def label(self) -> object: ...

class Label:
    def __init__(self) -> None:
        self.label = "fixture"

def consume_nominal(source: NominalReader) -> str:
    return source.read()

def consume_structural(source: Reader) -> str:
    return source.read()

nominal: NominalReader = DeclaredReader()
assert_type(consume_nominal(nominal), str)
assert_type(consume_structural(IndependentReader()), str)
assert_type(consume_structural(ExplicitReader()), str)
assert_type(consume_structural(nominal), str)
def check_lookup(lookup: Lookup) -> None:
    assert_type(lookup.get("key"), object)

def check_label(label: Labelled) -> None:
    assert_type(label.label, object)

check_lookup(WideLookup())
check_label(Label())

with TemporaryDirectory() as directory:
    path = Path(directory) / "fixture.txt"
    path.write_bytes(b"x y")
    sources: list[Reader] = [FileReader(path), MemoryReader("x y"), TextStub("x y")]
    for source in sources:
        assert_type(summarize(ReaderSpy(source)), DocumentReport)
        assert summarize(source) == DocumentReport(3, 2)
```

The fixture inspects the declared protocol types inside functions receiving the protocol as a parameter. This avoids differences in how checkers narrow annotated local variables after assignment. If a checker reports an unexpected result, distinguish inference differences from conformance failures. Do not silence a legitimate error.

### 11.3 Negative fixture (`typing_negative.py`) — do not execute

The following file is deliberately invalid in static terms. Compile for syntax if desired, but do not execute it. Each N-number identifies an expected rejection; exact wording is checker/version-dependent.

```python
from abc import ABC, abstractmethod
from typing import Protocol, runtime_checkable
from contracts import Reader

class NominalReader(ABC):
    @abstractmethod
    def read(self) -> str: ...

class Unrelated:
    def read(self) -> str:
        return "ok"

nominal: NominalReader = Unrelated()  # N01: nominally unrelated

class WrongReturn:
    def read(self) -> int:
        return 1

wrong_return: Reader = WrongReturn()  # N02: incompatible result

class WrongArguments:
    def read(self, count: int) -> str:
        return "x" * count

wrong_args: Reader = WrongArguments()  # N03: required extra parameter
missing: Reader = object()  # N04: missing method

class Lookup(Protocol):
    def get(self, key: str) -> str: ...

class WrongKeyword:
    def get(self, code: str) -> str:
        return code

wrong_keyword: Lookup = WrongKeyword()  # N05: keyword name mismatch

class Writable(Protocol):
    label: object

class NarrowLabel:
    def __init__(self) -> None:
        self.label: str = "text"

wrong_field: Writable = NarrowLabel()  # N06: writable field invariant

class BadOverride(NominalReader):
    def read(self) -> int:  # N07: incompatible override
        return 1

abstract_instance = NominalReader()  # N08: abstract class
check = isinstance(Unrelated(), Reader)  # N09: protocol not opted in

@runtime_checkable
class DataProtocol(Protocol):
    label: str

subclass_check = issubclass(NarrowLabel, DataProtocol)  # N10: data protocol
```

Run the positive check first:

```bash
python -m mypy --strict --python-version 3.13 contracts.py adapters.py report.py main.py test_documents.py typing_positive.py
```

Expected: zero errors, exit code 0. Then separately run:

```bash
python -m mypy --strict --python-version 3.13 typing_negative.py
```

Expected: nonzero exit code with diagnostics corresponding to N01–N10. Do not use a combined invocation to conclude the positive fixture passed. Compare diagnostics by source line and intent rather than exact wording or count: one defect may yield multiple messages. Check that every marked case actually produced a relevant diagnostic; if one does not, investigate checker configuration and rules. An import failure or syntax error alone is not evidence of intended type rejection. Record the complete command, version, exit code and diagnostics. No broad `# type: ignore`, cast, `Any`, or deletion of failing lines to make the exercise pass.

## 12. Runtime tests must detect incorrect behavior

The ability to distinguish correct and defective implementations is essential. A green test suite that accepts incorrect results is not sufficient. Use a fresh copy of the lab for each controlled defect, change one line, run the targeted test and then restore the original. Never deliberately damage an approved curriculum file.

| Mutation | Expected detection | Why it matters |
|---|---|---|
| M01: replace the fake's missing-value exception with `return ""` | `test_shared_missing_contract` | Missing data is not an empty successful response |
| M02: change file decoder `errors="strict"` to `errors="replace"` | `test_invalid_utf8_bytes` | Lossy decoding silently corrupts text |
| M03: read only `MAX_BYTES` rather than `MAX_BYTES + 1` | `test_shared_oversize_contract` | Truncation can masquerade as complete input |
| M04: add an unnecessary extra `reader.read()` before the existing read | `test_one_read_attempt` | An extra external operation can cost money or change state |

For each mutation capture the failing test name, expected observation, actual observation, root cause and correction. Rerun the entire baseline suite after restoration. These are not tests of all possible defects; they are explicit challenges to the oracles. Keep the shared contract tests protected from mutation. If the tests fail because of unrelated syntax/import errors, fix the experimental setup; that does not count as successful behavioral detection.

## 13. Systematic debugging and interface design review

### 13.1 Investigating a failure

Start at the actual consumer call. Identify the required operation and permitted argument forms, then compare the declared type of the supplied implementation. A method with the right name is not enough. If static checking passes but runtime fails, check the real object type, trace the path and review the documented contract. Is the supplied provider the one you intended? Is its return value valid? Did a fake omit a meaningful failure? Does a runtime shape probe hide a signature mismatch?

| Symptom | Likely cause | Investigation and repair |
|---|---|---|
| Incompatible argument at nominal consumer | Class does not inherit required base | Decide whether the consumer genuinely needs nominal identity or just a structural capability; change design deliberately |
| Protocol mismatch despite matching method name | Wrong parameter, required extra argument or result | Compare signatures including keyword calls; correct implementation or contract |
| Cannot instantiate ABC subclass | Unimplemented abstract member | Complete required behavior; do not delete `@abstractmethod` |
| Runtime protocol check raises `TypeError` | Missing opt-in, data subclass check or parameterized generic | Use the appropriate supported check only when necessary |
| Runtime check succeeds but call fails | Presence is not signature or behavior verification | Check the static interface and run an independent case |
| Fake passes, actual adapter fails | Fixture omits encoding/I/O/operational cases | Run shared suite against actual adapter; add adapter-specific regression |
| Test passes after adding duplicate reads | No interaction oracle where contract requires one attempt | Add spy assertion without checking unnecessary internal details |
| Missing data counted as zero | Incorrect exception translation or silent fallback | Preserve failure contract; test absence separately from emptiness |
| Tests pass only in one order | Shared mutable fixture or environment dependence | Create fresh instances and temporary directories per test |

### 13.2 Trade-offs and refactoring

Start with the simplest useful abstraction. If all consumers require a single pure transformation, a function parameter may be sufficient. If multiple unrelated implementations need a narrow capability, a protocol avoids an artificial hierarchy. If a framework owns initialization and shared lifecycle behavior, an ABC can be appropriate. If no real substitution or testability need exists, a concrete class may be clearest. Do not introduce inheritance to satisfy an arbitrary type checker error without first asking whether that requirement reflects the intended design.

Review the lab's separation: `report.py` imports the consumer contract, not `FileReader`; provider classes can change without rewriting policy. Shared errors describe failures in the domain's vocabulary. The fake uses independent representation and no filesystem. A spy measures a contractual interaction, not internal implementation steps. A complete remote adapter would still require additional retry, timeout, authorization, rate-limit and integration design; none of those is implied by matching `Reader`.

### 13.3 AI-assisted coding verification

If an AI proposes a mock or fake, first write the acceptance table without AI. Ask which real-provider behaviors are intentionally omitted. Inspect the generated code for hard-coded success, a missing error path, excessive casts, broad suppression or tests that merely mirror the implementation. Confirm the actual adapter runs in at least one independent test. Introduce a hidden case yourself (for example a multibyte boundary plus newline) without sharing the expected outcome. Run tests before and after a focused repair; preserve failing output and code diff. Independently explain each test and implement a second fake from memory. Never give AI credentials or production data to generate a fixture. A tool claiming "all tests pass" is not evidence without an actual run and independently checked assertions.

## 14. Independent practice and industry applications

These tasks are deliberately unsolved. Use the same Python 3.13 environment, local synthetic fixtures, independent static-positive and negative cases, runtime tests and evidence record. Do not create new permanent curriculum directories. Keep temporary code and tests in a disposable workspace. No external services or network traffic are required. Each exercise has a narrower contract than a real production system.

### E01 — Feature lookup (beginner/intermediate)

**Purpose:** distinguish nominal from structural compatibility and preserve absence semantics. Prerequisites: Sections 3–5 and dictionaries. Define `FeatureSource.get(key: str) -> float | None` as a protocol and a nominal ABC with the same method. Create an unrelated dictionary fake and an ABC subclass with a separately copied dictionary. A consumer returns `"missing"` when absent and the numeric value otherwise; zero is a valid feature. Keys are trusted nonempty strings; values are finite floats or absent. Validate constructor data if you permit external fixtures; do not claim support for arbitrary JSON.

Expected cases: `{"A": 0.0, "B": 1.5}` → A returns `0.0`, B returns `1.5`, C returns `"missing"`. Changing the original dictionary after construction must not change either source. A wrong-return-type provider (`str`) should be rejected by the checker. Test nominal rejection of an unrelated structural provider and positive compatibility at the protocol call site. **Hints:** (1) separate representation and contract; (2) use `is None`, not truthiness; (3) copy the input mapping once. Average dictionary lookup is constant time under ordinary hashing assumptions; copying requires linear storage. Deliver two providers, a consumer, positive/negative fixtures, independent tests and a dependency sketch. Acceptance: all specified results, isolation, intended diagnostic cases, and an oral explanation of why neither relationship proves valid numeric values.

### E02 — Local dataset manifest reader (intermediate)

**Purpose:** design a shared behavioral contract that includes malformed content and failure. Prerequisites: M07 JSON, Section 8 and the guided lab. Define `ManifestReader.load() -> list[str]`. It returns a new list of nonempty identifiers for a small trusted local JSON file or an in-memory fixture; empty list is valid, missing raises `ManifestUnavailable`, invalid shape raises `InvalidManifest`. Select and document a maximum byte count and item count; read one extra byte before parsing. Explicitly reject non-list data, non-string elements, empty identifiers and oversize content. No dynamic user-controlled paths. A fake may start from a parsed list, but must reject the same shape and item-limit violations that are representable through its input. Treat the raw file byte limit and malformed JSON as representation-specific real-adapter cases unless the fake also stores raw bytes. Do not claim those cases were exercised by a parsed-list fake. No mutation of one returned list may affect later results.

Expected cases: `["A", "B"]` → same ordered list; `[]` → empty; missing → error; `["A", 2]` and `[""]` → invalid; malformed bytes → invalid from real adapter. **Hints:** (1) define error precedence; (2) validate the decoded root and each element before returning; (3) exercise repeated reads and modify the first returned list; (4) use `TemporaryDirectory`. Complexity linear in bytes and elements within your limits; cleanup all temporary files. Deliver contract table, two independent adapters, a shared test suite, at least two adapter-specific tests, checker fixtures, a controlled mutation and evidence. Acceptance requires real-adapter execution and no fabricated success on failures.

### E03 — Offline model-provider interface (intermediate/advanced within lesson scope)

**Purpose:** combine dependency inversion with meaningful stubs, a stateful fake and a spy, without using an actual model. Prerequisites: M11.05 TypedDict, M11.06, Sections 7–12. Define a `Predictor.predict(text: str) -> str` protocol for synthetic labels `"positive"` and `"negative"`. Use a consumer with a documented maximum text length and explicit allowed-result validation. A real local rule adapter may classify text using a deterministic rule (not machine learning); a fake may look up a dictionary of known test strings and raise `PredictionUnavailable` for unknown strings; a fixed stub and failure stub exercise consumer-only paths. Decide whether the fake satisfies the *whole* rule contract or only a narrower fixture contract; do not pretend equivalence if arbitrary input behavior differs. If you choose a shared lookup contract, configure both adapters from a synthetic fixture and define identical absence semantics. Use a spy to assert exactly one attempt. Reject invalid input before calling the provider. A wrong-return-type provider must fail static conformance; a provider returning an unsupported string may pass static conformance but must fail runtime validation.

Expected cases: configured string → expected label; unknown → documented error; empty or oversized input → validation error and zero attempts; provider failure → no fabricated label; provider invalid label → validation failure. **Hints:** separate shared contract scenarios from stub-only tests; record attempt count; use an explicit exception instead of `assert` for boundary validation. No API keys, network, models or token-cost estimates. Complexity depends on rule/lookup and bounded input length; no claim about model quality. Deliver implementation, independent tests for every scenario, two intended checker errors and a mutation demonstrating repeated-call detection. Acceptance: explain what the fake does not establish about a deployed inference service and why a passing runtime protocol check would not make that service trusted.

### 14.1 Industry transfer

| Engineering context | Suitable use | Verification that remains necessary |
|---|---|---|
| Backend services | Repository protocols and memory fakes | Transaction semantics, actual DB integration |
| Data engineering | Source adapters and synthetic fixtures | Format drift, encoding, real pipeline correctness |
| DevOps/SRE | Metrics reader stubs and failure injection | Permissions, timeout, actual telemetry semantics |
| ML/MLOps | Feature-store and model interfaces | Feature consistency, evaluation, serving behavior |
| Generative AI | Offline prompt/provider test doubles | Actual endpoint, model quality, safety, billing and quota |
| Agentic AI | Tool-call spies and deterministic tool stubs | Tool authorization, side effects, workflow recovery |
| AI infrastructure | Storage and scheduler capability boundaries | Real resource limits, concurrency and failure modes |

The common idea is controlled substitution, not an assertion that a fake reproduces all production behavior. Interface design helps isolate expensive or risky collaborators, but it cannot establish production reliability without actual integration evidence.

## 15. Knowledge assessment

Answer before reading the review column or running code. For each answer, supply a small counterexample or executable demonstration where appropriate.

| # | Question | Review answer |
|---:|---|---|
| 1 | What makes a subtype nominal? | Declared class/type relationships, not merely matching member names. |
| 2 | What makes a protocol structural? | Required members have compatible types; inheritance is not mandatory. |
| 3 | Can an unrelated object passed to a nominally annotated function work at runtime? | Yes, if its actual operations succeed; the checker may reject the call. |
| 4 | Does a subclass automatically satisfy behavioral substitutability? | No; it must preserve the promised input, result, error and effect semantics. |
| 5 | What does `@abstractmethod` prevent? | Instantiation of regular subclasses that still have abstract members. |
| 6 | Does it validate an override's signature? | No; use static checking and execution tests. |
| 7 | Does `ABC.register()` add inherited methods? | No; virtual registration affects runtime class checks, not the registered class's MRO. |
| 8 | Can a protocol have a default method? | Yes; explicit subclasses can inherit it, implicit ones still require the member. |
| 9 | Must a protocol be runtime-checkable to type-check calls? | No. |
| 10 | What happens on `isinstance(x, P)` with a non-opted-in protocol? | A runtime `TypeError` in ordinary use. |
| 11 | Can a wrong method signature pass a runtime protocol check? | Yes; it checks member presence, not complete signature compatibility. |
| 12 | Can a protocol with data members be used in `issubclass`? | Not as a data protocol runtime target. |
| 13 | Can you check `isinstance(x, Source[str])`? | No; parameterized generic protocols cannot be used as instance-test targets. |
| 14 | Why might dynamic attributes behave differently from Python 3.11 to 3.12? | Runtime protocol member lookup changed to static lookup in 3.12. |
| 15 | Why is a writable member generally invariant? | Consumers can read and write; a narrower implementation can be corrupted by a permitted wider assignment. |
| 16 | Why can a broader input parameter satisfy a narrower contract? | The implementation accepts every required call, provided the other signature details are compatible. |
| 17 | What is a stub? | A collaborator programmed to produce particular scenario responses or failures. |
| 18 | How does a fake differ? | It implements simplified working behavior, often with local state. |
| 19 | What does a spy add? | Observations of interactions for later verification. |
| 20 | Why test real and fake with shared expectations? | Detect differences in promised behavior while using independent oracles. |
| 21 | Why test the real adapter separately? | Some I/O or representation-specific failures cannot occur in the fake. |
| 22 | Why distinguish an empty document from a missing one? | Empty is a valid successful value; missing is a failure. |
| 23 | Why read one byte beyond the accepted limit? | To detect oversize input rather than silently truncate it. |
| 24 | Why does `"é" * 129` violate a 256-byte limit? | UTF-8 uses two bytes per `é`; total 258 bytes. |
| 25 | Why should `summarize` not call `read` twice? | The contract allows one attempt; extra I/O can change results, effects or cost. |
| 26 | Does running `assert_type` prove static compatibility? | No; a static checker must inspect the code. |
| 27 | What does a successful mutation test establish? | The selected test detects that specific introduced behavioral defect. |
| 28 | When is a protocol unnecessary? | When a direct function or concrete class meets the need without meaningful variation or abstraction benefit. |

## 16. Compatibility, mastery verification and downstream handoff

### 16.1 Version and tooling awareness

| Feature | Baseline / portability note |
|---|---|
| `abc.ABC` | Python 3.4+ helper; abstractness and virtual registration have distinct semantics |
| `typing.Protocol`, `runtime_checkable` | Standard library from Python 3.8 |
| `typing.assert_type` | Python 3.11+ |
| `str \| None` and `A \| B` | Ordinary runtime union syntax from Python 3.10 |
| `list[T]`, `tuple[T, ...]` | Built-in generic expressions from Python 3.9 |
| Runtime protocol lookup and fixed member set | Changed in Python 3.12 |
| `typing_extensions` | Compatible backport versions may expose `Protocol`, `runtime_checkable` and `assert_type` on earlier Python releases; check release support and behavior before use |

Use Python 3.13 for the complete examples. Do not assume importing a backport changes the parser or exactly reproduces all later runtime behavior. Static type-checker results depend on configured target Python, installed stubs, checker version and flags. The lesson's type fixtures and tests are independent; a successful runtime run does not satisfy the static requirement. Older versions are not required for the lab. Where a production package supports multiple interpreters, test each supported combination in its own environment. Full advanced typing diagnostics follow in M11.08.

### 16.2 Completion evidence

| Gate | Required independent evidence |
|---|---|
| G01 | Explain nominal, structural and behavioral compatibility with three distinct counterexamples. |
| G02 | Implement an ABC subclass and an unrelated compatible protocol implementation without copying. |
| G03 | Explain ABC abstractness, virtual registration and inherited protocol defaults. |
| G04 | Show a wrong signature passes a runtime-checkable presence probe but fails a real call; explain unsafe overlap. |
| G05 | Demonstrate compatible and incompatible input/output or writable-member relationships. |
| G06 | Produce a stub, fake and spy; justify their roles. |
| G07 | Run a shared contract suite against both fake and actual local adapter, with independent expected values. |
| G08 | Run adapter-specific encoding, size, missing and cleanup cases; distinguish empty from missing. |
| G09 | Execute positive and negative checker fixtures separately; verify every intended diagnostic. |
| G10 | Detect at least two controlled defects, restore code and rerun the baseline suite. |
| G11 | Independently complete at least one exercise and defend abstraction trade-offs, security assumptions and untested real-world behavior. |

Record the file ID, date, interpreter/build, OS, checker/dependency versions, command and exit code, expected/actual results, failed cases, corrective diff, test evidence and explanation written without AI. If a mandatory criterion cannot be tested, mark it blocked rather than self-certifying completion. Keep evidence free of real data, secrets and private paths. Delete only the disposable workspace you created once evidence is saved. Remediate the smallest failed skill and repeat relevant tests; a green rerun after disabling tests is not evidence.

### 16.3 Next learning dependency

This lesson extends M11.06 and prepares callable contracts (M11.10), diagnostics (M11.08), runtime validation (M11.09) and the module's typed validation contracts project. The file-generation schedule places M11.10 next; the category's learning sequence recommends M11.08–09 before M11.10 and a short closure/decorator preview, with a revisit after M12.05. Follow prerequisites when studying, without renaming or moving files. Advanced ABC and mock-framework work remains with M13.08 and the later testing modules. Do not start the next file or mark this lesson mastered until independent verification and applicable curriculum gates are satisfied.
