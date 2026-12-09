# Module 03 — Control Flow and Iteration

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `03-Control-Flow-and-Iteration/`  
**Level:** Core · Beginner → independent foundational programming

## 1. Purpose and expected outcome

This module turns values and expressions into executable decisions and finite repeated computation. Module 01 established problem decomposition, state modelling, pseudocode and correctness reasoning; Module 02 established the Python values and operations that the decisions manipulate. Here you combine those skills to specify what executes, which data are processed, what changes, and why the program stops. The main exit outcome is **implement conditions and bounded loops with traceable state**.

By the end, you should be able to derive mutually exclusive branches from a decision table, predict expression evaluation, choose an iteration construct, validate collections, dispatch structured records, reason about assignments in conditions, maintain accumulators and prove finite progress. You should be able to write and defend a small program independently, predict results before running it, test boundaries and invalid cases, and fix an observed discrepancy without changing the expected results to fit the bug.

These are foundations for software business rules, data-quality checks, feature preprocessing, ML evaluation alignment and AI workflow routing. The labs use small synthetic examples. They do not train models, process real payments, provide security isolation, deploy services or establish production readiness. Study this README before starting the module and revisit it when assembling your completion evidence.

## 2. Prerequisite readiness

The formal roadmap prerequisite is Module 02 values and operators, supported by the Module 01 computational-thinking work. Required skills:

| Foundation | What to demonstrate before starting |
|---|---|
| Module 01 — Computational Thinking and Program Design | Decompose a written problem; distinguish inputs, outputs, preconditions and postconditions; make a decision table, pseudocode and dry run. |
| Module 02 — Python Core Language and Data Types | Run a script; distinguish names and values, exact types, numeric comparisons, truthiness, strings, lists, dictionaries, tuples and sets; distinguish equality from identity, missing from empty, and mutation from reassignment. |
| Computer fundamentals and local tooling | Use a terminal and editor, locate a file, select an interpreter, read stdout and errors, and stop an unwanted local run. |

Before opening Lesson 01, write your predictions for the following diagnostic without executing code: compare `0`, `None` and `False` by type and truth value; determine legal indices for a three-element list; distinguish a missing dictionary key from a key with value zero; trace two assignments that update a counter; describe a simple input/output contract. Then check with the interpreter or a small scratch script. Explain any discrepancy. These are diagnostic prompts, not a replacement for the module assessments. If a foundational gap appears, revisit its owning earlier lesson before advancing. Record learner readiness separately from approval of curriculum artifacts.

## 3. Original module structure and responsibilities

The module has four ordered subcategories, nine numbered topic files, one integrated project brief, a project-directory index, this module README, and three further supporting documents: 15 original files in total. The tree is the curriculum inventory, not a claim that all documents have been delivered or approved. Do not create extra curriculum files for scratch exercises.

```text
03-Control-Flow-and-Iteration/
├── SC01-Conditionals-Boolean-Logic-and-Expressions/
│   ├── 01-conditionals-guards-and-boolean-logic.md
│   └── 02-short-circuiting-chained-comparisons-and-conditional-expressions.md
├── SC02-Loops-Iteration-Tools-and-Collection-Predicates/
│   ├── 03-for-while-loops-and-loop-control.md
│   ├── 04-range-enumerate-zip-and-reversed.md
│   ├── 05-nested-loops-break-continue-pass-and-loop-else.md
│   └── 06-any-all-and-sorted-in-control-flow.md
├── SC03-Pattern-Matching-and-Assignment-Expressions/
│   ├── 07-structural-pattern-matching.md
│   └── 08-assignment-expressions-and-walrus-operator.md
├── SC04-Loop-Correctness-and-Trace-Testing/
│   └── 09-loop-termination-invariants-and-basic-trace-tests.md
├── Projects/
│   ├── 01-transaction-classifier-and-summary.md
│   └── README.md
├── README.md
├── completion-gate.md
├── practice-questions.md
└── roadmap-Control-Flow-and-Iteration.md
```

