# Map, Filter, Reduce, and Sorting with Key Functions

| Curriculum field | Details |
|---|---|
| Discipline | 02-Python Programming & DSA |
| Stage | 01-Programming & Computational Thinking |
| Category | C01-Programming and Computational Thinking Foundations |
| Module | 04-Functions-Scope-and-Functional-Programming |
| Subcategory | SC03-First-Class-Functions-and-Functional-Operations |
| Position | Category 279/309 · Module 12/26 · Subcategory 03/03 |
| Level | Foundational to intermediate |
| Environment | Python 3.12 learning baseline; standard library only |

## 1. Purpose, prerequisites and learning objectives

A small AI service records the compute units used by each completed request. The engineering team wants a report containing approved requests that meet a minimum usage threshold, their estimated credit consumption, and the highest-consuming requests first. It also needs a total. Instead of implementing each step as an unrelated program, we can describe the report as a sequence of operations: select, transform, aggregate and order.

The central skill is not memorizing four Python functions. It is recognizing the shape of a data-processing problem, defining a precise contract for each operation, tracing which records are consumed or emitted, and choosing an implementation that another engineer can verify and maintain. These skills will be reused in feature engineering, data quality checks, model evaluation, inference monitoring and backend services. Our examples are synthetic, not actual cloud billing or production model measurements.

### Prerequisite diagnostic

Reuse Module 02 lists, tuples, Boolean expressions, object sharing and numeric types; Module 03 branches, loops, `zip()`, `any()`, `all()` and `sorted()`; Module 04 Files 01–05 function contracts, 06–07 scope, 11–12 closures, 08 callables and 09 lambda expressions. Before reading further, answer the following without executing code:

1. What is the difference between `str.lower` and `str.lower('ABC')`?
2. How would you append only positive integers from a list to another list using a loop?
3. What does `key=lambda pair: pair[1]` ask the sorting operation to do?
4. What happens to a caller's list if a function sorts that same list in place?
5. Why can an explicit `0` be a valid configuration even though it is false in a Boolean context?

If an answer is unclear, review the relevant preceding file and write a tiny trace. No external package, class design, advanced generator implementation, or distributed computation is required.

### Objectives

After independent practice, you should be able to distinguish iterable and iterator behavior; predict when callbacks execute; implement mapping, filtering and reduction using both built-ins and loops; choose a valid identity value for an aggregation; explain why empty and exhausted iterators differ from empty reusable collections; derive stable sorting keys; preserve input ownership; compare a chain with a comprehension and explicit loop; and defend a readable implementation against a written input/output contract and independently constructed expected results.

**Learning method:** predict → trace → execute → compare → explain → independently vary → review. D01–D16 are standalone runnable Python blocks. Their expected output is supplied for comparison, not as proof of your own execution. The practical exercise and assessment require independent work. Advanced iterator protocol design and large-scale streaming belong to subsequent modules; this lesson introduces only the consumption model required here.

## 2. Four operations and their computational shapes

A collection can represent numbers, strings, records or any other objects. A functional collection operation accepts behavior in the form of a callable. The behavior describes *what* to do to an individual element (or accumulator); the operation manages traversal. This separation is useful, but it does not make a callback automatically correct, pure, safe or efficient.

| Operation | Question | Callable contract | Result shape |
|---|---|---|---|
| Mapping | What value represents each item after transformation? | One input item to one result (or multiple aligned items to one result) | Iterator of transformed items |
| Filtering | Which items should remain? | One item to a truth-tested result | Iterator of original selected items |
| Reduction | How do we combine items into a summary? | Accumulator and next item to next accumulator | One final accumulator |
| Sorting | In what order should items appear? | One item to a comparable key | Ordered list via `sorted()` |

Consider `[2, 5, 3]`. Mapping multiplication by 10 produces `[20, 50, 30]`. Filtering the original values for values at least 3 gives `[5, 3]`. Reducing the original values by addition with initial value 0 gives 10. Sorting in descending order yields `[5, 3, 2]`. These are different algorithms with different contracts even though all process the same source.

```text
source:        2       5       3
                 \       |       /
map:          20      50      30     one transformed output per input
filter >=3:           5       3      select original values
reduce +:     0 -> 2 -> 7 -> 10      one final summary
sorted desc:   5       3       2     reorder original values
```

An iterable is an object that can provide an iterator, such as a list or tuple. An iterator represents a traversal in progress. It can be asked for the next value with `next()`. When no next value exists, normal iterator exhaustion is indicated by `StopIteration`. A list usually provides a fresh iterator each time; an already consumed iterator does not restart automatically. `map()` and `filter()` return iterators in Python 3, while a list comprehension creates a list. `sorted()` consumes an iterable to construct a list; `reduce()` consumes its iterable to compute a final value. Neither is a general-purpose streaming result interface.

D01 — Predict the four outputs and the original source.

```python
from functools import reduce

values = [2, 5, 3]
print(list(map(lambda x: x * 10, values)))
print(list(filter(lambda x: x >= 3, values)))
print(reduce(lambda total, x: total + x, values, 0))
print(sorted(values, reverse=True))
print(values)
```

Expected output:

```text
[20, 50, 30]
[5, 3]
10
[5, 3, 2]
[2, 5, 3]
```

This example does not mutate the source. That is a property of these callbacks and this use of `sorted()`, not a blanket promise that functional syntax prevents mutation. If the mapping function changed an input dictionary, that mutation could still be visible outside the call.

## 3. Mapping: transform each element

### 3.1 Syntax, execution and output

The Python 3.12 form is `map(function, iterable, *iterables)`. The first argument is the callable object, not the result of calling it. For a single iterable, the callback receives one item per successful step. The value returned by the callback becomes the next output. It may be a different type from the input. A callback returning `None` does not cause the item to be skipped; `None` is an output value.

A useful use case is converting numbers to formatted labels or applying an existing named transformation. The lazy iterator is valuable if you intend to consume only a prefix or pass values directly to another consumer. If all results need to be retained, materialize them explicitly using `list()`.

D02 — Mapping a named function to input values.

```python
def to_credits(units):
    return units * 3

units = [0, 2, 5]
credits = map(to_credits, units)
print(next(credits))
print(list(credits))
print(list(credits))
print(list(map(str, units)))
```

Expected output:

```text
0
[6, 15]
[]
['0', '2', '5']
```

Dry run: the first request for a mapped item consumes 0 and produces 0. The first `list(credits)` consumes the remaining two inputs, not the first item again. The second list is empty because this is the same exhausted iterator. The original list can still be used to create a new iterator. A `map` object is not an indexable list; use iteration or materialization rather than `credits[0]`.

### 3.2 Mapping several iterables

