# Curriculum Map — Data Structures & Algorithms

**Parent discipline:** `02-Python Programming & DSA/`  
**Stage:** `02-Data Structures & Algorithms/`  
**Document:** Category, module, subcategory, lesson, project and supporting-file map  
**File sequence:** 03 of 09  
**Audience:** DSA beginner with the preceding `01-Programming & Computational Thinking/` stage studied  
**Status:** Reviewed working edition; exact inventory and classification preserved; not a frozen curriculum.

> Use this file to find what to learn, why it belongs here, what must be learned first and what practical evidence to produce. The physical tree is a navigation structure, not the order in which every skill must be studied.

## 1. Purpose and operating instructions

The curriculum map connects algorithmic foundations to independent problem solving, engineering applications and assessed competence. It is the stage-level index, not a replacement for individual lesson explanations, project briefs or assessment bodies. It also distinguishes a file being present in the project tree from that file having been authored or a learner having passed it.

### 1.1 How to read the map

- A category is an organizational grouping. A module is a coherent learning unit; `SC` directories group related topics inside it. The exact Markdown filenames identify individual lesson or governance artifacts.
- Each module entry explains purpose, prerequisites, learning method, practical integration, an independent checkpoint, every SC and lesson, the named project contracts and supporting-file purposes. All individual lessons inherit the applicable SC learning guidance and module practice workflow; their explicit classification determines expected depth.
- Read the relevant module `README.md` and, where listed, its pattern/prerequisite map first. Then study owner lessons in dependency order. Read each topic's actual lesson body once available, implement and test where relevant, solve a fresh variant, and satisfy its gate before advancing. A `PROMPT-*.md` is an authoring brief, not instructional evidence.
- Record the precise path and planned depth in the progress tracker. For cross-referenced previews, record awareness only until the owner topic is mastered. Do not double-count a repeated skill as new mastery.
- The named project acceptance criteria in this map are proposed learning overlays based on the roadmap; when actual project briefs and assessment bodies are available, inspect their requirements. Respect stricter applicable criteria and resolve conflicts explicitly.

### 1.2 Learning objectives

After using this map you should be able to locate any topic in the stage, distinguish prerequisites from optional extensions, identify the appropriate learning depth, select a project with relevant evidence, and identify which module owns a technique before using it in an advanced problem or engineering workload. You should also be able to tell when a limitation requires another discipline rather than more interview practice.

## 2. Nine stage-level documents and ownership

| File | Responsibility | When to use |
|---|---|---|
| [README.md](README.md) | Stage purpose, entry diagnostic, discrete mathematics and operating method | Before beginning; revisit if entry gaps emerge |
| [core-advanced-and-specialist-boundaries.md](core-advanced-and-specialist-boundaries.md) | C/A/S/G classification and D0–D4 depth policy | Before choosing required or elective study |
| `curriculum-map.md` | Exact curriculum inventory, learning scope and project evidence map | Whenever locating a topic, module or project |
| [interview-pattern-taxonomy.md](interview-pattern-taxonomy.md) | Pattern recognition, invalid signals and counterexamples | During problem framing and mixed practice |
| [learning-sequence-and-prerequisite-map.md](learning-sequence-and-prerequisite-map.md) | Dependency-aware learning order and staged return passes | Before beginning a module or a dependent lesson |
| [practice-bank-and-progress-tracker.md](practice-bank-and-progress-tracker.md) | Practice identity, evidence, retention and remediation | From first practice onward |
| [role-wise-dsa-application-map.md](role-wise-dsa-application-map.md) | Role-oriented applications and elective selection | When selecting a target role or applied project |
| [source-register.md](source-register.md) | Technical reference and verification records | Before approving authored technical content |
| [stage-completion-standard.md](stage-completion-standard.md) | Gate requirements, independent assessments and stage signoff | At every gate and final handoff |

These links refer to the prescribed repository locations; not every target file has been authored yet. Do not create replacement files merely to make a link resolve.

## 3. Classification, learning sequence and evidence

### 3.1 What the labels mean

| Track | Intended use | Expected evidence |
|---|---|---|
| C — Core | Mandatory general foundation, subject to explicit ownership/preview rules | Normally D3: independent derivation, code, proof, cost, tests, transfer and retention |
| A — Advanced | Recommended beyond core or required for the selected branch | D2–D3; D3 when mastery is claimed |
| S — Specialist | Role- and workload-dependent | D1 awareness when appropriate; D3/D4 when selected and required |
| G — Governance | Learning controls, assessment and integration | Independent, traceable artifacts and applicable gates |

D0 = not studied; D1 = explain concept, input and limitations; D2 = implement with appropriate references and tests; D3 = independently derive, prove, test and transfer; D4 = compare alternatives on a representative workload and defend choices. The explicit lesson label overrides its module or SC base track. The classifications describe the roadmap's proposed learning policy, not employer requirements. C-classified core lessons in M22 are mandatory; M25's core static-range skills are owned by M05 and are revisited if selecting the dynamic-range branch. M16 basic prefix-search awareness is recommended, not compulsory core. Unselected A/S topics remain deferred or awareness-only, not passed.

### 3.2 How learning order differs from tree order

Start with Stage 1 readiness and M00–03. Build linear data skills (M04, M05, basic M08), recursion (M09), basic sorting (M10) and basic stacks/queues (M12). Then develop M06/07/11/13/15/17/14 with their applicable prerequisites, complete search and sorting return passes and work through graph/paradigm core M18–21 and core M22. Choose advanced and specialist branches once their dependencies are met; integrate practice, assessment and capstones throughout. This is an orientation summary, not the complete sequence policy.

Examples of staged dependencies: M10 basic sorting precedes M06, but heapsort in M10 waits for M17 heap foundations; M07 uses M12 basics, while advanced monotonic deque skills are owned by M12 and revisited in M07; M16 XOR and backtracking combinations wait for M22 and M19 respectively. M00 starts an incremental toolkit, not a requirement to finish an advanced project before starting fundamentals. Follow the dedicated sequence document for the complete order.

### 3.3 Common lesson and project evidence contract

For each required lesson: (1) confirm prerequisites and precise input/output contract; (2) explain the idea, work through a small example, draw the representation or state and derive a baseline; (3) explain correctness and termination, implement in Python where relevant; (4) identify input dimensions and operation model, analyze time, auxiliary and output space; (5) test typical, boundary and adversarial inputs, using an independently derived oracle or property where appropriate; (6) solve a new variant independently, log failures and arrange delayed review. Governance documents instead produce the applicable plans, logs, scorecards or assessments. Awareness topics require explanation and limitations rather than automatic full implementation.

For every selected or required project, first pass relevant prerequisites; define workload, input/output, validity, mutation, failure and resource constraints. Implement a baseline, then the selected technique; justify alternatives, correctness and cost. Compare results against a suitable independent oracle or known fixtures; for approximation, define ground truth and error/quality measures. Use bounded synthetic data, a reproducible environment and explicit seeds when relevant. Benchmark only after correctness is checked; report raw repetitions, setup, workload distribution, interpreter/platform, time/memory/quality and limitations, or explicitly state not measured. Submit source, tests and actual outputs, project README, attribution, proof and complexity notes, regression log and a defense of a changed constraint. Apply the applicable completion gate; a filename alone is not project completion. This common contract applies to all named project briefs in Section 4, in addition to their specific acceptance overlays.

### 3.4 Worked example of using the map (not a separate algorithm lesson)

A service receives a sequence of event counts and repeatedly asks for the total over a fixed index range. Locate M05, SC01, `01-prefix-sums.md`, together with `10-zero-based-half-open-range-boundaries.md`. Study the contract first: for a static array and range `[l, r)`, sum indices from l through r−1. For `[2, -1, 3]`, the prefix array is `[0, 2, 1, 4]`; the query `[1, 3)` returns `4 - 2 = 2`. For a nonempty valid range a direct scan uses time proportional to the queried length (constant overhead for an empty range); under a fixed-cost integer operation model, building prefixes takes linear time and linear auxiliary storage, and each valid range query takes constant time. With only one short query, preprocessing may not pay off; with interleaved updates, investigate M25 rather than claiming this static representation is optimal. Use the M05 project oracle and record independent transfer before considering the core skill mastered. The full implementation, proof and exercises belong to the mapped lesson, not this orientation document.

## 4. Complete curriculum map

### 4.1 Inventory and structural traceability

The authoritative stage subtree contains **8 categories, 39 modules (00–38), 163 SC directories, 554 files inside SC directories, 72 named project briefs, 960 files and 266 directories including the stage root**. The authoritative stage tree has 1,226 entries including the root directory. It includes 37 authoring prompts that the recovered roadmap reports were absent from a focused tree. The focused tree was not supplied separately for this file, so its comparison is not independently repeated here. All authoritative paths are preserved in the Appendix; the nine root documents are mapped in Section 2. Counts describe filenames only, not existing completed work.

#### Category-level learning map

- **`C01-Algorithmic Foundations and Problem-Solving/`** — Algorithm foundations, proof, Python tools and learning governance; prepares all other categories.
- **`C02-Sequence, Search, Sorting and Range Patterns/`** — Contiguous sequence algorithms, sorting/search, prefix/range patterns, grid and intervals; prepares representation choice and optimization.
- **`C03-Abstract and Advanced Data Structures/`** — Abstract structures and operation invariants; queues, trees and heaps feed graph and scheduling, range structures extend prefix queries.
- **`C04-Graph Algorithms and Network Optimization/`** — Graph models, shortest paths, connectivity, dependencies and advanced network/tree techniques; supports scheduling and retrieval.
- **`C05-Algorithm Design Paradigms and Optimization/`** — Recursive search, greedy, dynamic programming and hybrid algorithms; integrates proof and state design.
- **`C06-Specialized Mathematical, Bitwise and String Algorithms/`** — Bit, mathematical and string specialization; supplies arithmetic, text search and specialist prerequisites.
- **`C07-Applied DSA for Data, Systems and AI Engineering/`** — Applied bounded-memory, indexing, retrieval and AI/agent resource workloads; specialist engineering bridges.
- **`C08-Interview Preparation, Practice and Integrated Capstones/`** — Pattern transfer, honest assessment, role preparation, practice bank and capstone; integrates learning evidence.

#### Module dependency index

See each module below for SC-level guidance, exact lesson files, project contracts and module support roles. Base tracks apply unless the individual lesson code overrides them. `G` files are governance, not algorithms. Explicit previews are studied at D1 until the owner topic. Lesson-by-lesson teaching and verification will occur in the individual module roadmaps, not by rewriting them here.

| ID | Module | Base track | Entry dependencies |
|---|---|---|---|
| 00 | `00-Stage-3-Overview/` | G | — |
| 01 | `01-Complexity-and-Big-O/` | C | 00 |
| 02 | `02-Coding-Interview-Method-and-Correctness/` | C | 01 |
| 03 | `03-Python-Interview-Coding-Toolkit/` | C | 01 02 |
| 04 | `04-Arrays-Strings-and-Hashing/` | C | 03 |
| 05 | `05-Prefix-Suffix-and-Cumulative-Patterns/` | C | 04 |
| 06 | `06-Two-Pointers-and-Fast-Slow-Patterns/` | C | 04 10-basic |
| 07 | `07-Sliding-Window-and-Contiguous-Range-Patterns/` | C | 05 06 12-basic |
| 08 | `08-Binary-Search-and-Monotone-Feasibility/` | C | 04 01 |
| 09 | `09-Recursion-and-Divide-and-Conquer/` | C | 02 03 |
| 10 | `10-Sorting-Selection-and-Partitioning/` | C | 04 09 17-basic |
| 11 | `11-Linked-Lists-and-Pointer-Manipulation/` | C | 04 06 09 |
| 12 | `12-Stacks-Queues-Deques-and-Monotonic-Structures/` | C | 03 04 |
| 13 | `13-Matrices-Grids-and-Simulation/` | C | 04 05 |
| 14 | `14-Intervals-Sweep-Line-and-Ordered-Collections/` | C | 05 10 17-basic |
| 15 | `15-Trees-Binary-Search-Trees-and-Traversal-Patterns/` | C | 09 11 12 |
| 16 | `16-Tries-Prefix-Trees-and-Compressed-Tries/` | A | 04 15 |
| 17 | `17-Heaps-Priority-Queues-and-Data-Structure-Design/` | C | 03 04 11 12 |
| 18 | `18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/` | C | 12 13 15 17-basic |
| 19 | `19-Backtracking-and-Combinatorial-Search/` | C | 09 13 |
| 20 | `20-Greedy-Algorithms-and-Optimization/` | C | 02 10 14 17 |
| 21 | `21-Dynamic-Programming-Foundations-and-Core-Patterns/` | C | 09 08 13 19 20 |
| 22 | `22-Bit-Manipulation-and-Bitwise-Algorithms/` | A | 03 04 |
| 23 | `23-Advanced-Dynamic-Programming-and-State-Space-Optimization/` | A | 21 18 22 15 12 |
| 24 | `24-Advanced-Graph-Algorithms-and-Tree-Structures/` | A | 18 15 17 20 |
| 25 | `25-Range-Query-Data-Structures/` | A | 05 08 15 22 |
| 26 | `26-String-Algorithms-and-Text-Search/` | A | 04 05 15 16 21 |
| 27 | `27-Math-Number-Theory-Combinatorics-and-Geometry/` | A | 01 02 22 |
| 28 | `28-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms/` | A | 19 20 21 23 24 25 26 |
| 29 | `29-Probabilistic-Streaming-and-Advanced-Data-Structures/` | S | 04 05 12 17 22 27 |
| 30 | `30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/` | S | 04 10 14 17 25 |
| 31 | `31-Similarity-Search-Retrieval-and-AI-Algorithms/` | S | 04 15 16 17 18 24 26 29 |
| 32 | `32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/` | S | 12 14 17 18 20 21 29 |
| 33 | `33-Interview-Pattern-Recognition-and-Constraint-Driven-Selection/` | G | 04 05 06 07 08 10 11 12 15 17 18 19 20 21 |
| 34 | `34-Online-Assessments-and-Implementation-Debugging/` | G | 02 03 33 |
| 35 | `35-Live-Coding-Interviews-and-Follow-Up-Variations/` | G | 02 33 34 |
| 36 | `36-Company-and-Role-Specific-Interview-Preparation/` | G | 00 33 35 |
| 37 | `37-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems/` | G | 00; ongoing from 04 |
| 38 | `38-DSA-Capstones-and-Final-Interview-Readiness/` | G | core gates 33–37; selected electives |

### 4.2 Shared standards and templates

Apply these to every applicable learning artifact. The following are proposed uses inferred from exact filenames; contents were not supplied.

- `README.md` — Index the templates, explain which artifacts are mandatory and where to store evidence; link to stage policy.
- `algorithm-template-and-correctness-proof-template.md` — Specify contract, representation, pseudocode, invariant/induction/exchange/state proof, termination and limitations.
- `applied-algorithm-benchmark-template.md` — Record environment, workloads, seed, setup, baseline, repeated runs, time/memory/quality, limitations and reproduction commands.
- `brute-force-oracle-and-differential-testing-template.md` — Define independent exact baseline, exhaustive small domain, random seed, failure shrink and regression; compare results.
- `complexity-and-constraint-analysis-template.md` — Declare input dimensions, operation model, best/worst/expected/amortized, auxiliary and output costs; validate resource assumptions.
- `interview-mock-scorecard-template.md` — Score problem framing, proof, code, costs, tests, communication, assistance and follow-up using `stage-completion-standard.md`.
- `lesson-teaching-and-practice-standard.md` — Apply prerequisites → theory → examples → dry run → proof → Python → tests → independent practice → gate.
- `online-assessment-review-template.md` — Capture duration, allowed tools, independent answers, hidden-test failures, resource issues and fresh retest.
- `original-to-redesigned-migration-register.md` — Record actual old/new path pairs, preservation, rationale and approval; no fabricated historical migration; this roadmap changes no paths.
- `pattern-recognition-and-counterexample-template.md` — Record recognition hypothesis, constraints, invariant, invalid signal, counterexample and alternative.
- `problem-record-and-source-attribution-template.md` — Unique problem ID, origin, URL/version/license, difficulty, tags and attempt evidence; no copied restricted prompts.
- `python-reference-implementation-and-test-template.md` — Pure callable, contract, version, inputs/outputs, tests, reproduction command and actual execution record.
- `readiness-rubric-and-remediation-template.md` — Evidence level, gate score, critical issues, remediation and independent retest.
- `role-specific-preparation-template.md` — Role/level, official dated hiring evidence, topic depth, workload project and target mock; separate inference.
- `spaced-repetition-and-error-log-template.md` — Attempt history, root cause, minimal counterexample, regression and review dates.

### 4.3 Module-by-module, SC-by-SC and topic-by-topic map

Read the exact lesson filenames below in prerequisite-aware order (`learning-sequence-and-prerequisite-map.md`); numbers preserve the source tree, not always execution order. Each SC has a tailored learning method and inherited project/gate. Use the lesson teaching standard and the generation prompt at lesson depth: contract, purpose, mechanism, prerequisites, worked example, mathematics, Python implementation where applicable, proof, cost, alternatives, tests, errors, exercises, applications and mastery. The map supplies actionable scope rather than duplicating lesson prose. The project contracts are proposed acceptance overlays; actual project files must be checked before work.


#### `C01-Algorithmic Foundations and Problem-Solving/`


##### `00-Stage-3-Overview/`

**Base track:** G. **Prerequisites:** —.

**What and why:** Set objectives, diagnostic baseline and learning contract; read stage maps before coding; choose target roles and create evidence ledger.  
**How and mastery evidence:** Use small search/sort routines to establish baseline; record unknowns without using hints.  
**Practical integration:** 00 toolkit: build minimal search/sort API, correctness cases and reproducible baseline; extend in 38.

**Independent checkpoint (proposed):** Create a blank evidence ledger, complete the entry diagnostic and record one search baseline and one sorting baseline. Mark untested skills as unknown; begin the toolkit without requiring its final capstone features.

###### `SC01-Learning-Prerequisites-and-Progress/` — G

Run the diagnostic, choose track and create milestone/evidence plan before starting.

- `core-advanced-and-specialist-track-map.md` — G.
- `discrete-mathematics-prerequisite-and-readiness-check.md` — G.
- `learning-plan.md` — G.
- `progress-tracker-and-readiness-checklist.md` — G.
- `stage-prerequisites-and-learning-objectives.md` — G.

###### `SC02-Topic-Patterns-Practice-and-Role-References/` — G

Build a cross-index of topic, pattern, practice and role references; check links against root policies.

- `dsa-topic-map-and-interview-coverage.md` — G.
- `pattern-and-prerequisite-map.md` — G.
- `pattern-index.md` — G.
- `practice-bank-manifest.md` — G.
- `role-wise-dsa-relevance-map.md` — G.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-algorithm-toolkit-and-benchmark.md` — Synthetic arrays and query sizes → reusable baseline search/sort functions, tests and timing script; verify results against built-ins and grow during stage; no advanced code required at entry.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Stage-3-Overview.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `01-Complexity-and-Big-O/`

**Base track:** C. **Prerequisites:** 00.

**What and why:** Count primitive operations and input dimensions; derive O/Theta/Omega, cases, amortization, recursion and bit/output costs; distinguish decidability from runtime.  
**How and mastery evidence:** Compare n, n log n, n²; count triangular loops and doubling; audit actual slicing/copying costs and profile instead of extrapolating universal thresholds.  
**Practical integration:** Collection benchmark: append versus front insertion and membership; audit: given constraints estimate memory and operations, then test growth.

**Independent checkpoint (proposed):** For n = 8 and 16, count a triangular loop and a halving loop by hand. Derive their growth, then measure a safe range of sizes; explain why timings do not constitute a proof of asymptotic complexity.

###### `SC01-Algorithm-Foundations-and-Asymptotic-Notation/` — C

Define input and output, count primitives and distinguish asymptotic bounds; graph growth on small n.

- `01-what-an-algorithm-is.md` — C.
- `02-counting-steps-and-growth.md` — C.
- `03-big-o-notation.md` — C.
- `04-time-vs-space-complexity.md` — C.
- `05-big-theta-and-big-omega-bounds.md` — C.

###### `SC02-Case-Analysis-Amortization-and-Cost-Models/` — C

Analyze per-case and amortized costs with explicit input-size and integer bit assumptions.

- `06-best-average-and-worst-case-analysis.md` — C.
- `07-amortized-analysis.md` — C.
- `15-input-size-cost-models-and-bit-complexity.md` — C.

###### `SC03-Loop-Recursion-and-Output-Sensitive-Analysis/` — C

Trace loops and recursive trees; count call depth and output cost separately.

- `08-complexity-analysis-of-loops-and-recursion.md` — C.
- `09-nested-dependent-loops-and-logarithmic-growth.md` — C.
- `10-recursion-stack-and-output-sensitive-complexity.md` — C.
- `11-comparing-algorithmic-complexities.md` — C.

###### `SC04-Empirical-Performance-and-Constraint-Budgets/` — C

Compare actual measurements across increasing sizes; diagnose constraint, TLE and MLE without fixed machine-independent budgets.

- `12-measuring-real-performance-in-python.md` — C.
- `13-constraint-driven-complexity-budgets-and-python-overheads.md` — C.
- `14-time-limit-exceeded-vs-memory-limit-exceeded.md` — C.

###### `SC05-Computability-and-Algorithmic-Limits/` — A

Understand halting/decidability at D1, distinguish uncomputability from an expensive solvable problem.

- `16-computability-decidability-and-halting-problem-intuition.md` — A.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-benchmark-python-collections.md` — Generate sequences with repeated keys; compare list/set/deque operations on identical workload; report raw repetitions, interpreter, input sizes, memory and observed scaling; avoid claiming timing from complexity alone.
- `02-constraint-budget-and-complexity-audit.md` — Given several synthetic constraints and candidate algorithms → operation-count and memory-budget audit; justify each bound and benchmark sizes safely; distinguish bit cost/output size and empirical limit.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Complexity-and-Big-O.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `02-Coding-Interview-Method-and-Correctness/`

**Base track:** C. **Prerequisites:** 01.

**What and why:** Formalize contract, examples and counterexamples; prove invariant initialization, maintenance and termination; induction for recursion, exchange for greedy, state completeness for DP.  
**How and mastery evidence:** Start with exhaustive baseline on a bounded small domain; remove repeated work; verbalize proof before code, test independently, then practise a follow-up that invalidates assumptions.  
**Practical integration:** Baseline interview: independently solve and score; timed mock: record reasoning, hints, correctness and next action.

**Independent checkpoint (proposed):** Given an array with duplicates, define a pair-finding contract, write a correct exhaustive approach and prove the optimized variant. Produce a counterexample to a tempting wrong rule and record hint use.

###### `SC01-Problem-Framing-Communication-and-Examples/` — C

Write a precise contract, examples and counterexamples; practise aloud before coding.

- `01-structured-problem-solving-framework.md` — C.
- `02-clarifying-requirements-and-constraints.md` — C.
- `03-communicating-while-coding.md` — C.
- `04-constructing-examples-and-counterexamples.md` — C.

###### `SC02-Baseline-Optimization-and-Bottleneck-Analysis/` — C

Derive brute force then remove repeated work and explain preserved correctness.

- `05-brute-force-to-optimized-solution.md` — C.
- `06-bottleneck-analysis-and-reusing-computation.md` — C.

###### `SC03-Correctness-Proofs-Invariants-and-Proof-Techniques/` — C

Establish initialization, maintenance, termination, induction, exchange and DP state obligations with small proofs.

- `07-invariants-and-proof-driven-problem-solving.md` — C.
- `08-loop-invariants-and-termination.md` — C.
- `09-induction-and-recursive-correctness.md` — C.
- `10-exchange-arguments-and-greedy-counterexamples.md` — C.
- `11-state-definition-and-proof-obligations.md` — C.

###### `SC04-Complexity-Testing-and-Debugging/` — C

Estimate cost before code, construct boundary tests and trace a failing example.

- `12-explaining-time-and-space-complexity.md` — C.
- `13-testing-and-edge-cases.md` — C.
- `14-debugging-under-interview-conditions.md` — C.

###### `SC05-Interview-Recovery-and-Readiness/` — G

Log hints and partial answers honestly; score fresh mock and schedule retest.

- `15-how-to-ask-for-and-use-interviewer-hints.md` — G.
- `16-partial-solutions-and-recovering-when-stuck.md` — G.
- `17-interview-readiness-rubric.md` — G.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-timed-mock-interview-scorecard.md` — Use fresh prompt and fixed mock duration; output scorecard, transcript or notes, tests, complexity and remediation; separate hints from independent result.
- `02-baseline-interview-and-correctness-review.md` — Unseen baseline problem → complete contract, naive solution, correctness proof, counterexample and diagnostic score; retest new problem after remediation.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Coding-Interview-Method-and-Correctness.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `03-Python-Interview-Coding-Toolkit/`

**Base track:** C. **Prerequisites:** 01 02.

**What and why:** Revisit Python containers, iteration, sorting, deque, heapq, bisect, itertools, cache, math and bitwise semantics; implement platform-specific signatures and local harness.  
**How and mastery evidence:** Measure list front-pop versus deque, test priority ties with unorderable payloads; note bisect insertion linear, hash lookup expected not guaranteed.  
**Practical integration:** Toolkit/harness: expose pure functions, node classes, stdin wrapper and parameterized tests; verify interpreter and no I/O side effects.

**Independent checkpoint (proposed):** Build a standard-library-only harness. Verify stable equal-key sorting, bisect insertion boundaries and heap tie handling with non-comparable payloads. Explain which functions mutate input and which allocate a new container.

###### `SC01-Python-Collections-Iteration-and-Sorting/` — C

Compare collection operations and key-based stable sort with explicit mutation policy.

- `01-python-list-dict-set-tuple-and-operation-costs.md` — C.
- `02-enumerate-zip-range-and-unpacking.md` — C.
- `03-sorting-with-key-and-stability.md` — C.
- `04-counter-defaultdict-and-dict-get.md` — C.

###### `SC02-Queues-Heaps-and-Ordered-Search/` — C

Trace deque, heap invariant, priority ties and insertion boundaries; measure search versus insertion.

- `05-deque-and-queue-operation-costs.md` — C.
- `06-heapq-priority-tuples-and-tie-breakers.md` — C.
- `07-bisect-left-right-and-insertion-costs.md` — C.

###### `SC03-Combinatorics-Memoization-and-Numeric-Utilities/` — C

Generate combinations lazily, use hashable memoization keys and test numeric helpers.

- `08-itertools-combinations-and-permutations.md` — C.
- `09-functools-cache-lru-cache-and-state-hashability.md` — C.
- `10-math-gcd-isqrt-inf-and-integer-arithmetic.md` — C.

###### `SC04-Recursion-Mutation-and-Integer-Semantics/` — C

Track stack depth, slice allocation, object aliasing and arbitrary-precision bit semantics.

- `11-recursion-depth-and-iterative-alternatives.md` — C.
- `12-slicing-copying-aliasing-and-mutation-costs.md` — C.
- `13-integer-bitwise-semantics-and-negative-values.md` — C.

###### `SC05-Environment-Contracts-and-Test-Harnesses/` — C

Pin runtime, test input/output and node signatures; use a minimal harness and permitted APIs.

- `14-python-version-and-standard-library-availability.md` — C.
- `15-interview-function-signatures-and-node-classes.md` — C.
- `16-input-parsing-output-and-minimal-local-test-harness.md` — C.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-python-dsa-template-and-test-harness.md` — Platform-style signatures and local stdin fixtures → Python template with pure callable, node definitions and tests; check empty/malformed inputs per contract and runtime compatibility.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Python-Interview-Coding-Toolkit.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


