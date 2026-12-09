# Module 03 — Control Flow and Iteration: Completion Gate

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C01-Programming and Computational Thinking Foundations  
**Module:** 03-Control-Flow-and-Iteration  
**Exit competency:** Implement conditions and bounded loops with traceable state.  
**Learning baseline:** Python 3.12; record the actual compatible interpreter used.  
**Initial learner status:** Not assessed.

## 1. Purpose and authority

This is an exit assessment, not a calendar-based checklist. The purpose is to demonstrate that you can independently turn a small, explicit problem contract into correct control flow, predict and explain its state, implement it, test it and repair faults. The skills support trustworthy data preprocessing, business-rule software and later AI workflows. They do not by themselves establish production readiness, fraud-detection ability or advanced algorithmic expertise.

Use the [module README](README.md) for the study sequence and the [project directory README](Projects/README.md) for project navigation. The [Transaction Classifier and Summary brief](Projects/01-transaction-classifier-and-summary.md) defines the authoritative local project contract, acceptance tests, independent tasks and project-level rubric. This gate combines those existing requirements with module-level competency assessment; it does not revise the project contract.

The rubric and additional transfer assessment below are local module assessment arrangements. Apply the actual approved stage completion and evidence standards as well. If they are unavailable, retain provisional evidence and do not claim formal progression authorization. Reading nine lessons, watching a demonstration, copying reference code, spending a certain number of hours or passing somebody else's tests is not sufficient evidence of your mastery.

### 1.1 Readiness before assessment

- Verify Module 01 skills: problem decomposition, decision tables, pseudocode, preconditions, postconditions, state models and test design.
- Verify Module 02 skills: script execution, values, exact built-in types, operators, truthiness, strings, lists, tuples, dictionaries, sets, membership, object references and basic input/output.
- Study all nine Module 03 lessons in order; complete their guided checks and applicable independent exercises and local mastery checks. This gate does not waive lesson-specific requirements (including File 02's knowledge-question minimum and mandatory questions or File 09's fault-detection requirements).
- Complete the project from requirements, including its mandatory Tasks A, B and C. Preserve the reference and baseline tests.
- Obtain the approved stage prerequisites and standards. Where evidence is missing, record the dependency and distinguish practice from formal assessment.

If a prerequisite is not demonstrable, return to the owning module before attempting the dependent assessment. Do not require advanced function design, classes, external APIs, files or formal testing frameworks to compensate for a foundational weakness.

## 2. Assessment conditions and evidence workflow

### 2.1 Environment and independent work

Use a trusted local interpreter, editor and terminal in a learner-owned scratch directory. No external dependency, network access, live financial data, GPU or paid service is required. Record `python --version` and the interpreter command you use; `python3` or `py -3` may be appropriate. Use one interpreter consistently. Run the project tests in normal, non-optimized mode (not `-O` or `-OO`, which can remove assertions). Do not substitute disabled checks for a pass. Use ordinary conditions for input validation.

The assessment is open-specification: you may consult the stated problem contract, visible acceptance tests, and basic official language documentation. During independent implementation, tracing, fault recovery and defense, close the worked solutions and AI assistants; do not request generated code, predicted answers, debug fixes or defense scripts. A reviewer may present a new fixture or clarify a requirement without providing the answer. Log any assistance. If you needed a solution or substantive hint, classify that attempt as assisted, study it and repeat with a fresh case independently. Do not infer competence from a polished explanation prepared by AI.

Study and guided practice may include AI review after a genuine first attempt. Inspect each proposed change, retain the original contract and tests, check for deleted assertions or mocked-away behavior, and verify claims by executing the unchanged tests. Such assisted work is useful practice but not independent assessment evidence. Do not submit private data, credentials or proprietary code. If an independent human reviewer is unavailable, label your evaluation self-assessed; record any required reviewer approval as pending.

### 2.2 Assessment sequence

