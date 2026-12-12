# Module 13 — Advanced Python Data Model and Object Design

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `13-Advanced-Python-Data-Model-and-Object-Design/`  
**File:** `README.md` (module root, not `Projects/README.md`)  
**Scheduled position:** 66/69 (category), 17/20 (module)  
**Learning baseline:** Python 3.13, local synchronous execution, standard-library runtime  
**Module inventory:** 14 theoretical lessons, 2 project documents, 4 module-level support documents.

## 1. Module orientation

### 1.1 What you will learn and why

A class is more useful when it behaves predictably with the operations that Python programmers already know. A collection should work with `len`, indexing and iteration; a value used as a dictionary key should have a coherent equality and hashing policy; a resource-owning component must make its lifetime explicit. Python's data model provides the conventions through which objects participate in those operations. Knowing the conventions lets you design classes that fit naturally into other Python code rather than requiring every caller to learn a private set of rules.

This module builds on the object-oriented programming, type contracts and resource-management techniques of Modules 10–12. It moves from creating valid objects to expressing behavioral contracts, reasoning about lookup and inheritance, and understanding object storage and lifetime. The primary objective is **predictable, testable object behavior**, not implementing as many special methods as possible.

Imagine an offline evaluation workflow that selects synthetic dataset record identifiers. It needs ordered, repeatable traversal and sometimes a stable in-process value key. A plain list may be sufficient for many callers; a tuple may be sufficient when no domain rules are needed. A custom collection is justified only if it adds a useful validated interface. You will explore this decision in the module project. No AI model, cloud service or GPU is needed.

### 1.2 Learning outcomes

By the end of the module, you should independently be able to:

- Explain object creation versus initialization, select a factory or ordinary class where appropriate, and enforce invariants before exposing usable objects.
- Design useful, non-sensitive representations, coherent equality and hashing, and a consistent ordering policy only when the domain requires it.
- Implement indexing, slicing, length, repeatable traversal and membership with appropriate errors; reason about numeric/reflected operations and callable object state.
- Select an abstract base class (ABC), a typing protocol or ordinary duck typing based on the interface you need; verify behavior separately from interface membership or static compatibility.
- Use properties for managed and computed attributes; explain descriptor precedence, ordinary instance and class lookup, and special-method dispatch.
- Calculate representative method resolution orders (MROs), trace `super()` and cooperative initialization, detect collisions and replace inappropriate mixins with composition.
- Explain slots, instance dictionaries, weak-reference support, shallow/deep copying, restoration hooks, object reachability and CPython garbage collection. Distinguish documented language behavior from measurements on a specific interpreter.
- Independently implement and test a bounded custom collection, defend its value contract and trade-offs, investigate a failing test and provide reproducible evidence.

### 1.3 Position in the curriculum and scope

| Prior or subsequent owner | Relationship to this module |
|---|---|
| M10 — Object-Oriented Programming and Data Modelling | Class state, construction, invariants, composition, inheritance and dataclasses are the starting point. |
| M11 — Python Typing and Interface Contracts | Use annotations and protocols to communicate interfaces; keep runtime validation separate. |
| M12 — Iterators, Generators, Decorators and Context Managers | Apply iteration and explicit cleanup rather than re-teaching the complete protocols. |
| M14/M15 — Standard Library Toolkit; Bytes, Binary Data and Advanced Text Processing | Develop broader copying, serialization, weak-reference and binary/text skills in their owning modules. |
| M16/M23 — Software Design and Code Review | Build on the ability to defend an interface and refactor it with regression tests. |
| M17/M18/M20 — Security, Production and Testing | Extend safety, reliability and test architecture; the local labs are not production certification. |
| M19/M21 — Concurrency and Performance | Extend thread/process safety and formal profiling. The examples here do not establish concurrent correctness or universal speed improvements. |
| M24/M26/M27 — Advanced Language and Runtime Engineering | Deepen compatibility, metaprogramming and CPython internals. Do not implement a custom allocator, metaclass framework or garbage collector here. |
| Data Structures & Algorithms (DSA) | Use coherent sequence, equality, ordering and node contracts when implementing data structures; prefer built-ins for ordinary algorithm tasks. |

## 2. Original project tree and document responsibilities

