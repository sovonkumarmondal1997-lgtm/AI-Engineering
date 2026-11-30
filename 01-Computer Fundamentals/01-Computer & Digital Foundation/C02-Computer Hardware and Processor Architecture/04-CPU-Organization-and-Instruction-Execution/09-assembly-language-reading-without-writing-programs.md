# 09 — Assembly Language Reading Without Writing Programs

**Instructional version:** 1.0  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Depth:** Master reading, annotation and functional tracing of supplied RV32I listings. Assembly programming is deferred.

## 1. Introduction

A processor executes encoded instructions, not the English descriptions of operations that people write. Assembly language is a notation that makes those instructions easier for people to inspect. Instead of interpreting a 32-bit pattern one bit at a time, you can read an operation name such as `add` and the names of its operands.

For example, consider the following three representations of the same instruction under RV32I:

| Representation | Example |
|---|---|
| Human explanation | Add the values in registers x6 and x7 and put the result in x8 |
| Assembly | `add x8,x6,x7` |
| Machine-code word | `0x00730433` |

The last representation is written in hexadecimal for readability; the processor ultimately receives instruction bits. You already learned how to decode those bits in lesson 05. Here, you use assembly as a reading tool to understand a sequence of instructions, their inputs, their outputs and their control flow.

You do not need to write an assembly program, install a compiler or learn a complete instruction catalog. You will annotate supplied listings, manually predict state changes, and optionally inspect their assembled representation in an educational simulator.

### 1.1 Why it matters

Software engineers sometimes need to understand behavior below the level of a high-level programming language. A compiler may translate a calculation into several operations, a runtime may report an invalid instruction, and a debugger may display the instruction associated with a fault. Reading a small listing lets you ask precise questions: which instruction was executed, what did it read, what did it change, and where did execution go next?

This skill is useful for understanding CPU architecture now and for studying compiler output, runtime behavior and system performance later. It is not necessary to manually optimize assembly code to become an AI engineer.

### 1.2 Learning objectives

By the end of this lesson, independently:

- Distinguish assembly source, machine code and disassembly.
- Identify mnemonics, register operands, immediate operands, memory operands, labels, comments and directives.
- Explain operand roles for the RV32I instructions already studied, including the different first-operand roles in arithmetic and stores.
- Recognize numeric and conventional ABI register names as names for the same registers.
- Interpret `.text`, `.data` and `.word` without treating directives or labels as executed instructions.
- Distinguish an explicit base instruction from a pseudoinstruction or printed alias.
- Annotate a supplied listing with register inputs, register outputs, memory effects and PC transitions.
- Count static instruction words and dynamic executed instructions separately.
- Compare source with an assembled/disassembled listing, record any aliases, and explain why source lines need not correspond one-to-one to instruction words.
- Correctly annotate a fresh six-line listing and trace its dynamic path without writing a program.

## 2. Prerequisites and readiness

Use the module [README](README.md) and [learning notebook](learning-notes.md). Retrieve the following knowledge before continuing.

| Prior lesson | Required knowledge |
|---|---|
| [03 — Registers and flags](03-registers-program-counter-instruction-register-and-status-flags.md) | PC, x0, integer register state and architecture-specific flags |
| [04 — ISA versus microarchitecture](04-instruction-set-architecture-versus-microarchitecture.md) | ISA contract and basic ABI distinction |
| [05 — Opcodes and machine code](05-opcodes-operands-and-machine-code.md) | Opcode, fields, instruction width and sign extension |
| [06 — Instruction categories](06-load-store-arithmetic-logic-and-branch-instructions.md) | Load, store, arithmetic, logic and branches |
| [07 — Memory addressing](07-memory-addressing-and-addressing-modes.md) | Byte offsets, aligned words and effective addresses |
| [08 — Execution responsibilities](08-fetch-decode-execute-and-writeback.md) | State transitions, next-PC choice and writeback |

Attempt these questions before checking the answers.

1. If x6 contains 7 and x7 contains 3, what does `add x8,x6,x7` do?
2. If x5 contains `0x1000`, what address does `lw x6,4(x5)` read?
3. Does `sw x8,8(x5)` change x8?
4. In base RV32I without compressed instructions, what is the normal sequential next PC?
5. Does `beq x9,x0,target` require a saved zero flag in RV32I?
6. Is a calculated trace automatically evidence that a simulator was run?

**Readiness key:** (1) x8 becomes 10; (2) `0x1004`; (3) no, it writes a memory word; (4) current PC + 4 bytes; (5) no, it compares register values directly; (6) no, a calculation is derived rather than observed evidence.

Resolve each incorrect answer using the corresponding earlier lesson. Use the established 0/1/2 scale: 0 = cannot perform or explain, 1 = guided, 2 = independently correct with reasoning. Do not advance solely because an average score is high.

## 3. Architecture and scope contract

All executable examples here use the RV32I base integer ISA v2.1 and its conventional assembly notation. We assume:

