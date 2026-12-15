# Learning Sequence and Prerequisite Map

**Parent discipline:** `02-Python Programming & DSA/`  
**Stage:** `02-Data Structures & Algorithms/`  
**Document:** `learning-sequence-and-prerequisite-map.md` — 05 of 09  
**Audience:** Beginner in DSA with prior Python and computational thinking exposure  
**Status:** Reviewed working edition; not frozen

## 1. Purpose and operating rules

This document tells you **what to learn next, why it must come next, what you need to know first and what evidence allows you to advance**. It translates the stage roadmap into an executable learning plan. The physical tree is an inventory, not a mandatory alphabetical or numerical study order. For example, Module 09 recursion comes before recursive tree traversal in 15 even though its category appears later than trees in the repository.

The plan assumes you have studied the preceding Python stage; it does not assume you have passed its skills independently. Start with the diagnostic and remediate gaps. All original filenames, module numbers, SC names and classifications remain unchanged. Pass aliases such as `10-basic` are local planning identifiers, not new files or directories. The sequence, cross-checks and practice tasks are internal curriculum design guidance, not universal university requirements or hiring standards.

| Companion document | Use it for |
|---|---|
| [README.md](README.md) | Entry, mathematics bridge, workflow and environment |
| [core-advanced-and-specialist-boundaries.md](core-advanced-and-specialist-boundaries.md) | C/A/S/G classifications, D0–D4, exceptions and track selection |
| [curriculum-map.md](curriculum-map.md) | Exact lessons, SCs, module goals, projects and tree |
| [interview-pattern-taxonomy.md](interview-pattern-taxonomy.md) | Recognizing patterns and invalid assumptions, correctness and costs |
| [practice-bank-and-progress-tracker.md](practice-bank-and-progress-tracker.md) | Attempts, retention, practice registry and holdouts |
| [role-wise-dsa-application-map.md](role-wise-dsa-application-map.md) | Role-aligned elective selection |
| [source-register.md](source-register.md) | Technical source/version verification |
| [stage-completion-standard.md](stage-completion-standard.md) | Formal gate criteria, retesting and handoff |

Some companion files are scheduled for later authoring. Relative links designate their planned repository paths, not proof that the files already exist. The map does not replace the actual lesson, project or assessment contracts. If supplied originals impose stricter requirements, reconcile them before signoff. Do not mark work completed based solely on document availability.

### 1.1 How to read a prerequisite

A prerequisite is a capability that the next lesson uses, not just a prior document to read. If you want to learn merge sort, you must be able to split a range, reason about termination of recursive calls and merge sorted inputs. Memorizing merge-sort code without these capabilities leaves you unable to adapt it.

- **Entry prerequisite:** enough prior evidence to start a pass. Not necessarily the entire prior module.
- **Owner prerequisite:** a technique must be learned and verified in its owning module before a dependent application is claimed as mastered.
- **Preview:** learn the vocabulary and one failure case (D1), then return after the owner instruction. A preview is not a substitute for mastery.
- **Conditional prerequisite:** required only by a selected advanced/specialist technique or project. Unselected topics remain deferred; their dependencies do not silently become universal requirements.
- **Recommended order:** a pedagogical ordering of independent topics; a learner may interleave them when all actual dependencies hold.
- **Completion prerequisite:** required artifacts, independent code, tests, proof, complexity analysis, transfer and retention for the specified route.

C = core; A = advanced; S = specialist; G = governance/integration. D0 = not studied; D1 = explain concept, contract and limitations; D2 = implement with reference support and tests; D3 = independent derivation, proof, tests and transfer; D4 = applied evaluation and architectural defense. Core generally targets D3, advanced D2–D3, selected specialist D3–D4 and nonselected specialist D1 only if awareness is chosen. Explicit depth overrides and previews take precedence; do not change the underlying track letter. Governance requires actual independent evidence rather than an arbitrary algorithm proficiency label. A completed pass in this map means the **required scope of that pass**, not every elective in the module.

### 1.2 Dependency graph intuition

```text
prerequisite --> dependent

Python diagnostic --> contracts and costs --> arrays and hashing
                                           |--> recursion --> sorting
                                           |--> stacks and queues --> graph traversal
                                           |--> binary search
```

A dependency edge points from a skill to a skill using it. A topological order is any ordering in which each prerequisite occurs before its dependent. Two independent skills need not have a single unique order. A directed cycle in strict prerequisites makes an ordering impossible; fix it by splitting the learning pass or correcting an incorrect dependency, not by marking everything done. The validation example later is a planning tool, not a demand to learn graph algorithms before starting DSA.

## 2. Entry readiness and just-in-time mathematics

Use the entry diagnostic from the README. No AI or solution assistance on the first pass; documentation may be used after the initial attempt and recorded. An upstream completion certificate is not evidence by itself.

| Stage 1 category | Reuse for DSA | Diagnostic / remediation |
|---|---|---|
| C01 programming and computational thinking (00–05) | contracts, state, invariants, data types, loops, functions, recursion, collections | Implement frequency counting, filter/group without mutation, recursive sum, and explain loop progress. Revisit 01–05 if blocked. |
| C02 practical Python and data processing (06,07,14,15,25) | validation, structured I/O, standard library, streaming and byte/text distinctions | Parse small synthetic CSV/JSONL, reject invalid records, use deque/Counter/heapq/bisect, distinguish bytes and text. Revisit 06/07/14/15 as needed; notebooks optional for plotting benchmarks. |
| C03 object-oriented and advanced Python (10–13) | node objects, identity, interface contracts, generators, data model and aliasing | Create nodes and traverse references, define equality/identity contract, type a function and stream records lazily. Revisit 10–13. |
| C04 software design, architecture and package engineering (08,16,22,23) | modules, testable APIs, packaging and code review | Refactor a script into pure functions and tests, run from a clean environment; review an unfamiliar diff. No publishing requirement for DSA. |
| C05 software quality/security/production (09,17,18,20) | automated tests, debugging, input boundaries, resource constraints, reproducibility | Produce tests that fail on an intentionally incorrect implementation; diagnose by trace; never expose secrets or use production data. |
| C06 concurrency, parallelism and performance (19,21) | profiling, concurrency boundaries, measurement | Measure a serial function, distinguish CPU vs I/O; do not require parallelism for algorithm exercises. Concurrency correctness belongs to upstream/downstream work. |
| C07 advanced Python language/runtime (24,26,27) | version selection and runtime/object overhead awareness | Print interpreter version, identify recursion/copying behavior and list memory versus abstract array. Metaprogramming is not an entry gate. |

### 2.1 Entry diagnostic (proposed, no AI, untimed first pass)

Use a blank editor, local Python and documentation only after initial attempt. (1) Write `frequency(xs)` and preserve the input; (2) reverse a list by two indices without `reverse`; (3) create a `Node` and walk a three-node chain; (4) compute a recursive sum using index, explain stack termination; (5) parse and validate records and write tests for empty and duplicate input; (6) estimate growth for one loop, two nested loops and repeated halving; (7) trace a program with aliasing; (8) explain a precondition and prove a simple loop invariant; (9) verify binary search's sortedness prerequisite after reading the contract; (10) construct a counterexample to a claimed universal rule. A proposed entry gate is at least 8/10 satisfactory, with 1, 2, 5, 6 and 8 mandatory and no uncorrected conceptual blocker. Retest failed skills using a new variant. If recursion/node skills are weak, permit initial sequence practice but block dependent tree/recursion modules until remediated. Do not assume advanced proof fluency: learn it in 02.

### 2.2 Discrete mathematics bridge (before and alongside 01, 02, 09, 22, 27)

| Foundation | Learn through a small exercise | Readiness evidence |
|---|---|---|
| Logic, quantifiers, implication, negation | Negate “all elements are positive”: at least one element is nonpositive. Distinguish necessary from sufficient. | Construct one counterexample to a universal claim. |
| Sets, maps, relations, functions | Draw union, intersection, equality and a directed relation on three elements. | Model graph edges and frequency keys. |
| Integer algebra, floors, logs, powers | 32 halves to 1 in 5 steps; explain log base and ceilings. | Count iterations without running code. |
| Summations, growth, induction | 1+…+n=n(n+1)/2; add n+1 to prove by induction. | Derive nested dependent-loop bound. |
| Proof by contradiction and invariants | Prove no smaller solution exists by contradiction; show loop initialization, maintenance, termination. | Write a precise precondition/postcondition and invariant. |
| Recurrence relations | T(n)=2T(n/2)+n; level cost n, log2 n levels, hence Θ(n log n), power-of-two n, constant leaf work. | Derive depth and total cost separately. |
| Counting, permutations, combinations | 4 choose 2 = 4×3/2 = 6; subsets of n elements count 2^n. | Distinguish output count from per-output work. |
| Discrete probability and expectation | Fair six-sided die expectation 3.5; expected collision counts versus worst-case. | Explain why average/expected requires a probability model. |
| Modular arithmetic and bits | 17 mod 5=2; congruent prefixes imply divisible difference; 13=1101₂. | Derive bitmask representation, handle signed width. |
| Graph basics | Draw DAG A→B, A→C, B→D, C→D; find valid orders. | Distinguish path, cycle, connectivity and edge weight. |
| Vectors and geometry (later) | Dot product (1,2)·(3,4)=11; squared L2 distance 8; cross-product sign. | Define dimensions, zero-norm policy and numeric precision before 31/27. |

### 2.3 Schedule mathematics when it becomes useful

| Before or alongside | Skill to refresh | Observable check |
|---|---|---|
| 01–03 | Logs, summations, predicates, induction and cost models | Count triangular loops; show initialization, preservation, termination |
| 05, 08 | Modular equivalence, half-open boundaries, monotone predicates | Derive a prefix difference; find first true in a small range |
| 09, 10, 12 | Recurrences, induction and amortized reasoning | Draw a recursion tree; bound total work across push/pop operations |
| 18, 19, 20, 21 | Relations/graphs, counting, exchange and recurrence proofs | Draw a DAG, trace a search tree, reject an invalid greedy step and justify a DP state |
| 22, 23, 25, 27, 28 | Signed integer semantics, sets and masks, identities/associativity, counting, number theory | Enumerate masks, distinguish numeric width from Python integer size, derive a range combination law |
| 29 | Probability models, expectation, sampling assumptions | Compute an expectation; explain exact versus probabilistic guarantees |
| 31 | Vectors, metric/distance, dimension and zero norm, numerical tolerance | Compute dot product and squared L2; define an exact-neighbor oracle and tie policy |
| 32 | DAGs, state transitions, interval/rate math, resource budgets | Hand-schedule a DAG with two workers; distinguish queue wait from execution time |

Do not postpone all DSA until you finish advanced mathematics. Conversely, do not bypass mathematics where a proof or metric relies on it. If recursion or node identity is weak but the other entry conditions pass, initial sequence practice may continue; block the dependent recursive/linked/tree passes until the specific gap is fixed. The full entry diagnostic must meet the README rule (at least 8/10 with tasks 1, 2, 5, 6 and 8 mandatory and no unresolved conceptual blocker). Retest on a fresh variant.

## 3. The seven milestones (P0–P6)

Use these checkpoints to plan study, not to impose fixed durations. P0–P3 establish the core; P4–P5 extend selected depth, and P6 integrates assessment and projects. Practice, role planning and formative mocks start earlier than their final modules. P4/P5 are optional for general core except the C-coded exceptions already covered by the core route. E0–E8 are gate identifiers, not milestone names.

