# Module 05 — Practice Questions

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `05-Problem-Solving-Collections-and-Algorithmic-Habits/`  
**Location:** Module root  
**Purpose:** Progressive independent practice, diagnosis and preparation for the evidence-based module completion gate.

## 1. How to use this question bank

The source exit outcome is **Process collections, select data structures and estimate growth.** These exercises build that ability through explanations, exact program predictions, mathematical models, implementation and defect recovery. They complement, not replace, the ten lesson exercises, the official [project brief](Projects/01-group-and-deduplicate-order-records.md), the [project guide](Projects/README.md), or the independent [completion gate](completion-gate.md). Read the [module README](README.md) and follow the [module roadmap](roadmap-Problem-Solving-Collections-and-Algorithmic-Habits.md) in its original subcategory order. Prerequisites: M02–04 collections, loops and functions, with earlier program-design and computer literacy as needed. Each topic set assumes its owning lesson has been studied.

Work in a disposable local Python 3.12 workspace with synthetic data and the standard library. No GPU, external API, production data, database or network is required. Record your actual interpreter/version/OS. Do not run Python with `-O` or `-OO` when using assertion checks. Do not raise the recursion limit, run intentionally expensive regexes or allocate large Cartesian products. The larger workloads mentioned are paper calculations only. All coding exercises assume ordinary built-in local objects, no concurrent mutation and bounded inputs; do not interpret this as hostile-object hardening.

**Progression:** beginner (conceptual terms and simple predictions) → intermediate (trace, math, counterexample, debugging) → advanced within foundational scope (independent implementation, integration and defense). Each set includes four conceptual questions, two traces, one review/design challenge and one coding task. Complete the first attempt of each independently: no AI or solution references. For explanations and traces, no interpreter before saving your prediction. For implementation, write the contract and expected outcomes first; official documentation is allowed for syntax after planning. Record assistance and any subsequent correction. If you saw a solution, do a fresh variant. Use hints only after a genuine attempt. The separate review report contains reviewer-only criteria and trace answers; do not read those before attempting the questions. No complete implementation answers are supplied here.

### Common practical-exercise procedure (applies to every coding task)

1. Write inputs, outputs, rejection policy and ownership contract; break the problem into validation, computation and result construction as applicable. Draw pseudocode or a flowchart before implementation. For each task, identify the relevant constructs from the linked lesson and explain why they fit.
2. Derive expected values independently for all listed examples (the published examples are contract checks, not a substitute for a hand-derived oracle). Trace one normal and one boundary case, writing state changes. Implement the smallest solution, then an alternative where requested. Keep code in a scratch workspace, not in new mandatory curriculum-tree files.
3. Run the listed normal, empty/boundary and invalid fixtures; add at least two fresh discriminating cases. For functions that accept mutable inputs, snapshot before success and rejection, compare exact values/types, original container identities and relevant order, and check that result mutation and repeated calls cannot affect inputs or other results. Verify the exact result type, order and multiplicity, and no unintended printing. For invalid inputs, verify ValueError specifically, not a swallowed unrelated exception. Preserve test expectations when fixing defects.
4. Show at least one regression test fails against a plausible defective specimen and passes after restoration. Do not deliberately execute unbounded or unsafe snippets. Record measured logical work and state all assumptions behind time/space reasoning. Timing is optional and cannot prove asymptotic bounds.
5. Submit the original plan/predictions, code, tests, observed outputs, before/after defect evidence, complexity explanation, and a fresh no-AI variation. Explain any wrong prediction and its cause. Acceptance means meeting the task contract, all required tests and independent defense; a correct-looking output or completing this bank alone does not certify mastery.

### Navigation and recommended sequence

| Set | Lesson and ownership | Practice focus |
|---|---|---|
| T01 | [Search, count, filter, map and aggregate](SC01-Collection-Processing-Grouping-and-Deduplication/01-search-count-filter-map-and-aggregate.md) | Occurrence semantics and sentinel |
| T02 | [Grouping, deduplication and sorting](SC01-Collection-Processing-Grouping-and-Deduplication/02-grouping-deduplication-and-sorting.md) | Identity, grouping and conflicts |
| T03 | [Big-O time and space complexity](SC02-Complexity-Data-Structure-Selection-and-Recursion/03-big-o-time-and-space-complexity.md) | Growth models and work counts |
| T04 | [Choosing lists, dictionaries, sets, stacks and queues](SC02-Complexity-Data-Structure-Selection-and-Recursion/04-choosing-lists-dictionaries-sets-stacks-and-queues.md) | Representation and endpoints |
| T05 | [Recursion basics](SC02-Complexity-Data-Structure-Selection-and-Recursion/06-recursion-basics.md) | Termination and state |
| T06 | [Comprehensions and readable code](SC03-Comprehensions-Sorting-and-Readability/05-comprehensions-and-readable-code.md) | Readable selection and projection |
| T07 | [Sorting stability, key functions and multiple keys](SC03-Comprehensions-Sorting-and-Readability/08-sorting-stability-key-functions-and-multiple-keys.md) | Stable order and tie policy |
| T08 | [Nested comprehensions and when to prefer loops](SC03-Comprehensions-Sorting-and-Readability/09-nested-comprehensions-and-when-to-prefer-loops.md) | Shape, traversal and budgets |
| T09 | [Common collection bugs and readability review](SC03-Comprehensions-Sorting-and-Readability/10-common-collection-bugs-and-readability-review.md) | Regression, ownership and correctness |
| T10 | [Basic parsing and regular expressions](SC04-Parsing-and-Regular-Expressions/07-basic-parsing-and-regular-expressions.md) | Text grammar, conversion and safety |

## 2. Topic-specific question sets

### T01 — Search, count, filter, map and aggregate

**Owning lesson:** [01-search-count-filter-map-and-aggregate.md](SC01-Collection-Processing-Grouping-and-Deduplication/01-search-count-filter-map-and-aggregate.md). **Prerequisites:** common prerequisites in §1 and this lesson.

#### T01.A — Mechanism and terminology (beginner)

**T01.A1:** Define the five operations, stating whether each returns a scalar, a position, a collection or a summary. Can search return more than one kind of result?

**T01.A2:** Why is `if first_index:` incorrect when index zero is a legitimate match? Give a counterexample.

**T01.A3:** Distinguish counting matches, counting distinct values and summing values. When does replacing a list by a set change the answer?

