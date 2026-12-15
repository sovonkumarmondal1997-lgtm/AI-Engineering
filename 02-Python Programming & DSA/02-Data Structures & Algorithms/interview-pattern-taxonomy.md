# Interview Pattern Taxonomy

**Parent discipline:** `02-Python Programming & DSA/`  
**Stage:** `02-Data Structures & Algorithms/`  
**Document:** 04/09 — stage-level pattern recognition and selection guide  
**Primary language:** Python  
**Status:** Reviewed working edition; classifications and gates remain subject to stage freeze.

## 1. Purpose, scope and navigation

An algorithmic pattern is a reusable way to organize reasoning about a class of problems. It is not a keyword-to-code lookup table. Two tasks that both mention a subarray can require different algorithms because one asks for a maximum under a monotone constraint and the other asks for an exact signed sum. A pattern is a hypothesis until its assumptions and proof obligations are met.

This document preserves the 46 pattern families in the stage roadmap. The recognition drills and IDs are instructional additions, not new curriculum files, new classifications or actual employer interview questions. The owner modules determine lesson depth. Use this guide during M02, while learning M04–32, and again for mixed transfer in M33–38. It is a navigation and reasoning guide, not a substitute for individual lessons, projects or complete proofs of every variant.

| Companion document | Responsibility |
|---|---|
| [README.md](README.md) | Entry diagnostic, environment and stage operating method |
| [core-advanced-and-specialist-boundaries.md](core-advanced-and-specialist-boundaries.md) | C/A/S/G classification and D0–D4 depth |
| [curriculum-map.md](curriculum-map.md) | Exact module and lesson inventory, project contracts |
| [learning-sequence-and-prerequisite-map.md](learning-sequence-and-prerequisite-map.md) | Dependency-aware execution order |
| [practice-bank-and-progress-tracker.md](practice-bank-and-progress-tracker.md) | Attempt history, independent holdouts and retention |
| [role-wise-dsa-application-map.md](role-wise-dsa-application-map.md) | Role-specific electives and applied workload selection |
| [source-register.md](source-register.md) | Technical source ownership |
| [stage-completion-standard.md](stage-completion-standard.md) | Evidence gates and advancement |

The companion names are planned repository paths; some documents are generated later. Learn core topics to D3, advanced topics to the selected depth, and specialist topics to D1 awareness or D3/D4 when selected. Governance is independently evidenced. A mixed row (e.g. BFS and 0-1 BFS) does not make every variant core. Consult the exact lesson labels in the curriculum map. Do not force advanced or specialist work before prerequisite completion.

## 2. Problem-solving protocol: from prompt to defensible solution

1. Restate the task. Specify input domain, output shape, ordering, ties, whether mutation is allowed, and whether the task requires one answer, all answers, a count, a decision or an optimum. Ask about sortedness, duplicates, negative values, numeric width, graph direction/weights, online updates and memory limits.
2. Build examples. Include one ordinary instance, one smallest instance and one adversarial instance. Clarify invalid-input handling separately from valid edge cases.
3. Derive a simple correct baseline. Enumerate all pairs, all ranges, all feasible choices, or use a straightforward simulation. State why it covers the answer space. Keep it for differential testing on small inputs.
4. Identify the bottleneck. Count work; distinguish repeated scans, repeated state computation, sorting, searching, copying and output size. Do not optimize before identifying the required operation mix.
5. Choose a candidate pattern using the decision guide below. State the structural property that makes it valid, such as sorted order, nested feasible sets, a DAG, or a safe exchange argument.
6. Prove that the optimized method preserves correctness and terminates. Explain what is stored, what can be discarded, and what the state means. Try a counterexample before writing the optimized code.
7. Implement in Python, dry-run and test. Compare with an independent oracle on bounded inputs and add regression cases. Use explicit constraints and cost models.
8. Explain time and auxiliary space, including preprocessing, recursion, result size, integer cost and data-structure overhead. Separate expected, worst-case and amortized statements.
9. Transfer to a changed task. If one assumption changes, derive a new solution rather than insisting on the old pattern. Record assistance honestly; give a correct partial baseline when optimization is uncertain.

```text
Contract → baseline → bottleneck → candidate pattern
                                  ↓
                 preconditions + proof + counterexample
                    ↓ valid                  ↓ invalid
                implement/test           revise choice
                    ↓
             complexity + new constraint + evidence
```

### 2.1 First-pass decision guide

| Question about the problem | Patterns to investigate | Before committing |
|---|---|---|
| Repeated membership or equality? | Hash, sort + scan, ordered tree | Hashability, order, worst-case constraints |
| Contiguous sequence? | Prefix, window, monotonic deque, Kadane | Static vs updates; signed vs nonnegative; exact vs threshold |
| Sorted data or monotone yes/no predicate? | Two pointers, binary search, sort + scan | Prove safe elimination or monotonicity |
| Repeated smallest/largest candidate? | Heap, selection, full sort | Need all order, top-k, ties, deletions, stream? |
| Nested, hierarchical or connected state? | Stack, tree, graph traversal, DSU | Direction, cycles, edge weights, identity |
| Enumerating assignments or optimum? | Backtracking, greedy, DP, split search | Valid prune, safe exchange, complete state and transition |
| Repeated range updates/queries? | Prefix/difference, Fenwick, segment, sparse table | Online vs offline, algebra, memory |
| String search or shared prefixes? | Trie, KMP/Z, rolling hash, automaton | Exact vs approximate, alphabet, normalization |
| Data exceeds RAM or accuracy can be traded? | External algorithms, sketches, ANN | Error tolerance, I/O, quality metric and exact reference |
| Dependency or resource constraints? | DAG, priority queues, scheduling, optimization | Feasibility, fairness, capacity, policy, failure model |

Signals are not exclusive. Sorting may destroy original index order; a heap may be worse than sorting when all elements must be returned; a greedy feasibility test inside binary search requires two separate proofs.

## 3. Pattern families — recognition, proof and transfer

The following cards use the original family names and module IDs. `n,m` denote sequence sizes (or pattern length where stated), `V,E` graph vertices/edges, `k` window/heap size, `W` numeric capacity, `h` height, `K` integer key range, `R` candidate count, `q` query count, `d` digits or vector dimensions, and `N` total records. All arithmetic, comparison and hashing costs are unit-cost only for suitably bounded keys and values; expected hashing is not a worst-case guarantee. Auxiliary space excludes the input and returned result but includes the call stack, scratch buffers and retained state. Output storage and preprocessing are reported separately where relevant. For each family, attempt the drill before the reference and then the changed constraint independently.

### 3.1 Sequence, search, sorting and interval patterns

#### PT-01 — Linear scan, frequency, hash lookup (04)

- **Recognition and mechanism:** Membership, duplicates, pair complement, one-pass aggregation.
- **Reject or change approach when:** Unhashable keys, collisions, order constraints; sort or tree.
- **Cost and proof obligation:** Expected Θ(n) full frequency scan, O(u) auxiliary for u distinct keys under expected constant hash operations; existence search may exit earlier. Plain scan needs O(1) auxiliary. Invariant: seen prefix.
- **Worked recognition drill:** [4,1,4] has frequency 4:2, 1:1; store counts by key rather than rescan.
- **Independent transfer and mastery check:** Change the task to first repeated ID in arrival order; test [3,3] and [3]. Explain why storing only earlier IDs avoids a self-pair.

#### PT-02 — In-place compaction/partition (04,06,10)

- **Recognition and mechanism:** Mutable array, write accepted values; three-way partition.
- **Reject or change approach when:** Immutable input, stable ordering required but partition unstable; copy/merge.
- **Cost and proof obligation:** Θ(n) time, O(1) extra for simple compaction/partition; partition regions maintained.
- **Worked recognition drill:** [0,2,0,3] compacts to valid prefix [2,3] of length 2; write index never exceeds read index.
- **Independent transfer and mastery check:** Require stable partition of all elements instead of removal; show why an arbitrary swap can change order. Check multiset and relative order.

#### PT-03 — Index placement/marking (04)

