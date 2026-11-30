# 05 — Unsigned Integers and Representable Ranges

**Version:** 1.0 | **Level:** Complete beginner | **Depth:** M — independent mastery

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `02-Number-Systems-and-Digital-Data-Representation/`  
**File:** `05-unsigned-integers-and-representable-ranges.md`

**Previous lesson:** [04 — Decimal and Binary Units](04-decimal-and-binary-units-kb-kib-mb-mib-gb-gib.md). The direct technical prerequisites are lessons 01–03. Use [learning-notes.md](learning-notes.md), especially Sections 4 and 5.5, to record calculations and mastery evidence. All examples in this lesson are illustrative mathematical data, not observations of your computer.

## 1. Introduction — why a finite representation has a limit

Suppose a device records the number of items in a container. Its data format allocates exactly four bits for the count. What happens if there are sixteen items?

We can write the mathematical integer 16 on paper without difficulty. However, the four-bit field cannot represent that value using ordinary unsigned binary notation. Its largest value is 15. The binary numeral for 16, `10000`, requires five bits.

This is not a limitation of mathematics. It is a limitation of the chosen **representation**. A finite field has a finite number of positions and consequently a finite number of distinct patterns. As engineers, we must understand those limits before selecting a format, accepting input, or storing a result.

An **integer** is a whole number, such as −3, 0 or 42. An **unsigned integer representation** is a way to encode nonnegative integers (zero and positive integers) as bits. In the ordinary unsigned binary representation studied here, every position contributes a nonnegative power of two. There is no separate sign bit.

A **fixed-width** representation has a declared number of bit positions. Width is part of the contract, not a property we can always recover from a displayed numeral. The numeral `101` has value 5, but it can describe a three-bit field, or the significant digits of an eight-bit field `00000101`.

```text
Mathematical value: 16
          |
          v
Unsigned four-bit contract: [0, 15]
          |
          +-- Does the value fit? No
          |
          +-- Reject or explicitly select a wider contract
              (do not silently discard information)
```

This lesson teaches you to derive that interval, choose the required width, encode and decode values, and recognize failures before storing them. You will use these skills later when reading data types, designing data schemas, sizing counters and interpreting binary records.

## 2. Learning objectives and depth boundaries

By the end of the lesson, independently:

- Define unsigned integer, fixed width, representable range, endpoint and pattern count.
- Calculate the unsigned value of a pattern using positional weights.
- Derive the minimum, maximum and number of possible values for any declared positive bit width.
- Explain why the maximum is one less than the pattern count.
- Encode valid decimal integers into exact-width binary and hexadecimal representations and decode them back.
- Determine the smallest positive bit width sufficient to represent a stated maximum.
- Distinguish representation-level possibilities from application-level allowed values.
- Reject out-of-range or invalid inputs before truncating, padding or storing them.
- Explain what an explicitly selected modulo policy does, without assuming universal programming-language behavior.
- Produce manual workings, independent verification and fresh mastery evidence.

**M — master now:** ordinary unsigned positional interpretation, range derivation, bit counts, boundaries, encoding/decoding, width selection and range validation.

**I — introduce now:** application-level restrictions, the possibility of explicit modular conversion, the trade-off between unsigned and signed formats, and the cost of choosing a wider field.

**D — defer:** signed encodings and sign extension (lesson 06), binary column arithmetic, carry, borrow and overflow flags (07), fractional formats (08–09), byte order (11), actual instruction semantics and circuit design (subsequent computer fundamentals modules), language-specific integer conversion, promotions, arbitrary precision and implementation of safe arithmetic (later programming stages).

No programming, assembly, logarithms, electronic circuit design or paid tools are required. Use paper, pencil, a powers-of-two table you can construct, and an ordinary calculator only for supplementary verification after manual work.

## 3. Prerequisites and readiness diagnostic

Use evidence from lessons 01–03, not merely the existence of those files. Recall powers, positional weights, repeated division, hexadecimal grouping, bit widths, MSB and LSB. Lesson 04 provides the vocabulary for later storage estimates but does not change the mathematical range rule.

Before reading the answers, solve these short tasks on paper.

| ID | Recall task |
|---|---|
| R1 | Evaluate `2^0`, `2^4`, `2^7` and `2^8`. |
| R2 | Evaluate `10110₂` using positional weights. |
| R3 | Convert decimal 19 to binary using division by 2. |
| R4 | Expand hex `3B` into eight bits and find its decimal value. |
| R5 | How many distinct bit patterns exist at a width of six bits? |
| R6 | Why do `101` and `00000101` have equal unsigned values but different widths? |
| R7 | Divide 53 by 2 and give its quotient and remainder; verify by multiplication. |

<details>
<summary>Readiness answers — open after attempting</summary>

- R1: 1, 16, 128, 256.
- R2: 16 + 4 + 2 = 22.
- R3: 19 ÷ 2 = 9 r1; 9 ÷ 2 = 4 r1; 4 ÷ 2 = 2 r0; 2 ÷ 2 = 1 r0; 1 ÷ 2 = 0 r1. Reverse the remainders: `10011`.
- R4: `0011 1011`; 3 × 16 + 11 = 59.
- R5: 2^6 = 64.
- R6: added leading zero weights contribute nothing; widths are three and eight respectively.
- R7: quotient 26, remainder 1; 2 × 26 + 1 = 53.

</details>

If any prerequisite is missing, revisit the relevant lesson, solve a new case and record the result. In particular, do not advance while unable to distinguish a pattern's width from its value or to convert binary to decimal independently.

