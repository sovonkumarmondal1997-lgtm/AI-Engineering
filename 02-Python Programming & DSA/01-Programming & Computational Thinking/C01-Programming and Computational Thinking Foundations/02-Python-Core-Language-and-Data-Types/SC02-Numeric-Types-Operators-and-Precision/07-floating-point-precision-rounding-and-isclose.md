# 07 — Floating-Point Precision, Rounding and `math.isclose()`

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`  
**Subcategory:** `SC02-Numeric-Types-Operators-and-Precision/`  
**Level:** Beginner | **Environment:** Local Python 3, standard library only

## 1. Learning objectives and prerequisites

Imagine that a model evaluation script predicts an error of 0.3, but a computed result is `0.30000000000000004`. An exact equality test rejects it. Is the model wrong, is the program wrong, or is the difference caused by numeric representation? A reliable engineer distinguishes those possibilities instead of removing the test or increasing the tolerance until it passes.

By the end of this lesson, you should be able to:

- Explain why many decimal fractions are approximate in binary floating point.
- Inspect a float's exact stored rational value and its displayed representation.
- Distinguish representation error, arithmetic rounding error, cancellation, overflow and underflow.
- Explain why rounding a value or its display does not necessarily eliminate error.
- Derive absolute error and scale-aware tolerances, including comparisons near zero.
- Use `math.isclose()` correctly, including explicit policies for non-finite values.
- Design and independently test a numerical comparison contract for a small AI evaluation report.

### 1.1 Readiness

Review [File 05 — Numeric types](05-integer-float-complex-bool-and-numeric-representations.md), [File 06 — Operators](06-operators-and-precedence.md), and [File 04 — Console formatting](../SC01-Interpreter-Syntax-Variables-and-Console-IO/04-input-print-and-console-formatting.md). Reuse binary fractions from Computer Fundamentals and input–process–output, dry runs and correctness reasoning from Module 01. You should already distinguish `int`, `float`, `bool`, division, multiplication, equality and assignment.

Use Python 3.12 as the instructional baseline. Check `python --version` (or your configured `python3` or `py` launcher). Save each numbered example as its own UTF-8 script in a disposable practice directory and run it with your launcher. No network, external packages, sensitive data or paid resources are required. `import math` loads the standard-library mathematical functions; use the supplied calls now and study imports and function design in their later modules.

All outputs marked **Expected** are oracles for your own execution, not evidence that you have executed them. Exact representation examples assume the usual IEEE 754 binary64 platform with round-to-nearest arithmetic. Check Example 01 first. If your environment differs, document and investigate any changed results instead of forcing your output to match. For every example: predict → trace → execute → compare → explain → vary.

## 2. Precision, accuracy and representation

A mathematical real number is an abstraction. A Python `float` is a finite machine representation of a real-number approximation, or a special value. Python integers, in contrast, represent whole numbers exactly subject to resource limits. We use floats because they provide a useful range and efficient approximate arithmetic for measurements, statistics and scientific computing.

| Term | Meaning | Example |
|---|---|---|
| Precision | How finely a value can be represented or distinguished | Adjacent representable numbers around 1.0 |
| Accuracy | How close a result is to the intended reference | A sensor reading compared with a calibrated reference |
| Representation error | Difference between an intended exact number and the stored approximation | Binary approximation to decimal 0.1 |
| Arithmetic rounding error | Difference introduced by rounding an operation's result to a representable value | Adding two already approximate numbers |
| Display precision | Digits selected for presentation | `f'{value:.2f}'` |
| Tolerance | A specified acceptance allowance | An absolute error at most 0.01 ms |

More printed digits do not make a sensor more accurate. More machine precision does not correct biased inputs or an incorrect formula. Tolerance is an engineering requirement, not a way to hide defects.

### Example 01 — Inspect the platform

```python
import sys