#### `C02-Sequence, Search, Sorting and Range Patterns/`


##### `04-Arrays-Strings-and-Hashing/`

**Base track:** C. **Prerequisites:** 03.

**What and why:** Model contiguous indexing, immutable strings, resizable list and hash table collision handling; scan/frequency/complement/dedup; in-place placement, marking, partition, majority and max subarray.  
**How and mastery evidence:** Draw buckets and resize; compare pair oracle to hash map, verify duplicates; index marking needs known value domain and mutation permission; verify majority if not promised.  
**Practical integration:** Hash map: collision-heavy insert/update/delete/resize; array toolkit: scan and counts; in-place drill: compare multiset, stable removal and mutation contract.

**Independent checkpoint (proposed):** Implement two-sum with duplicate keys and compare to all index pairs on small arrays. Verify the distinct-index requirement, mutation contract and hash assumptions; for majority voting distinguish promised from unpromised majority.

###### `SC01-Sequence-Representation-and-Hash-Table-Fundamentals/` — C

Draw dynamic-array resize and hash collision resolution; distinguish array slots from references.

- `01-arrays-and-dynamic-arrays.md` — C.
- `02-strings-and-immutability.md` — C.
- `03-hash-tables-internals.md` — C.
- `04-hashing-collisions-and-performance-tradeoffs.md` — C.

###### `SC02-Hash-Based-Lookup-Frequency-and-Deduplication/` — C

Scan, count and lookup complements or signatures; prove seen-prefix membership.

- `05-hash-map-and-set-patterns.md` — C.
- `06-frequency-counting-patterns.md` — C.
- `10-complement-lookup-two-sum-and-pair-counting.md` — C.
- `11-anagrams-and-frequency-signatures.md` — C.
- `12-set-membership-deduplication-and-longest-consecutive-sequence.md` — C.

###### `SC03-String-and-Sequence-Problem-Semantics/` — C

Distinguish substring, subsequence, subset and scan invariants with counterexamples.

- `07-string-manipulation-and-patterns.md` — C.
- `08-subarrays-substrings-and-subsequences.md` — C.
- `09-linear-search-and-linear-scan-invariants.md` — C.
- `19-subarray-vs-subsequence-vs-subset-and-counterexamples.md` — C.

###### `SC04-In-Place-Compaction-Placement-and-Partitioning/` — A

Derive write/read boundaries, index domain and three partition regions; core compaction remains D3.

- `13-in-place-array-compaction-and-stable-removal.md` — C.
- `14-cyclic-sort-style-index-placement.md` — A.
- `15-in-place-marking-and-missing-duplicate-values.md` — A.
- `17-dutch-national-flag-and-in-place-partitioning.md` — C.

###### `SC05-Majority-Voting-and-Maximum-Subarray/` — C

Cancel candidate counts and verify strict majority; derive best-ending-here recurrence, test all-negative input.

- `16-boyer-moore-voting-and-majority-element.md` — C.
- `18-kadane-and-maximum-subarray-patterns.md` — C.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-build-a-hash-map-from-scratch.md` — Sequence of insert/get/delete/update operations → scratch hash map using chosen collision strategy; compare to dict, deliberately collide keys, verify resizing and deletion preserve all keys; expected costs under stated hash assumptions versus adversarial worst-case costs.
- `02-array-and-string-problem-toolkit.md` — Arrays and strings → functions for scan, frequency, pairs and dedup; differential against exhaustive small inputs; preserve order and mutation contract.
- `03-in-place-array-and-hashing-pattern-drill.md` — Bounded-value arrays and duplicate-heavy fixtures → compaction, marking, placement and partition drills; verify stable output when specified, multiset, domain restrictions and constant auxiliary claim.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Arrays-Strings-and-Hashing.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `05-Prefix-Suffix-and-Cumulative-Patterns/`

**Base track:** C. **Prerequisites:** 04.

**What and why:** Use half-open prefix sums, suffix product and extrema; hash prior prefix frequencies for signed subarrays; remainder/XOR invariants; differences for offline range updates.  
**How and mastery evidence:** Start P[0]=0; compute P[r]-P[l]; query prior prefix before increment; compare products with zeros; restore differences via prefix scan.  
**Practical integration:** Prefix oracle: all subarrays of small signed arrays; compare sum/count/remainder results, empty ranges and repeated updates.

**Independent checkpoint (proposed):** For [2, -1, 3], compute prefixes [0, 2, 1, 4] and query [1, 3) = 2. Compare signed target-sum counts with exhaustive enumeration; include target zero and an empty range.

###### `SC01-Prefix-Suffix-Aggregates-and-Range-Boundaries/` — C

Establish half-open indexing and identity prefix before subtracting endpoints.

- `01-prefix-sums.md` — C.
- `02-prefix-suffix-and-cumulative-patterns.md` — C.
- `10-zero-based-half-open-range-boundaries.md` — C.

###### `SC02-Prefix-Hashing-Modular-and-XOR-Counting/` — C

Count earlier equal/remainder/XOR prefixes; test zeros and signed values.

- `03-prefix-sum-with-hash-map-and-subarray-counts.md` — C.
- `04-prefix-remainder-and-divisible-subarrays.md` — C.
- `05-prefix-xor-and-xor-subarrays.md` — C.

###### `SC03-Products-and-Running-Extrema/` — A

Use left/right products and running extrema; compare zero-containing inputs to baseline.

- `06-prefix-suffix-products-without-division.md` — A.
- `07-running-minimum-maximum-and-best-difference.md` — C.

###### `SC04-Difference-Arrays-and-Cumulative-Frequency/` — C

Accumulate difference endpoints, then prefix; distinguish offline batch from dynamic updates.

- `08-difference-arrays-for-basic-range-updates.md` — C.
- `09-cumulative-frequency-and-range-counting.md` — C.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-prefix-sum-and-subarray-oracle.md` — Signed integer arrays, ranges and target → prefix query and count functions; compare exhaustive subarrays, check empty half-open range, target zero and modulo/XOR variants.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Prefix-Suffix-and-Cumulative-Patterns.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `06-Two-Pointers-and-Fast-Slow-Patterns/`

**Base track:** C. **Prerequisites:** 04 10-basic.

**What and why:** Maintain pointers to eliminate candidate pairs, compact, merge and partition; derive k-sum duplication rules; fast/slow cycle on deterministic successor.  
**How and mastery evidence:** Trace sorted pair search and prove eliminated row/column; counterexample on unsorted data; distinguish identity from equality in cycles.  
**Practical integration:** Two-pointer library: compare sorted pairs, intersection, compaction and cycle detection against simple oracles; verify no pointer stalls.

**Independent checkpoint (proposed):** Trace sorted pair search on [1, 2, 4, 7] for target 6; justify every discarded region. Construct an unsorted counterexample and explain identity versus equal values for a cyclic node chain.

###### `SC01-Pointer-Fundamentals-and-Movement-Invariants/` — C

Trace same/opposite direction pointers, show progress and valid elimination.

- `01-two-pointers.md` — C.
- `02-opposite-direction-pointers-and-sorted-pair-search.md` — C.
- `03-same-direction-pointers-and-in-place-compaction.md` — C.
- `10-pointer-movement-invariants-and-failure-cases.md` — C.

###### `SC02-Sorted-Sequence-Pair-Sum-Merge-and-Partition/` — C

Merge/intersect sorted sequences and skip duplicates; test sort+scan, k-sum after simpler pairs.

- `04-three-sum-k-sum-and-duplicate-skipping.md` — A.
- `05-merging-and-intersection-of-sorted-sequences.md` — C.
- `06-partitioning-and-dutch-national-flag-application.md` — C.
- `09-sorting-and-searching-combinations.md` — C.

###### `SC03-Fast-Slow-Pointers-and-Cycle-Detection/` — C

Model deterministic successor, trace cycle entry and prove phase relationship.

- `07-fast-and-slow-pointers.md` — C.
- `08-floyd-cycle-detection-on-functional-graphs.md` — C.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-two-pointer-pattern-library.md` — Sorted and mutable sequences, deterministic successors → pair/merge/compaction/cycle library; compare brute force and identity-based oracle; test duplicates, no-match and singletons.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Two-Pointers-and-Fast-Slow-Patterns.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `07-Sliding-Window-and-Contiguous-Range-Patterns/`

**Base track:** C. **Prerequisites:** 05 06 12-basic.

**What and why:** Maintain fixed running aggregate or monotone validity in variable window; frequency maps, minimum coverage, at-most/exactly counts and monotonic deque preview.  
**How and mastery evidence:** Dry run add/remove and window length; signed sum invalidates usual shrink rule; count exactly k as at-most(k)-at-most(k-1) when the predicates count the same objects and their set difference is exactly the objects with integer measure k.  
**Practical integration:** Log window analyzer: synthetic ordered events, max/count distinct, empty/gaps and out-of-order policy; compare all windows.

**Independent checkpoint (proposed):** Trace a size-two sum window on [3, 1, 4, 2] (4, 5, 6). Contrast a signed-sum counterexample with a monotone validity condition; independently compare the chosen algorithm with enumeration.

###### `SC01-Fixed-and-Variable-Window-Fundamentals/` — C

Derive fixed aggregate and variable validity; trace grow/shrink loops.

- `01-sliding-window.md` — C.
- `02-fixed-window-running-aggregate.md` — C.
- `03-variable-window-validity-and-shrinking.md` — C.

###### `SC02-Frequency-Coverage-and-Window-Counting/` — C

Use frequency maps, coverage and at-most subtraction when the set difference corresponds exactly to the requested count.

- `04-frequency-map-window-and-distinct-elements.md` — C.
- `05-minimum-window-coverage-pattern.md` — A.
- `06-at-most-k-to-exactly-k-counting.md` — A.
- `07-longest-shortest-and-counting-windows.md` — C.

###### `SC03-Advanced-Windows-Counterexamples-and-Deques/` — A

Construct signed/nonmonotone counterexamples; defer monotonic deque mastery to M12.

- `08-advanced-two-pointers-and-sliding-window.md` — A.
- `09-negative-values-and-nonmonotone-window-counterexamples.md` — A.
- `10-monotonic-deque-window-preview-with-module-12.md` — A.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-log-window-analyzer.md` — Synthetic timestamp-ordered logs → window counts, maxima and distinct IDs; compare exhaustive windows, define event order and expiration, bounded buffer and signed aggregate caveat.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Sliding-Window-and-Contiguous-Range-Patterns.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `08-Binary-Search-and-Monotone-Feasibility/`

**Base track:** C. **Prerequisites:** 04 01.

**What and why:** Maintain half-open/closed search invariants, first/last duplicate bounds; extend to rotated arrays, peaks, matrices and monotone answer feasibility.  
**How and mastery evidence:** Test first true, all false, all true and empty; distinguish real precision from integer termination; duplicates can degrade rotated search to linear.  
**Practical integration:** Search/window library: reuse 07; boundary/feasibility suite: compare linear first-true and exhaustive minimum feasible result.

**Independent checkpoint (proposed):** On [1, 2, 2, 4], find the first and one-past-last position of 2 (1 and 3). Prove the interval invariant; test empty and absent keys. For answer search, show that the predicate is monotone before using it.

###### `SC01-Binary-Search-Templates-Boundaries-and-Invariants/` — C

Use half-open bounds and first/last insertion rules; prove invariant and termination.

- `01-binary-search.md` — C.
- `02-closed-and-half-open-binary-search-templates.md` — C.
- `03-lower-bound-upper-bound-first-and-last-occurrence.md` — C.
- `04-duplicates-and-insertion-position.md` — C.
- `08-invariants-and-search-space-reduction.md` — C.

###### `SC02-Structured-Search-Rotations-Peaks-and-Matrices/` — A

Prove structural sortedness or peak conditions; duplicate rotations may degrade.

- `05-search-in-rotated-sorted-arrays-with-and-without-duplicates.md` — A.
- `06-peak-finding-and-mountain-array-search.md` — A.
- `07-search-in-sorted-matrices.md` — A.

###### `SC03-Monotone-Answer-Search-and-Feasibility/` — C

Define a monotone Boolean predicate before search; compute cost per feasibility check.

- `09-binary-search-on-the-answer.md` — C.
- `10-monotonicity-and-binary-search-on-the-answer.md` — C.
- `11-constructing-monotone-predicates-and-feasibility-checks.md` — C.

###### `SC04-Precision-Termination-and-Boundary-Pitfalls/` — C

Test no true/all true, precision and termination; integer midpoint safety differs by language.

- `12-integer-vs-real-valued-search-and-precision.md` — A.
- `13-pitfalls-overflow-midpoint-off-by-one-and-infinite-loops.md` — C.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-search-and-window-pattern-library.md` — Sorted arrays and contiguous queries → common search/window API; reuse 07 solutions and validate empty, duplicate and absent key cases; separate sortedness precondition.
- `02-binary-search-boundary-and-feasibility-test-suite.md` — Integer answer ranges, monotone predicates and duplicate keys → lower/upper/first-true test suite; compare exhaustive search and detect deliberately nonmonotone misuse.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Binary-Search-and-Monotone-Feasibility.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `10-Sorting-Selection-and-Partitioning/`

**Base track:** C. **Prerequisites:** 04 09 17-basic.

**What and why:** Derive insertion, selection, bubble, merge and quicksort; stable/adaptive/in-place distinctions; selection, randomized pivots, inversion counts, counting/radix/bucket and heapsort.  
**How and mastery evidence:** Tag equal keys to test stability; compare to sorted; random pivot expected linear quickselect but quadratic worst case; noncomparison requires key assumptions.  
**Practical integration:** Sorting benchmark: random/sorted/reverse/duplicate data; selection differential: kth against sorted, record input copies and seed.

**Independent checkpoint (proposed):** Sort tagged equal-key records and inspect tie order; verify output is a sorted permutation. Compare kth selection with sorted indexing, then repeat with all-equal data and explicitly record input copying.

###### `SC01-Sorting-Fundamentals-Stability-and-Complexity/` — C

Trace elementary sorts and stable keys, then contrast comparison lower bound and model.

- `01-sorting-algorithms.md` — C.
- `02-insertion-selection-bubble-and-stability-tradeoffs.md` — C.
- `03-stable-in-place-and-adaptive-sorting.md` — C.
- `13-comparison-sort-lower-bound-and-when-noncomparison-sorts-apply.md` — C.

###### `SC02-Merge-Quicksort-and-Partition-Invariants/` — C

Implement merge and partition, prove sorted-permutation invariant and test random pivots; inversion count extension.

- `04-merge-sort-and-quick-sort.md` — C.
- `05-merge-and-partition-loop-invariants.md` — C.
- `06-randomized-pivots-and-quicksort-worst-case.md` — C.
- `14-inversion-counting-with-merge-sort.md` — A.

###### `SC03-Selection-and-Top-K/` — A

Select kth element via partition and compare heap; randomized expectation not worst-case.

- `07-selection-algorithms-and-quickselect.md` — C.
- `08-quickselect-for-kth-and-top-k.md` — C.

###### `SC04-Noncomparison-Sorting-and-Frequency-Patterns/` — A

Validate key domain, digit count and bucket distribution before linear-sort claims.

- `09-counting-radix-and-bucket-sort.md` — A.
- `10-non-comparison-sorting-and-top-k-frequent-patterns.md` — A.

###### `SC05-Python-Sorting-and-Heap-Based-Sorting/` — C

Prefer tested stable built-in sort in practical code; implement heapsort after M17 basics.

- `11-sorting-in-python-timsort-and-custom-comparators.md` — C.
- `12-custom-key-multikey-sort-and-sort-then-scan.md` — C.
- `15-heapsort-and-in-place-heap-based-sorting.md` — C.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-sorting-benchmark.md` — Random/sorted/reverse/nearly sorted/duplicate arrays → sorting comparison; verify same multiset and stable tie order when promised, record copy and mutation effects and scaling.
- `02-sorting-and-selection-differential-benchmark.md` — Small randomized arrays and rank k → kth/partition/sort differential harness; compare sorted oracle, test invalid ranks, random pivot seed and worst-case discussion.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Sorting-Selection-and-Partitioning.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `13-Matrices-Grids-and-Simulation/`

**Base track:** C. **Prerequisites:** 04 05.

**What and why:** Represent rectangular grids and traversal, transpose/rotation, markers, 2D prefix/difference, neighbor bounds and synchronous simulation; sparse formats awareness.  
**How and mastery evidence:** Avoid repeated-row aliasing; compare rotation with copy, apply next-state buffer, count nonzeros vs dense size.  
**Practical integration:** Grid toolkit: rectangle traversal, region sums, square rotation and synchronous simulation; tests on empty, thin, rectangular and malformed grids.

**Independent checkpoint (proposed):** Compute a 2D range sum on a small rectangular grid using a direct loop and a prefix table. Test empty, thin and ragged-input policy; explain when an in-place update changes synchronous simulation semantics.

###### `SC01-Matrix-Representation-and-Traversal/` — C

Establish row/column dimensions and traversal bounds; test thin/empty grids.

- `01-multidimensional-arrays-and-matrices.md` — C.
- `02-row-column-diagonal-and-boundary-traversal.md` — C.
- `04-spiral-and-layer-by-layer-traversal.md` — C.

###### `SC02-In-Place-Matrix-Transformations-and-Marking/` — C

Use copy first then in-place transpose/rotate where contract permits; marker sentinel tests.

- `03-matrix-transpose-and-in-place-rotation.md` — C.
- `05-in-place-matrix-marking-and-set-zeroes.md` — C.

###### `SC03-Grid-Aggregation-Neighborhoods-and-Simulation/` — C

Derive inclusion-exclusion, neighbor bounds and next-state versus in-place update.

- `06-two-dimensional-prefix-sums-and-difference-arrays.md` — C.
- `07-matrix-neighbor-coordinates-and-boundary-checking.md` — C.
- `08-grid-simulation-and-synchronous-vs-in-place-updates.md` — C.

###### `SC04-Sparse-Matrix-Representation/` — S

Learn COO/CSR/CSC awareness; compare nonzero layout and memory on small matrix.

- `09-sparse-matrix-coo-csr-csc-representation-intuition.md` — S (D1 awareness unless selected).

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-matrix-and-grid-simulation-toolkit.md` — Rectangular grids → traversal, prefix-region queries, rotation and synchronous simulation; test empty/ragged policy, one-row/column and no aliasing; compare simple copied implementation.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Matrices-Grids-and-Simulation.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `14-Intervals-Sweep-Line-and-Ordered-Collections/`

**Base track:** C. **Prerequisites:** 05 10 17-basic.

**What and why:** Define closed/half-open intervals, merge/intersect/complement, sort events and tie order; resource count, coordinate compression, ordered queries; greedy preview.  
**How and mastery evidence:** Use [start,end) for bookings, end events before start at same time; distinguish ranks from physical distance; bisect search vs insertion.  
**Practical integration:** Sweep/room allocation lab: compare event counts with explicit timeline, verify non-overlap, peak concurrency and touching endpoints.

**Independent checkpoint (proposed):** For half-open bookings [1, 3) and [3, 5), show why the peak active count is one. Compare sweep counts and assigned resources with a small independent model, and explain the tie-order convention.

###### `SC01-Interval-Semantics-Merging-and-Set-Operations/` — C

Define interval endpoint semantics, sort and merge/intersect; test touching endpoints.

- `01-interval-based-problem-patterns.md` — C.
- `02-merge-intervals-and-interval-optimization.md` — C.
- `03-interval-insertion-intersection-and-complement.md` — C.
- `04-closed-vs-half-open-intervals-and-tie-breaking.md` — C.

###### `SC02-Sweep-Line-Events-and-Resource-Allocation/` — C

Create events and active count, derive room count with end-before-start for half-open intervals.

- `05-intervals-and-sweep-line-algorithms.md` — C.
- `06-event-sweep-and-active-interval-counts.md` — C.
- `07-meeting-room-and-resource-allocation-problems.md` — C.

###### `SC03-Coordinate-Compression-and-Ordered-Collections/` — A

Compress ranks without pretending to preserve distances; compare bisect, tree and multiset needs.

- `08-coordinate-compression.md` — A.
- `09-ordered-maps-sets-multisets-and-rank-queries.md` — A.
- `10-python-bisect-costs-and-balanced-tree-alternatives.md` — A.

###### `SC04-Greedy-Interval-Selection-Preview/` — C

Preview earliest-finish selection, return to proof in M20.

- `11-interval-greedy-selection-preview-with-module-20.md` — C.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-interval-sweep-and-room-allocation-lab.md` — Half-open intervals → merged ranges, peak overlap and room assignments; verify each allocation and peak against discrete timeline oracle, end/start ties and zero-duration policy.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Intervals-Sweep-Line-and-Ordered-Collections.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


#### `C03-Abstract and Advanced Data Structures/`


##### `11-Linked-Lists-and-Pointer-Manipulation/`

**Base track:** C. **Prerequisites:** 04 06 09.

**What and why:** Represent node identity, sentinels and singly/doubly/circular links; reverse, splice, detect cycle, merge, intersection, restore palindrome; random-pointer copy.  
**How and mastery evidence:** Draw links before assignment; keep next node before overwrite; test empty/singleton, cycle and shared tails; distinguish O(1) deletion when the required links are already known (e.g., predecessor in a singly linked list or a node in a doubly linked list) from search.  
**Practical integration:** Pointer invariant lab: operations and transformations; validate forward/backward links, identity, length and no unintended cycles.

**Independent checkpoint (proposed):** Reverse a three-node chain on paper, preserving the next reference before rewiring. Test empty, singleton and shared-tail identity fixtures; verify restoration when the problem promises no lasting mutation.

###### `SC01-List-Representation-Sentinels-and-Operations/` — C

Draw node references and sentinel links before each operation; preserve bidirectional invariant.

- `01-singly-and-doubly-linked-lists.md` — C.
- `02-node-references-and-singly-doubly-circular-list-operations.md` — C.
- `03-dummy-head-sentinels-and-boundary-safe-insertion-removal.md` — C.

###### `SC02-Reversal-and-Sublist-Transformations/` — C

Reverse nodes iteratively before recursion; verify sublist bounds and preserved suffix.

- `04-in-place-iterative-and-recursive-list-reversal.md` — C.
- `05-reverse-sublist-and-k-group-reversal.md` — A.

###### `SC03-Fast-Slow-Pointers-Cycles-and-Position-Finding/` — C

Trace fast/slow pointers and prove cycle entry or nth-from-end distance.

- `06-fast-and-slow-pointer-linked-list-problems.md` — C.
- `07-cycle-entry-and-cycle-length.md` — C.
- `08-middle-node-and-nth-from-end.md` — C.

###### `SC04-Merging-Identity-and-Structural-Restoration/` — C

Merge sorted lists and check identity, restore mutated palindrome input.

- `09-merge-two-sorted-lists-and-k-way-merge-preview.md` — C.
- `10-intersection-by-node-identity.md` — C.
- `11-palindrome-list-and-restore-original-structure.md` — C.

###### `SC05-Copying-Reordering-Partitioning-and-Circular-Lists/` — A

Copy random links with map, reorder/partition and validate circular traversal termination.