**T01.A4:** What should an empty input return for count, sum, first-match search and maximum? Explain why a single universal default is wrong.

#### T01.B — Code reading and prediction (beginner → intermediate)

For each snippet, write the exact printed lines before running, explain intermediate state and any exception, then record actual output.

**T01.B1**

```python
values = [3, 0, -2, 3, 4]
print(values.index(3), values.count(3))
print([x * 2 for x in values if x >= 0])
print(sum(x for x in values if x >= 0))
```

**T01.B2**

```python
first = None
for i, x in enumerate([0, 2, 2]):
    if x == 2 and first is None:
        first = i
print(first)
print(sum([]), any([]), all([]))
```

#### T01.C — Design, mathematical reasoning or code review (intermediate)

Review `result = list(set(x for x in values if x >= 0))`. The requirement is a filtered copy preserving order and multiplicity. Construct a smallest repeated-value counterexample, specify a repair and a regression test.

#### T01.D — Multi-operation summary (independent coding; intermediate)

**Objective:** Apply the owning lesson to a new bounded contract.

Implement `scan_summary(values, target)` returning `(first_index_or_None, match_count, doubled_nonnegative_values, sum_of_doubled_values)`. `values` must be a plain list of at most 100 plain integers in [-100,100]; target a plain int in same range; reject every malformed input with ValueError (including bool). Keep input unchanged, preserve duplicates/order, return a fresh list, no printing. Implement first with explicit loops, then compare with built-ins.

**Fixtures:** Treat each row as positional arguments, not a string to evaluate. Construct the inputs directly in Python. Use the shared practical procedure in §1.

| Positional arguments (Python tuple) | Expected return / failure |
|---|---|
| `([2, -1, 0, 2], 2)` | `(0, 2, [4, 0, 4], 8)` |
| `([], 2)` | `(None, 0, [], 0)` |
| `([-2, -1], 0)` | `(None, 0, [], 0)` |
| `([0, 0], 0)` | `(0, 2, [0, 0], 0)` |
| `([True], 1)` | raises `ValueError` |
| `([1], True)` | raises `ValueError` |
| `([101], 1)` | raises `ValueError` |
| `([0] * 101, 0)` | raises `ValueError` |

**Graduated hints (after first attempt):** Separate input validation from computation. Initialize an absent-index sentinel and a total; trace the update for each occurrence. Think about a match at zero and a zero in the output. If still blocked, return to the owning lesson and redo its smallest guided trace before resuming.

**Cost and evidence question:** Explain the time and space bounds in terms of the variables relevant to this task; show a normal/boundary/negative test, a regression specimen and input preservation where applicable.

**Fresh variation:** Change the selection rule to strictly positive and the transform to square; document a fresh expected output and test it without AI.

**Acceptance:** All listed cases and your new tests must pass under the exact contract. Submit the artifacts in §1, including the initial failed prediction or explicitly state none, and independently defend both baseline and changed rule.

### T02 — Grouping, deduplication and sorting

**Owning lesson:** [02-grouping-deduplication-and-sorting.md](SC01-Collection-Processing-Grouping-and-Deduplication/02-grouping-deduplication-and-sorting.md). **Prerequisites:** common prerequisites in §1 and this lesson.

#### T02.A — Mechanism and terminology (beginner)

**T02.A1:** Define grouping key, global record identity and payload. Why can group identity differ from record identity?

**T02.A2:** Compare first-wins, last-wins and reject-conflict policies. What is required to accept real updates safely?

**T02.A3:** Why cannot a set of seen IDs alone distinguish exact retransmission from conflict?

**T02.A4:** Explain why validating a record only after its inclusion filter may hide bad data. Give a cancelled-order example.

#### T02.B — Code reading and prediction (beginner → intermediate)

For each snippet, write the exact printed lines before running, explain intermediate state and any exception, then record actual output.

**T02.B1**

```python
rows = [("B", 2), ("A", 5), ("B", 2), ("A", 0)]
groups = {}
for customer, amount in rows:
    groups[customer] = groups.get(customer, 0) + amount
print(list(groups.items()))
print(sorted(groups.items()))
```

**T02.B2**

```python
pairs = [("X", 10), ("Y", 10), ("X", 20)]
print(dict(pairs))
print(len(set(pairs)))
```

#### T02.C — Design, mathematical reasoning or code review (intermediate)

A report uses amount as the deduplication key. Design one valid pair it incorrectly loses and one repeated-ID pair it incorrectly accepts. Explain the business impact and specify a payload-aware fix.

#### T02.D — Group unique inventory items (independent coding; intermediate)

**Objective:** Apply the owning lesson to a new bounded contract.

Implement `group_items(rows)` on a plain list (max 100) of exact three-element tuples `(item_id, shelf, quantity)`. IDs and shelves are case-sensitive 1–8 ASCII alphanumeric strings; quantity is a plain int 0–100. Validate all occurrences; exact repeated identity+payload counts once; any repeated identity with different shelf or quantity raises ValueError. Return a fresh list of `(shelf, total_quantity)` sorted by shelf, including zero-total shelves with at least one unique item. Reject malformed rows and preserve input.

**Fixtures:** Treat each row as positional arguments, not a string to evaluate. Construct the inputs directly in Python. Use the shared practical procedure in §1.

| Positional arguments (Python tuple) | Expected return / failure |
|---|---|
| `([('I1', 'B', 2), ('I2', 'A', 0), ('I1', 'B', 2), ('I3', 'B', 2)],)` | `[('A', 0), ('B', 4)]` |
| `([],)` | `[]` |
| `([('I1', 'A', 0)],)` | `[('A', 0)]` |
| `([('I1', 'A', 1), ('I1', 'A', 2)],)` | raises `ValueError` |
| `([('I1', 'A', 1), ('I1', 'B', 1)],)` | raises `ValueError` |
| `([('I1', 'A', True)],)` | raises `ValueError` |
| `([('é', 'A', 1)],)` | raises `ValueError` |
| `([('I1', 'A', 1)] * 101,)` | raises `ValueError` |

**Graduated hints (after first attempt):** Design a table of identity → payload and a separate table of shelf → total. Compare payload before treating a repeat as safe. Sorting belongs at the output boundary. If still blocked, return to the owning lesson and redo its smallest guided trace before resuming.

**Cost and evidence question:** Explain the time and space bounds in terms of the variables relevant to this task; show a normal/boundary/negative test, a regression specimen and input preservation where applicable.