With more than one source iterable, the callback receives one argument from each source per output. The output ends at the shortest source in the Python 3.12 baseline. This is not an alignment or completeness check. If a prediction array has ten items but its labels have nine, a mapping over both can silently omit a prediction. Validate the relationship before processing when lengths must match.

D03 — Pairwise mapping and a deliberate mismatch.

```python
def add(left, right):
    return left + right

print(list(map(add, [1, 2, 3], [10, 20])))
print(list(map(add, [], [10, 20])))

left = [1, 2, 3]
right = [10, 20]
try:
    if len(left) != len(right):
        raise ValueError('length mismatch')
    print(list(map(add, left, right)))
except ValueError as error:
    print(error)
```

Expected output:

```text
[11, 22]
[]
length mismatch
```

In this baseline, do not use a `strict` keyword with `map()`. Use an explicit check for finite sized sequences or learn an appropriate strict alignment strategy later. With arbitrary iterators, `len()` may not exist; moreover, obtaining an item from an earlier input while discovering exhaustion of a later input can consume that earlier item without producing a mapped result. Do not assume that unequal iterators remain untouched beyond the last successful pair.

### 3.3 Deferred execution and errors

Constructing a map iterator evaluates the call arguments and establishes its input iteration, but the per-item transformation is performed as results are requested. A callback with a wrong argument count, an invalid conversion, or another error may fail only during consumption. A `try` block surrounding only construction is therefore insufficient to catch failures from the callback.

D04 — Observe evaluation order and the failure boundary.

```python
def parse_count(text):
    print('parse', text)
    return int(text)

pending = map(parse_count, ['4', 'bad', '6'])
print('created')
print(next(pending))
try:
    print(list(pending))
except ValueError:
    print('invalid count')
```

Expected output:

```text
created
parse 4
4
parse bad
invalid count
```

The last element was not processed before the failure. The `list()` call did not return a partial list. Earlier external side effects, such as the printed messages, are not rolled back. This is why an ingestion job must distinguish input validation, transformation and commitment of results. Avoid using mapping merely to perform side effects: an explicit loop makes both the work and its error handling easier to see.

## 4. Filtering: select original items

### 4.1 Predicate contracts

`filter(predicate, iterable)` tests each element and emits the original element if the predicate result is truthy. A predicate is a callable intended to answer a yes/no question about an item. Using an explicit Boolean result makes a rule easier to review, though Python permits other truth-tested results. Filtering does not return the Boolean outcomes as its output, and it does not transform values into new records.

D05 — Inclusive threshold and duplicate preservation.

```python
def eligible(score):
    return score >= 60

scores = [0, 59, 60, 80, 60]
print(list(filter(eligible, scores)))
print(list(map(eligible, scores)))
print(scores)
```

Expected output:

```text
[60, 80, 60]
[False, False, True, True, True]
[0, 59, 60, 80, 60]
```

| Input | Predicate result | Filter output at this step |
|---:|---|---|
| 0 | False | Nothing |
| 59 | False | Nothing |
| 60 | True | 60 |
| 80 | True | 80 |
| 60 | True | 60 |

The input contains two occurrences of 60, and both survive. Filtering is not deduplication. For an inclusive threshold, changing `>=` to `>` is a business-rule defect that a boundary test must detect. The mapping in the second output is appropriate if we need a Boolean decision for every record; filtering is appropriate if we only need records accepted by the rule.

### 4.2 `filter(None, ...)` and missing-value traps

When `None` is passed as the predicate, filtering uses the item's truth value. This drops values such as zero, empty strings, empty lists and `False`, as well as `None`. If your contract says only the missing marker `None` should be discarded, write that exact condition. The value zero may be a correct measurement, and an empty string may be a valid value in a different context.

D06 — Compare truthiness with explicit missing-value handling.

```python
values = [None, 0, False, '', [], 3, 'ok']
print(list(filter(None, values)))
print(list(filter(lambda value: value is not None, values)))
print(list(filter(lambda value: type(value) is int, values)))
```

Expected output:

```text
[3, 'ok']
[0, False, '', [], 3, 'ok']
[0, 3]
```

Here the third rule selects exact integers, deliberately excluding Boolean values. That is a domain decision, not a universal rule for every Python program. A production data contract might also reject invalid values rather than silently discard them. In a feature pipeline, removing valid zero measurements may introduce bias or change the population used for evaluation. Always distinguish invalid data, missing data and valid values that do not meet a selection rule.

### 4.3 Filtering is a traversal, not a snapshot

A filter iterator may consume several input elements before returning one accepted value. If none of the remaining elements qualify, it can scan all remaining input without emitting anything. It does not know the final output count in advance. On mutable input, do not rely on changes between creation and consumption to define behavior; use a well-defined ownership or snapshot policy instead.

D07 — Trace which inputs are visited to produce two outputs.

```python
def keep_even(number):
    print('test', number)
    return number % 2 == 0

chosen = filter(keep_even, [1, 3, 4, 5, 6])
print('created')
print('first', next(chosen))
print('rest', list(chosen))
print('again', list(chosen))
```

Expected output:

```text
created
test 1
test 3
test 4
first 4
test 5
test 6
rest [6]
again []
```

This is also a useful mental model for latency: one emitted result does not imply only one item was processed. A highly selective predicate can still require substantial work. In this lesson, inputs are finite and bounded; later streaming lessons address unbounded sources, buffering and cancellation.

## 5. Reduction: fold a sequence into a summary

### 5.1 Accumulator and left-fold mechanics

`functools.reduce(function, iterable[, initializer])` combines values from left to right. In Python 3.12, pass the optional initializer positionally. The reducer receives the current accumulator and the next item. Its return value becomes the next accumulator. The final accumulator may be a number, string, tuple or other object, but it must satisfy the contract expected by the reducer on the next call.

For the list `[2, 3, 4]` and initial accumulator 1, multiplication proceeds as follows:

| Step | Accumulator before | Item | Accumulator after |
|---:|---:|---:|---:|
| Initial | — | — | 1 |
| 1 | 1 | 2 | 2 |
| 2 | 2 | 3 | 6 |
| 3 | 6 | 4 | 24 |

The initializer is a starting value, not an item emitted to the input. For addition, 0 is a natural identity because `0 + x = x`; for multiplication, 1 is a natural identity because `1 * x = x`. Other summaries may have no meaningful identity, such as the minimum of an empty collection without a specified domain policy. Never invent a default just to hide an error.

D08 — Trace a reducer invocation.

```python
from functools import reduce


def multiply(accumulator, item):
    updated = accumulator * item
    print(accumulator, item, updated)
    return updated

print('result', reduce(multiply, [2, 3, 4], 1))
```

