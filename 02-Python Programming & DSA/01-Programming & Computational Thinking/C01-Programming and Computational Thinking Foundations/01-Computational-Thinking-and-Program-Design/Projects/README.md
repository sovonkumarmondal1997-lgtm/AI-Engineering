# Module 01 — Projects

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `01-Computational-Thinking-and-Program-Design/`  
**Directory:** `Projects/`  
**Purpose:** Project navigation, execution instructions, evidence and acceptance handoff.

## 1. Start here

This directory contains the integrated foundational project for Module 01. It combines the eleven technical lessons into one small, bounded computational design task. The goal is to specify an algorithm, represent its state, establish correctness conditions and test cases before coding, then independently trace, verify and explain its behavior.

This is not the Stage 1 portfolio project directory and it is not a software repository. You do not need to build a web application, set up a database or deploy anything. Complete the module lessons first. The minimum acceptable implementation is precise pseudocode with reproducible manual simulation; Python is optional before Module 02.

### Project index

| Order | Project | Purpose | Required medium | Learner status |
|---|---|---|---|---|
| 01 | [Trace and Test a Small Business Rule Algorithm](01-trace-and-test-a-small-business-rule-algorithm.md) | Design and verify a deterministic discount decision from requirements | Paper or plain-text pseudocode and manual traces | Not assessed |

The project brief is the authoritative task specification for this directory. Read its full requirements, test plan and acceptance conditions before starting. This README helps you navigate them; it does not replace the brief or supply a solution.

### Original directory structure

```text
01-Computational-Thinking-and-Program-Design/
└── Projects/
    ├── 01-trace-and-test-a-small-business-rule-algorithm.md
    └── README.md
```

Keep this curriculum structure unchanged. Record your own work in a notebook, a personal evidence document or an approved separate workspace. There is no required `src/`, `tests/`, `data/`, package configuration, or repository README inside a new project folder.

## 2. Prerequisites and readiness

Entry requirements are basic arithmetic (integer addition, subtraction, multiplication, division and comparisons), the Stage 1 overview and all eleven Module 01 technical lessons. Complete the guided examples and independent variations, not merely the reading. The lesson sequence below follows the roadmap's subcategory order rather than sorting by numeric filename.

| Study order | Prerequisite lesson | What you must be able to apply |
|---|---|---|
| 1 | [Algorithms, programs and data](../SC01-Computation-Expressions-and-Control-Basics/01-algorithms-programs-and-data.md) | Describe a finite computational procedure |
| 2 | [Values, expressions, statements and variables](../SC01-Computation-Expressions-and-Control-Basics/02-values-expressions-statements-and-variables.md) | Predict arithmetic and name/value updates |
| 3 | [Input, process and output](../SC01-Computation-Expressions-and-Control-Basics/03-input-process-output.md) | Separate inputs, validation, computation and results |
| 4 | [Sequence, selection, iteration and abstraction](../SC01-Computation-Expressions-and-Control-Basics/04-sequence-selection-iteration-and-abstraction.md) | Choose correct control flow and explain whether iteration is needed |
| 5 | [Problem decomposition](../SC02-Problem-Decomposition-State-and-Program-Modelling/05-problem-decomposition.md) | Identify responsibilities, dependencies and contracts |
| 6 | [Pseudocode, flowcharts and dry runs](../SC02-Problem-Decomposition-State-and-Program-Modelling/07-pseudocode-flowcharts-and-dry-runs.md) | Represent and manually execute decisions |
| 7 | [State and state modelling](../SC02-Problem-Decomposition-State-and-Program-Modelling/08-state-and-state-modelling.md) | Identify initial, intermediate and final state |
| 8 | [Preconditions, postconditions and edge cases](../SC03-Requirements-Correctness-and-Debugging/06-preconditions-postconditions-and-edge-cases.md) | Specify valid domains, success and rejection conditions |
| 9 | [Requirements, constraints and test cases before coding](../SC03-Requirements-Correctness-and-Debugging/09-requirements-constraints-and-test-cases-before-coding.md) | Establish independent expected results before implementation |
| 10 | [Loop invariants and basic correctness reasoning](../SC03-Requirements-Correctness-and-Debugging/10-loop-invariants-and-basic-correctness-reasoning.md) | Explain correctness, exit and termination; apply invariants when a loop is used |
| 11 | [Debugging by tracing and checking assumptions](../SC03-Requirements-Correctness-and-Debugging/11-debugging-by-tracing-and-checking-assumptions.md) | Locate a first divergence, repair its cause and run regressions |

