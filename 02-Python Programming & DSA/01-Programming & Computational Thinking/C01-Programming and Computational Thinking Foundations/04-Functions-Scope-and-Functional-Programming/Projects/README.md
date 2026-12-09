# Module 04 Projects — Functions, Scope and Functional Programming

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `04-Functions-Scope-and-Functional-Programming/`  
**Location:** `Projects/README.md`  
**Design position:** 286/309 (category); 19/26 (module).  
**Purpose:** Project navigation, prerequisite readiness, local execution, acceptance evidence and module handoff.

## 1. Start here

This directory contains the independent practical project for Module 04. Its purpose is to bring the function-level programming skills from all 17 lessons together in one bounded engineering task. You will design, implement, test, review and refactor reusable functions rather than reproduce a complete solution.

| Project | What you build | Learner status |
|---|---|---|
| [01 — Reusable Business Rule Function Library](01-reusable-business-rule-function-library.md) | A synthetic order-quotation library with explicit contracts, reusable discount policies, a closure, a higher-order batch processor and a separate presentation adapter | Not attempted / not assessed |

The linked specification is the authority for project rules, public signatures, validation order, expected results, implementation milestones and acceptance criteria. This README is an index and execution guide, not a substitute for that brief. If a discrepancy appears, stop and reconcile it before changing code or tests; do not use this summary to override a contract.

### Original directory contents

```text
Projects/
├── 01-reusable-business-rule-function-library.md
└── README.md
```

The curriculum directory contains two Markdown documents, not an already implemented Python repository. Save learner-created code in a separate workspace as described in Section 4. Do not add required source files to the curriculum tree or overwrite approved lessons.

## 2. Prerequisite readiness

Complete Module 03 (conditional logic, Boolean expressions, iteration and execution tracing) and all 17 numbered Module 04 lessons before independently attempting this project. You also need the earlier Python core language, terminal and object-sharing foundations. The project can be read during study for orientation, but implementation and assessment belong after the prerequisites.

| Required preparation | Navigation | Demonstrate before starting |
|---|---|---|
| Branches, loops and tracing | [Module 03 roadmap](../../03-Control-Flow-and-Iteration/roadmap-Control-Flow-and-Iteration.md) | Trace a conditional rule and a loop on paper; predict normal and boundary cases. |
| Function definitions and argument contracts (01–05) | [Positional-only and keyword-only design](../SC01-Function-Definitions-Arguments-and-Call-Contracts/05-positional-only-keyword-only-and-star-argument-design.md) | Explain parameters, return values, defaults, unpacking and binding errors. |
| Scope, namespaces and closures (06–07, 11–12) | [Closures and captured variables](../SC02-Scope-Namespaces-Closures-and-Binding/11-closures-and-captured-variables.md) | Predict two independently configured closures; explain why mutable defaults are unsafe. |
| First-class functions and functional operations (08–10) | [First-class functions and callables](../SC03-First-Class-Functions-and-Functional-Operations/08-first-class-functions-and-callables.md) | Pass a named function to another function; trace calls and results. |
| Purity, immutability and composition (13–15) | [Function composition and small testable interfaces](../SC04-Pure-Functions-Composition-and-Design-Verification/15-function-composition-and-small-testable-interfaces.md) | Separate calculation from I/O; explain input ownership and deterministic results. |
| Verification and refactoring (16–17) | [Assertions and edge cases](../SC04-Pure-Functions-Composition-and-Design-Verification/16-assertions-table-driven-examples-and-edge-case-checks.md) · [Function design review](../SC04-Pure-Functions-Composition-and-Design-Verification/17-function-design-review-and-refactoring-checklist.md) | Design an independent boundary oracle, explain `-O`, and improve a function under unchanged regression tests. |

Use the [module README](../README.md) and [module roadmap](../roadmap-Functions-Scope-and-Functional-Programming.md) for the full lesson sequence when those documents are available. The links in this guide use the original curriculum paths; planned documents and previously generated files must be installed at those paths in your local curriculum copy.

**Readiness check:** Without AI, complete the diagnostic in Section 2 of the project brief. Write a small function and two tests from memory, trace aliasing, explain argument kinds and a returned closure, and distinguish explicit input validation from assertions. If you cannot, revisit the relevant lesson before attempting the independent project.

## 3. Project at a glance

The imaginary supplier needs consistent calculations across callers. The pure library returns results; a separate adapter displays them. All monetary quantities are integer minor units of a fictional currency, and percentage rates use basis points. No real money, private customer data or live services are involved.

```text
Order arguments -> quote_order -> normalize / subtotal / discount / shipping
                               -> (subtotal, discount, shipping, total)
                               -> show_quote -> console output

Policy parameters -> make_discount_rule -> configured callable
Amounts + trusted callable -> apply_discount_rule -> tuple of discounts
```

