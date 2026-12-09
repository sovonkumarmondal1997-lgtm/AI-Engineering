# 09 — Loop Termination, Invariants and Basic Trace Tests

**Module:** `03-Control-Flow-and-Iteration/`  
**Subcategory:** `SC04-Loop-Correctness-and-Trace-Testing/`  
**Level:** Beginner → independent foundational programming  
**Suggested study time:** 3–4 hours, plus independent practice and remediation.

## 1. Purpose, prerequisites and learning outcomes

A loop can produce a plausible answer and still be incorrect. For example, a data-preprocessing script counts rows whose amount is positive. If it starts at index 1 rather than 0, it silently ignores the first row. If all the sample inputs happen to start with zero, the bug may go unnoticed. If the loop forgets to advance its index, the process may never complete. Both defects are failures of the loop's design, not just failures of Python syntax.

This lesson gives you a disciplined way to design and inspect loops: describe what each state means, show that each iteration makes progress, establish why the result must satisfy the specification, and test those claims independently. You will use a positive-value counter as the central example. The same reasoning will later help you verify transaction summaries, data quality pipelines, model-evaluation metrics and search algorithms.

By the end you should be able to:

- Describe initialization, continuation condition, update, and exit as distinct parts of a loop.
- Specify valid inputs and the result before implementing an algorithm.
- Distinguish an invariant (what remains true) from a variant (what makes progress).
- Establish an invariant before the first iteration, preserve it, and derive the postcondition when the guard becomes false.
- Prove termination for a bounded integer-index loop and distinguish partial from total correctness.
- Trace state changes on paper, including the zero-iteration case and the final guard evaluation.
- Diagnose off-by-one errors, skipped updates, incorrect accumulators and nontermination risks.
- Write independently derived acceptance tests and trace tests, detect deliberate defects, and explain what the evidence does not prove.
- Separate instructional instrumentation from a production algorithm's time and space requirements.

### 1.1 Prerequisites and ownership boundaries

Revisit Module 01's `06-preconditions-postconditions-and-edge-cases.md`, `10-loop-invariants-and-basic-correctness-reasoning.md`, and `11-debugging-by-tracing-and-checking-assumptions.md` for the conceptual foundations. This lesson applies those concepts to actual Python rather than repeating the whole theoretical treatment. You need Module 02's integer, list, comparison, name-binding and Boolean concepts, and all eight previous Module 03 topics. In particular, review [for and while loops](../SC02-Loops-Iteration-Tools-and-Collection-Predicates/03-for-while-loops-and-loop-control.md), [nested loops and loop control](../SC02-Loops-Iteration-Tools-and-Collection-Predicates/05-nested-loops-break-continue-pass-and-loop-else.md), and [assignment expressions](../SC03-Pattern-Matching-and-Assignment-Expressions/08-assignment-expressions-and-walrus-operator.md).

Before proceeding, predict: how many iterations does `range(0)` provide? What indices are valid for a list with three elements? Is zero strictly positive? Does `continue` in a `while` loop automatically increase an index? The answers are zero, 0 through 2, no, and no. If you cannot explain each answer, revisit the previous lessons first.

Formal verification tools, advanced induction, recursive correctness, binary search proofs, property-based testing frameworks and concurrent/distributed termination are downstream subjects. Here we reason about finite, deterministic local loops with elementary integer arithmetic.

### 1.2 Local execution and learning method

Use Python 3.12 as the documentation baseline or a compatible supported interpreter. Record the actual version using `python --version` (or `python3 --version`). All examples use standard Python, synthetic data and a disposable local directory. No dependency installation, external service, network access or real customer data is needed. Save each runnable `python` block separately and run with `python example.py`; save the lab implementation and test block as separate files as instructed in Section 9. The `text` blocks immediately following runnable examples are expected outputs, not a claim about your own execution. Pseudocode and intentionally faulty fragments are labelled separately and are not to be executed unbounded.

Predict on paper first. Execute second. Compare third. Record failing observations before editing. For the independent exercises, do not ask an AI assistant to produce the implementation or the test oracle; after your first attempt you may request targeted hints, but must explain and retest the final code independently.

## 2. Model a loop as a state machine

A state is the information needed to describe the program at a chosen point in execution. For a counting loop it may include an input list, its length, the index of the next item, and the number of qualifying items processed. Each execution of the body changes that state. An initialization sets the starting state; a guard determines whether the next transition should occur.

Consider computing the sum of the first three positive integers. The variable `i` represents the next integer to add and `total` represents the sum of integers already added. The body performs an accumulation, then advances the index. Both operations are important: a correct update of `total` with no change to `i` will not solve the problem.

```python
n = 3
i = 1
total = 0
while i <= n:
    total += i
    i += 1
print(i, total)
```

```text
4 6
```

The loop checks its guard before the body. Initially `i = 1`, so the condition is true. After adding 3, `i` becomes 4. The next test fails, and the loop exits. Notice that the final index is one beyond the last number processed; the accumulator represents the sum through 3, not through 4. The meaning of an index matters more than its name.

```text
Conceptual execution flow (not code)

initialize state
       |
       v
   check guard ---- false ----> normal exit / result
       |
      true
       v
  read current item safely
       |
       v
  update accumulator and progress
       |
       +-----------------------> check guard
```

For a `for` loop over a fixed finite list, the iterator supplies the next item rather than requiring you to maintain a manual index. For a `while` loop, the guard and update are under your control. In Python a `for` loop can also consume an unbounded iterator, so the syntax alone does not guarantee termination. Even a finite iterator will not guarantee completion if the loop body itself blocks indefinitely.

