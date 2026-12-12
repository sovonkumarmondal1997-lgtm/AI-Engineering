# 04 — Math, Decimal, Fractions and Numerical Utilities

| Curriculum field | Value |
|---|---|
| Discipline | `02-Python Programming & DSA/` |
| Stage | `01-Programming & Computational Thinking/` |
| Category | `C02-Practical Python and Data Processing/` |
| Module | `14-Standard-Library-Toolkit/` |
| Subcategory | `SC01-Time-Numeric-and-Statistical-Utilities/` |
| Scheduled position | Category 34/88 · Module 02/26 |
| Technical baseline | Python 3.13; standard library only |
| Suggested learning effort | 5–8 focused hours including independent work; adjust to mastery |
| Learning status | Not assessed; complete the mastery gate independently |

## 1. Purpose, prerequisites and learning outcomes

A Python program can run successfully and still compute a wrong number. A billing program may lose a cent, an evaluation pipeline may accept an invalid model metric, and a resource allocation service may distribute a total incorrectly. Numerical correctness means choosing a representation, specifying the allowed values and errors, performing the calculation under the correct arithmetic policy, and independently verifying the result.

This lesson expands the numeric foundations of C01 Module 02 into a practical standard-library toolkit. It is not a complete numerical analysis or mathematics course. You will learn to select `math` for approximate real-valued calculations, `Decimal` for explicitly controlled base-10 arithmetic, and `Fraction` for exact rational calculations. You will also use ordinary integers whenever the problem permits them. The lesson feeds the module's file-and-time toolkit, the next lesson on clock selection, the later random/statistics lesson and downstream data processing and AI systems.

**Before starting:** revise Module 02 files 05, 06, 07 and 08 (numeric representation, operators, floating-point accuracy, decimal and rational types), Module 04 functions and return contracts, Module 05 aggregation, Module 06 boundary validation and exceptions, Module 07 JSON/text handling, and the Module 08/09 bridges for imports and basic tests. You do not need calculus, NumPy, pandas or a GPU. The previous time lesson is useful for understanding unit contracts and integer timestamps, but not a mathematical prerequisite for this lesson.

### 1.1 Entry diagnostic (answer without AI)

| Question | Expected prerequisite capability | Remediation if blocked |
|---|---|---|
| What are the types of `7`, `7.0`, `'7'`, `True`? | Distinguish integer, float, text and boolean | Module 02.05, 02.19 |
| What are `7 / 2`, `7 // 2`, `7 % 2`? | Trace division and remainder | Module 02.06 |
| Why is an input string not necessarily a valid numeric value? | Separate conversion from validation | Module 06.01, 06.07 |
| How can a function report invalid input instead of returning a fake zero? | Raise and test a specific exception | Module 06.03–04 |
| How do you test a pure function without interacting with a file? | Input/output test and exception check | Module 04.13–16 and Module 09 |

Self-check: the first answer is `int`, `float`, `str`, `bool`; the second is `3.5`, `3`, `1`. For the other answers, explain the contract, construct one valid and one invalid case, and execute them. If any answer is unclear, stop and revise the named prerequisites before attempting the integrated lab.

### 1.2 Outcomes

By the end you should be able to:

- Explain why binary floating-point arithmetic can approximate ordinary decimal fractions and why exact equality is sometimes the wrong test.
- Apply mathematical constants, roots, powers, logarithms, trigonometry, rounding, integer utilities, finite checks, tolerant comparisons and accurate summation within their domains.
- Construct decimal values from the correct source, distinguish precision from decimal places, choose rounding and context policies, and handle decimal signals.
- Construct, simplify and operate on exact rational values; understand when approximation or an integer representation is preferable.
- Implement and test contracts for money, approximate measurements and exact counts/ratios, including invalid strings, non-finite values and zero denominators.
- Explain trade-offs in correctness, time, memory, interoperability, reproducibility and portability; independently debug numerical code.

### 1.3 Study sequence

Read Sections 2–10 in order. For each executable example, predict the result, type the code into an isolated script, run it, compare the result, and alter one input. Complete the guided lab in Section 11, then independent exercises and the mini-project in Section 12. Finally complete the assessment and mastery gate. Do not skip the failure cases because the successful example looks obvious.

## 2. Safe, reproducible environment

All examples use built-ins and the standard-library modules `math`, `decimal`, `fractions`, `sys`, `json`, `re` and `unittest`. No packages, external APIs, network, credentials or real financial data are needed. Use your existing Python 3.13 environment (a supported patch version). Verify the interpreter with:

```bash
python --version
python -c "import sys; print(sys.executable); print(sys.float_info)"
```

Use `python3` or `py -3.13` if that is how you invoke your installed interpreter. Use the same interpreter for every command. Create a private scratch directory in your own learning workspace, not the canonical curriculum tree. Save examples as separate `.py` files. Avoid names such as `math.py`, `decimal.py`, `fractions.py` or `json.py` because they can shadow standard modules. No administrative permissions or changes to the system are necessary.

All datasets are small and synthetic. For this lesson, use at most 100 records, at most 64 characters per ordinary scalar field (stricter limits in the guided lab), and at most 6 input digits for integer ratio components in learner extensions. Reject unsupported formats before numeric conversion; do not experiment with huge exponents, huge factorials or intentionally enormous rationals. These are pedagogical limits, not general production limits. If a program does not terminate within a few seconds on these fixtures, interrupt it and investigate the smallest reproducer rather than increasing limits. Remove only scratch files you created after preserving your evidence. Do not persistently modify your application's active decimal context or use shell commands on external input.

Outputs labelled **Expected output** are teaching oracles to compare against your execution, not evidence that you have completed the exercise. Record actual output separately. The examples assume an ordinary binary64 Python float environment for exact displayed binary-float details; inspect `sys.float_info` before relying on that assumption.

## 3. Mental model: what does a number mean?

### 3.1 Terms

| Term | Meaning | Example |
|---|---|---|
| Representation | Encoding of a mathematical value in a program | binary `float`, decimal coefficient/exponent, rational pair |
| Accuracy | Closeness to the target or true value | a sensor differs from a calibrated reference by 0.02 |
| Precision | Amount of detail carried by a representation or measurement; context matters | 28 significant decimal digits in a context |
| Scale | Number of decimal places in a fixed-point contract | cents have scale 2 |
| Rounding | Mapping a value to a permitted representation | 1.005 to 1.01 under half-up, scale 2 |
| Quantization | Mapping to a specified exponent/step in the chosen numerical model | `Decimal('1.005').quantize(Decimal('0.01'))` |
| Absolute error | Magnitude of the difference from a reference | 100.02 − 100.00 = 0.02 |
| Relative error | Absolute error divided by magnitude of a nonzero reference | 0.02 / 100 = 0.0002 |
| Invariant | Condition that must remain true | invoice total equals subtotal plus tax |
| Domain | Values for which an operation or business rule is defined | real square root requires nonnegative input |
| Non-finite | NaN or positive/negative infinity | invalid sensor observation in our contract |

Do not confuse measured accuracy with the number of digits printed. A sensor that is accurate only to 0.1°C does not become accurate to one millionth of a degree when printed with six decimal places. Precision of storage is also not the same as precision of a measuring instrument.

### 3.2 Representation selection

| Type | Internal model (conceptual) | Exact for | Important cost or limit | Typical use |
|---|---|---|---|---|
| `int` | signed arbitrary-precision integer | whole numbers, scaled quantities within your unit contract | larger magnitudes require more work and memory; division `/` produces float | counts, bytes, epoch microseconds, cents |
| `float` | finite binary significand and exponent, plus special values | many dyadic fractions, not all decimals | rounding, finite range, limited significant bits | sensor readings, model metrics, geometry |
| `Decimal` | sign, base-10 coefficient and exponent; arithmetic context | finite decimal inputs constructed faithfully; results if within context | rounded arithmetic, context and scale management | billing, accounting, decimal rates |
| `Fraction` | reduced integer numerator / positive denominator | rational values, arithmetic with rationals | numerator/denominator can grow; GCD reduction | exact ratios, allocations, mathematical oracles |
| `complex` | real/imaginary components using floating point | only certain component values | no ordinary ordering; `math` does not accept complex inputs | later scientific work with `cmath` |

The integer `1234` can mean 1234 cents, 1234 bytes, or 1234 seconds. The value alone does not specify the unit. The representation decision must include the unit, permissible range, precision/rounding policy, conversion and external data contract.

```text
External data (text, numbers, units)
            |
            v
Bound length, grammar, type and range
            |
            v
Choose int / float / Decimal / Fraction
            |
            v
Calculate with explicit arithmetic policy
            |
            v
Verify exact or approximate invariant
            |
            v
Serialize with units, scale and error policy
```

## 4. Floating-point arithmetic from first principles

In base 10, the digits of `0.625` represent `6/10 + 2/100 + 5/1000`. In base 2, `0.101` represents `1/2 + 0/4 + 1/8 = 0.625`. A terminating binary fraction has a denominator that is a power of two after simplification. `1/10` contains a factor of five in its denominator, so its binary expansion repeats indefinitely. A finite binary representation must approximate it.

On typical CPython installations, `float` uses IEEE 754 binary64: a sign bit, 11 exponent bits and 52 stored fraction bits; normal finite numbers have 53 significant bits including an implicit leading bit. Subnormal values near zero have reduced significant precision. You need not manipulate those bits here. Conceptually the exponent controls magnitude while the significand controls available detail. Floating-point operations round to representable values, and error can accumulate or cancel.

### 4.1 E01 — Representation and comparison

