# Object Construction in Python: `__new__()` and `__init__()`

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**Subcategory:** `SC01-Object-Construction-Representation-and-Comparison/`  
**Lesson:** 13.01 — `01-init-new-and-object-construction.md`  
**Design inventory:** category 50/69 · module 01/20  
**Learning baseline:** Python 3.13; standard library only  
**Estimated study time:** 2–3 hours, excluding remediation (planning estimate)

## 1. Purpose and learning outcomes

A dependable object should begin its useful life in a valid state. In earlier modules you created classes using `__init__`. Here you will look one level deeper: what occurs before the initializer runs, which object is returned, and how you can control the initial value of an immutable object.

This is the first lesson of the advanced data model module. The data model defines the mechanisms through which Python objects participate in familiar operations, such as construction, comparison, indexing and iteration. Special methods (often called *dunder methods*, because their names begin and end with double underscores) let a class participate in those operations. Construction is the first contract: callers must know what they receive and what can fail.

By the end, you should be able to:

- Trace an ordinary class call from argument evaluation to name binding, distinguishing allocation, creation and initialization.
- Explain the receivers, arguments, return contracts and invocation order of `__new__` and `__init__`.
- Predict whether initialization runs when a creation hook returns a new object, an existing instance, an instance of a subclass, an unrelated value, or raises an exception.
- Implement an immutable `str` subclass that establishes a validated value during creation; preserve subclass identity when appropriate.
- Explain why a subclass initializer must arrange required base initialization and why forwarded arguments must match the receiving hook.
- Design an ordinary initializer, an alternative constructor or a factory instead of overriding `__new__` when it is unnecessary.
- Verify invariants, rejected inputs, independent instance state, construction order and failure behavior with independently specified tests.
- Distinguish Python's documented semantics from implementation-dependent allocation and object lifetime.

These skills support later representation and equality contracts (13.02), rich comparison (13.03), numeric/container objects (13.04–05), cooperative inheritance (13.09), and reconstruction and garbage collection (13.13–14). The module project will use construction to establish a custom collection's valid starting state before adding protocols. Do not implement those protocols prematurely.

### 1.1 Prerequisite check

| Prerequisite | Quick independent diagnostic | Remediation if unsuccessful |
|---|---|---|
| C01 M02, M04–05: names, references, mutability, arguments | Explain why `b = a` does not clone a list; trace positional and keyword arguments. | Review object identity, mutable defaults and argument binding. |
| C02 M06: exceptions and validation | Write a function rejecting a negative quantity with `ValueError`. | Review explicit checks and tracebacks. |
| M10.01–04: classes, `self`, class methods, alternative constructors | Hand-write a class with two independently initialized instances and a `classmethod` constructor. | Revisit M10.02–04. |
| M10.06–07: inheritance and `super()` | Trace base and child initialization with one `super().__init__` call. | Revisit M10.07. |
| M11.04, M11.09: `Self`, static vs runtime | Explain whether `value: str` prevents a caller passing an integer. | Review annotations and explicit validation. |
| M12: resource ownership | Explain why `with` is preferable to depending on object destruction to close a file. | Revisit M12.06–07. |
| M08/M09 basics and Computer Fundamentals | Run a local script and a unit test; distinguish a Python object reference from a physical memory address. | Review environment/testing and memory fundamentals. |

Pass the diagnostics before progressing; the ordering of the curriculum alone is not evidence of mastery.

### 1.2 Study method and environment

Read one section at a time. Predict the output on paper, hand-type the example, run it, compare observations, deliberately introduce a small defect in a disposable copy, repair it, and explain the outcome without assistance. Complete the independent activities before opening any external solution.

Use a fresh, user-owned local working directory outside the curriculum tree. No additional permanent curriculum directories are required. Save each fenced Python example to a separate temporary `.py` file unless explicitly instructed otherwise. Use an installed trusted Python 3.13 patch release. Run `python --version` (or `python3 --version` on systems using that name); on Windows `py -3.13` is an alternative launcher. Use the same interpreter for every command. A virtual environment (`python -m venv .venv`) is optional for this standard-library-only lesson; if creating one, use the activation procedure from M08. No administrator permissions, package installations, API calls, GPU, network, or real data are required.

All demonstrations use short synthetic strings or tiny lists; run normally, not with `-O`, and expect each to finish within a few seconds. Stop an unexpected loop using Ctrl+C. Do not paste unreviewed code or secrets into scripts. After recording your evidence, remove only the scratch files you created if no longer needed. Do not delete curriculum files. Output blocks below describe **expected** outcomes; record your actual output separately.

## 2. First principles: the two phases of construction

Imagine an order form. Before you can fill it in, the form must exist. Creating the form and filling in its fields are separate operations. The analogy is useful for ordinary mutable objects; for immutable values, the value itself must already be established at creation.

| Term | Meaning in this lesson |
|---|---|
| Class | A type object describing behavior and the kinds of instances it can produce. |
| Instance | A particular object belonging to a class or a subclass. |
| Instantiation | Calling a class to obtain an object under its construction contract. |
| Allocation | Obtaining storage needed to represent an object; the exact mechanism is implementation-specific. |
| Creation | Producing or selecting the object to return from `__new__`. It need not allocate a fresh instance. |
| Initialization | Establishing application state on the returned instance using `__init__`, when applicable. |
| Invariant | A condition that a valid object must maintain at the relevant public interface boundaries. |
| Factory | A function or method that explicitly returns a constructed object, possibly choosing its implementation. |

A class statement defines a class object. Calling that class is a separate operation that normally produces an instance. A variable holds a reference to an object; assigning another variable does not allocate a second instance. Identity (`is`) and value equality (`==`) are distinct; their full contracts belong to 13.02.

### 2.1 Start with the familiar initializer

