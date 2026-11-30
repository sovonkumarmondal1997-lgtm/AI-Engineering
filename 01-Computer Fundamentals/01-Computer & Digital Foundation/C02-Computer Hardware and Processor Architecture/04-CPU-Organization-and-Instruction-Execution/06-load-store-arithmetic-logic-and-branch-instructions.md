# 06 — Load, Store, Arithmetic, Logic and Branch Instructions

**Instructional version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Phase:** B — Encoding, execution and instruction reading  
**Depth:** Master now — functional effects and manual state traces of the specified RV32I subset; introductory — engineering trade-offs and other ISA approaches.

**Previous lesson:** [05-opcodes-operands-and-machine-code.md](05-opcodes-operands-and-machine-code.md)  
**Learning record:** [learning-notes.md](learning-notes.md) · [Module README](README.md)

## 1. Introduction: how instructions turn data into results

Suppose a program needs to read two quantities from memory, add them, save the sum, and decide whether another calculation is needed. The CPU does not receive that whole problem as a single English sentence. It executes a sequence of encoded operations. Each operation has a precisely defined effect.

A load brings a value from data memory into a register. Arithmetic computes a numerical result. Logic operates on corresponding bits. A store transfers a register value into data memory. A branch decides which instruction comes next. Together these categories enable much of the computation performed by software, from a small calculator to a service processing millions of records.

The previous lesson taught you to interpret the bits of a machine instruction. This lesson asks a different question: **given that the instruction has been decoded, what happens to the computer's state?** You will read supplied assembly, predict its effects, and verify your reasoning. You do not need to write an assembly program.

### 1.1 Why this matters

Instruction semantics connect the architectural contract of lesson 04 to the datapath of lesson 02. The instruction tells us what must happen; the datapath and control logic implement it. Knowing both prevents common errors such as confusing an effective address with the data at that address, expecting every instruction to write a register, or treating a conditional branch as a numerical calculation.

### 1.2 Learning objectives

By the end, you should independently be able to:

- Distinguish data-memory reads, data-memory writes, numerical computation, bitwise computation and control flow.
- Read the ten instructions `lw`, `sw`, `add`, `sub`, `addi`, `and`, `or`, `xor`, `beq` and `bne` in their supplied syntax.
- Identify source registers, destination registers, immediates, addresses and branch targets without confusing their values with their identifiers.
- Predict fixed-width arithmetic and bitwise results, effective addresses and conditional next-PC choices.
- Explain how register-file ports, the ALU, control signals, memory interfaces and writeback cooperate for each category.
- Trace both prescribed variants of the same eight-instruction sequence, plus its unexecuted stop marker, including the skipped instruction and unchanged state.
- Count dynamically executed instructions, distinguish count from time, and record predictions separately from observations.

## 2. Prerequisites and readiness

Retrieve the following from the preceding modules before beginning:

| Prior knowledge | Why needed |
|---|---|
| Module 01: CPU, RAM and stored information | Distinguish computation from memory storage. |
| Module 02: binary, hexadecimal, signed integers and byte order | Interpret register patterns, offsets and fixed-width results. |
| Module 03: Boolean gates, ALU, registers and enables | Understand operations and state changes. |
| Lesson 01: stored programs | Relate PC and instruction fetch to execution. |
| Lesson 02: datapath and control unit | Trace operands, memory and writeback. |
| Lesson 03: registers, PC and flags | Understand architectural state and direct comparisons. |
| Lesson 04: ISA versus implementation | Separate instruction effects from internal timing. |
| Lesson 05: opcodes and instruction fields | Read register names, immediates and branch encodings. |

Answer without looking at the key below:

1. What is `0xA` in decimal and four-bit binary?
2. What is `1010 AND 0011`?
3. What signed 12-bit value does `0xFFF` represent?
4. What is the difference between register `x5` and the number held in `x5`?
5. If register write enable is off, does an ALU output necessarily change a register?
6. What is the next PC after a normal four-byte instruction at `0x10`?
7. Does RV32I integer `add` update a general architectural condition-code register?

**Readiness key (after attempting):** 1. 10 and `1010`. 2. `0010`. 3. −1. 4. One is a register identifier; the other is its contents. 5. No. 6. `0x14`. 7. No. Revisit the relevant prerequisite for any missed answer. These are local readiness checks, not replacements for the module admission diagnostic.

## 3. Model, notation and boundaries

We use the ratified RV32I base integer ISA, version 2.1, with 32-bit integer registers (`XLEN=32`) and no compressed instructions. The educational examples assume a single sequential instruction trace, valid mapped synthetic memory, aligned four-byte data words and little-endian data storage. No interrupts, exceptions, system calls, memory-mapped devices or concurrent agents intervene. Real implementations may overlap instructions, but the architectural effects in these examples must agree with the specified semantics.

| Notation | Meaning |
|---|---|
| `R[xn]` | Current 32-bit pattern in register xn. |
| `M32[a]` | 32-bit data word beginning at byte address a. |
| `PC` | Byte address of the current instruction in the trace. |
| `P`, `B` | Program entry and synthetic data base, respectively. |
| `rd`, `rs1`, `rs2` | Destination and first/second source register identifiers. |
| `k`, `imm` | Encoded immediate value, interpreted according to the instruction. |
| `sext` | Sign extension: copy the sign bit into the new upper bits. |
| `EA` | Effective address used by a data-memory operation. |
| `←` | Update state; not mathematical equality. |
| `0x`, `0b` | Hexadecimal and binary prefixes. |
| `T`, `N` | Branch taken and not taken. |

Register x0 always reads zero; writes to it are discarded. A normal non-branch instruction advances PC by four bytes. Register arithmetic and effective-address addition keep the low 32 bits. RV32I has no general integer NZCV/RFLAGS-style condition register; the flags column is N/A. A word means four bytes in this lesson, not necessarily on every ISA. The data-memory notation is architectural: it does not imply every load reaches physical RAM.

