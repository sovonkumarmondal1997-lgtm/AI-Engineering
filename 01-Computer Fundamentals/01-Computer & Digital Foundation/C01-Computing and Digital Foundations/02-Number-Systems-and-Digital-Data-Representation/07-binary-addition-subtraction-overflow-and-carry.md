# 07 — Binary Addition, Subtraction, Overflow and Carry

**Version:** 1.0  
**Level:** Complete beginner — Stage 0, lesson 07  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `02-Number-Systems-and-Digital-Data-Representation/`  
**File:** `07-binary-addition-subtraction-overflow-and-carry.md`

This is a self-study lesson. All examples and expected answers are mathematical teaching data, not measured results from your computer. Record your own work and verification in `learning-notes.md`.

## 1. Introduction — when a correct calculation does not fit

Imagine a counter with only four decimal digit positions. It can display 9999, but after adding one it cannot display 10000 without a fifth position. The mathematics is still correct; the display has a limit. If the display is explicitly designed to retain only four digits, it shows 0000 instead. Another system might stop and report an error.

Binary arithmetic works with the same idea, except each column uses only 0 and 1. Two units in one column become one unit in the next column. A finite number of bits restricts what a result can represent. When the correct value is outside that range, we must recognize the failure to fit instead of blindly accepting the stored bits.

This lesson teaches two related but distinct skills:

- Calculate the output pattern by adding or subtracting binary digits, one column at a time.
- Determine whether that output is a valid encoding of the intended mathematical result, under the specified unsigned or signed interpretation.

A key engineering lesson is that a carry is not the same as signed overflow. A carry can appear in a valid signed calculation; signed overflow can happen with no final carry. You need both the representation contract and the arithmetic trace to diagnose a result correctly.

## 2. Learning objectives and scope

By the end, independently:

1. Explain why base-two addition carries at 2 and subtraction borrows 2 units.
2. Calculate binary sums and differences at a declared bit width with all column steps.
3. Record the exact mathematical result separately from the stored pattern.
4. Explain the nonnegative remainder rule for fixed-width modular arithmetic.
5. Detect unsigned addition overflow from carry-out, and unsigned subtraction range violation from final borrow.
6. Detect signed two's-complement overflow for addition and subtraction using exact ranges and sign rules.
7. Perform subtraction by complement addition and explain why the method works, including zero and minimum-value cases.
8. Verify the results independently by decimal arithmetic, and explain how widening can preserve exact results.
9. Solve eight fresh mixed cases with complete unsigned and signed reasoning and document the evidence.

**Master independently now (M):** column arithmetic, fixed-width patterns, signed/unsigned interpretation, carry, borrow, overflow and verification.

**Introductory only (I):** arithmetic logic unit (ALU), conceptual carry propagation, and the existence of architecture-specific condition flags.

**Deferred (D):** gate circuits, half/full-adder implementation, timing analysis, CPU flags and instruction semantics, language-specific numeric promotions, exceptions and integer overflow behavior. These belong to later digital logic, CPU architecture and programming lessons. Fractional arithmetic is not taught here; lesson 08 introduces fixed-point and floating-point representation.

## 3. Prerequisites and readiness diagnostic

Required: lesson `02-decimal-binary-and-hexadecimal-conversions.md`, lesson `05-unsigned-integers-and-representable-ranges.md`, lesson `06-signed-integers-and-twos-complement.md`, and the bit-position concepts from lessons 01–03. Review the earlier lessons if any item below is unclear. Do not assume that reading those lessons is evidence of mastery.

Attempt before checking:

| ID | Recall task |
|---|---|
| R1 | Convert `10110` binary to decimal using place values. |
| R2 | What are the unsigned and signed two's-complement ranges for 5 bits? |
| R3 | Interpret `11010` as unsigned5 and signed5. |
| R4 | Encode −6 in signed5 and explain the width. |
| R5 | Divide 19 by 8; give quotient and nonnegative remainder. |
| R6 | Explain the difference between sign extension and zero extension. |

**Check only after attempting:** R1: 16+4+2=22. R2: unsigned 0–31; signed −16–15. R3: unsigned 26; signed 26−32=−6. R4: 32−6=26, `11010`. R5: quotient 2, remainder 3 because 19=2×8+3. R6: sign extension repeats the old sign bit to preserve a signed two's-complement value; zero extension adds leading zero bits to preserve an unsigned value.

All six are prerequisites for the relevant procedures. Correct missed concepts with fresh values before attempting the corresponding section. Record actual results, not expected answers, in your notes.

## 4. Notation and the representation contract

An operand is an input to an arithmetic operation. In `A−B`, A is the minuend (the quantity being subtracted from) and B is the subtrahend (the quantity being subtracted).

| Symbol or term | Meaning |
|---|---|
| `n` | Declared number of bits; positive integer |
| `i` | Bit position, from 0 at the right to n−1 at the left |
| `A`, `B` | Two n-bit operand patterns |
| `a_i`, `b_i` | Individual bits of the operands |
| `r_i` | Result bit in position i |
| `c_i`, `c_(i+1)` | Carry into and out of position i |
| `d_i`, `d_(i+1)` | Borrow into and out of position i |
| `U(A)`, `S(A)` | Unsigned and signed two's-complement values of A |
| `M = 2^n` | Number of patterns and the modulus |
| `E` | Exact mathematical result, with no width limit |
| `R` | Unsigned numerical code of the stored n-bit pattern |
| `mod` | Nonnegative remainder on division by a positive modulus |
| `floor(x)` | Greatest integer not greater than x |
| `MSB`, `LSB` | Most significant and least significant bit |
| `NOT B` | Invert every one of B's n bits, not an unbounded operation |
| C / B / V | In lesson tables: final addition carry / final subtraction borrow / signed overflow; not universal hardware flag names |

All bare bit strings in code formatting, such as `1010`, are binary in this lesson unless another base is stated. Normal arithmetic expressions in prose use decimal unless labeled otherwise. `^` means exponentiation. `×` means multiplication. The symbol `−` means mathematical subtraction; plain `-` may appear in code blocks. A yes/no overflow indicator describes whether a result fits a specified representation, not whether a processor actually raised an exception.

Before solving a problem write down its contract:

```text
Width: n bits
Operands: A and B, each exactly n bits
Operation: addition or subtraction
Interpretations to examine: unsigned and signed two's complement
Result policy for this worksheet: retain the low n bits (modulo 2^n)
Initial carry or borrow for an ordinary two-operand calculation: 0
Check: exact arithmetic, range, final carry/borrow and signed overflow
```

The modular policy is an explicit model used to study bit patterns. A real API, numeric library or programming language may reject, widen, trap, saturate or apply another policy. No actual runtime behavior is implied. Also, bit significance in this worksheet is not a memory byte order or physical transmission order.

## 5. Why binary arithmetic uses carry and borrow

In decimal, the ones position has weight 1 and the next has weight 10. Ten ones equal one ten. In binary, the weights from the right are 1, 2, 4, 8 and so on. Two units of one weight equal one unit of the next weight. Thus carrying preserves the amount, while replacing two lower-weight units with one higher-weight unit.

