# Spaced Repetition and Error Log Template

**File F15 — Shared DSA retention, error analysis and independent reassessment standard**

- Parent discipline: `02-Python Programming & DSA/`
- Parent stage: `02-Data Structures & Algorithms/`
- Module: `00-Shared_Standards_and_Templates/`
- Filename: `spaced-repetition-and-error-log-template.md`
- Schema version: 1.0 (proposed curriculum standard)
- Audience: beginner who has studied the preceding programming stage; progressively reused throughout DSA.
- Initial use: from the first practice problem; consolidated application in DSA 37 and final review in 38.

## 1. Purpose, scope, prerequisites and learning outcomes

### 1.1 What this standard is for

Solving a problem once does not tell you whether you can solve it again a week later, recognize its underlying structure in another problem, or defend an implementation when its constraints change. Data Structures and Algorithms (DSA) requires all of these abilities. The objective is not to accumulate solved questions; it is to retain knowledge, apply it independently, and reduce recurring reasoning and implementation errors.

**Spaced repetition** means returning to previously studied material across separated learning sessions. **An error log** is a structured history of observed mistakes, their evidence, possible causes, corrective work and later verification. Together they form a feedback loop: attempt, observe, investigate, repair, retrieve later, transfer to a different task, and reassess.

A review date is a plan, not a result. A corrected test failure shows that a particular correction worked in a particular verification scope; it does not establish that the learner can reproduce the reasoning independently. Likewise, completing this template is not equivalent to completing a DSA module.

This file defines the shared workflow, records and scheduling rules. It does not replace the algorithm lessons, teach a complete scheduling system, prescribe a universal learning rate, or certify interview readiness. The proposed intervals and decision rules are adjustable curriculum heuristics. Use them as a practical starting point and adapt them to observed performance and your retention horizon.

### 1.2 Prerequisite knowledge

The Stage 1 completion assumption is instructional, not a measured fact. If a readiness check fails, revisit the indicated owner rather than treating repeated practice as a substitute for understanding.

| Upstream owner | Reuse in this file | Quick readiness check |
|---|---|---|
| Stage 1: 01 Computational Thinking and Program Design | Contracts, pseudocode, dry runs, invariants | Trace a three-element list and explain expected output. |
| Stage 1: 02 Python Core Language and Data Types; 03 Control Flow and Iteration; 04 Functions Scope and Functional Programming | Lists, sets, loops, functions | Write a small function without copying a worked example. |
| Stage 1: 05 Problem Solving Collections and Algorithmic Habits | Elementary complexity and collection choice | Compare one pass with all-pairs enumeration. |
| Stage 1: 09 Testing and Systematic Debugging; 20 Advanced Testing and Test Architecture | Reproduction, expected values, regressions | Explain how to retain a failing test after a fix. |
| Stage 1: 23 Code Reading Refactoring and Code Review | AI verification and independent defense | Explain a change without relying on generated explanations. |
| DSA 00–03 | Readiness, complexity, correctness, Python toolkit | Revisit formal cost/proof techniques as those modules are studied. |

No advanced graph, greedy, dynamic-programming or approximate-algorithm knowledge is required to start this record. At initial orientation, use a simple problem and a short delayed review. At later module exits, demonstrate the skills required by the corresponding owner.

### 1.3 Observable learning objectives

| ID | Independently demonstrate that you can… | Evidence |
|---|---|---|
| LO1 | Distinguish recognition, retrieval, spacing, interleaving and transfer. | Explain and choose an appropriate learning activity. |
| LO2 | Plan and adapt a spaced review schedule using actual attempts. | Correct dates, status history and a justified interval change. |
| LO3 | Capture a reproducible error and distinguish a symptom from a cause. | Valid input, expected/actual behavior and cause evidence or pending hypothesis. |
| LO4 | Select corrective and preventive work that addresses the error. | Targeted exercise, regression and measurable acceptance criteria. |
| LO5 | Preserve traceability, assistance labels and original attempts. | Complete record with linked evidence and no invented outcomes. |
| LO6 | Demonstrate delayed independent recall and transfer on a distinct task. | Separate attempt records with code, reasoning and verified tests. |
| LO7 | Audit recurring weaknesses and decide what to revisit. | Error trend summary, F13 linkage and fresh reassessment plan. |

### 1.4 Position in the curriculum

The numerical file IDs below are references to the original inventory, not new filenames. F15 is the final file in file-development order but is used from the start of learning. The initial orientation sequence begins F01 → F07 → F11 → F15 → F13. Do not wait until the end of the stage to start recording errors.

| Category | Application of this standard |
|---|---|
| C01 Algorithmic Foundations and Problem-Solving (00–03) | Recall contracts, operation counts, invariants and tool usage; record foundational misconceptions. |
| C02 Sequence, Search, Sorting and Range Patterns (04–08, 10, 13–14) | Compare candidate patterns; revisit boundary errors and invalid ordering assumptions. |
| C03 Abstract and Advanced Data Structures (11–12, 15–17, 25) | Reconstruct operation sequences, representation invariants and update/query trade-offs. |
| C04 Graph Algorithms and Network Optimization (18, 24) | Reassess graph modeling, visited-state decisions and weight/connectivity assumptions. |
| C05 Algorithm Design Paradigms and Optimization (09, 19–21, 23, 28) | Reconstruct base cases, proof choices, state definitions, transitions and pruning conditions. |
| C06 Specialized Mathematical, Bitwise and String Algorithms (22, 26–27) | Review arithmetic and representation assumptions, text boundaries and exact guarantees. |
| C07 Applied DSA for Data, Systems and AI Engineering (29–32) | Revisit resource and quality constraints; verify approximate-versus-exact behavior and repeatable benchmarks. |
| C08 Interview Preparation, Practice and Integrated Capstones (33–38) | Interleave untagged tasks, conduct authorized assessments, audit holdout integrity and consolidate readiness evidence. |

The principal consolidated practice owner is `37-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems/`. Its subcategory SC01 owns the practice system, failed-solution review and scheduling; SC02 owns taxonomy, fading hints, mixed practice and difficulty; SC03 owns independent re-solves, holdouts and source integrity. Use this record before those lessons and revisit it at their full depth. Module 38 integrates evidence into its actual governing capstone gate. The inventory establishes topic ownership, not completion of the referenced lesson bodies.

## 2. Fundamental concepts of durable algorithmic learning

### 2.1 Recognition is not reconstruction

Suppose you read a set-based duplicate detector and immediately recognize why it works. Recognition is useful during initial instruction. But if you close the solution, open a blank editor and cannot reconstruct the algorithm, you have not yet demonstrated independent recall. If you reconstruct the exact familiar solution but cannot decide whether it is suitable when extra memory is forbidden, you have not yet demonstrated transfer.

| Learning activity | What you do | What it can show | What it cannot show by itself |
|---|---|---|---|
| Recognition | Identify a familiar solution when shown it. | Familiarity with an example. | Independent derivation. |
| Active recall | Retrieve a definition or reasoning step without consulting notes. | Retrieval of particular knowledge. | Correct executable code for all inputs. |
| Retrieval practice | Attempt a task requiring retrieval, then check and correct. | Current ability to produce a response. | Universal retention or complete mastery. |
| Spaced practice | Revisit across separate sessions. | Delayed retrieval if actually assessed. | Success from the calendar alone. |
| Interleaved practice | Mix related or distinct problem types, preferably without answer-revealing labels. | Selection between approaches when assessed. | Mastery of an unfamiliar prerequisite. |
| Transfer | Apply knowledge to a materially different task or constraint. | Adaptation under the assessed conditions. | Competence in every related task. |

