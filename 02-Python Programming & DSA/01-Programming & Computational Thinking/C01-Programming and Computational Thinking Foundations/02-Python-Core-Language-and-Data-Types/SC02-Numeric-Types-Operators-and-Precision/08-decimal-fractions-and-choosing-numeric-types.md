# 08 — Decimal, Fractions and Choosing Numeric Types

**Discipline:** `02-Python Programming & DSA/`  
**Stage:** `01-Programming & Computational Thinking/`  
**Category:** `C01-Programming and Computational Thinking Foundations/`  
**Module:** `02-Python-Core-Language-and-Data-Types/`  
**Subcategory:** `SC02-Numeric-Types-Operators-and-Precision/`  
**Level:** Beginner | **Environment:** Local Python, standard library only

## 1. Objectives and prerequisites

A billing system charges 2.675 currency units per item. A scientific calculation divides a calibrated interval into three equal parts. A model evaluation reports seven correct predictions out of nine. Each involves a number, but each has a different correctness requirement. The engineering question is not simply “which type is most precise?” It is “which representation and arithmetic policy preserve the meaning and invariants of this problem?”

By the end of this lesson you can:

- Explain base-ten decimal and exact rational representations.
- Construct `Decimal` and `Fraction` from appropriate input types without introducing accidental binary approximations.
- Distinguish exact construction, context-limited arithmetic, explicit quantization and display formatting.
- Set a local decimal context; interpret rounding modes, flags and traps.
- Compute rational results and explain denominator normalization and growth.
- Specify a cents-rounding policy and reconcile integer minor-unit amounts exactly.
- Choose among `int`, `float`, `Decimal`, `Fraction`, `complex` and `bool` using units, accuracy, cost and interface requirements.
- Independently verify numeric contracts with normal, boundary and rejection cases.

Review [File 05 — Numeric representations](05-integer-float-complex-bool-and-numeric-representations.md), [File 06 — Operators](06-operators-and-precedence.md), [File 07 — Floating-point precision](07-floating-point-precision-rounding-and-isclose.md), and [File 04 — Console I/O](../SC01-Interpreter-Syntax-Variables-and-Console-IO/04-input-print-and-console-formatting.md). Reuse Module 01's input–process–output reasoning, requirements, hand tracing and test design. Know how to evaluate an expression, assign a value and print a result. Fractions in this lesson require only elementary division and common denominators.

### 1.1 Safe study environment

Use Python 3.12 as the instructional baseline. Check `python --version` (or your configured `python3`/`py` launcher). Save each numbered example in a separate UTF-8 `.py` file in a disposable practice folder. Run each with your Python launcher. No installation, external package, network, account, real financial records or paid compute is needed. Keep examples small; do not try huge exponents, long input strings or unbounded rational computations. Imports load standard-library functionality; `with` temporarily applies a context; `if`, `try` and `raise` in the guarded lab are provided previews of later control-flow and exception-handling lessons.

Every **Expected:** block is a prediction/oracle for your own run, not evidence that you ran it. Negative examples intentionally stop with an exception; run them individually. Binary-float-specific outputs assume a usual binary64 implementation. Predict → trace → execute → compare → explain → independently vary. Record version, inputs, expected and observed results, and unresolved discrepancies.

## 2. Three representations of the same intention

The mathematical value one tenth can be expressed as a decimal digit sequence or a ratio of integers. A usual binary float approximates it, because its binary expansion repeats.

| Representation | Meaning | Example construction |
|---|---|---|
| `float` | Finite binary approximation on typical systems | `0.1` |
| `Decimal` | Decimal coefficient and exponent | `Decimal('0.1')` |
| `Fraction` | Ratio of integers | `Fraction(1, 10)` |
| `int` | Exact whole number | `10` (e.g., hundredths of a unit) |

The type and its unit together define the contract. Integer `10` is not automatically the same amount as decimal `0.1`; it is equal only after you define the scale as one hundredth per integer unit. A numeric type cannot tell whether a value is a price, a duration or a probability.

### Example 01 — Compare the three arithmetic models

```python
from decimal import Decimal
from fractions import Fraction

print(0.1 + 0.2)
print(Decimal('0.1') + Decimal('0.2'))
print(Fraction(1, 3) * 3)
print(1.0 / 3)
```

**Expected:**

```text
0.30000000000000004
0.3
1
0.3333333333333333
```

Trace: decimal tenths add to three tenths; rational thirds multiply to exactly one; a float stores a nearby binary value. This example does not imply all decimal or floating-point operations are exact. For a decimal context with finite precision, a recurring decimal such as one third must round.

## 3. Decimal representation and construction

`Decimal` is an immutable numeric type in the standard library's `decimal` module. For finite values, its mathematical model is:

$$x=(-1)^s\,c\,10^e$$

Here `s` is the sign bit (0 or 1), `c` the nonnegative coefficient and `e` the signed decimal exponent. This is a conceptual model, not a diagram of the physical bytes of a CPython object.

For `-12.340`, sign = 1, coefficient = 12340, exponent = -3. Thus the value is -12.340. Trailing zeros preserve the supplied decimal significance; equality of numeric values does not imply equality of their representation. Scientific notation is also possible: `Decimal('1.2E+3')` means 1200.

### Example 02 — Inspect sign, coefficient and exponent

```python
from decimal import Decimal

value = Decimal('-12.340')
parts = value.as_tuple()
print(parts.sign)
print(parts.digits)
print(parts.exponent)
print(Decimal('1.2E+3'))
```

**Expected:**

```text
1
(1, 2, 3, 4, 0)
-3
1.2E+3
```

### Example 03 — Preserve significant places

