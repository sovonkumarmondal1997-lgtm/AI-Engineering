# 09 — IEEE 754 FP32, FP64, Rounding and Special Values

**Version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `02-Number-Systems-and-Digital-Data-Representation/`  
**Level:** Beginner, after lesson 08

## 1. Introduction — why floating-point formats matter

Imagine that a temperature sensor reports 6.5, a scientific instrument reports 0.000000001, and a data-processing application needs to represent a quantity as large as 1000000000000. The same fixed-width integer cannot directly express all these fractional and large values. A fixed-point representation can express fractions, but its scale is shared by all values in the format. Floating point changes the scale using an exponent.

In lesson 08, you represented `110.1₂` as `1.101₂ × 2^2`. That mathematical idea is the starting point. This lesson explains how a standardized format records the sign, exponent and fraction of such a number using bits. You will also learn why the computer sometimes stores an approximation even when a decimal number looks simple.

IEEE stands for Institute of Electrical and Electronics Engineers. IEEE 754 is a standard specifying floating-point formats and arithmetic, including rounding and exceptional conditions. The edition used for this lesson's terminology is IEEE 754-2019. Here **FP32 means IEEE binary32**, and **FP64 means IEEE binary64**. The labels single precision and double precision commonly refer to these two formats in this context. Other formats exist, so never infer a format solely from the number of bits or a software type name.

A standardized encoding allows an engineer to interpret a declared bit pattern consistently without guessing its meaning. It does not guarantee that every software program uses that format, performs operations in the same order, or displays the same number of decimal digits.

## 2. Learning objectives and scope

After completing this lesson, you should independently be able to:

- Explain how floating-point numbers use a sign, a scaled significand and an exponent.
- Identify the sign, exponent and fraction fields of binary32 and binary64.
- Explain why an exponent bias is needed and decode the unsigned stored exponent.
- Encode simple exactly representable normal values and decode normal bit patterns in both formats.
- Derive the smallest positive normal, smallest positive subnormal, and largest finite positive value from field rules.
- Classify normal values, subnormal values, signed zero, infinity and NaN.
- Apply round-to-nearest, ties-to-even to short examples and explain the three directed rounding modes.
- Explain precision, range, nonuniform spacing, representation error, overflow and underflow.
- Calculate raw storage requirements and describe relevant engineering trade-offs without unsupported performance claims.
- Document assumptions, manual workings, independent verification and corrections in `learning-notes.md`.

| Depth | Requirement |
|---|---|
| M — master now | Field widths, normal and subnormal formulas, simple exact encoding and decoding, five value classes, selected rounding cases, error and raw capacity comparisons |
| I — introductory | Exception behavior, signed zero comparisons, precision-dependent arithmetic, implementation differences |
| D — defer | Full standard conformance, exception flags and traps, NaN payloads and signaling distinctions, hardware floating-point circuits, fused operations, flush-to-zero implementation, decimal floating-point formats, FP16/BF16/FP8, numerical stability and mixed-precision ML training |

This is a paper-first lesson. Programming, GPU access, privileged commands, cloud services and hardware changes are not required. Byte order in memory or files is a separate topic in lesson 11; all hexadecimal patterns here are logical bit words written most-significant digit first.

## 3. Prerequisite assessment

Review lessons 01–03, 05–06 and 08. You should know powers of two, binary fractions, binary/hexadecimal conversion, fixed-width fields, unsigned ranges and normalization. Use the existing mastery records, not the mere presence of lesson files, to determine readiness.

Attempt the following without the answers:

| ID | Question |
|---|---|
| R1 | What is 2^-3 as a fraction and decimal? |
| R2 | Decode `101.01₂` using positional weights. |
| R3 | Normalize `0.0011₂` to a leading 1 times a power of two. |
| R4 | Convert `A5` hexadecimal to eight binary bits. |
| R5 | How many patterns and what maximum unsigned value can eight bits represent? |
| R6 | Decode the bit pattern `11111111` as unsigned8 and signed8 two's complement. |
| R7 | Why does one tenth have a repeating binary expansion? |
| R8 | Calculate the difference between 1 and 1.125, and between 1.125 and 1.25. |

**Check after attempting:** R1 = 1/8 = 0.125; R2 = 4 + 1 + 1/4 = 5.25; R3 = `1.1₂ × 2^-3`; R4 = `10100101`; R5 = 256 patterns, maximum 255; R6 = 255 and -1; R7 = 1/10 in lowest terms has denominator 10, which is not a power of two; R8 = 0.125 in both cases.

If any prerequisite is weak, revisit the relevant lesson and solve a different question before using it here. In particular, do not start decoding exponent fields if you cannot subtract ordinary integers or interpret unsigned binary. Record readiness as pending until demonstrated.

## 4. Notation and the representation contract

The same sequence of bits can be an integer, a floating-point value or another type of data. In each example first declare the format and the interpretation. The symbol `^` denotes mathematical exponentiation, not a programming operator. Subscripts such as ₂ indicate base two. `≈` indicates approximation.

| Symbol or term | Meaning |
|---|---|
| `s` | Sign bit, either 0 or 1 |
| `k` | Number of stored exponent bits |
| `e` | Stored exponent interpreted as an unsigned integer |
| `B` | Exponent bias (in equations); in a storage unit such as `4 B`, B means byte |
| `E` | Actual mathematical exponent used in the value formula |
| `p` | Number of stored fraction bits in this lesson, **not** total normal significand precision |
| `F` | Unsigned integer formed by the fraction bits |
| `f` | Fractional contribution, `F / 2^p` |
| `m` | Significand: the scaled binary digits representing magnitude |
| `x` | Exact mathematical quantity |
| `x_hat` | Represented or rounded quantity |
| `NaN` | Not a Number, a special encoding class |

In lesson 08's illustrative toy format the symbol p was used for total significant bits. Here p follows the roadmap and denotes the fraction-field width; normal precision is p+1. Always check notation before substituting a number into a formula.