Active recall is a retrieval behavior; retrieval practice deliberately exercises that behavior. Spacing determines when the activity occurs, whereas interleaving determines how different tasks are arranged. They can be combined, but are not interchangeable.

### 2.2 How learning through retrieval and spacing works

When you retrieve rather than merely reread an answer, you must reconstruct information from memory. This exposes gaps that familiarity can hide. Checking your answer against a contract, proof or independent test produces feedback about what was actually correct. Returning after a delay challenges whether the information remains accessible beyond the immediate learning session.

Repeated retrieval and distributed practice can improve later retention. The useful spacing depends on the material, learner, intended retention horizon and prior performance. A successful immediate reattempt is useful for correction, but it is not delayed evidence. A difficult delayed attempt can reveal a weakness even if the learner felt confident earlier. Feedback matters in this workflow because practising an incorrect invariant or memorizing an incorrect solution can reinforce the wrong reasoning.

Evidence from memory and educational studies motivates these methods; it does not establish that one fixed schedule is optimal for DSA or guarantees software-engineering skill. DSA requires executable reasoning, selection, correctness and debugging as well as memory. Assess those directly rather than treating flashcard recall as a sufficient proxy.

### 2.3 What to retrieve for a DSA problem

Before viewing the previous solution, retrieve the following in order. If you cannot reconstruct a step, preserve the attempt and seek targeted feedback after the independent phase.

1. Contract: valid inputs, required outputs, side effects, constraints and ambiguous points.
2. Baseline: a correct simple solution and the work it repeats.
3. Candidate: structural property that makes a more efficient approach applicable.
4. Correctness: state/invariant, preservation, exits and termination at the appropriate level.
5. Complexity: input-size parameters, operation model, case bounds and auxiliary space.
6. Implementation: readable code from a blank file; runtime validation where required by the contract.
7. Verification: expected values, boundary checks, independent oracle or property, regressions and actual run outcomes.
8. Trade-offs: one rejected candidate, one limiting assumption, and one meaningful changed constraint.

Use F02, F05, F12, F04 and F10 to deepen each part. Early in the stage, use the simple loop proof and cost reasoning already accessible to you; do not demand advanced proof methods before their owner lessons.

### 2.4 What an error log should capture

An error is a meaningful mismatch between an expected requirement and an observed outcome. It may be an incorrect answer, invalid mathematical claim, unverified assumption, unjustified resource estimate, missing test, failed explanation or provenance violation. Capture a specific event, not a judgment about yourself.

- **Symptom:** what was observed (e.g., actual `False`, expected `True`).
- **Hypothesis:** a plausible explanation not yet verified (e.g., the function may skip nonadjacent pairs).
- **Cause:** a supported explanation of how the mismatch arises (e.g., the code compares neighboring elements only, even though the input need not be sorted).
- **Correction:** the specific action that addresses the present error.
- **Preventive check:** a test or decision rule intended to catch recurrence.
- **Reassessment:** a later independent check of whether the skill is retained and transferable.

One symptom can have multiple causes; one cause can create several symptoms. Do not equate a failure category with a proven cause. A timeout can result from quadratic work, input parsing, excessive output or environment effects. Record a hypothesis and the next discriminating check rather than inventing certainty. Do not assume a learner's internal reasoning solely from code: a code-level cause may be confirmed while the learner's conceptual explanation remains pending.

### 2.5 Error taxonomy

Use one primary category and optional secondary categories. The ten categories below preserve the roadmap terminology. Select the primary category that best guides corrective work, not necessarily the most visible symptom.

| Category | Typical observed error | Targeted correction | Preventive verification |
|---|---|---|---|
| Concept | Confuses set membership with item position. | Revisit the relevant definition and trace small examples. | Explain the distinction on a fresh input. |
| Constraint | Assumes sortedness or ignores mutation/memory limits. | Rewrite the exact contract and mark allowed assumptions. | Construct a valid input violating the unsupported assumption. |
| Pattern | Applies sliding-window or greedy logic without its enabling property. | Compare baseline and candidates; state applicability. | Solve an untagged variant and reject unsuitable methods. |
| Proof | Omits early return, exit condition or termination. | Identify missing proof obligation and repair it. | Independently reconstruct a complete argument. |
| Implementation | Off-by-one, wrong update order, accidental mutation. | Trace first incorrect state, fix and retain regression. | Run boundary tests and independent reference checks. |
| Complexity | Calls hash lookup guaranteed constant time or omits copies. | Re-derive case bounds and cost-model assumptions. | Analyze unfamiliar code, including output and auxiliary space. |
| Testing | Tests only normal examples or uses candidate as its own oracle. | Add independent expected values and discriminating cases. | Show a relevant defective candidate is detected. |
| Communication | Cannot state why an approach works or changes are required. | Give a structured explanation with precise claims. | Defend a fresh solution aloud or in writing. |
| Time | Spends most of an authorized mock on a dead end. | Rehearse baseline-first triage and time allocation. | Conduct a comparable timed attempt and record trade-offs. |
| Provenance | Copies a solution or records assisted work as independent. | Correct attribution and assistance label; quarantine restricted content. | Conduct a genuinely unexposed authorized assessment. |

Do not automatically categorize every wrong answer as implementation. If code faithfully implements an invalid candidate, the design/pattern error is more informative. A provenance violation must be corrected as an integrity issue, not hidden by subsequent technical success. During real assessments follow their rules; do not reconstruct confidential hidden tests or store restricted questions.

## 3. Spaced review schedule and adaptation

### 3.1 Default schedule: offsets, not successive gaps

Let D0 be the date of initial practice. The roadmap proposes revisiting at D0 + 1, +3, +7, +14 and +30 calendar days. These offsets are measured from D0, not cumulatively from the previous review. If all reviews occur on schedule, the successive gaps are 1, 2, 4, 7 and 16 days. Use actual calendar dates in your records to avoid ambiguity.

| Milestone | Offset from D0 | Suggested review emphasis |
|---|---:|---|
| D0 | 0 | Learn, attempt, record contract/errors and immediate correction. |
| D1 | 1 | Retrieve contract and key idea; reconstruct simple code or reasoning. |
| D3 | 3 | Re-solve independently; include a boundary or counterexample check. |
| D7 | 7 | Reconstruct and solve a related, materially different task. |
| D14 | 14 | Use mixed untagged practice to select the appropriate method. |
| D30 | 30 | Delayed independent re-solve and relevant transfer check; plan further retention reviews. |

The review emphasis is a proposal, not a guarantee of which skill will be achieved on each day. Full recall and transfer can occur earlier or later. If a required prerequisite is not yet taught, use a simpler eligible task and defer the advanced variant without recording it as passed.

### 3.2 Worked calendar: the original roadmap example

D0 = 13 December 2026. This is the roadmap's illustrative date, not the learner's actual first attempt. Dates are in ISO format for unambiguous records.

| Review | Due date | Gap since previous scheduled milestone | Actual outcome |
|---|---|---:|---|
| D0 | 2026-12-13 | — | Illustrative initial error, not a learner submission |
| D1 | 2026-12-14 | 1 day | Pending / not assessed |
| D3 | 2026-12-16 | 2 days | Pending / not assessed |
| D7 | 2026-12-20 | 4 days | Pending / not assessed |
| D14 | 2026-12-27 | 7 days | Pending / not assessed |
| D30 | 2027-01-12 | 16 days | Pending / not assessed |

December has 31 days; the final offset crosses a year boundary. The sum of successive gaps is 1 + 2 + 4 + 7 + 16 = 30 days. In real practice, a past due date without evidence is overdue, not a failed attempt and not a pass. Do not retroactively claim a review happened on its planned date. Record the actual date and adjust subsequent plans.