```python
from decimal import Decimal
from fractions import Fraction

print((0.625).as_integer_ratio())
print((0.1).as_integer_ratio())
print(0.1 + 0.2)
print(0.1 + 0.2 == 0.3)
print(Decimal('0.1') + Decimal('0.2') == Decimal('0.3'))
print(Fraction(1, 3) * 3 == 1)
```

Expected output on binary64:

```text
(5, 8)
(3602879701896397, 36028797018963968)
0.30000000000000004
False
True
True
```

Trace: the literal `0.1` is already approximated when Python creates a float. `as_integer_ratio()` returns the exact ratio of the *stored* finite float; it is not the intended decimal ratio. Addition is another arithmetic step. The shortest round-tripping display is not all stored digits. `Decimal('0.1')` receives text that preserves the intended decimal, while `Fraction(1, 3)` retains the exact rational value.

Practice variation: try `0.125` and `0.2`; reason which has a terminating binary expansion. Not every equality test on floats is wrong: a value deliberately assigned to a sentinel such as `0.0` can have an exact contract. The problem is using exact equality for results of approximate computation without a reason.

### 4.2 E02 — Lost increments, rounding and spacing

```python
import math

x = 2 ** 53
print(float(x) == float(x + 1))
print(math.ulp(float(x)))
print(math.nextafter(float(x), math.inf) - float(x))
print(round(2.5), round(3.5), round(-2.5))
print(round(2.675, 2))
print(f'{2.675:.2f}')
```

Expected output on binary64:

```text
True
2.0
2.0
2 4 -2
2.67
2.67
```

An ULP (unit in the last place) describes spacing associated with a floating value; `nextafter` finds a neighboring representable value in a specified direction. At `2**53`, the next larger float is two units away. Integer conversion through float can therefore destroy a counter or timestamp. The built-in `round` uses ties-to-even for exact halfway cases for built-in numeric types; 2.675 as a binary float is not exactly the intended decimal tie. Formatting a float into text does not improve its stored accuracy. Do not use formatted output as a substitute for numerical validation.

Overflow and underflow are different phenomena: a result may be too large for the representation or too small to retain meaningful detail. Subtracting close large numbers can lose significant information (cancellation). No amount of printing or later conversion to Decimal can reconstruct information already lost. Keep exact quantities exact at ingestion.

## 5. The `math` module — practical real-valued computation

`import math` gives access to mathematical functions and constants; the functions generally return floats unless explicitly documented otherwise. Some accept integers but convert to float, while `isqrt`, `gcd`, `lcm`, `factorial`, `comb` and `perm` are integer-oriented. Python built-ins and `math` are complementary; do not import a whole numerical framework for a scalar operation. The module is not a decimal arithmetic engine and not a complete complex-number toolkit.

### 5.1 Core API reference and mathematical intuition

| API | Inputs, result and purpose | Example / important boundary |
|---|---|---|
| `math.pi`, `math.e`, `math.tau` | float constants approximating π, e, 2π | circumference `2*pi*r` |
| `math.sqrt(x)` | float principal real square root | `sqrt(25) → 5.0`; negative finite input raises `ValueError` |
| `math.isqrt(n)` | exact integer floor of square root, n nonnegative integer | `isqrt(26) → 5`; negative raises `ValueError` |
| `math.cbrt(x)` | approximate real cube root | supports negative arguments, unlike a real square root |
| `math.pow(x,y)` | float power, converts inputs to float | use `**` or built-in `pow` for exact nonnegative integer powers |
| `math.exp(x)` | approximate e raised to x | large finite arguments may raise `OverflowError` |
| `math.log(x, base)` | logarithm (natural when base omitted) | positive x; choose positive base other than 1; invalid domain can raise |
| `math.log2(x)`, `math.log10(x)` | base-2 and base-10 logarithms | use appropriate explicit base |
| `math.expm1(x)`, `math.log1p(x)` | eˣ−1 and ln(1+x) with better accuracy near zero | useful when naive subtraction/addition loses detail |
| `math.sin`, `cos`, `tan` | trig functions take radians | convert degrees with `math.radians` |
| `math.degrees(x)` | radians to degrees | π radians ≈ 180 degrees |
| `math.hypot(*coords)` | Euclidean norm | `hypot(3,4) → 5.0` |
| `math.dist(p,q)` | Euclidean distance for equal-dimensional points | `(0,0)` to `(3,4)` gives 5.0 |
| `math.floor`, `ceil`, `trunc` | rounding toward −∞, +∞, zero | floor(-2.7) = -3; ceil/trunc = -2 |
| `math.fabs(x)` | float absolute value | `abs` better when retaining exact types |
| `math.gcd`, `math.lcm` | greatest common divisor and least common multiple | `gcd(12,18) → 6`; `lcm(12,18) → 36` |
| `math.factorial(n)` | n! for nonnegative integer | 0! = 1; negative raises `ValueError` |
| `math.comb(n,k)` | unordered selections without replacement | `comb(5,2) → 10`; if k > n returns 0 |
| `math.perm(n,k=None)` | ordered selections without replacement | `perm(5,2) → 20`; if k > n returns 0 |
| `math.prod(iterable, start=1)` | product with specified start value | empty iterable returns start |
| `math.fsum(iterable)` | accurate floating sum using intermediate partials | not exact rational or decimal arithmetic |
| `math.isfinite`, `isnan`, `isinf` | classify floating-compatible inputs | use Decimal methods for Decimal values |
| `math.isclose(a,b,*,rel_tol,abs_tol)` | approximate comparison, returns bool | tolerances chosen from domain contract |

These are selected tools, not an exhaustive API catalogue. The number-theory formulas are previews; deeper proofs and combinatorial algorithms belong to the Mathematics and DSA disciplines. Noninteger arguments to integer-only APIs are not supported just because they have integral-looking values (e.g. `factorial(5.0)`). Invalid domain, conversion, overflow and wrong types can raise different exceptions; validate inputs explicitly rather than relying on guessing library errors.

### 5.2 E03 — Roots, powers and geometry

```python
import math

radius = 3
print(f'{2 * math.pi * radius:.3f}')
print(math.sqrt(81), math.isqrt(82))
print(math.hypot(3, 4), math.dist((1, 2), (4, 6)))
print(f'{math.sin(math.radians(30)):.3f}')
print(math.log2(1024), math.log10(1000))
print(2 ** 10, math.pow(2, 10))
```

Expected output:

```text
18.850
9.0 9
5.0 5.0
0.500
10.0 3.0
1024 1024.0
```

Distance calculation: subtract matching coordinates, square the differences, add, take a square root: √(3² + 4²) = 5. `hypot` and `dist` avoid writing this expression manually and are designed for numerical computation. If comparing exact nonnegative integer squares, `isqrt` avoids an unnecessary conversion to float. Use `math.isclose` for general floating output rather than assuming all platforms return identical last bits for transcendental functions.

### 5.3 E04 — Integer tools and rounding directions

```python
import math

print(math.gcd(12, 18), math.lcm(12, 18))
print(math.factorial(5), math.comb(5, 2), math.perm(5, 2))
print(math.prod([2, 3, 4]))
print(math.floor(-2.7), math.ceil(-2.7), math.trunc(-2.7))
print(-7 // 3, -7 % 3)
print(math.fmod(-7, 3), math.remainder(7, 4))
```

Expected output:

```text
6 36
120 10 20
24
-3 -2 -2
-3 2
-1.0 -1.0
```

Why the signs differ: integer floor division rounds down and satisfies `a = (a // b) * b + a % b`. The integer `%` result has the divisor's sign when nonzero. `fmod` uses a quotient truncated toward zero; the result follows the dividend's sign. IEEE-style `remainder` chooses the nearest integer quotient (ties to even), so `7 − 2*4 = -1`. These operations are not interchangeable. For grouping 5 elements into unordered pairs, 5×4/2 = 10; with order there are 20. Do not compute factorials for enormous untrusted values merely because Python integers have no fixed word-size limit.

### 5.4 E05 — Numerically stable forms and summation

```python
import math

x = 1e-16
print(math.log(1 + x) == 0.0)
print(math.log1p(x) > 0.0)
print(math.exp(x) - 1 == 0.0)
print(math.expm1(x) > 0.0)
values = [1e16, 1.0, -1e16]
naive = 0.0
for value in values:
    naive += value
print(naive, math.fsum(values))
```

Expected output on the ordinary binary64 environment:

```text
True
True
True
True
0.0 1.0
```

The mathematical sum is 1. In the manual left-to-right sum, 1 is smaller than the spacing near 10¹⁶; that increment disappears, and subtraction leaves zero. `fsum` maintains intermediate partial sums to reduce loss. It still returns a float, may fail on unsuitable input or overflow, and rare last-bit differences can occur across platforms. Python 3.12 improved the built-in `sum` for floats; do not teach that `sum(values)` must equal the manual loop. When exactness is essential, choose integer, Decimal with sufficient precision, or Fraction instead of expecting `fsum` to recover information lost before summation.

Python 3.13 also provides `math.fma(x,y,z)`: a fused multiply-add that evaluates the product plus addend with one final floating rounding, unlike two separate operations. This is a useful preview of stable numerical kernels; availability and last-bit behavior should be checked when targeting older interpreters. Do not replace every arithmetic expression with a specialized API without a demonstrated need.

## 6. Floating-point validation and approximate comparison

### 6.1 Finite values are a separate requirement

A parsed numeric value is not automatically a valid observation. The float constructor can accept representations of infinity and NaN. NaN is unordered: ordinary comparisons such as `x < 0` and `x > 100` are both false for NaN. Therefore `if x < 0 or x > 100: reject` alone can let it through. Check finiteness first.

