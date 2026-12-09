# Module 01 — Computational Thinking and Program Design

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `01-Computational-Thinking-and-Program-Design/`  
**Level:** Complete beginner → independent foundational computational reasoning  
**Purpose:** Module entry point, learning navigation, practice and project guidance, assessment handoff.

## 1. Module overview

This module teaches you to solve a computational problem before depending on a programming language. You will convert a business requirement into a precise algorithm, represent inputs and outputs, break the problem into responsibilities, track changes in state, reason about correctness, and verify results against expectations established independently of the implementation.

The module follows the Stage 1 overview and precedes Python Core Language and Data Types. Its primary medium is paper or plain-text pseudocode, diagrams and manual execution traces. The Python demonstrations in the technical lessons are guided previews, not a requirement to master syntax or implement every example in Python before Module 02. When a preview uses a concept you have not studied, follow its computational behavior conceptually and revisit it in the owning module.

**Module exit outcome:** Specify an algorithm, state, invariants and cases before code.

By the end of this module, you should independently be able to:

- Distinguish a computational problem, algorithm, program and data; explain how inputs become outputs.
- Identify values, expressions, statements and name bindings; predict changes in computational state.
- Design ordered operations, decisions and repeated processing, and use abstraction to hide irrelevant details behind a contract.
- Decompose a problem into cohesive responsibilities with explicit dependencies and interfaces.
- Express an algorithm using structured pseudocode, labelled flowcharts and reproducible manual traces.
- Model allowed states, events, guards and transitions, including rejected transitions that preserve valid state.
- Define preconditions, postconditions, input constraints and explicit rejection behavior.
- Derive normal, boundary and invalid-input test expectations from requirements before implementation.
- Explain initialization, preservation, exit and termination for a simple loop using a meaningful invariant and decreasing measure.
- Reproduce a logical defect, locate its first incorrect state, check assumptions, repair the cause and rerun regression cases.
- Complete a small business-rule design project and defend a fresh variation without AI assistance.

These capabilities support later work on data preprocessing, ML feature calculations, backend validation, deterministic model-serving admission rules and agent task lifecycles. They are foundations, not evidence of production readiness in those fields.

## 2. Prerequisites and entry readiness

The roadmap requires **basic arithmetic and the Stage 1 overview**. You do not need prior Python programming proficiency, advanced mathematics, data structures, ML or software architecture.

Start with the [Stage 1 overview](../00-Stage-1-Overview/README.md) and use its [prerequisite and learning sequence](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/prerequisite-and-learning-sequence.md), [learning plan](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/learning-plan.md) and [progress tracker](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md). The overview's portfolio projects are previews of later capabilities; they are not all implementation prerequisites for this module.

Before starting, attempt the following short readiness diagnostic independently:

| Readiness area | Action |
|---|---|
| Arithmetic | Calculate a sum, a difference, a product and a simple percentage by hand. |
| Comparisons | Explain the difference between less than, greater than and equality, including equality at a threshold. |
| Units | Explain why amounts in rupees and amounts in paise must not be added without conversion. |
| Ordered instructions | Describe an everyday task as a finite sequence of unambiguous steps. |
| Learning process | Explain the difference between an expected result and an observation; locate the overview's evidence and AI-use rules. |

If a prerequisite is unclear, revisit the corresponding overview material or arithmetic before advancing. Record actual gaps rather than declaring readiness from file completion. The diagnostic is a preparation aid, not a replacement for the formal module exit assessment.

## 3. Complete original module structure

```text
01-Computational-Thinking-and-Program-Design/
├── SC01-Computation-Expressions-and-Control-Basics/
│   ├── 01-algorithms-programs-and-data.md
│   ├── 02-values-expressions-statements-and-variables.md
│   ├── 03-input-process-output.md
│   └── 04-sequence-selection-iteration-and-abstraction.md
├── SC02-Problem-Decomposition-State-and-Program-Modelling/
│   ├── 05-problem-decomposition.md
│   ├── 07-pseudocode-flowcharts-and-dry-runs.md
│   └── 08-state-and-state-modelling.md
├── SC03-Requirements-Correctness-and-Debugging/
│   ├── 06-preconditions-postconditions-and-edge-cases.md
│   ├── 09-requirements-constraints-and-test-cases-before-coding.md
│   ├── 10-loop-invariants-and-basic-correctness-reasoning.md
│   └── 11-debugging-by-tracing-and-checking-assumptions.md
├── Projects/
│   ├── 01-trace-and-test-a-small-business-rule-algorithm.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Computational-Thinking-and-Program-Design.md
```