### 3.3 Outcome classification and adaptation

The following outcome labels are scheduling decisions, separate from F11 attempt classifications and F13 readiness scores. They are not a second scoring rubric. Use the actual evidence to choose the row; more serious unresolved issues override a clean-looking outcome.

| Outcome | Evidence | Next action |
|---|---|---|
| `pending` | No attempt performed or required verification unavailable. | Keep a pending/overdue item; arrange the missing attempt/check. |
| `blocked` | Prerequisite, permission or environment prevents a valid attempt. | Resolve blocker; do not award an attempt score. |
| `failed` | Observed material error or essential constraint violation. | Diagnose and repair, then schedule a short delayed reattempt. |
| `assisted` | Substantive hint, generated solution or other help used. | Record assistance; practise prerequisite; schedule an independent reattempt. |
| `recall-pass` | Independent familiar-task reconstruction meets its declared scope. | Lengthen interval if appropriate and add a fresh variant. |
| `transfer-pass` | Independent new variation meets its contract and verification requirements. | Lengthen or maintain interval, add mixed practice; still satisfy owner gates. |

A learner who solves a new task independently but has not yet demonstrated delayed recall has shown transfer evidence, not a complete retention gate. Likewise, a familiar-task pass cannot substitute for a fresh variant. If test execution is missing, do not label a coding review clean. If an explanation-only task was predeclared, report that scope and do not infer coding performance.

### 3.4 A simple adaptive rule you can use manually

Use the default plan for a newly learned item. After each actual review, decide whether to retain the next planned milestone or revise it. A proposed practical policy is:

- Failed or assisted review: do a short targeted correction now; schedule a new independent attempt for the next available day, preferably the next day. Rebase the remaining plan on the actual successful correction/learning session if that is appropriate, keeping the old schedule in history. A next-day attempt that is still assisted is not a clean delayed pass.
- Independent recall pass: retain the next sensible planned date, or choose a longer gap relative to the last actual clean review, depending on difficulty and target horizon. Add a material variant instead of merely replaying the same answer.
- Independent transfer pass with complete required verification: consider longer maintenance spacing, for example 14 or 30 days from the actual review. Keep an earlier review if the skill is fragile or an upcoming assessment requires it.
- Repeated failures: stop increasing intervals. Reduce task complexity, revisit the owner prerequisite and have the learner explain the first incorrect reasoning step before attempting another full problem.
- Overdue item: attempt on the next feasible day. Keep original due date and actual date; if there was no attempt, do not rebase on a fictitious success. Reschedule without stacking several identical re-solves in a single session.

Do not automatically set a later date merely because a confidence rating is high. Use shorter intervals for genuine instability, and avoid compressing every review into one long session. These are adjustable choices, not empirically calibrated optimization rules. There is no need for a scheduling algorithm or a new software dependency during orientation.

### 3.5 Example: an adaptive branch (synthetic, not actual history)

Consider a fictional problem learned on 1 March 2027. The initial plan is 2, 4, 8, 15 and 31 March. On 4 March the fictional learner receives a hint. The subsequent rows below illustrate a possible decision sequence; no learner outcomes are claimed.

| Actual review date | Simulated outcome | Decision | New next due date |
|---|---|---|---|
| 2027-03-02 | Recall pass | Retain next default milestone. | 2027-03-04 |
| 2027-03-04 | Assisted | Repair prerequisite and shorten interval; supersede remaining old plan. | 2027-03-05 |
| 2027-03-05 | Recall pass | Create a new material variant and choose a 3-day gap. | 2027-03-08 |
| 2027-03-08 | Transfer pass | Choose a 7-day gap, with mixed problems. | 2027-03-15 |
| 2027-03-15 | No attempt | Retain missed date, mark overdue; no outcome score. | Pending until new feasible date chosen |

The change log retains the earlier plan and the reason it was superseded. If the learner actually reviews on 17 March, that is the recorded review date. A later maintenance due date can be computed from 17 March based on actual observed performance, not from the missed 15 March milestone.

### 3.6 Interleaving without premature difficulty

During initial acquisition, guided practice on a single concept can help establish its basic operation. After that, mix problems that require choosing different approaches. For example, mix duplicate existence, contiguous range questions and sorted search only after their prerequisites are available. Hide pattern tags before the attempt when selection is the skill being assessed; keep the tags in F11 or in a reviewer-only index. Reveal them afterward for feedback. Mixing tasks does not mean attempting a graph proof before learning graphs.

Use short retrieval prompts for definitions and invariants, full code exercises for implementation, and unseen variants for transfer. If selection fails while implementation of a named pattern succeeds, schedule an untagged discrimination exercise rather than another labelled repetition. If implementation fails despite selecting correctly, schedule a small coding and trace task instead.

## 4. Error-analysis and independent reattempt workflow

### 4.1 Before the first attempt

Assign the stable F11 problem ID and create the contract and source record. Identify whether the task is original, previously seen, externally sourced, or restricted. Record the permitted resources, problem version, expected artifact and time conditions. Use a separate attempt ID per actual session; a correction to an existing attempt is a revision, not a new independent attempt.

Keep solution material, hints and expected outputs that reveal the answer separate from the independent workspace. You may use the problem statement and permitted language resources, as declared by the exercise. In a no-AI assessment, do not ask an assistant to derive, code, debug or verify your solution during the independent phase. After submission, use feedback to identify gaps; record this as a separate assisted or guided phase.

### 4.2 Attempt, observe and preserve

Start from a blank implementation where the objective is independent reconstruction. Write a contract, baseline, candidate and proof outline before optimizing. Save the original attempt, including incomplete or incorrect work. Record expected output from the contract or independent oracle, actual output, execution command/revision and the exact valid input where possible. For conceptual errors, preserve the precise claim and counterargument. If information is confidential, store only permitted minimal metadata and recreate an original analogous task for local verification.

An observed mismatch is not automatically an implementation failure. Inspect the proposed algorithm and assumptions first, then trace the code. Distinguish `not-assessed` from an attempt with a confirmed defect. Record elapsed time if meaningful, separating assessment time from algorithm runtime.

### 4.3 Investigate and repair

Use the following sequence rather than guessing a root cause:

```text
Observed mismatch
    -> validate input and expected result against contract
    -> reproduce with the saved revision
    -> reduce to a discriminating counterexample
    -> identify the first invalid assumption or state transition
    -> test competing explanations
    -> record supported cause(s) or keep cause pending
    -> correct reasoning and implementation
    -> retain regression and rerun relevant checks
    -> plan delayed independent recall and transfer
```

For an invalid expected answer, correct the expected value transparently with independent reasoning; do not change the expectation merely to make a candidate pass. For a false invariant, modify the design or restrict the contract only when the actual problem permits it. For a performance error, re-derive costs and measure the appropriate workload; a benchmark does not prove correctness. For suspected conceptual gaps, use an explanation or new small task to test the hypothesis rather than attributing intentions from a code diff.

### 4.4 Link correction to a measurable preventive check

A useful action is specific enough to execute and verify. Compare these two records:

| Weak entry | Stronger entry |
|---|---|
| Study hashing again. | Explain equality/hashability assumptions, derive expected and worst-case cost, and solve a new contract without claiming guaranteed linear time. |
| Fix loop. | Trace the first excluded endpoint, correct the bounds, retain empty/singleton/last-position regression tests. |
| Practise more. | Solve an untagged problem under the changed memory restriction and justify the rejected candidate before coding. |
| Be faster. | Run an authorized timed practice task with a baseline-first time plan; record where time was spent and correctness at submission. |

