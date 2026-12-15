# 00-Shared_Standards_and_Templates — README

| Curriculum metadata | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Parent stage | `02-Data Structures & Algorithms/` |
| Module | `00-Shared_Standards_and_Templates/` |
| File | `README.md` — F01 (01/15) |
| Audience | DSA beginners who have studied `01-Programming & Computational Thinking/` |
| Level | Beginner orientation → repeated engineering application → advanced evidence audit |
| Edition | v1.0 review candidate |

## 1. Purpose and scope

This module is the shared operating guide for learning Data Structures and Algorithms (DSA). It establishes a repeatable way to understand problems, choose algorithms, explain why they work, analyze resource requirements, write and test Python, learn from errors, and demonstrate independent competency. It also establishes how to record practice, assessments, and curriculum changes without misrepresenting evidence.

An algorithm is a procedure for solving a specified problem. A data structure organizes information so that required operations can be carried out. Knowing their names or copying their implementations is not enough. A reliable engineer must be able to explain why a particular implementation satisfies its contract and whether it is suitable for the intended workload.

The shared documents help answer these questions consistently:

- What exactly must be computed, and under which assumptions?
- Why is the selected solution valid? Which alternative fails and why?
- How much work and extra memory does it require as input grows?
- What independent checks support the implementation's correctness?
- When does measured performance justify a design decision?
- What has the learner actually demonstrated without assistance, and what remains to be learned?

**Scope boundary:** this README is an entry point and usage guide, not the full lesson on asymptotic analysis, correctness proofs, Python interview tooling, graph algorithms, dynamic programming, retrieval or benchmarking. Those topics are taught in their designated files and modules. Detailed template fields belong in the corresponding F02–F15 documents. At orientation, focus on the method and small examples; revisit the standards as your knowledge increases.

### 1.1 Learning outcomes

After studying this file, you should be able to:

1. Distinguish a standard, template, instance, evidence artifact and completion gate.
2. Locate and classify all 15 shared files and decide when each is useful.
3. Follow the learning sequence without confusing directory order, authoring order and prerequisite order.
4. Create a small problem record and connect design, proof, cost, tests and error records through a single problem ID.
5. Distinguish mathematical justification, expected outputs, observed execution and empirical measurement.
6. Identify missing evidence, use status labels honestly, and explain how to complete an independent readiness check.

Later, use the same skills to compare two implementations under constraints, review an assessment, and audit a capstone for traceability.

## 2. Prerequisites and readiness

Completion of the preceding stage is assumed for teaching purposes, not measured here. Refresh the following skills rather than repeating entire Python lessons. Module numbers in this table refer to the **preceding stage**, not DSA.

| Upstream module | Skill reused | Quick readiness check |
|---|---|---|
| 01 Computational Thinking and Program Design | Problem decomposition, contracts, pseudocode, dry runs, invariants | Describe how to search a three-element list. |
| 02 Python Core Language and Data Types; 03 Control Flow and Iteration; 04 Functions Scope and Functional Programming | Lists, sets, dictionaries, equality, loops, functions and mutation | Write a function and predict its result for empty input. |
| 05 Problem Solving Collections and Algorithmic Habits | Basic Big-O, collection choice and recursion | Explain the difference between one scan and comparing every pair. |
| 06 Exceptions Validation and Resource Management; 11 Python Typing and Interface Contracts | Validation, exceptions and interface assumptions | Explain why type annotations alone do not validate inputs. |
| 09 Testing and Systematic Debugging; 20 Advanced Testing and Test Architecture | Known-answer tests, regression tests, debugging and properties | Identify a failing boundary case and its expected result. |
| 14 Standard Library Toolkit; 21 Profiling Memory and Runtime Performance | Random seeds, timers, allocation measurement | Identify a timer's unit and record interpreter version. |
| 08 Modules Packages Dependencies and Code Quality; 23 Code Reading Refactoring and Code Review; 24 Modern Python Language Features and Version Compatibility | Reproducibility, code review and version awareness | Run a local test and identify the version of Python used. |
| Stage 1 shared templates and `00-Stage-1-Overview/` | Lesson, test plan, review, evidence and AI-verification conventions | Find a previous practice artifact and its evidence. |

