# Lesson Template — Learning Guide and Reusable Instructional Standard

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Folder:** `00-Shared_Standards_and_Templates/`  
**Revision:** 1.0 — working candidate  
**Audience:** Learner and lesson author; complete beginner through advanced Python engineering, according to the current module prerequisites.

## 1. Purpose and learning outcomes

A lesson is a structured learning experience that develops an identifiable capability. It explains a concept, demonstrates the mechanism, gives the learner opportunities to reason and practise, checks the resulting understanding, and identifies what to revisit. It is not simply a definition, a list of APIs, a sequence of commands, or a solution to copy. A lesson about conditionals, for example, must teach why a program chooses one branch, give opportunities to predict its behavior, and verify that the learner can write a correct decision for a different problem.

This file supplies a reusable structure for the numbered topic files throughout the stage. The module roadmap determines topic scope and learning sequence. The module's completion gate and stage policies determine progression. This template determines how an individual topic is explained and practised. It does not replace the exercise specification, the test plan, the code review, the ADR or the completion evidence record.

After using this guide, you should be able to:

- Identify prerequisites, non-goals and observable learning objectives for a specific topic.
- Explain the concept in ordinary language, then introduce precise terminology, syntax, semantics and a suitable mental model.
- Predict a program's behavior, trace its state, implement a worked example, and distinguish a language guarantee from an implementation observation.
- Derive expected outcomes from requirements and use examples, counterexamples, boundaries and failures to investigate correctness.
- Design guided practice and a different independent task, using feedback to correct misconceptions without supplying the independent solution prematurely.
- Explain when to use a technique, its limitations, resource implications and engineering alternatives at the appropriate depth.
- Evaluate your own understanding using actual artifacts and independent performance rather than confidence, reading time or copied code.

The Core (C), Conditional (A, when applicable), and Optional (O) markers below are proposed conventions for this shared template, not a new stage policy or formal industry standard. Stricter governing requirements prevail. A conditional requirement that applies cannot be skipped; if an applicable check cannot be performed, record `Blocked` or `Not run`, not `N/A`. At the beginning of the stage, a short worked trace and a new paper exercise can be more appropriate than a full repository, profiler or automated testing framework.

## 2. Concepts, prerequisites and instructional design

### 2.1 Understand the parts of a lesson

| Term | Meaning | Example |
|---|---|---|
| Prerequisite | A capability needed to understand the new topic | Evaluate an integer comparison before learning `if` |
| Diagnostic | A small task used to reveal prior knowledge or a misconception | Predict whether 1000 is greater than or equal to 1000 |
| Objective | Observable performance the learner should achieve | Trace a two-branch decision for three boundary inputs |
| Syntax | Rules for writing valid source code | A colon after an `if` condition |
| Semantics | Meaning of a valid construct | The selected branch executes based on the condition |
| Mental model | A deliberately simplified explanation used for reasoning | A decision point with two possible routes |
| State | Relevant values and conditions at a moment in execution | `amount = 1000`, comparison result `True` |
| Trace | Ordered description of how execution and state evolve | Evaluate condition, choose branch, assign result, print |
| Counterexample | A concrete case that disproves a general assertion | Equality disproves the claim that `>` and `>=` are equivalent |
| Test oracle | Independent basis for deciding the expected outcome | A requirement stating that equality is included |
| Feedback | Information about the gap between expected and observed performance | Identify the boundary failure and ask the learner to explain it |
| Transfer | Apply a learned idea in a new context | Use a threshold to control a synthetic capacity alert |
| Mastery evidence | Inspectable performance supporting a bounded competency claim | Unassisted implementation, new tests and an explanation of a defect |

Syntax and semantics are not interchangeable. A program can be syntactically valid but logically incorrect. A mental model is also not a literal description of the interpreter: a decision diagram describes observable control flow, not CPU instructions or CPython bytecode. When a runtime-specific topic requires deeper explanation, identify the implementation, version and configuration. In particular, distinguish language-level guarantees from observations about CPython object layout, bytecode, memory management or concurrency. Do not generalize one runtime experiment to every interpreter.

### 2.2 Begin with prerequisites, not advanced tools

Use the preceding Computer Fundamentals discipline for terminal navigation, files, execution environments, numeric representation, OS resources and basic troubleshooting. The stage overview owns the actual prerequisite sequence. Begin with a diagnostic that asks the learner to do something, not just to report whether the topic looks familiar. If the learner cannot perform the prerequisite, give a targeted explanation and a fresh diagnostic. Do not mark the new lesson mastered or skip a mandatory prerequisite based only on self-confidence.