A regression test checks whether a previously observed software failure has been addressed. A transfer task checks whether the learner can apply the principle beyond that case. Both are useful; neither replaces the other. A test passing on a worked implementation is not evidence that the learner independently fixed it.

### 4.5 Independent attempt classifications (reuse F11)

| Label | When to use |
|---|---|
| `independent-unseen` | No prior solution exposure to that task and no disallowed assistance during the attempt. |
| `independent-recall` | Prior exposure to the task, but the current reconstruction is unaided under the declared rules. |
| `assisted` | Substantive assistance, hints or external solution support was used; record when and what. |
| `worked-demonstration` | An instructional example was studied or followed. |
| `not-assessed` | No verified actual performance evidence or conditions are insufficiently known. |

Do not use `independent-unseen` for a problem already solved with AI, even if the later attempt is from memory. A new variant may be independent-unseen if its solution has not been exposed and the conditions are satisfied. If a holdout solution leaks, retire that item as an unseen assessment, retain its exposure history and select a replacement. Do not delete the contaminated attempt to make a report look better.

### 4.6 Record lifecycle and closure

Use common F01 document status (`draft`, `checked`, `blocked`, `approved`) for record review, separately from attempt outcomes and error lifecycle. Approval of an accurate log does not certify the learner. An individual error may be `open`, `cause-pending`, `repair-verified`, `reassessment-pending`, or `closed`; reopen it if later evidence contradicts closure. These lifecycle labels are proposed for this template.

Closure requires a supported cause or explicitly justified residual uncertainty, verified corrective work, a retained relevant regression/preventive check, delayed independent recall and transfer evidence at the appropriate scope. If a task only evaluates a definition, use an appropriate new conceptual example rather than forcing irrelevant code. If a significant root cause is unknown, keep the issue open even if a workaround succeeds. For recurring errors, link new occurrence IDs to the original error family, preserve each date and evidence, and investigate whether the underlying cause is the same. No count of reviews or days automatically closes an error.

## 5. Reusable blank spaced-repetition and error-log template

### 5.1 How to use the schema

Copy this template into your practice workspace; do not fill in the canonical curriculum file. Use the same stable problem ID as F11 and unique attempt, error and review IDs. Suggested filenames in an optional practice directory are `review-plan.md`, `attempts.md`, `error-log.md` and `reassessment.md`. You may keep them as sections in one file when the exercise is small. This is not a new mandatory directory in the curriculum tree.

R denotes a required field; O denotes optional. Use `N/A — reason` for genuinely inapplicable fields; use `Pending — owner — next check` for unknown or unavailable required evidence. Do not mark an unknown cause or future result N/A. Author/date, record version, status, contract reference, artifact/evidence path and verification method/result are common record fields. For execution claims also record the environment and implementation revision or code hash; link existing F12 evidence instead of copying it unnecessarily. The person or role responsible for a task is not an approver unless an actual approval has been recorded.

### 5.2 Full reusable template

Copy the following block. Repeat the occurrence, review and corrective-work tables as necessary; retain old rows when updating the record. Fields marked required can be filled progressively as evidence becomes available.

```markdown
# Spaced repetition and error log — [problem ID or learning item ID]

## A. Identity, source and scope
- R Record ID / schema version:
- R Author / actual creation date / last updated:
- R Record status (draft / checked / blocked / approved):
- R Stable F11 problem ID and version / contract reference:
- R Owner module and learning objective / skill being reviewed:
- R Source/permission and exposure history (link F11):
- R Initial practice date D0 (actual, or explicitly illustrative):
- R Assessment conditions / permitted resources / assistance rules:
- R Evidence directory or record references:
- O Primary and secondary pattern tags (hide during unseen selection tasks):
- O Reviewer / authorized retention horizon:

## B. Review schedule and history
- R Scheduling policy: default D0 offsets or adaptive rule:
- R Next due date (or pending + owner + next check):
- R Schedule version and reason for change:

| Review ID | Plan version | Due date | Actual date | Task/scope | Attempt ID | Outcome | Evidence reference | Next action |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

- R Superseded dates / missed dates / reasons (retain earlier plan):
- O Estimated session duration / priority:

## C. Actual attempts (one row per actual session)
| Attempt ID | Date | Task ID/version | Attempt classification | Assistance detail/time | Result and verification status | Artifact/revision |
|---|---|---|---|---|---|---|
| | | | | | | |

- R Prior exposure / allowed tools and actual tool use:
- R Environment and command/test result if executed (link F12):
- R Independent expected output / contract / proof / cost / test references as applicable:
- O Time spent / confidence before checking / reviewer:

## D. Error occurrence (repeat for each meaningful error)
- R Error ID / related error family / problem and attempt reference:
- R Actual observed date (or label example/simulation):
- R Primary error category; O secondary categories:
- R Exact expected behavior or claim and contract reference:
- R Exact actual observed symptom:
- R Minimal valid input / trace / reproducibility steps, if applicable:
- R Implementation revision / environment / evidence path, if executed:
- R Hypothesis (or confirmed cause) and evidence:
- R Competing explanation / remaining uncertainty / next diagnostic check:
- R Lifecycle status:
- O Severity / recurrence impact / time to detect:

## E. Correction and prevention
- R Error ID and corrective action / owner:
- R Relevant prerequisite or lesson:
- R Acceptance criterion for the correction:
- R Regression or preventive check, including expected outcome:
- R Correction revision / actual verification method and result (or pending):
- R Transfer task ID or selection criteria / exposure conditions:
- R Next independent review date and task scope:
- O Alternative solution / rejected approaches / cost trade-offs:

## F. Delayed recall, transfer and reassessment
| Check | Task ID | Actual date | Classification | Required evidence | Observed outcome | Status |
|---|---|---|---|---|---|---|
| Delayed independent recall | | | | | | |
| Materially changed task | | | | | | |
| Owner-level reassessment, if applicable | | | | | | |

- R Original error recurrence / new observations:
- R F13 dimension/gate and reassessment reference (if applicable):
- R Closure/progression decision with evidence and remaining blockers:
- R New review date or maintenance plan:
- O Reviewer feedback / additional notes:

## G. Weekly or module-level trend review
- R Review window and scope:
- R Eligible completed independent attempts / assessed results (denominator):
- R Recurring error family IDs and observed occurrence counts:
- R Pending / overdue / blocked items, reported separately:
- R One or two priority gaps and next corrective tasks:
- R Source and assistance integrity check:
- R Review method/result / next action:
- O Other metrics with definitions and denominators:
```

### 5.3 What each section contributes

| Section | Why it exists | Common verification question |
|---|---|---|
| A | Gives the record identity, scope, contract and exposure boundary. | Is this the same problem and version that the evidence describes? |
| B | Records planned and actual timing without rewriting history. | Did a review actually occur, and why did the next date change? |
| C | Distinguishes original attempts, corrections and independent re-solves. | Was assistance allowed and accurately recorded? |
| D | Makes a mistake reproducible rather than speculative. | Can someone else identify the exact mismatch and validate the cause? |
| E | Connects the mistake to concrete prevention and acceptance. | Does the proposed check detect the same failure mechanism? |
| F | Separates repaired code from retained competence and transfer. | Can the learner still do the work independently under changed conditions? |
| G | Converts individual errors into focused learning priorities. | Which recurring weaknesses warrant action, and what does the denominator mean? |

### 5.4 Compact record for a small practice task

Use a compact record for a single simple exercise. Expand it when the cause is ambiguous, an error recurs, multiple constraints matter or a module gate depends on the evidence. The compact format must not conceal missing mandatory evidence.

