# Readiness Rubric and Remediation Template

**File F13 — Shared DSA competency assessment and remediation standard**

- Parent discipline: `02-Python Programming & DSA/`
- Parent stage: `02-Data Structures & Algorithms/`
- Module: `00-Shared_Standards_and_Templates/`
- Filename: `readiness-rubric-and-remediation-template.md`
- Schema version: 1.0 (proposed curriculum standard)
- Audience: beginner who has studied the preceding programming stage; progressively reused through DSA capstones.
- Initial use: orientation baseline; later use: every applicable module completion gate, independent reassessments and stage completion.

## 1. Purpose, prerequisites and learning outcomes

### 1.1 Why this file exists

Completing a lesson, watching a solution, obtaining accepted output and independently solving a new problem are different achievements. A learner can recognize a familiar algorithm but be unable to reconstruct it, adapt it to a new contract, justify its correctness or debug it. This standard helps you decide what you can actually do, what remains uncertain, what to practise next and whether the evidence supports progression.

A **readiness rubric** is a set of observable performance criteria with descriptions of different levels of competence. A **remediation plan** is a targeted sequence of corrective learning activities and fresh assessments designed to address an identified gap. Together they turn a broad goal such as “learn hashing” into a defensible decision such as “independently derive, implement, justify and test a hash-based solution under the specified constraints.”

This is a curriculum learning instrument, not an employer hiring rubric, a certification, a psychological test, or a prediction of interview success. It does not authorize overriding the stage's governing completion standard. Scores are local descriptions of observed performance, not measurements of intelligence or personal worth. A reviewed template is not proof of learner competence.

### 1.2 Scope and prerequisites

At entry, reuse rather than relearn the relevant material in `01-Programming & Computational Thinking/`. If the readiness check fails, revise the named owner and try a smaller task before the corresponding assessment.

| Upstream owner | Reuse | Quick entry check |
|---|---|---|
| 01 Computational Thinking and Program Design | Contracts, trace, decomposition and invariants | Restate a simple search requirement and trace three items. |
| 02 Python Core Language and Data Types; 03 Control Flow and Iteration; 04 Functions Scope and Functional Programming | Lists, sets, loops, functions, equality and mutation | Independently write a small function with an empty-input case. |
| 05 Problem Solving Collections and Algorithmic Habits | Elementary cost reasoning and collection selection | Explain why comparing every pair may need more work than scanning. |
| 09 Testing and Systematic Debugging; 20 Advanced Testing and Test Architecture | Expected values, reproduction and regression | Diagnose a failing boundary case using a meaningful test. |
| 08 Modules Packages Dependencies and Code Quality; 23 Code Reading Refactoring and Code Review | Reproducibility, code review and independent defense | Explain an existing small code change and record an actual test result. |
| Stage 1 shared standards and completion evidence | Evidence and prerequisite conventions | Separate a planned task from a completed verified task. |

The discrete mathematics readiness assessment belongs to DSA `00-Stage-3-Overview/`. Do not require advanced recurrence analysis, graph proofs or dynamic programming at shared-standards entry. A failed prerequisite check is useful diagnostic information, not an instruction to repeat an entire discipline.

### 1.3 Observable learning objectives

| ID | After studying this file, you can independently… | Evidence |
|---|---|---|
| LO1 | Distinguish exposure, recall, transfer, and demonstrated readiness; select a scope. | Classify a set of example attempts and identify deferred topics. |
| LO2 | Turn learning objectives into tasks, conditions and observable criteria. | Draft an assessment blueprint with a fresh task and changed-constraint variant. |
| LO3 | Apply the eight-dimension 0–3 rubric using behavioral evidence. | Score a packet and justify each selected anchor. |
| LO4 | Calculate scores, handle missing evidence and apply non-compensatory critical gates. | Correctly decide full, partial, failed and pending cases. |
| LO5 | Diagnose a competency gap without inventing a cause. | Minimal reproduction or observation, evidence-backed diagnosis and priority. |
| LO6 | Plan, execute and evaluate targeted remediation and fresh reassessment. | Preserved baseline, corrective task, acceptance criteria, new evidence or honest pending status. |
| LO7 | Integrate readiness with problem records, module gates, spaced practice and capstones. | A traceable progression decision with an independent defense and explicit limitations. |

### 1.4 Companion file integration

F01–F15 are references in the original tree order, not the prerequisite order. The filenames below remain unchanged. A later template not yet authored is a planned dependency, not a completed record. Use its proposed fields provisionally where required and reconcile once available.

| File | Contribution to readiness |
|---|---|
| F01 `README.md` | Navigation, entry and module-level evidence rules. |
| F02 `algorithm-template-and-correctness-proof-template.md` | Contract, pseudocode, correctness and termination evidence. |
| F03 `applied-algorithm-benchmark-template.md` | Actual resource and quality measurements when relevant. |
| F04 `brute-force-oracle-and-differential-testing-template.md` | Independent reference, counterexamples and regression evidence. |
| F05 `complexity-and-constraint-analysis-template.md` | Analytical cost, resource constraints and selection rationale. |
| F06 `interview-mock-scorecard-template.md` | Mock interview observations using its own eight dimensions. |
| F07 `lesson-teaching-and-practice-standard.md` | Observable objectives, progressive instruction and independent tasks. |
| F08 `online-assessment-review-template.md` | Authorized verdicts, diagnostic evidence and fresh timed attempts. |
| F09 `original-to-redesigned-migration-register.md` | Administrative traceability; missing historical evidence is not learner failure. |
| F10 `pattern-recognition-and-counterexample-template.md` | Applicability and rejected alternatives. |
| F11 `problem-record-and-source-attribution-template.md` | Stable problem ID, provenance, attempts, permissions and evidence links. |
| F12 `python-reference-implementation-and-test-template.md` | Implementation, independent tests, commands, versions and results. |
| F13 `readiness-rubric-and-remediation-template.md` | Competency judgment and progression decisions. |
| F14 `role-specific-preparation-template.md` | Role-relevant goals and priorities, not universal hiring criteria. |
| F15 `spaced-repetition-and-error-log-template.md` | Error causes, delayed retrieval and fresh transfer reviews. |

## 2. Fundamental concepts of competency assessment

### 2.1 Learning is not the same as evidence of learning

| Activity | What it can demonstrate | What it cannot establish alone |
|---|---|---|
| Read a solution | Exposure to vocabulary and strategy | Independent derivation or coding |
| Explain a worked example | Understanding of that example | General correctness or transfer |
| Reproduce the known answer without notes | Independent recall of that answer | Unseen problem-solving |
| Independently solve an unexposed task | Performance on a fresh contract | Robustness across every possible variation |
| Adapt to changed constraints and justify the new choice | Transfer within the assessed scope | Expertise in unrelated modules |
| Repeat after a delay, without notes | Retained competence at that time | Permanent mastery |

Example: after learning set-based duplicate detection, you can repeat the code perfectly. That is valuable recall. If a new task requires preserving the input while using constant auxiliary space, the same set-based solution no longer satisfies the resource contract. Readiness includes identifying this issue and either selecting a valid alternative or explaining why an additional constraint must be relaxed. It is not enough to remember the name of a pattern.

### 2.2 Objectives, criteria, anchors and evidence

An objective describes what you should be able to do. A criterion identifies an aspect of the performance that will be judged. An anchor describes what an observed level of performance looks like. Evidence is the artifact or observation used to decide whether an anchor was met.

For instance, “understand time complexity” is too vague to score consistently. Replace it with “derive the number of pair comparisons on an all-distinct length-n input, state the unit-cost assumptions, and compare the space and time costs of a set-based solution.” The assessment should ask for that reasoning, not simply a multiple-choice answer identifying Big-O notation. A learner who writes the correct bound but cannot explain it has different evidence from one who derives and qualifies it.

Direct evidence includes independently written code, a proof, a trace, a test run and an explanation of a changed requirement. Indirect evidence includes confidence, self-reported study hours, a completion badge or a count of solved questions. Indirect evidence can guide what to investigate; it does not replace direct performance. Code and test results supplied by a mentor remain instructional evidence unless the learner independently produces the required artifact.

### 2.3 Diagnostic, formative and readiness assessments