- XLEN = 32: integer registers contain 32 bits. x0 always reads zero, and destination writes to x0 are discarded.
- Every instruction in the supplied explicit base-instruction fixtures occupies 4 bytes; compressed instructions and optional ISA extensions are disabled.
- PC is the byte address of the current instruction in the functional model. Normal next PC is PC+4; a taken branch instead selects its target.
- `P` means the address of the first instruction; `B` means the address of the synthetic data region. Illustrative absolute addresses are not required simulator addresses.
- Data memory is byte-addressed; the word operands are 32 bits, little-endian and naturally aligned. Only authorized synthetic locations are used.
- Arithmetic register results are reduced modulo 2^32. Architectural integer condition flags are N/A in RV32I.
- `R[xn]` means the contents of register xn; `M32[a]` means the word at byte address a; `←` denotes an update. `0x` indicates hexadecimal. `rd`, `rs1` and `rs2` denote destination and source register fields where applicable; `imm` is an encoded immediate; `sext` is sign extension.

All trace tables are expected, derived architectural results. They are not measurements or actual simulator observations. Stop at the stated trace boundary instead of executing arbitrary following bytes. No system calls, privileged instructions, native binary execution, complex assembly authoring or paid compute are needed.

Detailed object formats, linker relocation, stack frames, function calling conventions, operating-system interfaces, compiler construction and advanced optimization belong to later study. Learn the distinctions now, not their full implementations.

## 4. From source text to execution

### 4.1 Three representations

```text
Assembly source (human-readable instructions, labels, directives)
                         |
                      assembler
                         v
             machine-code bytes + associated data
                         |
               layout / load into memory
                         v
                CPU fetches instruction bits
                         |
                  decode and execute
                         v
                architectural state changes

Machine-code bytes --> disassembler --> readable instruction listing
```

The assembler is a software tool that translates assembly notation into encoded machine instructions and processes layout information. In ordinary build systems it may produce an object file containing encoded bytes plus additional information; linking and loading may be needed before execution. In an educational simulator, those steps may be hidden or simplified. The CPU itself does not parse `.text`, comments or human-readable names such as `values`.

A disassembler works in the other direction: it interprets machine-code bytes using a selected ISA and displays readable instruction names and operands. It does not in general reconstruct the exact original source. Comments may be lost, labels may be absent or regenerated, and printed register names and instruction aliases may differ. Correct disassembly also depends on the instruction-set variant and knowing which bytes are instructions rather than data.

A mnemonic is an operation name, such as `lw`. An opcode is part of the binary encoding that selects an instruction class. They are related but not identical: `add` and `sub` share the RV32I major opcode `0x33`, while other fields distinguish them.

### 4.2 A reading workflow

Use the following method every time you inspect a supplied listing:

1. Identify the ISA, enabled extensions, initial state and stop boundary. If any required input is missing, write `unknown` rather than assume zero.
2. Separate directives, data definitions, labels, comments and actual instructions.
3. For each instruction, identify its mnemonic and operand roles. Do not assume every first operand is a destination.
4. Attach instruction addresses or relative offsets to the encoded instructions, not to every source line.
5. Starting at the entry PC, read the required operands from the current state, perform the operation and record only its actual changes.
6. Compute the next PC, following branches instead of blindly reading the next printed line.
7. Stop at the defined boundary. Count executed instructions, verify unchanged state and compare against an answer key or genuine simulator evidence.

A useful annotation answers four questions: **What is read? What is calculated? What is written? Where does the PC go?**

## 5. Anatomy of an assembly line

Consider this annotated instruction:

```asm
start: addi x6, x0, 7    # place seven in x6
```

```text
start:   addi       x6,        x0,       7      # place seven in x6
  |        |         |          |        |                |
label   mnemonic   destination  source immediate       comment
```

`start:` is a label naming the address of the instruction. `addi` is the mnemonic for add immediate. x6 is the destination, x0 is the source and 7 is the immediate value. The comma separates operands. The comment describes the intended action for a human; it does not execute. In this case x6 becomes 0+7=7. PC advances by 4.

Whitespace and comments help readability. They do not themselves consume an instruction slot. A single source line can include a label and instruction; a label can also appear on a line by itself. Learn the meaning of each token instead of counting lines mechanically.

### 5.1 Register names and aliases

Assembly notation can use numeric register names or conventional aliases from the RISC-V ABI. The alias is another name for the same register, not an additional storage location.

| Numeric name | Conventional alias | Reading note |
|---|---|---|
| x0 | zero | Constant zero |
| x1 | ra | Conventional return-address role |
| x2 | sp | Conventional stack-pointer role |
| x5 | t0 | Temporary register; used as the data base in these fixtures |
| x6 | t1 | Temporary register |
| x7 | t2 | Temporary register |
| x8 | s0 / fp | Two aliases for x8; frame-pointer role is optional |
| x9 | s1 | Conventional saved register |
| x10 | a0 | Conventional argument/return-value role |
| x11 | a1 | Conventional argument/return-value role |

