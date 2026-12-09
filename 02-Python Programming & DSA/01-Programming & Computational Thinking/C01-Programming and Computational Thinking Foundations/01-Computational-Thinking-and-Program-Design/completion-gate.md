# Module 01 — Completion Gate: Computational Thinking and Program Design

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `01-Computational-Thinking-and-Program-Design/`  
**Purpose:** Evidence-based module exit assessment and progression decision.  
**Assessment medium:** Paper or plain-text pseudocode and manual execution; Python is optional.  
**Initial learner status:** Not assessed.

## 1. Purpose and exit outcome

**Required module outcome: Specify an algorithm, state, invariants and cases before code.**

This gate determines whether you can independently design, reason about, test, debug and explain a bounded computational procedure. It does not measure time spent studying, number of files read, amount of code produced, or the number of guided examples copied. A completed study schedule is preparation, not proof of competency.

Use the [module README](README.md) for orientation, the [module roadmap](roadmap-Computational-Thinking-and-Program-Design.md) for study order, the [practice questions](practice-questions.md) for consolidation and the [project guide](Projects/README.md) for project execution. The [integrated project brief](Projects/01-trace-and-test-a-small-business-rule-algorithm.md) defines the project acceptance contract. The module gate incorporates that contract without replacing it.

This gate is local to Module 01. A pass is a prerequisite for Module 02, not proof of completion of Stage 1, the category, a portfolio repository, or professional AI engineering readiness. Document approval and learner assessment are separate processes.

## 2. Entry requirements and assessment conditions

### 2.1 Readiness

Before the assessment, complete the Stage 1 overview and study all eleven technical lessons in the original subcategory order. Basic arithmetic, comparisons, units and elementary logical reasoning must be available to you. If a prerequisite is missing, revisit the [overview](../00-Stage-1-Overview/README.md) and its [prerequisite and learning sequence](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/prerequisite-and-learning-sequence.md).

Prepare the project evidence and your own lesson evidence. The module project may be completed in precise pseudocode with manual execution traces. A Python translation may help, but cannot substitute for the ability to predict and explain behavior. There is no required interpreter installation, package manager, cloud account, GPU, database, network call or deployment for the gate.

### 2.2 Permitted aids and independence

| Assessment phase | Permitted aids | Conditions |
|---|---|---|
| Revision and guided practice | Lessons, notes, calculator and permitted AI assistance | Attempt each problem before seeking help; record and independently verify assistance. |
| Integrated project | Project specification, relevant lessons and shared templates | Independently derive expected outcomes, design and variation; follow the project's no-copy and AI verification rules. |
| Independent module exercise and theory assessment | Problem statements, blank paper or editor, basic calculator if needed | No worked answers, solution notes, AI, autocomplete generating logic, or another person's solution. |
| Manual execution and debugging | Your own frozen prediction and design, supplied faulty procedure | Record what you actually trace. Do not erase a failure. |
| Optional executable translation | Local Python interpreter, your own design and previously approved basic syntax reference | Capture version, command and actual output; no AI-generated implementation during independent assessment. |
| Final technical defense | Problem statement and your own reasoning; reviewer-selected fresh input | No AI or supplied solution. Explain and reproduce behavior rather than reciting prepared answers. |

No stopwatch or minimum study-hour requirement determines success. Record assessment dates, versions and permitted aids. Accessibility accommodations can change the presentation medium or allow breaks, but must preserve independent reasoning and evidence requirements. A reviewer may clarify an ambiguous prompt before predictions are recorded, without supplying algorithmic decisions or expected answers.

### 2.3 Safety and evidence integrity

Use synthetic data, a disposable local workspace and no credentials, private customer records or real transactions. Avoid unbounded loops: diagnose a missing progress step on paper. Never use `assert` as the sole required validation at an untrusted input boundary. Do not claim code ran if you only simulated it. Never present an author's verification run, an AI-generated answer or another learner's trace as your own evidence.

Review the [AI-assisted coding verification rules](../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md), [project acceptance and evidence standard](../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md) and [stage completion gates](../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md). If an approved dependency is unavailable, record it; do not invent its contents or claim compliance.

## 3. Required theory and practical competency matrix

