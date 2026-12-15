# Pattern Recognition and Counterexample Template

| Curriculum metadata | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `02-Data Structures & Algorithms/` |
| Module | `00-Shared_Standards_and_Templates/` |
| File | `pattern-recognition-and-counterexample-template.md` — F10 (10/15) |
| Audience | DSA beginner with foundational Python knowledge |
| Level | Foundational working use → advanced pattern selection and composition |
| Schema | F10 v1.0 review candidate |

## 1. Purpose, prerequisites and learning outcomes

Recognizing a pattern means recognizing a **property of a problem that permits a particular algorithmic strategy**, not matching a word in the question to a memorized solution. A pattern can reduce repeated work, discard impossible candidates, compress state or reuse earlier results. A counterexample shows that a proposed general claim is false by giving one permitted input for which it fails. Together these two skills help you decide what to implement, what to reject, and what must be proved before trusting a solution.

This standard provides a repeatable decision record for algorithm selection. It complements the correctness, complexity and independent testing templates rather than replacing them. You do not need to know every pattern before using it. During orientation, use a direct scan, pair enumeration, a set, and a sorted copy. Revisit the template after learning individual pattern owners.

### 1.1 Observable learning outcomes

| ID | On completion you can independently... | Evidence |
|---|---|---|
| LO1 | Extract output type, constraints, allowed mutations and assumptions from a problem | Written contract for a new problem |
| LO2 | Construct a direct correct baseline and identify its bottleneck | Baseline pseudocode, trace and cost model |
| LO3 | Compare at least two plausible strategies by structural applicability | Candidate matrix with explicit necessary conditions |
| LO4 | State the invariant or proof obligation that permits a strategy to discard work | Proof sketch or explicitly pending proof record |
| LO5 | Construct, classify and reduce a valid counterexample | Input, expected/actual result, failed claim, trace and regression evidence |
| LO6 | Select an algorithm under constraints and test it independently | Cost comparison, candidate decision and test results |
| LO7 | Adapt the selection when the contract changes and defend it without AI | Fresh and changed-constraint task records |

A pattern name by itself satisfies none of these outcomes. Full advanced proofs and production-grade selection are later revisits.

### 1.2 Prior knowledge and scope boundaries

Reuse Stage 1 `01-Computational-Thinking-and-Program-Design/` for decomposition, preconditions and traces; `02-Python-Core-Language-and-Data-Types/` for equality, hashability, mutation and lists; `03-Control-Flow-and-Iteration/` for loops; `04-Functions-Scope-and-Functional-Programming/` for interfaces; `05-Problem-Solving-Collections-and-Algorithmic-Habits/` for basic costs; and `09-Testing-and-Systematic-Debugging/` for independent expected values. Before beginning, explain the difference between a value and its position, trace a nested loop on three values, create an empty set, and test an empty list. Revisit missing knowledge rather than memorizing an optimized solution.

| DSA owner IDs | Later application |
|---|---|
| 00–03 | Readiness, cost model, correctness and Python toolkit |
| 04–08, 10, 13–14 | Sequence, hashing, prefix, pointer, window, binary search, sorting, matrix and interval conditions |
| 11–12, 15–17, 25 | Representation invariants, operation contracts, query/update trade-offs |
| 18, 24 | Graph structure, reachability, weights and dependencies |
| 09, 19–21, 23, 28 | Recursion, search, greedy, DP and justified hybrid methods |
| 22, 26–27 | Bit representations, string semantics and mathematical assumptions |
| 29–32 | Streaming, storage, retrieval and resource-scheduling workloads |
| 33–38 | Mixed pattern recognition, assessments, role preparation, revision and capstones |

F10 is an early decision-making method and a later reusable record. Modules 02 and 04–28 teach the actual proof and algorithm techniques; module 33 consolidates mixed selection. Do not substitute this introductory guide for those modules.

### 1.3 Companion documents and evidence

Use the stable problem ID across every applicable record. The following filenames are navigation references in the same module, including files scheduled for later generation. A reference to a scheduled file does not prove its existence or approval.

| ID and file | Role |
|---|---|
| F01 `README.md` | Entry point and common evidence rules |
| F02 `algorithm-template-and-correctness-proof-template.md` | Full proof, pseudocode and termination |
| F03 `applied-algorithm-benchmark-template.md` | Fair empirical comparison when needed |
| F04 `brute-force-oracle-and-differential-testing-template.md` | Independent oracle and regression evidence |
| F05 `complexity-and-constraint-analysis-template.md` | Detailed costs and resource limits |
| F06 `interview-mock-scorecard-template.md` | Mock defense and feedback |
| F07 `lesson-teaching-and-practice-standard.md` | Guided-to-independent progression |
| F08 `online-assessment-review-template.md` | Authorized failure review |
| F09 `original-to-redesigned-migration-register.md` | Curriculum change traceability, not problem selection |
| F11 `problem-record-and-source-attribution-template.md` | Contract, provenance and attempt history |
| F12 `python-reference-implementation-and-test-template.md` | Code revision, test suite and execution record |
| F13 `readiness-rubric-and-remediation-template.md` | Competency and reassessment |
| F14 `role-specific-preparation-template.md` | Role-specific evidence and priorities |
| F15 `spaced-repetition-and-error-log-template.md` | Error classification and revision |

## 2. Fundamental concepts and mathematical reasoning

### 2.1 Problem structure versus surface wording

Imagine a warehouse asks whether a shipment contains duplicate product IDs. A data engineer asks whether a batch contains duplicate event IDs. Both may have the same computational structure: given a finite sequence, determine whether two distinct positions contain equal keys. Yet the warehouse may define equality by normalized barcode, while the data pipeline may define it by a composite key and a time interval. Do not erase those differences. An algorithm is appropriate only for the precise contract, not for the domain label.

A problem may ask for different kinds of output:

| Output type | Example | Implication |
|---|---|---|
| Existence | Is any ID repeated? | Can often stop on first witness |
| Count | How many equal-index pairs exist? | Must account for every contributing pair |
| Witness | Return one pair of distinct indices with equal values | Must preserve or recover positions |
| All witnesses | Return every equal-index pair | Output size itself may be quadratic |
| Optimum value | Find maximum feasible length | Need a proof that no better candidate is missed |
| Ordered result | Return first repeated position or sorted results | Must specify tie rules and original versus transformed order |

For `[2, 4, 2, 2]`, duplicate existence is true; the equal-value index pairs are `(0,2)`, `(0,3)`, `(2,3)`, so the pair count is three. The first repeated position in a left-to-right scan is index 2. The value 2 occurs three times, but that count is not the number of distinct repeated values (one). These outputs cannot be interchanged. A set-only Boolean detector does not implement all of them.

### 2.2 Preconditions, observations, invariants and claims

- **Precondition:** an assumption about permitted inputs or the state before an algorithm runs (for example, the array is sorted in ascending order).
- **Postcondition:** the required relationship between input and output (for example, return true exactly when a duplicate exists).
- **Observation:** something seen in the problem, such as repeated prefix calculations, a contiguous range, or a small key domain. It suggests a candidate but is not a proof.
- **Invariant:** a property maintained at specified algorithm boundaries. It often connects current state to the solution space still under consideration.
- **Proof obligation:** a proposition that must be justified for the claimed algorithm to satisfy its contract. A loop proof usually needs initialization, preservation, all exit cases and termination.

For a pattern with assumption P and promised result Q, the claim is: for every valid input satisfying P, the method terminates and satisfies Q. An observation on a few samples cannot establish that universal claim. One input satisfying P where the method returns the wrong result, fails to terminate, or violates a promised side effect is enough to refute the relevant claim. A counterexample to a stated resource bound requires demonstrating a violation of that bound under the defined model; a single slow wall-clock measurement is not generally a disproof of a Big-O bound.

### 2.3 Baseline, bottleneck and candidate

A baseline is a direct method you can explain and trust for the specified contract. It is not required to be brute force if a simple correct method already exists. For duplicate existence, enumerate all unordered index pairs. A nested loop compares each earlier value with later values. On an all-distinct list of length n the count is n(n−1)/2. The bottleneck is repeated equality checks. An improvement stores previously seen keys and asks membership rather than repeating a scan of the prefix.