The original module contains 17 files: eleven technical lessons, two project-directory files and four root-level supporting documents. The prefixes deliberately preserve the original hierarchy. Study `05 → 07 → 08 → 06`, not numerical order. No separate project repository or additional curriculum folder is required for Module 01.

## 4. Lesson navigation and required learning evidence

Complete each subcategory in the displayed order. Read the explanation, predict a guided example before revealing its behavior, trace or optionally implement it, compare expected and observed results, then attempt an independent variation. Record the explanation, trace or runnable example, normal and boundary/negative cases where relevant, and the reason for any mismatch. Use the detailed lessons for exact exercise contracts and assessment tasks rather than treating this summary as a substitute.

### SC01 — Computation, Expressions and Control Basics

**Purpose:** Establish the basic vocabulary and building blocks of computation. Understand what a program represents, how instructions execute and how data changes before designing larger algorithms.

| Study position and lesson | Main competency | Representative evidence |
|---|---|---|
| 01 — [Algorithms, Programs, and Data](SC01-Computation-Expressions-and-Control-Basics/01-algorithms-programs-and-data.md) | Algorithm versus executable program; data and computational representations | Design and trace a finite procedure to total three prices; compare an alternative sequence. |
| 02 — [Values, Expressions, Statements, and Variables](SC01-Computation-Expressions-and-Control-Basics/02-values-expressions-statements-and-variables.md) | Evaluation, assignment and name binding | Trace `x = 3; y = x + 2; x = 9`; explain why `y` stays 5. |
| 03 — [Input, Process, and Output](SC01-Computation-Expressions-and-Control-Basics/03-input-process-output.md) | Inputs, processing, results, units and contracts | Model two prices in paise and a formatted rupee total; distinguish empty input and invalid text. |
| 04 — [Sequence, Selection, Iteration, and Abstraction](SC01-Computation-Expressions-and-Control-Basics/04-sequence-selection-iteration-and-abstraction.md) | Ordered execution, decisions, repeated work and named responsibilities | Draw a discount flowchart; trace below, at and above its threshold; specify a named calculation step. |

**Checkpoint:** Explain why changing an assignment or a branch can change the output; produce a manual trace with a predicted result, and independently change one rule or input.

### SC02 — Problem Decomposition, State and Program Modelling

**Purpose:** Move from isolated operations to coherent problem design. Define responsibilities, visualize execution and represent the information that determines future behavior.

| Study position and lesson | Main competency | Representative evidence |
|---|---|---|
| 05 — [Problem Decomposition](SC02-Problem-Decomposition-State-and-Program-Modelling/05-problem-decomposition.md) | Cohesive responsibilities, contracts and dependencies | Split a bill into validate, calculate and display; compose the three contracts and trace the result. |
| 06 — [Pseudocode, Flowcharts, and Dry Runs (file 07)](SC02-Problem-Decomposition-State-and-Program-Modelling/07-pseudocode-flowcharts-and-dry-runs.md) | Structured instructions, labelled decisions and manual simulation | Design an eligible-order algorithm; trace three cases and resolve an ambiguity before implementation. |
| 07 — [State and State Modelling (file 08)](SC02-Problem-Decomposition-State-and-Program-Modelling/08-state-and-state-modelling.md) | Allowed states, events, guards and transition rules | Start inventory at 5, sell 2 to reach 3, reject sale of 4 without changing stock; enumerate allowed states and transitions. |

**Checkpoint:** Given a new small business process, identify its inputs, outputs, state and responsibilities; show the permitted path and a rejected path without mixing the two.

### SC03 — Requirements, Correctness and Debugging

**Purpose:** Establish what a correct solution must do, derive independent tests, reason about loop behavior and diagnose failures systematically.