| Level | Appropriate teaching approach | Expected evidence |
|---|---|---|
| Beginner | Small deterministic examples, plain language, hand traces, manual comparison of expected and actual outputs | Explanation, correct trace and a small independently completed task |
| Intermediate | Multiple inputs, function contracts, safe file I/O, modular code, debugging and automated tests after they are taught | Reproducible code, requirement-derived tests and corrected defect |
| Advanced | Interface and design alternatives, failure modes, compatibility, measured performance, resource lifecycle, runtime details when relevant | Verified implementation, measurements or design analysis, limitations and independent technical defense |

Advance the depth when the prerequisites and objectives warrant it, not because every lesson needs every advanced topic. A lesson on integer addition does not need an ADR, benchmark or thread scheduler diagram. A lesson on concurrency may need an explicit model of task lifetime, deterministic synchronization, failure recovery, bounded workloads and evidence that distinguishes a single run from a general guarantee.

### 2.3 Align the objective, instruction and assessment

Start by deciding what the learner must be able to do. Use measurable verbs such as explain, predict, trace, implement, debug, compare and evaluate. Avoid objectives such as “understand everything about Python.” Write the assessment at the same level as the objective. If the objective is independent coding, an exam asking only for the definition of a keyword cannot establish that skill. If the objective is to compare approaches, teach both approaches and their constraints before assessing the comparison.

| Objective | Learning activity | Evidence and acceptance |
|---|---|---|
| O-01: Explain an inclusive threshold | Compare `>` with `>=` using integers | Explain the difference at equality without notes |
| O-02: Trace execution | Complete an ordered state table for below, equal and above values | Correct condition and chosen branch for all three cases |
| O-03: Implement a decision independently | Guided example followed by an unfamiliar rule | Own implementation meets public cases and a fresh variation |
| O-04: Diagnose and repair a boundary defect | Predict, reproduce, isolate, fix and rerun | Retain the failing and corrected results; explain cause |

Keep identifiers local and qualified by lesson or exercise revision in shared evidence. Do not silently reuse another exercise's R-ID or T-ID for different behavior. A single task can support several objectives but cannot establish a capability it never measures.

## 3. How to create and study a lesson

### 3.1 Design the instruction backwards from the outcome

1. Identify the exact topic filename, parent module/subcategory and scope. Read its roadmap and prerequisite map. Write non-goals for neighboring topics.
2. Choose a few observable objectives and specify what would count as evidence for each. Determine whether an explanation, trace, coding task, test, design review or experiment is the right assessment.
3. Prepare a diagnostic and remediation route. Do not introduce several unfamiliar concepts in one example just to make it look advanced.
4. Explain the problem, terminology, mental model and mechanism. Use diagrams when relationships, state or time matter; label inputs, outputs, arrows and units. Explain where analogies stop being accurate.
5. Construct a small worked example with a clear contract. Write expected results independently before execution. Include an ordered walkthrough and a trace if state changes. Label expected, illustrative and actual observed results separately.
6. Demonstrate a meaningful mistake, counterexample or failure. Give a reproducible debugging procedure and preserve a regression check. Do not invite destructive experiments on real files, services or shared environments.
7. Provide a guided exercise with gradually reduced assistance. Give an independent task in a different context with public acceptance cases and optional staged hints, without supplying its complete solution.
8. Explain practical uses, limitations, relevant alternatives, safety and trade-offs. Connect the concept to later work without teaching those later modules in full.
9. Assess the objectives, record evidence, remediate specific gaps and reassess using a different task. Update progress only when the appropriate gate has been evaluated.

The author verifies instructional examples separately from the learner's work. An executed author example is not evidence that the learner has studied or mastered the lesson. A completed lesson file is not evidence of stage completion.

### 3.2 Study actively: predict → run → explain → vary

Before running a snippet, write what you think will happen and why. For a stateful example, track each relevant value, condition, iteration or resource transition in execution order. Run the code using the specified environment and compare actual behavior against your prediction. If they differ, find the smallest input that demonstrates the discrepancy. Ask whether the expected value, requirements, implementation or environment is wrong. Fix the cause, not just the visible symptom. Explain the result aloud without reading the example. Then change the requirement, solve a new task and check the solution against a fresh oracle.

For debugging, distinguish a syntax error (the source cannot be parsed as written), a runtime exception (a problem encountered during execution), and a logical error (valid code with unintended behavior). A wrong result may have no exception or traceback. Read the error and relevant line, reproduce, reduce, inspect state, form a hypothesis, change one relevant cause, rerun the failing case and then rerun the original cases. Record the before/after observations rather than hiding failed runs.

