# Integrated Practical Project — Inventory Domain Model

> Build a small, correct inventory domain in Python. Your deliverable is an independently implemented and verified model, not a copied tutorial solution.

| Curriculum identity | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C03-Object-Oriented and Advanced Python Programming/` |
| Module | `10-Object-Oriented-Programming-and-Data-Modelling/` |
| Directory | `Projects/` |
| File | `01-inventory-domain-model.md` |
| Position | Category 13/69; module 13/18 |
| Baseline | Python 3.13, standard library |
| Difficulty | Integrated beginner-to-intermediate OOP project with independent design challenge |
| Suggested effort | 8–12 focused hours, plus remediation as needed (planning estimate, not a deadline) |

## 1. Project overview and problem statement

A small synthetic inventory contains products identified by stock keeping units (SKUs). A customer workflow must be able to reserve units, release a reservation when an order is cancelled, and fulfill an existing reservation. Staff may receive more units. Different products must not accidentally share quantities or reservations. An incorrect request must not corrupt the existing inventory.

The business problem is not printing a list of products. It is keeping the meaning of that list correct while operations change its state. Consider five units of `A-1`: reserving three leaves five physically on hand, three held and two available. Another request for three must fail. Releasing the first reservation restores five available without manufacturing any stock. Fulfilling it instead removes three physical units, leaving two. A dictionary of arbitrary values does not itself enforce any of these facts.

You will translate those requirements into explicit domain models and methods, then demonstrate correctness with independent tests. A **domain model** represents the business concepts and rules in code; a **domain operation** is an action with business meaning. A **contract** describes inputs, outputs and failure behavior observable by callers. An **invariant** is a condition that must hold in every valid state exposed by your API.

This is a local, single-process, synchronous model. It is not a CLI application, database, warehouse management system, e-commerce service, distributed workflow or production-ready inventory platform. There are no customer accounts, payments, prices, permissions, multiple warehouses, network operations, persistence, external APIs or AI calls. Do not introduce them to make the project appear more advanced.

### Learning outcomes

By completing the project and the independent defense, you should be able to derive objects from requirements, choose between a class and a function, separate domain identity from value equality, use immutable identifiers as dictionary keys, own mutable state explicitly, protect invariants through public methods, compose a service with a repository, model transitions using `Enum`, validate inputs before modifying state, and verify success and failure contracts without relying on implementation details. You will compare a manual class to a dataclass, justify optional dependency choices, review and refactor an implementation, and produce reproducible evidence.

These are intended outcomes, not a statement that you have already achieved them.

### Where this transfers to engineering

| Context | Transfer from this project |
|---|---|
| Backend and software engineering | Order reservations, stable entity identifiers, application services and explicit errors |
| Data engineering | Dataset/batch identifiers, valid record models, bounded state and rejected-record policy |
| DevOps and platform engineering | Local resource allocations, release policies, safe configuration modelling |
| ML engineering and MLOps | Experiment IDs, job state and allocation invariants, distinct immutable configuration and mutable runtime state |
| Generative AI and agent systems | Request lifecycle, local inference-budget reservations, rejecting invalid transitions |
| AI infrastructure | Distinguishing provisioned, reserved and available capacity; this exercise does not implement actual schedulers or concurrency controls |

## 2. Prerequisites and curriculum connections

Complete the relevant concepts in C01 M02–M05 (objects, mutability, control flow, functions and dictionary processing), C02 M06 (exceptions and validation), and the basic environment and unit-testing parts of M08/M09. M08/M09 may be learned just in time as specified in the category roadmap; complete their own gates separately. Familiarity with local files, terminals, interpreter selection and basic process memory from Computer Fundamentals is assumed, not advanced runtime engineering. Complete the twelve Module 10 topic lessons before the independent implementation.

| Lesson | How you will use it |
|---|---|
| [10.01 Classes and objects](../SC01-Classes-Objects-Attributes-and-Methods/01-classes-and-objects-from-first-principles.md) | Distinct products, stock instances and object references |
| [10.02 Instance methods and initialization](../SC01-Classes-Objects-Attributes-and-Methods/02-self-instance-methods-and-init-from-first-principles.md) | Required initialization; operations with `self` |
| [10.03 Class and instance attributes](../SC01-Classes-Objects-Attributes-and-Methods/03-class-and-instance-attributes.md) | Detect shared mutable dictionaries and per-instance leakage |
| [10.04 Class/static methods](../SC01-Classes-Objects-Attributes-and-Methods/04-classmethod-staticmethod-and-alternative-constructors.md) | Explicit SKU parsing with a class method; compare ordinary validators |
| [10.05 Encapsulation and composition](../SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/05-encapsulation-abstraction-and-composition.md) | Controlled state transitions; repository/service composition |
| [10.06 Inheritance and polymorphism](../SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/06-inheritance-and-polymorphism.md) | Avoid artificial product hierarchies; justify meaningful substitutability |
| [10.07 Constructor chaining](../SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/07-inheritance-and-super-constructor-chaining.md) | Domain error inheritance, inherited initialization; no unnecessary override |
| [10.08 Dataclasses](../SC03-Dataclasses-Enums-and-State-Modelling/08-dataclasses-and-data-models.md) | Product, SKU, reservation and snapshot values |
| [10.09 Default factories and frozen models](../SC03-Dataclasses-Enums-and-State-Modelling/09-dataclass-default-factory-frozen-models-and-validation-boundaries.md) | Fresh maps, immutable records, validation at construction |
| [10.10 Advanced dataclasses and attrs](../SC03-Dataclasses-Enums-and-State-Modelling/10-advanced-dataclasses-and-attrs.md) | Exclude internal maps from repr; evaluate dependency trade-offs |
| [10.11 Enums and state machines](../SC03-Dataclasses-Enums-and-State-Modelling/11-enums-and-state-machines.md) | Explicit reservation lifecycle and guards |
| [10.12 Review and refactoring](../SC04-Class-Design-Review-and-Refactoring/12-class-design-review-and-refactoring-checklist.md) | R01–R30 checklist, regression tests and ADR |

### Admission diagnostic (do this before starting)

Without AI assistance, complete the following on paper and in a fresh Python file. Do not merely state that you remember the answer.

| ID | Task | Evidence required | Remediation |
|---|---|---|---|
| PRE-01 | Create two instances with independent lists; alias one instance and mutate it | Predict and then show which references observe the change | M02 and 10.01–03 |
| PRE-02 | Write a function rejecting a negative number, `True` and a string where an exact nonnegative integer is required | A successful zero case and three rejected cases | M04, M06, 10.05 |
| PRE-03 | Create a frozen value with only a text field; use two equal values as dictionary keys | Demonstrate lookup by a distinct equal key and failed ordinary assignment | 10.08–09 |
| PRE-04 | Draw four states and a three-event transition matrix | Identify a forbidden event at a terminal state | 10.11 |
| PRE-05 | Write a test for a failed state change with a before/after observation | Test first passes on correct behavior and fails when deliberately broken | M09, 10.12 |
| PRE-06 | Explain a class that is unnecessary for a pure calculation and a case where composition helps | Short reason and a diagram | 10.05–07, 10.12 |

If a diagnostic fails, revisit its owner and rerun it before proceeding. Record Python version, expected and actual outcomes, and remediation in your evidence. A working example from an earlier lesson is not proof that you can independently build the project.

## 3. Environment, tools and boundaries

Use a supported Python 3.13 patch release, with CPython as the reference interpreter. The language-level design does not require CPython internals. A basic editor, terminal and local Git repository (recommended for evidence) are sufficient. Required imports are from the standard library: `dataclasses`, `enum`, `unittest`, and ordinary Python collections and functions. `attrs` is an optional comparative activity only; neither pytest nor a static checker is required. Type annotations describe intent, not validation; complete formal typing is owned by Module 11.

Use a new workspace that you own and can discard. Do not place experimental files in system directories or overwrite previous lessons. Verify the current directory and interpreter first. From the new project workspace, run:

```bash
python --version
python -m venv .venv
```

Use the environment's interpreter consistently. On Linux/macOS, the executable is `./.venv/bin/python`; on Windows it is `.venv\Scripts\python.exe` (PowerShell: `& .\.venv\Scripts\python.exe`). If you choose to activate the environment, use the shell-specific activation procedure already taught in M08. Check `python --version` after activation. Some systems use `python3` or `py -3.13` to create the environment; confirm it selects the intended interpreter. Do not change security policies just to activate a virtual environment. The project requires no package downloads once Python is installed.

All operations are local and bounded; use synthetic data only. Suggested limits for a teaching run: no more than 100 SKUs, 100 reservation records per SKU, 10,000 physical units per SKU, and bounded test loops. These are project policy choices, not Python limits. The core tests should be small; stop and investigate if an ordinary test run hangs or takes more than roughly 60 seconds on your machine. This is a troubleshooting threshold, not a performance guarantee. Do not launch unbounded loops or background workers. No GPU, paid API, database or cloud account is necessary.

## 4. Business vocabulary and requirements

| Term | Meaning in this project |
|---|---|
| SKU | Canonical business identifier of a product, not Python object identity |
| Product | Immutable product description containing SKU and name |
| Stock | Mutable aggregate for one SKU; owns its physical quantity and reservations |
| On-hand (`total`) | Current physical units, including units currently reserved |
| Reserved (`reserved`) | Sum of quantities in reservations whose state is RESERVED |
| Available (`available`) | On-hand units minus reserved units |
| Reservation | Identified intent to allocate stock, with quantity and lifecycle |
| Fulfillment | Complete the reservation by removing its held quantity from physical stock |
| Release | Cancel a reservation; if it held units, make those units available again |
| Snapshot | Immutable observation of a SKU's current state, safe to retain for before/after comparison |
| Repository | In-memory collection of stock aggregates indexed by canonical SKU |
| Service | Application-facing component that normalizes raw inputs and coordinates repository and domain operations |

An **aggregate** here simply means the object that owns related state and enforces its joint consistency. It does not require a framework or advanced domain-driven design.

### 4.1 Functional requirements

| ID | Requirement |
|---|---|
| FR-01 | Create a product with a valid SKU/name and initial quantity (zero permitted). |
| FR-02 | Normalize raw SKU at the service boundary; reject invalid raw input and duplicate canonical SKU. |
| FR-03 | Look up existing products; reject unknown SKU without silently creating it. |
| FR-04 | Receive a positive number of units, keeping reservations unchanged and respecting capacity. |
| FR-05 | Open a NEW reservation with an ID unique within a SKU. Opening holds no units. |
| FR-06 | Reserve a positive quantity against a NEW reservation if enough units are available. |
| FR-07 | Release a NEW or RESERVED reservation; cancel the intent and free any held units. |
| FR-08 | Fulfill a RESERVED reservation in full; reduce on-hand stock by its held units. |
| FR-09 | Reject all further reservation events on terminal reservations; preserve their IDs. |
| FR-10 | Return immutable snapshots and isolate state between distinct SKUs and distinct repositories. |
| FR-11 | Reject invalid inputs, oversell, duplicate IDs, unknown lookups and illegal events with meaningful errors, leaving state unchanged. |
| FR-12 | Retain terminal reservation records for the lifetime of the in-memory repository; enforce documented size limits. |

### 4.2 Non-functional requirements

Correctness comes first: every successful operation must maintain all stock and lifecycle invariants. Every documented business rejection must preserve existing public state, including the reservation history and insertion order. Deterministic results and errors make independent tests reproducible. The same test suite must run without network or external services. Keep responsibilities small and clear, use meaningful names, and avoid logging or printing from domain operations. Include public docstrings specifying inputs, outcomes and errors, plus a brief explanation of state ownership. No arbitrary direct mutation of internal state through the supported API. Tests must target public behavior rather than private dictionaries. Do not claim latency, memory, security, persistence or concurrency guarantees that have not been established.

### 4.3 Scope assumptions and choices

One aggregate per product, no SKU renaming, no product deletion, no partial fulfillment or partial release, no repeated reserve, no cancellation after fulfillment, no returns or expiration, no multi-SKU transaction. Reservation IDs are local to one SKU; the same ID may occur under another SKU. Retain terminal records to prevent accidental reuse. The same repository intentionally supplied to two services is shared; separately created repositories populated through the service are independent. Direct repository insertion is a trusted ownership-transfer operation (see §6.2); it must not be used to share a live aggregate across repositories. No concurrency, durability, automatic rollback of arbitrary exceptions or recovery after process termination is promised. A future system might choose idempotent requests, but this project rejects repeated terminal events explicitly.

## 5. Domain data contracts

### 5.1 Canonical SKU and product

Implement a frozen dataclass `SKU` with one field `value: str`. Its direct constructor accepts only a canonical value: exact `str`, length 1–32, uppercase ASCII `A–Z`, digits `0–9`, hyphens; first character must be a letter or digit. No implicit conversion of arbitrary objects. Two equal canonical SKUs must compare equal and support dictionary lookup. A SKU must not change after it becomes a dictionary key. Use generated equality/hash for its immutable string field; no custom hash, `unsafe_hash`, or object-address keys.

Implement `SKU.from_text(raw)` as a class method: require an exact string, length 1–64 before normalization, ASCII only; strip ASCII space (`' '`) from the two ends, uppercase, and pass the result through the canonical constructor. Reject tabs, line breaks, Unicode, internal spaces, empty strings and invalid punctuation. For example `" a-1 "` becomes `A-1`, and `"a-1"` refers to the same product. ASCII validation before uppercasing avoids accidentally accepting transformations from non-ASCII characters. The raw bound is deliberate; do not trim an arbitrarily huge input first.

`Product` is a frozen dataclass with `sku: SKU` and `name: str`. Accept an exact SKU object and an exact string name of 1–80 printable ASCII characters (code points 32–126), with no leading/trailing spaces. A name must not be blank. The public product constructor validates these rules. Do not expose a rename method. Two Product values with the same SKU but different names compare unequal under ordinary generated value equality; repository uniqueness still depends solely on SKU. Explain why this distinction matters.

### 5.2 Quantities and IDs

All quantities must be exact `int` values (`type(value) is int`); reject `True`, `False`, floats, strings, `None` and other types. Do not silently coerce them using `int()`. Initial quantity is in 0..10,000; adjustments for receive/reserve are in 1..10,000. A receive that would make the aggregate exceed 10,000 is a capacity failure. An otherwise valid reserve quantity greater than available is an insufficient-stock failure. A negative or zero adjustment is invalid input. Integers outside an adjustment's allowed input range are invalid input, rather than a capacity error. Test these distinctions.

Reservation ID is an exact, canonical string with the same alphabet and 1–32 length/first-character rule as a canonical SKU. Unlike the raw SKU input, IDs are not normalized: `r-1` and ` R-1 ` are invalid. This avoids hidden equivalence rules. IDs must be unique within one stock aggregate, including terminal records. `R-1` can be used for both `A-1` and `B-1` independently.

### 5.3 Reservation values

Use a plain `Enum` named `ReservationState` with explicit distinct string values `new`, `reserved`, `fulfilled`, `cancelled`, with members NEW, RESERVED, FULFILLED, CANCELLED. Use enum members inside the domain, not raw strings, and never infer legal transition order from numeric or lexical ordering. No enum value changes after definition.

Use a frozen dataclass `Reservation` with `reservation_id: str`, `quantity: int`, `state: ReservationState`. Constructor validation enforces the following valid record shapes:

| State | Quantity meaning and constraint |
|---|---|
| NEW | Exactly 0, no hold yet |
| RESERVED | Positive, no greater than 10,000; actively held |
| FULFILLED | Positive historical fulfilled amount, no active hold |
| CANCELLED | Zero for cancellation from NEW, or positive historical released amount; no active hold |

Validate the enum member's exact type and ID, and the quantity range/type. Replace an immutable record with a newly validated record when changing state; use `dataclasses.replace()` or construct explicitly. Do not call a new record a legal transition solely because its fields are valid. Transition legality depends on the previous state and requested operation. Never accept externally assembled `Reservation` objects into a stock aggregate; the aggregate creates its own records.

### 5.4 Observation model

`StockSnapshot` is a frozen dataclass with `product: Product`, `total: int`, and `reservations: tuple[Reservation, ...]`. It has read-only computed `reserved` and `available` properties. `reserved` sums RESERVED records only; `available = total - reserved`. Preserve reservation insertion order in the tuple. Snapshots are output views built by the aggregate; they are not a public write/import format. Require the aggregate to emit only valid snapshots; arbitrary caller-created snapshots are not consumed by the domain. If you validate the snapshot constructor as an extension, document that choice separately. The view contains only immutable-by-design values under the supported API. Never return a live dict or a mutable reservation record. An old snapshot must remain unchanged after later stock changes. `frozen=True` is shallow and not a security boundary; the nested product, SKU, reservation and tuple are deliberately immutable under ordinary use.

### 5.5 Sample valid and invalid data

| Input | Expected treatment |
|---|---|
| `SKU.from_text(' a-1 ')` | Canonical `SKU('A-1')` |
| `SKU('a-1')` | `InvalidInputError` |
| `SKU.from_text('ß')` | `InvalidInputError` before uppercasing |
| `Product(SKU('A-1'), 'Widget')` | Valid description |
| `Product(SKU('A-1'), ' ')` | `InvalidInputError` |
| Initial quantity `0` | Valid |
| Initial quantity `True` | `InvalidInputError` |
| Receive quantity `0` | `InvalidInputError` |
| `Reservation('R-1', 0, ReservationState.NEW)` | Valid |
| `Reservation('R-1', 1, ReservationState.NEW)` | `InvalidInputError` |
| `Reservation('R-1', 2, 'reserved')` | `InvalidInputError` |

## 6. Architecture and object relationships

### 6.1 Proposed component structure

```text
Caller (local test or example)
   |
   v