The conventional roles above are software agreements. They do not prevent an educational isolated fixture from using x5 as a data-base register or x8 as an arithmetic result. Do not infer function-call behavior from these fragments, which contain no function calls. Detailed ABI compliance is deferred.

For example, `add s0,t1,t2` denotes the same base operation as `add x8,x6,x7`. If the tool prints `s0`, translate it to x8 before comparing a state table.

### 5.2 Operand patterns

| Instruction pattern | Operand roles | Architectural effect (apart from PC) |
|---|---|---|
| `add rd,rs1,rs2` | destination, source, source | Write the low 32 bits of the sum to rd |
| `sub rd,rs1,rs2` | destination, minuend, subtrahend | Write the low 32 bits of the difference |
| `addi rd,rs1,k` | destination, source, signed immediate | Write source plus sign-extended immediate, modulo 2^32 |
| `and rd,rs1,rs2` | destination, source, source | Write the bitwise AND |
| `or rd,rs1,rs2` | destination, source, source | Write the bitwise OR |
| `xor rd,rs1,rs2` | destination, source, source | Write the bitwise XOR |
| `lw rd,k(rs1)` | destination, byte offset and base register | Read a word at the effective address into rd |
| `sw rs2,k(rs1)` | value source, byte offset and base register | Write a word at the effective address; no register destination |
| `beq rs1,rs2,label` | two source registers, target | No register or data-memory write; redirect PC if equal |
| `bne rs1,rs2,label` | two source registers, target | No register or data-memory write; redirect PC if unequal |

A write to rd=x0 does not change x0. A load to x0 is not equivalent to omitting a memory access; do not generalize away required access behavior or possible exceptions. In this lesson only aligned, authorized accesses that complete normally are used.

The syntax `8(x5)` means an address formed by adding the byte displacement 8 to the contents of x5. It is not 8 times x5, nor the value in register x8. For the load/store subset, k is a signed 12-bit immediate in the range −2048 through 2047. The effective address is the low 32 bits of `R[rs1] + sext(k)`.

For a branch, the label identifies a target address. The assembler encodes a displacement from the current instruction's PC, not from a data base or from PC+4. The hardware compares the two register values, chooses the target if the condition is true, and otherwise advances to PC+4. A label is not itself an operation.

### 5.3 Worked operand-reading examples

Suppose x5=`0x1000`, x6=7, x7=3, x8=10 and `M32[0x1004]=3`. Treat each row as a separate example with this initial state.

| Supplied instruction | Reasoning | Expected change |
|---|---|---|
| `sub x9,x6,x7` | 7 − 3 = 4 | x9=4 |
| `addi x9,x7,-1` | 3 + (−1) = 2 | x9=2 |
| `and x9,x8,x7` | `1010 AND 0011 = 0010` | x9=2 |
| `lw x9,4(x5)` | EA=`0x1004`; read 3 | x9=3; memory unchanged |
| `sw x8,8(x5)` | EA=`0x1008`; stored value is 10 | `M32[0x1008]=10`; x8 unchanged |

All five examples advance PC by four bytes. There is no implicit register update in the store. When reading a sequence rather than isolated instructions, use the updated state from the preceding executed instruction.

## 6. Labels, directives, data and comments

An assembly listing contains more than instructions. A directive tells the assembler how to organize or emit content; a label gives an address a name; a comment is ignored as executable content. These are not ISA instructions.

| Element | Meaning in our listings | Executes as an instruction? |
|---|---|---|
| `.text` | Select the code section for subsequent content | No |
| `.data` | Select the initialized data section | No |
| `.word 7, 3, 0` | Emit three 32-bit initialized values | No |
| `values:` | Name the address associated with this location | No |
| `skip:` | Name a control-flow target in the code section | No |
| `# explanation` | Comment | No |
| `lw x6,0(x5)` | Actual base instruction | Yes, if reached by the PC |

`.word` emits bytes, and those bytes can also be used to represent raw instruction encodings in other contexts. A `.word` in our `.data` section defines data, not an executed load. It does not initialize a register. The exact placement of sections, alignment padding and entry address depend on the assembler and execution environment; inspect the actual addresses rather than assuming `.data` or `.text` always starts at a particular constant.

### 6.1 Mandatory roadmap listing: read it without modifying it

```asm
.data
values: .word 7, 3, 0
.text
lw x6, 0(x5)       # x5 supplied as data base in lab
lw x7, 4(x5)
add x8, x6, x7
sw x8, 8(x5)
```

First identify the sections. `.data` precedes the initialized words, and `.text` precedes the four executable instructions. `values` names the beginning of the data region. The comment on the first load tells you about a prerequisite: x5 must already contain that data address. The label and directive do not arrange for x5 to contain B. If the initial register value is unknown, the trace cannot be completed reliably.

Let B=`0x1000` and P=`0x00000000` for a paper example, with x5=B. Initial memory holds the following values:

```text
Data addresses           Bytes in increasing address order       Word (decimal)
B+0 ... B+3              07 00 00 00                             7
B+4 ... B+7              03 00 00 00                             3
B+8 ... B+11             00 00 00 00                             0
```

The data payload occupies 3 × 4 = 12 bytes. The four explicit instructions occupy 4 × 4 = 16 bytes, excluding section padding and metadata. Do not add 12 to the instruction entry address just because `.data` occurs first in the source text. The sections have separately assigned locations.

### 6.2 Annotate each source line

| Source line | Classification | Input/output annotation |
|---|---|---|
| `.data` | Directive | Select data section |
| `values: .word 7, 3, 0` | Label + directive | Define initial words at B, B+4 and B+8 |
| `.text` | Directive | Select code section |
| `lw x6,0(x5)` plus comment | Instruction + comment | Read x5 and word B; write x6 |
| `lw x7,4(x5)` | Instruction | Read x5 and word B+4; write x7 |
| `add x8,x6,x7` | Instruction | Read x6 and x7; write x8 |
| `sw x8,8(x5)` | Instruction | Read x8 and x5; write word B+8 |

### 6.3 Trace the executed instructions

| Current PC | Instruction | Calculation or memory read | Register change | Memory change | Next PC |
|---|---|---|---|---|---|
| P+0 | `lw x6,0(x5)` | EA=B; read 7 | x6=7 | None | P+4 |
| P+4 | `lw x7,4(x5)` | EA=B+4; read 3 | x7=3 | None | P+8 |
| P+8 | `add x8,x6,x7` | 7+3=10 | x8=10 | None | P+12 |
| P+12 | `sw x8,8(x5)` | EA=B+8; write 10 | None | B+8=10 (word) | P+16 |

Stop after the fourth instruction completes. Final x6=7, x7=3, x8=10, x5=B and x0=0. The first two data words remain 7 and 3. The output word at B+8 is now 10, represented by bytes `0A 00 00 00`. All other registers are unchanged from their initial values. PC=P+16, which is `0x10` for the chosen illustrative P=0. No claim is made about what happens if the CPU continues beyond this boundary.

Static instruction count is 4 and dynamic count is also 4 in this straight-line fragment. The numerical final value 10 is not the same quantity as the byte address `0x1008` that identifies where it is stored.

### 6.4 Compare with machine-code and disassembly

For the explicit RV32I instructions, the following table shows the expected encoded words and their bytes. It is a comparison reference, not a screenshot of a simulator.

| PC offset | Source instruction | Machine-code word | Instruction bytes (low address first) | Possible equivalent printed operands |
|---|---|---|---|---|
| +0 | `lw x6,0(x5)` | `0x0002A303` | `03 A3 02 00` | `lw t1,0(t0)` |
| +4 | `lw x7,4(x5)` | `0x0042A383` | `83 A3 42 00` | `lw t2,4(t0)` |
| +8 | `add x8,x6,x7` | `0x00730433` | `33 04 73 00` | `add s0,t1,t2` |
| +12 | `sw x8,8(x5)` | `0x0082A423` | `23 A4 82 00` | `sw s0,8(t0)` |

Example: the first load uses opcode `0x03`, funct3=`010`, rs1=5, rd=6 and immediate=0. The 32-bit encoded word is `0×2^20 + 5×2^15 + 2×2^12 + 6×2^7 + 3 = 0x0002A303`. The bytes at ascending addresses are shown separately. The hardware's decoder extracts instruction fields; it never sees the comment or textual register spelling.

## 7. Pseudoinstructions and source-to-code counting

A pseudoinstruction is assembler shorthand. It is not necessarily a separate instruction encoding defined by the ISA. For example, under the selected base-only environment the canonical no-operation encoding can be written using the `nop` mnemonic or its explicit base form:

| Shorthand | Equivalent base form | Explanation |
|---|---|---|
| `nop` | `addi x0,x0,0` | No integer register or data-memory change; PC still advances |
| `mv x6,x7` | `addi x6,x7,0` | Copy the value from x7 to x6 |

Some shorthand can expand to more than one instruction. For example, loading a large constant may require a sequence rather than one instruction. This is a preview, not a programming exercise. With RV32I alone, `li x6,0x12345678` can be represented by `lui x6,0x12345` followed by `addi x6,x6,0x678`. The first forms `0x12345000` and the second adds `0x678` (1656), yielding `0x12345678`. LUI was introduced in lesson 05; no further encoding mastery is required here. Expansion depends on the value, ISA and assembler. Do not use such shorthand in required fixtures where a fixed instruction count is essential.

A disassembler may prefer the shorter notation `nop` or `mv` even when the source uses explicit `addi`. In that case, compare the encoded word and normalized operand roles instead of treating the spelling difference as a defect.

### 7.1 Static versus dynamic instruction count

