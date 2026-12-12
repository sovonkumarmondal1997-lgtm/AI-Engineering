# 12 — Class Design Review and Refactoring Checklist

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `10-Object-Oriented-Programming-and-Data-Modelling/`  
**Subcategory:** `SC04-Class-Design-Review-and-Refactoring/`  
**Position:** C03 12/69 · Module 10 12/18 · SC04 01/01  
**Baseline:** Python 3.13 · Standard library only · Suggested study time: 4–6 hours including practice and review.

## 1. Purpose and learning outcomes

You have learned to create classes, initialize objects, distinguish class and instance attributes, compose collaborators, inherit behavior, use dataclasses and represent workflow states. Now learn to decide whether a class is actually designed well. Working software is not automatically well-designed software. A class can return the correct result today yet be difficult to change because it mixes unrelated responsibilities, shares mutable state accidentally, exposes internal details to callers, or cannot be tested without a real service.

Consider a small inventory application. A class reads a price file, checks the quantity, calculates a total, records the last successful result and may later be asked to export a report. Each added requirement might be reasonable. Putting all of them into one method makes independent changes difficult. But replacing that class with ten speculative interfaces is not automatically an improvement either. The goal is to identify the actual problem, define what must stay true, make the smallest useful change, and verify the result. This is a practical engineering review rather than a beauty contest for code.

After this lesson you should independently be able to:

1. State the responsibility of a class in one sentence, identify unrelated concerns and choose an appropriate model (function, dictionary, class, dataclass, immutable value or stateful entity).
2. Review initialization, state ownership, public interfaces, validation boundaries, invariants, exception contracts, equality and legal state changes.
3. Identify coupling, low cohesion, shared mutable state, unnecessarily large classes, unnecessary inheritance and speculative abstractions; justify when composition or a simpler function is sufficient.
4. Derive an observable behavioral contract, write characterization and specification-based tests, and distinguish a behavior-preserving refactoring from a defect correction or feature change.
5. Apply small, reviewable changes, compare original and refactored implementations with independent expected values, test rejected operations and document limitations.
6. Produce a review finding, a focused diff, a short architecture decision record (ADR), a regression test report and an independent explanation suitable for the forthcoming inventory project.

The focus is class-scale engineering in a local Python program. Comprehensive SOLID, design patterns, layered architecture, dependency injection frameworks and advanced refactoring catalogs belong to Modules 16 and 23; advanced test architecture belongs to M20. Static interfaces and protocols are taught in Module 11. This file integrates the preceding lessons without replacing them or implementing the full inventory project.

## 2. Prerequisites and admission diagnostic

All prior M10 lessons (01–11), basic M09 tests/debugging and M06 exceptions and validation are prerequisites. Revisit M04 for pure functions, M02 for mutability and identity, M07 for file processing and M08 for local environments and small Git changes. Do not infer mastery from file completion. The `attrs` comparison from File 10 is useful context but not a required dependency for this lesson.

| Diagnostic | Demonstrate independently before beginning | Review if unable |
|---|---|---|
| Receiver and initialization | Make two instances; explain which `self` a method receives and why overriding `__init__` can skip inherited initialization. | Files 01–04 and 07 |
| State ownership | Draw a shared list and two independently initialized lists; reproduce and repair leakage. | File 03 and [File 09](../SC03-Dataclasses-Enums-and-State-Modelling/09-dataclass-default-factory-frozen-models-and-validation-boundaries.md) |
| Public operations and invariants | Reject a stock withdrawal that exceeds available stock; compare state before and after. | [File 05](../SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/05-encapsulation-abstraction-and-composition.md) |
| Modelling choice | Compare a pure calculation, a mutable entity and an immutable value; explain how default dataclass equality differs from identity. | [File 08](../SC03-Dataclasses-Enums-and-State-Modelling/08-dataclasses-and-data-models.md), File 10 |
| Collaboration | Pass two compatible collaborators to the same caller; explain why a subclass need not be the answer. | [File 06](../SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/06-inheritance-and-polymorphism.md) |
| State transitions and tests | Derive a small legal transition table and write a test for a rejected operation preserving the original state. | [File 11](../SC03-Dataclasses-Enums-and-State-Modelling/11-enums-and-state-machines.md), M09 |

If any diagnostic fails, repeat the owning exercise without AI-generated solutions, and rerun the diagnostic. In particular, do not start reorganizing classes until you can explain their current behavior.

## 3. Learning workflow, environment and safety

Use a supported patch release of Python 3.13, in an authorized disposable working directory. This lesson needs no third-party libraries or paid services. Check and create the environment with:

```bash
python --version
python -m venv .venv
```

Use the OS-specific activation steps from M08, or invoke the environment interpreter directly (POSIX `.venv/bin/python`; Windows `.venv\Scripts\python.exe`). Check the version again. Save each D01–D09 Python block as a separate temporary `demo12.py` and run `python demo12.py` (use your selected interpreter). D10 is standalone; save as `test_review12.py`, then run `python -m unittest -v test_review12`. Each block is independent. Use normal optimization mode, not `-O`; assertions in demonstration code are checks, never the sole input-validation mechanism. Expected output is supplied for learning; your actual outputs must be recorded separately. Test-run elapsed time varies.

The pricing example reads only trusted, synthetic files that you create inside `TemporaryDirectory`. Do not point it at a real price file, arbitrary user-supplied path, credential file, device, network share, symlink or shared production directory. It is not an internet-facing JSON parser or secure path sandbox. The read request retains at most 4,097 bytes from the buffered stream, with 4,096 bytes accepted (buffering and OS read-ahead may fetch more internally); use simple flat JSON, at most 100 records per learner exercise, and short synthetic identifiers. The context managers close file handles and remove temporary directories when normal context exit succeeds. A failed cleanup should be reported, not hidden; inspect and remove only your own files. No privileged commands, service deployment, GPU or network calls are needed. Stop unexpectedly long runs, review tracebacks and preserve the original code. If Git is available, use a disposable repository and inspect `git diff` before accepting any change; never run an unreviewed destructive command or modify the actual curriculum files.

Learning sequence: read contract → predict → run baseline → inspect design → record findings → change one thing → run targeted and complete tests → examine diff → explain independently → record evidence. Keep the tests and expected values independent of the implementation. Do not change a test merely because your new code failed.

## 4. What makes class design good?

### 4.1 Responsibility, cohesion and coupling

A responsibility is the job a component is accountable for. A stock object may account for available quantity, not for sending emails, creating database tables and formatting dashboards. A responsibility statement should identify the concept managed and the behavior it guarantees: “Stock tracks units for one SKU and rejects invalid adjustments.” Avoid vague names such as Manager, Helper or System when they conceal unrelated jobs; they are not prohibited words if their responsibilities are genuinely clear.

Cohesion measures how closely the operations and data within a component relate to one purpose. A stock class containing `receive`, `reserve` and `release` has a natural reason for its operations to share state. Adding `render_html` for an entire dashboard would introduce a separate concern. High cohesion is a qualitative design goal; it is not measured simply by the number of methods. A long class with a coherent domain may be preferable to several tiny classes whose boundaries make a single invariant hard to maintain.

Coupling is the dependency between components. Some coupling is necessary: an inventory service must ask a repository for an item. The question is which knowledge the service requires. If it depends on the repository's private dictionary or filesystem layout, a storage change can force a service change. If it depends on a small documented behavior (look up a SKU, report absence consistently), changes can be localized. Low coupling does not mean zero dependencies; it means keeping dependencies relevant, explicit and stable enough for the intended use.

```text
Before: one class knows everything          After: explicit responsibilities

Caller                                      Caller
  |                                           |
  v                                           v
+-------------------+                     +-------------------+
| AllInOneInventory |                     | InventoryService  |
| file I/O          |                     | coordinate action |
| parsing           |                     +---------+---------+
| stock rules       |                               |
| report formatting |                        +------+------+
| stock storage     |                        v             v
+-------------------+                    Stock model    Repository
                                          (rules)        (lookup)
```

This diagram is a design hypothesis, not a compulsory architecture. For a small price calculation, a function is enough. Introduce collaborators only where boundaries improve correctness, testability or change isolation. Do not distribute state that needs a single owner.

### 4.2 Public contract and encapsulation

A public contract is the behavior callers may rely on: names, arguments, results, exceptions, units, state changes, side effects, order and lifetime of resources, as relevant. A method with an unchanged name but changed error type, mutation policy or rounding rule may break callers. Document what is guaranteed, what is intentionally unspecified and what is an implementation detail. `last_total` being `None` before the first success is observable; a private helper named `_calculate` is not necessarily contractual. Python's underscore convention communicates intended use, not access control. A read-only property does not freeze a nested list. Do not silently remove or rename an existing documented public attribute, or change assignment behavior, simply because the new design looks cleaner.

Class invariants describe properties that must hold after successful construction and each supported public operation. An inventory rule might be `0 <= reserved <= total`. Preconditions describe what a call requires; postconditions describe the result and state after it returns. Define what failure means as well. A rejected reservation should normally leave stock unchanged. Some operations deliberately record failures; in those cases the failure log is part of the specification, not a violation of atomicity. Local validation before mutation is not a database transaction or a concurrency guarantee.

### 4.3 Design smells are questions, not verdicts

| Observation | Ask before changing | Possible small improvement |
|---|---|---|
| Large class or long method | Which reasons for change are unrelated? Which invariant ties the code together? | Extract a pure function, then separate actual I/O. |
| Many attributes or constructor arguments | Which values are essential, derived, optional or unrelated? | Validate a cohesive value model; don't merely hide arguments in an unstructured dictionary. |
| Data-only class | Do callers need a meaningful named model, value comparison or validation? | Keep a dataclass, use a tuple/dict, or add behavior where it owns an invariant. |
| All methods are static | Is any receiver state or class-specific behavior needed? | Use module functions if no useful object exists. |
| Repeated branching on subtype | Are there truly interchangeable behavioral contracts? | Use a small collaborator, callable or simple conditional as appropriate. |
| Subclass only for one helper | Does the subclass fulfill the base behavioral contract? | Extract helper or compose. |
| Shared cache/list/counter | Is class-wide ownership intentional and documented? | Initialize per instance, or explicitly pass a shared owner. |
| Many forwarding methods | Does the wrapper add a useful boundary or simply obscure delegation? | Remove needless wrappers; retain a compatibility facade if required. |
| Huge constructor side effects | Can initialization fail after publishing partial state? | Validate first and move optional expensive work into an explicit operation. |
| Tests inspect private fields | Is that observation required to prove a public contract? | Prefer public behavior; keep necessary low-level checks clearly scoped. |

