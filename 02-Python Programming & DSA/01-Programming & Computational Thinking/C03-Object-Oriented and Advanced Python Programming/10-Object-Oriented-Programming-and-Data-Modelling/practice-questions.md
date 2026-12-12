# Module 10 — Practice Questions: Object-Oriented Programming and Data Modelling

| Curriculum identity | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C03-Object-Oriented and Advanced Python Programming/` |
| Module | `10-Object-Oriented-Programming-and-Data-Modelling/` |
| Directory | Module root |
| Filename | `practice-questions.md` |
| Scheduled position | Category 17/69; module 17/18 |
| Reference environment | Python 3.13; attrs 26.1.0 for the comparison questions |

## 1. Purpose and assessment instructions

This bank tests whether you can reason about an object before executing its code, design a small domain model from requirements, and independently verify its behavior. It is not a second textbook, a collection of solved programs or a substitute for the [completion gate](completion-gate.md). Use the [module README](README.md) for prerequisites and the [inventory project](Projects/01-inventory-domain-model.md) for the binding project contract. The [module roadmap](roadmap-Object-Oriented-Programming-and-Data-Modelling.md) is the final scheduled supporting file; use it when available.

Work through the three levels in each lesson group: **B** = foundational knowledge, **I** = intermediate syntax, execution and debugging, **A** = advanced application within Module 10. Start with the B questions for all studied groups, then solve I questions, then A questions and the integrated cases. Each numbered ID is one assessment item, even if it asks for several observations. The tasks are deliberately different from the demonstrations in the lessons. No full solutions to independent coding, tracing, debugging or integrated problems are supplied. The short review checkpoints near the end are for checking conceptual understanding *after* the first attempt, not hints to read before assessment.

### Independent attempt protocol

1. Read the question and write your assumptions, proposed answer, expected outputs, object graph or expected exception class before running anything. Do not consult AI, copied solutions, or live assistance during the independent attempt.
2. For a coding task, write the public contract and boundary cases before writing implementation. Use synthetic data only. Save code in your own disposable workspace, not in the curriculum tree.
3. Execute each fenced Python block separately. These are prediction or defect-identification fixtures, not production components. A question explicitly marked as a defect may produce an exception or a failed check; explain why rather than suppressing it. Use normal interpreter mode, without `-O`.
4. Compare actual results to the first prediction. Inspect the traceback, `type()`, `vars()` for ordinary dictionary-backed instances, `is`, or small before/after observations as appropriate. Do not rely on numerical object addresses or exact hash values.
5. For code-writing tasks, use an independent `unittest` suite with manually derived expected results. Include normal, boundary, invalid and independence cases where relevant; reject failures without changing the previous state. Fix the implementation, not the oracle. Rerun tests on the restored or repaired code.
6. Explain the mechanism and trade-off in your own words, then try a changed input or constraint. Record what was learned and return to the relevant lesson if a gap remains.

Use a supported Python 3.13 patch release and record your actual interpreter. The attrs questions use the 26.1.0 comparison from File 10; verify the installed version using `importlib.metadata.version('attrs')`. If unavailable, record the comparison as pending and follow File 10's environment instructions rather than silently skipping it. No API keys, real inference calls, databases, external services or paid compute are needed. All quantities and loops in the assessment should be bounded. Do not execute untrusted packages, serialized Python objects or commands embedded in data. Use local synthetic files only if needed; clean temporary resources using the techniques already learned in M06/M07.

### Evidence format

| Field | What to record |
|---|---|
| Question ID and attempt date | e.g. M10-Q03-I01, first attempt or reassessment |
| Prediction / design | Answer, state table, expected result or exception; written before execution |
| Actual evidence | Source/test path, interpreter/library versions, observed result and command |
| Reasoning | Why the behavior occurs; one limitation or counterexample |
| Result | Pass / Fail / Partial / Blocked / Pending; never mark unseen evidence as passed |
| Remediation | Owning lesson, corrected assumption, changed-input reassessment |
| Assistance | None during independent attempt; disclose later assistance and use a fresh variation for mastery |

For a conceptual item a correct explanation and a small counterexample suffice; for a trace record all requested observations; for a coding item run meaningful tests; for a design item provide a diagram or responsibility table plus concrete contracts and tests. A passing test count alone is not proof of design quality. These questions support the gate's existing MG10 competencies; they introduce no additional mandatory inventory acceptance IDs.

## 2. Topic practice bank — SC01: Classes, Objects, Attributes and Methods

### 2.1 File 01 — Classes and objects from first principles

Revise [01-classes-and-objects-from-first-principles.md](SC01-Classes-Objects-Attributes-and-Methods/01-classes-and-objects-from-first-principles.md) if you cannot explain names, objects and state separately.

| ID | Question |
|---|---|
| M10-Q01-B01 | Define class, instance, attribute, method, identity, state and behavior. Give a different concrete example for each concept using a dataset ingestion job. Distinguish an object from the variable referring to it. |
| M10-Q01-B02 | What happens when Python executes a class statement and then calls the class? Distinguish the resulting class object from instances and explain why an empty ordinary class can be instantiated. |
| M10-Q01-B03 | Contrast procedural code operating on dictionaries with objects that own relevant behavior. Describe a situation where a plain function is clearer than a class and one where identity and lifetime justify a class. |
| M10-Q01-I01 | Predict and trace Fixture T01. Draw arrows from each name to its object after every assignment. Explain `type`, `vars`, identity and value equality without using memory addresses. |
| M10-Q01-I02 | Start with a dictionary representing an inventory item with SKU and quantity. Translate it into two ordinary class instances with distinct state. What contract is missing if attributes may be attached at arbitrary times? Demonstrate the missing-attribute failure using a fresh name. |
| M10-Q01-I03 | A colleague creates `item2 = item1` expecting a copy. Demonstrate the resulting alias mutation; then design an independent instance with the same initial values. Explain why equal business values need not imply the same object. |
| M10-Q01-A01 | Independently model a local experiment session (ID, number of completed evaluations) using a class. Write a contract for creating two sessions and changing only one. A valid ID is a nonempty string and count is an exact nonnegative integer; reject invalid inputs before mutation. Test zero, Boolean, missing/blank IDs and two-session independence. You may use initialization techniques from later SC01 files. |
| M10-Q01-A02 | Review a class that contains only a stateless Celsius-to-Fahrenheit calculation. Propose a simpler alternative, preserve the documented formula and input contract, and compare responsibility, object allocation and testability. State why performance must be measured rather than assumed. |

**T01 — predict the three lines and explain the object graph.**

```python
class Job:
    pass