| Component | Question to ask | Example in an index loop |
|---|---|---|
| Initialization | What is true before any work? | `i = 0`, `count = 0` |
| Guard | Is there an item still to process? | `i < n` |
| State update | How does the result change? | Increment if the value qualifies |
| Progress update | How do we approach exit? | `i += 1` |
| Normal exit | Why is the job complete? | `i == n` under the index invariant |

An invariant refers to a particular observation point. For our `while` loop it will normally be the point immediately before evaluating the guard, including the first and final checks. It need not hold at every individual line within the body; it must be reestablished at the next designated observation point.

## 3. Specification before implementation

The central requirement is: given a finite sequence of integers, count how many elements are strictly greater than zero. A repeated positive value counts each time it appears. Neither zero nor a negative integer qualifies. The answer for an empty sequence is zero.

For the teaching lab we deliberately narrow the contract to an ordinary built-in list of at most 1,000 ordinary built-in integers, each in the inclusive range −1,000,000 to 1,000,000. Booleans are rejected even though Python's `bool` is a subclass of `int`. The list is not changed during the operation, including by other code. The bounds make the exercise manageable; they are not claims about a real financial system. The mathematical counting algorithm itself does not require these exact domain limits.

Let `n = len(values)` and let `P(k)` be the number of positive values in the first `k` elements, at indices 0 through `k - 1`. In mathematical notation:

```text
P(0) = 0
P(k) = sum over j = 0,...,k-1 of indicator(values[j] > 0)
indicator(true) = 1; indicator(false) = 0
```

The **postcondition** for valid input is `count = P(n)` and the input list is unchanged. `0 <= count <= n` follows from this, but it is not sufficient to describe the required result. A program returning zero for every input would satisfy the bound while failing the counting requirement.

Think of a **precondition** as an assumption under which the core algorithm is being reasoned about. The lab's public helper validates input before the core loop so it either rejects invalid data or enters the algorithm with that assumption established. In contrast, a caller-only precondition does not by itself perform runtime validation. Decide which approach is appropriate for the interface before coding.

### 3.1 Derive an independent expectation

For `[-2, 4, 0, 7, -1]`, the answer is 2 because the values 4 and 7 qualify. Write this on paper before running the algorithm. Do not write `expected = count_positive(values)`; that merely repeats the implementation's answer and cannot distinguish correct behavior from a shared defect.

| Input | Expected count | Reason |
|---|---:|---|
| `[]` | 0 | No elements |
| `[5]` | 1 | Exactly one positive value |
| `[0]` | 0 | Zero is not positive |
| `[-5]` | 0 | Negative value |
| `[1, 2, 3]` | 3 | Every element qualifies |
| `[-3, 0, -1]` | 0 | No element qualifies |
| `[1, 1]` | 2 | Count occurrences, not distinct values |
| `[0, 3]` | 1 | Last element matters |

This is a decision table in miniature: every record falls into exactly one of two classes, positive or not positive. Later transaction summaries will have additional mutually exclusive categories and explicit rejection policies.

## 4. Establish, preserve and use a loop invariant

Start with the simplest version for an already validated fixed list.

```python
values = [-2, 4, 0, 7, -1]
n = len(values)
i = 0
count = 0
while i < n:
    if values[i] > 0:
        count += 1
    i += 1
print(count)
```

```text
2
```

At the guard-check point, use the following invariant, made of three related conditions:

1. `0 <= i <= n`.
2. `count = P(i)`, meaning count equals the positives in exactly the processed prefix `values[:i]`.
3. The list's contents and length remain unchanged from the beginning.

The third condition is an environmental/design assumption supported by the code not modifying `values` and by the contract excluding external mutation. It is not a promise for arbitrary concurrent callers.

### 4.1 Establishment (initialization)

Initially, `i = 0`, and `n` is nonnegative, so the index bound holds. The processed prefix is empty and `P(0) = 0`, matching `count = 0`. No input has changed. This establishes the invariant even for an empty list, before any body execution.

### 4.2 Preservation (maintenance)

Assume the invariant holds and the guard `i < n` is true. Then `0 <= i < n`, so `values[i]` is a valid index. Let the old index be `k` and let the old count be `P(k)`. There are two exhaustive cases:

- If `values[k] > 0`, the code increases the count by 1. By definition the new prefix contains exactly one additional qualifying element.
- Otherwise the count is unchanged. The new element contributes zero to the number of positives.

In both cases, `i += 1` changes the index to `k + 1`. The new count is therefore `P(k + 1)`, and the new index lies between zero and `n`. The input is not modified. Consequently all three conditions hold again at the next guard check. The temporary state after increasing the count but before increasing `i` may not satisfy the prefix relation; that is why the observation point was specified.

### 4.3 Postcondition at normal exit

If the loop exits because its guard is false, `i >= n`. The invariant also gives `i <= n`. Together these imply `i = n`. Substitution into `count = P(i)` yields `count = P(n)`, the required result. The input remains unchanged.

These three arguments establish **partial correctness**: provided execution reaches the specified normal exit, the result satisfies the contract. They do not yet show that the exit is reached. An invariant can remain true forever in a loop that never makes progress.

### 4.4 A useful invariant versus a weak invariant

An invariant like `count >= 0` can be true for a flawed implementation that never counts anything. A stronger invariant explains the relationship between state and the input prefix. A good technique is to work backward from the desired result: replace “all elements” with “elements processed so far,” and add index bounds that let you recover the full result at exit.

For the earlier sum example, the corresponding relationship is `total = 1 + 2 + ... + (i - 1)` with `1 <= i <= n + 1` for nonnegative integer `n`. The closed form is `(i - 1) * i // 2`. Try substituting the initial state and the final state independently. Do not generalize the formula to arbitrary inputs without stating the domain.