```markdown
Problem ID/version + F11 reference:
Record ID/version / author / actual date / status:
Attempt ID/date / classification / assistance / permitted resources:
Contract and scope / evidence path:
Observed mismatch (expected vs actual) / valid input or claim:
Error ID / category / cause + evidence or pending diagnostic check:
Correction + preventive regression / verification result or pending:
Execution environment + revision if reporting execution:
Next review due / actual date and outcome when completed:
Fresh transfer task and evidence / lifecycle and closure status:
F13 gap or owner gate reference if applicable:
```

If a clean attempt reveals no meaningful error, state `no new error observed in assessed scope`; do not create a fictitious error. Still record the attempt, evidence, review plan and relevant transfer requirement. Absence of a new recorded error is not proof that all weaknesses are gone.

## 6. Completed representative record — DSA-DEMO-001

### 6.1 Evidence boundaries and identity

This record preserves the roadmap's example dated 13 December 2026. The failure is a reproducible algorithm counterexample, not an observed mistake by the learner. F10 documents the same counterexample and F12 supplies a checked implementation and tests. The review dates and future tasks are illustrative. No real learner attempt, attendance, score, independent success or approval is claimed.

| Field | Completed example |
|---|---|
| Record ID / schema | `DSA-DEMO-001-REV-DEMO`, 1.0 |
| Author / date | Instructional demonstration, 2026-12-13 (illustrative date from roadmap) |
| Document status | Checked as a worked example; no learner approval |
| Problem ID / contract | `DSA-DEMO-001`, original duplicate-existence contract, F02 and F11 |
| Learning objective | Choose a valid pattern from the actual ordering and mutation constraints. |
| Source / exposure | Original curriculum exercise; solution already exposed in worked examples. |
| Attempt classification | `worked-demonstration`; actual learner performance `not-assessed`. |
| Permissions and conditions | Authorized local learning exercise; future independent reviews use no AI/solution notes during the attempt. |
| Evidence references | F02 correctness, F04 oracle, F05 complexity, F10 CE-01, F11 provenance, F12 tests. |
| Retention horizon | Suggested 30-day initial review cycle, then maintenance as needed. |

Contract: given an ordinary Python list of exact integers (excluding `bool` and custom list subclasses at the checked boundary), return a Boolean indicating whether there are different positions with equal values. Preserve input order and contents; no sortedness assumption; empty/singleton return `False`. The trusted core assumes valid input and no concurrent mutation. No change to the original contract is authorized by this record.

### 6.2 Observed error and verified cause

| Field | Completed example |
|---|---|
| Error ID | `DSA-DEMO-001-ERR-01` |
| Family | `PATTERN-PRECONDITION-ORDER` (local illustrative family ID) |
| Linked occurrence | F10 CE-01, worked demonstration |
| Primary / secondary category | Pattern / constraint |
| Expected | `True` for `[2,4,2]`; equal values at indices 0 and 2. |
| Actual | Adjacent-only scan returns `False`. |
| Code-level hypothesis | Candidate skips nonneighbor pairs without a guarantee that equal values are adjacent. |
| Evidence | Trace and known-answer counterexample below; F10's executable demonstration. |
| Confirmed code-level cause | The arbitrary-order contract permits separated repeats; the adjacency-only algorithm never compares indices 0 and 2. |
| Learner conceptual cause | Pending / not assessed; a learner's reason for choosing the pattern has not been observed. |
| Lifecycle | `reassessment-pending` for the illustrative learning plan; actual learner closure not assessed. |

Trace of the defective broad candidate:

| Comparison | Values | Equal? | Result so far |
|---|---|---|---|
| (0, 1) | 2, 4 | No | No match found |
| (1, 2) | 4, 2 | No | No match found |
| End | Nonneighbor pair (0, 2) unexamined | — | Returns `False` |

The expected result follows directly from the contract; it does not depend on the set implementation. The counterexample has minimal length for this failure: lists with zero or one element cannot contain a duplicate, and a duplicate in a two-element list must be adjacent. That establishes minimal length, not a unique choice of values.

The adjacent scan is valid if the input is sorted in nondecreasing order: equal endpoints force the elements between them to be equal, so a duplicate entails an adjacent equal pair. The unsorted input is a counterexample to the broad claim, not to the sorted-only claim. The correction must either use a method that handles arbitrary order, or establish sortedness without violating the original mutation and resource constraints.

### 6.3 Corrective and preventive work

| Item | Completed example |
|---|---|
| Corrective action | Select the set scan from F02/F10, or a valid sorted-copy plus scan alternative when allowed. |
| Reason | A set records previously processed values regardless of order. A sorted copy groups equal values without mutating the original list. |
| Correctness obligation | At each continuing iteration, processed values are distinct and `seen` contains exactly those values; early match witnesses a duplicate; finite scan terminates. |
| Cost obligation | Expected linear core time under expected constant-time membership/insertion and bounded-size operations; worst-case hash collisions can yield quadratic time; linear auxiliary entries. Do not assume guaranteed linear time. |
| Validation distinction | Checked public wrapper adds a full valid-input scan and rejects invalid inputs explicitly; core proof assumes valid inputs. |
| Alternative trade-off | Pair enumeration uses constant auxiliary working units under the stated model, but quadratic worst-case comparisons. Sorted-copy scan uses extra storage and sorting work. |
| Preventive checklist | State sortedness and mutation constraints before eliminating any pair; test separated repeats and independently expected values. |
| Regression | `[2,4,2] → True`, retain nonmutation check; also `[] → False`, `[2,4,6] → False`, `[0,0] → True`. |
| Verification evidence | F10 CE-01 and F12 verified tests; these are instructional code checks, not independent learner results. |
| Next transfer target | First repeated-value index, with a separately specified contract and fresh implementation. |

Set-scan reasoning: for `[2,4,2]`, the set before index 0 is empty; before index 1 it contains 2; before index 2 it contains 2 and 4. Membership at index 2 establishes the earlier witness. This is not a proof from three examples alone: the invariant and exit reasoning above generalize under the stated model. See F02 for the full proof and F05 for cost derivation. The earlier benchmark F03 measures a particular local workload, not a universal speed or memory guarantee.

### 6.4 Review plan and actual attempt history

| Review ID | Planned date | Planned activity | Actual date / outcome |
|---|---|---|---|
| DEMO-D1 | 2026-12-14 | Retrieve contract; explain why adjacency fails. | Pending / not assessed |
| DEMO-D3 | 2026-12-16 | Reconstruct familiar solution independently; prove and test. | Pending / not assessed |
| DEMO-D7 | 2026-12-20 | Attempt first repeated-value index with changed output. | Pending / not assessed |
| DEMO-D14 | 2026-12-27 | Mix eligible untagged tasks; justify pattern selection. | Pending / not assessed |
| DEMO-D30 | 2027-01-12 | Delayed re-solve and a fresh variant; review error recurrence. | Pending / not assessed |

These are the original D0-relative illustrative dates; if real practice occurs on another date, create an actual plan anchored to that date. The first scheduled entry is not evidence of a completed review. No actual learner attempt IDs are assigned here. The demonstration may be linked to the F11 instructional history; a later learner creates their own attempt IDs and retains prior exposure. Do not label the familiar duplicate task independent-unseen.

### 6.5 Independent transfer requirement and closure decision

Transfer task specification (do not view a solution before attempting): given the same admissible list, return the smallest index `j` for which an earlier index `i < j` has the same value; return `None` if no such index exists. Preserve input order and contents. Decide whether to expose a checked public boundary and state that contract. Derive a new baseline, proof, time/space costs and independently expected tests. A Boolean duplicate detector does not satisfy this changed output contract. The implementation and proof are intentionally omitted.