- **Recognition and mechanism:** Values bounded to matching index domain.
- **Reject or change approach when:** Arbitrary integers, no mutation; hash set.
- **Cost and proof obligation:** O(n) swaps for correct placement variant, constant extra; each swap fixes position or detects duplicate.
- **Worked recognition drill:** For [2,1,3] with values 1..n, swap 2 into position 1, giving [1,2,3].
- **Independent transfer and mastery check:** With [2,2], guard against swapping equal values forever; find missing values by an independent set oracle.

#### PT-04 — Majority voting / Kadane (04)

- **Recognition and mechanism:** Strict majority; max nonempty contiguous sum.
- **Reject or change approach when:** No majority: verify second pass; empty/all-negative initialization.
- **Cost and proof obligation:** Θ(n), O(1); cancel differing pairs; Kadane best ending here.
- **Worked recognition drill:** [2,1,2,2] has strict majority 2; on [-4,-2,-5] maximum nonempty subarray sum is -2, not 0.
- **Independent transfer and mastery check:** Remove the majority promise and check [1,2,3]; then implement nonempty Kadane and compare every subarray.

#### PT-05 — Prefix/suffix, difference (05,13,25)

- **Recognition and mechanism:** Static range sums, offline additive updates, products.
- **Reject or change approach when:** Frequent online updates → Fenwick/segment; zeros preclude division.
- **Cost and proof obligation:** Θ(n) build, Θ(1) sum query; Θ(n) extra; P[r]−P[l].
- **Worked recognition drill:** For [3,-1,4], prefix array [0,3,2,6] gives sum [1,3) = 3.
- **Independent transfer and mastery check:** Change one element online before each query; compare rebuilding with a dynamic tree. For offline [1,3) += 2, trace endpoint differences.

#### PT-06 — Prefix+hash/remainder/XOR (05,28)

- **Recognition and mechanism:** Count subarrays with exact property, including negatives.
- **Reject or change approach when:** Noncontiguous subsequence; wrong update order counts zero-length.
- **Cost and proof obligation:** Expected Θ(n) full prefix-frequency scan under expected constant hash operations; O(n) auxiliary. Count earlier prefixes only.
- **Worked recognition drill:** [1,-1,1] has three nonempty subarrays of sum 1; earlier prefix multiplicity matters.
- **Independent transfer and mastery check:** Count target zero in [0,0]: result 3, not 5. Replace addition by XOR and derive the complement identity.

#### PT-07 — Two pointers (06)

- **Recognition and mechanism:** Sorted pair, merge, stable write index.
- **Reject or change approach when:** Unsorted opposing search; hash or sort with cost.
- **Cost and proof obligation:** O(n) sorted pair scan (worst-case Θ(n)), Θ(n+m) full merge with lengths n,m; output excluded, O(1) auxiliary for simple scan/merge into separate output; discarded candidates proved irrelevant.
- **Worked recognition drill:** In sorted [1,3,5,9], target 8: 1+9 too large, move right; 1+5 too small, move left; 3+5 succeeds.
- **Independent transfer and mastery check:** Unsorted [4,1,2], target 6: the ordinary opposing-pointer scan may work accidentally, so construct a failing case such as [3,1,4,2], target 7. Use a pair oracle and justify every discard.

#### PT-08 — Fast/slow (06,11)

- **Recognition and mechanism:** Cycle on deterministic successor, midpoint.
- **Reject or change approach when:** General branching graph → DFS; compare node identity.
- **Cost and proof obligation:** O(n), O(1) on finite list/functional path; relative step modulo cycle.
- **Worked recognition drill:** For links A→B→C→B, the two walkers meet inside the cycle; the entry is B.
- **Independent transfer and mastery check:** Replace links with a branching graph; explain why one successor is insufficient. Test an acyclic chain and self-loop by node identity.

#### PT-09 — Fixed / variable window (07)

- **Recognition and mechanism:** Contiguous range, incrementally maintained aggregate, monotone validity.
- **Reject or change approach when:** Negative values can break sum monotonicity; prefix-hash or specialized deque.
- **Cost and proof obligation:** O(n) with monotone pointer movement and constant-time aggregate updates (expected for hashing); memory depends on maintained state, not always O(1).
- **Worked recognition drill:** Window size 2 over [2,1,4]: sums 3,5 by subtracting outgoing 2 and adding 4.
- **Independent transfer and mastery check:** Find the longest sum-at-most-3 window of [4,-3,2]; a shrink-on-excess policy loses the length-3 answer. Derive an alternative under the actual constraints.

#### PT-10 — At-most to exactly (07)

- **Recognition and mechanism:** Count integer threshold property with nested feasible sets.
- **Reject or change approach when:** No nested sets; compute direct count.
- **Cost and proof obligation:** difference of two valid at-most counters; O(n) for each linear counter.
- **Worked recognition drill:** [1,2,1] has six subarrays with at most 2 distinct values; three have at most 1, so exactly 2 has count 3.
- **Independent transfer and mastery check:** For k=0, no nonempty subarray has exactly 0 distinct values; define negative thresholds as zero and test the subtraction.

#### PT-11 — Binary search / answer search (08)

- **Recognition and mechanism:** Sorted keys, monotone predicate.
- **Reject or change approach when:** Nonmonotone, duplicates in rotated search may degrade.
- **Cost and proof obligation:** O(log(n+1)) comparisons, O(1) auxiliary for iterative lower bound; answer search O(log(R+1) × predicate cost) for a finite integer range of R candidates (plus constant setup).
- **Worked recognition drill:** On [1,2,2,4], first index with value ≥2 is 1.
- **Independent transfer and mastery check:** Search for minimum capacity to ship a fixed ordered list within D days; prove increasing capacity cannot increase required days before coding. Compare small cases by exhaustive capacities.

#### PT-12 — Merge, quicksort, selection (10)

- **Recognition and mechanism:** Ordering, inversion count, kth item.
- **Reject or change approach when:** Unstable quicksort; quadratic worst-case bad pivots; heap for stream.
- **Cost and proof obligation:** mergesort Θ(n log n), O(n) scratch; randomized quickselect expected Θ(n), worst Θ(n²), implementation-dependent stack.
- **Worked recognition drill:** Merge [1,4] and [2,3] by taking the smaller head: [1,2,3,4].
- **Independent transfer and mastery check:** Find rank 2 without sorting the whole input; compare repeated minimum, sort, heap and partition. Test duplicates and adversarial pivot choices.

#### PT-13 — Counting/radix/bucket (10)

- **Recognition and mechanism:** Bounded integer keys or digit structure/distribution.
- **Reject or change approach when:** Huge key range or poor bucket distribution.
- **Cost and proof obligation:** Stable counting sort Θ(n+K) time, O(n+K) storage including output (O(K) counters); radix d passes Θ(d(n+K)) under digit model. Bucket sort requires a distribution and per-bucket sorting policy.
- **Worked recognition drill:** Counting keys [2,0,2,1] in 0..2 gives counts [1,1,2], then [0,1,2,2].
- **Independent transfer and mastery check:** Change keys to [0,10**9] and explain why allocating the entire key range is wasteful. Check stability with labelled equal keys.

#### PT-14 — Matrix/grid and simulation (13,18)

- **Recognition and mechanism:** 2D neighbors, boundaries, transition steps.
- **Reject or change approach when:** Aliasing rows, synchronous updates overwritten; copy.
- **Cost and proof obligation:** Θ(rows×cols) scan; simulation per-step cost; grid BFS O(cells) for bounded degree.
- **Worked recognition drill:** A 2×2 grid has four cells and each cell has at most four orthogonal neighbors.
- **Independent transfer and mastery check:** Synchronous rule: each cell takes its left neighbor's old value; [1,0,0] with left boundary zero becomes [0,1,0], not an in-place all-zero result. Verify rectangular and thin grids.

#### PT-15 — Interval merge/sweep/compression (14)

- **Recognition and mechanism:** Overlap, endpoints, resource allocation.
- **Reject or change approach when:** Ambiguous closed/half-open tie; weighted selection different.
- **Cost and proof obligation:** O(n log n) sorting then O(n) sweep, active-count invariant.
- **Worked recognition drill:** Half-open bookings [1,3) and [3,4) need one room, not two.
- **Independent transfer and mastery check:** Change to closed intervals and decide tie order. For compressed coordinates 1 and 100, ranks differ by 1 but real positions differ by 99.

### 3.2 Abstract data structures

#### PT-16 — Linked transformations (11)