Expected output:

```text
1 2 2
2 3 6
6 4 24
result 24
```

Conceptual pseudocode (not a replacement implementation of the standard library):

```text
IF initializer was supplied:
    accumulator = initializer
ELSE:
    IF input has no items: reject
    accumulator = first item
FOR each remaining item:
    accumulator = combine(accumulator, item)
RETURN accumulator
```

The distinction between an absent initializer and an explicit initializer of `None` matters. A correct conceptual model uses presence, not truthiness or `initializer is None`. `None` can itself be a valid starting state for a reducer designed to handle it.

### 5.2 Empty, singleton and non-commutative cases

When no initializer is supplied, an empty input raises `TypeError`. A singleton returns its one element without invoking the reducer. With an initializer and empty input, the initializer is returned. With an initializer and a singleton, the reducer is called once. A reduction is sequential in the stated input order. Do not rearrange or parallelize a reducer merely because it is called a reduction: subtraction and many other operations depend on grouping and order.

D09 — Verify the edges and left-to-right grouping.

```python
from functools import reduce
from operator import add, sub

print(reduce(add, [], 0))
print(reduce(add, [7]))
print(reduce(add, [7], 10))
print(reduce(sub, [10, 3, 2]))
print(reduce(add, [], None) is None)
try:
    reduce(add, [])
except TypeError:
    print('empty without initializer')
```

Expected output:

```text
0
7
17
5
True
empty without initializer
```

Subtraction is `(10 - 3) - 2 = 5`; `10 - (3 - 2) = 9` is a different calculation. In a distributed reduction, reordering or regrouping partial results requires additional algebraic guarantees and a numerical policy. Even floating-point addition can produce different rounding under different grouping. This lesson uses small exact integers where the arithmetic contract is unambiguous.

### 5.3 Prefer specialized operations when they express intent

Do not use a custom reducer simply to demonstrate functional programming. `sum()` expresses a numeric total directly, `min()` and `max()` express extrema, and `any()` / `all()` express Boolean aggregation with short-circuit behavior. For a numeric product, the standard-library `math.prod()` is available in the baseline. An explicit loop is often better for a summary with several fields, validation, diagnostic information or a complex state transition. These alternatives have different input and empty-case contracts, so verify the equivalence in your domain rather than replacing functions mechanically.

D10 — Compare a needless reduction with `sum()` and a loop.

```python
from functools import reduce
from operator import add

charges = [6, 9, 15]
by_reduce = reduce(add, charges, 0)
by_sum = sum(charges)
by_loop = 0
for charge in charges:
    by_loop += charge
print(by_reduce, by_sum, by_loop)
print(sum([]))
print(any([]), all([]))
```

Expected output:

```text
30 30 30
0
False True
```

Use `sum()` for the guided integer total. Its empty result is 0 with the default start, which matches our policy. `all([])` is true because no element violates the condition, while `any([])` is false because no element satisfies it. If business acceptance requires at least one observation, check nonemptiness separately. Also remember that calling `sum()` on an iterator consumes it; it does not leave a reusable copy behind.

## 6. Sorting with key functions

### 6.1 Keys describe ordering, not transformation of the result

`sorted(iterable, key=callable, reverse=False)` builds a new list of the original elements ordered by their keys. The key callable receives one element and returns a comparable value. It is not a two-argument comparator. For a successful sort, key extraction is performed once per item, while comparisons may occur many times. The input iterable must be finite for the sort to finish.

A key may be numeric, textual or a tuple of comparable fields. A list of tuples such as `(job_id, credits)` can be ordered by credits without replacing the records. If you instead map a function to extract just the credits, you lose the identifiers unless you preserve them separately.

D11 — Stable ties and a named sorting key.

```python
def credits_of(record):
    return record[1]

records = [('B', 9), ('A', 9), ('C', 3)]
print(sorted(records, key=credits_of))
print(sorted(records, key=credits_of, reverse=True))
print(records)
```

Expected output:

```text
[('C', 3), ('B', 9), ('A', 9)]
[('B', 9), ('A', 9), ('C', 3)]
[('B', 9), ('A', 9), ('C', 3)]
```

Python sorting is stable: equal-key records retain their relative input order, including with `reverse=True`. This is not the same as reversing an ascending sorted list, which would reverse ties too. In the descending output, B still comes before A because they were encountered in that order. If the requirement demands an alphabetical tie-breaker, encode it explicitly instead of assuming it is provided by the sort. Stability alone does not provide a canonical order for data drawn from an unordered source.

### 6.2 Multi-field keys and ownership

For comparable tuple keys, Python compares the first field and then later fields when preceding fields compare equal. To sort numeric credits descending and ID ascending, a key such as `(-record[1], record[0])` works for ordinary integer credits. A single `reverse=True` would reverse the ordering of both fields rather than only the first field. Keep key types comparable; mixing `None` and integers without a policy can raise `TypeError`.

`list.sort()` reorders the same list object and returns `None`. `sorted()` creates a new outer list, but it does not deep-copy the contained records. If records are mutable dictionaries, both lists may refer to the same dictionary objects. Choose ownership deliberately. Do not mutate a list from inside its sort callback or rely on the partially rearranged list if a sort fails.

D12 — Compare explicit tie-breaking, in-place sorting and incomparable keys.

```python
records = [('B', 9), ('A', 9), ('C', 3)]
print(sorted(records, key=lambda row: (-row[1], row[0])))
working = records.copy()
print(working.sort(key=lambda row: row[1]))
print(working)
print(records)
try:
    sorted([('A', 1), ('B', None)], key=lambda row: row[1])
except TypeError:
    print('incomparable keys')
```

Expected output:

```text
[('A', 9), ('B', 9), ('C', 3)]
None
[('C', 3), ('B', 9), ('A', 9)]
[('B', 9), ('A', 9), ('C', 3)]
incomparable keys
```

The choice of key is a functional contract. If a tuple position changes, every dependent key must be checked. For complex domain rules, prefer a named key function, as learned in File 09. Sorting algorithm internals, detailed comparison models and data structure selection are addressed later.

## 7. Chaining operations and choosing an equivalent representation

### 7.1 Operation order is part of the specification

Suppose the requirement is to keep original usage values at least 3 and convert the survivors to credits by multiplying by 3. A filter-before-map pipeline expresses that rule. Mapping first and then comparing the mapped values against the original threshold changes the meaning because credits and usage units are different quantities. Moving a filter across a map is safe only when the predicate is correctly translated and the effects and failure behavior remain acceptable.