- **Diagnostic baseline:** find what is currently known and what needs support. No passing score is required merely to begin studying a topic.
- **Formative practice:** receive feedback during learning, use worked examples or permitted hints, and correct mistakes. Label assistance honestly.
- **Readiness assessment:** independently demonstrate the defined competencies under declared conditions; apply progression gates.
- **Reassessment:** collect new independent evidence after remediation. Repeating the corrected original may demonstrate recall or regression repair, but use fresh tasks to establish transfer.

The same rubric can support diagnosis and progression, but the conditions and inference differ. An assisted formative performance can be excellent learning and still not qualify as independent readiness.

### 2.4 Scope and applicability

Before assessing, state whether the scope is a lesson, a focused drill, a full module, a chosen track, or the stage. List intended objectives and prerequisites. Advanced specialist objectives outside the declared track are deferred or out of scope, not failed. An objective required by the applicable owner cannot be removed just because the learner struggled.

For a beginner orientation, assess simple contracts, basic proof/cost, meaningful local tests, provenance and the shared workflow. Do not score a missing graph algorithm as zero. For a graph module after prerequisites, graph representation and traversal obligations may be required. For a retrieval module, quality measures and resource trade-offs may become essential. Use the same dimension labels but scope the evidence to the owner.

### 2.5 Independence and permitted tools

Use F11 attempt classifications exactly as follows:

| Classification | Interpretation for readiness |
|---|---|
| `independent-unseen` | No prior solution exposure and no disallowed assistance; suitable for fresh-task evidence when verified. |
| `independent-recall` | Previously encountered solution reconstructed independently; useful for retention, not fresh transfer. |
| `assisted` | Substantive guidance, solution hints or generated code used; useful for practice, not an independent pass on affected dimensions. |
| `worked-demonstration` | Instructional solution studied; not independent learner work. |
| `not-assessed` | No verified performance for the claimed scope. |

Record allowed interpreter, library documentation, editor, debugging tools, time budget and accommodations before a task begins. The assessment can permit normal language references while disallowing solutions or code-generation assistance; use the owner's conditions. Contract clarification or agreed accessibility support does not automatically count as solution assistance. If a mentor suggests the key invariant, supplies code, or diagnoses the crucial defect, record which dimensions were affected. In an independent score, a dimension materially dependent on such assistance cannot exceed 1. This is a curriculum interpretation of the independence anchors, not a penalty for asking questions during practice.

A task may start independently and become assisted after a hint. Preserve the pre-hint artifact, timing and actual classification; do not retroactively call the whole attempt independent. If using AI during authorized learning, first record your own attempt, then inspect every proposed change, run unchanged and new tests, check for weakened assertions or fabricated results, and later reimplement and defend a fresh solution without AI. Never use prohibited assistance or access restricted assessment material. Use original or authorized practice tasks and F11 permissions.

## 3. Eight-dimension readiness rubric

### 3.1 Common scale

All eight dimensions use the same integer scale. Scores describe performance relative to the declared scope and task difficulty, not a universal rank. Select the highest level supported by the evidence without overlooking contradictory observations.

| Score | Meaning | General anchor |
|---:|---|---|
| 0 | Absent or fundamentally incorrect | Expected behavior demonstrably absent, unusable or incompatible with the requirement. |
| 1 | Assisted or materially incomplete/incorrect | Partial understanding, substantive assistance or unresolved material weakness. |
| 2 | Independent baseline competence | Independently satisfies the essential criteria at the assessed level; minor non-material limitations may remain. |
| 3 | Robust independent performance and transfer | Independently handles relevant variation, justifies choices and demonstrates robust understanding beyond the minimum. |

`Pending / not assessed` is not a numeric score. If no evidence was collected, use it rather than assuming 0 or 2. `N/A — reason` is reserved for genuinely excluded dimensions in a predeclared partial scope. A zero is appropriate when a behavior was actually assessed and found absent or fundamentally incorrect. Do not award 3 just for confident speech, fast typing, a long proof, or a familiar solution.

### 3.2 Dimension-specific behavioral anchors

The eight dimensions preserve the roadmap's order: contract, approach, implementation, correctness, costs, tests/debugging, transfer and evidence. R1–R8 distinguish this readiness rubric from the F06 mock rubric's D1–D8. They are not interchangeable columns.

| Dimension | 0 — absent/incorrect | 1 — assisted/weak | 2 — independent baseline | 3 — robust independent transfer |
|---|---|---|---|---|
| R1 Understand contract | Cannot identify required result or changes contract without justification. | Misses a material assumption, tie rule or constraint; needs help. | States input/output, admissible cases, mutation policy and relevant constraints accurately. | Resolves ambiguity, anticipates boundary and changed-contract consequences, distinguishes required and optional behavior. |
| R2 Derive approach | No coherent valid algorithm. | Relies on supplied pattern or material unsupported assumption. | Derives a valid baseline and selects a justified candidate for the main task. | Independently compares alternatives and rejects unsuitable patterns using concrete structural conditions or counterexamples. |
| R3 Implement independently | No usable implementation for the assessed main task. | Material defect or substantive supplied code/implementation help. | Writes a readable working solution for the main task with appropriate interface and state. | Independently implements robust behavior, handles relevant variations and explains important implementation decisions. |
| R4 Justify correctness | No valid argument, or argument contradicts behavior. | Relies on examples alone or misses a material proof obligation. | Gives a valid scope-appropriate invariant, proof or reasoning for all permitted cases of the main task, including termination. | Adapts correctness reasoning to a variant, explains rejected assumptions and preserves every applicable obligation. |
| R5 Analyze costs | No usable cost analysis or fundamentally wrong reasoning. | Material error in growth, memory, case distinction or cost assumptions. | Derives appropriate time and auxiliary/output space costs with relevant cases and assumptions. | Compares costs under changed constraints, explains model limits and distinguishes mathematical bounds from measured resources. |
| R6 Test and debug | No meaningful verification, or accepts demonstrably incorrect outputs. | Misses critical tests or depends on substantive diagnosis help. | Independently creates representative and boundary tests, checks expected outputs and verifies fixes where needed. | Uses discriminating tests, independent reference/validator and regression or relevant state checks; explains limitations and fault sensitivity. |
| R7 Transfer to unseen variation | No meaningful attempt at adapting the solution, or fundamentally invalid adaptation. | Recognizes familiar pattern but cannot independently adapt to a material changed requirement. | Independently solves a fresh changed-constraint variant at the declared level and explains necessary changes. | Handles additional relevant variation, justifies a new choice and defends correctness, costs and tests under follow-up questioning. |
| R8 Document evidence | No traceable record or demonstrably false evidence. | Missing key records, revision details, assistance or reproducibility information. | Records task, source, contract, attempt, code/reasoning, verification and limitations with traceable links. | Independently audits traceability across tasks/revisions, preserves failed evidence and communicates scope, gaps and next steps accurately. |

R2–R6 require evidence at least on the fresh main task. R7 assesses the changed-constraint task explicitly. A weak variant may leave main-task R3/R4/R6 at 2 if the main evidence supports them, but the full readiness decision remains blocked. If a variant reveals that a main-task claim was itself incorrect, revise the affected main-task score as well. Do not use the separation of dimensions to conceal contradictory evidence. A 3 in R1 or R8 can coexist with a low R7 if the learner independently recognizes the changed requirement or accurately documents the failed adaptation. Good documentation cannot rescue an invalid algorithm.

### 3.3 What to collect for each dimension

| Dimension | Representative evidence | Reviewer probe |
|---|---|---|
| R1 | Own contract and valid examples | Is this case admissible? What output is required? |
| R2 | Baseline, candidate, rejected alternatives | Why does this pattern apply? When would it fail? |
| R3 | Code revision and independent explanation | Reconstruct this state update; what changes if the input is empty? |
| R4 | Invariant, base/exit case, termination | Why can the discarded possibilities never contain a missing answer? |
| R5 | Counts, cost model, memory categories | What changes with large integers or a stricter memory budget? |
| R6 | Independent expected values, run output and regression | Which case would detect this specific fault? |
| R7 | Separate variant ID, code, proof, costs and tests | Which requirement changed and why does the former solution no longer fit? |
| R8 | F11 packet, dates, versions, permissions and decisions | Can another reviewer locate the evidence and tell what was actually verified? |