The following tree is the curriculum documentation structure, not an instruction to create a new implementation repository inside it. Do not change names or numbering to reflect a different study order. The review reports and your local code/evidence are separate artifacts.

```text
13-Advanced-Python-Data-Model-and-Object-Design/
├── SC01-Object-Construction-Representation-and-Comparison/
│   ├── 01-init-new-and-object-construction.md
│   ├── 02-dunder-methods-repr-str-eq-and-hash.md
│   └── 03-rich-comparison-and-total-ordering.md
├── SC02-Container-Numeric-and-Callable-Protocols/
│   ├── 04-container-protocols-getitem-len-iter-and-contains.md
│   ├── 05-operator-overloading-and-numeric-protocols.md
│   ├── 07-callable-objects-with-call.md
│   └── 08-abstract-base-classes-and-collections-abc.md
├── SC03-Properties-Descriptors-and-Attribute-Lookup/
│   ├── 06-properties-and-computed-attributes.md
│   └── 11-descriptors-and-attribute-lookup-order.md
├── SC04-Inheritance-MRO-and-Mixins/
│   ├── 09-mro-super-and-cooperative-inheritance.md
│   └── 10-mixins-and-multiple-inheritance-pitfalls.md
├── SC05-Memory-Layout-Copying-and-Object-Lifecycle/
│   ├── 12-slots-and-memory-layout.md
│   ├── 13-copying-pickling-and-object-lifecycle-hooks.md
│   └── 14-python-object-model-and-garbage-collection.md
├── Projects/
│   ├── 01-custom-collection-and-equality-contract.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Advanced-Python-Data-Model-and-Object-Design.md
```

### 2.1 Purpose of each subcategory

| Subcategory | Responsibility | Evidence to develop |
|---|---|---|
| SC01 — Object Construction, Representation and Comparison | Establish the basic object contracts used by later protocols. | Construction traces, equality/hash law tests, ordering or sorting-key decisions. |
| SC02 — Container, Numeric and Callable Protocols | Make custom objects usable with Python operations and collection interfaces. | Container boundaries and repeatability, operator dispatch, callable isolation and ABC behavior. |
| SC03 — Properties, Descriptors and Attribute Lookup | Understand managed attributes and predict access resolution. | Validation before mutation, per-instance state, lookup predictions and descriptor isolation. |
| SC04 — Inheritance, MRO and Mixins | Explain how inheritance resolves behavior and when not to use it. | Hand-calculated MRO, once-only initialization tests and composition comparison. |
| SC05 — Memory Layout, Copying and Object Lifecycle | Reason about storage, references, restoration and cleanup. | Matched-workload memory observations, graph identity tests, restoration safety, explicit cleanup. |
| `Projects/` | Integrate the most relevant contracts into a small independently implemented collection. | Source code, independent tests, checker results, design decisions and defense. |

### 2.2 Supporting documents — start and return here

| Document | Use | Availability at this README revision |
|---|---|---|
| [Project orientation](Projects/README.md) | Setup, navigation, milestones and evidence map for the collection project. | Generated review candidate. |
| [Project specification](Projects/01-custom-collection-and-equality-contract.md) | Detailed functional/non-functional requirements, interface, tests, acceptance criteria and assessment. | Generated review candidate. |
| `README.md` (this file) | Module map, admission requirements, study order and completion workflow. | This document. |
| [completion-gate.md](completion-gate.md) | Wider Module 13 competency verification, project acceptance, remediation and progression. | Scheduled 67/69; pending generation. |
| [practice-questions.md](practice-questions.md) | Progressive conceptual, tracing, coding and engineering assessment. | Scheduled 68/69; pending generation. |
| [roadmap-Advanced-Python-Data-Model-and-Object-Design.md](roadmap-Advanced-Python-Data-Model-and-Object-Design.md) | Detailed module study plan and prerequisites, without duplicating lesson explanations. | Scheduled 69/69; identity and approval of any existing version must be verified before replacement. |

The last three links are intentional navigation to scheduled original files. They will resolve once the applicable documents are placed in the module root. Until then, use the attached C03 category roadmap as the study-plan reference and the individual lesson/project mastery sections for provisional learning guidance. Do not treat provisional guidance as a replacement for a missing approved gate. The project specification owns detailed project behavior; the module gate owns wider module completion. This README is not either gate.