```text
units [0, 2, 3, 5]
        |
        v
 filter >= 3 ----> rejected: 0, 2
        |
        v
 units [3, 5]
        |
 map multiply by 3
        |
 credits [9, 15]
        |
        +----> sum = 24
        |
        +----> sorted descending = [15, 9]
```

The fork is conceptual. If `credits` is a single iterator, summing it and then sorting it will not produce the illustrated two results. Materialize once when both outputs are required, or create fresh independent traversals from a replayable source. Do not assume that an arbitrary iterator can be reconstructed.

D13 — Required comparison: map/filter chain, comprehension and loop.

```python
units = [0, 2, 3, 5]


def eligible(value):
    return value >= 3


def to_credits(value):
    return value * 3

chain = list(map(to_credits, filter(eligible, units)))
comprehension = [to_credits(value) for value in units if eligible(value)]
loop = []
for value in units:
    if eligible(value):
        loop.append(to_credits(value))

print(chain, comprehension, loop)
print(sum(chain), sorted(chain, reverse=True))
print(list(filter(eligible, map(to_credits, units))))
```

Expected output:

```text
[9, 15] [9, 15] [9, 15]
24 [15, 9]
[6, 9, 15]
```

The final line is the intentionally different pipeline. It compares credits against a usage threshold of 3 and keeps 6 credits that originated from only 2 units. Write units in identifiers (`min_units`, `credit_cost`) to make this mistake easier to spot. The first three variants agree on the selected finite input and callback contracts. Their timing, allocation and error handling can still differ in other contexts.

### 7.2 Selecting the representation

| Representation | Prefer when | Be cautious when |
|---|---|---|
| `map` | A clear existing transformation applies to each item | New learners expect a list or callback has effects |
| `filter` | A named, reusable predicate expresses selection | Truthiness erases meaningful values |
| `map` + `filter` | Each stage is named and the order is evident | Nested expressions hide units or failure timing |
| List comprehension | One straightforward selection/transformation yields a list | Several nested conditions or state transitions become difficult to read |
| Explicit loop | Multiple outputs, logging, validation or debugging are needed | Verbose boilerplate obscures a simple calculation |
| `reduce` | A genuine cumulative rule is clear and has a specified seed | A specialized operation already expresses the intent |
| `sorted` with key | A finite report needs ordering | Global ordering costs memory and comparable keys are required |

Generator expressions, for example `sum(value * 3 for value in units if value >= 3)`, can also feed a consumer without first building a list. Here the expression and filter have the same logical order as the comprehension. Defer advanced generator mechanics, resource lifetimes and streaming backpressure to their designated later lessons. No syntax is universally superior; the goal is clear semantics and observable correctness.

## 8. Engineering correctness, resource use and failure boundaries

A transformation contract specifies allowed inputs, output type, units and failure behavior. A predicate contract specifies what qualifies and whether a boundary is inclusive. An aggregation contract defines the initializer, result shape and treatment of empty input. A sorting contract defines keys, direction and tie behavior. Combining them requires compatibility: the output of one stage must match the next stage's input.

Important failure distinctions:

- **Construction failure:** an expression used as an argument may fail before iteration begins; a noniterable source may be rejected when the iterator is created.
- **Consumption failure:** a callback may raise when its item is requested. Prior items may already have been processed, even if a consumer never returns a complete result.
- **Semantic failure:** a program may run successfully but compute the wrong values, drop records, reverse ties or silently truncate mismatched sequences.
- **Ownership failure:** a newly constructed list may still share mutable elements with the original. A reducer may mutate its initializer or the original record if its callback permits that.

A bounded, read-only input contract simplifies the guided exercise. It validates all records before selection, so malformed rejected records cannot be silently hidden by the filter. The output is assembled only after validation and computation succeed. This is a local computation guarantee, not a database transaction, concurrency guarantee or rollback of arbitrary callback effects.

### Cost model

Let n be the number of input records and k the number of qualifying records. Assume constant-size records, bounded integers, and constant-cost validation, predicates and transformations. A full filtering pass takes O(n) time; mapping the k survivors takes O(k) time. Summation takes O(k) time. A comparison-based sort as implemented by CPython has O(k log k) worst-case time for ordinary comparable keys, with faster behavior possible on already ordered inputs. A returned sorted list contains k references or new records, so retained output costs O(k) space. The combined exercise takes O(n + k log(k + 1)) time and O(k + 1) auxiliary/output space under these assumptions, excluding input storage and fixed overhead; use `k + 1` to describe the empty case without evaluating log(0). The guided chain materializes at the sort boundary, and sorting may allocate additional temporary storage proportional to k.

A lazy map or filter does not itself require a separate list of all results, but it retains references needed for iteration and its callback may allocate arbitrary objects. It does not make a whole pipeline constant-memory when `sorted()` or `list()` ultimately retains results. For arbitrary-size integers, costly callbacks, variable-length records and comparison keys, the constant-cost assumption no longer holds. These are analytical estimates, not measured benchmarks.

A practical design question: if the user only asks for a total, why sort at all? Remove an unnecessary sort if ordering is not part of the contract. If the user asks for a top-k report over huge data, a full sort may be wasteful; later DSA modules teach selection algorithms and heaps. Do not prematurely replace the simple bounded implementation with a more complex architecture.

## 9. Guided practical exercise — Approved compute-usage report

### 9.1 Problem and explicit requirements

Build three equivalent implementations of a small report for a fictional AI service. Each row is `(request_id, units, approved)`. Only approved rows with usage at least the specified minimum are included. Each usage unit is converted into three **synthetic credits**. Report rows in descending credit order; preserve encounter order for equal costs. Return both the ordered rows and the total credits. The computation must not mutate the caller-owned list. This exercise is intentionally not a real cost calculator: no currency, provider rates, token prices, billing APIs or customer data are involved.

| Input/output | Contract |
|---|---|
| `rows` | Exact built-in list, at most 100 rows |
| Each row | Exact built-in tuple of length 3 |
| `request_id` | Exact string, length 1–12, ASCII letters or digits only |
| `units` | Exact integer, 0–100 inclusive; Boolean values are rejected |
| `approved` | Exact Boolean |
| `min_units` | Keyword-only exact integer, 0–100 inclusive, default 0 |
| Repeated IDs | Allowed; every row represents an occurrence, not a unique request identity |
| Selection | Approved is `True` and units ≥ `min_units` |
| Transformation | `(request_id, units * 3)` |
| Ordering | Credit cost descending, stable ties, no additional ID tie-breaker |
| Output | `(new list of (ID, credits) tuples, integer total)` |
| Empty result | `([], 0)` |
| Invalid input | `TypeError` for wrong exact types; `ValueError` for domain, length or shape violations |

