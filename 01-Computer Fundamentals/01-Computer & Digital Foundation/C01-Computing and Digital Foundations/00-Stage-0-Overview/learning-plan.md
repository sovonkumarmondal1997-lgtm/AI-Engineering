# Stage 0 Learning Plan

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `00-Stage-0-Overview/`  
**File:** `learning-plan.md`  
**Version:** 1.0 — 2026-11-29  
**Audience:** Complete beginner; independent, local-first learning

## 1. Purpose, prerequisites and learning objectives

A learning plan is a written arrangement of what you intend to learn, why it matters, when you will study it, what you will practise, and what evidence will show that you can use it. It converts a curriculum into manageable sessions without changing the curriculum itself.

A roadmap answers **what should be learned and in what dependency order**. A learning plan answers **how will I allocate my available time to learn it and verify the result?** A progress tracker answers **what have I actually demonstrated?** These three documents work together, but they are not interchangeable.

The unit of progress is a demonstrated capability, not the number of pages read, videos watched, hours spent or files created. Your aim is to become able to explain, perform and verify the relevant tasks independently. A plan is a prediction about how to reach that result; when the prediction is inaccurate, update the plan rather than lower the learning requirement.

This file governs study of the overview module and provides a reusable method for planning subsequent modules. It does not prescribe a completion date for the entire AI engineering curriculum, redesign the project tree, introduce new required projects, or certify production readiness.

### 1.1 Prerequisites

Before finalizing your personal plan, gather the following information from earlier files. Do not invent a result if you have not performed an assessment.

| Required input | Existing file or source | What to bring into the plan |
|---|---|---|
| Initial readiness | `stage-prerequisites-and-learning-objectives.md` | Entry checklist and unresolved access or literacy gaps |
| Arithmetic baseline | `beginner-diagnostic-and-basic-arithmetic-refresher.md` | Actual score, missed concepts, correction and retest status |
| Authorized practice environment | `safe-lab-environment-and-tooling-guide.md` | Workspace and safety status; restrictions or blockers |
| Platform capability | `windows-linux-macos-command-equivalence-guide.md` | Chosen OS/shell, completed operations and recovery gaps |
| Ordered dependencies | `module-dependency-and-study-order.md` | Current position, next module and blocking prerequisites |
| Required depth | `core-prerequisite-vs-deferred-depth-mastery-matrix.md` | Core mastery, awareness and deferred-depth decisions |
| Optional topics | `optional-depth-and-revisit-guide.md` | Revisit triggers rather than unscheduled optional study |
| Vocabulary and diagrams | `engineering-glossary-and-architecture-diagram-index.md` | Terms and diagrams requiring practice |
| References | `authoritative-learning-resources-and-reference-register.md` | Appropriate reading and verification status |
| Learning method | `lesson-template-and-learning-method.md` | Completed or pending sample lesson, evidence and feedback |

You may create a provisional plan at the beginning of session A and refine it here during session F. If a diagnostic, lab or other prerequisite is unfinished, mark it honestly and allocate remediation before the dependent task. A pending safety requirement prevents live practice until resolved. No prior programming experience, paid course, cloud account, accelerator or fixed daily study duration is required.

### 1.2 Learning objectives

After studying this file, you should be able to:

1. Distinguish a learning roadmap, a learning plan and a progress tracker.
2. Turn a broad learning objective into an observable task with conditions and evidence.
3. Schedule all seven overview sessions A–G in the prescribed order, covering the 14 original files.
4. Choose a realistic study cadence, estimate time, and reserve explicit remediation time.
5. Combine theory, guided practice, independent recall, independent exercise and reflection.
6. Use actual assessment evidence to update the schedule and decide whether to proceed or remediate.
7. Write a feasible five-session rolling plan, including remediation and an independent assessment.
8. Identify the next permitted learning action without treating the schedule itself as proof of mastery.

## 2. Planning fundamentals

### 2.1 The anatomy of a learning session

A **session** is a bounded period of focused work. A **learning outcome** is the knowledge or action you intend to demonstrate at its end. A **prerequisite** is knowledge, a skill or an authorized resource needed before a task can be performed safely and meaningfully. A **gate** is a condition that must be met before a dependent activity proceeds. **Evidence** is a result that can be examined, such as a calculation, a diagram, a command transcript or a written explanation. **Remediation** means targeted work to correct an identified gap, followed by reassessment.

A well-planned session has one primary outcome. It can contain multiple small activities that support that outcome. For example, the outcome of a shell session might be independently inspecting and copying a disposable file; reading about paths, following a demonstration and testing an unfamiliar filename are supporting activities, not unrelated objectives.

