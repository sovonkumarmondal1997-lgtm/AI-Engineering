# 03 — Big-O, Time and Space Complexity

**Discipline:** 02-Python Programming & DSA  
**Stage:** 01-Programming & Computational Thinking  
**Category:** C01-Programming and Computational Thinking Foundations  
**Module:** 05-Problem-Solving-Collections-and-Algorithmic-Habits  
**Subcategory:** SC02-Complexity-Data-Structure-Selection-and-Recursion  
**Level:** Core — foundational to intermediate Python  
**Suggested study budget:** 4–6 hours, including independent work  
**Environment:** Python 3.12 language baseline, standard library, local synthetic data.

## 1. Purpose and learning outcomes

In the previous lessons you learned to search, count, filter, transform, aggregate, group and deduplicate collections. Suppose an order-processing program correctly handles 100 records. Will it still be practical with one million records? What happens to the number of comparisons when the input doubles? Can the same summary be computed without storing every matching row?

Correctness answers whether the program satisfies its contract. Complexity analysis answers how resource requirements grow as the problem becomes larger. A correct program can still be unsuitable for a workload because it performs too much work or retains too much data. Conversely, an efficient program that returns incorrect results is not an acceptable solution.

By the end of this lesson you should be able to:

- Define input size and a meaningful computational cost model.
- Count representative operations and derive growth rates from Python programs, including dependent and independent loops.
- Explain Big-O as an asymptotic upper bound and distinguish it from a tight bound, a lower bound and a measurement.
- Recognize constant, logarithmic, linear, linearithmic, quadratic, cubic and exponential growth.
- Distinguish best-case, worst-case, average-case, expected and amortized costs under explicitly stated assumptions.
- Analyze auxiliary space, output space, input storage and peak live storage separately.
- Compare collection-processing solutions on identical correctness contracts and understand hidden costs in built-ins.
- Design safe experiments, predict counts before execution and interpret measurements without claiming that they prove complexity.
- Explain, implement, test, debug and defend an algorithm independently, including AI-generated code review.

This lesson formalizes the preliminary cost reasoning of Files 01 and 02. File 04 owns broader data structure selection; File 06 owns recursion fundamentals. Full asymptotic proof techniques, recurrence solving, formal sorting/search algorithms, amortized-analysis techniques and algorithmic optimization belong primarily to the subsequent Data Structures & Algorithms stage. This file teaches the reasoning needed to approach those topics, not their full implementations.

## 2. Prerequisites and learning plan

| Prior knowledge | Curriculum location | Readiness check |
|---|---|---|
| CPU, memory, processes, storage and time units | Computer Fundamentals | Why can two computers execute identical code at different speeds? |
| Arithmetic, powers, inequalities, basic division | Computational thinking and numeric foundations | What are 2 to the power of 5 and 5 squared? |
| Lists, dictionaries, sets, references and copying | Module 02 | Does `b = a` create an independent copy of a list? |
| Loops, ranges, conditions, invariants | Module 03 | How many times does `range(4)` yield a value? |
| Functions, return values, scope | Module 04 | Does a local list necessarily cease to exist when returned? |
| Search, count, grouping, deduplication | Module 05, Files 01–02 | Why might duplicate detection using a list become more expensive as that list grows? |

Readiness feedback: hardware and runtime affect execution time; 32 and 25; assignment binds another name to the same object; four values; a returned list can remain reachable; list membership may compare against every earlier item. If any answer is unclear, revise the relevant earlier lesson before proceeding.

Study in this order: learn the cost model, trace small inputs on paper, derive formulas, run the demonstrations, complete guided labs, implement independent exercises, then complete the mini-project and assessment without AI. Do not start with memorizing complexity tables. You need to be able to derive a result for an unfamiliar program.

## 3. Computational cost: from program to model

### 3.1 Algorithm, instance, input size and cost

An algorithm is a procedure that solves a specified computational problem. A problem instance is one actual input. Input size is a numerical description of the amount of input under consideration; it is not necessarily the input's numerical value.

| Problem | Useful input size |
|---|---|
| Search a list | n = number of elements |
| Compare two lists | n and m = their respective lengths |
| Process a text | L = number of characters or B = bytes; state which |
| Scan a table | r rows and c columns |
| Group orders | n input rows, u distinct order IDs, g distinct customers |
| Process an arbitrary integer | b = bit length, when integer magnitude matters |

A cost model states which operations are counted and which quantities are considered bounded. For a first analysis, assume ordinary list/tuple indexing, bounded-size integer arithmetic, comparisons of bounded-size values and reference assignments cost a constant amount. Treat allocations, scans, hashing and copies according to the amount of work they perform. This is an abstraction, not a claim about individual CPU cycles or all Python objects.

Python integers can grow beyond a machine word; arithmetic on very large integers is not uniformly constant time. String hashing or comparison can depend on string length. Custom `__eq__` and `__hash__` methods may perform arbitrary work. Therefore, never apply the bounded-value assumption without checking the input contract. Even an operation counter grows in bit length as it counts increasingly many operations: O(1) auxiliary **words** below means a constant number of suitably sized counters, not an unbounded mathematical integer occupying a fixed number of bits forever.

A basic cost function T(n) measures the number of selected operations as n varies. S(n) describes space. Neither is automatically the number of seconds or bytes. The choice of primitive is meaningful when it captures the dominant work; two counts using different primitives are not necessarily directly comparable. An algorithm can have several valid cost metrics (comparisons, allocations, I/O calls) and a dominant metric may change with workload.

### 3.2 First trace: count even integers

Read this example assuming a finite list of bounded integers. Count one predicate evaluation per element, regardless of whether the condition is true. The second returned value is instrumentation, not part of the ordinary counting result.

```python
# RUN 01
def count_even(values):
    matches = 0
    checks = 0
    for value in values:
        checks += 1
        if value % 2 == 0:
            matches += 1
    return matches, checks

print(count_even([4, 7, 2, 9]))
print(count_even([]))
assert count_even([4, 7, 2, 9]) == (2, 4)
assert count_even([]) == (0, 0)
```

Expected output:

```text
(2, 4)
(0, 0)
```

| Processed prefix | value | even? | matches | checks |
|---|---:|---|---:|---:|
| empty | — | — | 0 | 0 |
| first | 4 | yes | 1 | 1 |
| first two | 7 | no | 1 | 2 |
| first three | 2 | yes | 2 | 3 |
| all four | 9 | no | 2 | 4 |

