# Module 04 — Completion Gate: Functions, Scope and Functional Programming

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `04-Functions-Scope-and-Functional-Programming/`  
**File:** `completion-gate.md` (module root)  
**Design position:** 288/309 category; 21/26 module.

## 1. Purpose and learning objectives

This is a competency-based exit assessment, not a reading checklist or time-based certificate. The intended module outcome is to **write small functions with explicit interfaces, binding and independent tests**. You must demonstrate that you can reason about a program, implement it unaided, verify its behavior against requirements, diagnose failures and defend a behavior-preserving change.

By the end, you should be able to:

- Design cohesive functions with explicit inputs, outputs, parameter kinds, defaults, failure contracts and ownership rules.
- Explain name binding, object sharing, lifetime, ordinary scope resolution and closure behavior.
- Pass and return functions, select readable functional operations and configure independent callables.
- Build deterministic, non-mutating business logic and separate effectful I/O from computation.
- Compose interfaces whose input/output contracts agree, derive independent test oracles, check boundaries and refactor under protected regression tests.
- Apply those skills in the module project and a fresh rule that you have not previously solved.

Use [README.md](README.md) for the original learning sequence and [Projects/README.md](Projects/README.md) for project navigation. The [project brief](Projects/01-reusable-business-rule-function-library.md) owns the exact business policies, interfaces, expected values and AC01–AC09 project acceptance requirements. This gate does not amend them. The gate's MG01–MG08 identifiers and assessment procedures below are proposed module-local criteria, subject to curriculum approval.

## 2. Entry and assessment conditions

### 2.1 Admission checklist

| Required before assessment | Evidence / action if missing |
|---|---|
| Module 01 computational thinking and program design | Show a decomposition, contract and trace; revisit the relevant lesson if unable. |
| Module 02 core language, collections, identity and mutability | Predict mutation vs rebinding, exact types and collection behavior. |
| Module 03 control flow and iteration (direct prerequisite) | Trace branches and loops including zero, empty and invalid inputs where applicable. |
| All 17 Module 04 lessons and independent variations | Produce the lesson evidence mapped in Section 3; reading alone is insufficient. |
| Module project prepared independently | Submit the four workspace files and baseline evidence required by the brief. AC09 is assessed after AC01–AC08 are accepted. |
| Required environment and governance references | Record interpreter, OS, workspace, approved references and outstanding limitations. |

Study in original subcategory order: `01–05 → 06, 07, 11, 12 → 08–10 → 13–17`. The module overview links each lesson. Use [practice-questions.md](practice-questions.md), [functions-and-oop-gap-practice-review.md](functions-and-oop-gap-practice-review.md) and [functions-and-oop-gap-review.md](functions-and-oop-gap-review.md) for preparation and remediation when available. These documents are planned at this design point; confirm their actual requirements after review. Do not treat unavailable files as completed or invent substitute approved contents.

### 2.2 Assessment modes and allowed tools

| Mode | Allowed | Not allowed |
|---|---|---|
| Formative study | Lessons, documentation, guided examples, reviewed AI assistance after a manual attempt | Unreviewed commands, copied work represented as independent, invented evidence |
| Project preparation | Local editor, interpreter, standard library, documentation; disclose accepted AI assistance as the brief permits | AI-generated results accepted without review, altered or deleted critical tests, real customer data |
| Independent assessment (MG05 and MG06) | Local editor, Python interpreter, terminal, ordinary non-AI debugger, standard-library API reference if declared in advance | AI generation, AI autocomplete, AI debugging, copied solutions, collaboration, access to reviewer holdout cases |
| Reviewer evaluation | Submitted code, original requirements, public and withheld tests, diff, live or recorded defense with actual interaction | Changing the rules after seeing results; marking a pass without evidence |

The learner must first record a manual prediction and design before execution. A reviewer may answer clarifying questions about requirements but not supply implementation logic during an independent attempt. A self-study attempt without a reviewer is useful evidence of practice, but AC09 and independently verified mastery remain pending. Use a person authorized to review your synthetic work; do not expose private information. No arbitrary speed target is imposed; record the actual assessment conditions and any accommodations.