Validation precedence: validate the outer list type and size, then threshold type and range, then rows in encounter order. For each row, validate tuple type, length, ID type, ID format, unit type, unit range, and approval type. All input rows must be valid, including rows that would not pass selection. The first failure is raised; no partial result is returned. This precedence is an instructional design choice; real contracts should be defined by the owner. No external effects are required. The caller must not mutate the input during execution. Because all row fields are immutable and output rows are new tuples, mutating the returned list cannot change the original rows.

### 9.2 Examples and independent expected outcomes

Write these expectations before running the code. They provide the starting test oracle.

| Case | Input rows (ID, units, approved) | Threshold | Expected (ranked, total) |
|---|---|---:|---|
| Normal | B/3/True, X/10/False, A/3/True, C/5/True, D/1/True | 3 | C:15, B:9, A:9; 33 |
| Zero | Z/0/True | 0 | Z:0; 0 |
| Empty | None (empty list) | 0 | Empty list; 0 |
| All rejected | R/5/False | 0 | Empty list; 0 |
| Max | M/100/True | 100 | M:300; 300 |
| Invalid hidden | X/-1/False | 100 | ValueError |
| Boolean units | X/True/True | 0 | TypeError |
| Duplicate ID | A/1/True, A/1/True | 1 | A:3, A:3; 6 |

### 9.3 Algorithm and flow

```text
VALIDATE rows container and threshold
FOR each input row in original order:
    VALIDATE every field according to the contract
FOR each validated row:
    IF approved AND units >= threshold:
        EMIT (request_id, 3 * units)
ORDER emitted rows by credits descending, preserving ties
TOTAL = sum of credit values, starting at zero
RETURN (ordered rows, TOTAL)
```

```mermaid
flowchart TD
    A[Receive rows and threshold] --> B{Container and threshold valid?}
    B -- No --> X[Raise specified exception]
    B -- Yes --> C{All rows valid?}
    C -- No --> X
    C -- Yes --> D[Filter qualifying rows]
    D --> E[Map units to credits]
    E --> F[Sort by credits descending]
    F --> G[Sum ranked credits]
    G --> H[Return new ranked list and total]
```

Dry run for the normal example: after validating all five rows, B passes with 3 units, X is rejected because its approval is false, A passes with 3, C passes with 5, and D is below threshold. The transformed sequence is B:9, A:9, C:15. Sorting places C first without swapping B and A. Summing the credits produces 15 + 9 + 9 = 33.

Correctness reasoning: after processing a prefix of validated records, the selection/transformation stage represents exactly the qualifying occurrences in that prefix, in encounter order. Each subsequent item either contributes exactly one transformed row or none. When processing ends, this establishes completeness and absence of extraneous rows. Sorting preserves the multiset of output rows and the order of equal-credit rows. Summation yields the total of precisely those rows. Every input is finite and bounded, so each loop terminates. The three variants below implement the same invariant; the shared validator and final ordering routine reduce duplicated policy, while independent tests must still detect defects common to all three.

### 9.4 Implementation and table-driven verification

D14 — Run this complete script, then explain the purpose of each helper. It is standard-library-only and can be copied into `usage_report.py` in an isolated study directory. Checks use explicit `raise AssertionError` so they remain active when Python optimization is enabled. The complete script includes guided tests; in a later module you will separate test files and use a test runner.

```python
from functools import reduce
from operator import add


def validate(rows, min_units):
    if type(rows) is not list:
        raise TypeError('rows must be a list')
    if len(rows) > 100:
        raise ValueError('too many rows')
    if type(min_units) is not int:
        raise TypeError('min_units must be an integer')
    if not 0 <= min_units <= 100:
        raise ValueError('min_units out of range')
    for row in rows:
        if type(row) is not tuple:
            raise TypeError('row must be a tuple')
        if len(row) != 3:
            raise ValueError('row must have three fields')
        request_id, units, approved = row
        if type(request_id) is not str:
            raise TypeError('request_id must be a string')
        if not (1 <= len(request_id) <= 12
                and request_id.isascii() and request_id.isalnum()):
            raise ValueError('invalid request_id')
        if type(units) is not int:
            raise TypeError('units must be an integer')
        if not 0 <= units <= 100:
            raise ValueError('units out of range')
        if type(approved) is not bool:
            raise TypeError('approved must be a Boolean')


def qualifies(row, min_units):
    return row[2] and row[1] >= min_units


def charge(row):
    return row[0], row[1] * 3


def credit_key(row):
    return row[1]


def finish(charged_rows):
    ranked = sorted(charged_rows, key=credit_key, reverse=True)
    total = sum(row[1] for row in ranked)
    return ranked, total


def report_chain(rows, *, min_units=0):
    """Build the usage report with a map/filter chain."""
    validate(rows, min_units)
    selected = filter(lambda row: qualifies(row, min_units), rows)
    return finish(map(charge, selected))


def report_comprehension(rows, *, min_units=0):
    """Build the same report with an eager list comprehension."""
    validate(rows, min_units)
    charged = [charge(row) for row in rows if qualifies(row, min_units)]
    return finish(charged)


def report_loop(rows, *, min_units=0):
    """Build the same report with an explicit loop."""
    validate(rows, min_units)
    charged = []
    for row in rows:
        if qualifies(row, min_units):
            charged.append(charge(row))
    return finish(charged)


def check_equal(actual, expected):
    if actual != expected:
        raise AssertionError(f'expected {expected!r}, got {actual!r}')


def expect_error(function, rows, threshold, exception_type, message):
    try:
        function(rows, min_units=threshold)
    except exception_type as error:
        check_equal(str(error), message)
    else:
        raise AssertionError(f'expected {exception_type.__name__}')


def run_checks():
    functions = (report_chain, report_comprehension, report_loop)
    normal = [
        ('B', 3, True), ('X', 10, False), ('A', 3, True),
        ('C', 5, True), ('D', 1, True),
    ]
    valid_cases = [
        (normal, 3, ([('C', 15), ('B', 9), ('A', 9)], 33)),
        ([], 0, ([], 0)),
        ([('Z', 0, True)], 0, ([('Z', 0)], 0)),
        ([('R', 5, False)], 0, ([], 0)),
        ([('M', 100, True)], 100, ([('M', 300)], 300)),
        ([('L', 99, True)], 100, ([], 0)),
        ([('A', 1, True), ('A', 1, True)], 1, ([('A', 3), ('A', 3)], 6)),
        ([('A', 2, True)] * 100, 0, ([('A', 6)] * 100, 600)),
        ([('Ab1234567890', 1, True)], 1, ([('Ab1234567890', 3)], 3)),
    ]
    invalid_cases = [
        ((), 0, TypeError, 'rows must be a list'),
        ([('A', 1, True)] * 101, 0, ValueError, 'too many rows'),
        ([], True, TypeError, 'min_units must be an integer'),
        ([], -1, ValueError, 'min_units out of range'),
        ([], 101, ValueError, 'min_units out of range'),
        ([['A', 1, True]], 0, TypeError, 'row must be a tuple'),
        ([('A', 1)], 0, ValueError, 'row must have three fields'),
        ([(1, 1, True)], 0, TypeError, 'request_id must be a string'),
        ([('', 1, True)], 0, ValueError, 'invalid request_id'),
        ([('A!', 1, True)], 0, ValueError, 'invalid request_id'),
        ([('é', 1, True)], 0, ValueError, 'invalid request_id'),
        ([('A' * 13, 1, True)], 0, ValueError, 'invalid request_id'),
        ([('A', True, True)], 0, TypeError, 'units must be an integer'),
        ([('A', -1, False)], 100, ValueError, 'units out of range'),
        ([('A', 101, True)], 0, ValueError, 'units out of range'),
        ([('A', 1, 1)], 0, TypeError, 'approved must be a Boolean'),
        ([('A', 1, True), ('B', -1, False)], 0, ValueError, 'units out of range'),
        ((), True, TypeError, 'rows must be a list'),
    ]
    for function in functions:
        for rows, threshold, expected in valid_cases:
            before = rows.copy()
            actual = function(rows, min_units=threshold)
            check_equal(actual, expected)
            check_equal(rows, before)
            if actual[0] is rows:
                raise AssertionError('output aliases input list')
            again = function(rows, min_units=threshold)
            if again[0] is actual[0]:
                raise AssertionError('results share list ownership')
            actual[0].append(('local', 999))
            check_equal(again, expected)
            check_equal(rows, before)
        for rows, threshold, error_type, message in invalid_cases:
            before = repr(rows)
            expect_error(function, rows, threshold, error_type, message)
            check_equal(repr(rows), before)
        check_equal(function([('Z', 0, True)]), ([('Z', 0)], 0))
        check_equal(function(normal, min_units=3), valid_cases[0][2])

    # Demonstrate that reduce is unnecessary for this integer total.
    ranked, total = report_chain(normal, min_units=3)
    check_equal(reduce(add, (row[1] for row in ranked), 0), total)
    check_equal(reduce(add, [], 0), sum([]))
    print(ranked)
    print('total', total)
    print('guided checks passed')


if __name__ == '__main__':
    run_checks()
```