Before proceeding, answer the readiness diagnostic in Section 2.1 of the project brief without copying. If you cannot explain why valid zero differs from rejection, why equality matters at a threshold, or why expected results must be independent, revisit the relevant lesson first. Python syntax proficiency, object-oriented programming and external testing packages are not prerequisites.

## 3. Project contract at a glance

The fictional business policy in the brief uses `DISCOUNT-V1`. The algorithm receives one candidate subtotal represented in integer minor units. Its responsibilities are validation, eligibility, monetary calculation and result production. The algorithm has no external side effects.

| Item | Agreed scope |
|---|---|
| Valid subtotal | Exact integer, 0–1,000,000 inclusive |
| Eligibility threshold | 1,000 minor units, inclusive |
| Discount | 10% of the entire eligible subtotal, rounded down to whole minor units |
| Below threshold | Valid result with zero discount |
| Invalid candidate | Rejection before eligibility or monetary calculation |
| Output fields | Status, discount, payable |
| Status values | `OK`, `INVALID_AMOUNT` |
| Rejected monetary fields | Both present with `NONE` (absent-value marker; `None` in optional Python) |
| Revised policy | `DISCOUNT-V2`: threshold 1,500 minor units, all other rules unchanged |

The 1,000-minor-unit threshold is intentional. Do not substitute the 10,000-paise threshold from earlier lessons. A zero monetary result is not the same as a rejected input. Read Sections 4–6 of the brief for the full requirements, type restrictions, contracts, state model and design expectations.

No full decision table, pseudocode solution, trace solution or answer key is supplied here. Compute your expected outcomes independently.

## 4. Setup and execution instructions

### 4.1 Required setup — paper-first

| Resource | Minimum requirement |
|---|---|
| Workspace | Paper and pencil or local plain-text editor |
| Diagrams | Hand-drawn or readable plain-text flowchart |
| Inputs | Synthetic candidates from the brief plus learner-designed cases |
| Arithmetic | Basic integer arithmetic; a calculator may check a recorded prediction afterward |
| Dependencies | None |
| Network, GPU, database, cloud, API keys | None required |

There is no installation command or executable repository to run for the required pathway. The pseudocode you create is the algorithm to be manually executed. Keep a dated copy of the specification, expected-result table and algorithm version so a reviewer can reproduce your work.

### 4.2 Follow the project brief in this order

| Step | Action | Brief section | Evidence checkpoint |
|---|---|---|---|
| 1 | Read the problem, scope and readiness diagnostic | 1–3 | Explain the goal and prerequisites |
| 2 | Restate the business requirements and define contracts | 4–5 | Record V1 policy, assumptions and rejection rules |
| 3 | Derive independent expected outcomes for the required and additional candidates | 7 Phase A, 8.1–8.2 | Preserve the dated expected-result snapshot before pseudocode |
| 4 | Decompose the problem, model state and design the decision table, pseudocode and flowchart | 6, 7 Phases A–B | Ensure contracts, decisions and paths agree |
| 5 | Rehearse the method using the separate delivery-fee example if needed | 7 Phase C | Do not transfer its threshold or output fields |
| 6 | Manually simulate required cases and establish correctness/termination | 5, 7 Phase D | Preserve labelled paths and intermediate states |
| 7 | Execute all required tests and state checks | 7 Phase E, 8 | Compare independently expected and observed records |
| 8 | Reproduce two defects, identify first divergence, repair and rerun | 9 | Preserve defect and regression evidence |
| 9 | Independently design and verify V2 | 10.1 | Preserve V1 and document changed expectations |
| 10 | Review, submit and defend the work | 11–13 | Provide all evidence, limits and unresolved issues |

Do not treat the table as a replacement for reading the complete brief. The ordering deliberately places independent expectations before the algorithm. The decision table may be drafted during requirements work, but the expected-result snapshot must precede pseudocode and optional executable implementation.

### 4.3 How to run a manual test

1. Choose a case from your frozen expected-result snapshot (or record a new expectation independently before running a new case).
2. Start a fresh evaluation using the candidate value and its type. Identify the policy and pseudocode version.
3. Follow the written pseudocode in order. Record each visited boundary, guard and state update. Follow the corresponding labelled flowchart arrows.
4. Record the actual returned status and both monetary fields. For a rejected input, document that eligibility and arithmetic were not executed.
5. Compare the complete actual record, field types and visited path with your independently established expected record and path.
6. Mark the case passed only if all relevant observations agree. Preserve failures, diagnose the first divergence and rerun after a justified correction.