print(sys.float_info.radix)
print(sys.float_info.mant_dig)
print(sys.float_info.max_exp)
print(sys.float_info.min_exp)
```

**Expected:**

```text
2
53
1024
-1021
```

These values describe the typical binary64 format: base 2, 53 significant binary digits for normal numbers, maximum unbiased normal exponent 1023 and minimum unbiased normal exponent -1022. The `*_exp` attributes use their own exponent convention. They are not memory sizes. The float object also has implementation overhead.

## 3. How binary fractions work

Decimal fractions use powers of 10. Binary fractions use powers of 2. The first four positions after the binary point have weights 1/2, 1/4, 1/8 and 1/16.

```text
binary:  0 . 1   0   1
weight:      1/2 1/4 1/8
value:       1/2 + 0 + 1/8 = 5/8 = 0.625
```

### 3.1 Which decimal fractions terminate in binary?

A reduced rational fraction has a terminating binary expansion exactly when its denominator is a power of two (including 1). It must also fit the format's available precision and range to be stored exactly as a float. The mathematical fraction 1/10 reduces to a denominator containing the factor 5; its binary digits repeat forever. Multiplying the fractional remainder by 2 gives successive bits:

| Remainder before | Twice remainder | Next bit | Remainder after |
|---:|---:|---:|---:|
| 0.1 | 0.2 | 0 | 0.2 |
| 0.2 | 0.4 | 0 | 0.4 |
| 0.4 | 0.8 | 0 | 0.8 |
| 0.8 | 1.6 | 1 | 0.6 |
| 0.6 | 1.2 | 1 | 0.2 |

The remainder 0.2 recurs, so the pattern continues: `0.0001100110011...` in base 2. This table uses exact mathematical decimal fractions; running the same steps with floats may itself introduce error.

### Example 02 — Exactly representable fractions

```python
print(0.5 + 0.25 == 0.75)
print(0.625.as_integer_ratio())
print(0.125.as_integer_ratio())
```

**Expected:**

```text
True
(5, 8)
(1, 8)
```

`as_integer_ratio()` returns the exact numerator and denominator of a finite stored float. Parentheses here display a tuple of two integers; tuple details come later.

### 3.2 Binary64 intuition

```text
| sign: 1 bit | exponent: 11 bits | fraction field: 52 bits |
```

For a normal binary64 number, the value is `(-1)**sign * (1 + fraction_field / 2**52) * 2**(exponent_field - 1023)`. The leading 1 is implicit, so normal values have 53 significant bits. Exponent field zero supports zero and subnormal values (with an implicit leading 0 and fixed scale `2**-1022`). The all-ones exponent field encodes infinities and NaNs. This is a numerical payload, not the layout of every Python object or implementation.

When an exact real result lies between adjacent representable values, ordinary binary64 round-to-nearest chooses the nearer value; exact midpoint ties go to the representation with even low bit. Conversion of 0.1 therefore picks a nearby rational, not the entire infinite binary expansion.

### Example 03 — Inspect the stored value of 0.1

```python
value = 0.1
print(value.as_integer_ratio())
print(format(value, '.25f'))
print(value.hex())
```

**Expected:**

```text
(3602879701896397, 36028797018963968)
0.1000000000000000055511151
0x1.999999999999ap-4
```

The denominator is `2**55`. The exact signed representation error relative to 1/10 is `1 / 180143985094819840`, approximately `5.55e-18`. Derive it using integer arithmetic: `10 * numerator - denominator = 2`. Do not estimate that error by subtracting the Python literal `0.1` from the same float, which yields zero.

The hexadecimal form is an exact, compact representation of the finite stored value. In the display, `p-4` denotes a power of two, not a power of 16.

### Example 04 — Same float, several displays

```python
value = 0.1
print(repr(value))
print(f'{value:.2f}')
print(f'{value:.17g}')
print(float.fromhex(value.hex()) == value)
```

**Expected:**

```text
0.1
0.10
0.10000000000000001
True
```

The compact representation is intended to round-trip for finite floats. The `.2f` string is intended for readers, not exact serialization. Use `float.fromhex` for a hex float string; ordinary `float()` parses decimal numeric text, not this hexadecimal notation.

## 4. Arithmetic precision and loss of information

### Example 05 — The classic equality failure

```python
actual = 0.1 + 0.2
expected = 0.3
print(actual)
print(expected)
print(actual == expected)
print(actual - expected)
```

**Expected:**

```text
0.30000000000000004
0.3
False
5.551115123125783e-17
```

The literal operands are approximations; their sum is rounded again. `==` compares the numeric values actually represented. It has no knowledge of the intended decimal formula. An exact-equality failure is informative; whether it is acceptable depends on the computation's contract.

### Example 06 — Pre-rounding does not solve the problem

```python
print(round(0.1, 1) + round(0.2, 1) == round(0.3, 1))
print(round(0.1 + 0.2, 1) == 0.3)
```

**Expected:**

```text
False
True
```

Post-rounding can make a particular example compare equal, but is not a general numerical acceptance rule. It may erase meaningful information, and it leaves results in the same floating-point format.

### 4.1 Spacing and machine epsilon

Floating-point numbers are not equally spaced across the whole number line. Normal numbers within a power-of-two interval share spacing, which increases with magnitude. Near 1.0 the next larger binary64 number is `1 + 2**-52`. The value `sys.float_info.epsilon` describes this local gap, not the maximum error of a long computation. An ULP (unit in the last place) is a local representation scale; `math.ulp()` and `math.nextafter()` help inspect it. These are diagnostic tools, not universal acceptance tolerances.

### Example 07 — Measure local spacing

```python
import math
import sys