If a check fails, refresh the relevant upstream material before attempting the corresponding standard. A failed timer check does not stop you from learning problem records. Discrete mathematics readiness (sets, predicates, induction, sums, logarithms and simple probability) is checked separately in DSA `00-Stage-3-Overview/`. You are not expected to prove an advanced greedy or dynamic programming algorithm at entry.

## 3. Fundamental concepts: rules, records and evidence

| Term | Meaning | Example |
|---|---|---|
| Standard | A rule or quality expectation that governs work. | Every substantial algorithm must state its input assumptions. |
| Template | A reusable structure containing fields to fill in. | A form for recording an algorithm's contract and proof. |
| Instance | One filled-in copy of a template for a specific task. | The proof record for `DSA-DEMO-001`. |
| Evidence | An artifact or observation that supports a specific claim. | A trace, a reasoned proof, test output or measured trials. |
| Completion gate | Conditions that must be satisfied before a learning milestone is recorded as complete. | Independently implement an unseen task and defend its correctness. |
| Remediation | Targeted practice to correct a demonstrated gap. | Revisit index boundaries and solve a new boundary-sensitive task. |

Think of a standard as the rules for a laboratory experiment, a template as the blank observation sheet, an instance as the completed sheet, and evidence as the actual observations and reasoning behind it. A completed form is not automatically valid evidence. For example, writing `tests passed` without running the tests does not establish a pass.

**Why standardize?** A common set of records helps reviewers compare alternatives, find faulty assumptions, reproduce failures and trace changes. The trade-off is time: documenting every trivial operation in full would slow practice. Use concise records for small tasks and detailed records when complexity, uncertainty or risk increases. Link shared evidence instead of copying it into several forms.

## 4. Exact module inventory and file selection

The following is the original project tree. F01–F15 are reference IDs only; do not rename the files or prepend these IDs to their filenames.

```text
├── 02-Data Structures & Algorithms/
│   ├── 00-Shared_Standards_and_Templates/
│   │   ├── README.md
│   │   ├── algorithm-template-and-correctness-proof-template.md
│   │   ├── applied-algorithm-benchmark-template.md
│   │   ├── brute-force-oracle-and-differential-testing-template.md
│   │   ├── complexity-and-constraint-analysis-template.md
│   │   ├── interview-mock-scorecard-template.md
│   │   ├── lesson-teaching-and-practice-standard.md
│   │   ├── online-assessment-review-template.md
│   │   ├── original-to-redesigned-migration-register.md
│   │   ├── pattern-recognition-and-counterexample-template.md
│   │   ├── problem-record-and-source-attribution-template.md
│   │   ├── python-reference-implementation-and-test-template.md
│   │   ├── readiness-rubric-and-remediation-template.md
│   │   ├── role-specific-preparation-template.md
│   │   └── spaced-repetition-and-error-log-template.md
```

| ID and exact filename | Class | Purpose and use | Primary evidence |
|---|---|---|---|
| F01 `README.md` | Navigation and governance | Start here; revisit at module exits and capstones. | Inventory map, workflow explanation. |
| F02 `algorithm-template-and-correctness-proof-template.md` | Algorithm engineering | For substantive algorithms; simple loop reasoning first, formal methods in DSA 02. | Contract, pseudocode, proof and termination. |
| F03 `applied-algorithm-benchmark-template.md` | Empirical verification | When performance measurements influence a decision; fuller use after DSA 01/03. | Comparable workloads, environment, raw timing and memory results. |
| F04 `brute-force-oracle-and-differential-testing-template.md` | Independent verification | Compare a candidate to a simple reference on bounded inputs; use throughout algorithm practice. | Expected outputs, oracle comparisons, regression cases. |
| F05 `complexity-and-constraint-analysis-template.md` | Cost analysis | Analyze candidate work, memory and constraints; formal study in DSA 01. | Cost derivation, assumptions, resource decision. |
| F06 `interview-mock-scorecard-template.md` | Assessment | Authorized mock interviews; revisit in DSA 35–38. | Observed behavior, scores and corrective practice. |
| F07 `lesson-teaching-and-practice-standard.md` | Instructional policy | Use from entry to guide every lesson and its practice. | Objectives, teaching sequence and mastery tasks. |
| F08 `online-assessment-review-template.md` | Assessment | Review authorized practice or permitted real assessment feedback; DSA 34. | Failure classification, local reproduction and reattempt. |
| F09 `original-to-redesigned-migration-register.md` | Curriculum administration | Only for curriculum mapping or approved changes. | Versioned inventory, mapping evidence, unresolved items. |
| F10 `pattern-recognition-and-counterexample-template.md` | Algorithm engineering | Choose patterns using structural conditions rather than keywords. | Candidate conditions, valid counterexamples, selection rationale. |
| F11 `problem-record-and-source-attribution-template.md` | Provenance and practice | Start with the first problem; maintain attempt history. | Stable ID, source permissions, contract and linked attempts. |
| F12 `python-reference-implementation-and-test-template.md` | Implementation and verification | Implement substantive algorithms with reproducible tests. | Code revision, tests, commands, execution results. |
| F13 `readiness-rubric-and-remediation-template.md` | Mastery | Baseline self-check, every applicable completion gate and final readiness. | Observed competency, gaps and fresh reassessment. |
| F14 `role-specific-preparation-template.md` | Preparation | Target role practice; revisit in DSA 36 and 38. | Documented requirements, inferred priorities and gap evidence. |
| F15 `spaced-repetition-and-error-log-template.md` | Learning and retention | Use from the first attempt, and throughout DSA. | Error, cause, corrective action, delayed review and transfer. |

