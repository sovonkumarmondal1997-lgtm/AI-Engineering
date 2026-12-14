# 04 — Dependency Boundaries and Layered Design

> **Discipline:** `02-Python Programming & DSA/`  
> **Stage:** `01-Programming & Computational Thinking/`  
> **Category:** `C04-Software Design, Architecture and Package Engineering/`  
> **Module:** `16-Software-Design-Principles-Patterns-and-Library-API-Design/`  
> **Subcategory:** `SC01-Design-Principles-Layers-and-Dependency-Boundaries/`  
> **Lesson:** `16.04` | **Teaching baseline:** Python 3.13 | **Level:** foundational → applied component architecture

## 1. Purpose, prerequisites and learning progression

You have already learned how to judge coupling and cohesion in [16.01](01-coupling-cohesion-solid-dry-kiss-yagni-and-tradeoffs.md), distinguish source dependencies from execution flow in [16.02](02-separation-of-concerns-and-dependency-direction.md), and isolate external effects in [16.03](03-separating-side-effects-from-domain-logic.md). This lesson combines those skills into an explicit architecture for a small Python application.

Imagine a warehouse tool that reserves stock. It reads the current quantity, checks business rules, updates the remaining quantity, and reports the outcome. Tomorrow the organization wants a different storage technology or a web interface. If the reservation rule depends on the file format and the command-line interface, those changes may force you to rewrite and re-test a rule that has not actually changed. A layered design can contain that change by giving distinct responsibilities stable communication contracts.

**Central question:** How should we organize responsibilities, allowed dependencies, data and failures so that a change to storage or presentation does not unnecessarily change business policy?

This is a lesson about logical architecture within a Python process. It is not a mandate to use four layers, a microservices tutorial, or a claim that package boundaries are security boundaries.

### 1.1 Learning outcomes

After completing the lesson, you should be able to:

- Explain layers, components, interfaces, dependency boundaries, repositories and adapters; distinguish a logical layer from a physical deployment tier.
- Allocate business rules, use-case orchestration, presentation and external resource access to appropriate owners.
- Compare conventional top-down layering with a policy-centered variant using dependency inversion; distinguish source imports from actual runtime calls and data flow.
- Design a narrow, behavioral `Store` protocol and implement equivalent memory and file adapters.
- Assemble the application in a composition root without making the domain know how it is launched or stored.
- Trace a successful request, business rejection, storage failure and CLI outcome across boundaries.
- Verify domain invariants, adapter conformance, composition, allowed imports and deliberately introduced defects with independent tests.
- Explain ownership of resources and transactions, limitations of local persistence and the trade-offs of a simpler design.
- Independently design and defend a bounded component for the module task-runner project or the later inventory and ML-oriented projects.

### 1.2 Prerequisite diagnostic

| Curriculum owner | Required understanding | Diagnostic and remediation |
|---|---|---|
| C01 Modules 01, 04 | Contracts, decomposition, pure functions, explicit inputs | Write a function subtracting a positive quantity only if sufficient stock exists. State its valid inputs and outputs. |
| C02 Module 06 | Exceptions, chaining and context managers | Explain why an I/O failure differs from invalid business input; practise catching a specific exception. |
| C02 Module 07 | Files, paths, bytes/text, CLI arguments and exit status | Read and write a synthetic file in a temporary directory; capture stdout and stderr separately. |
| C03 Modules 10–11 | Classes, dataclasses, composition, structural `Protocol` | Explain whether two unrelated classes can satisfy one protocol; distinguish annotations from validation. |
| C04 Module 08 | Regular packages, imports, `python -m`, environment and quality tools | Import a local package without launching it; identify the active interpreter. |
| C05 Module 09 | Automated tests and systematic debugging | Write a test with an independently calculated result and a test for a specified exception. |
| C04 16.01–03 | Coupling, source direction, effects | Draw separate arrows for imports and runtime calls; identify the effectful operations in a file-based report. |

Before moving on, answer three questions: Can a class call a supplied object without importing its concrete class? Can a pure function live in a presentation module? Can two separate folders still be tightly coupled? If you are unsure, revisit 16.02 and 16.03. A boundary is about what code knows and promises, not the physical position of its file.

### 1.3 Study method and environment

Read the theory in Sections 2–6; sketch the diagrams from memory; predict the results before running the examples. Build the complete guided specimen in Section 7, then verify it in Section 8. Attempt Section 10 and the mini-project independently, using the hints only when needed. Finish the assessment and record evidence. Suggested workload: 4–6 hours for guided work and 4–6 hours for independent practice. This is a teaching estimate, not a prerequisite or a formal completion requirement.

Use a new disposable local directory, Python 3.13 and the standard library. No internet access, third-party packages, API keys, real inventory, production filesystem or database are needed. The code is a small source-layout learning specimen, not a built or installed distribution. Use `python --version` and `python -c "import sys, platform; print(sys.executable); print(platform.platform())"` to record the actual environment; substitute `python3` or the appropriate interpreter path if necessary. Run commands from the specified scratch root. Do not patch `sys.path` to conceal a layout problem.

## 2. Foundations: layers, boundaries and ownership

### 2.1 Terminology

| Term | Meaning | Example in the stock application |
|---|---|---|
| Component | A cohesive piece of software with an identifiable responsibility and communication surface | Reservation service |
| Module | In Python, a unit of code with its own namespace | `application.py` |
| Layer | Logical grouping of responsibilities at a particular level of abstraction | Application layer coordinates use cases |
| Tier | Physical or deployment separation, such as different processes or servers | A separate database server (not used here) |
| Boundary | A deliberate limit on what one component may know, call, expose or change | Service accepts `Store`, not `FileStore` |
| Interface | The operations and values through which components collaborate | `load()` and `save(stock)` |
| Behavioral contract | Conditions, results, errors and side effects that callers and implementations must agree on | Saving stock successfully makes that stock visible to the next load |
| Dependency | Reliance on another component's API, behavior, representation, state or resources | Service relies on a store's read/write semantics |
| Adapter | Code that translates between a contract and a particular representation or external mechanism | Reading ASCII file bytes and converting them to `Stock` |
| Repository | A persistence abstraction often representing access to domain objects or aggregates | A stock repository offering retrieval and persistence; our `Store` is a deliberately smaller repository-like port |
| Port | A contract at an application boundary, through which another component can interact | An outbound storage contract owned by the use case |
| Composition root | The place that selects and connects concrete components at application startup | `__main__.py` |
| Invariant | A property that must hold for all valid states | Stock is an integer between 0 and 1,000,000 |

The terms *port*, *adapter*, and *repository* are useful vocabulary rather than a demand to implement a complete named architecture. A repository is not necessarily a database, an ORM, a generic CRUD interface, or a folder called `repositories`. A class that opens a file can implement an adapter, but its file path is not part of the domain's storage-independent contract.

### 2.2 Why boundaries matter

Imagine changing the same business rule in three scripts: a CLI, a batch process and an API. Duplicating the rule allows inconsistent results. Imagine instead that all three call one function, but that function reads a hardcoded file. The rule is centralized, yet reuse now requires that file. Neither situation is ideal. An explicit boundary can preserve a single business policy while allowing the input mechanism to vary.

A boundary can reduce the amount of code that changes when a requirement changes; it can simplify tests and make ownership clear. It can also add code, more concepts, more conversions and more paths to debug. The goal is not minimum dependencies at any cost: the application necessarily depends on the meaning of stock, and the storage adapter necessarily understands its persistence contract. These are useful dependencies. Avoid dependencies on unrelated implementation details.

### 2.3 Boundaries are more than directories

Consider this directory structure:

```text
shop/
    presentation.py
    domain.py
    infrastructure.py
```

If `domain.py` imports `infrastructure.py`, reads the command-line arguments, relies on a global file path and calls `print`, then the directory names do not make the domain independent. Conversely, a small file with a pure calculation and an outer function that supplies data can have a useful logical boundary even without four directories.

A meaningful boundary usually has four parts: (1) an assigned responsibility, (2) a contract, (3) a rule about allowed knowledge/dependencies, and (4) verification. A fifth part for operations is resource ownership: someone must be responsible for closing, committing, releasing or cleaning up resources. Do not infer any of these from names alone.

A Python import rule is a design policy; Python does not automatically enforce it. A module can use dynamic imports, shared globals, callbacks, reflection or arbitrary filesystem access. A logical boundary does not restrict the operating-system privileges of code. Enforcing trust against hostile code requires a separate security design.

### 2.4 Layer versus tier

```text
One Python process, one computer (this lesson)
+------------------------------------------------------+
| CLI | use case | domain rules | storage adapter       |
+------------------------------------------------------+
                              | filesystem operations
                              v
                      local synthetic stock file
```

All logical layers can execute in one process and share an interpreter and memory. A separate database server is a separate deployment tier; it may sit behind one logical storage adapter. Splitting layers into network services introduces latency, partial failures, serialization, authentication and distributed consistency. These are additional engineering decisions, not automatic consequences of layering. The lesson deliberately stays local.

## 3. Assigning layer responsibilities

### 3.1 Four responsibility groups

| Layer | Owns | Does not own in this lesson | Example change driver |
|---|---|---|---|
| Presentation | Input interpretation, argument syntax, response formatting, user-facing error and exit-code mapping | Reservation policy or file persistence | CLI becomes a notebook or web handler |
| Application | A use case, ordering of domain operations, deciding when to load/save, failure propagation and coordination | Storage encoding or terminal formatting | Reserve stock as part of a larger business operation |
| Domain | Business meaning, invariants, state transitions, policy decisions | Paths, terminal, database sessions, vendor SDKs | Maximum stock or reservation policy changes |
| Infrastructure | Actual file/database/client access, serialization and resource handling | Deciding whether stock may be reserved | Replace file with memory or another persistence mechanism |

The composition root is a small assembly location outside these policy responsibilities. It creates the concrete store and connects it to the service. This location is expected to know several components; that knowledge is intentional and concentrated. It should not become a second business-rule engine.

### 3.2 Domain versus application

The domain answers: **Is the requested state transition allowed, and what state follows from it?** The application answers: **Which operation should be performed, which state is required, when should it be persisted, and what happens if the dependency fails?**

For example, `reserve(Stock(8), 3)` returns `Stock(5)`. The domain does not know whether that stock came from a text file, database, a test fixture or a notebook. `ReservationService.reserve(3)` loads the existing state, asks the domain to compute the next state, saves that state and returns it. That coordination belongs to the application layer. If persistence fails, the service must not announce success merely because the arithmetic succeeded.

A domain need not always be a pure function. A domain object may manage its own valid state transitions, provided its behavior and mutation ownership are explicit. Here we choose immutable value objects and a pure transition because it makes the examples easy to test and reason about.

### 3.3 Presentation versus infrastructure

Both are often effectful, but they serve different purposes. Presentation converts user-facing input into use-case input and represents outcomes. Infrastructure connects the application to external resources. A CLI path argument is a presentation concern; the root turns it into the configuration of a concrete file adapter. The rule should receive a `Stock`, not a `Path` or an argument namespace.