```python
class Job:
    def __init__(self, name: str) -> None:
        if not isinstance(name, str):
            raise TypeError("name must be a string")
        if not name.strip():
            raise ValueError("name must not be blank")
        self.name = name.strip()
        self.tags: list[str] = []

first = Job(" import ")
second = Job("validate")
first.tags.append("ready")
print(first.name, first.tags)
print(second.name, second.tags)
print(first is second)
```

Expected output:

```text
import ['ready']
validate []
False
```

The class does not explicitly define `__new__`; it uses the inherited creation mechanism. `__init__` receives the instance that already exists and sets attributes. The list expression is evaluated inside each initializer call, so the two jobs own separate lists.

```text
first  ──> Job instance A ──> tags list A ['ready']
second ──> Job instance B ──> tags list B []
                  both share class-defined methods
```

There is no reason to override creation for this example. Note that `name` is validated at construction; because it is a public mutable attribute, the class does not enforce its nonblank condition against later arbitrary assignments. Establish a mutation contract separately if needed (13.06). Type annotations communicate expectations but do not validate values automatically.

## 3. The normal class-call protocol

For ordinary classes using the standard class-call machinery, the call `result = Example(arg, flag=True)` has this conceptual sequence:

```text
Evaluate callable and argument expressions
                  |
                  v
      Standard class-call machinery
                  |
                  v
        __new__(Example, arg, flag=True)
                  |
       raises? -- yes --> propagate exception
                  |
                 no
                  v
              object returned
                  |
         Actual instance of Example
         or of a subclass of Example?
              /            \
            yes             no
             |               |
             v               |
       returned object's     |
       initializer invoked   |
       with original args    |
             |               |
       raises / non-None?    |
       yes --> exception     |
             | no            |
             +-------+-------+
                     v
            return object to caller
                     |
                     v
             bind name result
```

For an ordinary class, the controlling call is supplied by `type`, the usual metaclass (the type of the class object). Its role is orchestration, not a method on the new instance. A custom metaclass may change this process; full metaclass design is deferred to M26. The diagram is a language-level mental model, not executable pseudocode or a complete interpreter implementation. In particular, the subtype condition concerns actual inheritance; do not replace it with arbitrary user-customizable `isinstance` logic.

### 3.1 `__new__`: choose or create the object

A typical signature is `def __new__(cls, ...):`. Python treats the method specially as static; no `@staticmethod` or `@classmethod` decoration is necessary. During normal construction the machinery passes the requested class explicitly as `cls`. The name `cls` is conventional, not a reserved word. The remaining arguments are the arguments of the class call.

For an ordinary user-defined class based on `object`, `super().__new__(cls)` normally creates the instance without forwarding domain-specific arguments. For a subclass of an immutable built-in type, the corresponding base creation hook usually needs the value to construct (for example `str.__new__(cls, text)`). Know the signature of the next implementation; never forward arguments indiscriminately.

Return the object that should be used as the construction result, usually an actual instance of `cls`. Returning an unrelated object is possible, but changes the API substantially. `Self` (from `typing`, available since Python 3.11) is a useful annotation for the ordinary case where the result belongs to the receiver class. Do not annotate an unrelated return as `Self`.

### 3.2 `__init__`: initialize existing state

A typical signature is `def __init__(self, ... ) -> None:`. The object selected by creation is the receiver. Return normally with no value (implicit `None`) or use `return None`. Returning any other value during normal construction causes `TypeError`; it does not replace the newly created object. If validation fails, raise a suitable exception instead.

| Question | `__new__` | `__init__` |
|---|---|---|
| First parameter | `cls`, requested class | `self`, selected instance |
| Main responsibility | Produce/select the object; establish immutable base value | Establish instance state and invariants |
| Normal return | Instance of requested class or subclass | `None` |
| Can return a different object? | Yes, though surprising for public APIs | No |
| Called in every class call? | Under standard machinery, creation is attempted | Only if creation succeeds and returns an actual instance of the requested class or subclass |
| Typical override? | Rare, especially immutable built-in subclasses | Common |

### 3.3 Worked trace: arguments, order and identity

```python
from typing import Self

class Trace:
    def __new__(cls, name: str, *, priority: int = 0) -> Self:
        print("new", cls.__name__, name, priority)
        obj = super().__new__(cls)
        print("allocated", vars(obj))
        return obj

    def __init__(self, name: str, *, priority: int = 0) -> None:
        print("init", name, priority)
        self.name = name
        self.priority = priority
        print("initialized", vars(self))

item = Trace("ingest", priority=2)
print("caller", item.name, item.priority)
```

Expected output:

```text
new Trace ingest 2
allocated {}
init ingest 2
initialized {'name': 'ingest', 'priority': 2}
caller ingest 2
```

| Step | Receiver or value | Explanation |
|---|---|---|
| 1 | `Trace` | The class call supplies `"ingest"` and keyword `priority=2`. |
| 2 | `cls = Trace` | `__new__` receives both arguments. |
| 3 | `obj` | The base allocator produces an instance; this ordinary class has an empty instance namespace at this point. |
| 4 | `self = obj` | The initializer receives that object and the original arguments, not a transformed argument list returned from creation. |
| 5 | `item` | The class call returns the initialized instance and assignment binds the name. |

`vars(obj)` is useful for this example because the object has an instance dictionary; it is not a universal way to inspect every Python object (see 13.12). Do not infer a byte layout or exact allocation cost from this trace. The annotation `Self` does not enforce that the actual return value has that type.

## 4. When initialization runs — and when it does not

### 4.1 Unrelated return and accidental missing return

```python
class Substitute:
    def __new__(cls):
        print("new")
        return "fallback"

    def __init__(self):
        print("init")

class MissingReturn:
    def __new__(cls):
        super().__new__(cls)  # intentional defect: no return

    def __init__(self):
        print("unexpected init")

value = Substitute()
print(type(value).__name__, value)
print(MissingReturn() is None)
```