```python
n = 5
i = 1
total = 0
while i <= n:
    assert total == (i - 1) * i // 2
    total += i
    i += 1
assert total == n * (n + 1) // 2
print(total, i)
```

```text
15 6
```

Here the assertions are educational checks for internal assumptions. They are not required for the proof, and they are not runtime input-validation or authorization mechanisms. Python may remove `assert` statements when run with optimization enabled. Use explicit validation and exceptions for mandatory external-input checks.

## 5. Termination: prove progress separately

A **loop variant** is a measure used to show that progress cannot continue indefinitely. In the positive-counting example, choose `V = n - i`, the number of unprocessed items. At every guard check, `V` is a nonnegative integer because of the index invariant. When the guard is true, `V >= 1`. Every completed iteration increases `i` by one, so `V` decreases by exactly one. A nonnegative integer cannot strictly decrease forever. Each body finishes under our finite built-in input assumptions. Therefore the loop executes exactly `n` iterations and terminates at `V = 0`.

The proof uses a well-founded measure, here the nonnegative integers. Merely saying “the value decreases” is insufficient without a suitable lower bound and a progress property. A real-valued quantity could, mathematically, decrease indefinitely by halving while remaining positive; do not transfer the integer proof to a floating-point loop without considering representation, rounding and the exact guard.

Combining the partial-correctness argument in Section 4 with the termination argument establishes **total correctness** for the specified valid input domain and normal execution assumptions. This does not prove immunity to process interruption, hardware failure, memory exhaustion or malicious mutation. The proof concerns the algorithm in its declared model.

```python
remaining = 4
while remaining > 0:
    print(remaining, end=" ")
    remaining -= 1
print("done")
```

```text
4 3 2 1 done
```

### 5.1 Progress on every path

A progress update after a conditional `continue` can be skipped. In a `while` loop this can trap the loop on a single item. When choosing a variant, inspect every possible path that returns to the guard. A `break` instead exits directly and needs its own postcondition argument; the guard may still be true on that exit.

One repair is to advance the index immediately after safely reading the item, then decide whether to process it. In this example the body skips nonpositive values but always advances `i`.

```python
values = [0, 2, -1, 4]
i = 0
count = 0
while i < len(values):
    value = values[i]
    i += 1
    if value <= 0:
        continue
    count += 1
print(i, count)
```

```text
4 2
```

The same invariant is restored by both branches at the guard point. For nonpositive data, advancing the index without increasing the count is correct. For positive data, the increase happens before returning to the guard. Do not assume that relocating the increment is safe in every algorithm; it changes which index a later statement refers to.

### 5.2 Bounded diagnostic for a missing update

Do not run an intentionally infinite `while` loop on an important process. Instead simulate at most a few transitions. The following diagnostic reproduces the state-stall defect safely. It uses an independently bounded `for` loop as the harness, not as evidence that the faulty original loop terminates.

```python
values = [0, 2]
i = 0
for attempt in range(3):
    if i >= len(values):
        break
    old_i = i
    if values[i] > 0:
        i += 1  # deliberately faulty: skips progress on zero
    print(attempt + 1, old_i, i)
    if i == old_i:
        print("stalled")
        break
```

```text
1 0 0
stalled
```

The stall is observed after a single simulated iteration. In a more complex algorithm an unchanged index may be legitimate if a different measure decreases; check the intended variant rather than blindly requiring every variable to change. A repeated full state under a deterministic transition may indicate a cycle. Testing a finite prefix cannot in general decide termination for arbitrary programs.

### 5.3 Safety bounds are not successful completion

An iteration cap can limit some faulty loops, but if it fires before the specified work completes, report an incomplete or failed result. A cap bounds the number of transitions only if each transition itself returns. External input, network requests, blocking locks and device I/O require separate timeout/cancellation strategies, taught later. This local lab uses no such operations. Do not use a busy wait to simulate I/O.

```python
values = [1, 2, 3]
i = 0
count = 0
budget = 2
while i < len(values) and budget > 0:
    if values[i] > 0:
        count += 1
    i += 1
    budget -= 1
if i == len(values):
    print("complete", count)
else:
    print("incomplete", i, count)
```

```text
incomplete 2 2
```

The prefix invariant still holds at the bounded exit, but `i == n` does not hold. Calling the result a complete count would be wrong. A safety bound has changed the exit contract; the program must distinguish the two termination reasons.

## 6. Dry runs and trace testing

A trace is a chronological record of selected program state. A useful trace contains state at consistent observation points, not just printed values without context. For the counting loop, record the index before the iteration, the current value if the guard is true, the count before and after the update, and the variant before and after.

For `[-2, 4, 0, 7, -1]`, predict the following table before running anything:

| Guard check | Index before | Count before | Remaining before | Value | Index after | Count after | Remaining after |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0 | 0 | 5 | −2 | 1 | 0 | 4 |
| 2 | 1 | 0 | 4 | 4 | 2 | 1 | 3 |
| 3 | 2 | 1 | 3 | 0 | 3 | 1 | 2 |
| 4 | 3 | 1 | 2 | 7 | 4 | 2 | 1 |
| 5 | 4 | 2 | 1 | −1 | 5 | 2 | 0 |
| 6 | 5 | 2 | 0 | not read | — | — | — |

The sixth guard is false, so no indexing takes place. There are five body executions and six guard evaluations for this ordinary `while` loop. An empty list has zero body executions and one guard evaluation. The table also explains why a loop that uses `i <= n` instead of `i < n` may try to access an invalid index.

```python
values = [-2, 4, 0, 7, -1]
n = len(values)
i = 0
count = 0
print("index count remaining")
while i < n:
    print(i, count, n - i)
    if values[i] > 0:
        count += 1
    i += 1
print(i, count, n - i)
```

