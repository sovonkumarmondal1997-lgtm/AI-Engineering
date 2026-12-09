# 10 — Loop Invariants and Basic Correctness Reasoning

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `01-Computational-Thinking-and-Program-Design/`  
**Subcategory:** `SC03-Requirements-Correctness-and-Debugging/`  
**Level:** Beginner → foundational algorithm correctness reasoning  
**Suggested study time:** 150–210 minutes, plus independent practice and remediation

## 1. Purpose and learning outcomes

A program that adds three numbers correctly might still skip a value when given a longer list, access an invalid index when given an empty list, or never stop when an index is not advanced. Testing examples is essential, but it cannot by itself explain why a loop works for every input allowed by its specification. A loop invariant gives us that explanation by expressing a relationship that remains true at defined boundaries of repeated computation.

In earlier lessons, you learned to model state, trace algorithms on paper, define contracts and establish expected test results before writing code. This lesson combines those skills. You will reason about what the accumulator means, how the loop advances, when the algorithm stops, and why the final value is the required answer. The primary example is summing a finite sequence of integers. It is intentionally small enough to understand without advanced Python syntax or formal mathematics.

After completing this lesson, you should be able to:

- Identify the loop state, guard, body, initialization and exit condition.
- Explain a loop invariant in your own words and distinguish it from a variable, guard and postcondition.
- State a meaningful invariant for an accumulator and an index, including index bounds.
- Establish initialization, preservation and the exit argument for partial correctness.
- Show termination using a nonnegative integer quantity that strictly decreases on every executed iteration.
- Explain the difference between partial and total correctness, under stated assumptions.
- Trace empty, single-item, three-item, boundary and signed-input examples on paper before execution.
- Translate a verified pseudocode algorithm into a small Python implementation and test its complete output contract.
- Detect an incorrect initialization, skipped item, off-by-one condition, missing progress update and weak invariant.
- Design and verify an independent variation without copying the guided solution.
- Relate invariant reasoning to aggregation, data processing and AI workflow bookkeeping without introducing distributed-system implementation prematurely.

## 2. Prerequisites and study methodology

Review [Sequence, selection, iteration, and abstraction](../SC01-Computation-Expressions-and-Control-Basics/04-sequence-selection-iteration-and-abstraction.md), [Pseudocode, flowcharts, and dry runs](../SC02-Problem-Decomposition-State-and-Program-Modelling/07-pseudocode-flowcharts-and-dry-runs.md), [State and state modelling](../SC02-Problem-Decomposition-State-and-Program-Modelling/08-state-and-state-modelling.md), [Preconditions, postconditions, and edge cases](06-preconditions-postconditions-and-edge-cases.md), and [Requirements, constraints, and test cases before coding](09-requirements-constraints-and-test-cases-before-coding.md).

You need basic addition, subtraction, integer comparisons, and a conceptual understanding of list indexing and a loop. Detailed collection semantics, function syntax and formal proofs are not prerequisites; code using these features is a guided preview. No calculus, advanced discrete mathematics or external Python package is needed.

### 2.1 Readiness diagnostic

Answer before checking the right-hand column.

| Question | Self-check |
|---|---|
| What is the value of a running total before any items are added? | Zero for ordinary addition. |
| What does index 0 identify in a nonempty Python list? | The first item. |
| If three items have been processed, what is their count? | Three, regardless of their values. |
| Does an empty list have an item at index 0? | No. |
| Is `k < n` true when `k == n`? | No. |
| Is a successful numeric zero the same as rejection? | No; a contract must distinguish them. |
| Can tests establish the behavior of untested inputs by themselves? | No. General reasoning is needed unless the entire specified domain and relevant conditions are covered. |

If you cannot explain an answer, revisit the prerequisite and trace a smaller example before proceeding.

### 2.2 Study sequence and safe environment

Use paper first, then a local editor and Python 3.12 or a compatible later Python 3 interpreter. Record the actual interpreter version (`python --version` or `python3 --version`). Use a disposable authorized scratch location, for example a file named `prefix_sum_practice.py`. This is a suggested practice filename, not a new required curriculum file. Do not overwrite existing learning files or project artifacts. No network, private data, credentials, external services or installations are needed.

Follow this order: understand the specification → write independent expected results → define state and invariant → design pseudocode → trace → reason about initialization, preservation, exit and termination → implement → execute → compare → correct and rerun → independently vary the requirement.

The expected outputs in this lesson are predictions for you to verify. Do not describe them as your own execution evidence until you have actually run the program. Do not use an unbounded defective loop to demonstrate nontermination; reason about it on paper or use a bounded diagnostic explicitly designed for safety.

## 3. Loop anatomy and computational state

### 3.1 A loop is a repeated state transformation

A loop allows a program to perform related work multiple times without writing a separate instruction for every item. Each execution of the body is called an iteration. The guard is the condition that decides whether a `while` loop will execute another iteration. In the algorithm studied here the condition is tested before each body execution; if it is initially false, the body executes zero times.

For a running sum of items, we choose three important pieces of state: `n` (the fixed number of items), `k` (how many items have been processed, also the index of the next item if one exists), and `total` (the accumulated sum). The input sequence is also relevant: the meaning of the total depends on which sequence we are processing. For this model the sequence and its length stay unchanged during calculation.

| Part | Role in our sum algorithm |
|---|---|
| Input | A finite sequence of permitted integer values |
| Initialization | Set `k = 0`, `total = 0`, and record `n = length(items)` |
| Guard | `k < n` |
| Body | Add the item at index `k`; increase `k` by one |
| Exit | The guard is false |
| Result | The accumulated sum |

A boundary in this lesson means the point just before evaluating the guard, or equivalently the point after completing the preceding iteration. Initialization establishes the first such boundary. The final guard evaluation is a boundary even when it evaluates to false.

### 3.2 Distinguish changing values from stable relationships

Suppose the input is `[4, 7, 2]`. The total changes from 0 to 4, then 11, then 13. The index changes from 0 to 1, then 2, then 3. Neither variable is constant. However, at every boundary the total equals the sum of the items already processed. That relationship stays true even while both values change.

A loop invariant is a statement about the computational state, not a particular variable that must remain unchanged. Some algorithms do use fixed values, but being fixed does not make a value a sufficiently informative invariant.

### 3.3 Boundary versus intermediate operation

For the first iteration of `[4, 7, 2]`, the state before the body is `(k = 0, total = 0)`. After adding 4 but before advancing `k`, the state is `(k = 0, total = 4)`. The prefix-sum relationship is temporarily false at that intermediate point. After increasing `k`, the state becomes `(k = 1, total = 4)`, and the relationship is restored.