Expected output:

```text
new
str fallback
True
```

An unrelated result is returned directly; the requested class's initializer is not invoked. The second example accidentally returns `None` from its creation hook. Python does not automatically repair that mistake by returning the allocated object. This is different from the correct implicit `None` returned by an initializer. These are intentionally unusual runtime demonstrations, not models for a normal typed constructor API.

### 4.2 A returned subclass still qualifies

```python
class Parent:
    def __new__(cls, name):
        print("new", cls.__name__)
        if cls is Parent:
            return object.__new__(Child)
        return object.__new__(cls)

    def __init__(self, name):
        print("parent init")
        self.name = name

class Child(Parent):
    def __init__(self, name):
        print("child init")
        super().__init__(name)

result = Parent("sample")
print(type(result).__name__, result.name)
```

Expected output:

```text
new Parent
child init
parent init
Child sample
```

The subtype is a real instance of `Parent`. The returned object's initializer is used; `Child.__init__` explicitly delegates to its base initializer. The explicit `object.__new__(Child)` in this controlled demonstration avoids recursively calling `Parent(...)`. In production, choose a clearly named factory for this selection instead of silently changing class-call expectations. Never assume that `type(result) is Parent` holds for every valid subtype.

### 4.3 Existing instance: initialization can run again

```python
class Reused:
    _cached = None

    def __new__(cls, label):
        if cls._cached is None:
            cls._cached = super().__new__(cls)
        return cls._cached

    def __init__(self, label):
        print("init", label)
        self.label = label

first = Reused("A")
second = Reused("B")
print(first is second, first.label, second.label)
```

Expected output:

```text
init A
init B
True B B
```

This is a deliberately poor design, not a singleton recipe. The standard class-call machinery does not check whether an instance is fresh or was already initialized. Both names now refer to one mutable object. Inheritance and concurrent access can introduce additional failures; a subclass may inherit an unsuitable cache. Worse, caching inside creation can publish an object before initialization succeeds. Prefer explicit ownership, a normal factory or dependency injection. Do not implement a global singleton or unbounded cache in this lesson.

### 4.4 Explicit hook invocation bypasses orchestration

```python
class Record:
    def __init__(self, key):
        self.key = key

raw = Record.__new__(Record)
print(hasattr(raw, "key"))
raw.__init__("R1")
print(raw.key)
raw.__init__("R2")
print(raw.key)
```

Expected output:

```text
False
R1
R2
```

Calling `__new__` directly is not the same operation as calling the class. Calling an initializer directly does not allocate a new instance. This experiment illustrates partial state and repeated initialization. Do not use it as an application construction strategy. Reconstruction mechanisms can bypass the normal initializer, but their exact contracts belong to 13.13; never unpickle untrusted data.

### 4.5 Exceptions and failed assignment

```python
class Failing:
    def __new__(cls, phase):
        print("new")
        if phase == "new":
            raise ValueError("creation rejected")
        return super().__new__(cls)

    def __init__(self, phase):
        print("init")
        raise ValueError("initialization rejected")

for phase in ("new", "init"):
    result = "unchanged"
    try:
        result = Failing(phase)
    except ValueError as exc:
        print(str(exc), result)
```

Expected output:

```text
new
creation rejected unchanged
new
init
initialization rejected unchanged
```

If creation raises, initialization is not reached. If initialization raises, the normal class call does not return successfully. The existing name is not replaced by the failed right-hand expression. This is not a transactional rollback of arbitrary side effects: the failed object could remain reachable through another reference, and external changes are not undone automatically. Validate before publishing references or acquiring expensive resources. If acquisition is necessary, use explicit cleanup (M12.07); do not depend on garbage collection.

## 5. Inheritance, argument forwarding and object invariants

For single inheritance, a subclass without its own creation or initialization hook normally inherits the applicable one. When overriding a hook, respect the contract of the next class in the method resolution order (MRO). `super()` delegates along that order, not invariably to a hard-coded parent. Full cooperative multiple inheritance and C3 are covered in 13.09.

```python
class BaseRecord:
    def __init__(self, key: str) -> None:
        if not isinstance(key, str):
            raise TypeError("key must be text")
        if not key.strip():
            raise ValueError("key must not be blank")
        self.key = key.strip()

class ScoredRecord(BaseRecord):
    def __init__(self, key: str, score: int) -> None:
        if type(score) is not int:
            raise TypeError("score must be an integer, not bool")
        if not 0 <= score <= 100:
            raise ValueError("score must be 0..100")
        super().__init__(key)
        self.score = score

record = ScoredRecord("R7", 100)
print(record.key, record.score)
print([cls.__name__ for cls in ScoredRecord.__mro__])
```

Expected output:

```text
R7 100
['ScoredRecord', 'BaseRecord', 'object']
```

The child validates its own score and forwards only `key` to the base initializer. Both required attributes exist on the same object. A separate base instance is not constructed. Rejecting `bool` is an explicit domain policy because `bool` is a subclass of `int`. A wrong type raises `TypeError`, and an unsupported value of the correct type raises `ValueError` in this example.

If `super().__init__(key)` is removed, the call might succeed but the inherited `key` invariant would be broken. If a subclass adds incompatible mandatory parameters, it may no longer be substitutable at construction sites; document the changed interface or use a separate factory.

## 6. Immutable object construction

### 6.1 Why `__init__` cannot change a string's value

A string's character sequence is immutable. Methods like `.upper()` produce a string result; they do not rewrite the original object's sequence. An initializer can attach metadata to a normal `str` subclass that supports attributes, but that cannot change the inherited string payload. In a subclass of an immutable built-in, use the base creation hook to establish that payload.

