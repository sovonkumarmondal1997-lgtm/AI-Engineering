# 02 — CPU Datapath, Control Unit and ALU

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Lesson:** 02 of 16 · Phase A · Version 1.0

## 1. Introduction: how does an instruction become an action?

In the preceding lesson, you learned that a stored-program computer retrieves encoded instructions from memory. But retrieving an instruction is not enough. The CPU must understand which operation to perform, obtain the correct values, carry out the computation, and update the appropriate state.

Imagine a processor receives the instruction `add x8,x6,x7`. If register `x6` holds 7 and register `x7` holds 3, the instruction requires the processor to store 10 in `x8`. The processor needs a way to select two registers, add their contents and deliver the result to the destination register. It also needs a mechanism that decides which of these actions is appropriate for this instruction rather than, for example, storing a value into memory.

The **datapath** is the collection of components and connections that transport and transform values. The **control unit** determines which operations and state updates are enabled. The **Arithmetic Logic Unit (ALU)** is a computational component within the datapath. It is not the entire CPU.

An engineering analogy is a factory: the conveyor belts and processing stations move and transform material; the controller chooses routes and enables machines. The analogy ends there: CPU values are electrical bit patterns, and the controller derives signals from instruction bits and relevant conditions.

## 2. Prerequisites and readiness

Review the following before studying:

- Module 01, Computer Systems and Digital Literacy: CPU, memory, hardware and software.
- Module 02, Number Systems and Digital Data Representation: binary, hexadecimal, unsigned/signed integers, two's complement, byte order and overflow.
- Module 03, Digital Logic and Computer Building Blocks: logic gates, multiplexers, adders, ALU, registers, clock edges and load/hold behavior.
- [Lesson 01 — Stored-program concept and Von Neumann and Harvard architectures](01-stored-program-concept-and-von-neumann-harvard-architectures.md): instruction fetch, PC, memory paths and stored-program execution.
- [Module orientation](README.md): admission diagnostic, evidence classification and depth boundaries.

### 2.1 Quick prerequisite retrieval

Attempt each task before consulting the answers.

| Task | Expected reasoning |
|---|---|
| What does an ALU do? | Transforms input bit patterns according to a selected operation. |
| A two-input mux receives A=5 and B=9. Select=1 chooses B. What is the output? | 9. The selector chooses a value; it does not add the inputs. |
| A register holds 7 and its input becomes 12. Write enable is 0 at the active edge. What is stored afterward? | 7, assuming no reset. |
| Add four-bit `0111` and `0001`. | `1000`; signed overflow, no unsigned carry. |
| Convert hexadecimal `0x1000` to decimal. | 4096. |
| For the selected base RV32I model, what follows sequentially after PC=`0x20`? | `0x24`, four bytes later. |

If a task is unclear, revisit its prerequisite. In particular, do not proceed with tracing until you can distinguish a combinational ALU result from a value stored in a register at a clock edge. The full module admission diagnostic is maintained in the root README.

## 3. Learning objectives and scope

By the end of this lesson, you should independently be able to:

1. Distinguish datapath, control unit, decoder and ALU.
2. Draw a simplified CPU containing a PC, instruction interface, register file, immediate generator, operand selector, ALU, data-memory interface, writeback selector and next-PC logic.
3. Explain the two conceptual read ports and one write port of the register file, including write enable and the RV32I `x0` rule.
4. Explain how the control unit interprets instruction fields and produces control signals.
5. Trace the operand selection, ALU output, memory access, writeback and next PC for `add`, `addi`, `lw`, `sw` and `beq`.
6. Fill in the five-row control table from memory and justify each enabled or disabled state update.
7. Explain why an ALU output does not necessarily update any general-purpose register.
8. Explain the simplicity and timing limitations of a single-cycle design without treating it as a universal CPU implementation.

**Master now:** the functional components, paths, selects, enables and instruction-level state changes in the specified subset. **Introductory only:** how decoding can be built with combinational logic, the critical path and the existence of different real CPU implementations. **Deferred:** complete encodings (lesson 05), instruction categories (06), addressing modes (07), full instruction-cycle tracing (08), detailed performance arithmetic (10), pipelines (11–13), memory hierarchy (module 05) and performance measurement (module 17). No HDL, transistor design, complete CPU construction or assembly-program authoring is required.

## 4. Architecture and notation contract

We use the **RV32I base integer ISA, version 2.1**, and an educational single-cycle datapath. An Instruction Set Architecture (ISA) specifies software-visible behavior; a datapath is one possible way of implementing that behavior. Ripes RV32 single-cycle with optional extensions disabled is the module's practical baseline; the diagrams here are functional teaching models, not exact screenshots or wiring schematics of Ripes.

| Symbol | Meaning |
|---|---|
| `XLEN=32` | Integer registers contain 32-bit patterns. |
| `x0` | Always reads zero; attempted writes are discarded. |
| `x1`–`x31` | General-purpose integer registers. |
| `PC` | Byte address of the current instruction in this functional trace. |
| `rd` | Destination register index. |
| `rs1`, `rs2` | First and second source register indices. |
| `R[xn]` | Current value in register `xn`. |
| `imm` | Immediate: a constant encoded in an instruction. |
| `sext` | Sign extension: widen a signed bit pattern by repeating its sign bit. |
| `M32[a]` | 32-bit data word beginning at byte address `a`. |
| `←` | State update, not a statement of mathematical equality. |
| `0x`, `0b` | Hexadecimal and binary prefixes. |
| `P`, `B` | Program entry address and synthetic data-base address. |