### 6.2 E06 — Detect invalid numbers and domain errors

```python
import math

for raw in ('0', 'nan', 'inf', '-inf'):
    value = float(raw)
    print(raw, math.isfinite(value), math.isnan(value), math.isinf(value))
for operation in (lambda: math.sqrt(-1), lambda: math.log(0),
                  lambda: math.exp(1000), lambda: float('bad')):
    try:
        operation()
    except (ValueError, OverflowError) as exc:
        print(type(exc).__name__)
```

Expected output:

```text
0 True False False
nan False True False
inf False False True
-inf False False True
ValueError
ValueError
OverflowError
ValueError
```

These are small controlled negative tests. For very large integers or Decimals, converting to float itself may overflow or lose information; validate with the native representation when possible. `math.isfinite` is appropriate for ordinary float inputs, while `Decimal.is_finite()` preserves Decimal semantics. Do not catch every exception and return zero, because zero may be legitimate. NaN may be an intentional missing-value representation in a later ML pipeline; require an explicit policy instead of silently dropping it.

### 6.3 Absolute and relative tolerance

Let `a` and `b` be finite numbers, `r` a nonnegative relative tolerance less than 1, and `t` a nonnegative absolute tolerance. The rule used by `math.isclose` is:

```
|a − b| <= max(r × max(|a|, |b|), t)
```

Relative tolerance is dimensionless; absolute tolerance has the units of the measurement. The larger magnitude of the two values makes the rule symmetric. With `a=100.0`, `b=100.04`, `r=0`, `t=0.05`, the difference is approximately 0.04 and the allowed difference is 0.05, so the comparison passes. With a reference near zero, relative tolerance alone is usually insufficient. For comparison to an externally specified reference, a different rule (difference relative to that reference only) may be needed. Specify it directly rather than misusing `isclose`.

### 6.4 E07 — Choose tolerances intentionally

```python
import math

print(math.isclose(0.1 + 0.2, 0.3))
print(math.isclose(100.0, 100.04, rel_tol=0, abs_tol=0.05))
print(math.isclose(100.0, 100.06, rel_tol=0, abs_tol=0.05))
print(math.isclose(0.0, 1e-9))
print(math.isclose(0.0, 1e-9, rel_tol=0, abs_tol=1e-8))
print(math.isclose(math.inf, math.inf), math.isclose(math.nan, math.nan))
```

Expected output:

```text
True
True
False
False
True
True False
```

Infinity is close to itself under this API, so always enforce finiteness separately if it is required by the domain. Approximate equality is not transitive: 0 is close to 0.09 under absolute tolerance 0.1, and 0.09 is close to 0.18, but 0 is not close to 0.18. Do not use tolerance as the equality definition for hash keys, deduplication or sorting. At a contractual exact decimal boundary (e.g. exactly 0.05°C permitted by regulation), binary rounding can affect classification; use Decimal or scaled integer units if that rule requires exact decimal behavior. Never use loose tolerance to forgive a failed billing invariant.

## 7. `decimal` — base-10 arithmetic with an explicit context

### 7.1 How Decimal represents a value

A finite Decimal consists conceptually of a sign, integer coefficient and base-10 exponent. For `Decimal('12.340')`, the coefficient is 12340 and exponent −3, representing 12340×10⁻³. The trailing zero is retained as representational information. Arithmetic can preserve or change that exponent according to the operation and context. A Decimal can also hold NaN, signaling NaN and infinities; construction alone does not enforce finiteness.

### 7.2 E08 — Construct from the right source

```python
from decimal import Decimal

x = Decimal('12.340')
print(x.as_tuple().sign, x.as_tuple().digits, x.as_tuple().exponent)
print(Decimal('1.20') + Decimal('2.30'))
print(Decimal('0.1'))
print(Decimal(0.1))
print(Decimal('2.00') == Decimal('2'))
```

Expected output on binary64:

```text
0 (1, 2, 3, 4, 0) -3
3.50
0.1
0.1000000000000000055511151231257827021181583404541015625
True
```

`Decimal(0.1)` is legal and faithfully converts the *already rounded binary value*, which is usually not the intention for money. `Decimal.from_float` is an explicit version of that conversion. If a source provides the text `'0.1'`, preserve the text until Decimal construction; if the source truly is a float, document the conversion and uncertainty. `Decimal(str(f))` uses the float's round-tripping display rather than recovering original source text. Equal Decimal values can have different exponents, so a scale rule needs its own verification.

### 7.3 Context: precision, rounding, exponent limits, signals

Arithmetic is governed by a context. The ordinary default has precision 28 significant digits and rounding `ROUND_HALF_EVEN`, but application code may change the active context. The constructor from a valid finite string retains its digits independent of context precision; arithmetic generally rounds according to the context. `Context` also defines exponent limits and flags/traps for numerical events. Precision is not the number of decimal places: with precision 4, `123.456` rounded to four significant digits becomes 123.5; `0.00123456` becomes 0.001235 under half-even.

Use `getcontext()` for inspecting the current context and `localcontext()` to temporarily use a copy and restore the previous context on exit (including ordinary exceptions). When a library must behave independently of its caller, supply an explicit `Context` rather than copying unknown precision, traps and rounding settings. The operation may still depend on input sizes; choose adequate precision and bounds. Never change the application-wide active context merely to perform one function's arithmetic. Detailed task-local context semantics belong to Module 14.16 and concurrency later.

### 7.4 E09 — Significant digits and context restoration

```python
from decimal import Decimal, Context, ROUND_HALF_EVEN, getcontext, localcontext

before = getcontext().prec
with localcontext(Context(prec=4, rounding=ROUND_HALF_EVEN)):
    x = Decimal('123.456')
    print(x, x + Decimal('0'))
    print(Decimal('1') / Decimal('7'))
    print(Decimal('0.00123456') + Decimal('0'))
print(getcontext().prec == before)
```

Expected output:

```text
123.456 123.5
0.1429
0.001235
True
```

The input does not shrink when it is constructed. Each addition or division produces an arithmetic result under the selected context. `1/7` has a repeating decimal expansion; Decimal cannot store every rational number exactly. Increasing precision reduces rounding for some problems but does not eliminate it. Context restoration is a resource-like lifecycle: enter, compute, exit, restore; do not return a plan that assumes the same context will still be active later.

### 7.5 `quantize` and rounding policy

`value.quantize(template, rounding=..., context=...)` returns a Decimal with the template's exponent if successful. For cents, use `Decimal('0.01')`; for whole units use `Decimal('1')`. The number `Decimal('0.05')` has exponent −2, so quantizing with it is **not** rounding to the nearest multiple of five cents. A different algorithm is needed for step rounding. If the resulting coefficient cannot fit context precision, quantize can signal `InvalidOperation`. A scale policy is separate from the precision policy.

| Mode | Rule for rounding to one decimal place | 2.25 | -2.25 |
|---|---|---:|---:|
| `ROUND_HALF_EVEN` | nearest; ties to even | 2.2 | -2.2 |
| `ROUND_HALF_UP` | nearest; ties away from zero | 2.3 | -2.3 |
| `ROUND_HALF_DOWN` | nearest; ties toward zero | 2.2 | -2.2 |
| `ROUND_DOWN` | toward zero | 2.2 | -2.2 |
| `ROUND_UP` | away from zero | 2.3 | -2.3 |
| `ROUND_FLOOR` | toward negative infinity | 2.2 | -2.3 |
| `ROUND_CEILING` | toward positive infinity | 2.3 | -2.2 |

`ROUND_05UP` is a specialized mode; look it up only when a business requirement explicitly needs it. No rounding method is universally correct for all money, jurisdictions or accounting systems. This lesson adopts an illustrative half-up policy where specified, not a tax regulation.

### 7.6 E10 — Rounding stage matters

```python
from decimal import Decimal as D, ROUND_HALF_UP, ROUND_HALF_EVEN

cent = D('0.01')
value = D('2.675')
print(value.quantize(cent, rounding=ROUND_HALF_UP))
print(value.quantize(cent, rounding=ROUND_HALF_EVEN))
print(D('1.005').quantize(cent, rounding=ROUND_HALF_EVEN))
print(D('1.005').quantize(cent, rounding=ROUND_HALF_UP))
line = D('0.005')
print(2 * line.quantize(cent, rounding=ROUND_HALF_UP))
print((2 * line).quantize(cent, rounding=ROUND_HALF_UP))
print(D('1.03').quantize(D('0.05')))
```

Expected output:

```text
2.68
2.68
1.00
1.01
0.02
0.01
1.03
```

Two independently rounded half-cent values total two cents, whereas rounding their combined value produces one cent. Neither is inherently a bug until the policy specifies the stage. Define whether rounding occurs per item, per line, per invoice or only at external publication; avoid rounding every intermediate operation for no reason. A fixed two-decimal display is not proof that the internal calculation used the correct policy.

### 7.7 Signals, flags, traps and validation

A signal reports an arithmetic condition. A flag records that the condition occurred; a trap, when enabled, raises an exception. Flags persist within a context until cleared. They help distinguish an exact operation from an operation that had to round. `Rounded` can be set even when the removed digits are zero; `Inexact` means nonzero information was discarded. Common signals include `InvalidOperation`, `DivisionByZero`, `Overflow`, `Underflow`, `Inexact`, `Rounded` and `FloatOperation`. Some conditions signal more than one flag.

A malformed Decimal string may signal `InvalidOperation`; when the trap is disabled it may instead yield NaN. Validate grammar and enforce finiteness even when conversion did not raise. `FloatOperation` can catch accidental float construction or ordering comparisons; it is not a universal ban on all mixed comparisons and explicit conversions. Decimal mixed arithmetic with floats is generally unsupported. Use explicit conversions with a documented intent.

