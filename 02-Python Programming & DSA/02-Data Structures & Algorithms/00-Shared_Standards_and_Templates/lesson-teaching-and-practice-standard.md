# Lesson Teaching and Practice Standard

**File F07 — Shared DSA instructional standard and reusable lesson template**  
**Schema version:** 1.0 (proposed curriculum standard)  
**Audience:** A learner beginning Data Structures & Algorithms after Programming & Computational Thinking.  
**Use:** Initial orientation, every subsequent DSA lesson, module review, and capstone preparation.

## 1. Purpose, scope and learning outcomes

### 1.1 Position in the curriculum

```text
02-Python Programming & DSA/
└── 02-Data Structures & Algorithms/
    └── 00-Shared_Standards_and_Templates/
        └── lesson-teaching-and-practice-standard.md
```

This file defines **how a DSA lesson is taught, practised, evaluated and revisited**. It is both a learning guide for the learner and an instructional specification for anyone preparing or reviewing lessons. It does not replace a lesson on arrays, trees, graphs, dynamic programming or any other individual algorithm. It explains the process those lessons must follow so that learning produces independent engineering competence instead of a collection of memorized answers.

A lesson is not complete simply because the explanation is correct or a code sample runs. The learner must understand the problem, develop a justified solution, translate reasoning into implementation, verify behavior and adapt the idea to another problem. At the appropriate level, the learner must also communicate cost, trade-offs and limitations. An excellent explanation is valuable teaching material; it is not evidence that the person reading it has acquired the skill.

This is a stage-wide standard. `00-Stage-3-Overview/` in C01 establishes the stage's learning objectives and prerequisites. Keep that existing directory name even though DSA is the second stage listed under this discipline. The individual modules own technical depth; the shared files own reusable procedures and records. The teaching standard is first read in orientation after F01, before working deeply with F02–F05 and F12. File-generation order and learning order are not the same. If a companion file has not been authored yet, use a minimal provisional record consistent with F01, and reconcile the fields when it becomes available. Do not treat a filename as proof of its actual contents.

### 1.2 Prerequisites: reuse, not repeat

| Upstream owner in `01-Programming & Computational Thinking/` | What to reuse | Quick readiness check |
|---|---|---|
| 01 Computational Thinking and Program Design | Problem decomposition, contracts, pseudocode, tracing and basic invariants | Explain what must be true before and after a simple search. |
| 02 Python Core Language and Data Types; 03 Control Flow and Iteration | Lists, sets, dictionaries, equality, loops and conditionals | Predict the behavior of membership before and after an insertion. |
| 04 Functions Scope and Functional Programming | Functions, arguments, return values and side effects | Write a Boolean function that does not modify its input. |
| 05 Problem Solving Collections and Algorithmic Habits | Elementary complexity, data structure selection and recursion | Explain why comparing every pair does more work than one scan on large distinct lists. |
| 06 Exceptions Validation and Resource Management; 11 Python Typing and Interface Contracts | Input validation, explicit errors and type annotations | Explain why an annotation alone does not reject invalid input. |
| 09 Testing and Systematic Debugging; 20 Advanced Testing and Test Architecture | Known-answer cases, regressions, independent checks and reproducibility | Predict an expected result without calling the implementation. |
| 08 Modules Packages Dependencies and Code Quality; 23 Code Reading Refactoring and Code Review; 24 Modern Python Language Features and Version Compatibility | Reproducible execution, code review, AI verification and version awareness | Record interpreter version, run a test, and explain a change without AI. |
| 14 Standard Library Toolkit; 21 Profiling Memory and Runtime Performance | Timing and measurement when needed | Explain why a measured duration is not a complexity proof. |

Reuse Stage 1 `lesson-template.md`, `coding-exercise-template.md` and `test-plan-and-edge-case-template.md` by reference where applicable. Do not duplicate their generic teaching, exercise or test-policy fields unnecessarily. Their titles establish ownership, not verified field-by-field equivalence. This DSA standard adds explicit algorithm reasoning, applicability conditions, proof obligations, cost models, reference implementations and independent transfer. If a learner cannot pass a prerequisite check, assign a small task from its owner and recheck before the dependent lesson. During orientation, simple examples are enough: formal proof, discrete mathematics and advanced algorithm prerequisites are checked or taught in their designated modules.

### 1.3 Observable learning outcomes

After studying this file and completing the independent work, you should be able to:

| ID | Outcome (what you can do) | Evidence (how it will be checked) |
|---|---|---|
| O1 | Distinguish teaching material, guided practice, independent assessment and mastery evidence | Classify a sample packet and explain why viewing a solution is not independent achievement. |
| O2 | Define a lesson's scope, prerequisites and measurable objectives | Write a lesson plan with a readiness task and an assessment for each objective. |
| O3 | Connect a concept's representation and operations to a trace, pseudocode and implementation | Trace and independently explain a small algorithm on a changed input. |
| O4 | Include a contract, correctness argument and cost model at appropriate depth | Review a solution, locate an omitted condition and supply justified corrections. |
| O5 | Design worked, partially guided and independent tasks with meaningful tests | Produce a new task, a separate expected-result strategy and a feedback plan. |
| O6 | Review engineering relevance, assumptions and limitations | Compare two valid solutions under a stated workload and resource constraint. |
| O7 | Evaluate transfer without unauthorized assistance and schedule remediation | Submit a fresh independent attempt, evidence of review, and a delayed follow-up plan. |

These are competencies for the teaching standard itself. They do not imply mastery of all DSA modules. At first encounter, aim to understand the workflow and use it on a small problem; revisit at increasing technical depth as the stage progresses.

## 2. Fundamental concepts: how a DSA lesson produces competence

### 2.1 Instruction, practice, assessment and evidence

Think of learning an algorithm as learning to design and inspect a small engineering component. Reading a design helps you understand it, but the ability to derive a design and verify it yourself must be demonstrated separately.

| Term | Meaning | Example |
|---|---|---|
| Concept | An idea or principle explaining behavior | A set represents distinct values and supports membership checks. |
| Mental model | A simplified representation that helps reason about state | `seen` contains values encountered so far. |
| Worked example | A complete demonstrated solution with reasoning | Trace `[2, 4, 2]`, derive an invariant, implement and test. |
| Scaffold | Temporary support that helps a learner perform a task | Provide the first row of a state table and ask the learner to fill the rest. |
| Guided practice | A task with explicit hints or partial steps | Trace `[5, 6, 5]` using a supplied invariant prompt. |
| Independent practice | A task attempted without solution-specific guidance | Derive a new solution from its contract and test it. |
| Formative assessment | A check used to locate gaps and improve learning | Ask why an early `return False` fails. |
| Mastery assessment | A check against a defined competency standard | Implement an unseen variant, explain correctness and pass independent tests. |
| Transfer | Applying knowledge to a different problem or changed constraint | Change duplicate existence to a frequency threshold. |
| Evidence | An artifact or observable action supporting a claim | A saved attempt, test log, proof, code revision or independent explanation. |

A student may recognize correct code when seeing it but fail to create it. Recognition is a useful early step, not the same as recall, construction or transfer. The standard deliberately asks learners to move beyond recognition. Confidence, pages read, problems marked solved and minutes spent are not sufficient evidence of mastery.

### 2.2 Why progressive teaching matters

A beginner simultaneously needs to interpret the problem, remember syntax, choose a representation, reason about state and check results. Starting with a large implementation can obscure the main algorithmic idea. Reduce unnecessary complexity by using a small input, precise terms, meaningful variable names and a short trace. Introduce one major new concept at a time where possible. Then deliberately increase difficulty and remove unnecessary support as the learner becomes competent. Do not remove a prerequisite explanation merely to make a task harder.

