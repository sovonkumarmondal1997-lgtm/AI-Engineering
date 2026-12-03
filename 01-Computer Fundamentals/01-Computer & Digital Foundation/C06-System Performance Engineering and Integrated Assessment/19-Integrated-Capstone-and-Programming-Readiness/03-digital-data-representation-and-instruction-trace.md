# 03 — Digital Data Representation and Instruction Trace

**Parent discipline:** `01-Computer Fundamentals/`  
**Parent stage:** `01-Computer & Digital Foundation/` (Stage 0)  
**Parent category:** `C06-System Performance Engineering and Integrated Assessment/`  
**Module:** `19-Integrated-Capstone-and-Programming-Readiness/`  
**Previous file:** `02-hardware-and-operating-system-inventory.md`  
**Next numbered file:** `04-system-architecture-and-memory-hierarchy-diagram.md`

---

## 1. Purpose and learning outcomes

In the previous activity, you investigated the resources and processor architecture visible to an operating system. In this activity, you will investigate what those resources represent and how a processor transforms represented values. Rather than measure your machine's speed, you will use arithmetic, truth tables and a controlled instruction trace to establish a coherent mental model of computation.

Consider a program that adds two quantities. The mathematical problem is simply `7 + 5 = 12`. To a CPU, however, the computation involves encoded instructions, bit patterns, register operands, an arithmetic operation and a destination for the result. The operating system and runtime provide the context in which the program executes; they are not the circuitry that performs the addition.

By completing this lesson, you should be able to:

- Convert small nonnegative decimal values to binary and hexadecimal and reverse the conversions.
- Interpret the same fixed-width pattern as an unsigned integer or a two's-complement signed integer; recognize representable ranges and overflow.
- Explain how ASCII-compatible UTF-8 represents text and why byte count need not equal character count.
- Connect XOR and AND truth tables, binary addition, the ALU and register state.
- Distinguish a memory address from the data stored at that address, and byte order from bit representation.
- Explain the program counter (PC), register operands, instruction decoding and the architectural effects of load, add and store instructions.
- Trace the supplied RISC-V RV32I sequence one instruction at a time, documenting all relevant register, memory and PC changes.
- Explain why architectural state transitions do not reveal exact physical data movement, cache behavior or execution time.
- Produce independent calculations and a reproducible paper trace suitable for the capstone portfolio.

**Scope:** focused revision and integrated reasoning. You will read three supplied assembly mnemonics; you are not required to write assembly or Python programs, install an assembler, use a debugger, inspect physical memory, simulate a pipeline or benchmark a CPU. This activity works on paper, regardless of your workstation's ISA. A paper trace is valid evidence of architectural reasoning but not actual machine execution.

## 2. Prerequisites and cross-module integration

Review the relevant concepts from these upstream modules rather than repeating all their lessons. The module paths identify the curriculum topics to revisit.

| Upstream module | Focused revision | Use in this lesson |
|---|---|---|
| `02-Number-Systems-and-Digital-Data-Representation/` | Bits, bytes, powers of two, base conversions, signed integers, encoding and byte order | Interpret and transform values without confusing their representations |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | Truth tables, half/full adders, ALU, registers and datapaths | Connect Boolean logic to arithmetic and state |
| `04-CPU-Organization-and-Instruction-Execution/` | PC, ISA, operands, addressing, fetch/decode/execute, load/store, pipelining awareness | Trace architectural effects correctly |
| `05-Memory-Architecture-and-Hierarchy/` | Addressability, alignment, registers/cache/RAM/storage | Locate the word and distinguish logical memory from physical components |
| `12-Programs-Languages-and-Runtime-Foundations/` | Source, assembly, machine code, interpreter, loader and runtime | Explain how a high-level intention can become machine operations |
| `08-Operating-Systems-and-Process-Management/` and `09-Operating-System-Memory-Management/` | Process context, scheduling, virtual addresses and permissions | Recognize why a paper address is not an authorization to read actual memory |
| `10-Filesystems-Files-and-Data-Formats/` | Bytes, encoding and file content | Connect encoding to subsequent file-integrity investigation |
| `00-Stage-0-Overview/` and Module 19 files 01–02 | Safe lab scope, evidence labels, hardware/OS inventory | Keep reasoning separate from observed system capabilities |

### 2.1 Prerequisite diagnostic

Before reading further, attempt these questions without notes. The purpose is to identify gaps, not to award a final stage score.

1. How many distinct patterns can three bits represent? How many bits are in a byte?
2. What is the decimal value of `1010` when interpreted as an unsigned binary numeral?
3. What is the output of XOR when both inputs are 1? What is the output of AND?
4. Is a register the same thing as a location in a disk file?
5. What does the PC describe? Does its value identify the data currently stored in an arithmetic operand register?
6. What is the difference between an instruction set and a particular CPU design?
7. If a program prints a correct answer, does that establish the exact number of cycles taken by a particular ADD instruction?

Check: 8 patterns; 8 bits per byte; 10; XOR 0 and AND 1; no; PC describes instruction location in the architectural model, not an operand value; ISA defines the software-visible instruction contract while the microarchitecture implements it; no. If you cannot explain why an answer is correct, revise the matching upstream module, then try a new example. Do not treat recognition of these answers as mastery.

### 2.2 Learning sequence

Proceed from representation to operation to state: base conversion → signed interpretation → text encoding → logic and addition → memory addresses and instruction semantics → guided trace → independent trace → evidence and review. Keep your earlier inventory nearby, but do not infer that your computer executes RV32I merely because it has a CPU.

## 3. Bits, bytes and numerical representation

### 3.1 The pattern and its meaning are different

A bit is a binary digit, conventionally written 0 or 1. Hardware can encode binary states using distinguishable physical conditions, such as voltage ranges in a circuit. A bit is the logical abstraction, not a universal description of a particular voltage. Eight bits form one byte in the environments considered here. Four bits are often called a nibble.

A sequence of bits is not inherently a signed number, a character, an instruction or an address. Its interpretation depends on the agreed representation and the context in which it is consumed. Think of the label on a container: the same printed number can be a quantity, a product ID or a location identifier. In digital systems the underlying bits may remain identical even when the interpretation changes.

```text
Physical implementation (signals or stored states)
                    |
                    v
              logical bit pattern
                 01000001
       _____________|________________
      |             |                |
 unsigned byte   UTF-8 byte       other format
      65             A           format-dependent
```

This distinction is essential for file parsers, binary formats, network protocols, programming data types and later ML data pipelines. A wrong interpretation can produce a plausible but incorrect number without changing the original bytes.

### 3.2 Width and number of possible patterns

For a field of `n` bits, where each bit may independently be 0 or 1:

`Number of patterns = 2^n`

For unsigned integers, the representable range is `0` through `2^n - 1`. The subtraction of one is necessary because zero occupies a pattern.

