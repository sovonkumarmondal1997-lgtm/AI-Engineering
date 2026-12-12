# Module 13 — Practice Questions: Advanced Python Data Model and Object Design

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**File:** `practice-questions.md` (module root)  
**Scheduled position:** 68/69 category; 19/20 module  
**Baseline:** Python 3.13; local, synchronous, standard-library runtime.  
**Status:** Independent practice bank; no learner assessment results recorded.

## 1. Purpose and how to use this bank

Use this bank after studying the corresponding lessons, then return for mixed practice before the [completion gate](completion-gate.md). The objective is to predict and defend Python object behavior, implement small contracts independently, diagnose defects and select an appropriate design. Knowing a dunder method's spelling is not mastery. This bank is not a second project specification or a replacement for the 101 original lesson-level mastery criteria.

Start with the [module README](README.md) and its admission diagnostics. Work in the roadmap's recommended study order: 01 → 02 → 03 → 04 → 05 → 07 → 08 → 06 → 09 → 10 → 11 → 12 → 13 → 14. The scheduled [module roadmap](roadmap-Advanced-Python-Data-Model-and-Object-Design.md) is the navigation plan; obtain its approved version when available. The descriptor questions assume that MRO and mixin reasoning have already been studied.

### 1.1 Practice protocol

1. **Recall:** answer foundational questions in your own words without notes, AI or executing code. Define terms before using them. Draw objects and reference arrows rather than inventing memory addresses.
2. **Predict:** copy each tracing snippet into a separate local script only after recording all output lines, exception classes, dispatch order and final state. Some examples intentionally contain defects or raise caught exceptions. Do not combine snippets into one namespace.
3. **Verify:** run the unchanged snippet in a fresh process; compare the prediction with observed output. If they differ, locate the first wrong assumption. Build a minimal variation and explain the change. For GC questions, report implementation-specific observations rather than predicting portable timing.
4. **Implement:** use the specified requirements to write your own solution and an independent test plan. Use official documentation for APIs after the closed-notes attempt; record any help. Do not copy the tracing fixture as the entire implementation.
5. **Review:** identify at least one plausible defect, verify that an unchanged test fails when that defect is introduced into a disposable copy, restore the source and rerun the affected suite. Never weaken assertions or delete tests to obtain a passing result.
6. **Defend:** explain the design without AI, alter one requirement, and implement and test the fresh variation. Preserve the original attempt even if it was wrong.

Use a supported patch release of Python 3.13 and record the actual version/build. Run `python --version`, then `python question.py` from your own workspace (save the selected snippet as `question.py` first). Run unit tests with `python -m unittest discover -s tests -v` after creating tests; verify that the expected nonzero number of tests ran. Use the project's documented checker setup when static verification is requested. Do not execute intentional checker-negative files as ordinary passing runtime tests. No third-party packages are required for the trace snippets.

All data is synthetic. Keep experiments bounded (at most 1,024 records unless the owning lesson specifies a controlled measurement workload). Use fresh processes for GC and memory investigations, restore altered GC settings, and never load untrusted pickle data. Do not inspect unrelated live process data, dump confidential object contents, or run unsafe commands. No cloud credentials, network access, GPU or paid service is necessary. Use explicit validation rather than assertions for external inputs; assertions or unittest assertions are appropriate in tests.

### 1.2 Question levels and evidence

The bank contains 107 numbered questions (98 topic questions and nine mixed-topic questions), plus a changed-constraint drill. Each topic contains seven questions: two foundational (F), one intermediate tracing exercise (T), one intermediate reasoning question (R), one advanced debugging challenge (D), one advanced independent implementation (C), and one advanced engineering/verification exercise (E). Identifiers use `PQ-<lesson>-<kind><number>`; these are practice IDs, not replacements for lesson gate IDs or COL acceptance IDs. The integrated problems in §16 combine several topics. Complete solutions and the trace answer key are deliberately not included. Request feedback after an independent attempt; if you have seen a solution, use a fresh variation for mastery evidence.

For every implementation specify input types, domain bounds, return types, supported operations, errors and state ownership before coding. Include normal, boundary, invalid and failure-path tests, plus independent expected values. A correct design may use fewer special methods than requested in a hypothetical alternative; explain why. Where an exercise explicitly asks you to implement a protocol, implement that protocol rather than avoiding the learning objective.

## 2. Lesson 13.01 — Object construction

Revision: [01-init-new-and-object-construction.md](SC01-Object-Construction-Representation-and-Comparison/01-init-new-and-object-construction.md).

### Foundational

- **PQ-01-F1.** Define class, instance, allocation, initialization and invariant. Describe the normal class-call path from evaluating the arguments to binding the result. Which hook creates or returns the object, and which hook establishes its initial state? Explain `cls` versus `self` and the required return contract of each hook.
- **PQ-01-F2.** Explain how constructing a subclass of an immutable built-in differs from initializing a mutable record. Compare `__new__`, an ordinary initializer, a classmethod alternative constructor and a module-level factory. Give one situation in which each is appropriate and one case in which overriding `__new__` adds unnecessary risk.

### Intermediate — trace and reason

**PQ-01-T1.** Predict every line, including the order of hooks and the returned concrete types. Does a class call necessarily return an instance of the requested class? Does explicit invocation of `__init__` allocate a new object?

```python
class Token(str):
    def __new__(cls, text):
        print('new', text)
        if not text:
            return 'empty'
        return super().__new__(cls, text.upper())

    def __init__(self, text):
        print('init', text, str(self))

for raw in ('ab', ''):
    result = Token(raw)
    print(type(result).__name__, result)
```

- **PQ-01-R1.** A subclass constructor receives `name` and `count`; the base initializer accepts only `name`. Trace the arguments supplied to `__new__` and `__init__` in a normal class call, then explain how the subclass can explicitly arrange base initialization. What happens if a new hook returns an unrelated value or an already initialized instance? Separate the conditions for running initialization from the promise that an object is fresh.

### Advanced — design, repair and verify

- **PQ-01-D1.** A constructor writes `self.score = score` and appends `self` to a public registry before checking that the score is an exact integer in 0–10. Diagnose the failure path for `True` and 11, including the caller's binding and registry state. Design a test that catches publication of an invalid instance. Refactor validation and publication responsibilities; explain why a failed constructor is not automatically a transaction rollback.
- **PQ-01-C1.** Implement `Code(str)` for exact strings containing 1–8 ASCII letters, normalizing accepted input to uppercase in construction. Reject non-strings with `TypeError`, invalid characters or length with `ValueError`. Decide whether subclassing is allowed and document the policy. Test lowercase, uppercase, length 1 and 8, empty, length 9, digit, Unicode letter and bool. Show the immutable value is established before any optional initializer. Implement an ordinary factory returning `str` separately; compare the callers' requirements.
- **PQ-01-E1.** In a disposable class, deliberately return a non-None value from `__init__`; predict and capture the exception class, restore the implementation, and verify the original constructor tests. Write an ADR explaining why this is different from returning a different object from `__new__`. Include a fresh reinitialization probe and explain when a guard is required (for example, when equality fields must remain stable).

## 3. Lesson 13.02 — Representation, equality and hashing

Revision: [02-dunder-methods-repr-str-eq-and-hash.md](SC01-Object-Construction-Representation-and-Comparison/02-dunder-methods-repr-str-eq-and-hash.md).

### Foundational