Presentation can perform syntax validation (e.g., whether a command-line token parses as an integer). Domain validation determines whether the parsed integer is a valid requested quantity. Infrastructure validates representation (e.g., whether a file is in the expected format), translating invalid stored data into a storage failure. Repeating a guard at an input trust boundary and enforcing the same invariant in the domain is not necessarily inappropriate duplication: the boundary provides usable diagnostics, and the domain protects every caller. Avoid implementing independent conflicting versions of the business policy.

### 3.4 Where does a repository belong?

A contract should normally be defined close to the policy that relies on it. If a use case needs to retrieve and persist a stock value, its required storage operations can be defined in `application.py`. The infrastructure implementation imports that contract or its types and conforms to it. Some designs put repository contracts in the domain because the domain itself relies on their abstractions; others put them in the application layer. In this lesson the domain has no persistence obligation, so the application owns `Store` and `StoreError`. This is a deliberate policy-centered variant, not a universal directory convention.

Do not give a repository unrelated methods such as `print_report`, `send_email`, or `train_model`. Add operations when real use cases require them, not when imagining all possible future storage technologies. A repository abstraction also must not hide essential semantics: if the use case requires atomic compare-and-update, a separate `load()` and `save()` cannot promise that.

## 4. Dependency direction and layered variants

### 4.1 Conventional layering and its trade-offs

A conventional arrangement may have source dependencies like this (arrows mean **source A knows/imports B**):

```text
presentation -> application -> domain -> data access
```

In some designs application code calls data access directly; in others the domain does. Strict (closed) layering permits crossing only the next lower layer. Relaxed (open) layering may permit skipping a layer under an explicit policy. These are choices; neither is automatically more correct. A small application may have two or three layers instead of four. If business policy and persistence evolve together and are simple, direct concrete dependency can be reasonable. But if the domain imports vendor-specific database records, swapping persistence may require changes to the business code, and deterministic domain tests may require extra setup.

### 4.2 Policy-centered layering using dependency inversion

For this lesson, storage substitution is a requirement. We invert the source dependency from the core to storage: the use case defines what it needs; concrete storage depends on that definition rather than the reverse. The concrete object is supplied at startup. Both the storage contract and its implementations still have to agree on semantics.

Source graph (internal edges only; arrows are imports):

```text
__main__ (assembly) ---> cli
                    ---> application
                    ---> infrastructure
cli                 ---> application
                    ---> domain
application         ---> domain
infrastructure      ---> application
                    ---> domain
domain               (no internal imports)
__init__             (no internal imports)
```

For precision, the exact direct edges in the specimen are:

| Module | Permitted internal imports | Why |
|---|---|---|
| `__init__` | None | Package marker, no initialization logic |
| `domain` | None | Domain knows only its own policy and standard-library value modelling |
| `application` | `domain` | Use case and port use `Stock` and domain transition |
| `infrastructure` | `domain`, `application` | Adapter creates domain values and translates failures to the port error |
| `cli` | `application`, `domain` | Calls the service and maps named contract failures |
| `__main__` | `application`, `cli`, `infrastructure` | Wires concrete implementation |

There is no internal import from `application` to `infrastructure`, or from `domain` to any outer component. The presentation's import of `DomainError` is an explicitly permitted relaxed-layer shortcut for error classification; this does not make it responsible for business policy. A stricter variant could translate domain failures into application-specific errors first, but that would add an additional contract and conversion for little gain here.

### 4.3 Runtime call direction is not import direction

At runtime (arrows indicate a call, not an import):

```text
User -> __main__.main -> cli.run -> ReservationService.reserve
                                         |
                                         +--> chosen Store.load() -> file or memory
                                         |
                                         +--> domain.reserve(stock, quantity)
                                         |
                                         +--> chosen Store.save(new_stock)
                                         |
                                         +--> returns Stock to CLI
```

When the root creates `ReservationService(FileStore(path))`, the service stores a reference to the supplied object. When `self.store.load()` executes, Python resolves the method on that object and invokes the actual implementation. The service has no import of the concrete class, but depends on the `Store` behavior. If supplied with `MemoryStore`, the same call resolves to its `load` method instead. Python's type annotations do not perform this selection or enforce the behavioral contract.

Data flows in both directions: presentation supplies the requested quantity; the store returns a `Stock`; the domain produces another `Stock`; the store receives it; the CLI formats the result. A source arrow is not a data-flow arrow. Draw them separately in architecture reviews.

### 4.4 The abstraction is not the implementation

A `Protocol` describes a structural typing contract. A class with compatible methods can satisfy the protocol without inheriting it explicitly. Static tooling can check types when configured, but a class with a method named `save` might discard data, return before persistence, or raise an undocumented exception. Behavioral tests are therefore required. `@runtime_checkable` is not needed here; checking method presence would not verify the semantics of saving.

Dependency inversion is a design decision about knowledge and ownership. Dependency injection is one way of supplying the concrete collaborator. The guided example uses one constructor argument, not a framework. Detailed selection, lifetimes and assembly strategies belong to 16.15.

### 4.5 Preventing boundary leakage

Avoid allowing these representations to flow into core policy without a reason:

| Leaked detail | Why it is a problem | Preferred boundary value |
|---|---|---|
| `argparse.Namespace` | Domain depends on CLI flag names | `quantity: int` |
| `Path` or an open file | Business rule knows persistence mechanism | `Stock` |
| Raw database row or ORM object | Schema or lazy-loading behavior becomes a domain concern | Validated domain value or explicit record |
| Vendor-specific HTTP response | Policy knows transport and SDK behavior | Small use-case result or translated error |
| Storage exception containing an absolute path | Interface exposes operational details to users | Contract-level error, retained cause for authorized debugging |

A conversion is worthwhile when it protects a real boundary, not because every layer must have an identical new DTO (data transfer object). A simple immutable domain value can be shared internally if its representation and invariants are the intended contract. Do not create `StockDTO`, `StockModel`, `StockEntity`, `StockSchema` and five mappers when one value suffices.

## 5. Designing the application from requirements

### 5.1 Start with concrete changes and failures

Our synthetic use case manages one item, not a full warehouse. Its business requirements are:

1. Stock is a built-in integer in the inclusive range 0 to 1,000,000. Booleans, floats and strings are not stock integers for this teaching contract.
2. A requested reservation quantity must be a built-in positive integer. It must not exceed available stock. Reject invalid input without changing existing stock.
3. On a successful operation, the next stock equals previous stock minus quantity; that value is saved and returned. Zero remaining is valid.
4. Storage can be local memory or a local file. Both implement the same sequential load/save behavior, with different lifetimes. There is no initial default if file data is missing or corrupted.
5. A command-line user provides the path of an existing trusted synthetic file and a quantity. Successful output is `remaining=<n>` on stdout; invalid domain input is stderr and exit status 2; operational storage failure is stderr and exit status 1. Argument syntax errors also use the parser's exit status 2. No raw path or stored content is included in the handled storage diagnostic.

Non-functional constraints: no third-party runtime dependency; bounded file read; no network; no mutation of an immutable domain value; isolated test data; explicit storage error; minimal number of responsibilities; single caller with no concurrent modification; no guarantee of crash durability or automatic retry. A path is trusted configuration controlled by the learner, never an arbitrary customer path or a symlink in an adversarial directory. Use only a regular scratch file that you own. Do not use this specimen for real stock or production transactions.

### 5.2 Behavioral contracts and ownership

| Operation | Preconditions | Postconditions or expected failure | Owner |
|---|---|---|---|
| `Stock(available)` | Built-in int, 0 through 1,000,000 | Immutable-in-normal-use value; otherwise `DomainError` | Domain |
| `reserve(stock, quantity)` | Valid Stock and positive int no greater than availability | New valid Stock; original remains unchanged; otherwise `DomainError` | Domain |
| `Store.load()` | Initialized accessible state | Returns valid Stock; unreadable/invalid state becomes `StoreError` | Storage port and adapter |
| `Store.save(stock)` | Valid Stock; sequential access, initialized storage in intended use | On success, next load sees saved value until another save; operational failure becomes `StoreError`; no general rollback guarantee | Storage port and adapter |
| `ReservationService.reserve(quantity)` | Store satisfies contract; valid request for loaded stock | Load, compute, save and return; propagates named failure; no save if domain rejects or load fails | Application |
| `cli.run(service, quantity)` | Service wired, quantity parsed | Maps expected domain and store errors; success output only after service returns | Presentation |

`Store.load()` happens before domain validation in this specimen; if the state is unreadable and the request is invalid, storage failure takes precedence. That is a documented ordering choice, not a general law. The file format is deliberately internal to `FileStore`: ASCII decimal integer with no leading zero (except zero itself), followed by exactly one LF byte. The domain's maximum is checked when constructing `Stock`, not duplicated as a second independent persistence rule. The file is capped at 64 bytes on reads, far more than needed by the accepted representation. The adapter catches specified read, encoding/representation and domain-construction failures, but does not hide arbitrary programming defects.

### 5.3 Traceability matrix before coding

| Requirement | Evidence to design first |
|---|---|
| Correct calculation | 8 − 3 = 5, exactly 8 − 8 = 0; expected values obtained by hand |
| Preserve invariant | Negative stock, bool, oversized stock, invalid quantity and insufficient stock rejected |
| No save on rejection | Recording store remains unchanged and shows zero saves |
| Store substitution | Same load/save suite and same use case run against both adapters |
| File failure classification | Missing, malformed, oversized and out-of-range files; replacement failure with a directory target in scratch space |
| Error visibility | Expected CLI stdout/stderr/status, no success on handled failure, cause retained for local diagnosis |
| Source boundary | Actual imports match an explicit allowlist; deliberate forbidden edge is rejected |
| Safety | Bounded reads, temporary resources cleaned up, no unexpected network or dependencies |

### 5.4 Simpler baseline — one function can be enough

For a one-off trusted script, a direct function may be an adequate design. Run the following standalone demonstration as `simple_baseline.py` in the scratch root. It uses temporary synthetic files. This baseline intentionally assumes valid canonical file state and has limited failure handling; it is not the full target contract.

```python
# simple_baseline.py
from pathlib import Path
from tempfile import TemporaryDirectory


def reserve_from_file(path: Path, quantity: int) -> int:
    available = int(path.read_text(encoding="ascii"))
    if type(quantity) is not int or not 0 < quantity <= available:
        raise ValueError("invalid reservation")
    remaining = available - quantity
    path.write_text(f"{remaining}\n", encoding="ascii")
    return remaining


if __name__ == "__main__":
    with TemporaryDirectory() as folder:
        path = Path(folder) / "stock.txt"
        path.write_text("8\n", encoding="ascii")
        print(reserve_from_file(path, 3))
        try:
            reserve_from_file(path, 6)
        except ValueError:
            print("rejected")
        print(path.read_text(encoding="ascii").strip())
```

Run `python simple_baseline.py`. Expected output:

```text
5
rejected
5
```

