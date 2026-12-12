# Project 01 — Custom Collection and Equality Contract

**Project:** M13.P01 · Category position 64/69 · Module position 15/20  
**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**Directory:** `Projects/`  
**File:** `01-custom-collection-and-equality-contract.md`  
**Baseline:** Python 3.13, standard library, synchronous local execution  
**Estimated workload:** 10–16 hours including tests, documentation and independent defense; remediation may take longer. This is a planning estimate, not measured learner time.

## 1. Project charter

### 1.1 Problem statement

An offline evaluation pipeline receives identifiers for synthetic records in a particular order. For example, a small run might select `A`, `B`, and `A` again. The repeated `A` is intentional: it represents another occurrence, not another unique identifier. The order matters because it describes a run's selection. Two batches with the same identifiers in the same order should describe the same selection, even if they were created from different source lists.

A plain list is easy to create but can be modified after it has been passed to another component. A set loses duplicate occurrences and does not provide positional access. A tuple preserves order and duplicates, is immutable as a container, and can be hashable when its contents are hashable. But a plain tuple cannot by itself enforce this application's input contract or distinguish an identifier batch from an unrelated tuple of strings.

Build a small read-only collection named `IdentifierBatch` that combines the useful sequence behavior of a tuple with explicit domain validation, meaningful representation, consistent equality and a stable hashing policy. It must be usable by ordinary Python code that consumes sequences, without exposing mutable equality-relevant state.

The engineering challenge is not to make a replacement for every built-in sequence. It is to design a narrow interface with semantics that callers can reason about, verify its behavior under normal and exceptional conditions, and explain why the extra class is justified.

### 1.2 Example of the intended use

The following is a **target transcript**, not an implementation or a record of execution by you. Your project must make these interactions work:

```text
>>> batch = IdentifierBatch(['A', 'B', 'A'])
>>> repr(batch)
"IdentifierBatch(('A', 'B', 'A'))"
>>> str(batch)
'IdentifierBatch[3]'
>>> len(batch)
3
>>> list(batch)
['A', 'B', 'A']
>>> batch[-1]
'A'
>>> batch[1:]
IdentifierBatch(('B', 'A'))
>>> batch.count('A')
2
>>> batch.index('B')
1
>>> batch == IdentifierBatch(('A', 'B', 'A'))
True
>>> batch == ('A', 'B', 'A')
False
>>> cache = {batch: 'synthetic-result'}
>>> cache[IdentifierBatch(['A', 'B', 'A'])]
'synthetic-result'
```

The cache is an in-memory demonstration, not a real model-result cache. The batch alone would not be a complete inference cache key: model version, preprocessing, parameters and other dependencies would need to be represented separately in a real system.

### 1.3 Learning objectives

By completing the project independently, you will demonstrate that you can:

- Translate domain requirements into an explicit object and container contract before coding.
- Design construction, state ownership, validation and error behavior with a small immutable-by-interface object.
- Implement a `Sequence[str]`, including length, index access, slicing, repeated iteration, membership and appropriate inherited operations.
- Explain representation, identity, equality, `NotImplemented`, hashing and ordering as separate design decisions.
- Prove that ordinary caller mutations cannot invalidate a collection used as a dictionary key.
- Test value and identity behavior, exception paths, copying, and compatibility with sequence consumers.
- Evaluate complexity and memory trade-offs against built-in collections instead of making unsupported performance claims.
- Independently review, debug, refactor and defend an implementation and produce reproducible evidence.

### 1.4 Scope and non-goals

The core project is a bounded in-memory sequence of exact `str` identifiers. No actual ML model, GPU, web service, database, serialization format, external storage, network connection, custom allocator, metaclass, numeric overloading, multiple inheritance, custom descriptor, custom finalizer or background task is needed. Do not add these mechanisms solely to demonstrate that you know them.

A small frozen dataclass backed by a tuple and inheriting from `collections.abc.Sequence` is the recommended design. The project selects the hashable route allowed by the roadmap. An unhashable variant is an independent design discussion only; do not silently change the required hashable public contract. Use plain built-in tuples in other applications where the extra domain interface adds no value.

## 2. Admission and curriculum connections

Completing the lesson files is not proof that you can implement the project. First perform the following diagnostics without AI-generated solutions. If a diagnostic fails, revisit its owning lesson, implement a small variation, and repeat the diagnostic.

| Prerequisite | Admission evidence | Remediation |
|---|---|---|
| Computer Fundamentals; M02 core language | Draw a name referring to a list, a second alias and a separate tuple snapshot. Explain references versus persistent identifiers. | Review memory, interpreter, identity and mutability basics. |
| M04 functions; M05 collections | Write a pure function that counts an identifier in a list while preserving duplicates. Derive its cost. | Review arguments, collection semantics and Big O. |
| M06 exceptions and validation | Reject a non-string and empty string with explicit exceptions, not assertions. | Review TypeError, ValueError and boundary checks. |
| M08 environment; M09 testing | Create a local venv and run one positive and one negative unit test. | Review command line, imports and test discovery. |
| M10 class design and dataclasses | Explain why a frozen dataclass containing a list does not guarantee stable value hashing. | Revisit 10.05, 10.08–10.10 and 10.12. |
| M11 type contracts | Annotate a function consuming `Sequence[str]`; explain the difference between static acceptance and runtime validity. | Revisit 11.01, 11.06–09 and overloads in 11.03. |
| M12 iteration and resource scopes | Demonstrate two independent iterators and explain who closes a generator that you did not create. | Revisit 12.01–03, 12.06–08. |
| M13 core object design | Explain exact-type equality, stable hash values, slice semantics and Sequence requirements. | Revisit 13.01–04 and 13.08. |
| M13 lifecycle and representation | Explain tuple sharing, copy identity versus value, property limitations and why GC cannot replace explicit cleanup. | Revisit 13.06, 13.11–14. |

### 2.1 Module 13 lesson-to-project map

| Lesson | What is reused | Depth in the project |
|---|---|---|
| 13.01 | Validate before publishing state; construction contract | Required |
| 13.02 | Representation, exact-type equality, hash invariants | Required |
| 13.03 | Key-based sorting instead of global ordering | Required decision and test |
| 13.04 | Indexing, slicing, length, iteration, membership | Required |
| 13.05 | Avoid meaningless arithmetic and in-place operators | Scope decision |
| 13.07 | Optional callable sorting key | Ordinary function/key only |
| 13.08 | Sequence ABC, inherited mixins, contract tests | Required |
| 13.06 | Read-only `ids` property | Required |
| 13.11 | Understand managed attributes and ordinary lookup | Explain, do not build custom descriptors |
| 13.09–10 | Explain why simple inheritance suffices | No cooperative diamond or custom mixin |
| 13.12 | Layout and measurement trade-offs | Optional measured slots experiment |
| 13.13 | Shallow/deep copy contracts | Required verification; custom hooks not necessary |
| 13.14 | Ownership, reachability and resource lifetime | Required explanation; no finalizer |