A **candidate** is a proposed solution, not a confirmed winner. It has three independent questions:

1. Is it functionally correct for every input allowed by the problem?
2. Is its resource cost acceptable under stated constraints?
3. Is its implementation reliable, maintainable and independently verifiable in the chosen environment?

A solution may be correct but impractical, fast but incorrect, or suitable only under a restricted contract. Never give a fast wrong solution precedence over correctness.

### 2.4 Counterexample classification

| Situation | Classification | Response |
|---|---|---|
| `[2,4,2]` breaks adjacent-only scan claimed correct for arbitrary order | Valid correctness counterexample to broad claim | Reject broad claim; keep regression |
| `[2,4,2]` passed to an adjacent scan explicitly requiring sorted order | Outside candidate precondition, but valid for the original arbitrary-order task | Candidate does not directly solve original task; establish precondition first or reject |
| `[True,1]` supplied to exact-int list contract | Invalid problem input | Test boundary rejection; not a core correctness counterexample |
| Two implementations return same wrong value | Shared contract or implementation error possible | Use independently reasoned expected values and proof |
| Correct algorithm breaches a measured target budget | Resource feasibility issue | Revisit cost model and target measurements |
| Implementation has an index bug despite sound pseudocode | Implementation defect | Repair code, preserve contract and add regression |

A counterexample can expose a false invariant even if the final output happens to be correct for that input. Record exactly which claim failed. If a method is defined only for a narrower domain, a broader-domain input can demonstrate non-applicability without refuting its conditional correctness. This distinction prevents mislearning a perfectly valid pattern.

### 2.5 Cost and assumptions

Use n for input length, V and E for graph sizes, q for number of queries, k for output length, b for integer bit length where appropriate. A cost model says which operations you count. For this file's small exact integer examples, assume bounded-size integer comparison, addition and hashing, and constant-time indexing; this is an analysis model, not a language guarantee for arbitrary precision integers. Measure auxiliary space separately from input and output.

The count of set membership calls can be linear while the time for each call varies. Hashing gives expected efficient lookup under appropriate assumptions; collisions and representation costs matter. The cost of creating a sorted copy is part of a candidate, not free preprocessing. If output contains all pairs of n equal values, materializing the answer requires at least n(n−1)/2 output entries regardless of the discovery technique. Use F05 for detailed derivations and F03 for empirical evidence.

## 3. Pattern selection and counterexample workflow

### 3.1 Extract a contract before choosing a pattern

Read the problem once for the goal, then again for constraints. Restate in your own words. Write explicitly:

- Input shape, allowed values, empty cases, order guarantees, mutability, identity/equality semantics, integer or numeric model and any repeated queries/updates.
- Required output type, ties, exact or approximate guarantee, absence/error behavior, order preservation, and whether input mutation is allowed.
- Bounds on input sizes, time, memory, output size and workload; distinguish known limits from assumed planning scenarios.
- Source and permitted assistance (F11), and ambiguities that must be clarified before scoring a solution.

For each condition, ask whether it is **guaranteed**, **derived**, **enforced by preprocessing**, or **unknown**. A sorted sample is not a sortedness guarantee. A stated range of integer values can permit a counting array; if the range is unknown or huge, that may be infeasible. If the problem permits negative values, you cannot remove them to make a window algorithm work.

### 3.2 Derive baseline and identify repeated work

Try a tiny input by hand, then formulate a direct general method. Define the solution space: elements, pairs, contiguous intervals, subsets, paths, schedules or other choices. Describe how the baseline covers that space and why its result matches the specification. Count or estimate its dominant operations. Ask where the same comparison, subproblem or aggregate repeats. Identify the actual bottleneck before optimizing. Sometimes the baseline is already optimal enough and easier to maintain.

### 3.3 Build a candidate matrix

For each candidate, identify the enabling property and the work that can be avoided. The following recognition table is a hypothesis generator, not a universal checklist of correct algorithms. Advanced rows are previews for their owners.

| Candidate | Structural signal | Conditions to verify / proof obligation | Typical rejection trigger | Owner |
|---|---|---|---|---|
| Direct scan | One-pass independent accumulation | State summarizes processed prefix sufficiently | Need future-dependent ordering or repeated queries | 04 |
| Hash set/map | Repeated exact equality or key lookup | Stable hashable key, equality consistent with hash; state and memory fit | Unhashable keys, incompatible equivalence, tight memory | 04 |
| Prefix/suffix aggregates | Many overlapping range queries | Aggregate can be composed; subtraction valid for sums; boundary convention | Online updates invalidate static preprocessing; arbitrary aggregate not invertible | 05 |
| Opposite-end pointers | Ordered pair search | Order justifies excluding every pair involving removed endpoint | Arbitrary order or different pair objective | 06 |
| Fast/slow pointers | Deterministic successor structure | Reachability, finite structure or specified cycle assumptions | Branching successor relations require different reasoning | 06, 11 |
| Fixed-size window | Contiguous ranges of fixed length | Add/remove updates preserve window summary | Output not a contiguous fixed-length range; state cannot be updated efficiently | 07 |
| Variable-size window | Contiguous feasible range | Rule allows safe permanent movement and maintained feasibility; nonnegative sums for the specific upper-bound example | Signed values allow previously rejected start to become feasible | 07 |
| Binary search | Ordered domain or first/last feasible boundary | Predicate monotone in the chosen direction; bounds and evaluation cost correct | Nonmonotone feasibility, inconsistent predicate or unbounded domain without bracketing | 08 |
| Sorting + scan | Ordering exposes groups or conflicts | Reordering preserves required answer, or carry original identity; include sort cost | Sorting destroys needed contiguity; mutation forbidden without copy | 10, 14 |
| Stack/deque | Nested structure or unresolved elements in order | Removal rule discards no candidate needed later; each push/pop charged | Arbitrary updates violate maintained order | 12 |
| Heap / priority queue | Repeated access to extreme priority or bounded top-k | Priority, tie rule, updates and stale entries handled | Need full ordering, arbitrary membership or exact all-pairs ranking | 17 |
| Tree / trie / range structure | Hierarchical keys, prefixes, range operations | Representation and operation invariants, valid aggregate or ordering | Wrong operation mix or storage costs | 15–16, 25 |
| BFS / DFS / graph search | Explicit states and transitions | Visited state meaning, edge model, goal; BFS minimizes edge count in unweighted graphs | Weighted cost objective without suitable algorithm | 18, 24 |
| Backtracking | Enumerate constrained decisions | Covers all admissible branches; pruning sound; state restored | Unsound pruning eliminates valid answers | 19 |
| Greedy | Repeated local choices | Prove chosen local decision can be extended to an optimum; exchange or another suitable argument | Locally attractive choice blocks better global outcome | 20 |
| Dynamic programming | Repeated subproblems and composable choices | State sufficient; valid recurrence, base cases, dependency order and final extraction | Same proposed state hides different future constraints | 21, 23 |
| Approximate/streaming | Too much data to retain or exact search too costly | Explicit error model, quality target, workload and bounded resources | Exact answer required but method allows error | 29–32 |

Several candidates can be valid. The question is not which row matches the most keywords. It is which row's assumptions can be justified for this problem and which cost profile fits. A contiguous range is not enough for a variable window. A sorted list is not enough for every two-pointer objective. Optimization does not automatically mean greedy or DP.

### 3.4 Explain discarded work with an invariant

For each proposed optimization, write a sentence of the form: “After processing ... the state represents ...; the excluded candidates cannot change the answer because ...”. Then test that sentence at initialization, after a step, and at termination. If you cannot explain why excluded work is unnecessary, mark proof pending and continue with a known-correct baseline while investigating.

For example, a set of prior values suffices for Boolean duplicate existence. It is not sufficient by itself to reconstruct all previous indices. A pair-sum two-pointer rule on sorted values can exclude one endpoint because every remaining partner is bounded by the opposite endpoint. A first-true search can exclude an entire prefix of candidates after observing false at a midpoint only if the predicate is monotone false-to-true. Later modules teach formal versions. F02 holds the complete argument.

