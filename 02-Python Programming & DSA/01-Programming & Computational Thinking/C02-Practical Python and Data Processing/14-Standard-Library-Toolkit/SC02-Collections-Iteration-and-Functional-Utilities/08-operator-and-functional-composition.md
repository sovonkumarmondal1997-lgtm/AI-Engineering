# operator and Functional Composition

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C02-Practical Python and Data Processing/`  
**Module:** `14-Standard-Library-Toolkit/`  
**Subcategory:** `SC02-Collections-Iteration-and-Functional-Utilities/`  
**File:** `08-operator-and-functional-composition.md`  
**Scheduled position:** category 41/88; module 09/26  
**Baseline:** Python 3.13, standard library only.  
**Suggested study time:** 4–6 focused hours, plus independent exercises and mini-project time. This is a suggested budget, not a mastery criterion.

## 1. Purpose and learning progression

Imagine an inference monitoring application collecting service records. You want to extract latency values, normalize service names, retain records meeting a threshold, rank results by service and latency, and calculate totals. Each operation is simple, but putting all of them into one long expression can make error handling, data ownership and testing difficult.

The `operator` module provides callable equivalents of familiar Python operations and reusable tools for extracting items, accessing attributes and invoking methods. Its value is not that `add(2, 3)` looks better than `2 + 3`. Its value is that you can **pass the addition operation as data** to a function expecting a callable. Functional composition connects smaller transformations into larger ones with explicit input and output contracts. A readable program can combine these techniques with ordinary loops, conditions and named functions.

This lesson finishes SC02. It builds on C01 functions and sorting, Module 06 validation, Module 07 structured data, and the previous toolkit lessons on `functools`, bisection, and `itertools`. It supports the file-and-time toolkit project and later log processing, data-quality pipelines, model feature extraction, software API design and DSA. It does not teach advanced operator overloading, descriptors, metaprogramming, generic type systems, or distributed functional architectures; those belong to Modules 11, 13, 16, 26 and later disciplines.

### 1.1 Prerequisite diagnostic

| Required knowledge | Revision location | Demonstrate independently |
|---|---|---|
| Indexing, mappings, tuples, identity and mutation | C01 Module 02 | Show why `alias = data` does not copy a list. |
| Conditions and truth values | C01 Module 03 | Predict whether a zero count satisfies `if count`. |
| First-class functions, lambda, pure functions, composition | C01 Module 04 | Pass a function into another function without calling it first. |
| Sorting keys and stability | C01 Module 05 | Sort pairs by their second item and explain tie order. |
| Explicit validation and exceptions | Module 06 | Reject a Boolean supplied as an integer measurement. |
| CSV/JSON and incremental processing | Module 07 | Explain why a parsed dictionary still needs schema checks. |
| `partial`, heap selection and iterator exhaustion | Module 14 SC02 files 03, 06, 07 | Bind an argument and consume a `map` object twice. |
| Attributes and methods | Module 10 introductory concepts (bridge if needed) | Distinguish `object.name` from `object.name()`. |
| Test basics | Module 09 bridge | Explain an expected value and one negative test. |

Before reading further, predict the order of `sorted([('a', 3), ('b', 1), ('c', 3)], key=lambda pair: pair[1])`. Explain the difference between `sorted(records, key=get_score)` and `sorted(records, key=get_score(records))`. The first gives a callable; the second calls it before sorting. If these are unfamiliar, revisit C01 Modules 04–05 and reproduce a three-record example first.

### 1.2 Learning outcomes and method

By the end, you should be able to select an appropriate `operator` function, explain its behavior, construct and reuse extractors, distinguish computation from mutation, use stable multi-field sorting, combine transformation steps without hiding errors, and implement/test an independent small processing pipeline. For each example: predict, execute, trace, change one input, verify a failure or boundary, and explain the result without AI. Complete the guided lab before attempting the independent tasks. A copied solution or successful single execution does not establish mastery.

## 2. Setup, execution and terminology

Use a private scratch directory outside the curriculum tree. Run `python --version` and `python -c "import sys; print(sys.executable)"`. Use Python 3.13 for the core exercises; if Windows uses the Python launcher, `py -3.13` is an alternative. No external packages, network requests, credentials, special permissions, or production records are needed. Save each standalone Python block as a separate scratch script and execute `python script.py`. The guided lab has two separately named scripts. The outputs below are expected outcomes, not your own execution evidence. Preserve your evidence and delete only files you created when finished. Do not run untrusted callables or dynamically supplied method names.

| Term | Meaning |
|---|---|
| Operator | Syntax denoting an operation, such as `+`, `in`, or `<`. |
| Operand | An object on which the operation acts. |
| Callable | An object that can be invoked with parentheses; functions are one kind. |
| Higher-order function | A function that accepts or returns a callable. |
| Extractor | A callable retrieving a field, element or attribute. |
| Key function | A unary callable mapping each record to a comparison value. |
| Predicate | A callable used to decide whether an item is retained. |
| Transformation | A mapping from one representation to another. |
| Composition | Connecting functions so one function's result becomes the next function's input. |
| Fold / reduction | Combining successive values into one accumulated result. |
| Pure function | In this lesson, a deterministic computation with no externally observable side effects, for the stated inputs. |
| Side effect | A change or interaction beyond computing and returning a value. |
| Stable sort | A sort preserving relative input order among records with equal keys. |
| Invariant | A condition that must continue to hold, such as unchanged source data. |

## 3. Operators as first-class functions

### 3.1 Expressions versus callables

In `a + b`, Python evaluates the operands and performs addition. In `operator.add(a, b)`, Python calls a function that requests equivalent addition behavior. In `operator.add` without parentheses, the expression denotes the callable itself. You can store it, pass it to another function, or select it from a mapping. A function is not necessarily a value-producing calculation: it can also raise or change state.

```python
import operator

operation = operator.add
print(operation(7, 3))
print(operator.sub(7, 3))
print(operator.mul(7, 3))
print(operator.truediv(7, 2))
print(operator.floordiv(-7, 2))
print(operator.mod(-7, 2))
print(operator.add('api', '-worker'))
```

Expected output:

```text
10
4
21
3.5
-4
1
api-worker
```

The function does not force a numeric operation: adding two strings concatenates them. For the negative integer example, floor division rounds toward negative infinity: `-7 = (-4)*2 + 1`. Unsupported operands raise a `TypeError`, and numeric division by zero raises `ZeroDivisionError`. The operator functions respect Python's operand-specific semantics. They are not a type-validation mechanism.

### 3.2 API selection table

| Purpose | Syntax | `operator` callable | Important constraint |
|---|---|---|---|
| Arithmetic | `a+b`, `a-b`, `a*b` | `add`, `sub`, `mul` | Type-specific behavior; may allocate. |
| Division | `a/b`, `a//b`, `a%b` | `truediv`, `floordiv`, `mod` | Zero divisors fail for ordinary numeric types. |
| Power and signs | `a**b`, `-a`, `+a` | `pow`, `neg`, `pos` | Bound operands; arbitrary-size results can be costly. |
| Absolute value | `abs(a)` | `abs` | Built-in is usually more readable. |
| Comparison | `a < b`, `a <= b`, `a == b` | `lt`, `le`, `eq` | May dispatch to user-defined comparison behavior. |
| Comparison | `a != b`, `a > b`, `a >= b` | `ne`, `gt`, `ge` | Mixed types may not support ordering. |
| Identity | `a is b`, `a is not b` | `is_`, `is_not` | Identity is not value equality. |
| Truth | `bool(a)`, `not a` | `truth`, `not_` | Zero/empty values may be valid. |
| Bitwise | `a & b`, `a \| b`, `a ^ b`, `~a` | `and_`, `or_`, `xor`, `invert` | Not short-circuit Boolean operations. |
| Shifts | `a << b`, `a >> b` | `lshift`, `rshift` | Validate shift amounts. |
| Matrix operation | `a @ b` | `matmul` | Operand types must implement it; lists do not. |
| Membership | `value in container` | `contains(container, value)` | Argument order differs from written expression. |
| Index | `obj[key]` | `getitem` | Missing keys or indices can raise. |
| Concatenate | sequence `a+b` | `concat` | Requires suitable sequence operands. |
| Assignment/deletion | `obj[key]=v`, `del obj[key]` | `setitem`, `delitem` | Side effects; not a pure transform. |
| In-place operation | `a += b` | `iadd` | Capture returned value; may mutate. |

