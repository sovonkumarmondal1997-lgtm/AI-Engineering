# Module 11 — Python Typing and Interface Contracts

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C03-Object-Oriented and Advanced Python Programming/`  
**Module:** `11-Python-Typing-and-Interface-Contracts/`  
**Document:** Module-level `README.md`  
**Baseline:** Python 3.13; standard library and one compatible static type checker  
**Scope:** 11 theory lessons, one integrated practical project, five supporting Markdown files (17 files in total).

## 1. Start here — purpose and expected skills

In a small Python program, you may know which values a function accepts because you wrote both the function and its caller. In a larger application, different engineers own different components; a data source can change, a model provider can return unexpected data, and a test double may behave differently from the actual adapter. A type contract helps people and tools understand how components can be combined. Runtime validation establishes whether actual input meets a domain's rules. Testing checks whether the implementation really behaves as specified.

Module 10 established object construction, state, composition and domain invariants. Module 11 adds precise input/output relationships and substitutable interfaces to that foundation. It is the bridge from ordinary Python classes and functions to maintainable typed components. The module does not require a web framework, a database or an external model API.

### 1.1 Learning objectives

After independent study, practice and verification, you should be able to:

1. Annotate functions, variables, attributes, nullable values and nested collections with precise, readable contracts.
2. Preserve type relationships using aliases, type variables, generic functions/classes and modern type-parameter syntax.
3. Model structured dictionary contracts, distinguish key presence from nullability, and choose appropriate domain representations.
4. Refine unions with control-flow checks, `Literal`, overloads and sound user-defined predicates; reason about variance and safe substitution.
5. Design narrow `Protocol` boundaries, inject compatible implementations and verify behavior using real adapters and test doubles.
6. Describe callable signatures and preserve parameter/return relationships with `ParamSpec` and `Concatenate`.
7. Interpret checker diagnostics, handle uncertain types without hiding errors, and use stubs appropriately.
8. Validate actual external input, maintain model invariants, and distinguish coercion from rejection.
9. Produce separate static and runtime evidence, detect defects using independent tests, and defend architecture and safety choices without relying on generated solutions.

### 1.2 Mental model

```text
STATIC ANALYSIS (before or independently of normal execution)
  annotated code + interfaces + stubs + checker configuration
                    |
                    v
          type compatibility diagnostics

RUNTIME (actual values and effects)
  raw object --> explicit parser --> validated value --> consumer
                       |                                  |
                       v                                  v
                  safe failure                   observable behavior

VERIFICATION
  positive and intended-negative checker fixtures + independent runtime tests