| Planning field | Question to answer | Example |
|---|---|---|
| Objective | What will I be able to demonstrate? | Locate and read a disposable file from the correct directory |
| Prerequisite | What must already be true? | Authorized non-elevated workspace and basic path awareness |
| Reading | What material directly supports the objective? | Selected section of the command-equivalence guide |
| Practice | What will I do? | Predict, execute and inspect a safe file-read operation |
| Evidence | What will I record? | Sanitized command/output pair and explanation |
| Gate | How will I decide that the objective is met? | Read the correct file independently and explain the result |
| If blocked | What will I do instead of guessing? | Record the error; consult local help; retry with a simpler safe input |
| Estimate | How much focused time will I reserve? | 30 minutes, adjustable after the first attempt |

### 2.2 An objective must be testable

Use the form:

> I can **[observable action]** under **[conditions]** and show **[evidence]**, meeting **[acceptance criterion]**.

| Vague objective | Testable objective | Evidence |
|---|---|---|
| Understand computers | Explain CPU, RAM and storage using a saved-note scenario without reading a prepared answer | A short explanation and labeled conceptual diagram |
| Learn arithmetic | Convert a fresh set of byte/bit and time quantities, showing calculations and units | Written answers with corrected errors and retest result |
| Learn the terminal | Independently locate, list, read, create a directory and copy a disposable file in one authorized shell | Sanitized transcript and explanation |
| Study architecture | Redraw D00 with a legend, labeled relationships and explicit abstractions | D00 and independent file-saving diagram |
| Learn research | Build traceable reference records and cross-check a claim | Completed learner reference register |

These examples guide session design; they do not replace the original acceptance thresholds. If a session-level criterion is narrower than a file-level or module-level gate, complete the remaining requirements in later blocks.

### 2.3 Plan the outcome, then the activities

```text
Curriculum objective and required depth
                |
                v
What evidence would demonstrate it?
                |
                v
Which prerequisites, reading and exercises are needed?
                |
                v
Allocate time -> practise -> assess -> record actual results
                |
                v
       Is the relevant gate satisfied?
          /                       \
        Yes                        No / blocked
         |                            |
 Record result and next action    Diagnose gap or constraint
         |                            |
 Next permitted objective         Remediate, replan, retest
                                      |
                              Reassess the same gate
```

This is a feedback loop: the assessment result changes the next plan. It is similar in spirit to engineering work in which testing a component reveals whether the initial assumptions were correct. The analogy is not a formal software delivery process and does not require project-management tooling.

### 2.4 Use M, A and D to control your time

The existing mastery matrix distinguishes M (independently demonstrate at the relevant gate), A (explain in simple language), and D (defer deeper implementation to the responsible module). Use those existing classifications, not a new personal standard.

- Allocate independent performance time to current M requirements. Reading alone is insufficient.
- Allocate explanation, comparison or diagram-reading time to A requirements. Advanced implementation is unnecessary at this point.
- Record a D topic's owner and revisit trigger in the existing backlog. Do not schedule its advanced implementation in the overview merely because it is interesting.
- If an apparently optional concept blocks an immediate objective, check the dependency map and mastery matrix. Learn the missing prerequisite at the necessary depth; do not permanently defer it.

For example, a short explanation of the GPU is appropriate now. CUDA kernel development is not an overview requirement. By contrast, correctly distinguishing a bit from a byte cannot be deferred past the arithmetic gate.

## 3. Canonical overview study schedule — Sessions A–G

The following is the prescribed orientation work plan. Preserve the file names, their order and the original estimated time ranges. Session letters are planning groups, not necessarily single sittings or calendar days. Maintain informal source and progress records from the beginning, then consolidate them in the corresponding files when reached.

| Session | Files to study, in order | Estimated focused time | Output / gate |
|---|---|---:|---|
| A | `README.md`; `stage-prerequisites-and-learning-objectives.md` | 45–60 min | Personal readiness statement and stage map |
| B | `beginner-diagnostic-and-basic-arithmetic-refresher.md` | 60–120 min | Diagnostic, corrections, fresh retest |
| C | `safe-lab-environment-and-tooling-guide.md`; `windows-linux-macos-command-equivalence-guide.md` | 90–120 min | Safe workspace, shell identity and command transcript |
| D | `module-dependency-and-study-order.md`; `core-prerequisite-vs-deferred-depth-mastery-matrix.md`; `optional-depth-and-revisit-guide.md` | 60–90 min | Ordered dependency plan and depth/revisit decisions |
| E | `engineering-glossary-and-architecture-diagram-index.md`; `authoritative-learning-resources-and-reference-register.md` | 60–90 min | Glossary, mental model, verified source records |
| F | `lesson-template-and-learning-method.md`; `learning-plan.md`; `downstream-roadmap-handoff-map.md` | 60–90 min | Sample lesson, weekly schedule and handoff map |
| G | `progress-tracker-and-mastery-checklist.md`; revisit any failed gate | 60–90 min | Recorded evidence, final overview gate, next module |