A filename in this inventory defines an intended document, not evidence that its body is already available. If a file is missing, record the dependency as pending or blocked; use the initial example in this guide provisionally, then reconcile the record against the actual template once available.

## 5. Learning order and curriculum boundaries

The file IDs reflect the original tree and are useful for tracking one-file-at-a-time development. **Study order is different:** follow the prerequisite-aware passes below. A suggested orientation effort is 8–12 hours across multiple sessions after the shared resources are available; this is a planning estimate, not a mastery deadline.

| Pass | Study order | Expected outcome |
|---|---|---|
| A — Orientation | F01 → F07 → F11 → F15 → F13 | Explain workflow, create a first record and error log, establish a baseline. |
| B — Foundational engineering | F02 → F05 → F12 → F04 → F10 → F03 | Complete a duplicate-detection packet; justify a simple loop, count work, test and understand measurement limits. |
| C — Assessment and administration awareness | F06 → F08 → F14 → F09 | Read the schemas, practise a short mock/review, distinguish inventory facts from history. |
| D — Repeated application | Applicable F records with every new module; F02/F05/F12/F04/F10 in increasing depth | Independently solve, verify and revise; use F03 if measurement matters. |
| E — Advanced and readiness | DSA 29–38; revisit F03/F06/F08/F13/F14/F15 | Complete applied workload comparisons, unseen tasks, role preparation and capstone defense. |

Do not postpone all practice until you have memorized every template. Do not demand full advanced proofs in Pass A. If F07 or another prerequisite has not yet been authored, perform the available orientation tasks and keep the dependent work pending.

### 5.1 How the eight DSA categories reuse this module

The category tree groups related concepts; it does not by itself impose learning prerequisites. The following module IDs are DSA IDs.

| Category | Module IDs | Reuse of shared standards |
|---|---|---|
| C01 — Algorithmic Foundations and Problem-Solving | 00–03 | Readiness, mathematical reasoning, contracts, cost, testing and Python toolkit. |
| C02 — Sequence, Search, Sorting and Range Patterns | 04–08, 10, 13, 14 | Boundary conventions, pattern applicability, invariants and preprocessing/update trade-offs. |
| C03 — Abstract and Advanced Data Structures | 11, 12, 15–17, 25 | Representation invariants, sequences of operations, mutation and query/update costs. |
| C04 — Graph Algorithms and Network Optimization | 18, 24 | Graph contracts, traversal/path witnesses, graph size and correctness conditions. |
| C05 — Algorithm Design Paradigms and Optimization | 09, 19–21, 23, 28 | Recursion, pruning, greedy proof obligations, DP state sufficiency and hybrid conditions. |
| C06 — Specialized Mathematical, Bitwise and String Algorithms | 22, 26, 27 | Numeric bounds, bit costs, text representation and arithmetic assumptions. |
| C07 — Applied DSA for Data, Systems and AI Engineering | 29–32 | Streaming, indexing, retrieval and scheduling; accuracy or recall as applicable alongside latency and memory. |
| C08 — Interview Preparation, Practice and Integrated Capstones | 33–38 | Mixed unseen practice, authorized assessments, role mapping, evidence and final readiness. |

