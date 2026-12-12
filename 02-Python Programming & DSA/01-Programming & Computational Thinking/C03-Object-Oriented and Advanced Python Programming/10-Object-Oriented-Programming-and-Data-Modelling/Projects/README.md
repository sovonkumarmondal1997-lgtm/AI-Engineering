# Module 10 — Practical Projects: Inventory Domain Model

> Build the model yourself. Use this index to navigate the requirements, prepare your workspace, implement the project in small steps, and collect verifiable evidence of your own engineering competence.

| Curriculum identity | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C03-Object-Oriented and Advanced Python Programming/` |
| Module | `10-Object-Oriented-Programming-and-Data-Modelling/` |
| Directory | `Projects/` |
| File | `README.md` |
| Scheduled position | Category 14/69; module 14/18 |
| Python baseline | Python 3.13; standard library core |
| Suggested project effort | 8–12 focused hours, plus remediation (planning estimate from the project brief) |
| Learner implementation and mastery | Pending actual implementation, tests and independent defense |

## 1. Start here: project index and purpose

This directory contains one integrated practical project. It is the bridge between the twelve Module 10 lessons and the module's subsequent assessment and completion gate.

| Document | Purpose |
|---|---|
| [01-inventory-domain-model.md](01-inventory-domain-model.md) | Authoritative project brief: requirements, domain contracts, architecture, guided exercises, independent implementation tasks, acceptance criteria and mastery gate. Read before writing code. |
| `README.md` (this file) | Orientation, lesson navigation, setup, execution workflow, evidence and acceptance checklist. |

The project models a synthetic inventory with stable product identifiers, physical stock, reservations and controlled transitions. Its central problem is keeping business state correct when different operations affect it. For example, five units with three reserved means two are available, not that three have already left the warehouse.

The learning goal is not a polished user interface. It is a correct, understandable domain model, with clear ownership of mutable state, validated operations, explicit failure behavior and meaningful tests. The project is deliberately local, synchronous, single-process and in-memory. It does not require a CLI, database, web API, authentication, network services, concurrency, deployment, real customers, machine learning models or paid AI calls.

Use the project brief as the source of truth for all method signatures, input limits, errors, state/event rules and acceptance criteria. This index summarizes them for navigation; it does not introduce another contract. If you find an apparent discrepancy, record it and resolve it with the brief/mentor before implementing or changing tests.

## 2. What you should be able to demonstrate

By the end of the project, you should independently be able to:

- Translate a business problem into value objects, a stateful aggregate and explicit public operations; explain why a pure function is sufficient for a simple validation rule.
- Separate stable SKU identity from Python object identity and ordinary value equality; justify using an immutable value as a dictionary key.
- Initialize objects consistently, use instance methods and an alternative constructor appropriately, and keep mutable state separate across independent instances.
- Use dataclasses, default factories, frozen value records and enumerations for appropriate responsibilities, while explaining their limits and implementing explicit validation.
- Compose a service with a repository and domain models without an unnecessary inheritance hierarchy; identify the owner of each mutation.
- Enforce quantity and reservation invariants; test legal and illegal transitions, unchanged state after rejected operations, and independent product state.
- Compare a manual class, a dataclass and an optional attrs approach; review the class design, justify architectural decisions and perform a small behavior-preserving refactor.
- Write, run, debug and defend an implementation with independently derived test expectations and reproducible evidence, without relying on a generated solution.

These capabilities transfer to order and resource allocation systems, data ingestion and validation, ML job state, MLOps configuration and local inference-budget modelling. They do not establish that this exercise implements a production scheduler or distributed system.

## 3. Prerequisites and lesson navigation

Review C01 M02–M05 (object identity, mutability, control flow, functions and collections), C02 M06 (exceptions and validation), the basic environment and code-quality practices of M08, and the basic tests/debugging of M09. M08/M09 prerequisites may be studied just in time under their owning roadmaps; their separate gates still apply. You need local terminal and file skills from Computer Fundamentals. No advanced typing, metaprogramming, database or concurrency knowledge is required.

Complete the following twelve lessons before independent implementation. Use the table to return to the smallest topic that explains a failed diagnostic or project test.

| Lesson | Apply it here |
|---|---|
| [10.01 — Classes and objects](../SC01-Classes-Objects-Attributes-and-Methods/01-classes-and-objects-from-first-principles.md) | Distinct stock objects and reference diagrams |
| [10.02 — self, methods and init](../SC01-Classes-Objects-Attributes-and-Methods/02-self-instance-methods-and-init-from-first-principles.md) | Initialized objects and receiver-bound operations |
| [10.03 — Class and instance attributes](../SC01-Classes-Objects-Attributes-and-Methods/03-class-and-instance-attributes.md) | Independent state, default factories and aliasing risks |
| [10.04 — Class/static methods and alternative constructors](../SC01-Classes-Objects-Attributes-and-Methods/04-classmethod-staticmethod-and-alternative-constructors.md) | `SKU.from_text` and function/method selection |
| [10.05 — Encapsulation, abstraction and composition](../SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/05-encapsulation-abstraction-and-composition.md) | Controlled state changes and collaboration |
| [10.06 — Inheritance and polymorphism](../SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/06-inheritance-and-polymorphism.md) | Behavioral contracts; use inheritance only where justified |
| [10.07 — super and constructor chaining](../SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/07-inheritance-and-super-constructor-chaining.md) | Inherited initialization and exception family awareness |
| [10.08 — Dataclasses and data models](../SC03-Dataclasses-Enums-and-State-Modelling/08-dataclasses-and-data-models.md) | SKU, Product, Reservation and snapshot value modelling |
| [10.09 — Default factories and frozen models](../SC03-Dataclasses-Enums-and-State-Modelling/09-dataclass-default-factory-frozen-models-and-validation-boundaries.md) | Fresh containers, immutable observations and validation |
| [10.10 — Advanced dataclasses and attrs](../SC03-Dataclasses-Enums-and-State-Modelling/10-advanced-dataclasses-and-attrs.md) | Compare model options and dependency choices |
| [10.11 — Enums and state machines](../SC03-Dataclasses-Enums-and-State-Modelling/11-enums-and-state-machines.md) | Reservation lifecycle and transition testing; derive this project's own stock rules |
| [10.12 — Class-design review and refactoring](../SC04-Class-Design-Review-and-Refactoring/12-class-design-review-and-refactoring-checklist.md) | R01–R30 checklist, ADR and regression-preserving changes |

### Admission check

Use PRE-01–PRE-06 in [the brief](01-inventory-domain-model.md#2-prerequisites-and-curriculum-connections). Independently demonstrate separate instances and aliases; exact integer validation; equal frozen keys and rejected assignment; a state/event matrix; testing a rejected state change; and an explanation of when a class is excessive. Record expected and observed results. Remediate a failed diagnostic in its owning lesson and repeat it. Reading a lesson or reproducing its worked example does not establish mastery.

## 4. Workspace and environment

A normal local computer, editor and terminal are sufficient. Use a supported Python 3.13 patch release (CPython is the reference). Record the exact version actually used. Required Python libraries are standard-library `dataclasses`, `enum`, `unittest`, and normal built-in collections. `venv` provides environment isolation. Git is recommended for focused diffs; dated before/after copies are an acceptable alternative. Neither pytest, a static checker nor attrs is required. If you choose the optional attrs comparison, keep it separate, record its exact version, and follow M08 dependency practices. A conceptual comparison using File 10 is sufficient for core acceptance.

### Keep curriculum and implementation separate

The two curriculum files remain in `10-Object-Oriented-Programming-and-Data-Modelling/Projects/`. Place your code in a separate, disposable local folder you own, for example `inventory-domain-lab/`. Create the workspace using your editor or file manager, then open a terminal in that folder. The following is the planned output layout, not a supplied repository:

```text
inventory-domain-lab/
├── README.md
├── architecture-and-decisions.md
├── review-checklist.md
├── completion-evidence.md
├── errors.py
├── validation.py
├── models.py
├── repository.py
├── service.py
├── demo.py
└── tests/
    ├── test_models.py
    ├── test_repository.py
    ├── test_service.py
    └── test_state_transitions.py