| Program point | k | total | Sum of first k items | Relationship holds? |
|---|---:|---:|---:|---|
| Before body | 0 | 0 | 0 | Yes |
| After addition only | 0 | 4 | 0 | No |
| After increment | 1 | 4 | 4 | Yes |

This is not a defect because the invariant is defined at loop boundaries, not after every statement. It would become a defect if an observation or early exit exposed that intermediate state as if it were a valid completed boundary. Production systems may impose additional rules at externally visible boundaries; those rules are outside this local single-threaded example.

## 4. Loop invariants and correctness

### 4.1 Definition and notation

An invariant is a property that is established and preserved at specified loop boundaries. We write it as a precise statement that can be evaluated as true or false. It should describe enough about partial progress to help establish the final result.

For the guided summation algorithm, the invariant is:

```text
0 <= k <= n
n == length(items), and items is unchanged from entry
total == sum(items[:k])
```

The notation `items[:k]` means the prefix containing the first `k` items, beginning at index 0 and excluding index `k`. It contains exactly `k` items when `0 <= k <= n`. For example, with `[4, 7, 2]`, `items[:0]` is `[]`, `items[:1]` is `[4]`, `items[:2]` is `[4, 7]`, and `items[:3]` is the full list. The sum of an empty prefix is defined to be zero. `sum` here denotes the mathematical sum; Python's built-in `sum` can check it in our small integer examples. `==` compares values; `=` in Python assigns a value to a name.

The bound on `k` matters. Without it, the prefix expression may not express how far the loop has progressed. Python slicing can return the full list even when the end index is beyond the list length. A sum-only invariant could therefore fail to detect an index that has advanced too far. The fixed-input assumption also matters: changing the list could invalidate the intended relationship to the original input.

### 4.2 What an invariant is not

| Candidate statement | Evaluation |
|---|---|
| `k < n` | A guard; false at ordinary loop exit, so not the required boundary invariant. |
| `total == sum(items)` | The desired final postcondition; not generally true during processing. |
| `total >= 0` | Not valid for permitted signed inputs; even for nonnegative inputs, too weak to establish the exact sum. |
| `0 <= k <= n` | A necessary bound, but does not establish that the accumulated value is correct. |
| `total == sum(items[:k])` together with index bounds and fixed input | Describes both progress and the relationship needed at exit. |

A weak invariant can be true yet fail to prove the required result. An overly strong statement may not hold initially or may not be preserved. The goal is not the longest possible assertion: it is an appropriate relationship for the contract and algorithm.

### 4.3 Preconditions, invariants, postconditions and progress

A precondition describes what must be true before relying on the algorithm. Here the items form an unchanged finite list of valid integers. A postcondition describes what the algorithm promises on specified completion. Here the returned total equals the sum of the entire original list, which is left unchanged. The invariant connects the two by describing correct partial progress.

A loop variant (also called a decreasing measure) is different from an invariant. It is a quantity that changes in a controlled way so the loop cannot execute indefinitely. For this algorithm it is `n - k`, the number of items still to process. It is a nonnegative integer at the specified boundaries and decreases by exactly one whenever the guard is true and the body completes.

```text
Precondition
    |
    v
Initialization ----> Invariant holds at first boundary
                         |
                         v
                   Evaluate guard
                   /            \
                True            False
                 |                |
                 v                v
             Loop body      Invariant + false guard
                 |                |
    Restore invariant             v
    and decrease variant     Postcondition
                 |
                 +----> Evaluate guard again
```

### 4.4 Partial correctness and total correctness

Partial correctness means that, for a permitted starting situation, if the algorithm terminates normally, its specified result is correct. It does not establish that normal termination happens. Total correctness combines partial correctness with a termination argument under the same assumptions. We consider ordinary sequential execution without external interference, resource exhaustion or interpreter failure; no claim of availability or fault tolerance is implied.

A loop can preserve its invariant and still never finish. If a loop with `k = 0` and `total = 0` does nothing each time while `k < n`, the prefix-sum invariant remains true but the number of remaining items never decreases. For nonempty input, the guard remains true. This is the simplest way to see why a proof of preservation is not enough.

## 5. The four correctness obligations

### 5.1 Initialization — establish the first boundary

Set `k = 0`, `total = 0`, and `n` to the length of the unchanged sequence. Because the sequence is finite, `n >= 0`. Therefore `0 <= 0 <= n`. The first zero items form an empty prefix, whose sum is zero. Thus `total == sum(items[:0])` is true. The invariant holds before any iteration, even for an empty input.

A common mistake is starting the accumulator at 1, which fails the empty-prefix relationship before the loop runs. Another is initializing `k` to 1 while leaving `total = 0`, which fails whenever the first item is nonzero. Correctness starts before the loop body.

### 5.2 Preservation — prove one arbitrary iteration

Assume the invariant is true at a loop boundary and that the guard is true. Call the current index `k_old` and the current total `total_old`. We know `0 <= k_old < n`, so `items[k_old]` is a valid list access. The first `k_old` items have sum `total_old` by the invariant.

Execute:

```text
new_total = total_old + items[k_old]
new_k = k_old + 1
```

The prefix with `new_k` items is exactly the previous prefix plus the next item. Consequently, `new_total` equals the sum of the first `new_k` items. Since `k_old < n`, increasing by one gives `new_k <= n`, and since `k_old >= 0`, the new index is nonnegative. The input is not modified. All clauses of the invariant are restored.

This reasoning is for an arbitrary permitted boundary, not just the first, second or third iteration of a chosen example. Once initialization and preservation hold, the same relationship is established at every reached boundary by repeated application of the argument (the intuitive idea behind induction).

### 5.3 Exit — derive the promised result

When the guard becomes false, `k < n` is false, so `k >= n`. The invariant also gives `k <= n`. Both can hold only when `k == n`. Substitute this value into `total == sum(items[:k])` and obtain `total == sum(items[:n])`. Since `n` is the list length, the prefix is the entire input. The promised total follows. The unchanged-input clause establishes the non-mutation promise as well.

This is why it is useful to try the exit argument when designing an invariant: if the proposed property does not imply the required result when the guard is false, it is too weak.

### 5.4 Termination — show that progress cannot continue forever

Let `remaining = n - k`. From the invariant, it is a nonnegative integer. When the guard is true, `remaining` is positive. After a completed iteration, `k` increases by one, so the new value of `remaining` is the old value minus one. A nonnegative integer cannot decrease by one indefinitely. After exactly `n` body executions starting from `k = 0`, the guard is false. For `n = 0`, there are zero iterations.