| Width | Number of patterns | Unsigned range | Size (when expressed as whole bytes) |
|---:|---:|---|---:|
| 4 bits | 16 | 0–15 | Half a byte |
| 8 bits | 256 | 0–255 | 1 byte |
| 16 bits | 65,536 | 0–65,535 | 2 bytes |
| 32 bits | 4,294,967,296 | 0–4,294,967,295 | 4 bytes |

The table describes fixed-width fields, not the memory consumption of an arbitrary programming-language object. A runtime may add metadata, alignment or other overhead. More bits provide more possible patterns, but usually require more raw storage for the field. The arithmetic in this lesson assumes ordinary binary integer representation unless otherwise specified.

### 3.3 Positional number systems

A positional number system assigns each digit a value based on the base and its position. For a nonnegative integer with digits `d_i` and base `b`:

`Value = sum of (d_i × b^i), for positions i = 0 through k-1`

Here `k` is the number of digits and position zero is the rightmost digit. Each digit must be in the range zero through `b-1`. The result is an integer; the choice of base changes the notation, not its value.

| System | Base | Digits | Typical use |
|---|---:|---|---|
| Decimal | 10 | 0–9 | Human-readable counts and quantities |
| Binary | 2 | 0, 1 | Bit patterns, logic, fixed-width representation |
| Hexadecimal | 16 | 0–9, A–F | Compact representation of bits, bytes and addresses |

Hexadecimal digits A through F correspond to decimal values 10 through 15. `0x` indicates hexadecimal in the notation used here; `0b` indicates binary. These prefixes are notation, not bits stored as part of the numeral.

For eight bits, the position weights are:

```text
Position:    7    6    5    4    3    2    1    0
Weight:    128   64   32   16    8    4    2    1
```

### 3.4 Worked example: decimal 45 to binary and hexadecimal

**Goal:** represent the nonnegative integer 45 using an eight-bit unsigned field. First verify that 45 fits the range 0–255.

Subtract the largest usable powers of two:

| Weight | Remaining before choice | Bit | Remaining after choice |
|---:|---:|---:|---:|
| 128 | 45 | 0 | 45 |
| 64 | 45 | 0 | 45 |
| 32 | 45 | 1 | 13 |
| 16 | 13 | 0 | 13 |
| 8 | 13 | 1 | 5 |
| 4 | 5 | 1 | 1 |
| 2 | 1 | 0 | 1 |
| 1 | 1 | 1 | 0 |

Therefore:

`45 = 32 + 8 + 4 + 1 = 00101101₂`

To convert to hexadecimal, group bits from the right in groups of four:

```text
Binary:      0010  1101
Nibble:         2    13
Hex digit:      2     D
```

`00101101₂ = 0x2D`. Verify independently using hexadecimal place value: `2 × 16 + 13 × 1 = 45`.

Leading zeros preserve the stated width. Numerically `101101₂` is also 45, but it displays only six bits. A byte representation is deliberately written with eight bits to avoid ambiguity about width.

### 3.5 Reverse conversions and the nibble table

| Binary | Hex | Binary | Hex |
|---|---|---|---|
| 0000 | 0 | 1000 | 8 |
| 0001 | 1 | 1001 | 9 |
| 0010 | 2 | 1010 | A |
| 0011 | 3 | 1011 | B |
| 0100 | 4 | 1100 | C |
| 0101 | 5 | 1101 | D |
| 0110 | 6 | 1110 | E |
| 0111 | 7 | 1111 | F |

Example: `0xA6 = 1010 0110₂ = 10 × 16 + 6 = 166`. The binary check is `128 + 32 + 4 + 2 = 166`. One hex digit corresponds to four bits; a byte therefore takes two hex digits and a 32-bit word takes eight hex digits when fully displayed.

Example: decimal 26 is `16 + 8 + 2`, so its eight-bit pattern is `00011010`, and grouping `0001 1010` produces `0x1A`. Check `1 × 16 + 10 = 26`.

**Practice checkpoint:** use the place weights to represent 58 and use the nibble table to convert `0x73` to binary and decimal. Verify by reversing the conversion. Check only after trying: 58 = `00111010` = `0x3A`; `0x73` = `01110011` = 115.

## 4. Fixed-width signed integers and arithmetic limits

### 4.1 Unsigned versus two's-complement interpretation

Unsigned fields represent nonnegative values. Two's complement is a widely used fixed-width representation for signed integers, including negative values. Its signed range for `n` bits is:

`-2^(n-1)` through `2^(n-1) - 1`.

For eight bits this is −128 through +127, still using 256 distinct patterns. The leftmost bit has weight `-2^(n-1)` in the signed positional interpretation; other bit weights remain positive. It is not a separate sign attached to an ordinary unsigned magnitude.

An equivalent decoding method uses the unsigned value `U` of the same `n` bits:

- If the highest-order bit is 0, signed value `S = U`.
- If the highest-order bit is 1, `S = U - 2^n`.

| Eight-bit pattern | Hex | Unsigned value | Signed two's-complement value |
|---|---|---:|---:|
| 00000000 | 00 | 0 | 0 |
| 00000001 | 01 | 1 | 1 |
| 01111111 | 7F | 127 | 127 |
| 10000000 | 80 | 128 | −128 |
| 10000001 | 81 | 129 | −127 |
| 11111101 | FD | 253 | −3 |
| 11111111 | FF | 255 | −1 |

### 4.2 Worked example: interpret `11111101`

First calculate its unsigned value:

`128 + 64 + 32 + 16 + 8 + 4 + 1 = 253`.

The highest-order bit is 1 and the field is eight bits. Apply the signed formula:

`253 - 2^8 = 253 - 256 = -3`.

Check with signed place weights: `-128 + 64 + 32 + 16 + 8 + 4 + 1 = -3`. The same pattern represents 253 under unsigned interpretation and −3 under eight-bit two's complement. Under a text encoding, it might not represent a standalone valid character at all. Always identify both width and interpretation before decoding.

To encode −3 in eight bits, start from +3 (`00000011`), invert each bit (`11111100`), and add 1 (`11111101`). Equivalently use `2^8 - 3 = 253`. The method applies to a negative integer that fits the signed range. The most-negative value (−128) has no positive counterpart representable in signed eight bits; do not assume all negations fit.

### 4.3 Width changes the interpretation

`0x80` denotes 128 as a nonnegative hexadecimal numeral. As an eight-bit two's-complement pattern it is −128, but as the 16-bit pattern `0x0080` it is +128. Preserving −128 when expanding from 8 to 16 signed bits instead requires sign extension: `0xFF80`. Preserving unsigned 128 uses zero extension: `0x0080`.

The operation and the intended representation decide how widening is performed. Do not copy the sign bit into an unsigned field or assume every hex display describes a signed value.

### 4.4 Overflow versus carry

If an exact arithmetic answer cannot be represented in the intended field, it overflows that representation. For a simple fixed-width addition retaining only the low `n` bits, the stored pattern is the mathematical sum modulo `2^n`. Different language and hardware operations may specify wrapping, saturation, a trap, widening or other rules; check the contract rather than assuming one universal behavior.