The loop invariant is that `matches` equals the number of even values in the already processed prefix and `checks` equals the prefix length. The invariant starts true, each iteration preserves it, and termination gives the desired result. There are exactly n predicate evaluations, regardless of the values. Other bounded operations add at most a constant amount per element. Under the model, total running time is Θ(n) as n grows, and auxiliary storage is Θ(1) words, excluding input.

```text
Input list (already present)
        |
        v
Read one element ---> Update counters ---> More elements?
        ^                                      |
        |--------------- yes ------------------|
                                               no
                                               |
                                               v
                                      Return two counts
```

This is the habit: establish correctness first, then count work, then count live storage.

## 4. Asymptotic notation and growth

### 4.1 What Big-O actually means

Asymptotic analysis studies how a cost function grows for sufficiently large input sizes. Let T(n) and g(n) be nonnegative functions for sufficiently large n, with g(n) positive there. T(n) is O(g(n)) if positive constant c and a threshold n₀ exist such that T(n) ≤ c·g(n) for every n ≥ n₀.

Example: T(n) = 3n + 5. For every n ≥ 1, 3n + 5 ≤ 8n. Thus c = 8 and n₀ = 1 are valid witnesses for O(n). Also T(n) ≥ 3n for n ≥ 1, so linear growth is tight. The constant 8 is not unique. The notation describes a set of possible upper bounds, not an exact time formula.

- **O(g(n))**: asymptotic upper bound. T(n) might grow more slowly.
- **Ω(g(n))**: asymptotic lower bound; for some positive c and sufficiently large n, T(n) ≥ c·g(n).
- **Θ(g(n))**: asymptotically tight bound; both O and Ω hold for the same growth function (constants may differ).

T(n) = 3n + 5 is also O(n²) because a quadratic upper bound is valid, but it is not a tight description. Prefer Θ(n) when you have established both bounds, or say O(n) as a useful upper bound when only that is established. In everyday engineering, “Big-O complexity” commonly means the most informative simple upper bound available. Do not confuse O with worst-case or Ω with best-case: any selected case's cost function can have its own upper, lower and tight bounds.

### 4.2 Simplifying expressions

1. 7 operations regardless of input size → Θ(1).
2. 4n + 12 → Θ(n): positive linear term dominates constant work.
3. 2n² + 7n + 3 → Θ(n²): for n ≥ 1 the expression lies between 2n² and 12n².
4. n log₂ n + n → Θ(n log n) for n ≥ 2.
5. n + m → Θ(n + m); do not discard m unless a relationship between n and m justifies it.

Dropping fixed multiplicative constants and lower-order terms is appropriate for growth classification, not for latency estimates. A loop executing a million operations independent of n is O(1) with respect to n, yet may be slow. A well-optimized quadratic implementation might beat a linear one for a tiny input. Growth analysis is not a substitute for real engineering measurement.

Logarithms express repeated multiplication or division: log₂ 8 = 3 because 2³ = 8. A fixed change of logarithm base changes a constant factor, so O(log₂ n) and O(log₁₀ n) describe the same asymptotic class. Base 2 is convenient for halving examples. For tiny inputs use exact counts; log₂ 0 is undefined.

### 4.3 Growth classes and when they occur

| Class | Name | Representative mechanism | Practical implication |
|---|---|---|---|
| Θ(1) | Constant | Access first element of nonempty built-in list | Independent of list length in model |
| Θ(log n) | Logarithmic | Repeatedly halve a positive quantity | Doubling input adds roughly one halving |
| Θ(n) | Linear | Inspect each record once | Doubling doubles visits |
| Θ(n log n) | Linearithmic | n items, log n stages of work per item | Typical comparison-sort worst-case scale |
| Θ(n²) | Quadratic | Visit every ordered pair | Doubling quadruples visits |
| Θ(n³) | Cubic | Visit every ordered triple | Doubling multiplies visits by eight |
| Θ(2ⁿ) | Exponential | Enumerate all binary choices for n positions, count per outcome | One extra position doubles outcomes |
| Θ(n!) | Factorial | Enumerate all permutations, count per outcome | n+1 positions multiply outcomes by n+1 |

The exponential and factorial entries count outcomes, not the full cost of materializing each outcome, which can add an n factor. They are conceptual previews; do not run unbounded enumeration in this lesson.

| n | 1 | log₂ n | n | n log₂ n | n² | n³ |
|---:|---:|---:|---:|---:|---:|---:|
| 8 | 1 | 3 | 8 | 24 | 64 | 512 |
| 16 | 1 | 4 | 16 | 64 | 256 | 4,096 |
| 32 | 1 | 5 | 32 | 160 | 1,024 | 32,768 |
| 64 | 1 | 6 | 64 | 384 | 4,096 | 262,144 |

These are illustrative mathematical counts, not timing results. For 8 binary choices there are 256 outcomes; for 16 there are 65,536. The corresponding permutation counts are 40,320 and 20,922,789,888,000. Reason symbolically rather than trying to generate those permutations.

### 4.4 Constant and logarithmic demonstrations

```python
# RUN 02
def first_or_none(values):
    if len(values) == 0:
        return None
    return values[0]


def halving_steps(n):
    if type(n) is not int or n < 0:
        raise ValueError("expected a nonnegative integer")
    steps = 0
    while n > 1:
        n //= 2
        steps += 1
    return steps

print(first_or_none([9, 8, 7]))
print(first_or_none([]))
print([halving_steps(n) for n in (0, 1, 2, 7, 8, 16)])
assert halving_steps(16) == 4
```

Expected output:

```text
9
None
[0, 0, 1, 2, 3, 4]
```

For a built-in list, `len` and valid indexing access stored information rather than scanning every item. The first function takes constant time relative to list length. Its contract allows `None` as an empty sentinel; in applications where `None` is a legitimate value, use a distinct representation instead.

`//=` applies integer floor division and rebinds the local name n to the result. The sequence for n=16 is 16 → 8 → 4 → 2 → 1. For n=7 it is 7 → 3 → 1. For positive n there are exactly floor(log₂ n) iterations. The loop stops because n decreases whenever n>1. For n=0 and n=1 it performs no halving. Time is Θ(log n) for growing positive n under the arithmetic model. This is not a bit-complexity claim for arbitrary-size integers, nor a binary-search implementation.

## 5. Analyze program structure systematically

### 5.1 Sequential work adds