A representation contract is the information needed to interpret the bits. For this lesson, a sufficient logical-word contract includes binary32 or binary64, exact width, and (for rounding) the rounding mode and operation sequence. When actual bytes are supplied, the byte-order contract is additionally necessary. Do not infer one from an attractive-looking hex string.

## 5. Field layouts and exponent bias

### 5.1 Layout

```text
binary32 (32 bits):
 bit 31   bits 30..23       bits 22..0
+------+----------------+-------------------------+
| s: 1 | exponent: 8    | fraction: 23            |
+------+----------------+-------------------------+

binary64 (64 bits):
 bit 63   bits 62..52       bits 51..0
+------+----------------+-------------------------+
| s: 1 | exponent: 11   | fraction: 52            |
+------+----------------+-------------------------+
```

These are logical field diagrams, not physical memory layouts. The boxes are not drawn to scale. Fields need not align to hexadecimal digit or byte boundaries. Expand the full bit word before separating fields.

| Property | binary32 (FP32) | binary64 (FP64) |
|---|---:|---:|
| Total width | 32 bits | 64 bits |
| Sign bits | 1 | 1 |
| Exponent bits k | 8 | 11 |
| Fraction bits p | 23 | 52 |
| Normal significant bits p+1 | 24 | 53 |
| Exponent bias B | 127 | 1023 |
| Largest stored exponent | 255 | 2047 |
| Stored normal exponent range | 1–254 | 1–2046 |
| Actual normal exponent range | -126–127 | -1022–1023 |
| Raw bytes per value | 4 | 8 |

### 5.2 What each field does

The sign bit changes the sign of a finite nonzero value, and distinguishes the two zero and infinity encodings. It does not convert the complete word using two's complement. The exponent selects the magnitude scale. The fraction selects a position within that scale.

For ordinary normal values, the leading significant binary digit is necessarily 1. There is no need to store that bit separately: the decoder reconstructs it. The saved bit can instead be used to increase precision. This is why 23 fraction bits yield 24 significant bits for binary32 normals. Subnormals have a different rule.

### 5.3 Biased exponents

The exponent can be negative, zero or positive. A negative exponent represents a small scale, for example `2^-2 = 1/4`. The stored exponent field itself is **unsigned**. For normal numbers the format uses a fixed offset called the bias:

```
e = E + B
E = e - B
B = 2^(k-1) - 1
```

For binary32: `2^7 - 1 = 127`; for binary64: `2^10 - 1 = 1023`. Normal values do not use the exponent codes zero or all ones.

| Actual exponent E | binary32 stored e (decimal) | binary32 field (binary) |
|---:|---:|---|
| -126 | 1 | `00000001` |
| -2 | 125 | `01111101` |
| -1 | 126 | `01111110` |
| 0 | 127 | `01111111` |
| 1 | 128 | `10000000` |
| 2 | 129 | `10000001` |
| 127 | 254 | `11111110` |

For binary64 normal values, code 1 gives `1 - 1023 = -1022`; code 2046 gives `2046 - 1023 = 1023`. Do not decode exponent bits as a signed two's-complement integer. Also do not subtract the bias for reserved exponent codes and blindly apply the normal formula.

## 6. Normal values — derive the decoding formula

For `0 < e < 2^k - 1`, the leading digit is implicitly 1. If the fraction bits are `a1 a2 ... ap`, their fractional contribution is:

```
f = a1/2 + a2/4 + ... + ap/2^p
  = F / 2^p
```

To see why, consider the three-bit fraction `101`: its unsigned integer value is `5`, and `5/2^3 = 5/8 = 0.625`. The positional method gives `1/2 + 0/4 + 1/8 = 0.625` too. Padding the fraction on the right to the declared width preserves its fractional contribution.

The sign factor `(-1)^s` is +1 when s=0, and -1 when s=1. The normal formula therefore becomes:

```
x = (-1)^s × (1 + F/2^p) × 2^(e-B)
```

The components have different roles: `1 + F/2^p` lies between 1 inclusive and 2 exclusive, and the exponent scales it. The format is not a decimal mantissa plus decimal exponent.

### Manual decoding algorithm

1. Declare binary32 or binary64; preserve leading zeros and count the bits.
2. Expand hex digits into groups of four from lesson 02. Split the complete word into the sign, exponent and fraction fields.
3. Interpret e and F as unsigned integers. First classify e and F according to section 9.
4. If normal, compute E=e-B and the significand m=1+F/2^p.
5. Multiply m by the power of two, then apply the sign factor.
6. Independently reconstruct the fraction and exponent or encode the calculated exact value back to the original word.

### Worked decoding A: FP32 `3E800000`

```text
Hex:     3    E    8    0    0    0    0    0
Binary: 0011 1110 1000 0000 0000 0000 0000 0000
Fields: 0 | 01111101 | 00000000000000000000000
```

- Sign s=0: positive.
- Exponent `01111101₂ = 64+32+16+8+4+1 = 125`.
- E=125-127=-2, an ordinary normal exponent.
- Fraction F=0; m=1+0=1.
- Result `1 × 2^-2 = 1/4 = 0.25`.
- Check: normalize 0.25 as `1.0₂ × 2^-2`. Add the bias to recover 125, and the fraction is zero.

### Worked decoding B: FP32 `C0200000`

```text
Binary: 1100 0000 0010 0000 0000 0000 0000 0000
Fields: 1 | 10000000 | 01000000000000000000000
```

- s=1, e=128, so E=1.
- Fraction contribution = 0/2 + 1/4 = 0.25.
- m=1.25; x=-1 × 1.25 × 2=-2.5.
- Check: `-10.1₂ = -1.01₂ × 2^1` gives the same fields.

### Worked decoding C: FP64 `4000000000000000`

The first three hex digits `400` supply the 12 sign-and-exponent bits. The remaining 13 hex digits supply the 52 fraction bits. This alignment is particular to binary64's layout.

```text
Sign/exponent: 0100 0000 0000 -> 0 | 10000000000
Fraction:      13 hexadecimal zero digits (52 zero bits)
```

- s=0, e=1024, E=1024-1023=1.
- F=0, m=1.
- x=1×2^1=2.
- Check by encoding `1.0₂ × 2^1`; sign and exponent match the initial word.