Example A — unsigned 8-bit addition:

```text
  11111111   (255)
+ 00000001   (1)
-----------
1 00000000   (256, nine bits)
```

The low eight bits are zero; carry-out is 1. The exact unsigned result 256 exceeds 255. Under signed interpretation, the original operands were −1 and +1, so the low eight bits correctly represent zero.

Example B — signed 8-bit addition:

```text
  01111111   (+127)
+ 00000001   (+1)
-----------
  10000000   (−128 as signed 8-bit)
```

There is no carry beyond the eighth bit, but signed overflow occurs because +128 cannot be represented in signed eight bits. Carry-out alone is not a signed-overflow test.

In the RV32I ADD instruction used later, the architectural destination contains the low 32 bits of the addition; the instruction does not trap solely because the mathematical sum exceeds the signed or unsigned range. It does not set an arithmetic condition-code carry/overflow flag. Software may check overflow separately. This is a property of the specified operation, not a rule for every ISA or programming language.

### 4.5 Engineering relevance and trade-offs

Fixed-width arithmetic makes hardware and data layouts predictable, but range limits can cause errors in counters, lengths and numeric conversions. Choosing a wider representation can increase data footprint, and narrower representations can save memory only when the application tolerates their limits. The actual performance effect depends on implementation, memory layout and workload; it cannot be established from bit width alone.

A later AI workload may use different numerical formats to trade memory footprint for representable range and precision. Do not apply two's-complement integer decoding to floating-point encodings or assume every quantized model stores values as ordinary signed integers without metadata. Those formats and numerical behavior are outside this lesson's assessment scope.

## 5. Text as encoded bytes

### 5.1 Code point, encoding and byte sequence

Unicode assigns code points to textual elements. A code point is written, for example, `U+0041` for the Latin capital letter A. An encoding specifies how to represent Unicode scalar values as storage or transmission units. UTF-8 uses one to four bytes per scalar value and preserves the ASCII range as single-byte values. A user-perceived character can consist of multiple code points, such as a base letter followed by a combining mark.

```text
Text intention → Unicode code point(s) → UTF-8 encoder → bytes
Text display   ← Unicode code point(s) ← UTF-8 decoder ← bytes
```

A font renders the decoded text; it does not determine which UTF-8 byte sequence represents a given scalar value. A file format may additionally specify line endings, an encoding signature or other content. The examples here are the stated text alone, without a newline or byte-order mark.

### 5.2 Worked example: A and é

For `A`, code point U+0041 lies in the ASCII range. Its UTF-8 representation is one byte `0x41`, binary `01000001`, decimal 65. No additional byte is needed.

For precomposed `é`, code point U+00E9 is decimal `14 × 16 + 9 = 233`. It requires two UTF-8 bytes. The two-byte pattern contains five payload bits in the leading byte and six payload bits in the continuation byte:

```text
Template:      110xxxxx 10xxxxxx
U+00E9:           00011   101001  (11-bit payload split 5 + 6)
Encoded:       11000011 10101001
Hex:                 C3       A9
```

Decode by removing the prefix bits and combining the payload: `3 × 64 + 41 = 233`. This confirms U+00E9. The single byte E9 by itself is not a complete valid UTF-8 encoding of that letter.

| Text | Unicode code point(s) | UTF-8 bytes (hex) | Byte count |
|---|---|---|---:|
| A | U+0041 | 41 | 1 |
| é | U+00E9 | C3 A9 | 2 |
| Aé | U+0041 U+00E9 | 41 C3 A9 | 3 |
| e followed by combining acute accent | U+0065 U+0301 | 65 CC 81 | 3 |

The last example may look like the precomposed é on screen, but has two code points and three UTF-8 bytes. The byte sequence differs even if the visual text is equivalent. This matters when computing exact file hashes, comparing string encodings, determining storage requirements or processing multilingual data. Do not assume every visually identical string has identical bytes.

### 5.3 Worked byte-size estimate

Suppose a synthetic file contains exactly 1,000 repetitions of `Aé`, no separator, signature or newline, encoded as UTF-8. Each repetition requires `1 + 2 = 3` bytes.

`Payload bytes = number of repetitions × bytes per repetition = 1,000 × 3 = 3,000 bytes`.

`Payload bits = bytes × 8 = 24,000 bits`.

This is logical content size, not filesystem allocated size, compressed size, network packet size or runtime object footprint. Real file metadata and protocol overhead are separate. Use these distinctions in the later file and resource investigations.

### 5.4 Troubleshooting interpretation problems

If a text file looks corrupted, several explanations are possible: wrong decoder, incomplete byte sequence, different Unicode normalization, actual byte change or a display/font issue. Establish the expected encoding and compare authorized synthetic bytes first. Do not assume that a display problem proves data corruption. Do not convert or overwrite a unique original to test a hypothesis. At this stage, use supplied byte sequences on paper; live file verification belongs in component 05.

## 6. From Boolean logic to register arithmetic

### 6.1 Combinational logic and state

Combinational logic computes outputs from current inputs; a sequential circuit also depends on stored state. An adder is a combinational function, while a register retains a bit pattern between appropriate updates. In a conventional synchronous datapath, storage elements update according to control and clocking rules; not every combinational output is automatically committed to a register.

An arithmetic logic unit (ALU) implements arithmetic and logical operations, selected through control signals. The register file provides operand values and accepts results where the instruction calls for a register write. Memory operations may use an address calculation and a memory interface. This separation allows the same ALU to participate in both arithmetic and address formation.

### 6.2 Half adder — addition of two single bits

With no carry-in, add two bits `A` and `B`. The sum is the low output bit and the carry-out is the higher bit.

`Sum = A XOR B`

`Carry = A AND B`

| A | B | Sum | Carry | Arithmetic check `2 × Carry + Sum` |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 1 | 2 |

When both inputs are one, their sum is decimal 2, written `10₂`. The low bit is zero; the higher bit is one. A conceptual half adder exposes these two outputs.

```text
A ──┬── XOR ── Sum
B ──┘
A ──┬── AND ── Carry-out
B ──┘
```

The diagram represents logical connectivity, not a transistor circuit. Each gate receives A and B independently.

### 6.3 Multi-bit addition and carry propagation

For a column that also has a carry-in `C_in`, a full adder implements:

`Sum = A XOR B XOR C_in`

`Carry_out = (A AND B) OR ((A XOR B) AND C_in)`.

The identity `A + B + C_in = Sum + 2 × Carry_out` holds for every combination of the three single-bit inputs. A conceptual ripple-carry arrangement connects each carry-out to the next more significant column's carry-in. Real processor adders may use other structures to reduce propagation delay. The following arithmetic does not claim your physical ALU uses a particular design.

### 6.4 Worked example: 7 + 5

Use eight-bit patterns for readability. The exact answer fits in eight bits, whether interpreted as unsigned or signed positive integers.

```text
  00000111   7
+ 00000101   5
----------
  00001100   12
```

Work from least significant bit toward most significant bit:

| Bit position | A | B | Carry-in | Sum | Carry-out |
|---:|---:|---:|---:|---:|---:|
| 0 | 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 0 | 1 | 0 | 1 |
| 2 | 1 | 1 | 1 | 1 | 1 |
| 3 | 0 | 0 | 1 | 1 | 0 |
| 4 | 0 | 0 | 0 | 0 | 0 |
| 5 | 0 | 0 | 0 | 0 | 0 |
| 6 | 0 | 0 | 0 | 0 | 0 |
| 7 | 0 | 0 | 0 | 0 | 0 |

Read sum bits in reverse table order (7 down to 0): `00001100`. Check the decimal interpretation `8 + 4 = 12`. The 32-bit trace below uses the same small positive values widened to 32 bits, so the result is `0x0000000C`.

**Engineering trade-off:** a simple carry chain is easy to reason about but can have a long dependency path. Faster adder structures may use extra logic. No latency or energy measurement is implied by this truth table.

## 7. Memory addresses, words and byte order

### 7.1 Address versus contents

An address identifies a location in an address space. The value stored at that location is its contents. In the byte-addressed model used here, consecutive addresses identify consecutive bytes; a 32-bit word occupies four bytes. In another ISA, the term word may denote a different width. Here `word[100]` is shorthand for a 32-bit word beginning at byte address 100, not the hundredth element of an array of words.

```text
Byte address range      Abstract word contents (decimal)
100,101,102,103       → 7
104,105,106,107       → 5
108,109,110,111       → destination (initially unknown)
```

The address range 100–103 occupies four bytes, because both endpoints are included: `103 - 100 + 1 = 4`. The next nonoverlapping word begins at 104. All addresses are decimal unless explicitly prefixed with `0x`.

Alignment means that an address meets a boundary requirement. For natural four-byte alignment, `address mod 4 = 0` (the remainder of division by 4 is zero). Addresses 100, 104 and 108 satisfy this check. Address 102 does not. Actual behavior of misaligned memory operations can depend on the execution environment; avoid assuming every processor handles them identically.

### 7.2 Byte order is separate from bit representation

Consider the 32-bit integer pattern `0x12345678`. It consists of four bytes. For a hypothetical store beginning at address 200, two possible integer byte layouts are:

| Byte address | Little-endian | Big-endian |
|---:|---|---|
| 200 | 78 | 12 |
| 201 | 56 | 34 |
| 202 | 34 | 56 |
| 203 | 12 | 78 |

In little-endian integer storage, the least significant byte is at the lowest address; in big-endian integer storage, the most significant byte is at the lowest address. This is a difference in ordering the bytes of a multi-byte representation, not a reversal of bits within each byte. A correctly paired store and load using the same byte order can recover the same abstract 32-bit value. Byte order matters when interpreting raw memory dumps, binary data files and network formats.

Our RV32I trace uses abstract aligned word values. It does not specify a byte order because the load, add and store state transitions do not depend on inspecting the individual bytes. Do not use the little-endian example to silently assume the byte order of every RISC-V environment or every file. UTF-8 is already an ordered byte sequence and is not subject to reversing a multi-byte scalar's encoded bytes according to CPU endianness.

### 7.3 Address space versus actual physical storage

In an OS-managed process, addresses may be virtual and mapped through hardware and OS mechanisms. The OS controls mappings and permissions; cache and memory controllers influence physical servicing. An instruction can read a logically addressed word without necessarily accessing DRAM on that operation. A page fault may occur, and some are resolved without disk access. A logical store is not proof that a persistent file or physical disk changed.

The paper trace deliberately assumes permitted, mapped, accessible memory with no exceptions. The addresses shown are fictional; never attempt to inspect or alter actual memory at those addresses. They are not real addresses from your inventory. Memory hierarchy and protection will be integrated in the next component.

## 8. Instruction set, processor components and execution

### 8.1 ISA versus microarchitecture

An instruction set architecture (ISA) defines the software-visible operations and relevant architectural state, including how instructions interpret operands and update state. A microarchitecture is the design that implements that contract: datapaths, control logic, register storage, execution units, caches and other internal mechanisms. Multiple processors can implement the same ISA with different pipelines and performance.

For this lesson, use **RISC-V RV32I**, the base 32-bit integer instruction set, as a specified example. It has 32 integer registers `x0` through `x31`, with 32-bit integer register width. `x0` reads as zero; writes to it do not change that value. The PC identifies the current instruction address in this architectural model. The supplied four instructions are all 32-bit base instructions. No compressed instructions, branches, jumps, traps or interrupts are part of the trace.

This selection is independent of your actual machine's CPU. If the inventory reports x86-64 or Arm64, you still can reason about the given RV32I model, but must not infer binary compatibility. An ISA's register width also does not establish installed RAM, GPU memory or workload throughput.

### 8.2 Conceptual components and responsibilities

| Component | Responsibility in the simplified model |
|---|---|
| Program counter | Supplies the instruction address; advances to the next sequential address in this trace |
| Instruction fetch interface | Obtains instruction bits from the instruction address |
| Decode/control logic | Determines the operation, operand locations and update controls |
| Register file | Supplies stored operand patterns and receives register results |
| ALU | Computes arithmetic results and effective addresses in this conceptual datapath |
| Data memory interface | Reads or writes addressed data for load/store instructions |
| Writeback path | Delivers a register result, where applicable |

```text
PC ──────────────────────> PC + 4 (sequential rule)
 ^                                      |
 └──────────────────────────────────────┘
 |
 └──> instruction fetch ──> decode/control
                                |         |
                                |         +---- control of updates
                                v
                          register operands ─────────────┐
                                |                         | store data
                                v                         v
                         ALU / address calculation       |
                          |                |              |
                 arithmetic result    data address       |
                          |                v              v
                          |          data memory interface
                          |                  |
                          |               load data
                          v                  v
                        register writeback
```

The diagram is a functional abstraction, not a universal circuit. The load's ALU result supplies an address rather than the loaded data. A store takes its data from a source register and writes memory without a destination-register update. Instruction fetch and data memory access are distinct roles even if they ultimately share memory hardware. The PC feedback represents the sequential next-PC rule only; real processors also support other control-flow choices.

### 8.3 Fetch, decode, execute, memory access and writeback

1. Fetch: obtain the encoded instruction identified by the PC.
2. Decode: identify the operation and operands; read needed register values.
3. Execute: perform the arithmetic operation or compute an effective memory address.
4. Memory access: perform the relevant data read or write if the instruction requires it.
5. Writeback: update the destination register if there is one.

These are conceptual functions, not necessarily five clock cycles. A processor may overlap work for multiple instructions, use speculative or out-of-order internal execution, and handle memory access through caches and other units while preserving the required architectural behavior for this sequence. The paper trace observes logical instruction effects in program order. It provides no timing measurements or guarantee of a particular internal order of every micro-operation.

### 8.4 Source code, assembly and machine instructions