The file read, integer conversion, rule, update and persistence live together. This avoids interfaces and additional files, but replacing storage means editing the function; testing the rule needs file setup. `write_text` can truncate an existing file before a later failure; this direct write has no all-or-nothing guarantee. The function also lacks strict stored representation and range validation and does not normalize storage errors. The target specimen below preserves the intended valid reservation behavior and explicitly **adds** stricter validation and a persistence/error policy. Do not claim that all behavior is unchanged by this redesign. In a real legacy refactor, first characterize the existing behavior and obtain agreement for intentional changes; detailed refactoring workflows are taught in Module 23.

## 6. Architecture workflow: from one function to boundaries

Follow this method for an existing or new small component:

1. Write concrete requirements and error contracts, identify the independently changeable concerns, and define one or two plausible change scenarios (not hypothetical requirements without limit).
2. Separate the domain transition from loading/saving and formatting; verify the core on ordinary values.
3. Assign ownership of the use case. Keep the ordering of effects visible, including the decision not to save on rejection.
4. Introduce the narrow port only if there is an actual need (here: two stores and independent testing). Keep domain data separate from storage representation.
5. Implement adapters, each with its own validation, resource handling and failure translation. Verify the same behavioral expectations against each adapter.
6. Assemble concrete components at startup. Avoid storing hidden global instances or importing a concrete adapter inside the service.
7. Write down allowed imports, test representative violations and review the source manually for hidden dependencies.
8. Compare the solution with the direct-function and pure-function-plus-shell alternatives. Keep the simplest design that meets the requirements and document what it does not guarantee.

Before implementing, predict which files change if the output label changes, if the stored integer format becomes JSON, if the minimum allowed reservation changes, and if the system needs concurrent updates. You will revisit this after the guided exercise.

## 7. Guided practical coding — layered stock reservation

**Level:** intermediate. **Objective:** demonstrate a small application with explicit policy, application, storage and presentation boundaries, a real file adapter, a memory substitute and a composition root. **Associated theory:** Sections 2–6; prerequisites and environment are in Section 1. The exercise uses the requirements and contract table in Section 5 unchanged.

### 7.1 Workspace and file structure

In a new empty local directory named `layered-stock-lab`, create the following scratch files manually. They are exercise artifacts, not additions to the curriculum tree. Do not overwrite existing files. You can use `mkdir layered-stock-lab`, `cd layered-stock-lab`, and `mkdir layerdemo` and `mkdir tests` from a shell, or your editor's folder creation tools. Copy each code block into the exact named file; commands below assume this working directory.

```text
layered-stock-lab/
├── simple_baseline.py
├── seed.py
├── layerdemo/
│   ├── __init__.py
│   ├── domain.py
│   ├── application.py
│   ├── infrastructure.py
│   ├── cli.py
│   └── __main__.py
└── tests/
    ├── test_behavior.py
    ├── test_boundaries.py
    └── test_cli.py
```

`stock.txt` will be created locally by `seed.py`. Keep it synthetic. The tests create their own temporary fixtures and never touch the interactive `stock.txt`. `layerdemo` is a regular import package; the workspace is not an installed distribution. A source-tree run works because `python -m layerdemo` is launched from the workspace root. Installation checks belong to Module 22, not this exercise.

### 7.2 Package initialization

```python
# layerdemo/__init__.py
"""Local teaching application for stock reservation."""
```

Keep package initialization uneventful. It does not open files or construct services. Avoid re-exporting concrete infrastructure from this file, which would make ordinary package imports load infrastructure unnecessarily.

### 7.3 Domain — `domain.py`

```python
# layerdemo/domain.py
from dataclasses import dataclass

MAX_STOCK = 1_000_000


class DomainError(ValueError):
    """A requested or constructed domain state violates a business rule."""


@dataclass(frozen=True)
class Stock:
    available: int

    def __post_init__(self) -> None:
        if type(self.available) is not int:
            raise DomainError("stock must be an integer")
        if not 0 <= self.available <= MAX_STOCK:
            raise DomainError("stock outside supported range")


def reserve(stock: Stock, quantity: int) -> Stock:
    """Return the new stock or raise DomainError; do not mutate stock."""
    if type(quantity) is not int or quantity <= 0:
        raise DomainError("quantity must be a positive integer")
    if quantity > stock.available:
        raise DomainError("insufficient stock")
    return Stock(stock.available - quantity)
```

Walkthrough:

- `Stock` stores a single valid domain value. `@dataclass(frozen=True)` generates ordinary value-object methods and prevents normal attribute assignment. This is not a security barrier or a guarantee of deep immutability for arbitrary nested objects; here the field is an immutable integer. `__post_init__` runs after the generated initializer and checks the invariant. The explicit exact-type check excludes `bool`, a subclass of `int`, by policy. Python annotations alone would not enforce this.
- `DomainError` is a narrowly scoped domain exception. The full design of library exception hierarchies is deferred to 16.12.
- `reserve` checks the request, subtracts only after the rule succeeds, then constructs a new valid object. It performs no file access, reads no clock, and makes no CLI assumptions. The valid-input precondition is a `Stock`, not arbitrary untrusted objects; validation of every possible Python object is not this function's responsibility.

Dry run: `Stock(8)` passes both checks. `reserve(Stock(8), 3)` sees a positive integer and enough stock, computes `8 - 3`, and creates `Stock(5)`. If `quantity` is 9, the second guard raises `DomainError`; the original `Stock(8)` still exists unchanged. Exactly 8 produces `Stock(0)`.

### 7.4 Application — contract and use-case orchestration

```python
# layerdemo/application.py
from typing import Protocol

from layerdemo.domain import Stock, reserve


class StoreError(RuntimeError):
    """The storage contract could not be fulfilled."""


class Store(Protocol):
    """Sequential access to initialized stock; no concurrent-write guarantee."""

    def load(self) -> Stock:
        """Return current valid stock or raise StoreError."""
        ...

    def save(self, stock: Stock) -> None:
        """Persist stock for later loads or raise StoreError."""
        ...


class ReservationService:
    def __init__(self, store: Store) -> None:
        self._store = store

    def reserve(self, quantity: int) -> Stock:
        current = self._store.load()
        updated = reserve(current, quantity)
        self._store.save(updated)
        return updated
```

`Store` names the operations the use case needs. The method bodies contain `...` (the Ellipsis literal used here as a placeholder); use actual conforming objects, not a `Store` instance or a subclass with unimplemented methods. The protocol deliberately does not expose `open`, `close`, `query`, paths, serialization or CLI flags. `StoreError` communicates an operational failure without requiring policy code to import a concrete file exception.

`ReservationService` stores the supplied object reference. Its `reserve` method calls the imported domain function `reserve` (the unqualified name inside the method refers to the module-level imported function, not the method on `self`). If load raises, execution does not reach the rule or save. If the rule raises, save does not execute. If save raises, the return is not executed. Thus success is announced only after the storage call reports success. The service does not catch a broad exception and substitute a misleading zero or success result.

This application class is not mandatory for all programs. A function `reserve_with_store(store, quantity)` would express the same orchestration and may be simpler. The class is used to make collaborator ownership visible across repeated calls.

### 7.5 Infrastructure — two real implementations

```python
# layerdemo/infrastructure.py
from pathlib import Path
import re
from tempfile import TemporaryDirectory

from layerdemo.application import StoreError
from layerdemo.domain import DomainError, Stock


class MemoryStore:
    def __init__(self, stock: Stock) -> None:
        self._stock = stock

    def load(self) -> Stock:
        return self._stock

    def save(self, stock: Stock) -> None:
        self._stock = stock


class FileStore:
    """Store one value in a trusted local file, for sequential use only."""

    def __init__(self, path: Path) -> None:
        self._path = path

    def load(self) -> Stock:
        try:
            with self._path.open("rb") as stream:
                raw = stream.read(65)
        except OSError as exc:
            raise StoreError("could not read stock") from exc

        if len(raw) > 64 or re.fullmatch(rb"(?:0|[1-9][0-9]*)\n", raw) is None:
            raise StoreError("invalid stored stock representation")
        try:
            return Stock(int(raw[:-1]))
        except DomainError as exc:
            raise StoreError("invalid stored stock value") from exc

    def save(self, stock: Stock) -> None:
        payload = f"{stock.available}\n".encode("ascii")
        try:
            # Use a sibling temporary directory on the target filesystem.
            with TemporaryDirectory(dir=self._path.parent, prefix=".stock-") as folder:
                staged = Path(folder) / "next-stock.txt"
                staged.write_bytes(payload)
                staged.replace(self._path)
        except OSError as exc:
            raise StoreError("could not save stock; inspect state before retry") from exc
```

**Memory implementation:** initialization takes a valid value. Load returns it, and save replaces the internal reference. The stored value survives for the lifetime of this object, not process restarts. Sharing `Stock` references is safe for normal use here because it is an immutable value with one integer field. If the value contained mutable members, the aliasing contract would need reconsideration.

**File implementation:** the constructor records the path, without reading or writing. Each load opens a binary stream in a context manager, requests at most 65 bytes, and closes the stream. The extra byte allows rejecting a file larger than the 64-byte bound without loading its entire contents into the returned value. Buffered I/O may fetch more bytes internally; the bound applies to the bytes delivered to the parser. The regular expression accepts exactly the internal ASCII representation, without whitespace variants or non-ASCII digits. The 64-byte bound also limits numeric conversion work. `Stock` is responsible for the business range. Corrupt representation is not treated as zero. A file containing `1000001\n` matches the representation but fails the domain range; the adapter translates that failure into `StoreError` with the original `DomainError` as its cause. `raise ... from exc` retains diagnostic information while presenting an appropriate outer contract.

**Save mechanism:** create a temporary directory under the trusted target parent; write the complete byte representation to a new staging file; close the staging file; replace the target with that staged file; exit the context to clean the temporary directory. Using binary bytes produces a literal LF on Windows and POSIX instead of relying on text newline translation. On POSIX, successful rename/replace is atomic as a namespace operation where the filesystem supports the required semantics. This is not a proof of power-loss durability, preservation of file metadata, cross-platform crash behavior, secure file access, or an atomic read-modify-write transaction. The destination is intentionally replaced; never give the program a path to a file you want to preserve. Permission changes, concurrent writers, cleanup errors and crashes require a more explicit operational policy. A cleanup failure after replacement can mean that `save` reports a failure after state changed. Treat failure as uncertain state unless a stronger storage contract is established. Do not automatically retry a reservation that might already have been saved.

The store contract covers calls using valid `Stock` objects in trusted, sequential use. It does not specify behavior for callers passing arbitrary objects, malicious directories, symlinks, special files, concurrent processes or a changing working directory. The specimen has no defense against those conditions. Saving directly to an absent destination can create it if the directory exists; the intended service path always loads initialized stock first. A missing stock file is an error for the CLI use case, not a request to create new stock.

Neither implementation inherits `Store`. Structural conformance is sufficient; later static checks may verify compatible signatures. The infrastructure module imports the port's error and the domain value, not the reverse. Combining both adapters in one small module keeps the exercise compact; if a future file implementation pulls in large dependencies, split it into separate infrastructure modules and revise the import policy.