For each row, give an explanation in your own words, an independent example or trace, expected and observed results for a normal and relevant boundary or negative case, and a new variation where applicable. Where a row is conceptual, demonstrate it using a concrete algorithm rather than requiring artificial invalid cases. The evidence can be gathered across the project and independent assessment, but the reviewer must be able to locate each competency explicitly.

| ID | Competency and owning lesson | Required demonstration | Observable pass condition |
|---|---|---|---|
| C01 | [Algorithms, programs and data](SC01-Computation-Expressions-and-Control-Basics/01-algorithms-programs-and-data.md) | Explain the distinction; design two finite instruction sequences for a small problem. | Both sequences meet the same specified output for the selected inputs; data, algorithm and implementation are distinguished. |
| C02 | [Values, expressions, statements and variables](SC01-Computation-Expressions-and-Control-Basics/02-values-expressions-statements-and-variables.md) | Label expressions and assignments; trace name bindings after a value changes. | Each value is correct at its observed boundary; reassignment is not mistaken for automatic recomputation. |
| C03 | [Input, process and output](SC01-Computation-Expressions-and-Control-Basics/03-input-process-output.md) | Specify a small calculation with units and valid/invalid input behavior. | Inputs, operations and outputs agree; zero, missing input and rejection are distinguishable. |
| C04 | [Sequence, selection, iteration and abstraction](SC01-Computation-Expressions-and-Control-Basics/04-sequence-selection-iteration-and-abstraction.md) | Choose appropriate control structures and extract a named calculation with a contract. | Execution order, equality branch, repeated processing and stopping condition are correct; abstraction has explicit inputs and outputs. |
| C05 | [Problem decomposition](SC02-Problem-Decomposition-State-and-Program-Modelling/05-problem-decomposition.md) | Separate validation, calculation and presentation; state the dependencies and contracts. | No dependent calculation occurs before validation; compatible outputs and inputs compose into the required behavior. |
| C06 | [Pseudocode, flowcharts and dry runs](SC02-Problem-Decomposition-State-and-Program-Modelling/07-pseudocode-flowcharts-and-dry-runs.md) | Write complete pseudocode, labelled decision paths and manual traces. | Representations agree on the normal, boundary and rejection paths and terminate as specified. |
| C07 | [State and state modelling](SC02-Problem-Decomposition-State-and-Program-Modelling/08-state-and-state-modelling.md) | Define initial state, permitted events, guards and next states; trace a rejected transition. | Accepted events update the correct state; a rejected event leaves the prior valid state unchanged when required. |
| C08 | [Preconditions, postconditions and edge cases](SC03-Requirements-Correctness-and-Debugging/06-preconditions-postconditions-and-edge-cases.md) | Identify caller obligations and promised outcomes; distinguish valid zero and invalid input. | Contracts are explicit, both endpoints are handled correctly, and required rejection is enforced before calculation. |
| C09 | [Requirements, constraints and test cases before coding](SC03-Requirements-Correctness-and-Debugging/09-requirements-constraints-and-test-cases-before-coding.md) | Clarify a rule, write identified requirements and independent expected outcomes before designing the solution. | Test expectations follow the specification, cover critical behavior and remain independent of implementation. |
| C10 | [Loop invariants and basic correctness reasoning](SC03-Requirements-Correctness-and-Debugging/10-loop-invariants-and-basic-correctness-reasoning.md) | State a meaningful prefix invariant, show initialization, preservation, exit and a decreasing nonnegative measure. | Reasoning applies to an arbitrary permitted iteration, including empty input; the measure establishes termination and exit implies the postcondition. |
| C11 | [Debugging by tracing and checking assumptions](SC03-Requirements-Correctness-and-Debugging/11-debugging-by-tracing-and-checking-assumptions.md) | Reproduce a defect, find the first divergence, justify a repair and run regression cases. | The cause is established by evidence; the corrected procedure meets unchanged expected results, including cases not exposing the original defect. |

All eleven competencies are mandatory. A single demonstration may establish multiple competencies if its evidence explicitly supports each. Python syntax is not separately graded here; equivalent unambiguous pseudocode earns the same recognition.

