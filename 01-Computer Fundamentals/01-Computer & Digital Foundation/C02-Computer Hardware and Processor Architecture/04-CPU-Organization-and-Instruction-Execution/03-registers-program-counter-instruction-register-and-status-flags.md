# 03 — Registers, Program Counter, Instruction Register and Status Flags

**Instructional version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Phase:** A — CPU organization and architectural state

**Previous lesson:** [02-cpu-datapath-control-unit-and-alu.md](02-cpu-datapath-control-unit-and-alu.md)  
**Learning record:** [learning-notes.md](learning-notes.md) · [Module README](README.md)

## 1. Introduction: how a CPU remembers its progress

Imagine a calculator that must add 7 to 3, remember the result, add 2 to that result and then decide what to do next. Computing a value once is not enough. The machine must retain intermediate values and know which operation to perform next. A CPU has small storage elements called registers for precisely these purposes.

The previous lesson explained the datapath: registers supply operands, the arithmetic logic unit (ALU) computes a result, and the control unit chooses whether to write a result back. We now examine the state that survives from one instruction to the next. The essential question is not simply "what did the ALU calculate?" but "what changed in the processor state, and what stayed the same?"

A **register** stores a fixed-width bit pattern. The **program counter (PC)** identifies the instruction location in the functional model used here. An **instruction register (IR)** may retain a fetched instruction inside a particular implementation. **Condition flags** are small indicators of computational conditions; in some architectures they are stored as software-visible state and used by later instructions. Not every architecture has the same flags, and not every implementation uses a dedicated IR.

Understanding these distinctions is the foundation for reading instruction traces, debugging incorrect calculations, understanding control flow and reasoning about what a running program actually does. It also prepares you to distinguish what software is guaranteed to see from what hardware may do internally.

## 2. Prerequisites and readiness

Retrieve the following knowledge without looking at the notes first. If you cannot answer, revisit the indicated earlier material.

| Prerequisite | Required skill | Revisit if needed |
|---|---|---|
| CPU, RAM and persistent storage | Distinguish working processor state from main memory and retained files. | Module 01 |
| Binary and hexadecimal | Convert small numbers and group four bits per hex digit. | Module 02 lessons 01–02 |
| Unsigned and two's complement integers | Interpret the same bits in two ways and identify representable ranges. | Module 02 lessons 05–06 |
| Addition, carry and overflow | Retain the low bits of a fixed-width sum and identify overflow. | Module 02 lesson 07 |
| Gates and ALU | Distinguish combinational outputs from saved state. | Module 03 lessons 03–04, 08 |
| Clocked registers | Explain an enabled update and a hold at an active clock edge. | Module 03 lessons 09–10 |
| Stored-program CPU | Explain why instructions are fetched using an address. | Lesson 01 |
| Datapath and control | Identify source operands, writeback data and register write enable. | Lesson 02 |

### 2.1 Retrieval diagnostic

1. What is the unsigned value of `1111`? What is its signed four-bit two's complement value?
2. Compute `0111 + 0001` in four bits. Is there a carry beyond bit 3? Is the mathematical signed result representable?
3. A clocked register holds 5. Its input is 9 and its write enable is 0 at the active edge. What does it hold afterward, assuming no reset?
4. What is the difference between a register index and its contents?
5. What does the next-PC selector do in the previous lesson's datapath?
6. Is a value appearing on an ALU output automatically written to a register?

**Check after attempting:** 1. 15 and −1. 2. `1000`; no carry; signed +8 is outside the range −8 to +7. 3. 5. 4. The index identifies a register; its contents are the stored bits. 5. It selects the next instruction address, for example the sequential address or branch target. 6. No: a valid destination and enabled architectural update are necessary.

These are retrieval questions for this lesson, not a replacement for the module admission diagnostic. Correct any missed prerequisite and solve a fresh variation independently before proceeding.

## 3. Learning objectives and depth contract

By the end of this lesson, you should independently be able to:

- Explain what CPU registers store and how enabled updates preserve state across instructions.
- Identify RV32I integer register names, widths, `x0`, the PC and the conventional roles of `x1` and `x2`.
- Distinguish architectural registers, physical implementation state, a teaching-model IR, and main memory.
- Trace sequential PC updates and a simple branch without inventing a saved comparison result.
- Calculate zero, sign, carry and signed overflow indicators for fixed-width addition.
- Interpret `0x80000000` and `0xFFFFFFFF` as signed and unsigned 32-bit integers.
- Explain the difference between x86-64 arithmetic status flags, AArch64 NZCV and RV32I's direct register comparisons.
- Trace all three supplied RV32I instructions, including an attempted write to `x0`, with the flags column correctly marked `N/A`.
- Record an independent prediction and correction in the learning notebook without fabricating observations.

**M — Master now:** register values and indices, enabled state updates, RV32I register/PC state, IR versus PC, signed and unsigned interpretations, carry versus signed overflow, state traces and the absence of general RV32I integer condition flags.

**I — Introductory understanding:** architectural versus physical register organization; other ISAs' condition flags; software register conventions and register pressure. Explain the differences without memorizing the entire register or instruction catalog.

**D — Defer:** detailed instruction encodings (lesson 05), branch and addressing mechanisms (06–08), register renaming (13), complete x86-64/AArch64 comparisons (15–16), process context and interrupts (module 08), calling conventions and compiler allocation (module 12), vector/accelerator register organization (module 16). No HDL design, privileged access, complex assembly programming or production benchmarking is required here.

## 4. Architecture and notation contract

Use the **RV32I base integer ISA, version 2.1**, for all main traces. ISA means Instruction Set Architecture: the contract that defines instruction behavior and programmer-visible state. The teaching model is a functional sequential view, consistent with the module's Ripes RV32 single-cycle baseline with optional extensions disabled. Cross-ISA examples are explicitly identified and do not run in this RISC-V model.

| Symbol or term | Meaning in this lesson |
|---|---|
| `XLEN=32` | Integer register width is 32 bits. |
| `R[xn]` | Current 32-bit value stored in integer register `xn`. |
| `x0` | Always reads as zero; a destination write does not change it. |
| `PC` | Byte address of the current instruction at the pre-instruction trace boundary. |
| `P` | Illustrative program entry byte address; use actual P when running a simulator. |
| `IR` | Instruction register in a teaching implementation that explicitly latches instruction bits. |
| `rd`, `rs1`, `rs2` | Destination, first source and second source register indices. |
| `imm`, `sext` | Encoded constant (immediate) and sign extension. |
| `←` | State update, not mathematical equality. |
| `0b`, `0x` | Binary and hexadecimal prefixes. |
| `n` | Bit width in a mathematical example. |
| `U(a)`, `S(a)` | Unsigned and signed interpretations of bit pattern a. |
| `N/A` | Not applicable; in a trace, no general RV32I integer condition flags exist to record. |

