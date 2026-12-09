# Module 04 — Functions, Scope and Functional Programming

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `04-Functions-Scope-and-Functional-Programming/`  
**Location:** `README.md` (module root, not `Projects/README.md`)  
**Design position:** 287/309 category; 20/26 module.

## 1. Start here — purpose and outcome

This module teaches you to turn small algorithms into reusable Python functions with explicit interfaces, predictable name binding and independently verifiable behavior. Earlier modules taught computation, Python values and control flow. Here you learn to package that behavior into components, pass behavior as data, manage state ownership, connect components and review changes without breaking their contracts.

**Intended exit outcome:** Write small functions with explicit interfaces, binding and independent tests. Build a pure rule library and defend one refactoring. You should be able to explain how a call runs, which object a name refers to, how data flows through a composition, and why a test result supports a requirement.

Use this document before studying, between subcategories, before starting the practical project and when preparing for the module exit assessment. It is a navigation and readiness guide, not a replacement for individual lessons or the formal module completion gate.

### Navigation at a glance

- [Learning sequence](#4-recommended-learning-sequence) — follow the original subcategory order.
- [Practical project](Projects/01-reusable-business-rule-function-library.md) and [project guide](Projects/README.md) — apply the full module after the lessons.
- [Module completion criteria](completion-gate.md) — planned formal exit gate; use when available and reviewed.
- [Module roadmap](roadmap-Functions-Scope-and-Functional-Programming.md) — planned detailed study and progression guide.

Links use the original curriculum-relative locations. A listed path does not mean the corresponding file is already installed or approved. If a required document is missing, retain its path, record the dependency and obtain the intended document rather than treating this summary as its replacement.

## 2. Prerequisites and environment

### 2.1 What to know before starting

| Upstream reference | Required preparation | Readiness evidence |
|---|---|---|
| [Module 01](../01-Computational-Thinking-and-Program-Design/README.md) | Decomposition, requirements, pseudocode, correctness and tracing | Write input/output contracts and trace a small algorithm. |
| [Module 02](../02-Python-Core-Language-and-Data-Types/README.md) | Interpreter, numbers, strings, collections, names, identity and mutability | Predict aliasing and distinguish value equality from identity. |
| [Module 03](../03-Control-Flow-and-Iteration/README.md) | Branches, Boolean expressions, iteration and loop correctness (direct prerequisite) | Trace a condition and a loop including zero/empty input and an edge value. |
| [Stage learning plan](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/learning-plan.md) | Earlier computer and terminal foundations; local execution | Navigate to a disposable directory, run a script and read its output and exit status. |

**Entry diagnostic (proposed self-check, without AI):** On paper, trace a loop that adds only positive integers from `[-2, 0, 4, 3]`. State the initial total, each update and final result. Predict the effect of `a = [1]; b = a; b.append(2)` on both names. Explain which input cases would make a simple positive-integer rule fail. Write and execute your own loop, comparing it to your prior prediction. If you cannot explain a mismatch, revisit the owning module. Do not require knowledge of closures or advanced function syntax before studying the lessons that teach them.

### 2.2 Tools and practical safety

| Tool | Role |
|---|---|
| CPython 3.12 | Example baseline used by the category roadmap; an approved compatible Python 3 version may be used with recorded evidence. |
| Local editor and terminal | Write and run small scripts and inspect errors. |
| Python standard library | Core functionality, `functools` where relevant, and `unittest` for required project verification. |
| Git or local source snapshots | Optional change history and regression comparison. |
| pytest | Optional parametrization exposure in Lesson 16 only; not a required project dependency. |

Use a fresh local workspace outside approved curriculum files. Record actual OS, interpreter version and command. No administrator privileges, cloud services, GPU, network calls, real financial/customer data, external callbacks or credentials are required for the core project. Keep inputs within the specified bounds and do not execute unreviewed commands or dynamically evaluate untrusted input. Read the [AI-assisted coding verification rules](../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md) and applicable [security checklist](../../00-Shared_Standards_and_Templates/security-and-data-handling-checklist.md) before practical work.

Check your interpreter with:

```text
python --version
```

Use `python3` or the Windows `py -3.12` launcher if appropriate and installed; use the same interpreter consistently. Do not infer version compatibility from a command alone. A missing optional dependency is not a reason to skip the standard-library exercises.

## 3. Complete original module project tree

The four subcategories contain 17 numbered lessons (5 + 4 + 3 + 5). The remaining nine files consist of two project documents and seven module-root documents, including this README. Preserve all names, non-consecutive numbering and directory placement.

```text
04-Functions-Scope-and-Functional-Programming/
├── SC01-Function-Definitions-Arguments-and-Call-Contracts/
│   ├── 01-functions-parameters-and-return-values.md
│   ├── 02-function-arguments-defaults-and-docstrings.md
│   ├── 03-argument-binding-object-sharing-and-mutable-defaults.md
│   ├── 04-args-kwargs-and-call-site-unpacking.md
│   └── 05-positional-only-keyword-only-and-star-argument-design.md
├── SC02-Scope-Namespaces-Closures-and-Binding/
│   ├── 06-scope-lifetime-and-global-state.md
│   ├── 07-legb-namespaces-and-name-resolution.md
│   ├── 11-closures-and-captured-variables.md
│   └── 12-nonlocal-and-late-binding-pitfalls.md
├── SC03-First-Class-Functions-and-Functional-Operations/
│   ├── 08-first-class-functions-and-callables.md
│   ├── 09-lambda-expressions-and-when-not-to-use-them.md
│   └── 10-map-filter-reduce-and-sorting-with-key-functions.md
├── SC04-Pure-Functions-Composition-and-Design-Verification/
│   ├── 13-pure-functions-and-side-effects.md
│   ├── 14-pure-functions-immutability-and-higher-order-functions.md
│   ├── 15-function-composition-and-small-testable-interfaces.md
│   ├── 16-assertions-table-driven-examples-and-edge-case-checks.md
│   └── 17-function-design-review-and-refactoring-checklist.md
├── Projects/
│   ├── 01-reusable-business-rule-function-library.md
│   └── README.md
├── README.md
├── completion-gate.md
├── functions-and-oop-gap-practice-review.md
├── functions-and-oop-gap-review.md
├── practice-questions.md
├── roadmap-Functions-Scope-and-Functional-Programming.md
└── roadmap-Functions-and-OOP-Gap-Lessons.md
```

The tree describes curriculum files, not a pre-existing executable repository. The learner-created project workspace is specified separately in Section 6.

## 4. Recommended learning sequence

Study in displayed subcategory order: **01–05 → 06, 07, 11, 12 → 08–10 → 13–17**. The numbers are original filenames, not an instruction to sort numerically. When a closure lesson mentions functions as values, use the minimal idea that a nested function can be returned; consolidate the general callable model in Lesson 08. Likewise, preview later concepts only as needed and revisit them in their owning lesson. Do not reorder or duplicate lessons.

### SC01 — Function Definitions, Arguments and Call Contracts

Define clear interfaces and understand how inputs bind to names.

| Study step / file | Purpose | Evidence to produce |
|---|---|---|
| 01. [01-functions-parameters-and-return-values](SC01-Function-Definitions-Arguments-and-Call-Contracts/01-functions-parameters-and-return-values.md) | Definitions, calls, parameters, return values and implicit `None`. | Trace two calls; distinguish a returned value from printed output. |
| 02. [02-function-arguments-defaults-and-docstrings](SC01-Function-Definitions-Arguments-and-Call-Contracts/02-function-arguments-defaults-and-docstrings.md) | Positional/keyword calls, defaults and docstrings. | Document units and errors; verify default and overridden arguments. |
| 03. [03-argument-binding-object-sharing-and-mutable-defaults](SC01-Function-Definitions-Arguments-and-Call-Contracts/03-argument-binding-object-sharing-and-mutable-defaults.md) | Object sharing, mutation, reassignment and definition-time defaults. | Predict repeated calls using a mutable default; repair with `None` and fresh allocation. |
| 04. [04-args-kwargs-and-call-site-unpacking](SC01-Function-Definitions-Arguments-and-Call-Contracts/04-args-kwargs-and-call-site-unpacking.md) | `*args`, `**kwargs`, call-site iterable/mapping unpacking and binding errors. | Unpack a list and dictionary; check duplicate argument rejection. |
| 05. [05-positional-only-keyword-only-and-star-argument-design](SC01-Function-Definitions-Arguments-and-Call-Contracts/05-positional-only-keyword-only-and-star-argument-design.md) | Positional-only `/`, keyword-only `*` and stable call contracts. | Design a signature; test valid calls and forbidden argument forms. |

### SC02 — Scope, Namespaces, Closures and Binding

Trace where names resolve and distinguish captured bindings from shared mutable state.

| Study step / file | Purpose | Evidence to produce |
|---|---|---|
| 06. [06-scope-lifetime-and-global-state](SC02-Scope-Namespaces-Closures-and-Binding/06-scope-lifetime-and-global-state.md) | Local/global scope, name versus object lifetime and shared-state risks. | Replace a hidden global accumulator with explicit inputs and results. |
| 07. [07-legb-namespaces-and-name-resolution](SC02-Scope-Namespaces-Closures-and-Binding/07-legb-namespaces-and-name-resolution.md) | Namespaces, ordinary LEGB lookup, shadowing and binding errors. | Predict a shadowed name and an `UnboundLocalError`; explain the selected binding. |
| 08. [11-closures-and-captured-variables](SC02-Scope-Namespaces-Closures-and-Binding/11-closures-and-captured-variables.md) | Nested functions, free variables, captured bindings and factories. | Create two independent multiplier functions; trace their captured factors. |
| 09. [12-nonlocal-and-late-binding-pitfalls](SC02-Scope-Namespaces-Closures-and-Binding/12-nonlocal-and-late-binding-pitfalls.md) | `nonlocal`, enclosing rebinding and late-binding pitfalls. | Predict loop-created callbacks; fix capture and demonstrate independent behavior. |

### SC03 — First-Class Functions and Functional Operations

Treat functions as values and choose readable transformation techniques.

| Study step / file | Purpose | Evidence to produce |
|---|---|---|
| 10. [08-first-class-functions-and-callables](SC03-First-Class-Functions-and-Functional-Operations/08-first-class-functions-and-callables.md) | Functions as objects, callable values, accepting and returning functions. | Pass a named function as an argument; distinguish `f` from `f()`. |
| 11. [09-lambda-expressions-and-when-not-to-use-them](SC03-First-Class-Functions-and-Functional-Operations/09-lambda-expressions-and-when-not-to-use-them.md) | Lambda expressions, expression restriction and readability. | Compare a small lambda with a named function; justify the clearer choice. |
| 12. [10-map-filter-reduce-and-sorting-with-key-functions](SC03-First-Class-Functions-and-Functional-Operations/10-map-filter-reduce-and-sorting-with-key-functions.md) | `map`, `filter`, `functools.reduce`, sorting keys and iteration. | Compare loop and functional variants; trace lazy iterators and sort keys. |

### SC04 — Pure Functions, Composition and Design Verification

Separate computation from effects, compose functions and verify behavior independently.

| Study step / file | Purpose | Evidence to produce |
|---|---|---|
| 13. [13-pure-functions-and-side-effects](SC04-Pure-Functions-Composition-and-Design-Verification/13-pure-functions-and-side-effects.md) | Purity, deterministic behavior, hidden inputs and effect boundaries. | Refactor the guided tax calculator; verify repeatability and no input mutation. |
| 14. [14-pure-functions-immutability-and-higher-order-functions](SC04-Pure-Functions-Composition-and-Design-Verification/14-pure-functions-immutability-and-higher-order-functions.md) | Immutability, aliasing, copying costs, callbacks and higher-order functions. | Transform labels without mutation; reason about shallow copies and callback effects. |
| 15. [15-function-composition-and-small-testable-interfaces](SC04-Pure-Functions-Composition-and-Design-Verification/15-function-composition-and-small-testable-interfaces.md) | Composition, explicit interfaces and small cohesive functions. | Trace normalize → validate → calculate in the compute quotation lab; test each layer. |
| 16. [16-assertions-table-driven-examples-and-edge-case-checks](SC04-Pure-Functions-Composition-and-Design-Verification/16-assertions-table-driven-examples-and-edge-case-checks.md) | Assertions, independent oracles, table-driven checks and boundaries. | Test zero and threshold neighbors; verify explicit guards under `-O`. |
| 17. [17-function-design-review-and-refactoring-checklist](SC04-Pure-Functions-Composition-and-Design-Verification/17-function-design-review-and-refactoring-checklist.md) | Function review, behavior preservation, regression tests and minimal refactoring. | Compare baseline/refactor under unchanged tests; inject and detect a defect. |

### 4.1 Progression checkpoints (formative, not formal gates)

| After | Demonstrate without copying |
|---|---|
| SC01 | Write a documented calculation function with an immutable default; predict binding errors and caller-visible effects. |
| SC02 | Draw name/object relationships; explain why two configured closures can behave independently; repair a late-binding bug. |
| SC03 | Pass a callback into a small transformation; compare a loop, key function and named function for readability. |
| SC04 | Compose a pure calculation, keep I/O at the boundary, derive edge tests independently and refactor while retaining behavior. |

All checkpoints are proposed study aids. A failed checkpoint means revisit the responsible lesson, predict a fresh variation, implement it independently and repeat the test; it does not justify editing the original curriculum.

## 5. Study method and engineering practice

For each lesson, follow this cycle:

```text
Read concept and contract -> predict behavior on paper
    -> type and run the guided example -> compare actual with expected
    -> investigate mismatches -> implement a fresh variation independently
    -> test normal, boundary and negative cases where relevant
    -> explain and review -> record evidence -> advance or remediate
```

Use the [lesson template](../../00-Shared_Standards_and_Templates/lesson-template.md), [coding exercise template](../../00-Shared_Standards_and_Templates/coding-exercise-template.md), [test plan](../../00-Shared_Standards_and_Templates/test-plan-and-edge-case-template.md), [code-review checklist](../../00-Shared_Standards_and_Templates/code-review-checklist.md) and [completion evidence template](../../00-Shared_Standards_and_Templates/completion-evidence-template.md) when available. Exact approved template content is not reproduced here. If unavailable, record the limitation and use the local evidence guidance in the project brief without asserting template compliance.

### Theoretical understanding to demonstrate

| Concept | What you should be able to explain |
|---|---|
| Call semantics | Parameter vs argument; return vs print; binding kinds; definition-time evaluation of defaults. |
| Object and scope semantics | Python names bind to objects; mutation differs from rebinding; ordinary LEGB is a simplified lookup model, not a complete account of class and annotation scopes. |
| Callable behavior | Function values can be passed or returned; closures retain enclosing bindings; higher-order does not imply pure. |
| Pure computation | Equal admitted inputs produce equal results under the defined contract, without observable external effects. Immutable containers do not necessarily contain only immutable objects. |
| Composition | Intermediate values must satisfy the next function's input contract; validation and errors must have explicit boundaries. |
| Verification and review | Tests need independently derived expected results; `assert` can be removed in optimized execution; a successful suite is evidence for tested behavior, not proof of every property. |

### Practical coding and review habits

- Prefer explicit arguments and return values to hidden mutable globals; document accepted inputs, outputs, units, ownership and failure behavior.
- Use named functions when a lambda obscures intent. Prefer clear loops over forced functional style. Avoid speculative abstractions and copying without a reason.
- Predict before execution. Write expected outputs before implementation, and retain cases for edge conditions, malformed inputs and repeated calls.
- Validate caller input with explicit guards, not removable assertions. Keep normal and optimized test results separate. Handle exceptions only as needed for the current contract; full exception taxonomy belongs to Module 06.
- Separate calculation from console I/O. Check input preservation and effect boundaries. Do not assume arbitrary callbacks are pure or resource-bounded.
- Capture the baseline and test identity, review the implementation diff, and rerun unchanged regression tests. Distinguish an intentional contract change from refactoring.
- AI may support learning outside independent attempts after manual reasoning and careful review. During independent assessment, disable AI generation, autocomplete and AI debugging. Do not accept altered expected results, deleted tests or fabricated logs to make a check pass.

## 6. Module-level practical project

**Required project:** [01 — Reusable Business Rule Function Library](Projects/01-reusable-business-rule-function-library.md). Use [Projects/README.md](Projects/README.md) for setup, detailed navigation, run instructions and acceptance evidence. Read the brief for orientation early, but independently implement it only after completing all 17 lessons and the project readiness diagnostic.

The imaginary online supplier needs consistent quotations for synthetic orders. You will implement deterministic calculations, a configured discount closure, a higher-order batch processor and a separate presentation adapter. All monetary values use fictional integer minor units and rates use basis points. Follow the brief's exact BR01–BR07 policies, signatures, bounds, validation order and result types; this overview introduces no alternative policy.

```text
Order arguments -> quote_order -> normalization / subtotal / discount / shipping
                             -> (subtotal, discount, shipping, total)
                             -> show_quote -> console output

Policy parameters -> make_discount_rule -> configured callable
Amounts + trusted callable -> apply_discount_rule -> tuple of discounts
```

Create the following workspace independently, outside the curriculum tree:

```text
business-rule-lab/
├── order_rules.py
├── quote_demo.py
├── test_order_rules.py
└── evidence.md
```

| File | Responsibility |
|---|---|
| `order_rules.py` | Reusable pure functions, explicit validation, policy factory, composition and batch processing. |
| `quote_demo.py` | Presentation adapter and fixed guarded demonstration. |
| `test_order_rules.py` | Learner-owned normal, boundary, negative, effect and regression tests. |
| `evidence.md` | Design decisions, requirements traceability, environment, actual results, diff and independent defense. |

Follow milestones A–E in the brief: design → independent oracle and tests → implementation → verification and refactoring → failure drill. Use all 44 specified acceptance-case groups (Q01–Q14, P01–P10, N01–N20) and applicable additional checks. The brief requires at least four deliberate defects, including premature callback execution and assertion-based validation. Restore after each defect and rerun. Preserve independent test results and the baseline/refactored versions.

After creating your own files, run these commands **from the learner workspace**, using the previously checked interpreter:

```text
python -m unittest -v
python -O -m unittest -v
python quote_demo.py
python -c "import order_rules; import quote_demo"
```

Confirm that the intended test methods actually run, no mandatory cases are skipped and the process exit statuses are recorded. The fixed demo's specified expected output is `subtotal=5000 discount=250 shipping=0 total=4750` followed by a newline; importing both modules should produce no output. These are expected results from the brief and project README, not observed learner results. Do not execute commands before creating the files. Use `unittest` assertion methods for mandatory tests so that optimized execution still verifies outcomes.

### 6.1 Project acceptance index

All nine project-local acceptance gates from the brief must be satisfied. This table is an index only, not a new scoring system or a substitute for the precise evidence requirements.

| Gate | Evidence summary |
|---|---|
| AC01 | Requirements/design, contracts and traceability. |
| AC02 | Exact quote values, types and argument binding. |
| AC03 | Reusable policy and independent closure/default behavior. |
| AC04 | Batch input preservation, full prevalidation, callback order and stopping on failure. |
| AC05 | Negative and boundary tests in normal and optimized modes, explicit validation. |
| AC06 | Silent imports and pure calls, correct adapter output/status. |
| AC07 | Unchanged baseline tests, reviewed refactor diff, required defect detection and restoration. |
| AC08 | Reproducibility, safe synthetic data and truthful evidence. |
| AC09 | Unaided unseen-rule implementation, reviewer checks and technical defense. |

For AC09 obtain an unseen bounded rule, reviewer-defined requirements and at least one withheld test. Do not use AI or copied solutions during the assessed attempt. If studying independently with no reviewer, complete self-practice and leave external mastery verification pending. No project pass can be inferred from completion of a guided example or a reference implementation.

## 7. Supporting documents, assessment and module exit

| File | Purpose and when to use |
|---|---|
| [Project brief](Projects/01-reusable-business-rule-function-library.md) | Authoritative project-local requirements and assessment instructions; read before design. |
| [Project README](Projects/README.md) | Execution/evidence navigation; use during implementation and review. |
| `README.md` | This module-root overview; use at entry, checkpoints and exit. |
| [completion-gate.md](completion-gate.md) | Planned competency-based formal module exit; use after study/project/practice and before advancing. |
| [functions-and-oop-gap-practice-review.md](functions-and-oop-gap-practice-review.md) | Practice explicit interfaces, callback passing and replacing hidden state; compare with class-based design only after the later OOP module. |
| [functions-and-oop-gap-review.md](functions-and-oop-gap-review.md) | Diagnose unresolved binding, mutation, closure and composition gaps; distinguish current from deferred OOP requirements. |
| [practice-questions.md](practice-questions.md) | Explain mechanisms, predict traces and independently implement/fix new variations; use during review and remediation. |
| [roadmap-Functions-Scope-and-Functional-Programming.md](roadmap-Functions-Scope-and-Functional-Programming.md) | Detailed dependency and study route; use before learning and after remediation. |
| [roadmap-Functions-and-OOP-Gap-Lessons.md](roadmap-Functions-and-OOP-Gap-Lessons.md) | Bridge from function mastery to later OOP; use for diagnosis now and revisit after Module 10. |

These six remaining module-root documents are planned after this README in the file-design sequence; their intended purposes come from the roadmap. Their actual contents and approval status must be checked once available. The module exit criteria in the roadmap require the project, independent exercise, explanation and evidence. Repeated deterministic calls must agree, caller input must remain unchanged, boundary tables must pass, and the learner must implement an unseen rule independently. An incorrect contract, missing critical case or inability to explain behavior requires remediation. The actual `completion-gate.md` governs final assessment once reviewed; this overview cannot authorize advancement on its own.

### 7.1 Evidence and progress record

For each lesson record its exact path, date, prerequisite check, independent prediction, implementation or trace, expected and actual outcomes, test command and exit status (where applicable), mismatch explanation and remediation. For the project use its full Section 10 evidence contract. Track progress in the [stage progress tracker](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md) and use the [stage evidence standard](../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md). The following local tracker is a proposed quick view, not an assessment rubric:

| Area | Required scope | Learner state (initial) |
|---|---|---|
| SC01 | 5 lessons + independent checks | Not assessed |
| SC02 | 4 lessons + independent checks | Not assessed |
| SC03 | 3 lessons + independent checks | Not assessed |
| SC04 | 5 lessons + independent checks | Not assessed |
| Project | AC01–AC09 and evidence | Not assessed |
| Review and gap assessment | Practice, independent exercise, explanation | Not assessed |
| Module exit | Reviewed completion gate and all applicable evidence | Pending |

Use separate statuses for material design, technical review, formal freeze, learner practice and verified mastery. A file being present or a percentage of the schedule reached does not establish a learner's proficiency. Do not record a pass without evidence or invent reviewer approval.

## 8. Handoff to later curriculum

| Destination | What transfers | What remains outside Module 04 |
|---|---|---|
| [Module 05 — Problem-Solving-Collections-and-Algorithmic-Habits](../05-Problem-Solving-Collections-and-Algorithmic-Habits/README.md) | Callable transformations, keys, explicit contracts and independent tests. | Deeper collection processing, selection of data structures, complexity and recursion. |
| [Module 06 — Exceptions-Validation-and-Resource-Management](../../C02-Practical%20Python%20and%20Data%20Processing/06-Exceptions-Validation-and-Resource-Management/README.md) | Explicit failure contracts and basic validation. | Full exception taxonomy, handling and resource lifecycles. |
| [Module 10 — Object-Oriented-Programming-and-Data-Modelling](../../C03-Object-Oriented%20and%20Advanced%20Python%20Programming/10-Object-Oriented-Programming-and-Data-Modelling/README.md) | Cohesion, scope, ownership and testable function interfaces. | Classes, inheritance, object protocols and domain modelling. Revisit the gap bridge then. |
| Later stage projects | Pure business rules, reusable validation, test design and regression review. | Integrated repositories, persistence, configuration, packaging and operational engineering. |

These habits also support later data transformations, ML feature preparation, model-routing policies and AI application logic. They do not establish expertise in those systems. Do not introduce advanced package architecture, OOP frameworks, networking, ML models, deployment or infrastructure into this module. Standard-library test class usage is permitted as a framework pattern, not as an OOP design requirement.

Before leaving Module 04, complete all applicable learning and project activities, consult the actual module gate, remediate outstanding deficiencies and retain verifiable evidence. If the gate or approved prerequisite material is unavailable, keep module acceptance pending. Do not silently skip the dependency.