The seven required public interfaces are defined in the brief: `normalize_tier`, `calculate_subtotal`, `make_discount_rule`, `shipping_fee`, `quote_order`, `apply_discount_rule`, and the adapter `show_quote`. Use the exact signatures and failure contracts from Section 5 of the specification. The pure computation functions must not print, mutate caller-owned collections or depend on hidden mutable globals. The higher-order function's guarantees depend on a trusted, contract-compliant callable and no concurrent input mutation; passing a callable does not establish its purity.

The project deliberately excludes advanced package architecture, OOP domain design, dependency-injection frameworks, external libraries, databases, networks, ML models and deployment. Standard-library `unittest` is sufficient. Do not add those technologies to make a foundational project look more advanced.

## 4. Prepare your learner workspace

Use a local editor and terminal, and CPython 3.12 as the example baseline or an approved compatible Python 3 version. Git is optional. Record the actual interpreter and operating system; no installation, cloud service or administrator privileges are required if a compatible Python interpreter is already available.

Create a fresh, disposable `business-rule-lab/` directory in your own workspace. Create these files yourself using the project specification:

```text
business-rule-lab/
├── order_rules.py
├── quote_demo.py
├── test_order_rules.py
└── evidence.md
```

| Workspace file | Your responsibility |
|---|---|
| `order_rules.py` | Pure calculations, explicit guards, policy factory, composition and batch processing. |
| `quote_demo.py` | `show_quote` and a guarded fixed demonstration with no import-time output. |
| `test_order_rules.py` | Independent expected-result tables, contract checks, negative cases and regression tests. Extend the brief's small scaffold; it is not a complete suite. |
| `evidence.md` | Design, traceability, version, actual commands/results, diff, failure drills and independent defense. |

Keep baseline snapshots or local Git commits separately; never overwrite the curriculum files. No `.env`, credentials, external downloads, real customer data, paid resources or arbitrary external callbacks are needed. Stay within the specification's bounded inputs. Do not execute unreviewed AI commands or dynamic code from user input.

## 5. Recommended implementation order

Follow the five milestones in Section 7 of the brief. Use this sequence as a navigation checklist; a tick alone is not evidence.

- [ ] **A — Design:** Read BR01–BR07; derive signatures, units, ownership, failure order and a manual trace. Map each requirement to a test before writing the implementation.
- [ ] **B — Define the oracle and tests:** Review Q01–Q14, P01–P10 and N01–N20; calculate expected values independently, expand the scaffold and establish meaningful failing behavior tests once signatures exist.
- [ ] **C — Implement independently:** Build small scalar functions, then the policy factory, batch processor, composed quote and presentation adapter. Check individual contracts before composition.
- [ ] **D — Verify, review and refactor:** Execute the normal and optimized suites; verify effects, capture a baseline, make a justified minimal refactor and rerun unchanged tests. Inspect the diff.
- [ ] **E — Failure drill:** Choose at least four specified defects, including premature callback dispatch and assertion-based validation. Predict the detector, run against the changed copy, record the meaningful failure, restore and rerun before the next defect.
- [ ] **Independent assessment (Section 9):** Obtain an unseen rule with reviewer-defined requirements and at least one withheld test. Implement and defend it without AI assistance; keep external verification pending if no reviewer is available.

## 6. Run and verify locally

From your learner-created `business-rule-lab/` directory, first check the interpreter:

```text
python --version
```

If your installed interpreter is invoked with `python3` or `py -3.12`, replace `python` consistently in every command below. Do not assume an interpreter exists solely because a command is documented.

After creating the implementation and tests, execute:

```text
python -m unittest -v
python -O -m unittest -v
python quote_demo.py
```

The first two commands discover the local `test_order_rules.py` tests. Confirm the intended tests actually ran, that no mandatory tests were skipped, and that all pass. An empty successful discovery is not acceptance. The second run exercises the contracts with assert statements removed; explicit validation must still reject invalid inputs. Use `unittest` assertion methods rather than removable bare `assert` statements for mandatory tests. Record actual method/subtest results and exit statuses in `evidence.md`.

The expected fixed demo output, including a final newline, is:

```text
subtotal=5000 discount=250 shipping=0 total=4750
```

Expected process exit status: `0`. This corresponds to Q06 (`show_quote(5000, 1, tier="member")`). Separately test invalid orders through the adapter; expected output is `invalid order` followed by a newline, and return status `1`. Printing errors must propagate, not masquerade as invalid-order errors. Do not change the fixed demo to accept arbitrary command-line input.

Check import silence in a fresh process:

```text
python -c "import order_rules; import quote_demo"
```

Expected: no console output and successful exit. Add tests for pure-call silence, adapter output/status, all-input prevalidation, returned type and input preservation. The expected results above are specification values, not observed learner execution.