Two complete scans over n items perform 2n visits; a scan over n followed by a scan over m performs n+m visits. Sequential phases add costs. For example, grouping n records and sorting g resulting groups may take expected O(n + g log g) time under bounded-field, ordinary-hashing assumptions. Do not automatically call the entire algorithm O(n log n) if g is known to be small; the more detailed expression communicates useful workload information.

```python
# RUN 03
def two_pass_counts(left, right):
    visits = 0
    for value in left:
        visits += 1
    for value in right:
        visits += 1
    return visits

print(two_pass_counts(range(4), range(4)))
print(two_pass_counts(range(4), range(7)))
assert two_pass_counts([], []) == 0
```

Expected output:

```text
8
11
```

### 5.2 Independent nested loops multiply

```python
# RUN 04
def all_pair_checks(left, right):
    checks = 0
    for a in left:
        for b in right:
            checks += 1
    return checks

print(all_pair_checks(range(4), range(4)))
print(all_pair_checks(range(8), range(8)))
print(all_pair_checks(range(3), range(5)))
assert all_pair_checks(range(3), []) == 0
```

Expected output:

```text
16
64
15
```

Assume the inner input is re-iterable, such as a list or range; a consumed iterator would change the behavior. The selected inner operation is performed n·m times. Total time also includes the outer loop overhead: Θ(1+n+nm) under this model, or Θ(nm) when n and m are positive and growing. If both lengths equal n, the selected operation count is n² and the time for growing n is Θ(n²). The function does not retain pairs; auxiliary space remains constant in words. Actually returning all pairs requires Θ(nm) output slots.

### 5.3 Dependent loops: count the work, not the indentation

```python
# RUN 05
def distinct_position_pairs(n):
    checks = 0
    for i in range(n):
        for j in range(i + 1, n):
            checks += 1
    return checks

for n in (0, 1, 4, 8):
    print(n, distinct_position_pairs(n))
    assert distinct_position_pairs(n) == n * (n - 1) // 2
```

Expected output:

```text
0 0
1 0
4 6
8 28
```

For n=4, i=0 visits j=1,2,3; i=1 visits j=2,3; i=2 visits j=3; i=3 visits none. Thus the inner count is (n−1)+(n−2)+...+1+0 = n(n−1)/2. Pairing this sequence with its reverse yields n terms each summing to n−1, so the sum is half n(n−1). For n≥2 the count is between n²/4 and n²/2, establishing tight quadratic growth. This loop avoids self-pairs and duplicate directions but does not become linear.

Contrast two nested loops where the total size of disjoint inner groups is n. If g groups contain a total of n records, scanning every group and its members once costs Θ(1+g+n), not Θ(gn). If groups are all nonempty, g≤n and the cost is Θ(n) as n grows.

```python
# RUN 06
def group_visit_count(groups):
    visits = 0
    for group in groups:
        for record in group:
            visits += 1
    return visits

print(group_visit_count([[1, 2], [], [3, 4, 5]]))
assert group_visit_count([[], []]) == 0
```

Expected output:

```text
5
```

If empty groups are allowed, g can exceed n and the group-iteration overhead cannot be ignored. The returned counter measures only visits, not all instructions.

A third pattern: for every record, halve a positive quantity of size n. The inner loop performs floor(log₂ n) steps per record; for n records this is n floor(log₂ n), Θ(n log n). If the halving variable is not reset for each record, the bound changes. Trace state initialization as carefully as indentation.

### 5.4 Branches and hidden operations

A conditional executes the predicate and one selected branch. A worst-case upper bound can be obtained by bounding predicate cost plus the larger branch cost, but not all locally worst branches need be feasible on the same input. Early `return`, `break`, short-circuit `and`/`or`, input order and state can all change the cost.

`if item in values:` can hide a linear scan for a list. A function call may hide sorting, allocation or I/O. `values[:k]` creates a list slice and copies references; k actual selected items imply Θ(k) work and additional slots as k grows. `range(n)` itself does not build a list of n integers. `list(range(n))` materializes them. `sum` over a list visits its elements; `sorted` constructs a new list and orders it. A single line of Python is not necessarily a single constant-cost operation.

A useful workflow:

```text
Define input sizes and contract
        ↓
Choose operation metric and cost assumptions
        ↓
Trace branches, loops and called functions
        ↓
Derive count or safe bound
        ↓
Simplify for growth; state which case
        ↓
Count peak live memory and output separately
        ↓
Verify correctness and counts; measure if needed
```

## 6. Best, worst, average, expected and amortized costs

### 6.1 Linear search and input distribution

```python
# RUN 07
def find_first(values, target):
    checks = 0
    for index, value in enumerate(values):
        checks += 1
        if value == target:
            return index, checks
    return None, checks

values = [10, 20, 30, 40]
for target in (10, 30, 40, 99):
    print(find_first(values, target))
assert find_first([], 10) == (None, 0)
```

Expected output:

```text
(0, 1)
(2, 3)
(3, 4)
(None, 4)
```

The precondition is a finite sequence with bounded-cost equality; the postcondition is the first matching index or `None`, and the number of comparisons actually performed. Before examining index i, no previous index matches. The loop terminates after a match or exhaustion. The function is read-only with respect to the sequence.

For n≥1, best case is one check, Θ(1), when the first item matches. Worst case is n checks, Θ(n), when absent or first found at the last index. Average case requires an explicit probability model. If the first match is equally likely at each position and presence is guaranteed, expected comparisons = (1+2+...+n)/n = (n+1)/2. If probability of absence is p and otherwise the first match is uniformly distributed, expected checks = p·n + (1−p)·(n+1)/2. For this model the growth is linear. If the target is always first, the average is constant instead. There is no universal average obtained merely by averaging best and worst values.

The word **expected** may refer to a distribution over inputs, random choices made by an algorithm, or both; specify which. **Worst-case** asks for the maximum cost among admissible instances of a given size. **Average-case** asks for the expectation under a declared input distribution. Neither is a statement about wall-clock measurements.

### 6.2 Amortized cost: expensive operations can be rare

Imagine a simplified resizable array that starts with capacity 1. Whenever full, it doubles capacity, copies the existing elements and inserts a new item. We count copied references and new insertions, not allocation details. This is an illustrative model, not the exact CPython list growth policy.

| Append number | Capacity after operation | Copied old references | New reference writes |
|---:|---:|---:|---:|
| 1 | 1 | 0 | 1 |
| 2 | 2 | 1 | 1 |
| 3 | 4 | 2 | 1 |
| 4 | 4 | 0 | 1 |
| 5 | 8 | 4 | 1 |
| 6 | 8 | 0 | 1 |
| 7 | 8 | 0 | 1 |
| 8 | 8 | 0 | 1 |