- **PQ-02-F1.** Distinguish identity, value equality, representation and hashability. Why return `NotImplemented`? Contrast it with `False` and raising `NotImplementedError`. State the equality/hash implication and explain why its converse is not guaranteed. When should a mutable value class be unhashable?
- **PQ-02-F2.** Compare `repr`, `str`, `print`, `f'{obj!r}'` and representation inside a list. Should every representation be evaluable as Python code? Identify a safer policy for a request object that has a public ID and a private credential. Compare manual methods with generated dataclass equality, repr and hash behavior.

### Intermediate — trace and reason

**PQ-02-T1.** Predict the output and explain why a dictionary lookup can work even with distinct instances and why the set size is not determined by hash values alone. Identify which equality result is returned directly and which is resolved by an operator.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Key:
    name: str
    revision: int

    def __hash__(self):
        return 1

a, b, c = Key('r', 1), Key('r', 1), Key('r', 2)
print(a is b, a == b, a == c)
print(hash(a) == hash(c), len({a, b, c}))
print({a: 'hit'}[b])
print(a.__eq__(('r', 1)) is NotImplemented, a == ('r', 1))
```

- **PQ-02-R1.** Compare a dataclass with `eq=True, frozen=False`, one with `eq=True, frozen=True`, and a manual class defining `__eq__` but no `__hash__`. Explain hash policy, how nested mutable values can affect it, and why a generated hash need not be usable for every field combination. Describe subtype-priority dispatch and propose a clear same-concrete-type equality policy.

### Advanced

- **PQ-02-D1.** A cache key compares by `self.name` but uses `object.__hash__`. Identify the violated law without depending on a particular random hash value. Design a test that verifies equal hashes and equal-key lookup; explain why one observed successful lookup would not establish the law. Repair with an immutable equality-relevant value or intentionally unhashable design. Do not use a forced identity hash as the repair.
- **PQ-02-C1.** Implement an immutable `RegionKey` containing a nonempty exact string (1–12 code points) and exact integer version 0–3; exclude bool. Same concrete type and equal ordered fields define equality; other types are unsupported. Make an equal-key lookup work and provide a useful escaped developer representation. Test direct unsupported equality, reflexivity, symmetry, transitivity, changed version, duplicate set entries, stable hash and rejected normal mutation. Explain what is not protected against deliberate low-level mutation.
- **PQ-02-E1.** Review a hypothetical diagnostic log that includes `repr` of a request containing a token and an arbitrarily long payload. Propose bounded, non-sensitive representation and independent redaction tests using dummy data. Explain why process-randomized hashes are not durable identifiers and why a representation alone is not serialization. Connect the decision to dataset cache keys and the project's COL-05, COL-06, COL-09 and COL-14 without changing those requirements.

## 4. Lesson 13.03 — Rich comparison and total ordering

Revision: [03-rich-comparison-and-total-ordering.md](SC01-Object-Construction-Representation-and-Comparison/03-rich-comparison-and-total-ordering.md).

### Foundational

- **PQ-03-F1.** Name the six rich comparison methods and their operator spellings. Explain which method reflects `<` on the other operand. Describe what happens for unsupported ordering versus unsupported equality after applicable methods decline. Distinguish a total order from a partial order, including the non-strict and strict forms of ordering laws.
- **PQ-03-F2.** What must a class supply for `functools.total_ordering` to fill in missing ordering methods? What does the decorator not verify? Compare handwritten methods, a generated dataclass order and an explicit `key=` sorting policy. Explain why equality and order should represent compatible domain meanings when a total order is claimed.

### Intermediate

**PQ-03-T1.** Trace dispatch, including the subtype rule. Predict the four printed lines. Then propose a variant in which both operands decline the ordering operation; catch the resulting exception in your separate experiment.

```python
class Base:
    def __lt__(self, other):
        print('base lt')
        return NotImplemented

class Derived(Base):
    def __gt__(self, other):
        print('derived gt')
        return True

print(Base() < Derived())
print({1} < {1, 2})
print({1} < {2}, {1} > {2}, {1} == {2})
```

- **PQ-03-R1.** For release coordinates `(major, minor, patch)`, justify lexicographic order. For evaluation results containing latency, accuracy and ID, identify why a single implicit global order may be misleading. Design two explicit sort keys and a tie-breaking policy; discuss missing values, non-finite floats and heterogeneous types without relying on arbitrary cross-type comparisons.

### Advanced

- **PQ-03-D1.** A model ranks `a < b` by latency but defines `a == b` by accuracy alone. Construct three concrete records that reveal a contract problem if the class claims a total order. Build pairwise and triple-wise law tests with an independent oracle, then propose either a coherent value-ordering policy or removal of global ordering. Explain why successful sorting of one list is insufficient.
- **PQ-03-C1.** Implement `ReleaseCoordinate` with exact integer major/minor in 0–9, rejecting bool, with same-concrete-type equality and lexicographic ordering. Use `total_ordering` in one version and compare against tuple keys for all 100 valid coordinate pairs as a bounded domain (10,000 pair comparisons; representative triples are sufficient; no exhaustive triple run required). Check all six operators, unsupported operands, representative transitivity triples and sorted results. Choose and document hashability and mutation policy.
- **PQ-03-E1.** Compare the cost of repeated comparisons with key extraction for sorting a synthetic list of 32 records. Instrument calls, report the actual count rather than claiming a speed improvement, and explain input-order effects and why call counts are not time benchmarks. Decide how to handle equal primary keys while keeping a deterministic report policy.

## 5. Lesson 13.04 — Container protocols

Revision: [04-container-protocols-getitem-len-iter-and-contains.md](SC02-Container-Numeric-and-Callable-Protocols/04-container-protocols-getitem-len-iter-and-contains.md).

### Foundational

- **PQ-04-F1.** Define sequence, mapping, iterable, iterator and membership. Map `x[i]`, `x[a:b:c]`, `len(x)`, `bool(x)`, `iter(x)` and `v in x` to relevant special methods and fallback rules. Explain the distinct purposes of `IndexError`, `KeyError`, `TypeError` and `StopIteration`.
- **PQ-04-F2.** Explain negative indexes, slice normalization, out-of-range slice bounds, integer-like indexing (`__index__`) and zero-step slices. When do these built-in conventions become a responsibility of a custom container? Why should mapping iteration normally produce keys? Why is a container usually different from its traversal cursor?

### Intermediate

**PQ-04-T1.** Predict the output, including how a class lacking `__iter__` and `__contains__` can still support iteration and membership. Identify why the loop terminates, and whether `len` is required for that fallback.

```python
class Window:
    def __init__(self):
        self.data = ('x', 'y', 'x')
    def __getitem__(self, index):
        return self.data[index]

w = Window()
print(list(w), w[-1], w[::-2])
a, b = iter(w), iter(w)
print(next(a), next(a), next(b))
print('y' in w, 'z' in w)
try:
    len(w)
except TypeError as error:
    print(type(error).__name__)