The addresses `P=0x00000000` and `B=0x00001000` are explanatory values, not mandatory Ripes addresses. In a real simulator run use the actual program and data layout. Detailed addressing modes follow in lesson 07; integrated fetch/decode/execute follows in lesson 08. Pipeline timing, speculation, cache behavior, privileged execution, complete ISA coverage and assembly-program construction are outside this lesson's mastery requirements.

## 4. The load-store principle

RV32I is a load-store instruction set: the integer arithmetic and logical operations studied here use registers or an encoded constant, while explicit load/store instructions transfer data between registers and data memory. Instruction fetch is a separate memory operation needed to obtain the program itself. Do not interpret the load-store principle as a claim that arithmetic instructions require no instruction fetch.

A register is a small piece of CPU state. Memory holds a much larger collection of addressable bytes. To calculate with a value stored in memory, the normal pattern is load it, operate on it in the registers, then store the result if needed.

```text
                      Instruction fetch and decode
                                 |
                                 v
 [Data memory] -- load --> [Register file] -- operands --> [ALU]
       ^                          ^                          |
       |                          +------ writeback ---------+
       +---------- store ---------+

 [Current PC] --> next-PC selection <--- comparison / branch control
                      |
                      v
                  [Next PC]
```

The load/store arrows represent data transfers, not a physical wiring diagram. An address is generated separately by the datapath. An ALU result may be a computed number or an address; writeback and memory enables decide its use. A branch may use a comparator and target adder rather than an ALU result stored in a register.

| Category | Reads | Writes (apart from next PC) | Typical purpose |
|---|---|---|---|
| Load | Base register and data memory | Destination register, unless x0 | Retrieve an operand. |
| Store | Base and data registers | Data memory | Preserve a result in memory. |
| Arithmetic | Source register(s), possibly immediate | Destination register, unless x0 | Compute a numeric result. |
| Logic | Source registers in our subset | Destination register, unless x0 | Select, combine or toggle bits. |
| Branch | Comparison registers and current PC | No general register or data-memory write | Select the next instruction. |

Other ISAs may support an arithmetic instruction with an operand directly in memory. The explicit RV32I approach makes the distinction between transfer and register computation easy to trace, but can require additional instructions. It is not a universal description of all CPUs.

## 5. Reading instruction syntax and the architectural contract

An assembly mnemonic is a readable operation name; the operands specify where to obtain inputs or place results. In `add x8,x6,x7`, `add` is the mnemonic, x8 is the destination, x6 and x7 are source registers. Their numeric identifiers are not the values being added. In `lw x6,4(x5)`, x5 is a base register and 4 is a byte offset. The parentheses do not mean multiplication.

| Instruction | Functional effect (RV32I) | Key caution |
|---|---|---|
| `lw rd,k(rs1)` | R[rd] ← M32[R[rs1]+sext(k)] | aligned synthetic word; memory unchanged |
| `sw rs2,k(rs1)` | M32[R[rs1]+sext(k)] ← R[rs2] | no destination register |
| `add rd,rs1,rs2` | R[rd] ← low 32 bits of sum | x0 discards write |
| `sub rd,rs1,rs2` | R[rd] ← low 32 bits of difference | signed overflow does not trap here |
| `addi rd,rs1,k` | R[rd] ← low 32 bits of R[rs1]+sext(k) | 12-bit signed immediate |
| `and/or/xor rd,rs1,rs2` | corresponding bitwise operation | not Boolean truthiness of whole integers |
| `beq rs1,rs2,label` | PC ← target if equal else PC+4 | no flag register or rd |
| `bne rs1,rs2,label` | PC ← target if unequal else PC+4 | compare bit patterns |

The notation `and/or/xor` abbreviates three distinct mnemonics, not a literal assembly instruction. For the first six rows, including all three logic operations, the next PC is normally PC+4; for branches the condition selects the next PC. All unlisted architectural state holds under our assumptions. A write to x0 has no effect on its value, but a load to x0 still performs its architecturally required access, including any applicable exceptions or side effects outside the simple lab model.

### 5.1 From the encoding to an operation

Recall lesson 05: the opcode selects an instruction class; function fields distinguish operations within that class. Register indices select ports of the register file. The immediate generator reconstructs the encoded constant. The control unit selects the ALU operation, data-memory access, register writeback and next PC.

| Mnemonic(s) | Format | Major opcode (hex) | funct3 (binary) | funct7 if applicable (binary) |
|---|---|---|---|---|
| `lw` | I | 0x03 | 010 | — |
| `sw` | S | 0x23 | 010 | — |
| `add`, `sub` | R | 0x33 | 000 | 0000000, 0100000 |
| `addi` | I | 0x13 | 000 | — |
| `and`, `or`, `xor` | R | 0x33 | 111, 110, 100 | 0000000 |
| `beq`, `bne` | B | 0x63 | 000, 001 | — |

For example, `0x00730433` decodes as `add x8,x6,x7`: the register fields designate x6 and x7, and the destination field designates x8. The encoding does not contain the current register contents. The same machine word can compute different results when the registers contain different data.

## 6. Load and store instructions

### 6.1 Effective address: location versus value

For these instructions the effective address is the low 32 bits of the base register plus the sign-extended offset:

`EA = (R[rs1] + sext(k)) mod 2^32`

Here `mod 2^32` means keep the 32-bit result, wrapping if needed. The signed 12-bit immediate represents −2048 through +2047 bytes. A word offset is not automatically multiplied by four. A byte address of `0x1004` identifies a location; it does not tell you which bits are stored there.

In our valid synthetic fixture x5 contains `0x1000`. Offset 4 selects `0x1004`. A word starts at that address and occupies four consecutive bytes. Because `0x1004` is divisible by four, it is naturally word-aligned. Use aligned mapped words for all activities; misaligned behavior depends on the execution environment and is not explored here.

### 6.2 Load word — `lw`

`lw x7,4(x5)` reads a 32-bit word at the calculated address and copies its bits into x7. It does not remove the memory value or change x5.