A smell is a clue to investigate, not proof of a bug. Some improvements change trade-offs: extra indirection can hinder navigation, and a shared cache may be deliberate. A review should state the specific risk and evidence, not count classes or enforce arbitrary line limits.

### D01 — The roadmap’s price calculation: class or function?

The original roadmap calculation is deliberately small and has no production validation. Predict the two results.

```python
class Price:
    def __init__(self, cents):
        self.cents = cents

    def total(self, qty):
        return self.cents * qty


def total_cents(cents, qty):
    return cents * qty

assert Price(125).total(2) == total_cents(125, 2) == 250
print(Price(125).total(2), total_cents(125, 2))
```

Expected output:

```text
250 250
```

`Price` bundles one unit price with a calculation. That can be useful when callers repeatedly use the same price; it is unnecessary if a single multiplication is the whole job. The ordinary function receives both inputs explicitly and has no receiver state. The assertion checks one shared result, not every input or the entire class API. Replacing a publicly used `Price` class outright would break callers who instantiate it, access `cents` or depend on its identity. Extracting the function and having the old method delegate can be a refactoring; removing the old interface is a separate API change. Monetary values here are integer cents, not floating-point currencies or a real accounting specification.

## 5. Review state, initialization and model suitability

### 5.1 State checklist: who owns each value?

Start with construction. List required fields and their valid values. Trace every route that sets or changes them, including class methods, alternate constructors, inheritance, replacement and deserialization. Check that defaults cannot accidentally share mutable objects, that validation runs before committing changes, and that the initializer leaves the object usable on every successful path. Ensure a derived initializer forwards required data exactly once. Avoid calling overridable methods from a base initializer when the subclass may not yet be ready. Do not rely on a later caller to repair an invalid object.

For each attribute, decide whether it is identity, configuration, mutable state, derived data, shared configuration or a collaborator. Document who may mutate it and when. State and configuration are not the same: per-request input should not overwrite a class-wide default used by unrelated jobs. Derived data can be recalculated or cached intentionally, but if cached it needs a clear invalidation policy. Do not create redundant mutable representations of the same fact without a synchronization rule.

### D02 — Detect and repair accidental class-level state

Synthetic notes are strings. The first class is intentionally defective if the intended contract is per-instance notes; the second is a redesign.

```python
class BadNotes:
    notes = []

    def add(self, note):
        self.notes.append(note)


class Notes:
    def __init__(self):
        self._notes = []

    def add(self, note):
        self._notes.append(note)

    def snapshot(self):
        return tuple(self._notes)


a, b = BadNotes(), BadNotes()
a.add("A")
print(b.notes, a.notes is b.notes)
x, y = Notes(), Notes()
x.add("A")
print(x.snapshot(), y.snapshot())
```

Expected output:

```text
['A'] True
('A',) ()
```

```text
BadNotes class.notes ---> list ['A'] <--- resolved through both a and b
Notes instance x._notes ---> list ['A']
Notes instance y._notes ---> list []
```

The first `append` mutates a shared object. Assigning a new list to one instance would shadow the class attribute, but would not fix construction for other instances. The second class owns its list per instance and exposes a tuple snapshot. Since notes in this exercise are strings, the returned tuple is safe from mutation of its elements; arbitrary mutable elements would require a different ownership policy. The `Notes` example changes the public interface and behavior relative to `BadNotes`. It is a **bug fix and interface redesign**, not a behavior-preserving refactoring of the old contract. If `notes` was a documented mutable public list, migration or an explicit compatibility decision is necessary. Write a test for two objects before editing production code.

### 5.2 Choose the model based on semantics, not syntax

| Requirement | Likely starting point | What to review |
|---|---|---|
| Single pure transformation | Function | Inputs, outputs, absence of unintended mutation |
| Small interchange record | Dictionary | Key shape, ownership, validation, absent versus null |
| Named record with value semantics | Dataclass | Equality fields, default factories, generated methods, validation |
| Stable identifier or immutable configuration | Frozen dataclass with appropriate field values | Shallow freezing, nested mutability, equality/hash contract |
| Stateful entity with meaningful lifetime | Ordinary class (or suitable dataclass) | Stable domain identity, state transitions, public operations |
| Closed state vocabulary | Enum plus explicit rules | Stable codes, allowed events, guards and terminal states |
| Equivalent behaviors for different implementations | Compatible objects or functions | Behavioral substitutability, explicit dependencies |

A frozen dataclass is not an access-control mechanism and is only as immutable as the state it references. The generated initializer does not automatically enforce annotations. If a data model participates in a hash-based collection, changing equality/hash-relevant values while it is used as a key can invalidate lookup assumptions. `attrs` is useful for explicit validation/conversion and field controls when the dependency is justified; its defaults need review rather than assuming it behaves like dataclasses. Do not add it solely to make a short class look sophisticated.

### D03 — Data model conversion is not automatically a refactoring

The ordinary class inherits identity-oriented default equality; the frozen dataclass generates field-based equality and a hash for this configuration. Predict the outputs.

```python
from dataclasses import dataclass

class LegacyKey:
    def __init__(self, sku):
        self.sku = sku


@dataclass(frozen=True)
class ValueKey:
    sku: str


print(LegacyKey("A") == LegacyKey("A"))
print(ValueKey("A") == ValueKey("A"))
print(len({ValueKey("A"), ValueKey("A")}))
print(ValueKey(123).sku)
```

Expected output:

```text
False
True
1
123
```

The class conversion changes equality, representation, field assignment and potentially callers' use as dictionary keys. The annotation `str` does not prevent construction with an integer; a real SKU model needs explicit runtime validation. Treat this as a planned contract change if callers depend on identity. A dataclass can represent an entity too, but its generated behavior must fit the domain. For example, two inventory aggregates with the same SKU but different quantities may need domain identity semantics rather than comparison of every field. State the intended equality before choosing generation options.

## 6. Review behavior, dependencies and abstraction

### 6.1 Composition versus inheritance

Inheritance is appropriate when the derived object fulfills the base contract and callers can substitute it without knowing its precise type. Inherited implementation alone is not proof of that relationship. Composition is appropriate when one object uses another to fulfill its responsibility. Ask whether the collaborator can be replaced independently, and whether its behavior is genuinely a dependency of the owner. If a simple function or condition is enough, use it. Avoid adding an abstract parent and registry for a single implementation with no concrete variation requirement.

A subclass that withdraws more stock than its base contract permits is not a valid substitute simply because `isinstance` returns True. A subclass changing an error into an apparent success can also violate the contract. Test all supported implementations against the same external expectations. When a subclass overrides initialization, review `super()` according to the relevant method resolution order, not an assumption that it means a fixed parent. Comprehensive MRO and cooperative inheritance review belongs to M13.

### 6.2 Validation boundaries and failure behavior

Trace the route from raw input to domain model to exported data. Separate parsing (turn bytes/text into Python values), representation validation (required shape and types), semantic validation (business limits and relationships), and state transition validation (legal operation now). These can be small functions and methods; they do not require an enterprise validation framework. For integer counts use a deliberate policy: `bool` is a subclass of `int`, so `isinstance(True, int)` is true. If only actual integer counts are valid, use an exact type check. Review conversion carefully: silently calling `int(value)` can accept booleans or truncate floats, which is a contract choice, not a universally safe repair.

Prefer a predictable documented exception when input violates the contract. Let unexpected I/O failures remain distinguishable from bad domain data, unless the caller has a documented translation policy. Avoid a blanket `except Exception: return None`; it hides programming errors and makes failures indistinguishable from valid absence. Recheck public outbound data when mutable state can be changed after construction; do not mistake valid initialization for valid lifetime behavior. Avoid leaking payloads or credentials into exception messages, repr or logs. Exception chaining can retain diagnostic context internally, so even sanitized top-level messages do not make arbitrary tracebacks safe to share.

### 6.3 State transitions and dependencies during review

Write the current state, event, guard and target state before editing transition code. Test both state changes and forbidden pairs. An Enum is a vocabulary, not automatic workflow enforcement. A method must not return success after an invalid transition. If a collaboration may fail, define whether state changes before or after the dependency call and what recovery is possible. A local test double can demonstrate failure handling without a paid API. However, a fake that always returns the desired success is not evidence of actual external reliability. Later modules teach typed interfaces and test-double architecture in depth.

### D04 — Replace inheritance used only for calculation reuse

In this toy example the inherited method has no receiver state. Extracting a function avoids making every quote a calculator.

```python
class Calculator:
    def multiply(self, x, y):
        return x * y


class LegacyQuote(Calculator):
    def quote(self, unit_cents, qty):
        return self.multiply(unit_cents, qty)


def multiply(x, y):
    return x * y


class Quote:
    def quote(self, unit_cents, qty):
        return multiply(unit_cents, qty)


print(LegacyQuote().quote(125, 4), Quote().quote(125, 4))
print(isinstance(LegacyQuote(), Calculator), isinstance(Quote(), Calculator))
```

Expected output:

```text
500 500
True False
```

Do not claim these two classes are globally interchangeable: the second lacks the inherited public `multiply` method and is not a `Calculator`. If the external contract includes only `quote`, the operation behavior matches for the illustrated values. If callers require base-class identity or inherited methods, removing inheritance breaks the public contract. A safe migration might extract a shared function first while retaining the old inheritance and then deprecate the unwanted API separately. This example deliberately makes the distinction visible. No performance advantage is assumed.

## 7. A practical review and refactoring process

Refactoring changes how code is organized while keeping its agreed observable behavior. A defect correction changes incorrect behavior to satisfy an intended requirement. A feature change expands or modifies the requirement. These may be part of the same engineering effort but must be distinguishable in the diff and review evidence. A pure refactoring is not the time to quietly tighten input rules, rename a public method, change an exception type or add a new dependency. If tests characterize an existing bug, record it as known behavior, then update the intended test and implementation in a separate, explicit correction.

