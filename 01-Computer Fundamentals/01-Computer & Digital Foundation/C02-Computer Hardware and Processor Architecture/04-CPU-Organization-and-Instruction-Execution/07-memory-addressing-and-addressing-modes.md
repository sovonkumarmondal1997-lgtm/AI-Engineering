# 07 — Memory Addressing and Addressing Modes

**Instructional version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Phase:** B — Encoding, execution and instruction reading  
**Depth:** Master now — byte addressing, base-plus-offset calculations, alignment, byte order and PC-relative branch targets; introductory — comparative addressing modes.

**Previous lesson:** [06-load-store-arithmetic-logic-and-branch-instructions.md](06-load-store-arithmetic-logic-and-branch-instructions.md)  
**Learning record:** [learning-notes.md](learning-notes.md) · [Module README](README.md)

## 1. Introduction: where is the value?

Imagine a row of numbered lockers. A locker number tells you where to look, not what is inside. Two lockers may contain identical objects, and replacing an object does not change the locker number. Computer memory has a similar distinction: an address identifies a location in an address space, while the contents are the bits stored there. Unlike the analogy, memory operations can access several consecutive bytes at once, and only locations accessible under the execution environment may be used.

In lesson 06, `lw x6,0(x5)` read a word and `sw x8,8(x5)` saved a word. How did the processor know which memory locations to access? It computed an **effective address (EA)** from operands specified by the instruction. This lesson teaches you to calculate that address, determine the bytes involved, reconstruct their value, and distinguish these operations from other ways of selecting operands.

An **addressing mode** describes how an instruction identifies an operand or computes a location associated with it. Different instruction set architectures (ISAs) offer different ways to do this. Some modes identify a register or encoded constant rather than a memory location. The names used to categorize modes vary across architecture manuals; the instruction semantics are more important than the label.

### 1.1 Why this matters

Addressing is foundational to understanding arrays, buffers, strings, binary formats, compiled software and memory access patterns. A correct arithmetic result can still be saved to the wrong place if an address calculation is wrong. A correct address can still yield a wrong interpretation if byte order or access width is misunderstood. These are separate failure modes.

### 1.2 Learning objectives

By the end, independently:

- Distinguish an address, a register index, a register value, an immediate and a memory value.
- Draw a byte-addressed memory and identify the four bytes of an aligned RV32I word.
- Calculate effective addresses with zero, positive and negative signed byte offsets; explain their units and encodable range.
- Check natural alignment and distinguish it from accessibility.
- Convert a 32-bit value to little-endian memory bytes and reconstruct a value from those bytes.
- Trace load/store behavior, including unchanged registers and memory, and explain address generation in the datapath.
- Calculate PC-relative branch targets without confusing the current PC, next sequential PC or data base.
- Compare immediate, register, register-indirect, base-plus-displacement, PC-relative, indexed/scaled-index and absolute addressing concepts without treating one ISA's syntax as universal.
- Verify manual predictions in a safe educational setting and document uncertainty honestly.

## 2. Prerequisites and readiness

Retrieve the following before beginning:

| Prior material | Required skill |
|---|---|
| Module 01 — Computer Systems and Digital Literacy | Distinguish CPU, RAM and persistent storage |
| Module 02 — Number Systems and Digital Data Representation | Hexadecimal, bytes, signed integers, two's complement and endianness |
| Module 03 — Digital Logic and Computer Building Blocks | Adders, register storage, multiplexers and ALU |
| Lessons 01–03 | Stored program, datapath, control signals, PC and register state |
| Lessons 04–05 | ISA versus implementation, immediate fields and sign extension |
| Lesson 06 | Read supplied `lw`, `sw`, `addi`, `add`, `beq` instructions |

Attempt these without notes, then check the answers below.

1. How many bits are in a byte? How many bytes are in a 32-bit word?
2. Convert hexadecimal `0x10` and `0x20` to decimal.
3. Interpret the 12-bit pattern `0xFFC` as a signed two's-complement integer.
4. Which component adds a base register value and a displacement in our teaching datapath?
5. In `sw x8,8(x5)`, which register supplies the address base, and which supplies the data?
6. Is a calculated value a simulator observation if the simulator has not been run?

**Readiness answers:** (1) 8 bits; 4 bytes. (2) 16 and 32. (3) −4, because 4092 − 4096 = −4. (4) ALU or dedicated address-generation hardware in other implementations. (5) x5 is the base; x8 supplies the value. (6) No, it is a derived prediction. Revisit the corresponding prerequisite if any answer is uncertain. The module's admission and safety requirements in `README.md` still apply.

## 3. Architecture and notation contract

Use the same RV32I base integer ISA v2.1 as lessons 01–06. XLEN=32 means integer registers are 32 bits. In the selected configuration without compressed instructions, every fixture instruction occupies four bytes. `PC` denotes the current instruction's byte address; a normal sequential completion advances it by four. x0 reads zero and discards writes. There is no general integer condition-code register in RV32I; flags are N/A for our traces.