```python
from decimal import Decimal

print(Decimal('1.20') + Decimal('2.30'))
print(Decimal('1.20') * Decimal('2.0'))
print(Decimal('1.20') == Decimal('1.2'))
print(Decimal('1.20').same_quantum(Decimal('1.2')))
```

**Expected:**

```text
3.50
2.400
True
False
```

`same_quantum()` checks whether these finite values have the same exponent. It is not a numeric equality check. In a fixed-scale contract, test both the numerical result and the required scale. Do not infer measurement uncertainty solely from stored trailing zeros: uncertainty must come from the measurement contract.

### Example 04 — Text, integer and float construction

```python
from decimal import Decimal

print(Decimal('0.1'))
print(Decimal(42))
print(Decimal(0.1))
print(Decimal.from_float(0.1) == Decimal(0.1))
print(Decimal(str(0.1)))
```

**Expected (binary64):**

```text
0.1
42
0.1000000000000000055511151231257827021181583404541015625
True
0.1
```

Construction from a float is an exact conversion of the *already stored binary value*, not of the original intended decimal. `Decimal(str(value))` converts the displayed float string and can be useful when a contract explicitly requires that interpretation; it cannot recover lost input digits or guarantee the original user's intention. Preserve the original text at ingestion instead. Do not use `Decimal(float(raw_text))` for exact entered prices.

### Example 05 — Parse original console text

```python
from decimal import Decimal

raw = input('Amount: ')
amount = Decimal(raw)
print(f'Value: {amount}')
```

**Input:** `12.340` followed by Enter.

**Expected:** (stdout when input is piped; a real terminal also echoes typed characters)

```text
Amount: Value: 12.340
```

The input prompt does not terminate with a newline. This is only a parsing demonstration: blank text, malformed values, NaN, infinity, scale and allowed magnitude need domain validation before calculations. Never use `eval()` to parse amounts.

## 4. Context: the arithmetic policy

The context specifies significant-digit precision, rounding, exponent limits, and exceptional-condition handling. The normal fresh default has precision 28 significant digits and nearest-even rounding. It is mutable, so a long-running program must not rely on another component leaving its context untouched. Construction from a valid text or integer can retain more digits than the current precision; ordinary arithmetic results are then subject to context. Some operations have their own specific rules.

A context's precision is not the number of places after the decimal point. A five-digit precision allows 123.45 (five significant digits) or 0.00012345, while `quantize(Decimal('0.01'))` requests two places for a finite ordinary decimal. Precision must be sufficient for the resulting coefficient and intermediate calculations.

### Example 06 — Construction versus arithmetic

```python
from decimal import Decimal, Context, ROUND_HALF_EVEN, localcontext

with localcontext(Context(prec=5, rounding=ROUND_HALF_EVEN)):
    number = Decimal('123.456789')
    print(number)
    print(number + Decimal('0'))
    print(Decimal(1) / Decimal(3))
```

**Expected:**

```text
123.456789
123.46
0.33333
```

### Example 07 — Context isolation

```python
from decimal import Decimal, getcontext, localcontext

before = getcontext().prec
with localcontext(prec=8):
    print(Decimal(2) / Decimal(7))
    print(getcontext().prec)
print(getcontext().prec == before)
```

**Expected:**

```text
0.28571429
8
True
```

`with localcontext(...)` enters a temporary context and restores the previous one when leaving, including on exceptions. Without this isolation, changing `getcontext().prec` may affect unrelated arithmetic in the same execution context. Do not depend on context sharing across threads or tasks. Explicitly establish policy at computation boundaries. Later concurrency modules cover context propagation.

### Example 08 — Context rounding at construction, when requested

```python
from decimal import Decimal, Context, ROUND_DOWN

policy = Context(prec=4, rounding=ROUND_DOWN)
print(Decimal('3.14159'))
print(policy.create_decimal('3.14159'))
```

**Expected:**

```text
3.14159
3.141
```

`Context.create_decimal()` deliberately applies context on conversion. Use it only when ingest-time rounding is part of the data contract.

### 4.1 Why decimal arithmetic can be inexact

One third needs infinitely many decimal digits. A finite context rounds it. Repeated operations may then magnify or preserve the error. Increasing precision can help, but it cannot make every non-terminating result exact.

### Example 09 — Recurring division and reconstruction

```python
from decimal import Decimal, Context, ROUND_HALF_EVEN, localcontext

with localcontext(Context(prec=6, rounding=ROUND_HALF_EVEN)):
    third = Decimal(1) / Decimal(3)
    print(third)
    print(third * 3)
    print(third * 3 == Decimal(1))
```

**Expected:**

```text
0.333333
0.999999
False
```

For a reduced rational `p/q`, a finite decimal expansion exists exactly when the positive denominator has no prime factors other than 2 and 5. Reason: a finite decimal is an integer divided by a power of ten, and ten factors into 2 and 5. `1/8` terminates as 0.125, `1/40` as 0.025, but `1/3` does not. A terminating expansion can still exceed the arithmetic context's precision or exponent limits.

## 5. Rounding policy and quantization

For a fixed-scale amount, write down the quantum (e.g., 0.01 currency units), tie-breaking rule, point in the calculation where rounding is applied, treatment of negatives and allowed input ranges. “Round to two decimals” alone is not enough. The following modes operate on decimal values; ties refer to values exactly halfway between possible results.