- `12-copy-list-with-random-pointer.md` — A.
- `13-reorder-and-partition-linked-lists.md` — C.
- `14-circular-linked-list-traversal-and-josephus-intuition.md` — A.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-linked-list-implementation-and-pointer-invariant-lab.md` — Node operation traces → singly/doubly list and reversal/merge/cycle lab; assert identity and forward/back links, length, sentinel correctness and restoration; test lost-link regression.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Linked-Lists-and-Pointer-Manipulation.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `12-Stacks-Queues-Deques-and-Monotonic-Structures/`

**Base track:** C. **Prerequisites:** 03 04.

**What and why:** Implement LIFO/FIFO/deque/ring, augmented stacks and queue via stacks; parse delimiters/expressions; maintain monotonic candidate order and remove stale indices.  
**How and mastery evidence:** Trace stack push/pop and ring wrap; prove each index pushed/popped at most once; compare extrema with brute force; parse invalid input explicitly.  
**Practical integration:** Toolkit: compare sequence traces with deque; monotone oracle: exhaustive histogram and window max/min; handle equal values.

**Independent checkpoint (proposed):** Trace queue-via-stacks and a duplicate-heavy monotonic deque. Check against simple models, and account for each element entering and leaving the candidate structure rather than claiming every individual operation has constant worst-case time.

###### `SC01-Stack-Queue-Deque-and-Augmented-Structures/` — C

Implement stack/queue/deque, ring capacity and augmented min invariant; compare traces.

- `01-stacks.md` — C.
- `02-queues-and-deques.md` — C.
- `03-circular-queues-and-ring-buffers.md` — C.
- `04-queue-using-stacks-and-stack-using-queues.md` — C.
- `05-min-stack-and-augmented-stacks.md` — C.

###### `SC02-Expression-Parsing-and-Stack-String-Processing/` — C

Parse nested delimiters and expressions with grammar and invalid-input tests.

- `06-expression-parsing-and-balanced-delimiters.md` — C.
- `07-expression-evaluation-infix-postfix-and-basic-parser.md` — A.
- `15-stack-based-string-reduction-and-nested-decoding.md` — C.

###### `SC03-Monotonic-Stacks-and-Range-Extrema/` — C

Maintain candidate stack order, settle equal-value policy and compare next-greater outputs; histogram extension.

- `08-monotonic-stack.md` — C.
- `09-increasing-vs-decreasing-monotonic-stacks.md` — C.
- `10-next-greater-smaller-and-previous-element-patterns.md` — C.
- `11-daily-temperatures-stock-span-and-circular-next-greater.md` — C.
- `12-largest-rectangle-in-histogram-and-maximal-rectangle.md` — A.

###### `SC04-Monotonic-Queues-Window-Extrema-and-Amortization/` — C

Maintain deque expiry and dominance; count amortized pushes/pops and compare window oracle.

- `13-monotonic-queues.md` — C.
- `14-sliding-window-maximum-and-minimum-with-monotonic-deque.md` — C.
- `16-amortized-analysis-of-monotonic-structures.md` — C.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-build-a-stack-queue-and-deque-toolkit.md` — Operation traces → scratch stack, FIFO, ring/deque and min stack; compare Python list/deque models; test overflow/underflow, wraparound and queue-via-stacks amortization.
- `02-monotonic-stack-and-deque-brute-force-oracle.md` — Heights and window sizes → monotonic extrema/next element/histogram results; compare exhaustive small arrays, duplicates and boundary indices; account for amortized operations.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Stacks-Queues-Deques-and-Monotonic-Structures.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `15-Trees-Binary-Search-Trees-and-Traversal-Patterns/`

**Base track:** C. **Prerequisites:** 09 11 12.

**What and why:** Model rooted binary trees, DFS/BFS, subtree aggregates, views, BST search/insert/delete, duplicate policy, LCA, reconstruct and serialize.  
**How and mastery evidence:** Return local results instead of global state; BST operations depend on height; prove traversal induction and test skewed trees, malformed serialization.  
**Practical integration:** Tree toolkit: traverse, validate BST, LCA and round-trip serialization; compare traversal to independent stack/queue implementation.

**Independent checkpoint (proposed):** Traverse a skewed tree iteratively and recursively; validate a BST using global bounds, not only local child comparisons. Round-trip a serialized tree and compare both values and shape.

###### `SC01-Tree-Representation-and-Traversal-Fundamentals/` — C

Draw tree shape, traversal orders and iterative stack/queue alternatives.

- `01-tree-terminology.md` — C.
- `02-binary-tree-node-representation-and-structural-invariants.md` — C.
- `03-tree-traversals.md` — C.
- `04-preorder-inorder-postorder-recursive-and-iterative.md` — C.
- `05-recursive-and-iterative-tree-problems.md` — C.
- `06-level-order-and-zigzag-bfs.md` — C.

###### `SC02-Path-Subtree-and-Structural-Properties/` — C

Derive subtree returns, height/diameter and path states; test skewed and negative values.

- `07-root-to-leaf-paths-and-path-sums.md` — C.
- `08-tree-height-depth-diameter-and-balance.md` — C.
- `09-subtree-aggregation-and-postorder-return-values.md` — C.

###### `SC03-Tree-Views-and-Boundaries/` — A

Compute views with explicit tie order; compare to BFS/DFS oracle.

- `10-tree-views-boundaries-and-vertical-order.md` — A.
- `11-binary-tree-views-and-tree-properties.md` — A.

###### `SC04-BST-Operations-Order-and-Balancing/` — C

Define BST duplicate policy, validate global ranges and implement insert/search/delete; balanced awareness.

- `12-binary-search-trees.md` — C.
- `13-binary-search-tree-validation-and-operations.md` — C.
- `14-bst-kth-smallest-and-inorder-ordering.md` — C.
- `18-balanced-trees-intuition.md` — A.

###### `SC05-Ancestor-Queries-Reconstruction-and-Serialization/` — A

Distinguish general vs BST LCA, reconstruction assumptions and serialization sentinel; round trip.

- `15-lowest-common-ancestor.md` — C.
- `16-reconstructing-trees-from-traversal-sequences.md` — A.
- `17-serialization-and-deserialization-of-trees.md` — C.

###### `SC06-Recursive-State-and-Correctness-Pitfalls/` — C

Avoid shared/global state leaking across calls; verify repeatability and recursion limit.

- `19-tree-recursion-global-state-pitfalls.md` — C.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-binary-tree-algorithm-toolkit.md` — Binary/BST fixtures → traversal, validation, depth/LCA/serialization toolkit; test skew, duplicates per policy, round-trip shape and repeated call state; iterative fallback.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Trees-Binary-Search-Trees-and-Traversal-Patterns.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `16-Tries-Prefix-Trees-and-Compressed-Tries/`

**Base track:** A. **Prerequisites:** 04 15.

**What and why:** Trie insert/delete/prefix count, autocomplete, longest prefix; wildcard/XOR, radix compression and trie+backtracking.  
**How and mastery evidence:** Trace shared prefixes and terminal markers; delete only unused branches; compare against startswith and test empty key; revisit combined search after 19 and XOR after 22.  
**Practical integration:** Autocomplete: return deterministic prefix matches, update/delete counts, compare to scan; measure memory and build/query tradeoffs.

**Independent checkpoint (proposed):** Insert car and cart, then delete car without deleting cart. Verify prefix matches against a scan; document empty-key semantics and memory overhead. Defer XOR and combined search until their prerequisites are met.

###### `SC01-Trie-Representation-Operations-and-Prefix-Applications/` — A

Draw terminal vs prefix nodes; insert, count and delete without removing shared branches.

- `01-tries-and-prefix-search.md` — A.
- `02-trie-insertion-deletion-and-prefix-counting.md` — A.
- `03-autocomplete-and-longest-prefix-matching.md` — A.

###### `SC02-Trie-Variants-Compression-and-Search-Integration/` — S

Compare wildcard/XOR/compressed trie and trie-guided search; defer combined mastery until prerequisites.

- `04-trie-variants-wildcard-and-xor-tries.md` — S (D1 awareness unless selected).
- `05-compressed-tries-radix-trees-and-memory-tradeoffs.md` — S (D1 awareness unless selected).
- `06-trie-plus-backtracking-word-search.md` — S (D1 awareness unless selected).

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-autocomplete-with-a-trie.md` — Words and updates → autocomplete with trie and deterministic result order; compare scan, test prefixes that are full words, delete shared branches safely; record build and query memory/time.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Tries-Prefix-Trees-and-Compressed-Tries.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `17-Heaps-Priority-Queues-and-Data-Structure-Design/`

**Base track:** C. **Prerequisites:** 03 04 11 12.

**What and why:** Array heap invariant, heapify, top-k, k-way merge, median, scheduling and lazy deletion; indexed PQ, tournament tree and composite caches; rate limiter preview.  
**How and mastery evidence:** Use (priority, sequence, payload) for ties; heap root only guaranteed extremum; test stale entries; map+linked list for LRU, LFU ties need policy.  
**Practical integration:** Top-k: compare sorted baseline; median: compare prefixes; LRU/LFU: trace eviction against simple model; composite lab: test timestamps, ties and empty state.

**Independent checkpoint (proposed):** Compare a size-k streaming heap with sorting every prefix, handling k=0 separately. Trace priority ties and cache eviction; for a selected LRU implementation verify the mapping and recency-order invariant.

###### `SC01-Heap-Fundamentals-and-Priority-Queue-Operations/` — C

Implement sift-up/down and heapify; verify parent-child condition and stable priority ties.

- `01-heap-structure.md` — C.
- `02-heapq-in-python.md` — C.
- `03-min-max-heaps-and-heapify-cost.md` — C.

###### `SC02-Top-K-Merging-Medians-and-Heap-Selection/` — C

Maintain bounded top-k and two-heap balance; merge k streams with heap heads.

- `04-top-k-problems.md` — C.
- `05-merging-sorted-streams.md` — C.
- `06-k-way-merge-sorted-linked-lists-and-streams.md` — C.
- `07-two-heaps-and-running-medians.md` — C.
- `09-heap-based-search-and-selection.md` — C.

###### `SC03-Priority-Scheduling-and-Advanced-Heap-Design/` — A

Model scheduling and lazy deletion, compare indexed/tournament structure; bound stale memory.

- `08-scheduling-with-priority-queues.md` — C.
- `10-priority-queue-design-tradeoffs.md` — A.
- `11-lazy-deletion-and-stale-heap-entries.md` — A.
- `12-tournament-trees-and-k-way-selection.md` — A.
- `13-indexed-priority-queues-and-decrease-key.md` — A.

###### `SC04-Composite-Structures-Caches-and-Randomized-Sets/` — A

Compose map/list/cache and array/map set; define ties, update invariants and timestamps; LRU core extension.

- `14-designing-data-structures-with-combined-components.md` — C.
- `15-lru-cache-design.md` — C.
- `16-lfu-cache-design.md` — A.
- `17-time-based-key-value-store-and-design-problems.md` — A.
- `18-randomized-set-o1-insert-delete-and-sample.md` — A.

###### `SC05-Streaming-Trackers-and-Resource-Control-Design/` — A

Compare exact streaming trackers and limiter; test resource cap and timestamp semantics; production follow-ups in 32.

- `19-design-streaming-median-and-frequency-trackers.md` — A.
- `20-design-rate-limiter-and-cache-followups.md` — A.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-top-k-streaming-tracker.md` — Stream of numbers and k → bounded top-k tracker; compare each prefix with sort, handle k=0/k>n and ties, O(k) heap storage.
- `02-running-median-service.md` — Streaming values → running median sequence with two heaps; verify balance/order and exact sorted median, choose even-count numeric policy, test duplicates and negative values.
- `03-implement-an-lru-cache.md` — get/put traces + capacity → LRU map/list implementation; compare slow ordered model, verify map/list bijection, zero capacity, updates and eviction; expected O(1) with hashing assumptions.
- `04-implement-an-lfu-cache.md` — Access traces + capacity → LFU with explicit recency tie rule; compare model scanning frequency and last access, verify frequency buckets, minimum frequency and capacity invariants.
- `05-composite-data-structure-interview-lab.md` — Mixed operations → time-indexed map/randomized set/priority queue scenarios; test duplicate timestamps, stale entries, random seed and invalid operations; document chosen contracts and memory.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Heaps-Priority-Queues-and-Data-Structure-Design.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `25-Range-Query-Data-Structures/`

**Base track:** A. **Prerequisites:** 05 08 15 22.

**What and why:** Choose static prefix/sparse table or dynamic Fenwick/segment; define identity, combine and lazy composition; offline Mo, order statistics, persistence awareness.  
**How and mastery evidence:** Trace point updates and intervals, compare against slice; overlapping sparse-table queries need idempotence; lazy updates require compatible operation.  
**Practical integration:** Range engine: interleaved query/update oracle; dynamic statistics: random updates, ranks and boundaries; test empty and duplicate values.

**Independent checkpoint (proposed):** Compare prefix, Fenwick and segment-tree choices for static versus online updates. For a selected structure test random operation traces against a direct array model; state whether ranges are half-open and how empty queries behave.

###### `SC01-Range-Query-Fundamentals-and-Prefix-Difference-Arrays/` — C

Define half-open static range query, additive prefix and offline difference reuse; compare list scan.

- `01-range-query-problem-fundamentals.md` — C.
- `02-prefix-sums-for-range-queries.md` — C.
- `03-difference-arrays-and-range-updates.md` — C.

###### `SC02-Fenwick-Trees-and-Dynamic-Prefix-Queries/` — A

Trace Fenwick lowbit and update/prefix paths; verify every interval with list oracle.

- `04-fenwick-tree-binary-indexed-tree.md` — A.
- `05-fenwick-tree-point-updates-and-prefix-queries.md` — A.

###### `SC03-Segment-Trees-Updates-and-Lazy-Propagation/` — A

Define segment combine/identity, point update and lazy tag composition; compare recursive/iterative implementations.

- `06-segment-tree-fundamentals.md` — A.
- `07-segment-tree-range-queries-and-point-updates.md` — A.
- `08-lazy-propagation-for-range-updates.md` — A.
- `09-iterative-segment-trees.md` — A.

###### `SC04-Static-Range-Queries-and-Structure-Selection/` — A

Compare static idempotent sparse-table queries vs prefix sums and dynamic trees; document algebra and memory.

- `10-sparse-table-for-static-range-queries.md` — A.
- `11-choosing-between-prefix-sums-fenwick-and-segment-trees.md` — A.
- `12-range-query-complexity-and-correctness.md` — A.
- `17-range-minimum-query-and-idempotent-operations.md` — A.

###### `SC05-Advanced-Offline-Dynamic-and-Persistent-Structures/` — S

Study sqrt/Mo offline, interval/merge-sort/order-statistics trees and persistence awareness; measure on chosen workload.

- `13-sqrt-decomposition-and-mos-algorithm.md` — S (D1 awareness unless selected).
- `14-interval-trees-and-merge-sort-trees.md` — S (D1 awareness unless selected).
- `15-order-statistics-trees-and-dynamic-rank.md` — S (D1 awareness unless selected).
- `16-persistent-segment-tree-awareness.md` — S (D1 awareness unless selected).

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-range-query-engine.md` — Array plus interleaved point updates/range queries → prefix/Fenwick/segment comparison; verify each operation against list, identity and half-open bounds; benchmark static/dynamic workload.
- `02-dynamic-range-statistics-tool.md` — Mutable multiset/rank/range statistics → chosen dynamic structure; compare sorted list, duplicates and invalid ranks; evaluate memory and update/query tradeoff.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Range-Query-Data-Structures.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


#### `C04-Graph Algorithms and Network Optimization/`


##### `18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/`

**Base track:** C. **Prerequisites:** 12 13 15 17-basic.

**What and why:** Choose adjacency list/matrix/edge list; BFS/DFS, components, bipartite, multi-source and implicit state; topo, DSU, Dijkstra.  
**How and mastery evidence:** Mark visited on enqueue; directed cycle uses active path; DSU only models suitable connectivity; Dijkstra needs nonnegative weights; include disconnected nodes.  
**Practical integration:** Dependency resolver: reject cycles, verify every edge order; BFS lab: compare distances to repeated single-source and DSU connectivity to DFS.

**Independent checkpoint (proposed):** Compare BFS distances on a small unweighted graph with explicit path lengths. Verify directed topological order against all edges, test disconnected components, and reject Dijkstra for unrestricted negative edge weights.

###### `SC01-Graph-Representation-and-Cost-Models/` — C

Map graph model and cost to representation, preserve isolated vertices and direction.

- `01-graph-representations.md` — C.
- `02-directed-vs-undirected-and-weighted-vs-unweighted-graphs.md` — C.
- `03-adjacency-list-matrix-edge-list-and-space-costs.md` — C.

###### `SC02-BFS-DFS-Connectivity-and-Grid-Traversal/` — C

Implement BFS/DFS and flood fill, mark state correctly and distinguish cycle rules.

- `04-breadth-first-search.md` — C.
- `05-depth-first-search.md` — C.
- `06-connected-components-and-cycle-detection.md` — C.
- `07-grid-and-matrix-graph-problems.md` — C.
- `08-flood-fill-and-connected-regions.md` — C.

###### `SC03-BFS-Distances-State-Spaces-and-Bipartite-Graphs/` — C

Multi-source BFS, shortest unit paths and bipartite coloring; define full visited state.

- `09-multi-source-bfs-and-distance-transform.md` — C.
- `10-shortest-path-in-unweighted-graphs.md` — C.
- `11-bfs-state-space-and-visited-state-design.md` — C.
- `12-bipartite-graphs-and-two-coloring.md` — C.

###### `SC04-DAGs-and-Topological-Ordering/` — C

Kahn indegrees and DFS topological ordering, detect directed cycles.

- `13-topological-sort.md` — C.
- `14-kahn-algorithm-and-dfs-topological-sort.md` — C.

###### `SC05-Union-Find-and-Dynamic-Connectivity/` — C

Trace parent/rank compression, prove components merge; compare connectivity to BFS.

- `15-union-find.md` — C.
- `16-union-by-rank-size-and-path-compression.md` — C.
- `17-disjoint-set-connectivity-and-cycle-detection.md` — C.

###### `SC06-Dijkstra-and-Implicit-Graph-Applications/` — C

Heap Dijkstra on nonnegative weights; skip stale entries, reconstruct paths; graph cloning preserves identity mapping.

- `18-dijkstra-shortest-paths.md` — C.
- `19-dijkstra-stale-entries-path-reconstruction-and-negative-edge-counterexample.md` — C.
- `20-graph-cloning-and-implicit-graphs.md` — C.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-dependency-resolver.md` — Directed task dependencies → valid topo order or explicit cycle failure; check every edge, isolated nodes and duplicate policy; compare Kahn vs DFS.
- `02-multi-source-bfs-and-connectivity-lab.md` — Graph/grid and sources → shortest unit distances, components and DSU results; compare repeated single-source search or explicit graph connectivity, include unreachable nodes and cycles.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `24-Advanced-Graph-Algorithms-and-Tree-Structures/`

**Base track:** A. **Prerequisites:** 18 15 17 20.

**What and why:** Bellman-Ford, Floyd-Warshall, constrained path, A*, bidirectional and 0-1 BFS; MST, SCC, bridges, flow/matching, balanced trees, LCA, PageRank and hardness.  
**How and mastery evidence:** Use negative edge/cycle tests, directedness and reachable negative cycle rules; compare shortest-path algorithms only on valid domains; distinguish Hamiltonian from Eulerian.  
**Practical integration:** Routing comparison: cross-check algorithms on overlap; critical path: topo/longest DAG path; correctness lab: cuts, SCC and balanced invariants on tiny fixtures.

**Independent checkpoint (proposed):** Choose an advanced graph technique and verify on small disconnected, cyclic or weighted examples as applicable. For flow check capacity and conservation; for tree queries define root and query assumptions.

###### `SC01-Graph-Selection-and-Advanced-Shortest-Paths/` — A

Choose shortest path based on weight/density; use negative-cycle and heuristic counterexamples.

- `01-graph-algorithm-selection-guide.md` — A.
- `02-bellman-ford-shortest-paths.md` — A.
- `03-floyd-warshall-all-pairs-shortest-paths.md` — A.
- `08-shortest-paths-with-special-constraints.md` — A.
- `10-a-star-search-and-heuristics.md` — A.
- `11-bidirectional-search-and-0-1-bfs.md` — A.
- `17-graph-algorithm-complexity-and-tradeoffs.md` — A.

###### `SC02-Spanning-Trees-Connectivity-and-Dependency-Analysis/` — A

Build MST/cut and SCC/low-link proofs, compare implementations; dynamic DSU extension.

- `04-minimum-spanning-trees-kruskal-and-prim.md` — A.
- `05-strongly-connected-components.md` — A.
- `06-bridges-and-articulation-points.md` — A.
- `07-advanced-union-find-patterns.md` — A.
- `09-advanced-topological-ordering-and-dependency-analysis.md` — A.
- `23-strongly-connected-components-tarjan-vs-kosaraju.md` — A.

###### `SC03-Path-Feasibility-and-Computational-Hardness/` — S

Contrast Euler degree conditions and Hamiltonian hardness, awareness rather than blanket solver mastery.

- `12-eulerian-and-hamiltonian-paths-introduction.md` — A.
- `16-hamiltonian-path-and-np-completeness-awareness.md` — S (D1 awareness unless selected).

###### `SC04-Network-Flow-Matching-and-Assignment/` — S

Form residual graph and matching model; certify flow/cut and assignment; algorithm-specific proofs before production use.

- `13-network-flow-and-max-flow-min-cut-introduction.md` — S (D1 awareness unless selected).
- `14-bipartite-matching-introduction.md` — S (D1 awareness unless selected).
- `15-hungarian-assignment-algorithm-intuition.md` — S (D1 awareness unless selected).
- `24-max-flow-edmonds-karp-and-dinic-awareness.md` — S (D1 awareness unless selected).

###### `SC05-Balanced-Trees-Traversal-and-Ancestor-Queries/` — A

Trace rotations, color/height invariant, Euler intervals and binary lifting; Morris temporary links must be restored.

- `18-avl-trees-and-rotations.md` — A.
- `19-red-black-trees-and-balancing-invariants.md` — A.
- `20-morris-traversal-and-constant-space-traversal.md` — S (D1 awareness unless selected).
- `21-euler-tour-and-subtree-queries.md` — A.
- `22-binary-lifting-and-fast-lca.md` — A.

###### `SC06-Iterative-Graph-Ranking/` — S

Derive PageRank iteration assumptions, convergence tolerance and dangling-node policy.

- `25-pagerank-and-iterative-graph-ranking.md` — S (D1 awareness unless selected).

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-graph-routing-and-algorithm-comparison.md` — Weighted graph fixtures → shortest paths and distances using applicable algorithms; compare on common valid domain, test unreachable, negative edges/cycles and path validity; record graph density and costs.
- `02-dependency-analysis-and-critical-path-tool.md` — Task DAG + durations → topological critical path and dependency impact; compare small path enumeration, reject cycles, distinguish precedence-only critical path from limited-resource schedule.
- `03-advanced-graph-correctness-and-selection-lab.md` — Small graphs and ordered trees → compare MST/SCC/cut/selected flow or balance invariants; use exhaustive or independent references, explain when each is invalid and selected specialist depth.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Advanced-Graph-Algorithms-and-Tree-Structures.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


#### `C05-Algorithm Design Paradigms and Optimization/`


##### `09-Recursion-and-Divide-and-Conquer/`

**Base track:** C. **Prerequisites:** 02 03.

**What and why:** Build base case, strictly smaller subproblem, return value and stack frame; recursion tree vs call depth; divide, solve, combine; solve common recurrences and explicit stack conversion.  
**How and mastery evidence:** Trace merge sort and recursively sum list by index (avoid slices); prove induction and compare iterative stack for long depth.  
**Practical integration:** Equivalence lab: recursive and iterative traversal or reduction; identical outputs incl empty; record stack limit and peak auxiliary space.

**Independent checkpoint (proposed):** Draw the calls of a recursive sum on three elements. Prove its base and progress cases; derive merge-sort level costs under a stated model and explain why recursion depth and total work differ.

###### `SC01-Recursion-Call-Stack-and-Complexity/` — C

Draw call frames, base case and decreasing input; distinguish stack from total calls.

- `01-recursion-and-the-call-stack.md` — C.
- `02-recursion-trees-and-recursive-complexity.md` — C.
- `03-base-cases-progress-and-recursive-return-values.md` — C.
- `04-recursion-tree-vs-call-stack-and-auxiliary-space.md` — C.

###### `SC02-Divide-and-Conquer-Recurrences-and-Combine-Invariants/` — C

Split, solve, combine; derive recurrence under exact assumptions and prove combine invariant.

- `05-divide-and-conquer.md` — C.
- `06-recurrence-relations-and-master-theorem-intuition.md` — C.
- `09-divide-and-conquer-combine-invariants.md` — C.

###### `SC03-Recursive-Applications-and-Explicit-Stack-Simulation/` — C

Replace recursion by explicit frames where needed; compare outputs and peak stack cost.

- `07-recursive-array-and-string-problems.md` — C.
- `08-iterative-simulation-with-explicit-stack.md` — C.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-recursive-to-iterative-equivalence-lab.md` — Nested structure or sequence → recursive and explicit-stack equivalent function; check empty/deep inputs, order and returned values; log stack and runtime measurements.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Recursion-and-Divide-and-Conquer.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `19-Backtracking-and-Combinatorial-Search/`

**Base track:** C. **Prerequisites:** 09 13.

**What and why:** Enumerate decisions using choose/explore/undo, distinct permutations and subsets; sound pruning, constraint propagation, word search, queens, Sudoku and partitions.  
**How and mastery evidence:** Count branching/output, restore mutable state; compare complete output sets to brute force; prove pruning cannot remove valid solutions.  
**Practical integration:** Puzzle solver: define legal input, validate every solution and unsatisfiable case, compare tiny inputs to exhaustive search.

**Independent checkpoint (proposed):** Generate all subsets of three distinct items (8 outputs). Compare output sets against a bitmask enumerator after bit basics or a simple exhaustive baseline; account for the output length and verify restoration of recursive state.

###### `SC01-Backtracking-Templates-and-Combinatorial-Enumeration/` — C

Choose/explore/undo; implement combinations/subsets/permutations and handle duplicate choices.

- `01-backtracking.md` — C.
- `02-permutations-combinations-and-subsets.md` — C.
- `03-include-exclude-and-choice-loop-templates.md` — C.
- `04-combination-sum-and-reuse-vs-no-reuse.md` — C.
- `05-duplicate-aware-subsets-and-permutations.md` — C.

###### `SC02-Constraints-Pruning-and-Search-Correctness/` — C

Define legal choices and prove pruning sound, count search space and restore state.

- `06-constraint-satisfaction-and-pruning.md` — C.
- `07-combinatorial-counting-and-search-space-pruning.md` — C.
- `12-pruning-correctness-and-undoing-state.md` — C.

###### `SC03-Grid-Puzzle-and-Partitioning-Applications/` — A

Extend to grid word search, queens, Sudoku and palindrome partitions; use bounded small cases.

- `08-word-search-and-grid-backtracking.md` — C.
- `09-n-queens-and-constraint-propagation.md` — A.
- `10-sudoku-and-search-ordering.md` — A.
- `11-palindrome-partitioning-and-solution-enumeration.md` — C.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-backtracking-puzzle-solver.md` — Small puzzle/grid/constraint assignments → solution or unsatisfiable indication; verify every returned solution, restoration and complete tiny enumeration; bound branching and runtime.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Backtracking-and-Combinatorial-Search.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `20-Greedy-Algorithms-and-Optimization/`

**Base track:** C. **Prerequisites:** 02 10 14 17.