Assume PC=`0x04`, x5=`0x1000`, x7=0, and `M32[0x1004]=3`.

1. Decode the base x5, destination x7, and offset +4.
2. Read x5; extend offset 4 to 32 bits.
3. Compute `0x1000 + 0x00000004 = 0x1004`.
4. Read the four bytes at that synthetic address. In our little-endian model they are `03 00 00 00`.
5. The reconstructed word is `0x00000003` (decimal 3); write that pattern into x7.
6. Advance PC to `0x08`. Memory and other registers remain unchanged.

```text
 x5 = 0x1000 ----\
                  [Address adder] --> EA 0x1004 --> [Data memory]
 immediate +4 ---/                                      |
                                                       3
                                                        v
                              x7 <--- [Writeback selects memory]
```

A load copies bits, not a signed or unsigned type label. In RV32I the loaded word already spans the full integer register width. The same 32-bit pattern can later be interpreted differently by different instructions.

### 6.3 Store word — `sw`

`sw x8,8(x5)` copies the 32-bit pattern in x8 into data memory at `R[x5]+8`. The first operand is a source register, not a destination. No `rd` field exists in the S-format.

Assume PC=`0x10`, x5=`0x1000`, x8=10 and `M32[0x1008]=0`.

1. Decode data source x8, base x5, offset 8.
2. Compute `0x1000 + 0x00000008 = 0x1008`.
3. Read x8, which contains `0x0000000A`.
4. Select the address and enable the memory write. The word at `0x1008` becomes `0x0000000A`.
5. In little-endian order the updated bytes at `0x1008` through `0x100B` are `0A 00 00 00`.
6. Register writeback is disabled; x5 and x8 hold their previous values. PC becomes `0x14`.

```text
 x5 = 0x1000 --\
                [Address adder] --> EA 0x1008 --+
 immediate 8 --/                               v
 x8 = 10 -------------------------------> [Data memory]
                                           write enabled
                                  No register writeback
```

A store may change memory even though it changes no general-purpose register. Conversely, an address calculation is not itself a write. The memory interface must receive the write control. A store to ordinary RAM does not imply that the data was durably written to a disk; persistence belongs to module 06 of the computer fundamentals stage.

## 7. Arithmetic instructions

### 7.1 ADD: addition of two register values

`add x8,x6,x7` means `R[x8] ← (R[x6] + R[x7]) mod 2^32`.

Given x6=7 and x7=3:

```text
  0111  (7)
+ 0011  (3)
------
  1010  (10)
```

This four-bit display abbreviates the low bits of 32-bit values with leading zeros. The 32-bit result is `0x0000000A`. x8 receives 10; x6 and x7 remain unchanged. The ALU adds the inputs and the writeback mux selects the ALU result. No data-memory load or store is requested.

### 7.2 SUB: ordered subtraction

`sub x8,x6,x7` means `R[x8] ← (R[x6] − R[x7]) mod 2^32`. The order matters.

With x6=7, x7=3, the result is 4. Reverse the sources and the mathematical result is −4. A negative result can be represented as a 32-bit two's-complement pattern by adding `2^32`:

`2^32 − 4 = 4,294,967,292 = 0xFFFFFFFC`.

This pattern represents −4 as signed and 4,294,967,292 as unsigned. There is one stored bit pattern, not two separately stored results. Subtraction can be implemented by addition of the two's complement of the second operand, but the ISA does not dictate a specific ALU circuit.

### 7.3 ADDI: an immediate rather than a second source register

`addi x10,x8,-1` uses x8 and the signed immediate −1, not register x1. With x8=10:

- The 12-bit immediate is `0xFFF`.
- Sign extension produces `0xFFFFFFFF`, interpreted as −1.
- Adding 10 and −1 gives 9; keeping the low 32 bits gives `0x00000009`.
- x10 receives 9; x8 holds 10.

`addi x6,x0,7` similarly sets x6 to 7 because x0 reads zero. It is an actual arithmetic instruction and does not require a load from data memory.

### 7.4 Width, wraparound and x0

A 32-bit integer register represents `2^32` possible bit patterns. The unsigned range is 0 through 4,294,967,295; the signed two's-complement range is −2,147,483,648 through +2,147,483,647.

| Inputs and operation | Low 32-bit result | Interpretation |
|---|---|---|
| `0xFFFFFFFF + 1` | `0x00000000` | Unsigned wrap to zero; −1 + 1 = 0 in signed interpretation. |
| `0x7FFFFFFF + 1` | `0x80000000` | Signed mathematical sum exceeds representable range; pattern represents −2,147,483,648. |
| `0x00000000 - 1` | `0xFFFFFFFF` | Signed −1; unsigned maximum. |
| `add x0,x6,x7` with 7 and 3 | x0 remains `0x00000000` | The computed result 10 is not written to architectural x0. |

These base integer operations do not trap on arithmetic overflow and do not update a general saved condition-code register. Software can explicitly check bounds when necessary. Do not report mathematical overflow as an observed RV32I flag.

## 8. Logical instructions: bitwise AND, OR and XOR

A bitwise operation treats corresponding bits independently. Unlike arithmetic addition, these operations do not propagate carries from one bit position to another. Recall the Boolean gates from module 03.

| Input A | Input B | AND | OR | XOR |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 |

- **AND:** retain a 1 only where both input bits are 1. A mask can select particular bits.
- **OR:** produce a 1 where either input has a 1. A mask can set selected bits without clearing existing ones.
- **XOR:** produce a 1 where input bits differ. A mask can toggle selected bits.

### 8.1 Worked example: apply all three to 10 and 3

Given x8=`0x0000000A` and x7=`0x00000003`, the upper 28 bits are zero. Work on the low four bits:

```text
 A = 1010   (10)
 B = 0011   (3)
     ----
 AND 0010   (2)
 OR  1011   (11)
 XOR 1001   (9)
```