```text
index count remaining
0 0 5
1 0 4
2 1 3
3 1 2
4 2 1
5 2 0
```

This program emits observations at each guard-check state (including the final one). The trace representation in the guided lab will use tuples `(i, count, remaining)` and a list of those tuples, so a test can compare the entire sequence to an independently written expectation.

### 6.1 Trace before changing the code

Suppose a failing program reports zero for `[0, 3]`. A final-output test tells you that the answer differs from the specification. A trace can tell you whether index 1 was visited, whether the value 3 was classified correctly, and whether the count was accidentally overwritten. Find the earliest point at which expected and observed states differ, then inspect the statement that led to that point. A later mismatch can be only a consequence of the earlier error.

A trace test is particularly useful for requirements involving number of reads, order of processing, or exact prefix state. Output-only tests sometimes miss duplicate work or skipped and repeated items whose numerical effects cancel. On the other hand, not every implementation must produce the identical trace: a different correct algorithm may have a different internal state representation. Test exact traces when that representation is part of the exercise or observable contract; otherwise prefer behavioral tests and high-level invariants.

### 6.2 Check the invariant independently in a trace

The following small debugging example recomputes the mathematical reference for each prefix using `sum()` and Boolean comparisons. This is intentionally not the production counting implementation. It checks that the stored count matches an independent, readable reference on a tiny list.

```python
values = [1, 0, -1, 2]
i = 0
count = 0
while i < len(values):
    assert count == sum(x > 0 for x in values[:i])
    if values[i] > 0:
        count += 1
    i += 1
assert count == sum(x > 0 for x in values)
print("prefix checks passed", count)
```

```text
prefix checks passed 2
```

The reference depends on Python Boolean arithmetic: for built-in integer comparisons, `True` contributes 1 and `False` contributes 0. This works on our validated domain. It is not a type validator and is not intended for arbitrary user-defined comparison objects. The prefix slicing and repeated summation can make this debugging method quadratic in the number of elements; use small fixtures rather than adding it unconditionally to a large production loop.

## 7. Boundary errors, faulty state and debugging

An **off-by-one error** occurs when a boundary differs by one from the intended range. In a zero-indexed list with length `n`, the valid indices are `0` through `n - 1`. `n` itself is not a valid nonnegative index. Negative indices are legal in Python within bounds, but starting an ordinary forward scan at `-1` would visit the last item before index 0, typically violating the contract.

| Faulty change | Consequence | Small revealing input |
|---|---|---|
| Start `i = 1` | Skip the first item | `[4]` → must be 1 |
| Use `i < n - 1` | Skip the last item | `[0, 4]` → must be 1 |
| Use `i <= n` | Index past the end | `[]` → must be 0 |
| Use `>= 0` | Count zero incorrectly | `[0]` → must be 0 |
| Assign `count = 1` | Lose previous positive occurrences | `[4, 4]` → must be 2 |
| Initialize `count = 1` | Wrong baseline | `[]` → must be 0 |
| Skip `i += 1` on a branch | Potential nontermination | `[0]` in a bounded simulator |
| Change input during traversal | Break the fixed-prefix model | Any list with an inserted/removed item |

The following deliberately faulty but terminating implementation counts zeros as positive. Write down the expected result for `[0, 2]` before running it. The diagnostic reports the discrepancy rather than hiding it.

```python
values = [0, 2]
expected = 1
observed = 0
for value in values:
    if value >= 0:  # deliberate defect
        observed += 1
print("expected", expected, "observed", observed)
print("detected" if observed != expected else "missed")
```

```text
expected 1 observed 2
detected
```

A defect intentionally introduced for testing is often called a mutation. Mutation testing asks whether existing tests fail when a particular incorrect change is made. A surviving mutation can indicate missing coverage, or it can be equivalent under the contract. A detected mutation is evidence of sensitivity to that specific defect, not proof that the suite catches every possible defect.

### 7.1 Normal exit versus early exit

When using `break`, the prefix invariant might still hold, but the normal guard-false argument no longer applies. For a first-match search, the postcondition is different: the returned index must match and no earlier element may match. If no match exists and the loop exhausts the list, a not-found result is appropriate. File 05 already covered loop `else`; now focus on the separate proof obligations.

```python
values = [-3, 0, 9, 4]
found = None
for i, value in enumerate(values):
    if value > 0:
        found = i
        break
print(found)
```

```text
2
```

At the beginning of each iteration, the already examined prefix contains no positive values. On a match at index 2, the program exits with the first positive index. On no match, `found` remains `None`. This is not the counting invariant: the state represents search progress rather than an accumulated count. A proof must match the problem and every exit path.

### 7.2 Exception and validation paths

A loop can leave by raising an exception. A failed operation is not a successful normal exit, and its partial accumulator should not be published as a completed result. The lab validates the entire bounded list before counting, so invalid input is reported before producing an answer. This is a simple teaching choice; a real streaming system may validate each item, record rejects and publish a separate incomplete or partial outcome under a carefully specified contract.

Avoid catching every exception and pretending that it means “no data.” A missing value, an invalid record and a processing failure mean different things. In production, error handling should preserve those distinctions. Systematic exception design is covered later; here we use explicit `TypeError` and `ValueError` for a small well-defined boundary.

## 8. Complexity, resource bounds and engineering judgment

For `n` ordinary bounded-size integers, the core counting loop performs `n` item inspections, and its index and accumulator require a constant number of variables. Under the usual bounded-word cost model, time is O(n) and auxiliary space O(1), excluding input storage. An explicit validation pass costs another O(n), so the two-pass algorithm is still linear. Python integers are arbitrary precision; without the lab's numeric bounds, bit-length can affect arithmetic and comparison costs. The asymptotic model abstracts those costs rather than claiming exact CPU time.