The project also prepares for stage projects `06-reusable-python-validation-library/` and `09-plugin-based-task-execution-engine/`, and DSA sequence, heap and tree interfaces. Those projects have their own acceptance rules; this exercise does not complete them. Use built-in collections for DSA tasks unless a custom abstraction solves a real requirement.

## 3. Requirements and domain decisions

The following limits are local instructional project decisions, not general limits of Python or stage-wide standards. Keep them fixed throughout your implementation and tests; a changed requirement requires a separate documented variant, not a weaker test.

### 3.1 Functional requirements

| ID | Requirement |
|---|---|
| FR-01 | Accept one iterable of identifier strings; construct a tuple snapshot in encounter order. Accept an empty iterable. |
| FR-02 | Accept exact `str` elements of 1–64 characters, preserving their contents without coercion, trimming, case folding or Unicode normalization. Reject other types (including `str` subclasses) and empty or oversized strings. |
| FR-03 | Accept at most 1,024 items. Do not materialize an unbounded iterable before enforcing the limit. Reject bare `str`, `bytes` and `bytearray` as the outer source. |
| FR-04 | Provide `len`, integer-like index and slice access, repeated iteration, membership, `count`, `index`, `reversed` and truth-value behavior. |
| FR-05 | A slice returns a newly constructed `IdentifierBatch`, even for an empty or full slice; preserve the corresponding tuple slice order and duplicates. |
| FR-06 | Expose a read-only `ids` property returning the tuple of strings. Do not expose a mutable backing collection or provide mutators. |
| FR-07 | Equality means equal ordered contents and the same concrete collection type. Unsupported equality operands return `NotImplemented` from the special method. |
| FR-08 | Hash based on the backing tuple. Equal instances must have equal hashes and support dictionary and set use. Reject ordinary field writes, deletion and repeated explicit initialization. |
| FR-09 | Provide developer-facing `repr` and count-only `str` as specified. No global ordering or arithmetic operations. |
| FR-10 | Shallow and deep copies preserve the value contract; ordinary source-list mutation cannot change either the original batch or its copies. No requirement for distinct copy identities. |
| FR-11 | Use the collection as a key in a tiny local dictionary and as input to a generic sequence consumer; sort batches explicitly by a chosen key when necessary. |

### 3.2 Non-functional requirements

| ID | Requirement | Evidence |
|---|---|---|
| NF-01 Correctness | Every core acceptance case passes; no hidden mutability, coercion or order changes. | Independent tests tied to COL IDs. |
| NF-02 Maintainability | One domain class; a small validation helper is permissible. No duplicate length, cached hash or secondary mutable representation. | Code review and ADR. |
| NF-03 Typing | Annotated public methods, integer-like versus slice overloads, `Sequence[str]` conformance, no broad checker suppression. | Positive and separate negative typing fixtures. |
| NF-04 Resource bounds | At most 1,024 validated elements retained; no eager list of arbitrary size; no resource acquisition by the class. | Bounded generator and ownership tests; complexity discussion. |
| NF-05 Compatibility | Python 3.13 standard library; ordinary local CPython run; no platform-specific dependency. | Recorded interpreter and commands. |
| NF-06 Safety | Synthetic inputs only; no raw secrets, untrusted pickle, `eval`, or network calls. | Review of source, fixtures and evidence. |
| NF-07 Reproducibility | A peer can run the tests from documented commands and a clean working directory. | Versioned source, test results and run notes. |
| NF-08 Performance | Explain costs under explicit assumptions; no required speedup or byte threshold. | Cost table and optional measured comparison. |

### 3.3 Input policy and exception contract

`IdentifierBatch(ids: Iterable[str])` is the intended signature. Type hints describe the expected client interface, not all possible runtime inputs. At runtime, handle incorrectly typed arguments intentionally. Iteration order is whatever the supplied iterable produces. For reproducible selection, callers should provide lists, tuples, or deterministic generators. Iterating a mapping supplies its keys; an unordered source does not promise a reproducible order across processes. Do not sort or deduplicate such inputs to disguise this fact.

| Input or operation | Required behavior |
|---|---|
| `[]`, `()`, empty generator | Valid empty batch. |
| `['A', 'B', 'A']` | Valid, exactly three items. |
| `[' a ', 'A', 'é', 'e\u0301']` | Valid; preserve exact strings, including whitespace and differing Unicode code point sequences. No normalization. |
| Bare `'AB'`, `b'AB'`, `bytearray(b'AB')` | `TypeError`; callers must explicitly provide an iterable of IDs. |
| Noniterable such as `None` or `7` | `TypeError` from the boundary or iteration protocol. |
| An element `1`, `True`, `None`, `b'A'` or a `str` subclass | `TypeError` even if coercion would produce text. |
| `''` or string length 65 | `ValueError`. Length is Python string length (code points), not bytes or grapheme clusters. |
| 1,025th item | `ValueError` for capacity overflow before validating that extra item; do not consume the 1,026th. |
| Iterator raises another exception during consumption | Propagate it unchanged; no usable batch is returned. Do not catch and silently truncate. |
| Direct repeated call to `batch.__init__(...)` | `RuntimeError` before changing any initialized state or consuming new input. |
| `batch[3]` for length 3; `batch[-4]` | `IndexError`. |
| `batch['A']`, `batch[1.0]` | `TypeError`; no implicit conversion. |
| `batch[::0]` | `ValueError`. |
| Assignment/deletion of `batch.ids`, backing field or new attribute | `AttributeError` or its subclass `FrozenInstanceError` for attribute operations. |
| Item assignment/deletion | `TypeError`. |
| `batch.index('missing')` | `ValueError`. |

Use useful fixed error messages that mention the invalid rule or item position without copying raw input into an error log. Exact text is not part of the grading contract. Do not use assertions to validate caller input. A generator may already have side effects when validation fails; construction failure is not a rollback of the caller's iterator. The class does not close caller-owned iterators. The caller must manage any resources used by its generator. Arbitrary user-provided Python iterables can execute code or block: this exercise accepts trusted local objects, not adversarial plugin code or arbitrary remote data.

## 4. Architecture and object model

### 4.1 Component design

```text
                    trusted caller
                          |
                 iterable[str] input
                          v
        construction boundary / bounded validation
                          |
                    private tuple[str, ...]
                          |
                 IdentifierBatch value
                 /          |          \
           Sequence API   value API    read-only ids
           len/getitem    eq/hash      tuple snapshot
           iter/contains  repr/str
           count/index
                 \          |          /
                  generic consumers / local dict
                          |
                 independent contract tests
```

The private tuple is the single source of truth. The object does not store a second length or maintain a dictionary of item positions. It does not allocate a set for membership, because duplicates and sequence order must remain meaningful. Such optimizations need separate workload evidence.