## 7. Encoding simple exact normal numbers

Encoding is the reverse process. This method is for nonzero normal values whose significand fits exactly in the chosen format. It does not yet encode general rounded, subnormal or exceptional inputs.

1. Determine the sign s. Work with the positive magnitude.
2. Convert the magnitude to binary (lesson 08).
3. Normalize to `1.fraction₂ × 2^E`.
4. Calculate e=E+B; check that it belongs to the normal exponent interval.
5. Remove the leading 1 from the normalized significand, and append zeros to the fraction on the right until there are p bits. If significant nonzero bits would be discarded, exact encoding is impossible; apply a declared rounding rule instead.
6. Join sign, exponent and fraction; count the bits and group into hexadecimal digits.
7. Decode the result to check its numerical value. Never silently truncate a nonrepresentable magnitude or exponent.

### Worked encoding A: +6.5 as binary32

```
6.5 = 4 + 2 + 1/2 = 110.1₂
    = 1.101₂ × 2^2
s = 0
E = 2
e = 2 + 127 = 129 = 10000001₂
fraction = .101₂ = 1/2 + 1/8 = 0.625
F = 0.625 × 2^23 = 5,242,880
```

The three fraction digits `101` need another 20 zero bits to fill the 23-bit field.

```text
0 | 10000001 | 10100000000000000000000
0100 0000 1101 0000 0000 0000 0000 0000
   4    0    D    0    0    0    0    0
```

Result `40D00000`. Decode to verify `(+1)×(1+0.625)×2^2=6.5`. For -6.5, change the sign bit to 1 while leaving the exponent and fraction unchanged: `C0D00000`. This is not invert-plus-one of the full word.

### Worked encoding B: +6.5 as binary64

The normalized mathematical value stays `1.101₂ × 2^2`, but the fields change.

```
s = 0
e = 2 + 1023 = 1025 = 10000000001₂
fraction = 101 followed by 49 zeros
F = 5 × 2^49
```

```text
sign/exponent = 0 | 10000000001 = 0100 0000 0001 = 401
fraction      = 1010 followed by 48 zeros = A000000000000
full word     = 401A000000000000
```

There are 16 hex digits, hence 64 bits. Independent check: `F/2^52 = 5/8`, so `(1+5/8)×4 = 6.5`.

### Worked encoding C: +1.5 as binary32

`1.5 = 1.1₂ × 2^0`. Sign=0; e=127=`01111111₂`; fraction is `1` followed by 22 zeros. The joined logical word is `0 | 01111111 | 10000000000000000000000`, which groups to `0011 1111 1100 0000 0000 0000 0000 0000`. The hex word is `3FC00000`. Decoding yields `(1+1/2)×1=1.5`.

## 8. Range, precision and spacing of normal values

Range describes magnitude limits; precision describes the significant binary digits available to distinguish values. A large range does not mean every value within that range can be represented.

For the minimum positive normal, e=1, F=0 and s=0. Then `x=2^(1-B)`.

For the maximum positive finite value, e=`2^k-2` (largest normal exponent code), F=`2^p-1` (all fraction bits 1) and s=0. Thus:

```
m = 1 + (2^p-1)/2^p = 2 - 2^-p
x_max = (2 - 2^-p) × 2^((2^k-2)-B)
```

| Normal limit | binary32 | binary64 |
|---|---|---|
| Smallest positive normal | `2^-126` | `2^-1022` |
| Approximate decimal magnitude | 1.17549435 × 10^-38 | 2.2250738585072014 × 10^-308 |
| Largest positive finite | `(2-2^-23) × 2^127` | `(2-2^-52) × 2^1023` |
| Approximate decimal magnitude | 3.40282347 × 10^38 | 1.7976931348623157 × 10^308 |

Negative finite values mirror these magnitudes with sign bit 1. The largest negative magnitude is the negative of the largest positive finite value. Infinity is not a finite endpoint.

For fixed normal E, adjacent fraction integers differ by 1, so their significands differ by `1/2^p`. Multiplication by `2^E` yields normal spacing `2^(E-p)`. This applies to the steps from a normal value in that exponent interval to its next larger finite value, except at the largest finite value, where no larger finite neighbor exists.

| Interval of positive values | binary32 spacing | binary64 spacing |
|---|---|---|
| [0.5,1) | 2^-24 | 2^-53 |
| [1,2) | 2^-23 | 2^-52 |
| [2,4) | 2^-22 | 2^-51 |

In [1,2), the next greater FP32 value after 1 is `1+2^-23 = 1.00000011920928955078125`. The FP64 increment there is `2^-52 ≈ 2.220446049250313×10^-16`. These increments are sometimes called machine epsilon at 1. They are not a universal absolute error for all magnitudes, and some texts use different conventions for the term epsilon.

```text
Toy spacing (3 total significant bits, normal numbers only):
1.00  1.01  1.10  1.11  10.0     10.1     11.0     11.1
1     1.25  1.5   1.75  2        2.5      3        3.5
|-----|-----|-----|-----|----------|----------|----------|
     gaps = 0.25                   gaps = 0.5
```

The binary labels above 2 are equivalent unnormalized forms; their normalized forms use exponent 1. The diagram is conceptual, not a physical bit layout. Unlike fixed-point, whose step is constant for a declared scale, normal floating-point spacing increases with magnitude.

## 9. Value classification and special encodings

### 9.1 Classify before calculating

| Stored exponent e | Fraction F | Classification | Formula or meaning |
|---|---|---|---|
| 0 | 0 | Signed zero | +0 if s=0, -0 if s=1 |
| 0 | nonzero | Subnormal | `(-1)^s × (F/2^p) × 2^(1-B)` |
| 1 through 2^k-2 | any | Normal | `(-1)^s × (1+F/2^p) × 2^(e-B)` |
| 2^k-1 | 0 | Signed infinity | +infinity if s=0, -infinity if s=1 |
| 2^k-1 | nonzero | NaN | Not an ordinary numerical value |