| Phase | Activity | Required output |
|---|---|---|
| 1 | Review prerequisites and nine local lesson checks | Evidence index and unresolved gaps |
| 2 | Explain mechanisms and predict fresh traces before execution | Written explanations, predictions and observed comparisons |
| 3 | Complete project and original acceptance suite | Learner implementation, full test log and exact report |
| 4 | Complete project Tasks A–C and the transfer assessment | Independent source, fresh expected results, tests and proof |
| 5 | Debug a meaningful defect and restore the baseline | Before/failure/after record; unchanged-suite rerun |
| 6 | Review correctness, safety and complexity; defend decisions | Review checklist, explanation and limitations |
| 7 | Evaluate every mandatory competency, remediate gaps, reassess | Gate decision and evidence-linked progression record |

Do not mark evidence as observed until you actually execute or independently demonstrate it. Write expected results before the run. If your prediction is wrong, preserve it, explain the discrepancy and make a new prediction on a different fixture. Correctness is not measured by your ability to edit the expected output to match an implementation.

## 3. Required theoretical and practical competencies

Use the table to select the owning lesson when a competency fails. Each row requires a correct explanation in your own words, a fresh trace or runnable demonstration, and a normal and relevant negative/boundary case. The specific evidence examples are assessment prompts, not solved questions. Preserve the more detailed lesson-local checks; this table is an integrated exit map.

| ID / lesson | Mechanism to explain | Independent demonstration and critical checks |
|---|---|---|
| C01 — [01 Conditionals, guards and Boolean logic](SC01-Conditionals-Boolean-Logic-and-Expressions/01-conditionals-guards-and-boolean-logic.md) | Truth values, comparisons, guards, mutually exclusive `if/elif/else` versus independent `if` statements; branch priority | Design a fresh three-band rule with an invalid path; predict below/at/above a threshold; distinguish zero from missing and detect incorrect branch order. |
| C02 — [02 Short-circuiting and conditional expressions](SC01-Conditionals-Boolean-Logic-and-Expressions/02-short-circuiting-chained-comparisons-and-conditional-expressions.md) | `and` and `or` select operands; `not` produces a Boolean; evaluation order, chained comparisons and conditional selection | Predict selected object/type and skipped evaluations; guard an invalid operation, preserve valid falsy data, test endpoints and demonstrate equivalent ordinary branching. |
| C03 — [03 For and while loops](SC02-Loops-Iteration-Tools-and-Collection-Predicates/03-for-while-loops-and-loop-control.md) | Iterable traversal, exhaustion, conditions, initialization, counters and accumulators | Implement a finite scan in `for` and `while`; trace initial and final state; check zero iterations and immediate termination; demonstrate bounded processing even when some items are invalid. |
| C04 — [04 Range, enumerate, zip and reversed](SC02-Loops-Iteration-Tools-and-Collection-Predicates/04-range-enumerate-zip-and-reversed.md) | Half-open range, signed steps, positions, lazy consumption and strict pairing | Predict ascending, descending and empty ranges; test zero-step rejection, mismatched pairing in both directions, and preserve original row identity during reverse traversal. Explain why equal length is not semantic alignment. |
| C05 — [05 Nested loops and loop control](SC02-Loops-Iteration-Tools-and-Collection-Predicates/05-nested-loops-break-continue-pass-and-loop-else.md) | Nearest-loop `break`, `continue`, `pass`, normal-completion `else`, nested traversal work | Trace a fresh ragged grid including an empty row; distinguish first global match and first match per row; compare flag and loop-else designs; account for progress on skipped paths. |
| C06 — [06 Any, all and sorted](SC02-Loops-Iteration-Tools-and-Collection-Predicates/06-any-all-and-sorted-in-control-flow.md) | Existential/universal predicates, short-circuiting, empty results, truthiness and stable non-mutating sorting | Build a nonempty validation gate, show why `all([])` is insufficient, preserve zero, demonstrate a skipped predicate and stable equal-key order; explain iterator exhaustion and sort storage. |
| C07 — [07 Structural pattern matching](SC03-Pattern-Matching-and-Assignment-Expressions/07-structural-pattern-matching.md) | Ordered cases, literal versus capture, wildcard, sequence/mapping/OR/AS patterns, guards and built-in class pattern limits | Dispatch a new event shape with fallback; test missing and extra keys, Boolean versus integer amounts, overlapping guards and accidental name capture; distinguish structure from full validation. |
| C08 — [08 Assignment expressions](SC03-Pattern-Matching-and-Assignment-Expressions/08-assignment-expressions-and-walrus-operator.md) | `:=` binding and returned value, grouping, skipped binding, simple-name target restrictions | Compare ordinary assignment and walrus versions of a bounded sentinel loop; distinguish empty input from EOF, test valid zero and read cap, detect an extra acquisition even when output is unchanged. |
| C09 — [09 Loop termination, invariants and trace tests](SC04-Loop-Correctness-and-Trace-Testing/09-loop-termination-invariants-and-basic-trace-tests.md) | Preconditions, prefix invariant, establishment, preservation, postcondition, decreasing nonnegative variant, partial and total correctness | Derive and prove a fresh finite scan, record every checkpoint, compare an independent oracle, test empty/all/none and off-by-one cases, and demonstrate bounded stall diagnosis. |

