# Practice Bank and Progress Tracker

**Parent discipline:** `02-Python Programming & DSA/`  
**Stage:** `02-Data Structures & Algorithms/`  
**Document:** Stage-level practice, evidence, retention and progress operating standard  
**File sequence:** 06 of 09  
**Audience:** DSA learner who has studied the preceding programming stage  
**Status:** Reviewed working edition; proposed learning policies, not a frozen curriculum or a record of completed learner work.

> Practice is successful when you can solve a new problem, justify the solution, verify it, and reproduce the reasoning after a delay. A large solved count, a high platform acceptance rate, or familiarity with solutions is not the same thing as mastery.

## 1. Purpose and ownership

This document shows you how to select practice, maintain traceable records, measure progress, review mistakes, schedule independent assessments and decide when to remediate. It is the stage-level control document, not a populated question bank, an interview question leak, a second copy of lessons, or an assessment solution manual. The roadmap identifies 600 planned problem slots across 13 families; those numbers describe capacity, not actual questions, a compulsory quota or your current progress.

Use the following companion files for their respective responsibilities. Links are relative to the stage directory; some targets are planned files whose bodies have not yet been authored or supplied.

| Document | Responsibility in your workflow |
|---|---|
| [README.md](README.md) | Entry readiness, diagnostic and safe learning environment |
| [core-advanced-and-specialist-boundaries.md](core-advanced-and-specialist-boundaries.md) | C/A/S/G classifications and D0–D4 depth |
| [curriculum-map.md](curriculum-map.md) | Exact topic and project paths, primary learning ownership |
| [interview-pattern-taxonomy.md](interview-pattern-taxonomy.md) | PT-01–PT-46 recognition, counterexamples, proofs and transfer |
| [learning-sequence-and-prerequisite-map.md](learning-sequence-and-prerequisite-map.md) | Prerequisites, learning passes and P0–P6 milestones |
| `practice-bank-and-progress-tracker.md` | Evidence records, practice scheduling, metrics and review |
| [role-wise-dsa-application-map.md](role-wise-dsa-application-map.md) | Role-specific selections and applied workloads |
| [source-register.md](source-register.md) | Technical research and verification register, distinct from individual problem provenance |
| [stage-completion-standard.md](stage-completion-standard.md) | Gate acceptance, critical failures, signoff and remediation |

**Owner:** `C08-Interview Preparation, Practice and Integrated Capstones/37-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems/` owns the question bank. Module 38 owns the assessment pack and final integration. Module 00 maintains the entry plan and readiness checklist. Do not populate those files as a side effect of using this document. The record templates below are proposed operational overlays; inspect the actual owner files before enforcing any original gate or template. If stricter applicable criteria exist, use them; if incompatible, record and resolve the conflict before signoff.

### 1.1 Learning outcomes

After using this guide, you should be able to:

- Identify a prerequisite-ready practice family and select a problem at an appropriate depth.
- Register a problem once, preserve its origin and distinguish variants, repeats and independent first attempts.
- Move from guided work to independent work, differential testing, transfer and delayed retention.
- Maintain append-only evidence of both successful and failed attempts, including help received.
- Compute progress with explicitly defined numerators, denominators and scope.
- Diagnose a failure, design a minimal regression case and verify a correction on a fresh task.
- Prepare valid project and assessment evidence without leaking holdouts or overstating interview readiness.

### 1.2 Start with a blank baseline

Complete the upstream diagnostic in the README and Module 00. Record Python version, execution environment, chosen route, target role if known, prerequisite gaps and available study sessions. Use a blank progress record; nothing in this document proves you have mastered any topic. Mark unassessed evidence `unknown` rather than assigning invented scores. A new record initialized as `not-started` means no evidence has been recorded in that record, not that you have never encountered the topic.

## 2. Practice bank architecture and source integrity

### 2.1 Separate five kinds of identity

| Entity | Example (illustrative) | Meaning |
|---|---|---|
| Slot ID | `PB-02-M-001` | One planned location within a family and difficulty file |
| Problem ID | `ORG-05-001` | One immutable identity for a distinct problem contract |
| Variant ID | `ORG-05-001-V01` | Linked variation with a genuinely changed contract or constraint; register as its own distinct problem if counted as a separate first attempt |
| Attempt ID | `ATT-0001` | One actual encounter, including unsuccessful or assisted work |
| Evidence ID | `EV-0001` | A particular proof, code revision, test run, gate, review or defense artifact |

IDs shown here are proposed conventions, not existing entries. A slot is not a problem; a problem can have multiple attempts; one attempt may provide evidence for several curriculum topics. A new random input to an unchanged contract is a test case, not a new problem. A renamed problem, translated statement or mirror with the same contract and solution obligations is not a new unique problem. A meaningful change (e.g. find one matching pair versus enumerate all index pairs) can justify a linked distinct problem after review. Do not count the same attempt again just because it carries multiple tags.

### 2.2 Canonical records and status

Use `Practice_Bank/problem-id-registry-and-source-manifest.md` for canonical identity, provenance, permissions and aliases. Each slot file points to registered problem IDs; each family's `pattern-coverage-and-review-log.md` references those IDs and evidence rather than copying entire records. The stage tracker aggregates unique IDs and owner-topic evidence. If a hybrid exercise belongs to multiple families, assign one primary slot; secondary family references do not occupy a second counted slot. If the bank exceeds its planned capacity, record an extension proposal rather than silently changing slot counts or original filenames.

| Slot state | Required meaning |
|---|---|
| `empty` | Planned capacity only |
| `candidate` | Problem suggested but identity, rights or contract not yet checked |
| `registered` | Identity and contract checked; provenance and allowed use recorded |
| `assigned` | Registered problem selected for a learner or assessment |
| `retired` | Removed from assignment for quality, rights, duplicate or contamination reason; retain audit history |

Do not mix slot status with learner mastery. A registered problem can be unattempted; a retired holdout may still be usable as openly tagged practice if rights and quality permit. Only count active registered/assigned slots as filled. If retired, release the active slot assignment through an append-only change; keep its historical problem ID and evidence.

### 2.3 Register external problems responsibly

1. Locate a suitable permitted original problem from an established course, textbook exercises or authorized coding platform. Public employer material can be used if its actual terms allow the intended use; never treat anonymous recalled questions as confirmed employer requirements.
2. Check the source identity, publisher, original locator, edition/version, date accessed, license or applicable terms and any third-party restrictions. An accessible webpage is not automatically licensed for copying or redistribution.
3. Preserve a link or permitted reference in the canonical problem manifest, not a wholesale copy of a restricted statement or solution. If permissions are unclear, keep it a candidate until resolved. For link-only records, write your own minimal learning notes without reconstructing protected text. For original exercises, label the authoring origin explicitly; do not claim a novel algorithm or a verified employer question.
4. Review whether the problem duplicates an existing contract; record aliases, parent variants, platform IDs, and one immutable canonical ID.
5. Verify exact input/output semantics, constraints, tie rules, mutation policy, suitable technique/depth, expected costs and acceptance evidence. Check with an independent reference or oracle where feasible. Record unresolved issues and block assignment if they affect correctness.
6. Keep learner-visible prompts separate from evaluator-only tests, tags, reference solutions and answers. Never place private interview prompts, customer data, credentials or proprietary material into a public repository.

The source register for authored educational content is not the bank's question-attribution ledger. Maintain both in their assigned locations; this instructional file intentionally contains no external research citations or external source URLs. The provenance fields are blank templates, not fabricated source records.

### 2.4 Difficulty, track and pattern are different dimensions

| Dimension | How to assign it | Example |
|---|---|---|
| Publisher difficulty | Preserve the actual label if supplied; otherwise `not-stated` | Medium on one platform need not mean Medium elsewhere |
| Local learning difficulty | Estimate relative to completed prerequisites; calibrate from independent attempts | Easy: direct technique; Medium: choose/modify technique; Hard: combine or prove a difficult constraint |
| Track | Use the exact owner lesson classification C/A/S/G | A core DP problem may be Hard; an awareness task for a specialist concept may be Easy |
| Planned depth | D1 awareness, D2 implementation, D3 mastery, D4 applied evaluation; G evidence by gate | D3 requires transfer and retention, not a difficulty label |
| Pattern tags | One primary and zero or more secondary PT IDs | Prefix hashing plus a streaming constraint |
| Assignment mode | Guided, independent, review, transfer, holdout, project | Hide tags and solution in independent/mixed modes |

The local difficulty estimate is a planning judgment, not a statistically calibrated platform equivalence. Reassess after attempts; preserve the former label and reason for any change. Do not force a role elective to become core just because a difficult problem combines it with a core technique.

## 3. Exact bank inventory and family selection

The following table preserves the 13 directory names and 39 slot filenames. All are relative to Module 37's `Practice_Bank/` directory. Each family also contains `README.md` and `pattern-coverage-and-review-log.md`. The three bank-root controls are `README.md`, `holdout-selection-and-assessment-rules.md`, and `problem-id-registry-and-source-manifest.md`. The table is a capacity manifest only; no external problem has been registered or solved by creating this guide.

| Family directory | Easy file | Medium file | Hard file | Total |
|---|---|---|---|---:|
| `01-Arrays-Strings-and-Hashing/` | `easy-025-problem-slots.md` | `medium-045-problem-slots.md` | `hard-010-problem-slots.md` | 80 |
| `02-Two-Pointers-Sliding-Windows-and-Prefix-Sums/` | `easy-015-problem-slots.md` | `medium-035-problem-slots.md` | `hard-010-problem-slots.md` | 60 |
| `03-Binary-Search/` | `easy-008-problem-slots.md` | `medium-022-problem-slots.md` | `hard-005-problem-slots.md` | 35 |
| `04-Sorting-Intervals-and-Greedy/` | `easy-012-problem-slots.md` | `medium-026-problem-slots.md` | `hard-007-problem-slots.md` | 45 |
| `05-Linked-Lists/` | `easy-010-problem-slots.md` | `medium-017-problem-slots.md` | `hard-003-problem-slots.md` | 30 |
| `06-Stacks-and-Queues/` | `easy-010-problem-slots.md` | `medium-020-problem-slots.md` | `hard-005-problem-slots.md` | 35 |
| `07-Trees-and-Tries/` | `easy-015-problem-slots.md` | `medium-035-problem-slots.md` | `hard-010-problem-slots.md` | 60 |
| `08-Heaps-and-Priority-Queues/` | `easy-007-problem-slots.md` | `medium-018-problem-slots.md` | `hard-005-problem-slots.md` | 30 |
| `09-Graphs-and-Union-Find/` | `easy-013-problem-slots.md` | `medium-035-problem-slots.md` | `hard-012-problem-slots.md` | 60 |
| `10-Recursion-and-Backtracking/` | `easy-008-problem-slots.md` | `medium-022-problem-slots.md` | `hard-005-problem-slots.md` | 35 |
| `11-Dynamic-Programming/` | `easy-012-problem-slots.md` | `medium-043-problem-slots.md` | `hard-015-problem-slots.md` | 70 |
| `12-Bit-Manipulation-and-Mathematics/` | `easy-008-problem-slots.md` | `medium-014-problem-slots.md` | `hard-003-problem-slots.md` | 25 |
| `13-Advanced-and-Mixed-Patterns/` | `easy-007-problem-slots.md` | `medium-018-problem-slots.md` | `hard-010-problem-slots.md` | 35 |
| **Total** | **150** | **350** | **100** | **600** |

The inventory contains **68 Markdown files**: 39 slot files, 26 family support files and three bank-root controls. The 600 slots are 25% Easy, 58.33% Medium and 16.67% Hard (rounded); difficulty does not define mastery.

### 3.1 Family-by-family practice plan

The owner modules below are selection guidance, not changes to the physical tree. Finish the relevant owner prerequisites and choose only techniques required for your route. Core proof and implementation exercises in Modules 01–03, foundational grid exercises in 13, and applied projects in 29–32 may be tracked in their owner modules even when there is no dedicated family directory. Use family 13 for selected mixed/advanced tasks, not to make every specialist technique mandatory or squeeze all specialist projects into interview slots.