We use little-endian data memory in all examples, aligned word accesses and synthetic mapped locations. `0x1000` and `0x2000` are illustrative bases, not promises about simulator memory placement. All state tables are predictions unless independently observed and recorded. No examples access host memory or require elevated permissions.

| Notation | Meaning |
|---|---|
| `R[x5]` | Current bit pattern of register x5 |
| `M8[a]` | Byte at address a |
| `M32[a]` | 32-bit word starting at byte address a in the selected byte order |
| `B` | Data base address |
| `P` | Program entry address |
| `k` | Signed byte displacement for the supplied memory instruction |
| `EA` | Effective address |
| `sext` | Sign extension, replicating the sign bit to a wider representation |
| `←` | Update of state, not mathematical equality |
| `mod` | Remainder with a nonnegative result for the positive modulus used here |
| `0x`, `0b` | Hexadecimal and binary prefixes |

A word means 32 bits in these examples, not necessarily in every architecture. Address calculations here describe ISA-level effective addresses, not physical addresses after translation. Cache hierarchy, virtual memory, paging, permissions mechanisms and quantitative performance are deferred to their dedicated modules.

## 4. Byte-addressed memory

A byte-addressed memory associates a distinct numerical address with each byte. A byte is eight bits, so it can hold 256 distinct bit patterns. An address is itself represented as a bit pattern, but its interpretation as a location comes from how an instruction uses it.

```text
Increasing addresses --->

Address       0x1000   0x1001   0x1002   0x1003   0x1004
              +------+ +------+ +------+ +------+ +------+
Byte value    |  07  | |  00  | |  00  | |  00  | |  03  |
              +------+ +------+ +------+ +------+ +------+
              [---------- one 32-bit word -----------]
                                                   next word starts
```

The row is a conceptual memory view, not a circuit diagram. `M8[0x1000]` is `0x07`, whereas `M32[0x1000]` is `0x00000007` under the stated little-endian convention. The address is `0x1000` (4096 in decimal), not 7. If another word starts at `0x1004`, the four-byte groups are adjacent and do not overlap.

### 4.1 Address width and addressable capacity

With 32-bit addresses there are mathematically 2^32 distinct bit patterns, ranging from `0x00000000` to `0xFFFFFFFF`. In a byte-addressed space this is 4,294,967,296 possible byte addresses (4 GiB of address span). This does **not** imply that a system has 4 GiB of installed RAM, that every address is mapped, or that a program may access them all. Address-space capacity and accessible physical storage are different concepts.

### 4.2 Addresses versus values versus register identifiers

Suppose x5 holds `0x1000`, x6 holds `0x00000007` and memory word at `0x1000` is 7.

| Expression | Interpretation | Value in this example |
|---|---|---|
| `x5` | Register identifier | register number 5 |
| `R[x5]` | Value currently held in x5 | `0x00001000` |
| `0(x5)` in a load | Address expression using zero displacement | `0x00001000` |
| `M32[R[x5]]` | Four-byte word at the address held in x5 | `0x00000007` |
| `R[x6]` | Register content | `0x00000007` |

The fact that the two values are equal does not make x6 a memory location. A register's bit pattern can be used as an address or as arithmetic data depending on the operation. A register containing an address does not automatically read the memory it identifies.

## 5. Base-plus-displacement addressing in RV32I

For the base RV32I word load and store, the effective address is formed by adding the sign-extended 12-bit immediate to the contents of the base register. The result is a 32-bit address. For our aligned valid fixtures:

```text
lw rd,k(rs1)     R[rd]       <- M32[EA]   (unless rd=x0)
sw rs2,k(rs1)    M32[EA]     <- R[rs2]
EA = (R[rs1] + sext(k)) mod 2^32
```

Here `rd` is the destination register, `rs1` the base register, `rs2` the store-data register, and `k` the signed byte displacement. The source registers are not automatically changed. In `lw`, using x0 as destination discards the register result but does not cancel the load operation or its possible exceptions/side effects. We use only ordinary mapped synthetic data memory.

A displacement is measured in bytes, not words. A displacement of 8 moves eight bytes, or two words from an aligned base. Multiplying it by four again would be incorrect.

### 5.1 Why the displacement is signed

A signed displacement allows the same base to refer to locations before or after it. A signed 12-bit immediate represents −2^11 through 2^11−1, namely −2048 through 2047 inclusive. The high bit (bit 11) determines whether the encoded immediate has a negative interpretation.

| Signed offset | 12-bit encoding | Sign-extended 32-bit pattern |
|---:|---|---|
| −2048 | `0x800` | `0xFFFFF800` |
| −4 | `0xFFC` | `0xFFFFFFFC` |
| −1 | `0xFFF` | `0xFFFFFFFF` |
| 0 | `0x000` | `0x00000000` |
| 8 | `0x008` | `0x00000008` |
| 2047 | `0x7FF` | `0x000007FF` |

