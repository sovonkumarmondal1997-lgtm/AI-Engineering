# 22 — Built-ins: `len()`, `sum()`, `min()`, `max()`, `abs()`, `round()` and `type()`

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`  
**Subcategory:** `SC06-Type-Conversion-Object-Semantics-and-Builtins/`

## 1. Purpose, learning objectives and prerequisites

Suppose an inference service records response times. Before adding a dashboard or a machine-learning library, an engineer must answer basic questions: How many observations arrived? What is their total? Which is smallest or largest? How far is a measurement from its target? How should a result be rounded? What type of object was actually supplied? A one-line built-in call can answer each question, but only if its input and output contracts match the problem. For example, an empty observation window is not evidence that latency was zero.

By the end of this lesson, you should be able to:

- Explain the purpose, call syntax, supported inputs, result and failure modes of all seven built-ins.
- Predict results on lists, tuples, mappings, sets, strings and numerical values without running Python first.
- Trace counting, accumulation and extrema selection using simple algorithms; distinguish conceptual algorithms from implementation details.
- Explain why `len()` counts different units for text, encoded bytes and collections.
- Handle empty inputs, incomparable elements, type mismatches and non-finite numbers explicitly.
- Use `key` and `default` for extrema correctly, including ties and return-type implications.
- Distinguish absolute magnitude, signed error, rounding, truncation, formatting and exact monetary arithmetic.
- Explain ties-to-even and the effects of binary floating-point representation.
- Use `type()` for diagnostics and deliberate exact-type validation; distinguish it from subclass-aware checks.
- Design, implement, trace and independently test a summary function and a deterministic rounding calculation.

### 1.1 Prerequisite diagnostic

Review Module 01 input–process–output, expressions, problem decomposition and pre/postconditions; Files 15–18 on dictionaries and sets; File 19 on conversion and truthiness; File 20 on mutation and ownership; and [File 21 — Object Identity, Equality and Hashability](21-object-identity-is-equality-and-hashability.md). Reuse the earlier computer-fundamentals lessons on Unicode, bytes and floating-point representation rather than relearning hardware details here.

Before starting, predict: `len([1, 1, 2])`, `len({1, 1, 2})`, `type(True)`, `bool("False")`, and whether two separately constructed lists with the same values compare equal. Check your answers only after writing a trace. Revisit the relevant earlier file if you cannot explain the difference between the number of observations and the number of distinct values.

Suggested study budget: 5–8 hours including independent practice. This is a planning estimate, not a mastery requirement. Study the examples in order, predict each result, execute it, explain any mismatch, then change one assumption without copying a worked example.

### 1.2 Environment, safety and conventions

The instructional baseline is Python 3.12. Record the exact version and operating system you use (`python --version`, or `python3 --version` where appropriate). Run each fenced Python block as a separate script in a disposable local directory, without the `-O` flag. Assertions are learning checks, not runtime input-validation controls. A block marked `EXPECT_ERROR: ExceptionName` intentionally raises that exception. Read the traceback, classify the cause, then move to the next block. Text diagrams and pseudocode are not runnable code.

Use only the standard library and synthetic data. No account, network, customer data, GPU, paid service, installation or external permission is necessary. Keep interactive exercises within 1,000 records and the stated numeric limits; avoid constructing huge collections to test resource limits. Do not shadow built-in names by assigning your own values to `sum`, `min`, `max`, `len`, `abs`, `round` or `type`. Brief previews of loops, functions, exceptions, iterators and class protocols appear where necessary; their systematic treatment comes later.

## 2. What built-ins are and why they matter

A built-in name is provided by Python without needing an import in ordinary programs. Many built-ins are functions; some callable built-ins, including `type`, are classes. A call evaluates arguments and dispatches the corresponding operation. Python does not automatically know your business meaning, measurement unit, missing-value convention or precision policy. Those are part of your program's specification.

| Built-in | Main question | Typical result | Main caution |
|---|---|---|---|
| `len(obj)` | How many items? | Nonnegative integer | Not necessarily bytes, records or human-perceived characters |
| `sum(iterable, start=0)` | What is the additive total? | Numeric or other supported additive result | Input compatibility, floating-point accuracy and units |
| `min(...)` | Which item is smallest? | Selected original item, or explicit default | Empty input and incomparable values |
| `max(...)` | Which item is largest? | Selected original item, or explicit default | Ties and unordered sources |
| `abs(x)` | What is the unsigned magnitude? | Nonnegative real magnitude for ordinary numbers | Loses direction; NaN remains NaN |
| `round(number, ndigits=None)` | What is the rounded numeric result? | Integer or numeric-type-dependent result | Binary representation, policy and formatting |
| `type(obj)` | What is the object's actual type? | Type object | Exact type versus subclass membership |

The signatures in this lesson use `/` for positional-only arguments and `*` to indicate keyword-only arguments. These are documentation markers, not characters you enter at a call site. Square brackets in descriptive text indicate optional parts, not a required list.

### 2.1 First prediction exercise

```python
values = [8, -2, 4, 0]
assert len(values) == 4
assert sum(values) == 10
assert min(values) == -2
assert max(values) == 8
assert abs(-2) == 2
assert round(2.5) == 2
assert type(values) is list
print(len(values), sum(values), min(values), max(values))
```

Expected output: `4 10 -2 8`. The list is unchanged. Explain which operations summarize all observations and which inspect or transform an individual object. The answer is not that all functions are interchangeable ways to calculate a metric: their input contracts and meanings differ.

```text
Input values + documented policy
          |
          v
Validate type, units, bounds, missing values
          |
          v
Choose operation (count / total / extremum / magnitude / rounding / inspection)
          |
          v
Compute and check invariants
          |
          v
Return typed result or explicit error
```

The validation step is part of the engineer's code, not something all built-ins do on the engineer's behalf.

## 3. `len()` — counting items

### 3.1 Contract and supported objects

`len(obj, /)` asks a sized object for its length. For ordinary built-in collections the length is the number of contained items (mapping entries for dictionaries). The argument need not be a list, and being iterable alone does not make an object sized. At the protocol level a type can provide `__len__`; the returned length must meet Python's length contract. Custom objects can make length computation expensive or raise errors. For standard list, tuple, string, dictionary and set objects in CPython, length lookup is normally constant-time because size information is maintained, not because every possible `len()` call is constant-time.

```python
assert len([]) == 0
assert len([4, 4, 1]) == 3
assert len((4, 4, 1)) == 3
assert len({4, 4, 1}) == 2
assert len({"id": 7, "status": "ready"}) == 2
assert len(range(2, 10, 2)) == 4
```

A nested list has an outer length. It does not automatically count all nested items.

```python
batches = [[10, 20], [], [30]]
assert len(batches) == 3
assert len(batches[0]) == 2
assert sum([len(batch) for batch in batches]) == 3
```

The bracketed expression is a list comprehension, a compact way to construct a list by processing each batch. Its detailed syntax belongs to Module 05. For now, trace the intermediate list `[2, 0, 1]`. If a requirement asks for number of batches, use the outer length; if it asks for observations, count the contents.

### 3.2 Text length is not storage size or display width

Python strings are sequences of Unicode code points; UTF-8 bytes are encoded storage units. A grapheme cluster is a sequence perceived as one written character in many contexts. The three counts need not match. Use the earlier Unicode lesson to interpret this example.

```python
text = "e\u0301"  # e plus combining acute accent
assert len(text) == 2
assert len(text.encode("utf-8")) == 3
assert len("é") == 1
assert len("é".encode("utf-8")) == 2
```

Although both spellings may display as é, their code-point sequences differ. Display width depends on rendering, and `len()` does not count model tokens. A prompt with length 100 code points does not necessarily cost 100 tokens; a tokenizer is required for the particular model. This matters when validating API payload bytes and when estimating LLM usage.

### 3.3 Iterable versus sized object

An iterator supplies successive items; a list iterator does not supply a public length through `len()`. Never consume a one-shot iterator just to find out how long it is unless the contract allows it.

```python
# EXPECT_ERROR: TypeError
len(iter([1, 2, 3]))
```

```python
# EXPECT_ERROR: TypeError
len(123)
```

```python
items = iter([1, 2, 3])
materialized = list(items)
assert len(materialized) == 3
assert list(items) == []
```

Materializing is an explicit allocation with linear space in the item count and consumes the iterator. It is safe here because input is a tiny finite sequence; never do this blindly to an unbounded stream. A range can represent very large lengths without allocating all its elements, yet CPython's `len()` can raise `OverflowError` when the length cannot fit its supported size representation. Do not infer that all conceptual collection sizes fit in a native index.

### 3.4 Engineering exercise: count the right denominator

A service reports 5 successful requests with latencies `[12, 12, 15, 18, 18]`. Total request count is 5; unique latency count is 3. Using unique count to compute mean latency gives the wrong result. For data-quality metrics, decide whether the denominator represents rows, events, users, distinct IDs or successfully parsed observations before computing it.

## 4. `sum()` — accumulation

### 4.1 Syntax, initial value and trace

`sum(iterable, /, start=0)` combines an initial value and successive items through addition. For this lesson use numeric values with compatible arithmetic. `start` is an additive initial value, not an index at which to begin reading. It is included even for empty input. String concatenation is not supported by `sum()`; use `join()` for strings.

```python
amounts = [12, -3, 5]
assert sum(amounts) == 14
assert sum(amounts, start=100) == 114
assert sum([]) == 0
assert sum([], start=100) == 100
assert type(sum([], start=0.0)) is float
```

Conceptually for the exact small integer example:

| Step | Item | Previous accumulator | Next accumulator |
|---|---:|---:|---:|
| Start | — | — | 100 |
| 1 | 12 | 100 | 112 |
| 2 | -3 | 112 | 109 |
| 3 | 5 | 109 | 114 |

```python
amounts = [12, -3, 5]
total = 100
for value in amounts:
    total = total + value