```text
Position:         3   2   1   0
Unsigned weight:  8   4   2   1

Two units of weight 1  = one unit of weight 2
Two units of weight 2  = one unit of weight 4
Two units of weight 4  = one unit of weight 8
```

Borrowing is the reverse exchange: one unit from the next higher position becomes two units of the current position. A borrowed unit must also be accounted for in the next column. Omitting this obligation changes the amount.

The rules are local: each position consumes two bits and an incoming carry or borrow; it writes a result bit and a carry or borrow for the next position. Process from the least significant position toward the most significant position. The most significant output must be recorded even when it is outside the stored width.

## 6. Binary addition — one column at a time

### 6.1 Four elementary rules

| A bit | B bit | Sum in binary (no incoming carry) | Result bit | Carry out |
|---:|---:|---|---:|---:|
| 0 | 0 | `0` | 0 | 0 |
| 0 | 1 | `1` | 1 | 0 |
| 1 | 0 | `1` | 1 | 0 |
| 1 | 1 | `10` | 0 | 1 |

`1+1=10` in binary means the decimal value two, not ten. With an incoming 1, `1+1+1=11` in binary: write 1 and carry 1.

### 6.2 General rule with incoming carry

For each position, calculate `t = a_i + b_i + c_i`. It can only be 0, 1, 2 or 3. The output bit is `r_i = t mod 2`. The outgoing carry is `c_(i+1) = floor(t/2)`. The floor expression here simply means the quotient after division by 2 with integer remainder. For instance, 3=2×1+1, so write 1, carry 1.

| A bit | B bit | Carry in | t | Result bit | Carry out |
|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 1 | 0 |
| 0 | 1 | 1 | 2 | 0 | 1 |
| 1 | 0 | 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 2 | 0 | 1 |
| 1 | 1 | 0 | 2 | 0 | 1 |
| 1 | 1 | 1 | 3 | 1 | 1 |

### 6.3 Manual method

1. Confirm both operands have the required width. If starting with mathematical values, check that each can be encoded in the chosen interpretation before converting.
2. Align positions; place the least significant bits on the right.
3. Start with `c_0=0`.
4. Add the two bits and carry-in. Write the remainder and pass the quotient to the next position.
5. Repeat until the highest position has been processed. Keep the final carry separately.
6. Read the stored pattern from left to right; calculate exact unsigned and signed sums separately, then check their ranges.

### 6.4 Conceptual propagation diagram

```text
higher significance                                lower significance
 final carry <- [column 3] <- [column 2] <- [column 1] <- [column 0] <- 0
                    |             |             |             |
                   r3            r2            r1            r0

Stored pattern = r3 r2 r1 r0
```

Each arrow denotes the logical dependency of carry between columns. This is a conceptual mathematical model, not a particular CPU schematic or physical timing measurement. Hardware may calculate carries in ways that do not simply wait for every preceding column.

### 6.5 Worked example — no carry out, no overflow

Width: 4 bits. Operands: `0011` + `0010`. Work from bit 0 on the right to bit 3 on the left. Initial carry = 0.

| Bit i | A bit | B bit | Carry in | Column calculation (decimal) | Result bit | Carry out |
|---:|---:|---:|---:|---|---:|---:|
| 0 | 1 | 0 | 0 | 1 + 0 + 0 = 1 | 1 | 0 |
| 1 | 1 | 1 | 0 | 1 + 1 + 0 = 2 | 0 | 1 |
| 2 | 0 | 0 | 1 | 0 + 0 + 1 = 1 | 1 | 0 |
| 3 | 0 | 0 | 0 | 0 + 0 + 0 = 0 | 0 | 0 |

Read the result bits from highest position to lowest: `0101`. Final carry = 0.

- **Unsigned:** 3 + 2 = 5 exactly; stored pattern means 5. Range is 0 to 15; unsigned range violation: no.
- **Signed:** 3 + 2 = 5 exactly; stored pattern means 5. Range is -8 to 7; signed overflow: no.
- **Independent check:** 5 mod 16 = 5; 5 mod 16 = 5. Both mathematical interpretations predict the same stored bits. This does not mean both exact results fit.

### 6.6 Worked example — 7 plus 1, carry propagates

Width: 4 bits. Operands: `0111` + `0001`. Work from bit 0 on the right to bit 3 on the left. Initial carry = 0.

| Bit i | A bit | B bit | Carry in | Column calculation (decimal) | Result bit | Carry out |
|---:|---:|---:|---:|---|---:|---:|
| 0 | 1 | 1 | 0 | 1 + 1 + 0 = 2 | 0 | 1 |
| 1 | 1 | 0 | 1 | 1 + 0 + 1 = 2 | 0 | 1 |
| 2 | 1 | 0 | 1 | 1 + 0 + 1 = 2 | 0 | 1 |
| 3 | 0 | 0 | 1 | 0 + 0 + 1 = 1 | 1 | 0 |

Read the result bits from highest position to lowest: `1000`. Final carry = 0.

- **Unsigned:** 7 + 1 = 8 exactly; stored pattern means 8. Range is 0 to 15; unsigned range violation: no.
- **Signed:** 7 + 1 = 8 exactly; stored pattern means -8. Range is -8 to 7; signed overflow: yes.
- **Independent check:** 8 mod 16 = 8; 8 mod 16 = 8. Both mathematical interpretations predict the same stored bits. This does not mean both exact results fit.

### 6.7 Worked example — all ones plus one

Width: 4 bits. Operands: `1111` + `0001`. Work from bit 0 on the right to bit 3 on the left. Initial carry = 0.

| Bit i | A bit | B bit | Carry in | Column calculation (decimal) | Result bit | Carry out |
|---:|---:|---:|---:|---|---:|---:|
| 0 | 1 | 1 | 0 | 1 + 1 + 0 = 2 | 0 | 1 |
| 1 | 1 | 0 | 1 | 1 + 0 + 1 = 2 | 0 | 1 |
| 2 | 1 | 0 | 1 | 1 + 0 + 1 = 2 | 0 | 1 |
| 3 | 1 | 0 | 1 | 1 + 0 + 1 = 2 | 0 | 1 |

Read the result bits from highest position to lowest: `0000`. Final carry = 1.

- **Unsigned:** 15 + 1 = 16 exactly; stored pattern means 0. Range is 0 to 15; unsigned range violation: yes.
- **Signed:** -1 + 1 = 0 exactly; stored pattern means 0. Range is -8 to 7; signed overflow: no.
- **Independent check:** 16 mod 16 = 0; 0 mod 16 = 0. Both mathematical interpretations predict the same stored bits. This does not mean both exact results fit.

The two central examples are worth drawing as aligned arithmetic:

```text
      0111                     1111
    + 0001                   + 0001
    ------                   ------
    0 1000                   1 0000
      ^^^^                     ^^^^
      kept                     kept

Final carry = 0              Final carry = 1
Signed overflow = yes        Signed overflow = no
```