The high-level intention `result = a + b` expresses a computation. A compiler or interpreter/runtime may implement this intention using many machine operations. Assembly mnemonics are human-readable forms of instructions; the processor decodes actual instruction bits, not the printed word `add`. An assembler translates appropriate assembly into encoded machine instructions. A compiler may optimize away loads or use different register allocations. Python source in particular is not generally one-to-one with native instructions; the interpreter or other runtime participates in execution.

Our four instructions are one deliberately chosen illustration of an arithmetic task. They are not a claim about the actual machine code emitted by a particular compiler or executed by a Python interpreter. Do not create or execute an assembly program for this activity.

### 8.5 OS context and boundaries

In a real process, the OS and runtime may establish executable mappings and initial state, schedule threads, preserve architectural context across switches and handle faults. Ordinary user-mode instructions typically execute directly on the processor without asking the kernel to perform each addition. The kernel and hardware enforce the relevant memory protections. If the process lacks permission to access a location, the assumption of uninterrupted successful completion no longer holds. The trace below isolates the instruction contract from those broader mechanisms.

## 9. RV32I load, add and store semantics

### 9.1 Notation and effective addresses

The teaching notation `x5` means integer register number 5, not memory address 5. `word[A]` means the abstract 32-bit value starting at byte address A. A memory operand such as `4(x10)` combines the current value in register x10 with the immediate byte offset 4. For the supplied small aligned addresses:

`Effective address = base register value + signed immediate byte offset`.

RV32I uses 32-bit addresses in its architectural model, and the relevant load/store immediates are sign-extended. Our values and offsets are small, positive and in range, so no wraparound is involved. The offset is measured in bytes, not words. It is not multiplied by four.

### 9.2 Instruction reference for this activity

| Supplied instruction form | Meaning | Reads | Writes |
|---|---|---|---|
| `lw rd, offset(rs1)` | Load a 32-bit word at the effective address into rd | Base register rs1 and addressed memory word | Destination register rd (except x0) |
| `add rd, rs1, rs2` | Add two register values, retaining low 32 bits | Source registers rs1 and rs2 | Destination register rd (except x0) |
| `sw rs2, offset(rs1)` | Store the 32-bit source register value at the effective address | Source register rs2 and base register rs1 | Addressed memory word |

For each successful, sequential base instruction in the given example, the PC advances by four bytes. This is because each is 32 bits (four bytes). It is not a universal next-PC rule for branches, jumps, compressed instructions or exceptions. Each row's PC update is part of the architectural state transition even though the table lists data/register effects separately.

`LW` reads memory and does not clear it; `ADD` uses registers and does not directly read or write a data-memory operand; `SW` writes memory and does not clear or change its source register. Neither offset addressing in these instructions nor ADD's use of sources automatically increments the base register.

## 10. Guided practical investigation — complete instruction trace

**Purpose:** integrate numeric representation, logic, register state, address calculation and instruction semantics into a single verified paper investigation.

**Tools:** paper, pen and optionally an existing calculator. If recording digitally, use the authorized private workspace from the investigation charter. No installation, shell, elevated permission, debugger, assembler, hardware change or network service is required. This is a lesson-level guided activity, not Project 1 or the final practical assessment. Use only supplied synthetic values. Mark calculations and conceptual state transitions as CALC, not RUN or OBS. Stop if any activity would require access to real memory or unfamiliar executable code.

### 10.1 Establish the initial state

All the following values are supplied for a hypothetical RV32I execution context:

- PC = 0 (decimal), pointing to the first instruction.
- x10 = 100, the base address of the data region.
- word[100] = 7, word[104] = 5.
- word[108] has an unspecified initial value.
- x5, x6 and x7 have unspecified initial values (not zero by default).
- x0 = 0. All unrelated state is outside this trace.
- Instructions exist at addresses 0, 4, 8 and 12. The conceptual instruction region and data region do not overlap.
- The execution environment permits all stated accesses; each data word is aligned; all four instructions complete normally in sequence.

| Item | Decimal value | Hex display (32-bit pattern, where known) |
|---|---:|---|
| PC | 0 | 0x00000000 |
| x10 | 100 | 0x00000064 |
| word[100] | 7 | 0x00000007 |
| word[104] | 5 | 0x00000005 |
| word[108] | Unknown | Unknown |
| x5, x6, x7 | Unknown | Unknown |

The address zero is an assumed instruction location in this paper model, not a recommendation for a real OS mapping. The word at address 108 is an allocated destination in the model; its previous contents are not required for the store.

### 10.2 Supplied instruction listing — read only

```text
Instruction address   Instruction
0                      lw x5,0(x10)
4                      lw x6,4(x10)
8                      add x7,x5,x6
12                     sw x7,8(x10)
```

Predict the result and identify which values will remain unchanged before reading the solution. The two inputs are 7 and 5; their sum is 12. The more important task is explaining how each state update follows from the instruction.

### 10.3 Instruction 1 — load the first operand

Instruction: `lw x5,0(x10)` at PC 0.

- Decode: a word load; destination x5; base x10; byte offset 0.
- Read x10 = 100. Calculate address `100 + 0 = 100` (hex 0x64).
- Read the word beginning at 100, whose value is 7.
- Write x5 = 7. This is a 32-bit pattern `0x00000007`.
- Advance PC to `0 + 4 = 4`.

The original memory word remains 7. The other operand register x6 and result register x7 remain unknown. x10 remains 100. No data memory word has been written.

### 10.4 Instruction 2 — load the second operand

Instruction: `lw x6,4(x10)` at PC 4.

- Decode: word load; destination x6; base x10; byte offset 4.
- Compute address `100 + 4 = 104` (hex 0x68).
- Read word[104] = 5 and write x6 = 5 (`0x00000005`).
- Advance PC to `4 + 4 = 8`.

x5 is still 7; x7 remains unknown; x10 is still 100. The two load operations have copied values into registers without modifying the source words.

### 10.5 Instruction 3 — perform the addition

Instruction: `add x7,x5,x6` at PC 8.

- Decode: register addition; destination x7; sources x5 and x6.
- Read x5 = 7 and x6 = 5.
- Compute `7 + 5 = 12`. The result fits in the 32-bit destination; retaining the low 32 bits gives `0x0000000C`.
- Write x7 = 12; advance PC to `8 + 4 = 12`.

The ALU result is written into the destination register. There is no data-memory operand in ADD. The destination word at 108 remains unknown at this point. The sum existing in x7 is not yet proof that memory has been updated.

### 10.6 Instruction 4 — store the result

Instruction: `sw x7,8(x10)` at PC 12.

- Decode: word store; data source x7; base x10; byte offset 8.
- Read x10 = 100 and calculate `100 + 8 = 108` (hex 0x6C).
- Read x7 = 12 (`0x0000000C`).
- Store that word at address 108, covering byte addresses 108–111.
- Advance PC to `12 + 4 = 16`.

