# Project 05 — Inventory Management System

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `00-Stage-1-Overview/`  
**Repository:** [`05-inventory-management-system/`](05-inventory-management-system/)  
**Level:** Foundation → integrated object-oriented software engineering  
**Project type:** Single-user, local, persistent command-line inventory application  
**Learning status:** Preview in Module 00; implement only after prerequisite readiness.  
**Specification revision:** 1.0 — proposed implementation contract, subject to approved governance before implementation.

## 1. Project overview

### Problem statement

Imagine a small fictional stationery shop with five notebooks available. A customer buys two, leaving three. A second customer asks for four. The program must refuse the second operation and leave the remaining three notebooks untouched. If the operator closes the terminal and opens a new one, the program must still report three notebooks. A duplicate product registration must not silently replace the original product or reset its stock.

Build a local Python command-line inventory manager that registers products, retrieves and lists them, receives stock, sells stock, and reports aggregate inventory. Separate the domain model, input validation, storage, business services, and command-line interface. Preserve stock invariants on every operation, persist valid changes, and expose failures without pretending an unsuccessful action succeeded.

An **invariant** is a rule that must remain true for every valid state. A **domain model** represents the business concepts and their rules in code. A **repository** is an interface for loading and saving those models without exposing storage details to business logic. A **service** coordinates a complete use case. A **snapshot** is the complete persisted representation of inventory at one point in time. A **transaction boundary** in this exercise means one local read–validate–compute–replace operation under the single-operator assumption; it is not a database transaction or a guarantee of distributed ACID properties.

### Scope and safety boundary

Use fictional products only. No real inventory, customer data, payments, accounting, supplier integrations, external services, or live stock changes are authorized. The word `sell` means a simulated decrement of units, not a financial transaction. There is no price, revenue, tax, reservation, shipment, refund, or stock-movement history. Do not connect this CLI to a real business system. It is a teaching application with production-minded practices, not a production inventory platform.

This companion specification defines the implementation and evaluation contract. It is not the implementation of the sibling repository, a record of completed learner work, or an application execution report. All sample transcripts and fixtures in this document are expected synthetic examples. Build the repository files separately.

## 2. Learning objectives and industry relevance

After completing and independently defending the project, you should be able to:

- Translate a business scenario into explicit entity identity, field types, invariants, preconditions, postconditions and failure rules.
- Explain classes, instances, `self`, constructors, composition, encapsulation, and polymorphism through an inventory model rather than merely memorizing syntax.
- Distinguish a product's stable business identity (SKU) from Python object identity and structural equality.
- Use an immutable value-like record for a product snapshot, validate both direct construction and deserialization, and prevent accidental shared-state mutation.
- Design a repository abstraction with an in-memory implementation and a file-backed implementation; inject it into a service instead of hard-coding storage.
- Separate CLI parsing from domain validation and domain decisions; convert user input into typed values once at the boundary.
- Reason about state changes and guarantee that insufficient stock, duplicate IDs and failed pre-commit writes do not change committed data.
- Explain persistence, temporary files, replacement, crash windows and the distinction between a committed operation and successful reporting of that operation.
- Independently author expected test outcomes, execute unit and integration tests, diagnose failures and extend an existing application without AI assistance.

| Engineering context | Transferable skill | Deliberate boundary |
|---|---|---|
| Backend engineering | Service/repository separation; explicit error contracts | No HTTP, ORM or database server |
| Data engineering | Schema validation, unique keys, snapshots and reconciliation | No warehouse, CDC or ETL infrastructure |
| ML engineering | Typed configuration/state contracts and reusable validation | No model training or model registry |
| AI engineering | Guard conditions, deterministic state transitions, safe tool boundaries | No LLM or autonomous agent |
| Software delivery | Repeatable setup, tests, design reviews and recovery documentation | No hosted CI or deployment requirement |

Projects 01–04 establish CLI boundaries, validation, deterministic processing, exact arithmetic and failure evidence. Reuse verified concepts rather than copying unreviewed implementations. Project 06 subsequently develops a reusable validation library and package contracts. Concurrency, distributed consistency and database transactions belong to later curricula.

## 3. Prerequisites and learning sequence

The prescribed Stage 1 prerequisite set is **01–11, 16–18 and 20**. Module 10, Object-Oriented Programming and Data Modelling, is essential. Do not independently implement the OOP components before completing the relevant OOP lessons. The overview location is a planning location, not the implementation order.

| Module | Required competence | Admission demonstration |
|---|---|---|
| 01 — Computational Thinking and Program Design | Decomposition, state, pre/postconditions, correctness | Draw the five-to-three stock transition and rejection path. |
| 02 — Python Core Language and Data Types | Strings, integers, dictionaries, equality, mutation and aliasing | Explain why `True` and `3.0` must not be accepted as stock integers. |
| 03 — Control Flow and Iteration | Guards, loops and branch tracing | Predict behavior for quantity below, equal to and above stock. |
| 04 — Functions, Scope and Functional Programming | Inputs/outputs, pure logic, scope, composition | Write a pure quantity-validation function. |
| 05 — Problem Solving, Collections and Algorithmic Habits | Unique keys, aggregation, sorting, complexity intuition | Trace an inventory dictionary and calculate total units. |
| 06 — Exceptions, Validation and Resource Management | Narrow exceptions, context managers, cleanup | Explain how a rejected operation differs from a failed file write. |
| 07 — Text Files, Structured Data and CLI Programs | JSON, files, CLI arguments, encodings | Load a tiny synthetic JSON document and reject invalid schema. |
| 08 — Modules, Packages, Dependencies and Code Quality | Imports, virtual environments, src layout | Import a local package after installing it into an isolated environment. |
| 09 — Testing and Systematic Debugging | Assertions in tests, regression tests, trace debugging | Write an independent boundary test and explain its expected result. |
| 10 — Object-Oriented Programming and Data Modelling | Classes, composition, dataclasses, state and invariants | Complete the module's inventory-domain-model project and explain the difference between a class and an instance. |
| 11 — Python Typing and Interface Contracts | Protocols or abstract interfaces, type hints, runtime checks | Explain why annotations do not validate external JSON. |
| 16 — Software Design Principles, Patterns and Library API Design | Responsibility separation, dependency inversion, API contracts | Sketch the dependency direction and justify injecting a repository. |
| 17 — Secure Python Coding | Untrusted data, safe paths, least privilege | Identify invalid paths and unsafe deserialization. |
| 18 — Production Habits for Python Programs | Configuration, diagnostics, reproducibility | Describe an operator's response to a corrupted snapshot. |
| 20 — Advanced Testing and Test Architecture | Test doubles, integration and fault isolation | Describe a real-file integration test and a narrowly injected write failure. |

Important Module 10 lessons include `01-classes-and-objects-from-first-principles.md`, `02-self-instance-methods-and-init-from-first-principles.md`, `05-encapsulation-abstraction-and-composition.md`, `08-dataclasses-and-data-models.md`, `09-dataclass-default-factory-frozen-models-and-validation-boundaries.md` and `11-enums-and-state-machines.md`. Reuse the Module 10 `Projects/01-inventory-domain-model.md` after verifying its actual contract. Do not assume identical interfaces before checking the artifact. Module 11 lessons on protocols, test doubles and runtime validation support the repository design. Follow the approved stage learning sequence, not simply numeric order.

**Readiness gate:** If you have not yet completed these topics, read Sections 1–4 for orientation, draw the state transitions on paper, and mark implementation deferred in the progress tracker. Do not use an AI-generated complete application as a substitute for prerequisite mastery. If a diagnostic fails, revisit the corresponding lesson, repeat with fresh values, then attempt the project.

## 4. Requirements and scope

### Functional requirements