print(math.ulp(1.0) == sys.float_info.epsilon)
print(math.nextafter(1.0, math.inf) - 1.0)
print(math.ulp(2.0) == 2 * math.ulp(1.0))
```

**Expected:**

```text
True
2.220446049250313e-16
True
```

### Example 08 — Small integer increment lost at large scale

```python
large = float(2**53)
print(large + 1 == large)
print(large + 2 == large)
print(2**53 + 1 == 2**53)
```

**Expected:**

```text
True
False
False
```

Never convert an exact large identifier, byte count or event count into a float merely to make it convenient for storage or comparison. Beyond the precision limit, distinct integers may collapse to the same float.

### 4.2 Cancellation and accumulation

Subtracting two nearly equal approximations can remove leading significant digits, exposing errors that are large relative to the small answer. The subtraction itself may be exactly representable; the problem can be uncertainty or error already present in its operands. Reordering terms may change the answer because intermediate operations round independently. Mathematical associativity does not guarantee floating-point associativity.

### Example 09 — Order changes the result

```python
print((1e16 + 1.0) - 1e16)
print((1e16 - 1e16) + 1.0)
```

**Expected:**

```text
0.0
1.0
```

The exact real result of both expressions is 1. The first expression loses the increment before subtraction. A final rounding call cannot restore it.

### Example 10 — More accurate summation

```python
import math

values = [1e16, 1.0, -1e16]
print(values[0] + values[1] + values[2])
print(math.fsum(values))
```

**Expected:**

```text
0.0
1.0
```

The list is a supplied collection of measurements; list indexing is preview syntax from File 11. `math.fsum` tracks intermediate partial sums to reduce accumulated rounding error. It does not recover information already lost before values enter the sum and is not exact arbitrary-precision arithmetic. `sum()` has improved float summation in Python 3.12; do not assume it behaves like naive left-to-right addition across versions.

### Example 11 — Arithmetic range limits

```python
import math

print(math.isinf(1e308 * 2.0))
print(1e-300 * 1e-300)
print(0.0 == -0.0)
print(math.copysign(1.0, -0.0))
```

**Expected:**

```text
True
0.0
True
-1.0
```

Overflow may yield infinity or raise an exception depending on the operation. Underflow can yield subnormal values or zero; gradual underflow reduces precision near zero. Signed zeros compare equal but retain a sign useful in some numerical functions. Do not assume every nonzero mathematical result remains nonzero after computation.

## 5. Rounding and presentation

`round(number, ndigits)` selects a rounded numeric result, whereas formatting selects a string. For built-in numeric types, exact halfway cases choose the even multiple of the rounding unit. Negative `ndigits` round to tens, hundreds and so on. A float with omitted `ndigits` is rounded to an integer; a float with integer `ndigits` returns a float. Rounding does not mutate the original object.

### Example 12 — Halfway cases and return types

```python
print(round(2.5), round(3.5), round(-2.5), round(-3.5))
print(round(125, -1), round(135, -1))
print(type(round(3.25)).__name__)
print(type(round(3.25, 1)).__name__)
```

**Expected:**

```text
2 4 -2 -4
120 140
int
float
```

Here, `__name__` displays a type's name; class internals are not needed for this lesson.

### Example 13 — Apparent decimal halfway value

```python
value = 2.675
print(format(value, '.20f'))
print(round(value, 2))
print(f'{value:.2f}')
```

**Expected:**

```text
2.67499999999999982236
2.67
2.67
```

The stored float lies below the exact decimal midpoint 2.675. Therefore rounding to two decimal places is not a tie for the value actually stored. A decimal-specific rounding contract requires a decimal representation and explicit rounding policy; File 08 covers that.

### Example 14 — Round, format, and preserve raw value

```python
raw = 1.23456
rounded = round(raw, 2)
label = f'{raw:.2f}'
print(raw)
print(rounded, type(rounded).__name__)
print(label, type(label).__name__)
print(1.0 + raw)
```

**Expected:**

```text
1.23456
1.23 float
1.23 str
2.23456
```

Keep raw computational data separate from formatted reports. A rounded float is itself a binary approximation to its target decimal in general. Never use a formatted string as the numeric comparison operand.

### Example 15 — Repeated rounding can change a result

```python
print(round(round(1.249, 2), 1))
print(round(1.249, 1))
```

**Expected:**

```text
1.2
1.2
```

This particular pair happens to agree. Predict and compare the next pair, where rounding first to two places produces a midpoint that was not the original value.

### Example 16 — Double rounding counterexample

```python
print(round(round(1.251, 2), 1))
print(round(1.251, 1))
```

**Expected:**

```text
1.2
1.3
```

`1.251` rounds to `1.25` at two places, which is exactly representable and ties at one decimal place. Round once at the defined boundary unless a domain rule explicitly requires multiple steps. Rounding to a given precision for reporting is different from rounding each intermediate computation.

### 5.1 Choosing the direction of rounding

| Operation | Purpose | Result for -2.7 |
|---|---|---:|
| `int(x)` | Truncate toward zero | -2 |
| `math.floor(x)` | Greatest integer not above x | -3 |
| `math.ceil(x)` | Smallest integer not below x | -2 |
| `round(x)` | Nearest integer with ties to even | -3 |

These operations have different contracts. If a capacity requirement is 2.1 batches, rounding down may be wrong; if it is an exact count, avoid floating-point arithmetic in the first place. Do not rely on a representation change to fix a formula.

## 6. Designing numerical comparisons

Absolute error is the magnitude of the difference between observed and reference values:

`absolute_error = abs(actual - reference)`

It has the same units as the input (milliseconds, degrees, etc.). Relative error against a nonzero reference is:

`relative_error = absolute_error / abs(reference)`

It is dimensionless; multiplying by 100 gives a percent of the reference magnitude. At reference zero this ratio is undefined. Do not confuse this reference-based error metric with the symmetric comparison used by `math.isclose`.

### Example 17 — Absolute and relative error

```python
reference_ms = 100.0
actual_ms = 102.0
absolute_error_ms = abs(actual_ms - reference_ms)
relative_error = absolute_error_ms / abs(reference_ms)
print(absolute_error_ms)
print(f'{relative_error:.2%}')
```

**Expected:**

```text
2.0
2.00%
```

The same absolute error means very different things for a 0.01 ms baseline and a 10,000 ms baseline. Use the error budget of your application, not a magic number copied from another project.

### 6.1 `math.isclose()` signature and semantics

```text
math.isclose(a, b, *, rel_tol=1e-9, abs_tol=0.0)
```

The `*` indicates that tolerance parameters are passed by keyword. For finite real values within ordinary computational ranges, its documented test is:

```text
error = abs(a - b)
relative_allowance = rel_tol * max(abs(a), abs(b))
allowed_error = max(relative_allowance, abs_tol)
close = error <= allowed_error
```

Use a finite relative tolerance in `[0, 1)` and a finite nonnegative absolute tolerance. These are our input-contract restrictions; do not assume the library rejects every out-of-policy argument. Default `rel_tol=1e-9` is a library default, not a domain requirement. `rel_tol=0.01` means one percent of the larger magnitude. `abs_tol=0.01` means 0.01 units. The rule chooses the **larger** allowance, not the sum, not the smaller, and not both conditions simultaneously. Equal same-sign infinities and NaN require separate special-case handling, not application of this finite formula.

### Example 18 — Correct approximate comparison

```python
import math

