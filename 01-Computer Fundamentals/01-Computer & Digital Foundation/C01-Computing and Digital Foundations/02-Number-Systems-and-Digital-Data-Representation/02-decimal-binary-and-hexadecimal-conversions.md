# 02 — Decimal, Binary and Hexadecimal Conversions

**Version:** 1.0  
**Level:** Complete beginner; study after lesson 01  
**File:** `02-decimal-binary-and-hexadecimal-conversions.md`  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `02-Number-Systems-and-Digital-Data-Representation/`

## 1. Introduction — one value, different written forms

In lesson 01, you learned that the meaning of a digit depends on its position and the base. Now you will learn to change the base of a numeral while keeping its mathematical value unchanged. This is called **base conversion**.

Imagine 13 identical counters on a table. In ordinary decimal notation, the count is `13`. In binary it is `1101`, and in hexadecimal it is `D`. There are still 13 counters. You have changed the description, not the quantity.

```text
                 same nonnegative integer
                          13
                /          |          \
       decimal 13     binary 1101     hex D
```

A numeral is a written representation; a value is what it denotes under a stated interpretation. Changing representation does not, by itself, change a value, perform encryption, compress a file, allocate memory or change hardware. A binary digit is also called a bit. A group of four bits will become important here; the next lesson formalizes bit widths, nibbles, bytes and words.

### Why learn conversions manually?

Engineers regularly encounter a number written in a different base from the one in which they think. A debugger may show an offset in hex, a specification may describe a field as bits, and a report may show the same quantity in decimal. If you can convert independently, you can confirm that a tool or document is showing the intended value, find errors and communicate an unambiguous result.

## 2. Learning objectives and scope

By the end, independently:

- Convert a nonnegative integer in each of decimal, binary and hexadecimal to either of the other two bases.
- Explain and apply positional expansion, repeated division and largest-power subtraction.
- Explain quotient, remainder, stopping condition and why repeated-division digits appear least significant first.
- Derive and use the complete four-bit-to-hex mapping; group from the right and preserve the order of bits.
- Distinguish a minimal numeral, temporary grouping padding and an explicitly specified representation width.
- Detect invalid digits, incorrect padding, missing metadata and reversed remainders.
- Verify each answer by an independent method and demonstrate three round trips without tools.

**M — master now:** integer conversion and verification in all six directions, zero, powers-of-two and powers-of-sixteen boundaries, grouping and padding.

**I — introduction only:** widths as declared representation properties; hexadecimal as a compact display of bit patterns; parsing versus formatting.

**D — defer:** formal width and byte-size reasoning (03), integer ranges (05), signed encodings (06), binary arithmetic (07), fractional conversion (08), IEEE floating point (09), byte order (11), binary file inspection (12). No programming, circuit design or machine-specific instruction behavior is required. Do not interpret a leading 1 as negative unless a later signed representation contract explicitly requires it.

## 3. Prerequisites and readiness check

Use actual mastery evidence from `01-decimal-binary-and-hexadecimal-place-value.md`. You need base and digit sets, positions counted from zero at the right, powers, multiplication, addition, subtraction and integer division with remainder. Do not assume readiness solely because a file exists.

Attempt these on paper before viewing the answers.

| Check | Question |
| --- | --- |
| R1 | What digits are allowed in base 2? In base 16? |
| R2 | What are 2^0, 2^3, 2^5 and 16^2? |
| R3 | Evaluate `(1011)_2` using positional weights. |
| R4 | Evaluate `(2F)_16` using positional weights. |
| R5 | Divide 29 by 4 and report quotient and remainder. |
| R6 | Divide 13 by 16 using integer division. |
| R7 | Explain why `0101` and `101` have the same unsigned value in base 2. |
| R8 | Explain why `(102)_2` is invalid. |

<details>
<summary>Readiness answer key — open after attempting</summary>

R1: binary 0–1; hexadecimal 0–9 and A–F (lowercase a–f is also conventional). R2: 1, 8, 32, 256. R3: 8+2+1=11. R4: 2×16+15=47. R5: 29=4×7+1, quotient 7, remainder 1. R6: 13=16×0+13, quotient 0, remainder 13. R7: the extra position contributes zero. R8: the digit 2 is not permitted in base 2.

</details>

If any prerequisite is unclear, review lesson 01 or the arithmetic refresher in `00-Stage-0-Overview/` and repeat the failed item using different operands. In particular, do not start repeated division until you can distinguish quotient and remainder and handle a dividend smaller than the divisor.

**Tools:** paper, pencil, ordinary calculator for optional checks and `learning-notes.md`. No paid software, shell commands or programming required. If using a calculator, work manually first; do not enter private data, change system settings or download unknown software.

## 4. Mathematical foundations and notation

| Term | Meaning |
| --- | --- |
| Base or radix (`r`) | Number of distinct digit values; here 2, 10 or 16. |
| Digit (`d_i`) | Value at position `i`; allowed values are 0 through `r−1`. |
| Position (`i`) | Index counted from the right, starting at 0. |
| Weight (`r^i`) | Base raised to the position; `^` means mathematical exponentiation, not a programming operator. |
| Dividend (`N`) | Nonnegative integer being divided. |
| Divisor (`r`) | Positive integer by which we divide; here the destination base. |
| Quotient (`q`) | Number of whole copies of the divisor that fit. |
| Remainder (`a`) | Amount left over, from 0 up to but not including the divisor. |
| `Σ` | Add the terms described by the formula. |
| MSB / LSB | Most significant / least significant bit, the highest / lowest positional weight in the written binary integer. |

Use `(1011)_2`, `(11)_10`, `(B)_16` to declare a base. `0b1011` and `0xB` are alternative conventional labels; the prefixes do not contribute to the numeric value or bit count. Spaces inserted between groups in diagrams are visual separators, not extra digits. The examples use uppercase hexadecimal letters consistently. Ordinary unprefixed numbers in calculations are decimal unless a base is given.

### 4.1 Positional expansion

For an integer with `k` digits in base `r`, the value is:

`N = Σ (d_i × r^i)` for positions `i = 0, 1, ..., k−1`.

Expanded without summation notation:

`N = d_(k−1) × r^(k−1) + ... + d_1 × r + d_0 × 1`.

The rightmost digit has weight 1. Moving one place left multiplies the weight by the base. All digits must be valid before applying this formula. This is the same rule you learned in lesson 01, now used as a conversion algorithm to decimal.

### 4.2 Integer division with remainder

For a nonnegative integer `N` and an integer base `r` greater than 1, there is exactly one pair of integers `q` and `a` such that:

`N = r × q + a`, with `q ≥ 0` and `0 ≤ a < r`.

Think of 45 objects placed into groups of two: 22 complete groups use 44 objects and one object is left. Thus `45 = 2×22+1`. The quotient is 22, not 22.5, and the remainder is 1.

For 45 objects grouped in sixteens: two complete groups use 32 objects, leaving 13. So `45 = 16×2+13`. The remainder 13 is written `D` when it becomes one hexadecimal digit.

If `N < r`, no complete group fits, so `q=0` and `a=N`. This is a valid final division, not an error. If `N=0`, the minimal representation is `0` in every base.

### 4.3 Quick reference for powers

| Position i | 2^i | 16^i |
| --- | --- | --- |
| 0 | 1 | 1 |
| 1 | 2 | 16 |
| 2 | 4 | 256 |
| 3 | 8 | 4096 |
| 4 | 16 | 65536 |
| 5 | 32 | — |
| 6 | 64 | — |
| 7 | 128 | — |
| 8 | 256 | — |

The dash means the larger hexadecimal power is not needed for this quick table; it does not mean the power is undefined.

## 5. Choosing the conversion method

| From | To | Primary manual method | Independent check |
| --- | --- | --- | --- |
| Binary | Decimal | Positional weights of 2 | Repeated division by 2 or running multiply-add |
| Hexadecimal | Decimal | Positional weights of 16 | Repeated division by 16 or binary expansion |
| Decimal | Binary | Repeated division by 2 | Positional expansion or largest-power subtraction |
| Decimal | Hexadecimal | Repeated division by 16 | Positional expansion or binary grouping |
| Binary | Hexadecimal | Right-aligned groups of four | Evaluate both in decimal or expand groups back |
| Hexadecimal | Binary | Expand each digit to four bits | Regroup and compare or evaluate both in decimal |

```text
decimal     -- divide by 2 --> binary
binary      -- weights of 2 --> decimal
decimal     -- divide by 16 -> hexadecimal
hexadecimal -- weights of 16 -> decimal
binary      -- group in fours --> hexadecimal
hexadecimal -- expand each digit --> binary
```

For clarity: moving from decimal to either target uses division; moving from either target to decimal uses positional weights. Direct binary–hex conversion uses grouping toward hex and expansion toward binary.

## 6. Binary to decimal — positional weights

1. Check that each digit is 0 or 1.
2. Label the positions from 0 at the right.
3. Assign weights 1, 2, 4, 8, ... moving left.
4. Multiply each bit by its weight.
5. Add the contributions. A zero contributes nothing but still occupies a position.

### Example 1 — `(101101)_2`

| Position | 5 | 4 | 3 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- |
| Weight | 32 | 16 | 8 | 4 | 2 | 1 |
| Bit | 1 | 0 | 1 | 1 | 0 | 1 |
| Contribution | 32 | 0 | 8 | 4 | 0 | 1 |

`32+0+8+4+0+1 = 45`. Therefore `(101101)_2 = (45)_10`.

A second method is running multiply-add: start with 0 and, for each bit from left to right, multiply the running value by 2 and add the next bit. This works because appending a digit shifts all preceding positions left once. The running values for this example are 1, 2, 5, 11, 22, 45.

### Example 2 — `(00101101)_2`

The additional leading zeros contribute `0×128+0×64`. The remaining six digits are the same as example 1. The value stays 45, but the written pattern has eight bits instead of six. Do not confuse value equality with identical width.

### Example 3 — `(100000000)_2`

The leftmost 1 has position 8. All lower terms are zero, so the value is `2^8=256`. This pattern has nine binary digits. Contrast with `10000000` (eight digits, value 128).

## 7. Hexadecimal to decimal — positional weights

1. Validate all digits and replace A–F by 10–15 for arithmetic.
2. Assign weights 1, 16, 256, 4096, ... from right to left.
3. Multiply each digit value by its weight and sum.

### Example 4 — `(A7)_16`

`A=10`, `7=7`, so `10×16+7×1=160+7=167`.

### Example 5 — `(3B2)_16`

| Position | 2 | 1 | 0 |
| --- | --- | --- | --- |
| Weight | 256 | 16 | 1 |
| Digit | 3 | B | 2 |
| Digit value | 3 | 11 | 2 |
| Contribution | 768 | 176 | 2 |

`768+176+2=946`. Hence `(3B2)_16=(946)_10`.

Independent running multiply-add: `0×16+3=3`, `3×16+11=59`, `59×16+2=946`. The two methods agree.

### Example 6 — leading zeros and powers

`(0F)_16=0×16+15=15`, not 240. `(100)_16=1×256+0×16+0=256`. `(FF)_16=15×16+15=255`.

## 8. Decimal to binary — repeated division by 2

This method extracts one binary digit at a time. Write the quotient and remainder on every row, and use the quotient as the next dividend. Once the quotient is zero, stop. Read the remainders from the final row back to the first row.

### Example 7 — convert 45 decimal to binary

| Dividend | Divisor | Quotient | Remainder | Output digit | Check |
| --- | --- | --- | --- | --- | --- |
| 45 | 2 | 22 | 1 | 1 | 2 × 22 + 1 = 45 |
| 22 | 2 | 11 | 0 | 0 | 2 × 11 + 0 = 22 |
| 11 | 2 | 5 | 1 | 1 | 2 × 5 + 1 = 11 |
| 5 | 2 | 2 | 1 | 1 | 2 × 2 + 1 = 5 |
| 2 | 2 | 1 | 0 | 0 | 2 × 1 + 0 = 2 |
| 1 | 2 | 0 | 1 | 1 | 2 × 0 + 1 = 1 |

Remainders in the order produced: `1 0 1 1 0 1`. Read in reverse: `(101101)_2`.