assert total == sum(amounts, start=100)
```

A loop invariant for exact integer addition: after processing the first k items, the accumulator equals the initial value plus their mathematical sum. The invariant holds at initialization (k = 0), is preserved by adding the next item and yields the desired result at termination. This is an explanatory model, not a claim that optimized Python float summation uses exactly this algorithm. For Python 3.12 the float summation algorithm was improved on most builds; do not require its intermediate results to match a naive float loop.

### 4.2 Types and mapping semantics

```python
assert sum((1, 2, 3)) == 6
assert sum([1, 2.5]) == 3.5
assert type(sum([1, 2.5])) is float
assert sum([True, False, True]) == 2
assert sum([1 + 2j, 3 - 2j]) == 4 + 0j
```

Boolean values are integer subtypes. Counting true flags via addition is useful when intentional, but silently accepting `True` as a quantity can corrupt a schema. Complex numbers can be added but generally cannot be ordered with `<` or `>`. Mixed numeric support is not universal (for example, float plus Decimal is not supported).

```python
counts = {"ok": 3, "error": 2}
assert sum(counts.values()) == 5
assert sum({2: 100, 3: 200}) == 5  # iteration is over keys
```

```python
# EXPECT_ERROR: TypeError
sum([1, "2", 3])
```

```python
# EXPECT_ERROR: TypeError
sum(["a", "b"], start="")
```

```python
# EXPECT_ERROR: TypeError
from decimal import Decimal
sum([Decimal("1.25"), 2.5])
```

If you concatenate lists by repeated addition, growing intermediate lists may cause quadratic copying; use an appropriate flattening strategy instead. `sum([[1], [2]], [])` happens to work, but that does not make it a scalable flattening primitive.

### 4.3 Empty input is not automatically a valid metric

A total of zero for an empty collection is the additive identity. A mean, however, requires a nonzero observation count. Distinguish `[]` from `[0]` rather than treating both as a window with a measured value of zero.

```python
assert sum([]) == sum([0]) == 0
assert len([]) == 0
assert len([0]) == 1
```

```python
# EXPECT_ERROR: ZeroDivisionError
sum([]) / len([])
```

### 4.4 Iterator consumption

```python
values = iter([10, 20, 30])
assert sum(values) == 60
assert sum(values) == 0
```

The second result is not a second measurement of the same data. The first call exhausted the iterator. Keep reusable bounded data in a list when multiple passes are required, or design an explicitly single-pass summary. Do not use unordered iteration for algorithms that require a stable first occurrence or a specified floating-point accumulation order.

## 5. `min()` and `max()` — selecting extremes

### 5.1 Signatures and results

Both accept either a single iterable or two or more positional candidate arguments. With the iterable form, `default=` can specify a result for empty input; `key=` is available in both forms. The default is not an additional candidate and is not transformed by the key. If there is no default and the iterable is empty, the call raises `ValueError`.

- `min(iterable, *, key=None)` and `min(iterable, *, default, key=None)`; or `min(a, b, *others, key=None)`.
- `max(iterable, *, key=None)` and `max(iterable, *, default, key=None)`; or `max(a, b, *others, key=None)`.

`key` specifies a callable to compute a comparison value for each candidate. With no key, items are compared directly. The result is the original selected item, not its computed key. The first encountered item wins a tie under ordinary well-behaved ordering.

```python
values = [9, 2, 7, 2]
assert min(values) == 2
assert max(values) == 9
assert min(9, 2, 7) == 2
assert max((9, 2, 7)) == 9
assert min([1, 2.5]) == 1
assert max([1, 2.5]) == 2.5
```

Conceptual one-pass minimum for a nonempty list: initialize `best` with the first item; compare each following item to `best`; replace only when the new key is strictly smaller. For `[9, 2, 7, 2]`:

| Candidate | Best before | Is candidate smaller? | Best after |
|---:|---:|---|---:|
| 9 | uninitialized | initialize | 9 |
| 2 | 9 | yes | 2 |
| 7 | 2 | no | 2 |
| 2 | 2 | no | 2 |

With a consistent total ordering, after k items, `best` is a minimum of that prefix and the first such item in encounter order. For maximum, replace on strictly greater instead. The work is n-1 comparisons for n nonempty candidates in this conceptual algorithm, plus initialization. No complete sorting is necessary.

```python
values = [9, 2, 7, 2]
best = values[0]
for value in values[1:]:
    if value < best:
        best = value
assert best == min(values)
```

The slice creates an extra list; this is a readable demonstration, not a memory-optimal implementation. The built-in can iterate without this copy.

### 5.2 Empty and incompatible cases

```python
assert min([], default=None) is None
assert max([], default=-1) == -1
assert max([-5, -2], default=0) == -2
assert min([], default="not measured", key=abs) == "not measured"
```

The last example also proves that the default is returned as given, even if applying `abs()` to it would fail. Choose a return contract that downstream callers can interpret. An explicit `None` preview is used here; File 23 treats missing-value conventions in depth.

```python
# EXPECT_ERROR: ValueError
min([])
```

```python
# EXPECT_ERROR: ValueError
max(())
```

```python
# EXPECT_ERROR: TypeError
max(1, 2, default=0)
```

```python
# EXPECT_ERROR: TypeError
min([2, "10"])
```

```python
# EXPECT_ERROR: TypeError
max([1 + 2j, 3 + 4j])
```

A valid mixed list of ints and floats is different from a list of incomparable types. Validate before aggregation rather than sorting values as strings to suppress a type error. String comparison is lexicographic by code points, not numeric ordering or locale-aware natural ordering.

```python
assert min(["10", "2"]) == "10"
assert min(["10", "2"], key=int) == "2"
assert max(["10", "2"], key=int) == "10"
```

Conversion inside `key` can raise; it also accepts any syntax `int` accepts. If your domain allows only specific syntax, perform explicit parsing and validation first (File 19).

### 5.3 Key functions, original items and ties

```python
names = ["aa", "b", "cc"]
assert min(names, key=len) == "b"
assert max(names, key=len) == "aa"
assert max(["cc", "aa"], key=len) == "cc"
```

Here `key=len` passes the function itself. `key=len()` would call it immediately without an argument and fail. In the example the key is a count, but the result is a string. A tie policy based on first encounter requires a known iteration order; sets do not guarantee one.

```python
records = [{"id": "m2", "latency": 12}, {"id": "m1", "latency": 12},
           {"id": "m3", "latency": 18}]

def rank(record):
    return (record["latency"], record["id"])

