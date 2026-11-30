# 08 — Fixed-Point and Floating-Point Representation

**Version:** 1.0  
**Level:** Complete beginner — Stage 0, lesson 08  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `02-Number-Systems-and-Digital-Data-Representation/`  
**File:** `08-fixed-point-and-floating-point-representation.md`

This lesson is a self-study resource. All example inputs, expected results and engineering scenarios are synthetic or mathematical, not observations from your computer. Record your own workings in `learning-notes.md`.

## 1. Introduction — how can bits represent fractions?

In the preceding lessons, you learned to interpret a sequence of bits as an unsigned or signed integer. But many quantities are not whole numbers: a temperature may be 21.75 degrees, a distance may be 0.125 metres, and a model parameter may have a value between zero and one. How can a finite sequence of 0s and 1s describe such values?

Consider the integer 275. If a contract says each unit means one hundredth of a metre, it represents 2.75 metres. Nothing about the underlying integer bits reveals the scale by itself. We need an interpretation rule shared by the writer and reader.

Two important approaches are:

- **Fixed-point:** the scale is declared for the representation and remains the same for values in that format.
- **Floating-point:** the representation includes an exponent that can vary between values, allowing their scales to differ.

Both approaches use a finite number of bits. Neither can represent every real number exactly. The central engineering question is not merely whether a value can be stored, but whether it can be stored within the permitted range and error tolerance.

## 2. Learning objectives and scope

After studying and practising, independently:

1. Explain fractional place values and evaluate binary fractions by hand.
2. Convert decimal fractions into binary by repeated multiplication, including nonterminating cases.
3. Explain why a fraction in lowest terms terminates in binary exactly when its denominator is a power of two.
4. Encode and decode unsigned and signed two's-complement fixed-point patterns under a declared contract.
5. Derive the fixed-point minimum, maximum and resolution from the total width, fractional width and signedness.
6. Distinguish exact representation, rounding, truncation, range rejection and signed numerical error.
7. Explain decimal and binary scientific notation and normalize nonzero binary magnitudes.
8. Compare constant fixed-point spacing with the scale-dependent spacing of a simple normalized floating-point model.
9. Verify calculations independently and meet the fresh mastery gate.

| Depth | Coverage |
|---|---|
| M — master independently now | Binary fractions, scaled integers, range and step, rounding error, out-of-range decisions, basic normalization and verification |
| I — introductory understanding | Floating-point sign, significand, exponent, uneven spacing, engineering applications |
| D — deferred | IEEE 754 field layouts, exponent bias, special encodings and detailed rounding (lesson 09); circuit implementation; language-specific numeric behavior; fixed-point multiplication algorithms; numerical analysis and quantization implementation |

No programming, GPU, cloud service, advanced algebra or calculus is required. Do not interpret the examples as a complete floating-point standard or as specifications of any particular processor.

## 3. Prerequisites and readiness diagnostic

Reuse the actual evidence from lessons 01–07. In particular, recall place values and powers (01), base conversions (02), width (03), unsigned ranges (05), signed two's complement (06) and the distinction between exact and stored results (07). Basic fractions and decimal arithmetic from Stage 0 are required. The storage units in lesson 04 remain useful for engineering examples.

Attempt these without viewing the answers.

| ID | Readiness question |
|---|---|
| R1 | Evaluate `2^0`, `2^3`, `2^4`. |
| R2 | Express `1/2`, `1/4`, `1/8`, `1/16` in decimal. |
| R3 | Convert decimal 13 to binary. |
| R4 | Interpret `00101100` as unsigned8. |
| R5 | State the unsigned8 and signed8 two's-complement ranges. |
| R6 | Decode `11110100` as signed8. |
| R7 | Explain why a 9-bit exact unsigned result might not fit an 8-bit field. |
| R8 | Calculate `3/4 + 1/8` and `2.75 × 16`. |

**Readiness answers — open after attempting:** R1: 1, 8, 16. R2: 0.5, 0.25, 0.125, 0.0625. R3: `1101`. R4: 44. R5: 0 to 255 and -128 to 127. R6: 244 - 256 = -12. R7: unsigned8 permits only 0 to 255; a value requiring nine bits exceeds that range. R8: 7/8 = 0.875 and 44.

If any required skill is not independent, review the relevant lesson and retry with new operands. Do not mark prior mastery based on reading this answer key. Record prerequisite status as pending if the evidence is unavailable.

## 4. Fundamental terminology and notation

| Term or symbol | Meaning in this lesson |
|---|---|
| `(101.01)_2` | A base-two numeral; the subscript identifies its base |
| Binary point | Written separator between integer and fractional positions, not an additional stored bit |
| `2^k` | Two raised to the power k; `2^-k = 1/2^k` for positive k |
| `n` | Total declared number of stored bits |
| `f` | Number of fractional positions in the binary fixed-point model; here an integer from 0 to n |
| `I` | Integer obtained by interpreting the stored bits as declared unsigned or signed two's complement |
| `x` | Intended mathematical quantity |
| `x_hat` | Reconstructed or stored numerical value |
| `Delta` | Positive spacing between adjacent fixed-point values, also called the step or resolution |
| `e` | Mathematical exponent in scientific notation; not an IEEE exponent field in this lesson |
| `q` | Positive significand, the significant digits of a normalized magnitude |
| `p` | Total significant binary digits in the illustrative floating-point model, including the leading 1 |
| `epsilon` | Signed representation error, `x_hat - x` |
| `abs(epsilon)` | Absolute error, magnitude of the signed error |
| `≈` | Approximate equality; not exact equality |
| `0x` | Written hexadecimal prefix, not part of the stored digits |

Use `^` as exponentiation in this document, not as a programming operator. For fixed-point, `f` is a count of fractional positions, not the scale itself. The scale is `2^-f`. In floating-point notation, the significand is not the exponent. Precision, resolution, accuracy and range are related but distinct concepts.

## 5. Binary fractions — mathematical foundations

### 5.1 Negative powers and fractional place values

In decimal, moving one position right divides the positional weight by ten. In binary, moving right divides it by two. Positions immediately after the binary point therefore carry negative powers of two.

| Position | 3 | 2 | 1 | 0 | -1 | -2 | -3 | -4 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Weight | 8 | 4 | 2 | 1 | 1/2 | 1/4 | 1/8 | 1/16 |
| Decimal weight | 8 | 4 | 2 | 1 | 0.5 | 0.25 | 0.125 | 0.0625 |