### 3.3 Apply engineering depth safely

Start with local synthetic inputs, a disposable workspace and no privileged commands, network calls or paid services unless a relevant authorized lab explicitly requires them. State the input contract, what is trusted, what is out of scope and whether external validation is required. Examples handling user data must explain boundaries, reject or handle invalid inputs according to their contract, protect secrets and avoid logging sensitive values. Do not teach `eval` as an input parser. Do not assume an AI-generated command or library is safe, correct or installed. Inspect and verify before executing; never use real credentials in lesson artifacts.

Where a topic justifies complexity analysis, identify the input size, operation model, time and auxiliary memory, assumptions and any limits. Treat a theoretical estimate separately from a measured result; a single timing run is not a benchmark. For a file-processing lesson, for instance, distinguish total file size from peak resident memory and explain why a streaming approach may help. For a simple fixed-value branch, do not invent a performance target or require a profiler. Formal algorithm analysis belongs to the later DSA stage; use only the resource reasoning needed in this lesson.

Record the targeted Python version, implementation and relevant environment; separate intended support from tested support. Use standard-library-only examples when they meet the objective. Introduce `venv`, dependencies, pytest, type checkers, packaging and CI when the prerequisite modules allow. If an example depends on a specific library, document the version, installation scope and exact command; do not claim untested compatibility. If advanced tooling is unavailable, perform an appropriate simpler local check or mark the required advanced check blocked.

### 3.4 Reuse the shared engineering artifacts

| Existing file | Responsibility in lesson work |
|---|---|
| [README.md](README.md) | Orientation, template selection and policy precedence |
| [coding-exercise-template.md](coding-exercise-template.md) | Contract, expected cases, decomposition, guided and independent exercise specification |
| [test-plan-and-edge-case-template.md](test-plan-and-edge-case-template.md) | Meaningful positive, boundary, negative, failure and regression verification |
| [code-review-checklist.md](code-review-checklist.md) | Review code and test changes, including generated code |
| [completion-evidence-template.md](completion-evidence-template.md) | Record actual outcomes, artifacts, competency evidence and gate state |
| [security-and-data-handling-checklist.md](security-and-data-handling-checklist.md) | Safety, data rights, trust boundaries and relevant verification |
| [architecture-decision-record-template.md](architecture-decision-record-template.md) | Consequential decisions and trade-offs; not every syntax choice |
| [project-readme-template.md](project-readme-template.md) | Reproducible setup, usage, tests and limitations when a lesson leads to a project |

The three later shared files are intended destinations, not claims of authored or approved content. Link the actual stage [source-and-version-register.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/source-and-version-register.md), [ai-assisted-coding-verification-rules.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md) and [stage-completion-gates.md](../C01-Programming%20and%20Computational%20Thinking%20Foundations/00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md) as they become available. Use functional documentation links when they help a learner run or interpret the topic. Keep research audits separate. Do not create alternative governance documents when the original files are pending.

## 4. Complete reusable lesson template

Copy the template into the existing numbered topic filename, not over this shared file. Replace bracketed instructions with actual teaching content. Core sections must be substantive, not empty headings. Use conditional fields when relevant, and omit genuinely irrelevant optional elements. If an entire activity is non-coding, use a meaningful explanation, hand trace, diagram interpretation or decision exercise instead of contrived code. Keep solutions to the independent assessment separate from the learner-facing exercise until the attempt is evaluated. Never fill learner evidence fields on the learner's behalf.

````markdown
# [Exact lesson title]

- Discipline: [original name]
- Stage: [original name]
- Category / module / subcategory: [exact paths; N/A if not present]
- Topic filename and lesson ID / revision: [identity]
- Level and estimated study effort: [beginner/intermediate/advanced; estimate, not a gate]
- Scope: [what this lesson owns]
- Non-goals: [neighboring topics not taught here]

## 1. Overview and purpose (C)
[Introduce a concrete problem. Explain what the topic enables and why the learner needs it now. Connect to earlier learning.]

## 2. Prerequisites and quick diagnostic (C)
| Prerequisite and reference | Diagnostic task | Expected reasoning | Remediation if missing |
|---|---|---|---|
| [actual prior topic] | [small task] | [check after attempt] | [specific revisit] |
[State when the learner can begin; record actual diagnostic evidence separately.]

## 3. Observable learning objectives (C)
| Objective ID | By the end you can... | Practice activity | Acceptance evidence |
|---|---|---|---|
| O-01 | [observable verb and scope] | [task] | [criterion, not just attendance] |
[Each objective must have instruction and an assessment.]