actual = 0.1 + 0.2
print(actual == 0.3)
print(math.isclose(actual, 0.3, rel_tol=1e-9, abs_tol=0.0))
print(math.isclose(actual, 0.3, rel_tol=0.0, abs_tol=0.0))
```

**Expected:**

```text
False
True
False
```

### 6.2 Trace a scale-dependent tolerance

Suppose two valid measurements are 1000.0 and 1004.0 ms, with `rel_tol=0.005` (0.5%) and `abs_tol=0.25` ms.

| Step | Result |
|---|---:|
| Absolute difference | 4 ms |
| Larger magnitude | 1004 ms |
| Relative allowance | 5.02 ms |
| Absolute allowance | 0.25 ms |
| Allowed error (maximum) | 5.02 ms |
| Comparison | True |

### Example 19 — Compare at different scales

```python
import math

print(math.isclose(1000.0, 1004.0, rel_tol=0.005, abs_tol=0.25))
print(math.isclose(10.0, 14.0, rel_tol=0.005, abs_tol=0.25))
print(math.isclose(10.0, 10.25, rel_tol=0.0, abs_tol=0.25))
```

**Expected:**

```text
True
False
True
```

The last test is exactly on the inclusive boundary using representable binary fractions. For decimal boundaries that cannot be represented exactly, the binary approximation may shift the observed decision. If a business rule requires exact decimal thresholds, choose an appropriate representation instead of arbitrarily widening its boundary.

### 6.3 Near zero

Comparing nonzero `x` with 0 using relative tolerance alone asks whether `abs(x) <= rel_tol * abs(x)`. With `rel_tol < 1`, that cannot hold in exact arithmetic. At extreme subnormal scales, rounding of the allowance can affect the inequality; use a positive absolute tolerance selected for the application's resolution, not a claim that every representable nonzero value must fail in every possible floating-point environment.

### Example 20 — Near-zero residuals

```python
import math

print(math.isclose(1e-10, 0.0))
print(math.isclose(1e-10, 0.0, rel_tol=0.0, abs_tol=1e-9))
print(math.isclose(1e-8, 0.0, rel_tol=0.0, abs_tol=1e-9))
```

**Expected:**

```text
False
True
False
```

If a residual must be within a fixed absolute limit, set relative tolerance to zero; if both an absolute and relative cap must hold, implement both conditions explicitly with a defined zero policy. The `max` rule is not an AND gate.

### Example 21 — Symmetric does not mean transitive

```python
import math