selected = min(records, key=rank)
assert selected is records[1]
assert selected["id"] == "m1"
```

The tuple key first compares latency, then ID. This supplies a deterministic secondary policy for distinct IDs. The returned record is not a copy; mutating it may change the original list's record (File 20). A named function is introduced here as a small preview of Module 04: it takes a record and returns the comparison key.

```python
weights = {"tiny": 2, "large": 10}
assert max(weights) == "tiny"  # lexicographic key order
assert max(weights, key=weights.get) == "large"
assert max(weights.values()) == 10
```

The first result is a key selected alphabetically; the second is a key selected by its weight; the third is a value. Choose the one your output contract requires.

### 5.4 NaN and non-finite inputs

A floating-point NaN is unordered under ordinary numeric comparison. A minimum or maximum calculation over values that include NaN can depend on encounter order and is not a reliable metric without a policy. Infinity is orderable in ordinary float comparisons, but may not be a valid physical measurement. Reject or explicitly account for these values before aggregation.

```python
import math
nan = float("nan")
assert math.isnan(min([nan, 1.0]))
assert min([1.0, nan]) == 1.0
assert not math.isfinite(nan)
assert not math.isfinite(float("inf"))
```

These examples describe built-in float behavior; they do not generalize to every user-defined numerical type. Do not use `min` as a missing-value filter. Decide whether missing observations are rejected, reported separately or omitted with a recorded denominator.

## 6. `abs()` — magnitude, not direction

### 6.1 Contract and mathematical meaning

`abs(x, /)` calculates the absolute magnitude of a supported number. For a real number x, its absolute value is x if x is nonnegative and -x otherwise. For a complex number a + bj, magnitude is the distance from the origin, mathematically sqrt(a² + b²). It delegates to a type's absolute-value operation (such as `__abs__` for a custom type). It does not parse strings or accept a whole list of numbers by default.

```python
assert abs(-12) == 12
assert type(abs(-12)) is int
assert abs(-2.5) == 2.5
assert type(abs(-2.5)) is float
assert abs(0) == 0
assert abs(3 + 4j) == 5.0
assert type(abs(3 + 4j)) is float
```

```python
# EXPECT_ERROR: TypeError
abs("-12")
```

```python
# EXPECT_ERROR: TypeError
abs([-3, 4])
```

```python
import math
assert math.isnan(abs(float("nan")))
assert abs(float("-inf")) == float("inf")
```

A magnitude function is not validation. A negative quantity may indicate corrupt data; turning it positive silently changes its meaning. A refund is not the same as a sale even if their absolute amounts are equal.

### 6.2 Signed error versus absolute error

Given target 100 ms and actual times 90 ms and 112 ms, signed deviations are -10 ms and +12 ms. Absolute deviations are 10 ms and 12 ms. The signed mean describes directional bias, while the mean absolute deviation from this specified target describes magnitude. Do not call the latter a deviation from the sample mean unless that is actually the target.

```python
actual = [90, 112]
target = 100
signed = [actual[0] - target, actual[1] - target]
magnitudes = [abs(signed[0]), abs(signed[1])]
assert sum(signed) == 2
assert sum(magnitudes) == 22
assert sum(magnitudes) / len(magnitudes) == 11.0
assert max(magnitudes) == 12
```

For prediction error, the choice between `actual - prediction` and `prediction - actual` changes the sign convention but not the absolute error. Record which you use. Do not infer predictive quality from signed errors alone: positive and negative errors can cancel.

## 7. `round()` — numerical rounding and precision

### 7.1 Syntax, result types and digits

`round(number, ndigits=None)` rounds the number according to its type. For built-in int and float, omitted `ndigits` or explicit `None` gives an integer; a supplied integer `ndigits` gives the corresponding numeric type. Positive digits specify decimal places, zero rounds to a whole-number value, and negative digits round to tens, hundreds and so forth. A type may implement its own rounding behavior via `__round__`.

```python
assert round(3.14159, 2) == 3.14
assert round(3.14159) == 3
assert type(round(3.14159)) is int
assert type(round(3.14159, 0)) is float
assert round(1234, -2) == 1200
assert round(1260, -2) == 1300
assert round(12, 3) == 12
assert type(round(12, 3)) is int
```

```python
# EXPECT_ERROR: TypeError
round("3.14", 2)
```

```python
# EXPECT_ERROR: TypeError
round(3.14, 1.5)
```

```python
# EXPECT_ERROR: TypeError
round(3 + 4j)
```

### 7.2 Ties to even

For exactly representable midpoint cases with these built-in numeric types, Python chooses the nearest result whose last retained digit is even. For integer rounding to the nearest ten, it is the even multiple in the scaled units.

| Expression | Neighbors | Result |
|---|---|---:|
| `round(2.5)` | 2, 3 | 2 |
| `round(3.5)` | 3, 4 | 4 |
| `round(-2.5)` | -3, -2 | -2 |
| `round(-3.5)` | -4, -3 | -4 |
| `round(25, -1)` | 20, 30 | 20 |
| `round(35, -1)` | 30, 40 | 40 |

```python
assert [round(x) for x in (2.5, 3.5, -2.5, -3.5)] == [2, 4, -2, -4]
assert round(25, -1) == 20
assert round(35, -1) == 40
assert round(1.25, 1) == 1.2
```

Ties-to-even reduces systematic upward tie bias in some workloads; it is not a universal unbiased estimator or a substitute for a business-mandated rounding mode.

### 7.3 Representation versus rounding rule

A binary floating-point number stores a representable approximation to many decimal fractions. For instance the denominator of the fraction 1/10 contains a factor of 5, so its exact expansion in base 2 does not terminate. On typical binary64 platforms, the closest stored value is slightly different from decimal 0.1. Arithmetic combines these approximations. Review the earlier floating-point computer fundamentals lesson for bit representation and special values.

```python
from decimal import Decimal
stored = Decimal.from_float(2.675)
assert stored < Decimal("2.675")
assert round(2.675, 2) == 2.67
print(stored)
```

The displayed decimal literal suggests an exact halfway point, but the stored binary value is slightly below it. That explains the common 2.67 result on typical Python binary64 implementations. This is a representation issue, not a defect in the midpoint rule. Do not convert a float to Decimal expecting to recover the originally intended decimal input; parse the original trusted decimal text instead.

```python
import math
value = 0.1 + 0.2
assert value != 0.3
assert math.isclose(value, 0.3, rel_tol=1e-12, abs_tol=0.0)
assert math.isclose(1e-10, 0.0, rel_tol=1e-12, abs_tol=1e-9)
```

`isclose` compares with an explicit tolerance. Relative tolerance scales with magnitude; absolute tolerance is particularly useful around zero. Those particular tolerances are instructional, not generic production thresholds. Exact integer counts, money in minor units and identifiers should normally not use approximate equality.

### 7.4 Rounding is not truncation or formatting

```python
assert int(-2.9) == -2
assert round(-2.9) == -3
assert round(1.2, 2) == 1.2
assert f"{1.2:.2f}" == "1.20"
assert type(f"{1.2:.2f}") is str
```

Formatting is presentation: a string with two decimal places is not a numerical object. Rounding at display time retains working precision for intermediate calculations. In regulated accounting, taxes, currency conversion or billing, there may be a policy requiring specific intermediate rounding points; establish it before implementation. Never repeatedly round just because the interface shows two places.

### 7.5 Special values and errors

```python
# EXPECT_ERROR: ValueError
round(float("nan"))
```

```python
# EXPECT_ERROR: OverflowError
round(float("inf"))
```

```python
import math
assert math.isnan(round(float("nan"), 2))
assert math.isinf(round(float("inf"), 2))
```

For built-in floats, omission of `ndigits` requests an integer and non-finite values cannot produce that integer; supplying digits can instead preserve the non-finite float. Reject non-finite values before ordinary metric or monetary reporting. Do not attempt to repair them by rounding.

## 8. Numerical precision in aggregation

### 8.1 Naive addition, `sum()` and `math.fsum()`

`sum()` is often suitable for small ordinary numeric summaries; Python 3.12 introduced a more accurate float summation algorithm on most builds. It is incorrect to teach that `sum([0.1] * 10)` must produce the same value as a naive accumulation loop. For floating-point summation that needs better numerical accuracy, the standard library provides `math.fsum()`, which tracks partial sums. It is still floating-point arithmetic and has platform and range limitations.

```python
import math
values = [1e16, 1.0, -1e16]
naive = 0.0
for value in values:
    naive += value
assert naive == 0.0
assert math.fsum(values) == 1.0
print("naive:", naive, "sum:", sum(values), "fsum:", math.fsum(values))
```

The exact mathematical sum is 1. A naive sum loses the small term when adding it to a much larger value. Observe the actual `sum()` result for your recorded version rather than asserting all interpreters must return a particular answer. Higher accuracy does not mean no possible rounding or overflow.

```python
import math
values = [0.1] * 10
assert math.isclose(sum(values), 1.0, rel_tol=1e-12)
assert math.fsum(values) == 1.0
```

The example's tolerance and output are for these particular finite small inputs on a typical binary64 platform. A large production pipeline needs an explicit accuracy contract, representative numerical workloads and suitable tests.

### 8.2 Exact integers and decimal arithmetic

Python integers are arbitrary precision within available resources. For an exact integral minor-unit representation (e.g., paise), adding values does not introduce fractional binary rounding.

```python
prices_paise = [125, 275, 100]
assert sum(prices_paise) == 500
assert sum(prices_paise) // 100 == 5
```

When fractional decimal units and an explicit policy are necessary, use Decimal from strings, not float-derived literals. Decimal operations use a context that controls precision and rounding; constructing an exact decimal from text does not guarantee every subsequent operation is exact under every context. For this example use a local context and explicitly select the quantization policy.

```python
from decimal import Decimal, ROUND_HALF_EVEN, ROUND_HALF_UP, localcontext
with localcontext() as context:
    context.prec = 28
    amount = Decimal("2.675")
    assert amount.quantize(Decimal("0.01"), rounding=ROUND_HALF_EVEN) == Decimal("2.68")
    tie = Decimal("2.665")
    assert tie.quantize(Decimal("0.01"), rounding=ROUND_HALF_EVEN) == Decimal("2.66")
    assert tie.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP) == Decimal("2.67")
