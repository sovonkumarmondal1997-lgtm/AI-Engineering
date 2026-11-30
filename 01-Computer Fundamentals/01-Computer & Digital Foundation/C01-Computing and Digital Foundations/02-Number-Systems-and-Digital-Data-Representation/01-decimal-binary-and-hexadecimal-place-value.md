# 01 — Decimal, Binary and Hexadecimal Place Value

**Version:** 1.0 | **Level:** Complete beginner | **Depth:** M — core mastery; fractional place values introduced only

| Curriculum level | Original directory |
|---|---|
| Discipline | `01-Computer Fundamentals/` |
| Stage | `01-Computer & Digital Foundation/` |
| Category | `C01-Computing and Digital Foundations/` |
| Module | `02-Number-Systems-and-Digital-Data-Representation/` |
| File | `01-decimal-binary-and-hexadecimal-place-value.md` |

**Before this lesson:** Read the module `README.md`, set up your record in `learning-notes.md`, and satisfy the applicable readiness requirements from `00-Stage-0-Overview/` and `01-Computer-Systems-and-Digital-Literacy/`.

**Next lesson:** `02-decimal-binary-and-hexadecimal-conversions.md`.

**Tools:** Paper, pencil and an ordinary calculator for verification only. No programming, installation, administrator privileges or internet access is required for the calculations. All numbers below are illustrative mathematical inputs, not observations from your computer.

## 1. Introduction: one quantity, several representations

Imagine counting eleven objects. You can write their number as `11`, but this is not the only way to express the quantity. In binary notation you write `1011`; in hexadecimal notation you write `B`. The number of objects remains eleven.

A **number** is a mathematical value. A **numeral** is a written representation of a number using an agreed system of symbols. A **digit** is a single symbol in that system. A **number system** specifies the digits and rules for interpreting a numeral.

```text
                       Eleven objects
                              |
                  Same mathematical value
                   /          |          \
          Decimal           Binary       Hexadecimal
            11               1011             B
          base 10           base 2          base 16
```

This is a conceptual representation diagram, not a physical circuit, memory layout or a measurement of hardware.

The important distinction is that changing the notation does not change the quantity. Conversely, identical written digits can mean different quantities when their interpretation rule changes. For example, `10` means ten in decimal, two in binary and sixteen in hexadecimal.

Digital computers represent information using discrete states. Binary notation is useful for reasoning about two-state digital encodings. Hexadecimal is useful for reading long sequences of binary digits compactly; decimal is useful for communicating familiar quantities. The underlying physical signals, digital logic and circuits are studied later. Do not assume that every sequence of binary digits is an unsigned number: it could encode text, an instruction or another kind of information. This lesson treats numerals as ordinary nonnegative positional values unless stated otherwise.

## 2. Learning objectives and depth boundaries

By completing this lesson independently, you should be able to:

- Define number, numeral, digit, radix, position, positional weight and digit contribution in your own words.
- State the valid digit sets for decimal, binary and hexadecimal, including the values of A through F.
- Construct powers of 2 from exponent 0 through 8 and powers of 16 from exponent 0 through 3.
- Label integer positions from right to left starting at zero.
- Explain and apply the general positional-value formula to nonnegative integer numerals.
- Evaluate decimal, binary and hexadecimal numerals manually, including internal and leading zeros.
- Reject invalid digits before calculating and explain why a missing base can make a numeral ambiguous.
- Explain why a digit moved one integer position left contributes the radix times its original weight.
- Recognize negative powers as fractional positional weights at introductory depth.
- Verify a result independently, record a misconception or boundary case and connect the topic to an engineering use.

**M — master now:** digit validity, radix, powers, positional weights, integer interpretation, zero handling, manual calculations and independent checks.

**I — introduction:** fractional places to the right of the radix point; the relation of binary notation to digital states; hexadecimal compactness.

**D — defer:** full conversion algorithms (lesson 02), bit/byte/word widths (03), integer range and signedness (05–06), binary carry/overflow (07), fractional conversion and fixed/floating point (08–09), physical logic gates (module 03) and programming-language numeric rules (later stages).

## 3. Prerequisites and readiness check

You need addition, multiplication, nonnegative integer powers, the meaning of zero and basic division/fractions for the introductory fractional section. Use the preceding modules' actual completion evidence. If unavailable, mark it pending rather than assuming it has been satisfied.

Attempt these prerequisite questions before revealing the answers. Use paper; do not use a calculator for the initial attempt.

