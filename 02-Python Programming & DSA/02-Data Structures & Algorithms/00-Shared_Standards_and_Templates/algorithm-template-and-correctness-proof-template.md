# Algorithm Template and Correctness Proof Template

| Curriculum metadata | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `02-Data Structures & Algorithms/` |
| Module | `00-Shared_Standards_and_Templates/` |
| File | `algorithm-template-and-correctness-proof-template.md` — F02 (02/15) |
| Audience | DSA beginner with foundational Python knowledge |
| Level | Foundational working use → advanced proof-record application |
| Schema | F02 v1.0 review candidate |

## 1. Purpose, learning outcomes and scope

Writing an algorithm is not merely writing code that produces the expected answer on a sample. It is designing a procedure whose result satisfies a precisely defined problem for every admissible input. A correctness proof explains why this holds. This document teaches a repeatable way to design, reason about, document and review such a procedure before and after implementation.

By the end of the foundational pass, you should independently be able to:

- Translate a problem into an input/output contract, including assumptions and mutation rules.
- Derive a simple baseline and identify a justified improvement rather than guess a pattern.
- Write implementable pseudocode and trace its state on normal and boundary inputs.
- Formulate a meaningful loop invariant, prove initialization and preservation, establish the postcondition on every exit, and show termination.
- Distinguish a correctness proof from example-based testing, and distinguish functional correctness from resource feasibility.
- Complete the blank F02 record, associate it with independently checked code and tests, and defend a fresh solution without AI assistance.

At later revisits, use induction for recursion, exchange arguments for suitable greedy algorithms, state/transition reasoning for dynamic programming (DP), and representation invariants for data structures. You are not required to master these advanced techniques during orientation.

### 1.1 Curriculum alignment

Reuse Stage 1's `01-Computational-Thinking-and-Program-Design/` (contracts, pseudocode, dry runs and invariants), `03-Control-Flow-and-Iteration/` (loops and termination), `04-Functions-Scope-and-Functional-Programming/` (function contracts) and `05-Problem-Solving-Collections-and-Algorithmic-Habits/` (basic costs and collections). Revisit Stage 1 `09-Testing-and-Systematic-Debugging/` if tests are unfamiliar.

Before beginning, check that you can explain list indexing and `range`, trace a loop over `[2, 4, 2]`, distinguish `set()` from `{}`, state a function's return type, and write a test for an empty input. If not, return to the corresponding Stage 1 owner. Discrete-mathematics readiness is assessed in DSA `00-Stage-3-Overview/`.

| DSA owner (module ID) | What to deepen later |
|---|---|
| 01 — Complexity and Big-O | Cost models, asymptotic bounds and resource budgets |
| 02 — Coding Interview Method and Correctness | Formal invariants, induction, exchange arguments, state definitions and communication |
| 03 — Python Interview Coding Toolkit | Implementation details, runtime limitations and harnesses |
| 04 — Arrays/hashing and related sequence modules | Hash assumptions and pattern-specific invariants |
| 08, 10 | Binary-search boundaries, sortedness and sorting correctness |
| 09 | Recursive and divide-and-conquer proofs |
| 11–12, 15–17, 25 | Data-structure representation and operation invariants |
| 19–21, 23, 28 | Backtracking, greedy, DP and hybrid proof obligations |
| 29–32 | Exact versus approximate guarantees and applied workload contracts |
| 33–38 | Independent pattern selection, assessment and capstone defense |

F02 owns the reusable proof record and introductory application, not the entire theory of those modules. Use it together with [README.md](README.md) (F01), and later with the following exact sibling filenames. A link to a scheduled file is a navigation reference, not evidence that it has already been authored.

| Companion file | Responsibility |
|---|---|
| [problem-record-and-source-attribution-template.md](problem-record-and-source-attribution-template.md) (F11) | Problem provenance, stable ID, attempts |
| [pattern-recognition-and-counterexample-template.md](pattern-recognition-and-counterexample-template.md) (F10) | Pattern applicability and rejected candidates |
| [complexity-and-constraint-analysis-template.md](complexity-and-constraint-analysis-template.md) (F05) | Detailed derivations, cost model and budgets |
| [python-reference-implementation-and-test-template.md](python-reference-implementation-and-test-template.md) (F12) | Code, test plan, implementation revision |
| [brute-force-oracle-and-differential-testing-template.md](brute-force-oracle-and-differential-testing-template.md) (F04) | Independent checks, regression evidence |
| [applied-algorithm-benchmark-template.md](applied-algorithm-benchmark-template.md) (F03) | Measurement when it affects the decision |
| [readiness-rubric-and-remediation-template.md](readiness-rubric-and-remediation-template.md) (F13) and [spaced-repetition-and-error-log-template.md](spaced-repetition-and-error-log-template.md) (F15) | Independent mastery, gaps and reattempts |

## 2. Fundamental concepts

### 2.1 Problem, algorithm and implementation

A **problem** describes what answer is required. An **algorithm** describes a finite, unambiguous procedure intended to produce that answer. An **implementation** realizes that procedure in a particular programming language and environment. For a terminating computational task, a correct algorithm must stop and satisfy the specification. A logically sound algorithm can still be implemented incorrectly; a working implementation on five examples does not automatically establish that its underlying algorithm is correct.

Consider searching a collection for a value. Whether the task asks for existence (`True`/`False`), the first matching index, all matching indices, or a count is a problem requirement. Scanning from left to right is an algorithmic choice. A Python `for` loop is one implementation choice. The same scan may need different state and return rules for each contract.

A **baseline** is a simple reference approach. It need not be slow or use nested loops; it must be understandable and correct. An **optimized candidate** reduces a relevant cost, subject to the same requirements. Optimization may trade time for memory, preprocessing for query time, or simplicity for resource control. Do not call a different problem's solution an optimization.

### 2.2 The contract

A **precondition** states what must hold before an algorithm is called. A **postcondition** states what it promises on return, assuming the precondition held. An **assumption** is a condition used in the reasoning, such as input stability or the ordering of keys. A **side effect** is an observable change beyond the returned value, such as mutating an input list or writing a file. State which side effects are allowed, required or forbidden.

For example, a function returning whether a list contains `target` can accept an empty list, require exact integers, promise a Boolean result, and forbid mutation. If the input need not be sorted, do not quietly assume sortedness. A different function may accept only sorted data, but it then solves a narrower contract and is not a drop-in replacement.