The roadmap's overview directory is named `00-Stage-3-Overview/` inside C01 even though the parent directory is `02-Data Structures & Algorithms/`. Preserve this naming. Detailed prerequisite ordering belongs to the stage learning-sequence map. In particular, revisit recursion before recursive algorithms; use graph foundations before advanced graphs; study heap foundations before heap-based shortest paths and streaming top-k. Specialist depth follows the stage track boundaries, not an assumption that every specialist algorithm is mandatory for every role.

### 5.2 Stage-wide integration points

The following files live at the parent DSA stage root, not in this shared module:

| Root file | Responsibility |
|---|---|
| `README.md` | Stage entry point. |
| `core-advanced-and-specialist-boundaries.md` | Track and depth boundaries. |
| `curriculum-map.md` | Topic ownership and curriculum structure. |
| `interview-pattern-taxonomy.md` | Cross-topic pattern organization. |
| `learning-sequence-and-prerequisite-map.md` | Stage dependencies and study order. |
| `practice-bank-and-progress-tracker.md` | Consolidated practice and progress. |
| `role-wise-dsa-application-map.md` | Role-oriented application mapping. |
| `source-register.md` | Stage-level source records. |
| `stage-completion-standard.md` | Final stage acceptance requirements. |

Individual modules teach their own algorithms and reference shared templates through `completion-gate.md`, `practice-questions.md`, `pattern-and-prerequisite-map.md` and `Projects/` where those files or directories exist. A listed project is an opportunity to demonstrate skills, not evidence that the skills have been acquired. If any stage policy body is unavailable, keep its substantive requirements pending rather than inventing them.

## 6. Standard problem-solving workflow

Follow the learning loop: fundamentals → theory → simple example → guided demonstration → implementation where applicable → independent exercise → practical application → assessment → mastery verification. For a substantive algorithm, use the following workflow:

```text
F01 / F07: understand the work and learning objectives
    |
F11: record the problem, source, contract and initial attempt
    |
F10: identify candidate patterns and invalid assumptions
    |
F02: describe algorithm and correctness <--> F05: analyze cost/constraints
    |
F12: implement in Python <--> F04: independently verify
    |
F03: benchmark if evidence will change a decision
    |
F13 / F15: assess readiness, correct gaps and schedule review
    |
F06 / F08 / F14: mock, assessment review and role planning when relevant

F09: tracks approved curriculum changes separately.
```

1. **Clarify the contract.** State admissible inputs (preconditions), required result (postconditions), side effects such as mutation, and resource constraints. Clarify ambiguity before coding.
2. **Develop a baseline.** Use a direct method you can explain. Identify repeated work or an expensive operation. Select a candidate only after checking its applicability.
3. **Explain correctness.** A proof is a reasoned argument that the algorithm meets the contract for every permitted input under its assumptions. A dry run shows behavior on one input; it is useful but not a general proof. Demonstrate termination as well as correct return values.
4. **Analyze costs.** Define input size and operation-cost assumptions. Separate auxiliary memory from input and output storage. Do not confuse mathematical growth with measured seconds.
5. **Implement and test.** Keep the code consistent with the contract, proof and cost analysis. Write independently determined expected outputs. An oracle is a reference method or specification check used to judge outputs; comparing with an independent reference is differential testing. Agreement does not prove correctness if both methods share an error.
6. **Measure when useful.** Compare equivalent behavior on fair workloads. Record environment, repetitions, units, setup, input generation and memory scope. A Python allocation peak is not the same as whole-process memory or GPU memory. Do not claim a deployment budget passes without relevant measurements.
7. **Reflect and revisit.** Record failures before fixing them, identify the cause, add a regression check, and independently solve a fresh variation. Use F13 and F15 to guide remediation and delayed recall.

## 7. Shared evidence contract and record handling

A stable problem ID connects the records. For instance, `DSA-DEMO-001` identifies the same teaching problem in the contract, proof, implementation, tests and learning log. An attempt ID distinguishes revisions, and a schema version identifies which record structure was used.