first = Job()
second = Job()
first.key = 'J1'
second.key = 'J1'
alias = first
alias.key = 'J2'
print(first is alias, first is second)
print(type(first) is Job, first == second)
print(vars(first), vars(second))
```

Trace extension: remove the assignment to `second.key`, then predict reading that attribute; handle the specific exception in a separate experimental copy. Do not add an unrelated class-level default simply to hide the error.

### 2.2 File 02 — self, instance methods and initialization

Revise [02-self-instance-methods-and-init-from-first-principles.md](SC01-Classes-Objects-Attributes-and-Methods/02-self-instance-methods-and-init-from-first-principles.md).

| ID | Question |
|---|---|
| M10-Q02-B01 | Why is `self` a naming convention and not a reserved keyword? What object is passed as the first argument when an ordinary instance method is called through an instance? |
| M10-Q02-B02 | Explain the distinction between object creation and `__init__`. What must `__init__` return? Why does returning `self` not construct a usable result? Defer allocation internals to M13. |
| M10-Q02-B03 | Explain what a bound method retains. How would you compare `job.run(2)` with `Job.run(job, 2)`? Identify the callable, receiver, arguments and return value. |
| M10-Q02-I01 | Predict Fixture T02, including the effect of rebinding a variable while an earlier bound method is retained. Draw the two objects and receiver relationships. |
| M10-Q02-I02 | Diagnose an initializer that assigns `count = count` instead of `self.count = count`. Predict when the missing attribute becomes observable. Reproduce and repair it in a scratch class; add an initialization regression test. |
| M10-Q02-I03 | Diagnose `class Box` with an instance method declared `def show(): ...` but called as `Box().show()`. Explain the argument mismatch, fix the signature, and compare an explicit receiver call. |
| M10-Q02-A01 | Implement a counter initialized with an exact integer from 0 to 100. `increment(n)` accepts exact positive integers and rejects overflow beyond 100. Establish an unchanged-state policy for every rejected call. Write tests for 0, 100, True, float, overflow, independent objects and method return contract. Decide whether to return a new value or `None`, document it, and test consistently. |
| M10-Q02-A02 | Design a trace table that distinguishes failure before successful construction from failure during later mutation. Explain why a failed initializer is not a general rollback mechanism. Demonstrate with a local list as a synthetic side-effect sink; no file or network operations. |

**T02 — predict all lines, including which object changes.**

```python
class Counter:
    def __init__(self, count):
        self.count = count

    def add(self, n):
        self.count += n
        return self.count

a = Counter(2)
b = Counter(10)
f = a.add
a = b
print(f(3), a.count)
print(Counter.add(b, 2))
print(f.__self__ is b, f.__self__.count)
```

### 2.3 File 03 — Class and instance attributes

Revise [03-class-and-instance-attributes.md](SC01-Classes-Objects-Attributes-and-Methods/03-class-and-instance-attributes.md).

| ID | Question |
|---|---|
| M10-Q03-B01 | Differentiate the class namespace and instance namespace for ordinary attributes. Why may a class attribute appear accessible through two instances without being copied into them? |
| M10-Q03-B02 | Distinguish rebinding an instance attribute, changing a class attribute and mutating a shared list. What is attribute shadowing? |
| M10-Q03-B03 | Why can two objects share a method but not necessarily their own per-instance tags? Explain the difference between intentionally shared configuration and accidental cross-instance state. |
| M10-Q03-I01 | Predict T03. Record each object's `vars()` entries and whether reads use instance or class state at each step. Explain the result of `del` without invoking advanced descriptor precedence. |
| M10-Q03-I02 | In a class with `notes = []`, two fresh instances append different messages using `self.notes.append`. Draw the references and expose the defect with a two-instance test. Repair ownership in initialization and prove the test detects the original version. |
| M10-Q03-I03 | Compare an instance that reads a class default live with one that stores the default during initialization. After changing the class default, predict both observations. Explain which suits reproducible ML run settings. |
| M10-Q03-A01 | Implement a local job settings class with a shared default timeout of 30 and an independent list of tags. Each instance must capture the default at creation unless explicitly supplied a valid integer timeout in 1..300. Write tests for changes to the class default, empty tags, invalid inputs and caller-owned list aliasing. Define whether supplied tags are copied or deliberately shared. |
| M10-Q03-A02 | Review `ClassVar` as a static annotation preview: what does it communicate and what does it not enforce at runtime? Compare a genuinely shared immutable class constant with a per-instance mutable field. Do not implement a static checker exercise here. |

**T03 — predict lookup, mutation, shadowing and deletion.**

```python
class Queue:
    limit = 4
    labels = []

a = Queue()
b = Queue()
a.limit = 2
Queue.limit = 6
a.labels.append('A')
b.labels = ['B']
print(a.limit, b.limit, Queue.limit)
print(a.labels, b.labels, Queue.labels)
del a.limit
print(a.limit, sorted(vars(a)), sorted(vars(b)))
```

### 2.4 File 04 — Class methods, static methods and alternative constructors

Revise [04-classmethod-staticmethod-and-alternative-constructors.md](SC01-Classes-Objects-Attributes-and-Methods/04-classmethod-staticmethod-and-alternative-constructors.md).

| ID | Question |
|---|---|
| M10-Q04-B01 | Compare the receivers of instance methods, `@classmethod` and `@staticmethod`. Explain the roles of `self`, `cls` and an ordinary function argument. |
| M10-Q04-B02 | What is an alternative constructor? Why is `return cls(...)` preferable to naming a base class in a factory intended to support subclasses? State the constructor-signature constraint. |
| M10-Q04-B03 | Give one reasonable static method and one module-level function alternative. Explain why grouping a function inside a class is not necessarily an improvement or performance optimization. |
| M10-Q04-I01 | Predict T04. For each call identify the receiver, class-level default, constructed type and parsed values. Explain why the class method called through an instance still uses a class receiver. |
| M10-Q04-I02 | Change the factory in T04 to return `Plan(...)` rather than `cls(...)`. Predict the contract break and write an independent assertion that detects it. Restore the original class and test again. |
| M10-Q04-I03 | A parser strips whitespace, accepts a blank SKU, and calls the initializer only on nonblank inputs. Redesign it so every successful construction goes through the same invariant check. Explain parsing versus validation and prove invalid inputs fail consistently on both construction paths. |
| M10-Q04-A01 | Implement `BatchSpec` with a key and exact positive batch size (maximum 128), `from_text` accepting `KEY:SIZE`, and a pure format check. Accept only ASCII nonempty alphanumeric keys (1–16 chars) and decimal digits for size (1–3 chars), with no coercion of nonstrings. The direct constructor uses the same key and size restrictions. Document malformed input errors; test direct and parsed construction, boundary sizes, and a compatible subclass. |
| M10-Q04-A02 | A provider registry stores class-wide defaults and builds adapters from synthetic mappings. Decide which operations should be instance methods, class methods, static methods or module functions. Draw a call sequence and justify an alternative that avoids a class when no state is needed. |

**T04 — predict all outputs and identify method-binding choices.**

```python
class Plan:
    size = 4

    def __init__(self, name, size):
        self.name = name
        self.size = size

    @classmethod
    def from_name(cls, name):
        return cls(name.strip(), cls.size)

    @staticmethod
    def label(name):
        return name.upper()