| Contract element | Question to ask |
|---|---|
| Domain | What types, sizes, ranges and representations are admissible? |
| Output | What is returned, including type, ordering, ties, failure and empty input? |
| Semantics | What counts as equal, valid, optimal or equivalent? |
| State | Can inputs change? May the algorithm mutate, allocate or retain data? |
| Invalid input | Must it reject, recover, or assume caller validation? |
| Resource constraints | Are time, memory, precision or output-size bounds contractual? |

Functional core assumptions and public-boundary validation are different. A type annotation documents intent but does not enforce the input domain at runtime. If invalid inputs are in scope, specify the exception or error behavior and verify it independently. If a core assumes valid inputs, its proof does not cover invalid calls. Resource failure and external interference also need explicit handling if promised by the contract.

### 2.3 State, pseudocode and dry runs

**State** is the information maintained during execution: index, accumulator, queue, set, current best answer or other variables. Pseudocode expresses steps without depending on exact Python syntax; define indexing, interval conventions and branch behavior. A dry run traces concrete state changes for a specific input. It helps discover a candidate invariant but is not itself a universal proof.

Use half-open ranges `[start, end)` (start included, end excluded) consistently unless another convention is explicitly chosen. For `a = [2, 4, 2]`, the prefix `a[0:2]` is `[2, 4]`. In proof notation, this describes a conceptual prefix; it does not require constructing a Python slice. Actual slicing would introduce additional work and storage.

### 2.4 What correctness means

For every input satisfying the precondition, **partial correctness** means that if the algorithm terminates normally, its result satisfies the postcondition (and any required state guarantees). **Termination** establishes that execution finishes under the specified computational model. Together they establish **total correctness** for that model. For a contract that permits defined exceptional outcomes, reason about those paths explicitly as well.

A program could loop forever while never returning an incorrect value. Partial correctness alone would not guarantee usefulness. Conversely, returning immediately is terminating but might be wrong. Both obligations matter. A proof of an abstract algorithm assumes its primitive operations behave as modeled and finish; it does not establish that a particular machine has enough memory, that a network never fails, or that arbitrary Python objects obey well-behaved equality.

Notation used below:

| Symbol | Meaning |
|---|---|
| `n` | Input list length |
| `i`, `j` | Zero-based positions |
| `∃` | There exists at least one |
| `∀` | For every |
| `⇒` | Implies |
| `⇔` | If and only if (both directions) |
| `∅` | Empty mathematical set; Python uses `set()` |

A proof should justify the contract for all allowed inputs, including counterintuitive ones. A single valid counterexample can disprove a universal claim; many successful tests cannot prove that claim for an unrestricted domain. Exhaustive testing can establish behavior over a genuinely finite tested domain under suitable assumptions, but that does not extend automatically to larger domains or a different implementation.

## 3. How to derive a proof-driven algorithm

Use this process on every substantive algorithm, scaling the amount of documentation to its complexity and risk.

```text
Clarify problem and contract
          |
          v
Derive baseline and establish its correctness
          |
          v
Locate repeated work or resource bottleneck
          |
          v
Propose candidate + check applicability + seek counterexamples
          |
          v
Define state, transitions, pseudocode and proof obligations
          |
          v
Prove safety / correct output / termination
          |
          v
Analyze constraints and compare candidates
          |
          v
Implement, independently test, review and record evidence
          |
          v
Defend without notes; remediate and reattempt if needed
```

The arrows are not irreversible. If the proof fails, revisit the candidate. If the memory budget cannot be met, compare alternatives while preserving the contract. If the specification is ambiguous, resolve it before interpreting a failure. Never weaken a requirement merely to pass tests unless the changed contract is explicitly accepted and recorded as a new revision.

### 3.1 Loop invariants: the central beginner technique

A loop invariant is a logical property that holds at a designated point on every continuing iteration, typically before checking the loop condition. It relates current state to the part of the problem already solved. It need not be true at every intermediate statement inside a loop body, but must be restored by the next designated boundary.

Example: when counting a target in a list, immediately before processing position `i`, `count` equals the number of occurrences in the first `i` elements. `count >= 0` alone is true but too weak to establish the final count.

| Proof obligation | How to satisfy it |
|---|---|
| Initialization | Use the precondition and initial assignments to establish the invariant before the first iteration, even if the loop is skipped. |
| Preservation | Assume the invariant and guard are true; show that each non-returning path restores the invariant at the next boundary. Justify indexing and other preconditions of operations. |
| Exit / postcondition | Combine the invariant with the false guard to establish the required result. Justify every early return separately. |
| Termination | Give a finite iteration argument or a nonnegative integer measure that strictly decreases on each continuing iteration. |

A useful design trick is to work backward from the postcondition. If the result must describe the entire list, make the invariant describe the processed prefix. If the goal is to eliminate impossible answers, track exactly which possibilities remain. Include bounds on indices so you can show that accesses are legal.

A **loop variant** (termination measure) is different from an invariant: its purpose is progress rather than stable truth. For a scan over `n` elements with next index `i`, use `n - i`. Initially it is nonnegative; when a continuing iteration increments `i`, the measure decreases by one and stays nonnegative. There cannot be infinitely many such decreases. Decreasing a quantity without a lower bound, or decreasing a real-valued quantity that can approach zero without reaching it, is not by itself a termination proof.

### 3.2 Guided demonstration: count a target

Contract: ordinary finite list of exact integers, exact integer target, stable input, return the number of equal elements, no mutation. The core assumes valid inputs.

```text
COUNT_TARGET(a, target):
    i = 0
    count = 0
    while i < length(a):
        if a[i] == target:
            count = count + 1
        i = i + 1
    return count
```

For `a = [3, 1, 3]`, `target = 3`:

| Next index `i` | Processed prefix | `count` | Next action |
|---:|---|---:|---|
| 0 | `[]` | 0 | Match at 0 |
| 1 | `[3]` | 1 | No match at 1 |
| 2 | `[3, 1]` | 1 | Match at 2 |
| 3 | `[3, 1, 3]` | 2 | Exit, return 2 |

Invariant: `0 <= i <= n`, input remains unchanged, and `count` equals the number of target occurrences at indices `0` through `i-1`.