Prefer direct observations. For code tasks, inspect actual code and tests rather than accepting a statement that everything passed. If an environment deliberately disallows execution, a trace may provide useful reasoning evidence; it cannot be represented as an executed test. A full module requiring local execution remains pending until that execution is verified. If no reviewer is available, label the record self-assessed and describe the limits; never invent a second review.

## 4. Scoring, critical gates and decision rules

### 4.1 Full eight-dimension assessment

For integer scores R1 through R8, total = R1 + R2 + R3 + R4 + R5 + R6 + R7 + R8. The maximum is 8 × 3 = 24. The proposed full-module target is **at least 19/24, every dimension at least 2, and all applicable critical gates satisfied**. All eight dimensions must be assessed for this numerical rule. The roadmap proposes this target; it is not an externally validated threshold and should be reconciled with the governing owner gate if that gate differs.

Example: eight scores of 2 produce 16/24. Every dimension reaches baseline but the proposed overall target is not met. With every score at least 2, at least three scores of 3 are needed to reach 19. An otherwise high total of 22/24 can still fail if one dimension is 1. A score percentage, if recorded, is only the proportion of available rubric points, not a percentage of the curriculum mastered or the probability of being hired.

### 4.2 Non-compensatory critical gates

A non-compensatory gate means a weakness cannot be offset by excellence elsewhere. For a full module assessment, record each gate as pass, fail or pending, with evidence. Use N/A only in a predeclared partial scope with rationale; it cannot substitute for a required full-module gate.

| Gate | Requirement | Typical blocking evidence |
|---|---|---|
| C1 Correctness | Required task contracts, proof obligations and actual implementation behavior are consistent; no unresolved material correctness defect. | Wrong result, invalid invariant, nontermination or silently changed contract. |
| C2 Testing and verification | Meaningful independent expected values and appropriate checks are verified; relevant failures resolved and regression retained. | Deleted tests, tests that never exercise the core, unknown expected results or missing required run evidence. |
| C3 Independence and integrity | Independent tasks completed within declared rules; actual assistance and permissions honestly recorded. | Generated solution presented as independent, prohibited help, or unresolved provenance. |
| C4 Evidence and scope | Required dimensions observed, evidence traceable and owner requirements recorded; unresolved contradictions investigated. | Missing source revision, missing task outcome or unverified evidence needed for the decision. |
| C5 Fresh-task transfer | At least one independent unexposed main task and one independently attempted changed-constraint task demonstrate the required skills; both meet their essential contracts. | Known-answer replay only, assisted variant, or variant violates an essential constraint. |

Resource limits that are essential to the task contract belong in C1/C2 and R5. If the task has an actual target latency or memory requirement, a mathematical bound alone may not verify it. Mark measurement pending where the owner requires measured evidence; do not substitute a hypothetical budget for a passing measurement. No amount of rubric points can waive a required owner-level test, project or readiness condition.

### 4.3 Worked gate arithmetic

All the following are illustrative decisions under the proposed rule, not real learner results.

| Scores R1–R8 | Total | Minimum | Other evidence | Decision |
|---|---:|---:|---|---|
| 3, 3, 2, 2, 2, 2, 3, 2 | 19/24 | 2 | All C1–C5 pass; owner requirements met | Meets full-module target |
| 2, 2, 2, 2, 2, 2, 2, 2 | 16/24 | 2 | All gates pass | Below total target |
| 3, 3, 3, 3, 1, 3, 3, 3 | 22/24 | 1 | Other evidence adequate | Below R5 minimum |
| 3, 3, 3, 2, 2, 2, 3, 2 | 20/24 | 2 | New evidence exposes a material correctness failure | Block; revise provisional scores against actual evidence |
| 3, 2, 2, 2, 1, 2, 1, 3 | 16/24 | 1 | Simulated example in §6 | Target not met |
| 3, 3, 3, 3, 3, 3, 3, 3 | 24/24 (provisional) | 3 | Independent authorship subsequently contradicted | Block and rescore affected dimensions; no readiness claim |

The fourth and sixth rows intentionally show provisional inconsistent ratings so you can practise stopping approval immediately when new evidence contradicts a score. Do not retain those ratings as verified final scores. Preserve the original snapshot and add a correction with its rationale.

### 4.4 Partial scopes and missing evidence

For a declared partial assessment with k actually scored dimensions, report the subtotal S out of 3k, the scored IDs, excluded IDs and reason, intended but pending IDs, and the exact task scope. Do not scale this subtotal to 24. Do not apply 19/24 to a partial drill. If k = 0, report no score, not 0/0 or a percentage. If an intended dimension is pending, the planned assessment cannot pass yet, even if observed subtotal is high.

Example: a contract/cost/evidence drill assesses R1, R5, R8 at 3, 2, 3. Report 8/9, those three dimensions, and the remaining five as out of scope if declared beforehand. A full assessment with the same observations has five pending dimensions, not five N/A dimensions. Both have an observed subtotal of 8/9; neither establishes full-module readiness.

A legitimate partial assessment may have its own owner-defined criterion, such as independently deriving three small operation counts. Passing that criterion proves only the specified skill. The initial shared-standards orientation uses its own six checks (§8.1); a numerical score can support diagnosis but does not replace them.

### 4.5 Decision priority and record statuses

Use a deterministic decision order so a strong aggregate cannot hide a blocker:

1. Check for known failures of mandatory gates or required dimensions. If present, record target not met and the observed causes; retain any pending evidence separately.
2. If required evidence or gate decisions are missing, record pending / not assessed for the overall decision if no known failure already blocks it.
3. For a partial scope, report only its scoped result and limitations. Never issue a full-pass decision.
4. For a complete full assessment with all critical gates passing, check the total and minimum. Apply the owner's additional requirements.
5. If all requirements are met, record readiness within the named scope; otherwise remediate or collect missing evidence. Do not infer wider stage or job readiness.

Use the shared record review statuses `draft`, `checked`, `blocked`, `approved` separately from the assessment decision. A carefully checked record can contain a failed assessment. `approved` requires an actual authorized decision with evidence, not simply a calculated score. A self-assessment may be checked but is not an invented reviewer approval.

## 5. Reusable blank readiness rubric and remediation template

Copy this template into a practice or assessment record; do not edit the master for each learner. R = required; O = optional. Complete required fields with actual values, `N/A + reason` or `Pending + owner/next check` where appropriate. Use a stable assessment ID, an F11 problem ID for each task, and a distinct snapshot ID for each attempt or correction. Execution environment and commit or code hash are required for executed evidence. Preserve prior snapshots. Short local drills can use the compact form in §5.3; full module decisions require the full record or an equivalent traceable packet.

### 5.1 Full record — copy and fill

