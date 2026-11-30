# 08 — Fetch, Decode, Execute and Writeback

**Instructional version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Depth:** Master the functional execution model and state tracing; introductory understanding of timing and retirement.

## 1. Introduction: how an instruction becomes a computation

When you open an application, calculate a number, or process a dataset, the processor does not directly understand the intentions expressed in a user interface or a programming language. It executes machine instructions. Each instruction specifies an operation and, where applicable, the operands and destination involved in that operation.

Consider an instruction that reads a number from memory into a register. The processor must find the instruction, recognize it as a load, retrieve its base-address operand, calculate the data address, read the data, and arrange for that value to become the destination register's new contents. It must also determine the next instruction address. These responsibilities cooperate to transform the old program state into a new state.

This lesson connects the components studied in lessons 01–07 into one coherent execution model. You will follow individual instructions through a conceptual CPU datapath, determine which operations actually affect state, and verify the result using before-and-after tables. The goal is understanding rather than memorizing a diagram or writing assembly programs.

### 1.1 Why engineers need this knowledge

An apparently simple operation in software may require several machine instructions. A memory operation can involve address computation and a data transfer; a conditional decision can redirect instruction execution. Understanding these distinctions is a prerequisite for reasoning about program behavior, debugging, memory access patterns and later performance analysis.

### 1.2 Learning objectives

By the end of this lesson, independently:

- Explain the five functional responsibilities: fetch, decode, execute, memory access and register writeback.
- Identify the current PC, instruction word, operands, selected ALU operation, effective address, memory access, write enable, writeback value and next PC where applicable.
- Trace the required RV32I load, store, arithmetic and both conditional branch outcomes, preserving unchanged state.
- Explain why an electrical or simulated signal is not sufficient evidence of an architectural write.
- Distinguish functional stages, clock cycles, instruction completion and architectural retirement.
- Explain why a five-part execution diagram does not require every processor to use five cycles or five physical pipeline stages.
- Predict independently, document assumptions, compare against evidence when available, and correct discrepancies without rewriting the original prediction.

## 2. Prerequisites and readiness

Review the module [README](README.md) and [learning notebook](learning-notes.md). Use the established 0/1/2 mastery scale: 0 = cannot perform/explain, 1 = guided, 2 = independently correct with reasoning. Do not treat familiarity with a term as mastery.

| Prerequisite | Required recall | Revisit |
|---|---|---|
| Stored program | Instructions are encoded in memory; PC guides instruction fetch | [Lesson 01](01-stored-program-concept-and-von-neumann-harvard-architectures.md) |
| Datapath | ALU, register file, multiplexers, write enables, control unit | [Lesson 02](02-cpu-datapath-control-unit-and-alu.md) |
| State | PC, x0, integer registers and architecture-specific flags | [Lesson 03](03-registers-program-counter-instruction-register-and-status-flags.md) |
| Architectural contract | ISA semantics versus implementation details | [Lesson 04](04-instruction-set-architecture-versus-microarchitecture.md) |
| Encoding | Opcode, register fields and signed immediates | [Lesson 05](05-opcodes-operands-and-machine-code.md) |
| Operations | `lw`, `sw`, `sub`, `beq` and `addi` | [Lesson 06](06-load-store-arithmetic-logic-and-branch-instructions.md) |
| Addressing | Byte addressing, alignment, base + signed offset | [Lesson 07](07-memory-addressing-and-addressing-modes.md) |

### 2.1 Retrieval exercise

Attempt these before reading the answers:

1. What is the difference between an instruction's address and its encoded value?
2. If a register's write enable is off, does a new ALU result necessarily change that register?
3. If x5 contains `0x1000`, what is the effective address of `lw x7,4(x5)`?
4. How many bytes does a base RV32I instruction in this module occupy?
5. Does RV32I `beq` require a previously stored zero flag?
6. What does x0 contain after an attempted integer write to it?

Answers: (1) location versus bits stored at that location; (2) no; (3) `0x1004`; (4) four; (5) no, it compares register values directly; (6) zero. Revisit the relevant lesson if you cannot explain an answer independently. All six are relevant to this lesson's state traces.

## 3. Model, notation and boundaries

We use RV32I base integer ISA v2.1, with XLEN = 32 (integer register width) and compressed instructions excluded. Instructions in the fixtures occupy four bytes, so sequential next PC is `PC + 4`. Registers x0–x31 contain 32-bit patterns; x0 always reads zero. The examples assume successful execution, mapped synthetic data memory, naturally aligned four-byte words, and little-endian representation. There are no general RV32I integer condition-code flags; mark flags N/A. Exceptions, interrupts, memory-mapped I/O, privilege, virtual address translation, self-modifying code and concurrency are outside the required fixtures.

| Notation | Meaning |
|---|---|
| `PC` | Byte address of the current instruction in the functional trace |
| `P` | Example program entry address, not necessarily zero |
| `B` | Example data base address |
| `R[xn]` | Current 32-bit value in register xn |
| `M32[a]` | Four-byte word starting at byte address a |
| `I` | Encoded instruction word |
| `rd`, `rs1`, `rs2` | Destination, first source and second source register indices, where present |
| `imm`, `sext` | Encoded immediate and its sign extension |
| `EA` | Effective data address |
| `←` | State update, not a mathematical equality |
| `0x`, `0b` | Hexadecimal and binary prefixes |