| Component | Responsibility | Must not do |
|---|---|---|
| `IdentifierBatch` | Own validated state, expose sequence operations, value and representation contract. | Manage files, log records, execute models, or mutate after construction. |
| Validation logic | Enforce exact element type, length and maximum count while building local state. | Coerce inputs or publish partially validated state. |
| Demonstration consumer | Show that callers can use a `Sequence[str]` and a batch key. | Read production data or depend on private attributes. |
| Unit tests | Independently check observable behavior and relevant special-method sentinel results. | Build expected outputs by calling the method being tested. |
| Evidence and ADR | Explain decisions, observed results, limitations and changes. | Claim that unexecuted tests passed. |

### 4.2 State and invariants

For a successfully constructed object `b`, let `T = b.ids`.

1. `type(T) is tuple`, and `0 <= len(T) <= 1024`.
2. For every `x` in `T`, `type(x) is str` and `1 <= len(x) <= 64`.
3. `T` is the ordered snapshot of the accepted source elements; repeated values are retained.
4. During ordinary supported use, `T` never changes for the lifetime of `b`.
5. `len(b) == len(T)`; iteration yields the same sequence each time; positional and slice access obey tuple semantics, with slices wrapped in new collection objects.
6. For supported instances, equality depends exclusively on their ordered tuples and concrete type. For equal instances, hash values are equal within the same process.

A tuple does not freeze arbitrary nested values. Here, exact immutable strings and the absence of mutable equality fields make tuple backing appropriate. A read-only property alone would not prevent replacement of the underlying field; use a frozen class design. Freezing is a supported-interface guarantee, not a security barrier against code using `object.__setattr__`, editing private internals, patching classes or constructing invalid objects through low-level means. Subclassing is not a supported extension point; use `typing.final` to communicate this statically if desired, and do not claim that it enforces runtime prohibition.

```text
Before source mutation:
    source list -> ['A', 'B', 'A']
    batch       -> ('A', 'B', 'A')
After source.append('C'):
    source list -> ['A', 'B', 'A', 'C']
    batch       -> ('A', 'B', 'A')
```

Strings may be shared by reference safely because they are immutable. Snapshotting the container does not require copying the bytes of every string.

### 4.3 Construction lifecycle and publication

Allocate a normal object using Python's ordinary class-call behavior; no custom `__new__` is needed. Initialize once. Validate the source and build a temporary local list one element at a time. Check capacity as you consume, then publish the final tuple only after all checks succeed. A frozen dataclass with `init=False` lets you write a deliberate initializer; use the narrowly scoped `object.__setattr__` only to establish the field during valid construction, after checking that it has not already been initialized. A reinitialization guard matters because calling a custom `__init__` explicitly is possible even on a frozen instance. Never use that escape hatch for ordinary updates.

If validation raises an exception, release temporary references by normal scope exit; no valid batch should be returned. No rollback of externally observable iterator effects is promised. No `__del__`, explicit GC tuning, copying of resources or hidden I/O is appropriate.

## 5. Interface specification

The implementation may use generated dataclass equality, but the semantics below are the authority. Do not depend on implementation-specific memory addresses or a particular integer hash output.

| Public operation | Input | Output or contract |
|---|---|---|
| Constructor | `Iterable[str]` | Valid `IdentifierBatch` or exception; snapshot, not a view. |
| `ids` | None | `tuple[str, ...]`, read-only; immutable payload may be shared. |
| `__len__` | None | Nonnegative `int`. |
| `__getitem__` | `SupportsIndex` | `str`, including negative indexes as accepted by tuple. |
| `__getitem__` | `slice` | New `IdentifierBatch` containing selected IDs. |
| `__iter__` | None | `Iterator[str]`; independent traversal. |
| `__contains__` | `object` | Membership as for the backing tuple; no construction-time validation of queries. |
| `count`, `index`, `reversed` | Sequence-compatible arguments | Standard Sequence behavior; inherit the mixins. |
| `__eq__` | `object` | Same exact concrete type and tuple equality; otherwise `NotImplemented`. |
| `__hash__` | None | `hash(ids)`; not persisted or used as a unique identifier. |
| `__repr__` | None | `IdentifierBatch(<tuple repr>)`, for synthetic data. |
| `__str__` | None | `IdentifierBatch[<length>]`, count only. |
| `copy.copy`, `copy.deepcopy` | Batch | Equal valid value, same concrete type, stable hash; identity unspecified. |

### 5.1 Container behavior

Delegate integer-like indexing and slicing to tuple semantics rather than reimplementing negative-index arithmetic. `SupportsIndex` denotes the `__index__` mechanism, not general conversion through `int()`. Boolean indexes are accepted here because Python's tuple accepts them; the rule rejecting Boolean *elements* is a different contract. Do not override length to make an empty batch truthy. Return a fresh iterator for each `iter(batch)` call; the batch is not its own iterator. `Sequence` supplies useful mixin operations based on indexing and length, but membership in that ABC does not prove your implementation satisfies its semantic contract.

For arbitrary membership queries, tuple comparison can call a query object's equality method and propagate its exception. The domain's identifiers are exact strings, but a membership query is not a new stored identifier. Do not claim the class is a sandbox for hostile Python objects.

### 5.2 Equality, hashing and comparison

For all valid `IdentifierBatch` values `a`, `b`, and `c`, verify reflexivity (`a == a`), symmetry (`a == b` iff `b == a`) and transitivity (if `a == b` and `b == c`, then `a == c`). The equivalence relation partitions instances by the ordered tuple of identifiers. It does not ignore repeated items or compare their order-independent sets.

If `a == b`, then `hash(a) == hash(b)`. The converse is not required: collisions are valid. Hashing must remain stable while the object is used in a hash-based container. The project chooses `hash(self.ids)` as the public hash rule, so explicitly implement that rule instead of depending on the dataclass-generated hash of the tuple of fields. A frozen dataclass with equality enabled and a single backing field can generate the exact-type equality method; explicit `__eq__` is also acceptable if you preserve its sentinel behavior and handle the hash policy deliberately. Do not enable `unsafe_hash=True` merely to make tests pass.

`batch.__eq__(('A',)) is NotImplemented` is a test of a special-method result. `batch == ('A',)` ordinarily evaluates to `False` for the unrelated built-in types tested here because the comparison mechanism can consult the other operand. Do not promise that every unrelated object compares false: its own equality implementation may accept the batch. `NotImplemented` is a protocol sentinel, not an exception and not `NotImplementedError`.

There is no domain-wide priority relation between batches. The ordering operations `<`, `<=`, `>`, `>=` with another batch should fail with `TypeError`. Sorting a list of batches by `key=len` or `key=lambda batch: batch.ids` supplies an explicit policy instead of an arbitrary object-wide order. The tuple within the object is ordered; that does not make the object itself orderable.

### 5.3 Copy policy and representation safety

The project requires value-preserving copying, not a particular allocation pattern. Try the standard `copy.copy` and `copy.deepcopy` mechanisms first; do not write hooks unless you can demonstrate a genuine contract failure. Deep copying immutable strings is unnecessary for isolation. A fresh slice is deliberately stronger than the copy identity contract: it must be a distinct wrapper even if the tuple is reused. `copy.replace`, pickling, persistence and cross-version schema migration are not part of the public contract. Do not unpickle untrusted data. If a future external interchange is required, design a separate bounded schema and explicit validation path.