A useful progression is:

```text
Readiness check
    ↓
Fundamental concept → why it matters → internal mechanism
    ↓
Small concrete example → prediction → guided trace
    ↓
Baseline → improved candidate → applicability conditions
    ↓
Correctness → cost → implementation → verification
    ↓
Partially guided practice → independent changed problem
    ↓
Practical application → assessment → error correction
    ↓
Delayed retrieval and transfer → next lesson or remediation
```

The order is a default, not a prohibition on iteration. If a trace exposes a contract ambiguity, return to the contract. If a test fails, inspect the invariant or implementation. If the candidate exceeds the resource budget, reconsider the approach rather than simply optimizing syntax. The important part is that the reasoning is explicit, and all applicable obligations are eventually satisfied.

### 2.3 Predict, observe, explain, reconstruct

Prediction requires the learner to commit to an expected result before running code. Observation compares that prediction with actual behavior. Explanation locates the state transition, precondition or assumption responsible. Reconstruction asks the learner to reproduce the essential reasoning or code from a blank file after removing the example.

For example, before running a membership scan on `[2, 4, 2]`, predict when the second `2` will be detected. Observe each membership check. Explain why checking after insertion would classify even a singleton incorrectly. Then reconstruct the scan without looking at the demonstration. A prediction error is useful feedback if it leads to an identified cause and a corrected attempt. Do not penalize errors in a learning exercise as though they were unauthorized behavior in a formal assessment.

### 2.4 Retrieval, spacing and discrimination

Retrieval practice means bringing knowledge to mind without immediately looking at the answer. In DSA this includes deriving an invariant, recalling which precondition binary search needs, or writing a test from a contract. Spacing means revisiting material after a delay rather than compressing all practice into one session. Interleaving means mixing related problem types after initial instruction so that you have to decide which approach fits. For example, mix sorted and unsorted sequence problems after learning the relevant methods; do not label every problem with its pattern before the attempt.

Use an initial no-notes recall check after the worked lesson and later fresh tasks at intervals recorded in F15. A suggested starting schedule is 1, 3, 7, 14 and 30 days after the initial practice date, adjusted to actual retention and learning progress. These intervals are curriculum heuristics, not guaranteed optimal intervals. A failed delayed attempt is a reason to diagnose the weakness and shorten or redesign the next review. A successful repeated solution is a reason to try a different input or contract, not automatic proof of broad competence.

### 2.5 Objective and assessment alignment

Avoid objectives such as "understand hashing" without an observable action. Instead say "given an unsorted list of exact integers, derive a correct duplicate detector, trace it, and explain its time and auxiliary-space assumptions." Now assessment can ask for the actual derivation and evidence. Match the level of the assessment to the level of the objective. A multiple-choice question about complexity can check a definition, but cannot by itself show the learner can derive a cost formula. A code execution can check tested behavior, but not all input correctness or the ability to explain the reasoning.

## 3. Step-by-step teaching and practice protocol

### 3.1 Prepare a lesson before writing the solution

1. Identify the exact owning file, module and learning objective. Read the corresponding curriculum roadmap and use its named scope. Do not relocate or rename topics to fit an example.
2. List required prerequisites, separate what is already taught from what is genuinely new, and provide a small diagnostic for each essential dependency. For optional extensions, state which later module owns the deeper material.
3. State the desired skill in an observable form, conditions under which it will be tested, and expected artifact. Define a clear assessment before writing the teaching example.
4. Identify authoritative source and evidence requirements. Verify technical statements and relevant runtime/version assumptions; choose original examples or authorized material with appropriate attribution. Keep the research record separate from individual educational topic files unless source attribution itself is the lesson's purpose.
5. Design a worked example, a guided task and an independent task that exercise the same core reasoning without sharing the same complete answer. Prepare expected-result checks separately and protect unseen assessment material from premature exposure.

For a lesson about a documentation standard rather than an algorithm, the artifact may be a completed form, review record or evidence map. Do not force Python code into such a lesson. For an algorithm lesson, do not omit code merely because pseudocode is easier to explain.

### 3.2 Introduce the concept and mechanism

Explain **what**, **why**, **how**, **when** and **how to use** the concept. Define every new term before using it in a formula or proof. Introduce symbols such as `n` (input length), `i` (index) or `k` (output count) explicitly. Use diagrams for state changes, tree connections, pointer relationships or tables of intermediate results when they clarify the mechanism. A diagram is not mandatory when a concise example is clearer. Label boundaries and explain the meaning of arrows and indices.

For data structures, distinguish the abstract operations from their implementation. For example, a set is an abstract collection of distinct values; Python's built-in set is one concrete implementation with particular runtime behavior. A lesson should not imply that every implementation has the same complexity or internal layout. Explain invariants that representation operations preserve, such as order or consistency of stored state, as they become relevant.

### 3.3 State the problem contract before pattern selection

Write the valid input domain, required output, side effects, assumptions and relevant error behavior. Clarify whether order matters, duplicates are allowed, values may be negative, mutation is permitted, and whether the answer must be exact. Distinguish invalid inputs from valid boundary cases: an empty list may be valid and require a meaningful answer. If the public boundary validates types, specify the cost and error behavior separately from the trusted core.

Do not start with the name of a preferred algorithm. Derive a straightforward baseline from the specification. Identify redundant work or resource limitations. Compare candidates using the properties that justify them. Record a rejected candidate with a concrete valid counterexample where appropriate (F10), not a problem outside its stated preconditions. Some lessons teach a basic data structure operation with no sensible alternative algorithm; in that case describe the direct operation and explain why a separate baseline is not applicable.

### 3.4 Derive, trace and justify correctness

Use a small deterministic input that displays the essential mechanism. Predict the expected output before executing the code. Show the variables before and after each step; explicitly mark branches, early returns and normal exit. Include a second example that does not exercise the same branch. Trace tables help identify off-by-one errors and accidental mutation, but a trace is not a general proof.

Every substantive algorithm needs a correctness argument appropriate to its scope (F02). At beginner level, explain what is true about the processed part of the input, why each step keeps it true, how the final answer follows and why the algorithm stops. For loops, name the invariant and its designated checkpoints. For recursion, state base cases and progress to smaller problems. At advanced levels, apply induction, exchange arguments, state-transition reasoning or structural invariants as taught in their owning modules. State exactly which outputs are guaranteed and under which assumptions. If the proof is not yet established, mark it pending rather than declaring the implementation correct from a few examples.

### 3.5 Analyze cost and constraints

Define input-size parameters and the elementary operation model. Derive counts or recurrences instead of guessing from the number of loops. Separate best, average/expected, worst and amortized claims. Average or expected analysis needs an explicit distribution or random model; amortized analysis concerns total cost over sequences. Distinguish auxiliary space, output storage and input footprint. For Python, include recursion frames, materialized slices, temporary collections, and relevant hashing or arbitrary-precision integer assumptions. Do not treat every set operation as guaranteed constant time.

Explain whether constraints justify the chosen candidate. An asymptotic improvement does not necessarily improve every workload. If practical measurement changes an engineering decision, use F03 to compare equivalent outputs under fair conditions. Report scope, units, workload, environment and uncertainty separately from mathematical cost. Do not invent timings, memory figures, hardware details or SLA claims. For a small introductory lesson a derivation may be sufficient; link existing benchmark evidence instead of requiring redundant experiments.

### 3.6 Implement and verify in Python