### 3.5 Construct and reduce a counterexample

1. State the exact candidate claim and input domain. Separate original task assumptions from candidate-specific assumptions.
2. Choose a suspected weak condition: empty, singleton, equal values, separated duplicates, reversed order, signed values, extremes, ties, repeated states, or changed constraints.
3. Derive the expected answer independently of the candidate, using a hand calculation or trusted oracle.
4. Trace the candidate, record actual result or violated invariant, and find the first unjustified decision.
5. Verify input validity against the claim. If outside the candidate precondition, record a domain mismatch rather than an in-domain correctness failure.
6. Reduce the input by deleting elements, shrinking values or simplifying edges, **only while preserving validity and the failure predicate**. Keep the original as well as the reduced case. A deletion-minimal example is not necessarily globally smallest.
7. Decide whether to repair implementation, establish the missing precondition by permitted preprocessing, replace the candidate, or clarify the problem with its owner. Do not change the contract silently.
8. Keep the failing case as a regression test for the corrected candidate and re-run the full unchanged suite. If a restricted method should reject the input, test the public boundary too.

For the adjacent scan, `[9,2,4,2,8]` fails under the arbitrary-order claim. Removing the irrelevant endpoints yields `[2,4,2]`. Removing any one value from that specific three-element list either removes the duplicate or makes the duplicates adjacent. Length three is globally minimal for this failure in ordinary lists: lengths zero and one have no duplicate and a duplicate of length two is necessarily adjacent. This argument proves minimal length, not a unique smallest value assignment.

### 3.6 Select, verify and revisit

Rank surviving candidates by correctness and constraints, then resource costs and engineering suitability. Prefer a clear baseline if it fits the stated workload. When evidence is missing, state the decision conditionally. Test with F04; record implementation with F12; benchmark only when it affects the decision using F03. Record errors and delayed reattempts with F15. Under a changed contract, reopen assumptions and re-prove rather than blindly carry over the old choice. A passing sample never closes a pending proof.

```text
Contract and constraints (F11)
        |
        v
Baseline -> bottleneck -> plausible candidates (F10)
        |                         |
        |                 applicability + invariant
        |                         |
        |                 counterexample search
        |                         |
        +-----------> surviving candidates
                                  |
                     proof (F02) + costs (F05)
                                  |
                      implementation + tests (F12/F04)
                                  |
                         benchmark if needed (F03)
                                  |
                   decision -> fresh task -> F13/F15
```

## 4. Reusable blank pattern recognition and counterexample template

Copy the following into the practice record for each substantive problem. Keep the shared template unchanged. R = required, O = optional; for inapplicable fields write `N/A — reason`; for unknowns write `Pending — owner — next check`. A field may link to a companion record rather than duplicating its full contents. Use `draft`, `checked`, `blocked`, `approved` only with evidence; a checked record is not automatically an approved algorithm or learner mastery. A proposed candidate can have separate `applicable`, `conditional`, `rejected`, or `pending proof` decisions. Never treat an empty counterexample search as a proof.

```text
PATTERN RECOGNITION AND COUNTEREXAMPLE RECORD — F10 v1.0

A. Identification and traceability (R)
  Problem ID:
  Record ID / revision / schema version:
  Author / date / status:
  Problem record (F11) and contract revision:
  Attempt type / assistance / assessment permission:
  Evidence location / verification method / result:
  Implementation revision or hash and execution environment:
    (required when reporting executed results)
  Reviewer / approval reference (O, unless claiming approval):

B. Contract and observed characteristics (R)
  Input and permitted domain:
  Required output and absence/tie policy:
  Size parameters / numerical or equality model:
  Order, contiguity, mutation and identity restrictions:
  Query/update or streaming model:
  Time / memory / output / quality limits (known vs hypothetical):
  Ambiguities / unsupported assumptions:
  Observed characteristics and why each matters:
  Condition evidence (guaranteed / derived / preprocessing / unknown):

C. Baseline and bottleneck (R)
  Direct algorithm / pseudocode or F02 reference:
  Why it covers the solution space:
  Cost model and dominant work / F05 reference:
  Space and output cost:
  Repeated work or bottleneck:
  Baseline correctness status / independent oracle rationale:

D. Candidate matrix (R; repeat for each candidate)
  Candidate ID / name:
  Structural signal:
  Candidate preconditions / applicability evidence:
  Required preprocessing and its costs / effect on contract:
  State representation and invariant or proof obligation:
  What work is excluded and why:
  Time / auxiliary space / assumptions and cases:
  Candidate decision (applicable / conditional / rejected / pending proof):
  Proof reference or pending obligation / reason:
  Implementation / test reference:

E. Counterexamples and rejected assumptions (R; repeat per claim)
  Counterexample ID / candidate revision:
  Exact claim under test:
  Original problem validity / candidate precondition validity:
  Failing input / expected output and independent rationale:
  Actual output / exception / violated invariant:
  Trace and first unjustified decision:
  Classification (in-domain failure / domain mismatch / implementation /
                  resource issue / invalid input):
  Failed assumption / impact:
  Reduced case and reduction criterion (O):
  Repair or replacement decision / reason:
  Regression or boundary test reference and observed result:
  If no counterexample found: tested scope and remaining proof obligation:

F. Selected approach and constraint decision (R)
  Selected candidate / exact contract version:
  Reason and rejected alternatives:
  Cost and budget evidence / unresolved constraints:
  Correctness proof reference / status:
  Independent tests and verification results:
  Benchmark evidence or N/A + reason:
  Limitations / failure and fallback policy:
  Alternative pattern or composition (O):

G. Learning and transfer evidence (R)
  What assumption was learned / error category (F15):
  Independent explanation and implementation evidence:
  Follow-up variation / changed constraint (O):
  Readiness evidence (F13) / next action and review date:
  Open items / owner / next verification:
```

### 4.1 Field guidance and scale

Identification ties all records to one problem and exact version. A contract revision matters because a counterexample can become invalid after a legitimate requirement change. Observed characteristics should be reasoned statements, not a list of tags. The baseline shows what work is being avoided. Candidate rows must expose conditions, not merely cost estimates. Counterexample rows must make the failure reproducible. The final decision separates correct behavior, feasible performance and unresolved risk. Learning evidence distinguishes an authored demonstration from independently achieved competency.

For a small practice task, use concise entries and link detailed evidence; for a high-risk component, document all relevant alternatives, input distributions, quality trade-offs and approvals. Do not force a benchmark for every trivial exercise. Do not require a real reviewer for a self-check, but do not invent one. If using AI in permitted practice, record assistance; keep initial attempt, inspect code/test changes, and independently reconstruct the solution before claiming mastery.

## 5. Completed representative record — DSA-DEMO-001

This is an authored demonstration using the original duplicate-detection task established in the shared standards. It is not a record of a learner's independently completed attempt. The record uses the exact-list/exact-integer public boundary established in F02–F04, including rejection of bool and custom list subclasses.

### 5.1 A and B — Identity, contract and observations

| Field | Completed value |
|---|---|
| Problem ID | DSA-DEMO-001 |
| Record | DSA-DEMO-001-F10; revision 1; schema F10 v1.0 |
| Author/date/status | Curriculum demonstration; 15 December 2026; checked within local teaching scope |
| Source and attempt | Original instructional example; worked demonstration, not independent learner evidence |
| Contract | Ordinary finite Python list of exact integers; no concurrent mutation; return a Boolean indicating whether two distinct positions hold equal values; do not modify the list |
| Boundary | Empty and singleton return false; negatives and zero allowed; public checked boundary raises TypeError for invalid type/element |
| Order and output | Arbitrary input order; no sorting guarantee; no indices or count requested |
| Workload | One finite batch; no requirement for incremental updates or unbounded streams |
| Cost model | n = length; bounded-size integer equality/hash and array access for introductory analysis; hash-table assumptions stated separately |
| Limits | n ≤ 100,000, 1 s and 64 MiB used only as hypothetical planning constraints, not actual judge limits |
| Execution and evidence | Section 6 laboratory, CPython 3.13.5; embedded implementation and test log; code digest below |
| Approval | No independent reviewer approval or production certification claimed |