## 4. Fundamental terminology and notation

| Term / symbol | Meaning in this lesson |
|---|---|
| `n` | Declared width, a positive whole number of bits. |
| `i` | Bit position counted from 0 on the right. |
| `b_i` | The digit at position i; it is either 0 or 1. |
| `2^i` | Positional weight; `^` means exponentiation in this lesson. |
| `U` | The decoded unsigned integer. |
| `M` | Largest value the application needs to represent, when selecting a width. |
| `Umax` | Greatest value representable at the chosen width. |
| `Σ` | Sum (add all the indicated terms). |
| `[a,b]` | Inclusive range, including both endpoints a and b. |
| `≤` / `≥` | Less than or equal to / greater than or equal to. |
| `mod` | Nonnegative remainder after division by a positive modulus. |
| MSB / LSB | Most / least significant bit in the logical positional pattern. |

`(1101)_2`, `1101₂` and `0b1101` are written ways to identify a binary numeral. `0xD` identifies a hexadecimal numeral. The prefixes and grouping spaces are notation, not extra stored bits. Plain integers in explanations are decimal unless otherwise labeled.

The diagrams show positions in logical high-to-low significance order. They do not describe physical memory addresses, bus timing, actual hardware measurements or byte transmission order.

## 5. How ordinary unsigned binary interpretation works

In a decimal number such as 347, the digits have different weights: 3 × 100, 4 × 10 and 7 × 1. In binary, the same principle uses powers of two instead of ten. A bit set to 1 includes its weight in the sum; a bit set to 0 contributes zero.

For an n-bit pattern:

```text
Position:   n−1    n−2    ...     2     1     0
Pattern:   b_n−1  b_n−2   ...    b_2   b_1   b_0
Weight:    2^(n−1) ...            4     2     1
```

The mathematical rule is:

$$U = \sum_{i=0}^{n-1} b_i \times 2^i$$

Read it as: add the contribution of each bit, starting at position zero and ending at position n−1. There are exactly n terms. Expanded for four bits:

$$U = b_3\times8+b_2\times4+b_1\times2+b_0\times1$$

### 5.1 Worked example: decode a four-bit pattern

Given `1011`, width 4, unsigned:

| Position | Weight | Bit | Contribution |
|---:|---:|---:|---:|
| 3 | 8 | 1 | 8 |
| 2 | 4 | 0 | 0 |
| 1 | 2 | 1 | 2 |
| 0 | 1 | 1 | 1 |

Add: 8 + 0 + 2 + 1 = 11. Verify independently by grouping four bits as hex `B`, whose decimal value is 11.

The MSB has weight 8, not a negative weight. All bits are magnitude positions under this contract. A leading 1 does **not** mean a negative value here. Signed interpretation is a different contract, studied in the next lesson.

### 5.2 Width and leading zeros

| Declared width | Pattern | Unsigned decimal value |
|---:|---|---:|
| 3 | `101` | 5 |
| 4 | `0101` | 5 |
| 8 | `00000101` | 5 |

The numeric value is unchanged by adding zeros to the left. Nevertheless, the different widths have different maximum representable values. Appending a zero to the right instead doubles the integer: `1010₂` is 10, not 5.

## 6. Deriving the unsigned range and pattern count

### 6.1 Enumerate all possibilities first

A bit has two possible states. With three bits, every choice for the first bit can be combined with every choice for the second and third bits:

```text
First bit 0:  000  001  010  011
First bit 1:  100  101  110  111
              4 patterns + 4 patterns = 8 patterns
```

| Three-bit pattern | Calculation | Unsigned value |
|---|---|---:|
| `000` | 0 + 0 + 0 | 0 |
| `001` | 0 + 0 + 1 | 1 |
| `010` | 0 + 2 + 0 | 2 |
| `011` | 0 + 2 + 1 | 3 |
| `100` | 4 + 0 + 0 | 4 |
| `101` | 4 + 0 + 1 | 5 |
| `110` | 4 + 2 + 0 | 6 |
| `111` | 4 + 2 + 1 | 7 |

There are 8 different patterns but the largest value is 7. Zero is one of the eight values.

For n positions, each has two choices, so multiply 2 by itself n times:

$$\text{pattern count} = 2^n$$

Adding one more position doubles the number of possible patterns. The first half has a new leading zero and the second half has a new leading one. In the second half the new leading weight adds exactly `2^n` to the old values. Thus the two halves do not overlap, and there are no missing integers between them. Starting from one bit (`0`, `1`), this argument explains why ordinary unsigned binary uses each pattern for a different consecutive nonnegative integer.

### 6.2 Derive the minimum

Every positional weight is positive. The smallest sum is obtained when all bits are zero:

$$U_{min}=0$$

Zero fits any positive bit width. Negative integers and noninteger fractions do not belong to this representation's value set.

### 6.3 Derive the maximum using a finite sum

Every positional weight is included when every bit is one. For four bits, `1111` is 8 + 4 + 2 + 1 = 15. For n bits, call the sum S:

```text
 S = 1 + 2 + 4 + ... + 2^(n−1)
2S =     2 + 4 + ... + 2^(n−1) + 2^n
--------------------------------------
2S − S = 2^n − 1
     S = 2^n − 1
```

For one bit the sum is simply 1; the same result holds. The intermediate terms cancel because the second row is the first multiplied by two. This is a finite geometric sum: successive terms double. No advanced series mathematics is required.

Therefore:

$$U_{max}=2^n-1$$

$$0\leq U\leq 2^n-1$$