| Milestone | Recommended execution | Gate and parallelism |
|---|---|---|
| P0 foundation | Stage 1 diagnostic → 00 → math bridge → 01 → 02 → 03 | Contracts, proof and cost basics; 02/03 may alternate after 01. |
| P1 linear data | 04 → 05 → 08 basic; 09 recursion; 10 basic sorting (elementary/merge/quick); 12 basic stack/queue | 05,08 and 09/12 can proceed on separate days after prerequisites; sorting prepares 06/14. |
| P2 sequences and structures | 06 → 07 → 13; 11 after 06/09; 15 after 11/12/09; 17 heap fundamentals after 11/12; 10 finish heapsort; 14 after sorting and heap basics | Revisit 07 monotonic deque after 12 advanced; then finish 08 answer search. Reuse linked identity for 11 and 17. |
| P3 graph/paradigm core | 18 after 12,13,15,17 basics; 19 after 09,13; 20 after 14,17; 21 after 09,08,13,19,20 | 18 and 19 can be studied in parallel; greedy and DP proofs must be compared. Finish core portions of 17/12. |
| P4 advanced foundations | 16 basic after 15; XOR after 22; trie backtracking after 19; 22 → 27 math; 24 after 18/20; 25 after 05/15/22; 26 after 04/15/16/21; 23 after 21/18/22/12; 28 after selected prerequisites | Electives depend on role; 23/24/25/26 can be parallel tracks, but never substitute previews for completion. |
| P5 applied | 29 → 30 and/or 31 and/or 32 after applicable prerequisites in map | AI-focused: 29 basic probability/sketch → 31 retrieval → 32 scheduling; 30 for data/storage roles. Advanced topics used by a selected specialist project become mandatory for that project. |
| P6 integration | 33 after core patterns; 34 → 35 → 36 (role-specific preparation starts at P0); 37 ongoing from P1; 38 after core/integration gates and selected electives | 02 mocks early, 37 log from first attempt, 33 untagged mixed drills at each milestone; final 38 independent, no assistance. |

**Clarifications for execution:** After 01, selected 02 and 03 lessons may alternate, but the formal 03 pass requires the 02 core reasoning gate. E3 includes the required C-coded lessons in 22; if you study them during P4, E3 remains open until they pass. Core greedy proof occurs in 20, so 14's preview must not require 20 as an entry condition. Core monotonic-structure work in 12 is not optional merely because it is a return pass. The first pass in 10 does not require a heap, but the heapsort return does. P5's suggested 29 → 31 → 32 AI-focused order is a pathway suggestion, not a requirement that every scheduling technique depends on retrieval. The optional advanced structured-search, trie, string or graph variants are not forced into core by these arrows.

### 3.1 What to accomplish at each milestone

| Milestone | Begin when | Demonstrate before advancing | Gate connection |
|---|---|---|---|
| P0 | Diagnostic prerequisites checked | Contract, baseline, proof, time/space bounds, local harness; start toolkit | E0 then E1 |
| P1 | P0 foundations available | Independent scan/hash, cumulative query, binary boundary, recursion, basic sort/stack/queue; tests against oracle | E2 in progress |
| P2 | Required P1 passes passed | Pointers, windows, matrix, linked nodes, tree, heap, intervals and remaining core sort/search; correct ties and mutation behavior | E2 |
| P3 | Required P2 capabilities available | Graph search and path conditions, combinatorial search, greedy correctness, DP, bit masks; mixed transfer | E3 |
| P4 | Core prerequisites for the selected technique | Derive selected methods, state assumptions, compare against baseline and demonstrate transfer | E4 selected depth |
| P5 | Applicable P4 and core prerequisites | Bounded-memory or storage/retrieval/resource workload with reproducible measurements, limitations and exact oracle where appropriate | E4; feeds E7 |
| P6 | Core and selected branch requirements for final gates | Independent assessments, integrated toolkit, technical defense, retained evidence | E5–E8 |

A stage-level interview-ready claim needs the appropriate 33–38 gates and final assessments. Engineering-core learning may continue without a particular employer dossier, but independent assessment and project defense are still necessary; report the exact route rather than equating it to interview readiness.

## 4. Complete module prerequisite register

The following table preserves the roadmap's original 39 module-level dependencies. These are coarse-grained anchors, not a command to complete all elective topics inside each prerequisite module. Use the pass graph in Section 5 to resolve partial dependencies. `10-basic`, `12-basic`, `17-basic` in this table refer to the original roadmap's basic-skill requirements; `17-heap` in the pass graph is the local alias for `17-basic`. D1 awareness alone never satisfies a D3 owner dependency.

| Module ID and exact directory | Base track | Roadmap entry dependencies |
|---|:---:|---|
| 00 — `00-Stage-3-Overview/` | G | — |
| 01 — `01-Complexity-and-Big-O/` | C | 00 |
| 02 — `02-Coding-Interview-Method-and-Correctness/` | C | 01 |
| 03 — `03-Python-Interview-Coding-Toolkit/` | C | 01 02 |
| 04 — `04-Arrays-Strings-and-Hashing/` | C | 03 |
| 05 — `05-Prefix-Suffix-and-Cumulative-Patterns/` | C | 04 |
| 06 — `06-Two-Pointers-and-Fast-Slow-Patterns/` | C | 04 10-basic |
| 07 — `07-Sliding-Window-and-Contiguous-Range-Patterns/` | C | 05 06 12-basic |
| 08 — `08-Binary-Search-and-Monotone-Feasibility/` | C | 04 01 |
| 09 — `09-Recursion-and-Divide-and-Conquer/` | C | 02 03 |
| 10 — `10-Sorting-Selection-and-Partitioning/` | C | 04 09 17-basic |
| 11 — `11-Linked-Lists-and-Pointer-Manipulation/` | C | 04 06 09 |
| 12 — `12-Stacks-Queues-Deques-and-Monotonic-Structures/` | C | 03 04 |
| 13 — `13-Matrices-Grids-and-Simulation/` | C | 04 05 |
| 14 — `14-Intervals-Sweep-Line-and-Ordered-Collections/` | C | 05 10 17-basic |
| 15 — `15-Trees-Binary-Search-Trees-and-Traversal-Patterns/` | C | 09 11 12 |
| 16 — `16-Tries-Prefix-Trees-and-Compressed-Tries/` | A | 04 15 |
| 17 — `17-Heaps-Priority-Queues-and-Data-Structure-Design/` | C | 03 04 11 12 |
| 18 — `18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/` | C | 12 13 15 17-basic |
| 19 — `19-Backtracking-and-Combinatorial-Search/` | C | 09 13 |
| 20 — `20-Greedy-Algorithms-and-Optimization/` | C | 02 10 14 17 |
| 21 — `21-Dynamic-Programming-Foundations-and-Core-Patterns/` | C | 09 08 13 19 20 |
| 22 — `22-Bit-Manipulation-and-Bitwise-Algorithms/` | A | 03 04 |
| 23 — `23-Advanced-Dynamic-Programming-and-State-Space-Optimization/` | A | 21 18 22 15 12 |
| 24 — `24-Advanced-Graph-Algorithms-and-Tree-Structures/` | A | 18 15 17 20 |
| 25 — `25-Range-Query-Data-Structures/` | A | 05 08 15 22 |
| 26 — `26-String-Algorithms-and-Text-Search/` | A | 04 05 15 16 21 |
| 27 — `27-Math-Number-Theory-Combinatorics-and-Geometry/` | A | 01 02 22 |
| 28 — `28-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms/` | A | 19 20 21 23 24 25 26 |
| 29 — `29-Probabilistic-Streaming-and-Advanced-Data-Structures/` | S | 04 05 12 17 22 27 |
| 30 — `30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/` | S | 04 10 14 17 25 |
| 31 — `31-Similarity-Search-Retrieval-and-AI-Algorithms/` | S | 04 15 16 17 18 24 26 29 |
| 32 — `32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/` | S | 12 14 17 18 20 21 29 |
| 33 — `33-Interview-Pattern-Recognition-and-Constraint-Driven-Selection/` | G | 04 05 06 07 08 10 11 12 15 17 18 19 20 21 |
| 34 — `34-Online-Assessments-and-Implementation-Debugging/` | G | 02 03 33 |
| 35 — `35-Live-Coding-Interviews-and-Follow-Up-Variations/` | G | 02 33 34 |
| 36 — `36-Company-and-Role-Specific-Interview-Preparation/` | G | 00 33 35 |
| 37 — `37-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems/` | G | 00; ongoing from 04 |
| 38 — `38-DSA-Capstones-and-Final-Interview-Readiness/` | G | core gates 33–37; selected electives |

## 5. Executable pass-level dependency plan

The table below is one valid linear execution plan for the complete route. Read top to bottom or select a ready independent pass. The listed predecessors are a conservative **planning graph**, not all mathematical necessities. In the core route skip P4/P5 except a selected preview; the remaining graph is closed under its predecessors. For a selected elective, use the relevant prerequisite slice in the full graph, as explained in Section 8, rather than treating every advanced pass as mandatory. `38` requires selected E4 work separately when applicable. Retention, review, remediation and preview-return loops are workflow feedback, not circular entry dependencies.

| Pass alias | Milestone | Predecessor passes | Scope and exit evidence |
|---|---|---|---|
| `entry` | P0 | — | Upstream diagnostic, remediation, environment and evidence ledger; do not require advanced DSA. |
| `00-start` | P0 | `entry` | Stage plan, track selection and initial toolkit shell; initial role dossier only. |
| `math-basic` | P0 | `00-start` | Logic, sets, growth, induction and contracts; just-in-time math continues later. |
| `01` | P0 | `math-basic` | Core complexity, case and cost models; computability elective deferred. |
| `02` | P0 | `01` | Core problem framing, baseline, proofs, debugging; start formative mocks. |
| `03` | P0 | `01`, `02` | Core Python toolkit and reproducible harness. |
| `04` | P1 | `03` | Core arrays, strings, hashing, scan and partition; semantic prerequisites. |
| `05` | P1 | `04` | Core prefix/suffix and difference methods; small signed and XOR examples. |
| `08-basic` | P1 | `04`, `01` | Binary search boundaries, invariants and duplicate/insertion semantics. |
| `09` | P1 | `02`, `03` | Core recursive reasoning and divide-and-conquer; recursive stack prerequisites. |
| `10-basic` | P1 | `04`, `09` | Elementary and merge/quick sorting, selection, sort-and-scan; no heapsort yet. |
| `12-basic` | P1 | `03`, `04` | Stacks, queues, deque, ring and delimiter basics; no monotonic deque yet. |
| `37-start` | P1 | `00-start`, `04` | Start attempt ledger and spaced reviews; repeat continuously. |
| `06` | P2 | `04`, `10-basic` | Core pointer movement, merge, partition, deterministic successor; abstract successor before linked-node applications. |
| `07-core` | P2 | `05`, `06`, `12-basic` | Core fixed/variable windows and frequency; test nonmonotone assumptions. |
| `13` | P2 | `04`, `05` | Core grid, prefix regions and simulation; sparse formats elective. |
| `11` | P2 | `04`, `06`, `09` | Core linked-node operations and identity; return to owner cycle proofs. |
| `15` | P2 | `09`, `11`, `12-basic` | Core tree traversals and BST; no advanced balancing prerequisite. |
| `17-heap` | P2 | `03`, `04`, `11`, `12-basic` | Heap invariant, heapify, heapq, top-k and stream merge foundations. |
| `10-return` | P2 | `10-basic`, `17-heap` | Complete core heapsort and selection comparisons, verify sort contracts. |
| `14-core` | P2 | `05`, `10-return`, `17-heap` | Interval semantics, merge, event sweep, rooms; greedy preview only. |
| `12-return` | P2 | `12-basic`, `07-core` | Complete core monotonic stacks and queues, expiry, dominance and amortization. |
| `07-return` | P2 | `07-core`, `12-return` | Connect window extrema to owner module; advanced preview optional, not a second mastery gate. |
| `08-answer` | P2 | `08-basic`, `07-core` | Complete core answer search, monotone predicates and boundary checks; 07 is a study-order choice, not mathematical necessity. |
| `18` | P3 | `12-return`, `13`, `15`, `17-heap` | Core BFS/DFS, DAG, DSU, shortest paths on appropriate domains. |
| `19` | P3 | `09`, `13` | Core backtracking and pruning proof. |
| `17-return` | P3 | `17-heap`, `11`, `12-return` | Remaining required heap, scheduling, composite structures and LRU core work. |
| `20` | P3 | `02`, `10-return`, `14-core`, `17-return` | Core greedy choices and exchange proof; revisit interval preview after proof. |
| `21` | P3 | `09`, `08-answer`, `13`, `19`, `20` | Core DP state, order, reconstruction and complexity. |
| `22-core` | P3 | `03`, `04` | Six C-coded bitwise lessons; included by E3 (can be done during P4 if E3 stays open). |
| `16-basic` | P4 | `04`, `15` | Selected trie foundations, or optional D1 prefix awareness. |
| `22-advanced` | P4 | `22-core` | Selected XOR, subset, bitset and submask topics; not required core. |
| `27` | P4 | `01`, `02`, `22-core` | Selected arithmetic, combinatorics, probability and geometry as needed. |
| `24` | P4 | `18`, `15`, `17-return`, `20` | Selected advanced graph and tree topics; flow/matching variants specialist. |
| `25` | P4 | `05`, `08-answer`, `15`, `22-core` | Selected dynamic range structures; reuse core static/difference work from 05. |
| `26` | P4 | `04`, `05`, `15`, `16-basic`, `21` | Selected string matching, hashing, automata and suffix topics at specified depth. |
| `23` | P4 | `21`, `18`, `22-advanced`, `15`, `12-return` | Selected advanced DP, including prerequisite bitmask work where applicable. |
| `16-variants` | P4 | `16-basic`, `19`, `22-advanced` | Selected trie variants, XOR and trie-guided backtracking; only relevant variant prerequisites required. |
| `28` | P4 | `19`, `20`, `21`, `23`, `24`, `25`, `26` | Selected hybrid techniques; depends on corresponding constituent techniques, not every elective. |
| `29` | P5 | `04`, `05`, `12-return`, `17-return`, `22-core`, `27` | Selected bounded-memory/probability structures; choose relevant math and bitmap prerequisites. |
| `30` | P5 | `04`, `10-return`, `14-core`, `17-return`, `25`, `29` | Selected external memory, indexing, joins and encoding; 29-first is recommended study order. |
| `31` | P5 | `04`, `15`, `16-basic`, `17-return`, `18`, `24`, `26`, `29` | Selected similarity, retrieval, text and ranking; exact baseline before ANN. |
| `32` | P5 | `12-return`, `14-core`, `17-return`, `18`, `20`, `21`, `29` | Selected workflow, scheduling, resource algorithms and metering; 31 is not a universal prerequisite. |
| `33` | P6 | `04`, `05`, `06`, `07-return`, `08-answer`, `10-return`, `11`, `12-return`, `15`, `17-return`, `18`, `19`, `20`, `21`, `22-core` | Formal mixed-pattern gate; formative untagged drills begin earlier. |
| `34` | P6 | `02`, `03`, `33` | Formal online assessment and implementation debugging. |
| `35` | P6 | `02`, `33`, `34` | Formal live coding and changed constraints. |
| `36` | P6 | `00-start`, `33`, `35` | Final role dossier for chosen role; initial role selection in P0. |
| `37-close` | P6 | `37-start`, `33`, `34`, `35` | Consolidate required practice and retention evidence; not a one-off problem quota. |
| `38` | P6 | `33`, `34`, `35`, `36`, `37-close` | Capstone and final gates; also require selected electives before the final defense. |