Prefer operator syntax for direct calculations. Prefer the callable when an API wants behavior as an argument. The underscored names such as `not_` avoid reserved keywords. The module also exposes historical double-underscore aliases; prefer the straightforward public names. Detailed numeric protocol implementation belongs to Module 13.

### 3.3 Runtime mechanism and safe operation dispatch

A conceptual call sequence is `callable + operands -> Python operation dispatch -> type-specific implementation -> result or exception`. For arithmetic, special-method lookup and reflected operations may be involved. A type can return `NotImplemented` to allow another supported operation to be tried; it is not the same as raising `NotImplementedError`. Do not assume that `operator.add(a, b)` literally means calling `a.__add__(b)` directly, because ordinary addition can involve fallback rules. The exact CPython accelerator implementation is not the public API contract.

```python
from operator import add, sub, mul

OPERATIONS = {'add': add, 'subtract': sub, 'multiply': mul}

def calculate(name, a, b):
    if type(name) is not str or name not in OPERATIONS:
        raise ValueError('unsupported operation')
    if type(a) is not int or type(b) is not int:
        raise ValueError('operands must be integers')
    if not (-1000 <= a <= 1000 and -1000 <= b <= 1000):
        raise ValueError('operand out of range')
    return OPERATIONS[name](a, b)

print(calculate('multiply', 6, 7))
try:
    calculate('power', 6, 7)
except ValueError as exc:
    print(exc)
```

Expected output:

```text
42
unsupported operation
```

This is a simple strategy selection table, not a general-purpose expression interpreter. It avoids `eval`, accepts only known operations, bounds the operands, and rejects `bool` (a subclass of `int`). A generic function registry is powerful, but arbitrary callable execution must not be delegated to untrusted configuration. The registry is assumed to be trusted application code.

## 4. Comparisons, predicates and mutation

### 4.1 Membership, equality and short circuiting

```python
from operator import contains, eq, is_, truth, and_, or_

left = [1, 2]
right = [1, 2]
print(eq(left, right), is_(left, right))
print(contains({'svc': 1}, 'svc'))
print(truth(0), truth('0'))
print(and_(6, 3), or_(6, 3))

def expensive():
    print('called')
    return True

print(False and expensive())
print(and_(False, expensive()))
```

Expected output:

```text
True False
True
False True
2 7
False
called
False
```

The final call evaluates both arguments before `and_` runs. `False and expensive()` never calls the second function. For built-in integers, `6 & 3` compares binary bits, not truthiness. Do not replace `and`/`or` with `and_`/`or_` when protecting a potentially failing operation. In data validation, `is None` is usually the correct test for a missing value; `not value` also rejects `0`, `False`, and empty collections. Comparison functions can return non-Boolean results for some custom types; our examples use built-ins.

### 4.2 Item assignment and the in-place trap

```python
from operator import add, iadd, setitem, delitem

items = [1, 2]
alias = items
new_items = add(items, [3])
print(items, new_items, items is new_items)
result = iadd(items, [4])
print(alias, result is items)
number = 10
updated = iadd(number, 5)
print(number, updated)
record = {'latency': 8, 'debug': True}
setitem(record, 'latency', 9)
delitem(record, 'debug')
print(record)
```

Expected output:

```text
[1, 2] [1, 2, 3] False
[1, 2, 4] True
10 15
{'latency': 9}
```

`iadd` performs the in-place operation when supported and returns its result. It cannot rebind a name in the caller. The integer remains 10 until the caller assigns the result. For a list, the underlying object changes and aliases observe it. `add` on lists creates a new outer list but shares element references; it does not deep-copy nested objects. `setitem` and `delitem` mutate the target and may fail with `KeyError`, `IndexError` or `TypeError` depending on the operand. Use explicit statements for visible mutations and never hide them in a sort key.

## 5. itemgetter: reusable item extraction

### 5.1 Construction and invocation

`itemgetter(key, ...)` constructs a callable. Calling it on a record performs indexing using the captured keys. One key returns the extracted object; multiple keys return a tuple in the supplied order. The construction does not inspect the future records. Validation occurs, if at all, when the extractor is called. Negative indices and slices follow the target's rules. A dictionary uses its actual keys; `itemgetter('a.b')` does not navigate a nested dictionary.

```python
from operator import itemgetter

row = {'service': 'ingest', 'latency': 42, 'region': 'east'}
get_latency = itemgetter('latency')
get_pair = itemgetter('region', 'service')
print(callable(get_latency), get_latency(row))
print(get_pair(row))
print(itemgetter(-1)(('a', 'b', 'c')))
print(itemgetter(slice(1, 3))([10, 20, 30, 40]))
try:
    itemgetter('missing')(row)
except KeyError:
    print('missing field')
```

Expected output:

```text
True 42
('east', 'ingest')
c
[20, 30]
missing field
```

The first call creates an extractor and later fetches 42. The second fetches a tuple, which is useful for multi-field sorting. Slicing a list returns a new shallow list; indexing a nested mutable object returns a reference to that object. `itemgetter` is not a copy operation and does not replace schema validation.

### 5.2 Projection and reference ownership

```python
from operator import itemgetter

records = [{'id': 'a', 'tags': ['ready']}, {'id': 'b', 'tags': []}]
get_id = itemgetter('id')
print(list(map(get_id, records)))
tags = itemgetter('tags')(records[0])
tags.append('reviewed')
print(records[0]['tags'])
copy_of_tags = list(itemgetter('tags')(records[0]))
copy_of_tags.append('local')
print(records[0]['tags'])
```

Expected output:

```text
['a', 'b']
['ready', 'reviewed']
['ready', 'reviewed']
```

When a projection contains nested mutable values, decide who owns the result. For a list of strings, a shallow copy suffices to isolate structural changes. For nested structures, a shallow copy still shares deeper values. Module 13 and later Module 14 lesson 16 cover deeper copy behavior. Prefer immutable fields at well-defined processing boundaries, where appropriate.

## 6. attrgetter: reusable attribute extraction