For the selected examples, instructions occupy four bytes; the next sequential instruction is at `PC+4`. Data words are aligned to multiples of four bytes and represented little-endian. Arithmetic and address additions retain the low 32 bits. There are no general architectural integer condition flags in RV32I, so a flags column is `N/A`; an internal equality or zero signal is not such a flag.

Assume all illustrated memory accesses are permitted, mapped, naturally aligned and complete normally. No exceptions, interrupts, privileged instructions, I/O or self-modifying code are modeled. Concrete memory addresses are illustrative, not a required simulator memory map. Every state trace below is a manual prediction, not a recorded simulation observation.

## 5. The datapath: where values travel

### 5.1 What is a datapath?

A datapath contains functional units and the connections between them. A functional unit performs a particular task; a connection transports a value from one component to another. For example, a register file supplies two operands, an ALU adds them, and a result selector returns the sum to the write input of the register file.

The width of a connection matters. A 32-bit data path can carry a 32-bit pattern; a five-bit register index can represent 32 register numbers because `2^5=32`. Control signals can be much narrower than data values. A one-bit enable can determine whether an entire 32-bit register is updated.

A CPU includes both combinational logic (outputs depend on current inputs after propagation delay) and sequential logic (state persists between updates). In the simplified model, multiplexers, arithmetic units and decoding are combinational; the PC and register file hold state. Instruction/data memory interfaces may use different timing in real implementations.

### 5.2 Functional components

| Component | Receives | Produces or stores | Responsibility |
|---|---|---|---|
| PC register | Selected next address | Current instruction address | Tracks the instruction being processed. |
| Instruction read interface | PC address | Encoded instruction | Retrieves the instruction bits. |
| Decoder/control unit | Relevant instruction fields, condition input as needed | Selects, enables and operation commands | Coordinates the datapath. |
| Register file | Source indices, destination index, write data and enable | Source values; stored register state | Reads operands and accepts authorized results. |
| Immediate generator | Encoded constant fields and format selection | Expanded immediate | Reconstructs constants and offsets. |
| Operand-B mux | Second source value and immediate | Selected second operand | Chooses register or immediate input. |
| ALU | Operand A, operand B and operation selection | Arithmetic or logical result | Computes values or effective addresses. |
| Data-memory interface | Address, store data, access controls | Loaded data or a permitted store | Accesses addressed data. |
| Writeback mux | ALU result and loaded data | Selected register-write value | Chooses the result source. |
| Sequential/branch address logic | Current PC and displacement | `PC+4`, branch target | Calculates next-address candidates. |
| Equality comparator and next-PC mux | Source values, branch control, candidate addresses | Selected next PC | Selects sequential or taken-branch address. |

A real processor can implement these responsibilities differently. For example, the equality comparator may be integrated into the ALU, and address calculation may have a dedicated unit. The table identifies functions, not mandatory physical blocks.

### 5.3 Overall datapath diagram

The following diagrams divide the conceptual datapath into readable paths. Together they describe one CPU, not three processors. The instruction and data interfaces may access a unified address space as discussed in lesson 01.

```text
 PC register ---> instruction read ---> instruction bits
      ^                                      |
      |                                      +--> decoder/control
      |                                      |      | selects/enables
      |                                      +--> rs1, rs2, rd indices
      |                                      |      |
      |                                      |      v
      |                                      |   register file
      |                                      |    | A   | B_raw
      |                                      |    |     +---> store data
      |                                      |    |     +---> B mux (register)
      |                                      +--> immediate generator
      |                                                   |
      |                                                   +--> B mux (immediate)
      |                                           A --------> ALU <--- B mux
      |                                                        |
      |                                                        v
      |                                                    ALU result
      |                                              (value or data address)
      |
      +---------------- next-PC logic (see below)
```

```text
                     +-----------------------> writeback mux (ALU)
 ALU result ---------+
                     +--> data-memory address input
                                   |
 R[rs2] ------------------> store-data input
                                   |
                         [data-memory interface]
                          MemRead / MemWrite
                                   |
                                   +---------> writeback mux (load)
                                                      |
                                 WBSelect ------------+
                                                      v
                                     register file: write-data input
                                     rd selects destination register
                                     RegWrite enables update
```

```text
 Current PC ----> +4 adder ----------------> next-PC mux (sequential)
      |
      +---------> branch target adder -----> next-PC mux (target)
                          ^                         |
                branch displacement                 v
                                            PC register input
 R[rs1] ----+                                       ^ select
            +--> equality comparator --> Equal      |
 R[rs2] ----+                              |        |
                             Branch ------ AND -----+
```