```

Half-up rounds midpoint magnitude away from zero; it is not always rounding toward positive infinity. Decimal is a standard-library preview to illustrate a precision trade-off, not a full accounting or decimal programming lesson. Use integers if the domain already has integral minor units, and select Decimal with a declared context and quantization stage if decimal fractions are required.

## 9. `type()` — inspecting and validating type contracts

### 9.1 What it returns

`type(obj)` returns a type object, not a string containing a type's name. It inspects the object, not what a variable name might suggest. It does not convert data. The separate three-argument form `type(name, bases, namespace, **kwargs)` constructs a class dynamically; that belongs to later OOP studies and is not necessary to solve these problems.

```python
assert type(7) is int
assert type(7.0) is float
assert type("7") is str
assert type(True) is bool
assert type([]) is list
assert type({}) is dict
assert type(set()) is set
assert type(None) is type(None)
assert type(type(7)) is type
assert type(7).__name__ == "int"
```

```python
value = "12"
assert type(value) is str
value = int(value)
assert type(value) is int
```

The conversion produces an integer and rebinds the name. `type` only reports the type; it is not the operation that performs conversion. Type and value together matter for input validation.

```python
# EXPECT_ERROR: TypeError
type()
```

### 9.2 Exact type versus subtype-aware inspection

```python
assert type(True) is not int
assert isinstance(True, int)
assert isinstance(5, (int, float))
assert not isinstance("5", (int, float))
```

`isinstance` checks a class relationship, including subclasses; use it when the interface permits them. `type(x) is int` is a deliberate exact built-in integer policy, useful in a narrow validation contract that rejects Boolean and other subclasses. Avoid arbitrary exact-type restrictions for general-purpose library code. Do not compare the textual type name to implement type identity; different classes can have the same name. For semantic correctness, a valid type is often insufficient: an integer latency of -1 is still invalid in a nonnegative-latency domain.

```python
value = -1
assert type(value) is int
assert value < 0
```

### 9.3 Protocol awareness and shadowing

Some types support these operations through methods such as `__len__`, `__abs__` and `__round__`, or through iteration and comparison. You do not need to implement special methods yet. Built-in functions do not bypass all user-defined behavior; calling them on arbitrary objects can execute custom code. Keep examples restricted to ordinary built-in types and standard library numbers.

```python
# EXPECT_ERROR: TypeError
sum = 12
sum([1, 2, 3])
```

This is name shadowing, not a broken `sum()` implementation. Rename your variable to `total`, then restart the interpreter or remove the shadowed binding in the appropriate scope. Do not modify Python's built-in namespace to work around the error.

## 10. Choosing the right operation before coding

The following decision table uses explicit domain requirements instead of choosing by convenience.

| Requirement | Appropriate operation | Additional validation or policy |
|---|---|---|
| Count all observations | `len(records)` | Sized collection, correct denominator |
| Count distinct request IDs | `len(set(ids))` | Valid hashable business IDs, collision semantics |
| Total of signed adjustments | `sum(adjustments)` | Compatible units, valid numeric values |
| Most expensive record | `max(records, key=price)` | Empty and tie policy; key returns comparable values |
| Distance from target | `abs(actual - target)` | Sign retained separately if needed |
| Rounded reporting field | `round(metric, digits)` | Precision, midpoint policy, non-finite rejection |
| Fixed two-place display | formatting | Result is text, not numeric |
| Decimal invoice rounding | Decimal quantize or integer policy | Currency, scale, context, rounding stage |
| Inspect an unexpected object | `type(value)` | Decide exact type or subclass-aware contract |

A computation is not correct merely because it runs. For `[0, 10]`, averaging only truthy values yields 10 rather than the correct mean of 5. For an empty list, reporting a zero mean would invent an observation. For a dictionary, summing keys instead of values may yield either an exception or a plausible but wrong number. Input–process–output design prevents these failures.

## 11. Guided Lab A — Summarize a bounded measurement window

**Level:** Beginner to intermediate. **Associated theory:** Sections 3–7 and 9. **Purpose:** Combine six calculation built-ins and exact-type inspection in a small reproducible engineering function. **Prerequisites:** Lists, dictionaries, numbers, equality, identity, simple iteration and conditional previews. If function syntax is unfamiliar, trace the worked script first and revisit Module 04 for reusable function design.

### 11.1 Problem definition and contract

A synthetic service records integer latency values in milliseconds. The measurement owner wants a count, total, extrema, mean and mean absolute distance from an externally supplied target. These are descriptive metrics, not a claim that the service meets a production SLO. No timestamps, percentile calculations, sampling analysis or actual traffic are required.

Input `measurements`: an exact built-in list containing 0–1,000 exact built-in integers between 0 and 10,000 inclusive. Duplicates and zero are valid observations. Input `target`: an exact built-in integer in the same range and unit. Reject malformed inputs with `TypeError`, out-of-range values or too many items with `ValueError`. Validate the target even for empty observations. Validate the list length before examining its contents. No mutation of the input.

Output: a fresh dictionary containing the following fields. `None` means the statistic is undefined for an empty observation window. This is a local contract, not a universal metric convention.

| Field | Type | Definition |
|---|---|---|
| `count` | int | Number of observations, including duplicates and zero |
| `total_ms` | int | Exact sum in milliseconds; zero if empty |
| `min_ms` | int or None | Smallest observation; None if empty |
| `max_ms` | int or None | Largest observation; None if empty |
| `mean_ms` | float or None | Total divided by count, rounded to 2 places |
| `mean_abs_target_error_ms` | float or None | Sum of absolute distances from target divided by count, rounded to 2 places |

Neither output mean is an exact decimal representation in general. The rounding contract here is Python float rounding of the final quotient, not exact decimal midpoint rounding. This small teaching policy is acceptable for descriptive display-oriented latency metrics; it must not be reused as a financial calculation policy.

Example: `measurements=[0, 10, 20]`, `target=10`. Result: count 3, total 30, minimum 0, maximum 20, mean 10.0, mean absolute target error 6.67. The mean absolute error uses the given target, not the sample mean by definition, even if both happen to be equal in this example.

### 11.2 Decompose and design before implementation

```text
START
  |
  v
Validate exact list type, count bound, target type and target range
  |
  v
Validate each measurement in turn; reject invalid type/range
  |
  v
Compute count and integer total
  |
  +-- count == 0? -- yes --> Return count/total and undefined statistics
  |
  no
  v
Compute minimum, maximum and exact absolute-error total
  |
  v
Divide totals by count; round only the final means
  |
  v
Return new report; original list is unchanged
```

Pseudocode:

```text
FUNCTION summarize_window(measurements, target)
    require exact list and integer target, bounded length and range
    FOR EACH measurement
        require exact integer and allowed range
    END FOR
    count := length of measurements
    total := integer sum of measurements
    IF count is zero THEN
        RETURN report with undefined extrema and means
    END IF
    error_total := 0
    FOR EACH measurement
        error_total := error_total + absolute(measurement - target)
    END FOR
    RETURN report with extrema and final rounded means
END FUNCTION
```

Trace the input `[0, 10, 20]` and target 10 before reading the implementation:

| Processed item | Running measurement total (conceptual) | Signed difference | Running absolute error total |
|---:|---:|---:|---:|
| None yet | 0 | — | 0 |
| 0 | 0 | -10 | 10 |
| 10 | 10 | 0 | 10 |
| 20 | 30 | 10 | 20 |

The final error total is 20, so `20 / 3` rounds to 6.67. The error accumulation invariant is that the total equals the sum of the first k observations' distances from the target. It remains true because the next step adds exactly the next distance. Once all elements have been processed, division by count is safe because the empty branch has already returned.

### 11.3 Guided reference implementation

Read and trace every statement. `def` defines a reusable function; `return` supplies the result; `raise` rejects invalid input by producing an exception; `for` visits each item. Full control-flow, function and exception design comes later. Here focus on the numerical and collection contracts.

```python
# LAB_A

