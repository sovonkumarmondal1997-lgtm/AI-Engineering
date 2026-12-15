# Core, Advanced and Specialist Boundaries

**Parent discipline:** `02-Python Programming & DSA/`  
**Stage:** `02-Data Structures & Algorithms/`  
**Document:** Stage-level classification, learning depth and scope policy  
**File sequence:** 02 of 09  
**Audience:** Beginners in DSA who have studied `01-Programming & Computational Thinking/`  
**Status:** Reviewed working edition; classification is the roadmap's proposed learning policy, not a frozen curriculum or a universal employer requirement.

> A complete curriculum shows you everything that can be learned. A good learning route tells you what you must master now, what you can study later and what you need only for a particular engineering problem. Do not mistake a large syllabus for a requirement to master every technique at the same time.

## 1. Purpose and how to use this document

Read [README.md](README.md) and complete the entry readiness process before using this policy to select your route. The purpose of this document is to make learning priorities explicit: **what is compulsory, what is elective, how deeply to study it, and what evidence permits you to claim mastery**. It does not teach every algorithm, replace module lessons or define company-specific hiring requirements.

By the end of this document, you should be able to classify a lesson, distinguish its required depth from its difficulty, identify prerequisites, choose role-relevant electives, record evidence honestly, and explain where algorithm knowledge ends and other engineering disciplines begin.

The companion [curriculum-map.md](curriculum-map.md) owns the complete category, module, SC and lesson inventory; [learning-sequence-and-prerequisite-map.md](learning-sequence-and-prerequisite-map.md) owns execution order; [stage-completion-standard.md](stage-completion-standard.md) owns detailed gates. These are planned companion paths in the project tree, not a claim that their files have already been authored. Use this policy with their actual contents when available.

## 2. Four tracks: C, A, S and G

A track classifies a topic by its educational purpose, not by its perceived interview difficulty. An easy task can test an advanced technique; a demanding problem can combine only core techniques. A track is not the same thing as the category prefix `C01`, `C02`, etc. Those prefixes identify directories.

| Track | What it means | Minimum learning expectation | Evidence |
|---|---|---|---|
| C — Core | Required general DSA foundation | Normally D3: independently derive and implement, justify correctness and costs, recognize variations | Unseen tasks, tests, code defense and delayed retention |
| A — Advanced | Recommended after core prerequisites; compulsory within an explicitly selected advanced path | Normally D2–D3, with D3 for techniques for which mastery is claimed | Independent oracle comparison, proof, transfer and justified alternatives |
| S — Specialist | Domain-dependent techniques; optional for general core | D1 awareness of relevant unselected topics; D3/D4 for selected techniques as the project or role requires | Correctness or approximation evidence, realistic workload comparison and technical defense where applicable |
| G — Governance/integration | Learning controls, evidence management, assessment and capstones | Independently produce the required artifacts and satisfy applicable gates | Traceable records, reviews, mocks, capstone, remediation and retention |

### 2.1 Why the distinction matters

- Core creates transferable problem-solving competence rather than familiarity with a particular problem bank.
- Advanced study extends the kinds of constraints you can handle, such as online updates, weighted graphs, more complex state or text search. It builds on core; it is not a replacement for core.
- Specialist study connects an algorithm to a workload, objective and operating constraints. Exact answers, approximations, heuristics and measured quality must not be conflated.
- Governance makes learning verifiable. It is not a shortcut to technical depth and cannot be passed by reading templates alone.

### 2.2 What takes precedence?

Apply these rules in order:

1. Find the exact lesson in the curriculum map. Its explicit C/A/S/G label overrides the SC and module base labels. For a lesson without an explicit override, use its applicable roadmap classification; do not invent one for an unclassified supporting file.
2. Check whether it is a preview, a repeated foundational topic or the primary owner lesson. A preview is exposure, not a mastery pass. Complete the owner lesson before claiming the required depth.
3. Apply prerequisite gates and the relevant core or selected-track requirement. Selecting an elective project makes its necessary prerequisite skills compulsory for that project, not universally core.
4. If an existing lesson, project or assessment imposes a stricter applicable acceptance criterion, inspect and respect it. Escalate incompatible policies rather than silently changing the classification.
5. Record the planned depth before the attempt. Increase depth when the intended workload or next dependency requires it. Preserve the original track label when doing so.

## 3. Depth scale: from recognition to applied evaluation

The depth scale describes what you can demonstrate for a specific technique. It is cumulative: a claim of higher depth must be supported by the relevant lower-level understanding. A high score on one technique is not evidence of mastery of an entire module.

| Depth | What you should be able to do | Example: binary search | What is not sufficient |
|---|---|---|---|
| D0 — Not studied | Identify the topic as unstudied; make no proficiency claim | You have not yet studied it | Seeing its filename |
| D1 — Awareness | Explain purpose, input contract, basic mechanism, use case and limitation; give a counterexample to misuse | Explain sortedness and why eliminating half the range works only under an appropriate ordering or monotone predicate | Memorizing the name or definition |
| D2 — Implementation proficiency | Implement with appropriate references, trace execution, test valid and boundary cases and explain the implementation | Implement a search for the first occurrence with references; compare with a linear scan | Copying code that happens to pass one example |
| D3 — Independent mastery | Independently derive a solution, prove correctness and termination, analyze cost, test, solve an unseen variant and demonstrate retention | Derive a first-true search over a monotone predicate, handle empty/no-true/all-true cases and explain invariant and per-check cost | A familiar solution reproduced from memory or an AI-assisted attempt |
| D4 — Applied evaluation | Compare alternatives under a realistic workload, measure actual quality/cost and defend the selection and limitations | Compare linear scan, ordered lookup and hash lookup for specified read/update distributions and memory limits; defend a choice | One timing measurement or an unsupported production-readiness claim |