Here `Branch` is a conceptual control indicating `beq` in our five-instruction subset; `Equal` is a current combinational comparison result. The target adder adds the displacement to the current PC. The next-PC mux selects the target only when both `Branch` and `Equal` are true. Its selection is independent of the writeback mux. For this introductory model, comparison is a separate functional block, so the main ALU's branch result need not be used.

## 6. The register file

### 6.1 Why a register file is needed

The ALU needs operands, and the processor needs a place to keep intermediate results. A register file organizes architectural registers so they can be selected by number. In this RV32I model the register namespace contains 32 indices, with index zero behaving specially.

The conceptual two-read/one-write design supports two source values and one destination update during an instruction. A port is an access interface, not another register. A read does not remove or erase a value.

```text
                    +---------------------------+
 rs1 (5 bits) ----->| Read index A     Read A   |----> R[rs1] (32 bits)
 rs2 (5 bits) ----->| Read index B     Read B   |----> R[rs2] (32 bits)
 rd  (5 bits) ----->| Write index               |
 write data ------>| Write data                |
 RegWrite -------->| Write enable              |
 clock ----------->| x0, x1, ... , x31          |
                    +---------------------------+
```

The data input and write index can have meaningful values even when no update is allowed. At the active edge, in the absence of reset or other excluded events:

- If `RegWrite=1` and `rd` is not `x0`, write the selected 32-bit value into `rd`.
- If `RegWrite=0`, no general-purpose register is written.
- If the destination is `x0`, no new architectural register value is stored, even if the conceptual write enable is asserted.

All other registers retain their old values. The PC is a separate state element and can advance even when no general-purpose register is written.

### 6.2 Example: selecting register numbers

Suppose `x6=7`, `x7=3` and `x8=0`. For `add x8,x6,x7`, the source indices are 6 and 7 and the destination index is 8. In five-bit binary, these are `00110`, `00111` and `01000`. The read ports return 7 and 3, not the numbers 6 and 7 themselves. The ALU produces 10; with register write enabled, the destination becomes 10. The source registers stay unchanged.

This illustrates the difference between a register **index** (which register) and register **contents** (the value stored in it). The register file can conceptually read and write the same register during one cycle: the instruction reads the pre-update value, and the new value becomes state at the edge. Physical implementations can arrange this differently while preserving instruction semantics.

## 7. The ALU and operand selection

### 7.1 What an ALU actually computes

The ALU accepts bit patterns A and B and an operation selector. Logic circuits implement functions such as addition, subtraction, bitwise AND, OR and XOR; some implementations also implement comparisons or shifts there, while others provide separate units. The ALU need not know whether a computed number represents a quantity or a memory address. The surrounding datapath and control give that result its role.

For a small four-bit educational example with A=`0101` (5) and B=`0011` (3):

| Operation | Output | Decimal unsigned interpretation |
|---|---|---:|
| ADD | `1000` | 8 |
| SUB (A−B) | `0010` | 2 |
| AND | `0001` | 1 |
| OR | `0111` | 7 |
| XOR | `0110` | 6 |

In the ADD row, unsigned 8 fits in four bits but signed +8 does not; the four-bit pattern `1000` represents −8 in two's complement. This is a mathematical width example, not a real RV32I flags register. In RV32I the relevant width is 32 and ADD/ADDI keep the low 32 bits.

For addition, the general bit-pattern result in this model is:

$$
Y=(A+B)\bmod 2^{32}
$$

`Y` denotes the output interpreted as an unsigned bit pattern; `mod` means the remainder after division. The same 32 bits may be interpreted as signed when an instruction requires that interpretation. For example, `0xFFFFFFFF + 1` produces low bits `0x00000000`. No general integer overflow flag is updated by RV32I ADD/ADDI.

### 7.2 Choosing the second operand

A multiplexer selects one of several inputs; it does not combine them. The first arithmetic input in this subset is `R[rs1]`. The second comes from `R[rs2]` or the immediate generator.

```text
 R[rs2] --------------------> input 0
                              [B mux] ----> ALU operand B
 immediate generator -------> input 1
                                 ^
                              ALUSrc
```

We define `ALUSrc=0` to select a register and `ALUSrc=1` to select an immediate in this teaching convention. These encodings are not ISA requirements or guaranteed Ripes signal names.

- `add x8,x6,x7` uses `R[x7]` as the second operand.
- `addi x8,x6,3` uses the immediate 3.
- `lw x8,4(x5)` uses the immediate 4 to calculate a memory address.
- `sw x6,4(x5)` also uses the immediate 4 for the address, while `R[x6]` travels separately to the store-data port.
- `beq` compares the two source registers directly. In our separate-comparator model the main ALU is unused for this operation.

### 7.3 Immediate generation and sign extension

Some instructions encode a constant rather than naming a second source operand. The immediate generator extracts the relevant bits, reconstructs them in the correct order and extends them when required. For the I-type arithmetic/load and S-type store instructions in this lesson, a signed 12-bit constant is extended to 32 bits. Branch displacement reconstruction differs and includes an implicit low zero bit; detailed formats are taught in lesson 05.