For an ordinary nonnegative binary numeral with integer digits and fractional digits, multiply every digit by its positional weight and add the contributions. A zero digit contributes zero. Negative exponents describe fractions, not negative numerical values.

For example, `2^-3 = 1/2^3 = 1/8 = 0.125`. This is a positive number even though the exponent is negative.

### 5.2 Worked example — binary to decimal

```text
Binary numeral:     1  0 . 1    0    1
Position:           1  0  -1   -2   -3
Weight:             2  1   1/2  1/4  1/8
Contribution:       2  0   1/2   0   1/8
```

Evaluate `(10.101)_2`:

1. Integer portion: `1 × 2 + 0 × 1 = 2`.
2. Fractional portion: `1 × 1/2 + 0 × 1/4 + 1 × 1/8 = 4/8 + 0 + 1/8 = 5/8`.
3. Combine: `2 + 5/8 = 2.625`.

An independent method removes the written point temporarily. The resulting integer `10101` is 21. The original has three fractional positions; divide by `2^3 = 8`. Therefore `21/8 = 2.625`.

This follows because shifting the point three positions to the right multiplies the value by eight. Dividing by eight restores the original value.

### 5.3 More examples and point placement

| Binary numeral | Positional calculation | Exact decimal value |
|---|---|---:|
| `0.1` | 1/2 | 0.5 |
| `0.01` | 1/4 | 0.25 |
| `0.001` | 1/8 | 0.125 |
| `1.011` | 1 + 1/4 + 1/8 | 1.375 |
| `11.001` | 2 + 1 + 1/8 | 3.125 |
| `0.1101` | 1/2 + 1/4 + 1/16 | 0.8125 |

Appending a zero on the right of a fractional numeral does not change its value: `0.1 = 0.10` in base two. Inserting a zero immediately after the point shifts the existing fractional weights: `0.01` is half of `0.1`. Do not confuse these operations. Writing more zeros may still communicate a declared display precision or width even when the mathematical value is unchanged.

## 6. Decimal fractions to binary — repeated multiplication

### 6.1 The method

For a nonnegative quantity, separate the integer part from its fractional remainder. Convert the integer part using lesson 02. For the fraction, begin with a remainder `r` satisfying `0 <= r < 1`.

1. Multiply the current fractional remainder by 2.
2. Extract the whole-number part (either 0 or 1) as the next binary fractional digit.
3. Keep only the fractional remainder of the product.
4. Repeat with that remainder. Stop if it becomes zero. If the remainder repeats, the expansion repeats; if only a finite number of digits is permitted, apply the declared precision and rounding rule rather than claim exactness.

Read the digits in the order generated, from first to last. Unlike integer conversion by division, there is no reversal.

**Why it works:** each multiplication brings the next binary fractional digit into the units position. If `2r = d + r_new`, then `r = d/2 + r_new/2`. Applying the same identity again gives the next contribution at weight `1/4`. Repeating k times gives the first k fractional digits and a remaining contribution `r_remaining / 2^k`. This explains both the algorithm and the effect of stopping early.

### 6.2 Worked example — 0.625

| Step | Current remainder | Multiply by 2 | Output digit | New remainder |
|---:|---:|---:|---:|---:|
| 1 | 0.625 | 1.25 | 1 | 0.25 |
| 2 | 0.25 | 0.5 | 0 | 0.5 |
| 3 | 0.5 | 1.0 | 1 | 0 |

The expansion terminates. The answer is `(0.101)_2`. Verify: `1/2 + 1/8 = 5/8 = 0.625`.

### 6.3 Worked example — 5.625

Convert 5 by division: `5 = 2×2 + 1`, `2 = 2×1 + 0`, `1 = 2×0 + 1`. Read those remainders backward: `101`.

The fractional part 0.625 gives `.101` from the preceding trace. Combine to obtain `(101.101)_2`. Check: `4 + 1 + 1/2 + 1/8 = 5.625`.

For a negative mathematical quantity, you can convert its positive magnitude and write a minus sign on paper. This is not yet a stored signed bit pattern. The encoding contract must specify how negative values are stored; see Section 8.

### 6.4 Worked example — 0.8125

| Step | Current remainder | Multiply by 2 | Output digit | New remainder |
|---:|---:|---:|---:|---:|
| 1 | 0.8125 | 1.625 | 1 | 0.625 |
| 2 | 0.625 | 1.25 | 1 | 0.25 |
| 3 | 0.25 | 0.5 | 0 | 0.5 |
| 4 | 0.5 | 1.0 | 1 | 0 |

Read `0.1101`. Independently, `8/16 + 4/16 + 0/16 + 1/16 = 13/16 = 0.8125`.

## 7. Terminating and nonterminating representations

### 7.1 Why some decimal fractions cannot terminate in binary

A rational number is a number expressible as a ratio of two integers with a nonzero denominator. To write a fraction in lowest terms, remove all common integer factors from its numerator and denominator. For example, `6/8 = 3/4`.

A finite binary fractional numeral with k places can always be expressed as an integer divided by `2^k`. After reducing this fraction, its denominator must still be a power of two (possibly 1). Conversely, if the reduced denominator is `2^k`, convert the numerator to binary and locate the binary point k places from the right, inserting leading zeros if necessary. This gives a finite expansion. The sign and whole-number portion do not change this condition.

Therefore, a rational number terminates in binary if and only if its denominator in lowest terms is a power of two.

| Decimal quantity | Reduced fraction | Denominator | Finite binary expansion? |
|---|---|---:|---|
| 0.125 | 1/8 | 8 | Yes |
| 0.75 | 3/4 | 4 | Yes |
| 0.2 | 1/5 | 5 | No |
| 0.1 | 1/10 | 10 | No |
| 1.5 | 3/2 | 2 | Yes |

This does not mean every terminating binary fraction fits a particular fixed-width format. The format must also have enough fractional positions and sufficient range.

### 7.2 Worked example — the recurring expansion of 0.1

| Step | Current remainder | Multiply by 2 | Digit | New remainder |
|---:|---:|---:|---:|---:|
| 1 | 0.1 | 0.2 | 0 | 0.2 |
| 2 | 0.2 | 0.4 | 0 | 0.4 |
| 3 | 0.4 | 0.8 | 0 | 0.8 |
| 4 | 0.8 | 1.6 | 1 | 0.6 |
| 5 | 0.6 | 1.2 | 1 | 0.2 |
| 6 | 0.2 | 0.4 | 0 | 0.4 |
| 7 | 0.4 | 0.8 | 0 | 0.8 |
| 8 | 0.8 | 1.6 | 1 | 0.6 |