| Mode | Rule | +2.5 to integer | -2.5 to integer |
|---|---|---:|---:|
| `ROUND_HALF_EVEN` | Nearest, ties to even | 2 | -2 |
| `ROUND_HALF_UP` | Nearest, ties away from zero | 3 | -3 |
| `ROUND_HALF_DOWN` | Nearest, ties toward zero | 2 | -2 |
| `ROUND_DOWN` | Toward zero | 2 | -2 |
| `ROUND_UP` | Away from zero | 3 | -3 |
| `ROUND_CEILING` | Toward positive infinity | 3 | -2 |
| `ROUND_FLOOR` | Toward negative infinity | 2 | -3 |

`ROUND_05UP` is a specialist rule: after considering truncation toward zero, round away from zero if the last retained digit would be 0 or 5; otherwise round toward zero. Do not use it as a generic accounting default.

### Example 10 — Exact decimal tie policies

```python
from decimal import Decimal, ROUND_HALF_EVEN, ROUND_HALF_UP

cent = Decimal('0.01')
value = Decimal('2.665')
print(value.quantize(cent, rounding=ROUND_HALF_EVEN))
print(value.quantize(cent, rounding=ROUND_HALF_UP))
print(Decimal('-2.665').quantize(cent, rounding=ROUND_HALF_UP))
print(Decimal('2.675').quantize(cent, rounding=ROUND_HALF_UP))
```

**Expected:**

```text
2.66
2.67
-2.67
2.68
```

### Example 11 — Directed rounding for negative values

```python
from decimal import Decimal, ROUND_DOWN, ROUND_UP, ROUND_CEILING, ROUND_FLOOR

value = Decimal('-2.31')
unit = Decimal('1')
print(value.quantize(unit, rounding=ROUND_DOWN))
print(value.quantize(unit, rounding=ROUND_UP))
print(value.quantize(unit, rounding=ROUND_CEILING))
print(value.quantize(unit, rounding=ROUND_FLOOR))
```

**Expected:**

```text
-2
-3
-2
-3
```

### Example 12 — Quantize versus formatting

```python
from decimal import Decimal, ROUND_HALF_UP

value = Decimal('1.234')
rounded = value.quantize(Decimal('0.01'), rounding=ROUND_HALF_UP)
shown = f'{value:.2f}'
print(value)
print(rounded, type(rounded).__name__)
print(shown, type(shown).__name__)
print(value == rounded)
```

**Expected:**

```text
1.234
1.23 Decimal
1.23 str
False
```

Formatting is presentation. Quantization returns a new numeric value with a requested exponent (if successful). `quantize(Decimal('0.05'))` requests exponent -2, not rounding to a multiple of five cents. If a business rule requires increments of 0.05, it needs a separate nearest-multiple algorithm and explicit tie policy; do not confuse decimal places with step size.

### Example 13 — Rounding location changes totals

```python
from decimal import Decimal, ROUND_HALF_UP

cent = Decimal('0.01')
line = Decimal('0.005')
per_line = line.quantize(cent, rounding=ROUND_HALF_UP) * 3
on_total = (line * 3).quantize(cent, rounding=ROUND_HALF_UP)
print(per_line)
print(on_total)
print(per_line - on_total)
```

**Expected:**

```text
0.03
0.02
0.01
```

Three half-cent lines are not the same as a single 1.5-cent total when the contract rounds at different points. This is not a floating-point bug. The two algorithms implement different rules. A policy must specify which applies and how any residual is allocated. No rounding rule in this lesson is asserted to be a legal requirement for any currency or jurisdiction.

### Example 14 — Insufficient precision for quantization

```python
from decimal import Decimal, Context, InvalidOperation, localcontext

with localcontext(Context(prec=4, traps=[InvalidOperation])):
    print(Decimal('1234.56').quantize(Decimal('0.01')))
```

**Expected exception:** `InvalidOperation` (no stdout before failure).

The result would require six coefficient digits, but the context allows only four. The output is not a silently truncated fixed-point number. `quantize()` can signal an invalid operation; select precision from bounded operands and intermediate growth.

## 6. Signals, flags, traps and validation

A signal indicates a condition in decimal arithmetic. A flag records occurrence, while a trap determines whether that condition raises an exception. Flags remain set until cleared; a later exact operation does not reset a previous inexact flag. Context settings matter to failure behavior. Typical signals include `Inexact`, `Rounded`, `DivisionByZero`, `InvalidOperation`, `Overflow`, `Underflow`, `Subnormal`, `Clamped` and `FloatOperation`. `Rounded` may occur even when only zeros were discarded; `Inexact` implies discarded nonzero information. Do not turn traps off merely to make a test pass.

### Example 15 — Inspect sticky flags

```python
from decimal import Decimal, Context, Inexact, Rounded, localcontext

with localcontext(Context(prec=4)) as ctx:
    ctx.clear_flags()
    print(Decimal(1) / Decimal(3))
    print(ctx.flags[Inexact], ctx.flags[Rounded])
    result = Decimal(1) + Decimal(1)
    print(result, ctx.flags[Inexact])
    ctx.clear_flags()
    print(ctx.flags[Inexact], ctx.flags[Rounded])
```

**Expected:**

```text
0.3333
True True
2 True
False False
```

### Example 16 — Reject unintended loss of fractional value

```python
from decimal import Decimal, Context, Inexact, localcontext

with localcontext(Context(prec=12, traps=[Inexact])):
    print(Decimal('1.230').quantize(Decimal('0.01')))
    print(Decimal('1.231').quantize(Decimal('0.01')))
```

**Expected exception:** `Inexact` after stdout:

```text
1.23
```

This enforces that the numerical amount is exactly expressible in cents. It does not enforce “at most two characters after the decimal point”; `1.230` is accepted. A textual-scale rule requires a separate representation check. In a real application retain traps for invalid operations and overflow as appropriate; the explicitly limited trap list here isolates one learning mechanism.

### Example 17 — Detect accidental binary-float conversion