- **Source lines:** human-readable text lines, including instructions, directives and comments.
- **Static instruction count:** number of encoded instructions in the defined code fragment after assembly. Do not count data bytes or section metadata as instructions.
- **Dynamic instruction count:** number of instructions actually completed along a particular execution path within the defined interval. For our exception-free sequential model, count one per executed instruction. Skipped instructions do not count; a taken branch itself does count.

In the base-only fixed-width fragments, code payload in bytes = static count × 4. This shortcut is not universal when instruction lengths vary or data/padding appears within a code section. Repeated execution can also make the dynamic count greater than the static count. Neither count by itself gives real CPU execution time; that is the next lesson.

## 8. Reading control flow: branch skips one instruction

Read the following supplied fragment. The final instruction is a normal store, and the exercise ends as soon as that store completes. This example uses explicit base instructions only.

```asm
addi x8, x6, 1
beq x7, x0, skip
addi x8, x8, 2
skip: sw x8, 8(x5)
```

Let P=`0x20`, x5=`0x1000`, x6=4, x7=0 initially, x8=0 and output word B+8=0. All other registers and memory remain unchanged unless stated. The static instruction addresses are P+0=`0x20`, P+4=`0x24`, P+8=`0x28` and P+12=`0x2C`. The branch is at P+4 and the label is at P+12, so its displacement is (P+12)−(P+4)=+8 bytes.

```text
P+0   addi x8,x6,1
          |
P+4   beq x7,x0,skip ------ equal (taken) --------+
          |                                      |
          | not equal                            |
P+8   addi x8,x8,2                               |
          |                                      |
P+12  skip: sw x8,8(x5) <------------------------+
          |
P+16  stop tracing (not an instruction here)
```

### 8.1 Variant A: equal, branch taken

| PC before | Operand reasoning | State change | PC after |
|---|---|---|---|
| `0x20` | x6+1=4+1 | x8=5 | `0x24` |
| `0x24` | x7=0 equals x0=0 | No register or data-memory change | `0x2C` |
| `0x2C` | EA=`0x1008`; x8=5 | `M32[0x1008]=5` | `0x30` |

Three instructions execute. The instruction at `0x28` is skipped. The store receives the result from the first addition, x8=5.

### 8.2 Variant B: unequal, branch not taken

Change only the initial x7 to 3. The source code and all instruction addresses remain identical.

| PC before | Operand reasoning | State change | PC after |
|---|---|---|---|
| `0x20` | x6+1=4+1 | x8=5 | `0x24` |
| `0x24` | x7=3 differs from x0=0 | No register or data-memory change | `0x28` |
| `0x28` | current x8+2=5+2 | x8=7 | `0x2C` |
| `0x2C` | EA=`0x1008`; x8=7 | `M32[0x1008]=7` | `0x30` |

Four instructions execute. In both variants the static code payload is 16 bytes, x5 and x6 are unchanged, x0 remains zero, the only data-memory write is the output word, and final PC is P+16. x7 retains its own initial value in each variant. No condition-code register is involved. This demonstrates why reading the listing from top to bottom without following control flow can give the wrong result.

## 9. Practical work: inspect a supplied listing in Ripes

### 9.1 Environment and safety

Use the same Ripes RV32 single-cycle model and base-only extension configuration as the module roadmap. Use an installed or approved educational instance; follow the module overview's safe-tooling policy if installation is needed. Ripes provides a source editor, assembled program viewer, register inspection and memory inspection. Labels and control names can vary by release. No administrator privileges, real host-memory accesses, network services or hardware experimentation are required. Do not run the fragments as native executable programs. If Ripes is unavailable, complete paper predictions and report observations as unavailable; the later required practical gate still needs appropriate actual evidence.

### 9.2 Guided activity: original listing

1. Open the module's approved Ripes environment. Record the version, RV32 single-cycle processor selection and extension configuration. Disable optional extensions, including compressed instructions, for this activity.
2. Paste the supplied listing in §6.1 without adding instructions. The aim is reading, not authoring. Resolve any unsupported syntax through the approved tool instructions rather than inventing a different program.
3. Inspect the assembled program viewer. Locate the four instructions and record their addresses and printed register names. Compare their instruction words or binary representation against §6.4, if your version exposes that representation. Record the actual displayed aliases, not the possible aliases from the example table.
4. Identify the address of `values` using the available symbol or data-memory view. Record it as B and confirm the three words at B, B+4 and B+8 are 7, 3 and 0. Identify the first instruction address as P. Do not assume the illustrative B or P.
5. Reset execution to the initial program state. Set x5=B using the simulator's register editing facility after reset, and confirm the initial PC and memory values. If your tool version cannot reliably initialize x5 or locate the data, stop and document the blocker rather than trace an invalid fixture. Record initial x6–x8 if they are relevant to your before/after worksheet.
6. Before stepping, independently write the four predicted PC transitions, register changes and memory update. Use the actual P and B from the simulator. Do not overwrite this prediction later.
7. Clock-step through the four instructions using the selected single-cycle model. Check completed architectural state rather than treating a highlighted wire or proposed writeback value as a completed write. Stop after the fourth instruction; do not continue into unplanned code.
8. Compare actual register values, word values and displayed instruction addresses with your predicted trace. Record discrepancies and identify the first divergence. A GUI may highlight the next instruction after a step; explicitly record whether a screenshot is pre-step or post-step.
9. Preserve a run record, initial and final evidence and any corrected worksheet in your existing learning evidence location; do not add new curriculum files. If no run occurred, mark the observation as unknown/unavailable, not a pass.