For −4: a 12-bit pattern `1111 1111 1100` is unsigned 4092, but the signed value is 4092 − 4096 = −4. Repeating its leading 1 into the upper 20 bits produces `0xFFFFFFFC`. In 32-bit modular addition this has the same effect as subtracting 4.

The I-format load and S-format store encode this same kind of displacement in different fields. The immediate generator reassembles the S-format fragments and sign extends the result. The encoding mechanics were mastered in lesson 05; the address computation is identical once the displacement is decoded.

### 5.2 Worked example: positive displacement

Given `R[x5]=0x1000`, interpret `sw x8,8(x5)` with x8=10.

1. Read the base value: `0x1000` = 4096.
2. Decode signed immediate 8: `0x008` = 8.
3. Add: 4096 + 8 = 4104 = `0x1008`.
4. Check alignment: 4104 = 4 × 1026, so the remainder is zero.
5. The word occupies `0x1008`, `0x1009`, `0x100A`, `0x100B`.
6. Write the bit pattern `0x0000000A` using little-endian byte order. Neither x5 nor x8 changes. The next sequential PC is current PC + 4.

The next aligned word begins at `0x100C`, not `0x1009`.

### 5.3 Worked example: negative displacement

Given `R[x5]=0x1008`, interpret `lw x7,-4(x5)`. Suppose `M32[0x1004]=3`.

```text
Base       = 0x1008 = 4104
Offset     = -4 bytes
EA         = 4104 - 4 = 4100 = 0x1004
Alignment  = 4100 mod 4 = 0
Load value = M32[0x1004] = 0x00000003
```

The load updates x7 to 3 and leaves x5 and data memory unchanged. The signed offset affects the address, not the signed interpretation of the loaded word. A negative displacement does not imply a negative memory address.

### 5.4 Fixed-width boundary conditions

Address addition is performed in the fixed XLEN width. For a purely mathematical example, `0xFFFFFFFC + 4` has a full sum of `0x100000000`, whose low 32 bits are zero. This says nothing about whether a resulting memory access is legal. Do not execute boundary-address experiments on the host; they are outside the required fixtures. Likewise, a displacement of +2048 or −2049 cannot be represented as a signed 12-bit immediate in one ordinary RV32I load/store instruction. A different base or additional address-generation instructions are needed.

## 6. Natural alignment and access width

Natural alignment means that the starting byte address is a multiple of the access size in bytes. For a four-byte word, `EA mod 4 = 0`. Because 4 = 2^2, the two least significant address bits must both be zero. In hexadecimal, this means the final digit is 0, 4, 8 or C.

| Address | Last two bits | Word aligned? | Explanation |
|---|---|---|---|
| `0x1000` | `00` | Yes | divisible by 4 |
| `0x1001` | `01` | No | remainder 1 |
| `0x1002` | `10` | No | remainder 2 |
| `0x1003` | `11` | No | remainder 3 |
| `0x1004` | `00` | Yes | next aligned word |
| `0x100C` | `00` | Yes | another aligned word |

For a one-byte access every byte address is naturally aligned; for a two-byte access the address must be even. RV32I includes byte and halfword loads/stores, but this module's required trace uses `lw` and `sw` only. Do not infer that every instruction always transfers a word.

Natural alignment is not proof of accessibility. The execution environment determines mapped locations and permissions. RISC-V permits execution-environment-dependent handling of misaligned data accesses: they may complete or raise exceptions, and their performance and atomicity properties may differ. Our required work avoids them. Do not claim every real processor faults on misaligned loads, or that every processor handles them without cost.

Instruction alignment is separate from data alignment. In base-only RV32I the instruction alignment is four bytes, even though branch immediates encode multiples of two bytes. A taken branch to an improperly aligned target causes an instruction-address-misaligned exception in the base model. All our branch targets are four-byte aligned. Later extensions can change instruction alignment.

## 7. Byte order: storing and reconstructing words

Endianness specifies the order of bytes of a multibyte value in memory. It does not reverse the numerical value or the bits inside each byte. In a little-endian configuration, the least significant byte occupies the lowest address. Big-endian order places the most significant byte at the lowest address. This lesson uses little endian only for state predictions.

### 7.1 The roadmap's three-word memory fixture

```text
address  B+0 B+1 B+2 B+3 | B+4 B+5 B+6 B+7 | B+8 B+9 B+10 B+11
bytes     07  00  00  00 |  03  00  00  00 |  0A  00  00   00
word     [       7     ] | [       3     ] | [        10      ]
```

This is the expected memory layout after the Variant A sum store in lesson 06. The byte entries are hexadecimal without `0x`; the word labels are decimal. B is the actual data base in a lab or an illustrative address in manual exercises. The diagram describes memory contents, not instruction bytes or a simulator screenshot.

### 7.2 Worked example: split a word into bytes