An attribute is a named value exposed by an object (`obj.name`); an item is accessed through indexing (`obj['name']`). `attrgetter('name')` constructs a callable that retrieves the attribute. It also supports dotted traversal and multiple attributes. Missing attributes normally raise `AttributeError`. Attribute access can invoke properties, custom lookup logic or descriptors: it is not automatically harmless or constant-time.

`SimpleNamespace` is a minimal standard-library object allowing attributes to be attached at construction. You do not need inheritance or class design to study these examples.

```python
from operator import attrgetter, itemgetter
from types import SimpleNamespace

jobs = [SimpleNamespace(name='b', priority=2),
        SimpleNamespace(name='a', priority=1)]
ordered = sorted(jobs, key=attrgetter('priority', 'name'))
print([job.name for job in ordered])
node = SimpleNamespace(meta=SimpleNamespace(region='east'), name='n1')
print(attrgetter('meta.region', 'name')(node))
try:
    attrgetter('name')({'name': 'a'})
except AttributeError:
    print('attribute not found')
print(itemgetter('name')({'name': 'a'}))
```

Expected output:

```text
['a', 'b']
('east', 'n1')
attribute not found
a
```

A plain dictionary key is not an attribute. The nested extraction conceptually performs `node.meta.region`, rather than indexing the dictionary using one dotted string. For more complex optional or nested values, write a named function with clear error handling. Do not use arbitrary user-supplied attribute paths; they can access unintended object state or trigger code in an object you do not control.

## 7. methodcaller: method invocation as a reusable operation

`methodcaller(name, *args, **kwargs)` creates a callable which, when applied to an object, retrieves the named method and invokes it with the stored arguments. Construction and execution are distinct. Return values and exceptions are those of the actual method. Unlike `attrgetter`, it calls the retrieved method. It does not automatically call the result of every intermediate attribute or accept dotted method paths as traversal instructions.

```python
from operator import methodcaller

clean = methodcaller('strip')
replace_dash = methodcaller('replace', '-', '_')
print(list(map(clean, [' api ', ' worker\n'])))
print(replace_dash('model-v1'))
print(methodcaller('split', sep=':')('a:b:c'))
values = [1, 2]
print(methodcaller('append', 3)(values))
print(values)
try:
    methodcaller('lower')(10)
except AttributeError:
    print('method unavailable')
```

Expected output:

```text
['api', 'worker']
model_v1
['a', 'b', 'c']
None
[1, 2, 3]
method unavailable
```

`strip`, `replace` and `split` return transformed values. `list.append` modifies its receiver and returns `None`. A pipeline using `map(methodcaller('append', 3), lists)` would therefore yield `None` and change the input lists as consumed. Avoid disguising commands as transformations. If the receiver type is known and arguments are not needed, `map(str.strip, strings)` is often simpler. `methodcaller` is useful when the method name and arguments are fixed by trusted code and the receiver varies. Stored mutable arguments are references; do not assume construction snapshots their contents.

## 8. Sorting and key functions

### 8.1 Key extraction versus comparison

A key callable maps a record to an orderable value. Sorting then compares keys, not the entire input record. Python's list sorting computes the key once per element during a sort, and preserves equal-key order. `sorted` constructs a new list but not new record objects. `list.sort` changes the existing list and returns `None`. Key functions should be deterministic and free of side effects, should return comparable values, and should not mutate the list being sorted.

```python
from operator import itemgetter

rows = [{'id': 'A', 'n': 2}, {'id': 'B', 'n': 1}, {'id': 'C', 'n': 2}]

def named_key(row):
    return row['n']

for key in (itemgetter('n'), lambda row: row['n'], named_key):
    print([row['id'] for row in sorted(rows, key=key)])
print([row['id'] for row in rows])
print(sorted(rows, key=itemgetter('n'))[0] is rows[1])
```

Expected output:

```text
['B', 'A', 'C']
['B', 'A', 'C']
['B', 'A', 'C']
['A', 'B', 'C']
True
```

The three keys have equivalent results for these dictionaries. The extractor states a fixed lookup, the lambda can express a small computation, and the named function allows a useful name and explicit validation. None of them automatically copies the record. The example proves stable ties and unchanged input ordering, not deep immutability.

### 8.2 Multiple fields and mixed directions

Suppose you need service ascending, latency descending, and arrival order for exact ties. Python compares tuple keys lexicographically, so a key `(service, -latency)` expresses those directions for numeric latency. Another approach sorts the secondary key first, then the primary key, relying on stability. Applying `reverse=True` to a two-field tuple key reverses both fields, not just the second one.

```python
from operator import itemgetter

rows = [('api', 8, 'a'), ('db', 9, 'b'), ('api', 12, 'c'),
        ('api', 12, 'd'), ('db', 2, 'e')]
ascending = sorted(rows, key=itemgetter(0, 1))
mixed = sorted(rows, key=lambda r: (r[0], -r[1]))
secondary = sorted(rows, key=itemgetter(1), reverse=True)
primary = sorted(secondary, key=itemgetter(0))
print([r[2] for r in ascending])
print([r[2] for r in mixed])
print(mixed == primary)
```

Expected output:

```text
['a', 'c', 'd', 'e', 'b']
['c', 'd', 'a', 'b', 'e']
True
```

Trace the mixed sort: within `api`, latency 12 precedes 8; `c` and `d` tie and keep arrival order. Within `db`, latency 9 precedes 2. The primary key keeps `api` before `db` regardless of latency. Use a tuple key for a compact rule when all transformations are obvious; use stable passes for mixed directions that cannot be represented by simple numeric negation. Validate missing or incomparable values first. For floats, define a deliberate non-finite-value policy, because NaN is not an ordinary totally ordered numeric value.

### 8.3 Key computation count and missing data

```python
from operator import itemgetter

rows = [{'score': 5}, {'score': 1}, {'score': 5}]
calls = []

def observed_key(row):
    calls.append(row['score'])  # diagnostic only, not a production key
    return row['score']

print([r['score'] for r in sorted(rows, key=observed_key)])
print(len(calls))
try:
    sorted([{'score': 1}, {}], key=itemgetter('score'))
except KeyError:
    print('schema violation')
```

Expected output:

```text
[1, 5, 5]
3
schema violation
```

The instrumentation is deliberately stateful to demonstrate key-call count; remove it in normal domain logic. Never catch the missing field by silently substituting zero unless zero is a legitimate documented default. If missing scores are allowed, separate them from valid scores or use a key with an explicit missing indicator. Do not compare `None` directly with ordinary numbers.

## 9. Functional transformations and composition

### 9.1 Mapping, filtering and argument binding

`map` applies a callable to items as the result iterator is consumed. `filter` keeps items when a predicate is truthy. With multiple iterables, Python 3.13 `map` stops at the shortest; check lengths beforehand when mismatches are errors. `filter(None, iterable)` removes falsy values, not only missing values. A comprehension or loop often makes validation clearer. `partial` binds selected arguments to make a callable compatible with another interface. Bind the correct operand for noncommutative operations.

```python
from operator import add, mul, sub, ge
from functools import partial
from itertools import starmap, repeat

print(list(map(add, [1, 2], [10, 20, 30])))
print(list(starmap(mul, [(2, 3), (4, 5)])))
print(list(map(mul, [1, 2, 3], repeat(1000))))
print(partial(sub, 10)(3))
print(list(filter(partial(ge, 5), [0, 5, 8])))
print(list(filter(None, [0, None, 2, False, 3])))
```