The remainder 0.2 repeats after step 5, so the future digit sequence repeats. The infinite expansion is `0.0001100110011...` in binary. Keeping only the first four fractional digits gives `0.0001`, which equals 1/16 = 0.0625, not 0.1.

The omitted mathematical remainder is `0.6 / 16 = 0.0375`, so the exact value is `0.0625 + 0.0375 = 0.1`. This is a useful independent check. Rounding to the nearest four-fractional-bit value instead of truncating can produce a different result, as Section 10 demonstrates.

An ordinary calculator may display a rounded decimal result; its output alone is not proof of exact binary representation. Use reduced fractions and positional weights to establish exactness.

## 8. Fixed-point representation — the scaled-integer model

### 8.1 How fixed-point works internally

The representation contract defines the total bit width n, integer interpretation, and fractional count f. The stored bits encode an integer I under that interpretation. The numerical value is then obtained by applying the declared scale.

```text
                FIXED-POINT CONTRACT
         width n | integer interpretation | f
                          |
Stored bit pattern ---> integer I ---> apply 2^-f ---> numerical value
                          |
                  unsigned or signed
```

Mathematically:

`x_hat = I × 2^-f = I / 2^f`

The point is not a bit. The scale can be known from a format definition, interface contract or associated metadata. The same raw pattern can have different values under different contracts. For this module use binary scales with `0 <= f <= n`; other fixed scales are possible, but are outside the computational scope here.

### 8.2 Worked unsigned example — encode 2.75

Contract: unsigned8, f=4, scale `1/16`. First compute the required integer: `2.75 × 16 = 44`. It is integral and lies in 0..255. Convert 44 to bits: `32 + 8 + 4 = 44`, yielding `00101100` or hex `2C`.

```text
Declared unsigned8, f=4
Bit position:    7  6  5  4 | 3    2    1    0
Stored bits:     0  0  1  0 | 1    1    0    0
Scaled weights:  8  4  2  1 | 1/2  1/4  1/8  1/16
Value:           0+ 0+ 2+ 0 + 1/2+ 1/4+ 0+   0 = 2.75
```

The vertical bar shows the conceptual point position, not a stored separator. Independently decode `2C` as `2×16 + 12 = 44`; divide by 16 to recover 2.75.

### 8.3 Worked signed example — decode `E8`

Contract: signed8 two's complement, f=4. Interpret the bits before applying the scale.

1. `E8` expands to `11101000`.
2. Unsigned interpretation U = `14×16 + 8 = 232`.
3. The leading bit is 1. Signed integer I = `232 - 256 = -24`.
4. Apply the scale: `-24 / 16 = -1.5`.

Independent verification by signed scaled weights:

```text
Stored bits:      1   1  1  0 | 1    0    0    0
Signed weights:  -8   4  2  1 | 1/2  1/4  1/8  1/16
Contributions:   -8 + 4+ 2+ 0 + 0.5+ 0+   0+   0 = -1.5
```

The highest bit has negative weight under this contract; it is not a detachable sign followed by magnitude. When using two's complement, decode the integer as in lesson 06, then scale.

### 8.4 Worked signed encoding — -2.375

Contract: signed8, f=3, scale `1/8`. Required I = `-2.375 × 8 = -19`, which lies in -128..127. Encode by `256 - 19 = 237`, or `ED` = `11101101`. Verify: `237 - 256 = -19`, then `-19/8 = -2.375`. The eight-bit representation has no separate stored minus sign.

### 8.5 Why the scale must be recorded

| Raw code | Integer contract | Fractional count f | Reconstructed value |
|---|---|---:|---:|
| `E8` | unsigned8 | 4 | 14.5 |
| `E8` | signed8 two's complement | 4 | -1.5 |
| `E8` | signed8 two's complement | 3 | -3 |
| `E8` | signed8 two's complement | 0 | -24 |
| `2C` | unsigned8 | 4 | 2.75 |
| `2C` | unsigned8 | 3 | 5.5 |

If the contract is missing, report the raw code and possible interpretations instead of guessing the intended quantity. Byte order for multibyte encodings belongs to lesson 11; the displayed bit strings here are logical high-to-low representations.

## 9. Fixed-point ranges and resolution

### 9.1 Derive the formulas from integer ranges

Adjacent integers differ by one. Multiplying every integer by a positive scale makes adjacent reconstructed values differ by exactly that scale. Therefore:

`Delta = 2^-f`

An unsigned n-bit integer spans 0 through `2^n - 1`. Scale both endpoints:

`unsigned minimum = 0`

`unsigned maximum = (2^n - 1) × 2^-f`

A signed n-bit two's-complement integer spans `-2^(n-1)` through `2^(n-1) - 1`. Scale both endpoints:

`signed minimum = -2^(n-1) × 2^-f`

`signed maximum = (2^(n-1) - 1) × 2^-f`

There are `2^n` distinct values in either ordinary fixed-point mapping, because the scale is positive and no two distinct integers map to the same quantity. Application formats can still reserve certain codes.

### 9.2 Derivation for unsigned8 and signed8, f=4

For both contracts, `2^4 = 16`; therefore `Delta = 1/16 = 0.0625`.

Unsigned minimum: `0/16 = 0`. Unsigned maximum: `255/16 = 15.9375`.

Signed minimum: `-128/16 = -8`. Signed maximum: `127/16 = 7.9375`.

The endpoints follow the integer interpretations, not the number of digits displayed after the decimal point. A signed format does not gain a positive endpoint by sacrificing the negative one: its two's-complement asymmetry remains.

| Contract | Minimum | Maximum | Step |
|---|---:|---:|---:|
| unsigned8, f=0 | 0 | 255 | 1 |
| unsigned8, f=3 | 0 | 31.875 | 0.125 |
| unsigned8, f=4 | 0 | 15.9375 | 0.0625 |
| unsigned8, f=6 | 0 | 3.984375 | 0.015625 |
| signed8, f=0 | -128 | 127 | 1 |
| signed8, f=3 | -16 | 15.875 | 0.125 |
| signed8, f=4 | -8 | 7.9375 | 0.0625 |
| signed8, f=6 | -2 | 1.984375 | 0.015625 |

