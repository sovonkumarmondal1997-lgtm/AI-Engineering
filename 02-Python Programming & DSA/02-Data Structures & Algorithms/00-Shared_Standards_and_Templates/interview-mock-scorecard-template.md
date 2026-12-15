# Interview Mock Scorecard Template

**File F06/15 — Shared Standards and Templates**  
**Parent discipline:** `02-Python Programming & DSA/`  
**Parent stage:** `02-Data Structures & Algorithms/`  
**Module:** `00-Shared_Standards_and_Templates/`  
**Audience:** Beginner DSA learner with foundational Python knowledge; revisit through advanced interview preparation.  
**Schema:** F06 v1.0 (proposed curriculum practice standard).

## 1. Purpose, learning outcomes and curriculum alignment

A mock interview is a planned rehearsal in which you solve a problem under agreed conditions and receive feedback on your observable work. A scorecard is a structured record of that performance. It tells you which skills are reliable, which still need practice, and what evidence you must produce next. It is not a list of questions you have seen, a prediction of a job offer, or a replacement for learning algorithms.

Imagine two candidates who return the same correct answer. One understands the requirements, selects a suitable data structure, explains why the approach works, and tests boundaries. The other recalls a solution but cannot adapt it when a requirement changes. The final output alone does not reveal the difference. This scorecard records both the result and the reasoning that produced it.

### 1.1 Learning outcomes

After the initial orientation, you should be able to:

- Explain why mock interviews use observable behaviors and consistent scoring criteria.
- Prepare an authorized practice session, define its problem and permitted assistance, and record its time budget.
- Follow the sequence from clarification through coding, verification and final explanation.
- Distinguish a useful clarification from a solution-revealing hint.
- Apply eight scoring dimensions using evidence rather than confidence or intuition.
- Calculate a score out of 24 and apply the individual-dimension and critical gates.
- Complete the reusable record and turn a weakness into a measurable remediation task.

After learning the relevant algorithms and revisiting this file, you should independently solve unseen tasks, defend your choices under changed constraints, score and review multiple comparable attempts, and identify which skills still need reassessment. Advanced mastery does not mean knowing all answers in advance.

### 1.2 Prerequisites and readiness

The following prerequisite knowledge belongs to `01-Programming & Computational Thinking/`. Reuse it rather than relearn the entire stage here.

| Upstream module | Reuse | Quick readiness check |
|---|---|---|
| 01 Computational Thinking and Program Design | Contract, decomposition, pseudocode, state tracing | Explain the input and required output of a small search task. |
| 02 Python Core Language and Data Types; 03 Control Flow and Iteration; 04 Functions Scope and Functional Programming | Collections, conditions, loops, functions | Write a function to count occurrences without modifying a list. |
| 05 Problem Solving Collections and Algorithmic Habits | Basic cost analysis, collection choice | Distinguish a single scan from all-pairs comparison. |
| 09 Testing and Systematic Debugging | Known-answer tests, boundaries, minimal reproduction | Show why a singleton case can expose a bug. |
| 23 Code Reading Refactoring and Code Review | Explain code, review independently, label AI assistance | Explain and modify your own function without AI. |

If a check fails, revise its owner lesson. At entry, a short untimed mock or scorecard exercise is enough to understand the method. Do not demand advanced graph, greedy or dynamic-programming knowledge before those topics are taught.

### 1.3 Downstream ownership and connections

| DSA owner | How F06 is used |
|---|---|
| `C01-Algorithmic Foundations and Problem-Solving/00-Stage-3-Overview/` | Baseline readiness, practice planning and evidence tracking. Preserve the existing Stage-3 label. |
| `01-Complexity-and-Big-O/` | Explain cost models, growth, constraints and Python overhead. |
| `02-Coding-Interview-Method-and-Correctness/` | Primary instructional owner of framing, communication, baseline-to-optimization, proofs, debugging and recovery. Apply its timed mock and baseline review projects. |
| `03-Python-Interview-Coding-Toolkit/` and `04-Arrays-Strings-and-Hashing/` | Choose collections accurately, understand operations and hash-dependent costs. |
| DSA modules 04–32 | Reuse the scorecard with topics appropriate to current competence. |
| `C08-Interview Preparation, Practice and Integrated Capstones/33-Interview-Pattern-Recognition-and-Constraint-Driven-Selection/` | Test pattern selection without revealing the pattern label. |
| `34-Online-Assessments-and-Implementation-Debugging/` | Review judge-based performance separately with F08. |
| `35-Live-Coding-Interviews-and-Follow-Up-Variations/` | Rehearse live coding, time management, independent debugging and changed requirements. |
| `36-Company-and-Role-Specific-Interview-Preparation/` and `37-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems/` | Select role-relevant tasks, maintain attempt history, and schedule fresh practice. |
| `38-DSA-Capstones-and-Final-Interview-Readiness/` | Apply final assessment blueprints, unseen mixed tasks and follow-up defense; link scorecards to capstone evidence and remediation. |

This file defines a reusable scoring and review method. It does not replace the lessons, interview blueprints, module completion gates, role research, or stage completion standard. Apply the actual governing completion criteria when available. The proposed F06 scoring scale is not an employer's scorecard or a universal recruitment threshold.

### 1.4 Related shared files

| File | What it contributes to the mock |
|---|---|
| F01 [README.md](README.md) | Shared workflow, evidence rules and sequence. |
| F02 [algorithm-template-and-correctness-proof-template.md](algorithm-template-and-correctness-proof-template.md) | Algorithm contract, pseudocode, proof and termination. |
| F03 [applied-algorithm-benchmark-template.md](applied-algorithm-benchmark-template.md) | Empirical performance evidence when needed after a mock; not a mandatory live-interview benchmark. |
| F04 [brute-force-oracle-and-differential-testing-template.md](brute-force-oracle-and-differential-testing-template.md) | Independent expected answers, reference comparisons and regressions. |
| F05 [complexity-and-constraint-analysis-template.md](complexity-and-constraint-analysis-template.md) | Operation counts, assumptions and resource constraints. |
| F07 `lesson-teaching-and-practice-standard.md` | Instruction and progressive practice before independent assessment. |
| F08 `online-assessment-review-template.md` | Authorized online-assessment review; distinct from live coding. |
| F10 `pattern-recognition-and-counterexample-template.md` | Pattern applicability and valid counterexamples. |
| F11 `problem-record-and-source-attribution-template.md` | Stable problem ID, provenance and attempt history. |
| F12 `python-reference-implementation-and-test-template.md` | Implementation and test artifacts. |
| F13 `readiness-rubric-and-remediation-template.md` | Wider competency assessment and progression decision. |
| F14 `role-specific-preparation-template.md` | Role-specific practice priorities and documented requirements. |
| F15 `spaced-repetition-and-error-log-template.md` | Error history, review schedule and delayed recall. |

