# Guided Lab — Trace a Tiny Instruction Sequence in a Simulator

**File:** `Labs/01-trace-a-tiny-instruction-sequence-in-a-simulator-guided-lab.md`  
**Version:** 1.0  
**Discipline:** Computer Fundamentals  
**Stage:** Computer & Digital Foundation  
**Category:** Computer Hardware and Processor Architecture  
**Module:** 04 — CPU Organization and Instruction Execution  
**Phase:** E — Guided laboratory learning

## 1. Purpose and learning contract

This laboratory turns the processor diagrams and instruction semantics from lessons 01–10 into a reproducible experiment. You will read a supplied assembly listing, calculate what each instruction must do, then use an authorized educational simulator to test your prediction. You will repeat the same experiment with a controlled change to the data. The goal is understanding and evidence, not writing assembly programs or achieving a particular execution speed.

The central question is: **Can I predict and explain every architectural state transition, including a store that writes memory rather than a register, a conditional branch that skips an instruction, and a load that reads the stored value?**

At completion you should be able to independently explain the role of the PC, instruction decoder, register file, ALU, data-memory interface, writeback selector and next-PC logic. You should be able to decode four supplied words, calculate aligned effective addresses, predict both branch outcomes and check all relevant register and memory values. You must retain an honest record of actual observations, differences and retests. A correct paper solution is useful but is not a completed simulator lab.

### 1.1 Required preparation

| Resource | Skill to retrieve before the lab |
|---|---|
| [Lab README](README.md) | Authorized setup, seven-step workflow, safe stop and evidence rules |
| [Module README](../README.md) | Readiness and progression gates |
| [02 — Datapath, control and ALU](../02-cpu-datapath-control-unit-and-alu.md) | Operand selection, enables and writeback |
| [03 — Registers and PC](../03-registers-program-counter-instruction-register-and-status-flags.md) | x0, current PC, flags N/A |
| [05 — Instruction encoding](../05-opcodes-operands-and-machine-code.md) | I, R, S and B field charts |
| [06 — Instruction categories](../06-load-store-arithmetic-logic-and-branch-instructions.md) | Load, arithmetic, logic, store and branch |
| [07 — Addressing](../07-memory-addressing-and-addressing-modes.md) | Signed byte offsets, alignment and little-endian bytes |
| [08 — Instruction execution](../08-fetch-decode-execute-and-writeback.md) | Functional instruction steps and state transitions |
| [09 — Assembly reading](../09-assembly-language-reading-without-writing-programs.md) | Labels, directives, mnemonics and aliases |
| [10 — Performance](../10-clock-cycles-frequency-cpi-and-ipc.md) | Matching count intervals, CPI and IPC |
| [Learning notebook](../learning-notes.md) | Prediction, evidence, corrections and mastery |

Complete theory lessons 01–16 in the module study sequence; the immediate prerequisites for this fixture are lessons 01–09 at mastery depth, lesson 10 for count arithmetic, and the lab README's independent setup and safety gate. Have a compatible authorized Ripes installation (released v2.3.0 or later), a user-owned evidence workspace, and paper/notebook or spreadsheet for traces. A calculator is optional after the manual attempt. No external compiler, host debugger, GPU, physical circuit or cloud compute is required.

### 1.2 Readiness check (before opening the answer key)

Explain these without notes: What is the difference between an address and its stored word? What is the size of a base RV32I instruction? What happens when x0 is the destination? How does `beq` decide whether to branch? Why must a store's source register remain unchanged? Why is a prediction not an observation? How will you stop before the sentinel? If uncertain, revisit the relevant lesson and the lab README before executing.

## 2. Safety and model assumptions

| Parameter | Required contract |
|---|---|
| ISA | RV32I v2.1; optional extensions disabled |
| Processor | Ripes RV32 single-cycle visual processor, not RV64, not a multicycle or pipeline correctness baseline |
| Instruction size | 4 bytes, aligned; next sequential PC = PC + 4 |
| Register width | 32 bits; x0 always zero; arithmetic wraps modulo 2^32 |
| Data | Naturally aligned 32-bit words; little-endian configuration |
| Status flags | N/A for general RV32I integer condition flags |
| Execution | Manual clock steps only; stop before marker |
| Program address P | Actual first instruction address in the simulator |
| Data address B | Actual address of `values` in simulator-owned synthetic data memory |

P and B are not assumed to be fixed constants. `P+20` means 20 decimal **bytes** after the program entry; it is not instruction number 20. `M32[B+8]` means a 32-bit data word starting eight bytes after B. `R[x5]` denotes register contents. Use eight-digit hex for register bit patterns and absolute PC/address values; relative offsets and counts may be decimal when labelled. `—` means no relevant action; `U` means unknown with reason. No general integer NZCV or RFLAGS exists in RV32I; branch comparison uses source registers directly.

Use only supplied synthetic data and the authorized simulator. Never run a RISC-V executable natively on the host, access host physical memory or another process, use device/MMIO addresses, execute privileged instructions, change OS security settings, or bypass organizational controls. Do not use `Run` or auto-clock for this lab. The `stop` label identifies a sentinel, not an exit instruction. Stop with the marker still unexecuted. Unexpected assembly errors, unmapped/misaligned addresses, traps, unexplained state changes or exceeding the step bound require stopping and documenting the blocker. Do not invent a value or continue blindly. If a graphical simulator is unavailable, complete the paper trace and label both actual runs and practical mastery pending.