def summarize_window(measurements, target):
    if type(measurements) is not list:
        raise TypeError("measurements must be a built-in list")
    if len(measurements) > 1000:
        raise ValueError("too many measurements")
    if type(target) is not int:
        raise TypeError("target must be a built-in integer")
    if not 0 <= target <= 10_000:
        raise ValueError("target out of range")
    for measurement in measurements:
        if type(measurement) is not int:
            raise TypeError("each measurement must be a built-in integer")
        if not 0 <= measurement <= 10_000:
            raise ValueError("measurement out of range")

    count = len(measurements)
    total = sum(measurements)
    if count == 0:
        return {"count": 0, "total_ms": 0, "min_ms": None,
                "max_ms": None, "mean_ms": None,
                "mean_abs_target_error_ms": None}

    error_total = 0
    for measurement in measurements:
        error_total += abs(measurement - target)
    return {"count": count, "total_ms": total,
            "min_ms": min(measurements), "max_ms": max(measurements),
            "mean_ms": round(total / count, 2),
            "mean_abs_target_error_ms": round(error_total / count, 2)}

sample = [0, 10, 20]
report = summarize_window(sample, 10)
assert report == {"count": 3, "total_ms": 30, "min_ms": 0,
                  "max_ms": 20, "mean_ms": 10.0,
                  "mean_abs_target_error_ms": 6.67}
assert sample == [0, 10, 20]
assert type(report["mean_ms"]) is float
assert summarize_window([], 10)["mean_ms"] is None
print(report)
```

Every field has one clear meaning. The report does not use a truthiness filter, which would lose valid zero observations. It does not sort inputs, deduplicate values or round individual terms. Repeated scans of a bounded list are straightforward; later study of iterators and algorithmic optimization can replace them with a one-pass state machine when needed. This is not a streaming API and assumes the list is not mutated concurrently.

### 11.4 Test plan — predict first

For the normal-case rows, predict `(count, total_ms, min_ms, max_ms, mean_ms, mean_abs_target_error_ms)` before running the code. Save expected results independently of the implementation; do not derive your oracle by calling the function being tested. `None` is an actual value, not the text `"None"`.

| ID | Measurements | Target | Expected result or exception |
|---|---|---:|---|
| A01 | `[0, 10, 20]` | 10 | `(3, 30, 0, 20, 10.0, 6.67)` |
| A02 | `[]` | 0 | `(0, 0, None, None, None, None)` |
| A03 | `[0]` | 0 | `(1, 0, 0, 0, 0.0, 0.0)` |
| A04 | `[5, 5]` | 10 | `(2, 10, 5, 5, 5.0, 5.0)` |
| A05 | `[0, 10]` | 10 | `(2, 10, 0, 10, 5.0, 5.0)` |
| A06 | `[10000]` | 0 | `(1, 10000, 10000, 10000, 10000.0, 10000.0)` |
| A07 | `[0, 10000]` | 10000 | `(2, 10000, 0, 10000, 5000.0, 5000.0)` |
| A08 | `[1] * 1000` | 1 | `(1000, 1000, 1, 1, 1.0, 0.0)` |
| A09 | `[1] * 1001` | 1 | `ValueError` |
| A10 | `(1, 2)` | 1 | `TypeError` |
| A11 | `[True]` | 1 | `TypeError` |
| A12 | `[1.0]` | 1 | `TypeError` |
| A13 | `["1"]` | 1 | `TypeError` |
| A14 | `[-1]` | 1 | `ValueError` |
| A15 | `[10001]` | 1 | `ValueError` |
| A16 | `[]` | `True` | `TypeError` |
| A17 | `[]` | -1 | `ValueError` |
| A18 | `[None]` | 1 | `TypeError` |
| A19 | `[0]` | 10001 | `ValueError` |
| A20 | `[0, 0, 1]` | 1 | `(3, 1, 0, 1, 0.33, 0.67)` |

Use a new script containing the reference function and your own tests. For each successful report, verify field names and types; the original list must be equal to its saved contents. For a rejected list, verify that it is also unchanged. Check that two successful calls return separate dictionary objects; modifying one returned report must not affect another. For nonempty valid inputs, verify `min_ms <= mean_ms <= max_ms`, `0 <= mean_abs_target_error_ms <= 10000` and exact total conservation. Do not use a rounded mean to reconstruct an exact total.

### 11.5 Independent variation and debugging drill

Without copying the implementation, implement a changed policy: accept measurements from -100 through +100 representing signed clock offsets in milliseconds (rather than nonnegative latency), and keep the target in that same range. Preserve signed totals and extrema; keep only error magnitudes nonnegative. Test `[-10, 0, 10]` at target 0 and derive all expected fields. The zero must remain a valid observation. Update the error bound to 200; write the new boundary cases before coding. Do not change the original reference contract to make this variation pass.

In a disposable copy, introduce one defect at a time: replace the count with a count of distinct values; discard zero via a truthiness check; replace absolute distance with signed difference; or return zero extrema for empty input. For each, predict which case should fail, run the tests, record the failure, then restore the implementation and rerun. A passing suite that does not catch these deliberate defects needs stronger tests.

Hints for independent work: (1) define the accepted numerical domain first; (2) retain the original units and distinguish measurement count from total; (3) make the empty branch explicit before division. Complexity under the stated small-integer bounds is O(n) time and O(1) additional working space, excluding the existing input and fixed-size output. No data copies, external operations or large allocations are required.

**Deliverables and acceptance:** Provide your hand trace, requirements, standalone implementation, expected-versus-observed table for all twenty cases, at least three additional independent cases, a defect-detection log, input-preservation evidence and a short explanation of the changed policy. Pass the exercise only when you can reimplement the changed version without AI assistance, explain every field's meaning, and distinguish undefined statistics from observed zero.

## 12. Guided Lab B — Explicit decimal rounding policy for small billing batches

**Level:** Intermediate foundational practice. **Associated theory:** Sections 4, 7–9. **Purpose:** Demonstrate exact decimal input, explicit rounding and the difference between summing rounded lines and rounding a total. **Prerequisites:** Strings, list iteration, exact-type checks, decimal fractions, integer addition and the midpoint rule. Decimal is a narrowly scoped standard-library preview.

### 12.1 Problem definition and policy

An offline synthetic usage-billing exercise supplies nonnegative amounts with exactly three decimal places in a single currency unit. Fractional minor units are possible before final reporting. The exercise compares two rounding policies at two decimal places:

1. Sum exact line amounts, then round the grand total once (`rounded_total`).
2. Round each line independently, then add rounded lines (`sum_rounded_lines`).

Both use `ROUND_HALF_EVEN`. The first is the selected policy for this lab; the second is a diagnostic comparison, not an alternative chosen opportunistically. This is not legal, tax, payment or accounting guidance. Real invoices require the applicable currency, contractual rounding stage and regulatory policy. Refunds, mixed currencies, rates, multiplication, tax and externally provided decimal contexts are outside this contract.

Input: an exact list of 0–1,000 exact strings in ASCII decimal syntax. Each string must contain one to four digits, a single period, and exactly three fractional digits. Leading zeros are accepted; spaces, signs, exponent notation, separators, Unicode digits and missing decimal places are rejected. Numeric value must be between 0.000 and 1000.000 inclusive. Reject wrong types with `TypeError`; invalid syntax, count or range with `ValueError`. Validate all input before constructing the result. Input is preserved.

Output: a fresh dictionary with `count` (int) and `exact_total`, `rounded_total`, `sum_rounded_lines`, `line_minus_total` (Decimal). All Decimal results are finite; `exact_total` has three decimal places and other fields have two. The signed difference is `sum_rounded_lines - rounded_total`.

Example: `["0.005", "0.005"]`. Each line is exactly half a cent. Ties-to-even rounds each to 0.00; exact total 0.010 rounds to 0.01. The diagnostic difference is -0.01. An implementation that converts inputs to binary floats or rounds before summing violates the selected contract.

### 12.2 Reasoning and trace

```text
Input list
   |
   v
Validate list size and each exact string against narrow ASCII grammar
   |
   v
Parse Decimal from validated text; verify range
   |
   v
Under a controlled local decimal context:
   +-- Sum exact three-place amounts --> quantize total to two places
   +-- Quantize individual amounts --> sum two-place amounts
   |
   v