Check using place values: 1 × 32 + 0 × 16 + 1 × 8 + 1 × 4 + 0 × 2 + 1 × 1 = 45.

The diagram shows extraction order versus written order:

```text
First division produces r0 (weight 1)       = 1
Next division produces  r1 (weight 2)       = 0
                        r2 (weight 4)       = 1
                        r3 (weight 8)       = 1
                        r4 (weight 16)      = 0
Final division produces r5 (weight 32)     = 1

Extraction: r0 r1 r2 r3 r4 r5 = 1 0 1 1 0 1
Written:    r5 r4 r3 r2 r1 r0 = 1 0 1 1 0 1
```

For 45, the two digit strings happen to look the same because `101101` is symmetric. This is accidental, so use a non-symmetric example to check whether you are reading in the correct order.

### Example 8 — convert 13 decimal to binary

| Dividend | Divisor | Quotient | Remainder | Output digit | Check |
| --- | --- | --- | --- | --- | --- |
| 13 | 2 | 6 | 1 | 1 | 2 × 6 + 1 = 13 |
| 6 | 2 | 3 | 0 | 0 | 2 × 3 + 0 = 6 |
| 3 | 2 | 1 | 1 | 1 | 2 × 1 + 1 = 3 |
| 1 | 2 | 0 | 1 | 1 | 2 × 0 + 1 = 1 |

Remainders in the order produced: `1 0 1 1`. Read in reverse: `(1101)_2`.

Check using place values: 1 × 8 + 1 × 4 + 0 × 2 + 1 × 1 = 13.

Reading the remainders in generation order gives `1011`, which equals 11, not 13. The correct reverse order is `1101`.

### Why the algorithm works (not just a rule to memorize)

Write `N = 2q_1 + a_0`. The first remainder is 0 or 1 and represents the units position. Next, `q_1 = 2q_2 + a_1`. Substitute it into the first equation:

`N = 2(2q_2 + a_1) + a_0 = 4q_2 + 2a_1 + a_0`.

A third division gives `N = 8q_3 + 4a_2 + 2a_1 + a_0`. Continue until the quotient is zero. What remains is exactly the positional expansion. The first remainder has the smallest weight, the last the largest. For a positive dividend, dividing by a base greater than 1 decreases the integer quotient, so the process eventually stops.

The same reasoning works with 16 or any integer radix greater than 1. In general:

`N = r × q_1 + a_0 = r^2 × q_2 + r × a_1 + a_0`.

This is why each remainder must become one digit in the destination base.

### Example 9 — zero and the smallest positive value

`0 = 2×0+0` gives `0`. `1 = 2×0+1` gives `1`. A zero quotient is the stopping condition; a zero remainder is an ordinary digit and does not mean stop. For instance `8 = 2×4+0` must continue.

## 9. Decimal to binary — alternative largest-power subtraction

This is an independent way to verify repeated division. Find the highest power of two not greater than the number. Decide whether each power fits into the remaining amount, from highest to lowest. Write 1 and subtract when it fits; write 0 otherwise. Continue through weight 1, even if the remaining amount becomes zero early. For input zero, write `0` directly.

### Example 10 — convert 45 using largest powers

| Weight | Amount before | Fits? | Bit | Amount after |
| --- | --- | --- | --- | --- |
| 32 | 45 | Yes | 1 | 13 |
| 16 | 13 | No | 0 | 13 |
| 8 | 13 | Yes | 1 | 5 |
| 4 | 5 | Yes | 1 | 1 |
| 2 | 1 | No | 0 | 1 |
| 1 | 1 | Yes | 1 | 0 |

Reading the bit column top to bottom gives `101101` and the remainder is zero. Each chosen power contributes at most once because after testing the higher weight, the remaining amount is smaller than that higher weight. This prevents writing an invalid digit 2.

### Example 11 — convert 73 using largest powers

`64` fits, leaving 9; `32` does not; `16` does not; `8` fits, leaving 1; `4` and `2` do not; `1` fits, leaving 0. Bits are `1001001`. Verify `64+8+1=73`.

This method is intuitive for binary. Repeated division is often simpler when the destination has many possible digit values. Both must produce the same minimal numeral for a given nonnegative integer and base.

## 10. Decimal to hexadecimal — repeated division by 16

Use the same procedure as for binary, changing the divisor to 16. Convert each remainder 10–15 to a single digit A–F before reading the digits in reverse order.

### Example 12 — convert 45 decimal to hexadecimal

| Dividend | Divisor | Quotient | Remainder | Output digit | Check |
| --- | --- | --- | --- | --- | --- |
| 45 | 16 | 2 | 13 | D | 16 × 2 + 13 = 45 |
| 2 | 16 | 0 | 2 | 2 | 16 × 0 + 2 = 2 |

Remainders in the order produced: `D 2`. Read in reverse: `(2D)_16`.

Check using place values: 2 × 16 + 13 × 1 = 45.

### Example 13 — convert 946 decimal to hexadecimal

| Dividend | Divisor | Quotient | Remainder | Output digit | Check |
| --- | --- | --- | --- | --- | --- |
| 946 | 16 | 59 | 2 | 2 | 16 × 59 + 2 = 946 |
| 59 | 16 | 3 | 11 | B | 16 × 3 + 11 = 59 |
| 3 | 16 | 0 | 3 | 3 | 16 × 0 + 3 = 3 |

Remainders in the order produced: `2 B 3`. Read in reverse: `(3B2)_16`.

Check using place values: 3 × 256 + 11 × 16 + 2 × 1 = 946.

Notice the second remainder is 11 and must be represented by `B`, not by two characters `11`. The third remainder is 3. This produces `3B2` rather than `3112`.

### Example 14 — a zero remainder in the middle: 256

| Dividend | Divisor | Quotient | Remainder | Output digit | Check |
| --- | --- | --- | --- | --- | --- |
| 256 | 16 | 16 | 0 | 0 | 16 × 16 + 0 = 256 |
| 16 | 16 | 1 | 0 | 0 | 16 × 1 + 0 = 16 |
| 1 | 16 | 0 | 1 | 1 | 16 × 0 + 1 = 1 |