All main examples assume ordinary supported instructions completing normally, no compressed instructions, aligned instruction locations, no exceptions or interrupts, no I/O, no privileged operations and no self-modifying code. Instructions occupy four bytes in this selected base configuration. General-purpose arithmetic retains the low 32 bits. Concrete PC values are illustrative; use the simulator's actual program entry when observing a run. Register state is written in eight hex digits where practical. Unless stated otherwise, unmentioned registers and data memory are unchanged. Initial values are fixtures, not claims about hardware reset values.

**Evidence convention:** S means supplied fixture/specification, D means derived result, O means observation from an actual run, and U means unknown with a reason. The worked traces in this lesson are derived expectations, not observations.

## 5. Registers and persistent computational state

### 5.1 From a bit to a register

A bit has two possible values, 0 and 1. A register made to hold four bits can represent 16 distinct patterns, from `0000` to `1111`. Combining more storage bits increases the number of possible patterns. A 32-bit register represents $2^{32}$ distinct patterns. Those patterns can be interpreted as numbers, addresses or other data according to the instructions that use them.

The register stores bits, not a permanent label saying "signed integer" or "address." For example, `0xFFFFFFFF` can represent unsigned 4,294,967,295 or signed −1 in 32-bit two's complement. The stored bits do not change when you choose another interpretation.

A clocked register, as studied in Module 03, captures its input at the designated clock edge when enabled. A combinational signal can change between edges, whereas the stored output remains stable until an applicable state update. This is an educational synchronous model, not a claim that all internal circuitry or reset behavior has the same design.

```text
                candidate next value
                        |
                        v
              +-------------------+
 write enable |  clocked register |----> stored output Q
 -----------> |                   |
 clock ------>|                   |
              +-------------------+

At an active edge (no reset):
  enable = 1 : Q_next = input
  enable = 0 : Q_next = Q_old
```

Suppose the old four-bit value is `0101` (5), and a combinational ALU produces `1001` (9). With write enable 0 the output remains `0101` after the edge. With write enable 1 it becomes `1001`. Thus a correct calculation can coexist with an unchanged stored value.

### 5.2 What makes registers useful?

A register holds operands and results close to the computation units. Typical uses include keeping a running total, holding an address for a load, preserving a value needed by a later instruction, and retaining information used for control flow. General-purpose registers are reusable; special-purpose architectural state has a defined role. The exact distinction depends on the ISA.

| Resource | Typical function | How to reason about it here |
|---|---|---|
| CPU integer register | Hold frequently used operands and results. | Small, explicitly named architectural state. |
| Main memory (ordinary RAM) | Hold larger programs and working data. | Accessed using addresses; ordinary RAM is volatile. |
| Persistent storage | Retain files and other data across power loss. | Not the register file and not the instruction register. |

Registers are generally much smaller in total capacity than main memory and can supply operands with low latency. This does not imply a universal timing number or that every instruction accessing registers has the same latency. The exact design, clock, dependencies and instruction determine performance. Memory hierarchy is studied in the next module.

## 6. RV32I integer registers

### 6.1 Register namespace and width

RV32I provides 32 architectural integer register names, `x0` through `x31`, each representing a 32-bit value. `x0` always reads as all zeros; the other 31 can hold ordinary integer bit patterns. The PC is separate from this set. The register namespace does not imply that a hardware designer must implement 32 identical writable physical registers.

With 32 choices, five bits suffice to identify one register because $2^5=32$. For example, the index of `x6` is decimal 6 (`00110` in five bits). That does not mean the register stores 6. Its contents might be `0x00000007`, `0xFFFFFFFF`, or another pattern.

| Architectural name | Index (decimal) | Index (5-bit binary) | Illustrative contents |
|---|---:|---|---|
| x0 | 0 | `00000` | `0x00000000` (fixed) |
| x1 | 1 | `00001` | `0x00000040` |
| x2 | 2 | `00010` | `0x10000000` |
| x6 | 6 | `00110` | `0x00000007` |
| x31 | 31 | `11111` | `0xFFFFFFFF` |

The displayed contents for x1, x2, x6 and x31 are hypothetical, not initialization requirements. Full instruction field formats are reserved for lesson 05.

### 6.2 The register file and writeback

A register file groups register state and supplies access interfaces. In the previous lesson's teaching model, two conceptual read ports provide operands, and one write port receives the candidate result. Reads select values; they do not consume or erase them. An enabled write changes the designated destination at the state boundary.

```text
   rs1 index ---->+---------------------+----> first operand
   rs2 index ---->| RV32I register file |----> second operand
   rd index ----->| x0 ... x31          |
 write data ----->| writeback input     |
 RegWrite ------->| write enable        |
 clock ---------->+---------------------+

    x0 read = 0; architectural writes to x0 are discarded.
```

For `add x8,x6,x7`, if `x6=7`, `x7=3`, and `x8=0`, the two reads return 7 and 3. The ALU computes 10. When the instruction completes, `x8=10`, and `x6` and `x7` remain unchanged. The PC also moves to the next instruction in this normal sequential example. No data-memory update is needed.

For `addi x6,x6,1`, with `x6=7`, the instruction reads the old value 7, adds 1 and writes 8 to the same architectural register. This does not require two architectural registers named x6. The computation uses pre-instruction state and produces post-instruction state.

### 6.3 The special case of x0

A constant-zero register is useful because instructions can use zero without first loading it. In RV32I, `addi x6,x0,7` copies the constant 7 into x6 by adding 7 to zero. The instruction `addi x0,x6,1` may produce a candidate sum, but the architectural value of x0 remains zero regardless of that sum. This is not ordinary write protection that software can remove.

Discarding a destination value is not a universal rule that the entire instruction has no effects. For example, a load with destination x0 must still perform the architecturally required memory access and associated effects. In this lesson's arithmetic-only x0 examples there is no memory access, and normal instruction progression still occurs. Do not use x0 to infer that arbitrary instructions are safe to ignore.

### 6.4 ABI conventions: x1 and x2

A software convention is an agreement that allows separately developed software components to cooperate. The Application Binary Interface (ABI) includes such agreements for compiled programs. The standard RISC-V calling convention uses x1 (`ra`) for return addresses and x2 (`sp`) for the stack pointer. A return address helps a program resume after a function call; a stack pointer identifies a location used for stack storage.