- **Recognition and mechanism:** Node reorder/reverse/splice.
- **Reject or change approach when:** Lose next link, equality not identity; draw pointers.
- **Cost and proof obligation:** O(n) traversal, O(1) extra for iterative reversal; maintain reversed prefix.
- **Worked recognition drill:** A→B→C becomes C→B→A by saving next before overwriting a link.
- **Independent transfer and mastery check:** Reverse only an interior span and preserve external links; verify identities, length and no unintended cycles.

#### PT-17 — Stack / parsing (12)

- **Recognition and mechanism:** Nesting, last unmatched item.
- **Reject or change approach when:** Wrong grammar or tokens; parser with defined precedence.
- **Cost and proof obligation:** O(n) basic delimiter validation, O(n) stack; unmatched-prefix invariant.
- **Worked recognition drill:** For ([)] the closing parenthesis conflicts with the last unmatched '['.
- **Independent transfer and mastery check:** Decide whether ordinary text is ignored or rejected; build tests for empty, premature closing and unclosed nesting. Expression evaluation additionally needs grammar and precedence.

#### PT-18 — Monotonic stack/deque (12,28)

- **Recognition and mechanism:** Next greater, range extrema, expired candidates.
- **Reject or change approach when:** Tie/expiry handling, arbitrary deletion.
- **Cost and proof obligation:** amortized O(n) total, O(n) worst auxiliary (window deque O(k)); each index enters/leaves once.
- **Worked recognition drill:** For [3,1,2] and k=2, maxima [3,2]; 1 is dominated when 2 arrives.
- **Independent transfer and mastery check:** Return the index of the earliest maximum rather than value; adjust equal-value removal and check [5,5,4] with k=2.

#### PT-19 — Tree DFS/BFS/BST (15)

- **Recognition and mechanism:** Hierarchy, subtree or ordered keys.
- **Reject or change approach when:** Skewed height, duplicate rules, recursion depth.
- **Cost and proof obligation:** O(n) visit; recursive binary-tree DFS O(h) stack, BFS O(width) queue; BST search O(h), balanced h=O(log n) for n≥2.
- **Worked recognition drill:** Tree root 2, children 1 and 3: inorder [1,2,3]; level order [2,1,3].
- **Independent transfer and mastery check:** Insert sorted keys into an ordinary BST, producing a chain; contrast h with log n and design an iterative traversal for deep input.

#### PT-20 — Trie / compressed trie (16)

- **Recognition and mechanism:** Repeated prefix queries, word search.
- **Reject or change approach when:** Huge sparse alphabet overhead, arbitrary substring.
- **Cost and proof obligation:** O(L) typical hash-child lookup for key length L; space by distinct prefixes/representation.
- **Worked recognition drill:** Insert car and cart; prefix car matches both, but only two terminal nodes are words.
- **Independent transfer and mastery check:** Delete car while preserving cart; compare a query to filtering words with startswith. Explain why substring 'ar' is not a prefix query.

#### PT-21 — Heap / top-k / k-way / median (17)

- **Recognition and mechanism:** Repeated extremum, bounded top-k, ordered streams.
- **Reject or change approach when:** Need full order or arbitrary deletion; sorting/indexed PQ.
- **Cost and proof obligation:** O(n log(k+1)) bounded heap including scanning for k≥1; sorted top-k additionally sorts retained items. K-way merge O(k+N log(k+1)) for k streams and N emitted items, O(k) heap; exact running median with two heaps retains O(n) items.
- **Worked recognition drill:** Keep largest 2 of [4,1,7,6]: a min-heap eventually stores {6,7}.
- **Independent transfer and mastery check:** Return every item tied at kth largest, potentially more than k; decide the contract and whether bounded output is still possible.

#### PT-22 — Composite cache / timestamp map (17,28,32)

- **Recognition and mechanism:** Recency/frequency + lookup, time range.
- **Reject or change approach when:** Stale entries, concurrency, unbounded timestamps, duplicate ties.
- **Cost and proof obligation:** LRU hash+list expected O(1) operations and O(capacity) storage; timestamp lookup O(log(m+1)) in sorted per-key history of m entries, append order required for cheap insertion.
- **Worked recognition drill:** LRU capacity 2: put A,B; get A; put C evicts B.
- **Independent transfer and mastery check:** Test capacity 0, updating existing keys and simultaneous timestamps. Compare to a slow recency model; distinguish a local teaching cache from a thread-safe service.

### 3.3 Graph and network patterns

#### PT-23 — BFS / multi-source / 0-1 BFS (18,24)

- **Recognition and mechanism:** Unit edge cost, nearest source, weights 0/1.
- **Reject or change approach when:** Negative/arbitrary weights → suitable shortest-path method.
- **Cost and proof obligation:** O(V+E) adjacency-list BFS and standard 0-1 BFS with appropriate deque relaxation; O(V) BFS working space, and conservatively O(V+E) for a 0-1 BFS variant retaining duplicate entries; FIFO layer proof for unit edges, deque relaxation for 0/1 costs.
- **Worked recognition drill:** A→B,C; B→D; C→D gives distance to D = 2.
- **Independent transfer and mastery check:** Change edge A→D to cost 9 and A→B→D to cost 2; ordinary BFS minimizes edges, not cost. For 0/1 edges, compare deque relaxation to Dijkstra.

#### PT-24 — DFS / topo / SCC / cuts (18,24)

- **Recognition and mechanism:** Connectivity, DAG dependency, directed SCC, bridges.
- **Reject or change approach when:** Cycle invalidates topo; undirected and directed cycle rules differ.
- **Cost and proof obligation:** O(V+E) standard adjacency-list DFS/Kahn/Tarjan; visited/low-link/indegree invariant.
- **Worked recognition drill:** A→B→C is a DAG with topological order A,B,C.
- **Independent transfer and mastery check:** Add C→A and require cycle reporting, not a partial order claimed valid. Compare directed SCCs to undirected connected components.

#### PT-25 — DSU (18,24)

- **Recognition and mechanism:** Incremental undirected connectivity and Kruskal.
- **Reject or change approach when:** Edge deletion not directly supported; rollback/offline alternatives.
- **Cost and proof obligation:** O(α(V)) amortized per union/find over a sequence after O(V) initialization, using path compression and union by rank/size; O(V) arrays.
- **Worked recognition drill:** Union A,B and B,C: all three share a component.
- **Independent transfer and mastery check:** Remove edge B,C with no alternative connection; a normal DSU cannot undo this arbitrary deletion. Compare each incremental query to BFS.

#### PT-26 — Weighted shortest paths (18,24)

- **Recognition and mechanism:** Edge relaxations, path reconstruction.
- **Reject or change approach when:** Dijkstra invalid for negative edges; negative cycles may make shortest distances undefined.
- **Cost and proof obligation:** Lazy binary-heap Dijkstra O((V+E) log(V+E+1)) time, O(V+E) working space worst case; Bellman-Ford O(VE) relaxations plus initialization; Floyd-Warshall O(V³) time/O(V²) table.
- **Worked recognition drill:** Edges A→B=5, A→C=1, C→B=1: cheapest A→B costs 2.
- **Independent transfer and mastery check:** Add B→C=-3; identify the reachable negative cycle. Explain why finite minimum walk costs on affected vertices cease to exist.

#### PT-27 — A*, bidirectional search (24)

- **Recognition and mechanism:** Heuristic guidance or two frontiers.
- **Reject or change approach when:** Overestimate, inconsistent heuristic without reopen, invalid stopping criterion.
- **Cost and proof obligation:** no universal speedup; prove heuristic admissibility/consistency for chosen implementation.
- **Worked recognition drill:** On a four-neighbor unit grid, Manhattan distance to a goal is a lower bound with no diagonal moves.
- **Independent transfer and mastery check:** Allow cost-1 diagonal movement and show the heuristic may overestimate. Compare result to zero-heuristic Dijkstra; prove valid stopping before bidirectional search.

#### PT-28 — MST / flow / matching (24)