### 7.8 E11 — Detect unintended rounding and restore policy

```python
from decimal import (Decimal, Context, localcontext, Inexact, Rounded,
                     DivisionByZero, FloatOperation, InvalidOperation)

with localcontext(Context(prec=8, traps=[InvalidOperation, DivisionByZero])) as ctx:
    ctx.clear_flags()
    print(Decimal('1.230').quantize(Decimal('0.01')))
    print(ctx.flags[Rounded], ctx.flags[Inexact])
    ctx.clear_flags()
    print(Decimal('1.234').quantize(Decimal('0.01')))
    print(ctx.flags[Rounded], ctx.flags[Inexact])
    ctx.traps[Inexact] = True
    try:
        Decimal('1') / Decimal('3')
    except Inexact:
        print('inexact rejected')
    ctx.traps[FloatOperation] = True
    try:
        Decimal(0.1)
    except FloatOperation:
        print('float construction rejected')
    try:
        Decimal('1') / Decimal('0')
    except DivisionByZero:
        print('zero division rejected')
print(Decimal('NaN').is_finite(), Decimal('Infinity').is_finite())
```

Expected output:

```text
1.23
True False
1.23
True True
inexact rejected
float construction rejected
zero division rejected
False False
```

This example uses an explicit context so the result is independent of an unrelated caller's precision/traps. The exact scale requirement for input may instead be lexical: a source may forbid `'1.230'` even though removing the extra zero is mathematically exact. An `Inexact` trap alone does not enforce a lexical scale. Distinguish validation of representation, numerical value and intended business operation. For a money policy that deliberately rounds tax, do not globally trap `Inexact` during that rounding step; verify the permitted stage and expected result separately.

## 8. `fractions` — exact rational arithmetic

### 8.1 Rational values and reduction

A rational number is `p/q` where `p` and `q` are integers and `q != 0`. Fraction normalizes the sign to the numerator and reduces numerator/denominator by their greatest common divisor. For `12/-18`, move the negative sign to the numerator and divide both by gcd(12,18)=6, yielding `-2/3`. The denominator is always positive for a normalized Fraction.

Addition: `a/b + c/d = (ad + bc)/(bd)`; multiplication: `a/b * c/d = ac/bd`; division: multiply by the reciprocal, provided the divisor is nonzero. Example: 1/6 + 1/4 = (4+6)/24 = 10/24 = 5/12. The library reduces the result automatically. Cross-products are a mathematical model, not a claim that the implementation always materializes the naive products (it can reduce factors earlier).

### 8.2 E12 — Constructors, exactness and rational operators

```python
from fractions import Fraction as F
from decimal import Decimal

print(F(12, -18), F(0, 5))
print(F(1, 6) + F(1, 4))
print(F(2, 3) * F(9, 4))
print(F(2, 3) / F(4, 5))
print(F('0.1'), F(Decimal('0.1')))
print(F(0.1) == F(1, 10))
print(F(0.1).limit_denominator(10))
print(F('3/7').numerator, F('3/7').denominator)
try:
    F(1, 0)
except ZeroDivisionError:
    print('zero denominator rejected')
```

Expected output:

```text
-2/3 0
5/12
3/2
5/6
1/10 1/10
False
1/10
3 7
zero denominator rejected
```

`Fraction(0.1)` exactly represents the binary float, not the original decimal intent. `Fraction('0.1')` or `Fraction(Decimal('0.1'))` retains 1/10. `Fraction('3/7')` parses a supported rational string. The constructor accepts more formats than a business schema may allow, so validate untrusted text before invoking it. NaN and infinity do not define rational values; converting non-finite float values raises an exception (`ValueError` for NaN and `OverflowError` for infinity in CPython). Dividing a Fraction by zero also raises `ZeroDivisionError`. A Fraction is immutable and hashable; exact rational equality is useful, but `float` mixing can change the result type and reintroduce approximation.

### 8.3 Approximations and growth

`limit_denominator(max_denominator)` finds a nearby rational number with a bounded denominator. It is an approximation tool, not a mechanism to recover the original unobserved exact number. For example, a measured ratio 0.3333 may be approximated as 1/3 when a denominator limit of 10 is appropriate. Document both the limit and resulting error. The numerator is not independently bounded by this method. Nor does it prevent the original constructor from consuming resources on an enormous input. Bound inputs before parsing and limit the number and size of operations.

If a pipeline repeatedly adds fractions with unrelated large denominators, the reduced denominators can grow substantially even after simplification. Large integer multiplication, division and GCD operations take more time and memory as operand sizes grow. Exact rational arithmetic is often appropriate for small ratios and mathematical test oracles, but not automatically for large continuous numerical workloads.

### 8.4 E13 — Exact conversion and approximate output

```python
from fractions import Fraction
from decimal import Decimal, Context, localcontext

rate = Fraction(2, 7)
print(rate, rate * 7)
with localcontext(Context(prec=6)):
    result = Decimal(rate.numerator) / Decimal(rate.denominator)
    print(result)
print(f'{float(rate):.6f}')
approx = Fraction('0.3333').limit_denominator(10)
print(approx, abs(approx - Fraction('0.3333')))
```

Expected output:

```text
2/7 2
0.285714
0.285714
1/3 1/30000
```

The rational value is exact; Decimal and float output here are approximate. The error between 1/3 and 3333/10000 is 1/30000. A display rounded to six places can be appropriate without changing the internal exact representation. Never convert an entire ratio workflow to float just to print a readable result.

## 9. Numerical conversions, serialization and interoperability

### 9.1 Conversion map

| Conversion | What is preserved? | What can go wrong? |
|---|---|---|
| `int('123')` | whole numeric value | invalid grammar, oversized input; booleans need an explicit type policy |
| `int(3.9)` | truncates toward zero | loses fractional part; nonfinite conversion fails |
| `float(large_int)` | approximate binary value | lost bits or overflow |
| `Decimal('12.30')` | decimal digits including trailing zeros | accepts more syntax/special values than many contracts allow |
| `Decimal(f)` | exact stored finite binary value expressed in decimal | not necessarily intended decimal amount |
| `Fraction(d)` for finite Decimal | exact mathematical value | scale metadata is not preserved |
| `Fraction(f)` for finite float | exact stored binary ratio | denominator may be large, decimal intent may be lost |
| `float(Fraction(...))` | approximate binary value | rounding or overflow |
| `Decimal(p) / Decimal(q)` | decimal arithmetic result under context | repeating decimal or insufficient precision; zero divisor |

Avoid relying on implicit mixed arithmetic across types. `int` can usually combine with other numeric types, but it is a subclass relationship that makes `bool` an `int` subclass, not a justification for accepting `True` as a quantity. For integer-only contracts, `type(x) is int` rejects booleans. `float` plus Fraction typically produces float; Decimal plus float raises `TypeError`; Decimal plus Fraction is unsupported. Comparisons have their own rules and are not proof that mixed arithmetic is valid.

### 9.2 E14 — JSON representation and strictness

```python
import json
from decimal import Decimal
from fractions import Fraction

record = json.loads('{"amount": 12.30}', parse_float=Decimal)
print(record['amount'], type(record['amount']).__name__)
share = Fraction(2, 7)
message = {'amount': format(record['amount'], 'f'),
           'currency': 'INR', 'share': {'n': share.numerator, 'd': share.denominator}}
encoded = json.dumps(message, allow_nan=False, sort_keys=True)
print(encoded)
try:
    json.dumps({'amount': Decimal('12.30')})
except TypeError:
    print('explicit Decimal encoding needed')
try:
    json.dumps({'metric': float('nan')}, allow_nan=False)
except ValueError:
    print('non-finite output rejected')
```

Expected output:

```text
12.30 Decimal
{"amount": "12.30", "currency": "INR", "share": {"d": 7, "n": 2}}
explicit Decimal encoding needed
non-finite output rejected
```

JSON does not natively preserve Python Decimal or Fraction objects. `parse_float=Decimal` receives the source token when the decoder encounters a fractional/exponent JSON number, but does not validate money grammar, magnitude or scale. Ordinary integer tokens still use `parse_int` (default int). Python's default decoder accepts NaN/infinity tokens as an extension; if rejecting them at the JSON boundary, pass a `parse_constant` function that raises an error. Also define duplicate-key, byte-size and nesting policies as in Module 07. A string like `'12.30'` with an explicit currency and scale is a portable contract when agreed between producers and consumers; integer minor units are another option. For ratios, use two validated integers and a nonzero denominator. Consumers may use different numeric limits; large JSON integers can lose precision in a binary64 consumer. The example is intentionally small and no external file/service is used.

### 9.3 Decision table for cross-system contracts

| Domain | Recommended local type | Example wire contract | Correctness criterion |
|---|---|---|---|
| Invoice | Decimal or integer minor units | currency + fixed-scale decimal string | exact equality at documented rounding stage |
| Sensor observation | float | finite numeric value + unit | domain range and explicit tolerance |
| Exact success ratio | Fraction or two counts | numerator and denominator integers | exact ratio, denominator positive |
| Epoch microseconds | int | integer or decimal integer string as agreed | exact unit-preserving round trip |
| Model score | float | finite value, range, metric version | tolerance reflecting algorithm and reference; no silent NaN |

## 10. Designing reliable numerical functions

Apply the same validation and resource principles from Modules 06 and 07 to numbers. Split the code into a parser (type, size, syntax), a validator (range and units), a pure calculation function (arithmetic policy) and a presentation adapter (wire format). Validate before arithmetic; do not silently coerce a string or boolean that violates the interface. Reject malformed records or explicitly quarantine them with counts and reasons. The choice is an application policy, not a mathematical theorem.