Eight appends require seven copies plus eight writes = 15 selected operations. In general for n≥1, total copies are a geometric series 1+2+4+... up to the last copied capacity, fewer than 2n. Total reference writes and copies are bounded by 3n, so n appends take Θ(n) total selected work and constant amortized work per append. An individual resize still takes linear work in the number of existing items.

```python
# RUN 08
def resize_model(n):
    capacity = 1
    size = 0
    copies = 0
    for _ in range(n):
        if size == capacity:
            copies += size
            capacity *= 2
        size += 1
    return capacity, copies, n + copies

print(resize_model(8))
print(resize_model(9))
assert resize_model(0) == (1, 0, 0)
```

Expected output:

```text
(8, 7, 15)
(16, 15, 24)
```

The simulator counts a hypothetical sequence; it does not allocate the simulated array or measure CPython. Amortized analysis bounds aggregate cost over sequences of operations; it does not assume randomly distributed inputs. Average-case analysis uses a probability model. A rare expensive operation can matter for a tail-latency deadline even if amortized work is low.

### 6.3 Python collection cost intuition (not unconditional language guarantees)

| Operation | Typical CPython cost under stated bounded-value model |
|---|---|
| Built-in list length, valid index | O(1) |
| List membership | O(n) worst case |
| List append at end | O(1) amortized; resize may cost O(n) |
| List insertion/removal at front | O(n) shifting references |
| List slice of k selected elements | O(k) time and additional slots |
| Dictionary lookup / set membership | Expected or average O(1) with ordinary hash distribution and bounded hash/equality; O(n) worst-case collisions under bounded per-probe work |
| Building a set from n items | Expected O(n) under ordinary hashing, potentially O(n²) under pathological collisions |
| Comparison sorting a list | O(n log n) worst-case comparison growth, adaptive to existing order; key extraction and comparison costs also matter |
| deque append/pop at either end | Approximately O(1) |

Dictionary and set keys can cause custom code to run or require expensive equality or hashing. Resize and storage history can also influence costs. These are implementation-oriented models, not universal guarantees for all Python runtimes or user-defined objects. A dictionary does not make sorting or scanning its contents constant-time. File 04 will teach when to choose each structure; File 08 will address sorting in depth.

## 7. Space complexity and Python object lifetime

### 7.1 What is being counted?

Space is the maximum simultaneously live storage required during execution, not the total number of allocations made over time. Specify whether counting input, output, or auxiliary working storage. In this lesson, auxiliary space excludes the caller's input and the required returned output; report output separately, and report working-plus-output when that is relevant to the decision. Other texts may include output in auxiliary space, so define the convention before comparison.

Consider counting matches versus retaining them. Both can use a linear traversal; one returns a number, the other returns a list with k elements. These are different contracts and cannot be substituted if the caller needs the actual matches.

```python
# RUN 09
def count_above(values, threshold):
    count = 0
    for value in values:
        if value > threshold:
            count += 1
    return count


def collect_above(values, threshold):
    result = []
    for value in values:
        if value > threshold:
            result.append(value)
    return result

values = [1, 5, 2, 9]
print(count_above(values, 3))
print(collect_above(values, 3))
assert count_above(values, 3) == len(collect_above(values, 3))
assert values == [1, 5, 2, 9]
```

Expected output:

```text
2
[5, 9]
```

Both scan n values and perform Θ(n) time work for growing n (append amortized). The counting function requires constant auxiliary words and a scalar result. The collecting function retains a list with k slots (Θ(1+k) including container overhead), plus constant other working state under the usual abstract model. When every item qualifies, k=n; the returned list then consumes Θ(n) storage. A resize can transiently hold old/new buffers; count such working space if analyzing implementation-level peak memory, rather than promising constant auxiliary memory for every allocation event. A function that builds an unnecessary temporary list then returns only its length has Θ(n) worst-case auxiliary space, because the list is not required output.

```text
count_above:                    collect_above:
caller values -> [1,5,2,9]      caller values -> [1,5,2,9]
local count  -> 2               local result  -> [ref to 5, ref to 9]
                                 returned result remains reachable
```

Lists store references to objects, not necessarily deep copies of the objects. A shallow copy creates new outer container storage but shares references to nested values. Rebinding a variable does not necessarily destroy an object: another reference may keep it reachable. The runtime can retain freed allocation arenas or cached memory, so process memory is not simply the sum of live logical slots. `sys.getsizeof` reports shallow object size, not a complete transitive graph or peak process usage. Advanced profiling belongs to subsequent material.

### 7.2 Peak versus cumulative allocations

If an algorithm creates a temporary list of size n, uses it, releases it and later creates another list of size n, peak additional live list storage is Θ(n), not Θ(n²). If it stores n separate lists of n slots each and retains them simultaneously, the storage is Θ(n²). Aliases to one list do not create n independent lists, although alias containers themselves consume space. Repeated allocation can be expensive even if peak live storage stays small.

A nested loop does not imply quadratic memory; all-pairs counting retains only counters, while materializing all pairs stores quadratic output. In-place modification also does not guarantee constant auxiliary space (sorting may use temporary buffers). Recursion uses call frames; its depth may contribute to peak storage, to be explored in File 06.

### 7.3 Memory/time trade-offs

Suppose many searches will be performed against an unchanged collection. One can repeatedly scan or build an index. Scanning q times over n elements can cost O(qn) in the worst case with small extra storage. Building a set costs expected O(n) time and O(u) extra entries, u distinct hashable items; q membership queries cost expected O(q) under normal hashing. Total expected O(n+q). If the input changes, the index must remain consistent. If the requested output is the first position, a set alone cannot provide it; a mapping may be needed. If the workload is a single tiny query, preprocessing can be wasteful.

Time and memory choices are governed by the same correctness contract, not by a complexity table alone.

## 8. Guided lab 1 — Count operations for n and 2n

**Difficulty:** beginner to intermediate. **Objective:** independently predict and verify linear and quadratic growth; connect §§3–5 to executable evidence. **Prerequisites:** loops, ranges, function contracts, arithmetic and simple assertions.

### 8.1 Problem and contract