`repr` uses the tuple's representation so characters such as quotes and newlines are represented appropriately. It is not a promise that `eval(repr(batch))` is safe or supported. `str` exposes only the count, but the tuple, iteration and `repr` still disclose the stored identifiers. Only use synthetic IDs in this project. A production design with sensitive IDs would need a separate redaction and logging policy; do not mistake count-only `str` for access control.

## 6. Local implementation environment

Use a supported patch release of Python 3.13 and an ordinary user-owned directory. No GPU, API key, account, internet access for running the project, database, service or paid dependency is needed. `dataclasses`, `collections.abc`, `typing`, `copy`, `unittest` and optional `tracemalloc` are in the standard library. A compatible `mypy` or Pyright installation is a separate development dependency for the static checks. Record its exact version; if unavailable, record the blocker and do not mark typing verification complete. Do not install an unreviewed dependency suggested by arbitrary code or data.

The source files below are **learner workspace deliverables**, not additions to the official curriculum tree. The curriculum `Projects/README.md` is a different document and is not the project's implementation README.

```text
custom-collection-workspace/
├── identifier_batch.py
├── demo.py
├── tests/
│   ├── test_contract.py
│   └── test_independent.py
├── typing_checks/
│   ├── positive.py
│   └── negative.py
├── pyproject.toml
├── README.md
├── architecture-and-decisions.md
├── learning-notes.md
└── evidence/
    ├── environment.txt
    ├── test-results.txt
    ├── typing-results.txt
    ├── defect-verification.md
    └── completion-evidence.md
```

Create the workspace yourself. Use your terminal to enter that directory and verify that your prompt is there. Example setup commands (choose the activation command for your shell, not both):

```bash
python --version
python -m venv .venv
# Linux/macOS shell:
source .venv/bin/activate
```

```powershell
# Windows PowerShell, if local execution policy permits activation:
.\.venv\Scripts\Activate.ps1
```

If activation is unavailable, invoke the venv's interpreter explicitly (`.venv/bin/python` or `.venv\Scripts\python.exe`). Do not change machine-wide policy or request elevated privileges. Use `python` consistently below for the chosen interpreter. Run from the workspace root; no packaging/install step is needed. Add a local `.gitignore` for `.venv/`, `__pycache__/`, `.mypy_cache/`, and any generated local files. Evidence should exclude secrets, machine-specific sensitive paths and real data. Keep generated artifacts separate from curriculum source files.

## 7. Implementation sequence — guided to independent

### Milestone 0: Specify before writing code

Make a one-page design note with the domain vocabulary, acceptance IDs, class invariants and the architecture diagram from §4 redrawn in your own words. Predict the result or exception for the examples in §3.3. Explicitly choose tuple rather than list, dictionary or set and describe when a plain tuple would be sufficient. Record the exact equality fields and explain why their contents are immutable. Do not begin by generating a large class with every method.

### Milestone 1: Validate construction

Write the constructor and the `ids` property yourself. Use the following design sequence, not a completed implementation:

1. Reject repeated initialization of an already initialized instance.
2. Reject disallowed outer sources; acquire one iterator through normal iteration.
3. For each element, check capacity before validating the element, then check exact type and permitted length. Keep accepted elements in a local temporary list.
4. Only once iteration completes successfully, convert the list to a tuple and establish the frozen field.
5. Test empty, valid repeated values, caller mutation, invalid input and overflow before implementing any other methods.

Do not rely on `tuple(ids)` followed by a length check for arbitrary sources: the conversion could consume an infinite generator before the check. Do not apply `str(value)` or `strip()` silently. Use a `for` loop over the source or over the obtained iterator; ensure the source is traversed only once. Use `len` on the accumulated list to check the capacity, rather than repeatedly calculating a count from scratch.

### Milestone 2: Work through a smaller Sequence demonstration

This is an independent, runnable teaching example. It is **not** the project implementation: it has a fixed two-position shape, no custom equality, no domain validation and no wrapped slices. Save it as a disposable script outside the submission source.

```python
from collections.abc import Sequence
from typing import SupportsIndex, overload


class TwoLabels(Sequence[str]):
    def __init__(self, left: str, right: str) -> None:
        self._values = (left, right)

    def __len__(self) -> int:
        return 2

    @overload
    def __getitem__(self, index: SupportsIndex) -> str: ...

    @overload
    def __getitem__(self, index: slice) -> tuple[str, ...]: ...

    def __getitem__(self, index: SupportsIndex | slice) -> str | tuple[str, ...]:
        return self._values[index]


labels = TwoLabels('left', 'right')
print(list(labels))
print(labels[-1])
print(labels[:1])
print(labels.count('left'), labels.index('right'))
print(list(reversed(labels)))
```

Expected output:

```text
['left', 'right']
right
('left',)
1 1
['right', 'left']
```

Before running, trace how an inherited `Sequence` operation uses indexing. Remove `__len__` or `__getitem__` from a temporary copy, predict what happens when instantiating the class, and inspect the error. Restore the original before proceeding. This experiment shows why ABC method presence is only the starting point: the class could return an incorrect length and still be concrete.

Now implement `IdentifierBatch`'s sequence methods. The overload structure should distinguish `SupportsIndex -> str` from `slice -> IdentifierBatch`. The implementation must accept their union, branch on `isinstance(index, slice)` and preserve the required return types. In the class body, use `from __future__ import annotations` at the top of the module (or quote the entire forward-referencing annotation) so the return annotation can refer to `IdentifierBatch` before the class is bound. Do not simply return the tuple for a slice. Make `__iter__` return a tuple iterator and `__contains__` delegate to tuple membership. Leave `count`, `index` and `reversed` inherited. Verify `Sequence` membership, negative indexing, both slice directions and interleaved iteration.

### Milestone 3: Complete the value contract

Use your earlier immutable value-object work (13.02) as a reference, not as a copied solution. Decide whether to rely on generated dataclass equality or explicitly implement it. Implement the specified tuple hash and representations. Ensure reinitialization is prevented even after inserting the object into a dictionary. Run tests for:

- A different object with equal ordered contents.
- The same identifiers in a different order and a batch with one fewer duplicate.
- A tuple and a list with the same elements, with direct sentinel tests.
- Dictionary lookup by an equal instance, set deduplication and hash stability after rejected mutations.

A frozen dataclass may generate equality and hashing depending on configuration. If implementing your own hash, do not also request `unsafe_hash=True`. If adding a convenience field later, reconsider its role in equality and hashing explicitly; do not accidentally change the equivalence relation.

### Milestone 4: Copy and presentation

Use `copy.copy` and `copy.deepcopy` on valid batches. Verify equality, type, hash and unaffected source-list mutations. Compare identity only to learn how the current implementation behaves; do not make a passing test depend on identity. For slices, test that the wrapper is new. Add the required count-only `str` and tuple-based `repr`, including quotes and newline-containing synthetic identifiers. Never evaluate the representation.