### 2.1 Evidence discipline

S = supplied fixture/specification. D = derived prediction. O = actual observation with date, context and evidence reference. U = unknown/unavailable with reason. Every worked trace and numerical table below is S or D, never O. Fill the observation fields yourself. Record a mismatch even if you later correct it. Do not paste the key into an observed-state column. Remove personal identifiers from screenshots without obscuring numerical values; document any redaction. Keep original curriculum files unchanged and save working copies separately.

## 3. Step A — Read fixture G and predict before execution

Copy the following listing exactly into a working note. It is a supplied reading exercise, not a request to author a program.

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

### 3.1 Read the listing

`.data` identifies the initialized data section; `values` labels its first object; `.word` supplies three 32-bit values. `.text` identifies the instruction section. The labels `skip` and `stop` identify instruction addresses without adding instructions. The instructions use explicit RV32I base encodings. If the program viewer shows register aliases or a numeric branch displacement, compare the encoding and operand semantics rather than requiring identical spelling. For example, x5 may be displayed as t0. The `.word` directive initializes memory, not a register. You supply x5=B through simulator initialization.

| Register | Role | Initial value |
|---|---|---|
| x0 | Constant zero; compare operand and marker destination | 0 |
| x5 | Base address for all data accesses | B |
| x6 | First loaded input | 0 |
| x7 | Second loaded input | 0 |
| x8 | Sum and store source | 0 |
| x9 | Bitwise AND result and branch operand | 0 |
| x10 | Conditional decrement result | 0 |
| x11 | Readback of stored word | 0 |
| x12 | Untouched check register | 0 |

Other registers may have simulator defaults. Record them if visible; they must not change due to this fixture. No fixture instruction reads them. The initial data words are 7, 3, 0 at B, B+4, B+8. Draw these three locations and mark the four byte addresses within each. The input addresses do not change when a store changes the value at B+8.

```text
Instruction stream (relative byte offsets):
 P+0   P+4   P+8   P+12  P+16  P+20      P+24    P+28   P+32
  LW -> LW -> ADD -> AND -> SW -> BEQ ----> ADDI -> LW ---> STOP
                                   |                ^
                                   +-- if equal ----+

Data memory (word start addresses):
 B+0             B+4             B+8
 [ input 1 ]     [ input 2 ]     [ output ]
 B+0 -> x6 (load)
 B+4 -> x7 (load)
 x8  -> B+8 (store)
 B+8 -> x11 (load)
```

The diagram shows conceptual control/data routes, not a physical circuit. The branch at P+20 either falls through to P+24 or jumps to P+28. P+32 is the stop boundary. Before consulting the key, annotate every instruction with source operands, destination or memory address, data action, branch decision and next PC. Predict the entire path and final state. Keep this first attempt even if wrong.

### 3.2 Blank prediction worksheet (use for both variants)

Record the static offsets and dynamic path separately. Fill only executed instructions in the dynamic table. Rows not used because of a taken branch should be marked not executed, not assigned fabricated states.

| Dynamic step | PC before | Instruction word | Source values / EA | Predicted register delta | Predicted data-memory action | Branch | Next PC |
|---|---|---|---|---|---|---|---|
| 1 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 4 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 5 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 6 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 7 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 8 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Record predicted final x0 and x5–x12; three final words and their 12 bytes; final PC; dynamic instruction count; and your reasoning for any skipped static offset. Write the expected count separately from simulator statistics. Do not read the trace key in section 7 until this prediction is saved.

## 4. Step B — Configure the simulator and verify the static layout

### 4.1 Reproducible setup

Follow the seven-step workflow in [Labs/README.md](README.md). These details are specific to G; menu names may vary across versions.

1. Open an authorized compatible Ripes release. Record version/build, host OS and architecture, release source, date and selected model. Select RV32 single-cycle and disable M, C and all other optional ISA extensions. Use Extended layout if available to inspect control signals; layout changes display, not the model's function. Do not substitute the ISA-only model or an incomplete pipeline.
2. Select assembly input in the editor. Paste fixture G as supplied. Verify successful assembly and inspect the assembled program viewer. Check every static word and the four-byte spacing. A marker alias such as `nop` is acceptable only if its word is `0x00000013`. If the original `.word` list is rejected, first verify the release and syntax; a documented fallback is a label followed by three separate `.word` directives with identical data layout. Record the adaptation, verify all three initialized words and never alter the instructions to make a mismatch disappear.
3. Identify P in the program viewer or first instruction address, and B via section navigation to `.data` and symbol `values` where available. Confirm the first three words and alignment B mod 4 = 0; verify P and B refer to separate non-overlapping instruction/data regions in the simulated mapping, not device addresses. Record `skip=P+28` and `stop=P+32`. If addresses cannot be reliably found, stop.
4. Use the processor selection register-initialization feature, if available, to set x5=B and x6–x12=0. Reset/reload and verify the actual state. If using direct register-value edits instead, perform them after the reset and record the method; do not reset again without reapplying. If an edit or model selection resets other state, recheck it. Never change x0. Verify PC=P, x0=0, x5=B, x6–x12=0 and the three initialized words before first step. Save the initial screenshot and actual stats counters.
5. Identify the manual Clock control. Optional breakpoint at `stop` is only a safety aid. One clock action should complete one instruction for this chosen single-cycle model; verify the actual transition. Keep the marker unexecuted; maximum eight manual clock steps per valid run. If PC or retired count does not match a one-instruction transition, stop and investigate the selected model or control semantics.
6. For every step record current instruction, relevant operands and pre-PC; after clock record next PC, register/memory values and evidence reference. Check all relevant holds and actual writes, not just wire highlights. Capture actual store and branch evidence as described in section 6.
7. After reaching P+32, compare full state and manually counted dynamic path. Record raw counter deltas and assumptions. Preserve listing, prediction, trace, screenshots, conclusion and differences. Reset/reload only after saving the record.

