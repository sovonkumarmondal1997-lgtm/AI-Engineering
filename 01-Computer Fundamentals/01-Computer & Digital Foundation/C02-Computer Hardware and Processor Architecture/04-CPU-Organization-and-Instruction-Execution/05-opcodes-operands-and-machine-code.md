# 05 — Opcodes, Operands and Machine Code

**Instructional version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Phase:** B — Encoding, execution and instruction reading  
**Depth:** Master now — manual encoding and decoding of the specified RV32I R/I/S/B subset; introductory — U/J formats and instruction-length extensions.

**Previous lesson:** [04-instruction-set-architecture-versus-microarchitecture.md](04-instruction-set-architecture-versus-microarchitecture.md)  
**Learning record:** [learning-notes.md](learning-notes.md) · [Module README](README.md)

## 1. Introduction: how do bits tell a processor what to do?

In the preceding lessons, you learned that a stored-program CPU fetches instructions, that its datapath moves and transforms values, and that its instruction set architecture (ISA) defines the behavior software can rely on. But how can an instruction tell the CPU both *what operation* to perform and *which values* to use?

Consider adding the values in registers `x6` and `x7`, then putting the result in `x8`. Humans can express that intention using assembly notation:

```asm
add x8, x6, x7
```

An RV32I processor does not receive the letters `a`, `d`, `d` as the instruction to execute. It receives a binary encoding whose fields identify the operation and register numbers. The assembler is the software that translates assembly notation into such encodings. In the selected ISA, the instruction above is represented by the 32-bit word `0x00730433`.

An instruction encoding is like a structured form: each part has a specified meaning. The processor's instruction decoder interprets these parts according to the ISA. The same word might represent a completely different value when treated as ordinary data rather than fetched as an instruction.

```text
Human-readable instruction       Encoded instruction         Processor action
add x8,x6,x7  -- assembler -->   0x00730433  -- decoder -->   add register values
                                                               write result to x8
```

Learning these encodings connects digital data representation, control logic and architectural contracts. It is not necessary to memorize the entire ISA or write assembly programs. Your objective is to read, construct and check a small set of instruction words using a supplied field chart.

## 2. Prerequisites, readiness and learning objectives

### 2.1 Knowledge to retrieve

| Prerequisite | What to recall |
|---|---|
| Module 02 — Number Systems and Digital Data Representation | Binary place value, hexadecimal, signed two's complement, bit positions and little-endian byte order |
| Module 03 — Digital Logic and Computer Building Blocks | Logic gates, muxes, adders, registers and control signals |
| Lesson 01 | Instructions and data are stored bit patterns interpreted in context |
| Lesson 02 | Register-file indices, ALU, immediate generator, control unit and next-PC selection |
| Lesson 03 | RV32I register width, x0, PC and architectural state |
| Lesson 04 | Instruction encoding belongs to the ISA; the decoder circuit is implementation-specific |

Try these questions before continuing. Write the reasoning before consulting the answers.

1. Convert `0x2D` to eight binary bits and decimal.
2. What unsigned value does `00111` represent? How many distinct five-bit patterns exist?
3. Interpret the eight-bit pattern `11111101` as unsigned and as signed two's complement.
4. List the bytes of `0x12345678` from lowest to highest address in little-endian memory.
5. For a 32-bit word, which bit is the most significant? Which is the least significant?
6. What does a register write-enable control? What does a write to `x0` do in RV32I?

**Readiness key:** (1) `00101101`, 45; (2) 7, 32 patterns; (3) 253, −3; (4) `78 56 34 12`; (5) bit 31 and bit 0; (6) it enables a state update, but a write to `x0` is discarded. Revisit the relevant prerequisite if you cannot explain a result. All these skills are needed for the subsequent exercises.

### 2.2 Learning objectives

By the end of this lesson, you should independently be able to:

- Explain an opcode, operand, mnemonic, machine instruction, encoding and instruction format in your own words.
- Read bit-range notation and extract unsigned fields from a 32-bit instruction word.
- Use opcode and function fields together to identify the supported operations.
- Construct and decode R-type, I-type, S-type and B-type instructions using the field chart.
- Interpret signed 12-bit immediates and reconstruct signed 13-bit even branch displacements.
- Convert numerical instruction words to and from little-endian memory bytes.
- Calculate a branch target from the current PC, distinguishing taken and not-taken paths.
- Predict relevant architectural state changes without mistaking register indices for register contents.
- Recognize unsupported encodings or insufficient information instead of guessing an instruction.
- Explain why fixed-width encoding and bounded immediates involve engineering trade-offs.

### 2.3 Scope contract

Master the specified subset, not all RISC-V instructions. U-type and J-type are awareness only. Full instruction catalogs, pseudo-instruction expansion details, compiler internals, executable relocation, compressed-instruction decoding and complex assembly authoring belong to later learning. This lesson introduces the relationship between encodings and execution; lesson 06 covers instruction categories, lesson 07 addresses memory operands in depth, lesson 08 develops the execution cycle and lesson 09 develops assembly-reading fluency.

## 3. Model and notation

The examples use **RV32I base integer ISA v2.1**, without optional extensions, in a naturally aligned, little-endian educational environment. The eventual functional lab uses the Ripes RV32 single-cycle processor. A single-cycle model is an implementation choice, not an ISA requirement. No cycle times or hardware benchmark results are claimed here.