## 4. Independent theory and reasoning assessment

Answer the following prompts in your own words without consulting worked solutions. Draw or trace where requested. These are exit tasks, not the entire practice bank. Record each answer against its ID and identify the evidence. The reviewer assesses conceptual accuracy, not memorized wording.

| Task | Prompt | Competency |
|---|---|---|
| T01 | Give a new example of a computational problem, its data, an algorithm and a possible program. Explain how the four differ. | C01 |
| T02 | Trace `a ← 4; b ← a + 3; a ← 10; c ← b + a`. Record the bindings after each statement and explain whether b changes when a changes. | C02 |
| T03 | Design an IPO contract for converting a nonnegative duration in seconds to whole minutes and leftover seconds. Identify a legitimate zero and a rejected input. | C03, C08 |
| T04 | Explain when a decision, loop or named operation is appropriate. Give a new example where a loop would be unnecessary and explain why abstraction is not itself a control-flow statement. | C04 |
| T05 | Describe how an output formatter could change while a calculator stays unchanged. Identify its input contract and a failure caused by exchanging two result fields. | C05 |
| T06 | Sketch a flowchart for a two-branch rule with a separate invalid-input path. Explain what each outgoing arrow means and how to prove a trace agrees with the chart. | C06 |
| T07 | Start with three available units in a synthetic inventory; process a sale of one, then a request for three. Define the guard and explain the state after each request. | C07 |
| T08 | Explain the difference between a precondition and a postcondition. Give a normal, endpoint and invalid input for a bounded integer calculation; explain why an assertion is not a security boundary. | C08 |
| T09 | Given the request 'apply a fee to large orders', identify at least four unresolved requirements and explain how you would write expected values before designing the algorithm. | C09 |
| T10 | For a loop counting qualifying records, distinguish its invariant from the progress measure. Explain why sample runs do not prove preservation for arbitrary iterations. | C10 |
| T11 | Give a situation where a defective algorithm produces the expected final number. Explain how to locate the first divergence, check an assumption and preserve a regression oracle. | C11 |

Pass each task by demonstrating the mapped mechanism accurately and supplying the requested concrete reasoning. If a misconception is found, mark the owning competency for remediation, even if another task was answered well. Exact solutions are intentionally not supplied here.

## 5. Integrated project acceptance

Complete the [project brief](Projects/01-trace-and-test-a-small-business-rule-algorithm.md) using its own policy, **DISCOUNT-V1**, not the earlier lesson's threshold. V1 accepts exact integer subtotals from 0 to 1,000,000 minor units, applies a 10% discount to the entire qualifying subtotal at or above 1,000, rounds down to whole minor units and returns status, discount and payable. Invalid input is rejected before calculation. V2 changes the threshold to 1,500 with the remaining rules preserved. These are synthetic project rules, not real commercial policy.

Submit all 22 original reference cases and at least three independently designed cases with expected results established before pseudocode. The required manual traces include 999, 1000, 1001, -1 and a rounding-sensitive input. Complete the specified two defect investigations and independent V2 variation, retaining V1 evidence. The core single-input algorithm does not require a loop; explain why. If you use a loop, establish its invariant and progress. The independent module exercise below requires a loop regardless of the project's implementation choice.

### 5.1 Project evidence categories

| Evidence ID | Required content |
|---|---|
| E01 | Versioned requirements, constraints, assumptions and policy |
| E02 | Independent expectation snapshot for 22 reference and at least 3 additional cases |
| E03 | Decomposition, contracts, decision table, state model, pseudocode and labelled flowchart |
| E04 | Mandatory manual traces including a rounding-sensitive case |
| E05 | Preconditions, postconditions, complete branch argument, termination and invariant if applicable |
| E06 | Actual test observations, repeatability, state preservation and rejection-path checks |
| E07 | Two defect investigations, first divergence, repair and unchanged regressions |
| E08 | Independent V2 expectations, design, trace and verification |
| E09 | Traceability, reproducibility, safety, review, limitations and independent defense |

### 5.2 Project acceptance criteria

The brief remains authoritative. These references are the gate's required project review, not alternative or reduced criteria.