Observations and implications:

- We only need a witness that some pair exists; early return is valid. We need not preserve all witness positions in auxiliary state.
- Equality matters, not magnitude or position except that the two indices must differ. Exact integers are hashable and support ordinary value equality.
- Repeated lookup into a processed prefix can be replaced by set membership. We have no guaranteed fixed, small value range that would justify allocating a dense counting array.
- Original input order is arbitrary and may not be mutated. Sorting a copy is permitted because Boolean existence does not depend on order. Sorting the original list violates the contract.
- No bounded-memory or performance claim is established merely by knowing n. Integer size, runtime overhead and actual workload matter.

### 5.2 C — Direct baseline and bottleneck

```text
for i from 0 to n-1:
    for j from i+1 to n-1:
        if values[i] equals values[j]: return true
return false
```

Every unordered pair of distinct positions has one representation with i < j. A true result has a valid witness. A false result means all such pairs were inspected and none matched. Finite loops terminate. Worst-case pair count on distinct values is n(n−1)/2; time Θ(n²) under the model, auxiliary space Θ(1) excluding input. For n ≥ 2 with equal first two values, the core performs one equality comparison and stops. The baseline is simple and independent of hashing; it is the oracle for bounded laboratory inputs. The repeated comparisons become costly when duplicates are absent or encountered late.

### 5.3 D — Candidate evaluation

| Candidate | Applicability and state | Core time and auxiliary space | Decision |
|---|---|---|---|
| All pairs (C1) | No order assumption; pair indices enumerate witnesses | Worst Θ(n²), best Θ(1) for n≥2; Θ(1) auxiliary | Applicable; bounded oracle or small/memory-constrained inputs |
| Set of processed values (C2) | Hashable exact integers; membership records prior values | Expected Θ(n) on all-distinct input under efficient hashing and amortized growth; O(n²) pathological collision time; O(n) auxiliary entries | Selected for ordinary finite batch with sufficient memory |
| Adjacent-only scan (C3) | Needs ordering or another guarantee that equal values become adjacent | O(n) scan, Θ(1) auxiliary | Rejected directly: original order arbitrary |
| Sort a copy then scan (C4) | Ordinary integers comparable; sorted copy groups equal values; original unchanged | O(n log n) worst-case comparison sorting for the CPython approach plus O(n) scan; O(n) auxiliary references including copy and sorting workspace | Applicable; compare if hash worst case or workload demands it |
| Sort input then scan (C5) | Reorders caller's list | Sort and scan as above, no second full input copy required but sorting workspace may still be linear | Rejected: mutation prohibited |
| Dense seen array (C6) | Requires known bounded key range and affordable array; map signed keys to offsets | For range size U: O(U+n) time with initialized array and O(U) auxiliary | Conditional; no useful U guarantee given |

Bounds describe the core, not the public wrapper. Validating an entire list of exact integers adds Θ(n) work for valid input even if the core would exit immediately. Both all-pairs and set core can have constant early-return work. `sorted()` is not an in-place constant-space algorithm. These costs do not predict an actual wall-clock limit.

### 5.4 E — Counterexample to adjacent-only detection

Claim CE-01: checking neighboring positions only determines duplicate existence on every arbitrary-order valid list.

Input `[2,4,2]` is valid. Expected `True` because indices 0 and 2 both contain 2. Actual adjacent-only result `False`.

| Comparison | Values | Equal? | State / conclusion |
|---|---|---|---|
| indices 0 and 1 | 2, 4 | No | Continue |
| indices 1 and 2 | 4, 2 | No | Continue |
| End | — | — | Incorrect false under broad claim |

The first incorrect design decision was to omit all non-neighbor pairs without an ordering property. The reduced length-three case is already minimal in length (see §3.5). The broad claim fails. The same input is outside the sorted-only claim, which is still valid: if values at positions i < j are equal in a nondecreasing list, every value between them lies between two equal endpoints and must equal them. Therefore an equal adjacent pair exists. A valid sorted input `[2,2,4]` demonstrates that restricted case. Sorting a copy of `[2,4,2]` produces `[2,2,4]` while preserving the original.

Repair decision: choose C2, or establish the sorted condition with C4 where appropriate. Preserve CE-01 as a regression and a domain-mismatch demonstration for the restricted scan. The lab executes both checks; no change to the original task is needed.

### 5.5 D and F — Selected pattern, trace and proof

Use a set of values seen in earlier positions. The candidate checks membership **before** inserting the current value. Otherwise even a singleton would incorrectly appear to be repeated.

| Iteration i | Current value | Seen before | Decision | Seen after |
|---:|---:|---|---|---|
| 0 | 2 | empty set | Not present; insert | {2} |
| 1 | 4 | {2} | Not present; insert | {2,4} |
| 2 | 2 | {2,4} | Present; return true | unchanged |

Here braces describe mathematical sets. In Python the empty set is `set()`, not `{}`.

Invariant: before index i, if execution has not returned, the prefix of length i contains distinct values and `seen` equals exactly the values of that prefix. Initialization: i=0, both empty. Preservation: if the current value is absent, adding it extends the set and maintains distinctness. If present, membership provides an earlier equal value at a distinct position; true is correct. Normal exit: the full prefix is distinct, so false is correct. Each continuing iteration advances toward n; termination follows from finiteness. The proof needs no sortedness assumption and is consistent with the ordinary-list/exact-integer contract. F02 holds the full correctness and termination method.

Selection is conditional on sufficient memory and the required performance profile. Under the unit-cost model, n=100,000 gives 4,999,950,000 possible pair comparisons, versus at most 100,000 membership calls and 100,000 insertions in C2. This is not a claim that those operations have equivalent CPU costs. A hash table may use substantially more space than the original references and collision behavior may increase operation cost. A strict total memory budget or adversarial key workload requires revisiting C1, C4 or other valid strategies; never assume that sorting automatically fits the budget either. The public wrapper's linear validation must be included in end-to-end measurements.

F04 and F12 verification: §6 runs known-answer, exhaustive bounded, seeded, invalid-input, mutation-preservation and negative-applicability checks. F03 benchmark is not newly executed in this file; no target-budget pass is claimed. F05 contains the detailed cost analysis. Decision: selected C2 for the pedagogical workload, with C4 a valid nonmutating alternative and C1 retained as oracle. No production fallback is approved by this exercise.

### 5.6 G — Learning record and transfer

| Field | Value |
|---|---|
| Error category (F15) | Pattern applicability / unjustified sortedness assumption |
| Observed symptom | Adjacent-only scan falsely returns false for separated repeats |
| Root cause | Neighbor-only comparison assumes a grouping property absent from arbitrary order |
| Prevention | Explicitly state ordering guarantees; test separated repeats; use justified preprocessing only if allowed |
| Independent evidence | Pending learner attempt; authored demonstration is not mastery |
| Follow-up | Return first repeated index; then compare candidates under a hypothetical strict memory limit |
| Readiness and review | F13 pending; revisit after core hashing and sorting modules and again in module 33 |
| Remaining work | Actual workload measurements if deployment is contemplated; fresh independent proof and implementation by learner |

## 6. Practical Python laboratory — checking the scope of patterns

### 6.1 Lab contracts and setup

Use a local isolated practice directory, Python 3.10+ syntax and standard library only. The execution reported here uses CPython 3.13.5; other versions have not been tested. Save the single Python block below as `pattern_lab.py` and run `python pattern_lab.py`. Do not use real customer identifiers, credentials or protected interview material. The intentionally misapplied algorithms are teaching controls, not production recommendations.

There are four related tasks with separate contracts:

| Task | Valid domain and result | Baseline / candidate |
|---|---|---|
| Duplicate existence | Ordinary list of exact integers; Boolean; no mutation | Pair enumeration / set / sorted copy |
| Pair sum | Ordinary list of exact integers and exact integer target; Boolean for distinct indices; no mutation | Pair enumeration / sorted two pointers (requires sorted input) |
| Longest range with sum ≤ limit | Ordinary list of exact integers, integer limit; return maximum nonempty contiguous range length, or 0 if none; no mutation | Enumerate ranges using incremental sums / shrinking window restricted to nonnegative values and limit |
| First true | Finite ordinary list of Boolean flags, false prefix followed by true suffix; return first true index or length if none | Linear scan / boundary search |

All core functions assume their stated contracts. Only `checked_duplicate` and `checked_window` implement public validation in this lab. `pair_sorted` and `first_true` intentionally assume their input conditions rather than silently sorting or validating, because sorting would change positions for boundary search and full validation can dominate the desired search cost. For a real untrusted boundary, verify or establish the property once and account for cost; if the input can mutate, preserve or recheck the guarantee. Calls to restricted cores outside their domains are explicitly labeled demonstrations of misapplication.

Before running, predict results for `[2,4,2]` in the duplicate functions, `[3,1,2]` with pair target 3, and `[4,-2,1]` with limit 3 in the range functions. For a valid window try `[1,2,1,1]` with limit 3. For first true try `[False,False,True,True]` and an empty list. Write predictions and explain the enabling property before looking at the next section.

### 6.2 Executable reference implementations and tests

```python
from itertools import product
from random import Random
import unittest


def duplicate_brute(values: list[int]) -> bool:
    for i in range(len(values)):
        for j in range(i + 1, len(values)):
            if values[i] == values[j]:
                return True
    return False


def duplicate_seen(values: list[int]) -> bool:
    seen: set[int] = set()
    for value in values:
        if value in seen:
            return True
        seen.add(value)
    return False


def checked_duplicate(values: list[int]) -> bool:
    if type(values) is not list or any(type(x) is not int for x in values):
        raise TypeError('expected an ordinary list of exact integers')
    return duplicate_seen(values)


def adjacent_scan(values: list[int]) -> bool:
    # Correct for sorted values; intentionally inadequate for arbitrary order.
    return any(values[i - 1] == values[i] for i in range(1, len(values)))


def duplicate_sorted_copy(values: list[int]) -> bool:
    return adjacent_scan(sorted(values))


def pair_brute(values: list[int], target: int) -> bool:
    return any(values[i] + values[j] == target
               for i in range(len(values)) for j in range(i + 1, len(values)))


def pair_sorted(values: list[int], target: int) -> bool:
    # Precondition: ascending order (nondecreasing).
    left, right = 0, len(values) - 1
    while left < right:
        total = values[left] + values[right]
        if total == target:
            return True
        if total < target:
            left += 1
        else:
            right -= 1
    return False


def longest_brute(values: list[int], limit: int) -> int:
    # Return 0 when no nonempty range is feasible.
    best = 0
    for left in range(len(values)):
        total = 0
        for right in range(left, len(values)):
            total += values[right]
            if total <= limit:
                best = max(best, right - left + 1)
    return best


def longest_window(values: list[int], limit: int) -> int:
    # Precondition: every value and limit are nonnegative integers.
    left, total, best = 0, 0, 0
    for right, value in enumerate(values):
        total += value
        while left <= right and total > limit:
            total -= values[left]
            left += 1
        best = max(best, right - left + 1)
    return best


def checked_window(values: list[int], limit: int) -> int:
    if type(values) is not list or any(type(x) is not int for x in values):
        raise TypeError('expected an ordinary list of exact integers')
    if type(limit) is not int:
        raise TypeError('expected an exact integer limit')
    if limit < 0 or any(x < 0 for x in values):
        raise ValueError('this window rule requires nonnegative inputs and limit')
    return longest_window(values, limit)


def first_true(flags: list[bool]) -> int:
    # Precondition: False* True*. Return len(flags) if none is True.
    low, high = 0, len(flags)
    while low < high:
        mid = (low + high) // 2
        if flags[mid]:
            high = mid
        else:
            low = mid + 1
    return low


class PatternTests(unittest.TestCase):
    def test_known_duplicates(self):
        cases = [([], False), ([0], False), ([2, 4, 2], True),
                 ([2, 4, 6], False), ([-1, 0, -1], True),
                 ([0, 0], True), ([3, 3, 3], True), ([1, 2, 3, 1], True)]
        for values, expected in cases:
            with self.subTest(values=values):
                before = values.copy()
                for fn in (duplicate_brute, duplicate_seen,
                           checked_duplicate, duplicate_sorted_copy):
                    self.assertIs(fn(values), expected)
                    self.assertEqual(values, before)

    def test_invalid_duplicate_boundary(self):
        class CustomList(list):
            pass
        for values in (None, (1, 2), [True, 1], [1, '1'], [[1]], CustomList([1])):
            with self.subTest(values=values), self.assertRaises(TypeError):
                checked_duplicate(values)

    def test_exhaustive_duplicates(self):
        for n in range(7):
            for items in product((-1, 0, 1), repeat=n):
                values = list(items)
                expected = duplicate_brute(values)
                self.assertIs(duplicate_seen(values), expected, values)
                self.assertIs(duplicate_sorted_copy(values), expected, values)
                self.assertIs(adjacent_scan(sorted(values)), expected, values)
                self.assertEqual(values, list(items))

    def test_seeded_duplicates(self):
        rng = Random(42)
        for _ in range(500):
            radius = rng.choice([2, 50, 1000])
            values = [rng.randint(-radius, radius) for _ in range(rng.randrange(41))]
            before = values.copy()
            expected = duplicate_brute(values)
            self.assertIs(duplicate_seen(values), expected, values)
            self.assertIs(duplicate_sorted_copy(values), expected, values)
            self.assertEqual(values, before)

    def test_rejected_patterns(self):
        self.assertTrue(duplicate_brute([2, 4, 2]))
        self.assertFalse(adjacent_scan([2, 4, 2]))
        self.assertTrue(pair_brute([3, 1, 2], 3))
        self.assertFalse(pair_sorted([3, 1, 2], 3))
        self.assertEqual(longest_brute([4, -2, 1], 3), 3)
        self.assertEqual(longest_window([4, -2, 1], 3), 2)
        with self.assertRaises(ValueError):
            checked_window([4, -2, 1], 3)

    def test_sorted_pair_domain(self):
        for n in range(5):
            for items in product((-2, 0, 2), repeat=n):
                values = sorted(items)
                for target in range(-4, 5):
                    self.assertIs(pair_sorted(values, target), pair_brute(values, target))

    def test_window_domain(self):
        for n in range(6):
            for items in product((0, 1, 2), repeat=n):
                values = list(items)
                for limit in range(6):
                    self.assertEqual(checked_window(values, limit), longest_brute(values, limit))

    def test_window_boundary(self):
        for values, limit in (([True], 0), ([1], True), ((1,), 1)):
            with self.assertRaises(TypeError):
                checked_window(values, limit)
        for values, limit in (([-1], 2), ([], -1)):
            with self.assertRaises(ValueError):
                checked_window(values, limit)

    def test_monotone_boundaries(self):
        for n in range(65):
            for boundary in range(n + 1):
                flags = [False] * boundary + [True] * (n - boundary)
                expected = next((i for i, value in enumerate(flags) if value), n)
                self.assertEqual(first_true(flags), expected)


if __name__ == '__main__':
    unittest.main(verbosity=2)
```

### 6.3 Observed execution and evidence

Actual output from the local run (elapsed time describes this run only):

```text
test_exhaustive_duplicates (__main__.PatternTests.test_exhaustive_duplicates) ... ok
test_invalid_duplicate_boundary (__main__.PatternTests.test_invalid_duplicate_boundary) ... ok
test_known_duplicates (__main__.PatternTests.test_known_duplicates) ... ok
test_monotone_boundaries (__main__.PatternTests.test_monotone_boundaries) ... ok
test_rejected_patterns (__main__.PatternTests.test_rejected_patterns) ... ok
test_seeded_duplicates (__main__.PatternTests.test_seeded_duplicates) ... ok
test_sorted_pair_domain (__main__.PatternTests.test_sorted_pair_domain) ... ok
test_window_boundary (__main__.PatternTests.test_window_boundary) ... ok
test_window_domain (__main__.PatternTests.test_window_domain) ... ok

----------------------------------------------------------------------
Ran 9 tests in 0.022s

OK
```