| Family | Main owners and entry | Start here → next → transfer | Boundary / evidence to check |
|---|---|---|---|
| 01 Arrays, strings and hashing | 04 after 03 | Frequency and scan → complement, stable compaction, maximum subarray → return all matches or preserve order | Distinguish membership from enumeration; hash assumptions, duplicates, all-negative and mutation tests |
| 02 Two pointers, windows and prefixes | 05–07; 10-basic and 12-basic as required; 13 for grid variants | Half-open sums, sorted pairs → fixed/variable window → signed exact-sum or deque extrema | Prove candidate elimination and window validity; negative-value counterexample; compare all ranges |
| 03 Binary search | 08; 01/04 prerequisites | Lower/upper bound → duplicates and feasible threshold → no-feasible/all-feasible cases | Sortedness or monotone predicate; termination, boundary and per-check cost |
| 04 Sorting, intervals and greedy | 10,14,20; heap return pass when needed | Stable keys → merge/sweep → interval selection with changed objective | Prove stability if required; endpoint ties; greedy can fail on weighted objectives |
| 05 Linked lists | 11 after 04/06/09 | Walk and reverse → splice, merge, cycle → identity/restore or changed mutation policy | Preserve links, identity, sentinel and no unexpected cycle; structural oracle |
| 06 Stacks and queues | 12; monotonic return after windows | LIFO/FIFO, delimiters → next greater → window extrema | Expiry and equal-value policy; amortized reasoning; malformed input contract |
| 07 Trees and tries | 15; optional 16 after its prerequisites | Traversals and BST → path/subtree queries → prefix updates or skewed-tree alternative | BST duplicate policy, recursion depth, identity; trie electives remain elective |
| 08 Heaps and priority queues | 17; basic heap before dependent tasks | Heap operations/top-k → k-way merge, median → bounded stream or cache design | Priority ties, stale entries, output size, memory and oracle per prefix |
| 09 Graphs and union-find | 18; optional 24 | BFS/DFS, topo, DSU → shortest paths → changed weight/domain or selected network algorithm | Directed vs undirected cycles, negative-edge caveat, unreachable vertices; validate path and distance |
| 10 Recursion and backtracking | 09,19 | Base case and divide → subsets and constraint search → change pruning condition | Termination, exhaustive choice, restored state, output-sensitive cost |
| 11 Dynamic programming | 21; selected 23 | State/base cases → knapsack, sequence/grid DP → changed state or reconstruction | State completeness, evaluation order, impossible states, pseudo-polynomial bound |
| 12 Bits and mathematics | 22 core bits; selected 27 | Masks/parity → bounded signed width → combinatorics or geometry elective | Fixed vs arbitrary width, input domains, degenerate cases, exactness |
| 13 Advanced and mixed | Selected 16,22–28; cross-family and applicable 29–32 | Untagged combination → independent changed constraints → measured applied workload if selected | Both constituent prerequisites; no memorized template; distinguish exact, heuristic and approximate results |

For each family use its README to identify prerequisites, its slot files for selection, and its coverage log for mastered/weak techniques. A family is not complete because its slots are full. Conversely, a learner who can independently demonstrate every required technique, transfer and retention need not solve every optional slot. A family may contain more than one depth level; record coverage at exact owner-topic level.

### 3.2 Pattern coverage cross-index

This is a proposed selection cross-index to the 46 existing PT identifiers. The canonical pattern definitions, failure conditions and costs remain in the taxonomy. Families are primary suggestions; alternate assignments are permitted as long as IDs remain unique and prerequisites are met. The specialist rows can be fulfilled by selected owner projects instead of occupying a bank slot. All families can participate in untagged mixed sets; never show this table to a learner during a holdout.

| Pattern ID | Pattern and home modules (taxonomy) | Suggested primary family |
|---|---|---|
| PT-01 | Linear scan, frequency, hash lookup (04) | 01 |
| PT-02 | In-place compaction/partition (04,06,10) | 01 |
| PT-03 | Index placement/marking (04) | 01 |
| PT-04 | Majority voting / Kadane (04) | 01 |
| PT-05 | Prefix/suffix, difference (05,13,25) | 02 |
| PT-06 | Prefix+hash/remainder/XOR (05,28) | 02 |
| PT-07 | Two pointers (06) | 02 |
| PT-08 | Fast/slow (06,11) | 05 |
| PT-09 | Fixed / variable window (07) | 02 |
| PT-10 | At-most to exactly (07) | 02 |
| PT-11 | Binary search / answer search (08) | 03 |
| PT-12 | Merge, quicksort, selection (10) | 04 |
| PT-13 | Counting/radix/bucket (10) | 04 |
| PT-14 | Matrix/grid and simulation (13,18) | 02 |
| PT-15 | Interval merge/sweep/compression (14) | 04 |
| PT-16 | Linked transformations (11) | 05 |
| PT-17 | Stack / parsing (12) | 06 |
| PT-18 | Monotonic stack/deque (12,28) | 06 |
| PT-19 | Tree DFS/BFS/BST (15) | 07 |
| PT-20 | Trie / compressed trie (16) | 07 |
| PT-21 | Heap / top-k / k-way / median (17) | 08 |
| PT-22 | Composite cache / timestamp map (17,28,32) | 08 |
| PT-23 | BFS / multi-source / 0-1 BFS (18,24) | 09 |
| PT-24 | DFS / topo / SCC / cuts (18,24) | 09 |
| PT-25 | DSU (18,24) | 09 |
| PT-26 | Weighted shortest paths (18,24) | 09 |
| PT-27 | A*, bidirectional search (24) | 09 |
| PT-28 | MST / flow / matching (24) | 09 |
| PT-29 | Balanced tree / LCA / Euler tour (24,25) | 07 |
| PT-30 | Recursion / divide and conquer (09,10) | 10 |
| PT-31 | Backtracking / constraint search (19) | 10 |
| PT-32 | Greedy / exchange (20) | 04 |
| PT-33 | DP / memoization / tabulation (21,23) | 11 |
| PT-34 | Advanced DP / game / digit / bitmask (23,28) | 11 |
| PT-35 | Bitset/XOR/submask (22) | 12 |
| PT-36 | Fenwick/segment/sparse table (25) | 13 |
| PT-37 | Offline/Mo/meet-in-middle (25,28) | 13 |
| PT-38 | Exact string matching / KMP / Z (26) | 13 |
| PT-39 | Rolling hash / automaton / suffix (26) | 13 |
| PT-40 | Number theory / geometry (27) | 12 |
| PT-41 | Randomized/approximation/branch-bound (28) | 13 |
| PT-42 | Sketches / filters / streaming (29) | 13 / owner project |
| PT-43 | External sorting / indexes / joins (30) | 13 / owner project |
| PT-44 | Similarity / ANN / sparse retrieval (31) | 13 / owner project |
| PT-45 | Beam / top-p / tokenization (31) | 13 / owner project |
| PT-46 | DAG scheduling / queues / token bucket / cache (32) | 13 / owner project |

## 4. Practice progression: from learning to independent mastery

The goal is to retrieve and apply reasoning, not reread code repeatedly. Practicing a technique in a block helps build its initial mental model; spaced retrieval helps check whether you can recall it later; interleaving helps test your ability to choose between plausible techniques. These are learning methods, not a guarantee of success or a fixed optimal schedule for every learner. Adapt them using evidence and feedback.

### 4.1 The attempt lifecycle

```text
Prerequisite check → register/select problem → clarify contract
        ↓
Guided example (if needed) → hide solution → independent reconstruction
        ↓
Fresh independent problem: baseline → invariant/proof → optimized code
        ↓
Boundary tests + independent oracle → cost analysis → defense
        ↓
Unseen transfer → delayed fresh check → mastery evidence → gate
        ↓ if fail at any step
Minimal counterexample → owner lesson → fix + regression → fresh retest
```

Guided and independently attempted problems may be different IDs. Reconstructing a problem already seen is valuable review but is never a fresh first attempt. Use a new problem after guidance to measure independent success. Use an unseen changed-contract problem to measure transfer rather than repeating a reference solution with different constants.

| Step | What to do | Required record |
|---|---|---|
| Guided | Study an example, trace state, predict output before reading explanation; write from a blank editor with recorded help | Help level, original misconception, code/test evidence |
| Independent | Read contract only; ask allowed clarifying questions; derive baseline, constraints, optimized approach and proof; code without solution hints | Analysis/coding/testing time, assumptions, attempt ID, result |
| Review | Compare with an independent oracle and expected examples; locate first invalid state; capture minimal failing case | Failure category, regression, correction, revised evidence |
| Transfer | Solve fresh task with changed constraint without pattern tags or hints | New problem/variant ID, changed obligation, proof, result |
| Retention | Reconstruct reasoning after a delay; use a fresh check for mastery, familiar re-solve only for review | Scheduled and actual dates, outcome, evidence, next due date |

### 4.2 Fading help and recording assistance

| Assistance | Definition | Counts as independent success? |
|---|---|---|
| H0 | No solution hints, AI suggestions, tags or external problem solutions; only tools allowed by the stated policy | Yes, if all other eligibility and correctness requirements pass |
| H1 | Pattern or next-step cue, including a tutor nudging the algorithm choice | No |
| H2 | Invariant, recurrence, key data structure or pseudocode supplied | No |
| H3 | Full solution, generated code, copied code or direct debugging fix supplied | No |
| HX | Help not recorded or eligibility uncertain | No; investigate before claiming independence |

This H0–H3/HX scale is an operational convention, not an original track classification. Clarifying the problem contract and using explicitly allowed language/API documentation are not necessarily solution hints; record what was consulted. An editor with autocomplete that suggests full algorithms is assistance; disable AI tools during independent practice, holdouts and assessments. If a learner starts H0 and later accepts help, append the help event and retain the original eligible attempt in the denominator as non-success. Do not restart the timer and pretend the attempt remained independent. AI can support open learning or code review only when allowed and recorded; verify all suggestions, keep tests intact and independently defend every change.

### 4.3 Time and learning difficulty calibration

Read and clarify the statement first; then record analysis, coding and testing/defense elapsed minutes separately under an agreed policy. Record reading time separately if useful. Record all time spent after the official assessment starts according to its rules; do not redefine an employer's timing to match practice metrics. Set a bounded effort budget for practice (e.g. 20 minutes for an initial derivation, then decide whether to continue or request a recorded hint). This is optional scaffolding, not a hiring benchmark. A correct but slow solution may be a valuable learning result. A fast wrong solution is not a pass. A timeout, abandoned attempt or partial solution remains an attempt.

Choose initial tasks one technique at a time. Increase difficulty when you can explain the invariant and solve a fresh variant, not when you have memorized a specific solution. Reduce difficulty when a prerequisite is missing. Calibrate by contract complexity, constraints, number of interacting techniques, time, assistance and proof failures. For timed mixed sets, use unseen problems whose prerequisites are already in scope; don't use speed as evidence of mastery of a previously untaught technique.

## 5. Spaced repetition, interleaving and weekly execution

### 5.1 Review schedule

After a successful independent solution at date D0, the roadmap suggests checks at D+1, D+3, D+7, D+14 and D+30. These offsets are relative to the initial success date, not successive intervals to add to each previous review. Use calendar dates in a consistent local timezone. A successful early repeat does not make a delayed check due earlier disappear. Track scheduled, completed, failed, missed and superseded review events separately. A check at day 7 or later using a fresh variant is required by the proposed mastery gate; do not declare retained mastery on a same-day replay.

| Review | Example activity | Evidence |
|---|---|---|
| D+1 | Explain contract, invariant and costs without notes; re-solve short form | Recall result; errors and assistance |
| D+3 | Reconstruct from a blank editor, then compare boundary cases | Independent code and tests or remediation |
| D+7 | Fresh unseen variation of the same owner skill | Delayed transfer, proof and gate evidence |
| D+14 | Untagged mixed exercise that competes with a different pattern | Selection reasoning and counterexample |
| D+30 | Fresh delayed audit; defend alternative under a new workload | Retention status and next maintenance plan |

If a review fails, change mastery state to `remediation` for the affected topic, identify the prerequisite, correct the mistake and schedule an earlier fresh retest. Preserve past due/failed/missed checks; do not overwrite them to improve the rate. After a successful fresh independent retest, start a new review cycle and record why future checks in the old cycle were superseded. Future cancelled checks are not missed, but already due checks stay in the historical denominator. If a due check is late, record actual date and lateness; do not backdate it. A passed late review can restore current evidence when appropriate, but does not erase missed deadlines. Select dates by availability and gaps, not an assumption that exact intervals have universal scientific validity.

### 5.2 Weekly rhythm and capacity

The recommended session pattern is four learning/practice sessions, one review, one independent mixed test and one rest/buffer day. An illustrative ten-hour active study week has four hours (40%) for new content, three hours (30%) independent practice, two hours (20%) spaced review and one hour (10%) mock/analysis. These are allocations across the week, not necessarily one activity per day; adjust them to the actual schedule and prerequisite blockers. A first week may have no valid mixed test yet, so use prerequisite exercises rather than pretending to have interview-ready skills.

| Day | Suggested emphasis | Evidence |
|---|---|---|
| 1 | New technique, worked example and baseline | Contract, trace, proof draft |
| 2 | Related owner technique; fresh independent task | Attempt and tests |
| 3 | Guided gaps, then fresh problem without hints | Assistance log and corrected invariant |
| 4 | Apply or compare two techniques | Complexity and rejected alternative |
| 5 | Due spaced checks, repair weakest topics | Review and regression records |
| 6 | Untagged mixed problem / formative mock | Independent score and transfer |
| 7 | Buffer or rest | Replan if due evidence is blocked |

If due reviews exceed capacity, prioritize blocking core misconceptions and overdue retention before opening another elective. Schedule nondependent work only when the dependency map permits. A missed review is not a reason to invent completion. A role deadline may justify selecting fewer electives, not dropping mandatory core checks. The learner controls weekly time; no fixed completion duration is assumed.

### 5.3 Milestone integration