```

- **PQ-04-R1.** Explain precedence of `__contains__`, iteration fallback and old-style indexing fallback. What changes when `__iter__` is explicitly `None`? Design a safe small probe (maximum five requests, with a fail-safe) to investigate an invalid sequence that never raises `IndexError`; do not run an unbounded membership search. Distinguish false membership from an exception in comparison.

### Advanced

- **PQ-04-D1.** A record container returns itself from `__iter__`, resets one index to zero and uses it in `__next__`. Explain why nested loops or interleaved iterators fail the stated repeatable-container contract. Construct a test with two cursors and expected independent progress. Refactor to separate storage from iterator state; do not silently change the object to an intentionally one-shot stream.
- **PQ-04-C1.** Implement `SmallScores` with 0–16 exact integers in 0–20, preserving order and duplicates and isolating the original iterable. Provide length, repeatable iteration, membership and tuple-returning slices (this exercise only). Use a bounded one-pass construction; reject a 17th element without consuming an 18th. Compare indexing/slices to an independently created tuple, including negative bounds, step -1, zero step, invalid index, empty and full inputs, and a failing input iterator. Document ownership and errors.
- **PQ-04-E1.** Compare tuple-backed membership with a separate set index for repeated queries. Use n for number of stored elements and m for number of queries; state hash/equality and input-size assumptions, construction overhead and storage trade-off. Demonstrate with duplicate records why a set alone is not a replacement for ordered storage. Document an acceptance test for retaining multiplicity, not just successful membership.

## 6. Lesson 13.05 — Operator overloading and numeric protocols

Revision: [05-operator-overloading-and-numeric-protocols.md](SC02-Container-Numeric-and-Callable-Protocols/05-operator-overloading-and-numeric-protocols.md).

### Foundational

- **PQ-05-F1.** Explain operator overloading, binary, reflected, in-place and unary numeric hooks. Map representative operations `+`, `-`, `*`, `/`, `//`, `%`, `**`, `-x`, `abs(x)` and `x += y` to hooks. Explain subtype priority, unsupported operands and why reflected subtraction cannot simply call ordinary subtraction with the same operand order.
- **PQ-05-F2.** Compare `__int__`, `__float__`, `__index__`, `__round__` and `__bool__` with relevant conversion contracts. When should an object representing a unit support conversion or indexing? Why is accepting every numeric-looking value (including bool) a risky domain decision? Explain mutation versus replacement under augmented assignment.

### Intermediate

**PQ-05-T1.** Predict which operations succeed, the reflected result, identity after `+=` and the error category. This toy class is not a complete production numeric model; identify its unsupported input paths and missing domain validation.

```python
class Count:
    def __init__(self, n):
        self.n = n
    def __add__(self, other):
        if type(other) is not Count:
            return NotImplemented
        return Count(self.n + other.n)
    def __mul__(self, other):
        if type(other) is not int:
            return NotImplemented
        return Count(self.n * other)
    __rmul__ = __mul__

x = Count(3)
y = x
print((2 * x).n, (x * 4).n)
x += Count(5)
print(x.n, y.n, x is y)
try:
    x * True
except TypeError as error:
    print(type(error).__name__)
```

- **PQ-05-R1.** For milliseconds and seconds, describe an explicit conversion policy and determine which operations should return a time value, a ratio, or an unsupported result. Explain why adding a timestamp and a duration can be meaningful while adding two timestamps may not be. Do not invent operator meanings merely because Python permits them.

### Advanced

- **PQ-05-D1.** A mutable accumulator defines `__iadd__` by modifying `self.total` before testing a maximum. Explain how an overflow exception can leave aliases observing invalid state. Design an exact-capacity test and a failure-preservation test with two names for one object; repair validation order and check that documented identity behavior remains intact.
- **PQ-05-C1.** Implement immutable `BytesCount` in 0–256, accepting only exact integers. Support same-unit addition, subtraction that rejects negative results, multiplication by exact nonnegative integers on either side, and explicit `int()` conversion. Reject unsupported operand types through the correct dispatch sentinel; document overflow as a domain error. Test zero, cap, cap+1, underflow, bool, unlike unit and alias preservation after `+=`. Explain why `__index__` is or is not part of the API.
- **PQ-05-E1.** An offline inference estimate has request count, tokens/request and price per thousand tokens. Draw the dimensional calculation before coding. Choose integer units or an exact decimal policy; do not use floating-point estimates as authoritative bills. Compare a named pure function against an operator-heavy object design, validate bounds, and test one independent hand-computed synthetic case. Explain computational cost as a function of integer size if removing the small bounds.

## 7. Lesson 13.07 — Callable objects

Revision: [07-callable-objects-with-call.md](SC02-Container-Numeric-and-Callable-Protocols/07-callable-objects-with-call.md).

### Foundational

- **PQ-07-F1.** Define callable, callable instance, configured callable and stateful callable. Describe what `callable(x)` can and cannot establish. Explain the role of `__call__`, argument binding, class calls versus instance calls and the difference between a special method resolved implicitly and ordinary attribute access.
- **PQ-07-F2.** Compare an ordinary function, closure, `functools.partial` and a callable class. Give a justified use case for each. Distinguish configuration from mutable per-call state, and a callback's static signature from its actual input validation and effect contract.

### Intermediate

**PQ-07-T1.** Predict the five values printed on two lines, drawing separate instance state and the alias. Then add a third instance in a fresh variation and check which state should change.

```python
class Tally:
    def __init__(self, start=0):
        self.total = start
    def __call__(self, n):
        self.total += n
        return self.total

a, b = Tally(), Tally(10)
alias = a
print(a(2), b(2), alias(3))
print(a.total, b.total)
```

- **PQ-07-R1.** Design a callable protocol for a callback with `score: int` and keyword-only `source: str` returning `bool`. Compare it with a simple `Callable[[int], bool]`. Explain which static constraints a checker can evaluate and which behavior (valid scores, no side effects, meaningful decisions) needs runtime tests. Produce a positive and a separately stored negative checker fixture.

### Advanced

- **PQ-07-D1.** A class-based scorer uses `history = []` at class level and appends before validating each input. Explain both cross-request leakage and failed-call mutation. Write tests for two instances, invalid bool and out-of-domain input. Refactor to an explicit bounded per-instance history, or remove history if not required. Verify state remains unchanged after a rejected call.
- **PQ-07-C1.** Implement a callable `ScoreBand` with configured exact integer lower/upper bounds 0–20, lower ≤ upper, returning whether an exact integer score lies inclusively in the interval. Reject invalid values rather than coerce. Provide a callable type contract, normal and boundary tests, two independent configurations and a closure implementation with the same contract. Explain when immutable configuration is useful.
- **PQ-07-E1.** Design a bounded stateful callback tracking count and maximum of at most 32 valid samples, with an explicit reset policy. Test full capacity, failed update and state isolation. Review whether it can be shared by concurrently executing requests; state that concurrency is outside this module and specify the required ownership boundary rather than claiming thread safety. Explain when a stateless function should replace the class.

## 8. Lesson 13.08 — Abstract base classes and collection ABCs

Revision: [08-abstract-base-classes-and-collections-abc.md](SC02-Container-Numeric-and-Callable-Protocols/08-abstract-base-classes-and-collections-abc.md).

### Foundational

- **PQ-08-F1.** Define `ABC`, `ABCMeta`, `abstractmethod`, concrete subclass, virtual subclass and subclass hook. When is an incomplete concrete subclass rejected? Can an abstract method provide a reusable implementation? What does registration establish and what does it not add to the registered class?
- **PQ-08-F2.** Compare `Iterable`, `Iterator`, `Collection`, `Sequence`, `Mapping`, `MutableSequence`, `MutableMapping` and `MutableSet`. Identify required primitive operations and examples of inherited mixin operations for sequences and mappings. Explain nominal membership, structural interface compatibility and why neither proves the full behavioral contract.

### Intermediate

**PQ-08-T1.** Predict all three printed lines and explain what each membership test means. Explain why a virtual subclass need not gain implementations or enforce an abstract method.