At D2, distinguish guided and independently implemented work. An independent implementation alone is not D3: transfer, correctness reasoning and retained ability are required. D4 is a workload-specific claim; it does not certify all operational engineering skills. G artifacts use the applicable acceptance standard rather than automatically receiving a numeric D-level.

### 3.1 From depth to practice

For a new technique, progress through theory → example → dry run → Python implementation → guided tests → independent practice → unseen transfer → delayed review. At D1 stop after a precise explanation and limitation when no implementation is required. At D2 write tests and reproduce the behavior. At D3 hide the reference solution, derive independently and defend a changed constraint. At D4 compare alternatives with consistent data, contracts and measurement conditions.

Example of a depth failure: knowing that a heap can obtain a maximum does not establish that Python's usual `heapq` min-heap returns a maximum by default. Reading a heap implementation is not evidence that you can maintain its invariant, handle ties, or choose it over sorting. These are distinct learning outcomes.

## 4. General core route — what must be mastered

Core consists of the C-coded lessons in Modules 01–15 and 17–21, plus the six C-coded bitwise basics in Module 22. The static/difference range fundamentals in Module 25 revisit the skills owned by Module 05; demonstrate these in 05 and revisit in 25 if choosing dynamic range work. Basic prefix-search awareness from Module 16 is recommended, not mandatory for the general core. A or S lessons located inside core modules remain elective unless needed for a selected project or stricter applicable gate.

### 4.1 Required capability families

| Capability | Relevant core owners | What to demonstrate independently |
|---|---|---|
| Cost and correctness | 01–03 | Explicit contracts, operation counts, complexity cases, proofs, baseline/optimization and Python testing |
| Sequence and hash reasoning | 04–08 | Scan, frequency, complement, prefix, pointer, window and monotone search with justified domains |
| Recursive reasoning and ordering | 09–10 | Termination, divide and conquer, sorting and selection; explain stability and mutation |
| Abstract structures | 11–12, 15, 17 | Node identity, LIFO/FIFO, monotonic candidates, tree/BST invariants, heaps and core composite structures |
| Grid and interval models | 13–14 | Bounds, transformation, aggregation, event ties and resource-count reasoning |
| Graph foundations | 18 | Representation, BFS/DFS, DAG order, union-find and shortest paths with valid weight assumptions |
| Design paradigms | 19–21 | Search-space pruning, greedy proof and counterexamples, DP state, transition, base cases and costs |
| Integer representation | 22 (C-coded only) | Binary representation, bit operations, shifts, flags, set-bit counting and signed/fixed-width contract |

The table groups capabilities; it is not a new curriculum order. In particular, recursion in 09 must precede dependent merge/tree algorithms, queue basics in 12 precede BFS, and heap basics in 17 precede heapsort and Dijkstra. Use the sequence document for return passes. Do not require competitive-programming shortcuts, hard-only tasks or every advanced project to establish the core credential.

### 4.2 Core practice priorities

Start with a straightforward correct solution. State the input dimensions and the operation model; then justify why the optimized method eliminates work without discarding valid answers. Verify boundary cases, including empty input, duplicates, ties, mutation and invalid assumptions where relevant. Practice untagged problems so you learn to select the algorithm rather than match a heading.

Core is not defined by whether a technique is easy to memorize. For example, a recursive solution can be short yet fail on a deep input; an iterative alternative may be longer but respect a stack budget. Both correctness and resource feasibility matter. Use standard library operations when appropriate, while learning their implementation principles in the owning lessons.

## 5. Advanced route — deeper algorithmic reasoning

After relevant core prerequisites, select from Modules 16, 22–28. Module 22 has required core topics and Module 25 has repeated core foundations. In these modules, explicitly S-coded techniques are still specialist topics. Advanced selection is not a blanket requirement to implement every variant.

| Module | Advanced learning emphasis | Typical reason to go deeper | Main evidence |
|---|---|---|---|
| 16 | Tries, prefix operations and autocomplete | Repeated prefix queries over a changing vocabulary | Compare with scan; defend terminal markers and deletion |
| 22 | XOR patterns, bitsets and enumeration | Compact representation or small combinatorial state | Verify domain, signed width and output costs |
| 23 | Advanced DP and state compression | Large state spaces, constraints or memory limits | Derive state and prove any compression preserves dependencies |
| 24 | Advanced shortest paths, connectivity, spanning trees and tree structures | More complex weights, graph structure or ordered operations | Compare valid algorithms and prove representation invariants |
| 25 | Fenwick/segment trees and static range structures | Interleaved range queries and updates | Compare query/update traces with a list oracle |
| 26 | String matching and text search | Repeated matching over substantial text | Compare matches with naive scan and test overlap/boundaries |
| 27 | Number theory, combinatorics and mathematical techniques | Arithmetic or counting constraints | Derive mathematical conditions; compare with small exact cases |
| 28 | Hybrid problem solving | No single core pattern satisfies the constraints | Defend combined invariants and cost, reject invalid shortcuts |