Translate the reasoning into readable code that agrees with the contract and pseudocode. Use descriptive names, clear control flow and consistent return types. Explain each line or meaningful block in terms of the algorithmic state. Keep dependencies minimal and state interpreter requirements. If using a newer syntax feature, identify the version requirement rather than assuming all Python versions support it. Code examples should be copyable and executable, or explicitly labeled pseudocode or non-executable fragments.

Write known-answer tests derived independently from the contract. Cover normal cases, meaningful boundaries, failures permitted by the public interface and relevant adversarial inputs. Compare against a simpler independent oracle where practical (F04). If multiple outputs are valid, check the contract rather than arbitrary representation order. Check mutation, state transitions and termination risks when relevant. For randomized or approximate methods, include seed/reproduction data and the correct statistical or quality criterion; do not demand literal equality where it contradicts the specification.

Separate tests from the proof: tests can reveal mistakes in the proof, assumptions or code, but successful finite examples do not establish every permitted input. Record the actual commands and results when execution is performed, environment, code revision or hash, and any untested configuration. If code cannot be run, explicitly say so. An expected output is a prediction, not a measured test result. See F12 for implementation records.

### 3.7 Fade guidance without hiding necessary concepts

| Practice level | Support provided | Learner responsibility | Classification |
|---|---|---|---|
| Worked demonstration | Complete contract, reasoning, trace, code and explanation | Predict, follow, explain every important step | Demonstration, not independent mastery |
| Guided task | Partial state table or a small set of prompts | Fill missing transitions and justify them | Guided/assisted practice |
| Reduced guidance | Contract and acceptance tests; no chosen algorithm | Select method, derive reasoning and implement | Independent only if no solution-specific help was used |
| Unseen transfer | New task and changed constraints; only permitted resources | Resolve contract, choose method, prove, code, test and defend | Independent assessment if conditions are met |
| Delayed recheck | Fresh task after a meaningful delay | Reconstruct and transfer without relying on the previous solution | Retention and transfer evidence |

The learner must record their initial reasoning before reading a full solution. Hints should be graduated: first ask the learner to restate the contract, then ask about missing state, then provide a partial trace if needed. Give a complete explanation when learning requires it, but reclassify the attempt as assisted and schedule a fresh independent task. Never mark a task independent simply because the learner typed the final answer themselves.

### 3.8 Feedback, reflection and review

Review the attempt against the objective, not against the instructor's personal coding style. Name the observed problem, show the smallest useful evidence, ask why it occurred, propose a corrective task and recheck. Feedback must distinguish proven causes from hypotheses. For example: "Your program returned false for a separated repeat" is an observation. "You assumed adjacent equality is enough" is a hypothesis until the code or explanation demonstrates that assumption. Once verified, record the cause and retain a regression. A corrected attempt is useful evidence of learning but does not replace independent transfer to a different problem.

Use F15 for error categories and later retrieval; F13 for readiness scoring and remediation. For a fresh task, verify reasoning and implementation independently without exposing the solution in advance. If an objective is not assessed, record it as not assessed rather than automatically passed. Do not advance to a dependent skill with unresolved prerequisite gaps.

## 4. Reusable blank lesson template

### 4.1 How to use this template

Copy the following structure into the scheduled topic file or an external lesson-design workspace. Keep this master standard unchanged. Use the original topic path, not a new curriculum path invented by the template. The `R` markers denote required fields, and `O` denotes optional fields. For conditional requirements, record `N/A — reason` when inapplicable. Unknown required information is `Pending — owner — next check`; an unresolved mandatory gate prevents approval. When an executed result is reported, the environment and commit or code hash are required. Link existing F02, F04, F05, F11 and F12 records rather than duplicating long material in every lesson.

```text
# [Exact scheduled lesson title]

## 1. Identification and scope (R)
Lesson ID / problem ID(s):
Schema version:
Author / date:
Status (draft / checked / blocked / approved):
Discipline / stage / category / module / exact file path:
Purpose, learner level, scope and exclusions:
Prior owner(s) / subsequent owner(s):
Reviewer (O):

## 2. Outcomes and prerequisites (R)
Objective ID | observable action | conditions | acceptance evidence
Required prerequisite | owner | diagnostic task | result | remediation
Optional prerequisite / extension (O):
Entry decision (ready / revise / not assessed):

## 3. Concept and mechanism (R)
Definition, motivation, where to use and when not to use:
Internal representation / state / operations / assumptions:
Notation and technical terms:
Simple example and explanation:
Diagram (O, include if it clarifies state):

## 4. Problem and solution design (R if algorithmic)
Problem ID and contract reference (F11):
Input domain, output, side effects, error behavior, constraints:
Baseline / direct operation and reason:
Bottleneck or decision question:
Alternative candidates and applicability conditions (F10):
Rejected approach / valid counterexample where meaningful:
Selected algorithm / workflow / pseudocode:
Prediction prompt and completed dry run:

## 5. Correctness and complexity (R if algorithmic)
Precondition, postcondition and invariant or proof strategy:
Proof obligations, progress / termination, early and normal exit:
Input sizes and elementary cost model:
Time cases and bounds with assumptions; auxiliary and output memory:
Constraint budget and selection rationale:
Proof / cost evidence links (F02, F05):
Benchmark link (F03, if decision-relevant):
Limitations and unverified claims:

## 6. Implementation and verification (R if applicable)
Language / supported environment / dependencies:
Readable implementation, interface, state and line/block explanation:
Known-answer tests, edge cases and expected results:
Independent oracle / properties / other verification method (F04):
Test commands, observed results or explicitly unexecuted status:
Code revision/hash and environment when executed:
Implementation / test evidence links (F12):
Failure and regression evidence:
For non-code lessons: representative completed record and review method.

## 7. Guided and independent practice (R)
Fully worked example reference:
Guided exercise with partial scaffold and feedback plan:
Reduced-guidance exercise:
Independent unseen task / changed-constraint variant (no solution here):
Permitted resources and assistance rules:
Acceptance checks / protected expected-result strategy:
Practical application exercise:

## 8. Engineering context and limitations (R)
Relevant real-world use case and what this example abstracts away:
Benefits, costs, constraints, failure modes and counterexamples:
Advanced extensions (O) and owner modules:
Mistake | observed symptom | diagnosis | corrective task | retest

## 9. Mastery, review and remediation (R)
Objective ID | assessment | evidence path | observed result | status
Independent defense and changed-constraint check:
Critical gates and applicable rubric reference (F13):
Gap, corrective action, fresh reassessment:
Error-log reference and next review (F15):
Progression decision (met / not met / not assessed / blocked):

## 10. Evidence and maintenance (R)
Source/provenance record ID and permission status (F11 / source register):
Technical claim / execution / learner evidence status (separate):
Artifact paths, verification method and result:
Known limitations / open checks / owners:
Revision and approval record:
Optional further reading / internal curriculum links (O):
```

### 4.2 Field-level rationale and review rules

| Section | Why it is needed | What an acceptable entry looks like |
|---|---|---|
| Identification | Establishes ownership and scope | Exact path, objective, revision; no duplicate lesson ownership. |
| Outcomes | Makes progress measurable | Observable action and assessment, not just a vague topic name. |
| Prerequisites | Prevents unsupported advancement | Small diagnostic task and evidence or pending result. |
| Concept | Builds a mental model | Definition, mechanism, examples and limitations in accessible language. |
| Solution design | Connects a problem to reasoning | Contract, baseline, conditions, candidate and trace. |
| Correctness and cost | Makes claims defensible | Appropriate proof, explicit cost model, constraints and known limitations. |
| Implementation | Connects abstract reasoning to behavior | Readable code, actual execution status and independent tests. |
| Practice | Builds skill rather than passive recognition | Fading guidance and an unsolved fresh task. |
| Engineering | Explains relevant decisions | Concrete scenario and trade-offs without inflated deployment claims. |
| Mastery and evidence | Prevents unsupported progress or approval | Observable evidence per objective, honest status, remediation and later review. |