class SmallPlan(Plan):
    size = 2

p = SmallPlan.from_name(' batch ')
q = p.from_name('next')
print(type(p).__name__, p.name, p.size)
print(type(q).__name__, q.size, Plan.from_name('base').size)
print(Plan.label('ok'), p.label('ok'))
```

## 3. Topic practice bank — SC02: Encapsulation, Composition, Inheritance and Polymorphism

### 3.1 File 05 — Encapsulation, abstraction and composition

Revise [05-encapsulation-abstraction-and-composition.md](SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/05-encapsulation-abstraction-and-composition.md).

| ID | Question |
|---|---|
| M10-Q05-B01 | Define encapsulation, abstraction, information hiding and a class invariant. Contrast hiding representation with controlling the public operations that maintain correctness. |
| M10-Q05-B02 | Explain single-underscore conventions and double-underscore name mangling. Why are neither security boundaries nor an authorization mechanism? |
| M10-Q05-B03 | What does a composition relationship mean? Give a has-a example using a local data parser and validator; distinguish delegation from inheritance. |
| M10-Q05-I01 | Predict T05. Identify the object owner, collaborator references, the scope of the quantity property and whether two callers share state. Explain the difference between a read-only observation and an immutable object. |
| M10-Q05-I02 | A stock object returns its internal mutable list of reservation IDs. Show an external mutation that bypasses its rules, then design an immutable observation. Specify whether nested records also need an immutable representation. |
| M10-Q05-I03 | For a receive operation, write preconditions, postconditions and an invariant. The stock limit is 50, initial total is 0..50, and a receive quantity is an exact positive integer. Distinguish malformed quantity and capacity violation; write an unchanged-state test plan. |
| M10-Q05-A01 | Implement a bounded ticket pool with a read-only `available` property and operations `take(n)` and `release(n)`; total capacity 1..50, no oversell, no release exceeding consumed tickets, exact integer inputs. Compose a service with the pool. Verify independent pools and explicitly shared pools; test invalid operations against before/after observations. |
| M10-Q05-A02 | Design a local record intake component composed of a parser and validator. Parser accepts only a two-field string of maximum 64 chars; validator enforces an explicitly documented semantic contract; no network or file I/O in domain operations. Draw responsibility and dependency diagrams. Explain when direct functions would be simpler; use a small deterministic fake collaborator in tests. |

**T05 — trace intentional sharing and read-only observation.**

```python
class Stock:
    def __init__(self):
        self._quantity = 0

    def add(self, n):
        if type(n) is not int or n <= 0:
            raise ValueError('positive integer required')
        self._quantity += n

    @property
    def quantity(self):
        return self._quantity

class Desk:
    def __init__(self, stock):
        self.stock = stock

    def receive(self, n):
        self.stock.add(n)

stock = Stock()
a, b = Desk(stock), Desk(stock)
c = Desk(Stock())
a.receive(3)
b.receive(2)
print(a.stock.quantity, b.stock.quantity, c.stock.quantity)
try:
    stock.quantity = 9
except AttributeError as error:
    print(type(error).__name__)
print(stock.quantity)
```

### 3.2 File 06 — Inheritance and polymorphism

Revise [06-inheritance-and-polymorphism.md](SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/06-inheritance-and-polymorphism.md).

| ID | Question |
|---|---|
| M10-Q06-B01 | Define base class, derived class, overriding and specialization. Contrast an is-a relationship with has-a. Why is code reuse alone an insufficient reason to inherit? |
| M10-Q06-B02 | Explain polymorphism and duck typing. Can two unrelated objects satisfy the same behavioral contract? Distinguish the existence of a method from correctness of its behavior. |
| M10-Q06-B03 | Explain substitutability using preconditions, postconditions and documented exceptions. Give an example of a subclass that breaks the caller's expectations despite having the same method name. |
| M10-Q06-I01 | Predict T06 and trace which implementation runs in each call. Explain why the last object is accepted without subclassing. |
| M10-Q06-I02 | A base renderer returns a string and does not mutate its input; a subclass returns a list. Build a behavioral test shared by both implementations. Explain how a callable of the wrong signature differs from a callable with the wrong result contract. |
| M10-Q06-I03 | Compare using inheritance, injected objects and injected functions to implement three transformations of a synthetic label. Draw dependencies and discuss testability, extensibility and unnecessary abstractions. |
| M10-Q06-A01 | Implement two compatible local score formatters with `format_score(score) -> str` where score is an exact integer 0..100. One returns decimal text; one returns `pass` at 60 or higher and `fail` otherwise. Define the common contract as deterministic string output and invalid-input rejection, not identical text. Test each documented result, 59/60, 0/100, True and one unrelated compatible class. |
| M10-Q06-A02 | A composed export service tracks successful exports only. Design a fake exporter that raises `ValueError`, another returning a nonstring and a valid exporter. Specify which errors propagate or are translated and ensure the counter changes only for validated success. Explain why replacing all collaborators with always-successful mocks is weak verification. |

**T06 — predict runtime dispatch and compatible behavior.**

```python
class Formatter:
    def format(self, text):
        return text

class Upper(Formatter):
    def format(self, text):
        return text.upper()

class Brackets:
    def format(self, text):
        return '[' + text + ']'

def render(formatter, text):
    return formatter.format(text)

for f in (Formatter(), Upper(), Brackets()):
    print(render(f, 'ok'), isinstance(f, Formatter))
```

### 3.3 File 07 — Inheritance and super constructor chaining

Revise [07-inheritance-and-super-constructor-chaining.md](SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/07-inheritance-and-super-constructor-chaining.md).

| ID | Question |
|---|---|
| M10-Q07-B01 | Explain inherited initialization versus overriding `__init__`. Is a base initializer automatically executed when a subclass defines its own initializer? |
| M10-Q07-B02 | Why does `super()` not simply mean a fixed parent? Describe the anchor and receiver for zero-argument `super()` in an ordinary instance method. Limit your reasoning to a simple single-inheritance chain. |
| M10-Q07-B03 | Explain constructor-chaining terminology, argument forwarding and why initializers should not be invoked twice. Distinguish `__new__` from `__init__` without implementing custom allocation. |
| M10-Q07-I01 | Predict T07: list the simple MRO, order of printed lines, final attributes and delegated label result. Explain why `super()` continues from the defining class in the actual receiver's MRO. |
| M10-Q07-I02 | Remove the middle initializer's `super().__init__(key)` in T07 in a scratch copy. Predict the missing state and failure location, then write a regression test for the public label and inherited key. Restore the code. |
| M10-Q07-I03 | Explain the defect when a base initializer calls an overridden method that needs a subclass field not yet initialized. Design a minimal failing example, diagnose the order, and suggest a repair that avoids premature dispatch. |
| M10-Q07-A01 | Implement a three-level single-inheritance chain `Record`, `JobRecord`, `BoundedJobRecord`. Each level owns one requirement: nonempty key, nonempty job type, exact integer limit 1..100. Forward the arguments explicitly and validate before exposing a successful object. Test missing forwarding, invalid base data, valid attributes and a delegated public summary. |
| M10-Q07-A02 | Compare single inheritance with a composed configuration object for the above model. Explain what changes if the job and its resource limits have independent lifetimes. Describe a side-effect risk when initialization fails; no diamond hierarchy or C3 calculation is required. |

**T07 — trace initialization and delegation order.**

```python
class Record:
    def __init__(self, key):
        self.key = key
        print('record')

    def label(self):
        return self.key