```python
from abc import ABC, abstractmethod

class Reader(ABC):
    @abstractmethod
    def read(self):
        pass

class Missing(Reader):
    pass

class Registered:
    pass

Reader.register(Registered)
try:
    Missing()
except TypeError as error:
    print(type(error).__name__)
obj = Registered()
print(isinstance(obj, Reader), hasattr(obj, 'read'))
print(issubclass(Registered, Reader), Reader in Registered.__mro__)
```

- **PQ-08-R1.** Compare an explicit ABC, a `Protocol` and an ordinary function accepting any object with `parse`. Design a narrow parser interface and a fake that preserves its error and result contract, not just method names. Explain why a runtime-checkable protocol does not verify the method signature or semantic correctness. Identify when inheritance provides useful reusable code versus unnecessary coupling.

### Advanced

- **PQ-08-D1.** A custom `Sequence` stores a linked chain and inherits sequence iteration; each index lookup traverses from the head. Derive the element-visit count for iterating n items when lookup i visits i+1 nodes; exclude or separately count final failing lookup. Compare with direct traversal. Instrument the small sizes 4, 8, 16, 32; report observed counts and explain the cost model without claiming universal timing.
- **PQ-08-C1.** Implement a read-only `Mapping[str, int]` over at most eight unique validated identifiers (1–8 exact string code points), values exact integers 0–20. Decide whether construction accepts a mapping or sequence of pairs; document duplicate policy. Implement the required methods and verify inherited `get`, `keys`, `values`, `items`, membership, missing-key behavior, stable iteration and independent storage. Test the inherited contract instead of simply asserting `isinstance`. Explain the changes needed for a mutable mapping without implementing unnecessary mutation.
- **PQ-08-E1.** In a disposable example compare an abstract parser subclass missing `parse`, a registered virtual subclass with a wrong `parse` signature and a compliant implementation. Separate construction, ABC membership, static diagnostics and observed behavior. Write a contract test suite that rejects the second implementation regardless of its membership. Keep any static-negative fixture outside normal runtime discovery.

## 9. Lesson 13.06 — Properties and computed attributes

Revision: [06-properties-and-computed-attributes.md](SC03-Properties-Descriptors-and-Attribute-Lookup/06-properties-and-computed-attributes.md).

### Foundational

- **PQ-06-F1.** Define managed, stored, computed and cached attributes. Explain the purpose of the `property` constructor, `@property`, `.setter` and `.deleter`; what receiver and arguments each hook receives; and what happens if a property has no setter or deleter. Distinguish read-only access from immutability of the object returned.
- **PQ-06-F2.** When is a property more readable than a method? Compare an inexpensive derived value, a costly aggregate, a network fetch and a state-changing command. Explain public attribute API evolution from a stored attribute to a property and why compatibility must include errors, cost, side effects and assignment behavior, not merely the attribute name.

### Intermediate

**PQ-06-T1.** Predict the lines and the object state after each access. Explain why one computed value changes and the other does not until the last operation. Identify the assumptions behind the cached value.

```python
from functools import cached_property

class Stats:
    def __init__(self):
        self.samples = [2, 4]
    @property
    def total(self):
        return sum(self.samples)
    @cached_property
    def cached_total(self):
        return sum(self.samples)

s = Stats()
print(s.total, s.cached_total)
s.samples.append(6)
print(s.total, s.cached_total)
del s.cached_total
print(s.total, s.cached_total)
```

- **PQ-06-R1.** An interval exposes setters for lower and upper bounds individually. Both must be valid integers and lower must not exceed upper. Explain why moving `[2,4]` to `[6,8]` by separate updates can fail depending on order. Design a pair-update operation with validation before publication; compare two independent fields with tuple-backed state. This is single-threaded state consistency, not a concurrency guarantee.

### Advanced

- **PQ-06-D1.** A setter uses `self.width = value` inside `def width(self, value)`. Diagnose the recursive access, write a minimal failure reproducer with a caught `RecursionError` in a disposable process, and propose a backing-field design. Then examine a second defect where `area` is stored once but dimensions can change. Write an unchanged test that catches the stale value before repairing it.
- **PQ-06-C1.** Implement `CapacityWindow` with exact integer min/max in 0–32, min ≤ max, a validated pair update, managed single-bound updates, read-only width and an optional label that may be deleted. Define the unset-label error policy explicitly. Verify empty-width case, invalid type including bool, reversed bounds, mutation after validation, deletion and repeated deletion, two independent instances and read-only assignment rejection. Do not re-use the integrated project's limits as these local constraints.
- **PQ-06-E1.** Compare computing an aggregate on each read with caching it for a stable dataset. Instrument element visits for 8, 16 and 32 values and four reads per case, including a mutation and explicit invalidation. State assumptions and derive the read and invalidation costs. Discuss why `cached_property` requires suitable instance storage and, on 3.13, does not guarantee exactly-once evaluation under concurrent access. Keep actual timing optional and do not infer thread safety.

## 10. Lesson 13.09 — MRO, super and cooperative inheritance

Revision: [09-mro-super-and-cooperative-inheritance.md](SC04-Inheritance-MRO-and-Mixins/09-mro-super-and-cooperative-inheritance.md).

### Foundational

- **PQ-09-F1.** Define base class, derived class, linearization, diamond, MRO and C3. Explain local precedence ordering and monotonicity. State the C3 merge rule for a candidate head and explain what it means when no legal candidate remains. Distinguish an inherited method from a method explicitly invoked on a chosen class.
- **PQ-09-F2.** What does `super()` search, and after which class does the search begin? Explain the anchor and receiver in `super(Current, obj)`, and what information zero-argument `super()` uses in an ordinary method. How does classmethod delegation differ? Why is `super()` not a fixed parent reference?

### Intermediate

**PQ-09-T1.** Trace a diamond MRO: for `Both(Left, Right)` sharing `Root`, write each parent linearization, merge candidates and rejected heads, final MRO and the three output lines. Explain the difference between normal lookup and the explicit anchored call.

```python
class Root:
    def chain(self):
        return ['Root']
class Left(Root):
    def chain(self):
        return ['Left'] + super().chain()
class Right(Root):
    def chain(self):
        return ['Right'] + super().chain()
class Both(Left, Right):
    pass

b = Both()
print([c.__name__ for c in Both.__mro__])
print(b.chain())
print(super(Left, b).chain())
```

- **PQ-09-R1.** On paper compute `A(X,Y)` and `B(Y,X)` where `X` and `Y` are independent subclasses of `object`. Try to merge for `C(A,B)`, then verify using a small class definition in a `try` block. Explain the contradiction rather than memorizing the interpreter error text. Repeat with `B(X,Y)` and a fresh final class. Record actual `__mro__` for the valid variant.

### Advanced

- **PQ-09-D1.** A diamond's left and right initializers each explicitly call `Root.__init__`, and the final class calls both. Root creates a mutable buffer and increments an invocation counter. Describe duplicate initialization, lost state and possible repeated side effects. Write a counter-based regression test independent of a final trace list that could itself have been overwritten. Refactor to cooperative forwarding, one call per participant.
- **PQ-09-C1.** Implement a small diamond configuration with required keyword-only `region` (exact string length 1–8), `capacity` (exact integer 1–16) and root-owned `name` (exact string length 1–8). Each participant consumes only its designated argument and forwards remaining keywords; the terminal rejects leftovers. Ensure failed construction never publishes a usable invalid config. Calculate MRO by hand for both legal base orders, verify actual calls exactly once and test missing/extra/invalid arguments. Count actual terminal invocations, not just final values.
- **PQ-09-E1.** Design a cooperative transformation chain with two order-sensitive operations on short synthetic text. Predict normal entry/return order and exception unwind order. Include a bounded input failure and verify that no participant swallows it. Compare the C3-based solution with explicit function composition and justify the chosen order. Explain why the cost of the chain depends on the number and work of participants rather than assuming inheritance makes it free.