Some sibling files are generated later in the planned sequence. Use the roadmap's proposed record fields provisionally if their bodies are not available. Do not invent their completed content or mark a missing dependency verified. F09 handles curriculum migration, not individual interview scores.

## 2. Fundamentals: what a mock interview measures

### 2.1 Practice, assessment and mastery are different

| Activity | Main purpose | Typical assistance | What the result supports |
|---|---|---|---|
| Guided lesson | Learn an approach | Examples, teaching, hints | Understanding with support |
| Untimed independent practice | Build reasoning and coding accuracy | No solution help during attempt | Independent ability on that task |
| Timed mock | Rehearse solving under agreed interview conditions | Only permitted tools and interactions | Observed performance in that setting |
| Review and remediation | Understand and correct weaknesses | Feedback, lessons, optionally AI critique | Improved understanding; not yet independent reassessment |
| Fresh reassessment | Demonstrate retained skill and transfer | No unauthorized assistance; independent coding | Stronger evidence of readiness in assessed scope |

A learner may move between these modes. Never retroactively rename guided learning as an independent mock. A repeated familiar problem is useful for recall and fluency, but not equivalent to a genuinely unseen problem.

### 2.2 The eight dimensions

A dimension is a distinct skill being assessed. The same event may be relevant to more than one dimension, but score the actual skill separately. For example, returning the wrong value is evidence about implementation; failing to notice the wrong value during a dry run is also evidence about testing. Do not automatically reduce every dimension because one failed.

| ID | Dimension | Core question |
|---|---|---|
| D1 | Comprehension/clarification | Did the learner establish the correct problem and constraints? |
| D2 | Communication | Can another engineer follow the learner's reasoning? |
| D3 | Baseline and algorithm selection | Did the learner derive and choose a suitable approach? |
| D4 | Implementation | Did the learner independently implement the agreed contract? |
| D5 | Proof | Can the learner justify correctness and termination at the required depth? |
| D6 | Complexity | Did the learner correctly characterize time, space, cases and assumptions? |
| D7 | Tests/debugging | Did the learner verify behavior and diagnose defects? |
| D8 | Time/recovery | Did the learner manage the agreed time and respond constructively to obstacles? |

For a beginner, D5 may be a clear explanation of a simple loop invariant and return branches. For an advanced problem, it may require induction, an exchange argument, a representation invariant or a state-transition proof. Do not reduce required proof depth to merely saying an example worked. Judge the specified task level, not the most advanced technique in the curriculum.

### 2.3 Evidence, observations and conclusions

Evidence is an artifact or an observed event that supports a score. Good examples include an actual contract statement, a code snapshot, a hand trace, a timestamped hint, a test result, or a recorded explanation with permission. A claim without supporting evidence remains pending.

| Weak note | Stronger note |
|---|---|
| Good coder | Minute 22: independently completed set scan; code snapshot preserves input. |
| Bad at complexity | Minute 35: stated guaranteed worst-case linear time; did not qualify hash collisions. |
| Nervous | Minute 17: paused at loop condition, traced singleton, corrected boundary without hint. |
| Passed all tests | Ran three specified cases, recorded expected and actual outputs; other cases untested. |
| Needed help | Minute 9: interviewer suggested a set; candidate subsequently implemented independently. |

Separate observation (what happened), interpretation (which skill this demonstrates), and decision (score and next action). A quiet speaker can provide excellent reasoning in writing or diagrams. Do not score accent, personality, appearance, typing style or speed in isolation. Agree on accessible communication and reasonable accommodations before the mock, and assess against those conditions.

### 2.4 Evidence packet and assistance labels

Use one mock ID per session and one problem ID per problem. Link the mock ID to the attempt ID and contract version; preserve the original code and score even if later corrected. An optional practice location outside the curriculum tree is `practice/<problem-id>/mocks/<mock-id>/`. It is not an additional curriculum requirement.

Record schema version, author/date, status, contract reference, artifact or observation location, verification method and result. When reporting executed evidence, record the interpreter/environment, relevant command and code revision or hash. If no execution was permitted, record a dry run and its limits rather than invent a test run. Use `draft`, `checked`, `blocked` or `approved` only when supported; a checked self-review is not an external approval. Use `Pending` with a responsible person and next check for missing information, and `N/A` with a reason only for genuinely inapplicable fields.

Keep the following two facts separate: whether assistance was permitted, and whether the result was independent. A permitted algorithm hint can make a mock useful but does not make its solution independent.

| Assistance kind | Example | Recording and scoring treatment |
|---|---|---|
| None | Learner derives, implements and defends unaided | Eligible for independent evidence if verified. |
| Contract clarification | Interviewer confirms negatives are allowed | Normal interview interaction; not a solution hint. |
| Non-directive prompt | Interviewer asks what happens for empty input | Record prompt and effect; distinguish agreed standard probe from a hint supplying a missing check. |
| Directional hint | Interviewer suggests keeping previously seen values | Label the affected reasoning assisted. |
| Direct solution assistance | Interviewer gives loop condition or AI supplies code | Affected dimensions cannot demonstrate independent baseline; require a fresh attempt. |
| Unauthorized assistance | Learner uses a prohibited resource | Record integrity failure or invalidate independent assessment; do not pass it. |

For a no-AI mock, close AI tools and code-generation features before starting; use only the editor, interpreter and resources agreed for the session. Do not paste AI solutions into a candidate artifact. During a real interview or assessment, the actual organizer's rules govern; this practice template grants no permissions. Do not capture, share or reconstruct confidential materials beyond what is permitted. Never record another person without appropriate consent. Prefer synthetic examples and minimal, redacted notes.

## 3. Step-by-step mock interview workflow

### 3.1 Prepare a fair session

1. Choose the skill and difficulty based on the modules already studied. Avoid selecting a topic not yet taught for a beginner baseline unless it is explicitly a diagnostic exploration.
2. Ask a practice partner to choose an authorized, preferably unseen problem. For self-practice, select a previously unseen task without reading its solution or pattern tags.
3. Define the mode: untimed diagnostic, full timed mock, focused partial drill, or follow-up reassessment.
4. Agree on time, environment, language, tool access, standard prompts, hint policy, whether execution is possible, accommodations and recording consent. Set scoring expectations before starting.
5. Prepare a blank scorecard, a local editor and a timer. For a partner-led session, keep reference answers and independent test cases separate from the candidate's view.
6. Start with a fresh file. Record any prior familiarity before the attempt.

