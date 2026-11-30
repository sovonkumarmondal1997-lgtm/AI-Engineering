# 03 — Bits, Nibbles, Bytes and Machine Words

**Version:** 1.0  
**Level:** Complete beginner — Computer and Digital Foundation  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C01-Computing and Digital Foundations/`  
**Module:** `02-Number-Systems-and-Digital-Data-Representation/`  
**Previous lesson:** [02-decimal-binary-and-hexadecimal-conversions.md](02-decimal-binary-and-hexadecimal-conversions.md)  
**Learning record:** [learning-notes.md](learning-notes.md)

## 1. Introduction — how much digital information can a representation hold?

In the previous two lessons, you learned that decimal, binary and hexadecimal are different ways of writing a value. Now we will study the size of a binary representation itself.

Consider the value five:

```text
Decimal value:            5
Minimal binary numeral:   101
4-bit representation:     0101
8-bit representation:     00000101
16-bit representation:    0000000000000101
```

All four binary patterns represent the same nonnegative integer when interpreted using ordinary unsigned positional notation. However, they have different numbers of bit positions. The number of positions is called the **bit width**.

Why does width matter? A representation with three bits has fewer possible patterns than one with eight bits. A representation with more positions can describe more distinct states, but it may require more storage. Engineers need to understand both the meaning of data and the resources needed to represent it.

For example, a fictional device may report one of eight status codes. Three bits provide enough distinct patterns for eight possible statuses. If a storage format assigns a full byte to each status, however, it uses eight bit positions per status. These are two different facts: the logical width required for the code, and the space allocated by the format.

A bit pattern does not tell us its meaning by itself. The same pattern could represent an integer, a set of flags, part of a character encoding or part of an instruction. We need a representation contract: the rules that specify the width, interpretation and any other relevant properties.

## 2. Learning objectives and scope

After completing this lesson, you should independently be able to:

- Define a bit, nibble, byte and machine word in your own words.
- Count bit positions, including leading zeros, and distinguish width from numerical value.
- Group binary patterns into nibbles and bytes and write their hexadecimal representations.
- Derive the number of possible patterns for a declared bit width using powers of two.
- Identify the most significant bit (MSB) and least significant bit (LSB) in an ordinary positional representation.
- Convert whole-byte quantities into bits and whole-byte-aligned bit quantities into bytes.
- Calculate the whole-byte space needed for a non-byte-aligned standalone field.
- Compare ideal packed storage with separately allocated fields under explicit assumptions.
- Explain why a machine word is architecture- and context-dependent, without assuming that all registers, pointers or instructions share one width.
- Estimate raw data storage and identify what the estimate does not include.
- Verify calculations independently and document assumptions, errors and corrections.

### 2.1 Required depth

| Depth | Meaning | Topics |
|---|---|---|
| Master now (M) | Explain and calculate independently | Bits, nibbles, bytes, width, pattern counts, hex grouping, MSB/LSB, whole-byte sizing, packing versus separate storage |
| Introduce now (I) | Explain the concept and its purpose | Machine words, instruction set architecture (ISA), registers and architecture-dependent terminology |
| Defer (D) | Learn in dedicated later modules | Byte addressing, memory alignment and structure padding rules, instruction encoding, buses, CPU implementation, actual GPU memory layouts, signed integer arithmetic |

You do not need programming, digital circuit design, calculus or special hardware to complete this lesson. The diagrams are logical teaching models, not physical memory layouts or diagrams of a particular processor.

## 3. Prerequisites and readiness diagnostic

Reuse completion evidence from the preceding lessons rather than assuming mastery because their files exist. You should be able to evaluate binary and hexadecimal positional weights, perform manual conversions, multiply and divide with remainders, and describe CPU and RAM at a high level.

Attempt these questions without notes. Check the answers afterward.

| ID | Question |
|---|---|
| R1 | Calculate `2^0`, `2^3` and `2^4`. |
| R2 | Convert `1010` binary into decimal and hexadecimal. |
| R3 | Expand hexadecimal `3F` into two four-bit groups. |
| R4 | Explain why `00101` and `101` have the same unsigned value. |
| R5 | Divide 19 by 8 and report the quotient and remainder. |
| R6 | Explain the basic difference between CPU and RAM. |

**Readiness answers:**

- R1: 1, 8, 16.
- R2: `8 + 2 = 10`; hexadecimal `A`.
- R3: `0011 1111`.
- R4: the added positions contain zeros and contribute zero to the unsigned positional sum; the width changes.
- R5: quotient 2, remainder 3, because `19 = 8 × 2 + 3`.
- R6: a CPU executes instructions; RAM provides working memory for programs and data. This is a high-level description, not a complete model of a computer.

If you miss a question, revisit the relevant earlier lesson or computer-system literacy material and solve a new case before proceeding. For example, replace 19 by 27 in R5. Do not count a copied answer as readiness evidence.

## 4. Fundamental terminology and mathematical notation

| Term or symbol | Meaning |
|---|---|
| Bit | One binary digit, with possible values 0 and 1 |
| Nibble | Group of four bits |
| Byte (B) | Group of eight bits in the modern systems and octet-based formats studied here |
| Octet | Explicitly a group of eight bits |
| Word | A data unit whose size depends on the processor architecture or the particular specification |
| Width (`n`) | Number of binary positions in a representation |
| Position (`i`) | Index of a bit, counted from zero at the right in our ordinary logical positional notation |
| `2^n` | Two multiplied by itself n times; `2^0 = 1` |
| `×`, `÷` | Multiplication and division |
| `ceil(x)` or `⌈x⌉` | Smallest integer greater than or equal to x (round up to a whole number) |
| `0b`, `0x` | Written prefixes indicating binary and hexadecimal; they are not stored digits |
| MSB / LSB | Most significant bit / least significant bit |

Use `bit` for bits and uppercase `B` for bytes. Lowercase `b` is often used in rate notation for bits; do not interpret it as bytes. The next lesson explains decimal and binary prefixes such as kB and KiB.

A byte is eight bits throughout this module. The term octet is useful in specifications because it explicitly fixes the size at eight bits; historically not every computing context used the same definition of byte.

## 5. The bit — a single binary position

A bit is the smallest binary digit in the representations studied here. It has two possible values. We can choose a meaning for each value.

| Bit pattern | Example interpretation A | Example interpretation B |
|---|---|---|
| `0` | Lamp off | Request not approved |
| `1` | Lamp on | Request approved |

These are synthetic conventions, not observations of a real device. The bit has no inherent knowledge of lamps or requests. The interpretation comes from the agreed rules.

Physical systems implement bits through distinguishable physical states. For instance, digital circuits can use signal ranges to represent logical 0 and 1. The mathematical bit is not itself a voltage. Actual circuits, storage cells, signal thresholds and switching mechanisms are deferred to later modules.

### 5.1 Why adding bits multiplies the number of patterns

One bit has two possibilities: `0`, `1`.

Two bits have four possibilities:

```text
First bit   Second bit   Pattern
    0           0          00
    0           1          01
    1           0          10
    1           1          11