| Milestone | Bank and evidence action |
|---|---|
| P0 foundation | Diagnostic and math bridge; register plan; record contracts, proofs, complexity and toolkit evidence; start formative mocks in 02 |
| P1 linear data | Start Module 37 logging as soon as 04 practice begins; assign family 01, prefix and basic search/sort/stack tasks as prerequisites permit |
| P2 sequence and structure | Introduce families 02–08 and untagged mixed tasks after owner passes; use return passes for heap and deque variants |
| P3 graph and paradigms | Add families 09–12 and core bits; contrast greedy and DP; keep unseen graph and state-design variants |
| P4 advanced | Select approved advanced techniques; verify dependencies and record deferred electives; use family 13 for relevant hybrids |
| P5 specialist | Compare baseline against selected applied workloads in owner projects, including exact/approximate quality and resources |
| P6 integration | Complete Module 33–38 applicable gates, fresh assessments, project defense, retention audit and handoff |

## 6. Tracker data model and reusable record templates

Use separate Markdown tables or local records with stable keys. You may maintain them within the assigned owner files or private learner evidence; do not alter the original curriculum tree. Avoid placing secrets in commits, and do not expose evaluator-only records through learner access. The following schemas are blank reusable templates. Any examples elsewhere in this document are synthetic, not personal performance data. A consistent date format such as `YYYY-MM-DD` and immutable IDs make filtering and reconciliation easier. Use `unknown`/`not-measured` rather than blanks that could be interpreted as zero.

### 6.1 Route and environment register

| Field | Value to enter |
|---|---|
| Route ID and scope version | — |
| Selected role and target depth | — |
| Required C owner paths / selected A/S paths | — |
| G artifacts and project gates required | — |
| Entry diagnostic result and blocked prerequisites | — |
| Python implementation/version, OS, hardware | — |
| Test framework, permitted libraries, dependency lock | — |
| Repository commit / plan revision | — |
| Local timezone and study availability | — |
| Evidence storage and access policy | — |

Record scope changes as dated decisions, including added/removed elective paths and reason. Keep previous denominators and snapshots. The core denominator cannot shrink merely because a learner struggles with a required topic.

### 6.2 Problem identity and attribution manifest (Module 37 owner)

| Field group | Required fields |
|---|---|
| Identity | Immutable problem ID, title, aliases, parent variant, primary slot, active/retired status |
| Provenance | Original/external, author or publisher, original locator/URL, edition/version, access date, license/terms, allowed use, verification status |
| Curriculum | Exact category/module/SC/lesson path, primary/secondary patterns, prerequisites, track, planned depth |
| Difficulty | Publisher label, local difficulty and calibration history |
| Contract | Inputs, outputs, constraints, mutation, ties/order, invalid-input policy |
| Analysis | Baseline, optimized approach, expected cost assumptions, invariant/proof, rejected alternatives |
| Verification | Edge cases, independent oracle, test generator/version/seed, expected output, known limitations |
| Assessment | Visibility, exposure history, holdout eligibility and contamination flags |
| Lifecycle | Registration date, revision, deduplication decision, remediation links |

Record analysis and evaluator-only fields in a restricted record or omit them from learner-visible prompt projections. A publisher license belongs to the actual resource, not a general assumption about its host. For original exercises enter an accurate authoring origin and a local contract revision; mark external URL `not-applicable` rather than inventing one.

Compact index row:

| Problem ID | Title / locator | Slot | Owner path | PT primary / secondary | Difficulty | Depth | Rights / contract checked | Exposure |
|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — |

### 6.3 Append-only attempt history

| Attempt ID | Problem ID / revision | Learner scope | Date/time | Mode | Fresh first? | Help (start → max) | Outcome | Analysis / code / test minutes | Evidence ID |
|---|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — | — |

For each attempt include initial eligibility decision and reason; actual permitted tools; exposure/contamination; contract clarification; solution(s), code commit or result hash; proof and termination; time, auxiliary space and output cost; oracle and test commands/results; error category; confidence vs evidence; next action and next review date. Outcome labels: `pass`, `fail`, `partial`, `abandoned`, `invalidated` (with reason). `pass` denotes the specified task acceptance criteria, not automatic topic mastery. Corrections are new versioned events linked to the prior record. A test result discovered later can invalidate an apparent pass; retain the earlier outcome and record the effective revised status.

### 6.4 Topic mastery ledger

| Owner lesson path | Track | Required? | Target depth | Current depth | Status | Independent proof/code | Fresh transfer | Delayed fresh check | Gate | Blocker / next action |
|---|---|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — | — | — |

The owner path is the key, not the problem title. A problem can support multiple paths only when the evidence actually tests each skill. A single topic can require several independent tasks. Store a link to the primary evidence and the particular proof/test that demonstrates it. Never award every tag automatically. A repeated core topic has one primary mastery owner; record revisit evidence as a linked review.

### 6.5 Error and remediation ledger

| Error ID | Attempt ID | Owner path | Category | Minimal counterexample | Expected / actual | Root cause | Fix / regression | Fresh retest | Status / due date |
|---|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — | — |

### 6.6 Review and retention ledger

| Review ID | Owner / problem | Cycle ID | Anchor date | Due date | Actual date | Fresh or repeat | Help | Outcome | Evidence | Next action |
|---|---|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — | — | — |

Separate due event from actual attempt. A due event can be missed even if a later attempt eventually passes; retain both. Record cancelled future events with reason and timestamp. Do not count repeated familiar problems as fresh retention checks. For the retention metric, assign fresh checks before the due date; familiar recall reviews are separate practice records.

### 6.7 Project evidence and benchmark ledger

| Project path / criterion ID | Required? | Contract version | Code / environment | Test and proof evidence | Performance/quality evidence | Result | Critical issue | Reviewer / date |
|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — |

Store acceptance criteria individually, not only a single project percentage. For benchmarks keep workload description, sizes, distributions, seed, repetitions, exact commands, raw observations, units, setup and measurement boundary, baseline, candidate, memory measure and quality metric. Record `not-measured` when not run. If the project requires a measurement, absence is a blocker, not a zero-value result or a pass.

### 6.8 Assessment and gate history

| Gate ID / scope | Assessment ID | Blueprint version | Policy / duration | Fresh set eligibility | Score by dimension | Critical error? | Transfer | Outcome | Retest / evidence |
|---|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — | — |

Use an evaluator-only record for hidden problem IDs, generator seeds, reference solutions and grading details. The learner-facing scorecard contains feedback, permitted disclosed cases and next actions, not untouched holdout answers. Keep a separate allocation record with problem IDs, prior exposure, evaluator, assignment purpose, date, and retirement/contamination status.

## 7. Learning states and transition rules

Use the roadmap's states `not-started → guided → independent → tested → transferred → mastered`. The sequence describes evidence milestones, not a mandatory number of attempts. You can start independently when prerequisites are met, but cannot skip a required evidence obligation. D2 may be guided or independent; D3 requires retained independent transfer; D4 adds applied evaluation. `blocked`, `deferred`, `remediation`, and `awareness-complete` have separate meanings. G artifacts use their acceptance criteria, not automatic D3 scores.

| State | Minimum entry evidence | Next step |
|---|---|---|
| `not-started` | No recorded work in current ledger | Check prerequisites |
| `guided` | Explanation, dry run and supported implementation | Fresh H0 attempt |
| `independent` | Independent derivation/implementation on applicable task, with help status recorded | Test and cost audit |
| `tested` | Correct contract, independent oracle/edge tests, justified proof and costs | Fresh changed constraint |
| `transferred` | Unseen variation passed independently and defended | Delayed check and applicable gate |
| `mastered` | D3 evidence, delayed fresh success, gate passed and no critical errors | Maintain retention and apply |
| `blocked` | Unmet prerequisite, invalid source/contract or inaccessible evidence | Resolve specific blocker; continue unrelated permitted work |
| `deferred` | Noncore topic intentionally not selected; reason recorded | Reconsider if role/project changes |
| `remediation` | Failed test, transfer, review or gate; misconception identified or under investigation | Correct, add regression and fresh retest |
| `awareness-complete` | D1 explanation, purpose, limitations and counterexample demonstrated | Stop if unselected, or plan deeper study |

Never mark required core `deferred`. Do not regress all topics in a module indiscriminately when one fails; identify the affected owner and any dependent evidence that is no longer trustworthy. A failed delayed check removes current mastery credit until corrected, but does not erase the previous pass record. An unresolved source or assessment integrity issue is a blocker, not necessarily a learner misunderstanding. The formal stage completion standard owns final approval.

## 8. Progress metrics and denominator policy

Report a snapshot date, route version, data cutoff, scope, numerator/denominator and missing records. A percentage is a ratio of specific evidence, not probability of hiring or readiness for production. If the denominator is zero or unknown, report `N/A` with reason; never coerce it to 0% or 100%. If a roster is defined and no evidence is recorded, report zero *verified credits* with an explicit unassessed status. Do not round before checking a threshold.

### 8.1 Definitions and examples

| Metric | Numerator / denominator | Guardrail |
|---|---|---|
| Core topic coverage | Currently mastered required owner entries / all required owner entries | No credit for reading, repeats or unresolved critical failures; report denominator version |
| Classified file coverage (optional) | Mapped or authored files / relevant file roster | Separate authoring progress from learning; 554 SC files is not mastery denominator |
| Bank utilization | Active filled slots / 600 planned slots | Count only unique canonical primary assignments; not solved count |
| Unique practice volume | Distinct canonical problems actually attempted | Report repeats and variants separately; no completion threshold implied |
| Independent success | Correct unassisted eligible first attempts / all eligible first attempts | Attempt must be fresh and intended independent at start; hints, partial, failure and abandonment stay in denominator; exclude repeats and already exposed tasks |
| Constraint efficiency | Independent evaluated tasks accepted within justified time/space budgets / independent evaluated tasks | Unmeasured or unjustified tasks are reported separately; don't treat platform acceptance alone as efficiency |
| Transfer | Passed unseen assigned variants / assigned unseen variants due by cutoff | Include fail, partial and missed; no future assignments; contamination invalidates assessment and requires replacement |
| Retention | Successful fresh delayed checks due by cutoff / scheduled fresh delayed checks due by cutoff | Include missed/fail; record late passes separately for on-time reporting; no credit for familiar replay |
| Debugging | Recorded root cause, failing case, fix and regression evidence | Evaluate each requirement; don't equate speed to debugging competence |
| Project completion | Passed required criteria / all required criteria for selected project | No project pass with failed/missing essential criteria or unresolved critical issue |
| Interview readiness | Applicable rubric + independent mocks and follow-up | Report actual score and critical conditions; not employer hiring probability |

For transfer and retention use a fixed due-event roster as denominator. A contaminated due event is recorded as invalidated/not verified, not as a successful or magically removed attempt; schedule a fresh replacement and report its result separately. A future cancellation made before its due date can be excluded with recorded reason; never retroactively delete an event due by the snapshot. Report both eventual success as of cutoff and on-time success for reviews if useful. For first attempts later found ineligible due to previously unseen exposure records, preserve the historical entry, revise eligibility with documented reason and report exclusions; do not hide H1–H3 use by relabeling an eligible failure as ineligible.

### 8.2 Core denominator — proposed owner-entry convention

The roadmap has 252 C-coded SC files, 121 A, 89 S and 92 G (554 total). Three C-coded entries in M25 repeat M05 static/difference fundamentals; the general core route demonstrates those in M05. Use **249 required primary core file entries** as the initial owner-based proxy (252 − 3), with the exact exclusions below. This is not a claim that 249 mathematically distinct algorithms or skills exist; some entries teach proof, Python semantics or reasoning, and repeated concepts may occur elsewhere. It is a stable proposed accounting unit for the supplied roadmap. If the actual lesson bodies establish other genuine duplicates or stricter requirements, revise the roster explicitly after review and keep both denominator versions. A revisit does not add mastery credit and a required core preview must still demonstrate its owner obligation at the appropriate point.

| Excluded revisit in Module 25 | Primary evidence location |
|---|---|
| `SC01-Range-Query-Fundamentals-and-Prefix-Difference-Arrays/01-range-query-problem-fundamentals.md` | M05 SC01: prefix/suffix, range boundaries and static query contract |
| `SC01-Range-Query-Fundamentals-and-Prefix-Difference-Arrays/02-prefix-sums-for-range-queries.md` | M05 SC01: prefix sums |
| `SC01-Range-Query-Fundamentals-and-Prefix-Difference-Arrays/03-difference-arrays-and-range-updates.md` | M05 SC04: difference arrays |

Module 22's six C-coded lessons remain required despite its advanced base label. Advanced/specialist selections use their own explicit roster and denominator; awareness credit is reported separately from D3/D4. G requirements are tracked by artifact/gate rather than blended into core percentages. The following module roll-up gives the available roster counts; it does not assign learner scores. Appendix A supplies exact owner keys for the 249 core entries. The source inventory remains authoritative for path names.