### 7.1 Required and optional fields

Use this shared header as a starting point, not as a replacement for the specialized templates. R = required; O = optional. If a field is not applicable, write `N/A` with a reason. If applicable information is missing, write `Pending` with an owner and next check. Do not leave unexplained blanks in a completed record.

| Field | Requirement | Why it exists |
|---|---|---|
| Problem or record ID | R | Connects related artifacts. |
| Schema version | R | Identifies the record format. |
| Author/date | R | Establishes responsibility and history. |
| Status | R | Indicates the current state of verification. |
| Contract/input reference | R | Identifies what is being verified. |
| Artifact/evidence path | R | Makes evidence retrievable; pending if not yet created. |
| Verification method and result | R | Explains how the claim was checked, or why it is still pending. |
| Attempt ID and assistance label | R for problem attempts | Separates revisions and independent from assisted work. |
| Environment and commit or code hash | R for executed evidence; otherwise O where useful | Links execution to a particular configuration and implementation. |
| Reviewer, notes | O | Additional context; never invent approval. |

Record status vocabulary:

- `draft`: work is in progress or not yet checked.
- `checked`: stated checks have been performed and recorded; this is not formal approval or proof of mastery.
- `blocked`: a required dependency, correction or verification is outstanding; identify it and the next action.
- `approved`: the applicable acceptance conditions and authorized approval are actually documented.

Distinguish evidence types in the record: **illustrative** (example, simulation or expected result), **observed** (actual execution or performance), **derived** (reasoning under stated assumptions), and **pending** (not yet demonstrated). A worked example authored for teaching is not an independent learner attempt.

### 7.2 Reusable blank orientation record

Copy this short checklist into a practice record when starting orientation. Fill the placeholders with your own work; leave the master README and templates unchanged. For full algorithm records use F02/F04/F05/F10/F11/F12 and the other applicable files.

```markdown
# Shared-standards orientation record

- Record/problem ID:
- Schema version:
- Author/date:
- Status:
- Attempt ID / assistance:
- Source and permissions:
- Contract/input reference:
- Selected records and reasons:
- Baseline and candidate summary:
- Trace / proof / cost evidence:
- Implementation and tests (path/revision, expected and actual):
- Environment and commit or code hash (if executed):
- Verification method and result:
- Errors / remediation / next review:
- Deferred topics and reason:
- Evidence locations:
- Gate decision and outstanding work:
- Reviewer (optional):
```

### 7.3 Evidence organization

A suggested learner workspace, outside the curriculum tree, is shown below. This is optional; it does not add mandatory files to the original curriculum. Paths may be different in your repository, provided your evidence references point to the real artifacts.

```text
practice/DSA-DEMO-001/
├── problem.md
├── attempts.md
├── design-and-proof.md
├── complexity.md
├── solution.py
├── test_solution.py
├── test-results.txt
├── benchmark/              # only when needed
└── review-and-errors.md
```

Copy templates rather than overwriting masters. Preserve failed attempts, code revisions, raw measurements and correction history. When code changes, check whether its previous proof, cost and test evidence still apply; rerun affected checks and update the links. Keep sources and permissions in F11 and the stage source register. A public repository is not necessarily open-licensed; attribution does not itself grant redistribution rights. Do not store credentials, private customer data or restricted assessment material. Use synthetic inputs and bounded local execution, and review dependencies before use.

## 8. Guided practical example — DSA-DEMO-001

This small teaching example connects the records without requiring advanced DSA. It previews set-based duplicate detection; its full Python implementation, test suite and benchmarking belong to their own template files. The following trace and expected outcomes are illustrative teaching evidence, not a record of your execution.

### 8.1 Problem contract (F11)

Determine whether an ordinary finite Python list of exact integers contains two equal values at different indices. Return `True` if it does, otherwise `False`. Do not change the input. Empty and single-element lists return `False`. Negative integers and zero are allowed; the list need not be sorted. The core assumes valid inputs and no concurrent mutation. Values such as `True` (a Boolean) are outside this contract; validation at a public boundary is a separate concern.

Examples: `[2, 4, 2]` → `True`; `[2, 4, 6]` → `False`. Source: original instructional example. No external problem ID or assessment result is claimed.