This task has been suggested in previous files. If you have already seen its solution, it may support recall but is not an unseen holdout; ask an authorized reviewer to select a distinct unexposed task for the required fresh-transfer check. Merely reading the task specification is not exposure to its solution, but record any actual hints or worked answers.

| Closure requirement | Current evidence |
|---|---|
| Code-level cause identified | Worked demonstration verifies invalid adjacency assumption. |
| Corrected algorithm and regression verified | Prior instructional examples support the correction; learner implementation not assessed. |
| Delayed independent recall | Pending. |
| Independent material transfer | Pending. |
| F13 reassessment / module gate | Pending / not assessed; no scores assigned. |
| Final decision | Do not claim learner mastery or close a real learner error based on this record. |

## 7. Practical workbook — applying the template

### 7.1 Guided activity G1: distinguish symptom and cause

Read the contract in §6, then write the expected output for `[2,4,2]` before inspecting any algorithm. Trace the adjacent-only method. Compare the observed mismatch with the actual code-level explanation. Record it in a copy of §5.2. Mark any learner-specific cause pending unless you have evidence from your own explanation. Add a regression that checks separated equal values. For actual local execution, reuse the F10 lab and F12 verification suite rather than copying another complete implementation into this administrative file. Record the real command, environment, revision and observed result.

### 7.2 Guided activity G2: calculate and revise a schedule

Use a fictional initial date of 28 February 2028, a leap year. Calculate the five D0-relative dates, then compare with the following check: 29 February, 2 March, 6 March, 13 March and 29 March. The intervals still have gaps of 1, 2, 4, 7 and 16 days. Suppose the 2 March review is assisted; propose a next-day independent review (3 March), preserve the superseded plan, and explain why the assistance cannot count as independent recall. This checks calendar handling and decisions, not learner retention.

### 7.3 Guided activity G3: distinguish an algorithm defect from a test defect

A fictional learner writes a valid set scan but the test expects `True` for `[1,2,3]`. The contract is duplicate existence. The candidate returns `False`. Before changing the implementation, inspect the specification and the input: no two positions contain equal values. The expectation is wrong. Log this as a testing error, correct the expected output transparently, retain the input and run other independent cases. Do not claim the original code was faulty merely because the test failed. Ask what additional tests could detect an actual duplicate-detection bug.

### 7.4 Guided activity G4: interpret an assisted result

A fictional learner selects a suitable candidate independently but receives a substantive hint about when to update its state. The final code passes. Record the original independent partial attempt and the assisted continuation accurately, without counting them as two independent solved problems. Link the hint to the state-update gap. Plan a delayed familiar reconstruction and a material variant. Do not issue a readiness pass based on the assisted final code.

### 7.5 Guided activity G5: prioritize two recurring error families

The following fictional week contains six assessed independent attempts. One may contain more than one error family; an occurrence means one recorded family within an attempt for this summary, not every failing assertion.

| Attempt | Result | Primary or linked error families |
|---|---|---|
| W01 | Fail | Constraint, complexity |
| W02 | Pass | None observed |
| W03 | Fail | Constraint |
| W04 | Pass | None observed |
| W05 | Fail | Complexity |
| W06 | Pass | None observed |

There are three passing attempts out of six (50%), two attempts with a constraint error and two with a complexity error (each 2/6, about 33.33%). Four family occurrences across three failed attempts do not imply four failed attempts. If another attempted task was assisted, keep it in a separate assistance group rather than adding it to the independent denominator. If three scheduled reviews never occurred, report three overdue or pending items separately.

Proposed corrective priority: contract and applicability checks before coding, followed by conditional cost-model reasoning. Assign a fresh problem and a changed-constraint variant, then link actual outcomes to F13. These illustrative counts describe this small sample, not a stable mastery rate or a forecast.

## 8. Advanced application and engineering relevance

### 8.1 A practice bank is an evidence system, not a list of answers

As you accumulate problems, separate the index of problems from the history of attempts. The index stores stable problem IDs, source/permission, contract version, prerequisite and pattern tags. The attempt history stores actual dates, task variant, assistance, outcome, evidence and errors. A schedule is a view of upcoming review obligations derived from those histories; it should not overwrite them. One problem may have many attempts, one attempt may expose several errors, and a recurring error family may span many problems.

This structure supports focused queries: which prerequisite blocks several items, which pattern families are frequently confused, and which old errors have not yet passed transfer checks? The owner of consolidated practice is DSA 37; its question-bank slots are not automatically solved problems. Do not infer the number or difficulty of actual completed questions from a slot manifest.

For mixed practice, create a small set of eligible tasks, preserve their hidden taxonomy in a separate reviewer index and expose only permitted statements during the independent attempt. A previously studied problem can serve as a recall task; a materially different problem whose solution has not been seen can serve as an unseen transfer task. Keep fresh assessment items separate from instructional examples and avoid using holdout tasks as repeated drills.

### 8.2 Workload and prioritization

Start with a sustainable session plan. For example, if you have 45 minutes, you might spend 10 on due retrieval, 25 on one substantive implementation and verification, and 10 on error review and scheduling. This division is illustrative. If the fresh task needs more time, adjust the allocation rather than sacrificing essential correctness checks. A short focused review and an honest pending entry are better than many marked-complete items without evidence.

Prioritize unresolved critical correctness and integrity errors, prerequisites blocking multiple downstream skills, repeated pattern-selection failures, then ordinary maintenance reviews. Within a priority tier, overdue and soon-due reviews are useful ordering signals. Do not let a long backlog drive massed superficial repetition; combine repeated family errors into one focused corrective session while preserving individual occurrences. Separate tasks that are blocked by unavailable prerequisites or permissions so they do not consume the entire review queue.

| Situation | Useful review choice | Avoid |
|---|---|---|
| Many due familiar tasks, all previously verified | Short retrieval checks plus a sampled full implementation | Reading every previous solution and marking it done |
| Critical proof or implementation defect | Targeted correction and a fresh relevant check | Increasing score or interval without a fix |
| Repeated confusion between two patterns | Untagged discrimination tasks with contrasting applicability | Twenty repetitions of the same named pattern |
| Confident recall but weak transfer | Changed constraints/output, independent candidate choice | Treating confidence as skill evidence |
| A new advanced topic is not yet taught | Review accessible prerequisite and defer advanced item | Penalizing a learner for material outside declared scope |

### 8.3 Evidence-based metrics and limitations

A compact weekly review can use the following metrics, always with the date window, task scope, assistance policy and denominator. These describe the recorded sample only; they are not substitutes for F13's readiness requirements.

| Metric | Definition | Limitation |
|---|---|---|
| Independent recall success | Passing assessed independent-recall attempts divided by all assessed independent-recall attempts in scope. | Does not measure unseen transfer. |
| Independent transfer success | Passing assessed fresh transfer attempts divided by all assessed eligible independent transfer attempts. | Task difficulty and novelty must be comparable or separately reported. |
| Error-family frequency | Number of assessed attempts containing the given family divided by assessed attempts in scope. | One attempt can contribute to multiple families; percentages need not sum to 100%. |
| Review completion | Due review instances actually completed in the defined window divided by due instances in that same cohort. | Completion measures scheduling, not success; declare how late/superseded items are handled. |
| Recurrence after repair | New observed occurrences of a previously repaired family in a defined post-repair scope; optionally divide by eligible assessed attempts. | Absence of recurrence without appropriate exposure is weak evidence. |
| Pending evidence count | Planned or required checks lacking valid observations. | Not a failure rate; some checks may be blocked. |