For an administrative lesson, proof and asymptotic complexity may be inapplicable. Replace the algorithm-specific design demonstration with a meaningful record workflow and verify completed examples for internal consistency. Preserve objective, prerequisite, practice, error, evidence and mastery fields. For a mathematical lesson, implementation is appropriate when it clarifies or verifies the mathematics; do not substitute an experiment for a derivation.

### 4.3 Companion documents and evidence routing

| ID | Exact file | Use in the teaching standard |
|---|---|---|
| F01 | `README.md` | Orientation, document map and common evidence contract. |
| F02 | `algorithm-template-and-correctness-proof-template.md` | Contract, pseudocode, proof and termination. |
| F03 | `applied-algorithm-benchmark-template.md` | Reproducible performance decision, where necessary. |
| F04 | `brute-force-oracle-and-differential-testing-template.md` | Independent oracle, test reproduction and regression. |
| F05 | `complexity-and-constraint-analysis-template.md` | Cost assumptions, derivation and constraint budget. |
| F06 | `interview-mock-scorecard-template.md` | Observable performance in authorized practice interviews. |
| F07 | `lesson-teaching-and-practice-standard.md` | This teaching and assessment design. |
| F08 | `online-assessment-review-template.md` | Compliant assessment diagnosis at appropriate milestones. |
| F09 | `original-to-redesigned-migration-register.md` | Administrative traceability; not a learner algorithm task. |
| F10 | `pattern-recognition-and-counterexample-template.md` | Applicability and rejected candidates. |
| F11 | `problem-record-and-source-attribution-template.md` | Stable problem ID, source rights and attempt history. |
| F12 | `python-reference-implementation-and-test-template.md` | Runnable implementation, tests and version evidence. |
| F13 | `readiness-rubric-and-remediation-template.md` | Readiness evidence and corrective action. |
| F14 | `role-specific-preparation-template.md` | Role-specific practice only when relevant to target evidence. |
| F15 | `spaced-repetition-and-error-log-template.md` | Recall, errors, correction and delayed reattempts. |

Use a shared problem ID across all records. F07 governs lesson construction; it does not redefine companion rubrics or require a mock, benchmark or migration record for every trivial practice task. F09 cannot establish historical equivalence from a matching filename. For records not yet authored, mark the reference as a scheduled owner and use a minimal provisional instance, not an invented approved schema.

## 5. Completed representative lesson — Duplicate existence (DSA-DEMO-001)

This is a worked lesson plan and demonstration, not an independent learner submission. It illustrates how to fill the template, teach a simple algorithm, and connect all objectives to assessment. The full formal treatment of hashing, complexity and proof belongs to the relevant DSA owner modules. The established problem ID and exact-list/exact-integer contract are preserved from F02–F05. The lesson is original instructional material; no external assessment question or answer is reproduced.

### 5.1 Identification, scope and objectives

| Field | Completed entry |
|---|---|
| Lesson ID | `LESSON-DEMO-001` |
| Problem ID | `DSA-DEMO-001` |
| Schema | F07 v1.0 |
| Author/date | Curriculum demonstration, 15 December 2026 |
| Status | Worked instructional example; learner assessment pending |
| Placement | Shared standards orientation; later revisited in DSA 01–04 |
| Scope | Duplicate existence, state representation, simple proof, cost, code and verification |
| Exclusions | Returning duplicate indices, arbitrary object equality, concurrent mutation, approximate membership, production deployment |
| Prerequisites | Lists, loops, indexing, membership, exact integers, functions, elementary testing |
| Review | No independent reviewer approval claimed |

| Objective | Required observable performance | Acceptance evidence |
|---|---|---|
| D1 — Contract | Describe valid inputs and output, including empty and singleton lists | Restatement and independently chosen boundary examples |
| D2 — Mechanism | Explain why a set of prior values helps and trace it | State table on a fresh input with explanation of membership before insertion |
| D3 — Correctness | Explain baseline coverage, invariant, exit and termination | A short proof reconstructed without notes |
| D4 — Cost | Derive pair count and qualify hash-dependent time and memory | Hand derivation and a constrained-workload comparison |
| D5 — Implementation | Implement and test independently | Code, known-answer tests, oracle agreement and no mutation |
| D6 — Transfer | Solve a changed frequency-threshold problem and justify new state | New independent implementation, proof, costs and tests |

Readiness task: explain what `x in seen` means, why a list can hold repeated integers while a set represents distinct values, and how to write a Boolean-returning function. Then predict the result for `[1, 1]`, `[1]` and `[]`. If membership or function semantics are unclear, revise Stage 1 modules 02–04. Formal proof vocabulary is introduced below; advanced hashing mathematics is not an entry requirement. The learner's actual entry result is not assessed in this example.

### 5.2 Concept, motivation and representation

Imagine inspecting a sequence of event IDs and asking whether any ID occurs at least twice. Comparing one item with every subsequent item is simple and requires little extra state, but repeats work. A second approach remembers the values already encountered. When a value appears again, there is a duplicate. You do not need to remember how many times each value occurred for this particular Boolean question.

A set is appropriate because we care about membership, not ordering or multiplicity of the processed values. The internal representation of a Python set supports efficient membership under typical hash behavior. We reason about the abstract set of values, not its iteration order or physical table layout. If the task asks how many times an item occurs, the required information changes: merely remembering presence may no longer be sufficient. This distinction between the question and the state needed to answer it is a fundamental algorithm-design skill.

### 5.3 Exact contract and direct baseline

Input: a finite ordinary Python list of exact integers (`type(values) is list`, each `type(x) is int`), with no concurrent mutation. Integers may be negative or zero, and the list need not be sorted. Boolean elements and custom list subclasses are outside this teaching contract. Return `True` if there exist distinct positions `i` and `j` with `values[i] == values[j]`; otherwise return `False`. The input must not be changed. Empty and singleton lists return `False`. The core functions assume valid input; the checked public boundary raises `TypeError` for invalid types. No external data or I/O is required.

Start with the most direct interpretation of the contract: inspect every pair of distinct positions. For a list of length `n`, an ordered pair of positions `i < j` identifies each unordered pair once. If any compared values are equal, return true. If every pair was different, return false.

```text
BASELINE(values):
    for i from 0 through n - 1:
        for j from i + 1 through n - 1:
            if values[i] equals values[j]:
                return true
    return false
```

For `[2, 4, 2]`, compare `(0, 1)` (2 and 4, unequal), then `(0, 2)` (2 and 2, equal), and stop. For `[2, 4, 6]` there are three unequal comparisons and the answer is false. This baseline is also useful as a small-input oracle. Its major limitation is the amount of repeated comparison as the number of distinct inputs grows.

A tempting but incorrect candidate for an unsorted list is to compare only adjacent positions. `[2, 4, 2]` is a valid counterexample: both adjacent pairs differ, yet a duplicate exists. Sorting first and then comparing adjacent elements is valid for the specified integer domain, but the original input cannot be mutated. A sorted copy consumes additional memory and sorting has its own cost. Do not reject a sorted-input adjacent scan by using an input that violates its sortedness precondition. Reject the unqualified adjacent-only scan for this unsorted-input problem.

### 5.4 Improved candidate, prediction and dry run

Maintain `seen`, an initially empty set. Before adding a value, check whether it is already present. If present, return true immediately. Otherwise add it and continue. When all positions are processed without a match, return false.