Optional trace collection stores `n + 1` state tuples, so its auxiliary space is O(n) in the same model. Creating each tuple takes a constant number of operations for bounded values. Recomputing a prefix count at every checkpoint using a slice and sum requires approximately `0 + 1 + ... + n = n(n + 1)/2` item inspections, plus temporary slices; the overall debug approach is O(n²) time and O(n) peak auxiliary space if prefixes are discarded after each check. A trace containing copied full prefixes would instead retain quadratic data. Record the small state necessary to verify a requirement.

| Implementation choice | Time model | Auxiliary space model | Appropriate use |
|---|---|---|---|
| Count only | O(n) | O(1) | Normal bounded batch processing |
| Count with state trace | O(n) | O(n) | Small debugging or educational fixtures |
| Recompute every prefix | O(n²) | O(n) peak if sliced | Small independent trace oracle |
| Stop at first match | O(n) worst case | O(1) | Existence/search, not total count |

The following compares the mathematical triangular work estimate to an explicit small computation. This is an operation-count illustration, not a runtime benchmark.

```python
n = 5
inspections = 0
for prefix_size in range(n + 1):
    for _ in range(prefix_size):
        inspections += 1
print(inspections, n * (n + 1) // 2)
```

```text
15 15
```

### 8.1 Applying the technique across engineering disciplines

| Domain | Example invariant | Termination assumption | Additional production concerns |
|---|---|---|---|
| Software engineering | Processed tasks equal the sum of success and failure counts | Finite stable task list; body returns | Side effects, idempotency, error propagation |
| Data engineering | Accepted plus rejected rows equals consumed rows | Bounded batch or explicit window | Late data, deduplication, schema drift, checkpoint recovery |
| Machine learning | Correct-prediction count equals correct labels in aligned prefix | Finite aligned predictions and targets | Metric definition, label quality, data leakage, duplicate samples |
| AI engineering | Completed evaluation cases are classified exactly once within the current local run | Finite evaluation manifest and bounded operations | Provider timeouts, retries, cost limits, security and evaluation validity |

These are conceptual examples, not claims that an in-memory invariant alone establishes real-system exactly-once delivery or statistical validity. Distributed failures, asynchronous execution and transactional durability require additional system contracts. The fundamental habit is the same: define what state represents and what must be true at each checkpoint.

## 9. Guided lab — positive-value counting and trace verification

### 9.1 Problem statement and acceptance contract

A synthetic data-quality check needs to count strictly positive measurements in a small batch. Implement an index-based `while` loop, prove the processed-prefix invariant, and optionally collect a trace for diagnostics. This is not a full ingestion service. It does not read files, contact external systems or process unbounded streams.

**Input contract:** `values` must be an exact built-in list, at most 1,000 elements, with each item an exact built-in integer between −1,000,000 and 1,000,000 inclusive. The caller must not concurrently mutate it. `collect_trace` must be an exact Boolean. Invalid container, flag or element type causes `TypeError`; exceeding the batch or numeric bound causes `ValueError`. The validation order is flag type, container type, batch size, then element checks in input order (type before range for each element). Empty input is valid. No input mutation is permitted.

**Output contract:** return `(count, states)`. `count` is an integer satisfying the specification. With `collect_trace=False`, `states` is an empty list. With `collect_trace=True`, `states` contains the initial state and one state after every completed iteration. Each state is the tuple `(processed, positives, remaining)`; at every recorded state the values must satisfy `0 <= processed <= n`, `positives = P(processed)`, and `remaining = n - processed`. There must be exactly `n + 1` states. The final state is `(n, count, 0)`. The helper does not expose partial results when validation fails.

Functions and exceptions are used here only as a small testable interface. `def` introduces a reusable block, its arguments are named inputs, `return` gives a result to its caller, and `raise` signals a failure instead of returning a normal result. The function-design and exception-handling lessons will develop those concepts systematically. You can first trace the body as a standalone script if these constructs are unfamiliar.

**Acceptance criteria**

| ID | Requirement | Verification |
|---|---|---|
| AC01 | Count positives exactly, including duplicate occurrences | Fixed results and a reference expression |
| AC02 | Correctly handle empty, all-positive and no-positive batches | Fixed boundary fixtures |
| AC03 | Exclude zero and negative values | Threshold fixtures |
| AC04 | Reject invalid input by the documented exception type | Negative cases, including `True` and `False` |
| AC05 | Accept inclusive limits and reject values beyond them | Numeric and batch-size boundaries |
| AC06 | Preserve the exact input list contents | Compare snapshots before and after calls |
| AC07 | Trace the initial state and each completed iteration | Exact trace and prefix oracle |
| AC08 | Advance by one and decrease remaining by one | Adjacent-state checks |
| AC09 | Count-only mode returns no states | Check both modes |
| AC10 | Existing tests detect a deliberate counting fault | Change one condition in a copy, rerun unchanged tests |

Before copying code, predict the following trace for `[0, 3, -1, 3]`. The initial state is `(0, 0, 4)`. Write four more tuples, including the final state. Compare your prediction with the fixed case below only after making your own attempt.

### 9.2 Design in pseudocode

```text
Pseudocode — not executable Python

CHECK trace flag type
CHECK container type
CHECK batch length limit
FOR every input value:
    CHECK exact integer type
    CHECK inclusive numeric limits
SET n to input length
SET i and count to zero
SET states to an empty list
IF tracing enabled: append (0, 0, n)
WHILE i < n:
    IF value at i is greater than zero: increment count
    increment i
    IF tracing enabled: append (i, count, n - i)
RETURN count and states
```