### 7.1 Review workflow

| Step | What to do | Evidence to keep |
|---|---|---|
| 1. Understand | Read requirements, class, callers and tests. Identify public versus internal behavior. | Small call graph and contract table. |
| 2. Observe | Run baseline tests without changing code. Reproduce suspected defects. | Actual exit status, output, failed/passing test names. |
| 3. Prioritize | Identify affected invariant or maintenance risk; classify defect vs refactor vs feature. | Findings ranked by risk and confidence. |
| 4. Propose | Choose a minimal transformation and explicitly state preserved behavior. | Before/after diagram and short decision record. |
| 5. Protect | Add independent tests for boundaries, error order, side effects and state. | Baseline tests run against original implementation. |
| 6. Change | Make one coherent change in a disposable branch/copy. | Focused diff; no unrelated formatting changes. |
| 7. Verify | Run focused tests then whole suite; compare outputs and failure behavior. | Test results, counterexample, restore verification. |
| 8. Review | Inspect dependencies, readability and risk; accept, revise or roll back. | Review decision and remaining limitations. |

Characterization tests record actual observable legacy behavior when specifications are incomplete. Specification-based tests derive expectations from a requirement independent of the implementation. Both are useful. A characterization test that asserts an observed bug does not make the bug correct. A differential test runs old and new with the same input and compares outcomes, but matching a defective original can preserve defects. Combine both with independently computed expected values. Tests are finite evidence, not a proof that two implementations match for every possible Python object or input.

### 7.2 Finding template

Record `ID`, `location`, `observed behavior`, `expected contract`, `impact`, `evidence/reproduction`, `severity`, `confidence`, `proposed change`, `change category`, `acceptance tests`, `disposition`. Use blocker/high for reproducible invariant violations, data loss, cross-object leaks or a missing critical guarantee; medium for concrete maintainability/testability risks; low for localized readability issues. A suspected problem without a reproduction remains a hypothesis. Severity depends on the actual consequences and context; a class length alone is not high severity. Escalate unverified critical risks rather than silently assigning them a pass.

Example: F01, `BadNotes.notes`, observed B contains A's note after A.add; expected each object owns its own notes; impact cross-request data exposure if deployed with per-request state; reproduction D02; high in that intended system; proposal per-instance list; category defect correction; test two instances and a rejected or isolated change; disposition fix and retest. No real leakage event is claimed by the synthetic example.

### 7.3 Make changes in small increments

Typical transformations at class scale include extracting a pure function, extracting a validating helper, moving a calculation to its data owner, introducing an explicit collaborator, consolidating duplicated validation, and simplifying a class to functions where the API permits. Begin with the smallest stable boundary. A useful refactoring can increase the total line count by adding clear names and tests, while reducing the number of reasons to edit a given function. Avoid a rewrite that makes it impossible to identify which behavior changed.

## 8. Main case study — characterize the oversized price quote class

### 8.1 Requirements and observable contract

The class below is functionally correct for a deliberately narrow local pricing contract, but it mixes input validation, file access, decoding, data validation, calculation and successful-result tracking in one method. There is no database or real inventory connection. This is not the module project. The design issue is responsibility concentration, not an assertion that the baseline's supported behavior is incorrect.

| Contract ID | Requirement | Expected behavior |
|---|---|---|
| Q01 | Construct a desk | `last_total is None`; two desks independent. |
| Q02 | Call `quote(path, qty)` | Accept trusted local path (string or Path) and exact int 0–1000, inclusive. |
| Q03 | Valid input file | UTF-8 JSON, a flat object with exactly one key `unit_cents` after parsing, exact int 0–1,000,000. |
| Q04 | Successful quote | Return integer `unit_cents * qty`; set last_total to that result. Zero is a valid result. |
| Q05 | Invalid quantity | Raise `ValueError("invalid quantity")` before attempting file access. |
| Q06 | Size limit | Request at most 4097 bytes from the stream; over 4096 returned bytes raises `ValueError("document too large")`. |
| Q07 | Malformed data/shape | Bad UTF-8, bad JSON, missing/extra keys or nonobject: `ValueError("invalid price document")`. |
| Q08 | Invalid unit price | `ValueError("invalid unit price")`. |
| Q09 | File missing | Propagate `FileNotFoundError`; other I/O exceptions likewise propagate. |
| Q10 | Failure | Do not change last_total; no writes by quote; close any opened file through `with`. |
| Q11 | Repeated success | Read current file contents each time; no stale cache. |
| Q12 | Public result access | `last_total` is readable and not directly assignable via its property. |

The selected scope is a simple flat synthetic price document, not adversarial JSON validation. Duplicate JSON keys are handled by the standard parser's default last-value behavior, not explicitly rejected. The document limit alone does not guarantee safe parsing of arbitrary hostile documents; deeply nested JSON may raise additional errors. A production boundary would need a separately specified schema, path authorization, resource limits and hostile-input policies. The supported test contract covers the flat fixtures and expected malformed inputs here. The exception cause/traceback shape and private helper names are not promised. Do not compare filesystem timestamps or exact traceback text, which are not part of this contract.

### 8.2 Baseline observations and responsibility map

```text
Caller -> QuoteDesk.quote(path, qty)
          |-- quantity validation
          |-- open/read/close file
          |-- decode UTF-8 and JSON
          |-- validate shape and price
          |-- multiply price and quantity
          `-- update last successful total
```

The owner of `_last_total` is the desk. The calculation itself needs no desk state. The parser need not know where the bytes came from, and file reading need not know the pricing rule. Those are evidence-based extraction opportunities. Keep `QuoteDesk` as the caller-facing facade to preserve the constructor, property and method. No new public collaborator parameter is required to solve this specific problem.

### D05 — Baseline implementation (intentionally concentrated responsibilities)

Before reading the new version, predict the output and record the contract. All writes in the demonstration are fixture setup; the class itself reads only.

```python
import json
from pathlib import Path

class QuoteDesk:
    def __init__(self):
        self._last_total = None

    @property
    def last_total(self):
        return self._last_total

    def quote(self, path, qty):
        if type(qty) is not int or not 0 <= qty <= 1000:
            raise ValueError("invalid quantity")
        with Path(path).open("rb") as source:
            raw = source.read(4097)
        if len(raw) > 4096:
            raise ValueError("document too large")
        try:
            data = json.loads(raw.decode("utf-8"))
        except (UnicodeDecodeError, json.JSONDecodeError) as exc:
            raise ValueError("invalid price document") from exc
        if type(data) is not dict or set(data) != {"unit_cents"}:
            raise ValueError("invalid price document")
        cents = data["unit_cents"]
        if type(cents) is not int or not 0 <= cents <= 1000000:
            raise ValueError("invalid unit price")
        result = cents * qty
        self._last_total = result
        return result

from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / "price.json"
    path.write_text('{"unit_cents": 125}', encoding="utf-8")
    desk = QuoteDesk()
    print(desk.last_total)
    print(desk.quote(path, 2), desk.last_total)
    try:
        desk.quote(path, True)
    except ValueError as exc:
        print(type(exc).__name__, str(exc))
    print(desk.last_total)
    path.write_text('{"unit_cents": 300}', encoding="utf-8")
    print(desk.quote(path, 0), desk.last_total)
```

Expected output:

```text
None
250 250
ValueError invalid quantity
250
0 0
```

Trace the successful path: qty=2 passes, the file provides cents=125, the product is 250, then the desk commits the successful total. On a subsequent `True` quantity, validation rejects before opening the file; last_total remains 250. A valid zero quantity sets last_total to zero rather than preserving the old value. The last call reads the changed fixture, even though zero hides the changed price; D10 will also test nonzero refresh. The byte cap is on file contents, not character count. The file handle is closed before decoding starts. Record the public behavior before extracting any helpers.

### 8.3 Review findings on the baseline

| ID | Observation | Risk and category | Proposed response |
|---|---|---|---|
| F12-01 | `quote` contains pure multiplication and I/O. | Medium, maintainability; testing arithmetic currently requires file setup. | Extract pure `total_cents` (preserve arguments and result). |
| F12-02 | Byte acquisition and document interpretation are interleaved. | Medium, coupling of independent changes. | Extract bounded reader and parser; keep validation and error order. |
| F12-03 | Quantity validation shares orchestration body. | Low/medium, readability. | Extract explicit validation function, still called first. |
| F12-04 | Last success is assigned after all fallible steps. | Positive finding, important invariant. | Preserve exact success/failure behavior. |
| F12-05 | Path is trusted by design. | Scope limitation; unsafe to expose unchanged to untrusted path input. | Retain explicit boundary in this exercise; future security change requires separate requirements and tests. |

Do not “fix” F12-04: a review should preserve good decisions, not only list complaints. No incorrect supported outcome has been demonstrated by F12-01 through F12-03. Their benefits are easier local reasoning and smaller test targets, not a proven speedup.

## 9. Refactor the case study in small steps

### 9.1 Proposed transformations

1. Extract multiplication into `total_cents(cents, qty)` and keep the public class delegating. Its precondition is validated inputs; keep it internal to the lesson's design contract even though the illustrative module name has no leading underscore. Run all baseline tests.
2. Extract `read_price_document(path)` unchanged. The read limit and error order remain the same, and the function returns bytes after closing the file. Run tests again.
3. Extract `parse_unit_price(raw)` unchanged. Preserve UTF-8 decoding, JSON behavior, validation order and exception chaining. It returns the validated integer; it does not open files or change desk state. Test normal and invalid bytes independently.
4. Extract `validate_quantity(qty)`; still call it before the reader. Keep `QuoteDesk.__init__`, the property, method signature and last-success assignment. Rerun tests.

In a real workspace make a separate small commit for each transformation, or save a diff and an exact test log for each step. Do not claim stepwise results until you perform them. The following block is the final arrangement, not evidence by itself that intermediate steps passed.

```text
Caller -> QuoteDesk.quote(path, qty)
          |-- validate_quantity(qty)        [domain boundary]
          |-- read_price_document(path)     [resource boundary]
          |       returns bytes, closes file
          |-- parse_unit_price(raw)         [parse + validate]
          |       returns integer cents
          |-- total_cents(cents, qty)       [pure calculation]
          `-- commit last_total             [state owner: desk]
```