| Name | Standard software convention | Important qualification |
|---|---|---|
| x1 / ra | Return address | Base RV32I does not require every return address to reside in x1. |
| x2 / sp | Stack pointer | Base RV32I has no dedicated architectural stack-pointer register separate from the integer set. |
| x0 / zero | Constant zero | This behavior is an ISA rule, not merely an ABI convention. |

Do not treat arbitrary writes to ra or sp in a real program as harmless; software may rely on these values. Our synthetic teaching traces use x6, x7 and other explicitly supplied registers. Calling convention rules, stacks and function execution are later topics.

## 7. Program counter (PC)

### 7.1 Role and normal progression

The PC is not a count of how many instructions have executed. In the RV32I functional model, it identifies the byte address of the current instruction. Instruction memory uses that address to supply instruction bits. Because our selected instructions are four bytes long, the next sequential address is `PC+4`, not `PC+1`.

For example, if `PC=0x00000020`, the next sequential PC is `0x00000024`. The address difference is four bytes. In decimal, 32 + 4 = 36. A following sequential instruction would be at `0x00000028` (40 decimal).

```text
        pre-instruction state
        PC = 0x00000020
                 |
                 v
       fetch instruction at 0x20
                 |
                 v
       decode and execute normally
                 |
                 v
       choose sequential PC + 4
                 |
                 v
        post-instruction state
        PC = 0x00000024
```

When the previous instruction has completed, the new PC is the location for the next instruction in our sequential trace. Hence people sometimes describe a PC as pointing to the "next instruction to execute." Always specify the state boundary. This lesson's pre-instruction PC is the address of the instruction being traced. In real overlapping implementations, internal fetch addresses and the architectural instruction boundary need not coincide.

### 7.2 Branches: choosing another PC

A branch is an instruction that can change the normal progression based on a condition. For RV32I `beq rs1,rs2,label`, the condition is equality of the two source-register values. The label identifies a target instruction address. If equal, the next PC is that target; if unequal, it is the current PC plus four. The target is relative to the current branch address in the RV32I encoding; detailed encoding is deferred to lesson 05.

Suppose a branch is located at `0x00000020` and its target at `0x0000002C` (a displacement of +12 bytes).

| R[x6] | R[x0] | Condition for `beq x6,x0,label` | Next PC |
|---|---|---|---|
| `0x00000000` | `0x00000000` | Equal; taken | `0x0000002C` |
| `0x00000001` | `0x00000000` | Not equal; not taken | `0x00000024` |

The branch itself does not write either source register or data memory. It also does not save a general integer zero flag. The condition is evaluated using its operands and the next-PC logic chooses the address. In other situations, jumps, exceptions or interrupts can redirect control flow; compressed or variable-length instructions can also alter the sequential address increment. Those mechanisms are outside the current examples.

## 8. Instruction register (IR)

### 8.1 PC versus instruction bits

An instruction register, when present in an implementation, retains the bits of an instruction so that the processor can decode or operate on them during subsequent work. The PC provides an address; the IR holds the instruction encoding obtained from that address. They are not interchangeable.

Consider a teaching multicycle model with a fetch stage that latches the instruction and holds the PC at the current instruction address until a later completion step. This timing choice is illustrative; a different multicycle implementation may update the PC earlier and retain the old address elsewhere.

```text
              address                   encoded instruction
 +------+       |       +------------+         |       +------+
 |  PC  |-------+------>| instruction|---------+------>|  IR  |
 +------+               |   memory   |                 +------+
                        +------------+                     |
                                                           v
                                                     decoder/control
```

A fetch might occur at `PC=0x00000000`, with memory supplying the bits `0x00700313`, which encode `addi x6,x0,7` in RV32I. In this specific teaching multicycle model the IR can capture those bits while the PC retains the current instruction address until the completion step. The decoder then interprets the encoded operation. At completion x6 becomes 7 and PC advances to `0x00000004`. The IR need not immediately change merely because the PC changed; its own update control determines what it stores. Full bit-field decoding is not required here.

### 8.2 Why a dedicated IR is not universal

In the simplified single-cycle datapath of lesson 02, the instruction memory's combinational output can drive the decoder directly. The PC stays stable during the modeled computation, and the model does not need a separately latched IR between fetch and decode. Pipelined implementations can instead hold instruction bits or decoded information in several internal storage elements. An ISA need not provide a software-readable IR at all.

| Property | PC (RV32I architectural model) | IR (teaching multicycle implementation) |
|---|---|---|
| Meaning | Address of the current instruction at the trace boundary. | Captured instruction encoding. |
| Example | `0x00000000` | `0x00700313` |
| Updated by | Next-PC selection and applicable control flow. | Instruction-latch control. |
| Required as separate software-visible state? | PC is part of the RV32I programmer's model. | No separate architecturally readable IR is required by RV32I. |

Do not confuse a decoded instruction display in a simulator with proof that an architectural IR exists. If the Ripes model exposes no IR, mark it N/A for that model rather than inventing an IR value in an observation record.

## 9. Architectural state versus internal implementation state

Architectural state is the state whose behavior is defined by the ISA and matters to software. In the restricted RV32I traces it includes the integer register values, PC and relevant data-memory contents. An implementation must preserve the specified observable effects even if its internal organization is different. Full architectural state in a real execution environment may include additional state not studied here.

Microarchitectural state is internal implementation information used to realize the architectural contract. A latched instruction, an ALU carry wire, an internal equality signal, pipeline storage or physical register allocation can belong to this category. Merely displaying an internal signal does not make it architectural state.

```text
        software-visible contract
        x0 ... x31, PC, memory effects
                   ^
                   | must preserve specified behavior
        +------------------------------------+
        | implementation                     |
        | internal wires, control, storage,  |
        | possible physical registers        |
        +------------------------------------+
```

For example, a modern implementation can map an architectural name such as x6 onto an internal physical register. It may later use a different physical register for a new version of x6, while software still sees the specified x6 value at the correct architectural boundary. This is register renaming intuition, not an additional RV32I architectural register set. Detailed scheduling and retirement are deferred to lesson 13.

Retirement, in this lesson's normal functional examples, means the instruction has completed its architectural effects. A speculative implementation may compute intermediate results before retirement; those results are not automatically the committed program state. Do not attempt to infer exact physical register counts or internal timing from our diagrams.

## 10. Fixed-width arithmetic: mathematical foundations of status indicators

### 10.1 Unsigned and signed interpretation

An n-bit unsigned number represents a value from 0 to $2^n-1$. In n-bit signed two's complement, the range is $-2^{n-1}$ to $2^{n-1}-1$.