The practice partner is responsible for consistent conditions, a clear problem, factual notes, and appropriately timed feedback. The learner is responsible for solving, explaining, testing and honestly reporting assistance. In a self-mock, preserve contemporaneous notes and score only after finishing. Self-scoring is useful but more vulnerable to hindsight and missing observations.

### 3.2 Start untimed, then introduce a time budget

First learn to complete the sequence without rushing. For a later full beginner mock, the following **40-minute** split is a suggested practice design, not a deadline every employer uses.

| Phase | Planned minutes | Elapsed window | Deliverable |
|---|---:|---|---|
| Clarify | 5 | 0–5 | Agreed contract and examples |
| Derive | 8 | 5–13 | Baseline, bottleneck, chosen approach and proof idea |
| Code | 15 | 13–28 | Independent implementation |
| Test/repair | 8 | 28–36 | Boundary checks, diagnosis, corrections and retest |
| Summarize | 4 | 36–40 | Correctness, complexity, limitations and unresolved issues |
| Total | 40 | 0–40 | Complete attempt and evidence |

These are planning windows, not rigid cutoffs. You may discuss proof during derivation and complexity before implementation. Preserve time for testing and a final explanation. Record actual windows as they happen; distinguish elapsed minutes from active solving time when interruptions occur. If the schedule changes, note why. Do not quietly extend the official finish time. With accommodations, set the adjusted target in advance and use the actual agreed budget for scoring.

### 3.3 Clarify before coding (D1, D2)

Translate a vague problem into a precise input/output contract. Ask only questions that affect correctness or choice of solution: data type, range, ordering, duplicate policy, mutation, output ties, empty input, valid input guarantees, and resource limits. If the interviewer leaves a point open, state a reasonable assumption and request agreement. Confirm the function signature or input/output format when relevant.

Example: “Find duplicates” could mean return a Boolean, list all duplicated values, count equal pairs, or return the earliest repeated position. These are different contracts. Before selecting a data structure, ask which output is required. Do not silently assume sorted input, permit mutation or treat absence of an answer as permission to change the task.

Write at least one normal example and one boundary or counterexample at the appropriate scope. Predict the output before running code. Restate the task briefly and ask whether your interpretation matches.

### 3.4 Derive a baseline and improve it (D3, D5, D6)

A baseline is a straightforward solution to the contract, often easier to justify than an optimized method. It establishes a correctness reference and helps identify repeated work. Derive it even if you do not have time to implement both methods. Identify a bottleneck, then explain why the candidate data structure or algorithm removes it. A named pattern is not a justification.

State why the chosen candidate is applicable, how its state changes, what information it stores, how it terminates, and its resource trade-off. Discuss alternatives relevant to the actual constraints. If an optimized approach cannot be justified, retain a correct baseline, explain why it may not meet resource constraints, and mark the limitation. Correct but unsuitable and incorrect are different problems.

Example: for duplicate existence, comparing every pair is a valid baseline. Keeping a set of previously processed values avoids repeated scans under ordinary hash-table assumptions. It costs extra memory. Comparing adjacent elements alone is not valid for arbitrary input order; `[2,4,2]` demonstrates the failure. F02 and F05 own the detailed proof and derivation.

### 3.5 Implement independently (D4, D2)

Translate the agreed approach into readable Python. Explain important choices, such as storing values instead of indices, not every keystroke. Maintain consistent names, explicit returns and the specified mutation policy. Use a trusted-input core when the contract guarantees validity; add explicit validation only where the contract requires a public boundary check. State that choice instead of silently changing the interface.

Before finishing, scan the code for early returns, loop bounds, initialization and missing output branches. If you change the algorithm while coding, update the rationale and cost analysis. Keep the original attempt snapshot for review. If execution is unavailable, dry-run the code; say that execution was not performed. A working implementation is required for a full independent implementation claim, even if verification must be by inspection and trace in the agreed no-execution setting.

### 3.6 Test, debug and recover (D7, D8)

Testing compares actual behavior against expected behavior defined independently from the candidate. Use a small set of representative tests rather than arbitrary examples. For a duplicate detector, test empty, singleton, distinct, repeated adjacent, repeated separated and negative/zero values. For a no-mutation contract, check state before and after. Test invalid inputs only when handling them is part of the agreed interface.

If a mismatch occurs:

1. Record expected and observed behavior.
2. Reproduce with the smallest useful input.
3. Trace the state and identify the first incorrect transition.
4. Correct the cause rather than special-case the visible input.
5. Rerun the failing case and previously passing cases, if permitted.
6. Reassess proof and cost if the repair changes the approach.

If stuck, explain your current understanding and the exact obstacle. Return to a simple example, baseline or invariant. Set a short recovery window appropriate to the remaining budget. Request a hint only under the agreed policy; record it honestly. Do not bluff, hide partial progress, or spend all remaining time on an unverified optimization. A partial solution with explicit limitations is useful diagnostic evidence but cannot pass a full correctness gate.

### 3.7 Summarize and review

At the end, summarize the contract, candidate, reason for correctness, time/space cost with assumptions, verification status and remaining risks. Freeze the attempt at the agreed finish time. Feedback begins after this snapshot. The reviewer may then run additional authorized tests or inspect the code; mark these as post-mock observations, not tests the learner performed during the interview.

A useful review focuses on one or two actionable gaps first, explains the specific observed behavior, links a prerequisite or exercise, sets a success criterion, and schedules an unseen reassessment. Preserve unresolved issues and the original score. Do not rewrite a poor attempt as a passing one after teaching.

```text
Prepare and agree conditions
    -> Clarify contract -> Derive baseline and candidate
    -> Implement independently -> Test/repair -> Summarize
    -> Preserve attempt -> Score with evidence -> Remediate
    -> Fresh independent task -> Rescore -> Readiness decision
```

## 4. Scoring rubric and acceptance rules

### 4.1 Common 0–3 anchors

| Score | Meaning |
|---:|---|
| 0 | Absent or incorrect performance: the expected skill was not demonstrated, or the essential result is invalid. |
| 1 | Significant guidance or unresolved errors: partial understanding, assisted completion, or a material weakness. |
| 2 | Independently meets the expected baseline with minor issues that do not invalidate the required result. |
| 3 | Independent, accurate and robust performance, including relevant trade-offs or appropriate handling of variation. |