**Fresh variation:** Return per-shelf counts as well as quantities in a new function; keep old contract tests unchanged.

**Acceptance:** All listed cases and your new tests must pass under the exact contract. Submit the artifacts in §1, including the initial failed prediction or explicitly state none, and independently defend both baseline and changed rule.

### T03 — Big-O time and space complexity

**Owning lesson:** [03-big-o-time-and-space-complexity.md](SC02-Complexity-Data-Structure-Selection-and-Recursion/03-big-o-time-and-space-complexity.md). **Prerequisites:** common prerequisites in §1 and this lesson.

#### T03.A — Mechanism and terminology (beginner)

**T03.A1:** Define input size, basic work unit, O, Ω and Θ. Why is Big-O not synonymous with worst case?

**T03.A2:** Differentiate best, worst, average, expected and amortized costs with a list append or dictionary lookup example.

**T03.A3:** Compare O(n), O(n log n), O(n²) and O(2ⁿ) growth as n doubles. Do not interpret the ratio as elapsed time.

**T03.A4:** Distinguish auxiliary and output space. Why can filtering to a list use O(k) output space but summing a generator avoid that materialization?

#### T03.B — Code reading and prediction (beginner → intermediate)

For each snippet, write the exact printed lines before running, explain intermediate state and any exception, then record actual output.

**T03.B1**

```python
for n in (4, 8):
    work = 0
    for i in range(n):
        for j in range(i):
            work += 1
    print(n, work)
```

**T03.B2**

```python
for n in (0, 1, 8, 9):
    x = n
    count = 0
    while x > 1:
        x //= 2
        count += 1
    print(n, count)
```

#### T03.C — Design, mathematical reasoning or code review (intermediate)

A teammate times one input size and claims a dictionary implementation is 100× faster for every n. Design an evidence plan using sizes 0, 1, 10, 20, 40 and two input distributions. Define work units and explain why one timing is insufficient.

#### T03.D — Count visits and unordered pairs (independent coding; intermediate)

**Objective:** Apply the owning lesson to a new bounded contract.

Implement `pair_work(n)` for plain int n in 0–100; return `(outer_visits, pair_visits)` counting each outer iteration once and each pair of distinct positions i < j once, using actual loop counters (not closed-form return). Invalid input raises ValueError; no printing. Derive a formula separately and compare measured counters.

**Fixtures:** Treat each row as positional arguments, not a string to evaluate. Construct the inputs directly in Python. Use the shared practical procedure in §1.

| Positional arguments (Python tuple) | Expected return / failure |
|---|---|
| `(0,)` | `(0, 0)` |
| `(1,)` | `(1, 0)` |
| `(4,)` | `(4, 6)` |
| `(8,)` | `(8, 28)` |
| `(100,)` | `(100, 4950)` |
| `(-1,)` | raises `ValueError` |
| `(101,)` | raises `ValueError` |
| `(True,)` | raises `ValueError` |

**Graduated hints (after first attempt):** Sketch a triangular grid. For each outer index list eligible later positions. Derive a finite arithmetic series before measuring. If still blocked, return to the owning lesson and redo its smallest guided trace before resuming.

**Cost and evidence question:** Explain the time and space bounds in terms of the variables relevant to this task; show a normal/boundary/negative test, a regression specimen and input preservation where applicable.

**Fresh variation:** Count all ordered pairs of different positions, derive the new formula and verify n=4 and 8.

**Acceptance:** All listed cases and your new tests must pass under the exact contract. Submit the artifacts in §1, including the initial failed prediction or explicitly state none, and independently defend both baseline and changed rule.

### T04 — Choosing lists, dictionaries, sets, stacks and queues

**Owning lesson:** [04-choosing-lists-dictionaries-sets-stacks-and-queues.md](SC02-Complexity-Data-Structure-Selection-and-Recursion/04-choosing-lists-dictionaries-sets-stacks-and-queues.md). **Prerequisites:** common prerequisites in §1 and this lesson.

#### T04.A — Mechanism and terminology (beginner)

**T04.A1:** Choose a structure for ordered duplicate-bearing items, identity-to-record lookup, membership-only checks, undo and FIFO. Explain each requirement.

**T04.A2:** Define LIFO and FIFO. Which endpoints should be used, and what happens when a collection is empty?

**T04.A3:** Why is hashability important? Contrast expected lookup cost with worst-case collisions.

**T04.A4:** What happens when appending to a full bounded deque with maxlen? Why is a deliberate admission policy necessary for jobs?

#### T04.B — Code reading and prediction (beginner → intermediate)

For each snippet, write the exact printed lines before running, explain intermediate state and any exception, then record actual output.

**T04.B1**

```python
from collections import deque
q = deque(["A", "B", "A"])
q.append("C")
print(q.popleft(), q.pop(), list(q))
```

**T04.B2**

```python
from collections import deque
q = deque([1, 2], maxlen=2)
q.append(3)
print(list(q))
s = [1, 2]
s.append(3)
print(s.pop(), s)
```

#### T04.C — Design, mathematical reasoning or code review (intermediate)

A queue repeatedly uses `pop(0)` on a list of 50 distinct tasks. Calculate modeled reference shifts to drain it. Propose a better endpoint operation and explain why no delivery or persistence guarantee follows.

#### T04.D — Drain tasks with explicit policy (independent coding; intermediate)

**Objective:** Apply the owning lesson to a new bounded contract.

Implement `drain(tasks, mode)` where tasks is a plain list of at most 100 strings, each 1–8 ASCII alphanumeric, and mode is exactly FIFO or LIFO as a plain string. Reject malformed inputs with ValueError. FIFO uses deque; LIFO use a list stack in the learner implementation. Return a new list in removal order, including duplicates; preserve original input, no silent discard, no output side effects.

**Fixtures:** Treat each row as positional arguments, not a string to evaluate. Construct the inputs directly in Python. Use the shared practical procedure in §1.

| Positional arguments (Python tuple) | Expected return / failure |
|---|---|
| `(['A', 'B', 'A', 'C'], 'FIFO')` | `['A', 'B', 'A', 'C']` |
| `(['A', 'B', 'A', 'C'], 'LIFO')` | `['C', 'A', 'B', 'A']` |
| `([], 'FIFO')` | `[]` |
| `(['A'], 'LIFO')` | `['A']` |
| `([''], 'FIFO')` | raises `ValueError` |
| `(['A'], 'fifo')` | raises `ValueError` |
| `(['A'] * 101, 'LIFO')` | raises `ValueError` |