Embedded Python SHA-256: `95bfbf7b39047879cafe534dc218aa5c3ad6063894bac1969cf68af3be2acb95`.

| Test group | Inputs / method | Verification |
|---|---|---|
| Known duplicate answers | 8 explicit lists | All four implementations/wrapper match expected Boolean; input unchanged |
| Invalid duplicate boundary | 6 invalid inputs | TypeError, including bool element and list subclass |
| Exhaustive duplicates | Lengths 0–6 over {-1,0,1}: 1,093 lists | Set and sort-copy agree with independent pair oracle; restricted sorted scan agrees after sorting |
| Seeded duplicate tests | 500 lists, seed 42, length 0–40, three value ranges | Set and sort-copy agree with oracle; input unchanged |
| Rejected patterns | Three designed failing examples | Observed mismatches for broader claims; checked window rejects signed input |
| Sorted pair domain | Lengths 0–4 over {-2,0,2}, sorted, nine targets −4 through 4 | 121 generated list cases × 9 = 1,089 comparisons; some sorted inputs repeat |
| Nonnegative window domain | Lengths 0–5 over {0,1,2}, six limits 0–5 | 364 lists × 6 = 2,184 comparisons with independent range enumeration |
| Window boundary | 3 invalid type cases, 2 invalid value cases | Correct exception classes |
| Monotone first-true domain | Lengths 0–64, all valid boundary positions | 2,145 flag lists; agree with linear reference |

Derivations: the exhaustive duplicate count is 1+3+9+27+81+243+729=1,093. The pair generator has 1+3+9+27+81=121 lists before sorting; the window generator has 364 lists. For length n, there are n+1 monotone Boolean sequences because the first true index is any position from 0 through n inclusive. Summing 1+2+...+65 gives 65×66/2=2,145. Groups may overlap, and a test method contains multiple cases; do not sum them into a count of unique tests or claim exhaustive correctness for arbitrary input sizes.

### 6.4 Read the implementation with the proof

`duplicate_brute` enumerates index pairs in increasing order. `duplicate_seen` uses a different mechanism, so the oracle does not repeat its set logic. `duplicate_sorted_copy` delegates to the restricted adjacent scan after establishing sortedness without mutating the caller. The wrapper enforces the exact types specified in the contract. Python annotations do not themselves validate runtime input. Test calls deliberately include invalid types; this is not a static-checker validation run.

For the pair search, let L and R delimit the candidate positions. When `values[L] + values[R] < target`, every other partner within the interval for L is at most `values[R]`; therefore none can form target with L. Discarding L is safe. When the sum is too large, every partner for R is at least `values[L]`; discarding R is safe. A matching sum returns true for distinct endpoints. If there is no match and fewer than two positions remain, the excluded pairs were impossible and no pair remains. Both pointers move inward, so the process terminates. This argument depends on ascending order and this precise equality objective.

Counterexample CE-02 for the unrestricted pair-search claim:

| L | R | Values | Sum | Action |
|---:|---:|---|---:|---|
| 0 | 2 | 3, 2 | 5 | Decrement R |
| 0 | 1 | 3, 1 | 4 | Decrement R |
| 0 | 0 | — | — | Return false |

Expected true on `[3,1,2]`, target 3, because indices 1 and 2 sum to 3. Removing R at the first step discarded that valid pair. The ordering assumption was false. Sorting a copy would be allowed for this Boolean task, and after sorting the restricted method is valid. For a witness-index task, preserve original indices explicitly; a sorted position alone is not the requested witness. For a count task, duplicate multiplicities need additional handling. This failure does not refute the sorted-pair algorithm on its valid domain.

The shrinking-window candidate maintains `total` as the sum of the current range and updates it when the left or right endpoint moves. `best` tracks the longest valid length found. On nonnegative values with nonnegative limit, if a left endpoint is discarded because its current sum exceeds the limit, any future extension of that same interval cannot reduce the sum. It cannot become feasible at a later right endpoint. After shrinking, the current window is the longest feasible suffix ending at that right endpoint (or empty if no nonempty suffix qualifies). Therefore retaining the maximum length over all right endpoints suffices. Each endpoint advances at most n times, so the core has O(n) time and Θ(1) auxiliary units under the stated model. Validation is O(n) on valid inputs and is accounted for separately. The baseline checks every start/end combination with an incremental sum, Θ(n²) work and Θ(1) auxiliary units under the model.

For first true, the unknown boundary lies in the inclusive index range `[low, high]`; when low < high the next midpoint is an actual list index in `[low, high)`. All positions before low are false and all positions at or after high (within the original array) are true. With false-to-true monotonicity, a false midpoint permits excluding that midpoint and everything earlier; a true midpoint permits retaining it as the high boundary. When low=high, the boundary is exactly low, including the sentinel length if no true element exists. Each iteration strictly decreases high−low, so termination is guaranteed; worst-case O(log(n+1)) indexed predicate calls and constant auxiliary state. With an implicit expensive feasibility predicate, multiply the number of evaluations by its evaluation cost and include any preprocessing. Do not evaluate a nonmonotone predicate with this algorithm and interpret a plausible output as proof.

### 6.5 Testing interpretation and safe debugging

`test_rejected_patterns` deliberately asserts mismatches for three inappropriate broad claims. Passing that test means the known counterexamples were reproduced, not that wrong outputs are acceptable in production. A positive check for the correct replacement and restricted-domain tests are essential. The two checked wrappers test invalid inputs at their boundary, while core tests focus on inputs that satisfy the relevant contract. In F04 terms, independent known answers supplement oracle agreement.

For a failed valid-domain test, capture input, expected result, actual result, environment, revision and assistance history. Reproduce the exact input rather than relying only on a random seed. Inspect whether a precondition is true, then trace the first incorrect decision. Minimize the case while preserving the failure. Keep regression tests and do not weaken assertions just to obtain a green test report. The test suite does not establish performance guarantees, actual interview success or production readiness. It demonstrates a bounded verification workflow.

## 7. Advanced application and pattern comparison previews

### 7.1 Signed values invalidate a specific shrinking rule

Counterexample CE-03: find the maximum length of a nonempty contiguous subarray whose sum is at most 3. Signed integer values are permitted, return zero if no nonempty interval qualifies. Use `[4,-2,1]`.

Expected result is 3 because the entire array sums to 4−2+1=3 and no longer interval exists. The ordinary shrink-when-over-budget rule behaves as follows:

| Right index | Added | Total before shrinking | Left after shrinking | Retained total | Best length |
|---:|---:|---:|---:|---:|---:|
| 0 | 4 | 4 | 1 | 0 | 0 |
| 1 | −2 | −2 | 1 | −2 | 1 |
| 2 | 1 | −1 | 1 | −1 | 2 |

It returns 2 instead of 3. The first step permanently discards index 0, but a later negative value restores feasibility. It is valid to shrink permanently in the nonnegative version; in the signed version this assumption fails. The input satisfies the general signed problem but violates the restricted window core's precondition, so the broad claim is false, not the restricted proof. The lab independently enumerates all ranges and reproduces the mismatch, and the checked window rejects the negative input. `[4,-2]` with limit 3 also preserves this failure if the final element is deleted (expected length 2, rule returns 1). Neither example disproves every sliding-window algorithm. For example a fixed-size sum window can handle negative values because it does not permanently reject candidates based on this inequality. Module 07 owns full range techniques; module 05 owns prefix sums.

If arbitrary signed values must be supported, retain a correct baseline until a better method is derived. Prefix sums express range sum as P[r+1]−P[l], where P[0]=0. For a given r, feasible l satisfy P[l]≥P[r+1]−limit. The desired longest range uses the smallest feasible l ≤ r, if any. Prefix sums by themselves do not make that search monotone in l when values can be negative; later ordered/range structures may support the query with additional proof. Do not claim a fast solution without supplying that proof and accounting for costs.