A score is an ordered judgment of proficiency, not a precise physical measurement. Equal weights keep the proposed practice calculation simple. A score of 3 is not “three times as capable” as a score of 1. Use the anchors to decide consistently; do not award points for confidence, keyword usage, or merely finishing earlier than the agreed budget.

### 4.2 Dimension-specific behavioral anchors

| Dimension | 0 — absent/incorrect | 1 — significant guidance/error | 2 — independent baseline | 3 — independent robust |
|---|---|---|---|---|
| D1 Comprehension/clarification | Solves a different problem or cannot state required output. | Contract materially incomplete until prompted; important assumption unresolved. | Restates input, output and important constraints; minor nonmaterial omissions. | Resolves ambiguity proactively; captures boundaries, mutation/ties as relevant and confirms examples. |
| D2 Communication | Reasoning is missing or materially contradictory. | Needs repeated prompts to explain essential choices; major reasoning gaps. | Gives a coherent plan, state and final explanation; minor verbosity or omissions. | Clear, concise reasoning that adapts to questions and communicates trade-offs and uncertainty. |
| D3 Baseline and algorithm selection | No viable approach; selected method violates contract. | Viable idea only after significant hint, or material constraints not addressed. | Derives correct baseline and suitable candidate; explains main improvement. | Compares meaningful alternatives and rejects invalid patterns with conditions/counterexamples; justifies choice under constraints. |
| D4 Implementation | Missing or unusable solution; cannot deliver essential behavior. | Partial solution, material defect, or solution code supplied by others. | Independently produces correct, readable implementation for agreed contract; minor style issues. | Independently implements a robust solution with consistent state, explicit boundary handling and appropriate interface choices. |
| D5 Proof | No justification, or false argument for essential correctness. | Explains examples only or leaves material proof obligation unresolved. | Independently justifies key invariant/induction, return branches and termination as appropriate. | Gives complete, clear reasoning and explains limits or adapts proof to a relevant follow-up. |
| D6 Complexity | No analysis or fundamentally wrong model. | Material error, e.g. guaranteed linear hash-table cost without assumptions. | Correct time and auxiliary space, relevant case and assumptions; minor detail missing. | Derives cost from operations, distinguishes relevant cases/models and explains resource trade-offs. |
| D7 Tests/debugging | No meaningful checks or rejects valid expected outcomes. | Significant missed boundary or diagnosis requires substantial help. | Independently checks representative and boundary cases; handles found defects with appropriate retest. | Uses independently derived expected outcomes, discriminating tests and relevant side-effect checks; systematically verifies corrections or explains fault-sensitive cases if no fault occurs. |
| D8 Time/recovery | No usable attempt within agreed conditions due to unmanaged work; no recovery effort. | Major time-management or recovery weakness; critical stages omitted. | Completes essential workflow within agreed conditions; communicates obstacles and recovers reasonably. | Manages priorities flexibly, reserves verification time, handles changes or obstacles effectively and reports limitations. |

Choose the highest anchor actually supported by observed performance, with the common scale governing borderline cases. Do not require optional advanced variations for a 3 on a simple task if robust performance is already demonstrated at its level. Do not treat inability to run code in a no-execution mock as a defect by itself; use the permitted verification method and record limits. For substantive assistance affecting a dimension, cap that dimension at 1 for independent-performance scoring even if the resulting answer is excellent. This is a practice interpretation of the independence anchors; preserve the qualitative improvement separately. Contract clarifications are not substantive solution assistance.

### 4.3 Total and full-mock practice gate

Let each of the eight integer scores be s1 through s8. Add them:

`total = s1 + s2 + s3 + s4 + s5 + s6 + s7 + s8`

Minimum total is 0; maximum is `8 × 3 = 24`. The proposed practice target is **at least 19/24 and every dimension at least 2**. These two conditions are both required. Eight scores of 2 sum to 16, which does not meet the target. With all dimensions at least 2, at least three dimensions must be scored 3 to reach 19.

Apply these critical checks independently of the arithmetic:

- Correctness: the implemented solution meets the agreed contract with credible verification at the allowed scope; no known unresolved material defect. If evidence is inadequate, mark pending.
- Independent implementation: the learner wrote and can defend the solution without substantive external code or solution assistance.
- Integrity: actual practice rules were followed and assistance was honestly recorded.
- Evidence: all eight dimensions have concrete observations in a full mock, and applicable results are verified or explicitly limited.

A full independent mock meets this proposed practice target only when all four checks pass, all eight dimensions are assessed, each score is at least 2, and the total is at least 19. Neither a high total nor a good spoken explanation can waive a critical failure. Passing one mock is not a guarantee of full stage readiness; F13 and later owner gates require additional evidence, including fresh and changed-constraint tasks.

| Scores D1–D8 | Total | Lowest | Other evidence | Decision |
|---|---:|---:|---|---|
| 3, 3, 2, 2, 2, 2, 3, 2 | 19/24 | 2 | All critical checks pass | Meets proposed full-mock target |
| 2, 2, 2, 2, 2, 2, 2, 2 | 16/24 | 2 | All critical checks pass | Target not met: total below 19 |
| 3, 3, 3, 3, 3, 1, 3, 3 | 22/24 | 1 | Otherwise adequate | Target not met: D6 below 2 |
| 3, 3, 3, 2, 2, 2, 3, 2 | 20/24 | 2 | Post-mock review finds a material unresolved defect | Target not met; revise any score contradicted by new evidence while preserving history |
| 3, 2, 2, 2, 2, 1, 3, 2 | 17/24 | 1 | Simulated sample in Section 6 | Target not met: total and D6 |

The fourth row demonstrates a provisional score: after discovering a material defect, it is not appropriate to retain D4 = 2 as a verified final assessment. Record a corrected score with rationale. The critical gate blocks approval immediately, even before rescoring.

### 4.4 Partial drills, missing evidence and multiple reviewers

A focused drill may explicitly exclude implementation or time management. Mark the excluded dimensions `N/A` with a reason agreed before the attempt. Report only the assessed subtotal and denominator (`3 × number of assessed dimensions`), the assessed IDs, and the specific scope. Do not scale the result to 24 or use the full-mock threshold. If a dimension was intended but not observed, mark `Pending / not assessed` instead of `N/A`; do not silently convert unknown to 0 or 2. Use 0 when an expected behavior was demonstrably absent or incorrect, not when the observer lost the evidence. No full gate can pass with missing dimensions.

Example: a focused D1/D2/D3/D5 drill scores 3, 2, 2, 2, so it reports 9/12 for those four dimensions. It cannot certify coding, complexity, testing or timing ability. A partner's absent note about D6 in a planned full mock leaves D6 pending and blocks the total until evidence is recovered or a new assessment is conducted.