| Module | C-coded files | Primary core entries | A | S | G |
|---|---:|---:|---:|---:|---:|
| `00-Stage-3-Overview/` | 0 | 0 | 0 | 0 | 10 |
| `01-Complexity-and-Big-O/` | 15 | 15 | 1 | 0 | 0 |
| `02-Coding-Interview-Method-and-Correctness/` | 14 | 14 | 0 | 0 | 3 |
| `03-Python-Interview-Coding-Toolkit/` | 16 | 16 | 0 | 0 | 0 |
| `04-Arrays-Strings-and-Hashing/` | 17 | 17 | 2 | 0 | 0 |
| `05-Prefix-Suffix-and-Cumulative-Patterns/` | 9 | 9 | 1 | 0 | 0 |
| `06-Two-Pointers-and-Fast-Slow-Patterns/` | 9 | 9 | 1 | 0 | 0 |
| `07-Sliding-Window-and-Contiguous-Range-Patterns/` | 5 | 5 | 5 | 0 | 0 |
| `08-Binary-Search-and-Monotone-Feasibility/` | 9 | 9 | 4 | 0 | 0 |
| `09-Recursion-and-Divide-and-Conquer/` | 9 | 9 | 0 | 0 | 0 |
| `10-Sorting-Selection-and-Partitioning/` | 12 | 12 | 3 | 0 | 0 |
| `11-Linked-Lists-and-Pointer-Manipulation/` | 11 | 11 | 3 | 0 | 0 |
| `12-Stacks-Queues-Deques-and-Monotonic-Structures/` | 14 | 14 | 2 | 0 | 0 |
| `13-Matrices-Grids-and-Simulation/` | 8 | 8 | 0 | 1 | 0 |
| `14-Intervals-Sweep-Line-and-Ordered-Collections/` | 8 | 8 | 3 | 0 | 0 |
| `15-Trees-Binary-Search-Trees-and-Traversal-Patterns/` | 15 | 15 | 4 | 0 | 0 |
| `16-Tries-Prefix-Trees-and-Compressed-Tries/` | 0 | 0 | 3 | 3 | 0 |
| `17-Heaps-Priority-Queues-and-Data-Structure-Design/` | 11 | 11 | 9 | 0 | 0 |
| `18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/` | 20 | 20 | 0 | 0 | 0 |
| `19-Backtracking-and-Combinatorial-Search/` | 10 | 10 | 2 | 0 | 0 |
| `20-Greedy-Algorithms-and-Optimization/` | 11 | 11 | 1 | 0 | 0 |
| `21-Dynamic-Programming-Foundations-and-Core-Patterns/` | 20 | 20 | 2 | 0 | 0 |
| `22-Bit-Manipulation-and-Bitwise-Algorithms/` | 6 | 6 | 6 | 0 | 0 |
| `23-Advanced-Dynamic-Programming-and-State-Space-Optimization/` | 0 | 0 | 9 | 3 | 0 |
| `24-Advanced-Graph-Algorithms-and-Tree-Structures/` | 0 | 0 | 18 | 7 | 0 |
| `25-Range-Query-Data-Structures/` | 3 | 0 | 10 | 4 | 0 |
| `26-String-Algorithms-and-Text-Search/` | 0 | 0 | 6 | 8 | 0 |
| `27-Math-Number-Theory-Combinatorics-and-Geometry/` | 0 | 0 | 9 | 3 | 0 |
| `28-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms/` | 0 | 0 | 17 | 4 | 0 |
| `29-Probabilistic-Streaming-and-Advanced-Data-Structures/` | 0 | 0 | 0 | 15 | 0 |
| `30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/` | 0 | 0 | 0 | 13 | 0 |
| `31-Similarity-Search-Retrieval-and-AI-Algorithms/` | 0 | 0 | 0 | 17 | 0 |
| `32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/` | 0 | 0 | 0 | 11 | 0 |
| `33-Interview-Pattern-Recognition-and-Constraint-Driven-Selection/` | 0 | 0 | 0 | 0 | 15 |
| `34-Online-Assessments-and-Implementation-Debugging/` | 0 | 0 | 0 | 0 | 14 |
| `35-Live-Coding-Interviews-and-Follow-Up-Variations/` | 0 | 0 | 0 | 0 | 13 |
| `36-Company-and-Role-Specific-Interview-Preparation/` | 0 | 0 | 0 | 0 | 13 |
| `37-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems/` | 0 | 0 | 0 | 0 | 12 |
| `38-DSA-Capstones-and-Final-Interview-Readiness/` | 0 | 0 | 0 | 0 | 12 |
| **Total** | **252** | **249** | **121** | **89** | **92** |

### 8.3 Worked synthetic dashboard

Suppose an illustrative learner has 60 mastered owner entries out of 249, 12 correct H0 first attempts out of 20 eligible starts (including two that later received hints and one abandoned), 9 efficient results out of 15 evaluated independent tasks, 4 passed out of 6 due unseen transfers, 6 successful out of 8 due fresh retention checks (one pass was late), and 7 out of 8 project criteria passed but an essential criterion failed. Then:

| Metric | Calculation | Interpretation |
|---|---|---|
| Verified core credit | 60/249 = 24.10% | 189 owner entries remain unverified/not mastered |
| Independent success | 12/20 = 60% | Keep unsuccessful and assisted eligible starts in denominator |
| Constraint efficiency | 9/15 = 60% | Report how many additional tasks were not evaluated |
| Transfer | 4/6 = 66.67% | Two due assignments have no passing evidence |
| Eventual retention | 6/8 = 75% | One passing check was late; two have no pass |
| On-time retention | 5/8 = 62.5% | Deadline compliance is distinct from eventual retained skill |
| Project criteria | 7/8 = 87.5% | Project gate still fails because essential criterion failed |

These invented numbers illustrate metric behavior only. They are not your results. Report performance by family, topic, route and assessment mode; never average percentages with different denominators without defining a weighted aggregation. Do not produce an overall DSA score by averaging bank capacity, interview score and core mastery.

### 8.4 Snapshot template

| Snapshot field | Actual entry |
|---|---|
| Date/time and route version | — |
| Learner assessment status | Not assessed in this document |
| Core mastered / 249 proposed owner entries | — / 249 |
| Selected advanced D2/D3 credit / selected roster | — |
| Selected specialist D3/D4 credit / selected roster | — |
| Awareness and G gates | — |
| Active filled bank slots / 600 | — / 600 (population not inspected) |
| Unique attempted / repeated / assisted | — |
| Independent success numerator/denominator | — |
| Constraint efficiency and unmeasured | — |
| Due transfer and retention; on-time vs eventual | — |
| Project required criteria and critical blockers | — |
| Interview evidence and current gate | — |
| Next 3 owner skills / actions | — |

## 9. Testing, error analysis and benchmark discipline

### 9.1 Design tests before trusting a solution

A test checks particular cases; it cannot by itself establish correctness for every valid input. A proof addresses all inputs under the contract, while tests expose implementation mistakes, boundary failures and mismatches between proof and code. Use independent expected examples, a simpler reference oracle, properties and adversarial cases. Differential testing compares two implementations on the same input; if both share the same misunderstanding they can agree and still be wrong. Use small exhaustive domains when practical, seeded random tests and a minimal regression for every bug. Record interpreter, seed, generator and input cases because random sequences or APIs may change across versions. Use synthetic data and bounded sizes.

| Input family | Cases to select where applicable | Check |
|---|---|---|
| Sequences and hashing | Empty, singleton, duplicates, all equal, sorted/reverse, negatives, zero, extreme valid keys | Contract, no accidental mutation, multiset/order, duplicate counts |
| Search and ranges | Empty half-open interval, missing target, first/last occurrence, all-true/no-true predicate, nonmonotone counterexample | Boundary, termination, precondition |
| Nodes and trees | Empty, singleton, skewed, shared identity where allowed, cycle, duplicate key policy | Links, visited identity, structure, traversal and restoration |
| Graphs | Unreachable, disconnected, directed cycles, self-loops, duplicate edges and appropriate weights | Path validity, distance, cycle and domain handling |
| Recursion, DP and backtracking | Small exhaustive input, impossible state, empty base case, repeated states, ties and large bounded recursion | Termination, state coverage, no reuse or accidental mutation |
| Applied workload | Cold/warm, skew, burst, empty stream, bounded resources, quality baseline, failure policy | Exact vs approximate contract, throughput, latency, memory, documented limits |

For invalid inputs, follow the contract: reject, return a sentinel, or declare them out of domain. Do not impose undocumented behavior as a hidden test. Keep correctness tests separate from benchmark runs. A code submission accepted by an online judge does not automatically establish its proof, cost model, independent authorship or ability to handle follow-ups.

### 9.2 Failure taxonomy and correction process

| Error category | Common symptom | Corrective exercise |
|---|---|---|
| Interpretation | Solves existence instead of enumeration, ignores tie order | Restate contract and construct two examples that distinguish outputs |
| Pattern | Uses ordinary variable window for signed exact-sum | Produce a minimal counterexample; compare prefix hashing and window prerequisites |
| Invariant | Hash lookup includes current element when only earlier values count | Trace seen prefix, initialization, maintenance, termination |
| State | DP omits used resource or graph visited state omits key/budget | Write full state and distinguish two histories that collapse incorrectly |
| Boundary | Off-by-one, empty input, missing sentinel | Enumerate small domains and verify half-open bounds |
| Mutation | Aliased rows, lost linked references, backtracking state not restored | Copy input before execution; assert original structure and postconditions |
| Complexity | Hidden slicing, sorting or output cost; unbounded stale entries | Count primitives, auxiliary/output memory, benchmark growth with same contract |
| Environment | Wrong interpreter, unavailable API, recursion limit, nondeterministic setup | Reproduce with actual version, minimal harness and recorded dependencies |
| Communication | Cannot justify a choice or describe a changed constraint | Explain baseline, invariant and rejected alternative aloud without notes |
| Test design | Shared bug in oracle, only happy path, removed failing tests | Independent oracle, adversarial examples, mutation check and regression |

Process: capture the original failure → minimize the counterexample without changing its validity → identify owner lesson → explain why the old reasoning fails → correct contract/code/proof as needed → add a regression and rerun old tests → independently solve a fresh variant → retest the gate → schedule delayed review. Keep both the old and corrected revisions. A fix supplied by someone else is useful instruction, not an H0 retest. Never remove a test just to obtain a passing result; if the test itself was wrong, document the contract evidence and corrected test.

### 9.3 Worked original practice record — signed subarray counts

`ORG-05-001` is the illustrative original exercise identified in the roadmap; it is not an external interview question or a populated slot. Owner: M05 SC02, `03-prefix-sum-with-hash-map-and-subarray-counts.md`; primary PT-06. Input is a finite list of bounded signed integers and integer target k; return the number of nonempty contiguous subarrays whose sum equals k; do not mutate input. The baseline examines every starting point and accumulates the sum as the endpoint advances. The optimized approach uses prefix-sum frequencies.

For `xs=[1,-1,1]`, k=1, the matching half-open intervals are [0,1), [0,3), [2,3). Output 3. Let P[j] be sum of the first j values. A subarray [i,j) has sum P[j]−P[i]. Before processing endpoint j, the frequency map contains exactly P[0] through P[j−1]. Count earlier values P[j]−k, then add P[j]. Initialization includes P[0]=0. Each nonempty valid subarray corresponds to one earlier prefix and is counted once; iteration ends after n endpoints. Counting after insertion incorrectly counts an empty range when k=0. Example minimal regression: `[0]`, k=0 must return 1, not 2.

For bounded arithmetic and expected constant-time hash operations: the incremental baseline is Θ(n²) time, O(1) auxiliary space; the optimized algorithm is expected Θ(n) time and O(n) auxiliary space in the worst number of distinct prefixes. The number of output matches can be quadratic, but a count is a scalar; actually emitting every matching interval requires output-sensitive work. Python integers may grow in bit length, and hash costs are not an unconditional worst-case constant. Negative elements invalidate an ordinary nonnegative-sum shrink rule: `[4,-3,2]` contains a full sum-3 range even though the first value exceeds 3.

The following original teaching example illustrates differential testing. It is open practice, not a hidden assessment. Save only the Python block as a local scratch script and execute with normal Python (not optimized `-O`, since assertions are used here).

```python
from itertools import product
from random import Random


def count_baseline(xs, k):
    total = 0
    for i in range(len(xs)):
        running = 0
        for j in range(i, len(xs)):
            running += xs[j]
            total += running == k
    return total


def count_prefix(xs, k):
    seen = {0: 1}
    prefix = total = 0
    for x in xs:
        prefix += x
        total += seen.get(prefix - k, 0)
        seen[prefix] = seen.get(prefix, 0) + 1
    return total


def run_checks():
    examples = [([], 0, 0), ([0], 0, 1), ([1, -1, 1], 1, 3),
                ([4, -3, 2], 3, 1), ([0, 0], 0, 3)]
    for xs, k, expected in examples:
        assert count_baseline(xs, k) == expected
        assert count_prefix(xs, k) == expected
    exhaustive = 0
    for size in range(6):
        for values in product((-1, 0, 1), repeat=size):
            for k in range(-5, 6):
                xs = list(values)
                before = xs.copy()
                assert count_prefix(xs, k) == count_baseline(xs, k)
                assert xs == before
                exhaustive += 1
    rng = Random(606)
    for _ in range(200):
        xs = [rng.randint(-10, 10) for _ in range(rng.randrange(16))]
        before = xs.copy()
        k = rng.randint(-20, 20)
        assert count_prefix(xs, k) == count_baseline(xs, k)
        assert xs == before
    return len(examples), exhaustive, 200


if __name__ == "__main__":
    print("known, exhaustive, randomized:", run_checks())
```