### 5.1 Resolve partial dependencies without circular gates

| Dependency | Early pass | Return pass and mastery evidence |
|---|---|---|
| 09 → 10 → 06/11 → 17 → 10 | Recursion and basic sorting; then two pointers and linked operations; heap basics after linked/queue skills | Return to 10 for heapsort; verify sorted permutation and heap invariant. 06 does not wait for heapsort. |
| 12 → 07 → 12 → 07 | Basic stack/queue/deque; fixed/variable windows | Finish monotonic structures in 12 after windows; return to 07 for selected preview/integration. Compare window maxima with a brute-force oracle. |
| 08 → 21 | Binary boundaries first; then answer search with monotone feasibility | 21 uses prior search knowledge for selected optimizations; basic DP does not intrinsically require all binary-search variants. |
| 14 → 20 → 14 review | Interval endpoints, sort and sweep, D1 greedy preview | After 20, explain the exchange argument for unweighted interval selection; do not reinterpret weighted scheduling as the same proof. |
| 16 → 19/22 → 16 variants | Basic trie terminal markers and prefix count | XOR trie after bitwise operations; trie-guided search after backtracking. Basic autocomplete does not wait for both variants. |
| 17 → 18 | Heap operations and priority ties | Weighted shortest paths use appropriate priority handling; Dijkstra needs nonnegative weights. Do not require LFU or rate-limiter mastery first. |
| 05 → 25 | Static prefixes and offline difference updates | Dynamic range structures use the 05 foundations; do not repeat the three C-coded files as separate core obligations. |
| 00 → 38 | Start toolkit scaffold and use simple search/sort baselines | Grow toolkit during stage; capstone is completion evidence, not entry prerequisite. |
| 33, 36, 37 early → formal gates | Early untagged practice, role planning and retention ledger | Formal mixed pattern gate, role dossier and retained evidence come after prerequisites. |

### 5.2 Preview and classification safeguards

- Module 22 is advanced as a whole, but its six C-coded lessons are core. Study signed integer semantics and fixed-width masks before counting bits or applying bit tricks.
- Module 25's three C-coded range lessons reuse the competence of 05. They remain C-coded in inventory, but the core route can demonstrate the skill in 05 and defer dynamic range work.
- Module 16 prefix awareness is recommended but not mandatory. Modules 29–32 are specialist. Elective dependencies apply to the selected workload, not to unrelated learners.
- Module 21's C-coded impossible-state/overflow file is explicitly marked D1 awareness unless selected in the roadmap. Respect the marker, while still requiring correct impossible-state semantics in independently solved DP problems.
- C-coded preview in 14 must be understood at D1 initially; complete its owner proof in 20. Module 07's monotonic-deque preview is A-coded and never replaces the required core monotonic-deque work in 12.
- A/S-coded material encountered while reading a core SC is not automatically mandatory. Selected project-specific techniques are mandatory for that project's acceptance, not for every core learner.

## 6. Module-by-module execution and capability checkpoints

The following 39 checkpoints are proposed readiness tasks and explanations, aligned to the roadmap and prior documents. They are not completed learner assessments. For modules studied in passes, check only the applicable scope on each visit; close the core module only when all its mandatory passes are verified.

| Module | Why its prerequisites matter | Independent readiness check / exit evidence |
|---|---|---|
| 00 | Establish baseline and learning contract before choosing depth. | Start evidence ledger, record entry test and choose route; create minimal toolkit scaffold, not final toolkit. |
| 01 | Use Python control flow and basic math to count operations before optimizing. | Derive linear, triangular and halving counts; distinguish amortized, expected and worst-case; benchmark one bounded operation. |
| 02 | Cost vocabulary and logical reasoning enable valid optimization. | Write contract, correct baseline, invariant and edge tests; solve a fresh variation without help. |
| 03 | Contracts and cost models clarify library choice and mutation. | Build a local harness, demonstrate deque and heap priority ties, bisect boundaries and aliasing. |
| 04 | Collection semantics, equality/hashability and cost explain lookup patterns. | Compare pair existence and frequency against simple oracle; demonstrate stable compaction. |
| 05 | Sequence and hash semantics enable cumulative state and earlier-prefix counting. | Count signed subarrays with a target; verify half-open endpoints and difference restoration. |
| 06 | Sortedness and partition assumptions justify pointer elimination. | Trace sorted pair search and merge; reject same rule on unsorted input; explain deterministic cycle traversal. |
| 07 | Two pointers, prefix and deque basics support incrementally maintained windows. | Compare fixed and variable window to all windows; construct signed counterexample; return for extrema connection. |
| 08 | Ordered domains and complexity enable search space elimination. | Find first true, all-false sentinel and duplicate lower bound; prove monotonicity for answer search. |
| 09 | Call contracts and proof reasoning permit decreasing recursive calls. | Trace recursive sum, derive recurrence and stack cost; implement iterative equivalent where applicable. |
| 10 | Array operations and recursion enable merge/partition; heap later enables heapsort. | Sort duplicates with stability policy; compare kth with sorted oracle; finish heapsort after 17-heap. |
| 11 | Pointer movement, identity and recursion enable safe rewiring. | Reverse chain, verify no lost nodes, detect shared identity and cycle; test empty/singleton. |
| 12 | Collection and cost models enable abstract queue/stack operations; windows motivate deque expiry. | Model operation traces with deque; verify monotonic extrema against exhaustive small inputs. |
| 13 | Indexing and cumulative ranges enable 2D traversal and aggregation. | Compare region sum with nested loops; test thin/empty grids and synchronous versus in-place updates. |
| 14 | Sorting and endpoints enable sweep; heaps support resource reuse. | Test half-open touching intervals; compare peak overlap to simple timeline; preview greedy proof. |
| 15 | Recursion, nodes and stack/queue operations enable tree traversal and BST updates. | Compare DFS/BFS traversals, validate BST global bounds and serialize/deserialize, including skew. |
| 16 | Strings and tree representation enable prefix branches. | For selected route, compare prefix results and deletion to scan; verify shared prefixes, then select variants. |
| 17 | Collections, linked identity and queues enable heap and composite data structures. | Check heap parent-child invariant, top-k and median against sorted prefixes; verify LRU map/list consistency. |
| 18 | Queues, grids, trees and heaps enable graph frontier and weighted search. | Compare BFS/DFS reachability, validate topological order, DSU operations and nonnegative shortest paths. |
| 19 | Recursive state and grid boundaries enable exhaustive choices with sound pruning. | Enumerate small solutions, prove no branch lost, restore state and compare with exhaustive enumeration. |
| 20 | Sorting, intervals, priority and correctness reasoning justify safe local choices. | Prove earliest finish selection and reject greedy coin example; compare small optimization with exhaustive search. |
| 21 | Recursion, state and earlier optimization paradigms prepare DP decomposition. | Define states, bases, recurrence, evaluation order; compare 0/1 knapsack to exhaustive subsets and reconstruct. |
| 22 | Python integer semantics and representations prevent fixed-width confusion. | Explain shifts and masks; test zero, signed width and set-bit count; selected subsets/submasks later. |
| 23 | Core DP, graph/tree, bit masks and deques enable specialized state and transition design. | For chosen recurrence, compare optimized and unoptimized states on small inputs and prove optimization assumptions. |
| 24 | Core graph, heap, tree and greedy methods underlie advanced paths and connectivity. | For selected technique, compare small exact oracle or certificate; state weight, direction and tree assumptions. |
| 25 | Prefix aggregation, binary search, trees and bits enable dynamic range operations. | Compare dynamic sums with list oracle; verify half-open endpoints, identity and lazy composition when selected. |
| 26 | String semantics, prefixes, trie and DP support matching/automata techniques. | Compare exact matching with naive scan including overlaps and empty-pattern policy; verify hash candidates exactly. |
| 27 | Logic, cost and integer semantics enable mathematical algorithms. | Derive GCD or counting method with domain; for selected geometry verify degenerate predicates. |
| 28 | Constituent algorithms and their invariants must precede composition. | Prove solution correspondence and evaluate hybrid against a small exact baseline; document conversion costs. |
| 29 | Hashing, heap, streaming and probability support bounded-memory approximations. | Compare selected sketch/filter against exact counts, report parameters, error and memory; no exact-dedup claim from Bloom positives. |
| 30 | Sorting, heaps, range queries and memory models enable external algorithms. | Measure selected merge/index/join workload with bounded buffers, duplicates and I/O model; compare reference output. |
| 31 | Metric math, trees, heaps, graphs and string/sketch tools enable retrieval. | Establish exact ground truth, tie policy and metric; measure selected ANN or sparse/hybrid retrieval using recall/latency/memory. |
| 32 | DAGs, queues, intervals, greedy and DP enable resource-constrained scheduling. | Simulate ready tasks under limits, reject cycles, validate accounting and compare queue delays and throughput. |
| 33 | Core patterns give a basis for untagged pattern selection. | Solve unseen mixed tasks; justify and reject alternative patterns under changed constraints. |
| 34 | Problem-solving and Python harness skills support timed assessment. | Run independent online-style set, record real failures, permissions and retest. |
| 35 | Pattern and assessment evidence support live communication. | Defend correctness, cost and changed requirement in a fresh no-hints mock. |
| 36 | Core proof and interview evidence support role-specific selection. | Create role dossier with verified policy where available, target skills and project/assessment gaps. |
| 37 | Practice begins when there is a first learned technique to retrieve. | Maintain unique problem IDs, attempt history, assistance, regression and delayed transfer records. |
| 38 | Core, governance and chosen electives enable integrated validation. | Deliver toolkit, independent assessments, project defense, retention and explicit deferred branches. |