Do not force every construct into a single application. A simple `if/elif` is often clearer than pattern matching for a numeric threshold; a straightforward `for` may be safer than managing an explicit index. Appropriate construct choice is part of mastery, not a requirement to maximize syntactic novelty.

### 3.1 Defense and trace protocol

For each competency, the assessor (or learner for a labelled self-assessment) selects a new small input. Before execution, explain which expressions will be evaluated, which suites will execute, and which names or collections change. Record one normal path and a relevant edge/failure path. For iterators, account for consumption, not only visible outputs. For loops, include initialization, condition result, before/after state, progress measure, exit reason and final result. If a loop exits via `break`, do not claim that its guard necessarily became false. If a program raises, distinguish abnormal exit from normal completion. A timeout is a failed or blocked run, not successful completion.

Use a trace table like this in your scratch evidence:

| Step / position | Guard / decision | Before state | After state | Invariant check | Remaining work | Expected vs actual |
|---|---|---|---|---|---|---|
| Initial | | | | | | |
| First transition | | | | | | |
| Further transitions (one row each) | | | | | | |
| Exit | | | | | | |

State whether the trace is hand-derived, measured by instrumentation or reconstructed by external prefix runs. An external prefix test is not direct observation of internal state. Remove temporary instrumentation and rerun baseline checks before submitting.

## 4. Mandatory integrated project gate

Use Sections 4, 7, 8, 10 and 11 of the [project brief](Projects/01-transaction-classifier-and-summary.md). The following is a verification index, not a replacement implementation.

### 4.1 Contract checkpoints

| Requirement | Acceptance condition |
|---|---|
| FR-01: batch admission | Exact built-in list; 0–1,000 records. Wrong type or oversized envelope returns only `BATCH_REJECTED` and `BATCH_TYPE` or `BATCH_SIZE`; no partial report. Empty list is an admitted, successful empty report. |
| FR-02–03: row validation | Exact dictionary with precisely `transaction_id` and `amount_minor` string keys. ID exact string, 1–16 ASCII alphanumeric characters. Amount exact integer, 0–100,000 minor units inclusive. First failed rule in order: `ROW_TYPE`, `ROW_SCHEMA`, `ID_INVALID`, `AMOUNT_TYPE`, `AMOUNT_RANGE`. |
| FR-04: classification | `ACCEPT` = 0–4,999; `REVIEW` = 5,000–9,999; `HIGH_REVIEW` = 10,000–100,000; invalid row = `REJECTED`. Boolean, float, string and missing values are not valid amounts. |
| FR-05–07: report | `PROCESSED` for admitted batch (including all-rejected). One row result `(position, label, reason, amount_minor)` per occurrence, one-based original order. Valid reason `None`; rejected amount `None` and first failure reason. Fixed category order `ACCEPT`, `REVIEW`, `HIGH_REVIEW`; include zero-count categories. Repeated IDs are separate occurrences, not deduplicated. |
| FR-08: reconciliation | Counts, positional sequence, per-category counts and per-category amounts agree with actual valid row results. Invalid amounts never enter aggregates. |
| NFR-01–03 | Deterministic ordering and results, unchanged input, bounded traversal; at most 1,000 row iterations for admitted batches. |
| NFR-04–07 | Linear traversal with output storage proportional to rows (within ordinary bounded input assumptions); synthetic local data; readable code; genuine evidence and independent work. |