- XLEN = 32: integer registers contain 32-bit patterns; `x0` reads zero and ignores writes. The other integer registers are `x1` through `x31`.
- In this base-only model each instruction occupies four bytes. The PC is a byte address, and normal sequential progression is `PC+4`. Use four-byte-aligned instruction addresses and targets.
- Data memory examples use aligned 32-bit words, with no privileged operations, I/O or self-modifying code. Assume the example addresses are mapped and accessible in the educational memory model.
- `P` is the illustrative program entry address; `B` is the illustrative data base. Neither implies a required simulator address map.
- The selected RV32I integer arithmetic instructions do not update a general architectural condition-code register. Record such flags as N/A.
- All worked values and traces here are derived predictions, not simulator observations.

| Notation | Meaning |
|---|---|
| `0b` / `0x` | Binary / hexadecimal prefix |
| `inst[hi:lo]` | Inclusive range of instruction bits, from high to low |
| `imm[n]` or `iN` | Bit n of a reconstructed immediate, not necessarily bit n of the instruction |
| `rd`, `rs1`, `rs2` | Destination, first source and second source register indices |
| `funct3`, `funct7` | Operation-selecting fields, three and seven bits respectively, where applicable |
| `R[xn]` | Value currently in register xn |
| `M32[a]` | 32-bit memory word starting at byte address a |
| `←` | State update, not a mathematical equality |
| `sext` | Sign extension to the required width |
| `<<`, `>>`, `&`, `\|` | Left shift, logical right shift on an unsigned word, bitwise AND, bitwise OR |

Arithmetic register results retain the low 32 bits (modulo 2^32). Counts are decimal unless labelled otherwise.

## 4. Fundamental concepts: operation, operands and encoding

### 4.1 Opcode and mnemonic

An **operation code** (opcode) is an encoded field used to identify an operation class. A **mnemonic** is the textual spelling used in assembly, such as `add`, `sub`, `lw` or `beq`.

In our RV32I subset the major opcode occupies bits [6:0]. A seven-bit field can represent 128 bit patterns, but this does not mean RV32I has 128 legal instructions. Some patterns are reserved or used by other encodings, and several instructions share an opcode. For example, `add` and `sub` have the same major opcode and the same `funct3`, but differ in `funct7`.

The major opcode helps the decoder identify the format and instruction class. Additional fields select the precise operation. Their meaning is conditional on the encoding; do not look for `funct7` in every format.

### 4.2 Operands, register indices and immediates

An operand is a value or a specified location used by an operation. A register operand identifies a register whose contents are read or updated. An **immediate** supplies bits directly in the instruction; it may represent a constant or displacement.

| Assembly example | Meaning of operands |
|---|---|
| `add x8,x6,x7` | Destination x8, source registers x6 and x7 |
| `addi x10,x8,-1` | Destination x10, source x8, constant −1 |
| `lw x8,8(x5)` | Destination x8, base register x5, displacement 8 bytes |
| `sw x8,8(x5)` | Source data x8, base register x5, displacement 8 bytes; no destination register |
| `beq x9,x0,skip` | Compare x9 and x0; use a PC-relative displacement encoded for label `skip` |

For the first example, register index 6 is encoded as `00110`; the value stored in register `x6` is *not* encoded in the instruction. At different times x6 might hold 7, 100 or any other 32-bit pattern. The same instruction can act on different values.

Five bits are sufficient to select 32 registers, since 2^5 = 32. The five-bit patterns `00000` to `11111` denote x0 to x31. The format uses these indices to address the register file.

### 4.3 Assembly, machine code and ordinary data

| Representation | Purpose |
|---|---|
| Source language | Expresses algorithms and logic at a higher level |
| Assembly | Human-readable instruction notation for an ISA |
| Machine code | Encoded instructions for the ISA |
| Hexadecimal | Compact notation for bit patterns, including machine code and ordinary data |

A compiler can translate higher-level code into machine code, often through assembly or other intermediate representations. An assembler translates assembly into encodings; a disassembler interprets machine-code bytes as assembly according to a selected ISA and mode. A disassembler cannot generally recover the original variable names, comments or exact high-level source. Machine code is not encrypted source code.

Assembly labels, whitespace and comments are not directly encoded as text in these words. A branch label is resolved to an address displacement. Full symbol resolution and relocation are deferred. Do not assume an assembly pseudo-instruction always maps to exactly one machine instruction.

## 5. Mathematical tools for reading and constructing fields

### 5.1 Bit numbering and hexadecimal

A 32-bit word has bit positions 31 down to 0. Bit k contributes 2^k to the unsigned numerical value when set. Four bits form one hexadecimal digit; eight hex digits describe 32 bits, including leading zeros.

```text
Bit position:  31                         4 3 2 1 0
               [ high 28 bits             ][  4 bits ]
Hex digits:    [ seven hex digits         ][ one digit]
```

For example, `0x00000033` ends in hexadecimal digits `3` and `3`, or binary `0011 0011`. Its low seven bits are `0110011`. The leading zero of that seven-bit representation is part of the field width; hex notation alone does not express the exact bit width.

### 5.2 Field width and extraction

The inclusive field `inst[24:20]` has width 24 − 20 + 1 = 5 bits. To read it manually, write all 32 bits, label the positions and copy bits 24 through 20. A mathematical cross-check for any unsigned field is:

```
width = hi - lo + 1
field = floor(unsigned_word / 2^lo) mod 2^width
```

`floor` discards the fractional part, and `mod` returns the non-negative remainder. Equivalently, shift right by `lo` and mask off all but `width` low bits. A mask of `width` one bits has value `2^width - 1`.

For `inst = 0x00730433`, extract `rd = inst[11:7]`:

1. Shift right by seven positions: `0x00730433 >> 7 = 0x0000E608`.
2. Keep five bits: `0xE608 & 0x1F = 0x08`.
3. The result is decimal 8, meaning register x8 where this field is `rd`.

This extraction alone does not prove the instruction has a destination register. First establish the format.

### 5.3 Constructing a word from fields

If a field of unsigned value `v` begins at bit position `lo`, its numerical contribution is `v × 2^lo`. Provided every field fits its width and the fields do not overlap, summing the contributions is equivalent to combining them with bitwise OR.

For instance, putting value 8 into bits [11:7] contributes `8 × 128 = 1024 = 0x00000400`. Check every field's range before combining; an out-of-range value can spill into other fields. Negative immediates must be converted to their fixed-width two's complement pattern first.

### 5.4 Signed immediate values and sign extension

For an n-bit pattern with unsigned numerical value `u`, interpret it as two's complement:

```
signed_value = u              if u < 2^(n-1)
signed_value = u - 2^n        otherwise
```

The valid signed range is −2^(n−1) through 2^(n−1)−1. To represent a valid negative number `k` in n bits, compute `2^n + k`. Do not silently truncate a number outside the valid range.

| Width | Signed range | Example |
|---|---|---|
| 12 bits | −2048 to +2047 | −1 → 4095 → `0xFFF` |
| 13 bits | −4096 to +4095 | −4 → 8188 → `0x1FFC` |
| 32 bits | −2147483648 to +2147483647 | −1 → `0xFFFFFFFF` |

The B-format restricts its reconstructed 13-bit immediate to **even** displacements, so its largest encodable positive offset is +4094. Four-byte target alignment in the selected base-only model imposes a further condition on a taken branch.

Sign extension preserves the signed value when increasing width: copy the old sign bit into the new high positions. For `0xFFF` (12-bit −1), the 32-bit result is `0xFFFFFFFF`, not `0x00000FFF` (4095). For `0x007` (+7), extend with zeros to `0x00000007`.

## 6. The RV32I field chart

The following chart is your main reference. Bit 31 is on the left; bit 0 is on the right. It is a field chart, not a proportional wiring layout.

```text
R: 31     25 24  20 19  15 14 12 11   7 6     0
   funct7  | rs2   | rs1   |funct3| rd   |opcode
I: 31             20 19 15 14 12 11   7 6     0
   imm[11:0]        |rs1   |funct3| rd   |opcode
S: 31     25 24  20 19  15 14 12 11   7 6     0
   imm[11:5]| rs2   | rs1   |funct3|imm[4:0]|opcode
B: 31 30    25 24 20 19 15 14 12 11  8 7 6    0
   i12|i10:5 |rs2  |rs1  |funct3|i4:1|i11|opcode
   B immediate = sext(i12 i11 i10:5 i4:1 0), signed byte displacement
```


| Format | Main purpose in this lesson | Field positions (inclusive) |
|---|---|---|
| R | Register-register operations | funct7 [31:25], rs2 [24:20], rs1 [19:15], funct3 [14:12], rd [11:7], opcode [6:0] |
| I | Register-immediate operations and loads | imm[11:0] [31:20], rs1 [19:15], funct3 [14:12], rd [11:7], opcode [6:0] |
| S | Stores | imm[11:5] [31:25], rs2 [24:20], rs1 [19:15], funct3 [14:12], imm[4:0] [11:7], opcode [6:0] |
| B | Conditional branches | i12 [31], i10:5 [30:25], rs2 [24:20], rs1 [19:15], funct3 [14:12], i4:1 [11:8], i11 [7], opcode [6:0] |

R, I, S and U are the four core formats in the RV32I specification; B and J are immediate-encoding variants of S and U respectively. It is common to call all six instruction formats. This lesson masters R, I, S and B. The chart is specific to this ISA, not a universal CPU instruction format.

### 6.1 Operation lookup table

| Operation | Format | Opcode hex | Opcode binary (7 bits) | funct3 | funct7 if applicable |
|---|---|---|---|---|---|
| `add` | R | 0x33 | 0110011 | 000 | 0000000 |
| `sub` | R | 0x33 | 0110011 | 000 | 0100000 |
| `and` | R | 0x33 | 0110011 | 111 | 0000000 |
| `or` | R | 0x33 | 0110011 | 110 | 0000000 |
| `xor` | R | 0x33 | 0110011 | 100 | 0000000 |
| `addi` | I | 0x13 | 0010011 | 000 | N/A |
| `lw` | I | 0x03 | 0000011 | 010 | N/A |
| `sw` | S | 0x23 | 0100011 | 010 | N/A |
| `beq` | B | 0x63 | 1100011 | 000 | N/A |
| `bne` | B | 0x63 | 1100011 | 001 | N/A |

This is a **subset** lookup table. Some opcode/function combinations not shown here identify other legal instructions. Do not declare them illegal just because the educational table omits them. Consult the full specification when needed. For the I-type operations shown here, bits [31:20] hold a signed immediate. Some other I-type instructions (such as shift-immediate operations) interpret that field differently.

## 7. R-type: register-register instructions

R-type instructions in this subset read two register values and write a computed value to the destination. They do not contain a signed constant field. The `add` and `sub` instructions share opcode `0x33` and `funct3=000`; the `funct7` field distinguishes them.

### 7.1 Worked example: encode `add x8,x6,x7`