### 2.3 Environment and safety

Use the example CPython 3.12 baseline or a compatible version explicitly approved for your curriculum. Record the actual version and any deviations. Use a disposable local workspace, synthetic bounded inputs, standard library only for required project tests, and no credentials, network calls, external side-effecting callbacks, cloud services, privileged commands or live financial transactions. Optional pytest exposure and Git are not prerequisites. Do not execute arbitrary code supplied by untrusted callbacks. Keep original curriculum documents and protected tests unchanged.

Follow the [stage AI-assisted coding rules](../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/ai-assisted-coding-verification-rules.md), [stage project evidence standard](../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/project-acceptance-and-evidence-standard.md), [security checklist](../../00-Shared_Standards_and_Templates/security-and-data-handling-checklist.md) and applicable shared templates. If unavailable, use the local record in Section 8 for practice and mark formal compliance pending. A missing approval record is not proof of incompetence, but it prevents a claim of formal curriculum completion.

## 3. Required theoretical and practical competency map

For every row, supply an explanation in your own words, a predicted trace or contract, and a practical observation or independently written variation. An assessor checks each row as Pass, Fail or Pending. A pass requires correct reasoning and observable evidence for the listed criteria, not keyword recognition. Record a specific gap when any part is incorrect or untested. The lesson links are indexed in the module README.

| Lesson | Knowledge to explain | Minimum practical demonstration / pass evidence |
|---|---|---|
| 01 — Functions, parameters and return values | Definition vs call; parameter vs argument; return vs print; implicit `None` | Write a calculation and call it twice; explain values and control transfer without relying on print as a return. |
| 02 — Arguments, defaults and docstrings | Default evaluation, optional arguments and contract documentation | Write a function with an immutable default and docstring; verify omitted and explicit arguments. |
| 03 — Binding, sharing and mutable defaults | Names bind objects; mutation vs rebinding; definition-time defaults | Trace two aliases and repeated calls to a mutable-default function; repair unintended sharing and test independence. |
| 04 — `*args`, `**kwargs` and unpacking | Packing vs unpacking; positional/keyword mapping; duplicate binding | Predict valid and invalid calls and inspect packed values; test an unpacked call and duplicate argument rejection. |
| 05 — Positional-only and keyword-only design | Meaning of `/` and `*`; readable interfaces and binding errors | Implement an interface with both kinds; test accepted and rejected call forms. |
| 06 — Scope, lifetime and global state | Local binding vs module state; lifetime not identical to scope | Replace mutable global configuration with explicit arguments; verify repeated calls and independence. |
| 07 — LEGB and namespaces | Ordinary function lookup and local-before-assignment error; LEGB is a simplified model | Draw name resolution for nested functions; identify and repair an `UnboundLocalError` scenario. |
| 11 — Closures and captured variables | Function factories, free variables and retained enclosing bindings | Construct two configured functions; explain and test distinct retained values. |
| 12 — `nonlocal` and late binding | Enclosing rebinding vs module/global binding; lookup at invocation | Trace a stateful closure and loop-created callbacks; correct late binding and verify each result. |
| 08 — First-class functions and callables | Function value vs function call; accepting or returning behavior | Pass a named function into a small processor and substitute a second compatible function. |
| 09 — Lambda expressions | Expression-only body; clarity and trade-offs | Write a small lambda and equivalent named function; justify the more readable choice. |
| 10 — Map, filter, reduce and sorting keys | Transformation vs selection vs aggregation; key functions; iterator consumption | Predict a bounded example including empty input; compare with a clear loop and use an explicit reduction initializer when needed. |
| 13 — Pure functions and effects | Deterministic admitted inputs; hidden state and external effects | Move output to a separate adapter; compare repeated results and inspect inputs/state before and after. |
| 14 — Immutability and higher-order functions | Shallow copying and nested references; callable acceptance does not guarantee purity | Produce an immutable result without changing input; explain alias/copy costs and trusted callback assumptions. |
| 15 — Composition and interfaces | Output-to-input contracts, validation order, cohesion and failure propagation | Trace and implement a normalize → validate → calculate chain; test components and integrated behavior. |
| 16 — Assertions and table-driven checks | Independent oracle, boundary and invalid cases, optimization of `assert` | Derive expected results before coding; test threshold neighbors and explicit guards in normal and `-O` modes. |
| 17 — Design review and refactoring | Observable behavior, review scope, regression protection and trade-offs | Compare baseline and refactor under unchanged tests; detect and restore a deliberate behavioral regression. |

