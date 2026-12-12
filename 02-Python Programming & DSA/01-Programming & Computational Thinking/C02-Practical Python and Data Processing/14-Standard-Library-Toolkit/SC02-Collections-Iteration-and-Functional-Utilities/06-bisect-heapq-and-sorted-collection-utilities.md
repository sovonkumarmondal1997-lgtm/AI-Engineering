# Bisect, heapq and Sorted Collection Utilities

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `14-Standard-Library-Toolkit/`  
**Subcategory:** `SC02-Collections-Iteration-and-Functional-Utilities/`  
**Lesson:** `06-bisect-heapq-and-sorted-collection-utilities.md`  
**Scheduled design position:** category 39/88; module 07/26  
**Teaching baseline:** Python 3.13; standard library only.  
**Estimated focused study:** 3–5 hours including independent practice; revisit difficult exercises separately.

## 1. Purpose, prerequisites and learning plan

Imagine a monitoring system receives thousands of service response times. It may need to answer three different questions:

- How many observations lie between 100 and 250 milliseconds?
- Which pending request should be processed first according to its priority?
- Which five responses were slowest, without retaining every response?

These questions sound similar because all involve ordering. However, they require different data structures. A sorted list supports searches for boundaries. A heap supports repeated extraction of an extreme item. A small heap can retain only the best candidates from a stream. Sorting an entire dataset is sometimes the simplest and best choice.

This lesson teaches you to choose and apply the appropriate standard-library utility rather than implement a search or heap algorithm from scratch. It develops the practical collection-processing competency of Module 14 and supports later log analysis, file metadata processing, data engineering and AI inference workflows. You will learn why the APIs work, what assumptions they require, how to test those assumptions, and what happens when the assumptions fail.

### 1.1 Prerequisites

| Prior competency | Where to revise | Required demonstration |
|---|---|---|
| List indexing, insertion, mutation, tuples | C01 Module 02 | Explain why `a.insert(0, x)` moves existing elements. |
| Loops, branches, Boolean predicates | C01 Module 03 | Count values satisfying a range using a loop. |
| Functions, `key=` and pure transformations | C01 Module 04 | Sort records by one field without modifying the original list. |
| Sorting, stability, complexity intuition | C01 Module 05 | Explain why scanning a list of n elements grows with n. |
| Exceptions and input contracts | Module 06 | Reject a negative limit with `ValueError`, not `assert`. |
| Incremental data processing | Module 07 | Explain why streaming input does not necessarily mean bounded memory. |
| Counts, grouping, FIFO queues | Earlier SC02 lesson 02 | Distinguish priority order from arrival order. |
| Timing and benchmarking | Earlier SC01 lesson 05 | Measure duration rather than subtracting wall-clock timestamps. |

Diagnostic (attempt without AI): for `[2, 4, 4, 7]`, identify the first position where `4` could be inserted and the position after both fours. Write a loop counting values from 4 through 7 inclusive. Explain what `sorted()` returns and what `list.sort()` returns. If you cannot answer, run tiny list experiments and revisit the matching prerequisite before continuing.

### 1.2 Outcomes

After completing this lesson, you should be able to:

1. Maintain ascending order under insertion and find boundaries around duplicate values.
2. Explain the interval invariant used by bisection and perform a dry run.
3. Use `bisect_left`, `bisect_right`, `bisect`, `insort_left`, `insort_right` and `insort` safely, including keyed record searches.
4. Distinguish a sorted list from a min-heap; use `heapify`, `heappush`, `heappop`, `heappushpop`, `heapreplace` and `merge`.
5. Implement deterministic tie-breaking for a priority queue and bounded top-k selection.
6. Choose among `min`, `max`, `sorted`, `nlargest`, `nsmallest`, sorted lists, heaps and FIFO containers.
7. Explain realistic time/space costs, invalid inputs, numeric ordering pitfalls, concurrency limits and portability.
8. Independently reproduce, debug, test and defend a collection-based processing utility.

### 1.3 Study method and scope

Read each concept, predict the output, run the example in isolation, trace the state, modify one input, test a failure, then explain the result without looking at the explanation. Complete the guided lab before attempting the independent tasks. The examples are small, synthetic and local. Formal binary-search proofs, heap implementations, indexed priority queues, interval algorithms and advanced selection algorithms belong to the subsequent DSA stage. Concurrency, profiling and production architecture receive deeper treatment in their designated modules. Here you learn the library contracts and practical reasoning.

## 2. Setup and vocabulary

Use a private learner-owned scratch directory, not the canonical curriculum tree. Verify `python --version` and `python -c "import sys; print(sys.executable)"`. Use Python 3.13 where available. On Windows, if `python` is not configured, use `py -3.13` consistently instead. No packages, network, credentials, real logs or system modifications are required. Save each standalone block in a separate temporary script; use the designated filenames for the two guided lab blocks in Section 11. Run with `python script.py`. The text under **Expected output** is the intended result, not a record of your own execution. Record actual results separately. Timing values are intentionally variable.

| Term | Meaning |
|---|---|
| Ordering | Rules that determine which element precedes another. |
| Ascending / descending | Smallest-to-largest / largest-to-smallest according to a chosen comparison key. |
| Key function | Function producing the value used for comparison, rather than comparing the entire record. |
| Stable order | Equal-key items retain their original relative order when a stable sort is used. |
| Invariant | A condition maintained throughout valid operations. |
| Insertion point | A boundary between elements, including positions 0 and len(list). |
| Binary search | Repeatedly narrows a candidate interval by examining its middle. |
| Heap | A collection organized so a chosen extreme is available at its root. |
| Priority queue | An abstract interface for adding work and retrieving it by priority. |
| Top-k | Select the k best or worst values under a defined ranking. |
| Complexity | How computational work or storage grows with input size; not a measured duration. |

A sorted list is globally ordered; a heap is only partially ordered. The two structures are not interchangeable. A priority queue is a behavior, not necessarily one particular representation.

### 2.1 Ordering and comparisons

Integers, strings and many tuples can be ordered. Python compares tuples lexicographically: it examines the first differing position. Strings use lexicographic Unicode ordering, not human-language collation or numerical value. For instance, `'10'` precedes `'2'` in string order; convert trusted numeric text at the input boundary when numeric order is intended. A dictionary is not directly orderable against another dictionary with `<`. Use an explicit key, or a tuple containing comparable keys and a unique sequence number before the payload.

A sound comparison policy is consistent. Do not mix `None`, text and numbers in a numeric queue without explicit normalization. `float('nan')` is particularly dangerous: it is not less than, greater than or equal to itself, so assumptions about total order break down. Reject non-finite values using `math.isfinite` when the domain requires finite floats. The guided lab uses bounded integers to avoid floating-point ordering and unit ambiguities. Reject Boolean values if the data contract requires integers rather than the Boolean subtype of int.

### 2.2 Choosing an ordering strategy

Start with the required operation, not the tool name. If you need all records ranked once, sort. If you only need one extreme, scan using `min` or `max`. If you need repeated range queries on mostly static data, maintain a sorted list. If new work arrives and the next item must be selected by priority, a heap is often suitable. If you must retain only the largest k values from a long stream, maintain a min-heap of k candidates. A heap does not supply arbitrary range queries efficiently.

## 3. Sorted collections and the cost model

A list is an ordered sequence, but not necessarily a sorted sequence. The invariant for ascending numeric data is that every adjacent pair satisfies `a[i] <= a[i+1]`. For comparable keys, this implies all earlier values precede or equal later values. If elements are inserted, deleted or updated outside the prescribed API, verify that this invariant still holds.

### Demonstration 1 — sorting, stability and explicit keys

```python
records = [('B', 40), ('A', 20), ('C', 40), ('D', 10)]
ordered = sorted(records, key=lambda row: row[1])
print(ordered)
print(records)
print(records.sort(key=lambda row: row[1]))
print(records)
```

**Expected output:**

```text
[('D', 10), ('A', 20), ('B', 40), ('C', 40)]
[('B', 40), ('A', 20), ('C', 40), ('D', 10)]
None
[('D', 10), ('A', 20), ('B', 40), ('C', 40)]
```

The key function returns the second field (latency); the sort retains B before C because they have equal keys and B arrived first. `sorted()` creates a new list; `list.sort()` mutates the list. Neither makes deep copies of record objects. When a record is mutable and its key changes, the ordering of a previously sorted list may no longer be valid. Prefer immutable keys or remove and reinsert updated records under a controlled policy.

A CPython list stores references in a resizable contiguous array. Reading a position is constant-time in the usual model, while inserting near the beginning moves many references. Think of a shelf with numbered positions: finding the right location may be fast, but making space still requires shifting items. This distinction is central to using `bisect`.

## 4. Binary search and insertion boundaries

### 4.1 Why the search is logarithmic

Suppose we have eight sorted readings and want the first reading not smaller than 6:

```text
index:   0  1  2  3  4  5  6  7
value:   1  3  3  5  6  6  8  9
initial search interval [0, 8)
```

Use a half-open interval: the left index is included, the right index is excluded. At each step inspect `mid = (lo + hi) // 2`. If the middle value is smaller than the target, the desired boundary is after the middle; otherwise it is at or before the middle. Keep the candidate boundary within the shrinking interval until `lo == hi`.