The increasing `k` is useful evidence of progress because it is bounded by `n`; an increasing variable alone would not establish termination. Similarly, decreasing a number is not enough without a suitable bound and strict progress. For example, a positive real number repeatedly halved can stay positive indefinitely in ideal exact arithmetic. The decreasing integer measure here avoids that issue.

### 5.5 Compact reasoning record

| Obligation | Evidence for the guided algorithm |
|---|---|
| Initialization | Empty prefix and total both equal zero; index zero is within bounds. |
| Preservation | Add the next valid item and advance the count together. |
| Exit | False guard plus index bound implies `k == n`. |
| Termination | Remaining count starts at n and decreases by one to zero. |

Together, these arguments explain correctness for every permitted input under the model assumptions. A trace illustrates the reasoning but is not a substitute for the arbitrary-iteration argument. Tests then check whether the actual implementation agrees with the intended design.

## 6. Worked example — summing the first k items

### 6.1 Problem specification before algorithm design

A small local data-processing program receives a list of integer measurements. It must return the exact sum of every value. The signed domain allows decreases, corrections and zero readings; this is a synthetic example and not a real sensor specification. There is no external data source or numerical averaging in the primary task.

| ID | Requirement or constraint |
|---|---|
| R1 | Accept an exact built-in Python list containing at most 100 values. |
| R2 | Each value must be an exact integer in the inclusive range -100,000 to 100,000. |
| R3 | A valid empty list has sum zero. Include every permitted item exactly once. |
| R4 | Return `("OK", total)` for valid input, where total is an exact integer. |
| R5 | Reject invalid collection type or length with `("INVALID_LIST", None)`; reject invalid item with `("INVALID_ITEM", None)`. Validate collection type and length before checking items. Reject the entire input, never return a partial numeric total. |
| R6 | Do not change the input list. Assume no external mutation during the call. |
| R7 | The internal calculator uses index-based iteration and terminates for every valid input. |

These limits are educational design choices. Exact integer type excludes `True` and `False`, even though Python's `bool` is a subclass of `int`. The public function accepts input candidates; the internal calculator relies on its established precondition. Invalid candidates do not enter calculation. Calling the internal function directly with invalid data is outside its contract.

### 6.2 Independent expected test cases

Record these expected results before writing pseudocode. For success cases, use ordinary arithmetic or group values independently. For rejection cases, apply R1, R2 and R5, not Python's incidental behavior.

| ID | Input | Expected result | Reason |
|---|---|---|---|
| T01 | `[]` | `("OK", 0)` | Empty prefix and zero iterations |
| T02 | `[1250, 750, 500]` | `("OK", 2500)` | Three items: 2000 + 500 |
| T03 | `[7]` | `("OK", 7)` | Exactly one item |
| T04 | `[4, -7, 2]` | `("OK", -1)` | Signed total, can decrease |
| T05 | `[0, 0, 0]` | `("OK", 0)` | Zero values |
| T06 | `[-100000, 100000]` | `("OK", 0)` | Both value boundaries |
| T07 | `[100000] * 100` | `("OK", 10000000)` | Maximum list length and values |
| T08 | `[-100000] * 100` | `("OK", -10000000)` | Minimum permitted total |
| T09 | `[100000, 1, -100000]` | `("OK", 1)` | Cancellation |
| T10 | `[2, 2, 2]` | `("OK", 6)` | Repeated values count separately |
| T11 | `None` | `("INVALID_LIST", None)` | Missing list |
| T12 | `"123"` | `("INVALID_LIST", None)` | Text instead of list |
| T13 | `(1, 2)` | `("INVALID_LIST", None)` | Tuple outside selected domain |
| T14 | `[0] * 101` | `("INVALID_LIST", None)` | Length exceeds limit |
| T15 | `[1, True]` | `("INVALID_ITEM", None)` | Boolean is not exact int |
| T16 | `[2, 3.0]` | `("INVALID_ITEM", None)` | Float |
| T17 | `[100001]` | `("INVALID_ITEM", None)` | Above upper value bound |
| T18 | `[-100001]` | `("INVALID_ITEM", None)` | Below lower value bound |
| T19 | `[5, "2"]` | `("INVALID_ITEM", None)` | Numeric text |
| T20 | `[5, None]` | `("INVALID_ITEM", None)` | Invalid last item, no partial total |
| T21 | `[False] + [0] * 100` | `("INVALID_LIST", None)` | Length rejection precedes item checks |
| T22 | `[[1]]` | `("INVALID_ITEM", None)` | Nested collection |

The notation `[x] * 100` builds a list of 100 occurrences of x; it is a compact test fixture, not a multiplication of the resulting sum. The maximum absolute total is 100 × 100,000 = 10,000,000, because at most 100 terms each have absolute value at most 100,000.

### 6.3 Decomposition and pseudocode

Separate validation from calculation. Validation establishes the precondition of the internal loop. The calculator returns one exact integer, while the public wrapper maps invalid candidates to an explicit status/result pair.

```text
ALGORITHM SUM_MEASUREMENTS(candidate)
    IF candidate is not an exact list THEN
        RETURN (INVALID_LIST, NONE)
    END IF
    IF length(candidate) > 100 THEN
        RETURN (INVALID_LIST, NONE)
    END IF
    FOR EACH item IN candidate DO
        IF item is not an exact integer THEN
            RETURN (INVALID_ITEM, NONE)
        END IF
        IF item < -100000 OR item > 100000 THEN
            RETURN (INVALID_ITEM, NONE)
        END IF
    END FOR
    RETURN (OK, SUM_VALID_ITEMS(candidate))
END ALGORITHM

ALGORITHM SUM_VALID_ITEMS(items)
    n <- length(items)
    k <- 0
    total <- 0
    WHILE k < n DO
        total <- total + items[k]
        k <- k + 1
    END WHILE
    RETURN total
END ALGORITHM
```

The symbols `<-` and `NONE` are pseudocode conventions, not Python syntax. The validation loop is also finite because it iterates over a bounded unchanged list; its conceptual invariant is that every previously checked item satisfies R2. We focus the detailed proof on the summation loop. No arithmetic occurs in the calculator until all items have passed validation.

### 6.4 Flowchart for the internal calculation

```mermaid
flowchart TD
    A([Start with validated items]) --> B[Set n to length, k to 0, total to 0]
    B --> C{k less than n?}
    C -->|Yes| D[Add items at index k to total]
    D --> E[Increase k by 1]
    E --> C
    C -->|No| F[Return total]
    F --> G([End])
```