Expected output:

```text
[11, 22]
[6, 20]
[1000, 2000, 3000]
7
[0, 5]
[2, 3]
```

`partial(ge, 5)` tests `5 >= x`, not `x >= 5`. For a minimum threshold, use a named predicate `at_least(value, threshold)` and bind `threshold` by keyword. `repeat(1000)` is infinite, but `map` has a finite first input, so the example terminates. Never materialize a pipeline of entirely infinite inputs without a limit. For multi-argument functions with paired inputs, `starmap` consumes tuples and unpacks them. `zip(strict=True)` from the earlier lesson can expose mismatched lengths if fully consumed.

### 9.2 Composition direction and intermediate contracts

Mathematically `(g ∘ f)(x) = g(f(x))`. In a data pipeline, name the stages in execution order: `raw -> validate -> normalize -> transform -> result`. Validation should run before operations that could disguise malformed data. There is no universal `compose` function in this module. You can use nested calls, a named function, or a small reusable helper if you repeatedly need the same pattern.

```python
from operator import methodcaller

strip = methodcaller('strip')
lower = methodcaller('lower')

def validate_text(value):
    if type(value) is not str:
        raise ValueError('expected text')
    if len(value) > 32:
        raise ValueError('text too long')
    return value

def normalize_service(value):
    clean = lower(strip(validate_text(value)))
    if not clean:
        raise ValueError('empty service name')
    return clean

def compose(first, second):
    def composed(value):
        return second(first(value))
    return composed

normalize_only = compose(strip, lower)
print(normalize_only(' API '))
print(normalize_service(' Worker '))
try:
    normalize_service(42)
except ValueError as exc:
    print(exc)
```

Expected output:

```text
api
worker
expected text
```

Trace `normalize_service`: type/length validation returns the original string; stripping returns the string without edge whitespace; lowercasing creates the normalized value; the nonempty rule checks the transformed value. If a stage raises, subsequent stages do not run. The closure captures callables and invokes them later. It does not guarantee purity or enforce types. `normalize_only` intentionally omits validation and is only appropriate for already trusted strings. Do not replace a clear named pipeline with an elaborate generic composition framework for a small problem.

### 9.3 Lazy stage execution and failures

```python
from operator import itemgetter

rows = [{'n': 2}, {}, {'n': 4}]
values = map(itemgetter('n'), rows)
print(next(values))
try:
    next(values)
except KeyError:
    print('failure when consumed')
```

Expected output:

```text
2
failure when consumed
```

The missing-key failure occurs when the consumer pulls the malformed row, not when `map` is constructed. Some earlier items have already been processed. Do not promise all-or-nothing behavior if a lazy pipeline writes to a file or network as it consumes input. For small bounded data, validate everything before publishing; for streaming data, define staging, failure accounting and commit/recovery policies. Do not attempt to resume arbitrary failed iterators without a documented contract. Resources belong to the caller or the clearly identified owner: a `map` object does not automatically manage a file's lifetime.

## 10. Reduction, accumulation and selection

`functools.reduce(function, iterable, initial)` repeatedly feeds an accumulator and next value into a binary callable. In Python 3.13 the initializer is positional. Without it, an empty input raises `TypeError`; one element is returned unchanged. Use the operation's appropriate identity if one exists: 0 for integer addition, 1 for integer multiplication. A left fold has a defined order. Subtraction and floating-point addition can be sensitive to order or grouping. For ordinary totals use `sum`; for products use `math.prod`; for accurate floating totals consider `math.fsum`. For intermediate states use `itertools.accumulate`.

```python
from functools import reduce
from itertools import accumulate
from operator import add, mul, sub
from math import prod

values = [2, 3, 4]
print(reduce(add, values, 0), sum(values))
print(reduce(mul, values, 1), prod(values))
print(list(accumulate(values, add)))
print(reduce(sub, [10, 3, 2]))
print(reduce(add, [], 0))
try:
    reduce(add, [])
except TypeError:
    print('empty reduction without initial')
```

Expected output:

```text
9 9
24 24
[2, 5, 9]
5
0
empty reduction without initial
```

The subtraction is `(10 - 3) - 2 = 5`, not `10 - (3 - 2) = 9`. A reduction using repeated list concatenation copies increasingly large intermediate lists and can become quadratic for many small lists. Use `chain.from_iterable` or extend an explicitly owned list instead. Never use `reduce` merely to avoid writing a loop: an accumulator with several invariants may be easier to understand as named variables and explicit statements.

## 11. Choosing tools, costs and performance

| Need | Default choice | Alternative or limitation |
|---|---|---|
| Direct arithmetic or comparison | Ordinary syntax | Callable equivalents for higher-order APIs. |
| One fixed item or attribute | `itemgetter` / `attrgetter` | Named function for nested validation or defaults. |
| Fixed method plus bound arguments | `methodcaller` | Explicit function for complex behavior. |
| Small computed sort key | lambda or named function | Extractor for simple lookup. |
| Multi-stage domain pipeline | Named steps | General composition only when recurring and readable. |
| Map/filter with simple expression | Comprehension | `map`/`filter` for laziness or reusable callable. |
| Aggregate one numeric total | `sum` | `reduce` for a genuine custom fold. |
| Select min/max or top-k | `min`, `max`, `heapq` | Full sort if all ranking is needed. |
| Change existing object | Explicit mutation | In-place operator only with clear ownership. |

For n bounded records and a fixed number of simple fields, projection/filtering/validation takes O(n) operations. List or tuple indexing is typically O(1); ordinary dictionary lookup is expected O(1) with conventional hashing, not a worst-case guarantee. An extractor doing d nested lookups has cost dependent on each lookup and d. String cleaning costs proportional to input length; arbitrary user-defined operations need not have these costs. A lazy pipeline retains little intermediate state if all stages and the consumer do likewise. Materializing a result needs storage proportional to retained output. Sorting a finite list generally uses O(n log n) worst-case comparisons with adaptive behavior on ordered data; a new list plus keys and sorting workspace can use O(n) extra references/storage. Two stable sort passes have the same asymptotic bound but additional work. Key functions are evaluated once per record per pass. Python integer operations on unbounded values are not always constant-cost. Bound string lengths and numeric magnitudes as well as counts.

Avoid claiming extractors are always faster than lambdas. CPython may implement them with optimized machinery, but call overhead, record size, allocation, sorting and other work affect the result. The following experiment measures two equivalent ranking operations, not the entire application. It uses fixed, synthetic in-memory data and no filesystem or network.

```python
from operator import itemgetter
from timeit import repeat

rows = [{'n': (i * 17) % 97} for i in range(1000)]
a = itemgetter('n')
b = lambda row: row['n']
print(sorted(rows, key=a) == sorted(rows, key=b))
for name, key in [('itemgetter', a), ('lambda', b)]:
    times = repeat(lambda: sorted(rows, key=key), repeat=3, number=20)
    print(name, round(min(times) * 1_000_000 / 20, 2), 'us/call')
```

Expected properties: first line `True`; each operation reports a nonnegative measured duration, not a fixed value. Both keys are constructed outside the timed calls. Sorting and allocation are included; input construction is excluded. Record the interpreter and workload. Repeat with different data order and sizes, compare medians or distributions as needed, and do not generalize one best-of-three sample to production workloads. Stop if workloads are unexpectedly slow; no benchmark is required to prove semantic correctness.