Calculate signed difference; return fresh report
```

| Input line | Exact amount | Running exact total | Rounded line | Running rounded-lines total |
|---|---:|---:|---:|---:|
| Start | — | 0.000 | — | 0.00 |
| `"0.005"` | 0.005 | 0.005 | 0.00 | 0.00 |
| `"0.005"` | 0.005 | 0.010 | 0.00 | 0.00 |

Final grand-total quantization yields 0.01; diagnostic difference is -0.01. The exact-total invariant is that its value equals the mathematical sum of the processed amounts. Given the fixed three-place input and bounded total of at most 1,000,000.000, the specified 28-digit context is more than sufficient to represent each accumulated value exactly. Rounded lines also fit this context. Choose a fresh standard context rather than inheriting a potentially modified caller context.

Pseudocode:

```text
FUNCTION billing_summary(lines)
    require exact list and size limit
    create fresh standard decimal context with precision 28
    FOR EACH line
        require exact string; check bounded length before parsing
        require one decimal point and permitted ASCII digits
        parse from text; require allowed range
        collect parsed amount
    END FOR
    exact_total := sum of parsed amounts with three-place zero
    rounded_total := quantize exact_total with two-place half-even policy
    sum_rounded_lines := sum of quantized lines with two-place zero
    RETURN count, exact_total, rounded_total, sum_rounded_lines, difference
END FUNCTION
```

### 12.3 Guided reference implementation

The decimal context is isolated from the caller and restored at exit. We explicitly create a fresh `Context` rather than relying on global precision, rounding, exponent limits or trap settings. Its ordinary finite operations fit the bounded input domain. `with` is a context-manager preview; here it establishes local arithmetic settings. No permanent global changes are needed.

```python
# LAB_B
from decimal import (Context, Decimal, ROUND_HALF_EVEN, localcontext,
                     InvalidOperation, DivisionByZero, Overflow)


def billing_summary(lines):
    if type(lines) is not list:
        raise TypeError("lines must be a built-in list")
    if len(lines) > 1000:
        raise ValueError("too many lines")

    # Explicitly define all relevant context properties and traps.
    # Inexact rounding is intended at the declared quantization stage.
    context = Context(prec=28, rounding=ROUND_HALF_EVEN,
                      Emin=-999, Emax=999, capitals=1, clamp=0,
                      flags=[], traps=[InvalidOperation, DivisionByZero, Overflow])
    with localcontext(context):
        amounts = []
        for line in lines:
            if type(line) is not str:
                raise TypeError("line must be text")
            if not 5 <= len(line) <= 8:
                raise ValueError("invalid amount length")
            parts = line.split(".")
            if len(parts) != 2:
                raise ValueError("expected a decimal point")
            whole, fraction = parts
            if not 1 <= len(whole) <= 4 or len(fraction) != 3:
                raise ValueError("invalid decimal scale")
            if not (whole.isascii() and whole.isdigit()
                    and fraction.isascii() and fraction.isdigit()):
                raise ValueError("expected ASCII digits")
            amount = Decimal(line)
            if not Decimal("0.000") <= amount <= Decimal("1000.000"):
                raise ValueError("amount out of range")
            amounts.append(amount)

        cent = Decimal("0.01")
        exact_total = sum(amounts, start=Decimal("0.000"))
        rounded_total = exact_total.quantize(cent, rounding=ROUND_HALF_EVEN)
        rounded_lines = []
        for amount in amounts:
            rounded_lines.append(amount.quantize(cent, rounding=ROUND_HALF_EVEN))
        sum_rounded_lines = sum(rounded_lines, start=Decimal("0.00"))
        return {"count": len(amounts), "exact_total": exact_total,
                "rounded_total": rounded_total,
                "sum_rounded_lines": sum_rounded_lines,
                "line_minus_total": sum_rounded_lines - rounded_total}

sample = ["0.005", "0.005"]
report = billing_summary(sample)
assert report == {"count": 2, "exact_total": Decimal("0.010"),
                  "rounded_total": Decimal("0.01"),
                  "sum_rounded_lines": Decimal("0.00"),
                  "line_minus_total": Decimal("-0.01")}