Why validate before counting? It gives a simple boundary: no result is returned for a batch containing invalid data. It also makes the core proof use only built-in integers, stable list length and safe indices. For this bounded task, the extra pass is a reasonable cost. A streaming contract could require a different approach, and should be designed separately rather than silently weakening this one.

### 9.3 Implementation

Save the following block as `positive_counter.py` inside your disposable practice directory. Run it as a standalone example. The helper is intentionally small, and the two calls illustrate both modes. Do not modify preceding curriculum files.

```python
# LAB IMPLEMENTATION

def count_positive(values, collect_trace=False):
    if type(collect_trace) is not bool:
        raise TypeError("collect_trace must be bool")
    if type(values) is not list:
        raise TypeError("values must be a list")
    if len(values) > 1000:
        raise ValueError("batch exceeds 1000 items")
    for value in values:
        if type(value) is not int:
            raise TypeError("each value must be an int")
        if not -1000000 <= value <= 1000000:
            raise ValueError("value outside permitted range")

    n = len(values)
    i = 0
    count = 0
    states = []
    if collect_trace:
        states.append((i, count, n - i))
    while i < n:
        if values[i] > 0:
            count += 1
        i += 1
        if collect_trace:
            states.append((i, count, n - i))
    return count, states


if __name__ == "__main__":
    print(count_positive([0, 3, -1, 3], True))
    print(count_positive([0, 3, -1, 3]))
```

```text
(2, [(0, 0, 4), (1, 0, 3), (2, 1, 2), (3, 1, 1), (4, 2, 0)])
(2, [])
```

**Line-by-line design reasoning:** the exact-type checks avoid accidental acceptance of `bool` and custom list/integer subclasses. The list length is checked before inspecting individual items. The validation `for` loop traverses a stable finite list and returns no partial count. The `while` loop initializes its counters once, visits each valid index in order, and increments `i` on every completed iteration. The optional trace stores new immutable tuples of integer state values, not aliases to a mutable list of counters. The last append records the guard-check state that will cause normal exit. `return` exposes the two outputs after the loop finishes. The `if __name__ == "__main__"` guard runs the demonstration when the file is launched directly; the function definition and import mechanism will be revisited later.

### 9.4 Fixed acceptance tests and expected outcomes

These expected counts are derived from the written contract, not from the implementation. In addition to the results, the tests check full trace length, each prefix's count and the input remaining unchanged. The first trace is checked against a literal sequence computed on paper, then the other traces are checked using a different expression: the number of elements in each prefix greater than zero.

| Case | Valid input | Expected count |
|---:|---|---:|
| 1 | `[]` | 0 |
| 2 | `[1]` | 1 |
| 3 | `[0]` | 0 |
| 4 | `[-1]` | 0 |
| 5 | `[1,2,3]` | 3 |
| 6 | `[-3,0,-1]` | 0 |
| 7 | `[0,3,-1,3]` | 2 |
| 8 | `[1,0]` | 1 |
| 9 | `[0,1]` | 1 |
| 10 | `[1,1]` | 2 |
| 11 | `[-1000000,0,1000000]` | 1 |
| 12 | `[1] * 1000` | 1000 |
| 13 | `[0] * 1000` | 0 |
| 14 | `[-1,1] * 500` | 500 |

| Case | Invalid input or flag | Expected exception |
|---:|---|---|
| 15 | Tuple `(1,)` | `TypeError` |
| 16 | `None` | `TypeError` |
| 17 | String `"1"` | `TypeError` |
| 18 | `[True]` | `TypeError` |
| 19 | `[False]` | `TypeError` |
| 20 | `[1.0]` | `TypeError` |
| 21 | `["1"]` | `TypeError` |
| 22 | `[None]` | `TypeError` |
| 23 | `[1000001]` | `ValueError` |
| 24 | `[-1000001]` | `ValueError` |
| 25 | `[0] * 1001` | `ValueError` |
| 26 | Valid list with flag `1` | `TypeError` |
| 27 | `[1000001, True]` | `ValueError` (first invalid element) |
| 28 | `[True, 1000001]` | `TypeError` (first invalid element) |

Save the next block as `test_positive_counter.py` in the same directory as `positive_counter.py`, then run `python test_positive_counter.py` without optimization. If appending to the implementation instead, omit the import line and expect the two example outputs before the test summary. The import loads the helper into the test program; the test code uses `try/except` solely to verify the documented error outcomes. An assertion failure or unexpected exception should stop the test script and be investigated. Never disable tests to make a report pass.

```python
# LAB ACCEPTANCE TESTS
from positive_counter import count_positive

valid = [
    ([], 0), ([1], 1), ([0], 0), ([-1], 0),
    ([1, 2, 3], 3), ([-3, 0, -1], 0), ([0, 3, -1, 3], 2),
    ([1, 0], 1), ([0, 1], 1), ([1, 1], 2),
    ([-1000000, 0, 1000000], 1), ([1] * 1000, 1000),
    ([0] * 1000, 0), ([-1, 1] * 500, 500),
]
invalid = [
    ((1,), True, TypeError), (None, True, TypeError),
    ("1", True, TypeError), ([True], True, TypeError),
    ([False], True, TypeError), ([1.0], True, TypeError),
    (["1"], True, TypeError), ([None], True, TypeError),
    ([1000001], True, ValueError), ([-1000001], True, ValueError),
    ([0] * 1001, True, ValueError), ([1], 1, TypeError),
    ([1000001, True], True, ValueError),
    ([True, 1000001], True, TypeError),
]
for values, expected in valid:
    snapshot = values.copy()
    count, states = count_positive(values, True)
    assert type(count) is int and count == expected
    assert len(states) == len(values) + 1
    for k, state in enumerate(states):
        prefix_count = sum(x > 0 for x in snapshot[:k])
        assert state == (k, prefix_count, len(snapshot) - k)
    assert states[-1] == (len(snapshot), expected, 0)
    assert values == snapshot
    assert count_positive(values, False) == (expected, [])
    assert values == snapshot
for values, flag, error in invalid:
    snapshot = values.copy() if type(values) is list else values
    try:
        count_positive(values, flag)
    except error as exc:
        assert type(exc) is error
    else:
        raise AssertionError("expected rejection")
    assert values == snapshot
assert count_positive([0, 3, -1, 3], True)[1] == [
    (0, 0, 4), (1, 0, 3), (2, 1, 2), (3, 1, 1), (4, 2, 0),
]
print("28 acceptance cases and exact trace passed")
```