| Field and range | Decimal value | Fixed-width binary | Meaning |
|---|---:|---|---|
| funct7 [31:25] | 0 | 0000000 | ADD operation selector |
| rs2 [24:20] | 7 | 00111 | x7 |
| rs1 [19:15] | 6 | 00110 | x6 |
| funct3 [14:12] | 0 | 000 | ADD/SUB family selector |
| rd [11:7] | 8 | 01000 | x8 |
| opcode [6:0] | 51 | 0110011 | Register-register class |

Concatenate the fields from high to low:

```text
0000000 00111 00110 000 01000 0110011
0000 0000 0111 0011 0000 0100 0011 0011
   0    0    7    3    0    4    3    3
```

The instruction is `0x00730433`. The numerical cross-check is:

```
(0 × 2^25) + (7 × 2^20) + (6 × 2^15)
+ (0 × 2^12) + (8 × 2^7) + 0x33
= 0x00700000 + 0x00030000 + 0x00000400 + 0x00000033
= 0x00730433
```

If x6=7 and x7=3, the expected result is x8=10 (`0x0000000A`), and PC advances by four. Neither source register changes. The encoding contains register numbers, not 7 and 3 as stored data values (rs2 happens to be register number 7). This is the same architectural result discussed in lesson 04.

### 7.2 Worked example: decode `0x40730433`

Convert it to binary: `0100 0000 0111 0011 0000 0100 0011 0011`. Start with the opcode and function fields rather than assuming it is ADD.

| Bit range | Extracted binary | Value | Meaning |
|---|---|---:|---|
| [6:0] | 0110011 | 51 | R class |
| [14:12] | 000 | 0 | ADD/SUB selector |
| [31:25] | 0100000 | 32 | SUB selector |
| [11:7] | 01000 | 8 | rd=x8 |
| [19:15] | 00110 | 6 | rs1=x6 |
| [24:20] | 00111 | 7 | rs2=x7 |

Decoded instruction: `sub x8,x6,x7`. With x6=7 and x7=3, x8 becomes 4. Changing only bit 30 of the earlier ADD encoding changes the selected operation in this case. It is not a general rule that changing that bit always changes addition to subtraction.

## 8. I-type: register-immediate operations and loads

In the two I-type examples used here, the high 12 bits represent a signed immediate; there is no independent `rs2` field. The opcode distinguishes an arithmetic-immediate operation from a load, and the function field identifies the relevant variant.

### 8.1 Worked example: encode `addi x10,x8,-1`

The immediate is −1. Since 2^12=4096, the unsigned pattern is 4096−1=4095=`0xFFF`.

| Field | Binary | Numerical contribution |
|---|---|---|
| imm[11:0] | 111111111111 | 0xFFF00000 |
| rs1=x8 | 01000 | 0x00040000 |
| funct3 | 000 | 0x00000000 |
| rd=x10 | 01010 | 0x00000500 |
| opcode | 0010011 | 0x00000013 |

Concatenate: `111111111111 01000 000 01010 0010011`. Regroup into nibbles: `1111 1111 1111 0100 0000 0101 0001 0011`.

```
0xFFF × 2^20 + 8 × 2^15 + 10 × 2^7 + 0x13
= 0xFFF00000 + 0x00040000 + 0x00000500 + 0x00000013
= 0xFFF40513
```

Decode in reverse: opcode `0x13`, funct3 `000`, rd=10, rs1=8, unsigned immediate `0xFFF`. Since bit 11 of that immediate is one, its signed value is 4095−4096=−1. Sign extend to 32 bits: `0xFFFFFFFF`.

With x8=10, the ALU computes 10+(−1)=9, equivalently the low 32 bits of `0x0000000A + 0xFFFFFFFF`. Expected x10=`0x00000009`, PC=`PC+4`. No general condition flags are written.

### 8.2 Worked example: decode a load, `0x0082A403`

Read the major opcode `0x03`, funct3 `010`, rs1=5, rd=8 and immediate `0x008` (+8). This is `lw x8,8(x5)`.

Assume x5=`0x1000` and `M32[0x1008]=42`. The ALU calculates the effective byte address `0x1000+8=0x1008`. The memory interface supplies the 32-bit word; writeback puts 42 (`0x0000002A`) in x8. The load does not replace x5 with the address and does not alter the memory word. `lw` uses I-type because it needs a base register, destination register and signed displacement. Lesson 07 covers effective addresses in depth.

## 9. S-type: stores and split immediates

A store reads a base register and a data register. It needs no register destination. The encoding therefore uses bits [11:7] for part of the displacement rather than `rd`.

### 9.1 Worked example: encode `sw x8,8(x5)`

The signed offset 8 in twelve bits is `000000001000`. Split it into its upper seven bits (`0000000`) and lower five bits (`01000`).

| Field | Binary | Contribution |
|---|---|---|
| imm[11:5] | 0000000 | 0x00000000 |
| rs2=x8 | 01000 | 0x00800000 |
| rs1=x5 | 00101 | 0x00028000 |
| funct3 | 010 | 0x00002000 |
| imm[4:0] | 01000 | 0x00000400 |
| opcode | 0100011 | 0x00000023 |

Concatenate: `0000000 01000 00101 010 01000 0100011` = `0x0082A423`.

To decode, combine the extracted high and low fields:

```
unsigned_imm12 = high7 × 2^5 + low5
               = 0 × 32 + 8 = 8
signed_imm12   = +8
```

If x5=`0x1000` and x8=42, the expected state update is `M32[0x1008] ← 42`, PC advances by four, and no register is written. The store's data source x8 is distinct from the address produced by the ALU.

### 9.2 Negative split immediate: `sw x8,-4(x5)`