The data-memory destination changes to 12. There is no destination-register write; x7 still contains 12, and x10 still contains 100. PC 16 identifies the next sequential instruction address; the contents at 16 have not been supplied. Stop the trace here rather than assuming program termination or the next instruction.

### 10.7 Full state transition table

The table captures data accesses separately from instruction fetch. U means unspecified, not zero. Each row describes the state after successful completion of the listed instruction.

| PC before | Instruction | Register reads | Data memory action | Register write | PC after |
|---:|---|---|---|---|---:|
| 0 | `lw x5,0(x10)` | x10=100 | Read word[100]=7 | x5=7 | 4 |
| 4 | `lw x6,4(x10)` | x10=100 | Read word[104]=5 | x6=5 | 8 |
| 8 | `add x7,x5,x6` | x5=7, x6=5 | None | x7=12 | 12 |
| 12 | `sw x7,8(x10)` | x7=12, x10=100 | Write word[108]=12 | None | 16 |

| State point | PC | x5 | x6 | x7 | x10 | word[100] | word[104] | word[108] |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Initial | 0 | U | U | U | 100 | 7 | 5 | U |
| After LW 1 | 4 | 7 | U | U | 100 | 7 | 5 | U |
| After LW 2 | 8 | 7 | 5 | U | 100 | 7 | 5 | U |
| After ADD | 12 | 7 | 5 | 12 | 100 | 7 | 5 | U |
| After SW | 16 | 7 | 5 | 12 | 100 | 7 | 5 | 12 |

```text
Initial memory        Register data flow             Final memory
word[100] = 7 ───────> x5 = 7 ──┐                   word[100] = 7
                                 ├── ADD ──> x7 = 12
word[104] = 5 ───────> x6 = 5 ──┘              |     word[104] = 5
                                               |
word[108] = U                                  └───> word[108] = 12
```

This diagram traces abstract values, not actual electrical signals or bus transactions. The instruction stream and PC updates appear in the state table; the diagram emphasizes the data dependency chain.

### 10.8 Verification of the guided result

Check the following invariants:

- The base register x10 stays 100 across every instruction; x0 stays zero.
- Input memory words are unchanged. Only the final store updates the destination memory word.
- x5 is first established after LW 1, x6 after LW 2, and x7 after ADD. Do not invent values before those updates.
- All three effective data addresses are four-byte aligned and nonoverlapping.
- Each PC increase equals four bytes; four instructions advance the PC by 16 bytes.
- The final destination word equals the arithmetic result, not an address or a register number.
- The store leaves x7 unchanged.

An additional useful count: the sequence contains two logical data-memory reads, one logical data-memory write and three destination-register writes. It also has four conceptual instruction fetches. These counts refer to instruction semantics, not physical memory bus transactions, cache accesses, bytes transferred on an interconnect, or the number of hardware register reads in an implementation. The final result may remain in a cache or buffer in a real implementation; the trace does not establish physical persistence or timing.

### 10.9 What the trace can and cannot establish

| Supported by a correct trace | Not established by a correct trace |
|---|---|
| Correct register and word state for the given assumptions | Actual execution on your workstation |
| Effective byte addresses and architectural PC updates | Physical DRAM addresses or cache hit/miss counts |
| Binary and hexadecimal representation of the given values | Clock cycles, IPC, latency, throughput or power |
| Data dependencies and logical memory effects | Real compiler output or actual process memory mappings |
| Independence of source register and memory destination | File persistence, security control effectiveness or OS authorization |

A CPU running at a given clock frequency cannot be assigned a precise execution time from the four instruction count alone. You would need appropriate implementation and measurement evidence. The performance module addresses this separately.

## 11. Engineering reasoning and common mistakes

Use the following troubleshooting workflow when an answer differs from the expected state:

1. Establish the earliest mismatched step, rather than correcting only the final sum.
2. Check representation, field width and base. Confirm all addresses are decimal unless prefixed.
3. Check the instruction semantics: destination, source registers, immediate offset and memory direction.
4. Check the state immediately before the instruction. Use the current source values, not values you predict will exist later.
5. Recalculate the effective address and verify alignment and accessible model assumptions.
6. Check the correct written destination. Preserve every unaffected value, including unknowns.
7. Recalculate the next PC under the stated sequential rule.
8. Save the original attempt, record the correction and repeat a fresh example to establish mastery.

| Mistake | Why it is wrong | Correct reasoning |
|---|---|---|
| `0x2D` means decimal 2 followed by D | Hex digits are positional | `2 × 16 + 13 = 45` |
| Every eight-bit pattern with high bit 1 is negative | Signedness is an interpretation | It is negative only under the stated signed interpretation |
| Every displayed character occupies one byte | UTF-8 is variable-length and text can combine code points | Count encoded bytes for the stated string |
| Carry-out proves signed overflow | Signed and unsigned range tests differ | Check the intended numeric range |
| `4(x10)` means register x14 | The offset is part of the address expression | Add four bytes to the value of x10 |
| `lw` clears the source word | A normal load copies data into a register | Preserve source memory |
| `add` changes both operands | The supplied destination is x7 | Preserve x5 and x6 |
| `sw` stores register number 7 or address 108 as the value | It stores the contents of the source register | word[108] becomes 12 |
| Unknown register state means zero | Missing evidence is not a value | Retain U until the state is established |
| Every instruction increments PC by four | Other instruction lengths or control flow exist | Apply the rule only within the defined sequence |
| Four instructions require exactly four cycles | Internal implementation and execution conditions differ | Do not claim measured performance |
| The trace proves a real disk write | The data-memory operation is abstract | Persistence requires separate evidence |

These reasoning practices transfer to software debugging and data engineering. For example, a parser that interprets an unsigned status byte as signed may report −3 rather than 253; the symptom is consistent with a representation error but does not by itself identify the faulty component. Inspect the expected contract and exact input bytes before concluding. Likewise a mismatch in an expected stored result can originate in address calculation, source values, or the operation itself. Diagnose the first divergence instead of applying an unsupported fix.

## 12. Independent practice — complete before reviewing answers

Use paper or an approved calculator, not an assembler or an AI-generated solution during the independent attempt. Record all steps. The practice is formative and is not the final Stage 0 assessment. For an independent mastery check, a reviewer should use fresh input values rather than merely reuse this answer key.

### Exercise A — numerical representations

1. Convert decimal 26 to an eight-bit unsigned pattern and hexadecimal. Show each nonzero place weight and reverse-check the result.
2. Convert decimal 93 to eight-bit binary and hexadecimal.
3. Interpret `0x80` as unsigned and signed eight-bit values; explain why both are correct in their respective contexts.
4. Encode −19 as an eight-bit two's-complement pattern, then decode it using the unsigned-subtraction method.
5. Add `0x7F` and `0x01` as eight-bit fields. Identify carry-out and whether the exact signed result fits. Explain the difference.

### Exercise B — text, byte order and size

