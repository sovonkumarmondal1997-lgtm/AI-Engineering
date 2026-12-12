# Module 10 — Object-Oriented Programming and Data Modelling

| Curriculum identity | Location |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C03-Object-Oriented and Advanced Python Programming/` |
| Module | `10-Object-Oriented-Programming-and-Data-Modelling/` |
| Document | Module-root `README.md` (not `Projects/README.md`) |
| Scheduled position | Category 15/69; module 15/18 |
| Reference baseline | Python 3.13; CPython reference interpreter |
| Planned workload | 24–38 hours including the module project, as estimated in the C03 roadmap; allow additional time for remediation or deeper practice |

## 1. Start here: purpose and outcomes

You already know how to represent data with variables, dictionaries and collections, organize computations with functions and validate inputs with exceptions. This module teaches you when and how to combine related state and behavior into Python objects. Instead of merely writing classes because they are available, learn to decide what owns the data, what operations are permitted, how callers interact with the model and what correctness means.

A domain model represents the important concepts and rules of a particular problem. For example, an inventory model may represent a product, available stock and reservations. A reservation operation must not allocate more stock than is available. A configuration record for an ML experiment may need stable values rather than a long-lived mutable object. Both are modelling problems, but they need different designs. A pure calculation may need nothing more than a function. The goal is to select the simplest design that preserves the required contract.

This is the first module of C03. It establishes the object mechanics and class-design reasoning required before studying typing and interface contracts (Module 11), reusable iteration and resource-management abstractions (Module 12), and the advanced Python data model (Module 13). It is not a course in neural network training, enterprise domain-driven design or distributed software architecture.

### Observable learning outcomes

By the end, you should be able to independently:

- Draw class and object-reference diagrams, distinguish identity from equality, trace method binding, and explain what belongs to a class versus a particular instance.
- Initialize objects consistently; select instance, class, static or module-level functions; implement an alternative constructor with appropriate input checks.
- Diagnose unintended shared mutable state and explain the ownership of references across collaborating objects.
- Define a small public interface and use encapsulation, abstraction and composition to protect meaningful state invariants. Explain why Python naming conventions are not access controls.
- Use inheritance and polymorphism where a shared behavioral contract justifies them; preserve inherited initialization requirements; explain `super()` without treating it as a fixed parent reference.
- Select ordinary classes, dataclasses and appropriate field options; reason about generated methods, default factories, frozen values, equality and validation. Compare dataclasses with attrs and explain the dependency trade-off.
- Model a bounded workflow with explicit enum values, legal transitions, guards and terminal-state rules; distinguish a valid state from a legal history.
- Review a class for responsibilities, contracts, testability and avoidable complexity; perform a small behavior-preserving refactor and verify it with unchanged tests.
- Implement and defend the integrated inventory domain model, including independently derived test expectations, unchanged state on rejected business operations, and reproducible evidence.

### Engineering mental model

```text
Problem requirements
        |
        v
Domain vocabulary and invariants
        |
        v
Choose data / function / object
        |
        v
Define state ownership and public behavior
        |
        v
Implement small operations and object collaboration
        |
        v
Test normal, boundary and failure cases
        |
        v