### 9.3 Evidence worksheet

Complete in [learning-notes.md](learning-notes.md). The following is a blank template, not an observed run.

| Field | Learner entry |
|---|---|
| Run ID, date, tool version and processor model | ___ |
| Extensions enabled/disabled | ___ |
| Actual program entry P and data base B | ___ |
| Initial x5, input words and output word | ___ |
| Source and actual disassembly (including aliases) | ___ |
| Predicted state and PC trace reference (D) | ___ |
| Actual observations and evidence reference (O), or U + reason | ___ |
| First discrepancy, correction and retest reference | ___ |
| Final word at B+8 and final PC | ___ |
| Learner mastery score and next action | Pending |

Use the module evidence classifications: S for source-supported statements, D for derived predictions, O for actual observed results backed by evidence, and U for unknown/unverified results. Record reference IDs and versions separately in the notebook/source register. Do not convert D to O merely because an answer key agrees. A tool that assembles a listing confirms encoding/layout, not CPU execution.

### 9.4 Troubleshooting

| Symptom | Check first | Safe resolution |
|---|---|---|
| Load reads an unexpected value | Initial x5 and actual address B | Reset, initialize x5, and confirm data memory before stepping |
| Addresses differ from worked example | Section placement and entry address | Translate by relative offsets P and B |
| Source and viewer names differ | Register ABI aliases or pseudoinstruction display | Normalize names and compare encodings |
| Output seems unchanged after store | Whether the instruction completed, memory view width/address | Check correct word and post-step state |
| Branch jumps to unexpected location | Condition inputs and encoded target | Compare current PC, displacement and target, not PC+4 |
| Unexpected instruction count | Model/extension selection, stop boundary, skipped path | Use base-only configuration and defined completed-instruction interval |

## 10. Independent practice — no assembly authoring

Attempt all tasks on paper before reading §12. Use the supplied code only.

### Exercise A — classify and annotate

```asm
# two inputs and one result
.data
inputs: .word 9, 2, 0
.text
lw t1, 0(t0)
lw t2, 4(t0)
sub s0, t1, t2
sw s0, 8(t0)
```

Classify each source line. Normalize the four instructions to x-register names. Assume x5=B, P=`0x40`, B=`0x2000`; predict each PC, destination change and memory effect, static code size, data payload size and dynamic instruction count. Stop immediately after the store.

### Exercise B — interpret without guessing

Given `lw x9,-4(x5)` with x5=`0x2008`, find the effective address and the register that is written. If the memory word at that address is not supplied, explain what can and cannot be predicted. Given `sw x9,-4(x5)` with the same base and unknown x9, state which architectural location would change if the store completes.

### Exercise C — compare equivalent notation

For each pair, decide whether the two forms represent the same base operation under the selected RV32I assumptions, and explain why.

| Pair | First form | Second form |
|---|---|---|
| 1 | `add x8,x6,x7` | `add s0,t1,t2` |
| 2 | `addi x0,x0,0` | `nop` |
| 3 | `sw x8,8(x5)` | `lw x8,8(x5)` |
| 4 | `addi x6,x7,0` | `mv t1,t2` |

### Exercise D — fresh six-line mastery listing

The following is exactly six source lines. There are four explicit base instructions. `done` is a label attached to the last instruction, not a separate instruction slot.

```asm
.text
# preserve or decrement the computed value
addi x9, x6, 2
bne x7, x0, done
addi x9, x9, -1
done: sw x9, 4(x5)
```

Assume P=`0x80`, x5=`0x3000`, x6=6, x7=5, x9=0 and `M32[0x3004]=0`. Answer these without consulting the key:

1. Annotate every source line, including the label, comment and directive. State all operand roles for each instruction.
2. Assign addresses to the four instructions. Calculate the signed branch displacement.
3. Predict the complete dynamic PC path, changed register values and word writes. Stop after the store. Give static count, code payload size, dynamic count and final PC.
4. Independently change the **initial x7 value on paper** to 0; do not alter the listing. Repeat the trace and explain the change in outcome.
5. Draw the branch arrows and describe why the branch is counted even when it skips another instruction. Identify all unchanged input registers and data locations.

### Exercise E — analyze a mistaken claim

A learner says: “There are seven lines in the original listing in §6.1, so the CPU executes seven instructions. The `.word` line loads three registers. The first operand of `sw` is the destination register. Because I saw a simulator's disassembly show `t1`, it must be a different register from x6.” Identify and correct every error. Explain which evidence is needed to distinguish prediction from actual execution.