Addresses in the paper examples are illustrative, not required Ripes addresses. Use the actual text/data locations in a simulator. Every numeric trace below is a **derived prediction**, not an observed processor run. The diagrams describe functional organization, not exact physical wires in every implementation.

## 4. Instruction execution as a state transition

Architectural state is the information defined by the ISA that is relevant to program execution. In our restricted examples it consists of the PC, integer register contents and the relevant data-memory contents. Real architectures specify additional state; real cores also have internal state that is not directly part of the program-visible contract.

A useful abstract model is:

```text
State before:  current PC, registers, data memory
                      |
               execute instruction
                      |
State after:   next PC, registers, data memory
```

We can write `S_before = (PC, R, M)` and `S_after = F(I, S_before)` for a successful instruction in this simplified setting. Here `F` means the instruction's specified transformation, not a particular circuit. `R` is the register file's contents; `M` is the relevant memory state. A successful ordinary instruction chooses a next PC even if it does not modify a general-purpose register. A store can change memory without a register write. A branch can change the instruction sequence without modifying data memory.

For example, if x6 holds 7 and x7 holds 3, `add x8,x6,x7` produces 10 in x8. The two source registers remain unchanged. Unless the destination is x0, the result is committed to the selected destination. The next PC advances by four in this example. The instruction does not write data memory.

When a source register is also the destination, use the value from before the instruction when calculating the result. For `addi x6,x6,1` with x6 initially 7, the result is 8, not an endlessly repeating addition. One successful instruction has one defined architectural effect.

## 5. The five functional responsibilities

The following diagram is the module's conceptual execution model. The responsibilities are not a universal sequence of physical clocked stages. Some are not applicable to particular instructions, and next-PC logic may operate in parallel with other paths.

```text
PC before -> Fetch -> Decode / read registers -> Execute / compare
                                                    |
                                      memory read/write if required
                                                    |
                                   writeback if required -> state after
                             next-PC choice -----------------> PC after
```

| Responsibility | Main question | Main components in the teaching model | Typical output |
|---|---|---|---|
| Fetch (IF) | Which encoded instruction is being executed? | PC, instruction-memory interface | Instruction word |
| Decode (ID) | What does it mean and which operands are needed? | Decoder, control unit, register file, immediate generator | Operand values, immediate, control selections |
| Execute (EX) | What must be computed or compared? | ALU, comparator, target adder | Arithmetic result, effective address or condition/target |
| Memory (MEM) | Is a data read or write required? | Data-memory interface, address and write-data paths | Loaded value or enabled store |
| Writeback (WB) | Should a value enter the destination register? | Writeback mux, destination selector, register write enable | Register update, if required |

The next-PC selector is a separate control responsibility, not the register writeback selector. A sequential instruction ordinarily selects PC+4; a taken conditional branch selects its target. We discuss the resulting PC alongside the five responsibilities.

### 5.1 Fetch: obtain the encoded instruction

The PC supplies the byte address of the instruction in the functional model. The instruction-memory interface returns the instruction bits. In the selected base RV32I configuration these bits constitute a 32-bit instruction word. Fetch is a memory read for **instructions**; it is not the same as a load instruction reading **data**.

```text
Current PC ----> instruction-memory address
                       |
                       v
                 instruction word ----> decoder

Current PC ----> adder (+4) ----> sequential next-PC candidate
```

If PC = `0x20` and instruction memory contains `0x0042A383` at that address, fetch obtains that word, not the number stored at data address `0x1004`. The candidate sequential PC is `0x24`. A branch may cause the candidate to be replaced by a target.

In a simple single-cycle datapath the fetched instruction can be available as a combinational output. An implementation does not need an architectural instruction register (IR). In a multicycle or pipelined design, internal registers can retain instruction bits or decoded information between stages. A GUI may show both the current instruction and the next address; inspect which is which before recording an observation.

### 5.2 Decode: interpret bits and retrieve operands

Decode determines the instruction class and operation using its opcode and additional fields. An immediate generator selects and reconstructs constant fields and sign-extends them when required. Register indices select the corresponding values from the register file.

For `lw x7,4(x5)`, the decoder identifies a word load, rd=x7, rs1=x5 and the signed immediate 4. x5 is a register name/index; its contents are the base address. The control logic selects addition for address generation, enables the logical data read, selects loaded data for writeback and enables the register destination. These controls have different purposes.

```text
                      instruction bits
                +-----------+-------------+
                v           v             v
           opcode/funct   indices       immediate bits
                |           |             |
           control       register      immediate
           selections    reads         generator
                |           |             |
                +--------> datapath <-----+
```

In the simple two-read-port register file, some instructions do not require both operands. A port may nevertheless produce an electrical value. It is only relevant if the decoded instruction selects and uses that value. Decode itself does not mean that a destination has been written.

### 5.3 Execute: compute, address or compare