```text
Read sign, exponent and fraction
              |
       Is exponent zero?
          /           \
        yes           no
        |              |
  Is fraction zero?   Is exponent all ones?
   /          \         /            \
 yes          no      yes             no
  |            |       |               |
signed zero  subnormal Is fraction     normal
                       zero?
                       /   \
                     yes   no
                      |     |
                  infinity NaN
```

### 9.2 Why subnormal values exist

Without subnormals, the positive normal values would stop at `2^(1-B)` and the next smaller representable nonnegative value would be zero. Subnormals fill part of that gap with a uniform step. For e=0 and nonzero F, the leading digit is **0**, not 1. The exponent scale is held at `1-B`, the same scale as the smallest normal.

```
x = (-1)^s × (F/2^p) × 2^(1-B)
  = (-1)^s × F × 2^(1-B-p)
```

For the smallest positive subnormal, F=1. Its value equals the subnormal spacing. For the largest positive subnormal, F=`2^p-1`; it is exactly one subnormal step below the smallest positive normal.

| Property | binary32 | binary64 |
|---|---|---|
| Smallest positive subnormal | `2^-149` | `2^-1074` |
| Approximate decimal | 1.40129846 × 10^-45 | 4.9406564584124654 × 10^-324 |
| Largest positive subnormal | `2^-126 - 2^-149` | `2^-1022 - 2^-1074` |
| Uniform subnormal step | `2^-149` | `2^-1074` |

Example `00000001` in binary32: s=0, e=0, F=1. It is **not** integer 1 under the FP32 contract. Its value is `(1/2^23)×2^-126=2^-149`. Example `007FFFFF`: e=0 and F=`2^23-1`; its value is `(1-2^-23)×2^-126`, exactly `2^-126-2^-149`. Add one subnormal step and reach `00800000`, the smallest positive normal.

Subnormals allow gradual loss of precision for tiny magnitudes. Their significant-bit count depends on the fraction pattern; they do not all have the full normal significand precision. Some execution environments may treat subnormals differently through nonstandard modes; do not assume the mode of a machine from this paper exercise.

### 9.3 Signed zeros, infinities and NaNs

Zero has two encodings in these formats. They compare equal under ordinary IEEE numerical equality, but their signs can matter for some operations. Unlike the signed integer representation in lesson 06, zero is not a unique bit pattern here.

Infinity represents a signed unbounded special result, not the largest finite number. NaN is a distinct class used for invalid numerical results such as 0/0 in the default IEEE arithmetic model. There are many NaN bit patterns. Ordinary IEEE comparisons involving NaN are unordered; in particular NaN is not numerically equal to itself. To test whether a value is NaN, use a suitable classification operation in future programming lessons, rather than testing ordinary equality to a NaN constant. A particular language or library can expose errors or alternative behavior, so these are IEEE arithmetic concepts, not universal runtime promises.

| Class or value | FP32 logical hex word | FP64 logical hex word |
|---|---|---|
| Positive zero | `00000000` | `0000000000000000` |
| Negative zero | `80000000` | `8000000000000000` |
| Positive one | `3F800000` | `3FF0000000000000` |
| Negative one | `BF800000` | `BFF0000000000000` |
| Smallest positive normal | `00800000` | `0010000000000000` |
| Smallest positive subnormal | `00000001` | `0000000000000001` |
| Largest positive subnormal | `007FFFFF` | `000FFFFFFFFFFFFF` |
| Largest positive finite | `7F7FFFFF` | `7FEFFFFFFFFFFFFF` |
| Positive infinity | `7F800000` | `7FF0000000000000` |
| Negative infinity | `FF800000` | `FFF0000000000000` |
| One example of NaN | `7FC00000` | `7FF8000000000000` |

A second example of binary32 NaN is `7F800001`: the exponent is all ones, fraction integer is 1. It is sufficient to classify the bit pattern as NaN here. Do not execute operations on arbitrary NaNs to learn their signaling behavior; that is beyond the module's scope.

## 10. Rounding — choosing a representable value

When an exact result is not representable in the destination format, a rounding rule determines the result. Rounding does not mean simply dropping bits or decimal digits. The spacing of representable values and the rounding mode matter. Study the following four rounding directions for binary32/binary64; this is not a survey of every rounding attribute in the standard.

| Mode | Selection principle for finite in-range examples |
|---|---|
| Nearest, ties to even | Nearest representable value; at equal distance choose the candidate with an even least-significant significand bit |
| Toward zero | Candidate toward zero (smaller magnitude) |
| Toward positive infinity | Candidate no smaller than the exact value, as close as possible |
| Toward negative infinity | Candidate no larger than the exact value, as close as possible |

### 10.1 Toy three-significant-bit rounding

This model has three significant bits in total, including the leading 1, and sufficient exponents for the examples. It is not an IEEE format. In [1,2), allowed positive values include `1.00₂ = 1`, `1.01₂ = 1.25`, `1.10₂ = 1.5`, and `1.11₂ = 1.75`.

For exact `1.001₂ = 1.125`:

```
Distance to 1.00₂:  1.125 - 1.000 = 0.125
Distance to 1.01₂:  1.250 - 1.125 = 0.125
```

The candidates are tied. The last significand bit of `1.00₂` is 0; the last bit of `1.01₂` is 1. Nearest-even chooses `1.00₂ = 1`.

For exact `1.011₂ = 1.375`, the candidates are 1.25 and 1.5. Their distances are both 0.125. `1.10₂` ends in zero, so choose 1.5. Nearest-even sometimes rounds upward and sometimes downward at a tie. It does not mean always choose the smaller number, nor choose the even decimal whole number.

```text
1.00₂       1.001₂       1.01₂       1.011₂       1.10₂
  1           1.125       1.25         1.375        1.5
  |-------------+-----------|------------+-----------|
  <- nearest-even                         nearest-even ->
```

For non-tie example 1.2, the distances from 1 and 1.25 are 0.2 and 0.05, so nearest chooses 1.25. Compare modes for positive and negative inputs (same toy model):

