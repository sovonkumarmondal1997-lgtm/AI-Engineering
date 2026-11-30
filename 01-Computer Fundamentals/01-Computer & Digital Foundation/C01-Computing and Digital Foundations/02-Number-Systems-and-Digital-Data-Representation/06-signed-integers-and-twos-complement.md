# 06 — Signed Integers and Two's Complement

**Version:** 1.0 | **Level:** Complete beginner | **Depth:** M — independent mastery

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `02-Number-Systems-and-Digital-Data-Representation/`  
**File:** `06-signed-integers-and-twos-complement.md`

**Previous lesson:** [05 — Unsigned Integers and Representable Ranges](05-unsigned-integers-and-representable-ranges.md). Record your work using [learning-notes.md](learning-notes.md), especially Sections 4 and 5.6. All supplied patterns, calculations and engineering scenarios are synthetic instructional examples; they are not measurements or learner results.

## 1. Introduction — representing negative whole numbers

Imagine a temperature sensor that sends an integer representing a temperature in whole degrees Celsius. A reading can be +20, zero or −5. Ordinary unsigned representation cannot encode the negative reading as that mathematical value. We need a representation that supports both sides of zero.

A **signed integer** is an integer interpreted under a format that supports negative as well as nonnegative whole numbers. In this lesson we study **two's complement**, a widely used fixed-width binary representation for signed integers. It assigns a negative weight to the most significant bit and positive weights to every other bit.

Consider a single eight-bit pattern:

```text
                 11111011 (0xFB)
                       |
        +--------------+--------------+
        |                             |
  unsigned, 8 bits             two's complement, 8 bits
        |                             |
       251                           -5
```

The bits did not change. The rule used to interpret them did. Neither result is intrinsically correct without knowing the format. This is why engineering data contracts specify width and signedness.

In decimal writing we use a minus sign before a number. In an eight-bit two's-complement field, there is no additional stored minus-sign character. All eight positions form the representation. The leading bit has a specific mathematical weight, rather than functioning as a detachable minus sign.

## 2. Learning objectives and scope

After completing the lesson, you should independently be able to:

- Distinguish a mathematical integer, a bit pattern, its width and its interpretation.
- Explain signedness, the negative MSB weight and the ordinary unsigned alternative.
- Derive the signed representable range and pattern count for any positive width.
- Explain the asymmetric range, unique zero, and all-ones representation of −1.
- Decode patterns using negative positional weights and the unsigned-minus-modulus method.
- Encode positive, zero and negative integers at a declared width, checking the range first.
- Explain and apply invert-plus-one, including its derivation and minimum-value limitation.
- Preserve signed values when widening by sign extension and distinguish zero extension.
- Recognize impossible exact encodings and explain why the minimum negative cannot be negated at the same width.
- Verify calculations independently and document errors, fresh retests and evidence.

**M — master now:** the two's-complement mapping, signed range derivation, encoding and decoding, endpoints and sign extension.

**I — introduce now:** sign-magnitude as a comparison, modular negation and why the same fixed-width adder can support both signed and unsigned patterns.

**D — defer:** general addition and subtraction traces, carry, borrow and overflow detection (lesson 07); fixed-point scaling (08); floating-point sign/exponent fields (09); memory byte order (11); electronic circuit design (module 03); architectural flags and register implementation (module 04); language-specific conversion, promotion, and overflow rules (later programming); quantization implementation (ML specialization).

No programming, electronics, paid tools or advanced mathematics are required. Use paper and pencil. A calculator may be used after manual calculations for supplementary verification, provided its selected base, width and signedness are understood.

## 3. Prerequisites and readiness diagnostic

Use actual completion evidence from lessons 01–03 and 05. Recall powers of two, hexadecimal grouping, repeated division, bit width, MSB/LSB and unsigned ranges. Lesson 04 provides size terminology, but the number of representable values depends on bits rather than whether a capacity is expressed using decimal or binary prefixes.

Attempt the following before looking at the answers.

| ID | Recall task |
|---|---|
| R1 | Calculate `2^0`, `2^3`, `2^7`, `2^8` and `2^16`. |
| R2 | Decode `10110100` as unsigned8 using positional weights. |
| R3 | Encode decimal 37 as an eight-bit unsigned pattern. |
| R4 | Convert `E3` to eight binary digits and unsigned decimal. |
| R5 | State the unsigned range and pattern count for six bits. |
| R6 | Is unsigned8 decimal 256 exactly encodable? Explain. |
| R7 | Locate the MSB and LSB in a five-bit pattern and give their unsigned weights. |
| R8 | Explain why `1111` and `00001111` have equal unsigned values but different widths. |

<details>
<summary>Readiness answers — open after attempting</summary>

- R1: 1, 8, 128, 256, 65536.
- R2: 128 + 32 + 16 + 4 = 180.
- R3: 32 + 4 + 1 = 37; `00100101` (`25` in hex).
- R4: `1110 0011`; 14 × 16 + 3 = 227.
- R5: 0 through 63; 64 patterns.
- R6: No; 256 exceeds 255. At least nine unsigned bits are necessary.
- R7: positions 4 and 0, respectively; weights 16 and 1.
- R8: the added leading zero bits contribute zero; widths are four and eight.

</details>

Correct each missed prerequisite with a new example before progressing to the dependent concept. If you can convert with a calculator but cannot explain the steps, revisit the relevant lesson and demonstrate the method manually. Do not treat possession of previous files as evidence of mastery.

## 4. Terminology, notation and the representation contract