The ALU (Arithmetic Logic Unit) performs arithmetic and logical operations. For a register subtraction it subtracts source values. For a load or store it adds a base register and a sign-extended offset to form an effective address. A branch needs a comparison and a target calculation. A comparator may be separate from the ALU in a teaching design.

The same arithmetic mechanism can serve different purposes:

| Instruction | Inputs | Execute responsibility | Output interpretation |
|---|---|---|---|
| `add x8,x6,x7` | x6, x7 | Addition | Register-result candidate |
| `sub x8,x7,x6` | x7, x6 | Subtraction | Register-result candidate |
| `lw x7,4(x5)` | x5, immediate 4 | Address addition | Data-read address |
| `sw x7,8(x5)` | x5, immediate 8 | Address addition | Data-write address |
| `beq x7,x0,target` | x7, x0; PC and branch offset | Equality and target addition | Branch decision and target candidate |

For integer results, keep the low 32 bits. For example, `3 - 7 = -4` is represented by `0xFFFFFFFC` in RV32I. For address generation, the sum is also computed at the architecture's address width; our required examples avoid wraparound and unmapped addresses. A comparison produces a decision for control. In RV32I that decision is not written into a general status-flag register.

### 5.4 Memory access: read or write data when required

A load requests data at the effective address and passes the returned value to the writeback path. A store requests a write at the effective address using the source register's value. The data written by a store is not the ALU's address result.

```text
                     Effective address (EA)
                              |
                              v
Source register value ---> Data-memory interface ---> Read data
            (for store)       ^                         (for load)
                              |
                      decoded access controls
```

With x5=`0x1000` and x7=3, `sw x7,8(x5)` stores 3 at `0x1008`, not `0x1008` at address 3. Four bytes of data are affected by this word store in our little-endian model. Other word locations remain unchanged. `lw` reads four bytes; it does not overwrite those bytes. Arithmetic and conditional branches have no architectural data-memory read or write in this subset, though instruction fetch still occurs.

Some teaching circuits continuously expose data on a memory read port. Do not infer an architectural load from an address or highlighted wire. In our control tables `MemRead` represents the logical data-read operation; a separate signal with that exact name need not exist.

### 5.5 Writeback: select and commit a register result

The writeback mux chooses which value should enter the destination register, for example an ALU result or loaded data. The destination index and register write enable determine whether that value is stored. In a clocked single-cycle model, the valid update takes effect at the designated state-update edge.

```text
ALU result ------+
                 +--> writeback mux --> register write-data port
Memory read -----+                              |
                                      rd and RegWrite
                                                |
                                                v
                                       destination register
```

`add`, `sub`, `addi` and `lw` can write a destination register. `sw` and `beq` do not have an integer register destination. A write directed at x0 is discarded; x0 stays zero. A mux may still display a value for an instruction that does not write a register. That displayed value is not a committed result. In particular, a store updates memory through its memory-write mechanism, not through register writeback.

### 5.6 Next-PC selection: choose subsequent instruction

Let `PC_before` denote the current instruction's byte address and `d` the reconstructed signed branch displacement in bytes. For our instructions:

```text
sequential candidate = PC_before + 4
branch candidate     = PC_before + d

branch taken? ---- yes ----> branch candidate
      |
      no ------------------> sequential candidate
                             |
                             v
                           PC_after
```

For `beq`, the condition is true if the two register bit patterns are equal; for `bne` it is true if they differ. A branch target is relative to the current instruction's PC, not the sequential candidate. A non-taken branch is still an executed instruction. A taken branch does not automatically execute the sequential instruction first: RV32I has no architectural delay slot. The target must be suitably aligned when taken; this module uses only four-byte-aligned targets. PC update is not a write to rd.

## 6. Putting the datapath and control together

This conceptual control table extends the model introduced in lesson 02. A 1 means the indicated logical action is enabled; 0 means it is not. N/A means no architectural register result is required. The exact signals and their names are implementation-specific.

| Instruction | Execute operation | MemRead | MemWrite | RegWrite | Register writeback source | Next PC |
|---|---|---:|---:|---:|---|---|
| `lw` | Base + signed offset | 1 | 0 | 1 | Memory | PC+4 |
| `sw` | Base + signed offset | 0 | 1 | 0 | N/A | PC+4 |
| `add` | Register addition | 0 | 0 | 1 | ALU | PC+4 |
| `sub` | Register subtraction | 0 | 0 | 1 | ALU | PC+4 |
| `addi` | Register + signed immediate | 0 | 0 | 1 | ALU | PC+4 |
| `beq` | Equal comparison; PC + displacement | 0 | 0 | 0 | N/A | Target if equal; otherwise PC+4 |
| `bne` | Unequal comparison; PC + displacement | 0 | 0 | 0 | N/A | Target if unequal; otherwise PC+4 |

`RegWrite=1` is subject to x0's special behavior. Memory access is assumed successful and aligned. The memory write and register write controls are deliberately independent. Real processors may have additional controls for faults, access widths, queues, cancellation and ordering; those mechanisms are deferred.

## 7. Worked example 1 — required load trace

### 7.1 Initial state