```python
class WrongUpper(str):
    def __init__(self, value):
        value = value.upper()  # intentional defect: local name only

class Upper(str):
    def __new__(cls, value):
        return super().__new__(cls, value.upper())

wrong = WrongUpper("a")
right = Upper("a")
print(wrong, right)
print(type(right).__name__, isinstance(right, Upper))
```

Expected output:

```text
a A
Upper True
```

In `Upper`, the base `str` creation hook receives the requested subclass and the transformed text. It creates the correct string value from the beginning. Returning `value.upper()` directly would ordinarily return a plain `str`, not an `Upper`. This is the essential example for the roadmap. It is intentionally minimal; the next implementation defines a full input contract.

### 6.2 A validated immutable identifier — from requirements to code

A dataset registry needs canonical identifiers. For this local example, define a narrow ASCII contract before choosing a class:

- Input: an exact built-in `str`, at most 64 characters, before trimming. Reject other types including string subclasses at this trust boundary by design. This avoids silently accepting objects with customized behavior. In a trusted application a broader `isinstance` policy may be reasonable.
- Trim leading/trailing whitespace, require 1–32 ASCII letters/digits/underscores, then uppercase. Reject internal spaces, Unicode identifier characters, punctuation and empty results. Trimming uses Python's standard whitespace semantics, including some Unicode whitespace; only the trimmed identifier must be ASCII.
- Output: a `DatasetId`, or an actual subclass if called through that subclass using inherited compatible behavior. The underlying text remains immutable. The contract does not claim all additional subclass attributes or arbitrary operations preserve it.
- `TypeError` for wrong input type, `ValueError` for invalid length/content. No network requests, I/O, global registration or secret-bearing error messages.

```python
from typing import Self


def normalize_dataset_id(raw: object) -> str:
    if type(raw) is not str:
        raise TypeError("dataset ID must be a plain string")
    if len(raw) > 64:
        raise ValueError("dataset ID input too long")
    text = raw.strip()
    if not 1 <= len(text) <= 32:
        raise ValueError("dataset ID length must be 1..32")
    if not text.isascii() or not all(
        char.isalnum() or char == "_" for char in text
    ):
        raise ValueError("dataset ID contains unsupported characters")
    return text.upper()


class DatasetId(str):
    def __new__(cls, raw: object) -> Self:
        normalized = normalize_dataset_id(raw)
        return super().__new__(cls, normalized)


class TrainingId(DatasetId):
    pass

identifier = DatasetId(" train_01 ")
training = TrainingId(" eval_02 ")
print(identifier, type(identifier).__name__)
print(training, type(training).__name__)
print(type(identifier.lower()).__name__)
```

Expected output:

```text
TRAIN_01 DatasetId
EVAL_02 TrainingId
str
```

Walkthrough: the validation function checks the input type and bounds before processing; it checks ASCII before uppercasing to avoid Unicode transformations widening or changing the accepted alphabet. Then `str.__new__` (reached via `super`) receives the final text and the requested class. No custom initializer is necessary. The `TrainingId` call demonstrates why passing `cls` rather than hard-coding `DatasetId` matters. Inherited operations such as `.lower()` can return ordinary strings; a `str` subclass is not a closed algebra of validated values. Revalidate any transformed text before using it as a domain ID. This policy is a synthetic application choice, not a universal identifier specification.

**Invariant on successful ordinary construction:** the text matches the defined canonical alphabet and length, and the result belongs to the requested class or a compatible subclass. This is an ordinary API guarantee, not a security barrier against deliberate bypass by code with access to Python internals, such as direct base-hook calls. Do not equate a nominal type with authorization, uniqueness, or proof that untrusted data was validated.

### 6.3 Cost and memory reasoning

Let `n` be the length of an accepted raw input (bounded by 64 here). Trimming, checking characters, and uppercasing involve at most linear work in `n` for this ASCII policy. Temporary normalized strings and the result require at most linear additional space in the usual implementation model. Inputs exceeding the raw bound are rejected before those scans. This is an algorithmic upper-bound reasoning model, not a measured allocator or latency guarantee. For fixed-size job fields, assignment alone has constant work in the number of fields; if validating or copying a collection of `n` elements, the relevant work may instead grow with `n`. No universal complexity applies to arbitrary user-defined construction hooks.

An object occupies runtime-managed storage and may contain references to other objects. Python does not prescribe exact byte layout, reuse policy, or cleanup timing. CPython implements creation and initialization through type-level machinery, but exact allocator internals and build-dependent costs belong to M27. Do not assume an object must be newly allocated because a class was called, or that removing a name immediately destroys an object. No memory benchmarking is necessary here; slots, garbage collection and profiling have dedicated later lessons.

## 7. Engineering design: select the simplest construction API

| Requirement | Preferred first option | Reason/trade-off |
|---|---|---|
| Set mutable instance fields and validate values | `__init__` | Explicit familiar contract; no creation override. |
| Parse another representation of the same model | Named `@classmethod` | Self-documenting alternate input, can delegate to `cls(...)`. |
| Return a normalized built-in value | Plain function | No subclass semantics or extra API surface. |
| Need an immutable built-in subtype with specialized initial value | `__new__` | Can establish base value before initialization; test subclass behavior. |
| Select implementation or reuse an existing object | Explicit factory | Makes return types, ownership, cache policy and failure visible. |
| Acquire a network client, GPU model or database connection | Explicit factory and resource scope | Avoid hidden expensive side effects and provide deterministic cleanup. |