- Initially `i = 0` and no element has been processed, so `count = 0` is correct.
- When `i < n`, the next access is valid. If `a[i] == target`, incrementing the count incorporates precisely that occurrence. Otherwise the count must remain the same. Incrementing `i` extends the processed prefix by exactly one element; no input writes occur.
- On normal exit, `i >= n`; combined with `i <= n`, this gives `i = n`. The invariant says the count now covers all elements.
- The variant `n - i` decreases by one per iteration and cannot become negative. The scan terminates even when `n = 0` (zero iterations).

Under bounded-size unit-cost comparisons, index and counter operations, time is Θ(n) as n grows; auxiliary state uses Θ(1) machine words under a word model. Python integer storage and arithmetic can depend on bit length; F05 handles refined costs.

### 3.3 Direct enumeration and early returns

Sometimes the simplest correctness argument is that a baseline considers every possible answer. For a Boolean existence problem, establish both soundness (every `True` has a valid witness) and completeness (if a witness exists, the algorithm will not incorrectly report `False`). For an optimization problem, feasibility is not enough: show that no feasible solution is better than the returned one. A witness means an example satisfying the requested condition, such as two distinct equal-value indices.

Early return is a legitimate optimization only when the contract is already satisfied. For first-occurrence search, encountering a match is sufficient only if all earlier positions have been ruled out. Returning `False` after a single failed comparison usually is not sufficient.

## 4. Reusable blank algorithm and correctness proof record

Copy the blank record below into your own practice workspace; do not edit the canonical template to record an attempt. Use the same stable problem ID in F02, F04, F05, F10, F11, F12 and F15. See F01 for the common evidence conventions. Keep previous failed attempts and proof revisions. `R` = required; `O` = optional. If a field is irrelevant, write `N/A — reason`; if missing, write `Pending — owner and next check`. A required unfulfilled proof or test must not be silently marked complete.

```markdown
# Algorithm and Correctness Proof Record — [problem title]

## A. Identity and traceability
- Problem ID (R):
- F02 schema version (R):
- Author / date (R):
- Attempt / revision (R):
- Assistance (R): independent / guided / assisted / worked demonstration
- Status (R): draft / checked / blocked / approved
- F11 problem and contract reference (R):
- Artifact location / evidence index (R):
- Reviewer / approval evidence (O; required for claimed approval):
- Environment + commit or code hash (R for executed evidence):

## B. Problem and contract
- Own problem statement (R):
- Input domain, type, size, bounds (R):
- Output type, semantics, tie rule / sentinel (R):
- Preconditions and assumptions (R):
- Postconditions (R):
- Mutation, side effects and determinism (R):
- Invalid-input policy (R):
- Resource constraints and computational model (R):
- Examples and boundary cases (R):

## C. Baseline and candidate
- Baseline algorithm and rationale (R):
- Baseline pseudocode (R):
- Baseline correctness and termination (R):
- Bottleneck (R):
- Selected candidate and why applicable (R):
- Candidate pseudocode (R):
- State variables / representation / transition rules (R):
- Worked trace (R):
- Rejected approach and counterexample (O; required if rejecting a claim):
- Alternative approaches and trade-offs (O):
- F10 pattern record reference (R or N/A with reason):

## D. Correctness argument
- Exact correctness claim and model (R):
- Proof technique and why suitable (R):
- Safety and representation obligations (R):
- Invariant at designated boundary (R for loop proof):
- Initialization (R for loop proof):
- Preservation, including all continuing branches (R for loop proof):
- Normal exit implies postcondition (R for loop proof):
- Early returns / other permitted exits (R):
- Termination measure or finite-work argument (R):
- No-mutation / other state guarantees (R):
- For recursion: base cases, smaller calls, induction and combination (R when applicable):
- For greedy: feasibility, exchange/stays-ahead argument, optimality (R when applicable):
- For DP: state meaning, base cases, recurrence, order, final extraction (R when applicable):
- Other proof obligations / counterexamples / unresolved assumptions (R):
- Final partial/total correctness conclusion (R):

## E. Cost and feasibility
- Input size parameters and primitive operation costs (R):
- Baseline time / auxiliary and output space (R):
- Candidate time / auxiliary and output space (R):
- Best / worst / expected / amortized labels as relevant (R):
- Constraint feasibility and trade-offs (R):
- F05 analysis reference (R):
- F03 measurement reference or not applicable (R):

## F. Implementation and verification
- F12 implementation path + revision (R):
- Proof-to-code correspondence (R):
- F04 oracle / independent expected outcomes (R):
- Normal, boundary, invalid and regression cases as applicable (R):
- Verification method, command and observed result (R):
- Evidence location, environment and revision (R if executed):
- Limitations / unverified cases / resource risks (R):
- Failed attempts and correction links (R or N/A with reason):
- Independent defense / F13 readiness evidence (R or pending):
- F15 error / next-review record (R or pending):
- Final review decision and open actions (R):
```

### 4.1 How to fill each section

| Section | What makes it useful | Common inadequate entry |
|---|---|---|
| A | Lets a reviewer identify exactly which attempt and artifacts were checked. | “Passed” without command, revision or evidence. |
| B | Makes correctness objectively assessable. | “Return the duplicate” without defining which duplicate or output type. |
| C | Makes design reproducible and exposes assumptions. | “Use hashing, it is fast.” |
| D | Connects all reachable states and exit paths to the required behavior. | “The loop works because it checks all elements” without proof of what is checked. |
| E | Separates resource suitability from correctness. | “O(n), so it meets every time limit.” |
| F | Binds the argument to code, observations, review and learning progress. | Sample output only, or fabricated approval. |

A short practice record can use a few sentences per section. A high-risk or complex algorithm may require explicit lemmas, more extensive counterexamples, independent review and a traceability table. The goal is evidence quality, not document length.

## 5. Completed example — DSA-DEMO-001: duplicate existence

This is an original instructional worked demonstration, not an independent learner submission. It uses the same example ID and algorithm choices as the module roadmap and F01 orientation. The proof and code below define the valid-input core; the checked boundary is a separate interface.

### A. Identity and traceability