| State item | Before |
|---|---|
| PC | `0x20` |
| Instruction at PC | `0x0042A383` |
| x5 | `0x00001000` |
| x7 | 0 (chosen initial value) |
| M32[0x1004] | 3 |
| x0 | 0 |
| Integer condition flags | N/A |

The instruction is `lw x7,4(x5)`. The following field breakdown connects lesson 05 to this lesson. Each bracket is an inclusive bit range.

| Field | Bits | Binary | Meaning |
|---|---|---|---|
| imm | [31:20] | `000000000100` | Signed 4 |
| rs1 | [19:15] | `00101` | x5 |
| funct3 | [14:12] | `010` | Word load for this opcode |
| rd | [11:7] | `00111` | x7 |
| opcode | [6:0] | `0000011` | Load class |

The instruction is an I-type encoding. To reconstruct its numerical word, place each field at its bit position:

```text
I = 4 × 2^20 + 5 × 2^15 + 2 × 2^12 + 7 × 2^7 + 3
  = 0x00400000 + 0x00028000 + 0x00002000 + 0x00000380 + 0x3
  = 0x0042A383
```

The little-endian instruction bytes are `83 A3 42 00` in increasing address order. This is the instruction representation, not the loaded data representation.

### 7.2 Follow each responsibility

| Responsibility | Reasoning | Predicted outcome |
|---|---|---|
| Fetch | Read instruction at PC `0x20` | `I=0x0042A383` |
| Decode | Extract rd, rs1, immediate and operation | `lw`, x7, x5, +4; x5=`0x1000` |
| Execute | Sign-extend 4, add to base | `EA=0x1004` |
| Memory | Read one word at EA | 3 (`03 00 00 00` in increasing data-byte addresses) |
| Writeback | Select memory value and enable x7 | `R[x7] ← 3` |
| Next PC | Sequential instruction | `0x20+4=0x24` |

The address calculation is `0x1000 + 0x4 = 0x1004`. The last two address bits are zero, so the word is naturally aligned. The data value 3 is different from both the address and instruction bits.

### 7.3 State after successful completion

| State item | Before | After | Reason |
|---|---|---|---|
| PC | `0x20` | `0x24` | Sequential instruction |
| x5 | `0x1000` | `0x1000` | Source, not destination |
| x7 | 0 | 3 | Loaded word written to destination |
| x0 | 0 | 0 | Constant zero |
| M32[0x1004] | 3 | 3 | Load does not write memory |
| All other integer registers | Prior contents | Unchanged | No other destination |
| Other data memory | Prior contents | Unchanged | No store |
| Flags | N/A | N/A | No RV32I integer condition flags |

The load has one integer destination and a next-PC update. All results above are predictions. They do not establish a measured memory-access latency or real hardware timing.

## 8. Worked example 2 — required conditional branch trace

At PC `0x24`, the instruction is `beq x7,x0,target` with `target=0x30`. The offset is a signed byte displacement from the current PC:

```text
d = target - PC_before
  = 0x30 - 0x24
  = 0x0C = 12 bytes

PC_sequential = 0x24 + 4  = 0x28
PC_target     = 0x24 + 12 = 0x30
```

The B-type word for this displacement and register pair is `0x00038663`; the immediate's bits [4:1] are `0110`, its other encoded displacement bits are zero, and the implicit bit 0 is zero. All addresses in this example are aligned.

### 8.1 Variant A — branch not taken

Starting with x7=3 (the result from the previous load):

| Responsibility | Predicted behavior |
|---|---|
| Fetch | Obtain the branch instruction at `0x24` |
| Decode | Select x7 and x0, reconstruct displacement +12, select equality |
| Execute | `3 == 0` is false; target candidate `0x30` |
| Memory | No data read or write |
| Writeback | No destination register; disabled |
| Next PC | Select sequential `0x28` |

### 8.2 Variant B — branch taken

Independently initialize x7=0 at the same branch PC. Do not silently replace the result of the preceding load; this is a separate initial-state experiment.

| Responsibility | Predicted behavior |
|---|---|
| Fetch | Obtain the same branch instruction at `0x24` |
| Decode | Same operation, sources and displacement |
| Execute | `0 == 0` is true; target candidate `0x30` |
| Memory | No data read or write |
| Writeback | No destination register; disabled |
| Next PC | Select target `0x30` |

### 8.3 Compare the two state transitions

| State item | A before | A after | B before | B after |
|---|---|---|---|---|
| PC | `0x24` | `0x28` | `0x24` | `0x30` |
| x7 | 3 | 3 | 0 | 0 |
| x0 | 0 | 0 | 0 | 0 |
| Other registers | Prior state | Unchanged | Prior state | Unchanged |
| Data memory | Prior state | Unchanged | Prior state | Unchanged |
| Flags | N/A | N/A | N/A | N/A |

Both variants execute the branch. Neither writes an integer register. Only the selected next instruction address differs. The branch condition is evaluated from the source operands, not from a stored zero flag.

## 9. Worked examples 3 and 4 — store and arithmetic

These are independent paper scenarios, not a continuation of the branch path in section 8.

### 9.1 Store: `sw x7,8(x5)`