- **Recognition and mechanism:** Connect all vertices cheaply or route capacity/assign.
- **Reject or change approach when:** Directed path cost objective not MST; flow/matching assumptions.
- **Cost and proof obligation:** Kruskal O(V+E log(E+1)) plus DSU work; an MST requires a connected undirected graph (otherwise a forest). Edmonds-Karp O(VE²) under the standard flow model; certify feasible flow and equal-capacity cut.
- **Worked recognition drill:** Triangle edge costs 1,2,4 has MST cost 3.
- **Independent transfer and mastery check:** Ask for a directed source-to-sink flow with capacities instead; a spanning tree solves a different objective. Check feasible flow and a matching cut certificate for maximality.

#### PT-29 — Balanced tree / LCA / Euler tour (24,25)

- **Recognition and mechanism:** Ordered updates, repeated ancestry or subtree queries.
- **Reject or change approach when:** Skewed unbalanced BST; changing tree invalidates static preprocessing.
- **Cost and proof obligation:** balanced search O(log n); binary lifting O(n log n) build/space, O(log n) query on static rooted tree.
- **Worked recognition drill:** In root A with children B,C, and B child D, LCA(D,C)=A.
- **Independent transfer and mastery check:** Change the parent of D after preprocessing; show why the old table can be invalid. Verify queries against parent-chain intersection.

### 3.4 Design paradigms and optimization

#### PT-30 — Recursion / divide and conquer (09,10)

- **Recognition and mechanism:** Smaller independent subproblems, combine.
- **Reject or change approach when:** Overlapping work → memoization; deep stack.
- **Cost and proof obligation:** recurrence-based; merge T(n)=2T(n/2)+Θ(n).
- **Worked recognition drill:** Merge sorting length 4 splits into two length-2 problems, then four singletons.
- **Independent transfer and mastery check:** If subproblems repeat, draw a recursion tree and compare memoization. Count stack depth separately from total calls.

#### PT-31 — Backtracking / constraint search (19)

- **Recognition and mechanism:** Enumerate valid assignments.
- **Reject or change approach when:** Pruning without proof loses solutions; state mutation not restored.
- **Cost and proof obligation:** exponential/output-sensitive; permutations output Θ(n·n!) entries, not constant-cost result.
- **Worked recognition drill:** Subsets of [a,b] are [],[a],[b],[a,b].
- **Independent transfer and mastery check:** Enumerate only subsets with sum target; pruning partial sum above target fails if later numbers can be negative. Compare to exhaustive bitmasks.

#### PT-32 — Greedy / exchange (20)

- **Recognition and mechanism:** Local choice safely extendable to optimum.
- **Reject or change approach when:** [1,3,4] coin denominations, amount 6; choose 4+1+1 vs 3+3.
- **Cost and proof obligation:** interval scheduling O(n log n), exchange proof; each greedy variant requires own proof.
- **Worked recognition drill:** Intervals [0,2),[1,3),[2,4) permit two compatible selections by earliest finish.
- **Independent transfer and mastery check:** Add values 1,100,1 respectively: optimal weighted selection is the middle interval alone. Explain why the unweighted exchange proof fails.

#### PT-33 — DP / memoization / tabulation (21,23)

- **Recognition and mechanism:** Overlapping subproblems + valid decomposition.
- **Reject or change approach when:** Insufficient state, cyclic dependencies, invalid loop order.
- **Cost and proof obligation:** States × transition work when each state is evaluated once; 0/1 knapsack O(nW) time and O(W) auxiliary for n,W≥1 (plus O(n+W+1) setup/validation); pseudo-polynomial in numeric W.
- **Worked recognition drill:** 0/1 items (2,3),(3,4), capacity 5 produce value 7.
- **Independent transfer and mastery check:** One item (2,3), capacity 4 must return 3, not 6. Compare descending update with exhaustive subsets, then change to unlimited items.

#### PT-34 — Advanced DP / game / digit / bitmask (23,28)

- **Recognition and mechanism:** Interval partitions, DAG/tree, subset state, digit constraints, opposing player.
- **Reject or change approach when:** Optimizing transitions without monotonicity; exponential subset states.
- **Cost and proof obligation:** derive per recurrence; e.g. O(n²2^n) for common subset-last DP; not universal.
- **Worked recognition drill:** For visiting n vertices, a subset-last state (mask,last) remembers both visited set and endpoint.
- **Independent transfer and mastery check:** Two paths reach same last vertex with different remaining sets; merging them loses information. Derive a small recurrence and brute-force all permutations for n≤6.

### 3.5 Specialized mathematical, range and string patterns

#### PT-35 — Bitset/XOR/submask (22)

- **Recognition and mechanism:** Fixed domain flags, parity, subset enumeration.
- **Reject or change approach when:** Python negative values without width, arbitrary-precision cost.
- **Cost and proof obligation:** enumeration 2^n masks; all mask/submask pairs 3^n; explicit bit cost if large integers.
- **Worked recognition drill:** Mask 0b101 marks positions 0 and 2; XOR toggles a bit.
- **Independent transfer and mastery check:** Compare the negative integer population count using (-1).bit_count() with a masked 8-bit value (255). Derive a width policy before counting set bits.

#### PT-36 — Fenwick/segment/sparse table (25)

- **Recognition and mechanism:** Mixed updates/queries vs static idempotent ranges.
- **Reject or change approach when:** Invalid algebra, lazy composition, static table on mutable data.
- **Cost and proof obligation:** Point-add/range-sum Fenwick and standard segment tree O(log(n+1)) updates/queries, O(n) storage; static sparse-table minimum O(n log(n+1)) build/space, O(1) nonempty query under unit-cost indexing.
- **Worked recognition drill:** After point increments 5 at 1 and 2 at 3, array [0,5,0,2] has [1,4) sum 7.
- **Independent transfer and mastery check:** Add negative deltas, compare to a list; for static minimum choose sparse table only if updates absent. Test empty range conventions separately for sum/min.

#### PT-37 — Offline/Mo/meet-in-middle (25,28)

- **Recognition and mechanism:** Reorder query batch, split exponential search.
- **Reject or change approach when:** Online constraints or no efficient add/remove; split may not help.
- **Cost and proof obligation:** Mo with block size about √n: O((n+q)√n) pointer moves plus query sorting and output for q queries, assuming cheap updates; meet-in-middle enumerates O(2^(n/2)) subset states for even n (ceil half in general), plus generation details and combination cost.
- **Worked recognition drill:** Offline range queries may be reordered while answers return in original order. Split [1,2,4,8] into two halves to enumerate subset sums.
- **Independent transfer and mastery check:** Require a response before the next query arrives; offline Mo is unavailable. For subset sum, account for matching the two lists, not only generating them.

#### PT-38 — Exact string matching / KMP / Z (26)

- **Recognition and mechanism:** Repeated pattern matching, overlapping prefixes.
- **Reject or change approach when:** Empty pattern undefined until specified; token vs codepoint.
- **Cost and proof obligation:** KMP O(n+m) time, O(m) prefix array (excluding output); fallback preserves longest proper prefix.
- **Worked recognition drill:** Text ababa, pattern aba has matches at 0 and 2; border reuse retains the overlap.
- **Independent transfer and mastery check:** State policy for empty pattern, then compare all positions to a naive startswith oracle on repeated characters and Unicode code points.

#### PT-39 — Rolling hash / automaton / suffix (26)

- **Recognition and mechanism:** Fast candidates, multiple patterns, static text repeated queries.
- **Reject or change approach when:** Hash collision, alphabet/memory overhead.
- **Cost and proof obligation:** rolling hash can be linear candidate scan but exact verification can add cost; Aho-Corasick scan O(n+matches) under constant transition assumptions, construction representation-dependent.
- **Worked recognition drill:** A tiny rolling hash modulo 2 maps distinct one-character integers 1 and 3 to the same value.
- **Independent transfer and mastery check:** Require exact matches; verify candidates or choose KMP. For multiple patterns such as he and she, check overlapping outputs from the automaton.

#### PT-40 — Number theory / geometry (27)

- **Recognition and mechanism:** Divisibility, counting, exact orientation.
- **Reject or change approach when:** Floating precision, noncoprime inverse, degenerate segments.
- **Cost and proof obligation:** Euclid O(1+log min(a,b)) remainder steps for positive integer operands; bit costs differ. Orientation uses a constant number of arithmetic operations, not necessarily constant bit time.
- **Worked recognition drill:** Euclid: gcd(48,18) uses remainders 12,6,0, returning 6.
- **Independent transfer and mastery check:** Check a noncoprime modular inverse (2 mod 4 has none); for orientation test collinear and near-collinear points without assuming exact floats.