The leading bit outside the four stored bits is the final carry, not a fifth bit belonging to the stored result. In the first calculation, the carry enters the highest position but does not leave it. In the second it leaves the highest position. Neither observation alone determines signed representability.

## 7. Exact arithmetic versus fixed-width modular arithmetic

### 7.1 The remainder model

With `n` bits, there are `M=2^n` patterns. Suppose a mathematical result E is divided by M. There are integers q and R such that `E = q × M + R` and `0 ≤ R < M`. The modular result is R. It is always within the unsigned encoding range and can therefore be written in n bits. This is the pattern retained by the worksheet model.

For four bits M=16. For 19, `19 = 1×16 + 3`, so the stored code is 3 or `0011`. For −2, `−2 = (−1)×16 + 14`, so the nonnegative remainder is 14 or `1110`. The stored pattern does not say by itself whether the intended exact result was 14, −2 or another integer differing by a multiple of 16.

```text
Exact E  =  ...  -2      14      30  ...
                   |       |       |
                   +-------+-------+
                           |
                     R = 14 = 1110  (width 4)
```

The arrows mean that several different exact integers have the same remainder. They are not equal mathematical values. Here `1110` decodes to 14 unsigned or −2 signed4.

### 7.2 Why signed and unsigned operations produce the same bits

For any n-bit operand X, its signed value is either U(X) or U(X)−M. Replacing an operand by another value differing by M changes the exact sum or difference by a multiple of M, but not its remainder. Thus the same n-bit column procedure works for both unsigned and signed two's-complement input patterns. What differs is the interpretation of the operands and whether the exact result fits the intended range.

### 7.3 Why the final carry detects unsigned addition overflow

For two n-bit unsigned operands, each is between 0 and M−1. Their sum is between 0 and 2M−2. Therefore the sum can be written as `U(A)+U(B) = C × M + R`, where C is either 0 or 1. By construction, the columns yield C as the final carry and R as the retained value.

- C=0: exact sum is R and fits unsigned n-bit.
- C=1: exact sum is M+R, outside the unsigned range; retaining R loses the high-order contribution.

The rule assumes ordinary two-operand addition with initial carry zero. An intermediate carry between columns is not necessarily an overflow. For example, `0001+0001=0010` has an internal carry but no final carry.

### 7.4 Common width ranges

| Width | Modulus M | Unsigned interval | Signed two's-complement interval |
|---:|---:|---|---|
| 4 | 16 | 0–15 | −8–7 |
| 8 | 256 | 0–255 | −128–127 |
| 16 | 65,536 | 0–65,535 | −32,768–32,767 |
| 32 | 4,294,967,296 | 0–4,294,967,295 | −2,147,483,648–2,147,483,647 |

## 8. Signed addition overflow — a different question

### 8.1 Definition and range test

An n-bit signed two's-complement integer has range `−2^(n−1)` through `2^(n−1)−1`. Decode each operand as signed, add those mathematical values, and ask whether the exact answer lies in that inclusive interval. If it lies outside either end, signed overflow occurred. Both excessively positive and excessively negative exact results count as signed overflow in this lesson.

For 4-bit signed addition, `7+1=8` is out of range although the bit pattern `1000` exists. It decodes to −8, not +8. Conversely, `−1+1=0` fits even though adding their raw patterns produces a carry-out.

### 8.2 Sign rule for addition

For ordinary two-operand addition in the declared signed two's-complement model, overflow occurs exactly when both operands have the same sign bit and the stored result has the opposite sign bit. Sign bit 0 includes zero, not just positive values.

| Sign bit A | Sign bit B | Stored sign bit | Signed overflow? |
|---:|---:|---:|---|
| 0 | 0 | 0 | No |
| 0 | 0 | 1 | Yes |
| 0 | 1 | 0 or 1 | No |
| 1 | 0 | 0 or 1 | No |
| 1 | 1 | 0 | Yes |
| 1 | 1 | 1 | No |

Why? Write H=2^(n−1). The signed interval is −H through H−1. Two nonnegative operands have an exact sum between 0 and 2H−2; if it exceeds H−1, the retained code has sign bit 1. Two negative operands have an exact sum between −2H and −2; if it is below −H, adding M=2H to obtain the retained code gives a nonnegative signed result. Opposite-sign operands have a sum between −H and H−2, so they cannot overflow. The range check is the most direct independent confirmation.

### 8.3 Four combinations of carry and signed overflow

All four combinations are possible. Here all values have width 4.

| ID | Width | Operand A | Operation | Operand B |
|---|---:|---|:---:|---|
| A | 4 | `0011` | + | `0010` |
| B | 4 | `0111` | + | `0001` |
| C | 4 | `1111` | + | `0001` |
| D | 4 | `1000` | + | `1000` |

**Comparison results:**

| ID | Unsigned exact | Signed exact | Stored pattern | Stored U / S | Final C or B | Unsigned violation | Signed overflow |
|---|---:|---:|---|---|---|---|---|
| A | 5 | 5 | `0101` | 5 / 5 | C=0 | no | no |
| B | 8 | 8 | `1000` | 8 / -8 | C=0 | no | yes |
| C | 16 | 0 | `0000` | 0 / 0 | C=1 | yes | no |
| D | 16 | -16 | `0000` | 0 / 0 | C=1 | yes | yes |

The same carry value can occur with or without signed overflow. Similarly, the same overflow decision can occur with or without carry. Do not substitute one indicator for the other.

### 8.4 Optional insight — carry into versus out of the sign position

For this ordinary addition model, signed overflow also equals 1 when the carry into the MSB differs from the carry out of the MSB. For example, `0111+0001` has carry into the MSB 1 and carry out 0. `1111+0001` has both 1. This check is optional; the range and sign rules are required. The actual circuit design is deferred.

## 9. Binary subtraction — one column at a time

### 9.1 Basic subtraction without incoming borrow

| A bit | B bit | Difference | Result bit | Borrow out |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | −1 | 1 | 1 |
| 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 |

If a column gives −1, borrow one unit of the next higher weight. Its contribution is two units in the current column, turning −1 into 1. The borrow is subtracted in the next column. The expression −1 is the intermediate decimal difference, not a stored binary digit.

### 9.2 General rule with incoming borrow

Let `t = a_i − b_i − d_i`. The possible t values are −2, −1, 0 and 1.

- If t is nonnegative: write t, borrow 0.
- If t is negative: write t+2, borrow 1.

Equivalently, the result bit is t mod 2, using the nonnegative remainder. A difference of −2 becomes 0 after borrowing 2, not 1.

| A bit | B bit | Borrow in | t | Result bit | Borrow out |
|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | −1 | 1 | 1 |
| 0 | 1 | 0 | −1 | 1 | 1 |
| 0 | 1 | 1 | −2 | 0 | 1 |
| 1 | 0 | 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 | 0 |
| 1 | 1 | 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | −1 | 1 | 1 |

### 9.3 Manual method