```python
class Task:
    def __init__(self, name: str) -> None:
        if not isinstance(name, str):
            raise TypeError("name must be text")
        if not name.strip():
            raise ValueError("name cannot be blank")
        self.name = name.strip()

    @classmethod
    def from_line(cls, line: str):
        prefix, separator, name = line.partition(":")
        if prefix != "task" or not separator:
            raise ValueError("expected task:<name>")
        return cls(name)

class LocalTask(Task):
    pass


def make_label(value: str) -> str:
    return value.strip().upper()

print(LocalTask.from_line("task: ingest ").name)
print(type(LocalTask.from_line("task: ingest")).__name__)
print(make_label(" eval_01 "))
```

Expected output:

```text
ingest
LocalTask
EVAL_01
```

`from_line` intentionally assumes a string at its trusted internal call site; if exposed to untrusted input, add a type and size check before parsing. Its named API explains where parsing occurs. `make_label` is a simple transformation, not a substitute for the stricter `DatasetId` validation contract. If only canonical text is required, use `normalize_dataset_id` as a factory function returning plain `str` rather than requiring a subtype. A constructor's return type, failure behavior and normalization policy are public contract decisions; changing them may break callers.

### 7.1 Industry transfer

| Domain | Example application of construction principles |
|---|---|
| Software/backend engineering | Validate request or domain record inputs before publishing state; use named parsing factories. |
| Data engineering | Normalize dataset identifiers and verify initial schema metadata before pipeline execution. |
| ML/MLOps | Build valid model configurations without loading weights in the initializer; make loading an explicit operation. |
| Generative AI/agent engineering | Separate a provider adapter's validated local configuration from opening remote API clients; do not store secrets in diagnostic messages. |
| DevOps/platform/AI infrastructure | Separate a job or resource specification from acquiring the actual resource; bound retries and cleanup elsewhere. |

These are illustrative design applications, not claims about specific frameworks or production deployments. A named factory also makes testing failure paths easier. Avoid inventing complex subclassing or metaclasses merely to demonstrate skill.

## 8. Guided coding lab A — trace, predict and repair

**Difficulty:** beginner-to-intermediate for Module 13. **Goal:** verify the construction protocol and diagnose failures. **Prerequisites:** Sections 2–5, basic exceptions and test assertions. **Tools:** the local Python 3.13 interpreter, editor, no external packages. **Related lesson:** 13.01.

**Problem and requirements:** implement a `Ticket` class with independent state, construction events and an explicit positive integer count contract. The ordinary class call must return an actual `Ticket`. Capture the event sequence in a small local list, with no external registration or persistent side effects. Type annotations are descriptive; use explicit validation. The exercise intentionally records entry events before checking values so failure order can be observed. Keep inputs synthetic and fewer than 10 calls per run.

```python
from typing import Self

trace: list[str] = []

class Ticket:
    def __new__(cls, count: int) -> Self:
        trace.append("new")
        return super().__new__(cls)

    def __init__(self, count: int) -> None:
        trace.append("init")
        if type(count) is not int:
            raise TypeError("count must be an integer")
        if count <= 0:
            raise ValueError("count must be positive")
        self.count = count
        self.notes: list[str] = []

one = Ticket(1)
two = Ticket(2)
one.notes.append("checked")
assert trace == ["new", "init", "new", "init"]
assert one is not two and two.notes == []
try:
    Ticket(0)
except ValueError:
    assert trace[-2:] == ["new", "init"]
else:
    raise AssertionError("zero must be rejected")
print("guided checks passed")
```

Expected output: `guided checks passed`. The events are a teaching instrument, not a production registry. The assertions check the demonstration; the explicit exceptions enforce the input contract.

**Guided activities:** trace both valid calls; draw the two objects and their independent lists. In a disposable copy, replace `return super().__new__(cls)` with `super().__new__(cls)` and observe the failed behavior. Restore it. Then change the initializer's return to `return self` and observe `TypeError`; restore it. Remove `self.notes` initialization and predict the symptom before running. Do not change the assertions just to make the script pass. For invalid count `True`, wrong type `"2"`, negative count and missing argument, write checks independently. Investigate exact exceptions rather than relying on message text. If a failure happens before the body starts, the trace might differ; predict which hook signature rejects it.

**Graduated hints:** first inspect the return of `__new__`; then inspect the initializer signature and its return; finally compare `type(one)`, `one is two` and `vars(one)` in the restored valid case.

**Acceptance:** two new instances, independent note lists, exact normal event order, correct rejection of zero/negative/wrong type and missing arguments, and a failing defective variant followed by passing restored code. Record code, predictions, actual output, error class, root cause and minimal repair. Time/space of this bounded lab are small; the trace list grows with calls, which is why it must not become a permanent global production log. No acquired resources need cleanup beyond scratch files.

## 9. Guided coding lab B — automated construction tests

**Difficulty:** intermediate. **Purpose:** verify the immutable identifier implementation and construction-specific edge cases. **Prerequisites:** Section 6 and M09 unit testing. **Setup:** in the scratch directory, copy the definitions of `normalize_dataset_id`, `DatasetId`, and `TrainingId` from Section 6.2 into `dataset_id.py`, without the demonstration calls. Save the following as `test_dataset_id.py` in the same directory. These filenames are scratch instructions only, not additions to the curriculum tree.

The contract is exactly Section 6.2. A successful call yields canonical text of the appropriate type; invalid input produces the agreed exception. The test oracle is specified independently of the normalization implementation. Compare literal expected values, not results calculated by invoking the implementation under test.