For approximate values, design tolerances from instrument uncertainty, domain specifications, expected accumulated error and reference quality. For exact values, test exact equality and separately verify scale. For ratios, test conservation and denominator validity; distinguish an undefined ratio from a ratio of zero. For high-cost operations, limit not only record count but also scalar length, integer magnitude, exponent and accumulator size. No unbounded `Decimal('1e...')` or `Fraction` constructor from uncontrolled text. These are safeguards against both accidental bugs and resource exhaustion.

## 11. Guided practical coding — Numerical contract toolkit

### 11.1 Exercise G01: design and implement three numerical contracts

**Level:** intermediate; approximately 60–90 minutes including manual trace and tests. **Prerequisites:** Sections 3–10; functions, strings, conditionals, exceptions, simple dicts, loops and `unittest` basics. **Tools:** Python 3.13; `decimal`, `fractions`, `math`, `re`, `unittest` (all standard library). Work in a scratch directory, using only the synthetic data below. No database, CLI packaging, external dependency or financial service is required.

**Problem:** A synthetic operations program must calculate a single invoice line, compare a pair of sensor readings, and represent the success ratio of a bounded batch. Choose the right numerical model for each. The three utilities are independent, pure calculations; reuse them from other code rather than mixing their numeric types into one untyped function.

| Function | Inputs and constraints | Output / error contract |
|---|---|---|
| `parse_price(raw)` | exact `str` matching ASCII digits, one to six whole digits with no redundant leading zeros, optional decimal point plus one or two digits; nonnegative; no exponent, sign, whitespace or separators | finite Decimal with exponent −2; `ValueError` for bad format/type |
| `invoice_line(raw, quantity, tax_bps)` | parsed price; quantity exact int 1–1000; basis points exact int 0–10000 (10000 = 100%) | dict of Decimal `subtotal`, `tax`, `total`, exponent −2; tax rounded half-up per line; `ValueError` for invalid input |
| `sensor_matches(actual, expected)` | each exact float, finite, range [−1000,1000]; same physical unit | bool via absolute tolerance 0.05, relative tolerance 0; invalid input raises `ValueError` |
| `success_ratio(successes,total)` | exact ints; total 1–100000; 0 ≤ successes ≤ total | normalized Fraction; invalid input raises `ValueError` |

Price maximum is 999999.99 by grammar. Zero price is valid. We intentionally reject bool and numeric-looking strings for the sensor and count APIs; a caller may implement a separate adapter for converting text. A basis point is one hundredth of a percentage point; 500 bps = 5% = 0.05. All money values are synthetic units of one currency with scale two; tax policy is an example, not legal guidance. No partial output is returned on failure.

**Arithmetic trace before coding:** price 19.95, quantity 3, tax 500 bps → subtotal 59.85; rate = 500 / 10000 = 0.05; unrounded tax = 2.9925; half-up quantize → 2.99; total 62.84. For 0.05 × 1 at 1000 bps, tax = 0.005 → 0.01. The input bound gives a maximum subtotal 999999990.00 and maximum total 1999999980.00 at 100% tax. The subtotal coefficient has at most 11 digits; rates below 1 have at most four significant digits and the rate 1 has one. The unrounded tax needs at most 15 significant digits; 28-digit precision comfortably covers intermediate values. The guided implementation uses a freshly defined explicit Context, not whatever a caller happened to configure.

For a sensor pair 20.04 and 20.0, the approximate difference is 0.04, below 0.05. For 20.06 and 20.0 it is above the tolerance. For seven successes out of twelve trials, retain 7/12 exactly instead of rounding at ingestion. A zero-sized batch is undefined under this contract; no fake ratio of zero.

**Design diagram:**

```text
 price text ----> parse_price ---> Decimal subtotal, tax, total
 quantity/bps --> validate ints --^               |
                                                  +--> serialize decimal strings
 sensor floats -> finite/range checks -> isclose -> bool
 count ints ----> bounds checks ------> Fraction -> n/d
```

### 11.2 G01a — Guided implementation

Save the following as `numeric_toolkit.py` in the scratch directory. Predict every printed line before executing. This is a reference for guided practice, not the solution to the independent exercises.

```python
from decimal import (Decimal, Context, ROUND_HALF_UP, localcontext,
                     InvalidOperation, DivisionByZero, Overflow)
from fractions import Fraction
import math
import re

CENT = Decimal('0.01')
PRICE_PATTERN = re.compile(r'(?:0|[1-9][0-9]{0,5})(?:\.[0-9]{1,2})?')


def money_context():
    """Create a new arithmetic policy for this small bounded domain."""
    return Context(prec=28, rounding=ROUND_HALF_UP, Emin=-999, Emax=999,
                   traps=[InvalidOperation, DivisionByZero, Overflow])


def parse_price(raw):
    if type(raw) is not str or len(raw) > 9:
        raise ValueError('invalid price type or length')
    if PRICE_PATTERN.fullmatch(raw) is None:
        raise ValueError('invalid price format')
    with localcontext(money_context()):
        value = Decimal(raw)
        # Redundant under the narrow grammar; makes the invariant explicit.
        if not value.is_finite() or value < 0:
            raise ValueError('invalid price value')
        return value.quantize(CENT)


def invoice_line(raw, quantity, tax_bps):
    if type(quantity) is not int or not 1 <= quantity <= 1000:
        raise ValueError('invalid quantity')
    if type(tax_bps) is not int or not 0 <= tax_bps <= 10000:
        raise ValueError('invalid tax basis points')
    price = parse_price(raw)
    with localcontext(money_context()):
        subtotal = (price * quantity).quantize(CENT)
        rate = Decimal(tax_bps) / Decimal(10000)
        tax = (subtotal * rate).quantize(CENT)
        total = subtotal + tax
        return {'subtotal': subtotal, 'tax': tax, 'total': total}


def sensor_matches(actual, expected):
    for value in (actual, expected):
        if type(value) is not float or not math.isfinite(value):
            raise ValueError('sensor value must be a finite float')
        if not -1000 <= value <= 1000:
            raise ValueError('sensor value out of range')
    return math.isclose(actual, expected, rel_tol=0.0, abs_tol=0.05)


def success_ratio(successes, total):
    if type(total) is not int or not 1 <= total <= 100000:
        raise ValueError('invalid total count')
    if type(successes) is not int or not 0 <= successes <= total:
        raise ValueError('invalid success count')
    return Fraction(successes, total)


def main():
    line = invoice_line('19.95', 3, 500)
    print(f"{line['subtotal']} + {line['tax']} = {line['total']}")
    print(invoice_line('0.05', 1, 1000)['tax'])
    print(sensor_matches(20.04, 20.0), sensor_matches(20.06, 20.0))
    print(success_ratio(7, 12))
    try:
        invoice_line('NaN', 1, 500)
    except ValueError as exc:
        print(f'rejected: {exc}')


if __name__ == '__main__':
    main()
```

Run `python numeric_toolkit.py`. Expected output:

```text
59.85 + 2.99 = 62.84
0.01
True False
7/12
rejected: invalid price format
```

**Walkthrough:** the price regex uses `[0-9]` rather than `\d` so the wire grammar is specifically ASCII. `fullmatch` prevents accepting a valid prefix with invalid trailing text. The length check is before regex/Decimal conversion. The largest permissible price text has nine characters (six digits, point, two fractional digits). Short-circuiting avoids calling `len` on a non-string. The context factory sets precision, rounding, exponent bounds and traps explicitly. `localcontext` copies the chosen context and restores the caller's active context even when an ordinary exception is raised. `quantize` fixes the scale. The exact-int checks prevent boolean quantities. The sensor loop validates both measurements before the tolerant comparison. The ratio returns a Fraction only after checking both counts.

Unexpected defects (e.g. a programming error within invoice arithmetic) should propagate; this code does not suppress them with a blanket exception handler. User-facing errors avoid echoing arbitrary values. No files are opened or resources leaked in these pure functions. The caller is responsible for a batch recovery policy and external I/O. A code review must check that the constants and range proof remain consistent if bounds change.

### 11.3 G01b — Automated verification

Save the next block as `test_numeric_toolkit.py` beside the first script. `unittest.TestCase` provides comparison and exception methods; each method beginning with `test_` is a discovered test. The class syntax is a small preview if Module 10 is not yet complete; focus on the independent expected result, not advanced test design.