Here the interval includes **integers only**. Another check is to count the integers between zero and the maximum, inclusive: `(2^n − 1) − 0 + 1 = 2^n`.

### 6.4 Visualize the upper boundary

```text
Four-bit unsigned integer
0000  0001  0010    ...    1110  1111
  0     1     2     ...      14    15
                                   |
                         last legal pattern

Next integer: 16 = 10000₂ (five bits needed)
```

Do not confuse `2^n` with the maximum. `2^n` is the first nonnegative integer above the range. In ordinary binary, it is a 1 followed by exactly n zeros; that numeral is n+1 bits long.

## 7. Common widths, ranges and endpoint patterns

| Width n (bits) | Minimum | Maximum | Pattern count |
|---:|---:|---:|---:|
| 1 | 0 | 1 | 2 |
| 2 | 0 | 3 | 4 |
| 3 | 0 | 7 | 8 |
| 4 | 0 | 15 | 16 |
| 8 | 0 | 255 | 256 |
| 10 | 0 | 1,023 | 1,024 |
| 12 | 0 | 4,095 | 4,096 |
| 16 | 0 | 65,535 | 65,536 |
| 32 | 0 | 4,294,967,295 | 4,294,967,296 |
| 64 | 0 | 18,446,744,073,709,551,615 | 18,446,744,073,709,551,616 |

Derive the table yourself. Start with 2^0 = 1, repeatedly double, and subtract one for the maximum. For example, 2^10 = 1024, therefore the ten-bit maximum is 1023. For 16 bits, 2^16 = 65536, so the maximum is 65535. You need not memorize every large decimal endpoint; you must be able to derive it and preserve exactness.

| Width | Minimum binary | Maximum binary | Maximum hex (logical notation) |
|---:|---|---|---|
| 4 | `0000` | `1111` | `F` |
| 8 | `00000000` | `11111111` | `FF` |
| 12 | `0000 0000 0000` | `1111 1111 1111` | `FFF` |
| 16 | `0000 0000 0000 0000` | `1111 1111 1111 1111` | `FFFF` |

Hexadecimal is particularly convenient for widths divisible by four. For widths that are not, you may temporarily left-pad the numeral to form groups of four, but must retain the original width separately. For example, the six-bit maximum `111111` becomes `0011 1111` for display as `3F`. Those two temporary leading zeros are not additional positions of the six-bit field.

Not every processor or programming environment offers every possible width as an individual native type. The mathematical formula applies to the declared ordinary unsigned field, not necessarily to the total space occupied by an object or a machine's word size.

## 8. Encoding a decimal integer at a declared width

**Encoding** here means choosing the bit pattern that represents a given mathematical value under the agreed contract. First check the contract, then convert. Do not convert and cut off bits simply to make the result fit.

```text
Given exact value and declared width
                |
                v
Is width a positive whole number? -- No --> Invalid contract
                | Yes
                v
Is value an integer in [0, 2^n−1]? -- No --> Reject exact encoding
                | Yes
                v
Convert to ordinary binary
                |
                v
Left-pad with zeros to exactly n bits
                |
                v
Decode independently; compare with original value
```

### 8.1 Roadmap example: encode decimal 200 as unsigned8

The shorthand `unsigned8` means an unsigned integer with exactly eight value bits for this exercise. It is not a claim about a particular language's type name.

1. Width n = 8; maximum = 2^8 − 1 = 255.
2. Check `0 ≤ 200 ≤ 255`: valid.
3. Subtract the largest available weights, from left to right.

| Position | Weight | Remaining before | Bit | Remaining after |
|---:|---:|---:|---:|---:|
| 7 | 128 | 200 | 1 | 72 |
| 6 | 64 | 72 | 1 | 8 |
| 5 | 32 | 8 | 0 | 8 |
| 4 | 16 | 8 | 0 | 8 |
| 3 | 8 | 8 | 1 | 0 |
| 2 | 4 | 0 | 0 | 0 |
| 1 | 2 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 | 0 |

Output: `11001000`. There are exactly eight bits and the remainder is zero. Group `1100 1000` to get hex `C8`.

Independent verification: 12 × 16 + 8 = 192 + 8 = 200. Both representations encode the original integer exactly.

### 8.2 Encode decimal 38 as unsigned8 using repeated division

First confirm 38 is within 0–255. Divide the value by two until the quotient becomes zero.

| Dividend | Quotient | Remainder |
|---:|---:|---:|
| 38 | 19 | 0 |
| 19 | 9 | 1 |
| 9 | 4 | 1 |
| 4 | 2 | 0 |
| 2 | 1 | 0 |
| 1 | 0 | 1 |

Read the remainder column upward: `100110`. Add two leading zeros to obtain `00100110`. Group as `0010 0110` → hex `26`.

Verify by positional weights: 32 + 4 + 2 = 38. Hex check: 2 × 16 + 6 = 38.

### 8.3 Encode endpoints without guessing

For unsigned8 zero, the output is `00000000` (hex `00`). For unsigned8 maximum 255, the output is `11111111` (hex `FF`). The range includes both endpoints. A seven-bit field cannot hold 255, because its maximum is 127. Widening a valid unsigned pattern by adding leading zero bits preserves the value; changing the schema width still requires an explicit design decision.

## 9. Decoding a pattern at a declared width

**Decoding** means applying the representation contract to an input pattern and recovering its meaning. Check that the input contains only permitted digits, that its declared width agrees with the format, and that you know the intended interpretation.