### Milestone 5: Demonstration consumer

Write `demo.py` yourself. Provide a typed function consuming `Sequence[str]` that returns the first identifier or `None` when empty, without inspecting private fields. Run it against a list, tuple and `IdentifierBatch`. Use a tiny synthetic dictionary mapping two distinct batches to different result labels. Retrieve one result with an equal but independently constructed key. Sort batches by `key=len` and print only their lengths. Show that automatic comparison of two batch objects raises `TypeError`, without treating that error as an application crash. Keep all examples in memory; use a main guard so importing the module does not execute the demonstration.

### Milestone 6: Independent verification and refactor

Write the independent tests described in §8, run the positive and negative checker fixtures separately, and capture evidence. Choose one small improvement (e.g., extracting boundary validation into a helper, or making a complicated index branch easier to read). First capture a behavioral baseline. Apply the change, rerun the unchanged tests, and record the difference in the ADR. Do not introduce a second class hierarchy merely for a reusable helper. If the original is already clear, document a rejected refactor and perform the independent defect exercise instead.

## 8. Test plan and measurable acceptance criteria

### 8.1 Core acceptance matrix (roadmap IDs preserved)

These are the mandatory minimum behaviors. Tests must be independent of the production implementation and use fixed expected values or a known built-in reference. A check marked failed or missing is blocking; the number of passing tests cannot compensate for a hash or mutation contract defect.

| ID | Inputs or condition | Required observable result |
|---|---|---|
| COL-01 | `['A', 'B', 'A']` | length 3, list representation matches exactly, count of A = 2. |
| COL-02 | index -1 / index 3 | `'A'` / `IndexError`; also reject -4. |
| COL-03 | slice `[1:]` | new batch with `('B', 'A')`; full/empty/stepped slices and reversed slice obey tuple semantics. |
| COL-04 | mutate original list after construction | unchanged tuple, length, equality and hash. |
| COL-05 | separate batches with equal contents | reflexive, symmetric, transitive equality, equal hashes, stable hash. |
| COL-06 | different order / unrelated built-in / missing duplicate | unequal; direct unsupported `__eq__` yields `NotImplemented`. |
| COL-07 | repeat iteration, empty batch | fresh full traversal; empty false; nonempty true. |
| COL-08 | mutation attempt or invalid identifier | rejected with documented exception; initialized state and key lookup unchanged. |
| COL-09 | dictionary lookup by equal collection | succeeds; set deduplicates equivalent batches. |

### 8.2 Additional project acceptance cases

| ID | Verification | Expected result |
|---|---|---|
| COL-10 | `isinstance(batch, Sequence)`, count/index including start/stop, reversed | standard Sequence interface and expected values; missing index raises `ValueError`. |
| COL-11 | invalid outer source, element types including subclass, empty, oversized, Boolean | exact exception categories in §3.3. |
| COL-12 | empty iterator, exactly 1024 items, counting would-be-infinite iterator with a fail-safe | valid limits; overflow at the 1025th yield, no further consumption. |
| COL-13 | iterator raises custom error after first valid item | same exception propagates, no new batch returned; caller manages cleanup. |
| COL-14 | `repr`/`str` for empty, normal and escaped strings | exact expected representation and count-only text; no unsafe eval. |
| COL-15 | shallow and deep copy | same concrete type, equal tuple and hash; no imposed copy identity. |
| COL-16 | `SupportsIndex` fixture; float and string indexes; slice step 0 | integer-like access succeeds, invalid index types raise `TypeError`, zero step raises `ValueError`. |
| COL-17 | property/backing/new field write and deletion; explicit repeated init | rejection, unchanged hash, no new iterator consumed on reinit. |
| COL-18 | all four ordering operators; explicit sort by len | no global ordering (`TypeError`), key-based sorting succeeds. |
| COL-19 | independent generated small-domain oracle | all pairwise equality/hash implications and tuple-slice results match; record case counts. |
| COL-20 | generic consumer and typed API | runtime output for list, tuple and batch; positive checker passes and negative diagnostics match §9. |
| COL-21 | one intentional code defect and restoration | unchanged test detects the defect; restored suite passes. |
| COL-22 | evidence, review and independent defense | reproducible submission with independent explanation of invariants, complexity and safety. |

### 8.3 Starter tests — save as `tests/test_contract.py`

These are guided contract tests to help you start, not a full solution or the full acceptance suite. They depend on your own `identifier_batch.py`. Before the implementation exists, they are expected to fail to import; after it exists, fix the production code, not the expectations. The tests use `unittest` methods so they produce meaningful diagnostics. They have no third-party dependencies.