`accepted_count` means all valid rows across all three bands, not only the `ACCEPT` band. Amounts are integer minor units in a fictional currency; no real authorization, taxes, rounding or currency conversion. Keep the existing report schema, reason precedence and repeated-ID policy. Use a separate variant for any contract change.

### 4.2 Mathematical and program-state acceptance

Let `n` be the admitted batch length and `k` the number of completed row transitions. Let `a`, `r` and `t` be the accepted count, rejected count and valid total for that prefix. After each completed transition:

- `0 <= k <= n` and `a + r == k == len(rows)`; recorded positions are exactly 1 through `k`.
- Every processed occurrence has exactly its specified result; category counters and totals equal the counts and sums of valid rows in the corresponding band of the processed prefix.
- Sum of category counts equals `a`; sum of category amounts equals `t`; rejected rows have `None` amount and an appropriate reason.
- The remaining work `n - k` is nonnegative and decreases by one for each completed row transition. Establish the invariant before traversal, show preservation for valid and rejected rows, then derive the final postcondition at exhaustion, when `k == n`.

Explain why a correct grand total cannot prove correct row or category results. State the finite, stable, ordinary built-in input and normally completing operation assumptions. Distinguish termination of the algorithm within its contract from hardware, resource and external interruption failures. Do not use a timeout as a proof. Do not append an extra row after exhaustion or stop on the first invalid row.

### 4.3 Required tests and execution evidence

Use a fresh scratch directory with the project brief's suggested `transaction_classifier.py`, `test_transaction_classifier.py` and `evidence.md`. Attempt the implementation before inspecting the reference. Section 8.2 supplies the baseline test script; run it against your own implementation with the original expectations intact:

```sh
python --version
python test_transaction_classifier.py
```

Expected final line of the existing acceptance suite (not your observed result):

```text
PASS: 29 row cases, 5 envelope cases, 4 batch scenarios, reconciliation checks
```

The 38 primary scenarios do not count every additional reconciliation assertion as a separate test. Verify exit status and the actual source under test; do not substitute an output printed without running assertions. The optional `demo.py` is described in Section 6.4 of the brief. Its nine rows differ from the eight-row mixed acceptance fixture. Do not treat demonstration output as an acceptance suite.

| Coverage family | Required evidence |
|---|---|
| Envelope | Wrong type; empty list; maximum valid batch of 1,000; 1,001 rejected before row processing. |
| Numeric boundaries | -1, 0, 4,999, 5,000, 5,001, 9,999, 10,000, 10,001, 100,000, 100,001; independent below/at/above cases. |
| Type and schema | Wrong row type; missing/extra fields; invalid identifiers (including non-ASCII and length boundaries); bool, float, string and None amounts; multiple simultaneous faults with first-failure precedence. |
| Batch behavior | Empty, single, all accepted, all rejected, mixed, invalid followed by valid, repeated ID with different valid amounts. Verify complete ordered row outcomes and category totals. |
| Engineering behavior | Input unchanged, repeated-run equality and order, bounded iteration/proof; ordinary local data only. |
| Trace and defect recovery | Predict prefix states before running; compare external prefix results and a fresh internal trace; demonstrate meaningful failing expectation, restore and rerun. |

The existing test script covers the baseline, not every possible contract input. Add independent cases where necessary; write them before running your implementation. Keep the original suite intact, and store additional tests separately. When intentionally revising a requirement, derive a separate expected-results table and suite. Do not change a baseline oracle to hide a defect.

### 4.4 Mandatory and optional project tasks

| Task | Status requirement | Evidence |
|---|---|---|
| A — rebuild | Mandatory | Fresh independent baseline implementation; unchanged acceptance suite; at least five independently predicted cases as specified in the brief (threshold neighbors, simultaneous faults, repeated ID, invalid then valid). |
| B — adapt thresholds | Mandatory | Separate contract with 6,000 and 12,000 thresholds and 80,000 maximum. Derive the ten boundary results listed in the brief. Preserve other rules, separate tests and original baseline. For the supplied five-amount variant fixture, compare with its independently specified four accepted, one rejected, 23,999 minor units. |
| C — trace and recovery | Mandatory | Fresh 6–10 mixed rows including zero, high threshold, wrong schema and invalid ID; complete before/after trace; defect that preserves grand total but misclassifies category; unchanged test failure, repair and complete rerun. |
| D — alternative implementation | Optional | Indexed `while` or structural matching with explicit validation; equivalent reports and proof. Not required to pass, and cannot substitute for A–C. |