```text
28 acceptance cases and exact trace passed
```

The prefix checks imply both the required index step and the required remaining decrement because they compare each recorded state to `(k, P(k), n-k)`. They also establish count consistency for all observed states in the fixtures. They do not by themselves prove that all possible inputs terminate; the earlier proof supplies that reasoning under the stated assumptions. A hanging implementation needs an execution timeout from an external test runner, not just an assertion after the function returns.

### 9.5 Fault injection and recovery drill

1. Preserve an unchanged copy of the implementation and test file. Confirm the baseline passes on your machine and record the interpreter and output.
2. Change only the counting comparison `values[i] > 0` to `values[i] >= 0` in the practice implementation. Predict which fixed cases should fail. Run the same tests, without editing their expected values. The zero case should fail; the trace may reveal the first incorrect state even earlier for other ordering choices.
3. Restore the original comparison and rerun the tests. Record the exact diff, failing case, corrective action and successful rerun.
4. Repeat with `i = 1` instead of `i = 0` (a safe, terminating mutant within the given domain). Predict the skipped-first-item defect and initial-state mismatch before running it.
5. Explain how a skipped progress update would be caught using the bounded simulator from Section 5.2 or an external process timeout. Do not execute a potentially infinite variant in the same long-lived interpreter. A shell timeout utility is platform-dependent; a test harness using `subprocess.run(..., timeout=...)` is a portable option for these small local programs and will be explored later. A timeout is a failed or inconclusive execution, not a passing result.

Do not confuse a red test during fault injection with an unresolved defect in the restored implementation. Record which version was tested. If tests survive an intentionally incorrect change, add a new independently specified case, restore the baseline, verify the case passes on the baseline and then confirm it rejects the mutant. Keep the original test file intact so the sequence remains auditable.

## 10. Independent programming exercises

Complete these without copying the guided implementation. For each exercise, write the input contract, expected outputs and a trace by hand first. Then code, test and explain. No full solutions are supplied. Use only finite synthetic lists in the stated domain; reuse the lab's validation policy unless a task states a different one. Test failure paths explicitly and record observed results, not just screenshots of successful output.

### Exercise 1 — Count nonnegative measurements

Change the meaning of a qualifying measurement from strictly positive to nonnegative (`>= 0`). Design an invariant for the new prefix count and a termination argument. Inputs and independently specified counts: `[] → 0`, `[-1,0,1] → 2`, `[0,0] → 2`, `[-5,-1] → 0`, `[1,0,-1,0] → 3`. Test `True`, `False` and the numeric bounds under the same validation contract. Your trace must include the initial and final states. Explain why simply changing the expected output for the old positive-counter mutation would have been wrong: this is a new requirement, not a repair to the original tests.

### Exercise 2 — Accepted and rejected measurement totals

Given a valid integer list, classify positive values as accepted and the rest as rejected. Return the two counts and the sum of accepted values. For `[-2, 4, 0, 7, -1]`, expected result `(2, 3, 11)` in that order. Empty input produces `(0, 0, 0)`, `[0]` produces `(0, 1, 0)`, and `[1, 1]` produces `(2, 0, 2)`. State at least two invariants: accepted plus rejected equals processed; accepted total equals the sum of positives in the processed prefix. Demonstrate both at every guard check. Introduce a terminating fault that misses one rejected element; write a case that catches it without altering the accepted-count expectation.

### Exercise 3 — First failing reading

Given a valid integer list, find the first value below zero and return its index, or `None` when none exists. Test `[] → None`, `[0,2] → None`, `[-1,2] → 0`, `[0,-2,-3] → 1`, and `[1,2,-1] → 2`. Use a loop with an early exit. State separately what the invariant means before a match, what is true at the matching exit, and what follows at exhaustion. Do not use truthiness to decide whether index 0 is a valid match. Verify both exit paths and explain the worst-case number of inspections.

### Exercise 4 — Bounded progress and incomplete reporting

Given a validated list and an exact integer budget from 0 to 1,000, process at most that many items and return `(status, processed, positives)`. A complete result requires `processed == len(values)`; otherwise status is `"incomplete"`. Use `"complete"` for completed batches. Test `([],0) → ("complete",0,0)`, `([1,0,2],0) → ("incomplete",0,0)`, `([1,0,2],2) → ("incomplete",2,1)`, `([1,0,2],3) → ("complete",3,2)`, and a budget larger than the batch. Reject negative budgets, values above 1,000 and Boolean budgets. Show that the number of body executions is `min(n, budget)` for valid input. Explain why the full-batch postcondition is conditional on the exit reason. This is a local simulation, not an implementation of network timeout or cancellation.

## 11. Knowledge assessment and mastery gate

Answer the questions from memory first, then consult the explanations in earlier sections to remediate gaps. For reasoning questions, a correct answer must include the relevant assumption, not just a term.