```

Your implementation README is a different file from this curriculum README. Record the actual workspace location in `completion-evidence.md` (redact personal path segments when sharing). The environment directory `.venv/` is generated locally and excluded from version control. Do not name modules `enum.py`, `dataclasses.py` or `unittest.py` or store source inside the environment.

### Create an isolated environment

Run from the new workspace root. Confirm the base interpreter reports Python 3.13 before creating the environment.

```bash
python --version
python -m venv .venv
```

If `python` is unavailable or selects a different version, select the installed Python 3.13 interpreter according to M08 (for example `python3` or `py -3.13` after checking its version). If environment creation fails, fix interpreter/venv availability rather than installing arbitrary packages or changing system security settings. No core package download is needed once a suitable Python installation is available.

Use the actual environment interpreter directly, avoiding shell activation differences:

Linux/macOS:

```bash
./.venv/bin/python --version
```

Windows PowerShell:

```powershell
& .\.venv\Scripts\python.exe --version
```

Alternatively, activate according to M08 and use `python` consistently after checking the version. Do not change execution policy merely to activate. These are alternative ways to select the same project environment, not three separate installations. Record your OS, interpreter and dependency list. Use normal execution, not `python -O`.

## 5. Architecture at a glance

Read §§5–8 of [the project brief](01-inventory-domain-model.md) for the precise design and interfaces. The diagram below is a navigation aid, not a complete class diagram.

```text
Caller / demo / tests
        |
        v