The stated overall estimate is **8–12 focused hours**, with additional time if remediation or unfamiliar computer interfaces require it. The individual ranges sum to 435–660 minutes (7 hours 15 minutes–11 hours). The overall estimate is a rounded planning envelope, not a precisely derived total or a guarantee; it allows for additional review and coordination. Keep the session ranges intact. Your actual time may exceed them, particularly when completing the expanded independent exercises. The ranges are not a cap on studying or an authorization to skip evidence.

### 3.1 Session A — Orientation and entry readiness

- **Primary outcome:** Navigate the curriculum and establish an honest entry baseline.
- **Before:** No programming or advanced mathematics required. Confirm access to the material and an approved place to keep notes.
- **Activities:** Identify discipline, stage, category and module; explain the purpose of the two stages; complete the entry checklist; write a provisional schedule and identify blockers.
- **Evidence:** Stage map, next module, readiness declaration, available learning environment and unresolved items.
- **Decision:** Address entry access issues. Arithmetic and live safety results may still be pending because they are addressed in B and C; do not report them as passed.

### 3.2 Session B — Arithmetic diagnostic and remediation

- **Primary outcome:** Demonstrate the basic arithmetic needed for the next foundational topics.
- **Before:** Attempt the baseline diagnostic honestly; do not read its answers first.
- **Activities:** Complete Form A, identify mistakes by concept, study relevant explanations and worked examples, complete independent problems, then attempt the fresh diagnostic.
- **Evidence:** Baseline score, correction log, fresh retest score and explanations of at least two answers.
- **Decision:** Fresh score at least 13/16 with all designated mandatory core items correct. If a core item is wrong, remediate and take a new equivalent test even if the total score is high enough. Use the arithmetic file's exact rubric.
- **If blocked:** Reserve extra time for the affected topic rather than rereading the entire arithmetic file without a specific goal.

### 3.3 Session C — Authorized workspace and command operations

- **Primary outcome:** Use one chosen OS and shell safely and independently at the required introductory level.
- **Before:** Establish device permission, an appropriate private location and the minimum tooling. Do not perform live operations until the relevant safety requirements are satisfied.
- **Activities:** Study the safety guide first, create an authorized workspace with disposable data, establish a non-elevated session, practise inspection and copying, and deliberately recover from a safe missing-file error. Use only the applicable platform commands.
- **Evidence:** Sanitized workspace inventory, shell identity, commands and actual outputs, original/copy verification and safety checklist.
- **Decision:** All safety criteria must pass. Demonstrate the five required independent shell operations (location, list, read, create a directory, copy), safe error recovery, and the required cross-shell explanations.
- **If blocked:** Use an approved conceptual or simulated exercise only where permitted and label it as such. Schedule the outstanding live gate after authorized access is available. Never try to force a pass through privilege escalation or system changes.

### 3.4 Session D — Dependencies and depth decisions

- **Primary outcome:** Explain the sequence and the boundary between required and deferred learning.
- **Before:** Review your readiness and current progress; use the supplied dependency map.
- **Activities:** Explain the Stage 0 module order, practise ordering at least five selected prerequisite pairs, identify capstone dependencies, classify five matrix rows and maintain a personal optional-topic backlog.
- **Evidence:** Dependency diagram, depth decisions and at least three concrete future revisit triggers; no blocked current requirement treated as optional.
- **Decision:** The dependency and mastery-matrix criteria are satisfied. A glossary-based optional exploration may be recorded as pending until the relevant glossary and source are available; complete it in E before the overview exit.

### 3.5 Session E — Glossary, diagrams and authoritative references

- **Primary outcome:** Communicate fundamental system concepts with traceable evidence.
- **Before:** Review the introductory system model, basic vocabulary and safety status.
- **Activities:** Draw D00, independently redraw it for saving a file, explain the required terms, record examples and counterexamples, and assemble the reference register. Complete the bounded optional exploration from D if pending.
- **Evidence:** Labeled diagrams, at least eight independently explained glossary terms including CPU, RAM, storage, OS, file and shell; at least six terms in the file-saving explanation; example/counterexample/source records for five words; at least four traceable reference records from three authoritative publishers with one cross-check.
- **Decision:** Meet the glossary, source register and outstanding revisit-guide criteria. D01–D19 remain assigned to future owner modules.

### 3.6 Session F — Learning method, personal schedule and handoff

- **Primary outcome:** Establish a reusable, evidence-based way to study future engineering topics.
- **Before:** Bring forward diagnostic results, safety evidence, the study order, references and provisional schedule. If the dedicated learning plan was not yet available earlier, use your provisional plan.
- **Activities:** Use the lesson template and complete one original sample lesson with a separate independent check. Refine your A–G schedule, plan the next five sessions including remediation and independent assessment, and complete the downstream handoff map.
- **Evidence:** Sample lesson, written personal schedule, explicit remediation slot, next action, and handoff explanations (Linux and Python plus at least two other downstream connections).
- **Decision:** The current learning-plan file may be complete before the entire F session is complete. The downstream handoff file still must be studied; do not mark F passed early.