| Exact input | Nearest-even | Toward zero | Toward +infinity | Toward -infinity |
|---:|---:|---:|---:|---:|
| 1.125 | 1 | 1 | 1.25 | 1 |
| 1.375 | 1.5 | 1.25 | 1.5 | 1.25 |
| -1.125 | -1 | -1 | -1 | -1.25 |
| -1.375 | -1.5 | -1.25 | -1.25 | -1.5 |
| 1.2 | 1.25 | 1 | 1.25 | 1 |

Negative values show why rounding toward zero and toward negative infinity are not equivalent.

### 10.2 A real binary32 integer precision boundary

Normal binary32 uses 24 significant bits. All integers with magnitude at most `2^24` are exactly representable. Beyond that, some integers still fit but not all consecutive integers.

```
2^24 = 16,777,216
E = 24, p = 23
Spacing in [2^24,2^25) = 2^(24-23) = 2
```

The next greater FP32 value is 16,777,218; the previous smaller value is 16,777,215 because the exponent below the boundary is 23 and the spacing there is 1.

```text
16,777,215    16,777,216      16,777,217      16,777,218
    |--------------|---------------x---------------|
  representable    representable    exact input    representable
                                     (not stored exactly)
```

The two candidates for 16,777,217 are each at distance 1. The significand of 16,777,216 has all fraction bits zero; the next larger value has F=1. Nearest-even chooses 16,777,216. The next tie at 16,777,219 rounds to 16,777,220 because its fraction code is 2 (even) while the lower code is 1.

In binary64 the corresponding boundary is `2^53 = 9,007,199,254,740,992`; spacing above it is 2, so `2^53+1` rounds to `2^53` with nearest-even. This demonstrates the difference between storing an integer type and storing a numerical whole value as a float. A float with a large maximum magnitude is not an unlimited-precision counter.

## 11. Why 0.1 is approximate and how to measure error

The exact real value 1/10 cannot be expressed as a finite binary fraction because its reduced denominator contains a factor other than two. Repeated multiplication by two gives `0.0001100110011...₂` (lesson 08). Normalize it as `1.100110011...₂ × 2^-4`. The fraction field eventually runs out of digits, so choose a representable approximation.

### 11.1 Decode the nearest binary32 value of 0.1

The nearest-even binary32 word is `3DCCCCCD`.

```text
Hex:    3    D    C    C    C    C    C    D
Binary:0011 1101 1100 1100 1100 1100 1100 1101
Fields: 0 | 01111011 | 10011001100110011001101
```

The stored exponent is 123, hence E=123-127=-4. The fraction integer is `0x4CCCCD = 5,033,165`. With p=23,

```
x_hat = (1 + 5,033,165/8,388,608) × 1/16
      = 13,421,773 / 134,217,728
      = 0.100000001490116119384765625
```

This is an exact decimal expression for the stored rational value, not an exact representation of 1/10. To check rounding, the previous binary32 value in this exponent interval has F=5,033,164. The ideal scaled fraction code is `(0.1×16 - 1)×2^23 = 0.6×8,388,608 = 5,033,164.8`. The nearest integer is 5,033,165, confirming the word.

For binary64, the nearest-even word is `3FB999999999999A`, approximately 0.10000000000000000555. It is closer to 0.1, but still not exactly 0.1. A display showing only `0.1` does not prove exactness.

### 11.2 Signed, absolute and relative error

Let x denote the intended exact value, and x_hat the represented value.

```
signed error = x_hat - x
absolute error = |x_hat - x|
relative error = |x_hat - x| / |x|    (only when x ≠ 0)
```

Vertical bars mean absolute value, the nonnegative magnitude. For binary32 0.1:

```
signed error = 0.100000001490116119384765625 - 0.1
             = +0.000000001490116119384765625
absolute error ≈ 1.4901161194 × 10^-9
relative error ≈ 1.4901161194 × 10^-8
```

For x=0, relative error is undefined; do not divide by zero. Use an absolute error or a domain-specific measure later. For a measured or estimated input, measurement uncertainty may exist independently of representation error. More bits do not remove measurement error.

### 11.3 Rounding during arithmetic

Consider ideal binary64 nearest-even rounding of the exact decimal inputs 0.1 and 0.2, followed by nearest-even rounding of their sum in binary64. The resulting word is `3FD3333333333334`, usually displayed as `0.30000000000000004`. The nearest binary64 word for exact decimal 0.3 is `3FD3333333333333`. The two differ by one step. This illustrates that rounding inputs and intermediate results can affect the outcome. It does not imply that every calculator, language or decimal arithmetic system will produce the same display. Operation order, precision and rounding choices need to be declared.

There is no universal numerical tolerance. Future software engineering and numerical analysis lessons will address suitable tolerances and verification methods. In this module, first identify whether the desired quantity can be represented exactly.

## 12. Overflow, underflow and exceptional behavior

Floating-point overflow is different from the modular wraparound studied in lesson 07. If rounding with an unbounded exponent would exceed the available finite exponent range, an overflow condition arises. With nearest-even, sufficiently large results overflow to signed infinity; directed modes can instead yield the largest finite magnitude with the appropriate sign. A mathematical value just above the largest finite value need not round to infinity under nearest rounding, so do not use the simple condition `x > max_finite` to predict every overflow exception.

Example: the exact product `2^127 × 2 = 2^128` exceeds the binary32 normal range. Under nearest-even rounding to binary32 it produces positive infinity, not zero and not a wrapped integer. Toward zero it produces the largest positive finite value. Similarly, negative results have sign-dependent directed outcomes.

Underflow concerns very small results. A subnormal can preserve a tiny nonzero result below the smallest normal; a sufficiently tiny result can round to zero. Underflow exception flags are not determined merely by observing a subnormal result: exact subnormal values need not raise an underflow flag. Detailed rules involving tininess, inexactness, traps and execution modes are deferred.

Examples under nearest-even, assuming an exact result rounded once to binary32:

| Exact result | Stored result | Reason |
|---|---|---|
| `2^-127` | `00400000` | Exact positive subnormal, F=2^22 |
| `2^-149` | `00000001` | Smallest positive subnormal |
| `2^-150` | `00000000` | Halfway between zero and smallest positive subnormal; even candidate is zero |
| `3 × 2^-150` | `00000002` | Halfway between F=1 and F=2; even code 2 |
| `2^128` | `7F800000` | Positive overflow to infinity in nearest-even |

The five broad IEEE exception categories are invalid operation, division by zero, overflow, underflow and inexact. Recognize their meaning at an introductory level; do not implement flag or trap handling here. The following examples describe default IEEE arithmetic with nontrapping handling, not instructions to run code or modify runtime settings.

| Situation | Typical default IEEE result or condition |
|---|---|
| 0/0 | Invalid operation, NaN |
| Positive finite nonzero value divided by +0 | Division by zero, +infinity |
| Sufficiently large positive result in nearest-even | Overflow, +infinity |
| Tiny inexact result | May involve underflow; detailed flag conditions deferred |
| 1/10 rounded to binary32 | Inexact representation |

These examples are idealized format and arithmetic contracts. Some applications raise exceptions or reject an input instead of returning a special value. Do not assume how a language, compiler, GPU, library or service behaves without checking its contract. For AI systems, an unexpected NaN or infinity should prompt investigation, not an automatic substitution that hides the underlying issue.

## 13. Engineering applications, storage and design trade-offs

Binary32 occupies 32 bits = 4 bytes per raw element; binary64 occupies 64 bits = 8 bytes. This refers only to a tightly stored sequence with no metadata, padding, allocation overhead, temporary workspace or other data structures.

```
raw bytes = element count × bytes per element
```

For 1,000,000 elements:

| Format | Bytes | Decimal MB | Approximate MiB |
|---|---:|---:|---:|
| FP32 | 4,000,000 | 4 | 3.8147 |
| FP64 | 8,000,000 | 8 | 7.6294 |

For 1024 FP64 elements: `1024 × 8 = 8192 B = 8 KiB`. By lesson 04, 1 KiB=1024 B and 1 MiB=1,048,576 B. Do not mix those with decimal kB or MB.

Suppose an exercise provides 500,000 independent numeric readings and a raw-only allowance of 3 MB = 3,000,000 B. FP32 would require 2,000,000 B and fit; FP64 would require 4,000,000 B and exceed the allowance by 1,000,000 B. This sizing decision says nothing about whether FP32 meets the application's accuracy requirement. Real deployments need actual storage and memory measurements and an error budget.

| Discipline | Practical relevance now | Later engineering depth |
|---|---|---|
| Software Engineering | Validate finite values, choose data types, interpret rounding limitations | Language-specific conversions, comparison APIs and numerical tests |
| Data Engineering | Declare numeric schema and format; estimate column capacity and avoid silently losing identifiers | Serialization, schema evolution, decimal types and distributed data validation |
| DevOps/SRE | Understand why invalid numeric metrics and memory sizes need validation | Runtime telemetry, service limits and reproducibility policies |
| Machine Learning | Recognize representation error and input/parameter precision | Numeric stability, optimization and error analysis |
| Deep Learning | Recognize why format width affects raw tensor storage | Mixed precision, scaling, accumulation formats and training validation |
| AI Infrastructure | Estimate raw memory and compare format properties | GPU execution, bandwidth, kernels, allocator overhead and accelerator-specific support |

FP64 provides greater range and normal precision than FP32 and uses twice as many raw bytes. That does not mean it always takes twice as long or produces twice the accuracy. Operation sequence, algorithm, data, hardware and implementation determine performance and numerical quality. The correct choice balances required accuracy, compatibility, capacity and measured workload behavior. Financial amounts may require exact integer minor units or a decimal representation according to the application contract; no single format is universally best.

## 14. Guided practical work — a floating-point decoding worksheet

**Purpose:** practice classifying and decoding declared logical bit words without guessing, and independently verify conclusions. Use paper, a pencil and optional ordinary calculator. This is a lesson exercise, not the assessed module lab or project. All input words below are synthetic supplied examples, not extracted from your device. Do not open unknown files or change floating-point settings. Tool observations are optional and must be recorded only if actually performed.

### Activity A — decode a positive normal

Input `41200000`, binary32. Expand `0100 0001 0010 0000 0000 0000 0000 0000`, split `0 | 10000010 | 01000000000000000000000`. Compute e=130, E=3, f=1/4, m=1.25. Therefore x=1.25×8=10. Check independently: `10=1010₂=1.01₂×2^3` produces the same fields.

### Activity B — decode a negative normal

Input `BFE0000000000000`, binary64. Leading hex `BFE` expands to `1011 1111 1110`; split `1 | 01111111110`. e=1022, E=-1. All 52 fraction bits are zero. Value = `-1×1×2^-1=-0.5`. Re-encode -0.5 from normalized `-1.0₂×2^-1` and compare every field.

### Activity C — compare classes and rounding

Fill a table for the following binary32 words before viewing the expected values: `80000000`, `00000004`, `7F800000`, `7FC00001`. Record s, e, F, class, exact numerical value if finite, and an independent check. Expected: negative zero (s=1, e=0, F=0); positive subnormal (s=0, e=0, F=4, value `2^-147`); positive infinity (e=255, F=0); NaN (e=255, F=4,194,305). No numerical value should be invented for NaN.

For the toy model of section 10, independently round exact `1.625` to nearest-even. The adjacent values are 1.5 and 1.75, both 0.125 away. The code `1.10₂` ends in zero, so the expected result is 1.5. Verify by computing distances and writing both significands.

### Worksheet to copy into learning-notes.md

| Evidence field | Learner entry |
|---|---|
| Date, exact topic filename and environment | Pending |
| Supplied logical word and declared format | Pending |
| Sign/exponent/fraction split and field widths | Pending |
| Stored exponent, fraction integer and value class | Pending |
| Correct formula and intermediate arithmetic | Pending |
| Expected value (after independent attempt) | Pending |
| Independent reconstruction or alternate check | Pending |
| Observed tool result, if actually performed | Not observed |
| Rounding mode, limitations and uncertainty | Pending |
| Mistake, corrected rule and fresh retest | Pending |
| Mastery score 0/1/2 and evidence location | Not assessed |