## 3. Admission — check prerequisites before advancing

Do the following without AI or a prepared solution. You may consult earlier lessons during remediation, then retest yourself with changed inputs. Write down the expected behavior before running a diagnostic. If a mandatory prerequisite is missing, study the owning topic; do not substitute reading this README for hands-on readiness.

| Prerequisite | Diagnostic | If you cannot complete it |
|---|---|---|
| Computer Fundamentals — memory and operating systems | Draw two names pointing to one object; explain how process memory differs from a file handle or socket. | Review memory and process fundamentals; do not infer object size from virtual memory. |
| M02 — core types and object semantics | Contrast `is` and `==`, tuple and list, mutation and reassignment; trace a nested alias. | Revisit mutability, identity, equality and hashability. |
| M03–04 — control flow, functions and arguments | Write a small keyword-only function with explicit validation; trace argument sharing and a closure. | Revisit argument binding, mutable defaults and closures. |
| M05 — collections and algorithmic habits | Preserve duplicates in a list; compare tuple indexing with a membership scan and explain their costs. | Repeat collection selection, sorting and Big-O practice. |
| M06 — exceptions and resource management | Reject an invalid argument with a deliberate exception; show that a `with` block releases a resource after an error. | Review specific catches, boundary validation and deterministic cleanup. |
| M08 — modules and environments | Select the intended interpreter, create a local virtual environment and run a file with the main guard. | Review reproducible environment and import workflows. |
| M09 — testing and systematic debugging | Write a test with independently known expected output; introduce one defect and observe a failure. | Review basic unit tests and traceback investigation. |
| M10 — OOP and modelling | Implement two independently initialized objects, preserve a state invariant and compare a dataclass with a manual class. | Revisit 10.02, 10.03, 10.05, 10.07–10.10. |
| M11 — typing and interfaces | Describe a typed collection consumer and distinguish a static mismatch from a runtime invalid value. | Revisit 11.01, 11.04, 11.06–11.09 and 11.10 for callable contracts. |
| M12 — iteration and resource scopes | Implement a simple iterator or generator, demonstrate exhaustion and explain why breaking a loop is not a general cleanup guarantee. | Revisit 12.01, 12.06–12.08; review callable wrapping as needed. |

Keep a readiness record with diagnostic, predicted result, observed result, code/test path, date and any help received. Mark prerequisites verified, pending or blocked on evidence, not confidence. M14 copying/weak references are helpful prior exposure if already studied; 13.13–14 teach the local concepts needed here and M14 owns broader toolkit practice. Do not reorder the entire stage to satisfy optional depth.

## 4. Recommended learning sequence and individual lesson map

Study order: **01 → 02 → 03 → 04 → 05 → 07 → 08 → 06 → 09 → 10 → 11 → 12 → 13 → 14 → project → assessment → gate**.

The category roadmap specifies this prerequisite-aware order. Document generation used `... 08 → 06 → 11 → 09 → 10 ...`; that order is not the recommended learning order. In particular, use 13.09 MRO basics before attempting detailed descriptor resolution in 13.11. The lesson 13.11 bridge is useful orientation, not a substitute for 13.09. Study 13.10 before the deeper descriptor exercises as scheduled by the roadmap. Nothing is skipped or renumbered.