For an exact-width binary field, reject a wrong-length bit string unless the surrounding format explicitly allows a shorter written numeral to be padded. A formatted hexadecimal numeral may need grouping zeros; this is different from silently filling missing bytes in a record.

### 9.1 Roadmap example: decode `D2` as unsigned8

Hex digits D and 2 map to four-bit groups `1101` and `0010`. Together: `11010010`.

```text
Position:  7   6   5   4   3   2   1   0
Weight:  128  64  32  16   8   4   2   1
Bit:       1   1   0   1   0   0   1   0
```

Sum: 128 + 64 + 16 + 2 = 210.

Independently: D = 13, so 13 × 16 + 2 = 208 + 2 = 210. The value is within the eight-bit range.

### 9.2 Decode an unsigned12 value

Input `A35`, width 12, logical hexadecimal notation. Expand:

```text
 A     3     5
1010  0011  0101
```

Hex weights: 10 × 256 + 3 × 16 + 5 = 2560 + 48 + 5 = 2613.

Binary weights: 2048 + 512 + 32 + 16 + 4 + 1 = 2613. Maximum of unsigned12 is 4095, so the decoded value fits.

### 9.3 Invalid or ambiguous input

| Input and contract | Decision | Reason |
|---|---|---|
| `101201`, exact six-bit binary | Reject | Digit 2 is invalid in binary. |
| `1G`, two hex digits | Reject | G is not a hex digit. |
| `101`, exact eight-bit binary field | Reject as supplied | Length differs; do not invent missing data. |
| `101`, ordinary binary numeral to be encoded as unsigned8 | Accept after range check and left-padding | It describes value 5, not a claimed complete eight-bit field. |
| `FF`, no specified interpretation | Meaning undetermined | It is a hex pattern/numeral; field width and semantic interpretation need context. |

No byte-order assumptions are required for these logical representations. The order in which multibyte fields are stored or transmitted is a later topic.

## 10. Choosing the minimum bit width

Engineers often start with a requirement rather than a known width: for example, a field must support every nonnegative integer through 1000. What is the smallest positive bit width that can meet this requirement?

The governing condition is:

$$2^n-1\geq M$$

where M is the maximum required integer. Equivalently, `2^n ≥ M+1`. Choose the smallest n ≥ 1 satisfying this condition. The extra 1 accounts for the value zero. For this lesson the minimum width is one bit even when M is zero.

### 10.1 Manual method (no logarithms)

1. Confirm M is a nonnegative integer.
2. Start with width n = 1 and power 2^1 = 2.
3. Calculate the maximum, power minus one.
4. If it is smaller than M, increase n by one and double the power.
5. Stop at the first width whose maximum is at least M.
6. Prove minimality: if n > 1, the previous width must fail.

### 10.2 Worked: maximum required value 1000

| Candidate width | Maximum | Fits 1000? |
|---:|---:|---|
| 8 | 255 | No |
| 9 | 511 | No |
| 10 | 1,023 | Yes |

Smaller widths than eight are also insufficient, because the maximum grows monotonically with width. Nine bits fail and ten bits succeed; ten is the minimum. Check by conversion: 1000 = 512 + 256 + 128 + 64 + 32 + 8, giving `1111101000`, a ten-bit pattern. Hex `3E8` also gives 3 × 256 + 14 × 16 + 8 = 1000.

### 10.3 Worked: 256 and 65536

For 256, eight bits hold at most 255, but nine bits hold up to 511. Thus the required minimum is nine. Binary `100000000` has nine positions.

For 65536, sixteen bits hold at most 65535; seventeen bits hold up to 131071. Thus seventeen are necessary and sufficient. The numeral has a 1 followed by sixteen zeros.

| Required maximum M | Minimum bit width | Why |
|---:|---:|---|
| 0 | 1 | Minimum positive width convention. |
| 1 | 1 | 1 is the one-bit maximum. |
| 7 | 3 | 2-bit max 3 fails; 3-bit max 7 fits. |
| 8 | 4 | 3-bit max 7 fails; 4-bit max 15 fits. |
| 255 | 8 | 7-bit max 127 fails; 8-bit max 255 fits. |
| 256 | 9 | 8-bit max 255 fails; 9-bit max 511 fits. |
| 1,000 | 10 | 9-bit max 511 fails; 10-bit max 1023 fits. |
| 65,536 | 17 | 16-bit max 65535 fails; 17-bit max 131071 fits. |

### 10.4 Maximum value versus number of distinct possibilities

Suppose a field needs 1000 different consecutive identifiers starting at zero. The required values are 0 through 999, not 0 through 1000. Ten bits provide 1024 possible patterns, so the requirement fits. If the requirement is the numerical interval 0 through 1024, there are 1025 values and eleven bits are needed.

For N different values with identifiers assigned contiguously from zero, the largest identifier is N−1, assuming N ≥ 1. Other identifier schemes, gaps and reserved values require a separate contract. Do not substitute the number of distinct values for the maximum value without checking that assumption.

## 11. Out-of-range values and explicit conversion policies

A representation cannot preserve an integer outside its range. This is a mathematical fact. What software or hardware actually does in response depends on the contract and implementation. An exact encoding must refuse out-of-range input rather than claim success after changing its value.

### 11.1 Roadmap example: decimal 300 in unsigned8

Step 1: n = 8, range 0–255. Step 2: 300 > 255. Therefore 300 cannot be encoded exactly in eight unsigned bits. Nine bits can hold it: `100101100` = 256 + 32 + 8 + 4 = 300.

If a different contract **explicitly specifies** reduction modulo 256, compute:

```text
300 = 256 × 1 + 44
300 mod 256 = 44
44 = 00101100₂ = 2C₁₆
```

The modulo result fits, but it is 44, **not 300**. Dropping the leading bit of the nine-bit numeral gives this same remainder because that bit contributes exactly 256. This is a changed value, not exact preservation.

Another illustrative case: 640 with width eight. `640 = 2 × 256 + 128`, so a declared modulo-256 policy returns 128 (`80`). Exact encoding rejects 640. You must not assume that a programming language, API, database or physical device uses that policy merely because its field is unsigned.

### 11.2 Compare possible policies

| Policy | Example with input 300 and original eight-bit contract | Information consequence |
|---|---|---|
| Reject | Report that input is out of range | No false encoded result is returned. |
| Widen if authorized | Select nine or more value bits | Value can be preserved; format changes. |
| Explicit modulo | Return 44 under modulo 256 | Original value is not recoverable from the result alone. |
| Explicit saturation (clamping) | Return 255 under a specified clamp policy | Original value is not preserved. |
| Trap/error | Signal failure according to implementation | Caller must handle the failure. |

Rejection is the default for **this lesson's exact encoding exercises**. Other policies are included only to help you distinguish them. Saturation means limiting to an allowed endpoint; it is not an assumed property of unsigned integers. Binary addition, subtraction, carry, borrow and overflow detection are studied in detail in lesson 07.

Negative numbers, fractions, malformed digit strings and invalid widths also fail the exact encoding contract. Even a numerically small fraction such as 2.5 is not an integer. Do not round it unless an independently specified conversion policy calls for rounding; fractional representations are covered later.

## 12. Representation range versus allowed application values

All 256 patterns of an ordinary unsigned8 field correspond to a distinct integer from 0 to 255. However, an application might use only a subset. Suppose a synthetic device's status field permits 0 through 5, reserves 255 for an unavailable reading, and treats every other value as invalid. Then `FF` decodes numerically to 255 but semantically means unavailable under this particular contract. `06` decodes to 6 but violates the application's allowed set.

| Layer | Check | Example |
|---|---|---|
| Representation | Is it a valid pattern for the width? | `FF` is valid unsigned8. |
| Numeric interpretation | What integer does it encode? | 255. |
| Application contract | Is the value allowed and what does it mean? | Reserved for unavailable in this synthetic format. |

```text
Raw bits -> width + unsigned interpretation -> integer
                                                |
                                                v
                                  application-specific rules
                                                |
                             valid / reserved / invalid / unknown
```

Never conclude that every possible bit pattern is a legal application value. A schema is the set of rules that describes the format and allowed data. Good validation checks both representability and application constraints. If a field lacks a contract, record the unknown rather than guessing that an observed pattern means an unsigned integer.

## 13. Engineering applications and design trade-offs

The following examples are simplified, synthetic scenarios. They teach how to reason about an integer contract rather than prescribe a universal format or actual system configuration.

### 13.1 Data schemas and counters

A data pipeline records a count from zero to 3000. An eleven-bit field reaches 2047 and is insufficient; twelve bits reach 4095 and are sufficient. If the available format supports only whole-byte unsigned fields, an unsigned16 field is one possible choice. It has four extra value bits beyond the minimum needed. The application must still reject counts above 3000 if that limit is mandatory.

A counter that starts at zero and records a cumulative number of events may eventually exceed its selected maximum. Before deployment, the designer needs a policy for reaching that boundary: increase the width, reset with explicit lifecycle semantics, or signal an error as appropriate. Never silently choose a wrap policy for quantities such as billing or audit counts.

### 13.2 Packet fields and pixel channels

A hypothetical packet field allocates eight bits to a length measured in bytes. Its numerical range is 0–255, but the packet specification may impose a smaller maximum or reserve special values. A receiver must validate the field against the available bytes and format requirements. The detailed implementation of network protocols is deferred.

An eight-bit unsigned pixel channel can encode 256 numerical levels from 0 through 255. This is only an example of a channel encoding; actual color formats may use other widths, transfer functions, alpha conventions or floating-point values. Width alone does not specify image meaning or perceptual brightness.

### 13.3 Raw storage trade-off

Suppose 1500 independent counts each need a maximum of 700. Nine bits reach only 511; ten bits reach 1023. If an explicitly specified format packs every field consecutively without overhead, raw space is:

```text
1500 × 10 bits = 15000 bits
15000 ÷ 8 = 1875 bytes
```

If each count instead occupies a separate two-byte field, raw space is 1500 × 2 = 3000 bytes. The difference is 1125 bytes. These are ideal payload calculations only. Headers, alignment, metadata, compression and runtime object overhead are excluded. A narrower packed encoding can save capacity, but reading and updating it may be more complex. Choose according to the actual schema, access pattern and compatibility requirements; detailed packing implementation is deferred.

### 13.4 Downstream engineering relevance

| Discipline | How the lesson supports it | Boundary at this stage |
|---|---|---|
| Software Engineering | Numeric validation, boundary tests, correct choice of data representation. | Language-specific type semantics and testing frameworks come later. |
| Data Engineering & Architecture | Schema sizing, source-data validation, integer field compatibility. | Actual serialization and database types require format-specific rules. |
| DevOps, SRE and Platform Engineering | Counter limits and reliable interpretation of resource or telemetry values. | Real metrics require actual instrumentation and lifecycle definitions. |
| Backend & Distributed Systems | Contract compatibility and rejection of invalid fields. | Protocol implementation, security and distributed correctness are later topics. |
| Machine Learning and Deep Learning | Awareness of integer-coded categories, pixel levels and finite representations. | Tensor types, quantization scales and numerical kernels are deferred. |
| AI Infrastructure Engineering | Raw storage budgeting for arrays of finite-width values. | Device-specific precision, alignment, memory bandwidth and performance require further study. |