| Step | lo | hi | mid | value | Next action |
|---|---:|---:|---:|---:|---|
| 1 | 0 | 8 | 4 | 6 | hi = 4 |
| 2 | 0 | 4 | 2 | 3 | lo = 3 |
| 3 | 3 | 4 | 3 | 5 | lo = 4 |
| End | 4 | 4 | — | — | return 4 |

This trace is a conceptual model for a lower-bound search, not a reimplementation assignment. Each iteration approximately halves the remaining interval. Doubling the input length requires roughly one extra comparison step. An interval of one million items requires around 20 narrowing steps, assuming random access and constant-cost comparisons. That is why a bisection search is O(log n); a scan is O(n). If the input is not sorted, narrowing the interval is unjustified and the result can be wrong without any exception.

### 4.2 The two boundary functions

`bisect_left(a, x, lo=0, hi=len(a), *, key=None)` returns the position before existing items with the same ordering key. `bisect_right` returns the position after them; `bisect` is its alias. The returned index can equal len(a), and does not by itself prove x occurs. Bisection uses less-than comparisons; it is designed for finding boundaries, not directly testing equality. For ordinary ascending integers:

- Left boundary L: all positions before L have values below x; all positions from L have values at least x.
- Right boundary R: positions before R contain values at most x; positions from R contain values above x.
- R - L counts occurrences of x.

### Demonstration 2 — duplicates, missing values and endpoints

```python
from bisect import bisect_left, bisect_right, bisect

values = [1, 3, 3, 5]
for target in (0, 3, 4, 8):
    left = bisect_left(values, target)
    right = bisect_right(values, target)
    found = left < len(values) and values[left] == target
    print(target, left, right, right - left, found)
print(bisect(values, 3))
print(bisect_left([], 3))
```

**Expected output:**

```text
0 0 0 0 False
3 1 3 2 True
4 3 3 0 False
8 4 4 0 False
3
0
```

Walk through target 4: index 3 points to value 5. An insertion there preserves ascending order, but a lookup of value 4 must report not found. The `left < len(values)` guard prevents indexing past the list. `and` short-circuits when the guard fails. If you need the actual matching record, also ensure your equality check matches the search key. A range of equal keys can contain distinct records.

### 4.3 Range queries without off-by-one mistakes

For a sorted sequence of comparable numbers, you can calculate the start and end indices for any of four interval conventions. For endpoints a and b with a <= b:

| Range | Start | End (exclusive) |
|---|---|---|
| [a,b] | bisect_left(a) | bisect_right(b) |
| [a,b) | bisect_left(a) | bisect_left(b) |
| (a,b] | bisect_right(a) | bisect_right(b) |
| (a,b) | bisect_right(a) | bisect_left(b) |

Use `max(0, end - start)` for an interval which can be empty with crossed boundaries (e.g. the open interval with equal endpoints). The notation in the table omits the sequence argument for readability. Reject inverted endpoints according to your application contract. Counting is cheaper than extracting a slice: a slice allocates a list of all selected references.

### Demonstration 3 — inclusive and half-open ranges

```python
from bisect import bisect_left, bisect_right

latencies = [10, 20, 20, 35, 50, 50, 100]
low, high = 20, 50
start = bisect_left(latencies, low)
end = bisect_right(latencies, high)
print(latencies[start:end], end - start)
end_exclusive = bisect_left(latencies, high)
print(latencies[start:end_exclusive], end_exclusive - start)
print(bisect_right(latencies, 50) - bisect_left(latencies, 50))
```

**Expected output:**

```text
[20, 20, 35, 50, 50] 5
[20, 20, 35] 3
2
```

In a log system, half-open timestamp intervals are useful because consecutive intervals can be adjacent without double-counting the boundary. Use the UTC-normalized timestamps from the preceding datetime lesson and a consistent precision policy; do not compare arbitrary local-time text lexicographically and assume chronological order.

### 4.4 Search within a subrange

`lo` and `hi` restrict the region searched. Use valid bounds `0 <= lo <= hi <= len(a)` and a region sorted by the same ordering rule. For an insertion into the whole list, the new value must also be consistent with elements outside that region. Do not use arbitrary boundaries just to accelerate a search.

### Demonstration 4 — bounded search and keyed records

```python
from bisect import bisect_left, bisect_right

numbers = [1, 3, 3, 3, 9]
print(bisect_left(numbers, 3, lo=2, hi=4))
print(bisect_right(numbers, 3, lo=2, hi=4))
records = [('a', 10), ('b', 30), ('c', 30), ('d', 90)]
get_latency = lambda row: row[1]
left = bisect_left(records, 30, key=get_latency)
right = bisect_right(records, 30, key=get_latency)
print(records[left:right])
```

**Expected output:**

```text
2
4
[('b', 30), ('c', 30)]
```

Notice the key argument: the search target is the number 30, not `('new', 30)`. The key is applied to records in the sequence, not to the target supplied to `bisect_left`/`bisect_right`. Search and insertion therefore have subtly different interfaces. The `key` parameter was introduced in Python 3.10. If a key is expensive, repeated searches can recompute it; consider precomputing an aligned list of keys, or using a pure cached key function when its argument and result semantics make caching appropriate. Keeping two lists aligned introduces a new consistency obligation. Do not optimize prematurely.

## 5. Maintaining a sorted list with insort

`insort_left` and `insort_right` search for the correct position and then insert into the list. `insort` is an alias of `insort_right`. All mutate the list and return None. With `key=`, the inserted record is transformed for the comparison step, then the original record is inserted. This differs from a search where the target is already in key space.

### Demonstration 5 — insertion and equal-key policy

```python
from bisect import insort_left, insort_right, insort

key = lambda row: row[1]
rows = [('A', 10), ('B', 20), ('C', 20)]
left_rows = rows.copy()
right_rows = rows.copy()
print(insort_left(left_rows, ('D', 20), key=key))
insort_right(right_rows, ('D', 20), key=key)
print(left_rows)
print(right_rows)
values = [1, 3, 3, 5]
insort(values, 3)
print(values)
```

**Expected output:**

```text
None
[('A', 10), ('D', 20), ('B', 20), ('C', 20)]
[('A', 10), ('B', 20), ('C', 20), ('D', 20)]
[1, 3, 3, 3, 5]
```

Right insertion retains arrival order among equal keys when all insertions use the same key and right-insertion policy. Left insertion makes the new record precede older equal-key records. Choose and document which is desired; don't infer stability merely from the word "sorted".

A binary search may use O(log n) comparisons, but inserting near the beginning of a list requires O(n) movement. With many unsorted arrivals, constructing a list by repeatedly inserting can have quadratic total work. If no query is needed until all data arrives, collecting the batch and sorting once is often simpler and more efficient. If the application is mostly read-only with occasional writes, a sorted list can be appropriate. If the data exceeds memory, a database or an external sorting strategy may be more suitable; that is outside this foundational lab.

### Demonstration 6 — a broken invariant can give a plausible answer

```python
from bisect import bisect_left, insort

bad = [5, 1, 3]
print(bisect_left(bad, 4))
print(bad == sorted(bad))
fixed = sorted(bad)
insort(fixed, 4)
print(fixed)
```

**Expected output:**

```text
3
False
[1, 3, 4, 5]
```

The first result is an illustrative CPython 3.13 result on invalid input, not a portable guarantee. It is not a valid insertion position for global ascending order because the input was unsorted. The API does not validate sorting. Validate or establish the invariant once at the correct boundary; checking it before every lookup defeats much of the efficiency benefit. In a trusted internal structure, prevent outside mutation and use tests to ensure updates preserve order. Avoid asserting a requirement on external input: optimized Python can remove `assert` statements.

## 6. Heap fundamentals: a partially ordered collection

A min-heap is a complete binary-tree-shaped ordering represented by a list. Its invariant is that every parent is no greater than each of its existing children (assuming consistent comparisons). Consequently the minimum is at index 0. It need not be followed by the second-smallest element.

```text
One valid heap list: [1, 4, 2, 9, 7, 5, 3]

                       1 (index 0)
                    /               \
               4 (1)                 2 (2)
              /     \               /     \
           9 (3)   7 (4)          5 (5)   3 (6)
```

Every parent is no larger than its children, but index 1 contains 4 while index 2 contains 2. A sorted list would have 2 at index 1. Heap order is weaker than global sorted order, which makes incremental changes cheaper.

For zero-based index i, the children are at `2*i + 1` and `2*i + 2`, provided those indices exist. A non-root node has parent `(i-1)//2`. A heap with seven elements has three levels; adding enough elements to double the size adds about one level. The list holds references, not explicit pointer-linked tree nodes. This is a conceptual explanation of the representation used by heapq; complete implementation and proofs are deferred to DSA.

### 6.1 Basic operations

| API (Python 3.13) | Behavior | Usual cost |
|---|---|---|
| `heapify(a)` | Rearranges an existing list in place to satisfy the heap invariant; returns None | O(n) |
| `heappush(h, x)` | Inserts x; restores heap order; returns None | O(log n), amortized list growth |
| `heappop(h)` | Removes and returns the smallest value; raises IndexError on an empty heap | O(log n), usual amortized list costs |
| `h[0]` | Reads the root without removing it; empty heap raises IndexError | O(1) |
| `heappushpop(h, x)` | Inserts and extracts the smallest in one combined operation | O(log n) worst-case; can be O(1) |
| `heapreplace(h, x)` | Extracts the old root and inserts x; requires nonempty heap | O(log n) |