```python
from decimal import Decimal, Context, FloatOperation, localcontext

with localcontext(Context(traps=[FloatOperation])):
    print(Decimal('0.1'))
    print(Decimal(0.1))
```

**Expected exception:** `FloatOperation` after stdout:

```text
0.1
```

The trap catches implicit float construction and certain mixed comparisons; explicit `Decimal.from_float()` and equality comparisons are exceptions to that rule. A float trap is not a complete input validation mechanism.

### Example 18 — Special values and safe domain checks

```python
from decimal import Decimal

print(Decimal('NaN').is_finite())
print(Decimal('Infinity').is_finite())
print(Decimal('-0.00').is_finite())
print(Decimal('-0.00').is_signed())
print(Decimal('-0.00') == Decimal('0.00'))
```

**Expected:**

```text
False
False
True
True
True
```

A constructor can succeed for a non-finite value; reject it before ordered comparison or financial computation. A signaling NaN can cause exceptional operations. Finite is a necessary condition for many domains, not sufficient: negative amounts, unexpected units or excessive magnitude may still be invalid. Preserve or canonicalize signed zero according to your contract.

### Example 19 — Mixed arithmetic is not automatically supported

```python
from decimal import Decimal

print(Decimal('1.20') + 1)
print(Decimal('1.20') + 0.1)
```

**Expected exception:** `TypeError` after stdout:

```text
2.20
```

Most mixed arithmetic involving `Decimal` and `float` or `Fraction` is not supported directly. Some comparisons are supported; that does not establish safe arithmetic interoperability. Explicit conversions require a documented policy. Beware another semantic difference: decimal `//` truncates the quotient toward zero, unlike integer `//` which floors it.

### Example 20 — Signed quotient and remainder

```python
from decimal import Decimal

print(-7 // 4, -7 % 4)
print(Decimal(-7) // Decimal(4), Decimal(-7) % Decimal(4))
```

**Expected:**

```text
-2 1
-1 -3
```

Both pairs reconstruct -7 through `q * 4 + r`, but they use different quotient rules. Never migrate a signed remainder algorithm by merely replacing its numeric type.

## 7. Rational arithmetic with Fraction

A `Fraction` represents the exact rational number `p/q`, with integer numerator `p`, nonzero denominator `q`, and a canonical positive denominator. Python reduces the numerator and denominator by their greatest common divisor (GCD). This is the largest positive integer that divides both without remainder.

For 6/8 the GCD is 2; divide both by 2 to get 3/4. For 6/-8, move the minus sign to the numerator to get -3/4. `Fraction(0, n)` for nonzero `n` reduces to 0/1.

### Example 21 — Normalization and exact construction

```python
from fractions import Fraction

value = Fraction(6, -8)
print(value)
print(value.numerator, value.denominator)
print(Fraction('0.125'))
print(Fraction('2 / 3'))
print(Fraction(0, -8))
```

**Expected:**

```text
-3/4
-3 4
1/8
2/3
0
```

Spaces around the slash in the string constructor are supported by Python 3.12 and later. This lesson does not require them for portable input contracts. Fractions can represent any rational with bounded resources, not every real number (e.g., irrational square root of two).

### 7.1 Arithmetic by hand

For denominators `b` and `d` that are not zero:

$$\frac{a}{b}+\frac{c}{d}=\frac{ad+bc}{bd}$$
$$\frac{a}{b}-\frac{c}{d}=\frac{ad-bc}{bd}$$
$$\frac{a}{b}\times\frac{c}{d}=\frac{ac}{bd}$$
$$\frac{a}{b}\div\frac{c}{d}=\frac{ad}{bc},\quad c\ne0$$

For 1/3 + 1/6: (1×6 + 1×3)/(3×6) = 9/18 = 1/2. An implementation may cancel common factors before multiplication to avoid unnecessary growth; the equations explain the result, not a promise of a particular internal algorithm.

### Example 22 — Exact arithmetic

```python
from fractions import Fraction

one_third = Fraction(1, 3)
one_sixth = Fraction(1, 6)
print(one_third + one_sixth)
print(one_third - one_sixth)
print(one_third * one_sixth)
print(one_third / one_sixth)
print(one_third * 3)
```

**Expected:**

```text
1/2
1/6
1/18
2
1
```

### Example 23 — Denominator zero is invalid

```python
from fractions import Fraction

print(Fraction(3, 0))
```

**Expected exception:** `ZeroDivisionError` (no stdout).

Zero observations in a ratio like correct/total must be handled as a separate business state; neither zero accuracy nor an arbitrary denominator is automatically correct.

### Example 24 — Convert from float and Decimal

```python
from decimal import Decimal
from fractions import Fraction

print(Fraction(0.1))
print(Fraction('0.1'))
print(Fraction(Decimal('0.1')))
print(float(Fraction(1, 3)))
print(type(Fraction(1, 3) + 0.5).__name__)
```

**Expected (binary64):**

```text
3602879701896397/36028797018963968
1/10
1/10
0.3333333333333333
float
```

Exact rational conversion from a float preserves the machine value, not the intended fraction. Fraction plus float produces a float here, reintroducing approximate arithmetic. Converting an exact rational to a decimal requires division of its integer components under an explicit context; `Decimal(Fraction(...))` is not a supported direct conversion in Python 3.12.

### Example 25 — Controlled rational-to-decimal conversion

```python
from decimal import Decimal, Context, ROUND_HALF_EVEN, localcontext
from fractions import Fraction

value = Fraction(2, 7)
with localcontext(Context(prec=10, rounding=ROUND_HALF_EVEN)):
    approximate = Decimal(value.numerator) / Decimal(value.denominator)
    print(approximate)
print(value)
```