Use fresh temporary directories when comparing rapidly edited variants to avoid accidentally loading stale bytecode. `python -B` prevents writing new bytecode caches but does not prevent reading existing caches. Remove only known generated caches in your disposable workspace if needed. Never delete unrelated files.

### If a check fails

| Symptom | First action |
|---|---|
| `python` not found | Confirm the installed interpreter command using your earlier environment lessons; record the version. |
| Import error or zero discovered tests | Verify the current directory, exact workspace filenames and test method names. Do not count discovery failure as a behavioral defect. |
| Wrong quote at a threshold | Trace subtotal, discount, net and shipping against the brief's Q table. |
| Optimized-mode failures | Check for removable assertions in validation or test logic; use explicit guards and unittest methods. |
| Input changed or callback ran too early | Review ownership and the batch's full prevalidation contract before invoking the first callback. |
| Tests pass after changing expected values to match a bug | Restore the protected tests and diagnose against the original contract. |

## 7. Evidence and acceptance index

Section 10 of the brief defines the deliverables. Retain all four workspace files, baseline/refactored source identities and diff, and separate independent-rule evidence. Record the actual interpreter, OS, commands, exit statuses, test counts, traceability, observations, remediation and rerun results. Use the approved shared standards when available: [exercise template](../../../00-Shared_Standards_and_Templates/coding-exercise-template.md), [test plan](../../../00-Shared_Standards_and_Templates/test-plan-and-edge-case-template.md), [code review](../../../00-Shared_Standards_and_Templates/code-review-checklist.md) and [completion evidence](../../../00-Shared_Standards_and_Templates/completion-evidence-template.md). If unavailable, use the brief's explicitly proposed local evidence record; exact template compliance remains pending.

The following table indexes the **same nine proposed project-local gates** in Section 11 of the brief. It creates no new requirements or scores. Keep actual pass/fail/pending decisions in your own evidence record.

| Gate | Required evidence at a glance | Initial status |
|---|---|---|
| AC01 — Requirements and design | BR01–BR07 mapping, contracts and trace | Pending |
| AC02 — Correct quote | Q01–Q14 exact outputs/types; default and argument kinds | Pending |
| AC03 — Reusable policy | P01–P06 plus closure/default independence | Pending |
| AC04 — Batch semantics | P07–P10; unchanged input; full prevalidation; stop on failure | Pending |
| AC05 — Failure contracts | N01–N20 and extra boundaries; normal/optimized modes; explicit validation | Pending |
| AC06 — Effect boundary | Import and core silence, exact adapter outputs/status, review of hidden state | Pending |
| AC07 — Engineering review | Unchanged baseline suite on both variants, reviewed diff, at least four specified behavioral defects detected and restored | Pending |
| AC08 — Reproducibility and safety | Actual environment and commands, synthetic bounded inputs, no secrets/network/unneeded dependencies | Pending |
| AC09 — Independent mastery | Unaided unseen rule, reviewer checks, technical defense | Pending |

All applicable gates must pass; there is no compensating average. A missing critical test, incorrect contract, mutated input, unsupported claim, weakened suite, unauthorized action or inability to explain the code blocks acceptance. Repeated calls must agree for deterministic contract-compliant policies; boundary tables must pass; the independent rule must work through the existing batch interface. If studying alone, record self-practice accurately and leave externally verified AC09 pending until reviewed.

For independent work, do not use AI code generation, autocomplete, copied solutions or AI debugging in the assessed attempt. For permitted assistance outside the assessment, first produce a manual design, record accepted assistance and independently review and reproduce the results. Never fabricate logs, reviewer decisions or mastery evidence.

## 8. Module handoff and status

After completing the project, use the [module completion gate](../completion-gate.md) and [practice questions](../practice-questions.md) when available. The roadmap's planned module exit requires the project, independent exercise, explanation and evidence; the four key project outcomes are repeatable results, unchanged inputs, passing boundaries and independent implementation of an unseen rule. This is consistent with the brief's AC02–AC09 evidence requirements at design level. The actual module gate must still be checked against the brief before module acceptance; this README does not define or approve it.

| Status dimension | Initial state |
|---|---|
| Project specification | Reviewed candidate; formal freeze unresolved |
| Learner source and tests | Not supplied / not assessed |
| Project acceptance | Pending learner evidence and review |
| Independent mastery | Not assessed |
| Module completion | Pending applicable module requirements and verified gate |

If evidence is missing or a gate fails, remediate the owning lesson and rerun the applicable checks. Preserve failed evidence as well as successful results. After project and module review, retain reusable design and testing habits for the later rule-based risk review engine and validation library projects; those are distinct integrated projects, not this project's deployment targets. Do not claim production readiness, stage completion or independent mastery from reading this README or executing a reference example.