These are costs in the usual random-access model with constant-cost comparisons; resizing, user-defined comparison code and payload size affect real costs. The module does not provide a `key=` argument for push/pop operations. Decorate entries as tuples when you need custom ordering.

### 6.2 How operations restore order

On insertion, append the new element and move it toward the root until it no longer violates the parent relation. On removal, save the root, fill the gap with an element from the end, and restore order along a path through the tree. CPython may implement these movements with optimized variations; the conceptual invariant is the important contract. Only a path of logarithmic height needs adjustment, not every element. Building a heap bottom-up with heapify is linear in the number of elements because most nodes are near the leaves, not because each element is processed in constant time by a repeated push. The linear-time bound is a documented property; its full proof is deferred.

### Demonstration 7 — heapify, push and pop

```python
from heapq import heapify, heappush, heappop

values = [9, 2, 7, 1, 5]
print(heapify(values))
print(values[0])
heappush(values, 0)
print(values[0], len(values))
output = []
while values:
    output.append(heappop(values))
print(output)
print(values)
try:
    heappop(values)
except IndexError:
    print('empty heap')
```

**Expected output:**

```text
None
1
0 6
[0, 1, 2, 5, 7, 9]
[]
empty heap
```

The precise arrangement of non-root elements is not an API guarantee, so the example checks root and extraction order rather than an arbitrary internal layout. Repeated pops consume the heap. If you need to preserve it, operate on a shallow copy of the list; this copies references, not arbitrary mutable payloads. Do not remove an arbitrary element or assign to a random index and assume the heap property survives. For a plain batch that only needs sorting once, use `sorted()` instead of heapifying and popping every element.

### 6.3 Validate a heap invariant when debugging

For ordinary integer entries a useful test is `all(h[(i-1)//2] <= h[i] for i in range(1, len(h)))`. It checks each parent-child pair in O(n) time. For generic items supporting only `<`, express the equivalent as `not h[i] < h[(i-1)//2]` under a consistent ordering relation. Do not run a full scan after every production operation unless the correctness trade-off justifies the cost. Use it in bounded test fixtures and during debugging.

## 7. Priority queues and deterministic ties

A FIFO queue processes work in arrival order. A priority queue processes the work with the highest precedence first, even if it arrived later. Define the sign of priority explicitly: in the following example smaller numbers mean more urgent. A heap is not automatically stable: two equal-priority elements may be returned in an order that is not arrival order, or comparison may reach an incomparable payload.

### Demonstration 8 — the tuple tie-breaking problem and its solution

```python
from heapq import heappush, heappop
from itertools import count

# Deliberately fail in a disposable heap; discard after comparison failure.
try:
    broken = []
    heappush(broken, (1, {'job': 'a'}))
    heappush(broken, (1, {'job': 'b'}))
except TypeError:
    print('payloads cannot be ordered')

sequence = count()
pending = []
for priority, label in [(2, 'A'), (1, 'B'), (1, 'C'), (3, 'D')]:
    heappush(pending, (priority, next(sequence), {'job': label}))
while pending:
    priority, _, payload = heappop(pending)
    print(priority, payload['job'])
```

**Expected output:**

```text
payloads cannot be ordered
1 B
1 C
2 A
3 D
```

`count()` is a standard-library iterator. Calling `next()` supplies the next integer; the full iterator toolkit is taught next. Here the unique sequence number prevents comparisons reaching the dictionaries and preserves first-arrived order for equal priorities. The sequence is local to this queue, not a globally unique distributed ID. Using `id(payload)` as a tie-breaker would not encode arrival order. Do not assume a failed push is atomic: comparison errors can occur after list mutation. Discard or rebuild from validated source, rather than continuing to use a potentially invalid heap. The example deliberately bounds the failure to an isolated scratch list.

### 7.1 Priority queues are not complete schedulers

The queue decides which pending item to extract next. It does not run the job, guarantee execution, interrupt work already running, ensure fairness or persist work across restarts. High-priority arrivals can indefinitely delay lower-priority work (starvation). Changing priority in place can violate the heap invariant. Production designs need cancellation, retry, timeouts, fairness and synchronization policies. Lazy invalidation with tombstones and periodic rebuilding is one possible design, but stale entries can grow; indexed heaps and advanced scheduling belong to DSA and concurrency. The guided lab deliberately uses a bounded single-threaded batch, not a long-running scheduler.

`queue.PriorityQueue` is a separate synchronized class for threaded producer/consumer workflows; it has queue operations rather than direct heap access. Do not infer a thread-safe composite operation from the use of heapq or the GIL. `bisect` on a shared, concurrently mutated list is also unsafe without appropriate synchronization. Learn the concurrency primitives in Module 19 before building those systems. A local heap is not a durable message broker.

### 7.2 Max-heap compatibility

Python 3.13 exposes min-heap push/pop APIs. For numeric priority, use negated values if larger original numbers must come first; keep a separate increasing sequence for FIFO ties. In Python 3.14, public `heapify_max`, `heappush_max`, `heappop_max`, `heappushpop_max` and `heapreplace_max` are available. Do not call private underscore-prefixed functions or assume these public functions exist on Python 3.13. Negation is meaningful for suitable numeric values, not general strings or objects; it does not fix NaN ordering. In a max-heap with tuple entries, decide how tie keys must be signed so the desired tie order is preserved.

### Demonstration 9 — largest numeric priority first on Python 3.13

```python
from heapq import heappush, heappop

heap = []
for sequence, (priority, label) in enumerate([(10, 'A'), (30, 'B'), (30, 'C')]):
    heappush(heap, (-priority, sequence, label))
while heap:
    negative, _, label = heappop(heap)
    print(-negative, label)
```

**Expected output:**

```text
30 B
30 C
10 A
```

Negating priority transforms larger original values into smaller comparison keys. Leaving sequence positive means smaller (earlier) sequence wins when priority is equal. The output reverses the sign only once, at the boundary where original priority is needed.

## 8. Combined operations and bounded top-k

The distinction between push-pop and replace matters when retaining a limited set of candidates. Start with `[10, 20, 30]`, a valid min-heap. If a new candidate is 5, it should not displace an existing larger value when the goal is largest three.

### Demonstration 10 — heappushpop versus heapreplace

```python
from heapq import heappushpop, heapreplace

first = [10, 20, 30]
second = first.copy()
print(heappushpop(first, 5), sorted(first))
print(heapreplace(second, 5), sorted(second))
print(heappushpop(first, 40), sorted(first))
empty = []
print(heappushpop(empty, 99), empty)
try:
    heapreplace(empty, 99)
except IndexError:
    print('replace requires an old root')
```

**Expected output:**

```text
5 [10, 20, 30]
10 [5, 20, 30]
10 [20, 30, 40]
99 []
replace requires an old root
```

`heappushpop` returns the smaller of the candidate and the old root (with equivalent-key identity details not important here); the larger stays. `heapreplace` unconditionally removes the old root, even if the new item is worse. Use the latter when a prior comparison proves the new candidate should be retained, or when replacement is required by the algorithm.

### 8.1 Why largest k uses a min-heap

For the top three largest readings, the weakest currently retained candidate is the smallest one. It is precisely the value that a min-heap exposes at the root. When the heap is full, compare each new value with that root. If the value is larger, replace the weakest candidate. Otherwise ignore the new value. The heap never grows beyond k. Sort only the final k results if a ranked presentation is required.

| Arrival | Retained candidates shown sorted | Action |
|---:|---|---|
| 5 | 5 | fill |
| 1 | 1, 5 | fill |
| 9 | 1, 5, 9 | fill |
| 4 | 4, 5, 9 | replace 1 |
| 12 | 5, 9, 12 | replace 4 |
| 3 | 5, 9, 12 | ignore |

This table shows sorted candidates for human inspection, not the actual heap layout. The invariant is: after processing t items, the heap retains the min(k,t) largest seen values, including duplicates. This follows by induction intuition: the weakest retained value is a threshold; no discarded value can improve the current set unless it exceeds that threshold. When equal scores have identity, specify the tie rule. The guided lab will prefer earlier arrival among equal scores. A unique sequence in the ranking tuple makes that policy unambiguous.

### Demonstration 11 — bounded top-k from an iterable

```python
from heapq import heappush, heapreplace


def largest_k(values, k):
    if type(k) is not int:
        raise TypeError('k must be an integer')
    if not 0 <= k <= 1000:
        raise ValueError('k outside learning budget')
    if k == 0:
        return []  # policy: do not consume input
    heap = []
    for value in values:
        if type(value) is not int or not -1000000 <= value <= 1000000:
            raise ValueError('expected a bounded integer')
        if len(heap) < k:
            heappush(heap, value)
        elif value > heap[0]:
            heapreplace(heap, value)
    return sorted(heap, reverse=True)


print(largest_k(iter([5, 1, 9, 4, 12, 3]), 3))
print(largest_k([7, 7, 2, 7], 2))
print(largest_k([], 3))
print(largest_k([3, 1], 4))
print(largest_k([3, 1], 0))
```