Initial state: PC=`0x40`, x5=`0x1000`, x7=3, M32[0x1008]=0. All relevant memory is mapped and word-aligned. The instruction is an S-type store, with rs2=x7, rs1=x5 and offset 8. Its machine word is `0x0072A423`.

| Responsibility | Prediction |
|---|---|
| Fetch | Read `0x0072A423` at `0x40` |
| Decode | Store word; x5 supplies base, x7 supplies data, offset 8 |
| Execute | `EA=0x1000+8=0x1008` |
| Memory | Write 3 at `0x1008` (`03 00 00 00`) |
| Writeback | N/A; no rd, RegWrite=0 |
| Next PC | `0x44` |

After the instruction, x5=`0x1000`, x7=3, M32[0x1008]=3, and PC=`0x44`. All other integer registers and data-memory bytes outside the written word remain unchanged. The ALU result is an address, not a register destination. Although register writeback is disabled, the store changes architectural memory state.

### 9.2 Arithmetic: `sub x8,x7,x6`

Initial state: PC=`0x50`, x7=3, x6=7, x8=0. The R-type instruction word is `0x40638433`.

| Responsibility | Prediction |
|---|---|
| Fetch | Read `0x40638433` at `0x50` |
| Decode | Subtract x6 from x7, destination x8 |
| Execute | `3 − 7 = −4`; low 32 bits = `0xFFFFFFFC` |
| Memory | N/A; no architectural data-memory operation |
| Writeback | Select ALU result and write x8 |
| Next PC | `0x54` |

To calculate the 32-bit bit pattern, add 2^32 to −4: `4,294,967,296 − 4 = 4,294,967,292 = 0xFFFFFFFC`. The same bits mean −4 when interpreted as signed two's complement, or 4,294,967,292 when interpreted as unsigned. x7 and x6 are unchanged, data memory is unchanged, x8 receives the computed value and PC advances by four. There is no arithmetic condition-flag update.

## 10. Stages, cycles and retirement are different

A **functional responsibility** describes work to be done. A **clock cycle** is one period of a clock signal used to coordinate sequential hardware. A **pipeline stage** is an implementation grouping of operations, often separated by clocked storage. These are related but not interchangeable.

### 10.1 Single-cycle teaching model

In an ideal single-cycle design, the relevant combinational paths settle between successive state-update edges. The clock period must accommodate the slowest supported path, including applicable state-element timing constraints. A load may traverse more combinational components than arithmetic, even though both complete in one cycle in this model.

```text
edge n                  combinational work                   edge n+1
  |---- fetch / decode / execute / optional data access ----|
  |           next-PC and writeback selections              |
old state                                           updated state
```

This diagram is conceptual, not a physical timing measurement. It does not mean that every circuit waits for each preceding named operation to finish entirely: parallel candidate calculations are possible. The register write, store and PC update mechanisms depend on the teaching design's timing and controls. Do not infer that a real memory system always completes a load in one cycle.

### 10.2 Multicycle and pipelined implementations — introductory view

A multicycle design may split work across several cycles, using internal storage to preserve intermediate values. A pipelined design may overlap instructions, allowing different instructions to occupy different stages in the same cycle. The ISA does not prescribe a particular number of physical stages.

An idealized five-stage pipeline with independent instructions, no stalls and no other overhead may have the following occupancy (F=fetch, D=decode, E=execute, M=memory-stage slot, W=writeback-stage slot):

| Instruction | Cycle 1 | Cycle 2 | Cycle 3 | Cycle 4 | Cycle 5 | Cycle 6 | Cycle 7 |
|---|---|---|---|---|---|---|---|
| I1 | F | D | E | M | W | — | — |
| I2 | — | F | D | E | M | W | — |
| I3 | — | — | F | D | E | M | W |

A slot does not imply a data-memory operation or register write. The first instruction completes in cycle 5 in this particular model; three instructions complete in seven cycles under these assumptions. Contrast three instructions in three cycles on an ideal single-cycle model, whose cycles may be much longer. Cycle counts alone therefore cannot establish which is faster. Detailed timing, CPI, hazards and overlap are covered by lessons 10–13.

### 10.3 Architectural completion and retirement

Retirement is the point at which an implementation accounts for an instruction as completed architecturally. The conceptual trace records instruction effects in architectural order for the defined successful sequential examples. A register writeback event is not synonymous with retirement: stores and branches also complete. Some processors have a separately named retirement/commit mechanism; others do not. Actual internal execution, buffering, speculation and external visibility of stores can be more complex. Do not infer global memory visibility from the simplified state table. Those topics are outside this lesson.

## 11. Guided practical activity — trace before observing

No installation, privileged access, hardware probing, paid compute or assembly-program authoring is required for the mandatory paper activity. Use only authorized synthetic data. Read supplied instructions rather than writing a program from scratch.

### 11.1 Paper worksheet procedure

1. Write the model and initial state at the top of the worksheet, including the current PC and relevant data words.
2. Copy the instruction word or supplied mnemonic exactly; identify the current instruction's address separately.
3. Extract the operation, register indices and immediate or branch target. Write the source values from the before-state.
4. Compute the ALU result, effective address, or comparison and target as applicable. Show arithmetic and units (bytes for displacements).
5. Decide which memory access is logically required, and specify its address, width and data if any.
6. Decide whether a register is actually written. Record rd, selected result and x0 behavior where applicable.
7. Compute the next PC, select the correct candidate, and write a complete after-state including unchanged items.
8. Compare to the ISA rules or answer key. Keep the original prediction and record the first discrepancy, correction and fresh retest separately.