```markdown
# Readiness assessment — [assessment ID]

## A. Identity and scope
- R Assessment ID / snapshot ID:
- R Schema version / governing rubric version:
- R Learner/author identifier and date:
- R Record status (draft / checked / blocked / approved):
- R Parent stage / category / module / lesson or chosen track:
- R Assessment type (diagnostic / formative / readiness / reassessment):
- R Scope (full eight-dimension / partial / orientation):
- R Governing owner gate and version / reference:
- R Required objectives and prerequisite evidence:
- R Assessed dimensions; deferred/excluded objectives and reasons:
- R Baseline assessment or prior snapshot reference (N/A for first):
- O Reviewer / review method (self, partner, mentor):
- O Authorized accommodations / relevant conditions:

## B. Assessment blueprint and actual conditions
| Task ID / F11 ID | Objective / dimension | Main fresh / variant / recall | Required output and acceptance | Prior exposure | Time and permitted resources |
|---|---|---|---|---|---|
| | | | | | |

- R Actual start/end or untimed conditions:
- R Actual assistance, timing, affected dimensions and F11 classification:
- R Changed constraint and essential difference from main task:
- R Source permission / integrity status:
- R Code/test revision or hashes, environment and commands for executions:
- R Evidence index / artifact locations / verification method and result:
- R Known limitations, unexecuted checks or missing evidence:

## C. Dimension ratings
| ID | Criterion | Score 0–3 / Pending / N/A | Task IDs and concrete observation | Evidence reference / anchor rationale | Gap or next check |
|---|---|---|---|---|---|
| R1 | Contract | | | | |
| R2 | Approach | | | | |
| R3 | Independent implementation | | | | |
| R4 | Correctness | | | | |
| R5 | Cost analysis | | | | |
| R6 | Testing and debugging | | | | |
| R7 | Unseen transfer | | | | |
| R8 | Evidence documentation | | | | |

- R Scored IDs and k; subtotal / 3k (no score if k=0):
- R Intended but pending IDs; excluded IDs and reasons:
- R Full total /24 and minimum if complete; otherwise N/A:
- R Proposed numerical target result or scoped criterion:
- O Additional observation / reviewer disagreement:

## D. Critical and owner gates
| Gate | Pass / Fail / Pending / N/A with reason | Evidence and verification | Blocking issue or next check |
|---|---|---|---|
| C1 Correctness | | | |
| C2 Testing and verification | | | |
| C3 Independence and integrity | | | |
| C4 Evidence and scope | | | |
| C5 Fresh-task transfer | | | |
| Owner-specific requirements | | | |

- R Baseline decision (scope, rationale and unresolved items):
- R Is progression permitted under the governing gate? Why?

## E. Gap and remediation register
| Gap ID / R dimension / F15 error | Observation and reproduction | Cause (suspected/verified) and evidence | Priority / prerequisite owner | Corrective task and measurable acceptance | Owner / target milestone |
|---|---|---|---|---|---|
| | | | | | |

- R Targeted practice conditions / allowed assistance:
- R Evidence needed before reassessment:
- R Regression cases or conceptual checks to retain:
- R Activities allowed while progression is blocked:

## F. Fresh independent reassessment
- R New assessment/snapshot ID (Pending until scheduled):
- R Planned date or milestone; actual date when executed:
- R Fresh main task and changed-constraint task IDs (no premature exposure):
- R Conditions, actual assistance and exposure classifications:
- R New proof/code/tests/analysis and execution references:
- R New dimension ratings and critical gate results (attach full table):
- R Compare baseline and new evidence, including regressions and remaining gaps:
- R Result (met / not met / pending / scoped only) and rationale:
- R Next corrective step if needed:
- R Next delayed recall/transfer review (F15):

## G. Progression decision and maintenance
- R Current assessment decision and scope:
- R Owner-gate decision and any unresolved blocker:
- R Stage tracker entry and linked module completion gate:
- R Learner reflection / concrete next action:
- R Record verification method, reviewer or self-assessment and date:
- O Reviewer approval record (never invent):
- O Comparable score trend (retain original snapshots):
- R Amendment history: snapshot ID, change, reason, date and evidence:
```

### 5.2 How to fill the template

A defines what is being assessed, so a later reviewer does not confuse a partial drill with a full module. B makes the task measurable and establishes permitted conditions before performance. C explains the score in observable terms, not just a number. D separates essential gates from aggregate points. E converts the actual symptom into a corrective task with a measurable criterion. F records new independent observations, not promised improvements. G communicates a defensible decision and keeps a permanent history.

Examples of useful field values: “R5 = 1; derived n membership calls but claimed guaranteed linear time despite collision assumptions; trace and cost sheet attached” is better than “weak at Big-O.” “Pending: learner to run the unchanged regression on the current code revision at next local session” is better than an invented successful command. “No reviewer; self-assessed” is better than a fabricated sign-off.

### 5.3 Compact focused-drill record

```markdown
Assessment/snapshot ID, date, schema, author, status:
Scope / objective / owner gate / prior snapshot:
Task IDs, contract reference, exposure and actual assistance:
Permitted conditions, execution environment/revisions if applicable:
Scored dimension IDs and observations (score + evidence):
Excluded dimensions (reason) / pending dimensions (next check):
Subtotal / available points; scoped acceptance criterion:
Critical gates applicable to this drill and evidence:
Gap / suspected or verified cause / F15 reference:
Corrective task / acceptance / next fresh task and milestone:
Reassessment evidence, actual result or pending:
Scoped decision, limitations and next review:
Verification method / reviewer or self-assessment:
```

A compact drill may use a few lines, but its evidence and scope must still be clear. Never overwrite a failure with the compact record of a later pass.

## 6. Completed representative record — after DSA 04

### 6.1 Identity, purpose and conditions

**Simulation only.** The following record expands the roadmap's prescribed example. Every learner observation, attempted task, score and gap in this section is hypothetical. No learner interview, independent attempt, code execution, reviewer approval or successful reassessment occurred for this example. The earlier duplicate-detection demonstrations are technical teaching material, not the simulated learner's artifacts. The example models how to fill the template without making a false competency claim.

| Field | Completed example |
|---|---|
| Assessment and snapshot | `READY-04-SIM-01` / `S01` |
| Schema | F13 v1.0, proposed rubric |
| Author/date | Instructional simulation; 2026-12-15 (record example date, not an assessment event) |
| Record status | Draft instructional example; no approval |
| Scope | Full eight-dimension checkpoint after `04-Arrays-Strings-and-Hashing/`, C02 |
| Governing gate | Proposed F13 module target; actual DSA 04 `completion-gate.md` body not supplied, so independent owner-gate decision pending |
| Assessment type | Simulated baseline readiness attempt |
| Objectives | Contracts, hash/array pattern selection, independent implementation, proof, cost, tests, transfer, provenance |
| Prerequisites | Assume prior modules 00–03 studied for scenario only; no verified learner prerequisite evidence |
| Exclusions | Advanced graph/DP proofs, specialist algorithms and production deployment outside this scope; all R1–R8 assessed within DSA 04 in the simulation |
| Reviewer / conditions | Hypothetical self-assessment with practice partner; no real reviewer; untimed, local Python, standard language references allowed, no AI/solution help |
| Source | Original instructional scenario, no employer or platform question copied |
| Baseline reference | First simulated snapshot, no previous learner score |

The main task uses a duplicate-existence contract in the style of `DSA-DEMO-001` from F02–F05/F10/F12. For a hypothetical learner in this scenario it is assumed unexposed at assessment time. **For you, the worked example has already been exposed in these files**, so use it only for recall or guided practice, not an unseen assessment. Choose truly fresh analogous tasks for actual readiness.

| Task / example ID | Task type and contract | Hypothetical performance | Evidence reference within simulation |
|---|---|---|---|
| `SIM-04-A` | Main fresh task: given an ordinary finite list of exact integers (excluding bool), return exact Boolean duplicate existence; preserve input; no concurrent mutation. Core valid-input contract; checked public boundary if used. | Independently derives pair scan and set scan, implements and explains correct main solution, writes representative tests, but claims unconditional worst-case linear hash-table running time. | `SIM-E1` contract; `SIM-E2` algorithm/implementation summary; `SIM-E3` reasoning; `SIM-E4` cost claim; `SIM-E5` test observations. |
| `SIM-04-B` | Changed-constraint task: same output and no mutation; additionally constant auxiliary working units under a bounded-size integer model, no external storage; no stringent runtime deadline. | Recognizes memory condition but continues to use a growing set; cannot independently replace it with a valid alternative. | `SIM-E6` variant observation and constraint failure; `SIM-E7` traceability notes. |

Both tasks are hypothetical original practice tasks. Assumed no assistance in the simulation. Actual time, code/test revisions, Python version, commands, execution results and artifact files: N/A (no execution or actual attempt). The `SIM-E` identifiers are labels for the observations in this document only, not claims that external files exist. In a real record replace them with actual artifact references and verification results. Prior exposure, allowed resources, actual assistance and code evidence must be established, not assumed.

### 6.2 Completed dimension ratings

The following is the exact eight-score sequence from the roadmap's example, with added instructional observations to explain the anchors. Baseline = 3, 2, 2, 2, 1, 2, 1, 3.