**Expected output:**

```text
[12, 9, 5]
[7, 7]
[]
[3, 1]
[]
```

This is a small teaching function for finite trusted iterables of bounded integers. It does not enforce a total item/time budget, so do not pass an infinite or blocking source. The caller must bound untrusted input before passing it, including line sizes and total work. It returns before reading input when k is zero; this is a deliberate API decision, not a universal requirement. If a caller needs validation even when no values are retained, use a different contract. Negative k is rejected rather than relying on surprising slice semantics. Extra space is O(min(k,n)) references plus the final output; input storage is separate. For k at least 1, total work is O(n log(k+1)) plus O(min(k,n) log(min(k,n)+1)) to rank the retained items. When k=1, the algorithm is linear. If k grows with n, the benefit decreases. A bounded item count does not guarantee a bounded byte count for arbitrary objects; the integers here are bounded in magnitude.

## 9. Other sorted collection utilities

### 9.1 min, max, sorted, nlargest and nsmallest

`min` and `max` find one extreme by scanning an iterable. Use `default=` for an empty iterable when a sentinel is meaningful; otherwise empty input raises ValueError. Both accept `key=`. `sorted` gives the full order; `heapq.nlargest(k, iterable, key=None)` and `nsmallest` give a ranked list containing at most k values, using the supplied ranking key. For small k relative to n, selection often avoids unnecessary work and memory compared with sorting everything; when k is large, full sorting may be faster. The implementation can choose special cases, so don't claim it always maintains a heap. For repeated extreme extraction from a changing set of values, retain a heap instead of recomputing the selection each time.

### Demonstration 12 — select with a record key

```python
from heapq import nlargest, nsmallest

rows = [('A', 80), ('B', 10), ('C', 80), ('D', 40)]
key = lambda row: row[1]
print(min(rows, key=key))
print(max(rows, key=key))
print(nlargest(2, rows, key=key))
print(nsmallest(2, rows, key=key))
print(nlargest(0, rows, key=key))
print(min([], default=None))
```

**Expected output:**

```text
('B', 10)
('A', 80)
[('A', 80), ('C', 80)]
[('B', 10), ('D', 40)]
[]
None
```

For nonnegative k, the selection functions have the same ranked results as the appropriate stable sorted slice for ordinary consistent keys. If you need domain-specific secondary ordering, specify it explicitly in the key. Do not confuse "top 10" with "all values tied at the tenth score": the former retains at most 10, the latter can require an unbounded result unless the application defines a limit.

### 9.2 Merging already sorted streams

If multiple input streams are individually sorted, `heapq.merge(*iterables, key=None, reverse=False)` yields a merged ordered iterator. It consumes inputs lazily, keeping a frontier of active streams instead of first materializing everything. It cannot sort arbitrary unsorted sources. With `reverse=True`, each input must already be descending. For m active streams and N total items, typical merge work is O(N log(m+1)) with O(m) frontier state, excluding input/output buffering, assuming constant-cost comparisons. If you wrap the result in `list`, you allocate storage for all N outputs, losing the incremental output benefit.

### Demonstration 13 — merge timestamps represented as integer seconds

```python
from heapq import merge

first = [(1, 'A'), (5, 'B'), (8, 'C')]
second = [(2, 'D'), (5, 'E'), (9, 'F')]
merged = merge(first, second, key=lambda row: row[0])
print(next(merged))
print(list(merged))
print(list(merge([8, 3], [7, 1], reverse=True)))
```

**Expected output:**

```text
(1, 'A')
[(2, 'D'), (5, 'B'), (5, 'E'), (8, 'C'), (9, 'F')]
[8, 7, 3, 1]
```

The first call consumes one output; the second call consumes only what remains. Equal-key stream ordering shown here is observed in CPython 3.13; if your application requires an explicit cross-stream tie contract, use a composite key including the stream index and sequence as in Exercise D. These lists are in memory and the example is small. With file inputs, the caller must keep open file handles alive throughout iteration, validate ordering and bound record sizes. Use context-managed ownership from Module 06 and streaming rules from Module 07. A late out-of-order record may invalidate prior emitted results; choose an explicit source contract or stage output if failure must not publish a partial result. Do not assume merge closes resources owned by the caller.

## 10. Complexity, trade-offs and measurement

### 10.1 Operation selection table

Let n be stored items, k the requested selection size and m the number of merged streams. Costs assume comparable constant-size keys and random access where relevant; they describe growth, not exact machine timings.

| Requirement | Candidate | Work / storage considerations |
|---|---|---|
| One exact-key lookup | dict or set | Average constant-time hash lookup under usual conditions; no ordered range search. |
| One minimum or maximum | `min`/`max` | O(n) scan; O(1) extra references. |
| Full ranking | `sorted` | O(n log n) worst-case comparison work; adaptive to existing order; new list plus sorting workspace. |
| Repeated range boundaries | `bisect` on sorted list | O(log n) per search; count without slicing. |
| Insert into sorted list | `insort` | O(log n) comparisons, O(n) movement worst-case. |
| Build heap in one batch | `heapify` | O(n) time; mutates input list. |
| Repeated priority extraction | `heapq` | O(log n) usual per push/pop; O(n) stored references for n pending entries. |
| Top-k from finite stream | small heap | O(n log(k+1)) usual worst-case; O(min(n,k)) candidates. |
| Merge pre-sorted streams | `merge` | Typical O(n log(m+1)) time; O(m) frontier plus buffers. |
| First-in-first-out | `collections.deque` | O(1) usual append/popleft; priority ordering not supplied. |

For a tiny dataset, a simple list and sort may be faster to implement and maintain. For repeated queries, amortize preprocessing over the actual query count. For a changing dataset with frequent arbitrary removals and range queries, list insertion may be a bottleneck and heaps do not solve the arbitrary removal problem. A specialized ordered index (third-party sorted container or database) can be appropriate after evaluating its correctness, maintenance and dependency costs. No third-party library is necessary here.

### Demonstration 14 — bounded timing experiment

```python
from bisect import bisect_left
from heapq import nlargest
from timeit import repeat

values = list(range(10000))
target = 9999

def scan():
    return next(i for i, value in enumerate(values) if value >= target)

def search():
    return bisect_left(values, target)

def heap_selection():
    return nlargest(10, values)

def full_selection():
    return sorted(values, reverse=True)[:10]

print(scan() == search(), heap_selection() == full_selection())
for name, operation in [('scan', scan), ('bisect', search),
                        ('heap top-k', heap_selection), ('sort top-k', full_selection)]:
    samples = repeat(operation, number=20, repeat=3)
    print(name, round(min(samples) * 1_000_000 / 20, 2), 'us/call')
```

**Expected output properties:** First line is `True True`; four lines follow with names, nonnegative measured durations, and `us/call`. Do not expect particular timing numbers or ratios.

The same fixed input is used for both operations in each comparison. Setup and correctness checks are outside the timed operation. The first comparison assumes already sorted data; it excludes sorting costs. The second uses a sorted ascending input, which can favor Python's adaptive sort and cause many top-k candidate replacements. Repeat the experiment with shuffled input, larger k and varied n in a bounded scratch workload. Record environment, sizes, repeats and observed values. Do not extrapolate a microbenchmark to production throughput or assert that heap selection is always faster. Use the `timeit` lessons for measurement technique; full profiling belongs to Module 21. No timing-based pass/fail threshold is imposed. Stop if your environment is overloaded.

## 11. Guided practical lab — bounded service-job report

### 11.1 Problem, objectives and contract

A local operations team needs a small report on a finite batch of inference jobs: how many latencies fall in a selected interval, which job labels would be served first by priority, and which k jobs have the largest observed latency. This is a simulation using synthetic records; it does not execute jobs or contact a model endpoint. It teaches three distinct uses of ordered structures in one coherent workflow, not a claim that three separate indexes are always necessary.

**Level:** Intermediate. **Prerequisites:** Sections 2–10, functions, loops, tuple comparison, exceptions and basic unittest (Module 09 preview if necessary). **Tools:** CPython 3.13, bisect, heapq, unittest. No installation, paid services or real data.

Input iterable contains tuples `(label, priority, latency_ms)` with exactly three fields:

| Field | Contract |
|---|---|
| label | Exact str, 1–32 ASCII alphanumeric, hyphen or underscore characters. Duplicate labels permitted; each record occurrence is independent. |
| priority | Exact int, 0–9 inclusive; smaller is served first. |
| latency_ms | Exact int, 0–1,000,000 inclusive; milliseconds. |
| low, high | Exact integers in same latency range; low <= high. Range count is inclusive. |
| k | Exact int, 0–100 inclusive; output may contain fewer than k jobs. |
| batch size | At most 1,000 records; consume at most one additional record to detect excess. |

**Failure policy:** Fail fast on malformed records or configuration; no partial report is returned. Input iteration exceptions propagate. This does not undo external effects caused by an input iterator; only use controlled local iterables. This is a report builder, not a transaction engine. It does not close caller-owned iterators or files. All internal lists are local; they are released when references are no longer retained, subject to Python object lifetime. No external state is changed. A blocking iterator is outside the contract. Upstream file/JSON readers must bound bytes before creating records. Values are checked before insertion to avoid inconsistent comparison semantics. Booleans, nonnumeric values and invalid labels are rejected rather than silently coerced.