Consider the 12-bit immediate `111111111100`. Its unsigned numerical value is 4092; as a signed two's-complement value it is `4092−4096=−4`. Extending its leading 1 to 32 bits yields `0xFFFFFFFC`, which is still −4 under signed interpretation. With `x5=0x1000`, the effective address for an offset −4 is `0x1000−0x4=0x0FFC`. The calculation is valid under our mapped-memory assumption. Alignment is checked on the effective address, not solely on the immediate.

## 8. Decoder and control unit

The instruction bits specify the operation, register numbers and/or immediate. A decoder interprets operation-identifying fields and drives the controls that coordinate the datapath. The decoder can be implemented using logic circuits that map instruction patterns to control outputs. The complete control organization may be distributed rather than a single box.

The opcode is an operation-class field. Additional fields can distinguish operations within that class. For example, the RV32I `add` instruction and `sub` instruction share a main opcode but differ in further operation-selecting bits. You do not need to memorize those bit positions yet.

| Signal in our model | Meaning |
|---|---|
| `ALUSrc` | Select register or immediate for the main ALU's second input. |
| `ALUOp` | Select the arithmetic/logical operation when that ALU result is needed. |
| `RegWrite` | Permit general-purpose register writeback subject to `x0` behavior. |
| `MemRead` | Conceptual indicator that an instruction requests a data-memory read. |
| `MemWrite` | Permit a data-memory store. |
| `WBSelect` | Select ALU or load data for register writeback. |
| `Branch` | Indicate `beq` in this subset. |
| `Equal` | Output of the source-value comparator; not a stored condition flag. |
| `PCSelect` | Choose `PC+4` or branch target. |

`MemRead` describes a logical access, not necessarily a distinct enable wire. Some hardware models continuously expose memory read output. `WBSelect` is irrelevant when `RegWrite=0`. A disconnected or unused result is not necessarily zero. This is why tables use `—` for an irrelevant selection, rather than inventing a value.

### 8.1 A small control-logic example

For the selected subset, the branch selection rule is `PCSelect = Branch AND Equal` where 1 selects the target.

| Branch | Equal | PCSelect | Meaning |
|---:|---:|---:|---|
| 0 | 0 | 0 | Sequential |
| 0 | 1 | 0 | Sequential, even if source values happen to be equal |
| 1 | 0 | 0 | Branch not taken |
| 1 | 1 | 1 | Branch taken |

For a non-branch, equality can be ignored; for a branch, the current operands determine the outcome. The decoder recognizes the instruction kind; the comparator supplies the condition; the mux selects an address. This is a conditional state transition, not a saved general-purpose flag.

### 8.2 The essential five-instruction control table

This table describes architectural intent for an ideal, normally completing instruction in our selected single-cycle subset.

| Instruction | Operand 2 for arithmetic/address or comparison | RegWrite | MemRead | MemWrite | Writeback | Next PC |
|---|---|---:|---:|---:|---|---|
| `add` | `rs2` | 1 | 0 | 0 | ALU | `PC+4` |
| `addi` | immediate | 1 | 0 | 0 | ALU | `PC+4` |
| `lw` | immediate | 1 | 1 | 0 | memory | `PC+4` |
| `sw` | immediate | 0 | 0 | 1 | — | `PC+4` |
| `beq` | `rs2` for compare | 0 | 0 | 0 | — | target if equal, else `PC+4` |

For `add`, `addi`, `lw` and `sw`, the main ALU selects addition. For `beq` our separate comparator evaluates equality; the main ALU's controls can be irrelevant. The table does not mean every RV32I instruction follows one of these five rows. In particular, a general decoder must handle more operations and exceptional cases outside this lesson.

## 9. Memory interface, writeback and next-PC selection

### 9.1 Address versus store value

The effective address is the location accessed, while the store data is the value placed there. For this load/store subset:

$$
EA=(R[rs1]+\operatorname{sext}(imm))\bmod 2^{32}
$$

`EA` is the effective byte address. For a word access in these fixtures, `EA mod 4=0`. A word contains four bytes in RV32I. The processor may use the same ALU for normal addition and for address generation, yet their effects differ: arithmetic returns a result to a destination register, while a load or store uses the result to locate memory.

The load reads the data word and routes it to writeback. The store uses the second source register's contents as write data and does not write a general-purpose register. Neither operation automatically changes the base register.

### 9.2 Writeback is not the same as execution

The writeback mux selects a candidate value, and `RegWrite` determines whether that value becomes a new register state. The ALU can produce a perfectly valid address even when register writeback is disabled. A store is the clearest example: the ALU produces the address, but the architectural data effect is on memory.

A load also produces an ALU address, but the register receives the data read at that address, not the address itself. For arithmetic, the register receives the ALU result.

### 9.3 Next-PC selection is separate

In the base-only sequential model, `PC+4` points to the next instruction because the current instruction occupies four bytes. For a taken `beq`, the target is `PC + displacement`, not `(PC+4)+displacement`. Both addresses are calculated as 32-bit address arithmetic; examples use valid, aligned targets. The writeback selector cannot choose the next PC in our conceptual design; the next-PC selector serves that function.

## 10. Worked examples: follow the signals

All examples below are **derived expected states**. Assume normal completion, the memory and register values stated in each fixture, and no excluded exceptional events. Unmentioned registers and data words are unchanged. The decimal values 7, 3 and 10 are shown in decimal for ease of learning; addresses are hexadecimal.