**Expected:**

```text
0.2857142857
2/7
```

The original rational remains exact. The derived decimal is an approximation. Keep the original value when the audit trail or later recalculation requires exactness.

### Example 26 — Rational approximation with a denominator bound

```python
from fractions import Fraction

stored = Fraction(0.3333333333333333)
print(stored == Fraction(1, 3))
print(stored.limit_denominator(100))
print(Fraction('3.141592653589793').limit_denominator(1000))
```

**Expected (binary64):**

```text
False
1/3
355/113
```

`limit_denominator()` chooses a nearby fraction with a bounded denominator. It changes the exact value unless it already meets the relevant bound. It does not recover the true source of noisy data. Choose a denominator cap based on domain knowledge, and verify the error if approximating a measurement.

### Example 27 — Denominator growth and resource implications

```python
from fractions import Fraction

result = Fraction(1, 7) + Fraction(1, 11) + Fraction(1, 13)
print(result)
print(result.denominator)
```

**Expected:**

```text
311/1001
1001
```

The denominators are pairwise coprime. Their product is 1001 and the combined numerator is 143 + 91 + 77 = 311. Repeated rational additions and products can grow large integers, increasing arithmetic and memory cost; GCD normalization also requires work. Do not accept unlimited numerator/denominator size or exponent text from an untrusted source. The precise growth depends on the operands and cancellations.

## 8. Integer minor units and exact reconciliation

For a currency-like domain with two decimal places, one major unit contains 100 minor units. Store a settled amount as an integer count of minor units when the contract fixes that scale. Some currencies, assets and billing systems use different scales; always store or enforce the currency and scale alongside the count. Do not add amounts with different currency codes merely because they use the same integer representation.

### Example 28 — Reconcile integer balances

```python
opening_cents = 1000
credit_cents = 275
debit_cents = 132
closing_cents = opening_cents + credit_cents - debit_cents
print(closing_cents)
print(closing_cents + debit_cents == opening_cents + credit_cents)
```

**Expected:**

```text
1143
True
```

Addition and subtraction are exact, subject to integer resource limits. This representation does not resolve division or rate multiplication: a third of one cent is not a whole minor unit. The contract must describe rounding and residual handling. Python integers can exceed fixed-width database or external API limits; validate those boundaries separately.

### Example 29 — Convert a settled decimal amount to minor units

```python
from decimal import Decimal, Context, Inexact, InvalidOperation, localcontext

with localcontext(Context(prec=16, traps=[Inexact, InvalidOperation])):
    amount = Decimal('12.340')
    settled = amount.quantize(Decimal('0.01'))
    cents = int(settled * 100)
    restored = (Decimal(cents) / 100).quantize(Decimal('0.01'))
    print(cents)
    print(restored)
    print(restored == amount)
```

**Expected:**

```text
1234
12.34
True
```

Here the input is known finite, the magnitude small and the context sufficient. In a general boundary adapter validate these properties first. The quantization rejects any loss of nonzero fractional information; `int()` alone would truncate silently. If settlement requires deliberate rounding rather than rejecting sub-cent amounts, specify the rounding policy explicitly and audit the change.

### Example 30 — Split cents while preserving the total

```python
total_cents = 100
shares = 3
base, residual = divmod(total_cents, shares)
first = base + 1
second = base
third = base
print(base, residual)
print(first, second, third)
print(first + second + third == total_cents)
```

**Expected:**

```text
33 1
34 33 33
True
```

The example is for exactly three shares and a residual of one. The policy gives the first recipient the extra cent. A general solution for nonnegative totals and a positive number of recipients gives the first `residual` recipients one additional unit each and the remainder `base`. A stable recipient order, fairness policy, and separate negative/refund policy are needed in real systems. Later loops make this implementation general.

## 9. Numeric type selection: engineering decisions

Start with the nature of the quantity, not with a favored datatype.

| Problem | Preferred starting type | Why / constraints |
|---|---|---|
| Record count, token count, index | `int` | Exact discrete count; reject Boolean inputs if the count contract excludes them. |
| Settled wallet balance, single fixed scale | Integer minor units | Exact reconciliation; preserve unit/currency, check range; rates require policy. |
| Decimal prices, contractual rates and invoices | `Decimal` | Preserves decimal input and supports specified rounding; choose context and scale. |
| Exact fractional shares, ratios, symbolic rational examples | `Fraction` | Exact rational arithmetic; numerator/denominator sizes may grow. |
| Sensor samples, model weights, approximate scientific calculations | `float` or an appropriate numerical array dtype | Hardware-friendly approximate arithmetic; finite-value checks, tolerance and numerical stability. |
| Complex-valued signals | `complex` or appropriate array dtype | Models real and imaginary components; approximate components for Python complex. |
| Logical status | `bool` | True/False meaning, not a measured quantity. |

These are starting decisions, not universal prescriptions. Decimal does not improve a biased sensor, and exact fractions are not a general replacement for numerical arrays in ML. A production system often uses multiple representations across boundaries: an exact billing ledger, floating-point analytics, and textual API serialization with explicit conversions.

### Example 31 — Exact metric ratio versus presentation

```python
from fractions import Fraction
from decimal import Decimal, Context, ROUND_HALF_EVEN, localcontext

correct = 7
total = 9
accuracy = Fraction(correct, total)
with localcontext(Context(prec=16, rounding=ROUND_HALF_EVEN)):
    percent = Decimal(accuracy.numerator) * 100 / Decimal(accuracy.denominator)
    display = percent.quantize(Decimal('0.01'))
print(accuracy)
print(f'{display}%')
print(accuracy >= Fraction(3, 4))
```