## 11. Knowledge assessment

Explain these in your own words before checking the answers:

1. What is assembly language, and why does a disassembler not reproduce every source line?
2. How do mnemonic and opcode differ?
3. What does a label name, and why does it not add a clock cycle by itself?
4. What is the difference between a `.word` directive in `.data` and an `lw` instruction?
5. Why do `sw` and arithmetic instructions have different first-operand meanings?
6. What does `-4(x5)` mean? Is the offset measured in words?
7. How is a taken conditional branch's displacement interpreted in this ISA?
8. Why might the same instruction have different textual forms in disassembly?
9. Give two reasons source-line count and static instruction count can differ, and one reason static and dynamic instruction counts can differ.
10. Does a matching assembler output establish that a particular CPU executed the code correctly? Does a count of four instructions establish real execution time?

## 12. Answer keys and remediation

Only use these after making an independent attempt. A copied answer is not mastery evidence.

### 12.1 Independent practice answers

**Exercise A.** Line 1 is a comment; line 2 is a data-section directive; line 3 is a label and data-definition directive; line 4 is a text-section directive; lines 5–8 are instructions. t0=x5, t1=x6, t2=x7, s0=x8. The following trace results from the supplied state:

| PC | Normalized instruction | State change | Next PC |
|---|---|---|---|
| `0x40` | `lw x6,0(x5)` | x6=9 | `0x44` |
| `0x44` | `lw x7,4(x5)` | x7=2 | `0x48` |
| `0x48` | `sub x8,x6,x7` | x8=7 | `0x4C` |
| `0x4C` | `sw x8,8(x5)` | `M32[0x2008]=7` | `0x50` |

The static count and dynamic count are 4, code payload 16 bytes, data payload 12 bytes. Input words remain 9 and 2. x5 remains `0x2000` and x0 remains 0. Other registers and memory are unchanged except the destinations shown.

**Exercise B.** `0x2008−4=0x2004`. The load reads the word there into x9; its numerical value is unknown without initial memory information. The store writes the unknown contents of x9 to the word at `0x2004`, without updating x9. Both have next PC=old PC+4 when completed normally. Address and destination can be determined even when the operand value cannot.

**Exercise C.** Pairs 1, 2 and 4 are equivalent in the stated environment: the first uses register aliases; the second uses the canonical base NOP encoding; the fourth is the move shorthand with corresponding aliases. Pair 3 is not equivalent: the store reads x8 and writes memory, whereas the load reads memory and writes x8.

**Exercise D.** Line 1 selects the text section. Line 2 is a comment. Line 3 adds the immediate 2 to x6 and writes x9. Line 4 compares x7 and x0 and chooses a next PC. Line 5 reads x9, adds −1 and writes x9. Line 6 names a target and stores x9 to the word at x5+4. The first operand of the store is the data source; x5 is the base; 4 is the displacement. Addresses are `0x80`, `0x84`, `0x88`, `0x8C`. The branch displacement is `0x8C−0x84=8` bytes. Static count=4; code payload=16 bytes.

| Initial x7 | Executed PCs (hex) | x9 after first add | x9 after optional add | Final word at `0x3004` | Dynamic count | Final PC |
|---|---|---|---|---|---|---|
| 5 | 80, 84, 8C | 8 | 8 (skipped) | 8 | 3 | 90 |
| 0 | 80, 84, 88, 8C | 8 | 7 | 7 | 4 | 90 |

In variant A, the branch at `0x84` is taken because 5≠0. In variant B, it is not taken because 0=0. The branch itself executes in both. x0=0, x5=`0x3000`, x6=6 and x7 remains its own initial value. All non-output data memory is unchanged. A correct diagram has a direct taken arrow from the branch to the store and a fall-through path through the second `addi` to the store.

**Exercise E.** The original source has seven text lines but only four executable instructions; `.data`, `.text` and `.word` are assembler directives, not CPU instructions. The data definition initializes memory, not registers; the store reads x8 as its value source; t1 is the conventional name for x6. Actual evidence requires an identified simulator run, settings, initial and post-step state and a record of what was observed. The paper trace is D evidence, not O.

### 12.2 Knowledge assessment answers

1. Assembly is readable ISA-specific notation. A disassembler decodes machine code but may not recover comments, original labels, directives or original spellings.
2. A mnemonic names an operation in text; an opcode is an encoded field. Additional binary fields may distinguish operations sharing a major opcode.
3. A label associates a name with a location; it does not itself emit or execute an instruction.
4. `.word` emits initialized bytes during assembly. `lw` reads an existing memory word at execution time and writes a destination register, except that x0 remains zero.
5. Arithmetic normally has a destination first; `sw` instead has a source value first, followed by an address expression. Operand roles are defined by the instruction.
6. The address is the current value in x5 plus signed byte displacement −4; the unit is bytes.
7. Add the signed displacement to the branch's current PC if the comparison succeeds; otherwise choose PC+4.
8. Register aliases and assembler shorthand may be printed differently while representing the same encoding.
9. Directives/comments/labels may add no executable instruction, and pseudoinstructions may expand to multiple instructions. Conditional branches may skip instructions or control flow may repeat them.
10. No to both. Assembly verifies bytes, not execution; instruction count alone does not supply cycle count or frequency.