Write A above B, align both to n bits, and start at position 0 with `d_0=0`. At each column subtract B and the incoming borrow from A. If negative, add 2 and record outgoing borrow 1. Otherwise keep the difference and record 0. Continue until the highest position. Record the final borrow and the result independently. Verify the exact unsigned and signed differences in decimal; do not confuse their ranges.

```text
 final borrow <- [column 3] <- [column 2] <- [column 1] <- [column 0] <- 0
                     |             |             |             |
                    r3            r2            r1            r0
```

This diagram is a logical dependency sketch, not a hardware implementation.

### 9.4 Worked example — 8 minus 3, borrow propagation

Width: 4 bits. Operands: `1000` - `0011`. Work from bit 0 on the right to bit 3 on the left. Initial borrow = 0.

| Bit i | A bit | B bit | Borrow in | Column calculation (decimal) | Result bit | Borrow out |
|---:|---:|---:|---:|---|---:|---:|
| 0 | 0 | 1 | 0 | 0 - 1 - 0 = -1 | 1 | 1 |
| 1 | 0 | 1 | 1 | 0 - 1 - 1 = -2 | 0 | 1 |
| 2 | 0 | 0 | 1 | 0 - 0 - 1 = -1 | 1 | 1 |
| 3 | 1 | 0 | 1 | 1 - 0 - 1 = 0 | 0 | 0 |

Read the result bits from highest position to lowest: `0101`. Final borrow = 0.

- **Unsigned:** 8 - 3 = 5 exactly; stored pattern means 5. Range is 0 to 15; unsigned range violation: no.
- **Signed:** -8 - 3 = -11 exactly; stored pattern means 5. Range is -8 to 7; signed overflow: yes.
- **Independent check:** 5 mod 16 = 5; -11 mod 16 = 5. Both mathematical interpretations predict the same stored bits. This does not mean both exact results fit.

### 9.5 Worked example — 3 minus 5, final borrow

Width: 4 bits. Operands: `0011` - `0101`. Work from bit 0 on the right to bit 3 on the left. Initial borrow = 0.

| Bit i | A bit | B bit | Borrow in | Column calculation (decimal) | Result bit | Borrow out |
|---:|---:|---:|---:|---|---:|---:|
| 0 | 1 | 1 | 0 | 1 - 1 - 0 = 0 | 0 | 0 |
| 1 | 1 | 0 | 0 | 1 - 0 - 0 = 1 | 1 | 0 |
| 2 | 0 | 1 | 0 | 0 - 1 - 0 = -1 | 1 | 1 |
| 3 | 0 | 0 | 1 | 0 - 0 - 1 = -1 | 1 | 1 |

Read the result bits from highest position to lowest: `1110`. Final borrow = 1.

- **Unsigned:** 3 - 5 = -2 exactly; stored pattern means 14. Range is 0 to 15; unsigned range violation: yes.
- **Signed:** 3 - 5 = -2 exactly; stored pattern means -2. Range is -8 to 7; signed overflow: no.
- **Independent check:** -2 mod 16 = 14; -2 mod 16 = 14. Both mathematical interpretations predict the same stored bits. This does not mean both exact results fit.

### 9.6 Worked example — minimum signed value minus one

Width: 4 bits. Operands: `1000` - `0001`. Work from bit 0 on the right to bit 3 on the left. Initial borrow = 0.

| Bit i | A bit | B bit | Borrow in | Column calculation (decimal) | Result bit | Borrow out |
|---:|---:|---:|---:|---|---:|---:|
| 0 | 0 | 1 | 0 | 0 - 1 - 0 = -1 | 1 | 1 |
| 1 | 0 | 0 | 1 | 0 - 0 - 1 = -1 | 1 | 1 |
| 2 | 0 | 0 | 1 | 0 - 0 - 1 = -1 | 1 | 1 |
| 3 | 1 | 0 | 1 | 1 - 0 - 1 = 0 | 0 | 0 |

Read the result bits from highest position to lowest: `0111`. Final borrow = 0.

- **Unsigned:** 8 - 1 = 7 exactly; stored pattern means 7. Range is 0 to 15; unsigned range violation: no.
- **Signed:** -8 - 1 = -9 exactly; stored pattern means 7. Range is -8 to 7; signed overflow: yes.
- **Independent check:** 7 mod 16 = 7; -9 mod 16 = 7. Both mathematical interpretations predict the same stored bits. This does not mean both exact results fit.

### 9.7 Why final borrow detects unsigned subtraction range violation

Each unsigned operand lies in 0..M−1. The exact difference lies between −(M−1) and M−1. The column recurrence `a_i−b_i−d_i = r_i−2×d_(i+1)` preserves each column's contribution when the borrow is transferred. Multiplying each identity by its positional weight and summing cancels all internal borrows; because the initial borrow is zero, the result is:

`U(A) − U(B) = R − D × M`

Here D is the final borrow. If D=0, the difference is R, a valid unsigned number. If D=1, the difference is R−M, negative and outside the unsigned interval. Thus D=1 precisely when U(A) < U(B). Some books call this unsigned underflow; this is an integer range violation and is distinct from floating-point underflow.

## 10. Subtraction using two's-complement addition

### 10.1 Why the method works

Lesson 06 showed that inversion of n bits produces code `(M−1)−U(B)`. Add one and the result is `M−U(B)`. Its low n bits encode the modular negation of B. Therefore:

`U(A) + U(NOT B) + 1 = U(A) + M − U(B)` (unsigned exact code arithmetic)

Taking the remainder modulo M gives the same output code as `U(A)−U(B)`. The same reasoning applies to signed two's-complement operands because the values differ from their unsigned codes only by a multiple of M. No separate signed magnitude operation is necessary.

### 10.2 Worked example — direct borrow versus complement addition

For width 4, A=`1000`, B=`0011`.

```text
B                  0011
NOT B              1100
NOT B + 1          1101
A                  1000
                   1101  add modular negation of B
                  -----
                 1 0101
                   0101  retained pattern
```

Check by decimal codes: 8 + 12 + 1 = 21; 21=16+5; result `0101`. Direct subtraction gave 8−3=5 unsigned and −8−3=−11 signed (overflow). The complement method does not change that assessment.

### 10.3 Worked example — negative exact unsigned difference

For A=`0011`, B=`0101`, invert B to `1010`. Add A, inverted B and one: 3+10+1=14. The stored pattern `1110` is unsigned 14 and signed −2. Direct subtraction produces final borrow 1. Here the combined complement addition has final carry 0.

### 10.4 Distinguish the adder carry from the subtraction borrow

When computing `A + NOT B + 1` as a single n-bit addition with initial carry 1, the exact unsigned code total is M+U(A)−U(B). If U(A)≥U(B), this total is at least M, so carry-out is 1. If U(A)<U(B), the total is less than M, so carry-out is 0. Consequently:

`final subtraction borrow = 1 − final carry of A + NOT B + 1`

This is a mathematical relationship in the stated method. Some architectures expose a carry-style flag for no borrow; others use a borrow-style convention or different instruction behavior. Do not infer physical flags from this worksheet. Module 04 covers instruction-specific status flags.