#### PT-41 — Randomized/approximation/branch-bound (28)

- **Recognition and mechanism:** Huge exact search, resource tradeoff.
- **Reject or change approach when:** Seed sensitivity, invalid bound, heuristic lacks guarantee.
- **Cost and proof obligation:** state expected/worst bounds and approximation ratio only if proved; compare small exact cases.
- **Worked recognition drill:** A minimization branch with a proven lower bound 12 cannot beat an incumbent 10.
- **Independent transfer and mastery check:** Replace the bound by an unproved prediction; find how it could discard a better candidate. Compare randomized/heuristic results to exact search on small instances.

### 3.6 Applied and specialist engineering patterns

#### PT-42 — Sketches / filters / streaming (29)

- **Recognition and mechanism:** Memory-bounded approximate statistics.
- **Reject or change approach when:** Exact dedup cannot discard on Bloom positive alone; deletion/merge incompatible parameters.
- **Cost and proof obligation:** Specify memory, false-positive/error distribution and data model, not one generic complexity. Standard insertion-only Bloom filters have no false negatives assuming consistent hashes/storage and no deletion.
- **Worked recognition drill:** A Bloom filter positive indicates possible membership; negative rules out membership in a standard insertion-only correctly functioning filter.
- **Independent transfer and mastery check:** Deduplicate payments exactly: confirm positives using exact storage, never discard solely on approximate membership. Test merge compatibility and measure error under a chosen workload.

#### PT-43 — External sorting / indexes / joins (30)

- **Recognition and mechanism:** Dataset exceeds RAM, repeated range/point lookup or matching rows.
- **Reject or change approach when:** Skew, duplicate blow-up, compaction and write amplification.
- **Cost and proof obligation:** block I/O model; include output cardinality and buffer budget; B-tree height not latency SLA.
- **Worked recognition drill:** Two sorted runs [1,4] and [2,3] can be merged sequentially without loading all records.
- **Independent transfer and mastery check:** Join two tables with many repeated keys; output may be quadratic. Account for disk I/O, duplicate cardinality and memory, not just lookup time.

#### PT-44 — Similarity / ANN / sparse retrieval (31)

- **Recognition and mechanism:** Nearest neighbors, ranking or postings.
- **Reject or change approach when:** Metric mismatch, zero vector, recall degradation, data shift.
- **Cost and proof obligation:** exact scan O(Nd) distance work for d-dimensional dense vectors, plus top-k; ANN empirical recall-latency-memory trade-off.
- **Worked recognition drill:** Query (1,0) and vectors (2,0),(0,1): cosine favors the first; Euclidean distances are 1 and sqrt(2), so the first is closer.
- **Independent transfer and mastery check:** Change to vectors (10,0),(1,1): cosine favors first, L2 favors second. Define zero-vector and tie policy; compare approximate top-k to exact ground truth.

#### PT-45 — Beam / top-p / tokenization (31)

- **Recognition and mechanism:** Bounded generation candidates, normalized sampling mass, merge rules.
- **Reject or change approach when:** Beam is heuristic; top-p ties and randomness; no guaranteed global optimum.
- **Cost and proof obligation:** measure candidate expansions and sort/select cost; tokenizer version defines output.
- **Worked recognition drill:** Probabilities [0.6,0.25,0.15], threshold p=0.8: nucleus retains first two then renormalizes.
- **Independent transfer and mastery check:** Change threshold and tie policy; use fixed RNG for reproducible teaching runs. For beam width 1, construct a sequence where locally best token misses best total score.

#### PT-46 — DAG scheduling / queues / token bucket / cache (32)

- **Recognition and mechanism:** Dependencies, capacity, rate budget, reuse.
- **Reject or change approach when:** Cycles, retries, clock errors, starvation, wrong cache key.
- **Cost and proof obligation:** topo O(V+E), heap scheduler operations logarithmic; simulation must measure tail wait and throughput.
- **Worked recognition drill:** DAG A→C, B→C: C waits for both A and B; capacity limits which ready jobs run.
- **Independent transfer and mastery check:** Add retries and a fixed budget; distinguish readiness from admission, avoid double-counting usage, test cycle detection and starvation with a deterministic simulator.

## 4. Owner-module reverse index

Use the [curriculum map](curriculum-map.md) for exact SC and lesson paths. Listed IDs are pattern cross-references, not permission to skip prerequisites. M00–03 and M33–38 provide governance, cost, correctness, Python and assessment support; they are not additional pattern families.

| Module | Pattern families |
|---|---|
| `04-Arrays-Strings-and-Hashing/` | PT-01, PT-02, PT-03, PT-04 |
| `05-Prefix-Suffix-and-Cumulative-Patterns/` | PT-05, PT-06 |
| `06-Two-Pointers-and-Fast-Slow-Patterns/` | PT-02, PT-07, PT-08 |
| `07-Sliding-Window-and-Contiguous-Range-Patterns/` | PT-09, PT-10 |
| `08-Binary-Search-and-Monotone-Feasibility/` | PT-11 |
| `09-Recursion-and-Divide-and-Conquer/` | PT-30 |
| `10-Sorting-Selection-and-Partitioning/` | PT-02, PT-12, PT-13, PT-30 |
| `11-Linked-Lists-and-Pointer-Manipulation/` | PT-08, PT-16 |
| `12-Stacks-Queues-Deques-and-Monotonic-Structures/` | PT-17, PT-18 |
| `13-Matrices-Grids-and-Simulation/` | PT-05, PT-14 |
| `14-Intervals-Sweep-Line-and-Ordered-Collections/` | PT-15 |
| `15-Trees-Binary-Search-Trees-and-Traversal-Patterns/` | PT-19 |
| `16-Tries-Prefix-Trees-and-Compressed-Tries/` | PT-20 |
| `17-Heaps-Priority-Queues-and-Data-Structure-Design/` | PT-21, PT-22 |
| `18-Graphs-BFS-DFS-Union-Find-and-Core-Shortest-Paths/` | PT-14, PT-23, PT-24, PT-25, PT-26 |
| `19-Backtracking-and-Combinatorial-Search/` | PT-31 |
| `20-Greedy-Algorithms-and-Optimization/` | PT-32 |
| `21-Dynamic-Programming-Foundations-and-Core-Patterns/` | PT-33 |
| `22-Bit-Manipulation-and-Bitwise-Algorithms/` | PT-35 |
| `23-Advanced-Dynamic-Programming-and-State-Space-Optimization/` | PT-33, PT-34 |
| `24-Advanced-Graph-Algorithms-and-Tree-Structures/` | PT-23, PT-24, PT-25, PT-26, PT-27, PT-28, PT-29 |
| `25-Range-Query-Data-Structures/` | PT-05, PT-29, PT-36, PT-37 |
| `26-String-Algorithms-and-Text-Search/` | PT-38, PT-39 |
| `27-Math-Number-Theory-Combinatorics-and-Geometry/` | PT-40 |
| `28-Advanced-Problem-Solving-Patterns-and-Hybrid-Algorithms/` | PT-06, PT-18, PT-22, PT-34, PT-37, PT-41 |
| `29-Probabilistic-Streaming-and-Advanced-Data-Structures/` | PT-42 |
| `30-Storage-Engine-Indexing-and-Large-Scale-Data-Algorithms/` | PT-43 |
| `31-Similarity-Search-Retrieval-and-AI-Algorithms/` | PT-44, PT-45 |
| `32-Applied-AI-Agent-Scheduling-and-Resource-Algorithms/` | PT-22, PT-46 |

## 5. Hybrid recognition and escalation

The following combinations are not new universal patterns. Each component must independently satisfy its own assumptions.