| Instruction (each starts with the same sources) | Destination result |
|---|---|
| `and x9,x8,x7` | `0x00000002` |
| `or x9,x8,x7` | `0x0000000B` |
| `xor x9,x8,x7` | `0x00000009` |

In each case the ALU selects the corresponding logic function, memory is unchanged, and PC advances four bytes. These are independent examples, not claims that all three were executed in the required fixture.

### 8.2 Masks and useful invariants

A mask is a bit pattern specifying which bits an operation should affect. If a status word is `0x000000B5` (`10110101` in its low byte), AND with `0x0000000F` (`00001111`) leaves `0x00000005`. OR with `0x00000002` sets bit 1, giving `0x000000B7`. XOR with `0x00000001` toggles bit 0, giving `0x000000B4`. These are independent operations from the same starting value.

For any 32-bit pattern A, `A AND A = A`, `A OR 0 = A`, `A XOR A = 0`, and `A AND 0 = 0`. Use them to sanity-check results. Whole-integer truthiness is different: both 10 and 3 are nonzero, but their bitwise AND is 2, not necessarily 1. A result of zero means all output bits are zero, not that both original values were zero.

## 9. Branch instructions and control flow

A conditional branch changes which instruction executes next based on a comparison. **Taken** means the target address becomes the next PC; **not taken** means execution falls through to the next sequential instruction. A not-taken branch is still an executed instruction.

RV32I `beq` compares two register bit patterns for equality; `bne` compares for inequality. They do not need a saved architectural flags register. Equality does not depend on whether you interpret the same-width bit patterns as signed or unsigned.

### 9.1 Branch target arithmetic

The branch displacement is a signed byte offset reconstructed from the B-format. It is added to the current instruction's PC, not PC+4. In these fixtures all branch targets are four-byte aligned. The encoding can express even displacements from −4096 through +4094; an instruction-address-misaligned taken target is not valid for our RV32I-only setup.

`target = (PC + displacement) mod 2^32`

`fall-through = (PC + 4) mod 2^32`

At `PC=0x14` (20 decimal), `beq x9,x0,skip` has a target at `0x1C` (28 decimal). The displacement is `28−20=+8` bytes. If x9 equals zero the next PC is `0x1C`; otherwise it is `0x18` (24 decimal). The intervening instruction at `0x18` is executed only on the not-taken path in the supplied sequence.

```text
                         BEQ at PC 0x14
                               |
                       Are x9 and x0 equal?
                         /               \
                      yes                 no
                       |                   |
                  PC = 0x1C           PC = 0x18
                  skip instruction    execute instruction
                       |                   |
                       +<---- PC 0x1C -----+
```

For BNE, reverse the condition: branch if the two bit patterns are different. Both branch instructions leave source registers and data memory unchanged in our model; their primary architectural effect is choosing PC. There is no architectural delay slot in RV32I.

| x9 | Instruction | Outcome | Next PC from `0x14`, target `0x1C` |
|---|---|---|---|
| 2 | `beq x9,x0,skip` | N | `0x18` |
| 0 | `beq x9,x0,skip` | T | `0x1C` |
| 2 | `bne x9,x0,skip` | T | `0x1C` |
| 0 | `bne x9,x0,skip` | N | `0x18` |

## 10. Connecting instruction classes to the datapath

The following is a conceptual control table for the same single-cycle subset used in lesson 02. `MemRead` denotes a required data-memory read, not necessarily a literal hardware pin. `RegWrite` denotes an enabled register write request; x0 ignores it. A branch comparator can be a separate unit or part of an ALU.

| Instruction | Main operand/action | RegWrite | MemRead | MemWrite | Writeback | Next PC |
|---|---|---:|---:|---:|---|---|
| `add`, `sub` | rs1 and rs2, add/subtract | 1 | 0 | 0 | ALU | PC+4 |
| `addi` | rs1 and sign-extended immediate, add | 1 | 0 | 0 | ALU | PC+4 |
| `and`, `or`, `xor` | rs1 and rs2, bitwise | 1 | 0 | 0 | ALU | PC+4 |
| `lw` | base plus offset | 1 | 1 | 0 | Memory | PC+4 |
| `sw` | base plus offset; rs2 supplies data | 0 | 0 | 1 | None | PC+4 |
| `beq`, `bne` | compare rs1 and rs2; form target | 0 | 0 | 0 | None | Condition selects target or PC+4 |

Control determines which results are architecturally used. An internal wire can have a nonzero value even when its destination is not enabled. In a simplified synchronous single-cycle model, combinational signals settle between clock edges and state updates occur at the boundary. Actual memory timing and microarchitectural organization may differ. Functional traces below are not hardware timing measurements.

## 11. Integrated worked sequence — variant A (7 and 3)

This is the roadmap's guided-lab instruction sequence, relocated to synthetic addresses for hand tracing. It combines all the previously introduced mechanisms. The supplied assembly is for reading, not a requirement to write a program. Every trace in this section is an expected, derived result (D), not an observed simulator result.

### 11.1 Initial state and static instruction listing

Assume `P=0x00000000`, `B=0x00001000`, x5=B, x0=0, x6–x12 initially zero, and the following three mapped words:

| Word address | Initial word (hex) | Decimal value |
|---|---|---:|
| `0x1000` | `0x00000007` | 7 |
| `0x1004` | `0x00000003` | 3 |
| `0x1008` | `0x00000000` | 0 |

```asm
lw   x6, 0(x5)
lw   x7, 4(x5)
add  x8, x6, x7
and  x9, x8, x7
sw   x8, 8(x5)
beq  x9, x0, skip
addi x10, x8, -1
skip:
lw   x11, 8(x5)
stop:
addi x0, x0, 0
```

The labels `skip` and `stop` are names for instruction locations, not executable instructions. The final `addi x0,x0,0` is a sentinel: stop BEFORE executing it. There are eight computational instructions plus this marker in the static listing. The marker is not a hardware halt instruction. All examples use a defined stopping condition so the dynamic count is unambiguous.