**Important zero edge case:** if you first compute `NOT B + 1` and discard its carry, then separately add the truncated negation to A, the final *second addition* carry is not always the no-borrow indicator. When B=0, its modular negation is 0 but `NOT B + 1` already produced carry 1.

For width 4 and A=`0101`, B=`0000`:

- Single combined operation: 5+15+1=21, retained `0101`, carry 1, borrow 0.
- Truncated intermediate negation: `(15+1) mod 16=0`; 5+0=5 has carry 0 in the second addition, even though subtraction has borrow 0.

Both methods produce the same stored bits. To determine borrow, use direct comparison or the combined operation, not an arbitrary intermediate carry.

### 10.5 Minimum signed-value exception

In 4-bit signed two's complement, B=`1000` means −8. Its modular negation is also `1000`; the exact +8 is not representable at width 4. For A=`0000`, the mathematical signed subtraction 0−(−8)=8 overflows; the stored pattern `1000` means −8. For A=`1111` (−1), the exact result −1−(−8)=7 fits and stored pattern `0111` is correct. Thus inability to encode an intermediate signed negation does not alone prove the original subtraction overflows. Evaluate the original exact difference and its range; do not treat the wrapped negation as an exact signed operand.

## 11. Signed subtraction overflow

### 11.1 Range test and sign rule

Decode the two operands as signed and compute exact A−B. If outside the signed range, signed overflow occurred. Equivalently, for ordinary two-operand subtraction, overflow occurs exactly when the original operand sign bits differ and the stored sign bit differs from A's sign bit.

| Sign A | Sign B | Stored sign | Signed overflow? |
|---:|---:|---:|---|
| 0 | 0 | 0 or 1 | No |
| 1 | 1 | 0 or 1 | No |
| 0 | 1 | 0 | No |
| 0 | 1 | 1 | Yes |
| 1 | 0 | 1 | No |
| 1 | 0 | 0 | Yes |

Why? With H=2^(n−1), same-sign subtraction has exact difference between −(H−1) and H−1, which fits. A nonnegative A minus negative B has a positive exact difference; if it exceeds H−1, the stored sign bit becomes 1. A negative A minus nonnegative B has negative exact difference; if it falls below −H, the stored sign bit becomes 0. This derivation is about the original operands, not the sign bit of a separately truncated negation.

### 11.2 Four combinations of borrow and signed overflow

| ID | Width | Operand A | Operation | Operand B |
|---|---:|---|:---:|---|
| A | 4 | `0110` | - | `0010` |
| B | 4 | `1000` | - | `0011` |
| C | 4 | `0011` | - | `0101` |
| D | 4 | `0111` | - | `1111` |

**Comparison results:**

| ID | Unsigned exact | Signed exact | Stored pattern | Stored U / S | Final C or B | Unsigned violation | Signed overflow |
|---|---:|---:|---|---|---|---|---|
| A | 4 | 4 | `0100` | 4 / 4 | B=0 | no | no |
| B | 5 | -11 | `0101` | 5 / 5 | B=0 | no | yes |
| C | -2 | -2 | `1110` | 14 / -2 | B=1 | yes | no |
| D | -8 | 8 | `1000` | 8 / -8 | B=1 | yes | yes |

Notice that `1000−0011` has borrow 0 although signed subtraction overflows. `0011−0101` has borrow 1 even though signed subtraction is valid. No borrow does not guarantee a valid signed result; borrow does not prove signed overflow.

## 12. Larger-width examples and safe widening

### 12.1 Signed positive boundary at 8 bits

Width: 8 bits. Operands: `01111111` + `00000001`. Work from bit 0 on the right to bit 7 on the left. Initial carry = 0.

| Bit i | A bit | B bit | Carry in | Column calculation (decimal) | Result bit | Carry out |
|---:|---:|---:|---:|---|---:|---:|
| 0 | 1 | 1 | 0 | 1 + 1 + 0 = 2 | 0 | 1 |
| 1 | 1 | 0 | 1 | 1 + 0 + 1 = 2 | 0 | 1 |
| 2 | 1 | 0 | 1 | 1 + 0 + 1 = 2 | 0 | 1 |
| 3 | 1 | 0 | 1 | 1 + 0 + 1 = 2 | 0 | 1 |
| 4 | 1 | 0 | 1 | 1 + 0 + 1 = 2 | 0 | 1 |
| 5 | 1 | 0 | 1 | 1 + 0 + 1 = 2 | 0 | 1 |
| 6 | 1 | 0 | 1 | 1 + 0 + 1 = 2 | 0 | 1 |
| 7 | 0 | 0 | 1 | 0 + 0 + 1 = 1 | 1 | 0 |

Read the result bits from highest position to lowest: `10000000`. Final carry = 0.

- **Unsigned:** 127 + 1 = 128 exactly; stored pattern means 128. Range is 0 to 255; unsigned range violation: no.
- **Signed:** 127 + 1 = 128 exactly; stored pattern means -128. Range is -128 to 127; signed overflow: yes.
- **Independent check:** 128 mod 256 = 128; 128 mod 256 = 128. Both mathematical interpretations predict the same stored bits. This does not mean both exact results fit.

### 12.2 Unsigned zero minus one at 8 bits

Width: 8 bits. Operands: `00000000` - `00000001`. Work from bit 0 on the right to bit 7 on the left. Initial borrow = 0.

| Bit i | A bit | B bit | Borrow in | Column calculation (decimal) | Result bit | Borrow out |
|---:|---:|---:|---:|---|---:|---:|
| 0 | 0 | 1 | 0 | 0 - 1 - 0 = -1 | 1 | 1 |
| 1 | 0 | 0 | 1 | 0 - 0 - 1 = -1 | 1 | 1 |
| 2 | 0 | 0 | 1 | 0 - 0 - 1 = -1 | 1 | 1 |
| 3 | 0 | 0 | 1 | 0 - 0 - 1 = -1 | 1 | 1 |
| 4 | 0 | 0 | 1 | 0 - 0 - 1 = -1 | 1 | 1 |
| 5 | 0 | 0 | 1 | 0 - 0 - 1 = -1 | 1 | 1 |
| 6 | 0 | 0 | 1 | 0 - 0 - 1 = -1 | 1 | 1 |
| 7 | 0 | 0 | 1 | 0 - 0 - 1 = -1 | 1 | 1 |

Read the result bits from highest position to lowest: `11111111`. Final borrow = 1.

- **Unsigned:** 0 - 1 = -1 exactly; stored pattern means 255. Range is 0 to 255; unsigned range violation: yes.
- **Signed:** 0 - 1 = -1 exactly; stored pattern means -1. Range is -128 to 127; signed overflow: no.
- **Independent check:** -1 mod 256 = 255; -1 mod 256 = 255. Both mathematical interpretations predict the same stored bits. This does not mean both exact results fit.

### 12.3 Widen before arithmetic, not after a lost result

For unsigned 4-bit values 15 and 1, the exact sum is 16. Zero-extend the operands first to 5 bits (`01111` and `00001`). Their sum is `10000`=16. Zero-extending the already truncated four-bit result `0000` yields `00000`, which does not recover 16.