If the most significant bit (MSB, the leftmost bit in these drawings) is 0, the signed value equals the unsigned value. If it is 1, the signed value is the unsigned value minus $2^n$.

| Width | Unsigned range | Signed two's complement range |
|---|---|---|
| 4 bits | 0 to 15 | −8 to +7 |
| 32 bits | 0 to 4,294,967,295 | −2,147,483,648 to +2,147,483,647 |

For `1000` in four bits, the unsigned value is 8. Its signed interpretation is $8-16=-8$. The same pattern is not simultaneously two different stored values; it is one pattern with two possible meanings.

### 10.2 Retaining the low bits of a sum

Let a and b be n-bit operand patterns. Their unsigned sum is $T=U(a)+U(b)$. The retained n-bit result has unsigned value

$$
r=T\bmod 2^n.
$$

Here `mod` means the remainder after division by the stated positive modulus. For a four-bit sum, the modulus is 16. If the full sum is 17, the stored low four bits represent $17\bmod16=1$. The carry beyond bit 3 is not part of that four-bit result.

### 10.3 Four distinct mathematical indicators for addition

These definitions describe ordinary fixed-width binary addition with no input carry. They do not assert that a given ISA stores the indicators as flags.

| Indicator | Equals 1 when… | Meaning |
|---|---|---|
| Zero (Z) | The retained result is all zeros. | The stored result is zero, not necessarily the full mathematical sum. |
| Sign/negative (S or N) | The result's MSB is 1. | The retained pattern is negative under signed two's complement. |
| Carry (C) | The unsigned full sum is at least $2^n$. | The unsigned sum exceeds the n-bit range. |
| Signed overflow (V or OF) | The exact signed sum is outside the signed n-bit range. | The retained signed value cannot represent the mathematical signed result. |

For ordinary addition, signed overflow also occurs exactly when the two input sign bits agree and the retained result's sign bit differs. If the input signs differ, their exact signed sum cannot exceed the signed range. This rule is specific to addition; do not reuse it unchanged for subtraction or arbitrary ALU operations.

Carry and signed overflow answer different questions. Carry uses unsigned interpretation; signed overflow uses signed interpretation. A sign bit of 1 alone does not prove overflow. Zero alone does not prove that the full sum was zero.

### 10.4 Required worked example: 7 plus 1 in four bits

```text
       0111       unsigned 7, signed +7
     + 0001       unsigned 1, signed +1
     ------
     0 1000       full five-bit unsigned sum = 8
     ^ ^^^^
 carry retained four bits
```

1. Bit 0: 1 + 1 = binary `10`; write 0, carry 1 into bit 1.
2. Bit 1: 1 + 0 + 1 = binary `10`; write 0, carry 1 into bit 2.
3. Bit 2: 1 + 0 + 1 = binary `10`; write 0, carry 1 into bit 3.
4. Bit 3: 0 + 0 + 1 = 1; write 1, carry beyond bit 3 = 0.
5. The result is `1000`. As unsigned it is 8, which fits in four bits. As signed it is −8, even though the exact signed sum is +8, which does not fit.

The indicators are therefore Z=0, S/N=1, C=0, V/OF=1. This is the same four-bit ADD convention introduced in the earlier digital-logic and ALU work. It is a pedagogical arithmetic example, **not a four-bit RV32I processor or an observed flags register**.

### 10.5 More examples: separate carry from overflow

First calculate the full unsigned sum, then the retained bits, then the exact signed sum. Only then determine the indicators.

| Inputs (4 bits) | Full unsigned sum | Retained result | Exact signed sum | Z | N | C | V |
|---|---:|---|---:|---:|---:|---:|---:|
| `0111 + 0001` | 8 | `1000` | +8 | 0 | 1 | 0 | 1 |
| `1111 + 0001` | 16 | `0000` | 0 | 1 | 0 | 1 | 0 |
| `1000 + 1000` | 16 | `0000` | −16 | 1 | 0 | 1 | 1 |
| `0010 + 0011` | 5 | `0101` | +5 | 0 | 0 | 0 | 0 |
| `1110 + 0001` | 15 | `1111` | −1 | 0 | 1 | 0 | 0 |

In row 2, `1111` is signed −1, so −1 + 1 = 0 fits signed four-bit arithmetic even though unsigned 15 + 1 carries. In row 3, both unsigned and signed ranges are exceeded. In row 5, the retained signed result is negative but correct, so V=0. These cases are useful counterexamples to the claim that carry, negativity and signed overflow mean the same thing.

### 10.6 Transfer to RV32I: a 32-bit boundary

For the supplied initial value `x6=0x7FFFFFFF`, read `addi x7,x6,1`.

- The source bit pattern has unsigned and signed value 2,147,483,647.
- Add 1: the exact sum is 2,147,483,648.
- Retain the low 32 bits: `0x80000000`.
- This value fits unsigned 32-bit arithmetic, so the mathematical carry is 0.
- The signed maximum was 2,147,483,647. The exact signed result is not representable; the mathematical signed overflow indicator is 1.
- The signed interpretation of the retained pattern is $2,147,483,648-4,294,967,296=-2,147,483,648$.

The instruction writes `x7=0x80000000`; x6 is unchanged. RV32I base integer addition does not raise an arithmetic-overflow trap or update a general integer condition-code register. Record the architectural flags column as `N/A`, even though the arithmetic indicators can be derived by hand. An arithmetic overflow trap is distinct from unrelated exceptions that might occur in a real execution environment.

## 11. Status flags and ISA-specific behavior

### 11.1 What is a stored condition flag?

A condition flag is an indicator that some architectures save as software-visible processor state. A subsequent instruction may test it to decide whether to branch or perform another operation. The flag value may describe a previous computation rather than the operands of the current instruction. It remains valid according to that ISA's update rules until another operation changes it.

A combinational zero signal is different: it is the output of a circuit for current input values and need not persist. To become an architectural condition flag, the ISA must specify the visible state and relevant update rules.

```text
 Illustrative architecture with saved arithmetic flags:
   operands -> ALU -> candidate result -> destination register
                 |
                 +--> condition indicators -> enabled flag storage
                                                    |
                                              later condition test

 RV32I equality branch (conceptual):
   R[rs1] ----+
              +--> equality comparator --> next-PC selector --> PC
   R[rs2] ----+
   No general integer condition-code register is written.
```

The first drawing is a conceptual implementation, not an exact x86 or Arm circuit. The second is a possible RV32I branch datapath; an implementation may perform equality testing inside its ALU instead.

### 11.2 Introductory x86-64 status flags

In x86-64, the architectural RFLAGS register includes several arithmetic status flags. The ordinary flag-setting integer `ADD` instruction updates the following selected flags based on its operation width. There are other flags, including parity and auxiliary carry, not required in this lesson.