### 3.1 Published rehearsal tasks (not holdout tests)

Predict each program's output and state before running it. Then execute locally, compare, explain the mechanism and implement a fresh variation. These are preparation exercises, not the unseen assessment. A reviewer must use different values or scenarios for the actual independent check; the assessment requires reasoning, not memorization. No solution key is supplied here.

**T01 — Binding and defaults.** Identify parameter kinds and predict both valid calls. In separate runs, try `charge(price=4)` and `charge(4, 3, 1)`; state the error category before running.

```python
def charge(price, /, quantity=2, *, fee=1):
    return price * quantity + fee


print(charge(4))
print(charge(4, quantity=3, fee=2))
```

**T02 — Object sharing and ownership.** Draw the names and objects before and after both calls; predict the two printed values. Repair the function to return an updated list while leaving the caller's original list unchanged. Demonstrate the new contract with a test.

```python
def add_label(labels, label):
    labels.append(label)
    return labels


original = ["core"]
result = add_label(original, "review")
print(original, result is original)
print(add_label(original, "test"))
```

**T03 — Scope and late binding.** Explain which enclosing bindings each callable reads and when; predict the output. Repair the loop-created functions so each remembers its own value, without shared mutable configuration. Explain how this differs from using `nonlocal` to change an enclosing binding.

```python
def build():
    callbacks = []
    for offset in (2, 4, 6):
        callbacks.append(lambda x: x + offset)
    return callbacks


print([rule(10) for rule in build()])
```

**T04 — Composition and verification.** On paper define a pure rule returning the sum of positive exact integers from a list of at most 8 values, each in -10..10. The outer input must be an exact list; reject wrong types (including `bool`) with `TypeError`, and reject out-of-range values or excess length with `ValueError`. Validate the outer type first, then length, then elements left to right, checking type before range. An empty list returns zero. No I/O or input mutation. Design tests for mixed sign, empty input, boundary values, a late invalid element, Boolean input and oversized input. Explain why a test using `assert` as its only validation mechanism is inadequate in optimized mode. Implement independently and compare with your hand-calculated oracle. This is a rehearsal, not a new project policy.

## 4. Required project acceptance (MG03)

Implement the [Reusable Business Rule Function Library](Projects/01-reusable-business-rule-function-library.md) in a separate `business-rule-lab/` workspace. Use the brief's milestones A–E, BR01–BR07, exact public function contracts and validation order. Do not copy a reference implementation. The following table preserves its nine acceptance gates. The brief governs exact details and additional tests; this is a module-level evidence index, not an alternative rubric.

| Project gate | Required evidence | Status |
|---|---|---|
| AC01 — Requirements and design | BR01–BR07 mapped to functions and tests; contracts and trace completed. | Pending |
| AC02 — Correct quote | Q01–Q14 exact outputs and types; default and parameter kinds verified. | Pending |
| AC03 — Reusable policy | P01–P06 and additional closure/default independence tests pass. | Pending |
| AC04 — Batch semantics | P07–P10 pass; original list unchanged; all invalid inputs prevalidated; failure stops dispatch. | Pending |
| AC05 — Failure contracts | N01–N20 and additional boundary tests pass in normal and optimized modes; no assertions used to enforce caller input. | Pending |
| AC06 — Effect boundary | Import and pure calls silent; exact adapter output and status observed; review finds no hidden mutable global dependency. | Pending |
| AC07 — Engineering review | Both source versions pass unchanged baseline tests; meaningful diff reviewed; at least four behavioral defects detected and restored. | Pending |
| AC08 — Reproducibility and safety | Actual environment, commands, exit codes, bounded synthetic inputs, evidence; no secrets, network or unnecessary packages. | Pending |
| AC09 — Independent mastery | Unaided unseen rule; reviewer cases checked; technical defense and no unsupported claims. | Pending |