## 11. Lesson 13.10 — Mixins and multiple inheritance pitfalls

Revision: [10-mixins-and-multiple-inheritance-pitfalls.md](SC04-Inheritance-MRO-and-Mixins/10-mixins-and-multiple-inheritance-pitfalls.md).

### Foundational

- **PQ-10-F1.** Define a mixin as a design role, not a separate Python keyword. Compare a focused behavior mixin, a base class defining a full domain entity and a collaborator held by composition. Explain why an apparent is-a relationship or a desire for code reuse alone does not justify multiple inheritance.
- **PQ-10-F2.** Identify three classes of conflicts: method names, attribute names (including managed attributes), and initializer/signature requirements. Explain how hidden host requirements and mutable class state affect reuse and substitutability. What should the mixin's host contract and ownership policy document?

### Intermediate

**PQ-10-T1.** Predict both formatting outputs and the final two history lengths. Draw the MRO for both hosts and a reference graph for the history list. Explain which behavior is deliberate and which state sharing is a defect if each host must track its own calls.

```python
class End:
    def render(self, text):
        return text
class BracketMixin:
    def render(self, text):
        return '[' + super().render(text) + ']'
class DoubleMixin:
    def render(self, text):
        return super().render(text) * 2
class HistoryMixin:
    history = []
    def remember(self, text):
        self.history.append(text)
class A(BracketMixin, DoubleMixin, HistoryMixin, End):
    pass
class B(DoubleMixin, BracketMixin, HistoryMixin, End):
    pass

a, b = A(), B()
print(a.render('x'), b.render('x'))
a.remember('x')
print(len(a.history), len(b.history))
```

- **PQ-10-R1.** A formatting mixin calls `self.record_id.upper()` but imposes no explicit host contract. Compare documenting a required attribute, declaring an abstract property, using a narrow structural protocol and passing the identifier as a function argument. Explain which failure each can catch and why none removes the need for runtime input validation at an external boundary.

### Advanced

- **PQ-10-D1.** Two mixins each use `_cache` with incompatible data types and one initializer does not forward. Draw the possible MRO and failure points; design separate tests for storage collision, missing initializer and changed base order. Propose distinct ownership or explicit composition, keeping observable formatting behavior unchanged. Explain why renaming one field alone may not solve the forwarding contract.
- **PQ-10-C1.** Implement a focused label-formatting capability on hosts that expose a validated identifier (exact string, 1–8 ASCII alphanumeric characters). Support two deliberate display policies: uppercase then wrap in `<>`, and wrap then append a suffix `!`. Implement a cooperative mixin chain for the first policy and an explicit composition solution for both. Verify exact output, invalid values and independence of two host instances. No hidden network access, global registry or shared mutable cache is allowed. Identify the host contract in code or documentation.
- **PQ-10-E1.** Review a hypothetical AI provider adapter using five mixins (authentication, logging, formatting, retry, cache). You are not implementing network or retry infrastructure. Draw the dependencies and state owners; identify which responsibilities are domain behavior and which are independent policies. Recommend a minimal composition boundary and specify contract/regression tests with local fakes. Explain why a base reorder can be a behavior change requiring review, and why no concurrency or production resilience guarantee follows from this refactor.

## 12. Lesson 13.11 — Descriptors and attribute lookup order

Revision: [11-descriptors-and-attribute-lookup-order.md](SC03-Properties-Descriptors-and-Attribute-Lookup/11-descriptors-and-attribute-lookup-order.md). Complete 13.09 and 13.10 before this section's advanced work.

### Foundational

- **PQ-11-F1.** Define descriptor, data descriptor, non-data descriptor and owner. Describe `__get__`, `__set__`, `__delete__`, `__set_name__` and the role of instance versus owner arguments. What lookup precedes the instance dictionary? Explain the first matching class entry in the MRO and why a later base's data descriptor does not necessarily override it. Include the case of a set-only descriptor when describing read behavior.
- **PQ-11-F2.** Compare ordinary instance lookup, class lookup, `super()` lookup and implicit special-method lookup. Explain the relationship of functions, bound methods, static methods, class methods, properties and slot descriptors to binding. Distinguish `__getattribute__` from the `__getattr__` fallback and explain when static inspection is useful.

### Intermediate

**PQ-11-T1.** Predict all four output lines, including the owner used during class access. Trace first class entry selection, data/non-data precedence and the effect of an instance dictionary entry. Explain which backing values are unused during a read.

```python
class NonData:
    def __get__(self, instance, owner):
        return 'nondata:' + owner.__name__
class Data:
    def __get__(self, instance, owner):
        return 'data:' + owner.__name__
    def __set__(self, instance, value):
        instance.__dict__['_saved'] = value
class Parent:
    x = Data()
    y = NonData()
class Child(Parent):
    pass

c = Child()
c.__dict__.update(x='shadow-x', y='shadow-y')
print(c.x, c.y)
print(Child.x, Child.y)
c.x = 7
print(c.__dict__['_saved'], c.x)
print(super(Child, c).y)
```

- **PQ-11-R1.** Sketch a class with `__getattr__` returning a fallback for missing names and a property whose getter accidentally raises `AttributeError`. Predict how the fallback may mask the actual getter error. Write a small experiment after prediction and compare normal access with `inspect.getattr_static`. Explain why `hasattr` can execute code, and why inspecting an arbitrary object is not necessarily side-effect-free.

### Advanced

- **PQ-11-D1.** A reusable descriptor saves `self.value` on the descriptor object rather than on the host, and a single descriptor instance is assigned to two names. Predict the state leaks across hosts and across fields. Write isolation and deletion tests before refactoring; use an explicit binding policy to reject unsupported duplicate use. Explain how late assignment differs from class-body assignment with respect to `__set_name__`.
- **PQ-11-C1.** Implement `BoundedInt` with per-field inclusive exact integer bounds, per-instance storage and automatic name binding. Allow class access for inspection; reject invalid types and out-of-range values before storing. Define unset-read and deletion semantics (`AttributeError` for absent managed value) and reject repeated descriptor binding to another owner/name if not supported. Use two fields on two hosts and a derived host. Test initial values, lower/upper boundaries, bool, wrong type, failed updates, class access, deletion and data-descriptor precedence. Use ordinary dict-backed hosts for this task; document slot-host limitations rather than hiding them.
- **PQ-11-E1.** A configuration model has five fields with identical range validation and one field with a cross-field invariant. Compare individual properties, a reusable descriptor and a constructor validator with explicit update methods. Demonstrate that a descriptor validating each field independently cannot by itself establish every cross-field invariant. Provide a typed getter design for class versus instance access (or document a simpler supported interface), static positive and negative fixtures, and actual runtime checks. Avoid global framework or metaclass implementation.

## 13. Lesson 13.12 — Slots and memory layout

Revision: [12-slots-and-memory-layout.md](SC05-Memory-Layout-Copying-and-Object-Lifecycle/12-slots-and-memory-layout.md).

### Foundational