Suppose `sw x8,8(x5)` is executed with x5=`0x1000` and x8=`0x12345678`. The starting address is `0x1008`. Split the register word into four two-digit hexadecimal groups from most to least significant: `12 34 56 78`. Each two-digit group represents one byte.

| Address | Little-endian byte | Significance in word |
|---|---|---|
| `0x1008` | `78` | bits 7:0 |
| `0x1009` | `56` | bits 15:8 |
| `0x100A` | `34` | bits 23:16 |
| `0x100B` | `12` | bits 31:24 |

```text
Register (MSB at left):  12  34  56  78
                          |   |   |   |
                          |   |   |   +--> EA + 0 : 78
                          |   |   +------> EA + 1 : 56
                          |   +----------> EA + 2 : 34
                          +--------------> EA + 3 : 12
```

MSB means most significant byte in this diagram. The numeric significance order of the register display is different from the increasing-address order of the memory display. A subsequent `lw` from the same address reconstructs `0x12345678`, not `0x78563412`.

### 7.3 Worked example: reconstruct a word

Let the four bytes at successive addresses be `CD AB 00 00`. Define b0 as the byte at EA, b1 at EA+1, b2 at EA+2 and b3 at EA+3. Each b is an unsigned byte value. The little-endian word is:

`W = b0 + b1 × 256 + b2 × 256² + b3 × 256³`

The factor 256 is 2^8, because each additional byte shifts significance by eight bits.

- b0 = `0xCD` = 205.
- b1 = `0xAB` = 171.
- b2 = b3 = 0.
- W = 205 + 171 × 256 = 205 + 43,776 = 43,981 = `0x0000ABCD`.

If interpreted in big-endian order instead, the same byte sequence would form `0xCDAB0000`. The bytes themselves have not changed; the interpretation has. Distinguish endian order from signedness: a complete 32-bit word may be interpreted as signed or unsigned, regardless of the order used to store it.

## 8. Internal mechanism: how the processor obtains the address

Recall the conceptual single-cycle datapath in lesson 02. The decoder identifies a load/store and the immediate generator produces a signed displacement. The register file reads the base register and, for a store, the separate data-source register. The ALU's second operand is selected from the immediate rather than a second arithmetic register. Its output becomes the data-memory address.

```text
                    +----------------------------+
Instruction -------> decoder / control          |
      |             | ALUSrc, RegWrite, MemWrite |
      |             +----------------------------+
      |                       (control signals)
      +--> rs1 --> register read --> base ----+
      |                                       v
      +--> immediate generator --> B mux --> ALU (ADD) --> EA
      |                                                    |
      +--> rs2 --> register read --> store data ------+    |
                                                      v    v
                                                 [data memory]
                                                       |
                                                       v load data
                                             writeback selector
                                                       |
                                                       v if RegWrite
                                                destination register
```

Control lines are summarized in the decoder box rather than drawn individually. The store data path is distinct from the address path; a store does not write the ALU address into memory unless that address happens to be the selected store value. For loads, the writeback selector selects memory data, not the EA. The next-PC selector independently chooses the next instruction address. Real implementations may use dedicated address-generation units, pipelines and caches instead of this simple organization; the architectural result must still match the ISA.

| Operation | ALU operand B | ALU role | Data-memory operation | Register writeback |
|---|---|---|---|---|
| `lw x6,4(x5)` | immediate 4 | address generation | read word | x6 receives word |
| `sw x6,4(x5)` | immediate 4 | address generation | write x6 to word | none |
| `addi x7,x5,4` | immediate 4 | arithmetic | none | x7 receives numerical sum |
| `add x7,x5,x6` | x6 value | arithmetic | none | x7 receives numerical sum |

The same adder can compute identical numerical results but the control unit determines whether a result becomes an address or a register value. The existence of a signal is not evidence of a memory transaction or state write.

## 9. Addressing modes and operand-selection concepts

These concepts are comparisons, not a universal set of modes supported by every ISA. Master the RV32I base-plus-displacement and PC-relative calculations; recognize the others at an introductory level.

| Concept | How operand/location is selected | Example or conceptual notation | Data-memory access? |
|---|---|---|---|
| Immediate operand | Constant encoded in instruction | RV32I `addi x6,x0,7` | No |
| Register operand | Read value from a named register | RV32I `add x8,x6,x7` | No |
| Register-indirect | Register content identifies memory location | RV32I `lw x6,0(x5)` | Yes |
| Base-plus-displacement | Register content plus signed offset | RV32I `lw x6,4(x5)` | Yes |
| PC-relative control target | Current PC plus signed branch displacement | RV32I `beq x6,x0,label` | No data-memory access |
| Indexed/scaled-index | Base plus index (possibly scaled), optionally displacement | Some x86 forms: `[base + index*scale + disp]` | Yes when used as a memory operand |
| Absolute location concept | Location specified directly rather than relative to a register or PC | Conceptual `MEM[0x1000]` | Yes when reading/writing memory |