InventoryService ---- has-a ----> InventoryRepository
   |                                  |
   | normalizes raw SKU               | owns dictionary SKU -> Stock
   | coordinates operations           v
   +-------------------------------> Stock (one aggregate per SKU)
                                      |-- Product --> SKU
                                      |-- _total: int
                                      |-- _reservations: dict[id, Reservation]
                                      |       Reservation --> ReservationState
                                      +-- snapshot() --> StockSnapshot
                                               (Product + total + tuple of records)

validation functions and domain exceptions are reusable by these components.
There is no file I/O, network, database, CLI or global singleton in the domain.
```

The service uses the repository through ordinary method calls. The repository manages uniqueness and lookup; it does not implement reservation arithmetic. Stock owns quantities, records and transition rules; it does not look up unrelated SKUs. Product does not need to know about reservations. SKU is a value object, not an entity manager. A validator that transforms a primitive and needs no identity is a function, not a stateful class. Composition is sufficient; no base class for unrelated products or a hierarchy for every event. Custom exception subclasses and `Enum` are meaningful inherited behavior. `super()` is not required when there is no overriding initializer.

### 6.2 Responsibilities and design choices

| Component | Model choice | Responsibility and rationale |
|---|---|---|
| `SKU` | Frozen dataclass | Value equality, stable hashable identifier; class method at parsing boundary |
| `Product` | Frozen dataclass | Stable immutable description; no stock operations |
| `ReservationState` | Enum | Closed lifecycle vocabulary; no automatic transitions |
| `Reservation` | Frozen dataclass | Validated immutable historical/current record |
| `StockSnapshot` | Frozen dataclass | Read-only observation; computed quantities, not a live internal reference |
| `Stock` | Ordinary class | Owns changing quantities and reservation dictionary; explicit methods/initialization, identity semantics |
| `InventoryRepository` | Dataclass with `eq=False` | Owns a fresh internal dictionary per repository via `field(default_factory=dict, init=False, repr=False)`; no value equality for mutable collection |
| `InventoryService` | Ordinary class | Receives repository as required initializer argument and delegates domain actions |
| Validators | Module-level functions | Deterministic reusable validation without pointless object state |
| Domain errors | Subclasses of `InventoryError` | Caller-visible failure categories; no need to override initialization |

The repository dataclass is a deliberate small exercise in default-factory ownership, not a claim that repositories should generally be dataclasses. A manual class with an explicit initializer would be equally reasonable if the same behavior is retained; compare both in your ADR. The `init=False` field prevents callers from injecting a map through the generated initializer. `repr=False` avoids dumping the entire repository; it does not secure the field. Keep all live `Stock` objects inside the trusted domain layer. `add(stock)` accepts a fresh, unowned aggregate: the trusted caller transfers ownership and must not insert the same object in another repository or retain an independent mutation path. This precondition is a caller obligation, not an enforced cross-repository ownership registry. The service always constructs a fresh Stock when adding a product. The repository's `get` method returns the live object to its collaborator; the application-facing service only returns snapshots. This is an architectural convention, not access control against malicious Python code.

### 6.3 Ownership diagram

```text
repo_A._items                         repo_B._items
  SKU('A-1') -> Stock A                 SKU('A-1') -> Stock C
                 _total = 5                            _total = 1
                 _reservations -> dict A               _reservations -> dict C
  SKU('B-1') -> Stock B
                 _total = 2
                 _reservations -> dict B