| ID | Question |
|---|---|
| R1 | Calculate `7 + 8 + 4`. |
| R2 | Calculate `3 × 10` and `0 × 100`. |
| R3 | Calculate `2 × 2 × 2 × 2`. |
| R4 | What is `10^2`? |
| R5 | What is `2^0`? If unsure, read Section 4 and retest. |
| R6 | Express `1/2` and `1/8` as decimals. |
| R7 | In `304`, which digit is in the tens position? |

<details>
<summary>Prerequisite answers — open after attempting</summary>

| ID | Expected answer |
|---|---|
| R1 | 19 |
| R2 | 30 and 0 |
| R3 | 16 |
| R4 | 100 |
| R5 | 1 |
| R6 | 0.5 and 0.125 |
| R7 | 0 |

</details>

If you miss a question, review the relevant arithmetic rule and repeat with fresh numbers. These questions supplement the module entry diagnostic; they do not replace it or establish prior-module mastery.

## 4. Mathematical foundation: powers and positions

### 4.1 What is a power?

Repeated multiplication of a base by itself is expressed using an exponent. For example:

```text
2^3 = 2 × 2 × 2 = 8
10^2 = 10 × 10 = 100
16^2 = 16 × 16 = 256
```

In `2^3`, 2 is the base and 3 is the exponent. The exponent counts factors of the base when it is a positive integer. The symbol `^` means exponentiation in this lesson; it is not a claim about any particular programming language's operators. The symbol `×` means multiplication.

For a positive radix `r` greater than one, `r^0 = 1`. To see why, step down a power by dividing by the radix:

```text
2^3 = 8
2^2 = 8 / 2 = 4
2^1 = 4 / 2 = 2
2^0 = 2 / 2 = 1
```

This is why the rightmost integer position has weight 1 in all three systems. It is not weight zero and not the radix itself.

### 4.2 Essential powers table

Construct the following table by starting at 1 and multiplying by the radix for each successive exponent. Blank entries are intentionally outside the required practice range, not zero values.

| Exponent `i` | `2^i` | `10^i` | `16^i` |
|---:|---:|---:|---:|
| 0 | 1 | 1 | 1 |
| 1 | 2 | 10 | 16 |
| 2 | 4 | 100 | 256 |
| 3 | 8 | 1000 | 4096 |
| 4 | 16 | — | — |
| 5 | 32 | — | — |
| 6 | 64 | — | — |
| 7 | 128 | — | — |
| 8 | 256 | — | — |

Practice constructing the required columns without looking. Notice that `2^4 = 16` and `2^8 = 256 = 16^2`. This relationship explains why hex is convenient for binary data; the detailed grouping method belongs to lesson 02.

### 4.3 Position, weight and contribution

Take the familiar decimal numeral `304`.

```text
Written digits:           3       0       4
Position i:               2       1       0
Weight:                 100      10       1
Digit × weight:       3×100    0×10     4×1
Contribution:           300       0       4
```

Its value is `300 + 0 + 4 = 304`.

The **position** is the index of a digit; the **weight** is the power of the radix belonging to that position; the **contribution** is the digit's numeric value multiplied by that weight. The zero in the middle preserves the positions even though its own contribution is zero. Removing it would produce `34`, a different value.

## 5. Radix and valid digit sets

The **radix**, also called the base of a positional number system, specifies how many distinct digit values are available and how the positional weights grow. In an ordinary integer radix `r`, the allowed digit values run from zero through `r − 1`. The radix itself is not an allowed single digit.

| System | Radix | Allowed digit symbols | Largest single-digit value (decimal) |
|---|---:|---|---:|
| Decimal | 10 | `0 1 2 3 4 5 6 7 8 9` | 9 |
| Binary | 2 | `0 1` | 1 |
| Hexadecimal (hex) | 16 | `0 1 2 3 4 5 6 7 8 9 A B C D E F` | 15 |

For hex, ordinary decimal symbols cover values zero through nine; six additional single-digit symbols are necessary. Uppercase is used here for consistency. Lowercase `a` through `f` denote the same digit values when recognized as hexadecimal.

| Hex digit | Decimal value | Hex digit | Decimal value |
|---|---:|---|---:|
| `0` | 0 | `8` | 8 |
| `1` | 1 | `9` | 9 |
| `2` | 2 | `A` | 10 |
| `3` | 3 | `B` | 11 |
| `4` | 4 | `C` | 12 |
| `5` | 5 | `D` | 13 |
| `6` | 6 | `E` | 14 |
| `7` | 7 | `F` | 15 |