You are investigating a synthetic event batch. One candidate algorithm scans each event once; another compares every ordered pair of event positions including self-pairs. For this lab count visits, not actual event equality or CPU instructions. Validation overhead is separate from the visit counts. The algorithms intentionally perform different tasks; the comparison is a growth demonstration, not evidence that a scan solves an all-pairs problem.

Inputs: an exact integer n between 0 and 200 inclusive. Reject negative, oversized, float and Boolean inputs with `ValueError` before starting any loop. Output: tuple of two integer counts `(scan_visits, pair_visits)`. No mutation, network, dependencies or file writes. Keep the limit even if your computer can handle more. It protects the quadratic lab from accidental large runs. Growth formulas refer to the conceptual algorithm as n varies without the teaching cap; the executable demonstration is intentionally bounded.

### 8.2 Predict before coding

| n | Expected scan visits | Expected pair visits |
|---:|---:|---:|
| 0 | 0 | 0 |
| 1 | 1 | 1 |
| 4 | 4 | 16 |
| 8 | 8 | 64 |
| 100 | 100 | 10,000 |
| 200 | 200 | 40,000 |

For nonzero n, doubling yields a ratio of 2 for scan visits and 4 for pair visits. The ratio at zero is undefined, not zero. Derive the values yourself before running the code.

Pseudocode:

```text
VALIDATE n
SET scan and pairs to zero
FOR each position: increment scan
FOR each position:
    FOR each position: increment pairs
RETURN scan, pairs
```

### 8.3 Guided implementation and tests

Create a scratch directory outside your curriculum tree. Save this complete block as `growth_lab.py`; execute it with `python growth_lab.py` (or `python3 growth_lab.py` on systems where that selects your verified Python interpreter). Check `python --version` first. Do not install extra packages or run using administrator privileges. Keep a copy of your predictions before execution.

```python
# RUN 10
def growth_counts(n):
    if type(n) is not int or not 0 <= n <= 200:
        raise ValueError("n must be an integer from 0 to 200")
    scan = 0
    pairs = 0
    for _ in range(n):
        scan += 1
    for _ in range(n):
        for _ in range(n):
            pairs += 1
    return scan, pairs


for n, expected in [(0, (0, 0)), (1, (1, 1)), (4, (4, 16)),
                    (8, (8, 64)), (100, (100, 10000)),
                    (200, (200, 40000))]:
    actual = growth_counts(n)
    assert actual == expected
    print(n, *actual)

for invalid in (-1, 201, 2.0, True, "4", None):
    try:
        growth_counts(invalid)
    except ValueError:
        pass
    else:
        raise AssertionError("expected invalid input rejection")

print("Growth checks passed")
```

Expected output:

```text
0 0 0
1 1 1
4 4 16
8 8 64
100 100 10000
200 200 40000
Growth checks passed
```

The same `_` name can be reused in these loops because no loop body needs its value. If you need outer and inner indices for a trace, use distinct names. `range(n)` generates positions lazily in iteration and does not allocate a list of n values. The two returned counts measure exactly the marked increments, not loop setup or validation. All-pairs invariant: after i full outer iterations and j completed inner iterations of the next outer pass, the pair counter is i·n+j. This establishes n² visits at completion. Space is constant words under the abstract model, despite the number of visits.

### 8.4 Independent variation and completion evidence

Modify only the pair loop to count unordered pairs of distinct positions. Before coding, write expected counts for n=0,1,5,10. Keep all original scan and rejection checks. Write fresh pair-count checks using a separately derived formula. Hint 1: avoid visiting positions at or before the current position. Hint 2: sum the decreasing number of possible partners. Do not merely return a formula; trace the actual loop. If the observed result differs, inspect whether self-pairs or both directions are being counted. Explain why the new variant remains quadratic for growing n. Deliver your prediction table, code, stdout, boundary tests and explanation. Acceptance: all expected counts and invalid cases pass, and you can explain the bound without AI.

## 9. Guided lab 2 — Same result, different memory requirements

**Difficulty:** intermediate. **Objective:** compare equivalent algorithms, distinguishing output storage from temporary storage. **Prerequisites:** lists, functions, conditions and the space model from §7.

### 9.1 Contract and decomposition

Given a list of at most 200 exact integers between -1,000 and 1,000 and an exact integer threshold in the same range, return the number strictly greater than the threshold. Do not modify the list. Reject incorrect container, size, element or threshold with `ValueError`. Use synthetic values only. We compare two implementations with one shared validation routine, so validation does not distort the comparison. Report its cost separately.

Algorithm A validates input, stores every match in a temporary list and returns the number of matches. Algorithm B validates input, maintains a counter and returns it. Instrument both with a second return field representing maximum temporary match-list slots logically retained (not actual allocated bytes or total auxiliary storage).

| values | threshold | Expected count | A temporary slots | B temporary slots |
|---|---:|---:|---:|---:|
| [1, 5, 2, 9] | 3 | 2 | 2 | 0 |
| [] | 0 | 0 | 0 | 0 |
| [3, 3] | 3 | 0 | 0 | 0 |
| [4, 4, 4] | 3 | 3 | 3 | 0 |
| [-2, -1, 0] | -2 | 2 | 2 | 0 |

Pseudocode A: validate → create empty matches → visit each item → append matching items → return length and temporary-list length. Pseudocode B: validate → initialize count → visit each item → increment if matching → return count and zero temporary-list slots.

### 9.2 Guided code

```python
# RUN 11
def validate_count_input(values, threshold):
    if type(values) is not list or len(values) > 200:
        raise ValueError("expected a list of at most 200 items")
    if type(threshold) is not int or not -1000 <= threshold <= 1000:
        raise ValueError("invalid threshold")
    for value in values:
        if type(value) is not int or not -1000 <= value <= 1000:
            raise ValueError("invalid item")


def count_with_list(values, threshold):
    validate_count_input(values, threshold)
    matches = []
    for value in values:
        if value > threshold:
            matches.append(value)
    return len(matches), len(matches)


def count_with_counter(values, threshold):
    validate_count_input(values, threshold)
    count = 0
    for value in values:
        if value > threshold:
            count += 1
    return count, 0


for values, threshold, expected in [([1, 5, 2, 9], 3, 2),
                                    ([], 0, 0), ([3, 3], 3, 0),
                                    ([4, 4, 4], 3, 3),
                                    ([-2, -1, 0], -2, 2)]:
    snapshot = values.copy()
    a = count_with_list(values, threshold)
    b = count_with_counter(values, threshold)
    assert a == (expected, expected)
    assert b == (expected, 0)
    assert values == snapshot
    print(a, b)

for function in (count_with_list, count_with_counter):
    for values, threshold in [((1, 2), 0), ([True], 0),
                              ([1001], 0), ([0] * 201, 0),
                              ([], False), ([], -1001)]:
        try:
            function(values, threshold)
        except ValueError:
            pass
        else:
            raise AssertionError("expected invalid input rejection")
print("Count checks passed")
```