**Expected:**

```text
7/9
77.78%
True
```

The decision compares exact fractions (7×4 = 28 and 9×3 = 27). The display is separately rounded. The example assumes a valid positive total and a correct count within that total; it is not a full evaluation pipeline. Precision 16 is enough for this small display example, not a general guarantee of correctly rounded percentages at arbitrary magnitudes. In classification evaluation, keep counts and denominators to audit the result; a metric ratio is not itself a statistical confidence interval.

### Example 32 — Scientific interval: exact plan, approximate measurement

```python
import math
from fractions import Fraction

step_seconds = Fraction(1, 3)
planned_seconds = step_seconds * 3
measured_seconds = 1.000002
print(planned_seconds)
print(math.isclose(measured_seconds, float(planned_seconds), rel_tol=0, abs_tol=0.000005))
```

**Expected:**

```text
1
True
```

The plan is exact; the measured value is approximate. The illustrative acceptance tolerance is 5 microseconds, and the observed difference is about 2 microseconds. That tolerance is a hypothetical engineering requirement, not a claim about a real instrument. If comparing very large or extremely fine exact rational values, avoid silently converting them to float; use exact comparisons with a rational bound when the contract calls for exactness.

### 9.1 Cost and performance trade-offs

- Typical hardware makes ordinary binary floating-point arithmetic efficient; scientific libraries and accelerators commonly rely on fixed-width floating-point arrays. Python scalar performance and array throughput are different measurements.
- Decimal arithmetic uses variable-size decimal coefficients and context bookkeeping. CPython commonly provides an optimized C implementation, but cost depends on precision, operation, exponent, size, and implementation. It is not safe to assert a universal speed ratio.
- Fraction arithmetic performs integer operations and reduction. Large co-prime denominators can consume considerable memory and time. Bounding denominators with approximation changes correctness and requires a policy.
- Integer minor units simplify exact addition, subtraction and comparison. They still need rounding for fractional-unit results and range checks at storage or language boundaries.

When performance matters, first define a correctness oracle. Then compare equivalent workloads with the same input meaning, output policy, sizes and operation counts. Record version, CPU, repetitions and elapsed time; do not compare a float approximation with an exact rational result and conclude they meet identical requirements. Timing methods and deeper complexity analysis are later topics. No performance measurements are claimed here.

### 9.2 Data boundary and verification checklist

```text
External text / integer / measured binary value
                    |
        validate grammar, type, units,
          magnitude, scale, finiteness
                    |
              parse directly
                    |
      numeric representation + policy
                    |
         calculate, inspect signals,
        quantize only at defined points
                    |
       verify invariants and reconcile
                    |
      serialize with explicit unit/scale
```

Preserve original authorized inputs and a policy/version identifier where auditing requires them. JSON numeric tokens may be parsed as binary floats by downstream systems; agree on decimal strings or integer counts plus scale rather than assuming exact cross-system preservation. Never place secrets, customer transactions or credentials in a practice log. Reject out-of-contract data rather than silently coercing it. Use bounded inputs before expensive calculations, particularly where text may encode huge exponents. Never execute numeric text as code.

## 10. Guided lab — Bounded invoice calculation

**Goal:** turn the cents rounding policy into an executable calculation and independent reconciliation. This is a synthetic single-line invoice, not a real tax, accounting or regulatory specification.

### 10.1 Contract and non-goals

- Price is a controlled text fixture: 1–16 characters, parsed using `Decimal` syntax. After parsing, it must be finite, in [0, 1000], and have exponent between -3 and 0 inclusive. This is a representation rule, not a restriction to plain ASCII currency notation. A live interface would require a separately approved lexical grammar. Reject negative zero to keep amounts canonical.
- Quantity must be an exact built-in integer, 1–1000. Boolean, float, text and negative quantity values are rejected.
- The currency-like unit has 100 minor units per major unit. Rate is exactly 0.075 (7.5%). No real currency or jurisdiction is assumed.
- Use an isolated context of 24 significant digits with `ROUND_HALF_UP` and explicit traps for invalid operations, overflow, division by zero and accidental float operations.
- Multiply price by quantity, then quantize subtotal to cents. Compute the charge from that rounded subtotal, round the charge to cents, add subtotal and charge, then convert total to integer minor units. Do not round the unit price first.
- Reject invalid inputs with `ValueError` before producing a receipt. No external data, file writes, network or real payment action. Full input interfaces and exception recovery belong to later modules.

For the maximum valid price 1000 and quantity 1000, the unrounded subtotal is at most 1,000,000; with up to three decimal places its coefficient uses at most ten digits. The charge product uses at most twelve digits (subtotal scale two, rate scale three). Twenty-four significant digits gives ample room for this bounded workflow. This bound would need recalculating for larger inputs or a changed formula.

### 10.2 Manual trace

| Step | Exact or rounded value |
|---|---|
| Raw price | 2.675 |
| Quantity | 3 |
| Raw subtotal | 8.025 |
| Settled subtotal (half up) | 8.03 |
| Raw charge, 8.03 × 0.075 | 0.60225 |
| Settled charge | 0.60 |
| Total | 8.63 |
| Minor units | 863 |

### Example 33 — Guided reference implementation