**Graduated hints (after first attempt):** Copy into a pending structure. Decide which endpoint removes according to mode. State invariant relating pending and emitted occurrences. Prevalidate mode and all tasks. If still blocked, return to the owning lesson and redo its smallest guided trace before resuming.

**Cost and evidence question:** Explain the time and space bounds in terms of the variables relevant to this task; show a normal/boundary/negative test, a regression specimen and input preservation where applicable.

**Fresh variation:** Add a bounded admission operation that explicitly rejects overflow without evicting pending tasks. Specify separate contract and tests first.

**Acceptance:** All listed cases and your new tests must pass under the exact contract. Submit the artifacts in §1, including the initial failed prediction or explicitly state none, and independently defend both baseline and changed rule.

### T05 — Recursion basics

**Owning lesson:** [06-recursion-basics.md](SC02-Complexity-Data-Structure-Selection-and-Recursion/06-recursion-basics.md). **Prerequisites:** common prerequisites in §1 and this lesson.

#### T05.A — Mechanism and terminology (beginner)

**T05.A1:** Define base case, recursive case, progress measure and result combination. Which four aspects must be established before trusting recursion?

**T05.A2:** Trace factorial(0) and factorial(3). Why is factorial(0)=1 not 0?

**T05.A3:** Compare recursive versus iterative accumulation under bounded scalar assumptions. Why does tail-style recursion still need care in CPython?

**T05.A4:** Why does recursing on slices sometimes require quadratic cumulative copying and peak storage? What does passing an index change?

#### T05.B — Code reading and prediction (beginner → intermediate)

For each snippet, write the exact printed lines before running, explain intermediate state and any exception, then record actual output.

**T05.B1**

```python
def f(n):
    if n == 0:
        return 1
    return n * f(n-1)
print(f(0), f(4))
```

**T05.B2**

```python
def count(node):
    if isinstance(node, str):
        return 1
    total = 0
    for child in node:
        total += count(child)
    return total
print(count(("", ("a", "a"), ())))
```

#### T05.C — Design, mathematical reasoning or code review (intermediate)

Review `def f(n): return 0 if n==0 else f(n+1)`. Explain why n=1 never approaches the base case, why increasing the recursion limit is not a repair, and how to design a bounded negative-input test without running the faulty function.

#### T05.D — Sum bounded multiples recursively (independent coding; intermediate)

**Objective:** Apply the owning lesson to a new bounded contract.

Implement `sum_multiples(n, d)` to return sum of positive integers <= n divisible by d. n is plain int 0–100; d is plain int 1–10. Reject other inputs with ValueError before recursion. Implement a recursive helper and a separate iterative equivalent with same public contract; no global state, no recursion-limit changes.

**Fixtures:** Treat each row as positional arguments, not a string to evaluate. Construct the inputs directly in Python. Use the shared practical procedure in §1.

| Positional arguments (Python tuple) | Expected return / failure |
|---|---|
| `(0, 3)` | `0` |
| `(10, 3)` | `18` |
| `(12, 4)` | `24` |
| `(3, 5)` | `0` |
| `(100, 1)` | `5050` |
| `(-1, 2)` | raises `ValueError` |
| `(1, 0)` | raises `ValueError` |
| `(True, 2)` | raises `ValueError` |
| `(100, 11)` | raises `ValueError` |

**Graduated hints (after first attempt):** Write base result for n=0, then reason about the contribution of n and the smaller interval. Draw three frames; use independent arithmetic progression as oracle. If still blocked, return to the owning lesson and redo its smallest guided trace before resuming.

**Cost and evidence question:** Explain the time and space bounds in terms of the variables relevant to this task; show a normal/boundary/negative test, a regression specimen and input preservation where applicable.

**Fresh variation:** Use a different property (e.g. odd numbers ending before n) with separately defined bounds, independent formula and loop.

**Acceptance:** All listed cases and your new tests must pass under the exact contract. Submit the artifacts in §1, including the initial failed prediction or explicitly state none, and independently defend both baseline and changed rule.

### T06 — Comprehensions and readable code

**Owning lesson:** [05-comprehensions-and-readable-code.md](SC03-Comprehensions-Sorting-and-Readability/05-comprehensions-and-readable-code.md). **Prerequisites:** common prerequisites in §1 and this lesson.

#### T06.A — Mechanism and terminology (beginner)

**T06.A1:** Explain the evaluation order of `[expression for item in iterable if predicate]`. When does expression execute?

**T06.A2:** Compare list, set, dict comprehensions and generator expressions in materialization, duplicates and ordering.

**T06.A3:** Distinguish a trailing comprehension filter and a conditional expression in the output position.

**T06.A4:** Why should validation and side effects generally not be hidden in a comprehension? What happens to the loop variable outside?

#### T06.B — Code reading and prediction (beginner → intermediate)

For each snippet, write the exact printed lines before running, explain intermediate state and any exception, then record actual output.

**T06.B1**

```python
x = 99
values = [-1, 0, 2, 2]
print([x * x for x in values if x > 0])
print([x if x > 0 else 0 for x in values])
print(x)
```

**T06.B2**

```python
pairs = [("A", 1), ("A", 2), ("B", 0)]
print({k: v for k, v in pairs})
g = (x * 2 for x in [1, 2])
print(list(g), list(g))
```

#### T06.C — Design, mathematical reasoning or code review (intermediate)

A developer writes `[events.append(x) for x in batch if valid(x)]` solely to mutate events. Explain the returned list, side effects, validation implications and how to review a clearer loop.

#### T06.D — Readable score projection (independent coding; intermediate)

**Objective:** Apply the owning lesson to a new bounded contract.

Implement `project_scores(scores, minimum)` where scores is a plain list of at most 100 plain integer percentages 0–100 and minimum is plain int 0–100. Validate every score before selecting; return a new list of selected scores converted to integer basis points (percentage × 100), keeping equality to threshold, order and duplicates. Reject invalid data with ValueError. Write a loop version and a comprehension version.

**Fixtures:** Treat each row as positional arguments, not a string to evaluate. Construct the inputs directly in Python. Use the shared practical procedure in §1.