print(math.isclose(0.0, 0.5, rel_tol=0.0, abs_tol=0.5))
print(math.isclose(0.5, 0.0, rel_tol=0.0, abs_tol=0.5))
print(math.isclose(0.5, 1.0, rel_tol=0.0, abs_tol=0.5))
print(math.isclose(0.0, 1.0, rel_tol=0.0, abs_tol=0.5))
```

**Expected:**

```text
True
True
True
False
```

Closeness is symmetric, but need not be transitive. Do not use it as a general replacement for exact identity, hash keys, deduplication, equivalence classes or ordering. Define an explicit grouping policy if grouping is needed later.

### Example 22 — A negative tolerance is invalid

```python
import math

print(math.isclose(1.0, 1.0, abs_tol=-0.1))
```

**Expected exception:** `ValueError` (intentional failure; no ordinary stdout).

### 6.4 Select tolerances before execution

| Scenario | Candidate policy | Why |
|---|---|---|
| Sensor with resolution 0.25 units | Fixed absolute error bound, calibrated separately | Error budget expressed in units |
| Compare two numerical implementations across scales | Relative allowance plus justified absolute floor | Scale varies and near-zero values occur |
| Exact count or unique identifier | Exact integer equality | Approximate matching would merge distinct values |
| Maximum latency SLO | One-sided `actual <= limit` on validated measurements | Being close to a maximum is not the objective |
| Minimum required accuracy | One-sided `actual >= minimum`, with explicit measurement policy | Higher accuracy should not fail for being too far above the minimum |

These are candidate policies, not universal engineering standards. Derive thresholds from sensor resolution, algorithm error analysis, validated reference computation or a documented product requirement. Never choose a tolerance by looking at a failed test and increasing it until it passes. Record unit, permitted domain, reference, tolerance, comparison direction and non-finite policy. Convert units consistently, including absolute tolerance. For example, 0.25 ms is 0.00025 s; a relative fraction remains unchanged.

### Example 23 — Approximate agreement versus an acceptance threshold

```python
import math

actual_ms = 101.0
limit_ms = 100.0
print(math.isclose(actual_ms, limit_ms, rel_tol=0.02, abs_tol=0.0))
print(actual_ms <= limit_ms)
```

**Expected:**

```text
True
False
```

Agreement testing and threshold enforcement have different meanings. Do not let an approximate equality check silently relax a safety or service requirement.

## 7. Special values and validation policy

### Example 24 — NaN, infinity and finiteness

```python
import math

nan = float('nan')
inf = float('inf')
print(nan == nan)
print(math.isclose(nan, nan))
print(math.isclose(inf, inf))
print(math.isclose(inf, -inf))
print(math.isfinite(nan), math.isfinite(inf), math.isfinite(0.0))
print(math.isnan(nan), math.isinf(inf))
```

**Expected:**

```text
False
False
True
False
False False True
True True
```

A successful conversion from text with `float()` does not prove the value is a valid measurement. `NaN` can also defeat ordinary ordered comparisons: both `nan < 0` and `nan > 1` are false. A check that rejects only those two expressions can therefore admit NaN. For ordinary finite ML metrics, explicitly reject non-finite inputs before calculations or comparison. In domains where infinities or NaNs are legitimate, document separate semantics rather than assuming the default closeness behavior equals domain approval.

### Example 25 — Finite-domain contract

```python
import math

score = float('nan')
print(score < 0.0 or score > 1.0)
print(math.isfinite(score) and 0.0 <= score <= 1.0)
```

**Expected:**

```text
False
False
```

The first predicate asks whether the score is out of range, and fails to detect NaN. The second asks positively whether the score is finite and in range. For real application inputs, enforce a type policy too: `bool` is not a valid probability or numerical measurement just because it is numerically convertible. Reject missing values explicitly; do not substitute zero for unknown values. A finite input can still produce a non-finite output (Example 11), so check output domains too.

### Example 26 — Avoid converting exact large counts into approximate comparisons

```python
import math

count_a = 2**53
count_b = count_a + 1
print(count_a == count_b)
print(math.isclose(count_a, count_b, rel_tol=0.0, abs_tol=0.0))
```

**Expected:**

```text
False
True
```

On the baseline platform `math.isclose` converts arguments to floats. It is not a general exact comparison function for arbitrary integers, decimal or rational types. Use exact comparisons for exact data.

## 8. Guided practical lab — Numerical evaluation report

### 8.1 Problem and contract

An ML engineer is comparing two deterministic scalar residual calculations from a synthetic local test. Both residuals are expressed in milliseconds. They may be negative, zero, or positive. The lab checks agreement, not the accuracy of a trained model or a statistical confidence interval. The reference is a declared teaching oracle, not an observed production result.

For this lab only, accept finite float values between -10000.0 and 10000.0 ms inclusive; reject all other inputs. Use a symmetric comparison with relative tolerance 0.001 (0.1%) and absolute tolerance 0.002 ms. These limits are synthetic teaching assumptions. The relative allowance is at most 10 ms on this domain, and absolute differences cannot exceed 20000 ms, avoiding overflow in the report. A rejected input must not emit a numerical acceptance result. Display the raw difference and effective allowance to six decimal places, while comparing the unrounded values.

### 8.2 Design before code

```text
INPUT: expected_ms, actual_ms (trusted local float literals)
VALIDATE: exact float type, finite, in permitted range
    invalid -> report INVALID; no closeness result