### 7.2 Binary search on an answer domain

Sometimes the output is an optimum numeric value rather than an index in sorted data. Define an ordered candidate domain and a deterministic predicate `feasible(x)`. For a first feasible search, a false-to-true pattern means: if x is feasible then every larger admissible candidate is feasible. For a last feasible search, the direction is reversed. You must prove the direction for the exact problem, handle endpoint and no-solution cases, and account for feasibility evaluation cost.

Example: a list of fixed nonnegative job memory requirements, each job runs separately and must fit in the same per-job capacity C. The question is the smallest capacity sufficient for every job. If capacity C suffices, larger capacity also suffices, so feasibility is monotone. For requirements `[2,5,3]`, candidates 0–4 fail, 5 and above succeed. A boundary search is possible on a finite integer capacity range with appropriate endpoints. However, a direct maximum scan is simpler and O(n) for this particular task, whereas scanning jobs for each predicate could require O(n log U) for candidate range size U. Pattern applicability does not imply optimality. If the task changes to jointly scheduling jobs with dependencies and concurrent memory limits, feasibility and cost need a new proof; do not reuse the simple maximum rule.

An independent exercise in §9 asks you to construct a nonmonotone first-true counterexample. Do not consult a solved version before attempting it.

### 7.3 Greedy versus dynamic programming

Greedy makes a local decision and commits to it. The critical property is that the local decision does not rule out an optimal overall solution. An exchange argument, when suitable, shows how to replace a decision in an optimum with the greedy decision without losing feasibility or worsening the objective. Other proof strategies are possible; not every greedy algorithm uses exchange. Without proof, a locally attractive choice is only a hypothesis.

Consider unlimited coins of values 1, 3, 4, target 6; minimize the number of coins. The largest-coin-first rule takes 4, then 1 and 1, for three coins. The feasible alternative 3+3 uses two coins, which is optimal because no single coin equals 6. This refutes the rule for arbitrary positive denominations. The existence of one failing coin system does not refute greedy for every system or every optimization problem.

A dynamic-programming candidate uses a sufficient state: for this unlimited-coin problem with fixed denominations, let D(a) be the minimum number of coins required to form amount a. Set D(0)=0. For a>0, take the minimum of 1+D(a−c) over coins c≤a, treating impossible subproblems as infinity. Each valid solution ends in one such coin, so the recurrence covers all possible last choices; positive denominations make dependencies smaller. The example with a coin of value 1 has no unreachable nonnegative amounts. The values for amounts 0 through 6 are 0,1,2,1,1,2,2. For m denominations and target A, bottom-up evaluation takes O(mA) arithmetic operations and O(A) stored values in the unit-cost model. This is pseudopolynomial in A, not necessarily polynomial in its bit length. If inventory is limited, amount alone may not encode the remaining allowed coins; the state or recurrence must change. Full derivation, implementation and advanced comparisons are deferred to modules 20 and 21. Here the lesson is rejecting an unsupported local-choice rule and formulating a state obligation, not memorizing coin-change code.

### 7.4 Other pattern combinations and interface obligations

In a composite algorithm, each stage has an output contract which must satisfy the next stage's input requirements. Valid parts do not automatically form a valid whole. Record the cost of each stage, data representation, transformations and loss of information. For example:

| Composition | Interface to establish | Risk to test |
|---|---|---|
| Sort copy → adjacent scan | Sorted order, equality grouping and unchanged caller | Mutating source; losing identity when indices requested |
| Normalize identifiers → hash set | Normalization exactly matches intended equality | Collapsing distinct entities or failing to merge equivalent keys |
| Prefix sums → range query | Correct indexing and associative additive operation, consistent numeric model | Off-by-one; changes invalidate stored sums |
| Graph construction → topological processing | Graph edges represent actual dependency direction; acyclic or explicit cycle failure | Missing edges, duplicate counting, unsatisfied prerequisites |
| Filter candidates → top-k heap | Filter retains every item needed under exact or stated approximate policy; tie rule maintained | Filtering removes true nearest item; ties or stale priority |
| Approximate retrieval → exact reranking | Candidate set, metric and tie policy explicit; quality evaluated against exact baseline | Reranking cannot recover items omitted by retrieval |

Proof obligations are compositional: establish stage 1 output properties, show stage 2 may rely on those properties, and prove the composition satisfies the original requirement. Add interface-focused counterexamples (e.g. transformed keys with same normalized value but different intended identity). Costs may add for sequential stages, but peak memory depends on overlapping live data. Do not hide copying, indexing build time, transfers, output materialization or validation.

## 8. Real-world engineering applications and trade-offs

These are illustrative engineering scenarios, not claims about any particular employer or deployed system. Revisit with actual workload constraints in DSA 29–32 and relevant system design disciplines.

| Scenario | Candidate and required properties | Alternatives, limitations and verification |
|---|---|---|
| Batch ingestion deduplication | Hash keys when exact equality and bounded batch memory are defined | Sort/group for ordering or external processing; validate composite keys, event identity, null policy and repeated IDs across batches. A local set is not distributed exactly-once processing. |
| Indexing and repeated lookups | Sorted index or hash index depending on query types, ordering and updates | Include index build/storage, update and consistency costs. Measure representative read/write mix, not a single lookup. |
| Top-k model candidates | Heap or selection if score and tie policy defined | Compare against exact full ordering for small inputs; if k grows or all ordered results required, re-evaluate trade-offs. |
| Similarity retrieval | Exact baseline then approximate candidate if quality loss permitted | Use explicit metric, recall@k and ties, latency and memory; no claim of exact results for approximate index. |
| Resource scheduling | Priority queue, greedy or optimization model subject to dependency/resource constraints | Local priority does not establish global optimality. Counterexamples with concurrent tasks and resource limits may require revised model or a bounded heuristic. |
| Streaming monitoring | Windowed counts, sketches or bounded state if semantics permit | Exact arbitrary-domain deduplication over an unbounded history cannot generally be represented by fixed finite memory; restrict window/domain or explicitly negotiate approximation. |

Trade-offs are workload-specific. For resource planning, ask whether the optimization changes throughput, latency, memory, output accuracy, maintainability or operational complexity. A simple method may be preferable when inputs are small or the cost of data movement dominates. A fast expected-cost method may be risky if worst-case latency matters. An exact algorithm may be required by a financial or safety contract even when an approximate approach is cheaper. Never exchange exactness for speed without explicit authorization.

### 8.1 Risk-driven pattern review

For substantial changes, document a clear baseline and decision question. Verify correctness or approved quality bounds before benchmarking. Record actual distributions, adversarial scenarios, resource scope, runtime versions, failure policy and reproducibility. Use synthetic or authorized data and bounded local execution. Do not deliberately exhaust shared memory or compute to demonstrate a bad complexity class. Use operation counts, small controlled tests and target monitoring. F03 holds empirical evidence; F05 holds cost assumptions; F04 holds regression and oracle evidence. Preserve rejected candidates so future changes can revisit them instead of repeating old mistakes.

## 9. Common mistakes, guided practice and independent exercises

### 9.1 Troubleshooting reference

| Symptom | Likely issue to investigate | Diagnostic action |
|---|---|---|
| Pattern chosen because question says subarray | Contiguity mistaken for safe shrinking | Define feasibility monotonicity; test signed values and empty/no-solution cases |
| Binary search returns plausible boundary but misses earlier valid point | Predicate not monotone or wrong direction | Enumerate small domain, inspect false/true transitions, verify bounds and sentinel |
| Pair pointers miss a match | Missing ordering or wrong elimination argument | Trace extreme endpoints, test unsorted and duplicate inputs |
| Set reports repeat on singleton | Insert before membership check | Trace empty initial state; retain singleton regression |
| Sorted-copy solution returns wrong indices | Output contract lost under transformation | Carry original identity or select another method |
| Greedy works on samples but fails optimum | Local decision not globally safe | Construct a case where a different first choice is better; compare exact baseline |
| DP returns inconsistent results for same state | State insufficient or invalid dependency order | Construct two histories with same recorded state but different valid futures |
| Two implementations agree but known expected differs | Shared specification or logic error | Revisit contract and independent expected values |
| No counterexamples discovered | Limited test domain or search not adversarial | State search limits, prove general claim independently |
| Fast candidate exceeds real memory | Auxiliary model omitted copy, table or runtime overhead | Account for live data and measure correct resource scope |
| Fix only rejects all troublesome inputs | Contract changed without permission | Restore admissible domain or obtain explicit requirement change |