### 9.3 Visualize constant spacing

For unsigned4, f=2, the scale is `1/4` and the range is 0..3.75. The first few values are:

```text
Value:     0      0.25    0.50    0.75    1.00    1.25 ...
           |-------|-------|-------|-------|-------|
Raw code: 0000    0001    0010    0011    0100    0101
                each adjacent gap is 0.25
```

The picture is a teaching model, not a physical memory layout. The number of steps from the minimum to maximum is 15, whereas the number of values is 16 (both endpoints are included).

### 9.4 Choosing a suitable format

At a constant width, raising f divides the step and both endpoint magnitudes by powers of two; the representable interval shrinks. Lowering f increases the range but makes the spacing coarser. If width is increased while f remains constant, the range grows but resolution does not improve. If width and f are both increased, the trade-off depends on how they are changed.

Suppose an unsigned sensor field must cover 0 through 12 units with step no greater than 0.1 unit, using 8 bits.

- f=3 gives step 0.125, too coarse, although its maximum is 31.875.
- f=4 gives step 0.0625 and maximum 15.9375: both requirements are met.
- f=5 gives step 0.03125 but maximum `255/32 = 7.96875`: too small.

The f=4 contract satisfies these stated range and resolution requirements; it does not prove the sensor is accurate or every possible input is exactly representable. To cover intermediate values, a rounding rule and maximum acceptable error must also be specified.

## 10. Exact encoding, rounding and representation error

### 10.1 Define the policy before encoding

For a target x, the ideal stored integer is `x × 2^f`. If this is an integer inside the allowed integer range, exact encoding is possible. Otherwise, decide according to the application contract.

For the exercises in this lesson, use the following default policy unless stated otherwise:

- Reject any intended input outside the declared reconstructed range, even if rounding might move it inside.
- For exact-only encoding, reject a noninteger ideal stored integer.
- When approximation is allowed, round the ideal stored integer to nearest; for ties, choose the even integer. If truncation toward zero is explicitly requested, discard the fractional part toward zero instead.
- Check the resulting integer is still in range before encoding. Do not silently wrap or saturate.

This is an authored exercise policy, not a universal language or hardware rule. Saturation (clamping to an endpoint), modular wrapping, or reporting an error are different choices; a specific application might adopt any of these with explicit requirements. A rejected input has no accepted stored value or representation error under this policy.

### 10.2 Worked example — nearest rounding of 0.1

Contract: unsigned8, f=4, nearest rounding (ties to even). The value lies within 0..15.9375.

1. Ideal I = `0.1 × 16 = 1.6`.
2. Adjacent integers 1 and 2 differ from 1.6 by 0.6 and 0.4 respectively. Choose 2.
3. I=2 fits; store `00000010` (`02`).
4. Reconstruct `x_hat = 2/16 = 0.125`.
5. Signed error = `0.125 - 0.1 = +0.025`. Absolute error = 0.025.

With truncation toward zero, I=1, code `01`, reconstructed value `0.0625` and signed error `0.0625 - 0.1 = -0.0375`. Neither result equals the intended input. The nearest result is closer for this example.

```text
Representable values:  0.0625           0.125
                          |---------------|
                                     ^
                                    0.1
                    distance 0.0375 | 0.025
```

The diagram is schematic; the exact distances are given numerically.

### 10.3 Ties and negative truncation

A tie occurs when the ideal integer is exactly halfway between two integers. Under nearest-even, select the even candidate, whether positive or negative.

| Input | Contract | Ideal I | Nearest-even I | Reconstructed value | Signed error |
|---|---|---:|---:|---:|---:|
| 0.15625 | unsigned8, f=4 | 2.5 | 2 | 0.125 | -0.03125 |
| 0.21875 | unsigned8, f=4 | 3.5 | 4 | 0.25 | +0.03125 |
| -0.15625 | signed8, f=4 | -2.5 | -2 | -0.125 | +0.03125 |
| -0.21875 | signed8, f=4 | -3.5 | -4 | -0.25 | -0.03125 |

Truncation toward zero maps -2.5 to -2. Rounding downward to the next smaller integer would map -2.5 to -3. They are not the same rule. For example, with signed8, f=3, input -0.2 has ideal I=-1.6. Truncation gives I=-1, reconstructed -0.125, error +0.075; nearest gives I=-2, reconstructed -0.25, error -0.05.

### 10.4 Error bound and what it means

When a value lies in the representable interval and is rounded to the nearest fixed-point grid point, the maximum absolute representation error is half the step. Between adjacent values, the midpoint is half the step from each; elsewhere the nearer endpoint is less than half a step away.

`abs(epsilon) <= Delta/2` (under nearest rounding inside the stated interval).

For f=4, the step is 0.0625 and half the step is 0.03125. The 0.1 example's error magnitude, 0.025, satisfies this bound. This is a bound on one encoding operation, not on all future arithmetic or on the accuracy of a measuring instrument. Input noise, previous errors, repeated operations and overflow can change total error. Relative error divides absolute error by the magnitude of a nonzero intended value; near zero it may be large even for a small absolute error. Detailed numerical error propagation is deferred.

Here, **quantization error** means the discrepancy caused by choosing a representable grid value instead of an arbitrary input. This introductory usage does not implement an ML quantization algorithm.

### 10.5 Out-of-range and exact-only examples

| Target and contract | Decision | Explanation |
|---|---|---|
| 16, unsigned8 f=4 | Reject | Required I=256 exceeds 255 |
| -8, signed8 f=4 | Accept exactly | I=-128, pattern `80`, valid lower endpoint |
| 8, signed8 f=4 | Reject | Required I=128 exceeds 127 |
| -0.0625, unsigned8 f=4 | Reject | Negative target is below zero |
| 0.1, unsigned8 f=4, exact-only | Reject | I=1.6 is not integral |
| 15.95, unsigned8 f=4, nearest | Reject | The intended input exceeds 15.9375 under the stated strict policy |

A fixed-width remainder after discarding high bits may be a valid code for a different quantity, not proof of a successful conversion. Preserve the intended value, the contract and the reason for rejection.

## 11. Same-scale fixed-point arithmetic — limited introduction

When two operands use the same scale, their exact mathematical sum is `(I_A + I_B) × 2^-f`, because both terms share a factor. A wider intermediate may be required. Check the intended result against the target range before retaining any fixed-width result. If the inputs already contain approximation errors, exact arithmetic on their stored integers cannot recover the lost information.