```

A third bit can be either 0 or 1 for each existing pattern. This doubles the number of possibilities again:

```text
             First two positions
                  00  01  10  11
Third bit = 0    000 001 010 011
Third bit = 1    100 101 110 111
```

Here the added bit is placed to the left. The choice of placing it on the left is for illustration; the count is the same for any added position.

If all positions may independently take either binary value, there are two choices for each position. Multiplying the choices gives the rule:

`Pattern count = 2^n`

For n = 3, `2 × 2 × 2 = 8` patterns. For n = 4, `2 × 2 × 2 × 2 = 16` patterns.

This is a count of possible bit strings, not a guarantee that every string is a valid code in a real data format. A format can reserve or prohibit some strings.

## 6. The nibble — four bits

A nibble contains exactly four bits. Four independent binary positions have `2^4 = 16` possible patterns, which is the same number as the available hexadecimal digit symbols. Therefore one hex digit can describe one nibble.

| Decimal | Four bits | Hex | Decimal | Four bits | Hex |
|---:|---|---|---:|---|---|
| 0 | `0000` | `0` | 8 | `1000` | `8` |
| 1 | `0001` | `1` | 9 | `1001` | `9` |
| 2 | `0010` | `2` | 10 | `1010` | `A` |
| 3 | `0011` | `3` | 11 | `1011` | `B` |
| 4 | `0100` | `4` | 12 | `1100` | `C` |
| 5 | `0101` | `5` | 13 | `1101` | `D` |
| 6 | `0110` | `6` | 14 | `1110` | `E` |
| 7 | `0111` | `7` | 15 | `1111` | `F` |

The table describes all four-bit patterns and their ordinary unsigned numeric interpretations. Nibbles are useful when reading hexadecimal displays because the correspondence is exact.

**Worked example:** hexadecimal `D` corresponds to binary `1101`. Independently calculate `1×8 + 1×4 + 0×2 + 1×1 = 13`, the decimal value of D. Conversely, `0110` represents six, so the hex digit is `6`.

A nibble is a logical grouping of bits. It does not automatically imply that a storage device can separately address four bits or allocate half a byte to an object.

## 7. The byte — eight bits

Two nibbles form one byte. One byte has eight bit positions, and therefore `2^8 = 256` possible patterns.

```text
One byte (8 bits):    1 0 1 0 | 0 1 1 1
Bit position:         7 6 5 4 | 3 2 1 0
Two nibbles:             A   |    7
Hex display:                  A7
16-bit example:       00010010 00110100 = 0x1234 (logical value)
```

Read the example from the left in logical high-significance-first notation. The left nibble `1010` is A; the right nibble `0111` is 7. Together they form byte `A7`. Verify the unsigned value:

`A7 = 10 × 16 + 7 = 167`

Independently using bit weights:

`128 + 32 + 4 + 2 + 1 = 167`

In an unambiguous byte listing, write two hexadecimal digits per byte, including leading zero digits. For example, a byte with the unsigned value five is displayed as `05`, not as a single-digit byte field `5`.

| Logical byte | Binary | Unsigned decimal |
|---|---|---:|
| `00` | `0000 0000` | 0 |
| `05` | `0000 0101` | 5 |
| `0F` | `0000 1111` | 15 |
| `80` | `1000 0000` | 128 |
| `FF` | `1111 1111` | 255 |

The unsigned values are examples of one interpretation, not a universal interpretation of those patterns. Detailed integer ranges and signed encoding are covered in lessons 05 and 06.

### 7.1 Size relationships

```text
1 bit       = 1 binary position
1 nibble    = 4 bits
1 byte      = 2 nibbles = 8 bits
2 bytes     = 4 nibbles = 16 bits
4 bytes     = 8 nibbles = 32 bits
8 bytes     = 16 nibbles = 64 bits
```

| Width in bits | Number of nibbles | Whole bytes | Hex digits in complete groups |
|---:|---:|---:|---:|
| 4 | 1 | Not a whole byte | 1 |
| 8 | 2 | 1 | 2 |
| 16 | 4 | 2 | 4 |
| 24 | 6 | 3 | 6 |
| 32 | 8 | 4 | 8 |
| 64 | 16 | 8 | 16 |

For an arbitrary n-bit field, a hexadecimal display of that logical field uses `ceil(n/4)` digits if the display pads the high side to a complete nibble. Those display-padding zeros are not additional logical field bits. A whole-byte storage dump, by contrast, uses two hex digits for every stored byte, including any extra positions in the containing bytes.

## 8. Bit width, pattern count and significance

### 8.1 Width is not a value

Compare `101`, `0101` and `00000101` again. Under unsigned interpretation they all equal five, but their widths are 3, 4 and 8 bits respectively. Leading zeros may be essential when you are documenting the size of a representation.

| Width | Pattern | Unsigned value | Possible patterns at this width |
|---:|---|---:|---:|
| 3 | `101` | 5 | 8 |
| 4 | `0101` | 5 | 16 |
| 8 | `00000101` | 5 | 256 |

Adding a leading zero to an unsigned numeral preserves its value. Adding a zero to the right changes the positional weights and doubles a nonnegative integer value. For example, `1010` is ten, not five. This matters when you are padding a representation or grouping digits.

### 8.2 Pattern counts at common widths

| Width n | Calculation | Possible patterns |
|---:|---|---:|
| 1 | `2^1` | 2 |
| 2 | `2^2` | 4 |
| 3 | `2^3` | 8 |
| 4 | `2^4` | 16 |
| 8 | `2^8` | 256 |
| 12 | `2^12` | 4,096 |
| 16 | `2^16` | 65,536 |
| 32 | `2^32` | 4,294,967,296 |
| 64 | `2^64` | 18,446,744,073,709,551,616 |

A 12-bit field can be decomposed into three four-bit groups. Each group has 16 possibilities, so there are `16 × 16 × 16 = 4,096` patterns. This provides a second way to verify `2^12`.

If a system needs 10 distinct states, three bits provide only eight patterns. Four bits provide 16, which is enough if the format assigns a different code to each state. It may leave six unused patterns. This is the distinction between mathematical representational capacity and the valid codes defined by a format.

### 8.3 Most significant bit and least significant bit

In ordinary unsigned binary positional notation, the rightmost position is numbered zero and has weight `2^0 = 1`. The leftmost position of an n-bit pattern is numbered `n−1` and has weight `2^(n−1)`.

```text
8-bit pattern:       1     0    1    0    0    1    1    1
Position i:          7     6    5    4    3    2    1    0
Unsigned weight:    128   64   32   16    8    4    2    1
                     ^                                 ^
                    MSB                               LSB