service_A -> repo_A     service_alias -> repo_A (intentional sharing)
service_B -> repo_B     (no sharing with repo_A)

old_snapshot_A -> immutable tuple of old Reservation records
new_snapshot_A -> immutable tuple of current Reservation records
```

A new repository and every new Stock must have independent dictionaries. Ownership is still a separate contract: placing the same Stock reference in two repositories would alias the aggregate even if their dictionaries were independent; the service never does this. Sharing immutable SKU and Product values is harmless within the supported API. In a reservation transition the aggregate replaces the dictionary entry, not the old immutable record. Old snapshots may reference the old record and remain stable. They do not require deep copying all immutable values. Explain which references are shared, why that is safe and why returning a live dictionary would not be safe.

## 7. State machine and numerical invariants

### 7.1 State transitions

```text
                 reserve(n), 0 < n <= available
    NEW ------------------------------------------------> RESERVED
     |                                                      |    |
     | release (no stock held)                              |    | fulfill
     |                                                      |    v
     |                                              release |  FULFILLED [terminal]
     |                                                      v
     +-------------------------------------------------> CANCELLED [terminal]
```

`open_reservation` creates a NEW record; it is not an event on an existing record. `receive` changes physical stock and does not change any reservation state. `release` means cancellation of the entire reservation, including cancelling a NEW intent without changing stock. `fulfill` is allowed only from RESERVED. Both terminal states reject all three reservation events, even if a retry repeats the same inputs. The following matrix is the source of expected outcomes, independent of the implementation.

| Current state | reserve(n) | release() | fulfill() |
|---|---|---|---|
| NEW | RESERVED if guard succeeds | CANCELLED, quantity 0 | InvalidTransitionError |
| RESERVED | InvalidTransitionError | CANCELLED, retain historical quantity | FULFILLED, retain historical quantity |
| FULFILLED | InvalidTransitionError | InvalidTransitionError | InvalidTransitionError |
| CANCELLED | InvalidTransitionError | InvalidTransitionError | InvalidTransitionError |

There are 12 state/event combinations, 4 potentially permitted edges and 8 rejected combinations when IDs and quantities are otherwise valid. A permitted reserve edge can still fail the available-stock guard. No arbitrary public `set_state` or `set_quantity` exists. The previous lesson's single-lot SOLD model used fixed initial capacity; here FULFILLED refers to an individual reservation, and `total` is **current** on-hand inventory, which can increase or decrease. The aggregate supports several concurrent-in-business-intent reservations but executes operations sequentially, not with concurrent Python workers.

### 7.2 Invariants

Let `T = total`, `R = sum(q for each RESERVED record)`, `A = T - R`.

- Exact integer quantities with `0 <= R <= T <= 10_000` and `A >= 0`.
- `T = R + A`; no negative stock and no oversell.
- Every reservation ID in the dictionary equals the record's ID; IDs are unique within the SKU.
- Every record obeys its state/quantity shape and is immutable under ordinary access.
- Each aggregate belongs to one stable SKU; repository key equals its product's SKU.
- A terminal reservation's state and recorded quantity never change through the API.
- At most 100 distinct SKUs in a repository and at most 100 reservation records per SKU.

A useful history equation for any trace beginning with initial `T0` is `T = T0 + sum(successful receive quantities) - sum(successful fulfillment quantities)`. Reserves and releases do not affect physical stock. It is an independent test oracle, not an additional mutable total to store. No quantity ever needs floating-point arithmetic.

### 7.3 Derive each operation

| Operation | Preconditions | T after | R after | A after |
|---|---|---:|---:|---:|
| Open | New ID, room for record | T | R | A |
| Receive n | n positive, T+n <= limit | T+n | R | A+n |
| Reserve n | NEW, n positive, n <= A | T | R+n | A-n |
| Release NEW | NEW | T | R | A |
| Release RESERVED | RESERVED with held q | T | R-q | A+q |
| Fulfill | RESERVED with held q | T-q | R-q | A |
| Rejection | Any documented invalid request | T | R | A |

Reason through each row. For fulfillment, since `q <= R <= T`, subtracting q from both T and R preserves `R <= T`. Release decreases R and leaves T unchanged. Reserve's guard ensures `R+n <= T`. Receiving increases T within the bound. Thus each allowed operation preserves the arithmetic invariant if it starts from a valid state. You must additionally check record-state consistency and ownership; arithmetic alone cannot prove those properties.

### 7.4 Validate before committing

Use a simple check-then-commit design. Normalize and validate input, resolve the target, check the current state and business guard, construct any replacement record, then mutate the minimum necessary owned state. For fulfillment, compute the new total and replacement record first, then commit the two changes under the single-threaded assumption. No expected domain error may be raised after the first mutation. Do not describe this as transactional atomicity: unexpected interpreter failures or unsynchronized concurrent calls are outside the guarantee. For rejected operations, test full before/after snapshots, not only total. Do not use `assert` for rejecting external data; optimized execution can omit assertions. Use explicit exceptions.

## 8. Interface contracts and error policy

These are required public method names and behaviors for this specification. The table uses type annotations as contract notation. Implementations should add basic annotations/docstrings, but static checker execution is not a requirement here. Do not change the acceptance contract silently; optional variants must be implemented separately after core acceptance.

### 8.1 Application-facing interface

All successful `InventoryService` operations below return a `StockSnapshot`. No operation prints or reads a file. `InventoryService(repository)` requires an `InventoryRepository` supplied by the caller. The repository is an explicitly trusted collaborator, not raw untrusted input.

| Method (excluding self) | Behavior |
|---|---|
| `add_product(raw_sku: str, name: str, initial_quantity: int = 0)` | Normalize SKU, validate Product and Stock, insert unique aggregate and return initial snapshot. |
| `get_stock(raw_sku: str)` | Normalize and look up; return snapshot; no changes. |
| `receive(raw_sku: str, units: int)` | Delegate receipt and return changed snapshot. |
| `open_reservation(raw_sku: str, reservation_id: str)` | Create NEW reservation with zero quantity. |
| `reserve(raw_sku: str, reservation_id: str, units: int)` | Allocate units to NEW reservation; no implicit creation. |
| `release(raw_sku: str, reservation_id: str)` | Cancel NEW or RESERVED reservation. |
| `fulfill(raw_sku: str, reservation_id: str)` | Complete RESERVED reservation in full. |

Use service methods for external callers. On an operation with an invalid SKU and an invalid quantity, the invalid SKU is identified first. If raw SKU is valid but unknown, report unknown SKU before validating operation-specific fields. Domain objects must validate their own direct inputs as well; do not rely on annotations or only the service layer.

### 8.2 Domain and repository interface

| Component | Required public members |
|---|---|
| Stock | `Stock(product: Product, initial_quantity: int = 0)`; read-only `product`, `total`, `reserved`, `available`; `receive(units)`, `open_reservation(reservation_id)`, `reserve(reservation_id, units)`, `release(reservation_id)`, `fulfill(reservation_id)` return `None`; `snapshot()` returns `StockSnapshot`. |
| InventoryRepository | `InventoryRepository()`; `add(stock: Stock)` transfers a fresh aggregate into repository ownership and returns `None`; `get(sku: SKU)` returns the stored Stock reference to a trusted collaborator. |
| SKU | Frozen constructor, `from_text(raw)` class method. |
| Product, Reservation, StockSnapshot | Dataclass value fields as specified in §5; snapshot computed properties. |

The repository accepts only exact Stock objects; `get` accepts only an exact SKU object. The service accepts an exact repository for the required implementation; type mismatch is invalid input. Do not require an abstract base class or runtime-checkable protocol; Module 11 will teach interface abstraction later. The required concrete collaborator is sufficient for this learning scope. An optional experiment may relax this restriction using a compatible test double after core tests pass, but that changes the admissible inputs and is a separate documented extension. Domain methods do not return internal maps. The product constructor and Stock constructor validate their arguments; a mutable aggregate cannot be treated as an immutable key merely because it has an identity hash. Use SKU as key.

### 8.3 Exceptions

Define a base `InventoryError(Exception)` and these specific subclasses without unnecessary initializers. Use concise messages identifying the category of problem, not complete records or untrusted payloads. Tests check exception classes and state preservation, not exact prose.

| Error | When to raise |
|---|---|
| `InvalidInputError` | Wrong type, malformed SKU/name/ID, invalid enum/record shape, quantity outside input range, wrong collaborator type |
| `DuplicateSKUError` | Canonical SKU already exists |
| `UnknownSKUError` | Well-formed SKU not present |
| `DuplicateReservationError` | Reservation ID already exists under the SKU, including terminal records |
| `UnknownReservationError` | Well-formed reservation ID absent from the existing SKU |
| `InvalidTransitionError` | State does not permit an otherwise valid event |
| `InsufficientStockError` | Valid NEW reservation amount exceeds available |
| `CapacityError` | Receive would exceed maximum on-hand, or a new distinct SKU/record would exceed count limit |

Precedence rules keep edge cases reproducible: `add_product` validates SKU, name and initial quantity in that order before repository duplicate and capacity checks; duplicate comes before capacity. Other service operations normalize SKU and resolve it first. At Stock level, `open_reservation` validates ID then checks duplicate then record limit. `reserve` validates ID then units, looks up the record, checks state then stock availability. `release` and `fulfill` validate ID, look up record then check state. `receive` validates units then checks resulting capacity. Repository input type checks precede lookup/duplicate/capacity checks. Product checks SKU then name; Reservation checks ID, quantity type/range, enum type, then shape. No need to handle multiple invalid arguments in any other specified order. Never catch all `Exception` inside a domain operation to conceal a failure; allow unexpected programming errors to surface. A caller may catch the specific domain exception, report a safe message, correct the request and retry where appropriate. Terminal retry is still rejected.

### 8.4 Representation and internal names

Use generated dataclass repr for small synthetic value records. `Stock` may supply a concise representation with canonical SKU and current quantities, or use the default representation with no assertion on address; choose and document. Do not dump entire repository state, raw external inputs or credentials. Use `_total`, `_product` and `_reservations` for non-public storage; use properties for observations. A single underscore and frozen dataclass do not prevent intentional hostile reflection or mutation. Do not claim that these protect secrets or enforce authorization. Full special-method and descriptor design belongs to Module 13.

## 9. Worked business trace and independent expected results

Use the following synthetic scenario as a hand-calculated oracle. Every row after the initial add uses the same SKU unless stated. The `R` column is held units across all RESERVED records, not the number of reservations. A failed operation leaves the full preceding snapshot equal, including all records.

| Step | Call (service method, shortened) | T | R | A | Reservation record changes |
|---:|---|---:|---:|---:|---|
| 1 | add_product(' a-1 ', 'Widget', 5) | 5 | 0 | 5 | None |
| 2 | open_reservation('A-1','R-1') | 5 | 0 | 5 | R-1 NEW/0 |
| 3 | reserve('A-1','R-1',3) | 5 | 3 | 2 | R-1 RESERVED/3 |
| 4 | open_reservation('A-1','R-2') | 5 | 3 | 2 | R-2 NEW/0 |
| 5 | reserve('A-1','R-2',3) | 5 | 3 | 2 | InsufficientStockError; unchanged |
| 6 | receive('A-1',2) | 7 | 3 | 4 | No changes |
| 7 | reserve('A-1','R-2',4) | 7 | 7 | 0 | R-2 RESERVED/4 |
| 8 | fulfill('A-1','R-1') | 4 | 4 | 0 | R-1 FULFILLED/3 |
| 9 | release('A-1','R-2') | 4 | 0 | 4 | R-2 CANCELLED/4 |
| 10 | release('A-1','R-2') | 4 | 0 | 4 | InvalidTransitionError; unchanged |
| 11 | open_reservation('A-1','R-2') | 4 | 0 | 4 | DuplicateReservationError; unchanged |
| 12 | open_reservation('A-1','R-3') | 4 | 0 | 4 | R-3 NEW/0 |
| 13 | release('A-1','R-3') | 4 | 0 | 4 | R-3 CANCELLED/0 |

The history equation gives `5 + 2 - 3 = 4` physical units at the end. The final snapshot is `Product(SKU('A-1'), 'Widget')`, total 4 and a tuple containing R-1 FULFILLED/3, R-2 CANCELLED/4 and R-3 CANCELLED/0 in insertion order. Expected derived reserved is 0, available is 4. Retain the snapshot from step 3 and compare it after step 13: it still has total 5, reserved 3, available 2, and only R-1 RESERVED/3. These are expected contract results, not a claim that your project has already been executed.

## 10. Implementation workspace and staged delivery

The curriculum folder `Projects/` contains this brief and its associated project index `README.md`. Do not add implementation files to the preserved curriculum tree. In a separate disposable workspace, implement the following **proposed learner outputs**. The exact local path is your decision; record it in evidence. The sample layout keeps packaging simple and mirrors the stage project handoff without introducing package/build tooling.

```text
inventory-domain-lab/             # separate learner workspace, not a curriculum change
├── README.md                     # your implementation runbook, not the curriculum Projects/README.md
├── architecture-and-decisions.md # ADR and design rationale
├── review-checklist.md           # R01–R30 review findings
├── completion-evidence.md        # actual evidence and acceptance mapping
├── errors.py
├── validation.py
├── models.py
├── repository.py
├── service.py
├── demo.py                       # small synthetic example; no user input/network
└── tests/
    ├── test_models.py
    ├── test_repository.py
    ├── test_service.py
    └── test_state_transitions.py