**Example:** unsigned8, f=4. `1.25` is `20/16` (hex `14`); `2.5` is `40/16` (hex `28`). Sum of stored integers = 60, within range. Hex `3C` represents `60/16 = 3.75`. Verify by adding the mathematical quantities independently.

**Boundary example:** unsigned8, f=4. The values 10 and 6 have stored integers 160 and 96. Their exact sum is 256 in integer units, or 16 after scaling. This is beyond the maximum 15.9375. If the application retains only eight low bits, the code becomes `00`, representing 0; that is not the exact answer. Under the exercise policy, reject or use an explicitly declared wider destination. An unsigned9 destination with the same f can hold I=256, representing 16 exactly.

Different scales cannot be added blindly. For example, integer 4 at scale 1/2 means 2, whereas integer 4 at scale 1/4 means 1. Adding the raw integers gives 8, but no correct physical result can be inferred without deciding the destination scale. First align units and scales explicitly. Multiplication changes the combined scale and may require a wider intermediate and rescaling; implementation is deferred to later mathematics and programming modules.

## 12. Scientific notation — from decimal to binary

### 12.1 Why scientific notation is useful

Scientific notation separates significant digits from the power that scales them. In decimal, 625 can be written as `6.25 × 10^2`, and 0.00625 as `6.25 × 10^-3`. The significand is 6.25 in both examples; the exponent changes the magnitude. A negative exponent reduces magnitude; it does not imply a negative quantity.

For a nonzero binary magnitude, normalized scientific notation has exactly one leading 1 before the binary point:

`x = sign × q × 2^e`, where `1 <= q < 2`.

Here `sign` is either +1 or -1, q is the positive binary significand, and e is an integer. This is a mathematical model of normalized binary values, not a field layout or an assertion that every number is exactly representable with a limited significand. Zero is handled separately; subnormal values in particular formats do not use the normal leading-one rule.

### 12.2 Normalize a value greater than one

Normalize `(110.1)_2`.

```text
Original:    110.1
Move point:   11.01      (one place left)
Move again:    1.101     (two places left)
Compensate:    1.101 × 2^2
```

Moving the point left twice divides the significand by four, so multiply it by four to preserve the original value. The original equals `4 + 2 + 1/2 = 6.5`. The normalized form equals `(1 + 1/2 + 0/4 + 1/8) × 4 = 1.625 × 4 = 6.5`.

### 12.3 Normalize a value less than one

Normalize `(0.011)_2`.

```text
Original:    0.011
Move point:  00.11       (one place right)
Move again:  001.1       (two places right; remove leading zeros)
Compensate:    1.1 × 2^-2
```

Moving the point right twice multiplies the significand by four, so multiply by one quarter to preserve the original. Check: `0.011` = `1/4 + 1/8 = 0.375`; `(1.1)_2 × 2^-2 = 1.5 × 0.25 = 0.375`.

### 12.4 Additional normalized values

| Original binary numeral | Normalized mathematical form | Exact decimal value |
|---|---|---:|
| `101.01` | `1.0101 × 2^2` | 5.25 |
| `0.00101` | `1.01 × 2^-3` | 0.15625 |
| `1.001` | `1.001 × 2^0` | 1.125 |
| `1000` | `1.0 × 2^3` | 8 |
| `-10.11` | `-1.011 × 2^1` | -2.75 |
| `0` | Separate zero case | 0 |

Do not manufacture a leading one for zero. For negative nonzero values normalize the magnitude, then retain the negative sign. Normalization changes notation, not value. A later representation step may round if the significand is too long or may reject if the exponent is unsupported.

## 13. Floating-point representation — conceptual model and precision

### 13.1 How floating-point differs internally

A floating-point format represents values using a sign, significant digits and an encoded exponent. Unlike a fixed-point contract, the exponent can vary with each floating-point datum.

```text
Conceptual components (not an actual bit allocation)
+-----------+----------------+----------------+
| Sign      | Exponent       | Significand    |
+-----------+----------------+----------------+
      |            |                |
      +------------+----------------+
                   |
        sign × significand × power of base
                   |
             numerical value
```

The diagram is conceptual: actual formats may store only part of a significand and derive other information from field rules. Lesson 09 defines the specific IEEE binary32 and binary64 layouts. Do not use this diagram to infer field widths, byte order, special codes or a physical circuit design.

### 13.2 A small illustrative floating-point model

To see why the spacing changes, consider a toy mathematical model with three significant binary digits (p=3, including the leading 1) and allowed exponents -2, -1, 0, 1 and 2. Use positive normal values only for this table; zero, negative values and special encodings are not part of its tabulated positive set. This is not an IEEE format or a proposed binary layout.

The possible significands are `1.00`, `1.01`, `1.10` and `1.11`, corresponding to 1, 1.25, 1.5 and 1.75. Multiply each by the same exponent-dependent scale.

| Exponent e | `1.00 × 2^e` | `1.01 × 2^e` | `1.10 × 2^e` | `1.11 × 2^e` | Step within row |
|---:|---:|---:|---:|---:|---:|
| -2 | 0.25 | 0.3125 | 0.375 | 0.4375 | 0.0625 |
| -1 | 0.5 | 0.625 | 0.75 | 0.875 | 0.125 |
| 0 | 1 | 1.25 | 1.5 | 1.75 | 0.25 |
| 1 | 2 | 2.5 | 3 | 3.5 | 0.5 |
| 2 | 4 | 5 | 6 | 7 | 1 |

At e=-2, adjacent values differ by 0.0625. At e=2, they differ by 1. The significand precision remains three binary digits, while the absolute spacing changes by a factor of 16 between those two rows. The 20 listed positive values have minimum 0.25 and maximum 7. No inference about the minimum positive IEEE value should be made from this toy model.

Within one exponent row the gap is `2^(e-(p-1))`, because the least significant retained significand digit has weight `2^-(p-1)` and the entire significand is scaled by `2^e`. This gives the formula for this normalized model, not a global uniform step across every possible floating-point value.

### 13.3 Example — normalization does not guarantee exact storage

Suppose the toy model needs to represent 1.375. It is `(1.011)_2` and already normalized, but requires four significant binary digits. Our toy model has three. Its nearest candidates are 1.25 (`1.01`) and 1.5 (`1.10`), both 0.125 away. If ties are resolved by choosing the candidate whose last retained significand bit is 0, choose 1.5. Signed error = `1.5 - 1.375 = +0.125`.