| Study step | Lesson (exact original path) | Prerequisite and purpose | Minimum independent evidence |
|---:|---|---|---|
| 1 | [13.01 — Object construction](SC01-Object-Construction-Representation-and-Comparison/01-init-new-and-object-construction.md) | M10 initialization, M11 `Self`; distinguish `__new__` and `__init__`, including immutable subclasses and skipped initialization. | Trace both methods, explain when `__init__` is skipped, reject invalid state and justify a simpler factory. |
| 2 | [13.02 — Representation, equality and hashing](SC01-Object-Construction-Representation-and-Comparison/02-dunder-methods-repr-str-eq-and-hash.md) | M10 value models, M05 hash collections, 13.01; define representation and stable value contracts. | Test equal keys, unequal values, unsupported types, safe repr and stability after rejected mutation. |
| 3 | [13.03 — Rich comparison and total ordering](SC01-Object-Construction-Representation-and-Comparison/03-rich-comparison-and-total-ordering.md) | 13.02, M05 sorting; comparison dispatch, partial/total order, explicit key alternatives. | Test representative ordering laws; justify whether an object-wide order is meaningful. |
| 4 | [13.04 — Container protocols](SC02-Container-Numeric-and-Callable-Protocols/04-container-protocols-getitem-len-iter-and-contains.md) | 12.01, 13.02; index, slice, length, iteration and membership. | Match tuple behavior for sequence cases, test errors and repeated iteration. |
| 5 | [13.05 — Numeric protocols](SC02-Container-Numeric-and-Callable-Protocols/05-operator-overloading-and-numeric-protocols.md) | M02 numbers, 13.02–03; binary, reflected, in-place operations, numeric conversion and unit rules. | Trace reflected calls, reject incompatible values and distinguish mutation from replacement. |
| 6 | [13.07 — Callable objects](SC02-Container-Numeric-and-Callable-Protocols/07-callable-objects-with-call.md) | M04 callables, M10 state, 11.10; functions, closures and callable classes. | Implement a stateful callable; test independent state, errors and typed consumer behavior. |
| 7 | [13.08 — ABCs and collections.abc](SC02-Container-Numeric-and-Callable-Protocols/08-abstract-base-classes-and-collections-abc.md) | M10 inheritance, 11.06 protocols, 13.04; abstract methods, virtual subclasses and collection ABCs. | Select Sequence or Mapping where suitable, test behavior and explain inherited mixin costs. |
| 8 | [13.06 — Properties and computed attributes](SC03-Properties-Descriptors-and-Attribute-Lookup/06-properties-and-computed-attributes.md) | M10 attributes and invariants; getters, setters, deletion and cached computation. | Verify valid/invalid updates, computed values and cache invalidation. |
| 9 | [13.09 — MRO, super and cooperative inheritance](SC04-Inheritance-MRO-and-Mixins/09-mro-super-and-cooperative-inheritance.md) | 10.07, 13.01; diamond inheritance and C3. | Calculate MRO before executing, compare actual `__mro__` and test once-only forwarding. |
| 10 | [13.10 — Mixins and multiple inheritance pitfalls](SC04-Inheritance-MRO-and-Mixins/10-mixins-and-multiple-inheritance-pitfalls.md) | 13.09, 10.05; hidden dependencies, collisions and composition. | Diagnose a collision and refactor while retaining the defined behavioral contract. |
| 11 | [13.11 — Descriptors and lookup](SC03-Properties-Descriptors-and-Attribute-Lookup/11-descriptors-and-attribute-lookup-order.md) | 13.06, 13.09, 10.03; data/non-data descriptors, namespace precedence and binding. | Predict competing attributes, test class access and per-instance storage; distinguish implicit special-method lookup. |
| 12 | [13.12 — Slots and memory layout](SC05-Memory-Layout-Copying-and-Object-Lifecycle/12-slots-and-memory-layout.md) | 10.10, 13.11, M02 references; slots, inheritance, weakrefs and equivalent-workload measurements. | Check slot behavior and report a bounded measured comparison with limitations. |
| 13 | [13.13 — Copying, pickling and lifecycle hooks](SC05-Memory-Layout-Copying-and-Object-Lifecycle/13-copying-pickling-and-object-lifecycle-hooks.md) | M02 aliasing, M10 dataclasses, 13.01/12; copy policies, cycles, memoization and trusted reconstruction. | Trace object graphs, test sharing/copy invariants and validate state restoration using only locally generated trusted payloads. |
| 14 | [13.14 — Object model and garbage collection](SC05-Memory-Layout-Copying-and-Object-Lifecycle/14-python-object-model-and-garbage-collection.md) | 13.12–13, M06 cleanup and OS memory; reachability, GC, weak references and finalization. | Explain a retained object, measure a bounded experiment and demonstrate deterministic cleanup separately. |

### 4.1 Depth, planning and revision

The roadmap's initial planning estimate is 30–48 hours for this module including its lab. The individually expanded lessons have more extensive guided and independent work than the initial roadmap outlines. The project specification proposes 10–16 hours for the project alone. These are planning estimates, not a deadline or measured learning duration; do not add the project estimate to the original inclusive estimate and treat the sum as authoritative. Budget time by each actual lesson, recording remediation and independent work in the stage progress tracker. Advance by verified competency, not elapsed time.