| Positional arguments (Python tuple) | Expected return / failure |
|---|---|
| `([0, 80, 80, 100], 80)` | `[8000, 8000, 10000]` |
| `([], 0)` | `[]` |
| `([0], 0)` | `[0]` |
| `([1, 2], 3)` | `[]` |
| `([-1, 80], 80)` | raises `ValueError` |
| `([True], 0)` | raises `ValueError` |
| `([1], 101)` | raises `ValueError` |
| `([1] * 101, 1)` | raises `ValueError` |

**Graduated hints (after first attempt):** Choose validation as a separate pass, then map only selected values. Test equality at threshold and invalid value below threshold. If still blocked, return to the owning lesson and redo its smallest guided trace before resuming.

**Cost and evidence question:** Explain the time and space bounds in terms of the variables relevant to this task; show a normal/boundary/negative test, a regression specimen and input preservation where applicable.

**Fresh variation:** Return a dictionary of position → basis points instead of a list; explain why position is a safe unique key for one batch.

**Acceptance:** All listed cases and your new tests must pass under the exact contract. Submit the artifacts in §1, including the initial failed prediction or explicitly state none, and independently defend both baseline and changed rule.

### T07 — Sorting stability, key functions and multiple keys

**Owning lesson:** [08-sorting-stability-key-functions-and-multiple-keys.md](SC03-Comprehensions-Sorting-and-Readability/08-sorting-stability-key-functions-and-multiple-keys.md). **Prerequisites:** common prerequisites in §1 and this lesson.

#### T07.A — Mechanism and terminology (beginner)

**T07.A1:** Differentiate `sorted` and `list.sort`, including return value and mutation.

**T07.A2:** Define stability. Does a stable sort guarantee identical output for any permutation of tied records?

**T07.A3:** Explain tuple lexicographic comparison and how to implement mixed directions for bounded numeric keys.

**T07.A4:** For stable multi-pass sorting, why must least significant key be sorted first? Explain key extraction cost vs comparison cost.

#### T07.B — Code reading and prediction (beginner → intermediate)

For each snippet, write the exact printed lines before running, explain intermediate state and any exception, then record actual output.

**T07.B1**

```python
rows = [("A", 9), ("B", 7), ("C", 9), ("D", 7)]
print([r[0] for r in sorted(rows, key=lambda r:r[1], reverse=True)])
print([r[0] for r in reversed(sorted(rows, key=lambda r:r[1]))])
```

**T07.B2**

```python
rows = [("B", 2), ("A", 1), ("A", 3), ("B", 1)]
print(sorted(rows, key=lambda r:(r[0], -r[1])))
a = sorted(rows, key=lambda r:r[1], reverse=True)
print(sorted(a, key=lambda r:r[0]))
```

#### T07.C — Design, mathematical reasoning or code review (intermediate)

An evaluation report orders by score only, and two equal-score records arrive in a different order each run. Propose a deterministic policy and a test using all permutations of three records; explain why `set` iteration is not an ordering contract.

#### T07.D — Deterministic synthetic model ranking (independent coding; intermediate)

**Objective:** Apply the owning lesson to a new bounded contract.

Implement `rank_scores(rows)` for a plain list of max 100 exact tuples `(model_id, score, latency_ms)`: ID 1–8 ASCII alphanumeric, case-sensitive and unique, score plain int 0–100, latency plain int 0–1000. Reject invalid data or repeated IDs with ValueError. Return model IDs ordered score descending, latency ascending, ID ascending; preserve input and return a fresh list. Compare tuple-key and stable three-pass implementations.

**Fixtures:** Treat each row as positional arguments, not a string to evaluate. Construct the inputs directly in Python. Use the shared practical procedure in §1.

| Positional arguments (Python tuple) | Expected return / failure |
|---|---|
| `([('B', 90, 10), ('A', 90, 10), ('C', 90, 0), ('D', 80, 0)],)` | `['C', 'A', 'B', 'D']` |
| `([],)` | `[]` |
| `([('A', 0, 0)],)` | `['A']` |
| `([('A', 1, 0), ('A', 1, 0)],)` | raises `ValueError` |
| `([('A', True, 0)],)` | raises `ValueError` |
| `([('A', 10, -1)],)` | raises `ValueError` |
| `([('A', 101, 0)],)` | raises `ValueError` |

**Graduated hints (after first attempt):** Make a priority table. Equal scores use latency; equal score and latency use ID. In stable passes start from lowest priority. If still blocked, return to the owning lesson and redo its smallest guided trace before resuming.

**Cost and evidence question:** Explain the time and space bounds in terms of the variables relevant to this task; show a normal/boundary/negative test, a regression specimen and input preservation where applicable.

**Fresh variation:** Change priority to latency ascending first, score descending second; derive expected order for a new equal-key fixture.

**Acceptance:** All listed cases and your new tests must pass under the exact contract. Submit the artifacts in §1, including the initial failed prediction or explicitly state none, and independently defend both baseline and changed rule.

### T08 — Nested comprehensions and when to prefer loops

**Owning lesson:** [09-nested-comprehensions-and-when-to-prefer-loops.md](SC03-Comprehensions-Sorting-and-Readability/09-nested-comprehensions-and-when-to-prefer-loops.md). **Prerequisites:** common prerequisites in §1 and this lesson.

#### T08.A — Mechanism and terminology (beginner)

**T08.A1:** Translate two comprehension for clauses into nested loops. When is inner iterable evaluated?

**T08.A2:** Distinguish flattening one level from preserving rows. What does an empty row contribute to each?

**T08.A3:** Define R outer rows, N total inner occurrences and K retained. Derive traversal and output storage bounds; why not automatically quadratic?

**T08.A4:** When is a Cartesian product different from traversing existing ragged rows? What can go wrong if inner domain is a one-shot generator?

#### T08.B — Code reading and prediction (beginner → intermediate)

For each snippet, write the exact printed lines before running, explain intermediate state and any exception, then record actual output.

**T08.B1**

```python
rows = [[1, 2], [], [3, 1]]
print([x for row in rows for x in row if x > 1])
print([[x for x in row if x > 1] for row in rows])
```

**T08.B2**

```python
inner = iter([1, 2])
print([(a,b) for a in ["X","Y"] for b in inner])
print([(a,b) for a in ["X","Y"] for b in [1,2]])
```

#### T08.C — Design, mathematical reasoning or code review (intermediate)

A request proposes materializing every pair for 500 users and 2,000 items. Compute cardinality on paper; propose a budget check and a lazy consumer when only a count is needed. Do not run the large workload.