### 3.7 Session G — Consolidation and overview assessment

- **Primary outcome:** Establish whether the overview exit gate has been demonstrated.
- **Before:** Address all 14 deliverables, gather actual evidence, and identify remaining gaps. Reconcile temporary notes into the existing tracker and source register.
- **Activities:** Perform the roadmap's final knowledge and independent practical checks, verify the arithmetic and safety gates, review the readiness packet, score competencies and remediate failed criteria.
- **Evidence:** Completed tracker entries, actual dates, assessment scores, sanitized evidence and remediation/retest decisions.
- **Decision:** Move to `01-Computer-Systems-and-Digital-Literacy/` only after the complete overview gate passes. A scheduled end date does not authorize progression.

## 4. Designing an individual study session

### 4.1 The suggested 60-minute learning block

The following timing pattern is the roadmap's recommendation. Adjust it to the task and your ability; the minutes are not a scientifically established optimum or a mandatory deadline.

| Activity | Minutes | What to do | Expected output |
|---|---:|---|---|
| Recall and prerequisite check | 10 | Answer a short question without notes; confirm needed resources and safety | Ready / needs remediation / blocked decision |
| Theory | 15 | Read a relevant explanation, define unfamiliar terms and build a mental model | Short explanation or diagram |
| Guided work | 15 | Follow a worked example, predicting the outcome before checking | Annotated attempt with actual result |
| Independent exercise | 15 | Use a fresh example without copying the guided solution | Independent answer or demonstrated operation |
| Reflection and evidence | 5 | Compare expected versus actual results; record gaps and next action | Updated note and assessment status |
| Total | 60 | One main learning outcome | Inspectable evidence or a documented blocker |

```text
0          10             25             40             55    60 min
| Recall   | Theory       | Guided work  | Independent  | Log |
```

For an arithmetic remediation block, you may spend longer on independent problems and less on reading. For a final assessment, dedicate most of the time to independent execution. For a lab, safety and preflight checks must not be shortened merely to fit the timebox. If your focus period is shorter, split the work at a natural checkpoint and reserve the remaining activities for the next block; do not omit independent practice.

### 4.2 Guided practice, retrieval and spaced review

**Guided practice** helps you learn a procedure with examples and support. **Independent practice** checks whether you can apply it to a different input without relying on the example. **Retrieval practice** means trying to recall or reconstruct an explanation or solution before opening the notes; checking and correcting the response afterwards is essential. **Spaced review** means returning to previously studied material at separated intervals instead of doing every repetition consecutively.

A simple review pattern for weak retention is to revisit the material after a day and again after a week, as suggested by the roadmap. Adjust intervals to actual performance and your schedule. The purpose is to check retention, not to impose a universal calendar or add a mandatory week-long wait after passing the overview gate.

| When | Example recall activity | If the answer is incomplete |
|---|---|---|
| Beginning of a block | Explain why RAM and storage differ without notes | Check the explanation and correct the contrast |
| After about one day, if retention is weak | Convert a new byte quantity to bits | Identify the missing unit relationship and retry |
| After about one week, if retention is weak | Explain relative path resolution using a new directory example | Rebuild the mental model and practise again safely |

Use current required material first. Optional advanced reading should not consume the time allocated to unresolved core learning outcomes.

### 4.3 Worked session card — RAM versus persistent storage

This example follows the roadmap's original planning fields. It illustrates how to convert an awareness-level concept into a relevant practical observation without claiming mastery of memory architecture.

| Planning field | Worked example |
|---|---|
| Objective | Explain RAM vs persistent storage and demonstrate creating and reopening a test note |
| Prerequisites | Identify the OS and locate a private workspace |
| Reading | Introductory system model; relevant resource register |
| Practice | Save a file, close the editor, reopen and inspect the contents |
| Evidence | Sanitized observations and a diagram, not a screenshot containing personal data |
| Gate | Explain why a saved file and current working memory are distinct |
| If blocked | Record error, consult local help, repeat with a simpler file |

**Procedure (illustrative 60-minute block):**

1. Recall what an application, RAM and storage are. Confirm that the practice folder is authorized and the test file name is unused.
2. Read the glossary explanations. Predict what will happen when you save a new plain-text note and close its editor.
3. Create the note with fictional text in the authorized workspace, save it, close the editor and reopen the saved file. Do not use an important existing file or change system settings.
4. Repeat with a different disposable filename and contents without copying the previous procedure. Explain the difference between actively used memory and the saved file.
5. Record the observed content and your explanation. Do not claim that reopening a note measures RAM usage, proves crash durability, or proves that every byte was written to physical storage immediately. Operating-system caching, durability and memory measurement belong to later modules.