Custom numeric protocols, descriptors, advanced multiple inheritance, slots and GC diagnostics are mandatory orientation topics because they are part of the original tree. Work through the small demonstrations, exercises and prescribed assessments; revisit exotic numeric interoperability, complex descriptor frameworks, complicated hierarchies or deep runtime investigations after the core gates. The module does not require adding every mechanism to the project. Optional extensions do not substitute for failed core requirements.

## 5. Environment, dependencies and execution

Use a supported patch release in the Python 3.13 series as the curriculum baseline; 3.13.5 is the earlier reviewer execution environment, not a recommendation to install an outdated patch. Use a local editor, terminal, optional Git, and a user-owned disposable workspace outside the curriculum tree. Record the actual interpreter/version, OS, architecture and dependencies. Use normal Python execution, not `-O`, because illustrative assertions should remain active. External-input validation must use explicit checks, not assertions.

| Tool or library | Purpose and availability |
|---|---|
| `venv`, `unittest`, `typing`, `dataclasses` | Standard-library environment, tests, type hints and value models. |
| `abc`, `collections.abc`, `functools`, `operator`, `numbers` | Interface and operation demonstrations; supplied in the standard library. |
| `inspect`, `copy`, `pickle`, `json` | Lookup/introspection and copy/reconstruction demonstrations. Only self-generated trusted pickle data. |
| `weakref`, `gc`, `sys`, `tracemalloc`, `contextlib` | Object/storage diagnostics and deterministic resource scopes; standard library. |
| `io`, `tempfile`, `subprocess`, `platform`, `types`, `re`, `itertools`, `math`, `fractions`, `statistics` | Supporting standard-library utilities used in particular labs; follow the individual lesson imports and bounds. |
| mypy or Pyright | Separate development dependency, required for project static verification; select one reviewed compatible release using M08 workflow. Keep actual version and configuration. |
| pytest | Optional alternative for extra tests, not required. The project provides `unittest` commands and starter tests; do not weaken or omit them. |

The runtime examples and required project have no third-party runtime dependencies. No `attrs`, NumPy, model framework, API key or cloud environment is required here. Relevant features include dataclass `slots` (3.10+), `weakref_slot` (3.11+), and `copy.replace` (3.13+). Do not assume that CPython 3.13 memory or GC observations apply to later versions, other interpreters or free-threaded builds. Keep the specified baseline for comparable experiments.

### 5.1 Start in a new local workspace

From a terminal in an empty user-owned learning workspace, check the interpreter first and create the environment only after confirming the intended Python version. On systems where `python` selects another interpreter, use the appropriate installed Python 3.13 executable instead. Do not overwrite an existing environment or work in a system directory.

```bash
python --version
python -m venv .venv
```

For Linux/macOS in Bash or Zsh:

```bash
source .venv/bin/activate
```

For Windows PowerShell where activation is permitted:

```powershell
.\.venv\Scripts\Activate.ps1
```

If activation is unavailable, invoke `.venv/bin/python` or `.venv\Scripts\python.exe` directly instead of `python` in the remaining commands. Do not change machine security settings. Then verify the selected environment:

```bash
python --version
python -m pip --version
```

No package install is needed for the runtime lessons. Follow M08 for approved, pinned development dependencies. The project specification §9 defines the static-checker configuration and fixtures; do not assume installing a checker verifies a project. Record missing tooling as pending and continue local learning where safe.

### 5.2 Working with examples and tests

Save each standalone lesson demonstration separately; do not concatenate blocks that define alternative classes of the same name. Read its expected behavior and any intentionally invalid example label before executing. For a lesson with a guided unittest suite, follow the file's exact layout and commands. Use a fresh local process for memory and GC demonstrations and keep workloads within that lesson's stated bounds. For the project, create the workspace described in its specification; the commands below apply only after the learner has created the indicated files and is in its root.

```bash
python -m unittest discover -s tests -p 'test_contract.py' -v
python -m unittest discover -s tests -p 'test_*.py' -v
python demo.py
```

Inspect the actual number of discovered tests; zero tests or import errors are not behavioral acceptance. The guided project suite has 10 test methods; independent tests add more. Do not count sample output as measured evidence. For mypy, the project uses the following commands with its specified configuration (if using Pyright, follow the corresponding project instructions and document equivalent diagnostics):