Expected case counts are five explicit examples, (1+3+9+27+81+243)×11 = 4,004 exhaustive input-target pairs, and 200 randomized cases. These counts are derived from loop bounds; run the script to obtain your own execution evidence. They are not a number of learner-solved questions or a proof of correctness. The test generator is public; an evaluator must choose fresh independent variants, not reuse it as a secret holdout.

An illustrative tracker entry for an assisted attempt on this exercise: `ORG-05-001 | M05 SC02 | H2 | invariant wrong: update before count | regression [0], k=0 | next review D+1 | remediation`. This is the roadmap's type of example, not an actual learner attempt. Correct the update order, explain why the invariant excludes empty ranges, and ask for a fresh changed contract (such as returning actual matching intervals under an output limit) to verify transfer. Treat that follow-up as exposed after reading this document; it cannot be used as an unseen assessment for its reader.

### 9.4 Reproducible performance evidence

Benchmark only after correctness tests pass. Define a shared workload and baseline/candidate contracts. Compare growing input sizes and relevant distributions (e.g. repeated vs diverse keys). Record Python implementation/version, OS, hardware, seed and generator; fix input preparation and mutation policy. Use `timeit` for small isolated code or `perf_counter` for end-to-end elapsed duration; use repeated measurements, preserve raw values and report median/spread with context (for microbenchmarks also inspect minimum as an estimate of low-interference execution). Explicitly state whether setup, copying, allocations, output consumption and garbage collection are included; `timeit` disables GC by default during timing unless enabled in setup. Do not benchmark a generator without consuming its required output. Time and memory are distinct experiments when tracing overhead changes timing. `tracemalloc` measures traced Python allocations, not necessarily process RSS, native allocations or GPU memory. In applied workloads include quality and correctness, not latency alone; use exact baselines when appropriate. Never convert Big-O into a fixed online judge time guarantee.

Benchmark record template:

| Workload / size / seed | Algorithm / version | Setup and copies | Repetitions / raw times and units | Median / spread | Peak memory method and units | Output/quality check | Limitations |
|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — |

No benchmark timing numbers are provided here: the learning task is to produce actual measurements in your environment, not fabricate a universal speedup. Compare against the owning module's benchmark requirements and shared template before claiming acceptance.

## 10. Holdout integrity, assessments and gate workflow

### 10.1 Separate open practice from independent measurement

An unseen problem is one whose contract/solution has not been exposed to the learner; an unseen test case is a new input for a contract that may already be familiar. These are different. Holdout assessment requires fresh problem contracts or genuine changed obligations plus independent tests; merely hiding a familiar example's input does not establish transfer. Keep reference implementations, pattern tags, grading answers, generator seeds and holdout allocation separate from learner-visible resources. An evaluator should choose a set after checking learner exposure; generated variants must be reviewed for correctness and novelty, not accepted merely because generated by AI. Holdouts must cover skills within the selected route and valid contracts. If studying alone, use a separate evaluator or fresh authorized material not previously read; label self-evaluation honestly when independence cannot be established.

| Control | Procedure |
|---|---|
| Before assignment | Fix scope, prerequisites, duration, allowed tools, grading rules and fresh eligibility; reserve disjoint IDs; keep answer data separate |
| During | Use clean editor and permitted documentation; no AI or unauthorized assistance for independent gates; record all clarification/help and disruptions |
| After | Preserve original submission; run contract-valid tests; grade proof, cost, code and communication; disclose feedback without leaking other holdouts |
| Contamination | Log prior exposure or leaked solution; invalidate independence credit; retire from hidden pool and allocate a fresh equivalent, retaining history |
| Retest | Correct owner gaps, then use a distinct fresh problem or equivalent-depth set; never reclassify old solution as new independent pass |

The roadmap suggests durations such as 45 minutes for a single task and 90 minutes for a mixed set. Agree them before starting; they are internal examples, not universal hiring requirements. Do not force time budgets on untimed entry diagnostics or confuse formative learning with final independent evaluation.

### 10.2 Module 38 assessment pack manifest

The following nine filenames are relative to `C08-Interview Preparation, Practice and Integrated Capstones/38-DSA-Capstones-and-Final-Interview-Readiness/Assessment_Pack/` and preserve their assigned purposes. Actual contents are not supplied; the workflows below are proposed overlays, not assertions about those files' implemented assessments.

| Exact file | Assigned responsibility |
|---|---|
| `README.md` | assessment workflow and evaluator/learner boundaries. |
| `core-topic-gate-schedule.md` | milestone schedule and required competency checks. |
| `diagnostic-baseline.md` | entry and initial gap evidence. |
| `followup-variation-bank.md` | unseen constraint changes and transfer defense. |
| `live-mock-interview-blueprints.md` | structured interactive mock, permitted hints and rubric. |
| `online-assessment-blueprints.md` | timed independent harness and hidden test design. |
| `readiness-evidence-and-retest-log.md` | immutable evidence, failures, corrective action and fresh retests. |
| `role-specific-mock-selection.md` | role/level-specific selection from dated evidence. |
| `untagged-mixed-assessment-blueprints.md` | mixed core and chosen elective prompts without pattern tags. |

### 10.3 Gate scoring and critical conditions

Use the completion standard for final rules. The roadmap's proposed 100-point rubric is reproduced here as a working scorecard for tracking, not a new competing policy. Do not award points based on reading or bank slot count.

| Dimension | Maximum | Score / evidence |
|---|---:|---|
| Contract and problem model | 10 | — |
| Data structure/algorithm choice and reasoning | 15 | — |
| Correctness and termination | 20 | — |
| Python implementation | 15 | — |
| Complexity and resource costs | 15 | — |
| Testing/debugging | 15 | — |
| Transfer, communication and independence | 10 | — |
| Total | 100 | — |

Proposed pass: at least 80/100, correctness at least 16/20, testing at least 12/15, implementation at least 12/15, independent unseen variant passed, and no critical error. Required no-assistance rules must also be met. Critical failures include incorrect valid-case output, nontermination, unsupported core invariant, infeasible solution due to knowingly invalid cost analysis, undisclosed help, fabricated results or test removal to conceal failure. Even a high total cannot override a critical issue. A subsequent failed delayed check reopens mastery. Record actual scores, evaluator and evidence for each dimension; review the owner's stricter gate once available.

| Gate | Tracker evidence to supply |
|---|---|
| E0 | Entry diagnostic, environment and remediation records; source/practice ledgers |
| E1 | M01–03 proof, cost, code and tests; independent foundation evidence |
| E2 | Required sequence/structure owner entries, independent tests and retained skills |
| E3 | Graph, design paradigms and core bit owner evidence including failure cases |
| E4 | Selected advanced/specialist depth, deferred noncore topics and role rationale |
| E5 | Integrated toolkit capstone: source, tests, proofs, cost, reproducible benchmark |
| E6 | M34/M35 and M38 fresh mixed assessments, separate timed attempts and follow-up defense |
| E7 | Applied technical defense with chosen role workload, actual resource/quality measures, production gaps |
| E8 | Delayed independent checks, signed evidence index, open gaps and next-stage handoff |

Module 33 owns formal mixed recognition; 34 online assessments and debugging; 35 live coding and follow-ups; 36 role dossier; 37 practice and retention; 38 capstone and final assessment. Start formative practice earlier according to the sequence map. The purely engineering core route still needs independent assessment and project defense; distinguish a formally tested live interview route. Do not call an applicant ready for every employer from this rubric.

## 11. Project integration and evidence ownership

| Existing project brief | Evidence to assemble |
|---|---|
| M37 `01-practice-log-first-50-problems.md` | First 50 unique attributed practice IDs, attempt histories including repeats/hints, code, tests, proof/cost, remediation and reviews. This is a project milestone, not a mastery quota. |
| M37 `02-advanced-problem-solving-portfolio.md` | Selected advanced/hybrid contracts and owner prerequisites; alternatives, proof, tests, unseen transfer, revisions, retained evidence and deferred topics. |
| M38 `01-dsa-algorithm-toolkit-capstone.md` | Reusable tested algorithms, baseline/optimized evidence, reproducible environment, cost and benchmark records, documented limitations. |
| M38 `02-final-timed-interview-simulation.md` | Fresh timed assessments with distinct sets, agreed policy, code and scorecards, hidden-test and independent changed-constraint results. |
| M38 `03-applied-dsa-capstone-and-role-specific-technical-defense.md` | Selected role-relevant workload, alternatives, correctness, actual latency/memory/quality measurements and defense of operational limitations. |

For the first-50 project, count distinct canonical IDs whose first actual practice encounter appears in the log; preserve repeat attempts and duplicates separately. Do not pick the easiest 50 just for a number; sequence by prerequisites and include representative owner techniques as available. The project can be passed only after its actual acceptance criteria are verified. A portfolio should show reasoning changes, not only polished accepted code. Use synthetic inputs, avoid proprietary data, pin relevant dependencies and rerun from a clean environment. A teaching cache, index or scheduler is not a production-certified service; domain security, distributed reliability and operational engineering belong to their owning disciplines.

### 11.1 Shared templates to reuse

The stage `00-Shared_Standards_and_Templates/` contains the following practice-relevant documents (exact filenames). Inspect their actual bodies when supplied; this guide provides an operating convention, not replacements.

| Template | Use |
|---|---|
| `problem-record-and-source-attribution-template.md` | Canonical problem identity and permissions |
| `spaced-repetition-and-error-log-template.md` | Reviews, failed cases, remediation and retention |
| `pattern-recognition-and-counterexample-template.md` | Hypothesis, invalid signal and alternative |
| `algorithm-template-and-correctness-proof-template.md` | Contract, proof and termination |
| `complexity-and-constraint-analysis-template.md` | Explicit operation model and resource bounds |
| `brute-force-oracle-and-differential-testing-template.md` | Independent baseline and regression |
| `python-reference-implementation-and-test-template.md` | Reproducible code and test evidence |
| `applied-algorithm-benchmark-template.md` | Workload, repetitions, cost/quality and reproducibility |
| `online-assessment-review-template.md` | Timed independent assessment review |
| `interview-mock-scorecard-template.md` | Structured mock grading and follow-up |
| `readiness-rubric-and-remediation-template.md` | Gate evidence, gaps and retest |
| `role-specific-preparation-template.md` | Role selection and requirements |
| `lesson-teaching-and-practice-standard.md` | Progressive teaching and practice |
| `original-to-redesigned-migration-register.md` | Actual path changes only, if approved; no invented migration |

## 12. Optional Python laboratory — audit a progress snapshot

The following small utility is for learning how to calculate auditable progress, not a production tracker or an assessment system. It uses fixed synthetic fixtures, in-memory sets and dates. The caller supplies already reconciled canonical owner IDs, first-attempt eligibility decisions, and due event IDs. It refuses duplicate first attempts and duplicate review IDs, rejects inconsistent mastered paths, and returns `None` for an empty denominator. It deliberately does not infer mastery from attempt counts, validate a proof, store a persistent audit history or manage private holdouts. Use the ledgers above for those tasks.

```python
from datetime import date, timedelta


def ratio(numerator, denominator):
    if not 0 <= numerator <= denominator:
        raise ValueError("invalid counts")
    return None if denominator == 0 else numerator / denominator


def core_progress(required, mastered):
    required, mastered = list(required), list(mastered)
    if len(set(required)) != len(required) or len(set(mastered)) != len(mastered):
        raise ValueError("duplicate owner ID")
    if not set(mastered) <= set(required):
        raise ValueError("mastery outside required scope")
    return len(mastered), len(required), ratio(len(mastered), len(required))


def independent_progress(first_attempts):
    # Each row: (canonical problem ID, initially eligible, H0, outcome).
    # Repeated attempts do not enter this input; eligibility is audited upstream.
    seen = set()
    wins = eligible_count = 0
    for pid, eligible, h0, outcome in first_attempts:
        if pid in seen:
            raise ValueError("duplicate first attempt")
        seen.add(pid)
        if outcome not in {"pass", "fail", "partial", "abandoned", "invalidated"}:
            raise ValueError("unknown outcome")
        if eligible:
            eligible_count += 1
            wins += h0 and outcome == "pass"
    return wins, eligible_count, ratio(wins, eligible_count)


def review_dates(anchor):
    return [anchor + timedelta(days=offset) for offset in (1, 3, 7, 14, 30)]


def retention_progress(events, cutoff):
    # Each row: (review ID, due date, actual date or None, fresh H0 pass).
    # Include all assigned fresh review events. Future cancellations already
    # reconciled upstream may be excluded; due invalidations stay as non-passes.
    seen = set()
    passed = on_time = due_count = 0
    for rid, due, actual, fresh_pass in events:
        if rid in seen:
            raise ValueError("duplicate review event")
        seen.add(rid)
        if fresh_pass and actual is None:
            raise ValueError("pass without actual review date")
        if fresh_pass and actual < due:
            raise ValueError("early review is not a due check")
        if due > cutoff:
            continue
        due_count += 1
        if fresh_pass and actual <= cutoff:
            passed += 1
            on_time += actual == due
    return passed, on_time, due_count, ratio(passed, due_count), ratio(on_time, due_count)


if __name__ == "__main__":
    assert core_progress(["a", "b", "c"], ["a"]) == (1, 3, 1 / 3)
    assert core_progress([], []) == (0, 0, None)
    first = [("p1", True, True, "pass"), ("p2", True, False, "pass"),
             ("p3", True, True, "abandoned"), ("p4", False, True, "pass")]
    assert independent_progress(first) == (1, 3, 1 / 3)
    anchor = date(2026, 1, 1)
    d1, d3, d7, d14, d30 = review_dates(anchor)
    reviews = [("r1", d1, d1, True), ("r2", d3, d3 + timedelta(days=1), True),
               ("r3", d7, None, False), ("r4", d14, None, False)]
    assert retention_progress(reviews, d7) == (2, 1, 3, 2 / 3, 1 / 3)
    assert retention_progress([], d7) == (0, 0, 0, None, None)
    print("Synthetic core, independence and retention checks passed.")
```