Text equivalent: initialize → test the guard → if true, add one item and advance the index, then repeat the guard → if false, return the total. The invariant is checked conceptually before each decision; `n - k` decreases across the loop-back path. Use the text representation if your Markdown viewer does not render Mermaid.

### 6.5 Mandatory trace A — empty list

Input: `[]`. Expected result: zero. `n = 0`.

| Boundary | k | total | Prefix | Prefix sum | Guard k < n | Remaining n - k |
|---|---:|---:|---|---:|---|---:|
| Initial and final | 0 | 0 | `[]` | 0 | False | 0 |

No body execution takes place. In particular, the program never accesses `items[0]`. The invariant and exit condition hold at the same first boundary, so the result is zero. If the code attempted to read the first item before checking the guard, this input would expose a defect.

### 6.6 Mandatory trace B — three-element list

Input: `[1250, 750, 500]`. Expected result: 2500. `n = 3`.

| Boundary | k | total | Processed prefix | Prefix sum | Guard k < n | Remaining n - k | Next action |
|---|---:|---:|---|---:|---|---:|---|
| 0 | 0 | 0 | `[]` | 0 | True | 3 | Add 1250; advance |
| 1 | 1 | 1250 | `[1250]` | 1250 | True | 2 | Add 750; advance |
| 2 | 2 | 2000 | `[1250, 750]` | 2000 | True | 1 | Add 500; advance |
| 3 | 3 | 2500 | `[1250, 750, 500]` | 2500 | False | 0 | Return 2500 |

There are four boundary observations but three executed iterations. The fourth guard is false, and no item at index 3 is accessed. The processed prefix grows by exactly one item at each step. The invariant holds at every boundary, and the remaining count decreases from 3 to 0.

### 6.7 Signed-input trace — progress is not the total

Input: `[4, -7, 2]`. Expected result: -1. `n = 3`.

| Boundary | k | total | Guard | Remaining |
|---|---:|---:|---|---:|
| 0 | 0 | 0 | True | 3 |
| 1 | 1 | 4 | True | 2 |
| 2 | 2 | -3 | True | 1 |
| 3 | 3 | -1 | False | 0 |

The total rises, falls, and rises again. It is not a useful monotonic progress measure. The count of remaining items decreases regardless of the signs of the data. This distinction matters in financial adjustments, signed sensor measurements and other aggregations.

## 7. Guided Python implementation

### 7.1 Translate the design without changing the contract

Copy the following complete block only after attempting the paper design. The leading underscore in `_sum_valid_items` is a naming convention indicating an internal helper, not enforced access control. `type(x) is int` checks the exact built-in type. `len` obtains the number of items. Indexing retrieves the item at a zero-based position. The wrapper's `for` loop visits each candidate item for validation. Each `return` exits the current function and supplies a result to its caller. These are guided previews; later modules teach them in detail.

```python
# Block 1: complete reference implementation and demonstration.
def _sum_valid_items(items):
    n = len(items)
    k = 0
    total = 0

    # Loop boundary invariant:
    # 0 <= k <= n, items unchanged, total == sum(items[:k])
    while k < n:
        total = total + items[k]
        k = k + 1

    return total


def sum_measurements(candidate):
    if type(candidate) is not list:
        return ("INVALID_LIST", None)
    if len(candidate) > 100:
        return ("INVALID_LIST", None)

    for item in candidate:
        if type(item) is not int:
            return ("INVALID_ITEM", None)
        if item < -100000 or item > 100000:
            return ("INVALID_ITEM", None)

    return ("OK", _sum_valid_items(candidate))


print(sum_measurements([]))
print(sum_measurements([1250, 750, 500]))
print(sum_measurements([4, -7, 2]))
print(sum_measurements([5, None]))
```

Expected output:

```text
('OK', 0)
('OK', 2500)
('OK', -1)
('INVALID_ITEM', None)
```

The main calculation does not compute `sum(items[:k])` on every iteration; the invariant is documented as a relationship. Recomputing it is useful for small diagnostic examples, not needed for the actual algorithm. An ordinary production sum of valid integers would typically use the built-in `sum(items)` for clarity; the explicit loop is chosen for learning correctness reasoning.

### 7.2 Inspect boundaries with a diagnostic-only trace

The next complete block operates only on a permitted list, passed to it by the demonstration. It is not a second public validation API. It prints boundary observations and raises an explicit error if a checked property does not hold. The prefix operation creates a list slice. The built-in sum is a separate diagnostic reference for the prefix, not the calculation under test. The immutable integer variables in each row are printed before the next state change.

```python
# Block 2: diagnostic-only trace for small, prevalidated inputs.
def trace_sum(items):
    n = len(items)
    k = 0
    total = 0
    while True:
        prefix_sum = sum(items[:k])
        if not (0 <= k <= n and total == prefix_sum):
            raise RuntimeError("Loop boundary mismatch")
        print(k, total, n - k, k < n)
        if k == n:
            return total
        total = total + items[k]
        k = k + 1


print("empty")
print("result:", trace_sum([]))
print("three items")
print("result:", trace_sum([1250, 750, 500]))
```

Expected output:

```text
empty
0 0 0 False
result: 0
three items
0 0 3 True
1 1250 2 True
2 2000 1 True
3 2500 0 False
result: 2500
```

The diagnostic uses `while True` and a deliberate return at `k == n` so that the final boundary is printed. It is logically equivalent to the guarded sum under the specified bounds and unchanged input, but it is a different implementation; printing its trace is not direct evidence of the reference loop's internal execution. The reference function must be verified separately. The diagnostic checks index bounds and prefix equality; the unchanged-input assumption is part of its contract, not a separate per-boundary mutation check.

A failed diagnostic raises `RuntimeError` rather than silently printing a successful result. Do not use Python's `assert` to enforce required validation; optimized execution can omit assertion statements. Tests and debug-only assertions can be useful when their execution conditions are understood, but explicit validation belongs at a required input boundary.

## 8. Guided practical lab — verify the invariant and result

### 8.1 Lab specification

**Title:** Build and verify a bounded integer aggregation. **Difficulty:** Beginner, with foundational correctness reasoning. **Associated theory:** Sections 3–7. **Purpose:** demonstrate that the loop processes exactly the intended prefix, advances toward termination and returns the specified result. **Prerequisites:** basic arithmetic, paper tracing, comparison operators and the guided code above.

Your task is to implement R1–R7 from Section 6.1. The input is a local Python object, not text from a console or a file. Outputs are explicit pairs; the internal helper accepts only a valid list and returns an integer. Preserve the original list, reject an invalid last item before aggregation, use no external packages and do not hide an error with a default total. The full input limits and examples are in Sections 6.1–6.2.