```python
import unittest

from dataset_id import DatasetId, TrainingId, normalize_dataset_id


class DatasetIdTests(unittest.TestCase):
    def test_normalizes(self):
        result = DatasetId(" train_01 ")
        self.assertIs(type(result), DatasetId)
        self.assertEqual(str(result), "TRAIN_01")

    def test_subclass(self):
        result = TrainingId("eval_02")
        self.assertIs(type(result), TrainingId)
        self.assertEqual(str(result), "EVAL_02")

    def test_minimum_length(self):
        self.assertEqual(DatasetId("a"), "A")

    def test_maximum_length(self):
        self.assertEqual(DatasetId("a" * 32), "A" * 32)

    def test_raw_limit(self):
        self.assertEqual(DatasetId(" " * 63 + "a"), "A")
        with self.assertRaises(ValueError):
            DatasetId(" " * 64 + "a")

    def test_invalid_value(self):
        for value in ("", "   ", "a b", "a-b", "é", "ß", "a" * 33):
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    DatasetId(value)

    def test_wrong_type(self):
        for value in (None, 7, True, b"a", ["a"], DatasetId("A")):
            with self.subTest(value=value):
                with self.assertRaises(TypeError):
                    DatasetId(value)

    def test_plain_factory(self):
        result = normalize_dataset_id(" ab_3 ")
        self.assertIs(type(result), str)
        self.assertEqual(result, "AB_3")

    def test_transformation_not_closed(self):
        original = DatasetId("AB")
        changed = original.lower()
        self.assertEqual(original, "AB")
        self.assertEqual(changed, "ab")
        self.assertIs(type(changed), str)


if __name__ == "__main__":
    unittest.main()
```

Run `python -m unittest -v test_dataset_id` from the scratch directory. Expected summary: 9 tests, all passing; elapsed time is environment-dependent. The tests use standard-library `unittest`, not `pytest`. `assertRaises` checks exception type, and `subTest` identifies individual failing inputs without weakening the oracle. Tests exercise public behavior and intentionally check concrete type because preserving requested subclass identity is part of the specified contract.

**Independent test extension:** add a case for Unicode whitespace at the edges, a leading underscore, and an input with a newline inside. State the expected result before running. Make a disposable copy and remove `.upper()` from the normalization result; observe at least one failure, then restore and rerun. Another mutation should replace `cls` with `DatasetId` in the base creation call; explain which test detects it. Do not alter the original tests during mutation checks. For optional static review, use the already configured M11 checker, if available, on `dataset_id.py` alone (for example `python -m mypy --strict --python-version 3.13 dataset_id.py`); verify expected diagnostics instead of suppressing them. This lesson does not require installing a checker. Static annotations and runtime tests address different questions. The `object` input annotation intentionally accepts arbitrary incoming data statically so that runtime validation can reject unsupported inputs.

**Acceptance and evidence:** nine tests pass, independent cases match the written contract, injected defects are detected, correct code is restored, and you can explain why validation is in the creation path. Record Python version, command, exit status, test count, failures from mutant variants, restored output and any unavailable checker. Synthetic data only, no network or resource cleanup other than scratch files. The algorithmic bounds in Section 6.3 apply; keep tests within the stated small input bounds except for the deliberate 65-character rejection.

## 10. Systematic debugging and design review

| Symptom | Likely cause | Diagnostic and correction |
|---|---|---|
| Class call returns `None` | Missing `return` in `__new__` | Inspect returned value; return the allocated instance. |
| `TypeError` after initializer finishes | Non-`None` return from `__init__` | Remove value return, use `-> None`. |
| `TypeError` during creation | Incompatible argument forwarding | Compare signatures; for `object.__new__` pass `cls` in a normal custom class; immutable base may require value. |
| Attribute missing on valid-looking result | Base initialization skipped or direct creation | Verify actual type, inspect available state, arrange required base initialization. |
| String remains lowercase | Transformation in `__init__` or local rebinding | Construct transformed payload through base `__new__`. |
| Subclass call returns base type | Hard-coded class in creation hook | Pass `cls`; test subclass explicitly. |
| Initializer never runs | Creation failed or returned unrelated object | Trace both hooks, inspect actual return; use an explicit factory if intentional. |
| State unexpectedly changes across calls | Existing instance reused or shared mutable default | Compare identity and state; remove hidden reuse and use independent defaults. |
| Recursion error | Calling `cls(...)` recursively from `__new__` | Delegate to appropriate base creation hook instead. |
| Resource left open after construction fails | Acquisition/publishing before successful validation | Move acquisition into an explicit managed scope, validate first, clean up on failure. |

Use this investigation sequence: reproduce minimally; capture traceback and inputs (synthetic/redacted); identify which phase ran; verify the actual return type and argument forwarding; formulate a hypothesis; add a regression test before repairing; rerun unchanged tests after the correction. Exception messages can vary by interpreter version; check meaningful exception types and state instead of exact error prose.

**Review checklist:** Can ordinary initialization solve the requirement? Does creation return the promised type? Are all mandatory fields established before publication? Is the base call correct? Are types and values validated at the appropriate boundary? Are per-instance mutable fields independent? Are side effects explicit, cleanup deterministic, secrets excluded and input sizes bounded? Do tests detect wrong value, wrong type and repeated initialization? Is the design still readable to an engineer unfamiliar with the class?

## 11. Independent practice — do not consult complete solutions

Complete these exercises in temporary files, not permanent curriculum directories. Each is bounded, standard-library-only, and uses synthetic data. Make a written prediction and test plan first. For runtime validation use explicit exceptions, not `assert` statements; use assertions or `unittest` for tests. No external I/O, package installs, resource acquisition or metaclass implementations are required. If stuck, consult the graded hints one at a time. Static checking is optional with the preconfigured checker from M11; label unavailable verification honestly. Stop an unintended recursion/loop; retain only needed evidence.

### Exercise I1 — ordinary job specification (foundational)

**Goal and prerequisites:** Sections 2–5; design an initializer without `__new__`. **Contract:** `BatchJob(name, batch_size)` accepts a nonblank plain string of raw length at most 32, strips it, accepts an exact integer from 1 through 128 inclusive, and creates an independent empty notes list. Wrong type → `TypeError`; blank/length/range violation → `ValueError`. Expose `name`, `batch_size`, `notes`; maintain valid state through normal construction (no promise about arbitrary later attribute assignments). Do not register jobs globally.