```python
import unittest
from decimal import Decimal, Context, ROUND_DOWN, localcontext, getcontext
from fractions import Fraction
from numeric_toolkit import parse_price, invoice_line, sensor_matches, success_ratio


class NumericToolkitTests(unittest.TestCase):
    def test_price_scale_and_limits(self):
        for raw, expected in [('0', '0.00'), ('1.2', '1.20'),
                              ('999999.99', '999999.99')]:
            with self.subTest(raw=raw):
                actual = parse_price(raw)
                self.assertEqual(actual, Decimal(expected))
                self.assertEqual(actual.as_tuple().exponent, -2)

    def test_reject_bad_prices(self):
        for raw in (None, True, 1.2, '', '01', '1.', '.5', '1.234',
                    '-1', '+1', '1e2', 'NaN', 'Infinity', ' 1', '1\n',
                    '1000000', '１２', '1_000', '9' * 10):
            with self.subTest(raw=raw):
                with self.assertRaises(ValueError):
                    parse_price(raw)

    def test_invoice_expected_values(self):
        line = invoice_line('19.95', 3, 500)
        self.assertEqual(line, {'subtotal': Decimal('59.85'),
                                'tax': Decimal('2.99'),
                                'total': Decimal('62.84')})
        self.assertEqual(line['total'], line['subtotal'] + line['tax'])
        for value in line.values():
            self.assertEqual(value.as_tuple().exponent, -2)

    def test_rounding_and_range_boundaries(self):
        self.assertEqual(invoice_line('0.05', 1, 1000)['tax'], Decimal('0.01'))
        self.assertEqual(invoice_line('0', 1, 0)['total'], Decimal('0.00'))
        self.assertEqual(invoice_line('999999.99', 1000, 10000)['total'],
                         Decimal('1999999980.00'))

    def test_reject_invalid_quantities_and_rates(self):
        for quantity, bps in [(True, 5), (0, 5), (1001, 5), (1.0, 5),
                              (1, True), (1, -1), (1, 10001), (1, 0.0)]:
            with self.subTest(quantity=quantity, bps=bps):
                with self.assertRaises(ValueError):
                    invoice_line('1.00', quantity, bps)

    def test_context_isolation(self):
        with localcontext(Context(prec=2, rounding=ROUND_DOWN, traps=[])):
            before = (getcontext().prec, getcontext().rounding,
                      dict(getcontext().traps), dict(getcontext().flags))
            actual = invoice_line('19.95', 3, 500)['total']
            self.assertEqual(actual, Decimal('62.84'))
            with self.assertRaises(ValueError):
                parse_price('NaN')
            after = (getcontext().prec, getcontext().rounding,
                     dict(getcontext().traps), dict(getcontext().flags))
            self.assertEqual(before, after)

    def test_sensor_tolerance(self):
        self.assertTrue(sensor_matches(20.04, 20.0))
        self.assertFalse(sensor_matches(20.06, 20.0))
        self.assertTrue(sensor_matches(0.0, 0.0))
        self.assertTrue(sensor_matches(1000.0, 1000.0))
        self.assertTrue(sensor_matches(-1000.0, -1000.0))

    def test_sensor_rejection(self):
        for value in (float('nan'), float('inf'), -float('inf'),
                      1000.1, -1000.1, '20', True, 20, None):
            with self.subTest(value=value):
                with self.assertRaises(ValueError):
                    sensor_matches(value, 20.0)
                with self.assertRaises(ValueError):
                    sensor_matches(20.0, value)

    def test_ratios(self):
        self.assertEqual(success_ratio(6, 12), Fraction(1, 2))
        self.assertEqual(success_ratio(0, 1), Fraction(0, 1))
        self.assertEqual(success_ratio(100000, 100000), Fraction(1, 1))
        self.assertEqual(success_ratio(7, 12) * 12, 7)

    def test_reject_invalid_ratios(self):
        for successes, total in [(0, 0), (1, -1), (2, 1), (-1, 1),
                                 (True, 1), (0, True), (1.0, 1), (1, 100001)]:
            with self.subTest(successes=successes, total=total):
                with self.assertRaises(ValueError):
                    success_ratio(successes, total)


if __name__ == '__main__':
    unittest.main()
```

Run both:

```bash
python -m unittest -v test_numeric_toolkit
python -O -m unittest -v test_numeric_toolkit
```

Expected: 10 test methods run and all pass in each mode; subtests check additional data cases. The elapsed time printed by the runner varies. Required external-input checks must still execute under `-O`. `unittest` checks are methods rather than bare `assert` statements. A failure should show the test and difference; do not edit the expected results merely to match incorrect output. A test suite can pass while missing a contract violation; add independent boundary tests, including the other end of a tolerance and scale checks.

### 11.4 Guided activity variations and acceptance

1. Trace the tax halfway case by hand. Change quantity, basis points and price independently, not all at once. Predict subtotal, tax and total first.
2. Add an independent test for price `'0.01'` at quantity 1000 and tax 0; expected total 10.00. Add a test for a malformed extra decimal place. Verify no input value is repeated verbatim in error messages.
3. In a separate temporary copy, replace half-up with half-even. Design a failing regression test for 0.005 tax; restore the original implementation and verify the test passes. Never change production or canonical files.
4. Inject a controlled exception *inside* a `localcontext` block and compare the original precision, rounding and traps after the exception. This is separate from the price grammar rejection before context entry.
5. Explain why `math.isclose` is not used for invoice equality; why zero counts cannot produce a ratio here; and why the standard-library choice differs for the three functions.

Deliverables: the two scratch scripts, manual trace, test output in both modes, at least two additional independent tests, one red-to-green debug record and the context restoration observation. Accept only if every contract case passes, you can explain each decision without AI, and the mutated rounding policy is detected by your tests. Do not present completion of this guided example as proof of independent implementation.

## 12. Independent practice and mini-project — no complete solutions

Work without AI assistance for the first attempt. Each exercise uses the Section 2 safety policy and Python 3.13 standard library. Use synthetic fixtures, isolated scripts and explicit validation; no external services or private data. Record requirements and expected outputs before implementing. Read a hint only if you cannot make progress after tracing a small example. The acceptance tables are test oracles, not implementations. Do not reuse the guided function unchanged as a substitute for solving a new problem.

### I01 — Calibrated sensor difference (beginner/intermediate)

**Purpose and prerequisites:** apply Sections 4–6 and Module 06 validation to a textual boundary and a numeric calculation. Implement `calibration_check(raw, reference)` accepting two ASCII decimal strings in °C. Grammar: optional minus, one to four integer digits, optional point followed by one to three digits; no leading/trailing spaces, plus sign, exponent or special values. Length ≤9, values between −100 and 100 inclusive. For valid input return a dict with `difference` (float, signed observed minus reference) and `within_limit` (bool). Use absolute tolerance 0.10 and relative tolerance zero. The domain deliberately treats values as approximate, so do not make an exact promise for arbitrary binary representations at the tolerance boundary; discuss the alternative exact Decimal contract. Reject invalid data with `ValueError`, never a false success flag. No file I/O or side effects.

| Inputs | Expected result |
|---|---|
| `'20.08'`, `'20.00'` | difference approximately 0.08; within limit True |
| `'20.15'`, `'20.00'` | difference approximately 0.15; False |
| `'-100'`, `'-100'` | 0.0; True |
| `'0.05'`, `'0.00'` | approximately 0.05; True |
| `'NaN'`, `'0'`; `'101'`, `'0'`; `True`, `'0'` | each raises ValueError |
| `'1e1'`, `'10'`; `'1.2345'`, `'1'` | each raises ValueError |

Implementation guidance: break the problem into a text validator, conversion and finite/range check, comparison and output. Trace a negative reading and a near-zero reference. Hint 1: compare units first; both strings are already Celsius. Hint 2: validate length and full grammar before conversion. Hint 3: `isclose` has separate tolerance arguments. Add two novel failure cases and a case just outside the tolerance, plus an exact-at-boundary discussion. Complexity is bounded per scalar; avoid accumulating readings. Deliver source, tests, actual output, and a short explanation of the approximate contract. All listed cases must pass under normal and optimized execution; no complete solution is provided.

### I02 — Decimal invoice policy change (intermediate)

**Purpose and prerequisites:** Sections 7 and 11, decimal scale, arithmetic contexts and loops. Design `invoice_total(lines, tax_bps)` with a list of 1–100 pairs `(price_text, quantity)`, using the guided price and quantity ranges; rate is one integer bps for the invoice. Validate exact list type and length and each tuple of length two before processing. This time apply tax *once to the sum of all subtotals* with `ROUND_HALF_UP`. Do not round each line's tax. Return a dictionary containing `subtotal`, `tax`, `total` as fixed-scale Decimal values; no input mutation and no partial output on invalid data. Use explicit context and show by a maximum-value calculation why precision suffices for 100 lines. Prohibit negative amounts and boolean quantities. Reject invalid schema with `ValueError`.

| Input | Expected result (subtotal, tax, total) |
|---|---|
| `[('0.05',1),('0.05',1)]`, 1000 | 0.10, 0.01, 0.11 |
| `[('19.95',3)]`, 500 | 59.85, 2.99, 62.84 |
| `[('0',1)]`, 0 | 0.00, 0.00, 0.00 |
| 100 copies of `('999999.99',1000)`, 10000 | 99999999000.00, 99999999000.00, 199999998000.00 |
| `[]`, 500; `[('NaN',1)]`, 500; `[('1',True)]`, 500 | each raises ValueError |
| 101 lines; incorrect tuple length; noninteger rate | each raises ValueError |

Hints: (1) the old tax-per-line example is not this specification; (2) separate subtotal accumulation from tax; (3) check Decimal exponents in tests, not just equality. Trace the two half-cent lines to explain why adding the guided per-line totals gives 0.12, not 0.11. Demonstrate exact conservation, context isolation and a failure case with a valid first line and an invalid second one. Complexity: O(n) bounded arithmetic operations under fixed digits, O(1) additional accumulator space excluding the already materialized input and output; do not claim bounded total memory if a caller loads unbounded records. Deliver code, contract, tests, a comparison of policies and a separate independent regression case. No solution is provided.

### I03 — Exact ratio and threshold decision (intermediate)

**Purpose and prerequisites:** Sections 8–9, integer bounds, Fraction and exact comparisons. Implement `quality_decision(successes, total, target_n, target_d)`. All inputs must be exact ints (not bool), total in 1–100000, successes in 0–total, target_d in 1–100000, target_n in 0–target_d. Return `(observed_fraction, meets_target)` with exact Fraction and bool; no rounding before comparison. Invalid arguments raise `ValueError`. Do not convert to float for deciding a threshold.