For signed 4-bit values 7 and 1, sign-extend first to 5 bits (`00111`, `00001`). Their sum `01000` means +8. Sign-extending the already truncated four-bit pattern `1000` yields `11000`, which means −8, not +8.

For signed subtraction −8−3, sign-extend `1000` to `11000` and `0011` to `00011`. The 5-bit result is `10101`, which decodes to 21−32=−11. This is representable within −16..15.

One additional bit suffices to hold the exact addition or subtraction of two n-bit signed values, and exact unsigned addition of two n-bit unsigned values. An unsigned representation cannot encode a negative exact subtraction result at any width; a signed wider representation or a different specified policy is needed. These are mathematical sizing rules, not a claim that a specific language automatically promotes operands.

### 12.4 Explicit handling policies

| Policy | Example for unsigned8 exact result 260 | Engineering implication |
|---|---|---|
| Reject/report | No valid unsigned8 encoding; signal range failure | Avoids accepting invalid data; caller must handle failure |
| Widen | Encode 260 in at least 9 unsigned bits | Preserves value; changes storage or interface contract |
| Modular wrap | Retain 4 (`00000100`) | Useful only when specified, such as a modular counter |
| Saturate | Store 255, the upper bound | Loses magnitude information but avoids crossing the opposite endpoint |

For signed8 exact +130, the corresponding modular value is code 130 (`10000010`), which means −126. Saturation would instead store +127. Neither policy preserves +130. Choose policy based on requirements; never silently substitute a wrapped or clamped output for the exact result. Rejection is the appropriate default when an exact value must fit and no policy authorizes loss.

## 13. A repeatable engineering verification workflow

For every case, use the following order. This is the same calculation-trace discipline required in `learning-notes.md` and later decoding exercises.

```text
Declare width, inputs, interpretation and policy
                  |
                  v
Validate input patterns / encode mathematical inputs safely
                  |
                  v
Trace columns (carry or borrow from position 0)
                  |
                  v
Record stored n-bit pattern and final carry or borrow
                  |
                  v
Independently decode operands and calculate exact values
                  |
                  v
Check unsigned range AND signed range; compare sign rule
                  |
                  v
Compare remainder with stored code; record discrepancies
                  |
                  v
Choose action under contract; record evidence and retest
```

Use this worksheet for addition and subtraction. Duplicate the table rows to match your width.

| Bit i | A bit | B bit | Carry/borrow in | Column calculation | Result bit | Carry/borrow out |
|---:|---:|---:|---:|---|---:|---:|
| 0 | — | — | 0 | — | — | — |
| 1 | — | — | — | — | — | — |
| ... | — | — | — | — | — | — |
| n−1 | — | — | — | — | — | — |

| Evidence item | Your result |
|---|---|
| Width, operation and operand patterns | — |
| Unsigned operands and exact result | — |
| Signed operands and exact result | — |
| Stored pattern and decoded U/S values | — |
| Final addition carry or subtraction borrow | — |
| Unsigned range violation | — |
| Signed overflow from range test | — |
| Signed overflow from sign test | — |
| Remainder check and second method | — |
| Discrepancy, correction and fresh retest | — |
| Evidence class and location | — |

A useful invariant is a relationship that must hold for all cases in the stated model. Here stored code must equal both exact unsigned and signed results modulo M. For addition, unsigned exact result equals `R+C×M`; for subtraction it equals `R−D×M`. If one check fails, re-examine the inputs and intermediate steps instead of adjusting the answer just to match the key.

## 14. Engineering applications and trade-offs

### 14.1 Computer architecture and CPU organization

An arithmetic logic unit (ALU) is a component that performs operations such as arithmetic and logical comparisons. An n-bit adder can produce a common low-bit pattern for unsigned and signed two's-complement addition. The interpretation and overflow checks differ. Complement addition can share arithmetic hardware for subtraction. Carry propagation is an important design consideration, but actual gate implementation and timing are reserved for digital logic and CPU organization modules.

### 14.2 Software, data and infrastructure engineering

| Discipline | Example of the concept | Boundary of this lesson |
|---|---|---|
| Software Engineering | Validate numerical arguments, lengths and counts before encoding into bounded fields. | Language-specific behavior is not assumed. |
| Data Engineering | Check sums of bounded counters before writing into a narrower schema field. | Database-specific types and cast rules are later topics. |
| Backend Engineering | Validate payload lengths and offsets; an out-of-range calculation must not silently authorize invalid data. | Protocol parsing and security controls taught later. |
| DevOps / SRE | Interpret counter rollover only when metric width and reset/wrap semantics are known. | Real telemetry requires actual documented observations. |
| ML / Deep Learning | Integer tensor computations may need wider accumulators; narrow input width does not imply narrow accumulation is safe. | Numeric libraries and quantization are later topics. |
| AI Infrastructure | Compute memory sizes and counters using adequate range; validate accumulation or representation constraints. | Hardware-specific formats, kernels and performance tests are deferred. |

A synthetic example: an unsigned8 counter reads 250 and increases by 10. Exact count is 260. A declared modular counter produces 4. If the interface explicitly promises a modular 8-bit counter, that is the expected raw code under the stated policy; if the interface promises the true total, 4 is not a valid representation of 260. A reset can also produce a smaller reading, so two readings alone may not distinguish rollover from reset in an actual system.

A second synthetic example: a signed8 reading of −120 is decreased by 15. Exact result −135 is below −128. Its low eight bits encode 121 (`01111001`). A positive stored reading must not be treated as the exact signed difference. A 9-bit signed representation would preserve −135. Whether the system rejects, widens, saturates or wraps must come from its contract.

**Trade-offs:** narrower widths may reduce raw storage and interface size but limit representable values. Wider arithmetic costs additional bits and may require changed interfaces; it is not always slower or faster in practice. Modular operations are useful for specified wrap semantics, but may hide invalid exact values when used unintentionally. Overflow detection and error handling add logic or software work and are essential when exactness matters. Do not infer actual performance from bit width alone.

## 15. Guided paper-based practical work

**Environment:** paper, pencil, ordinary calculator (optional for independent decimal checks), and a local text editor or notebook. No programming, shell commands, elevated access, network capture, paid services or production data are required. Do not modify device settings. All inputs below are supplied synthetic examples. Mark any tool output as observed only if you actually ran that tool. Manual calculations from supplied data are derived evidence.

### Activity A — make a carry/borrow trace

Use width 4 and calculate the five cases below by hand. Draw the bit columns and write the complete trace table for each. Write the exact unsigned and signed results before interpreting the retained pattern. For each subtraction, verify with combined complement addition as well. Compare to the key only after preserving your first attempt.

| ID | Width | Operand A | Operation | Operand B |
|---|---:|---|:---:|---|
| G1 | 4 | `0101` | + | `0011` |
| G2 | 4 | `1100` | + | `0100` |
| G3 | 4 | `1000` | + | `1000` |
| G4 | 4 | `0110` | - | `0010` |
| G5 | 4 | `0111` | - | `1111` |