- Problem ID: `DSA-DEMO-001`; schema: F02 v1.0; author: instructional example; date: 15 December 2026; revision: F02 worked example 1.
- Assistance: worked demonstration; status: `checked` within the local execution and reasoning scope, not learner-approved.
- F11 source: original curriculum example; no external problem ID. Contract: §5 B below. The F02 demonstration, proof, code and local evidence are contained in this file. Separate learner records are not yet created.
- Implementation evidence: §6; reviewer/approval: not claimed. Environment and code digest are recorded with the execution result.

### B. Problem and contract

Given a finite ordinary Python list of exact integers `values`, determine whether two different positions contain equal values.

Precondition: `values` is an ordinary built-in list, each item has exact type `int` (not `bool`), and the list does not change during execution. No sortedness, positivity or uniqueness is assumed. For mathematical reasoning, primitive operations complete normally and sufficient execution resources exist. Let `n = len(values)`.

Postcondition: return a Boolean `result` such that

```text
result == True  ⇔  ∃ i,j: 0 <= i < j < n and values[i] == values[j]
```

The input must remain unchanged in both order and contents. The core need not validate invalid arguments; a separate checked boundary rejects non-exact-list objects or non-exact-integer elements with `TypeError`. This explicitly excludes custom list subclasses and user-defined equality/hash behavior. No external side effects, no randomness, and no requirement to return an actual pair, count duplicates or determine identity of records. Numeric equality is the intended criterion.

| Input | Expected | Reason |
|---|---|---|
| `[]` | `False` | No pair exists |
| `[0]` | `False` | Only one position |
| `[2, 4, 2]` | `True` | Positions 0 and 2 match |
| `[2, 4, 6]` | `False` | All distinct |
| `[-1, 0, -1]` | `True` | Negative integers are allowed |
| `[0, 0]` | `True` | Two positions, equal value |
| `[3, 3, 3]` | `True` | Existence, not number of pairs |
| `[1, 2, 3, 1]` | `True` | Late match |

A hypothetical planning constraint of `n <= 100,000` will be used for cost comparison only; the code does not enforce it. No wall-clock or memory acceptance budget has been measured in this example.

### C. Baseline and optimized candidate

The direct approach is to compare every pair of distinct positions, stopping as soon as a match is found. Enumerate only pairs with `i < j`; equality is symmetric for exact integers, so reversing the pair adds no information.

```text
DUPLICATE_BRUTE(values):
    n = length(values)
    for i from 0 up to but excluding n:
        for j from i+1 up to but excluding n:
            if values[i] == values[j]:
                return true
    return false
```

For `[2,4,2]`, compare `(0,1)` (unequal) and `(0,2)` (equal), then return `True`. If no match exists, every permitted pair is examined. All accesses are valid by the loop bounds; each loop is finite. No input writes occur. Thus a returned `True` has a valid witness, and a returned `False` proves no witness exists. The procedure terminates.

The bottleneck on an all-distinct list is repeated comparison of each value with later values. Instead, maintain a set of values from positions already examined. When the next value appears in the set, it must have been encountered before. This is applicable because exact integers are hashable and have consistent equality/hash semantics.

```text
DUPLICATE_SEEN(values):
    seen = empty set
    for each x in values, in input order:
        if x is in seen:
            return true
        insert x into seen
    return false
```

State: `i` is a conceptual index of the next element, `seen` is the set of prior distinct values, `x` is the current value. `i` advances implicitly in the Python `for` loop. The mathematical set is unordered; trace displays are not a claim about its iteration order.

```text
values: [ 2 | 4 | 2 ]
index:    0   1   2
          ^
seen:    ∅

values: [ 2 | 4 | 2 ]
              ^
seen:    {2}

values: [ 2 | 4 | 2 ]
                  ^
seen:    {2, 4}  -> 2 is already present -> return True
```

| i | x | seen before | Decision | seen after |
|---:|---:|---|---|---|
| 0 | 2 | ∅ | Not present, insert | `{2}` |
| 1 | 4 | `{2}` | Not present, insert | `{2, 4}` |
| 2 | 2 | `{2, 4}` | Present, return `True` | Unchanged |

For `[2,4,6]`, three insertions occur and the loop returns `False`. For `[]`, there are no insertions and the result is `False`.

Rejected candidate: compare only adjacent elements of the original unsorted input. Counterexample `[2,4,2]` satisfies the contract, but the two adjacent comparisons are unequal. This refutes the unsorted adjacent-only approach, not an approach that first sorts. Sorting then scanning adjacent items is valid if sorting preserves the multiset; mutation restrictions and sorting memory must be accounted for. F10 record: this applicability and counterexample demonstration; a separate learner record is pending.

### D. Candidate correctness proof

**Claim.** For every admissible input, `DUPLICATE_SEEN` terminates with the specified Boolean answer and leaves `values` unchanged.

**Invariant.** Immediately before processing conceptual index `i` (or at normal exhaustion), provided no early return has occurred:

1. `0 <= i <= n`.
2. Every pair of different positions in the prefix `values[0:i]` has different values; the prefix contains no duplicate.
3. `seen` is exactly the mathematical set of values in that prefix.
4. The input is unchanged from entry.

The second condition is essential: a set can represent the values of a prefix even when that prefix contains duplicates. The representation condition alone cannot prove that a normal exit means no duplicate. The invariant's distinctness condition is possible precisely because a duplicate triggers immediate return.

**Initialization.** Before processing any element, `i = 0`. The prefix is empty, contains no duplicate (there is no pair), and `seen` is empty. The input has not been modified. All four clauses hold, even when `n = 0`.

**Preservation and safety.** Suppose the invariant holds at index `i < n`. The access to `values[i]` is valid. Write `x = values[i]`.

- If `x` belongs to `seen`, clause 3 gives an earlier position `j < i` whose value equals `x`. The two positions are distinct, so the existence postcondition is true. Returning `True` is correct on this branch; there is no next iteration to establish.
- If `x` does not belong to `seen`, clause 3 means it differs from every earlier element. Clause 2 ensures the earlier prefix is itself distinct. The extended prefix is therefore also distinct. Inserting `x` updates `seen` to exactly the set of the extended prefix. Advancing `i` by one gives `i+1 <= n`, and no input write occurred. All invariant clauses hold again.

**Normal exit.** The finite scan has exhausted the list, so the conceptual index is `n`. (The proof does not depend on a Python loop variable having that value after the loop.) By clause 2 the entire list has no duplicate. Returning `False` satisfies the postcondition. The empty and singleton cases follow from the same reasoning; they need no special-case code.