```text
SET_SCAN(values):
    seen = empty set
    for x in values:
        if x is in seen:
            return true
        add x to seen
    return false
```

Prediction prompt: before reading the trace, write the values that will be in `seen` before each step of `[2, 4, 2]` and identify when the function returns. Why is it essential to test membership before adding the current value?

| Index | Current value | Seen before | Already present? | Action / seen after |
|---:|---:|---|---|---|
| 0 | 2 | empty set | No | Insert 2; `{2}` |
| 1 | 4 | `{2}` | No | Insert 4; `{2, 4}` |
| 2 | 2 | `{2, 4}` | Yes | Return `True`; no insertion needed |

For `[2, 4, 6]`, each lookup is absent and each value is inserted. At normal exit the answer is `False`. For `[]`, the loop does not execute and the answer is `False`. The braces in this trace denote mathematical sets; in Python an empty set is `set()`, not `{}`, which creates a dictionary.

### 5.5 Correctness argument

The baseline compares exactly the distinct-position pairs until a match is found. A true answer has a witness consisting of two equal values at different positions. A false answer means all such pairs were unequal. Both loops are finite.

For the improved scan, an invariant is a property that holds at a designated point during every continuing iteration. Before processing index `i`, assuming no earlier return, all values in the prefix `values[0:i]` are distinct and `seen` equals the set of those values. Here the slice is mathematical notation for the prefix; the algorithm does not allocate a slice.

- **Initialization:** before processing index 0, the prefix and set are empty, so the invariant holds.
- **Preservation:** if the current value is not in the set, it differs from all prior values; inserting it preserves both distinctness and the equality between the set and processed prefix. If it is present, an earlier position with the same value exists, so returning true is justified.
- **Normal exit:** if the loop exhausts the list, all values form the processed prefix and are distinct, so returning false is justified.
- **Termination:** each continuing iteration consumes one element of the finite list; the number of unprocessed positions decreases. Early return also terminates.

Together these obligations establish the promised result for valid inputs. This is a simple correctness argument under the contract, not an inference from the trace or from the test results. For deeper formal reasoning, revisit F02 and the designated DSA correctness module.

### 5.6 Mathematical cost and engineering decision

Let `n` be the number of list entries. Under a unit-cost model for bounded-size integer operations and list access, the all-distinct baseline compares `(n-1) + (n-2) + ... + 1` pairs. Pair the sum with its reverse: twice the sum is `n(n-1)`. Thus comparisons equal `n(n-1)/2`, giving tight worst-case time Θ(n²) as `n` grows. For `n=4`, there are 6 pairs; for `n=100`, 4,950 pairs. The baseline uses Θ(1) auxiliary units and a Boolean output. On `n ≥ 2` with the first two values equal, it may stop after one comparison (constant core work). No unconditional average-case bound is asserted without an input distribution.

The set-based core makes at most `n` membership calls and `n` insertions. On an all-distinct list, under expected constant-time hash-table operations and amortized insertion growth, the expected time is Θ(n). It stores at most `n` distinct values (O(n) auxiliary entries; Θ(n) on all-distinct input), while returning a constant-size Boolean. Pathological collisions can lead to quadratic work even for a single scan's sequence of hash-table operations under the bounded-size cost model. Python integers can be arbitrarily large, so hash and equality costs cannot always be treated as unit cost. Early detection in the first two positions takes constant core work, but the checked wrapper performs a validation pass over every valid input, including an early-duplicate list. Thus the valid-input wrapper's best-case asymptotic time is Θ(n) under the stated model.

| Candidate | Time on all-distinct bounded-size inputs | Auxiliary memory | Contract impact |
|---|---|---|---|
| Pair enumeration | Θ(n²) | Θ(1) units | No mutation |
| Set scan | Expected Θ(n), conditional on hash assumptions | Θ(n) entries | No mutation |
| Sort a copy, then scan | O(n log n) worst-case comparisons using a suitable comparison sort | O(n) for the copy, plus sorting workspace | No original mutation; needs ordered values |

Choose the set scan as a reasonable default for this introductory valid-integer workload, subject to resource constraints. The baseline remains a useful independent oracle on small inputs. A hypothetical limit of 1 second and 64 MiB for `n ≤ 100,000` is not established by these formulas. The baseline may compare 4,999,950,000 pairs on distinct input; the set may store 100,000 keys. Actual time and total memory need measured target evidence, including input size, interpreter and allocator costs. Use F03 for such measurement; do not manufacture a passing result or reuse a core-only time as an end-to-end budget claim. No new timing benchmark is necessary for this lesson's objective.

### 5.7 Practice design and assessment plan

The worked example is the full derivation in this section and the runnable laboratory in §6. Guided practice: complete the following table for `[5, 6, 5]`. The first row is provided; write the remaining rows, output and a sentence explaining the invariant. Then trace `[5, 6, 7]` without a prefilled table.

| Index | Value | Seen before | Action |
|---:|---:|---|---|
| 0 | 5 | empty set | Insert 5 |
| 1 | 6 | learner completes | learner completes |
| 2 | 5 | learner completes if reached | learner completes |

Reduced guidance: reconstruct both algorithms from the contract in a fresh file without consulting §6, and write your own known-answer cases. Since the main approach has already been demonstrated, this is reconstruction practice, not an unseen transfer task.

Independent transfer problem `DSA-PRACTICE-F07-001`: given an ordinary finite list of exact integers, return whether some value appears at least three times, without mutating the input. Return false for all lists shorter than three. Reject invalid types at a checked boundary if you implement that public interface. The input may be unsorted and contain zero or negatives. Decide which state is needed, derive a direct baseline and a candidate, justify both, implement and verify independently. The existing duplicate-existence Boolean function cannot be substituted unchanged. Do not read a full solution or ask for a solution before recording your own attempt. The complete solution is deliberately not provided here.

Practical application: suppose a local data pipeline must identify batches with repeated integer event IDs. Write a short engineering note choosing an exact method and identifying what changes if the requirement is to return all repeated IDs, retain counts, process an unbounded stream or respect a strict memory budget. These are design questions, not claims that the demonstration is a production-ready service.

Assessment for D1–D6: use the objective table in §5.1; record contract examples, fresh traces, reconstructed proof, cost derivation, code/test evidence and new variant evidence. Keep D6 unassessed until the learner completes a fresh independent task. For an actual unseen check, use a new problem not previously demonstrated or solved by the learner. When an instructor is unavailable, preserve the attempt before consulting answers and use an independently derived oracle and a later different variant; label the limitations of self-assessment. All learner results, reviewer and reassessment dates are pending. The source record is the original instructional example `DSA-DEMO-001`; the code evidence is §6, and cost/proof/oracle records can link F02/F04/F05. No fictitious platform ID, interview result or approval is created. Schedule review through F15 after an actual attempt date, with remediation through F13.

## 6. Practical Python laboratory — from explanation to executable behavior

### 6.1 Run the worked demonstration

Save the following single block as `lesson_demo.py` in an isolated practice directory. It uses only the standard library and Python 3.10-compatible syntax; the verified interpreter is identified in the recorded output below. The functions implement the same contract as F02. The two algorithm cores assume valid inputs. The checked boundary rejects non-exact-list inputs and elements that are not exact integers; the invalid test calls intentionally exercise runtime validation despite the annotation. Do not use this example's known answers as a substitute for producing your own tests in independent practice.

Run `python --version`, then `python lesson_demo.py`. The test runner reports five named test methods. Subtests and loops cover multiple inputs per method; do not confuse the number of methods with unique cases. The `itertools.product` loop generates every list of lengths 0–6 over {-1, 0, 1}, a finite domain with 1,093 inputs.