| ID | Requirement | Observable success condition |
|---|---|---|
| FR-01 | Explicitly initialize a new store | Empty version-1 snapshot; existing file never overwritten by `init`. |
| FR-02 | Register a product | Unique canonical SKU, valid name and initial stock; save exactly one product. |
| FR-03 | Retrieve a product | Return a matching product; unknown SKU produces a domain error. |
| FR-04 | List products | Return all products sorted by SKU; empty inventory is an empty array. |
| FR-05 | Receive stock | Add a positive whole-unit quantity without exceeding the per-product cap. |
| FR-06 | Sell stock | Subtract a positive whole-unit quantity only when sufficient stock exists. |
| FR-07 | Enforce invalid transition safety | Rejection preserves the entire committed snapshot, including other products. |
| FR-08 | Persist and reload state | Fresh repository and CLI processes see committed changes. |
| FR-09 | Summarize inventory | Count products, total stock units, and zero-stock products correctly. |
| FR-10 | Validate stored data | Reject corrupted, unknown-version, duplicate or invalid snapshots as a whole. |
| FR-11 | Expose a stable CLI contract | Documented arguments, deterministic JSON, diagnostic codes and exit status. |
| FR-12 | Handle storage failures | Fail closed; pre-commit failures preserve old data, clean owned temp files where possible and report failure. |

### Non-functional requirements

| ID | Requirement | Evidence |
|---|---|---|
| NFR-01 | Modularity | Service operates against repository interface; no CLI or JSON dependency in domain model. |
| NFR-02 | Correctness | Stock is always an exact integer in range; SKU unique and unchanged. |
| NFR-03 | Determinism | Same state and same command produce same successful result; sorted canonical output. |
| NFR-04 | Persistence reliability | Same-directory temporary file, flush/fsync, close, then replace; no direct truncation of active snapshot. |
| NFR-05 | Safe paths and data | Only approved synthetic sandbox; no traversal, special files, secrets or executable deserialization. |
| NFR-06 | Bounded resources | Enforce maximum products, bytes and field sizes on input and candidate output. |
| NFR-07 | Testability | In-memory tests plus real-file and separate-process tests; injected failure at specific IO boundary. |
| NFR-08 | Reproducibility | Recorded interpreter, dependencies, source revision, fixtures and run instructions. |
| NFR-09 | Maintainability and learning | Small named functions, meaningful exceptions, independent changes, architecture decisions and evidence. |

Core scope is single operator, one process at a time, one JSON snapshot per store, local disk, no external writers. Product metadata cannot be edited or deleted in v1. Zero stock retains its product identity. No negative stock, fractional units, arbitrary adjustment, price or replenishment automation. No multi-user access, locks, concurrent writers, transaction journal, exactly-once guarantee, database or GUI. Reject overlarge input rather than optimize prematurely. Optional enhancements require a separate design revision after the core gate; they must not silently alter the v1 contract.

## 5. Technology stack and environment

| Tool | Role |
|---|---|
| Python 3.12.x | Proposed initial baseline, consistent with earlier project specifications; verify actual version. |
| `dataclasses`, `typing` | Model snapshots, annotations and repository protocol. |
| `re`, `json` | Explicit field grammar and data-only serialization. |
| `argparse`, `sys`, `os.environ` | CLI, diagnostics, exit codes and configuration selection. |
| `pathlib`, `stat`, `tempfile`, `os` | Safe local file admission, temporary files, flush and replace. |
| `pytest` | Unit, parameterized boundary, file integration and fault tests. |
| `venv`, `pip`, setuptools, Git | Isolated installation, packaging and source control. |
| `time.perf_counter`, `tracemalloc`, `hashlib` | Optional local measurement and evidence fingerprints. |

Standard-library runtime only; no database package, paid API, GPU, cloud account or administrator privileges. Use a private local workspace with a normal user account. Use a trusted package source and approved compatible build/test dependency versions. Record resolved versions; a `pyproject.toml` file is not a dependency lockfile. Never install packages named by untrusted output or AI without checking provenance.

After the sibling repository files are implemented, prospective setup from the repository root (POSIX):

```bash
python3.12 -m venv .venv
. .venv/bin/activate
python --version
python -m pip --version
python -m pip install -e '.[dev]'
python -m pytest -q
```

Windows PowerShell (no execution-policy changes required):

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pip install -e '.[dev]'
.\.venv\Scripts\python.exe -m pytest -q
```

Substitute a verified interpreter path when launcher names differ. If package installation is unavailable, use approved cached wheels or stop and record the blocker. Define local distribution `inventory`, initial `requires-python = ">=3.12,<3.13"`, setuptools src discovery, a pytest `dev` extra, and `[project.scripts]` entry `inventory = "inventory.cli:main"`. Do not publish to a package index. If the chosen name conflicts with another installed project, create a clean environment and verify import origins. Other Python minor versions require a separate compatibility run. The examples use `python -m inventory.cli`, requiring a `__main__` guard in `cli.py`; on Windows use the virtual environment interpreter if activation is not used.

## 6. Architecture and original repository structure

### Logical architecture

```text
Operator -> CLI (parse, select store, format, exit status)
              |
              v
         InventoryService (coordinate a use case)
           |             |
           v             v
      Product model   InventoryRepository (interface)
           |             ^                 ^
           v             |                 |
      validation.py   MemoryRepository   JsonRepository -> local snapshot
```

The CLI is the composition root: it chooses the repository and passes it to the service. The service never opens a file or prints. Models use validation functions without importing the CLI, service or repository. Repository implementations reconstruct models through the same invariant-checking constructors; storage never decides whether a sale is permitted. A repository can persist a valid snapshot, but only the service determines legal business transitions. Dependency direction is from use-case code toward an abstraction, not toward a specific JSON file implementation.

### Exact original project repository tree

```text
05-inventory-management-system/
├── .env.example
├── .gitignore
├── README.md
├── acceptance-criteria.md
├── architecture-and-decisions.md
├── data/
│   └── README.md
├── learning-notes.md
├── pyproject.toml
├── src/
│   └── inventory/
│       ├── __init__.py
│       ├── cli.py
│       ├── models.py
│       ├── repository.py
│       ├── service.py
│       └── validation.py
└── tests/
    ├── test_cli.py
    ├── test_models.py
    ├── test_repository.py
    └── test_service.py