### 10.1 Register addition and immediate addition

Initial state: `PC=0x00`, `x6=7`, `x7=3`, `x8=0`, `x9=0`.

```asm
add  x8,x6,x7
addi x9,x8,2
```

Read the listing; you are not required to write assembly programs.

For the first instruction, the PC addresses the instruction interface. The decoder identifies ADD, the register file reads 7 and 3, the operand mux selects the second register, and the ALU computes `7+3=10`. The writeback mux chooses the ALU output, `RegWrite=1` updates `x8`, and the next PC becomes `0x04`. No data-memory access is requested.

For the second instruction, `x8` now contains 10. The immediate generator produces 2; the mux chooses it. The ALU computes `10+2=12` and the enabled destination is `x9`. The PC advances to `0x08`.

| PC before | Instruction | A | B | ALU result | Register update | PC after |
|---|---|---:|---:|---:|---|---|
| `0x00` | `add x8,x6,x7` | 7 | 3 | 10 | `x8←10` | `0x04` |
| `0x04` | `addi x9,x8,2` | 10 | 2 | 12 | `x9←12` | `0x08` |

### 10.2 Required roadmap example: store and load

Initial state: `PC=0x00`, `x5=0x1000`, `x6=7`, `x8=0`, `M32[0x1004]=0`, `M32[0x1008]=0`. These are synthetic mapped addresses for hand tracing, not simulator defaults.

```asm
sw x6,4(x5)
lw x8,4(x5)
```

**Store path:**

1. The instruction interface retrieves the store at PC `0x00`.
2. The decoder chooses store controls, with `RegWrite=0`, `MemRead=0`, `MemWrite=1`.
3. Register read ports supply base `x5=0x1000` and store data `x6=7`.
4. The immediate generator produces 4. Operand-B mux selects 4, not the stored value 7.
5. ALU adds `0x1000+0x4=0x1004`. In decimal this is `4096+4=4100`. Since `4100 mod 4=0`, the word is aligned.
6. The memory interface receives address `0x1004` and store data 7. The memory word becomes `0x00000007`, represented by bytes `07 00 00 00` at increasing addresses.
7. General-purpose registers do not change; the next PC is `0x04`.

**Load path:**

1. Fetch the load at `0x04`; decode it with `RegWrite=1`, `MemRead=1`, `MemWrite=0`.
2. Read `x5=0x1000`; select the immediate 4. The ALU produces the same address `0x1004`.
3. Data-memory read returns `0x00000007`.
4. The writeback mux selects memory data, not the ALU address; destination `x8` becomes 7.
5. Memory and base register remain unchanged; the next PC becomes `0x08`.

```text
 STORE: x5(0x1000) + imm(4) --> ALU(0x1004) --> memory address
        x6(7) --------------------------------> memory write data
        MemWrite=1; RegWrite=0

 LOAD:  x5(0x1000) + imm(4) --> ALU(0x1004) --> memory address
        M32[0x1004](7) --> writeback mux --> x8
        MemRead=1; RegWrite=1; MemWrite=0
```

| Step | PC before | ALU result | Memory effect | Register effect | PC after |
|---|---|---|---|---|---|
| Initial | `0x00` | — | `M32[0x1004]=0` | `x5=0x1000`, `x6=7`, `x8=0` | — |
| `sw` | `0x00` | `0x1004` | `M32[0x1004]←7` | None | `0x04` |
| `lw` | `0x04` | `0x1004` | Read 7; unchanged | `x8←7` | `0x08` |

Flags: `N/A` for both instructions. The store does not put `0x1004` into `x6`. Neither instruction modifies `x5`.

### 10.3 Guided variant: change the offset to 8

Reset the fixture to its initial state. Replace both offsets with 8 (the listing is supplied, not a coding assignment): `sw x6,8(x5)` followed by `lw x8,8(x5)`.

The ALU now computes `0x1000+0x8=0x1008` (4104 decimal). It is aligned. The store writes 7 to `M32[0x1008]`; the load returns 7 to `x8`. `M32[0x1004]` remains its original value of zero. PC progresses `0x00 → 0x04 → 0x08`. The control rows are unchanged even though the numerical address differs.

### 10.4 Conditional branch: equality and next PC

Assume PC=`0x20`, `x6=7`, `x7=7`, and the supplied branch target `target` is at `0x2C` (displacement +12 bytes). Instruction: `beq x6,x7,target`.

- Source reads: 7 and 7. The equality comparator produces 1.
- The decoder asserts `Branch=1`. `PCSelect=1 AND 1=1`.
- Sequential candidate: `0x20+4=0x24`. Target candidate: `0x20+0xC=0x2C`.
- The next-PC mux chooses `0x2C`. No data-memory or general-purpose register write occurs.

If `x7=3` instead, equality is false and the PC becomes `0x24`. The branch does not save the equality signal into an architectural condition-code register.

| Case | Equal | RegWrite | MemWrite | PC after |
|---|---:|---:|---:|---|
| `x6=7`, `x7=7` | 1 | 0 | 0 | `0x2C` |
| `x6=7`, `x7=3` | 0 | 0 | 0 | `0x24` |