### 5.1 Why the radix determines the next position

When a single digit reaches its largest allowed value, the next integer requires a new position. Consider counting around the first such boundary:

| Quantity (decimal) | Decimal numeral | Binary numeral | Hexadecimal numeral |
|---:|---|---|---|
| 0 | `0` | `0` | `0` |
| 1 | `1` | `1` | `1` |
| 2 | `2` | `10` | `2` |
| 3 | `3` | `11` | `3` |
| 4 | `4` | `100` | `4` |
| 9 | `9` | `1001` | `9` |
| 10 | `10` | `1010` | `A` |
| 15 | `15` | `1111` | `F` |
| 16 | `16` | `10000` | `10` |

`10` in any of these bases means one group of the radix plus zero ones. Thus `(10)_2 = 2`, `(10)_10 = 10`, and `(10)_16 = 16`. The table illustrates representations; it does not yet teach general decimal-to-binary or decimal-to-hex conversion procedures.

### 5.2 Declaring the base

| Notation | Interpretation |
|---|---|
| `(1011)_2` or `1011₂` | Binary numeral |
| `(11)_10` or `11₁₀` | Decimal numeral |
| `(B)_16` or `B₁₆` | Hexadecimal numeral |
| `0b1011` | Common written binary prefix convention |
| `0xB` | Common written hexadecimal prefix convention |

A subscript states the base; a prefix is a notation convention, not a digit of the represented number. Prefix support varies across tools and languages. In this file, plain numbers in calculations are decimal unless otherwise indicated. For a real log or undocumented data field, do not assume the base from its appearance: find the format's contract or mark it unknown.

### 5.3 Validate digits before interpreting

| Input | Declared base | Valid? | Reason |
|---|---:|---|---|
| `102` | 2 | No | Digit `2` is not allowed. |
| `102` | 10 | Yes | All three digits are valid. |
| `102` | 16 | Yes | All three digits are valid. |
| `1G` | 16 | No | G is not a hex digit. |
| `2F` | 16 | Yes | F represents 15. |
| `2F` | 10 | No | F is not a decimal digit. |
| `0101` | 2 | Yes | Leading zero is allowed mathematically. |

A missing digit sequence is not a valid numeral. Do not silently discard an invalid digit, replace it with zero, or choose a different base to make the input valid. Ask for the format when interpreting a real system's data.

## 6. The general positional-value rule

### 6.1 How the mechanism works

For a nonnegative integer numeral in base `r`, label the rightmost digit with position 0, the next with position 1, and continue to the left. The weight of position `i` is `r^i`. Multiply each digit by its corresponding weight and add all contributions.

If the numeral has `n` digits:

```text
Digit:         d_(n−1)    ...    d_2     d_1     d_0
Position:        n−1      ...     2       1       0
Weight:        r^(n−1)    ...    r^2     r^1     r^0
```

The value is:

```text
V = d_(n−1) × r^(n−1) + ... + d_2 × r^2 + d_1 × r^1 + d_0 × r^0
```

Or, compactly, `V = Σ(d_i × r^i)` for `i = 0, 1, ..., n−1`.

| Symbol | Meaning |
|---|---|
| `V` | Numerical value of the entire numeral |
| `r` | Radix, an integer greater than 1 |
| `n` | Number of digits in this numeral (not necessarily bit width) |
| `i` | Position index, counted from the right for integer digits |
| `d_i` | Numeric value of the digit at position `i`, from 0 to `r−1` |
| `Σ` | Sum of the listed terms; read as “add each contribution” |
| `r^i` | Positional weight |

You do not need calculus or advanced algebra to use this formula. It is simply the same multiplication and addition used in `304 = 3×100 + 0×10 + 4×1`.

### 6.2 Compare positions across the three bases

| Position `i` | 3 | 2 | 1 | 0 |
|---|---:|---:|---:|---:|
| Decimal weight | 1000 | 100 | 10 | 1 |
| Binary weight | 8 | 4 | 2 | 1 |
| Hexadecimal weight | 4096 | 256 | 16 | 1 |
| Example binary digit | 1 | 0 | 1 | 1 |

As you move one position left, the weight becomes `r` times larger. A digit `d` at position `i` contributes `d × r^i`. At position `i+1` it contributes `d × r^(i+1) = (d × r^i) × r`. This identity describes mathematical positions, not a hardware shifting operation.