### 4.2 Run manifest (copy once per run)

```text
Run ID / variant:
Date and time:
Host OS / host architecture:
Ripes version / build / approved release source:
Selected processor / layout / ISA extensions:
Input type / listing filename / exact data values:
Any listing adaptation and reason:
Actual P / B / skip / stop (hex):
Address alignment / mapped data verification:
Register initialization method / reset behavior:
Initial x0, x5–x12 and other visible registers:
Initial M32[B], M32[B+4], M32[B+8]:
Initial cycle counter / retired counter (or U + reason):
Manual stepping method / maximum steps / stop condition:
Initial evidence filename(s):
Unexpected behavior / safety blocker:
Final status (complete / pending / invalidated):
```

### 4.3 Static encoding key (S/D)

Compare the assembled program viewer with every row; this is the static table, including the marker. The raw word is written as an eight-digit hexadecimal number. The byte column lists increasing memory addresses in the little-endian fixture. Offsets are decimal bytes, not absolute addresses.

| PC offset | Supplied instruction | Expected word | Little-endian bytes |
|---:|---|---|---|
| 0 | `lw x6, 0(x5)` | `0x0002A303` | `03 A3 02 00` |
| 4 | `lw x7, 4(x5)` | `0x0042A383` | `83 A3 42 00` |
| 8 | `add x8, x6, x7` | `0x00730433` | `33 04 73 00` |
| 12 | `and x9, x8, x7` | `0x007474B3` | `B3 74 74 00` |
| 16 | `sw x8, 8(x5)` | `0x0082A423` | `23 A4 82 00` |
| 20 | `beq x9, x0, skip` | `0x00048463` | `63 84 04 00` |
| 24 | `addi x10, x8, -1` | `0xFFF40513` | `13 05 F4 FF` |
| 28 | `lw x11, 8(x5)`; skip | `0x0082A583` | `83 A5 82 00` |
| 32 | `addi x0, x0, 0`; stop | `0x00000013` | `13 00 00 00` |

There are nine static machine instructions, 9 × 4 = 36 bytes of instruction data. The `.data` region contains three 32-bit words = 12 bytes, not three instructions. The sentinel occupies four bytes but is excluded from the dynamic path. Any unexpected additional or missing word must be investigated before stepping.

### 4.4 Decode four words by hand

Use lesson 05's field chart. Decode the first `lw`, `add`, `sw` and `beq` using a four-column record: bit range, binary field, value, meaning. Write your answer before reading the following check. A field that is not used for a particular format must not be interpreted as an additional operand.

| Word | Field | Binary | Interpretation |
|---|---|---|---|
| 0x0002A303 | [31:20] | 000000000000 | signed offset 0 |
| | [19:15] | 00101 | rs1=x5 |
| | [14:12] | 010 | LW funct3 |
| | [11:7] | 00110 | rd=x6 |
| | [6:0] | 0000011 | load opcode |
| 0x00730433 | [31:25] | 0000000 | ADD funct7 |
| | [24:20] | 00111 | rs2=x7 |
| | [19:15] | 00110 | rs1=x6 |
| | [14:12] | 000 | ADD funct3 |
| | [11:7] | 01000 | rd=x8 |
| | [6:0] | 0110011 | register arithmetic opcode |
| 0x0082A423 | [31:25] | 0000000 | imm[11:5] |
| | [24:20] | 01000 | rs2=x8 (store data) |
| | [19:15] | 00101 | rs1=x5 (base) |
| | [14:12] | 010 | SW funct3 |
| | [11:7] | 01000 | imm[4:0], not rd |
| | [6:0] | 0100011 | store opcode |
| 0x00048463 | [31] | 0 | imm[12] |
| | [30:25] | 000000 | imm[10:5] |
| | [24:20] | 00000 | rs2=x0 |
| | [19:15] | 01001 | rs1=x9 |
| | [14:12] | 000 | BEQ funct3 |
| | [11:8] | 0100 | imm[4:1] |
| | [7] | 0 | imm[11] |
| | [6:0] | 1100011 | branch opcode |

For SW concatenate high and low immediate fields: `0000000 01000` = 8; sign extension preserves +8. For BEQ reconstruct the signed displacement as `imm[12] imm[11] imm[10:5] imm[4:1] 0` = `0 0 000000 0100 0` = +8 bytes. The target is current PC + 8 = P+28, not PC+4+8. The instruction `addi x10,x8,-1` has a 12-bit immediate field `0xFFF`, which sign extends to -1, not +4095. Its destination is x10. Arithmetic is modulo 2^32.