## 7. SC-level and topic-level execution map

This compact map covers all 163 SC directories and their 554 classified files without duplicating the complete lesson inventory from [curriculum-map.md](curriculum-map.md). Each row gives the exact SC name, roadmap SC classification, count of files by individual classification and focused learning guidance. Within an SC follow semantic order: foundations → contracts → operations → proof/invariants → examples → tests → independent applications → limitations. Some SCs mix tracks; the row's counts, not its base label, show that. Use Section 7.2 for exceptions to the default sequence. A row containing G or S is not a mandatory algorithm mastery requirement merely because it is listed here.

### 7.1 Complete SC routing index

#### Module 00 — `00-Stage-3-Overview/`

[Module README](C01-Algorithmic%20Foundations%20and%20Problem-Solving/00-Stage-3-Overview/README.md) · `C01-Algorithmic Foundations and Problem-Solving/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Learning-Prerequisites-and-Progress/` | G | 0/0/0/5 | Run the diagnostic, choose track and create milestone/evidence plan before starting. |
| `SC02-Topic-Patterns-Practice-and-Role-References/` | G | 0/0/0/5 | Build a cross-index of topic, pattern, practice and role references; check links against root policies. |

#### Module 01 — `01-Complexity-and-Big-O/`

[Module README](C01-Algorithmic%20Foundations%20and%20Problem-Solving/01-Complexity-and-Big-O/README.md) · `C01-Algorithmic Foundations and Problem-Solving/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Algorithm-Foundations-and-Asymptotic-Notation/` | C | 5/0/0/0 | Define input and output, count primitives and distinguish asymptotic bounds; graph growth on small n. |
| `SC02-Case-Analysis-Amortization-and-Cost-Models/` | C | 3/0/0/0 | Analyze per-case and amortized costs with explicit input-size and integer bit assumptions. |
| `SC03-Loop-Recursion-and-Output-Sensitive-Analysis/` | C | 4/0/0/0 | Trace loops and recursive trees; count call depth and output cost separately. |
| `SC04-Empirical-Performance-and-Constraint-Budgets/` | C | 3/0/0/0 | Compare actual measurements across increasing sizes; diagnose constraint, TLE and MLE without fixed machine-independent budgets. |
| `SC05-Computability-and-Algorithmic-Limits/` | A | 0/1/0/0 | Understand halting/decidability at D1, distinguish uncomputability from an expensive solvable problem. |

#### Module 02 — `02-Coding-Interview-Method-and-Correctness/`

[Module README](C01-Algorithmic%20Foundations%20and%20Problem-Solving/02-Coding-Interview-Method-and-Correctness/README.md) · `C01-Algorithmic Foundations and Problem-Solving/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Problem-Framing-Communication-and-Examples/` | C | 4/0/0/0 | Write a precise contract, examples and counterexamples; practise aloud before coding. |
| `SC02-Baseline-Optimization-and-Bottleneck-Analysis/` | C | 2/0/0/0 | Derive brute force then remove repeated work and explain preserved correctness. |
| `SC03-Correctness-Proofs-Invariants-and-Proof-Techniques/` | C | 5/0/0/0 | Establish initialization, maintenance, termination, induction, exchange and DP state obligations with small proofs. |
| `SC04-Complexity-Testing-and-Debugging/` | C | 3/0/0/0 | Estimate cost before code, construct boundary tests and trace a failing example. |
| `SC05-Interview-Recovery-and-Readiness/` | G | 0/0/0/3 | Log hints and partial answers honestly; score fresh mock and schedule retest. |

#### Module 03 — `03-Python-Interview-Coding-Toolkit/`

[Module README](C01-Algorithmic%20Foundations%20and%20Problem-Solving/03-Python-Interview-Coding-Toolkit/README.md) · `C01-Algorithmic Foundations and Problem-Solving/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Python-Collections-Iteration-and-Sorting/` | C | 4/0/0/0 | Compare collection operations and key-based stable sort with explicit mutation policy. |
| `SC02-Queues-Heaps-and-Ordered-Search/` | C | 3/0/0/0 | Trace deque, heap invariant, priority ties and insertion boundaries; measure search versus insertion. |
| `SC03-Combinatorics-Memoization-and-Numeric-Utilities/` | C | 3/0/0/0 | Generate combinations lazily, use hashable memoization keys and test numeric helpers. |
| `SC04-Recursion-Mutation-and-Integer-Semantics/` | C | 3/0/0/0 | Track stack depth, slice allocation, object aliasing and arbitrary-precision bit semantics. |
| `SC05-Environment-Contracts-and-Test-Harnesses/` | C | 3/0/0/0 | Pin runtime, test input/output and node signatures; use a minimal harness and permitted APIs. |

#### Module 04 — `04-Arrays-Strings-and-Hashing/`

[Module README](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/04-Arrays-Strings-and-Hashing/README.md) · `C02-Sequence, Search, Sorting and Range Patterns/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Sequence-Representation-and-Hash-Table-Fundamentals/` | C | 4/0/0/0 | Draw dynamic-array resize and hash collision resolution; distinguish array slots from references. |
| `SC02-Hash-Based-Lookup-Frequency-and-Deduplication/` | C | 5/0/0/0 | Scan, count and lookup complements or signatures; prove seen-prefix membership. |
| `SC03-String-and-Sequence-Problem-Semantics/` | C | 4/0/0/0 | Distinguish substring, subsequence, subset and scan invariants with counterexamples. |
| `SC04-In-Place-Compaction-Placement-and-Partitioning/` | A | 2/2/0/0 | Derive write/read boundaries, index domain and three partition regions; core compaction remains D3. |
| `SC05-Majority-Voting-and-Maximum-Subarray/` | C | 2/0/0/0 | Cancel candidate counts and verify strict majority; derive best-ending-here recurrence, test all-negative input. |

#### Module 05 — `05-Prefix-Suffix-and-Cumulative-Patterns/`

[Module README](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/05-Prefix-Suffix-and-Cumulative-Patterns/README.md) · `C02-Sequence, Search, Sorting and Range Patterns/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Prefix-Suffix-Aggregates-and-Range-Boundaries/` | C | 3/0/0/0 | Establish half-open indexing and identity prefix before subtracting endpoints. |
| `SC02-Prefix-Hashing-Modular-and-XOR-Counting/` | C | 3/0/0/0 | Count earlier equal/remainder/XOR prefixes; test zeros and signed values. |
| `SC03-Products-and-Running-Extrema/` | A | 1/1/0/0 | Use left/right products and running extrema; compare zero-containing inputs to baseline. |
| `SC04-Difference-Arrays-and-Cumulative-Frequency/` | C | 2/0/0/0 | Accumulate difference endpoints, then prefix; distinguish offline batch from dynamic updates. |

#### Module 06 — `06-Two-Pointers-and-Fast-Slow-Patterns/`

[Module README](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/06-Two-Pointers-and-Fast-Slow-Patterns/README.md) · `C02-Sequence, Search, Sorting and Range Patterns/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Pointer-Fundamentals-and-Movement-Invariants/` | C | 4/0/0/0 | Trace same/opposite direction pointers, show progress and valid elimination. |
| `SC02-Sorted-Sequence-Pair-Sum-Merge-and-Partition/` | C | 3/1/0/0 | Merge/intersect sorted sequences and skip duplicates; test sort+scan, k-sum after simpler pairs. |
| `SC03-Fast-Slow-Pointers-and-Cycle-Detection/` | C | 2/0/0/0 | Model deterministic successor, trace cycle entry and prove phase relationship. |

#### Module 07 — `07-Sliding-Window-and-Contiguous-Range-Patterns/`

[Module README](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/07-Sliding-Window-and-Contiguous-Range-Patterns/README.md) · `C02-Sequence, Search, Sorting and Range Patterns/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Fixed-and-Variable-Window-Fundamentals/` | C | 3/0/0/0 | Derive fixed aggregate and variable validity; trace grow/shrink loops. |
| `SC02-Frequency-Coverage-and-Window-Counting/` | C | 2/2/0/0 | Use frequency maps, coverage and at-most subtraction only for nested predicates. |
| `SC03-Advanced-Windows-Counterexamples-and-Deques/` | A | 0/3/0/0 | Construct signed/nonmonotone counterexamples; defer monotonic deque mastery to M12. |

#### Module 08 — `08-Binary-Search-and-Monotone-Feasibility/`

[Module README](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/08-Binary-Search-and-Monotone-Feasibility/README.md) · `C02-Sequence, Search, Sorting and Range Patterns/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Binary-Search-Templates-Boundaries-and-Invariants/` | C | 5/0/0/0 | Use half-open bounds and first/last insertion rules; prove invariant and termination. |
| `SC02-Structured-Search-Rotations-Peaks-and-Matrices/` | A | 0/3/0/0 | Prove structural sortedness or peak conditions; duplicate rotations may degrade. |
| `SC03-Monotone-Answer-Search-and-Feasibility/` | C | 3/0/0/0 | Define a monotone Boolean predicate before search; compute cost per feasibility check. |
| `SC04-Precision-Termination-and-Boundary-Pitfalls/` | C | 1/1/0/0 | Test no true/all true, precision and termination; integer midpoint safety differs by language. |

#### Module 09 — `09-Recursion-and-Divide-and-Conquer/`

[Module README](C05-Algorithm%20Design%20Paradigms%20and%20Optimization/09-Recursion-and-Divide-and-Conquer/README.md) · `C05-Algorithm Design Paradigms and Optimization/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Recursion-Call-Stack-and-Complexity/` | C | 4/0/0/0 | Draw call frames, base case and decreasing input; distinguish stack from total calls. |
| `SC02-Divide-and-Conquer-Recurrences-and-Combine-Invariants/` | C | 3/0/0/0 | Split, solve, combine; derive recurrence under exact assumptions and prove combine invariant. |
| `SC03-Recursive-Applications-and-Explicit-Stack-Simulation/` | C | 2/0/0/0 | Replace recursion by explicit frames where needed; compare outputs and peak stack cost. |

#### Module 10 — `10-Sorting-Selection-and-Partitioning/`

[Module README](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/10-Sorting-Selection-and-Partitioning/README.md) · `C02-Sequence, Search, Sorting and Range Patterns/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Sorting-Fundamentals-Stability-and-Complexity/` | C | 4/0/0/0 | Trace elementary sorts and stable keys, then contrast comparison lower bound and model. |
| `SC02-Merge-Quicksort-and-Partition-Invariants/` | C | 3/1/0/0 | Implement merge and partition, prove sorted-permutation invariant and test random pivots; inversion count extension. |
| `SC03-Selection-and-Top-K/` | A | 2/0/0/0 | Select kth element via partition and compare heap; randomized expectation not worst-case. |
| `SC04-Noncomparison-Sorting-and-Frequency-Patterns/` | A | 0/2/0/0 | Validate key domain, digit count and bucket distribution before linear-sort claims. |
| `SC05-Python-Sorting-and-Heap-Based-Sorting/` | C | 3/0/0/0 | Prefer tested stable built-in sort in practical code; implement heapsort after M17 basics. |

#### Module 11 — `11-Linked-Lists-and-Pointer-Manipulation/`

[Module README](C03-Abstract%20and%20Advanced%20Data%20Structures/11-Linked-Lists-and-Pointer-Manipulation/README.md) · `C03-Abstract and Advanced Data Structures/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-List-Representation-Sentinels-and-Operations/` | C | 3/0/0/0 | Draw node references and sentinel links before each operation; preserve bidirectional invariant. |
| `SC02-Reversal-and-Sublist-Transformations/` | C | 1/1/0/0 | Reverse nodes iteratively before recursion; verify sublist bounds and preserved suffix. |
| `SC03-Fast-Slow-Pointers-Cycles-and-Position-Finding/` | C | 3/0/0/0 | Trace fast/slow pointers and prove cycle entry or nth-from-end distance. |
| `SC04-Merging-Identity-and-Structural-Restoration/` | C | 3/0/0/0 | Merge sorted lists and check identity, restore mutated palindrome input. |
| `SC05-Copying-Reordering-Partitioning-and-Circular-Lists/` | A | 1/2/0/0 | Copy random links with map, reorder/partition and validate circular traversal termination. |

#### Module 12 — `12-Stacks-Queues-Deques-and-Monotonic-Structures/`