## 4. Foundations: what, why and terminology (C)
[Explain the concept in plain language; define each new term before using it. Give a concrete example and an analogy if useful. State limits of the analogy.]

## 5. Mental model and internal mechanism (C; technical depth A)
[Explain the causal steps and relevant inputs, state, outputs and invariants. Add a labeled diagram when it clarifies structure or execution.]
[For Python topics, distinguish syntax from semantics, evaluation order, errors and side effects as relevant. Separate language guarantees, implementation-specific behavior and local observations. For math, define symbols, units and assumptions.]

## 6. Setup and safety (C; depth A)
- Prerequisite tools and working directory: [only what is needed]
- Python version/implementation and supported vs tested environment: [actual facts or unverified target]
- Dependencies and versions: [none / identified requirements]
- Data provenance and trust boundaries: [synthetic/authorized; constraints]
- Execution and cleanup: [safe steps, resource limits, expected side effects]
- Functional documentation and source register references: [relevant links/versions]

## 7. Worked example and guided demonstration (C)
### 7.1 Problem and contract
[Inputs, outputs, constraints, requirements and error behavior; refer to exercise specification for larger tasks.]
### 7.2 Reasoning before coding
[Decompose the problem, derive expected cases independently, show pseudocode or mathematical/logical reasoning when relevant.]
### 7.3 Implementation or other worked artifact
```python
# [Replace with a complete runnable example, or remove code fence for non-coding lesson]
```
### 7.4 Walkthrough
[Explain each relevant line or logical step. Trace state, branch selection, iterations, resource transitions or decision logic.]
| Step | Input or expression | State before | State after / result | Explanation |
|---|---|---|---|---|
| [step] | [value] | [state] | [state] | [reason] |
### 7.5 Execute and check
[Exact command or procedure; expected output; author observations only if actually executed with provenance.]
[Normal, boundary, malformed and failure cases where applicable; test IDs and independent expected outcomes. Explain automation only at the appropriate prerequisite level.]

## 8. Misconceptions, counterexamples and debugging (C)
| Mistaken claim or defect | Counterexample / symptom | Cause | Correction and retest |
|---|---|---|---|
| [misconception] | [specific case] | [reason] | [safe remedy] |
[Show a reproducible diagnostic workflow and regression cases. Label defective code explicitly; do not mix it with recommended code.]

## 9. Guided practice (C)
[Provide a task, independent expected outcomes, stepwise prompts, a checkpoint and feedback. Reduce assistance progressively. Reference the exercise template for larger tasks.]

## 10. Independent practice (C)
[Provide a different task with explicit contract, constraints, public cases and a fresh variation. Require own reasoning and implementation where applicable. Specify allowed assistance and when hints are available. Do not supply the full solution here.]

## 11. Engineering application and trade-offs (C; advanced fields A)
[When/where to use the concept; when not to; alternatives and the conditions that change the decision. Include an appropriate industry application.]
[If relevant, reason about time/space, reliability, failure handling, security, compatibility, maintainability and resource limits. For measurements, specify workload, baseline, units, method and limitations; for significant decisions, link ADR.]

## 12. Recap and practice questions (C)
[Summarize the mechanism, rules, limits and practical implications. Ask recall, prediction, application and debugging/transfer questions aligned to the objectives. Provide feedback or answer checkpoints after attempt; do not reveal protected independent solutions.]

## 13. Mastery verification and remediation (C)
| Objective | Independent assessment | Minimum observable acceptance | Evidence reference | Outcome |
|---|---|---|---|---|
| O-01 | [task] | [criterion] | [learner record, initially empty] | Not run |
[Record assistance, actual results, limitations and applicable review/security checks through completion evidence. Missing applicable evidence blocks a pass.]
[Map each unsuccessful objective to remediation, then reassess on a new case. State applicable module/stage gate and decision authority.]

## 14. Connections and planned revisit (C)
[Preceding concept and exact reference; next topic from the prerequisite map; how this capability will be reused. List a later recall/reimplementation checkpoint. Do not automatically mark the next lesson started.]
````

### 4.1 Depth and activation guide

The template has 14 instructional sections. For a small beginner topic, merge closely related sections into a short coherent explanation while retaining their functions. For an advanced topic, expand the relevant mechanisms, design constraints, experiments and failure checks rather than adding unrelated theory. A concept-only lesson still needs an objective, a worked reasoning example, a new task and a criterion for mastery. In a code lesson, examples should be complete enough to run with the declared prerequisites; fragments must be explicitly identified and accompanied by context when needed.