Apply all seven project mastery areas in Section 11.3 of the brief: specification, implementation, correctness, verification, debugging, adaptation, engineering and evidence. Each must be independently demonstrated at the brief's proposed score 2; retain the project evaluation and its hard-veto checks. The module gate cannot override a project failure. Complete the technical defense in Section 11.4 without generated answers.

## 5. Independent module transfer assessment

Complete this after the project, without AI or reference implementations. This is a new problem, not a second curriculum project. The task deliberately changes the domain and early-exit behavior so that memorizing the transaction classifier is insufficient. No solution or output answer key is supplied. Use fresh learner-owned files and the same basic constructs taught in this module. The assessment may be administered with another fixture or equivalent contract of comparable difficulty; record exactly what was assigned before coding.

### 5.1 Bounded telemetry scan — requirements

A small local device sends a list of synthetic integer readings. Scan in original order and stop at the first valid critical reading. Return a summary of the inspected prefix, not a claim about the uninspected suffix. This is an educational rule, not a physical safety controller.

- Accept only exact built-in lists of at most 20 readings (including an empty list). For any other envelope return only `{"status": "INPUT_REJECTED"}`; inspect no readings.
- A reading is valid only when its type is exactly `int` and its value is in 0–100 inclusive. Invalid readings count as inspected and invalid, not as critical or valid; continue scanning.
- For valid readings, 0–69 are `NORMAL`, 70–89 `WARNING`, and 90–100 `CRITICAL`. Count and sum every valid reading inspected, including the first critical reading. Stop immediately after recording that critical reading. Do not inspect the suffix.
- For an admitted list, return a dictionary with exactly `status` (`CRITICAL_FOUND` or `SCAN_COMPLETE`), `inspected`, `invalid`, `normal`, `warning`, `critical`, `total`, `first_critical_position` (one-based integer or `None`) and `remaining` (number of uninspected entries). Counts are integers; no invalid or uninspected reading contributes to the total. A list with no critical reading, including an empty list, finishes with `SCAN_COMPLETE`. Input remains unchanged.
- `inspected == invalid + normal + warning + critical`; `inspected + remaining == len(readings)`; `critical` is either 0 or 1. A found critical position equals `inspected`, and a normal completion has no uninspected entries. The total equals the sum of valid readings in the inspected prefix.

Implement the scan using `for` or indexed `while` with clear control flow. Use `enumerate` or an explicit position counter as appropriate. An early `break` is allowed; explain the exit condition rather than asserting the loop guard is false on that path. For an indexed loop, explain how invalid readings advance the index before any `continue`. Do not use exceptions to conceal an incorrect range check. This exercise intentionally permits early termination; the baseline transaction project requires full traversal of admitted batches.

### 5.2 Independent evidence to produce

Before writing code, create a decision table, pseudocode, preconditions and postconditions. Predict the entire result for every fixture below, not merely the status. The expected values must be your own.

| Fixture ID | Input | Focus |
|---|---|---|
| T01 | `[]` | Empty admitted list |
| T02 | `[0, 69, 70, 89]` | Valid zero and threshold neighbors |
| T03 | `[90, 1, 100]` | Critical first, uninspected suffix |
| T04 | `[True, -1, 70, 90, 101]` | Invalid rows, warning, critical, suffix |
| T05 | `[None, "90", 90.0, 101]` | All invalid, ordinary exhaustion |
| T06 | `[100]` | Upper valid bound, last position |
| T07 | `[1] * 20` | Maximum admitted count |
| T08 | `[90] * 21` | Rejected envelope before inspecting critical values |
| T09 | `(90,)` | Wrong envelope type |
| T10 | `[89, 90]` | Critical at final position |

Also derive fresh fixtures for the immediate neighbors of both thresholds (including 71 and 91), for a valid reading after an invalid reading, for the smallest counterexample to one incorrect rule, and for at least one boundary the visible examples do not exercise. Record the input before running. Test exact output dictionaries and input non-mutation; retain the assertions and actual run log. If your assertions require an advanced test harness, use a simple executable script with ordinary `assert` checks in normal Python execution instead.