Expected output:

```text
[('C', 15), ('B', 9), ('A', 9)]
total 33
guided checks passed
```

The validation helpers are intentionally separate from selection and transformation. `qualifies` and `charge` operate on validated records only; they are internal helpers, not separately validated public entry points. The chain uses a lambda to bind the per-call threshold to a one-argument predicate. This lambda is consumed before the enclosing function returns; there is no loop-created late-binding defect. The named `charge` and `credit_key` functions express the two distinct meanings of a transformation and an ordering key. The loop version makes the invariant particularly visible. The comprehension is concise for this single condition and transformation. The `reduce` check establishes numerical equivalence to the `sum` policy on the example and empty input; it is not the preferred implementation.

### 9.5 Verification strategy and failure analysis

Do not conclude that the three versions are correct merely because they agree. They share `qualifies`, `charge`, `validate` and `finish`, so a bug in one helper could affect all three. Independently construct expectations directly from the specification: manually enumerate accepted rows, calculate charges using repeated addition, and insert each output at the first position with strictly lower credits. That last rule preserves ties. Use this independent approach in a test oracle for several small inputs. Do not use `finish()` or the production key function to compute the expected result.

Important invariants include input list equality before and after execution; a fresh result list each call; every accepted occurrence appears exactly once; total equals the independent sum; adjacent credits never increase; equal-credit IDs retain encounter order; and all malformed rows are rejected even if they would fail selection. Exercise both success and failure paths, and rerun a known valid case after rejection to detect retained state.

### 9.6 Independent variation

Without copying the implementation, change the report policy to **four** credits per unit and an upper-inclusive usage cutoff (`units <= max_units`). Write a fresh contract and at least six expected cases before coding. Preserve approved-only selection, zero values, duplicate occurrences, stable descending ties, input validation and ownership. Implement a loop first, then one functional representation; compare against the independent insertion oracle. Include `max_units=0`, exact boundary, rejected malformed rows and repeated calls. Explain how the order of filter and map would affect this revised policy. Record your actual results and justify any mismatch; do not revise expected outputs simply to match the program.

## 10. Independent programming exercises

Complete these without copying the guided solution. Use small synthetic inputs, write expected results before execution and retain your failed attempts with corrective reasoning. These are assignments, not completed implementations.

### Exercise A — Clean numeric readings without losing zero

Design a function accepting a list of exact integers or `None`. Reject any other type, including Boolean. Remove only `None`; convert surviving values from synthetic units to double units. Return a new list in encounter order. Implement it once using `map` and `filter`, and once with a comprehension. Decide whether validation belongs before filtering and explain why. Required examples: `[None, 0, -2, 3]` → `[0, -4, 6]`; `[]` → `[]`; `[None, True]` raises `TypeError`. Include duplicate and repeated-call checks. As a variation, allow only nonnegative integers and explain why that is a separate contract change.

### Exercise B — Pairwise error measurements

Given two lists of exact integers (`predicted`, `actual`), reject length mismatches and invalid element types before mapping. Compute absolute error for each aligned pair, and return the error list and total. Use a two-argument mapping function, then an explicit loop. Required examples: `[3, 7, 0]` and `[1, 7, 2]` → `([2, 0, 2], 4)`; two empty lists → `([], 0)`; unequal lengths → `ValueError`. Do not silently discard a missing label. Document whether negative values are allowed; they are allowed in the example contract. This is an arithmetic exercise, not a model quality certification.

### Exercise C — Fold a meaningful state

Implement a function taking a finite list of exact integers and returning `(count, total)` by updating a two-field accumulator using `reduce`. Use `(0, 0)` as the initializer. Then implement a simple loop with two variables. Required outputs: `[2, -1, 0]` → `(3, 1)` and `[]` → `(0, 0)`. Explain why an immutable tuple accumulator avoids accidentally sharing a mutable default. Reject invalid element types consistently. Compare the readability of the loop and reducer; do not choose reduction merely because the lesson discusses it.

### Exercise D — Stable ranking of evaluation results