| Dimension | Score | Hypothetical observation and rationale | Gap or next check |
|---|---:|---|---|
| R1 Contract | 3 | `SIM-E1`, `SIM-E6`: independently distinguishes arbitrary order, duplicate value versus identity, empty/singleton, preservation and the added memory cap; correctly explains that only the resource condition changes. | Retain precise constraints on fresh tasks. |
| R2 Approach | 2 | `SIM-E2`: independently derives exhaustive pair scan and selects set membership for the unconstrained main task; limited comparison of alternatives. | Compare memory-constrained candidates. |
| R3 Implementation | 2 | `SIM-E2`: main implementation hypothetically satisfies the valid-input contract; learner can explain the state update. No actual implementation is executed here. | Reimplement from scratch under the new cap. |
| R4 Correctness | 2 | `SIM-E3`: main proof uses the invariant that processed values are distinct and the set equals their elements until a match; justifies false at exit and finite iteration. | Re-derive proof after changing the representation. |
| R5 Costs | 1 | `SIM-E4`: states the hash scan is guaranteed worst-case linear without a hash/equality cost or collision assumption. Material model error. | Derive pair count, expected/worst bounds and bit-cost qualifications. |
| R6 Tests/debugging | 2 | `SIM-E5`: independently proposes representative empty, singleton, separated duplicate, distinct and negative cases for the main Boolean contract; no material main-task defect assumed. | Add checks for no mutation and changed resource constraints on the fresh variant. |
| R7 Transfer | 1 | `SIM-E6`: understands the new space restriction but reuses the growing set, failing the variant's resource contract. | Independently select and implement a suitable bounded-memory alternative. |
| R8 Evidence | 3 | `SIM-E7`: hypothetically records both attempts, identifies the failed condition, retains unsuccessful evidence and distinguishes assumptions from measurements. | Maintain this discipline on reassessment. |

Arithmetic: 3 + 2 + 2 + 2 + 1 + 2 + 1 + 3 = **16/24** (about 66.67% of rubric points). Scored IDs R1–R8, k = 8, none pending or excluded in the simulated numerical rating; lowest score = 1. The total is three points below 19 and R5/R7 violate the minimum. This is not a measured mastery percentage. The actual user's competence is not assessed.

The main-task implementation/proof/test ratings and the transfer rating have distinct scopes as defined in §3.2. The main-task contract does not impose the constant-auxiliary-space requirement; the variant does. Do not lower the main-task implementation solely because the variant failed, but do not claim full correctness across both tasks. If review reveals a defect in the main-task proof or tests, correct those ratings as well.

### 6.3 Critical and owner gates

| Gate | Simulated status | Rationale |
|---|---|---|
| C1 Correctness | Fail | Variant violates a required resource constraint, even if its Boolean output is correct. |
| C2 Testing and verification | Pending | Main tests described in simulation; no demonstrated variant resource verification or actual executed evidence. |
| C3 Independence and integrity | Pass within scenario only | No assistance and original authorized tasks assumed; not verified for a real learner. |
| C4 Evidence and scope | Pass for illustrative record only | Scope and simulated observations are explicit; real owner gate and learner artifacts remain pending outside simulation. |
| C5 Fresh-task transfer | Fail | Required changed-constraint task not solved within its contract. |
| Owner-specific requirements | Pending | Actual completion-gate body and its learner evidence are unavailable. |

**Simulated decision: target not met; no progression under the proposed full-module gate.** The failing numerical and transfer gates are sufficient to deny the hypothetical pass even if remaining evidence were collected. The appropriate next action is targeted remediation of R5 and R7, not repeating every DSA module or artificially raising unrelated scores. Actual readiness remains `not-assessed`.

### 6.4 Completed remediation plan

Two concrete gaps are preserved from the roadmap: hash assumptions and transfer under a changed memory constraint. The following corrective activities are guided learning, not reassessment. Use F15 error IDs when that template is available; the simulated labels below are provisional.

| Gap | Symptom and cause | Priority and owner | Corrective activity | Acceptance criterion |
|---|---|---|---|---|
| `SIM-G05` / R5 / `SIM-ERR-05` | Unqualified worst-case linear claim. Hypothesized cause: conflates membership calls with actual hash table cost and average/expected behavior with worst case. Confirm by asking for the model and a collision example. | High; DSA 01, 04 SC01 hashing collisions, F05. | Count all pairs for n = 4, 5 and a general n; explain the set scan's assumptions and memory use; distinguish worst, expected and amortized reasoning. | Independently derive n(n−1)/2; correctly label all-distinct pair time Θ(n²) and auxiliary Θ(1) in the unit-cost model; explain conditional expected linear set work, collision-dependent worst case and O(n) extra entries; mention bit-cost limits. |
| `SIM-G07` / R7 / `SIM-ERR-07` | Reuses set despite explicit constant auxiliary working-space rule. Hypothesized cause: remembers a pattern rather than selecting by the new contract. Confirm by asking for candidate memory usage and discarded alternatives. | High; DSA 04, F10, F02, F04, F12. | Write a candidate table for the constrained variant; reject set storage, examine pair enumeration and sort-based alternatives; prove and test a valid method on a small guided task. | Independently select a solution meeting no mutation and constant auxiliary working units under the stated model; supply proof, time and space analysis, known-answer and independent checks; explicitly justify rejected candidates. |

These causes are plausible interpretations of the hypothetical symptoms, not established real diagnoses. The learner must demonstrate the conceptual issue before a real cause is marked verified. If the learner actually understands collisions but omitted a qualifier in writing, a concise precision drill may be more appropriate than reteaching hash tables.

**Guided calculation for G05:** on a distinct list of length 4, the first index compares with three later values, the second with two, the third with one, and the last with none. Total = 3 + 2 + 1 = 6. For n = 5, total = 4 + 3 + 2 + 1 = 10. General sum = n(n−1)/2. The set scan on an all-distinct list makes n membership calls and n insertions; the count of calls is not the count of all underlying hash/equality operations. Under the bounded-size and expected constant-time hash-table operation assumptions with amortized resizing, it has expected Θ(n) total time on that workload. Under pathological collisions, time can become quadratic. Space is O(n) auxiliary entries, Θ(n) on distinct inputs. Actual integer hash/equality work can depend on bit length. Do not promise worst-case linear performance or equate expected and amortized analysis.

**Guided candidate review for G07:**

| Candidate | Contract compatibility | Cost and trade-off |
|---|---|---|
| Set scan | Reject: growing auxiliary set violates constant-space condition. | Conditional expected linear time; up to n stored entries. |
| Pair enumeration with two indices | Accept for the stated finite-list, bounded-size model without stringent time limit. | Quadratic worst-case time; constant auxiliary working units; no mutation. |
| Sort a copy and scan adjacent pairs | Reject: copy alone needs linear auxiliary entries. | Comparison sorting plus scan; preserves original but exceeds extra-space constraint. |
| Sort original list in place and scan | Reject: mutation forbidden; Python sort may also require extra workspace. | Do not infer constant auxiliary space merely from the phrase in-place. |
| Approximate duplicate detector | Reject: exact Boolean contract cannot be replaced by a probabilistic answer without authorization. | May offer space/quality trade-offs under a different contract. |

For the guided bounded-memory solution, compare each pair of distinct indices until a match; if no match occurs, every pair is unequal. The loops range over finite indices, so termination follows. Loop indices and constant control state are O(1) auxiliary units in the stipulated unit-cost model, not a guarantee of constant physical bytes for arbitrary-size inputs. The original list is not included in auxiliary space. Use F02/F05 for the full proof and cost record; F04/F12 for known-answer, differential and side-effect checks. This is a reasoning exercise, not a new executed benchmark. A real memory cap in bytes would require a defined scope and appropriate measurement; do not declare it satisfied from the count alone.

**Retained checks:** empty and singleton return false; separated repeats return true; a distinct list returns false; valid negative/zero integers behave normally; the input list remains unchanged. These examples do not alone certify the resource bound. Inspect implementation allocations and prove the extra-space behavior; use measurement as required by the actual contract. If validation is a separate public boundary, include its work and error policy in end-to-end assessment.

### 6.5 Planned fresh reassessment and progression record

| Field | Completed plan / actual status |
|---|---|
| Reassessment ID | `READY-04-SIM-02` (planned illustrative ID only) |
| Milestone | After both corrective activities and an independent review of their acceptance criteria; real date pending |
| Fresh task selection | A genuinely unseen array/hash problem and a genuinely unseen changed-resource or changed-output variant, selected without exposing solutions; actual IDs pending |
| Conditions | No AI or substantive hints; agreed language references and environment; record actual assistance and time |
| Required artifacts | Two F11 records, fresh implementation/revisions, proof, cost analysis, explicit expected tests, actual run results, variant constraint reasoning, independent defense |
| New scores and critical gates | Pending; no numeric improvements assumed |
| Acceptance | R5 and R7 at least 2, all remaining dimensions at least 2, full total at least 19, C1–C5 pass, and all actual owner requirements met |
| Next review | F15 delayed recall and transfer after successful reassessment; date and outcome pending |
| Progression | Blocked under simulated proposal; real learner readiness and actual module exit remain unassessed |
| Verification / approval | Instructional example checked for arithmetic and logical consistency; no actual learner approval |
| Amendment history | S01 is initial simulated record; S02 planned, no executed amendment |