| ID | Required condition | Evidence |
|---|---|---|
| A01 | Correct V1 specification including inclusive threshold, rate, basis, rounding, bounds and rejection | E01 |
| A02 | All 22 reference expectations and at least 3 independent cases prepared before design | E02 |
| A03 | Decision table, decomposition, contracts, state, complete pseudocode and flowchart agree | E03 |
| A04 | Four roadmap-mandated inputs and one rounding-sensitive input traced; no calculation on rejection | E04 |
| A05 | Correct branch reasoning, postconditions and termination; invariant and progress if a loop is used | E05 |
| A06 | Required and independent cases pass, including repeatability and state checks | E06 |
| A07 | Two defects reproduced and repaired; unchanged regression expectations verified | E07 |
| A08 | Independent V2 variation verified with V1 evidence retained | E08 |
| A09 | Selected case reproduced and design, limits and mistakes explained without AI | E09 |
| A10 | Authentic evidence, synthetic data, safety and disclosed unresolved issues | E09 |

Every criterion must pass. A project pass is necessary but does not replace the independent module exercise or the final defense. Do not award a project pass based on a code file alone.

## 6. Independent applied assessment — bounded quality summary

This task transfers the module's reasoning to a small synthetic data-processing problem. It is a new assessment contract, not a modification of the integrated discount project. No complete algorithm, expected outputs or answer key are provided to the learner.

### 6.1 Requirements

A local quality-screening procedure receives an ordered list of measurement candidates. Each measurement is a count, not a real sensor value. Produce a summary of the measurements that satisfy a threshold.

| ID | Requirement |
|---|---|
| Q01 | Accept an ordered list containing 0 through 8 elements inclusive. Reject any other input container or excessive length. |
| Q02 | Each element must be an exact integer from 0 through 100 inclusive; reject Boolean, text, fractional and missing values. |
| Q03 | Validate the entire list before aggregation. Reject the whole request if any item is invalid; no partial successful summary may be returned. |
| Q04 | A measurement qualifies if it is at least 60. Count qualifying items and calculate their exact integer sum. |
| Q05 | Return `(OK, count, total)` on success. Return `(INVALID_LIST, None, None)` for Q01 failure or `(INVALID_ITEM, None, None)` for Q02 failure. List validity is checked first. `None` denotes no numeric result, not zero. |
| Q06 | Empty input is valid. The input list is unchanged; the summary depends only on the current input, not previous calls. |
| Q07 | Use a finite repetition for aggregation and explicitly model progress. Use no external resources, random choices or side effects. |

### 6.2 Required artifacts and execution order

1. Restate Q01–Q07; identify inputs, outputs, units, constraints, assumptions, preconditions and success/rejection postconditions. Separate validation from aggregation and presentation.
2. Before pseudocode, record independently calculated expected outputs for every case below plus at least two novel cases of your choice. Record the task version and prediction date. The reviewer may require an additional unseen case after your design is complete.
3. Design a responsibility map, one-line contracts, a decision table with validation precedence, a state model and a labelled flowchart. Write complete pseudocode with initialization, guard, update and exit. Show a separate validation phase so invalid inputs cannot enter aggregation.
4. Manually execute the actual pseudocode for every required case. For I01, I04, I06 and I08 provide full boundary traces, including the initial and final guard observations for accepted inputs. For rejected input show the rejection point and explicitly mark aggregation not executed. For I14 trace the relevant validation boundary and the complete result; a concise repeated-row representation is acceptable if every step is reproducible.
5. Prove basic correctness: give a count and sum invariant for the processed prefix, bounds on the processed index, initialization, preservation (qualifying and nonqualifying branches), exit and termination. Also explain why validation terminates and why a failed validation cannot produce a successful partial result. If using another equivalent design, explain its own state and progress measure.
6. Compare every observed result to the independent expectation. Verify input preservation and repeatability by executing a valid request, a rejected request and the original valid request again. Show that invalid input does not reuse a stale success. Record mismatch, cause, correction and regression evidence.
7. Optionally translate your verified design into Python. A paper execution remains sufficient. If translated, compare executable observations with the same predictions and manual traces, not with new implementation-derived expectations.

### 6.3 Required test inputs (expectations to be completed independently)