**Trade-off:** at a fixed width, the unsigned format dedicates all value positions to nonnegative integers and therefore supports a greater nonnegative range than an ordinary two's-complement signed format of that width. It cannot represent negatives. Increasing width supports more values but can require more storage and change compatibility. It does not automatically make a system faster or more accurate. Choose a representation based on domain semantics, maximum values, future growth and the format supported by downstream consumers.

## 14. Guided practical work — build a range and encoding sheet

**Goal:** develop a reproducible workflow for selecting a width, encoding a value and identifying invalid requests.

**Environment:** paper or a local text editor and an ordinary calculator if available. No installation, programming, administrator privileges, real binary files, remote systems or private data are required. Use only the supplied synthetic inputs. Do not change system configuration or inspect other people's data. Any calculator result you actually obtain may be recorded as observed; the values printed in this lesson are expected results, not observations.

### Activity A — enumerate and derive

1. Write all eight three-bit patterns in ascending ordinary unsigned order.
2. Repeat for four bits by prefixing the three-bit patterns with 0 and then with 1. Count the distinct patterns and compute the largest value.
3. For eight bits, use the doubling rule instead of writing all 256 rows. Construct a table of powers from 2^0 through 2^8.
4. Explain in your own words why zero makes the largest value one less than the count.
5. Verify the four-bit maximum using 8 + 4 + 2 + 1. Verify the eight-bit maximum by adding all eight weights.

Expected results: 8, 16 and 256 distinct patterns for widths 3, 4 and 8; maxima 7, 15 and 255 respectively. Save your own derivation, not merely the results.

### Activity B — build a representation contract worksheet

For each input, declare the width, calculate the range, decide whether the input fits, and only then encode. Convert a valid binary output back to decimal by a different method. These exercises are not the later module's integrated fixtures or graded project records.

| Task | Requested decimal value | Width |
|---|---:|---:|
| G1 | 27 | 5 |
| G2 | 146 | 8 |
| G3 | 510 | 9 |
| G4 | 512 | 9 |
| G5 | −2 | 8 |
| G6 | 0 | 6 |

<details>
<summary>Guided worksheet expected results</summary>

| Task | Range | Decision | Binary if valid | Independent check |
|---|---|---|---|---|
| G1 | 0–31 | Accept | `11011` | 16+8+2+1 = 27 |
| G2 | 0–255 | Accept | `10010010` | Hex `92` = 9×16+2 = 146 |
| G3 | 0–511 | Accept | `111111110` | 511−1 = 510; hex `1FE` |
| G4 | 0–511 | Reject | — | 512 = 2^9; needs ten bits |
| G5 | 0–255 | Reject | — | Negative, outside unsigned domain |
| G6 | 0–63 | Accept | `000000` | All weights contribute zero |

</details>

### Activity C — independent range verification

Select a maximum required value of 1900. Compute the first sufficient width using repeated doubling. Verify that the previous width fails and that the new width fits. Then convert 1900 to binary and count its significant digits. Expected check after your attempt: 10-bit max 1023 fails, 11-bit max 2047 fits; `11101101100` = 1900 (hex `76C`).

### Evidence record

Use Section 5.5 of `learning-notes.md` and the reusable template in its Section 4. Record:

- Exact input, base, declared width and unsigned interpretation.
- Manual derivation of endpoints and pattern counts.
- Accept/reject decision and reason before any encoding.
- Exact output pattern and verification, if accepted.
- Expected result versus your actual manual or tool result; note when a tool was not used.
- Mistaken assumption, correction and fresh retest, if applicable.

If your calculator shows a negative value for a leading-one pattern, inspect the selected signedness and width settings; do not overwrite your manual result without identifying the discrepancy. If a calculator does not support the needed exact digits or displays an approximation, use paper or exact arithmetic instead. Record unresolved discrepancies as pending.

## 15. Common mistakes and troubleshooting

| Mistake | Why it fails | Correct habit |
|---|---|---|
| Maximum equals `2^n` | Counts zero incorrectly. | Use `2^n−1`; test all ones. |
| Leading 1 always means negative | Confuses unsigned with signed interpretation. | Declare signedness first. |
| A numeral's digit count always equals storage width | Leading zeros can be omitted in display. | Record actual declared width separately. |
| Padding on the right | Changes positional weights and value. | Pad on the left only when the contract permits. |
| 256 fits unsigned8 because it has 256 patterns | The 256 values are numbered 0–255. | Check both endpoints. |
| Every valid bit pattern is a valid application value | Ignores reserved or prohibited values. | Check both numeric range and schema. |
| Truncation always preserves the original value | Discards significant weights. | Reject out-of-range exact encodings. |
| All unsigned implementations always wrap | Confuses one conversion policy with universal behavior. | Consult the actual specified policy. |
| Choosing minimum width from a count without checking IDs | A count and maximum value need not match. | Identify the full set or maximum required integer. |
| Assuming word size determines all field sizes | Architecture and formats can use different widths. | Use the width explicitly required for the field. |

For any incorrect answer, trace the failure in this order: input digits → base → width → interpretation → mathematical range → conversion steps → verification. If the value fails the range check, stop before encoding. If the pattern length is wrong, determine whether it is an incomplete field or a permitted shorter written numeral. Do not make missing data appear valid by silently padding it.