## 12. Guided practical lab — service latency ranking toolkit

**Level:** intermediate. **Purpose:** compose validation, normalization, selection, ranking, projection and aggregation with transparent contracts. **Prerequisites:** §§3–11, basic functions, dictionaries, exceptions and unit testing. **Tools:** Python 3.13, `operator`, `functools`, `unittest`, a private scratch directory. No dependencies or network access. This is an educational in-memory batch, not a live monitoring service.

### 12.1 Problem and acceptance contract

A small synthetic service batch contains dictionaries with exactly `id`, `service`, and `latency_ms`. Return a report containing qualifying rows, their IDs, record count and total latency. The service name is normalized to lowercase after trimming. A row qualifies when latency is at least the caller's threshold. Rank first by normalized service ascending, then latency descending; retain arrival order for exact ties. IDs are labels, not unique identifiers; repeated IDs are allowed. Preserve original input and return independent row dictionaries. Fail fast on any malformed row, even one that would be filtered out. No partial report is returned.

| Field | Contract |
|---|---|
| `rows` | Exact list, length 0–1,000; caller owns it and must not change it during processing. |
| `threshold` | Exact int, 0–1,000,000 inclusive; reject bool. |
| Each row | Exact dict, exactly three required string keys; extra keys rejected. |
| `id` | Exact str, 1–32 ASCII letters, digits, hyphens or underscores; no normalization. |
| `service` | Exact str, at most 32 characters before normalization; trim ASCII spaces, then require 1–32 ASCII letters, digits, hyphens or underscores. |
| `latency_ms` | Exact int, 0–1,000,000 inclusive; zero is valid. |
| Output | Dictionary with `rows` (new list of new row dictionaries), `ids` (list of labels in ranked order), `count` (int), `total_ms` (int). Empty result yields empty lists and zero totals. |
| Errors | `ValueError` for contract violations; no raw input echoed. Unexpected programming/environment errors propagate. |

Design before coding: separate shape and domain checks from normalization; ensure every result-affecting rule is explicit. Use stable sorting in two passes rather than reversing all fields. All string sizes, integer magnitudes and record counts are bounded. Do not accept arbitrary object subclasses, callable names or method paths from the input. These checks are a lab-level contract for already decoded, ordinary Python data, not a sandbox for arbitrary malicious objects or a transport-level byte limit.

```text
owned by caller: list[dict]
        |
        v
validate batch/config -> validate row -> normalize (new dict)
        |                                    |
        |                                  filter >= threshold
        |                                    |
        |                               stable latency DESC
        |                                    |
        |                               stable service ASC
        |                                    |
        +-- errors propagate          project IDs + sum + count
                                             |
                                       complete report
```

### 12.2 Implementation walkthrough

Save the next block as `ranking.py` in your scratch directory, not as a new canonical roadmap file. The helper `valid_label` defines the narrow permitted alphabet. Validate the raw record before normalization; normalized emptiness is checked in validation, and a new dict is created in `normalize_row`. Both use the same deterministic stripping policy. `normalize_validated` is the explicit two-stage composition. The filter binds the threshold by keyword. The first sort consumes the entire lazy pipeline, so an invalid low-latency record also raises before a report can be returned. A second in-place sort modifies only the locally owned list. Projection extracts scalar values and the report has no shared mutable rows with the input.

```python
from functools import partial
from operator import itemgetter, methodcaller
from string import ascii_letters, digits

MAX_ROWS = 1000
MAX_MS = 1_000_000
FIELDS = {'id', 'service', 'latency_ms'}
ALPHABET = frozenset(ascii_letters + digits + '-_')
strip_spaces = methodcaller('strip', ' ')
lower = methodcaller('lower')
get_id = itemgetter('id')
get_service = itemgetter('service')
get_latency = itemgetter('latency_ms')


def valid_label(value):
    return (type(value) is str and 1 <= len(value) <= 32
            and all(ch in ALPHABET for ch in value))


def validate_row(row):
    if (type(row) is not dict or len(row) != 3
            or any(type(key) is not str for key in row)
            or set(row) != FIELDS):
        raise ValueError('invalid row fields')
    if not valid_label(row['id']):
        raise ValueError('invalid id')
    service = row['service']
    if (type(service) is not str or len(service) > 32
            or not valid_label(strip_spaces(service))):
        raise ValueError('invalid service')
    latency = row['latency_ms']
    if type(latency) is not int or not 0 <= latency <= MAX_MS:
        raise ValueError('invalid latency')
    return row


def normalize_row(row):
    # Internal helper: requires a successfully validated row.
    return {'id': get_id(row),
            'service': lower(strip_spaces(get_service(row))),
            'latency_ms': get_latency(row)}


def normalize_validated(row):
    return normalize_row(validate_row(row))


def at_least(row, *, threshold):
    return get_latency(row) >= threshold


def rank_services(rows, *, threshold=0):
    if type(rows) is not list or len(rows) > MAX_ROWS:
        raise ValueError('invalid batch')
    if type(threshold) is not int or not 0 <= threshold <= MAX_MS:
        raise ValueError('invalid threshold')
    normalized = map(normalize_validated, rows)
    selected = filter(partial(at_least, threshold=threshold), normalized)
    ranked = sorted(selected, key=get_latency, reverse=True)
    ranked.sort(key=get_service)
    return {'rows': ranked, 'ids': list(map(get_id, ranked)),
            'count': len(ranked), 'total_ms': sum(map(get_latency, ranked))}


if __name__ == '__main__':
    sample = [
        {'id': 'a', 'service': ' DB ', 'latency_ms': 10},
        {'id': 'b', 'service': 'API', 'latency_ms': 20},
        {'id': 'c', 'service': ' api ', 'latency_ms': 20},
        {'id': 'd', 'service': 'api', 'latency_ms': 0},
        {'id': 'e', 'service': 'db', 'latency_ms': 30},
    ]
    report = rank_services(sample, threshold=10)
    print(report['ids'])
    print(report['count'], report['total_ms'])
    print(sample[0]['service'] == ' DB ')
```

Expected output:

```text
['b', 'c', 'e', 'a']
4 80
True
```

### 12.3 Dry run and reasoning

| Input ID | Normalized service | Latency | Retained at threshold 10? |
|---|---|---:|---|
| a | db | 10 | Yes, inclusive boundary |
| b | api | 20 | Yes |
| c | api | 20 | Yes |
| d | api | 0 | No |
| e | db | 30 | Yes |

First sorting by latency descending produces `e,b,c,a`; the service sort preserves the relative order within each service, giving `b,c,e,a`. The total is 20+20+30+10 = 80. Normalization produces a new dictionary for each accepted or filtered row; none of the input dictionaries is modified. The complete report is created only on success. There is no external resource to release in this pure in-memory function. If adapted to file inputs later, the caller must open/close the file and enforce byte limits before creating the list.

Complexity: n input rows and m selected rows, bounded labels; O(n) validation and normalization, O(m log m) comparison work for sorting, O(m) aggregation. The selected normalized rows and sort workspace need O(m) extra storage; input already needs O(n). This is not constant-memory streaming. With bounded strings, integers and number of rows, the intended data processing is bounded, not a measured byte guarantee. The report returns lists and dictionaries deliberately, so callers may mutate their owned report without affecting the source.