For m owner IDs, p first-attempt rows and r review events, the functions take expected O(m), O(p) and O(r) time respectively under expected constant-cost set operations (for core, m includes both input rosters), with corresponding linear auxiliary storage for lists/sets. Review offsets are a fixed-size five-element list. The utility defines on-time for date-only records as the scheduled date, with late passes counted as eventual only. Earlier recall is separate and cannot substitute for the assigned delayed check. Use timestamps instead when a real deadline is specified. Run with normal Python; extend tests for duplicated IDs, unknown outcomes, early/future reviews, invalidated results, a zero denominator and a failed mastery update. The utility cannot adjudicate whether a reported H0 flag or proof is true; human/evaluator verification is required.

## 13. Operational checklist

Before starting a practice session:

- [ ] Identify prerequisite-ready owner path and depth; check due reviews and core blockers.
- [ ] Register/select a unique problem with verified contract and permitted provenance.
- [ ] Choose guided/independent/transfer mode and record exposure, allowed tools and time policy.
- [ ] Hide tags, answers and untouched holdout data for independent work.

Before closing the session:

- [ ] Preserve initial attempt, hints, failed outputs, code, proof and cost evidence.
- [ ] Run applicable edge tests and oracle, record actual results and limitations.
- [ ] Assign error category, regression and fresh retest if needed.
- [ ] Update owner status and review due dates without double counting problems or topics.

Before a gate or stage handoff:

- [ ] Reconcile all required owner entries, selected electives, G artifacts and project criteria.
- [ ] Confirm fresh independent transfer and delayed retention; no critical error or fabricated evidence.
- [ ] Report numerator, denominator, cutoff, scope version and unresolved gaps.
- [ ] Preserve actual source/assessment provenance and restrictions; do not equate quota with mastery.
- [ ] Use the completion standard and actual owner gate; do not award formal advancement from this tracker alone.

## Appendix A — Initial core owner roster

The following exact relative paths are the proposed 249 primary C-coded file accounting entries. They are grouped by module for practical use; retain their full category/module/SC/file identity. Each checkbox represents a D3 evidence obligation (or applicable proof/engineering capability), not merely reading the file. Blank boxes initialize a template and are not a personal assessment. Use the topic mastery ledger to attach proof, tests, transfer, retention and gate evidence; a checkbox is only a view of that ledger. M25 revisits are intentionally excluded as described in Section 8.2. All other A/S/G classifications remain in the curriculum map, and selected electives use a separate route roster.


### M01 — `01-Complexity-and-Big-O/`

Parent category: `C01-Algorithmic Foundations and Problem-Solving/`

- [ ] `SC01-Algorithm-Foundations-and-Asymptotic-Notation/01-what-an-algorithm-is.md`
- [ ] `SC01-Algorithm-Foundations-and-Asymptotic-Notation/02-counting-steps-and-growth.md`
- [ ] `SC01-Algorithm-Foundations-and-Asymptotic-Notation/03-big-o-notation.md`
- [ ] `SC01-Algorithm-Foundations-and-Asymptotic-Notation/04-time-vs-space-complexity.md`
- [ ] `SC01-Algorithm-Foundations-and-Asymptotic-Notation/05-big-theta-and-big-omega-bounds.md`
- [ ] `SC02-Case-Analysis-Amortization-and-Cost-Models/06-best-average-and-worst-case-analysis.md`
- [ ] `SC02-Case-Analysis-Amortization-and-Cost-Models/07-amortized-analysis.md`
- [ ] `SC02-Case-Analysis-Amortization-and-Cost-Models/15-input-size-cost-models-and-bit-complexity.md`
- [ ] `SC03-Loop-Recursion-and-Output-Sensitive-Analysis/08-complexity-analysis-of-loops-and-recursion.md`
- [ ] `SC03-Loop-Recursion-and-Output-Sensitive-Analysis/09-nested-dependent-loops-and-logarithmic-growth.md`
- [ ] `SC03-Loop-Recursion-and-Output-Sensitive-Analysis/10-recursion-stack-and-output-sensitive-complexity.md`
- [ ] `SC03-Loop-Recursion-and-Output-Sensitive-Analysis/11-comparing-algorithmic-complexities.md`
- [ ] `SC04-Empirical-Performance-and-Constraint-Budgets/12-measuring-real-performance-in-python.md`
- [ ] `SC04-Empirical-Performance-and-Constraint-Budgets/13-constraint-driven-complexity-budgets-and-python-overheads.md`
- [ ] `SC04-Empirical-Performance-and-Constraint-Budgets/14-time-limit-exceeded-vs-memory-limit-exceeded.md`

### M02 — `02-Coding-Interview-Method-and-Correctness/`

Parent category: `C01-Algorithmic Foundations and Problem-Solving/`

- [ ] `SC01-Problem-Framing-Communication-and-Examples/01-structured-problem-solving-framework.md`
- [ ] `SC01-Problem-Framing-Communication-and-Examples/02-clarifying-requirements-and-constraints.md`
- [ ] `SC01-Problem-Framing-Communication-and-Examples/03-communicating-while-coding.md`
- [ ] `SC01-Problem-Framing-Communication-and-Examples/04-constructing-examples-and-counterexamples.md`
- [ ] `SC02-Baseline-Optimization-and-Bottleneck-Analysis/05-brute-force-to-optimized-solution.md`
- [ ] `SC02-Baseline-Optimization-and-Bottleneck-Analysis/06-bottleneck-analysis-and-reusing-computation.md`
- [ ] `SC03-Correctness-Proofs-Invariants-and-Proof-Techniques/07-invariants-and-proof-driven-problem-solving.md`
- [ ] `SC03-Correctness-Proofs-Invariants-and-Proof-Techniques/08-loop-invariants-and-termination.md`
- [ ] `SC03-Correctness-Proofs-Invariants-and-Proof-Techniques/09-induction-and-recursive-correctness.md`
- [ ] `SC03-Correctness-Proofs-Invariants-and-Proof-Techniques/10-exchange-arguments-and-greedy-counterexamples.md`
- [ ] `SC03-Correctness-Proofs-Invariants-and-Proof-Techniques/11-state-definition-and-proof-obligations.md`
- [ ] `SC04-Complexity-Testing-and-Debugging/12-explaining-time-and-space-complexity.md`
- [ ] `SC04-Complexity-Testing-and-Debugging/13-testing-and-edge-cases.md`
- [ ] `SC04-Complexity-Testing-and-Debugging/14-debugging-under-interview-conditions.md`

### M03 — `03-Python-Interview-Coding-Toolkit/`

Parent category: `C01-Algorithmic Foundations and Problem-Solving/`

- [ ] `SC01-Python-Collections-Iteration-and-Sorting/01-python-list-dict-set-tuple-and-operation-costs.md`
- [ ] `SC01-Python-Collections-Iteration-and-Sorting/02-enumerate-zip-range-and-unpacking.md`
- [ ] `SC01-Python-Collections-Iteration-and-Sorting/03-sorting-with-key-and-stability.md`
- [ ] `SC01-Python-Collections-Iteration-and-Sorting/04-counter-defaultdict-and-dict-get.md`
- [ ] `SC02-Queues-Heaps-and-Ordered-Search/05-deque-and-queue-operation-costs.md`
- [ ] `SC02-Queues-Heaps-and-Ordered-Search/06-heapq-priority-tuples-and-tie-breakers.md`
- [ ] `SC02-Queues-Heaps-and-Ordered-Search/07-bisect-left-right-and-insertion-costs.md`
- [ ] `SC03-Combinatorics-Memoization-and-Numeric-Utilities/08-itertools-combinations-and-permutations.md`
- [ ] `SC03-Combinatorics-Memoization-and-Numeric-Utilities/09-functools-cache-lru-cache-and-state-hashability.md`
- [ ] `SC03-Combinatorics-Memoization-and-Numeric-Utilities/10-math-gcd-isqrt-inf-and-integer-arithmetic.md`
- [ ] `SC04-Recursion-Mutation-and-Integer-Semantics/11-recursion-depth-and-iterative-alternatives.md`
- [ ] `SC04-Recursion-Mutation-and-Integer-Semantics/12-slicing-copying-aliasing-and-mutation-costs.md`
- [ ] `SC04-Recursion-Mutation-and-Integer-Semantics/13-integer-bitwise-semantics-and-negative-values.md`
- [ ] `SC05-Environment-Contracts-and-Test-Harnesses/14-python-version-and-standard-library-availability.md`
- [ ] `SC05-Environment-Contracts-and-Test-Harnesses/15-interview-function-signatures-and-node-classes.md`
- [ ] `SC05-Environment-Contracts-and-Test-Harnesses/16-input-parsing-output-and-minimal-local-test-harness.md`

### M04 — `04-Arrays-Strings-and-Hashing/`

Parent category: `C02-Sequence, Search, Sorting and Range Patterns/`

- [ ] `SC01-Sequence-Representation-and-Hash-Table-Fundamentals/01-arrays-and-dynamic-arrays.md`
- [ ] `SC01-Sequence-Representation-and-Hash-Table-Fundamentals/02-strings-and-immutability.md`
- [ ] `SC01-Sequence-Representation-and-Hash-Table-Fundamentals/03-hash-tables-internals.md`
- [ ] `SC01-Sequence-Representation-and-Hash-Table-Fundamentals/04-hashing-collisions-and-performance-tradeoffs.md`
- [ ] `SC02-Hash-Based-Lookup-Frequency-and-Deduplication/05-hash-map-and-set-patterns.md`
- [ ] `SC02-Hash-Based-Lookup-Frequency-and-Deduplication/06-frequency-counting-patterns.md`
- [ ] `SC02-Hash-Based-Lookup-Frequency-and-Deduplication/10-complement-lookup-two-sum-and-pair-counting.md`
- [ ] `SC02-Hash-Based-Lookup-Frequency-and-Deduplication/11-anagrams-and-frequency-signatures.md`
- [ ] `SC02-Hash-Based-Lookup-Frequency-and-Deduplication/12-set-membership-deduplication-and-longest-consecutive-sequence.md`
- [ ] `SC03-String-and-Sequence-Problem-Semantics/07-string-manipulation-and-patterns.md`
- [ ] `SC03-String-and-Sequence-Problem-Semantics/08-subarrays-substrings-and-subsequences.md`
- [ ] `SC03-String-and-Sequence-Problem-Semantics/09-linear-search-and-linear-scan-invariants.md`
- [ ] `SC03-String-and-Sequence-Problem-Semantics/19-subarray-vs-subsequence-vs-subset-and-counterexamples.md`
- [ ] `SC04-In-Place-Compaction-Placement-and-Partitioning/13-in-place-array-compaction-and-stable-removal.md`
- [ ] `SC04-In-Place-Compaction-Placement-and-Partitioning/17-dutch-national-flag-and-in-place-partitioning.md`
- [ ] `SC05-Majority-Voting-and-Maximum-Subarray/16-boyer-moore-voting-and-majority-element.md`
- [ ] `SC05-Majority-Voting-and-Maximum-Subarray/18-kadane-and-maximum-subarray-patterns.md`

### M05 — `05-Prefix-Suffix-and-Cumulative-Patterns/`

Parent category: `C02-Sequence, Search, Sorting and Range Patterns/`

- [ ] `SC01-Prefix-Suffix-Aggregates-and-Range-Boundaries/01-prefix-sums.md`
- [ ] `SC01-Prefix-Suffix-Aggregates-and-Range-Boundaries/02-prefix-suffix-and-cumulative-patterns.md`
- [ ] `SC01-Prefix-Suffix-Aggregates-and-Range-Boundaries/10-zero-based-half-open-range-boundaries.md`
- [ ] `SC02-Prefix-Hashing-Modular-and-XOR-Counting/03-prefix-sum-with-hash-map-and-subarray-counts.md`
- [ ] `SC02-Prefix-Hashing-Modular-and-XOR-Counting/04-prefix-remainder-and-divisible-subarrays.md`
- [ ] `SC02-Prefix-Hashing-Modular-and-XOR-Counting/05-prefix-xor-and-xor-subarrays.md`
- [ ] `SC03-Products-and-Running-Extrema/07-running-minimum-maximum-and-best-difference.md`
- [ ] `SC04-Difference-Arrays-and-Cumulative-Frequency/08-difference-arrays-for-basic-range-updates.md`
- [ ] `SC04-Difference-Arrays-and-Cumulative-Frequency/09-cumulative-frequency-and-range-counting.md`