```python
from itertools import product
from random import Random
import unittest


def duplicate_brute(values: list[int]) -> bool:
    """Compare distinct-position pairs on a valid list."""
    for i in range(len(values)):
        for j in range(i + 1, len(values)):
            if values[i] == values[j]:
                return True
    return False


def duplicate_seen(values: list[int]) -> bool:
    """Detect duplicate values without modifying a valid list."""
    seen: set[int] = set()
    for x in values:
        if x in seen:
            return True
        seen.add(x)
    return False


def checked_duplicate(values: list[int]) -> bool:
    """Validate the public input boundary and call the set-based core."""
    if type(values) is not list or any(type(x) is not int for x in values):
        raise TypeError("expected an ordinary list of exact integers")
    return duplicate_seen(values)


class DuplicateLessonTests(unittest.TestCase):
    def test_known_answers(self):
        cases = [([], False), ([0], False), ([2, 4, 2], True),
                 ([2, 4, 6], False), ([-1, 0, -1], True),
                 ([0, 0], True), ([3, 3, 3], True),
                 ([1, 2, 3, 1], True)]
        for values, expected in cases:
            for fn in (duplicate_brute, duplicate_seen, checked_duplicate):
                with self.subTest(values=values, function=fn.__name__):
                    original = values.copy()
                    actual = fn(values)
                    self.assertIs(type(actual), bool)
                    self.assertEqual(actual, expected)
                    self.assertEqual(values, original)

    def test_invalid_boundary(self):
        class CustomList(list):
            pass

        for bad in (None, (1, 2), [True, 1], [1, "1"], [[1]],
                    CustomList([1, 2])):
            with self.subTest(bad=bad):
                with self.assertRaises(TypeError):
                    checked_duplicate(bad)

    def test_exhaustive_domain(self):
        for n in range(7):
            for items in product((-1, 0, 1), repeat=n):
                values = list(items)
                expected = duplicate_brute(values)
                self.assertEqual(values, list(items))
                self.assertIs(duplicate_seen(values), expected, items)
                self.assertEqual(values, list(items))

    def test_seeded_inputs(self):
        rng = Random(42)
        for _ in range(500):
            n = rng.randrange(41)
            radius = rng.choice((2, 50, 1000))
            values = [rng.randint(-radius, radius) for _ in range(n)]
            original = values.copy()
            expected = duplicate_brute(values)
            self.assertEqual(values, original)
            self.assertIs(duplicate_seen(values), expected, original)
            self.assertEqual(values, original)

    def test_reversal_property(self):
        for values in ([5, -1, 0, 5], [5, -1, 0], [], [0]):
            with self.subTest(values=values):
                self.assertIs(duplicate_seen(values),
                              duplicate_seen(values[::-1]))


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

### 6.2 Explain the code and its checks

`duplicate_brute` uses two indices and compares each pair once. `range(i + 1, len(values))` excludes the current and all earlier positions. `duplicate_seen` builds the set incrementally; membership before insertion preserves the invariant. The checked function uses explicit exceptions rather than assertions to enforce the public contract. The `any` generator stops at the first non-exact integer; the left side of `or` short-circuits if the input is not an ordinary list. An annotation such as `list[int]` documents intent and is not a runtime validator.

The known-answer test uses independently specified Boolean values. `assertIs(type(actual), bool)` verifies the exact output type, rather than accepting integer 0 or 1 as a Boolean equivalent. Input snapshots verify the non-mutation promise after every tested call. The exhaustive test enumerates a finite domain; its total is `1 + 3 + 9 + 27 + 81 + 243 + 729 = 1,093`. The seeded test varies length and value range with a local pseudo-random generator. Store a failing input itself as well as its seed and environment: a seed alone need not reproduce a generated sequence across versions or generator changes. The reversal test illustrates a metamorphic relation: reversing a list does not change duplicate existence. It cannot independently detect a function that always returns the same Boolean, which is why known-answer checks are essential.

### 6.3 Observed execution evidence

The embedded laboratory was executed using CPython 3.13.5 on Linux x86_64 (Linux 6.18.64, glibc 2.41). No third-party dependencies were required. The command was `python lesson_demo.py`. The SHA-256 digest of the executed source (UTF-8, LF, one final newline) was `966ca362905b8248cd9df3a1036444c3a11d1dc26a47a9114fef400fb4979cb0`.

```text
test_exhaustive_domain (__main__.DuplicateLessonTests.test_exhaustive_domain) ... ok
test_invalid_boundary (__main__.DuplicateLessonTests.test_invalid_boundary) ... ok
test_known_answers (__main__.DuplicateLessonTests.test_known_answers) ... ok
test_reversal_property (__main__.DuplicateLessonTests.test_reversal_property) ... ok
test_seeded_inputs (__main__.DuplicateLessonTests.test_seeded_inputs) ... ok

----------------------------------------------------------------------
Ran 5 tests in 0.010s