### 12.4 Test plan and executable checks

Create `test_ranking.py` beside `ranking.py`. `unittest.TestCase` provides assertion methods which are executed in optimized Python as well. A test must compare actual behavior with an expected result; using the same implementation to compute both can hide defects. `deepcopy` snapshots these small synthetic records for mutation checks. Each test gets its own data and makes no changes to external systems.

```python
import unittest
from copy import deepcopy
from ranking import rank_services


def row(label, service='api', latency=0):
    return {'id': label, 'service': service, 'latency_ms': latency}


class RankingTests(unittest.TestCase):
    def test_mixed_order_and_ties(self):
        rows = [row('a', 'DB', 10), row('b', ' API ', 20),
                row('c', 'api', 20), row('d', 'api', 0),
                row('e', 'db', 30)]
        result = rank_services(rows, threshold=10)
        self.assertEqual(result['ids'], ['b', 'c', 'e', 'a'])
        self.assertEqual(result['count'], 4)
        self.assertEqual(result['total_ms'], 80)
        self.assertEqual(result['rows'][0], row('b', 'api', 20))

    def test_boundary_zero(self):
        self.assertEqual(rank_services([row('z')])['ids'], ['z'])
        self.assertEqual(rank_services([row('z')], threshold=1)['count'], 0)

    def test_empty(self):
        self.assertEqual(rank_services([]),
                         {'rows': [], 'ids': [], 'count': 0, 'total_ms': 0})

    def test_source_and_output_ownership(self):
        source = [row('z', ' API ', 5)]
        before = deepcopy(source)
        report = rank_services(source)
        self.assertEqual(source, before)
        self.assertIsNot(report['rows'][0], source[0])
        report['rows'][0]['service'] = 'changed'
        self.assertEqual(source, before)

    def test_malformed_even_below_threshold(self):
        with self.assertRaises(ValueError):
            rank_services([row('good', latency=3), row('bad', ' ', 0)],
                          threshold=3)

    def test_invalid_measurement(self):
        for value in (True, -1, 1_000_001, 2.5, '3', None):
            with self.subTest(value=value), self.assertRaises(ValueError):
                rank_services([row('a', latency=value)])

    def test_invalid_fields(self):
        for value in ({}, {'id': 'a', 'service': 'api', 'latency_ms': 1, 'extra': 0},
                      ['a', 'api', 1], row('a b'), row('a', '\tapi'),
                      row('a', 'x' * 33), row('a', 'é')):
            with self.subTest(value=value), self.assertRaises(ValueError):
                rank_services([value])

    def test_threshold(self):
        for value in (True, -1, 1_000_001, '0', None):
            with self.subTest(value=value), self.assertRaises(ValueError):
                rank_services([], threshold=value)

    def test_batch_limit(self):
        self.assertEqual(rank_services([row('a')] * 1000)['count'], 1000)
        with self.assertRaises(ValueError):
            rank_services([row('a')] * 1001)
        with self.assertRaises(ValueError):
            rank_services((row('a'),))

    def test_maximum_latency(self):
        self.assertEqual(rank_services([row('a', latency=1_000_000)],
                                       threshold=1_000_000)['total_ms'], 1_000_000)

    def test_duplicate_ids(self):
        result = rank_services([row('a', latency=2), row('a', latency=3)])
        self.assertEqual(result['ids'], ['a', 'a'])
        self.assertEqual(result['total_ms'], 5)

    def test_failure_does_not_mutate(self):
        rows = [row('a', ' DB ', 4), row('b', '')]
        before = deepcopy(rows)
        with self.assertRaises(ValueError):
            rank_services(rows)
        self.assertEqual(rows, before)


if __name__ == '__main__':
    unittest.main()
```

Run `python ranking.py`, `python -m unittest -v test_ranking`, and `python -O -m unittest -v test_ranking`. Expected: the sample output above and 12 passing test methods in each mode. The number of test methods is not the number of subcases. A failing test is a reason to inspect the contract, not weaken it. Check exact output order, not just membership. The caller receives no report when validation fails. Use no credentials, production files or network. Remove the scratch files after preserving evidence if desired.

### 12.5 Guided activities and independent variation

1. Predict the output for threshold 0 and 31 before execution. Check totals manually and compare source data to a saved copy.
2. Replace the two stable passes with a single named key returning `(service, -latency_ms)`. Predict equal-key behavior; rerun unchanged tests. Explain why one key may be simpler for this case.
3. Replace `map` and `filter` with an explicit loop that validates and normalizes every record before deciding selection. Explain the differences in readability and execution timing. Do not catch and discard validation errors.
4. Temporarily change `>=` to `>` and confirm at least one test fails; restore it and rerun. Then create your own tests for exactly 32 characters, whitespace-only service, and report-row independence for repeated input references.

Deliver the two scratch scripts, a transcript, a decision note comparing loop versus callable pipeline, and a short explanation of ownership and complexity. Mastery requires your own variation and negative tests, not just copying the demonstration.

## 13. Independent exercises — solutions withheld

All tasks use Python 3.13 standard library, small synthetic inputs and a private scratch directory. No additional canonical files are required. For each, predict outputs, implement independently without AI, run positive/boundary/invalid tests, record actual outcomes, explain complexity and clean up only your own scratch files. Use explicit exceptions for untrusted input; don't rely on assertions. The expected results below are test oracles, not complete solutions. All limits are teaching choices.

### Exercise A — extraction and mixed-direction ranking (beginner)

**Objective / prerequisites:** §§5, 8; practice itemgetter and stable ordering. **Contract:** list of at most 50 tuples `(label, category, score)`; each label/category nonempty ASCII letters (max 16), score exact integer 0–100. Reject wrong type/shape and out-of-range score with `ValueError`. Return a new list of original immutable tuples sorted by category ascending then score descending; ties stable. Input unchanged. Example `[('x','B',9), ('y','A',2), ('z','A',2), ('w','A',4)]` yields labels `w,y,z,x`. Empty yields `[]`. **Guidance:** define validation and compare one tuple key against stable two-pass sorting. Hints: (1) identify the secondary key; (2) use the stable property; (3) validate before calling sorting. **Verify:** 0 and 100, equal scores, missing tuple fields, bool, oversize batch, and unchanged original list. **Costs:** O(n log n) worst-case sorting, O(n) output. **Evidence:** original/actual order and tests, plus rationale for your key choice. **Acceptance:** all examples and invalid cases pass, including independent tie case.

### Exercise B — reusable method transformations (beginner/intermediate)

**Objective / prerequisites:** §§6–9; practice `methodcaller`, named steps and error propagation. **Contract:** exact list up to 50 exact strings of length 0–64; trim ASCII spaces, replace hyphens with underscores, lowercase, reject empty or non-ASCII-letter/digit/underscore results. Return fresh list, keep order and duplicates. Example `[' API-v2 ', 'WORKER']` -> `['api_v2', 'worker']`; empty list -> `[]`; `['  ']`, `['é']` and `[2]` raise `ValueError`. **Guidance:** separate validation of raw type/size and validation after normalization. Hints: use `methodcaller('replace', '-', '_')`; compare an ordinary string method with the callable; avoid arbitrary method names. **Verify:** 64/65-char boundaries, duplicates, original unchanged, and invalid data late in list. **Costs:** O(total characters), O(output characters). **Evidence:** code, trace and tests. **Acceptance:** all valid input retained in order; failures produce no result and leave source untouched.