class Job(Record):
    def __init__(self, key, kind):
        print('job-enter')
        super().__init__(key)
        self.kind = kind
        print('job-exit')

    def label(self):
        return super().label() + ':' + self.kind

class BoundedJob(Job):
    def __init__(self, key, kind, limit):
        super().__init__(key, kind)
        self.limit = limit
        print('bounded')

j = BoundedJob('A', 'load', 3)
print(j.label(), j.limit)
print([c.__name__ for c in type(j).__mro__])
```

## 4. Topic practice bank — SC03: Dataclasses, Enums and State Modelling

### 4.1 File 08 — Dataclasses and data models

Revise [08-dataclasses-and-data-models.md](SC03-Dataclasses-Enums-and-State-Modelling/08-dataclasses-and-data-models.md).

| ID | Question |
|---|---|
| M10-Q08-B01 | What does the `@dataclass` decorator generate by default? Identify required fields, default values and the normal field declaration order restriction. What is still your responsibility as an engineer? |
| M10-Q08-B02 | Distinguish a data-oriented value model from an entity with independent identity and changing state. Why can two Product values compare unequal even if their SKU is equal? |
| M10-Q08-B03 | Explain annotated fields, `ClassVar`, `fields()`, `is_dataclass()` and metadata at a foundational level. What does an annotation not validate at runtime? |
| M10-Q08-I01 | Predict T08. Explain equality versus identity, selected field names, generated representation and the result of mutating the exported dictionary. Identify whether the nested input was copied by construction or by `asdict()`. |
| M10-Q08-I02 | Reproduce construction of a dataclass with a wrong field type despite its annotation. Design explicit boundary validation for a count of 0..100, rejecting Boolean values, strings, floats and out-of-range integers; no automatic coercion. |
| M10-Q08-I03 | In Python 3.13, generated dataclass equality compares corresponding fields directly. Explain why identical concrete class and the equality of the compared fields matter. Test two simple same-type instances and a different dataclass with identical fields. Do not generalize special float behavior across versions; optionally compare shared `float('nan')` field behavior on your actual version. |
| M10-Q08-A01 | Model a synthetic evaluation result using `@dataclass`: case ID, exact nonnegative integer latency in milliseconds (0..60000), and status text from a documented small vocabulary. Implement explicit validation at both input and export boundaries; export only approved fields. Test mutated invalid values and explain why `asdict()` alone is not a safe serializer. |
| M10-Q08-A02 | Compare a manual class, dictionary and dataclass for the same dataset record. Implement two representations with equivalent public behavior and tests. State which operations need identity, equality, validation and mutable state; avoid unnecessary inheritance. |

**T08 — trace generated behavior and nested conversion.**

```python
from dataclasses import dataclass, asdict, fields
from typing import ClassVar

@dataclass
class Meta:
    source: str

@dataclass
class Row:
    key: str
    meta: Meta
    qty: int = 0
    schema: ClassVar[int] = 1

m = Meta('local')
a = Row('A', m)
b = Row('A', Meta('local'))
print(a == b, a is b, a.meta is m)
print([f.name for f in fields(a)])
export = asdict(a)
export['meta']['source'] = 'changed'
print(a.meta.source, export['meta']['source'])
print(Row('X', Meta('local'), 'wrong').qty)
```

### 4.2 File 09 — Default factories, frozen models and validation boundaries

Revise [09-dataclass-default-factory-frozen-models-and-validation-boundaries.md](SC03-Dataclasses-Enums-and-State-Modelling/09-dataclass-default-factory-frozen-models-and-validation-boundaries.md).

| ID | Question |
|---|---|
| M10-Q09-B01 | Why do mutable defaults create ownership problems? Explain `field(default_factory=list)` and when a zero-argument factory runs. Is a caller-supplied list copied automatically? |
| M10-Q09-B02 | Why is `frozen=True` not deep immutability or a security boundary? Distinguish normal field reassignment from mutation of a nested object. |
| M10-Q09-B03 | What does `__post_init__` do in a generated dataclass initializer? Explain why a manually written initializer does not automatically call it and why validation belongs at meaningful data boundaries. |
| M10-Q09-I01 | Predict T09, diagram the two default lists and the shared caller-owned list. Explain the caught exception and why the nested append is possible. |
| M10-Q09-I02 | Explain T09B: which candidate replacement is accepted and which is rejected? Record the original object after both calls. State why `replace()` does not repair an otherwise unsafe nested ownership contract. |
| M10-Q09-I03 | Design a frozen identifier with one immutable string field and a mutable value model with generated equality. Predict which is ordinarily hashable with default dataclass options and why. Then explain why a frozen dataclass containing a list may still fail hashing. Do not implement custom hash functions. |
| M10-Q09-A01 | Implement a frozen local resource allocation with exact integer `total` and `reserved`, 0 <= reserved <= total <= 100. Provide a computed available value, a validated replacement operation and unchanged original state on error. Test invalid types, Boolean, negative, boundary, attempted reassignment and invalid cross-field values. |
| M10-Q09-A02 | Design a mutable collection of feature notes and an immutable snapshot built from it. Define the copy policy for caller-supplied data and choose immutable nested values. Test two owners, mutation of the supplied input, snapshot independence, and rejection of invalid nested elements. Explain costs as a function of number of notes, not guessed byte counts. |

**T09 — predict default factory and frozen behavior.**

```python
from dataclasses import dataclass, field, FrozenInstanceError

@dataclass(frozen=True)
class Notes:
    values: list[str] = field(default_factory=list)

a, b = Notes(), Notes()
a.values.append('x')
shared = ['start']
c = Notes(shared)
d = Notes(shared)
shared.append('end')
print(a.values, b.values, a.values is b.values)
print(c.values, d.values, c.values is d.values)
try:
    a.values = []
except FrozenInstanceError as error:
    print(type(error).__name__)