| Observation field | Learner record |
|---|---|
| Predicted result | |
| Actual result | |
| What I can infer from the result | |
| What this observation does not prove | |
| Evidence location (sanitized) | |
| Independent explanation | |
| Result and next action | |

The blank cells are intentional. They must be filled from your own attempt, not copied as fabricated observations.

## 5. Build a feasible schedule

### 5.1 Establish your capacity

Estimate how much focused study time is genuinely available after your other obligations. Distinguish planned focused minutes from total elapsed time: breaks, setup delays and interruptions may increase elapsed time without increasing focused practice. Choose a cadence that you can sustain. There is no requirement to study a certain number of hours every day.

| Capacity question | Personal answer |
|---|---|
| How many days can I study in a typical week? | |
| What duration can I usually focus for? | |
| Which sessions need uninterrupted access to a computer? | |
| What workspace or accessibility constraints apply? | |
| Which obligations limit my study time? | |
| How much time will I reserve for remediation and review? | |
| When will I reassess the plan? | |

Add the planned durations and compare them with available time. If the schedule exceeds your capacity, distribute it across more days or weeks. Do not remove a mandatory exercise. A break is not evidence of learning, but rest and setup time should still fit your real calendar.

### 5.2 Worked example — planning the entire overview

The following is one feasible illustrative allocation within the original ranges, not a claim about your actual availability or current mastery. A primary session may be split across two or more sittings.

| Session | Planned minutes | Main evidence | Admission or transition condition |
|---|---:|---|---|
| A | 60 | Stage map and readiness statement | Access and navigation established |
| B | 90 | Diagnostic, correction log and fresh retest | Arithmetic gate satisfied |
| C | 120 | Safe workspace and independent shell evidence | Relevant safety preflight before live work; pass safety and operation requirements |
| D | 75 | Dependency, mastery and revisit records | Required depth and dependencies identified |
| E | 75 | D00, glossary and reference records | Complete any pending glossary-based revisit exercise |
| F | 90 | Sample lesson, personal plan and handoff | Complete each of the three files in order |
| G | 75 | Tracker, final assessments and readiness decision | All required evidence present; failed gates remediated |
| Subtotal | 585 | Seven study groups | No mandatory gate omitted |
| Additional reserve | 45 | Targeted remediation or review | Allocate where actual evidence shows a need |
| Total planned | 630 | 10 hours 30 minutes | Extend the schedule if necessary |

The additional reserve is separate from the diagnostic correction and review already included in the base sessions. If you need more than 45 minutes for an identified gap, schedule it. If you do not need all the reserve, use it for a weak-retention review or leave it unused. Neither using the reserve nor finishing early is a mastery criterion.

### 5.3 Illustrative weekly calendar

This example assumes up to two focused blocks on some days and 630 minutes of available study time across seven days. The schedule is conditional on the preceding requirements being satisfied. It does not assign a start date or assume that you have this time available.

| Day | Planned work | Focused minutes | Evidence / checkpoint |
|---|---|---:|---|
| 1 | A (60); B first block (30) | 90 | Readiness statement; baseline attempt |
| 2 | B remaining block (60); remediation reserve (30) | 90 | Correct misconceptions and pass a fresh diagnostic before dependent work |
| 3 | C safety and initial lab (60); C independent practice (60) | 120 | Authorized environment and command transcript; separate safety and practical checks |
| 4 | D (75); reserve or review (15) | 90 | Ordered dependencies, depth decisions and revisit plan |
| 5 | E (75); first part of F (15) | 90 | Glossary, D00 and source records; begin lesson-template work |
| 6 | F remaining work (75) | 75 | Complete sample lesson, schedule and handoff |
| 7 | G (75) | 75 | Independent assessment, tracker and exit decision |
| Total | A–G plus reserved review/remediation | 630 | 10 hours 30 minutes |

Use the reserve on the day of a relevant blocker where possible. For example, if the day-2 retest does not pass, postpone the dependent work and use another available block for targeted arithmetic remediation. Do not count an unused reserve as completed learning. If the required handoff file is not available, record that dependency and postpone its work rather than inventing a completed artifact.

### 5.4 Alternative: one short block at a time

If longer sessions are not feasible, use 30-minute blocks. The same illustrative 630 minutes can be scheduled as 21 blocks. Keep the order A–G. A session that is not a multiple of 30 minutes may share a block with the start of the next session after its relevant transition requirements are met. If a natural checkpoint requires a longer block, rearrange your capacity or use approved accommodations rather than rush the task.

| Availability example | Planning arithmetic | Approximate scheduling implication |
|---|---|---|
| 30 minutes, five days per week | 150 focused minutes per week | 630 minutes spans five study weeks if no additional work is required |
| 60 minutes, five days per week | 300 focused minutes per week | 630 minutes spans three study weeks if no additional work is required |
| 90 minutes, seven days per week | 630 focused minutes per week | One study week in the illustrative case, subject to breaks, flexibility and gate results |