If R5 and R7 each improve from 1 to 2 and every other score remains unchanged, the total would be 18/24, not 19. This arithmetic is a conditional illustration, not a forecast. Strengthen genuine competence rather than manufacture another point: e.g. independently justify alternatives and limitations sufficiently for R5 or R7 to meet the robust anchor. On a real reassessment, score all eight dimensions from new evidence; other ratings may fall, improve or stay unchanged. Never carry forward an unobserved 3 automatically.

## 7. Diagnostic and remediation workflow

### 7.1 From observation to corrective action

```text
Declare scope and acceptance criteria
          |
Select fresh tasks and record conditions
          |
Collect independent observable evidence
          |
Score anchors + evaluate critical gates
          |
   All requirements met? ---- yes ---> scoped progression + delayed review
          |
      no / pending
          |
   Known gap? ---- no ---> collect missing evidence / reassess
          |
         yes
          |
Reproduce symptom -> test cause -> targeted practice
          |
Check correction on old regression (learning evidence)
          |
New independent main task + changed-constraint task
          |
Rescore all required dimensions, preserve snapshots
```

The important distinction is between a symptom, a hypothesis and a verified cause. A wrong answer is an observation; “does not know binary search” is a broad hypothesis. A trace showing that a particular bound excludes the target when the loop updates the wrong endpoint is more precise. Reproducing and isolating the failure supports a targeted correction. A material evidence gap may need additional verification rather than conceptual reteaching.

Use this procedure in order:

1. Identify the exact objective and task contract that were not satisfied. Preserve code, test, proof or observation and the attempt conditions. Do not erase an incorrect solution.
2. Determine if the issue is an actual defect, a limitation in the assessment, an unresolved assumption, missing evidence or a discrepancy between reviewers. Ask the learner to explain before attributing a cause.
3. Reproduce the issue on the smallest suitable example or reasoning question. Keep it within the original contract. For code failures, preserve the failing input and expected/actual result; use F04 and F12.
4. Identify a prerequisite owner and the smallest useful correction. Classify the cause as suspected or verified. Use targeted guided practice if necessary; label assistance.
5. Define a measurable acceptance criterion before correction. For example, “derive the recurrence and peak live stack for two new examples,” not “study recursion more.”
6. Rework the original failure and retain the regression. This verifies the correction in a known context; it is not unseen transfer.
7. Choose new unexposed tasks and reassess independently under declared conditions. Include one changed-constraint task for module readiness. Keep the baseline and all new outcomes.
8. Compare like with like; if task difficulty, assistance, timing or rubric changes, report these changes. Update the module completion gate and F15 review plan, or retain the blocker if evidence is incomplete.

### 7.2 Gap classification and targeted activities

| Gap category | Common observation | Targeted corrective activity | Evidence of correction |
|---|---|---|---|
| Prerequisite/concept | Cannot explain list aliasing or integer equality | Return to Stage 1 owner; trace and predict two small examples | Independent explanation and code with expected results |
| Contract/constraints | Confuses subarray and subsequence; ignores no-mutation rule | Compare valid/invalid interpretations; write a pre/postcondition | Correct contract and valid counterexample on new task |
| Pattern selection | Applies shrinking window without checking sign assumptions | Compare pattern prerequisites and construct a signed counterexample | Reject invalid candidate and justify a valid alternative |
| Correctness | Invariant true at entry but not preserved | Trace smallest failure; repair invariant/algorithm and exit argument | Independent proof with initialization, preservation, exit and termination |
| Implementation | Off-by-one error or accidental aliasing | Reproduce boundary; isolate index/state update; repair | Regression fails before and passes after; fresh boundary task |
| Complexity | Equates Big-O with worst case or omits recursion stack | Derive operation counts, label case and model, draw live call stack | Correct analysis of new code, auxiliary/output distinction |
| Testing/debugging | All expected values generated by candidate itself | Design independent known answers and a simple reference | Meaningful suite detects a specific planted fault |
| Transfer | Can repeat answer but cannot adapt | Contrast two structurally related contracts; fade hints | Independently solve a different unexposed variation |
| Evidence/provenance | Reports pass without code/test revision or source | Reconstruct a traceable packet from authorized artifacts | Reproducible evidence or honest pending status |
| Time/recovery | Leaves no time to check important boundaries | Untimed correctness practice then a bounded authorized mock | Complete essential workflow with verified outputs; use F06/F08 |

These are suggested categories and practices, not exhaustive diagnoses. A learner may have several related gaps. If one prerequisite causes failures in R2, R3 and R4, address it before drilling three isolated symptoms. Track each affected dimension, but avoid counting the same gap as three separate achievements after correction.

### 7.3 Prioritization, workload and feedback

Repair known critical correctness, integrity or essential verification failures before polishing presentation. Address foundational gaps that block many later tasks before niche optimization. Prefer one or two specific objectives in a practice session rather than a long list of unrelated weaknesses. Preserve safe parallel activity: if a hash-analysis gap blocks the owner module's completion, the learner can still revise proof vocabulary or practise already accessible foundational topics without falsely marking the prerequisite complete.

A useful feedback message includes the observed behavior, the expected criterion, the smallest helpful explanation and the next task. Example: “The set approach returned the correct Boolean, but it retained one entry per distinct value, so the constant-space variant fails. Compare pair enumeration and the set approach under the new space rule; explain the trade-off, then implement a fresh task.” This is more actionable than “improve problem-solving.” Avoid judgments about personality or ability based on one attempt.

A suggested practice cycle is: review the relevant concept, work one guided task, complete one independent near-transfer task, then return after a delay to a different mixed problem. Retrieval from memory and practice spread over time can help retention; their effectiveness depends on the material and circumstances. The intervals and pass thresholds used here are planning choices, not universal optima. Use F15 to record actual dates and adjust based on observed performance. If recall fails, reduce task difficulty or revisit a prerequisite; if recall succeeds but transfer fails, practise selecting among competing patterns instead of memorizing more solutions.

### 7.4 Reassessment snapshots and reviewer calibration

A comparable snapshot includes the assessment ID, rubric version, objective scope, task family/difficulty, conditions, assistance, evidence, R scores, critical gates and decision. Keep both pre- and post-remediation snapshots. For example, a score of 16/24 under no-AI conditions and 21/24 with solution hints do not establish a five-point independent improvement. Similarly, 8/9 on a focused drill cannot be compared as an increase over 16/24 on a full module. Report them separately.

If two reviewers assess the same packet, each should rate the anchors against the actual evidence before discussing differences. Resolve disagreement by checking the contract, permitted conditions, exact implementation and observations. Do not automatically average or select the higher rating. Preserve both initial ratings and the justified reconciled decision. When a material disagreement cannot be resolved, record pending and use a new assessment. Calibrate with common example packets; do not claim empirical inter-rater reliability without a suitable study.

A single low score may reflect a poorly specified task or inaccessible setup rather than a competency deficit. Confirm that the instructions and conditions were clear and that the task actually assesses the stated objective. Accommodations or alternative demonstration formats may be appropriate when they preserve the relevant skill being tested. Record them without unnecessary sensitive information. Do not penalize accent, presentation preference or unrelated typing speed in a rubric intended to assess correctness and engineering judgment.

## 8. Progressive curriculum application and engineering relevance

### 8.1 Shared-standards orientation gate

Use the following six checks from the module roadmap. These are orientation requirements, not an advanced DSA examination. Record each check with evidence, result and any corrective action. Do not replace them with 19/24 alone.