- **PQ-12-F1.** Compare instance dictionaries, class attributes and slot descriptors. Why does `__slots__` not imply immutability? Explain how dynamic attribute restrictions depend on the class hierarchy, and how an inherited `__dict__` or `__weakref__` changes the effective interface.
- **PQ-12-F2.** Explain `@dataclass(slots=True)`, `weakref_slot=True` and `frozen=True` in the 3.13 baseline. Which are separate choices? Describe shallow immutability, inherited slot names, same-name redeclaration hazards and possible incompatible multiple-inheritance layouts. Distinguish language-level slot behavior from CPython object layout, allocator and memory-size details.

### Intermediate

**PQ-12-T1.** Predict the output, including the success or failure of new attribute assignment. Explain why a derived class without slots can regain a dictionary. Classify weak-reference capability and attribute storage independently. Do not predict any memory size in bytes from this code.

```python
import weakref

class Fixed:
    __slots__ = ('score', '__weakref__')
class Open(Fixed):
    pass
class StillFixed(Fixed):
    __slots__ = ()

for cls in (Fixed, Open, StillFixed):
    obj = cls()
    obj.score = 3
    try:
        obj.extra = 4
    except AttributeError:
        extra = False
    else:
        extra = True
    print(cls.__name__, hasattr(obj, '__dict__'), extra, weakref.ref(obj)() is obj)
```

- **PQ-12-R1.** On paper design two classes with nonempty independent slot layouts and a common slotted base; predict which simple multiple-inheritance shapes conflict and why. Confirm with a bounded class-definition probe that catches `TypeError`. Do not rely on exact CPython exception strings. Explain why copying all base slot names into a subclass is not a safe repair; consider composition or a stateless mixin with empty slots.

### Advanced

- **PQ-12-D1.** A refactor adds slots to a dataclass used by a weak registry and an extension that attaches a diagnostic attribute. Identify the behavioral compatibility changes and tests needed before release. Design an equivalent weak-reference-enabled variant, then decide whether removing dynamic state is acceptable. Explain why slots and frozen assignment guards are not security controls.
- **PQ-12-C1.** Implement two versions of a small metadata record with exact string identifier length 1–16 and exact integer attempt 0–3. One version is dict-backed; the other uses slots and supports weak references. Both must provide identical documented public operations and reject invalid input. Verify mutation policy, equality/repr policy if present, weakrefs, ordinary field access and dynamic attribute policy. Describe the intentional difference in dynamic assignment; don't claim that all private storage behavior is interchangeable.
- **PQ-12-E1.** Reproduce the required measurement procedure from lesson 13.12: equivalent plain/slotted dataclass populations, identical payloads, fresh child processes, warmup and baseline, bounded counts and three repeats per configuration. Use the owning lesson's actual population limits and commands rather than substituting `sys.getsizeof` alone. Compare equal-feature weakref-enabled variants separately; report retained traced allocations, peak and variation, not estimated RSS. Explain what `getsizeof`, `tracemalloc`, and process RSS each include or omit, and decide if the observed trade-off justifies changing an API. If measurements cannot run, mark the required evidence blocked rather than estimate results.

## 14. Lesson 13.13 — Copying, pickling and object lifecycle hooks

Revision: [13-copying-pickling-and-object-lifecycle-hooks.md](SC05-Memory-Layout-Copying-and-Object-Lifecycle/13-copying-pickling-and-object-lifecycle-hooks.md).

### Foundational

- **PQ-13-F1.** Define alias, shallow copy, deep copy, graph, cycle and memo. Compare assignment, `copy.copy`, `copy.deepcopy`, `copy.replace` (3.13+) and `dataclasses.replace`. Why is deep copying not a promise that every object has a new identity? Explain how shared references and cycles should be preserved under the chosen graph contract.
- **PQ-13-F2.** Distinguish copying, serialization, deserialization and application-state restoration. Explain the purpose of `__copy__`, `__deepcopy__`, `__getstate__`, `__setstate__`, `__getnewargs_ex__` and reduction hooks at the lesson's depth. Why can normal initialization be skipped during reconstruction? What limitations apply to functions/classes by qualified name, protocol version, schema changes, resources and untrusted bytes?

### Intermediate

**PQ-13-T1.** Draw four reference diagrams (original after construction, shallow copy, deep copy, after append). Predict the output, including internal alias and cycle preservation. Explain why a new memo must not be created for every child during a single copy operation.

```python
import copy

shared = [1]
a = [shared, shared]
a.append(a)
b = copy.copy(a)
c = copy.deepcopy(a)
shared.append(2)
print(a[0], b[0], c[0])
print(b[0] is a[0], b[2] is a)
print(c[0] is c[1], c[0] is a[0], c[2] is c)
```

- **PQ-13-R1.** Design a restoration contract for a versioned evaluation record: v1 uses `rating` as an exact integer 0–5; v2 uses `score` as an exact integer 0–100 and a required version field. Decide a documented mapping from v1 to v2, reject unknown versions, bool, invalid or extra keys, and validate everything before assigning state. Explain how the restoration schema version differs from a pickle protocol number. Use data-only local fixtures; do not load downloaded pickles.

### Advanced

- **PQ-13-D1.** A node's custom deep-copy hook recurses into its children before recording the new node in the shared memo. Another version calls `deepcopy(child)` with no memo for every edge. Describe two distinct failure modes; create a self-cycle and two edges to one shared child. Write tests for termination and graph identity relationships without comparing object addresses or relying on recursive value equality. Repair and rerun unchanged tests. Keep graphs tiny and catch the expected recursion failure only in a disposable process.
- **PQ-13-C1.** Implement a copy-aware `SnapshotNode` with exact string name length 1–8 and a bounded mutable adjacency list (max four edges per node; test graphs at most four nodes). Specify shallow versus deep ownership, whether immutable policy data may be shared and whether subclasses are supported. Verify a self-cycle, two-node cycle, repeated child, separate copying operations and source mutation. In a separate value model implement a small validated v1/v2 state-restoration hook as in R1; test bad state on an already initialized valid object with unchanged state on rejection. If you demonstrate pickle, serialize and deserialize only your own newly created instance in the same trusted local script.
- **PQ-13-E1.** Design a data-only JSON interchange contract for a score record (max 1 KiB UTF-8 input, expected exact schema, explicit range/type and duplicate-key policy), and compare with local trusted pickle for Python-specific reconstruction. Propose tests for oversized input, malformed data, wrong keys, duplicate keys, bool, unknown version and state preservation. Discuss why authenticating pickle does not make arbitrary untrusted producers safe, and why validation in `__setstate__` is not protection against arbitrary code execution during loading. Explain why copying a live file/socket/lock owner generally needs a specific policy or rejection, not generic deepcopy.

## 15. Lesson 13.14 — Python object model and garbage collection

Revision: [14-python-object-model-and-garbage-collection.md](SC05-Memory-Layout-Copying-and-Object-Lifecycle/14-python-object-model-and-garbage-collection.md).

### Foundational

- **PQ-14-F1.** Define strong reference, weak reference, root/reachability, isolated cycle, reference counting, cyclic collector, finalization and resurrection. Explain the role and limitations of `__del__` and the distinction between Python language guarantees and CPython reference-counting/GC implementation. Why does `del` not guarantee immediate cleanup? Distinguish object lifetime from file, buffer or other external resource lifetime.
- **PQ-14-F2.** Explain `gc.isenabled`, `gc.disable`, `gc.enable`, `gc.collect`, `gc.get_count`, `gc.get_stats`, `gc.is_tracked`, `sys.getrefcount`, `weakref.ref`, `WeakValueDictionary`, `WeakKeyDictionary`, `WeakMethod` and `weakref.finalize` at an appropriate level. Identify what each observes or controls, and one misleading interpretation of each group of APIs. Discuss why exact counts, generation policies, timing and object layout depend on the interpreter/version/build.