### 4.5 Initial-state check (before either run)

| State item | G expected (S/D) | G variant expected (S/D) | Actual (O or U) |
|---|---|---|---|
| PC | P | P | ___ |
| x0 | 0 | 0 | ___ |
| x5 | B | B | ___ |
| x6–x12 | each 0 | each 0 | ___ |
| M32[B] | 7 | 4 | ___ |
| M32[B+4] | 3 | 4 | ___ |
| M32[B+8] | 0 | 0 | ___ |
| P, B aligned | yes | yes | ___ |
| static instructions | 9 | 9 | ___ |
| sentinel address | P+32 | P+32 | ___ |

Copy the table for each run. Resolve differences before execution. Save evidence of the correct initial state. For example, if B is actually 0x10000000, calculate B+4=0x10000004 and B+8=0x10000008; if B is 0x1000, these are 0x1004 and 0x1008. Neither example fixes the simulator's mapping. Use actual observed B.

## 5. Step C — Manually execute fixture G

This section guides inspection. Read one step at a time after saving your full prediction. A register read or ALU output is not a committed register write. A stage or port highlight may already show the **next** instruction after a clock; associate evidence with the correct pre-PC and post-PC. If a signal is unavailable, mark it U with reason, but do not waive actual state verification. Write enables shown below are conceptual and may be named differently in Ripes.

### Step 1 — Load first word (P+0)

Before the clock, inspect x5=B, immediate 0 and destination x6. Calculate EA=B+0. The aligned word at that address is 7. The ALU generates the address; memory provides the data; writeback selects memory data. Step once. Expect x6=7, next PC=P+4, no data-memory write. Record actual x6, PC, and unchanged input words. The address B itself is not the value loaded.

### Step 2 — Load second word (P+4)

Calculate EA=B+4. The second word is 3. After one clock expect x7=3, PC=P+8; x6 remains 7. Verify the byte offset is four, not four words. Compare x5 before and after; it remains B. No data-memory write is authorized.

### Step 3 — Add (P+8)

Read x6=7 and x7=3. Calculate 7+3=10 (`0x0000000A`). ALU result is selected for register writeback to x8; data memory is not accessed. Clock once and verify x8, PC=P+12 and other state holds.

### Step 4 — Bitwise AND (P+12)

Use the same 32-bit bit patterns with leading zeros. The low four bits are:

```text
  1010  (10)
& 0011  (3)
------
  0010  (2)
```

The result is 2, not Boolean true. Clock once; expect x9=2 and PC=P+16. No status flag register is required for the later comparison. Check x8 remains 10 and memory is unchanged.

### Step 5 — Store (P+16)

Before the clock inspect address-generation operands x5=B and immediate 8, and store data x8=10. EA=B+8, a word-aligned location. The memory-write enable authorizes a store; there is no destination register. Inspect the memory word before stepping (0). Clock once; expect M32[B+8]=10, PC=P+20, all registers unchanged. Capture a before/after memory pair or equivalent actual evidence including the address and value. Check the two input words were not changed. If a register happens to be highlighted, inspect its numerical pre/post values rather than inferring a register write.

### Step 6 — Conditional branch (P+20)

`beq x9,x0,skip` compares x9=2 with x0=0. They differ. The target exists at P+28, but the selected next PC is P+24. No register or data-memory write occurs. Capture the pre-branch comparison and the post-clock PC. The branch itself is executed even though it is not taken. A branch-control signal is not a persistent architectural integer flag.

### Step 7 — Conditional decrement (P+24)

Since the branch was not taken, this instruction is reached. `addi x10,x8,-1` reads x8=10 and adds -1 (sign extended); expected result 9. Clock once; x10 becomes 9, PC=P+28. Other registers and memory hold. If the simulator never reaches P+24 in this base run, do not fill in a fictional step; stop, preserve evidence and inspect the branch inputs.

### Step 8 — Load stored value (P+28)

Calculate EA=B+8 and read the word written at step 5. Expect x11=10 and PC=P+32. Verify x8 and x11 match the output word. **Stop immediately** with PC=P+32. The `addi x0,x0,0` marker is not a halt and must not execute; advancing to P+36 invalidates the required counting boundary. Record final state and counters before reset.

## 6. Capture observations, not predictions

For each executed instruction, record pre-PC and actual word, operand values, expected and observed register/memory/next-PC results, match decision and evidence reference. For unchanged state explicitly compare pre/post relevant registers and the three mapped words. Include x0 and x5 invariants; x12 is a separate untouched register check. If a register's value happens to remain unchanged after a write (e.g. writing zero to x9 in the variant), distinguish an authorized write from a changed bit pattern.

| Step | Expected PC / word | Actual PC / word | Inputs / EA (actual) | Expected register / memory / next PC | Observed register / memory / next PC | Match / U reason | Evidence ref |
|---|---|---|---|---|---|---|---|
| 1 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 4 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 5 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 6 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 7 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 8 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