| Element | Default application |
|---|---|
| Identity, purpose, prerequisites, objectives, explanations, practice, mastery and connections | Core for every lesson |
| Code, syntax, execution traces and tests | Conditional on programming or execution objectives |
| Mathematical derivations, algorithm reasoning or diagrams | Conditional on the topic and learning need |
| Dependencies, setup, security and resource constraints | Always consider; elaborate only when relevant |
| Profiling, performance benchmarks, implementation internals, ADRs | Conditional on objective/risk/prerequisites |
| Additional illustrations, extended reading, second optional project | Optional unless mandated by the curriculum |

## 5. Completed illustrative lesson — inclusive threshold decisions

This is a compact teaching example within `C01-Programming and Computational Thinking Foundations/03-Control-Flow-and-Iteration/SC01-Conditionals-Boolean-Logic-and-Expressions/01-conditionals-guards-and-boolean-logic.md`. It demonstrates part of that topic, not the complete future topic file. The discipline and stage are as above. Lesson identifier: `LESSON-DEMO-IF@1.0`. Level: beginner. Estimated effort: 35–50 minutes, adjustable after the diagnostic. Non-goals: chained comparisons, short-circuit operators, functions, external input parsing, exceptions, formal algorithm analysis and automated testing frameworks.

### 5.1 Overview and purpose

A decision in a program allows it to behave differently when a condition changes. Imagine a synthetic transaction classifier: amounts of 1000 units or more require a review label; smaller valid amounts receive a standard label. The program is not making a real financial decision; it demonstrates a simple rule using integers. A branch is one possible path through the program. Conditional execution enables business rules, validation, filtering, alerting and later error-handling logic.

### 5.2 Prerequisites and diagnostic

You should know how to assign an integer to a variable, evaluate an expression, recognize `True` and `False`, and print a value. Revisit `02-Python-Core-Language-and-Data-Types/` if these operations are unfamiliar. Before reading the answers, predict the values of `999 >= 1000`, `1000 >= 1000` and `1000 > 1000`. Checkpoint answers: False, True, False. If you confuse equality and greater-than, draw a number line and reattempt with 5 and 6. No learner result is recorded here.

### 5.3 Observable objectives

| ID | Outcome | Evidence |
|---|---|---|
| O-01 | Explain the meaning of `if`, `else`, `>` and `>=` | Explain the equality case in your own words |
| O-02 | Trace a decision for three inputs | Correct condition, branch and final label |
| O-03 | Implement an inclusive decision for a different requirement | Independent capacity-alert program and case results |
| O-04 | Diagnose a logical boundary defect | Failing case, reason, fix and successful regression |

### 5.4 Foundations and mechanism

`amount` is a name referring to an integer value. `amount >= 1000` is a comparison expression; for these integers it evaluates to a Boolean, `True` or `False`. `>=` includes equality, whereas `>` requires a strictly greater value. An `if` header ends with a colon. The indented statements below it form the controlled block. An `else` at the same indentation level supplies the alternative block. With this simple `if`/`else`, exactly one block executes. After the selected block finishes normally, execution continues with the next statement outside the conditional. This is a language-level control-flow explanation; it does not describe a particular processor or interpreter's internal implementation.

```text
Start: amount already assigned
             |
       amount >= 1000?
          /         \
       True         False
        |             |
 label = REVIEW   label = STANDARD
         \           /
           print(label)
                 |
                End
```

Analogy: a gate sends items to different lanes based on a rule. Unlike a physical gate, the program does not infer missing information. It follows the supplied condition and input contract. The diagram shows control flow, not memory layout.

### 5.5 Setup and contract

Use a local disposable folder, a text editor and a Python 3 interpreter. Tested example environment: CPython 3.13.5, Linux, standard library only; other versions and OS environments were not executed for this document. On Windows, use `py -3` in place of `python` if that is your configured Python launcher. Check the interpreter with `python --version` before running. No packages, network calls or external data are required. Use fixed, nonnegative integer literals from 0 through 10000 as synthetic amounts. Invalid data is outside this narrow example's contract; a real external input boundary would require explicit validation in the later error-handling lesson. Do not use this example to authorize or reject real transactions.

### 5.6 Worked example: predict, implement, execute

Requirement L-R01: for the stated valid input domain, output `REVIEW` if the amount is at least 1000, otherwise `STANDARD`. L-R02: print exactly one label. The example takes no console input and does not modify files. Derive the expected results from the requirement: 999 is less than 1000; 1000 equals the threshold; 1001 exceeds it. Both equality and above must select review.