[Module README](C03-Abstract%20and%20Advanced%20Data%20Structures/12-Stacks-Queues-Deques-and-Monotonic-Structures/README.md) · `C03-Abstract and Advanced Data Structures/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Stack-Queue-Deque-and-Augmented-Structures/` | C | 5/0/0/0 | Implement stack/queue/deque, ring capacity and augmented min invariant; compare traces. |
| `SC02-Expression-Parsing-and-Stack-String-Processing/` | C | 2/1/0/0 | Parse nested delimiters and expressions with grammar and invalid-input tests. |
| `SC03-Monotonic-Stacks-and-Range-Extrema/` | C | 4/1/0/0 | Maintain candidate stack order, settle equal-value policy and compare next-greater outputs; histogram extension. |
| `SC04-Monotonic-Queues-Window-Extrema-and-Amortization/` | C | 3/0/0/0 | Maintain deque expiry and dominance; count amortized pushes/pops and compare window oracle. |

#### Module 13 — `13-Matrices-Grids-and-Simulation/`

[Module README](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/13-Matrices-Grids-and-Simulation/README.md) · `C02-Sequence, Search, Sorting and Range Patterns/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Matrix-Representation-and-Traversal/` | C | 3/0/0/0 | Establish row/column dimensions and traversal bounds; test thin/empty grids. |
| `SC02-In-Place-Matrix-Transformations-and-Marking/` | C | 2/0/0/0 | Use copy first then in-place transpose/rotate where contract permits; marker sentinel tests. |
| `SC03-Grid-Aggregation-Neighborhoods-and-Simulation/` | C | 3/0/0/0 | Derive inclusion-exclusion, neighbor bounds and next-state versus in-place update. |
| `SC04-Sparse-Matrix-Representation/` | S | 0/0/1/0 | Learn COO/CSR/CSC awareness; compare nonzero layout and memory on small matrix. |

#### Module 14 — `14-Intervals-Sweep-Line-and-Ordered-Collections/`

[Module README](C02-Sequence%2C%20Search%2C%20Sorting%20and%20Range%20Patterns/14-Intervals-Sweep-Line-and-Ordered-Collections/README.md) · `C02-Sequence, Search, Sorting and Range Patterns/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Interval-Semantics-Merging-and-Set-Operations/` | C | 4/0/0/0 | Define interval endpoint semantics, sort and merge/intersect; test touching endpoints. |
| `SC02-Sweep-Line-Events-and-Resource-Allocation/` | C | 3/0/0/0 | Create events and active count, derive room count with end-before-start for half-open intervals. |
| `SC03-Coordinate-Compression-and-Ordered-Collections/` | A | 0/3/0/0 | Compress ranks without pretending to preserve distances; compare bisect, tree and multiset needs. |
| `SC04-Greedy-Interval-Selection-Preview/` | C | 1/0/0/0 | Preview earliest-finish selection, return to proof in M20. |

#### Module 15 — `15-Trees-Binary-Search-Trees-and-Traversal-Patterns/`

[Module README](C03-Abstract%20and%20Advanced%20Data%20Structures/15-Trees-Binary-Search-Trees-and-Traversal-Patterns/README.md) · `C03-Abstract and Advanced Data Structures/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Tree-Representation-and-Traversal-Fundamentals/` | C | 6/0/0/0 | Draw tree shape, traversal orders and iterative stack/queue alternatives. |
| `SC02-Path-Subtree-and-Structural-Properties/` | C | 3/0/0/0 | Derive subtree returns, height/diameter and path states; test skewed and negative values. |
| `SC03-Tree-Views-and-Boundaries/` | A | 0/2/0/0 | Compute views with explicit tie order; compare to BFS/DFS oracle. |
| `SC04-BST-Operations-Order-and-Balancing/` | C | 3/1/0/0 | Define BST duplicate policy, validate global ranges and implement insert/search/delete; balanced awareness. |
| `SC05-Ancestor-Queries-Reconstruction-and-Serialization/` | A | 2/1/0/0 | Distinguish general vs BST LCA, reconstruction assumptions and serialization sentinel; round trip. |
| `SC06-Recursive-State-and-Correctness-Pitfalls/` | C | 1/0/0/0 | Avoid shared/global state leaking across calls; verify repeatability and recursion limit. |

#### Module 16 — `16-Tries-Prefix-Trees-and-Compressed-Tries/`

[Module README](C03-Abstract%20and%20Advanced%20Data%20Structures/16-Tries-Prefix-Trees-and-Compressed-Tries/README.md) · `C03-Abstract and Advanced Data Structures/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Trie-Representation-Operations-and-Prefix-Applications/` | A | 0/3/0/0 | Draw terminal vs prefix nodes; insert, count and delete without removing shared branches. |
| `SC02-Trie-Variants-Compression-and-Search-Integration/` | S | 0/0/3/0 | Compare wildcard/XOR/compressed trie and trie-guided search; defer combined mastery until prerequisites. |

#### Module 17 — `17-Heaps-Priority-Queues-and-Data-Structure-Design/`

[Module README](C03-Abstract%20and%20Advanced%20Data%20Structures/17-Heaps-Priority-Queues-and-Data-Structure-Design/README.md) · `C03-Abstract and Advanced Data Structures/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Heap-Fundamentals-and-Priority-Queue-Operations/` | C | 3/0/0/0 | Implement sift-up/down and heapify; verify parent-child condition and stable priority ties. |
| `SC02-Top-K-Merging-Medians-and-Heap-Selection/` | C | 5/0/0/0 | Maintain bounded top-k and two-heap balance; merge k streams with heap heads. |
| `SC03-Priority-Scheduling-and-Advanced-Heap-Design/` | A | 1/4/0/0 | Model scheduling and lazy deletion, compare indexed/tournament structure; bound stale memory. |
| `SC04-Composite-Structures-Caches-and-Randomized-Sets/` | A | 2/3/0/0 | Compose map/list/cache and array/map set; define ties, update invariants and timestamps; LRU core extension. |
| `SC05-Streaming-Trackers-and-Resource-Control-Design/` | A | 0/2/0/0 | Compare exact streaming trackers and limiter; test resource cap and timestamp semantics; production follow-ups in 32. |

#### Module 18 — `18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/`

[Module README](C04-Graph%20Algorithms%20and%20Network%20Optimization/18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/README.md) · `C04-Graph Algorithms and Network Optimization/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Graph-Representation-and-Cost-Models/` | C | 3/0/0/0 | Map graph model and cost to representation, preserve isolated vertices and direction. |
| `SC02-BFS-DFS-Connectivity-and-Grid-Traversal/` | C | 5/0/0/0 | Implement BFS/DFS and flood fill, mark state correctly and distinguish cycle rules. |
| `SC03-BFS-Distances-State-Spaces-and-Bipartite-Graphs/` | C | 4/0/0/0 | Multi-source BFS, shortest unit paths and bipartite coloring; define full visited state. |
| `SC04-DAGs-and-Topological-Ordering/` | C | 2/0/0/0 | Kahn indegrees and DFS topological ordering, detect directed cycles. |
| `SC05-Union-Find-and-Dynamic-Connectivity/` | C | 3/0/0/0 | Trace parent/rank compression, prove components merge; compare connectivity to BFS. |
| `SC06-Dijkstra-and-Implicit-Graph-Applications/` | C | 3/0/0/0 | Heap Dijkstra on nonnegative weights; skip stale entries, reconstruct paths; graph cloning preserves identity mapping. |

#### Module 19 — `19-Backtracking-and-Combinatorial-Search/`

[Module README](C05-Algorithm%20Design%20Paradigms%20and%20Optimization/19-Backtracking-and-Combinatorial-Search/README.md) · `C05-Algorithm Design Paradigms and Optimization/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Backtracking-Templates-and-Combinatorial-Enumeration/` | C | 5/0/0/0 | Choose/explore/undo; implement combinations/subsets/permutations and handle duplicate choices. |
| `SC02-Constraints-Pruning-and-Search-Correctness/` | C | 3/0/0/0 | Define legal choices and prove pruning sound, count search space and restore state. |
| `SC03-Grid-Puzzle-and-Partitioning-Applications/` | A | 2/2/0/0 | Extend to grid word search, queens, Sudoku and palindrome partitions; use bounded small cases. |

#### Module 20 — `20-Greedy-Algorithms-and-Optimization/`

[Module README](C05-Algorithm%20Design%20Paradigms%20and%20Optimization/20-Greedy-Algorithms-and-Optimization/README.md) · `C05-Algorithm Design Paradigms and Optimization/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Greedy-Fundamentals-Proof-and-Counterexamples/` | C | 6/0/0/0 | Prove exchange/stays-ahead/cut, disprove tempting local rules and compare DP. |
| `SC02-Interval-Reachability-and-Circular-Optimization/` | C | 3/0/0/0 | Trace earliest finish, reachable frontier and circular feasibility; test empty/touching cases. |
| `SC03-Greedy-Construction-Resource-Assignment-and-Scheduling/` | A | 2/1/0/0 | Derive Huffman and heap-assisted assignments; verify only stated objective and assumptions. |

#### Module 21 — `21-Dynamic-Programming-Foundations-and-Core-Patterns/`

[Module README](C05-Algorithm%20Design%20Paradigms%20and%20Optimization/21-Dynamic-Programming-Foundations-and-Core-Patterns/README.md) · `C05-Algorithm Design Paradigms and Optimization/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-DP-State-Transitions-and-Execution-Strategies/` | C | 4/0/0/0 | State sufficient information, transitions, bases, evaluation order and impossible states. |
| `SC02-One-and-Two-Dimensional-DP-Foundations/` | C | 3/0/0/0 | Trace 1D and 2D table using smallest cases; compare memo and tabulation. |
| `SC03-Knapsack-Subset-Sum-and-Counting/` | C | 5/0/0/0 | Distinguish 0/1 and unbounded update order, count vs min, combinations vs permutations. |
| `SC04-Grid-and-Sequence-Dynamic-Programming/` | C | 4/1/0/0 | Derive grid, edit/LCS and LIS recurrences; compare optimized LIS only with valid definition. |
| `SC05-Reconstruction-and-Space-Optimization/` | C | 2/0/0/0 | Store parent pointers then assess which rows can be discarded; prove memory reduction. |
| `SC06-State-Machine-Palindrome-and-Segmentation-DP/` | A | 2/1/0/0 | Model stock state machines, palindrome cuts and word segmentation; test impossible and empty states. |

#### Module 22 — `22-Bit-Manipulation-and-Bitwise-Algorithms/`

[Module README](C06-Specialized%20Mathematical%2C%20Bitwise%20and%20String%20Algorithms/22-Bit-Manipulation-and-Bitwise-Algorithms/README.md) · `C06-Specialized Mathematical, Bitwise and String Algorithms/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Binary-Representation-Masks-and-Integer-Semantics/` | C | 5/0/0/0 | Revise masks, binary representation and explicit width for negative Python integers. |
| `SC02-Bit-Counting-XOR-and-Correctness/` | A | 1/3/0/0 | Derive XOR and bit counts; test domain assumptions for single/missing element tricks. |
| `SC03-Bitset-Subset-and-Submask-Enumeration/` | A | 0/3/0/0 | Enumerate bitsets, subsets and submasks; account for output and arbitrary-size integer cost. |

#### Module 23 — `23-Advanced-Dynamic-Programming-and-State-Space-Optimization/`

[Module README](C05-Algorithm%20Design%20Paradigms%20and%20Optimization/23-Advanced-Dynamic-Programming-and-State-Space-Optimization/README.md) · `C05-Algorithm Design Paradigms and Optimization/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Interval-Partition-Tree-and-DAG-DP/` | A | 0/4/0/0 | Derive interval/tree/DAG order and reroot transitions; compare against independent small enumeration. |
| `SC02-Bitmask-Digit-Game-and-Resource-State-DP/` | A | 0/5/0/0 | Specify mask, tight/leading-zero and game state; count state dimensions and resource limits. |
| `SC03-Advanced-Transition-and-Complexity-Optimization/` | S | 0/0/3/0 | Apply deque/binary-search transition optimization only with proof; divide-conquer/CHT awareness unless selected. |

#### Module 24 — `24-Advanced-Graph-Algorithms-and-Tree-Structures/`