### 8.2 Guided activity sequence

1. Rewrite the specification in your own words, naming the units of the values and the meaning of zero and `None`. The measurements use a common synthetic integer unit; do not mix different units.
2. Write T01, T02, T04, T07, T14 and T20 on paper with their expected pairs before running any code.
3. Draw the state `(k, total)` and mark the fixed `n` and original sequence. Write the invariant and the variant separately.
4. Reproduce the pseudocode without looking at the Python block. Trace `[]` and `[1250, 750, 500]` with a row for the final false guard.
5. Explain the preservation step for an arbitrary `k`, not just a value from the trace. Explain why no out-of-range access occurs.
6. Implement the calculator and validation wrapper. Run Block 1 and compare the full outputs with expectations.
7. Run Block 2 to observe its boundary diagnostics. Explain how it differs from Block 1 and why it is not a performance optimization.
8. Run the reference suite below, check both status and value, then investigate any mismatch. Do not modify the expected outputs merely to make a test pass.
9. Reproduce a finite deliberate defect from Section 9 and run the unchanged suite after repair.
10. Complete an independent variation from Section 11 without copying the guided implementation.

### 8.3 Reference test runner

Place this dependent block below Block 1 in the same scratch script. The cases reproduce the independently specified table from Section 6.2. A list of test records groups each identifier, candidate and expected result. The runner uses explicit conditional checks and `raise` rather than assertions that could be removed with optimization. Its comparison checks both values and exact output types: for example, Python considers `True == 1`, so equality alone would not detect a Boolean replacing an integer.

```python
# Block 3: dependent on Block 1.
CASES = [
    ("T01", [], ("OK", 0)),
    ("T02", [1250, 750, 500], ("OK", 2500)),
    ("T03", [7], ("OK", 7)),
    ("T04", [4, -7, 2], ("OK", -1)),
    ("T05", [0, 0, 0], ("OK", 0)),
    ("T06", [-100000, 100000], ("OK", 0)),
    ("T07", [100000] * 100, ("OK", 10000000)),
    ("T08", [-100000] * 100, ("OK", -10000000)),
    ("T09", [100000, 1, -100000], ("OK", 1)),
    ("T10", [2, 2, 2], ("OK", 6)),
    ("T11", None, ("INVALID_LIST", None)),
    ("T12", "123", ("INVALID_LIST", None)),
    ("T13", (1, 2), ("INVALID_LIST", None)),
    ("T14", [0] * 101, ("INVALID_LIST", None)),
    ("T15", [1, True], ("INVALID_ITEM", None)),
    ("T16", [2, 3.0], ("INVALID_ITEM", None)),
    ("T17", [100001], ("INVALID_ITEM", None)),
    ("T18", [-100001], ("INVALID_ITEM", None)),
    ("T19", [5, "2"], ("INVALID_ITEM", None)),
    ("T20", [5, None], ("INVALID_ITEM", None)),
    ("T21", [False] + [0] * 100, ("INVALID_LIST", None)),
    ("T22", [[1]], ("INVALID_ITEM", None)),
]


def matches(actual, expected):
    if type(actual) is not tuple or len(actual) != 2:
        return False
    if type(actual[0]) is not str or actual[0] != expected[0]:
        return False
    if expected[0] == "OK":
        return type(actual[1]) is int and actual[1] == expected[1]
    return actual[1] is None


passed = 0
for case_id, candidate, expected in CASES:
    # Snapshot the small synthetic fixture, including the nested list in T22.
    from copy import deepcopy
    before = deepcopy(candidate)
    actual = sum_measurements(candidate)
    if not matches(actual, expected):
        raise RuntimeError(f"{case_id}: expected {expected}, got {actual}")
    if candidate != before:
        raise RuntimeError(f"{case_id}: input values changed")
    passed = passed + 1

print(f"{passed}/{len(CASES)} reference cases passed")
```

Expected final line: `22/22 reference cases passed`. The standard-library `deepcopy` produces a separate snapshot for these simple synthetic fixtures, including nested lists; advanced copying semantics are deferred. Equality of snapshots detects final value differences in these fixtures, not all possible temporary mutations, identity changes or equal-but-different-type substitutions. The implementation itself contains no writes to the list or its elements. Do not claim that a snapshot alone proves absence of every possible side effect.

The runner stops at the first mismatch. Capture the failing test ID, expected and actual results, interpreter version and relevant state. After fixing the defect, rerun all 22 cases. A passing suite is evidence about the specified cases and environment, not a proof of every future implementation or environment.

### 8.4 Rejection-path verification (guided preview)

A returned rejection alone does not demonstrate that the calculator was never invoked. The wrapper may accidentally calculate first and then discard the result. For a stronger local diagnostic, temporarily substitute a counting function for the internal helper. This is a small test-double preview, not a technique to use in production services. Run the dependent block after Blocks 1 and 3 in the same disposable script.

```python
# Block 4: dependent on Blocks 1 and 3.
original_calculator = _sum_valid_items
calls = []


def counting_calculator(items):
    calls.append(len(items))
    return original_calculator(items)


_sum_valid_items = counting_calculator
try:
    rejected = 0
    for case_id, candidate, expected in CASES:
        if expected[0] == "OK":
            continue
        calls.clear()
        actual = sum_measurements(candidate)
        if not matches(actual, expected) or calls != []:
            raise RuntimeError(f"{case_id}: rejection path failed")
        rejected = rejected + 1

    # Positive control: the probe must detect a legitimate invocation.
    calls.clear()
    actual = sum_measurements([1, 2])
    if not matches(actual, ("OK", 3)) or calls != [2]:
        raise RuntimeError("Positive control failed")
    print(f"{rejected} rejection paths and positive control passed")
finally:
    _sum_valid_items = original_calculator
```

Expected output: `12 rejection paths and positive control passed`. The temporary replacement is restored even if a diagnostic fails. `try/finally`, function references and test doubles are later topics; understand this example as a way to observe whether a responsibility was invoked, not as required independent syntax mastery. The wrapper still performs validation work on invalid candidates, but the numeric aggregation helper must not execute.

### 8.5 Requirements-to-evidence mapping

| Requirement | Evidence you must produce |
|---|---|
| R1 collection and length | T01, T07, T11–T14, T21 |
| R2 exact type and range | T06, T08, T15–T20, T22 |
| R3 correct summation and empty identity | T01–T10 plus the invariant and exit argument |
| R4 status and exact result type | All successful complete-pair checks |
| R5 rejection and precedence | T11–T22 and the call-path diagnostic |
| R6 input preservation | Code inspection and before/after fixture comparisons |
| R7 termination and index-based loop | Variant argument, empty and three-item traces, code inspection |