Save the following code as `threshold_demo.py` in your disposable workspace:

```python
amount = 1000
if amount >= 1000:
    label = "REVIEW"
else:
    label = "STANDARD"
print(label)
```

Run `python threshold_demo.py`. Expected standard output: `REVIEW` followed by a newline. To understand the result, follow the steps: assign 1000; compare with 1000; since equality is included the comparison is True; assign the review label; skip the alternative block; print the chosen label. The variable `amount` remains unchanged. For the illustrative trace below, each row represents a separate execution of the complete program after replacing the initial integer literal.

| Case ID | Initial amount | Comparison | Branch | Final label / expected stdout |
|---|---:|---|---|---|
| L-T01 | 0 | False | else | STANDARD |
| L-T02 | 999 | False | else | STANDARD |
| L-T03 | 1000 | True | if | REVIEW |
| L-T04 | 1001 | True | if | REVIEW |
| L-T05 | 10000 | True | if | REVIEW |

These IDs belong to this lesson only; they are not the File 04 exercise IDs. For the equality case, before comparison the state is `amount=1000`, with `label` not yet assigned. After selection the state is `amount=1000, label="REVIEW"`. After printing the state is unchanged and one line has been emitted. For 999, the selected assignment differs. A manual check can rerun the file after changing the first line; write down the output and compare it to the expected row. Restore the original value afterwards. Automated unit testing is a later extension, not a prerequisite of this lesson.

### 5.7 Misconception and debugging demonstration

A common misconception is that `>` and `>=` produce identical decisions for all integer inputs. Equality at 1000 is a counterexample. To demonstrate a logical defect, copy the file to `threshold_fault.py`, change only `>=` to `>`, and run the equality case. Expected correct behavior remains `REVIEW`, but predicted defective behavior is `STANDARD`. The program can exit successfully despite the wrong result. Do not change the expected output to match the faulty program. Restore the inclusive operator in the disposable copy and rerun the five cases. Missing colons or indentation may also produce errors; check the header and block layout if the file cannot run. Two separate `if` statements are not automatically equivalent to an `if`/`else` pair: if both conditions are true both separate blocks can execute. The beginner design here uses complementary alternatives to ensure exactly one label.

The author's actual run results for the five cases and the deliberate mutation are recorded below, separately from learner work:

Author-side execution: CPython 3.13.5, Linux x86_64, separate subprocess per case in a temporary directory. Each process was invoked as `python threshold_demo.py` using the current interpreter (no third-party packages). Every run returned exit status 0 and empty stderr; output was exactly one expected label plus a newline except for the deliberately defective equality case, which printed the wrong label. The command succeeding did not prove logical correctness. These are observations of the author example, not learner results.

| Run | Amount | Expected stdout label | Observed label | Exit status | Behavior check |
|---|---:|---|---|---:|---|
| BASE | 0 | STANDARD | STANDARD | 0 | Pass |
| BASE | 999 | STANDARD | STANDARD | 0 | Pass |
| BASE | 1000 | REVIEW | REVIEW | 0 | Pass |
| BASE | 1001 | REVIEW | REVIEW | 0 | Pass |
| BASE | 10000 | REVIEW | REVIEW | 0 | Pass |
| FAULT | 0 | STANDARD | STANDARD | 0 | Pass |
| FAULT | 999 | STANDARD | STANDARD | 0 | Pass |
| FAULT | 1000 | REVIEW | STANDARD | 0 | Fail |
| FAULT | 1001 | REVIEW | REVIEW | 0 | Pass |
| FAULT | 10000 | REVIEW | REVIEW | 0 | Pass |
| RESTORE | 0 | STANDARD | STANDARD | 0 | Pass |
| RESTORE | 999 | STANDARD | STANDARD | 0 | Pass |
| RESTORE | 1000 | REVIEW | REVIEW | 0 | Pass |
| RESTORE | 1001 | REVIEW | REVIEW | 0 | Pass |
| RESTORE | 10000 | REVIEW | REVIEW | 0 | Pass |

### 5.8 Guided practice — a changed discount rule

A fictional shop applies the label `DISCOUNT` for purchases of at least 500 whole units; valid purchases below that receive `NO_DISCOUNT`. Use the original example as guidance, not as a real pricing system. First underline “at least,” identify the two labels, then choose the operator and edit a separate copy of the script. Before running, predict outputs for 499, 500 and 501. Verify the labels are respectively `NO_DISCOUNT`, `DISCOUNT` and `DISCOUNT`, with one line per run. If the equality case is wrong, inspect the comparison before inspecting the print statement. Explain which parts of the original example changed and which remained the same. A complete guided solution is not needed; the steps and expected results provide feedback.