### Exercise C — fold versus running totals (intermediate)

**Objective / prerequisites:** §§9–10, numerical utilities and itertools. **Contract:** list of 0–100 signed exact integers between -1,000 and 1,000. Return dict with `total` and `running` list, including each prefix sum (not an initial zero). Empty -> `{'total': 0, 'running': []}`. `[3,-5,2]` -> `{'total': 0, 'running': [3,-2,0]}`. Reject bool, float and wrong container. **Guidance:** validate, then compare `reduce`, `sum` and `accumulate`; choose simplest total. Hints: accumulator identity, left-to-right order, distinction between final and intermediate state. **Verify:** empty/single, cancellation, limits, invalid late value. **Costs:** O(n), O(n) output. **Evidence:** trace and independently calculated totals using a loop. **Acceptance:** exact results and input unchanged; explain why subtraction cannot be freely reordered.

### Exercise D — bounded transformation registry (intermediate)

**Objective / prerequisites:** §§3–4, 9; trusted operation dispatch. **Contract:** a list of at most 100 triples `(operation, a, b)` with operations `add`, `subtract`, `multiply`, operands exact ints -100..100. Return list of integer results, preserve order. `[('subtract', 8, 3), ('multiply', 4, -2)]` -> `[5,-8]`; empty -> `[]`. Reject unknown names, malformed tuples and invalid operands. No dynamic evaluation/imports or arbitrary attribute access. **Guidance:** fixed registry; validate all inputs before dispatch; use readable stages. Hints: noncommutative order; check type before dictionary lookup; keep registry private to trusted program. **Verify:** unsupported operation, wrong length, bool, 100/101 limits, negative arithmetic and input unchanged. **Costs:** O(n) for bounded operands, O(n) output. **Evidence:** code, contract tests, explain why operation names are allowlisted. **Acceptance:** exact outputs and no side effects on invalid input; independently modify to support a new approved operation and defend its validation.

## 14. Integrated mini-project — service quality report CLI

This is a learner-created scratch project, not the canonical Module 14 project. Implement a small CSV-to-JSON report for synthetic service observations. Reuse the principles, not the guided solution verbatim. **Prerequisites:** Module 07 CSV, JSON, CLI, logging and paths, Module 06 exceptions, §§3–13. **Goal:** demonstrate independently that input validation, normalization, selection, ordering and output publication remain separate. **Tools:** `csv`, `json`, `argparse`, `pathlib`, `operator`, `unittest`; no external libraries or infrastructure.

### Contract and architecture

Input UTF-8 CSV, exact header `id,service,latency_ms`, at most 100 rows and 16 KiB (16,384 bytes); ASCII decimal digits only for latency, 1–7 digits, 0..1,000,000. Fields follow lab rules otherwise. Input must be a regular file in a private scratch directory; accept only a fixed local fixture path or simple filename with no separators, no symlinks and no output overwriting. Read at most 16,385 bytes in binary mode to detect an oversize fixture before UTF-8 decoding; parse in memory with `csv` and explicit newline handling (e.g. `io.StringIO(text, newline='')`). This educational contract assumes no adversarial concurrent filesystem modifications. Reject wrong header, wrong field count, CSV syntax errors under the chosen strict Python CSV dialect, invalid field values and oversized data. If stricter quoting grammar than Python’s parser is required, define and verify it separately; this lab uses the parser-defined dialect. Do not use split(',') or truncate invalid records. Use strict CSV parsing plus explicit shape and field validation; strict parser mode alone is not a schema guarantee.

Require `--threshold` (integer 0..1,000,000) and one input filename. Output a single JSON object on stdout containing the four guided report fields; stderr holds safe diagnostics. Exit 0 on success, nonzero on usage/data/I/O failure. No stdout report for validation failure. Prepare JSON string before writing; stdout failure can still expose partial output, so don't claim transactional output. Preserve source bytes. Use exact ordering and count; no current-time or randomness dependency.

```text
argparse -> config validation -> bounded fixture read -> decode/CSV parse
      -> row validation -> normalize -> select -> rank -> aggregate
      -> JSON encoding -> stdout
                         failures -> stderr + nonzero exit
```

### Implementation guidance and acceptance

Start with written contracts and fixtures. Build a pure transformation function first, then add parsing, then CLI orchestration. Write tests against the pure function and a small subprocess CLI check using your own interpreter (`sys.executable`), argument list, `shell=False`, and a short timeout (5 seconds). Keep subprocess implementation details to the later dedicated lesson. If unfamiliar, test `main(argv)` directly with captured streams first and flag subprocess verification pending. Do not pass untrusted shell strings. Use a temporary directory you own and context-managed file handles. Avoid logging raw malformed values. Stop on unexpected filesystem errors. Remove only fixtures and generated scratch artifacts after evidence is recorded.

Fixture:

```csv
id,service,latency_ms
x, API ,20
y,db,5
z,api,20
w,DB,30
```

At threshold 20, IDs `x,z,w`, count 3, total 70; row dictionaries contain `api,api,db` respectively. Test exact threshold inclusion, zero, empty data (header only), equal-key ordering, invalid number, invalid UTF-8, malformed header/quoting, 101 rows, oversized byte input, missing file, duplicate IDs, wrong CLI argument and output parseability. Include a test proving no output on a late malformed record, and compare source bytes before and after. Test `python -O` so validation remains enforced. Use a local fixture only, no production logs. O(n log n) comparisons and bounded input/output memory under stated limits; no timing target. Record actual environment, commands, expected/actual output, test transcript, decision note for key strategy, and limitations. Acceptance requires all normal/boundary/error checks and an independently implemented variant; no complete solution is provided here.

## 15. Troubleshooting, version compatibility and engineering transfer

| Symptom | Investigate / corrective action |
|---|---|
| `TypeError: ... object is not callable` | Check whether you called the key during construction instead of passing it. |
| `KeyError` or `IndexError` from extractor | Verify schema/index before extraction; do not hide invalid input with a default. |
| `AttributeError` | Check whether receiver has an attribute versus a mapping item. |
| `None` results after method mapping | Determine whether the method mutates and returns `None`; separate effects. |
| Unexpected mutation | Inspect aliasing, nested references, `iadd`, setter methods, sort ownership. |
| Reversed filter logic | Trace which operand `partial` bound; test exact boundary and one value either side. |
| Ties change order | Compare key and sort passes; use stable sorting, avoid unordered pre-processing. |
| Some records silently disappear | Check shortest-input map/zip behavior or unintended truth filtering. |
| Failure occurs only at `list(...)` | Lazy consumption delayed validation; inspect stage boundaries. |
| Empty reduce raises | Supply a valid initial value or use a suitable aggregate. |
| Pipeline memory grows | Check sorting, retained output, repeated concatenation and unbounded sources. |
| Key code runs but is confusing | Use named domain function and explicit steps instead of clever chains. |