| Subcategory | Purpose |
|---|---|
| `SC01-Conditionals-Boolean-Logic-and-Expressions/` | Choose a decision path and control evaluation safely. |
| `SC02-Loops-Iteration-Tools-and-Collection-Predicates/` | Process collections and bounded input, control search, and express collection-wide predicates and order. |
| `SC03-Pattern-Matching-and-Assignment-Expressions/` | Inspect structured values and make deliberate expression-level binding decisions. |
| `SC04-Loop-Correctness-and-Trace-Testing/` | Demonstrate correctness and termination using invariants, variants, traces and tests. |
| `Projects/` | Integrate all module competencies in one bounded transaction classifier. |

### 3.1 Numbered lesson navigation (study in order)

Read the linked lesson for complete theory, syntax, examples, guided exercises, independent tasks and mastery checks. The final column is a concise evidence reminder, not a new assessment rubric.

| Lesson | Technical purpose | Guided lab | Evidence focus |
|---|---|---|---|
| 01 — [Conditionals, guards and Boolean logic](SC01-Conditionals-Boolean-Logic-and-Expressions/01-conditionals-guards-and-boolean-logic.md) | Translate a decision table into exclusive branches; validate before comparing; distinguish independent and exclusive conditions. | Single-record transaction classifier | Predict boundary labels and explain branch priority. |
| 02 — [Short-circuiting, chained comparisons and conditional expressions](SC01-Conditionals-Boolean-Logic-and-Expressions/02-short-circuiting-chained-comparisons-and-conditional-expressions.md) | Predict operand evaluation and return values; preserve zero; guard unsafe operations; compare concise and explicit forms. | Synthetic feature admission and review decision | Trace skipped operands and a falsey selected value. |
| 03 — [For loops, while loops and loop control](SC02-Loops-Iteration-Tools-and-Collection-Predicates/03-for-while-loops-and-loop-control.md) | Traverse finite inputs; initialize and update counters; bound repetitions and distinguish sentinel from capacity. | Synthetic transaction batch summary | Trace both loop types, empty input and a bounded input sequence. |
| 04 — [Range, enumerate, zip and reversed](SC02-Loops-Iteration-Tools-and-Collection-Predicates/04-range-enumerate-zip-and-reversed.md) | Choose traversal tools; reason about exclusive stops, positions, strict zip and non-mutating reverse traversal. | Feature/label alignment and review report | Detect unequal lengths and equal-length misalignment; preserve row positions. |
| 05 — [Nested loops, break, continue, pass and loop else](SC02-Loops-Iteration-Tools-and-Collection-Predicates/05-nested-loops-break-continue-pass-and-loop-else.md) | Trace nested execution; identify which loop exits; distinguish normal completion; estimate nested work. | First valid target in a grouped score grid | Compare flag and loop-else search; test empty and duplicate matches. |
| 06 — [Any, all and sorted](SC02-Loops-Iteration-Tools-and-Collection-Predicates/06-any-all-and-sorted-in-control-flow.md) | Choose existential/universal predicates and ordering; reason about short circuit, empty inputs and stable sorting. | Bounded order validation and deterministic reporting | Explain vacuous truth and derive an ordered report. |
| 07 — [Structural pattern matching](SC03-Pattern-Matching-and-Assignment-Expressions/07-structural-pattern-matching.md) | Match literals and record shapes; distinguish capture from comparison; apply guards and fallback. | Transaction-event dispatcher | Reject malformed fields and explain case ordering. |
| 08 — [Assignment expressions and walrus operator](SC03-Pattern-Matching-and-Assignment-Expressions/08-assignment-expressions-and-walrus-operator.md) | Distinguish assignment and comparison from named expressions; trace binding, short circuit and bounded sentinel loops. | Bounded numeric token intake | Compare ordinary assignment and walrus versions; verify no extra acquisition. |
| 09 — [Loop termination, invariants and basic trace tests](SC04-Loop-Correctness-and-Trace-Testing/09-loop-termination-invariants-and-basic-trace-tests.md) | State a prefix invariant and decreasing measure; prove initialization, preservation, exit and progress; test state transitions. | Positive-value counting and trace verification | Test empty/all/none and detect a meaningful deliberate defect. |