| Name | Meaning for ordinary ADD |
|---|---|
| CF — Carry Flag | Carry beyond the unsigned operand width. |
| ZF — Zero Flag | Retained result is zero. |
| SF — Sign Flag | Most significant bit of the retained result. |
| OF — Overflow Flag | Signed result is outside the representable range. |

For a hypothetical 32-bit x86 `ADD EAX, 1` in Intel syntax, with EAX initially `0x7FFFFFFF`, the resulting EAX is `0x80000000`. CF=0, ZF=0, SF=1, OF=1. This example concerns the ordinary flag-setting ADD form, not every possible instruction or extension. Other instructions may preserve flags, set only some, or leave particular flags undefined. Always use the instruction-specific rule.

A later conditional branch such as a zero/equality condition can test ZF. Unlike RV32I `beq`, such a flag-based branch does not itself need to compare two explicitly named source registers. The detailed x86 instruction and condition-code catalog is deferred.

### 11.3 Introductory AArch64 NZCV

AArch64 has four commonly used condition flags: N (negative), Z (zero), C (carry) and V (signed overflow). These correspond to selected arithmetic conditions, but whether the flags change depends on the instruction. The ordinary integer `ADD` does not update NZCV; the corresponding flag-setting `ADDS` does.

Suppose W6 initially contains `0x7FFFFFFF` and the 32-bit flag-setting instruction `ADDS W7, W6, #1` executes. W7 becomes `0x80000000`, N=1, Z=0, C=0 and V=1. Here W6 and W7 denote 32-bit register operands of AArch64; they are not RV32I names. If the instruction were `ADD W7, W6, #1`, the numerical result would be the same, but prior NZCV would be preserved. Without the initial flag values, the post-ADD flags cannot be assigned new values; write "unchanged, prior values unknown" when appropriate.

### 11.4 Addition versus subtraction: a caution

For addition, the carry rule used in section 10 matches the ordinary flag-setting additions illustrated for x86 and AArch64. Subtraction conventions must be checked separately. For a simple unsigned subtraction 0 − 1, a borrow is needed. Ordinary x86 `SUB` sets CF to indicate a borrow, while AArch64 `SUBS` clears C when a borrow is required (C=1 means no borrow for that subtraction). Thus do not assume that a carry/borrow column has the same meaning across architectures and instructions. Detailed subtraction flag derivations are outside this lesson's mastery requirement.

### 11.5 RV32I: direct comparison rather than saved integer flags

RV32I `add`, `addi` and `sub` retain their 32-bit arithmetic result without updating a general integer NZCV- or RFLAGS-like condition-code register. RV32I conditional branches compare register values directly. For equality, `beq` tests equal bit patterns; `bne` tests unequal patterns. Other instructions can compare signed or unsigned values, covered later. The absence of this general integer flag mechanism does not mean that RISC-V has no status-related architectural state anywhere; privileged state and other extensions are outside our base integer lesson.

| Architecture and instruction | Destination result | Selected condition-state effect |
|---|---|---|
| RV32I `addi x7,x6,1` | Low 32-bit sum | N/A (no general integer condition flags). |
| x86-64 ordinary `ADD EAX, 1` | Low 32-bit sum in EAX | Updates CF, ZF, SF, OF and other arithmetic flags. |
| AArch64 `ADDS W7,W6,#1` | Low 32-bit sum in W7 | Updates NZCV. |
| AArch64 `ADD W7,W6,#1` | Low 32-bit sum in W7 | Preserves NZCV. |

**Important:** This table compares selected instruction behavior, not entire architecture designs. Do not use x86 or AArch64 mnemonics inside an RV32I simulation. Different flag mechanisms can express similar program decisions using different instructions.

## 12. Required worked example: trace registers and PC together

### 12.1 Supplied instruction sequence and initial state

Read the following fixture; you are not required to author an assembly program. The label `label` identifies the supplied target, not another executed instruction in the assessed interval.

| Address | Instruction or label |
|---|---|
| P | `addi x6,x0,-1` |
| P+4 | `addi x0,x6,1` |
| P+8 | `beq x6,x0,label` |
| P+12 | `addi x7,x0,2` (fall-through; not traced) |
| P+16 | `label: addi x7,x0,3` (target; not traced) |

Use illustrative P=`0x00000000`, x6=`0x00000000`, x7=`0x00000000`, x0 fixed zero. Other registers and data memory can have arbitrary initial contents; the three instructions neither read nor modify them. Stop after exactly the three assessed instructions have completed; do not execute the fall-through or target instruction. The target exists to make the branch meaningful.

### 12.2 Instruction 1 — create a negative bit pattern

At P, `addi x6,x0,-1` means add the immediate −1 to x0 and place the retained 32-bit result in x6. The immediate −1 is sign-extended from its encoded 12-bit two's complement form. The architectural calculation is:

```text
R[x0] = 0x00000000
sign-extended -1 = 0xFFFFFFFF
sum (low 32 bits) = 0xFFFFFFFF
R[x6] <- 0xFFFFFFFF
PC    <- P+4
```

The result is signed −1 or unsigned 4,294,967,295. It is not an address unless subsequently used as one. x0 and x7 remain unchanged; no data-memory write occurs. The roadmap's single-instruction trace is:

```text
Before at P:   x0=0, x6=0, PC=P
Instruction:  addi x6,x0,-1
After retire: x0=0, x6=0xFFFFFFFF, PC=P+4
Flags column: N/A (RV32I integer condition flags)
```

### 12.3 Instruction 2 — a candidate zero is not a destination update

At P+4, `addi x0,x6,1` reads x6=`0xFFFFFFFF` and adds 1. The full unsigned sum is 4,294,967,296. Retaining the low 32 bits produces `0x00000000`. The mathematical carry is 1, but the signed operands are −1 and +1, so the mathematical signed overflow is 0.

The destination is x0. It always remains zero. No architectural general-purpose register changes, and x6 still contains `0xFFFFFFFF`. The PC advances to P+8. This is not an instruction that clears x6, and it does not create a saved zero flag. The architectural effect must be distinguished from an implementation that might optimize away the candidate arithmetic altogether.

### 12.4 Instruction 3 — compare the actual source values

At P+8, `beq x6,x0,label` compares `0xFFFFFFFF` with `0x00000000`. These patterns differ. Therefore the branch is not taken; the next PC is P+12 rather than P+16. The preceding candidate zero is irrelevant. No integer register or data-memory write occurs, and no general integer condition flags are updated.

### 12.5 Complete expected architectural trace