For T04 and one fresh case, trace the initial state, each inspected position and final state. State an invariant for counts, positions and totals in the inspected prefix. Show how the invariant is established, preserved for invalid/normal/warning/critical readings, and implies the output contract at both early and ordinary exits. Identify a finite nonnegative decreasing measure for every continuing path. Explicitly demonstrate that no suffix items are classified: in a separate instrumented copy, log each position when the loop acquires its reading, before validation. Compare the acquisition log with the expected inspected prefix and remove the instrumentation before the final rerun. Compare two fixtures with identical inspected prefixes but different suffixes of equal length; their reports should agree. Output equality by itself cannot prove that the suffix was not read. Do not mistake a finite list length for a guarantee against arbitrary hostile object behavior: the input scope here is ordinary built-in synthetic objects.

Introduce one terminating defect in a scratch copy (e.g. shift the critical boundary or omit invalid readings from the inspected count). Predict a test that fails; run the unchanged tests; preserve the failure; restore the baseline and rerun. Never intentionally run an uncontrolled infinite loop. A missing-progress defect may be traced on paper or demonstrated with a bounded diagnostic, as in File 09.

Finally, implement a fresh requirement change: critical starts at 95 while warning still begins at 70 (revised warning band 70–94, critical band 95–100). Keep 0–100 validity and the other rules. Derive a new decision table and boundary expectations before changing code. Keep the original implementation and suite intact. Explain why the new definition changes the inspected prefix for some lists and why merely changing an expected output is not an implementation fix. Run both suites against their corresponding versions. This transfer change is distinct from Project Task B.

### 5.3 Acceptance and defense

Pass the entire transfer contract and independently authored checks; reproduce and explain the trace, prove termination within scope, show the detected and repaired defect, and defend the revised requirement. Be able to explain which constructs you chose and why, without reading a generated answer. A correct status with an incorrect prefix count or total fails. A correct final dictionary alone is insufficient if the required trace, independent evidence or proof is missing. If reassessment is needed, change the fixture and one rule in a clearly documented way; keep the original results and distinguish changed specifications from fixes.

## 6. Competency rubric and decision procedure

This proposed module rubric is non-compensatory. Assess each row of Section 3 and the integrated evidence areas below separately. It is not a substitute for the approved stage standard. Do not total the scores to make up for a critical failure.

| Score | Meaning |
|---:|---|
| 0 | Not demonstrated, materially incorrect, or unable to explain. If no attempt was made, mark Not assessed rather than treating it as an observed failure. |
| 1 | Incomplete, assisted, or not independently verified. |
| 2 | Independently correct, explainable and supported by relevant evidence. |

| Gate ID | Mandatory assessment | Required result | Current score/status |
|---|---|---|---|
| G01 | Prerequisites and lesson-local checks | All applicable requirements met; evidence mapped to lessons | Not assessed |
| G02 | C01–C09 conceptual, coding and trace competencies | Each individually scores 2 | Not assessed |
| G03 | Baseline project | All applicable FR/NFR acceptance and unchanged suite; no hard veto | Not assessed |
| G04 | Project independent tasks A–C | All mandatory tasks completed; all seven project areas score 2 | Not assessed |
| G05 | Module transfer assessment | Independent baseline, trace, test suite and changed contract pass | Not assessed |
| G06 | Correctness and termination | Project and transfer proofs valid; all trace states reconcile | Not assessed |
| G07 | Verification and fault recovery | Independently derived cases, critical coverage, original failure and restored runs | Not assessed |
| G08 | Engineering review and defense | Clear code, bounded work, safety, evidence integrity, independent explanations | Not assessed |

Treat each G-row as a required competency with the same 0–2 scale, including the conjunctions specified in its required-result column. No mandatory sub-item may be waived by a high score elsewhere. Optional depth (project Task D, comparing additional implementations, optional performance observations) is useful but cannot compensate for a mandatory gap. If optional work is attempted, apply the same safety and evidence standards; a discovered defect in required code still matters.

### 6.1 Hard vetoes

A hard veto prevents the gate passing regardless of scores. Stop the affected assessment, preserve relevant evidence safely, and remediate before reassessment.