### 7.6 Presentation — command parsing and outcome mapping

```python
# layerdemo/cli.py
import argparse
from pathlib import Path
import sys

from layerdemo.application import ReservationService, StoreError
from layerdemo.domain import DomainError


def parse_args(argv: list[str] | None = None) -> argparse.Namespace:
    parser = argparse.ArgumentParser(description="Reserve synthetic stock")
    parser.add_argument("path", type=Path, help="existing scratch stock file")
    parser.add_argument("quantity", type=int, help="positive reservation quantity")
    return parser.parse_args(argv)


def run(service: ReservationService, quantity: int) -> int:
    try:
        updated = service.reserve(quantity)
    except DomainError as exc:
        print(f"request rejected: {exc}", file=sys.stderr)
        return 2
    except StoreError as exc:
        print(f"storage failure: {exc}", file=sys.stderr)
        return 1
    print(f"remaining={updated.available}")
    return 0
```

`argparse` parses two positional tokens. With `argv=None` it uses command-line arguments; when provided a list it parses that list, enabling controlled invocation. `type=int` handles lexical conversion but does not decide whether a quantity is positive. `Path` is a path object, not an opened resource. Parser errors normally raise `SystemExit(2)` and write a usage diagnostic to stderr. Help exits successfully before the composition root creates a store. `run` maps only the named expected failures. A programming error such as an unexpected `AttributeError` is not silently reported as a normal business rejection. For this local application, handled error messages are fixed by our code; raw underlying exceptions and paths are not printed by `run`. Authorized debugging can inspect exception causes separately. Output-stream failures such as a broken pipe after the save are outside this demonstration's contract; they are another example of why reporting and persistence are not a single atomic action.

### 7.7 Composition root — application assembly

```python
# layerdemo/__main__.py
from layerdemo.application import ReservationService
from layerdemo.cli import parse_args, run
from layerdemo.infrastructure import FileStore


def main(argv: list[str] | None = None) -> int:
    args = parse_args(argv)
    store = FileStore(args.path)
    service = ReservationService(store)
    return run(service, args.quantity)


if __name__ == "__main__":
    raise SystemExit(main())
```

The root is allowed to import concrete infrastructure because construction is its responsibility. `main` builds the store after parsing, connects it to the service, and delegates presentation execution. `SystemExit(main())` converts the returned integer to a process exit code. Importing `layerdemo.__main__` defines `main` but does not execute it because the guard is false during a normal import. Run the package with `python -m layerdemo`, not `python layerdemo/__main__.py`; the latter is a different execution context and is not our supported invocation. Nothing in the domain or application needs to know how this process was started.

### 7.8 Prepare a fixture and execute

```python
# seed.py
from pathlib import Path


if __name__ == "__main__":
    # Exclusive creation prevents overwriting an existing practice fixture.
    with Path("stock.txt").open("xb") as stream:
        stream.write(b"8\n")
```

Run `python seed.py` once from the new workspace, then `python -m layerdemo stock.txt 3`. Expected stdout and state: `remaining=5`, exit status 0, file contains `5` followed by LF. Run `python -m layerdemo stock.txt 6`; expected stderr `request rejected: insufficient stock`, exit status 2, file unchanged. Run `python -m layerdemo stock.txt 5`; expected stdout `remaining=0`, exit status 0. Run `python -m layerdemo stock.txt 1`; expect rejection, state remains 0. Run `python -m layerdemo missing.txt 1` (ensure the file does not exist in the scratch directory); expect stderr `storage failure: could not read stock`, exit 1, no file created. Run `python -m layerdemo stock.txt abc`; expect a parser diagnostic and exit 2, without a save. Error formatting from the parser can vary with Python version. `python -m layerdemo --help` is read-only and should exit 0.

In POSIX shells inspect the exit status immediately using `echo $?`; in PowerShell use `$LASTEXITCODE`; in cmd use `echo %ERRORLEVEL%`. Do not run another command first. To rerun with stock 8, create a new disposable workspace or deliberately restore only your own synthetic fixture. `seed.py` refuses to overwrite it. No cleanup command that recursively deletes arbitrary paths is required; close the editor and remove only the scratch folder you created when ready.

### 7.9 Execution trace and data transformation

| Step | Component | Input | Result | Effect |
|---:|---|---|---|---|
| 1 | Root/CLI parser | `stock.txt`, `3` | Path and integer 3 | Parses input |
| 2 | Root | Path | FileStore + service | Object construction only |
| 3 | Service/Store | No load args | `b"8\n"` → `Stock(8)` | Open/read/close file |
| 4 | Domain | Stock(8), 3 | Stock(5) | Pure transition |
| 5 | Service/Store | Stock(5) | Save reports success | Stage bytes, replace file, clean up |
| 6 | CLI | Stock(5) | `remaining=5` | Stdout |
| 7 | Root | 0 | Successful exit | Process exit |

On insufficient stock, step 4 raises; steps 5 and successful 6 never happen. On a storage error during step 3, the rule is not executed. On save error, CLI reports failure; the final state must be inspected if uncertain. The service calls across a boundary, but the file data representation never enters the policy.

### 7.10 Replace infrastructure without editing domain or service

From the same scratch root, run this standalone snippet by copying it into `memory_demo.py` (a temporary exercise file only):

```python
# memory_demo.py
from layerdemo.application import ReservationService
from layerdemo.domain import Stock
from layerdemo.infrastructure import MemoryStore


if __name__ == "__main__":
    store = MemoryStore(Stock(8))
    service = ReservationService(store)
    print(service.reserve(3).available)
    print(store.load().available)
```

Expected output from `python memory_demo.py`:

```text
5
5
```

The same `ReservationService` and domain code run unchanged. The new root selects a different adapter. No synthetic file is used. The implementations are substitutable for the stated sequential contract, not for every conceivable property: one preserves state across new objects using the same path, the other is limited to its own object. If persistence across restarts becomes a use-case requirement, memory may be a test double rather than an acceptable production replacement.

## 8. Automated testing and architectural verification

Test behavior and structure separately. A codebase can satisfy every allowed import while producing incorrect stock, and it can calculate correctly while depending on forbidden infrastructure. Neither check replaces the other. The exercises below use `unittest`, temporary local files and subprocesses. Expected values were derived from the specified requirements, not from the implementation under test.

### 8.1 Behavioral tests: domain, stores and service

Copy the following file exactly. The same store checks are applied to both real adapters using subtests. `RecordingStore` is a narrowly scoped test double used to observe coordination, not to replace the real file contract suite.

```python
# tests/test_behavior.py
from pathlib import Path
from tempfile import TemporaryDirectory
import unittest

from layerdemo.application import ReservationService, StoreError
from layerdemo.domain import DomainError, Stock, reserve
from layerdemo.infrastructure import FileStore, MemoryStore


class DomainTests(unittest.TestCase):
    def test_reservation_preserves_original(self):
        original = Stock(8)
        self.assertEqual(reserve(original, 3), Stock(5))
        self.assertEqual(original, Stock(8))

    def test_reserve_all(self):
        self.assertEqual(reserve(Stock(8), 8), Stock(0))

    def test_stock_boundaries(self):
        self.assertEqual(Stock(0).available, 0)
        self.assertEqual(Stock(1_000_000).available, 1_000_000)

    def test_invalid_stock(self):
        for bad in (-1, 1_000_001, True, 1.5, "3"):
            with self.subTest(bad=bad):
                with self.assertRaises(DomainError):
                    Stock(bad)

    def test_invalid_quantity(self):
        for bad in (0, -1, True, 1.5, "2", 9):
            with self.subTest(bad=bad):
                with self.assertRaises(DomainError):
                    reserve(Stock(8), bad)

    def test_zero_stock_rejects_positive_reservation(self):
        with self.assertRaises(DomainError):
            reserve(Stock(0), 1)


class StoreContractTests(unittest.TestCase):
    def setUp(self):
        self.folder = TemporaryDirectory()
        self.addCleanup(self.folder.cleanup)
        self.path = Path(self.folder.name) / "stock.txt"
        self.path.write_bytes(b"8\n")
        self.stores = {
            "memory": MemoryStore(Stock(8)),
            "file": FileStore(self.path),
        }

    def test_initial_load(self):
        for name, store in self.stores.items():
            with self.subTest(store=name):
                self.assertEqual(store.load(), Stock(8))

    def test_round_trip_and_overwrite(self):
        for name, store in self.stores.items():
            with self.subTest(store=name):
                self.assertIsNone(store.save(Stock(4)))
                self.assertEqual(store.load(), Stock(4))
                store.save(Stock(0))
                self.assertEqual(store.load(), Stock(0))

    def test_maximum_round_trip(self):
        for name, store in self.stores.items():
            with self.subTest(store=name):
                store.save(Stock(1_000_000))
                self.assertEqual(store.load(), Stock(1_000_000))

    def test_service_substitution(self):
        for name, store in self.stores.items():
            with self.subTest(store=name):
                service = ReservationService(store)
                self.assertEqual(service.reserve(3), Stock(5))
                self.assertEqual(service.reserve(5), Stock(0))
                self.assertEqual(store.load(), Stock(0))

    def test_rejected_reservation_preserves_state(self):
        for name, store in self.stores.items():
            with self.subTest(store=name):
                with self.assertRaises(DomainError):
                    ReservationService(store).reserve(9)
                self.assertEqual(store.load(), Stock(8))

    def test_file_state_visible_to_new_adapter(self):
        self.stores["file"].save(Stock(3))
        self.assertEqual(FileStore(self.path).load(), Stock(3))
        self.assertEqual(self.path.read_bytes(), b"3\n")
        self.assertEqual(list(self.path.parent.glob(".stock-*")), [])


class FileFailureTests(unittest.TestCase):
    def setUp(self):
        self.folder = TemporaryDirectory()
        self.addCleanup(self.folder.cleanup)
        self.path = Path(self.folder.name) / "stock.txt"

    def test_missing_file_translates_and_preserves_cause(self):
        with self.assertRaises(StoreError) as caught:
            FileStore(self.path).load()
        self.assertIsInstance(caught.exception.__cause__, FileNotFoundError)
        self.assertFalse(self.path.exists())

    def test_malformed_representation(self):
        for bad in (b"", b"eight\n", b"08\n", b"-1\n", b"8", b"8\r\n", b"\xff\n"):
            with self.subTest(bad=bad):
                self.path.write_bytes(bad)
                with self.assertRaises(StoreError):
                    FileStore(self.path).load()
                self.assertEqual(self.path.read_bytes(), bad)

    def test_oversized_representation(self):
        raw = b"9" * 65 + b"\n"
        self.path.write_bytes(raw)
        with self.assertRaises(StoreError):
            FileStore(self.path).load()
        self.assertEqual(self.path.read_bytes(), raw)

    def test_out_of_range_state_translates_domain_error(self):
        self.path.write_bytes(b"1000001\n")
        with self.assertRaises(StoreError) as caught:
            FileStore(self.path).load()
        self.assertIsInstance(caught.exception.__cause__, DomainError)

    def test_replace_failure_cleans_up_staging_directory(self):
        # A regular file cannot replace this directory on the intended local OS.
        self.path.mkdir()
        with self.assertRaises(StoreError) as caught:
            FileStore(self.path).save(Stock(4))
        self.assertIsInstance(caught.exception.__cause__, OSError)
        self.assertTrue(self.path.is_dir())
        self.assertEqual(list(self.path.parent.glob(".stock-*")), [])


class RecordingStore:
    def __init__(self, failure: str | None = None) -> None:
        self.stock = Stock(8)
        self.failure = failure
        self.events: list[str] = []

    def load(self) -> Stock:
        self.events.append("load")
        if self.failure == "load":
            raise StoreError("simulated load failure")
        return self.stock

    def save(self, stock: Stock) -> None:
        self.events.append("save")
        if self.failure == "save":
            raise StoreError("simulated save failure")
        self.stock = stock


class ApplicationTests(unittest.TestCase):
    def test_successful_order(self):
        store = RecordingStore()
        self.assertEqual(ReservationService(store).reserve(3), Stock(5))
        self.assertEqual(store.events, ["load", "save"])
        self.assertEqual(store.stock, Stock(5))

    def test_rejection_does_not_save(self):
        store = RecordingStore()
        with self.assertRaises(DomainError):
            ReservationService(store).reserve(9)
        self.assertEqual(store.events, ["load"])
        self.assertEqual(store.stock, Stock(8))

    def test_load_failure_stops_before_save(self):
        store = RecordingStore("load")
        with self.assertRaises(StoreError):
            ReservationService(store).reserve(3)
        self.assertEqual(store.events, ["load"])

    def test_save_failure_propagates(self):
        store = RecordingStore("save")
        with self.assertRaises(StoreError):
            ReservationService(store).reserve(3)
        self.assertEqual(store.events, ["load", "save"])
        # This test double fails before mutating; real stores may have other semantics.
        self.assertEqual(store.stock, Stock(8))

    def test_load_failure_takes_precedence_over_invalid_quantity(self):
        store = RecordingStore("load")
        with self.assertRaises(StoreError):
            ReservationService(store).reserve(0)
        self.assertEqual(store.events, ["load"])
```