| Step | PC before | Instruction | x0 after | x6 after | x7 after | PC after | Flags |
|---:|---|---|---|---|---|---|---|
| 0 | — | Initial state | `0x00000000` | `0x00000000` | `0x00000000` | `0x00000000` | N/A |
| 1 | `0x00000000` | `addi x6,x0,-1` | `0x00000000` | `0xFFFFFFFF` | `0x00000000` | `0x00000004` | N/A |
| 2 | `0x00000004` | `addi x0,x6,1` | `0x00000000` | `0xFFFFFFFF` | `0x00000000` | `0x00000008` | N/A |
| 3 | `0x00000008` | `beq x6,x0,label` | `0x00000000` | `0xFFFFFFFF` | `0x00000000` | `0x0000000C` | N/A |

All unlisted integer registers and all data-memory locations are unchanged. The branch target is `0x00000010`; the third instruction chooses the fall-through `0x0000000C`. Every row is a derived architectural prediction. The table does not assert a particular physical register allocation or real CPU execution time.

### 12.6 Controlled variation: branch taken

Replace only the first immediate −1 with 0. Preserve the addresses and the other two instructions. After step 1 x6=0. Step 2 computes 1 as its candidate arithmetic value, but x0 remains 0. Step 3 compares x6=0 with x0=0 and takes the branch, setting PC to P+16. This variation proves that the branch depends on the actual source register values, not on whether the previous arithmetic candidate happened to be zero.

## 13. Guided practice and optional simulator activity

### 13.1 Paper-first method

Complete the following activity using paper or [learning-notes.md](learning-notes.md). It does not require a compiler, privileged access or a simulator.

1. Draw a PC feeding instruction memory, then an optional IR feeding a decoder. Label the PC as an address and the IR as encoded instruction bits. Draw a second version with the IR omitted for a single-cycle teaching model.
2. Draw a register file with two read interfaces, a destination write path, and an enable. Mark x0 as constant zero. Explain which outputs may change before an edge and which architectural values may change after it.
3. Reproduce the three-instruction trace from section 12 without consulting the completed table. Record pre- and post-instruction PC, x0, x6, x7, memory changes and flags. Explain each update and every hold.
4. Solve the controlled variation with the first immediate 0. Compare the branch result with the original trace. State why the previous ALU candidate does not control the branch.
5. Independently compute the 32-bit boundary example in section 10.6 and the notebook's follow-up `addi x0,x7,1`. For the latter, the candidate is `0x80000001`; x0 remains zero, x7 remains `0x80000000` and the PC advances by four. Do not confuse a candidate calculation with an architectural change.
6. Write one limitation, such as why a physical IR is not guaranteed or why a status-register description from x86 cannot be copied into an RV32I trace.

### 13.2 Optional Ripes verification of the supplied sequence

The required guided laboratory and assessed project are later in the module. This optional observation reinforces the current theory without replacing those deliverables. Use the module's safe local environment; do not run arbitrary native assembly on the host, modify firmware, or use customer data. If Ripes is unavailable, complete the paper trace and record the optional observation as U with the reason; no simulation is required for this lesson's theory gate.

Use Ripes with the RV32 single-cycle teaching processor, optional ISA extensions disabled, and an approved synthetic program. UI labels can vary by version. Record the actual version and configuration rather than assuming they match a screenshot.

Enter the supplied fixture in the simulator's assembly editor (copying and reading only):

```asm
.text
addi x6,x0,-1
addi x0,x6,1
beq  x6,x0,label
addi x7,x0,2
label: addi x7,x0,3
```

- Assemble in the simulator and inspect its instruction listing. Confirm that the three assessed instructions are present as four-byte base instructions at offsets 0, 4 and 8 from the actual entry P, with target P+16. If the listing/configuration differs, stop and investigate before proceeding.
- Reset the simulated processor. Confirm the pre-instruction PC and x0, and inspect x6 and x7. For exact comparison with the worked table, set x6 and x7 to zero using the supported register-edit feature if necessary and available. Otherwise record their actual initial values and adjust the initial trace accordingly; x7 must retain its starting value throughout the three instructions.
- Preserve the predicted trace with the actual P and initial values before stepping. In the single-cycle model, use the processor's step control and compare state after each of the three instructions. Do not run past the third completion. Confirm PC by the next instruction address and distinguish it from any highlighted instruction that just executed.
- Record the actual x0, x6, x7 and PC after each step. No memory-writing instruction is present; distinguish that semantic prediction from any memory observation you actually made. Record integer flags as N/A. An internal ALU signal is not an architectural flag. If an IR is not exposed, do not invent its value.
- Repeat with the controlled variation, reset first, and confirm the instruction listing and target. Preserve the run identity and the first differing state. Stop after the branch; no system call or execution beyond the fixture is needed.

Expected results: original branch falls through to P+12 and the variant takes the branch to P+16. These are predictions, not observed outputs. If a simulator behaves differently, retain the evidence and investigate model selection, assembler listing, reset, step boundary, addresses and register radix before making a conclusion.

### 13.3 Observation and discrepancy worksheet

| Field | Learner record |
|---|---|
| Run ID, date, simulator version and model | ___ |
| Enabled ISA extensions and actual entry P | ___ |
| Fixture identity and initial register state | ___ |
| Prediction worksheet path and evidence class | ___ |
| Actual state capture path(s), if performed | ___ |
| First divergence, if any, and explanation | ___ |
| Correction and new independent retest | ___ |

| Step | Predicted PC after (D) | Observed PC after (O/U) | Predicted x6 (D) | Observed x6 (O/U) | x0/x7 checks, evidence ID and notes |
|---:|---|---|---|---|---|
| 1 | ___ | ___ | ___ | ___ | ___ |
| 2 | ___ | ___ | ___ | ___ | ___ |
| 3 | ___ | ___ | ___ | ___ | ___ |

Record memory effects and flags separately: no data-memory writes are predicted; general integer flags are N/A. Attach or reference your actual evidence using the existing notebook/evidence arrangement. Do not create extra required folders or files in the curriculum tree. Never label the answer key as your observation or independent prediction. If no run was attempted, mark the observation U with the reason or N/A for a purely manual task, consistent with the notebook.

## 14. Engineering applications, trade-offs and boundaries