| Study position and lesson | Main competency | Representative evidence |
|---|---|---|
| 08 — [Preconditions, Postconditions, and Edge Cases (file 06)](SC03-Requirements-Correctness-and-Debugging/06-preconditions-postconditions-and-edge-cases.md) | Contracts and valid/invalid input boundaries | Specify quantity × price; test zero, one, maximum and invalid negative; decide rejection before coding. |
| 09 — [Requirements, Constraints, and Test Cases Before Coding](SC03-Requirements-Correctness-and-Debugging/09-requirements-constraints-and-test-cases-before-coding.md) | Explicit requirements and independent expected outcomes | Resolve discount threshold, rounding and negative-input policy; prepare tests before pseudocode. |
| 10 — [Loop Invariants and Basic Correctness Reasoning](SC03-Requirements-Correctness-and-Debugging/10-loop-invariants-and-basic-correctness-reasoning.md) | Initialization, preservation, exit and termination | Establish `total == sum(items[:k])` and index bounds; trace empty and three-item inputs and explain progress toward `n`. |
| 11 — [Debugging by Tracing and Checking Assumptions](SC03-Requirements-Correctness-and-Debugging/11-debugging-by-tracing-and-checking-assumptions.md) | First divergence, minimal correction and regression | Trace a faulty total that skips the first element; identify the initialization defect, repair it and rerun tests. |

**Checkpoint:** Establish a precise contract and independent expected outputs, justify correctness and termination of a small algorithm, and investigate an observed failure using its state trace instead of random edits.

### Project and supporting-file navigation

| File | Responsibility | When to use |
|---|---|---|
| [Projects/README.md](Projects/README.md) | Project entry point, prerequisites, execution and evidence navigation | After the eleven lessons, before opening the project brief. |
| [Trace and Test a Small Business Rule Algorithm](Projects/01-trace-and-test-a-small-business-rule-algorithm.md) | Integrated project policy, tasks, tests, independent variation and acceptance criteria | During project design and verification. |
| [README.md](README.md) | This module's scope, tree, study sequence and assessment handoff | Before study, when revising and at exit review. |
| [completion-gate.md](completion-gate.md) | Formal competency-verification framework and progression decision | At exit and during remediation; scheduled at preparation time. |
| [practice-questions.md](practice-questions.md) | Conceptual, tracing and independent design/debugging assessment | During consolidation and before the gate; scheduled at preparation time. |
| [Module roadmap](roadmap-Computational-Thinking-and-Program-Design.md) | Detailed module learning sequence and dependencies | For planning and review; scheduled design or preservation review at preparation time. |

## 5. Study environment and practical workflow

| Resource | Required or optional | Intended use |
|---|---|---|
| Notebook and pen or local plain-text editor | Required access to one | Pseudocode, flowcharts, independent test expectations and actual traces. |
| Basic arithmetic | Required skill | Independently check totals, bounds and policy arithmetic. |
| Calculator | Optional | Cross-check arithmetic after predicting the result. |
| Python 3 interpreter and local editor | Optional in Module 01 | Reproduce guided Python previews and optionally translate a verified design. |
| Flowchart-capable Markdown viewer | Optional | Render diagram previews; hand-drawn diagrams are acceptable. |
| External packages, pytest, IDE extensions, cloud, database, Git hosting | Not required | Dedicated later modules teach applicable tooling; do not install these just to satisfy this module. |

If you choose Python, record the actual interpreter version. The lessons use Python 3.12 semantics as a conservative instructional reference, not an enforced installation requirement or a claim about the latest release. For a locally saved example, the illustrative commands `python --version` and `python my_example.py` assume your interpreter command is `python` and that you created `my_example.py` yourself. Substitute your actual command and filename; no such script is supplied in this module tree. Do not execute pseudocode as Python or copy deliberately nonterminating examples into an unbounded run.

Use this cycle for every lesson:

1. **Theory:** explain what the concept means, why it matters, and the assumptions under which it works.
2. **Worked example:** predict the behavior on paper before reading or running the demonstrated solution.
3. **Guided practice:** simulate each instruction and record intermediate states, decisions and outputs. Where relevant, optionally reproduce Python code.
4. **Independent practice:** change one assumption or solve a fresh problem without copying the worked design; write expected results before execution.
5. **Verification:** check a normal case and relevant boundary/negative case, compare observed and expected values, and investigate discrepancies.
6. **Review:** explain the result in your own words, record assistance and limitations, and revisit gaps before advancing.

Use a simple evidence record: lesson filename; problem and assumptions; input; expected result and path; actual trace or executable result; pass/fail/not run; explanation of any mismatch; independent variation; unresolved learning gap. Keep expected values separate from observations. Do not claim a Python execution occurred if you only performed a dry run.