```

The MSB is a position, not necessarily a bit whose value is 1. In `00000101`, the MSB of the declared eight-bit representation is the zero at position 7. Its unsigned weight is 128, but its contribution is zero. The LSB is 1 at position zero and contributes one.

For a 16-bit pattern, MSB index = `16−1 = 15`, and its unsigned weight is `2^15 = 32,768`. The LSB index remains zero and its unsigned weight remains one.

These significance labels describe the logical number representation. They do not establish memory byte order, physical pin order, or bit-transmission order. Signed integers can assign a different interpretation to the highest position; lesson 06 explains that rule. Lesson 11 explains byte order and bit order separately.

## 9. Calculating raw storage requirements

### 9.1 Whole-byte quantities

Because one byte contains eight bits:

`Bit count = byte count × 8`

For a bit count divisible by eight:

`Byte count = bit count ÷ 8`

The units matter: `5 B × (8 bit / B) = 40 bit`. The byte units cancel. Conversely, `40 bit ÷ (8 bit / B) = 5 B`.

**Example A — 7 bytes to bits:** `7 × 8 = 56 bit`. Verify by dividing `56 ÷ 8 = 7 B`.

**Example B — 48 bits to bytes:** `48 ÷ 8 = 6 B`. Verify `6 × 8 = 48 bit`.

**Example C — 10 independent 16-bit elements:** each element occupies exactly `16 ÷ 8 = 2 B` under a contiguous, no-overhead representation. The total is `10 × 2 = 20 B`. Independently: `10 × 16 = 160 bit`; `160 ÷ 8 = 20 B`.

These calculations measure raw representation size only. They do not predict the total memory consumption of a program, filesystem allocation or the capacity required by a complete AI system.

### 9.2 Non-multiple-of-eight widths

Some fields have widths that are not whole bytes. For example, a fictional sensor code might use 13 bits.

If the format stores this field independently in a whole number of bytes, with no other fields sharing its remaining positions, the smallest sufficient byte allocation is:

`Allocated bytes = ceil(n / 8)`

The ceiling function rounds upward to the smallest whole integer at least as large as the quotient. An exact integer is unchanged. In a manual calculation, divide n by eight, then add one to the quotient if and only if the remainder is nonzero.

For 13 bits:

1. Divide: `13 = 8 × 1 + 5`.
2. One byte provides only eight positions, which is insufficient.
3. The nonzero remainder requires one more byte.
4. Minimum allocation: `1 + 1 = 2 B`.
5. The two bytes contain `2 × 8 = 16` positions.
6. Extra positions outside the logical field: `16 − 13 = 3 bit`.

```text
Conceptual allocation of a standalone 13-bit field