#### T08.D — Validate and flatten ragged batches (independent coding; intermediate)

**Objective:** Apply the owning lesson to a new bounded contract.

Implement `flatten_valid(rows, minimum)` for a plain list of at most 20 plain lists, total at most 100 occurrences, each a plain integer -100..100; minimum same domain. Return flat new list of values >= minimum in encounter order. Reject every malformed row or value with ValueError, even values that would be excluded. Preserve input; compare an explicit-loop version and a post-validation comprehension.

**Fixtures:** Treat each row as positional arguments, not a string to evaluate. Construct the inputs directly in Python. Use the shared practical procedure in §1.

| Positional arguments (Python tuple) | Expected return / failure |
|---|---|
| `([[1, 0], [], [3, 1]], 1)` | `[1, 3, 1]` |
| `([], 0)` | `[]` |
| `([[], []], 0)` | `[]` |
| `([[0, 0]], 0)` | `[0, 0]` |
| `([[1], [-101]], 0)` | raises `ValueError` |
| `([[True]], 0)` | raises `ValueError` |
| `([[1], None], 0)` | raises `ValueError` |
| `([[0] * 101], 0)` | raises `ValueError` |
| `([[]] * 21, 0)` | raises `ValueError` |

**Graduated hints (after first attempt):** First sum row sizes with a running budget and validate type before iterating; only then select and flatten. Trace empty rows, duplicate values, and a late invalid row. If still blocked, return to the owning lesson and redo its smallest guided trace before resuming.

**Cost and evidence question:** Explain the time and space bounds in terms of the variables relevant to this task; show a normal/boundary/negative test, a regression specimen and input preservation where applicable.

**Fresh variation:** Preserve row shape while applying selection; empty rows must be kept. Write a separate interface and oracle.

**Acceptance:** All listed cases and your new tests must pass under the exact contract. Submit the artifacts in §1, including the initial failed prediction or explicitly state none, and independently defend both baseline and changed rule.

### T09 — Common collection bugs and readability review

**Owning lesson:** [10-common-collection-bugs-and-readability-review.md](SC03-Comprehensions-Sorting-and-Readability/10-common-collection-bugs-and-readability-review.md). **Prerequisites:** common prerequisites in §1 and this lesson.

#### T09.A — Mechanism and terminology (beginner)

**T09.A1:** Explain alias, shallow copy and independent nested objects. When is shallow copy enough?

**T09.A2:** Compare `row.get("amount",0)` and checking key presence when missing amount is invalid. Why is bool not always a valid int field?

**T09.A3:** Why can mutating a list during iteration skip elements? Contrast dictionary size mutation and safe snapshot iteration.

**T09.A4:** Describe a code-review process for functional correctness, tests, complexity, naming and ownership. What is a discriminating regression test?

#### T09.B — Code reading and prediction (beginner → intermediate)

For each snippet, write the exact printed lines before running, explain intermediate state and any exception, then record actual output.

**T09.B1**

```python
values = [-2, -1, 0, -3, -4]
for x in values:
    if x < 0:
        values.remove(x)
print(values)
```

**T09.B2**

```python
a = [{"score": 1}]
b = a.copy()
b[0]["score"] = 2
b.append({"score": 3})
print(a, b)
```

#### T09.C — Design, mathematical reasoning or code review (intermediate)

Review `result = [r for r in rows if r.get("value")]` where missing is invalid and zero is meaningful; construct a failing fixture, identify aliasing risk, and propose tests for repeated calls and modifying the output.

#### T09.D — Repair unsafe record filtering (independent coding; intermediate)

**Objective:** Apply the owning lesson to a new bounded contract.

Implement `clean_records(rows)` for a plain list of max 100 plain dicts with exactly keys label and value (plain strings); label is 1–8 ASCII alphanumeric and value is plain int -100..100. Validate all before filtering; retain value >=0, preserving duplicates/order. Return fresh list and fresh dicts; modifying result must not change input. Invalid input raises ValueError. Start by reproducing an in-place deletion bug on synthetic integers, then implement safely.

**Fixtures:** Treat each row as positional arguments, not a string to evaluate. Construct the inputs directly in Python. Use the shared practical procedure in §1.

| Positional arguments (Python tuple) | Expected return / failure |
|---|---|
| `([{'label': 'A', 'value': 0}, {'label': 'B', 'value': -1}, {'label': 'A', 'value': 0}],)` | `[{'label': 'A', 'value': 0}, {'label': 'A', 'value': 0}]` |
| `([],)` | `[]` |
| `([{'label': 'A', 'value': -1}],)` | `[]` |
| `([{'label': 'A'}],)` | raises `ValueError` |
| `([{'label': 'A', 'value': True}],)` | raises `ValueError` |
| `([{'label': 'A', 'value': -1}, {'label': 'B', 'value': -101}],)` | raises `ValueError` |
| `([{'label': 'A', 'value': 1, 'extra': 0}],)` | raises `ValueError` |

**Graduated hints (after first attempt):** Record before/after snapshots. Validate required fields before accessing; preserve zero; copy accepted scalar fields into independent dictionaries. Test a late invalid record. If still blocked, return to the owning lesson and redo its smallest guided trace before resuming.

**Cost and evidence question:** Explain the time and space bounds in terms of the variables relevant to this task; show a normal/boundary/negative test, a regression specimen and input preservation where applicable.

**Fresh variation:** Add an explicit independent copy test for nested list data under a new schema; define ownership requirements before choosing copying strategy.

**Acceptance:** All listed cases and your new tests must pass under the exact contract. Submit the artifacts in §1, including the initial failed prediction or explicitly state none, and independently defend both baseline and changed rule.

### T10 — Basic parsing and regular expressions

**Owning lesson:** [07-basic-parsing-and-regular-expressions.md](SC04-Parsing-and-Regular-Expressions/07-basic-parsing-and-regular-expressions.md). **Prerequisites:** common prerequisites in §1 and this lesson.

#### T10.A — Mechanism and terminology (beginner)

**T10.A1:** Distinguish raw representation, syntactic parsing, type conversion, semantic validation and authorization.

**T10.A2:** Explain raw strings, character classes, quantifiers, anchors and capture groups. Why prefer fullmatch for strict identifiers?

**T10.A3:** Compare match, search, fullmatch, findall, finditer, split and sub. Which are appropriate for whole input validation and extraction?