**Termination.** The measure `n - i` starts nonnegative and decreases by one for each continuing iteration. There are at most `n` iterations, with possible earlier return. The assumptions guarantee that each primitive operation completes. Thus there is no infinite scan.

**State guarantee.** Only a newly allocated local set is modified. Integer objects are immutable; no list item is replaced, appended or reordered. Input stability is assumed and preserved by this implementation.

**Conclusion.** Initialization and preservation establish the invariant inductively on continuing iteration boundaries. The early-return and normal-exit arguments establish partial correctness, and the finite-scan argument establishes termination. Together they establish total correctness of the candidate for the stated model. This is not a proof for arbitrary custom objects, concurrent mutation, or exhausted machine resources.

For the checked boundary in §6, exact type checking of the list and its elements precedes the core. A non-list is rejected before iteration; an invalid element in an ordinary list causes `TypeError`; all valid inputs reach the proved core. No mutation occurs in either path. This is an explicitly narrower implementation choice than accepting list subclasses; it makes the proof's ordinary-list assumption executable at the public boundary.

### E. Complexity and constraint feasibility

Let `n` be list length. Use bounded-size integer equality/hash, constant-cost indexing and reference operations, and a word model with indices fitting in words. In Python, arbitrary-precision integer operations may depend on bit length. A hash table is assumed to have expected constant-time lookup/insertion and amortized resizing for the usual expected-time analysis, not guaranteed constant time for every input.

For all-distinct inputs the baseline checks `(n-1) + (n-2) + ... + 1 = n(n-1)/2` pairs. For `n=4`, this is 6; for `n=100,000`, it is 4,999,950,000. The first pair can match, so the best case for `n>=2` needs only constant work. The set scan checks at most `n` elements, inserting at most `n` distinct values; all-distinct input realizes the maximal number of insertions.

| Cost | Pair enumeration | Set scan |
|---|---|---|
| Best-case core time (`n>=2`) | Θ(1) | Θ(1) |
| Worst-case core time | Θ(n²) | O(n²) under pathological hash-table collisions in the stated model |
| All-distinct typical/expected cost under stated hash assumptions | Θ(n²) | Θ(n) |
| Worst-case auxiliary space | Θ(1) words | Θ(n) stored entries |
| Output space | Θ(1) Boolean | Θ(1) Boolean |

These bounds describe growth, not exact bytes or seconds. The checked wrapper scans the entire valid list for type validation before calling the core, so its best-case time on valid inputs is Θ(n), not Θ(1). Expected cost is conditional on the hashing model, not a universal average over unspecified inputs; amortized growth concerns sequences of operations. Input storage is not counted in auxiliary space. For an actual memory cap, count input, output, allocator overhead and interpreter memory as applicable.

Choose the set candidate when expected performance matters and additional storage is acceptable. Pair enumeration is a useful independent oracle on small inputs and uses little working memory. For a strict budget, compare valid alternatives, including sort-and-scan on a copy when mutation is forbidden; do not assume Python sorting has constant auxiliary memory. No actual time or memory budget is certified here. F05 and F03 full records are deferred to their respective files; this example supplies preliminary cost reasoning, and no benchmark is claimed.

### F. Implementation and verification plan

Implementation and tests: §6. The code names match the pseudocode. `duplicate_brute` provides a structurally different reference, and fixed known-answer tests independently check both approaches. The guided count example is checked separately. F12/F04 learner-specific records are pending; the included code and tests are self-contained demonstrations. Use the verified local results below, preserve counterexamples, and complete a fresh independent attempt before recording readiness in F13/F15.

## 6. Practical Python implementation and verification

Save this entire Python block as `proof_demo.py` in a separate practice directory. Run `python proof_demo.py` using Python 3.10+ syntax and standard-library modules. Only the actual interpreter reported below has been execution-tested. No packages need installation.

```python
from itertools import product
from random import Random
import unittest


def count_target(values: list[int], target: int) -> int:
    """Count target occurrences; assume a valid, stable input."""
    i = 0
    count = 0
    while i < len(values):
        if values[i] == target:
            count += 1
        i += 1
    return count


def duplicate_brute(values: list[int]) -> bool:
    """Compare each pair of distinct positions until a match is found."""
    n = len(values)
    for i in range(n):
        for j in range(i + 1, n):
            if values[i] == values[j]:
                return True
    return False


def duplicate_seen(values: list[int]) -> bool:
    """Detect a repeated integer without mutating a valid input."""
    seen: set[int] = set()
    for x in values:
        if x in seen:
            return True
        seen.add(x)
    return False


def checked_duplicate(values: list[int]) -> bool:
    """Reject inputs outside the exact-list, exact-int boundary."""
    if type(values) is not list or any(type(x) is not int for x in values):
        raise TypeError("expected an ordinary list of exact integers")
    return duplicate_seen(values)


class ProofDemoTests(unittest.TestCase):
    def test_known_answers(self):
        cases = [
            ([], False), ([0], False), ([2, 4, 2], True),
            ([2, 4, 6], False), ([-1, 0, -1], True),
            ([0, 0], True), ([3, 3, 3], True), ([1, 2, 3, 1], True),
        ]
        for values, expected in cases:
            for fn in (duplicate_brute, duplicate_seen, checked_duplicate):
                with self.subTest(values=values, function=fn.__name__):
                    data = values.copy()
                    self.assertIs(fn(data), expected)
                    self.assertEqual(data, values)

    def test_invalid_boundary(self):
        class CustomList(list):
            pass

        invalid = [None, (1, 2), [True, 1], [1, "1"], [[1]], CustomList([1])]
        for bad in invalid:
            with self.subTest(value=bad):
                with self.assertRaises(TypeError):
                    checked_duplicate(bad)

    def test_exhaustive_small_domain(self):
        for n in range(7):
            for items in product((-1, 0, 1), repeat=n):
                values = list(items)
                reference_data = values.copy()
                candidate_data = values.copy()
                expected = duplicate_brute(reference_data)
                self.assertIs(duplicate_seen(candidate_data), expected, values)
                self.assertEqual(reference_data, values)
                self.assertEqual(candidate_data, values)

    def test_seeded_cases(self):
        rng = Random(42)
        for _ in range(500):
            n = rng.randrange(41)
            radius = rng.choice([2, 50, 1000])
            values = [rng.randint(-radius, radius) for _ in range(n)]
            reference_data = values.copy()
            candidate_data = values.copy()
            self.assertIs(duplicate_seen(candidate_data), duplicate_brute(reference_data), values)
            self.assertEqual(candidate_data, values)
            self.assertEqual(reference_data, values)

    def test_count_target(self):
        cases = [([], 3, 0), ([3], 3, 1), ([2], 3, 0),
                 ([3, 1, 3], 3, 2), ([-1, 0, -1], -1, 2)]
        for values, target, expected in cases:
            with self.subTest(values=values, target=target):
                before = values.copy()
                self.assertEqual(count_target(values, target), expected)
                self.assertEqual(values, before)


if __name__ == "__main__":
    unittest.main(verbosity=2)
```