### 9.2 Guided exercises with checks

**G1 — Classify outputs.** For `[2,4,2,2]`, state Boolean existence, pair count, first repeated index and number of distinct repeated values. Check against §2.1. Explain why these are different problems and which state might be insufficient for each.

**G2 — Compare adjacent and set traces.** Trace `[2,4,2]` first without looking at §5. Then compare both traces. Verify that sorted-copy transformation preserves Boolean existence and original input order. Explain exactly which claim the example refutes. Record CE-01 with its minimality justification.

**G3 — Test a permitted window.** For `[1,2,1,1]`, limit 3, trace right additions, left removals and best length. Check: the length-two intervals `[1,2]`, `[2,1]` and `[1,1]` all qualify. The two length-three sums are both 4, and the entire list sums to 5; no longer interval qualifies, so the answer is 2. Test the shrinking rule on this case and contrast with signed CE-03. Explain why removal is safe only under the specified property, not because a window always works.

**G4 — Monotone boundary.** Trace `[False,False,True,True]` using half-open bounds, predict 2, then run the lab. Verify empty list returns 0, all-false length n returns n, all-true nonempty returns 0. State the invariant and termination measure.

**G5 — Test evidence critique.** Explain why three expected mismatches passing `test_rejected_patterns` is a good test result but not evidence those broader claims are correct. Calculate finite-domain group counts and identify which overlap or repeat. Explain why execution evidence cannot replace a proof.

### 9.3 Independent practice — do not consult complete solutions

Perform each task without AI, notes or a known solution for the first attempt. Save your contract and initial reasoning before implementation. If you use a hint afterward, label that attempt assisted and schedule a fresh task. Expected assessment criteria are supplied, not complete solutions.

| ID | Independent task | Required evidence |
|---|---|---|
| I1 | Construct a nonmonotone Boolean predicate sequence where the exact `first_true` rule misses the first true index. State what would have to change to make the strategy valid. | Explicit input, expected result via linear scan, actual trace, violated property, minimality if claimed, corrected strategy; no invented monotonicity |
| I2 | Change DSA-DEMO-001 to return the index of the first repeated occurrence in a left-to-right scan, or −1 if none. Compare at least two strategies. | New contract, tie semantics, baseline, candidate matrix, proof, cost and independent tests |
| I3 | Choose for arbitrary integer duplicate existence when total extra memory is sharply limited and input mutation remains forbidden. Use a hypothetical target you clearly label. | Cost model, valid candidates, memory evidence or pending status, decision conditional on evidence, no unsupported sort-memory guarantee |
| I4 | Return whether two distinct indices sum to a target in arbitrary order; compare an ordered approach with another valid strategy. Then change output to a pair of original indices. | Explain identity-preserving preprocessing, state assumptions, proof of discarded pairs and tests for ties/duplicates |
| I5 | Generalize the range example to signed integers. Construct a new counterexample to the nonnegative shrinking rule and retain a correct bounded oracle. | Valid signed domain, original and reduced input, expected/actual trace, explicit pending advanced optimization if needed |
| I6 | Read an unseen problem involving repeated queries on a fixed sequence. Identify whether preprocessing could help and what changes with online updates. | Query and update costs, appropriate aggregate, invariant, independent tests and comparison |

### 9.4 Advanced revisit after the owner lessons

After modules 20 and 21, design an original optimization problem, propose a greedy rule, and compare with a DP or complete bounded search. Prove the greedy rule or refute it with a permitted input. If using DP, show state sufficiency, transitions, base cases, valid evaluation order and termination. Then change one constraint so the old argument must be reconsidered. Preserve both records and avoid claiming DP is automatically correct simply because greedy failed.

After modules 25, 29–32, choose a retrieval, range query or scheduling scenario, compose two patterns, prove interface assumptions, measure quality/resource trade-offs under a bounded representative workload, and present a fresh counterexample to an inappropriate alternative. After module 33, mix problem types without revealing pattern tags; infer structures from contracts and defend alternatives under a changed constraint. Use module 37 for delayed practice and module 38 for capstone evidence.

## 10. Mastery verification and progression

### 10.1 Foundational gate

| Gate | Acceptance criterion | Evidence |
|---|---|---|
| GATE-1 — Contract | Correctly identify input domain, output type, mutation and ordering without silently adding assumptions | LO1 fresh contract |
| GATE-2 — Baseline | Explain why direct method covers solution space and identify relevant bottleneck | LO2 pseudocode and cost |
| GATE-3 — Applicability | Compare at least two candidates, state necessary properties and distinguish guarantees from guesses | LO3 candidate record |
| GATE-4 — Proof | Explain invariant and all exit cases for a simple selected algorithm, or mark advanced obligation pending without claiming correctness | LO4 proof record |
| GATE-5 — Counterexample | Produce a valid failing input for an unsuitable broad claim and distinguish domain mismatch from in-domain error | LO5 trace, classification and regression |
| GATE-6 — Decision | Select defensible approach under constraints; independently run tests and distinguish resource assumptions from measurements | LO6 code, oracle results and cost |
| GATE-7 — Transfer | Reassess on an unseen task and changed constraint without unauthorized assistance; document gaps and next review | LO7 independent attempts and F13/F15 |

Pass every applicable foundational check with observable evidence. A pending proof for a specialist optimization is acceptable as an explicitly deferred preview, not as approval of that optimization; demonstrate a proven simple candidate for the foundational task. If prerequisite knowledge is weak, return to the owner lesson and reattempt a fresh problem. Do not require advanced graph, greedy, DP or retrieval mastery during initial shared-standards orientation. At later module gates, require the proof depth established by that module and actual track requirements.

### 10.2 Remediation and review

- Misread output: write contrasting contracts for existence, count and witness; solve a new contract-identification task.
- Unjustified pattern: construct a valid counterexample, prove the restricted version or choose a correct alternative; reassess on mixed problems.
- Failed invariant: identify first invalid state, use F02 to repair proof or code, and re-run independent tests.
- Weak cost reasoning: revisit F05, include preprocessing and peak storage, and state what must be measured with F03.
- Overreliance on hints: preserve assisted work, then reproduce and explain a fresh variant without notes or AI.
- Repeated mistakes: enter category, observed symptom, verified or pending cause, action and next review in F15; record outcome with F13.

Use delayed recall and a novel variant, not simply the same solved example, to verify retention. Keep every earlier attempt and distinguish evidence of a working implementation from evidence of personal competence. During real assessments, follow the actual permitted resources and confidentiality conditions. This standard helps you learn to choose algorithms; it does not authorize accessing hidden tests, redistributing restricted questions or substituting AI for independent assessment.

### 10.3 Final self-defense questions

1. What property allows the chosen algorithm to exclude work, and what happens if it is absent?
2. Does my counterexample satisfy the original task and candidate preconditions? Which claim does it refute?
3. Could a different output, mutation rule, value domain or workload invalidate my current choice?
4. Have I justified both correctness and cost, including all preprocessing and validation?
5. What do the observed tests establish, and what remains unproven or unmeasured?
6. Can I implement, test and defend a fresh related solution without memorized code or unauthorized assistance?

If these answers are precise, recorded and independently demonstrated at the appropriate depth, proceed to the next learning step under the module's readiness rules. Continue applying F10 throughout the DSA stage. Keep unresolved evidence explicit; neither completion of the authored guide nor a pattern label establishes learner mastery.