**T10.A4:** Compare `[0-9]` and `\d` in Unicode str regex. Why are bounded input length and unambiguous fixed patterns useful?

#### T10.B — Code reading and prediction (beginner → intermediate)

For each snippet, write the exact printed lines before running, explain intermediate state and any exception, then record actual output.

**T10.B1**

```python
import re
p = r"ID-[0-9]{2}"
for text in ("ID-07", "ID-07x", "xID-07", "ID-০৭"):
    print(bool(re.match(p,text)), bool(re.search(p,text)), bool(re.fullmatch(p,text)))
```

**T10.B2**

```python
import re
text = "x=07; y=12"
print(re.findall(r"([a-z])=([0-9]+)", text))
print(re.sub(r"[0-9]+", "#", text))
print(re.split(r"[;,] *", "A; B,C"))
```

#### T10.C — Design, mathematical reasoning or code review (intermediate)

Review a validator `re.search(r"SKU-\d{3}", value)` for an ASCII-only complete SKU. Construct suffix, prefix, Unicode and final-newline counterexamples. Explain why arbitrary regex from user input is not appropriate, and do not execute an expensive ambiguous pattern.

#### T10.D — Parse a bounded run identifier (independent coding; intermediate)

**Objective:** Apply the owning lesson to a new bounded contract.

Implement `parse_tag(text)` for exact plain str length <=16, grammar RUN-CC-NNN with C uppercase ASCII letter, N ASCII digit, exactly two letters and three digits. Convert NNN to plain int, require 0–200 inclusive. Return `(two_letter_code, number)`; invalid syntax/type/range raises ValueError. Provide a regex implementation with captures and a second using ordinary string operations; no trimming/coercion.

**Fixtures:** Treat each row as positional arguments, not a string to evaluate. Construct the inputs directly in Python. Use the shared practical procedure in §1.

| Positional arguments (Python tuple) | Expected return / failure |
|---|---|
| `('RUN-AB-007',)` | `('AB', 7)` |
| `('RUN-ZZ-000',)` | `('ZZ', 0)` |
| `('RUN-AA-200',)` | `('AA', 200)` |
| `('RUN-AA-201',)` | raises `ValueError` |
| `('RUN-ab-007',)` | raises `ValueError` |
| `('RUN-AB-০০৭',)` | raises `ValueError` |
| `('RUN-AB-007\n',)` | raises `ValueError` |
| `('xRUN-AB-007',)` | raises `ValueError` |
| `(None,)` | raises `ValueError` |
| `('RUN-AB-007xxxxxxxxxxxxxxxxxxxx',)` | raises `ValueError` |

**Graduated hints (after first attempt):** List grammar pieces and test suffix/newline. Extract fields, then convert and check numeric range. Avoid isdigit alone for ASCII-only requirement. If still blocked, return to the owning lesson and redo its smallest guided trace before resuming.

**Cost and evidence question:** Explain the time and space bounds in terms of the variables relevant to this task; show a normal/boundary/negative test, a regression specimen and input preservation where applicable.

**Fresh variation:** Change grammar to JOB-C-NN with one uppercase ASCII letter and two digits, number <=50. Build a new oracle, compare string and regex implementations.

**Acceptance:** All listed cases and your new tests must pass under the exact contract. Submit the artifacts in §1, including the initial failed prediction or explicitly state none, and independently defend both baseline and changed rule.

## 3. Integrated practical challenge (advanced within Module 05)

**I01 — Thresholded paid-order reporting**

Prerequisites: T01–T10 and the official project brief. This is fresh practice; it does not replace the baseline report, its 81 explicit acceptance fixtures per implementation, its paid-order lookup extension, or its review requirements. Complete the official project independently as specified there.

Implement `paid_threshold_report(rows, minimum)` as a scratch variation, NOT a replacement for either official project function. Inherit exactly the original four-field input schema, 100-record limit, strict types/ranges, ASCII identifier rules, global `order_id` identity and payload `(customer, amount_paise, status)`, and fail-fast ValueError contract from the project brief §4. Minimum is a plain integer 0–1,000,000 paise. Validate all rows and resolve all identities, including cancelled and below-threshold rows; count exact retries, reject any conflict. Select distinct paid orders whose amount >= minimum. Return a fresh dict of exactly `unique_orders`, `duplicate_rows`, `selected_orders`, `selected_paise`, `customers`. First two counts cover the whole valid batch; selected count and sum cover selected paid orders. `customers` is a list of `(customer, selected_paise_for_customer, sorted_selected_order_ids)` tuples, sorted by customer ascending. Include zero-value groups if selected. No partial result, printing or mutation; no state shared across calls. Compare a dictionary solution with a linear identity-scan alternative and hand-derived results.

**Representative and rejection fixtures**