This is a composition of functions and an object, not a requirement that every responsibility receive its own class. The dependency direction is explicit: orchestration calls helpers; helpers do not reach into the desk's internals. For clarity the helper functions are shown in a single script; splitting files or packaging is not required for this exercise.

### D06 — Refactored implementation with the same public behavior

Use a fresh temporary script. Compare with D05 using the same inputs and expected outputs.

```python
import json
from pathlib import Path

def validate_quantity(qty):
    if type(qty) is not int or not 0 <= qty <= 1000:
        raise ValueError("invalid quantity")


def read_price_document(path):
    with Path(path).open("rb") as source:
        raw = source.read(4097)
    if len(raw) > 4096:
        raise ValueError("document too large")
    return raw


def parse_unit_price(raw):
    try:
        data = json.loads(raw.decode("utf-8"))
    except (UnicodeDecodeError, json.JSONDecodeError) as exc:
        raise ValueError("invalid price document") from exc
    if type(data) is not dict or set(data) != {"unit_cents"}:
        raise ValueError("invalid price document")
    cents = data["unit_cents"]
    if type(cents) is not int or not 0 <= cents <= 1000000:
        raise ValueError("invalid unit price")
    return cents


def total_cents(cents, qty):
    # Internal calculation: both inputs have already been validated.
    return cents * qty


class QuoteDesk:
    def __init__(self):
        self._last_total = None

    @property
    def last_total(self):
        return self._last_total

    def quote(self, path, qty):
        validate_quantity(qty)
        raw = read_price_document(path)
        cents = parse_unit_price(raw)
        result = total_cents(cents, qty)
        self._last_total = result
        return result

from tempfile import TemporaryDirectory

with TemporaryDirectory() as directory:
    path = Path(directory) / "price.json"
    path.write_text('{"unit_cents": 125}', encoding="utf-8")
    desk = QuoteDesk()
    print(desk.last_total)
    print(desk.quote(path, 2), desk.last_total)
    try:
        desk.quote(path, True)
    except ValueError as exc:
        print(type(exc).__name__, str(exc))
    print(desk.last_total)
    path.write_text('{"unit_cents": 300}', encoding="utf-8")
    print(desk.quote(path, 0), desk.last_total)
```

Expected output:

```text
None
250 250
ValueError invalid quantity
250
0 0
```

The desk now coordinates a short sequence of independently understandable steps. It still has a reason to be an object: it owns last successful result state. The other operations need not be class methods or static methods because they do not need the receiver. `parse_unit_price` assumes the reader has already enforced the byte bound, so do not expose it to arbitrary large or hostile inputs without a new boundary contract. The refactored `quote` validates before file access and updates the desk only after successful calculation. No new dependencies, file writes, caching, exception translation or coercion have been added. The public signature and result property are preserved within the defined interface. Internal names, stack frames and execution timing need not be identical.

### 9.2 Compare behavior and implementation separately

| Aspect | Before | After | Decision |
|---|---|---|---|
| Constructor | `QuoteDesk()` | `QuoteDesk()` | Preserve |
| Public operation | `quote(path, qty)` | `quote(path, qty)` | Preserve |
| Last successful total | Read-only property | Same | Preserve |
| Validation order | Quantity, size, decode, shape, price | Same | Preserve |
| Arithmetic | Inline | Function | Internal change |
| Resource ownership | Method opens and closes | Reader opens and closes | Internal change; closure rule preserved |
| File refresh | Every call | Every call | Preserve |
| Collaboration | Local statements | Small explicit function calls | Internal change |
| Failure policy | Propagate I/O; domain errors as defined | Same | Preserve |

A refactoring is not proven by output comparison alone. For example, an implementation that calculates 250 then returns it without updating last_total has a matching return value but wrong state. A version that catches missing files and returns zero might appear convenient but changes a failure into valid success. A version that caches a previous price changes behavior when the file changes. The regression suite should catch each of these.

## 10. Testability and appropriate dependency boundaries

Extracting functions makes it possible to test pure logic without constructing a file. A class that needs an external collaborator may benefit from accepting that collaborator explicitly, rather than creating a hard-coded service inside every method. Do not add a collaborator where an ordinary parameter would suffice. Introducing injection into an existing public constructor is itself an API design decision: adding an optional parameter may be compatible for some callers but changes the signature and dependency behavior. For the quote case, keep the existing constructor. The next demonstration is a separate design example, not a change to `QuoteDesk`.

### D07 — A small collaborator and a local failure simulation

A collaborator provides a `read_price()` behavior. No base class or real network access is needed.

```python
class MemoryPriceSource:
    def __init__(self, cents):
        self.cents = cents

    def read_price(self):
        return self.cents


class UnavailableSource:
    def read_price(self):
        raise OSError("source unavailable")


class PricingSession:
    def __init__(self, source):
        self._source = source
        self._last_total = None

    @property
    def last_total(self):
        return self._last_total

    def quote(self, qty):
        if type(qty) is not int or not 0 <= qty <= 1000:
            raise ValueError("invalid quantity")
        price = self._source.read_price()
        if type(price) is not int or not 0 <= price <= 1000000:
            raise ValueError("invalid unit price")
        result = price * qty
        self._last_total = result
        return result


source = MemoryPriceSource(80)
session = PricingSession(source)
print(session.quote(3))
source.cents = True
try:
    session.quote(3)
except ValueError:
    print("invalid collaborator result", session.last_total)
failed = PricingSession(UnavailableSource())
try:
    failed.quote(1)
except OSError:
    print("unavailable", failed.last_total)
```

Expected output:

```text
240
invalid collaborator result 240
unavailable None
```

The session validates the result rather than trusting an attribute or method name. The caller controls the collaborator and intentionally mutates it in this example; the session does not own or freeze the source. A substitute may raise a documented I/O failure, which the caller must handle. If source sharing is not intended, give each session a different source. In a production system, retry policy, resource lifetime, metrics and external error translation require explicit designs. Do not add those mechanisms simply to demonstrate dependency injection. A fake can verify local responses to controlled failures, not prove external availability. Module 11 develops structural contracts and typed interfaces.

## 11. Recognize behavior changes and refactor stateful models safely

### 11.1 Correct a defect separately

Suppose the intended stock invariant is nonnegative quantity and an old implementation does not enforce it. A test from the intended requirement should fail on the original implementation. That is evidence of a defect; never make the test green by deleting the assertion. Changing the implementation to reject overselling is a defect correction. It changes observable behavior and must be communicated to callers. After fixing it, use a separate behavior-preserving refactoring if a further structural change is needed.

### D08 — Distinguish an invariant repair from a structural change

This is a simplified available-stock counter, not a full reservation aggregate: reserve consumes available units in the example. The old class is intentionally unsafe.

```python
class UnsafeStock:
    def __init__(self, quantity):
        self._quantity = quantity

    @property
    def quantity(self):
        return self._quantity

    def reserve(self, amount):
        self._quantity -= amount


class CheckedStock:
    def __init__(self, quantity):
        if type(quantity) is not int or quantity < 0:
            raise ValueError("invalid quantity")
        self._quantity = quantity

    @property
    def quantity(self):
        return self._quantity

    def reserve(self, amount):
        if type(amount) is not int or amount <= 0:
            raise ValueError("invalid amount")
        if amount > self._quantity:
            raise ValueError("insufficient stock")
        self._quantity -= amount


old = UnsafeStock(3)
old.reserve(4)
print("old", old.quantity)
new = CheckedStock(3)
try:
    new.reserve(4)
except ValueError as exc:
    print("rejected", str(exc), new.quantity)
new.reserve(3)
print("boundary", new.quantity)
```

Expected output:

```text
old -1
rejected insufficient stock 3
boundary 0
```

The old result is -1; the corrected class raises instead and leaves 3 units. Valid consumption of exactly 3 leaves zero. The correction also rejects invalid construction and nonpositive/Boolean amounts; these are explicit additional contract corrections relative to the old permissive behavior. In a real review record every changed behavior, update documentation and run tests with both normal and invalid cases. A later extraction of the guard into a helper can preserve the corrected behavior. The full inventory project will distinguish total, reserved and available quantities and model legal operations without conflating this simplified example with its requirements.

### 11.2 Review state-machine models with value snapshots

For a model using dataclasses and enums, review transitions, not just field types. A frozen snapshot is useful when a rejected operation must leave the original unchanged, but replacing a snapshot is not a transactional update to a shared repository. Check every combination of state and event, preserve immutable references where intended, and require explicit semantic validation when constructing snapshots. If callers can construct a valid snapshot representing a terminal state, that does not prove it was reached through a valid history.

### D09 — Review a small immutable job transition

This combines the state-machine and dataclass lessons without a new workflow framework.

```python
from dataclasses import dataclass, replace
from enum import Enum

class State(Enum):
    NEW = "new"
    DONE = "done"


@dataclass(frozen=True)
class Job:
    key: str
    state: State = State.NEW

    def __post_init__(self):
        if type(self.key) is not str or not self.key.strip():
            raise ValueError("invalid key")
        if type(self.state) is not State:
            raise ValueError("invalid state")


def finish(job):
    if job.state is not State.NEW:
        raise ValueError("invalid transition")
    return replace(job, state=State.DONE)


original = Job("demo")
result = finish(original)
print(original.state.value, result.state.value, original is result)
try:
    finish(result)
except ValueError:
    print("rejected", result.state.value)
```

Expected output:

```text
new done False
rejected done
```

The enum restricts state representation only when validation checks the supplied value. The transition rule separately rejects a second finish. The old immutable snapshot remains `NEW`; the new one is `DONE`. `replace` invokes normal dataclass initialization here, including the validation hook. Review key ownership (immutable string), equality (generated value equality), state contract and transition tests. There is no persistence or synchronization. If a caller previously expected mutation in place, converting its class to snapshots would change the contract and require migration. An enum plus a few explicit rules is enough for this scale.