### 6.1 Proof-to-code correspondence

| Proof idea | Python implementation |
|---|---|
| Empty prefix / initialization | `seen = set()` before the scan |
| Process next valid index | `for x in values` visits the stable list in order |
| Witness from a previous position | `if x in seen: return True` occurs before insertion |
| Extend a distinct prefix | `seen.add(x)` only after a failed membership test |
| Exhausted distinct input | `return False` outside the loop |
| No mutation | Writes target local variables and the local set, not `values` |
| Exact input-domain boundary | `type(values) is not list` and the element type check in the wrapper |

The `or` condition short-circuits, so the element generator is not evaluated for a non-list. The element check rejects `bool` even though `bool` is a subclass of `int`. This wrapper deliberately rejects custom list subclasses to match the ordinary built-in list contract. Type hints alone would not reject these inputs. The invalid-input tests intentionally call the annotated function with out-of-domain arguments; no static-type-checker pass is claimed.

### 6.2 What the tests establish

The explicit expected values check both implementations against independently stated results. The exhaustive domain includes every list of length 0–6 over `{-1, 0, 1}`: `1 + 3 + 9 + 27 + 81 + 243 + 729 = 1,093` input lists. The 500 seeded random cases vary size and value range, including high- and low-duplicate workloads. Separate copies prevent a mutating candidate from contaminating the reference's input. Each copy is checked for unchanged contents. The independent fixed examples protect against some shared misunderstandings of the contract. The separate guided count cases check its output and mutation guarantee.

The suite has five test methods, not merely five inputs. Case groups may overlap; do not add them to claim a number of unique inputs. The exhaustive/random checks compare the valid-input cores; wrapper behavior is checked on the fixed valid and invalid cases. They do not measure runtime growth, simulate concurrency, cover arbitrary object types, or prove correctness beyond the tested domain. The logical proof remains essential.

### 6.3 Local execution evidence

Actual local run (after restoring the negative control): `CPython 3.13.5` on `Linux x86_64`. Command: `python proof_demo.py`. Extracted source SHA-256: `a3d85c2c9a123d312db082388427214176857400cbdf6265c5a351a796219c2e`. No external dependencies.

```text
test_count_target (__main__.ProofDemoTests.test_count_target) ... ok
test_exhaustive_small_domain (__main__.ProofDemoTests.test_exhaustive_small_domain) ... ok
test_invalid_boundary (__main__.ProofDemoTests.test_invalid_boundary) ... ok
test_known_answers (__main__.ProofDemoTests.test_known_answers) ... ok
test_seeded_cases (__main__.ProofDemoTests.test_seeded_cases) ... ok

----------------------------------------------------------------------
Ran 5 tests in 0.009s

OK
```

Negative-control observation: the temporary candidate returning `False` for `[0, 0]` caused `FAILED (failures=3)`. The unmodified code was restored and all five test methods passed again. The mutant is not included in the reference implementation. No benchmark, cross-version execution, static analysis or mechanized proof verification is claimed.

### 6.4 Troubleshooting and a negative-control exercise

A negative control deliberately introduces a defect to verify that a test suite can detect that particular bug. Work on a temporary copy, never a canonical implementation. Try replacing the candidate's behavior with “return False for `[0, 0]`, otherwise call the original implementation.” The fixed example and finite-domain test should detect the planted error. Record actual outcomes, restore the implementation, and rerun all tests. Detecting one mutant does not establish that the tests detect every defect.

| Symptom | Likely cause | Correction and reasoning |
|---|---|---|
| `[2,4,2]` returns `False` | Adjacent-only comparison or early false return | Track all prior values; move false return to normal exit. |
| `[7]` returns `True` | Inserted current item before testing membership | Membership must represent earlier positions only. |
| Empty input raises an index error | Unconditional indexing | Use a valid loop guard; show zero-iteration path. |
| `seen.add` raises an attribute error | `seen = {}` creates a dict | Initialize using `set()`. |
| Wrapper accepts `[True,1]` | Used `isinstance(x, int)` | Use exact-type check for this particular contract. |
| Proof claims set equality but cannot show absence | Missing distinct-prefix invariant | Add clause 2 and verify early return preserves it on continuing paths. |
| Input unexpectedly reordered | In-place sort violated contract | Avoid mutation or use a copy with revised costs. |

When a defect appears, first minimize the failing valid input. Determine whether the requirement, algorithm, proof or implementation is wrong. Preserve the original failure, revise the affected artifact, repeat the proof for all branches and rerun the test suite. Do not delete tests or special-case visible examples to make results look correct.

## 7. Advanced revisit: selecting a proof technique

These previews are for recognizing proof obligations when later lessons introduce new algorithms. Do not require mastery of all techniques to pass the initial F02 gate. The examples are mathematical illustrations; no additional executable implementations or production claims are implied.

| Algorithm family | Typical proof structure | Main question |
|---|---|---|
| Direct enumeration | Soundness, completeness and finite search | Did we consider every relevant possibility? |
| Iterative scan / binary search | Loop invariant and decreasing measure | What has been solved or ruled out? |
| Recursion / divide and conquer | Induction on smaller instances | Are smaller calls valid and is their combination correct? |
| Backtracking | Search-tree coverage and sound pruning | Can any feasible solution be incorrectly discarded? |
| Greedy optimization | Exchange argument, stays-ahead or another suitable theorem | Why can the local choice be part of an optimum? |
| Dynamic programming | State sufficiency, recurrence and induction in dependency order | Does every state mean what the recurrence claims? |
| Abstract data structures | Representation invariant and abstract operation contracts | Does each operation preserve valid structure and semantics? |
| Approximate / randomized algorithms | Explicit quality or probability guarantees under stated assumptions | Which guarantee is promised, and under what conditions? |