| Discipline or situation | Why this lesson matters | Depth boundary |
|---|---|---|
| Software engineering | Understand that fixed-width machine values can wrap and debug incorrect branches. | Language-specific overflow semantics and debugging tools come later. |
| Backend and distributed systems | Recognize representation limits in counters, sizes and identifiers; do not equate a CPU register with shared application state. | Atomicity, concurrency and distributed consistency are separate topics. |
| Data engineering | Understand integer representation limits when choosing data types and validating transformations. | Database type rules and data formats are studied in their own modules. |
| DevOps and SRE | Distinguish a program's execution state from an application log or host resource metric. | Process inspection, core dumps and profiling are deferred. |
| Machine learning and deep learning | Understand the importance of numeric width and representable ranges. | Tensor arithmetic, floating point, saturation and quantization have distinct semantics. |
| MLOps and AI infrastructure | Build intuition for instruction behavior, hardware compatibility and diagnosing computation versus memory bottlenecks. | Actual accelerator registers, compiler lowering and benchmarks are later subjects. |

Registers provide fast but limited state. Adding capacity or access ports can increase hardware area, energy and design complexity. When a program needs more simultaneously live values than available registers, compilers may need to save some values to memory and reload them (register spilling). This is an introductory trade-off, not a claim about a particular compiler or workload's performance.

A dedicated instruction latch can simplify some multicycle control arrangements but adds state and requires update timing. A single-cycle model may use direct instruction-memory output instead, while a pipeline may retain several instructions in different stages. Saved condition flags can support compact flag-based decisions or carry propagation; direct register comparison can express branch dependencies without a general saved condition-code register. Neither mechanism by itself proves one ISA is faster. Measure actual implementations and workloads in the appropriate later module.

A host running Ripes has its own OS and real processor registers. The simulated register file is modeled state in the application, not a direct view of the host's physical registers. Likewise, an AI model's parameters are not the CPU's register file. These distinctions prevent incorrect conclusions about deployment and compute performance.

## 15. Common mistakes and remediation

| Misconception | Correction | Revisit |
|---|---|---|
| x6 contains the number 6. | x6 is a name/index; its contents depend on state. | §6 |
| There must be 32 identical writable physical registers. | Architectural names specify behavior; x0 is fixed and physical implementation can differ. | §6, §9 |
| A PC counts completed instructions. | It identifies an instruction address in this model. | §7 |
| PC always increases by one or four. | Four applies only to normal sequential base instructions here; control flow and other instruction lengths can change it. | §7 |
| IR contains the instruction address. | PC identifies an address; a teaching IR retains instruction bits. | §8 |
| Every CPU has an architecturally readable IR. | The presence of a separate IR is implementation-dependent. | §8 |
| x0 can be overwritten by an enabled arithmetic write. | x0 stays zero regardless of the candidate result. | §6, §12 |
| All instructions targeting x0 can be skipped without effects. | Destination discard is not an exemption from other required instruction effects. | §6 |
| Carry and signed overflow are equivalent. | Carry describes unsigned range; overflow describes signed range. | §10 |
| A negative result always indicates overflow. | Negative values can be representable and correct. | §10 |
| A zero result means there was no carry. | `1111+0001` gives zero with carry in four bits. | §10 |
| Every ALU zero wire is a stored status flag. | A combinational indicator is not necessarily architectural state. | §9, §11 |
| RV32I BEQ tests the last arithmetic zero flag. | It compares its current source-register values. | §11, §12 |
| AArch64 ADD and ADDS have identical flag effects. | ADD preserves NZCV; ADDS updates it. | §11 |
| CF or C has universal borrow semantics. | Subtraction conventions depend on ISA and instruction. | §11 |
| A simulator prediction is an observation. | An observation requires an actual run and evidence. | §13 |

## 16. Independent assessment

Attempt all items before reading the key. Use the established RV32I assumptions unless a question states another architecture. Show your reasoning, not only a final value.

### 16.1 Conceptual and architectural questions

1. Explain how a register differs from an ALU output and ordinary main memory. Describe an enabled update and a disabled update at the active clock edge.
2. How many integer register names does RV32I provide, how wide are they, and how many can hold variable values? Is the PC one of x0–x31?
3. Why does x0 remain zero even if a conceptual write enable is asserted? Give one reason that an instruction targeting x0 cannot always be treated as having no effects.
4. Draw the PC-to-instruction-memory-to-IR-to-decoder relationship for a teaching multicycle model and a second version without a dedicated IR. Explain which state is architectural and which is optional.
5. Explain the distinction between the conventional roles of x1 and x2 and the architectural rule for x0.
6. Classify each as architectural state or internal teaching/implementation state: x6, PC, a transient equality signal, a separate teaching IR, relevant program-visible memory and a physical register allocation map.
7. Explain why a branch's decision in RV32I cannot be inferred from the previous ALU output.
8. Explain why a flag-setting x86 ADD, AArch64 ADD and AArch64 ADDS cannot be assumed to produce identical condition-state effects. What must the flags column say for RV32I integer ADDI?

### 16.2 Mathematical questions

For each four-bit sum, calculate the full unsigned sum, retained pattern, signed interpretation of the retained pattern, and mathematical Z/N/C/V indicators.

| ID | Operands |
|---|---|
| M1 | `0110 + 0011` |
| M2 | `1101 + 0100` |
| M3 | `1001 + 1110` |
| M4 | `1111 + 1111` |
| M5 | `0000 + 0000` |

M6. Give the signed and unsigned 32-bit interpretations of `0x80000000` and `0xFFFFFFFF`. Show the conversion for negative values.

M7. For `0xFFFFFFFF + 0x00000001` in 32 bits, derive the retained result and the four mathematical indicators. Would RV32I ADDI store those indicators as flags?

### 16.3 Independent trace: a different branch result

Use illustrative P=`0x00000040`. Initially x0=0, x6=0, x7=5, x8=0. Data memory and all other registers are arbitrary and unchanged by the assessed sequence. Stop after four completed instructions, with the label serving as the target of the fourth.

| Address | Supplied instruction |
|---|---|
| `0x00000040` | `addi x6,x0,3` |
| `0x00000044` | `addi x6,x6,-3` |
| `0x00000048` | `addi x0,x7,1` |
| `0x0000004C` | `beq x6,x0,done` |
| `0x00000050` | `addi x8,x0,9` (fall-through) |
| `0x00000054` | `done: addi x8,x0,4` (target) |

Fill in the pre/post-PC, candidate calculation where applicable, x0, x6, x7, x8, data-memory effects, branch decision and flags. Explain why the third instruction's candidate is not the comparison input in the fourth. Which instruction would execute next if execution continued? Do not execute that next instruction as part of the trace.

### 16.4 Answer key (read only after attempting)

**Conceptual answers:**