A calculation of the expected result alone is not a manual execution. The observed column must be blank or marked not run until you actually follow the algorithm. If an expected value is demonstrably wrong under the unchanged policy, preserve the original and explain the correction separately; never rewrite expectations merely to match defective behavior.

### 4.4 Optional Python translation

After completing the paper design and preserving independent expectations, you may translate it to a small local script or pure function. This is optional, including for project acceptance. No packages need to be installed. Use explicit runtime validation rather than relying on assertions for rejection. Record the actual interpreter, file location, command, inputs, outputs and test observations. For example, if you chose a local script named `my_discount.py`, you could run `python --version` and `python my_discount.py` from your own workspace if `python` is your interpreter command. These are illustrative commands, not commands for an existing curriculum script. Use your actual interpreter command and filename instead.

A Python translation does not replace the mandatory paper-first design and trace evidence. If Python is unavailable or the language preview is difficult, complete the manual pathway and revisit translation after the relevant Python and control-flow lessons.

The optional batch extension in Section 10.2 is a separate task. If attempted, establish its state, invariant, progress measure, contract and independent tests. A loop is not required for the core single-subtotal project; explicitly justify that no-loop design. An omitted optional extension is not a failure.

## 5. Verification and evidence expectations

The complete input list and detailed acceptance conditions live in Sections 8 and 12 of the project brief. Use these minimum checkpoints when navigating that work:

| Evidence activity | Minimum expected scope |
|---|---|
| V1 reference test plan | All 22 reference candidates and at least 3 additional independently designed cases |
| Mandatory full traces | 999, 1000, 1001, -1 and one rounding-sensitive case |
| Invalid and boundary tests | Type and range violations, valid zero, threshold equality and rounding boundaries |
| State and repeatability | Eligible then invalid; repeated eligible; invalid then valid zero; unchanged inputs and policy |
| Debugging | Threshold defect and one additional defect; original failure, first divergence, justified repair, unchanged regression expectations |
| V2 variation | Seven specified inputs, original V1 candidates evaluated under V2, at least one distinguishing case, three adjacent threshold traces and an invalid trace; retain V1 |
| Independent defense | Reproduce a selected fresh case and explain decisions without AI |

Your test table must distinguish the expected record, expected path, actual record, actual path, outcome and evidence or mismatch. Use case IDs to link tests to the relevant `FR01`–`FR08` and `NFR01`–`NFR06` requirements. A test that has not been run is not a pass. The count of tests does not establish their quality or your competency.

### Submission index

Use the nine evidence categories from Section 12.1 of the brief. The table below is a navigation checklist, not a new acceptance rubric.

| ID | Evidence to submit | Location in brief |
|---|---|---|
| E01 | Requirements, constraints and assumptions | 4–5 |
| E02 | Independent expected-result snapshot | 7 Phase A, 8 |
| E03 | Responsibility map, contracts, decision table, state model, pseudocode and flowchart | 6–7 |
| E04 | Required manual execution traces | 7 Phase D |
| E05 | Correctness and termination reasoning, invariant if used | 5, 10.2 if applicable |
| E06 | Executed tests, rejection paths, state and repeatability checks | 8 |
| E07 | Defect investigations and regression evidence | 9 |
| E08 | Independent V2 policy variation | 10.1 |
| E09 | Traceability, reproducibility, review, limitations and independent defense | 12 |

Record each evidence item in your own workspace. Use a short index such as `E04 — notebook pages 8–12` rather than copying the project brief into your submission. The reviewer must be able to locate the actual observations and repeat the work using the stated notation, policy version, execution steps and input candidates.

## 6. Review, acceptance and remediation

The project brief's A01–A10 gates are the controlling project-level criteria. All are mandatory; completing optional code or earning a high aggregate score cannot compensate for a failed critical gate.

| Gate | Review focus | Evidence |
|---|---|---|
| A01 | Correct specification | E01 |
| A02 | Independent oracle | E02 |
| A03 | Consistent design | E03 |
| A04 | Required traces | E04 |
| A05 | Correctness and termination | E05 |
| A06 | Verification | E06 |
| A07 | Debugging and regression | E07 |
| A08 | Independent variation | E08 |
| A09 | Independent defense | E09 |
| A10 | Evidence integrity and safety | E09 |