PROCESS: difference = absolute difference
         allowance = maximum of relative and absolute allowances
         agreement = math.isclose with both named tolerances
OUTPUT: formatted difference, allowance, agreement
```

The `if/else` syntax is a small preview of Module 03. A conditional runs one branch according to a Boolean predicate. Indentation marks the selected block. You only need to read and modify the supplied template here; full branching design is taught later.

### Example 27 — Guided reference implementation

```python
import math

expected_ms = 100.0
actual_ms = 100.0625
rel_tol = 0.001
abs_tol_ms = 0.002

valid = (
    type(expected_ms) is float
    and type(actual_ms) is float
    and math.isfinite(expected_ms)
    and math.isfinite(actual_ms)
    and -10000.0 <= expected_ms <= 10000.0
    and -10000.0 <= actual_ms <= 10000.0
)

if valid:
    error_ms = abs(actual_ms - expected_ms)
    allowance_ms = max(rel_tol * max(abs(actual_ms), abs(expected_ms)), abs_tol_ms)
    agrees = math.isclose(actual_ms, expected_ms, rel_tol=rel_tol, abs_tol=abs_tol_ms)
    print(f'Error: {error_ms:.6f} ms')
    print(f'Allowance: {allowance_ms:.6f} ms')
    print(f'Agreement: {agrees}')
else:
    print('INVALID')