Review, refactor, explain and record evidence
```

This reasoning applies to backend order handling, data ingestion records, ML experiment configurations, MLOps job state, local model-provider adapters and AI request budgets. The examples and project are small local models; they are preparation for those systems, not claims of implementing production services.

## 2. Complete original module project tree

The following is the original curriculum structure, with filenames and ordering preserved. It contains four teaching subcategories, one project directory, twelve numbered topic files, two project documents and four module-root supporting documents (18 files total). Directory indentation is relative to this module. The separate implementation workspace described in the project brief is not part of this curriculum tree.

```text
10-Object-Oriented-Programming-and-Data-Modelling/
├── SC01-Classes-Objects-Attributes-and-Methods/
│   ├── 01-classes-and-objects-from-first-principles.md
│   ├── 02-self-instance-methods-and-init-from-first-principles.md
│   ├── 03-class-and-instance-attributes.md
│   └── 04-classmethod-staticmethod-and-alternative-constructors.md
├── SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/
│   ├── 05-encapsulation-abstraction-and-composition.md
│   ├── 06-inheritance-and-polymorphism.md
│   └── 07-inheritance-and-super-constructor-chaining.md
├── SC03-Dataclasses-Enums-and-State-Modelling/
│   ├── 08-dataclasses-and-data-models.md
│   ├── 09-dataclass-default-factory-frozen-models-and-validation-boundaries.md
│   ├── 10-advanced-dataclasses-and-attrs.md
│   └── 11-enums-and-state-machines.md
├── SC04-Class-Design-Review-and-Refactoring/
│   └── 12-class-design-review-and-refactoring-checklist.md
├── Projects/
│   ├── 01-inventory-domain-model.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Object-Oriented-Programming-and-Data-Modelling.md
```

The relative links below assume the files have been placed in their original locations, not in a flat downloads folder. A curriculum path may be defined before its corresponding document is authored or approved. In this generation sequence, the three other module-root supporting files are still scheduled for later delivery. Use their links once available; do not treat an unavailable file as a completed assessment or invent its requirements.

## 3. Prerequisites and admission

Module numbering does not guarantee that every required topic has already been learned. Review the actual prerequisite chain. Use earlier material only as needed; do not restart an entire category because one diagnostic fails.

| Prior learning | Required capability for M10 |
|---|---|
| Computer Fundamentals | Use an editor and local terminal, navigate files, distinguish an object reference from an assumed physical memory address, understand basic process memory and local execution. |
| C01 M01 — Computational Thinking and Program Design | Decompose requirements, trace state, distinguish preconditions, postconditions and edge cases. |
| C01 M02 — Python Core Language and Data Types | Use dictionaries, lists, tuples and primitive types; explain identity, equality, mutability, aliasing and missing versus empty values. |
| C01 M03 — Control Flow and Iteration | Express guards and branch conditions; iterate over small collections and reason about termination. |
| C01 M04 — Functions, Scope and Functional Programming | Define parameters and returns, explain argument binding and namespaces, distinguish mutation from rebinding and isolate pure functions. |
| C01 M05 — Problem Solving, Collections and Algorithmic Habits | Count/filter/group records; select dictionaries and sets appropriately; understand simple time/space cost reasoning. |
| C02 M06 — Exceptions, Validation and Resource Management | Raise useful errors, read tracebacks, reject invalid data explicitly, clean up resources you open. |
| C02 M07 — Text Files, Structured Data and CLI Programs | Basic local file access and structured records for the refactoring example; review before File 12 if needed. No CLI or persistence required in the project. |
| C04 M08 — Modules, Packages, Dependencies and Code Quality | Use a local virtual environment and the correct interpreter; manage imports, package versions and small code changes. |
| C05 M09 — Testing and Systematic Debugging | Write and execute a simple unit test with an independent expected result; inspect failures and rerun regression tests. |

M08 and M09 basics may be learned just in time as the category roadmap permits, but their own module completion gates remain separate. No full static type checker, advanced descriptor theory or multiple-inheritance analysis is an admission requirement. Before the attrs comparison in File 10, verify the M08 dependency-management basics.

### Admission diagnostic (before File 01)

Attempt these tasks without AI assistance. Write the prediction and then verify it with a small local program or unit test. The table operationalizes the category roadmap's entry checks; it is not a replacement for the stage-level prerequisites.

| Check | Independent task and evidence | If you cannot do it |
|---|---|---|
| A01 — Function and collection reasoning | Count a small set of synthetic records by category. Record the manually calculated counts and compare with your function. Include an empty input. | Revisit M04/M05. |
| A02 — Validation | Write a function accepting a nonnegative exact integer. Zero is valid; reject negative numbers, `True` and strings with a documented `ValueError` policy. | Revisit M02/M06. |
| A03 — References | Draw two names referring to one list. Predict the result of mutation through one name, then contrast it with rebinding a name. | Revisit M02 and argument sharing in M04. |
| A04 — Environment | Create an isolated local environment, identify its interpreter and run one short script. Record the actual version. | Revisit M08 and terminal fundamentals. |
| A05 — Traceback and test | Produce and interpret a meaningful exception; write a test that detects one deliberate incorrect result and passes again after restoration. | Revisit M06/M09. |

A failed check is a signal to remediate the specific prerequisite before the dependent lesson. Keep the prediction, actual result, failure explanation and rerun evidence. The project later has its own PRE-01–PRE-06 diagnostic; do not confuse the module entry diagnostic with project admission after the twelve lessons.

## 4. Learning sequence and complete file navigation

Open this README first, then use the [module roadmap](roadmap-Object-Oriented-Programming-and-Data-Modelling.md) when available to plan learning. Study the numbered lessons 01 → 12 in order. The tables identify each file's purpose and the evidence to aim for; the actual demonstrations, exercises and lesson-specific gates remain in the linked files. Complete the project after the lessons, then use the module practice questions and completion gate. This is a learning sequence, not the document-generation sequence.

### SC01 — Classes, Objects, Attributes and Methods

Establish class/object mechanics before abstract design. Focus on what a reference denotes, how an object is initialized, who owns a field and which receiver a method needs.

| Lesson | Purpose | Evidence to produce |
|---|---|---|
| [10.01 — Classes and objects from first principles](SC01-Classes-Objects-Attributes-and-Methods/01-classes-and-objects-from-first-principles.md) | Move from dictionary records and functions to a simple class when justified; understand instantiation, identity, state and behavior. | Two independent objects, a reference diagram, a reason to choose or avoid a class. |
| [10.02 — self, instance methods and init](SC01-Classes-Objects-Attributes-and-Methods/02-self-instance-methods-and-init-from-first-principles.md) | Trace receiver binding, initialization and object updates; distinguish construction from initialization. | Equivalent explicit and bound calls; initialized fields and failure tests. |
| [10.03 — Class and instance attributes](SC01-Classes-Objects-Attributes-and-Methods/03-class-and-instance-attributes.md) | Separate shared class-level defaults from instance state; diagnose aliasing and shadowing. | Reproduce shared-list leakage and demonstrate a repair with independent instances. |
| [10.04 — Class methods, static methods and alternative constructors](SC01-Classes-Objects-Attributes-and-Methods/04-classmethod-staticmethod-and-alternative-constructors.md) | Select a receiver and build validated objects from a representation without hard-coding a base class. | A receiver-aware constructor with subclass and invalid-input tests; justify method choice. |

### SC02 — Encapsulation, Composition, Inheritance and Polymorphism

Build meaningful object boundaries and object collaboration. Prefer straightforward composition where objects have different responsibilities; introduce inheritance when substitutability and the shared contract justify it.

| Lesson | Purpose | Evidence to produce |
|---|---|---|
| [10.05 — Encapsulation, abstraction and composition](SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/05-encapsulation-abstraction-and-composition.md) | Express a public interface, preserve an invariant, delegate work to collaborators and understand underscore conventions. | Valid and rejected state transitions, ownership diagram and two independent stock objects. |
| [10.06 — Inheritance and polymorphism](SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/06-inheritance-and-polymorphism.md) | Understand overriding, substitutability and duck typing; compare inheritance, composition and functions. | Two compatible implementations passing the same behavioral checks; justify design. |
| [10.07 — Inheritance and super constructor chaining](SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/07-inheritance-and-super-constructor-chaining.md) | Preserve base initialization and forward arguments correctly; preview method resolution order. | Trace initialization/delegation, detect missing or repeated initialization and correct it. |

### SC03 — Dataclasses, Enums and State Modelling

Use data models for values and explicit state transitions for workflows. Recognize the difference between convenience features, validated input and enforced domain rules.

| Lesson | Purpose | Evidence to produce |
|---|---|---|
| [10.08 — Dataclasses and data models](SC03-Dataclasses-Enums-and-State-Modelling/08-dataclasses-and-data-models.md) | Model fields and values using generated methods; understand conversion and annotation limitations. | Compare a manual class with a dataclass, inspect field/value behavior and show an invalid input that needs explicit validation. |
| [10.09 — Default factories, frozen models and validation boundaries](SC03-Dataclasses-Enums-and-State-Modelling/09-dataclass-default-factory-frozen-models-and-validation-boundaries.md) | Isolate mutable defaults, validate initialization and design stable snapshots; distinguish shallow freezing from deeper immutability. | Separate containers, nested-mutation counterexample, invariant tests and validated replacement. |
| [10.10 — Advanced dataclasses and attrs](SC03-Dataclasses-Enums-and-State-Modelling/10-advanced-dataclasses-and-attrs.md) | Explore field configuration, ordering, InitVar, keyword-only construction, inheritance, slots, validators and converters; choose a modelling library deliberately. | Compare models under common behavioral tests and record dependency/validation decisions. |
| [10.11 — Enums and state machines](SC03-Dataclasses-Enums-and-State-Modelling/11-enums-and-state-machines.md) | Represent known states and legal events, define transition rules and reject invalid transitions. | Explicit transition matrix, terminal-state checks, arithmetic invariants and unchanged snapshots after rejection. |

### SC04 — Class Design Review and Refactoring

Apply design reasoning to existing code. Separate a structural improvement from a change in behavior; preserve the contract while changing the implementation.

| Lesson | Purpose | Evidence to produce |
|---|---|---|
| [10.12 — Class design review and refactoring checklist](SC04-Class-Design-Review-and-Refactoring/12-class-design-review-and-refactoring-checklist.md) | Review responsibilities, cohesion, coupling, state ownership, errors and tests. Use the R01–R30 checklist and an ADR to justify focused refactoring. | Review findings, unchanged regression tests, before/after diff, independently detected defect and explanation. |

### Projects and supporting files

| File | Role and when to use it |
|---|---|
| [Projects/README.md](Projects/README.md) | Project orientation, workspace setup, lesson-to-project map, implementation milestones and run/test workflow. Read before beginning the project. |
| [Projects/01-inventory-domain-model.md](Projects/01-inventory-domain-model.md) | Governing project specification, business requirements, model contracts, acceptance scenarios, deliverables and independent defense. Implement it after all twelve lessons. |
| `README.md` (this file) | Module entry point, original tree, navigation, prerequisites, environment and handoff. |
| [completion-gate.md](completion-gate.md) | The scheduled module-level evidence and mastery assessment. Use it for the final module decision after the project and practice; not a substitute for the project gate. |
| [practice-questions.md](practice-questions.md) | The scheduled module-wide retrieval, reasoning, debugging and coding assessment. Answer before using AI or executing experiments; verify reasoning afterwards as instructed. |
| [roadmap-Object-Oriented-Programming-and-Data-Modelling.md](roadmap-Object-Oriented-Programming-and-Data-Modelling.md) | The scheduled detailed study plan and dependency-aware progress guide. Consult it throughout the module when available. |

## 5. Study method and conditional-depth topics

Plan work in small sessions. The roadmap's 24–38-hour estimate includes the project. The separate project brief suggests 8–12 focused hours for implementation, excluding remediation. These planning estimates are not deadlines, guarantees or additive to the total; the detailed lessons contain their own estimates, and a beginner may need longer than the roadmap. Record actual time rather than compressing an exercise to meet an estimate.

For each lesson:

1. Review the admission checks and owning prerequisites. Read the concepts and draw the relevant state, call or reference diagram.
2. Predict the output and failure behavior of each example before running it. Hand-write and execute the demonstration in a separate local file. Compare the actual result against the stated observation.
3. Complete the guided exercises, then the independent tasks without copying a worked solution. Introduce a deliberate defect on a disposable copy and verify that an independently derived test rejects it.
4. Restore the correct code, rerun the full applicable tests and explain the mechanism and trade-off without AI. Record evidence and remediate any failed lesson criterion before relying on that skill in later work.
5. Revisit a prior topic when a later exercise exposes a gap. Use the lesson's own gate and the module roadmap rather than a self-reported mastery score.

### Core now, deeper revisit later

All twelve topics remain in scope. The C03 roadmap distinguishes required orientation from later complex implementation. Do not skip a named topic because it has a later owner.

| Required here | Later depth owner |
|---|---|
| Ordinary class creation, initialization and binding | M13 object construction (`__new__`), special methods and descriptor machinery |
| Ordinary attribute lookup, `ClassVar` awareness, one simple property | M11 typing semantics; M13 properties, descriptor precedence and object representation |
| Single inheritance, overriding and foundational `super()`/MRO | M13 C3 linearization, diamond inheritance, mixins and cooperative multiple inheritance |
| Dataclass generated methods, field selection, default factories, frozen models and validation | M13 comparison, hashing, layout and object lifecycle; M11 full static contracts |
| Advanced dataclass options and attrs comparison, introductory slots/weak-reference awareness | M13 deeper slots/layout and weak-reference/lifecycle reasoning; revisit advanced attrs/model customization only after core skills |
| Enum-based local state machine and invalid-transition testing | C06 concurrency and later transactional/distributed workflow design; not part of this module's project |
| Class-design review, simple composition, focused refactor and ADR | M16 comprehensive design principles and patterns, M23 code review/refactoring, M20 advanced testing |

If the approved attrs installation is unavailable, complete the standard-library parts of File 10 first and mark the executable comparison pending rather than claiming a pass. Core inventory acceptance does not require an attrs implementation. The lesson comparison is a named learning activity, not a mandatory runtime dependency for the project. Similarly, introductory slots and weak references do not require interpreter memory benchmarking here.

## 6. Tools, environment and dependency policy

Use a local computer with a supported Python 3.13 patch release, a text editor/IDE, a terminal and sufficient permission to create a disposable workspace. CPython is the reference implementation; the roadmap's observed 3.13.5 environment is not a recommendation to install an older patch or a promise of equivalence across implementations. Record actual Python version and operating system. Git is useful for small reviewable changes; where unavailable, keep dated before/after copies. No GPU, cloud account, real dataset or paid AI service is required.

| Dependency | Role | Requirement |
|---|---|---|
| Python built-ins, `dataclasses`, `enum` | Core object, data and state models | Standard library; use Python 3.13 baseline |
| `unittest` | Run behavioral tests | Standard library; default testing workflow |
| `venv` and `pip` | Isolate environment; manage comparison dependency | M08 practices; no install needed for core standard-library examples |
| `attrs==26.1.0` | File 10 third-party comparison | Required for executing its attrs examples; not needed for the core project |
| pytest, mypy, Pyright | Optional alternative testing or later type-checking study | Not mandatory for M10; do not install merely to satisfy a nonexistent gate |

Use the lesson-specific instructions for additional standard-library imports. Python 3.13 covers the modern dataclass features used here; older versions differ in available options and some behavior. The attrs pin matches File 10, not a claim of newest or security-audited dependency status. Do not replace attrs with the similarly named `attr` distribution. For an approved comparison installation, follow File 10 and M08's trusted index, version and dependency-check instructions. Use a separate environment if appropriate, record the exact version and do not install into system Python. Follow organizational dependency policies if applicable.

### Local execution workflow

Create a new local folder that you own (for example, `oop-module10-lab/`) and open a terminal there. Keep lesson experiments separate from the curriculum files and from `inventory-domain-lab/`, the separate project workspace. Do not overwrite an existing unrelated environment. Confirm the interpreter selects Python 3.13 before using it to create the environment:

```bash
python --version
python -m venv .venv
```

If needed, select a verified `python3` executable or Windows `py -3.13` instead. The following commands use the environment executable directly; activation is not necessary. Create your lesson scripts/test files before running them, following each lesson's actual filenames and instructions.

Linux/macOS:

```bash
./.venv/bin/python --version
./.venv/bin/python -m pip --version
```

Windows PowerShell:

```powershell
& .\.venv\Scripts\python.exe --version
& .\.venv\Scripts\python.exe -m pip --version
```

For a lesson with a standalone demonstration, save the block in a new script and execute it using the verified environment's interpreter. For a standalone test module, run it according to the lesson's instructions. Once you have created a `tests/` directory containing actual tests in the implementation workspace, the generic discovery commands are:

```bash
./.venv/bin/python -m unittest discover -s tests -v
```

```powershell
& .\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