**What and why:** Derive greedy-choice proof using exchange/stays-ahead/cut; scheduling, reachability, gas station, Huffman and resource assignment.  
**How and mastery evidence:** Earliest finish solves unweighted interval cardinality, not weighted; test greedy coin change on [1,3,4], target 6; use DP for failures.  
**Practical integration:** Interval optimizer: enumerate subsets as oracle; resource planner: compare small optimal allocations, identify heuristic gaps.

**Independent checkpoint (proposed):** Compare earliest-finish interval selection against exhaustive subsets on small valid instances. Change the objective to weighted reward and demonstrate why the unweighted proof no longer applies.

###### `SC01-Greedy-Fundamentals-Proof-and-Counterexamples/` — C

Prove exchange/stays-ahead/cut, disprove tempting local rules and compare DP.

- `01-greedy-algorithm-fundamentals.md` — C.
- `02-greedy-choice-property-and-correctness.md` — C.
- `07-proving-or-disproving-a-greedy-strategy.md` — C.
- `08-greedy-vs-dynamic-programming.md` — C.
- `09-exchange-arguments-stays-ahead-and-cut-property.md` — C.
- `12-greedy-failure-counterexamples-and-dp-alternatives.md` — C.

###### `SC02-Interval-Reachability-and-Circular-Optimization/` — C

Trace earliest finish, reachable frontier and circular feasibility; test empty/touching cases.

- `03-interval-scheduling-and-activity-selection.md` — C.
- `04-jump-game-and-reachability-patterns.md` — C.
- `05-gas-station-and-circular-optimization-problems.md` — C.

###### `SC03-Greedy-Construction-Resource-Assignment-and-Scheduling/` — A

Derive Huffman and heap-assisted assignments; verify only stated objective and assumptions.

- `06-huffman-coding-and-greedy-construction.md` — A.
- `10-sorting-based-greedy-and-resource-assignment.md` — C.
- `11-heap-assisted-greedy-and-task-scheduling.md` — C.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-interval-scheduling-optimizer.md` — Unweighted intervals → max-count nonoverlap selection; exhaustive subset oracle, tie/endpoint policy and exchange proof; show weighted counterexample.
- `02-resource-allocation-planner.md` — Synthetic tasks/resources → feasible greedy plan and objective score; compare small exhaustive optimum, document assumptions and gap; no universal heuristic-optimal claim.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Greedy-Algorithms-and-Optimization.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `21-Dynamic-Programming-Foundations-and-Core-Patterns/`

**Base track:** C. **Prerequisites:** 09 08 13 19 20.

**What and why:** Define state, transition, base, order and impossible values; memo/tabulate, 1D/2D, knapsack, sequence/grid, reconstruction, stock, palindrome and segmentation.  
**How and mastery evidence:** Write recurrence before implementation; descending 0/1 update, ascending unbounded; distinguish combinations vs permutations, substring vs subsequence; check rolling memory dependencies.  
**Practical integration:** Fuzzy matcher: edit distance oracle; pattern library: reconstruction and empty cases; recurrence lab: exhaustive tiny instances and changed constraints.

**Independent checkpoint (proposed):** For a small knapsack instance, define state, base cases, impossible states and transition order. Compare with all subsets; if compressing space, demonstrate that iteration order preserves the intended reuse policy.

###### `SC01-DP-State-Transitions-and-Execution-Strategies/` — C

State sufficient information, transitions, bases, evaluation order and impossible states.

- `01-what-dynamic-programming-is.md` — C.
- `02-state-transition-and-base-case-design.md` — C.
- `03-memoization-vs-tabulation.md` — C.
- `22-impossible-states-infinity-and-overflow-awareness.md` — C (D1 awareness unless selected).

###### `SC02-One-and-Two-Dimensional-DP-Foundations/` — C

Trace 1D and 2D table using smallest cases; compare memo and tabulation.

- `04-one-dimensional-dp-patterns.md` — C.
- `05-climbing-stairs-house-robber-and-min-cost-path.md` — C.
- `06-two-dimensional-dp-patterns.md` — C.

###### `SC03-Knapsack-Subset-Sum-and-Counting/` — C

Distinguish 0/1 and unbounded update order, count vs min, combinations vs permutations.

- `07-knapsack-and-subset-sum.md` — C.
- `08-zero-one-knapsack-update-order-and-subset-sum.md` — C.
- `09-unbounded-knapsack-and-coin-change.md` — C.
- `10-counting-vs-minimization-and-order-of-combinations.md` — C.
- `11-partition-equal-subset-and-target-sum.md` — C.

###### `SC04-Grid-and-Sequence-Dynamic-Programming/` — C

Derive grid, edit/LCS and LIS recurrences; compare optimized LIS only with valid definition.

- `12-grid-path-and-matrix-dp.md` — C.
- `13-edit-distance-and-sequence-alignment.md` — C.
- `14-longest-common-subsequence-and-longest-common-substring.md` — C.
- `15-longest-increasing-subsequence.md` — C.
- `16-lis-quadratic-dp-and-binary-search-optimization.md` — A.

###### `SC05-Reconstruction-and-Space-Optimization/` — C

Store parent pointers then assess which rows can be discarded; prove memory reduction.

- `17-reconstructing-optimal-solutions-and-parent-pointers.md` — C.
- `18-space-optimization-in-dynamic-programming.md` — C.

###### `SC06-State-Machine-Palindrome-and-Segmentation-DP/` — A

Model stock state machines, palindrome cuts and word segmentation; test impossible and empty states.

- `19-state-machine-dp-stock-trading-and-maximum-profit.md` — C.
- `20-palindrome-dp-and-minimum-cuts.md` — A.
- `21-word-break-and-segmentation-dp.md` — C.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-fuzzy-text-matcher.md` — String pairs → edit distance and optional alignment; verify empty/equal strings, compare exhaustive recursive oracle on tiny inputs, state transition and memory.
- `02-dynamic-programming-pattern-library.md` — Grid/sequence/knapsack fixtures → DP library with state descriptions and reconstruction; test impossible states, capacity order and output, compare memo/tabulation.
- `03-dp-recurrence-derivation-and-brute-force-validation.md` — Tiny exhaustive instances → recurrence derivations, brute-force vs DP checks and memory-optimized variants; test changed constraints and parent-pointer loss.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Dynamic-Programming-Foundations-and-Core-Patterns.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `23-Advanced-Dynamic-Programming-and-State-Space-Optimization/`

**Base track:** A. **Prerequisites:** 21 18 22 15 12.

**What and why:** Interval/partition/tree/reroot/DAG DP; bitmask/digit/game and multidimensional DP; monotonic queue, divide-and-conquer optimization and convex hull trick prerequisites.  
**How and mastery evidence:** Count states × transitions; derive order, validate tight/leading-zero flags; prove monotonic optimizer conditions before applying speedup.  
**Practical integration:** State-design/oracle lab: compare optimized and naive recurrence, reconstruct answer where required; audit memory and exponential masks.

**Independent checkpoint (proposed):** Select a DP optimization and write the unoptimized recurrence first. Compare against it on small cases, including unreachable states. Identify the property required for the optimization; do not use it merely because it is faster on a sample.

###### `SC01-Interval-Partition-Tree-and-DAG-DP/` — A

Derive interval/tree/DAG order and reroot transitions; compare against independent small enumeration.

- `01-interval-and-partition-dp.md` — A.
- `02-tree-dynamic-programming.md` — A.
- `03-rerooting-dp-and-all-node-answers.md` — A.
- `07-dag-dynamic-programming.md` — A.

###### `SC02-Bitmask-Digit-Game-and-Resource-State-DP/` — A

Specify mask, tight/leading-zero and game state; count state dimensions and resource limits.

- `04-bitmask-dynamic-programming-introduction.md` — A.
- `05-bitmask-dynamic-programming.md` — A.
- `06-digit-dp-tight-leading-zero-and-state-design.md` — A.
- `08-game-theory-state-minimax-and-memoization.md` — A.
- `09-multidimensional-resource-constrained-dp.md` — A.

###### `SC03-Advanced-Transition-and-Complexity-Optimization/` — S

Apply deque/binary-search transition optimization only with proof; divide-conquer/CHT awareness unless selected.

- `10-dp-with-monotonic-queue-and-binary-search.md` — S (D1 awareness unless selected).
- `11-divide-and-conquer-dp-optimization-awareness.md` — S (D1 awareness unless selected).
- `12-convex-hull-trick-awareness-and-preconditions.md` — S (D1 awareness unless selected).

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-advanced-dp-state-design-and-oracle-lab.md` — Interval/tree/DAG/subset state cases → baseline and selected optimized DP; prove state sufficiency and transition preconditions, compare exhaustive tiny instances and reconstruct answer if required.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Advanced-Dynamic-Programming-and-State-Space-Optimization.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `28-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms/`

**Base track:** A. **Prerequisites:** 19 20 21 23 24 25 26.

**What and why:** Meet-in-middle, randomized sampling/shuffle, minimax, reduction, offline queries, hybrid sequence/graph/trie/DP, branch-and-bound, hardness and approximation.  
**How and mastery evidence:** Split search and compare exhaustive results; prove admissible bound before pruning; distinguish expected guarantees from empirical heuristic quality.  
**Practical integration:** Hybrid lab/projects: derive component invariants, compare each component and integrated baseline; use changed constraints and failure cases.

**Independent checkpoint (proposed):** Pick a hybrid problem and prove each transformation before combining techniques. Compare with a small exact oracle, then change a constraint and explain which component must change.

###### `SC01-Advanced-Search-Randomization-and-Game-Strategies/` — A

Split exponential search, compare randomized outcomes and minimax states; test seed and unbiased sampling design.

- `01-meet-in-the-middle.md` — A.
- `02-randomized-algorithms-and-hashing-tradeoffs.md` — A.
- `03-game-theory-minimax-and-game-dp.md` — A.
- `04-reservoir-sampling-and-fisher-yates-shuffle.md` — A.

###### `SC02-Algorithm-Selection-Reduction-and-Complexity-Bounds/` — A

Choose paradigm from actual constraints and prove reductions/objective preservation.

- `05-choosing-between-greedy-dp-and-backtracking.md` — A.
- `06-reducing-one-problem-to-a-known-pattern.md` — A.
- `07-approximating-and-bounding-complexity.md` — A.
- `08-problem-reduction-and-transforming-objectives.md` — A.

###### `SC03-Offline-Queries-and-Sequence-Pattern-Combinations/` — A

Combine offline events, heap/map, window/deque, prefix/hash/search and sorted scans; verify each invariant.

- `09-offline-query-processing-and-sort-by-events.md` — A.
- `10-heap-plus-hash-map-and-lazy-deletion.md` — A.
- `11-sliding-window-plus-monotonic-deque.md` — A.
- `12-prefix-sum-plus-hashing-and-binary-search.md` — A.
- `13-binary-search-plus-greedy-feasibility.md` — A.
- `14-sorting-plus-two-pointers-and-interval-sweep.md` — A.

###### `SC04-Graph-Trie-and-DP-Hybrid-Algorithms/` — A

Combine graph, trie and DP only after owner modules; test state sufficiency and pruning.

- `15-graph-plus-bitmask-state-search.md` — A.
- `16-trie-plus-dfs-backtracking.md` — A.
- `17-dynamic-programming-plus-binary-search-and-graph-topology.md` — A.

###### `SC05-Branch-and-Bound-Hardness-and-Approximation/` — S

Branch-and-bound, computational hardness and approximation guarantees; exact small comparator and proven bound required.

- `18-branch-and-bound-vs-backtracking.md` — S (D1 awareness unless selected).
- `19-computationally-hard-problem-families-and-exact-solution-limitations.md` — S (D1 awareness unless selected).
- `20-p-np-np-hard-np-complete-and-polynomial-time-reductions.md` — S (D1 awareness unless selected).
- `21-approximation-algorithms-guarantees-and-heuristic-tradeoffs.md` — S (D1 awareness unless selected).

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-mixed-pattern-challenge-set.md` — Unseen mixed prompts → solution portfolio with rejected alternatives, tests, proof and cost; include at least three distinct hybrid families and exact baselines where feasible.
- `02-hybrid-pattern-transfer-challenge.md` — Modified constraints of mixed prompts → revised algorithms, counterexamples to original and differential tests; defend transfer without tags or hints.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


#### `C06-Specialized Mathematical, Bitwise and String Algorithms/`


##### `22-Bit-Manipulation-and-Bitwise-Algorithms/`

**Base track:** A. **Prerequisites:** 03 04.

**What and why:** Binary representation, masks, XOR, bit count and fixed-width assumptions; bitset subsets, submask enumeration.  
**How and mastery evidence:** For negative Python ints define width explicitly; x & (x-1) for positive x removes low set bit; compare mask enumeration against itertools.  
**Practical integration:** Bitwise exercises/project: compare mask results with sets and exhaustive enumeration; test zero, negatives with explicit width, duplicates.

**Independent checkpoint (proposed):** Verify bit operations on small nonnegative values and explain why Python negative integers require an explicit width for fixed-width tasks. Prove one bit identity and test its boundary conditions.

###### `SC01-Binary-Representation-Masks-and-Integer-Semantics/` — C

Revise masks, binary representation and explicit width for negative Python integers.

- `01-binary-representation-and-bitwise-operators.md` — C.
- `02-bit-masks-and-bit-flags.md` — C.
- `03-setting-clearing-toggling-and-checking-bits.md` — C.
- `04-shifts-and-integer-bit-properties.md` — C.
- `11-python-unbounded-integers-and-fixed-width-masks.md` — C.

###### `SC02-Bit-Counting-XOR-and-Correctness/` — A

Derive XOR and bit counts; test domain assumptions for single/missing element tricks.

- `05-counting-set-bits-and-hamming-weight.md` — C.
- `06-xor-patterns-and-single-number-problems.md` — A.
- `09-bit-tricks-and-common-interview-patterns.md` — A.
- `10-bit-manipulation-correctness-and-edge-cases.md` — A.

###### `SC03-Bitset-Subset-and-Submask-Enumeration/` — A

Enumerate bitsets, subsets and submasks; account for output and arbitrary-size integer cost.

- `07-subsets-using-bitmasks.md` — A.
- `08-bitsets-bitmaps-and-set-operations.md` — A.
- `12-submask-enumeration-and-bitwise-trie-preview.md` — A.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-bitwise-utility-library.md` — Integer/width inputs → mask/bit-count/XOR utility; compare bit representation or set oracle, explicit negative-width contract and invalid inputs.
- `02-subset-enumeration-toolkit.md` — Small sets → enumerate masks/subsets/submasks; compare itertools and counts, verify no duplicates, output-sensitive complexity and zero-mask handling.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Bit-Manipulation-and-Bitwise-Algorithms.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `26-String-Algorithms-and-Text-Search/`

**Base track:** A. **Prerequisites:** 04 05 15 16 21.

**What and why:** Exact matching, prefix/Z functions and periodicity; rolling hash collision checks; palindrome, automata, multi-pattern, suffix structures and LCP.  
**How and mastery evidence:** Compare against naive substring search; overlap and empty pattern contracts; verify equality after hash hit when exactness required; codepoint vs grapheme distinction.  
**Practical integration:** Text search projects: overlapping matches, repeated patterns, collision verification and build/query costs; compare to naive matching.

**Independent checkpoint (proposed):** Match a pattern with overlapping occurrences using a simple scan and a selected string matcher. Test empty-pattern policy and repeated characters; for a rolling hash, distinguish hash agreement from verified equality.

###### `SC01-Exact-Matching-Prefix-Functions-and-Periodicity/` — A

Start naive exact matching then derive prefix/Z fallback and overlap; test empty pattern contract.

- `01-string-matching-fundamentals.md` — A.
- `02-kmp-and-prefix-function.md` — A.
- `03-z-algorithm.md` — A.
- `12-string-periodicity-borders-and-repeated-patterns.md` — S (D1 awareness unless selected).

###### `SC02-Rolling-Hashes-and-Collision-Verification/` — A

Rolling hash candidates plus equality verification, collision test and cost tradeoff.

- `04-rolling-hash-and-rabin-karp.md` — A.
- `05-rabin-karp-and-multi-pattern-hashing.md` — A.
- `11-rolling-hash-collision-verification-and-double-hashing.md` — S (D1 awareness unless selected).

###### `SC03-Palindrome-and-String-DP-Relationships/` — A

Distinguish palindrome and DP formulations; reuse M21, compare substring vs subsequence.

- `06-manacher-and-palindromic-substrings.md` — A.
- `09-longest-common-prefix-and-string-dp-links.md` — S (D1 awareness unless selected).

###### `SC04-Multi-Pattern-Automata-and-Tokenization/` — S

Build multi-pattern automaton/failure links; distinguish matching from tokenizer merge policy.

- `07-aho-corasick-multi-pattern-search.md` — S (D1 awareness unless selected).
- `10-text-processing-for-logs-and-tokenization.md` — S (D1 awareness unless selected).
- `14-automata-based-matching-and-tokenization-boundaries.md` — S (D1 awareness unless selected).

###### `SC05-Suffix-Structures-and-LCP/` — S

Learn suffix array/LCP representation, construction and memory awareness unless specialist selected.

- `08-suffix-arrays-and-suffix-trees-introduction.md` — S (D1 awareness unless selected).
- `13-suffix-array-lcp-construction-awareness.md` — S (D1 awareness unless selected).

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-substring-search-engine-benchmark.md` — Text and patterns → naive/KMP or Z/rolling candidate search; compare all overlapping matches, empty convention and collision verification; log build and query separately.
- `02-log-pattern-scanner-with-aho-corasick.md` — Synthetic logs and multiple keywords → Aho-Corasick scanner and matched positions; compare repeated naive search, suffix/failure outputs and overlapping hits; report alphabet and memory.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-String-Algorithms-and-Text-Search.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `27-Math-Number-Theory-Combinatorics-and-Geometry/`

**Base track:** A. **Prerequisites:** 01 02 22.

**What and why:** GCD/LCM, primes, modular arithmetic, exponentiation, counting, probability and geometry; orientation and sweep.  
**How and mastery evidence:** Derive Euclid with remainder; modular inverse requires coprime; compare combinatorial formula to enumeration; use exact integer cross product and test collinearity.  
**Practical integration:** Math/geometry projects: compare small prime/count/orientation cases with direct computation; document numeric assumptions.

**Independent checkpoint (proposed):** Verify modular inverses only under their existence conditions, test arithmetic at small values, and compare geometric orientation on collinear and non-collinear integer-coordinate examples. Declare the numeric model.

###### `SC01-Number-Theory-Primes-and-Integer-Arithmetic/` — A

Derive Euclid, sieve, modular operations and exponentiation; test zero, primes and coprime conditions.

- `01-gcd-lcm-and-euclidean-algorithm.md` — A.
- `02-primes-and-sieve-of-eratosthenes.md` — A.
- `03-modular-arithmetic-and-fast-exponentiation.md` — A.
- `06-modular-inverses-and-primality-assumptions.md` — A.
- `07-prime-factorization-and-divisor-enumeration.md` — A.
- `08-integer-square-root-and-overflow-aware-arithmetic.md` — A.

###### `SC02-Combinatorics-Probability-and-Counting/` — A

Derive counting/probability model, compare exact enumeration and seeded empirical checks.

- `04-combinatorics-nCr-and-counting-with-modulo.md` — A.
- `05-probability-and-expected-value-for-interviews.md` — A.
- `09-inclusion-exclusion-and-counting-complements.md` — A.

###### `SC03-Computational-Geometry-and-Sweep-Algorithms/` — S

Use integer cross product/orientation and segment intersection including collinear cases; sweep complexity depends on event model.

- `10-basic-computational-geometry-and-line-sweep.md` — S (D1 awareness unless selected).
- `11-convex-hull-and-closest-pair-introduction.md` — S (D1 awareness unless selected).
- `12-orientation-cross-product-and-segment-intersection.md` — S (D1 awareness unless selected).

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-number-theory-toolkit.md` — Positive/zero integers and modular inputs → GCD/primes/modular/exponent utilities; compare math.gcd and naive prime checks, validate inverse domain and integer bit cost.
- `02-geometry-problem-set.md` — Integer points/segments → orientation/intersection and selected geometric exercises; test collinear, overlapping, vertical, duplicate/degenerate inputs; exact integer oracle or brute pair enumeration.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Math-Number-Theory-Combinatorics-and-Geometry.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


#### `C07-Applied DSA for Data, Systems and AI Engineering/`


##### `29-Probabilistic-Streaming-and-Advanced-Data-Structures/`

**Base track:** S. **Prerequisites:** 04 05 12 17 22 27.

**What and why:** Approximate membership/frequency/cardinality/quantile, skip lists, consistent hashing, bitmap, windows and reservoir sampling.  
**How and mastery evidence:** Use exact set/count/sort as ground truth; Bloom positives may be false, no false negatives only under standard insert-only assumptions; measure errors over seeds.  
**Practical integration:** Sketch/filter/stream projects: record memory, false-positive rate, frequency/cardinality errors, merge/expiry semantics; compare exact baseline.

**Independent checkpoint (proposed):** Establish exact counts on synthetic streams before testing a chosen sketch. Vary memory and stream distribution, record error and randomness, and distinguish approximate guarantees from observed samples.

###### `SC01-Approximate-Membership-and-Filter-Tradeoffs/` — S

Compare Bloom/cuckoo-style filter variants with exact set; false-positive/deletion contract and memory.

- `01-why-approximate-data-structures-exist.md` — S (D1 awareness unless selected).
- `02-bloom-filter-and-counting-bloom-filter.md` — S (D1 awareness unless selected).
- `03-cuckoo-filters-and-deletion-tradeoffs.md` — S (D1 awareness unless selected).

###### `SC02-Frequency-Cardinality-and-Quantile-Sketches/` — S

Compare frequency, cardinality and quantile sketches to exact counts/sort; record error metric and merge compatibility.

- `04-count-min-sketch-and-frequency-estimation.md` — S (D1 awareness unless selected).
- `05-hyperloglog-and-cardinality-estimation.md` — S (D1 awareness unless selected).
- `06-quantile-sketches-tdigest-and-kll-intuition.md` — S (D1 awareness unless selected).
- `10-heavy-hitters-and-streaming-algorithms.md` — S (D1 awareness unless selected).
- `15-error-bounds-mergeability-and-memory-budgeting.md` — S (D1 awareness unless selected).

###### `SC03-Ordered-Hash-Based-and-Bitmap-Structures/` — S

Trace skip-list levels, consistent hashing and bitmaps; measure skew, remapping and sparse/dense footprint.

- `07-skip-lists.md` — S (D1 awareness unless selected).
- `08-cuckoo-and-open-addressing-hash-tables.md` — S (D1 awareness unless selected).
- `09-consistent-hashing-and-hash-rings.md` — S (D1 awareness unless selected).
- `13-bitmap-and-compressed-bitmap-use-cases.md` — S (D1 awareness unless selected).

###### `SC04-Streaming-Windows-Sampling-and-Expiration/` — S

Sample uniformly with reservoir, track window expiry and event-time policy; compare exact replay.

- `11-sliding-window-statistics-over-streams.md` — S (D1 awareness unless selected).
- `12-reservoir-sampling-for-unbounded-streams.md` — S (D1 awareness unless selected).
- `14-sliding-window-expiration-and-event-time-intuition.md` — S (D1 awareness unless selected).

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-bloom-filter-deduplicator.md` — Synthetic ID stream → approximate membership plus exact verification for dedup; measure false positives on known negatives, verify inserted keys found in insert-only model; memory and hash configuration.
- `02-streaming-analytics-sketch-library.md` — Seeded skewed streams → frequency/cardinality/quantile sketch summaries; compare exact Counter/set/sort, report error distribution, memory and merge compatibility; no exactness claim.
- `03-consistent-hash-ring-simulator.md` — Keys and changing node set → hash-ring mapping and remap report; check determinism, distribution skew and node join/leave; distinguish simulated routing from replication/consistency.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Probabilistic-Streaming-and-Advanced-Data-Structures.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/`

**Base track:** S. **Prerequisites:** 04 10 14 17 25.

**What and why:** Memory hierarchy, external sort, B/B+ and LSM indexes, integrity trees, joins, partitioning, distributed aggregation and column encodings.  
**How and mastery evidence:** Budget blocks/I/O separately from comparisons; compare bounded runs + heap merge, hash join duplicates/skew, read vs write amplification; separate local toy model from DB semantics.  
**Practical integration:** Storage/index/join projects: synthetic records, stable merge, duplicate join semantics, bounded buffer, index lookup against scan and read/write cost log.

**Independent checkpoint (proposed):** Run a bounded external merge or join on synthetic records; verify multiset and duplicate-key semantics against a simple exact baseline. Record block/read-write assumptions and distinguish the simulation from a durable engine.

###### `SC01-Memory-Hierarchy-and-External-Memory-Algorithms/` — S

Model cache locality, block transfers and bounded external run generation/merge.

- `01-memory-hierarchy-and-io-cost-model.md` — S (D1 awareness unless selected).
- `04-external-merge-sort.md` — S (D1 awareness unless selected).
- `12-external-memory-algorithms-and-io-aware-complexity.md` — S (D1 awareness unless selected).

###### `SC02-Storage-Indexes-Integrity-and-Write-Tradeoffs/` — S

Compare B-tree/B+ vs LSM compaction and Merkle integrity, quantify read/write amplification on synthetic traces.

- `02-b-trees-and-b-plus-trees.md` — S (D1 awareness unless selected).
- `03-lsm-trees-memtables-and-compaction.md` — S (D1 awareness unless selected).
- `09-inverted-indexes-postings-lists-and-intersection.md` — S (D1 awareness unless selected).
- `10-merkle-trees-and-integrity-comparison.md` — S (D1 awareness unless selected).
- `13-compression-vs-query-speed-and-write-amplification.md` — S (D1 awareness unless selected).

###### `SC03-Join-Partitioning-and-Distributed-Aggregation/` — S

Implement hash/sort-merge joins, partition and distributed-style aggregation; include duplicates, skew and output size.

- `05-hash-joins-sort-merge-joins-and-nested-loops.md` — S (D1 awareness unless selected).
- `06-partitioning-sharding-and-skew-handling.md` — S (D1 awareness unless selected).
- `08-mapreduce-style-algorithm-design.md` — S (D1 awareness unless selected).
- `11-partitioned-hash-aggregation-and-spill-handling.md` — S (D1 awareness unless selected).

###### `SC04-Columnar-Encoding-and-Compression/` — S

Compare run-length/dictionary encodings and columnar scan; measure actual bytes and workload sensitivity.

- `07-columnar-encoding-run-length-and-dictionary.md` — S (D1 awareness unless selected).

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-mini-lsm-key-value-store.md` — Synthetic put/get/delete sequence → mini LSM with immutable sorted runs and merge/compaction; compare map, newest version/tombstone correctness; explicitly exclude crash durability unless implemented/tested.
- `02-external-sort-for-large-files.md` — Generated file exceeding configured buffer (small enough locally) → bounded sorted runs and k-way merge; compare full sort, count I/O and temp space, clean temporary files; stable tie policy.
- `03-join-algorithm-comparison.md` — Synthetic tables incl duplicate/skew keys → nested-loop/hash/sort-merge join comparisons; verify multiset of matched rows, memory and output blow-up, separately define unmatched/NULL semantics.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `31-Similarity-Search-Retrieval-and-AI-Algorithms/`