| Veto | Examples |
|---|---|
| Incorrect specification or outputs | Overlapping or missing classifications; wrong counts, amounts or row order; incorrect admission/first-failure policy; accepting invalid amounts; project early exit or transfer scan after critical. |
| Unsafe or incorrect execution | In-contract malformed input crashes, unbounded or nonterminating processing, inappropriate input mutation, real financial data or secrets, unauthorized external effects. |
| Insufficient verification | Untested critical boundaries or invalid cases, disabled assertions, wrong implementation under test, hidden test deletion/mocking or incorrect oracles. |
| Missing independence or integrity | Inability to explain or modify code, claimed independent work that was assisted, fabricated results or reviewer approvals. |

A not-yet-attempted item is not an accusation of failure or dishonesty. It means readiness has not been established. When evidence is blocked by missing tools or environment, do not award credit for unexecuted mandatory tests.

### 6.2 Record two separate decisions

| Learner competency decision | Criteria |
|---|---|
| Not assessed | No substantive assessment attempt recorded. |
| Needs remediation | At least one assessed mandatory criterion is below 2, a hard veto is present, or necessary evidence remains missing after an attempt. Record the specific reason; an environmental blocker is not automatically a skill deficit. |
| Passed | All eight mandatory G-rows score 2 with genuine evidence, every required sub-item is met and no hard veto remains. |

The independent reviewer or self-assessment record is an evidence source, not a fabricated approval. Formal progression is a separate administrative decision. Mark it `Pending` if any governing prerequisite, approval, required reviewer verification, template compliance, approved interpreter requirement or curriculum freeze is unresolved; mark it `Authorized` only when the learner decision is Passed **and** the actual governing requirements and any required authorization have been satisfied and recorded. If a required reviewer is absent, do not invent one. A provisional self-assessed pass may be useful evidence, not formal authorization. Do not mark Module 03 completed merely because the file design was completed.

## 7. Evidence submission and code review

Keep these in your existing learner workspace or progress record, not as extra prescribed curriculum files. Use the actual approved shared templates when available; their original paths relative to the module root are:

- `../../00-Shared_Standards_and_Templates/coding-exercise-template.md`
- `../../00-Shared_Standards_and_Templates/test-plan-and-edge-case-template.md`
- `../../00-Shared_Standards_and_Templates/code-review-checklist.md`
- `../../00-Shared_Standards_and_Templates/completion-evidence-template.md`
- `../../00-Shared_Standards_and_Templates/security-and-data-handling-checklist.md`

Stage governance is under `../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/`, including `stage-completion-gates.md`, `project-acceptance-and-evidence-standard.md` and `ai-assisted-coding-verification-rules.md`. The progress tracker is `../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md`. These are original hierarchy references, not a claim that the files are currently accessible or approved. Use their actual content, not an inferred rule from the filename. Record missing compliance dependencies and retain provisional evidence below.

| Evidence ID | Artifact or record | Linked gate |
|---|---|---|
| E01 | Prerequisite and lesson mastery index with evidence for C01–C09 | G01–02 |
| E02 | Baseline project requirements, code, tests and observed report | G03 |
| E03 | A, B and C independent code, expectations, tests and complete traces | G04 |
| E04 | Transfer contract, independent implementation and changed variant | G05 |
| E05 | Establishment/preservation/exit/termination arguments and trace comparison | G06 |
| E06 | Test matrix, independently calculated expected results, detected defect and restored rerun | G07 |
| E07 | Code review, complexity, safety, defense and assistance log | G08 |
| E08 | Final competency decision, unresolved dependencies, remediation and progression record | All |

### 7.1 Evidence record (repeat per attempt)

| Field | Your record |
|---|---|
| Attempt ID, date, requirement / competency / case IDs | |
| Learner or reviewer identity label (no unnecessary personal data) | |
| Interpreter version, OS, source version or checksum, selected file | |
| Input fixture, contract version and synthetic provenance | |
| Expected output / trace recorded before execution | |
| Actual command, output and exit status | |
| First discrepancy, cause, change and original test preserved? | |
| Corrected unchanged-suite rerun and fresh case | |
| Independent work and assistance disclosure | |
| Score/status, evidence location and remaining limitation | |