| Check | Observable evidence at entry | Boundary / if blocked |
|---|---|---|
| O1 | Explain why all 15 files exist; locate owner/revisit points and select records for a small task. | Revisit F01 and F07 if confused. |
| O2 | Independently produce a small original problem's contract, baseline, simple proof, cost, readable Python, known-answer tests, oracle and source/error records (F02/F04/F05/F10/F11/F12/F15). | Revisit relevant Stage 1 skills; use only introductory algorithm reasoning. |
| O3 | Reproduce or critique a benchmark; distinguish theoretical growth, measured runtime, traced Python allocations and total resource limits. | F03/F05; production-level benchmark not required at entry. |
| O4 | Complete illustrative mock/OA reviews; distinguish simulated and executed evidence, explain integrity and role-plan limitations. | F06/F08/F14 awareness only. No real employer assessment required. |
| O5 | Reproduce the available inventory comparison, identify missing snapshots and leave historical migration rows unresolved. | F09: a complete historical or stage-only comparison cannot be independently reproduced without missing inventory. Demonstrate the available path comparison and explain the limit; keep unavailable comparison pending, not a learner failure. |
| O6 | Explain a lesson plan (F07), use F13, correct an error and attempt a fresh beginner task without AI. | Discrete math readiness is separately checked in DSA `00-Stage-3-Overview/`. |

All applicable checks require evidence. If an educational check fails, address the named prerequisite and reassess. If required administrative artifacts are missing, record the separate blocker; the learner may continue learning the concepts, but do not falsely certify the unavailable inventory verification or an unconditional curriculum freeze. The module roadmap expressly separates historical migration approval from learner ability. Use the actual governing gate when available.

### 8.2 Reuse across the eight DSA categories

The table maps the rubric to curriculum categories at inventory level, without changing their topic ownership. Module numbers refer to the DSA stage, not Stage 1. Assess relevant objectives only at the required depth; core/advanced/specialist scope is governed by the actual track map and owner gates when authored.

| Category / module IDs | Evidence to emphasize | Example fresh changed constraint |
|---|---|---|
| C01 Algorithmic Foundations and Problem-Solving: 00–03 | Contracts, traces, mathematical cost, elementary proofs and independently runnable tests | Change search return contract or input bounds. |
| C02 Sequence, Search, Sorting and Range Patterns: 04–08, 10, 13, 14 | Pattern conditions, index/range conventions, boundary and collision cases | Negative values, no mutation, tie rules or memory restriction. |
| C03 Abstract and Advanced Data Structures: 11, 12, 15–17, 25 | Representation invariants, operation sequences, amortized behavior, query/update trade-offs | Change update frequency or impose queue/heap capacity. |
| C04 Graph Algorithms and Network Optimization: 18, 24 | Directedness, connectivity, edge weights, path validity and algorithm preconditions | Permit negative edge weights or disconnected components. |
| C05 Algorithm Design Paradigms and Optimization: 09, 19–21, 23, 28 | Recurrence, pruning, exchange arguments, state sufficiency, termination | Modify feasibility rule or optimization objective. |
| C06 Specialized Mathematical, Bitwise and String Algorithms: 22, 26, 27 | Representation, arithmetic/bit assumptions, exact vs probabilistic results | Change integer magnitude or text unit/normalization contract. |
| C07 Applied DSA for Data, Systems and AI Engineering: 29–32 | Quality metrics, workload, memory, latency and reproducible exact-reference comparisons | Change recall target, resource limit or workload distribution. |
| C08 Interview Preparation, Practice and Integrated Capstones: 33–38 | Unseen mixed tasks, independent defense, role evidence and repeated reassessment | Remove pattern labels, change requirements during a mock, or alter capstone workload. |

For every module exit, collect at least one fresh problem and one changed-constraint task, valid contracts, scope-appropriate proofs, cost models, tests and provenance. A data structure may require sequences of operations rather than a single call; approximate methods may require an error bound or quality measure rather than exact output agreement; applied benchmarks may require joint resource/quality acceptance. These are appropriate adaptations of the same eight dimensions, not permission to discard essential owner requirements.

### 8.3 Integration with stage overview, progress tracker and capstones

Use the existing paths; do not create additional mandatory curriculum directories. An optional personal practice workspace may contain individual record instances and evidence, but the project tree remains unchanged.

| Existing integration point | What to link |
|---|---|
| `C01-Algorithmic Foundations and Problem-Solving/00-Stage-3-Overview/SC01-Learning-Prerequisites-and-Progress/progress-tracker-and-readiness-checklist.md` | Baseline evidence, scoped readiness decisions, prerequisite status. |
| Each module `completion-gate.md` | Actual owner criteria, F13 snapshot, unmet requirements and retest decision. |
| Module `practice-questions.md`, `pattern-and-prerequisite-map.md`, `Projects/` where present | Task IDs, objective coverage, evidence and prerequisite relationships. |
| Stage `practice-bank-and-progress-tracker.md` | F11 IDs, assessment snapshots, next review and outstanding gaps. |
| Stage `core-advanced-and-specialist-boundaries.md` and `learning-sequence-and-prerequisite-map.md` | Required track scope and progression dependencies. |
| Stage `stage-completion-standard.md` | Governing stage acceptance and actual evidence; reconcile if different from proposed F13 target. |
| DSA 38 `Assessment_Pack/readiness-evidence-and-retest-log.md` | Preserved baseline, independent mixed assessment, follow-up defense and retest records. |
| DSA 38 `SC04-Remediation-Revision-and-Retest/` | `06-gaps-remediation-and-revision-plan.md` and `12-post-assessment-remediation-and-retest.md` own capstone remediation depth. |

At DSA 38, use the actual stage standard and capstone requirements rather than extrapolating an early readiness score. Include relevant toolkit/project verification, independent coding and debugging, explanation of algorithmic choices, quality/resource evidence, mock/OA evidence where required and role-relevant follow-up. The stage tree lists these owners; their detailed requirements are not established by a filename alone. If an owner gate has not yet been authored, mark it pending rather than invent an override. F06 mock scores describe interview behavior; F13 covers curriculum competence. They may both provide evidence but do not mechanically convert one score vector into the other. F14 role preparation may prioritize certain tasks but does not waive core requirements or establish hiring probability.

### 8.4 Engineering applications and trade-offs

The same evidence-first thinking is useful in industry: a code review, test suite and reproducible performance investigation establish different aspects of readiness. For a backend engineer, an LRU cache must preserve invariants across updates, eviction and edge capacities. For a data engineer, deduplication must preserve the agreed semantics under data size and memory conditions. For an ML or AI engineer, exact and approximate retrieval methods must be compared under compatible quality requirements. For an infrastructure or agent platform engineer, scheduling logic must meet defined resource and ordering constraints. These are examples of relevant engineering evidence, not claims that all employers use this rubric.

A readiness rubric brings consistent criteria and actionable feedback, but scoring consumes time and remains judgment-dependent. A small daily drill needs a concise evidence record; a production-sensitive capstone needs a detailed packet. Standardization should support learning rather than create repetitive paperwork. Avoid counting file completion as competence, optimizing for points instead of correctness, or using a local toy benchmark as a deployment guarantee. An experienced engineer also recognizes when evidence is insufficient to approve a change.

## 9. Guided exercises, independent practice and common mistakes

### 9.1 Guided exercises (with instructional outcomes)

**G1 — Separate evidence types.** A learner reads the set-scan solution, then writes it from memory two days later, then solves a different unexposed problem with an AI hint about the key data structure. Classify each. Outcome: worked demonstration, independent recall (assuming no disallowed assistance), assisted. None establishes unassisted fresh transfer for the last task. Preserve all three records.

**G2 — Score a small packet.** Assume a hypothetical contract drill has R1=3, R5=2 and R8=3; the other five dimensions are explicitly excluded. Outcome: 8/9 on three dimensions; no full-module inference. If the remaining dimensions were intended but their records were lost, mark pending instead of excluded.

**G3 — High score with critical failure.** Suppose provisional ratings sum to 22/24 and a new test proves the implementation mutates input against its contract. Outcome: block progression immediately, revise contradicted ratings, preserve the original score and failing evidence; fix the code and reassess. The total does not waive correctness.

**G4 — Arithmetic and remediation.** Use the simulated baseline in §6. Increase R5 and R7 hypothetically from 1 to 2. Outcome: 18/24, minimum 2, still below 19. No actual improvement occurred; new tasks and gate verification required. Identify a concrete quality improvement rather than trying to earn a point through unrelated activity.