Accept a list of `(run_id, score, duration)` records. Define and enforce exact types and reasonable integer bounds before sorting. Rank by score descending and duration ascending, preserving encounter order when both fields tie. Return a new list. Required example: `[('B', 90, 5), ('A', 90, 5), ('C', 90, 3), ('D', 80, 1)]` → `[('C', 90, 3), ('B', 90, 5), ('A', 90, 5), ('D', 80, 1)]`. Include empty, malformed record, equal-score unequal-duration, and input-preservation tests. Write an independent insertion oracle without `sorted()`. Explain why `reverse=True` alone is insufficient for mixed directions.

For each exercise, deliver a brief contract, a pseudocode plan, one manual trace, runnable code, at least one negative test, a boundary test, and an explanation of your implementation choice. The variation is mandatory practice, not a separate curriculum file.

## 11. Systematic debugging and common mistakes

Use the first divergent stage, not the final total alone, to locate an error. For a failing report, write the raw input, expected selected occurrences, expected transformed rows, expected ordering and expected total. Compare each intermediate value on a *fresh traversal*. Instrumenting an iterator by converting it to a list changes its consumption state; never assume the diagnostic step is observationally neutral.

D15 — Diagnose and repair the consumed-iterator defect.

```python
charges = map(lambda value: value * 3, [2, 3])
print('first total', sum(charges))
print('lost report', sorted(charges, reverse=True))

charges = list(map(lambda value: value * 3, [2, 3]))
print('fixed total', sum(charges))
print('fixed report', sorted(charges, reverse=True))
```

Expected output:

```text
first total 15
lost report []
fixed total 15
fixed report [9, 6]
```

The defect is not in sorting; the iterator was exhausted by `sum`. Repairing it by materializing at the reuse boundary is appropriate for bounded data. For huge input, consider a different contract or a one-pass summary rather than retaining everything. Do not try to rewind a generic iterator or assume reading it twice is safe.

D16 — Observe key invocation, shared ownership, and a non-mutating alternative.

```python
records = [{'id': 'B', 'credits': 3}, {'id': 'A', 'credits': 1}]
key_calls = []


def key(record):
    key_calls.append(record['id'])
    return record['credits']

ranked = sorted(records, key=key)
print(len(key_calls), [row['id'] for row in ranked])
ranked[0]['credits'] = 9
print(records[1]['credits'])

snapshot = [record.copy() for record in records]
snapshot[1]['credits'] = 2
print(records[1]['credits'], snapshot[1]['credits'])
```

Expected output:

```text
2 ['A', 'B']
9
9 2
```

The key's logging side effect is only a teaching instrument. Production key functions should usually be deterministic and free of effects. The second result demonstrates shallow sharing, not a problem with sorting itself. Copying each dictionary isolates its top-level scalar fields in this example; it would not recursively copy nested mutable objects. The guided exercise avoids the issue by using immutable row fields and newly constructed output tuples.

| Symptom | Likely cause | Verification and repair |
|---|---|---|
| Output is a map/filter representation rather than values | Iterator not consumed | Consume intentionally with a loop or list for bounded input |
| Second result is empty | Iterator already exhausted | Trace consumers; materialize once or reconstruct safely |
| Callback fails only later | Deferred execution | Catch at the consumption boundary; validate inputs |
| Zero readings disappeared | Truthiness-based selection | Test `0` separately from `None` |
| Output contains Booleans instead of records | Used map with a predicate | Use filter to select originals |
| Prediction/label count mismatch hidden | Multi-input map truncated | Enforce alignment before mapping |
| Empty reduce raises | Missing initializer | Specify identity or reject empty explicitly |
| Fold produces wrong result | Wrong seed, order or missing return | Trace accumulator after every step |
| Sort returns `None` | Assigned result of `list.sort()` | Use `sorted()` or call in-place method without assignment |
| Equal keys ordered unexpectedly | Added unintended tie-breaker or reversed list | Test stability with distinguishable tied records |
| Original input changed | In-place sort or shared mutable record | Enforce ownership and test snapshots |
| Three variants agree but answer wrong | Shared helper defect | Use independent expected values and mutate helpers in a scratch copy |

## 12. Engineering trade-offs and industry applications

Functional collection operations are widely useful because they separate traversal from domain behavior. They also appear in other languages and data tools under similar names, but their precise semantics differ. Python's `map()` is not automatically parallel; it does not invoke a distributed execution engine or use a GPU. A list comprehension is not a NumPy vectorized operation. The words map, filter and reduce express algorithmic ideas, not guarantees about implementation, parallelism or performance.

| Application | Relevant operation | Engineering consideration |
|---|---|---|
| Feature preparation | Map normalization; filter explicitly invalid observations | Keep legitimate zero values and preserve label alignment |
| Model evaluation | Map errors; aggregate error totals; sort failure examples | Define denominator, ties, missing labels and numerical policy |
| Inference monitoring | Filter accepted request records; summarize usage | Bounded local report is not a production metrics pipeline |
| Data quality | Evaluate predicates, route invalid and valid records | Silent dropping is not a validation audit; preserve reason codes |
| Backend services | Sort response rows using a named key | Stable ties help within a batch; pagination requires a deterministic contract |
| Cost optimization | Aggregate measured units and rank expensive operations | Real cost requires metering and provider-specific pricing, not synthetic factors |

Choose the simplest representation that makes the contract clear. If all you need is a number, use a specialized aggregation. If the per-item rule is named, reusable and testable, passing that callable to `map()` or `filter()` can be concise. If the transformation is local and simple, a comprehension may be easier to read. If validation, error reporting, multiple outputs or state transitions are involved, a loop often provides clearer control flow. If effects must occur, make them explicit and controlled; do not hide them behind iterator consumption.

Do not benchmark these examples to infer a universal winner. CPython implementation details, input sizes, callback cost, allocation, runtime version and data distribution influence measurements. If performance is later required, first establish correctness and comparable inputs, then measure end-to-end wall time and peak memory with a documented environment and repeated trials. Preserve error and ownership behavior during optimization.

## 13. Safe execution, evidence and AI-assisted coding verification

Use a new local study directory, a supported Python interpreter and only the standard library. No credentials, API calls, downloads, network access, cloud resources or private logs are needed. On Linux/macOS or Windows with a Python command available, check the interpreter and run the script as follows (use `python3` or `py -3.12` if those select the intended interpreter on your system):

```shell
python --version
python usage_report.py
python -O usage_report.py
```

Run each D01–D16 block separately in a fresh script or interpreter session. Do not copy the expected output into the source. For D14, the explicit checks should run both normally and with optimization. For other examples, deliberately caught exceptions are part of the intended behavior. A successful exit code alone is insufficient: compare actual outputs to expectations and confirm that negative cases fail for the right reason. Record the interpreter version, operating system, command, input, expected result, actual result and discrepancy explanation. Retain the original test cases when modifying the implementation.