1. What are the four main components of a loop, and how do they determine its state transitions?
2. Why is the next unprocessed index more useful than the last processed index for this counting loop?
3. State the preconditions and postconditions of the positive counter.
4. Why is `count >= 0` too weak to prove the specified result?
5. What is the meaning of `P(i)` and what is `P(0)`?
6. Establish the invariant before any iteration, including the empty-input case.
7. Prove preservation separately for a positive and nonpositive value.
8. Why does the guard being false imply `i == n` rather than merely `i >= n`?
9. Distinguish partial correctness from total correctness with a concrete loop example.
10. Why does `n - i` prove termination for this algorithm? What assumptions are required about the body?
11. Why is strictly decreasing not enough without a suitable lower bound or well-founded domain?
12. How many guard evaluations and body executions occur on an empty input? On a list of length 4?
13. Give inputs that detect skipping the first item, skipping the last item and counting zero as positive.
14. Explain how `continue` can bypass progress, and describe a bounded diagnostic.
15. Why does a `break` require a separate postcondition argument?
16. Explain the difference between a successful completion and an iteration budget being exhausted.
17. Derive the count-only, trace and repeated-prefix-oracle time and auxiliary space costs.
18. Why do assertions not replace external input validation? Why does passing a finite test suite not prove correctness for all inputs?

### 11.1 Answer checkpoints for self-review

Use these after answering, not as a substitute for your reasoning. Questions 1–4 correspond to Sections 2–3; the invariant must relate the counter to the actual prefix, not merely constrain its sign. Questions 5–11 correspond to Sections 4–5; the proof needs initialization, preservation, normal-exit implication and a decreasing nonnegative integer measure, plus a terminating body. Question 12: zero body executions and one guard check for empty input; four executions and five checks for four items. Questions 13–16: use the boundary table and explicitly reason about early exit, skipped progress and incomplete results. Question 17: linear time and constant auxiliary space for count-only; linear time and space with trace; quadratic time and linear peak auxiliary space for repeated prefix slicing under the stated cost model. Question 18: `assert` can be disabled with optimization; tests sample behaviors, whereas a proof applies to the specified mathematical domain under its assumptions.

### 11.2 Competency-based assessment

Use scores 0 (cannot demonstrate), 1 (requires guidance) and 2 (independent, correct, verified). This is a lesson-level teaching rubric, not an official credential or an assertion of completed study. All seven competencies should individually reach 2 before treating this lesson as mastered; do not average away a correctness or safety failure.

| Competency | Evidence required for score 2 | Current score |
|---|---|---|
| State model and specification | Explain next index, prefix, validation and postcondition without notes | Not assessed |
| Invariant reasoning | Independently derive and prove an invariant for Exercise 1 or 2 | Not assessed |
| Termination | Present a variant and reason about all paths, including `continue` | Not assessed |
| Trace accuracy | Predict initial, intermediate and final states for a fresh input; compare to execution | Not assessed |
| Independent verification | All fixed cases pass, plus independently authored boundary and invalid cases | Not assessed |
| Debugging and safety | Detect at least two terminating faults, restore baseline, demonstrate bounded stall diagnostic | Not assessed |
| Transfer and engineering judgment | Complete all four exercises; defend complexity and partial-result behavior | Not assessed |

The mandatory safety and evidence gate is non-compensatory: no unbounded defective execution, no fabricated observations, no disabling or weakening original expectations, and no use of sensitive data. A blocked test remains pending rather than passed. If a competency scores below 2, revisit its corresponding lesson section, complete a different fixture independently and record a fresh reassessment. If a trace differs but the final count matches, investigate the trace contract rather than claiming success from the final number alone.

### 11.3 Evidence template (learner-owned record)

Record the following in your learning notes or local evidence file, keeping it separate from the code under test:

| Evidence field | Learner entry |
|---|---|
| Date, interpreter version and OS | |
| Exercise, code version or commit | |
| Input contract and assumptions | |
| Invariant and observation point | |
| Variant and termination argument | |
| Expected normal and early-exit postconditions | |
| Fixture and expected output before execution | |
| Expected trace before execution | |
| Actual output and observed trace | |
| Test command and result | |
| Deliberate fault and first failing case | |
| Restored baseline rerun result | |
| Independent variations and AI assistance disclosure | |
| Remaining gaps and remediation result | |

If an AI assistant proposes a loop or a proof, verify its invariant at the correct observation point, test every exit path, and compare its claimed execution results with actual runs. Do not accept a generated trace as observed evidence without reproducing it. Reject test changes that merely make an incorrect implementation appear successful. Retain your ability to reconstruct the core loop and explain it without AI assistance.

## 12. Summary and curriculum handoff

A reliable finite loop starts with a clear input/output contract. An invariant describes a meaningful relationship between state and the work already done. Establish it initially, preserve it through each iteration, and combine it with the exit condition to derive the promised result. A loop variant demonstrates termination when it decreases in a well-founded domain and each transition finishes. Together these establish total correctness within the stated model. Early exits and errors require separate reasoning; a partial count is not a completed batch result.

For the positive counter, the core relationship is `count = P(i)` and `0 <= i <= n`; the variant is `n - i`. The invariant is true initially, holds at every guard check, and implies the correct count when the guard becomes false. The trace includes the initial and final states. Independently specified empty, all-positive, no-positive, boundary and fault-injection tests connect the mathematical argument with actual Python behavior.

This concludes the numbered theory lessons in Module 03. Your next scheduled learning artifact is [Transaction Classifier and Summary](../Projects/01-transaction-classifier-and-summary.md). The project will integrate conditionals, iteration, counting, aggregation and trace verification. Do not assume project completion from reading this file: complete the independent exercises and demonstrate the mastery criteria before relying on these skills in subsequent modules. Stage 2 will extend the same habits to more complex algorithms and data structures; Module 04 will strengthen the design of reusable, testable functions.