The valid 12-bit signed value −4 is encoded as `4096−4=4092=0xFFC`, or `1111111 11100` after splitting. The upper field is 127 and the lower field is 28. They produce `0xFE82AE23` when combined with the same register indices, funct3 and opcode. Decode by recombining `127×32+28=4092`, then subtract 4096 to recover −4. If x5=`0x100C`, the address is `0x1008`. Sign extending each fragment separately would be incorrect; reconstruct first, sign extend second.

## 10. B-type: conditional branch displacement

A conditional branch compares register contents and selects the next PC. It has no `rd`. The encoded immediate represents a signed displacement **in bytes relative to the branch instruction's current PC**, not a word count, an absolute address or a displacement relative to PC+4.

### 10.1 Why the bits are rearranged

The displacement is always even, so bit 0 is implicit zero and does not require an encoded bit. The other bits are placed in the instruction as follows:

```text
Immediate bit(s)      Instruction bit(s)
      12                    31
      11                     7
      10:5                  30:25
       4:1                  11:8
       0                    implicit 0

Reconstruct in this order: i12 i11 i10:5 i4:1 0
```

This reuses many field positions of the S-format while retaining the sign bit in bit 31. The encoding helps reduce immediate-selection complexity; it does not imply that all CPUs have an identical decoder implementation. Notice that bit 7 maps to immediate bit 11, not bit 0.

The reconstructed unsigned value is:

```
u = i12 × 4096 + i11 × 2048 + i10:5 × 32 + i4:1 × 2
signed_offset = u - 8192 if i12 = 1, otherwise u
```

Valid encodable offsets range from −4096 through +4094 bytes in increments of two. In the base-only model, a taken target must additionally be divisible by four. From a four-byte-aligned PC the largest positive aligned displacement is +4092. A taken misaligned target causes an instruction-address-misaligned exception in this model; an untaken conditional branch does not raise that exception merely because its target is misaligned. Our exercises use aligned targets and do not perform exception experiments.

### 10.2 Worked example: encode `beq x9,x0,skip`

Assume the branch is at `P+20` and label `skip` is at `P+28`. The displacement is `(P+28)−(P+20)=+8` bytes, not +4. The 13-bit pattern is `0000000001000`. The four stored immediate fields are i12=0, i11=0, i10:5=`000000`, i4:1=`0100`.

| Field | Binary | Contribution |
|---|---|---|
| i12 | 0 | 0x00000000 |
| i10:5 | 000000 | 0x00000000 |
| rs2=x0 | 00000 | 0x00000000 |
| rs1=x9 | 01001 | 0x00048000 |
| funct3 | 000 | 0x00000000 |
| i4:1 | 0100 | 0x00000400 |
| i11 | 0 | 0x00000000 |
| opcode | 1100011 | 0x00000063 |

Concatenation: `0 000000 00000 01001 000 0100 0 1100011` = `0x00048463`. Decode the displacement: `0×4096+0×2048+0×32+4×2=8`.

| Register condition | Decision | Expected next PC |
|---|---|---|
| x9=0 | Taken | P+20+8 = P+28 |
| x9=1 | Not taken | P+20+4 = P+24 |

For `P=0`, the branch PC is `0x14`, the target is `0x1C`, and the fall-through is `0x18`. No destination register is written. RV32I BEQ compares the operands directly; it does not require a saved zero flag.

### 10.3 Worked backward branch: `bne x9,x0,back` with −4 displacement

Assume the current PC is `0x20` and `back` is at `0x1C`. Offset = 28−32=−4 bytes. Encode −4 as the 13-bit value `8192−4=8188=0x1FFC` (`1111111111100`). The fields are i12=1, i11=1, i10:5=`111111` (63), i4:1=`1110` (14), bit 0=0. The encoding is `0xFE049EE3`.

Decode the immediate from the stored fields:

```
u = 4096 + 2048 + 63 × 32 + 14 × 2
  = 4096 + 2048 + 2016 + 28
  = 8188
signed_offset = 8188 - 8192 = -4
```

If x9 is nonzero, the next PC is `0x20−4=0x1C`; otherwise it is `0x24`. Treating 8188 as a positive displacement would send execution to the wrong address. No loop needs to be executed to verify the encoding or predict this one transition.

## 11. U-type and J-type: awareness only

U-type uses a high immediate field in bits [31:12], a destination field and opcode. For example, LUI places the encoded upper immediate in the register with the low twelve bits zero; AUIPC uses a PC-relative computation. J-type (for JAL) rearranges the bits of a wider PC-relative displacement and includes a destination register to receive the return address. JALR instead uses I-type. These formats solve different representation needs; this does not mean that every instruction with an immediate has the same interpretation. No manual U/J encoding or decoding is required for this lesson.

## 12. Machine-code words and memory byte order

In the selected configuration, the lowest-addressed byte of a 32-bit instruction word contains bits [7:0]. Its four bytes are stored from least significant to most significant. For `0x00730433`, split the numerical word into `00 73 04 33` from most to least significant, then order the bytes by increasing address.

| Address | Stored byte | Word bit positions |
|---|---|---|
| P | 33 | [7:0] |
| P+1 | 04 | [15:8] |
| P+2 | 73 | [23:16] |
| P+3 | 00 | [31:24] |

To reconstruct a word from bytes b0 through b3 at increasing addresses, compute `b0 + b1×256 + b2×256² + b3×256³`. For the example, `0x33 + 0x04×256 + 0x73×65536 + 0x00×16777216 = 0x00730433`.