Output is a dictionary containing `total`, `in_range`, `priority_order` (tuple of labels), and `slowest` (tuple of `(label, latency_ms)` pairs). Priority ties use earlier input position. Slowest ties also prefer earlier input position. Duplicate labels are not deduplicated. The output is a new mutable dictionary with immutable nested tuple/int/string values. Mutating it cannot modify internal processing state. No persistence or serialization is required.

### 11.2 Architecture and reasoning

```text
bounded finite source
        |
validate configuration -> validate each record -> reject entire report on failure
        |
        +-- sorted latency list (insort_right) --> boundary count
        +-- min-heap (priority, sequence, label) --> pop in dispatch order
        +-- min-heap (latency, -sequence, label), at most k --> rank final candidates
        |
assemble result (only on success)
```

The priority heap uses positive sequence because earlier sequence should compare smaller. The top-k heap uses negative sequence because its root is the weakest candidate: at equal latency, later arrival has a smaller negative number, so it is displaced before an earlier arrival. When sorting descending for the final result, earlier arrival wins. Sequence uniquely breaks ties, so payload fields never determine ranking. This sign distinction is an important engineering detail, and the tests must cover it.

The design retains the full sorted latency list and all pending jobs for the teaching objectives; therefore total extra memory is O(n + k), not O(k). The top-k component alone uses at most k entries. An efficient offline implementation would collect and sort latencies once and might build the dispatch heap with heapify; here incremental insertion demonstrates the library. Worst-case sorted insertion work is O(n²), priority processing is O(n log(n+1)), and selection is O(n log(k+1)) when k is positive. With n capped at 1,000, the exercise is small; no production capacity is implied. A separate read-mostly index could avoid rebuilding for repeated queries. If only one interval count is needed, a single scan without a sorted list is simpler.

### 11.3 Implementation — save as `job_report.py`

Create this temporary script in your scratch directory. Read the code before executing it. Each public parameter and record is validated independently of assertions. Helper functions are small, deterministic, and testable. Type hints are deliberately omitted to keep focus on collection behavior; formal interface typing belongs to Module 11.

```python
from bisect import bisect_left, bisect_right, insort_right
from heapq import heappush, heappop, heapreplace

MAX_RECORDS = 1000
MAX_LATENCY = 1_000_000
MAX_K = 100


def bounded_int(value, low, high, field):
    if type(value) is not int:
        raise TypeError(f'{field} must be an integer')
    if not low <= value <= high:
        raise ValueError(f'{field} outside allowed range')
    return value


def validate_record(record):
    if type(record) is not tuple or len(record) != 3:
        raise ValueError('record must be a three-field tuple')
    label, priority, latency = record
    if (type(label) is not str or not 1 <= len(label) <= 32
            or not label.isascii()
            or not all(c.isalnum() or c in '-_' for c in label)):
        raise ValueError('invalid label')
    bounded_int(priority, 0, 9, 'priority')
    bounded_int(latency, 0, MAX_LATENCY, 'latency')
    return label, priority, latency


def analyze_jobs(records, low, high, k):
    bounded_int(low, 0, MAX_LATENCY, 'low')
    bounded_int(high, 0, MAX_LATENCY, 'high')
    bounded_int(k, 0, MAX_K, 'k')
    if low > high:
        raise ValueError('low must not exceed high')

    ordered_latencies = []
    pending = []
    best = []
    total = 0
    for sequence, record in enumerate(records):
        if sequence >= MAX_RECORDS:
            raise ValueError('batch exceeds record limit')
        label, priority, latency = validate_record(record)
        insort_right(ordered_latencies, latency)
        heappush(pending, (priority, sequence, label))
        candidate = (latency, -sequence, label)
        if k:
            if len(best) < k:
                heappush(best, candidate)
            elif candidate > best[0]:
                heapreplace(best, candidate)
        total += 1

    start = bisect_left(ordered_latencies, low)
    end = bisect_right(ordered_latencies, high)
    dispatch = []
    while pending:
        _, _, label = heappop(pending)
        dispatch.append(label)
    slowest = tuple((label, latency)
                    for latency, _, label in sorted(best, reverse=True))
    return {'total': total, 'in_range': end - start,
            'priority_order': tuple(dispatch), 'slowest': slowest}


if __name__ == '__main__':
    jobs = [('A', 2, 80), ('B', 1, 120), ('C', 1, 120),
            ('D', 0, 50), ('E', 3, 200)]
    report = analyze_jobs(jobs, 80, 120, 3)
    for name, value in report.items():
        print(name, value)
```

**Expected output:**

```text
total 5
in_range 3
priority_order ('D', 'B', 'C', 'A', 'E')
slowest (('E', 200), ('B', 120), ('C', 120))
```

### 11.4 Execution trace

Predict the state after every record before checking this table. The latency list is shown in its actual sorted order; heap candidates are shown in ranked order for readability rather than internal layout.

| Record | Sorted latencies | Slowest 3 so far | Pending root label |
|---|---|---|---|
| A | 80 | A | A |
| B | 80, 120 | B, A | B |
| C | 80, 120, 120 | B, C, A | B |
| D | 50, 80, 120, 120 | B, C, A | D |
| E | 50, 80, 120, 120, 200 | E, B, C | D |

The lower boundary for 80 is index 1; the upper boundary for 120 is index 4, so the inclusive count is 4 - 1 = 3. Priority ordering: D has priority 0, B and C priority 1 in arrival order, then A priority 2 and E priority 3. Top-k selection differs from priority order because latency is a different key.

### 11.5 Automated tests — save as `test_job_report.py`

The `unittest.TestCase` subclass is just a small preview of Module 09's automated testing framework. `self.assertEqual` and `self.assertRaises` are test methods, not optimized-away Python `assert` statements. These tests use independent expected outputs, check boundaries, and exercise a failure without weakening the original contract.

```python
import unittest
from job_report import analyze_jobs, MAX_RECORDS


class ReportTests(unittest.TestCase):
    def test_example(self):
        rows = [('A', 2, 80), ('B', 1, 120), ('C', 1, 120),
                ('D', 0, 50), ('E', 3, 200)]
        self.assertEqual(analyze_jobs(rows, 80, 120, 3), {
            'total': 5, 'in_range': 3,
            'priority_order': ('D', 'B', 'C', 'A', 'E'),
            'slowest': (('E', 200), ('B', 120), ('C', 120))})

    def test_empty(self):
        self.assertEqual(analyze_jobs([], 0, 0, 3), {
            'total': 0, 'in_range': 0, 'priority_order': (), 'slowest': ()})

    def test_equal_bounds_and_duplicates(self):
        result = analyze_jobs([('x', 1, 0), ('x', 1, 0), ('y', 2, 1)], 0, 0, 8)
        self.assertEqual(result['in_range'], 2)
        self.assertEqual(result['priority_order'], ('x', 'x', 'y'))
        self.assertEqual(result['slowest'], (('y', 1), ('x', 0), ('x', 0)))

    def test_priority_tie_fifo(self):
        rows = [('Z', 1, 10), ('A', 1, 20), ('Q', 0, 10)]
        self.assertEqual(analyze_jobs(rows, 0, 50, 2)['priority_order'], ('Q', 'Z', 'A'))

    def test_top_tie_at_cutoff(self):
        rows = [('Z', 2, 10), ('A', 2, 10), ('M', 2, 10)]
        self.assertEqual(analyze_jobs(rows, 0, 20, 2)['slowest'], (('Z', 10), ('A', 10)))

    def test_replace_later_tie_first(self):
        rows = [('A', 2, 10), ('B', 2, 10), ('C', 2, 11)]
        self.assertEqual(analyze_jobs(rows, 0, 20, 2)['slowest'], (('C', 11), ('A', 10)))

    def test_no_unconditional_replacement(self):
        rows = [('A', 1, 100), ('B', 1, 1)]
        self.assertEqual(analyze_jobs(rows, 0, 100, 1)['slowest'], (('A', 100),))

    def test_zero_k_still_validates_and_counts(self):
        self.assertEqual(analyze_jobs([('a', 0, 0)], 0, 0, 0), {
            'total': 1, 'in_range': 1, 'priority_order': ('a',), 'slowest': ()})
        with self.assertRaises(TypeError):
            analyze_jobs([('a', True, 0)], 0, 0, 0)

    def test_inverted_and_invalid_config(self):
        for low, high, k in [(2, 1, 1), (-1, 1, 1), (0, 1000001, 1), (0, 1, -1), (0, 1, 101)]:
            with self.subTest(low=low, high=high, k=k):
                with self.assertRaises(ValueError):
                    analyze_jobs([], low, high, k)
        for args in [(False, 1, 1), (0, '1', 1), (0, 1, 1.0)]:
            with self.assertRaises(TypeError):
                analyze_jobs([], *args)

    def test_invalid_rows(self):
        for row in [[], ('a', 0), ('a b', 0, 0), ('', 0, 0), ('é', 0, 0),
                    ('a'*33, 0, 0), ('a', 10, 0), ('a', 0, -1), ('a', 0, 1000001)]:
            with self.subTest(row=row):
                with self.assertRaises(ValueError):
                    analyze_jobs([row], 0, 10, 1)
        for row in [('a', True, 1), ('a', 0, float('nan')), ('a', '1', 0)]:
            with self.assertRaises(TypeError):
                analyze_jobs([row], 0, 10, 1)

    def test_cap_and_exact_consumption(self):
        rows = [('x', 0, 1)] * MAX_RECORDS
        self.assertEqual(analyze_jobs(rows, 0, 1, 1)['total'], MAX_RECORDS)
        consumed = []
        def too_many():
            for i in range(MAX_RECORDS + 2):
                consumed.append(i)
                yield ('x', 0, 1)
        with self.assertRaises(ValueError):
            analyze_jobs(too_many(), 0, 1, 1)
        self.assertEqual(len(consumed), MAX_RECORDS + 1)

    def test_source_failure_and_isolation(self):
        def broken():
            yield ('a', 0, 1)
            raise RuntimeError('synthetic source failure')
        with self.assertRaises(RuntimeError):
            analyze_jobs(broken(), 0, 1, 1)
        self.assertEqual(analyze_jobs([], 0, 1, 1)['total'], 0)

    def test_source_not_mutated(self):
        rows = [('x', 9, 1000000), ('y', 0, 0)]
        before = rows.copy()
        report = analyze_jobs(iter(rows), 0, 1000000, 100)
        self.assertEqual(rows, before)
        self.assertEqual(report['in_range'], 2)
        self.assertEqual(report['slowest'], (('x', 1000000), ('y', 0)))

    def test_invalid_configuration_does_not_consume(self):
        def source():
            raise RuntimeError('must not consume')
            yield ('a', 0, 0)
        with self.assertRaises(ValueError):
            analyze_jobs(source(), 5, 4, 1)


if __name__ == '__main__':
    unittest.main()
```