| Case | Expected |
|---|---|
| `(" train ", 1)` | name `train`, size 1, empty notes |
| `("eval", 128)` | valid, size 128 |
| `("", 1)`, `("a", 0)`, `("a", 129)` | `ValueError` |
| `("a", True)`, `(7, 1)`, `("a", "1")` | `TypeError` |
| Two successful calls | distinct instances and notes lists |

Decompose into type checks, value checks and assignments. Trace the names and list references. **Hints:** start with the M10 initializer; apply the range policy before storing; create the list inside the initializer. Include a length-boundary case (32 and 33 characters), missing argument and whitespace-only case. Complexity: bounded text validation, constant number of fields and one new small list per instance. **Deliverables/acceptance:** implementation, independently written tests for all listed cases, diagram, explanation of why custom allocation is unnecessary. No cleanup besides scratch files.

### Exercise I2 — immutable port number (intermediate)

**Goal and prerequisites:** Sections 3, 5–6; create an `int` subclass `PortNumber`. **Contract:** accept only exact integers from 1 to 65535; wrong type → `TypeError`, out-of-range → `ValueError`. Preserve the requested class with an inherited compatible `__new__`; add `ServicePort(PortNumber)` with no override to test inheritance. Do not coerce strings/floats, and do not open network sockets. `PortNumber(443)` must have integer value 443 and exact type `PortNumber`; `ServicePort(80)` must have exact type `ServicePort` and value 80. Values 1 and 65535 succeed; 0, -1 and 65536 fail; `True`, `"443"`, `443.0`, and `None` fail with `TypeError`.

Design before coding: decide where the numerical payload is established, what base arguments are needed, and how validation happens before creation. Draw the class-call trace. **Hints:** an `int` cannot be changed by assigning a local variable in an initializer; look at the immutable text example; forward the actual requested class to the integer base creation hook. Also investigate the type of an arithmetic result, without requiring subtype closure (numeric protocol semantics are deferred to 13.05). Cost: range is bounded for accepted values; no measured allocation claim. **Deliverables/acceptance:** code, tests for all cases plus missing argument, a trace, one mutant that fails, and a short comparison to a plain `validate_port` function. No networking or cleanup beyond scratch files.

### Exercise I3 — diagnose a broken inherited initializer (intermediate)

**Goal:** preserve a documented base-state contract. **Prerequisites:** Section 5 and M10.07. Consider a parent record requiring a nonempty key; a child record adds a nonnegative integer count but overrides initialization without setting the key. Design the faulty example yourself, show a valid-looking child that fails when the key is read, then repair it. Reject a missing/blank key and a negative count; choose and document type rules (including `bool`). Define input/output cases before writing the code. Use two instances to check state independence. **Hints:** inspect `vars` for these ordinary classes; the parent initializer does not run automatically when overridden; delegate along `super()` with the matching argument. **Acceptance:** failing characterization test for the missing key, repaired unchanged test, valid boundary count 0, invalid negative and wrong types, explanation of one shared object instead of a separate base object. Record any exceptions. Work is bounded and purely local.

### Exercise I4 — factory design and repeated initialization (advanced reasoning)

**Goal:** choose a simpler API and avoid hidden reuse. **Prerequisites:** Sections 4 and 7. A service needs one local configuration object per explicit configuration owner. Consider the `Reused` anti-pattern from Section 4.3: two calls share an instance and the second overwrites the first label. Propose a design with ordinary construction and explicit ownership; if reuse is needed, expose it through a named factory owned by the caller, not global singleton state. Do not build a concurrent cache. Define whether two independent owners should share objects (require no sharing); show two ordinary calls with different labels preserve both labels. Test that invalid input fails before changing any existing object. Compare return types and the observable behavior of repeated calls. **Hints:** first remove implicit class-level reuse; decide who owns the instance; keep construction free of hidden external side effects. **Acceptance:** design note, code, tests and explanation of the behavioral change and migration risk. This is a contract redesign, not a behavior-preserving refactor of the singleton anti-pattern. No external resources are acquired.

## 12. Integrated mini-application — construction contract for a future collection

**Purpose:** prepare for `Projects/01-custom-collection-and-equality-contract.md` without implementing the collection protocols. This is an in-lesson independent exercise, not an additional project folder or replacement for the module project. **Difficulty:** intermediate. **Prerequisites:** all prior sections, M10 and M11 boundary validation, basic unittest. **Scenario:** a small local dataset batch specification has a canonical dataset identifier and an independent list of record labels. Decide whether the identifier needs a runtime subtype or whether the validated string is sufficient.

**Requirements:** `BatchSpec` accepts a raw dataset ID (use Section 6.2 policy) and optionally a list of up to 10 plain nonblank strings, each at most 32 characters before trimming. Default absence means an empty list; explicit `None` may use the same documented default. A supplied list must be copied so appending a label to the caller's list after construction cannot change the object's list. Only exact list inputs or `None` are accepted. Validate all elements before publishing state; wrong type → `TypeError`, invalid value → `ValueError`. Do not introduce custom equality, hashing, iteration, descriptors, slots or serialization. No real dataset or external resources. Do not claim deep immutability: the owned list is mutable and the exercise tests only the declared construction/ownership boundary.

| ID | Case | Expected |
|---|---|---|
| B01 | ID `" train "`, absent labels | canonical `TRAIN`, empty list |
| B02 | ID `"eval"`, labels `[" a ", "b"]` | `EVAL`, `["a", "b"]` |
| B03 | Two default constructions | independent lists |
| B04 | Mutate caller list after successful construction | stored list unchanged |
| B05 | Invalid ID, empty/overlong label, or 11 labels | `ValueError` |
| B06 | Wrong ID type, tuple labels, or wrong element type | `TypeError` |
| B07 | Failure after earlier valid elements | caller list unchanged; no returned object or external registry update |
| B08 | 10 labels, label length exactly 32 | accepted |