Expected output:

```text
(2, 2) (2, 0)
(0, 0) (0, 0)
(0, 0) (0, 0)
(3, 3) (3, 0)
(2, 2) (2, 0)
Count checks passed
```

Both perform a validation pass and a processing pass on valid input. With n values, each processes n predicates and n validation checks at the item level, plus other work; total time Θ(n) for growing valid n under the model. Invalid input can terminate earlier. The temporary list grows monotonically to k qualifying values; because only the count is required, the list is auxiliary storage, Θ(1+k), worst-case Θ(n). The second version keeps constant words. Both return constant-size results under the word model. B's reported zero is only the number of retained match-list slots, not zero memory usage.

Trace `[1,5,2,9]`: after each item the A list is `[]`, `[5]`, `[5]`, `[5,9]`; B's counter is 0,1,1,2. Both preserve the invariant that their count represents matches in the processed prefix. The test snapshots copy the input but are not algorithm storage; distinguish harness memory from implementation memory.

### 9.3 Independent variation and debugging

Change the requirement to count values in an inclusive interval [low, high], rejecting low>high. Design and run a new test matrix including equal endpoints, negative values, all/none matching, invalid types, and the 200-item boundary. Retain equivalent return values and do not mutate the list. Hints: isolate interval validation; verify both endpoints explicitly; use a counter only when the caller does not need the matching items. Common errors include using `or` instead of `and`, accidentally using exclusive bounds, and accepting Boolean values as integers. Deliver both implementations, trace, prewritten tests and complexity comparison. Acceptance: output parity under the new contract, tests detect an endpoint defect, and memory explanation distinguishes temporary from required output.

## 10. Measurement is not complexity proof

Runtime depends on hardware, Python implementation, CPU cache, interpreter overhead, allocations, operating-system scheduling, competing processes and actual data. Disk/network operations, if present, add other costs. Operation counts give reproducible model evidence; benchmarks measure a particular implementation in a particular environment. A finite sample of runtimes cannot establish an asymptotic bound for every sufficiently large n.

Use `timeit` for small local measurements. It measures repeated code execution, uses a high-resolution timer by default and temporarily disables garbage collection during timing unless explicitly re-enabled. Setup, workload construction, validation and copying must be accounted for consistently. Compare the same output and same scope. A benchmark of an instrumented counting algorithm measures instrumentation too; it is not a prediction of real order-processing latency.

Optional guided observation (not a mastery requirement): first predict, then execute the following bounded script. All printed timings are machine-dependent; only the number of rows and the nonnegative-duration check are deterministic. No expected speed ratio is asserted.

```python
# RUN 12 — variable timing output
from timeit import repeat


def scan(values):
    count = 0
    for _ in values:
        count += 1
    return count


for n in (100, 200, 400):
    values = list(range(n))
    assert scan(values) == n
    samples = repeat(lambda: scan(values), repeat=3, number=100)
    assert len(samples) == 3 and all(t >= 0 for t in samples)
    best_per_call = min(samples) / 100
    print(f"n={n}, seconds/call={best_per_call:.9f}")
```

The list is constructed outside timing. Each sample represents 100 calls. Record all three raw durations if you adapt the script, the timer settings, interpreter version and machine description without sensitive identifiers. The minimum is a best observed time estimate for this narrow workload, not a service latency percentile or average across users. Keep all data sizes and repetitions bounded. Do not benchmark real customer data or deploy load to an external service. For a fair comparison of alternatives, verify results before timing, repeat under equivalent setup, include preprocessing if the actual workload pays for it, and avoid drawing conclusions from one noisy run. More rigorous performance profiling and benchmarking belong to later modules.

## 11. Integrated mini-project — Local event-frequency analyzer

**Difficulty:** intermediate. **Objective:** apply search/count, grouping and complexity reasoning to a single correctness contract. This is an inline practice project, not the implementation of the module's scheduled order project and not an added repository. **Prerequisites:** Files 01–03 and Modules 02–04.

### 11.1 Requirements

An engineer wants counts of evaluation events by synthetic model identifier. Input is a list of at most 100 strings; every ID is case-sensitive, nonempty, at most 32 characters, and contains only ASCII letters, digits, underscore or hyphen. Reject invalid batches before processing; use `ValueError`. Do not read or write files, access external services or mutate the input. Repeated identifiers represent separate events and must be counted, not deduplicated. Output is a fresh list of `(model_id, count)` tuples sorted by ID ascending. Empty input produces `[]`.

Example: `["m2", "m1", "m2", "m3", "m1"]` produces `[("m1", 2), ("m2", 2), ("m3", 1)]`. A case-sensitive example `['A','a','A']` produces `[('A',2),('a',1)]`. These are event counts, not accuracy metrics or model quality evidence.

### 11.2 Design independently

Build two implementations: one using a first-seen list of IDs with repeated scans to count each ID; the other using a dictionary of counters in one processing pass. Both validate input, produce the same sorted output and leave the original list unchanged. Keep functions for validation, processing and presentation separately testable where appropriate. Use n for event count and u for distinct IDs. For your baseline, instrument the number of comparisons in the count scans separately from membership checks. For the dictionary variant, count input event visits rather than claiming they equal internal hash probes. Do not compare unlike metrics as though they represented exact CPU cost.

Hints, in order: identify the output before choosing a collection; count each distinct ID only once in the repeated-scan approach; preserve the frequency invariant in the dictionary approach; sort only at the agreed presentation boundary. Derive costs for u=1, u=n and the empty batch. Include validation, membership, sorting and output space; note average hashing assumptions and potential worst-case collisions. Do not claim an optimized dictionary approach is unconditionally linear. No complete solution is supplied.

### 11.3 Acceptance tests and evidence

Write tests before implementation. Include normal example, empty list, single element, repeated identical IDs, all distinct IDs, mixed case, 100 valid items, 101-item rejection, empty ID, space-containing ID, non-ASCII ID, non-string ID and overlength ID. Verify order, positive counts, unique IDs, sum of counts equals input length, no mutation after success or failure, and independence of consecutive calls. Check a separate hand-derived oracle, not only agreement between your two implementations. Independently alter one test input and predict its output without using either algorithm to generate your prediction.