These are capacity examples, not completion promises. Actual needs vary. The original 8–12-hour estimate does not require every learner to finish in the same calendar week. Do not rush a fresh test, live lab or safety assessment to meet a calendar target.

### 5.5 Personal A–G planning worksheet

Complete the worksheet using actual available time. You may update planned dates and durations as evidence becomes available. Do not overwrite actual scores or pretend that a plan is an observed result. Use `progress-tracker-and-mastery-checklist.md` for the final authoritative learner status records.

| Session | Planned date or block(s) | Estimated focused minutes | Prerequisite / unresolved gap | Evidence to produce | Planned review or remediation |
|---|---|---:|---|---|---|
| A | | | | | |
| B | | | | | |
| C | | | | | |
| D | | | | | |
| E | | | | | |
| F | | | | | |
| G | | | | | |
| Reserve | | | | | |

## 6. Guided exercise — prepare the next five study sessions

A rolling plan covers your next few actions and is refreshed as you make progress. It is different from the complete A–G plan: the latter ensures total curriculum coverage, while the rolling plan makes the immediate work actionable. Your next five blocks may be drawn from any current position in the overview, subject to the original study sequence.

### 6.1 Worked example

Assume a hypothetical beginner has completed A and the first baseline attempt in B, but confused bits and bytes. The numbers and status below are examples of planning, not actual learner evidence. The learner reserves time to correct the misconception before attempting a fresh test and does not begin live shell practice before safety setup.

| Block | Estimate | Primary outcome | Dependency | Reading / practice | Evidence and decision |
|---|---:|---|---|---|---|
| 1 — B remediation | 30 min | Correct bit/byte confusion | Baseline attempt and identified error | Relevant arithmetic explanation; two guided and three new independent examples | Correction log; explain the unit relationship |
| 2 — B independent assessment | 45 min | Demonstrate arithmetic readiness | Remediation completed | Fresh equivalent diagnostic; review after attempt | Actual score and mandatory-item results; proceed only if gate passes |
| 3 — C safety setup | 45 min | Establish authorized practice environment | B transition satisfied in the prescribed sequence | Safety guide; GUI workspace and authorization checks | Inventory, safety preflight; no unsafe live work |
| 4 — C guided operations | 45 min | Inspect and navigate disposable files | Relevant safety preflight passed | Applicable platform examples; predict and execute each command | Sanitized observations and error notes |
| 5 — C independent assessment | 30 min | Perform required independent shell operations | Guided work and safety requirements satisfied | Fresh names; independent operations and safe missing-file recovery | Actual evidence, safety decision and next action |

This rolling window is 195 focused minutes. It contains 75 minutes of additional B work and 120 minutes of C work. The B work is in addition to the assumed earlier baseline block, so actual totals must be reconciled with the complete plan. If block 2 does not pass, replace the next planned dependent block with remediation and a fresh retest, then reschedule C. Do not mark blocks 3–5 completed in advance.

### 6.2 Your independent five-session plan

Use your real current position and available time. Write an observable outcome and a prerequisite for each block. Include at least one explicit remediation slot and one independent assessment; if no known gap exists yet, reserve a conditional slot for a gap revealed by assessment. Mark which existing files you will use. Include the actual next action, not simply the name of a distant module.

| Block | Planned date/time | Estimated minutes | Outcome and source/file | Dependency | Evidence / acceptance criterion | If blocked |
|---|---|---:|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |
| 5 | | | | | | |

**Review before starting:** Identify the remediation slot and independent assessment in your table. Confirm the total fits your capacity, confirm that dependencies precede dependent activities, and check that no mandatory activity has been omitted. If your next action requires a file that has not yet been developed, record it as pending and continue only with permitted prerequisite work.

## 7. Adapt the plan using real results

### 7.1 End-of-session record

After each block, update your plan with actual time and the evidence status. Transfer competency scores and evidence locations to the existing tracker. The example fields below are for planning decisions, not a replacement scoring system.

| Field | Learner record |
|---|---|
| Session / block and date | |
| Planned outcome | |
| Planned focused minutes | |
| Actual focused minutes | |
| Evidence produced and location | |
| What I could do without assistance | |
| What remains unresolved | |
| Relevant gate result (pass / remediation / blocked / pending) | |
| Next action and planned time | |
| Revisit date if retention is weak | |

### 7.2 Remediation workflow

1. Identify the exact failed skill, expected result and actual result. Do not describe an entire module as failed if the evidence identifies a narrower gap.
2. Classify the issue: missing prerequisite, misconception, execution error, unavailable resource, safety or authorization issue, or weak retention.
3. Choose the smallest safe corrective exercise that addresses the cause. Consult the relevant existing file or authoritative resource.
4. Perform guided correction if needed and then attempt a fresh independent check. Do not merely repeat the memorized answer.
5. Record the result and adjust upcoming blocks. Keep the previous failure in the evidence history rather than silently replacing it.
6. Proceed to dependent work only when the applicable gate is satisfied. If an access or safety blocker persists, seek authorized assistance; do not bypass the restriction.