Use counts alongside ratios. If the denominator is zero, report `not applicable — no eligible assessed attempts` rather than a zero or 100% success rate. If verification is incomplete, report the incomplete items separately. Keep the unit of analysis consistent: attempts are not unique problems, and assertions are not attempts. Do not use the best historical attempt alone as a current competency measurement. Confidence (optional self-report) can help identify mismatches between perception and performance, but must never determine mastery. Compare similar scopes and difficulty bands before interpreting trends. Changes to task difficulty, assistance, environment or test quality can invalidate comparisons.

### 8.4 Applications beyond interview preparation

The record supports engineering habits that are useful beyond coding exercises. In production engineering, teams investigate observed failures, document contributing causes, assign corrective actions and verify effectiveness. A learning error log is a smaller, personal analogue of this feedback process, not a full incident management system. Focus on evidence and improvement, not blame. Real incidents require the organization's authorization, security, privacy and operational procedures.

| Engineering context | Example of a recurring defect | Useful practice evidence |
|---|---|---|
| Software engineering | Off-by-one iteration or accidental mutation | Boundary regression, invariant and fresh contract variant. |
| Backend engineering | Cache eviction/order invariant is violated | Model operation sequence against a simple reference; vary capacity. |
| Data engineering | Deduplication assumes event order that the source does not promise | Test separated repeats, out-of-order synthetic events and valid key semantics. |
| Machine learning engineering | Top-k tie handling differs from the evaluation contract | Independent exact reference and tie-aware expected behavior. |
| AI engineering | Retrieval quality deteriorates after an index/metric change | Verify exact reference, recall definition, workload and evaluation scope; do not equate overlap with answer quality. |
| AI infrastructure engineering | Resource-aware scheduling violates a capacity or dependency constraint | Check feasible schedules, capacity accounting and a distinct workload. |

These are proposed practice contexts, not measured production incidents. Use F14 for role prioritization, and F03 for measured performance where a resource claim changes a decision. Apply the specialist concepts only after the relevant modules. Never put credentials, customer data, private interview statements or proprietary production traces into an unsecured learning log. Synthetic examples and permitted references are usually sufficient for learning. If a private incident is used with authorization, keep its protected evidence in its approved system and record only permitted references.

### 8.5 AI-assisted learning without skill substitution

AI can help explain a concept, review an existing attempt, suggest a discriminating test, or challenge an analysis after the independent phase. It cannot supply evidence that you independently derived the answer. Preserve your original code and tests before asking for help. Review any generated changes, ensure no meaningful tests were removed or weakened, independently inspect the contract and rerun relevant verification. Record the assistance in F11 and this log. Schedule a later no-AI reconstruction and an unexposed transfer task; do not label the generated solution as your own unaided success.

In a real assessment, the actual rules determine permitted tools. The curriculum's practice approach does not authorize AI, internet searching, collaboration or access to confidential tests in an assessment. If an answer was exposed inadvertently, record the contamination and replace the holdout. If permission to store source material is unknown, avoid copying it into the log.

### 8.6 Integrating all 15 shared files

Use evidence links rather than copying complete proofs, code or reports into the log. The following map preserves the original filenames and their responsibilities. It also makes the record navigable when the stage is used from a local repository.

| File | What F15 receives or contributes |
|---|---|
| [F01 README.md](README.md) | Shared workflow, status/evidence conventions and scope. |
| [F02 algorithm-template-and-correctness-proof-template.md](algorithm-template-and-correctness-proof-template.md) | Contract, proof defect, invariant and corrected reasoning. |
| [F03 applied-algorithm-benchmark-template.md](applied-algorithm-benchmark-template.md) | Measurement evidence for resource-related errors and limitations. |
| [F04 brute-force-oracle-and-differential-testing-template.md](brute-force-oracle-and-differential-testing-template.md) | Reproducible mismatch, independent oracle, reduced case and regression. |
| [F05 complexity-and-constraint-analysis-template.md](complexity-and-constraint-analysis-template.md) | Cost-model and budget reasoning; target complexity drills. |
| [F06 interview-mock-scorecard-template.md](interview-mock-scorecard-template.md) | Observed mock weaknesses, assistance and next mock. |
| [F07 lesson-teaching-and-practice-standard.md](lesson-teaching-and-practice-standard.md) | Learning objectives, guided-to-independent progression and feedback. |
| [F08 online-assessment-review-template.md](online-assessment-review-template.md) | Permitted verdict, diagnostic reproduction and authorized reassessment. |
| [F09 original-to-redesigned-migration-register.md](original-to-redesigned-migration-register.md) | Approved curriculum-change references if an owner moves; no historical assumptions. |
| [F10 pattern-recognition-and-counterexample-template.md](pattern-recognition-and-counterexample-template.md) | Applicability conditions, rejected candidates and counterexamples. |
| [F11 problem-record-and-source-attribution-template.md](problem-record-and-source-attribution-template.md) | Stable problem ID, source/permissions, exposure, attempt history and evidence index. |
| [F12 python-reference-implementation-and-test-template.md](python-reference-implementation-and-test-template.md) | Code/test revisions, environment, commands and executed results. |
| [F13 readiness-rubric-and-remediation-template.md](readiness-rubric-and-remediation-template.md) | Competency gap, corrective criteria, fresh reassessment and progression decision. |
| [F14 role-specific-preparation-template.md](role-specific-preparation-template.md) | Role-relevant practice priorities and preparation horizon. |
| F15 spaced-repetition-and-error-log-template.md | Retention history, error families, scheduled reviews, transfer and corrective evidence. |

The stage tracker and module completion gates consume this evidence. F15 records local practice; it does not alter the curriculum tree, replace F09 or authorize a new gate. An old attempt's proof is valid for the old contract only; if a task version changes, check what remains relevant and create a new record version rather than silently attaching old results to a new requirement.

## 9. Common mistakes, troubleshooting and independent exercises

### 9.1 Common mistakes and corrective actions

| Mistake | Why it is misleading or harmful | Corrective action |
|---|---|---|
| Rereading code and marking a recall pass | Recognition does not demonstrate reconstruction. | Close notes and derive code in a blank editor. |
| Scheduling cumulative gaps of 1, 3, 7, 14 and 30 when using the default | The final review would be 55 days from D0, not 30. | Distinguish offsets from gaps; record actual dates. |
| Marking a missed review failed | No attempt was observed. | Use pending/overdue, and log actual date when it occurs. |
| Recording a future plan as completed | Invents performance evidence. | Keep outcome pending until verified. |
| Re-solving the same exposed answer as unseen | Overstates novelty. | Use independent-recall and select another unexposed variant. |
| Hiding an AI hint or changing the original attempt | Breaks provenance and independent assessment. | Preserve history, label assistance and reassess independently. |
| Labelling every symptom a coding bug | May conceal an invalid algorithm or test expectation. | Check contract, design, expected answer and trace before fixing. |
| Claiming the root cause without reproduction | A plausible explanation is not verified evidence. | Keep hypothesis pending and specify a discriminating check. |
| Removing a failing test after a repair | Loses evidence and weakens verification. | Retain a valid regression; correct faulty expectations transparently. |
| Closing an error immediately after a guided fix | Does not establish delayed independent competence. | Schedule recall and transfer; apply closure criteria. |
| Logging every typo or repeated assertion as a separate gap | Adds overhead and distorts priorities. | Record meaningful families and occurrences with clear counting rules. |
| Practising only tagged problems | The label gives away the strategy. | Use eligible untagged mixed tasks after initial learning. |
| Treating speed as the only quality measure | May hide wrong outputs or violated constraints. | Verify contract, proof, costs and tests before time optimization. |
| Treating missing evidence as zero or automatic success | Confuses observation with absence of assessment. | Keep pending separate; use F13 for anchored assessment. |