### 10.5 Counterexample: a calculated value is not always stored

With `x6=7`, `addi x0,x6,1` produces an arithmetic result of 8 in our functional datapath illustration. The conceptual arithmetic row asserts `RegWrite=1`, but the destination is `x0`. Its architectural value remains 0. An implementation may optimize away computation of this result; the ISA requires the visible behavior, not the internal signal.

Compare this to the store: `RegWrite=0` suppresses general-purpose register update while a data-memory store is allowed. These are two different reasons for an ALU value not becoming a general-purpose register result.

## 11. Single-cycle timing and engineering trade-offs

The selected teaching processor is single-cycle: under its idealized normal execution assumptions, one instruction completes between consecutive clock boundaries. That does not imply that every component works instantaneously. PC output, instruction retrieval, decode, register read, operand selection, ALU, memory read and result selection all have delays. Values and controls must settle in time for the next state update.

```text
 time ----------------------------------------------------------------->
 edge n                                                    edge n+1
    |                                                           |
    |---- combinational paths settle (some overlap) -------------|
    |  fetch / decode / read / compute / memory / select result  |
 old state                                                new state
```

This picture illustrates a single-cycle interval, not five mandatory clock cycles and not five equal-duration phases. A load often uses a relatively long path because the address must be computed before memory data is returned and written back. The **critical path** is the longest relevant timing path that constrains the minimum safe clock period, including applicable state-element timing requirements.

For intuition only, suppose the complete limiting path for one arithmetic instruction requires 4 ns and that for a load requires 7 ns, including all relevant timing requirements in this hypothetical example. If 7 ns is the worst path across all supported instructions and conditions, a 5 ns period is insufficient; the ideal minimum is at least 7 ns. This is not a measurement of Ripes or real hardware. Lesson 10 teaches quantitative performance; lesson 11 introduces pipelining.

| Design | Advantage | Limitation |
|---|---|---|
| Single-cycle | Easy to reason about complete instruction state updates. | A fixed period must accommodate the slowest supported timing path; requires resources that support same-cycle demands. |
| Multicycle | Can reuse some hardware across cycles and assign different cycle counts to instructions. | Requires intermediate state and sequencing controls. |
| Pipelined | Can overlap work on several instructions to improve throughput. | Requires dependency, resource and control-flow handling; not every instruction becomes faster. |

Actual modern CPUs may have several execution units, multiple register read/write resources, distributed control, separate address-generation units and internal operation queues. Do not assume a modern CPU physically matches this block diagram or that all instructions execute in exactly one cycle.

## 12. Guided practical activity — paper datapath tracing

**Tools:** paper and pencil or a plain-text editor, plus [learning-notes.md](learning-notes.md). No installation, paid compute or access to real CPU registers is necessary. This activity develops the prediction skill needed for the later simulator lab.

1. Draw the three functional diagrams from memory as one connected drawing. Label PC, instruction read, decoder, register file, immediate generator, operand mux, ALU, memory interface, writeback mux, equality comparator and next-PC logic.
2. Add arrows for source indices, source values, effective address, store data, load data, register write data, branch target and next PC. Use dashed annotations for control if helpful; mark the enable for every state write.
3. On the drawing, trace `sw x6,4(x5)` from §10.2. Mark the value carried by each active path and circle the architectural state that changes.
4. Trace `lw x8,4(x5)` on a separate copy or with a different line style. Mark the loaded value and the selected writeback input.
5. Recompute the variant with offset 8 without consulting §10.3. Compare only after writing your prediction.
6. Fill the five-row control table in §8.2 from memory. For `beq`, show both outcomes. Explain the distinction between the store-data path and ALU operand B.
7. Record your reasoning, first answer, correction if needed, and a fresh retest in the learning-notes topic 5.2.

For manual evidence, mark the supplied fixture/model assumptions as S and your derived results as D under the module evidence convention. Do not label them O (observed simulation). If no simulator run was performed, record U with the reason, or N/A for a genuinely inapplicable item.

### 12.1 Optional simulator observation (not the required module lab)

You may defer this until the later guided lab. Use only an approved educational Ripes environment, choose the RV32 single-cycle processor and disable optional ISA extensions. Check and record the actual tool version and supported processor model. If that configuration is unavailable, record the blocker and use the paper activity; do not invent a screenshot or observed state.

To observe the simple arithmetic fixture without assuming a memory map, use this supplied listing in the assembly editor:

```asm
addi x6,x0,7
addi x7,x0,3
add  x8,x6,x7
addi x9,x8,2
```

Before stepping, inspect the assembled listing, record the actual entry address `P`, and predict all four PC updates and destination register values. Step one completed instruction at a time in the single-cycle model; inspect the register file, ALU input/output where exposed, and the selected datapath. Stop after the fourth instruction rather than allowing execution to continue beyond the fixture. Expected destination updates are `x6=7`, `x7=3`, `x8=10`, `x9=12`, and expected final PC is `P+16` if those four base instructions are laid out consecutively and all complete normally. Compare each step, not just the final value. Signal names, visualization and controls depend on version. Do not assume all pedagogical control names appear literally.