```python
import copy
import unittest
from collections.abc import Sequence

from identifier_batch import IdentifierBatch


class GuidedContractTests(unittest.TestCase):
    def test_order_and_duplicates(self):
        batch = IdentifierBatch(['A', 'B', 'A'])
        self.assertIsInstance(batch, Sequence)
        self.assertEqual(len(batch), 3)
        self.assertEqual(list(batch), ['A', 'B', 'A'])
        self.assertEqual(batch.count('A'), 2)
        self.assertEqual(batch.index('B'), 1)

    def test_index_errors(self):
        batch = IdentifierBatch(['A', 'B', 'A'])
        self.assertEqual(batch[-1], 'A')
        for index in (3, -4):
            with self.subTest(index=index), self.assertRaises(IndexError):
                _ = batch[index]

    def test_slice_contract(self):
        batch = IdentifierBatch(['A', 'B', 'A'])
        sub = batch[1:]
        self.assertIs(type(sub), IdentifierBatch)
        self.assertEqual(sub.ids, ('B', 'A'))
        self.assertIsNot(batch[:], batch)
        self.assertEqual(batch[::-1].ids, ('A', 'B', 'A'))
        self.assertEqual(IdentifierBatch(['A', 'B', 'C'])[::-1].ids, ('C', 'B', 'A'))
        self.assertEqual(batch[:0].ids, ())

    def test_snapshot_and_hash(self):
        source = ['A', 'B', 'A']
        batch = IdentifierBatch(source)
        original_hash = hash(batch)
        cache = {batch: 'result'}
        source.clear()
        self.assertEqual(batch.ids, ('A', 'B', 'A'))
        self.assertEqual(hash(batch), original_hash)
        self.assertEqual(cache[IdentifierBatch(['A', 'B', 'A'])], 'result')

    def test_equivalence_and_hash(self):
        a = IdentifierBatch(['A', 'B'])
        b = IdentifierBatch(('A', 'B'))
        c = IdentifierBatch(x for x in ['A', 'B'])
        self.assertIsNot(a, b)
        self.assertEqual(a, a)
        self.assertEqual(a, b)
        self.assertEqual(b, a)
        self.assertEqual(b, c)
        self.assertEqual(a, c)
        self.assertEqual(hash(a), hash(b))
        self.assertEqual(hash(a), hash(('A', 'B')))
        self.assertEqual(len({a, b, c}), 1)

    def test_unequal_values_and_sentinel(self):
        a = IdentifierBatch(['A', 'B', 'A'])
        self.assertNotEqual(a, IdentifierBatch(['B', 'A', 'A']))
        self.assertNotEqual(a, IdentifierBatch(['A', 'B']))
        self.assertNotEqual(a, ('A', 'B', 'A'))
        self.assertNotEqual(('A', 'B', 'A'), a)
        self.assertIs(a.__eq__(('A', 'B', 'A')), NotImplemented)
        self.assertIs(a.__eq__(['A', 'B', 'A']), NotImplemented)

    def test_iteration_membership_and_empty(self):
        batch = IdentifierBatch(['A', 'B'])
        first, second = iter(batch), iter(batch)
        self.assertEqual(next(first), 'A')
        self.assertEqual(next(first), 'B')
        self.assertEqual(next(second), 'A')
        with self.assertRaises(StopIteration):
            next(first)
        self.assertEqual(list(batch), ['A', 'B'])
        self.assertIn('B', batch)
        self.assertNotIn('C', batch)
        self.assertFalse(IdentifierBatch([]))
        self.assertTrue(batch)

    def test_mutation_and_reinitialization(self):
        batch = IdentifierBatch(['A'])
        cache = {batch: 'result'}
        original_hash = hash(batch)
        with self.assertRaises(AttributeError):
            batch.ids = ('B',)
        with self.assertRaises(TypeError):
            batch[0] = 'B'
        with self.assertRaises(RuntimeError):
            batch.__init__(['B'])
        self.assertEqual(batch.ids, ('A',))
        self.assertEqual(hash(batch), original_hash)
        self.assertEqual(cache[batch], 'result')

    def test_invalid_inputs(self):
        class StringChild(str):
            pass

        for source in ('AB', b'AB', bytearray(b'AB'), None,
                       [1], [True], [StringChild('A')]):
            with self.subTest(source=source), self.assertRaises(TypeError):
                IdentifierBatch(source)
        for source in ([''], ['A' * 65]):
            with self.subTest(source=source), self.assertRaises(ValueError):
                IdentifierBatch(source)

    def test_copy_contract(self):
        original = IdentifierBatch(['A', 'A'])
        for copied in (copy.copy(original), copy.deepcopy(original)):
            self.assertIs(type(copied), IdentifierBatch)
            self.assertEqual(copied.ids, ('A', 'A'))
            self.assertEqual(copied, original)
            self.assertEqual(hash(copied), hash(original))


if __name__ == '__main__':
    unittest.main()
```

These runtime tests deliberately attempt invalid assignments and invalid arguments. They are not the positive static fixture; do not erase the invalid cases to appease a checker. Test source and implementation are different verification targets. Add explicit tests for the acceptance IDs not covered here.

### 8.4 Independent tests — do not request the solution before attempting

Create `tests/test_independent.py` and implement the following tests yourself. The case definitions are the specification, not hidden measurements.

1. **Bounded iteration and ownership.** A generator increments a counter before each attempted yield of `A`; put an independent fail-safe in the test that raises a distinct `AssertionError` if a 1026th item is requested. Use it to verify that overflow consumes exactly 1025 items and fails with the specified `ValueError` before the fail-safe is reached. A separate failure-producing generator raises a custom exception after yielding a valid item. Verify propagation. For reinitialization, use a generator that would increment a counter and demonstrate that it was not consumed. Explicitly close generators you own in the test's `finally` block.
2. **Independent slice oracle.** Enumerate all tuples over `('A', 'B')` of lengths 0 through 4 (31 tuples). For every tuple, compare batch slice output against that tuple using starts and stops drawn from `(None, -6, -1, 0, 1, 6)` and steps `(-2, -1, 1, 2, None)`. That gives 180 slices per tuple, 5,580 comparisons total. Check result type and distinct wrapper identity. Test the zero step separately.
3. **Equality laws and key use.** Construct two separate batches for each of the 31 tuples, including empty. Check the 31 × 31 = 961 pairwise equality cases against the original tuples, symmetry and equal-hash implication. Use a third equal batch for each equivalence class to check transitivity on those known equal triples, and test at least one unequal triple. Do not require distinct hashes for unequal values.
4. **Interface and input boundaries.** Cover exact 64-character and 1024-item limits, preserved whitespace and Unicode, negative indexing, a custom object defining `__index__`, unsupported indices, `count`/`index` with missing values and ranges, `reversed`, bare bytes/text, element subclass rejection, and invalid outer arguments.
5. **State and presentation.** Try ordinary deletion and reassignment of `ids` and the backing field, plus adding a new attribute; verify dictionary lookup still works. Exercise representation of strings with quotes and newlines. Verify the output exactly, not via `eval`. Add all four ordering failures and verify explicit sorting by key.

Derive case counts independently (write down how 31 and 180 arise). The small domain is exhaustive only for the selected finite inputs, not a proof of correctness for all Python objects. Use a bounded generator for the test harness itself; do not collect a huge Cartesian product into memory.

### 8.5 Testing procedure and debugging

Run from the workspace root:

```bash
python -m unittest discover -s tests -p 'test_*.py' -v
python demo.py
```

Record the test count, return code, actual output and any discrepancies. Use `python -m unittest discover -s tests -p 'test_contract.py' -v` to isolate the guided suite. A failed import or syntax error is not evidence that a behavioral defect was detected. Reproduce a failing case with the smallest valid or invalid input, read the traceback, distinguish the contract expectation from the current implementation, and change one cause at a time.

For mutation verification, copy the project to an isolated scratch directory or use a separate local Git branch. Choose at least one of these defects, introduce it without modifying tests, and demonstrate the expected behavioral failure: sort identifiers during construction; deduplicate with a set; hash by object identity; return a tuple from slicing; accept an empty identifier; remove the reinitialization guard. Restore the original code and rerun all tests. Record the changed line and failing test, not just a nonzero exit status. A mutant with incorrect identity hashing may happen to collide; use the deterministic tuple-hash contract and multiple independently created instances to detect it instead of assuming hashes can never collide.

## 9. Static typing and runtime validation

A type annotation cannot express every domain rule (e.g., the exact-string and capacity constraints). Ordinary Python does not enforce annotations automatically. The following static checks complement rather than replace runtime tests. Choose one installed compatible checker, document its version and settings, and avoid unsupported casts, broad ignores and `Any` to conceal real errors.

For mypy, the following minimal `pyproject.toml` configuration is suitable:

```toml
[tool.mypy]
python_version = "3.13"
strict = true
```

Save the next block as `typing_checks/positive.py` (complete fixture after your implementation exists):