| Numerical word | Bytes in increasing address order |
|---|---|
| 0x00730433 | 33 04 73 00 |
| 0xFFF40513 | 13 05 F4 FF |
| 0x0082A423 | 23 A4 82 00 |
| 0x00048463 | 63 84 04 00 |
| 0xFE049EE3 | E3 9E 04 FE |

Byte order does not reverse individual bits in a byte. Keep bit-position diagrams of the numerical word separate from memory-address diagrams. RISC-V instruction encoding uses little-endian instruction parcels; do not infer arbitrary data-memory endianness solely from instruction layout. A disassembly view may show the word or bytes; check which representation the tool displays.

## 13. How the CPU uses the fields

```text
PC -> instruction read -> instruction word
                              |
                  +-----------+-----------+
                  |                       |
            opcode/function           operand fields
                  |                       |
             decoder/control       register file / immediate generator
                  |                       |
                  +-------- controls ----> datapath (ALU, compare, memory)
                                          |
                                     writeback / next-PC selection
```

This is a conceptual organization. The control logic identifies the operation using opcode and applicable function fields. In parallel, the operand fields can select register read ports and the immediate generator can extract the necessary bits. The control signals select arithmetic inputs, enable or disable memory operations, choose the register writeback source when needed and select the next PC. The encoded fields are an ISA contract; the physical decoder implementation is not prescribed by the field chart.

For ADDI, the immediate generator produces a sign-extended operand. For SW, the data read from rs2 goes to memory while the reconstructed displacement participates in address calculation. For BEQ, the register comparison decides whether to use the current PC plus the reconstructed displacement or the sequential PC+4. The output of an ALU does not automatically imply a register write. The decoder and write enables determine which updates are permitted.

## 14. Guided practice: read before executing

### Activity A — decode a word with the four-column worksheet

Given `0x0082A423`:

1. Expand to eight nibbles, then 32 bits; label [31:0].
2. Extract [6:0], identify the format, and inspect the required function fields.
3. Fill a row for every field, including both immediate pieces.
4. Reconstruct the signed displacement; identify each register's role.
5. Write the assembly instruction and its expected state changes with x5=`0x1000`, x8=42, and PC=`0x10`.
6. Re-encode it and compare all 32 bits with the original.

Use the following worksheet for any fresh example. Copy it into `learning-notes.md` and complete it before comparing with the key.

| Bit range | Binary | Value | Meaning |
|---|---|---|---|
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |

**Check:** S-format SW, offset +8, x5 base, x8 stored data, `M32[0x1008] ← 42`, next PC=`0x14`, no register destination. The complete field solution appears in §9.1. Verify that you did not read bits [11:7] as rd.

### Activity B — independent encoding and decoding with a supplied chart

Encode the following by hand. Use a calculator only after completing the field extraction/placement. For the branch, calculate the displacement from the specified PC.

| ID | Instruction | Context |
|---|---|---|
| E1 | `xor x12,x6,x7` | R-type logical operation |
| E2 | `addi x11,x0,-8` | I-type signed immediate |
| E3 | `sw x11,-8(x5)` | S-type split negative displacement |
| E4 | `bne x11,x0,target` | PC=0x40; target=0x50 |

Now decode these **different** words by hand:

| ID | Machine word | Context for interpretation |
|---|---|---|
| D1 | 0x007374B3 | x6=10, x7=6 |
| D2 | 0xFFC2A503 | x5=0x100C; M32[0x1008]=55 |
| D3 | 0x00A2A623 | x5=0x1000; x10=55 |
| D4 | 0xFE050CE3 | PC=0x40; x10=0 |

Keep the initial answers unchanged and use the answer key later. For each decode, state the operation, operands, signed displacement if any, expected architectural updates and next PC (if no PC is supplied, use P as the current instruction address). For E1–E4, also state the four bytes in increasing memory-address order.

### Activity C — optional independent assembler comparison using Ripes

You can satisfy this lesson's comparison requirement using the answer key if Ripes is unavailable. The assessed simulator work remains in `Labs/` and `Projects/`. This activity only compares encodings; it does not require you to write a complete program or execute instructions against uninitialized memory.

1. Use your authorized local educational environment and the already approved Ripes installation, if available. Record the actual tool version, selected RV32 single-cycle model and disabled optional extensions.
2. Enter the supplied fixture exactly into the assembly editor. It is synthetic, with no system calls, external data or hardware access.

```asm
add x8,x6,x7
addi x10,x8,-1
sw x8,8(x5)
beq x9,x0,skip
addi x0,x0,0
skip:
addi x0,x0,0
```

3. Inspect the assembled instruction listing/disassembly. Do not run or step this encoding-only fixture: x5 is not initialized to a valid synthetic data address in this listing. The final two ADDIs are explicit no-effect register operations; the branch skips one when taken.
4. Find the first four instruction addresses and compare their words with `0x00730433`, `0xFFF40513`, `0x0082A423`, and `0x00048463`. The branch displacement is +8 regardless of the program's actual entry address in this fixture. Check any byte display using §12.
5. If the tool uses different mnemonics or register aliases, compare the underlying words. If an encoding differs, verify the instruction text, enabled ISA extensions, label position and presentation (bytes versus word). Do not edit the original prediction to hide a mismatch.
6. Record the predicted word, actual displayed word, evidence path and any discrepancy. If the tool or relevant display is unavailable, record `U — unavailable` with the reason; use the independent answer key instead. Do not claim an observation without running the comparison.