Run `python job_report.py`, `python -m unittest -v test_job_report`, and `python -O -m unittest -v test_job_report` from the scratch directory. Expected: 14 test methods pass in each test invocation. Actual times vary; record the actual transcript and interpreter version. The same tests in optimized mode verify that validation is not implemented with removable assertions. A successful test suite is evidence for those tested cases, not proof of all possible behaviors.

### 11.6 Guided modifications (do yourself)

1. Change the interval to `[120, 120]` and predict the count before running. Change k to zero and confirm that invalid input still fails.
2. Add an earlier low-priority job and a later urgent job with equal latency. Trace both heaps separately; explain why the ranking keys differ.
3. Construct a deliberately incorrect temporary copy that uses `bisect_left` for the upper inclusive boundary. Run the original tests and identify the failure. Restore the correct implementation and rerun. Do not alter expected results to make incorrect code pass.
4. Write a plain reference implementation on paper: scan to count range, sort indexed records by `(priority, index)` for dispatch, sort by `(-latency, index)` for the top-k list. Compare its result with the guided utility on small synthetic batches. This is a verification approach, not an independent exercise solution.
5. Record input assumptions, output, errors, commands and any unexpected findings. Remove only the scratch files you created when finished, or retain them as your learning evidence. Do not delete original course files.

**Acceptance:** All 14 test methods pass without edits in both modes; you independently add at least three meaningful cases (one tie at the cutoff, one input-boundary or malformed-record case, one empty or zero-limit case different from the provided fixtures). Verify no partial report is returned on failure and source list is unchanged. Explain the memory bound accurately. The lab passes only after you can reproduce the key logic without AI assistance. No production-readiness claim is made.

## 12. Independent coding exercises — no complete solutions

Use the same Python baseline and scratch directory as Section 2. Each exercise is an independent assessment, not a copy of the guided report. Write the contract and tests before coding. Attempt without AI, then use the hints progressively only when stuck. All data is synthetic; no file, network, clock or system-state modification is required. Use bounded, nonblocking inputs; if an unexpected failure occurs, stop and inspect the smallest reproducible case. For every exercise, record Python version, command, fixtures, expected and actual outcomes, test results, limitations, and a short explanation of complexity. Keep all scratch artifacts outside the canonical tree. No independent solution is supplied here.

### Exercise A — sorted temperature index (beginner)

**Purpose:** Apply sorted insertion, duplicate boundaries and inclusive/exclusive counts. **Theory:** Sections 3–5. **Prerequisites:** list methods and function contracts. **Tools:** `bisect`, standard library test tools.

Implement `temperature_counts(readings, low, high)` for a finite list of at most 100 integers from -100 to 100, representing whole degrees Celsius. Both endpoints must be exact integers in that range and low must not exceed high. Reject booleans, malformed values or excessive list length. Return a tuple `(ordered, inclusive_count, half_open_count)` where ordered is a tuple sorted ascending, inclusive includes both endpoints, and half-open excludes high. Do not mutate the input. Build the ordered collection with insertion rather than sorting the whole list for this exercise. Once it is built, do not scan it to compute either count.

Example: `[4, -2, 4, 9, 0]`, low=0, high=4 → `((-2, 0, 4, 4, 9), 3, 1)`.

**Decompose:** validation → sorted index → boundary queries → immutable snapshot. **Trace:** predict the ordered list after each insertion. **Hints:** (1) two boundary functions differ at duplicates; (2) the upper boundary choice controls inclusion; (3) subtract indices, do not count a materialized slice.

| Case | Expected behavior |
|---|---|
| Empty readings | Empty tuple, both counts zero |
| `[4, 4]`, low=high=4 | Inclusive 2, half-open 0 |
| `[1, 3]`, low=4, high=5 | Both zero |
| Invalid type, inverted range, 101 items | Documented TypeError or ValueError; no output |
| Reverse-ordered input | Sorted tuple, original unchanged |

**Deliverables:** implementation, dry run, at least six automated tests including one nonmutation check and one explicit failure. **Acceptance:** expected outputs match, counts match a scan oracle, and you explain why construction is O(n²) worst-case even though each lookup is O(log n). Explain whether sorting once would be better for a static dataset. No external resources to release; clean up only learner-created scratch scripts when done.

### Exercise B — stable urgency dispatcher (intermediate)

**Purpose:** Learn priority extraction, stable ties and validation before comparison. **Theory:** Sections 6–7. **Prerequisites:** tuples, loops, exceptions. **Tools:** `heapq`, `unittest`.

Implement a single-threaded function `dispatch(tasks, limit)` returning at most `limit` task labels in priority order. Input is a finite list of up to 200 tuples `(urgency, label)`, with integer urgency 0–100 (larger is more urgent) and exact nonempty ASCII alphanumeric label of length 1–20. Labels may repeat. Limit is an exact integer 0–200. Validate all inputs even when limit is zero. Reject invalid records and configuration. Use the Python 3.13 min-heap APIs, negation of numeric urgency and arrival-order tie-breaking. Do not mutate the input. No task is actually executed.

Example: `[(8,'a'),(9,'b'),(9,'c'),(1,'d')]`, limit=2 → `('b','c')`.

**Decompose:** validate input, encode ranking, build heap, extract limited results. **Trace:** include a table of root after each insertion. **Hints:** (1) smaller heap keys win; (2) earlier sequence should win equal urgency; (3) stop after min(limit, number of tasks) pops.

Tests must cover empty, zero, limit above count, equal urgency with reverse-alphabetical labels, duplicate labels, invalid urgency, malformed rows and Boolean limit. Include a regression for incorrect sign on priority and a regression for reversed ties. **Acceptance:** at least eight meaningful tests; correct results verified against a stable sort oracle; explain construction by pushes versus heapify and space O(n), not O(limit). Record validation and failure behavior; no concurrent, real-service or persistent queue use is allowed.

### Exercise C — bounded lowest-cost selector (intermediate/advanced)

**Purpose:** Transfer top-k reasoning to the opposite ranking direction. **Theory:** Sections 8–10. **Prerequisites:** negated numeric keys and tie rules. **Tools:** `heapq`.

Implement `cheapest_k(offers, k)` over a finite nonblocking iterable of at most 500 tuples `(label, cents)`, exact ASCII alphanumeric label 1–20 characters, exact integer cents 0–1,000,000. Use integer cents, not binary floats. k is an exact integer 0–50. The result is an ordered tuple of `(label, cents)` pairs, smallest cost first, earlier arrival first for equal cost. Duplicate labels permitted. Validate all observed inputs, including k=0. Consume at most 501 records to detect excess; reject an oversized iterable. No sorting of the complete dataset, no materialization of the input, and no retained list of all offers. The selection state may hold at most k entries. Do not perform a real purchase or use live financial information.

Example: `[('Z', 50), ('B', 20), ('A', 20), ('C', 10)]`, k=2 → `(('C', 10), ('B', 20))`.

**Decompose:** validate, design worst-retained candidate key, maintain heap, rank final candidates. **Hints:** (1) a min-heap can simulate largest-first comparison with negation; (2) at the same cost later arrivals are worse; (3) reason about which tuple should be smallest at the root before writing replacement logic. Do not simply reverse every component without considering the final ordering.