`setUp` creates a fresh fixture for each test. `addCleanup` registers cleanup so temporary directories are removed even on test failure under normal test-runner operation. The negative-type tests intentionally pass incompatible values to test runtime rejection, which a static type checker may correctly flag. Keep those tests intact; type-check the production modules separately or use narrowly documented expected-negative fixtures, not blanket suppressions. The contract suite checks substitution for valid sequential use. The file-specific tests verify behavior that only the file adapter has; memory has no missing path. A simulated failure with `RecordingStore` tests service ordering, not actual filesystem failure. The real replacement failure checks a local filesystem path, but cannot establish behavior on every filesystem or under power loss.

### 8.2 Structural tests: explicit import policy

A simple architecture checker can verify a deliberately small source policy. It parses files into abstract syntax trees (ASTs, representations of Python syntax) rather than importing modules. `ast.walk` traverses the tree and includes import statements nested in functions or conditional blocks. This exercise requires direct absolute imports, exact module names, and a fixed allowlist of imported modules including standard library dependencies. It rejects relative imports by local convention to make the checker easy to understand; relative imports are not generally wrong.

```python
# tests/test_boundaries.py
import ast
from pathlib import Path
import unittest

ROOT = Path(__file__).resolve().parents[1] / "layerdemo"
ALLOWED = {
    "__init__": set(),
    "domain": {"dataclasses"},
    "application": {"typing", "layerdemo.domain"},
    "infrastructure": {
        "pathlib", "re", "tempfile", "layerdemo.application", "layerdemo.domain",
    },
    "cli": {"argparse", "pathlib", "sys", "layerdemo.application", "layerdemo.domain"},
    "__main__": {"layerdemo.application", "layerdemo.cli", "layerdemo.infrastructure"},
}


def violations(module: str, source: str) -> list[str]:
    allowed = ALLOWED[module]
    found: list[str] = []
    for node in ast.walk(ast.parse(source)):
        if isinstance(node, ast.Import):
            for alias in node.names:
                if alias.name not in allowed:
                    found.append(alias.name)
        elif isinstance(node, ast.ImportFrom):
            if node.level:
                found.append("relative import")
            elif node.module not in allowed:
                found.append(node.module or "unknown module")
    return found


class BoundaryTests(unittest.TestCase):
    def test_all_expected_modules_exist_and_imports_are_allowed(self):
        paths = sorted(ROOT.glob("*.py"))
        self.assertEqual({p.stem for p in paths}, set(ALLOWED))
        for path in paths:
            with self.subTest(module=path.stem):
                self.assertEqual(violations(path.stem, path.read_text(encoding="utf-8")), [])

    def test_domain_cannot_import_file_adapter(self):
        self.assertEqual(
            violations("domain", "from layerdemo.infrastructure import FileStore"),
            ["layerdemo.infrastructure"],
        )

    def test_function_local_import_is_detected(self):
        source = "def load():\n    import layerdemo.infrastructure\n"
        self.assertEqual(violations("application", source), ["layerdemo.infrastructure"])

    def test_relative_import_is_rejected_by_this_policy(self):
        self.assertEqual(violations("domain", "from . import cli"), ["relative import"])

    def test_unapproved_standard_library_import_is_detected(self):
        self.assertEqual(violations("domain", "import pathlib"), ["pathlib"])

    def test_valid_imports_are_accepted(self):
        self.assertEqual(violations("application", "from typing import Protocol\n"
                                    "from layerdemo.domain import Stock"), [])
```

The first test compares actual top-level `.py` files with the intended module inventory before checking imports. That prevents a missing or additional top-level source file from silently bypassing this check. The allowlist is a local exercise convention; when a new legitimate dependency is needed, review why and update the policy deliberately. Avoid allowing arbitrary imports merely to obtain green tests.

**Limitations:** this checker checks the syntactic module names of ordinary import statements in the six top-level modules. It does not verify which symbol is imported or used, dynamic imports, re-exported capabilities, builtin `open`, indirect side effects, monkeypatching, nested directories, dependency cycles inside external packages or arbitrary runtime behavior. An allowed module could itself do inappropriate work. AST parsing alone does not prove code can execute. Manual review of calls, module initialization, resource access and contracts remains necessary. This is not a security scanner, a sandbox, or a general Python architecture validator.

### 8.3 Composition and CLI tests

These tests launch the same package invocation a learner uses. They run from the scratch project root and pass the path of a file inside a fresh temporary directory. `sys.executable` selects the currently running interpreter; `subprocess.run` receives a list of arguments and does not invoke a shell. Timeout bounds the wait; no network or untrusted command is used.

```python
# tests/test_cli.py
from contextlib import redirect_stderr, redirect_stdout
from io import StringIO
from pathlib import Path
import subprocess
import sys
from tempfile import TemporaryDirectory
import unittest

from layerdemo.application import ReservationService, StoreError
from layerdemo.cli import run
from layerdemo.domain import Stock

ROOT = Path(__file__).resolve().parents[1]


class SaveFailingStore:
    def load(self) -> Stock:
        return Stock(8)

    def save(self, stock: Stock) -> None:
        raise StoreError("simulated save failure")


class CLITests(unittest.TestCase):
    def setUp(self):
        self.folder = TemporaryDirectory()
        self.addCleanup(self.folder.cleanup)
        self.path = Path(self.folder.name) / "stock.txt"
        self.path.write_bytes(b"8\n")

    def invoke(self, *args: str) -> subprocess.CompletedProcess[str]:
        return subprocess.run(
            [sys.executable, "-m", "layerdemo", str(self.path), *args],
            cwd=ROOT,
            capture_output=True,
            text=True,
            timeout=10,
            check=False,
        )

    def test_real_composition_success(self):
        result = self.invoke("3")
        self.assertEqual(result.returncode, 0)
        self.assertEqual(result.stdout, "remaining=5\n")
        self.assertEqual(result.stderr, "")
        self.assertEqual(self.path.read_bytes(), b"5\n")

    def test_domain_error_exit_and_no_write(self):
        result = self.invoke("9")
        self.assertEqual(result.returncode, 2)
        self.assertEqual(result.stdout, "")
        self.assertIn("request rejected: insufficient stock", result.stderr)
        self.assertEqual(self.path.read_bytes(), b"8\n")

    def test_nonpositive_quantity_does_not_save(self):
        result = self.invoke("0")
        self.assertEqual(result.returncode, 2)
        self.assertEqual(result.stdout, "")
        self.assertIn("quantity must be a positive integer", result.stderr)
        self.assertEqual(self.path.read_bytes(), b"8\n")

    def test_save_failure_is_reported_without_success(self):
        out, err = StringIO(), StringIO()
        service = ReservationService(SaveFailingStore())
        with redirect_stdout(out), redirect_stderr(err):
            result = run(service, 3)
        self.assertEqual(result, 1)
        self.assertEqual(out.getvalue(), "")
        self.assertIn("storage failure: simulated save failure", err.getvalue())

    def test_parser_error_does_not_save(self):
        result = self.invoke("abc")
        self.assertEqual(result.returncode, 2)
        self.assertEqual(result.stdout, "")
        self.assertTrue(result.stderr)
        self.assertEqual(self.path.read_bytes(), b"8\n")

    def test_missing_state_exit_and_no_file_created(self):
        self.path.unlink()
        result = self.invoke("1")
        self.assertEqual(result.returncode, 1)
        self.assertEqual(result.stdout, "")
        self.assertIn("storage failure: could not read stock", result.stderr)
        self.assertNotIn(str(self.path), result.stderr)
        self.assertFalse(self.path.exists())

    def test_corrupt_state_exit_and_no_write(self):
        self.path.write_bytes(b"invalid\n")
        result = self.invoke("1")
        self.assertEqual(result.returncode, 1)
        self.assertEqual(result.stdout, "")
        self.assertIn("storage failure: invalid stored stock representation", result.stderr)
        self.assertEqual(self.path.read_bytes(), b"invalid\n")

    def test_import_is_quiet_and_does_not_touch_fixture(self):
        result = subprocess.run(
            [sys.executable, "-c", "import layerdemo.__main__"],
            cwd=ROOT, capture_output=True, text=True, timeout=10, check=False,
        )
        self.assertEqual(result.returncode, 0)
        self.assertEqual(result.stdout, "")
        self.assertEqual(result.stderr, "")
        self.assertEqual(self.path.read_bytes(), b"8\n")
```

The success test verifies actual composition, domain calculation, file adapter and CLI output together. The save-failure test calls `run` directly with a deliberately failing store and temporary in-memory streams: it verifies presentation behavior for a simulated failure, not a real storage crash. `redirect_stdout` and `redirect_stderr` temporarily replace process-global streams; use them only in this sequential test and let the context managers restore them. The import test checks quiet import and the chosen fixture; it does not prove the absence of all possible side effects, so inspect initialization code too. The tests do not rely on exact parser phrasing. They use a controlled working directory, and their temporary data is separate from the interactive run.

### 8.4 Execute and inspect the suite