#### Expected synthetic answers — not learner observations

| ID | Unsigned exact | Signed exact | Stored pattern | Stored U / S | Final C or B | Unsigned violation | Signed overflow |
|---|---:|---:|---|---|---|---|---|
| G1 | 8 | 8 | `1000` | 8 / -8 | C=0 | no | yes |
| G2 | 16 | 0 | `0000` | 0 / 0 | C=1 | yes | no |
| G3 | 16 | -16 | `0000` | 0 / 0 | C=1 | yes | yes |
| G4 | 4 | 4 | `0100` | 4 / 4 | B=0 | no | no |
| G5 | -8 | 8 | `1000` | 8 / -8 | B=1 | yes | yes |

### Activity B — boundary map

Construct your own four-bit map. Locate `0000`, `0111`, `1000` and `1111`. Label them as unsigned and signed. Then select a case whose carry differs from signed overflow, and a subtraction whose borrow differs from signed overflow. Explain each in writing without relying on the answer key.

Expected map: `0000`=0/0; `0111`=7/7; `1000`=8/−8; `1111`=15/−1 (unsigned/signed). Many choices of contrasting cases are valid. Your selected cases are not pre-assessed.

### Activity C — change the width before computing

Compute unsigned 14+3 at 4 bits and again at 5 bits after zero extension. Compute signed −7−3 at 4 bits and again at 5 bits after sign extension. Compare exact and stored results.

Expected: unsigned 17 is out of range at 4 bits (`0001`, carry 1) and fits at 5 bits (`10001`, carry 0). Signed −10 is outside signed4 (`0110`, signed overflow) and fits signed5 (`10110`, no signed overflow). Widening the inputs preserves their intended values; widening the already wrapped outputs does not undo information loss.

**Deliverable:** enter the contract, original trace, exact and stored results, independent check, one misconception, and any correction into `learning-notes.md`. Retain first attempts. If a calculator displays an unexpected result, inspect the selected width, signedness and base; if these settings are unknown, use manual decimal arithmetic instead. An unanswered or conflicting result remains pending rather than fabricated.

## 16. Common mistakes and troubleshooting

| Mistake | Why it fails | Correction |
|---|---|---|
| Reading `10` as decimal ten during binary addition | The notation uses base two | Read `10` binary as two |
| Starting at the left | Carry or borrow depends on lower positions | Start at position 0 on the right |
| Forgetting incoming carry | Loses a contribution of the current weight | Record carry-in on every row |
| Forgetting incoming borrow | Counts a borrowed unit twice | Subtract the incoming borrow before deciding the next one |
| Treating a −2 column difference as output 1 | Borrow adds 2, giving 0 | Recalculate t+2 |
| Dropping a leading zero from the stored result | Obscures the declared width | Write exactly n result bits |
| Counting any internal carry as unsigned overflow | Only the carry out of the highest position matters for addition | Record final carry separately |
| Using carry as signed overflow | The signed range has different endpoints | Compute exact signed result and sign rule |
| Using borrow as signed overflow | Borrow compares unsigned operands | Compute exact signed difference |
| Treating negative exact unsigned result as valid wrapped unsigned value | Pattern is not the same as the original exact value | State range violation and chosen policy |
| Using the second carry after truncated complement negation as no-borrow indicator | The first negation can discard carry, especially for B=0 | Use the combined addition or direct borrow |
| Negating the signed minimum as an exact same-width value | Its positive counterpart is outside the range | Use modulo reasoning for patterns; check the original operation |
| Applying the addition sign rule unchanged to subtraction | Subtraction overflows for differing original signs, not matching signs | Use subtraction sign rule or range test |
| Widening after truncation | Information may already be lost | Extend inputs before the operation |
| Assuming every runtime wraps | Implementation policy varies | Consult the actual contract; report unknown if unavailable |

## 17. Independent practice — attempt before the key

For each arithmetic case below, declare the width, trace every column, compute exact unsigned and signed results, write the retained pattern and both interpretations, determine carry or borrow and both range violations. For subtractions use complement addition as a second method; for additions check the exact remainder. Use the sign rules as a separate consistency check. Do not copy the worked traces.

| ID | Width | Operand A | Operation | Operand B |
|---|---:|---|:---:|---|
| P01 | 4 | `0010` | + | `0101` |
| P02 | 4 | `1001` | + | `0111` |
| P03 | 4 | `1001` | + | `1001` |
| P04 | 4 | `1111` | + | `1111` |
| P05 | 4 | `0000` | + | `0000` |
| P06 | 5 | `01111` | + | `00011` |
| P07 | 5 | `10000` | + | `10001` |
| P08 | 8 | `11111010` | + | `00001100` |
| P09 | 8 | `01100100` | + | `00110010` |
| P10 | 4 | `1010` | - | `0001` |
| P11 | 4 | `0001` | - | `0110` |
| P12 | 4 | `0110` | - | `1110` |
| P13 | 4 | `1100` | - | `1100` |
| P14 | 5 | `10000` | - | `00010` |
| P15 | 5 | `00010` | - | `10001` |
| P16 | 8 | `10000000` | - | `00001010` |
| P17 | 8 | `00000001` | - | `11111111` |
| P18 | 8 | `01010101` | - | `00000000` |

Additional reasoning questions:

- P19. Explain why opposite-sign addition cannot overflow and why same-sign subtraction cannot overflow in the stated model.
- P20. For width 8, explain how subtracting zero with a separately truncated negation can produce the correct pattern but a misleading second-addition carry. Use A=37.
- P21. An unsigned8 exact sum is 270. Compare rejecting, widening, modular retention and saturation. Which retains the exact value?
- P22. Is one extra unsigned bit sufficient to represent any negative result of unsigned subtraction? Explain why or why not.

### Expected answer key — open after independent work

The table summarizes results, but a correct summary alone is not sufficient evidence: you must show your own intermediate calculations.

| ID | Unsigned exact | Signed exact | Stored pattern | Stored U / S | Final C or B | Unsigned violation | Signed overflow |
|---|---:|---:|---|---|---|---|---|
| P01 | 7 | 7 | `0111` | 7 / 7 | C=0 | no | no |
| P02 | 16 | 0 | `0000` | 0 / 0 | C=1 | yes | no |
| P03 | 18 | -14 | `0010` | 2 / 2 | C=1 | yes | yes |
| P04 | 30 | -2 | `1110` | 14 / -2 | C=1 | yes | no |
| P05 | 0 | 0 | `0000` | 0 / 0 | C=0 | no | no |
| P06 | 18 | 18 | `10010` | 18 / -14 | C=0 | no | yes |
| P07 | 33 | -31 | `00001` | 1 / 1 | C=1 | yes | yes |
| P08 | 262 | 6 | `00000110` | 6 / 6 | C=1 | yes | no |
| P09 | 150 | 150 | `10010110` | 150 / -106 | C=0 | no | yes |
| P10 | 9 | -7 | `1001` | 9 / -7 | B=0 | no | no |
| P11 | -5 | -5 | `1011` | 11 / -5 | B=1 | yes | no |
| P12 | -8 | 8 | `1000` | 8 / -8 | B=1 | yes | yes |
| P13 | 0 | 0 | `0000` | 0 / 0 | B=0 | no | no |
| P14 | 14 | -18 | `01110` | 14 / 14 | B=0 | no | yes |
| P15 | -15 | 17 | `10001` | 17 / -15 | B=1 | yes | yes |
| P16 | 118 | -138 | `01110110` | 118 / 118 | B=0 | no | yes |
| P17 | -254 | 2 | `00000010` | 2 / 2 | B=1 | yes | no |
| P18 | 85 | 85 | `01010101` | 85 / 85 | B=0 | no | no |