InventoryService ---- normalizes raw SKU, delegates operations
        |
        v
InventoryRepository - dictionary keyed by immutable SKU
        |
        v
Stock (one per SKU) - owns physical quantity and reservation records
        |              validates before mutation
        +-- Product -- SKU
        +-- Reservation -- ReservationState
        +-- produces StockSnapshot (immutable observation)

Validation functions and domain exceptions support these components.
```

The Stock aggregate is responsible for jointly consistent stock and reservation state. The service and repository do not duplicate its arithmetic. The service delegates Stock operations and returns snapshots; the repository returns live Stock only to trusted collaborators. Values and snapshots are frozen records with appropriately immutable fields; freezing alone is not deep immutability or a security mechanism. The repository uses a fresh dictionary per instance. Services supplied with the same repository intentionally share it; independently created/populated repositories do not. Direct insertion accepts a fresh, unowned Stock and transfers ownership to the receiving repository; do not retain an independent mutation path or insert the same live object into another repository. This is a trusted-caller precondition, not an enforced ownership registry. Follow the brief's public contracts rather than bypassing its non-public storage.

Keep dependency direction simple: `errors` depends on no project module; `validation` imports errors; `models` imports validation/errors; `repository` uses models/errors; `service` uses repository/models/errors; demo and tests call public components. Do not make domain code import the demo or tests. This is not an invitation to introduce a framework, elaborate class hierarchy or additional infrastructure.

## 6. Recommended implementation sequence

Follow the brief's M1–M8 milestones in order. Save a focused change and evidence before advancing. For a new requirement, write the expected result before writing implementation; for a refactor, start with a passing baseline.

| Milestone | Do | Evidence before moving on |
|---|---|---|
| M1 — Requirements | Read §§4–9; draw ownership/transition diagrams; hand-calculate trace and error precedence | Independent test oracle and PRE-01–06 evidence |
| M2 — Value models | Build errors, validation, SKU, Product, ReservationState and Reservation | Constructor tests, stable keys and invalid inputs |
| M3 — Aggregate | Implement Stock initialization, receive and snapshot | Quantity boundaries and separate instances |
| M4 — Lifecycle | Implement open/reserve/release/fulfill | 12 state/event cases, multi-reservation arithmetic and unchanged rejection snapshots |
| M5 — Repository/service | Add storage, normalization and composition | Duplicate/unknown lookup, capacity and ownership checks |
| M6 — End-to-end | Implement synthetic demo and complete tests | All INV and V acceptance cases |
| M7 — Review | Apply R01–R30, ADR and focused refactor | Unchanged passing tests, defect detection and diff |
| M8 — Defense | Add an independent test and small change, explain trade-offs without AI | Complete evidence, reproducible instructions and gate decision |

Start with guided G01–G03 in §11 (small demonstrations, not a project solution). Then complete independent I01–I03 in §12. Close the guided code before implementing your own. The implementation, independent tests and all review evidence are your deliverables; the curriculum Markdown contains no complete solution.

## 7. Synthetic fixtures and expected observations

No files, database, secrets or network fixtures are needed. Create fresh in-memory objects in every independent test except when intentionally testing sharing. A small hand-calculated fixture uses SKU `A`, name `Widget`, initial on-hand 5 and reservation ID `R-1`. Use `B` with 2 units for separate-SKU cases, and `R-2` as the second reservation on A for the oversell case. Follow the exact validation and normalization rules from §5 of the brief, including exact integer requirements and the distinction between raw and canonical SKU strings.

Let T = on-hand total, R = held units across RESERVED records, and A = available = T − R. The invariant is `0 <= R <= T <= 10000`. Opening a reservation holds nothing. Reserve changes R, release cancels and removes any hold, fulfillment removes held units from T and R. Do not reuse terminal IDs. Repeated terminal events are rejected, not treated as idempotent success.

| Scenario (fresh setup unless stated) | Expected T/R/A | Expected record |
|---|---|---|
| Add A with five units | 5/0/5 | None |
| Open R-1 | 5/0/5 | NEW/0 |
| Reserve three on R-1 | 5/3/2 | RESERVED/3 |
| Open R-2 then attempt to reserve three | 5/3/2 | R-2 stays NEW/0; full state after opening unchanged |
| From RESERVED/3, release R-1 | 5/0/5 | CANCELLED/3 |
| Alternative branch from RESERVED/3, fulfill R-1 instead | 2/0/2 | FULFILLED/3 |

These are expected observations, not actual run results. Release and fulfill in the last two rows are alternative branches, not successive operations on the same terminal reservation. Reproduce the complete multi-reservation trace in brief §9, including the failure steps. For a failed call, take the before snapshot after all successful setup, then compare the full after snapshot including history and unaffected products. The fixture table is not a substitute for the full acceptance matrix.

## 8. Run and verify your implementation

Only run the following after creating `demo.py` and tests in the implementation workspace. There is no downloadable executable implementation in this curriculum folder. Review local code before running, select the correct environment, and execute from the workspace root.

Linux/macOS:

```bash
./.venv/bin/python -m unittest discover -s tests -v
./.venv/bin/python demo.py
```

Windows PowerShell:

```powershell
& .\.venv\Scripts\python.exe -m unittest discover -s tests -v
& .\.venv\Scripts\python.exe demo.py
```

With the verified environment already activated, equivalent commands are:

```bash
python -m unittest discover -s tests -v
python demo.py
```

Confirm the suite discovers a nonzero number of tests, matches your recorded test inventory, and has no failures, errors, unexpected skips or unexplained missing cases. A green result without required assertions is not enough. To isolate model failures on an activated environment, run `python -m unittest discover -s tests -p 'test_models.py' -v` (use the appropriate quoting for your shell). Then rerun the full suite. Demo output formatting is your design choice; compare numeric values, record states and documented error types to the independent oracle, not addresses or timings. Record the actual command, exit status, test method count, distinct subtest cases and results. Stop and investigate an ordinary test run that hangs or exceeds roughly 60 seconds; this is a troubleshooting threshold, not a speed guarantee.

| Test module (suggested) | What it should establish |
|---|---|
| `test_models.py` | Model constructors, quantity checks, frozen values, snapshots, Stock arithmetic |
| `test_repository.py` | Key equality, duplicate and unknown errors, capacity and ownership |
| `test_state_transitions.py` | Legal and forbidden events, exact destinations, quantity effects and unchanged state |
| `test_service.py` | Real collaboration, error precedence, full trace, independent SKUs and acceptance mapping |

Use the actual service/repository/models together for integration tests; don't mock away the domain under test. For normal/boundary cases derive expected values before execution. For failure cases assert the required exception and compare complete relevant snapshots. Preserve one independent holdout case; run the same tests against two intentional implementation-only defects on a disposable copy, capture failures, restore and rerun. Do not change the tests merely to turn them green. Complete one genuine behavior-preserving refactor with a focused diff and before/after tests; fix semantic bugs separately.

## 9. Acceptance checklist and mastery

The authoritative scenarios, exact payloads, expected outcomes and error precedence are in [brief §13](01-inventory-domain-model.md#13-testing-and-acceptance-criteria). Map all 28 acceptance IDs to actual tests and evidence. The following compact checklist is an index, not a reduced test suite.

| IDs | Required checks |
|---|---|
| INV-01, INV-02 | Initial snapshot; successful reservation |
| INV-03, INV-04 | Oversell; invalid quantities; unchanged state |
| INV-05, INV-06 | Release; distinct SKU independence |
| INV-07, INV-08 | Duplicate/unknown SKU policy; reject all otherwise-valid terminal events in both terminal states |
| V01, V02, V03, V04 | Normalized keys; malformed SKU; raw/canonical lengths; product name bounds |
| V05, V06, V07, V08 | Invalid model shapes; initial quantity boundaries; receive limits; reserve exactly available |
| V09, V10, V11, V12 | Duplicate/unknown reservation; all 12 matrix cells (4 allowed, 8 rejected); full multi-reservation trace |
| V13, V14, V15, V16 | Immutable historical snapshots; independent/intentional shared repositories; repository and reservation capacity |
| V17, V18, V19, V20 | Error precedence; direct API/collaborator checks; fulfillment/release history; focused refactor and two detected defects |

For V15/V16 use bounded loops: at most 100 stored SKUs and 100 reservation records per SKU, plus the attempted extra entry needed to test rejection. Quantities up to 10,000 per SKU are this project's policy, not interpreter limits. Complete the detailed boundary tests, not just the ID names. An unresolved critical defect, missing mandatory test, wrong error, invalid state, unsafe input path or missing evidence blocks acceptance.

Use the nine P10-01–P10-09 gates in [brief §17](01-inventory-domain-model.md#17-mastery-gate-and-independent-defense). In particular, demonstrate admission evidence, object ownership, method binding, legal arithmetic and lifecycle, all 28 acceptance cases, holdout and defect evidence, review/refactor and ADR, an independent modification/test, and reproducibility. Answer the brief's ten defense prompts without AI. Do not replace these gates with a percentage or waive a required invariant. If a gate fails, revisit the smallest owning lesson/milestone and rerun focused and full tests. Project acceptance is separate from the forthcoming module gate.

## 10. Deliverables and evidence location

| Learner deliverable | Minimum expected content |
|---|---|
| Six Python source/demo modules | Runnable implementation, no unimplemented required paths, clear public contracts and no domain I/O |
| Test suite | Explicit mapping of INV-01–08 and V01–20, normal/boundary/failure cases, independent oracle and holdout |
| Implementation `README.md` | Environment, dependencies, exact workspace-relative run/test commands, expected and actual observations, limitations and evidence location |
| `architecture-and-decisions.md` | Diagrams, invariants, state ownership, ADR explaining model choices and dependency trade-offs |
| `review-checklist.md` | R01–R30 findings, severity, evidence, corrective actions and remaining limitations |
| `completion-evidence.md` | Actual version/OS, workspace and revision, test outputs, acceptance mapping, defect/restoration runs, refactor diff and independent defense/gate status |

Use the evidence record in brief §16. Keep saved logs or patches locally alongside evidence, with a relative reference to each in your evidence file. If Git is available record revisions; otherwise record dated diffs or copies. Use a row such as the following, filled with actual observations:

| Acceptance ID | Test name | Expected result | Observed result | Evidence location | Status |
|---|---|---|---|---|---|
| INV-03 | To be supplied by learner | InsufficientStockError; before/after snapshots equal | Not yet run | Pending | Pending |

The sample row intentionally records no successful execution. A reviewer should be able to open your lab README, use a compatible local interpreter, run the documented commands, locate the assertions, reproduce the synthetic outcomes and inspect evidence without hidden files or credentials. Preserve failures and corrective actions, not only the final green output.

## 11. Practical safety, limitations and independent work

Use synthetic records only; no real product/customer data, tokens, API keys or network calls. Work in an authorized disposable directory, avoid system files and unrelated repositories, and inspect AI-proposed dependencies and commands before executing them. Do not run unfamiliar generated scripts, download arbitrary packages, load untrusted serialized data or paste confidential material into AI tools. Avoid unbounded loops and background workers. Close any local evidence files you open; the domain itself owns no external handles. Keep `.venv/` and generated artifacts out of source control. Clean up only your own known disposable artifacts once required evidence is preserved; no broad deletion commands are needed.

Frozen records and underscore names do not enforce access control. The model does not provide persistence, locking, concurrent transaction safety, arbitrary-exception rollback or recovery after process termination. Separate repository ownership and before/after business-rejection checks apply to the specified single-process domain, not simultaneous access. Do not claim benchmarks or production security from a passing small test suite. Formal static checking, advanced protocols, object-model internals, performance measurement and distributed operations belong to later modules. No GPU or paid service is necessary.

Attempt each milestone and its tests before seeking AI assistance. Use AI for explanations or review of a small diff after independent effort, not for the complete implementation. Verify any generated code against the specification, explain every accepted change, retain independent test oracles and a holdout, and reject deleted tests, unjustified mocks, fake evidence, hidden dependencies and altered error contracts. Record AI involvement. Finish with the independent change and defense in §17; passing someone else's implementation is not evidence of your mastery.

## 12. Completion and curriculum handoff

- Project documentation is an instructional resource. Its presence does not prove that code exists, tests have passed, or you have completed the project.
- Learner acceptance remains pending until the implementation, all 28 acceptance cases, review, evidence and nine independent gates are satisfied.
- After acceptance, reuse the domain reasoning and relevant code in the stage-level `05-inventory-management-system/` project, which later introduces CLI and persistence under their owning modules. Do not implement those features here.
- Continue through Module 10's module README, practice questions and completion gate as those curriculum documents become available. Module 11 will strengthen typing and interface contracts.

Return to [the project specification](01-inventory-domain-model.md) and begin with the admission diagnostics and M1. Do not advance on the basis of documentation-generation progress alone.