| Input | Expected output |
|---|---|
| `7,12,1,2` | `(Fraction(7,12), True)` |
| `2,3,2,3` | `(Fraction(2,3), True)` |
| `2,3,667,1000` | `(Fraction(2,3), False)` |
| `0,1,0,1` | `(Fraction(0,1), True)` |
| `1,0,1,2`; `1,2,1,0`; `True,2,1,2` | each raises ValueError |
| `2,1,1,2`; `1,2,2,1` | each raises ValueError |

Hints: define the input domain before construction; compare the fractions directly; test exact equality separately from a rounded decimal display. Trace cross-multiplication for 2/3 versus 667/1000: 2000 < 2001. Add a negative numerator case and maximum valid counts. Explain why an exact threshold rule should not be replaced by a tolerance. Deliver function, tests and the trace. Complexity depends on integer bit lengths, bounded here. Avoid uncontrolled ratios and huge denominator experiments. No solution is provided.

### I04 — Numerical bug investigation (intermediate/advanced)

**Purpose:** debug a plausible AI-generated implementation instead of assuming it is correct. Given these *non-runnable fragments of flawed code*, identify the violated contracts and write tests before correcting them:

```text
price = Decimal(float(raw_price))
if actual < minimum or actual > maximum: reject()
return math.isclose(invoice_total, expected_invoice_total)
ratio = round(successes / total, 2)
getcontext().prec = 2
```

Use the price and sensor domain from G01 and ratio domain from I03. Inputs should include `'0.1'`, NaN, `Decimal('100.00')` versus `Decimal('100.01')` under a proposed overly generous tolerance, zero total and a caller configured at precision 28. Predict where each fragment silently changes behavior or raises an exception. Hint 1: check information lost at conversion, special float comparison, exact monetary invariant, undefined denominator and context mutation. Hint 2: design a fixture where rounding a ratio crosses an exact threshold. Note that default `isclose` may reject a one-cent difference at 100; the deeper issue is using any inappropriate tolerance for exact accounting. Show a case where relative tolerance would accept a significant amount on a large total. Deliver a bug report with contract, minimal reproducer, expected/actual result, corrected code, tests and a short defense. No harmful or expensive inputs are required; do not alter global context outside a scratch process. Verify each corrected case and all old passing cases, including optimized mode.

### Mini-project M01 — Numerical quality summary for a synthetic processing job

**Purpose:** integrate representation selection, boundary validation, error accounting and reproducible output in a small in-memory project. This is a lesson-level exercise, not the canonical Module 14 project. Do not add directories/files to the curriculum tree; write scratch code only. **Level:** advanced within this lesson. **Dependencies:** guided example, I01–I03, Module 06 validation and Module 07 structured data. No database or HTTP server.

Design a pure function `summarize(records)` that accepts a list of at most 100 dictionaries. Each record must be an exact `dict` with exactly six keys: `id`, `amount`, `actual`, `reference`, `successes`, `total`. Check type and length before inspecting keys; reject non-string keys and bound key length to 12 before any schema comparison. `id` is an exact `str` containing ASCII alphanumeric characters only, of length 1–12 and must be unique among accepted records. `amount` uses the guided price grammar; `actual`/`reference` are I01's Celsius strings; counts follow G01. Choose the exact schema explicitly; an invalid top-level list/type/length is fatal `ValueError`. Reject invalid individual records, recording only input row index and stable reason code. An invalid record never reserves its ID; later valid records may use it. A duplicate among accepted IDs is rejected. Validate schema/fields first, then duplicate policy. Count every observed record once as accepted or rejected. Do not include raw invalid data in diagnostics. Treat unexpected implementation exceptions as fatal rather than pretending they are ordinary validation failures.

Synthetic fixture (copy into scratch code as a list of dicts, not a new canonical dataset):

| id | amount | actual | reference | successes | total |
|---|---|---|---|---:|---:|
| A | `'12.30'` | `'20.08'` | `'20.00'` | 2 | 3 |
| B | `'7.70'` | `'20.15'` | `'20.00'` | 3 | 5 |
| C | `'NaN'` | `'20.00'` | `'20.00'` | 1 | 2 |
| A | `'1.00'` | `'20.00'` | `'20.00'` | 1 | 1 |

Expected summary: `seen=4`, `accepted=2`, `rejected=2`, `amount_total='20.00'`, `sensor_passes=1`, `weighted_success_ratio={'n':5,'d':8}`. Rejections: 1-based row 3 invalid amount, row 4 duplicate ID. The aggregate ratio is total successes divided by total trials, NOT the mean of per-record ratios. With no accepted records, use `amount_total='0.00'`, `sensor_passes=0` and `weighted_success_ratio=None` (undefined); counts reconcile. Output is a plain JSON-serializable dictionary, no NaN/Infinity, deterministic rejection ordering and fixed-scale amount string. Use strict JSON output with `allow_nan=False` to verify serialization. All numeric bounds are inherited from the exercises: with 100 rows, the maximum monetary sum is 99,999,999.00 and maximum total trials 10,000,000; note that the aggregate may exceed G01's single-batch `total` limit, so validate its aggregate range separately. Use a sufficient explicit Decimal context. Use a set for accepted IDs (bounded by 100) and a list of rejections (also bounded). Time O(n) expected for fixed field and magnitude bounds; additional memory O(n) for these two collections; input already materialized. Do not claim streaming or constant memory.

Implementation milestones: (1) define requirements and expected results manually, (2) create validators without modifying inputs, (3) accumulate only accepted rows, (4) serialize exact values explicitly, (5) test valid, invalid, duplicate, empty and maximum bounds, (6) run a held-out test with invalid first occurrence followed by valid same ID, (7) document trade-offs. Graduated hints: begin with counts rather than averaging ratios; compute candidates before mutating accumulator state; use integer count totals and construct a Fraction only if denominator is nonzero. Separate input validation from output formatting. No complete implementation is provided. Stop if the fixture is too large or invalid configuration undermines safe operation. Record commands and test transcript; cleanup only scratch artifacts after evidence capture.

Acceptance: all specified normal/boundary/failure tests, `seen == accepted + rejected`, correct exact amount and weighted ratio, stable non-sensitive error accounting, no mutation of input, no silent fallback, deterministic output, no external dependencies, and independent defense of each chosen type. Test with `python -O` as well as normal mode. Make one independent change (e.g. another valid fixture with different totals) and predict output before running. Do not treat guided execution as mastery.

## 13. Debugging and common mistakes

| Symptom | Likely cause | Smallest diagnostic and correction |
|---|---|---|
| `0.1 + 0.2 != 0.3` | binary approximation | inspect `as_integer_ratio`; choose tolerance or exact decimal contract |
| `round(2.675,2)` gives 2.67 | binary value not exactly decimal tie | inspect `Decimal(2.675)`; parse original string for decimal arithmetic |
| Invoice totals differ by a cent | inconsistent rounding mode/stage | trace pre-rounded line tax and invoice tax; enforce policy |
| `InvalidOperation` from `quantize` | coefficient cannot fit context or invalid special value | inspect finite status, exponent, precision, traps; fix bounds/policy |
| Decimal calculation changes after another function runs | ambient context mutation | explicitly isolate Context and compare before/after |
| NaN passes range validation | unordered comparisons | check type and finiteness before range |
| `isclose(inf,inf)` is True | special-value behavior | reject nonfinite values explicitly if forbidden |
| Near-zero values always fail comparison | zero absolute tolerance | choose a meaningful absolute tolerance in measurement units |
| Fraction denominator grows rapidly | unrelated rational denominators | bound operands, reduce problem or use documented approximation |
| `ZeroDivisionError` in ratio | zero denominator | validate count before constructing Fraction; define undefined policy |
| `TypeError` from Decimal + float | incompatible arithmetic | maintain homogeneous numeric representation; deliberate conversion only |
| JSON serialization fails | unsupported Python type | encode exact amounts as strings, rational pair as integers |
| Module has no expected `sqrt` attribute | local script shadows module | inspect `math.__file__` where available; rename scratch module |
| Tests pass under normal mode but not `-O` | assertions used as validation | use explicit conditional checks and exceptions |

Debugging workflow: reproduce on the smallest synthetic fixture; identify the intended exact or approximate value and unit; inspect `type`, `repr`, `as_integer_ratio` or `as_tuple`; inspect context and flags where applicable; compare with an independently worked value; identify the first representation-changing operation; fix that boundary; run positive and negative regression cases. Do not solve a precision problem by indiscriminately increasing precision or tolerance. Distinguish incorrect representation from a correct calculation using the wrong policy.

## 14. Engineering applications, architecture and trade-offs

### 14.1 Selecting a tool in real systems

| Engineering area | Representative use | Correctness and design boundary |
|---|---|---|
| Backend and payment services | integer minor units or Decimal monetary amounts | currency, scale, rounding stage, conservation; real regulatory rules outside this lesson |
| Data engineering | validate numeric columns, normalize units, reject nonfinite metrics | schema and rejection accounting before aggregation |
| DevOps/SRE | finite error rates, duration statistics, resource usage | choose clock in next lesson, keep exact counts, aggregate ratios correctly |
| ML engineering | norms, distances, metric comparison, stable logarithmic functions | define tolerances and missing values; vectorized arrays and numerical linear algebra deferred |
| MLOps | model monitoring and quality gates | metric definition and acceptable error; avoid accidental rounding before a decision |
| GenAI and agentic systems | exact token counts, cost estimation, success ratio, rate-budget comparison | integer counters and decimal price inputs, explicit billing policy; token estimation and API governance deferred |
| AI infrastructure | compute/bandwidth usage and unit conversion | preserve integer bytes and counters, distinguish measured rates from exact accounting |