This illustrative nearest-even rule concerns the specified toy model and candidate pair. Exact IEEE rounding, overflow, underflow and special values belong to lesson 09. In particular, neither zero nor subnormals should be decoded using an assumed normal leading 1.

### 13.4 Distinguish range, resolution, precision and accuracy

| Property | Meaning | Example |
|---|---|---|
| Range | Supported magnitude interval or set | signed8 f=4 covers -8..7.9375 at discrete steps |
| Resolution / spacing | Gap between adjacent representable values | 0.0625 in that fixed-point format |
| Precision | Amount of significant information retained in the numerical representation | Three significant binary digits in the toy normalized model |
| Representation error | Difference between reconstructed and intended value | +0.025 for the rounded 0.1 example |
| Measurement accuracy | Agreement with the quantity actually being measured | Depends on instrument calibration, noise and other factors, not merely on bit width |

A smaller step does not prove better measurement accuracy. Floating-point can provide a wide magnitude range, but an exponent uses representational resources; no finite-width format can retain arbitrarily many significant digits. Reducing bit width may reduce range, precision or both depending on the chosen format and allocation. Fixed-point is not always more accurate, nor is floating-point always more accurate or faster: compare the particular formats, input range, error budget and implementation.

## 14. Engineering applications and design trade-offs

| Context | Relevance of this lesson | Boundary for later study |
|---|---|---|
| Software engineering | Exact scaled-integer storage can simplify some decimal-unit calculations, provided the decimal scale and rounding contract are explicit | Language numeric types, decimal libraries and overflow policies |
| Data engineering | A numeric schema must specify units, scale, precision and allowed range; a scale mismatch can silently change values | Serialization, database numeric types and schema enforcement |
| DevOps and SRE | Monitoring data may be rounded or converted by tools; distinguish reported precision from underlying measurement accuracy | Telemetry schemas and statistical analysis |
| Embedded systems and DSP (digital signal processing) | A bounded sensor value may be represented by a scaled integer with a known step | Hardware timing, saturation instructions and signal-processing mathematics |
| Machine Learning and Deep Learning | Model parameters and intermediate calculations need appropriate numerical formats; finite resolution can alter computations | Training stability, mixed precision, and empirical model evaluation |
| AI Infrastructure Engineering | Width and numerical format affect raw storage and possibly hardware support; correctness, accuracy, latency and cost must be measured separately | Accelerator formats, kernel implementations and benchmarking |

**Example — currency:** if a fictional ledger records 275 integer minor units and the unit contract is 100 minor units per major unit, the represented amount is 2.75 major units. This is a decimal-scaled integer, not necessarily the binary fixed-point format `I/2^f`. Currency rules and rounding depend on the application and jurisdiction. This example establishes the scaling principle only.

**Example — AI memory budgeting:** 2,048 independently allocated 16-bit numeric elements need `2,048 × 2 = 4,096 B = 4 KiB` of raw payload. At 32 bits they need `2,048 × 4 = 8,192 B = 8 KiB`. This is not a prediction of model memory, accuracy or throughput: metadata, alignment, activations, runtime allocation and other resources are excluded. Nor does a bit width specify the numerical representation by itself.

**Design sequence:** identify required magnitude and smallest useful difference; select candidate representations; calculate range and spacing; specify rounding and overflow rules; verify boundary values and representative inputs; only then compare implementation costs. For a real application validate error budgets and measurements separately. Do not claim an ML quantization implementation or a performance gain from these paper exercises.

## 15. Guided practical work — paper-based representation worksheet

### 15.1 Environment and safety

Use paper and pencil, a calculator if desired for a second check, or a disposable text document. No administrator privileges, unknown binary files, external downloads, code execution, sensitive information, paid services or system changes are needed. The following inputs are fictional. The expected answers are not actual learner observations. If a tool is unavailable, use exact rational arithmetic as the second method and record that no tool was used.

### 15.2 Activity A — binary fractions

Convert 0.5625 by repeated multiplication. Record each product, digit and remainder. Verify by expanding positional weights and by removing the point and dividing by a power of two.

| Step | Current remainder | Product | Digit | New remainder |
|---:|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |
| 4 | | | | |

**Expected result, after attempting:** products 1.125, 0.25, 0.5, 1.0; digits 1,0,0,1; final remainder 0. `0.1001` = `1/2 + 1/16 = 9/16 = 0.5625`. The point-free code `1001` gives integer 9, also confirming the value.

### 15.3 Activity B — fixed-point range and scale

Contract B: unsigned8, f=3. Calculate the step and range, encode 6.375 and decode hex `33`. Then change only f to 4 and decode the same raw pattern. Write a separate contract before each interpretation.

Expected: step 1/8 = 0.125, range 0..31.875; `6.375 × 8 = 51`; code `00110011` (`33`). At f=4, `51/16 = 3.1875`. The raw pattern did not change; the meaning did.

### 15.4 Activity C — signed decoding and error

Contract C: signed8, f=4. Decode `F4` using the signed-integer method, then verify by scaled positional weights. Encode 0.3 under nearest-even and calculate its error.

Expected: `F4` = unsigned 244; signed I = -12; value `-12/16 = -0.75`. The scaled signed weights give `-8 + 4 + 2 + 1 + 1/4 = -0.75`. For 0.3, ideal I=4.8; nearest I=5; code `05`; reconstructed `5/16 = 0.3125`, signed error +0.0125. The error is within half the step.

### 15.5 Activity D — normalization and representable spacing

Normalize `(1010.01)_2` and `(0.00011)_2`. Verify each using ordinary decimal values. Then calculate the gap from 0.3125 to 0.375 and from 5 to 6 in the toy model. Explain why the same significand precision permits different absolute gaps.

Expected: `1.01001 × 2^3` = 10.25; `1.1 × 2^-4` = 0.09375. The gaps are 0.0625 and 1, respectively; the exponent determines the scale of the least significant retained digit.

### 15.6 Evidence template

Copy the relevant entry template in `learning-notes.md` and supply your own results. Include the exact lesson filename, date, environment, input and source (synthetic), contract, all intermediate values, actual calculated result, independent method, expected answer, discrepancy, correction and fresh retest. If you draw a diagram, label bit positions, signedness and scale; do not present it as a real machine measurement.