An execution trace is particularly useful for R7 but cannot alone establish termination for an untested state. The decreasing-measure argument covers all permitted starting states in the model. Likewise, a correct mathematical argument does not automatically establish that a different program implements the same rules.

### 8.6 Evidence log and acceptance criteria

Record the actual environment and each executed test separately. Leave the observed-result column blank until you execute it.

| Evidence | Expected | Observed | Pass/fail and explanation |
|---|---|---|---|
| Interpreter version | Compatible Python 3 | | |
| Empty trace | k=0, total=0, remaining=0, false guard | | |
| Three-item trace | Four boundaries, total=2500, remaining=0 | | |
| Signed trace | Final total=-1 | | |
| Reference suite | 22/22 | | |
| Rejection probe | 12 rejected cases, positive control passes | | |
| Deliberate defect | At least one unchanged test detects it | | |
| Corrected program | Full suite passes again | | |
| Independent variation | Learner-defined expected outcomes | | |

Deliver your specification, pseudocode, two mandatory trace tables, four-obligation reasoning record, scratch implementation, actual output log, defect investigation and independent variation. Acceptance requires correct inputs and outputs, all reference cases passing, valid state bounds at every conceptual boundary, a justified termination argument, rejection without a numeric total and no final input changes. Explain any discrepancy and rerun after correction. A missing execution log is incomplete evidence, not a pass.

## 9. Debugging with invariants and progress reasoning

### 9.1 Find the earliest violated obligation

Suppose an algorithm returns an incorrect sum. Instead of changing statements until one sample works, identify the first point at which the specified relationship stops holding. Check the initialization first; then inspect the guard and each state update. A correct initial and final total can conceal a defect on some inputs, particularly inputs containing zero or repeated values.

| Defect | First affected obligation | Symptom or detection case |
|---|---|---|
| Initialize total to 1 | Initialization | Empty list incorrectly returns 1 |
| Initialize k to 1, total to 0 | Initialization | Nonzero first item is skipped |
| Replace `total = total + items[k]` with `total = items[k]` | Preservation | Three positive items yield last item only |
| Increase k by 2 | Preservation | Items skipped or bounds exceeded |
| Use `k < n - 1` as guard | Exit argument | Last item omitted; singleton returns zero |
| Use `k <= n` as guard | Safe access | Empty list immediately accesses invalid index |
| Remove increment but keep adding | Preservation and progress | Repeatedly processes the same item |
| Remove the entire body update | Termination only | Invariant can hold forever with unchanged state |

The examples of missing progress are conceptual. Do not run those loops without an explicit bounded diagnostic. An `IndexError` from an off-by-one condition is not successful completion even though execution stops.

### 9.2 Worked finite defect — premature exit

The following standalone code is intentionally wrong, but it terminates for the shown finite inputs. Predict the outcomes before running it. Compare with the requirements, not with the defective function's output.

```python
# Block 5: deliberate finite defect and corrected control.
def faulty_sum(items):
    n = len(items)
    k = 0
    total = 0
    while k < n - 1:  # Deliberate defect: stops before the last item.
        total = total + items[k]
        k = k + 1
    return total


def corrected_sum(items):
    n = len(items)
    k = 0
    total = 0
    while k < n:
        total = total + items[k]
        k = k + 1
    return total


for items in [[], [7], [1250, 750, 500]]:
    print(items, faulty_sum(items), corrected_sum(items))
```

Expected output:

```text
[] 0 0
[7] 0 7
[1250, 750, 500] 2000 2500
```

The faulty loop still preserves `total == sum(items[:k])` and the index bounds at every reached boundary. It also terminates: whenever it runs, `n - k` decreases. But the false guard now gives `k >= n - 1`, not `k >= n`. For the three-item input, the loop stops with k=2 and total=2000. The invariant describes a correctly computed prefix, but the wrong guard means the prefix need not be the whole list. The exit obligation fails. Correcting the guard restores that obligation. This example demonstrates why merely observing an invariant at each reached boundary is insufficient.

### 9.3 Worked paper-only defect — no progress

Consider a loop which leaves both k and total unchanged. Starting at `(0, 0)` with `[4]`, the prefix is always empty, its sum is zero, and the index bounds hold. Yet `k < 1` remains true and `n - k` stays 1. Initialization and preservation hold, and the ordinary exit argument would hold if the guard ever became false. The missing termination argument prevents total correctness. Do not execute this defective loop. Three identical predicted rows on paper are enough to illustrate the stalled state, but the reasoning about unchanged state explains why the pattern continues.

### 9.4 Debugging procedure

Reproduce a failing case using its original input. Confirm the expected outcome independently. Write the state at the first boundary and check the invariant. Trace one iteration at a time, recording guard, updated index, total and remaining count. Distinguish a temporary intermediate state from a completed boundary. If every reached boundary is valid, examine whether the guard yields the promised final state. If progress stops, examine the variant. Make a minimal change, rerun the original failing case, then all unchanged tests and boundary cases. Record the cause, not just the fix.

A tool or AI coding assistant may suggest a plausible correction that weakens the specification or the invariant. Reject that approach unless the requirement itself has legitimately changed. Ask the tool to explain the failing trace only after you have performed your own diagnosis. Verify any generated code in a disposable environment. Never delete a failing test, replace expected results with actual results, or claim an unexecuted test passed.

## 10. Engineering applications and trade-offs

### 10.1 Business and data engineering

In a financial ledger aggregation, a useful invariant might express that the running balance equals the starting balance plus the net effect of the first k validated transactions. Negative adjustments mean that the balance need not increase, so progress should be expressed by processed record count rather than balance. A real ledger has currency, ordering, rounding, authorization and persistence requirements beyond this example. A correct local sum does not guarantee a correct financial system.

In a data-quality batch, two counters could represent accepted and rejected records. At a boundary where every processed record has exactly one classification, `accepted + rejected == k` is an important invariant. It is necessary but not sufficient: it does not establish that each record was classified according to policy. A stronger invariant relates the individual counters to the classifications of the processed prefix. This distinction is useful in ETL, feature generation and evaluation pipelines.

For inventory events, an invariant such as `0 <= stock <= capacity` expresses state validity. It does not prove that a rejected sale left stock unchanged or that every successful sale decreased stock by exactly the requested amount. Those are transition-specific obligations. Earlier lessons showed how explicit event outcomes complement state validity.

### 10.2 AI engineering applications