Appending a zero to the right of an integer numeral moves every existing digit one position left and multiplies its value by the radix. For example:

```text
(3)_10   = 3;  (30)_10  = 30 = 3 × 10
(11)_2   = 3;  (110)_2  = 6  = 3 × 2
(A)_16   = 10; (A0)_16  = 160 = 10 × 16
```

Prepending a zero on the left leaves existing integer positions unchanged. `(0101)_2` and `(101)_2` both equal 5, but their written lengths differ. A format may require a specified width, so keep leading zeros when recording a raw pattern.

## 7. Worked examples: decimal place value

### Example 1 — `(304)_10`

1. The radix is 10. The digits 3, 0 and 4 are all valid.
2. Label the positions 2, 1 and 0.
3. Compute the weights `10^2 = 100`, `10^1 = 10`, `10^0 = 1`.
4. Compute each contribution: `3×100 = 300`, `0×10 = 0`, `4×1 = 4`.
5. Add them: `300 + 0 + 4 = 304`.
6. Verify by adding in another order: `4 + 0 + 300 = 304`.

### Example 2 — `(5072)_10`

| Digit | Position | Weight | Contribution |
|---:|---:|---:|---:|
| 5 | 3 | 1000 | 5000 |
| 0 | 2 | 100 | 0 |
| 7 | 1 | 10 | 70 |
| 2 | 0 | 1 | 2 |

`5000 + 0 + 70 + 2 = 5072`. The internal zero keeps the 5 in the thousands position. It cannot be dropped.

## 8. Worked examples: binary place value

Binary uses only the digits 0 and 1. A binary digit is also called a **bit**. When interpreted as an ordinary nonnegative numeral, a 1 includes its corresponding power of two in the sum, and a 0 contributes nothing. Detailed bit width is studied in lesson 03.

### Example 3 — `(1011)_2`

```text
Digit:             1       0       1       1
Position i:        3       2       1       0
Power:           2^3     2^2     2^1     2^0
Weight:            8       4       2       1
Contribution:      8       0       2       1
```

Step by step:

```text
(1011)_2 = 1×2^3 + 0×2^2 + 1×2^1 + 1×2^0
         = 1×8 + 0×4 + 1×2 + 1×1
         = 8 + 0 + 2 + 1
         = 11
```

Independent recomputation from the right: `1 + 2 + 0 + 8 = 11`. Therefore `1011₂ = 11₁₀`.

### Example 4 — `(0101)_2`

```text
(0101)_2 = 0×8 + 1×4 + 0×2 + 1×1
         = 0 + 4 + 0 + 1
         = 5
```

The leading zero has contribution zero. `101₂ = 4 + 0 + 1 = 5` as well. The numerical value is unchanged, not necessarily the representation length.

### Example 5 — `(10000000)_2`

There are eight digits. The leftmost position is 7, not 8. Only the leftmost digit contributes:

```text
(10000000)_2 = 1×128 + 0×64 + 0×32 + 0×16
               + 0×8 + 0×4 + 0×2 + 0×1
             = 128
```

This is the ordinary nonnegative interpretation. A declared signed eight-bit representation may interpret that pattern differently; do not apply this result blindly to signed data.

## 9. Worked examples: hexadecimal place value

Hexadecimal is evaluated by the same formula, using powers of 16 and translating A–F into their decimal digit values before multiplication.

### Example 6 — `(2F)_16`

| Digit | Numeric digit value | Position | Weight | Contribution |
|---|---:|---:|---:|---:|
| `2` | 2 | 1 | 16 | 32 |
| `F` | 15 | 0 | 1 | 15 |

```text
(2F)_16 = 2×16^1 + 15×16^0
        = 32 + 15
        = 47
```

Verify by adding the contributions in reverse order: `15 + 32 = 47`. F is a single digit representing 15, not two separate digits `1` and `5`.

### Example 7 — `(A3C)_16`

```text
Digit:              A         3        C
Digit value:       10         3       12
Position:           2         1        0
Weight:           256        16        1
Contribution:    2560        48       12
```

`10 × 256 = 2560`; `3 × 16 = 48`; `12 × 1 = 12`.

`2560 + 48 = 2608`; `2608 + 12 = 2620`.

Therefore `(A3C)_16 = 2620`. A reverse-order check gives `12 + 48 + 2560 = 2620`.

### Example 8 — `(FF)_16`

```text
(FF)_16 = 15×16 + 15×1
        = 240 + 15
        = 255
```