print(a.values)
```

**T09B — predict replacement and failure without changing the old observation.**

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Budget:
    total: int
    used: int = 0

    def __post_init__(self):
        if type(self.total) is not int or type(self.used) is not int:
            raise ValueError('integer required')
        if not 0 <= self.used <= self.total <= 100:
            raise ValueError('invalid budget')

old = Budget(8, 2)
new = replace(old, used=5)
print(old.used, new.used, old is new)
try:
    replace(new, used=9)
except ValueError as error:
    print(type(error).__name__)
print(old.used, new.used)
```

### 4.3 File 10 — Advanced dataclasses and attrs

Revise [10-advanced-dataclasses-and-attrs.md](SC03-Dataclasses-Enums-and-State-Modelling/10-advanced-dataclasses-and-attrs.md). The standard-library portion requires no dependency. The attrs-specific portion uses the pinned comparison library; record its actual version rather than guessing.

| ID | Question |
|---|---|
| M10-Q10-B01 | Explain `init`, `repr`, `compare`, `hash`, `metadata`, `kw_only` and `default_factory` field options. Why is excluding a secret from generated `repr` insufficient to protect it from other export paths? Use a dummy marker rather than a secret. |
| M10-Q10-B02 | Compare `InitVar`, `ClassVar` and ordinary fields. Explain how an initialization-only input may affect a stored derived value. What must be considered when using `replace()` with a required initialization-only parameter? |
| M10-Q10-B03 | Compare default generated methods and field options of standard dataclasses and modern `attrs.define`. Explain slots and keyword-only fields at an introductory level. What features need version/dependency verification? |
| M10-Q10-I01 | Predict T10A, identifying which fields participate in generated comparison, which are omitted from representation and why equality is not the same as identity. What happens when a keyword-only constructor is called positionally? |
| M10-Q10-I02 | Predict T10B, including converter/validator order and the assignment-time error. Explain why accepting a string during conversion is a policy choice, and why `instance_of(int)` alone does not reject Boolean values. |
| M10-Q10-I03 | Predict T10C under attrs 26.1.0. Explain the difference between keyword-only settings of inherited versus newly declared fields, and compare `force_kw_only=True`. Trace inherited fields in an ordinary dataclass as a separate experiment. |
| M10-Q10-A01 | Independently implement two equivalent bounded feature-specification models, one with dataclasses and one with attrs. Require exact string feature name containing 1..32 printable ASCII characters, not blank, exact integer width in 1..128, and immutable tuple of at most 8 distinct ASCII alphanumeric labels (1..16 chars each). Reject implicit conversion and invalid nested values. Use a shared test contract for construction, equality within each implementation, validated replacement (`replace`/`evolve`), and preserved old state. Do not require cross-library instance equality. |
| M10-Q10-A02 | Write a short ADR choosing one library for a local feature registry. Compare stdlib availability, dependency pinning, validators/converters, assignment policy, frozen/slots options, inherited initialization and team maintenance. Include a specific counterexample showing that validating assignment does not automatically validate mutation of a nested list. Explain why `unsafe_hash` and unmeasured memory savings are not sufficient reasons to choose a design. |

**T10A — predict field selection and keyword-only initialization.**

```python
from dataclasses import dataclass, field, fields, InitVar
from typing import ClassVar

@dataclass(order=True, kw_only=True)
class Metric:
    score: int
    raw: InitVar[str]
    note: str = field(default='', repr=False, compare=False)
    version: ClassVar[int] = 1
    label: str = field(init=False, compare=False)

    def __post_init__(self, raw):
        self.label = raw.strip()

a = Metric(score=2, raw=' ok ', note='left')
b = Metric(score=2, raw='different', note='right')
c = Metric(score=3, raw='next')
print(a == b, a < c, a is b)
print([f.name for f in fields(a)], a.label)
print('note=' in repr(a), 'raw=' in repr(a))
try:
    Metric(1, 'bad')
except TypeError as error:
    print(type(error).__name__)
```

**T10B — predict attrs conversion and validation.**

```python
from attrs import define, field, validators, evolve

@define
class Count:
    value: int = field(converter=int, validator=validators.ge(0))

x = Count('3')
print(x.value, type(x.value).__name__)
x.value = '5'
print(x.value, evolve(x, value='7').value)
try:
    x.value = '-1'
except ValueError as error:
    print(type(error).__name__)
print(x.value, Count(True).value)
```

**T10C — predict the signature-related behavior on the pinned attrs version.**

```python
from attrs import define

@define
class Base:
    key: str

@define(kw_only=True)
class Child(Base):
    qty: int

@define(kw_only=True, force_kw_only=True)
class StrictChild(Base):
    qty: int

print(Child('A', qty=2).key)
print(StrictChild(key='B', qty=3).qty)
try:
    StrictChild('B', qty=3)
except TypeError as error:
    print(type(error).__name__)
```

For the review of slot restrictions, create a plain dataclass and a `slots=True` dataclass with no non-slotted base, then attempt the same new attribute on each. Compare the observed exceptions, not the number of bytes or allocation internals. Check weak-reference options using File 10 if appropriate; comprehensive memory-layout mechanisms are deferred to M13.

### 4.4 File 11 — Enums and state machines

Revise [11-enums-and-state-machines.md](SC03-Dataclasses-Enums-and-State-Modelling/11-enums-and-state-machines.md).

| ID | Question |
|---|---|
| M10-Q11-B01 | Explain enum type, member, name and value. How do `State['NEW']` and `State('new')` differ? Explain why an explicit external code may be more stable than `auto()` for a durable wire format. |
| M10-Q11-B02 | Explain aliases, `@unique`, iteration and identity. Compare plain `Enum`, `IntEnum`, `StrEnum`, `Flag` and `IntFlag` for representing states or combinations of permissions; explain why flags are a poor fit for exclusive lifecycle states. |
| M10-Q11-B03 | Define state, event, transition, guard, action, initial state, terminal state and invariant. Why is a valid snapshot not sufficient proof of a valid history? |
| M10-Q11-I01 | Predict T11A including aliases, membership and iteration. Identify the mixed-type equality behavior; explain why plain enum members are useful for strict domain boundaries. |
| M10-Q11-I02 | Predict T11B. Draw the legal transition table from its code, mark terminal states and distinguish an invalid event from a guarded transition. Verify the original snapshot remains unchanged on rejected events. |
| M10-Q11-I03 | Translate a business workflow NEW→RESERVED→SOLD with cancellation into an independent state/event matrix. Explicitly define what cancellation from NEW does and whether repeated terminal actions are rejected or idempotent. This is a separate single-lot exercise, not the project's multi-reservation contract. Test every cell and a failing quantity guard. |
| M10-Q11-A01 | Implement a local dataset-review lifecycle with states NEW, REVIEWED, APPROVED and REJECTED. Events `review`, `approve`, `reject`; allow review only from NEW, approval/rejection only from REVIEWED, terminal rejection thereafter. `approve` requires an exact integer score 0..100 and score >= 80. The other events accept no score. Specify valid payloads and error precedence, derive the 12-cell matrix, implement immutable snapshots and test all cells plus payload boundaries. |
| M10-Q11-A02 | Design a local request lifecycle for a simulated model call. Include explicit string codes, a bounded token budget (choose explicit integer limits and document them), failure and completion states, strict parsing of external state codes and nonmutating rejection. Explain why enum validation does not provide transaction isolation, concurrent update protection or automatically idempotent execution. No actual model calls or concurrency implementation. |