### 8.2 Candidate selection (F10), design and correctness (F02)

A simple baseline compares every pair of different positions until it finds equal values. A candidate scans once while keeping a set of previously visited values. Checking only adjacent items without sorting fails on `[2, 4, 2]`, because equal values are separated. The adjacent-only rule may be valid under a sorted-input contract, which this problem does not have.

```text
seen = empty set
for each value x in the input:
    if x is already in seen:
        return True
    add x to seen
return False
```

| Step | Value | Set before step | Action | Set after step |
|---:|---:|---|---|---|
| 1 | 2 | Empty | Not found; add | {2} |
| 2 | 4 | {2} | Not found; add | {2, 4} |
| 3 | 2 | {2, 4} | Found; return `True` | Unchanged |

The set represents all prior values. As long as no duplicate has been found, those values are distinct. This property starts true for an empty prefix, is preserved when a new value is added, and makes a membership match a valid witness of a duplicate. If the finite scan ends normally, all values were distinct. This gives a simple correctness argument including termination. In Python, use `set()` for an empty set; `{}` makes an empty dictionary.

### 8.3 Cost preview (F05)

For a distinct list of length 4, the baseline compares 3 + 2 + 1 = 6 pairs. For length n, it compares n(n−1)/2 pairs in the worst case. Under a bounded-size integer unit-cost model, this gives Θ(n²) worst-case time and Θ(1) auxiliary working units. The set scan can use up to n additional entries and has expected Θ(n) time on distinct inputs under expected constant-time hashing/membership and amortized insertion assumptions. Pathological collisions can increase cost to quadratic; arbitrary-precision integer operations can also depend on bit length. Both cores can exit early on a duplicate in the first two positions. An additional validation pass changes the end-to-end cost. Formal analysis is taught in DSA 01.

For n = 100,000, the baseline may compare 4,999,950,000 pairs. That count is not a runtime in seconds. Extra storage for the set may matter under a memory limit, and the actual input, interpreter and output footprint must also be considered. Use F03 for a controlled experiment only if the choice depends on measured performance.

### 8.4 Expected test plan (F12/F04)

| Input | Expected result | Reason |
|---|---|---|
| `[]` | `False` | No pair exists. |
| `[0]` | `False` | Single position. |
| `[0, 0]` | `True` | Immediate repeat. |
| `[2, 4, 2]` | `True` | Separated repeat. |
| `[2, 4, 6]` | `False` | All distinct. |
| `[-1, 0, -1]` | `True` | Negative values allowed. |
| `[1, 2, 3, 1]` | `True` | Repeat at the end. |

Implement a direct pair-enumeration reference and the candidate separately when studying F12 and F04. Check that both return the expected Boolean and do not mutate input; compare them on small generated lists. An invalid-input test belongs to the checked boundary if one is specified. Record any actual execution output rather than copying the expected results into the actual-results field.

### 8.5 Representative completed orientation record (illustrative)

| Field | Example value |
|---|---|
| ID / schema / author / date | `DSA-DEMO-001` / `1.0` / instructional author / 15 December 2026 |
| Status / attempt | `draft` / A01, guided demonstration, not an independent learner attempt |
| Contract / source | Section 8.1; original instructional example |
| Selected records | F11 source/contract; F10 counterexample; F02 design; F05 cost; F12/F04 planned tests; F15 error review; F13 readiness |
| Baseline / candidate | Pair enumeration / set scan |
| Verification and evidence | Manual trace and reasoning in sections 8.2–8.4; code execution by learner pending |
| Artifact paths / environment | This guide sections 8.1–8.4; practice workspace, environment and revision pending learner implementation |
| Error and correction | Adjacent-only scan would miss separated repeats; record the assumption and test `[2, 4, 2]` |
| Benchmark | N/A at this orientation step; revisit F03 when comparing resource budgets |
| Deferred topics | Formal greedy proof in DSA 20; approximate retrieval benchmarking in DSA 31 |
| Next action and gate | Independently implement/test the small task and solve a fresh variation; orientation gate pending |

The record is complete as an example of how to report current information, not as an approved algorithm submission or verified learner milestone. F06/F08/F14 are not needed for this basic task, and F09 applies only to curriculum history.