`[]` represents an empty list, quoted values represent text, and `None` represents a missing value. In I13 `(60, 70)` is a tuple rather than a list. These notations do not require Python knowledge. In paper assessment, describe invalid values using their specified types.

| Case | Input | Coverage intent | Expected output (learner) |
|---|---|---|---|
| I01 | `[]` | Empty input, zero iterations | |
| I02 | `[59]` | Just below threshold | |
| I03 | `[60]` | Exact threshold | |
| I04 | `[59, 60, 61]` | Mixed decisions and both boundaries | |
| I05 | `[0, 100]` | Element endpoints | |
| I06 | `[80, 0, 60, 100]` | Mixed qualifying and nonqualifying | |
| I07 | `[0, 0]` | Valid zeros | |
| I08 | `[60, -1]` | Invalid item after a valid candidate | |
| I09 | `[101]` | Above allowed item range | |
| I10 | `[True]` | Boolean item, not exact integer | |
| I11 | `["60"]` | Text item | |
| I12 | `[60.5]` | Fractional item | |
| I13 | `(60, 70)` | Wrong container | |
| I14 | `[100, 100, 100, 100, 100, 100, 100, 100]` | Maximum valid length and total | |
| I15 | `[60, 60, 60, 60, 60, 60, 60, 60, -1]` | Excessive length and invalid item; precedence | |
| I16 | `[None]` | Missing item | |
| I17 | `None` | Missing list | |

Keep the expected column in a dated working copy or notebook; do not modify this curriculum specification. Record a separate observed-result table after execution. The case IDs are stable across repair attempts.

### 6.4 Independent debugging challenge

Assume validation has already accepted the complete input. Investigate this intentionally defective aggregation procedure. Array indices begin at zero. `LENGTH` counts items. `←` means assignment.

```text
n ← LENGTH(items)
k ← 0
count ← 0
total ← 0
WHILE k < n:
    IF items[k] >= 60:
        count ← count + 1
        total ← items[k]
    END IF
    k ← k + 1
END WHILE
RETURN (OK, count, total)
```

- Predict the specified output for `[60, 70, 20]` before tracing the faulty procedure.
- Trace its actual state at each loop boundary. Identify the earliest state violating the intended aggregation invariant, the symptom and the cause. Explain why one qualifying value might conceal the defect.
- Make a minimal coherent correction. Record the original and repaired pseudocode separately. Re-execute the original failure, empty input, one qualifying item, an all-nonqualifying list and the mixed cases I04 and I06. Use unchanged expectations. Invalid cases still belong to the full validation workflow; do not feed them to this internal aggregation-only fragment.
- Explain whether the faulty procedure terminates and why termination alone does not establish correctness.

The reviewer checks whether you can distinguish a computational defect from an invalid input and whether your repair fixes the established cause. Do not ask for or reveal a full solution during assessment.

### 6.5 Fresh independent policy variation

After the original task passes, the reviewer changes the qualifying threshold to 75, leaving Q01–Q03 and Q05–Q07 unchanged. Identify the precise Q04 change; version the new requirement and prepare new expectations before modifying pseudocode. Cover 74, 75 and 76 in separate single-item cases, a mixed list with both values qualifying only under the original policy and values qualifying under both policies, an empty list and an invalid-item case. Explain which invariant predicate changes and which progress measure does not. Trace the mixed and invalid cases. Execute all six or more variation cases and retain original evidence. The reviewer may supply another unseen valid or invalid case for the defense; do not reuse a memorized trace.

## 7. Program correctness, testing and evidence standards

### 7.1 Correctness obligations

The reviewer must inspect behavior at the specified state boundaries, not merely a final numeric value. For a non-looping algorithm, justify coverage of all branches, preconditions established before dependent operations, promised outputs and finite execution. For repetition, the invariant must be strong enough to imply the required result on exit, and the progress measure must be a nonnegative integer strictly decreasing while the guard is true. An invariant observed in a few examples is useful evidence, but not a proof of arbitrary-step preservation. The proof argument must use the actual update rules.