This example prepares you to recognize common patterns in hex displays. It is not a general proof of fixed-width integer limits, which belongs to lesson 05.

## 10. Introductory fractional place values

An integer position starts at zero to the left of the **radix point** (called the decimal point in decimal notation and binary point in binary notation). The positions immediately to its right have exponents −1, −2, −3 and so on.

For positive radix `r`, `r^-1 = 1/r`, `r^-2 = 1/r^2`, and `r^-3 = 1/r^3`. Negative exponents describe reciprocals here, not negative digit values. Moving one position right divides the weight by the radix.

| Position | 1 | 0 | Radix point | −1 | −2 | −3 |
|---|---:|---:|:---:|---:|---:|---:|
| Decimal weight | 10 | 1 | `.` | 1/10 | 1/100 | 1/1000 |
| Binary weight | 2 | 1 | `.` | 1/2 | 1/4 | 1/8 |

Decimal example:

```text
(3.25)_10 = 3×1 + 2×(1/10) + 5×(1/100)
          = 3 + 0.2 + 0.05
          = 3.25
```

Binary example:

```text
(1.01)_2 = 1×1 + 0×(1/2) + 1×(1/4)
         = 1 + 0 + 0.25
         = 1.25
```

The radix point is a notation boundary, not an extra digit with its own weight. A binary fraction written on paper is a mathematical numeral; how a machine actually represents such values depends on its format. Fractional conversion methods, repeating expansions, fixed-point scaling, floating-point precision and rounding are reserved for lessons 08 and 09. Do not treat this introduction as their mastery gate.

## 11. Guided practice: evaluate and verify

### 11.1 Reusable manual procedure

```text
Read the original numeral and declared radix
                 |
                 v
     Validate every digit and input
          |                     |
       Invalid                Valid
          |                     |
  Stop; report error      Label positions
                                |
                         Compute weights
                                |
                        Multiply by digits
                                |
                         Add contributions
                                |
                       Recompute independently
                                |
                       Record result and scope
```

For the supplied illustrative numeral `(3C)_16`:

1. Validate `3` and `C`; numeric values 3 and 12.
2. Positions: 1 and 0; weights 16 and 1.
3. Compute `3×16 = 48`, `12×1 = 12`.
4. Add: `48 + 12 = 60`.
5. Check by splitting 48 into three groups of 16: `16 + 16 + 16 + 12 = 60`.
6. Record the expected mathematical result as `60₁₀`, derived from the supplied numeral. Do not claim an observed calculator output unless you actually use one.

Reordering a sum is a useful basic arithmetic check, but it can repeat an incorrect weight or digit interpretation. Rebuild the weight table separately, confirm the digit validity, and then recompute. An optional stronger check after manual work is a calculator with a verified programmer/base mode, if already available. If not available, use the paper method; no installation is needed.

### 11.2 Complete your own worksheet

Copy this table into `learning-notes.md` using its lesson 01 record and calculation worksheet. Add one row per digit. Record a new table for each numeral.

| Original numeral and declared base | ___ |
|---|---|
| Valid digits? Reason | ___ |
| Representation assumption | Ordinary nonnegative positional numeral / other (specify) |

| Digit | Numeric digit value | Position | Power expression | Weight | Contribution |
|---|---:|---:|---|---:|---:|
| ___ | ___ | ___ | ___ | ___ | ___ |

- Sum of contributions: ___
- Expected mathematical result: ___
- Second check (method and result): ___
- Actual tool observation, if performed; otherwise “not observed”: ___
- Error, limitation or ambiguity: ___
- Correction and fresh retest, if required: ___

### 11.3 Hands-on tasks (paper-based)

1. Reconstruct `2^0` through `2^8` and `16^0` through `16^3` from multiplication, without looking at Section 4.
2. Evaluate `(11001)_2`, `(10000000)_2`, `(1A)_16` and `(FF)_16` using a complete position table for each.
3. Explain why `(1G)_16` is invalid. Do not attempt a numeric evaluation.
4. Invent one valid numeral in each base and one deliberately invalid numeral with its declared base. Explain the validation decision and evaluate the valid examples.
5. Compare `(10)_2`, `(10)_10` and `(10)_16`. Explain the radix difference aloud in your own words.
6. Compare `(0101)_2` and `(101)_2`, including what stays the same and what changes.
7. For a fresh binary numeral and fresh hex numeral of your own, independently reconstruct the powers and recompute the sum in another order.