Do not run discovery against a missing directory or accept a zero-test result. Confirm the test count and assertion coverage, read failures and rerun relevant tests after corrections. Run normal teaching examples without `-O`; illustrative assertions do not validate untrusted external input. Test files and scripts must not be named after imported standard-library modules. Record actual commands, exit status, version, expected and observed behavior, test inventory and unresolved issues. See the [project README](Projects/README.md) for project-specific commands and deliverables.

## 7. Integrated practical project

The Inventory Domain Model project consolidates all twelve lessons in a synthetic, local, synchronous, single-process in-memory domain. Read [Projects/README.md](Projects/README.md), then the [project specification](Projects/01-inventory-domain-model.md). The specification governs exact method signatures, data limits, error policies and state transitions; this overview does not alter those contracts.

```text
Caller -> InventoryService -> InventoryRepository
                                     |
                                     v
                               SKU -> Stock
                                       |-- Product / SKU
                                       |-- Reservation records / ReservationState
                                       `-- StockSnapshot observations
                        Validation functions and domain exceptions
```

You will design immutable value identifiers and records, a mutable stock aggregate, a dictionary-backed repository and a service that delegates to the domain. Preserve stock arithmetic and legal reservation transitions. Explain the owner of each mutation and why a stable snapshot should not expose live mutable state. Use composition rather than adding an inheritance hierarchy without a need. Compare class and dataclass approaches, with the attrs implementation optional for project acceptance.

Follow the eight implementation milestones M1–M8 in the brief: requirements and test planning; value models; stock operations; reservation lifecycle; repository/service composition; behavioral verification; review/refactor; independent defense. Complete PRE-01–PRE-06 before implementation. Build in the proposed separate `inventory-domain-lab/` workspace, not in this module's `Projects/` curriculum directory. You must write the implementation and tests yourself. No complete learner solution is supplied by these documents.

The required project scope is 28 acceptance criteria: the eight preserved roadmap IDs INV-01–INV-08 and twenty additional IDs V01–V20. Include all 12 state/event combinations, the multi-reservation trace, boundary values, distinct SKU/repository ownership, exception precedence and unchanged-state checks after rejected business operations. Complete P10-01–P10-09 and the ten independent defense prompts in the project brief. Use the actual tests, not a checklist of names, to establish acceptance. The project also requires one independent holdout case, detection of two implementation-only defects, a restored passing suite and one focused behavior-preserving refactor.

Deliver the source modules and demo, test suite, implementation README, architecture-and-decisions document (including ADR), review checklist and completion evidence as specified. The project is not a CLI, database, concurrent transaction system, network API or deployable inventory product. Capacity and quantity bounds are teaching-domain policies, not general Python limits. Reuse the resulting domain reasoning in the later stage-level `05-inventory-management-system/` project after acceptance, adding CLI and persistence only under their owning curriculum requirements.

## 8. Shared standards and evidence workflow

The shared standards live at the stage level, two directory levels above this module. Use their actual approved contents when available; the following map identifies when each is needed. It does not recreate a missing template or define a substitute stage-wide policy. If a required standard is unavailable, record that dependency and resolve it before claiming standards compliance.

| Shared file | Where to apply it |
|---|---|
| [Shared standards README](../../00-Shared_Standards_and_Templates/README.md) | Locate the approved templates and governing engineering practices before starting. |
| [lesson-template.md](../../00-Shared_Standards_and_Templates/lesson-template.md) | Organize lesson notes, prerequisites, worked examples, scope and mastery evidence. |
| [coding-exercise-template.md](../../00-Shared_Standards_and_Templates/coding-exercise-template.md) | Record exercise requirements, independent solution, examples and acceptance checks. |
| [test-plan-and-edge-case-template.md](../../00-Shared_Standards_and_Templates/test-plan-and-edge-case-template.md) | Design normal, boundary, invalid and failure cases before implementation. |
| [architecture-decision-record-template.md](../../00-Shared_Standards_and_Templates/architecture-decision-record-template.md) | Record why the project uses immutable values, a mutable aggregate, composition and its chosen dependency policy. |
| [code-review-checklist.md](../../00-Shared_Standards_and_Templates/code-review-checklist.md) | Apply during File 12 and project review alongside the R01–R30 class-design checklist. |
| [project-readme-template.md](../../00-Shared_Standards_and_Templates/project-readme-template.md) | Document your separate lab implementation, environment, commands, architecture, limitations and evidence locations. |
| [security-and-data-handling-checklist.md](../../00-Shared_Standards_and_Templates/security-and-data-handling-checklist.md) | Review input, data and credential safety, dependencies, resource bounds and authorized execution. |
| [completion-evidence-template.md](../../00-Shared_Standards_and_Templates/completion-evidence-template.md) | Record actual results, tests, artifacts, independent defense, remediation and mastery decisions. |

Use the [stage progress tracker](../../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md), the [project acceptance and evidence standard](../../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md), the [source and version register](../../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/source-and-version-register.md) and the [AI-assisted coding verification rules](../../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md) under their governing stage procedures. Module evidence should feed these records rather than creating a conflicting stage policy.

For each learning activity, retain the requirement or criterion ID, code location/revision, predicted result, actual execution command, observed result, status, and any correction or remediation. A blank sample record is not evidence of a passing test. Save logs and diffs in your authorized workspace and reference them from your evidence file. Distinguish individual test methods from parameterized/subtest cases and repeated regression runs. Document justified N/A items, but do not waive critical requirements.

## 9. Assessment, completion and independent defense

Use the lesson-specific mastery gates throughout the module; use the project gate after your implementation; then use [practice-questions.md](practice-questions.md) and [completion-gate.md](completion-gate.md) when authored and available. The following is the readiness summary taken from the module roadmap and existing project brief, not the final module gate or an alternative scoring rubric.

| Readiness dimension | Required evidence to bring to the module gate |
|---|---|
| Foundational object mechanics | Independently explain identity, object references and method binding, and demonstrate independent instance state. |
| Design judgment | Explain when a class is excessive; justify composition or inheritance using a concrete behavioral contract. |
| Model correctness | Demonstrate initialization, validation, safe mutable defaults, frozen-model limitations and controlled mutation. |
| State modelling | Pass independent state, mutation and transition tests; explain rejected operations and state preservation. |
| Project acceptance | Actual project passes all mandatory acceptance cases and P10 gates; provide real execution evidence, not author examples. |
| Review and independence | Explain a small refactor with unchanged passing tests and show an independent modification, holdout and defect-detection evidence. |
| Reproducibility and safety | Record environment and dependencies, actual commands, code/revision, inputs, outcomes, limitations and safe data handling. |

A missing mandatory test or evidence item, an unresolved critical defect, an unsafe input path or an incorrect behavioral contract is blocking. If a check fails, return to the smallest relevant lesson or project milestone, correct the implementation, rerun the focused and full relevant tests and update the evidence. Do not assign a self-reported mastery percentage. The later completion gate must establish the actual module decision; passing project tests alone does not establish the ability to explain or modify the design independently.

## 10. Practical safety, resource management and AI-assisted coding

Work in authorized disposable local folders and use synthetic records. Never paste credentials, real customer records, private code or confidential datasets into exercises or AI tools. Do not download arbitrary dependencies, execute unknown scripts, bypass environment protections or load untrusted serialized objects. Inspect generated commands and small diffs before running them. Never use broad deletion commands to clean up learning files. Preserve evidence before removing only your own known temporary artifacts.

Use small bounded inputs and loops; the project brief provides exact capacity policies for project tests. Close any files or temporary resources you open using the resource-management techniques from M06. A Python object becoming unreachable is not a reliable plan for releasing external resources. Frozen models and underscore naming are not security mechanisms. A virtual environment isolates package installations; it is not a security sandbox. No background workers, remote services or uncontrolled workloads are needed. Stop and diagnose unexpectedly long-running examples rather than scaling them blindly. Do not claim production security or performance from these teaching tests.

Complete the first attempt and expected-result calculations without AI. Use AI to explain a localized uncertainty or review an already attempted change, not to produce an entire independent exercise or project. Before accepting generated code, read it, explain its state changes, run independently written tests, inspect dependencies and check that the diff does not delete tests, hide failures, mock away core behavior, change a contract silently or fabricate evidence. Preserve an independent holdout, record AI involvement, restore deliberate defects and rerun tests. Complete mastery defense without AI assistance. Tool-generated success messages do not replace your own observed evidence.

## 11. Downstream curriculum and next actions

Module 10 establishes state, responsibility, composition and behavior. Later modules add additional dimensions rather than replacing this work.

| Curriculum destination | Transfer from this module |
|---|---|
| [M11 — Python Typing and Interface Contracts](../11-Python-Typing-and-Interface-Contracts/README.md) | Annotate the object and callable contracts already understood; add static checks and protocols without confusing them with runtime validation. |
| [M12 — Iterators, Generators, Decorators and Context Managers](../12-Iterators-Generators-Decorators-and-Context-Managers/README.md) | Apply object behavior, functions and ownership to iteration, wrappers, lazy execution and explicit cleanup. |
| [M13 — Advanced Python Data Model and Object Design](../13-Advanced-Python-Data-Model-and-Object-Design/README.md) | Deepen construction, special methods, equality/hash contracts, descriptors, MRO, slots and lifecycle mechanisms. |
| C04 — Software Design, Architecture and Package Engineering | Extend the small class-design decisions into layered components, public APIs, package engineering and review. |
| C05 — Software Quality, Security and Production Engineering | Expand test design, runtime boundaries, security review and operational quality under their owning modules. |
| C06 — Concurrency, Parallelism and Performance Engineering | Revisit state ownership under concurrency and evaluate costs with actual measurements, not assumptions. |
| C07 — Advanced Python Language and Runtime Engineering | Investigate metaprogramming and implementation-specific internals after the data model foundations. |
| Data Structures & Algorithms stage | Apply object/reference reasoning and predictable container/value contracts where appropriate; keep algorithm selection and complexity analysis under DSA. |
| Data, ML and AI engineering disciplines | Reuse clear model contracts for records, configurations, adapters and job state; later study actual systems, deployment and reliability. |

Begin with the admission diagnostic in §3, then [File 01](SC01-Classes-Objects-Attributes-and-Methods/01-classes-and-objects-from-first-principles.md). If you are returning after the twelve lessons, open [Projects/README.md](Projects/README.md) and verify project admission. If you have already implemented the project, review its acceptance evidence and complete the scheduled module assessments. Only proceed to Module 11 when the required Module 10 gate has been satisfied or the governing curriculum explicitly permits a prerequisite-aware revisit.

Documentation-generation progress is distinct from formal approval, learner implementation and demonstrated mastery. An authored README, test example or project specification is not evidence that you have completed the learning activities.