[Module README](C04-Graph%20Algorithms%20and%20Network%20Optimization/24-Advanced-Graph-Algorithms-and-Tree-Structures/README.md) · `C04-Graph Algorithms and Network Optimization/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Graph-Selection-and-Advanced-Shortest-Paths/` | A | 0/7/0/0 | Choose shortest path based on weight/density; use negative-cycle and heuristic counterexamples. |
| `SC02-Spanning-Trees-Connectivity-and-Dependency-Analysis/` | A | 0/6/0/0 | Build MST/cut and SCC/low-link proofs, compare implementations; dynamic DSU extension. |
| `SC03-Path-Feasibility-and-Computational-Hardness/` | S | 0/1/1/0 | Contrast Euler degree conditions and Hamiltonian hardness, awareness rather than blanket solver mastery. |
| `SC04-Network-Flow-Matching-and-Assignment/` | S | 0/0/4/0 | Form residual graph and matching model; certify flow/cut and assignment; algorithm-specific proofs before production use. |
| `SC05-Balanced-Trees-Traversal-and-Ancestor-Queries/` | A | 0/4/1/0 | Trace rotations, color/height invariant, Euler intervals and binary lifting; Morris temporary links must be restored. |
| `SC06-Iterative-Graph-Ranking/` | S | 0/0/1/0 | Derive PageRank iteration assumptions, convergence tolerance and dangling-node policy. |

#### Module 25 — `25-Range-Query-Data-Structures/`

[Module README](C03-Abstract%20and%20Advanced%20Data%20Structures/25-Range-Query-Data-Structures/README.md) · `C03-Abstract and Advanced Data Structures/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Range-Query-Fundamentals-and-Prefix-Difference-Arrays/` | C | 3/0/0/0 | Define half-open static range query, additive prefix and offline difference reuse; compare list scan. |
| `SC02-Fenwick-Trees-and-Dynamic-Prefix-Queries/` | A | 0/2/0/0 | Trace Fenwick lowbit and update/prefix paths; verify every interval with list oracle. |
| `SC03-Segment-Trees-Updates-and-Lazy-Propagation/` | A | 0/4/0/0 | Define segment combine/identity, point update and lazy tag composition; compare recursive/iterative implementations. |
| `SC04-Static-Range-Queries-and-Structure-Selection/` | A | 0/4/0/0 | Compare static idempotent sparse-table queries vs prefix sums and dynamic trees; document algebra and memory. |
| `SC05-Advanced-Offline-Dynamic-and-Persistent-Structures/` | S | 0/0/4/0 | Study sqrt/Mo offline, interval/merge-sort/order-statistics trees and persistence awareness; measure on chosen workload. |

#### Module 26 — `26-String-Algorithms-and-Text-Search/`

[Module README](C06-Specialized%20Mathematical%2C%20Bitwise%20and%20String%20Algorithms/26-String-Algorithms-and-Text-Search/README.md) · `C06-Specialized Mathematical, Bitwise and String Algorithms/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Exact-Matching-Prefix-Functions-and-Periodicity/` | A | 0/3/1/0 | Start naive exact matching then derive prefix/Z fallback and overlap; test empty pattern contract. |
| `SC02-Rolling-Hashes-and-Collision-Verification/` | A | 0/2/1/0 | Rolling hash candidates plus equality verification, collision test and cost tradeoff. |
| `SC03-Palindrome-and-String-DP-Relationships/` | A | 0/1/1/0 | Distinguish palindrome and DP formulations; reuse M21, compare substring vs subsequence. |
| `SC04-Multi-Pattern-Automata-and-Tokenization/` | S | 0/0/3/0 | Build multi-pattern automaton/failure links; distinguish matching from tokenizer merge policy. |
| `SC05-Suffix-Structures-and-LCP/` | S | 0/0/2/0 | Learn suffix array/LCP representation, construction and memory awareness unless specialist selected. |

#### Module 27 — `27-Math-Number-Theory-Combinatorics-and-Geometry/`

[Module README](C06-Specialized%20Mathematical%2C%20Bitwise%20and%20String%20Algorithms/27-Math-Number-Theory-Combinatorics-and-Geometry/README.md) · `C06-Specialized Mathematical, Bitwise and String Algorithms/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Number-Theory-Primes-and-Integer-Arithmetic/` | A | 0/6/0/0 | Derive Euclid, sieve, modular operations and exponentiation; test zero, primes and coprime conditions. |
| `SC02-Combinatorics-Probability-and-Counting/` | A | 0/3/0/0 | Derive counting/probability model, compare exact enumeration and seeded empirical checks. |
| `SC03-Computational-Geometry-and-Sweep-Algorithms/` | S | 0/0/3/0 | Use integer cross product/orientation and segment intersection including collinear cases; sweep complexity depends on event model. |

#### Module 28 — `28-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms/`

[Module README](C05-Algorithm%20Design%20Paradigms%20and%20Optimization/28-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms/README.md) · `C05-Algorithm Design Paradigms and Optimization/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Advanced-Search-Randomization-and-Game-Strategies/` | A | 0/4/0/0 | Split exponential search, compare randomized outcomes and minimax states; test seed and unbiased sampling design. |
| `SC02-Algorithm-Selection-Reduction-and-Complexity-Bounds/` | A | 0/4/0/0 | Choose paradigm from actual constraints and prove reductions/objective preservation. |
| `SC03-Offline-Queries-and-Sequence-Pattern-Combinations/` | A | 0/6/0/0 | Combine offline events, heap/map, window/deque, prefix/hash/search and sorted scans; verify each invariant. |
| `SC04-Graph-Trie-and-DP-Hybrid-Algorithms/` | A | 0/3/0/0 | Combine graph, trie and DP only after owner modules; test state sufficiency and pruning. |
| `SC05-Branch-and-Bound-Hardness-and-Approximation/` | S | 0/0/4/0 | Branch-and-bound, computational hardness and approximation guarantees; exact small comparator and proven bound required. |

#### Module 29 — `29-Probabilistic-Streaming-and-Advanced-Data-Structures/`

[Module README](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/29-Probabilistic-Streaming-and-Advanced-Data-Structures/README.md) · `C07-Applied DSA for Data, Systems and AI Engineering/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Approximate-Membership-and-Filter-Tradeoffs/` | S | 0/0/3/0 | Compare Bloom/cuckoo-style filter variants with exact set; false-positive/deletion contract and memory. |
| `SC02-Frequency-Cardinality-and-Quantile-Sketches/` | S | 0/0/5/0 | Compare frequency, cardinality and quantile sketches to exact counts/sort; record error metric and merge compatibility. |
| `SC03-Ordered-Hash-Based-and-Bitmap-Structures/` | S | 0/0/4/0 | Trace skip-list levels, consistent hashing and bitmaps; measure skew, remapping and sparse/dense footprint. |
| `SC04-Streaming-Windows-Sampling-and-Expiration/` | S | 0/0/3/0 | Sample uniformly with reservoir, track window expiry and event-time policy; compare exact replay. |

#### Module 30 — `30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/`

[Module README](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/README.md) · `C07-Applied DSA for Data, Systems and AI Engineering/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Memory-Hierarchy-and-External-Memory-Algorithms/` | S | 0/0/3/0 | Model cache locality, block transfers and bounded external run generation/merge. |
| `SC02-Storage-Indexes-Integrity-and-Write-Tradeoffs/` | S | 0/0/5/0 | Compare B-tree/B+ vs LSM compaction and Merkle integrity, quantify read/write amplification on synthetic traces. |
| `SC03-Join-Partitioning-and-Distributed-Aggregation/` | S | 0/0/4/0 | Implement hash/sort-merge joins, partition and distributed-style aggregation; include duplicates, skew and output size. |
| `SC04-Columnar-Encoding-and-Compression/` | S | 0/0/1/0 | Compare run-length/dictionary encodings and columnar scan; measure actual bytes and workload sensitivity. |

#### Module 31 — `31-Similarity-Search-Retrieval-and-AI-Algorithms/`

[Module README](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/31-Similarity-Search-Retrieval-and-AI-Algorithms/README.md) · `C07-Applied DSA for Data, Systems and AI Engineering/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Similarity-Metrics-and-Exact-Spatial-Search/` | S | 0/0/3/0 | Derive exact metrics, spatial index splits and high-dimensional degradation; establish exact oracle first. |
| `SC02-Hash-Based-Similarity-and-Approximate-Vector-Indexes/` | S | 0/0/5/0 | Compare MinHash/LSH and HNSW/IVF/PQ; record randomness, parameters, recall and memory. |
| `SC03-Sparse-Retrieval-Ranking-and-Graph-Search/` | S | 0/0/5/0 | Top-k/rerank, sparse structures, postings/BM25/RRF and graph ranking; test relevance separately from neighbor recall. |
| `SC04-Decoding-Tokenization-and-Sampling-Algorithms/` | S | 0/0/3/0 | Trace beam pruning, token merges and seeded top-k/top-p sampling; define model/tokenizer contract. |
| `SC05-Retrieval-Benchmarking-and-Tradeoffs/` | S | 0/0/1/0 | Benchmark held-out queries with recall@k, build/query time, memory and latency distribution. |

#### Module 32 — `32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/`

[Module README](C07-Applied%20DSA%20for%20Data%2C%20Systems%20and%20AI%20Engineering/32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/README.md) · `C07-Applied DSA for Data, Systems and AI Engineering/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Workflow-DAGs-Planning-and-Incremental-Computation/` | S | 0/0/4/0 | Define DAG and task-state transitions, recompute downstream only, MCTS awareness and bounded termination. |
| `SC02-Rate-Limiting-Scheduling-and-Resource-Allocation/` | S | 0/0/4/0 | Simulate rate limits, priority/fairness, deadlines, packing and inference batching; capacity and starvation tests. |
| `SC03-Caching-Eviction-and-Memory-Budgets/` | S | 0/0/2/0 | Define cache key/version and eviction/memory budget; verify no stale or unauthorized reuse. |
| `SC04-Streaming-Metering-and-Cost-Aggregation/` | S | 0/0/1/0 | Aggregate unique metering events and costs with explicit units, deduplicate replay and handle ordering. |

#### Module 33 — `33-Interview-Pattern-Recognition-and-Constraint-Driven-Selection/`

[Module README](C08-Interview%20Preparation%2C%20Practice%20and%20Integrated%20Capstones/33-Interview-Pattern-Recognition-and-Constraint-Driven-Selection/README.md) · `C08-Interview Preparation, Practice and Integrated Capstones/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Pattern-Recognition-Constraints-and-Invalid-Signals/` | G | 0/0/0/4 | Use untagged constraints, identify false signals, justify feasible complexity. |
| `SC02-Sequence-Search-and-Data-Structure-Pattern-Selection/` | G | 0/0/0/4 | Classify sequence, search and structures; compare two candidates and counterexamples. |
| `SC03-Graph-State-Space-and-Paradigm-Selection/` | G | 0/0/0/2 | Choose graph state and paradigm; justify graph representation, greedy or DP assumptions. |
| `SC04-Optimization-Preprocessing-and-Correctness-Defense/` | G | 0/0/0/3 | Derive optimization and preprocessing costs, defend correctness before coding. |
| `SC05-Hybrid-Pattern-Transfer-and-Changed-Constraints/` | G | 0/0/0/2 | Solve hybrid transfer with changed constraint invalidating first solution. |

#### Module 34 — `34-Online-Assessments-and-Implementation-Debugging/`

[Module README](C08-Interview%20Preparation%2C%20Practice%20and%20Integrated%20Capstones/34-Online-Assessments-and-Implementation-Debugging/README.md) · `C08-Interview Preparation, Practice and Integrated Capstones/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Assessment-Formats-IO-and-Question-Triage/` | G | 0/0/0/4 | Read assessment format and I/O, triage under agreed time budget. |
| `SC02-Boundary-Inputs-and-Implementation-Debugging/` | G | 0/0/0/5 | Debug boundary and implementation failures with minimal reproducible case. |
| `SC03-Differential-Adversarial-and-Resource-Limit-Testing/` | G | 0/0/0/3 | Use hidden differential/adversarial tests and resource-limit checks; separate correctness/TLE/MLE. |
| `SC04-Timed-Practice-and-Assessment-Integrity/` | G | 0/0/0/2 | Conduct independent timed attempt, respect rules and log remediation. |