```

**Expected:**

```text
Error: 0.062500 ms
Allowance: 0.100062 ms
Agreement: True
```

The effective mathematical relative allowance is 0.1000625 ms; the stored float lies slightly below this decimal midpoint, so the six-place display rounds to 0.100062. Do not compare the printed allowance. `max` is a supplied built-in; keyword arguments and functions are covered later. The two tolerance constants are fixed and trusted in this lab, not configurable user inputs. A general API would need explicit validation of them as well. This script is a local teaching example, not a production ML release gate.

### 8.3 Guided test matrix

Replace only the two float literals in Example 27. Predict before running, including invalid cases. Do not modify the tolerance or the validation logic to force agreement. All values in the table are Python expressions.

| Case | Expected value | Actual value | Expected decision |
|---|---|---|---|
| G1 normal | `100.0` | `100.0625` | True |
| G2 mismatch | `100.0` | `100.5` | False |
| G3 near zero | `0.0` | `0.001` | True |
| G4 near-zero mismatch | `0.0` | `0.004` | False |
| G5 signed residual | `-10.0` | `-10.005` | True |
| G6 inclusive absolute boundary | `0.0` | `0.002` | True |
| G7 next representable value outside boundary | `0.0` | `math.nextafter(0.002, math.inf)` | False |
| G8 non-finite reference | `float('nan')` | `0.0` | INVALID |
| G9 non-finite observed | `float('inf')` | `float('inf')` | INVALID |
| G10 Boolean | `0.0` | `True` | INVALID |
| G11 out of range | `0.0` | `10001.0` | INVALID |
| G12 integer instead of exact float | `0.0` | `0` | INVALID |
| G13 missing | `None` | `0.0` | INVALID |
| G14 range endpoint | `10000.0` | `10000.0` | True |

G6 and G7 differ by one representable step. Both can display the same six-place error; their decisions differ. Verify this instead of reasoning from the printed value. Test G8–G13 for **only** `INVALID` in stdout. These checks prove only the specified scalar lab behavior.

### 8.4 Independent guided variation

Change the unit to seconds while preserving the same physical error policy. Convert inputs, range and absolute tolerance; keep relative tolerance unchanged. First calculate the expected values on paper. Use enough display digits to show small residuals. Check G1, G2, G3, G4 and G8 in the new unit; explain why tests near exact binary boundaries deserve separate scrutiny after conversion. Do not promise bitwise equality across unit conversions. Record results and any discrepancies.

## 9. Independent coding exercises (no AI first)

Do not read a generated solution before attempting these. Use a fresh local script per exercise. You may reuse the supplied comparison APIs and the simple branch pattern in Section 8. Write an input contract and expected answers first; save the actual outputs separately. Exercises use finite synthetic examples and exact float-type validation (as in the guided lab) where stated. The expected results below are public test cases, not a hidden holdout.

### Exercise A — Representation and rounding inspector

Build a report for a finite float between -10.0 and 10.0. Print the two-decimal display, the rounded numeric result, whether the rounded value equals the raw value, and the original raw value after formatting. Use `repr` for the numeric values; do not overwrite the raw input. For invalid input, print only `INVALID`.

| Input | Display | Rounded repr | Raw equals rounded? |
|---|---|---|---|
| `2.675` | `2.67` | `2.67` | False |
| `1.25` | `1.25` | `1.25` | True |
| `-0.125` | `-0.12` | `-0.12` | False |
| `0.0` | `0.00` | `0.0` | True |
| `float('inf')` | INVALID | — | — |
| `True` | INVALID | — | — |

Explain why the raw value is not changed and why `round(2.675, 2)` differs from an exact decimal tie. Add one novel exact-halfway case.

### Exercise B — Calibration check with an absolute budget

A sensor has a fixed acceptance allowance of 0.125 units. Given two finite floats between -100.0 and 100.0, output `ACCEPT` if their absolute difference is at most 0.125, otherwise `REJECT`. Invalid input outputs only `INVALID`. Use `math.isclose` with `rel_tol=0.0`. Explain why a relative tolerance would change the specification.

| Reference | Reading | Expected |
|---:|---:|---|
| 1.0 | 1.125 | ACCEPT |
| 1.0 | 1.25 | REJECT |
| 0.0 | 0.125 | ACCEPT |
| 0.0 | -0.25 | REJECT |
| -5.0 | -5.125 | ACCEPT |
| 100.0 | 99.875 | ACCEPT |
| 100.0 | 100.125 | INVALID |
| `float('nan')` | 0.0 | INVALID |
| 1.0 | `True` | INVALID |

Add a next-representable boundary case using `math.nextafter`. Use a finite input contract before calling the comparison.

### Exercise C — ML metric release rule

A classification accuracy metric is a finite float in `[0.0, 1.0]`. Compare two valid scores with `math.isclose` using `rel_tol=0.0, abs_tol=0.015625` (an exact binary fraction). Separately require the candidate score to be at least 0.75. Output two Boolean values: agreement and minimum satisfied. Output only `INVALID` for an invalid input. These thresholds are synthetic; they do not establish model quality in a real system.

| Reference | Candidate | Agreement | Minimum satisfied |
|---|---|---|---|
| 0.75 | 0.75 | True | True |
| 0.75 | 0.734375 | True | False |
| 0.75 | 0.765625 | True | True |
| 0.75 | 0.875 | False | True |
| 0.75 | 0.5 | False | False |
| 0.75 | 1.01 | INVALID | — |
| `float('nan')` | 0.75 | INVALID | — |
| 0.75 | `None` | INVALID | — |

Explain why approximate agreement cannot replace a minimum requirement. Add a case where a displayed rounded score equals the threshold even though the raw score is below it. A real release decision needs additional checks for the data, baseline, sampling uncertainty, subgroup performance and operational constraints; they are outside this lesson.

## 10. Systematic debugging and common mistakes

| Symptom | Likely issue | Diagnostic or correction |
|---|---|---|
| `0.1 + 0.2 == 0.3` fails | Binary approximations | Inspect the exact ratio; use an appropriate comparison contract |
| All near-zero cases fail | Relative-only tolerance | Establish an absolute floor in the correct unit |
| Every large value passes | Excessively permissive relative tolerance | Derive a budget; test deliberately large errors |
| NaN slips through range validation | Negative-only ordered comparison | Validate type and finiteness before range |
| Different exact IDs compare close | Conversion to float loses precision | Keep integer identifiers and exact equality |
| Printed values look equal but gate differs | Display rounded away a difference | Print more digits and compare raw values |
| Correct decimal tie rounds unexpectedly | Stored binary value is not the intended decimal | Inspect representation; select Decimal when required (next lesson) |
| Reordered computation produces a different answer | Rounding and cancellation | Trace intermediate magnitudes; choose a numerically stable formulation |
| `isclose` returns True for two infinities | Library semantics differ from domain | Reject non-finite inputs or define explicit policy |

Debug in this order:

1. Reproduce using a minimal input and record interpreter/platform.
2. Identify the required mathematical result and units independently.
3. Check input types, finite domain, missing-value policy and conversions.
4. Inspect raw values with `repr`, `as_integer_ratio()` or `hex()` (finite values only for ratios).
5. Trace each operation and check output validity; identify possible cancellation or range problems.
6. Compare actual and independently expected values under a predeclared tolerance, not a changed oracle.
7. Test exact boundaries, adjacent representable values, near-zero, opposite sign, high magnitude and non-finite inputs where relevant.
8. Save observed failures before correction; change only the defective operation or contract, then rerun tests.

Avoid deliberately huge integer-to-float conversions, unbounded calculations, arbitrary input evaluation, and logging real customer or model data. These local scripts use bounded synthetic constants. Do not use `eval()` to inspect float text. If a test fails, retain its evidence rather than deleting or weakening it.

## 11. Engineering applications and boundaries

- **ML engineering:** scalar loss, metric or numerical kernel regression tests need justified tolerances; exact labels, counts and identifiers still use exact comparison. GPU and mixed-precision execution can change numerical error budgets. A scalar Python float comparison does not validate an entire tensor, distributed reduction, or statistical experiment.
- **Data engineering:** preserve exact keys and counts, and explicitly handle missing/non-finite measurements before aggregation. Validate the unit contract and avoid converting large IDs to floats.
- **AI infrastructure:** compare latency and throughput measurements according to the measurement protocol, while enforcing budget and service constraints as separate inequalities. Do not confuse numerical error with sampling noise or system variability.
- **Financial calculations:** amounts often require exact decimal policy or integer minor units. A float tolerance does not authorize a discrepancy in a ledger. File 08 covers the representation trade-offs.

Avoid prematurely introducing NumPy arrays, framework-specific tolerances, mixed precision kernels, Decimal contexts or advanced numerical analysis. Their respective later lessons own those details; this lesson supplies scalar reasoning and verification habits.

## 12. Knowledge check and mastery gate

Answer without running Python first, then verify with a minimal script where relevant:

1. Why does 5/8 terminate in binary but 1/10 not?
2. What do 52 fraction bits and 53 significant bits mean for normal binary64 values?
3. Why can two decimal spellings map to the same float?
4. What is the difference between representation error and arithmetic rounding error?
5. Why does pre-rounding 0.1 and 0.2 not guarantee exact addition?
6. Explain why `round(2.675, 2)` is not an exact halfway case for binary64.
7. Predict `round(-3.5)` and explain the rounding policy.
8. Why can `(1e16 + 1.0) - 1e16` be zero?
9. Define absolute error and reference-relative error; what happens at reference zero?
10. Derive the allowed difference for 1000 and 1004 with `rel_tol=0.005` and `abs_tol=0.25`.
11. Why does `isclose(1e-10, 0.0)` fail with defaults, and how do you choose a meaningful absolute tolerance?
12. What are the NaN/infinity behaviors of `isclose`, and why might a domain reject both?
13. Explain symmetry versus transitivity of approximate equality.
14. Why must an exact count not be compared using float closeness?
15. Why does a model minimum score gate require a separate inequality?

**Self-check anchors (after attempting):** 1: denominator power of two; 2: implicit leading 1 for normals; 3: finite rounding intervals; 4: input conversion versus operation rounding; 5: each value remains approximate; 6: stored value below midpoint; 7: -4; 8: increment lost at large scale; 9: absolute has units, relative is dimensionless and undefined at zero; 10: 5.02; 11: relative-only comparison, domain resolution; 12: NaN never close, same-sign infinities close, finite-domain contract; 13: order of arguments does not matter, chains do not imply endpoints close; 14: conversion may lose precision; 15: agreement and threshold differ.

### 12.1 Evidence to retain

| Evidence | What to record |
|---|---|
| Environment | Python version, OS, platform float metadata |
| Dry run | Predicted results, numerical steps and unit assumptions |
| Execution | Script name, actual stdout, exception class and discrepancies |
| Independent exercises | Your own code, public cases, one new case per exercise, expected vs actual |
| Failure drill | Explain and fix one weak predicate or wrong tolerance without AI |
| Teach-back | Explain representation, rounding and tolerance in your own words |

Proposed lesson mastery gate: answer at least 12 of 15 questions correctly without assistance, independently implement all three exercises and the unit-conversion variation, pass every documented public case plus a new case for each exercise, and explain all safety-critical cases (non-finite rejection, near-zero comparison, exact counts, threshold separation and raw-vs-display decisions). A failure on any of these critical cases requires correction and re-verification regardless of the question score. This is a study target, not formal stage approval.

If using AI after the independent attempt, ask it to critique your reasoning or suggest adversarial test inputs, not to change expected answers. Verify library claims, compare outputs yourself, and reimplement or explain one modified case without AI. Keep AI-generated changes distinguishable from your own work. Do not claim mastery from reading a solution or passing a copied test.

## 13. Summary and handoff

Finite binary representations imply rounding during conversion and arithmetic. Formatting changes text; numeric rounding does not restore lost information. Use exact equality for exact domains and predeclared, scale-appropriate comparisons for approximate domains. Validate inputs and outputs and keep numerical agreement separate from business decisions. Use absolute tolerance near zero and treat NaN/infinity according to the domain contract.

Next scheduled lesson: `08-decimal-fractions-and-choosing-numeric-types.md` — exact rational representations, decimal arithmetic, rounding contexts and choosing a numerical representation for the task. Do not proceed until you can independently explain and test the current lesson's contracts.