1. For `AéA`, give the Unicode code points, UTF-8 byte sequence, number of code points and total byte count. Assume precomposed é and no newline or signature.
2. Explain why the UTF-8 bytes `C3 A9` must not be reversed when transferring text between little-endian and big-endian systems.
3. A 32-bit integer `0x01020304` starts at byte address 300. Show both little-endian and big-endian layouts at 300–303.
4. Calculate logical payload bytes for 400 repetitions of `AéA`. Explain why that is not the physical disk space necessarily allocated.

### Exercise C — Boolean logic and arithmetic

1. Reconstruct the half-adder truth table for all four input pairs, including a check using `2 × Carry + Sum`.
2. For full-adder inputs A=1, B=0 and carry-in=1, compute both outputs and verify the arithmetic identity.
3. Add 9 and 4 as eight-bit values using a carry table with all eight positions. Convert the result to hexadecimal and explain why a single XOR is insufficient to add multi-bit integers.

### Exercise D — changed inputs, same instruction sequence

Use the same four instructions and PC/address assumptions as Section 10, with x10=100, word[100]=9 and word[104]=4. The initial x5, x6, x7 and word[108] are unspecified.

Create the complete instruction table and state snapshot table independently. Include PC before/after, register reads, effective byte address where applicable, memory action, destination register and unaffected state. Predict when word[108] becomes known. Express the final x7 and word[108] in decimal and eight-digit hexadecimal.

### Exercise E — changed base address and debugging

Use the same four instruction forms, but set x10=200, word[200]=6, word[204]=11, word[208]=99 and PC=0. The three working registers initially hold unknown values. Predict the complete state sequence. A fictional learner claims the store writes word[204] and clears x7. Identify both mistakes, the correct destination and final value, and the reason the initial value 99 does not affect the arithmetic. Verify natural word alignment and source memory preservation.

### Exercise F — limitations and technical defense

A peer reports that a paper trace with four instructions proves a real CPU completed the task in four clock cycles and wrote the result to an SSD. Write a short technical response that distinguishes architectural behavior, microarchitecture, OS context, cache/DRAM behavior and persistent storage. Explain what evidence is absent and what additional investigation would be necessary, without performing a live benchmark or memory inspection.

## 13. Practice answer key — review only after attempting

<details>
<summary>Reveal answers and reasoning</summary>

### A — numerical representations

1. `26 = 16 + 8 + 2 = 00011010 = 0x1A`. Reverse: `16 + 10 = 26`.
2. `93 = 64 + 16 + 8 + 4 + 1 = 01011101 = 0x5D`; reverse `5 × 16 + 13 = 93`.
3. `0x80 = 10000000`; unsigned 128, signed `128 - 256 = -128`. Width and interpretation define the value.
4. `256 - 19 = 237 = 11101101 = 0xED`; check `237 - 256 = -19`.
5. Low eight bits `0x80`, carry-out 0. The exact signed sum +128 is outside signed eight-bit range; the stored pattern means −128 in that representation. Unsigned 128 fits.

### B — text and byte order

1. U+0041 U+00E9 U+0041; `41 C3 A9 41`; three code points, four bytes.
2. UTF-8 specifies the ordered sequence of bytes; reversing the two-byte sequence would not preserve the encoding of U+00E9.
3. Little-endian at 300–303: `04 03 02 01`; big-endian: `01 02 03 04`.
4. `400 × 4 = 1,600 bytes`. Allocation depends on filesystem and storage representation; logical content excludes metadata and allocation overhead.

### C — Boolean arithmetic

1. For input pairs 00, 01, 10, 11 respectively, (sum, carry) = (0,0), (1,0), (1,0), (0,1). Check values 0,1,1,2.
2. Sum = 0, carry-out = 1; `1 + 0 + 1 = 0 + 2 × 1`.
3. `00001001 + 00000100 = 00001101 = 0x0D = 13`. The complete column check is below. There is no carry in this example because the set operand bits do not overlap. General addition needs carry handling: XOR alone cannot represent 1+1 as binary 10.

| Position | A | B | Carry-in | Sum | Carry-out |
|---:|---:|---:|---:|---:|---:|
| 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 |
| 2 | 0 | 1 | 0 | 1 | 0 |
| 3 | 1 | 0 | 0 | 1 | 0 |
| 4 | 0 | 0 | 0 | 0 | 0 |
| 5 | 0 | 0 | 0 | 0 | 0 |
| 6 | 0 | 0 | 0 | 0 | 0 |
| 7 | 0 | 0 | 0 | 0 | 0 |

### D — state trace

| PC before | Register reads | Memory action | Register write | PC after |
|---:|---|---|---|---:|
| 0 | x10=100 | Read word[100]=9 | x5=9 | 4 |
| 4 | x10=100 | Read word[104]=4 | x6=4 | 8 |
| 8 | x5=9, x6=4 | None | x7=13 | 12 |
| 12 | x10=100, x7=13 | Write word[108]=13 | None | 16 |

| State | PC | x5 | x6 | x7 | x10 | word[100] | word[104] | word[108] |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Initial | 0 | U | U | U | 100 | 9 | 4 | U |
| After 1 | 4 | 9 | U | U | 100 | 9 | 4 | U |
| After 2 | 8 | 9 | 4 | U | 100 | 9 | 4 | U |
| After 3 | 12 | 9 | 4 | 13 | 100 | 9 | 4 | U |
| After 4 | 16 | 9 | 4 | 13 | 100 | 9 | 4 | 13 |

The memory destination first becomes known after SW. x7 and word[108] finally equal 13 = `0x0000000D`.

### E — changed base and correction

| PC before | Register reads | Memory action | Register write | PC after |
|---:|---|---|---|---:|
| 0 | x10=200 | Read word[200]=6 | x5=6 | 4 |
| 4 | x10=200 | Read word[204]=11 | x6=11 | 8 |
| 8 | x5=6, x6=11 | None | x7=17 | 12 |
| 12 | x10=200, x7=17 | Write word[208]=17 | None | 16 |

| State | PC | x5 | x6 | x7 | x10 | word[200] | word[204] | word[208] |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Initial | 0 | U | U | U | 200 | 6 | 11 | 99 |
| After 1 | 4 | 6 | U | U | 200 | 6 | 11 | 99 |
| After 2 | 8 | 6 | 11 | U | 200 | 6 | 11 | 99 |
| After 3 | 12 | 6 | 11 | 17 | 200 | 6 | 11 | 99 |
| After 4 | 16 | 6 | 11 | 17 | 200 | 6 | 11 | 17 |

`200 + 8 = 208`, not 204. SW writes the value of x7 (17 = `0x00000011`) and does not clear x7. The initial destination 99 is never loaded; the store replaces it only at the final step. All three addresses have remainder zero when divided by four.

### F — interpretation

A correct trace establishes specified architectural transitions under the stated assumptions. It does not identify the CPU implementation, cache behavior, scheduling, faults, stalls or elapsed cycles. A store updates the model's addressed data word; an actual persistent file write would require a separate file/storage operation and appropriate verification. Actual timing would require an authorized workload, measurement methodology and platform-specific evidence. No such evidence was collected here.