```

No `pyproject.toml`, external framework, database or complex package layout is needed at this stage. Keep `.venv/` outside version control, as well as temporary artifacts or logs containing sensitive data (there should be no sensitive data). Use imports between simple modules from the workspace root. Avoid naming a file `enum.py`, `dataclasses.py` or `unittest.py`, which could shadow the library.

Suggested dependency direction: `errors` depends on no project module; `validation` imports `errors`; `models` imports `validation`/`errors`; `repository` imports `models`/`errors`; `service` imports repository, models and errors; `demo` and tests use public components. No circular imports. Tests may import model classes directly for unit-level checks. Do not have the domain import `demo` or tests.

### 10.1 Implementation sequence (work in small increments)

| Milestone | Task | Evidence before advancing |
|---|---|---|
| M1 — Requirements | Draw diagrams and trace §9 by hand. Write contracts, error precedence and test plan. | Expected values independent of implementation, admission checks |
| M2 — Value models | Implement errors, validation, SKU, Product, enum and Reservation. | Model tests including malformed inputs and equal SKU keys |
| M3 — Aggregate | Implement Stock initialization, observations, receive and snapshot. | Boundary/capacity/independence tests; no reservations yet |
| M4 — Lifecycle | Implement open/reserve/release/fulfill in small changes. | Matrix tests, multi-reservation trace, unchanged rejection snapshots |
| M5 — Repository/service | Implement dictionary repository, composition and raw SKU normalization. | Duplicate/unknown/capacity/alias tests, two-repository test |
| M6 — End-to-end | Write the synthetic demonstration and acceptance tests. | Complete INV-01–08 and additional checks |
| M7 — Independent review | Use R01–R30, make a behavior-preserving refactor and run unchanged tests. | Focused diff, ADR, before/after evidence, deliberate defect detected |
| M8 — Defense | Implement a new test and small change without AI; explain trade-offs. | Reproduction instructions, completed evidence and gate decision |

Do not skip M1 because code seems easy. Do not start writing all four classes at once. Write a failing test for an unimplemented requirement (an expected intermediate failure), implement the smallest feature, then rerun the passing suite. During refactoring, begin with a passing behavioral baseline; distinguish a bug fix from a structural improvement. Use a dedicated small commit or before/after patch per milestone. If a regression occurs, inspect the diff and fix the smallest change before moving on.

## 11. Guided implementation activities

The following are deliberately small, self-contained demonstrations using unrelated synthetic concepts. They demonstrate the mechanisms you will need but are not the inventory solution. Save each to a separate local scratch file and run it in the isolated environment. Predict before executing. Expected outputs are provided as learning oracles. After completing these activities, close the examples and implement the inventory requirements yourself.

### G01 — Immutable key and independent mutable containers (beginner)

Purpose: understand a frozen value used as a dictionary key and a per-instance default factory. Prerequisites: 10.03, 10.08–09. Inputs are two separately created keys with equal values and two distinct shelves. Observe which dictionary holds the record.

```python
from dataclasses import dataclass, field