**Base track:** S. **Prerequisites:** 04 15 16 17 18 24 26 29.

**What and why:** Metric and exact spatial search, MinHash/LSH, HNSW/IVF/PQ, sparse formats, BM25, RRF, graph ranking, beam/tokenizer/top-k/top-p and benchmark.  
**How and mastery evidence:** Define dimension, normalization, zero vectors and tie policy; exact top-k ground truth; compare recall@k, p95 latency, memory, build cost; ANN no universal recall bound.  
**Practical integration:** Mini search engine: exact baseline + one approximate variant; quality-cost benchmark on fixed queries, held-out data and tuning parameters.

**Independent checkpoint (proposed):** Use exact nearest-neighbor ranking as ground truth, choose a metric and tie policy, and compare a selected approximate index on the same held-out queries. Report quality, build/query costs and memory, not a universal recall or speed claim.

###### `SC01-Similarity-Metrics-and-Exact-Spatial-Search/` — S

Derive exact metrics, spatial index splits and high-dimensional degradation; establish exact oracle first.

- `01-nearest-neighbor-search-fundamentals.md` — S (D1 awareness unless selected).
- `02-distance-metrics-cosine-dot-product-and-l2.md` — S (D1 awareness unless selected).
- `03-kd-trees-and-ball-trees.md` — S (D1 awareness unless selected).

###### `SC02-Hash-Based-Similarity-and-Approximate-Vector-Indexes/` — S

Compare MinHash/LSH and HNSW/IVF/PQ; record randomness, parameters, recall and memory.

- `04-minhash-and-jaccard-similarity.md` — S (D1 awareness unless selected).
- `05-locality-sensitive-hashing.md` — S (D1 awareness unless selected).
- `06-hnsw-and-graph-based-ann-search.md` — S (D1 awareness unless selected).
- `07-inverted-file-index-ivf-and-clustering-for-ann.md` — S (D1 awareness unless selected).
- `08-product-quantization-pq-and-compressed-vector-search.md` — S (D1 awareness unless selected).

###### `SC03-Sparse-Retrieval-Ranking-and-Graph-Search/` — S

Top-k/rerank, sparse structures, postings/BM25/RRF and graph ranking; test relevance separately from neighbor recall.

- `09-top-k-retrieval-and-reranking-with-heaps.md` — S (D1 awareness unless selected).
- `10-sparse-matrix-operations-coo-csr-csc-and-nonzero-complexity.md` — S (D1 awareness unless selected).
- `11-bm25-and-postings-merge-algorithm-intuition.md` — S (D1 awareness unless selected).
- `12-hybrid-retrieval-and-reciprocal-rank-fusion.md` — S (D1 awareness unless selected).
- `13-graph-traversal-and-pagerank-for-knowledge-retrieval.md` — S (D1 awareness unless selected).

###### `SC04-Decoding-Tokenization-and-Sampling-Algorithms/` — S

Trace beam pruning, token merges and seeded top-k/top-p sampling; define model/tokenizer contract.

- `14-beam-search-and-constrained-decoding.md` — S (D1 awareness unless selected).
- `15-tokenizer-merge-algorithms-and-priority-queue-intuition.md` — S (D1 awareness unless selected).
- `16-top-k-top-p-and-seeded-sampling.md` — S (D1 awareness unless selected).

###### `SC05-Retrieval-Benchmarking-and-Tradeoffs/` — S

Benchmark held-out queries with recall@k, build/query time, memory and latency distribution.

- `17-recall-latency-memory-benchmark-methodology.md` — S (D1 awareness unless selected).

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-mini-vector-search-engine.md` — Fixed vectors + queries → exact top-k and one selected ANN or approximate technique; compare IDs and distances, handle ties/zero norm, measure build/query cost; disclose dependencies.
- `02-retrieval-quality-vs-cost-benchmark.md` — Held-out queries and index configurations → recall-latency-memory/cost tradeoff report; exact reference, same metric, seeds, repeated trials, no invented API cost.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Similarity-Search-Retrieval-and-AI-Algorithms.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/`

**Base track:** S. **Prerequisites:** 12 14 17 18 20 21 29.

**What and why:** Workflow DAG/state machines, incremental recomputation, MCTS awareness; token/leaky bucket, fairness, deadlines, bin packing, batching, caches and usage metering.  
**How and mastery evidence:** Simulate monotonic clock, bound queue and cache, detect cycle, preserve dependency ordering, test starvation and idempotent event IDs; avoid claiming global optimality.  
**Practical integration:** DAG scheduler: precedence/cycle/failure tests; limiter+queue: burst/refill and bounded load; fairness test: adversarial traffic, wait distribution and budget.

**Independent checkpoint (proposed):** Simulate a dependency graph with an explicit clock and bounded resources. Verify precedence, capacity, event deduplication and one fairness or starvation scenario. Separate local scheduling heuristics from distributed production guarantees.

###### `SC01-Workflow-DAGs-Planning-and-Incremental-Computation/` — S

Define DAG and task-state transitions, recompute downstream only, MCTS awareness and bounded termination.

- `01-dag-scheduling-and-task-planning-search.md` — S (D1 awareness unless selected).
- `03-agent-workflow-graphs-and-state-machines.md` — S (D1 awareness unless selected).
- `05-monte-carlo-tree-search-intuition-and-exploration-exploitation.md` — S (D1 awareness unless selected).
- `10-graph-dependency-incremental-recomputation.md` — S (D1 awareness unless selected).

###### `SC02-Rate-Limiting-Scheduling-and-Resource-Allocation/` — S

Simulate rate limits, priority/fairness, deadlines, packing and inference batching; capacity and starvation tests.

- `02-rate-limiting-token-bucket-and-leaky-bucket.md` — S (D1 awareness unless selected).
- `06-priority-fairness-deadlines-and-starvation.md` — S (D1 awareness unless selected).
- `07-bin-packing-and-resource-allocation-heuristics.md` — S (D1 awareness unless selected).
- `08-batching-and-queue-scheduling-for-inference.md` — S (D1 awareness unless selected).

###### `SC03-Caching-Eviction-and-Memory-Budgets/` — S

Define cache key/version and eviction/memory budget; verify no stale or unauthorized reuse.

- `04-caching-and-memoization-for-llm-applications.md` — S (D1 awareness unless selected).
- `09-cache-eviction-and-reuse-under-memory-budgets.md` — S (D1 awareness unless selected).

###### `SC04-Streaming-Metering-and-Cost-Aggregation/` — S

Aggregate unique metering events and costs with explicit units, deduplicate replay and handle ordering.

- `11-streaming-usage-metering-and-cost-aggregation.md` — S (D1 awareness unless selected).

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-agent-task-dag-scheduler.md` — Task DAG and durations → bounded ready-queue scheduler simulation; check predecessors, cycles, failure propagation, retries/duplicate completion policy and critical path vs resource schedule.
- `02-rate-limiter-and-llm-request-queue.md` — Timestamped requests and token costs → token-bucket and bounded queue simulation; verify burst/refill, rejects, clock monotonicity, queue bounds and deterministic replay; no real API calls.
- `03-bounded-agent-scheduler-and-fairness-test.md` — Adversarial mixed-priority workload → compare FIFO/priority/aging or chosen policy; test capacity/fairness, max wait/deadline metrics, starvation counterexample and metering correctness.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Applied-AI-Agent-Scheduling-and-Resource-Algorithms.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


#### `C08-Interview Preparation, Practice and Integrated Capstones/`


##### `33-Interview-Pattern-Recognition-and-Constraint-Driven-Selection/`

**Base track:** G. **Prerequisites:** 04 05 06 07 08 10 11 12 15 17 18 19 20 21.

**What and why:** Build untagged pattern recognition, constraint selection and optimization defense; revisit mixed/advanced after elective modules.  
**How and mastery evidence:** For each prompt write two candidates, reject one with counterexample, estimate cost, then implement without tags.  
**Practical integration:** Pattern drills/projects: classify untagged prompts, defend choice, test changed constraint and compare baseline.

**Independent checkpoint (proposed):** Solve a fresh untagged problem, list two plausible patterns and provide a constraint-based rejection of one. Repeat on a changed constraint and record whether the original pattern still works.

###### `SC01-Pattern-Recognition-Constraints-and-Invalid-Signals/` — G

Use untagged constraints, identify false signals, justify feasible complexity.

- `01-pattern-recognition-and-problem-classification.md` — G.
- `02-pattern-recognition-drills.md` — G.
- `03-reading-constraints-and-estimating-feasible-complexity.md` — G.
- `04-problem-signals-vs-proof-and-false-pattern-matches.md` — G.

###### `SC02-Sequence-Search-and-Data-Structure-Pattern-Selection/` — G

Classify sequence, search and structures; compare two candidates and counterexamples.

- `05-arrays-strings-and-hashing-pattern-selection.md` — G.
- `06-contiguous-window-vs-prefix-sum-vs-kadane.md` — G.
- `07-pattern-selection-for-sorted-and-monotone-search.md` — G.
- `08-linked-list-stack-queue-and-heap-pattern-selection.md` — G.

###### `SC03-Graph-State-Space-and-Paradigm-Selection/` — G

Choose graph state and paradigm; justify graph representation, greedy or DP assumptions.

- `09-tree-graph-and-state-space-pattern-selection.md` — G.
- `10-greedy-vs-backtracking-vs-dp-decision-framework.md` — G.

###### `SC04-Optimization-Preprocessing-and-Correctness-Defense/` — G

Derive optimization and preprocessing costs, defend correctness before coding.

- `11-brute-force-to-optimized-solution-derivation.md` — G.
- `12-repeated-computation-and-preprocessing-tradeoffs.md` — G.
- `13-correctness-and-invariant-defense-drills.md` — G.

###### `SC05-Hybrid-Pattern-Transfer-and-Changed-Constraints/` — G

Solve hybrid transfer with changed constraint invalidating first solution.

- `14-combined-pattern-selection-and-transfer.md` — G.
- `15-followup-constraints-that-invalidate-the-original-solution.md` — G.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-pattern-recognition-practice-engine.md` — Untagged problem manifest → pattern recognition practice engine with no solution leakage, candidate/rejection log; assess classification by correctness not just matching tag.
- `02-untagged-pattern-classification-and-counterexample-drill.md` — Fresh mixed problems → two candidate approaches and counterexample drill; score on valid proof, cost and transfer; use held-out variants.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Interview-Pattern-Recognition-and-Constraint-Driven-Selection.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `34-Online-Assessments-and-Implementation-Debugging/`

**Base track:** G. **Prerequisites:** 02 03 33.

**What and why:** Practice assessment formats, I/O, triage, debugging, adversarial/differential tests, resource limits, timed practice and integrity.  
**How and mastery evidence:** Run local harness with malformed/boundary inputs; distinguish TLE from MLE and incorrectness; no unauthorized help.  
**Practical integration:** Assessment projects: timed mock with independent cases and failure log; repair root cause and retest on disjoint cases.

**Independent checkpoint (proposed):** Run an independent timed set using only allowed tools. Preserve a failing input and root cause for each error; use a fresh retest after repair rather than repeating the same assessment.

###### `SC01-Assessment-Formats-IO-and-Question-Triage/` — G

Read assessment format and I/O, triage under agreed time budget.

- `01-online-assessment-formats-and-platform-specific-rules.md` — G.
- `02-stdin-stdout-parsing-and-multiple-test-cases.md` — G.
- `03-function-only-vs-standalone-program-submissions.md` — G.
- `04-time-budget-and-question-triage.md` — G.

###### `SC02-Boundary-Inputs-and-Implementation-Debugging/` — G

Debug boundary and implementation failures with minimal reproducible case.

- `05-hidden-test-case-strategy-and-boundary-inputs.md` — G.
- `06-common-python-index-mutation-and-aliasing-bugs.md` — G.
- `07-recursion-depth-and-memory-limit-debugging.md` — G.
- `08-off-by-one-and-infinite-loop-debugging.md` — G.
- `09-graph-visited-state-and-dp-initialization-bugs.md` — G.

###### `SC03-Differential-Adversarial-and-Resource-Limit-Testing/` — G

Use hidden differential/adversarial tests and resource-limit checks; separate correctness/TLE/MLE.

- `10-differential-testing-with-small-brute-force-oracles.md` — G.
- `11-randomized-and-adversarial-test-generation.md` — G.
- `12-debugging-time-limit-and-memory-limit-exceeded.md` — G.

###### `SC04-Timed-Practice-and-Assessment-Integrity/` — G

Conduct independent timed attempt, respect rules and log remediation.

- `13-timed-coding-practice-strategy.md` — G.
- `14-honest-assessment-rules-and-no-unauthorized-assistance.md` — G.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-timed-online-assessment-with-hidden-tests.md` — Fixed-duration assessment with disjoint hidden tests → attempt log, results, failure reproduction and regression; no unauthorized help; use new retest tasks.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Online-Assessments-and-Implementation-Debugging.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `35-Live-Coding-Interviews-and-Follow-Up-Variations/`

**Base track:** G. **Prerequisites:** 02 33 34.

**What and why:** Practise live communication, clarify assumptions, time management, independent coding, dry runs, changed constraints and uncertainty.  
**How and mastery evidence:** Speak invariants rather than narrating syntax; after hint record its extent; test and defend alternative.  
**Practical integration:** Live mock projects: score recordings/notes with rubric; fresh follow-up requires modified design, not memorized patch.

**Independent checkpoint (proposed):** Conduct a live mock and explain the invariant, complexity and boundary cases aloud. Record hints, then solve an independently chosen follow-up; separate correct partial progress from a full pass.

###### `SC01-Mock-Interview-Communication-and-Problem-Framing/` — G

Clarify requirements aloud, communicate examples and assumptions.

- `01-mock-interview-routine.md` — G.
- `02-think-aloud-without-narrating-every-keystroke.md` — G.
- `03-clarifying-ambiguous-requirements-and-constraints.md` — G.
- `04-explaining-brute-force-and-alternative-approaches.md` — G.

###### `SC02-Time-Management-Independent-Coding-and-Dry-Runs/` — G

Manage time, independently code and dry run before submitting.

- `05-interview-time-boxing-and-hint-recovery.md` — G.
- `06-coding-without-autocomplete-or-execution-when-required.md` — G.
- `07-dry-runs-and-counterexamples-under-pressure.md` — G.

###### `SC03-Follow-Up-Constraints-Generalization-and-Reporting/` — G

Respond to follow-ups by changing design, not hiding constraint mismatch; report results.

- `08-followups-changing-input-size-or-memory-budget.md` — G.
- `09-followups-streaming-online-and-dynamic-updates.md` — G.
- `10-followups-duplicates-negative-values-and-ordering.md` — G.
- `11-followups-reconstructing-solutions-and-reporting-all-answers.md` — G.
- `12-followups-generalizing-one-pattern-to-another.md` — G.

###### `SC04-Uncertainty-and-Partial-Correctness/` — G

Admit uncertainty, deliver correct partial approach and discuss trade-offs.

- `13-communicating-uncertainty-and-partial-correctness.md` — G.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-live-mock-with-adversarial-followups.md` — Mock prompt and adversarial follow-up → code, explanation, score and changed-constraint solution; record permitted tools, hints and partial correctness honestly.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Live-Coding-Interviews-and-Follow-Up-Variations.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `36-Company-and-Role-Specific-Interview-Preparation/`

**Base track:** G. **Prerequisites:** 00 33 35.

**What and why:** Map verified employer role/level guidance, separate coding, system design and ML-specific assessment; individual gap plan and AI permissions.  
**How and mastery evidence:** Use official job listing and recruiter guidance; label candidate anecdotes unverified; do not infer exact rounds from generic role labels.  
**Practical integration:** Role prep projects: evidence register and targeted mock; explicitly separate observed vs recommended requirements.

**Independent checkpoint (proposed):** Prepare a dated role dossier distinguishing official hiring guidance from a proposed preparation route. Select a mock and a project based on actual target constraints; do not infer a universal employer process.

###### `SC01-Interview-Verification-and-Employer-Specific-Preparation/` — G

Verify role-specific employer guidance and dates; distinguish official from anecdotal.

- `01-interview-process-verification-and-recruiter-questions.md` — G.
- `02-big-tech-and-product-company-preparation.md` — G.
- `03-gcc-and-global-enterprise-technical-coding-preparation.md` — G.
- `04-private-bank-fintech-and-risk-engineering-preparation.md` — G.
- `05-big-four-consulting-and-it-services-preparation.md` — G.
- `06-startup-and-practical-engineering-coding-preparation.md` — G.
- `12-source-dated-company-question-research-and-evidence-limits.md` — G.

###### `SC02-Engineering-Role-Specific-Preparation/` — G

Map engineering tracks to DSA depth and choose relevant practical evidence.

- `07-ai-ml-and-applied-ai-coding-preparation.md` — G.
- `08-backend-data-platform-and-infrastructure-preparation.md` — G.

###### `SC03-Seniority-Assessment-Boundaries-and-AI-Permission/` — G

Separate seniority, assessment format, ML/system design and AI tool permissions.

- `09-role-seniority-and-difficulty-calibration.md` — G.
- `10-machine-coding-vs-dsa-vs-system-design-boundaries.md` — G.
- `11-ai-assisted-assessments-and-employer-permission.md` — G.

###### `SC04-Individual-Gap-Analysis-and-Practice-Planning/` — G

Build individual gap analysis with prioritized remediation and new mock.

- `13-individual-gap-analysis-and-targeted-practice-plan.md` — G.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-role-specific-interview-preparation-dossier.md` — Chosen role/level and dated public employer material → source-linked dossier and priority gap plan; separate official facts, anecdotes and recommendations; avoid fabricated rounds.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Company-and-Role-Specific-Interview-Preparation.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.


##### `37-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems/`

**Base track:** G. **Prerequisites:** 00; ongoing from 04.

**What and why:** Organize 13 practice families with difficulty slots, unique IDs, sources, scaffolding, untagged mixed sets, spaced review and holdouts.  
**How and mastery evidence:** Start with guided, move to independent and transfer; track hint use, correctness and time; keep solutions/holdouts isolated.  
**Practical integration:** First 50: auditable log not mastery; portfolio: diverse unseen variants, proof, code, tests and corrective actions.

**Independent checkpoint (proposed):** Register unique practice IDs, label assistance and schedule delayed reviews. Demonstrate one fresh transfer after remediation; ensure the holdout was not seen during practice. A slot is not a solved problem.

###### `SC01-Spaced-Repetition-Error-Review-and-Scheduling/` — G

Schedule reviews from attempt evidence, keep mistakes and regression history.

- `01-spaced-repetition-practice-system.md` — G.
- `02-reviewing-failed-solutions-and-error-patterns.md` — G.
- `09-review-scheduling-and-error-category-remediation.md` — G.

###### `SC02-Practice-Taxonomy-Scaffolding-and-Mixed-Sets/` — G

Tag source/difficulty and scaffold then interleave; count unique IDs not repeat attempts.

- `03-question-bank-taxonomy-primary-and-secondary-pattern-tags.md` — G.
- `04-guided-to-independent-practice-and-fading-hints.md` — G.
- `05-interleaved-untagged-mixed-topic-practice.md` — G.
- `06-solving-mixed-topic-problems-under-time-limits.md` — G.
- `07-advanced-interview-question-bank.md` — G.
- `08-difficulty-calibration-and-progressive-sets.md` — G.

###### `SC03-Independent-Transfer-Holdouts-and-Source-Integrity/` — G

Protect held-out problems, record independent transfer and source licensing.

- `10-independent-re-solve-and-transfer-verification.md` — G.
- `11-unseen-holdout-and-contamination-control.md` — G.
- `12-problem-source-licensing-and-original-question-design.md` — G.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-practice-log-first-50-problems.md` — First 50 unique attributed practice IDs → log of attempts, time, hints, code and retest; verify uniqueness; not proof of mastery by quantity.
- `02-advanced-problem-solving-portfolio.md` — Selected advanced/hybrid problems → portfolio with attribution records, proof, tests, holdout transfer and revision evidence; record deferred specializations.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.

**`Practice_Bank/` exact family and slot manifest** (slots are planned counts, not existing questions or completion):

| Family | Exact easy file | Exact medium file | Exact hard file | Family supports |
|---|---|---|---|---|
| `01-Arrays-Strings-and-Hashing/` | `easy-025-problem-slots.md` | `medium-045-problem-slots.md` | `hard-010-problem-slots.md` | `README.md`; `pattern-coverage-and-review-log.md` |
| `02-Two-Pointers-Sliding-Windows-and-Prefix-Sums/` | `easy-015-problem-slots.md` | `medium-035-problem-slots.md` | `hard-010-problem-slots.md` | `README.md`; `pattern-coverage-and-review-log.md` |
| `03-Binary-Search/` | `easy-008-problem-slots.md` | `medium-022-problem-slots.md` | `hard-005-problem-slots.md` | `README.md`; `pattern-coverage-and-review-log.md` |
| `04-Sorting-Intervals-and-Greedy/` | `easy-012-problem-slots.md` | `medium-026-problem-slots.md` | `hard-007-problem-slots.md` | `README.md`; `pattern-coverage-and-review-log.md` |
| `05-Linked-Lists/` | `easy-010-problem-slots.md` | `medium-017-problem-slots.md` | `hard-003-problem-slots.md` | `README.md`; `pattern-coverage-and-review-log.md` |
| `06-Stacks-and-Queues/` | `easy-010-problem-slots.md` | `medium-020-problem-slots.md` | `hard-005-problem-slots.md` | `README.md`; `pattern-coverage-and-review-log.md` |
| `07-Trees-and-Tries/` | `easy-015-problem-slots.md` | `medium-035-problem-slots.md` | `hard-010-problem-slots.md` | `README.md`; `pattern-coverage-and-review-log.md` |
| `08-Heaps-and-Priority-Queues/` | `easy-007-problem-slots.md` | `medium-018-problem-slots.md` | `hard-005-problem-slots.md` | `README.md`; `pattern-coverage-and-review-log.md` |
| `09-Graphs-and-Union-Find/` | `easy-013-problem-slots.md` | `medium-035-problem-slots.md` | `hard-012-problem-slots.md` | `README.md`; `pattern-coverage-and-review-log.md` |
| `10-Recursion-and-Backtracking/` | `easy-008-problem-slots.md` | `medium-022-problem-slots.md` | `hard-005-problem-slots.md` | `README.md`; `pattern-coverage-and-review-log.md` |
| `11-Dynamic-Programming/` | `easy-012-problem-slots.md` | `medium-043-problem-slots.md` | `hard-015-problem-slots.md` | `README.md`; `pattern-coverage-and-review-log.md` |
| `12-Bit-Manipulation-and-Mathematics/` | `easy-008-problem-slots.md` | `medium-014-problem-slots.md` | `hard-003-problem-slots.md` | `README.md`; `pattern-coverage-and-review-log.md` |
| `13-Advanced-and-Mixed-Patterns/` | `easy-007-problem-slots.md` | `medium-018-problem-slots.md` | `hard-010-problem-slots.md` | `README.md`; `pattern-coverage-and-review-log.md` |

Total planned slots: **600 (150 easy, 350 medium, 100 hard)**, calculated from the filenames. Do not treat the number as compulsory solved quota or populate with duplicated external content. Each family README guides prerequisites and coverage log stores mastered/weak patterns. See `practice-bank-and-progress-tracker.md`.

- `Practice_Bank/README.md` — bank navigation and per-family conventions.
- `Practice_Bank/holdout-selection-and-assessment-rules.md` — protect independent tests, use fresh unseen cases and document rules.
- `Practice_Bank/problem-id-registry-and-source-manifest.md` — deduplicated IDs, attribution, attribution records, permissions and version.

##### `38-DSA-Capstones-and-Final-Interview-Readiness/`

**Base track:** G. **Prerequisites:** core gates 33–37; selected electives.

**What and why:** Integrate toolkit, complexity audit, mocks, role readiness, documentation, system-design bridge and retest.  
**How and mastery evidence:** Perform fresh untagged set and technical defense; compare baseline vs optimized and document limitations; reject fabricated evidence.  
**Practical integration:** Capstone toolkit: reproducible tests and benchmarks; final timed simulation: holdout + follow-up; applied capstone: role workload and defended tradeoffs.

**Independent checkpoint (proposed):** Reproduce the integrated toolkit and selected applied capstone from a clean environment; defend correctness, resource use and changed constraints. Record independent assessment and retention outcomes before signoff.

###### `SC01-Capstone-Scope-Toolkit-and-Complexity-Benchmarking/` — G

Agree success criteria, toolkit API, correctness and reproducible baseline/optimized evidence.

- `01-capstone-requirements-and-success-criteria.md` — G.
- `02-building-a-reusable-dsa-algorithm-toolkit.md` — G.
- `03-benchmarking-and-complexity-validation.md` — G.
- `10-baseline-vs-optimized-solution-evidence-and-complexity-audit.md` — G.

###### `SC02-Mock-Interviews-and-Role-Based-Readiness/` — G

Conduct role-appropriate unseen mocks, score and defend new constraints.

- `04-weekly-mock-interview-and-review-cycle.md` — G.
- `05-final-readiness-assessment.md` — G.
- `09-final-unseen-mixed-assessment-and-followup-defense.md` — G.
- `11-interview-readiness-by-role-and-difficulty.md` — G.