All 44 acceptance-case groups (14 Q + 10 P + 20 N) must be accounted for. A group can contain multiple checks; do not interpret 44 as the required number of test methods. Include the additional cases specified by the brief. Repeated calls must agree for deterministic admitted inputs and trusted contract-compliant policies; a stateful arbitrary callback need not be deterministic. Caller-owned data remains unchanged. Preserve full prevalidation before callback dispatch, stop on failure, and do not claim callback effects can be rolled back. Pass AC01–AC08 before attempting the unseen rule for AC09.

### 4.1 Run and reproduce

From the learner workspace after writing the files, execute with the same recorded interpreter:

```text
python --version
python -m unittest -v
python -O -m unittest -v
python quote_demo.py
python -c "import order_rules; import quote_demo"
```

Record exit status, test methods and subtest failures, skips and actual stdout/stderr. Zero discovered tests or a missing required case is not a pass. The brief's fixed demo expects `subtotal=5000 discount=250 shipping=0 total=4750` followed by a newline, exit 0; the import command expects no output, exit 0. These are expected results, not observed learner execution. Verify adapter failure output/status using the brief; verify silence of pure functions as well as imports. Use `unittest` assertion methods and explicit caller validation in both modes. The optimized run does not establish universal correctness. If a command fails, inspect the environment and test discovery before interpreting a business-rule failure.

### 4.2 Regression protection and debugging (MG04)

Capture an actual baseline source revision and test identifier (hash or immutable copy). State the behavior being preserved; make one small justified readability or duplication improvement. Run the unchanged suite against both revisions in normal and optimized modes. Inspect the diff. New tests may be added separately with a requirement-based reason; do not change existing expected values to match defective behavior.

Perform the project brief's independent failure drill: choose at least four of its listed behavioral defects, **including premature callback dispatch before full prevalidation and replacing explicit validation with `assert`**. For each, use a disposable copy, predict a detecting case, inject only one defect, observe a meaningful failure, diagnose it, restore the source and rerun the suite. Use fresh directories to avoid stale bytecode; do not delete unrelated files. An import error or syntax error is not an acceptable substitute for a behavioral regression. If a defect survives, document the test gap and add a justified independent test before repeating. Preserve prior failed evidence.

## 5. Independent problem-solving assessment (MG05)

The actual unseen-rule attempt is the project AC09 exercise and is also evidence for the module. Do not require a second identical project solely to count it twice. The reviewer privately selects a genuinely fresh bounded rule after AC01–AC08 pass. Do not disclose implementation or withheld inputs beforehand. The following is an assessment protocol, not a supplied answer.

### 5.1 Reviewer preparation

- Specify a new deterministic integer discount policy compatible with the existing batch callable contract in the brief. Fix its accepted types, input range, units, eligibility threshold, rounding, output constraints and error behavior before assessment. Ensure all valid returned discounts satisfy the existing batch contract; do not require changing public batch code or the original pricing policy.
- Record requirements version, independent expected values and reviewer-only tests before the learner begins. Include normal, threshold neighbors, zero or another admitted boundary, invalid type/range, repeated calls, and integration with existing batch behavior. Include at least one withheld test with a justified independent oracle. Keep private tests outside the learner's files until assessment; do not let them require unstated behavior.
- Use fresh parameters or a different simple policy structure within module scope. The published practice examples are not unseen. No class, external API, package framework or advanced algorithm is needed.

### 5.2 Learner procedure

1. Restate the contract, identify assumptions, write a signature and pseudocode, predict at least one normal, boundary and invalid result before implementing.
2. Implement the function or factory unaided under the conditions in Section 2. Explain binding, captured configuration (if applicable), purity and ownership.
3. Write independent tests and run them in normal and optimized mode. Pass the new callable into the existing batch function; do not modify the batch contract. Verify correct result order, unchanged input and repeated calls.
4. Submit source, original expectations, test logs and evidence of the unchanged existing batch implementation. Allow the reviewer to run the precommitted tests and inspect the code.
5. Explain one wrong prediction or a credible counterexample to an incorrect implementation. If a defect is found, identify its cause and remediation. A corrected attempt on revealed cases alone is not a fresh independent assessment.