```bash
python -m mypy --version
python -m mypy identifier_batch.py demo.py typing_checks/positive.py
python -m mypy identifier_batch.py typing_checks/negative.py
```

The positive command must succeed; the negative command must reject the intended misuse cases at their expected locations, not merely exit nonzero for an unrelated error. The negative fixture is checker-only. Runtime type annotations do not enforce ordinary input validation. Run independent runtime tests as well.

## 6. Learning and practical workflow

For every lesson, use the same progression. The detailed requirements, examples, limits and solutions belong to the individual lesson, not this index.

1. **Theory and prediction:** read the prerequisite section, draw the object graph or call sequence, predict behavior and exceptions. Read the technical explanation and distinguish a language rule from a CPython observation.
2. **Guided coding:** hand-write the small demonstration and run it; compare actual output with your prior prediction. If different, trace the program before requesting assistance.
3. **Change a constraint:** use fresh input, a different class hierarchy, unsupported operand, slice, or failure path. Write the expected outcome before changing the implementation.
4. **Independent implementation:** solve the independent exercises and mini-application without copying the worked example or requesting a finished solution. Start with a requirements note and a small public interface.
5. **Verify and debug:** test success, boundary and failure paths, object identity where meaningful, unchanged state after rejection and cleanup. Compare to a known built-in or independent expected value. Investigate a deliberate defect in a disposable copy, restore it and rerun the relevant suite.
6. **Explain and document:** record source path, commands, interpreter, expected and actual results, known limits and what assistance was used. Explain the mechanism and design choice without AI; remediate failed checks before proceeding.

### 6.1 Theory-to-practice checkpoints

| Checkpoint | Required practice before moving on |
|---|---|
| After SC01 | Create a small value model; demonstrate equal-hash implication, unrelated-type handling and meaningful order or a key function. Do not use the same implementation to generate its expected answers. |
| After SC02 | Test a minimal repeatable sequence, an operator example and a configurable callable; explain why ABC membership alone is insufficient. |
| After SC03/SC04 (study order above) | Trace ordinary lookup and a diamond, verify property/descriptor isolation, repair a mixin conflict. Explain why a simpler class or composition might suffice. |
| After SC05 | Draw a shared/cyclic graph, test copy policies, use only trusted local reconstruction, distinguish a retained reference from a leak and demonstrate cleanup after an exception. Record bounded measurement data. |
| Integration | Complete the collection project, solve fresh assessment problems and supply evidence against the module gate. |

## 7. Integrated practical project — Custom Collection and Equality Contract

Start at [Projects/README.md](Projects/README.md), then read the [project specification](Projects/01-custom-collection-and-equality-contract.md) in full. The project is not a completed code repository. You will implement `IdentifierBatch` independently as a validated, tuple-backed `Sequence[str]` value. The specification chooses a hashable frozen-dataclass design with immutable tuple storage. Use its exact interface, exception and validation rules; this orientation does not amend them.

```text
Synthetic identifier iterable
           ↓
Bounded validation and tuple snapshot
           ↓
IdentifierBatch — sequence + value contract
           ↓
Independent tests, typed consumer, design review and evidence
```

Key constraints: ordered IDs and duplicates preserved, 0–1,024 items, exact `str` values of 1–64 code points, no implicit normalization, slice returns a new collection, equality only for the same concrete type and ordered contents, stable in-process tuple hash, and no normal mutation or repeated initialization. The project includes negative indexing, bounded consumption, propagated source exceptions, copy behavior and representation safety. No global ordering, numeric operations, custom metaclass, persistence or unsafe pickle is required. Use the specification for exact error behavior and synthetic fixtures.

Work through its milestones 0–6 (specify, construct, sequence, value contract, copy/presentation, consumer, verify/refactor). Provide source, independent tests, positive/negative checker fixtures, workspace README, architecture decision record (ADR), review and evidence. The workspace is separate from the curriculum and the project guide describes its structure. Compare alternatives rather than adding abstractions just to reuse every lesson.