**T11A — predict identity, equality, aliases and lookup on Python 3.13.**

```python
from enum import Enum, StrEnum, IntEnum, Flag, auto

class State(Enum):
    NEW = 'new'
    PENDING = 'new'
    DONE = 'done'

class TextState(StrEnum):
    NEW = 'new'

class NumberState(IntEnum):
    NEW = 1

class Permission(Flag):
    READ = auto()
    WRITE = auto()

print(State.NEW is State.PENDING, State.PENDING.name)
print([x.name for x in State], list(State.__members__))
print(State('new') is State['NEW'], 'new' in State)
print(State.NEW == 'new', TextState.NEW == 'new', NumberState.NEW == 1)
print(Permission.READ in (Permission.READ | Permission.WRITE))
```

**T11B — trace a small independent state machine, not an inventory implementation.**

```python
from dataclasses import dataclass, replace
from enum import Enum

class State(Enum):
    NEW = 'new'
    READY = 'ready'
    DONE = 'done'

@dataclass(frozen=True)
class Task:
    state: State = State.NEW
    count: int = 0

def step(task, event):
    if task.state is State.NEW and event == 'prepare':
        return replace(task, state=State.READY)
    if task.state is State.READY and event == 'finish' and task.count > 0:
        return replace(task, state=State.DONE)
    raise ValueError('rejected')

old = Task(count=2)
ready = step(old, 'prepare')
done = step(ready, 'finish')
print(old.state.value, ready.state.value, done.state.value)
for task, event in ((done, 'finish'), (Task(State.READY, 0), 'finish')):
    try:
        step(task, event)
    except ValueError as error:
        print(type(error).__name__, task.state.value, task.count)
```

This fixture intentionally assumes internally valid Task snapshots; it is not a validating external input API. As a separate design review, identify the missing constructor validation and raw-event validation; preserve the trace's intended successful operations when proposing a repair.

## 5. Topic practice bank — SC04: Class Design Review and Refactoring

### 5.1 File 12 — Class design review and refactoring checklist

Revise [12-class-design-review-and-refactoring-checklist.md](SC04-Class-Design-Review-and-Refactoring/12-class-design-review-and-refactoring-checklist.md). Reuse its R01–R30 checklist, not a new incompatible standard.

| ID | Question |
|---|---|
| M10-Q12-B01 | Define responsibility, cohesion, coupling and appropriate abstraction. Explain two symptoms of a class that has become too large and two symptoms of a class that is unnecessary. |
| M10-Q12-B02 | Distinguish refactoring from a bug fix and a feature change. What counts as observable behavior, including return values, errors, state changes and error order? |
| M10-Q12-B03 | Explain characterization tests versus specification-based tests, and why preserving an existing defect may be appropriate in a purely structural change followed by a separately authorized fix. |
| M10-Q12-I01 | Predict T12. Identify the class-level state defect, validation weakness and coupling to formatting. Record what the current behavior actually does before deciding what the intended behavior should be. |
| M10-Q12-I02 | Design three tests for the public contract of a price calculator: zero/positive quantity policy, Boolean rejection, and unchanged result history on error. Use independent arithmetic, not the implementation to compute expected results. Explain how a deliberate defect could expose a weak oracle. |
| M10-Q12-I03 | Review an AI-generated diff that removes a failing test, changes a validator to `assert`, and changes a factory to always return the base class. Explain each regression, choose a severity and propose focused corrective changes plus restored tests. Do not accept a green suite as sole evidence. |
| M10-Q12-A01 | Refactor T12 in small steps. First characterize shared history, accepted Boolean behavior and successful output; extract the formatting/calculation function without changing those behaviors. Then document separate authorized fixes for state ownership and exact-integer validation; write new requirement tests before applying the fixes. Keep before/after observations and a short ADR. |
| M10-Q12-A02 | Review the inventory project or a local domain model using all relevant R01–R30 rows. For each finding record evidence, risk, proposed change and regression test. Distinguish mandatory invariants from optional improvements. Implement one behavior-preserving change, rerun unchanged tests, and defend why you did not introduce a needless hierarchy or library. |

**T12 — intentional design defects; predict before repairing.**

```python
class QuoteDesk:
    history = []

    def quote(self, cents, qty):
        if not isinstance(qty, int) or qty < 1:
            raise ValueError('invalid quantity')
        total = cents * qty
        text = f'{total} cents'
        self.history.append(text)
        return text

a = QuoteDesk()
b = QuoteDesk()
print(a.quote(125, 2))
print(b.history)
print(b.quote(125, True))
print(a.history is b.history, len(a.history))
```

The fixture does not validate `cents`; constrain baseline tests to nonnegative integer cents and document that missing validation as a separate finding. Do not treat the fixture as production-ready, and do not silently fix it while measuring a behavior-preserving refactor.

## 6. Integrated problems — transfer across the module

Attempt these after the topic bank. The first three reuse the actual [inventory project contract](Projects/01-inventory-domain-model.md); they are practice variations, not replacements for the 28 project acceptance cases. The last three are independent local scenarios; they are not additional mandatory project requirements or the unseen transfer challenge from the completion gate. In every case, derive expected behavior before execution and keep the full implementation and solutions in your own workspace.

### M10-XP01 — Inventory arithmetic and reference trace

**Difficulty:** Intermediate. **Revision:** Files 03, 05, 08, 09, 11.

Using the actual project service, add product A with total 9 and product B with total 4. The names may be synthetic `Widget A` and `Widget B`. Use one service over a fresh repository. Preserve the first snapshot of A and a separate snapshot of B. Execute the following operations on A in order, only after writing expected results. Use `get_stock` to observe rejected operations. Use the original canonical SKU and reservation ID validation policies.

| Step | Operation | Your expected outcome: T, R, A; record states/quantities or error |
|---:|---|---|
| 1 | `open_reservation('A', 'R-1')` | |
| 2 | `reserve('A', 'R-1', 4)` | |
| 3 | `open_reservation('A', 'R-2')` | |
| 4 | `reserve('A', 'R-2', 6)` | |
| 5 | `receive('A', 2)` | |
| 6 | `reserve('A', 'R-2', 6)` | |
| 7 | `fulfill('A', 'R-1')` | |
| 8 | `release('A', 'R-2')` | |
| 9 | `fulfill('A', 'R-1')` | |
| 10 | `open_reservation('A', 'R-1')` | |