Input rejection and zero are different outcomes. A correct-looking number after an invalid input is not a valid pass. A skipped item may leave a sum unchanged for special inputs; trace visited indices and updates. Check full result contracts including status, units and types where applicable. Do not assume a Python comparison alone distinguishes Boolean and integer types.

### 7.2 Required test evidence format

| Field | What to record |
|---|---|
| Case ID and requirement version | Stable identifiers and exact specification |
| Input and initial state | Values, types, units and any state assumptions |
| Expected output and state | Independently derived before design/execution |
| Observed output and state | Actual manual or executable observations |
| Execution medium and evidence location | Trace page, file, version or reproducible command |
| Result | PASS, FAIL or NOT RUN; justify comparisons |
| Defect and correction reference | Evidence of mismatch, cause, repair and regression |

A test passes only when all required observations match its independent expectation. Do not mark a prediction as an observation. A deliberately faulty execution is successful as a debugging experiment if it reproduces the predicted failure; the faulty implementation itself still fails the intended contract.

### 7.3 Critical cases that cannot be waived

For the integrated project: threshold equality and adjacent inputs, negative rejection, rounding, valid zero, maximum input, and revised-policy equality; include the rejection-before-calculation path and regression tests required by the brief. For the independent exercise: empty input, below/at/above threshold, both item bounds and their violations, maximum length, wrong type/container, missing item and invalid list, length-versus-item precedence, rejection after a valid candidate, repeatability, state preservation, and the debugging regression. The assessment includes all specified cases; this critical subset emphasizes that no omission of a decisive case may be compensated by other results.

If an unexpected output reveals that a requirement is ambiguous, stop and clarify the specification with the reviewer. Only a justified requirement or independently established oracle correction permits changing expectations. Preserve the original snapshot, record who authorized the clarification, and rerun affected tests. Do not revise expected results just to match a bug.

## 8. Mandatory module gate and decision rules

Use the following criteria as a competency gate, not a weighted score. The M01–M09 IDs below identify module assessment criteria, not roadmap module numbers or project gates.

| Gate | Mandatory condition | Minimum evidence |
|---|---|---|
| M01 | All eleven lesson competencies demonstrated and explained | C01–C11 mapping and T01–T11 reviewed responses |
| M02 | Integrated project accepted under all ten project criteria | E01–E09 and verified A01–A10 |
| M03 | Independent task specified before coding; representations and state model agree | Q01–Q07 traceability, contracts, decision table, flowchart, pseudocode |
| M04 | Independent expected-result snapshot and execution traces are correct and complete | I01–I17 plus two novel cases, required full traces and actual comparisons |
| M05 | Correctness and termination justified for project and independent loop | Branch argument; meaningful invariant, initialization, preservation, exit and progress |
| M06 | Critical cases, rejection paths and repeatability tested and passed | Complete test results; state and input preservation; no stale or partial success |
| M07 | Debugging and regression completed independently | Original defect trace, first divergence, repair, unchanged regression results |
| M08 | Independent policy variation and fresh technical defense passed | Versioned variation, expectations, design, observations, explanation and reviewer notes |
| M09 | Evidence is authentic, safe, reproducible and reviewable | Evidence index, assessment conditions, assistance record, unresolved items and reviewer decision |

### 8.1 Status semantics and progression

| Status | Meaning |
|---|---|
| NOT ASSESSED | No verified attempt is recorded. |
| INCOMPLETE | An attempt exists, but required evidence or a dependency is missing or not reviewed. |
| NEEDS REMEDIATION | Reviewed evidence reveals a failed mandatory criterion. |
| PASS | Every mandatory criterion is supported by verified evidence and no blocker remains. |

Decision procedure: assess each criterion as PASS, FAIL or NOT REVIEWED. If any is FAIL, the module is NEEDS REMEDIATION. If none fails but any is NOT REVIEWED, it is INCOMPLETE once assessment has begun (NOT ASSESSED before an attempt). If all pass but a required approved dependency or formal review decision is missing, it is INCOMPLETE. Only after every criterion is verified and all applicable progression prerequisites are satisfied may the reviewer record PASS. There is no compensation through an average score, number of cases passed or optional Python work.