| Acceptance group | Source of required behavior |
|---|---|
| COL-01–09 | Original roadmap acceptance IDs: order/duplicates, index/slice, isolation, equality/hash, repeatability, valid state and key lookup. |
| COL-10–19 | Additional explicit project checks: inherited Sequence operations, input/overflow/iterator errors, representation, copy, integer-like indexing, state guards, unsupported ordering and generated independent oracles. |
| COL-20–22 | Typed consumers and checker verification, deliberate defect detection, reproducible evidence and independent defense. |

All 22 acceptance requirements are core under the proposed project specification; none can be compensated for by a higher score elsewhere. Its suggested project rubric is at least 80/100 **and** all COL-01–22 satisfied, with no critical safety/correctness failure and sufficient independent defense, subject to stricter approved stage rules. Optional slots/plain memory comparison is not a mandatory performance target. Reviewer feasibility tests are not evidence of your own implementation. Keep actual project acceptance pending until the required learner evidence is available.

## 8. Assessment, completion and evidence

Use the [practice questions](practice-questions.md) when available. First answer reasoning questions without executing code or AI. Then verify your predictions with minimal experiments. Complete independent implementation and debugging tasks before reading complete solutions. The project gate verifies a specific collection; the [module completion gate](completion-gate.md) will verify the wider competencies, including the mechanisms not required by that project.

The category roadmap's module exit condition is to pass container/equality tests, defend object-design choices, and distinguish implementation-specific observations from portable guarantees. At minimum, gather the following evidence for the applicable gate; this checklist is an orientation, not an alternative scoring policy.

| Evidence | What should be available for assessment |
|---|---|
| Theory and tracing | Own explanations of construction, equality/hash, dispatch, descriptor lookup, MRO, copying, lifetime and GC. |
| Practical work | Independent class/container implementations and counterexamples; tests with known expected behavior and correct failure paths. |
| Project | All acceptance IDs linked to observed results, code and checker diagnostics; complete deliverables and defense. |
| Review and remediation | One documented defect with unchanged tests, corrected implementation, full rerun and design reasoning. |
| Reproducibility and safety | Actual environment, inputs, commands, limitations, cleanup evidence and no sensitive data. |

Record each check as passed on evidence, failed, pending/unverified, or not applicable with justification. Missing critical evidence, unsafe input handling, unresolved contract failures or unavailable required checker results block acceptance; a numerical score or reading percentage cannot waive them. Revisit the smallest owning lesson, repair your implementation and rerun affected tests and the complete gate. Do not mark module completion until the official gate is available and satisfied under approved stage policy.

### 8.1 Shared templates — where to use them

The stage-level `00-Shared_Standards_and_Templates/` owns the following nine files. This mapping follows the category roadmap; it describes their intended use, not the recovered wording of an approved template. Locate the current approved versions before claiming compliance. If unavailable, save provisional evidence and record the dependency as unresolved.

| Shared file | Use in Module 13 |
|---|---|
| `README.md` | Check which approved templates and versions apply. |
| `architecture-decision-record-template.md` | Record value vs entity equality, hash policy, tuple vs list, ABC vs Protocol, composition vs inheritance, slots decision and consequences. |
| `code-review-checklist.md` | Inspect invariants, special methods, aliasing, descriptor recursion, cooperative forwarding, typing escapes and cleanup. |
| `coding-exercise-template.md` | Define exercise input/output, constraints, independent oracle and negative case before writing code. |
| `completion-evidence-template.md` | Record source revision, commands, actual outputs, environment, reviewer/learner, limitations and remediation. |
| `lesson-template.md` | Structure lesson study evidence around prerequisites, predictions, demonstrations and independent mastery. |
| `project-readme-template.md` | Prepare the workspace README with setup, run/test steps, synthetic fixtures, design and limitations. |
| `security-and-data-handling-checklist.md` | Review trusted data, bounded iteration, safe representation, dependencies and cleanup. |
| `test-plan-and-edge-case-template.md` | Map acceptance IDs to normal, boundary, invalid, state-preservation, resource and static-negative checks. |

The stage overview governs the core/specialist topic map, prerequisite sequence, progress tracker, learning plan, stage boundary map, AI-assisted coding verification rules, project acceptance/evidence standard, source/version register and stage completion gates. Consult the actual approved files in `00-Stage-1-Overview/` before claiming stage progress or acceptance. Do not invent their contents or create competing stage rules.

### 8.2 Evidence and independent engineering