All instructions still need instruction fetch; the last column refers to data-memory accesses for the examples. Address calculation alone does not imply a memory operation. In the RV32I syntax, zero-offset register-indirect is a special case of base-plus-displacement. An ordinary RV32I load does not have a general full-width absolute-address immediate: using x0 as base can access the limited signed immediate range when mapped, or software can construct a larger address in a register before loading.

### 9.1 Worked comparison: same number, different meaning

Given x5=`0x1000` and `M32[0x1004]=3`:

- `addi x6,x5,4` computes 4096+4 and writes `0x1004` into x6. It does not read data memory.
- `lw x7,4(x5)` computes the same numerical address but reads the word 3 into x7.
- `sw x7,4(x5)` would write the current x7 value (3 after that load) back to the word at `0x1004`.

The constant 4 means an addition operand in the first instruction and a byte displacement in the second and third. The instruction determines its meaning.

### 9.2 PC-relative branch addressing

Suppose the current branch is at `P+20` (decimal byte offset), and the target label is at `P+28`. The displacement is `(P+28) − (P+20) = +8` bytes. If `beq x9,x0,skip` compares equal, next PC is `P+28`; otherwise it is `P+24`.

With P=`0x00000000`, the branch PC is `0x14`, sequential PC is `0x18`, and target is `0x1C`. The displacement is added to the current branch address, not the sequential PC and not the base x5. A displacement of +8 is encoded as a signed even B-format offset; lesson 05 explains its rearranged fields.

For a backward example at PC=`0x20` with displacement −4, the target is `0x1C`. In base-only RV32I a conditional branch has no delay slot. The sequential next instruction is not automatically executed if the branch is taken. No general status flag register is consulted for `beq`; the source operands are compared directly.

### 9.3 Scaled index: introductory cross-ISA example

An array is an ordered sequence of elements. If elements of size s bytes are laid out contiguously from base B, the byte address of zero-based element i is `B + i × s`. A further displacement d can identify a position relative to that element. This is address arithmetic, not a guarantee that the location lies inside an allocated buffer.

Some x86 addressing forms support a memory operand described by `base + index × scale + displacement`. For the following example, assume ordinary 64-bit address-size arithmetic with zero additional segment base and valid mapped data; x86 supports scale factors 1, 2, 4 or 8 in such forms. Given base=`0x1000`, index=3, scale=4, displacement=8:

1. Index × scale = 3 × 4 = 12 bytes.
2. Add displacement: 12 + 8 = 20 bytes = `0x14`.
3. Add base: `0x1000 + 0x14 = 0x1014`.

RV32I's ordinary load/store has no combined scaled-index addressing field. A compiler or programmer can calculate an equivalent address using other arithmetic instructions, then perform a base-plus-displacement access. For example, if x5=`0x1000` and x6 already contains the scaled byte offset 12, the supplied sequence below computes a comparable address:

```asm
add x7,x5,x6      # x7 = 0x100C
lw  x8,8(x7)      # EA = 0x1014; load word at EA
```

This is reading supplied assembly, not a requirement to implement an array program. Do not paste x86 syntax into a RISC-V simulator. A register used as a base need not be the original array base; intermediate addresses are ordinary register values.

## 10. Integrated worked trace

Consider a small continuation of the earlier lesson. Initial state: PC=`0x20`, x5=`0x1000`, x6=7, x7=0, x8=0, `M32[0x1004]=3`, `M32[0x1008]=0`. Assume the three words at `0x1000`, `0x1004`, `0x1008` are valid aligned synthetic data; all instructions below are supplied and no external memory is touched. Arithmetic results are 32-bit values. Only the listed registers and memory words are relevant.

| Pre-PC | Instruction | Calculation | State update | Next PC |
|---|---|---|---|---|
| `0x20` | `lw x7,4(x5)` | EA=`0x1004` | x7←3; memory unchanged | `0x24` |
| `0x24` | `add x8,x6,x7` | 7+3=10 | x8←10; no data-memory access | `0x28` |
| `0x28` | `sw x8,8(x5)` | EA=`0x1008` | M32[0x1008]←10; registers unchanged | `0x2C` |
| `0x2C` | `addi x5,x5,8` | `0x1000+8=0x1008` | x5←`0x1008`; no data-memory access | `0x30` |
| `0x30` | `lw x7,-4(x5)` | EA=`0x1004` | x7←3 (same value); memory unchanged | `0x34` |

Final state: x5=`0x1008`, x6=7, x7=3, x8=10, output word=10, input word=3, PC=`0x34`. Flags: N/A. The final load writes x7 even though its bit pattern does not change; distinguish a write action from a change of value. Notice that `addi` explicitly updates x5, but neither `lw` nor `sw` does so automatically. Five instructions are executed; this count is not a timing measurement.

## 11. Guided practical work

### 11.1 Paper exercise: address and byte lanes

Tools: paper or the Markdown learning notebook and an optional calculator for checking. No programming or simulator is required for the manual checkpoint.