### M06 — `06-Two-Pointers-and-Fast-Slow-Patterns/`

Parent category: `C02-Sequence, Search, Sorting and Range Patterns/`

- [ ] `SC01-Pointer-Fundamentals-and-Movement-Invariants/01-two-pointers.md`
- [ ] `SC01-Pointer-Fundamentals-and-Movement-Invariants/02-opposite-direction-pointers-and-sorted-pair-search.md`
- [ ] `SC01-Pointer-Fundamentals-and-Movement-Invariants/03-same-direction-pointers-and-in-place-compaction.md`
- [ ] `SC01-Pointer-Fundamentals-and-Movement-Invariants/10-pointer-movement-invariants-and-failure-cases.md`
- [ ] `SC02-Sorted-Sequence-Pair-Sum-Merge-and-Partition/05-merging-and-intersection-of-sorted-sequences.md`
- [ ] `SC02-Sorted-Sequence-Pair-Sum-Merge-and-Partition/06-partitioning-and-dutch-national-flag-application.md`
- [ ] `SC02-Sorted-Sequence-Pair-Sum-Merge-and-Partition/09-sorting-and-searching-combinations.md`
- [ ] `SC03-Fast-Slow-Pointers-and-Cycle-Detection/07-fast-and-slow-pointers.md`
- [ ] `SC03-Fast-Slow-Pointers-and-Cycle-Detection/08-floyd-cycle-detection-on-functional-graphs.md`

### M07 — `07-Sliding-Window-and-Contiguous-Range-Patterns/`

Parent category: `C02-Sequence, Search, Sorting and Range Patterns/`

- [ ] `SC01-Fixed-and-Variable-Window-Fundamentals/01-sliding-window.md`
- [ ] `SC01-Fixed-and-Variable-Window-Fundamentals/02-fixed-window-running-aggregate.md`
- [ ] `SC01-Fixed-and-Variable-Window-Fundamentals/03-variable-window-validity-and-shrinking.md`
- [ ] `SC02-Frequency-Coverage-and-Window-Counting/04-frequency-map-window-and-distinct-elements.md`
- [ ] `SC02-Frequency-Coverage-and-Window-Counting/07-longest-shortest-and-counting-windows.md`

### M08 — `08-Binary-Search-and-Monotone-Feasibility/`

Parent category: `C02-Sequence, Search, Sorting and Range Patterns/`

- [ ] `SC01-Binary-Search-Templates-Boundaries-and-Invariants/01-binary-search.md`
- [ ] `SC01-Binary-Search-Templates-Boundaries-and-Invariants/02-closed-and-half-open-binary-search-templates.md`
- [ ] `SC01-Binary-Search-Templates-Boundaries-and-Invariants/03-lower-bound-upper-bound-first-and-last-occurrence.md`
- [ ] `SC01-Binary-Search-Templates-Boundaries-and-Invariants/04-duplicates-and-insertion-position.md`
- [ ] `SC01-Binary-Search-Templates-Boundaries-and-Invariants/08-invariants-and-search-space-reduction.md`
- [ ] `SC03-Monotone-Answer-Search-and-Feasibility/09-binary-search-on-the-answer.md`
- [ ] `SC03-Monotone-Answer-Search-and-Feasibility/10-monotonicity-and-binary-search-on-the-answer.md`
- [ ] `SC03-Monotone-Answer-Search-and-Feasibility/11-constructing-monotone-predicates-and-feasibility-checks.md`
- [ ] `SC04-Precision-Termination-and-Boundary-Pitfalls/13-pitfalls-overflow-midpoint-off-by-one-and-infinite-loops.md`

### M10 — `10-Sorting-Selection-and-Partitioning/`

Parent category: `C02-Sequence, Search, Sorting and Range Patterns/`

- [ ] `SC01-Sorting-Fundamentals-Stability-and-Complexity/01-sorting-algorithms.md`
- [ ] `SC01-Sorting-Fundamentals-Stability-and-Complexity/02-insertion-selection-bubble-and-stability-tradeoffs.md`
- [ ] `SC01-Sorting-Fundamentals-Stability-and-Complexity/03-stable-in-place-and-adaptive-sorting.md`
- [ ] `SC01-Sorting-Fundamentals-Stability-and-Complexity/13-comparison-sort-lower-bound-and-when-noncomparison-sorts-apply.md`
- [ ] `SC02-Merge-Quicksort-and-Partition-Invariants/04-merge-sort-and-quick-sort.md`
- [ ] `SC02-Merge-Quicksort-and-Partition-Invariants/05-merge-and-partition-loop-invariants.md`
- [ ] `SC02-Merge-Quicksort-and-Partition-Invariants/06-randomized-pivots-and-quicksort-worst-case.md`
- [ ] `SC03-Selection-and-Top-K/07-selection-algorithms-and-quickselect.md`
- [ ] `SC03-Selection-and-Top-K/08-quickselect-for-kth-and-top-k.md`
- [ ] `SC05-Python-Sorting-and-Heap-Based-Sorting/11-sorting-in-python-timsort-and-custom-comparators.md`
- [ ] `SC05-Python-Sorting-and-Heap-Based-Sorting/12-custom-key-multikey-sort-and-sort-then-scan.md`
- [ ] `SC05-Python-Sorting-and-Heap-Based-Sorting/15-heapsort-and-in-place-heap-based-sorting.md`

### M13 — `13-Matrices-Grids-and-Simulation/`

Parent category: `C02-Sequence, Search, Sorting and Range Patterns/`

- [ ] `SC01-Matrix-Representation-and-Traversal/01-multidimensional-arrays-and-matrices.md`
- [ ] `SC01-Matrix-Representation-and-Traversal/02-row-column-diagonal-and-boundary-traversal.md`
- [ ] `SC01-Matrix-Representation-and-Traversal/04-spiral-and-layer-by-layer-traversal.md`
- [ ] `SC02-In-Place-Matrix-Transformations-and-Marking/03-matrix-transpose-and-in-place-rotation.md`
- [ ] `SC02-In-Place-Matrix-Transformations-and-Marking/05-in-place-matrix-marking-and-set-zeroes.md`
- [ ] `SC03-Grid-Aggregation-Neighborhoods-and-Simulation/06-two-dimensional-prefix-sums-and-difference-arrays.md`
- [ ] `SC03-Grid-Aggregation-Neighborhoods-and-Simulation/07-matrix-neighbor-coordinates-and-boundary-checking.md`
- [ ] `SC03-Grid-Aggregation-Neighborhoods-and-Simulation/08-grid-simulation-and-synchronous-vs-in-place-updates.md`

### M14 — `14-Intervals-Sweep-Line-and-Ordered-Collections/`

Parent category: `C02-Sequence, Search, Sorting and Range Patterns/`

- [ ] `SC01-Interval-Semantics-Merging-and-Set-Operations/01-interval-based-problem-patterns.md`
- [ ] `SC01-Interval-Semantics-Merging-and-Set-Operations/02-merge-intervals-and-interval-optimization.md`
- [ ] `SC01-Interval-Semantics-Merging-and-Set-Operations/03-interval-insertion-intersection-and-complement.md`
- [ ] `SC01-Interval-Semantics-Merging-and-Set-Operations/04-closed-vs-half-open-intervals-and-tie-breaking.md`
- [ ] `SC02-Sweep-Line-Events-and-Resource-Allocation/05-intervals-and-sweep-line-algorithms.md`
- [ ] `SC02-Sweep-Line-Events-and-Resource-Allocation/06-event-sweep-and-active-interval-counts.md`
- [ ] `SC02-Sweep-Line-Events-and-Resource-Allocation/07-meeting-room-and-resource-allocation-problems.md`
- [ ] `SC04-Greedy-Interval-Selection-Preview/11-interval-greedy-selection-preview-with-module-20.md`

### M11 — `11-Linked-Lists-and-Pointer-Manipulation/`

Parent category: `C03-Abstract and Advanced Data Structures/`

- [ ] `SC01-List-Representation-Sentinels-and-Operations/01-singly-and-doubly-linked-lists.md`
- [ ] `SC01-List-Representation-Sentinels-and-Operations/02-node-references-and-singly-doubly-circular-list-operations.md`
- [ ] `SC01-List-Representation-Sentinels-and-Operations/03-dummy-head-sentinels-and-boundary-safe-insertion-removal.md`
- [ ] `SC02-Reversal-and-Sublist-Transformations/04-in-place-iterative-and-recursive-list-reversal.md`
- [ ] `SC03-Fast-Slow-Pointers-Cycles-and-Position-Finding/06-fast-and-slow-pointer-linked-list-problems.md`
- [ ] `SC03-Fast-Slow-Pointers-Cycles-and-Position-Finding/07-cycle-entry-and-cycle-length.md`
- [ ] `SC03-Fast-Slow-Pointers-Cycles-and-Position-Finding/08-middle-node-and-nth-from-end.md`
- [ ] `SC04-Merging-Identity-and-Structural-Restoration/09-merge-two-sorted-lists-and-k-way-merge-preview.md`
- [ ] `SC04-Merging-Identity-and-Structural-Restoration/10-intersection-by-node-identity.md`
- [ ] `SC04-Merging-Identity-and-Structural-Restoration/11-palindrome-list-and-restore-original-structure.md`
- [ ] `SC05-Copying-Reordering-Partitioning-and-Circular-Lists/13-reorder-and-partition-linked-lists.md`

### M12 — `12-Stacks-Queues-Deques-and-Monotonic-Structures/`

Parent category: `C03-Abstract and Advanced Data Structures/`

- [ ] `SC01-Stack-Queue-Deque-and-Augmented-Structures/01-stacks.md`
- [ ] `SC01-Stack-Queue-Deque-and-Augmented-Structures/02-queues-and-deques.md`
- [ ] `SC01-Stack-Queue-Deque-and-Augmented-Structures/03-circular-queues-and-ring-buffers.md`
- [ ] `SC01-Stack-Queue-Deque-and-Augmented-Structures/04-queue-using-stacks-and-stack-using-queues.md`
- [ ] `SC01-Stack-Queue-Deque-and-Augmented-Structures/05-min-stack-and-augmented-stacks.md`
- [ ] `SC02-Expression-Parsing-and-Stack-String-Processing/06-expression-parsing-and-balanced-delimiters.md`
- [ ] `SC02-Expression-Parsing-and-Stack-String-Processing/15-stack-based-string-reduction-and-nested-decoding.md`
- [ ] `SC03-Monotonic-Stacks-and-Range-Extrema/08-monotonic-stack.md`
- [ ] `SC03-Monotonic-Stacks-and-Range-Extrema/09-increasing-vs-decreasing-monotonic-stacks.md`
- [ ] `SC03-Monotonic-Stacks-and-Range-Extrema/10-next-greater-smaller-and-previous-element-patterns.md`
- [ ] `SC03-Monotonic-Stacks-and-Range-Extrema/11-daily-temperatures-stock-span-and-circular-next-greater.md`
- [ ] `SC04-Monotonic-Queues-Window-Extrema-and-Amortization/13-monotonic-queues.md`
- [ ] `SC04-Monotonic-Queues-Window-Extrema-and-Amortization/14-sliding-window-maximum-and-minimum-with-monotonic-deque.md`
- [ ] `SC04-Monotonic-Queues-Window-Extrema-and-Amortization/16-amortized-analysis-of-monotonic-structures.md`

### M15 — `15-Trees-Binary-Search-Trees-and-Traversal-Patterns/`

Parent category: `C03-Abstract and Advanced Data Structures/`

- [ ] `SC01-Tree-Representation-and-Traversal-Fundamentals/01-tree-terminology.md`
- [ ] `SC01-Tree-Representation-and-Traversal-Fundamentals/02-binary-tree-node-representation-and-structural-invariants.md`
- [ ] `SC01-Tree-Representation-and-Traversal-Fundamentals/03-tree-traversals.md`
- [ ] `SC01-Tree-Representation-and-Traversal-Fundamentals/04-preorder-inorder-postorder-recursive-and-iterative.md`
- [ ] `SC01-Tree-Representation-and-Traversal-Fundamentals/05-recursive-and-iterative-tree-problems.md`
- [ ] `SC01-Tree-Representation-and-Traversal-Fundamentals/06-level-order-and-zigzag-bfs.md`
- [ ] `SC02-Path-Subtree-and-Structural-Properties/07-root-to-leaf-paths-and-path-sums.md`
- [ ] `SC02-Path-Subtree-and-Structural-Properties/08-tree-height-depth-diameter-and-balance.md`
- [ ] `SC02-Path-Subtree-and-Structural-Properties/09-subtree-aggregation-and-postorder-return-values.md`
- [ ] `SC04-BST-Operations-Order-and-Balancing/12-binary-search-trees.md`
- [ ] `SC04-BST-Operations-Order-and-Balancing/13-binary-search-tree-validation-and-operations.md`
- [ ] `SC04-BST-Operations-Order-and-Balancing/14-bst-kth-smallest-and-inorder-ordering.md`
- [ ] `SC05-Ancestor-Queries-Reconstruction-and-Serialization/15-lowest-common-ancestor.md`
- [ ] `SC05-Ancestor-Queries-Reconstruction-and-Serialization/17-serialization-and-deserialization-of-trees.md`
- [ ] `SC06-Recursive-State-and-Correctness-Pitfalls/19-tree-recursion-global-state-pitfalls.md`