For detailed sequence planning use the module roadmap; use the practice questions for consolidation and the completion gate for the formal exit decision. Those supporting files may not yet be available in a provisional curriculum copy. Their absence does not authorize inventing a passed assessment.

## 6. Integrated project — apply the module

After the eleven lessons, open the [project navigation guide](Projects/README.md) and then the [complete project brief](Projects/01-trace-and-test-a-small-business-rule-algorithm.md). The task is to clarify, design, trace and test a deterministic discount policy. Complete the required paper-first design even if you choose to implement it in Python.

The project has its own policy: `DISCOUNT-V1` uses an inclusive threshold of 1,000 minor units, 10% of the entire qualifying subtotal rounded down to whole minor units, and an exact integer subtotal domain of 0–1,000,000. Invalid input is rejected before calculation, with no successful monetary result. The earlier lessons' 10,000-paise examples are not the project specification. The independent V2 variation changes the threshold to 1,500 minor units. Keep the policy versions and their expected results separate.

| Required project work | Evidence |
|---|---|
| Define requirements and constraints | Input/output contracts, policy version and assumptions |
| Predict before designing | All 22 V1 reference cases and at least three independent cases, with expected records and paths |
| Decompose and design | Responsibility map, decision table, state model, pseudocode and labelled flowchart |
| Manually trace | 999, 1000, 1001, -1 and one rounding-sensitive input |
| Reason about correctness | Preconditions, success/failure postconditions and termination; invariant and progress measure if a loop is used |
| Verify and debug | Actual case observations, repeatability evidence, threshold defect and one additional defect investigation, regression tests |
| Work independently | V2 requirements, tests, traces and revised algorithm; preserve V1 evidence |
| Submit and defend | E01–E09 evidence and all A01–A10 project gates; independent technical defense |

Follow the exact additional V2, state and regression requirements in the brief. The core single-subtotal algorithm does not require iteration; explain why. The optional batch extension requires an invariant if attempted. A Python implementation, optional batch processing and production deployment are not required for the core project. Do not add a repository, database or API simply to make a small task appear more complex.

## 7. Assessment, completion and remediation

Reading eleven lessons, copying their examples or finishing a file-generation schedule is not evidence of mastery. Module exit requires demonstrated competence, the completed integrated project, an independent exercise, explanation and actual evidence. Use the [practice questions](practice-questions.md) for consolidation and the [completion gate](completion-gate.md) for the formal decision once available. The following navigation summary reflects the category roadmap; it is not a substitute for the actual gate.

| Competency | What the learner must demonstrate |
|---|---|
| Theory | Explain computational concepts, control structures, state, contracts and correctness in your own words. |
| Design | Turn a fresh small requirement into a consistent decomposition, algorithm, state model and input/output contract. |
| Practical reasoning | Manually execute the algorithm, record states and reproduce the result; Python translation is optional here. |
| Verification | Derive expected outcomes independently, cover ordinary and relevant boundary/invalid cases, and record actual results. |
| Correctness | Justify the result and termination, including initialization, preservation and exit when a loop is used. |
| Debugging | Reproduce a defect, locate the first divergence, explain the cause, repair and rerun unchanged regression expectations. |
| Project | Satisfy all A01–A10 gates from the project brief and submit E01–E09 evidence. |
| Independent transfer | Solve and explain a fresh variation without AI; distinguish genuine understanding from memorized output. |

The module's roadmap explicitly treats an incorrect contract, an untested critical case or inability to explain behavior as failure conditions. Do not average away a critical failure. A project pass is necessary but does not replace the independent module-level assessment.

If a requirement is not met, record the gap and observed evidence, revisit the responsible lesson, prepare a targeted exercise with independently established expectations, correct the work, rerun relevant original and regression cases, and attempt a fresh defense. Preserve the failed attempt and its correction. Do not modify expected results simply to match a defect. Mark work that has not been performed as not assessed or not run, as appropriate.

Use the [Stage 1 completion gates](../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md) for the wider stage-level context. Passing Module 01 does not complete Stage 1, the category, or any of the overview's portfolio repositories.

## 8. Shared engineering practices and safe learning

The [shared standards index](../../00-Shared_Standards_and_Templates/README.md) provides the common curriculum standards. Use the relevant templates proportionately:

| Shared standard | Application in Module 01 |
|---|---|
| [Lesson template](../../00-Shared_Standards_and_Templates/lesson-template.md) | Organize concept study and revision. |
| [Coding exercise template](../../00-Shared_Standards_and_Templates/coding-exercise-template.md) | Establish independent exercise contracts and observations. |
| [Test plan and edge case template](../../00-Shared_Standards_and_Templates/test-plan-and-edge-case-template.md) | Separate expected and actual results. |
| [Code review checklist](../../00-Shared_Standards_and_Templates/code-review-checklist.md) | Review pseudocode and any optional Python implementation. |
| [Security and data handling checklist](../../00-Shared_Standards_and_Templates/security-and-data-handling-checklist.md) | Keep exercises local and synthetic. |
| [Project README template](../../00-Shared_Standards_and_Templates/project-readme-template.md) | Guide reproducible project work without unnecessary infrastructure. |
| [Architecture decision record template](../../00-Shared_Standards_and_Templates/architecture-decision-record-template.md) | Document consequential design choices at a suitable scale. |
| [Completion evidence template](../../00-Shared_Standards_and_Templates/completion-evidence-template.md) | Assemble verifiable evidence for assessment. |

Follow the overview's [AI-assisted coding verification rules](../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md), [project acceptance and evidence standard](../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md) and [source and version register](../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/source-and-version-register.md). Links identify the intended original tree locations; if a required standard is unavailable or not approved, record the dependency rather than treating compliance as established.

Attempt independent predictions, designs, traces and variations yourself before seeking assistance. Record any subsequent AI help, inspect generated suggestions and verify them independently. Do not use AI during the independent technical defense. Never present author-side verification, a copied answer or a fabricated execution result as personal learning evidence. Use synthetic records only; do not enter personal data, customer information, access tokens or credentials into exercise files or AI tools. Required validation must not rely solely on assertions. No real transactions, external service calls or unbounded execution are required.

## 9. Relationships with subsequent modules

| Subsequent module | How Module 01 prepares you | What is deferred |
|---|---|---|
| `02-Python-Core-Language-and-Data-Types/` | Expressions, assignment, IPO and explicit contracts | Detailed Python object semantics, type conversions, numeric precision, strings and collections |
| `03-Control-Flow-and-Iteration/` | Decisions, loops, guards, traces and termination reasoning | Full Python control-flow syntax and iteration mechanisms |
| `04-Functions-Scope-and-Functional-Programming/` | Decomposition, abstraction, interfaces and correctness obligations | Detailed functions, scope and functional programming; additional gap lessons in their designated locations |
| `05-Problem-Solving-Collections-and-Algorithmic-Habits/` | Independent problem design, invariants, test cases and debugging | Collection-based strategies and further algorithmic habits |

After the formal Module 01 gate is satisfied, proceed to the first lesson in Module 02: [Python Files, Interpreter, REPL and Indentation](../02-Python-Core-Language-and-Data-Types/SC01-Interpreter-Syntax-Variables-and-Console-IO/01-python-files-interpreter-repl-and-indentation.md). Revisit optional Python translations of Module 01 algorithms after Modules 02–03 as the roadmap recommends. Do not postpone foundational reasoning until you know advanced syntax.

## 10. Navigation status and next steps

This is a snapshot of curriculum document availability at preparation time, not a learner progress tracker.

| Document group | Files in original tree | Preparation status |
|---|---:|---|
| SC01 technical lessons | 4 | Reviewed candidates generated |
| SC02 technical lessons | 3 | Reviewed candidates generated |
| SC03 technical lessons | 4 | Reviewed candidates generated |
| Projects directory | 2 | Reviewed candidates generated |
| Module-root README | 1 | This document |
| Completion gate | 1 | Scheduled, not yet generated |
| Practice questions | 1 | Scheduled, not yet generated |
| Module roadmap | 1 | Scheduled design or preservation review |
| Total | 17 | 14 candidate files including this README; three supporting files outstanding |

Formal freeze, approved-template compliance and complete integration remain pending. Learner readiness, practice outcomes, project acceptance and module completion are not assessed by this status table. Earlier documents may contain preparation-time status snapshots; consult the current record and verify availability before following links. Relative links are intended to resolve when the files are placed in their original curriculum paths, not when opened from isolated download directories.

If you are starting Module 01, use Section 2, then open the first lesson in Section 4. If reviewing, identify the weakest competency and return to its owning lesson. If all eleven lessons are independently demonstrated, use Section 6 to begin the project and Section 7 for assessment. Do not advance to Module 02 on the basis of document generation alone.