Learn the conditions before the template. Earliest-finish greedy scheduling maximizes the number of compatible intervals in the unweighted problem, but need not maximize total value. A capacity-indexed 0/1 knapsack DP can have O(nW) time (n items, nonnegative integer capacity W, positive integer weights, constant-cost state arithmetic), which is pseudo-polynomial because W can be exponentially larger than its binary encoding length. A balanced search tree can support ordered operations efficiently, but it adds implementation and memory overhead; a sorted list plus binary search may be adequate for a mostly-read small workload. A dynamic range structure is unnecessary when a static additive prefix index suffices.

### 5.1 Worked boundary example: static versus dynamic range sums

Given `[3, 1, 4, 2]`, the exclusive prefix array is `[0, 3, 4, 8, 10]`. For half-open range `[1, 3)`, the sum is `P[3] - P[1] = 8 - 3 = 5`. A scan produces the same result by adding 1 and 4. Building the prefix array takes O(n) time and O(n) storage; subsequent range-sum queries take O(1) time in a constant-cost arithmetic model. If a point value changes, rebuilding all affected prefix entries may take O(n) time in the worst case. A Fenwick tree offers O(log n) point-add and prefix-sum operations with O(n) storage in the same model (its range sums use a difference of prefixes). This is why the dynamic workload motivates advanced study, not because prefix sums are inferior in all situations.

Core evidence: derive the prefix contract and test empty intervals and endpoints in Module 05. Advanced evidence: implement the dynamic alternative in Module 25, compare against a direct list model, and benchmark workloads with different update/query mixes. Persistent structures remain specialist unless selected. Do not master the same static lesson twice solely to increase a coverage percentage.

### 5.2 Worked boundary example: unweighted and weighted scheduling

Consider half-open intervals A=[0,2), B=[2,4), C=[0,4). Assign values A=1, B=1, C=10. Earliest-finish selection can take A and B, which is optimal for maximum interval count (2), but returns value 2 instead of the optimum 10. This is not a counterexample to the unweighted greedy algorithm; it is a counterexample to reusing its proof for a changed objective. The weighted formulation may be solved with a different recurrence in dynamic programming. Core learning requires recognizing that the contract changed. Study more complex variants at the depth assigned by their owner lessons.

## 6. Specialist route — apply DSA to a constrained workload

Modules 29–32 form the applied specialist category. Other modules contain S-coded variants, including sparse representations, trie variants, advanced range structures, network flow and matching, specialist DP optimizations, geometric algorithms, suffix structures and hardness/approximation topics. Relevant unselected techniques are worth D1 awareness; selected techniques require D3/D4 as appropriate. No specialist gate is a prerequisite for unrelated general core learning.

| Module | Workload and technique families | D1 understanding | Selected-depth evidence |
|---|---|---|---|
| 29 — Probabilistic, streaming and advanced structures | Bounded-memory statistics, membership and frequency summaries, sampling, hashing and stream expiry | Explain why an exact structure may grow with input, what a sketch estimates and what assumptions it makes | Compare exact counts with estimates; report error, memory, throughput, merge/expiry conditions and failure cases |
| 30 — Storage indexing and large-scale data algorithms | External sorting, indexes, joins, partitioning, aggregation, encodings and I/O | Explain why disk/block transfers and data distribution affect algorithm choice | Compare workload costs, including I/O, memory, skew, duplicate semantics, and read/write trade-offs |
| 31 — Similarity search, retrieval and AI algorithms | Exact/approximate nearest neighbors, sparse data, ranking, graph retrieval, decoding and sampling | Explain metric, retrieval objective, exact baseline and index trade-offs | Evaluate held-out queries, tie policy, recall, latency, memory and build cost; distinguish retrieval quality from model quality |
| 32 — AI agent scheduling and resource algorithms | DAGs, state machines, bounded queues, planning, rate limiting, cache, batching and metering | Explain dependencies, resource limits, fairness and objective | Compare policies on identical simulated workloads, test invariants and report latency, capacity, cost accounting and failure cases |

### 6.1 Specialist evidence is not always approximation

Some specialist algorithms are exact, some randomized, some approximate and some heuristics without an applicable guarantee. The label S does not tell you which. Before applying a method, specify its result contract: exact result, probability/error guarantee under stated assumptions, approximation ratio for a defined objective, or empirically evaluated heuristic. Never present a sampled accuracy number as a proof of a theoretical guarantee.

For example, in vector retrieval an exact reference ranking for a fixed metric can be compared with an approximate index. For k distinct exact neighbor IDs and k returned distinct IDs, recall@k is the number of shared IDs divided by k. If k=5 and the sets share four IDs, recall@5 is 0.8. Define deterministic handling of ties and an evaluation policy for insufficient candidates before measuring. Recall of exact neighbors is not the same as document relevance or generated-answer quality. Indexing may improve query speed while increasing build cost or memory; measure rather than assume. This belongs to Module 31, not the core gate.

### 6.2 Selecting an applied pathway

For AI-focused learning, the roadmap recommends awareness of the interfaces and limitations of 29–32. After core, consider 16,22,24 (relevant graph topics),26,27 (required math refresh), then 29,31,32. Include 30 for data or storage work and 23/25/28 when the selected problem needs them. These are selections subject to the actual dependency map, not mandatory blanket mastery or a guarantee of job readiness. Define your chosen project and depth in advance. If a selected project requires a specialist graph algorithm, prove the necessary graph prerequisites before starting it.