Use this blank table for every new instruction:

| Pre-PC | Instruction | Sources / immediate | Execute result | Data-memory effect | Destination update | Post-PC |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Record the unchanged registers/data words and flags (N/A) underneath. Do not use a zero to mean N/A: zero is a possible real data value.

### 11.2 Optional Ripes observation — safe supplied fixture

The formal guided lab comes later; this optional activity reinforces the five responsibilities without replacing the required lab. Use the approved Ripes version/environment described in the module README. Select RISC-V 32-bit single-cycle processor, disable optional extensions (including M and C if offered), and use the assembly editor and processor/memory views. Interface names can vary by version. If the model or feature is unavailable, use the paper activity and record observation as unavailable, not fabricated.

Paste this supplied fixture as-is into the simulator editor, not a host shell. No system calls or privileged instructions are used. The first register x5 is initialized through the simulator, not by assembly address-construction instructions.

```asm
.data
input_words:
    .word 7, 3, 0
.text
    lw x6,0(x5)
    lw x7,4(x5)
    add x8,x6,x7
    sw x8,8(x5)
    beq x7,x0,target
    sub x9,x7,x6
target:
    lw x10,8(x5)
stop:
    addi x0,x0,0
```

Find the actual address of `input_words` using the data/symbol or memory view; call it B. Do not assume that B is `0x1000`. Set the register initialization for x5=B and x6–x10=0 (if needed) in the processor configuration, then reset. Confirm the initial three words and the first instruction address P. Verify that the listing contains the expected eight four-byte instructions with offsets P+0 through P+28. If not, stop and investigate the configuration. The instruction at `stop` is a marker, not a halt instruction; do not execute it for this exercise.

Predict the following path before clicking the clock step control: P, P+4, P+8, P+12, P+16, P+20, P+24; stop when PC=P+28. x6=7, x7=3, x8=10, x9=`0xFFFFFFFC`, x10=10, M32[B+8]=10. Input words and x5 remain unchanged; x0=0. Flags are N/A. There are seven executed instructions in the non-taken variant, excluding the marker.

For a second independent run, change only the second `.word` value from 3 to 0, reassemble, reset and confirm all initial register/data values. Now x6=7, x7=0, x8=7, the branch at P+16 is taken to P+24, x9 stays initially zero, x10=7 and M32[B+8]=7. Stop at P+28; there are six executed instructions. If P or B changed, use the new actual locations and reinitialize x5 accordingly.

For each run, step once per clock in the selected single-cycle model. Before each step, record the current PC and prediction. Afterward, inspect PC, register file and the relevant memory word. Examine control/path highlights if available, but confirm the actual state update as evidence. Do not use unlimited Run; use bounded steps until the marker or earlier if an unexpected result occurs. Reset before replay. Record simulator version, processor model, extensions, source fixture, actual P/B, before-state and observed after-state. Record actual observations only after performing a run. No real hardware timing is inferred from these steps.

| Evidence field | Learner record |
|---|---|
| Run ID and date | ___ |
| Ripes version, model, extensions | ___ |
| Actual P, B and initial state | ___ |
| Predicted trace (D) | ___ |
| Observed trace (O) or unavailable (U + reason) | ___ |
| First divergence and evidence location | ___ |
| Correction and independent retest | ___ |

## 12. Independent practice and knowledge assessment

Complete without reading section 13. Use the provided instruction descriptions if needed, but do not copy the worked traces. Record the first attempt in `learning-notes.md`.

### A. Functional understanding

A1. Explain the distinction between instruction fetch and the memory access of a load instruction.  
A2. Why does a store still have an execute responsibility when it does not produce an integer register result?  
A3. Draw separate paths for ALU and memory writeback, and for sequential/target PC selection. Identify the write enable.  
A4. A memory address appears in the ALU output for `sw`. Can you conclude that this address entered the register file? Why?  
A5. Why is it incorrect to assume that each of the five functional responsibilities takes one cycle?  
A6. Explain why a branch with no register write still retires when successfully completed.

### B. Required trace practice

For B1–B5, use the specified independent initial states, assume a successful aligned instruction, and list all five responsibilities plus next-PC selection. Show unchanged source registers, unchanged data memory (or the intended store), x0 and flags N/A.

| Exercise | Instruction and initial state |
|---|---|
| B1 | `lw x6,0(x5)` at P=`0x80`; x5=`0x2000`, x6=0, M32[0x2000]=11 (learning-notes prompt) |
| B2 | `sw x7,8(x5)` at PC=`0x60`; x5=`0x2000`, x7=12, M32[0x2008]=99 |
| B3 | `sub x8,x7,x6` at PC=`0x70`; x7=5, x6=9, x8=0 |
| B4 | `beq x7,x0,target` at PC=`0x90`; target=`0x9C`, x7=2 |
| B5 | Same branch as B4, separate run with x7=0 |