###### `SC03-Project-Demonstration-and-System-Design-Bridge/` — G

Demonstrate project and articulate system design bridge and limitations.

- `07-final-project-documentation-and-demonstration.md` — G.
- `08-system-design-bridge-from-dsa-to-architecture.md` — G.

###### `SC04-Remediation-Revision-and-Retest/` — G

Fix critical gaps, retest on new tasks and record retention before signoff.

- `06-gaps-remediation-and-revision-plan.md` — G.
- `12-post-assessment-remediation-and-retest.md` — G.

**Project contracts and acceptance evidence** (all named projects in this module):

- `01-dsa-algorithm-toolkit-capstone.md` — Core algorithms and selected electives → reusable package, independent implementations, differential suite, reproducible benchmark, README and technical defense; no unresolved critical correctness bugs.
- `02-final-timed-interview-simulation.md` — Two fresh mixed timed tasks/sets under stated policy → scorecards, code, hidden test and follow-up results; remediate and retest separately; independent pass required.
- `03-applied-dsa-capstone-and-role-specific-technical-defense.md` — One chosen role workload → applied capstone with baseline, optimized alternative, correctness, measured performance/memory/quality, documented limits and defense; not full production system certification.

Apply the common project evidence contract in Section 3.3, together with the specific project acceptance requirements above.

**Supporting files:**
- `PROMPT-DSA-Capstones-and-Final-Interview-Readiness.md` — authoring brief; apply roadmap standards, not a learner assessment or source of verified facts.
- `Projects/README.md` — project index, prerequisites and evidence checklist.
- `README.md` — module scope, sequence and entry/exit expectations.
- `completion-gate.md` — independent assessment, proof, tests, cost and remediation; check actual contents before signoff.
- `pattern-and-prerequisite-map.md` — connect recognition, required prior skills and failure cases to `interview-pattern-taxonomy.md` and `learning-sequence-and-prerequisite-map.md`.
- `practice-questions.md` — guided-to-independent problems, attribution records, counterexamples and spaced review.

**`Assessment_Pack/` exact file-to-purpose map:**

- `Assessment_Pack/README.md` — assessment workflow and evaluator/learner boundaries.
- `Assessment_Pack/core-topic-gate-schedule.md` — milestone schedule and required competency checks.
- `Assessment_Pack/diagnostic-baseline.md` — entry and initial gap evidence.
- `Assessment_Pack/followup-variation-bank.md` — unseen constraint changes and transfer defense.
- `Assessment_Pack/live-mock-interview-blueprints.md` — structured interactive mock, permitted hints and rubric.
- `Assessment_Pack/online-assessment-blueprints.md` — timed independent harness and hidden test design.
- `Assessment_Pack/readiness-evidence-and-retest-log.md` — immutable evidence, failures, corrective action and fresh retests.
- `Assessment_Pack/role-specific-mock-selection.md` — role/level-specific selection from dated evidence.
- `Assessment_Pack/untagged-mixed-assessment-blueprints.md` — mixed core and chosen elective prompts without pattern tags.

**Classification audit (files inside SC folders only):** C=252, A=121, S=89, G=92; total 554. Track decisions are proposed; exact lesson bodies may warrant changes after inspection. All 960 stage file paths have a mapped purpose or topic/project guidance, including root and shared standards. This is path-level curriculum coverage, not verification of every technical assertion or evidence of learner achievement.

## 5. Inventory and navigation checks

The appendix reproduces the authoritative DSA stage subtree for exact path lookup. The table below describes the distribution of files in the map; a file is counted once at its own path, not every time it is linked. Practice slots denote planned capacity, not unique populated questions or a required solve count.

| Category | Modules | SCs | SC files | C | A | S | G | Named project briefs | All files |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| C01 | 4 | 17 | 59 | 45 | 1 | 0 | 13 | 6 | 88 |
| C02 | 8 | 32 | 97 | 77 | 19 | 1 | 0 | 12 | 157 |
| C03 | 6 | 27 | 92 | 54 | 31 | 7 | 0 | 12 | 140 |
| C04 | 2 | 12 | 45 | 20 | 18 | 7 | 0 | 5 | 62 |
| C05 | 6 | 23 | 88 | 50 | 31 | 7 | 0 | 10 | 134 |
| C06 | 3 | 11 | 38 | 6 | 21 | 11 | 0 | 6 | 62 |
| C07 | 4 | 17 | 56 | 0 | 0 | 56 | 0 | 11 | 91 |
| C08 | 6 | 24 | 79 | 0 | 0 | 0 | 79 | 10 | 202 |
| Category totals | 39 | 163 | 554 | 252 | 121 | 89 | 92 | 72 | 936 |

The remaining 24 files are 9 direct stage documents and 15 shared-standard files. Total stage files: 960. Total directories including stage root: 266. These are inventory counts only.

### 5.1 Before opening the next lesson

- [ ] I know the exact module, SC and lesson path.
- [ ] I have verified the applicable prerequisites, including any staged return pass.
- [ ] I know the track label and target depth; I have not confused awareness with mastery.
- [ ] I can state the input/output and intended use, and know where to find the lesson's detailed proof, code and practice.
- [ ] I know what evidence the module/project requires and how to record failures and independent transfer.
- [ ] I will review the actual lesson/project/gate body when available rather than assuming that this map supersedes it.

## Appendix — Authoritative stage inventory