Here `T`, `R`, `A` mean total on-hand, actively reserved and available; `A` in a method argument means the SKU. Record the record tuple in insertion order, not just the arithmetic. For every rejected operation assert unchanged full snapshot. Compare the first A snapshot and B snapshot with their original observations. Explain why fulfilling a reservation decreases physical stock but releasing it does not. Draw a reference diagram for immutable snapshots and the live aggregate. Verify the entire trace with tests independent of the implementation's transition table.

### M10-XP02 — Inventory boundary and error precedence investigation

**Difficulty:** Intermediate to advanced. **Revision:** Files 04, 05, 09, 11, 12.

Create a new repository and add canonical product A with 5 units. Open `R-1`. For each row derive the exact required exception class or success and the expected state from the project specification (§5, §7, §8 and §13), then test against fresh or clearly described fixtures. Do not invent a new error policy. For rows concerning terminal state, first reach that state through valid public operations in a fresh fixture.

| Case | Operation / setup | Expected outcome and evidence (complete yourself) |
|---|---|---|
| A | `reserve(' a ', 'R-1', 5)` on initial setup | |
| B | `reserve('A', 'R-1', True)` on initial setup | |
| C | `reserve('B', 'R-1', True)` | |
| D | `reserve('', 'R-1', True)` | |
| E | `reserve('A', 'r-1', True)` | |
| F | `reserve('A', 'R-1', 0)` when R-1 is CANCELLED | |
| G | `reserve('A', 'R-1', 1)` when R-1 is CANCELLED | |
| H | `add_product(' a ', 'Other widget', 1)` | |
| I | `receive('A', 10000)` when total is 5 | |
| J | `receive('A', 10001)` when total is 5 | |

Distinguish invalid type, invalid syntax, unknown SKU, duplicate SKU, invalid transition, valid quantity with insufficient stock and capacity overflow. Construct a fresh counterexample for the insufficient-stock case. Verify both error class and unchanged complete observation for each rejection; check absence of a new SKU when relevant. Add one boundary case for raw SKU length and one for the canonical identifier alphabet. Explain why using `isinstance(qty, int)` would break the exact integer contract, and why normalizing reservation IDs like SKUs would change the specified API. Reuse project V17 and other relevant acceptance evidence rather than duplicating tests unnecessarily.

### M10-XP03 — Inventory design review and mutation challenge

**Difficulty:** Advanced. **Revision:** Files 05, 06, 07, 09, 10, 12.

Use the project's public interface and R01–R30 review checklist. Investigate four proposed changes:

- Change `InventoryRepository` to keep its dictionary at class level because all stores have the same structure.
- Return the live mutable `Stock` from `InventoryService.get_stock` instead of a `StockSnapshot` to avoid constructing a snapshot.
- Replace `SKU.from_text` with an instance method that first constructs a dummy SKU.
- Allow a repeated terminal event to succeed silently without recording a new contract.

For each proposal identify the affected ownership, receiver, invariant, public return/error or lifecycle contract. Locate the corresponding original project acceptance IDs and choose one concrete counterexample. Do not treat a proposed optimization as measured evidence. In a disposable copy of your implementation select two such defects, introduce them individually, and run the unchanged requirement tests; if a defect survives, strengthen the tests against the independent contract. Restore source after each mutation and rerun the full suite. For a genuine refactor choose a different change that improves a responsibility or removes duplication without altering behavior. Record an ADR, review findings, and the focused before/after diff. Do not modify a previously approved curriculum file.

### M10-XP04 — Local equipment booking model

**Difficulty:** Advanced independent coding. **Engineering application:** Stateful backend domain component. **Revision:** Files 01–11.

A small local laboratory tracks whether individual pieces of equipment are free, booked, or checked out. Each equipment ID is a canonical uppercase ASCII alphanumeric string of 1..12 characters. User IDs are case-sensitive ASCII alphanumeric strings of 1..12 characters. No device or network control is involved. Use ordinary classes for mutable aggregates, a frozen value model for the identifier, an enum with explicit stable codes, and immutable observation records. A dictionary-backed registry owns at most 20 equipment aggregates. A service delegates operations to it. No inheritance is required; explain why you choose or avoid it.

| State | Event | Required behavior |
|---|---|---|
| FREE | book(user) | BOOKED; valid user ID retained |
| BOOKED | checkout(user) | CHECKED_OUT only if user matches the booking |
| BOOKED | cancel(user) | FREE only if user matches; clear user |
| CHECKED_OUT | return_item(user) | FREE only if user matches; clear user |
| All other pairs | any event | Reject; no mutation |

All event user IDs must satisfy the stated case-sensitive alphanumeric syntax before comparison. Define validation order explicitly (choose and document exception classes for invalid inputs, unknown ID, wrong user, duplicate ID, full registry and illegal transition). A new item starts FREE; a FREE record must not carry a user, and other states require one. Each successful service operation returns an immutable observation, not the mutable aggregate. Define a read-only observation API. Add product-like registry operations to register and look up equipment, and state methods corresponding to the four events. No implicit registration during event processing. Do not use an `assert` to reject user input.

Required evidence: class and reference diagrams; complete 3-state × 4-event matrix with legal edges; independent tests for each cell with valid inputs, wrong user, malformed IDs, duplicate key, registry capacity, separate registries, intentional sharing when two services use the same registry, and stable old snapshots; a brief function-versus-class and composition-versus-inheritance explanation. Derive results first. A reasonable implementation is small; do not introduce a database, a framework, metaclasses or unnecessary patterns.

### M10-XP05 — ML evaluation metric exporter

**Difficulty:** Advanced independent coding. **Engineering application:** ML engineering and MLOps; simulated local data only. **Revision:** Files 04–06, 08–10, 12.

Build a local exporter that accepts a frozen metric record with an exact string case ID (ASCII alphanumeric 1..16), exact integer score in 0..100, and immutable tuple of up to 5 distinct ASCII alphanumeric tags (each 1..12). Construct the same semantic record with dataclasses and attrs in separate implementations; choose one for the service with an ADR. A `from_text` alternative constructor parses exactly `ID:SCORE` (1..16-character ID, one to three decimal digits, no extra fields or whitespace). Parsed records begin with empty tags. Direct and parsed construction enforce the same invariants. Reject invalid fields before success. Define compatible subclass construction only if the subclass accepts the same required arguments; otherwise document the incompatibility.

Two interchangeable local exporters implement `format_metric(record) -> str`: one produces `ID=score` and one produces `ID,score` (the decimal representation of the validated integer; no real CSV file handling). The export service accepts the selected exporter, records the number of validated successful results and does not mutate any record. It rejects a nonstring result, propagates or explicitly translates a documented collaborator exception, and never counts a failed export. No external resources or secrets.