## 9. Advanced use, engineering applications and trade-offs

These are illustrative engineering contexts, not a claim that every employer uses this exact documentation scheme.

| Context | Relevant question | Shared records |
|---|---|---|
| Backend cache or task queue | Does the structure preserve its contract over a sequence of operations? What happens at capacity? | F02, F04, F05, F12 |
| Data engineering deduplication | Is identity defined correctly, and is exact deduplication feasible under memory constraints? | F11, F10, F02, F05, F03 |
| ML engineering top-k selection | Is the returned result valid under tie rules, and what work is required? | F02, F04, F05, F12 |
| AI retrieval | Does an approximate method meet the specified recall and latency targets against an exact reference? | F04, F03, F05, F11 |
| AI agent and infrastructure scheduling | Are precedence and resource constraints respected? What does the workload demonstrate? | F02, F10, F03, F12 |

As problems grow, use independent operation-sequence tests, resource measurements and explicit approximation or probabilistic guarantees where relevant. Do not replace an exact requirement with an approximate one without an explicit contract change. At capstone level, a reviewer should be able to trace each acceptance claim to the appropriate artifact and revision, while the learner can explain and defend the solution without AI. More documentation is not a substitute for stronger evidence.

## 10. Common mistakes and troubleshooting

| Mistake | Consequence | Corrective action |
|---|---|---|
| Treating all files as isolated lessons | Duplicated or circular prerequisites | Follow the passes; link the actual topic owner. |
| Writing code before defining output and mutation | Solving a different problem | Restate the contract; add a valid counterexample. |
| Calling a few passing tests a proof | Unseen cases may fail | Separate general reasoning from observed checks. |
| Using the candidate to produce its own expected answers | Shared bugs go undetected | Use independent known answers and a direct reference. |
| Equating Big-O with seconds or traced allocations with total RAM | Unsupported capacity estimates | Record cost assumptions and measure the relevant resource. |
| Assuming a template exists from its name | Invented requirements or broken links | Mark blocked, identify the missing body and reconcile later. |
| Copying notes or AI output as independent work | Inflated mastery | Label assistance, inspect changes, rerun checks and solve afresh. |
| Removing failing tests or hiding errors to obtain a pass | Misleading evidence | Preserve failures and strengthen regression checks. |
| Claiming a historical migration from matching paths alone | Unsupported change history | Require historical snapshots and content evidence in F09. |
| Treating a role recommendation as a hiring requirement | Misguided preparation | Separate documented role requirements from expert inference. |

### 10.1 Independent work and authorized AI use

For learning, make an initial attempt before viewing hints or solutions. In an authorized practice setting you may request an AI critique after the attempt; label its contribution, inspect code changes, verify that tests were not removed, weakened or bypassed, and rerun relevant checks yourself. Reconstruct the solution and explain every meaningful decision without AI. During real assessments, follow the actual provider's rules and use only permitted assistance. Never obtain hidden tests, bypass proctoring, or redistribute confidential questions.

## 11. Guided and independent practice

### 11.1 Guided exercises

1. Classify all 15 files using the inventory in section 4. Explain which file governs teaching, which record stores provenance, and why F09 is separate from problem solving.
2. Trace `DSA-DEMO-001` on `[5, 6, 5]` and `[5, 6, 7]`. Identify the contents of `seen` before every processed item and the reason for each return.
3. Create a small record linking F11 → F02/F05 → F12/F04 → F15. Label unexecuted tests as pending, and explain when F03 becomes useful.
4. Examine the following example claim: “Both solutions passed the same three tests, so they are correct and will run within one second.” Explain two missing kinds of evidence.

### 11.2 Independent exercises — do not consult a solution first

- **Task A (contract and evidence):** Define a function that determines whether a target integer is present in a list. State valid inputs, output, mutation and empty-input behavior; choose relevant records, derive a baseline, trace and implement it, and verify expected and actual outputs separately.
- **Task B (changed contract):** Return the smallest index at which a value appears for the second time, or `None` if no value repeats. State how this differs from Boolean duplicate detection. Develop your own design, proof sketch and tests.
- **Task C (record choice):** Explain why a benchmark is unnecessary for demonstrating the correctness of a three-element trace, and why a curriculum migration register is unnecessary for either task above. Name a situation in which each would be appropriate.
- **Task D (intermediate/advanced revisit):** Audit two practice packets or a capstone. Find at least one missing or stale evidence link, check whether the current code matches the stated contract and cost, and record a correction. If no issue is present, document what was examined without inventing a defect.