@dataclass(frozen=True)
class BinKey:
    value: str

@dataclass(eq=False)
class Shelf:
    _labels: dict[BinKey, str] = field(default_factory=dict, init=False, repr=False)

    def put(self, key, label):
        self._labels[key] = label

    def count(self):
        return len(self._labels)

    def read(self, key):
        return self._labels[key]

left = Shelf()
right = Shelf()
key_a = BinKey('DEMO-1')
key_b = BinKey('DEMO-1')
left.put(key_a, 'sample')
print(key_a == key_b, key_a is key_b)
print(left.read(key_b))
print(left.count(), right.count())
```

Expected output:

```text
True False
sample
1 0
```

Trace creation of the two maps. Why does the distinct key find the stored entry? Why is `eq=False` appropriate for mutable shelves? This small demonstration deliberately uses overwrite semantics and no business validation; do not reuse those policies for the inventory repository. Add a test that inserts one key into `left`, then asserts `right.count() == 0`. Deliberately change the scratch model to use a shared class-level map (a plain class, not an invalid dataclass default), predict the test failure, then restore the working version. Compare using a manual `__init__` to allocate the dictionary. Show one negative test for an invalid key in your *own* model, not in this simplified demonstration. Acceptance: demonstrate equal-key lookup, independent container state, failure on a shared-map defect and restoration.

### G02 — Lifecycle guard and immutable observations (intermediate)

Purpose: distinguish a valid state value from a valid transition, and retain old observations. Prerequisites: 10.05, 10.09, 10.11. The following job example deliberately has a much smaller lifecycle than inventory.

```python
from dataclasses import dataclass, replace
from enum import Enum

class JobState(Enum):
    READY = 'ready'
    DONE = 'done'

@dataclass(frozen=True)
class JobView:
    state: JobState

class Job:
    def __init__(self):
        self._view = JobView(JobState.READY)

    def snapshot(self):
        return self._view

    def finish(self):
        if self._view.state is not JobState.READY:
            raise ValueError('job already finished')
        candidate = replace(self._view, state=JobState.DONE)
        self._view = candidate

job = Job()
before = job.snapshot()
job.finish()
print(before.state.value, job.snapshot().state.value)
try:
    job.finish()
except ValueError:
    print('rejected')
print(job.snapshot().state.value)
```

Expected output:

```text
ready done
rejected
done
```

Draw two object references before and after `finish`. The original immutable record is not rewritten. The enum does not reject a second finish; the guard does. The example has no arbitrary input and the value class omits public validation, so the project must add validation for all its domain inputs. Independently add a third state to this scratch model, write a transition table, and test every combination of state and event. Do not implement inventory yet. Acceptance: expected outputs, legal-edge/forbidden-edge tests, unchanged state on failure and a clear explanation of why replacing a frozen object is different from mutating it.

### G03 — Independent failure oracle and regression test (challenge preparation)

Purpose: assert full observable state after a rejected operation and detect a deliberately defective change. Prerequisites: M09, 10.05, 10.12. A simple local allowance is not inventory; it teaches one testing technique without supplying the project implementation.

```python
import unittest

class Allowance:
    def __init__(self):
        self._remaining = 5
        self._used = 0

    def snapshot(self):
        return self._remaining, self._used

    def spend(self, units):
        if type(units) is not int or not 1 <= units <= self._remaining:
            raise ValueError('invalid spend')
        self._remaining -= units
        self._used += units

class AllowanceTests(unittest.TestCase):
    def test_success(self):
        allowance = Allowance()
        allowance.spend(3)
        self.assertEqual(allowance.snapshot(), (2, 3))

    def test_rejection_preserves_full_state(self):
        allowance = Allowance()
        allowance.spend(3)
        before = allowance.snapshot()
        with self.assertRaises(ValueError):
            allowance.spend(3)
        self.assertEqual(allowance.snapshot(), before)
        self.assertEqual(allowance.snapshot(), (2, 3))

    def test_bool_rejected(self):
        allowance = Allowance()
        with self.assertRaises(ValueError):
            allowance.spend(True)
        self.assertEqual(allowance.snapshot(), (5, 0))

if __name__ == '__main__':
    unittest.main()