```python
from decimal import (
    Decimal, Context, ROUND_HALF_UP, InvalidOperation,
    Overflow, DivisionByZero, FloatOperation, localcontext,
)

raw_price = '2.675'
quantity = 3
cent = Decimal('0.01')
rate = Decimal('0.075')
policy = Context(
    prec=24, rounding=ROUND_HALF_UP,
    traps=[InvalidOperation, Overflow, DivisionByZero, FloatOperation],
)

with localcontext(policy):
    if type(raw_price) is not str or not 1 <= len(raw_price) <= 16:
        raise ValueError('invalid price text')
    try:
        price = Decimal(raw_price)
    except InvalidOperation:
        raise ValueError('invalid decimal price') from None
    if (not price.is_finite() or price.is_signed()
            or not Decimal(0) <= price <= Decimal(1000)
            or not -3 <= price.as_tuple().exponent <= 0):
        raise ValueError('price outside contract')
    if type(quantity) is not int or not 1 <= quantity <= 1000:
        raise ValueError('quantity outside contract')

    subtotal = (price * quantity).quantize(cent)
    charge = (subtotal * rate).quantize(cent)
    total = subtotal + charge
    cents = int(total * 100)
    restored = Decimal(cents) / 100
    print(f'Subtotal: {subtotal:.2f}')
    print(f'Charge: {charge:.2f}')
    print(f'Total: {total:.2f}')
    print(f'Minor units: {cents}')
    print(f'Reconciled: {restored == total and subtotal + charge == total}')
```

**Expected:**

```text
Subtotal: 8.03
Charge: 0.60
Total: 8.63
Minor units: 863
Reconciled: True
```

The guard uses short-circuit evaluation from File 06: when the parsed price is non-finite the remaining ordered comparisons are not evaluated. `price.is_signed()` rejects all negative signs, including negative zero. `type(quantity) is int` excludes `True`. The exact cents conversion is safe after quantization within the established bounds. `Reconciled` confirms internal consistency, not correctness of the chosen policy; an independent oracle is still necessary.

### 10.3 Required lab variations

Change only the two fixture assignments in a copy of the example. Predict the full outcome before running. Amounts below are major units.

| raw_price | quantity | Subtotal | Charge | Total | Minor units |
|---|---:|---:|---:|---:|---:|
| `'0'` | 1 | 0.00 | 0.00 | 0.00 | 0 |
| `'0.005'` | 1 | 0.01 | 0.00 | 0.01 | 1 |
| `'0.20'` | 1 | 0.20 | 0.02 | 0.22 | 22 |
| `'1000'` | 1000 | 1000000.00 | 75000.00 | 1075000.00 | 107500000 |
| `'1.234'` | 2 | 2.47 | 0.19 | 2.66 | 266 |

Each valid case should reconcile. Invalid cases must produce `ValueError` and no receipt: `''`, `'bad'`, `'NaN'`, `'Infinity'`, `'-0.00'`, `'-1'`, `'1000.001'`, `'0.0001'`, `'1E+1'`, 17-character text, float `2.675` as a price, quantity `True`, `0`, `1001`, `1.0`, or `'1'` (use otherwise valid fixtures). `'1E+1'` is rejected by the exponent rule, not because exponential notation is intrinsically invalid. Check that the prior context is restored even after rejection.

### 10.4 Independent variation — change the rounding point

Without copying a completed variant, change the policy to calculate the charge from the unrounded subtotal, while still rounding subtotal and charge separately. Use price `'0.066'` and quantity 1. Compute both receipts by hand. The original policy gives subtotal 0.07, charge 0.01 (0.00525 rounds up), total 0.08. The changed policy gives subtotal 0.07, charge 0.00 (0.00495 rounds down), total 0.07. Explain why both reconcile and why only the specified contract determines which is correct. Do not change the existing test oracle to hide a mismatch; version the changed policy.

## 11. Independent programming exercises (no AI for first attempt)

Write a short contract, hand trace, implement, then test each exercise in its own script. Use fixture values rather than interactive prompts until you are ready to implement validated input. You may reuse API names and concepts, but do not copy the guided script or ask AI to generate a solution. Complete solutions are intentionally withheld. Provided expected values are test oracles, not finished implementations.

### A — Compare two cents-rounding policies

For a finite Decimal text fixture with at most three decimal places and magnitude at most 1000, output half-even and half-up quantizations to exponent -2. Use an explicit local context of at least 16 digits. Reject malformed, non-finite, out-of-bound or more-than-three-place inputs with `ValueError` before output. Allow negative values and normalize zero to positive zero before quantization; if quantization produces signed zero, normalize the result as well. For this exercise require parsed exponent from -3 to 0 and text length 1–16. Explain the difference at a tie and at a non-tie.

| Text | Half-even | Half-up |
|---|---:|---:|
| `'2.665'` | 2.66 | 2.67 |
| `'-2.665'` | -2.66 | -2.67 |
| `'2.675'` | 2.68 | 2.68 |
| `'1.234'` | 1.23 | 1.23 |
| `'-0.001'` | 0.00 | 0.00 |
| `'1000'` | 1000.00 | 1000.00 |

Required negative cases: `'NaN'`, `'Infinity'`, `'bad'`, `'1000.001'`, `'1.0001'`, `''`, `'1E+1'`. Include exact scale checks and an independently chosen tie case. Hint: `.copy_abs()` is useful only when the value is zero; do not accidentally change negative nonzero values.

### B — Exact sample allocation ratio

Use `Fraction` to represent a successful sample count divided by total samples. Both counts must be exact built-in integers. Require `1 <= total <= 1000` and `0 <= successful <= total`. Reject invalid fixtures with `ValueError`. Print the reduced numerator and denominator and whether the ratio is at least 3/4, using exact rational comparison. Do not base the decision on a rounded percentage.

| successful | total | Reduced numerator | Reduced denominator | Pass |
|---:|---:|---:|---:|---|
| 7 | 9 | 7 | 9 | True |
| 3 | 4 | 3 | 4 | True |
| 74 | 100 | 37 | 50 | False |
| 0 | 9 | 0 | 1 | False |
| 8 | 8 | 1 | 1 | True |
| 750 | 1000 | 3 | 4 | True |