**G5 — Cause versus observation.** A learner reports `False` for duplicate input `[2,4,2]` using adjacent-only comparison on an unsorted list. Observed wrong answer is valid evidence; an unsupported sortedness assumption is a plausible cause, verified by inspecting the algorithm and contract. Corrective practice: compare sorted and arbitrary-order conditions and retain separated-duplicate regression; then choose a fresh pattern-selection task. Do not claim all adjacent scans are wrong; on sorted data the strategy is appropriate.

### 9.2 Independent exercises (solutions intentionally omitted)

Complete these without AI-generated solutions, prior answer exposure or substantive hints when collecting independent evidence. Normal tool/documentation use is governed by the declared conditions. If you have already seen a variant's answer, label recall or select a different unexposed task.

**I1 — Build an orientation assessment.** Choose a simple original task suited to the preceding programming stage. Map at least three observable objectives to artifacts, define allowed tools, identify deferred advanced topics, and create the compact record. Assess evidence without inventing a score for unobserved dimensions.

**I2 — Audit a full score vector.** Independently create two hypothetical eight-dimension vectors: one meeting the numerical target and one with a high total that fails the individual minimum. Add a separate critical-gate failure and explain the resulting decisions. Preserve the distinction between simulation and actual assessment.

**I3 — Fresh no-AI problem.** Ask a practice partner to select an authorized, unexposed array/sequence problem at your current level; do not request the solution. Record the contract, baseline, selected approach, proof, implementation, costs, known-answer and oracle tests, revisions and actual outcomes. Fill F13 ratings and critical gates with evidence. A self-selected task is acceptable if its prior exposure is honestly recorded.

**I4 — Fresh changed-constraint task.** Have the partner select a new variation changing an essential condition (memory, allowed mutation, tie handling, input order or required output). Derive the new solution independently, explain why the previous method may not fit, and supply correctness, cost and explicit tests. The exact problem must remain unexposed until the assessment. Do not substitute a known worked example from this document.

**I5 — Targeted remediation.** Select a real gap from I3/I4 or a prior authorized practice attempt. Preserve the observed symptom, identify a suspected cause and test it, choose the smallest corrective activity, define measurable acceptance, and schedule a fresh no-AI retest. Record the actual result or pending status. If no gap is found, document that observation and a fresh challenge instead of inventing a failure.

**I6 — Advanced revisit after owner modules.** Audit an integrated project or capstone with at least two task snapshots and a changed requirement. Check proof/cost/verification links, applicable benchmark quality constraints, permissions, assistance and reproducibility. Compare the owner-specific gate against F13, reconcile differences with explicit authority, and explain what remains unverified. Do not assess specialist content before its prerequisites or use a rubric score to certify production deployment.

### 9.3 Common mistakes and troubleshooting

| Mistake | Consequence | Corrective action |
|---|---|---|
| Counting solved questions or read files as mastery | Exposure masquerades as competence | Assess independent unseen and changed-constraint work. |
| Treating missing evidence as zero or automatic pass | Inaccurate diagnosis or false confidence | Distinguish observed absence, pending and declared N/A. |
| Normalizing partial results to 24 | Misleading comparison with full module | Report scored IDs and original denominator. |
| Letting high scores compensate for invalid output or prohibited assistance | False progression | Apply critical gates before aggregate acceptance. |
| Using F06 mock score as F13 score | Different criteria conflated | Link observations; rate F13 dimensions independently. |
| Recording a guessed cause as verified | Incorrect remediation | Reproduce, inspect and test the cause. |
| Replaying a known corrected solution as unseen transfer | Overstates independent ability | Label recall/regression; choose new unexposed tasks. |
| Keeping only the best score | Hides regressions and changes of conditions | Preserve all comparable snapshots and context. |
| Improving tests by deleting failures | Conceals real defects | Keep unchanged regression, inspect actual code and verify correction. |
| Assuming one practice pass equals permanent readiness | Retention not established | Use delayed recall and new transfer through F15. |
| Requiring advanced topics at beginner orientation | Misaligned assessment | Use only scoped objectives and explicit deferred owners. |
| Treating a missing historical curriculum file as learner failure | Administrative issue mistaken for competence | Record historical blocker in F09 separately. |
| Overclaiming job readiness from one rubric | Unsupported career inference | Use F14 and actual role evidence; DSA is one component. |
| Giving vague feedback such as “practise more” | No measurable next action | Name the exact weakness, corrective task, criterion and retest. |

## 10. Mastery verification, progression and maintenance

### 10.1 File-level acceptance gates

The following seven checks verify your understanding of F13 itself. They do not automatically certify DSA 04 or later modules. Use actual observed evidence and mark pending if not assessed. Advanced owner content remains deferred at entry.

| Gate | Objective | Required independent evidence | If not met |
|---|---|---|---|
| M1 | LO1 | Correctly classify exposure, recall, assisted work, independent unseen transfer and unassessed scope. | Revisit F11 classifications and compare examples. |
| M2 | LO2 | Draft a task blueprint linking observable objectives to appropriate fresh/changed-constraint work. | Rewrite vague objectives using actions and measurable criteria. |
| M3 | LO3 | Apply all eight anchors to a representative packet and justify each by an observation. | Calibrate on a simpler packet; distinguish an anchor from a guess. |
| M4 | LO4 | Correct full and partial arithmetic, minimum and critical decisions; handle pending and N/A honestly. | Repeat G2–G4 with new values; inspect scope. |
| M5 | LO5 | Diagnose a real or explicitly simulated gap using observation, cause evidence and priority; separate missing evidence. | Reduce example and test the hypothesis. |
| M6 | LO6 | Create a measurable corrective task, preserve baseline, conduct or honestly plan fresh independent reassessment; real pass requires actual reassessment evidence when applicable. | Revise acceptance; collect actual new evidence before claiming improvement. |
| M7 | LO7 | Produce a traceable scoped decision linked to F11, owner gate and F15; explain limitations and demonstrate independent defense. | Audit artifacts and revise unsupported claims; reassess on new task. |

Pass all applicable file-level checks with evidence before marking F13's learning objectives complete. If reassessment has not yet occurred, record the plan as learning evidence only, not an independently achieved remediation outcome. A simulated record is suitable for understanding arithmetic and workflow, not for claiming actual personal competency. The six shared-standards checks in §8.1 and the governing owner gate remain separate requirements.

### 10.2 Final self-review checklist

- [ ] Scope, rubric version, objective and required prerequisite are declared before assessment.
- [ ] Fresh and changed-constraint tasks are genuinely unexposed for claimed independent evidence.
- [ ] Permitted resources, actual assistance, exposure and source permission are recorded.
- [ ] All intended scores are supported by observable artifacts or explicit pending status.
- [ ] Partial subtotal, assessed denominator and excluded/pending dimensions are correctly reported.
- [ ] Full score and individual minimum are calculated correctly without inflating a partial result.
- [ ] Critical correctness, verification, integrity, evidence and transfer requirements are separately satisfied or blocked.
- [ ] Main-task and variant evidence are distinct; contradictory observations are investigated and scores corrected.
- [ ] Gap observations and causes are distinguished, and targeted activities have measurable criteria.
- [ ] Regression evidence is preserved and not mislabeled as fresh transfer.
- [ ] Reassessment snapshots contain new independent evidence; no improvement has been fabricated.
- [ ] Actual owner-specific requirements and progression status are documented; historical migration gaps stay separate.
- [ ] Delayed review, remaining limits and next action are recorded with F15 when available.

### 10.3 Continued use and record maintenance

At entry, use F13 to establish a diagnostic baseline and understand the learning workflow. During DSA 01–03, apply it to elementary reasoning and testing. During algorithm/data-structure modules, use full or scoped records at appropriate checkpoints. During applied modules and capstones, include explicit resource and quality obligations, independent explanations and fresh follow-ups. Revisit previous gaps when they recur; don't overwrite earlier records or repeatedly rehearse the same answer to claim progress.

When the authoritative module or stage standard changes, retain the old schema version and its evidence. Record what changed, why, how comparison is affected and who authorized the update. Reconcile administrative mapping in F09 rather than renaming curriculum files. If a required file or evidence is absent, record its status and the next verification action; do not infer approval from a filename, an overall score or the existence of this template. The goal is to develop reliable engineering judgment and independent competence over time, not simply complete the rubric.

**End of F13 — Readiness Rubric and Remediation Template.**