#### Module 35 — `35-Live-Coding-Interviews-and-Follow-Up-Variations/`

[Module README](C08-Interview%20Preparation%2C%20Practice%20and%20Integrated%20Capstones/35-Live-Coding-Interviews-and-Follow-Up-Variations/README.md) · `C08-Interview Preparation, Practice and Integrated Capstones/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Mock-Interview-Communication-and-Problem-Framing/` | G | 0/0/0/4 | Clarify requirements aloud, communicate examples and assumptions. |
| `SC02-Time-Management-Independent-Coding-and-Dry-Runs/` | G | 0/0/0/3 | Manage time, independently code and dry run before submitting. |
| `SC03-Follow-Up-Constraints-Generalization-and-Reporting/` | G | 0/0/0/5 | Respond to follow-ups by changing design, not hiding constraint mismatch; report results. |
| `SC04-Uncertainty-and-Partial-Correctness/` | G | 0/0/0/1 | Admit uncertainty, deliver correct partial approach and discuss trade-offs. |

#### Module 36 — `36-Company-and-Role-Specific-Interview-Preparation/`

[Module README](C08-Interview%20Preparation%2C%20Practice%20and%20Integrated%20Capstones/36-Company-and-Role-Specific-Interview-Preparation/README.md) · `C08-Interview Preparation, Practice and Integrated Capstones/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Interview-Verification-and-Employer-Specific-Preparation/` | G | 0/0/0/7 | Verify role-specific employer guidance and dates; distinguish official from anecdotal. |
| `SC02-Engineering-Role-Specific-Preparation/` | G | 0/0/0/2 | Map engineering tracks to DSA depth and choose relevant practical evidence. |
| `SC03-Seniority-Assessment-Boundaries-and-AI-Permission/` | G | 0/0/0/3 | Separate seniority, assessment format, ML/system design and AI tool permissions. |
| `SC04-Individual-Gap-Analysis-and-Practice-Planning/` | G | 0/0/0/1 | Build individual gap analysis with prioritized remediation and new mock. |

#### Module 37 — `37-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems/`

[Module README](C08-Interview%20Preparation%2C%20Practice%20and%20Integrated%20Capstones/37-Interview-Practice-Bank-Spaced-Repetition-and-Mixed-Problems/README.md) · `C08-Interview Preparation, Practice and Integrated Capstones/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Spaced-Repetition-Error-Review-and-Scheduling/` | G | 0/0/0/3 | Schedule reviews from attempt evidence, keep mistakes and regression history. |
| `SC02-Practice-Taxonomy-Scaffolding-and-Mixed-Sets/` | G | 0/0/0/6 | Tag source/difficulty and scaffold then interleave; count unique IDs not repeat attempts. |
| `SC03-Independent-Transfer-Holdouts-and-Source-Integrity/` | G | 0/0/0/3 | Protect held-out problems, record independent transfer and source licensing. |

#### Module 38 — `38-DSA-Capstones-and-Final-Interview-Readiness/`

[Module README](C08-Interview%20Preparation%2C%20Practice%20and%20Integrated%20Capstones/38-DSA-Capstones-and-Final-Interview-Readiness/README.md) · `C08-Interview Preparation, Practice and Integrated Capstones/`

| SC directory | Base | C/A/S/G files | Learning progression |
|---|:---:|---:|---|
| `SC01-Capstone-Scope-Toolkit-and-Complexity-Benchmarking/` | G | 0/0/0/4 | Agree success criteria, toolkit API, correctness and reproducible baseline/optimized evidence. |
| `SC02-Mock-Interviews-and-Role-Based-Readiness/` | G | 0/0/0/4 | Conduct role-appropriate unseen mocks, score and defend new constraints. |
| `SC03-Project-Demonstration-and-System-Design-Bridge/` | G | 0/0/0/2 | Demonstrate project and articulate system design bridge and limitations. |
| `SC04-Remediation-Revision-and-Retest/` | G | 0/0/0/2 | Fix critical gaps, retest on new tasks and record retention before signoff. |

### 7.2 Explicit lesson-level reorderings and just-in-time prerequisites

File numbers below are local to the specified module, not global topic identifiers. Open the exact filenames in the curriculum map. The following are explicit ordering refinements; they preserve the source lesson classification and do not force optional topics into core.

| Module | Order or dependency rule | Reason / verification |
|---|---|---|
| 01 | 01–05 → 15 → 06–07 → 08–11 → 12–14; 16 elective | Specify input size and primitive operation cost before discussing cases and measuring runtime. |
| 02 | Contract/examples → baseline → invariant and termination → induction/exchange/state proof → complexity/tests → interview recovery | Later proof topics may be previews; return when owner algorithms are learned. |
| 03 | Containers, iteration and sorting → queue/heap/bisect → memoization/combinatorics/numerics → runtime semantics → harness; verify runtime before API use | A library call needs a contract, version and operation model. |
| 04 | Representation → sequence semantics (08,09,19) before cumulative/subsequence patterns; frequency and scan before compaction/partition and max subarray | Distinguish contiguous and noncontiguous output; confirm mutation and majority assumptions. |
| 05 | 10 (half-open boundaries) → 01–02 → 03–05 → remaining core aggregates/updates; 06 optional | Establish prefix identity and earlier-prefix semantics; use signed examples and zero. |
| 06 | 01,02,03,10 before 04–06 and 09; then 07–08 | Prove candidate elimination and pointer progress before k-sum; fast/slow uses deterministic successor, node-specific work in 11. |
| 07 | 01–04 and 07 core; learn the signed/nonmonotone counterexample from 09 before selected 05,06,08; 10 preview after 12-return | The invalidity example is necessary reasoning even when its advanced owner lesson is deferred. |
| 08 | 01,02,08,03,04,13 first; then 10,11,09; optional 05–07 and 12 when selected | Prove invariant and monotonic predicate before optimizing feasibility; precision policy belongs before real-valued variant. |
| 09 | Base case, decreasing size and stack → recurrence → combine → explicit stack application | Avoid treating recursion as a black box or applying a recurrence theorem outside its conditions. |
| 10 | 01–03,13 → 04–06 → 07–08 → 11–12; optional 09–10,14; 15 after 17-heap | Know comparison model and stability, then prove partition/merge; heap prerequisite only for heapsort and heap-specific comparisons. |
| 11 | SC01 representation and sentinels → SC02 reversal → SC03 cycle/positions → SC04 identity/merge → selected SC05 | Trace references before mutation and test identity rather than value equality. |
| 12 | SC01 and core SC02 (01–06,15) early; SC03/SC04 after basic windows; 07 and histogram 12 optional | Queue interface precedes BFS; monotonic candidates need expiry/dominance and amortization reasoning. |
| 13 | Rectangular shape and boundaries → transforms → 2D aggregation/synchronous updates → optional sparse representation | Verify no row aliasing and use old-state buffer for simultaneous updates. |
| 14 | 04 before 02–03 and sweep ties; 05–07 after sorting/heap basics; 11 preview before 20, revisit after proof | Touching intervals behave differently under closed and half-open conventions. |
| 15 | SC01 node invariants before traversal → SC02 subtree returns → SC04 BST rules before kth/ancestor comparisons → SC05 reconstruction/serialization; selected SC03 views; revisit SC06 pitfalls throughout | State and recursive proof precede hierarchy queries; use skew and duplicate fixtures. |
| 16 | SC01 prefix operations before SC02; wildcard/compressed variants conditional; XOR after 22, combined backtracking after 19 | Preserve shared terminal paths; different variants have different prerequisites. |
| 17 | 01–03 first, then 04–07,09 and 08; linked references before 14–15; selected 10–13,16–20 after applicable owner skills | Heapsort and Dijkstra need heap foundations, not full cache or advanced indexed-PQ lessons. |
| 18 | SC01 adjacency/cost → SC02 BFS/DFS → SC03 state/distance → SC04 DAG → SC05 DSU → SC06 weighted path after 17-heap | Unit-cost BFS, directed topology and nonnegative Dijkstra have distinct contracts. |
| 19 | Choices/undo → constraints and sound pruning → grid/partition applications | Exhaustive legal choices and state restoration before optimization. |
| 20 | Proof and counterexamples → interval/reachability → construction/resource scheduling | No generic greedy guarantee; derive proof separately for each contract. |
| 21 | 01,02,22,03 → SC02–04; 17 before 18; SC06 state/segmentation after basic recurrence; selected 16,20 | Represent unreachable states before coding; reconstruction may need storage that space compression removes. |
| 22 | 01 → 11 (Python signed/unbounded semantics) → 02–04 → 05; selected 06,09,10 and 07,08,12 afterward | Verify bit width and signed behavior; six C-coded files remain core. |
| 23 | Basic DP plus relevant tree/DAG, bitmask or monotonic-deque owner → chosen SC01/SC02 → selected SC03 | Only optimize transitions after proving original recurrence and optimization conditions. |
| 24 | Graph representations and basic shortest paths → selected advanced path/connectivity → conditional hardness/flow/tree/ranking | Learn weight and direction assumptions; static ancestor preprocessing needs fixed topology. |
| 25 | 01–03 reuse from 05; combine identity before 04–09; 17 before overlapping-block RMQ 10; 11–12 selection and proof; specialist 13–16 conditional | Distinguish static/dynamic, invertible aggregation, associative combination and idempotence. |
| 26 | Exact matching and prefix functions → rolling-hash candidates → palindrome/DP owner review → selected automata and suffix structures | Define token versus codepoint and empty-pattern behavior before comparisons. |
| 27 | Arithmetic and modular domain → counting/probability → selected geometry | Verify coprime assumptions, numeric representation and degenerate orientation. |
| 28 | Constituent owner gates → reduction/selection → selected combinations → harder search and approximation | Hybrid correctness requires each component's conditions plus composition proof. |
| 29 | Probability and exact baseline → membership/frequency/cardinality → ordered/bitmap → selected sampling/expiration | Declare approximation model, memory, parameters and error before comparison. |
| 30 | Memory/block model → external sort/index → joins/aggregation → encoding | Compare I/O and output cardinality; avoid treating an in-memory demo as durable storage. |
| 31 | 02 metric and zero norm policy before 01 exact search; define ground truth and ties (17 methodology) before 04–08 ANN; 09 top-k and selected SC03/04 as needed; revisit 17 for measurements | Exact retrieval under the same metric is needed for meaningful recall comparison. |
| 32 | DAG/state contracts before 01/03/10 scheduling and recomputation; monotonic elapsed time before 02; capacity/priority before 08; cache keys and eviction before 04/09; accounting identity before 11 | Test cycles, resource budgets, tie handling, duplicate usage IDs and clock policy. |
| 33 | Framing → untagged recognition → cross-pattern comparisons → optimization/transfer | Do not reveal tags for mastery tests. |
| 34 | Assessment contract and I/O → debugging → oracle/resource tests → timed integrity | Correct output and fair tool rules precede score. |
| 35 | Communication → independent dry runs → follow-up constraints → partial-correctness recovery | Explain trade-offs aloud; record hints honestly. |
| 36 | Role target and official policy check at P0 → role plan → permission/level check → final gap review after mocks | Employer-specific rules need dated evidence, not invented uniform interview rounds. |
| 37 | Error log from first attempts → spaced and mixed practice → holdout transfer → retention | Never use leaked holdouts as independent evidence. |
| 38 | Toolkit scope → assessments → project defense → remediation and fresh retest | Final capstone integrates earlier evidence; it is not a prerequisite to starting. |

### 7.3 Cross-topic evidence examples

**Sorted pair search:** Start with a correct pair oracle checking distinct indices. If `[2, 7, 11, 15]` is sorted and target is 9, opposite-direction pointers can discard the larger endpoint when the sum is too large. The same elimination rule has no justification on unsorted `[11, 2, 7, 15]` with target 9: the pointer rule discards the right endpoints until it fails, even though 2 + 7 = 9. Learn sortedness and pointer invariants in 06 after 10-basic. The next evidence is a fresh sorted-pair case with duplicates, not re-running the example.