An incorrect contract, an untested critical case, or inability to explain behavior after a reviewed attempt is an explicit failure condition. Missing evidence without a reviewed attempt remains incomplete/not assessed; neither is a pass. Fabricated evidence or prohibited assistance invalidates affected evidence and requires a fresh independent attempt. Record any safety issue and correct it before progression.

### 8.2 Mandatory versus optional

Mandatory: conceptual reasoning, independent pseudocode, diagrams, state model, manual execution, test expectations and observations, correctness and termination arguments, project acceptance, debugging, independent variation, technical defense, and verified evidence. Optional: Python translation, additional practice, a calculator, diagram-rendering tools and the project batch extension. An invariant is required for any submitted loop and the independent loop assessment; it is not required for a genuinely loop-free project design. No production deployment, advanced formal verification language or external testing framework is required.

## 9. Reviewer protocol and final technical defense

The reviewer can be a mentor or another competent assessor. Self-review is useful preparation but must be recorded as such; do not claim an independent reviewer signed off when none did. Confirm the permitted aids, task version and identity of the submitted attempt. Inspect representative expected-result derivations and all critical case outcomes, then compare diagrams, pseudocode and traces. Check that the independent solution does not rely on copied answers, that each claimed observation is supported, and that failure-path evidence is present.

Ask the learner to respond without AI or supplied answers:

- Explain the difference between an algorithm and a program, and why pseudocode is sufficient at this stage.
- Select an unseen input under the quality-summary contract. Require a predicted complete output and state trace before execution, including validation and termination.
- Ask why a threshold equality matters, why a rejected input cannot be treated as zero, and why an invariant plus a decreasing measure is needed for the independent loop.
- Ask for a counterexample that would expose a faulty update or boundary guard. Ask the learner to locate the first divergence and explain the regression strategy.
- Request a small change to the policy or input constraint; require a new independent expected value, identify impacted requirements and explain how prior tests would be preserved or versioned.

If a defense is incomplete or reveals reliance on memorized answers, record the specific competency gap. Reassessment must use a fresh equivalent case, not the exact answer already revealed. Reviewer feedback may explain mistakes after the attempt is recorded. Do not use trick questions about unintroduced Python syntax.

## 10. Learning-gap identification and targeted remediation

| Observed failure | Owning competency | Required revision and new demonstration |
|---|---|---|
| Cannot distinguish program from algorithm | C01 | Revisit finite instructions; design a fresh procedure and explain data and implementation. |
| Incorrect assignment or stale value | C02 | Reconstruct name bindings line by line; trace a different sequence. |
| Mixed units or rejection confused with zero | C03, C08 | Rewrite IPO and contracts; test units, legitimate zero and malformed input. |
| Incorrect branch, missing stop or inappropriate abstraction | C04 | Redraw the control flow; test equality, no repetition and exit behavior. |
| Components do not compose correctly | C05 | Revisit responsibility contracts and dependency order; trace a repaired composition. |
| Diagram and pseudocode disagree | C06 | Align decisions, paths and outputs; manually execute a fresh normal and rejected case. |
| Rejected event modifies valid state | C07 | Define permitted transitions and rejected-state contract; replay a new event sequence. |
| Incorrect contract or boundary | C08 | State caller and implementation obligations; test both endpoints and neighbors. |
| Expected values copied from code or critical case omitted | C09 | Rebuild independent expectations from requirements; preserve original evidence and add missing cases. |
| Invariant too weak, exit unjustified or progress missing | C10 | Revisit prefix reasoning, initialization, arbitrary-step preservation, false guard and decreasing bound; solve a different aggregation loop on paper. |
| Random edits or unverified repair | C11 | Reproduce the failure, compare traces, identify first divergence and rerun unchanged regressions. |
| Project gate not satisfied | M02 / A01–A10 | Revisit the specific project requirement and owning lesson; submit repaired evidence and regressions. |
| Unable to defend unseen variation or unreliable evidence | M08, M09 | Review the underlying gaps, then complete an independently selected fresh variant under required assessment conditions. |

### 10.1 Reassessment procedure