### 3.2 Project and supporting documents

| Document | Purpose and availability at preparation |
|---|---|
| [Projects/README.md](Projects/README.md) | Project index, prerequisites, execution commands, evidence and troubleshooting; available as reviewed candidate. |
| [Projects/01-transaction-classifier-and-summary.md](Projects/01-transaction-classifier-and-summary.md) | Complete specification, guided reference, acceptance checks and independent tasks; available as reviewed candidate. |
| `README.md` | This module navigation and study guide. |
| `completion-gate.md` | Scheduled module exit gate: independent performance, evidence, remediation and progression. |
| `practice-questions.md` | Scheduled independent concept, trace, coding and debugging assessment. |
| `roadmap-Control-Flow-and-Iteration.md` | Scheduled module-specific sequence and dependencies; verify existing approval before redesigning. |

The last three paths are relative to the module root. They are deliberately plain text until the corresponding files are available; use them once delivered and approved. The category roadmap specifies their roles, including the exit competency. Neither this README nor the project index replaces them. Keep the relative directory layout when moving files so links continue to work.

## 4. Environment, tools and safe execution

| Item | Requirement |
|---|---|
| Interpreter | Trusted local Python 3.12 learning baseline. The covered constructs also work on Python 3.13; record the actual version. `match` and strict `zip` require 3.10 or newer, and assignment expressions require 3.8 or newer. |
| Tools | Editor, terminal, personal scratch directory, notebook or paper for traces. |
| Dependencies | Built-in language features and standard library for the supplied module project; no third-party package installation needed. |
| Data and infrastructure | Small synthetic local lists and records; no paid service, database, GPU, external API or cloud account. |

Check your interpreter from the terminal:

```sh
python --version
```

If necessary use the working alias `python3` or `py -3` consistently. Save Python examples in a scratch script and invoke it with the same interpreter (for example `python lesson.py` after creating that file). Follow each lesson's instructions for combined or separate code blocks; shell commands are not Python statements. Record the interpreter and actual output. Keep all scratch work outside the curriculum directories; never overwrite an approved reference. Do not run unknown code or use `eval` on external input. Limit iteration and acquisition attempts, use small synthetic fixtures, and stop an unexpected runaway run before debugging. A loop-count limit does not impose a wall-clock timeout or bound external input bytes. Do not run assertion-based checks with `-O` or `-OO`.

## 5. Study sequence and independent practice

Follow this sequence for each numbered lesson before proceeding to its successor:

1. **Theory and prediction:** read the explanation; identify the input, control condition, state and output. Predict at least one normal and one relevant boundary or negative case on paper.
2. **Guided coding:** implement or reproduce the worked example in your own scratch file. Run it, compare expected and actual outcomes, and explain every evaluated branch or iteration.
3. **Trace and debugging:** retain an execution table or small counterexample. Diagnose the first wrong state rather than changing multiple things at once. Fix the implementation and rerun the original expectations.
4. **Independent variation:** complete the lesson's independent exercises without copying the guided implementation. Change a requirement or assumption and derive new tests before running. Do not request generated solutions or use AI to solve, debug or defend the independent work.
5. **Review:** complete the lesson mastery check; identify gaps and revisit the relevant topic. Record what is demonstrated and what is not yet assessed.

After all nine lessons, use the project brief and project index, then the practice questions and module gate when available. The module roadmap provides the learning order; file-design order is not a requirement to attempt the gate before practice. Do not use elapsed hours as a pass criterion. Lesson estimates and the project's 4–7 hour planning estimate exclude any additional remediation needed; take time to meet the evidence requirements.

### Choosing a control-flow construct