```

Expected runner result: three tests pass. Timing text varies. Deliberately insert `self._used += 1` immediately before the `raise` in the scratch implementation only. Run the unchanged tests; rejection-state tests should fail even though the exception is still raised. Restore the code and rerun all three tests. The expected `(2, 3)` came from the contract, not from a second copy of the production method. Capture failing and restored test outputs. Do not delete, skip, mock or weaken the tests. Acceptance: show green → red → green evidence, identify why just checking the error type would miss the mutation, and apply the same reasoning to the inventory contract.

## 12. Independent project implementation tasks

Do not request a complete implementation or read a reference solution before attempting these tasks. The following requirements, acceptance tables, and graduated hints are sufficient. Build your own models, algorithms and tests. No complete solution is supplied here.

### I01 — Value models and aggregate foundation (beginner integration)

Implement M1–M3. Design `SKU.from_text`, constructor checks, Product and Reservation records, enum and observation type; implement Stock initialization and receive. Required contracts are §§5–8. First write a normal test, boundary test and invalid-input test for each public model. Demonstrate stable key equality and hash compatibility (equal values produce equal hashes; do not require distinct values to have distinct hashes). Verify ordinary frozen assignment fails. Test exact-integer rejection and non-public state ownership. Test receive at exactly the capacity limit and one beyond. Create two Stock instances and prove an adjustment to one does not affect the other.

Hints, in order: (1) Write the input constraints in a table before writing conditions. (2) Separate normalization of a raw identifier from validation of a canonical one. (3) Keep `_total` as the only physical-stock counter, and derive observations rather than storing duplicate quantities. (4) Use explicit validation during initialization, not `assert`. If you cannot explain `self`, return to 10.02.

Deliverables: source for errors/validation/models, a diagram, model tests and actual output for a correct/incorrect quantity. Acceptance: all model and receive cases in §13 pass, including initial zero and exact capacity; no shared mutable state; no live dict exposed by snapshots. Explain one reason a class is useful for Stock and unnecessary for a pure validation helper.

### I02 — Reservation lifecycle and invariants (intermediate integration)

Implement M4 independently. Start by redrawing the 12-cell state matrix without looking at code. Write independent expected values for each cell. Decide whether a small lookup table or explicit conditions better communicate four permitted edges. Either is allowed; enforce the same guard, precedence and error policy. Implement `open_reservation` separately from reserve. Test multiple active reservations, release of NEW, release of RESERVED, full fulfillment and all terminal rejections. No partial operations. Retain immutable historical records and compare saved snapshots after new transitions.

Hints: (1) First establish a valid record, then consider what makes it legally reachable. (2) For a reserve, `available` is derived from all active records, not just the target. (3) Use a newly validated reservation value rather than mutating a frozen record. (4) For a fulfillment, subtract the held amount from both total and derived reserved by changing the record state. (5) Validate all expected business conditions before touching internal state. A repeated request is not an idempotent success in this project.

Deliverables: transition matrix, arithmetic derivations, implementation and tests with explicit before/after snapshots, §9 trace evidence and a holdout test constructed independently. Acceptance: all 12 matrix cases, quantity guard cases, unchanged rejected state, historical total equation and no cross-SKU mutation. Explain why a valid constructed Reservation does not establish a legal history.

### I03 — Composition, review and independent refactoring (challenge)

Implement M5–M8: repository with default factory, service composition, full synthetic example and acceptance suite. Demonstrate canonical duplicate rejection, unknown SKU rejection, record cap/stock cap, independent repository instances, intentional sharing of a supplied repository and correct results for two products. Confirm every application-facing operation returns a snapshot. Compare a dataclass-based repository to a manual-class alternative; consider why `attrs` might or might not help. Do not install it for core acceptance.

After passing all tests, select one real design weakness (duplicate ID/quantity validation or duplicated service lookup logic, for example) and perform one focused behavior-preserving refactor. Record R01–R30, choose a specific review finding, show before/after diff and unchanged tests. If no genuine duplication exists, choose a small clarity improvement with documented evidence rather than inventing a framework or adding duplication to remove. A bug fix is a separate change with a new test that establishes intended behavior. Introduce at least two implementation-only defects on a disposable copy (e.g., accept bool, or forget to exclude fulfilled records from reserved); unchanged tests must detect both. Restore the passing implementation. Add a learner-created holdout test and explain its oracle. No mocking the Stock aggregate to obtain a green service test.

Deliverables: all implementation modules, tests, demo, README, ADR, review checklist and completion evidence. Acceptance: every mandatory INV and extension case passes; independent defense passes; no unresolved critical findings. Be prepared to explain why a stock hierarchy or framework would be excessive, show an alternative composition, and trace `service.reserve` to the bound Stock method. Do not conflate passed tests with proof of every production behavior.

## 13. Testing and acceptance criteria

Use `unittest` as the reference. Test normal cases, boundaries, invalid input, state-machine failures, state ownership and composition. Test business behavior through public interfaces, not internal map identity. A unit test may create Stock or a value directly. An integration test exercises the actual service/repository/models together without a mock. Each test starts with fresh state unless intentionally testing shared state. Use independent expected literals or a separate arithmetic oracle; do not compute expected values by calling the same method you are testing. Use `assertRaises` for domain exceptions and `assertEqual` for snapshots. Capture the snapshot *after* any successful setup such as opening a NEW record, immediately before the rejected operation. Include unaffected SKUs and retained old snapshots in the observation when relevant.

### 13.1 Mandatory roadmap acceptance IDs (preserved)

The following IDs preserve the original roadmap acceptance requirements; additional details make them runnable. All tests start from a fresh repository unless steps specify otherwise.

| ID | Scenario and inputs | Required outcome |
|---|---|---|
| INV-01 | Add A with 5 units | Snapshot T=5, R=0, A=5, empty reservations; correct canonical SKU |
| INV-02 | A has 5; open R-1, reserve 3 | T=5, R=3, A=2; R-1 RESERVED/3 |
| INV-03 | From INV-02, open R-2; attempt reserve 3 | InsufficientStockError; full snapshot after opening R-2 unchanged |
| INV-04 | A=5; open R-1; independently try -1, True, 1.5, and '2' as reserve quantities | InvalidInputError each time; snapshot unchanged, R-1 NEW/0 |
| INV-05 | A=5; reserve 3 under R-1; release R-1 | T=5, R=0, A=5; record CANCELLED/3 |
| INV-06 | A=5, B=2; adjust/reserve A | B's full snapshot unchanged; same ID under B is independent |
| INV-07 | Add A; attempt duplicate ` a ` and lookup missing C | DuplicateSKUError and UnknownSKUError; original A unchanged; no silent insertion/overwrite |
| INV-08 | Fulfill R-1 once or release it once; repeat each terminal event | InvalidTransitionError for each otherwise-valid event; unchanged full snapshot |

Here A, B and C are literal valid SKU strings. `R-1` and `R-2` are canonical reservation IDs. For INV-08 test both terminal states, not only one. The `reserve` event in the terminal tests uses a positive legal input amount so state, rather than input validation, determines the error.

### 13.2 Additional mandatory acceptance cases

| ID | Case | Expected result |
|---|---|---|
| V01 | Raw `' a-1 '` and `'A-1'` | Same canonical key; independent equal keys find the same aggregate |
| V02 | Raw SKU `''`, spaces only, non-ASCII, newline, internal space, leading hyphen, length 65, non-string; canonical constructor lowercase | InvalidInputError; no insertion |
| V03 | Canonical SKU of length 32 / 33; raw length 64 / 65 | Accept valid maximum, reject longer; construct raw length 64 using valid SKU padded with spaces |
| V04 | Product name blank, outer space, control char, 81 chars, non-string; valid printable 80-char name | Reject invalid; accept valid maximum |
| V05 | Model constructors with wrong SKU/product/enum types, invalid record ID, NEW with positive quantity, RESERVED/FULFILLED with zero, CANCELLED negative | InvalidInputError; valid CANCELLED/0 and CANCELLED/positive accepted as record shapes |
| V06 | Initial quantity 0 and 10,000; -1, 10,001, True, '5', 2.0, None | First two valid; others InvalidInputError |
| V07 | Receive to exactly 10,000 then receive 1; receive 0, -1, True, 1.0, 10,001 | CapacityError for overflow; InvalidInputError for invalid input; state unchanged |
| V08 | Reserve exactly available; then reserve positive amount for another NEW record | First succeeds, second InsufficientStockError; no negative A |
| V09 | Duplicate reservation ID in NEW, RESERVED and terminal states | DuplicateReservationError; no overwrite |
| V10 | Unknown canonical reservation ID for reserve/release/fulfill | UnknownReservationError; unchanged |
| V11 | All 12 state/event pairs with valid payload and sufficient stock for permitted reserve | Four permitted, eight rejected, matrix §7.1 satisfied |
| V12 | §9 multi-reservation scenario | Every numeric row and final record tuple match expected values |
| V13 | Save old snapshot, update stock, attempt ordinary assignment to frozen SKU/Product/Reservation/StockSnapshot | Old observation unchanged; assignment raises `FrozenInstanceError` |
| V14 | Two separate repositories, same SKU, mutate only one; two services intentionally using same repo | Independent repositories remain distinct; intentional sharing observes same new state |
| V15 | Fill repository with 100 distinct valid SKUs; add 101st; duplicate existing while full | CapacityError then DuplicateSKUError; existing records preserved |
| V16 | Fill one Stock with 100 distinct NEW records, release one, attempt 101st and reuse terminal ID | CapacityError then DuplicateReservationError; terminal records retained |
| V17 | Invalid SKU and invalid units; valid missing SKU and invalid units; malformed reservation ID and invalid units; terminal state with invalid units | SKU validation precedes lookup/operation; UnknownSKUError for missing valid SKU; InvalidInputError at Stock validation before state check |
| V18 | Wrong collaborator, wrong repository get key or add value, invalid direct Stock initial quantity | InvalidInputError; valid repository operations still work |
| V19 | Full fulfillment and release history | Only fulfillment reduces physical total, old snapshots remain stable |
| V20 | Refactor with unchanged tests and two deliberate defects | Passing baseline, both defects detected, restoration passes, focused diff and ADR |

For cases involving invalid constructor inputs, demonstrate construction rejection; no pre-existing object needs mutation. For capacity or unknown-SKU operations use a fresh deterministic fixture and compare every known SKU before/after, plus check missing SKU remains missing. Use bounded loops for V15 and V16. For V11, construct each state via legal public operations on a fresh fixture (not by writing private fields); a NEW case has enough stock for the valid positive reserve. For RESERVED/FULFILLED/CANCELLED fixtures ensure all supplied event arguments are otherwise valid. Check each destination and exact quantity effects; eight invalid events must leave the state unchanged. Build matrix expectations from §7, not from an implementation's transition table.

### 13.3 Test organization and run commands

`test_models.py` should cover value constructors, equality, quantity rules, frozen observation and Stock arithmetic. `test_repository.py` covers canonical key behavior, independent repository ownership, capacity, duplicates and unknown lookups. `test_state_transitions.py` covers legal/forbidden state/event combinations and snapshot preservation. `test_service.py` covers service composition, error precedence, two-SKU scenarios, the full trace and acceptance IDs. You may allocate cases differently if every ID is mapped to a concrete test and you explain the choice.

From the workspace root with the isolated environment selected:

```bash
python -m unittest discover -s tests -v
python demo.py
```

Check the reported count is nonzero and matches your recorded inventory of tests. A zero-test run is not success. Use `python -m unittest discover -s tests -p 'test_models.py' -v` to narrow debugging on shells that support the quoted pattern, or the equivalent platform invocation. Use normal (non-optimized) execution. Do not name tests in a way that discovery skips them. Avoid filesystem or network fixtures in core tests; instantiate fresh in-memory objects. No mocking is necessary. Test count is not an acceptance measure by itself: acceptance requires every mandatory scenario and meaningful assertions. Where one method uses multiple `subTest` cases, record both method count and case count honestly.

### 13.4 Independent holdout and defect testing

Before inspecting AI-generated or refactored code, write expected results for a new sequence not in §9, including a failed operation and a second SKU. Keep the test separate from the code-editing context until the first implementation passes. Run it then. A suitable bounded pattern is open two reservations, reserve all available stock in two steps, receive more, fulfill one, cancel the other, verify no reused ID. Change the numbers and order yourself; derive the expected history equation and exact records independently. Do not call the implementation to obtain the oracle. Deliberately modify only implementation code on a disposable copy for two defects, run the unchanged tests, record which failed, restore the source and rerun the full suite. This is a bounded test-sensitivity check, not complete mutation analysis.

### 13.5 What passing evidence means

Correctness evidence consists of tests, trace reasoning, review and independent defense. Passing a sample or the full suite supports the specified behavior under tested conditions. It does not establish correct concurrent updates, durability, safe handling of malicious in-process code, exactly-once semantics or correctness for all possible histories. Do not claim these properties. Do not claim implementation acceptance until the actual learner code is run.

## 14. Complexity, performance, safety and debugging

### 14.1 Complexity assumptions

Let N be the number of SKUs, R the number of reservation records for the target SKU (including terminal history), L the input string length, bounded as specified. Quantities are bounded integers; treat arithmetic on them as constant-cost in this model. Dictionary lookup/insertion is typically average/amortized constant in the number of keys under ordinary hashing assumptions; worst cases may be linear and resizing may add cost. SKU normalization/validation and hashing depend on L; do not claim arbitrary strings are constant cost. The target design computes reserved by scanning records and builds an insertion-order tuple snapshot.

| Operation | Expected time (ordinary dict behavior) | Additional working storage |
|---|---|---|
| SKU normalization/validation | O(L) | O(L) normalized string |
| Repository add/get, excluding validation | Average/amortized O(1) in N with bounded key size | O(1) reference storage per added SKU; occasional resizing |
| Stock receive, open, release or fulfill, excluding snapshot | Typically O(1) with bounded IDs and direct record lookup | O(1) for changed record/quantity; dictionary growth amortized |
| Stock reserve, excluding snapshot | O(R) due to available computation | O(1) accumulator if sum is performed without materializing a list |
| `snapshot()` | O(R) | O(R) tuple of references, not R deep-copied immutable records |
| Snapshot reserved/available | O(R) | O(1) accumulator |
| Service mutation/read returning snapshot | O(L + R) on typical path, plus lookup/validation | O(L + R) for normalized key and view |

Stored model memory is O(N + total retained reservation records), plus the associated bounded strings and Python object overhead. Retaining many snapshots adds storage for their tuples and any old records they keep reachable. It is not bounded merely by the current repository size if the caller retains unlimited views. Keep a few snapshots per test; do not accumulate huge histories. Derive reserved rather than cache it: scanning a bounded map is simpler and avoids cached-count drift. A future measured bottleneck might justify a cached counter with additional invariants and tests. No performance optimization without evidence; exact CPython memory layout belongs later. These are theoretical estimates, not benchmarks. If you perform an optional measurement, record runtime, workload, repetitions, tool and limitations; do not infer a general throughput SLA.

### 14.2 Safety and resource policy

All data is synthetic. No real products, customer names, addresses, credentials or payment records are required. No untrusted serialization (`pickle`), `eval`, arbitrary shell execution, dynamic import from raw data, network calls or external dependencies. Do not turn the domain into a parser for arbitrary files. Future adapters must validate boundaries again. Allowlist syntax, validate semantics and reject invalid quantities early. These controls reduce ordinary data errors; they are not authorization, process isolation or security against malicious Python code. Avoid exposing full mutable objects through application-facing results. Do not commit secrets or real data in README, tests, logs or AI prompts.

Run tests as an ordinary user in the disposable workspace. Before executing any copied or AI-generated command, understand what it does and confirm paths. Run only code you have reviewed; do not install invented packages or run commands embedded in source comments. Stop if tests unexpectedly access a network, modify outside files, consume unbounded resources or start background processes. Inspect the cause before retrying. Core domain objects acquire no external resources; dropping references makes them eligible for reclamation, but Python does not promise immediate reclamation across implementations. Close any manually opened local evidence files with `with`; do not rely on garbage collection to close resources. To reset a run, create a fresh repository and restart the demo. Dispose of the virtual environment or scratch files only after identifying the exact workspace and preserving needed evidence; do not run blanket deletion commands. No external side effects to roll back are part of the required project.

### 14.3 Debugging playbook

| Symptom | Likely defect | First verification and correction |
|---|---|---|
| `True` accepted as one unit | `isinstance(x, int)` without bool exclusion | Reproduce with exact bool; apply exact type check and rerun invalid inputs |
| Duplicate ` a-1 ` succeeds | Normalization omitted or inconsistent | Trace normalized keys; test direct constructor vs factory; use canonical SKU keys |
| B changes when A receives/reserves | Shared class dictionary or reused Stock | Create two fresh aggregates, compare full snapshots; allocate independent owned state |
| Available negative | Check only total, not all active reservations | Reproduce two holds; compute R and A independently before request |
| Fulfillment reduces available incorrectly | Double subtraction or historical quantities counted as active | Trace T and R before/after; count only RESERVED |
| Old snapshot changes | Mutable list/dict or record leaked | Compare prior record after replacement; build immutable tuple with immutable records |
| Repeated release succeeds | Missing terminal guard or deleted history | Test every state/event pair and duplicate terminal ID |
| Unknown SKU silently appears | Used a convenience default insertion | Inspect lookup behavior; raise explicit error without insertion |
| Exception raised but state changed | Mutation before full validation | Compare complete snapshots; compute candidate first |
| Tests always pass even when code broken | Incorrect oracle, skip, excessive mock or no discovery | Run deliberate defect and confirm expected failure; inspect runner count |
| Import fails or wrong module loaded | Wrong cwd/interpreter or shadowed standard library | Record version and cwd; inspect filenames and import direction |

Debug systematically: state the expected contract, reproduce using smallest synthetic input, capture actual exception and snapshot, inspect first divergence, isolate the responsible component, write a failing test, repair one change, rerun full suite. Never conceal a traceback with a broad catch. Keep error messages safe; report categories and synthetic identifiers only. If the failure is an unexpected resource error, stop and restart a fresh run rather than claiming rollback.

## 15. Design review, architecture decision and refactoring

Use the full [R01–R30 review checklist](../SC04-Class-Design-Review-and-Refactoring/12-class-design-review-and-refactoring-checklist.md) from File 12. Review every applicable item against your actual code, not a hypothetical ideal. Record non-applicable items with reasons. Include evidence from tests or concrete code locations. A design review is about preserving the required behavior and improving maintainability, not maximizing class count or pattern count.

| Design decision | Required reasoning |
|---|---|
| Mutable Stock vs immutable whole aggregate | Current design uses one mutable owner and frozen observation/records. Compare with replacing an entire aggregate; how would callers and repository ownership change? |
| SKU equality vs Product equality | Stable canonical business key vs full value equality; demonstrate equal key lookup. |
| Derived reserved vs cached counter | O(R) scan vs faster read with additional consistency obligations. |
| Composition vs inheritance | Service has a repository, repository contains stock; neither is a subtype of Stock. No meaningful need for product subclasses. Exception hierarchy is justified. |
| Dataclass vs manual class | Compare generated repository init/default factory with explicit initialization, and compare a manual SKU model with generated value methods conceptually. Do not write custom equality/hash merely to practice them. |
| Standard library vs attrs | Required mechanisms already available in dataclasses; attrs may be useful for converters/validators and assignment policy, but introduces dependency/version requirements. Neither replaces correct domain transition guards. |
| Reject repeated terminal events vs idempotency | The chosen policy rejects and retains IDs. Production retry contracts may differ; do not silently change them. |

Write at least one ADR (architecture decision record) with context, decision, alternatives, consequences, evidence and revisit trigger. Required topic: mutable aggregate vs immutable values, and standard library vs optional attrs (may be two ADRs). You may include the repository class comparison in the same record. The decision is not pre-approved just because it appears in this brief; explain it in your own words. An optional attrs experiment must live separately, record the exact installed version and compare equivalent behavior without changing core requirements. If attrs is not installed, provide a documented conceptual comparison based on File 10; this is sufficient for core acceptance. No mandatory dependency installation.

### Refactoring procedure

1. Run all core tests on the working baseline and save test evidence.
2. Identify a concrete readability, duplication or responsibility problem. Record it with a review ID and location.
3. Explain the externally visible behavior that must remain unchanged (including error precedence and state preservation).
4. Change the smallest implementation portion, for example extracting a duplicated canonical ID check into a pure function or a service lookup helper. Do not change tests to accommodate changed behavior.
5. Run focused tests and the complete suite. If a new defect is discovered, create a separate corrective change and new test; do not call a semantic correction a refactor.
6. Save the focused diff, before/after results and updated review finding. Defend the trade-off independently.

A critical finding includes overselling, accepting invalid quantity, silently overwriting, exposing mutable internal state or failing a required transition test. Such findings block acceptance. A minor naming improvement may be documented without blocking if it does not affect the contract. Do not weaken tests, delete failing cases or add mocks that bypass the domain to obtain a pass.

## 16. Evidence, deliverables and operational handoff

### 16.1 Required deliverables

| Deliverable | Minimum contents |
|---|---|
| Runnable source | `errors.py`, `validation.py`, `models.py`, `repository.py`, `service.py`, `demo.py`; no unimplemented required paths |
| Tests | Four suggested test modules or equivalent, explicit mapping of INV-01–08 and V01–V20 to tests; independent holdout and defect evidence |
| Implementation README | Purpose, supported Python version, dependency list, workspace instructions, run/test commands, example expected/actual observations, limitations and evidence location |
| Architecture and decisions | Diagrams, data ownership, invariant reasoning, ADR(s) and trade-offs |
| Review checklist | R01–R30 with applicable results, findings, evidence, severity and remediation |
| Completion evidence | Actual environment, commands, input fixtures, test counts/results, expected/actual results, review/diff, defense and gate decision |

The project's learner README is a deliverable in your lab workspace, distinct from the curriculum `Projects/README.md` (the next scheduled document). Do not write or replace the curriculum index as part of the implementation. Do not modify the curriculum tree. Use the shared standards/templates when accessible, and record any missing template rather than inventing approval.

### 16.2 Evidence record template (fill with observed data)

```text
Project: Inventory Domain Model
Learner: [local identifier, no sensitive data]
Workspace path (redact personal segments if sharing):
Date / Python version / interpreter / OS:
Dependencies (core: standard library only):
Revision or commit before changes:
Commands actually executed:
Fixture IDs and expected values:
Actual test method count / parameterized cases / exit status:
Acceptance ID -> test name -> expected -> observed -> pass/fail/pending:
Defect 1 description -> unchanged test failure -> restoration result:
Defect 2 description -> unchanged test failure -> restoration result:
Refactoring before/after revision and diff:
Holdout test (input, independent oracle, result):
R01–R30 review findings and unresolved issues:
ADR location and justification:
Independent defense and change performed:
Security/resource/compatibility limitations:
Final learner project acceptance: pending / pass / blocked
```

Record exact actual results, not just “all tests pass.” If using Git, preserve the commit or diff and the test commands; otherwise keep dated copies/patches in the disposable workspace. For each test, include a small description of the independent expected value, actual outcome and state-preservation evidence. Record dependency versions if using the optional extension. A normal test pass and a deliberately broken expected failure must be labeled separately. If a tool/environment is unavailable, record the blocked competency and rerun on an authorized environment; no substitute evidence claims actual execution. Estimated complexity is not measured performance.

### 16.3 AI-assisted coding verification

First attempt requirements, diagrams, tests and implementation independently. AI may explain an error or review a small diff after your attempt; do not ask it to generate the complete project. Do not provide secrets or real records. Before accepting an AI suggestion, explain every change, inspect imports and commands, compare it to the contract and run your own tests. Retain the holdout case until the implementation is ready for review. Do not let AI edit test assertions or skip cases just to make the code pass. Detect deleted tests, excessive mocks, fake results, unsupported dependencies, changed error precedence and hidden external effects. If the generated implementation passes a sample, still test edge cases independently. Record which parts were AI-assisted and what you verified. A final independent modification and explanation without AI are required.

### 16.4 Handoff to future curriculum

After acceptance, the models, validation functions, repository and service reasoning can be reused in the stage-level `05-inventory-management-system/` project (`models.py`, `repository.py`, `service.py`, `validation.py`). That project later adds CLI/persistence according to their owning modules. Do not add those features here. Module 11 will refine annotations, protocols and checker use; Module 13 will deepen equality, hashing and object model behavior; Modules 16/23 deepen architecture and review; later quality, concurrency and production modules address test architecture, transactions, performance and operational security. The present code is a learning foundation, not a claim that the stage project is implemented.

## 17. Mastery gate and independent defense

Do the following without AI assistance after your tests pass. Start from a clean workspace or known revision and demonstrate the behavior. A peer/mentor may review the results but should not supply answers while you are being assessed.

| Gate ID | Required observable evidence |
|---|---|
| P10-01 | Admission diagnostics complete or remediated; recorded environment and source revision |
| P10-02 | Draw class/ownership diagram and explain value identity, instance state, default factory and frozen limitations |
| P10-03 | Explain service-to-Stock method binding and the reason for composition; defend avoiding unnecessary inheritance |
| P10-04 | Derive each legal arithmetic transition and the full lifecycle matrix from memory; distinguish this project's T from File 11's fixed capacity |
| P10-05 | All mandatory INV-01–08 and V01–V20 cases pass on actual code; every rejection tested for unchanged relevant state |
| P10-06 | Independent holdout case with explicit oracle, plus two implementation-only defects detected and restored |
| P10-07 | Completed review checklist and one focused behavior-preserving refactor with unchanged passing tests, plus ADR |
| P10-08 | Independently add a test for a new combination (e.g., release NEW after receive at capacity) and make a small safe readability change, explain it and rerun tests |
| P10-09 | Deliver all documentation, run/test commands, actual evidence and limitations; another learner can follow without hidden files or secrets |

All gates are required for project acceptance. An unresolved critical finding, missing evidence, invalid state, incorrect contract, skipped required test or unsafe input path is blocking. If blocked, identify the smallest failed milestone or lesson, correct it, rerun the focused test and the complete acceptance suite. Do not assign a self-reported mastery percentage or waive a mandatory business invariant. A justified N/A may apply to irrelevant checklist items, not these acceptance cases. Optional attrs work and static checker execution are not required.

### Defense prompts

1. Why does `SKU.from_text(' a ')` find a stored product created with `'A'`? Distinguish object identity, equality and hashing.
2. Why are boolean quantities rejected even though `bool` is a subclass of `int`?
3. Trace `service.reserve('A', 'R-1', 3)` from bound method to the aggregate and explain who owns the resulting mutation.
4. Why does a reserve change available but not on-hand? Why does a fulfillment change on-hand but not available?
5. Why is an enum not a workflow engine? Can a valid FULFILLED record prove a valid earlier reservation?
6. Why is an old snapshot stable, and what would break if it contained a mutable map or list?
7. Show a failed operation and explain the exact error precedence and before/after check.
8. What is the trade-off of scanning all active records? What additional invariant would a cached total need?
9. Why is a repository not a database, and why do these tests not establish transaction or concurrency safety?
10. Show the refactoring diff and explain how you know it preserved public behavior.

Your final evidence must distinguish authoring this specification, your actual implementation, passing execution checks, project acceptance and demonstrated mastery. The project has not been completed simply because this brief exists. After independent acceptance, proceed to the module's supporting assessment and completion-gate material in the curriculum's designated learning sequence.