### 5.3 Pass criteria

All specified public and reviewer cases pass, code conforms to the stated interface, no unapproved changes or assistance occurred, expected outcomes were derived independently, and the learner explains the implementation and failure boundaries. If no reviewer or holdout is available, label the attempt **self-practice; externally verified AC09/MG05 pending**. A confirmed contract error fails the attempt even if most cases pass. Retest after remediation with a fresh rule and new withheld cases.

## 6. Technical defense and independent reasoning (MG06)

The reviewer uses the project brief's ten defense questions and a fresh short trace or repair task covering any weak areas from Section 3. The learner must demonstrate, not just assert, understanding. Oral, written or screen-based defense is acceptable with actual reviewer interaction and reproducible evidence. The same AC09 defense may satisfy overlapping checks; record the evidence once and cross-reference it.

| Defense dimension | Required observable response |
|---|---|
| Binding and scope | Explain an actual call, parameter restrictions, lookup and retained values; predict a fresh trace correctly. |
| Ownership and effects | Identify shared objects, show why the chosen code avoids unwanted mutation, explain callback trust limits. |
| Composition and correctness | Trace a quotation including integer units, discount, shipping and total; derive expected result independently; explain failure order and propagation. |
| Debugging | Reproduce a real defect or reviewer-provided bounded defect, isolate the cause, make a minimal repair and show red → green evidence. |
| Testing | Explain expected/actual separation, test boundary selection, exact type checks, `-O` and why passing tests is not proof of absence of bugs. |
| Refactoring | Show the diff, unchanged tests and preserved observable behavior; justify the improvement and discuss a limitation. |
| Engineering judgment | Explain why no hidden state, unnecessary abstraction, OOP framework or live financial use is required. Distinguish current capability from future curriculum. |

A reviewer must record a decision and rationale for each dimension. A learner who cannot explain their own code or independently diagnose a bounded defect has not passed, even if the submitted test suite is green. Correct terminology without a correct trace or demonstrated behavior is insufficient. If the learner had no initial mismatch, use a fresh erroneous variant rather than invent a failure record.

## 7. Module-level decision gates

These proposed module gates aggregate evidence without averaging away a critical deficiency. AC01–AC09 remain the project gates, not a second numerical score. Each module gate starts Pending. Mark Pass only when all its criteria have been verified; Fail when an assessed criterion is contradicted; Pending when evidence, assessment or authorization is missing. Do not use N/A for mandatory items. Optional activities do not compensate for failure.

| Module gate | Mandatory pass conditions | Evidence / owner | Initial status |
|---|---|---|---|
| MG01 — Prerequisites and readiness | Direct prerequisite and foundational preparation demonstrated; all required lessons and assessment resources available or appropriately verified. | Section 2; learner/reviewer | Pending |
| MG02 — Conceptual and practical competencies | All 17 rows in Section 3 passed with independent reasoning and practical evidence. | Lesson ledger and fresh checks; reviewer | Pending |
| MG03 — Integrated project | All AC01–AC09 passed with the original brief's required evidence. | Project files and AC ledger; reviewer | Pending |
| MG04 — Debugging and regression review | Section 4.2 fulfilled, protected tests intact, meaningful defects detected and restored; reviewer verifies evidence. | AC07 and failure drill; reviewer | Pending |
| MG05 — Independent programming | Section 5 passed including withheld case and no-AI conditions. | AC09 independent attempt; reviewer | Pending |
| MG06 — Technical defense | All Section 6 dimensions passed with actual explanation and fresh trace/repair. | AC09 defense + module gaps; reviewer | Pending |
| MG07 — Evidence and safe engineering | All required artifacts reproducible, no unsupported claims, no unauthorized action or compromised assessment integrity. | AC08, evidence ledger and independent conditions; reviewer | Pending |
| MG08 — Gap closure | All mandatory gaps remediated and reverified with fresh evidence; no unresolved required function competency. | Gap record and reassessment; reviewer | Pending |

### 7.1 Decision procedure

Use the following human-readable decision rules, in this order:

| Condition | Competency outcome |
|---|---|
| Missing, unknown or contradictory status | Correct the evidence record; do not authorize exit. |
| Any mandatory MG gate is Fail | Fail / remediation required, even if other gates are pending or passed. |
| No Fail, but at least one mandatory MG gate is Pending | Pending / not yet verified. |
| All eight MG gates Pass with actual evidence | Competency pass within the assessed module scope. |

**Formal progression is separate:** even with a competency pass, module exit requires the applicable approved gate, verified prerequisite and curriculum governance requirements, and resolution of any outstanding formal approval/freeze blockers. Record progression as Authorized only when both competency and formal requirements are satisfied. Otherwise retain Pending/Blocked and record the reason. A reviewer cannot silently waive a critical gate; any authorized curriculum exception must be recorded and must not be misrepresented as demonstrated competency. A competency fail cannot be bypassed by a governance approval.

**Non-negotiable vetoes:** incorrect critical contract; missing critical test; unexpected mutation/hidden dependency; invalid input accepted contrary to contract; premature callback dispatch; weakened or fabricated tests/evidence; unauthorized actions; assistance prohibited by assessment; inability to explain or implement independently. Confirmed failures block acceptance; suspected issues with insufficient evidence remain pending until investigated. Record the owning gate and affected evidence, not an unsupported accusation.

### 7.2 Mandatory vs optional scope

Mandatory: prerequisite readiness, every lesson competency, all nine project gates, protected regression checks, four or more required defect demonstrations, unseen independent rule, technical defense, truthful reproducible evidence and closure of required gaps. Optional: pytest beyond the lesson exposure, Git instead of a local snapshot, additional benchmark measurements, additional non-required practice variants. No advanced OOP, packaging architecture, deployment, concurrency, network service, cloud tooling or ML training is required for this gate. Standard-library test-class usage is a framework pattern, not an OOP mastery requirement. Deferred topics are not failed prerequisites unless they are necessary to an explicit current contract.

## 8. Required evidence and submission

Use [completion-evidence-template.md](../../00-Shared_Standards_and_Templates/completion-evidence-template.md), [test-plan-and-edge-case-template.md](../../00-Shared_Standards_and_Templates/test-plan-and-edge-case-template.md), [code-review-checklist.md](../../00-Shared_Standards_and_Templates/code-review-checklist.md) and [coding-exercise-template.md](../../00-Shared_Standards_and_Templates/coding-exercise-template.md) when approved versions are available. The following is a module-local fallback/index; it does not claim compliance with unavailable templates. Keep actual records in your own workspace, not by editing this curriculum file.

| Evidence ID | Required artifact / contents |
|---|---|
| E01 | Learner identifier appropriate for the review, date, prerequisite evidence, OS, interpreter version, workspace/revision, approved reference versions or missing references. |
| E02 | 17 lesson records: exact lesson, prediction/contract, independent variation, actual result, explanation, test evidence and status. |
| E03 | Project source (`order_rules.py`, `quote_demo.py`), `test_order_rules.py`, `evidence.md`, BR-to-function-to-case matrix and AC01–AC09 decisions. |
| E04 | Normal/optimized runs, exit status, discovery counts, subtest details, demo and import checks, negative and input-preservation evidence; distinguish expected from observed. |
| E05 | Baseline and refactored source/test identities, diff, protected suite logs, defect predictions, actual red/restore/green results and rationale. |
| E06 | Unseen requirements version, learner's prior design and tests, source, reviewer test custody and results (private until permitted), assessment conditions and AI-use declaration. |
| E07 | Technical defense responses and reviewer decisions, observed fresh trace/repair and limitations. |
| E08 | Gap ledger, remediation history, reassessment results, MG01–MG08 decisions and progression authorization or blocker. |

For every item record an artifact location or identifier, date, observed result, verifier, and status. Store only synthetic inputs and avoid sensitive data in logs. Use a revision or hash to identify a protected test file; a hash alone does not establish test quality. Preserve the original results when rerunning. Missing logs must be recreated by a real rerun or left pending; never manufacture them. Reviewer approval must come from an actual reviewer. A reference implementation or author-side smoke test is not learner evidence.

### 8.1 Decision record (blank template)