For two reviewers, let each assign anchors independently before discussing differences. Compare the evidence against the same contract, tool conditions and rubric version. Resolve discrepancies with documented reasoning rather than automatically averaging or selecting the higher score. Keep original ratings and the reconciled rating. If disagreement remains material, mark the affected result pending and reassess. Self-scored results must be labeled self-assessed.

## 5. Reusable blank scorecard

Copy the following form into your practice evidence location for each session. Leave the template itself unchanged. R = required, O = optional. A required field may be pending with owner and next check, or genuinely N/A with reason; missing evidence cannot support a pass. For a simulated exercise clearly label all observations as illustrative. Do not put a source's restricted statement into the record.

---

### Interview mock record — blank instance (F06 v1.0)

#### A. Session identification and conditions

| Field | Entry |
|---|---|
| Mock ID (R) | |
| Problem ID / attempt ID / contract version (R) | |
| Date and author (R) | |
| Schema version / record status (R) | F06 v1.0 / draft |
| Candidate alias (R) | |
| Reviewer or self-assessment (R) | |
| Mode, level and target competencies (R) | |
| Prior familiarity / unseen status (R) | |
| Problem record and permission reference (R) | |
| Time budget and permitted conditions (R) | |
| Language, tool access, execution policy (R) | |
| Permitted assistance and standard prompts (R) | |
| Actual assistance summary (R) | |
| Accommodations or interruptions (O; record if relevant) | |
| Environment/version and code revision or hash (R if executed evidence; otherwise O) | |
| Evidence type (R) | Actual observation / self-assessment / simulated example |
| Artifact locations and verification method/result (R) | |
| Authorized recording reference (O) | |

#### B. Problem framing

- Own brief problem description and output contract (R):
- Valid input, size/range, ordering, mutation, tie and error policy as applicable (R):
- Assumptions clarified and agreed (R):
- Normal and boundary examples with expected results (R):
- Constraints and budget information (R; record unknowns):
- Scope deliberately excluded from this drill (O):

#### C. Solution and verification evidence

| Item (R unless indicated) | Observation, artifact or pending reason |
|---|---|
| Baseline and bottleneck | |
| Candidate and rationale | |
| Relevant alternatives / rejection conditions | |
| Implementation snapshot at finish | |
| Proof obligation, correctness and termination | |
| Time / auxiliary space / cost model | |
| Actual test method and result | |
| Known defects, partial results and limitations | |
| Post-mock additional verification (if performed) | |
| Follow-up variant and new contract (O) | |

Test log (add rows as needed):

| Case and purpose | Expected | Observed | Method (run/trace/review) | Result / defect ID |
|---|---|---|---|---|
| | | | | |

#### D. Time and recovery log (R)

| Phase | Planned minutes | Actual start/end elapsed minutes | Observation / deviation |
|---|---:|---|---|
| Clarify | | | |
| Derive | | | |
| Code | | | |
| Test/repair | | | |
| Summarize | | | |
| Total and finish status | | | |

Hint and interaction log (R; explicitly state none when none):

| Elapsed minute | Question/prompt or assistance | Permitted? | Type and effect | Affected dimensions |
|---|---|---|---|---|
| | | | | |

#### E. Eight-dimension scorecard (R)

| ID | Dimension | Score 0–3 / N/A / Pending | Specific observed evidence | Improvement required |
|---|---|---|---|---|
| D1 | Comprehension/clarification | | | |
| D2 | Communication | | | |
| D3 | Baseline and algorithm selection | | | |
| D4 | Implementation | | | |
| D5 | Proof | | | |
| D6 | Complexity | | | |
| D7 | Tests/debugging | | | |
| D8 | Time/recovery | | | |

#### F. Gate and decision (R)

| Check | Result / evidence |
|---|---|
| Assessed dimensions and denominator | |
| Total and minimum score | |
| Full mock total ≥19/24 (if applicable) | |
| Every dimension ≥2 (full mock only) | |
| Correctness / test status | |
| Independent implementation | |
| Assessment integrity | |
| Evidence sufficiency | |
| Full-mock decision or partial-drill scope | |
| Remaining risks and approval status | |

#### G. Feedback, remediation and next mock (R)

- Demonstrated strengths with evidence:
- Primary observed weakness and root cause (hypothesis if unverified):
- Prerequisite owner and corrective exercise:
- Acceptance criterion for corrective work:
- Fresh independent reassessment task or selection rule:
- Next mock date/conditions (or pending owner and next check):
- Evidence links to F11, F13 and F15 records where available:
- Reassessment result and new mock ID (pending until actually completed):
- Reviewer observations and reconciliation (O):

---

### 5.1 How to fill and maintain the form

Complete A and the problem source before the timed session. Record B–D during the session or immediately after from actual notes. Preserve the final attempt before feedback. Complete E and F using the rubric; use G to define a future measurable task, not to invent improvement. For each result distinguish run, dry-run, manual review, simulated or pending. Link detailed F02/F04/F05/F12 records rather than duplicating every proof and test. Keep the scorecard concise enough to review but detailed enough to defend every score.

## 6. Completed example — MOCK-01 (simulated)

**This entire session is fictional and instructional.** No candidate was interviewed, no live assessment occurred, no test run was performed for this example, and no real learner score or employer outcome is asserted. It illustrates the same eight scores and weakness specified in the roadmap.

### A. Identification and conditions

| Field | Example entry |
|---|---|
| Mock ID / problem ID / attempt | `MOCK-01` / `DSA-DEMO-001` / `MOCK-01-A1` |
| Date / author / candidate | Illustrative date 15 Dec 2026 / instructional example / Candidate A (fictional) |
| Schema / status | F06 v1.0 / draft, simulated |
| Mode / scope | Full 40-minute beginner-level duplicate-detection rehearsal |
| Familiarity | Assumed independent derivation for simulation; not evidence of an unseen learner attempt |
| Problem permission | Original instructional duplicate-existence example; no restricted employer content |
| Tools | Plain Python editor, dry runs permitted; no interpreter execution in this example |
| Assistance | No hints, AI, external solutions or code help; normal contract clarification allowed |
| Reviewer / recording | Fictional practice partner; no recording |
| Evidence | Illustrative contract, trace and observation tables below; no real code snapshot or environment |
| Code revision/environment | N/A: simulated, not executed |

### B. Contract