From the scratch root run:

```bash
python -m unittest discover -s tests -v
```

Expected: 36 test methods pass (`OK`; subtests are not counted as separate test methods). Record your actual exit code and summary; any failing subtest must be diagnosed, not hidden. A `-v` run displays method names, so you can map a failure back to its contract. Use `python -m unittest discover -s tests -p 'test_boundaries.py' -v` to focus on import-policy tests; in cmd use double quotes around the pattern. `python -O -m unittest discover -s tests -v` can additionally check that ordinary domain validation is not removed by optimized mode. `-O` does not propagate automatically to child subprocesses that launch a separate interpreter without that flag; do not label the entire process tree optimized merely because the parent was. No runtime validation relies on Python `assert` statements.

If Ruff and mypy are already approved and available in your project environment, use the existing Module 08 configuration and record their versions and results separately. Type-check production modules, not the intentionally invalid test fixtures, unless your configured negative-test strategy handles them explicitly. Do not install unreviewed tools merely to complete this local exercise. A syntax check, lint pass or static type check is distinct from behavioral tests and boundary verification.

### 8.5 Deliberate defect experiment (guided)

In your scratch copy, not any approved curriculum file, save a copy of `domain.py` or use your local Git history. Change only the insufficient-stock condition from `quantity > stock.available` to `quantity >= stock.available`. Predict the effect: a reservation of exactly the available stock will be incorrectly rejected. Run the full test suite. It should fail the domain reserve-all test and service cases that reserve the last unit. Restore the original condition, then run the suite again. Never weaken a test to accommodate the mutation. Record which tests detected the defect and why.

Next, temporarily add `from layerdemo.infrastructure import FileStore` at the **end** of `domain.py` in the scratch copy. Run the structural tests alone (they parse source without importing the application). Expect a failure pointing to `layerdemo.infrastructure`. Restore the file and run the full suite again. Do not deliberately execute the invalid import graph; the structural test is sufficient and avoids accidental circular-import side effects. The independent negative-source tests also show function-local import detection. Record the actual failing exit code and successful restored exit code; a failing deliberately broken variant is evidence of defect detection, not a passing mutated application.

### 8.6 Contract-to-test trace and debugging workflow

| Failure | First diagnostic step | Expected owner / corrective action |
|---|---|---|
| Wrong arithmetic or rejects exact stock | Run domain tests; inspect guard and boundary values | Domain; do not add a workaround in CLI |
| Memory works, file fails | Run adapter conformance and file failure tests; inspect bytes and exception cause | Infrastructure; do not edit reservation policy |
| Missing file becomes zero | Test missing state and unchanged path | Adapter must preserve error contract, never invent a default |
| CLI prints success after failure | Inspect service save order and `run` error mapping | Application/presentation; no success before save reports completion |
| `ModuleNotFoundError: layerdemo` | Record cwd and active interpreter; confirm files exist | Source layout/invocation; run `-m` from scratch root |
| Architecture test rejects new import | Inspect dependency graph, ask why the dependency is needed | Move mechanism outward or explicitly review policy change |
| File save raises StoreError | Inspect `__cause__` locally and actual scratch state; check path/parent permissions | Infrastructure; do not blindly retry or elevate permissions |
| Test suite reports zero tests | Check `-s tests`, `test_*.py` naming and cwd | Verification harness; zero tests is not evidence of correctness |

A failed test provides a location, not necessarily the root cause. Reproduce a minimal failure, identify the violated contract, fix the responsible component, review the diff and rerun both focused and full checks. A `StoreError` from a cleanup failure may not mean the file is unchanged; inspect before retrying. Do not catch every exception merely to produce the expected exit status.

### 8.7 Guided exercise acceptance

Keep the original source graph and exact contract table, your own dry run, test command/output, failure experiment and restored results. Confirm the two adapters use the same domain and service implementation, that missing/corrupt state never becomes a fabricated value, and that actual composition is tested through the real entry path. Explain the import-policy limitations and why transaction safety is not established. If checks fail, remediate before advancing. Record environment and tool versions; `Not run` is a valid status for unavailable checks, not a pass.

## 9. Advanced reasoning: architecture choices and limits

### 9.1 Transaction ownership and concurrent updates

`load → reserve → save` is an operation sequence; it is not inherently atomic. Suppose stock is 8 and two callers both read 8 before either saves. Caller A reserves 5 and computes 3; caller B reserves 4 and computes 4. Each sees sufficient stock independently. If A saves 3 and B subsequently saves 4, the final value is 4 even though the combined reservation requests total 9. This is a lost update and an overselling risk. Atomic replacement of individual file contents cannot fix the multi-step race.

Our contract explicitly restricts operation to a single sequential caller. A concurrent use case would need a changed contract: for example, an atomic conditional update, versioned compare-and-swap, or a transaction with a suitable isolation/locking policy. The application must define the scope of a reservation and what failure/retry means. The infrastructure implements the concrete mechanism and translates conflicts. The domain still owns the invariant, but the architecture must ensure that the checked state is the state actually updated. A database transaction is not automatically sufficient without correct isolation/conditions. Do not implement concurrency or distributed transactions in this lesson; those mechanisms belong to later concurrency, database, backend and production disciplines. Identify the requirement and boundary that would have to change.

A second problem: suppose saving succeeds but the process crashes before printing success. A client may not know whether the operation happened. Repeating it could reserve again. Idempotency keys, durable operation records and recovery policies are examples of possible future solutions. They are not provided here and should not be advertised as part of the design. The CLI's error status is a local reporting contract, not a guarantee of rollback or exactly-once behavior.

### 9.2 Resource ownership and operational failures

| Resource or responsibility | Owner in the specimen | Lifetime or limitation |
|---|---|---|
| Domain value | Domain / callers | Immutable-in-normal-use; no open resources |
| Store instance | Composition root | Constructed per CLI invocation; no persistent open handle |
| File read stream | FileStore.load | Closed by context manager, including normal exceptional paths |
| Staging directory/file | FileStore.save | Temporary directory cleanup on normal context exit; crash may leave residue |
| Ordering of read/rule/write | Application service | Sequential only; no transaction across separate calls |
| User-facing success/error | CLI | Output after store reports success; stream failure is separate |
| Recovery after uncertain save | Operator/caller in this teaching example | Inspect trusted scratch state; do not auto-retry |

For a real database adapter, decide who owns a connection/session, who commits, who rolls back and who closes it. If a use case spans multiple repositories, independent `save()` calls may produce partial success. Transaction boundaries should reflect the business operation rather than an arbitrary folder boundary. A transaction manager or Unit of Work is a possible later abstraction, not required here. A shared process-global connection with no lifecycle is not a good substitute for explicit ownership.

### 9.3 Alternative designs and trade-off table

| Design | Appropriate when | Benefits | Costs / failure modes |
|---|---|---|---|
| Combined function | One-off script, stable mechanism, modest consequence of failure | Few moving pieces, easy to read end-to-end | Business tests require I/O; storage changes touch policy; direct write risk |
| Pure domain function + shell | Single storage mechanism but reusable calculation | Simple testable policy, few interfaces | Shell may grow; replacing storage might require changing orchestration |
| Narrow Store port + service (this specimen) | Two real storage mechanisms and a use case with stable meaning | Shared contract tests, explicit dependency, substitution and error mapping | More modules, types and coordination; port can be too weak for new semantics |
| Feature-oriented modules with internal layers | Many business features with independent change patterns | Locality of changes within feature | Shared contracts and cross-feature coordination still require design |
| Separate network services | Independently deployable components genuinely required | Different scaling/lifecycle possibilities | Network, consistency, authentication and operational overhead; out of scope |

Do not divide a trivial wrapper into four layers solely to satisfy a diagram. If every application method only forwards one call unchanged, ask whether the layer earns its existence. If a small feature change consistently edits every layer, a horizontal separation may be hurting locality; organize by feature where appropriate while retaining meaningful boundaries within each feature. Do not centralize all features into one massive `services.py` or a `utils.py` that imports everything. Boundary decisions should follow coupling, cohesion and change evidence.

### 9.4 Change-impact analysis

| New requirement | Expected change in current specimen | Justification / caveat |
|---|---|---|
| Print `stock_remaining` instead of `remaining` | CLI and presentation tests | Presentation contract changes; domain untouched |
| Store JSON instead of ASCII | FileStore, adapter-specific tests, data migration | Domain/service unchanged if port semantics stay stable; existing stored representation is a compatibility obligation |
| Minimum request becomes 2 | Domain and behavior tests; update docs | Domain rule; no reason to rewrite adapters |
| Add a notebook interface | New presentation/assembly in a scratch extension | Reuse domain and service; maintain error semantics |
| Need concurrent updates | Port, service, infrastructure and tests, potentially policy assumptions | Existing sequential contract insufficient; not a cosmetic adapter swap |
| Add a new field that changes business meaning | Possibly all layers and migration | Layering reduces accidental coupling, not unavoidable propagation of a real requirement |

Source lines changed, files touched and test setup complexity can help compare alternatives in a controlled exercise. They are not universal design metrics; fewer files or fewer lines do not prove better architecture. Estimate maintenance and operational cost based on actual changes, measure runtime if it matters, and keep evidence.

### 9.5 Performance and resource considerations

For the bounded teaching values, the domain validation and subtraction use a fixed number of bounded-size integer operations, so their cost is effectively O(1) in this model. For arbitrary-precision unbounded integers, arithmetic cost depends on integer bit length; the explicit bound prevents that issue here. MemoryStore load/save involve returning or changing one reference, O(1) for this value. FileStore passes at most 65 bytes to the validation step, so parsing time and data memory are bounded by a constant in this specimen (ordinary stream buffering adds its own overhead); file-open, write, replacement and cleanup latency depend on the OS and filesystem. There is no latency guarantee or throughput benchmark. Adding layers introduces function calls and potentially extra allocation/conversion, but whether that matters must be measured with a representative workload. A file call often costs more than a simple in-process arithmetic call; do not claim a measured speedup without measurement. Streaming, batching, async and performance tuning are subsequent topics, not automatic solutions to architectural coupling.

### 9.6 A small design decision note (not the formal ADR template)

**Context:** need a testable reservation rule and two interchangeable sequential stores. **Options:** direct file function; pure function plus file shell; narrow storage contract and service. **Decision:** use the third option for this exercise, with immutable domain values and manual startup wiring. **Positive consequences:** isolated policy, consistent store contract tests, explicit failure flow. **Negative consequences:** extra modules and contract to maintain; sequential load/save cannot support concurrent updates. **Validation:** same behavioral suite for both stores, real composition tests, forbidden import detection and deliberate defect detection. **Reconsider:** remove the service class if the operation stays trivial; revisit the port if atomic updates or stronger durability are required. Formal Architecture Decision Records are taught in 16.16.

### 9.7 Code review questions and common mistakes