```text
Module: 04-Functions-Scope-and-Functional-Programming
Learner / reviewer: [record appropriate identifiers]
Assessment date and attempt: [record]
Curriculum gate revision and approval: [record or pending]
Project source / protected test identifiers: [record]
Interpreter and OS: [record]
AC01–AC09 evidence and individual decisions: [attach]
MG01–MG08 evidence and individual decisions: [attach]
Independent conditions and AI-use disclosure: [record]
Outstanding gaps / vetoes / unavailable references: [record]
Competency outcome: Pending
Formal progression outcome: Pending
Reviewer rationale and date: [record only after review]
Next action: [record]
```

## 9. Learning-gap identification, revision and reassessment

| Observed gap | Owning lessons / revision | Fresh reassessment evidence |
|---|---|---|
| Wrong parameter mapping, missing return, shared default | 01–05; trace call binding, distinguish return from print and repair defaults | New signature with valid/invalid call forms and repeated calls |
| Incorrect scope, `global`/`nonlocal`, closure or lifetime explanation | 06, 07, 11, 12; draw name/object relationships and compare factories | New closure trace and independent late-binding repair |
| Cannot use callables or choose functional operation | 08–10; compare named functions and loops with functional alternatives | New transformation, key-based ordering and empty case |
| Mutation, impure behavior or copying misconception | 13–14 and 03; snapshot input and separate effects | New non-mutating transformation with repeated-call and nested-sharing reasoning |
| Composition or validation order wrong | 15 and 01–05; restate intermediate contracts and trace failure | New small pipeline with failure before later computation |
| Weak oracle, missed boundary, `assert` used for validation | 16; derive expected values and negative cases first | Fresh table, normal and optimized runs and a meaningful failing variant |
| Regression disguised as refactor, speculative abstraction | 17; preserve baseline, inspect change, reason about observable behavior | New minimal diff with unchanged regression tests and restored defect |
| Unable to implement/explain without AI | Revisit the owning concepts; manual design and unaided exercises first | New unseen rule and fresh reviewer defense under the same independent conditions |
| Missing evidence or unavailable required references | Reproduce checks, obtain correct approved references; do not invent contents | Actual evidence and independent review of the affected requirement |

Reassessment workflow: record the failed or pending gate and concrete symptom → identify root cause (knowledge, implementation, test, environment or governance) → revisit the mapped lesson(s) → complete a new independent variation → correct the implementation or evidence → run affected and dependent checks, including the full project suite if source behavior changed → submit new evidence and reviewer decision. Keep the previous attempt. If a holdout is revealed, retire it for independent assessment and use a fresh rule/cases. An evidence-integrity problem requires a new trustworthy attempt, not just a rewritten report. Do not repeat every unrelated lesson when a targeted revision is enough; recheck all dependent contracts affected by the correction.

Use the function/OOP gap documents to distinguish current gaps from future class-based design. Classes, inheritance and object protocols belong to the later OOP module; compare function-based and class-based interfaces only after that study. A future OOP learning objective is not a reason to fail this function-level gate.

## 10. Exit and progression

The next learning module is [05-Problem-Solving-Collections-and-Algorithmic-Habits](../05-Problem-Solving-Collections-and-Algorithmic-Habits/README.md). It depends on collection knowledge, loops and reliable function interfaces. After an authorized exit, transfer your tested function design habits, key functions, ownership reasoning and regression evidence to collection processing, grouping/deduplication, data-structure choices and complexity analysis. Full exception/resource management and OOP depth belong to later modules. No stage completion or production readiness is established by this gate.

Use the [stage progress tracker](../00-Stage-1-Overview/SC01-Learning-Planning-Prerequisites-and-Progress/progress-tracker.md) and [stage completion gates](../00-Stage-1-Overview/SC02-Engineering-Verification-Sources-and-Completion/stage-completion-gates.md) when available. Keep material-design progress, formal curriculum freeze, learner practice, verified competency and authorized progression as distinct fields. Until evidence and review are supplied, all learner statuses in this document are Pending/Not assessed. If any mandatory gate or approval remains unresolved, do not record module completion or advance as though it had passed.