| Instruction / address | Predicted encoding (D) | Displayed encoding (O or U) | Evidence / first discrepancy |
|---|---|---|---|
| ADD | 0x00730433 | Pending | |
| ADDI | 0xFFF40513 | Pending | |
| SW | 0x0082A423 | Pending | |
| BEQ | 0x00048463 | Pending | |

D means derived; O means actually observed with evidence; U means unavailable, unverified or unknown with a reason. Synthetic fixtures are not measured outputs. Use the module's established evidence labels for your records.

## 15. Engineering applications and trade-offs

| Design choice | Benefit | Limitation / engineering implication |
|---|---|---|
| Fixed 32-bit base instructions | Regular instruction boundaries simplify some fetch/decode operations | Not every operation or large constant fits in one instruction; code density may differ from variable-length designs |
| Stable register field positions | Supports regular register selection across formats | Immediate fields may need rearrangement to fit the remaining bits |
| Limited immediate width | Fits common small constants/displacements compactly | Large constants or distant control transfers may require other instructions or sequences |
| Implicit zero bit for B displacement | Represents more byte displacement range without storing bit 0 | Requires even offsets; base-only taken targets also need four-byte alignment |
| Optional extensions | Can improve capability and code density for suitable workloads | Software must target features supported by the processor and execution environment |

No single choice guarantees superior performance. Decoder complexity, cache behavior, compiler decisions and workload characteristics also matter.

**Software and backend engineering:** when a compiled binary fails with an illegal-instruction error, check its intended ISA and enabled extensions, binary format, runtime environment and actual instruction bytes. An unsupported extension or wrong architecture is one possible cause, not the only one. Never treat every unrecognized word as proof of hardware damage.

**Data engineering and DevOps:** container images and native libraries must contain binaries suitable for their deployment architecture. Matching byte width or an image tag alone does not establish ISA/ABI compatibility. The detailed deployment and platform checks occur in later modules.

**ML and AI infrastructure:** CPU kernels used in tokenization, preprocessing and model-serving applications can be compiled for specific CPU features. Understand the difference between an encoded CPU instruction and a model weight or token; both may be binary data but have different roles. Choosing a compatible build is a prerequisite to benchmarking, not evidence of its speed. GPU instruction encoding, vector kernels and accelerator deployment are deferred.

## 16. Common mistakes and systematic troubleshooting

| Mistake | Correct reasoning |
|---|---|
| Opcode uniquely identifies every operation | Use relevant function fields as well as the major opcode |
| Register number is the operand value | The index selects a register; its contents are separate state |
| Omit leading zero bits when extracting | Preserve full 32-bit word and required field widths |
| Decode all bits [11:7] as rd | They represent different fields in S/B formats |
| Treat 0xFFF as +4095 in ADDI | It is a 12-bit signed immediate: −1 |
| Sign extend each piece of a split immediate | Reassemble the complete immediate, then sign extend |
| Treat branch field as a word count | Reconstruct the signed byte displacement including implicit bit 0 |
| Use PC+4 as branch base | Use the current branch PC |
| Assume any even B target is valid in base RV32I | Taken targets need four-byte alignment in this model |
| Reverse bits instead of bytes | Read word bit positions separately from little-endian memory byte order |
| Infer a universal format from this chart | Other ISAs and extensions have different encoding rules |
| Report a predicted result as a simulator observation | Keep derived calculations and recorded observations separate |

When an answer is wrong, locate the first divergence: representation → opcode → format → function fields → register indices → reconstructed immediate → signed interpretation → effect on PC/registers/memory. Re-encode the decoded instruction to check that every bit matches. If an opcode or function combination is outside the supplied subset, record that fact and consult an appropriate specification rather than inventing an interpretation.

## 17. Knowledge assessment and answer keys

Attempt the following before opening the solutions. Answer in complete reasoning, not just isolated terms.

1. Why can ADD and SUB have identical opcode and funct3? What distinguishes them here?
2. Why does an I-type ADDI not need a second source register index?
3. Explain why the two S-format immediate pieces must be combined before sign extension.
4. What is the largest positive signed 12-bit immediate? Can ADDI directly encode +2048 as a signed immediate?
5. A B-type instruction is at `0x100`, and its target is `0xF8`. Find the displacement and its 13-bit unsigned pattern. Is it aligned?
6. Distinguish the largest encodable positive B displacement and the largest positive displacement to a four-byte-aligned target from an aligned PC.
7. Bytes `13 05 F4 FF` are listed in increasing address order. Reconstruct and decode the instruction.
8. Can a valid instruction with rd=x0 change x0? Does the lack of a general RV32I flag register prevent BEQ from branching?
9. Why is `0x0082A423` not an instruction writing to x8 even though bits [11:7] equal eight?
10. Name one benefit and one cost of fixed-width base encoding. Why would an encoding valid in a different ISA not necessarily mean the same thing here?

<details>
<summary>Answer key — Activity B, encoding</summary>

| ID | Encoded word | Bytes, low address first | Reasoning |
|---|---|---|---|
| E1 | 0x00734633 | 33 46 73 00 | funct7=0, rs2=7, rs1=6, funct3=4, rd=12, opcode=0x33 |
| E2 | 0xFF800593 | 93 05 80 FF | imm12=0xFF8 (−8), rs1=0, rd=11, funct3=0, opcode=0x13 |
| E3 | 0xFEB2AC23 | 23 AC B2 FE | imm12=0xFF8; high7=127, low5=24; rs2=11, rs1=5, funct3=2 |
| E4 | 0x00059863 | 63 98 05 00 | +16; i4:1=8, other displacement fields zero, rs1=11, rs2=0, funct3=1 |