- Is the domain importing the CLI or concrete storage because it needs a business concept, or because an implementation detail leaked inward?
- Does the service perform legitimate coordination or merely forward every method call? Could a plain function meet the requirement?
- Does the port express the needs of its consumer, including error and update semantics, or mirror the entire database SDK?
- Does the concrete implementation preserve behavioral substitutability rather than just method names? Are tests run against a real adapter as well as a double?
- Is validation enforced at the appropriate boundary, with no duplicate contradictory policy? Are operational exceptions translated and causes preserved?
- Is a context manager used for resources, and is cleanup behavior distinguished from transaction semantics?
- Can the startup root be imported without launching the application? Is it doing wiring instead of business logic?
- Do architecture tests detect a known violation? Are their limits explicit? Does anyone rely on them as a security control?
- Does adding a legitimate new dependency require conscious review, rather than broad allowlist weakening?

A folder called `domain`, an abstract class for every method, a generic repository, a global service locator, or a framework container does not automatically establish a correct boundary. Prefer the smallest design that protects the actual change drivers.

## 10. Independent coding exercises — no complete solutions before attempting

Use the shared Section 1 environment and local synthetic-data constraints. For each exercise, write a contract and test cases first, sketch allowed imports and runtime calls, implement in a separate disposable scratch copy, run `python -m unittest discover -s tests -v` from that copy, and retain actual results plus your design rationale. Use the hints in order. If approved static tools are available, record their configuration and results; otherwise label them not run. No package build or external service is required. Clean up only temporary fixtures and your own scratch copy. Do not alter the original guided tests merely to make a variant pass; new requirements need separately named tests and explicit contract changes.

### Exercise A — Presentation substitution (beginner/intermediate)

**Purpose/prerequisites:** apply Sections 3–4 and 7; requires functions, exceptions and the current service contract. **Problem:** a notebook or another local caller needs a result dictionary instead of stdout. Create a scratch `notebook_view.py` that exposes a function accepting a supplied `ReservationService` and quantity, returning a dictionary with a success flag and remaining stock or a meaningful failure category. Do not print, open files, construct a store inside the view, or modify domain/application/infrastructure. Use a root or test to supply MemoryStore; optionally use the real FileStore on temporary data.

**Contract and examples:** with fresh stock 8, quantity 3 → `{"ok": True, "remaining": 5}`; quantity 9 → `{"ok": False, "error": "rejected"}` and unchanged stock; a simulated load/save failure → `{"ok": False, "error": "storage"}` without fabricated remaining stock. The result is a presentation contract, not a new domain object. Do not catch arbitrary programming exceptions. Specify the treatment of an invalid quantity and zero remaining.

**Structure and guidance:** `notebook_view.py` + `tests/test_notebook_view.py` in scratch; source imports may know the service and error types, not concrete stores. Test setup wires the adapters. Predict data flow, implement the mapping, and add tests for success, exact exhaustion, invalid/insufficient quantity and failure. Hints: (1) reuse the named errors; (2) return a mapping only after the call succeeds or a known error is caught; (3) use a small failure double in addition to a real memory adapter. Common mistake: putting the remaining-stock calculation in the view. Acceptance: tests pass, no domain/service edit, no unintended output, dependency diagram and reviewed diff. Explain why this is a new presentation, not a new business rule.

### Exercise B — New storage representation (intermediate)