Tests: no offers, k=0 with valid and invalid rows, duplicates, all equal costs with k smaller than n, minimum and maximum cents, invalid types, oversize, iterator failure. Compare a range of small synthetic lists and k values with an ordinary sorted-slice oracle. **Acceptance:** at least eight test methods or equivalent documented cases; show no more than k entries are held during the run by instrumentation in your scratch implementation; explain O(k) extra selection storage versus input and output storage, and worst-case O(n log(k+1)) work for positive k. No throughput target. Stop and investigate if the input cannot terminate; this contract excludes blocking sources and is not a general deadline mechanism.

### Exercise D — incremental merge with ordering checks (advanced within scope)

**Purpose:** Combine ordering contracts and streaming reasoning. **Theory:** Sections 4, 9. **Prerequisites:** iterators at usage level, exceptions and resource ownership. **Tools:** `heapq.merge`, optional `unittest`.

Create a function that validates and merges up to three finite, individually ascending streams of `(timestamp_seconds, label)` records. Each stream has at most 100 records, timestamp is an exact integer 0–1,000,000, label exact ASCII alphanumeric str length 1–20. No real timestamps or log files are needed. Use key-based `merge`, keep at most one previous timestamp per stream for validation (plus the merge frontier), and expose an iterator that yields globally ordered records. A caller can consume results incrementally. At equal timestamps, preserve per-stream order and define tie order by stream argument order. For an explicit portable tie contract, decorate each validated record with its stream index and per-stream sequence, merge by the composite key `(timestamp, stream_index, sequence)`, then remove the decorations before yielding. State explicitly that late failure can occur after valid earlier output has already been yielded; do not promise all-or-nothing delivery. No caller-owned source closure is assumed. For this exercise the sources are finite in-memory iterables; do not open files inside the merging iterator. If generator syntax is unfamiliar, review Module 12 before attempting this optional advanced exercise.

Example: streams `[(1,'a'),(5,'b')]` and `[(2,'c'),(5,'d')]` → `[(1,'a'),(2,'c'),(5,'b'),(5,'d')]` when fully consumed.

**Decompose:** wrap each source in a validation iterator, compare timestamp with its previous value, enforce a per-stream item limit, pass wrappers to merge. **Hints:** (1) check order before yielding each record; (2) a generator runs when advanced, not simply when created; (3) test both early consumption and full consumption. Expected failures: malformed record, descending timestamp within one source, over-budget stream, invalid source count, source exception. Normal cases: empty streams, one stream, equal timestamps, different lengths. **Acceptance:** demonstrate lazy consumption with a small instrumented iterator and verify a late ordering failure by consuming until the failure, without claiming earlier output is rolled back. Explain O(m) frontier state and how wrapping with list changes storage to O(n). Use only local controlled inputs, and close any learner-owned resources separately.

## 13. Integrated mini-project — synthetic inference-job analysis CLI

This is a lesson-level independent mini-project specification, not a new canonical project folder or a completed implementation. It prepares you for the module's `Projects/01-standard-library-file-and-time-toolkit.md` and the stage-level log investigation and data-quality pipeline projects. Allow roughly 60–90 additional minutes after the guided work, adjusted according to mastery.

### 13.1 Problem and requirements

A simulated inference service records the submission order, urgency and latency of jobs. Build a local CLI that reports the number of jobs within a user-defined inclusive latency interval, the next few labels in dispatch order, and the slowest k jobs. The input is a synthetic UTF-8 CSV, not a production service log. Choose standard library utilities and keep parsing, validation, collection processing and CLI formatting separate. Reuse the earlier Module 07 CSV/CLI lessons rather than introducing a framework.

**Stack:** `csv`, `argparse`, `json`, `bisect`, `heapq`, `unittest`, `pathlib` and the Python interpreter. No external dependency. **Inputs:** an explicitly learner-created CSV file in a private scratch directory with exact header `label,priority,latency_ms`; contract and limits of Section 11. Use decimal ASCII digit text for numeric fields, then convert and validate; reject missing, extra or malformed fields, including blank rows under your documented parser policy. Use `newline=''`, explicit UTF-8, and strict parsing where applicable. Treat unreadable or structurally malformed CSV as fatal, not silently skippable. Bound raw file size to 64 KiB before parsing and record count to 1,000; to avoid relying solely on a stale size check, read at most 65,537 bytes from the private file, reject excess, then decode explicitly. The small bounded batch may be parsed in memory. Never process arbitrary paths or real confidential logs; the input file must be created and owned by you in a private directory. Do not overwrite any existing data. Use no output file by default.

Sample fixture (create `jobs.csv` in scratch):

```csv
label,priority,latency_ms
A,2,80
B,1,120
C,1,120
D,0,50
E,3,200
```

**CLI contract:** `python job_cli.py jobs.csv --low 80 --high 120 --top 2 --dispatch 3` returns a JSON object on stdout on success. Priority is smaller-first. Both tie policies favor earlier arrival. `--dispatch` 0–100 controls number of next labels. Other limits are as in Section 11. Print only safe diagnostic categories to stderr and return nonzero for input/configuration errors. Return 0 for success. No partial JSON output on failure. Example expected logical JSON (whitespace and object-key order are not semantic):

```json
{"total":5,"in_range":3,"priority_order":["D","B","C"],"slowest":[["E",200],["B",120]]}
```

### 13.2 Design and implementation plan

1. Define the input/output contract and the two ranking policies before implementation. Draw an input-validation boundary.
2. Read a bounded byte fixture in a `with` block, close it even if reading fails, then decode and parse. Do not write to the input path.
3. Separate pure report computation from CSV and CLI concerns. You may build upon the guided lab after demonstrating you can explain every operation. For an offline batch, compare collecting latencies and sorting once with repeated sorted insertion; justify your choice.
4. Use the selected bounds and top-k policy; handle duplicate labels as separate occurrences. Limit dispatch output without claiming the underlying pending heap is limited to that size.
5. Serialize a complete result to JSON before publishing to stdout. Handle expected user errors with safe messages on stderr; do not catch every exception and return success. Files are caller-controlled, not external endpoints.
6. Write automated tests for pure processing and CLI behavior. Verify actual exit codes and that stdout parses on success and is empty for validation errors. Run normal and optimized Python. Preserve tests when refactoring.

### 13.3 Acceptance and safety

Test the sample, empty data with valid header, all-equal latency and priority, equal interval endpoints, zero output limits, maximum valid count and one excess record, inverted bounds, malformed or oversized CSV, missing file, invalid encoding and negative latency. Use a tiny invalid UTF-8 fixture; do not generate large files or attempt to change filesystem permissions. Record a source-unchanged comparison, verify output counts against an independent loop and stable sorting, and show cleanup by inspecting a deliberately controlled failing read or context exit where feasible. The 64 KiB and 1,000-record limits are instructional decisions, not general production standards. Runtime and memory measurements are optional and must be reported as observations, not universal claims.

**Deliverables:** scratch scripts and tests, synthetic fixtures, a small README with setup and commands, sample outputs, evidence table, and a short design decision comparing one-time sort, incremental insertion and streaming top-k. No new canonical curriculum files or external infrastructure. **Acceptance:** all contract tests pass; no silent drops or incorrect tie order; errors have nonzero exit codes; no unauthorized file writes; you can rebuild the core selection logic independently and defend its complexity and memory limits. After an ordinary failure, the caller closes resources and reruns with corrected synthetic data. Clean up only learner-created artifacts. No actual service or scheduler is deployed by this exercise.

## 14. Debugging, common mistakes and production considerations

Use a reproducible tiny fixture, identify the invariant, trace the actual state, then fix the cause. Avoid interpreting a plausible number as correctness. If you can reproduce the bug with three records instead of 1,000, debugging is easier and test cases become clearer.

| Symptom | Likely cause | Diagnostic and correction |
|---|---|---|
| Duplicate count too small | Used left boundary for both inclusive endpoints | Compare equal endpoint fixture; right boundary includes all duplicates. |
| Out-of-range index | Assumed insertion point always refers to an existing item | Check index < len(a) before indexing. |
| Nonsensical search result | Unsorted sequence or mutated key | Inspect adjacent keys; establish ordering at ownership boundary. |
| Keyed bisect raises TypeError | Passed a full record as the search target | Supply a target in key space; use full record for insort. |
| List becomes None | Assigned result of in-place operation | Call insort, heapify or sort as a statement. |
| Heap list looks unsorted | Confused local heap invariant with global order | Check parent-child invariant; pop a disposable copy for ordered output. |
| Equal priorities fail to compare | Incomparable payload reached during tuple comparison | Add unique sequence between key and payload; rebuild from validated source after failure. |
| Urgent tasks last | Incorrect priority sign | Write two unequal priorities; compare expected dispatch order. |
| Top-k retains worse candidate | Unconditional heapreplace | Check root and replacement predicate; test a low candidate following a high one. |
| Latest tie retained instead of earliest | Wrong sequence sign for weakest candidate | Use a tie-at-cutoff fixture with labels deliberately not in alphabetical order. |
| Memory grows unexpectedly | Retains all pending work, full input or output | Identify which collection is O(n); enforce item and byte limits. |
| Merged data out of order | One stream not sorted or incorrect reverse flag | Validate source order and key; decide partial-output recovery. |
| Works normally but fails with `-O` | Used assert for external contract | Replace with explicit exceptions; test both modes. |
| Timing varies | Scheduling, input order, allocation or workload mismatch | Check equivalent outputs, repeat fixed bounded workloads; report variability. |