| PC (hex) | Offset from P (decimal bytes) | Instruction | Machine word |
|---|---:|---|---|
| `0x00` | 0 | `lw x6,0(x5)` | `0x0002A303` |
| `0x04` | 4 | `lw x7,4(x5)` | `0x0042A383` |
| `0x08` | 8 | `add x8,x6,x7` | `0x00730433` |
| `0x0C` | 12 | `and x9,x8,x7` | `0x007474B3` |
| `0x10` | 16 | `sw x8,8(x5)` | `0x0082A423` |
| `0x14` | 20 | `beq x9,x0,skip` | `0x00048463` |
| `0x18` | 24 | `addi x10,x8,-1` | `0xFFF40513` |
| `0x1C` | 28 | `lw x11,8(x5)` | `0x0082A583` |
| `0x20` | 32 | `addi x0,x0,0` (stop) | `0x00000013` |

The instruction bytes are distinct from the contents of the data words at B. Their addresses are also distinct in this fixture. No particular physical memory organization is implied.

### 11.2 Step-by-step execution

1. At `0x00`, load from `0x1000+0=0x1000`. The word is 7; x6 becomes 7. PC advances to `0x04`.
2. At `0x04`, load from `0x1000+4=0x1004`. The word is 3; x7 becomes 3. PC advances to `0x08`.
3. At `0x08`, ADD computes 7+3=10 and writes x8. PC advances to `0x0C`.
4. At `0x0C`, AND compares corresponding bits of 10 (`1010`) and 3 (`0011`), producing 2 (`0010`). x9 becomes 2. PC advances to `0x10`.
5. At `0x10`, SW calculates `0x1000+8=0x1008` and writes the 32-bit pattern 10. x8 is not overwritten. PC advances to `0x14`.
6. At `0x14`, BEQ compares x9=2 with x0=0. They differ; branch not taken. Target is `0x1C`, but next PC is `0x18`. No data word or general register changes.
7. At `0x18`, ADDI computes 10−1=9 and writes x10. PC advances to `0x1C`.
8. At `0x1C`, LW reads the word at `0x1008`, now 10, and writes x11. PC advances to `0x20`. Stop without executing the sentinel.

### 11.3 Complete delta trace

A delta is the change between pre-instruction and post-instruction state. All unlisted values hold. Operands and addresses are taken from the **pre-instruction** state. Register values and memory words below are decimal unless prefixed with `0x`; PC and addresses are hex. Flags are N/A at every step.

| Step | Pre-PC | Instruction | Operand values / EA | Register delta | Data-memory action | Branch | Post-PC |
|---:|---|---|---|---|---|---|---|
| 1 | `0x00` | `lw x6,0(x5)` | EA=`0x1000` | x6: 0→7 | read 7 | — | `0x04` |
| 2 | `0x04` | `lw x7,4(x5)` | EA=`0x1004` | x7: 0→3 | read 3 | — | `0x08` |
| 3 | `0x08` | `add x8,x6,x7` | 7, 3 | x8: 0→10 | — | — | `0x0C` |
| 4 | `0x0C` | `and x9,x8,x7` | 10, 3 | x9: 0→2 | — | — | `0x10` |
| 5 | `0x10` | `sw x8,8(x5)` | EA=`0x1008`, data=10 | hold | `M32[0x1008]`: 0→10 | — | `0x14` |
| 6 | `0x14` | `beq x9,x0,skip` | 2, 0 | hold | — | N, target `0x1C` | `0x18` |
| 7 | `0x18` | `addi x10,x8,-1` | 10, −1 | x10: 0→9 | — | — | `0x1C` |
| 8 | `0x1C` | `lw x11,8(x5)` | EA=`0x1008` | x11: 0→10 | read 10 | — | `0x20` |

Notice that the branch step counts even though it did not take the target. The readback verifies the earlier store in our manual model. No load clears a word, and no instruction in this listing overwrites x5.

## 12. Guided variation — variant B (4 and 4)

Change only the two input words: `M32[0x1000]=4`, `M32[0x1004]=4`; the output word is again zero. Restore the initial register state, including x10=0, and PC=P. The static instructions and their machine encodings remain identical. Try predicting the full trace before reading the key.

### 12.1 Reason through the changed branch

The first two loads now produce x6=4 and x7=4. Addition gives x8=8. The AND computes:

```text
  1000  (8)
& 0100  (4)
------
  0000  (0)
```

The store saves 8 at `0x1008`. At `0x14`, x9=0 and x0=0, so BEQ is taken to `0x1C`. The instruction at `0x18` is not executed. Because nothing else writes x10, it remains its initial zero; the branch does not set x10 to zero. The final load writes 8 into x11.

### 12.2 Complete delta trace (answer key)

| Step | Pre-PC | Instruction | Operand values / EA | Register delta | Data-memory action | Branch | Post-PC |
|---:|---|---|---|---|---|---|---|
| 1 | `0x00` | `lw x6,0(x5)` | EA=`0x1000` | x6: 0→4 | read 4 | — | `0x04` |
| 2 | `0x04` | `lw x7,4(x5)` | EA=`0x1004` | x7: 0→4 | read 4 | — | `0x08` |
| 3 | `0x08` | `add x8,x6,x7` | 4, 4 | x8: 0→8 | — | — | `0x0C` |
| 4 | `0x0C` | `and x9,x8,x7` | 8, 4 | x9: 0→0 (write, same value) | — | — | `0x10` |
| 5 | `0x10` | `sw x8,8(x5)` | EA=`0x1008`, data=8 | hold | `M32[0x1008]`: 0→8 | — | `0x14` |
| 6 | `0x14` | `beq x9,x0,skip` | 0, 0 | hold | — | T, target `0x1C` | `0x1C` |
| 7 | `0x1C` | `lw x11,8(x5)` | EA=`0x1008` | x11: 0→8 | read 8 | — | `0x20` |