Record initial state; store before/after; branch before/after; final state (screenshots or equivalent actual state evidence). A single final screenshot alone does not show the branch path or intermediate store. Capture other steps in the trace record, with supplemental screenshots as needed. Save evidence with run-specific names; the same filename must not overwrite a prior failed run. Record screenshot redactions if any. Flag values are N/A, not zero-valued flags. An example filename is a suggestion, not proof of an image.

| Evidence checkpoint | Suggested filename stem | Required visible information |
|---|---|---|
| Initial state | G-initial | model/run context, PC, initialized registers, words and addresses (multiple views if needed) |
| Store before | G-store-before | P+16, x8, output address and old value |
| Store after | G-store-after | post-PC, output address and new value |
| Branch before | G-branch-before | P+20, x9, x0, target or encoding |
| Branch after | G-branch-after | actual next PC |
| Final state | G-final | P+32 before sentinel, relevant registers, output and input words, statistics if available |

For the variation use a distinct run ID and analogous filenames. Associate each observation with actual date, context and evidence path; if missing, record U and reason. Never relabel supplied or derived values O. Evidence may be split across several actual views when one screenshot cannot show both registers and memory; link all to the same step and state boundary.

## 7. Expected trace key — fixture G (D, not observed)

Open only after saving your manual prediction. The full state is the initial state plus the listed deltas. Unlisted registers and memory remain unchanged; PC offsets are decimal relative to P. T/N mean taken/not taken.

| Step | PC before (P+) | Instruction | Inputs / EA | Register write or hold | Data memory | Branch | PC after (P+) |
|---:|---:|---|---|---|---|---|---:|
| 1 | 0 | `lw x6, 0(x5)` | EA=B+0 | x6: 0x00000000 → 0x00000007 | read B+0: 0x00000007 | — | 4 |
| 2 | 4 | `lw x7, 4(x5)` | EA=B+4 | x7: 0x00000000 → 0x00000003 | read B+4: 0x00000003 | — | 8 |
| 3 | 8 | `add x8, x6, x7` | 0x00000007, 0x00000003 | x8: 0x00000000 → 0x0000000A | — | — | 12 |
| 4 | 12 | `and x9, x8, x7` | 0x0000000A, 0x00000003 | x9: 0x00000000 → 0x00000002 | — | — | 16 |
| 5 | 16 | `sw x8, 8(x5)` | EA=B+8, 0x0000000A | — | write B+8: 0x00000000 → 0x0000000A | — | 20 |
| 6 | 20 | `beq x9, x0, skip` | 0x00000002, 0x00000000 | — | — | N, target P+28 | 24 |
| 7 | 24 | `addi x10, x8, -1` | 0x0000000A, -1 | x10: 0x00000000 → 0x00000009 | — | — | 28 |
| 8 | 28 | `lw x11, 8(x5)` | EA=B+8 | x11: 0x00000000 → 0x0000000A | read B+8: 0x0000000A | — | 32 |

### 7.1 Final comparison table (decimal counts; register patterns in hex)

| State | Initial G (S) | Final G (D) | Final G observed (O/U) |
|---|---|---|---|
| x0 | 0x00000000 | 0x00000000 | ___ |
| x5 | B | B | ___ |
| x6 | 0x00000000 | 0x00000007 | ___ |
| x7 | 0x00000000 | 0x00000003 | ___ |
| x8 | 0x00000000 | 0x0000000A | ___ |
| x9 | 0x00000000 | 0x00000002 | ___ |
| x10 | 0x00000000 | 0x00000009 | ___ |
| x11 | 0x00000000 | 0x0000000A | ___ |
| x12 | 0x00000000 | 0x00000000 | ___ |
| M32[B] | 0x00000007 | 0x00000007 | ___ |
| M32[B+4] | 0x00000003 | 0x00000003 | ___ |
| M32[B+8] | 0x00000000 | 0x0000000A | ___ |
| PC | P | P+32 | ___ |
| Dynamic count before marker | 0 | 8 | ___ |
| General integer condition flags | N/A | N/A | N/A |

Initial data bytes in increasing addresses: `07 00 00 00 | 03 00 00 00 | 00 00 00 00`. Final data bytes: `07 00 00 00 | 03 00 00 00 | 0A 00 00 00`. The PC path (pre-PC offsets) is 0, 4, 8, 12, 16, 20, 24, 28; the final offset 32 is not an executed instruction. Compare actual word values and bytes using the memory viewer's display width and radix; if a raw byte view is unavailable, document the observed word and independently derive the byte order rather than pretending bytes were directly observed.

## 8. Step D — Controlled data-only variation

Save the first run before changing anything. Predict the variation independently using the blank worksheet, then reset/reload with the following supplied listing. Only the first two data values change (7,3 → 4,4). The third remains 0. The instruction listing and static words remain identical. This isolates the changed data as the cause of the branch outcome.