### 7.1 Recursion and mathematical induction

A recursive algorithm calls itself on smaller instances. Induction proves a property by establishing base cases and then showing that the property for smaller instances implies it for a larger one. A valid inductive hypothesis applies to smaller instances, not to the original instance being proved.

Example: define `SUM_PREFIX(a, k)` for a fixed finite ordinary integer list and `0 <= k <= n` as the sum of its first `k` elements. Base: `SUM_PREFIX(a, 0) = 0`. Step: `SUM_PREFIX(a, k) = SUM_PREFIX(a, k-1) + a[k-1]` for `k > 0`.

Proof: the base equals the empty sum. Assume the smaller call correctly sums the first `k-1` elements. The index `k-1` is valid; adding its value gives exactly the sum of the first `k` elements, so the contract holds. No list write occurs. Each call decreases the nonnegative integer `k` until zero, proving mathematical termination. With bounded-size arithmetic and word-cost assumptions, there are Θ(k) operations and Θ(k) live stack frames for a direct recursive implementation. In Python, recursion depth limits and arbitrary-size integer costs matter; mathematical termination does not guarantee successful execution for arbitrarily large `k`. Use the iterative version when stack constraints warrant it. DSA 09 and 02 teach the full technique.

For divide and conquer, establish that every subproblem satisfies its own preconditions, that the subproblem size strictly decreases, and that the combination step preserves the original problem's postconditions. A sorting proof, for example, needs both sortedness and preservation of the input multiset; sortedness alone would allow deleting elements.

### 7.2 Greedy exchange argument

A greedy algorithm commits to a locally preferred choice. This does not automatically guarantee global optimality. A common exchange proof starts with an optimal feasible solution and shows that it can be transformed to agree with a greedy choice without worsening its objective. Repeating the transformation or using induction on the remaining problem establishes optimality. The argument must prove feasibility after the exchange as well as objective value.

Preview: consider selecting the maximum number of mutually nonoverlapping, positive-duration intervals on a single resource, with half-open intervals `[start, finish)` and equal value per interval. Choose an interval `g` with earliest finish. In any nonempty optimal solution, let `o` be its first interval in chronological order. Since `finish(g) <= finish(o)`, replacing `o` by `g` cannot overlap any later selected interval; their starts are at or after `finish(o)`. The count stays unchanged, so some optimum starts with `g`. Apply the same argument to the smaller set of compatible remaining intervals, with the empty set as base. Every selection removes at least the selected interval; termination follows from finiteness. The resulting greedy schedule is feasible and optimal for this contract.

Change the objective to maximum total weight and the proof no longer establishes optimality: `[0,1)` and `[1,2)` of weight 1 each compete with `[0,2)` of weight 10. Earliest finish yields weight 2 while the single long interval yields 10. This is a counterexample to applying the same rule to the changed objective, not to the original unweighted problem. DSA 20 owns the detailed proof and implementation.

### 7.3 Dynamic programming (DP) state and transition proof

DP records answers to subproblems so that they can be reused. For a proof, give each state an exact mathematical meaning, justify base cases, prove transitions account for all relevant possibilities and no invalid ones, and establish evaluation order and final answer extraction. A recurrence can be mathematically correct but implemented with a wrong evaluation order or insufficient state.

Preview: count ways to climb exactly `k` steps using ordered sequences of moves of size 1 or 2. For `k >= 0`, define `W(k)` as the count. `W(0) = 1` (the empty sequence) and `W(1) = 1`. For `k >= 2`, the last move is either 1 or 2; these disjoint, exhaustive classes correspond bijectively to valid sequences for `k-1` and `k-2`. Therefore `W(k) = W(k-1) + W(k-2)`. Computing states from 0 upward is valid because both dependencies have smaller indices. Induction establishes each state and the final answer `W(n)`. The table for `k=0..5` is `1,1,2,3,5,8`. A table uses O(n) entries and Θ(n) additions; integer bit lengths grow, so this is not an unconditional linear-time bit-complexity claim. A finite iteration count establishes termination. DSA 21 owns the full topic.

If the contract changes to forbid two consecutive moves of size 2, the original recurrence no longer suffices: a state must distinguish histories relevant to future legality, or the recurrence must be redesigned. State sufficiency is a correctness requirement, not just a performance consideration.

### 7.4 Data structures and representation invariants

A representation invariant relates concrete stored state to the valid representation of an abstract object. For a stack represented by an ordinary list, the last item is the top when nonempty, the sequence from first to last represents bottom to top, and the empty representation has no top. Prove construction establishes this relationship; prove each push/pop restores it and satisfies the abstract contract. A pop on an empty stack requires the explicitly specified error or sentinel policy; do not silently invent one. A sequence of operations is correct by induction on the number of operations if initialization and every allowed operation preserve the representation and behavior. Owner modules 11–12, 15–17 and 25 develop structure-specific obligations.

For randomized or approximate algorithms, avoid stating exact correctness when the contract only promises an error probability or quality bound. Record the event, assumptions, input or randomness model, and whether a bound is theoretical or empirically observed. Later applied modules introduce their actual guarantees. A single successful experiment cannot prove a probability bound.

## 8. Engineering applications and trade-offs

| Example context | Relevant proof contract | What must be checked beyond the proof |
|---|---|---|
| Backend request deduplication | Two requests are equivalent only under the chosen key and namespace semantics. | TTL, concurrency, persistence and atomicity; a local set is not a distributed idempotency mechanism. |
| Data ingestion | Preserve or remove records according to explicitly defined keys and tie rules. | Nulls, schema normalization, ordering, memory bounds, replay and auditability. |
| Cache-key logic | Equivalent operations may share a key; non-equivalent operations must not collide semantically. | Tenant isolation, versioning, authorization and actual key representation. |
| ML data validation | Detect duplicate identifiers under defined split and equality rules. | Leakage via nonidentical but related samples, preprocessing and real data semantics; identifier equality alone cannot certify dataset independence. |
| AI retrieval and scheduling | Specify result validity, ordering, tie rules, quality or resource guarantees. | End-to-end evaluation, target workloads, failure handling, latency and memory. |