In a local batch inference simulation, a worker might track `processed`, `succeeded` and `failed`. If each completed item has exactly one outcome, `processed == succeeded + failed` is a consistency property at a completed-item boundary. A stronger property connects those counts to the identities and outcomes of the actual processed requests. If a retry is possible, the meaning of processed must be clarified: unique jobs and execution attempts are different quantities.

In an agent workflow with a bounded retry policy, a decreasing remaining-attempts count may help establish termination of a local retry loop. It does not guarantee termination of external calls, which may require timeouts, cancellation and handling of tool failures. Human review may pause a workflow rather than constitute a completed iteration. Model outputs can be nondeterministic; invariants should constrain the system's bookkeeping and permitted transitions, not promise identical model responses without supporting conditions.

Distributed state, concurrent updates, transactional isolation, idempotency and real agent orchestration are intentionally deferred. A local proof depends on stable input and sequential execution. Changing that context requires new assumptions and new correctness arguments.

### 10.3 Resource reasoning

For a valid list of n items, the validation pass visits n items and the aggregation body executes n times. The number of operations grows linearly with n under a simple bounded-integer operation model. The internal loop uses a fixed number of additional scalar variables, not a second list. In this bounded educational domain, integer sizes are limited as well. In general Python integers have arbitrary precision subject to available resources, so arithmetic cost may depend on operand size. Formal asymptotic analysis and machine-level resource accounting are later topics.

The trace diagnostic repeatedly constructs and sums prefixes of lengths 0, 1, ..., n. The cumulative number of prefix elements visited grows quadratically: 0 + 1 + ... + n = n(n+1)/2. It can temporarily allocate a prefix of up to n items and emits n+1 rows. It is appropriate for small teaching traces, not as a default production check on a large batch. The reference algorithm avoids that work. The test snapshot also uses extra memory; it is not part of the calculator's resource cost.

Choosing an explicit loop improves inspectability for learning. A built-in aggregation may be shorter and less error-prone when its semantics fit the contract. A one-pass validation and accumulation could reduce traversal work, but it would change the requirement that no numeric aggregation occurs before all validation succeeds. If partial calculations are permitted internally, the contract and tests must be revised explicitly. Do not claim a performance improvement without measurement in the intended environment.

## 11. Independent programming and design exercises

Attempt these after the guided lab. No complete implementation or solution is provided. For each exercise use a disposable scratch script, synthetic inputs and only the standard library. Write requirements, preconditions, postconditions, expected outcomes and rejection policy before pseudocode. Draw a trace, specify an invariant and a decreasing integer measure, implement, run and record evidence. Review the common failure modes in Section 9. The suggested hints are graduated; use the next hint only if you are blocked after an independent attempt.

### Exercise A — Sum only positive measurements (required variation)

**Difficulty:** Beginner. **Purpose:** change the aggregation rule while retaining the same accepted input domain and status/result contract as R1–R6. The result includes only values strictly greater than zero; zero and negative values are valid but make no contribution. An empty input still succeeds with zero. Invalid input must be rejected before aggregation. Use the guided index-based loop approach but do not copy its body without reasoning.

**Your tasks:** revise R3, define the changed prefix relationship, explain what happens when a valid item is not added, and give an exit and termination argument. Design expected cases for `[]`, `[5, -2, 7]`, `[-4, 0]`, `[100000] * 100`, and `[3, None]`, plus a new input of your own. Predict the outputs independently and record them before execution. Trace all boundaries of the mixed-sign case. Verify unchanged inputs, exact integer results, and rejection without a total.

**Hints:** (1) The count k tracks processed items, not included items. (2) A noncontributing item still advances k. (3) Describe the sum of a selected subset of the first k items, then connect that statement to the complete list at exit.

**Acceptance:** all learner-authored expected cases pass; the invariant expresses the new business rule; progress still occurs on every valid iteration; no premature return on a negative item. Deliver the changed specification, pseudocode, trace, code, actual test log and a short explanation of the difference from the guided implementation.

### Exercise B — Count measurements at or above a threshold

**Difficulty:** Beginner. **Purpose:** replace summation with counting. Accept the same bounded integer lists, plus an exact integer threshold in -100,000 through 100,000. Validate the list type/length first, then the threshold, then the items; use `INVALID_LIST`, `INVALID_THRESHOLD`, or `INVALID_ITEM` with `None` as appropriate. Return `("OK", count)` on success. Equality with the threshold qualifies. Empty lists count as zero.

**Your tasks:** specify an invariant relating the count to qualifying items in the processed prefix, not their numeric sum. Design cases for below, equal and above threshold; all qualifying; none qualifying; empty; repeated qualifying values; invalid threshold; and invalid item. Select concrete synthetic inputs and expected values yourself. Trace a case with three items and mixed qualification. Keep the input unchanged and show why the count is bounded.

**Hints:** (1) Every item contributes either zero or one. (2) The count and k have different meanings. (3) Test the exact equality condition separately from a larger value.

**Acceptance:** correct classification at equality, correct rejection precedence, valid output type and range, justified termination and all independent expected cases passing. Submit a requirement-to-test mapping and actual results.

### Exercise C — Data-quality counter pair

**Difficulty:** Beginner → intermediate reasoning. **Purpose:** model multiple related state fields. Input is an exact list of at most 100 exact integers in -100,000 through 100,000, using the same rejection precedence as the guided example. Classify readings between 0 and 100 inclusive as accepted; other permitted readings are rejected by the data-quality rule, not by input validation. Return `("OK", accepted, rejected)` after a valid list, and `(error_status, None, None)` for invalid input. Empty input returns two zero counters.

**Your tasks:** define both prefix-classification relationships and a conservation invariant. Write the two-counter transition rules and a progress measure. Construct normal, boundary, empty and malformed cases; include -1, 0, 100 and 101 in your test design. Explain why the conservation equality alone would not detect swapped labels. Trace a mixed list. Verify the complete returned tuple and preservation of input values.

**Hints:** (1) Separate malformed input from a valid reading rejected by a quality policy. (2) Exactly one counter changes per valid processed item. (3) Relate each counter to its intended classification, not merely to their sum.

**Acceptance:** all expected tuples match, both counters are nonnegative, the full count equals the list length at success, and the classification rule—not just conservation—is verified. Deliver a state diagram or table and an independently authored test suite.

### Exercise D — Diagnose an invariant-preserving premature exit

**Difficulty:** Beginner → intermediate. **Purpose:** distinguish partial progress from correct completion. Consider the guided calculator modified to use `while k + 1 < n` with the original body. The valid input domain and output contract are unchanged. Do not change the requirements to fit the code.