### 12.3 Remediation and fresh retest

| Error pattern | Review | Retest without looking at the key |
|---|---|---|
| Confuses register alias and actual register | §5.1 | Normalize `sub t2,t1,t0` |
| Treats the label as an instruction | §6 and §8 | Recompute static offsets in Exercise D at a different P |
| Confuses data value and address | §5.2 and lesson 07 | Read `lw x8,-4(x5)` with x5=`0x4004` and word at `0x4000` equal to 12 |
| Gets branch direction wrong | §8 | Repeat Exercise D with x7=1 and x6=10 |
| Thinks a store writes its first register | §5.2 and lesson 06 | Explain `sw x8,0(x5)` with x8=12 and x5=`0x4000` |

Retest check: first is `sub x7,x6,x5`; second has four instructions at offsets 0,4,8,12 independent of P; third reads 12 into x8; fourth takes the branch and stores 12, with three instructions; fifth stores 12 at `0x4000` and leaves x8 and x5 unchanged. Revisit using a different initial state if needed. Keep the original incorrect reasoning, the correction and the new result in the learning notebook.

## 13. Engineering relevance and trade-offs

Assembly provides precise information about register operations, addresses and control flow, but it is tied to an ISA and its toolchain conventions. It is more labor-intensive to read than a high-level expression. The same high-level computation can be translated into different valid instruction sequences, and identical instruction sequences can have different timing on different microarchitectures. Do not infer runtime performance solely from how many source lines you see.

| Engineering context | Why this foundation helps | Later depth |
|---|---|---|
| Software engineering | Interpret compiler-generated code and debugger context | Compiler/runtime and programming modules |
| Data engineering | Recognize address calculations and repeated memory accesses underlying buffer operations | Data layout and measurement |
| Backend/distributed systems | Separate local processor work from higher-level service behavior | Runtime, profiling and distributed systems |
| DevOps and SRE | Recognize architecture-specific binaries and unsupported instruction failures during diagnosis | Deployment compatibility and performance tools |
| ML and deep learning | Understand that high-level tensor operations ultimately invoke compiled implementation kernels | Numeric computing and accelerator modules |
| MLOps and AI infrastructure | Reason about architecture compatibility of native dependencies and inference binaries | Build systems, platform selection and benchmarks |

These connections do not require you to optimize assembly or implement an inference kernel now. For example, a CPU's displayed register value does not by itself reveal which stage is the bottleneck in a model-serving workload. The appropriate performance metrics and experimental methods follow later.

## 14. Mastery gate and notebook handoff

Record one independently written entry for this lesson in [learning-notes.md](learning-notes.md), §5.9: definition in your own words, annotated listing/branch diagram, one worked calculation, an independent attempt and corrected solution, a counterexample, evidence class and downstream application. Record actual simulator observations only when performed; otherwise record U and why. Do not paste the answer key as evidence of your own understanding.

| Core competency | Score 2 requires |
|---|---|
| Line classification | Correctly classify all six lines of a fresh supplied listing, including mixed label/instruction lines |
| Operand interpretation | Explain every register, immediate, address and branch operand in that listing without prompts |
| PC and control flow | Correctly calculate the displacement and dynamic PC path for both branch outcomes |
| State tracing | Correctly derive all changed register and memory values and identify unchanged inputs |
| Instruction counts | Correct static count, code size and dynamic count for both outcomes; distinguish source lines |
| Source/disassembly distinction | Explain alias equivalence, directives and at least one pseudoinstruction example |
| Evidence and safety | Separate derived from observed outcomes; use only approved synthetic simulator fixtures |

Use 0/1/2 for each competency. The gate requires all core competencies independently at 2 with clear evidence-integrity and safety checks; an average cannot compensate for a failed core skill. There is no assembly-writing test. Optional simulator inspection supports the lesson, but the module's later independent practical gate still requires genuine simulation evidence. If unable to reproduce the fresh six-line trace, remediate and reattempt before advancing.

## 15. Summary and next lesson

Assembly is a readable representation of ISA operations, not a universally portable programming notation. Read actual instructions, distinguish directives and labels, normalize aliases, interpret operands according to the mnemonic and follow the current PC. Record only state changes justified by execution semantics. Count the instructions in the assembled fragment separately from the instructions executed in a chosen path. These habits make instruction-level reasoning reproducible and prevent confusing source text with architectural behavior.

Next: [10 — Clock cycles, frequency, CPI and IPC](10-clock-cycles-frequency-cpi-and-ipc.md). Having learned to count executed instructions, you will study the separate quantities of cycles, clock frequency and execution time. Do not assume that instruction count alone predicts performance.