Remainders in the order produced: `0 0 1`. Read in reverse: `(100)_16`.

Check using place values: 1 × 256 + 0 × 16 + 0 × 1 = 256.

Both zero remainders must be retained. The result is `100`, not `1`. Verify it by powers of 16.

## 11. The four-bit mapping — why hexadecimal is convenient

One hexadecimal position has sixteen possible digit values. Four binary positions can encode exactly sixteen different patterns: two choices per position gives `2×2×2×2=16`. The weights within one four-bit group are 8, 4, 2 and 1.

For example, `1010` contributes `8+0+2+0=10`, which corresponds to `A`. `1111` contributes `8+4+2+1=15`, corresponding to `F`. The relation `16=2^4` makes hexadecimal a convenient shorthand for binary.

| Decimal | Binary (4 bits) | Hex | Decimal | Binary (4 bits) | Hex |
| --- | --- | --- | --- | --- | --- |
| 0 | `0000` | `0` | 8 | `1000` | `8` |
| 1 | `0001` | `1` | 9 | `1001` | `9` |
| 2 | `0010` | `2` | 10 | `1010` | `A` |
| 3 | `0011` | `3` | 11 | `1011` | `B` |
| 4 | `0100` | `4` | 12 | `1100` | `C` |
| 5 | `0101` | `5` | 13 | `1101` | `D` |
| 6 | `0110` | `6` | 14 | `1110` | `E` |
| 7 | `0111` | `7` | 15 | `1111` | `F` |

You do not need to memorize all sixteen mappings at once. Reconstruct any group using weights 8, 4, 2, 1. Practise both directions until you can use the table confidently and verify it by hand.

### Why the positions still work across group boundaries

Consider `1010 0111`. The rightmost group contributes 7. The left group has local value 10, but each of its weights is multiplied by `2^4=16` because it is four positions farther left. Its contribution is 160. Thus `1010 0111` means `10×16+7=167`, exactly the hexadecimal value `A7`.

In general, grouping an integer into successive groups of four bits gives group weights `1, 16, 16^2, ...` from right to left. This is why you must group relative to the rightmost integer bit rather than the leftmost character.

## 12. Binary to hexadecimal — group from the right

1. Confirm the input is an integer binary numeral with valid digits.
2. Starting at the rightmost bit, mark groups of four moving left.
3. If the leftmost group has fewer than four bits, temporarily add leading zeros to complete that group.
4. Convert each group to a hexadecimal digit using the table or the weights 8, 4, 2, 1.
5. Read those hex digits in their original left-to-right order. Do not reverse groups or reverse bits within a group.
6. Report the minimal numeral unless a width or display format has been requested. Record any temporary padding separately.

### Example 15 — `(101101)_2`

```text
Given bits:       10 1101
Temporary pad:  0010 1101
Local weights:  8421 8421
Group value:       2   13
Hex digits:        2    D
Result:            2D
```

Check: `2×16+13=45`, matching `32+8+4+1=45`. The two zeros added on the left are a grouping aid, not evidence that the source had eight bits.

### Example 16 — `(1010110)_2`

`101 0110` → `0101 0110` → `5 6` → `56`. Check: `5×16+6=86`; binary weights `64+16+4+2=86`.

### Example 17 — short input `(100)_2`

Pad to `0100`, which maps to `4`. Padding on the right to obtain `1000` would produce `8`, changing the quantity. This is the most important padding distinction for integer conversions.

### Example 18 — multiple complete groups

`1101 0010 1111` → `D 2 F` → `D2F`. Check: `13×256+2×16+15=3328+32+15=3375`. The binary contributions are `2048+1024+256+32+8+4+2+1=3375`.

## 13. Hexadecimal to binary — expand each digit

1. Validate the digits.
2. Replace each hexadecimal digit with exactly four binary bits, including any zeros inside the group.
3. Keep all groups in the original left-to-right order.
4. Report the grouped pattern if width is relevant; if only a minimal integer numeral is required, remove leading zeros from the entire pattern (keep one zero for the value zero).
5. Regroup from the right or evaluate the value independently in decimal.

### Example 19 — `(A7)_16`

```text
Hex digit:       A    7
Digit value:    10    7
4-bit group:  1010 0111
Binary:       10100111
```

Check: `128+32+4+2+1=167`. Hexadecimal: `10×16+7=167`. Regrouping gives `A7` again.

### Example 20 — `(0F)_16`

`0` maps to `0000`; `F` maps to `1111`. The full expansion is `0000 1111` (8 displayed bits), whereas the minimal binary numeral is `1111`. Both denote 15. When the original is a declared two-digit hex field, preserve the eight-bit display and do not discard width information.

### Example 21 — `(10B)_16`

`1` → `0001`, `0` → `0000`, `B` → `1011`. Full expansion: `0001 0000 1011`. Minimal representation: `100001011`. Check: `256+11=267`. Dropping the middle group would incorrectly produce `1B` (27 decimal).

## 14. Width, padding and representation contracts

There are three separate questions:

- What is the mathematical value?
- How many digits appear in the numeral supplied?
- Has a fixed representation width been explicitly specified?

For an ordinary nonnegative integer, adding leading zeros does not change the value. But a schema, interface or exercise may require a particular width. A schema is a description of how to interpret a data field; its width and other rules are part of its representation contract.

| Task | Correct result | Reason |
| --- | --- | --- |
| Convert decimal 4 to minimal binary | `100` | No width is specified. |
| Convert decimal 4 to a declared 8-bit nonnegative pattern | `00000100` | Left-pad to the requested width. |
| Convert `100` to hex | `4` | Temporary grouping gives `0100`. |
| Expand declared two-digit hex `04` | `00000100` | Preserve two four-bit groups. |
| Convert integer zero to minimal hex | `0` | Do not return an empty numeral. |
| Represent decimal 256 in a declared 8-bit unsigned field | Does not fit | Its minimal binary numeral has nine digits. Do not silently truncate. |