**Your tasks:** predict results for empty, singleton, three-item and last-item-zero lists of your own choosing. Identify whether initialization, preservation, exit and termination hold. Determine which case may conceal the defect and why. Execute the finite defective helper only with valid synthetic inputs. Write independent tests that detect it, repair it, then run the unchanged suite. Record the first relevant mismatch.

**Hints:** (1) A preserved prefix relationship does not say that all items were processed. (2) Use the false guard to derive a bound on k. (3) A zero omitted value can conceal a missing operation in output-only tests.

**Acceptance:** explain the failing obligation, demonstrate a test that exposes the defect and show regression evidence. Do not run a missing-increment variant.

### Exercise E — Local inference-outcome bookkeeping design

**Difficulty:** Intermediate conceptual preview. **Purpose:** transfer invariant reasoning to AI engineering without external model calls. A synthetic list of at most 100 outcome strings contains only exact strings `SUCCESS` or `FAILURE`. Invalid list type or length returns `("INVALID_LIST", None, None)`; any invalid element returns `("INVALID_ITEM", None, None)`. Success returns `("OK", success_count, failure_count)`. Validate all input before counting; no real inference, API, credentials, logging of private prompts or network operations are permitted.

**Your tasks:** define the state, input/output contracts, requirements and test cases; specify a prefix invariant and variant. Explain why attempts and completed jobs cannot be counted interchangeably in a system with retries. Design an index-based solution and trace a synthetic mixed sequence. If you implement it, use explicit local validation and verify empty, all-success, all-failure, mixed and invalid inputs. Provide your own expected results first.

**Hints:** (1) Treat the supplied strings as completed outcomes, not requests to a model. (2) Both counters should be tied to the processed prefix. (3) When the guard is false, the prefix must contain all outcomes.

**Acceptance:** the state relationship matches the specification, the loop terminates, malformed inputs do not produce a successful count, and no external service is invoked. Deliver a small design note, pseudocode, trace, optional executable implementation with actual evidence, and a brief statement of limitations. This is preparation for later project work, not a new required project-tree entry.

## 12. Knowledge assessment and mastery verification

### 12.1 Conceptual questions (closed notes first)

1. Define a loop invariant without saying that a particular variable never changes.
2. At which program points must the guided prefix-sum invariant hold? Why can it be temporarily false inside a body?
3. Explain the meaning of `items[:k]`, `k`, `n` and `total`.
4. Why is the index bound part of the invariant rather than relying on the sum equality alone?
5. Why is `k < n` not the desired loop invariant?
6. Explain initialization for an empty list.
7. Explain preservation for an arbitrary valid boundary using an old and a new index.
8. Derive `k == n` from a false guard and the index bound.
9. Why does a decreasing nonnegative integer establish termination here?
10. Can a partially correct loop fail to terminate? Give a paper-only example.
11. Why is the running total not a valid progress measure for signed input?
12. Why can a successful test suite fail to establish a proof, and why can a proof fail to establish that a particular program is implemented correctly?
13. What is the difference between a valid zero result and an invalid input result?
14. Why are diagnostic prefix recomputations not part of the reference calculator?
15. Why is an assertion not a sufficient runtime validation mechanism?

### 12.2 Applied assessment (independent)

Without reviewing the completed guided code, design a local bounded aggregation that counts nonzero measurements and sums their absolute values. Preserve the guided list domain, with success output `("OK", nonzero_count, absolute_sum)` and invalid output `(error_status, None, None)`, using the same validation precedence. Empty lists must succeed. The magnitude of a negative integer is its nonnegative absolute value; for this task you may use basic arithmetic or Python's `abs` after understanding it. Define the two prefix relationships, the index bounds and a variant. Write at least eight independent cases, including empty, zero-only, signed, repeated, maximum-length, out-of-range, Boolean and malformed collection. Trace three items and justify each state update. Implement and execute locally. Include a deliberate finite defect and demonstrate detection and correction with unchanged tests. No complete solution is supplied.

### 12.3 Mastery rubric

Use this rubric as a study gate, not a claim that you have passed. Score each criterion only from evidence you actually produced.

| Criterion | Points | Full-credit evidence |
|---|---:|---|
| Conceptual understanding | 15 | Accurate definitions and distinctions, including boundary meaning |
| Specification and independent expected cases | 15 | Clear domain, outcomes and tests written before code |
| Invariant design | 20 | Complete prefix relationships, index bounds, fixed-input assumption |
| Correctness reasoning | 20 | Initialization, arbitrary preservation, exit and termination justified |
| Implementation and testing | 15 | Runnable code, full output comparison, negative and boundary evidence |
| Debugging and regression | 10 | Defect reproduced, earliest obligation identified, unchanged tests rerun |
| Independent technical defense | 5 | Explain and modify code without AI-generated assistance |
| Total | 100 | |

Suggested readiness: at least 80 points and all critical requirements satisfied: correct mandatory traces, sound four-obligation reasoning, valid rejection behavior, termination justification, independent variation and actual test evidence. A high aggregate score cannot compensate for a missing termination argument or invalid-input handling. If a criterion is not verified, mark it incomplete. Revisit the relevant section and attempt a new input rather than memorizing the existing example. This lesson's gate does not replace the module's eventual approved completion gate.

### 12.4 Independent defense and AI-assisted learning boundary

Explain the invariant aloud using a new three-item list. Modify the rule from summing all values to counting a selected subset without consulting an AI-generated solution. Identify an intentionally defective guard, predict its effects and repair it. If using an assistant after the independent attempt, ask it to review your reasoning rather than replace your expected outputs. Do not accept a claimed test result without executing or inspecting genuine evidence. Record what you wrote yourself, what assistance was used, what you verified, and any remaining uncertainty.

## 13. Summary and downstream learning handoff

A loop invariant describes the relationship between current computational state and the part of the problem already solved. For the guided prefix-sum algorithm it combines the unchanged input, `0 <= k <= n`, and `total == sum(items[:k])`. Initialization establishes the relationship for the empty prefix; preservation extends it by one item; the false guard and bounds imply the complete input has been processed. The nonnegative integer `n - k` strictly decreases on every executed iteration, establishing termination in the local model. Partial correctness and termination together justify total correctness under the stated assumptions. Tests verify the implementation, while the reasoning explains why the design is correct.

Before proceeding, ensure you can reproduce the two mandatory traces, explain the proof for an arbitrary iteration and independently adapt the invariant to a changed rule. Record actual results, discrepancies, corrections and open questions. The next scheduled learning topic is [Debugging by tracing and checking assumptions](11-debugging-by-tracing-and-checking-assumptions.md). Its detailed material is intentionally deferred. The project-tree filenames and study sequence remain unchanged.