<details>
<summary>Guided task answers — open after attempting</summary>

- `11001₂ = 16 + 8 + 0 + 0 + 1 = 25`.
- `10000000₂ = 128`, because only position 7 is nonzero.
- `1A₁₆ = 1×16 + 10 = 26`.
- `FF₁₆ = 15×16 + 15 = 255`.
- `1G₁₆` is invalid: G is not in the allowed digit set.
- Invented examples vary. Example valid inputs: `307₁₀ = 300 + 0 + 7 = 307`; `1010₂ = 8 + 0 + 2 + 0 = 10`; `4B₁₆ = 64 + 11 = 75`. Example invalid input: `120₂`, which contains digit 2.
- The three representations of `10` have values 2, 10 and 16 respectively. `0101₂` and `101₂` equal 5 but have different written lengths.
- Your fresh examples require your own reproducible calculations; there is no prefilled learner result.

</details>

## 12. Engineering applications and trade-offs

### 12.1 Why engineers use all three representations

| Representation | Useful when | Limitation |
|---|---|---|
| Decimal | Communicating familiar counts, quantities and resource measurements | Does not directly expose individual binary digits. |
| Binary | Reasoning about individual bits and positional powers of two | Long bit strings are harder to read or transcribe accurately. |
| Hexadecimal | Reading compact binary-oriented displays, numeric fields and hardware documentation | A hex digit conceals individual bits until expanded. |

Hex compactness follows from `16 = 2^4`: four binary digits have `2×2×2×2 = 16` possible patterns, so one hexadecimal digit can denote each of them. For example `1011₂ = B₁₆ = 11₁₀`. This is an illustration, not the full grouping conversion method. Hex notation does not itself reduce the amount of underlying data that a machine stores; a textual representation and the encoded data are different things.

### 12.2 Downstream curriculum connections

| Discipline or topic | Why place value matters | Later depth |
|---|---|---|
| Computer Fundamentals | Reading hardware specifications and binary-oriented diagnostic displays | Logic gates, CPU, memory layout and storage internals |
| Software Engineering / `02-Python Programming & DSA/` | Interpreting numeric notation, validating input and avoiding base-related errors | Language-specific parsing, numeric types and bitwise operations |
| `03-Data Engineering & Architecture/` | Reading data schemas and distinguishing a displayed numeral from a stored value | Data serialization and binary formats |
| `04-DevOps/` | Interpreting documented numeric fields in logs and diagnostics | System tooling, observability and capacity calculations |
| `07-Backend & Distributed Systems/` | Recognizing explicitly specified bases in interchange contracts | Wire encoding, byte order and protocol implementation |
| `05-Machine Learning Foundation/` | Building intuition for numeric representation and powers of two | Integer and fractional arithmetic, precision and numerical stability |
| Deep Learning and AI Infrastructure Engineering | Preparing for bit widths, model-weight representations and memory estimates | Tensor data types, quantization, accelerator hardware and measured resource use |
| AI Engineering | Interpreting encoded system data without guessing its format | Encodings, model inputs, structured payloads and production validation |

Illustrative engineering case: a fictional device manual says a displayed field `0x2F` is an ordinary nonnegative count in hex. You may evaluate it as 47. Without that contract, the text alone does not prove whether the underlying field is a count, identifier, address or something else. A real system may also specify a width or signed representation. Record the contract before reporting a value.

## 13. Common mistakes and how to prevent them

| Mistake | Incorrect reasoning | Correct reasoning |
|---|---|---|
| Starting at position 1 | Rightmost binary weight is 2 | Position 0 has weight `2^0 = 1`. |
| Ignoring the base | `10` always means ten | Its value is the radix for these systems. |
| Accepting an invalid digit | Treat `102₂` as a valid number | Digit 2 is invalid in binary. Reject before evaluating. |
| Treating A–F as words or several digits | F is written as separate `1` and `5` | F is one hex digit of value 15. |
| Dropping an internal zero | `304` becomes `34` | Internal zeros preserve positional weights. |
| Padding on the wrong side | `101₂` and `1010₂` are equal | Adding a rightmost zero multiplies by 2. |
| Assuming leading zeros are irrelevant to every format | `0101` and `101` are identical raw fields | Ordinary values match; written widths differ. |
| Treating prefixes as digits | Include `x` in `0x2F` | `0x` is a conventional base marker. |
| Confusing weight with contribution | Hex digit F at position 0 weighs 15 | Its weight is 1; its contribution is 15. |
| Confusing a pattern with its meaning | All binary strings must be unsigned numbers | Interpretation depends on a declared contract. |
| Checking the same mistake twice | Repeat the identical calculator entry | Rebuild powers and compute from the opposite end or use a different authorized method. |