|------------- 16 available positions -------------|
|      field: 13 positions       | extra: 3 positions|
|<------------------- 2 bytes -------------------->|
```

This diagram counts positions only. It does not specify whether the extra positions are physically before, after or interspersed with field positions. The format must define that layout and any required values. The extra positions are not automatically zero. Do not confuse display padding from lesson 02 with actual stored extra positions.

**General rule for a positive n-bit standalone field under this allocation assumption:**

`Extra positions = 8 × ceil(n/8) − n`

Check that the extra count is between zero and seven inclusive. The result is a minimum, not a claim that every real language, processor or file format allocates this exact size.

| Logical width | Division by 8 | Minimum whole bytes | Extra positions |
|---:|---|---:|---:|
| 1 | quotient 0, remainder 1 | 1 | 7 |
| 7 | quotient 0, remainder 7 | 1 | 1 |
| 8 | quotient 1, remainder 0 | 1 | 0 |
| 9 | quotient 1, remainder 1 | 2 | 7 |
| 13 | quotient 1, remainder 5 | 2 | 3 |
| 16 | quotient 2, remainder 0 | 2 | 0 |
| 17 | quotient 2, remainder 1 | 3 | 7 |

A zero-length bit sequence can be a valid empty mathematical sequence and has zero raw bytes, but an actual empty object can still require metadata. In this lesson the storage-field examples use positive widths.

## 10. Packed versus separately allocated fields

Packing means arranging several fields so they share storage positions, rather than rounding every individual field to a separate whole-byte allocation. A format must explicitly define how to recover the fields. We compare two simplified models, not actual programming-language structure layouts.

Suppose there are five 3-bit status fields.

### 10.1 Separate whole-byte allocation

Each field requires at least `ceil(3/8) = 1 B` if stored separately. Five fields therefore use `5 × 1 = 5 B`, or 40 positions. Only `5 × 3 = 15` positions belong to the status fields. There are `40 − 15 = 25` extra positions.

### 10.2 Ideal contiguous packing

Place the five fields next to each other without gaps. Total logical width is `5 × 3 = 15 bit`. Round up the total once: `ceil(15/8) = 2 B`. The final byte allocation contains 16 positions, leaving one extra position.

```text
Each letter stands for one position belonging to its field.

Separate: [AAA.....] [BBB.....] [CCC.....] [DDD.....] [EEE.....]
Packed:   [AAABBBCC] [CDDDEEE.]

[........] = one abstract 8-position container
. = outside the five logical fields; value not specified
```

The field C crosses the boundary between the abstract byte containers in this packed layout. A receiver needs a shared layout convention to know where C starts and ends. This diagram defines one illustrative arrangement; it does not assert a particular machine's bit or byte order.

| Property | Separate minimum allocation | Ideal packed allocation |
|---|---:|---:|
| Logical field bits | 15 | 15 |
| Raw allocated bytes | 5 | 2 |
| Allocated bit positions | 40 | 16 |
| Extra positions | 25 | 1 |

Raw storage saved under these assumptions: `5 − 2 = 3 B`. Packing does not increase the number of possible patterns for an individual field; it changes how space is allocated.

### 10.3 A second worked example — three 13-bit fields

Separate: each uses `ceil(13/8) = 2 B`; three fields use `3 × 2 = 6 B` or 48 positions; `48 − 39 = 9` extra positions.

Packed: `3 × 13 = 39 bit`; `ceil(39/8) = 5 B`; `40 − 39 = 1` extra position. Savings: one byte. Verify that four bytes contain only 32 positions and five contain 40.

### 10.4 Engineering trade-offs

| Separate allocation | Packed allocation |
|---|---|
| Can simplify identifying individual field boundaries | Can reduce raw representation size |
| May leave extra positions per field | May require more complex extraction and validation |
| Size is easy to calculate when allocation is known | Requires a precisely specified layout |
| Actual allocation may be larger due to implementation rules | Actual savings and speed depend on access patterns and implementation |

Packing is not the same as compression: packing removes layout gaps in this example, while compression can use other representations to reduce data size. Neither packing nor a narrower field is automatically faster. Alignment, memory addressing, bit operations and actual layout implementation are deferred.

## 11. Machine words and architectural context

A **machine word** is a data unit defined in a particular computing architecture or documentation context. It is often associated with a processor's ordinary integer operand size, but the relationship is not universal. An operand is a value on which an instruction operates. A register is a small storage location within the processor's architectural model. An instruction is an operation described by the processor's instruction set.

The **instruction set architecture (ISA)** is the programmer-visible specification of a processor's operations and related architectural conventions. It provides rules for interpreting instructions, registers and data operations. The internal hardware implementation is a separate topic.

A word does not mean a word in an English sentence. It also does not always mean four bytes or eight bytes.

### 11.1 Hypothetical word definitions

| Given word definition | Calculation | Bytes per word |
|---|---|---:|
| 16 bits | `16 ÷ 8` | 2 |
| 32 bits | `32 ÷ 8` | 4 |
| 64 bits | `64 ÷ 8` | 8 |

These rows give conditional conversions. They do not establish that a particular CPU uses the corresponding definition.

```text
Hypothetical architecture defines word = 32 bits