```python
from collections.abc import Sequence
from typing import assert_type

from identifier_batch import IdentifierBatch


def first(values: Sequence[str]) -> str | None:
    return values[0] if values else None


batch = IdentifierBatch(['A', 'B'])
assert_type(batch[0], str)
assert_type(batch[:1], IdentifierBatch)
assert_type(batch.ids, tuple[str, ...])
assert_type(first(batch), str | None)
cache: dict[IdentifierBatch, str] = {batch: 'ok'}
assert_type(cache[batch], str)
```

Save the next block as `typing_checks/negative.py`. It is **intentionally rejected by a static checker** and must not be executed as a runtime demonstration or included in a passing checker command.

```python
from identifier_batch import IdentifierBatch

batch = IdentifierBatch([1, 2])  # expected incompatible element type(s)
valid = IdentifierBatch(['A'])
wrong: str = valid[:1]          # expected incompatible assignment
_ = valid[1.5]                   # expected invalid index overload
```

Run the positive and negative checks separately:

```bash
python -m mypy --version
python -m mypy identifier_batch.py demo.py typing_checks/positive.py
python -m mypy identifier_batch.py typing_checks/negative.py
```

The first analysis command should exit successfully; the second should fail with diagnostics at the three intentional misuse locations (a checker may produce multiple messages per location). Verify the reason and location, not exact checker-specific wording. No unrelated errors in the production module are allowed. For Pyright, configure strict checking and target Python 3.13; document your corresponding command and actual output. If a checker cannot be run, label COL-20 partially satisfied and stop acceptance until you have valid evidence. Record dependency versions; no package installation is required for the runtime suite. Do not claim that a static check rejects a bare string outer iterable or a `str` subclass: those are runtime domain constraints even when their types are compatible.

## 10. Complexity, memory and engineering trade-offs

Define `n` as the batch length, `k` as the number of selected slice items, `L` as the maximum identifier length and `S` as the total length of the identifiers examined by representation or hashing. The design caps n at 1024 and L at 64, but it is useful to discuss costs before applying those caps. Assume ordinary tuple access and trusted exact strings; callback costs for arbitrary iterators, index objects and equality operands are not bounded by n. CPython-specific operation costs are a practical model, not a normative Python complexity guarantee.

| Operation | Typical cost / bound under this model | Auxiliary storage |
|---|---|---|
| Construction | O(n) iteration, type/length checks, and tuple creation, plus source work | O(n) temporary references, O(n) retained references |
| `len`, `ids`, integer indexing | O(1) | O(1) |
| `iter` creation / complete traversal | O(1) / O(n) | O(1) iterator state, excluding consumer storage |
| Slicing | O(k) selection/revalidation, plus wrapper creation; empty case O(1) | O(k) references |
| Membership, `count`, `index` | Worst O(nL) string comparisons for exact strings; early exit possible where appropriate | O(1) |
| Equality | Worst O(nL) for equal-length batches, may exit earlier | O(1) |
| Hash | O(n + S) upper model for string hashing work; CPython may cache individual string hashes | O(1) working storage |
| `repr` | O(n + S) with escaping overhead | O(n + S) output |
| `str` | Constant for bounded count; depends on length of count text if generalized | Small output |
| Copy | Depends on standard copy implementation or explicit policy; no required new nested payload | Discuss measured or inspected behavior, do not assume zero allocation |

`n = 0` still requires a constant amount of work/storage for the wrapper. The tuple keeps references, not independent copies of each string. Source iteration may create strings or retain additional objects, which are outside the wrapper's storage model. Hashing does not make membership in a sequence constant time; the batch's hash describes the batch as a whole, not an index over its members. A dictionary lookup also includes the cost of computing the batch hash and any equality checks; expected hash-table probe behavior does not make this full operation O(1) independent of batch size.

### 10.1 Compare candidate representations

| Option | Good fit | Why it is or is not chosen here |
|---|---|---|
| List | Mutable ordered workload | External mutation and unstable value keys conflict with the project. |
| Tuple | Ordered immutable data | Best storage; sufficient on its own if no distinct domain validation/interface is needed. |
| Set/frozenset | Unique membership, order-independent equality | Loses duplicate occurrences and positional semantics. |
| Dictionary | Key-to-value lookup | Different contract; not a replacement for occurrence order and indexing. |
| Validated frozen tuple wrapper | Domain-specific immutable sequence and value key | Chosen for explicit validation, type identity and a named public API; adds object and validation overhead. |
| Mutable custom sequence | Legitimate editable domain | Would normally be unhashable under value equality; not the required project design. |

### 10.2 Optional measured memory experiment

After core acceptance, compare the ordinary frozen dataclass with a functionally equivalent `slots=True` variant in separate scratch files. Run all applicable contract tests on both variants; record changed weak-reference or dynamic attribute behavior rather than assuming equivalence. Use 100, 500 and 1000 wrappers around equivalent fixed synthetic payloads, three fresh processes per configuration. Construct inputs before starting measurement (or include them equally in both variants); use `tracemalloc.start()`, record baseline, retain the population, record current/peak, release the population, stop tracing and exit. Keep the workload identical and record all repetitions, median and units. This is optional; do not invent measured values. Traced Python allocation is not total process RSS or native/GPU allocation. If measurements are noisy or inconclusive, report that outcome. No target reduction or speedup is required. Use the methodology of 13.12 and 13.14; do not add slots just to satisfy a metric.

## 11. Security, resource and operational considerations

The wrapper accepts trusted in-process objects. It performs structural and semantic input checks, but it cannot make arbitrary iterators, equality methods or index callbacks safe. The item-count cap bounds the number of successful yields consumed, not elapsed time or resource use inside user code. A blocking or hostile iterator requires an isolation and timeout policy outside this project. Do not test truly unbounded work: use the counting generator with a cap-aware implementation and an independent maximum-yield safeguard during early development.

No files, sockets or model handles belong inside the collection. It does not own resources opened by its caller. If a demonstration later reads a local file, use a caller-owned `with` scope and synthetic data; do not rely on finalizers or garbage collection for closure. Keep the core exercise in memory. No credentials, secrets, personally identifiable data, production logs or external cache entries are permitted. Do not evaluate repr, load untrusted pickles, download code from input strings, or log arbitrary raw values. Record only safe error descriptions and synthetic fixtures.

Do not claim thread safety, distributed cache stability, durability, performance SLA or production security certification. Python string and tuple hashes can vary across interpreter processes, and no integer hash uniquely identifies a batch. A persistent key would need a separate canonical serialization and identity policy, owned by later modules. The workload requires no paid compute or cloud resources; if an optional checker cannot be installed safely, document the gap rather than bypassing the gate.

## 12. Deliverables, review and evidence

### 12.1 Required submission

| Deliverable | Required contents |
|---|---|
| `identifier_batch.py` | Independently implemented collection and validation logic. |
| `demo.py` | Main-guarded deterministic demonstration of the generic consumer, cache and sort. |
| `tests/test_contract.py` and `tests/test_independent.py` | Guided and independently authored acceptance tests, preserving original expectations. |
| `typing_checks/positive.py`, `negative.py`, `pyproject.toml` | Positive and intentionally negative fixtures; checker configuration. |
| Workspace `README.md` | Problem, prerequisites, local run/test commands, public contract, acceptance IDs, limitations and evidence location. |
| `architecture-and-decisions.md` | ADR on representation, validation, equality/hash, slicing, complexity, copy policy, order and alternatives. |
| `learning-notes.md` | Initial predictions, failures, corrections, independent explanations, assistance used. |
| `evidence/` | Actual environment, test output, checker output, mutation test result, completion evidence and optional measurement results. |