Given B=`0x2000`, compute effective addresses for offsets 0, 4, 12 and −4. Determine whether B+2 is naturally aligned for a word. Then reconstruct a word from bytes `CD AB 00 00` in little endian. Use the following process for every address:

1. Write base and offset, labelling the offset as bytes.
2. Add or subtract in decimal or hex; show intermediate arithmetic.
3. Check modulo 4 and list the four byte addresses if aligned.
4. Keep computed EA separate from memory contents. Unless a value is provided, record it as unknown.

| Offset (bytes) | Expected EA | Aligned? | Byte addresses |
|---:|---|---|---|
| 0 | `0x2000` | Yes | `0x2000`–`0x2003` |
| 4 | `0x2004` | Yes | `0x2004`–`0x2007` |
| 12 | `0x200C` | Yes | `0x200C`–`0x200F` |
| −4 | `0x1FFC` | Yes | `0x1FFC`–`0x1FFF` |
| 2 | `0x2002` | No | Not a required word access |

The reconstructed word is `0x0000ABCD`. Alignment is not proof that any of these illustrative locations is mapped; do not actually read them from a host machine.

### 11.2 Notebook transfer task

Attempt the exercise already listed in `learning-notes.md` §5.7 before checking the solution: x5=`0x2008`, `lw x6,-4(x5)`, bytes `34 12 00 00` at the EA. Draw the four consecutive byte addresses and annotate the byte significance, the ALU's inputs and the final register value.

Solution: EA=`0x2004`, naturally aligned, bytes at `0x2004` through `0x2007`; x6 receives `0x00001234` (=4660). The data memory and x5 are unchanged; PC advances four on successful completion. The numerical word is not the address.

### 11.3 Optional simulator observation (not the assessed lab)

Use only the approved Ripes RV32 single-cycle setup described in the module README and the later guided lab. No real device memory, privileged access, paid compute or downloaded untrusted executable is needed. This exercise is optional; the full simulator setup and evidence procedure belong to `Labs/01-trace-a-tiny-instruction-sequence-in-a-simulator-guided-lab.md`.

When the supplied lesson 06 fixture is available and the selected RV32I configuration is confirmed, locate the actual data base B in its listing or memory view. Record the PC and x5 just before the supplied output store. Predict B+8 and its four byte addresses. Step the store in the model, inspect the data memory and verify the byte order or equivalent word display. If the GUI groups words instead of bytes, do not claim to have observed individual bytes unless you can inspect them. Step the subsequent supplied load (and any intervening instructions along the actual branch path), compare its register result, and record actual observations. Stop at the fixture's designated stop marker before executing unrelated instructions. If the fixture, configuration or memory view is unavailable, mark U (unknown/unobserved) with reason; do not guess actual addresses or outputs.

| Evidence field | Learner entry |
|---|---|
| Simulator version and model; enabled extensions | ___ |
| Supplied fixture and actual P/B | ___ |
| Pre-instruction PC, base and offset | ___ |
| Predicted EA and byte values (D) | ___ |
| Observed address and word/bytes (O or U + reason) | ___ |
| Observation evidence reference | ___ |
| First divergence, correction and fresh retest | ___ |

Predicted values are D (derived); S identifies source-supported facts, O identifies actual observations, and U identifies unknown/unobserved results. Never promote a prediction into O. Never edit the initial prediction to hide a mismatch. Instead check the actual base, instruction, signed displacement, byte display, execution point and write enable, then retest.

## 12. Engineering relevance, trade-offs and boundaries

| Engineering area | Why addressing matters |
|---|---|
| Software and backend engineering | Array indices, buffer bounds, serialization and compiled code |
| Data engineering | Byte offsets and fixed-width fields in binary records; avoid confusing record size and byte position |
| Distributed systems | Explicit byte-order and field-width conventions in binary protocols; network formats define their own order |
| DevOps and reliability | Diagnose architecture or binary-compatibility problems without treating arbitrary host addresses as accessible |
| ML and deep learning | Tensor buffers and strides expressed in bytes or elements depending on the API; distinguish the units before using them |
| AI infrastructure | Data layout affects locality and memory traffic; measurement and cache/GPU internals belong to later modules |

Explicit load/store addressing makes operand roles comparatively simple in RV32I, but more complex address expressions may require extra instructions. Rich addressing forms can reduce the number of explicit address calculations in a program while increasing encoding and implementation complexity. A limited immediate width saves instruction bits but limits how far one instruction can reach from its base. Alignment can simplify access and improve efficiency on some implementations; misaligned behavior and performance are architecture/environment dependent. Endianness is a representation convention, not a guarantee of performance. Instruction count alone cannot determine execution time.

Do not assume that every tensor is contiguous or that every API uses byte strides. Later lessons address memory hierarchy (module 05), address translation (module 09), compilers and runtimes, and performance measurement. Do not confuse this module's lesson 05 on instruction encodings with downstream module 05 on memory architecture.

## 13. Common mistakes and troubleshooting