Given an ordinary finite Python list of exact integers, return whether two different positions contain equal values. Input must remain unchanged. Empty and singleton lists return false. Negative and zero values are allowed; the list need not be sorted. The algorithm core assumes valid input and no concurrent mutation, consistent with F02. A public validation wrapper is outside this mock's scope; if a caller boundary is introduced, it must enforce the agreed exact-list and exact-integer contract, including rejection of Boolean elements. No target wall-clock or memory budget was supplied. Use n for list length and bounded-size integer operations for the initial cost model.

Illustrative clarification: the candidate asks whether to return indices or a Boolean, whether input is sorted and whether mutation is permitted. The agreed answer is Boolean, arbitrary order, no mutation. This is not a hint.

### C. Solution and proof evidence

The candidate describes all-pairs enumeration as baseline, identifies repeated comparisons, and proposes a set of prior values. They describe the implementation below in the simulated attempt. This pseudocode is a teaching representation of the fictional implementation, not an executed code artifact or a substitute for Python in a real coding mock.

```text
seen = empty set
for x in values:
    if x is in seen:
        return true
    insert x into seen
return false
```

Proof explanation: at the start of each continuing iteration, previously processed values are distinct, and `seen` contains exactly those values. Initially both are empty. If a value is found, a distinct earlier position witnesses the duplicate; otherwise insertion preserves the invariant. A finite scan terminates, and normal exit implies all positions contain distinct values. The candidate correctly explains the invariant and branches at baseline depth.

Cost statement in the fictional interview: “The set solution is guaranteed O(n) in the worst case, because each lookup is constant time.” This is the material mistake. The reviewer must not accept it unqualified. Under the stated bounded-size model, the distinct-input brute-force baseline performs `n(n-1)/2` comparisons and has quadratic worst-case time and constant auxiliary space. The set candidate makes at most n membership calls and n insertions, with expected linear work on all-distinct inputs under expected constant-time hashing and amortized growth. Pathological collisions can yield quadratic worst-case work under this model. Extra storage is O(n) entries. Integer bit length can change the unit-cost assumption. An early duplicate can yield constant core work; an outer full-input validation pass would change that best case. The corrected explanation is feedback, not a claim that the fictional candidate gave it during the mock.

### D. Illustrative test and timing observations

| Input | Expected | Illustrative trace result | Purpose |
|---|---|---|---|
| `[]` | False | False | Empty loop |
| `[0]` | False | False | Singleton, no self-match |
| `[2,4,6]` | False | False | Distinct input |
| `[0,0]` | True | True | Adjacent duplicate |
| `[2,4,2]` | True | True | Separated duplicate, rejects adjacent-only scan |
| `[-1,0,-1]` | True | True | Negative values and zero |

For `[2,4,2]`, the illustrative state progresses from empty to `{2}` to `{2,4}`, then the last 2 is found. Candidate explains that the input is not modified; only a separate set changes. The test observations are simulated dry runs, not actual pass results. In a real mock, save the code and record exact verification actions before scoring.

| Phase | Planned minutes | Illustrative elapsed window | Observation |
|---|---:|---|---|
| Clarify | 5 | 0–5 | Establish Boolean output, unsorted input, no mutation. |
| Derive | 8 | 5–13 | Explain pair baseline and set scan. |
| Code | 15 | 13–28 | Fictional independent implementation consistent with described steps. |
| Test/repair | 8 | 28–36 | Trace boundaries, separated duplicates and unchanged input; no simulated defect found. |
| Summarize | 4 | 36–40 | Explain invariant and memory cost; make incorrect guaranteed-linear claim. |
| Total | 40 | 0–40 | Illustrative finish within budget. |

Hint log: none. Clarifications at minutes 1–4 concern the input/output contract only. No follow-up was part of the original timed sample.

### E. Completed scorecard

| ID | Dimension | Score | Illustrative observed evidence and rationale |
|---|---|---:|---|
| D1 | Comprehension/clarification | 3 | Clarified exact output, ordering, mutation and empty-input behavior; established contract. |
| D2 | Communication | 2 | Coherent plan and state trace; some repetitive explanation, but no material communication gap. |
| D3 | Baseline and algorithm selection | 2 | Independently derived pair baseline and suitable set candidate; compared main cost trade-off, did not explore other valid alternatives in depth. |
| D4 | Implementation | 2 | Assumed fictional independent correct core; basic readable logic, no robust interface extension needed. |
| D5 | Proof | 2 | Explained continuing invariant, early return and finite scan; adequate for this task. |
| D6 | Complexity | 1 | Claimed guaranteed worst-case O(n); omitted hash-collision assumptions and case distinction. |
| D7 | Tests/debugging | 3 | Fictionally derived expected results and traced normal/boundary/separated cases and input preservation; explained how a discriminating case catches an adjacent-only mistake. |
| D8 | Time/recovery | 2 | Completed planned workflow within simulated budget; no advanced recovery challenge observed. |

Total = `3 + 2 + 2 + 2 + 2 + 1 + 3 + 2 = 17/24` (about 70.83% of available rubric points, **not** a probability of hiring or a curriculum coverage percentage). Minimum = 1 (D6). Proposed target = at least 19/24, all eight at least 2, and critical gates satisfied.

### F. Gate and decision

| Check | Illustrative outcome |
|---|---|
| All eight assessed within fictional scenario | Yes (simulated only) |
| Total ≥19/24 | No: 17/24 |
| Every dimension ≥2 | No: D6 = 1 |
| Correctness and independent implementation | Assumed in scenario; no actual code or learner execution evidence |
| Integrity | No prohibited assistance in fictional scenario |
| Actual evidence sufficiency | Not established: this is not a real assessment |
| Decision | Proposed practice target not met even in the simulation; no learner readiness claim |

### G. Feedback and remediation plan

Strengths: correctly clarifies requirements, uses a valid set invariant and chooses useful boundary cases. Weakness: conflates expected/amortized operation behavior with worst-case guarantee. Possible root cause: memorized hash-table lookup complexity without understanding assumptions; verify by asking the learner to explain collision behavior and distinguish expected from amortized. Do not infer a root cause merely from the wrong sentence.

| Action | Expected evidence / success criterion |
|---|---|
| Review F05 and DSA 01; revisit DSA 04 hash behavior when taught | Explain expected versus worst-case cost, and distinguish resizing amortization from hashing assumptions. |
| Derive the duplicate baseline count | For n = 4, enumerate six pairs; derive n(n-1)/2 for all-distinct input. |
| Explain the set candidate's resources | State expected linear work under assumptions, possible quadratic worst-case behavior, O(n) auxiliary entries, early exit and input validation scope. |
| Compare constrained-memory alternatives | Explain why in-place sorting may violate no-mutation and why Python sorting is not automatically constant auxiliary space; do not claim a hardware budget without measurement. |
| Fresh independent mock | Practice partner chooses a related unseen problem requiring a hash-based or other justified solution; no AI, same agreed scoring rules, fresh contract and tests. |