Apply the approved shared lesson/project, code-review, test-plan, security and completion-evidence templates when available. The following local checklists are proposed project-specific records, not replacements for official stage policy.

### 12.2 ADR and code-review prompts

In the ADR, write the context, decision, alternatives rejected, consequences, and how you verified the decision. Answer: why is the class worth the cost compared with a tuple? Why is equality exact-type rather than cross-sequence? Why is a hash permitted? What would need to change if mutation became a real requirement? Why is a slice another batch and not a tuple? Why is ordering not defined? Explain whether inherited methods are efficient enough and which cost assumptions you used. Discuss copy identity and why slots, pickle hooks, custom descriptors and multiple inheritance were not necessary.

For code review, inspect actual source and tests for: construction-time publication, reentry, source aliasing, no coercion, duplicate preservation, cap before unbounded materialization, tuple-based membership, proper `IndexError` and `ValueError`, fresh iterators and slices, equality sentinel, stable hash, absence of unsafe hashing, no unnecessary copies, representation exposure, import-time effects, type-checker suppression, and independent test oracles. Record finding, severity, file/line, correction, verification and remaining risk. Do not silently change an already stated requirement during refactoring.

### 12.3 Evidence record

For each acceptance ID, populate a row using this schema; the blank example below is a template, not an observed result.

| Acceptance ID | Source path / test method | Expected result | Actual result | Evidence path / command | Status / remaining risk |
|---|---|---|---|---|---|
| COL-01 | to be supplied | order and duplicates preserved | not yet observed | to be supplied | Pending |

Record interpreter implementation, exact version and OS, dependency/checker version if used, working directory (redact personal path details), code revision or hash, commands, input fixture definitions, exit codes, test counts, expected and actual behavior, and any unresolved limitations. Distinguish theoretical cost models from measurements and learner-authored code from AI-generated code. Keep a copy of the unchanged test output before and after defect injection. If you used AI, include the task, changed files, diff reviewed, independent test and a short explanation of why the change is correct. A passing example alone is not evidence for the entire contract.

### 12.4 Common mistakes and remediation

| Mistake | Symptom | Corrective investigation |
|---|---|---|
| Retaining the source list | Mutation changes existing key behavior | Trace references and snapshot before publication. |
| `set(ids)` during validation | Duplicate/order loss | Compare fixed list against tuple oracle. |
| `tuple(ids)` before cap | Unbounded consumption | Count yields and validate incrementally. |
| Equality by membership only | Wrong duplicates/order, asymmetry | Test tuple pairs and unsupported operands. |
| Identity hashing with value equality | Equal-key dictionary lookup can fail | Derive hash from immutable equality state. |
| Hash caching without a reason | Stale hash or duplicate state | Keep one immutable field; profile before optimizing. |
| Manual `__init__` reentry | Frozen key silently changes | Check already-initialized state before consumption. |
| Returning `self` from `__iter__` | Interleaved traversal corrupts state | Return fresh tuple iterator. |
| Tuple slice returned directly | Caller loses domain interface | Wrap the selected tuple into a fresh valid collection. |
| Adding `total_ordering` without meaning | Hidden domain policy | Use an explicit sort key. |
| Treating ABC membership as proof | Semantically defective class still passes `isinstance` | Run behavioral tests. |
| Using `assert` for boundary validation | Validation removed under optimization | Raise explicit exceptions. |
| Treating frozen class as secure | Low-level mutation bypass | Explain supported-interface boundary and trusted-code scope. |
| Declaring every copy must be distinct | Tests overspecify immutable implementation | Verify value, type and hash; reserve identity requirement for slices. |

## 13. Independent defense and acceptance gate

After tests pass, close the solution file and answer the following questions or perform the tasks without AI assistance. Do not memorize sample outputs; derive them.

1. Draw the reference graph for two batches built from one list and then mutate the original list. Explain why sharing string references is safe here.
2. Hand-trace `batch[-1]`, `batch[1:]`, `iter(batch)`, `'A' in batch` and a lookup using an equal key. Identify the relevant special methods and inherited operations.
3. Explain exact-type equality and why returning `False` directly for every unsupported object is not the correct sentinel contract. Describe what an unrelated reflected equality method can do.
4. Explain why two unequal batches may share a hash and why the reverse implication is invalid. Explain why storing a hash integer as a durable identifier is wrong.
5. Explain the difference between a read-only property, tuple backing and a frozen model, including repeated explicit initialization and low-level bypass.
6. Modify a disposable version of the design to allow editing while preserving value equality. Explain which hash policy must change; write a negative hash test for the new variant. Do not submit the variant in place of the required project.
7. Independently write a fresh test for a failing or ambiguous edge case not present in the starter suite, justify its expected outcome, introduce one defect, detect and restore it. Explain one rejected optimization or abstraction.

### Gate (proposed local rubric)

| Dimension | Weight | Required evidence |
|---|---:|---|
| Domain and construction invariants | 25 | COL-01,04,08,11–13,17 and source review. |
| Sequence interface and errors | 20 | COL-02,03,07,10,16,19. |
| Equality/hash/ordering and copying | 25 | COL-05,06,09,15,18,19 and direct special-method trace. |
| Presentation, typing, security and design | 15 | COL-14,20 and safe resource/representation review. |
| Independent verification and evidence | 15 | COL-21,22, all deliverables and independent defense. |

Suggested threshold: at least 80/100 **and every COL-01 through COL-22 core acceptance requirement satisfied**, no unresolved critical safety or correctness failure, and sufficient independent defense. The score is an instructional assessment aid, not a substitute for mandatory acceptance; use approved stage rules if they are stricter. Optional memory measurement does not compensate for missing core tests. A checker not run, missing independent evidence, unstable key behavior, unsafe deserialization or an unbounded consumption path blocks acceptance. Remediate the owning lesson, repeat the failed test, then rerun the entire suite. No acceptance, project completion or learner mastery is claimed until actual submission evidence is available.

## 14. Handoff

This document is the project specification, not a completed source repository or a project-level completion gate. Build the workspace independently and save the evidence. The companion curriculum `Projects/README.md` is the next scheduled document; it will orient learners to the project and evidence expectations, while the module `completion-gate.md` will cover the wider Module 13 competencies. Those documents have separate purposes. Do not mark the module complete solely because the project specification exists.

The project transfers to later reusable validation libraries, plugin interfaces, local data-processing tools and AI evaluation workflows. The central skill is choosing a small contract, implementing it without accidental behavior, and verifying that it holds across independent inputs—not writing every possible special method.