Write test cases for valid zero/100 scores, True, wrong nested tags, duplicates, wrong input type, malformed text, an out-of-range score, frozen reassignment, safe replacement, same-class equality, chosen field metadata or representation policy, both exporters and two incompatible fakes. Verify that independently constructed service objects do not share counters; define intentional collaborator sharing if desired. For a changed-input exercise add a third exporter without modifying the other two. Compare composition with a simple injected function. Explain why the fact that both libraries accept annotations does not ensure their validation or conversion policies agree. Do not use cross-library equality as an acceptance requirement.

### M10-XP06 — Repair and defend an AI-assisted change

**Difficulty:** Advanced review and debugging. **Engineering application:** AI-assisted software engineering. **Revision:** File 12 plus owning lesson for each defect.

Imagine an assistant proposed a single diff that (1) converts a per-instance list to a mutable class default, (2) replaces an explicit exception with `assert`, (3) removes a failing test for duplicate inputs, and (4) adds an unused dependency with a claimed faster object layout. No actual package needs to be downloaded. Identify all four risks. Separate correctness findings from maintainability suggestions and distinguish a structural refactor from changed behavior. Select an existing small local model from your own exercises; simulate two of the defects in disposable copies, demonstrate failing unchanged tests or explicitly identify the coverage gap, restore the original and rerun. Then make one independently justified safe structural change. Write a brief review containing evidence, severity, correction, regression test, dependency and version policy, and unresolved limitations. Explain every changed line without AI. If assistance supplied the repair, repeat on a fresh model before using it as independent mastery evidence.

## 7. Review checkpoints — open only after your first attempt

The five starting questions from the category roadmap are retained explicitly below. They are conceptual review answers only, not worked implementations or the full solution bank. Compare your written explanation first. The complete code solutions, trace outputs, test implementations and integrated-problem answers are intentionally withheld until you have attempted the questions. Use independent interpreter observations and the owning lesson to check other answers; request targeted review only after you can show your first attempt. The author-side review report is a verification artifact, not an assessment answer key.

<details>
<summary>Five roadmap conceptual review answers (post-attempt)</summary>

| Related question | Review answer |
|---|---|
| Q03-B03 — Why can two objects share a method but not their own per-instance tags? | Ordinary instance methods are defined on the class, share function behavior and bind the particular receiver; distinct per-instance lists must be created for each owner. Sharing is possible when deliberate, but does not meet an independence requirement. |
| Q02-B02 — What if `__init__` returns a non-None value? | The ordinary class call raises `TypeError`: `__init__` must return `None`. Object allocation and initialization are distinct. |
| Q09-B02 — Why is frozen not deep immutability? | Normal reassignment of a frozen field is blocked, but nested mutable values can still be mutated. Ownership and immutable nested representations need deliberate design. |
| Q07-B02 — Why does `super()` not mean direct parent? | It searches after the relevant anchor class in the actual receiver's method resolution order. A simple chain is enough to observe the basic rule; full C3 and cooperative multiple inheritance are later topics. |
| Q05-I03 — How do invalid stock updates leave state unchanged? | Check every required input, state and guard before committing changes. Verify errors and compare complete before/after observations. This establishes the documented local rejection behavior, not arbitrary rollback or transaction isolation. |

</details>

### Self-review and remediation index

| If you struggle with... | Revisit | Evidence to produce on a fresh variation |
|---|---|---|
| Identity, equality, reference aliasing | Files 01, 03, 08, 09 | Two objects, one alias, same values, separate state; trace |
| `self`, missing initialization, method signatures | Files 02, 07 | Bound and explicit call; failing then repaired initializer test |
| Attribute shadowing, class defaults, shared mutable lists | File 03 | Class change, instance override, two instances and fresh default |
| `cls` factory and static versus module function | File 04 | Alternative constructor preserving actual class and rejecting invalid representation |
| State ownership, encapsulation and composition | File 05 | Independent vs intentional sharing; rejection without mutation |
| Substitution and delegation | Files 06, 07 | Compatible implementations, failing counterexample and initializer trace |
| Dataclass shape, metadata and equality | File 08 | Field inspection, invalid annotated input and safe export |
| Factory, frozen and replacement | File 09 | Caller alias, nested mutation, stable immutable observation |
| Advanced fields, slots, validators and converters | File 10 | Versioned comparison, shared contract and exact integer check |
| Enum values and lifecycle | File 11 | Independent transition matrix, invalid event, valid guard boundary |
| Refactoring and test integrity | File 12 | Original contract, focused diff, unchanged tests and detected defect |
| Integrated modeling or evidence | Project brief and completion gate | Fresh scenario; actual outputs, errors, snapshots and independent tests |

Do not use a memorized answer as a passing assessment. Select one question you answered incorrectly, change its input or design constraint, implement or trace it from memory, explain the resulting behavior and demonstrate one failing case. Repeat as needed until your explanation and evidence agree. If a case is blocked by an unavailable required dependency or reference, record it and resolve it rather than claiming completion.

## 8. Completion and handoff

The question bank supports all twelve lesson competency groups in the [completion gate](completion-gate.md). It does not change the admission diagnostics, 108 local lesson criteria, 28 project acceptance criteria, nine project mastery gates, 12 module defense questions or eight fresh transfer cases. Use the gate for formal pass conditions, evidence and remediation; do not calculate a passing average across this question bank. The [project README](Projects/README.md) and project specification are the authoritative implementation orientation and business contract. The following table maps the practice material to the existing consolidated gates; the same evidence may be reused if genuinely independent and current.

| Gate | Practice evidence |
|---|---|
| MG10-01 | Admission evidence from README and gate, plus B question attempts |
| MG10-02 | All 12 groups, lesson gate records and gap remediation |
| MG10-03 | Q01–Q04, Q07, fixtures T01–T04 and T07 |
| MG10-04 | Q05–Q07, Q12; XP03–XP05 design justification |
| MG10-05 | Q08–Q10, XP05; validated records and library comparison |
| MG10-06 | Q11, XP01–XP02, XP04; independent state/event reasoning |
| MG10-07 | Actual inventory project, XP01–XP03 variations; all original acceptance evidence |
| MG10-08 | Independent A questions, XP04–XP06; gate's separate fresh transfer assessment |
| MG10-09 | Trace corrections, independent test plans and detected/restored defects |
| MG10-10 | Q12, XP03, XP06; R01–R30 and before/after evidence |
| MG10-11 | Recorded environment, bounded synthetic fixtures, safe input policy and cleanup |
| MG10-12 | Independent explanation, changed-input defense and actual implementation evidence |

Keep the approved stage evidence and template formats when available. A locally proposed evidence table does not replace the shared standard. After your attempts and remediation, consult the completion gate for the module outcome. Advanced type narrowing, generic interfaces, Protocol, descriptors, full C3/MRO computation, custom special-method contracts, iterator/generator mechanisms, decorators, context manager implementation and runtime memory engineering belong to the subsequent modules. Do not turn these questions into a premature examination of those topics.