| Record | Learner evidence location | Status |
|---|---|---|
| A — fraction conversion | | Not assessed |
| B — scale comparison | | Not assessed |
| C — signed decode and rounding | | Not assessed |
| D — normalization and spacing | | Not assessed |

Paper activities reinforce this lesson and are not substitutes for the module's guided lab, independent practice or project acceptance gates.

## 16. Common mistakes and troubleshooting

| Mistake | Why it is wrong | How to correct it |
|---|---|---|
| Treating `2^-3` as negative eight | A negative exponent denotes a reciprocal | Compute 1/8 |
| Reversing fractional output digits | Repeated multiplication produces the most significant fractional digit first | Record in generation order |
| Expecting every decimal fraction to terminate | Some reduced denominators have odd prime factors | Check lowest terms and detect repeating remainders |
| Storing the binary point as an extra bit | Its position is defined by the format | Declare n and f separately |
| Reading signed `E8` as unsigned | Signed interpretation changes I before scaling | Decode two's complement first |
| Dividing by f instead of `2^f` | f counts positions, not the scale factor | Derive scale from the power of two |
| Confusing step with maximum | Step is adjacent spacing; maximum is scaled endpoint | Calculate both separately |
| Assuming nearest is truncation | They can choose different stored integers | State the rounding policy and compare candidates |
| Ignoring a range violation because the code looks valid | A truncated code may represent a different value | Validate range before encoding |
| Using signed error with the opposite subtraction order | Sign convention must be consistent | Compute stored minus intended |
| Assuming normalized notation always fits | The format has finite significand and exponent capacity | Separate normalization from encoding |
| Applying normal leading 1 to zero | Normalization requires a nonzero magnitude | Handle zero separately |
| Assuming all floating-point values are equally spaced | Exponent changes the magnitude of the gap | Compare adjacent values within declared exponent rows |
| Treating an educational diagram as a hardware layout | It shows a logical representation contract | Use architecture documentation for actual bit/byte layout later |

If your answer disagrees with a calculator, first check base, width, signedness, scale and rounding mode. A calculator's decimal approximation can introduce apparent differences. Recompute using integer ratios and positional weights. If the discrepancy remains, mark the result unresolved; do not change an answer merely to match the key.

## 17. Independent practice exercises

Attempt these without the answer key. For each numeric case, show the intermediate steps, declare the representation contract where relevant, and verify using a second method. For rejected inputs, explain why no accepted code exists under the stated policy.

| ID | Question |
|---|---|
| P1 | Decode `101.011` in binary using positional weights. |
| P2 | Convert decimal 0.3125 to binary by repeated multiplication. |
| P3 | Convert decimal 7.1875 to binary, separating integer and fraction. |
| P4 | Does 3/20 terminate in binary? Explain using its denominator. |
| P5 | Does 6/48 terminate? Reduce it first and give the binary value. |
| P6 | Compute unsigned6 f=2 range and step. |
| P7 | Compute signed6 f=2 range and step. |
| P8 | Encode 3.25 as unsigned8 f=4; provide integer, bits and hex. |
| P9 | Encode -3.125 as signed8 f=3; provide integer, bits and hex. |
| P10 | Decode `D8` as signed8 f=4. |
| P11 | Decode `D8` as unsigned8 f=4 and explain the difference. |
| P12 | Round 0.35 with unsigned8 f=3, nearest-even. Report I, hex, reconstructed value and signed error. |
| P13 | Truncate -0.3 toward zero with signed8 f=4. Report I, hex, value and error. |
| P14 | Round 0.4375 with unsigned8 f=3, nearest-even. Explain the tie. |
| P15 | Can 8 be encoded as signed8 f=4? Why? |
| P16 | Add 3.5 and 1.25 using unsigned8 f=3, verifying with exact decimal arithmetic. |
| P17 | Normalize `10011.01` in binary. |
| P18 | Normalize `0.000101` in binary. |
| P19 | In the toy model of Section 13, compare the steps at e=-1 and e=1. |
| P20 | An 8-bit unsigned field must cover 0..20 with step no larger than 0.2. Does f=3 work? Does f=4? Explain. |

### Answer key — only after independent practice

| ID | Expected answer and key calculation |
|---|---|
| P1 | 4+1+1/4+1/8 = 5.375 |
| P2 | Products 0.625, 1.25, 0.5, 1.0; digits `0101`; `0.0101` = 5/16 |
| P3 | `111.0011`; 7+1/8+1/16 = 7.1875 |
| P4 | No; 3/20 is in lowest terms and 20 has factor 5 |
| P5 | 6/48=1/8; yes, `0.001` |
| P6 | 0..63/4 = 0..15.75; step 0.25 |
| P7 | -32/4..31/4 = -8..7.75; step 0.25 |
| P8 | I=52; `00110100`; hex `34` |
| P9 | I=-25; unsigned code 231; `11100111`; hex `E7` |
| P10 | U=216; I=216-256=-40; -40/16=-2.5 |
| P11 | I=216; 216/16=13.5; unsigned and signed interpret the highest bit differently |
| P12 | I=3 (ideal 2.8); hex `03`; 0.375; error +0.025 |
| P13 | I=-4 (ideal -4.8); hex `FC`; -0.25; error +0.05 |
| P14 | Ideal I=3.5; choose even 4; hex `04`; 0.5; error +0.0625 |
| P15 | No; I=128 exceeds signed8 maximum 127 |
| P16 | I_A=28, I_B=10; sum 38 (`26` hex), 38/8=4.75 |
| P17 | `1.001101 × 2^4`; original value 19.25 |
| P18 | `1.01 × 2^-4`; original value 0.078125 |
| P19 | 0.125 and 0.5; the second gap is four times larger |
| P20 | f=3 works (max 31.875, step 0.125); f=4 fails range (max 15.9375, step 0.0625) |

If you made an error, retain your original calculation, classify it and attempt a fresh variation. Do not count copied corrections as independent mastery.

## 18. Fresh mastery assessment and remediation

### 18.1 Independent assessment

This set uses different inputs from the guided and independent practice. Do not read the key until your first attempt has been recorded. Use paper calculations; a calculator is optional only for a secondary check. Explain the underlying rules rather than just giving numerical answers.