Acceptance: D6 reaches at least 2 with a correct independent explanation on the new task. For the full-mock target, all eight dimensions and the total ≥19/24 must also meet the gates; improving D6 alone from 1 to 2 would give 18/24 if every other score stayed unchanged. Do not assume other scores remain fixed; score the new attempt from its own observations. Record a fresh mock ID and compare both records. Next mock date and result: pending; learner and practice partner schedule after prerequisite revision. Link the complexity error to F15 and the readiness decision to F13 when available.

## 7. Advanced applications and engineering trade-offs

### 7.1 Changed requirements and follow-up defense

Later, assess transfer by changing one requirement after an initial solution. Make clear when the original timed task ends and the follow-up begins, and record the additional time and assistance separately. A correct original solution should not be retroactively called wrong simply because a new contract is introduced. Evaluate the follow-up against the new version. Use a separate follow-up record or clearly separated evidence within the same session, and never count it twice as a fresh independent mock.

Example follow-up A: return the earliest index j at which a value repeats an earlier value (smallest second-occurrence index), or `None` if there is no such index. Contrast with returning the smallest first-occurrence index among values that eventually repeat. On `[1,2,2,1]`, those answers are 2 and 0 respectively. Ask which definition the interviewer intends, whether indices are zero-based, and how absence is represented. The old Boolean return no longer meets the new contract. A prior-values set and the current index may suffice for the smallest second-occurrence index; a different tie rule can require more information. Derive the new invariant and cost before changing code. Do not read this explanation before using the task as independent practice; it is an instructional example, not an unseen assessment.

Example follow-up B: the input is now too large for unrestricted auxiliary storage. Clarify whether input may be mutated, whether repeated reads are allowed, whether the domain is bounded, whether the output must be exact, and whether external storage is allowed. A constant-auxiliary-space pair scan trades time for memory. Sorting may be useful if allowed, but account for copy/mutation and sorting workspace. A bounded value domain might enable a bitmap under explicit memory assumptions. If exact streaming on arbitrary input cannot meet a stated fixed-memory contract, explain the limitation rather than silently returning approximate answers. Probabilistic data structures are taught in their owner modules.

Score follow-ups on their actual difficulty and evidence: contract renegotiation, justified adaptation, new proof and costs, discriminating tests, and clear communication of uncertainty. If a follow-up requires a not-yet-taught topic, record diagnostic exposure rather than treating it as a failure of foundational mastery. Module 35 is the primary owner of advanced live-coding variations.

### 7.2 Engineering applications

A mock is a small rehearsal of activities that also matter in engineering work: clarifying API behavior, explaining algorithms in code review, justifying constraints in a design discussion, diagnosing tests and communicating uncertainty. These examples are practice recommendations, not claims of standard interview formats for every role.

| Engineering context | Practice scenario | Evidence emphasis |
|---|---|---|
| Software engineering | Implement a collection operation with explicit edge cases | D1, D4, D5, D7 |
| Backend engineering | Explain a bounded cache or queue operation after learning its owner module | Representation invariant, capacity behavior, complexity, tests |
| Data engineering | Deduplicate records or maintain a streaming aggregate | Equality/key contract, memory, ordering and exactness |
| ML engineering | Select exact top-k candidates with a specified tie rule | Correctness, cost in n and k, deterministic tests |
| AI engineering | Compare candidate retrieval approaches against a specified quality requirement | Exact reference, quality/cost distinction, limitations |
| AI infrastructure engineering | Prioritize work under resource and ordering constraints | Clarified scheduling contract, correct data structure, workload reasoning |

Use all eight dimensions for a full mock; the emphasis column identifies useful evidence, not a change of weights. For a particular job, F14 owns documented requirements and role-specific preparation. A DSA mock does not assess model training, deployment, distributed systems, security or system design in full. Do not infer a role's required interview rounds from a generic example.

### 7.3 Quality, fairness and measurement limitations

Structured anchors make reviews more comparable, but tasks differ in difficulty, hints, allowed tooling, language and conditions. Score differences across dissimilar tasks are not necessarily improvement or regression. Compare same-scope tasks with fresh inputs and similar difficulty and rules. Keep changes in rubric version visible. A reviewer can overlook a defect, and an assisted learner can appear fluent. Preserve code, actual evidence and later reassessment rather than rely on a single aggregate.

Timeboxing helps you reserve testing time, but excessive focus on speed encourages fragile solutions. Full proofs and exhaustive benchmarks are not normally practical within this sample time budget; require a credible proof at task depth and representative testing, and defer full benchmark experiments to F03 if a decision depends on them. A longer record is not inherently better. Track meaningful observations and link supporting artifacts. Do not collect unnecessary personal data or recordings.

## 8. Common mistakes and corrective actions

| Mistake | Why it matters | Corrective action |
|---|---|---|
| Memorize pattern tags before reading contract | Can select an algorithm whose assumptions fail | Remove tags; derive baseline and produce a valid counterexample. |
| Start coding without clarifying required output | Solves a different problem | Restate input/output, boundaries and tie rules. |
| Confuse confidence with correctness | Fluent explanation may conceal a wrong result | Require proof, traces and independent expected outcomes. |
| Claim O(n) is always worst-case or always faster | Omits case/model and constants | Derive operations and label assumptions; compare relevant workloads only if needed. |
| Ignore tests until time runs out | Misses boundary defects | Reserve a verification window; test the most discriminating cases first. |
| Treat a hint as independent performance | Inflates readiness | Preserve hint timing, cap affected independent dimensions, reassess fresh. |
| Change tests to make code pass | Hides real defect | Preserve expected outcomes; review contract and regressions independently. |
| Give 3 for every correct final answer | Hides differences in reasoning, evidence and transfer | Apply each dimension's anchor; require observed behavior. |
| Use total alone | Allows critical weaknesses to be hidden | Apply minimum dimension and critical correctness/independence gates. |
| Mark unobserved dimensions as N/A after the fact | Artificially changes scope | Mark pending; obtain evidence or reassess. |
| Compare raw scores across unrelated task levels | Misleading progress inference | Group comparable tasks and record difficulty and conditions. |
| Correct the original score after receiving teaching | Confuses remediation with original performance | Retain initial score; create a new attempt. |
| Claim a mock predicts an offer | One practice instrument cannot measure hiring probability | State assessed scope and evidence limitations. |
| Use AI in a no-AI assessment | Invalidates independent evidence | Disable assistance; repeat a fresh authorized mock. |