Expected evidence: an inventory map, one independent contract/trace/test packet, a record-selection rationale, and an explanation of which topics are deferred. For the changed-contract and advanced tasks, use the relevant specialized templates once available. Assess your actual work, not this guide's example.

## 12. Completion gates and progression

### 12.1 F01 — README mastery check

Use the following checklist for the entry file. Every applicable item requires evidence; do not mark it complete merely because you have read the document.

- [ ] Locate and correctly classify all 15 filenames.
- [ ] Explain standard, template, instance, evidence and completion gate in your own words.
- [ ] Identify the difference between file-development order and study order.
- [ ] Produce a coherent initial contract, trace, expected test cases and evidence references under one ID; mark execution and unavailable templates honestly.
- [ ] Explain when a benchmark and migration register are unnecessary.
- [ ] Distinguish proof, test output and empirical measurement.
- [ ] Identify at least two topics deferred to their later owner modules.
- [ ] Independently answer the guided conceptual questions and attempt a fresh beginner problem; record any gap and next action.

If a check fails, review its section or prerequisite, correct the record and repeat using a fresh example. F01 can be studied before the remaining templates exist; completion of dependent activities must remain pending until the needed materials and evidence exist.

### 12.2 Shared-standards module orientation gate

Complete this gate only after studying the applicable shared files. This is the roadmap's proposed initial orientation standard, not a demand for advanced algorithm mastery.

| Gate | Required evidence |
|---|---|
| G1 — Navigation | Explain all 15 purposes, locate them, and state their later application points. |
| G2 — Independent engineering | On a small original task, complete contract, baseline, simple proof, cost, readable Python, known-answer tests and an oracle comparison; use F02/F04/F05/F10/F11/F12/F15. |
| G3 — Measurement literacy | Reproduce or critique a benchmark and distinguish growth, measured runtime, traced allocations and total resource limits; no production SLA required. |
| G4 — Assessment awareness | Complete an illustrative mock and OA review, distinguish simulation from execution and explain role-plan and assessment integrity limits. |
| G5 — Migration literacy | Reproduce available inventory comparisons, leave unsupported historical mappings unresolved, and explain why missing history is not a learner failure. |
| G6 — Learning and readiness | Explain a lesson plan, use F13, correct gaps and reattempt a fresh beginner problem without AI. Record discrete math readiness separately in the DSA overview. |

Pass all six applicable checks with evidence before recording orientation completion. Where necessary source materials are missing, distinguish a blocked administrative verification from a learner competency assessment; do not invent a pass. The later module gates require an unseen task and a changed-constraint variation, with proof at the appropriate depth, costs, tests and provenance. Data structures need operation-sequence checks; approximate or probabilistic algorithms need specified guarantees or quality measures. At the integrated capstone, apply the actual stage completion standard and selected track boundaries rather than inventing a replacement rubric.

### 12.3 Curriculum record integrity and maintenance

Keep the exact original names and use F09 only for evidence-backed curriculum changes. The present tree inventories identify current paths; a historical rename, removal, split or content-equivalence claim requires the corresponding prior snapshot and content evidence. Unresolved historical records stay unresolved. A file's authoring status, the learner's mastery status and the curriculum's approval status are distinct. Do not interpret one as another. Reconcile any provisional schema with the specialized template once its body is available. Review changes for impact on prerequisite links, related records and acceptance gates before approval.

## 13. What to study next

For learning, continue with F07 (`lesson-teaching-and-practice-standard.md`) as the next file in Pass A once available. Then use F11, F15 and F13 for the initial records and self-check. For file development in original tree order, F02 (`algorithm-template-and-correctness-proof-template.md`) is the next listed file; its detailed development is separate from this README. The two orders serve different purposes.

The goal is not to memorize fifteen forms. It is to become capable of solving an unfamiliar problem independently, justifying the chosen algorithm, verifying the implementation, and communicating the result with reliable evidence.