Required rejection cases: `(0,0)`, `(10,9)`, `(-1,9)`, `(True,9)`, `(1,True)`, `(1,1001)`, `(1.0,4)`. Add a new case near the threshold. Cross-multiplication by hand provides an independent oracle: `4 * successful >= 3 * total` for admitted inputs.

### C — Exact three-way minor-unit allocation

Given an exact built-in integer total from 0 through 100000 minor units, allocate it to exactly three recipients. Give one extra unit to each of the first `residual` recipients; the recipient order is fixed. Use `divmod()` and simple conditions (or Boolean expressions followed by explicit integer conversion). Reject negative, excessive, Boolean and non-integer totals with `ValueError`. Check conservation, nonnegative allocations and a maximum difference of one minor unit. No live transfer is made.

| Total | Recipient A | Recipient B | Recipient C |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 |
| 1 | 1 | 0 | 0 |
| 2 | 1 | 1 | 0 |
| 3 | 1 | 1 | 1 |
| 100 | 34 | 33 | 33 |
| 101 | 34 | 34 | 33 |
| 100000 | 33334 | 33333 | 33333 |

Required negative cases: `-1`, `100001`, `True`, `1.0`, `'1'`. Show the conservation proof for any admitted total `3q + r` where `0 <= r < 3`. Extend the test cases by one example without AI.

## 12. Debugging and common failure modes

| Symptom | Likely cause | Investigation and correction |
|---|---|---|
| Unexpected long decimal digits | Constructed from a float | Inspect the source type; preserve original decimal text. |
| Decimal division does not reconstruct numerator | Recurring result and finite context | Inspect precision and flags; use rational if exact ratio is needed. |
| `InvalidOperation` in quantize | Too few coefficient digits, non-finite value or invalid exponent | Inspect domain, context and requested exponent; do not disable trap blindly. |
| Decimal and float addition raises `TypeError` | Unsupported mixing | Specify which conversion is intended and test information loss. |
| Exact fractional test fails after float addition | Result converted to float | Preserve rational operands or change the comparison policy explicitly. |
| Different totals despite exact decimals | Rounding stage or tie policy differs | Write a hand-calculated oracle for each policy. |
| Rounded values appear identical but equality fails | Compared text or different numeric scale/value | Inspect original numeric values and representation; test expected contract. |
| Missing ratio appears as zero | Denominator was zero and fallback masked invalid state | Reject invalid denominator or model missing result explicitly. |
| CPU or memory grows with inputs | Large coefficients, exponents or rational denominators | Bound input size and operation count; measure only in a disposable lab. |

Debugging procedure: reproduce with minimal fixtures; write the intended mathematical value and unit; inspect type and exact representation; inspect decimal context and signal flags or rational numerator and denominator; locate the first divergent operation; correct the representation or policy; rerun normal, boundary and negative tests. Do not change rounding, precision or tolerance only because a test failed.

## 13. Mastery assessment and completion evidence

Answer from memory before consulting notes:

1. Why is `Decimal('0.1')` different from `Decimal(0.1)`?
2. Why does `Fraction(1, 3) * 3` equal one but a finite-precision Decimal calculation need not?
3. What does `prec=5` control? How does it differ from quantizing to `0.01`?
4. Predict half-even and half-up rounding for `-2.665` to cents.
5. Why can `Rounded` be set without `Inexact`? Why clear flags before monitoring a new calculation?
6. Explain why a trap is not equivalent to full validation.
7. Why does quantizing with `0.05` not implement five-cent increments?
8. Derive the reduced ratio `1/3 + 1/6` by hand.
9. Explain why a Boolean must not be accepted automatically as a numeric count.
10. Choose a representation for a token count, a contract price, an exact success ratio, a temperature measurement and a settled balance. State the required unit and acceptance condition for each.
11. How can per-line and aggregate rounding differ even with exact decimal inputs?
12. When would converting a `Fraction` to a float be acceptable? What evidence should support that decision?

**Proposed lesson mastery gate:** correctly answer at least 10 of 12 questions, including 1, 2, 3, 7 and 11; complete the guided lab and independent variation with prewritten expected results; complete Exercises A–C including every supplied rejection case and one new case per exercise; independently explain all code and reproduce one exercise without AI. A failed invariant or unexplained numeric conversion blocks completion regardless of the quiz score. This is lesson-level evidence, not a substitute for the module's completion gate.

Record the Python version, OS, script names, numeric contract, hand-calculated oracle, actual results, failure diagnosis, corrections, and whether AI assistance was used. Do not invent outputs or remove tests to make the exercise appear complete. If AI reviews a solution after your attempt, inspect its changes, verify APIs and rerun the original and new tests yourself. Preserve the first independent attempt so skill retention can be assessed.

## 14. Summary and next lesson

`Decimal` models finite base-ten values and controlled decimal arithmetic; `Fraction` models exact rational numbers with integer components; integer minor units support exact discrete reconciliation; ordinary floats are suitable for approximate numerical work with explicit error policies. No type alone guarantees business correctness. Specify input representation, scale, units, arithmetic policy, rounding location, validation, resource bounds and an independent oracle before implementing a calculation.

Next: [File 09 — Strings, indexing, slicing and formatting](../SC03-Strings-and-Text-Operations/09-strings-indexing-slicing-and-formatting.md). The next lesson builds text processing skills used in validation and parsing; this link denotes its planned curriculum path, not proof that it has already been generated. Detailed parsing, functions, error handling, testing frameworks, databases and ML array performance remain in their designated modules.