## 9. Guided exercises and independent practice

### 9.1 Guided: score and interpret a sample

Read the fictional `MOCK-01` record. Without changing the scores, answer these questions and then check the relevant rubric sections:

1. Which specific sentence caused D6 to be 1? Explain why it is a material rather than stylistic issue.
2. Recalculate the total, minimum and maximum possible score. Identify both numerical gate failures.
3. If D6 increases to 2 with every other score unchanged, is the gate met? What additional evidence is needed?
4. Why are the simulated dry runs not evidence of your own mastery?
5. Why would a contract clarification about output not automatically count as a solution hint?
6. Write one objective feedback statement and a measurable reassessment task for D6.

Self-check: the example totals 17/24, minimum 1; changing only D6 to 2 yields 18/24 and still falls below 19. The wrong claim is an unconditional worst-case linear bound for a hash-based algorithm. A genuine new attempt must verify the corrected analysis and every other applicable dimension independently.

### 9.2 Guided: apply the scoring rules to edge cases

| Scenario | Expected decision after you reason independently |
|---|---|
| Full mock 22/24 but one score is 1 | Not met; individual minimum violated. |
| Full mock 20/24 with a material unresolved implementation defect | Not met; critical correctness failure; review contradicted D4 and other evidence. |
| Focused drill 9/12 on four declared dimensions | Partial drill only, not full readiness. |
| Full mock lacks D7 observation because recording failed | Pending; no full gate until new evidence or reassessment. |
| Candidate received a permitted direct algorithm hint | Learning attempt may be valuable, but affected independent dimension cannot meet 2; fresh attempt required. |
| Candidate asks whether mutation is allowed | Normal clarification, assuming no solution assistance was provided. |

### 9.3 Independent: conduct an unseen mock

Ask a practice partner to select a new authorized introductory task involving loops or lists from the topics you have studied. Do not read the solution, tags or tests in advance. If alone, select an unfamiliar original or public task and record your self-assessment mode and prior familiarity. Start untimed if needed; then schedule a separate 40-minute attempt on a different fresh task. Use the blank template. No AI, solution notes, copied code or unauthorized help during the independent attempt. Use only agreed tools. Deliver the contract, baseline, candidate implementation, proof, complexity, test evidence and scored record. Identify one improvement without looking at an answer sheet during the mock.

The practice partner should retain a small independent test set and one changed-constraint question, administer comparable conditions, and reveal feedback only after freezing the attempt. A test set need not be secret in later review, but preserve which tests the learner devised before feedback. Do not use confidential real-assessment questions. For an independent reassessment, choose a new problem rather than the sample already taught here.

### 9.4 Advanced: adapt and compare attempts

After relevant owner lessons, rehearse a changed-output or memory-cap follow-up. Specify the new contract and time budget, adapt proof and tests, and state what remains unverified. Run an unseen mixed-topic mock without pattern tags. Where feasible, have two reviewers independently score the attempt before reconciliation. Compare evidence across two or more comparable attempts: which errors disappeared, which recurred, and which have not yet been assessed? Do not claim improvement simply because the second task was easier.

Maintain a concise feedback loop: identify the cause, choose a targeted exercise, specify a pass criterion, then use an independent fresh task to verify improvement. Example: if off-by-one errors recur, practise index-bound reasoning, create boundary tests, and reassess with a new loop-based task. Link the error to F15 and the broader readiness decision to F13.

## 10. Mastery verification and progression

### 10.1 Initial orientation gate

At this point in the shared-standards module, the goal is to understand the assessment method and produce a valid record, not to pass an advanced interview. Complete the following with evidence:

- [ ] Explain the difference between teaching, guided practice, independent mock and fresh reassessment.
- [ ] Identify all eight dimensions and the meaning of scores 0–3.
- [ ] Correctly apply the 19/24 total, minimum 2 in every dimension, and critical gates to the provided examples.
- [ ] Prepare a blank scorecard with agreed conditions and assistance policy.
- [ ] Conduct a short untimed introductory mock or an agreed beginner drill; label scope, evidence and limitations.
- [ ] Score observed behaviors with concrete evidence, not personality or confidence.
- [ ] Record a weakness, corrective task, acceptance criterion and fresh reassessment plan.
- [ ] Explain how a permitted hint differs from independent work and why real assessment rules take precedence.

A simulated record can demonstrate that you understand the form, but it cannot demonstrate independent coding ability. If a prerequisite fails, revisit it. Do not claim a full interview gate passed merely by reading this file. At entry, the full timed threshold is an awareness-level target for later application; follow the module orientation and owner completion gates for progression.

### 10.2 Later full-mock gate and remediation

After DSA 02 and throughout DSA 35–38, apply the full eight-dimension scorecard on appropriate unseen tasks. Require all critical checks and the proposed 19/24 threshold for a full independent mock target. Use at least one fresh task and a changed-constraint task when assessing transfer under the broader readiness plan. Record time conditions, actual assistance, code, tests or approved traces and proof. Where a reviewer is absent, label self-assessment and its limits.

If any dimension is below 2, prioritize its underlying cause. If all dimensions are at least 2 but the total is below 19, strengthen robust performance rather than optimize points artificially. If any critical gate fails, repair that failure first regardless of score. When a check is pending, collect missing evidence or reassess. Keep the original record, schedule a new authorized attempt, then score the new attempt independently. Passing one later mock is evidence toward F13 and module 38, not an automatic final-stage approval.

### 10.3 Completion evidence to retain

| Evidence | Acceptance check |
|---|---|
| Mock ID and problem/attempt records | Stable identifiers and allowed source information. |
| Conditions and assistance log | Clear time/tool rules, actual assistance and accommodations where applicable. |
| Candidate attempt and reasoning | Independent work or accurately labeled assistance; contract version preserved. |
| Proof, cost and tests | Appropriate to task scope; actual execution distinguished from dry runs. |
| Eight scores and decision | Reproducible arithmetic, anchored observations, missing dimensions handled correctly. |
| Remediation and new attempt | Measurable criterion and fresh independent evidence when completed. |
| Progression decision | Linked to the governing owner gate; no unsupported readiness or hiring claim. |

The scorecard's purpose is to expose the next learning gap and verify its correction. A low score is a diagnostic observation in a particular session. A high score is useful evidence only when the recorded behavior, correctness and independence justify it.

**End of File F06.**