## 7. Governance and integration — required evidence, not more algorithms

Modules 00 and 33–38 are governance modules. Module 02 also includes G-coded lessons. For an interview-ready route complete the relevant gates, including role-specific preparation in 36, online and live assessments in 34–35, the practice workflow in 37 and integration in 38. For a purely engineering core route, independent assessments and project defense remain required; formal live interview readiness is a separate tested outcome. Module 00 begins the toolkit incrementally; it does not require advanced work before entry.

| Module | Purpose | Deliverable or evidence |
|---|---|---|
| 00 | Establish prerequisites and plan | Diagnostic results, track selection, evidence index and initial toolkit |
| 33 | Recognize and transfer patterns | Untagged reasoning, constraints, counterexamples and mixed tasks |
| 34 | Online assessment and implementation debugging | Independently completed timed assessment and failure review |
| 35 | Live coding and follow-up variants | Recorded defense, permitted-tool compliance and changed-constraint solution |
| 36 | Target role and company preparation | Dated role dossier and evidence of actual interview policy where available |
| 37 | Practice bank and retention | Unique problem records, attempt history, independent holdouts and spaced checks |
| 38 | Capstones and final readiness | Integrated toolkit, mixed unseen assessments, applied defense and handoff |

The planned practice bank contains slots, not verified solved questions. A completed reading or practice quota is not a substitute for the gates. Use [practice-bank-and-progress-tracker.md](practice-bank-and-progress-tracker.md) and [stage-completion-standard.md](stage-completion-standard.md) for the exact evidence workflow.

## 8. Complete module-level classification index

The following index preserves every module's exact directory name and base track. C/A/S/G columns count explicitly classified files inside SC directories in the roadmap; they are not counts of distinct algorithms, completed lessons or required projects. A base label applies to the module's overall emphasis; individual labels take precedence. Module numbering is not execution order.

| Module directory | Base | C | A | S | G |
|---|:---:|---:|---:|---:|---:|
| `00-Stage-3-Overview/` | G | 0 | 0 | 0 | 10 |
| `01-Complexity-and-Big-O/` | C | 15 | 1 | 0 | 0 |
| `02-Coding-Interview-Method-and-Correctness/` | C | 14 | 0 | 0 | 3 |
| `03-Python-Interview-Coding-Toolkit/` | C | 16 | 0 | 0 | 0 |
| `04-Arrays-Strings-and-Hashing/` | C | 17 | 2 | 0 | 0 |
| `05-Prefix-Suffix-and-Cumulative-Patterns/` | C | 9 | 1 | 0 | 0 |
| `06-Two-Pointers-and-Fast-Slow-Patterns/` | C | 9 | 1 | 0 | 0 |
| `07-Sliding-Window-and-Contiguous-Range-Patterns/` | C | 5 | 5 | 0 | 0 |
| `08-Binary-Search-and-Monotone-Feasibility/` | C | 9 | 4 | 0 | 0 |
| `09-Recursion-and-Divide-and-Conquer/` | C | 9 | 0 | 0 | 0 |
| `10-Sorting-Selection-and-Partitioning/` | C | 12 | 3 | 0 | 0 |
| `11-Linked-Lists-and-Pointer-Manipulation/` | C | 11 | 3 | 0 | 0 |
| `12-Stacks-Queues-Deques-and-Monotonic-Structures/` | C | 14 | 2 | 0 | 0 |
| `13-Matrices-Grids-and-Simulation/` | C | 8 | 0 | 1 | 0 |
| `14-Intervals-Sweep-Line-and-Ordered-Collections/` | C | 8 | 3 | 0 | 0 |
| `15-Trees-Binary-Search-Trees-and-Traversal-Patterns/` | C | 15 | 4 | 0 | 0 |
| `16-Tries-Prefix-Trees-and-Compressed-Tries/` | A | 0 | 3 | 3 | 0 |
| `17-Heaps-Priority-Queues-and-Data-Structure-Design/` | C | 11 | 9 | 0 | 0 |
| `18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/` | C | 20 | 0 | 0 | 0 |
| `19-Backtracking-and-Combinatorial-Search/` | C | 10 | 2 | 0 | 0 |
| `20-Greedy-Algorithms-and-Optimization/` | C | 11 | 1 | 0 | 0 |
| `21-Dynamic-Programming-Foundations-and-Core-Patterns/` | C | 20 | 2 | 0 | 0 |
| `22-Bit-Manipulation-and-Bitwise-Algorithms/` | A | 6 | 6 | 0 | 0 |
| `23-Advanced-Dynamic-Programming-and-State-Space-Optimization/` | A | 0 | 9 | 3 | 0 |
| `24-Advanced-Graph-Algorithms-and-Tree-Structures/` | A | 0 | 18 | 7 | 0 |
| `25-Range-Query-Data-Structures/` | A | 3 | 10 | 4 | 0 |
| `26-String-Algorithms-and-Text-Search/` | A | 0 | 6 | 8 | 0 |
| `27-Math-Number-Theory-Combinatorics-and-Geometry/` | A | 0 | 9 | 3 | 0 |
| `28-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms/` | A | 0 | 17 | 4 | 0 |
| `29-Probabilistic-Streaming-and-Advanced-Data-Structures/` | S | 0 | 0 | 15 | 0 |
| `30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/` | S | 0 | 0 | 13 | 0 |
| `31-Similarity-Search-Retrieval-and-AI-Algorithms/` | S | 0 | 0 | 17 | 0 |
| `32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/` | S | 0 | 0 | 11 | 0 |
| `33-Interview-Pattern-Recognition-and-Constraint-Driven-Selection/` | G | 0 | 0 | 0 | 15 |
| `34-Online-Assessments-and-Implementation-Debugging/` | G | 0 | 0 | 0 | 14 |
| `35-Live-Coding-Interviews-and-Follow-Up-Variations/` | G | 0 | 0 | 0 | 13 |
| `36-Company-and-Role-Specific-Interview-Preparation/` | G | 0 | 0 | 0 | 13 |
| `37-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems/` | G | 0 | 0 | 0 | 12 |
| `38-DSA-Capstones-and-Final-Interview-Readiness/` | G | 0 | 0 | 0 | 12 |
| **Total classified SC files** | — | **252** | **121** | **89** | **92** |