</details>

## 14. Evidence documentation and technical review

Record the following in the private capstone evidence portfolio, not by modifying this educational file or adding entries to the curriculum tree. Use the evidence schema from file 01. All provided scenarios are synthetic (SYN); your calculated values and paper traces are CALC. An expected answer is EXP. A reviewer-confirmed conclusion may be REV only when tied to actual submitted evidence. Copying the worked example is not independent evidence. If using paper, you may transcribe or scan only the synthetic work, excluding personal details.

| Required artifact | What it must demonstrate | Evidence label |
|---|---|---|
| Conversion worksheet | Width, base, formula, steps, result, reverse-check | CALC |
| Signed interpretation worksheet | Same pattern interpreted correctly under two conventions; overflow reasoning | CALC |
| Encoding and byte-order worksheet | Exact bytes, code points and assumptions; correct byte count | CALC / SYN inputs |
| Logic worksheet | Half-adder truth table and multi-bit carry reasoning | CALC |
| Guided trace | Correct full state transitions with preserved unknowns | CALC, guided |
| Independent trace | New input/base, every PC/register/address/memory update and invariants | CALC, independent |
| Technical explanation | ISA vs implementation, OS scope, evidence limits | Conceptual explanation linked to CALC |
| Revision record | Original errors, corrected calculation and fresh retest | CALC / REV if reviewed |

Suggested evidence entry (blank learner template):

| Field | Fill in |
|---|---|
| Evidence ID | E-DIR-___ |
| Date, time and environment | Paper or approved calculator; record actual method |
| Type and origin | CALC; indicate supplied synthetic inputs and independent/guided route |
| Model | RV32I base instructions; 32-bit word; aligned byte addresses; no exceptions |
| Input state and instruction list | Record exact values and addresses |
| Output and reasoning | Attach complete state table and calculations |
| Verification | Recalculate effective addresses, arithmetic, PC updates and invariants |
| Limitation | No native execution, physical memory observation or timing measurement |
| Linked objective | Identify lesson, Project 1 or assessment preparation requirement |
| Review and correction | Record actual review status and any new retest |

Do not enter a fictional command, tool output, score or reviewer statement. A calculator check is an arithmetic check, not execution of the RV32I instructions. The standard name and instruction model are sufficient to identify the supplied exercise; preserve any actual external technical input used for your evidence separately if the project requires it. There is no need to collect device serial numbers, private addresses, memory dumps, real program data or credentials. Retain original and corrected attempts so errors are traceable.

## 15. Mastery verification and remediation

The following is a formative lesson-level checklist derived from the roadmap objectives. It is not an additional official scoring threshold and does not replace the capstone rubric or the final assessments.

| Competency | Evidence required to mark demonstrated | Revision if not demonstrated |
|---|---|---|
| Base conversion | Independently convert 26 and a fresh value to eight-bit binary/hex; reverse both | Revisit module 02 place weights and nibble grouping |
| Signed interpretation | Correctly interpret 0x80 and a different high-bit pattern; explain width and range | Revisit two's complement, then encode a new negative value |
| Text encoding | Derive the byte count for a fresh string of supplied code points and explain why visual equality need not imply byte identity | Revisit module 02 text encoding and module 10 byte-oriented content |
| Logic and addition | Recreate all half-adder rows and carry table for a pair with carry propagation | Revisit module 03 gates, adders and register state |
| Addressing | Calculate three aligned effective byte addresses for a new base | Revisit modules 04 and 05 addressing and alignment |
| Architectural trace | Correct full state for two loads, ADD and SW with new data; no invented or unintended state changes | Find first wrong row, revise operand semantics, then use fresh inputs |
| Execution reasoning | Explain PC, memory access, register writeback, ISA vs microarchitecture and why no timing is measured | Revisit modules 04, 05 and 12 execution model |
| Evidence and safety | Label paper results accurately, preserve assumptions and avoid live memory inspection | Revisit charter and safety requirements; correct the record |

### 15.1 Independent oral defense

Without reading the answer key, explain in your own words:

- Why does the same pattern have different interpretations?
- Why is `11111101` −3 in signed eight-bit two's complement but 253 as unsigned?
- Why does `é` require two bytes in the stated UTF-8 example?
- How do XOR, AND and carry-in contribute to multi-bit addition?
- What is the difference between x10, the value inside x10 and the word addressed by that value?
- Why does x7 contain the sum before word[108] does?
- What causes the PC to reach 16, and what does PC=16 not establish?
- Why can an actual implementation have more complex internal behavior than the paper model?

### 15.2 Fresh mastery task

After the exercises and corrections, have a reviewer choose a new aligned base address, two small integer inputs and an initial destination value or unknown. Use the same supplied instruction forms. Independently predict and record every transition, then verify against the instruction rules. The reviewer should not disclose the expected result beforehand. Also choose a new decimal conversion, signed interpretation and an addition that actually generates carry propagation. If no independent reviewer is available, use fresh values yourself and mark the review as provisional self-assessment. The task is complete only when you can explain the entire state trace and correct each misconception, not merely calculate the right sum.

Record `demonstrated`, `pending`, or `requires remediation` for each row. Revisit the corresponding upstream topic, work through one guided example, and retest using changed inputs. Preserve previous work. Do not advance a mastery claim based on reading the answer key. A correctly completed paper trace satisfies this lesson's conceptual objective; mandatory live file/process/network/workspace capabilities remain separate obligations in subsequent activities.

## 16. Connection to remaining capstone activities

Carry the following forward:

- **Component 04 — system architecture and memory hierarchy:** use the data path, address-versus-content distinction and architectural/microarchitectural boundary to draw a layered system model.
- **Component 05 — file integrity, terminal and process investigation:** use byte representation and encoding to explain why changed bytes can alter a digest. Verify actual synthetic file bytes separately.
- **Components 07–08 — resource analysis and incident diagnosis:** distinguish operation counts from measured resource usage and diagnose mismatches using competing explanations and evidence.
- **Component 09 — Python workspace verification:** distinguish source-level behavior, interpreter execution and native instructions; validate output without claiming a one-to-one instruction mapping.
- **Project 1 — end-to-end computer system investigation:** submit fresh digital conversions, XOR/AND reasoning and a changed-input instruction trace as required by the project. This lesson's guided answer is not a substitute for that independent deliverable.
- **Project 3 — AI workstation capacity planning:** use exact bit/byte widths and documented assumptions for storage estimates, without treating an idealized representation as measured runtime memory consumption.
- **Components 10–13 — portfolio, assessments and handoff:** retain evidence, correct gaps and demonstrate independent reasoning in fresh assessments. Immediate Stage 1 is `02-Linux_Fundamentals/`; formal programming studies come later.

**Completion checkpoint:** before moving to the system architecture and memory hierarchy diagram, you should be able to defend a complete load/add/store trace, identify its assumptions, and explain the difference between a represented value, a memory address, a register and the physical implementation. If not, complete targeted revision and a fresh trace first.