| Gate | ID | Required task |
|---|---|---|
| Fractional / scaled conversions (six cases) | M1 | Decode binary `11.1011` by positional expansion and point-free integer division. |
| | M2 | Convert decimal 0.6875 to binary; show all multiplication steps. |
| | M3 | Convert decimal 9.375 to binary, then verify exactly. |
| | M4 | Encode 2.875 as unsigned8 f=3; report I, binary, hex, range and step. |
| | M5 | Decode `E4` as signed8 f=3; show both signed-integer and scaled-weight verification. |
| | M6 | Encode -1.6875 as signed8 f=4; report I, binary, hex, range and step. |
| Out-of-range decision | M7 | Can 4.0 be encoded in unsigned6 f=4 under the strict range policy? Derive the endpoint and justify the decision. |
| Quantization-error explanation | M8 | Encode 0.45 in unsigned8 f=3 with nearest-even and with truncation toward zero. Give both reconstructed values, signed and absolute errors, and explain the nearest-error bound. |
| Normalization (two cases) | M9 | Normalize binary `1110.01` and verify its numerical value. |
| | M10 | Normalize binary `0.000011` and verify its numerical value. |

**Additional conceptual demonstration:** explain why 0.1 has no finite binary expansion, why a declared scale is necessary, why signed and unsigned fixed-point ranges differ, and why the normalized floating-point toy model has uneven spacing. State why zero is not normalized to a leading 1 and why the toy model is not an IEEE field layout.

### 18.2 Expected answers — open after recording the attempt

| ID | Expected independent result |
|---|---|
| M1 | `2 + 1 + 1/2 + 1/8 + 1/16 = 3.6875`; point-free `111011` = 59, 59/16 = 3.6875 |
| M2 | Products 1.375, 0.75, 1.5, 1.0; digits `1011`; `0.1011` = 11/16 = 0.6875 |
| M3 | `1001.011`; 8+1+1/4+1/8 = 9.375 |
| M4 | I=23; `00010111`, hex `17`; 23/8=2.875; range 0..31.875; step 0.125 |
| M5 | U=228; I=-28; -28/8=-3.5. Scaled weights: -16+8+4+0.5=-3.5 |
| M6 | I=-27; code U=229, `11100101`, hex `E5`; range -8..7.9375; step 0.0625; -27/16=-1.6875 |
| M7 | Reject: max=63/16=3.9375; required I=64 does not fit unsigned6 |
| M8 | Ideal I=3.6; nearest I=4, code `04`, value 0.5, signed error +0.05, absolute error 0.05; truncation I=3, code `03`, value 0.375, signed error -0.075, absolute error 0.075; half-step=0.0625, nearest bound satisfied |
| M9 | `1.11001 × 2^3`; original value 14.25 |
| M10 | `1.1 × 2^-5`; original value 0.046875 |

For M8, explain why the nearest value is closer and why the truncation error is not subject to the half-step nearest-rounding bound. As a self-check, create a new in-range input for which the rules agree and calculate both results independently.

### 18.3 Mastery record and criteria

Use the inherited scale: 0 = absent, incorrect or cannot explain; 1 = correct only with guidance or incomplete reasoning; 2 = independently correct, explained and reproducibly verified. All required rows must reach 2. Passing the lesson does not mean the module lab, project or final assessment is passed.

| Criterion | Required evidence for score 2 | Score | Evidence |
|---|---|---|---|
| A | Six fresh fractional/scaled conversions correct, with required ranges, step and second checks (M1–M6) | Not assessed | |
| B | Out-of-range decision before encoding, with derived endpoint (M7) | Not assessed | |
| C | Quantization error, nearest bound and distinction from truncation demonstrated, with independent self-check (M8) | Not assessed | |
| D | Two normalizations independently calculated and verified (M9–M10) | Not assessed | |
| E | Conceptual explanation of termination, scale, signedness, spacing and zero boundary | Not assessed | |
| F | Actual evidence, corrections, assumptions and safety accurately documented | Not assessed | |

**Completion:** all six conversions, the out-of-range decision, quantization-error explanation and both normalizations correct independently after remediation; all conceptual requirements demonstrated; safety and evidence integrity maintained. The numeric gate is derived from the module roadmap, not an external certification. No criterion is pre-passed.

### 18.4 Remediation procedure

1. Retain the original attempt, including errors. Mark the category: fractional powers, digit order, denominator, width, signedness, scaling, range, rounding, error sign, normalization, or evidence.
2. Return to the corresponding lesson section and reconstruct the rule in your own words.
3. Create or obtain a fresh problem with different values and the same intended difficulty. If a boundary was missed, include a valid endpoint and an invalid adjacent target. If rounding was missed, include a tie and a nontie.
4. Solve independently before checking, then verify using a second method (e.g., positional weights versus integer ratio).
5. Record the original discrepancy, explanation, fresh answer, verification and remaining uncertainty. Do not average away an incorrect required criterion or a safety/evidence failure.

If you cannot complete a fresh problem without guidance, keep the score at 0 or 1 as appropriate. Repeat only after reviewing the prerequisite. The separate module-level safety and evidence vetoes continue to apply.

## 19. Summary and next-lesson handoff

- Binary fractional positions carry weights `1/2`, `1/4`, `1/8`, and so on. A finite binary numeral is an integer scaled by an inverse power of two.
- Repeated multiplication converts decimal fractions in forward digit order. A reduced rational denominator must be a power of two for the binary expansion to terminate.
- A fixed-point representation stores a declared integer and interprets it using a common scale. Decode signedness before applying the scale.
- Fixed-point resolution is `2^-f`, and the range follows from scaling the underlying integer endpoints. More fractional bits at the same total width improve resolution but shrink range.
- Exact encoding, nearest rounding, truncation and rejection are distinct. The signed error used here is stored value minus intended value.
- Binary scientific notation normalizes a nonzero magnitude to one leading 1, compensating for point movement through the exponent. Floating-point spacing depends on scale; zero and special representations require separate rules.
- Record width, signedness, scale, policy, intermediate calculations, independent checks and evidence. A valid bit pattern alone cannot demonstrate that it represents the intended quantity.

Next file: `09-ieee-754-fp32-fp64-rounding-and-special-values.md`. It will introduce actual IEEE binary32 and binary64 field rules, exponent bias, normal and subnormal values, rounding and special encodings. Do not proceed until this lesson's mastery gate is independently demonstrated and recorded. Keep this instructional baseline unchanged unless an explicit revision is requested.
