# Module 10 — Completion Gate: Object-Oriented Programming and Data Modelling

> Completion means that you can independently design, implement, test, debug, explain and safely change a Python domain model. It does not mean that you have read every file or obtained a green test result from someone else's code.

| Curriculum identity | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C03-Object-Oriented and Advanced Python Programming/` |
| Module | `10-Object-Oriented-Programming-and-Data-Modelling/` |
| Directory | Module root |
| File | `completion-gate.md` |
| Scheduled file position | Category 16/69; module 16/18 |
| Reference baseline | Python 3.13; attrs 26.1.0 for the File 10 comparison |
| Initial learner outcome | Pending actual evidence |

## 1. Purpose, scope and exit outcomes

Use this document after studying the twelve numbered lessons, completing the [inventory domain model project](Projects/01-inventory-domain-model.md), and attempting the [module practice questions](practice-questions.md). Start with the [module README](README.md) and consult the [module roadmap](roadmap-Object-Oriented-Programming-and-Data-Modelling.md) for study planning. The practice questions and module roadmap are scheduled supporting files; if not yet available, record the outstanding dependency rather than treating a missing document as completed.

The module exit condition is to explain when a class is excessive, trace method binding, and pass independent state, mutation and transition tests. You must also justify your design, demonstrate an independently verified change and supply reproducible evidence. The gate integrates existing lesson and project requirements rather than replacing their individual assessments or redefining their business contracts.

After passing, you should be able to:

- Represent state and behavior with classes, functions and appropriate data structures; explain identity, references and ownership.
- Trace initialization, attribute lookup and instance/class/static method behavior in ordinary Python classes.
- Select composition, inheritance or a simple function using an observed requirement rather than a pattern count.
- Model values and mutable entities; validate inputs and maintain invariants across legal state transitions.
- Use dataclasses, compare them with attrs, and distinguish generated methods from runtime guarantees.
- Test independent object state, public behavioral contracts, illegal operations and preserved snapshots.
- Review a class, locate a design weakness, refactor without silently changing behavior, and explain the resulting diff.
- Work safely with synthetic data, bounded resources and reproducible environments; independently verify any AI-assisted changes.

This is a local, single-process domain-modelling assessment. It is not a production-readiness certification, a claim of general Python mastery, or a gate for distributed inventory, databases, web APIs, advanced static typing or interpreter engineering.

## 2. Assessment procedure and conditions

Use the following order. Reuse existing valid evidence rather than recreating identical work purely for this gate. Independently recheck the evidence against the current source revision and relevant contracts.

| Phase | Activity | Required outcome |
|---|---|---|
| A | Verify prerequisites and environment (§3) | Entry gaps remediated; actual environment recorded |
| B | Audit twelve lesson mastery records (§4) | Every applicable lesson gate supported by evidence |
| C | Assess actual inventory implementation (§5) | All original and additional project cases and project gates pass |
| D | Attempt practice questions and independent defense (§6) | Correct conceptual reasoning, trace and fresh problem-solving evidence |
| E | Independent verification and change (§7) | Meaningful tests, safe change, preserved contracts and restored defect checks |
| F | Review security, reproducibility and evidence (§§8–9) | Evidence complete, no unresolved blocking issue |
| G | Apply completion decision and remediation (§§10–12) | Record actual status and progression decision |

**Independent assessment conditions:** Attempt the prediction, design, expected results, diagnosis and implementation without AI, copied solutions or live help. Write your reasoning before running code. Then use the local interpreter, test runner, debugger, and official API documentation to check behavior; record consulted material. A reviewer may select a variation and ask questions, but must not supply the solution. If self-assessing, preserve dated first-attempt notes and a separate verification record; mark the review as self-assessed. An oral defense may be recorded as your own written explanation if no reviewer is available; label it accordingly. Accommodations such as an accessible editor, additional time, or an equivalent text-based explanation are allowed without weakening the technical requirement.

For learning and remediation outside the independent assessment, AI may explain a specific uncertainty or review your attempted work. If assistance reveals a solution to a challenge, that attempt is practice, not independent mastery; choose a fresh variation before reassessment. Do not share real credentials or business data. Suggested planning allocation for the final evidence audit, fresh trace and defense: 2–4 focused hours after the prior work is complete; this is not a deadline, and does not replace the roadmap's overall 24–38 hour estimate including the project.

## 3. Admission and environment evidence

Bring the five A01–A05 records from the module README and six PRE-01–PRE-06 project admission records. These are separate checkpoints, not extra project acceptance IDs. If a prerequisite was previously weak, include the corrected attempt and successful rerun.

| Entry check | Evidence to bring | Remediation owner |
|---|---|---|
| A01 function and collection reasoning | Count synthetic records, including empty input; match an independent oracle | C01 M04/M05 |
| A02 validation | Accept zero and reject negative, Boolean and string inputs under the stated policy | C01 M02, C02 M06 |
| A03 references | Diagram and verify alias mutation versus name rebinding | C01 M02/M04 |
| A04 environment | Isolated interpreter, version and executable path, successful local script | C04 M08, terminal fundamentals |
| A05 traceback and test | Explain exception; show a test fail for a defect and pass after correction | C02 M06, C05 M09 |
| PRE-01–PRE-06 | All six project admission diagnostics in project §2; reference the actual evidence and remediation | Lessons 01–12 as specified in the brief |

Use a supported Python 3.13 patch release in an isolated environment. Record actual version, implementation, OS, workspace path and dependency versions; the roadmap's reference execution environment (CPython 3.13.5) is not a recommendation to install that old patch. The project requires only the standard library. The attrs comparison in lesson 10 is required at its specified scope; pin the documented compatible version (26.1.0 in the lesson). If installation is unavailable or unauthorized, do the standard-library portion first and record the outstanding comparison as blocked. Do not mark the full module passed until required evidence is obtained. An alternative verified version requires documenting the differences and verifying the actual contracts, not silently changing the baseline.

From the actual implementation workspace with its environment selected, run:

```bash
python --version
python -c "import sys, platform; print(sys.executable); print(platform.python_implementation()); print(platform.system()); print(sys.flags.optimize)"
python -m unittest discover -s tests -v
python demo.py
```

The interpreter path should identify the intended environment, and optimization level should be zero. The test run must discover the intended nonzero set and complete successfully on the restored revision. `demo.py` must be the learner's actual script. These are commands to execute, not records of a successful learner run. If your command is `python3`, or your environment is not activated, use the actual interpreter path as explained in the module and project READMEs. For File 10 only, in the environment that contains attrs:

```bash
python -c "from importlib.metadata import version; print(version('attrs'))"
```

If using pytest as the documented equivalent, record its version, actual command, collected tests and outcome. Do not install an extra dependency just to satisfy a nonexistent test-runner requirement. No checker installation, network service, GPU or cloud expenditure is required by this gate.

## 4. Competency evidence matrix — twelve lessons

The following M10-C01–C12 labels index the **existing** lesson-level gates, not new business requirements. In each row, retain all required evidence from the linked lesson's own final mastery section (nine items per lesson), including its independent exercises, failure experiments and defense. This matrix summarizes what a reviewer should inspect and what a learner must be able to reproduce. Do not treat a single successful example as completing a whole row.

| Competency | Required theory and independent practical evidence | Observable pass condition |
|---|---|---|
| M10-C01 — [Classes and objects](SC01-Classes-Objects-Attributes-and-Methods/01-classes-and-objects-from-first-principles.md) | Explain class execution, instance creation, identity versus equality, data/state/behavior; compare dictionary/function and class designs; draw independent and aliased objects. | Reproduce a fresh two-object experiment; identify which name refers to which object; predict mutation/rebinding, pass independent exercises and explain when a class is excessive. |
| M10-C02 — [self, instance methods and init](SC01-Classes-Objects-Attributes-and-Methods/02-self-instance-methods-and-init-from-first-principles.md) | Trace implicit/explicit receiver, bound method, required/default initializer arguments, object creation vs initialization. | Write valid initialization and method calls; reproduce missing-self/missing-attribute errors, demonstrate separate state and reject invalid input without invalid changes. |
| M10-C03 — [Class and instance attributes](SC01-Classes-Objects-Attributes-and-Methods/03-class-and-instance-attributes.md) | Explain namespaces, fallback, shadowing, deletion, shared defaults, mutation versus rebinding and `ClassVar` awareness. | Predict and demonstrate ordinary lookup in two existing instances and a later instance; detect shared-list leakage and repair per-instance ownership. |
| M10-C04 — [Method types and alternative constructors](SC01-Classes-Objects-Attributes-and-Methods/04-classmethod-staticmethod-and-alternative-constructors.md) | Explain `self`, `cls`, no receiver, and module function alternatives; use receiver-aware factories. | Construct valid values through direct and alternative paths; preserve requested subclass and validate both paths; defend method selection and detect hard-coded base class defect. |
| M10-C05 — [Encapsulation, abstraction and composition](SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/05-encapsulation-abstraction-and-composition.md) | Define public/non-public interface, invariant, delegation and ownership; explain underscore conventions, mangling and read-only observations. | Implement a collaboration with controlled state transitions; demonstrate invalid update and reference leakage, repair it; prove state preservation in tests. |
| M10-C06 — [Inheritance and polymorphism](SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/06-inheritance-and-polymorphism.md) | Explain overriding, duck typing, substitutability, common behavioral contract, composition vs inheritance. | One unchanged caller works with compatible derived and unrelated implementations; show a contract violation and repair; justify a function alternative. |
| M10-C07 — [Inheritance and super chaining](SC02-Encapsulation-Composition-Inheritance-and-Polymorphism/07-inheritance-and-super-constructor-chaining.md) | Trace inherited/overridden initialization and forwarded arguments; explain simple MRO and the defining-class anchor of `super()`. | Construct a simple multi-level hierarchy, preserve base and derived invariants, debug missing/duplicate setup and explain that failed initialization need not roll back side effects. |
| M10-C08 — [Dataclasses and data models](SC03-Dataclasses-Enums-and-State-Modelling/08-dataclasses-and-data-models.md) | Compare ordinary and generated initialization, repr and equality; inspect fields, metadata, nested data and `asdict()`; distinguish annotation from validation. | Demonstrate generated behavior, independently implement explicit validation and bounded export; show that equal values need not be identical objects, explain hashability policy. |
| M10-C09 — [Factories, frozen models and boundaries](SC03-Dataclasses-Enums-and-State-Modelling/09-dataclass-default-factory-frozen-models-and-validation-boundaries.md) | Explain factory timing, caller-supplied aliases, shallow freeze, post-init, cross-field invariant and validated replacement. | Two independent defaults; safe nested ownership; rejected malformed input and replacement without original-state change; stable value-key reasoning. |
| M10-C10 — [Advanced dataclasses and attrs](SC03-Dataclasses-Enums-and-State-Modelling/10-advanced-dataclasses-and-attrs.md) | Explain field projections, metadata, keyword-only, InitVar/ClassVar, ordering/hash, inheritance and slots/weakref awareness; compare validators, converters, hooks and assignment checks. | Demonstrate required dataclass and pinned attrs activities, matching specified contracts with independent tests, version evidence and library-choice rationale; no automatic type enforcement claim. |
| M10-C11 — [Enums and state machines](SC03-Dataclasses-Enums-and-State-Modelling/11-enums-and-state-machines.md) | Explain named members, values, identity/aliasing, specialized enums, explicit transitions, guards, terminal states and transport boundary. | Implement and test a local transition model, reject forbidden edges, preserve snapshots, derive full matrix independently and explain why enum alone does not enforce history or concurrency safety. |
| M10-C12 — [Design review and refactoring](SC04-Class-Design-Review-and-Refactoring/12-class-design-review-and-refactoring-checklist.md) | Explain responsibilities, cohesion, coupling, invariants, class/function/dataclass choice, separation of side effects and contract-preserving changes. | Apply R01–R30, record concrete findings and ADR; establish baseline, make focused diff, rerun same tests, detect and restore deliberate defect; independently complete required challenge and defense. |

For each row keep the lesson filename, original local gate IDs, evidence path and result. Where repeated identifiers such as GATE-01 appear, qualify them by lesson number. Do not merge identically named gates from different lessons. A guided solution run is evidence of execution, not independent design. Earlier author review reports do not establish your own mastery.

### 4.1 Required scope versus deferred depth

All named lesson topics are in scope. Conditional depth means demonstrating the introductory treatment now, then revisiting the full advanced implementation in its designated module.

| Required in M10 | Not required as a new mastery gate here |
|---|---|
| Basic annotations, explicit runtime validation, clear callable behavioral contract | M11 generics, protocols, variance, checker-specific diagnostics or strict checker runs |
| Use existing safe file/resource habits, decorator syntax as used by dataclasses and method decorators | M12 custom iterator/generator/context-manager protocols and decorator implementation |
| Ordinary object creation/initialization, simple property, lookup, binding and single-inheritance `super()` | M13 custom allocation, rich descriptor precedence, C3/diamond/mixin design or custom numeric/container protocols |
| Foundational value equality, hashing and ordering; slots/weakref awareness | M13 comprehensive hash contracts, memory layout, copy/pickle hooks and GC internals |
| Simple class design, composition, focused refactor and documented decision | M16 full design patterns, M20 advanced testing, M23 comprehensive code-review methodology |
| Single-process stock model and bounded state | Persistence, asynchronous/concurrent updates, distributed consistency and deployment |

An optional extension may be useful for exploration, but cannot compensate for missing mandatory evidence. Do not add advanced architecture to satisfy a gate that deliberately excludes it.

## 5. Integrated project acceptance — Inventory Domain Model

The [project brief](Projects/01-inventory-domain-model.md) is the authoritative source of the detailed business requirements, public method signatures, validation precedence, fixture values and expected results. The [project README](Projects/README.md) is the entry point for setup and execution. This gate requires the actual learner implementation; do not substitute the earlier lesson's fixed-capacity, single-lot model or the author's prototype for it.

### 5.1 Architecture and invariant verification

Draw the following roles from your own code, including object-reference arrows and the exact location at which each mutation occurs. Do not simply copy the project diagram; map it to the actual implemented objects and method names.

| Component | What must be demonstrated |
|---|---|
| SKU | Stable immutable normalized identifier, distinct equal keys retrieve the same record |
| Product | Valid immutable product metadata |
| Stock | Owns physical quantity and reservation history; validates before expected domain-error mutations |
| Reservation and ReservationState | Valid frozen records and explicit lifecycle states |
| StockSnapshot | Immutable observation with stable historical values and no exposed live mutable map |
| InventoryRepository | Per-instance dictionary ownership; unique insertion, bounded capacity, intentional transfer of a fresh aggregate |
| InventoryService | Composition; normalizes external input, delegates to correct aggregate, returns snapshot |
| Validation and domain exceptions | Explicit input checks and specific error classes with prescribed precedence |

Use the project limits: on-hand 0–10,000, at most 100 distinct SKUs per repository and 100 reservation records per stock (including terminal history). Retain the exact SKU/name/reservation rules in the brief. Verify the difference between a trusted collaborator receiving a live reference and the external service caller receiving a snapshot. The repository is not a database or access-control boundary.

The project defines `T` as physical on-hand quantity, `R` as the sum of quantities for RESERVED records, and `A = T - R`. At every successful observation, verify `0 <= R <= T <= 10_000`, `A >= 0`, correct reservation record shapes and uniqueness. Derive arithmetic and history expectations independently from the requirements. The prior single-lot lesson used a different meaning of total; do not transfer its fixed-capacity equation into the project. Neither a valid individual record nor a valid snapshot proves that every prior transition occurred legally.

### 5.2 Mandatory original acceptance cases

Each row must map to actual test names and observed outcomes. Keep all parameterized subcases in the brief; the short labels below are an index, not a replacement for its fixtures or exception policy.

| ID | Evidence focus | Learner status / test reference |
|---|---|---|
| INV-01 | Add valid product with five units; verify canonical identity and full initial snapshot | Pending |
| INV-02 | Reserve three of five; verify record and quantity observations | Pending |
| INV-03 | Oversell after first reservation; expected error and unchanged snapshot | Pending |
| INV-04 | Reject negative, Boolean, non-integer and text quantities | Pending |
| INV-05 | Release existing reservation; restore availability, retain record | Pending |
| INV-06 | Independent SKUs and reservation IDs; B unaffected by A | Pending |
| INV-07 | Duplicate and unknown canonical SKU error policy; no overwrite | Pending |
| INV-08 | Repeated terminal events rejected; no mutation | Pending |

### 5.3 Mandatory additional acceptance cases

| ID | Evidence focus | Learner status / test reference |
|---|---|---|
| V01 | Canonical SKU normalization and equal-key lookup | Pending |
| V02 | Malformed raw and canonical SKU values | Pending |
| V03 | Raw and canonical SKU length boundaries | Pending |
| V04 | Product-name validation and valid maximum | Pending |
| V05 | Constructor types, record shapes and enumeration consistency | Pending |
| V06 | Initial stock quantity boundaries and invalid types | Pending |
| V07 | Receive capacity and invalid quantities | Pending |
| V08 | Reserve exactly available then reject excess | Pending |
| V09 | Duplicate reservation IDs including terminal states | Pending |
| V10 | Unknown reservation lookup and unchanged state | Pending |
| V11 | All twelve state/event pairs: four permitted, eight rejected | Pending |
| V12 | Entire multi-reservation trace from brief §9 | Pending |
| V13 | Frozen assignments and old snapshot preservation | Pending |
| V14 | Independent repositories and intentional shared collaborator | Pending |
| V15 | Repository count boundary and duplicate precedence | Pending |
| V16 | Reservation history count boundary and duplicate precedence | Pending |
| V17 | Multiple-invalid-input and lookup error precedence | Pending |
| V18 | Invalid collaborator, repository key/value and direct stock inputs | Pending |
| V19 | Full fulfillment/release history and stable old observations | Pending |
| V20 | Focused refactor, unchanged tests, two defects and restoration | Pending |

**Required: all 28 IDs, with all specified subcases.** A single test method may cover several IDs, and one ID may require multiple tests; the mapping must make each requirement inspectable. Count method executions and parameterized case executions separately. Do not infer coverage from counts alone.

### 5.4 State-machine and failure checklist

Use fresh fixtures built through legal public operations. Draw the full four-state, three-event matrix (`reserve`, `release`, `fulfill`) from the project's lifecycle rules before consulting the implementation's own table. Verify all twelve cells with otherwise-valid payloads and sufficient available stock for a permitted reserve. For each allowed edge check the exact new record, total, reserved and available. For each forbidden edge check the precise expected exception and full unchanged snapshot. Separately test `open_reservation` and `receive`, which are not the three matrix events. Test a multi-reservation history and old snapshots. The matrix does not replace other acceptance cases.

For malformed constructors, show rejection. For a rejected operation on existing state, retain the before observation, attempt the operation, assert the required exception class, then compare the after observation and all other affected aggregates as required. Never use the private mutable map as the sole oracle. Do not bypass invalid-input testing by catching every exception or permitting any exception class. Read the brief's validation precedence rather than assuming arbitrary error ordering.

### 5.5 Project mastery gate — retain all nine P10 requirements

| Existing gate | Evidence to inspect | Result |
|---|---|---|
| P10-01 | All admission records, environment, source revision | Pending |
| P10-02 | Class/ownership diagram; value identity, per-instance state, factory and freeze explanation | Pending |
| P10-03 | Service-to-Stock binding trace, composition rationale and unnecessary inheritance defense | Pending |
| P10-04 | Independently derived legal arithmetic and lifecycle matrix; correct distinction from File 11 | Pending |
| P10-05 | All INV and V cases on actual code and nonmutation evidence | Pending |
| P10-06 | Independently derived holdout oracle, two implementation-only defects detected, restored suite passes | Pending |
| P10-07 | R01–R30 review, focused behavior-preserving refactor and ADR | Pending |
| P10-08 | Independent new test for an untested combination and small safe readability change; explanation and full rerun | Pending |
| P10-09 | Complete runnable files, documentation, actual evidence and limitations, no hidden dependencies or secrets | Pending |

Do not mark project acceptance passed unless all nine and all required acceptance cases are supported. Review results from a previous version must be revalidated if the implementation changed. Use project §16 for deliverable details and §17 for the full original gate and ten defense prompts. The module gate does not waive those prompts. The optional attrs version of the inventory project is not mandatory; the separate File 10 learning comparison remains required.

## 6. Independent conceptual assessment and transfer challenge

First attempt the module practice question bank without consulting its review answers. Check answers afterward and correct any conceptual errors. If the bank is not yet available, the following defense can be attempted now, but completion remains pending until the scheduled assessment is available and attempted. There is no arbitrary percentage threshold: every unresolved gap affecting the required competencies must be remediated and rechecked.

### 6.1 Independent defense questions

Select evidence from your actual code. Give a reason, a minimal example or trace and one limitation for each of the following. The reviewer should vary an input or condition after the initial answer to check understanding rather than memorization.

| ID | Prompt | Required evidence (not a solution) |
|---|---|---|
| D01 | When is an ordinary function enough? When is a class justified? | Compare two actual designs and state ownership, not a slogan. |
| D02 | Trace a saved bound method after the original name is rebound. | Receiver diagram, prediction and observed values; explain explicit versus implicit call. |
| D03 | What differs between a class default, an instance override and mutation of a shared list? | Two existing objects, one new object, independent trace. |
| D04 | Which method should parse a representation into a subclass instance? When use static/module function? | Explain receiver and validation path; demonstrate preserved requested type. |
| D05 | Is `_quantity` private or a read-only property a security boundary? | Explain public contract and non-public conventions; demonstrate controlled update and explain limitations. |
| D06 | Can an unrelated object substitute for an inherited implementation? | Behavioral input/output/error contract; demonstrate valid substitution and a counterexample. |
| D07 | What if a subclass overrides its initializer and does not delegate? | Explain inherited state and simple MRO; diagnose missing setup and repair without assuming `super()` means a fixed parent. |
| D08 | Why can two dataclass values be equal without being identical, and why is an annotation not validation? | Value-key experiment, explicit validation and example of unsuitable use of hash. |
| D09 | Does a default factory guarantee ownership of explicitly supplied data? Does frozen imply deep immutability? | Independent alias experiment, repair and test stable snapshot. |
| D10 | Choose standard dataclasses or attrs for a local record. | Compare actual supported options, explicit validators/converters, assignment behavior, dependency and version trade-offs. |
| D11 | Why is a terminal enum value not evidence of a legal history? | Independently derive transitions and invalid edges; explain single-process assumption and non-idempotent rejection. |
| D12 | How do you know a refactor preserves behavior? | Baseline and final same contract tests, diff, counterexample and explanation of bounded verification. |

Every answer must be correct within the module scope and supported by an observable trace, test, diagram or design artifact where requested. If one answer is incorrect, revisit the indicated topic, then answer a variant without assistance. A perfect verbal explanation without implementation evidence does not pass the gate.

### 6.2 Fresh integrated problem (independent transfer)

Use one short local problem that you have not previously solved. The following is a proposed assessment scenario, not an additional inventory requirement. If a mentor supplies an equivalent problem, keep the same competence targets and document the substitution before coding. Do not request a complete solution until after your first independent attempt.

**Scenario: local evaluation batch budget.** A small AI evaluation runner manages batches of synthetic cases. Each batch has a nonempty normalized identifier, a positive exact-integer maximum of at most 100 cases (reject Boolean values) and a mutable list of accepted case IDs. IDs are nonempty strings; choose and document a simple normalization rule before implementation. A batch begins OPEN, may accept distinct valid case IDs up to its limit, and may be closed only after at least one case is accepted. A CLOSED batch rejects further additions and repeated close operations. Invalid inputs, duplicates, overflow and forbidden transitions must leave the prior observation unchanged. Keep observations immutable and distinct from mutable state. Different batches must not accidentally share state. Choose meaningful exception classes or documented ValueError policy, including precedence for one combined-invalid-input case. No files, network, model API or database is needed.

Deliver requirements, a small object diagram, class/function choices, your own implementation, test suite and an explicit input/result contract. Use an enum, an appropriate value record, and a class or justified alternative for the mutable workflow. Demonstrate composition or a clear reason why no collaborator is needed. Add a receiver-aware alternative constructor in a separate small variant if it fits; otherwise demonstrate that behavior in D04 instead of complicating the core batch. The assessment should remain small enough to explain every line independently.

Prepare tests before looking at any suggested implementation:

| Case | Required check |
|---|---|
| X01 | Valid empty OPEN batch; invalid identifier/limit, including Boolean limit, rejected |
| X02 | First addition, last permitted addition, exact limit, overflow rejected |
| X03 | Duplicate and malformed case IDs rejected with unchanged observation |
| X04 | Close empty rejected, close nonempty succeeds, repeated close rejected |
| X05 | Addition to CLOSED rejected; retained snapshot from before close unchanged |
| X06 | Two separate batches; mutation affects only the intended one |
| X07 | One combined-invalid-input case honors your documented error precedence |
| X08 | One fresh holdout sequence and one implementation-only defect caught by unchanged tests, then restored |

These checks are assessment-specific, not changes to the inventory project's 28 acceptance cases. Record the expected state and output yourself, including the input and full before/after observations. No complete solution or worked expected trace is provided. If the proposed scenario is already familiar, use a fresh equivalent workflow (e.g., bounded ingestion queue) with the same core targets. Do not claim the scenario validates concurrency or actual model inference.

## 7. Testing, debugging and design-review verification

### 7.1 Test effectiveness and reproducible run

Check the actual learner repository and current revision, not the curriculum folder containing teaching material. Run the documented full test suite and save output with a nonzero discovered count, exit status and any skipped/expected-failure cases. Skipped mandatory cases and expected failures do not establish correct behavior. Include the independently written holdout, and test actual domain and service code rather than using mocks to simulate successful operations. The small project does not require a mocking framework. If a test returns the implementation's own calculation as the expected value, replace the oracle with independent fixture values or a requirement-derived calculation.

Compare expected and observed values, types, error classes and full observations. Treat exact error messages as requirements only where the contract actually specifies them; the inventory project requires classes and state preservation, not exact prose. Do not rely on the `repr()` address, a numerical `id()` value across runs, hash values across processes, or interpreter-specific memory size as a stable business contract. For equality and hash checks, demonstrate matching hashes for equal hashable values, not that all distinct values must have different hashes.

### 7.2 Debugging and defect detection

For at least the required two project defects, retain baseline results, change only implementation on a disposable copy, run the unchanged tests, record which expected behavior failed, then restore and rerun the full suite. Also retain the independent transfer challenge's defect check. These activities test whether the tests can distinguish incorrect behavior; they are not a license to leave broken code in the submission. Good defect examples come from observed requirements: remove a guard, change a transition destination or accidentally share state. The learner chooses the exact edit and predicts which tests should fail. Never modify tests to force a red result or a green result. A syntax error/import failure alone is not meaningful detection of an incorrect domain behavior.

When a defect appears unexpectedly:

1. Preserve the smallest reproducible synthetic fixture and traceback.
2. Identify the first incorrect observation and the contract it violates.
3. Draw the involved references or execution path; check receiver, initializer, state owner and transition guard.
4. Derive a failing test from the specification, not from the incorrect output.
5. Fix the smallest cause; rerun the focused test and full relevant suite.
6. Record root cause, changed lines, expected/actual behavior and residual risk.

If a required defect is not caught, strengthen the test before restoring acceptance and rerun the unchanged strengthened suite against correct and faulty versions. Record both test revision and implementation revision honestly; do not describe a changed test as unchanged across the entire experiment.

### 7.3 Design review and independent change

Use the complete R01–R30 checklist from [File 12](SC04-Class-Design-Review-and-Refactoring/12-class-design-review-and-refactoring-checklist.md). Reuse the project's actual findings and ADR if they still apply. Inspect responsibilities, initialization, ownership, interfaces, invariants, exceptions, composition, inheritance, data models, dependency boundaries, testability and inappropriate abstraction. Each applicable checklist item needs a code/test reference and an observation. N/A requires a specific reason (e.g. no inheritance in the aggregate). No mandatory project invariant can be waived.

Choose a focused, justified refactor; record the public contract and baseline before editing. If a defect is discovered, isolate its correction and add a requirement-derived regression test before the behavior-preserving refactor. A bug fix and a refactor are distinct changes. Keep the original contract tests, compare results before and after and record the focused diff. If a behavior changes intentionally, document and assess it separately; do not silently redefine an acceptance requirement.

In the final defense, perform P10-08 independently on the current implementation. Explain the relevant caller and state owner, choose a fresh combination, derive expected observations, add a meaningful test, make one small safe readability change and rerun. A reviewer may choose a different combination to avoid memorized answers. If the evidence already includes a genuinely independent P10-08 attempt on the current revision, reuse it rather than adding artificial changes. No extra pattern, subclass or dependency is required just for this gate.

## 8. Security, resource and reproducibility checklist

| ID | Required evidence | Remediate if |
|---|---|---|
| S01 | Synthetic records only; no real personal records, credentials, API keys or secret values in code, logs or shared evidence | Sensitive or unauthorized inputs were used |
| S02 | All external input validated explicitly at boundaries; bool handled according to exact-int contract; assertions only for internal checks/tests | Invalid data enters a model, or validation disappears under optimized execution |
| S03 | Appropriate errors, no silent exception swallowing or leaking raw confidential payloads | Wrong error/unsafe recovery, hidden failure or excessive logging |
| S04 | Bounded fixture counts, string lengths and quantities per project; no unbounded histories/tests or external service calls | Resource limits ignored or unnecessary cloud/API dependencies introduced |
| S05 | Disposable local workspace, no destructive shell commands, no untrusted package or pickle execution, no unauthorized network access | Unsafe code, unverified dependency or resource ownership gap |
| S06 | Document local single-process assumptions; no false claims of deep immutability, transactionality, privacy enforcement or production security | Guarantees exceed the demonstrated design |
| S07 | Actual Python/OS/dependency version, reproducible commands, deterministic synthetic fixture, revision and output evidence | Environment unknown, missing files, invented output or non-reproducible test |
| S08 | Clear AI-use record and independent review; no weakened assertions, deleted tests, broad suppression or fabricated evidence | Cannot explain code or prove unchanged meaningful tests |

Use the approved shared [security and data handling checklist](../../00-Shared_Standards_and_Templates/security-and-data-handling-checklist.md), [test plan template](../../00-Shared_Standards_and_Templates/test-plan-and-edge-case-template.md), [code review checklist](../../00-Shared_Standards_and_Templates/code-review-checklist.md), [ADR template](../../00-Shared_Standards_and_Templates/architecture-decision-record-template.md) and [completion evidence template](../../00-Shared_Standards_and_Templates/completion-evidence-template.md) when accessible. Their contents and approvals are not implied by links. If a required approved template is unavailable, record that administrative dependency, use the actual evidence fields below provisionally, and obtain the required approval before claiming formal curriculum compliance. Do not fabricate an official shared policy.

Theoretical performance discussion: for the project, explain dependence on the number of SKUs, retained reservations and key length. For n retained reservation records (distinct from the reserved-unit quantity R), a snapshot has a tuple of n references; a scan for reserved quantity requires time proportional to n. Use the project brief's more precise operation assumptions. Record any optional measurement separately with environment, workload and limitations. Do not claim a latency SLA, exact object memory cost or interpreter-independent complexity guarantee from a tiny experiment. Cleanup is explicit for any optional local resources; garbage collection is not a deterministic cleanup contract. The core project does not require external resources.

## 9. Evidence pack and assessment record

Keep actual evidence in the learner implementation workspace, not as new required curriculum files. The project already specifies `completion-evidence.md`, `architecture-and-decisions.md`, `review-checklist.md`, implementation README, source and tests. Reference those rather than maintaining inconsistent duplicate logs. You can maintain a module-level evidence section in your local notes. The following fields are a fillable working format; no example result is a claimed achievement.

### 9.1 Evidence inventory

| Record | Required contents |
|---|---|
| Admission | A01–A05 and PRE-01–PRE-06, first attempt, remediation if needed, verified result |
| Lesson mastery | 12 lesson links and each original local gate ID, evidence path, independent exercises and defense |
| Actual inventory source | Current revision, workspace, documented dependencies, source, demo and tests |
| Acceptance map | INV-01–INV-08 and V01–V20, full subcases, test name, independent oracle, expected/observed outcome and status |
| Project mastery | P10-01–P10-09, artifacts and defense results |
| Test evidence | Actual commands, runner/version, method and case counts, stdout/stderr, exit status, skipped cases, failure and restored runs |
| Holdout/defects | Independent oracle, unchanged-test references, baseline/faulty/restored revisions and actual results |
| Review/ADR/refactor | R01–R30, findings/severity, evidence, focused diff and rationale, preserved vs changed behavior |
| Independent assessment | Practice-question attempt and remediation, D01–D12, transfer challenge X01–X08 or equivalent, independent modification |
| Safety/reproducibility | S01–S08, environment, versions, fixture sources, limitations, AI use, approval dependencies |
| Final decision | Each gate outcome, blocking gaps, reassessment and progression decision, review mode/date |

### 9.2 Individual evidence row (copy per check)

```text
Check ID (qualify local lesson IDs with lesson number):
Required behavior / source requirement:
Learner identifier (non-sensitive) / date / reviewer or self-assessment:
Current source revision and evidence path:
Independent prediction or requirement-derived oracle:
Synthetic input / setup / command actually executed:
Expected observation or error:
Observed result / test name / exit status:
State preservation or other contract evidence, where applicable:
AI or documentation assistance (none or exact scope):
Status: Pending / Pass / Fail / Blocked / Partial / N/A (reason required)
Gap, corrective action, retest and outcome:
Limitations (e.g. platform not tested):
```

### 9.3 Evidence integrity rules

An expected output is a plan; an observed output is a recorded execution result. A lesson's author review, synthetic author prototype, generated test snippet or a screenshot of green tests with no identifiable revision is not evidence of your competence. Record actual commands and results. Redact sensitive path segments when sharing records, retaining enough information to reproduce locally. Mark unexecuted results pending, dependencies blocked, incomplete evidence partial, and observed incorrect results fail. N/A is only for genuinely irrelevant criteria; do not use it for unavailable mandatory activities. Reuse real prior evidence only when the contract and revision match and you can reproduce/explain it. Do not turn documentation completion into a self-reported mastery percentage.

## 10. Final mandatory module gate and decision rules

The following twelve decision rows are a consolidation of the existing exit conditions and the assessment workflow. They are not twelve additional project business rules. Record the actual outcome for each, with links to evidence. The initial record is deliberately pending.

| Gate | Required pass condition | Evidence location / initial status |
|---|---|---|
| MG10-01 — Prerequisites | A01–A05 and PRE-01–PRE-06 complete or successfully remediated | Pending |
| MG10-02 — Lesson coverage | All twelve competency records and all applicable lesson-local gates verified | Pending |
| MG10-03 — Object mechanics | Independent identity/reference, lookup, binding, initialization and chaining evidence; D01–D04 and D07 correct | Pending |
| MG10-04 — Design judgment | Class vs function, encapsulation, composition vs inheritance, substitutability and actual rationale; D05–D06 correct | Pending |
| MG10-05 — Data models | Dataclass/factory/freeze/hash and attrs comparison verified, validation and ownership correct; D08–D10 correct | Pending |
| MG10-06 — State model | Independent state/mutation/transition tests, correct arithmetic and full lifecycle evidence; D11 correct | Pending |
| MG10-07 — Project acceptance | All 28 INV/V cases, all nine P10 gates and required artifacts satisfied on actual code | Pending |
| MG10-08 — Independent problem solving | Practice assessment attempted and remediated, D01–D12 correct, X01–X08 or equivalent fresh challenge passed | Pending |
| MG10-09 — Testing and debugging | Full meaningful passing suite, independent holdout, required fault detection and restoration, reproducible diagnosis | Pending |
| MG10-10 — Review and refactoring | Applicable R01–R30 complete, justified ADR, focused diff and unchanged behavioral tests; independent safe change and D12 correct | Pending |
| MG10-11 — Safety and reproducibility | S01–S08 evidence, no unresolved safety/contract/evidence issue; actual environment and limitations recorded | Pending |
| MG10-12 — Independent defense | All required lesson/project defenses and final explanation/change independently demonstrated and review mode recorded | Pending |

The same valid artifact can support several rows; do not create redundant tests merely to fill a row. All twelve rows are mandatory. A pass requires sufficient evidence for every applicable underlying requirement. No weighted score or averaging is used. Optional activities (advanced attrs project extension, static checker, additional performance measurements, later patterns) cannot offset failed mandatory work.

### Decision table

| Status | Meaning | Progression |
|---|---|---|
| Pass | All mandatory evidence present, required behaviors correct, independent defense demonstrated, no unresolved critical finding | Technical learner gate passed; record curriculum approval dependencies separately |
| Fail | A required behavior or independent assessment is incorrect | Stop and remediate |
| Partial | Some mandatory evidence exists but is incomplete | Not complete; obtain missing evidence and reassess |
| Blocked | A necessary tool, document, approved standard, safety condition or other prerequisite prevents verification | Record dependency and resolve before the affected completion claim |
| Pending | Not yet attempted or reviewed | No completion claim |
| N/A | Only an irrelevant subordinate check, with documented justification | Never use for a mandatory module gate row or mandatory project acceptance case |

When multiple issues coexist, list every issue. For the overall technical learner outcome, an unresolved observed failure takes precedence, then a blocked required technical check, then partial/pending evidence; only if every mandatory technical row passes may technical mastery be recorded. Formal curriculum approval also requires applicable governing standards and document approval; missing approved templates or unfrozen documents are separate administrative blockers. Do not claim authorized formal progression solely because technical competence was demonstrated. Likewise, a frozen curriculum file does not prove learner competence. Do not assign invented percentages, certify professional production readiness, or declare the module complete while a mandatory issue remains.

## 11. Learning-gap diagnosis and reassessment

Use the following triage map. A gap can have multiple causes; locate the smallest failed prerequisite before rebuilding the whole project.

| Symptom | Revision owner | Reassessment evidence |
|---|---|---|
| Cannot trace two names or distinguish identity and equality | 10.01, C01 M02/M04 | New reference diagram, prediction, observed identity/state results |
| Wrong receiver or uninitialized attribute | 10.02–04, 10.07 | Minimal call and initialization trace, corrected binding and tests |
| Class-list leakage or incorrect shared defaults | 10.03, 10.09 | Two independent objects plus new instance, caller alias test |
| Public method allows invalid state or exposes mutable internals | 10.05, 10.09 | Valid/invalid operation, stable snapshot, repaired ownership |
| Inheritance produces incompatible behavior or loses base state | 10.06–07 | Substitution contract, simple MRO trace, focused regression |
| Annotation treated as enforcement or value key inconsistent | 10.08–10 | Explicit runtime rejection, equality/hash test and version-aware record |
| Cannot explain attrs behavior or dependency unavailable | 10.10, C04 M08 | Pinned compatible environment, actual comparison tests; keep blocked until verified |
| Illegal transitions, stock conservation or terminal-state errors | 10.11, project M3–M4 | Independent matrix, exact snapshots and all relevant acceptance tests |
| Incorrect repository ownership, duplicate or lookup error | 10.05, 10.09, project M5 | Two-repository fixtures, error precedence, unchanged snapshots |
| Tests pass faulty implementation, expected values circular | 10.12, C05 M09, project M6–M7 | Independently calculated oracle, meaningful failing test and restored run |
| Refactor changes exception order or state update | 10.12, project M7 | Baseline vs focused diff, same behavior suite and corrected ADR |
| Cannot explain an AI-generated implementation | Owning lesson and independent exercise | New unaided implementation or variation, explanation and actual tests |
| Missing environment, evidence, approved standards or unsafe setup | §8–9, C04 M08, stage standards | Documented remediation and verified rerun/approval as applicable |

### Reassessment workflow

1. Record failed/blocked check ID and evidence, including observed failure rather than just a score.
2. Identify the owning lesson, prerequisite, project milestone or administrative dependency.
3. Revisit only the necessary content; reattempt the specific independent exercise before requesting help. If assistance is used, record it and choose a new variation afterward.
4. Fix the issue in a reviewable change, preserving unrelated contracts. For a known technical defect write a regression test with a requirement-derived expected result.
5. Rerun the focused checks, then the complete applicable suite on the restored/final revision. Reassess dependent gate rows affected by the change, not only the originally failing test.
6. Repeat the independent explanation or fresh task with a different input. Record actual outputs, revision and assessment mode.
7. Update the decision log; keep prior failed evidence as history. A remaining failure or missing mandatory evidence blocks completion. Repeat as necessary without weakening the criteria.

## 12. Final sign-off and handoff to Module 11

Fill only after the real assessment. Preserve the separation between authoring documents, learner implementation, technical mastery and formal curriculum approval.

```text
Module 10 learner completion record
Date / reviewer or self-assessment:
Learner identifier (non-sensitive):
Current code revision / evidence pack location:
A01–A05 and PRE-01–PRE-06 outcome:
Twelve lesson mastery outcomes / local gate records:
28 project acceptance IDs and nine P10 gate outcomes:
Practice bank, D01–D12, X01–X08 or equivalent outcomes:
Independent change / holdout / defect detection / restored suite:
R01–R30 and ADR / S01–S08 evidence:
MG10-01–MG10-12 outcomes:
Remaining technical gaps and remediation:
Technical learner decision: Pending / Partial / Fail / Blocked / Pass
Formal curriculum approval and document-freeze status (separate):
Progression decision: Not authorized / Pending approval / Ready under governing curriculum
Next action and retest evidence (if needed):
```

Proceed to [Module 11 — Python Typing and Interface Contracts](../11-Python-Typing-and-Interface-Contracts/README.md) only after required Module 10 evidence passes and any applicable curriculum progression requirements are satisfied. Bring your actual class and service interfaces as examples; M11 will develop type annotations, generic relationships, protocols, static checking and runtime-validation distinctions. It does not replace the invariants established here. Keep the inventory model as a foundation for the stage-level inventory-management project; persistence, CLI, transactions and deployment are added only in their owning curriculum activities.

Do not advance to the next module on the basis of generated files alone. The next action for a learner with a gap is targeted revision, not skipping the gate. For document generation, the next scheduled supporting file is `practice-questions.md`; that authoring sequence is distinct from the learner's study order.