Do not infer physical storage size from a numeral alone. `0x04` is written using two hex digits but the notation alone does not prove that any particular computer stores it in one byte. A tool can display a number in more digits than are needed. If you know a source bit pattern is five bits wide, a hex display may need eight bits of temporary grouping; keep the original five-bit width as metadata. For example `10101` becomes `0001 0101` → `15`; the hex representation alone cannot recover the original width. Preserve the five-bit claim only when supplied by the contract.

If you encounter a negative mathematical value such as `−5`, its magnitude is 5; the ordinary signed numeral `−101` in base 2 expresses the same mathematical value. That is not yet an encoded fixed-width two's-complement bit pattern. Signed encoding is covered in lesson 06. Fractional conversion, including numbers that require approximation, belongs to lesson 08. The current algorithms assume nonnegative integers.

## 15. Independent verification and round trips

A **round trip** converts a value to another representation and then converts it back. Correct integer conversions preserve the value. When original width matters, explicitly verify width as well as value. A round trip is useful but does not automatically detect all errors: two methods could share the same wrong assumption about the input. Always declare the base, validate digits and use a second method.

### Round trip A — decimal 45 → binary → decimal

Repeated division: `45=2×22+1`, `22=2×11+0`, `11=2×5+1`, `5=2×2+1`, `2=2×1+0`, `1=2×0+1`. Reverse gives `101101`.

Independent positional expansion: `32+8+4+1=45`. The initial and final values agree.

### Round trip B — decimal 73 → hexadecimal → decimal

`73=16×4+9`, `4=16×0+4`; result `49`. Check `4×16+9=64+9=73`. Independent additional check: binary `1001001` groups to `0100 1001`, also `49`.

### Round trip C — binary `1100101` → hex → binary

Group `110 0101`, pad temporarily to `0110 0101`, map to `65`. Expand `6` → `0110`, `5` → `0101`. Recovered eight-digit display `01100101`; minimal original seven-digit numeral `1100101`. Independent decimal comparison: `64+32+4+1=101` and `6×16+5=101`. If the seven-bit original width was a requirement, record the removal of exactly one temporary leading zero rather than guessing the source width from `65`.

### Verification worksheet

Copy this table to `learning-notes.md` (Section 6.1). Complete it with actual work, not the examples above as evidence of independent performance.

| Field | Your entry |
| --- | --- |
| Input and declared source base | |
| Destination base | |
| Required width or none | |
| Valid digit check | |
| Manual method and intermediate steps | |
| Temporary padding (if any) | |
| Computed result | |
| Expected result (after independent attempt) | |
| Independent method and calculation | |
| Round-trip result and width check | |
| Discrepancy or uncertainty | |
| Correction and new test | |
| Evidence class and location | |

The results in this lesson are illustrative mathematical derivations, not measurements from your device. If you use a calculator, record its name, input, base setting and actual observed result. Do not fill an observation field with an expected value that you did not observe.

## 16. Guided practical work (paper-first)

### Activity A — prepare a reference sheet

Create a powers-of-two table from 2^0 through 2^8 and a hexadecimal digit map. For each four-bit combination, evaluate its local weight sum. Verify the endpoints `0000` and `1111`. This prepares you to group without guessing.

### Activity B — convert the roadmap practice set

Attempt all eight prompts manually, writing both target results where requested. Keep the original source width separately when the prompt supplies leading zeros.

1. Decimal 0 to binary and hexadecimal.
2. Decimal 13 to binary and hexadecimal.
3. Decimal 255 to binary and hexadecimal.
4. Decimal 256 to binary and hexadecimal.
5. Hexadecimal `7E` to decimal.
6. Hexadecimal `0F` to decimal.
7. Hexadecimal `100` to decimal.
8. Binary `1010110` to hexadecimal.

<details>
<summary>Guided answer key — open after attempting</summary>

- `(0)_10` → base 2: 0 = 2×0+0. Read remainders in reverse: `(0)_2`. Check: 0 × 1 = 0.

- `(0)_10` → base 16: 0 = 16×0+0. Read remainders in reverse: `(0)_16`. Check: 0 × 1 = 0.

- `(13)_10` → base 2: 13 = 2×6+1; 6 = 2×3+0; 3 = 2×1+1; 1 = 2×0+1. Read remainders in reverse: `(1101)_2`. Check: 1 × 8 + 1 × 4 + 0 × 2 + 1 × 1 = 13.

- `(13)_10` → base 16: 13 = 16×0+13 (D). Read remainders in reverse: `(D)_16`. Check: 13 × 1 = 13.

- `(255)_10` → base 2: 255 = 2×127+1; 127 = 2×63+1; 63 = 2×31+1; 31 = 2×15+1; 15 = 2×7+1; 7 = 2×3+1; 3 = 2×1+1; 1 = 2×0+1. Read remainders in reverse: `(11111111)_2`. Check: 1 × 128 + 1 × 64 + 1 × 32 + 1 × 16 + 1 × 8 + 1 × 4 + 1 × 2 + 1 × 1 = 255.

- `(255)_10` → base 16: 255 = 16×15+15 (F); 15 = 16×0+15 (F). Read remainders in reverse: `(FF)_16`. Check: 15 × 16 + 15 × 1 = 255.

- `(256)_10` → base 2: 256 = 2×128+0; 128 = 2×64+0; 64 = 2×32+0; 32 = 2×16+0; 16 = 2×8+0; 8 = 2×4+0; 4 = 2×2+0; 2 = 2×1+0; 1 = 2×0+1. Read remainders in reverse: `(100000000)_2`. Check: 1 × 256 + 0 × 128 + 0 × 64 + 0 × 32 + 0 × 16 + 0 × 8 + 0 × 4 + 0 × 2 + 0 × 1 = 256.

- `(256)_10` → base 16: 256 = 16×16+0; 16 = 16×1+0; 1 = 16×0+1. Read remainders in reverse: `(100)_16`. Check: 1 × 256 + 0 × 16 + 0 × 1 = 256.

- `(7E)_16` → base 10: 7 × 16 + 14 × 1 = 126; hence `(126)_10`. Reverse check: `7E` after removing only nonessential leading zeros.

- `(0F)_16` → base 10: 0 × 16 + 15 × 1 = 15; hence `(15)_10`. Reverse check: `F` after removing only nonessential leading zeros.