Required deliverables: specification and assumptions; pseudocode/flowchart; both implementations; tests and observed output; table of predicted and observed operation counts for two input sizes; time and space explanation including output storage; a short decision explaining when preprocessing is worth its memory cost. Acceptance: every defined behavior passes, both implementations agree with independent expected results, and you can explain the cost differences and their limitations without AI. Keep all work in a scratch directory and do not change scheduled curriculum files.

## 12. Independent coding exercises (solutions withheld)

For every exercise record the contract, assumptions, predictions, trace, code, independently derived tests, observed results, complexity and failure analysis. Use Python standard library only, synthetic inputs, no network and the stated bounds. Do not execute intentionally faulty code on large input. Hints are optional; write your initial reasoning before reading them. Each exercise requires a no-AI first attempt and a fresh input variation.

### Exercise 1 — Two dimensions, one formula (beginner)

Purpose: distinguish independent input sizes and sequential versus nested work. Write a function receiving exact integers n,m in [0,100]. Return the count of one marked operation for two sequential loops and for a nested loop (each inner loop starts anew). Reject invalid values with `ValueError`. Example n=3,m=5 returns `(8,15)`; n=0,m=5 returns `(5,0)`. Include (0,0), (100,100), negative, Boolean and oversized inputs. Hint: draw a rectangle of positions; account for outer-loop overhead separately when m=0. Trace n=2,m=3, then independently change one dimension. Acceptance: results and rejections match, actual loops are executed, and your cost expression retains both variables until a relationship is given.

### Exercise 2 — Halving trace (beginner to intermediate)

Purpose: derive logarithmic growth and practice termination. Write a function taking an exact integer n in [1,1024], returning a list of successive floor-halved values including the initial value and final 1. Example 9 → `[9,4,2,1]`. Test 1, 2, 7, 8, 1024 and reject 0, negative, Boolean and out-of-range inputs. Hint: identify a decreasing nonnegative measure and the stopping condition. Trace by hand before coding; compare a version returning only the number of steps. Acceptance: correct sequence, no infinite loop, and you distinguish output Θ(log n) slots for growing n from constant counter words. Explain the model despite the cap.

### Exercise 3 — Search with measured comparisons (intermediate)

Purpose: analyze best/worst/average rather than assuming all searches scan the whole list. Given a list of at most 100 exact integers from -1000 to 1000 and a valid target in that range, return the last matching index or `None`, plus number of equality comparisons in the search phase. Validate input first. Example `[5,2,5,1]`, target 5 → `(2,2)` for a right-to-left scan; empty → `(None,0)`. Test no match, last item match, first item only, duplicates, invalid input and no mutation. Hint: iterate indices backwards and stop at the first reverse match. Write an oracle based on forward inspection to obtain the last match and derive the expected reverse comparison count. Acceptance: functional parity, comparison counts, correct analysis of validation versus search phase and explanation of the input distribution for an average-case claim.

### Exercise 4 — Diagnose a hidden nested scan (intermediate)

Purpose: detect work hidden inside a loop and preserve ordering while refactoring. Consider the following deliberately inefficient but functionally correct baseline for valid inputs:

```python
# RUN 13
def unique_in_order(values):
    result = []
    for value in values:
        if value not in result:
            result.append(value)
    return result

print(unique_in_order([3, 1, 3, 2, 1]))
assert unique_in_order([]) == []
```

Expected output:

```text
[3, 1, 2]
```

Your contract: finite list of at most 100 exact bounded integers; preserve first-seen order; reject invalid input in your improved implementation. Analyze the all-identical and all-distinct cases separately. Predict comparisons for four distinct inputs. Implement an equivalent alternative for valid inputs using an additional membership structure. Test empty, repeated values, all distinct, negative, invalid input and input unchanged. Hint: the output list and membership index serve different purposes. Acceptance: order is preserved, costs for both variants are justified with ordinary-hash assumptions, and extra memory is reported rather than hidden behind output storage. The baseline is deliberately not a full validator; compare processing after equivalent validation, not inconsistent contracts.

### Exercise 5 — Debug a misleading memory claim (intermediate)

Purpose: correct a faulty specification-to-code translation. A programmer claims the following returns the number of matching items in constant auxiliary space. The code is deliberately incorrect for the space requirement (not for the numerical result):

```python
# INDEPENDENT DEFECT — do not treat as reference solution
def count_nonzero(values):
    selected = []
    for value in values:
        if value != 0:
            selected.append(value)
    return len(selected)
```

Input contract: list of at most 100 exact integers in [-1000,1000]; reject invalid inputs in your replacement. For `[0,2,0,-3]` return 2; for all zero return 0; for empty return 0. Also check all nonzero, invalid types, no input mutation and repeated calls. Predict maximum retained temporary list slots when all n items are nonzero. Refactor without changing required output. Hint: identify what information the caller actually needs. Acceptance: correct count, constant working words under the stated model, explanation of why ordinary output tests alone cannot establish a space bound, and manual review or allocation instrumentation that detects the unnecessary list. Do not rely on `getsizeof` alone.

## 13. Systematic debugging and common misconceptions

| Claim or symptom | Problem | Corrective reasoning |
|---|---|---|
| “One line is O(1)” | A call can scan or allocate internally | Inspect built-in and called-function costs |
| “Every nested loop is O(n²)” | Inner bounds may depend on data or a second dimension | Sum actual iterations |
| “Big-O equals worst-case” | Notation and case selection are different | Identify cost function first, then its bound |
| “Hash lookup is always O(1)” | Collisions, key costs and implementation matter | State ordinary-hash assumptions and worst case |
| “Amortized means average input” | Sequence aggregate is not a probability distribution | Analyze resize sequence separately |
| “O(1) means instantaneous” | Constants and real latency still matter | Measure the required workload |
| “No new list returned means O(1) space” | Temporary lists can still dominate peak memory | Count simultaneously live objects |
| “Input doubled, timing doubled, so proven linear” | Finite measurement cannot prove asymptotic growth | Derive counts or bounds; report timing conditions |
| “The validation is outside complexity” | Validation is part of the function if the caller pays for it | Report full cost and phase costs separately |
| “O(n) for any integer arithmetic” | Integer bit lengths may grow | State word model or use bit-aware analysis |
| “Same count means equivalent algorithms” | Order, identity, mutation and errors may differ | Compare complete contracts and negative cases |