### M17 — `17-Heaps-Priority-Queues-and-Data-Structure-Design/`

Parent category: `C03-Abstract and Advanced Data Structures/`

- [ ] `SC01-Heap-Fundamentals-and-Priority-Queue-Operations/01-heap-structure.md`
- [ ] `SC01-Heap-Fundamentals-and-Priority-Queue-Operations/02-heapq-in-python.md`
- [ ] `SC01-Heap-Fundamentals-and-Priority-Queue-Operations/03-min-max-heaps-and-heapify-cost.md`
- [ ] `SC02-Top-K-Merging-Medians-and-Heap-Selection/04-top-k-problems.md`
- [ ] `SC02-Top-K-Merging-Medians-and-Heap-Selection/05-merging-sorted-streams.md`
- [ ] `SC02-Top-K-Merging-Medians-and-Heap-Selection/06-k-way-merge-sorted-linked-lists-and-streams.md`
- [ ] `SC02-Top-K-Merging-Medians-and-Heap-Selection/07-two-heaps-and-running-medians.md`
- [ ] `SC02-Top-K-Merging-Medians-and-Heap-Selection/09-heap-based-search-and-selection.md`
- [ ] `SC03-Priority-Scheduling-and-Advanced-Heap-Design/08-scheduling-with-priority-queues.md`
- [ ] `SC04-Composite-Structures-Caches-and-Randomized-Sets/14-designing-data-structures-with-combined-components.md`
- [ ] `SC04-Composite-Structures-Caches-and-Randomized-Sets/15-lru-cache-design.md`

### M18 — `18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/`

Parent category: `C04-Graph Algorithms and Network Optimization/`

- [ ] `SC01-Graph-Representation-and-Cost-Models/01-graph-representations.md`
- [ ] `SC01-Graph-Representation-and-Cost-Models/02-directed-vs-undirected-and-weighted-vs-unweighted-graphs.md`
- [ ] `SC01-Graph-Representation-and-Cost-Models/03-adjacency-list-matrix-edge-list-and-space-costs.md`
- [ ] `SC02-BFS-DFS-Connectivity-and-Grid-Traversal/04-breadth-first-search.md`
- [ ] `SC02-BFS-DFS-Connectivity-and-Grid-Traversal/05-depth-first-search.md`
- [ ] `SC02-BFS-DFS-Connectivity-and-Grid-Traversal/06-connected-components-and-cycle-detection.md`
- [ ] `SC02-BFS-DFS-Connectivity-and-Grid-Traversal/07-grid-and-matrix-graph-problems.md`
- [ ] `SC02-BFS-DFS-Connectivity-and-Grid-Traversal/08-flood-fill-and-connected-regions.md`
- [ ] `SC03-BFS-Distances-State-Spaces-and-Bipartite-Graphs/09-multi-source-bfs-and-distance-transform.md`
- [ ] `SC03-BFS-Distances-State-Spaces-and-Bipartite-Graphs/10-shortest-path-in-unweighted-graphs.md`
- [ ] `SC03-BFS-Distances-State-Spaces-and-Bipartite-Graphs/11-bfs-state-space-and-visited-state-design.md`
- [ ] `SC03-BFS-Distances-State-Spaces-and-Bipartite-Graphs/12-bipartite-graphs-and-two-coloring.md`
- [ ] `SC04-DAGs-and-Topological-Ordering/13-topological-sort.md`
- [ ] `SC04-DAGs-and-Topological-Ordering/14-kahn-algorithm-and-dfs-topological-sort.md`
- [ ] `SC05-Union-Find-and-Dynamic-Connectivity/15-union-find.md`
- [ ] `SC05-Union-Find-and-Dynamic-Connectivity/16-union-by-rank-size-and-path-compression.md`
- [ ] `SC05-Union-Find-and-Dynamic-Connectivity/17-disjoint-set-connectivity-and-cycle-detection.md`
- [ ] `SC06-Dijkstra-and-Implicit-Graph-Applications/18-dijkstra-shortest-paths.md`
- [ ] `SC06-Dijkstra-and-Implicit-Graph-Applications/19-dijkstra-stale-entries-path-reconstruction-and-negative-edge-counterexample.md`
- [ ] `SC06-Dijkstra-and-Implicit-Graph-Applications/20-graph-cloning-and-implicit-graphs.md`

### M09 — `09-Recursion-and-Divide-and-Conquer/`

Parent category: `C05-Algorithm Design Paradigms and Optimization/`

- [ ] `SC01-Recursion-Call-Stack-and-Complexity/01-recursion-and-the-call-stack.md`
- [ ] `SC01-Recursion-Call-Stack-and-Complexity/02-recursion-trees-and-recursive-complexity.md`
- [ ] `SC01-Recursion-Call-Stack-and-Complexity/03-base-cases-progress-and-recursive-return-values.md`
- [ ] `SC01-Recursion-Call-Stack-and-Complexity/04-recursion-tree-vs-call-stack-and-auxiliary-space.md`
- [ ] `SC02-Divide-and-Conquer-Recurrences-and-Combine-Invariants/05-divide-and-conquer.md`
- [ ] `SC02-Divide-and-Conquer-Recurrences-and-Combine-Invariants/06-recurrence-relations-and-master-theorem-intuition.md`
- [ ] `SC02-Divide-and-Conquer-Recurrences-and-Combine-Invariants/09-divide-and-conquer-combine-invariants.md`
- [ ] `SC03-Recursive-Applications-and-Explicit-Stack-Simulation/07-recursive-array-and-string-problems.md`
- [ ] `SC03-Recursive-Applications-and-Explicit-Stack-Simulation/08-iterative-simulation-with-explicit-stack.md`

### M19 — `19-Backtracking-and-Combinatorial-Search/`

Parent category: `C05-Algorithm Design Paradigms and Optimization/`

- [ ] `SC01-Backtracking-Templates-and-Combinatorial-Enumeration/01-backtracking.md`
- [ ] `SC01-Backtracking-Templates-and-Combinatorial-Enumeration/02-permutations-combinations-and-subsets.md`
- [ ] `SC01-Backtracking-Templates-and-Combinatorial-Enumeration/03-include-exclude-and-choice-loop-templates.md`
- [ ] `SC01-Backtracking-Templates-and-Combinatorial-Enumeration/04-combination-sum-and-reuse-vs-no-reuse.md`
- [ ] `SC01-Backtracking-Templates-and-Combinatorial-Enumeration/05-duplicate-aware-subsets-and-permutations.md`
- [ ] `SC02-Constraints-Pruning-and-Search-Correctness/06-constraint-satisfaction-and-pruning.md`
- [ ] `SC02-Constraints-Pruning-and-Search-Correctness/07-combinatorial-counting-and-search-space-pruning.md`
- [ ] `SC02-Constraints-Pruning-and-Search-Correctness/12-pruning-correctness-and-undoing-state.md`
- [ ] `SC03-Grid-Puzzle-and-Partitioning-Applications/08-word-search-and-grid-backtracking.md`
- [ ] `SC03-Grid-Puzzle-and-Partitioning-Applications/11-palindrome-partitioning-and-solution-enumeration.md`

### M20 — `20-Greedy-Algorithms-and-Optimization/`

Parent category: `C05-Algorithm Design Paradigms and Optimization/`

- [ ] `SC01-Greedy-Fundamentals-Proof-and-Counterexamples/01-greedy-algorithm-fundamentals.md`
- [ ] `SC01-Greedy-Fundamentals-Proof-and-Counterexamples/02-greedy-choice-property-and-correctness.md`
- [ ] `SC01-Greedy-Fundamentals-Proof-and-Counterexamples/07-proving-or-disproving-a-greedy-strategy.md`
- [ ] `SC01-Greedy-Fundamentals-Proof-and-Counterexamples/08-greedy-vs-dynamic-programming.md`
- [ ] `SC01-Greedy-Fundamentals-Proof-and-Counterexamples/09-exchange-arguments-stays-ahead-and-cut-property.md`
- [ ] `SC01-Greedy-Fundamentals-Proof-and-Counterexamples/12-greedy-failure-counterexamples-and-dp-alternatives.md`
- [ ] `SC02-Interval-Reachability-and-Circular-Optimization/03-interval-scheduling-and-activity-selection.md`
- [ ] `SC02-Interval-Reachability-and-Circular-Optimization/04-jump-game-and-reachability-patterns.md`
- [ ] `SC02-Interval-Reachability-and-Circular-Optimization/05-gas-station-and-circular-optimization-problems.md`
- [ ] `SC03-Greedy-Construction-Resource-Assignment-and-Scheduling/10-sorting-based-greedy-and-resource-assignment.md`
- [ ] `SC03-Greedy-Construction-Resource-Assignment-and-Scheduling/11-heap-assisted-greedy-and-task-scheduling.md`

### M21 — `21-Dynamic-Programming-Foundations-and-Core-Patterns/`

Parent category: `C05-Algorithm Design Paradigms and Optimization/`

- [ ] `SC01-DP-State-Transitions-and-Execution-Strategies/01-what-dynamic-programming-is.md`
- [ ] `SC01-DP-State-Transitions-and-Execution-Strategies/02-state-transition-and-base-case-design.md`
- [ ] `SC01-DP-State-Transitions-and-Execution-Strategies/03-memoization-vs-tabulation.md`
- [ ] `SC01-DP-State-Transitions-and-Execution-Strategies/22-impossible-states-infinity-and-overflow-awareness.md`
- [ ] `SC02-One-and-Two-Dimensional-DP-Foundations/04-one-dimensional-dp-patterns.md`
- [ ] `SC02-One-and-Two-Dimensional-DP-Foundations/05-climbing-stairs-house-robber-and-min-cost-path.md`
- [ ] `SC02-One-and-Two-Dimensional-DP-Foundations/06-two-dimensional-dp-patterns.md`
- [ ] `SC03-Knapsack-Subset-Sum-and-Counting/07-knapsack-and-subset-sum.md`
- [ ] `SC03-Knapsack-Subset-Sum-and-Counting/08-zero-one-knapsack-update-order-and-subset-sum.md`
- [ ] `SC03-Knapsack-Subset-Sum-and-Counting/09-unbounded-knapsack-and-coin-change.md`
- [ ] `SC03-Knapsack-Subset-Sum-and-Counting/10-counting-vs-minimization-and-order-of-combinations.md`
- [ ] `SC03-Knapsack-Subset-Sum-and-Counting/11-partition-equal-subset-and-target-sum.md`
- [ ] `SC04-Grid-and-Sequence-Dynamic-Programming/12-grid-path-and-matrix-dp.md`
- [ ] `SC04-Grid-and-Sequence-Dynamic-Programming/13-edit-distance-and-sequence-alignment.md`
- [ ] `SC04-Grid-and-Sequence-Dynamic-Programming/14-longest-common-subsequence-and-longest-common-substring.md`
- [ ] `SC04-Grid-and-Sequence-Dynamic-Programming/15-longest-increasing-subsequence.md`
- [ ] `SC05-Reconstruction-and-Space-Optimization/17-reconstructing-optimal-solutions-and-parent-pointers.md`
- [ ] `SC05-Reconstruction-and-Space-Optimization/18-space-optimization-in-dynamic-programming.md`
- [ ] `SC06-State-Machine-Palindrome-and-Segmentation-DP/19-state-machine-dp-stock-trading-and-maximum-profit.md`
- [ ] `SC06-State-Machine-Palindrome-and-Segmentation-DP/21-word-break-and-segmentation-dp.md`

### M22 — `22-Bit-Manipulation-and-Bitwise-Algorithms/`

Parent category: `C06-Specialized Mathematical, Bitwise and String Algorithms/`

- [ ] `SC01-Binary-Representation-Masks-and-Integer-Semantics/01-binary-representation-and-bitwise-operators.md`
- [ ] `SC01-Binary-Representation-Masks-and-Integer-Semantics/02-bit-masks-and-bit-flags.md`
- [ ] `SC01-Binary-Representation-Masks-and-Integer-Semantics/03-setting-clearing-toggling-and-checking-bits.md`
- [ ] `SC01-Binary-Representation-Masks-and-Integer-Semantics/04-shifts-and-integer-bit-properties.md`
- [ ] `SC01-Binary-Representation-Masks-and-Integer-Semantics/11-python-unbounded-integers-and-fixed-width-masks.md`
- [ ] `SC02-Bit-Counting-XOR-and-Correctness/05-counting-set-bits-and-hamming-weight.md`