The total is 554 classified SC files across 39 modules. Three C-coded files in Module 25 revisit Module 05 ownership. Do not use the raw C-file total as a mastery denominator without specifying whether repeated skills are counted by file or by unique owner. The practice tracker must state its denominator and avoid double counting for capability coverage. Module project briefs, prompts, READMEs and other supporting documents are not included in this table.

### 8.1 Exceptions to module base classification

Use the following exact lesson filenames to prevent accidental over- or under-scoping. This is an exception index, not a replacement for the full curriculum map. Every item listed below has an explicit label differing from its module base. SC-level labels also never override explicit lesson labels. When a module is uniformly classified, no exception is listed.

#### Module 01 — `01-Complexity-and-Big-O/` (base C)

**A:** `16-computability-decidability-and-halting-problem-intuition.md`.

#### Module 02 — `02-Coding-Interview-Method-and-Correctness/` (base C)

**G:** `15-how-to-ask-for-and-use-interviewer-hints.md`, `16-partial-solutions-and-recovering-when-stuck.md`, `17-interview-readiness-rubric.md`.

#### Module 04 — `04-Arrays-Strings-and-Hashing/` (base C)

**A:** `14-cyclic-sort-style-index-placement.md`, `15-in-place-marking-and-missing-duplicate-values.md`.

#### Module 05 — `05-Prefix-Suffix-and-Cumulative-Patterns/` (base C)

**A:** `06-prefix-suffix-products-without-division.md`.

#### Module 06 — `06-Two-Pointers-and-Fast-Slow-Patterns/` (base C)

**A:** `04-three-sum-k-sum-and-duplicate-skipping.md`.

#### Module 07 — `07-Sliding-Window-and-Contiguous-Range-Patterns/` (base C)

**A:** `05-minimum-window-coverage-pattern.md`, `06-at-most-k-to-exactly-k-counting.md`, `08-advanced-two-pointers-and-sliding-window.md`, `09-negative-values-and-nonmonotone-window-counterexamples.md`, `10-monotonic-deque-window-preview-with-module-12.md`.

#### Module 08 — `08-Binary-Search-and-Monotone-Feasibility/` (base C)

**A:** `05-search-in-rotated-sorted-arrays-with-and-without-duplicates.md`, `06-peak-finding-and-mountain-array-search.md`, `07-search-in-sorted-matrices.md`, `12-integer-vs-real-valued-search-and-precision.md`.

#### Module 10 — `10-Sorting-Selection-and-Partitioning/` (base C)

**A:** `14-inversion-counting-with-merge-sort.md`, `09-counting-radix-and-bucket-sort.md`, `10-non-comparison-sorting-and-top-k-frequent-patterns.md`.

#### Module 11 — `11-Linked-Lists-and-Pointer-Manipulation/` (base C)

**A:** `05-reverse-sublist-and-k-group-reversal.md`, `12-copy-list-with-random-pointer.md`, `14-circular-linked-list-traversal-and-josephus-intuition.md`.

#### Module 12 — `12-Stacks-Queues-Deques-and-Monotonic-Structures/` (base C)

**A:** `07-expression-evaluation-infix-postfix-and-basic-parser.md`, `12-largest-rectangle-in-histogram-and-maximal-rectangle.md`.

#### Module 13 — `13-Matrices-Grids-and-Simulation/` (base C)

**S:** `09-sparse-matrix-coo-csr-csc-representation-intuition.md`.

#### Module 14 — `14-Intervals-Sweep-Line-and-Ordered-Collections/` (base C)

**A:** `08-coordinate-compression.md`, `09-ordered-maps-sets-multisets-and-rank-queries.md`, `10-python-bisect-costs-and-balanced-tree-alternatives.md`.

#### Module 15 — `15-Trees-Binary-Search-Trees-and-Traversal-Patterns/` (base C)

**A:** `10-tree-views-boundaries-and-vertical-order.md`, `11-binary-tree-views-and-tree-properties.md`, `18-balanced-trees-intuition.md`, `16-reconstructing-trees-from-traversal-sequences.md`.

#### Module 16 — `16-Tries-Prefix-Trees-and-Compressed-Tries/` (base A)