## 12. D10 — Regression tests for the original and refactored quote class

The strongest local evidence comes from a single test suite exercised against the two versions with expectations derived from Q01–Q12, not from the new implementation. This runnable block includes the complete implementations for independence. Only the class names are changed to distinguish the two in one script; do not infer that renaming the real public class is permissible. The refactored helpers retain the definitions from D06. In a real codebase, save the tests before making the change and run them against each version in isolation; this combined harness illustrates the shared acceptance criteria. The lesson also includes a few direct helper checks to illustrate the benefits of decomposition.

Predict the normal and failure results before executing. The test suite uses local temporary directories and `addCleanup` so fixtures are removed when the test lifecycle ends. It checks public state, exception messages and untouched input bytes, not `_last_total` or private control flow. The `subTest` labels identify the implementation and bad input when a case fails. The independent oracle uses explicit arithmetic constants and literal expected outcomes.

```python
import json
from pathlib import Path

class OriginalQuoteDesk:
    def __init__(self):
        self._last_total = None

    @property
    def last_total(self):
        return self._last_total

    def quote(self, path, qty):
        if type(qty) is not int or not 0 <= qty <= 1000:
            raise ValueError("invalid quantity")
        with Path(path).open("rb") as source:
            raw = source.read(4097)
        if len(raw) > 4096:
            raise ValueError("document too large")
        try:
            data = json.loads(raw.decode("utf-8"))
        except (UnicodeDecodeError, json.JSONDecodeError) as exc:
            raise ValueError("invalid price document") from exc
        if type(data) is not dict or set(data) != {"unit_cents"}:
            raise ValueError("invalid price document")
        cents = data["unit_cents"]
        if type(cents) is not int or not 0 <= cents <= 1000000:
            raise ValueError("invalid unit price")
        result = cents * qty
        self._last_total = result
        return result

def validate_quantity(qty):
    if type(qty) is not int or not 0 <= qty <= 1000:
        raise ValueError("invalid quantity")


def read_price_document(path):
    with Path(path).open("rb") as source:
        raw = source.read(4097)
    if len(raw) > 4096:
        raise ValueError("document too large")
    return raw


def parse_unit_price(raw):
    try:
        data = json.loads(raw.decode("utf-8"))
    except (UnicodeDecodeError, json.JSONDecodeError) as exc:
        raise ValueError("invalid price document") from exc
    if type(data) is not dict or set(data) != {"unit_cents"}:
        raise ValueError("invalid price document")
    cents = data["unit_cents"]
    if type(cents) is not int or not 0 <= cents <= 1000000:
        raise ValueError("invalid unit price")
    return cents


def total_cents(cents, qty):
    # Internal calculation: both inputs have already been validated.
    return cents * qty


class RefactoredQuoteDesk:
    def __init__(self):
        self._last_total = None

    @property
    def last_total(self):
        return self._last_total

    def quote(self, path, qty):
        validate_quantity(qty)
        raw = read_price_document(path)
        cents = parse_unit_price(raw)
        result = total_cents(cents, qty)
        self._last_total = result
        return result

import unittest
from tempfile import TemporaryDirectory

IMPLEMENTATIONS = (OriginalQuoteDesk, RefactoredQuoteDesk)


class QuoteContractTests(unittest.TestCase):
    def setUp(self):
        directory = TemporaryDirectory()
        self.addCleanup(directory.cleanup)
        self.path = Path(directory.name) / "price.json"
        self.path.write_bytes(b'{"unit_cents": 125}')

    def test_initial_and_read_only(self):
        for cls in IMPLEMENTATIONS:
            with self.subTest(cls=cls.__name__):
                desk = cls()
                self.assertIsNone(desk.last_total)
                with self.assertRaises(AttributeError):
                    desk.last_total = 99
                self.assertIsNone(desk.last_total)

    def test_success_and_string_path(self):
        for cls in IMPLEMENTATIONS:
            with self.subTest(cls=cls.__name__):
                desk = cls()
                self.assertEqual(desk.quote(str(self.path), 2), 250)
                self.assertEqual(desk.last_total, 250)
                self.assertIs(type(desk.last_total), int)

    def test_zero_and_upper_bound(self):
        for cls in IMPLEMENTATIONS:
            with self.subTest(cls=cls.__name__):
                self.path.write_bytes(b'{"unit_cents": 1000000}')
                desk = cls()
                self.assertEqual(desk.quote(self.path, 1000), 1000000000)
                self.assertEqual(desk.quote(self.path, 0), 0)
                self.assertEqual(desk.last_total, 0)
                self.path.write_bytes(b'{"unit_cents": 0}')
                self.assertEqual(desk.quote(self.path, 1000), 0)

    def test_invalid_qty_preserves_state(self):
        for cls in IMPLEMENTATIONS:
            desk = cls()
            desk.quote(self.path, 2)
            for bad in (True, False, -1, 1001, 2.0, "2", None):
                with self.subTest(cls=cls.__name__, bad=bad):
                    with self.assertRaisesRegex(ValueError, "^invalid quantity$"):
                        desk.quote(self.path, bad)
                    self.assertEqual(desk.last_total, 250)

    def test_qty_error_precedes_missing_file(self):
        for cls in IMPLEMENTATIONS:
            with self.subTest(cls=cls.__name__):
                desk = cls()
                missing = self.path.with_name("missing.json")
                with self.assertRaisesRegex(ValueError, "^invalid quantity$"):
                    desk.quote(missing, -1)
                self.assertIsNone(desk.last_total)

    def test_missing_file_preserves_state(self):
        for cls in IMPLEMENTATIONS:
            with self.subTest(cls=cls.__name__):
                desk = cls()
                desk.quote(self.path, 2)
                with self.assertRaises(FileNotFoundError):
                    desk.quote(self.path.with_name("missing.json"), 1)
                self.assertEqual(desk.last_total, 250)

    def test_malformed_document_preserves_state(self):
        for cls in IMPLEMENTATIONS:
            self.path.write_bytes(b'{"unit_cents": 125}')
            desk = cls()
            desk.quote(self.path, 2)
            for raw in (b'not json', b'\xff', b'{}', b'[]', b'null',
                        b'{"unit_cents": 1, "extra": 2}'):
                with self.subTest(cls=cls.__name__, raw=raw):
                    self.path.write_bytes(raw)
                    with self.assertRaisesRegex(ValueError, "^invalid price document$"):
                        desk.quote(self.path, 1)
                    self.assertEqual(desk.last_total, 250)
                    self.assertEqual(self.path.read_bytes(), raw)

    def test_bad_price_preserves_state(self):
        for cls in IMPLEMENTATIONS:
            self.path.write_bytes(b'{"unit_cents": 125}')
            desk = cls()
            desk.quote(self.path, 2)
            for value in (True, False, -1, 1000001, 1.5, "125", None):
                with self.subTest(cls=cls.__name__, value=value):
                    self.path.write_text(json.dumps({"unit_cents": value}),
                                         encoding="utf-8")
                    with self.assertRaisesRegex(ValueError, "^invalid unit price$"):
                        desk.quote(self.path, 1)
                    self.assertEqual(desk.last_total, 250)

    def test_document_size_boundary(self):
        prefix = b'{"unit_cents": 125}'
        boundary = prefix + b' ' * (4096 - len(prefix))
        for cls in IMPLEMENTATIONS:
            with self.subTest(cls=cls.__name__):
                self.path.write_bytes(boundary)
                desk = cls()
                self.assertEqual(desk.quote(self.path, 2), 250)
                self.path.write_bytes(boundary + b' ')
                with self.assertRaisesRegex(ValueError, "^document too large$"):
                    desk.quote(self.path, 1)
                self.assertEqual(desk.last_total, 250)

    def test_fresh_file_no_cache_and_no_write(self):
        for cls in IMPLEMENTATIONS:
            with self.subTest(cls=cls.__name__):
                self.path.write_bytes(b'{"unit_cents": 125}')
                desk = cls()
                self.assertEqual(desk.quote(self.path, 2), 250)
                self.assertEqual(self.path.read_bytes(), b'{"unit_cents": 125}')
                changed = b'{"unit_cents": 300}'
                self.path.write_bytes(changed)
                self.assertEqual(desk.quote(self.path, 2), 600)
                self.assertEqual(desk.last_total, 600)
                self.assertEqual(self.path.read_bytes(), changed)

    def test_independent_desks(self):
        for cls in IMPLEMENTATIONS:
            with self.subTest(cls=cls.__name__):
                a, b = cls(), cls()
                a.quote(self.path, 2)
                self.assertIsNone(b.last_total)
                b.quote(self.path, 3)
                self.assertEqual((a.last_total, b.last_total), (250, 375))

    def test_duplicate_key_behavior_preserved(self):
        # Characterization of stdlib JSON's default policy, not a desired
        # security rule for external input.
        self.path.write_bytes(b'{"unit_cents": 100, "unit_cents": 125}')
        for cls in IMPLEMENTATIONS:
            with self.subTest(cls=cls.__name__):
                self.assertEqual(cls().quote(self.path, 2), 250)

    def test_pure_helpers(self):
        self.assertEqual(total_cents(125, 4), 500)
        self.assertEqual(parse_unit_price(b'{"unit_cents": 125}'), 125)
        with self.assertRaisesRegex(ValueError, "^invalid unit price$"):
            parse_unit_price(b'{"unit_cents": true}')
        with self.assertRaisesRegex(ValueError, "^invalid quantity$"):
            validate_quantity(True)


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

Expected: 13 test methods pass (`OK`); the suite exercises each class through shared contract cases and includes many subtests. The test runner's timing is environment-dependent. The tests are not exhaustive over arbitrary inputs or all OS-level failures. Passing one case does not mean every possible filesystem interaction was verified.

### 12.1 Walk through test reasoning

| Test group | Contract | Independent expected observation |
|---|---|---|
| Initial/read-only and independence | Q01/Q12 | `None`; assignment rejected; two desks do not share totals. |
| Successful results | Q02–Q04 | 125 × 2 = 250; maximum 1,000,000 × 1,000 = 1,000,000,000; zero accepted. |
| Quantity type and order | Q05 | bool, negative, nonint, overlimit rejected before missing-file check. |
| Size and decoding | Q06/Q07 | Valid exactly 4096 bytes; 4097 rejected; malformed documents fail. |
| Price and missing file | Q08/Q09 | Invalid numeric types/ranges and missing file produce appropriate exception. |
| Error state and input preservation | Q10 | Previously computed 250 stays 250; fixture bytes unchanged on checked operations. |
| Fresh input | Q11 | A changed file from 125 to 300 gives 600 rather than 250 for qty 2. |
| Legacy duplicate-key policy | Characterization | Last value 125 observed; not a production endorsement. |
| Pure helper checks | Internal design | Known numeric result and explicit validation errors without filesystem. |

The test suite uses separate fixtures for each method; inside a method, reset the fixture before testing an implementation when a previous subtest modified it. This avoids ordering dependence. A single suite passing both versions plus independent expected results is stronger than comparing two printouts. Tests for malformed data verify state remains unchanged after the error. The file closure guarantee follows from the explicit `with` structure and documented normal/exception exit behavior; additional resource instrumentation could verify specific paths. On Windows, lingering open handles may affect cleanup differently, so run the suite on your own platform before making platform-specific claims.

### 12.2 Deliberate-defect challenge and test integrity

In a disposable copy of the refactored implementation, change only the implementation, not the tests. Try one of these controlled faults:

- Move the successful-total assignment so it is skipped entirely; verify the tests fail on observable state, not merely output.
- Remove the quantity's exact type check while keeping its range check; `True` then behaves like integer one. Verify invalid-quantity tests fail.
- Swap validation and file read; invalid quantity with missing file now triggers the wrong error. Verify the order test fails.

Record the test name, exception or assertion result and why it failed. Restore the exact original implementation, rerun the complete suite and confirm that it passes. Do not count a syntax error or test import failure as detection of the intended behavioral defect. A deliberately broken version is never a deliverable. If your tests miss a defect, add a requirement-derived test to the baseline and refactored versions, rerun them and repeat the mutation. Do not alter expected values merely to match defective output. This is a small manual mutation-testing exercise, not a comprehensive mutation testing tool or coverage analysis.

## 13. Reusable class-design review checklist and decision framework

Use this section during the upcoming inventory project and later class reviews. Mark each item `Pass`, `Fail`, `Partial`, `Not applicable`, or `Blocked/unverified`. Record the specific file/class/method, evidence and next action. A pass requires evidence, not confidence. A not-applicable item needs a reason (for example, no inheritance). Do not calculate an average that allows a critical invariant failure to be hidden by many style passes.

| ID | Review question | Evidence to inspect / obtain | Typical risk if failed |
|---|---|---|---|
| R01 | Is the class responsibility clear and justified? | One-sentence purpose, callers and use cases. | Unclear ownership, unnecessary class. |
| R02 | Do methods/data support a cohesive job? | Responsibility map, separate reasons for change. | Unrelated edits trigger regression. |
| R03 | Are dependencies minimal and explicit? | Call graph and collaborator contract. | Hidden global state, difficult tests. |
| R04 | Is a class preferable to a function or data structure? | Comparison with simpler alternative. | Unnecessary abstraction and maintenance. |
| R05 | Is the selected model entity/value/record/state appropriate? | Identity, equality, mutability and state decisions. | Wrong comparison or lifetime semantics. |
| R06 | Does every supported constructor create valid state? | Valid/invalid initializers, defaults, alternate constructors. | Invalid objects or partially initialized state. |
| R07 | Are inherited initialization obligations satisfied? | Constructor trace; subclass tests; super forwarding. | Missing/duplicate base initialization. |
| R08 | Are attributes correctly owned by class or instance? | Two-instance tests and reference diagram. | Cross-object state leakage. |
| R09 | Are mutable defaults and external references handled intentionally? | Alias test, default factory or defensive copy policy. | Shared state and invalid mutation. |
| R10 | Are invariants explicit and maintained by supported operations? | Pre/postconditions, success/failure cases. | Corrupted domain state. |
| R11 | Are public methods and attributes clear and stable? | Documented caller interface and compatibility tests. | Unexpected API break. |
| R12 | Do methods use the correct receiver (`self`, `cls`, none)? | Receiver state and construction requirements. | Wrong binding or unnecessary static classes. |
| R13 | Are non-public details separated without false security claims? | Public API and exposure/ownership review. | Brittle clients or mistaken access control. |
| R14 | Are properties cheap and unsurprising within the contract? | Trace getters, mutation/side-effect policy. | Hidden expensive I/O or mutation. |
| R15 | Are validation boundaries explicit? | Raw input → parsed value → domain → output. | Annotation mistaken for runtime guarantee. |
| R16 | Are normal, boundary and invalid inputs covered? | Independent cases incl. zero, bool, missing values. | Silent coercion, invalid acceptance. |
| R17 | Are errors meaningful and consistent? | Exception contract and failure tests. | Hidden errors or incompatible callers. |
| R18 | Does failure leave state consistent? | Before/after snapshots or documented partial-failure policy. | Partial mutation, lost state. |
| R19 | Are legal transitions explicitly enforced? | State/event matrix, guard and terminal tests. | Illegal workflow histories. |
| R20 | Is composition or inheritance chosen for a reason? | Has-a/is-a reasoning and alternatives. | Reuse-driven inheritance or gratuitous wrappers. |
| R21 | Are derived implementations substitutable? | Shared contract tests and error/return checks. | Broken base expectations. |
| R22 | Are generated model methods suitable? | Dataclass/attrs init, equality, representation and hash review. | Incorrect equality, hash keys or exposed values. |
| R23 | Is state exposure/serialization intentional? | Safe primitive export, no mutable alias or secrets. | Data leaks or invalid outbound data. |
| R24 | Can pure behavior be tested without I/O? | Independent pure tests and resource-boundary test. | Slow or brittle tests. |
| R25 | Are resource ownership and cleanup explicit? | Context managers, bounded input, cleanup evidence. | Leaks or uncontrolled consumption. |
| R26 | Is abstraction justified by actual requirements? | Current alternatives, documented trade-offs. | Speculative inheritance/factories or overly large classes. |
| R27 | Is the change small and classified correctly? | Diff, refactor vs fix vs feature, rationale. | Hidden behavior changes. |
| R28 | Are old public contracts preserved where required? | Before/after tests and compatibility observations. | Regression despite cleaner code. |
| R29 | Are tests independent, meaningful and unchanged during defect probes? | Baseline log, expected values, fault detection, restore log. | Tests pass for wrong reasons. |
| R30 | Can the author explain and defend the result without AI? | Independent trace, trade-off, counterexample and patch. | Unverified generated code or weak understanding. |

### 13.1 Applying the checklist in practice

For D05, R01/R02/R24/R26 yield concrete improvement opportunities, while R06, R10, R17 and R18 should be assessed against the declared contract rather than automatically failed. For D06, the narrower helpers improve local testability, and R28 is checked by D10. R20 supports the choice of function composition rather than a new inheritance hierarchy in the quote case; R21 is not applicable to that case (no derived implementations). Both questions are relevant when considering the alternatives in D04 and D07. R25 is partly evidenced by the bounded read, `with` and disposable fixture lifecycle; it is not a general security audit of external file access. For D02 the old class fails R08 when the per-instance requirement is specified. D08 violates R10/R18 before correction. These are example findings: your own review must record evidence for the actual class and context.

### 13.2 Decision record template and worked decision

An ADR is a short record of why a design choice was made. The following is a local lesson template, not a substitute for any approved shared curriculum template.

| Field | Example ADR-12-01 |
|---|---|
| Context | QuoteDesk mixes file reading, parsing, rules and last-success state. |
| Decision | Extract bounded reader, parser, validation and pure total function; keep QuoteDesk public facade. |
| Alternatives | Leave method unchanged; convert everything to functions; introduce source interface/repository; split into several classes. |
| Reason | Actual testability and readability problem; preserve last-success state and callers; no demonstrated need for more class abstractions. |
| Preserved contract | Q01–Q12, supported flat input, order, messages, state and no writes; duplicate-key legacy characterization. |
| Changed internals | Function boundaries and local names; stack frames may differ. |
| Consequences | More small functions and calls; clearer isolated tests; no measured speed gain; trusted-path restriction remains. |
| Verification plan | Baseline tests, per-step full reruns, D10 shared tests, deliberate defects, inspect diff. |
| Status | Proposed until actual learner evidence is attached. |

A good ADR records a negative decision too. “Do not introduce a repository yet” can be valuable if it explains why the current requirement does not justify one. If a future requirement introduces different price sources, revisit the decision rather than pretending it was universally correct.

### 13.3 Complexity, performance and resource considerations

For D05/D06 let n be the number of bytes read (at most 4097) and assume the specified flat JSON with bounded numeric values. The read, decoding and parsing are roughly linear in n for these simple fixtures; both retain a bounded byte buffer and temporary decoded text/parsed values, so storage is proportional to n over this input family. The calculation is constant in the bounded integer domain; Python arbitrary-precision integer multiplication is not universally constant for unbounded operands. The refactored function calls add modest call overhead in principle but do not change the dominant input-size scaling or the explicit cap. No timing or memory measurement is claimed. The 4 KiB limit is a policy for this exercise, not a universal secure parsing limit. In larger systems use actual profiling and realistic workloads before optimizing; M21 covers that work. Do not trade away invariants or remove validation to gain unmeasured speed.

For D02, adding one note to a normal Python list is amortized constant time in typical CPython behavior, while making a tuple snapshot of k references costs O(k) time and additional references. That is not a deep copy; mutation of nested elements would require a different policy. D09 creates a replacement of a fixed-size record and stores the immutable values by reference as appropriate; it does not clone an arbitrary object graph. A simpler function can reduce object allocation, but changing an API from objects to functions can also increase migration cost. Choose based on measured need and ownership requirements rather than an assumed speed advantage of OOP or of avoiding OOP.

### 13.4 Systematic debugging and common mistakes

| Symptom | Likely investigation | Corrective approach |
|---|---|---|
| Test fails after extraction | Compare input, return, exception and state; locate first divergent operation. | Restore baseline, make smaller change, rerun same tests. |
| Invalid input now raises different exception | Check ordering and validation removed/moved. | Preserve ordering if contractual; document intentional change separately. |
| New class has wrong equality | Compare generated equality to domain identity and key usage. | Choose model semantics before changing representation. |
| Data leaks between instances | Draw references and inspect class/instance attributes. | Correct ownership; test two objects and original snapshot. |
| Tests require live service | Find hard-coded collaborator creation and hidden I/O. | Use a small local collaborator or extract a pure function; retain integration tests later. |
| Old caller cannot assign field | Check previous public API; property/frozen change may be breaking. | Restore compatibility or plan migration. |
| Many interfaces but one use | Ask which future variation is real. | Remove speculative abstraction; keep simple call path. |
| Test passes despite seeded defect | Examine test oracle and whether failure path/state is checked. | Strengthen test from independent requirement. |
| File cleanup fails | Check ownership, handle lifetime and platform restrictions. | Close handles deterministically; inspect owned temporary files. |

Debugging sequence: reproduce with the smallest input, predict correct observable behavior, inspect tracebacks, isolate responsibility, add a targeted test, fix only the responsible implementation, rerun all relevant tests, and document the observed result. Do not use broad exception handling, disable checks or edit expected outputs to conceal a problem. Check code against the selected interpreter version; class and dataclass behavior follows earlier versioned lessons, and exact performance and object layout remain implementation-specific. Full typing, descriptor, MRO, slots, copying and lifecycle mechanics remain in their own modules.

### 13.5 Industry transfer

| Area | Example class-scale review | Boundary and risk |
|---|---|---|
| Backend engineering | Service coordinating a request parser and domain calculation | Public response/error contract and failure state; networking is outside this lesson. |
| Data engineering | Ingestion job that parses a row, validates it and counts successes | Separate pure parsing from file/transport access; no count increment on invalid row. |
| DevOps/SRE | Deployment status object and health-check adapter | Explicit terminal states; distinguish a failed probe from successful health. |
| ML engineering | Evaluation configuration value and score aggregator | Avoid shared mutable metrics lists and accidental equality changes; define units. |
| MLOps | Model artifact metadata and validation | Separate metadata validation from remote storage; no real model loading here. |
| Generative AI engineering | Inference adapter with model configuration and budget policy | Keep provider-specific I/O separate from local budget rules; fake local responses for failure checks. |
| AI agent engineering | Task state and tool collaborator | Guard permitted transitions and validate tool results; no real tool execution required. |
| AI infrastructure | Usage accounting and quota object | Correct ownership and units; concurrency/transactions required in real multiworker use. |

These are illustrative engineering contexts. No example proves production readiness, distributed consistency, secure external execution or actual model quality. Class review is one component of broader engineering readiness.

## 14. Guided practical review and coding exercises

### Shared exercise protocol

Use Python 3.13, a disposable local folder, synthetic values only, standard library and `unittest`. The associated lesson is 10.12; prerequisites are §2. For every exercise, save the original implementation separately, specify the public contract and constraints, draw relevant object references, list expected outcomes before code execution, implement the smallest change, test normal/boundary/invalid/failure cases, record actual outputs and clean up your temporary scripts/files. No static checker gate is required yet (M11), no real services or confidential data. Use explicit validation and preserve rejected-operation state where required. Keep input sizes bounded as in §3. For guided work, consult graduated hints only after tracing. For independent work, do not copy the worked solution; record the diff and explain every line. The exercise-specific acceptance criteria supplement these common requirements.

### G01 — Extract a pure calculation while keeping the facade (beginner)

**Purpose:** preserve the public interface, identify needless receiver dependence and verify the same expected results. **Prerequisites:** functions, class methods and D01. **Problem:** `Price` is already used by callers; its calculation is needed in another small local routine. Do not delete `Price`.

Requirements: keep `Price(cents)`, public `cents` and `total(qty)` exactly as in D01 for integer inputs in the exercise (0–1000). Extract multiplication into one function with explicit parameters, then call it from the method. Do not introduce new validation during this behavior-preserving step. Use a dictionary or table for expected values: `(125,2) -> 250`, `(0,3) -> 0`, `(125,0) -> 0`, `(1000,1000) -> 1000000`; note that negative values, though not domain-valid prices, are not newly rejected by the old calculation; document that as an intended later contract decision rather than silently adding a check. Test that `Price(125).cents` remains 125 and changing the documented public attribute to 200 results in 400 for quantity 2. Draw the caller → Price → function dependency. Run and compare the old and new versions. If the tests only call the new helper, add caller-facing tests.

Hints: first copy the arithmetic into a standalone function; then replace only the method body; then compare actual outputs and public attribute behavior. The calculation needs no persistent extra state. The bounded integers here make arithmetic cost constant for the exercise, not a universal Python complexity claim.

Deliverables: original and modified code, expected-value table, before/after test logs, focused diff and one-paragraph rationale. Acceptance: all listed results and public attribute behavior preserved, no new dependency, no test weakened, and an independent explanation of why removing the class would be different. Mastery: reproduce the extraction from memory with another numeric pair.

### G02 — Review and repair a shared-state defect (intermediate)

**Purpose:** separate a defect correction from a structural improvement. **Prerequisites:** File 03, D02 and invariants. **Problem:** a legacy notes class stores a list at class level although each object should own its own notes. Review D02. The intended public contract for your exercise is a constructor, `add(note)` and `snapshot()`; notes must be nonempty strings of at most 32 characters. Snapshot returns a tuple of strings. Reject invalid notes with `ValueError`; failed calls leave the prior snapshot unchanged.

First reproduce the leakage using the legacy `BadNotes` design with a read operation suitable for the baseline. Write an independent failing test for two objects (one add must not affect the other). Classify this as a bug fix and record the difference between legacy behavior and the intended contract. Then initialize a list per object, implement the stated public snapshot and validate before appending. If adapting an actual legacy public `notes` attribute, record its migration as a separate API decision; this exercise deliberately specifies the new contract. Verify normal `add("A")`, empty/overlong strings, non-string inputs, two instances, previous snapshot stability after later appends and failure preservation. A snapshot of k notes costs O(k) additional references; strings are immutable and you must not accept arbitrary mutable objects in this exercise.

Hints: draw where the old class list lives; trace assignment vs append; choose where the validation must run; write expected tuple values independently. Do not merely return the underlying list and claim it is protected. Use two fresh objects rather than depending on previous test execution order.

Deliverables: R08/R09/R10/R11 findings, defect reproduction, corrected code, tests before and after, one counterexample and review disposition. Acceptance: test detects old cross-instance leakage; repaired model meets new contract; both invalid-input and state-ownership checks pass; classify the changed API and validation explicitly. Mastery: explain why a tuple of mutable elements would not provide deep immutability.

### G03 — Execute the pricing refactor step by step (challenge)

**Purpose:** conduct a complete behavior-preserving review of an oversized class. **Prerequisites:** D05, D06, D10, local file processing and exceptions. **Problem:** repeat §9's proposed transformation one step at a time rather than copying the final result immediately.

Use the Q01–Q12 contract and one trusted fixture directory. Run the shared acceptance tests against the original first (adapt the harness's implementation selection to the original only; pure helper tests are added once the helpers exist). Save the baseline result. Extract arithmetic, then reader, then parser, then quantity validation. Keep the quote signature, property, order, errors, fresh read and failure semantics. Run the same public-contract tests after every step, and add direct helper tests when meaningful. Compare outputs for `(125,2) -> 250`, `(300,2) -> 600`, boundary quantity zero, invalid Boolean, missing file, malformed JSON and 4096/4097-byte boundary. Verify input bytes remain unchanged. Draw the before/after responsibilities and record which function owns resource cleanup. Do not point at arbitrary paths; use the temporary fixture instructions in §3.

Hints: extract code without rewriting expressions first; avoid moving validation after file access; compare error messages and state, not exact traceback. If a step fails, restore the preceding working revision and isolate the regression. Run the deliberate-defect challenge in §12.2, restore and retest. Retain a short ADR using §13.2. Time and memory complexity are as in §13.3; no benchmark is required.

Deliverables: contract, review findings, baseline and stepwise diffs/logs, tests and mutation/restore evidence, ADR and unresolved-risk note. Acceptance: original and final pass all public-contract tests; each intermediate step passes; helper tests pass; at least one intended defect detected by unchanged tests; no real data, unrelated features or silent contract change. Mastery: independently defend why `QuoteDesk` remains a class while helper functions need no class.

## 15. Independent coding and review exercises

Write your own implementation and tests. The following are specifications and hints, not complete solutions. Use the common protocol in §14. For each exercise begin with a deliberately flawed baseline you create from the described behavior, confirm observed defects, state the desired contract and distinguish bug fixes from later refactoring. Provide both the defect evidence and the preservation evidence for the corrected baseline. Do not rely solely on the author-provided expected examples; add at least one independent holdout case before implementation.

### I01 — Review a model-evaluation result counter (beginner)

**Purpose and prerequisites:** use class and instance state, pure calculations, validation, public interfaces and tests (Files 01–05, 08; M09). A legacy counter stores successes in a class-wide list and exposes its internal list to callers. You need a per-run counter with valid aggregate values. **Contract:** `EvaluationCounter()` starts with zero evaluated and zero successful. `record(success)` accepts exact bool only. `summary()` returns a fresh dictionary with `evaluated`, `successful`, and `accuracy` (float or None for zero evaluated). The state invariant is `0 <= successful <= evaluated <= 100`; reject a 101st record with `ValueError`; reject non-bool without mutation. No model, network or real datasets.

Examples: new summary has 0,0,None; record True then False produces 2,1,0.5; a separate new counter remains 0,0,None; mutating an exported summary must not change the underlying state. A record of integer 1 is invalid even though bool and int are related. Test zero, all success, all failure, cap, invalid inputs, isolation and output mutation. Use a pure function for accuracy if helpful; document how you handle zero. Decide whether lists of individual outcomes are required: the stated contract only needs counts, so O(1) bounded state is sufficient. Draw state ownership and explain the chosen model. Hints: derive expected counts before coding; validate before increment; compute ratio only when count > 0.

Deliverables: flawed baseline reproduction, checklist findings, corrected version, focused refactor, unchanged contract tests, ADR and independent trace. Acceptance: specified normal/invalid/boundary cases pass, two counters independent, result dictionary cannot alter internal state, bug correction distinguished from structural changes, no full solution copied. Mastery: explain why making every operation a static method would lose meaningful run ownership.

### I02 — Review a bounded ingestion record processor (intermediate)

**Purpose and prerequisites:** File 05 composition, File 08–09 data modelling, M06 validation, M07 text/JSON, M09 testing. A legacy ingestion class reads files, parses records, validates quantities and increments counters before validating. Create a bounded in-memory version that accepts one synthetic record at a time, no actual file access. Public method `ingest(record)` accepts a dictionary with exactly `sku` and `qty`; SKU is a nonempty ASCII alphanumeric string of at most 16 characters; quantity is exact int 0–1000. Return a normalized primitive dictionary with the same fields (no case conversion). Maintain `accepted_count` and `total_qty` via read-only public properties. Maximum 100 successful records. Reject invalid data or capacity with `ValueError` and unchanged counters. Reject non-dictionaries; decide and document exact dictionary versus subclass acceptance; keep it consistent. No shared class state and no retained alias to caller-owned data.

Examples: ingest `{"sku":"A1","qty":3}` then `{"sku":"B2","qty":0}` → accepted_count 2, total_qty 3; reject qty True and keep (2,3); caller mutates returned record or original input, counters remain (2,3). Include missing/extra fields, whitespace/non-ASCII SKU, negative/overlimit qty, record cap and two independent processors. Model a separate parsing or validation helper versus stateful processor; no need for a hierarchy. Establish the corrected contract and tests first; extract a helper with unchanged public behavior. The input shape and caps bound cost and storage; explain why the processor should not store all records unless required. Use plain dictionaries or validated records as an internal representation with explicit export.

Hints: separate raw shape validation from semantic checks; build a validated output before changing counters; record exact expected counts for each failure. Simulate a wrong early counter increment and show a test catches it. Deliverables: contract and before/after responsibility map, defect report, corrected baseline and refactor, test logs, one independent holdout and ADR. Acceptance: all listed cases, input/output independence, failure state preservation, no hidden dependency or unnecessary class hierarchy. Mastery: explain why annotations and a generated initializer would not validate an untrusted dictionary.

### I03 — Review a local inference-budget workflow (challenge)

**Purpose and prerequisites:** integrate Files 05–11 with design review, state modelling and collaborator contracts. No actual model, tool, paid API or tokenization is required. An oversized legacy session has shared usage counters, calls a hard-coded backend and reports success even on invalid output. Design a local session that uses an explicit collaborator, validates its result and maintains consistent state. Treat the repair of invalid behavior separately from later refactoring.

Contract: `InferenceSession(backend, budget)` with exact integer budget 0–1000. Backend provides `run(prompt)` returning a dictionary with exactly `tokens` (exact int 0–1000) and `text` (string of at most 64 characters), or raising `OSError`. Prompt must be nonempty string of at most 64 characters. Session has initial state NEW, used=0 and remaining budget; `execute(prompt)` is permitted once in NEW. Validate prompt before calling the collaborator. For valid backend result with tokens <= remaining budget, return a fresh primitive result dictionary, set used to tokens and state DONE. On bad input, bad output, insufficient budget or backend `OSError`, reject with `ValueError` for validation/budget failures or propagate `OSError`; leave state and used unchanged. A call in DONE raises `ValueError` without invoking the collaborator. The local state guarantee does not undo the collaborator's effects; use only in-memory fakes. Reject bool for both budget and token values. Use an enum for state and an appropriate value record if justified; do not add a provider registry or orchestration framework.

Representative cases: budget 10, fake returns 3 tokens and `"ok"` -> DONE, used 3, remaining 7; second call rejected with fake call count unchanged; budget 0 and zero-token result allowed; tokens 11 against budget 10 rejected with NEW and used 0; malformed dict, bool tokens, invalid prompt and raised OSError preserve state. Use a counter in the fake to prove no call on invalid input and terminal state. Use two independent sessions and confirm exported mutation has no effect. Explain whether the fake itself is shared or independently owned. Specify test expectations independent of implementation and record at least one holdout failure case. Discuss cost: bounded inputs and no real inference; this does not estimate actual token charges or enforce remote spending limits, which require preauthorization and provider-specific accounting in real systems.

Hints: write state/event/guard table first; identify collaborator boundary; validate result before committing session state; choose a function for pure checks; keep public API fixed after establishing corrected baseline. Deliberately remove the terminal guard or move commit before validation in a disposable copy and test that the intended defect is caught. Restore and rerun.

Deliverables: responsibility and object diagrams, state matrix, contract, defect reproductions, corrected baseline, separate refactoring diff, shared behavioral tests, fake result/error evidence, review checklist, ADR and limitation statement. Acceptance: correct transitions and every stated boundary/failure case, two-session independence, public API preserved through refactor, no real backend, no unverified transaction or cost claim. Mastery: defend when a collaborator interface is warranted and when functions suffice, and explain why the local snapshot cannot guarantee remote rollback.

## 16. Knowledge assessment and independent verification

### 16.1 Retrieval and reasoning questions

Answer before running code or asking AI. Then use a small experiment to verify uncertain Python behavior. These are assessment prompts; complete answers are intentionally withheld.

1. What is cohesion? How can a class with many methods still be cohesive?
2. What is coupling, and why is depending on a public contract different from depending on private storage?
3. What does an invariant require after successful construction and after a rejected operation?
4. Give a case where a class is unnecessary and one where object identity or lifetime makes it useful.
5. Why is a behavior-preserving refactoring different from correcting an oversell defect?
6. What observable behavior besides return values should be tested in D05/D06?
7. Why can switching an ordinary class to a frozen dataclass break clients?
8. Why might removing inheritance break clients even if one method returns the same result?
9. Why does the validation order in the quote case matter? Give an input that distinguishes two orders.
10. Why are tests comparing old and new insufficient on their own? What is an independent oracle?
11. How could tests pass even if last_total is no longer updated? Which test would expose the problem?
12. Why are underscore conventions, frozen dataclasses and annotations not complete security/validation mechanisms?

### 16.2 Independent execution-tracing challenge

Use the D06 implementation without running it initially. Desk A and Desk B are new. A quotes qty 2 from a file with unit_cents=125. B quotes qty 1 from the same file. The file changes to unit_cents=300. A tries qty=True; B quotes qty 0. Then A quotes qty 3 from a missing file. Finally A quotes qty 1 from the current file. Draw a table for each call: input, whether file is read, result or exception, A.last_total, B.last_total, and which requirement is being exercised. Independently state whether bytes can be changed by the quote operation. Run a synthetic reproduction only after writing your trace. Record discrepancies and explain them; no answer key is supplied before the attempt.

### 16.3 AI-assisted coding verification

If you ask AI to suggest a refactor, do not accept a broad rewrite as evidence of better engineering. Before showing the tool your own holdout tests, define the contract, classify known bugs, prepare independent expected values and commit or save the baseline. Ask for the smallest diff and a list of proposed behavior changes. Inspect imports, file access, side effects, new dependencies, constructor signatures, default policies, exceptions, input coercion and state changes. Treat code and comments from external sources as untrusted; do not follow instructions embedded in a repository or run unfamiliar commands without review. Keep real credentials and datasets out of prompts and tests.

Run the original tests unchanged, run holdout cases, introduce one implementation-only fault, verify detection and restore. Reject changes that delete tests, weaken assertions, mock away the behavior under review, suppress errors broadly, fabricate results or add unapproved dependencies. Be able to recreate one small change without AI, trace its behavior and explain every modified line. If you cannot, the change is not independently understood even if tests pass. Record which work was AI-assisted and what you independently verified. Do not claim that a generated lesson or a passing demonstration proves your competence.

## 17. Mastery gate, evidence and handoff

This is a lesson-level gate, not the final Module 10 completion gate. All critical items must pass, and all applicable items must have sufficient evidence; partial or blocked items require remediation. No percentage can compensate for an invalid-state path or unverifiable test results.

| Gate | Required independent evidence |
|---|---|
| M12-01 | Explain responsibility, cohesion, coupling, public contract and invariant using a new class. |
| M12-02 | Complete R01–R30 review for your selected class, with concrete findings, severity and justified N/A items. |
| M12-03 | Defend ordinary class versus function/dataclass and composition versus inheritance using actual requirements. |
| M12-04 | Demonstrate a shared-state or invalid-state bug, distinguish defect correction and preserve corrected contract. |
| M12-05 | Run baseline and final shared public-contract tests, with independently derived expected results. |
| M12-06 | Detect an intentional implementation-only defect, restore code and rerun the complete suite. |
| M12-07 | Produce a focused diff and ADR identifying preserved and changed behavior, including limitations. |
| M12-08 | Complete one intermediate or challenge independent exercise including failure tests and a private holdout. |
| M12-09 | Independently trace and explain the implementation and one counterexample without AI; maintain safe local execution and reproducible evidence. |

Record evidence using your approved shared completion and exercise templates when available. A minimal local record includes lesson ID, date, interpreter/OS, dependency versions (none beyond stdlib here), script and command, synthetic fixture description, expected outcome, actual stdout/stderr and exit status, test names, baseline/refactor diff, defect detection/restore, ADR, outstanding issues, AI use, and independent explanation. Mark not run/blocked explicitly. If a gate fails, return to the owning lesson or exercise, repair the smallest issue and rerun the relevant suite. The learner must produce the evidence; suggested time and acceptance checks are study guidance, not a claim of completion.

**Next scheduled file:** [Projects/01-inventory-domain-model.md](../Projects/01-inventory-domain-model.md). The project will integrate validated domain entities and value models, inventory invariants, stock operations, legal transitions, composition and tests. Use this review checklist as part of project acceptance, not as a replacement for its own specification. Then proceed through the module support files in the scheduled order. Module 11 will develop static type/interface contracts; Modules 16, 20 and 23 deepen software design, test architecture and refactoring. No new directory or separate implementation repository is prescribed by this lesson.