### 5.9 Independent practice — remaining capacity alert

Work in a new file, `capacity_alert.py`, without copying the worked code or asking AI for a solution. A synthetic device reports a fixed integer `remaining_slots` from 0 through 20. Print `LOW_CAPACITY` when the number of remaining slots is at most 3, otherwise print `AVAILABLE`. Exactly one label must be printed. Use only assignments, integer comparisons, conditional control flow and printing. No user input, files, imports, services or loops are necessary. Write pseudocode, implement, predict the output and execute the program separately for each case by changing the initial literal. Public expected results: 0 → LOW_CAPACITY; 2 → LOW_CAPACITY; 3 → LOW_CAPACITY; 4 → AVAILABLE; 20 → AVAILABLE. These outcomes come from the rule, not an implementation. After your attempt, use a new variation chosen by a reviewer, or self-select one with the expected results written before implementation: change the inclusive limit and verify the new boundary. Self-selected variation is self-assessment, not independent peer approval. If stuck, first identify which side of the number line includes 3; then decide the comparison. Record any hint or AI assistance. A guided attempt does not satisfy a no-assistance assessment. The solution is deliberately omitted.

### 5.10 When to use, alternatives and engineering relevance

Use an explicit conditional when different actions are needed depending on a condition. If the task only needs a Boolean value, a direct comparison may suffice; an explicit two-label branch is clearer for this requirement. Additional independent rules can use separate conditionals when multiple actions are intended, but ordering and overlapping cases then need their own checks. In later projects, similar decisions classify ledger entries, validate records or route risk-review items. In an ML service, thresholds may transform a score into an action, but choosing a threshold based on metrics, calibration and costs belongs to ML engineering; this example does not establish a valid model decision policy. For the bounded domain, the lesson performs one integer comparison and one branch per run, with fixed-size labels and no data-dependent loop. This is a structural observation, not a latency benchmark or a statement that arbitrary integer operations are constant-cost at every size. No significant architecture decision or performance experiment is needed here.

### 5.11 Recap, practice and mastery

Remember that `>=` includes equality; `>` excludes it. A condition controls the execution path, and indentation determines the controlled block. A program that runs successfully may still violate its requirement. Predict, test boundaries, correct the cause and preserve failing evidence. Before consulting the example, answer: (1) Why is equality a useful test? (2) What executes when the condition is False? (3) What is the difference between a logical error and a syntax error? (4) Why is copying the demo not evidence that you can implement another rule? Explain each answer in your own words; use the lesson sections for feedback after attempting. For O-01, correctly explain both operators and branch behavior; for O-02, trace all three near-boundary inputs; for O-03, independently implement the capacity task and satisfy the five public cases plus a new variation; for O-04, preserve a failing comparison case, fix the cause and verify regression. Record outcomes using the completion evidence template. All learner assessments are `Not run` in this illustrative lesson. If O-01 or O-02 fails, return to the number line and trace a different threshold. If O-03 or O-04 fails, identify the incorrect requirement interpretation or line and attempt a fresh task after remediation. This is a lesson-level proposed mastery check, not a replacement for the module's completion gate.

Connections: preceding work in core language and numeric types supports this lesson; the next numbered topic in the same subcategory is `02-short-circuiting-chained-comparisons-and-conditional-expressions.md`. Later loop traces reuse condition evaluation; functions make the rule reusable; testing modules automate its cases; the risk-review project applies the idea in a larger system. At a later session, reconstruct the decision and test its equality case without notes. Progress only according to actual prerequisites and the governing gate.

## 6. Application throughout the stage

The template applies to each numbered topic file, not just this worked example. The following map shows appropriate instructional adaptations without duplicating other modules' responsibilities.

| Original category | Example of how to apply the template |
|---|---|
| C01-Programming and Computational Thinking Foundations | Hand trace expressions, control flow, function calls and collection state; predict before running. |
| C02-Practical Python and Data Processing | Explain parsing and file/resource lifetimes; use temporary synthetic fixtures and malformed-input cases. |
| C03-Object-Oriented and Advanced Python Programming | Trace object state, method dispatch and iteration; demonstrate invariants and behavior, not only syntax. |
| C04-Software Design, Architecture and Package Engineering | Compare design alternatives, dependency boundaries and package interfaces; verify in a clean environment where required. |
| C05-Software Quality, Security and Production Engineering | Teach test-oracle design, negative tests, review and security boundaries through controlled failure exercises. |
| C06-Concurrency, Parallelism and Performance Engineering | Explain task lifecycle and ordering, cancellation and resource limits; use controlled workloads and measured comparisons. |
| C07-Advanced Python Language and Runtime Engineering | Explain implementation/version-specific observations and language contracts separately; use reproducible experiments and explicit limitations. |