**S:** `04-trie-variants-wildcard-and-xor-tries.md`, `05-compressed-tries-radix-trees-and-memory-tradeoffs.md`, `06-trie-plus-backtracking-word-search.md`.

#### Module 17 — `17-Heaps-Priority-Queues-and-Data-Structure-Design/` (base C)

**A:** `10-priority-queue-design-tradeoffs.md`, `11-lazy-deletion-and-stale-heap-entries.md`, `12-tournament-trees-and-k-way-selection.md`, `13-indexed-priority-queues-and-decrease-key.md`, `16-lfu-cache-design.md`, `17-time-based-key-value-store-and-design-problems.md`, `18-randomized-set-o1-insert-delete-and-sample.md`, `19-design-streaming-median-and-frequency-trackers.md`, `20-design-rate-limiter-and-cache-followups.md`.

#### Module 19 — `19-Backtracking-and-Combinatorial-Search/` (base C)

**A:** `09-n-queens-and-constraint-propagation.md`, `10-sudoku-and-search-ordering.md`.

#### Module 20 — `20-Greedy-Algorithms-and-Optimization/` (base C)

**A:** `06-huffman-coding-and-greedy-construction.md`.

#### Module 21 — `21-Dynamic-Programming-Foundations-and-Core-Patterns/` (base C)

**A:** `16-lis-quadratic-dp-and-binary-search-optimization.md`, `20-palindrome-dp-and-minimum-cuts.md`.

#### Module 22 — `22-Bit-Manipulation-and-Bitwise-Algorithms/` (base A)

**C:** `01-binary-representation-and-bitwise-operators.md`, `02-bit-masks-and-bit-flags.md`, `03-setting-clearing-toggling-and-checking-bits.md`, `04-shifts-and-integer-bit-properties.md`, `11-python-unbounded-integers-and-fixed-width-masks.md`, `05-counting-set-bits-and-hamming-weight.md`.

#### Module 23 — `23-Advanced-Dynamic-Programming-and-State-Space-Optimization/` (base A)

**S:** `10-dp-with-monotonic-queue-and-binary-search.md`, `11-divide-and-conquer-dp-optimization-awareness.md`, `12-convex-hull-trick-awareness-and-preconditions.md`.

#### Module 24 — `24-Advanced-Graph-Algorithms-and-Tree-Structures/` (base A)

**S:** `16-hamiltonian-path-and-np-completeness-awareness.md`, `13-network-flow-and-max-flow-min-cut-introduction.md`, `14-bipartite-matching-introduction.md`, `15-hungarian-assignment-algorithm-intuition.md`, `24-max-flow-edmonds-karp-and-dinic-awareness.md`, `20-morris-traversal-and-constant-space-traversal.md`, `25-pagerank-and-iterative-graph-ranking.md`.

#### Module 25 — `25-Range-Query-Data-Structures/` (base A)

**C:** `01-range-query-problem-fundamentals.md`, `02-prefix-sums-for-range-queries.md`, `03-difference-arrays-and-range-updates.md`.

**S:** `13-sqrt-decomposition-and-mos-algorithm.md`, `14-interval-trees-and-merge-sort-trees.md`, `15-order-statistics-trees-and-dynamic-rank.md`, `16-persistent-segment-tree-awareness.md`.

#### Module 26 — `26-String-Algorithms-and-Text-Search/` (base A)

**S:** `12-string-periodicity-borders-and-repeated-patterns.md`, `11-rolling-hash-collision-verification-and-double-hashing.md`, `09-longest-common-prefix-and-string-dp-links.md`, `07-aho-corasick-multi-pattern-search.md`, `10-text-processing-for-logs-and-tokenization.md`, `14-automata-based-matching-and-tokenization-boundaries.md`, `08-suffix-arrays-and-suffix-trees-introduction.md`, `13-suffix-array-lcp-construction-awareness.md`.

#### Module 27 — `27-Math-Number-Theory-Combinatorics-and-Geometry/` (base A)

**S:** `10-basic-computational-geometry-and-line-sweep.md`, `11-convex-hull-and-closest-pair-introduction.md`, `12-orientation-cross-product-and-segment-intersection.md`.

#### Module 28 — `28-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms/` (base A)

**S:** `18-branch-and-bound-vs-backtracking.md`, `19-computationally-hard-problem-families-and-exact-solution-limitations.md`, `20-p-np-np-hard-np-complete-and-polynomial-time-reductions.md`, `21-approximation-algorithms-guarantees-and-heuristic-tradeoffs.md`.

### 8.2 Ownership and preview safeguards

- Module 05 owns core additive prefix/difference range skills; Module 25 revisits them and extends dynamic query work. The three C-coded files there do not create a second independent skill requirement.
- Module 16 basic prefix-search awareness is recommended, not mandatory core. XOR trie and trie/backtracking integration depend on 22 and 19 respectively.
- Module 22's six C-coded lessons are mandatory general core, although the module base is A. XOR single-number tricks and subset/submask enumeration retain A labels.
- Module 07 monotonic-deque preview is A and does not substitute for the owner instruction in 12. Module 14 greedy preview is C-coded but does not certify the full greedy proof in 20. Basic heap prerequisites from 17 precede the heapsort return pass in 10 and Dijkstra in 18.
- Preview labels, source classifications and study depth are different fields. Mark preview evidence as awareness until the owner gate establishes mastery. Do not reclassify a file based on its filename or perceived difficulty.