### Intermediate

**PQ-14-T1.** Predict the first two lines from reachability; make a separate CPython 3.13 observation prediction for the last line. Explain the strong paths before and after `del a`, and why calling `gc.collect()` does not collect a reachable object. Do not treat the last observed result as a universal finalization-time guarantee.

```python
import gc
import weakref

class Node:
    pass

a = Node()
a.link = a
owner = [a]
probe = weakref.ref(a)
del a
gc.collect()
print(probe() is not None)
print(owner[0].link is owner[0])
owner.clear()
gc.collect()
print(probe() is None)
```

- **PQ-14-R1.** A `weakref.finalize` callback is registered using a bound method of the object being observed. Draw the strong-reference path that can retain the object. Compare a callback using only independent cleanup data; distinguish best-effort finalization from context-managed cleanup. Explain how a debugging tool retaining referents or `gc.DEBUG_SAVEALL` can change the observations being measured. No experiment should intentionally leak real resources or leave debug flags enabled.

### Advanced

- **PQ-14-D1.** A weak registry actually stores closures that capture the referents strongly. Design a fresh-process test with one live owner and one expired owner, avoiding accidental local strong references during the probe. Refactor to weak storage, define missing/expired lookup and duplicate/capacity policy, and retest. Separately find the flaw in relying on `__del__` alone to close a resource; test normal and exceptional explicit closure with the wrapper still reachable.
- **PQ-14-C1.** Implement a non-owning registry for up to eight live records identified by exact strings of 1–8 characters; duplicate live keys are rejected, expired keys may be reused, missing lookup raises a documented error. Hold owners separately and demonstrate expiry under the recorded interpreter. Implement a context-managed `LocalBuffer` with at most 16 bytes written, explicit idempotent close, no nested/repeated entry after closure, error propagation and no writes after close. Test exact capacity, one-byte overflow preserving previous contents, exception during the body, wrapper still referenced and actual closed-state observation. Resource cleanup must not depend on GC timing.
- **PQ-14-E1.** Reproduce the bounded retained-allocation experiment from lesson 13.14 (use its population sizes, payload and fresh-process methodology). Before execution, draw the ownership graph and predict the direction of retained traced allocation after dropping the history list; do not predict exact bytes. Record actual samples, weak probe state, baseline/peak, Python build and limitations. Contrast legitimate retention, an application leak and allocator retention; explain why a smaller traced value does not imply an equal RSS/GPU reduction. If required evidence cannot be collected, record it as blocked.

## 16. Mixed-topic engineering problems and interview preparation

Complete the following fresh problems after the topic-by-topic bank. These are independent transfer tasks, not additional compulsory projects or replacement gate tasks. For each, give a short design defense, implement only the requested local behavior, and test with a second independently chosen fixture. Treat constraints as exercise-specific; do not import them into the authoritative project contract.

### 16.1 Integrated problems

**PQ-X-01 — Cache identity and ranking policy (13.01–03, 13.05).** An offline evaluator compares model releases using dataset name, revision, accuracy score and latency. Design a small immutable key consisting only of dataset ID and revision, with an explicit same-type equality/hash contract. Evaluation results may contain different scores for the same key; define whether duplicates are retained or reported as conflicts. Use exact strings of 1–16 code points, exact integer revisions 0–9, scores 0–100 and latency in integer milliseconds 0–1,000. Keep at most 16 records. Provide two separate sort policies: lowest latency then ID/revision, and highest score then ID/revision. Explain tie stability when all key fields match. Test equal keys from distinct constructors, conflicting results, changed order, unsupported operands and invalid values. For synthetic records with scores 75 and 90 and latencies 20 and 40, write your own predicted order for both policies before executing. Justify why the record need not define `__lt__` globally. Do not implement an actual model API.

**PQ-X-02 — Repeatable evaluation selection (13.02, 13.04, 13.08, 13.12).** An evaluation script receives an ordered collection of at most 16 validated case IDs (exact strings of 1–12 code points). Choose a built-in tuple or a custom read-only `Sequence`, based on whether domain validation merits the additional API. For the custom version preserve duplicates, isolate source mutation, define slice result type explicitly and implement the interface with appropriate exceptions. Compare two iterator cursors and the results of `count`, `index`, `reversed`, membership and slices against a tuple oracle. Write a typed generic consumer returning the first two available items as a tuple (empty and singleton inputs supported). Discuss why iterable and sequence annotations communicate different guarantees. Propose, but do not assume, a storage optimization; demonstrate equal-feature measurement if claiming memory savings. This exercise is not a substitute for IdentifierBatch.

**PQ-X-03 — Managed model configuration (13.06, 13.07, 13.09–11).** A local scoring policy accepts integer values 0–100 and maintains validated configuration `min_score ≤ max_score` in the same domain. Provide an atomic update operation for both bounds, read-only width and an immutable or otherwise explicitly owned callable configuration. If a new policy replaces the old one, define what happens to existing references. Compare two properties versus a reusable descriptor for independent bounded fields; explain the location of cross-field validation. Add optional formatting as a separate policy rather than changing acceptance semantics. Test all boundary scores, rejected invalid updates, independent instances and stale-cache risks. Review an inheritance alternative and compute its MRO if used; justify a simpler composition when possible.

**PQ-X-04 — Versioned local snapshot (13.01, 13.02, 13.12–13).** A local catalog contains at most eight case records; each has a stable identifier (exact str, 1–8 characters), exact integer score 0–20 and at most four string tags. Design live state and a separate data-only snapshot schema. Specify whether repeated references to a shared tags list are intentionally preserved or removed when copying; verify the chosen contract with graph tests. Serialize bounded JSON (max 2 KiB UTF-8), use a version field, reject invalid keys, bool and oversized input, and validate before updating live state. Keep a known-good state and test that failed restoration does not alter it. Compare memory/layout requirements before choosing slots; do not claim JSON preserves arbitrary Python identity or cycles. No untrusted pickle. Document the distinction between a graph snapshot and an interchange format.

**PQ-X-05 — Ownership and deterministic session lifetime (13.07–08, 13.12–14).** Build a local evaluation session that owns at most four synthetic records, optionally exposes a weak observer of them, and writes at most 64 bytes to an explicitly managed in-memory buffer. Define which component owns each object and resource, what observers may see after the session ends, and whether strong references supplied by callers extend record lifetime. Implement normal and exceptional cleanup and test that the buffer is closed even if the session wrapper is retained. Test duplicate IDs and capacity limits, expired observer handling after an explicit collection probe, and failed writes without partial mutation. Explain why retaining records in a history list prevents reclamation, why `gc.collect()` is not a release API and why a bound-method callback may retain its receiver. Draw the ownership graph for both success and error paths; no real service, file descriptor or GPU resource is necessary.

**PQ-X-06 — Code review and project contract defense (all applicable lessons).** Use [IdentifierBatch project specification](Projects/01-custom-collection-and-equality-contract.md) and [project orientation](Projects/README.md) as the authority. Without changing their rules, choose four acceptance IDs covering construction, slicing, equality/hash and a failure path, write a new fixture and independent oracle for each, and explain the risks if any test is removed. Add a fifth case for a previously untested supported index or input iterator. Compare the project's hashable design to a deliberately mutable unhashable alternative in a separate scratch file; never submit that alternative in place of the project. Review a hypothetical AI-proposed optimization that sorts identifiers and deduplicates them; explain whether it is behavior-preserving. Introduce a single deliberate defect in a disposable implementation copy, capture the original test failure, restore and rerun all affected tests. This exercise supplies additional evidence only when mapped to actual COL requirements; all COL-01–22 and the existing project rubric/defense still apply.