1. A register stores a bit pattern across updates; an ALU output is a computed signal; main memory is a larger addressed storage resource. With enable asserted the teaching register captures the input at the active edge; otherwise it holds the old value, barring reset or other excluded events.
2. 32 names, 32 bits each, 31 variable integer registers and x0 fixed; PC is separate.
3. The ISA fixes x0 to zero. For instance, an instruction such as a load to x0 still has required memory-access behavior; destination discard does not eliminate all effects.
4. PC supplies the address; memory supplies the encoding; a teaching IR latches it, then supplies the decoder. Without an IR, instruction output feeds the decoder directly in the conceptual single-cycle model. The PC belongs to the architectural model; that separate teaching IR is optional.
5. `ra`/x1 and `sp`/x2 are ABI conventions; x0's constant-zero behavior is an ISA requirement.
6. Architectural: x6, PC and program-visible memory. Internal: transient equality signal, separate teaching IR and physical register allocation map.
7. BEQ compares the current register values directly. It does not consume a saved general integer zero flag in RV32I.
8. Ordinary x86 ADD updates arithmetic flags; AArch64 ADD preserves NZCV; ADDS updates NZCV. RV32I ADDI has N/A for general integer condition flags.

**Mathematical answers:**

| ID | Full unsigned sum | Retained bits | Retained signed value | Exact signed sum | Z | N | C | V |
|---|---:|---|---:|---:|---:|---:|---:|---:|
| M1 | 9 | `1001` | −7 | 9 | 0 | 1 | 0 | 1 |
| M2 | 17 | `0001` | 1 | 1 | 0 | 0 | 1 | 0 |
| M3 | 23 | `0111` | 7 | −9 | 0 | 0 | 1 | 1 |
| M4 | 30 | `1110` | −2 | −2 | 0 | 1 | 1 | 0 |
| M5 | 0 | `0000` | 0 | 0 | 1 | 0 | 0 | 0 |

M6. `0x80000000` = unsigned 2,147,483,648, signed 2,147,483,648 − 4,294,967,296 = −2,147,483,648. `0xFFFFFFFF` = unsigned 4,294,967,295, signed 4,294,967,295 − 4,294,967,296 = −1.

M7. Full unsigned sum is 4,294,967,296; retained result `0x00000000`. The mathematical indicators are Z=1, N=0, C=1, V=0 because signed −1 + 1 = 0. The RV32I general integer flags column is N/A.

**Independent trace key:** All values in the four register columns below are decimal; PC is hex. The candidate column is a calculation or comparison, not a guarantee of a physical internal signal.

| Step | PC before | Candidate or decision | x0 after | x6 after | x7 after | x8 after | PC after | Flags |
|---:|---|---|---:|---:|---:|---:|---|---|
| 1 | `0x40` | 0+3=3 | 0 | 3 | 5 | 0 | `0x44` | N/A |
| 2 | `0x44` | 3−3=0 | 0 | 0 | 5 | 0 | `0x48` | N/A |
| 3 | `0x48` | 5+1=6, discarded | 0 | 0 | 5 | 0 | `0x4C` | N/A |
| 4 | `0x4C` | 0=0, taken | 0 | 0 | 5 | 0 | `0x54` | N/A |

Data memory is unchanged throughout; no unlisted register changes. The next instruction would be `done: addi x8,x0,4`, not the fall-through at `0x50`. It has not yet executed, so x8 is still zero. The candidate six from step 3 is irrelevant to the branch, which reads x6 and x0.

## 17. Mastery and completion gate

Use the module's 0/1/2 scale: 0 = cannot explain or perform; 1 = correct with guidance; 2 = independently correct with reasoning. Record evidence and any corrections in [learning-notes.md](learning-notes.md). Reading the answer key does not establish competence.

| Required competency | Evidence for a score of 2 | Score |
|---|---|---|
| Register state and x0 | Explain write versus hold and accurately identify RV32I register state, x0 and the PC; distinguish index from value. | Pending |
| PC and IR | Independently draw both models and label address versus encoding; explain the IR qualification. | Pending |
| Architectural versus implementation state | Correctly classify the six assessment items and explain physical register mapping at introductory depth. | Pending |
| Signed/unsigned reasoning | Correctly interpret both required 32-bit patterns and explain the fixed-width ranges. | Pending |
| Carry and overflow | Independently derive all four indicators for the required four-bit example, five fresh sums and the 32-bit boundary; explain counterexamples. | Pending |
| ISA-specific flags | Correctly distinguish RV32I, x86 ADD and AArch64 ADD/ADDS; never invent a saved RV32I condition flag. | Pending |
| Required three-instruction trace | Every register/PC state transition, branch choice, unchanged state, discarded x0 write and N/A flag entry correct. | Pending |
| Independent application | Fresh trace and controlled variation correct without the key; explain the branch reasoning and correct any mistakes. | Pending |
| Evidence integrity | One independently authored notebook entry, prediction preserved, discrepancy/correction and fresh retest recorded if needed; observations honest. | Pending |

If any score is below 2, revisit the matching section and solve a new problem with different operands or addresses rather than memorizing the answer. For trace errors, locate the first state difference before correcting later rows. For flag errors, first verify the bit width and retained result, then determine whether the selected ISA actually saves flags. For PC/IR confusion, redraw the address and instruction data paths independently.

- [ ] I can distinguish a register, PC, optional IR and saved condition flags.
- [ ] I independently traced the required sequence and its variation, keeping all unmodified state intact.
- [ ] I can explain the difference between carry, sign, zero and signed overflow.
- [ ] I know why the RV32I integer condition flags column must be N/A.
- [ ] I completed the independent assessment, corrected any mistakes and reproduced a fresh example without prompts.
- [ ] I recorded honest evidence in the learning notebook and respected the safe-lab boundary.

Advance only when every required competency is at 2 and applicable safety and evidence-integrity vetoes are clear. A high average cannot compensate for a missing core skill. Optional simulation is not a prerequisite to this theory gate; the module's actual simulator evidence is required at its later lab/project gates. No learner completion is pre-certified by this document.

## 18. Summary and next lesson

Registers retain fixed-width state; the PC identifies the instruction location in the functional trace; a teaching IR may latch the encoding, but need not be part of the ISA. An arithmetic candidate is not automatically a stored register value or a saved flag. Carry describes unsigned range, while signed overflow describes signed range. RV32I uses direct register comparisons rather than a general integer condition-code register. The architectural trace is the record of specified state transitions, not a picture of every internal wire or physical storage element.

**Next lesson:** [04-instruction-set-architecture-versus-microarchitecture.md](04-instruction-set-architecture-versus-microarchitecture.md). It develops the distinction between the ISA contract and the internal design that implements it, and introduces the ABI/platform boundary. Complete the mastery gate before progressing.