### C. Transfer and edge cases

C1. `lw x0,0(x5)` with x5=`0x2000` and M32[0x2000]=11, PC=`0x80`. Is the load a no-op? State the memory read, x0 and next PC under the successful mapped-access assumption.  
C2. `addi x6,x6,-1` at PC=`0xA0` with x6=0. Give the register result in hex and signed decimal.  
C3. `bne x6,x7,target` at PC=`0xB0`, target=`0xA8`, x6=7, x7=3. Compute displacement and next PC.  
C4. A simulator highlights the current decoded rd and a register value. What additional evidence is needed before reporting a register write?  
C5. In the ideal three-instruction pipeline diagram in section 10, how many cycles until all three complete? Why is that not sufficient to compare its execution time with a single-cycle implementation?

## 13. Answer key and reasoning

Read only after independently attempting the questions. An answer that is copied does not count as mastery evidence.

### A. Functional understanding

A1. Fetch reads the encoded instruction from the current PC; a load reads a data word at an effective address determined by its operands. These accesses have different roles even when they use a shared memory system.

A2. A store must calculate the destination data address. It also transfers the source register value to the memory-write path, with no integer register destination.

A3. The ALU/memory mux selects the candidate register value, gated by rd and RegWrite. The next-PC mux selects PC+4 or the branch target based on control. PC selection is distinct from integer register writeback.

A4. No. The store uses the ALU address to select a data-memory location, and register write enable is off. Check the memory-write enable and before/after state.

A5. The labels describe logical responsibilities. Single-cycle hardware can combine them; multicycle hardware can split them; pipelines can overlap them across instructions. Implementation determines timing.

A6. Successful branch completion includes the architecturally defined PC change; not every instruction has a destination register. Retirement is not equivalent to register writeback.

### B. State trace answer key

| Exercise | Fetch and decode | Execute | Memory | Writeback | Next PC |
|---|---|---|---|---|---|
| B1 | At `0x80`, load word, x5 base, x6 rd, +0 | `EA=0x2000` | Read 11 | x6=11 | `0x84` |
| B2 | At `0x60`, store word, x5 base, x7 data, +8 | `EA=0x2008` | Write 12, replacing 99 | None | `0x64` |
| B3 | At `0x70`, sub x7 − x6 to x8 | `5−9=−4=0xFFFFFFFC` | None | x8=`0xFFFFFFFC` | `0x74` |
| B4 | At `0x90`, beq x7/x0, +12 | Compare 2 to 0: false; target `0x9C` | None | None | `0x94` |
| B5 | At `0x90`, beq x7/x0, +12 | Compare 0 to 0: true; target `0x9C` | None | None | `0x9C` |

For B1, x5 and the data word remain unchanged. For B2, both source registers remain unchanged; only the four bytes of the store target are written. For B3, x6/x7 and all data memory are unchanged. B4/B5 preserve all general-purpose register and data-memory values. For all scenarios, x0=0 and flags=N/A; all unmentioned state is unchanged within the defined model.

### C. Transfer answers

C1. A load to x0 still performs the specified load; its result is discarded. Successful access at `0x2000` reads 11, x0 stays zero, data memory stays unchanged, and PC becomes `0x84`. In real execution, loads to x0 must still raise applicable exceptions and cause applicable side effects; this fixture has neither.

C2. The result is low 32 bits of 0−1, namely `0xFFFFFFFF`, interpreted as −1 signed (4,294,967,295 unsigned). PC becomes `0xA4`.

C3. Displacement = `0xA8 − 0xB0 = −8` bytes. 7 differs from 3, so the branch is taken; next PC=`0xA8`. No integer register/data-memory write.

C4. Verify decoded write enable, destination, selected value, x0 handling, and the state-update event or committed before/after state. Even if old and new values are equal, an enabled write may have occurred; unchanged bits alone do not prove absence of a write.

C5. Seven cycles in the specified ideal pipeline. To compare execution time, you also need each implementation's clock period and applicable stalls/overhead for that workload.

## 14. Troubleshooting and common misconceptions

| Symptom / mistaken claim | Likely cause | Verification or correction |
|---|---|---|
| Loaded value equals the instruction word | Confused instruction fetch with data access | Record current PC, encoded word, EA and data separately |
| Store writes an address into a source register | Confused ALU result with store data or writeback | Identify base, store source, memory-write enable and RegWrite=0 |
| Branch target is four bytes too far | Used PC+4 as displacement base | Recompute from current branch PC |
| Branch not taken treated as unexecuted | Confused control decision with instruction count | Include the completed branch in the trace |
| A branch updates a general zero flag | Imported another ISA's flag mechanism | Mark RV32I flags N/A; compare operands directly |
| `sub` gives a negative number but simulator displays a large positive number | Different interpretations of the same 32-bit bits | Convert to hex and signed two's complement |
| A highlighted mux output reported as written register | Confused a candidate signal with a committed effect | Inspect enable, destination and actual state transition |
| Correct arithmetic but wrong loaded value | Incorrect initial data, base address, offset or byte order | Inspect B, address alignment and four bytes before stepping |
| Wrong first instruction after reset | Confused simulator text address or configuration | Record actual entry PC and listing; reset and recheck |
| All instructions assumed to take five cycles | Confused functional model with implementation | Explain single-cycle versus multicycle versus pipeline |
| Predicted values copied into observation column | Evidence integrity failure | Preserve prediction; mark actual observations unavailable until a run |