When a calculation fails, identify the mistaken assumption rather than merely replacing the answer. Then solve a different example testing the same rule and log the result in `learning-notes.md`.

## 14. Independent exercises

Attempt these after guided practice. Show intermediate positions, weights, digit values and contributions for numerical cases. Use the key only after your initial attempt.

### Level A — Recall and understanding

1. Explain the difference between a number and a numeral.
2. Define radix and state the allowed digit set of all three bases.
3. Why is the rightmost integer position numbered zero? What is its weight?
4. Calculate `2^6`, `2^8`, `16^2` and `16^3` from the power rule.
5. Explain why the hex digit E is one digit and give its numeric value.

### Level B — Manual evaluation

| ID | Numeral to evaluate as a decimal value |
|---|---|
| B1 | `(406)_10` |
| B2 | `(10010)_2` |
| B3 | `(011010)_2` |
| B4 | `(3D)_16` |
| B5 | `(1B0)_16` |
| B6 | `(00)_16` |

### Level C — Boundary reasoning and application

1. Is `(210)_2` valid? Explain. Is `(210)_16` valid? If valid, evaluate it.
2. Evaluate `(100)_2`, `(100)_10` and `(100)_16`. Explain why the results differ.
3. Compare `(00A)_16` and `(A0)_16`, explaining leading versus trailing zeros.
4. A fictional log shows `10` without any base or format information. What values could it represent in the three studied bases? What should you do before reporting a definitive value?
5. Introductory fraction check: evaluate `(0.11)_2` and `(2.04)_10`. Explain the position immediately to the right of the point.
6. Demonstrate why moving the digit 3 from position 0 to position 1 in hexadecimal changes its contribution from 3 to 48.

<details>
<summary>Independent exercise answer key — open after attempting</summary>

**Level A**

1. A number is the mathematical value; a numeral is the representation written according to an agreed rule.
2. Radix is the base. Decimal 0–9; binary 0–1; hexadecimal 0–9 and A–F (values 10–15).
3. Index zero gives `r^0 = 1`, the units weight. The other integer positions grow by successive powers of the radix.
4. `2^6 = 64`, `2^8 = 256`, `16^2 = 256`, `16^3 = 4096`.
5. E is a single allowed hex digit, value 14.

**Level B**

| ID | Calculation | Expected result |
|---|---|---:|
| B1 | `4×100 + 0×10 + 6×1` | 406 |
| B2 | `1×16 + 0×8 + 0×4 + 1×2 + 0×1` | 18 |
| B3 | `0×32 + 1×16 + 1×8 + 0×4 + 1×2 + 0×1` | 26 |
| B4 | `3×16 + 13×1` | 61 |
| B5 | `1×256 + 11×16 + 0×1` | 432 |
| B6 | `0×16 + 0×1` | 0 |

**Level C**

1. Binary input invalid (digit 2). Hex input valid: `2×256 + 1×16 + 0 = 528`.
2. `100₂ = 4`; `100₁₀ = 100`; `100₁₆ = 256`. The leading 1 has position 2, with weight equal to the square of the radix.
3. `00A₁₆ = 10`; `A0₁₆ = 10×16 = 160`. Leading zeros leave value unchanged; a trailing integer zero moves the existing digit left one position.
4. 2, 10 or 16, respectively. Consult the format/schema or record unknown base; do not guess.
5. `0.11₂ = 0×1 + 1/2 + 1/4 = 0.75`; `2.04₁₀ = 2×1 + 0/10 + 4/100 = 2.04`. Position −1 weighs `1/r`.
6. `3×16^0 = 3`; `3×16^1 = 48`; the contribution is multiplied by 16.

</details>

## 15. Mastery verification and remediation

This lesson uses the module's 0/1/2 scale: 0 = cannot explain or perform correctly; 1 = partial understanding or can perform with guidance; 2 = independently correct, explained and supported by reproducible evidence. Before attempting a task, its status is **not assessed**. A completed file or a copied answer is not evidence of competency.

### 15.1 Fresh place-value assessment

Make a first independent attempt without the key, examples or calculator. For each valid case show the declared base, digit validity, positions, weights, contributions and value. For invalid input, explain why evaluation must stop. Use a separately reconstructed weight table and a second calculation after your first attempt.