Debug by reducing to the smallest failing fixture, separating stages, predicting outputs and testing with an independent oracle. Do not broadly catch all exceptions inside keys. A validation exception should remain distinct from an unexpected programming fault. Never accept arbitrary operator names, attribute paths or method names from untrusted data; use trusted code with narrow contracts and explicit allowlists. Even attribute access or item access can execute custom code on arbitrary objects; the guided lab deliberately uses ordinary exact built-ins. Avoid using mutation-oriented operators or dynamic introspection in data extraction if a pure mapping suffices.

### Version and environment notes

The examples target Python 3.13. `itemgetter`, `attrgetter`, `methodcaller`, `map`, `filter`, and stable sorting are available in this baseline. In Python 3.13 `map` has no `strict` keyword, and `reduce` takes its initializer positionally. `zip(strict=True)` is available from Python 3.10; `batched` is 3.12+ and its strict argument is 3.13+. Python 3.14 introduced `map(strict=...)` and keyword support for `reduce`'s initial parameter; do not use these in core examples. The public operation semantics are the portability target, not a guarantee of identical implementation speed. Alternative interpreters and OSes should be tested on the intended target, not assumed equivalent in performance. No external libraries are needed. Full operator overloading and runtime details belong to Module 13 and Module 27.

### Engineering applications and trade-offs

| Discipline | Practical use | What this lesson does not guarantee |
|---|---|---|
| Backend/software | Sort response records by priority; select trusted transformations. | Access control, API validation framework, distributed transactions. |
| Data engineering | Project, normalize and group structured rows; aggregate metrics. | Large-scale shuffle, schema evolution, exactly-once processing. |
| DevOps/SRE | Rank slow services and filter local synthetic logs. | Production alert accuracy or distributed monitoring. |
| ML engineering | Extract features and sort evaluation candidates with deterministic ties. | Correct train/test separation, model quality, efficient tensor computation. |
| MLOps | Consistent metric report and validation rules. | Registry, deployment, drift detection or model governance. |
| GenAI/agent engineering | Rank retrieved candidates or route predefined operations. | Trust in retrieved content, permission checks, tool security or reasoning correctness. |
| AI infrastructure | Rank bounded requests by latency or resource demand. | Cluster scheduling, fairness, concurrency, throughput guarantees. |

For numerical arrays or tensors, vectorized frameworks may outperform a per-record Python pipeline, but use such libraries in later dedicated modules. For large data, full sorting may be inappropriate; a bounded top-k heap, database ordering or external sort may be suitable. Select tools from constraints, not fashion. Favor readable explicit loops if a functional formulation obscures error recovery or side effects.

## 16. Knowledge assessment — attempt without AI first

Answer these independently, including examples or test cases where requested. Do not request solutions until after your attempt.

1. What distinguishes `operator.add` from `operator.add(2, 3)`?
2. Why can `add` concatenate strings? What exception would unsupported operands raise?
3. Explain `contains(container, value)` argument order.
4. Why does `and_` not replace short-circuit `and`?
5. Distinguish `eq` and `is_` with two lists.
6. Explain why `iadd` may mutate a list but cannot rebind an integer variable.
7. What does `itemgetter('a', 'b')` return? How is it different from a single key?
8. Can `itemgetter('a.b')` traverse nested dictionaries? What should you use instead?
9. Why does a mutable value returned by itemgetter remain aliased?
10. When does `attrgetter` raise `AttributeError`? Explain dotted attributes.
11. What is the difference between methodcaller and attrgetter for a method?
12. Why is `methodcaller('append', 1)` dangerous as a pure transform?
13. When would a lambda or named function be preferable to itemgetter?
14. How many times does a sort key run per item during one sort?
15. Does `sorted` deep-copy records? Design a test.
16. Define stable sorting and demonstrate equal-key ordering.
17. Design a service-ascending, latency-descending key without reversing both fields.
18. Why does sorting mixed `None` and numeric keys fail? How would you define a policy?
19. Explain why `partial(ge, 5)` does not implement a minimum threshold.
20. Why might Python 3.13 map silently truncate paired inputs?
21. Why does `filter(None, ...)` not mean “remove only missing values”?
22. Describe the execution order of `g(f(x))`; what if f raises?
23. Where does lazy validation fail and what are the publication risks?
24. Trace `reduce(sub, [10, 3, 2])`.
25. What happens with empty reduce, with and without an initial value?
26. Compare `sum`, `reduce`, and `accumulate` for a running report.
27. Describe worst-case sorting cost and retained output memory for the guided lab.
28. Explain why the lab validates low-latency rows before filtering.
29. Design a test catching a reversed tie-breaking policy and a test catching source mutation.
30. When should you replace a callable composition with explicit functions or a loop?

## 17. Mastery verification and evidence

The following proposed lesson-level gate complements actual stage/module governance; it does not override it. Mark each item not started, in progress, blocked, or passed with observed evidence. Completion of content generation does not imply learner completion.

| Required demonstration | Evidence / criterion |
|---|---|
| Concepts | Explain operations-as-callables, extraction, stable keys, mutation, lazy execution, composition and fold without notes. Answer at least 24/30 questions correctly as a suggested threshold; all mutation, validation, ordering and safety questions must be correct. |
| Guided lab | All 12 test methods pass in normal and optimized modes, expected output matches, and independent variation passes unchanged tests. |
| Independent programming | Complete A–D and mini-project without generated solutions; defend every key and predicate, including errors and edge cases. |
| Correctness | Provide independently calculated expected results; test empty, exact boundary, invalid input, ties and non-mutation. |
| Debugging | Inject one incorrect comparison or sort policy in a temporary copy, reproduce failing test, restore and re-run. |
| Resource/safety | Explain record and byte limits, caller ownership, no arbitrary dispatch, and why sorting is not streaming. |
| Reproducibility | Record interpreter, OS, dependencies, commands, exact synthetic fixtures, expected and actual results, failure evidence and limitations. |

AI-assisted coding verification: first write the contract and tests without AI. If using AI later for review, inspect each proposed change, verify library/API claims, rerun existing tests without deletion or weakening, create a held-out fixture and explain the change from memory. Do not accept AI-generated passing output without executing it. Do not count copied code as independent mastery. Review a proposed “optimization” replacing `>=` with `>` or removing validation before filtering; show why an apparently working example is insufficient.

Evidence record (fill with your own results): lesson/version, Python executable and version, OS, dependency list, fixture IDs and limits, command, expected result, observed result, test pass/fail, failure and correction, independent modification, resource/safety checks, remaining gaps, review decision. Use the actual approved shared templates when available. Record unexecuted checks as pending, not passed.

Remediation: if extractors are confusing, return to §§5–7 and write direct indexing/method equivalents. If ordering fails, dry-run two stable passes and inspect tuple keys. If tests miss mutations, add identity and pre/post equality checks. If validation disappears under optimization, replace assertions with explicit checks. If complexity reasoning fails, count inputs and retained outputs before moving on. Repeat missed exercises after one day and one week. Do not advance on unresolved critical correctness/safety failures.

**Handoff:** SC02 is complete as a study sequence after you satisfy its relevant lesson checks. Next scheduled topic is `09-shutil-tempfile-zipfile-and-tarfile.md` in `SC03-Filesystem-Archives-Processes-and-Portability/`, which applies practical utilities to actual resources and builds on Module 07 safe paths and Module 06 cleanup. The full Module 14 completion gate and project still require their separate evidence.