| Combination | Why it works | Counterexample or obligation |
|---|---|---|
| Prefix + hash | Subarray sum is the difference between two prefixes; count earlier complements | Negative values invalidate ordinary sum-based shrinking, but do not invalidate this identity |
| Prefix + binary search | Monotone prefix sequence allows boundary search | Signed data can make prefixes nonmonotone |
| Sort + scan | Sorted adjacency or order enables local comparison | Preserve original indices where needed; include sorting cost |
| Binary search + greedy | Monotone answer feasibility narrows range; greedy checks feasibility | Prove both predicate monotonicity and greedy correctness |
| Heap + map | Fast access to best candidate and current version | Stale entries can grow without bound; validate versions and rebuild policy |
| Graph + DP | Topological evaluation of DAG dependencies | A cycle breaks that evaluation order; other DP formulations require their own proof |
| Graph + bitmask | Entire visited subset becomes part of state | Exponential state count; cannot collapse different masks without proof |
| Trie + backtracking | Prune only prefixes that cannot lead to a stored word | Restore board state, retain terminal words, define duplicate reporting |
| Window + monotonic deque | Keep unexpired nondominated extrema | Expire indices, not just values; tie policy changes index output |
| BFS + expanded state | Position plus resources/keys determines future legality | Visited by position alone may discard a feasible path |
| DSU + offline sorted events | Process monotone edge additions or thresholds | Arbitrary deletions require different techniques; return results in original order |
| Meet-in-middle + sort/hash | Combine independent half-subset summaries | Combining work and storage may dominate; preserve witnesses if needed |

### 5.1 Reductions, intractability and heuristics

A reduction transforms one problem into another while preserving the answer in a specified direction (or both directions where necessary). Write the transformation, prove solution correspondence, and count the conversion cost. Similar wording is not a reduction. NP-completeness is a property of a decision problem under a specified reduction framework; it is not a proof that every instance is difficult, nor a proof that no polynomial algorithm exists. An approximation ratio needs a stated objective, domain and proof. Randomized methods need an explicit randomness model and distinction between expected runtime and probability of error. Branch-and-bound is exact only when bounds and pruning are sound and the search completes or otherwise certifies the optimum. Monte Carlo tree search (MCTS) balances exploration and exploitation using sampled outcomes; finite-budget searches need not find the best action. Study these as awareness until the relevant advanced/specialist lessons.

## 6. Mathematical and complexity reasoning laboratory

### 6.1 Growth and cost models

For nonnegative functions, Big-O is an asymptotic upper bound, Big-Omega a lower bound, and Big-Theta a tight bound up to constant factors. For n≥1, 3n≤3n+5≤8n, so 3n+5 is Θ(n). It is also O(n²). A bound alone does not identify best, worst, average, expected or amortized case. Worst-case maximizes over valid inputs of a given size; average-case needs an input distribution; expected cost may average over algorithm randomness; amortized cost averages the total cost over a sequence of operations without needing a probability model.

| Workload | Derivation | Result |
|---|---|---|
| For each i from 0 to n−1, loop j from 0 to i−1 | 0+1+…+(n−1)=n(n−1)/2 | Θ(n²) |
| Double x from 1 until x≥n | 2^t≥n, smallest t=ceil(log2 n), n≥1 | Θ(log n) as n grows |
| Emit all n-element bit vectors | 2^n vectors of n entries | Θ(n·2^n) output work |
| Balanced merge recurrence for powers of 2 | T(n)=2T(n/2)+Θ(n), Θ(n) work per level | Θ(n log n) |
| Decrease-by-one recurrence | T(n)=T(n−1)+Θ(n) | Θ(n²) |
| Append to ideal doubling array | copies 1+2+4+… <2n over n appends from empty | Θ(1) amortized per append |

For n=100,000, n²=10,000,000,000; n log₂ n≈1,660,964. These are model-based operation scales, not elapsed seconds or guarantees of passing an online judge. CPython's actual list resizing differs from an ideal doubling array. For a fixed workload, measure real latency and memory only after correctness is established. Keep raw repetitions, environment, input generation and copy costs; do not compare a measured baseline with a fabricated optimized value.

### 6.2 Proof obligations by family

| Proof technique | How to use it | Failure to detect |
|---|---|---|
| Loop invariant | Define property true before iteration, show initialization, maintenance, postcondition and progress | Merely describing what code does without proving discarded candidates irrelevant |
| Induction | Show base case, decreasing measure and valid recursive combination | Recursion on equal or larger problem, hidden global state |
| Exchange argument | Transform an optimal solution to include the greedy choice without worsening objective | Local benefit alone does not imply globally optimal weighted solution |
| DP state completeness | Define each state, prove every legal solution represented and every transition legal; specify acyclic order | Missing resource/visited state, invalid compressed-row update |
| Graph frontier/relaxation | Prove distance/layer or settled-state property with required edge weights | Using unit-edge proof for arbitrary weighted graph |
| Backtracking completeness | Prove exhaustive disjoint or correctly deduplicated choices and sound pruning | Omitting valid choices, failing to undo mutations |
| Amortized accounting | Bound total operations by charging each candidate insertion/removal or resize | Claiming each deque update is constant worst-case |

Testing can falsify correctness; passing finite tests is not a proof for every input. A proof with an unstated precondition is also insufficient.

### 6.3 Python pitfalls that change the cost model

- A Python list holds references in CPython; slicing copies references in proportion to slice length, and nested mutable objects remain shared. Front insertion/deletion shifts elements. Prefer a deque for FIFO operations; middle indexing is not constant-time random access in general.
- Hash containers are usually efficient for bounded hashable keys, not guaranteed worst-case constant lookup. Expensive equality or custom hashing changes costs. Never use hash equality as proof of exact object equality.
- `bisect_left` returns an insertion position, not a membership assertion; `insort` still incurs list shifting. `heapq` supports a min-heap interface in Python 3.13; a heap's internal order is not a globally sorted list. Add deterministic tie breakers for unorderable payloads.
- `sorted` returns a new list; `list.sort()` mutates and returns `None`. Stable sorting preserves relative order of equal-key items; in-place API does not imply constant auxiliary space.
- Python integers are arbitrary precision; bit operations and arithmetic on growing values are not universally constant cost. Negative bitwise operations behave as though sign-extended; apply an explicit mask for a fixed-width contract.
- Recursion uses stack space and has a runtime limit. Use explicit stacks for unbounded-depth teaching inputs; do not raise the limit blindly. Unbounded memoization can retain many states. Shallow object-size reports are not whole-process memory.

## 7. Worked Python recognition laboratory

The representative examples below are drawn from the roadmap's reference toolkit and retained for this guide. They cover core and advanced recognition, not every specialist implementation. Use finite sequences of bounded integers unless stated. Graph vertices are hashable, adjacency values finite and edges unweighted; absent adjacency means no outgoing edges. Knapsack uses a replayable finite sequence of positive integer weights and integer values, nonnegative integer capacity; choosing nothing is allowed. Top-k accepts a finite iterable of mutually comparable values (exclude NaN), integer k≥0; duplicates count individually. Lower bound requires sorted input. The examples do not perform full type validation for inputs outside their documented domains.

### 7.1 Trace before implementing

| Example | Trace and expected outcome |
|---|---|
| Pair existence, [2,7,11,15], target 9 | Seen {} → {2}; at 7 complement 2 is present → True. [3] cannot pair with itself, [3,3] can. |
| Signed subarray count, [1,-1,1], target 1 | Prefixes 0,1,0,1; contributions 1,0,2 → 3. Initialize count of prefix zero to 1. |
| Lower bound, [1,2,2,4], target 2 | [0,4) → [0,2) → [0,1) → [1,1); return 1. Empty returns 0; absence still returns an insertion index. |
| Sliding maximum, [1,3,2,5], k=2 | Emit 3,3,5; maintain indices in increasing order and candidate values in decreasing order. |
| BFS, A→B,C and B,C→D | Queue [A] → [B,C] → [C,D] → [D] → []; distances 0,1,1,2. Mark before enqueue. |
| 0/1 knapsack (2,3),(3,4),(4,5), W=5 | Initial [0,0,0,0,0,0]; after first [0,0,3,3,3,3]; after second [0,0,3,4,4,7]; after third [0,0,3,4,5,7]; optimum 7. |
| Top-k, [7,2,9,9,1], k=3 | Keep best 3 by min-heap, return sorted [9,9,7]; k=0 returns []. |
| Fenwick n=4, add(1,5), add(3,2) | Internal 1-based updates touch 2,4 and then 4; prefix(4)−prefix(1)=7. Each internal block length is lowbit(i). |

### 7.2 Reference implementation