Preserve the failed attempt and the corrected attempt as distinct records. You may calculate source hashes with a trusted local tool, but do not imply a hash alone proves authorship or correctness. Never paste secrets or personal financial records into evidence.

### 7.2 Code-review checklist

- [ ] Contracts, guard order, threshold endpoints and missing-value policy are explicit.
- [ ] Each path has the correct effect on state, counters, sums and termination; initial and final states are handled.
- [ ] The baseline project processes every admitted row exactly once; the transfer assessment processes only its specified prefix.
- [ ] Trace assertions, independent expected results, malformed cases, empty input and boundaries are present and actually executed.
- [ ] Input remains unchanged; data and output are synthetic, bounded and local; rejected values are not accidentally aggregated.
- [ ] Naming and constructs are straightforward; no unnecessary cleverness, unbounded work or unrelated dependencies.
- [ ] Complexity claims distinguish loop work, output/trace storage and actual measurements; no production performance claim follows from a small local test.
- [ ] Original tests and evidence are preserved, no silent changes to contract or weakened assertions; independent defense is possible.

## 8. Learning-gap remediation and reassessment

| Observed weakness | Return to | Required fresh demonstration |
|---|---|---|
| Wrong branch or truthiness check | Files 01–02 | New threshold decision table, counterexample and short-circuit trace |
| Zero-iteration or progress bug | File 03 | Empty and one-element loops; bounded stop and update trace |
| Pairing/index/order issue | File 04 | Unequal pair lengths, original positions and reversed scan |
| Incorrect break/continue/else scope | File 05 | Fresh ragged search with no-match and early-match paths |
| Empty predicate or unstable report reasoning | File 06 | Explicit empty policy, lazy evaluation and tied-key ordering |
| Wrong match/capture/guard behavior | File 07 | Fresh event shapes, invalid extras and Boolean amount checks |
| Wrong grouping, stale name or extra acquisition | File 08 | Bounded ordinary and walrus loops with read-count comparison |
| Count mismatch, off-by-one, weak invariant or stalled progress | File 09 | New prefix proof, full trace, negative case and bounded diagnostic |
| Invalid project contract or incomplete evidence | Project brief §§4, 7–11 | Correct offending requirement, run full baseline and independent variation tests |
| Failure to transfer or defend independently | Section 5 and owning lessons | Different fixture/rule, unassisted implementation, trace and defense |

Reassessment procedure:

1. Record the failed requirement, observable discrepancy and suspected cause; classify the gap (knowledge, implementation, test oracle, environment, independence or safety).
2. Revisit only the owning lesson/section and relevant prerequisites. Guided help is allowed in remediation; disclose it.
3. Independently derive a fresh counterexample and expected result; correct the code or reasoning in a separate working copy.
4. Rerun all unchanged applicable baseline checks, plus new regression cases. For contract changes, keep separate expectations and retain the baseline. Never hide a failure by deleting a test or redefining a requirement after the fact.
5. Reassess the failed competency on a different input without assistance; verify dependent competencies and the integrated project/transfer gate if affected.
6. Record the new decision and residual blockers. A failed assessment may be repeated; there is no fixed time or attempt count that converts it into a pass.

## 9. Completion and progression record

| Field | Learner / authorized reviewer entry |
|---|---|
| Assessment date and contract versions | |
| C01–C09 and G01–G08 score/evidence references | |
| Project seven-area scores and A–C evidence | |
| Hard veto status and unresolved gaps | |
| Independent defense / assistance disclosure | |
| Learner competency decision | Not assessed |
| Actual governing standard and required approvals | Pending verification |
| Formal progression decision | Pending |
| Next remediation or authorized next module | |

The two remaining module files are `practice-questions.md` (practice and reassessment bank) and `roadmap-Control-Flow-and-Iteration.md` (module-specific learning sequence). These are original scheduled paths; consult them when available and approved. Do not presume their contents or approval from this gate. Use the existing nine lessons and project links for remediation. When all competencies and governing requirements are satisfied, the next module is `../04-Functions-Scope-and-Functional-Programming/`: define reusable small functions with explicit interfaces and tests, using the control-flow behavior established here. No progression is authorized by this document alone.