Use the representation and evidence conventions from `learning-notes.md`. Preserve original inputs. Manual results are derived evidence, not live hardware observations. If a calculator disagrees, check format, word width, exponent, hidden bit, rounding and display precision before deciding the cause. Never change a calculated answer merely to match the key without identifying the error.

## 15. Common mistakes and troubleshooting

| Mistake | Why it fails | Corrective action |
|---|---|---|
| Treating an exponent field as signed two's complement | It is an unsigned biased code | Convert e as unsigned, then subtract B for normals |
| Always adding an implicit 1 | Zero exponent has a different rule | Classify before choosing the formula |
| Treating F as an ordinary fraction without scaling | F is an integer code | Compute F/2^p or sum negative binary powers |
| Padding or reversing the wrong bits | Field boundaries change | Preserve declared width; group the whole word from the right |
| Negating an FP word using invert-plus-one | FP sign is a separate field | Change the sign bit for a finite nonzero magnitude |
| Interpreting `00000001` as float 1 | Integer interpretation differs | Decode using the subnormal rule |
| Treating infinity as the maximum finite value | Infinity is a special class | Distinguish reserved exponent from largest normal code |
| Comparing a value to NaN by ordinary equality | NaN comparisons are unordered | Use classification later |
| Believing all decimals fit exactly | Denominator may not be a power of two | Check binary expansion and finite precision |
| Rounding every tie down | Ties-to-even tests the final significand bit | Inspect both candidates, then evenness |
| Using one constant step for every normal magnitude | Spacing depends on E | Derive `2^(E-p)` for the interval |
| Treating every subnormal as an underflow exception | Value class and exception flags differ | Identify classification and declare arithmetic context |
| Claiming exact results from a short decimal display | Display may round | Use exact rational value or specified precision |
| Equating raw bytes with real GPU memory use | Real allocations include other costs | State raw-only assumptions; measure later |

## 16. Independent practice — attempt before opening the answer key

These exercises are formative. They are not the fresh mastery assessment and do not reuse the assessed project fixture. For bit patterns, write the complete field split and show the manual calculation. Use independent checks.

| ID | Task |
|---|---|
| P1 | Reconstruct all field widths and normal significand precision for binary32 and binary64. |
| P2 | Calculate the bias for k=8 and k=11; give the normal stored exponent intervals. |
| P3 | Encode +0.75 as binary32. |
| P4 | Encode -3.25 as binary64. |
| P5 | Decode `3FA00000` as binary32. |
| P6 | Decode `C0A00000` as binary32. |
| P7 | Decode `3FD0000000000000` as binary64. |
| P8 | Classify `FF800000` and `7F800001` as binary32. |
| P9 | Classify `8000000000000000` as binary64; compare it numerically with positive zero. |
| P10 | Decode `00000002` as binary32, using a power of two. |
| P11 | Derive the difference between the smallest positive normal and largest positive subnormal in binary64. |
| P12 | Calculate binary32 spacing in [8,16). |
| P13 | In the toy model, round 1.875 nearest-even (allow exponent 1). Show why. |
| P14 | In the toy model, round -1.2 toward +infinity and toward -infinity. |
| P15 | Explain why binary32 cannot represent 16,777,221 exactly; give the nearest-even value. |
| P16 | Give the binary64 nearest-even result for `2^53+3`. |
| P17 | An exact input 1.25 is rounded to 1 in a different illustrative format. Find signed, absolute and relative errors. |
| P18 | For 2048 raw elements, calculate FP32 and FP64 storage in B and KiB. |
| P19 | Classify `7F7FFFFF` in binary32 and explain how it differs from `7F800000`. |
| P20 | Explain why exact `2^-149` in binary32 is not enough evidence to assert an underflow exception. |

### Answer key — formative practice

<details>
<summary>Open after independent attempt</summary>

| ID | Expected answer and verification |
|---|---|
| P1 | 1+8+23=32, precision 24; 1+11+52=64, precision 53 for normals. |
| P2 | Bias 127 and 1023; normal e ranges 1–254 and 1–2046. |
| P3 | `0.11₂=1.1₂×2^-1`; s=0, e=126, f=1/2; `3F400000`. |
| P4 | `-11.01₂=-1.101₂×2^1`; s=1, e=1024, f=5/8; `C00A000000000000`. |
| P5 | s=0, e=127, f=1/4; `(1+1/4)×1=1.25`. |
| P6 | s=1, e=129, f=1/4; `-1.25×4=-5`. |
| P7 | s=0, e=1021, f=0; `2^-2=0.25`. |
| P8 | Negative infinity and NaN, respectively; e=255 in both, F=0 and F=1. |
| P9 | Negative zero; ordinary numerical equality treats both signed zeros as equal. |
| P10 | Positive subnormal, F=2; `2×2^-149=2^-148`. |
| P11 | `2^-1074`, the smallest positive subnormal and the spacing at the boundary. |
| P12 | E=3; `2^(3-23)=2^-20`. |
| P13 | Midpoint of 1.75 (`1.11₂`) and 2 (`1.00₂×2^1`); last bit of second is zero, choose 2. |
| P14 | -1 toward +infinity; -1.25 toward -infinity. |
| P15 | Spacing 2; tie between 16,777,220 (F=2) and 16,777,222 (F=3); choose 16,777,220. |
| P16 | Tie between `2^53+2` (F=1) and `2^53+4` (F=2); choose `2^53+4 = 9,007,199,254,740,996`. |
| P17 | Signed -0.25; absolute 0.25; relative 0.25/1.25=0.2 (20%). |
| P18 | FP32 8192 B=8 KiB; FP64 16384 B=16 KiB. |
| P19 | Largest positive finite normal vs positive infinity; e=254, all fraction bits one vs e=255, zero fraction. |
| P20 | It is an exactly representable subnormal, F=1. Tiny alone does not establish the exception; inexactness and tininess rules matter. |

</details>

### Required roadmap practice cases