## 16. Independent practice exercises

Attempt these problems before viewing the key. Write intermediate weights, calculations and boundary reasoning, not just the answer. Use the preceding lessons' mathematical methods and a paper powers table. A calculator may verify your finished manual work. These are formative questions; the fresh mastery assessment in Section 17 is separate.

### A. Range and capacity

1. Enumerate all two-bit patterns and their ordinary unsigned values.
2. Derive the range and count for four bits using the all-ones sum.
3. What is the maximum unsigned ten-bit integer?
4. Derive the range and number of patterns for eleven bits.
5. Find the maximum for twenty bits without enumerating the patterns.
6. Explain why an ordinary eight-bit unsigned field has 256 values but maximum 255.

### B. Encoding and decoding

7. Encode decimal 200 as unsigned8; verify using hex.
8. Encode decimal 13 as unsigned8; report the two-digit hex display.
9. Decode `D2` as unsigned8 using binary weights and hex expansion.
10. Decode `01101001` as unsigned8 and give its hex representation.
11. Encode zero as unsigned12 and identify the maximum pattern for that width.
12. Decode hex `3FF` under a ten-bit unsigned contract. Explain the temporary leading zero bits in a twelve-bit hex expansion.

### C. Select the width and check the boundaries

13. What is the minimum positive width for decimal 1000? Prove minimality.
14. Does 65536 fit unsigned16? If not, find the minimum width.
15. Find the minimum positive width sufficient for 0 through 511 inclusive.
16. A schema must represent 513 distinct IDs numbered consecutively from zero. What is the smallest width?
17. An exact unsigned8 encoder receives 300. What must it do under this lesson's contract? If a separate policy specifies modulo 256, what value is returned?
18. Can decimal −1 or 6.25 be encoded exactly in unsigned8? Explain both.
19. A six-bit unsigned field's allowed application values are 0–20 and a special reserved value 63. Classify 21 and 63 numerically and semantically.
20. A hypothetical record contains 40 independent 12-bit fields. Compute raw bytes if packed without overhead versus each allocated two bytes separately.

<details>
<summary>Formative answer key — open after recording your independent attempt</summary>

1. `00`=0, `01`=1, `10`=2, `11`=3.
2. 8+4+2+1=15. Range 0–15, count 2^4=16.
3. 2^10−1=1023.
4. 2^11=2048, range 0–2047, count 2048.
5. 2^20=1,048,576; maximum 1,048,575.
6. The first of the 256 values is zero; the last is 256−1=255.
7. 200=128+64+8=`11001000`=`C8`; 12×16+8=200.
8. 13=8+4+1=`00001101`=`0D`.
9. `11010010`=128+64+16+2=210; 13×16+2=210.
10. 64+32+8+1=105; `0110 1001`=`69`; 6×16+9=105.
11. `0000 0000 0000`; maximum `1111 1111 1111` (4095, hex `FFF`).
12. 3×256+15×16+15=1023. Hex grouping produces `0011 1111 1111`, whose two initial zeros are only grouping padding for the stated ten-bit field `1111111111`.
13. 9-bit max 511 < 1000 ≤ 1023 (10-bit max); minimum ten bits.
14. No; max 65535. 17-bit max 131071 fits, so seventeen bits.
15. Nine bits; eight bits reach only 255 and nine bits reach 511.
16. Largest ID=512; nine bits reach 511 and ten bits reach 1023. Minimum ten bits.
17. Reject exact encoding. Under the explicitly separate modulo rule, 300−256=44, binary `00101100`, hex `2C`.
18. Neither: −1 is negative; 6.25 is not an integer.
19. Both are numerically representable (0–63). 21 is application-invalid; 63 is reserved and must be interpreted according to the specified contract.
20. Packed: 40×12=480 bits=60 B. Separate: 40×2=80 B; difference 20 B, ignoring overhead.

</details>

## 17. Fresh mastery assessment and remediation

The following problems test the roadmap's mandatory lesson-specific competencies: derive ranges at unfamiliar widths, independently encode/decode five values including endpoints, and reject two out-of-range values before truncation. Work without the key or calculator for the initial attempt. Show mathematical workings and then an independent check. If you have already seen the answers, replace the cases with fresh equivalents before treating the result as mastery evidence.

### Gate A — derive the range independently

| ID | Task |
|---|---|
| A1 | Derive minimum, maximum and count for a five-bit ordinary unsigned field; show the all-ones sum. |
| A2 | Derive minimum, maximum and count for a fourteen-bit ordinary unsigned field; explain why 2^14 itself does not fit. |
| A3 | Find the minimum positive bit width for a required maximum of 2050; prove the previous width is insufficient. |

### Gate B — five encoding and decoding cases

| ID | Task |
|---|---|
| B1 | Encode decimal zero as unsigned10. Show exact-width binary and logical hex display. |
| B2 | Encode decimal 127 as unsigned7. Explain why this is an endpoint. |
| B3 | Encode decimal 173 as unsigned8 and give two-digit hex. |
| B4 | Decode binary `100110101` as unsigned9; give decimal and logical hex. |
| B5 | Decode hex `B6D` as unsigned12 and provide the complete bit pattern. |

For B1, B2 and B4, indicate any temporary grouping padding needed for hex display. Use a second check for every B case, such as positional expansion after division, or independent hex expansion after binary grouping.

### Gate C — two invalid encodings