- P19: For signed interval −H..H−1, opposite-sign addition cannot go below −H or above H−1; same-sign subtraction lies within −(H−1)..H−1. Review Sections 8 and 11 for the derivations.
- P20: combined complement addition is 37+255+1=293; retained code 37, carry 1, borrow 0. If negation is truncated first, `(255+1) mod 256=0`; second addition 37+0=37 has carry 0. Its carry does not diagnose the borrow. Code 37 is `00100101`.
- P21: 270 cannot fit unsigned8. Reject: no encoded value. Widen: `100001110` (9 bits) represents exactly 270. Modulo: 270−256=14 (`00001110`). Saturate: 255 (`11111111`). Widening preserves the exact value.
- P22: No. Every unsigned integer representation in this model has minimum 0 regardless of width. A negative exact difference requires a signed representation or an explicit alternative policy; merely adding unsigned bits cannot encode a negative value.

## 18. Fresh mastery assessment and remediation

Attempt eight cases independently, without opening their keys or using a programmer calculator. The cases differ from the guided examples and independent practice operand pairs. Use the paper trace and an independent decimal check. For each case, explain the signed and unsigned conclusions in your own words.

| ID | Width | Operand A | Operation | Operand B |
|---|---:|---|:---:|---|
| M1 | 4 | `0110` | + | `0011` |
| M2 | 4 | `1101` | + | `0101` |
| M3 | 5 | `10010` | + | `10100` |
| M4 | 8 | `00110000` | + | `00010011` |
| M5 | 4 | `1001` | - | `0100` |
| M6 | 4 | `0010` | - | `0111` |
| M7 | 5 | `01110` | - | `11101` |
| M8 | 8 | `01011010` | - | `00011110` |

### Assessment requirements

For each of the eight cases provide:

1. Correct width, input bit patterns, declared model and operation.
2. Complete column-by-column trace with initial carry/borrow zero and final carry/borrow.
3. Exact unsigned and signed operands/results, retained n-bit pattern and both decoded values.
4. Correct unsigned range-violation decision, signed range-violation decision, and sign-rule reasoning.
5. Independent decimal remainder check; for subtraction, also a combined complement-addition check.

A case is correct only when every required component is correct. The target is **8/8 correct after remediation**, with every carry, borrow, unsigned range and signed overflow distinction demonstrated independently. Do not average away a missed boundary or interpretation error.

### Expected mastery key — read only after preserving your first attempt

| ID | Unsigned exact | Signed exact | Stored pattern | Stored U / S | Final C or B | Unsigned violation | Signed overflow |
|---|---:|---:|---|---|---|---|---|
| M1 | 9 | 9 | `1001` | 9 / -7 | C=0 | no | yes |
| M2 | 18 | 2 | `0010` | 2 / 2 | C=1 | yes | no |
| M3 | 38 | -26 | `00110` | 6 / 6 | C=1 | yes | yes |
| M4 | 67 | 67 | `01000011` | 67 / 67 | C=0 | no | no |
| M5 | 5 | -11 | `0101` | 5 / 5 | B=0 | no | yes |
| M6 | -5 | -5 | `1011` | 11 / -5 | B=1 | yes | no |
| M7 | -15 | 17 | `10001` | 17 / -15 | B=1 | yes | yes |
| M8 | 60 | 60 | `00111100` | 60 / 60 | B=0 | no | no |

### Mastery record

Use the inherited 0/1/2 scale: 0 = absent/incorrect or unable to explain; 1 = correct only with guidance or incomplete explanation; 2 = independently correct, explained and verified with reproducible evidence. Do not assign a 2 just because the answer matches. Use separate evidence in your notes for each requirement.

| Criterion | Required demonstration | Score | Evidence |
|---|---|---|---|
| A | Explain column addition, internal carry and final carry | Not assessed | — |
| B | Explain column subtraction and incoming/final borrow | Not assessed | — |
| C | Distinguish exact value, stored pattern and explicit policy | Not assessed | — |
| D | Correct unsigned and signed range and sign reasoning | Not assessed | — |
| E | Complement subtraction, zero and minimum-value cases | Not assessed | — |
| F | Eight fresh cases, complete independent traces/checks | Not assessed | — |
| G | Document evidence, uncertainty and corrections | Not assessed | — |

**Completion:** all eight fresh cases correct after any retest, all required mastery components independently demonstrated, and safety and evidence integrity maintained. This is lesson-level completion, not a substitute for the module's practical or project gates.

### Remediation

Retain the original attempt. Classify an error by width, bit alignment, carry/borrow propagation, signed interpretation, range, sign rule, modulo, or evidence. Review the relevant section, explain the correct rule without looking, then create a different pair of valid bit patterns at the same or another declared width. Solve independently and cross-check with the exact decimal calculation. If the issue was signed overflow, deliberately include both a fitting and an out-of-range signed example; if it was borrow or carry, include a case where it differs from signed overflow. For any error on the eight-case gate, complete an equivalent fresh replacement case, not merely a corrected copy of the original. Record the result and keep unresolved criteria pending. Safety or evidence-integrity failures require remediation and a fresh attempt, not a higher numerical score.

## 19. Summary and next-lesson handoff

- Binary addition carries at two. At each column write the remainder and propagate the quotient.
- Binary subtraction borrows two lower-weight units from the next higher position and records the obligation in the next column.
- With n-bit modular retention, the stored code is the exact result modulo 2^n. Exact arithmetic and stored representation are different concepts.
- For ordinary unsigned addition, the final carry identifies overflow. For ordinary unsigned subtraction, the final borrow identifies a negative exact difference.
- For signed two's-complement addition, equal operand signs and opposite result sign indicate overflow. For subtraction, different original operand signs and a result sign different from A indicate overflow. An independent signed range check confirms both.
- Complement addition produces the same subtraction pattern. The combined adder carry is the inverse of borrow in the stated model; avoid the truncated-intermediate zero exception.
- Widen inputs before the operation if exact range requires it; actual software behavior follows its contract.

You now have the integer arithmetic reasoning needed for `08-fixed-point-and-floating-point-representation.md`. That lesson introduces binary fractions, scaled integers and floating-point representation; the detailed IEEE 754 formats belong to lesson 09. Do not advance until the lesson mastery gate is independently demonstrated and recorded. Keep this file unchanged as the reviewed reference unless an explicit revision is requested.