After the above, independently revisit the specific cases: encode +1.5 FP32; decode `C0200000`; classify `80000000`, `007FFFFF`, `7F800001`; decode `4000000000000000` as FP64; explain the FP32 tie at 16777217 and calculate raw bytes for 1024 FP64 elements. These cases have already been explained in this lesson. Use them for recall, not as evidence of a fresh assessment.

## 17. Fresh mastery assessment and remediation

The following assessment uses a new combination of tasks, including canonical zero encoding necessarily shared with the reference table. Normal encoding and decoding, nonzero classification and rounding inputs are fresh. Attempt without answers, tools or copied solutions; show intermediate calculations, then verify independently. Use the 0/1/2 mastery convention from the module: 0 = not demonstrated/incorrect, 1 = requires guidance, 2 = independently correct, explained and supported by reproducible evidence. All groups must achieve 2 after remediation. The key is provided only for checking after a saved attempt; it is not evidence of learner success.

| Group | Required fresh task |
|---|---|
| A — exact encoding | A1: encode +3.5 as binary32. A2: encode -0.625 as binary64. |
| B — normal decoding | B1: decode `40B00000` as FP32. B2: decode `BE400000` as FP32. B3: decode `4029000000000000` as FP64. |
| C — classification | For FP64 words `0000000000000000`, `0000000000000008`, `4014000000000000`, `FFF0000000000000`, `7FF8000000000002`, give class, sign where applicable, and explanation from e/F. For finite values give exact value or power-of-two expression. |
| D — rounding | D1: round exact `1.3125` nearest-even in the three-significant-bit toy model; show distances. D2: round exact FP32 input `16777223` nearest-even; identify the neighbors and tie rule. |
| E — error and capacity | Suppose the exact value 1.1 is rounded in the toy model to 1. Calculate signed, absolute and relative error; explain whether increasing precision necessarily removes all error. Compare raw storage for 250,000 elements in FP32 and FP64 using B and MB. |

### Assessment key — read only after submitting/saving the attempt

<details>
<summary>Reveal expected results</summary>

- **A1:** `3.5=11.1₂=1.11₂×2^1`. s=0, e=128=`10000000₂`, fraction `11` + 21 zeros. Word `40600000`; decode `(1+3/4)×2=3.5`.
- **A2:** `-0.625=-0.101₂=-1.01₂×2^-1`. s=1, e=1022=`01111111110₂`, fraction `01` + 50 zeros. Word `BFE4000000000000`; decode `-(1+1/4)×1/2=-0.625`.
- **B1:** s=0, e=129, fraction contribution 3/8, result `1.375×4=5.5`. Re-encode `1.011₂×2^2`.
- **B2:** s=1, e=124, fraction contribution 1/2, result `-1.5×2^-3=-0.1875`. Re-encode `-1.1₂×2^-3`.
- **B3:** s=0, e=1026, fraction contribution 9/16, result `1.5625×8=12.5`. Re-encode `1.1001₂×2^3`.
- **C:** Positive zero (s=0,e=0,F=0); positive subnormal (s=0,e=0,F=8, value `2^-1071`); positive normal (s=0,e=1025,F=2^50, value 5); negative infinity (s=1,e=2047,F=0); NaN (e=2047,F nonzero, not an ordinary numerical sign or value). Each must be classified before choosing a value formula.
- **D1:** neighbors 1.25 and 1.5; distances 0.0625 and 0.1875, choose 1.25 (not a tie). **D2:** neighbors 16,777,222 (F=3) and 16,777,224 (F=4); tie, choose 16,777,224.
- **E:** signed error -0.1, absolute 0.1, relative `0.1/1.1=1/11≈0.090909` (about 9.09%). More precision may reduce representation error but cannot make all rational or real values exactly representable in a finite binary format. FP32 raw 1,000,000 B=1 MB; FP64 raw 2,000,000 B=2 MB. FP64 doubles raw bytes under the stated assumptions.

</details>

### Completion criteria

| Gate | Evidence required for score 2 | Score |
|---|---|---|
| A | Both exact encodings correct with manual fields and decoding checks | Not assessed |
| B | All three normal decodings correct, including binary64; independently reconstructed fields | Not assessed |
| C | All five value classes correctly identified with correct leading-bit rules and sign reasoning | Not assessed |
| D | Both rounding cases correct with candidate and distance explanations | Not assessed |
| E | Error measures, exact byte counts, conversion factors and limitations correctly explained | Not assessed |

A missed classification or hidden-bit rule requires a new classification exercise with different bit patterns; a copied answer does not satisfy the gate. For a rounding mistake, choose a fresh pair of adjacent representable values and calculate a midpoint and a non-midpoint. For an encoding mistake, use a new exactly representable normal value in the same format and perform a round trip. Repeat every missed competency on unseen values, and record the original mistake, corrected rule, new input, independent calculation and result in `learning-notes.md`.

Self-assessed mastery is not independently certified. Safety and evidence-integrity rules from the module remain mandatory: do not invent tool observations, claim a grade before doing the work, or conceal unresolved mismatches. Keep the lesson pending if any required gate is unverified. A lesson pass is not a module pass.

## 18. Summary and next lesson

You have studied a standardized bit representation of floating-point quantities. Normal numbers reconstruct a leading 1, subnormal numbers do not. Exponent codes at the extremes select special behavior, so always classify before decoding. The normal scale depends on an unsigned biased exponent; the fraction field contributes F/2^p. Numerical range and precision differ; spacing is not uniform across normal magnitudes. Rounding and finite storage can produce approximations even for familiar decimals, and neither infinity nor NaN is an ordinary finite number. Raw memory estimates require explicit element widths and assumptions.

Before progressing, explain both field layouts without notes, demonstrate all mastery groups independently, and retain your reproducible evidence. If a prerequisite or mastery gate remains pending, remediate it first.

**Next lesson:** `10-ascii-unicode-code-points-and-utf8.md` — the representation of text rather than numeric magnitudes. The next lesson depends primarily on byte widths, hexadecimal conversion and explicit representation contracts; do not mistake numeric float decoding for character decoding.