- `(100)_16` → base 10: 1 × 256 + 0 × 16 + 0 × 1 = 256; hence `(256)_10`. Reverse check: `100` after removing only nonessential leading zeros.

- `(1010110)_2` → base 16: Pad on the left for grouping: `0101 0110` → `5 6` → `(56)_16` (minimal numeral). Check: 5 × 16 + 6 × 1 = 86.

</details>

### Activity C — optional calculator verification

If your installed calculator has a programmer mode, you may select the source base, enter one small nonnegative integer, switch to the destination base and compare with your manual result. Calculator interfaces and available widths vary; use only familiar, authorized local tools. Some modes treat values as fixed-width or signed; if settings are unclear, use the paper method instead. Do not assume the calculator output is ground truth or that the presence of a base selector proves a storage format. A regular calculator can still verify sums and integer division using multiplication and subtraction. No calculator observation is required for this lesson's independent mastery gate.

Expected example: decimal 45 should represent `101101` in binary and `2D` in hex, possibly with extra leading zeros in the display. Record what the tool actually shows, not this expectation. If the output disagrees, check the base, input, display width, sign interpretation and accidental leading or trailing digits. Stop and document uncertainty if you cannot explain a mismatch.

## 17. Real-world engineering relevance and trade-offs

| Situation | Why conversion helps | Boundary now |
| --- | --- | --- |
| Software engineering | Compare a numeric constant with a hex representation in a debugger. | Language-specific parsing and numeric types come later. |
| Data engineering | Read field values in a data contract or a hexadecimal data sample. | Parsing actual binary formats and schemas comes later. |
| DevOps and SRE | Interpret an offset or numeric diagnostic value documented in another base. | System-specific meaning must come from documentation; a number alone does not diagnose a fault. |
| Backend and distributed systems | Compare the numeric interpretation of a protocol field across systems. | Byte order and actual wire encoding are deferred. |
| ML and deep learning | Build a foundation for understanding how finite bit patterns can denote numeric values. | Floating-point formats and numerical accuracy are later lessons. |
| AI infrastructure | Read numeric hardware documentation and understand the basis of later width calculations. | A displayed hex number does not tell you memory usage or accelerator performance. |
| Generative AI engineering | Distinguish written numeric values from data encodings used later in text and model systems. | Tokenization is not base conversion; Unicode and text encoding come later. |

Decimal is readable for ordinary arithmetic but is not directly grouped into fixed-size binary digit blocks. Binary reveals bit positions but becomes long. Hexadecimal gives compact, lossless notation for integer bit patterns when the width contract is retained; it does not compress the stored data simply because the display uses fewer characters. Repeated division works across different bases, while grouping is efficient specifically when one base is an integer power of another. Always choose the format that fits the task and label it clearly.

## 18. Common mistakes and troubleshooting

| Mistake | Why it fails | Prevention |
| --- | --- | --- |
| Treating `10` as ten in every base | The weights depend on the base. | Write the base every time. |
| Allowing `2` in binary or `G` in hex | They are outside the digit set. | Validate all input before converting. |
| Using decimal division output such as 6.5 as a quotient | The integer algorithm requires whole quotient and remainder. | Check `N=r×q+a` with integer values. |
| Stopping when a remainder is zero | Zero is a valid digit. | Stop only when quotient reaches zero. |
| Reading remainders top to bottom | The first digit extracted has the lowest weight. | Reverse the complete remainder list. |
| Writing hex remainder 13 as `13` | It is one digit `D`. | Map every remainder to a single destination digit. |
| Grouping binary from the left without correct padding | The least significant group becomes misaligned. | Start from the rightmost bit. |
| Padding the right of an integer numeral | It multiplies its value by the base per added zero. | Add temporary leading zeros only. |
| Reversing groups during conversion | It changes place weights. | Preserve left-to-right group order. |
| Removing zeros within a hex digit's four-bit expansion | It changes group alignment. | Write every digit as four bits before removing any leading padding. |
| Returning an empty string for zero | Zero needs a numeral. | Keep at least one `0`. |
| Silently truncating a value to fit a width | The original value may be lost. | Mark it as not representable under that contract. |
| Calling `FF` negative without metadata | Signedness and width determine interpretation. | Treat it as nonnegative integer here; defer signed encoding. |
| Relying on the same calculator output twice | It is not independent verification. | Use positional sums, division or grouping independently. |

If a mismatch occurs, isolate the first incorrect step: validate the original base, recalculate each quotient and remainder, label positions, inspect padding, then repeat a fresh problem. Record the reason, not just the corrected result.

## 19. Independent exercises

Attempt without opening answer sections. Use paper and a reference powers table if necessary; no calculator for independent manual mastery. Record intermediate steps and a second check, not just a final numeral. The exercises are formative; the fresh gate in Section 20 is separate.

### Level A — conceptual recall

1. Explain the difference between value and numeral using a nonnegative number written in all three bases.
2. Why must the remainder be less than the divisor?
3. Why are remainder digits read in reverse order?
4. Why does one hexadecimal digit correspond to four binary positions?
5. Why is leading-zero padding harmless for value but potentially important for width?
6. Explain why the result of converting zero must not be empty.
7. Which inputs are invalid under their declared bases: `(1102)_2`, `(9F)_16`, `(4G)_16`, `(12A)_10`, `(000)_2`?
8. Why does `(FF)_16` alone not establish a signed value or physical storage width?

### Level B — six conversion directions

1. Convert `(11001)_2` to base 10.

2. Convert `(10011010)_2` to base 10.

3. Convert `(2C)_16` to base 10.

4. Convert `(1A3)_16` to base 10.

5. Convert `(27)_10` to base 2.

6. Convert `(128)_10` to base 2.

7. Convert `(171)_10` to base 16.

8. Convert `(1024)_10` to base 16.

9. Convert `(111001)_2` to base 16.

10. Convert `(100000001)_2` to base 16.

11. Convert `(B4)_16` to base 2.

12. Convert `(0A5)_16` to base 2.

### Level C — boundaries, verification and debugging