Save this block as `dsa_examples.py` in a scratch directory outside the curriculum file inventory. It is a local learning exercise, not a new mandated curriculum path. First try to derive the solution yourself.

```python
from bisect import bisect_left
from collections import deque, Counter
from heapq import heappush, heapreplace
from itertools import product, combinations
from random import Random

def pair_brute(a, target):
    return any(a[i]+a[j]==target for i in range(len(a)) for j in range(i+1,len(a)))

def pair_hash(a, target):
    seen=set()
    for x in a:
        if target-x in seen:
            return True
        seen.add(x)
    return False

def lower_bound(a, target):
    lo,hi=0,len(a)
    while lo<hi:
        mid=(lo+hi)//2
        if a[mid]<target:
            lo=mid+1
        else:
            hi=mid
    return lo

def subarray_count(a,target):
    counts={0:1}
    prefix=answer=0
    for x in a:
        prefix+=x
        answer+=counts.get(prefix-target,0)
        counts[prefix]=counts.get(prefix,0)+1
    return answer

def subarray_brute(a,target):
    answer=0
    for i in range(len(a)):
        total=0
        for j in range(i,len(a)):
            total+=a[j]
            answer+=total==target
    return answer

def window_max(a,k):
    if not 1<=k<=len(a):
        raise ValueError('k must be between 1 and len(a)')
    q=deque()
    out=[]
    for i,x in enumerate(a):
        while q and q[0]<=i-k:
            q.popleft()
        while q and a[q[-1]]<=x:
            q.pop()
        q.append(i)
        if i>=k-1:
            out.append(a[q[0]])
    return out

def bfs_dist(graph,start):
    dist={start:0}
    q=deque([start])
    while q:
        u=q.popleft()
        for v in graph.get(u,()):
            if v not in dist:
                dist[v]=dist[u]+1
                q.append(v)
    return dist

def knapsack(items,capacity):
    # Nonnegative integer capacity; positive integer weights; may skip items.
    if capacity<0 or any(w<=0 for w,v in items):
        raise ValueError('invalid capacity or weight')
    dp=[0]*(capacity+1)
    for w,v in items:
        for c in range(capacity,w-1,-1):
            dp[c]=max(dp[c],dp[c-w]+v)
    return dp[capacity]

def top_k(values,k):
    if k<0:
        raise ValueError('k must be nonnegative')
    if k==0:
        return []
    heap=[]
    for x in values:
        if len(heap)<k:
            heappush(heap,x)
        elif x>heap[0]:
            heapreplace(heap,x)
    return sorted(heap,reverse=True)

class Fenwick:
    def __init__(self,n):
        if n<0:
            raise ValueError('negative size')
        self.n=n
        self.bit=[0]*(n+1)
    def add(self,i,delta):
        if not 0<=i<self.n:
            raise IndexError(i)
        i+=1
        while i<=self.n:
            self.bit[i]+=delta
            i+=i & -i
    def prefix(self,end):
        if not 0<=end<=self.n:
            raise IndexError(end)
        result=0
        while end:
            result+=self.bit[end]
            end-=end & -end
        return result
    def range_sum(self,l,r):
        if not 0<=l<=r<=self.n:
            raise IndexError((l,r))
        return self.prefix(r)-self.prefix(l)
```

### 7.3 Correctness, complexity and edge-case review


| Example | Correctness reasoning and edge conditions | Time / auxiliary space |
|---|---|---|
| `pair_brute` / `pair_hash` | Brute force checks distinct indices i<j. Hash keeps exactly earlier values; if complement exists, pair is valid, and every possible earlier pair checked when second arrives. Empty/singleton returns False; duplicates permitted. | Worst brute Θ(n²), O(1) aux; hash expected O(n), O(n) aux, adversarial hash may degrade. |
| `lower_bound` | All indices below lo have value < target, all at/above hi ≥ target. Each iteration shrinks hi−lo. Return insertion index, not membership guarantee. Input sorted; empty returns 0. | O(log(n+1)) comparisons for n≥1 (constant work at n=0), O(1) extra. |
| `subarray_count` / `subarray_brute` | Counts include empty prefix; for each end, earlier prefix p−target defines precisely a nonempty matching subarray. Update map after counting. Oracle accumulates sums for every start/end. | Expected O(n) time O(n) space; oracle Θ(n²) time O(1) aux. |
| `window_max` | Deque contains unexpired indices with decreasing values; a removed smaller/equal candidate is dominated by newer value. Front max, each index inserted/removed at most once. Invalid k raises ValueError. | O(n) total, O(k) aux plus O(n−k+1) returned list. |
| `bfs_dist` | FIFO explores unit-edge distances nondecreasing; first discovery minimal distance. Mark before enqueue. Missing adjacency means no outgoing edges; source treated as vertex. Return reachable map only. | O(Vr+Er) reachable adjacency traversal with usual hash assumptions; O(Vr) queue and output map. |
| `knapsack` | After each item dp[c] best value using processed items at capacity c. Descending update reads previous-item state for c−w; skip option preserves valid optimum. Positive weights, finite replayable items. | O(n(W+1)+W+1) time including validation and allocation (conventionally O(nW) for n,W≥1), O(W+1) aux; pseudo-polynomial. |
| `top_k` | Maintain largest min(k,seen) items, root weakest candidate; replace only if stronger. k=0 returns empty; k>n returns all sorted descending. | O(n log(k+1)+min(n,k) log(min(n,k)+1)) time for k≥1 including returned sort; O(min(n,k)) storage, output of same order. |
| `Fenwick` | Internal 1-based block size lowbit(i), update visits blocks containing point, prefix partitions disjoint blocks, range subtraction. Empty range zero; invalid indexes raise IndexError. | Initialization Θ(n+1), O(n+1) storage; O(log(n+1)) update/query under bounded arithmetic. |


### 7.4 Reproducible tests

Save the following as `test_dsa_examples.py` beside the implementation. Use `python test_dsa_examples.py` (or `python3` where appropriate). Run without `-O` so assertions remain enabled. The tests use exhaustive small arrays, direct reference operations, a relaxation-based graph oracle, exhaustive item subsets and randomized range updates with seed 42. Exception cases are included. These are demonstration tests, not learner holdouts; the expected output and test generator are public. For an independent gate, use fresh evaluator-selected tasks.

```python
from dsa_examples import *
import platform,sys
ncheck=0
def check(condition):
    global ncheck
    assert condition
    ncheck+=1
for n in range(6):
    for a in product(range(-2,3),repeat=n):
        for target in range(-4,5):
            check(pair_brute(a,target)==pair_hash(a,target))
            check(subarray_brute(a,target)==subarray_count(a,target))
            check(lower_bound(sorted(a),target)==bisect_left(sorted(a),target))
        for k in range(1,n+1):
            check(window_max(a,k)==[max(a[i:i+k]) for i in range(n-k+1)])
        for k in range(n+2):
            check(top_k(a,k)==sorted(a,reverse=True)[:k])
rng=Random(42)
for _ in range(200):
    n=rng.randrange(1,10)
    g={i:[j for j in range(n) if rng.random()<.25] for i in range(n)}
    dist={0:0}
    for _ in range(n-1):
        for u in g:
            if u in dist:
                for v in g[u]:
                    dist[v]=min(dist.get(v,float('inf')),dist[u]+1)
    check(bfs_dist(g,0)==dist)
    items=[(rng.randrange(1,6),rng.randrange(-2,10)) for _ in range(n)]
    cap=rng.randrange(12)
    best=max(sum(v for w,v in subset) for r in range(n+1) for subset in combinations(items,r) if sum(w for w,v in subset)<=cap)
    check(knapsack(items,cap)==best)
    f=Fenwick(n); a=[0]*n
    for _ in range(20):
        i=rng.randrange(n); delta=rng.randrange(-5,6);f.add(i,delta);a[i]+=delta
        for l in range(n+1):
            for r in range(l,n+1):
                check(f.range_sum(l,r)==sum(a[l:r]))
for fn,args,err in [(window_max,([],1),ValueError),(knapsack,([(0,1)],1),ValueError),(top_k,([], -1),ValueError),(Fenwick(0).add,(0,2),IndexError),(Fenwick(3).range_sum,(2,1),IndexError)]:
    try:fn(*args)
    except err:check(True)
    else:raise AssertionError('exception expected')
print(platform.python_implementation(),sys.version.split()[0],platform.system(),platform.machine())
print('Successful assertions:',ncheck)
print('Examples:',pair_hash([2,7,11,15],9),lower_bound([1,2,2,4],2),subarray_count([1,-1,1],1),window_max([1,3,2,5],2),bfs_dist({'a':['b','c'],'b':['d'],'c':['d']},'a'),knapsack([(2,3),(3,4),(4,5)],5),top_k([7,2,9,9,1],3))
f=Fenwick(4);f.add(1,5);f.add(3,2); print('Fenwick:',f.range_sum(1,4))
```