### 16.2 Prerequisite-transfer interview drills (M10–12)

These questions apply already learned prerequisites to M13; they do not introduce a new typing, generator or decorator curriculum.

- **PQ-X-07 — Type contract versus data validity.** Design a typed consumer of a read-only `Sequence[int]` with nullable result for an empty sequence. Explain a type alias versus a distinct domain value; why mutable generic containers have different variance constraints from read-only interfaces; and how a checker may narrow an optional result. Create one valid fixture and one deliberately incompatible argument fixture, record the expected diagnostic category, and verify separately with the project's checker. At runtime test wrong types, bool and semantic bounds. Explain why `cast`, an annotation or a successful check cannot convert or validate a raw record. Compare a dataclass and an ordinary class for the value contract; keep fields and ownership explicit. Revisit M11 for advanced narrowing or variance details if necessary.
- **PQ-X-08 — Iterator and wrapper contracts.** A bounded generator yields local IDs from a sequence, and a callable policy filters them. Trace generator creation, suspension, exhaustion and explicit close when only the first result is consumed; show `try/finally` cleanup in a local list of event markers. Distinguish an iterable container from a single-pass generator. Design a small wrapper preserving the callable's static parameter contract and relevant metadata; explain `functools.wraps`, `ParamSpec` and the difference between introspected and actual binding. Test a wrong argument and propagated exception, rather than assuming a wrapper that preserves a name preserves every behavior. Revisit M12 for full wrapper and generator delegation mechanisms.
- **PQ-X-09 — Failure during acquisition.** Two independent local context managers acquire in-memory buffers. The second deliberately raises a synthetic error during entry. Predict which already acquired resource must be released; build a minimal local example using `ExitStack` and an event list. Explain how a context manager handles normal return, a body exception and entry failure, when suppression is legitimate and what a generator-based context manager must guarantee. Test actual closure of the first resource and propagation of the intended exception. Explain why merely deleting the resource wrappers is not the solution. No external acquisition is required.

### 16.3 Independent changed-constraint drill

Select one previously attempted question, then ask an assessor to change a constraint or choose a fresh variation yourself after completing the original. Examples: replace the immutable key's version field with an ordered pair; change the bound of a sequence; reverse the order of a cooperative transformation; add a new shared graph edge; remove one owner reference. Without consulting the old implementation or AI, redraw the state, predict consequences, implement the variation, and demonstrate one failing case and its correction. Keep the new tests independent of the implementation. Explain why your solution still satisfies the revised contract, which earlier assumptions no longer apply, and whether your chosen abstraction is still needed. Do not change the actual curriculum project or gate contract.

## 17. Evidence, review and remediation

### 17.1 Self-review ledger

Use one row per attempted question or fresh variation. Keep original predictions and failed attempts; record actual stdout/stderr, exit codes and test names for experiments. For code questions include the original source revision, independent expected result, observed result, diff and verification after repair. Record checker name/version/configuration and actual diagnostics where required; if unavailable mark blocked. For measurements record raw samples, workload, Python version/build and limitations, not only a percentage. Do not fill an actual-result field with a suggested expectation. Use the approved shared completion-evidence template when available; the following is a local provisional record, not a new governance policy.

| Question ID | First answer/prediction and timestamp | Actual command, result, source revision | Explanation / correction | Status / retest evidence |
|---|---|---|---|---|
| PQ-__ | Not attempted | Not observed | — | Pending |

For foundational and reasoning questions, check terminology, correct mechanism, contract and example. For traces, verify every output/error and describe why each branch occurs; GC observations require interpreter qualification. For coding, debug and design tasks, test the specified normal, boundary, invalid, failure and ownership cases; show a justified abstraction, a failing test and a restored passing run. A successful script alone is not evidence of correct behavior. Mark pass only with actual evidence; mark fail for a violated contract, pending for unattempted work, blocked/unverified when a tool or requirement cannot be verified. Record justified not-applicable status only for genuinely conditional items.

### 17.2 Gate mapping

| Practice group | Relevant competency gate(s) | Evidence to carry forward |
|---|---|---|
| Topic F/T/R questions, all 14 lessons | M13-L, M13-K | Independent predictions, actual traces, correct explanations, owning lesson-local evidence. |
| Topic D/C/E questions and mixed engineering problems | M13-I, M13-R, M13-D | Fresh code, independent tests, defect detection, design defense. |
| Callable/ABC/descriptor typing and prerequisite-transfer drills | M13-T | Positive and separately executed negative checker evidence, runtime tests. |
| Copy/serialization, GC, slots and resource problems | M13-S, M13-E | Trust boundaries, bounded workload, cleanup tests, required measured evidence. |
| Project contract defense PQ-X-06 | M13-P, M13-R, M13-D | Specific COL mappings; project acceptance requires all 22 IDs and original rubric, not just the selected cases. |
| Admission and governance | M13-A, M13-G | Separate prerequisite and approved-policy evidence from the owning documents. |

This bank supplements the [completion gate](completion-gate.md). It does not replace the 101 local mastery criteria, seven independent programming tasks (I-01–07), seven defense requirements (D-01–07), all 22 COL requirements or the project rubric. No new numerical module pass threshold is introduced. A missing required tool, critical failure, unsafe code path, unresolved misconception or missing governance evidence remains a blocker under the gate. Practice answers are not a certification.

### 17.3 Remediation map

| Symptom | Return to | Fresh retest |
|---|---|---|
| Construction skips validation or publishes invalid state | 13.01 | Change input type and trace hook order; inspect publication. |
| Equal key fails lookup or repr leaks data | 13.02–03 | New equal pair, unequal collision and unsupported comparison; safe dummy-data representation. |
| Incorrect indexing, slice or repeated traversal | 13.04, 13.08 | Two cursors and independent tuple oracle on new input. |
| Unit mismatch, invalid mutation or callable leakage | 13.05, 13.07 | Both operand orders, aliases and rejected-call state. |
| Stale computed value or descriptor collision | 13.06, 13.11 | New host and field, invalid update/deletion and lookup trace. |
| Duplicate initializer or incompatible mixin order | 13.09–10 | Fresh C3 calculation, count actual invocations, compare composition. |
| Invalid layout conclusion or measurement | 13.12 | Equivalent-feature samples with recorded environment. |
| Broken graph aliases or unsafe restoration | 13.13 | New cyclic graph and invalid schema without partial update. |
| Unexpected retention or resource leak | 13.14 | Explicit owner graph and exceptional-close test; bounded observation. |

Revisit the smallest failed lesson; do not skip ahead because other answers were correct. Save the failed check, repair the understanding or implementation, add a new independent case, and run the full affected suite. Then repeat the relevant completion-gate requirement. Missing approval or unavailable tools must remain explicit rather than being replaced by self-reported scores.

### 17.4 Handoff

Return to the [module README](README.md) for navigation, complete the [project](Projects/README.md), and use the [completion gate](completion-gate.md) for the actual final decision. Keep the stage tracker and shared standards when available. The practice bank contains no complete solutions to the independent tasks; obtain feedback only after attempting them. Do not treat an author's verification report as your own execution evidence.