1. Convert decimal 15, 16 and 17 to binary and hex. Explain how a new hex position appears at 16.
2. Convert decimal 63, 64 and 65 to binary and hex. Explain the transition at 64.
3. Expand `03` hex to a full two-digit grouped binary pattern and to a minimal binary numeral. Explain the difference.
4. A learner groups `10101` as `1010 1` from the left and obtains `A1`. Correct the result.
5. A learner converts decimal 18 to binary but stops on the first remainder 0. Complete the conversion and explain the error.
6. Is decimal 256 representable as an eight-bit unsigned pattern? Show why without truncating it.
7. Compare `0x10`, `0b10` and decimal `10`. Are they equal?
8. Compare `1F` and `F1` in decimal. Why does reversing hex digits change their meaning?

<details>
<summary>Independent practice answers — open after completing Levels A–C</summary>

**Level A:**

1. Example: 13 decimal = `1101` binary = `D` hex. One quantity, three notations.
2. If the remainder is at least the divisor, another complete group fits, contradicting the definition of the whole quotient.
3. The first division extracts the units position; successive divisions extract progressively higher weights.
4. Four binary digits allow sixteen patterns, with values from 0 to 15; these map exactly to the sixteen hex digits.
5. Additional leading positions have zero contribution. They may still be needed to preserve a declared width.
6. The numeral `0` explicitly denotes the value; an empty input is not a valid numeral here.
7. Invalid: `1102` in binary, `4G` in hex, `12A` in decimal. `9F` and `000` are valid in their declared bases.
8. `FF` has nonnegative positional value 255. A signed representation or physical allocation requires additional metadata.

**Level B:**

1. 1 × 16 + 1 × 8 + 0 × 4 + 0 × 2 + 1 × 1 = 25; hence `(25)_10`. Reverse check: `11001` after removing only nonessential leading zeros.

2. 1 × 128 + 0 × 64 + 0 × 32 + 1 × 16 + 1 × 8 + 0 × 4 + 1 × 2 + 0 × 1 = 154; hence `(154)_10`. Reverse check: `10011010` after removing only nonessential leading zeros.

3. 2 × 16 + 12 × 1 = 44; hence `(44)_10`. Reverse check: `2C` after removing only nonessential leading zeros.

4. 1 × 256 + 10 × 16 + 3 × 1 = 419; hence `(419)_10`. Reverse check: `1A3` after removing only nonessential leading zeros.

5. 27 = 2×13+1; 13 = 2×6+1; 6 = 2×3+0; 3 = 2×1+1; 1 = 2×0+1. Read remainders in reverse: `(11011)_2`. Check: 1 × 16 + 1 × 8 + 0 × 4 + 1 × 2 + 1 × 1 = 27.

6. 128 = 2×64+0; 64 = 2×32+0; 32 = 2×16+0; 16 = 2×8+0; 8 = 2×4+0; 4 = 2×2+0; 2 = 2×1+0; 1 = 2×0+1. Read remainders in reverse: `(10000000)_2`. Check: 1 × 128 + 0 × 64 + 0 × 32 + 0 × 16 + 0 × 8 + 0 × 4 + 0 × 2 + 0 × 1 = 128.

7. 171 = 16×10+11 (B); 10 = 16×0+10 (A). Read remainders in reverse: `(AB)_16`. Check: 10 × 16 + 11 × 1 = 171.

8. 1024 = 16×64+0; 64 = 16×4+0; 4 = 16×0+4. Read remainders in reverse: `(400)_16`. Check: 4 × 256 + 0 × 16 + 0 × 1 = 1024.

9. Pad on the left for grouping: `0011 1001` → `3 9` → `(39)_16` (minimal numeral). Check: 3 × 16 + 9 × 1 = 57.

10. Pad on the left for grouping: `0001 0000 0001` → `1 0 1` → `(101)_16` (minimal numeral). Check: 1 × 256 + 0 × 16 + 1 × 1 = 257.

11. Expand each digit: `1011 0100`. Minimal numeral: `(10110100)_2`. Preserve the grouped width if requested. Check: 11 × 16 + 4 × 1 = 180.

12. Expand each digit: `0000 1010 0101`. Minimal numeral: `(10100101)_2`. Preserve the grouped width if requested. Check: 0 × 256 + 10 × 16 + 5 × 1 = 165.

**Level C:**

| Decimal | Binary | Hex |
| --- | --- | --- |
| 15 | `1111` | `F` |
| 16 | `10000` | `10` |
| 17 | `10001` | `11` |
| 63 | `111111` | `3F` |
| 64 | `1000000` | `40` |
| 65 | `1000001` | `41` |

1. See the first three rows. At 16, the units position resets to 0 and the next hex position has value 1. Verify `16=1×16+0`.
2. See the last three rows. At 64, a new binary position of weight 64 appears. Check `3F=3×16+15=63`, `40=4×16=64`, `41=4×16+1=65`.
3. `03` → `0000 0011` (8 displayed bits); minimal `11` (2 digits); both equal 3.
4. Correct grouping: `1 0101` → `0001 0101` → `15`. Original binary value `16+4+1=21`; `1×16+5=21`. `A1` means 161, so it is not equivalent.
5. `18=2×9+0`, `9=2×4+1`, `4=2×2+0`, `2=2×1+0`, `1=2×0+1`. Reverse gives `10010`. Check `16+2=18`. A zero remainder does not terminate the procedure.
6. No. `256=2^8`, requiring `100000000`, which has nine bits; eight unsigned bits can reach only `128+64+32+16+8+4+2+1=255`. Formal ranges are covered in lesson 05.
7. `0x10=16`, `0b10=2`, and decimal `10=10`; the values differ.
8. `1F=16+15=31`; `F1=15×16+1=241`. Each digit occupies a different weight after reversal.

</details>

## 20. Fresh mastery assessment and remediation

Attempt these ten fresh conversions independently. Use the manual methods in the lesson. For each question, record the source and destination base, working, final result and an independent check. Each is worth one point only when the requested conversion is correct, the representation assumptions are correct and the reasoning and check are shown. An answer copied from the key is not evidence. Do not open the key until you have saved your work.

1. Convert `(101110)_2` to base 10.

2. Convert `(E3)_16` to base 10.

3. Convert `(38)_10` to base 2.