The tree below preserves the exact names, category order, hierarchy, numbering, authoring prompts, practice bank and assessment pack. It is an inventory reference, not a generated collection of lesson files.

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
│   ├── C01-Algorithmic Foundations and Problem-Solving/
│   │   ├── 00-Stage-3-Overview/
│   │   │   ├── SC01-Learning-Prerequisites-and-Progress/
│   │   │   │   ├── core-advanced-and-specialist-track-map.md
│   │   │   │   ├── discrete-mathematics-prerequisite-and-readiness-check.md
│   │   │   │   ├── learning-plan.md
│   │   │   │   ├── progress-tracker-and-readiness-checklist.md
│   │   │   │   └── stage-prerequisites-and-learning-objectives.md
│   │   │   ├── SC02-Topic-Patterns-Practice-and-Role-References/
│   │   │   │   ├── dsa-topic-map-and-interview-coverage.md
│   │   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   │   ├── pattern-index.md
│   │   │   │   ├── practice-bank-manifest.md
│   │   │   │   └── role-wise-dsa-relevance-map.md
│   │   │   ├── PROMPT-Stage-3-Overview.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-algorithm-toolkit-and-benchmark.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   └── practice-questions.md
│   │   ├── 01-Complexity-and-Big-O/
│   │   │   ├── SC01-Algorithm-Foundations-and-Asymptotic-Notation/
│   │   │   │   ├── 01-what-an-algorithm-is.md
│   │   │   │   ├── 02-counting-steps-and-growth.md
│   │   │   │   ├── 03-big-o-notation.md
│   │   │   │   ├── 04-time-vs-space-complexity.md
│   │   │   │   └── 05-big-theta-and-big-omega-bounds.md
│   │   │   ├── SC02-Case-Analysis-Amortization-and-Cost-Models/
│   │   │   │   ├── 06-best-average-and-worst-case-analysis.md
│   │   │   │   ├── 07-amortized-analysis.md
│   │   │   │   └── 15-input-size-cost-models-and-bit-complexity.md
│   │   │   ├── SC03-Loop-Recursion-and-Output-Sensitive-Analysis/
│   │   │   │   ├── 08-complexity-analysis-of-loops-and-recursion.md
│   │   │   │   ├── 09-nested-dependent-loops-and-logarithmic-growth.md
│   │   │   │   ├── 10-recursion-stack-and-output-sensitive-complexity.md
│   │   │   │   └── 11-comparing-algorithmic-complexities.md
│   │   │   ├── SC04-Empirical-Performance-and-Constraint-Budgets/
│   │   │   │   ├── 12-measuring-real-performance-in-python.md
│   │   │   │   ├── 13-constraint-driven-complexity-budgets-and-python-overheads.md
│   │   │   │   └── 14-time-limit-exceeded-vs-memory-limit-exceeded.md
│   │   │   ├── SC05-Computability-and-Algorithmic-Limits/
│   │   │   │   └── 16-computability-decidability-and-halting-problem-intuition.md
│   │   │   ├── PROMPT-Complexity-and-Big-O.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-benchmark-python-collections.md
│   │   │   │   ├── 02-constraint-budget-and-complexity-audit.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 02-Coding-Interview-Method-and-Correctness/
│   │   │   ├── SC01-Problem-Framing-Communication-and-Examples/
│   │   │   │   ├── 01-structured-problem-solving-framework.md
│   │   │   │   ├── 02-clarifying-requirements-and-constraints.md
│   │   │   │   ├── 03-communicating-while-coding.md
│   │   │   │   └── 04-constructing-examples-and-counterexamples.md
│   │   │   ├── SC02-Baseline-Optimization-and-Bottleneck-Analysis/
│   │   │   │   ├── 05-brute-force-to-optimized-solution.md
│   │   │   │   └── 06-bottleneck-analysis-and-reusing-computation.md
│   │   │   ├── SC03-Correctness-Proofs-Invariants-and-Proof-Techniques/
│   │   │   │   ├── 07-invariants-and-proof-driven-problem-solving.md
│   │   │   │   ├── 08-loop-invariants-and-termination.md
│   │   │   │   ├── 09-induction-and-recursive-correctness.md
│   │   │   │   ├── 10-exchange-arguments-and-greedy-counterexamples.md
│   │   │   │   └── 11-state-definition-and-proof-obligations.md
│   │   │   ├── SC04-Complexity-Testing-and-Debugging/
│   │   │   │   ├── 12-explaining-time-and-space-complexity.md
│   │   │   │   ├── 13-testing-and-edge-cases.md
│   │   │   │   └── 14-debugging-under-interview-conditions.md
│   │   │   ├── SC05-Interview-Recovery-and-Readiness/
│   │   │   │   ├── 15-how-to-ask-for-and-use-interviewer-hints.md
│   │   │   │   ├── 16-partial-solutions-and-recovering-when-stuck.md
│   │   │   │   └── 17-interview-readiness-rubric.md
│   │   │   ├── PROMPT-Coding-Interview-Method-and-Correctness.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-timed-mock-interview-scorecard.md
│   │   │   │   ├── 02-baseline-interview-and-correctness-review.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   └── 03-Python-Interview-Coding-Toolkit/
│   │       ├── SC01-Python-Collections-Iteration-and-Sorting/
│   │       │   ├── 01-python-list-dict-set-tuple-and-operation-costs.md
│   │       │   ├── 02-enumerate-zip-range-and-unpacking.md
│   │       │   ├── 03-sorting-with-key-and-stability.md
│   │       │   └── 04-counter-defaultdict-and-dict-get.md
│   │       ├── SC02-Queues-Heaps-and-Ordered-Search/
│   │       │   ├── 05-deque-and-queue-operation-costs.md
│   │       │   ├── 06-heapq-priority-tuples-and-tie-breakers.md
│   │       │   └── 07-bisect-left-right-and-insertion-costs.md
│   │       ├── SC03-Combinatorics-Memoization-and-Numeric-Utilities/
│   │       │   ├── 08-itertools-combinations-and-permutations.md
│   │       │   ├── 09-functools-cache-lru-cache-and-state-hashability.md
│   │       │   └── 10-math-gcd-isqrt-inf-and-integer-arithmetic.md
│   │       ├── SC04-Recursion-Mutation-and-Integer-Semantics/
│   │       │   ├── 11-recursion-depth-and-iterative-alternatives.md
│   │       │   ├── 12-slicing-copying-aliasing-and-mutation-costs.md
│   │       │   └── 13-integer-bitwise-semantics-and-negative-values.md
│   │       ├── SC05-Environment-Contracts-and-Test-Harnesses/
│   │       │   ├── 14-python-version-and-standard-library-availability.md
│   │       │   ├── 15-interview-function-signatures-and-node-classes.md
│   │       │   └── 16-input-parsing-output-and-minimal-local-test-harness.md
│   │       ├── PROMPT-Python-Interview-Coding-Toolkit.md
│   │       ├── Projects/
│   │       │   ├── 01-python-dsa-template-and-test-harness.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── pattern-and-prerequisite-map.md
│   │       └── practice-questions.md
│   ├── C02-Sequence, Search, Sorting and Range Patterns/
│   │   ├── 04-Arrays-Strings-and-Hashing/
│   │   │   ├── SC01-Sequence-Representation-and-Hash-Table-Fundamentals/
│   │   │   │   ├── 01-arrays-and-dynamic-arrays.md
│   │   │   │   ├── 02-strings-and-immutability.md
│   │   │   │   ├── 03-hash-tables-internals.md
│   │   │   │   └── 04-hashing-collisions-and-performance-tradeoffs.md
│   │   │   ├── SC02-Hash-Based-Lookup-Frequency-and-Deduplication/
│   │   │   │   ├── 05-hash-map-and-set-patterns.md
│   │   │   │   ├── 06-frequency-counting-patterns.md
│   │   │   │   ├── 10-complement-lookup-two-sum-and-pair-counting.md
│   │   │   │   ├── 11-anagrams-and-frequency-signatures.md
│   │   │   │   └── 12-set-membership-deduplication-and-longest-consecutive-sequence.md
│   │   │   ├── SC03-String-and-Sequence-Problem-Semantics/
│   │   │   │   ├── 07-string-manipulation-and-patterns.md
│   │   │   │   ├── 08-subarrays-substrings-and-subsequences.md
│   │   │   │   ├── 09-linear-search-and-linear-scan-invariants.md
│   │   │   │   └── 19-subarray-vs-subsequence-vs-subset-and-counterexamples.md
│   │   │   ├── SC04-In-Place-Compaction-Placement-and-Partitioning/
│   │   │   │   ├── 13-in-place-array-compaction-and-stable-removal.md
│   │   │   │   ├── 14-cyclic-sort-style-index-placement.md
│   │   │   │   ├── 15-in-place-marking-and-missing-duplicate-values.md
│   │   │   │   └── 17-dutch-national-flag-and-in-place-partitioning.md
│   │   │   ├── SC05-Majority-Voting-and-Maximum-Subarray/
│   │   │   │   ├── 16-boyer-moore-voting-and-majority-element.md
│   │   │   │   └── 18-kadane-and-maximum-subarray-patterns.md
│   │   │   ├── PROMPT-Arrays-Strings-and-Hashing.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-build-a-hash-map-from-scratch.md
│   │   │   │   ├── 02-array-and-string-problem-toolkit.md
│   │   │   │   ├── 03-in-place-array-and-hashing-pattern-drill.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 05-Prefix-Suffix-and-Cumulative-Patterns/
│   │   │   ├── SC01-Prefix-Suffix-Aggregates-and-Range-Boundaries/
│   │   │   │   ├── 01-prefix-sums.md
│   │   │   │   ├── 02-prefix-suffix-and-cumulative-patterns.md
│   │   │   │   └── 10-zero-based-half-open-range-boundaries.md
│   │   │   ├── SC02-Prefix-Hashing-Modular-and-XOR-Counting/
│   │   │   │   ├── 03-prefix-sum-with-hash-map-and-subarray-counts.md
│   │   │   │   ├── 04-prefix-remainder-and-divisible-subarrays.md
│   │   │   │   └── 05-prefix-xor-and-xor-subarrays.md
│   │   │   ├── SC03-Products-and-Running-Extrema/
│   │   │   │   ├── 06-prefix-suffix-products-without-division.md
│   │   │   │   └── 07-running-minimum-maximum-and-best-difference.md
│   │   │   ├── SC04-Difference-Arrays-and-Cumulative-Frequency/
│   │   │   │   ├── 08-difference-arrays-for-basic-range-updates.md
│   │   │   │   └── 09-cumulative-frequency-and-range-counting.md
│   │   │   ├── PROMPT-Prefix-Suffix-and-Cumulative-Patterns.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-prefix-sum-and-subarray-oracle.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 06-Two-Pointers-and-Fast-Slow-Patterns/
│   │   │   ├── SC01-Pointer-Fundamentals-and-Movement-Invariants/
│   │   │   │   ├── 01-two-pointers.md
│   │   │   │   ├── 02-opposite-direction-pointers-and-sorted-pair-search.md
│   │   │   │   ├── 03-same-direction-pointers-and-in-place-compaction.md
│   │   │   │   └── 10-pointer-movement-invariants-and-failure-cases.md
│   │   │   ├── SC02-Sorted-Sequence-Pair-Sum-Merge-and-Partition/
│   │   │   │   ├── 04-three-sum-k-sum-and-duplicate-skipping.md
│   │   │   │   ├── 05-merging-and-intersection-of-sorted-sequences.md
│   │   │   │   ├── 06-partitioning-and-dutch-national-flag-application.md
│   │   │   │   └── 09-sorting-and-searching-combinations.md
│   │   │   ├── SC03-Fast-Slow-Pointers-and-Cycle-Detection/
│   │   │   │   ├── 07-fast-and-slow-pointers.md
│   │   │   │   └── 08-floyd-cycle-detection-on-functional-graphs.md
│   │   │   ├── PROMPT-Two-Pointers-and-Fast-Slow-Patterns.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-two-pointer-pattern-library.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 07-Sliding-Window-and-Contiguous-Range-Patterns/
│   │   │   ├── SC01-Fixed-and-Variable-Window-Fundamentals/
│   │   │   │   ├── 01-sliding-window.md
│   │   │   │   ├── 02-fixed-window-running-aggregate.md
│   │   │   │   └── 03-variable-window-validity-and-shrinking.md
│   │   │   ├── SC02-Frequency-Coverage-and-Window-Counting/
│   │   │   │   ├── 04-frequency-map-window-and-distinct-elements.md
│   │   │   │   ├── 05-minimum-window-coverage-pattern.md
│   │   │   │   ├── 06-at-most-k-to-exactly-k-counting.md
│   │   │   │   └── 07-longest-shortest-and-counting-windows.md
│   │   │   ├── SC03-Advanced-Windows-Counterexamples-and-Deques/
│   │   │   │   ├── 08-advanced-two-pointers-and-sliding-window.md
│   │   │   │   ├── 09-negative-values-and-nonmonotone-window-counterexamples.md
│   │   │   │   └── 10-monotonic-deque-window-preview-with-module-12.md
│   │   │   ├── PROMPT-Sliding-Window-and-Contiguous-Range-Patterns.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-log-window-analyzer.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 08-Binary-Search-and-Monotone-Feasibility/
│   │   │   ├── SC01-Binary-Search-Templates-Boundaries-and-Invariants/
│   │   │   │   ├── 01-binary-search.md
│   │   │   │   ├── 02-closed-and-half-open-binary-search-templates.md
│   │   │   │   ├── 03-lower-bound-upper-bound-first-and-last-occurrence.md
│   │   │   │   ├── 04-duplicates-and-insertion-position.md
│   │   │   │   └── 08-invariants-and-search-space-reduction.md
│   │   │   ├── SC02-Structured-Search-Rotations-Peaks-and-Matrices/
│   │   │   │   ├── 05-search-in-rotated-sorted-arrays-with-and-without-duplicates.md
│   │   │   │   ├── 06-peak-finding-and-mountain-array-search.md
│   │   │   │   └── 07-search-in-sorted-matrices.md
│   │   │   ├── SC03-Monotone-Answer-Search-and-Feasibility/
│   │   │   │   ├── 09-binary-search-on-the-answer.md
│   │   │   │   ├── 10-monotonicity-and-binary-search-on-the-answer.md
│   │   │   │   └── 11-constructing-monotone-predicates-and-feasibility-checks.md
│   │   │   ├── SC04-Precision-Termination-and-Boundary-Pitfalls/
│   │   │   │   ├── 12-integer-vs-real-valued-search-and-precision.md
│   │   │   │   └── 13-pitfalls-overflow-midpoint-off-by-one-and-infinite-loops.md
│   │   │   ├── PROMPT-Binary-Search-and-Monotone-Feasibility.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-search-and-window-pattern-library.md
│   │   │   │   ├── 02-binary-search-boundary-and-feasibility-test-suite.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 10-Sorting-Selection-and-Partitioning/
│   │   │   ├── SC01-Sorting-Fundamentals-Stability-and-Complexity/
│   │   │   │   ├── 01-sorting-algorithms.md
│   │   │   │   ├── 02-insertion-selection-bubble-and-stability-tradeoffs.md
│   │   │   │   ├── 03-stable-in-place-and-adaptive-sorting.md
│   │   │   │   └── 13-comparison-sort-lower-bound-and-when-noncomparison-sorts-apply.md
│   │   │   ├── SC02-Merge-Quicksort-and-Partition-Invariants/
│   │   │   │   ├── 04-merge-sort-and-quick-sort.md
│   │   │   │   ├── 05-merge-and-partition-loop-invariants.md
│   │   │   │   ├── 06-randomized-pivots-and-quicksort-worst-case.md
│   │   │   │   └── 14-inversion-counting-with-merge-sort.md
│   │   │   ├── SC03-Selection-and-Top-K/
│   │   │   │   ├── 07-selection-algorithms-and-quickselect.md
│   │   │   │   └── 08-quickselect-for-kth-and-top-k.md
│   │   │   ├── SC04-Noncomparison-Sorting-and-Frequency-Patterns/
│   │   │   │   ├── 09-counting-radix-and-bucket-sort.md
│   │   │   │   └── 10-non-comparison-sorting-and-top-k-frequent-patterns.md
│   │   │   ├── SC05-Python-Sorting-and-Heap-Based-Sorting/
│   │   │   │   ├── 11-sorting-in-python-timsort-and-custom-comparators.md
│   │   │   │   ├── 12-custom-key-multikey-sort-and-sort-then-scan.md
│   │   │   │   └── 15-heapsort-and-in-place-heap-based-sorting.md
│   │   │   ├── PROMPT-Sorting-Selection-and-Partitioning.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-sorting-benchmark.md
│   │   │   │   ├── 02-sorting-and-selection-differential-benchmark.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 13-Matrices-Grids-and-Simulation/
│   │   │   ├── SC01-Matrix-Representation-and-Traversal/
│   │   │   │   ├── 01-multidimensional-arrays-and-matrices.md
│   │   │   │   ├── 02-row-column-diagonal-and-boundary-traversal.md
│   │   │   │   └── 04-spiral-and-layer-by-layer-traversal.md
│   │   │   ├── SC02-In-Place-Matrix-Transformations-and-Marking/
│   │   │   │   ├── 03-matrix-transpose-and-in-place-rotation.md
│   │   │   │   └── 05-in-place-matrix-marking-and-set-zeroes.md
│   │   │   ├── SC03-Grid-Aggregation-Neighborhoods-and-Simulation/
│   │   │   │   ├── 06-two-dimensional-prefix-sums-and-difference-arrays.md
│   │   │   │   ├── 07-matrix-neighbor-coordinates-and-boundary-checking.md
│   │   │   │   └── 08-grid-simulation-and-synchronous-vs-in-place-updates.md
│   │   │   ├── SC04-Sparse-Matrix-Representation/
│   │   │   │   └── 09-sparse-matrix-coo-csr-csc-representation-intuition.md
│   │   │   ├── PROMPT-Matrices-Grids-and-Simulation.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-matrix-and-grid-simulation-toolkit.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   └── 14-Intervals-Sweep-Line-and-Ordered-Collections/
│   │       ├── SC01-Interval-Semantics-Merging-and-Set-Operations/
│   │       │   ├── 01-interval-based-problem-patterns.md
│   │       │   ├── 02-merge-intervals-and-interval-optimization.md
│   │       │   ├── 03-interval-insertion-intersection-and-complement.md
│   │       │   └── 04-closed-vs-half-open-intervals-and-tie-breaking.md
│   │       ├── SC02-Sweep-Line-Events-and-Resource-Allocation/
│   │       │   ├── 05-intervals-and-sweep-line-algorithms.md
│   │       │   ├── 06-event-sweep-and-active-interval-counts.md
│   │       │   └── 07-meeting-room-and-resource-allocation-problems.md
│   │       ├── SC03-Coordinate-Compression-and-Ordered-Collections/
│   │       │   ├── 08-coordinate-compression.md
│   │       │   ├── 09-ordered-maps-sets-multisets-and-rank-queries.md
│   │       │   └── 10-python-bisect-costs-and-balanced-tree-alternatives.md
│   │       ├── SC04-Greedy-Interval-Selection-Preview/
│   │       │   └── 11-interval-greedy-selection-preview-with-module-20.md
│   │       ├── PROMPT-Intervals-Sweep-Line-and-Ordered-Collections.md
│   │       ├── Projects/
│   │       │   ├── 01-interval-sweep-and-room-allocation-lab.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── pattern-and-prerequisite-map.md
│   │       └── practice-questions.md
│   ├── C03-Abstract and Advanced Data Structures/
│   │   ├── 11-Linked-Lists-and-Pointer-Manipulation/
│   │   │   ├── SC01-List-Representation-Sentinels-and-Operations/
│   │   │   │   ├── 01-singly-and-doubly-linked-lists.md
│   │   │   │   ├── 02-node-references-and-singly-doubly-circular-list-operations.md
│   │   │   │   └── 03-dummy-head-sentinels-and-boundary-safe-insertion-removal.md
│   │   │   ├── SC02-Reversal-and-Sublist-Transformations/
│   │   │   │   ├── 04-in-place-iterative-and-recursive-list-reversal.md
│   │   │   │   └── 05-reverse-sublist-and-k-group-reversal.md
│   │   │   ├── SC03-Fast-Slow-Pointers-Cycles-and-Position-Finding/
│   │   │   │   ├── 06-fast-and-slow-pointer-linked-list-problems.md
│   │   │   │   ├── 07-cycle-entry-and-cycle-length.md
│   │   │   │   └── 08-middle-node-and-nth-from-end.md
│   │   │   ├── SC04-Merging-Identity-and-Structural-Restoration/
│   │   │   │   ├── 09-merge-two-sorted-lists-and-k-way-merge-preview.md
│   │   │   │   ├── 10-intersection-by-node-identity.md
│   │   │   │   └── 11-palindrome-list-and-restore-original-structure.md
│   │   │   ├── SC05-Copying-Reordering-Partitioning-and-Circular-Lists/
│   │   │   │   ├── 12-copy-list-with-random-pointer.md
│   │   │   │   ├── 13-reorder-and-partition-linked-lists.md
│   │   │   │   └── 14-circular-linked-list-traversal-and-josephus-intuition.md
│   │   │   ├── PROMPT-Linked-Lists-and-Pointer-Manipulation.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-linked-list-implementation-and-pointer-invariant-lab.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 12-Stacks-Queues-Deques-and-Monotonic-Structures/
│   │   │   ├── SC01-Stack-Queue-Deque-and-Augmented-Structures/
│   │   │   │   ├── 01-stacks.md
│   │   │   │   ├── 02-queues-and-deques.md
│   │   │   │   ├── 03-circular-queues-and-ring-buffers.md
│   │   │   │   ├── 04-queue-using-stacks-and-stack-using-queues.md
│   │   │   │   └── 05-min-stack-and-augmented-stacks.md
│   │   │   ├── SC02-Expression-Parsing-and-Stack-String-Processing/
│   │   │   │   ├── 06-expression-parsing-and-balanced-delimiters.md
│   │   │   │   ├── 07-expression-evaluation-infix-postfix-and-basic-parser.md
│   │   │   │   └── 15-stack-based-string-reduction-and-nested-decoding.md
│   │   │   ├── SC03-Monotonic-Stacks-and-Range-Extrema/
│   │   │   │   ├── 08-monotonic-stack.md
│   │   │   │   ├── 09-increasing-vs-decreasing-monotonic-stacks.md
│   │   │   │   ├── 10-next-greater-smaller-and-previous-element-patterns.md
│   │   │   │   ├── 11-daily-temperatures-stock-span-and-circular-next-greater.md
│   │   │   │   └── 12-largest-rectangle-in-histogram-and-maximal-rectangle.md
│   │   │   ├── SC04-Monotonic-Queues-Window-Extrema-and-Amortization/
│   │   │   │   ├── 13-monotonic-queues.md
│   │   │   │   ├── 14-sliding-window-maximum-and-minimum-with-monotonic-deque.md
│   │   │   │   └── 16-amortized-analysis-of-monotonic-structures.md
│   │   │   ├── PROMPT-Stacks-Queues-Deques-and-Monotonic-Structures.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-build-a-stack-queue-and-deque-toolkit.md
│   │   │   │   ├── 02-monotonic-stack-and-deque-brute-force-oracle.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 15-Trees-Binary-Search-Trees-and-Traversal-Patterns/
│   │   │   ├── SC01-Tree-Representation-and-Traversal-Fundamentals/
│   │   │   │   ├── 01-tree-terminology.md
│   │   │   │   ├── 02-binary-tree-node-representation-and-structural-invariants.md
│   │   │   │   ├── 03-tree-traversals.md
│   │   │   │   ├── 04-preorder-inorder-postorder-recursive-and-iterative.md
│   │   │   │   ├── 05-recursive-and-iterative-tree-problems.md
│   │   │   │   └── 06-level-order-and-zigzag-bfs.md
│   │   │   ├── SC02-Path-Subtree-and-Structural-Properties/
│   │   │   │   ├── 07-root-to-leaf-paths-and-path-sums.md
│   │   │   │   ├── 08-tree-height-depth-diameter-and-balance.md
│   │   │   │   └── 09-subtree-aggregation-and-postorder-return-values.md
│   │   │   ├── SC03-Tree-Views-and-Boundaries/
│   │   │   │   ├── 10-tree-views-boundaries-and-vertical-order.md
│   │   │   │   └── 11-binary-tree-views-and-tree-properties.md
│   │   │   ├── SC04-BST-Operations-Order-and-Balancing/
│   │   │   │   ├── 12-binary-search-trees.md
│   │   │   │   ├── 13-binary-search-tree-validation-and-operations.md
│   │   │   │   ├── 14-bst-kth-smallest-and-inorder-ordering.md
│   │   │   │   └── 18-balanced-trees-intuition.md
│   │   │   ├── SC05-Ancestor-Queries-Reconstruction-and-Serialization/
│   │   │   │   ├── 15-lowest-common-ancestor.md
│   │   │   │   ├── 16-reconstructing-trees-from-traversal-sequences.md
│   │   │   │   └── 17-serialization-and-deserialization-of-trees.md
│   │   │   ├── SC06-Recursive-State-and-Correctness-Pitfalls/
│   │   │   │   └── 19-tree-recursion-global-state-pitfalls.md
│   │   │   ├── PROMPT-Trees-Binary-Search-Trees-and-Traversal-Patterns.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-binary-tree-algorithm-toolkit.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 16-Tries-Prefix-Trees-and-Compressed-Tries/
│   │   │   ├── SC01-Trie-Representation-Operations-and-Prefix-Applications/
│   │   │   │   ├── 01-tries-and-prefix-search.md
│   │   │   │   ├── 02-trie-insertion-deletion-and-prefix-counting.md
│   │   │   │   └── 03-autocomplete-and-longest-prefix-matching.md
│   │   │   ├── SC02-Trie-Variants-Compression-and-Search-Integration/
│   │   │   │   ├── 04-trie-variants-wildcard-and-xor-tries.md
│   │   │   │   ├── 05-compressed-tries-radix-trees-and-memory-tradeoffs.md
│   │   │   │   └── 06-trie-plus-backtracking-word-search.md
│   │   │   ├── PROMPT-Tries-Prefix-Trees-and-Compressed-Tries.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-autocomplete-with-a-trie.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 17-Heaps-Priority-Queues-and-Data-Structure-Design/
│   │   │   ├── SC01-Heap-Fundamentals-and-Priority-Queue-Operations/
│   │   │   │   ├── 01-heap-structure.md
│   │   │   │   ├── 02-heapq-in-python.md
│   │   │   │   └── 03-min-max-heaps-and-heapify-cost.md
│   │   │   ├── SC02-Top-K-Merging-Medians-and-Heap-Selection/
│   │   │   │   ├── 04-top-k-problems.md
│   │   │   │   ├── 05-merging-sorted-streams.md
│   │   │   │   ├── 06-k-way-merge-sorted-linked-lists-and-streams.md
│   │   │   │   ├── 07-two-heaps-and-running-medians.md
│   │   │   │   └── 09-heap-based-search-and-selection.md
│   │   │   ├── SC03-Priority-Scheduling-and-Advanced-Heap-Design/
│   │   │   │   ├── 08-scheduling-with-priority-queues.md
│   │   │   │   ├── 10-priority-queue-design-tradeoffs.md
│   │   │   │   ├── 11-lazy-deletion-and-stale-heap-entries.md
│   │   │   │   ├── 12-tournament-trees-and-k-way-selection.md
│   │   │   │   └── 13-indexed-priority-queues-and-decrease-key.md
│   │   │   ├── SC04-Composite-Structures-Caches-and-Randomized-Sets/
│   │   │   │   ├── 14-designing-data-structures-with-combined-components.md
│   │   │   │   ├── 15-lru-cache-design.md
│   │   │   │   ├── 16-lfu-cache-design.md
│   │   │   │   ├── 17-time-based-key-value-store-and-design-problems.md
│   │   │   │   └── 18-randomized-set-o1-insert-delete-and-sample.md
│   │   │   ├── SC05-Streaming-Trackers-and-Resource-Control-Design/
│   │   │   │   ├── 19-design-streaming-median-and-frequency-trackers.md
│   │   │   │   └── 20-design-rate-limiter-and-cache-followups.md
│   │   │   ├── PROMPT-Heaps-Priority-Queues-and-Data-Structure-Design.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-top-k-streaming-tracker.md
│   │   │   │   ├── 02-running-median-service.md
│   │   │   │   ├── 03-implement-an-lru-cache.md
│   │   │   │   ├── 04-implement-an-lfu-cache.md
│   │   │   │   ├── 05-composite-data-structure-interview-lab.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   └── 25-Range-Query-Data-Structures/
│   │       ├── SC01-Range-Query-Fundamentals-and-Prefix-Difference-Arrays/
│   │       │   ├── 01-range-query-problem-fundamentals.md
│   │       │   ├── 02-prefix-sums-for-range-queries.md
│   │       │   └── 03-difference-arrays-and-range-updates.md
│   │       ├── SC02-Fenwick-Trees-and-Dynamic-Prefix-Queries/
│   │       │   ├── 04-fenwick-tree-binary-indexed-tree.md
│   │       │   └── 05-fenwick-tree-point-updates-and-prefix-queries.md
│   │       ├── SC03-Segment-Trees-Updates-and-Lazy-Propagation/
│   │       │   ├── 06-segment-tree-fundamentals.md
│   │       │   ├── 07-segment-tree-range-queries-and-point-updates.md
│   │       │   ├── 08-lazy-propagation-for-range-updates.md
│   │       │   └── 09-iterative-segment-trees.md
│   │       ├── SC04-Static-Range-Queries-and-Structure-Selection/
│   │       │   ├── 10-sparse-table-for-static-range-queries.md
│   │       │   ├── 11-choosing-between-prefix-sums-fenwick-and-segment-trees.md
│   │       │   ├── 12-range-query-complexity-and-correctness.md
│   │       │   └── 17-range-minimum-query-and-idempotent-operations.md
│   │       ├── SC05-Advanced-Offline-Dynamic-and-Persistent-Structures/
│   │       │   ├── 13-sqrt-decomposition-and-mos-algorithm.md
│   │       │   ├── 14-interval-trees-and-merge-sort-trees.md
│   │       │   ├── 15-order-statistics-trees-and-dynamic-rank.md
│   │       │   └── 16-persistent-segment-tree-awareness.md
│   │       ├── PROMPT-Range-Query-Data-Structures.md
│   │       ├── Projects/
│   │       │   ├── 01-range-query-engine.md
│   │       │   ├── 02-dynamic-range-statistics-tool.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── pattern-and-prerequisite-map.md
│   │       └── practice-questions.md
│   ├── C04-Graph Algorithms and Network Optimization/
│   │   ├── 18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/
│   │   │   ├── SC01-Graph-Representation-and-Cost-Models/
│   │   │   │   ├── 01-graph-representations.md
│   │   │   │   ├── 02-directed-vs-undirected-and-weighted-vs-unweighted-graphs.md
│   │   │   │   └── 03-adjacency-list-matrix-edge-list-and-space-costs.md
│   │   │   ├── SC02-BFS-DFS-Connectivity-and-Grid-Traversal/
│   │   │   │   ├── 04-breadth-first-search.md
│   │   │   │   ├── 05-depth-first-search.md
│   │   │   │   ├── 06-connected-components-and-cycle-detection.md
│   │   │   │   ├── 07-grid-and-matrix-graph-problems.md
│   │   │   │   └── 08-flood-fill-and-connected-regions.md
│   │   │   ├── SC03-BFS-Distances-State-Spaces-and-Bipartite-Graphs/
│   │   │   │   ├── 09-multi-source-bfs-and-distance-transform.md
│   │   │   │   ├── 10-shortest-path-in-unweighted-graphs.md
│   │   │   │   ├── 11-bfs-state-space-and-visited-state-design.md
│   │   │   │   └── 12-bipartite-graphs-and-two-coloring.md
│   │   │   ├── SC04-DAGs-and-Topological-Ordering/
│   │   │   │   ├── 13-topological-sort.md
│   │   │   │   └── 14-kahn-algorithm-and-dfs-topological-sort.md
│   │   │   ├── SC05-Union-Find-and-Dynamic-Connectivity/
│   │   │   │   ├── 15-union-find.md
│   │   │   │   ├── 16-union-by-rank-size-and-path-compression.md
│   │   │   │   └── 17-disjoint-set-connectivity-and-cycle-detection.md
│   │   │   ├── SC06-Dijkstra-and-Implicit-Graph-Applications/
│   │   │   │   ├── 18-dijkstra-shortest-paths.md
│   │   │   │   ├── 19-dijkstra-stale-entries-path-reconstruction-and-negative-edge-counterexample.md
│   │   │   │   └── 20-graph-cloning-and-implicit-graphs.md
│   │   │   ├── PROMPT-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-dependency-resolver.md
│   │   │   │   ├── 02-multi-source-bfs-and-connectivity-lab.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   └── 24-Advanced-Graph-Algorithms-and-Tree-Structures/
│   │       ├── SC01-Graph-Selection-and-Advanced-Shortest-Paths/
│   │       │   ├── 01-graph-algorithm-selection-guide.md
│   │       │   ├── 02-bellman-ford-shortest-paths.md
│   │       │   ├── 03-floyd-warshall-all-pairs-shortest-paths.md
│   │       │   ├── 08-shortest-paths-with-special-constraints.md
│   │       │   ├── 10-a-star-search-and-heuristics.md
│   │       │   ├── 11-bidirectional-search-and-0-1-bfs.md
│   │       │   └── 17-graph-algorithm-complexity-and-tradeoffs.md
│   │       ├── SC02-Spanning-Trees-Connectivity-and-Dependency-Analysis/
│   │       │   ├── 04-minimum-spanning-trees-kruskal-and-prim.md
│   │       │   ├── 05-strongly-connected-components.md
│   │       │   ├── 06-bridges-and-articulation-points.md
│   │       │   ├── 07-advanced-union-find-patterns.md
│   │       │   ├── 09-advanced-topological-ordering-and-dependency-analysis.md
│   │       │   └── 23-strongly-connected-components-tarjan-vs-kosaraju.md
│   │       ├── SC03-Path-Feasibility-and-Computational-Hardness/
│   │       │   ├── 12-eulerian-and-hamiltonian-paths-introduction.md
│   │       │   └── 16-hamiltonian-path-and-np-completeness-awareness.md
│   │       ├── SC04-Network-Flow-Matching-and-Assignment/
│   │       │   ├── 13-network-flow-and-max-flow-min-cut-introduction.md
│   │       │   ├── 14-bipartite-matching-introduction.md
│   │       │   ├── 15-hungarian-assignment-algorithm-intuition.md
│   │       │   └── 24-max-flow-edmonds-karp-and-dinic-awareness.md
│   │       ├── SC05-Balanced-Trees-Traversal-and-Ancestor-Queries/
│   │       │   ├── 18-avl-trees-and-rotations.md
│   │       │   ├── 19-red-black-trees-and-balancing-invariants.md
│   │       │   ├── 20-morris-traversal-and-constant-space-traversal.md
│   │       │   ├── 21-euler-tour-and-subtree-queries.md
│   │       │   └── 22-binary-lifting-and-fast-lca.md
│   │       ├── SC06-Iterative-Graph-Ranking/
│   │       │   └── 25-pagerank-and-iterative-graph-ranking.md
│   │       ├── PROMPT-Advanced-Graph-Algorithms-and-Tree-Structures.md
│   │       ├── Projects/
│   │       │   ├── 01-graph-routing-and-algorithm-comparison.md
│   │       │   ├── 02-dependency-analysis-and-critical-path-tool.md
│   │       │   ├── 03-advanced-graph-correctness-and-selection-lab.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── pattern-and-prerequisite-map.md
│   │       └── practice-questions.md
│   ├── C05-Algorithm Design Paradigms and Optimization/
│   │   ├── 09-Recursion-and-Divide-and-Conquer/
│   │   │   ├── SC01-Recursion-Call-Stack-and-Complexity/
│   │   │   │   ├── 01-recursion-and-the-call-stack.md
│   │   │   │   ├── 02-recursion-trees-and-recursive-complexity.md
│   │   │   │   ├── 03-base-cases-progress-and-recursive-return-values.md
│   │   │   │   └── 04-recursion-tree-vs-call-stack-and-auxiliary-space.md
│   │   │   ├── SC02-Divide-and-Conquer-Recurrences-and-Combine-Invariants/
│   │   │   │   ├── 05-divide-and-conquer.md
│   │   │   │   ├── 06-recurrence-relations-and-master-theorem-intuition.md
│   │   │   │   └── 09-divide-and-conquer-combine-invariants.md
│   │   │   ├── SC03-Recursive-Applications-and-Explicit-Stack-Simulation/
│   │   │   │   ├── 07-recursive-array-and-string-problems.md
│   │   │   │   └── 08-iterative-simulation-with-explicit-stack.md
│   │   │   ├── PROMPT-Recursion-and-Divide-and-Conquer.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-recursive-to-iterative-equivalence-lab.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 19-Backtracking-and-Combinatorial-Search/
│   │   │   ├── SC01-Backtracking-Templates-and-Combinatorial-Enumeration/
│   │   │   │   ├── 01-backtracking.md
│   │   │   │   ├── 02-permutations-combinations-and-subsets.md
│   │   │   │   ├── 03-include-exclude-and-choice-loop-templates.md
│   │   │   │   ├── 04-combination-sum-and-reuse-vs-no-reuse.md
│   │   │   │   └── 05-duplicate-aware-subsets-and-permutations.md
│   │   │   ├── SC02-Constraints-Pruning-and-Search-Correctness/
│   │   │   │   ├── 06-constraint-satisfaction-and-pruning.md
│   │   │   │   ├── 07-combinatorial-counting-and-search-space-pruning.md
│   │   │   │   └── 12-pruning-correctness-and-undoing-state.md
│   │   │   ├── SC03-Grid-Puzzle-and-Partitioning-Applications/
│   │   │   │   ├── 08-word-search-and-grid-backtracking.md
│   │   │   │   ├── 09-n-queens-and-constraint-propagation.md
│   │   │   │   ├── 10-sudoku-and-search-ordering.md
│   │   │   │   └── 11-palindrome-partitioning-and-solution-enumeration.md
│   │   │   ├── PROMPT-Backtracking-and-Combinatorial-Search.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-backtracking-puzzle-solver.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 20-Greedy-Algorithms-and-Optimization/
│   │   │   ├── SC01-Greedy-Fundamentals-Proof-and-Counterexamples/
│   │   │   │   ├── 01-greedy-algorithm-fundamentals.md
│   │   │   │   ├── 02-greedy-choice-property-and-correctness.md
│   │   │   │   ├── 07-proving-or-disproving-a-greedy-strategy.md
│   │   │   │   ├── 08-greedy-vs-dynamic-programming.md
│   │   │   │   ├── 09-exchange-arguments-stays-ahead-and-cut-property.md
│   │   │   │   └── 12-greedy-failure-counterexamples-and-dp-alternatives.md
│   │   │   ├── SC02-Interval-Reachability-and-Circular-Optimization/
│   │   │   │   ├── 03-interval-scheduling-and-activity-selection.md
│   │   │   │   ├── 04-jump-game-and-reachability-patterns.md
│   │   │   │   └── 05-gas-station-and-circular-optimization-problems.md
│   │   │   ├── SC03-Greedy-Construction-Resource-Assignment-and-Scheduling/
│   │   │   │   ├── 06-huffman-coding-and-greedy-construction.md
│   │   │   │   ├── 10-sorting-based-greedy-and-resource-assignment.md
│   │   │   │   └── 11-heap-assisted-greedy-and-task-scheduling.md
│   │   │   ├── PROMPT-Greedy-Algorithms-and-Optimization.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-interval-scheduling-optimizer.md
│   │   │   │   ├── 02-resource-allocation-planner.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 21-Dynamic-Programming-Foundations-and-Core-Patterns/
│   │   │   ├── SC01-DP-State-Transitions-and-Execution-Strategies/
│   │   │   │   ├── 01-what-dynamic-programming-is.md
│   │   │   │   ├── 02-state-transition-and-base-case-design.md
│   │   │   │   ├── 03-memoization-vs-tabulation.md
│   │   │   │   └── 22-impossible-states-infinity-and-overflow-awareness.md
│   │   │   ├── SC02-One-and-Two-Dimensional-DP-Foundations/
│   │   │   │   ├── 04-one-dimensional-dp-patterns.md
│   │   │   │   ├── 05-climbing-stairs-house-robber-and-min-cost-path.md
│   │   │   │   └── 06-two-dimensional-dp-patterns.md
│   │   │   ├── SC03-Knapsack-Subset-Sum-and-Counting/
│   │   │   │   ├── 07-knapsack-and-subset-sum.md
│   │   │   │   ├── 08-zero-one-knapsack-update-order-and-subset-sum.md
│   │   │   │   ├── 09-unbounded-knapsack-and-coin-change.md
│   │   │   │   ├── 10-counting-vs-minimization-and-order-of-combinations.md
│   │   │   │   └── 11-partition-equal-subset-and-target-sum.md
│   │   │   ├── SC04-Grid-and-Sequence-Dynamic-Programming/
│   │   │   │   ├── 12-grid-path-and-matrix-dp.md
│   │   │   │   ├── 13-edit-distance-and-sequence-alignment.md
│   │   │   │   ├── 14-longest-common-subsequence-and-longest-common-substring.md
│   │   │   │   ├── 15-longest-increasing-subsequence.md
│   │   │   │   └── 16-lis-quadratic-dp-and-binary-search-optimization.md
│   │   │   ├── SC05-Reconstruction-and-Space-Optimization/
│   │   │   │   ├── 17-reconstructing-optimal-solutions-and-parent-pointers.md
│   │   │   │   └── 18-space-optimization-in-dynamic-programming.md
│   │   │   ├── SC06-State-Machine-Palindrome-and-Segmentation-DP/
│   │   │   │   ├── 19-state-machine-dp-stock-trading-and-maximum-profit.md
│   │   │   │   ├── 20-palindrome-dp-and-minimum-cuts.md
│   │   │   │   └── 21-word-break-and-segmentation-dp.md
│   │   │   ├── PROMPT-Dynamic-Programming-Foundations-and-Core-Patterns.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-fuzzy-text-matcher.md
│   │   │   │   ├── 02-dynamic-programming-pattern-library.md
│   │   │   │   ├── 03-dp-recurrence-derivation-and-brute-force-validation.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 23-Advanced-Dynamic-Programming-and-State-Space-Optimization/
│   │   │   ├── SC01-Interval-Partition-Tree-and-DAG-DP/
│   │   │   │   ├── 01-interval-and-partition-dp.md
│   │   │   │   ├── 02-tree-dynamic-programming.md
│   │   │   │   ├── 03-rerooting-dp-and-all-node-answers.md
│   │   │   │   └── 07-dag-dynamic-programming.md
│   │   │   ├── SC02-Bitmask-Digit-Game-and-Resource-State-DP/
│   │   │   │   ├── 04-bitmask-dynamic-programming-introduction.md
│   │   │   │   ├── 05-bitmask-dynamic-programming.md
│   │   │   │   ├── 06-digit-dp-tight-leading-zero-and-state-design.md
│   │   │   │   ├── 08-game-theory-state-minimax-and-memoization.md
│   │   │   │   └── 09-multidimensional-resource-constrained-dp.md
│   │   │   ├── SC03-Advanced-Transition-and-Complexity-Optimization/
│   │   │   │   ├── 10-dp-with-monotonic-queue-and-binary-search.md
│   │   │   │   ├── 11-divide-and-conquer-dp-optimization-awareness.md
│   │   │   │   └── 12-convex-hull-trick-awareness-and-preconditions.md
│   │   │   ├── PROMPT-Advanced-Dynamic-Programming-and-State-Space-Optimization.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-advanced-dp-state-design-and-oracle-lab.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   └── 28-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms/
│   │       ├── SC01-Advanced-Search-Randomization-and-Game-Strategies/
│   │       │   ├── 01-meet-in-the-middle.md
│   │       │   ├── 02-randomized-algorithms-and-hashing-tradeoffs.md
│   │       │   ├── 03-game-theory-minimax-and-game-dp.md
│   │       │   └── 04-reservoir-sampling-and-fisher-yates-shuffle.md
│   │       ├── SC02-Algorithm-Selection-Reduction-and-Complexity-Bounds/
│   │       │   ├── 05-choosing-between-greedy-dp-and-backtracking.md
│   │       │   ├── 06-reducing-one-problem-to-a-known-pattern.md
│   │       │   ├── 07-approximating-and-bounding-complexity.md
│   │       │   └── 08-problem-reduction-and-transforming-objectives.md
│   │       ├── SC03-Offline-Queries-and-Sequence-Pattern-Combinations/
│   │       │   ├── 09-offline-query-processing-and-sort-by-events.md
│   │       │   ├── 10-heap-plus-hash-map-and-lazy-deletion.md
│   │       │   ├── 11-sliding-window-plus-monotonic-deque.md
│   │       │   ├── 12-prefix-sum-plus-hashing-and-binary-search.md
│   │       │   ├── 13-binary-search-plus-greedy-feasibility.md
│   │       │   └── 14-sorting-plus-two-pointers-and-interval-sweep.md
│   │       ├── SC04-Graph-Trie-and-DP-Hybrid-Algorithms/
│   │       │   ├── 15-graph-plus-bitmask-state-search.md
│   │       │   ├── 16-trie-plus-dfs-backtracking.md
│   │       │   └── 17-dynamic-programming-plus-binary-search-and-graph-topology.md
│   │       ├── SC05-Branch-and-Bound-Hardness-and-Approximation/
│   │       │   ├── 18-branch-and-bound-vs-backtracking.md
│   │       │   ├── 19-computationally-hard-problem-families-and-exact-solution-limitations.md
│   │       │   ├── 20-p-np-np-hard-np-complete-and-polynomial-time-reductions.md
│   │       │   └── 21-approximation-algorithms-guarantees-and-heuristic-tradeoffs.md
│   │       ├── PROMPT-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms.md
│   │       ├── Projects/
│   │       │   ├── 01-mixed-pattern-challenge-set.md
│   │       │   ├── 02-hybrid-pattern-transfer-challenge.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── pattern-and-prerequisite-map.md
│   │       └── practice-questions.md
│   ├── C06-Specialized Mathematical, Bitwise and String Algorithms/
│   │   ├── 22-Bit-Manipulation-and-Bitwise-Algorithms/
│   │   │   ├── SC01-Binary-Representation-Masks-and-Integer-Semantics/
│   │   │   │   ├── 01-binary-representation-and-bitwise-operators.md
│   │   │   │   ├── 02-bit-masks-and-bit-flags.md
│   │   │   │   ├── 03-setting-clearing-toggling-and-checking-bits.md
│   │   │   │   ├── 04-shifts-and-integer-bit-properties.md
│   │   │   │   └── 11-python-unbounded-integers-and-fixed-width-masks.md
│   │   │   ├── SC02-Bit-Counting-XOR-and-Correctness/
│   │   │   │   ├── 05-counting-set-bits-and-hamming-weight.md
│   │   │   │   ├── 06-xor-patterns-and-single-number-problems.md
│   │   │   │   ├── 09-bit-tricks-and-common-interview-patterns.md
│   │   │   │   └── 10-bit-manipulation-correctness-and-edge-cases.md
│   │   │   ├── SC03-Bitset-Subset-and-Submask-Enumeration/
│   │   │   │   ├── 07-subsets-using-bitmasks.md
│   │   │   │   ├── 08-bitsets-bitmaps-and-set-operations.md
│   │   │   │   └── 12-submask-enumeration-and-bitwise-trie-preview.md
│   │   │   ├── PROMPT-Bit-Manipulation-and-Bitwise-Algorithms.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-bitwise-utility-library.md
│   │   │   │   ├── 02-subset-enumeration-toolkit.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 26-String-Algorithms-and-Text-Search/
│   │   │   ├── SC01-Exact-Matching-Prefix-Functions-and-Periodicity/
│   │   │   │   ├── 01-string-matching-fundamentals.md
│   │   │   │   ├── 02-kmp-and-prefix-function.md
│   │   │   │   ├── 03-z-algorithm.md
│   │   │   │   └── 12-string-periodicity-borders-and-repeated-patterns.md
│   │   │   ├── SC02-Rolling-Hashes-and-Collision-Verification/
│   │   │   │   ├── 04-rolling-hash-and-rabin-karp.md
│   │   │   │   ├── 05-rabin-karp-and-multi-pattern-hashing.md
│   │   │   │   └── 11-rolling-hash-collision-verification-and-double-hashing.md
│   │   │   ├── SC03-Palindrome-and-String-DP-Relationships/
│   │   │   │   ├── 06-manacher-and-palindromic-substrings.md
│   │   │   │   └── 09-longest-common-prefix-and-string-dp-links.md
│   │   │   ├── SC04-Multi-Pattern-Automata-and-Tokenization/
│   │   │   │   ├── 07-aho-corasick-multi-pattern-search.md
│   │   │   │   ├── 10-text-processing-for-logs-and-tokenization.md
│   │   │   │   └── 14-automata-based-matching-and-tokenization-boundaries.md
│   │   │   ├── SC05-Suffix-Structures-and-LCP/
│   │   │   │   ├── 08-suffix-arrays-and-suffix-trees-introduction.md
│   │   │   │   └── 13-suffix-array-lcp-construction-awareness.md
│   │   │   ├── PROMPT-String-Algorithms-and-Text-Search.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-substring-search-engine-benchmark.md
│   │   │   │   ├── 02-log-pattern-scanner-with-aho-corasick.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   └── 27-Math-Number-Theory-Combinatorics-and-Geometry/
│   │       ├── SC01-Number-Theory-Primes-and-Integer-Arithmetic/
│   │       │   ├── 01-gcd-lcm-and-euclidean-algorithm.md
│   │       │   ├── 02-primes-and-sieve-of-eratosthenes.md
│   │       │   ├── 03-modular-arithmetic-and-fast-exponentiation.md
│   │       │   ├── 06-modular-inverses-and-primality-assumptions.md
│   │       │   ├── 07-prime-factorization-and-divisor-enumeration.md
│   │       │   └── 08-integer-square-root-and-overflow-aware-arithmetic.md
│   │       ├── SC02-Combinatorics-Probability-and-Counting/
│   │       │   ├── 04-combinatorics-nCr-and-counting-with-modulo.md
│   │       │   ├── 05-probability-and-expected-value-for-interviews.md
│   │       │   └── 09-inclusion-exclusion-and-counting-complements.md
│   │       ├── SC03-Computational-Geometry-and-Sweep-Algorithms/
│   │       │   ├── 10-basic-computational-geometry-and-line-sweep.md
│   │       │   ├── 11-convex-hull-and-closest-pair-introduction.md
│   │       │   └── 12-orientation-cross-product-and-segment-intersection.md
│   │       ├── PROMPT-Math-Number-Theory-Combinatorics-and-Geometry.md
│   │       ├── Projects/
│   │       │   ├── 01-number-theory-toolkit.md
│   │       │   ├── 02-geometry-problem-set.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── pattern-and-prerequisite-map.md
│   │       └── practice-questions.md
│   ├── C07-Applied DSA for Data, Systems and AI Engineering/
│   │   ├── 29-Probabilistic-Streaming-and-Advanced-Data-Structures/
│   │   │   ├── SC01-Approximate-Membership-and-Filter-Tradeoffs/
│   │   │   │   ├── 01-why-approximate-data-structures-exist.md
│   │   │   │   ├── 02-bloom-filter-and-counting-bloom-filter.md
│   │   │   │   └── 03-cuckoo-filters-and-deletion-tradeoffs.md
│   │   │   ├── SC02-Frequency-Cardinality-and-Quantile-Sketches/
│   │   │   │   ├── 04-count-min-sketch-and-frequency-estimation.md
│   │   │   │   ├── 05-hyperloglog-and-cardinality-estimation.md
│   │   │   │   ├── 06-quantile-sketches-tdigest-and-kll-intuition.md
│   │   │   │   ├── 10-heavy-hitters-and-streaming-algorithms.md
│   │   │   │   └── 15-error-bounds-mergeability-and-memory-budgeting.md
│   │   │   ├── SC03-Ordered-Hash-Based-and-Bitmap-Structures/
│   │   │   │   ├── 07-skip-lists.md
│   │   │   │   ├── 08-cuckoo-and-open-addressing-hash-tables.md
│   │   │   │   ├── 09-consistent-hashing-and-hash-rings.md
│   │   │   │   └── 13-bitmap-and-compressed-bitmap-use-cases.md
│   │   │   ├── SC04-Streaming-Windows-Sampling-and-Expiration/
│   │   │   │   ├── 11-sliding-window-statistics-over-streams.md
│   │   │   │   ├── 12-reservoir-sampling-for-unbounded-streams.md
│   │   │   │   └── 14-sliding-window-expiration-and-event-time-intuition.md
│   │   │   ├── PROMPT-Probabilistic-Streaming-and-Advanced-Data-Structures.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-bloom-filter-deduplicator.md
│   │   │   │   ├── 02-streaming-analytics-sketch-library.md
│   │   │   │   ├── 03-consistent-hash-ring-simulator.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/
│   │   │   ├── SC01-Memory-Hierarchy-and-External-Memory-Algorithms/
│   │   │   │   ├── 01-memory-hierarchy-and-io-cost-model.md
│   │   │   │   ├── 04-external-merge-sort.md
│   │   │   │   └── 12-external-memory-algorithms-and-io-aware-complexity.md
│   │   │   ├── SC02-Storage-Indexes-Integrity-and-Write-Tradeoffs/
│   │   │   │   ├── 02-b-trees-and-b-plus-trees.md
│   │   │   │   ├── 03-lsm-trees-memtables-and-compaction.md
│   │   │   │   ├── 09-inverted-indexes-postings-lists-and-intersection.md
│   │   │   │   ├── 10-merkle-trees-and-integrity-comparison.md
│   │   │   │   └── 13-compression-vs-query-speed-and-write-amplification.md
│   │   │   ├── SC03-Join-Partitioning-and-Distributed-Aggregation/
│   │   │   │   ├── 05-hash-joins-sort-merge-joins-and-nested-loops.md
│   │   │   │   ├── 06-partitioning-sharding-and-skew-handling.md
│   │   │   │   ├── 08-mapreduce-style-algorithm-design.md
│   │   │   │   └── 11-partitioned-hash-aggregation-and-spill-handling.md
│   │   │   ├── SC04-Columnar-Encoding-and-Compression/
│   │   │   │   └── 07-columnar-encoding-run-length-and-dictionary.md
│   │   │   ├── PROMPT-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-mini-lsm-key-value-store.md
│   │   │   │   ├── 02-external-sort-for-large-files.md
│   │   │   │   ├── 03-join-algorithm-comparison.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 31-Similarity-Search-Retrieval-and-AI-Algorithms/
│   │   │   ├── SC01-Similarity-Metrics-and-Exact-Spatial-Search/
│   │   │   │   ├── 01-nearest-neighbor-search-fundamentals.md
│   │   │   │   ├── 02-distance-metrics-cosine-dot-product-and-l2.md
│   │   │   │   └── 03-kd-trees-and-ball-trees.md
│   │   │   ├── SC02-Hash-Based-Similarity-and-Approximate-Vector-Indexes/
│   │   │   │   ├── 04-minhash-and-jaccard-similarity.md
│   │   │   │   ├── 05-locality-sensitive-hashing.md
│   │   │   │   ├── 06-hnsw-and-graph-based-ann-search.md
│   │   │   │   ├── 07-inverted-file-index-ivf-and-clustering-for-ann.md
│   │   │   │   └── 08-product-quantization-pq-and-compressed-vector-search.md
│   │   │   ├── SC03-Sparse-Retrieval-Ranking-and-Graph-Search/
│   │   │   │   ├── 09-top-k-retrieval-and-reranking-with-heaps.md
│   │   │   │   ├── 10-sparse-matrix-operations-coo-csr-csc-and-nonzero-complexity.md
│   │   │   │   ├── 11-bm25-and-postings-merge-algorithm-intuition.md
│   │   │   │   ├── 12-hybrid-retrieval-and-reciprocal-rank-fusion.md
│   │   │   │   └── 13-graph-traversal-and-pagerank-for-knowledge-retrieval.md
│   │   │   ├── SC04-Decoding-Tokenization-and-Sampling-Algorithms/
│   │   │   │   ├── 14-beam-search-and-constrained-decoding.md
│   │   │   │   ├── 15-tokenizer-merge-algorithms-and-priority-queue-intuition.md
│   │   │   │   └── 16-top-k-top-p-and-seeded-sampling.md
│   │   │   ├── SC05-Retrieval-Benchmarking-and-Tradeoffs/
│   │   │   │   └── 17-recall-latency-memory-benchmark-methodology.md
│   │   │   ├── PROMPT-Similarity-Search-Retrieval-and-AI-Algorithms.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-mini-vector-search-engine.md
│   │   │   │   ├── 02-retrieval-quality-vs-cost-benchmark.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   └── 32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/
│   │       ├── SC01-Workflow-DAGs-Planning-and-Incremental-Computation/
│   │       │   ├── 01-dag-scheduling-and-task-planning-search.md
│   │       │   ├── 03-agent-workflow-graphs-and-state-machines.md
│   │       │   ├── 05-monte-carlo-tree-search-intuition-and-exploration-exploitation.md
│   │       │   └── 10-graph-dependency-incremental-recomputation.md
│   │       ├── SC02-Rate-Limiting-Scheduling-and-Resource-Allocation/
│   │       │   ├── 02-rate-limiting-token-bucket-and-leaky-bucket.md
│   │       │   ├── 06-priority-fairness-deadlines-and-starvation.md
│   │       │   ├── 07-bin-packing-and-resource-allocation-heuristics.md
│   │       │   └── 08-batching-and-queue-scheduling-for-inference.md
│   │       ├── SC03-Caching-Eviction-and-Memory-Budgets/
│   │       │   ├── 04-caching-and-memoization-for-llm-applications.md
│   │       │   └── 09-cache-eviction-and-reuse-under-memory-budgets.md
│   │       ├── SC04-Streaming-Metering-and-Cost-Aggregation/
│   │       │   └── 11-streaming-usage-metering-and-cost-aggregation.md
│   │       ├── PROMPT-Applied-AI-Agent-Scheduling-and-Resource-Algorithms.md
│   │       ├── Projects/
│   │       │   ├── 01-agent-task-dag-scheduler.md
│   │       │   ├── 02-rate-limiter-and-llm-request-queue.md
│   │       │   ├── 03-bounded-agent-scheduler-and-fairness-test.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── pattern-and-prerequisite-map.md
│   │       └── practice-questions.md
│   ├── C08-Interview Preparation, Practice and Integrated Capstones/
│   │   ├── 33-Interview-Pattern-Recognition-and-Constraint-Driven-Selection/
│   │   │   ├── SC01-Pattern-Recognition-Constraints-and-Invalid-Signals/
│   │   │   │   ├── 01-pattern-recognition-and-problem-classification.md
│   │   │   │   ├── 02-pattern-recognition-drills.md
│   │   │   │   ├── 03-reading-constraints-and-estimating-feasible-complexity.md
│   │   │   │   └── 04-problem-signals-vs-proof-and-false-pattern-matches.md
│   │   │   ├── SC02-Sequence-Search-and-Data-Structure-Pattern-Selection/
│   │   │   │   ├── 05-arrays-strings-and-hashing-pattern-selection.md
│   │   │   │   ├── 06-contiguous-window-vs-prefix-sum-vs-kadane.md
│   │   │   │   ├── 07-pattern-selection-for-sorted-and-monotone-search.md
│   │   │   │   └── 08-linked-list-stack-queue-and-heap-pattern-selection.md
│   │   │   ├── SC03-Graph-State-Space-and-Paradigm-Selection/
│   │   │   │   ├── 09-tree-graph-and-state-space-pattern-selection.md
│   │   │   │   └── 10-greedy-vs-backtracking-vs-dp-decision-framework.md
│   │   │   ├── SC04-Optimization-Preprocessing-and-Correctness-Defense/
│   │   │   │   ├── 11-brute-force-to-optimized-solution-derivation.md
│   │   │   │   ├── 12-repeated-computation-and-preprocessing-tradeoffs.md
│   │   │   │   └── 13-correctness-and-invariant-defense-drills.md
│   │   │   ├── SC05-Hybrid-Pattern-Transfer-and-Changed-Constraints/
│   │   │   │   ├── 14-combined-pattern-selection-and-transfer.md
│   │   │   │   └── 15-followup-constraints-that-invalidate-the-original-solution.md
│   │   │   ├── PROMPT-Interview-Pattern-Recognition-and-Constraint-Driven-Selection.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-pattern-recognition-practice-engine.md
│   │   │   │   ├── 02-untagged-pattern-classification-and-counterexample-drill.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 34-Online-Assessments-and-Implementation-Debugging/
│   │   │   ├── SC01-Assessment-Formats-IO-and-Question-Triage/
│   │   │   │   ├── 01-online-assessment-formats-and-platform-specific-rules.md
│   │   │   │   ├── 02-stdin-stdout-parsing-and-multiple-test-cases.md
│   │   │   │   ├── 03-function-only-vs-standalone-program-submissions.md
│   │   │   │   └── 04-time-budget-and-question-triage.md
│   │   │   ├── SC02-Boundary-Inputs-and-Implementation-Debugging/
│   │   │   │   ├── 05-hidden-test-case-strategy-and-boundary-inputs.md
│   │   │   │   ├── 06-common-python-index-mutation-and-aliasing-bugs.md
│   │   │   │   ├── 07-recursion-depth-and-memory-limit-debugging.md
│   │   │   │   ├── 08-off-by-one-and-infinite-loop-debugging.md
│   │   │   │   └── 09-graph-visited-state-and-dp-initialization-bugs.md
│   │   │   ├── SC03-Differential-Adversarial-and-Resource-Limit-Testing/
│   │   │   │   ├── 10-differential-testing-with-small-brute-force-oracles.md
│   │   │   │   ├── 11-randomized-and-adversarial-test-generation.md
│   │   │   │   └── 12-debugging-time-limit-and-memory-limit-exceeded.md
│   │   │   ├── SC04-Timed-Practice-and-Assessment-Integrity/
│   │   │   │   ├── 13-timed-coding-practice-strategy.md
│   │   │   │   └── 14-honest-assessment-rules-and-no-unauthorized-assistance.md
│   │   │   ├── PROMPT-Online-Assessments-and-Implementation-Debugging.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-timed-online-assessment-with-hidden-tests.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 35-Live-Coding-Interviews-and-Follow-Up-Variations/
│   │   │   ├── SC01-Mock-Interview-Communication-and-Problem-Framing/
│   │   │   │   ├── 01-mock-interview-routine.md
│   │   │   │   ├── 02-think-aloud-without-narrating-every-keystroke.md
│   │   │   │   ├── 03-clarifying-ambiguous-requirements-and-constraints.md
│   │   │   │   └── 04-explaining-brute-force-and-alternative-approaches.md
│   │   │   ├── SC02-Time-Management-Independent-Coding-and-Dry-Runs/
│   │   │   │   ├── 05-interview-time-boxing-and-hint-recovery.md
│   │   │   │   ├── 06-coding-without-autocomplete-or-execution-when-required.md
│   │   │   │   └── 07-dry-runs-and-counterexamples-under-pressure.md
│   │   │   ├── SC03-Follow-Up-Constraints-Generalization-and-Reporting/
│   │   │   │   ├── 08-followups-changing-input-size-or-memory-budget.md
│   │   │   │   ├── 09-followups-streaming-online-and-dynamic-updates.md
│   │   │   │   ├── 10-followups-duplicates-negative-values-and-ordering.md
│   │   │   │   ├── 11-followups-reconstructing-solutions-and-reporting-all-answers.md
│   │   │   │   └── 12-followups-generalizing-one-pattern-to-another.md
│   │   │   ├── SC04-Uncertainty-and-Partial-Correctness/
│   │   │   │   └── 13-communicating-uncertainty-and-partial-correctness.md
│   │   │   ├── PROMPT-Live-Coding-Interviews-and-Follow-Up-Variations.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-live-mock-with-adversarial-followups.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 36-Company-and-Role-Specific-Interview-Preparation/
│   │   │   ├── SC01-Interview-Verification-and-Employer-Specific-Preparation/
│   │   │   │   ├── 01-interview-process-verification-and-recruiter-questions.md
│   │   │   │   ├── 02-big-tech-and-product-company-preparation.md
│   │   │   │   ├── 03-gcc-and-global-enterprise-technical-coding-preparation.md
│   │   │   │   ├── 04-private-bank-fintech-and-risk-engineering-preparation.md
│   │   │   │   ├── 05-big-four-consulting-and-it-services-preparation.md
│   │   │   │   ├── 06-startup-and-practical-engineering-coding-preparation.md
│   │   │   │   └── 12-source-dated-company-question-research-and-evidence-limits.md
│   │   │   ├── SC02-Engineering-Role-Specific-Preparation/
│   │   │   │   ├── 07-ai-ml-and-applied-ai-coding-preparation.md
│   │   │   │   └── 08-backend-data-platform-and-infrastructure-preparation.md
│   │   │   ├── SC03-Seniority-Assessment-Boundaries-and-AI-Permission/
│   │   │   │   ├── 09-role-seniority-and-difficulty-calibration.md
│   │   │   │   ├── 10-machine-coding-vs-dsa-vs-system-design-boundaries.md
│   │   │   │   └── 11-ai-assisted-assessments-and-employer-permission.md
│   │   │   ├── SC04-Individual-Gap-Analysis-and-Practice-Planning/
│   │   │   │   └── 13-individual-gap-analysis-and-targeted-practice-plan.md
│   │   │   ├── PROMPT-Company-and-Role-Specific-Interview-Preparation.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-role-specific-interview-preparation-dossier.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   ├── 37-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems/
│   │   │   ├── SC01-Spaced-Repetition-Error-Review-and-Scheduling/
│   │   │   │   ├── 01-spaced-repetition-practice-system.md
│   │   │   │   ├── 02-reviewing-failed-solutions-and-error-patterns.md
│   │   │   │   └── 09-review-scheduling-and-error-category-remediation.md
│   │   │   ├── SC02-Practice-Taxonomy-Scaffolding-and-Mixed-Sets/
│   │   │   │   ├── 03-question-bank-taxonomy-primary-and-secondary-pattern-tags.md
│   │   │   │   ├── 04-guided-to-independent-practice-and-fading-hints.md
│   │   │   │   ├── 05-interleaved-untagged-mixed-topic-practice.md
│   │   │   │   ├── 06-solving-mixed-topic-problems-under-time-limits.md
│   │   │   │   ├── 07-advanced-interview-question-bank.md
│   │   │   │   └── 08-difficulty-calibration-and-progressive-sets.md
│   │   │   ├── SC03-Independent-Transfer-Holdouts-and-Source-Integrity/
│   │   │   │   ├── 10-independent-re-solve-and-transfer-verification.md
│   │   │   │   ├── 11-unseen-holdout-and-contamination-control.md
│   │   │   │   └── 12-problem-source-licensing-and-original-question-design.md
│   │   │   ├── PROMPT-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems.md
│   │   │   ├── Practice_Bank/
│   │   │   │   ├── 01-Arrays-Strings-and-Hashing/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-025-problem-slots.md
│   │   │   │   │   ├── hard-010-problem-slots.md
│   │   │   │   │   ├── medium-045-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 02-Two-Pointers-Sliding-Windows-and-Prefix-Sums/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-015-problem-slots.md
│   │   │   │   │   ├── hard-010-problem-slots.md
│   │   │   │   │   ├── medium-035-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 03-Binary-Search/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-008-problem-slots.md
│   │   │   │   │   ├── hard-005-problem-slots.md
│   │   │   │   │   ├── medium-022-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 04-Sorting-Intervals-and-Greedy/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-012-problem-slots.md
│   │   │   │   │   ├── hard-007-problem-slots.md
│   │   │   │   │   ├── medium-026-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 05-Linked-Lists/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-010-problem-slots.md
│   │   │   │   │   ├── hard-003-problem-slots.md
│   │   │   │   │   ├── medium-017-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 06-Stacks-and-Queues/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-010-problem-slots.md
│   │   │   │   │   ├── hard-005-problem-slots.md
│   │   │   │   │   ├── medium-020-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 07-Trees-and-Tries/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-015-problem-slots.md
│   │   │   │   │   ├── hard-010-problem-slots.md
│   │   │   │   │   ├── medium-035-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 08-Heaps-and-Priority-Queues/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-007-problem-slots.md
│   │   │   │   │   ├── hard-005-problem-slots.md
│   │   │   │   │   ├── medium-018-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 09-Graphs-and-Union-Find/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-013-problem-slots.md
│   │   │   │   │   ├── hard-012-problem-slots.md
│   │   │   │   │   ├── medium-035-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 10-Recursion-and-Backtracking/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-008-problem-slots.md
│   │   │   │   │   ├── hard-005-problem-slots.md
│   │   │   │   │   ├── medium-022-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 11-Dynamic-Programming/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-012-problem-slots.md
│   │   │   │   │   ├── hard-015-problem-slots.md
│   │   │   │   │   ├── medium-043-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 12-Bit-Manipulation-and-Mathematics/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-008-problem-slots.md
│   │   │   │   │   ├── hard-003-problem-slots.md
│   │   │   │   │   ├── medium-014-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── 13-Advanced-and-Mixed-Patterns/
│   │   │   │   │   ├── README.md
│   │   │   │   │   ├── easy-007-problem-slots.md
│   │   │   │   │   ├── hard-010-problem-slots.md
│   │   │   │   │   ├── medium-018-problem-slots.md
│   │   │   │   │   └── pattern-coverage-and-review-log.md
│   │   │   │   ├── README.md
│   │   │   │   ├── holdout-selection-and-assessment-rules.md
│   │   │   │   └── problem-id-registry-and-source-manifest.md
│   │   │   ├── Projects/
│   │   │   │   ├── 01-practice-log-first-50-problems.md
│   │   │   │   ├── 02-advanced-problem-solving-portfolio.md
│   │   │   │   └── README.md
│   │   │   ├── README.md
│   │   │   ├── completion-gate.md
│   │   │   ├── pattern-and-prerequisite-map.md
│   │   │   └── practice-questions.md
│   │   └── 38-DSA-Capstones-and-Final-Interview-Readiness/
│   │       ├── SC01-Capstone-Scope-Toolkit-and-Complexity-Benchmarking/
│   │       │   ├── 01-capstone-requirements-and-success-criteria.md
│   │       │   ├── 02-building-a-reusable-dsa-algorithm-toolkit.md
│   │       │   ├── 03-benchmarking-and-complexity-validation.md
│   │       │   └── 10-baseline-vs-optimized-solution-evidence-and-complexity-audit.md
│   │       ├── SC02-Mock-Interviews-and-Role-Based-Readiness/
│   │       │   ├── 04-weekly-mock-interview-and-review-cycle.md
│   │       │   ├── 05-final-readiness-assessment.md
│   │       │   ├── 09-final-unseen-mixed-assessment-and-followup-defense.md
│   │       │   └── 11-interview-readiness-by-role-and-difficulty.md
│   │       ├── SC03-Project-Demonstration-and-System-Design-Bridge/
│   │       │   ├── 07-final-project-documentation-and-demonstration.md
│   │       │   └── 08-system-design-bridge-from-dsa-to-architecture.md
│   │       ├── SC04-Remediation-Revision-and-Retest/
│   │       │   ├── 06-gaps-remediation-and-revision-plan.md
│   │       │   └── 12-post-assessment-remediation-and-retest.md
│   │       ├── Assessment_Pack/
│   │       │   ├── README.md
│   │       │   ├── core-topic-gate-schedule.md
│   │       │   ├── diagnostic-baseline.md
│   │       │   ├── followup-variation-bank.md
│   │       │   ├── live-mock-interview-blueprints.md
│   │       │   ├── online-assessment-blueprints.md
│   │       │   ├── readiness-evidence-and-retest-log.md
│   │       │   ├── role-specific-mock-selection.md
│   │       │   └── untagged-mixed-assessment-blueprints.md
│   │       ├── PROMPT-DSA-Capstones-and-Final-Interview-Readiness.md
│   │       ├── Projects/
│   │       │   ├── 01-dsa-algorithm-toolkit-capstone.md
│   │       │   ├── 02-final-timed-interview-simulation.md
│   │       │   ├── 03-applied-dsa-capstone-and-role-specific-technical-defense.md
│   │       │   └── README.md
│   │       ├── README.md
│   │       ├── completion-gate.md
│   │       ├── pattern-and-prerequisite-map.md
│   │       └── practice-questions.md
│   ├── README.md
│   ├── core-advanced-and-specialist-boundaries.md
│   ├── curriculum-map.md
│   ├── interview-pattern-taxonomy.md
│   ├── learning-sequence-and-prerequisite-map.md
│   ├── practice-bank-and-progress-tracker.md
│   ├── role-wise-dsa-application-map.md
│   ├── source-register.md
│   └── stage-completion-standard.md
```