Debugging procedure: freeze a small reproducible input; state expected output and selected operation counts; isolate the phase; trace changing variables; inspect hidden calls; repair one defect at a time; rerun normal and negative cases; re-derive the bound. Check whether instrumentation changes behavior (e.g., consumes a generator or performs extra membership checks). Keep measurement separate from the functional API when practical.

## 14. Industry applications and architectural implications

| Engineering domain | Example of complexity reasoning |
|---|---|
| Software and backend | Avoid repeated scans for each request item; balance indexing memory and update consistency |
| Data engineering | Distinguish raw row count, unique keys and groups; estimate aggregation and sort cost; avoid accidental all-pairs joins |
| DevOps and SRE | Aggregate logs with bounded counters instead of retaining every matching event when counts suffice |
| ML engineering | Count examples, features and class groups separately; evaluate pairwise similarity memory before materialization |
| MLOps | Track per-model evaluation counts; ensure filtering, grouping and validation do not add unnecessary passes |
| Generative AI | Context length can change attention computation and intermediate memory; actual implementations vary, and this lesson does not derive a transformer bound |
| Agent engineering | Bound loops, retries and tool actions; external call latency and costs require separate metrics |
| AI infrastructure | Distinguish work, peak memory, bandwidth and wall-clock performance; batching and parallelism do not erase total computational work |

For example, the order grouping pipeline from File 02 has n raw rows, u accepted distinct orders and g customers. Under its bounded-field and ordinary-hash assumptions, expected processing plus worst-case sort upper bound is O(n + g log g) for growing nonempty input, with O(u+g) retained working/output entries. Copying rows and keys has a cost that depends on their size if fields are not bounded. Conflict rejection can stop earlier, but only after the work already performed. This is model-based analysis of the earlier lesson's contract, not proof of production throughput. Do not remove validation or change duplicate policy solely for speed.

In professional design, select a solution based on correctness, workload dimensions, resource limits, operational risk, clarity and maintainability. Start with a straightforward correct implementation; optimize when the model identifies a plausible bottleneck and measured evidence supports the effort. The later DSA stage provides formal tools for deeper optimization, while subsequent infrastructure modules address resource monitoring and system-level performance.

## 15. Safety, reproducibility and AI-assisted verification

- Run bounded local examples using an ordinary user account. Do not increase quadratic/exponential workloads indiscriminately, invoke arbitrary custom objects from untrusted sources or use real customer records, credentials, paid compute or external endpoints.
- Confirm the interpreter with `python --version` (or the corresponding `python3` command). This lesson targets Python 3.12 language semantics and uses only the standard library; actual timings and allocation strategies depend on runtime/version/platform. Record the actual interpreter, OS family and dependencies for your evidence. Use a local scratch folder; preserve the curriculum tree.
- Ordinary `assert` checks here are instructional and should run without optimization (`-O` disables assertions). Real input validation uses explicit exceptions. Do not turn off checks to get a pass. Record expected results before execution and label actual observations separately.
- Before asking AI, write a contract, pseudocode, cost model, trace and tests yourself. Ask for explanations of assumptions, not just complexity labels. Check every hidden operation. Do not let a coding agent change tests, enlarge input limits, claim benchmarks it did not run or change behavior without approval.
- Independently verify an AI claim with a fresh example and one deliberate defect. For example, change one nested loop to omit its last position and ensure the count test fails. Restore correct code and rerun. A passing test suite is evidence within scope, not a mathematical proof or certification.
- Submit only synthetic evidence, redact local usernames and paths where needed, and distinguish manually derived, executed, simulated and unverified claims. Do not fabricate timings or mark exercises completed before attempting them.

Suggested evidence record:

| Field | Your entry |
|---|---|
| File/exercise and version | |
| Input contract and size variables | |
| Cost model / selected case | |
| Predicted output and operation count | |
| Actual output and count | |
| Time and space analysis / output convention | |
| Interpreter and environment | |
| Tests and defect detection | |
| Any timing method and observed samples (optional) | |
| Differences, corrections and remaining limitations | |
| Independent explanation / no-AI attempt | |

## 16. Knowledge assessment and mastery gate

Answer independently before consulting this lesson again. Each question is one point; award it only if the reasoning and any necessary assumptions are correct. This proposed local target is 14/16 with all critical practical gates met; it does not replace the official module or stage completion standard.

1. Define input size for a list of variable-length strings and explain why n alone might be insufficient.
2. Give a valid c and n₀ to show that 5n+3 is O(n).
3. Distinguish O, Ω and Θ and explain why O(n²) can be a valid but loose bound for linear work.
4. Explain why O(1) may be slow and why timing alone cannot prove complexity.
5. Derive visits for sequential loops of lengths n and m; retain both variables.
6. Derive the marked inner count and total time for independent nested loops of lengths n and m, including m=0.
7. Derive the unordered distinct-position pair count and its tight growth for large n.
8. Explain the complexity of scanning disjoint groups with g groups and n total records, including empty groups.
9. Explain the halving loop count for n=31 and how the logarithm relates to it.
10. State best and worst search comparison counts and derive average checks under a declared uniform-present-target model.
11. Explain why average-case and amortized analysis are not interchangeable.
12. In the simplified doubling model, calculate copies and writes for five appends and distinguish individual from aggregate cost.
13. Compare auxiliary and output storage for returning a scalar count, a filtered list and a count derived from a temporary list.
14. Explain ordinary hash lookup cost, worst-case collision behavior and preprocessing cost for repeated queries.
15. Describe why list slicing, sorting and membership can make a short code block expensive; identify one hidden cost.
16. Design a fair bounded verification strategy for two equivalent implementations and explain how to detect a deliberately weakened test.

Critical gates (all required): complete both guided labs and their independent variations; complete the five independent exercises and mini-project; pass independently derived normal, empty, boundary and rejection tests; state the model and case for each bound; distinguish working storage from output and measurements; detect and correct at least one defect without weakening tests; explain the work without AI. If any gate is unmet, remediate it even if the written score is high. Retake failed questions using new inputs instead of memorizing previous answers.

**Next scheduled topic:** `04-choosing-lists-dictionaries-sets-stacks-and-queues.md` in `SC02-Complexity-Data-Structure-Selection-and-Recursion/`. It uses the cost models developed here to select appropriate collection implementations. Continue only when the learning and curriculum progression requirements are satisfied.