Record the listing, tool version, processor model/extensions, initial and final states, expected and observed values and evidence references. If a mismatch occurs, preserve the original prediction and find the first divergence. No observed results are supplied here. The required assessed store/load/branch simulation and evidence standards remain in the dedicated `Labs/` and `Projects/` files; this short activity cannot replace them.

## 13. Independent practice and knowledge assessment

Complete the following without consulting the answer key. Show the data paths and arithmetic, not just the final answer.

1. Explain in your own words the difference between datapath, control unit and ALU. Give one example of a state-holding component and one combinational component.
2. Draw the datapath with two register read ports, one write port, both muxes (operand and writeback), the separate next-PC selector and the store-data route. Mark which inputs are control signals.
3. Given `x5=0x2000` and `x6=9`, trace `sw x6,12(x5)` at PC `0x40`. Give the effective address, data-memory update, all three enables and next PC. Then predict `lw x8,12(x5)` at the following instruction address.
4. With `x5=0x1000` and `M32[0x0FFC]=25`, predict `lw x8,-4(x5)` at PC `0x10`. Explain sign extension and select the correct writeback source.
5. Given `x6=12` and `x7=5`, trace `add x8,x6,x7`. Repeat for `addi x8,x6,5`. What differs internally even though the result is identical?
6. Starting at PC `0x30`, consider `beq x6,x7,target` with target at `0x20`. Predict the next PC if both hold 5, and if `x7` instead holds 6. State the displacement and the general-purpose register/memory effects.
7. Draw a blank copy of the five-instruction control table and fill it without assistance, including both branch outcomes. Explain why `MemRead` need not correspond to a real enable wire.
8. A learner claims the store address must appear in `x6` because the ALU produced it. Identify the missing control and explain the correct data route.
9. A hypothetical single-cycle design has a slowest complete timing path of 9 ns. Is a 6 ns period acceptable under that timing assumption? Explain why not without comparing clock frequency to an actual processor.
10. Why is a comparator output in this model different from an architectural NZCV or RFLAGS register? Why does `addi x0,x6,1` not change `x0`?

### 13.1 Answer key — consult after attempting

1. Datapath moves/transforms values; control chooses operations and enables; ALU computes. PC/register file are state; the operand mux is combinational in this model.
2. Compare to §5.3 and §6.1. Confirm both source values reach the comparison, the store-data path bypasses the ALU operand mux, writeback returns to the register file and next-PC selection returns to the PC. No register write may be inferred from an ALU result alone.
3. Twelve decimal is `0xC`; `0x2000+0xC=0x200C`. Store `M32[0x200C]←9`; enables `(RegWrite,MemRead,MemWrite)=(0,0,1)`. PC becomes `0x44`; registers unchanged. Load at `0x44` computes the same address, reads 9, selects memory writeback, updates `x8←9`, uses `(1,1,0)` and advances PC to `0x48`.
4. Signed −4 extends to `0xFFFFFFFC`. The low 32 bits of `0x1000+0xFFFFFFFC` equal `0x0FFC`. The memory value is 25, so `x8←25`, not `0x0FFC`; PC becomes `0x14`.
5. Both compute 17. ADD selects `R[x7]=5`; ADDI selects the expanded immediate 5. Both enable register write and choose ALU writeback; neither requests data-memory access.
6. Displacement is `0x20−0x30=−0x10` (−16 bytes). Equal: target `0x20`; unequal: sequential `0x34`. No general-purpose register write or data-memory access for either case.
7. Compare every row with §8.2; incorrect rows require reattempt. The signal is a logical read indicator, not a mandated ISA-level or hardware-level wire.
8. `RegWrite=0`. The ALU result is the memory address, while the second register's contents feed the write-data input. `MemWrite=1` enables the store; `x6` stays unchanged.
9. No. 6 ns is shorter than the assumed 9 ns limiting path. A real timing budget also depends on the implementation and operating conditions; this calculation is hypothetical.
10. Equality is a combinational condition, not saved integer architectural flags in RV32I. `x0` has architecturally fixed zero behavior; the attempted write is discarded.

### 13.2 Fresh remediation cases

If you made a tracing or control error, solve a different case instead of copying the corrected answer. Use `x5=0x3000`, `x6=11`, `PC=0x80`; trace `sw x6,16(x5)` and `lw x10,16(x5)`. Next test a `beq` at `0x88` with equal source values and target `0x94`, then with unequal values. Finally explain why the memory word `M32[0x3004]` is unaffected by the store.

Expected check after your independent attempt: address `0x3010`, store 11, load `x10=11`; PCs `0x84`, `0x88`; branch outcome `0x94` when equal or `0x8C` when unequal. The store covers bytes `0x3010` through `0x3013`, not the word at `0x3004`. Preserve your first attempt and record what changed in your reasoning.

## 14. Common mistakes and how to diagnose them