| Case | Input | Required response |
|---|---|---|
| M1 | `(803)_10` | Evaluate and explain the internal zero. |
| M2 | `(100101)_2` | Evaluate with all positional contributions. |
| M3 | `(00111)_2` | Evaluate and explain the leading zeros. |
| M4 | `(6E)_16` | Evaluate, including the digit value of E. |
| M5 | `(C02)_16` | Evaluate and verify independently. |
| M6 | `(10G)_16` | Validate or reject with reason. |

In addition to these six cases, independently state all three base rules and digit sets, explain `r^0`, show how moving a digit left changes its contribution, and reconstruct the required powers of 2 and 16. Explain one introductory fractional-place example and one downstream use. Keep the fractional example introductory; full fractional conversion is not assessed here.

<details>
<summary>Mastery key — open only after recording an independent attempt</summary>

| Case | Expected response |
|---|---|
| M1 | `8×100 + 0×10 + 3×1 = 803`; the zero preserves the tens position. |
| M2 | `1×32 + 0×16 + 0×8 + 1×4 + 0×2 + 1×1 = 37`. |
| M3 | `0×16 + 0×8 + 1×4 + 1×2 + 1×1 = 7`; leading zeros change written length, not ordinary value. |
| M4 | `6×16 + 14×1 = 110`. |
| M5 | `12×256 + 0×16 + 2×1 = 3074`; reverse sum `2 + 0 + 3072 = 3074`, with weights rechecked. |
| M6 | Invalid; G is not a hexadecimal digit. No numerical evaluation. |

</details>

### 15.2 Completion requirements

- State all three base rules and valid digit sets correctly, including A–F.
- Score at least **5/6** on the first fresh place-value assessment or repeat after remediation. A case counts only when all requested components are correct.
- Correct every missed case and demonstrate the same concept on a fresh unseen case independently. A score of 5/6 by itself does not establish mastery with an unresolved mistake.
- Construct the required power tables and demonstrate the general place-value rule with fresh binary and hex inputs, including a second check.
- Record at least one manually solved example, why the concept works, a boundary/misconception and downstream use in `learning-notes.md`.
- Keep safety and evidence integrity intact: no unauthorized inspection, invented observations or copied answer claimed as independent evidence. If a key has been seen, use a fresh variation (preferably provided by a reviewer); mark self-assessment honestly.

### 15.3 Evidence and remediation tracker

| Requirement | Initial status | Evidence location / correction / fresh retest |
|---|---|---|
| Prior-module readiness and arithmetic | Not assessed | ___ |
| All base rules and digit sets | Not assessed | ___ |
| Powers and positions | Not assessed | ___ |
| Six fresh cases and score | Not assessed | ___ |
| Independent verification | Not assessed | ___ |
| Zero and invalid-digit boundaries | Not assessed | ___ |
| Introductory fractional understanding | Not assessed | ___ |
| Own explanation and engineering connection | Not assessed | ___ |
| Safety and evidence integrity | Not assessed | ___ |
| Lesson mastery score and decision | Not assessed | ___ |

For remediation, classify the error (base, digit, exponent, position, padding, contribution, arithmetic or evidence), identify the wrong rule, write the corrected rule, then solve a new problem without guidance. Record the original mistake as well as the correction. Review your explanation again on the next study day without notes. Do not pre-mark the gate as passed.

## 16. Summary and next lesson

Decimal, binary and hexadecimal are positional systems with radices 10, 2 and 16. The numerical interpretation of a valid nonnegative integer numeral is obtained by multiplying each digit value by its positional weight and adding the contributions. Integer positions start at zero on the right; the weight grows by the radix as you move left. A leading zero preserves the value, an internal zero preserves positions, and a rightmost appended zero multiplies an integer value by its radix. Validate the digits and identify the representation before calculating. Fractional positions to the right of the radix point use negative exponents.

Your final task is to explain the rule in your own words, solve fresh examples and enter the evidence in `learning-notes.md`. This lesson establishes the mathematics used by the next lesson, where you will learn systematic conversions in both directions among decimal, binary and hexadecimal, including repeated division, remainder order and binary-to-hex grouping.

**Next scheduled file:** `02-decimal-binary-and-hexadecimal-conversions.md`. Proceed only after the required learner mastery evidence and explicit instruction to continue. Completing this lesson does not establish module or Stage 0 completion.