| Failure or blocker | Appropriate response | Replanning decision |
|---|---|---|
| Diagnostic result 12/16 | Identify missed concepts, practise and take a fresh equivalent test | Reserve a B remediation block; do not claim a pass |
| Diagnostic result 15/16 but a designated core item is wrong | Correct that core misconception and retest | Same rule: the score alone cannot pass the gate |
| Cannot independently copy a disposable file | Check location, destination and shell-specific syntax; practise with a fresh name | Repeat the relevant independent check in C |
| No authorization for a managed device | Stop live work and arrange approved access or permitted simulation | Leave the live gate pending; reschedule |
| Cannot recall RAM versus storage after a delay | Use the glossary, a contrasting example and a fresh recall question | Schedule a short review after a day and again after a week if needed |
| Wants to learn Kubernetes before basic file navigation | Record a deferred topic and revisit owner | Protect current core practice time |

### 7.3 Example of a revised plan

Suppose the illustrative rolling plan's second block produces a failing arithmetic result. The original third block was C safety setup. Revise the third block to focus on the missed arithmetic concept, add a fresh assessment, and move C to the next available authorized computer block after the relevant B transition passes. Preserve the old planned date and actual result in your record. The revised plan may take an additional day, and the overall estimate may increase. This is a legitimate response to evidence, not a curriculum failure.

### 7.4 Mastery is not a time measurement

Use the existing competency scale: **0** = cannot explain or do; **1** = can follow guided steps; **2** = can perform independently and explain the result. Apply the scale to the competency at the appropriate required depth. Awareness-level objectives require an independent explanation at that level, not advanced implementation. A safety gate is separately pass/fail and cannot be averaged away. Record actual assessment outcomes, not predictions.

A learner who uses two hours but cannot perform an operation without copying is not yet independent. A learner who demonstrates the required competency in less than the allocated time can record the actual result and use remaining time for review or another permitted outcome. Neither should skip other mandatory evidence.

## 8. Overview completion and transition control

The schedule must cover every original file and the existing overview exit requirements. This summary is a planning reminder; the detailed rubrics remain in their owner files and final tracker. No additional pass score or project is introduced.

| Gate | Evidence required | Scheduling implication |
|---|---|---|
| Structural alignment | Correct curriculum path and next module; all 14 deliverables addressed | Cover A–G and resolve outstanding entries |
| Arithmetic | Fresh diagnostic at least 13/16 and all designated core items correct; independent explanations | Remediate failed required items and retest |
| Safety | Authorized non-elevated workspace, disposable data, safe failure, no prohibited actions; all safety criteria pass | No live activity before relevant preflight; unresolved safety failure prevents exit |
| Basic operation | Five independent shell operations, original/copy inspection and safe missing-file recovery; two cross-shell explanations | Allow separate independent practice time |
| Conceptual clarity | D00, required glossary evidence and final knowledge check at least 8/10; mandatory items 7 (units), 8 (safety), 10 (next module) correct | Revisit misconceptions with fresh examples |
| Learning readiness | Study plan, sources, dependency map, mastery and revisit records, completed sample lesson and handoff | Include the remaining F and G work |
| Evidence quality | Actual observations distinguished from expected and simulated results; sensitive information removed | Record evidence at each block, then consolidate |
| Final competence | All core overview competencies reach score 2; independent practical assessment passes | Move on only after all requirements are satisfied |

The overview is an entry and learning-governance module. Its completion does not establish completion of Stage 0 modules 01–19, the Stage 1 Linux stage, or any downstream engineering discipline. The next Stage 0 module is `01-Computer-Systems-and-Digital-Literacy/`, after the full overview exit gate. The existing capstone and stage-exit requirements remain unchanged.

## 9. Common mistakes, limitations and engineering relevance

| Mistake | Why it causes problems | Better practice |
|---|---|---|
| Scheduling every optional topic in the same week | Current prerequisites lose practice time | Use the M/A/D matrix and optional backlog |
| Equating study duration with mastery | Familiarity can mask inability to perform independently | Demonstrate the task with fresh inputs |
| Repeatedly watching the same tutorial | Recognition is not the same as independent retrieval or execution | Alternate examples with independent practice and corrective feedback |
| Setting vague goals | There is no way to verify the outcome | Write an observable action and evidence criterion |
| Treating a fixed deadline as a gate | A schedule can finish with missing competencies | Replan according to actual evidence |
| Concealing failed attempts | Future learning depends on unreliable assumptions | Record the gap, remediation and retest |
| Ignoring safety to save time | Real systems or personal data may be exposed to avoidable risk | Stop and resolve the safety blocker first |
| Creating unnecessary files or tools | Organization displaces learning and can conflict with the project tree | Use the existing records and a simple schedule |