A write can store the same value that was already present, as the AND instruction illustrates. This differs from x10, whose instruction is skipped entirely. Observing an unchanged register by itself is not enough to prove whether its write enable was asserted.

### 12.3 Final state comparison

| State | Variant A (7,3) | Variant B (4,4) |
|---|---|---|
| x0 | `0x00000000` | `0x00000000` |
| x5 | `0x00001000` | `0x00001000` |
| x6 | `0x00000007` | `0x00000004` |
| x7 | `0x00000003` | `0x00000004` |
| x8 | `0x0000000A` | `0x00000008` |
| x9 | `0x00000002` | `0x00000000` |
| x10 | `0x00000009` | `0x00000000` |
| x11 | `0x0000000A` | `0x00000008` |
| x12 | `0x00000000` | `0x00000000` |
| M32[0x1000] | `0x00000007` | `0x00000004` |
| M32[0x1004] | `0x00000003` | `0x00000004` |
| M32[0x1008] | `0x0000000A` | `0x00000008` |
| PC | `0x00000020` | `0x00000020` |
| General condition flags | N/A | N/A |
| Executed instruction count | 8 | 7 |

All other registers and data bytes hold their initial values. The sole written data word is B+8. Its four little-endian bytes are `0A 00 00 00` for A and `08 00 00 00` for B.

```text
A: 00 -> 04 -> 08 -> 0C -> 10 -> 14 -> 18 -> 1C -> 20 (stop)
B: 00 -> 04 -> 08 -> 0C -> 10 -> 14 -------> 1C -> 20 (stop)
```

The PC paths above are hexadecimal addresses, including the final unexecuted sentinel. Count the pre-PC entries, not every address displayed. A contains three loads, one store, two arithmetic instructions, one logical instruction and one branch. B contains three loads, one store, one arithmetic instruction, one logical instruction and one branch. Neither count alone establishes runtime. A memory operation may cost different amounts depending on implementation and workload; detailed cycle calculations are lesson 10.

## 13. Practical work — paper trace now, simulator verification later

### 13.1 Guided worksheet

Use paper or your learner-owned copy of `learning-notes.md`. Do not use the answer key until your initial prediction is complete.

1. Copy the initial PC, relevant registers and three data words for variant A.
2. Locate each instruction in the static table. Label its category and underline its source operands.
3. For each step, copy the pre-PC, read the **current** operands, compute an address, arithmetic result, logic result or comparison as required, then record the intended state update and next PC.
4. Maintain the current register and memory state on a separate scratch table. Reuse updated values at the next step, never stale initial values.
5. Mark every store address and written pattern. Mark every branch outcome and skipped instruction.
6. Stop at the sentinel. Compare final values with the independent calculation from the initial inputs. Repeat from a fresh initial state for B.
7. Compare against the trace keys and record the first divergence, cause, correction and a fresh retest.

| Step | Pre-PC | Instruction | Pre-state operands / EA | Predicted register update | Predicted memory action | Branch T/N or N/A | Next PC |
|---|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Duplicate the blank row as needed. Do not fill a predicted value into a field labelled observed.

### 13.2 Optional preview of the simulator workflow

The full guided lab comes after lessons 01–09 (and lesson 10 for its count analysis), so this lesson does not require a completed simulation. If you already have an authorized, compatible Ripes installation and understand its safe setup, you may preview the supplied sequence. Otherwise complete the paper activity and leave simulator evidence pending.

Use the RV32 single-cycle processor with optional extensions disabled. Work only in the simulator with synthetic data. Do not execute the RISC-V binary on your host, access host memory addresses, require elevated permissions, enable memory-mapped devices or use paid compute. The simulation interface and addresses can differ across versions.

The following is a supplied fixture, not a program you need to author. The data directive initializes the words, and the text section contains instructions. The base register x5 must separately be initialized to the actual `values` address before stepping. Directives and labels do not retire as instructions.

```asm
.data
values: .word 7, 3, 0
.text
lw x6, 0(x5)
lw x7, 4(x5)
add x8, x6, x7
and x9, x8, x7
sw x8, 8(x5)
beq x9, x0, skip
addi x10, x8, -1
skip:
lw x11, 8(x5)
stop:
addi x0, x0, 0
```

- Inspect the assembled listing to identify P, the first instruction address, and B, the actual `values` address. Check the data words and alignment. If you cannot establish the addresses safely, stop and defer the exercise to the guided lab.
- Use the simulator's supported register initialization controls. Verify x5=B, x6–x12=0, x0=0 and PC=P before beginning; do not assume the reset values or addresses. Use relative offsets rather than forcing illustrative absolute addresses. Ensure the chosen fixture is in ordinary simulated data memory, not a device region.
- Step one instruction at a time. Compare pre- and post-state, including x5, x8 and memory after the store, and PC after the branch. The sentinel is at P+32; stop before it, not after it. Avoid running beyond the fixture.
- Reset/reload for the variation, replacing only `.word 7, 3, 0` with `.word 4, 4, 0`; verify initialization again. Compare the exact executed addresses and final state. Keep actual observations separate from expectations.
- Record simulator version, selected processor and extensions, actual P/B, initial values, step count, evidence paths and any mismatch. If the simulator does not provide a required observation, record unknown/unavailable with a reason. Do not claim that the exercise was performed merely by reading this document.

| Step | Predicted PC/reg/mem (D) | Actual PC/reg/mem (O, only after run) | Match? | Evidence reference / unavailable reason |
|---|---|---|---|---|
| ___ | ___ | Pending | Pending | ___ |

### 13.3 Diagnose discrepancies systematically