## 8. Guided-to-independent practice and assessment

### 8.1 Progression

Start with M01–03 cost, proof and Python skills. In the first pass study linear scans, hash maps, static ranges and search, followed by recursion, sorting basics and queue/stack basics as prerequisites permit. Then move through sequence patterns, linked lists, trees, heaps, graphs and paradigms. Use the sequence map for split module passes: heapsort after heap basics; graph weighted search after priority queues; trie combinations after backtracking/bitwise prerequisites. Advanced and specialist branches are chosen after required foundations, not by difficulty labels. Practice mixed untagged prompts after each core family; keep M37 records from the first attempt and use M33–38 integration gates later.

For every applicable pattern, follow the same progression: explain the mechanism in your own words → dry-run the worked drill → derive a baseline → implement and compare → construct the counterexample → solve a changed task without a pattern label → complete a delayed check. For D1 awareness, explain the concept and failure case without requiring code. D2 is guided implementation with tests; D3 requires independent derivation, proof, tests and transfer; D4 adds workload-based trade-offs and measured evidence.

### 8.2 Untagged transfer set (original practice prompts)

Do not read the reasoning key until you have attempted each question. These tasks are not claimed to be unique, external interview questions or independent holdouts after you have viewed the key.

| ID | Task and constraints |
|---|---|
| TX01 | Given arrival-order IDs, determine whether any two distinct records sum to a target; then require original index pairs, including duplicates. |
| TX02 | Count nonempty contiguous ranges summing to zero in an integer sequence containing positive and negative numbers. |
| TX03 | Given a sorted array with duplicates, find the first index containing x, or -1 if absent. |
| TX04 | Given nonnegative job sizes in order, find the minimum daily capacity to finish within D days without splitting jobs; D≥1 and at least one job. |
| TX05 | Return the earliest index of the maximum in every length-k window, 1≤k≤n. |
| TX06 | Given a finite directed graph, find minimum edge count to every reachable vertex; now edge weights become 0 or 1. |
| TX07 | Given tasks and precedence edges, return any valid execution order or report a cycle; then constrain workers to two concurrent jobs. |
| TX08 | Choose compatible half-open intervals to maximize count; then maximize total value instead. |
| TX09 | Select items of positive integer weight at most once under capacity W; now each item may be used repeatedly. |
| TX10 | Maintain signed counters with online point changes and half-open range-sum queries; then remove all updates. |
| TX11 | Locate all overlapping occurrences of a nonempty substring; then process a set of patterns. |
| TX12 | Under a memory budget, retrieve k approximate nearest vectors; specify exact ground truth, metric and acceptable error. |

### 8.3 Reasoning key (read after attempting)

| ID | Candidate and obligation |
|---|---|
| TX01 | PT-01 hash earlier values; for all pairs keep lists of earlier indices; account for potentially quadratic output. |
| TX02 | PT-06 prefix frequencies, initial zero, query before update; all-zero array length n gives n(n+1)/2. |
| TX03 | PT-11 lower bound, then check index in range and equality; do not return arbitrary duplicate. |
| TX04 | PT-11 + PT-32 greedy feasibility: pack longest feasible prefix each day, which minimizes days for fixed capacity under the stated order and nonnegative sizes; feasibility monotone in capacity. |
| TX05 | PT-18 monotonic deque; remove strictly smaller values to retain earlier equal maxima until expiry. |
| TX06 | PT-23 BFS for unit edges; switch to 0-1 BFS with relaxation and deque order, not ordinary visited-once BFS. |
| TX07 | PT-24 topological order with cycle check; PT-46 resource-aware scheduling needs task durations, policy and capacity, not just an ordering. |
| TX08 | PT-32 earliest finish for unweighted count; weighted case requires separate DP/optimization proof. |
| TX09 | PT-33 descending capacity for 0/1; ascending for unlimited positive weights; compare small enumeration. |
| TX10 | PT-36 dynamic Fenwick or segment tree; PT-05 static prefix for no updates; choose half-open convention. |
| TX11 | PT-38 KMP/Z with overlap handling; PT-39 automaton for multiple patterns, include output size. |
| TX12 | PT-44 exact distance scan as reference, ANN as candidate; evaluate recall@k with deterministic tie policy, latency and memory on the same workload. |

### 8.4 Evidence and interview defense

Use the existing `00-Shared_Standards_and_Templates/pattern-recognition-and-counterexample-template.md`, `algorithm-template-and-correctness-proof-template.md`, `complexity-and-constraint-analysis-template.md`, `brute-force-oracle-and-differential-testing-template.md` and `interview-mock-scorecard-template.md` within the shared templates directory. Use the practice tracker and stage completion standard for actual evidence, not this taxonomy as a parallel grading system.

For each attempt, record problem ID and exact contract, candidate pattern and rejected alternative, constraints, baseline, proof, counterexample, time and auxiliary/output space, tests and reproduction command, assistance, result, fresh transfer and delayed review. A suggested oral defense order is: state contract → demonstrate baseline → show bottleneck → justify optimized choice → prove it → implement/test → state cost → discuss changed constraint. A correct partial baseline is useful evidence but not an automatic mastery pass. No AI/hints for independent attempts and holdouts; follow the actual assessment permissions. Do not infer hiring probability from pattern coverage.

## 9. Engineering transfer and scope boundaries

| Workload | Pattern candidates | Engineering obligations beyond DSA |
|---|---|---|
| Backend cache and job queues | Hashing, list, heap, LRU, DAG | Concurrency, TTL semantics, consistency, observability and backpressure |
| Data processing and indexing | Prefix aggregates, merges, external sorting, joins, sketches | Data contracts, partitioning, disk/network I/O, durability, skew and recovery |
| ML feature and inference pipeline | Top-k, heaps, sparse representation, exact/approximate retrieval | Numerical precision, batching, model evaluation, GPU memory and deployment |
| Generative AI and RAG | Tries, postings, similarity search, selection, beam and sampling | Tokenizer/model versions, relevance metrics, grounding, security, cost and latency |
| Agent and infrastructure scheduling | Graph dependencies, priority queues, rate limits, resource allocation | Retry semantics, idempotency, isolation, fairness, admission control and monitoring |

A scratch Python implementation is a mechanism-learning artifact, not a production cache, database, vector search engine or distributed scheduler. Choose validated libraries in deployment when appropriate. For approximate algorithms define error budgets and compare against an exact reference; for scheduling test workload policy, capacity and tail latency rather than assuming a locally optimal choice is globally optimal. These are engineering applications, not employer-specific requirements. Keep model training, database internals, distributed systems, security and operational practices in their owning disciplines.

## 10. Mastery checklist

- [ ] I can distinguish a recognition signal from a proof and state all assumptions.
- [ ] I can derive an independently correct baseline and identify its bottleneck.
- [ ] I can select and reject alternative patterns under changed constraints.
- [ ] I can prove correctness and termination for required techniques, not just repeat templates.
- [ ] I can account for worst-case, expected, amortized, preprocessing and output-sensitive costs.
- [ ] I can implement required patterns independently in Python, including edge and adversarial cases.
- [ ] I can compare optimized outputs to an independent oracle and record failures honestly.
- [ ] I can solve fresh untagged variations, defend trade-offs and pass delayed checks.
- [ ] I can distinguish core mastery from advanced/specialist awareness or selected depth.
- [ ] I have recorded evidence under the tracker and relevant module gates; I have not marked deferred topics passed.

**Next document:** [learning-sequence-and-prerequisite-map.md](learning-sequence-and-prerequisite-map.md). Use it to determine when to study each pattern and when to return for transfer. Do not proceed solely because this document has been read.