In professional engineering, teams often break a large objective into smaller outcomes, clarify prerequisites, estimate effort, test results and revise their work when assumptions fail. Your study plan develops the same habits at a beginner level. For instance, an engineer diagnosing a data pipeline must first confirm input access and expected data, then reproduce a fault and verify recovery. Simply spending a day on the issue would not show that the pipeline is repaired. Later disciplines teach the actual engineering processes and acceptance requirements; this analogy does not introduce them as present learning tasks.

A rigid plan offers predictability but can fail when a prerequisite takes longer than expected. A completely unstructured plan can accommodate interruptions but can lose focus and obscure missing evidence. Use an ordered, adaptable plan: preserve mandatory outcomes, adjust time and review frequency, and choose the simplest tool you can maintain. No planning technique guarantees learning, and the suggested timings are not universal optima.

## 10. Knowledge assessment and completion checklist

### 10.1 Self-check questions

Answer without referring to the worked examples, then compare your explanation with the guidance. These questions support learning-plan readiness; they do not replace the final overview knowledge check or introduce a separate numerical passing threshold.

1. How does a learning plan differ from a roadmap and a progress tracker?
2. Why is reading three chapters not sufficient evidence of an independent practical competency?
3. Rewrite “learn the shell” as an observable learning objective with evidence and a condition.
4. What are the five activities in the suggested 60-minute block, and why must the independent exercise be retained?
5. Why might you review a concept after a day and again after a week? Are these intervals mandatory for every topic?
6. A learner scores 15/16 on the fresh arithmetic diagnostic but misses a designated core item. Can the arithmetic gate be marked passed?
7. What should you do if a live lab requires authorization that you do not have?
8. Explain how an optional concept differs from an unresolved prerequisite.
9. What is the difference between an expected result and an actual observation?
10. When may you proceed to `01-Computer-Systems-and-Digital-Literacy/`?

### 10.2 Answer guidance

1. The roadmap defines scope and dependency sequence; the plan assigns work and time; the tracker records actual evidence and status.
2. Reading can support understanding, but a practical competency requires independent performance and an explanation of the result.
3. Example: independently locate and read a disposable file in an authorized shell and record the actual output and path explanation.
4. Recall/prerequisites (10), theory (15), guided work (15), independent exercise (15), and reflection (5). Independent work checks whether you can transfer the procedure without copying; timings may be adjusted.
5. Spaced retrieval helps identify weak retention. The suggested intervals are adjustable review triggers, not universal requirements.
6. No. Both the score threshold and all designated core items must pass on a fresh equivalent assessment.
7. Stop live activity, seek approved access or permitted alternative evidence, and keep the live gate pending if it has not been demonstrated.
8. An optional topic is not necessary for the immediate gate; a missing prerequisite required now must be resolved rather than deferred.
9. An expected result is a prediction; an actual observation is obtained during execution or measurement. Simulated evidence must be labeled separately.
10. Only after all overview deliverables and mandatory gates have been satisfied, including safety, arithmetic, knowledge and independent practical checks.

### 10.3 Current-file completion checklist

- [ ] I have reviewed my actual diagnostic results, safety status and prescribed study order, or explicitly recorded unresolved blockers.
- [ ] I have prepared a written feasible schedule covering A–G and all 14 files in order.
- [ ] I have chosen a cadence based on my own available time rather than an arbitrary deadline.
- [ ] I have prepared my next five study blocks with duration estimates and prerequisite information.
- [ ] At least one explicit remediation slot and one independent assessment are present.
- [ ] Each planned outcome has a relevant source or existing file, a practical activity where applicable, and an evidence expectation.
- [ ] I understand how to distinguish planned duration, actual time, actual evidence and mastery.
- [ ] I have a process for recording failed attempts, revising the plan and taking fresh assessments.
- [ ] I have identified my immediate next action without skipping the remaining overview files.

**Completion requirement:** A written, feasible plan covering A–G, an actionable next step and explicit remediation time. The next five-session exercise must include a remediation slot and independent assessment. Reassess your plan from actual results. Completing this planning file does not automatically pass session F or the overview module.

## 11. Next learning action

If you are studying this module for the first time, use your actual position in the A–G plan. The next file in the prescribed file sequence is `downstream-roadmap-handoff-map.md`; complete it after satisfying the applicable requirements of this file. Then use `progress-tracker-and-mastery-checklist.md` in session G to consolidate evidence and evaluate the full overview gate. If either file is not yet available, record the dependency and do not fabricate its completion.

Keep this plan as a reusable planning reference. Update your personal session records and estimates as you learn; do not change the original curriculum order, named files, depth classifications or assessment thresholds without an explicitly authorized curriculum revision.