Correctness proofs improve reviewability and expose hidden assumptions early. They do not replace testing, security analysis, monitoring, reliability design or empirical performance evaluation. For a small pure function, a short invariant and explicit exit argument may be sufficient. For a complex or high-consequence system, use stronger specifications, independent reviewers, additional verification tools and operational testing as justified. Avoid excessive documentation that merely repeats code; document the reason each state transition is safe.

## 9. Guided and independent practice

Record your own attempt before viewing any solution. Use AI only for permitted critique after an independent attempt; label hints or generated code as assisted. Inspect code and test diffs, rerun meaningful tests yourself, and reconstruct the argument without assistance. Assessment conditions take priority over the practice workflow.

### 9.1 Guided exercise — explain and repair a proof

1. Trace `duplicate_seen` on `[2,4,2]` by writing the set before each iteration, including the returning iteration.
2. Explain why “`seen` contains all values observed so far” is ambiguous unless the current element boundary is stated.
3. Strengthen the invariant to include a distinct prefix. Explain why its initialization succeeds for an empty list.
4. Suppose the candidate inserts `x` before checking membership. Find a smallest valid counterexample and explain which proof obligation no longer matches the code.
5. Run the code in §6; create a temporary negative-control mutant, run tests, record the failure and restore the original. Record what this experiment does and does not prove.

Self-check after completing the trace: the sets before indices 0, 1 and 2 should be empty, `{2}` and `{2,4}`. The last branch returns `True` with witness `(0,2)`. Inserting before checking breaks the previous-position interpretation; `[2]` is sufficient to expose the defect. Do not treat reading these answers as independent completion.

### 9.2 Independent exercise A — linear search and a changed return contract

First implement a function answering whether an exact integer `target` occurs in an ordinary finite integer list. Preserve input and return `False` when absent. Use a left-to-right scan. Write a full F02 record, including proof for empty input, first match, later match and normal exhaustion. Establish the invariant in terms of the processed prefix.

Then change the contract: return the smallest index of a matching value, or `-1` if absent. Do not merely change the return type without changing the proof. For example `[8,3,3]` with target `3` must return `1`, not `2`; `[]` must return `-1`. Justify the tie rule and sentinel. Provide independent expected answers, a simple reference and a changed-constraint test. Compare costs and explain why a binary search without sortedness is not appropriate.

Expected evidence (not a full solution): precondition, precise Boolean or index postcondition, baseline/candidate, prefix invariant, all return branches, decreasing measure, no-mutation guarantee, Python implementation and tests. Solve without AI or notes and be ready to explain the proof from memory.

### 9.3 Independent exercise B — distinguish problem semantics

Design a function that returns whether any value occurs at least three times. The input domain and no-mutation rule remain the same as DSA-DEMO-001. `[2,2]` must be false; `[2,4,2,2]` must be true. A set storing only membership is insufficient as the only retained state for the straightforward one-pass frequency method. Derive a representation that tracks the required information, a small independent reference, a stronger invariant and its cost. Justify the normal exit and the early return. Record a valid counterexample to applying the original duplicate detector unchanged.

### 9.4 Later revisit exercises (not entry blockers)

- After DSA 08 or 10: prove a first-occurrence binary search on sorted data or a merge procedure. Explicitly define interval endpoints or both sortedness and multiset preservation.
- After DSA 09: prove a recursive procedure, identify decreasing subproblem size and account for stack limitations.
- After DSA 20: write a greedy proof and a counterexample to a tempting but unjustified rule.
- After DSA 21: derive state, recurrence, base cases and evaluation order, and prove the extracted answer matches the specification.
- After the relevant data-structure module: show construction and every supported operation preserve the representation invariant; test operation sequences.
- During capstone review: choose one substantial algorithm, reconcile specification, proof, implementation revision and independent tests; explain resource and operational limitations.

## 10. Mastery verification and progression gate

Use F13 for the formal readiness record when available. This local checklist defines what a beginner should demonstrate for F02; it does not replace the shared rubric or later stage-wide completion standard.

| Observable competency | Required evidence |
|---|---|
| Contract clarity | Explain domain, output, equality, ties/sentinel where relevant, invalid-input policy and side effects. |
| Baseline and selection | Derive a reference, explain the candidate's assumptions and reject an unsuitable approach with a valid counterexample. |
| State and pseudocode | A fresh trace with valid indices, meaningful state and correct branch decisions. |
| Correctness | Invariant, initialization, preservation, normal and early exit arguments; all required cases covered. |
| Termination | Finite-work or well-founded decreasing-measure argument. |
| Cost and limits | Model, time and auxiliary/output space labels; no unsupported timing guarantee. |
| Implementation and tests | Independently implemented code, known answers, boundary tests and reference comparison; actual reproducible results. |
| Independent transfer | Reconstruct a new proof without AI or notes and adapt it to a changed return contract. |

Pass the initial F02 working-use gate when all applicable rows are supported by evidence and no critical contract, correctness, termination or implementation defect remains. If a row is missing, mark it pending rather than awarding credit. If an attempt was assisted, conduct a fresh independent reassessment. Advanced proof techniques are deferred, not failed. The overall module orientation gate still requires other shared files and a coherent evidence packet.

Remediation: if you cannot formulate the invariant, revisit the Stage 1 dry-run lessons and work backward from the postcondition. If you cannot prove termination, identify a measure and examine each continuing branch. If the code contradicts a valid proof, compare state transitions line by line and preserve a regression. If complexity is unclear, revisit basic counting and F05. Record the symptom, cause, corrective task and next reattempt in F15. No learner completion is claimed by this worked demonstration.

### Final self-review questions

- What is the difference between an input assumption and a postcondition?
- Why does the duplicate detector's invariant need the distinct-prefix clause?
- Why is returning `True` on a membership match correct, and why is `False` only safe at exhaustion?
- How does the termination argument differ from preservation?
- Can two implementations pass every small-domain test yet share a mistake outside that domain?
- Why is a proof of exact-integer duplicate detection not a proof of distributed request deduplication?
- What changes in the proof when the contract asks for the first matching index instead of existence?

**End of F02 — Algorithm Template and Correctness Proof Template.**