Word:  [ byte 3 ] [ byte 2 ] [ byte 1 ] [ byte 0 ]
Width:     8          8          8          8     = 32 bits
```

The byte numbers describe logical significance for this diagram, not increasing memory addresses. Actual storage order is deferred to lesson 11.

### 11.2 Real architectural terminology at introductory depth

In Intel IA-32 and Intel 64 terminology, a word denotes 16 bits, a doubleword denotes 32 bits and a quadword denotes 64 bits. Thus the presence of a 64-bit architecture does not make the documentation term word mean 64 bits.

In Arm A32/T32 terminology, a word is 32 bits and a halfword is 16 bits. In the RISC-V base integer ISA, RV32 and RV64 specify integer register widths of 32 and 64 bits respectively. RISC-V RV64 also provides word operations involving 32-bit operands. These examples illustrate why you must identify the particular architectural convention rather than guess from a processor label.

| Context | What is specified |
|---|---|
| Intel IA-32 / Intel 64 data-type naming | Word = 16 bits; doubleword = 32 bits; quadword = 64 bits |
| Arm A32/T32 data-type naming | Word = 32 bits; halfword = 16 bits |
| RISC-V RV32I / RV64I | Base integer register width is 32 / 64 bits respectively; RV64 word operations may use 32-bit operands |

These are introductory examples, not a lesson on implementing or executing instructions. The detailed processor architecture and memory behavior belong to the following dedicated modules.

### 11.3 What a word size does not tell you

A word size alone does not establish:

- The size of every register or instruction encoding.
- The width of every pointer (a representation used to refer to a location).
- The size or maximum capacity of RAM or persistent storage.
- CPU speed, throughput, latency or overall performance.
- The size of each data type or item in a file.

A processor can support multiple operand widths. Other architecture, operating-system and software conventions can affect actual data layouts. If documentation says only `three words`, you cannot calculate a byte count until the term word is defined for that context.

**Worked example:** three words of 32 bits each, stored with no overhead, require `3 × 32 = 96 bit = 12 B`. If the same phrase refers to three 16-bit words, the size is `3 × 16 = 48 bit = 6 B`. Without the word definition, both are plausible under different contracts.

## 12. Reading and writing representation contracts

Before interpreting or estimating data, identify what has actually been specified. A simple contract can describe the logical width, unit, interpretation, storage allocation, and the difference between logical order and physical placement.

| Example input | Known | Not established |
|---|---|---|
| `0xAF` as a declared 8-bit unsigned value | 8 positions, unsigned value 175 | Physical address or storage location |
| `0x00AF` as a declared 16-bit value | 16 positions, four displayed nibbles, two logical bytes | Actual byte order in memory |
| Standalone 13-bit field, minimum whole-byte allocation | 13 logical bits; two allocated bytes | Layout and values of extra positions |
| A 32-bit register | Register width is 32 bits | Size of every instruction or pointer |
| One machine word without context | A word is mentioned | Exact width and byte count |

For `0x00AF`, expand every hexadecimal digit, including leading zero digits:

```text
Hex digit:        0      0      A      F
Nibble:         0000   0000   1010   1111
Logical bytes:  [  00000000  ] [  10101111  ]
Hex display:         00             AF
```

There are four nibbles, 16 bits and two logical bytes in high-first notation. This is the original roadmap's required example. Do not claim that `00 AF` is necessarily the byte sequence in RAM or a file. Byte order has not been specified.

Check independently: `0 × 16^3 + 0 × 16^2 + 10 × 16 + 15 = 175`. The four-nibble expansion gives `128 + 32 + 8 + 4 + 2 + 1 = 175`. Width and value both check out.

## 13. Real-world engineering relevance

| Discipline | Application of this lesson | Boundary for now |
|---|---|---|
| Software engineering | Understand documented data type widths and avoid confusing logical values with storage | Language-specific integer sizes, object overhead and serialization later |
| Data engineering | Estimate raw sizes of fixed-width fields and recognize packed formats | Columnar encodings, schemas and pipeline validation later |
| DevOps / SRE | Interpret bit and byte counts correctly in system reports | Decimal/binary prefixes in lesson 04; workload monitoring later |
| Backend engineering | Read field-width requirements in data contracts | Protocol design and byte order later |
| Machine learning | Estimate raw storage from the declared bit width of model data | Numerical formats, range, training and evaluation later |
| AI infrastructure | Compare raw tensor element storage requirements | GPU allocators, quantization, scaling metadata, activations and runtime costs later |

A tensor is a multidimensional collection of numerical elements. You do not need tensor mathematics to estimate raw storage under a stated representation width.

**Synthetic AI example:** suppose a collection contains 1,000 elements, each stored contiguously using exactly 32 bits. The raw element bytes are `1,000 × (32 ÷ 8) = 4,000 B`. If another representation uses exactly 16 bits per element, its raw element bytes are `1,000 × (16 ÷ 8) = 2,000 B`. The difference is `2,000 B` under the given assumptions.

This does not establish that converting a real model to a narrower representation will preserve accuracy, halve total GPU memory usage, reduce latency, or halve total cost. Other memory usage, representation compatibility and numerical behavior require separate evaluation. Those topics are reserved for subsequent modules and engineering disciplines.

## 14. Guided hands-on learning activity

### 14.1 Tools and safety

Use paper, pencil, an ordinary calculator (optional) and a text editor or your learning-notes file. No programming, cloud service, paid tool, system change, special device or privileged access is required. All examples in this section are supplied synthetic data. Do not open unknown binary files or inspect another person's private information.

Record the actual work you perform; expected answers are not observations. You may label paper calculations as derived evidence, and any calculator result you really obtain as an observed tool result. If you do not use a calculator, record not observed, rather than fabricating its output.

### 14.2 Task G1 — draw the representation

Input: `0x00AF` declared as a 16-bit unsigned pattern. Cover the worked answer above before attempting.

1. Draw sixteen empty positions in four groups of four.
2. Write the nibble for each hex digit.
3. Circle each two-nibble group and label it a byte.
4. Label positions 15 through 0, MSB and LSB.
5. Compute the unsigned value by positional addition.
6. Verify independently using hexadecimal weights.

Expected derived results: 16 positions; four nibbles; two logical bytes `00 AF`; MSB position 15 contains 0; LSB position 0 contains 1; unsigned value 175. No actual memory order is established.

### 14.3 Task G2 — enumerate patterns

Draw a table containing all 3-bit patterns, then create a table with four columns for all 4-bit patterns. Verify that the second table has twice as many entries. Compare the count with `2^3` and `2^4`. Use the nibble table to catch missing or duplicated patterns.

Expected: eight unique 3-bit patterns and sixteen unique 4-bit patterns. A correct count alone is insufficient if your enumeration contains duplicates.

### 14.4 Task G3 — size a small data sheet

A fictional data sheet contains ten independent 16-bit fields and one standalone 13-bit field. Each field is stored in its minimum separate whole-byte allocation. There are no other bytes or metadata in this exercise.

Calculate the total logical bits, allocated bytes and extra positions. Then compare with ideal contiguous packing across all eleven fields.

Expected separate calculation:

- Logical bits: `10 × 16 + 13 = 173 bit`.
- Allocated bytes: `10 × 2 + 2 = 22 B`.
- Allocated positions: `22 × 8 = 176`.
- Extra positions: `176 − 173 = 3`.

Expected packed calculation: `ceil(173/8) = 22 B`. In this case ideal packing saves zero bytes because the first ten fields already occupy complete bytes and the last field is the only non-byte-aligned field. Not every packed representation saves space.

### 14.5 Task G4 — separate known facts from assumptions

Consider the statement: “My computer is 64-bit, so every word, instruction and data element must be eight bytes.” Write a correction in your own words. Identify at least two pieces of information you would need before calculating a data object's actual size.

Expected reasoning: the architectural label alone does not determine every word convention, instruction length or data type width. Obtain the applicable specification, actual field width and storage allocation rules. Do not infer RAM capacity from that label.

### 14.6 Evidence worksheet

Copy this into your existing `learning-notes.md` record for this lesson; no new curriculum file is required.

| Evidence item | Learner record |
|---|---|
| Exact filename and session date | |
| Input and representation contract | |
| Source and evidence class (supplied/derived/observed/unknown) | |
| Manual calculation or diagram | |
| Expected result | |
| Actual observed result or not observed | |
| Independent verification method and result | |
| Boundary case or misconception | |
| Discrepancy, correction and fresh test | |
| Reference consulted and section, if used | |
| Evidence location and mastery score | Not assessed |

The blank cells are intentional. Enter your actual work, not the supplied expected answer alone.

## 15. Common mistakes and troubleshooting

| Mistake | Why it fails | Correction |
|---|---|---|
| Treating a bit and a byte as the same unit | A byte contains eight bits in this module | Write explicit units and multiply or divide by eight |
| Counting a nibble as two bits | A nibble is four bits; two nibbles form a byte | Expand one hexadecimal digit into four bits |
| Dropping leading zeros from a fixed-width representation | Value may stay unchanged while width information is lost | Keep width and logical display explicit |
| Padding on the right to make a byte | Changes unsigned positional value | For numeric display padding, add zeros on the left |
| Calculating n² instead of 2^n | Each added independent position doubles the possibilities | Multiply two by itself n times |
| Assuming all patterns are legal codes | Some formats reserve patterns | Check the applicable contract |
| Calling the leftmost 1 the MSB regardless of width | MSB is the highest position in the declared pattern | Label positions n−1 through 0, including zeros |
| Assuming bit significance establishes memory byte order | Logical significance is different from storage order | Keep those claims separate until lesson 11 |
| Rounding 13/8 down to one byte | One byte cannot hold 13 positions | Use ceiling for standalone whole-byte allocation |
| Assuming extra positions contain zero | Their values depend on the storage contract | Record them as unspecified unless defined |
| Rounding each packed field separately | Calculates separate storage instead of ideal packed storage | Sum logical widths first, then round once |
| Assuming a machine word is always 32 or 64 bits | Word terminology varies by architecture and context | Read the relevant specification |
| Equating raw element bytes with total application memory | Metadata, runtime allocations and other data may add space | Label estimate as raw-only and state assumptions |

If your result differs from an expected answer, check the width, the unit, the grouping direction and the allocation model. Recalculate manually before using another tool. If you still cannot resolve the discrepancy, record it as pending instead of changing your observations to match the key.

## 16. Independent practice exercises

Attempt the following before viewing the answers. Write intermediate steps and units, label any supplied versus derived data, and use a different verification method where possible.

### Part A — terminology and grouping

1. Explain bit, nibble, byte and machine word without reading their definitions.
2. Convert `0x3C` declared as one byte to two nibbles and eight bits.
3. Expand `0x01B2` as a 16-bit pattern. Report the number of logical bytes and nibbles.
4. Compare the unsigned values and widths of `111`, `0111` and `00000111`.
5. Identify the MSB and LSB positions and bit values for `01010110` declared as eight bits. Give their unsigned weights.
6. A 20-bit pattern is displayed in hex without unnecessary groups but preserving the declared width. How many hex digits are needed? How many whole bytes would a standalone minimum allocation need?

### Part B — width and capacity

7. How many patterns are possible in five bits? Verify by doubling the four-bit count.
8. How many patterns are possible in ten bits? Verify using two five-bit groups.
9. A device requires 33 different status codes. Find the smallest sufficient bit width assuming all patterns can be used. How many patterns are left over?
10. Convert 11 B to bits and 72 bits to whole bytes.
11. Calculate raw storage for 24 independent 32-bit elements with no overhead.
12. Calculate minimum separately allocated whole bytes and extra positions for a standalone 21-bit field.

### Part C — reasoning and engineering

13. Six 5-bit fields use separate minimum whole-byte allocations. Compare with ideal contiguous packing. Calculate the extra positions in each model and the raw byte savings.
14. Four 12-bit fields use separate minimum whole-byte allocations. Compare with ideal contiguous packing and calculate raw byte savings.
15. A specification refers to five words, with a word explicitly defined as 16 bits. Calculate raw bytes with no overhead. What if it is 64 bits instead?
16. A collection has 3,000 elements of exactly 16 bits each stored contiguously with no metadata. Estimate raw element bytes; explain why this is not total GPU memory.
17. A four-bit field has only nine documented valid codes. Does its width imply all 16 patterns are valid? Explain.
18. A report states that a standalone 10-bit field occupies two bytes. Is it safe to infer that its six other positions contain zero? Explain.

### 16.1 Answer key — open after attempting

| ID | Expected answer and reasoning |
|---|---|
| 1 | Bit: binary position; nibble: 4 bits; byte: 8 bits in this module; word: size specified by architecture/context. |
| 2 | `0011 1100`; two nibbles; eight bits. |
| 3 | `0000 0001 1011 0010`; four nibbles; two logical bytes `01 B2` high-first. |
| 4 | All equal unsigned 7; widths 3, 4, 8. |
| 5 | MSB: index 7, value 0, weight 128; LSB: index 0, value 0, weight 1. |
| 6 | `20/4 = 5` hex digits; `ceil(20/8) = 3 B`; four extra positions if separately allocated at that minimum. |
| 7 | `2^5 = 32`; `16 × 2 = 32`. |
| 8 | `2^10 = 1,024`; `32 × 32 = 1,024`. |
| 9 | Five bits provide 32, insufficient; six provide 64; 31 patterns left over after assigning 33 distinct codes. |
| 10 | `11 × 8 = 88 bit`; `72/8 = 9 B`. |
| 11 | `24 × 4 = 96 B`; verify `24 × 32 = 768 bit`. |
| 12 | `21 = 8 × 2 + 5`; `3 B`; `24 − 21 = 3` extra positions. |
| 13 | 30 logical bits; separate 6 B = 48 positions, 18 extra; packed 4 B = 32 positions, 2 extra; savings 2 B. |
| 14 | 48 logical bits; separate 8 B; packed 6 B; savings 2 B. |
| 15 | `5 × 2 = 10 B`; if 64-bit word, `5 × 8 = 40 B`. |
| 16 | `3,000 × 2 = 6,000 B`; actual GPU memory can include metadata and other runtime allocations. |
| 17 | No. Width permits 16 patterns; only nine are valid by the stated rules. The other seven have unspecified or prohibited meanings. |
| 18 | No. `16 − 10 = 6` positions outside the field, but their values require an explicit contract. |

Record every incorrect assumption and solve a different case. Do not simply memorize the key.

## 17. Fresh mastery assessment and remediation

The following assessment implements the roadmap's requirement for six fresh width problems (including a non-multiple-of-eight case), independent explanation of all four fundamental terms, and identifying what remains unknown about machine-word size. Attempt without the answer key or a calculator. You may use paper for all steps.

### 17.1 Knowledge gate

In your own words define bit, nibble, byte and machine word. Give one example of each. Explain the relationship between a nibble and a hexadecimal digit. Explain why a byte containing a particular pattern does not determine its semantic meaning. Finally, explain why word size, bit width, memory capacity and processor performance are different properties.

### 17.2 Six fresh calculation and interpretation cases

| ID | Task |
|---|---|
| M1 | Expand `0x04D9` as a declared 16-bit pattern. Report width, nibble count, logical byte count and high-first hex display. |
| M2 | Calculate the number of possible patterns in an 11-bit field. Identify the MSB and LSB indices and their ordinary unsigned weights. |
| M3 | Calculate minimum whole-byte space and extra positions for a standalone 29-bit field. Explain whether the extra positions must be zero. |
| M4 | Calculate raw storage for 35 independent 64-bit elements with no overhead. Verify in bits and bytes. |
| M5 | Compare separate minimum whole-byte allocation and ideal contiguous packing for seven 6-bit fields. Give logical bits, both byte counts, extra positions and savings. |
| M6 | A manual says “six words” but provides no width. Explain why the raw size is unknown, then compute both 16-bit-word and 32-bit-word hypothetical sizes with no overhead. |

### 17.3 Mastery key — read only after completing the assessment

- M1: `0000 0100 1101 1001`; 16 bits; four nibbles; two logical bytes; `04 D9` in high-first notation. Independent check: `4×256 + 13×16 + 9 = 1,241`.
- M2: `2^11 = 2,048`; MSB index 10, unsigned weight 1,024; LSB index 0, weight 1.
- M3: `29 = 8×3 + 5`; four bytes; `32−29 = 3` extra positions. Their values are not known without a format rule.
- M4: `64/8 = 8 B`; `35×8 = 280 B`. Independent check: `35×64 = 2,240 bit`; `2,240/8 = 280 B`.
- M5: `7×6 = 42` logical bits; separate seven bytes = 56 positions, 14 extra; packed `ceil(42/8) = 6 B` = 48 positions, 6 extra; raw savings one byte.
- M6: no unique size without defining word. Under a 16-bit-word contract: `6×2 = 12 B`; under a 32-bit-word contract: `6×4 = 24 B`. Neither is an observation about the real system.

### 17.4 Scoring and completion conditions

Use the module's inherited 0/1/2 scale:

- 0: unable to explain or perform correctly.
- 1: partly correct or requires guidance.
- 2: independently correct, explained and supported by reproducible evidence.

Mark each item not assessed until you actually attempt it. To reach score 2 for this lesson, independently explain all four terms and their boundaries, solve all six fresh width cases correctly (including non-byte-aligned width), identify unknown word-size information, and verify your reasoning. If a mistake occurs, correct it and demonstrate the same competency using a new case. The requirement is not satisfied simply by reading the key.

| Gate | Required evidence | Learner status |
|---|---|---|
| Prerequisites | Prior evidence and readiness diagnostic | Not assessed |
| Terminology | Independent definitions and examples | Not assessed |
| Six width cases | Correct manual steps, units and assumptions | Not assessed |
| Word-size uncertainty | Explanation and conditional calculations | Not assessed |
| Verification | Second-method checks and corrected discrepancies | Not assessed |
| Safety and evidence integrity | No unsafe activity or fabricated results | Not assessed |
| Overall mastery | All required competencies demonstrated | Not assessed |

Safety and evidence-integrity vetoes are not averaged away. If you have not demonstrated a required skill, record it as pending or partially mastered and do not claim completion.

### 17.5 Remediation guide

| Error category | Revisit | Fresh case to attempt |
|---|---|---|
| Hex grouping or lost leading zero | Sections 6–8 | Expand declared 16-bit `0x006D` |
| Pattern count or significance | Sections 5 and 8 | Count patterns and label positions for a 14-bit field |
| Incorrect byte rounding | Section 9 | Allocate a standalone 37-bit field |
| Packing confusion | Section 10 | Compare eight separately allocated 3-bit fields with ideal packing |
| Word-size assumption | Section 11 | Calculate four words under explicit 16-bit and 64-bit definitions |
| Evidence confusion | Sections 12 and 14 | Re-label a synthetic example, derived result and actual observation |

For the new case, write the mistaken assumption, corrected rule, new input, new working and independent check in `learning-notes.md`. Review your error again on the next study day. If you are self-assessing, label the evidence as self-assessed; do not claim independent reviewer approval.

## 18. Summary and next lesson

A bit is a binary position, a nibble is four bits, and a byte is eight bits in the systems studied here. A machine word requires an architectural or format definition. Width describes the number of positions, not automatically the numerical value, semantic meaning, physical ordering or storage allocated by software. An n-bit field has `2^n` possible patterns before any format restrictions. The MSB and LSB have ordinary unsigned weights `2^(n−1)` and 1 respectively.

To convert whole bytes to bits, multiply by eight. For a standalone field requiring whole bytes, round the bit count divided by eight upward; for ideal contiguous packing, add the logical widths before rounding once. Explicitly state all allocation assumptions, and distinguish logical bits, display padding and unused stored positions.

Before continuing, record an independently solved example, a boundary case, a second check and the mastery result in the existing learning-notes file. Do not mark a lesson mastered merely because this instructional file has been completed.

**Next lesson:** `04-decimal-and-binary-units-kb-kib-mb-mib-gb-gib.md`. You will learn how decimal and binary prefixes describe quantities of bits and bytes, and why their different factors matter for storage capacity, memory sizing and throughput. Detailed integer ranges follow in lesson 05, signedness in lesson 06, and byte order in lesson 11.