4. Convert `(205)_10` to base 16.

5. Convert `(1110110)_2` to base 16.

6. Convert `(9C)_16` to base 2.

7. Convert `(000)_16` to base 2; report the minimal numeral and the full grouped expansion.

8. Convert `(257)_10` to base 16.

9. Convert `(10011)_2` to base 16.

10. Convert `(07)_16` to base 2. Show both the full grouped expansion and the minimal numeral.

<details>
<summary>Fresh mastery answer key — open after saving the assessment</summary>

1. 1 × 32 + 0 × 16 + 1 × 8 + 1 × 4 + 1 × 2 + 0 × 1 = 46; hence `(46)_10`. Reverse check: `101110` after removing only nonessential leading zeros.

2. 14 × 16 + 3 × 1 = 227; hence `(227)_10`. Reverse check: `E3` after removing only nonessential leading zeros.

3. 38 = 2×19+0; 19 = 2×9+1; 9 = 2×4+1; 4 = 2×2+0; 2 = 2×1+0; 1 = 2×0+1. Read remainders in reverse: `(100110)_2`. Check: 1 × 32 + 0 × 16 + 0 × 8 + 1 × 4 + 1 × 2 + 0 × 1 = 38.

4. 205 = 16×12+13 (D); 12 = 16×0+12 (C). Read remainders in reverse: `(CD)_16`. Check: 12 × 16 + 13 × 1 = 205.

5. Pad on the left for grouping: `0111 0110` → `7 6` → `(76)_16` (minimal numeral). Check: 7 × 16 + 6 × 1 = 118.

6. Expand each digit: `1001 1100`. Minimal numeral: `(10011100)_2`. Preserve the grouped width if requested. Check: 9 × 16 + 12 × 1 = 156.

7. `000` expands to `0000 0000 0000`; minimal numeral `(0)_2`. Check: 0×256+0×16+0=0. Keep twelve displayed bits if the three-digit field width is required.

8. 257 = 16×16+1; 16 = 16×1+0; 1 = 16×0+1. Read remainders in reverse: `(101)_16`. Check: 1 × 256 + 0 × 16 + 1 × 1 = 257.

9. Pad on the left for grouping: `0001 0011` → `1 3` → `(13)_16` (minimal numeral). Check: 1 × 16 + 3 × 1 = 19.

10. Expand each digit: `0000 0111`. Minimal numeral: `(111)_2`. Preserve the grouped width if requested. Check: 0 × 16 + 7 × 1 = 7.

</details>

### Three independent round trips (without tools)

Use three new inputs, not copied from Section 15: decimal 90 → binary → decimal; decimal 109 → hex → decimal; binary `1011101` → hex → binary. For the final task report both grouped expansion and minimal result. Show forward and reverse workings using different methods. Verify equality of value and preserve width metadata where applicable.

<details>
<summary>Round-trip check values — open after independent work</summary>

- 90 → `1011010` → 90 (`64+16+8+2`).
- 109 → `6D` → 109 (`6×16+13`).
- `1011101` → `5D` → `0101 1101`; minimal `1011101`, value `64+16+8+4+1=93`. The one temporary leading zero may be removed because the original seven-digit numeral is known.

</details>

### Completion criteria (roadmap gate)

- At least **9/10** initially on the fresh conversion assessment covering all six directions.
- Correct all missed concepts through remediation and fresh variants; do not change the original first-attempt score.
- Demonstrate all three round trips manually without tools, including padding explanation and an independent check.
- Explain the division identity, stopping rule and why the remainder order is reversed; reconstruct four-bit grouping from `16=2^4`.
- Correctly distinguish zero, invalid input, value, temporary padding, declared width and out-of-range behavior under the stated nonnegative contract.
- Save reproducible work in `learning-notes.md`, including errors and their correction. Do not invent results.

Use the module's 0/1/2 scale: 0 = cannot explain or perform; 1 = can do with guidance or incomplete reasoning; 2 = independently correct with explanation and evidence. The initial assessment threshold is not a substitute for the other requirements. If you have not met a requirement, keep the lesson pending or at score 1 as appropriate. Safety and evidence-integrity vetoes cannot be averaged away.

### Remediation procedure

For each error, identify the assumption that failed, restate the rule and create a new input of the same kind before looking at its answer. For example, if you grouped from the left, use `1001011` for a new right-aligned grouping; if you stopped on a zero remainder, use decimal 20 for a new division trace. Verify the new result independently. If both checks disagree, do not mark the concept complete until resolved. Re-attempt missed items using fresh operands; if the initial score was below 9/10, practise weak areas and complete another fresh ten-item assessment covering all six directions. Record dates, attempts, results, and any remaining uncertainty.

| Requirement | Status | Evidence or remediation |
| --- | --- | --- |
| Prerequisite recall | Not assessed | |
| Fresh conversion score (initial / retest) | Not assessed | |
| All six directions | Not assessed | |
| Three manual round trips | Not assessed | |
| Padding and width explanation | Not assessed | |
| All errors remediated or explicitly pending | Not assessed | |
| Safety and evidence integrity | Not assessed | |
| Lesson mastery score (0/1/2) | Not assessed | |

No score or observation is prefilled. Notes alone are not proof of independent mastery.

## 21. Summary and next lesson

- Base conversion changes notation, not the underlying mathematical value.
- To convert a binary or hexadecimal integer to decimal, expand by its positional weights.
- To convert decimal integers to binary or hexadecimal, repeatedly divide by the destination base, retain every remainder and read from last to first when the quotient reaches zero.
- A single hex digit maps to four binary bits because `16=2^4`.
- Group integer bits from the right, adding temporary zeros only on the left. Expand every hex digit to exactly four bits before considering minimal notation.
- Verify with a second mathematical method and record original width separately when it matters.

Complete the learning record for this exact filename in `learning-notes.md`. Keep the mastery assessment pending until actual work meets all requirements. Do not proceed without mastering these concepts.

**Next lesson:** `03-bits-nibbles-bytes-and-machine-words.md`. You will learn to count bit patterns, distinguish the units of digital representation and understand why architecture-defined words are not universally the same size. The conversion skills here are its prerequisite.