## 9. Decision framework: choose what to learn and when

Use this process at entry, when changing your role target, and before selecting a project.

```text
Identify exact lesson + owner
          |
          v
Read explicit track / depth / prerequisites
          |
          v
Prerequisite met? -- No --> Remediate owner skill; retest
          |
         Yes
          |
          v
C? ---- Yes --> Required core depth + applicable gate
          |
         No
          v
G? ---- Yes --> Produce applicable independent evidence
          |
         No
          v
A/S needed for selected route/project?
          |                         |
         Yes                        No
          |                         |
Set required D2/D3/D4         D1 if relevant, or defer
          |                         |
          +----------+--------------+
                     v
             Record actual status
```

Apply the roadmap's depth policy: selected specialist techniques need D3/D4; the D2 branch is for appropriate advanced proficiency, not specialist mastery. For awareness, explain at least one limitation and a case where the technique is inappropriate. For a chosen route, resolve the dependency chain first. Do not postpone a core weakness to pursue attractive specialist tools. A failed elective gate blocks that branch; it does not necessarily block unrelated core study.

### 9.1 Role-driven selection examples (not hiring claims)

| Target | Priority beyond the common core | Example of a learning objective |
|---|---|---|
| Software/backend | 16/24/25 as needed; 29/30/32 for relevant workloads | Defend ordered lookup, cache and queue choices |
| Data/distributed systems | 25/29/30 and relevant graph/scheduling methods | Compare join/partition algorithms, memory and I/O |
| DevOps/SRE/platform | 29/32 and relevant graph/queue methods | Bound work queues and analyze dependency/resource scheduling |
| ML/deep learning/MLOps | 29/31/32, 30 for data pipelines, 22 as required | Evaluate top-k retrieval, sparse layout or inference workload policies |
| GenAI/agents/AI infrastructure | 26/29/31/32 and selected 24/28 | Evaluate retrieval accuracy and bounded scheduling alternatives |
| Full-stack AI/solution architecture | 26/31/32 and selected 24/25/29/30 | Defend an algorithm choice in a measurable application scenario |

These are illustrative selections from the roadmap, not additional requirements for every role. Consult [role-wise-dsa-application-map.md](role-wise-dsa-application-map.md) for the complete 15-role mapping. Actual interview formats differ by employer, level, team and location; obtain official guidance and confirm permitted tools rather than inferring rounds or difficulty from this syllabus.

## 10. Engineering boundaries — what DSA does and does not certify

Algorithmic correctness in a teaching model is necessary for many engineering tasks, but it does not prove that the surrounding system is secure, concurrent, durable, scalable or economically viable. Start with a clear contract; then identify what is outside it.

| DSA skill or exercise | Valid stage-level evidence | Additional engineering outside the DSA stage |
|---|---|---|
| Hash table, cache and priority queue | Operation invariants, cost model, eviction and bounded capacity | Concurrency safety, distributed cache consistency, authorization and observability |
| Tree or storage index | Representation, lookup/update and I/O trade-offs in the stated model | Durable writes, recovery, transactions, replication and database operations |
| Data partition/merge or streaming sketch | Exact/approximate output and bounded memory, skew and error analysis | Distributed execution, event-time semantics in real platforms, data contracts and governance |
| Graph and DAG scheduler | Dependency validation, ordering, capacity and policy simulation | Worker failures, distributed state, cancellation, retries, idempotency and orchestration |
| Vector index and retrieval | Ranking contract, quality/latency/memory comparison | Embedding and model training, tenant isolation, retrieval evaluation and deployment |
| Beam search or decoding | Candidate selection under a defined scoring and stopping contract | Model architecture, numerical computation, inference kernels and serving systems |
| Algorithmic performance analysis | Reproducible runtime/memory experiment and theoretical bound | End-to-end profiling, capacity planning, SLOs, hardware and production cost analysis |

The preceding programming stage owns language fundamentals, typing, packaging, test architecture, security, concurrency and profiling foundations. Reuse those skills, do not re-teach the entire stage. Separate later disciplines own database theory, distributed consistency, DevOps/platform operations, ML mathematics, training, model evaluation, system design, AI governance and production infrastructure. DSA contributes to those disciplines without replacing them.

### 10.1 Scratch implementation versus library use

Implement structures from first principles when the goal is learning the representation and invariant. Prefer a validated standard library or maintained domain library when the goal is reliable engineering and the library satisfies the contract. Python's `collections.deque` supports efficient append/pop at both ends; `heapq` provides a min-heap interface; `bisect` finds insertion boundaries in sorted sequences, but inserting into a Python list is still linear in the worst case. Those tools are not universally interchangeable. Check the actual runtime version and workload. Do not assume Python's built-in operations have identical costs across all implementations, or that arbitrary-precision integer arithmetic is constant cost for unbounded operands.

## 11. A small classification laboratory (original exercises)

This is a governance exercise, not a full lesson or a substitute for module assessments. Attempt it independently before checking the review notes. No new compulsory algorithm implementations are imposed by this document.