When debugging a trace, compare each step in chronological order. Stop at the first mismatch rather than adjusting later predictions to match an unexplained result. Recheck the instruction word, register values, immediate, address, access controls and next-PC selection in that order. If a simulator cannot be configured safely, use paper reasoning and record the limitation.

## 15. Engineering applications, trade-offs and downstream connections

The functional model gives a bridge between instruction semantics and real software behavior, but not a complete performance model. It explains why arithmetic, memory access and control decisions use different resources. It also explains why high-level statements do not have a fixed one-to-one mapping to instructions.

| Engineering discipline | Relevance of this lesson | Deferred depth |
|---|---|---|
| Software engineering | Reason about compiled instructions, register results and program flow | Compilers, runtimes, debugging tools |
| Data engineering | Understand reads/writes and address calculation in data-buffer processing | Memory hierarchy and storage performance |
| Backend and distributed systems | Understand computation versus data access locally before reasoning about remote services | System calls, concurrency and network latency |
| DevOps and SRE | Interpret architecture-related execution failures and avoid unsupported performance conclusions | Operational profiling and monitoring |
| Machine learning and deep learning | Recognize that host-side preprocessing, numerical operations and branches execute on processor resources | Vectorization, numerical kernels and GPU architecture |
| MLOps and AI infrastructure | Separate software behavior from hardware-specific performance and compatibility claims | Workload benchmarks, accelerator scheduling and cost measurement |

A simple single-cycle organization is pedagogically useful because one state transition can be studied without tracking several instructions in flight. Its ideal clock period is constrained by the slowest supported path. Multicycle designs and pipelines can allocate hardware/time differently, but add control complexity and internal state. A real processor's execution time depends on implementation, instruction mix, memory behavior and many other conditions. Do not use the five-stage diagram as a universal design blueprint or benchmark.

The detailed cache hierarchy belongs to module 05, operating-system process execution to module 08 of the enclosing stage, compiler/runtime foundations to their dedicated later modules, and performance measurement to module 17. Within the current module, lesson 09 focuses on reading assembly; lessons 10–14 deepen timing and parallel execution concepts. This lesson deliberately does not implement a processor, an operating system, or advanced microarchitectural mechanisms.

## 16. Mastery gate and learning record

Use the 0/1/2 scale separately for each competency. Score 2 only when you can reproduce the reasoning without prompts, using fresh initial values where appropriate. A mean score cannot compensate for a missing core competency or an evidence-integrity violation.

| Core competency | Independent evidence for score 2 | Score |
|---|---|---|
| Functional responsibilities | Explain all five plus next-PC control and draw distinct data/control paths | ___ |
| Load | Complete B1, including address, returned data, writeback and unchanged memory | ___ |
| Store | Complete B2, including store value, EA, word write and no register destination | ___ |
| Arithmetic | Complete B3 with correct 32-bit representation and unchanged data memory | ___ |
| Both branch outcomes | Complete B4 and B5, using current PC for target and preserving other state | ___ |
| Stages versus cycles | Explain why five functional responsibilities do not prescribe five clock cycles | ___ |
| Evidence and boundaries | Distinguish derived predictions, observed results, N/A and unavailable evidence | ___ |

Before advancing:

- [ ] All core competencies above are independently at 2.
- [ ] The diagram and full before/after tables for load, store, arithmetic and both branch outcomes are correct.
- [ ] I can explain the distinction between a computed value, an enabled update and instruction completion.
- [ ] I can identify the exact instruction address before and after each trace.
- [ ] I independently completed at least one fresh trace and corrected any error using a new test case.
- [ ] I recorded one own-words note, annotated diagram, calculation, limitation, engineering link, independent exercise and correction/evidence record in [learning-notes.md](learning-notes.md).
- [ ] No unsafe activity, fabricated observation or unsupported performance claim was used.

If an item scores 0 or 1, revisit the appropriate lesson: 02 for datapath/control, 03 for register state, 05 for encodings, 06 for instruction semantics, 07 for addressing, or sections 5–10 here for integrated execution. Repeat a fresh exercise before marking it mastered. Optional Ripes activity does not replace the mandatory guided and independent lab later in the module; an unperformed simulation remains unobserved.

## 17. Summary and handoff

Fetch obtains the instruction bits. Decode identifies what the instruction means and retrieves the required operands. Execute computes the result, effective address or condition. Memory access reads or writes data only if required by the instruction. Writeback writes a selected integer result only when enabled and permitted. Next-PC control selects subsequent execution. Together these responsibilities explain how a supported instruction transforms architectural state in our simplified model.

The next lesson, [09-assembly-language-reading-without-writing-programs.md](09-assembly-language-reading-without-writing-programs.md), uses these reasoning skills to read and annotate supplied assembly listings. Advance only after completing the mastery gate, and preserve the original trace and evidence in the learning notebook.