### 14.1 Safety, concurrency and memory

A comparison may call user-defined code for custom objects. Do not accept arbitrary comparison methods from untrusted serialized objects. Validate primitive key types before mutating an index. NaN, mixed types and inconsistent comparison policies can invalidate ordering. Keep keys and ranking policies stable across insertion, search and extraction. Prevent mutation of shared structures by choosing explicit ownership. If multiple threads require atomic operations, use suitable locking or a synchronized queue rather than relying on individual low-level operations; defer implementation to the concurrency module. For untrusted streams, enforce byte, item and duration budgets outside these finite examples. Avoid retaining expensive payloads when small identifiers suffice, while remembering that retrieving an identifier later needs a separate storage contract. Neither a heap nor a sorted list is persistent; a crash loses in-memory state. No credentials or personal data should appear in test payloads or logs.

### 14.2 Version and portability checklist

| Feature | Baseline and portability |
|---|---|
| bisect / insort with key | Python 3.10+, available on 3.13 |
| Min-heap operations and selection | Use the public 3.13 API taught here |
| Public `_max` suffix APIs | Python 3.14+, not required or used by executable 3.13 examples |
| Internal heap arrangement | Not a portable snapshot expectation; test logical invariant/results |
| List costs and implementation | Standard practical model, with CPython-specific reference-array explanation |
| Timing | Platform/interpreter/workload dependent |

Check the interpreter actually running your script rather than the one installed elsewhere. Avoid files named `bisect.py`, `heapq.py`, `queue.py` or `unittest.py` that shadow standard-library modules. If imports fail, inspect `sys.executable` and the imported module's `__file__` in the scratch environment, and rename only your own conflicting file. No external installation is needed. Do not copy private implementation functions to work around version differences.

## 15. Industry applications and architectural trade-offs

| Domain | Application | Engineering qualification |
|---|---|---|
| Software/backend engineering | Prioritize pending work and query sorted timestamps | Stable ties, queue limits, error policy and synchronization are separate requirements. |
| Data engineering | Merge pre-sorted log partitions; find interval counts | Normalize timestamps/keys, validate partition ordering and account for partial failures. |
| DevOps/SRE | Identify top-k latency events and sort alert severity | Retain enough context to investigate; extreme latency alone is not a percentile or SLO. |
| ML engineering | Rank candidate features or model evaluation scores | Define score direction, finite values and stable tie policy; exact top-k differs from approximate search. |
| MLOps | Choose worst failed evaluations for inspection | Preserve sample IDs and dataset/model versions; avoid unbounded candidate retention. |
| GenAI/RAG | Select highest retrieval scores from a bounded candidate pool | Ranking quality depends on scores and retrieval recall; a heap cannot recover absent candidates or implement vector search alone. |
| Agentic AI | Select pending tasks by explicit priority/deadline | A queue is not an agent planner or policy engine; consider fairness, cancellation and authorization. |
| AI infrastructure | Simulated inference request scheduling and ranking slow requests | Real schedulers need admission control, batching, resource limits, deadline and fairness policies. |

Example design question: an inference monitoring system wants the ten slowest requests among a million valid measurements. If no other operation needs full history, keeping only ten candidates reduces selection state. It does not eliminate upstream transport buffers, logging storage or the time to examine every request. If the system later needs arbitrary historical intervals and full incident investigation, a persisted indexed store may be appropriate. The data structure follows the query contract; do not force a heap into every problem involving order.

## 16. Retrieval practice and AI-assisted verification

### 16.1 Knowledge and reasoning questions

Answer without AI or opening the examples. Check a small execution trace only after committing your predicted answer. For implementation questions, provide code and tests in your scratch directory. Complete solutions are deliberately withheld.

1. Why does bisection require sorted data?
2. Trace the search interval for target 4 in `[1, 3, 3, 5]`.
3. What do left and right insertion points mean for duplicates?
4. Why does an insertion point not prove membership?
5. When may a valid insertion point equal len(a)?
6. How do you count values in a half-open range?
7. How would you find an inclusive interval with equal endpoints?
8. Why can `insort` be O(n) despite binary search?
9. When should you sort a batch once instead of incremental insertion?
10. Explain the difference between the key argument of bisect and insort.
11. How can changing a record's key silently break a sorted index?
12. Draw the tree represented by `[1, 4, 2, 9, 7]`.
13. Why does a heap not have to be globally sorted?
14. What is the cost of heapify, and how does repeated push differ?
15. What does heappop return when the heap is nonempty? What happens on empty input?
16. Compare heappushpop and heapreplace with candidate below the root.
17. Why use a min-heap to keep largest k values?
18. What is the time and space cost when k=1? When k approaches n?
19. Why do equal-priority dictionaries cause a tuple comparison failure?
20. What role does a unique sequence number play?
21. Why are sequence signs different for dispatch and largest-k retention?
22. How can Python 3.13 emulate numeric max-priority processing?
23. Which public heap operations require Python 3.14?
24. When is nlargest preferable to sorted and when might it not be?
25. What assumption does heapq.merge make about each input?
26. Why is a streaming selector not a guarantee of bounded end-to-end memory?
27. How can an incorrect top-k tie policy be detected without inspecting source?
28. What is a reasonable test oracle for the guided report and why is it independent?
29. Why is a priority queue not a complete production scheduler?
30. How do you design a benchmark that fairly compares two operations?

### 16.2 Practical AI-assisted coding audit

After completing your own implementation, you may ask an AI tool to suggest a refactor. Preserve your original tests and a known-good result before changing anything. Read the full diff; reject invented APIs, especially Python 3.14-only max-heap functions in the 3.13 baseline. Inspect input validation, bounded capacity, tie policy, key direction, mutation behavior and complexity claims. Run the original tests unchanged. Add a holdout fixture you wrote yourself: use reverse-alphabetical equal-score labels, one candidate worse than the root, and a cutoff smaller than the tied group. Check the candidate against an independent plain reference using scans and sorting. Do not permit deleting tests, relaxing expected results, mocking the key comparison or suppressing exceptions merely to obtain a pass. Deliberately alter one boundary or comparison in a disposable copy; verify that the suite detects it, restore the original and rerun. If a claimed optimization changes behavior or retains more data than promised, reject it or write a documented decision and revise the design explicitly. Never send confidential records or credentials to an AI tool. Do not use AI during the independent implementation or final oral defense.

## 17. Mastery gate, evidence and next lesson

### 17.1 Evidence checklist

Record the following in your learner-owned notes (adapt the shared completion-evidence template when available). A completed lesson document is not evidence of your competence.

| Evidence item | Your observation |
|---|---|
| Python version, OS, interpreter path, dependencies | Not yet recorded |
| Exact scratch script and command | Not yet recorded |
| Fixture and expected output | Not yet recorded |
| Actual output, errors and test result | Not yet recorded |
| Independent oracle and cases covered | Not yet recorded |
| Normal and optimized mode validation | Not yet recorded |
| One mutation detected, restored and retested | Not yet recorded |
| Complexity explanation and memory trade-off | Not yet recorded |
| Security/cleanup and limitations | Not yet recorded |
| Independent implementation and oral defense | Not yet demonstrated |

### 17.2 Proposed lesson-level mastery requirements

- Correctly answer at least 24 of the 30 knowledge questions without assistance, including all boundary, tie, invariant, version and complexity questions. This is an instructional threshold; the actual stage gate takes precedence.
- Reproduce Sections 4, 5, 7 and 8 on fresh fixtures without copying. Explain which operations mutate input and which return a result.
- Pass the guided tests plus three independently written regression cases; demonstrate one failing mutant and restoration.
- Complete Exercises A–C independently with their acceptance checks, and attempt D after the iterator prerequisite if ready. Complete the mini-project to integrate Module 07 skills when its prerequisites are available.
- Explain aloud why top-k selection is bounded but the guided job report is not O(k) overall; explain why an insertion point is not membership and why heap root is not global order.
- No critical defect in duplicate counting, tie-breaking, validation, capacity or evidence integrity can be averaged away by a high question score.

If a requirement fails, isolate the corresponding case, revisit the relevant section, write a new minimal test, correct the implementation and rerun all original cases plus the new case. Retest after one day and one week. Record `not started`, `in progress`, `blocked`, or `passed with observed evidence`; never infer mastery from time spent or AI-produced code. If the actual approved stage standard is unavailable, use the proposed checks for practice but do not claim formal stage completion.

### 17.3 Curriculum handoff

The next lesson is `07-itertools-and-iteration-recipes.md` in this subcategory. It expands lazy composition and iterator consumption used in `merge` and `count`. `08-operator-and-functional-composition.md` will offer clearer accessor functions for ordering keys. Later DSA modules own binary-search patterns, heaps and priority queues, intervals and ordered collections, streaming algorithms and advanced agent scheduling. Continue only after this lesson's prerequisite gaps are addressed and the applicable curriculum review conditions are met.