| Positional arguments (Python tuple) | Expected return / failure |
|---|---|
| `([{'order_id': 'O2', 'customer': 'B', 'amount_paise': 200, 'status': 'paid'}, {'order_id': 'O10', 'customer': 'B', 'amount_paise': 200, 'status': 'paid'}, {'order_id': 'O1', 'customer': 'A', 'amount_paise': 0, 'status': 'paid'}, {'order_id': 'O3', 'customer': 'A', 'amount_paise': 100, 'status': 'paid'}, {'order_id': 'O4', 'customer': 'C', 'amount_paise': 500, 'status': 'cancelled'}, {'order_id': 'O2', 'customer': 'B', 'amount_paise': 200, 'status': 'paid'}, {'order_id': 'O5', 'customer': 'B', 'amount_paise': 99, 'status': 'paid'}], 100)` | `{'unique_orders': 6, 'duplicate_rows': 1, 'selected_orders': 3, 'selected_paise': 500, 'customers': [('A', 100, ['O3']), ('B', 400, ['O10', 'O2'])]}` |
| `([], 0)` | `{'unique_orders': 0, 'duplicate_rows': 0, 'selected_orders': 0, 'selected_paise': 0, 'customers': []}` |
| `([{'order_id': 'Z', 'customer': 'A', 'amount_paise': 0, 'status': 'paid'}], 0)` | `{'unique_orders': 1, 'duplicate_rows': 0, 'selected_orders': 1, 'selected_paise': 0, 'customers': [('A', 0, ['Z'])]}` |
| `([{'order_id': 'Z', 'customer': 'A', 'amount_paise': 0, 'status': 'cancelled'}], 0)` | `{'unique_orders': 1, 'duplicate_rows': 0, 'selected_orders': 0, 'selected_paise': 0, 'customers': []}` |
| `([{'order_id': 'Z', 'customer': 'A', 'amount_paise': 1, 'status': 'paid'}, {'order_id': 'Z', 'customer': 'A', 'amount_paise': 2, 'status': 'paid'}], 100)` | raises `ValueError` |
| `([{'order_id': 'Z', 'customer': 'A', 'amount_paise': 1, 'status': 'cancelled'}, {'order_id': 'Z', 'customer': 'A', 'amount_paise': 2, 'status': 'cancelled'}], 0)` | raises `ValueError` |
| `([{'order_id': 'Z', 'customer': 'A', 'amount_paise': 1, 'status': 'paid'}, {'order_id': 'X', 'customer': 'A', 'status': 'cancelled'}], 2)` | raises `ValueError` |
| `([{'order_id': 'Z', 'customer': 'A', 'amount_paise': True, 'status': 'paid'}], 0)` | raises `ValueError` |
| `([{'order_id': 'O2', 'customer': 'B', 'amount_paise': 200, 'status': 'paid'}, {'order_id': 'O10', 'customer': 'B', 'amount_paise': 200, 'status': 'paid'}, {'order_id': 'O1', 'customer': 'A', 'amount_paise': 0, 'status': 'paid'}, {'order_id': 'O3', 'customer': 'A', 'amount_paise': 100, 'status': 'paid'}, {'order_id': 'O4', 'customer': 'C', 'amount_paise': 500, 'status': 'cancelled'}, {'order_id': 'O2', 'customer': 'B', 'amount_paise': 200, 'status': 'paid'}, {'order_id': 'O5', 'customer': 'B', 'amount_paise': 99, 'status': 'paid'}], True)` | raises `ValueError` |
| `([{'order_id': 'Z', 'customer': 'A', 'amount_paise': 1, 'status': 'paid'}] * 101, 0)` | raises `ValueError` |

**Hints, after attempt:** Write an identity/payload table and calculate the report by hand. Separate validation, identity resolution, selection, grouping and sorting. For the scan version use a linear search of accepted identities, not a hidden hash index. Derive n = unique + duplicate and selected <= unique; group totals must reconcile with selected_paise. Avoid deduplication by amount.

**Cost experiment:** For n = 0, 1, 10, 20, 50 and 100, compare actual scan identity equality comparisons and dictionary membership probes on distinct IDs and identical retries. Keep the two counters distinct; derive counts before running. Explain returned storage and working storage separately. Check at least one permutation with equal primary values and different IDs.

**Fresh variation:** Write a new no-AI variant that selects cancelled orders instead of paid, still rejects all conflicting identities, and defines a separate report contract. Derive a fresh fixture including equal-payload distinct IDs, zero and a conflict in excluded paid rows. Do not change the official project files.

**Acceptance:** Exact outputs, complete negative rejection, input/output ownership, deterministic group and order-ID sequence, hand-derived reconciliation, independent scan comparison, regression detection and reproducible evidence. Follow §1. Do not silently relax the official project policy or replace its expected results.

## 4. Cross-topic engineering defense (advanced reasoning)

**X01.** Given a stream of duplicate API evaluation events and an order-independent report requirement, explain the difference between deduplication within a bounded in-memory batch and reliable delivery across process failures. Which guarantees are missing here?

**X02.** Explain how an ML feature preparation step can accidentally change sample multiplicity or order. Propose an invariant and a small test detecting silent data loss.

**X03.** A colleague claims a nested comprehension is always O(n²) and uses less memory than a loop. Give two counterexamples, name variables, and distinguish output from auxiliary space.

**X04.** An AI-generated patch replaces validation with `try/except Exception: return []`, removes a conflict test, and reports that all remaining tests pass. Identify the correctness, review and evidence failures. Specify the tests you would restore and how to establish they fail against the patch.

**X05.** Design a test matrix for a parser-to-aggregation pipeline: include valid zero, malformed excluded row, exact retry, changed payload, deterministic ordering and original input preservation. Explain how independent expected values catch shared implementation errors.

**X06.** Explain why a hash-backed index may be preferable for repeated lookups but not always for a single small batch. Discuss memory, validation work, expected vs worst case and scope of reuse. Do not propose a distributed service as part of this foundational assignment.

## 5. Evidence record and remediation

Use one entry per attempt. Keep answers to traces separate from code execution logs until after the prediction. Record actual results, not intended results. A counterexample must distinguish the correct contract from a plausible defect.

```text
Attempt ID / date / question ID:
Owning lesson and prerequisite gaps:
Initial independent explanation / prediction / hand-derived oracle:
Inputs, expected output, rejection policy, pseudocode and assumptions:
Source path and interpreter/version/OS:
Commands, actual results and mismatches:
Normal / boundary / invalid / ownership tests:
Smallest counterexample and defect cause:
Repair diff and failing-before / passing-after evidence:
Time/space model and actual logical counts (where relevant):
Fresh variation, expected result, implementation and independent defense:
Assistance / documentation consulted:
Status: Pending / Needs remediation / Ready for review:
Reviewer evidence or remaining gaps (leave blank if not reviewed):
```

If an answer is wrong, do not erase it. Identify the owning lesson and the exact misconception; derive a new expected result, reproduce the failure, correct the code and retain the old regression test. Independently solve a fresh variant before recording readiness. For sorting, vary tie order; for grouping, vary conflicting fields; for recursion, vary the recurrence and test zero; for parsing, vary grammar and test suffixes, newlines and Unicode. The [completion gate](completion-gate.md) owns actual exit criteria and all ten mandatory gates. Use its fresh assessment after practising; do not treat a practice answer key as an assessment solution. The project's provisional rubric remains scoped to the official project. No additional module-wide score is introduced here.

## 6. Progress and handoff

Track T01–T10, I01 and X01–X06 as pending until independent evidence exists. The bank contains 40 mechanism questions, 20 code traces, 10 design/review problems, 10 topic coding assignments, one integrated coding challenge and six cross-topic defense questions (87 top-level prompts). Each coding assignment also has a fresh variation and multiple fixtures. This inventory measures question-bank scope, not your completed learning. Move to the project and module assessment according to the README and roadmap; if the module completion gate is not passed, remediate before advancing. This is the final module of C01, but category approval is separate.