```

Python annotations do not generally reject incompatible arguments or convert values at runtime. A `TypedDict` describes dictionary shape statically; a `Protocol` describes a structural interface; neither proves domain validity. The project requires both gates, as well as behavior tests. A program can be accepted by a checker and still be wrong; a program can run successfully on one input and still violate a static contract.

### 1.3 How to use this document

This README is the module entry point and navigation guide. Start with admission checks in §2, follow the lesson index and recommended order in §§4–5, set up a local environment in §6, then use the project index in §8. The [module roadmap](roadmap-Python-Typing-and-Interface-Contracts.md) will consolidate the study plan. The [practice bank](practice-questions.md) and [completion gate](completion-gate.md) are separate assessment documents. If these three scheduled supporting files are not yet present in your copy, their links identify the original intended locations; do not fabricate their contents or mark the gate complete.

## 2. Admission and prerequisite knowledge

The prior Computer Fundamentals discipline supplies source/interpreter/process concepts and safe local execution. Within this stage, the following modules own the prerequisite skills; revisit their approved materials if an admission check fails. A later-numbered bridge can be learned just in time without changing the curriculum tree.

| Owner | Knowledge needed | Independent admission check |
|---|---|---|
| C01 M01 — Computational Thinking and Program Design | Inputs, outputs, decomposition, expected behavior | Write a small contract before code and specify an invalid case. |
| C01 M02 — Python Core Language and Data Types | Objects, names, containers, `None`, mutability, identity and equality | Explain the distinction between zero, absent value and empty string; trace two names for one list. |
| C01 M03 — Control Flow and Iteration | Conditions, loops and early exits | Trace both branches of a nullable lookup and predict its output. |
| C01 M04 — Functions, Scope and Functional Programming | Parameter kinds, defaults, return values, higher-order functions and closures | Hand-write a function accepting a callable; trace a captured binding. |
| C02 M06 — Exceptions, Validation and Resource Management | Explicit validation, exceptions and failure propagation | Reject invalid input without using `assert` as a validator. |
| C03 M10 — Object-Oriented Programming and Data Modelling | Classes, instance attributes, composition, frozen dataclasses and invariants | Construct independent objects and explain how to inject a collaborator. |
| C04 M08 — Modules, Packages, Dependencies and Code Quality | Local workspace, imports, virtual environment and dependency recording | Identify the interpreter, its pip and the actual import location of a local module. |
| C05 M09 — Testing and Systematic Debugging | Independent expected values, failure tests and traceback diagnosis | Write a test that fails when a specified exception is not raised. |
| M12 decorator preview (for M11.10 only) | A callable returning a callable; forwarding arguments; basic `wraps` awareness | Explain what runs when a wrapper is constructed versus called. Full decorator implementation is revisited after M12.05. |

Attempt these checks before relying on an answer from AI. Store your predictions, code, actual observations and repair notes. If the environment or a prerequisite is unavailable, record the limitation and revisit its owner. Passing these checks is evidence for admission, not completion of an entire upstream module. Do not silently waive upstream gates.

## 3. Original module tree

The following is the curriculum inventory, not an implementation repository. All 17 Markdown files retain their original names and directory locations. There are four theoretical subcategories, a two-file project directory and four module-root support files (including this README). A separate local workspace will hold implementation source, fixtures and evidence.

```text
11-Python-Typing-and-Interface-Contracts/
├── SC01-Type-Annotations-Aliases-and-Generics/
│   ├── 01-annotations-optional-union-and-collection-types.md
│   ├── 02-type-aliases-and-generics-with-typevar.md
│   ├── 04-advanced-typing-essentials.md
│   └── 05-modern-generics-typeddict-and-type-parameter-syntax.md
├── SC02-Type-Narrowing-Overloads-and-Advanced-Type-Semantics/
│   ├── 03-type-narrowing-overloads-and-literal-types.md
│   └── 11-type-variance-annotated-typeguard-and-typeis.md
├── SC03-Protocols-Interfaces-and-Callable-Contracts/
│   ├── 06-protocols-interfaces-and-dependency-inversion.md
│   ├── 07-structural-vs-nominal-typing-and-protocol-test-doubles.md
│   └── 10-param-spec-and-typing-callable-interfaces.md
├── SC04-Type-Checker-Diagnostics-and-Runtime-Validation/
│   ├── 08-type-checker-diagnostics-any-object-and-cast.md
│   └── 09-runtime-validation-vs-static-type-checking.md
├── Projects/
│   ├── 01-typed-validation-contracts.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Python-Typing-and-Interface-Contracts.md
```

## 4. File index and responsibilities

The lesson IDs are their original filename numbers. The authoring positions below follow the generation schedule, not necessarily the study order. Read the linked file for the detailed mechanism, examples, lab instructions, independent exercises and its own mastery checks; this index does not replace those materials.

### 4.1 SC01 — Type Annotations, Aliases and Generics

Establish reusable static descriptions of values and relationships. The modern syntax lesson depends on the legacy generic and advanced typing lessons.

| Lesson and scheduled category position | Main scope | Practical evidence target |
|---|---|---|
| [M11.01](SC01-Type-Annotations-Aliases-and-Generics/01-annotations-optional-union-and-collection-types.md) — 19/69 | Annotations, unions, Optional, collection types | Typed stock lookup: nullable result, explicit quantity validation and independent checker/runtime cases. |
| [M11.02](SC01-Type-Annotations-Aliases-and-Generics/02-type-aliases-and-generics-with-typevar.md) — 20/69 | Aliases, TypeVar, generic functions/classes, bounds and constraints | Typed selection and batching toolkit: preserve element/return relationships; test empty inputs and type constraints. |
| [M11.04](SC01-Type-Annotations-Aliases-and-Generics/04-advanced-typing-essentials.md) — 21/69 | Any/object awareness, NewType, Self, Final, ClassVar, Never, TypeAlias, forward references and annotation evaluation | Typed job-plan contracts: semantic IDs, fluent methods, exhaustive cases; TypeVarTuple awareness only. |
| [M11.05](SC01-Type-Annotations-Aliases-and-Generics/05-modern-generics-typeddict-and-type-parameter-syntax.md) — 22/69 | PEP 695 syntax, TypedDict, Required/NotRequired, totality and migration | Typed inventory ingestion: key presence versus null values, typed batches and runtime validation. |

### 4.2 SC02 — Type Narrowing, Overloads and Advanced Type Semantics

Use evidence from control flow and subtype relationships to make type contracts more precise without introducing unsound assumptions.

| Lesson and scheduled category position | Main scope | Practical evidence target |
|---|---|---|
| [M11.03](SC02-Type-Narrowing-Overloads-and-Advanced-Type-Semantics/03-type-narrowing-overloads-and-literal-types.md) — 23/69 | Union narrowing, Literal, overloads, tagged results | Quantity parser and mode-dependent formatter: checker-visible return relationship, invalid mode and boundary tests. |
| [M11.11](SC02-Type-Narrowing-Overloads-and-Advanced-Type-Semantics/11-type-variance-annotated-typeguard-and-typeis.md) — 24/69 | Variance, Annotated, TypeGuard, TypeIs and soundness | Safe text-batch ingestion: immutable snapshots, false predicate and alias-mutation counterexamples. |

### 4.3 SC03 — Protocols, Interfaces and Callable Contracts

Build small substitutable boundaries and preserve callable relationships. Separate signature compatibility from actual behavior.

| Lesson and scheduled category position | Main scope | Practical evidence target |
|---|---|---|
| [M11.06](SC03-Protocols-Interfaces-and-Callable-Contracts/06-protocols-interfaces-and-dependency-inversion.md) — 25/69 | Protocol, duck typing, structural conformance and dependency inversion | Inventory availability service: two stores, narrow interface and contract failure tests. |
| [M11.07](SC03-Protocols-Interfaces-and-Callable-Contracts/07-structural-vs-nominal-typing-and-protocol-test-doubles.md) — 26/69 | Nominal vs structural typing, ABC, runtime-checkable protocols, fakes/stubs/spies | Bounded document reading: shared contract tests for real local I/O and fake, error propagation and call counting. |
| [M11.10](SC03-Protocols-Interfaces-and-Callable-Contracts/10-param-spec-and-typing-callable-interfaces.md) — 27/69 | Callable, callback protocols, ParamSpec, Concatenate, forwarding and metadata | Typed call accounting and context binding: preserve arguments and exception behavior; revisit decorators in M12.05. |

### 4.4 SC04 — Type-Checker Diagnostics and Runtime Validation

Diagnose static incompatibilities and enforce domain constraints on actual data. Neither activity substitutes for the other.

| Lesson and scheduled category position | Main scope | Practical evidence target |
|---|---|---|
| [M11.08](SC04-Type-Checker-Diagnostics-and-Runtime-Validation/08-type-checker-diagnostics-any-object-and-cast.md) — 28/69 | Checker diagnostics, Any/object, narrowing, cast, configuration, stubs and suppressions | Quota-provider boundary: repair typing defects, use a local .pyi and isolate intended diagnostics. |
| [M11.09](SC04-Type-Checker-Diagnostics-and-Runtime-Validation/09-runtime-validation-vs-static-type-checking.md) — 29/69 | Explicit validation, domain invariants, JSON parsing and schema-tool awareness | Bounded evaluation-batch validation: reject malformed nested data before side effects; optional Pydantic comparison. |

### 4.5 Projects and module support

| File | Purpose |
|---|---|
| [Projects/01-typed-validation-contracts.md](Projects/01-typed-validation-contracts.md) | Governing project brief: exact input/output and error policies, architecture, scaffold, independent tasks, tests and acceptance IDs. |
| [Projects/README.md](Projects/README.md) | Practical entry point: workspace layout, prerequisites, commands, evidence and fresh-workspace handoff. |
| `README.md` (this file) | Module orientation, complete file index, study order, prerequisite map and verification workflow. |
| [completion-gate.md](completion-gate.md) | Scheduled module completion standard: evidence-based decisions, blocking failures, remediation and sign-off. |
| [practice-questions.md](practice-questions.md) | Scheduled independent question and coding bank; attempt before consulting explanations. |
| [roadmap-Python-Typing-and-Interface-Contracts.md](roadmap-Python-Typing-and-Interface-Contracts.md) | Scheduled module study plan and competency progression, subordinate to stage governance. |

## 5. Recommended study sequence and workload

Follow the prerequisite-aware order specified by the category roadmap:

```text
01 → 02 → 04 → 05 → 03 → 11 → 06 → 07 → 08 → 09 → 10
```

The authoring schedule is `01 → 02 → 04 → 05 → 03 → 11 → 06 → 07 → 10 → 08 → 09`, followed by the project and support files. It differs only in the placement of M11.10 relative to M11.08–09. Directory structure, lesson numbering and the recommended learner sequence remain unchanged. Study M11.10 after a closure and decorator preview; revisit it after M12.05. M11.10 is not merely optional reading, but the **project wrapper extension TYP-07** is deferred until that revisit.

| Phase | Study sequence | Progression check |
|---|---|---|
| A. Foundations | 01, 02, 04, 05 | Describe a typed boundary and preserve type relationships; write static and runtime counterexamples. |
| B. Refinement | 03, 11 | Narrow safely, explain mutable-container invariance, test both branches of a predicate. |
| C. Interface design | 06, 07 | Substitute two collaborators and prove behavior with shared tests. |
| D. Verification | 08, 09 | Diagnose actual typing errors, separate checker and domain errors, validate inputs before effects. |
| E. Callable integration | 10 | Preserve callable parameters and returns; distinguish static signature, introspection and execution. |
| F. Integration and assessment | project, practice bank, completion gate | Complete independent implementation, verify acceptance IDs, document evidence and defend decisions. |

The category roadmap proposes **24–38 hours for Module 11 including the project**, excluding bridge modules and remediation. The integrated brief estimates 6–9 hours within that plan; individual lessons include separate estimates for their expanded examples, labs and exercises, which may lead to a larger total. Do not interpret either estimate as a deadline or claim that all expanded activities fit into the original range. Record actual hours in the stage progress tracker; adjust study time based on failed admission checks, debugging and independent mastery, not a completion percentage.

## 6. Required tools, environment and compatibility

### 6.1 Environment

Use a supported patch release from the Python 3.13 series for these materials. A local editor, terminal, Python interpreter and sufficient permissions to create a disposable workspace are enough for core practice. Windows, macOS or Linux are suitable when the interpreter and selected checker support the environment. Use `unittest` for the core runtime suites and one static checker. The teaching pin inherited from the preceding lessons is `mypy==1.15.0`; an authorized compatible Pyright setup may be used instead if its actual version, target, configuration and diagnostic differences are recorded. No claim is made that this pin is the latest or preferred version for production systems.

| Dependency | Use and scope |
|---|---|
| `typing`, `collections.abc` | Contracts, collection interfaces and callables; included in Python. |
| `dataclasses`, `abc`, `functools`, `inspect` | Domain models, nominal interface comparison, wrapper metadata and introspection; standard library. |
| `json`, `pathlib`, `tempfile`, `unittest`, `venv` | Synthetic decoding, local I/O, cleanup, runtime tests and isolated dependency environment. |
| mypy or Pyright | Required for actual static evidence. Not built into Python. Use a pinned compatible version with explicit configuration. |
| `typing_extensions` | Optional backports for compatible older interpreters; select by feature and target version. Not needed for the core Python 3.13 project. |
| Pydantic | Optional comparison in M11.09, not a required runtime dependency of the core project. Verify installed API/version independently if attempting it. |
| pytest | Optional testing alternative only when deliberately selected; the supplied core project commands use `unittest`. |

### 6.2 Compatibility map

| Feature | Minimum standard-library version or syntax baseline |
|---|---|
| `dataclasses` | Python 3.7 |
| `Protocol`, `runtime_checkable`, `TypedDict`, `Final` | Python 3.8 |
| Built-in generic expressions such as `list[int]`, `Annotated` | Python 3.9 |
| Ordinary runtime union expressions, `ParamSpec`, `Concatenate`, `TypeGuard`, `TypeAlias` | Python 3.10 |
| `Self`, `Never`, `assert_never`, `assert_type`, `Required`, `NotRequired`, `TypeVarTuple` | Python 3.11 |
| `type Alias = ...`, `def f[T]`, `class Box[T]` | Python 3.12 parser syntax |
| `TypeIs` | Python 3.13 |

This table refers to normal availability of the listed standard-library features; compatibility of entire examples depends on all their constructs and imports. A future-annotations import or backport package cannot make an older interpreter parse new type-parameter grammar. Runtime-checkable protocol behavior changed in Python 3.12; inspect the appropriate version's docs if migrating. Annotation evaluation also changes in Python 3.14; M11.04 owns that discussion. Test the actual target interpreter and checker rather than inferring support from a version table.

### 6.3 Set up once for local practice

Create an empty writable directory outside the curriculum tree for your own code. Choose the interpreter command that really selects Python 3.13 on your system (it may be `python3` or `py -3.13` rather than `python`). Run these commands using that executable. Verify its version before continuing. Never overwrite an existing environment of unknown origin.

```bash
python --version
python -m venv .venv
```

Activate in a POSIX-compatible shell using `source .venv/bin/activate` or in PowerShell using `.\.venv\Scripts\Activate.ps1` if permitted. If activation is blocked, use `.venv/bin/python` (POSIX) or `.\.venv\Scripts\python.exe` (Windows) directly in place of `python`; do not weaken system security policy.

```bash
python -c "import sys; print(sys.executable); print(sys.version)"
python -m pip --version
python -m pip install "mypy==1.15.0"
python -m mypy --version
```

Install the checker only from an authorized package source or approved cache. If the download or command fails, record its actual error. Continue safe local runtime work if appropriate, but the static gate remains blocked. A virtual environment is a dependency-isolation tool, not a security sandbox. For Pyright, follow its official installation/configuration documentation and M11.08 instead of mixing installation commands or diagnostic results from two checkers.

## 7. Theory-to-practice workflow

For each lesson, follow the cycle below; the specific example code, lab files and tests are in the linked lesson rather than supplied here.

1. **Predict:** read the stated contract, write expected types, output, failure and ownership assumptions before executing code.
2. **Trace:** follow control flow, object references and callable parameters. Explain which rules are checked statically and which are examined at runtime.
3. **Implement:** hand-write the demonstration, then complete the guided lab in a fresh local workspace. Do not copy generated solutions into independent tasks.
4. **Verify:** run the passing checker fixture and the intentional negative fixtures separately; run the runtime suite with independent expected values. Compare actual with expected.
5. **Break and repair:** introduce one controlled defect in a disposable copy, observe the intended failing test, restore the implementation and rerun the baseline.
6. **Generalize and defend:** solve the independent exercise and an additional edge case without AI first; explain the mechanism, design alternative and limitations. Record evidence and remediate gaps.

A diagnostic may indicate a genuine code defect, an imprecise annotation, incompatible dependency metadata or a mismatched checker configuration. Read its source location and expected/actual types before fixing it. Do not substitute `Any`, an unjustified `cast` or a blanket ignore for a diagnosis. Use precise, justified suppressions only where the governing policy permits them; the project forbids bypassing required contracts. Preserve negative fixtures instead of changing them into passing code. Repair a separate copy to demonstrate the fix.

### 7.1 Separate three kinds of evidence

| Evidence type | What to observe | What does not count |
|---|---|---|
| Positive static | Intended implementation and fixtures pass the actual checker; expected inference relationships verified | Python executes the script, or checker is absent |
| Intentional static negative | Each specified error appears at its intended source location; corrected separate copy passes | Nonzero exit caused by missing imports, installation failure or syntax error |
| Runtime behavior | Independent tests pass for valid, boundary, malformed and failure paths; unsafe assumptions disproved | A successful type check, mere annotation, or absence of a crash on one input |

A deliberately false `TypeGuard` can be a *semantic-negative* runtime example even when its annotation is accepted by the checker. Keep that fixture isolated from ordinary production logic and distinguish it from an intended static error. A `TypeIs` predicate must respect its stronger compatibility and both-branch semantics. See M11.11 and M11.09 for detailed reasoning and counterexamples.

## 8. Integrated project — Typed Validation Contracts

Start at [Projects/README.md](Projects/README.md), then use [01-typed-validation-contracts.md](Projects/01-typed-validation-contracts.md) as the governing implementation specification. The two Markdown files do not constitute a finished software implementation. Create your own source and tests in a local `typed-validation-lab/` directory, separate from the curriculum.

The project accepts a raw object, checks that it is an exact dictionary containing exactly `sku` and `qty`, returns a fresh typed row and constructs a frozen `StockRecord` with validated scalar fields. The brief requires a nonempty exact string and an exact nonnegative integer (not a boolean, float, numeric string or subclass). Do not trim accepted nonempty strings, coerce inputs, add an unrequested quantity cap or change the specified error precedence. Use fixed error field/code vocabulary. The validator boundary and consumer must support independent local and fake implementations, with one call to the supplied collaborator.

The generic batch helper preserves result type relationships, accepts at most 100 items, rejects over-limit input before callback invocation and stops at the first failure. The first-match optional lookup returns the original matching record or `None`. No rollback of arbitrary callback effects is promised; use the brief's pure-callback contract. Detailed cases, signatures, scaffold and error policies remain in the project brief.

### 8.1 Integration checkpoints

| Checkpoint | Evidence to produce |
|---|---|
| Contract design | Written rules, ownership and failure policy before implementation |
| Boundary and model | Fresh row, nonmutation, direct model invariants, exact type and invalid shape tests |
| Interface composition | Local validator, scenario fake and shared consumer contract tests |
| Reusable relationships | Generic batch, optional lookup and positive inference evidence |
| Static verification | Positive fixture, N01–N08 intended error sites, separate false predicate and corrected negative copy |
| Behavioral verification | R01–R18 scenarios, normal and optimized tests, M01–M06 controlled defects and restored baseline |
| Handoff | Source, tests, configurations, actual logs, acceptance map and independent defense |

### 8.2 Execution entry points

After implementing the project files, run from its workspace root. These are intended learner commands, not reports of a completed implementation. Follow the exact passing target list, isolated negative commands and semantic-negative commands in the project README §8. Use the selected environment's interpreter.

```bash
python demo.py
python -m unittest discover -s tests -v
python -O -m unittest discover -s tests -v
```

The optimized run is required by EXT-03 to verify validation does not depend on removable assertions. Complete all runtime checks even when static tooling is temporarily unavailable. For static checking the project supplies `mypy.ini` requirements and explicit target lists; do not run a single wildcard command that merges passing source with intentional negative fixtures. Record actual exit status and output for each command. Missing files and `NotImplementedError` starter bodies are incomplete work, not passes.

### 8.3 Acceptance navigation

The original TYP IDs and the project's five extended IDs are listed here without changing their detailed mappings. The core gate requires the seven non-wrapper TYP IDs and five EXT IDs; the full original acceptance retains TYP-07 as a deferred obligation. See the brief §13 and project README §9 for the exact evidence mapping.

| ID | Verification objective |
|---|---|
| TYP-01 | Valid typed value, unchanged raw input and fresh row |
| TYP-02 | Reject missing, extra and unsupported shapes |
| TYP-03 | Reject bool, string and negative quantities without coercion |
| TYP-04 | Actual checker detects incompatible validator signatures |
| TYP-05 | Local and fake implementations pass shared consumer contract |
| TYP-06 | Demonstrate annotation limitations and actual rejection of invalid data |
| TYP-07 | Preserve typed wrapper calls and reject incompatible calls — **deferred until after M12.05** |
| TYP-08 | Known validation error propagated according to contract |
| EXT-01 | Generic callback relationship and batch behavior |
| EXT-02 | Optional lookup and narrowing |
| EXT-03 | Controlled defects detected, restored normal and optimized runs pass |
| EXT-04 | Actual checker evidence and meaningful repair without type escapes |
| EXT-05 | Architecture, constraints, evidence, review and independent defense |

## 9. Assessment and completion requirements

Read the [completion gate](completion-gate.md) when present; complete the [practice questions](practice-questions.md) independently. This README summarizes the category roadmap's exit condition, not a replacement gate or stage-wide policy. In particular, formal module acceptance cannot be inferred from reading all lessons, a number of authored files, a successful smoke run or a percentage score.

| Required dimension | Independent evidence |
|---|---|
| Understanding | Explain static vs runtime, Optional, variance, Protocol, callable signatures and sound narrowing; select appropriate abstraction. |
| Independent programming | Write and modify typed code without generated full answers; solve new cases and demonstrate meaningful tests. |
| Static correctness | Actual passing positive fixture and intended negative diagnostics; no blanket ignores or unjustified casts/Any. |
| Runtime correctness | Independently verified valid/invalid/boundary/failure tests; no unauthorized side effects, stable validated values and safe errors. |
| Engineering quality | Substitutable interface, real/fake contract, controlled defect detection, restored baseline, documented safety and ownership. |
| Evidence and defense | Reproducible commands, environment and actual results, clear remediation and limitations; explain decisions from memory. |

Critical failures include an incorrect or unsafe boundary, missing mandatory evidence, failed required tests, incorrect static contract and fabricated results. Do not average away any such failure. Repeat the smallest failed lesson, correct the implementation, verify the failed case, then rerun the complete applicable gate. Genuine non-applicability requires a reason and does not excuse mandatory checks. Record TYP-07 as deferred, not passed or waived. Core readiness can be documented separately; full original acceptance remains pending until the required wrapper evidence is supplied after M12.05. Follow approved stage and module governance for progression decisions rather than inventing a waiver. Learner competency and curriculum document finalization are separate decisions.

## 10. Evidence records and shared standards

Keep the stage progress tracker as the owner of study progress. In the project workspace retain `evidence/environment.txt`, `decisions.md`, `static-positive.txt`, `static-negative.txt`, `runtime-tests.txt`, `defect-checks.md` and `acceptance.md` as specified in the project README. Record your actual local paths, revision, interpreter and checker versions, exact invocation, expected result, observed result, exit status, evidence location, limitations and remediation. Sanitize copies that are shared. The author-side test results in any lesson review report are not your implementation evidence.

Use the stage-level `00-Shared_Standards_and_Templates/` folder (two directories above this module) and approved versions of all nine files below. The mappings are the category roadmap's recommended uses; consult the actual approved templates before using them for sign-off. This README does not define their exact contents or approve them.

| Shared file | Where it applies in Module 11 |
|---|---|
| `README.md` | Locate current shared standards, applicability and version before recording evidence. |
| `architecture-decision-record-template.md` | Protocol versus ABC, exact type versus coercion, typed dictionary versus model, ownership and callback choices. |
| `code-review-checklist.md` | Type escapes, invalid boundaries, exception contracts, substitutability and test quality. |
| `coding-exercise-template.md` | Guided and independent lessons: inputs, expected values, constraints, counterexamples and results. |
| `completion-evidence-template.md` | Lesson mastery, project acceptance and module gate: actual tool versions, commands, results, review and remediation. |
| `lesson-template.md` | Theory, worked traces, exercises and independent mastery evidence in the numbered lessons. |
| `project-readme-template.md` | Project orientation, setup, architecture, synthetic fixtures and fresh-workspace handoff. |
| `security-and-data-handling-checklist.md` | Local safe execution, input validation, no real data/secrets, safe logs and reviewed dependencies. |
| `test-plan-and-edge-case-template.md` | TYP/EXT acceptance to runtime, static-negative, boundary and failure cases with independent oracles. |

The stage overview in `C01-Programming and Computational Thinking Foundations/00-Stage-1-Overview/` owns planning, prerequisites, progress, AI-assisted coding verification, project evidence, source/version register and stage gates. Use those approved policies where available; local notes do not replace them. If a required policy, template or prerequisite is unavailable, record the blocker rather than assuming approval. No additional curriculum files are required by this README.

### 10.1 Evidence status vocabulary

Use **pending** for not attempted, **pass** for verified applicable evidence, **fail** for observed mismatch, **blocked** for missing prerequisites/tools or unavailable evidence, and **deferred** for the explicitly scheduled revisit. Record actual evidence for every status change. These suggested local labels support, but do not override, the approved completion template. For AI-assisted work, disclose what was generated, what you independently wrote, what you reviewed, tests you ran and how you verified failure and repair. Do not let AI remove tests, weaken a checker configuration or supply answers to an independent assessment before your attempt.

## 11. Safety, resource management and scope boundaries

Keep all activities local, bounded and synthetic. Use temporary files for I/O examples and the documented cleanup paths. Do not use real customer records, production inventory, model-provider credentials, personal identifiers or unrestricted tracebacks as training inputs or evidence. Keep input and error contracts precise, reject unexpected values before side effects, and avoid `eval`, unsafe deserialization and arbitrary untrusted code execution. Inspect annotation sources before evaluating annotations or introspecting untrusted objects. Static typing is not authentication, authorization, plugin isolation or protection against malicious code.

Use an ordinary user account, authorized dependency sources and a disposable virtual environment; never bypass execution or network restrictions. Keep generated code, `.venv`, caches and evidence separate from the original curriculum. Do not run external services, deploy infrastructure or buy compute for this module. If practicing M11.07's local file adapter or M11.09's bounded JSON parser, respect their own size, encoding and cleanup policies. The integrated project's 100-record bound is a count bound, not a total memory or CPU guarantee. Do not exhaust memory or run arbitrary callbacks to demonstrate a limit. Preserve the specific policies of each lesson and project rather than importing bounds from unrelated demonstrations.

A frozen dataclass restricts ordinary field assignment; it is not general deep immutability or a security mechanism. Runtime-checkable protocols are not full signature or behavioral checks. `Annotated` metadata needs a consumer to enforce it. These limitations should appear in design reviews, not be hidden by type annotations. Performance claims require measured workloads; no throughput, latency or production-readiness guarantee follows from this course.

## 12. Downstream dependencies and handoff

| Destination | Reuse and boundary |
|---|---|
| M12 — Iterators, Generators, Decorators and Context Managers | Type iteration and callable relationships; learn actual suspension, wrapper execution and deterministic resource scopes. Revisit `ParamSpec`/`wraps` after M12.05 and complete TYP-07. |
| M13 — Advanced Python Data Model and Object Design | Carry typed protocols and contract tests into custom container/callable/object behavior; do not equate typing Protocol with every runtime object protocol. |
| M16 — Software Design Principles, Patterns and Library API Design | Extend narrow interfaces and dependency inversion into larger API/architecture choices. Comprehensive DI architecture belongs there. |
| M09 / M17 — Testing and Systematic Debugging / Secure Python Coding | Strengthen testing and secure boundaries in their designated modules. M11 does not replace their gates. |
| Stage project `06-reusable-python-validation-library/` | Reuse contract, parser, error and test design from this project; re-evaluate domain-specific policies and stage risk review. |
| M22 — Packaging, Distribution and Publishing | Own packaging, distribution and publication; no publish requirement here. |
| Future data, ML and AI engineering | Apply typed ingestion, feature/provider interfaces, model configuration, structured output validation and testable components; production system design and monitoring belong to later disciplines. |

Before handing off, keep your independent implementation, tests, checker fixtures and evidence reproducible in a fresh workspace. Identify any unresolved gaps or deferred revisit explicitly. The [module completion gate](completion-gate.md) is the designated verification document. Do not claim full module completion or proceed contrary to an applicable approved gate merely because all files exist.