**Dynamic versus static ranges:** For `[2, -1, 4]`, prefix values are `[0, 2, 1, 5]`; sum on `[1,3)` is `5 - 2 = 3`. Change index 1 from -1 to 6 and the same query becomes 10; the old prefix array is stale. Learn the static contract in 05, then choose 25 only if mixed update/query workloads justify it. A standard additive Fenwick tree supports logarithmic point updates and prefix queries, assuming constant-cost arithmetic; the general algebra and implementations belong in 25.

**Graph search:** A→B and A→C→B have shortest hop distance 1 from A to B. Assign weights 10 to A→B and 1 to each edge of the other path; minimum cost becomes 2. Learn queue-based traversal before graph search, and heap basics before heap-based Dijkstra for nonnegative weights. A hop-count answer is not a weighted path answer.

**DP state:** In 0/1 knapsack with one item weight 2, value 3 and capacity 4, optimum is 3, not 6. Ascending in-place capacity updates may read the current item's own result. Learn state and recurrence first, then prove evaluation order, then compress memory. For reconstruction, retain enough information to recover an actual solution. Use 21 before selected advanced state optimizations in 23.

## 8. Route planning: core, advanced and applied

Choose a branch by required capabilities, not by prestige. The full planning graph is intentionally conservative; for a role-specific selection expand only the prerequisites of the actual technique. A branch that needs advanced graph traversal does not automatically need maximum flow, and exact top-k does not require every ANN structure. Consult the detailed owner lesson before claiming a slice is sufficient.

| Route | Suggested sequence after applicable core | Required comparison / evidence |
|---|---|---|
| General core | P0–P3 + applicable P6; no compulsory P4/P5 electives; required bitwise basics in 22 | Core D3 evidence, integrated toolkit, independent transfer and delayed retention; one applied-core project can support E7. |
| Advanced algorithmic | Selected 16, 22–28 after owner skills; 28 last among its selected constituents | Derive recurrence/structure, compare simpler oracle, prove optimized conditions, explain memory costs. |
| Data and storage engineering | 25 relevant range work → 27/29 relevant probability/streaming → 30 selected | Compare exact join/sort/index baseline, duplicate multiplicity, block I/O and memory. |
| ML and retrieval engineering | 13 sparse awareness as applicable, 16/24/26/29 relevant skills → 31 | Exact metric baseline, same dataset/query set and recall-latency-memory trade-offs; model training remains separate. |
| LLM and agent engineering | Selected 26 and 29 → 31 retrieval/decoding as needed; 18/20/21/29 → 32 | Demonstrate retrieval correctness or scheduler/cache/accounting invariants; selected resource constraints and evaluation. |
| Infrastructure, platform and MLOps | Relevant 25/29/30, then 32; 31 when retrieval or inference workload requires it | Compare scheduling/batching/cache alternatives; measure queue delay, resource usage and bounded memory. |

These are illustrative engineering pathways; [role-wise-dsa-application-map.md](role-wise-dsa-application-map.md) owns detailed role priorities. All routes share the mandatory core competencies, but depth and selected projects differ. For a purely core route, record A/S as deferred or awareness-complete only when actually demonstrated. A selected advanced project can require an otherwise optional lesson; that is a project dependency, not a stage-wide reclassification.

### 8.1 Procedure to choose a prerequisite slice

1. Identify the exact deliverable and constraints (input shape, size, mutability, correctness/approximation, resources).
2. Identify the selected owner lesson(s) in the curriculum map, including depth and proof obligations.
3. Trace dependencies backward to core owner skills. For each prior skill record a pass evidence link or a blocker.
4. If a prior module has several independent variants, select the applicable variant. For example, HNSW intuition uses graph search, metric and heap foundations, not network flow; a selected string-matching application need not master every suffix structure. Retain the original module register as an anchor and record the narrower decision explicitly.
5. Schedule a just-in-time math refresh and a small exact baseline. Verify prerequisites before the selected implementation and workload evaluation.
6. Revisit the branch when new requirements change the algorithm; record any additional dependencies. Do not skip the mandatory core gate by claiming a specialist demo is equivalent.

## 9. Dependency-aware practice and weekly execution

Suggested rhythm: four learning/practice sessions, one review, one independent mixed test and one rest/buffer day. No prescribed number of weeks is established by the roadmap. Adjust volume to actual mastery, not time alone. During a session use theory → conceptual example → Python implementation → guided practice → independent practice → assessment → mastery verification.

| Session | What to do | Evidence |
|---|---|---|
| Learning 1 | Check prerequisites, read concept, hand-trace contract and invariants | One annotated trace and counterexample |
| Learning 2 | Implement baseline then optimized solution | Code, proof, costs and tests |
| Learning 3 | Solve a new same-family problem, test changed constraints | Attempt record with assistance level |
| Learning 4 | Complete another ready pass or project increment | Evidence link, runtime and regression |
| Review | Recall older patterns and fix error log | Fresh retest and scheduled retention |
| Independent mixed test | Untagged tasks, no hints/AI, defined resources | Actual score, errors and transfer status |
| Rest/buffer | Recover or finish targeted remediation | No forced advancement |

Suggested delayed reviews after independent success: days 1, 3, 7, 14, 30, earlier if a misconception remains. Use fresh variants; a repeat of the same solution is review, not a new independent solve. Use the practice tracker for actual dates, attempts and source attribution. No quota of questions or study hours establishes mastery.

### 9.1 Decide what is ready today

Maintain a small record for each active pass: `pass_id`, `route`, required owner skills, evidence links, prerequisites passed, pending blockers, depth target, attempt status, next retest. If a failed dependency blocks one branch, continue an independent branch rather than skipping the blocker or stopping everything.

Example (illustrative, not learner evidence): M09 passes recursion, but M05 signed-prefix test fails. M11 can continue if its M04/06/09 requirements are met; M07 and M13 remain blocked until the relevant M05 skills pass. If M22 advanced XOR tricks are deferred, core M18–21 can still proceed. If a selected M16 XOR-trie project requires those tricks, the selected project is blocked.

## 10. Readiness checks, remediation and formal advancement

Use the original module `completion-gate.md` where available and the stage completion standard. Do not infer original assessment details from names alone. The roadmap proposes a module pass of at least 80/100, correctness at least 16/20, testing at least 12/15, implementation at least 12/15, no critical error and independent unseen transfer pass. A later fresh retention failure reopens mastery. These are proposed internal learning standards, not empirical hiring cutoffs.

| Gate | Evidence needed before claiming passage |
|---|---|
| E0 | Entry diagnostic, environment, remediation and ledgers |
| E1 | Required 01–03 proofs, bounds, implementation and tests |
| E2 | Required 04–17 core groups (including early 09 and return passes); no forced 16 elective |
| E3 | 18–21 plus core 22, graph and paradigm proof, independent changed constraint |
| E4 | Selected advanced/specialist gate(s); report each selected/deferred and owner prerequisite |
| E5 | Integrated M00 → M38 toolkit with reproducible tests, benchmarks and cost models |
| E6 | Formal independent online, live and mixed assessments; fresh sets and agreed permissions |
| E7 | Relevant specialist or applied-core project defense and documented production gaps |
| E8 | Retained core skill, open-gap review, signed evidence index and downstream plan |

When a check fails, (1) identify the minimal failing input or misconception, (2) find its owner module/lesson, (3) re-learn the invariant or contract, (4) fix independently and add a regression, (5) solve a different unassisted case, (6) rerun the gate, (7) schedule retention. Keep failure history and actual measurements. If an instructional claim or missing contract blocks verification, record a source/content blocker separately from a learner failure. Do not pass a critical correctness error with a high aggregate score.

### 10.1 Integrated project progression

Start Module 00's `01-algorithm-toolkit-and-benchmark.md` with a small contract and baseline. Add sequence, search, structure, graph and paradigm components as their gates pass. Each project must have input and output contracts, independent oracle where feasible, correctness and complexity notes, boundary tests, reproducible commands and actual benchmark output when measured. Use synthetic bounded input, no secrets, and record runtime and seed. Continue using the toolkit in 38; do not require all its future features at P0. For a chosen specialist project, verify exact workload, relevant owner topics, baseline, quality, latency, memory and failure cases. A teaching algorithm is not automatically a production cache, distributed scheduler or optimized storage/retrieval engine.

## 11. Small dependency-planning laboratory (optional governance utility)

This utility is a small demonstration of how a prerequisite graph can be checked. You can use it now without studying its implementation; graph/topological reasoning is owned by 18. It deliberately refuses unknown pass IDs (the underlying standard-library utility otherwise creates implicit predecessors). It returns any valid order; independent items need not be alphabetically ordered. A valid graph proves only the ordering of declared dependencies, not that the dependency decisions themselves are educationally correct.

**Contract:** finite mapping from unique string pass IDs to tuples of known predecessor IDs. All IDs are supplied explicitly; duplicates in predecessor lists are allowed. No mutation. Unknown IDs raise `ValueError`; a directed cycle raises `CycleError`. Empty graph returns `[]`.

```python
from graphlib import CycleError, TopologicalSorter


def learning_order(prerequisites: dict[str, tuple[str, ...]]) -> list[str]:
    known = set(prerequisites)
    for node, predecessors in prerequisites.items():
        unknown = set(predecessors) - known
        if unknown:
            raise ValueError(f"{node}: unknown prerequisites {sorted(unknown)}")
    return list(TopologicalSorter(prerequisites).static_order())


def respects_dependencies(order, prerequisites):
    if len(order) != len(prerequisites) or set(order) != set(prerequisites):
        return False
    position = {node: i for i, node in enumerate(order)}
    return all(position[d] < position[node]
               for node, ds in prerequisites.items() for d in ds)


graph = {
    "10-basic": (),
    "06": ("10-basic",),
    "11": ("06",),
    "17-heap": ("11",),
    "10-return": ("10-basic", "17-heap"),
}
order = learning_order(graph)
assert respects_dependencies(order, graph)
assert learning_order({}) == []
assert respects_dependencies(learning_order({"A": (), "B": (), "C": ("A", "B")}),
                             {"A": (), "B": (), "C": ("A", "B")})
try:
    learning_order({"A": ("missing",)})
except ValueError:
    pass
else:
    raise AssertionError("missing prerequisite not detected")
try:
    learning_order({"A": ("B",), "B": ("A",)})
except CycleError:
    pass
else:
    raise AssertionError("cycle not detected")
print(" -> ".join(order))
```

Expected output for this chain (unique valid order):

```text
10-basic -> 06 -> 11 -> 17-heap -> 10-return
```

Reasoning: a ready node has no remaining predecessors; marking it processed removes its outgoing prerequisite obligations. Each emitted node is therefore preceded by every declared prerequisite. If unprocessed nodes remain but none are ready, the residual finite graph contains a directed cycle. A typical adjacency-list topological ordering has linear time and storage in the number of nodes and edges, under constant-cost key operations; validation visits all declared predecessor occurrences. Sorting unknown names for the exception can add error-path cost. The code checks finite declared inputs only, not the quality of the learner's evidence. Avoid confusing this with an actual parallel scheduler, which needs resource and execution state.

**Guided practice:** Draw the five-node chain. Replace the predecessor of 06 with `10-return`. Explain the cycle created; restore `10-basic` instead. Add a separate root `05` and a `13` pass depending on it, and explain why multiple valid orders are possible. **Independent practice:** model a four-task dependency graph of your own; test an unknown ID, a disconnected node, a self-cycle and a duplicate predecessor, then explain why ready is not the same as passed. Do not count this optional utility as Module 18 mastery.

## 12. Start and continue checklist

- [ ] Read the README and boundaries; record target route and depth.
- [ ] Verify Python environment and required entry skills independently.
- [ ] Use the complete module register and pass graph to choose a ready pass.
- [ ] Open its exact module README, then SC files in semantic order; preserve names.
- [ ] Verify just-in-time mathematics and owner prerequisites, including preview returns.
- [ ] Record baseline, proof, implementation, tests, costs, independent transfer and retention.
- [ ] Record blockers, deferred electives and actual project requirements; never infer mastery from reading.
- [ ] Complete applicable stage gates and report only verified learning outcomes.

**First learning action:** complete the entry diagnostic, then begin `00-Stage-3-Overview/` and the foundational mathematics bridge. Advance to 01 only when the relevant entry conditions are met. The next stage-level authoring file is `practice-bank-and-progress-tracker.md`; authoring order is separate from learner study order.