E2's immediate is 4096−8=4088. E3 uses the same reconstructed immediate, split between the two S fields. E4's displacement is 0x50−0x40=16, not 12.

</details>

<details>
<summary>Answer key — Activity B, decoding</summary>

| ID | Decoded instruction | Expected state effect |
|---|---|---|
| D1 | `and x9,x6,x7` | x9=2, since 1010 AND 0110 = 0010; next PC=P+4 |
| D2 | `lw x10,-4(x5)` | x10=55; address 0x100C−4=0x1008; next PC=P+4 |
| D3 | `sw x10,12(x5)` | M32[0x100C]←55; no register write; next PC=P+4 |
| D4 | `beq x10,x0,target` | offset −8; branch taken, next PC=0x38; no register write |

D1: opcode 0x33, funct3=7, funct7=0, rd=9, rs1=6, rs2=7. D2: opcode 0x03, funct3=2, rd=10, rs1=5, imm12=0xFFC. D3: opcode 0x23, funct3=2, rs2=10, rs1=5, high7=0, low5=12. D4: opcode 0x63, funct3=0, rs1=10, rs2=0, i12=1, i11=1, i10:5=63, i4:1=12; unsigned displacement=4096+2048+2016+24=8184; signed displacement=8184−8192=−8.

</details>

<details>
<summary>Answer key — knowledge assessment</summary>

1. The opcode identifies the register-register class; funct3=000 narrows the operation and funct7 selects ADD (`0000000`) or SUB (`0100000`).
2. One operand is read from rs1; the other is a constant encoded in the immediate field. The destination index selects the register to write.
3. Only the complete 12-bit pattern has the intended sign bit and numerical meaning. The upper and lower pieces have different place values and are not separate signed operands.
4. +2047. +2048 is outside the signed 12-bit range; the bit pattern `0x800` means −2048 in ADDI, not +2048.
5. `0xF8−0x100=−8`; `8192−8=8184=0x1FF8`. Both PC and target are divisible by four.
6. +4094 is the maximum encodable positive even offset, but +4092 is the maximum positive offset to a four-byte-aligned target from an aligned PC.
7. Reorder bytes into numerical word `0xFFF40513`. Opcode 0x13, funct3=000, rs1=8, rd=10, signed imm=−1: `addi x10,x8,-1`.
8. x0 always reads zero and discards writes. BEQ compares source operands directly, so it needs no saved condition flag.
9. This is S-type SW. Bits [11:7] are the low five immediate bits (8), not rd. The register x8 is encoded in rs2 and provides store data.
10. Fixed width can make instruction boundaries and fields regular, but finite field widths constrain constants and may increase code size in some cases. The ISA determines the meaning of an encoding, so another ISA can interpret the same bits differently or reject them.

</details>

## 18. Mastery gate and remediation

Use the module's 0/1/2 scale: 0 = cannot explain or perform; 1 = correct with guidance; 2 = independently correct with reasoning. An answer key is a checking mechanism, not evidence of independent mastery. All core competencies below must reach 2. Use a fresh attempt with changed registers or immediates after any remediation rather than repeating a memorized answer.

| Core competency | Evidence required for score 2 | If not yet mastered |
|---|---|---|
| Operation vs operand vs register content | Explain each and show why major opcode alone is insufficient | Revisit §§4, 6 and compare ADD/SUB |
| Bit-field extraction and construction | Correct widths, bit positions and complete 32-bit word | Revisit §5 and module 02 |
| R-type | Encode and decode a fresh R example with correct functions/registers | Revisit §7 |
| I-type | Encode and decode a fresh I example, including negative immediate | Revisit §8 |
| S-type | Encode and decode a fresh S example, recombine and sign extend, identify no rd | Revisit §9 |
| B-type | Encode and decode a fresh B example, calculate taken/fall-through PC and alignment | Revisit §10 |
| Byte order | Convert a word to four bytes and reconstruct it correctly | Revisit §12 and module 02 |
| Context and evidence | Explain ISA-specific format, distinguish prediction from actual observation | Revisit §§3, 13–14 |

For the roadmap-required fresh-format check, use the distinct D1–D4 questions in Activity B without the key or another unseen equivalent if you already saw the key; all four must be correct. Independently encode E1–E4 or fresh replacements and verify using the key or an assembler. Be able to explain the sign-extension and byte-order rules without prompts. A missing required competency cannot be compensated for by an average score. Safety and evidence-integrity vetoes remain in force.

Record one annotated field diagram, one worked calculation, one independently attempted problem and corrected solution, one limitation, and one downstream connection in `learning-notes.md`. Include evidence paths for tool observations or U with reason. Record any mistake, the first divergence, the corrected reasoning and the outcome of a new test. Do not mark this gate complete until you have actually completed the work.

## 19. Summary and handoff

Machine code is an ISA-defined bit pattern. An opcode identifies a class, function fields distinguish operations and operand fields identify registers or immediate information. In the RV32I subset, R uses register operands, I uses a signed immediate for the selected arithmetic/load examples, S splits a store displacement, and B rearranges a signed even PC-relative displacement. Decode the opcode first, preserve bit widths, reconstruct immediates before sign extension, and keep numerical words separate from their byte order in memory. These principles explain how the decoder supplies control and operand information to the datapath.

**Next lesson:** [06-load-store-arithmetic-logic-and-branch-instructions.md](06-load-store-arithmetic-logic-and-branch-instructions.md) — connect these encodings to the functional effects of the instruction categories and further architectural state transitions. Advance only after independent mastery of the current lesson's core skills.