If forgetting persists, reduce task complexity, revisit the smallest prerequisite that explains the failure, and shorten the review interval. If you recall code but cannot explain its invariant, practise an explanation and trace before another implementation. If recall succeeds but transfer fails, compare two similar-looking problems with different enabling conditions. If repeated practice still does not resolve a gap, seek feedback on an actual attempt, record the help and then reattempt independently.

### 9.2 Independent exercises — do not consult solutions before attempting

**I1 — Calendar and schedule history.** Create a default five-milestone plan for a fictional practice date near a month boundary of your choice. Show offsets and successive gaps. Invent an explicitly synthetic failed review and a missed review, then update the next due date without overwriting the original plan. Verify the date arithmetic independently. Acceptance: correct calendar dates, no fabricated actual learner performance, and interval changes linked to evidence.

**I2 — Independent delayed recall.** After studying a small eligible algorithm, save your initial attempt and set an actual next-day review. On that day, reconstruct the contract, baseline, candidate, invariant, cost and code without notes or AI, within the declared permitted resources. Derive expected values, run relevant tests and record the actual outcome. Acceptance: independently produced artifacts, correct reasoning and verified behavior; if assistance is needed, record it and schedule another independent check. A same-session attempt is useful preparation but does not satisfy the delay.

**I3 — Diagnose a real local failure.** Choose one actual meaningful bug from an authorized practice attempt. Record its exact observed behavior and smallest known valid failing input. Form two plausible explanations if reasonable, then use a discriminating check to narrow the cause. Correct the issue, retain a regression and rerun relevant tests. Acceptance: reproducible evidence, justified cause or honestly pending uncertainty, no weakened tests and a concrete prevention action. If no genuine defect exists, ask a reviewer to provide an intentionally defective practice artifact and label it as such; do not invent a personal failure.

**I4 — Changed contract.** Use the first repeated-value index task in §6.5 if you have not already seen its solution. Otherwise select an unexposed related variant with a reviewer. Work from the new contract, derive a baseline and candidate, prove the result and analyze costs. Verify independent expected values and any relevant oracle or properties. Acceptance: correct new output semantics, no hidden mutation, correct cost assumptions and recorded independent evidence. Do not merely return the Boolean result from the known solution. No implementation or solution is supplied here.

**I5 — Mixed untagged practice.** After studying at least two eligible pattern families, select several original or authorized tasks with their labels hidden during the attempt. Include a pair of similar-looking tasks for which a structural assumption differs. Explain the enabling condition and reject a wrong candidate before coding. Acceptance: valid independent candidate choices, verified results and a specific error-family review if a pattern is confused. Keep any previously exposed solutions out of the unseen holdout set.

**I6 — Weekly error audit.** Use your actual records for a declared review window. Count eligible independent attempts, passes and recurring families, report pending and assisted items separately, and identify one or two corrective priorities. If you have no records yet, use a clearly labelled synthetic practice table and do not infer your actual competency. Acceptance: valid denominators, accurate assistance and provenance, targeted remediation and a fresh reassessment plan linked to F13.

Do not open a solution to these exercises during independent work. The acceptance criteria state what evidence is needed, not a complete solution. A reviewer may provide feedback after submission; preserve the original attempt and classify subsequent assistance accurately.

## 10. Mastery verification, remediation and progression

### 10.1 File-level mastery gates

At orientation, explain the method, create a small initial record and arrange the first delayed review. Delayed performance cannot be certified before a delayed attempt occurs. Treat that part of the working mastery gate as pending until actual evidence exists, without confusing it with administrative authoring completion. At later module exits, apply the owner gate and F13; this file does not impose a competing score threshold.

| Gate | Objective | Observable acceptance evidence |
|---|---|---|
| M1 | LO1 — Understand learning methods | Correctly distinguish recognition, retrieval, spacing, interleaving and transfer on a new example. |
| M2 | LO2 — Plan and adapt review | Correct D0-relative dates, actual-vs-planned history and justified shorter/longer interval decisions. |
| M3 | LO3 — Diagnose an error | Reproducible mismatch, valid expected value, explicit hypothesis and supported cause or pending check. |
| M4 | LO4 — Correct and prevent | Specific correction, acceptance criterion, meaningful regression/preventive check and verified result. |
| M5 | LO5 — Maintain traceability | Stable IDs, source/permissions, retained attempts, truthful assistance labels and evidence references. |
| M6 | LO6 — Recall and transfer | Actual delayed independent recall and independently verified distinct-task transfer under the applicable scope. |
| M7 | LO7 — Audit and remediate | Correctly scoped recurring-error analysis, targeted corrective task and F13 reassessment plan/results as required. |

Mark each as pass, fail or pending with evidence. For the working F15 gate, all applicable requirements must pass; do not treat a pending required check as completed. If a specific exercise is out of scope, explain why and follow the owner requirements. Missing historical curriculum materials are a curriculum approval issue, not an observed learner failure. Keep these decisions separate.

### 10.2 Relationship to F13 and the shared-standards completion gate

A repeated error should inform the appropriate F13 dimension: for example, an unverified hash complexity claim relates to R5, invalid pattern transfer relates to R7, and weak regression design relates to R6. The F13 full-module proposed target remains at least 19/24 with all eight dimensions assessed and at least 2 each, all five critical gates C1–C5 passing and actual owner requirements met. It is not replaced by error counts, calendar completion or an average of recall percentages. For partial practice, follow F13's partial-scope rules and never extrapolate a partial subtotal to 24. Use fresh main and changed-constraint tasks when required; known-answer replay alone cannot pass the fresh-task transfer gate.

For initial shared-standards completion, the governing roadmap requires all six applicable orientation checks: file navigation/ownership, an independent small problem evidence packet, benchmark interpretation, illustrative mock/OA and integrity/role awareness, honest inventory review, and lesson/readiness review with fresh beginner work. Discrete mathematics readiness is separately checked in the DSA overview. F15 contributes the error/review evidence; it does not assert that the remaining checks have occurred. Advanced proof and specialist algorithms remain deferred to their owners.

### 10.3 Progression and maintenance decisions

| Actual evidence | Decision |
|---|---|
| Schedule prepared but no delayed review | Orientation planning evidence only; delayed mastery pending. |
| Worked correction succeeds but independent recall fails | Keep learning issue open; target prerequisite and shorten interval. |
| Familiar reconstruction succeeds but distinct variant fails | Retention evidence for assessed task; transfer gap remains; practise selection. |
| Both independent recall and transfer succeed, but other owner obligations remain | F15 evidence may support closure of the targeted error; broader progression pending. |
| Required F15 checks and governing owner gates pass | Record the verified decision and continue with maintenance reviews. |
| Later evidence contradicts a prior closure | Reopen the issue, retain previous record and update evidence. |

A passed review is scoped evidence, not permanent immunity from future mistakes. Continue maintenance at intervals suited to your retention horizon, especially before modules that depend on the skill or before authorized interview practice. If you stop practising a topic for a long period, check current competency rather than relying on an old pass. If the owner contract or implementation changes, check the effect on proof and tests before using previous evidence.

### 10.4 Final self-review questions

Before declaring a record checked, answer the following without looking at your previous answers: What was the actual contract? What exact evidence supported the error and cause? Which correction was verified and how? What did I do independently, and what was assisted? Which review occurred later, and on what actual date? Which new task tested transfer rather than recognition? What remains pending, and when will it be checked? Which F13 or owner gate uses this evidence?

Use the log from the first exercise, at module exit, when revisiting older algorithms, during DSA 37 mixed practice and during DSA 38 capstone review. Keep the original record and update it with new evidence. The intended result is not a perfect-looking log or an ever-growing list of solved questions: it is reliable, independent reasoning, implementation, verification, and the ability to recover from mistakes under new constraints.