| Need | Preferred starting point | Review question |
|---|---|---|
| Decide one mutually exclusive outcome | `if/elif/else` | Are guards and overlapping boundaries ordered correctly? |
| Select a value from two simple alternatives | Conditional expression | Is it more readable than explicit branches? |
| Traverse a known finite collection | `for`, optionally `enumerate` | Is each required occurrence processed exactly once? |
| Repeat while a condition holds | `while` | Does progress occur on every continuing path? |
| Traverse corresponding records | `zip` | Are lengths and semantic identifiers aligned? |
| Search or check a collection | `any`, `all`, or an explicit loop | What does empty input mean? Do you need every result or only one? |
| Produce ordered output | `sorted` | Is a materialized list needed, and are ties deterministic for the given input? |
| Dispatch a known structured shape | `match/case` with guards | Does matching establish the entire validation contract? |
| Bind a value used in a condition | Ordinary assignment first; `:=` if clearer | Could short circuit skip the binding or could acquisition exceed the limit? |

Avoid forcing all constructs into one solution. Clarity and a correct contract are more important than syntactic novelty. Formal reusable function design, advanced exception handling, full sorting algorithm analysis and production architecture remain with their owning later modules.

## 6. Integrated practical project

Start [Transaction Classifier and Summary](Projects/01-transaction-classifier-and-summary.md) only after the lessons. Use [the project index](Projects/README.md) for the exact setup and run instructions. The project is the controlling specification for the implementation, not this quick overview. Its interface `classify_batch(transactions)` is supplied as a small wrapper; comprehensive function design follows in Module 04.

### Contract summary

The admitted envelope is an exact list of 0–1,000 rows. Each valid row is an exact dictionary containing exactly `transaction_id` and `amount_minor`: an exact string of 1–16 ASCII alphanumeric characters and an exact integer in 0–100,000 inclusive. Boolean amounts are invalid; zero is valid. Repeated IDs represent separate occurrences. Reject invalid rows without terminating the admitted batch. The first validation failure wins; see the brief for the precise error codes, envelope rejection result and row/report format.

| Amount (minor units) | Valid label |
|---:|---|
| 0–4,999 | `ACCEPT` |
| 5,000–9,999 | `REVIEW` |
| 10,000–100,000 | `HIGH_REVIEW` |

These are fictional educational rules. `accepted_count` includes every valid band, not only the `ACCEPT` label. Rejected amounts do not contribute to totals. Preserve one-based input order and do not mutate input. Empty admitted batches are processed with zero counts and amounts, whereas invalid envelopes produce no partial row report.

### Implementation and execution checkpoints

- Derive the decision table, input/output contract, pseudocode and a complete hand trace before implementing.
- Build a finite traversal using mutually exclusive branches, count and amount accumulators, per-category totals and row outcomes. Keep validation before comparisons. Explain the prefix invariant and the decreasing number of unprocessed rows.
- In a new learner-owned directory, save the reference operation from brief Section 6.3 as `transaction_classifier.py` after attempting the design yourself. Save the Section 8.2 acceptance checks as `test_transaction_classifier.py`. If using the optional demo, save Section 6.4 as `demo.py`.

Run the following commands in that scratch directory after creating the respective files (the demonstration is optional; acceptance is mandatory):

```sh
python demo.py
```

```sh
python test_transaction_classifier.py
```

The expected final acceptance line is:

```text
PASS: 29 row cases, 5 envelope cases, 4 batch scenarios, reconciliation checks
```

The nine-row demonstration has six valid and three rejected records with total 129,998 minor units. It is distinct from the eight-row mixed acceptance fixture. Verify the complete ordered output, not merely that total. A valid result reconciles `accepted_count + rejected_count == input_count == len(rows)` and reconciles each category's counts and amounts against its actual rows. The three valid category counts and totals must sum to the accepted count and valid monetary total respectively.

Complete the original acceptance suite, then Tasks A (independent rebuild), B (separate 6,000/12,000 threshold and 80,000 maximum variant with its own expectations), and C (fresh trace and deliberate defect recovery). Task D is optional. Preserve the baseline and unchanged expectations. Submit the project proof, tests, independent variants and defense required in Section 11 of the brief. A supplied implementation passing its supplied tests is not evidence that you personally mastered it.