| Task | What to decide |
|---|---|
| L1 | You know lists and dictionaries but cannot explain why a two-pointer elimination is valid. Can you skip to advanced DP? |
| L2 | You have passed Module 05 static range queries and want to build a point-update range engine. Which prior skill is reused and which new depth is needed? |
| L3 | Module 22 has base A. Which track governs a lesson explicitly marked C? |
| L4 | A specialist index returns 4 of 5 exact nearest-neighbor IDs. What can you claim, and what cannot you claim? |
| L5 | Your AI assistant generated a correct-looking solution which passes provided examples. You cannot solve an unseen variation without assistance. What is your maximum supported status? |
| L6 | You implement a single-process priority scheduler and measure task delay on synthetic input. Can you call it a production distributed scheduler? |
| L7 | A company advertises an AI engineering role. Can you infer that all advanced graph and specialist algorithms are mandatory in its interview? |
| L8 | You failed a specialist DP optimization that is not a prerequisite for the next core task. Must all learning stop? |

**Review notes:**

1. No: remediate the relevant core invariant and complete the dependency before advancing to dependent advanced work.
2. Reuse 05's prefix/difference skills; select the appropriate dynamic range topics in 25, with D2–D3 as planned and D3 to claim mastery. Compare with a list oracle and evaluate the update/query mix.
3. C governs the individual lesson. Module and SC base labels do not override it.
4. Recall@5 is 0.8 for that defined query and reference ranking. It does not establish overall index quality, relevance, generated-answer accuracy or production suitability.
5. At most guided work if you can explain, reproduce and test it with support; otherwise the corresponding lower evidence level. It is not D3. Record assistance and retest independently.
6. No. The experiment may support a workload-specific comparison, but distributed coordination, failures, persistence, security and operations remain unverified.
7. No. Collect dated official role-specific information and confirm interview format.
8. No. Remediate before dependent specialist work; unrelated core study can continue.

## 12. Recording coverage and handling failures

A useful learning record identifies the exact path, original track, required depth, actual depth, evidence, dependencies, attempt independence and next review. Keep the planned and achieved states separate. These are illustrative records, not actual learner results:

| Topic | Track | Target | Example actual evidence/status | Next action |
|---|:---:|---|---|---|
| M05 prefix sums | C | D3 | D2, guided implementation and basic tests | Independent unseen interval variant and proof |
| M22 bit masks | C | D3 | D0, not-started | Study prerequisites and owner lessons |
| M25 dynamic range tree | A | D3 if selected | D0, deferred | Select only after core range and tree prerequisites |
| M31 approximate retrieval | S | D1 awareness, D4 if selected for applied evaluation | D1, awareness-complete if explanation and limitation verified | If selected, exact baseline and measured evaluation |
| M35 live coding | G | Applicable independent mock gate | Not-started | Schedule fresh independent assessment |

Use the stage tracker states `not-started`, `guided`, `independent`, `tested`, `transferred`, `mastered`, with `blocked`, `deferred` and `remediation` when appropriate. `awareness-complete` records verified D1 only. Record unselected electives as deferred or awareness-complete as appropriate, never passed at mastery depth. Failed retention can regress status. For required core topics, deferral is not a core completion pass. Do not erase earlier attempts or conflate author-tested reference examples with learner evidence.

The detailed internal scoring threshold, essential correctness/testing/implementation criteria, fresh independent variant and delayed checks belong in the completion standard. A module or stage gate cannot pass on a high total if a critical failure remains. When blocked, identify the smallest counterexample, review the owner lesson, reimplement independently, add a regression and retest with fresh inputs. If a reference is unresolved, record a source blocker rather than inventing the expected result.

### 12.1 What you may claim after each route

- **Core DSA pass:** all required core skills and applicable independent assessment/project gates satisfied. It does not imply every A/S topic is mastered.
- **Selected advanced pass:** the named advanced topics satisfy their chosen depth and required gates; unselected topics are explicitly deferred or awareness-complete.
- **Selected specialist pass:** the named specialist techniques satisfy their depth, project constraints and applicable evaluation requirements. State actual evidence and production gaps.
- **Interview readiness:** the applicable governance gates and independent timed/follow-up assessments are passed under stated permissions. This is not a hiring guarantee.
- **Applied DSA readiness:** a relevant applied or applied-core project is defended with correctness, measurements, alternatives and limitations. This is not certification of complete production system architecture.

## 13. Before continuing

- [ ] I can distinguish C, A, S and G from physical category labels and problem difficulty.
- [ ] I can explain D0–D4 and what independent mastery requires.
- [ ] I understand the required core route, the six C-coded bitwise lessons, and Module 25's repeated core ownership.
- [ ] I understand that M16 awareness is recommended and specialist variants are not universal core requirements.
- [ ] I know how preview topics and lesson-level overrides affect my study plan.
- [ ] I can choose electives based on prerequisites and workload, and record their planned depth.
- [ ] I can distinguish guided practice, mastery, interview readiness and production readiness.
- [ ] I know how to record deferred or blocked topics without falsely claiming completion.

**Next document:** [curriculum-map.md](curriculum-map.md) — the complete mapped inventory and topic ownership. Continue with the prerequisite-aware learning sequence after reviewing the governance documents. Use [source-register.md](source-register.md) for technical sources and verification records when it is authored; do not assume all lesson-level claims have been verified from this policy alone.

The stage roadmap is a reviewed working edition. Existing lesson, project, template and assessment bodies were not supplied in the reference materials; applicable stricter criteria require inspection before final signoff. This policy preserves the proposed classifications and does not authorize a curriculum-wide freeze, a learner pass or a new mandatory route.