**Purpose/prerequisites:** implement a second file adapter without changing the business policy. Requires structured data and file validation from C02 Module 07. **Problem:** design `JsonStockStore` in a separate scratch infrastructure module with the same `Store` behavior. Store an object containing exactly one field, `available`; represent it as UTF-8 JSON. Read at most 256 bytes plus one extra byte, reject malformed, missing or out-of-range state rather than defaulting. Reject unknown and duplicate keys explicitly (look up the JSON decoder's `object_pairs_hook` in the Python 3.13 documentation). Use an owned regular scratch file, local staged replacement and explicit error translation. No network or real data.

**Examples:** `{"available":8}` loads Stock(8); successful reserve 3 saves an object with `available` equal to 5; `{"available":true}`, `{"available":-1}`, `{"available":1,"available":2}`, `[]`, extra keys and malformed UTF-8 become `StoreError`. A missing file is an error. Formatting whitespace and JSON key ordering are representation details; test decoded value and explicit rejected cases, not arbitrary byte formatting. Decide whether your encoder uses a final newline and document it.

**Structure:** `layerdemo/json_store.py`, an alternate scratch assembly and `tests/test_json_store.py`; keep the original domain, service and adapters intact. Extend the import policy after review for the new module and required imports; if placing the adapter elsewhere, explicitly define and test that boundary. Hints: (1) reuse `Stock` to enforce the domain invariant; (2) bound read before parsing, specify representation validation separately; (3) use a temporary directory for both successful and failure tests. Test shared contract cases, malformed/oversized state, failed replacement and cleanup, and actual alternate composition. Acceptance: unchanged domain/application, original tests pass, adapter tests pass, explicit error causes where appropriate, no raw payloads in diagnostics. Existing ASCII files are not automatically compatible with JSON; specify migration rather than overwriting them blindly. Defend the extra conversion and explain why a memory substitute cannot verify real serialization.

### Exercise C — Architecture policy investigation (intermediate)

**Purpose/prerequisites:** practise Section 8.2 and 16.02. **Problem:** in a scratch test fixture, deliberately create a policy breach where `application.py` knows `FileStore`, and another where domain code performs an effect using builtin `open` without importing a new module. Do not execute the effectful fixture; represent it as source text only. Draw the dependency edges and determine which breach the current checker detects. Write a small, explicitly limited additional test to flag direct `open(...)` calls in domain source (not all possible aliases, builtins or dynamic effects).

**Input/output contract:** a source string `from layerdemo.infrastructure import FileStore` in application is reported as forbidden; a source string containing `open('scratch.txt')` with no imports is not detected by the existing import checker; your new syntactic check detects the direct call and accepts a benign arithmetic function. Test a false-negative scenario using an alias in source text and document it; do not claim security enforcement. Structure: `tests/test_extra_policy.py` plus scratch source strings; no real file access from domain. Hints: (1) use `ast.parse`, `ast.walk`; (2) inspect `ast.Call` and `ast.Name`; (3) separate direct-call detection from general effect analysis. Acceptance: positive and negative fixtures with independent expected results, all original tests preserved, precise checker limits, manual review explaining the effect and proposed correction. Explain when a policy checker becomes too costly to maintain.

### Exercise D — Transaction boundary design (advanced conceptual + local simulation)

**Purpose/prerequisites:** extend Section 9.1 reasoning without implementing real concurrency. **Problem:** demonstrate a lost update using two simulated callers and one in-memory store, with an explicitly controlled sequential interleaving of `load`, domain calculation and `save`. Starting stock is 8; requests are 5 and 4. Both load before either saves. Record the final state and explain why individually valid transitions do not satisfy the combined business operation. Then design a **proposed** compare-and-save contract with a version or expected previous state, a conflict outcome and an explicit no-blind-retry policy. Implement only a sequential in-memory simulator that rejects a stale version; do not claim thread safety or real atomic compare-and-swap.

**Examples and requirements:** under the controlled schedule A then B saves, the simple store ends at 4; with the proposed version rule, the first update can succeed and the stale second attempt must be rejected, leaving 3. Exactly one version increment for a successful update; invalid quantity leaves state and version unchanged; stale write must not overwrite. Define expected error type and test it. Use an immutable snapshot with version or an equivalent documented representation. Structure: `versioned_simulation.py`, `tests/test_versioned_simulation.py` in scratch. Hints: (1) separate data snapshot from storage mechanism; (2) compare the proposed expected version with current version; (3) define what the caller should do after conflict before attempting another operation. Acceptance: reproducible schedule, tests for success/conflict/invalid input, explanation that a check-then-set in Python does not establish atomicity under concurrency, diagram showing which contracts would change, no threads/processes/databases. Later engineering modules own actual concurrency and transaction semantics.

## 11. Integrated mini-project — replaceable model evaluation record store

**Level:** intermediate-to-advanced integration. **Purpose:** transfer the exact boundary reasoning from stock reservation to a small ML-oriented component without requiring ML libraries, training, external model execution or production data. This is an independent lesson exercise, not the official Module 16 project or a new permanent curriculum path.

### 11.1 Problem and requirements

A local evaluation tool records the last accepted score for one synthetic model version. The user submits an evaluation score (integer basis points from 0 through 10,000). A fixed explicit threshold of 8,000 basis points is the teaching policy: accept scores at or above the threshold; reject lower scores without changing the stored accepted record. Basis points make numeric behavior exact for this exercise; this is not a recommended universal ML release threshold. Store and expose the last accepted score using a replaceable in-memory adapter and local file adapter. The application must not know file paths or formats. Do not treat this toy rule as a real evaluation system or a claim of model quality.

| Requirement | Acceptance evidence |
|---|---|
| Valid score integer 0–10,000 (exclude bool) | Boundary, invalid type and range tests |
| Threshold is inclusive; acceptance at 8,000 | Independently expected outcomes for 7,999, 8,000 and 10,000 |
| Rejection does not write | Previous record remains unchanged; test save count and real persisted value |
| Both stores satisfy one contract | Same load/save/operation suite for both; document object lifetime and initialization |
| File state missing/malformed is operational failure | Real adapter tests; no fallback fabricated score; translate causes appropriately |
| CLI presents status without doing policy | Test stdout/stderr/exit code for accepted, rejected, invalid and unavailable store; explicitly define codes |
| Source boundaries enforced | Allowlist test for real source files plus deliberately forbidden import fixture |
| No uncontrolled resources | Bounded synthetic input, no network, no real model, safe temporary files |

Initial accepted record is an explicit synthetic fixture of 8,500. Submit 7,999: reject and preserve 8,500. Submit 8,000: accept and save 8,000. Submit 10,001: invalid request and preserve current state. Submit 10,000: accept and save 10,000. Keep rejection (valid but below threshold) distinct from malformed request and storage failure; choose and document the public internal result/error contract and CLI status mapping. State whether the store load must occur before evaluating a request and what precedence is used if multiple failures apply. No concurrency or crash-durability guarantee is required. Decide and document how to handle uncertain save outcomes without automatic retries.

### 11.2 Suggested scratch structure and architecture

```text
model-score-lab/
├── modelscore/
│   ├── __init__.py
│   ├── domain.py
│   ├── application.py
│   ├── infrastructure.py
│   ├── cli.py
│   └── __main__.py
└── tests/
    ├── test_domain.py
    ├── test_store_contract.py
    ├── test_application.py
    ├── test_boundaries.py
    └── test_cli.py
```

This is a suggested scratch organization. You may use fewer modules if you can demonstrate the required dependency boundaries; justify your alternative. Design the record type, threshold function, `ScoreStore` port, use case, concrete stores and assembly yourself. Use standard library only. The application owns use-case ordering and the port; the domain knows only score policy. Infrastructure translates the chosen bounded local representation. The CLI formats and maps outcomes. Draw source, runtime and data diagrams before writing code. Do not introduce training frameworks, remote APIs, a database server, plugin framework or new package dependency. The official Module 16 project later builds a plugin-based task runner using these ideas.

### 11.3 Implementation plan, graduated hints and verification

1. Write the contract and hand-derived expected results. Decide how the accepted/rejected decision is represented, including error classification.
2. Write independent domain tests before implementing the rule. Verify threshold equality and bounds.
3. Define a small storage contract and implement a memory adapter; demonstrate rejection does not save. Add file representation and failure tests with temporary fixtures.
4. Add service ordering, then CLI and root; test actual package execution from its scratch root. Keep effectful operations out of policy.
5. Write import checks, review hidden dependencies and add one known-bad architecture fixture. Introduce a deliberately incorrect threshold comparison in a disposable copy, observe failure, restore and retest.
6. Substitute the memory implementation for the file implementation in a second root or test without modifying the domain or service. Record changed files and test results.

Hints, only after attempting: (1) represent a score as one validated value, not a vendor model object; (2) separate business rejection from I/O error, and ensure success follows persistence; (3) reuse a common contract suite but add representation-specific tests; (4) the threshold itself should not need to know the stored record path or output format. If this design seems too complex, implement a pure function plus shell and explain which acceptance cases it meets and which abstraction is required for substitution. Do not copy the guided stock solution line-for-line; make decisions based on evaluation requirements.

### 11.4 Deliverables and mastery acceptance

Submit your scratch source, test cases, environment/version record, actual commands and exit codes, domain and dependency diagrams, one short decision note with alternatives, a change-impact analysis for moving from text to JSON, and a review of resource and failure ownership. Demonstrate normal, boundary, invalid, storage and deliberate-defect cases. If an optional static check was not run, record why. No release, install or deployment evidence is required. A missing or failing correctness test, weakened tests, unsupported safety claim, external secret/data use, or inability to explain the design blocks mastery. Do not describe this local specimen as production-ready or as verified ML evaluation infrastructure. Reattempt a new threshold or adapter scenario independently before moving forward.

## 12. Real-world engineering transfer

| Discipline | Boundary application | Practical example and limitation |
|---|---|---|
| Software engineering | Business policy independent of UI/storage | Inventory reservation service behind CLI and later API; transaction semantics must be revisited for concurrency |
| Data engineering | Data quality rules separate from acquisition and output | A row validation function behind CSV/database readers; schemas, streaming and lineage are downstream concerns |
| Backend engineering | Use-case coordination independent of transport | A handler translates HTTP input into domain values; auth, network errors and distributed consistency require separate design |
| DevOps / platform engineering | Configuration parsing separate from operation policy and adapters | A deployment-plan validator tests rules without invoking real cloud tools; actual permissions and rollback are not guaranteed by layering |
| ML engineering | Preprocessing or evaluation policy separate from model storage and serving mechanisms | Same policy can consume stored metrics from different sources; data schema and numerical guarantees must be tested |
| MLOps | Model registry operation and persistence boundary | A model metadata use case depends on a registry port rather than a vendor client; consistency and lifecycle belong to the registry contract |
| Generative AI / agent engineering | Provider/tool contract and orchestration independent of SDK | A tool runner invokes a reviewed implementation through a narrow interface; untrusted tools are not isolated by a protocol |
| AI infrastructure | Scheduling/cost policy separated from telemetry and resource-control adapters | Policy can be tested with synthetic resource records; GPU scheduling, distributed control and real cost data require later specialist knowledge |

The inventory lesson prepares the stage-level `05-inventory-management-system/` repository and the later `09-plugin-based-task-execution-engine/` project: a task runner will have a core contract, selection/dispatch logic, implementations and entry path. There is no need to learn plugin discovery yet. These boundaries also support the reusable validation library and production Python application. Reuse the architectural skill, not the toy stock API itself.

## 13. AI-assisted coding verification and independent defense

First write the domain rules and expected tests without AI. Then, if using an assistant, ask it for a focused review of the dependency graph and storage contract, not an unrestricted rewrite. Keep the original requirements and independent expected values available. Inspect every import, changed signature, side effect, new dependency and exception path. Review the diff before execution. Do not run unreviewed package installations, shell commands, plugins or code touching customer data.

Consider these hypothetical proposed changes (do not execute them blindly):

| AI claim | Verification task |
|---|---|
| “The service is now independent because I moved FileStore into a different folder.” | Inspect the actual import and object creation; verify substitution without service edits. |
| “This Protocol guarantees valid storage at runtime.” | Inspect runtime behavior and run contract tests against both adapters; type shape is not behavior. |
| “Atomic file replacement makes reservations transactional.” | Reproduce the sequential lost-update schedule from Exercise D; separate replacement from read-modify-write. |
| “I simplified errors by returning Stock(0) whenever reading fails.” | Compare against missing/corrupt-state contract; reject the changed semantics. |
| “All tests pass after I removed the failing exact-stock case.” | Restore protected boundary tests and compare the independent expected result; do not accept test deletion. |
| “The architecture checker guarantees no I/O or malicious code in domain.” | Inspect its syntactic scope and the direct `open` counterexample; reject unsupported safety claims. |

Run the deliberate defects yourself and record their outcomes. Write at least one additional test without AI. Modify the presentation or domain rule independently, and explain which contracts are intentionally changed. Reproduce and fix an import or behavior failure without assistance. Be able to defend every material code change, including why you did not introduce a framework, generic repository or network service. Test success with a fake alone is not sufficient: the real adapter and real composition must also be checked. Do not disclose secrets or customer records to AI tools. Advanced agent workflow governance belongs to a later discipline.

## 14. Knowledge assessment — attempt before consulting guidance

### 14.1 Conceptual questions

1. Define component, layer, tier and boundary. Can four logical layers live inside one process?
2. Why does moving a file into a directory called `domain` not guarantee domain independence?
3. Distinguish application coordination from domain policy using reservation as an example.
4. Why is the Store port owned by application in this design? Give one context in which a domain-owned contract could make sense.
5. What is the difference between a repository abstraction and a concrete adapter?
6. Explain conventional top-down layering, strict layering and the policy-centered alternative.
7. Draw the exact source imports and then the runtime call sequence. Why can runtime calls enter infrastructure without an application import of the concrete class?
8. Is `Protocol` a behavioral validator or security boundary? What verifies substitutability?
9. Why is the CLI allowed to import `DomainError` here? What would a stricter variant change?
10. Who owns the file stream, temporary directory and service wiring? What happens on load failure versus save failure?

### 14.2 Applied questions and debugging

11. Starting with Stock(8), predict calls and outcomes for 3, then 5, then 1 using one MemoryStore.
12. Explain the difference between stored representation invalidity and domain rule invalidity. Predict what occurs when the stored file contains `1000001\n`.
13. Which layer changes when the file encoding changes? When the minimum reservation changes? When concurrent updates become required?
14. Why does the replacement strategy not guarantee crash durability or atomic reservation? Give a concrete lost-update schedule.
15. If file state was saved but the CLI failed to print success, may a caller blindly retry? Explain.
16. How can you test a forbidden import inside a function without executing it? Give one effect the checker cannot detect.
17. If all structural tests pass but the reserve-all test fails, how would you investigate? Why is an architecture pass insufficient?
18. Compare the direct function, pure-function shell and port/service designs. When would you deliberately choose fewer layers?
19. A new adapter's `save` accepts Stock and returns None but never changes `load`. Which contract is violated and what independent test detects it?
20. What evidence would convince you that a storage swap did not change business behavior? What evidence remains necessary before production use?

### 14.3 Self-assessment guidance

Do not use these questions as a memorization list. After answering, compare your explanations against Sections 2–6 (concept and diagrams), 7–8 (trace and verification), and 9 (trade-offs and limitations). Your diagrams must label arrows and match actual imports, your predictions must use hand-calculated values, and your test descriptions must name a concrete expected outcome and failure. For any incorrect answer, return to the relevant section, construct a new counterexample and answer again without copying. Full solutions to independent coding tasks are intentionally withheld until you have attempted them.

## 15. Mastery gate and completion evidence

This is a provisional lesson-level practice rubric derived from the category roadmap, not the official stage or module completion gate. Use independently demonstrated evidence only.

| Dimension | Points | Required evidence |
|---|---:|---|
| Concepts and layer responsibility | 20 | Accurate terminology, source/runtime diagrams, correct ownership |
| Contract and behavior correctness | 25 | Domain, adapter conformance, real composition, failure cases |
| Architectural reasoning | 20 | Narrow port, justified boundaries, substitution, alternatives and transaction limitations |
| Verification and debugging | 15 | Structural checks, known-bad mutations detected, restored suite and review |
| Reproducibility and safety | 10 | Environment, commands, synthetic fixtures, no unapproved effects, known limitations |
| Independent technical defense | 10 | Independent exercise/mini-project work, new tests, explanation without AI |

Suggested practice threshold: 80/100 and no veto. Do not advance with unresolved correctness or safety defects, fabricated or missing required evidence, weakened tests, unapproved external actions, unresolved source/data rights or an inability to explain the design. A passing local suite is not formal stage completion or production readiness. If a criterion is not met, diagnose and remediate the smallest gap; then retest. Use `Pass`, `Failed`, `Not run` or `Not applicable (reason)` for each check.

Fill in the following evidence record with actual observations (not predicted results):

```text
Lesson: 16.04
Date:
Python version / implementation / executable:
OS / scratch workspace or revision:
Source dependency diagram / runtime sequence:
Contract and assumptions:
Baseline expected vs actual output:
Real file CLI commands, stdout, stderr, exit, file bytes:
Memory substitution results and unchanged component evidence:
Unit / adapter / service / CLI / boundary tests (command, count, exit):
Behavior mutation (changed line, detected failure, exit):
Architecture mutation (forbidden import, detected failure, exit):
Restored source and full test result:
Static checks / versions / not run reason:
Independent exercises / mini-project and review evidence:
Failure and resource ownership analysis:
Trade-off decision and reconsideration trigger:
Known limitations, AI use, remaining remediation:
Independent technical defense:
```

Revisit the lesson after one or two days with a new scenario: change a storage format or presentation interface, preserve the original policy, and verify the boundary without looking at the guided implementation. Do not equate reading, copying or running supplied code with independent mastery.

## 16. Summary and curriculum handoff

A layer is a logical responsibility group, not a deployment tier. A meaningful dependency boundary is established by responsibility, contract, allowed knowledge and verification, not folder names. Keep business meaning independent of mechanisms when real change drivers justify it. The application coordinates use cases and defines needed storage behavior; infrastructure translates that behavior to an actual mechanism; presentation handles input and outcomes; the root assembles the components. Runtime calls can cross a boundary even when source dependencies point inward. A narrow protocol helps, but its behavioral semantics must be tested. A local load/save port has no inherent transaction, concurrency, durability or security guarantee. Design the simplest architecture that meets the actual requirements, document limitations and verify behavior as well as structure.

**Next scheduled lesson:** `15-dependency-injection-without-overengineering.md` (same subcategory). Bring forward the Store contract, composition root, source diagram, failure tests and trade-off note. The next lesson expands manual dependency wiring, lifecycle and alternatives to unnecessary dependency-injection frameworks. Proceed after you can independently explain and demonstrate the present lesson's boundaries and their limits.