Suggested evidence record:

| Field | Learner record |
|---|---|
| Script and version | Not yet recorded |
| Input and prewritten expectation | Not yet recorded |
| Actual output and exit status | Not yet recorded |
| Mutation/ownership test | Not yet recorded |
| Independent variation | Not yet recorded |
| Failure diagnosis and correction | Not yet recorded |
| AI assistance (if used) | Not yet recorded |

Use AI assistance only after writing your own problem decomposition and predicted outputs. Ask for a critique of the contract or for an explanation of a failing step, not a replacement for your independent implementation. Verify actual language behavior in the selected interpreter. Treat suggested dependencies, flags and APIs as untrusted until checked. Never paste credentials or real request data into an assistant. Review any generated changes before execution; no shell escalation, unrestricted file writes or live services are necessary here.

A useful regression challenge is to save a disposable copy of your implementation, change `>=` to `>`, run the unchanged boundary tests and confirm they fail. Restore the original and rerun. Repeat with an unauthorized tie-breaker, zero-dropping filter, incorrect charge multiplier or discarded malformed row. A passing test suite after introducing such a defect indicates missing coverage. Do not edit or delete the test to make a defective implementation pass. This is a controlled educational mutation test, not proof that all defects have been found. Remove only scratch files you created when no longer needed; retain evidence in your authorized learning workspace.

## 14. Integration with the reusable business-rule function library

The Module 04 project will integrate reusable function interfaces, explicit inputs, appropriate defaults, purity and controlled side effects, composition and verification. This lesson contributes reusable selection predicates, item transformation functions, numeric aggregation and ordering keys. In that project, define which helper consumes a finite iterable, which requires a reusable collection, and which returns a materialized result. Expose a public contract rather than leaking hidden mutable state or undocumented callback assumptions.

A possible learning-level architecture is:

```text
validated input records
    -> select records with a rule
    -> transform selected records with a named callable
    -> aggregate numeric output
    -> order report rows with a named key
    -> return data to the caller
```

The caller, not the core rule helper, should decide whether to print, store or transmit the results. This is a conceptual integration plan, not an assertion that the project is already implemented. Future Stage 1 projects such as the personal expense ledger, log investigation CLI and data quality pipeline can reuse these patterns after their own data contracts and prerequisites are satisfied. Later Data Engineering, ML and AI Engineering disciplines extend them with schema enforcement, large datasets, evaluation semantics, reproducibility and deployment. Do not introduce pandas, NumPy, distributed frameworks or a production billing system into this foundational file.

## 15. Knowledge assessment and mastery verification

Attempt these questions on paper or in a fresh script without AI assistance before checking the suggested answers. Explain why each answer follows from the operation's contract.

1. Does `map(str, [1, 2])` immediately create a list of strings?
2. What is the result of `list(filter(None, [0, None, 3, False]))`?
3. What is the difference between mapping a predicate and filtering with it?
4. What happens when mapping a two-argument function over lists of lengths 3 and 1 in the baseline?
5. What does `reduce(add, [], 0)` return? What if the seed is omitted?
6. How many reducer calls occur with one element and no initializer?
7. Calculate `reduce(sub, [8, 3, 1])` by hand.
8. Why is `sum()` appropriate for the guided total?
9. If an iterator is passed to `sum()` and then `sorted()`, what can happen?
10. What is the result of sorting `[('B', 2), ('A', 2), ('C', 1)]` by the second field descending?
11. Does a new sorted list guarantee independently owned nested dictionaries?
12. Why must the guided exercise validate a malformed row whose approval flag is false?

### Suggested answers (review only after attempting)

1. No. It constructs an iterator whose per-item results are produced on consumption.
2. `[3]`; every false-valued item is discarded, not just `None`.
3. Mapping returns one decision result per processed item; filtering returns the original items that meet the condition.
4. The mapped output ends at the shortest iterable, producing one result if the first aligned call succeeds; no mismatch error is guaranteed.
5. Zero; empty input without an initializer raises `TypeError`.
6. None; the sole item is returned directly.
7. `(8 - 3) - 1 = 4`.
8. The required aggregation is an integer total with empty identity 0; the specialized operation states that directly.
9. A successful full sum exhausts the iterator; sorting that iterator then returns an empty list.
10. `[('B', 2), ('A', 2), ('C', 1)]`; B retains its position before A among ties.
11. No. The outer container is new; references to mutable records can still be shared.
12. The public contract rejects malformed input before selection. Otherwise a predicate can hide corrupt data and silently change audit behavior.

### Mastery gate and remediation

Proposed instructional rubric for this lesson (not an approved stage-level threshold): explain at least 10 of the 12 questions accurately, including all empty-input, iterator-consumption, alignment and stable-tie questions; run and explain all 16 demonstrations; independently reproduce the three processing styles; complete the four exercises and the independent variation; pass valid, boundary, invalid and input-ownership checks; demonstrate at least one failing mutation with unchanged tests; and defend why a loop, comprehension, named callable or built-in is best for a given problem. Record evidence instead of checking boxes based on reading alone.

If a gate fails, revisit the specific mechanism. For exhaustion, trace D02/D07/D15 on paper. For missing data, compare D05/D06 with an explicit predicate. For reduction, trace D08/D09 with the seed written separately. For ties, assign distinct identifiers to tied rows and compare the original order. For shared defects, build a manual oracle rather than reusing a helper. Then attempt a new input variation without assistance and compare its result. An instructor or independent reviewer can inspect the reasoning and evidence; running the provided examples alone is not sufficient to establish mastery.

## 16. Summary and subsequent learning requirements

Mapping describes how inputs become outputs. Filtering selects original items based on truth-tested predicates. Reduction folds a traversal into a final accumulator and requires an explicit empty-input policy. Sorting derives comparable keys while retaining the records themselves; stability preserves encounter order among ties. Iterators are consumed, not automatically replayed, and a lazy stage does not make an eager consumer memory-free.

A correct pipeline requires compatible contracts, a deliberate operation order, explicit validation, documented ownership and independently derived expected results. Specialized built-ins often express intent more directly than a custom reducer; a readable loop is preferable to a clever chain when failure handling or state becomes complex. Reuse named functions and choose lambdas only when their behavior is simple and local.

This concludes the SC03 lesson sequence, but learner completion depends on your independent evidence. The next scheduled topic is SC04 `13-pure-functions-and-side-effects.md`, which formalizes the distinction between computation and observable effects. Detailed higher-order composition, testing design, iterator implementations and large-scale data processing remain in their designated later files. Do not proceed until you can explain and reproduce the concepts and the applicable curriculum gate is satisfied.