| Mistake | Correction |
|---|---|
| Treating x5 as address 5 | x5 identifies a register; its contents supply the address |
| Treating a word address as the stored word | Evaluate memory contents separately from EA |
| Multiplying displacement 8 by 4 again | RV32I load/store immediates are byte offsets |
| Treating `0xFFC` as +4092 in a signed 12-bit field | Sign extend; the displacement is −4 |
| Thinking `0x1008+4=0x10012` | Hexadecimal addition gives `0x100C` |
| Treating any even address as word aligned | Word access needs divisibility by four |
| Assuming an aligned address is mapped | Alignment, mapping and authorization are separate |
| Reversing individual bits for little endian | Only the byte ordering is at issue |
| Using PC+4 as the RV32I branch base | Use the current branch PC |
| Thinking a load increments its base register | Ordinary RV32I `lw`/`sw` do not automatically update the base |
| Claiming a register write from a visible ALU signal | Check instruction semantics, write enable and actual state |
| Applying x86 scaled-index syntax to RV32I | Compute the index contribution separately |
| Calling a derived answer a simulator result | Record D until a real observation with evidence exists |

## 14. Independent practice and knowledge assessment

Close the earlier examples and solve these on paper. Write complete reasoning, including units, widths, and any missing assumptions. Do not read the key until the first attempt is recorded.

### A. Concepts

1. Explain the difference between `x5`, `R[x5]`, `EA` and `M32[EA]` using your own example.
2. Why can the same ALU output be a register result in one instruction and a data-memory address in another?
3. Why does having a 32-bit address space not prove 4 GiB of installed or accessible RAM?
4. Why is a naturally aligned address not necessarily a valid address for a load?
5. Distinguish immediate and register operands, register-indirect and base-plus-displacement addressing, and PC-relative addressing.
6. Explain why an unauthorized host-memory access is not an acceptable educational lab.

### B. Address arithmetic and byte order

7. B=`0x3008`. Find EA for offsets +12 and −8. Check alignment and list all four byte addresses for each.
8. B=`0x4000`. Is B+6 word aligned? Is it halfword aligned? Explain.
9. Interpret `0xFF8` as a signed 12-bit immediate. Given base=`0x3010`, calculate EA and alignment.
10. Can +2048 and −2048 each be encoded in a single ordinary RV32I `lw` immediate field? Justify.
11. Store `0xA1B2C3D4` at aligned address `0x5000` in little endian. Draw the four byte lanes with addresses.
12. Reconstruct a little-endian word from `EF BE AD DE`. What would the numerical word be if interpreted as big endian?
13. Starting at B=`0x6000`, what is the address of element 5 of a contiguous array of four-byte elements, with zero-based indexing? How does this differ from displacement +5 bytes?
14. Choose your own aligned base, a positive signed offset and a negative signed offset, both multiples of 4 and in the encodable range. Compute both EAs, check alignment and draw their word-byte lanes. Explain the access-validity assumptions. This item has no fixed answer.

### C. Instruction and architectural reasoning

15. Given PC=`0x40`, x5=`0x7000`, x6=`0x11223344`, `M32[0x7004]=0`, trace `sw x6,4(x5)` then `lw x7,4(x5)`. Include EA, bytes, register/memory updates, next PC and unchanged state.
16. Given branch PC=`0x60`, signed displacement −8, and x9=0, predict next PC for `beq x9,x0,target`. Repeat with x9=1. Do not use data base x5.
17. A conceptual x86 memory operand uses base `0x8000`, index 5, scale 4 and displacement 12. Compute EA. Could a single ordinary RV32I load express those three independently variable components in its operand encoding? Explain.
18. Given x5=`0x9000` and `M32[0x9008]=42`, compare `addi x6,x5,8` and `lw x7,8(x5)` in terms of numerical outputs and data-memory access.
19. A simulator memory word display reads `0x0000000A`. Does this alone prove you observed each individual byte or an actual store instruction? Explain what evidence would be necessary.

## 15. Answer key and remediation

### A. Conceptual answers

1. x5 names register 5; R[x5] is its stored value, e.g. `0x1000`. EA may be R[x5]+4=`0x1004`; M32[EA] is the word there, e.g. 3, if supplied or observed.
2. The decoder controls operand selection, memory operation and writeback. The ALU computes bits; control determines their use.
3. 2^32 is the number of possible byte-address patterns; actual mapping, physical capacity and access rights are not established by that number.
4. Divisibility by the access size is only one condition. The memory must also be accessible under the execution environment.
5. Immediate = encoded constant; register = stored operand; register-indirect = memory addressed by register; base-plus-displacement = memory addressed by register plus offset; PC-relative = target relative to PC in the branch example.
6. A lab must be limited to authorized synthetic data and supported simulator interfaces. A raw host address is neither automatically valid nor authorized.

### B. Numerical answers