| Symptom | First checks |
|---|---|
| First load produces unexpected value | Is x5 the correct actual B? Are data initialized? Is the view showing bytes or words? |
| Store changes an unexpected location | Confirm rs1 and signed byte offset; do not multiply offset by four. |
| Register x8 appears to change during store | Distinguish ALU address output from actual register state; verify write enable. |
| Wrong branch destination | Use current PC plus displacement, not PC+4; inspect x9 before the branch and label address. |
| x10 nonzero after variant B | Verify initialization; distinguish a skipped write from reset; check dynamic PC path. |
| Negative result looks like a huge positive number | Compare hex patterns, signed and unsigned interpretations. |
| Count is one higher than expected | Check whether the sentinel was executed or a counter includes setup instructions. |

Keep original predictions and observations intact. Correct your reasoning in a separate dated note. A paper calculation is derived evidence, not an observation of a running CPU.

## 14. Independent practice and knowledge assessment

Complete these without looking at the key. Use the same RV32I assumptions unless a question says otherwise. All addresses are synthetic.

### 14.1 Foundational questions

1. Explain the load-store principle in your own words and give one counterexample to the claim that all ISAs use the same operand rules.
2. Which architectural state is written by `lw x7,4(x5)`, `sw x7,4(x5)`, `add x8,x6,x7` and `beq x6,x7,label`? Include the PC and the role of x0.
3. Why can a branch change control flow without writing a general-purpose register or a saved flags register?
4. Why is `R[x5]+4` not necessarily the value returned by a load?
5. Explain the difference between an instruction being executed and a branch being taken.

### 14.2 Calculation and control questions

6. Given x5=`0x2000`, x6=`0x12345678` and valid aligned mapped memory, predict the address and bytes written by `sw x6,-4(x5)`. Does x6 change?
7. Compute the low 32-bit result of `sub x8,x6,x7` if x6=3, x7=7. Interpret signed and unsigned.
8. Compute AND, OR and XOR for x6=`0x0000000C` and x7=`0x00000005`. Show four low bits of each result.
9. At PC=`0x28`, target=`0x1C`, x6=5 and x7=5. Find the signed displacement and next PC for BEQ and BNE independently. What if x7=6?
10. Fill RegWrite, MemRead and MemWrite for `add`, `addi`, `lw`, `sw`, `beq` without consulting section 10. Explain why RegWrite alone does not guarantee a change to architectural register contents.

### 14.3 Independent trace — learning-notes exercise

11. Initialize PC=0, x0=0, x5=`0x2000`, x6=6, x7=3, x8–x10=0, `M32[0x2004]=0` and all other state fixed. Trace the four supplied instructions, stopping before PC=`0x10` executes anything:

```asm
add x8, x6, x7
sw  x8, 4(x5)
lw  x9, 4(x5)
xor x10, x8, x9
```

Record each pre-PC, operands, changed state, data-memory access and next PC. Explain why the last XOR writes zero and why the result says nothing about a saved RV32I zero flag.

12. Fresh variation of the integrated fixture: independently use inputs 5 and 1, output word initially 0, and x6–x12 initially 0. Predict every dynamic PC and final x6–x11, output word and count. Explain whether changing data changes the machine code. Do not run the simulator before your prediction.

13. Counterexample: in variant B, suppose x10 initially held 99 instead of zero, with all other initialization the same. What would x10 contain at stop? Explain why a state invariant must state its initial condition.

### 14.4 Answer key and remediation

1. Data transfers are explicit in the RV32I subset; arithmetic uses registers or immediates. Some x86 arithmetic forms accept a memory operand. Revisit section 4.
2. LW writes x7 and PC; SW writes memory and PC, not x7; ADD writes x8 and PC; BEQ chooses next PC and writes no general-purpose register or data word. A write to x0 is discarded; a load to x0 still requires its access. Revisit sections 5–6.
3. BEQ compares the current source register patterns directly, then selects a target or fall-through address. It does not require general condition flags. Revisit section 9.
4. That expression gives the address (subject to 32-bit arithmetic), not the memory word at the address. Revisit section 6.
5. A not-taken branch is still fetched and executed; only its next-PC selection differs. Revisit sections 9 and 12.
6. `0x2000−4=0x1FFC`; four bytes at increasing addresses: `78 56 34 12`. x6 holds its pattern. Revisit section 6.
7. `3−7=−4`, low 32 bits `0xFFFFFFFC`; signed −4, unsigned 4,294,967,292. Revisit section 7.
8. `1100 AND 0101 = 0100` (4); `1100 OR 0101 = 1101` (13); `1100 XOR 0101 = 1001` (9). Revisit section 8.
9. `0x1C−0x28=−12` bytes. Equal: BEQ goes to `0x1C`, BNE to `0x2C`. Unequal: BEQ goes to `0x2C`, BNE to `0x1C`. Revisit section 9.
10. ADD and ADDI `(1,0,0)`; LW `(1,1,0)`; SW `(0,0,1)`; BEQ `(0,0,0)`. x0 ignores writes, and an enabled write can reproduce an existing value. Revisit section 10.
11. Expected independent trace:

| Pre-PC | Action / operands | Register update | Memory action | Post-PC |
|---|---|---|---|---|
| `0x00` | 6+3=9 | x8: 0→9 | — | `0x04` |
| `0x04` | EA=`0x2004`, data=9 | hold | word: 0→9 | `0x08` |
| `0x08` | EA=`0x2004` | x9: 0→9 | read 9 | `0x0C` |
| `0x0C` | 9 XOR 9=0 | x10: 0→0 | — | `0x10` |

    The two XOR input patterns match, so each output bit is zero. There is no general RV32I integer flags register. x5, x6, x7, x0 and all unlisted memory hold.

12. Expected dynamic pre-PC sequence in hex: `00,04,08,0C,10,14,1C`. x6=5, x7=1, x8=6, x9=`0110 AND 0001=0000`, x10=0, x11=6. Output word at B+8 is 6; branch taken, count 7; stop PC=`0x20`. Encodings unchanged because only initial data changed. Revisit sections 11–12 and retest with another data pair.
13. x10 remains 99. The taken branch skips the only instruction that would write x10. An unchanged-value claim is relative to an initial value; it is not a claim that the register resets.