```

The sibling brief is this file. Do not add generated snapshots, temporary files, new test filenames or build artifacts as curriculum entries. Runtime-generated snapshots are ignored locally. Fixtures may be constructed inside the original test files. The tree contains 18 file leaves.

| Original file | Responsibility / acceptance evidence |
|---|---|
| `.env.example` | Document `INVENTORY_STORE=inventory.json` with harmless default; no automatic dotenv loading. |
| `.gitignore` | Exclude `.venv/`, caches, `*.egg-info/`, local `.env`, build output, `data/*.json`, and `data/.inventory-*.tmp`; keep `data/README.md`. Inspect tracked files separately. |
| `README.md` | User workflow, prerequisites, install/run/test instructions, examples, operator recovery and limitations. |
| `acceptance-criteria.md` | Requirement-to-test matrix, independent expected outcomes, evidence and unresolved issues. |
| `architecture-and-decisions.md` | Component diagram, interfaces and ADRs covering persistence, immutability, identity, failure boundaries and deferred concurrency. |
| `data/README.md` | Schema, synthetic origin, fixture creation, byte limits, safe cleanup and backup/restore procedures. |
| `learning-notes.md` | Manual traces, bugs, fixes, assistance attribution, independent defense and fresh retest. |
| `pyproject.toml` | Build/project metadata, version constraints, dev extra and entry point; verify installed imports. |
| `src/inventory/__init__.py` | Minimal regular package initialization; no file creation, printing or network. |
| `src/inventory/cli.py` | Parse args, construct dependencies, map expected errors, serialize results; no domain rules. |
| `src/inventory/models.py` | Product and invariant-preserving stock methods; typed domain errors. |
| `src/inventory/repository.py` | Interface, memory/file implementations, strict JSON schema, bounded IO, storage exceptions. |
| `src/inventory/service.py` | Create, retrieve, list, receive, sell, summarize; enforce unique identity and legal use cases. |
| `src/inventory/validation.py` | Canonical SKU/name parsing, stock and movement guards, shared validation error; no imports from higher layers. |
| `tests/test_cli.py` | CLI arguments, output, statuses, path admission, fresh-process persistence and import behavior. |
| `tests/test_models.py` | Constructor and pure model transitions, frozen behavior, validation boundaries. |
| `tests/test_repository.py` | Shared contract suite for memory and JSON repositories, malformed snapshots, file failure and cleanup. |
| `tests/test_service.py` | Business operations, duplicate and missing identities, stock invariants, rejection and repository failures. |

### Proposed component interfaces

Signatures below are design contracts, not a full implementation. `Snapshot` denotes `dict[str, Product]`. All public functions check applicable preconditions; annotations are not runtime enforcement.

| Component | Interface | Contract |
|---|---|---|
| validation | `normalize_sku(raw: str) -> str` | Validate allowed ASCII grammar, normalize ASCII lowercase to uppercase. |
| validation | `normalize_name(raw: str) -> str` | Trim ASCII spaces and enforce canonical name grammar. |
| validation | `parse_quantity(raw: str, *, allow_zero: bool) -> int` | Validate raw CLI quantity grammar before conversion. |
| validation | `validate_stock(value: object) -> int`, `validate_movement(value: object) -> int` | Exact integer checks and range; raise `ValidationError`. |
| models | `Product(sku: str, name: str, stock: int)` | Frozen dataclass with canonical values; direct constructor rejects noncanonical values. |
| models | `Product.receive(quantity: int) -> Product`, `Product.sell(quantity: int) -> Product` | Return a new valid product; old object unchanged; raise capacity or insufficient-stock error as appropriate. |
| repository | `InventoryRepository` protocol: `initialize() -> None`, `load() -> Snapshot`, `save(products: Snapshot) -> None` | Explicit init; fresh mapping on load; atomic logical save of valid candidate; no implicit init. |
| repository | `MemoryRepository()` | Same behavioral contract for isolated in-process tests; no disk or cross-process persistence. |
| repository | `JsonRepository(path: Path)` | Operates on admitted local file, checks schema before load/save; path is selected by CLI or trusted test harness. |
| service | `InventoryService(repository: InventoryRepository)` | Composition, not subclassing; no global singleton. |
| service | `initialize() -> None`, `create(sku: str, name: str, stock: int) -> Product` | Normalize external service strings, validate stock and enforce unique SKU. |
| service | `get(sku: str) -> Product`, `list_products() -> list[Product]` | Normalize lookup key; deterministic sorting for list. |
| service | `receive(sku: str, quantity: int) -> Product`, `sell(sku: str, quantity: int) -> Product` | Validate, load, find, compute replacement, persist and return committed product. |
| service | `summary() -> dict[str, int]` | Return counts defined in Section 7 from one loaded snapshot. |
| CLI | `main(argv: list[str] | None = None) -> int` | Parse args; errors produce documented statuses; module execution uses `raise SystemExit(main())`. |

Use `typing.Protocol` for structural compatibility, or an explicitly reconciled ABC alternative. A type checker can help detect interface mismatches but cannot guarantee correct repository behavior. Both implementations must pass the same externally observable contract tests. The in-memory implementation stores a private mapping and copies it on `load` and `save`; frozen records contain only immutable scalar fields. A shallow mapping copy suffices here, not for arbitrary nested mutable values. The repository rejects invalid mapping entries, mismatched dictionary keys and over-capacity states before any write. `save` requires initialized storage and an exclusively held, valid snapshot loaded by the caller; no concurrent edits are allowed. `save` validates candidate and existing store (including malformed-file rejection) before replace; a second read is a validation safeguard, not a concurrency check.

## 7. Data contract and state model

### 7.1 Product fields and normalization

| Field | Canonical form | Boundary rules |
|---|---|---|
| `sku` | String, 1–32 ASCII characters, `[A-Z0-9][A-Z0-9_-]{0,31}` | Raw service/CLI string allows ASCII lowercase in same grammar; normalize to uppercase. No whitespace trimming, Unicode folding, slash or punctuation beyond `-` and `_`. Canonical constructor and persisted data require uppercase. |
| `name` | String, 1–80 ASCII characters, letters/digits/spaces/`-_.`, containing at least one alphanumeric | Raw service/CLI trims ASCII spaces at ends only; internal repeated spaces preserved. No tabs, newlines, control codes, non-ASCII or quote characters. Constructor and disk require already-normalized text. |
| `stock` | Exact Python `int`, 0–1,000,000 inclusive | Reject `bool`, floats, strings, null and negatives at typed boundary; do not silently coerce. |
| movement quantity | Exact Python `int`, 1–1,000,000 inclusive | CLI input grammar `[0-9]{1,7}` then range check; no sign, whitespace, decimal point, exponent or non-ASCII digits. Leading zeroes allowed. Initial stock uses same grammar with zero allowed. |

The deliberately limited ASCII name contract simplifies beginner exercises and avoids terminal control characters. It is not an appropriate international product-name policy for real inventory. A Unicode extension must define normalization, display and migration separately. Python `bool` subclasses `int`; `type(value) is int` is a deliberate contract decision for scalar stock, including decoded JSON. Do not use `assert` for runtime validation; assertions can be disabled. `sku` identifies a business entity; Python `is` compares object identities, not business keys. Two snapshots of the same SKU with different stock are different values even though they refer to the same product.

### 7.2 Persisted snapshot

One UTF-8 JSON document, no BOM, max 1 MiB, max 1,000 products. Root contains exactly `schema_version` and `products`. `schema_version` is exact integer `1`; `products` is an array of records with exactly `sku`, `name`, `stock`. No unknown keys, duplicate JSON member names at any depth, duplicate SKU, non-finite constants, malformed UTF-8, trailing extra document or invalid types. Reject all on violation. Order of input array and object keys is not semantically significant; canonical writes sort product array by SKU and object keys lexicographically. Empty inventory is `{"products":[],"schema_version":1}` plus LF.

Use `json.loads` with `object_pairs_hook` to reject repeated names, a rejecting `parse_constant` for non-finite literals and a rejecting `parse_float` for all floating-point literals. Use bounded `parse_int` (reject more than seven digits after optional leading minus) before ordinary `int`; then enforce semantic ranges and exact types. Catch `RecursionError` at the JSON boundary as corrupt input; a byte cap is not a hard CPU/memory guarantee. JSON grammar alone cannot establish valid domain state. Do not accept a partially valid snapshot or silently repair/upgrade it. Map parser or constructor failure while loading to `STORE_CORRUPT` (size limit has its own code). Read at most cap + 1 bytes and reject oversize before decoding. Use explicit UTF-8 decoding with errors strict.

Canonical file serialization: `json.dumps(document, sort_keys=True, separators=(",", ":"), ensure_ascii=True, allow_nan=False) + "\n"`, encoded UTF-8. Enforce byte and record limits before writing. Do not emit a timestamp, random identifier, temporary file path or environment-dependent value into persisted state or successful JSON. Read commands must not canonicalize the file by rewriting it; noncanonical but schema-valid formatting remains unchanged until the next successful mutation.

### 7.3 Business rules and transitions

| Current state | Command | Preconditions | Result |
|---|---|---|---|
| Store absent | `init` | Admitted path; no existing file | Empty store created. |
| Store exists | `init` | None | Reject `STORE_EXISTS`; existing bytes unchanged. |
| SKU absent | `add` | Valid SKU, name, initial stock; capacity available | New product created. |
| SKU exists | `add` | Valid fields | Reject `DUPLICATE_SKU`; no update. |
| SKU exists, stock = s | `receive q` | 1 ≤ q ≤ 1,000,000 and s + q ≤ 1,000,000 | New stock s + q. |
| SKU exists, stock = s | `sell q` | 1 ≤ q ≤ s | New stock s − q. |
| SKU exists, q > s | `sell q` | Valid positive quantity | Reject `INSUFFICIENT_STOCK`; unchanged. |
| SKU absent | `get`, `receive`, `sell` | Valid lookup/quantity | Reject `NOT_FOUND`; unchanged. |
| Any valid initialized state | `list`, `summary` | Store readable and valid | Report without mutation. |
| Missing/corrupt store | All except `init` | None | Reject; never create or reset automatically. |

Represent zero-stock vs in-stock as derived information (`stock == 0` versus `stock > 0`); do not persist an independently mutable status field. No sold-out entity deletion. A receipt and sale are not idempotent: repeating an accepted command applies its quantity again. Do not auto-retry a mutation whose commit status is unknown.

Summary keys: `product_count = len(products)`, `total_units = sum(p.stock for p in products.values())`, `zero_stock_count = sum(1 for p in products.values() if p.stock == 0)`. Empty inventory yields all zero. Maximum theoretical total units = 1,000 × 1,000,000 = 1,000,000,000, not a byte size or currency value.

## 8. Command contract and worked examples

### 8.1 CLI syntax

Run from the project root or a dedicated synthetic test root with a real `data/` directory. Global `--store` goes before the subcommand. All options are case-sensitive; disable long-option abbreviation. Commands use the following names; no interactive prompt is necessary.

```text
inventory [--store NAME.json] init
inventory [--store NAME.json] add SKU --name NAME --stock N
inventory [--store NAME.json] get SKU
inventory [--store NAME.json] list
inventory [--store NAME.json] receive SKU --quantity N
inventory [--store NAME.json] sell SKU --quantity N
inventory [--store NAME.json] summary
```

`python -m inventory.cli` is equivalent to the installed `inventory` command. Help prints ordinary help text with exit 0; other successful commands emit exactly one compact JSON document plus newline on stdout. No diagnostic noise on successful normal commands. `init` emits `{"status":"initialized"}`; `add`, `get`, `receive`, `sell` emit the resulting product object (get is read-only); `list` emits array of product objects; `summary` emits its three integer keys. Use the canonical JSON options above for stdout, allowing the platform's stdout newline translation; file bytes always use LF. Error stdout is empty for ordinary failures detected before reporting success. For a broken output stream after commit, output may be partial or absent, and the stock change may already be committed.

### 8.2 Error and exit contract

| Exit | Code / condition | Action and state |
|---:|---|---|
| 0 | Successful command or help | Normal success; mutations committed before reporting. |
| 1 | `INVALID_INPUT`, `DUPLICATE_SKU`, `NOT_FOUND`, `INSUFFICIENT_STOCK`, `STOCK_LIMIT`, `PRODUCT_LIMIT`, `STORE_EXISTS` | Domain/semantic failure; no write. |
| 2 | Invalid CLI syntax (missing argument, unknown option/subcommand) | `argparse` usage to stderr; no repository action. |
| 3 | `UNSAFE_PATH`, `STORE_MISSING`, `STORE_CORRUPT`, `STORE_LIMIT`, `STORAGE_IO`, `INTERNAL_ERROR`, `OUTPUT_ERROR` | Fail closed; pre-commit failure unchanged; for output/unexpected failure after possible commit, inspect state before retry. |

For handled non-usage failures, use one stderr line `ERROR <CODE>: <safe message>` with no traceback, raw exception dump or user-supplied control characters. Exact code and stream/exit are contractual, message wording is not. Never claim success on failure. Domain errors: `ValidationError` in validation, `InsufficientStockError` and `StockLimitError` in models; `DuplicateSkuError`, `ProductNotFoundError`, `ProductLimitError` in service; `StoreExistsError`, `StoreMissingError`, `StoreCorruptError`, `StoreLimitError`, `StorageIOError` in repository; `UnsafePathError` in repository for file-admission failures; CLI maps invalid selector/workspace checks to the same `UNSAFE_PATH` code. Error classes may inherit `ValueError` or `Exception` consistently; map explicitly rather than treating every `ValueError` as invalid CLI input. Do not catch `BaseException`; interruptions and forced termination are outside ordinary exit contract. Handle expected exceptions at narrow boundaries; unexpected exceptions at outer CLI return `INTERNAL_ERROR` when possible, with safe diagnostics. If reporting itself fails, nonzero exit is best effort; stdout and persistence are different resources.

Validation order: parse syntax; resolve safe store selector/path; normalize command fields and validate input quantities; load/validate complete store for all non-init operations; look up identity and enforce domain conditions; validate candidate size; persist; emit result. On `add`, duplicate check precedes product-count limit. `init` on existing admitted regular file rejects before parsing its contents. A symlink or special file fails admission before domain checks. On `receive` and `sell`, malformed quantity takes priority over missing SKU. When multiple invalid command fields are supplied, test isolated errors; exact intra-field precedence is unspecified. The repository repeats file admission at each IO boundary; missing data directory or unsafe path types are `UNSAFE_PATH`, while unexpected permission or read/write failures are `STORAGE_IO`.

### 8.3 Guided transcript and oracle

Create a fresh synthetic store `lesson05.json` that does not already exist. Run one command at a time, waiting for each process to exit. All responses below are expected, not measured application output. For error cases, verify exit status immediately (`echo $?` in POSIX; `$LASTEXITCODE` in PowerShell after native command). Do not continue if initialization fails; choose a new unused store instead.

```bash
inventory --store lesson05.json init
inventory --store lesson05.json add nb-001 --name "Notebook A5" --stock 5
inventory --store lesson05.json add PN-001 --name "Pen Blue" --stock 2
inventory --store lesson05.json sell NB-001 --quantity 2
inventory --store lesson05.json sell NB-001 --quantity 4
inventory --store lesson05.json get NB-001
inventory --store lesson05.json add NB-001 --name "Replacement" --stock 99
inventory --store lesson05.json list
inventory --store lesson05.json summary
```

| Step | Expected stdout (JSON) or error code | Exit | State `(NB-001, PN-001)` |
|---:|---|---:|---|
| 1 | `{"status":"initialized"}` | 0 | absent, absent |
| 2 | `{"name":"Notebook A5","sku":"NB-001","stock":5}` | 0 | 5, absent |
| 3 | `{"name":"Pen Blue","sku":"PN-001","stock":2}` | 0 | 5, 2 |
| 4 | `{"name":"Notebook A5","sku":"NB-001","stock":3}` | 0 | 3, 2 |
| 5 | `INSUFFICIENT_STOCK` on stderr | 1 | 3, 2 |
| 6 | `{"name":"Notebook A5","sku":"NB-001","stock":3}` | 0 | 3, 2 |
| 7 | `DUPLICATE_SKU` on stderr | 1 | 3, 2 |
| 8 | `[{"name":"Notebook A5","sku":"NB-001","stock":3},{"name":"Pen Blue","sku":"PN-001","stock":2}]` | 0 | 3, 2 |
| 9 | `{"product_count":2,"total_units":5,"zero_stock_count":0}` | 0 | 3, 2 |

Expected persisted bytes at steps 4–9 (one line plus LF):

```json
{"products":[{"name":"Notebook A5","sku":"NB-001","stock":3},{"name":"Pen Blue","sku":"PN-001","stock":2}],"schema_version":1}
```

Hash or compare raw bytes before step 5 and after steps 5, 6, 7, 8 and 9. They must be identical. This tests more than simply re-reading stock: it proves no observable file-content change in those cases. Also inspect the file-write call count in a service-level test to verify no save call on rejection. Restart the program (separate process as shown, not only a reused object) and verify the persisted result.

### 8.4 Guided boundary extension

```bash
inventory --store lesson05.json sell NB-001 --quantity 3
inventory --store lesson05.json summary
inventory --store lesson05.json receive NB-001 --quantity 4
inventory --store lesson05.json summary
```

Expected notebook stocks: 0 then 4; pen remains 2. First summary `{"product_count":2,"total_units":2,"zero_stock_count":1}`; final summary `{"product_count":2,"total_units":6,"zero_stock_count":0}`. Selling exactly available stock is allowed. Zero stock is a valid state, not an absent product. Receiving positive stock can move it back to in-stock. Keep these manually derived outcomes separate from the application; do not generate expected fixtures by running the code under test.

## 9. Configuration, path admission and resource limits

Configuration precedence: explicit `--store` > environment `INVENTORY_STORE` (if present, even empty) > default `inventory.json`. Empty or invalid selected value fails `UNSAFE_PATH`; no fallback to a different store. `.env.example` is documentation, not automatically loaded. Use no secrets. The CLI accepts only basenames matching `[a-z][a-z0-9_-]{0,31}\.json` and rejects Windows reserved stems (`con`, `prn`, `aux`, `nul`, `com1`–`com9`, `lpt1`–`lpt9`) on all platforms for portability. No absolute paths, nested paths, backslash, traversal, drive prefixes, links or arbitrary extension. CLI resolves the selected file inside the current approved workspace's `data/` directory, not relative to installed package files. Tests create their own `data/` directories under `tmp_path` and use controlled working directories. A directly constructed repository accepts an admitted path from a trusted caller and must still recheck type and bounds.

Before file IO: verify the workspace is a user-owned disposable local directory, verify `data/` exists as a real directory, reject symlink/junction/reparse-point aliases where applicable, and require target absent or a regular file with one link (if platform supports reliable link count). Use `lstat` and regular-file checks, reject unsafe objects and do not follow links. Resolve and verify containment; resolve alone is insufficient to reject a symlink. If safe inspection cannot be performed on the platform or filesystem, stop rather than bypass it. Recheck before read/replace; these checks are not a race-free sandbox against hostile local processes. No concurrent writer or untrusted directory participant is supported. Never run on shared, synchronized, network or production folders. On Windows test actual path and replace behavior separately. Do not change permissions, disable security controls or use elevated access to make a failing lab pass.

| Limit | Value | Handling |
|---|---:|---|
| Input and output snapshot | 1,048,576 bytes each | Check bounded read and encoded candidate before writing; `STORE_LIMIT`. |
| Product count | 1,000 | Reject oversized persisted snapshot as `STORE_LIMIT`, new add over cap as `PRODUCT_LIMIT`. |
| SKU/name size | 32 / 80 characters | Strict validation; check raw input bounds before normalization (raw name max 256). |
| Stock and movement | 1,000,000 units | Domain checks; no coercion or overflow policy beyond cap. |
| Temporary files | One candidate per mutation, at most snapshot cap | Clean only own path; stop on cleanup failure, document residual file. |
| Lab run budget | 60 s per test run; 30 s per measurement batch | External test harness timeout; not a CLI real-time guarantee. |
| Local spend | No paid services | Stop if an external service or cost is required. |

The root `data/` directory should contain only project-owned synthetic files. Before destructive tests, copy only synthetic data into an isolated temp directory, not the main store. Keep a separately named, validated backup of any synthetic state you want to retain. Backup/restore is an explicit operator action after stopping all processes, not a CLI feature. Do not delete files using wildcard commands. Inspect exact paths, keep `data/README.md`, and remove only identified disposable snapshots and temporary files after recording evidence.

## 10. Algorithm, state and correctness reasoning

### 10.1 Object-oriented design from first principles

A `Product` class describes what a product snapshot contains and which transitions are possible. An instance holds its own SKU, name and stock. A method receives that instance as `self`. Encapsulation means invariants are checked at construction and through methods, not bypassed by arbitrary field assignment. A frozen dataclass emulates read-only fields; it is not a security boundary. Using only immutable strings/integers and returning a new instance prevents ordinary aliasing bugs. A `Product` is a snapshot of an entity; identity is stable by SKU, while equality includes its value fields.

A service has a repository, so composition is more useful here than an inheritance hierarchy. The repository interface expresses what callers need, while two implementations demonstrate polymorphism: the service calls the same methods on either. Avoid making `Product` inherit from `JsonRepository` or putting all inventory operations in a single class. A dataclass does not validate annotations automatically; `__post_init__` must enforce canonical fields, including calls made by the loader.

Small guided example (illustrative, not the full model):

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class StockExample:
    units: int

    def __post_init__(self) -> None:
        if type(self.units) is not int or not 0 <= self.units <= 1_000_000:
            raise ValueError("invalid stock")

    def after_sale(self, quantity: int) -> "StockExample":
        if type(quantity) is not int or not 1 <= quantity <= self.units:
            raise ValueError("invalid sale")
        return replace(self, units=self.units - quantity)

before = StockExample(5)
after = before.after_sale(2)
print(before.units, after.units)
```

Expected output: `5 3`. The old instance remains unchanged; the new one is validated by construction. In the actual model, distinguish malformed quantity, insufficient stock and other errors using the specified error classes. Complete actual SKU/name validation independently; this example deliberately does not implement the application. Predict what happens for `before.after_sale(6)`, `after.after_sale(3)` and `StockExample(True)` before running.

### 10.2 Use-case pseudocode

```text
sell(sku, quantity):
    key = normalize_sku(sku)
    q = validate_movement(quantity)
    current = repository.load()         # fresh validated mapping
    if key not in current: raise NOT_FOUND
    old_product = current[key]
    new_product = old_product.sell(q)   # check sufficient stock; no mutation
    candidate = shallow copy of current
    candidate[key] = new_product
    repository.save(candidate)          # complete commit or pre-commit error
    return new_product                  # only after successful replacement
```

For `receive`, use addition with cap guard. For `add`, validate fields, load snapshot, check duplicate then count, construct product, copy, insert, save and return. For `get`, `list` and `summary`, load once and do not save. `init` creates the valid empty snapshot only if absent. Every method returning data must return immutable records or detached containers; callers changing a list or mapping must not mutate repository state. No in-place update before persistence.

### 10.3 File-backed repository write protocol

```text
admit path (trusted, private single-writer workspace)
verify store exists and is valid for save; absent for initialize
validate candidate, including keys, products, limits and canonical serialization
create unique temp file in target parent directory with secure tempfile API
try:
    write all encoded bytes, flush and fsync the temporary file
    close the temporary file successfully
    recheck target admission and existence condition
    os.replace(temp_path, target_path)   # commit point under stated filesystem assumptions
finally:
    remove only own temporary file if it still exists and can be safely identified
```

Use `tempfile.mkstemp(dir=target.parent, prefix=".inventory-", suffix=".tmp")` or equivalent safe API, wrap the descriptor and ensure close on all paths. Do not use `tempfile.mktemp`, fixed temp filenames, direct `open(target, "w")`, or deletion of the destination before replacement. After replacement, the temp path no longer names the candidate; do not attempt risky cleanup at that path. The repository must not intentionally raise a post-commit failure because of unrelated cleanup or logging. If cleanup fails before commit, preserve primary failure evidence, report a safe diagnostic and record the orphan for manual cleanup. An error injected before `os.replace` must leave original bytes unchanged. On supported local filesystems, successful replacement publishes the complete candidate rather than gradually overwriting the old file. It does not provide locking, multi-file transactions, filesystem-independent crash durability, nor protection against an untrusted concurrent writer. No directory fsync or power-loss recovery guarantee is claimed. A crash after commit but before output can leave a committed operation whose result was not observed. Inspect the store and reconcile before retrying. Do not intentionally power-cycle or fill the disk for testing.

### 10.4 Invariants and proof intuition

Let `I` be mapping SKU → valid product. Base case: initialized empty mapping satisfies all invariants. For add, a valid key not in `I` is inserted only when capacity permits; all other keys stay unchanged. For receive, `s + q` is an integer within bounds by guards. For sell, `q <= s` ensures `s − q >= 0`, and positive `q` cannot increase stock above cap. Only the chosen key is replaced; ID/name remain fixed. Read operations preserve all state. Validation failures happen before saving, so they cannot change committed bytes. Candidate validation and successful whole-file replacement preserve schema and uniqueness. Under the stated single-writer and normal filesystem assumptions, each successful operation preserves the invariants; do not extrapolate this argument to concurrent writers or unexpected hardware failure.

| Invariant | Check |
|---|---|
| Unique canonical SKU | One mapping entry per SKU; no silent overwrites or duplicate persisted rows. |
| Identity and metadata preservation | Stock changes leave SKU and name equal. |
| Nonnegative bounded stock | Exact integer 0–1,000,000 for every record. |
| Capacity | At most 1,000 products and 1 MiB serialized snapshot. |
| Reject unchanged | Entire committed state unchanged and no save on business rejection. |
| Restart consistency | New repository loads the committed values from disk. |
| Aggregate consistency | `zero_stock_count <= product_count`; total equals independent sum. |
| Source of truth | No long-lived in-memory cache in JSON repository; load on each command. |

## 11. Guided implementation and independent tasks

Do not copy a complete implementation. Build in small vertical increments, recording expected behavior before coding. Each increment needs a manual trace, actual test result and short explanation. If prior file governance is blocked, prepare the design and defer implementation admission until reconciled.

| Milestone | Work | Exit evidence |
|---|---|---|
| M1 — Model the domain | Draw class/instance diagram, define rules and test cases; complete Module 10 readiness. | Manual traces, invariant table and independent expected results. |
| M2 — Validation and models | Implement validation helpers, `Product`, immutable transitions and typed errors. | Model tests including invalid construction, exact sale and aliasing. |
| M3 — Repository abstraction | Define interface and memory repository, test copy semantics and explicit initialization. | Contract suite on memory implementation; service can use fake. |
| M4 — Persistent repository | Implement strict decoder, bounded serialization, safe path checks and replace protocol. | Real-file round-trip, corrupt-data rejection and pre-commit fault tests. |
| M5 — Service use cases | Inject repository; implement create/get/list/receive/sell/summary. | Service suite including no-save rejection and state comparison. |
| M6 — CLI and clean install | Implement entry point, env precedence, statuses and JSON output. | Separate-process transcript, restart evidence and clean src-layout import. |
| M7 — Review and defense | Run full suite, complete docs, measurement, independent task and recovery drill. | Gate checklist, evidence manifest and explicit limitations. |

Guided activity: Draw three objects: service, product snapshot and repository. Explain which owns stock, which owns persistence and which owns use-case sequencing. Trace sale from command arguments to validated `q`, old model, new model, candidate mapping and commit. Write the expected stock before and after each step. Force a failure immediately before replacement using a test-specific stub and explain which state remains authoritative. Compare file bytes, not only the printed message.

Independent tasks (do not consult a generated solution before recording an attempt):

1. Design a test for two different raw SKUs that normalize to the same key; defend the expected result and check original metadata and stock.
2. Add a **test-only** new synthetic product and a three-operation sequence that includes exact-stock sale, a rejected sale and a receipt; write expected results without running the app first.
3. Modify the CLI in a disposable branch to support an independently specified `low-stock --at-most N` read-only command. Define its grammar, ordering and boundary oracle before coding; keep the core v1 contract unchanged unless a later revision is approved. No solution is supplied.
4. Diagnose a deliberately introduced defect in a disposable branch where a rejected sale still changes a mapping. Find the first invariant breach, fix it and add a regression. Alternatively have a reviewer supply an unseen defect.
5. Reimplement a small model transition from a blank file without AI or copying, explain it line by line, and verify with fresh boundary values.

## 12. Testing and independent oracle

### Test design

Expected values come from the written contract and hand calculations, not from production methods. Write the acceptance matrix first. Use parameterized tests for field/quantity boundary cases; a shared repository contract test suite for memory and file implementations; isolated temp paths for actual file tests; direct service tests for business decisions; real separate-process CLI tests for packaging, persistence and stdout/stderr. Use test doubles only to isolate specific storage errors or prove no-save behavior. Do not mock away the entire persistence path. Assert exact output where deterministic, parse JSON for semantic checks, and use byte comparisons for preservation and canonical encoding. Never pass by skipping failures or deleting cases.

| Test group | File | Cases and independent expected result | Requirement |
|---|---|---|---|
| T01 | test_models.py | Valid canonical product with stock 0 and cap; correct scalar fields. | FR-02, NFR-02 |
| T02 | test_models.py | Invalid SKU empty, lowercase constructor, slash, whitespace, Unicode, >32; reject. Service normalization of valid lowercase covered separately. | FR-02 |
| T03 | test_models.py | Name empty, all punctuation, control, Unicode, >80, padded constructor; reject. | FR-02 |
| T04 | test_models.py | Stock `True`, `False`, `3.0`, `"3"`, null, -1, cap+1; reject. | NFR-02 |
| T05 | test_models.py | Receive positive qty; old record unchanged; new record same SKU/name. | FR-05 |
| T06 | test_models.py | Receive reaches cap; excess raises `STOCK_LIMIT`. | FR-05 |
| T07 | test_models.py | 5−2=3; exact-stock sale yields 0; further valid sale rejected. | FR-06 |
| T08 | test_models.py | Invalid movement 0, negative, bool, float, string, >cap; reject without state change. | FR-07 |
| T09 | test_models.py | Ordinary field assignment raises frozen error; two distinct snapshots can represent same SKU. | NFR-02 |
| T10 | test_repository.py | Both repositories require explicit init; second init raises and preserves state. | FR-01 |
| T11 | test_repository.py | Save/load valid mapping, mutate returned mapping, mutate original mapping after save; no committed aliasing. | NFR-01, NFR-07 |
| T12 | test_repository.py | Reject dictionary key not equal to product SKU, non-Product value, cap+1; no save. | FR-10 |
| T13 | test_repository.py | Actual JSON canonical bytes, unsorted valid input, fresh instance round-trip. | FR-08, NFR-03 |
| T14 | test_repository.py | Missing store and empty file: distinct missing/corrupt errors; never auto-reset. | FR-10 |
| T15 | test_repository.py | Wrong root, missing/extra key, wrong version incl bool/float, product list wrong type. | FR-10 |
| T16 | test_repository.py | Duplicate object key at root/nested, duplicate SKU rows, lower-case persisted SKU. | FR-10 |
| T17 | test_repository.py | Malformed JSON, trailing document, BOM, malformed UTF-8, NaN, Infinity, float, giant integer; reject. | FR-10 |
| T18 | test_repository.py | Max-size and count boundaries; oversized input rejected before full parsing, candidate cap enforced. | NFR-06 |
| T19 | test_repository.py | Inject failure during candidate write/flush/fsync/close before replace; old bytes unchanged; no success; temp cleanup. | FR-12 |
| T20 | test_repository.py | Inject `os.replace` failure before actual replacement; old bytes unchanged; cleanup; repeat for init absent state. | FR-12 |
| T21 | test_service.py | Add normalized lowercase SKU/name, retrieve using lowercase; duplicate normalized SKU rejected, original name and stock retained. | FR-02, FR-03 |
| T22 | test_service.py | Missing SKU for read/receive/sell; invalid quantity precedence; no save. | FR-07 |
| T23 | test_service.py | Five-to-three sale and rejected four; compare entire mapping and no save; second product unaffected. | FR-06, FR-07 |
| T24 | test_service.py | Sorted listing; empty summary; zero-stock and max-unit sums; independent values. | FR-04, FR-09 |
| T25 | test_service.py | Product-cap boundary, duplicate before cap; storage failure propagates, no success and no old-state mutation. | FR-02, FR-12 |
| T26 | test_cli.py | Help 0, syntax 2, semantic 1, correct stderr/stdout; no write on errors. | FR-11 |
| T27 | test_cli.py | Store selector default/env/explicit precedence, empty env, invalid basename, missing data directory, special file/link rejected where safely supported. | NFR-05 |
| T28 | test_cli.py | Separate process init/add/sell/reject/get/list/summary; check exact transcript and bytes; restart. | FR-01–09 |
| T29 | test_cli.py | Fresh missing/corrupt snapshot; fail status 3 and preserve file or absence; no traceback. | FR-10, FR-11 |
| T30 | test_cli.py | Import installed package in clean context without writing/printing; entry-point/module equivalence. | NFR-08 |
| T31 | test_service.py | Independent generated small operation sequences using a simple integer oracle; after each step check all invariants and unchanged rejection. | NFR-02, NFR-07 |
| T32 | test_cli.py | Controlled output failure after committed mutation; nonzero best-effort status, verify commit and no automatic retry. | FR-12 |

These 32 scenario groups expand into multiple tests. Count collected/executed tests from the actual runner, not this table. For separate-process tests, use `subprocess.run([sys.executable, "-m", "inventory.cli", ...], cwd=workspace, env=controlled_env, capture_output=True, text=True, timeout=10, check=False)` with an argument list and `shell=False` (the default). Replace `...` with the actual command arguments, not a literal Ellipsis. Remove or explicitly set `INVENTORY_STORE` in the copied environment so the host environment cannot select an unintended file. Flush normal stdout explicitly inside the error-handling boundary; even then interpreter shutdown or broken pipes may affect the observed status. For file-link tests, create links only inside disposable directories; never target system/private files. If unsupported or privileges unavailable, document skipped platform capability and unverified claim. Do not simulate disk exhaustion by filling storage. For byte-boundary tests use synthetic whitespace padding of valid small JSON to reach cap exactly, then add one byte; output cap can be checked via bounded serialization helper in isolation because valid v1 product size/count may never reach 1 MiB. Test this fact rather than weaken field constraints just to hit a limit.

Example independently authored test design for the roadmap's central invariant: initialize temporary store, create notebook and pen, sell two notebooks, capture raw bytes, attempt sale of four, assert `InsufficientStockError`, compare raw bytes and reload both products. Expected stock 3 and 2. In service-only test, use a recording repository and assert save count unchanged by the rejected sale. In file integration test, use a real repository and compare exact bytes. Do not generate expected outputs by asking the service to predict its own results.

For state-sequence tests, choose a bounded set of initial stocks and operations manually or via a fixed seed, record the input sequence before execution, and use a minimal scalar oracle implementing the written guards independently. Verify the original state remains unchanged after rejection. Keep a separate fresh variation outside AI context for final assessment. A learner-authored sequence exposed to the implementation agent is not a protected holdout. If no independent reviewer exists, label it a self-authored regression, not independently held-out evidence.

Test mutation sensitivity: in a disposable branch change `q > stock` to `q >= stock`, remove duplicate rejection, or bypass strict integer checking. Each targeted regression must fail. Restore the original branch without carrying mutations into release, then rerun the unchanged tests. Never weaken tests merely to get green output. Record skips, xfails and their rationale. No coverage threshold substitutes for correctness.

## 13. Performance, resource management, security and trade-offs

Let n = number of products and B = byte length of snapshot. With fixed bounded fields, loading/validation requires O(B+n) time and O(B+n) auxiliary memory in the straightforward full-document design. Average dictionary lookup O(1) under ordinary hashing assumptions, but each file-backed command first loads and validates all products. Sorted list uses O(n log n) comparisons; summary O(n); candidate mapping copy O(n); canonical product sorting O(n log n) and serialization O(B') for candidate bytes. A full mutation including validation/read, copy, sort, encoding and replacement is O(B+B'+n log n) time and O(B+B'+n) memory, excluding filesystem latency and parser internals; not O(1) end-to-end. No guarantee about dictionary worst-case collision behavior, OS page caches, or elapsed disk latency. Memory repository operations similarly copy mappings, so not constant time overall. The memory implementation checks the same schema, count and encoded-size limits as the file implementation; it has no file-admission or physical IO obligations. The chosen caps bound project workloads; they are not evidence of measured performance.

Measure only in a disposable workspace with 10, 100 and 1,000 synthetic records. Build fixtures outside the timed region; measure `get`, `summary` and one successful `receive` (reset to same fixture outside timing). Use 1 warm-up then 5 measured repetitions per size, sequentially; record median and range, interpreter, OS, input bytes, measurement boundary, disk type if known and whether cache is warm. Use `time.perf_counter` for wall time; optional `tracemalloc` records Python allocations, not total process RSS. Stop a batch after 30 seconds using a supervising harness. Do not claim a performance SLA or speedup without actual evidence. Explain why full-file rewrite may be acceptable at small size and why SQLite/database transactions become more attractive for larger or multi-user workloads. Database implementation is deferred.

| Risk / trade-off | Control | Remaining limitation |
|---|---|---|
| Negative stock / duplicate identity | Constructor and service checks, independent tests | No business authorization or external reconciliation. |
| Corrupted persisted data | Strict decoder, fail whole load, preserve bytes | No automatic repair or migration. |
| Destructive overwrite | Explicit init and same-directory replace | No concurrent writer guarantee. |
| File aliases or traversal | Restricted selector, private workspace, regular-file admission | Not a hardened race-free filesystem sandbox. |
| Disk/permission failure | Narrow failure injection, pre-commit preservation | Actual power loss and storage fault durability unverified. |
| Repeated sale after uncertain output | Inspect state before retry; no automatic retry | No operation IDs or exactly-once semantics. |
| Untrusted serialized input | JSON data only, bounded read, strict types | Byte cap alone does not enforce hard CPU/memory limits. |
| Dependency compromise | Approved source, version recording, no untrusted imports | Supply-chain controls beyond project scope. |
| AI-generated insecure changes | Review commands, minimal permissions, inspect diffs, independent tests | Human review remains responsible. |
| Frozen model vs mutable entity | Immutable snapshots simplify rollback and aliases | Replacement creates new objects and mapping copies. |
| Single file vs database | Minimal infrastructure; visible schema and commit boundary | Whole-file write cost; no transaction isolation or audit history. |

Recovery procedure: stop all commands; record safe error code, source revision and synthetic file fingerprint; inspect only admitted file, never open unrelated targets; on corrupt/missing data do not reinitialize automatically; if a known-good synthetic backup exists, validate it with the same contract in a separate disposable location before explicitly replacing the damaged store while all writers are stopped. Keep the corrupt sample separately for diagnosis if appropriate. Verify the restored SKU counts and stocks against independent expected values. If no backup exists, record data loss and start a new named synthetic store only when authorized. On uncertain commit, reload and compare with pre-operation evidence; if ambiguity remains, stop rather than repeat stock mutation. Recovery exercise uses a disposable copy and never touches real data.

## 14. Reproducibility, deliverables and acceptance gates

### Required documentation and evidence

| Item | Where to record |
|---|---|
| Setup, commands and sample transcript | Repository `README.md` |
| Requirements, cases and pass/fail evidence | `acceptance-criteria.md` |
| Architecture, dependency direction and decisions | `architecture-and-decisions.md` |
| Synthetic schema, generation, cleanup, recovery | `data/README.md` |
| Reasoning, independent tasks, debugging, assistance | `learning-notes.md` |
| Environment and build/test metadata | `pyproject.toml` plus actual resolved versions in evidence |
| Source revision, test command, actual results | `learning-notes.md` / `acceptance-criteria.md` |
| Protected oracle and fresh review evidence | Approved assessment/evidence location; do not expose held-out answers to implementation agent |

Use the existing stage-level standards rather than inventing replacement governance. Read and reconcile [project acceptance and evidence](../SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md), [AI verification rules](../SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md), [source/version register](../SC02-Engineering-Verification-Sources-and-Completion/source-and-version-register.md), [completion gates](../SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md) and [progress tracker](../SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md). Apply stage [shared standards](../../../00-Shared_Standards_and_Templates/README.md), including architecture decisions, code review, project README, completion evidence, security and test-plan templates. If an approved reference is unavailable or conflicts with this proposed contract, record the blocker and reconcile before formal implementation or acceptance. Do not fabricate approval or alter original filenames.

For every run record date/time, source revision (or file hashes), Python version, OS, relevant package versions, command, working directory description, synthetic fixture identity/hash, expected vs actual outcome, exit status, test counts, skips/failures, actual performance if measured, and limitations. Evidence labels: expected example, actual local execution, actual automated test, simulated fault injection, theoretical complexity, independent learner work, AI-assisted reviewed work. Never relabel expected outcomes as observed. Redact local usernames, personal paths and credentials; keep raw evidence private as needed. Use `git diff` and `git status` (if Git is configured) to inspect the selected repository; no remote push or publishing required.

### Six conjunctive acceptance gates

| Gate | Pass criteria (all applicable conditions) | Evidence |
|---|---|---|
| G1 — Admission and design | Prerequisites met including OOP; original tree preserved; approved standards reconciled; model/transition table and requirement oracle prepared before coding. | Readiness and design review. |
| G2 — Domain and service correctness | Valid models; exact type/bounds; duplicate and missing ID handling; 5−2=3; sale 4 rejected with no save; exact sale yields zero; independent summary. | Model/service tests and hand traces. |
| G3 — Persistence and recovery | Explicit init, fresh process persistence, deterministic snapshot, strict schema, real-file round-trip, pre-commit injected failures preserve bytes, safe recovery drill. | Repository and CLI integration evidence. |
| G4 — Packaging and CLI | Clean install on approved Python baseline; all required commands and exit contracts; config/path validation; no import side effects. | Clean environment transcript and full suite. |
| G5 — Engineering quality and safety | No secrets/real data, private sandbox, bounded workload, review of error/cleanup paths, completed documentation and measured local workload report or documented blocker. | Review checklist, evidence manifest, dependency record. |
| G6 — Independent mastery | Explain design; implement fresh change without AI; diagnose unseen or independently selected bug; reproduce in clean workspace; unchanged tests pass; honest assistance record. | Independent assessment, fresh test evidence and technical defense. |

All mandatory requirements are conjunctive: no average score compensates for negative-stock bug, data loss, unauthorized path, skipped mandatory test or inability to explain the model. Mark each gate `Pending`, `Passed`, `Failed` or `Blocked` with evidence; do not mark it passed for reading this brief. For unavailable environment/platform checks, record scope and impact and keep affected gate pending or blocked according to the approved stage standard. Application implementation, learner mastery, repository freeze and specification approval are distinct statuses.

## 15. Common mistakes and debugging guide

| Symptom | Likely cause | Diagnostic and correction |
|---|---|---|
| Stock negative after sale | Guard uses wrong comparison or validates after mutation | Trace old stock and requested qty; assert no save on rejection. |
| Exact-stock sale rejected | Used `>=` instead of `>` for insufficient stock | Check q=s boundary; add regression. |
| Duplicate product resets stock | Assignment to dict before uniqueness guard | Compare full original record; move check before candidate insertion. |
| Boolean stock accepted | `isinstance(value, int)` accepts bool | Explicit exact-int contract and direct-constructor/JSON test. |
| Float or string accepted from disk | Automatic coercion in loader | Validate canonical typed fields; do not convert persisted data silently. |
| Lowercase disk ID duplicates another | Canonicalization during load hides invalid state | Require canonical disk values; reject corrupt snapshot. |
| Old record changed in memory | Shared mutable object or mapping | Use frozen scalar record and detached mapping; verify both old and new. |
| Unit test passes but restart loses stock | Service tested only with fake repository | Add real-file and separate-process CLI test. |
| Empty store appears after corruption | Broad exception returns empty mapping | Only explicit init creates empty state; report corrupt/missing distinctly. |
| File truncated on error | Direct write to active file | Stage candidate, fsync/close, replace; inject pre-commit fault. |
| Temp files accumulate | Missing cleanup on exception | Track own temp path, close and clean; record orphan safely. |
| Duplicate JSON keys accepted | Default parser keeps last value | Add duplicate-key hook and regression. |
| Command reports failure yet stock changed | Output error or interruption after commit | Inspect persisted state; do not retry blindly. |
| Imports work only inside src | Incorrect package installation or sys.path workaround | Test clean installed package; remove ad hoc import hacks. |
| Permission test behaves differently by OS | Platform-specific filesystem semantics or elevated user | Use controlled fault injection and real target-platform checks; don't escalate privileges. |
| Summary incorrect | Counting product rows as units or missing zero-stock products | Hand-sum stocks and independently count zero values. |

Debugging procedure: reproduce on a minimal synthetic copy, write the expected result, capture the smallest failing input and state, locate the boundary (CLI, validation, model, service, repository), identify first invariant breach, make the smallest justified change, add a regression, rerun targeted tests and full suite, and update documentation. Do not change the oracle to match faulty output without a reviewed requirement change. Avoid printing sensitive or uncontrolled raw data. Record the original failure and correction rather than only the final green result.

## 16. Mastery review and handoff

Answer without AI or a completed implementation open:

1. What is the difference between a product class, an instance, a business SKU and object identity?
2. Why does a frozen dataclass still require validation and careful ownership?
3. Why are type annotations not a validation boundary, and why reject bool for stock?
4. What does the service do that the repository must not do?
5. Why does dependency injection enable two repository implementations without changing the service?
6. Trace a valid sale, an invalid sale and a receipt from CLI to persistence. At what point does state become committed?
7. Explain why stock remains nonnegative and why an exact-stock sale is valid.
8. How do you prove the rejected operation did not rewrite the file or mutate another product?
9. Why must duplicate JSON keys and duplicate SKU rows both be rejected?
10. What is the difference between atomically replacing a snapshot and a database transaction? Why is there still a lost-update risk with multiple writers?
11. Why is a second execution of `sell` not necessarily safe after a broken output stream?
12. Give the complexity of a dictionary lookup and the end-to-end file-backed `get`; explain the difference.
13. What evidence distinguishes a passing model test, a passing real-file integration test and a learner's independently demonstrated skill?
14. When should this design be replaced with transactional storage rather than extended with ad hoc features?

Final independent assessment: obtain or create a fresh synthetic case with unseen SKU names, starting stocks and operation sequence. Record expected states before coding; perform a no-AI small change and a debugging task in a disposable branch; explain component boundaries and failure behavior; run the complete unchanged suite and reproduce from a fresh local installation. If assistance was used, disclose it and repeat the independent segment with a fresh variation. No complete solution to this assessment is provided here.

The project is complete only when all applicable approved acceptance gates have evidence. Record remaining learning gaps and defer advanced database, multi-user, reservation and concurrency design to their owning modules. The next stage-level companion specification is `06-reusable-python-validation-library.md`, which develops reusable validation interfaces, decorators, packaging and test contracts; do not begin it until its own prerequisites and governance are satisfied. Reading Project 05 does not establish learner mastery or readiness for Project 06.