| Question | Expected reasoning and answer |
|---|---|
| 7 | +12: `0x3014` through `0x3017`; −8: `0x3000` through `0x3003`; both divisible by 4. |
| 8 | `0x4006`: remainder 2 modulo 4, so not word aligned; remainder 0 modulo 2, so halfword aligned. |
| 9 | 4088−4096=−8; `0x3010−8=0x3008`; aligned. |
| 10 | +2048 is outside −2048..2047; −2048 is encodable (`0x800`). |
| 11 | At `0x5000`, `0x5001`, `0x5002`, `0x5003`: `D4 C3 B2 A1`. |
| 12 | Little endian `0xDEADBEEF`; big endian `0xEFBEADDE`. |
| 13 | 5×4=20=`0x14`; EA=`0x6014`. Offset +5 means `0x6005`, not element 5. |
| 14 | Answers vary. Check signed range, base plus signed byte displacement, modulo 4, four consecutive addresses and explicit mapping assumption. |

### C. Instruction reasoning answers

15. Store at PC `0x40`: EA=`0x7004`; bytes `44 33 22 11` at `0x7004`–`0x7007`; x5 and x6 unchanged; PC=`0x44`. Load at `0x44`: same EA, x7←`0x11223344`, data memory unchanged, PC=`0x48`. Flags N/A. Other registers and memory are unchanged by these operations.
16. x9=0: branch taken, `0x60−8=0x58`. x9=1: not taken, `0x60+4=0x64`. No register or data-memory write.
17. 5×4+12=32=`0x20`; EA=`0x8020`. Ordinary RV32I loads encode a base plus signed 12-bit displacement, not independent scaled-index and base register operands; calculate the index contribution separately.
18. x6←`0x9008` without data-memory access; x7←42 by reading the word at `0x9008`. Both preserve x5 and memory.
19. A displayed word supports the observed word only if you actually saw it and documented the run. To establish a store action, capture initial state, instruction, effective address, step and resulting state; to claim individual byte observation, use an actual byte-level view or explicitly distinguish reconstructed bytes (D) from observed bytes (O).

If an answer is wrong, classify the first error: operand selection, signed immediate, arithmetic, unit, alignment, byte significance, state update or evidence classification. Revisit the relevant section and solve a fresh variant with different numbers. For a branch error, re-read §9.2 and use a different aligned current PC and displacement. For a byte-order error, draw byte lanes before calculating. Record the initial answer, correction and new independent result in `learning-notes.md` rather than simply copying the key.

## 16. Mastery and completion gate

Use the module mastery scale: 0 = cannot explain/perform, 1 = guided, 2 = independently correct with reasoning. Score each required competency separately. No average compensates for a missed core competency; safety and evidence-integrity vetoes apply independently. The optional simulator observation does not replace the assessed lab or project later in the module.

| Required competency | Evidence for score 2 |
|---|---|
| Distinguish address and contents | Explain own example with register index, base, EA and memory value |
| Byte addressing | Correctly label all four byte addresses of an aligned word |
| Effective address | Correct roadmap offsets 0, 4, 12, −4, plus independently chosen positive and negative offsets |
| Immediate sign extension and units | Correctly interpret negative and boundary values without scaling offsets |
| Alignment | Correctly check B+2 and fresh aligned/misaligned examples; distinguish accessibility |
| Byte order | Correctly reconstruct `CD AB 00 00` and solve fresh store/reconstruction examples |
| Load/store state | Correct fresh trace including unchanged registers, memory effects and PC |
| PC-relative addressing | Correct branch outcomes using current PC; no data base or PC+4 confusion |
| Comparative addressing concepts | Explain modes without implying universal syntax; compute the scaled-index example |
| Evidence and safety | Separate D/O/U, explain authorization, avoid fabricated observations |

Before continuing, independently complete all core items at level 2. Required practice includes the roadmap calculations and byte lanes, at least one independently selected positive and negative offset, and the address-versus-content explanation. Add one annotated diagram, one calculation, one limitation, one downstream connection, an independent attempt and any correction/retest to the notebook. Learner mastery remains pending until demonstrated; this document does not certify completion.

## 17. Summary and handoff

- A byte address identifies a location; a word occupies four consecutive byte addresses in RV32I.
- Ordinary RV32I load/store EA is base-register content plus a sign-extended 12-bit byte displacement in 32-bit arithmetic.
- Alignment requires a word address divisible by four, but mapping and access validity are separate.
- Little-endian memory stores the least significant byte at the lowest address.
- Instruction semantics determine whether a computed value is a register result, a memory address or a control-flow target.
- A conditional branch in our model uses a displacement relative to the current PC, not the data base or PC+4.
- Addressing modes and their encodings vary across ISAs; do not transfer syntax or implementation assumptions blindly.

**Next lesson:** [08-fetch-decode-execute-and-writeback.md](08-fetch-decode-execute-and-writeback.md). You will integrate instruction fetch, decode, execution, memory access, writeback and next-PC selection into complete architectural state transitions. Proceed only after independently satisfying this lesson's gate.