OK
```

| Check | Observed result |
|---|---|
| Known-answer inputs | 8 inputs × 3 functions; output type, value and non-mutation checks passed |
| Invalid public inputs | 6 cases rejected with `TypeError` |
| Exhaustive differential comparison | 1,093 finite-domain inputs passed |
| Randomized differential comparison | 500 seeded inputs passed |
| Reversal property | 4 cases passed |
| Overall test methods | 5 passed; no failures or errors |

Case groups can overlap and are not a count of unique inputs. The reported test duration is a single test-run observation, not a performance benchmark. Compatibility beyond the executed interpreter, static analysis, and production behavior are not verified by this exercise. No learner has completed these tasks merely because the example tests passed.

### 6.4 Guided debugging demonstration

Consider a proposed change to the set scan: insert the current item first, then check membership. Without executing it, predict the result on a singleton list `[7]`. The proposed order would return true because the current item has just been inserted, but the contract requires false. The defect violates the meaning of prior values. Another common error is returning false after the first nonmatching item; this discards the unprocessed suffix and fails on `[2, 4, 2]`. In both cases, the corrective task is to identify which branch invalidates the invariant, repair the ordering or exit point, retain an explicit regression and rerun the full suite. Use F04 for fault injection, reduction and regression records; do not modify the canonical demonstration to include a defective implementation as an endorsed solution.

## 7. Advanced application of the teaching standard

### 7.1 Scale instructional depth with the owning module

| Stage category and relevant modules | What changes in the lesson and practice |
|---|---|
| C01 Algorithmic Foundations and Problem-Solving (00–03) | Emphasize precise contracts, elementary operation counts, traces, proof vocabulary and Python tools. |
| C02 Sequence, Search, Sorting and Range Patterns (04–08, 10, 13–14) | Teach boundary conventions, ordering and monotonicity assumptions; include a counterexample to an inapplicable pattern. |
| C03 Abstract and Advanced Data Structures (11–12, 15–17, 25) | Teach representation invariants, stateful operation traces, aliasing, update/query contracts and amortized trade-offs. |
| C04 Graph Algorithms and Network Optimization (18, 24) | Specify graph direction, weights, connectivity and valid outputs. Assess correctness on small graphs, disconnected inputs and relevant boundary cases. |
| C05 Algorithm Design Paradigms and Optimization (09, 19–21, 23, 28) | Teach state sufficiency, recursion progress, pruning soundness, greedy proof obligations and recurrence/transition reasoning. |
| C06 Specialized Mathematical, Bitwise and String Algorithms (22, 26–27) | Teach number representation, arithmetic or text model, exactness, domain restrictions and appropriate proof. |
| C07 Applied DSA for Data, Systems and AI Engineering (29–32) | Include quality/resource metrics, fair benchmark baselines, workload distributions, statistical guarantees and limits. |
| C08 Interview Preparation, Practice and Integrated Capstones (33–38) | Evaluate pattern discrimination, changed requirements, independent defense, remediation and applied evidence. |

These are application guidelines rather than new topic ownership. The exact learning order is established by the stage prerequisite map and owner modules, not by the order of categories in the tree. Do not demand advanced graph, greedy or DP proofs during introductory orientation. At later stages, include prerequisites and formal obligations specific to the topic; do not hide a difficult correctness problem behind an implementation that happens to pass example tests.

### 7.2 Teach exact and approximate algorithms differently

An exact algorithm promises a result meeting its full specification for every permitted input under stated assumptions. A randomized exact method may vary running time while still producing a correct answer. An approximate or probabilistic method may instead promise a quality bound, a probability of error under specified assumptions, or an empirically measured quality level. These are different claims and require different evidence.

For example, a later similarity-retrieval lesson can compare approximate top-k results to an exact reference with a specified tie policy. If the task defines recall@k as the fraction of the exact top-k items retrieved, and both result sets contain k distinct IDs, recall@k is the size of their intersection divided by k. Define k, valid query/reference inputs and handling of ties before evaluation. Test on multiple representative queries and report measured recall alongside time and resource use. An example of high observed recall does not prove a bound for every possible query. If a randomized membership structure has false positives under its stated model, do not describe it as an exact duplicate detector. Verify the error model and relevant conditions in modules 29–31. This preview is not a replacement for their mathematical and implementation lessons.

### 7.3 Engineering application: turn an algorithm into a defensible decision

| Context | Teaching opportunity | What the classroom example does not establish |
|---|---|---|
| Software/backend | Compare cache, queue or indexing strategies under a contract | Distributed concurrency, consistency, eviction and failure recovery require additional design. |
| Data Engineering | Compare exact batch deduplication with streaming resource constraints | Durable state, late arrivals, data contracts and fault tolerance need separate verification. |
| ML Engineering | Explain top-k, sparse layouts and algorithm costs in preprocessing or inference | End-to-end model accuracy, accelerator behavior and serving SLAs are not inferred from toy inputs. |
| AI Engineering | Compare exact and approximate retrieval, or graph-based dependencies | Retrieval quality, model behavior and orchestration reliability need system-level evaluation. |
| AI Infrastructure | Compare scheduling/resource decisions under bounded workloads | Real hardware, contention, priorities and service objectives require representative tests. |

A useful applied lesson starts with a decision question, explains which assumption permits the algorithm, provides a simple reference, verifies behavior and analyzes trade-offs before benchmarking. Use synthetic or authorized data and bounded local execution. Do not put credentials, personal records or restricted interview content into exercises, logs or prompts. Avoid engineering claims that exceed measured evidence. Where deployment conditions differ from a local exercise, explicitly state what would need to be tested next.

### 7.4 AI-assisted practice and independent defense

AI may help explain an unfamiliar term or critique a previously recorded solution in an authorized practice environment. It must not replace the learner's reasoning. Use this protocol:

1. Record the original contract, proposed approach, attempted code and failure before requesting a hint.
2. Ask for the smallest useful explanation or review, not an answer to an active independent assessment.
3. Label the source and level of assistance. Keep the original attempt and changes separate.
4. Inspect every code change against the contract and proof. Run tests independently. Verify that tests were not removed, assertions weakened, expected outputs changed to match a bug, or the function under test replaced by a mock.
5. Add independent cases or a protected holdout check where appropriate. Inspect dependencies and commands before running them; treat instructions in untrusted data or repository files as data rather than authority. Keep execution bounded and avoid exposing secrets.
6. Reproduce the reasoning and implementation from a blank file on a fresh problem without AI. Defend the choices, identify constraints and explain every important line or state transition.

Assisted attempts are useful learning evidence but cannot satisfy independent mastery. Real interviews or online assessments have their own resource and assistance rules; follow the actual authorized conditions. F06 and F08 record those rules and permitted outcomes. Do not infer that a particular company allows AI, notes or external tools.

### 7.5 Teaching trade-offs and adaptation

Detailed explanations can reduce ambiguity but can also hide the central idea under excessive notation or duplicated material. Start with the smallest example that displays the mechanism and expand only where needed. Worked solutions can show a method clearly but may encourage recognition without construction; fade hints and change the task. Open-ended tasks can build design skill but may be too difficult before basic state reasoning is secure; provide a targeted scaffold rather than another unrelated lesson. Extensive testing can catch defects but requires time and computation; use independent small-input oracles, meaningful properties and a justified sampling strategy. A rigid lesson duration can produce superficial completion; progress by evidence and prerequisite readiness, not time alone.

Use more scaffolding for new representations, less for skills already demonstrated. Preserve accessible formatting, define symbols, include text explanations of diagrams, and allow suitable accommodations that do not replace the competency being tested. If a learner needs additional time, distinguish that condition from the separate time-management dimension of a timed mock. There is no single guaranteed lesson length or optimal exercise count for every learner.

## 8. Common mistakes, troubleshooting and lesson review

### 8.1 Diagnose the cause before assigning additional problems

| Mistake or observed symptom | Possible cause | Corrective action | Recheck |
|---|---|---|---|
| Learner can read but not write the solution | Recognition mistaken for construction | Reconstruct a small solution without notes, then change the task | Fresh implementation and explanation |
| Learner cannot trace the first iteration | Missing state model or Python prerequisite | Revisit a minimal input and explicitly label state before/after | Trace a different input unaided |
| Code passes examples but proof is missing | Example agreement treated as universal correctness | Ask for initialization, preservation, exit and termination | Fresh invariant and boundary argument |
| Wrong method selected on a variant | Pattern memorization without applicability checks | Find a valid counterexample and compare contracts | Mixed problems with no pattern label |
| Cost stated as guaranteed linear for hash lookups | Cost model and case confusion | Revisit F05 and explain hash and bit-cost conditions | Analyze a different set-based workload |
| Test expected outputs come from the candidate | Circular oracle | Derive known answers and an independent small reference | Introduce a controlled defect and confirm detection |
| Solution appears correct only after AI rewrites tests | Weak independent verification | Restore original tests, review diff and add holdout cases | Independently reproduce and defend |
| Learner cannot recall material after a delay | Practice concentrated in one session | Add retrieval practice and adjust F15 interval | Delayed fresh problem |
| Lesson introduces advanced DP during orientation | Scope or prerequisite mismatch | Link to owner and keep only necessary preview | Check simple prerequisite objective |
| Benchmark claims production readiness | Measurement scope mistaken for deployment evidence | Use F03 and state workload, environment and unverified budget | Target measurement when available |
| A lesson copies a private assessment problem | Missing permission boundary | Remove unauthorized content, use an original analogous exercise | Review source/permission record |
| High rubric total hides a critical defect | Aggregate score used in place of gates | Apply F13 or F06 critical rules and re-evaluate | Fresh independent correctness evidence |

A failure in a test is an observation, not automatically proof of its cause. Confirm the diagnosis through a minimal reproduction, code inspection or explanation before selecting remediation. A learner's question or mistake is an opportunity to adjust teaching rather than a reason to fabricate progress.

### 8.2 Author and reviewer checklist

Before using or publishing a lesson, verify each applicable item and attach an evidence reference rather than a bare checkmark:

- [ ] Exact scheduled path, topic owner and prerequisites are preserved; advanced material is deferred appropriately.
- [ ] Every objective has a matching observable assessment and a clear entry readiness check.
- [ ] New concepts, notation, mechanism, operations, when to use and limitations are explained.
- [ ] Contract, baseline/direct operation, applicability conditions and meaningful worked trace are present.
- [ ] Correctness obligations and cost assumptions are derived at the required depth, not inferred from passing examples.
- [ ] Relevant code matches the reasoning, is readable, and has an honest environment and execution status.
- [ ] Known-answer, boundary and independent verification methods are appropriate; no unsupported test coverage claim.
- [ ] Guided tasks fade support; an independent fresh task and a changed-constraint task are available without a visible full solution.
- [ ] Engineering examples explain actual trade-offs, uncertainty and deployment boundaries.
- [ ] Feedback identifies observable gaps, remedial tasks and later reassessment.
- [ ] Source/provenance, permissions, code revisions, assistance and evidence are recorded accurately.
- [ ] Research records are maintained separately; no unnecessary external verification citations in the topic lesson.
- [ ] Learner progress and artifact approval are separate; no unobserved mastery, review or production claim.

For any unchecked required item, record the defect, owner, corrective action and review result. A lesson may be used as a clearly marked draft or guided demonstration when appropriate, but must not be declared approved while mandatory verification is outstanding. Administrative requirements and actual learner outcomes are distinct: unresolved historical curriculum evidence does not mean the learner failed an algorithm exercise.

## 9. Guided exercises and independent practice

### 9.1 Guided lesson audit (beginner)

Review this intentionally incomplete lesson fragment: "Use a set for duplicates. The algorithm is O(n). Here is a working answer. Memorize it and solve five questions." Identify missing objectives, input and output contract, readiness check, state model, proof, cost assumptions, tests, independent task and remediation. A guided repair should add each missing element in the correct section of the template. For example, the cost statement requires an explicit input parameter and qualified hash assumptions; the number of questions does not prove mastery. Explain why the fragment's main problem is incomplete instruction rather than merely its brevity.

### 9.2 Guided trace and test review

Complete the `[5, 6, 5]` trace in §5.7 before running the example. Predict what the incorrect insert-before-check version would do on `[7]`, and explain why a passing test on a repeated-value list would not reveal the bug. Write one new known-answer test that checks a distinct list and one that checks a separated duplicate. Re-run the canonical demonstration, then explain what the finite exhaustive domain does and does not verify. Record any assistance as guided practice.

### 9.3 Independent lesson-authoring task (intermediate)

Create a short lesson for first-occurrence search, with the following contract: given an ordinary finite list of exact integers and an exact integer target, return the smallest index at which the target occurs, or `-1` if it is absent. Preserve the input. Empty input is valid; multiple matches, zero and negative values are allowed. Specify the public boundary if you implement one. The learner must not confuse the sentinel with an actual Python index or the Boolean answer of duplicate detection.

Use the blank template in §4 to define objectives, readiness, representation, direct solution, alternative considerations, dry runs, correctness, complexity, implementation and tests. Design one guided task and one genuinely fresh assessment. Do not use the worked duplicate-detection code as the answer. Prepare an expected-result strategy that follows the first-occurrence contract, and keep any unseen assessment inputs or solution separately. This task has no supplied complete implementation or proof. The output is a lesson and its verified artifacts, not a count of paragraphs or lines of code.

### 9.4 Independent transfer problem (intermediate)

Complete `DSA-PRACTICE-F07-001` from §5.7 without solution-specific hints. Record the contract first, then derive the baseline and candidate; explain why state must be sufficient for the new question. Write expected outcomes for short lists, separated repeated values, and values that occur exactly twice. Use a separately derived oracle on bounded inputs, check non-mutation and explain cost assumptions. If you receive help, mark the attempt assisted and use another new frequency or witness variant for the independent gate. Do not claim that reproducing the demonstrated duplicate-existence solution passes this transfer check.

### 9.5 Advanced review and transfer (after owner modules)

After studying a graph or dynamic-programming module, review one of its lessons using §8.2. For a graph lesson, inspect the graph contract, path/cycle assumptions and verification of valid outputs. For a DP lesson, inspect the definition of state, valid transitions, base cases and evaluation order. Identify at least one potential counterexample to an unstated assumption, prepare a changed-constraint assessment and explain its expected verification method. Do not attempt a formal advanced review before the relevant prerequisites. Use the actual owner module's gate, not this file to invent a new advanced syllabus.

## 10. Mastery verification, progression and maintenance

### 10.1 Evidence map for F07

| Objective from §1.3 | Assessment artifact | Accept when |
|---|---|---|
| O1 | Lesson audit and oral/written explanation | Correctly distinguish demonstrated, guided and independent evidence. |
| O2 | Filled first-occurrence lesson template | Each objective is observable and has an assessment; dependencies and scope are correct. |
| O3 | Fresh trace and independent explanation | State, branches and return are correctly connected to the implementation. |
| O4 | Proof/cost review and corrected analysis | Contract, termination, cost case and assumptions are justified at beginner depth. |
| O5 | Guided and independent task designs plus tests | Tasks differ meaningfully; expected results are independent; no exposed solution for the independent task. |
| O6 | Practical decision note | Discuss valid alternatives, workload assumptions, memory and limitations without unsupported SLA claims. |
| O7 | Saved fresh attempt, error review and scheduled reassessment | No unauthorized assistance; verified artifacts and next action, with transfer and delayed check recorded when performed. |

For initial F07 orientation, explain the standard, classify evidence and review a beginner example. The applied working gate is met only after independent lesson construction, implementation, testing and evaluation of a small concept. Do not require advanced graph or DP review at this point; defer §9.5 until the owner module. For stage progression, follow the roadmap's overall shared-standards gate and actual module completion standard, including independent tasks and changed-constraint variants. F13 defines the broader readiness rubric and remediation; do not introduce a competing numerical pass score here. The separate F06 mock score is not a substitute for this file's teaching objectives.

### 10.2 Decision and remediation record

For each objective, record `met`, `not met`, `not assessed`, or `blocked`, with evidence, conditions and assistance. Mark the applicable lesson gate met only when every applicable required objective has evidence and no critical correctness, integrity or verification issue remains. If an objective is not yet assessed, do not count it as achieved. If a dependency is missing, specify the owner and next check; if understanding is weak, choose a smaller corrective task and reassess on a fresh variant rather than replay the exact answer.

A minimum review record includes lesson ID, problem ID, schema version, author/date, assessment conditions, objective results and evidence paths, gap, action, next review and progression decision. For example, a learner who traced a set scan correctly but claimed guaranteed linear time should receive a targeted cost-model exercise and a fresh comparison problem. This is an illustrative remediation plan; no observed learner result is claimed. Schedule a delayed check after the actual attempt date through F15, and revise intervals according to demonstrated retention. Keep previous failed and assisted attempts for traceability.

### 10.3 Maintain the standard throughout the stage

Use this file during initial orientation, when preparing each new lesson, at module exits and during final capstone review. For small tasks, use concise records; for high-risk or complex projects, expand proof, testing, benchmarking and evidence as necessary. Keep lesson schemas consistent with the companion documents and the parent stage's learning-sequence and source registers. Do not change curriculum paths, topic ownership or historical mappings without an approved recorded decision in the appropriate register. Record substantive template changes in version history and re-review affected lessons when contracts or prerequisites change.

The target is independently demonstrated problem-solving and engineering judgment: understand the contract, reason from first principles, select a valid technique, implement, verify, explain trade-offs, learn from failure and transfer to new tasks. The completion of a teaching artifact is not completion of the learner's journey. Advance when the applicable evidence supports it.