Keep working files in your own workspace and follow the project evidence layout. A compact provisional record can use the columns `requirement ID | code/test path | expected | actual | command | environment/revision | outcome | remaining issue`. Record actual hours in the stage tracker if available. Retain failed and restored test evidence separately; do not edit logs to present an imagined pass.

AI may help explain a concept or critique code after your attempt. Do not use AI to supply the independent implementation or answer before attempting an assessment. Review every accepted change yourself, verify dependency names and commands, and rerun tests with independent expectations. Never accept a change that deletes a failing test, broadens a mock to mask the defect or suppresses a checker diagnostic without justification. Be able to explain the code, diagnose a new failure and implement a small change without AI. Record assistance and distinguish self-review from independent reviewer verification.

## 9. Safety, resources and technical boundaries

- Use synthetic identifiers, configurations and logs only. Avoid actual credentials, personal data, model secrets and proprietary source in examples, repr, diagnostic output or evidence.
- Run reviewed code in a disposable local workspace. Avoid executing generated shell commands, unsafe dynamic evaluation or untrusted packages. Do not use `eval` on object representations. Never load untrusted pickle; the local hook demonstrations reconstruct only self-generated trusted payloads. For external interchange use an explicitly validated format such as JSON, with size and schema constraints.
- Bound collection sizes, loops, recursion and memory experiments; respect the individual lesson's workload caps. Use finite fail-safe iterators when checking overflow. Do not run an unbounded stream to test a capacity limit. No paid infrastructure is required.
- Manage files, handles and resource-owning objects explicitly using context managers or deliberate close operations. `del`, finalizers, weak references and GC are not deterministic resource-release substitutes. Run GC diagnostics in separate disposable processes and restore any modified settings; do not enable process-wide diagnostic retention in an application as a routine fix.
- Slots and frozen dataclasses are not security boundaries. Hashes are not persistent identifiers; avoid using Python's `hash()` as a cross-process cache key. Do not treat interface membership or a successful static type check as proof of correctness.
- Record interpreter/build, equivalent inputs, sample sizes, repetitions and measurement method for memory experiments. Traced allocations are not whole-process RSS or native/GPU allocations. No universal memory-saving or latency claim follows from the local tests.
- Clean up only files and environments you own and can identify. Keep evidence and intended source; do not delete outside the workspace or change OS policy to run a lab.

## 10. Downstream applications and handoff

| Application | What transfers from M13 | What remains with later owners |
|---|---|---|
| `06-reusable-python-validation-library/` | Validated immutable values, reusable typed contracts and consistent errors. | Packaging, API compatibility, security and advanced test architecture. |
| `09-plugin-based-task-execution-engine/` | Callable/ABC selection, registry behavior, composition and stable object interfaces. | Plugin loading, isolation, architecture and production controls. |
| Data/ML evaluation and dataset processing | Predictable batches, independent traversal, local value keys, copy and ownership policies. | Storage formats, concurrency, actual inference and durable/distributed cache semantics. |
| DSA sequence, heap and tree interfaces | Correct container behavior, comparison rules and references between nodes. | Data-structure algorithms, complexity proofs and interview-specific constraints. |
| Runtime and performance engineering | Workload-specific storage/retention evidence and object-model reasoning. | Systematic profiling, allocator internals, native memory and free-threaded behavior. |

Prefer the simplest component that satisfies the caller's requirements. A well-defined ordinary tuple, function or composition of collaborators can be a better engineering choice than a custom hierarchy. Reuse only completed and verified artifacts in subsequent projects; each subsequent module or discipline has its own gate.

## 11. Current document status and where to begin

At this revision, the 14 theoretical lessons and two project documents have been generated as reviewed candidates. This is the 17th original Module 13 file (66th of 69 in C03). The module gate, practice-question file and module roadmap remain scheduled; formal freeze and learner mastery have not been established. No prior approval or completed learner activity is assumed. Continue to record actual completion separately from document-generation progress.

Begin with the admission checks in §3 and [13.01 — Object construction](SC01-Object-Construction-Representation-and-Comparison/01-init-new-and-object-construction.md), or return to the first unmet prerequisite. Follow §4 rather than numerical filename order. After all lessons, implement the project, complete independent assessments and satisfy the applicable gate when available. If a governance or evidence requirement is unresolved, keep that item pending; do not mark the module or category completed.