For a fresh retest after remediation, change source values, base addresses or branch inputs but keep alignment and all mapped-memory assumptions explicit. Recompute before checking. Do not memorize a particular PC sequence without understanding how the condition controls it.

## 15. Engineering applications and trade-offs

| Engineering context | Connection to this lesson | Deferred detail |
|---|---|---|
| Software and backend engineering | Compilers translate arithmetic, memory accesses and conditions into machine operations; debugging requires distinguishing values from addresses. | Compiler/runtime internals and assembly reading. |
| Data engineering | Reading a record, computing a field and writing a result conceptually involve data transfer and computation. | Buffer layouts, caches, I/O and profiling. |
| DevOps and distributed systems | A store instruction does not imply durable persistence or distributed agreement; the layer's guarantees matter. | Storage durability, concurrency and consistency. |
| ML and deep learning | Tensor and array kernels repeatedly load operands, compute and store outputs; actual kernels can also use vector or accelerator instructions beyond RV32I. | Vectorization, GPU execution and numerical precision. |
| AI infrastructure and MLOps | Distinguishing data movement from computation is a first step in reasoning about resource bottlenecks and inference efficiency. | Workload measurement, memory hierarchy and accelerator utilization. |

The explicit load-store organization makes operand paths easy to reason about. A register-only arithmetic operation need not encode a data-memory address. However, moving values into and out of registers can increase the instruction count and register pressure. Other architectures can combine some memory and compute operations in one architectural instruction, while internally using multiple operations. Neither style alone establishes actual throughput, power or latency. Control flow may alter the amount of executed work; future pipeline and prediction lessons show why even the same number of executed instructions can take different amounts of time.

Do not assume that a line of Python or a high-level conditional translates into one instruction. Translation depends on language, compiler or interpreter, optimization and target architecture. This lesson studies a small integer CPU subset, not the complete path of an AI workload.

## 16. Common misconceptions and summary

| Misconception | Correction |
|---|---|
| `lw` removes a value from memory. | It copies the word into a register. |
| A store puts the address into its first register. | The first register supplies data; the address is a separate ALU result. |
| Offset 4 means four words. | RV32I load/store offsets here count bytes. |
| `addi ...,-1` reads register x1. | −1 is a signed immediate. |
| Bitwise AND of two nonzero integers is always 1. | Corresponding bits determine the result. |
| Integer overflow automatically traps or sets NZCV. | Base RV32I ADD/SUB/ADDI keep low bits without these flags. |
| Every instruction writes a general-purpose register. | Stores and branches do not; both still change relevant state. |
| Branch target uses PC+4 as its base. | The B displacement is relative to current PC. |
| A not-taken branch was not executed. | It executed and selected fall-through. |
| A skipped ADDI writes zero. | It does not execute; the destination retains its prior value. |
| An unchanged register proves no write happened. | An enabled write can write an identical pattern. |
| Eight instructions must mean eight cycles on every CPU. | Count and time are different concepts; implementation matters. |

In short: load/store instructions explicitly transfer data, arithmetic and logic transform register values, branches select the next PC. To understand any sequence, start from a specified state, interpret each instruction, compute its effect and preserve everything it does not change. Track the dynamic instruction order rather than blindly walking down a static listing.

## 17. Mastery and completion gate

Use the module's 0/1/2 scale: 0 = cannot perform/explain; 1 = guided or incomplete; 2 = independently correct with reasoning. All core checks below must reach 2 before advancing. A score average is not a substitute for an unmet critical competency. Safety and evidence-integrity vetoes apply independently.

| Core competency | Evidence required for score 2 |
|---|---|
| Instruction classification | Correctly classify and explain all ten mnemonics in section 5. |
| Load/store mechanism | Correct source/destination roles, effective address, word transfer and unchanged state for fresh load and store examples. |
| Arithmetic and logic | Correct fresh ADD, SUB, ADDI, AND, OR, XOR calculations; explain signed/unsigned interpretation and no general flags. |
| Branch behavior | Correct taken and not-taken BEQ/BNE examples, current-PC-relative target and fall-through. |
| Complete variant A | All eight executed steps, exact PC path, correct final registers and all three words, no unintended writes. |
| Complete variant B | All seven executed steps, exact skipped PC, x10 retains initial zero, correct output word and readback. |
| Control and state reasoning | Explain why a store or branch may change state without register writeback and distinguish same-value writes from no writes. |
| Independent reasoning | Complete a fresh independent trace with no answer-key assistance and reproduce one selected calculation. |
| Evidence and corrections | Retain initial predictions, mark observations only after a real run, record and retest any errors. |

### Learner checklist (initially incomplete)

- [ ] Retrieve prerequisites and complete readiness check.
- [ ] Explain all five instruction categories without notes.
- [ ] Annotate a load and a store datapath with address, data and enables.
- [ ] Reconstruct both required traces independently, including unchanged state.
- [ ] Complete the independent exercises and correct any missed questions.
- [ ] Record my own note, annotated diagram, independent calculation, limitation and remediation in `learning-notes.md`.
- [ ] Record simulator observations only if a run actually occurred; otherwise mark them unavailable/pending and complete the later guided lab.
- [ ] Independently achieve score 2 for every applicable core competency; no unresolved safety or evidence-integrity vetoes.

Paper mastery of this lesson does not establish simulator proficiency or completion of the guided lab or assessed project. Revisit the first incorrect operation if a trace fails: lesson 05 for decoding, lesson 02 for control, lesson 03 for registers and flags, this lesson for semantics. Reattempt a different example. Retain both attempts.

## 18. Learning handoff

You now have the functional instruction categories needed to reason about CPU state changes. The next lesson, [07-memory-addressing-and-addressing-modes.md](07-memory-addressing-and-addressing-modes.md), develops byte addressing, effective addresses, base+displacement, alignment, little-endian word layout and comparisons with other addressing modes. Later, lesson 08 integrates these effects into the conceptual instruction cycle. Do not proceed until your core gate is satisfied.