A standard-library utility is enough for small scalar calculations, exact business rules and independent reference tests. For massive vectors, matrix operations, GPU training or specialized statistical analysis, later curricula introduce dedicated tools. Do not turn every floating-point ML computation into Decimal: representation, vectorization, throughput, memory and algorithmic accuracy have different trade-offs. Conversely, do not choose float for monetary invariants merely because it is commonly faster.

### 14.2 Complexity and resources

Use `n` for the number of input values and `b` for a bound on operand bit length or decimal digits, as appropriate. Fixed-size scalar float operations usually have small fixed resource requirements, but actual math-library performance is not a language-level timing guarantee. Arbitrary-precision integer, Decimal and Fraction costs depend on magnitude, precision and operation. Do not describe arbitrary-precision operations as constant-time in operand size. A loop over n bounded scalar inputs is O(n) iterations; sum in a fixed bounded accumulator can use O(1) extra state (excluding input). A Fraction accumulator can grow with n and b; `fsum` uses intermediate partials, not simply a single accumulator. Sorting n values has its own time and space costs from earlier modules. `factorial`, `comb`, `perm`, huge exponents and conversion of giant strings can produce enormous outputs even when there is only one input; enforce practical domain bounds.

The guided toolkit validates scalar sizes before parsing; each result has bounded size, so it performs a constant number of bounded operations per invocation. M01 uses bounded sets/lists and materialized input. These are analytical descriptions, not measured performance claims. Compare alternatives with fair inputs and actual measurements only after the next clock lesson and Module 21 profiling. Memory safety also depends on I/O framing, input limits, intermediate values and downstream serialization, not just the selected numeric type.

### 14.3 Version, environment and interoperability checklist

- Python 3.13 is the teaching baseline, not a claim about the latest release. `isclose` and integer `gcd` arrived in 3.5; `isqrt`, `dist`, `prod`, `comb`, `perm` in 3.8; `lcm`, `ulp`, `nextafter` in 3.9; `cbrt` and `exp2` in 3.11; `fma` in 3.13. `sum` floating behavior improved in 3.12; `nextafter` gained a `steps` argument in 3.12. Check the actual supported versions before using features.
- Fraction accepts float and Decimal directly since 3.2. Formatting support expanded in 3.12 and 3.13; this lesson does not use newer formatting-dependent features. Do not assume newer 3.14 APIs are available.
- Decimal and Fraction are standard library. CPython may use optimized implementation components, but do not assume identical internal performance on all Python implementations. Float format and underlying math library can affect last-bit outcomes. Validate on each supported OS and interpreter; exact Decimal/Fraction oracles use explicit context and bounded exact inputs.
- Locale-specific money and sensor text (commas, localized digit glyphs, thousands separators) requires a separate agreed adapter. The exercises deliberately use ASCII with a dot; rejecting unsupported formats is preferable to guessing. Document wire units, numeric types, finite-value policy, precision and output grammar.
- No cross-platform performance or reproducibility promise follows from one successful local run. Cross-check actual version, float details and context; never change machine-wide settings to force a lesson result.

## 15. Independent assessment

Attempt these without reading the lesson again or using AI. Give a short explanation and a worked result where relevant. The guided examples provide reference principles for later self-review; no independent answer key or solution is provided here.

1. Explain why 0.125 has a terminating binary expansion but 0.1 does not. Show the denominators in lowest terms.
2. Distinguish precision, accuracy, scale and rounding with a single sensor and a money example.
3. Why does converting an already parsed binary float to Decimal not restore the intended original text? Demonstrate with two input forms.
4. Predict `floor(-4.2)`, `ceil(-4.2)` and `trunc(-4.2)`. Explain the different rounding directions.
5. Choose `sqrt` or `isqrt` to verify a perfect square of a large integer; justify the type and domain checks.
6. Why might `log1p(x)` be more accurate than `log(1+x)` for very small x?
7. For 20 and 20.06, `rel_tol=0`, `abs_tol=0.05`, predict the comparison. Why does the reference near zero need special care?
8. Explain why approximate equality is not suitable as a dictionary-key equivalence relation. Construct a non-transitive triple.
9. Why can NaN bypass a range-only check? Demonstrate a safe check for a valid finite float.
10. With Decimal precision 4, distinguish constructing `'12345'` from adding zero to it. What happens to significant digits?
11. Compute half-even and half-up quantization of `Decimal('3.045')` to scale 2. Why does the rounding stage matter?
12. Explain why quantizing to `Decimal('0.05')` is not the same as rounding to a multiple of five cents.
13. Explain the difference between the `Rounded` and `Inexact` signals, flags and traps. Design one input where only Rounded is set.
14. Explain how `localcontext` protects a caller and how you would verify restoration after an exception.
15. Reduce `18/-24`, add 1/6 and 1/3, and explain exact Fraction comparison. Why is zero denominator invalid?
16. Why does `limit_denominator` not prove an underlying measurement is an exact ratio? Give a case where approximation is useful.
17. Explain why a success rate of 1/3 should not be rounded before an exact threshold decision. Design a counterexample.
18. Design an interoperable wire contract for a price, sensor measurement and exact rational ratio; include units and rejection policies.
19. What is the difference between O(n) scalar operations and actual arbitrary-precision cost? Explain why input length matters.
20. Design independent tests for a price validator and a sensor comparison that would catch an AI-generated regression. Explain why a test passing is not sufficient if the oracle is wrong.

For retrieval practice, redo questions 1, 7, 11, 14, 17 and 20 after one day and after one week. Record the first incorrect reasoning step rather than memorizing the final value.

## 16. Evidence and mastery gate

### 16.1 Evidence record (learner fills in; not fabricated)

| Field | Record your actual evidence |
|---|---|
| Lesson version / filename | |
| Python interpreter / OS / `sys.float_info` | |
| Dependency versions | Standard library; Python version is the baseline |
| Fixture and unit contract | |
| Rounding stage, mode, precision, tolerances and bounds | |
| Commands run (normal / optimized) | |
| Manual expected result and actual output | |
| Test methods and edge cases; observed pass/fail | |
| Independently discovered defect / repair / regression | |
| Context restoration observation | |
| AI usage and review evidence | |
| Unverified behavior / cross-platform limitations | |
| Status (not started / in progress / blocked / passed with evidence) | |

Keep sensitive data out of transcripts. Save expected and actual results separately; distinguish theoretical calculations from observations. Record only observed timings if you later benchmark; this lesson does not establish performance measurements.

### 16.2 Mandatory mastery checks

- [ ] Explain binary vs decimal vs rational representation, including stored value versus displayed value, with two independently worked examples.
- [ ] Use `math.sqrt`, `isfinite`, `isclose` and `fsum` correctly; reproduce finite/domain and near-zero cases.
- [ ] Select a meaningful tolerance and show why tolerance is not used for exact money or exact threshold decisions.
- [ ] Construct Decimal from text; verify two rounding modes, per-line versus aggregate rounding, exact scale and precision sufficiency.
- [ ] Demonstrate flag/trap behavior and context restoration after ordinary failure; prove caller context is unchanged.
- [ ] Construct normalized Fraction values, test zero denominator, and explain exact comparison and bounded approximation.
- [ ] Complete G01, all three independent implementation exercises and the bug investigation; run tests in normal and optimized mode and record evidence.
- [ ] Complete M01 with all acceptance cases, including the held-out duplicate policy test, accounting reconciliation and independent defense.
- [ ] Answer the assessment; correct every missed foundational or safety-critical question; achieve at least 16/20 correct on an unaided retry (proposed local learning target, not a replacement for stage governance).
- [ ] Independently explain the time and memory bounds, input restrictions, version dependencies, and three real engineering applications.

Critical failures (bad price accepted, nonfinite sensor accepted, ratio constructed with invalid denominator, wrong rounding stage, hidden context mutation, missing error accounting or unsupported learner evidence) block mastery regardless of aggregate score. For a failed check, return to the relevant section, reproduce the smallest case, correct it, rerun regression tests and defend the reasoning without AI. Mark blocked if evidence or prerequisites are missing; no time spent or completed reading alone counts as mastery.

### 16.3 AI-assisted verification protocol

Attempt independent exercises before consulting AI. Ask AI to review a specific contract or propose edge cases rather than writing the entire solution. Compare claims with the documented API, hand calculations and executed tests. Retain original tests; never delete a failure or relax a tolerance just to achieve green results. Keep a holdout fixture that the coding assistant did not design, and test it after each change. Deliberately mutate a scratch rounding policy or finite check and prove a test fails. Restore the implementation and rerun all cases. Explain every change, then implement a fresh variant without AI. Reject any generated dependency or API that you cannot verify. Do not expose secrets or business records to an external tool.

## 17. Curriculum handoff

The current topic equips you with numerical representation choices for the Standard Library File and Time Toolkit project, particularly exact metadata counts, conversion policies and defensible calculations. The next scheduled file is [05-time-monotonic-perf-counter-and-duration-measurement.md](05-time-monotonic-perf-counter-and-duration-measurement.md). It will distinguish elapsed duration and wall-clock timestamps and cover timing APIs. Later [13-random-and-statistics.md](13-random-and-statistics.md) will cover pseudorandom sampling and descriptive statistics. Those lessons are not part of this file. Keep the exact integer timestamp policy from [01-datetime-timezones-and-timestamps.md](01-datetime-timezones-and-timestamps.md). The module project brief is [01-standard-library-file-and-time-toolkit.md](../Projects/01-standard-library-file-and-time-toolkit.md). Links to scheduled future files are curriculum navigation, not claims that the files already exist or have been approved.

Proceed with the next lesson only after your relevant learning and curriculum governance requirements are satisfied.