| ID | Task |
|---|---|
| C1 | An exact unsigned6 encoder receives decimal 64. Decide before converting whether it fits. If it fails, identify the smallest sufficient width. |
| C2 | An exact unsigned12 encoder receives decimal −9. Decide before converting whether it fits. Explain whether merely increasing the unsigned width solves the problem. |

### Gate D — explain the engineering reasoning

In your own words, explain why the pattern count and maximum differ, why leading zeros change width but not ordinary unsigned value, and why a mathematically representable value may still violate an application schema. Then distinguish rejecting decimal 520 from explicitly reducing it modulo 256 in an eight-bit field. State the mathematical result of that separate modulo policy and explain why the original integer is not preserved.

<details>
<summary>Mastery answer key — open only after saving your work</summary>

- A1: 2^5=32; 16+8+4+2+1=31. Range 0–31, count 32.
- A2: 2^14=16384; range 0–16383, count 16384. The numeral for 16384 has a 1 followed by fourteen zeros, requiring fifteen bits.
- A3: 11-bit max 2047 fails; 12-bit max 4095 fits. Minimum twelve bits.
- B1: `0000000000`, logical hex `000` (two temporary leading zeros to form twelve grouped display bits). All weights zero.
- B2: `1111111`, logical hex `7F` (one temporary leading grouping zero). 64+32+16+8+4+2+1=127=2^7−1.
- B3: `10101101`, hex `AD`; 128+32+8+4+1=173; 10×16+13=173.
- B4: `100110101`, decimal 309, logical hex `135` (three temporary grouping zeros). 256+32+16+4+1=309; 1×256+3×16+5=309.
- B5: `1011 0110 1101`, decimal 2925; 11×256+6×16+13=2925; binary weights 2048+512+256+64+32+8+4+1=2925.
- C1: Reject; unsigned6 maximum 63. Seven bits suffice (maximum 127).
- C2: Reject; unsigned12 minimum 0. No larger ordinary unsigned width can encode a negative integer exactly; a different representation is required.
- D: Zero is included; leading zeros contribute zero to the weighted sum; the schema may reserve or prohibit values. Exact unsigned8 rejects 520; explicitly modulo 256, 520=2×256+8, so the result is 8 (`00001000`). The reduced value is not 520 and cannot uniquely identify the original.

</details>

### 17.1 Completion criteria

All these competencies must be demonstrated independently; a combined score cannot hide a missing boundary skill.

| Criterion | Required evidence |
|---|---|
| Range derivation | Gate A: all three cases correct with derivations and minimality reasoning. |
| Encoding and decoding | Gate B: all five cases correct, including endpoints and independent checks. |
| Out-of-range rejection | Gate C: both requests correctly rejected before truncation; reasons stated. |
| Conceptual understanding | Gate D: correct distinctions and explicit policy reasoning. |
| Evidence integrity | No copied key represented as independent work; discrepancies recorded and corrected. |
| Safety | Work only on authorized synthetic inputs; no destructive or unauthorized activity. |

Use the module's 0/1/2 scale: 0 = cannot perform or explain correctly; 1 = succeeds only with guidance or incomplete explanation; 2 = performs independently, explains why and supports the result with reproducible evidence. Lesson score 2 requires every criterion, not merely a correct answer total. Safety and evidence-integrity failures are vetoes. They cannot be offset by correct calculations.

### 17.2 Remediation procedure

If any criterion fails, identify the exact failed assumption. Revisit its preceding section, solve a guided example, then complete a new case with different inputs and the same skill without assistance. Preserve the original attempt and the new attempt, with a correction explanation. For example, after a failed minimum-width calculation, use a new value just above a power-of-two boundary and demonstrate both the failing and sufficient widths. For an incorrect decode, use a different pattern of the same width and a second method. For an incorrect rejection, use a fresh value outside the same class of valid inputs.

Mark unresolved requirements pending. Do not treat reading the answer key, repeating a memorized example or receiving a generated instructional file as learner mastery.

| Evidence record | Learner entry |
|---|---|
| Date / environment | — |
| Gate A evidence and score | Not assessed |
| Gate B evidence and score | Not assessed |
| Gate C evidence and score | Not assessed |
| Gate D evidence and score | Not assessed |
| Safety and evidence veto status | Not assessed |
| Error and fresh retest IDs | — |
| Lesson mastery score (0/1/2) | Not assessed |

Record this in `learning-notes.md`. The lesson gate is not a substitute for the module project or final independent module assessment.

## 18. Summary and next-lesson handoff

Ordinary unsigned binary maps every n-bit pattern to exactly one integer from 0 through `2^n−1`, with `2^n` distinct values. The lowest pattern contains all zeros; the highest contains all ones. Before encoding, declare the width and interpretation, derive the range and reject values outside it. To select a width, find the first positive n satisfying `2^n−1 ≥ M`. Use manual positional arithmetic and a second verification method to confirm your answer. Explicit modular reduction is not exact encoding. Application validity may impose further constraints beyond the mathematical range.

You should now be able to explain why 255 fits unsigned8 and 256 does not, why decimal 200 becomes `11001000`, and why the same bit string requires a declared interpretation. Complete the mastery gate and record your own evidence before progressing.

**Next scheduled file:** `06-signed-integers-and-twos-complement.md`. It will introduce negative integers, two's-complement positional weights, signed ranges, encoding and decoding negatives, and sign extension. Binary arithmetic and carry/overflow rules remain in lesson 07. Do not proceed until the next lesson is explicitly started and your relevant prerequisites are established.