assert report["exact_total"].as_tuple().exponent == -3
assert report["rounded_total"].as_tuple().exponent == -2
assert sample == ["0.005", "0.005"]
print(report)
```

The narrow grammar prevents non-finite values and scientific notation from entering this calculation. `str.isdigit()` alone accepts many Unicode digits; `isascii()` enforces the stated representation. A length limit before parsing bounds the work spent inspecting an individual string. The context traps invalid operations, division by zero and overflow, while allowing intentional inexact quantization. Under these bounds, exact addition cannot overflow or lose precision. In a broader system, review the signal/trap policy and explicitly validate finite values; do not disable traps indiscriminately. No float conversion occurs.

### 12.4 Test plan — use a separate exact-integer oracle

For a three-place amount, convert the written digits to integer thousandths by hand. For nonnegative integer thousandths `t`, divide by 10 to obtain integer cents `q` and remainder `r`. If r is less than 5, keep q; if greater than 5, increment q; if equal to 5, increment only if q is odd. This independent arithmetic is a useful test oracle for the declared nonnegative half-even policy. Do not call `quantize()` in both the subject under test and the supposedly independent oracle.

| ID | Lines | Exact total | Rounded total | Sum rounded lines | Difference |
|---|---|---:|---:|---:|---:|
| B01 | `[]` | 0.000 | 0.00 | 0.00 | 0.00 |
| B02 | `["0.000"]` | 0.000 | 0.00 | 0.00 | 0.00 |
| B03 | `["0.005", "0.005"]` | 0.010 | 0.01 | 0.00 | -0.01 |
| B04 | `["0.015", "0.015"]` | 0.030 | 0.03 | 0.04 | 0.01 |
| B05 | `["2.675"]` | 2.675 | 2.68 | 2.68 | 0.00 |
| B06 | `["2.665"]` | 2.665 | 2.66 | 2.66 | 0.00 |
| B07 | `["1.234", "2.345"]` | 3.579 | 3.58 | 3.57 | -0.01 |
| B08 | `["0001.005"]` | 1.005 | 1.00 | 1.00 | 0.00 |
| B09 | `["1000.000"] * 1000` | 1000000.000 | 1000000.00 | 1000000.00 | 0.00 |
| B10 | `["0.004", "0.006"]` | 0.010 | 0.01 | 0.01 | 0.00 |

| ID | Invalid input | Expected |
|---|---|---|
| B11 | `["1000.001"]` | `ValueError` |
| B12 | `["-1.000"]` | `ValueError` |
| B13 | `["+1.000"]` | `ValueError` |
| B14 | `["1.00"]` | `ValueError` |
| B15 | `["1.0000"]` | `ValueError` |
| B16 | `["1e3"]` | `ValueError` |
| B17 | `["NaN"]` | `ValueError` |
| B18 | `["Infinity"]` | `ValueError` |
| B19 | `["١.000"]` | `ValueError` |
| B20 | `[" 1.000"]` | `ValueError` |
| B21 | `["1..00"]` | `ValueError` |
| B22 | `[1.0]` | `TypeError` |
| B23 | `[True]` | `TypeError` |
| B24 | `("1.000",)` | `TypeError` |
| B25 | `["0.000"] * 1001` | `ValueError` |
| B26 | `["1_0.000"]` | `ValueError` |

Verify the count even for zero-valued lines and check Decimal output scale with `as_tuple().exponent`; ordinary Decimal equality alone cannot distinguish `0.0` from `0.00`. The output difference must exactly equal the two rounded totals' difference. Verify input preservation, including on invalid data. As an additional environment test, temporarily set the caller's decimal precision to 2 inside a separate `localcontext`, call the reference function on `["1000.000", "0.005"]`, and confirm that the correct 1000.00 rounded total is returned and caller context settings remain unchanged.

### 12.5 Independent changed policy and fault detection

Implement the same exact-text input contract independently but use `ROUND_HALF_UP` consistently for both rounding stages. Predict the results for B03, B04, B05 and B06 first. In the nonnegative oracle, increment whenever the remainder is at least 5. Write tests that distinguish this new policy from the original half-even policy. Document why the choice is a requirements decision, not a performance decision. Keep the original implementation and expected results unchanged.

In a disposable copy of the original, inject defects: construct Decimal from a binary float before quantizing; use the wrong rounding mode; or use `sum_rounded_lines` as the selected rounded total. Predict which fixture detects each error. Restore after each attempt. A test suite containing no midpoint cases cannot demonstrate the difference between rounding modes. For the float defect, use a test that preserves original decimal information and detects binary conversion at the midpoint (e.g., B05 using `Decimal(2.675)`), rather than assuming every float-to-string round-trip changes the value.

Hints: (1) specify the input grammar and scale before selecting a parser; (2) keep exact amounts and rounded amounts separate; (3) verify the rounding stage using two half-cent lines, not only one. Complexity is O(n) time and O(n) extra space for two lists of bounded-size Decimal values, under the stated precision and input limits. A streaming accumulator could reduce working space but would require a different input interface and error/consumption policy. The lab uses only small local synthetic lists.

**Deliverables and acceptance:** Provide a manually calculated trace, your exact input/rounding contract, expected-versus-observed table for all 26 cases, at least three independent boundary or environment cases, the changed-policy implementation, and fault-detection evidence. Be able to explain why `round(2.675, 2)` and decimal quantization of `"2.675"` can differ, why sum-of-rounded-lines differs from rounded-total, and why `Decimal` does not remove the need for a rounding policy. Pass only after independently defending the changed policy and demonstrating a failing case for the wrong policy.

## 13. Independent coding exercises (no full solutions supplied)

Attempt these after both labs, with no AI-generated implementations on the first attempt. For every exercise: record prerequisites (this lesson and prior collection/type lessons), define input–process–output and pre/postconditions, hand-trace a normal and boundary case, write pseudocode and tests before code, and record version, execution evidence, failures, corrections and complexity. Use the local bounded environment from Section 1.2. If stuck, use hints in order, then review the corresponding theory instead of copying a solution. Treat each acceptance contract as a small engineering specification; do not silently adjust expected results to match your program.

### Exercise A — Batch and distinct observation summary

**Level:** Beginner. **Objective:** Distinguish observation count, distinct count and numerical total. **Problem:** Given an exact list of at most 100 exact integers in 0–100 inclusive, return a dictionary with `count`, `distinct_count`, `total`, `minimum`, `maximum`. Undefined extrema are None for empty input. Preserve input. Reject incorrect types with TypeError and out-of-range/oversized input with ValueError.

Normal example `[0, 4, 4]` → count 3, distinct_count 2, total 8, minimum 0, maximum 4. Empty input → counts and total 0, extrema None. Boundary `[100]` → all counts 1 and numerical fields 100. Invalid `[True]`, `["4"]`, `[-1]`, 101 items. Confirm that duplicate observations are retained in total and count.

Design guidance: separate validation, counting and extrema; define the empty policy explicitly. Pseudocode starter: VALIDATE collection and items; COUNT observations and distinct values; COMPUTE total; SELECT extrema under empty policy; RETURN report. Hint 1: compare list length to set length. Hint 2: do not compute extrema of an empty iterable without a deliberate policy. Hint 3: use a distinct set only for the distinct count. Verify no mutation and show that a duplicate increases count and total but not distinct count. Complexity: justify expected O(n) time and O(k) set space for k distinct bounded integers. Deliver a runnable function, tests for all listed cases and two independent cases, plus a trace and mutation-failure drill. Acceptance: all contract cases pass, no artificial zero extrema, and the learner can explain the difference between two denominators.

### Exercise B — Select the least expensive model record

**Level:** Beginner to intermediate. **Objective:** Apply `min` with key functions and explicit ties. **Problem:** Input is an exact list of up to 100 exact dictionaries, each with exactly `id` (nonempty exact string of at most 30 ASCII characters) and `cost_paise` (exact integer, 0–100000). Reject duplicate IDs, missing/extra fields and invalid values with ValueError; reject wrong input/field types with TypeError. Output a fresh copy of the record with the smallest cost; among equal costs choose the lexicographically smallest ID. Empty input returns None. Inputs are not modified. This is a synthetic ranking exercise, not an actual model-provider decision policy.

Example `[{'id':'b','cost_paise':10}, {'id':'a','cost_paise':10}]` → `{'id':'a','cost_paise':10}`. Test zero cost, reversed order, one item, empty, duplicate ID, `True` cost, missing field, non-ASCII ID and negative cost. The output copy must not alias a selected input record; its fields are immutable by contract. Pseudocode: VALIDATE all records and uniqueness; IF empty RETURN undefined; SELECT by cost then ID; COPY selected record. Hint 1: select with a tuple-valued key. Hint 2: do not return the comparison key itself. Hint 3: check record shape before indexing. Complexity: expected O(n) selection with bounded field costs, O(n) uniqueness tracking. Acceptance: ties are permutation-independent for distinct IDs, original records are preserved, and wrong field types are rejected. Provide tests that would fail if tie-breaking or the copy were removed.

### Exercise C — Evaluate numerical error without losing the sign

**Level:** Intermediate. **Objective:** Separate directional error and magnitude; round only final metrics. **Problem:** Input two exact lists of equal length, up to 100 integer values in -1000 to 1000, with exact integers only. Define signed error as actual minus prediction. Output `count`, `signed_total`, `absolute_total`, `mean_signed`, `mean_absolute`, `max_absolute`, with None for the last three fields if empty. Return final means rounded with `round(..., 2)`; exact integral totals and maximum. Wrong types raise TypeError, unequal lengths/invalid range/size raise ValueError. No mutation.

Example actual `[10, 20]`, prediction `[12, 18]` → count 2, signed_total 0, absolute_total 4, mean_signed 0.0, mean_absolute 2.0, max_absolute 2. Boundary: both empty, single exact match, extreme signed difference 2000. Invalid: mismatched lengths, Boolean item, out-of-range item, tuple instead of list. Pseudocode: VALIDATE lengths and contents; LOOP over paired observations and accumulate signed and absolute totals and maximum; HANDLE empty; ROUND final means. Hints: match observations by index; do not take absolute value after summation; initialize maximum safely under the contract. Verify `abs(signed_total) <= absolute_total` and that exact agreement gives zero absolute error. Explain why these descriptive statistics are not a full ML evaluation. Complexity: O(n) time; target O(1) extra space using counters. Acceptance: test cancellation of opposite signed errors and all listed failures, and defend the sign convention independently.

### Exercise D — Compare two explicit rounding policies using integer arithmetic

**Level:** Intermediate. **Objective:** Translate exact midpoint reasoning into code without floats. **Problem:** Accept a list of at most 100 exact nonnegative integer thousandths (0–1000000). Return two integer-cent totals for rounding the grand total once using half-even versus half-up. Reject incorrect types with TypeError and invalid range/size with ValueError. Preserve input. No Decimal, floats, `round()` or string formatting are required; use integer quotient and remainder. This is an independent variation, not a general signed-number rounding library.

Example `[5]` → half_even 0, half_up 1. `[15]` → both 2; `[5, 5]` → both 1. Test `[4]`, `[6]`, `[25]`, empty, repeated lines, largest allowed values, negative, `True` and strings. Pseudocode: VALIDATE; SUM in thousandths; DECOMPOSE total into whole cents and remainder; APPLY each policy; RETURN both results. Hint 1: identify the neighboring integer cent values. Hint 2: the tie at remainder 5 requires parity for half-even. Hint 3: compare to a hand-calculated table covering remainders 0–9 and both even/odd whole cents. Complexity: O(n) time, O(1) extra space under the bounds. Acceptance: no intermediate rounding, both policies correct over all 20 parity/remainder combinations, and independently explain the difference between the two rules.

## 14. Complexity, performance and engineering trade-offs

Let n be the number of items in a finite iterable, k the number of distinct items, and assume bounded-size ordinary built-in operands unless stated otherwise. Python integers may grow, strings may be long, equality and ordering may scan elements, and user-defined methods may do arbitrary work. Big-O estimates below are models under the specified assumptions, not language-wide guarantees or measured performance claims.

| Operation | Typical time | Additional working space | Qualification |
|---|---|---|---|
| `len()` of ordinary sized built-in collection | O(1) | O(1) | CPython usual size metadata; custom protocols vary |
| `sum()` of bounded integers | O(n) | O(1) accumulator | Arithmetic cost depends on integer magnitude; float algorithms differ |
| `min()` or `max()` | O(n) comparisons | O(1) selected item/key | Add comparison/key function costs; may consume iterator |
| `abs()` of bounded real number | O(1) | O(1) | Arbitrary precision and custom types can increase costs |
| `round()` of bounded float, bounded digits | O(1) in n | O(1) in n | Work depends on type and requested precision |
| `type()` of an ordinary object | O(1) | O(1) | One-argument form; implementation observation |
| `len(set(items))` | Expected O(n) | O(k) | Hash/equality cost and collisions matter |
| Materialize an iterator then summarize | O(n) | O(n) | Must be finite and bounded; iterator consumed |

For Lab A, validation, total, min, max and error computation perform several linear scans. A constant number of linear passes remains O(n); it is not O(n²). This is readable and easy to test. For an unbounded stream, use streaming algorithms and stateful count/min/max/total (later modules), not `list(stream)` with no admission limit. For Lab B, explicit list allocation keeps stages easy to inspect. A fused aggregation could compute both totals in one pass, but must preserve rejection semantics and precision policy.

A single timing on a small laptop is not evidence of an optimization. If you want to compare solutions, use deterministic synthetic bounded inputs, verify outputs first, run repeatedly in the same environment, and report the version and workload. Do not measure or claim production throughput from these tiny exercises. The objective here is semantic correctness and reasoning about resource growth.

## 15. Systematic debugging and common misconceptions

| Symptom | Likely cause | Diagnostic and correction |
|---|---|---|
| `len(5)` raises TypeError | Numeric object not sized | Inspect `type(5)`; decide which collection to count |
| Count differs after conversion to set | Duplicates collapsed | Inspect list length and distinct length; choose intended denominator |
| Text length differs from API byte limit | Confused code points and encoded bytes | Encode in required encoding and measure bytes |
| `sum()` raises TypeError for numeric-looking text | Values were never parsed | Validate text and explicitly convert under File 19's rules |
| Total is suspicious but no exception | Summed mapping keys rather than values | Trace iteration; inspect keys and values separately |
| Empty window crashes or reports 0 mean | Missing empty policy | Return explicit undefined statistics before dividing |
| `min`/`max` fails with mixed values | No valid comparison order | Validate type/unit or define intentional key |
| Wrong tie winner | Iteration order or unspecified tie policy | Use ordered input or deterministic secondary comparison key |
| `max(..., key=...)` returns a record | Misunderstood key semantics | Inspect selected record; extract desired value explicitly |
| NaN result or unpredictable extremum | Non-finite observations | Apply explicit finite-value admission policy |
| Error seems too low | Signed errors canceled | Compute `abs` of each error before summing |
| Rounded total looks wrong | Binary representation or wrong rounding stage | Inspect original text, arithmetic type and rounding policy |
| Two-decimal display lacks trailing zero | Confused rounding and formatting | Format only at presentation boundary |
| True accepted as integer quantity | Subclass-aware check used despite exact schema | Use deliberate exact built-in type check if appropriate |
| Built-in is not callable | Name shadowed by a variable | Rename local variable; restart test session |
| Second iterator summary returns zero | Input already exhausted | Use a fresh iterator or explicit single-pass algorithm |

A debugging sequence: reproduce with the smallest synthetic input; record actual and expected value and type; classify the error (syntax, runtime, logical, numerical or contract); trace intermediate states; change one factor at a time; add a regression test; rerun previously passing checks. Do not merely suppress exceptions, coerce all values to strings, round everything, or filter out falsy values. Those workarounds can make code run while silently changing the required meaning.

## 16. Real-world engineering applications and boundaries

- **Software and backend engineering:** Validate request size and field types, calculate order totals, select records by a documented sort key, distinguish no observations from a measured zero. A production API also needs schema validation, authorization, error contracts, concurrency and auditability; the built-ins alone are not those controls.
- **Data engineering:** Count raw versus distinct rows, aggregate validated values, compare counts before and after transformation, maintain units and denominators, report missing or invalid records. SQL and distributed processing may have different null and numeric semantics; never infer their behavior solely from Python.
- **DevOps and SRE:** Summarize bounded monitoring windows and compare actual against targets. Mean, minimum and maximum are not percentiles or guarantees of reliability; establish sample size, time window, units and aggregation policy. Observability systems require additional workload and data-quality context.
- **Machine learning and MLOps:** Compute simple baseline error metrics, validate finite model outputs and count data samples. Dataset leakage, evaluation splits, weighted metrics and statistical uncertainty require dedicated treatment. Framework tensors have different semantics, and built-in `sum` or `min` may not be the right vectorized operation.
- **AI infrastructure and agentic systems:** Validate bounded usage observations and compare measured cost components under a consistent currency/rounding policy; use actual tokenizer/provider usage counters rather than string length for token counts. A toy billing summary is not provider invoice reconciliation, a quota enforcement mechanism or an authorization control.

The stage-level expense ledger can reuse exact amount aggregation and a declared rounding contract, the log investigation CLI can reuse count and extrema concepts, and the interactive expense and temperature calculator can reuse numeric and type-validation decisions. These are intended connections to their named roadmap artifacts, not claims about their actual implementations or approval status. Do not rewrite those repositories during this lesson.

## 17. Knowledge checks, mastery and independent evidence

### 17.1 Predict before execution

Write the result, type (where meaningful) or exception class for each expression, together with a one-sentence reason. Do not look at previous examples until after your attempt. No answer key is supplied here for these independent checks.

1. `len([[], [1, 2], []])`
2. `len("a\u0301".encode("utf-8"))`
3. `len({1, True, 1.0})`
4. `sum([], start=2.0)`
5. `sum({1: 12, 2: 24})`
6. `sum([2, "3"])`
7. `min([], default=0, key=len)`
8. `max(["ab", "cd", "e"], key=len)`
9. `max(1, 2, default=0)`
10. `abs(-3 - 4j)`
11. `abs(-5) + abs(5)` compared with `abs(-5 + 5)`
12. `round(4.5)` and `round(5.5)`
13. `round(-25, -1)`
14. `type(round(4.25, 0))`
15. `round(2.675, 2)` on the recorded interpreter: explain representation, not just the result.
16. `type(True) is int` versus `isinstance(True, int)`
17. `type(type([])) is type`
18. After `it = iter([1, 2])`, evaluate `sum(it)` twice; explain the state change.

### 17.2 Explain, design and defend

- Explain why a zero total cannot establish that observations exist.
- Explain why `max(records, key=rank)` is not the same as `max(rank(record) for record in records)`.
- Derive the expected minimum after each candidate for `[5, 2, 2, -1]`; describe a first-encounter tie rule for equal keys.
- Explain why adding absolute distances and then averaging differs from taking the absolute value of a signed average.
- Explain the difference between exact Decimal input construction, arithmetic context and quantization stage.
- Identify a case where `round` and `int` give different results and where formatting does not return a number.
- Defend the exact-type choice in the labs; describe when accepting subclasses would be more appropriate.
- Design a failure test for a program that drops zero observations; design one for a program that sums rounded lines instead of rounding the exact total.

### 17.3 Evidence and suggested mastery gate

Keep a local record of interpreter version, OS, exact script version, input cases, independently predicted outcomes, observed output or exception, mismatches, remediation and retest results. For each practical activity, retain the original requirements, trace and tests, not just screenshots of green output. Never claim execution you did not perform or treat author verification as your own work.

Suggested lesson exit criteria (a study rubric, not a replacement for approved stage governance):

| Competency | Required evidence |
|---|---|
| Built-in contracts | Correct explanation of all seven, including key/default and empty input |
| Predictions | At least 16 of 18 prediction tasks correct on a first or remedial attempt; explain every corrected answer |
| Numerics | Correctly distinguish float approximation, exact integer/decimal representation, rounding and formatting |
| Practical correctness | Both guided labs pass every required fixture; normal, empty, invalid and changed-policy cases demonstrated |
| Independent coding | Complete at least exercises A and B unaided, then C and D to consolidate; pass all specified cases before claiming lesson mastery |
| Debugging and evidence | Demonstrate at least one failing defect in each lab, restore it and rerun tests |
| Oral technical defense | Explain each validation, denominator, unit, rounding stage and the relevant complexity assumptions without AI |

Any unresolved error in empty-input, zero preservation, signed/absolute error, non-finite values, numeric type validation or rounding policy blocks a mastery claim even if the numerical score is high. Remediate the specific gap and repeat with a fresh input rather than memorizing one expected result.

### 17.4 AI-assisted verification protocol

First attempt the independent exercises without generated solutions. Later, use AI only to critique your reasoning, propose additional test cases or clarify a documented API. Verify any claimed behavior on the pinned interpreter version and reconcile discrepancies with authoritative documentation. Do not allow AI to remove tests, change expected results without justification, replace exact arithmetic with an approximate shortcut, hide exceptions or use unsupported APIs. Save the original oracle and compare it with the revised tests. Independently modify the rounding policy or accepted domain, explain every line of the change and reproduce the outcome without AI assistance. Do not disclose private data, credentials or customer billing information to a coding assistant.

## 18. Summary and downstream learning boundaries

`len` counts the appropriate size unit; `sum` accumulates compatible values; `min` and `max` select extrema with deliberate comparison, tie and empty rules; `abs` computes magnitude without retaining direction; `round` applies numeric rounding whose observed result depends on representation and type; `type` inspects exact object type. Always specify a data contract, handle invalid and empty input explicitly and choose precision according to the problem.

Before proceeding, explain why `sum([])` is zero while an empty mean is undefined, why `bool` must sometimes be excluded from numerical inputs, why a key function returns a comparison value rather than the final selected item, and why final decimal rounding may need a different numeric representation. File 23, `23-none-sentinels-and-missing-vs-empty-values.md`, owns the systematic treatment of None, sentinels, missing versus empty and default-value handling. Module 03 owns general conditions, loops and execution tracing; Module 04 owns function design, arguments and scope; Module 05 owns collection algorithms, comprehensions and deeper complexity reasoning. Later data, ML, MLOps and AI infrastructure disciplines own production aggregation, performance evaluation and service-level numerical contracts. This lesson introduces only the supporting concepts needed to use built-ins correctly.