| Misconception | Correction / troubleshooting step |
|---|---|
| The ALU is the CPU. | Identify state, instruction read, control, memory and next-PC logic in addition to computation. |
| Register indices are register values. | Write index and contents in separate columns. |
| The immediate is always positive. | Interpret the instruction's signed immediate before widening it. |
| An ALU result is automatically written to a register. | Inspect write enable, destination and writeback selection. |
| A store adds its data value to the base. | Trace the immediate to operand B and `R[rs2]` to store data separately. |
| A load writes its computed address into `rd`. | Follow the memory read through the writeback mux. |
| Every instruction reads/writes data memory. | Differentiate instruction fetch from data-memory requests. |
| The branch target is computed from `PC+4`. | For RV32I `beq`, add the displacement to the current branch PC. |
| A branch writes condition flags in RV32I. | Mark flags N/A; compare source values directly. |
| No register write means no state changes. | Inspect the PC and possible memory store. |
| Separate instruction/data interfaces imply a classic Harvard address space. | Separate physical access paths from the architectural address-space question. |
| A single-cycle educational diagram describes all real cores. | Separate required ISA effects from implementation choices. |

When a trace diverges, find the first incorrect state transition: confirm the instruction and current PC, source values, immediate, chosen controls, ALU result, memory operation, writeback and next PC in that order. Avoid changing the expected result merely to match a tool display.

## 15. Real-world engineering and downstream relevance

The key transferable skill is following a data value and its control decisions through a system rather than treating computation as a black box. The CPU datapath is a small, concrete example of this principle.

| Discipline | Connection at this learning depth |
|---|---|
| Software and backend engineering | Compiled instructions ultimately perform arithmetic, data accesses and control transfers. Separating operations helps build correct performance intuition. |
| Data engineering | Transformation work uses compute and memory; different workload access patterns can lead to different bottlenecks. |
| Distributed systems | CPU time and memory-access demands contribute to per-node execution capacity; they are only part of overall latency. |
| DevOps and SRE | Distinguishing compute from data-access limitations helps formulate hypotheses during resource investigations. Measurements are required to confirm them. |
| ML and deep learning | Tensor operations involve computation and data movement, often through specialized execution hardware rather than this scalar ALU model. |
| MLOps and AI infrastructure | CPU preprocessing, scheduling and inference support can compete for resources. Understanding data movement is a foundation for later capacity and profiling work. |

For example, an AI service may spend time preparing input data on the CPU before a GPU performs model inference. Optimizing arithmetic alone may not improve end-to-end latency if other work dominates. This lesson does not establish the bottleneck of any specific workload, hardware or service; module 05 introduces memory hierarchy, and module 17 teaches measurement and troubleshooting.

## 16. Mastery checklist and completion gate

Use the module's mastery scale: **0** = cannot explain or perform; **1** = correct with guidance; **2** = independently correct with reasoning. Do not award mastery based solely on reading the lesson or copying an answer. Mark the results in [learning-notes.md](learning-notes.md).

| Required competency | Evidence for score 2 | Score (0/1/2) |
|---|---|---|
| Component identification | Draw and label all major functional components without prompts, with correct directions. | Pending |
| Register and operand selection | Correctly distinguish indices, values, register reads, immediate selection and write enable. | Pending |
| Control table | All five rows correct, including both `beq` outcomes and irrelevant writeback entries. | Pending |
| Store/load trace | Correctly trace offset 4 and independently solve offset 8 or a fresh equivalent, including address, store data, writeback, unchanged registers and PC. | Pending |
| ALU output versus state update | Explain both store and `x0` counterexamples and distinguish PC update from general-purpose register write. | Pending |
| Single-cycle scope | Explain combinational settling, active-edge state updates and the slowest-path constraint without universalizing the model. | Pending |
| Evidence and self-correction | Preserve own prediction, label evidence honestly, correct any error and reproduce a fresh case. | Pending |

- [ ] I independently completed the drawing, control table and state traces.
- [ ] I explained why an ALU output does not necessarily become a register value.
- [ ] I documented at least one independently attempted problem, its correction if needed, and a fresh retest in the notebook.
- [ ] I can explain the difference between an ISA rule and a teaching-model implementation choice.
- [ ] I have not labeled derived predictions as observations or invented simulator evidence.

**Advance only when all required competencies are at 2 and applicable safety/evidence-integrity requirements are satisfied.** An average score cannot compensate for a missing core competency. Simulator observation is optional in this theory lesson; required practical evidence is assessed at the later module labs and project. Revisit sections 6–9 if a control row fails; sections 7, 9 and 10 for address/trace errors; lesson 01 and module 03 if the architectural drawing is unclear.

## 17. Summary and handoff

A CPU datapath carries values between functional units. The control unit interprets instructions and chooses operations, operand paths and state-update enables. The register file supplies operands, the ALU computes a result or an address, the memory interface accesses data only when required, and the writeback mux selects the candidate register result. The next-PC selector is separate and controls instruction progression. At the active edge in the educational model, enabled state changes take effect; an internal signal alone is not an architectural update.

The next lesson, [03-registers-program-counter-instruction-register-and-status-flags.md](03-registers-program-counter-instruction-register-and-status-flags.md), develops architectural registers, PC, instruction registers and condition flags in greater detail, with explicit distinctions between RV32I and other instruction-set architectures. Do not advance until the current mastery gate is satisfied.