**Implementation plan (not a solution):** define the contract and error policy; choose ordinary initialization; validate input and normalize into local values; assign completed state; test using literal expected outcomes. Draw `caller list → copied list` with no shared list identity. Explain why the strings inside the list do not require recursive copying under this exact immutable-string contract. For `n` labels with total length `L`, copying/validation requires work proportional to `n + L` in this model, with bounded list and string sizes; do not extrapolate performance. Record a brief architecture decision: context, options, selected option, consequences, and conditions under which you would reconsider. Include independently written tests, one intentionally weakened implementation that the original tests detect, restored passing tests, and a README-style note in your evidence. The project is local and bounded; no source files are required in the curriculum tree. **Acceptance:** all B01–B08, explain ownership and construction, no secrets or unbounded processing, no hidden side effects; clean scratch files only after evidence capture.

## 13. Knowledge assessment (answer independently)

1. Distinguish allocation, creation and initialization. Why is saying `__init__` creates the instance misleading?
2. Explain the receivers `cls` and `self`. Why does `__new__` not need `@classmethod`?
3. Given a creation hook returning `42`, predict whether its initializer runs and what the class call returns.
4. If `Base.__new__` returns an actual `Child(Base)` instance, which initializer is selected under ordinary class-call machinery? What if it returns an unrelated object?
5. What is wrong with returning `self` from `__init__`? What is wrong with forgetting to return from `__new__`?
6. Why does the initializer receive the original constructor arguments even if creation normalizes a value?
7. Explain why assigning `value = value.upper()` inside `__init__` cannot alter an immutable string's payload.
8. Predict the behavior if a creation hook returns a cached instance twice. What could happen if the second initializer raises?
9. Why can a child miss required base state despite the class call succeeding? Explain `super()` without calling it a fixed parent.
10. When would you prefer a named factory instead of a custom `__new__`? Give two examples.
11. Does `Self` ensure the runtime result is an instance of the requested class? What independently verifies the claim?
12. Why is a failed constructor not necessarily a transaction? Where should resource cleanup occur?
13. Why does `id(obj)` not establish portable memory-layout information? Why is immediate finalization unsafe to assume?
14. Explain the `DatasetId` ASCII-before-uppercase rule and identify an invalid input that would expose a broken validation implementation.
15. Design a test that detects a hard-coded base class in a creation hook. Design a different test that detects shared mutable state.

No complete answer key is included for this independent assessment. Explain each answer using a trace or a minimal experiment, then compare with the relevant conceptual section. If a question is uncertain, mark it and remediate before advancing.

## 14. Mastery verification and completion evidence

### 14.1 Required evidence

| Criterion | Demonstration | Critical? |
|---|---|---|
| C01 | Trace normal and exceptional construction; correctly predict skipped and repeated initialization. | Yes |
| C02 | Guided labs A/B complete; record actual passing outputs and detected mutations. | Yes |
| C03 | I1 and I2 implemented from requirements, with independently written positive/boundary/negative tests. | Yes |
| C04 | I3 repaired; test detects missing base state; explain required argument forwarding. | Yes |
| C05 | I4 and mini-application accepted; defend factory choice and list ownership. | Yes |
| C06 | Explain immutable payload vs metadata, static annotations vs runtime validation, and implementation-specific allocation. | Yes |
| C07 | Answer assessment without AI; identify and correct remaining gaps. | Yes |
| C08 | Record reproducible environment, commands, test results, limits and independent defense. | Yes |

Suggested local mastery decision: every critical criterion demonstrated; do not average away a failed invariant, unresolved error, or missing evidence. This is a lesson-level learning recommendation, subordinate to the approved stage and module completion gates. Failed criterion → revisit the relevant section/prerequisite → hand-write a new variant → rerun the tests → update evidence. Do not mark this lesson complete merely because the Markdown file exists or examples were read.

### 14.2 Evidence record to fill in

| Field | Learner entry |
|---|---|
| Lesson, date, learner/reviewer | 13.01 / ___ |
| Python version/implementation and OS | ___ |
| Dependencies and optional checker/version | standard library / ___ |
| Working directory and commands | ___ |
| Predicted vs actual results, exit status | ___ |
| Tests and independent cases | ___ |
| Injected defect, observed failure, restored run | ___ |
| Design decision and counterexample | ___ |
| Remaining gaps and remediation | ___ |
| Criteria C01–C08 | pending until demonstrated |

### 14.3 AI-assisted coding verification

First implement and trace without AI. If using an assistant afterward, compare its output against your contract, inspect every line and independently verify signatures, exception paths, ownership and return types. Do not accept a green test run if tests were deleted, expectations were derived from the implementation, exceptions were swallowed, or type errors were silenced. Preserve the original tests, write at least two new holdout cases yourself, inject a defect in a copy and prove the suite fails. Review generated commands before executing; never provide credentials or real datasets. Finally explain the corrected design and reproduce a small variation from memory without AI. Record which parts were assisted and which you independently verified.

## 15. Summary and next topic

`__new__` selects or produces the object; `__init__` establishes its state when standard class construction calls it. A successful class call can return an existing instance or an unrelated object, so freshness and initialization are not universal. For immutable built-in subclasses, construct the correct base value before initialization. For ordinary classes, keep the initializer straightforward, validate at boundaries, and favor explicit factories over surprising creation hooks. Test what callers actually rely on and keep implementation-specific allocator assumptions out of public contracts.

After demonstrating mastery of this lesson, proceed to `02-dunder-methods-repr-str-eq-and-hash.md` in the same subcategory. That lesson will build on valid construction to define object representation, equality and hashing contracts. Keep the original project tree unchanged.