A lesson teaches the component skill; the projects integrate multiple component skills. Reuse learning evidence in the ten stage-level repositories without claiming that studying an example implements the project. For a ledger, teach integer/decimal choices and test exact behavior before documenting storage decisions; for log investigation, explain parsing and malformed records before analyzing a full log; for data quality, teach validation and fixture design; for risk review, teach conditionals and error handling; for inventory, teach state invariants; for a reusable validation library, teach APIs and packaging. Later projects involving parallel workloads, runtime investigation and integrated applications need their own prerequisite and acceptance policies, not a copied beginner exercise. Link the actual project brief and acceptance criteria whenever a lesson contributes to them.

Across later Data Engineering, DevOps, ML, backend and AI work, the same method applies to new technical skills: explain the mechanism, define expected behavior, observe a controlled experiment, identify limitations, implement independently and verify meaningful outcomes. This file does not teach those specialist systems in advance.

## 7. Mastery of lesson design and common mistakes

### 7.1 Independent template practice

Choose a topic you have already studied (for example a simple integer expression). Without reusing the complete worked lesson, write a mini-lesson with two measurable objectives, a diagnostic, a plain-language explanation, a trace or worked example, an independently derived counterexample, guided practice, a different independent task and a mastery criterion for each objective. Teach the concept aloud to an imaginary beginner or another consenting learner, then answer a fresh question without notes. Do not ask AI to write the assessment solution. If AI assisted with the lesson structure, disclose the role and inspect every explanation and example; perform the independent demonstration yourself. Do not invent peer feedback.

| Check | Observable acceptance |
|---|---|
| Objective alignment | Every objective has a relevant activity and assessment, not just a recall question |
| Conceptual correctness | Explanation distinguishes syntax, semantics and assumptions; counterexample is valid |
| Practical correctness | Actual run or reasoning matches independently derived expectations, including relevant boundaries |
| Independence | New task differs from the guided example; no prohibited assistance; own explanation and modification |
| Scope and safety | No premature prerequisites, unapproved data, unsafe commands or irrelevant advanced sections |
| Evidence and remediation | Actual work, failures, corrections and outstanding gaps are recorded honestly |

Use the shared check states `Pass`, `Fail`, `Blocked`, `Not run`, and justified `N/A`. Require applicable mandatory checks to pass; no average score can hide a missing core capability or unsafe behavior. If a particular check fails, revisit only the relevant misconception or skill, practise it and reassess with a new problem. Revisit the lesson after a delay: first retrieve the core idea without reading, then implement or explain a variation. Actual schedules depend on the learner's needs and prerequisite map. The completion evidence template records the outcome, not this blank standard. A self-check is not a formal approval by another reviewer.

### 7.2 Frequent mistakes and corrections

| Mistake | Correction |
|---|---|
| Listing topics instead of teaching them | Provide causal explanations, examples, reasoning and feedback |
| Objective says “understand” but offers no observable criterion | Specify what the learner must explain, trace, implement or verify |
| Starting advanced tools before prerequisites | Use a diagnostic and defer optional depth |
| Presenting an analogy as literal implementation | Identify what it represents and where it breaks down |
| Copying code and calling it mastery | Solve a fresh task, explain the mechanism and modify independently |
| Showing only happy paths | Derive boundary, counterexample and relevant failure cases from the contract |
| Treating expected output as actual evidence | Label prediction and observed output separately with provenance |
| Claiming a single runtime observation is universally guaranteed | Identify language specification vs implementation and tested configuration |
| Using an unrelated security or architecture checklist mechanically | Activate only relevant checks, but never waive applicable safety or correctness |
| Benchmarking without scope or baseline | Define workload, units, repeat conditions and limitations, or omit benchmark |
| Publishing private inputs, logs or credentials in examples | Use synthetic or authorized redacted artifacts and check before sharing |
| Advancing because the file is written or read | Evaluate actual competency and applicable completion gates |

Maintain the lesson's revision and functional references when requirements, interpreter support, tools or examples change. Re-execute affected examples and preserve assessment independence. A previously approved/frozen file must follow the curriculum owner's change-control process. Do not replace the original filename or silently move topics across modules. The next scheduled shared file is `project-readme-template.md`; it is not authored by this lesson template.