```asm
.data
values: .word 4, 4, 0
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

Use a separate run manifest and trace. Verify actual P and B again rather than assuming they were preserved; reinitialize x5=B, x6–x12=0 and all three words. Verify x0=0 and PC=P. If any values from the first run persist, correct initialization and save a fresh record before stepping. The independent prediction must include x10's initial value: its unchanged zero is meaningful because the decrement is skipped. Do not open the following key until you have saved your variation prediction.

### 8.1 Expected variation trace (D)

| Step | PC before (P+) | Instruction | Inputs / EA | Register write or hold | Data memory | Branch | PC after (P+) |
|---:|---:|---|---|---|---|---|---:|
| 1 | 0 | `lw x6,0(x5)` | EA=B+0 | x6: 0 → 4 | read B+0: 4 | — | 4 |
| 2 | 4 | `lw x7,4(x5)` | EA=B+4 | x7: 0 → 4 | read B+4: 4 | — | 8 |
| 3 | 8 | `add x8,x6,x7` | 4,4 | x8: 0 → 8 | — | — | 12 |
| 4 | 12 | `and x9,x8,x7` | 8,4 | x9: 0 → 0 (write same value) | — | — | 16 |
| 5 | 16 | `sw x8,8(x5)` | EA=B+8, 8 | — | write B+8: 0 → 8 | — | 20 |
| 6 | 20 | `beq x9,x0,skip` | 0,0 | — | — | T, target P+28 | 28 |
| 7 | 28 | `lw x11,8(x5)` | EA=B+8 | x11: 0 → 8 | read B+8: 8 | — | 32 |

For the AND instruction, `1000 AND 0100 = 0000`. No general integer flags register is needed. The branch directly compares x9=0 with x0=0, so P+24 is not executed. x10 remains at its initial zero; no decrement result is computed architecturally. Final x0=0, x5=B, x6=4, x7=4, x8=8, x9=0, x10=0, x11=8, x12=0. Memory words are 4,4,8. The PC path is 0,4,8,12,16,20,28, then stop at 32. Initial bytes `04 00 00 00 | 04 00 00 00 | 00 00 00 00`; final bytes `04 00 00 00 | 04 00 00 00 | 08 00 00 00`.

### 8.2 Compare the runs

| Metric | G expected (D) | G variant expected (D) | G actual O/U | Variant actual O/U |
|---|---|---|---|---|
| x0 | 0 | 0 | ___ | ___ |
| x5 | B | B | ___ | ___ |
| x6 | 7 | 4 | ___ | ___ |
| x7 | 3 | 4 | ___ | ___ |
| x8 | 10 | 8 | ___ | ___ |
| x9 | 2 | 0 | ___ | ___ |
| x10 | 9 | 0 | ___ | ___ |
| x11 | 10 | 8 | ___ | ___ |
| x12 | 0 | 0 | ___ | ___ |
| M32[B] | 7 | 4 | ___ | ___ |
| M32[B+4] | 3 | 4 | ___ | ___ |
| M32[B+8] | 10 | 8 | ___ | ___ |
| Branch | N | T | ___ | ___ |
| Executed P+24? | Yes | No | ___ | ___ |
| Final PC | P+32 | P+32 | ___ | ___ |
| Static words | 9 | 9 | ___ | ___ |
| Dynamic instructions | 8 | 7 | ___ | ___ |

Record each run's own actual P/B. A different actual base does not change relative offsets. Do not compare absolute addresses across runs as if they were required to match when the tool mapping differs. Check every relevant state, not just the output. If unable to perform the second run, mark the practical variation gate pending.

## 9. Step E — Explain the datapath and performance

### 9.1 Control and state transitions

Use lesson 02's educational signal names. These express required functional behavior, not universal hardware pins. Branch comparison may use separate comparison logic or an ALU, depending on implementation. MemRead is a conceptual data-memory read indicator; instruction fetch is separate. A continuously displayed memory output is not evidence of an architectural load.

| Instruction | Operand 2 selection | ALU / compare | RegWrite | MemRead | MemWrite | Writeback | Next PC |
|---|---|---|---:|---:|---:|---|---|
| LW | signed immediate | add base+offset | 1 | 1 | 0 | memory | PC+4 |
| ADD | rs2 | add | 1 | 0 | 0 | ALU | PC+4 |
| AND | rs2 | bitwise AND | 1 | 0 | 0 | ALU | PC+4 |
| SW | signed immediate | add base+offset | 0 | 0 | 1 | none | PC+4 |
| BEQ | rs2 for compare | equality, separate target calculation | 0 | 0 | 0 | none | target or PC+4 |
| ADDI | signed immediate | add | 1 | 0 | 0 | ALU | PC+4 |

Draw a load route and a store route independently, then check these conceptual paths:

```text
LW x11,8(x5):
 x5 ----> ALU (+8) ----> address B+8 ----> data memory read
                                                |
                                            load data
                                                v
                                    writeback mux -> x11
                                      (RegWrite enabled)

SW x8,8(x5):
 x5 ----> ALU (+8) ----> address B+8 ----> data memory
 x8 -----------------------------------> store data
                                    (MemWrite enabled)
 No destination register write. PC advances by 4.