1. Preserve the failed attempt, expected results and actual observations; give the gap a unique ID and link it to the failed gate.
2. Identify the owning lesson and concrete missing skill. Revise that skill, not the entire module by default.
3. Prepare a fresh targeted exercise with independently derived expectations before design. Record the new task version and any permitted assistance.
4. Correct the original issue and rerun the original failure and all relevant regression cases. Recheck other criteria affected by the change; do not assume previous passes remain valid automatically.
5. Complete a fresh independent exercise or defense for the affected competency. Keep original and new evidence separate.
6. Ask the reviewer to reevaluate the failed and affected criteria; record status and rationale. Progress only after every mandatory condition is verified.

## 11. Submission and completion evidence record

Use the [completion evidence template](../../00-Shared_Standards_and_Templates/completion-evidence-template.md), [test plan and edge case template](../../00-Shared_Standards_and_Templates/test-plan-and-edge-case-template.md), [coding exercise template](../../00-Shared_Standards_and_Templates/coding-exercise-template.md), [code review checklist](../../00-Shared_Standards_and_Templates/code-review-checklist.md) and [security and data handling checklist](../../00-Shared_Standards_and_Templates/security-and-data-handling-checklist.md) as applicable. Follow the approved versions when available. The following local record defines evidence required for this module; it does not assert template approval. Keep work in your notebook or learning workspace rather than modifying the original curriculum tree.

| Record field | Learner/reviewer entry |
|---|---|
| Attempt ID, date and policy versions | |
| Learner identifier and reviewer (or self-review) | |
| Medium, tools, interpreter version if used | |
| Allowed aids and assistance disclosure | |
| Lesson C01–C11 and theory T01–T11 evidence index | |
| Project E01–E09 evidence and A01–A10 decisions | |
| Independent Q01–Q07 design and prediction snapshot | |
| I01–I17 and additional case observations | |
| Correctness and termination argument | |
| Debugging, regression and variation evidence | |
| Fresh technical defense notes | |
| Gaps, blockers and remediation references | |
| Required standards and dependency status | |
| Reviewer decision and date | |

### 11.1 Gate decision worksheet

| Module criterion | Evidence reference | Assessment result | Reviewer observation / next action |
|---|---|---|---|
| M01 | | NOT REVIEWED | |
| M02 | | NOT REVIEWED | |
| M03 | | NOT REVIEWED | |
| M04 | | NOT REVIEWED | |
| M05 | | NOT REVIEWED | |
| M06 | | NOT REVIEWED | |
| M07 | | NOT REVIEWED | |
| M08 | | NOT REVIEWED | |
| M09 | | NOT REVIEWED | |

### 11.2 Gap record (copy for each gap)

| Gap ID | Failed criterion and owning lesson | Original evidence | Revision task | Retest evidence | Status |
|---|---|---|---|---|---|
| | | | | | |

The initial state of this document is NOT ASSESSED. No prefilled pass is provided. If no independent reviewer is available, retain the self-assessment evidence and mark formal review pending. A self-assessed pass claim does not establish formal approval. The curriculum's document freeze is recorded separately from this learner decision.

## 12. Module progression and downstream handoff

When the gate is passed, record the decision using the [progress tracker](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md) and proceed to [Module 02 — Python Core Language and Data Types](../02-Python-Core-Language-and-Data-Types/README.md), starting with [Python files, interpreter, REPL and indentation](../02-Python-Core-Language-and-Data-Types/SC01-Interpreter-Syntax-Variables-and-Console-IO/01-python-files-interpreter-repl-and-indentation.md). Transfer the existing expression, IPO and contract reasoning into actual Python syntax. Revisit the Module 01 handwritten algorithms in Modules 02–03 and formalize Python loop reasoning after Module 03. Continue to distinguish reasoning, executed observations and independent verification.

If the gate is not passed, use the gap table and reassessment procedure. Do not advance simply because all module documents have been generated or a suggested number of study hours has elapsed. Read the [stage completion gates](../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md) for wider stage requirements; this file does not replace those requirements.

At preparation time, `practice-questions.md` and the module roadmap are scheduled for subsequent generation or preservation review. Their navigation paths are intentional; check actual availability before relying on them. The gate's independent tasks are fully specified here. Approved shared templates and complete curriculum integration must still be verified before declaring document freeze. No learner results are implied by document preparation.