Use the complete wording in Section 12.3 of the brief for decisions. In particular, an incorrect contract, untested critical case, arithmetic on a rejected input, or inability to explain behavior prevents acceptance. Mark incomplete evidence as incomplete, not passed.

If the reviewer discovers a gap, identify the responsible lesson in Section 2 of this README, revisit the concept, record the correction, rerun original and relevant regression cases, and repeat the defense. Preserve the evidence from the failed attempt.

### Project-to-module handoff

The project is necessary but not sufficient for module completion. The roadmap's module exit outcome is: specify an algorithm, state, invariants and cases before code. It calls for the project, independent exercise, explanation and evidence; Python is not required before Module 02. The separate [module completion gate](../completion-gate.md) is responsible for the formal module-level decision and may add assessment requirements consistent with the roadmap. This README neither declares module completion nor replaces that gate.

The completion gate is scheduled after this directory README and is not yet available for direct content comparison. Its intended requirements have been aligned here with the roadmap and existing brief; verify the actual gate against both documents after it is generated and before formal freeze. Do not silently resolve any conflict by weakening a requirement.

## 7. Shared standards, safety and limitations

Use the [shared standards index](../../../00-Shared_Standards_and_Templates/README.md) and the templates applicable to this task:

| Standard | Use |
|---|---|
| [Lesson template](../../../00-Shared_Standards_and_Templates/lesson-template.md) | Prerequisite review and remediation notes |
| [Coding exercise template](../../../00-Shared_Standards_and_Templates/coding-exercise-template.md) | Task contract and independent work |
| [Test plan and edge case template](../../../00-Shared_Standards_and_Templates/test-plan-and-edge-case-template.md) | Independent expected results and actual tests |
| [Code review checklist](../../../00-Shared_Standards_and_Templates/code-review-checklist.md) | Review the design and optional code |
| [Security and data handling checklist](../../../00-Shared_Standards_and_Templates/security-and-data-handling-checklist.md) | Synthetic data and safe local work |
| [Project README template](../../../00-Shared_Standards_and_Templates/project-readme-template.md) | Reproducibility, adapted to the paper-only core |
| [Architecture decision record template](../../../00-Shared_Standards_and_Templates/architecture-decision-record-template.md) | Record consequential decisions proportionately |
| [Completion evidence template](../../../00-Shared_Standards_and_Templates/completion-evidence-template.md) | Assemble actual evidence for review |

Also follow the Stage 1 [AI-assisted coding verification rules](../../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md) and [project acceptance and evidence standard](../../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md). The shared template links identify original tree locations; availability and approved contents are not independently established. Use the brief's lightweight scaffolds for provisional work if needed and disclose missing approved standards.

Use only synthetic candidates, no customer details, credentials or real transactions. Do not use AI to generate the mandatory expected results, design, traces or independent variation before making your own attempt. Subsequent concept review may be permitted by the applicable AI rules; record assistance and independently verify suggestions. The final defense is without AI. Do not substitute author-side verification or an AI-generated test claim for your own observations.

The policy is an educational example, not a production discount service. There is no authentication, concurrency, persistence, network access, deployment or runtime performance benchmark required. Do not make production-readiness claims based on this project.

## 8. Status and navigation

| Item | Current status at document preparation |
|---|---|
| Module technical lessons | Eleven reviewed candidates generated; formal freeze pending |
| Project brief | Reviewed candidate generated; formal freeze pending |
| This project index | Reviewed candidate; template and integration approval pending |
| Learner readiness | Not assessed |
| Learner execution and evidence | Not assessed |
| Project acceptance | Not assessed |
| Module completion gate | Scheduled, not yet generated or verified |

Track learner progress separately from document production. The status above is a snapshot, not a live tracker; update your own evidence record as work is performed. Do not mark learner completion simply because the curriculum files exist.

- [Open the project brief](01-trace-and-test-a-small-business-rule-algorithm.md) to begin after prerequisites.
- [Module overview](../README.md) — scheduled supporting document.
- [Module roadmap](../roadmap-Computational-Thinking-and-Program-Design.md) — scheduled design or preservation review.
- [Practice questions](../practice-questions.md) — scheduled supporting document.
- [Module completion gate](../completion-gate.md) — scheduled supporting document; check before module exit.

The relative links are intended to resolve when these documents are placed in their original curriculum directories. Scheduled targets may not yet exist; do not interpret a navigation link as evidence that its target has been generated, approved or frozen.