```

At the store the ALU result is an address, not the stored value. At the load the address selects a memory word, not the register value directly. For BEQ, draw two next-PC candidates, P+24 and P+28, and label selection by equality. A PC change is an architectural state transition even when neither data memory nor general-purpose registers change. For both runs use x0 unchanged as a negative test. This checks the invariant under the supplied sequence; do not execute extra instructions beyond the sentinel to test x0.

### 9.2 Count arithmetic with defined boundaries

Static code size is 9 words = 36 bytes for each run. The dynamic counts differ because the variation skips exactly one instruction; the branch still counts. The total byte count of executed instruction words (not cache traffic) is 8 × 4 = 32 bytes versus 7 × 4 = 28 bytes. This arithmetic does not establish actual instruction-cache traffic or instruction fetch bus volume.

Under the ideal single-cycle assumption that one instruction completes per counted active cycle, G has N=8 and C=8, so CPI=C/N=1 and IPC=N/C=1. The variant has N=7 and C=7, so CPI=IPC=1. Actual displayed statistics may count differently, and the tool's animation speed is not a real processor clock. No physical GHz or wall-time claim follows. Report actual initial/final counters and differences; calculate observed ratios only if the count definitions and boundaries match and denominators are nonzero. If counter definitions are unclear, mark the derived observed ratio U and retain raw values. Do not edit the manual path to match a counter that includes the stop marker or a reset event.

| Counter record | G | G variant |
|---|---|---|
| Initial cycle counter (O/U) | ___ | ___ |
| Final cycle counter (O/U) | ___ | ___ |
| Cycle delta | ___ | ___ |
| Initial retired count (O/U) | ___ | ___ |
| Final retired count (O/U) | ___ | ___ |
| Retired delta | ___ | ___ |
| Manual dynamic instruction count (D) | 8 | 7 |
| Same interval verified? | ___ | ___ |
| Computed CPI / IPC or U | ___ | ___ |
| Explanation of difference | ___ | ___ |

This lab uses a single-cycle correctness baseline. Optional pipeline comparison belongs to lesson 11 and its separate retirement/stop accounting, not this lab's mandatory results. A pipeline's fetch PC at the sentinel does not imply earlier instructions have all retired. Do not mix pipeline and single-cycle counting rules.

## 10. Troubleshooting and controlled remediation

Work from the first divergence, not the last wrong value. Preserve the original prediction and observed run; note the suspected cause and check it with evidence. Correct the setup or reasoning, reset to a known initial state, and repeat with a new run ID. Do not edit the original fixture's operations or expected key to conceal an error.

| Symptom | First check | Action / retest |
|---|---|---|
| Assembly rejected | Version, base ISA, GNU offset syntax, exact pasted characters | Use compatible approved release; document any `.word` formatting adaptation and reverify layout |
| Words four bytes apart but branch word wrong | Label location and PC-relative offset | Compare word fields and labels; do not execute mismatching fixture |
| Words two bytes apart | C extension or wrong listing | Disable optional extensions and reassemble; recheck all words |
| First load returns zero or unexpected value | B, x5, word initialization, actual EA | Reset/reload and reinitialize; verify first prestate |
| Wrong store destination | Byte offset, base, source/data role | Check x5, imm=8, B+8, store data x8; inspect proper word width |
| Value appears to change before step | Combinational output versus committed state, current PC | Record pre/post clock values rather than highlight alone |
| Branch goes to unexpected address | x9, x0, current PC, +8 displacement | Decode branch; trace back to AND; reinitialize if stale |
| Variant x10 is 9 | Previous run's register value or unintended instruction | Verify reset, initial x10=0 and skipped offset P+24 |
| Display shows signed/unsigned alternative | Radix and bit pattern | Compare the same 32-bit pattern, e.g. -1 = 4294967295 = 0xFFFFFFFF |
| Store not visible | Memory viewer location, display width, byte order | Navigate to actual B+8; verify post-clock value |
| PC at P+36 | Sentinel was executed | Preserve invalid run, reset, stop at P+32 on new run |
| Counter disagreement | Interval, reset, step semantics, model | Keep raw deltas; use manual PC path; mark unknown counter semantics U |
| Trap, illegal instruction, unmapped address | Admission/configuration and safe mapped range | Stop immediately; record blocker and reset only after saving evidence |
| Tool cannot launch or required features unavailable | Authorized release and environment | Paper practice only; actual lab and mastery pending |

### 10.1 Discrepancy record

```text
Run ID / step / actual pre-PC:
Expected state (D):
Actual state (O) or U with reason:
Evidence reference:
First divergent field or transition:
Hypothesis and evidence supporting it:
Correction to reasoning or setup:
New run ID and reset/initialization verification:
Retest expected / actual / evidence:
Unresolved issue and next action:
```

If your prediction was wrong but simulator output is valid, explicitly correct the prediction, explain why, and preserve both versions. If the simulator output is unexpected relative to a verified prediction, inspect configuration and inputs before drawing conclusions about ISA semantics. An unresolved difference is a result to investigate, not a failure to hide.

## 11. Deliverables and acceptance

Save your work in the user-owned evidence workspace, not the curriculum folder. The following are suggested names, not new required curriculum paths. Both runs are required for the practical gate.

| Deliverable | Minimum contents |
|---|---|
| G listing and G-variant listing | exact supplied instructions, controlled data change, adaptations if needed |
| G-prediction and variant prediction | original independent paper calculations and PC paths before key |
| Run manifests | version, host, model, extensions, P/B, initialization, reset behavior, counters, dates |
| Manual decode worksheet | four words: LW, ADD, SW and BEQ, fields, meaning, signed offset and byte order |
| G-run and G-variant-run | two full expected/observed dynamic trace tables, executed and skipped offsets |
| Actual screenshots or equivalent records | initial, memory write before/after, branch before/after and final state for each run |
| Final comparison | all x0/x5–x12, three data words/bytes, PC, branch outcome, counts and invariants |
| Explanation | load/store routes, control table, branch comparison, CPI/IPC and measurement boundaries |
| Discrepancy log and retest | original error, first divergence, correction, new evidence; if none, explicitly state none found in checked scope |
| Learning notebook | independently written note with S/D/O/U labels, evidence paths, corrected solution and mastery score |

### 11.1 Independent checkpoint

Answer these without looking at the key after finishing the guided activity. These are explanations of supplied behavior, not new assembly programming tasks.

1. Why is `values` not a register? How do you obtain B and initialize x5?
2. Decode the destination and signed offset in `0x0042A383`. Which memory word does it access?
3. At the store, which ALU input and result form the address, and which register supplies data? Why is no destination register written?
4. Explain why the base run's AND produces 2, and the variation produces 0. Does either operation update a general integer flags register?
5. At P+20, calculate the target and both possible next PCs. Why does one path omit P+24?
6. Why are there nine static words but only eight or seven executed instructions? What is the exact stopping state?
7. What is the ideal single-cycle CPI/IPC for both runs? What information is required before calculating ratios from the actual counters?
8. If x11 is correct but x10 is wrong, may you declare the lab passed? What evidence identifies the first divergence?

### 11.2 Check your reasoning after attempting

1. A label names an address; obtain B from actual simulator section/symbol layout and set x5=B through verified initialization. A `.word` initializes memory.
2. `lw x7,4(x5)`: rd=x7, signed offset +4, base x5, EA=B+4. G loads 3, variant loads 4.
3. Base x5 and sign-extended 8 are added to obtain B+8; x8 supplies the data. SW authorizes data-memory write, not register write.
4. `1010 & 0011 = 0010`; `1000 & 0100 = 0000`. Neither updates a general integer condition-code register in RV32I.
5. Target P+20+8=P+28; not-taken PC=P+24, taken PC=P+28. When x9=x0, the branch skips exactly one four-byte instruction.
6. The sentinel is static but unexecuted; the variation also skips ADDI. Stop before executing the marker when PC=P+32.
7. Ideal CPI=IPC=1 under matched active cycles and retired instructions; actual counter definitions, same model, same interval, initial/final values and nonzero denominators are needed.
8. No. Compare all relevant registers, words and PCs; inspect the branch pre/post state, initial x10 and whether P+24 executed. Keep mismatch evidence, correct and retest.

### 11.3 Mastery gate (0/1/2)

Score 0 = cannot perform or explain; 1 = guided or incomplete; 2 = independently correct with reasoning and required evidence. Do not average away a critical gap. Guided performance can score 1 until demonstrated on a fresh task. Safety and evidence integrity are vetoes independent of score. A correct prediction without actual observation does not satisfy a practical criterion.

| Competency | Evidence needed for score 2 | Self score / evidence |
|---|---|---|
| Safe setup and stop | correct model/ISA, actual P/B and initial state, safe stop before marker in both runs | ___ |
| Instruction decoding | four independent correct field decodes and operand explanations | ___ |
| Address and byte order | aligned actual EAs, initial/final word/byte interpretation | ___ |
| State prediction | complete correct dynamic PC and state predictions for both paths, with corrected original attempt retained | ___ |
| Actual execution and comparison | both actual step traces and evidence, all relevant state and invariants checked | ___ |
| Branch reasoning | both outcomes demonstrated, x10 behavior and skip explained | ___ |
| Datapath and controls | independently draw load/store, explain RegWrite/MemWrite/next-PC selection | ___ |
| Count and measurement | dynamic counts 8/7, static 9, ideal ratios and documented actual interval | ___ |
| Reproducibility and integrity | manifests, listing, evidence refs, first divergence and correction/retest as applicable | ___ |

Before advancing, independently explain instruction classes and addresses, compare both actual paths, clear PC/x0/x5/memory checks and both safety/evidence vetoes. A learner who followed hints or copied the key has guided competence only; demonstrate independence in the next lab. If a blocker remains, revisit the relevant lesson and repeat a valid run. Record unresolved state as pending, not a pass. Use [learning-notes.md](../learning-notes.md) for the cumulative record. The lab completion status is assessed by the actual evidence, not by the presence of this file.

## 12. Engineering relevance and next step

This exercise models the discipline used in debugging generated code and native runtime behavior: establish a precise initial state, define the expected architectural contract, inspect transitions, distinguish outputs from intermediate signals, and isolate a single controlled change. In later AI engineering, similar reasoning helps diagnose data buffer access, unexpected branch paths, native-library errors and CPU-side inference bottlenecks. It does not make the simulator a production benchmark, prove pipeline timing or establish accelerator compatibility.

After the guided lab and its variation have been completed with actual evidence, move to [Labs/02-independent-practice-and-evidence.md](02-independent-practice-and-evidence.md). That task uses fixture I and requires you to predict and verify without the guided step sequence. The project follows as a separate assessment. Do not treat this guided activity as a substitute for independent practice or the final mastery gate.