| Term / symbol | Meaning |
|---|---|
| Integer | Whole number, including negative numbers, zero and positive numbers. |
| Magnitude | Nonnegative absolute size of a value; for example, the magnitude of −5 is 5. |
| `n` | Declared width, a positive number of bits. |
| `i` | Position index; the rightmost bit is position 0. |
| `b_i` | The bit at position `i`, either 0 or 1. |
| MSB | Most significant bit, at position `n−1`. |
| LSB | Least significant bit, at position 0. |
| `U` | Unsigned numerical interpretation of the entire pattern. |
| `S` | Signed two's-complement interpretation of the entire pattern. |
| `2^n` | Two raised to the power `n`; `^` denotes exponentiation here. |
| `Σ` | Add the indicated terms; expanded sums are provided. |
| `[a, b]` | Inclusive interval from `a` through `b`. |
| `mod m` | The nonnegative remainder after division by positive integer `m`. |
| Endpoint | Smallest or largest value of a representation. |
| Complement | Bit inversion at a declared width: replace each 0 by 1 and each 1 by 0. |
| Sign extension | Widen a two's-complement pattern by repeating its original MSB on the left. |

A notation such as `signed8` in this lesson means eight-bit two's complement, not a universal programming-language type name. `unsigned8` means ordinary eight-bit unsigned binary. `0x` and `0b` are written base prefixes, not additional stored digits. Hex values display the logical high-order digits first; this is not an assertion about memory byte order.

Before interpreting a pattern, declare:

1. Input and notation (binary, hexadecimal or decimal value).
2. Declared bit width.
3. Interpretation (unsigned or signed two's complement).
4. Any additional constraints, such as a narrower allowed application interval.

For these integer examples, the scale is 1 and there is no fractional part. For multi-byte memory data you would also need a byte-order contract; that is lesson 11. A single byte does not need a multi-byte byte-order rule.

For example, `F` as an explicitly four-bit field means `1111`, which is −1 in two's complement. The same digit used to display the nonnegative mathematical numeral 15, or a declared eight-bit pattern `0F`, is not automatically a four-bit signed field. Do not silently decide the width from the significant digits of a value.

## 5. How two's complement works

### 5.1 Ordinary unsigned weights versus signed weights

Recall that unsigned binary assigns powers of two to all positions. In an eight-bit field, the leading weight is +128. In an eight-bit two's-complement field it becomes −128, and the other seven weights stay the same.

| Position | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Unsigned weight | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| Two's-complement weight | −128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| Example bits | 1 | 1 | 1 | 1 | 1 | 0 | 1 | 1 |

The unsigned value of this example is:

`U = 128 + 64 + 32 + 16 + 8 + 0 + 2 + 1 = 251`.

The signed value is:

`S = −128 + 64 + 32 + 16 + 8 + 0 + 2 + 1 = −5`.

The lower positions do not have negative weights simply because the leading bit is 1. Only the most significant position has the negative weight. Do not strip the leading bit and put a minus sign before the remaining magnitude.

### 5.2 Derive the general formula

For `n` bits, the unsigned formula from lesson 05 is:

$$
U=\sum_{i=0}^{n-1}b_i2^i.
$$

To obtain two's complement, change only the highest weight:

$$
S=-b_{n-1}2^{n-1}+\sum_{i=0}^{n-2}b_i2^i.
$$

Here the sum means adding every lower bit multiplied by its positive weight. For the special one-bit case, there are no lower terms, so that sum is zero. The one-bit signed values are 0 and −1.

Separating the highest unsigned term gives:

$$
U=b_{n-1}2^{n-1}+\sum_{i=0}^{n-2}b_i2^i.
$$

Subtracting twice the highest unsigned contribution yields:

$$
S=U-b_{n-1}2^n.
$$

Since the highest bit is either 0 or 1, this becomes a practical two-case rule:

- MSB = 0: `S = U` (zero or positive).
- MSB = 1: `S = U − 2^n` (negative).

An unsigned value at least `2^(n−1)` must have the MSB set. Therefore the second method can also use the numeric threshold:

$$
S=\begin{cases}U,&U<2^{n-1},\\ U-2^n,&U\geq 2^{n-1}.\end{cases}
$$

The two rules describe exactly the same mapping. We will use one as a calculation method and the other as a verification method. They are mathematically equivalent, but implementing them separately helps catch errors in weights, grouping and subtraction.

### 5.3 Enumerate every three-bit pattern

The three-bit signed weights are −4, +2 and +1. Enumerating a small width helps you see the whole representation instead of memorizing isolated examples.

| Pattern | Unsigned `U` | Negative-weight calculation | Signed `S` |
|---|---:|---|---:|
| `000` | 0 | 0 | 0 |
| `001` | 1 | 0 + 0 + 1 | 1 |
| `010` | 2 | 0 + 2 + 0 | 2 |
| `011` | 3 | 0 + 2 + 1 | 3 |
| `100` | 4 | −4 + 0 + 0 | −4 |
| `101` | 5 | −4 + 0 + 1 | −3 |
| `110` | 6 | −4 + 2 + 0 | −2 |
| `111` | 7 | −4 + 2 + 1 | −1 |

The same patterns sorted by **signed value** are:

```text
Signed value:  -4   -3   -2   -1    0    1    2    3
Pattern:      100  101  110  111  000  001  010  011
```

All eight patterns are used. The unsigned sequence is a different ordering of the same bit strings. An unsigned comparison is not necessarily a correct signed comparison.

## 6. Deriving signed ranges and understanding asymmetry

The minimum occurs when the only set bit is the negative-weight MSB. Thus:

$$
S_{\min}=-2^{n-1}.
$$

To maximize the value, set the MSB to zero and every positive-weight bit to one. From the unsigned range rule, the remaining `n−1` bits sum to `2^(n−1)−1`. Thus:

$$
S_{\max}=2^{n-1}-1.
$$

Combine these two endpoints:

$$
-2^{n-1}\leq S\leq 2^{n-1}-1.
$$

To count all integers in an inclusive interval, subtract the lower endpoint from the upper endpoint and add one:

$$
(2^{n-1}-1)-(-2^{n-1})+1=2^n.
$$

There are `2^(n−1)` negative integers, `2^(n−1)−1` strictly positive integers and one zero. The count matches the number of available patterns. Notice that zero is not positive or negative.

The range is asymmetric: the minimum has a magnitude one larger than the maximum. For eight bits, −128 fits but +128 does not. This is an important practical boundary, not a mistake in the formula.

| Width | Minimum | Maximum | Distinct patterns |
|---:|---:|---:|---:|
| 1 | −1 | 0 | 2 |
| 3 | −4 | 3 | 8 |
| 4 | −8 | 7 | 16 |
| 8 | −128 | 127 | 256 |
| 12 | −2048 | 2047 | 4096 |
| 16 | −32768 | 32767 | 65536 |
| 32 | −2147483648 | 2147483647 | 4294967296 |
| 64 | −9223372036854775808 | 9223372036854775807 | 18446744073709551616 |

The 64-bit numbers are reference examples, not a requirement to memorize large decimal constants. Derive them using powers of two. If your calculator cannot display exact large integers, keep the exact power expressions rather than rounding the endpoints.

### 6.1 Endpoint patterns

| Meaning | General pattern | Eight-bit pattern | Hex |
|---|---|---|---|
| Minimum | 1 followed by `n−1` zeros | `10000000` | `80` |
| Maximum | 0 followed by `n−1` ones | `01111111` | `7F` |
| Zero | All zeros | `00000000` | `00` |
| −1 | All ones | `11111111` | `FF` |

To prove that all ones means −1, add the negative leading weight to the sum of the positive weights:

`−2^(n−1) + (2^(n−1)−1) = −1`.

Zero is uniquely represented by all zeros: an MSB of one yields a negative result even when all lower bits are set, and when the MSB is zero every set lower bit contributes positively. There is no negative zero in this integer format.

### 6.2 Compare signed and unsigned ranges

At the same width the number of patterns is unchanged. Unsigned allocates all of them to nonnegative values; two's complement allocates half to negative values, leaving half for nonnegative values (including zero).

| Eight-bit pattern | Unsigned value | Signed value |
|---|---:|---:|
| `00` | 0 | 0 |
| `01` | 1 | 1 |
| `7F` | 127 | 127 |
| `80` | 128 | −128 |
| `FF` | 255 | −1 |

A leading 1 is a negative sign indicator only when the representation is two's complement (or another scheme with its own sign convention). In ordinary unsigned binary the leading weight is positive.

## 7. Why not simply store a minus sign? (Introductory comparison)

One possible signed format is **sign-magnitude**, which uses a sign indicator plus the unsigned magnitude encoded in the remaining bits. This is a different contract.

| Four-bit pattern | Unsigned | Sign-magnitude | Two's complement |
|---|---:|---|---:|
| `0000` | 0 | +0 | 0 |
| `0101` | 5 | +5 | 5 |
| `1000` | 8 | −0 | −8 |
| `1101` | 13 | −5 | −3 |
| `1111` | 15 | −7 | −1 |

In four-bit sign-magnitude, the magnitudes run from 0 to 7, and two distinct patterns represent zero. Two's complement uses those same 16 patterns for the 16 integers from −8 through 7, with a unique zero. Its algebra also makes fixed-width modular addition work consistently across signed and unsigned patterns. This is one reason it is useful in digital systems.

The sign-magnitude comparison is introductory. You do not need to implement it, learn other historical representations or study floating-point sign fields yet. Never assume sign-magnitude decoding applies to two's complement.

## 8. Decoding a signed binary or hexadecimal pattern

**Goal:** find the mathematical signed value of an existing pattern.

### 8.1 Method A — negative positional weights

1. Confirm that the bit pattern has the declared width and valid digits.
2. Label positions from right to left, starting at zero.
3. Give the highest position a negative weight and all other positions positive weights.
4. Multiply each weight by its bit and add all contributions.
5. Check that the answer lies within the signed range.

Example: decode `10110110` as signed8.

| Position | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Bit | 1 | 0 | 1 | 1 | 0 | 1 | 1 | 0 |
| Weight | −128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| Contribution | −128 | 0 | 32 | 16 | 0 | 4 | 2 | 0 |

`S = −128 + 32 + 16 + 4 + 2 = −128 + 54 = −74`.

### 8.2 Method B — unsigned value minus the modulus

1. Decode the entire input as unsigned, giving `U`.
2. Calculate the threshold `2^(n−1)` and modulus `2^n`.
3. If `U` is below the threshold, keep it.
4. Otherwise subtract the modulus once, not the threshold.
5. Confirm the signed range and verify with Method A.

For `10110110`, the hex digits are `B6` (group the bits as `1011 0110`).

`U = 11 × 16 + 6 = 176 + 6 = 182`.

`182 ≥ 128`, so `S = 182 − 256 = −74`. This agrees with Method A.

### 8.3 Roadmap examples — decode `D2` and `F0`

For `D2` under a signed8 contract:

- Hex expansion: `1101 0010`.
- Unsigned value: `13 × 16 + 2 = 210`.
- Signed value: `210 − 256 = −46`.
- Independent weighted check: `−128 + 64 + 16 + 2 = −46`.

For `F0` under the same contract:

- Hex expansion: `1111 0000`.
- Unsigned value: `15 × 16 = 240`.
- Signed value: `240 − 256 = −16`.
- Independent weighted check: `−128 + 64 + 32 + 16 = −16`.

The last example is also the illustrative mini-entry in `learning-notes.md`. Do not submit it as fresh independent mastery evidence.

### 8.4 Decode a non-byte-aligned width

A six-bit signed field contains `101011`. Its MSB has weight −32, not −128. The positive contributions are 8 + 2 + 1 = 11, so the signed value is −32 + 11 = −21.

Check: unsigned interpretation = 32 + 8 + 2 + 1 = 43; modulus = 64; 43 − 64 = −21.

If you display the same six bits in hex as `2B`, specify the width separately. Two hex digits can display eight binary positions; here the extra leading zeros are display padding outside the six-bit field, not a signed widening to eight bits. An actual signed widening would preserve the value using sign extension.

## 9. Encoding a mathematical signed value

### 9.1 Validate before converting

Given a mathematical integer `S` and declared width `n`:

1. Calculate the signed interval.
2. Reject any value below the minimum or above the maximum; do not silently discard high bits.
3. If `S` is nonnegative, encode `S` as an unsigned value of width `n`.
4. If `S` is negative, compute `U = 2^n + S` (equivalently `2^n − |S|`), then encode `U` as unsigned at width `n`.
5. Decode the resulting pattern as signed and compare to the original value.

Why does step 4 work? For a negative signed value, decoding requires `S = U − 2^n`. Rearranging gives `U = S + 2^n`. All valid negative values map to the upper half of the unsigned range. No separate sign character is stored.

### 9.2 Encode positive 37 and zero as signed8

The eight-bit interval is −128 through 127, so both values fit.

37 = 32 + 4 + 1, which gives `00100101` (`25`). The highest bit is 0, so decoding gives 37. Zero is `00000000`, or `00`. There is no distinct negative-zero encoding.

### 9.3 Encode −5 as signed8 using the modulus

Check `−128 ≤ −5 ≤ 127`.

`U = 256 − 5 = 251`.

`251 = 128 + 64 + 32 + 16 + 8 + 2 + 1`.

The bits are `11111011`, grouped as `1111 1011`, giving hex `FB`.

Decode to verify: `−128 + 64 + 32 + 16 + 8 + 2 + 1 = −5`.

### 9.4 Encode −18 as signed8

The value fits. Calculate `U = 256 − 18 = 238`. Positional decomposition is `128 + 64 + 32 + 8 + 4 + 2 = 238`. The pattern is `11101110`, or `EE`. Verify using hex `14 × 16 + 14 = 238`; `238 − 256 = −18`. Negative weights also give `−128 + 64 + 32 + 8 + 4 + 2 = −18`.

### 9.5 Encode the minimum negative value

For −128 under signed8, `U = 256 − 128 = 128`, which is `10000000` (`80`). The weighted decoding gives −128 directly. No positive signed8 representation of the magnitude 128 exists, so using the modulus method is especially straightforward here.

## 10. Invert every bit, then add one

### 10.1 Understand the operation

Bit inversion exchanges zeros and ones. When performed on a pattern with exactly `n` positions, the unsigned value of the inverted pattern is `(2^n−1)−U`: each position's old bit and new bit add to one. Adding 1 gives `2^n−U`.

If `U` is the pattern for a nonnegative magnitude `a` with `a > 0`, the new unsigned value is `2^n−a`. This is precisely the unsigned pattern needed to represent `−a` in two's complement, provided the target value is representable.

More generally, the invert-plus-one operation on a fixed-width pattern corresponds to modular negation. It preserves only `n` bits, giving `(-U) mod 2^n`. It yields the exact mathematical negation of a signed value only when that negation fits the signed range. Detailed binary arithmetic is next lesson; here we use only this small operation.

### 10.2 Encode −5 by inversion

```text
Width: 8 bits, target: -5 (fits)

Magnitude +5:     00000101
Invert each bit:  11111010
Add one:        + 00000001
                  --------
Result:           11111011  = FB
```

In decimal, inversion gives 250; adding one gives 251. This is the same pattern obtained with `256−5`. Check via negative weights from Section 9.3.

### 10.3 Encode −18 by inversion

```text
+18 as 8 bits:    00010010
Invert:           11101101
Add one:        + 00000001
                  --------
Result:           11101110  = EE
```

The inversion alone is `ED`, which is unsigned 237 or signed −19, not −18. Adding one is essential.

### 10.4 Decode a negative value by recovering its magnitude

For a negative pattern, applying the fixed-width invert-plus-one operation yields the unsigned magnitude. For `F6` signed8:

```text
Input:            11110110
Invert:           00001001
Add one:        + 00000001
                  --------
Magnitude bits:   00001010  = 10 (unsigned)
```

Because the original sign bit was 1 under a two's-complement contract, the original value was −10. Check: `246 − 256 = −10`.

This magnitude-recovery method also works for the minimum negative, if you interpret the output magnitude as unsigned. For `80`, the output is again `80`, whose unsigned value is 128, but whose signed8 value is still −128. Do not claim that it produced positive signed8 128.

### 10.5 Complement alone is not negation

If a pattern has signed value `S`, its inverted pattern has signed value `−S−1`. This follows from the negative-weight formula: summing the signed weights of all positions gives −1, and inversion selects the complementary positions. For signed8 +5, inversion produces `FA`, whose signed value is −6. The added one corrects that difference for representable negations.

For zero, invert-plus-one gives all ones plus one, so its fixed-width pattern is all zeros. It is not a second zero representation. For the minimum negative, the same-width modular result is the original pattern; exact mathematical negation is not representable. These cases are reviewed next.

## 11. Boundary conditions, invalid values and minimum-value negation

### 11.1 The minimum value exception

Under signed8, `−128` is valid and its exact negation is +128. But +128 is outside `[−128,127]`.

```text
Input:                 10000000   signed8 -128
Invert:                01111111
Add one:             + 00000001
                       --------
Fixed-width pattern:   10000000   signed8 -128
Mathematical negation: +128        NOT representable in signed8
```

The bit operation has returned the same pattern; this is not an exact signed answer. If exact +128 is required, select an adequate wider signed representation first or reject the request. A specified overflow policy may do something else, but never assume it silently. Real programming-language or hardware behavior depends on the operations and their contracts.

Example: sign-extend signed8 `80` to signed16 `FF80`, still −128. The mathematical +128 fits signed16 and is encoded as `0080`. That is a valid exact result under the new width.

### 11.2 Reject before truncation

| Request | Required decision | Reason |
|---|---|---|
| Encode +128 as signed8 | Reject | Above +127. |
| Encode −129 as signed8 | Reject | Below −128. |
| Encode −128 as signed8 | Accept | Exactly the lower endpoint. |
| Encode +127 as signed8 | Accept | Exactly the upper endpoint. |
| Encode +2.5 as a signed integer exactly | Reject | It is not an integer. |
| Decode `102` as binary | Reject | Digit 2 is not valid in base 2. |
| Decode `FF` without signedness | Report ambiguity | −1 signed8 or 255 unsigned8 are plausible when width is eight bits. |

If an explicitly specified eight-bit modular encoding is applied to +128, the raw residue is 128 (`80`). It represents −128 under signed8 and therefore does **not** preserve the requested mathematical value. In exact encoding tasks, reject such inputs. Do not treat truncation, saturation or modular reduction as automatic signed-integer rules.

### 11.3 Choosing a width for a signed value (reinforcement)

To choose a positive width, find the first `n` for which both inequalities `−2^(n−1) ≤ S` and `S ≤ 2^(n−1)−1` hold. For an application interval, check both endpoints. No logarithms are necessary.

Example: −33 fails signed6 (−32 through 31), but fits signed7 (−64 through 63). The minimum signed width is seven. Example: +64 fails signed7, but fits signed8. For an interval [−50,90], signed7 includes −50 but not 90; signed8 includes both. A representation may still need additional space for alignment or protocol rules later.

## 12. Sign extension — preserving value when widening

### 12.1 The rule and intuition

Widening means increasing the number of declared bit positions. With ordinary unsigned values we add leading zeros. With two's complement we must preserve the sign as well as the value.

**Sign extension:** when widening a signed two's-complement pattern, copy the old MSB into each newly added high-order position. Keep all original bits in order. The new width must be at least the old width; this is not a narrowing rule.

Example: `FB` (signed8 = −5) to signed16.

```text
Old:                    1111 1011
Old MSB:                1
New bits:     1111 1111
New:          1111 1111 1111 1011  = FFFB
```

The eight original bits remain unchanged; eight leading ones are inserted. The unsigned value of `FFFB` is `15×4096 + 15×256 + 15×16 + 11 = 65531`. The new modulus is 65536, so the signed value is `65531−65536 = −5`.

If you zero-extend `FB` instead, you get `00FB`, whose signed16 value is +251. That is suitable for preserving its *unsigned8* value when converting to unsigned16, not preserving its original signed8 value.

### 12.2 Why sign extension preserves the mathematical value

Let `m > n` be the new width, and let `U` be the old unsigned reading. For nonnegative signed values the MSB is zero. Adding leading zeros leaves `U` unchanged and the new sign is still zero, so `S` is unchanged.

For negative signed values, the added ones have unsigned weights from `2^n` through `2^(m−1)`. The sum is `2^m−2^n` (the sum of all weights up to the new highest, minus the old weights). The new unsigned reading is therefore:

$$
U_{\mathrm{new}}=U+2^m-2^n.
$$

Its signed value is:

$$
S_{\mathrm{new}}=U_{\mathrm{new}}-2^m=U-2^n=S.
$$

For the `FB` example, the added unsigned contribution is `65536−256 = 65280`; `251 + 65280 = 65531`. Subtracting 65536 recovers −5.

### 12.3 Worked widening examples

| Original contract and pattern | Signed value | New width | Sign-extended pattern | Verified signed value |
|---|---:|---:|---|---:|
| signed8 `F0` | −16 | 16 | `FFF0` | −16 |
| signed8 `7F` | 127 | 16 | `007F` | 127 |
| signed8 `80` | −128 | 16 | `FF80` | −128 |
| signed4 `D` (`1101`) | −3 | 8 | `FD` | −3 |
| signed5 `10011` | −13 | 8 | `11110011` (`F3`) | −13 |

For `F0` the unsigned value of `FFF0` is 65520; `65520−65536 = −16`. For signed5 `10011`, the original unsigned value is 19, so `19−32 = −13`. Extend using three ones to obtain `11110011`. Its unsigned value is 243, and `243−256 = −13`.

Do not confuse sign extension with merely formatting a hex numeral with more leading zeros. Do not infer byte order from these logical diagrams. Do not assume removing high bits preserves the value: first check the target range, then encode at the narrower width.

## 13. Engineering applications and trade-offs

The following examples are conceptual and synthetic. Actual data formats, API contracts and hardware documentation determine the real representation.

| Domain | Why signedness matters |
|---|---|
| Software engineering | Selecting a numeric type, checking ranges and interpreting serialized values correctly. |
| Data engineering | A schema must distinguish a signed measurement from a nonnegative count; otherwise the same raw bytes can become different values. |
| Backend engineering | Sender and receiver must agree on field width and signed interpretation. A valid pattern alone does not establish its business meaning. |
| DevOps / SRE | A negative diagnostic value could be meaningful or a sign of incorrect decoding; investigate the format before claiming a fault. |
| Sensor systems | Whole-number offsets or temperatures can be negative; a signed representation may fit the domain. |
| Machine learning / deep learning | Some quantized representations use signed integer storage; the numeric interpretation also depends on the specified scale and zero point. These are later topics. |
| AI infrastructure | Correct element widths and interpretations matter when validating model data and accelerator interfaces; a bit count alone does not establish a numeric format. |

Consider a fictional one-byte temperature field with the contract signed8, scale 1 degree Celsius per integer unit. `FB` means −5 degrees Celsius. If an ingestion process mistakenly interprets it as unsigned8, the value becomes +251. A service could produce a misleading alert even though the raw byte arrived unchanged. The correction is not to modify the data to look plausible: inspect the contract and verify the interpretation. If the contract also allows only −40 through 85, then a decoded −128 is representable but violates the application's allowed interval.

A signed representation provides negative values at the cost of a smaller nonnegative range than unsigned at the same width. A wider width accommodates larger magnitudes but uses more raw bits per independently stored element under identical no-overhead assumptions. For example, 10 eight-bit elements require 80 bits = 10 bytes, whereas 10 sixteen-bit elements require 160 bits = 20 bytes. Actual memory usage can include other overhead. Width alone does not determine performance.

Two's complement also permits signed and unsigned fixed-width addition to produce the same low-bit pattern for the same inputs; the interpretation and overflow tests differ. This follows because their mathematical values differ by multiples of `2^n`. You will learn the detailed addition and subtraction rules, carry, borrow and signed overflow in lesson 07. No programming-language behavior or physical processor implementation is assumed here.

## 14. Guided paper-based practical work

### Activity A — build a representation map

**Purpose:** visualize the relationship between signedness, width and range.

1. Use paper or a disposable notes document. Declare width four.
2. Write all 16 binary patterns from `0000` to `1111`. Do not skip leading zeros.
3. Label the weights −8, +4, +2, +1 and decode each signed value.
4. In a separate column, decode each as unsigned.
5. Recompute the signed values from the unsigned column, subtracting 16 when the MSB is one.
6. Highlight the minimum, maximum, zero and −1. Count the negative, positive and zero entries.
7. Compare the two calculations. Record discrepancies and corrections in `learning-notes.md`.

**Expected map:**

| Pattern | Unsigned | Signed |
|---|---:|---:|
| `0000` | 0 | 0 |
| `0001` | 1 | 1 |
| `0010` | 2 | 2 |
| `0011` | 3 | 3 |
| `0100` | 4 | 4 |
| `0101` | 5 | 5 |
| `0110` | 6 | 6 |
| `0111` | 7 | 7 |
| `1000` | 8 | −8 |
| `1001` | 9 | −7 |
| `1010` | 10 | −6 |
| `1011` | 11 | −5 |
| `1100` | 12 | −4 |
| `1101` | 13 | −3 |
| `1110` | 14 | −2 |
| `1111` | 15 | −1 |

This is expected mathematical ground truth, not an observation of your own work. To generalize, construct an eight-bit map by describing the two contiguous unsigned intervals 0–127 and 128–255 and their signed mappings. You need not write all 256 rows.

### Activity B — encode and independently check

For signed8 values −27, +54 and −1:

1. Derive the signed range and check each input.
2. For nonnegative values use positional conversion; for negatives calculate the unsigned residue.
3. Encode the result to eight bits and hex.
4. For the negative examples also use invert-plus-one on the magnitude.
5. Independently decode by negative weights and compare to the original.

Expected: −27 gives `E5` (`11100101`), +54 gives `36` (`00110110`), and −1 gives `FF` (`11111111`). For −27, `256−27=229`; weighted check `−128+64+32+4+1=−27`. For +54, `32+16+4+2=54`. For −1, all signed weights sum to −1.

### Activity C — widen and test a boundary

1. Decode signed8 `E9`.
2. Sign-extend to signed16.
3. Zero-extend the original as a comparison and decode both results as signed16.
4. Try to encode +128 and −129 as signed8. Record rejection rather than an invented exact pattern.
5. Explain why negating signed8 `80` is not representable at the original width.

Expected: `E9` has unsigned value 233 and signed value −23. The sign-extended `FFE9` has unsigned value 65513 and signed value −23. The zero-extended `00E9` has value +233. Both out-of-range encoding requests must be rejected. Exact negation of −128 requires a format supporting +128.

**Safety and tools:** no files or devices need to be inspected or changed for these activities. If using an optional calculator, keep to synthetic values, check base/width/signedness settings, and do not mistake a decimal display or a host's storage format for the declared representation. Paper is sufficient. Record actual tool output only if actually obtained; otherwise label it not observed.

**Required learner evidence:** one completed map, three encoding traces, one widening and comparison trace, boundary rejection explanations, and independent checks. Keep supplied input, manual derivations, expected results, actual observed results (if any), corrections and evidence IDs distinct.

## 15. Common mistakes and troubleshooting

| Mistake | Why it fails | Correction |
|---|---|---|
| Treating the MSB as a separate minus sign | Two's complement uses a negative positional weight. | Decode every weighted bit. |
| Assuming every leading-one pattern is negative | Signedness and width are not inherent in the digits. | Declare the representation first. |
| Using `2^n−1` as the signed maximum | This is the unsigned maximum. | Use `2^(n−1)−1` for signed maximum. |
| Using a symmetric signed range | One extra negative value exists. | Derive both endpoints independently. |
| Subtracting `2^(n−1)` when decoding a negative | The difference between the two highest weights is `2^n`. | Subtract the full modulus. |
| Inverting without adding one | Inversion produces `−S−1`. | Apply the complete fixed-width operation when appropriate. |
| Adding leading zeros to a negative signed value | It can change the signed value. | Repeat the original sign bit when widening. |
| Dropping leading bits without checking | It can change the width and interpretation. | Check the target range before narrowing. |
| Negating the minimum negative as though it fits | Its positive magnitude exceeds the signed maximum. | Reject, widen or apply a declared policy. |
| Assuming a calculator uses the desired width | Some tools have a different width or interpretation. | Verify settings or use manual arithmetic. |
| Assuming signed overflow always wraps | Runtime behavior is contract-specific. | Separate exact mathematical result from specified stored pattern. |

When you get conflicting values, preserve the original input. Recheck digit validity, declared width, sign convention, positional weights, unsigned conversion, modulus and arithmetic in that order. If the disagreement remains, record the uncertainty rather than choosing the result that looks familiar.

## 16. Independent practice — solve before opening the key

Show the declared contract and all manual steps. For negative decodes, use both methods; for encodes, verify by decoding. Keep the worked examples and practice evidence separate from the later fresh assessment.

| ID | Task |
|---|---|
| P1 | Derive the signed range, number of negative values and number of positive values for five bits. |
| P2 | Derive the signed range and pattern count for ten bits. |
| P3 | Explain the unique zero and all-ones pattern for seven bits. |
| P4 | Decode `10101` as signed5 and unsigned5. |
| P5 | Decode signed8 `A6` by negative weights and unsigned-minus-modulus. |
| P6 | Decode signed8 `3C` and explain why the unsigned value is the same. |
| P7 | Decode signed16 `FE7C`. |
| P8 | Encode +19 as signed6. |
| P9 | Encode −12 as signed8 using both modulus and inversion. |
| P10 | Encode −45 as signed8 and verify by decoding. |
| P11 | Encode the signed6 minimum and maximum. |
| P12 | Decide whether −257 and +255 fit signed9; justify separately. |
| P13 | Find the minimum signed width for −65. |
| P14 | Find the minimum signed width for +63. |
| P15 | Widen signed8 `A0` to signed16. |
| P16 | Widen signed5 `01101` to signed8. |
| P17 | Compare sign and zero extension of signed8 `C4` into signed16. |
| P18 | Explain what happens to the fixed-width pattern when signed4 minimum is negated, and whether the exact negation fits. |
| P19 | Interpret `1001` as unsigned4, sign-magnitude4 and two's complement4. |
| P20 | A one-byte field shows `90`, but no signedness is specified. State two interpretations and the missing evidence. |

<details>
<summary>Practice answer key — consult after completing the attempt</summary>

- P1: −16..15, 16 negative, 15 positive, one zero. Count 32.
- P2: −512..511, 1024 patterns; powers are `2^9=512` and `2^10=1024`.
- P3: all zeros is the only zero. All ones gives `−64+(64−1)=−1`.
- P4: unsigned `16+4+1=21`; signed `−16+4+1=−11`; check `21−32=−11`.
- P5: `1010 0110`; unsigned `10×16+6=166`; signed `166−256=−90`; weighted `−128+32+4+2=−90`.
- P6: `0011 1100`; `3×16+12=60`; MSB zero, so signed and unsigned both 60.
- P7: unsigned `15×4096+14×256+7×16+12=65148`; signed `65148−65536=−388`; weighted `−32768+16384+8192+4096+2048+1024+512+64+32+16+8+4=−388`.
- P8: `19=16+2+1`; `010011`; within −32..31; MSB zero.
- P9: `256−12=244`; `11110100` (`F4`). Magnitude `00001100`, invert `11110011`, add one. Decode `244−256=−12`.
- P10: `256−45=211`; `11010011` (`D3`); check `−128+64+16+2+1=−45`.
- P11: signed6 minimum −32 is `100000`; maximum +31 is `011111`.
- P12: signed9 range −256..255; −257 does not fit; +255 fits exactly at the upper endpoint.
- P13: signed7 range −64..63 excludes −65; signed8 includes it. Minimum eight bits.
- P14: signed6 maximum 31 is too small; signed7 maximum 63 fits. Minimum seven bits.
- P15: `FFA0`; original `160−256=−96`; new `65440−65536=−96`.
- P16: `00001101` (`0D`), value +13 before and after.
- P17: original signed value `196−256=−60`; sign extension `FFC4` gives `65476−65536=−60`; zero extension `00C4` gives +196.
- P18: signed4 minimum `1000` = −8. Invert to `0111`, add one to obtain `1000` again. Exact +8 is outside −8..7.
- P19: unsigned 9; sign-magnitude −1; two's complement `−8+1=−7`.
- P20: unsigned8 `9×16=144`; signed8 `144−256=−112`. Need the specified signedness/representation; do not choose based on plausibility.

</details>

Use the key to diagnose reasoning, not merely to count matching answers. For each missed problem identify the faulty rule and solve a new problem of the same type without the key. If you can solve only while following a worked example, your competency is guided rather than independent.

## 17. Fresh mastery assessment and remediation

Attempt this assessment without consulting the worked examples or answers. The cases here differ from the practice cases. A powers-of-two table constructed by you is permitted; perform the calculations manually before supplementary tool checks. Save the initial attempt, including any errors. If you have already read the key, create a new variant or ask a reviewer to select new inputs before claiming independence.

### Gate A — range and endpoints

1. Derive the signed11 interval, total pattern count, negative count and positive count.
2. For signed7, give the binary patterns and values for minimum, maximum, zero and −1; derive the endpoint rules rather than reciting them.
3. Explain why there is one zero, one extra negative value, and why negating the minimum does not fit at the same width.

### Gate B — four mixed encoding and decoding cases

| ID | Required independent task |
|---|---|
| B1 | Encode −35 in signed8; use modulus and invert-plus-one, then decode. |
| B2 | Encode +22 in signed6; verify using positional weights. |
| B3 | Decode signed8 `B9` using both methods; also give its unsigned value. |
| B4 | Decode signed9 `100001011` using both methods. |

### Gate C — widening

Sign-extend signed8 `D9` to signed16, then compare with zero extension. Demonstrate the original and new signed values using the unsigned-minus-modulus method. Explain why the original MSB is repeated.

### Gate D — boundary and interpretation reasoning

Reject or accept each of the following exact encoding requests and explain why: −513 as signed10; +512 as signed10; −512 as signed10. Explain what the single byte `A5` could mean if signedness were not specified. Finally, explain why complementing a representable signed integer without adding one is not exact negation in general.

<details>
<summary>Mastery assessment key — open only after the independent attempt</summary>

**Gate A:**

1. `2^10=1024`, so the range is −1024..1023. There are 2048 patterns, 1024 negative values, 1023 positive values and one zero.
2. Signed7: minimum `1000000` = −64; maximum `0111111` = 63; zero `0000000` = 0; −1 `1111111` = −1. Derive from weights −64, 32, 16, 8, 4, 2, 1.
3. With MSB one, even all positive weights sum to one less than the negative weight magnitude, so all these values are negative. With MSB zero, only all-zero bits give zero. Therefore there are 64 negative values versus 63 positive values in signed7; +64 cannot fit.

**Gate B:**

- B1: −35 fits. `256−35=221` (`DD`, `11011101`). Magnitude `00100011`; invert `11011100`; add one `11011101`. Weighted decode `−128+64+16+8+4+1=−35`.
- B2: +22 fits signed6. `16+4+2=22`, pattern `010110`; highest bit is zero, so signed decoding is also 22.
- B3: `B9` expands to `10111001`; unsigned `11×16+9=185`; signed `185−256=−71`; weighted `−128+32+16+8+1=−71`.
- B4: `100001011` unsigned `256+8+2+1=267`; signed `267−512=−245`; weighted `−256+8+2+1=−245`.

**Gate C:** `D9` unsigned `13×16+9=217`, signed `217−256=−39`. Sign-extended `FFD9` unsigned `65497`, signed `65497−65536=−39`. Zero-extended `00D9` is positive 217. Repeating the original MSB preserves the signed value because the added unsigned weights equal the difference between the new and old moduli for a negative input.

**Gate D:** signed10 interval −512..511; reject −513 and +512; accept −512 (`1000000000`). `A5` as unsigned8 is 165, as signed8 is `165−256=−91`. Missing signedness must be resolved from the contract. The sum of all signed weights is −1, so inversion produces `−S−1`, not `−S`; exact negation also requires a representable result.

</details>

### 17.1 Acceptance criteria for lesson mastery

| Criterion | Required evidence for score 2 |
|---|---|
| Range and endpoints | All Gate A tasks correct independently, with derivation; no endpoint errors. |
| Mixed encode/decode | All four Gate B cases correct, with independent checks and declared widths. |
| Sign extension | Gate C complete and correct, including zero-extension contrast. |
| Boundary reasoning | Gate D correct, including rejection before truncation and unknown signedness. |
| Conceptual understanding | Explain sign-magnitude contrast, negative weights, range asymmetry and why width matters. |
| Evidence integrity | Original attempts retained, manual reasoning and a second check, no invented observations or copied key claimed as mastery. |
| Safety | Only authorized synthetic data and non-destructive learning activities. |

Use the module's 0/1/2 scale: 0 = cannot demonstrate; 1 = partial or guided performance; 2 = independent, correct, explained and evidenced. The roadmap requires all endpoints, range, four mixed cases and one sign-extension case to be correct independently. Any boundary error requires retest. This lesson also checks explicit rejection and interpretation reasoning; these are not substitutes for the required cases. Safety and evidence-integrity vetoes cannot be offset by correct answers. Notes alone do not establish mastery.

### 17.2 Remediate before declaring mastery

If a gate fails, preserve the failed attempt, identify its cause, review the appropriate section and then attempt a fresh variation without assistance. Examples of fresh variants (use only for the relevant failed skill, and choose new inputs again if the answers are already known):

| Failed skill | Fresh variation strategy |
|---|---|
| Range or endpoint | Choose width 13; derive interval and endpoint patterns without looking them up. |
| Encoding negatives | Choose signed8 −52 and verify by both modulus and inversion, then decode. |
| Decoding negatives | Choose signed8 `CB`, use both decode methods and compare. |
| Widening | Choose signed8 `93`, widen to signed16 and compare to zero extension. |
| Boundary rejection | Choose a width not used in the failed attempt; test one below minimum and one above maximum. |

A retest must exercise the same failed competency and be genuinely fresh. If alone, choose new operands before computing the expected answers and independently check by both methods; label the assessment self-assessed. If a reviewer is available, request independently selected cases. Do not mark an unresolved requirement complete.

| Evidence record | Learner entry |
|---|---|
| Date / environment / input version | — |
| Prerequisite diagnostic result | Not assessed |
| Gate A evidence and score | Not assessed |
| Gate B evidence and score | Not assessed |
| Gate C evidence and score | Not assessed |
| Gate D evidence and score | Not assessed |
| Safety and evidence integrity | Not assessed |
| Error / correction / fresh retest IDs | — |
| Lesson mastery score (0/1/2) | Not assessed |

Record these entries in `learning-notes.md`. Completing this lesson does not independently establish module, project or Stage 0 completion.

## 18. Summary and next-lesson handoff

Two's complement is a fixed-width integer interpretation in which the most significant bit has weight `−2^(n−1)` and the remaining bits have positive powers-of-two weights. It maps every `n`-bit pattern to exactly one integer in the interval `[−2^(n−1), 2^(n−1)−1]`, with `2^n` patterns and a unique zero. If the MSB is zero, signed and unsigned values agree; otherwise subtract `2^n` from the unsigned reading. For exact encoding, check the range first; negative values map to the unsigned residue `2^n+S`. Inverting all bits and adding one gives modular negation, but the minimum signed value cannot be negated exactly at the same width. Sign extension repeats the original MSB and preserves the signed value; zero extension does not preserve a negative signed value.

Before progressing, independently explain the different meanings of `7F`, `80` and `FF`, encode a fresh negative value, decode a fresh negative pattern with two methods, and widen one signed pattern without changing its mathematical value. Retain your own calculations and complete the mastery gate.

**Next scheduled file:** `07-binary-addition-subtraction-overflow-and-carry.md`. You will study fixed-width binary addition and subtraction, carry, borrow, stored versus exact results and the distinction between unsigned and signed overflow. Wait for explicit instruction before beginning the next file.