## 7. Assessment, verification and completion

The project brief's acceptance criteria apply to the project. The category roadmap additionally requires a module project, independent exercise, explanation and evidence. When the scheduled `completion-gate.md` is available, use that document and the approved stage requirements for formal progression. Until then, the following is a readiness summary, not an invented formal gate or approval.

| Area | Evidence to retain |
|---|---|
| Knowledge and trace | Explain conditional evaluation, loop control, iterator consumption, matching and binding; predict and trace normal and exceptional paths. |
| Independent coding | Implement a fresh bounded solution and change a requirement without generated answers. Explain why your construct choice is appropriate. |
| Correctness | Provide a precise contract, invariant, preservation argument, exit reasoning and decreasing variant. Explain the assumptions. |
| Project | Every valid occurrence classified exactly once, accepted plus rejected equals input count, complete row and amount reconciliation, threshold and malformed input checks, no infinite loop. |
| Testing | Retain expected results written before execution, actual results, empty and boundary cases, a counterexample and an unchanged-suite rerun. |
| Debugging | Demonstrate a deliberate defect caught by the tests, restore the baseline and verify recovery. Stop unsafe runs; do not intentionally execute an unbounded loop in your main session. |
| Review and safety | Review readability, resource limits, non-mutation and privacy. Defend your decisions independently and disclose any assistance. |

Use the lesson-specific mastery checks and project rubric; do not aggregate scores to conceal a failed critical competency. Incorrect contracts, untested critical boundaries, failure to terminate, or inability to explain behavior require remediation. A project hard veto (including incorrect reconciliation, fabricated evidence or live financial data) must also be resolved before acceptance. Revisit the owning lesson, write a fresh test, correct the issue and rerun the original checks. If an independent reviewer or approved template is unavailable, record that gap rather than inventing sign-off.

### Evidence record

Use the approved shared exercise, testing, review and completion-evidence templates when available. Their original stage directory is `../../00-Shared_Standards_and_Templates/` relative to this module root. Stage governance is in `../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/`. Verify actual approved contents; these paths are references to the original hierarchy, not assertions that those files are present locally. Until the standards are available, retain provisional evidence with the following fields in your own workspace:

| Field | Record |
|---|---|
| Lesson/project and requirement ID | |
| Date, interpreter, OS and source version/hash | |
| Synthetic fixture and expected result before execution | |
| Actual command, output and exit status | |
| Trace, counterexample or failed test | |
| Correction and unchanged-suite rerun | |
| Independent variation and assistance disclosure | |
| Remaining gap and remediation | |
| Learner status (`Not assessed`, `Needs remediation`, `Passed`) | |

Do not include credentials, personal financial data or unnecessary local paths. Keep reference code, independent work and review evidence distinct. Record what you actually ran; example outputs are not execution logs.

## 8. Module status and downstream handoff

| Dimension | State at preparation |
|---|---|
| Nine topic files | Available as technically reviewed candidates |
| Integrated project brief and project README | Available as technically reviewed candidates |
| Module README | This document |
| Completion gate, practice questions and module-specific roadmap | Scheduled; verify approval before use |
| Prior formal freezes and shared standards | Unverified; do not infer approval from file availability |
| Learner knowledge, implementation, project and mastery | Not assessed |

The original module inventory and the availability of files describe curriculum design progress, not learning progress. Do not declare the module completed until you have demonstrated its competencies, submitted project and independent evidence, remediated failures and satisfied the actual module gate and stage requirements.

The next module is `../04-Functions-Scope-and-Functional-Programming/` (original path; use when available). It builds on branch and loop behavior to define small reusable functions with explicit interfaces, argument binding, scope and independent tests. Later `../05-Problem-Solving-Collections-and-Algorithmic-Habits/` develops collection algorithms and complexity reasoning. Do not skip the module gate to move into them. These foundations support later software, data, ML and AI engineering, but they are not a substitute for those disciplines' own practical requirements.
