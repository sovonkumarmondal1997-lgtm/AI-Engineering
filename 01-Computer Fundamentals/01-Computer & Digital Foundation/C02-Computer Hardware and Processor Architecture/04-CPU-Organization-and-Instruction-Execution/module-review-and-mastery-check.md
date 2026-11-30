# Module review and mastery check

**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Version:** 1.0 — instructional assessment reference  
**Learner status:** unassessed; all actual observations and scores must be supplied by the learner.

## 1. Purpose and admission

This is the exit assessment for this module, not a lesson, the Stage 0 capstone, a CPU design certification or a claim of professional readiness. It tests whether you can explain, calculate, predict, execute and verify independently. An answer you recognize after seeing a key is not yet proof that you can generate it independently. The practical assessment is a new fixture, not a repeat of the guided lab or an alternative to the assessed project.

Use the [module README](README.md) for the study sequence, [learning notes](learning-notes.md) for evidence and the [formative bank](practice-questions.md) for remediation. Complete the following admission checks before attempting the summative gate. Record evidence paths in your own authorized workspace, not by modifying curriculum files.

| Admission requirement | Evidence to inspect | Status |
|---|---|---|
| Readiness and all 16 lesson competencies | Initial diagnostic, all topic gates and any retests | Pending ___ |
| Formative remediation | 48 original competencies independently correct, fresh retest for any gaps | Pending ___ |
| Guided laboratory | [Fixture G and variation](Labs/01-trace-a-tiny-instruction-sequence-in-a-simulator-guided-lab.md), actual traces | Pending ___ |
| Independent laboratory | [Fixture I](Labs/02-independent-practice-and-evidence.md), actual traces and reset-separated repeat | Pending ___ |
| Project | [P1/P2 project](Projects/01-trace-a-tiny-instruction-sequence-in-a-simulator.md), report and reproducibility | Pending ___ |
| Project acceptance | [All twelve criteria at 2](Projects/project-acceptance-criteria.md), 24/24 and both vetoes clear | Pending ___ |
| Evidence and safety | [Lab setup](Labs/README.md), approved tool and workspace; traceable original attempts | Pending ___ |

If an earlier gate is pending, you may use this file for diagnosis, but do not claim a module pass. A paper trace is valuable when simulator access is blocked, but does not establish live practical competency.

### 1.1 Outcomes

You must independently distinguish stored-program and memory models; identify architecture-visible state, datapath and control; decode supplied machine words; predict memory, register and PC state; reason about execution time, pipelines, hazards, speculative work, parallelism and processor compatibility; and verify your predictions against actual simulator observations. Keep model assumptions and observations separate. Explain not just what the result is, but why it follows from the instruction and initial state.

### 1.2 Shared model and assessment conventions

- Use RV32I base integer ISA v2.1, XLEN=32, 32 integer registers, four-byte base instructions, no optional extensions, naturally aligned synthetic data words and little-endian data in the selected environment. x0 reads zero and discards writes. There are no general integer architectural status flags in RV32I. Contrast other ISAs only when explicitly asked.
- PC is the current instruction byte address. Ordinary next PC is PC+4; taken branch target is current PC plus sign-extended byte displacement. P denotes actual text entry; B denotes actual data base; offsets are bytes. R[xn] is an architectural register; M32[a] is a 32-bit data word. Arithmetic results are reduced modulo 2^32. A bit pattern is not intrinsically signed or unsigned.
- For timing, N is retired instructions and C cycles over the same interval. CPI=C/N when N>0; IPC=N/C when C>0. At constant frequency f, T=1/f and t=C/f. Do not treat Ripes animation as a hardware clock measurement.
- Pipeline questions use a five-stage, single-issue teaching model (IF, ID, EX, MEM, WB), with no unlisted penalties. Real implementations can differ. Completion and architectural retirement are distinct.
- Evidence labels: S=supplied fixture or specification, D=derived prediction, O=actual observation with context and evidence, U=unknown/unavailable with reason. A supplied key is never O. A dash means no relevant action; N/A means not applicable; neither denotes missing required evidence.

### 1.3 Assessment conduct and thresholds

1. Record your assessment date, attempt ID, prerequisites and permitted aids. Close notes and all solutions. For machine-code decoding only, you may use the bare instruction-format chart below or the corresponding chart in lesson 05 without worked examples. No answer-generating tool, worked key, copied trace or mentor hint during the independent attempt. Basic arithmetic may be checked after the written attempt.
2. Attempt all twenty knowledge questions. Preserve your original reasoning, intermediate values and assumptions before opening the key. Score a question correct only if all requested components are independently correct and justified. A partial answer is recorded for remediation, not counted as a correct question.
3. Complete fixture F prediction before reading its reference encodings or trace. Conduct the actual authorized Ripes run, document observed and expected state separately, and preserve discrepancies. Do not replace an observation with an expected answer.
4. Compare your work with the reference criteria, correct gaps, and retest independently on fresh questions or a fresh data-only case. Preserve the initial score; record retest evidence separately. A failed initial threshold or critical item requires a fresh independent knowledge assessment of equivalent coverage, not just changing the original mark.
5. Require at least 18 of 20 correct on an independent knowledge attempt, including every critical question **3–10, 12–14, 18–20**. All remaining missed competencies must be independently remediated. Require actual practical pass, accepted project and all mastery rows at 2 with both vetoes cleared. A high total cannot compensate for missing competence. Pending is not a pass or an awarded zero.

The 18/20 and critical-question thresholds are instructional criteria, not externally calibrated certification standards. The final decision applies only to this module. No actual learner grades are prefilled.

## 2. Compact assessment review (before the closed-note attempt)

Use this navigation map to identify a weak area before assessment, and later to remediate it. Do not use the map as a source of answers during the closed-note attempt. The sixteen lessons form a dependency chain: architecture/state → ISA and encoding → instruction state transitions → time and parallelism → compatibility. The lab and project are separate practical requirements.

| Lesson | Knowledge question(s) | Review focus |
|---|---|---|
| [01 — stored program concept and von neumann harvard architectures](01-stored-program-concept-and-von-neumann-harvard-architectures.md) | 1–2 | Stored instructions, shared/separate memory and address-space distinction |
| [02 — cpu datapath control unit and alu](02-cpu-datapath-control-unit-and-alu.md) | 1, 8–9 | Control, datapath, input selection and write enables |
| [03 — registers program counter instruction register and status flags](03-registers-program-counter-instruction-register-and-status-flags.md) | 3, 7, 9–10 | PC, register state, flags and fixed-width arithmetic |
| [04 — instruction set architecture versus microarchitecture](04-instruction-set-architecture-versus-microarchitecture.md) | 3, 20 | Architectural contract, implementation and ABI |
| [05 — opcodes operands and machine code](05-opcodes-operands-and-machine-code.md) | 4–6 | Four instruction formats, immediates and byte order |
| [06 — load store arithmetic logic and branch instructions](06-load-store-arithmetic-logic-and-branch-instructions.md) | 6–9 | Load/store, arithmetic and conditional control flow |
| [07 — memory addressing and addressing modes](07-memory-addressing-and-addressing-modes.md) | 5–6, 8, 19 | Effective addresses, offsets, alignment and capacity |
| [08 — fetch decode execute and writeback](08-fetch-decode-execute-and-writeback.md) | 8–9 | Functional fetch through state update |
| [09 — assembly language reading without writing programs](09-assembly-language-reading-without-writing-programs.md) | 11 | Directives, labels, instructions, dynamic path |
| [10 — clock cycles frequency cpi and ipc](10-clock-cycles-frequency-cpi-and-ipc.md) | 12 | Matching counts, clock units, execution time and throughput |
| [11 — instruction pipelining and hazards](11-instruction-pipelining-and-hazards.md) | 13–14 | Pipeline fill/drain, latency and hazards |
| [12 — branch prediction and speculative execution intuition](12-branch-prediction-and-speculative-execution-intuition.md) | 15 | Accuracy, penalties and wrong-path recovery |
| [13 — superscalar and out of order execution intuition](13-superscalar-and-out-of-order-execution-intuition.md) | 16 | True dependencies, issue and retirement |
| [14 — cores hardware threads and simultaneous multithreading](14-cores-hardware-threads-and-simultaneous-multithreading.md) | 17 | Physical cores, architectural contexts and sharing |
| [15 — x86 64 arm64 and risc v risc cisc intuition](15-x86-64-arm64-and-risc-v-risc-cisc-intuition.md) | 18, 20 | ISA families and encoding conventions |
| [16 — 32 bit 64 bit and instruction set compatibility](16-32-bit-64-bit-and-instruction-set-compatibility.md) | 19–20 | Widths, address capacity and deployment compatibility |

### 2.1 Architecture relationship diagram

```text
program in memory --> fetch / decode --> operand selection --> ALU / memory
        ^                 |                       |                |
        |                 +---- control ----------+----------------+
        |                                                          |
        +------ next PC <--- architectural state update <----------+
```

This is a functional teaching diagram, not a timing or circuit schematic. PC, register file and memory state provide the trace boundary. A load/store data address is distinct from the instruction-fetch address. Internal control signals are implementation details. A pipeline can overlap work without changing the specified architectural result.

### 2.2 Permitted format-only decoding reference

Bit 31 is the most significant bit. A field written `[hi:lo]` includes both ends. The field layout gives positions, not the mnemonic or the answer to an assessment question. For the opcode and function-field lookup, consult only the chart in [lesson 05](05-opcodes-operands-and-machine-code.md), not its examples.

| Format | [31:25] | [24:20] | [19:15] | [14:12] | [11:7] | [6:0] |
|---|---|---|---|---|---|---|
| R | funct7 | rs2 | rs1 | funct3 | rd | opcode |
| I (non-shift subset) | imm[11:5] | imm[4:0] | rs1 | funct3 | rd | opcode |
| S | imm[11:5] | rs2 | rs1 | funct3 | imm[4:0] | opcode |
| B | imm[12], imm[10:5] | rs2 | rs1 | funct3 | imm[4:1], imm[11] | opcode |

Reconstruct an I or S immediate as a signed 12-bit value. Reconstruct a B immediate in bit order `[12:1]`, append implicit bit 0=0, then sign-extend the resulting 13-bit displacement. Use the current PC as branch base. Do not shift the reconstructed byte offset a second time. This chart is not a complete ISA encoding table.

## 3. Fresh knowledge assessment (20 questions)

Attempt all questions with the solution sections closed. Critical items: 3–10, 12–14, 18–20. Record independent answers, not just an answer label. For question 4 the R/I/S/B chart is section 2.2 and lesson 05.

1. Explain how instructions stored in memory turn a register/ALU datapath into a programmable computer.
2. Contrast classic Harvard and unified memory; identify one design trade-off and a reason split caches are not enough to identify ISA-level memory spaces.
3. Explain ISA vs microarchitecture vs ABI with one example each, and why an architecture-visible register differs from an internal latch.
4. Decode `0x0002A303` using R/I/S/B chart: mnemonic, rd, rs1, immediate, opcode, funct3; give little-endian bytes.
5. Decode `0x0062A623`: instruction, base, source, offset, funct3; if x5=0x3000, give EA.
6. Decode `0x00040463` as a conditional branch; at PC=0x40, give target and fall-through, with x8=0 and x8=1 cases.
7. RV32I x6=0x80000000, x7=1; `sub x8,x6,x7`. Give low word, signed meaning and what flags/trap are or are not set by this arithmetic operation.
8. If x5=0x3000 and M32[0x3004]=0x11223344, trace `lw x7,4(x5)` through functional stages; give bytes, PC change and memory effect.
9. Explain what `addi x0,x7,1` does, and why an enabled write in a datapath does not necessarily change architectural state.
10. Distinguish x86 RFLAGS, A64 NZCV and RV32I integer comparisons. Explain why a simulated ALU zero wire is not a saved status flag.
11. Identify which of `.text`, `loop:`, `addi x6,x6,1` and a comment actually executes; why static and retired counts may differ.
12. N=360 million, C=540 million, f=3 GHz. Compute CPI, IPC, period, time and instruction throughput.
13. A five-stage single-issue pipeline has 8 independent instructions. Add two stipulated, non-overlapping stall cycles. Compute cycles and CPI including fill/drain. Distinguish latency and throughput.
14. Give an example of each structural, RAW and control hazard; explain why forwarding cannot make a value ready before it exists.
15. 50 branches, 40 correct, miss penalty 3 cycles. Compute accuracy, misses and penalty; explain wrong-path state recovery.
16. A stalled load feeds a dependent add and a later independent XOR. Explain which may execute earlier in an OoO design and the retirement constraint.
17. 3 cores with 2 hardware contexts, 2 with one. Count cores/contexts and explain why speedup is not determined by counts.
18. Explain RISC/CISC intuition and compare x86-64, AArch64 and RV64I instruction widths/extension considerations.
19. Calculate hypothetical 20-bit byte-address space and distinguish pointer ABI, register width and actual RAM capacity.
20. A 64-bit Linux executable uses x86 instructions not supported by an arm64 CPU. Give a safe compatibility decision and two alternative paths; explain why a 64-bit label is insufficient.

### 3.1 Knowledge attempt record

Record the original attempt, then mark it only after the answers are saved. Use a local worksheet, preserving the old answer when correcting it. For each item include the actual answer and reasoning (or a file pointer), every requested component, correctness and any gap. The blank grid is not an awarded grade.

| Question | Critical? | Original answer/evidence ref | Correct? | Gap / fresh retest ref |
|---|---|---|---|---|
| 1 | No | ___ | Pending | ___ |
| 2 | No | ___ | Pending | ___ |
| 3 | Yes | ___ | Pending | ___ |
| 4 | Yes | ___ | Pending | ___ |
| 5 | Yes | ___ | Pending | ___ |
| 6 | Yes | ___ | Pending | ___ |
| 7 | Yes | ___ | Pending | ___ |
| 8 | Yes | ___ | Pending | ___ |
| 9 | Yes | ___ | Pending | ___ |
| 10 | Yes | ___ | Pending | ___ |
| 11 | No | ___ | Pending | ___ |
| 12 | Yes | ___ | Pending | ___ |
| 13 | Yes | ___ | Pending | ___ |
| 14 | Yes | ___ | Pending | ___ |
| 15 | No | ___ | Pending | ___ |
| 16 | No | ___ | Pending | ___ |
| 17 | No | ___ | Pending | ___ |
| 18 | Yes | ___ | Pending | ___ |
| 19 | Yes | ___ | Pending | ___ |
| 20 | Yes | ___ | Pending | ___ |


- Attempt ID/date: ___; independent conditions met: ___; correct ___/20; critical items independently correct ___/14; all missed competencies remediated: ___; reviewer/self-review evidence: ___; decision: Pending ___ .
- If the knowledge threshold or critical-item rule is missed, record that failure, remediate and take a fresh equivalent independent assessment. Do not count a correction copied from a key as a correct first attempt.

## 4. Fresh practical assessment F — independent task

Complete the theory gate and admission checks. This is a supplied RV32I program, not an assembly-writing assignment. Use the approved Ripes v2.3.0 or later RV32 single-cycle processor, optional extensions disabled, and the seven-step setup in [Labs/README.md](Labs/README.md). Use only synthetic simulator memory. Do not execute an ELF on the host, access physical memory or devices, change firmware or system settings, or install unapproved dependencies. Stop and document any trap, unsupported instruction, out-of-range address or mismatched initial state. No external service or paid compute is required.

### 4.1 Supplied listing (S)

```asm
.data
values: .word -1, 1, 123
.text
lw x6, 0(x5)
lw x7, 4(x5)
add x8, x6, x7
bne x8, x0, nonzero
addi x9, x0, 6
nonzero:
addi x10, x8, -1
sw x10, 8(x5)
lw x11, 8(x5)
stop:
addi x0, x0, 0
```

The supplied data are three 32-bit words: signed -1, 1 and 123. The first word's bits are `0xFFFFFFFF`. `values` is the first data object. No other memory locations are intended targets. There is a single conditional branch, a store and a readback. This is a new combination of the previously learned instruction categories, not an opportunity to modify the listing to obtain a desired result.

### 4.2 Independent deliverables and run contract

Use a fresh authorized session. Record the actual version/build, release source, host OS/architecture, exact processor model, disabled extensions, run date and your workspace evidence identifiers. Find the actual text address P and aligned data base B; confirm each four-byte word and its byte order. Do not assume an address from a previous run. Set x5=B, x6–x12=0 and confirm x0=0 and PC=P. Other registers may have tool defaults; record them if needed for invariants. Reapply initialization after reset. If the memory reset does not restore the initial words, reload and verify the original listing. If the `.word` comma list is unsupported, only use separate equivalent directives after verifying the data and documenting the adaptation.

Before executing a single instruction, save an independent prediction. Record the following without using section 7 or the simulator's decoded answer as a substitute for your manual work:

1. Determine all static offsets, the `nonzero` and `stop` offsets, all instruction classes, operands, and memory accesses. Compare assembly/disassembly and word count only after recording your prediction. Decode any two words manually including BNE; for a word not yet known, obtain the raw word from the program view without copying decoded operands. If the word is unavailable, mark the live decoding verification pending.
2. Interpret each input and relevant result in hexadecimal, signed decimal and unsigned decimal. Derive effective addresses, final bytes, expected complete register/memory/PC trace and static/dynamic instruction counts. Predict the comparison operands, target, fall-through and which instructions execute or are skipped. Derive the expected final state using a separate direct calculation, not just copying a trace.
3. Save the prediction with timestamp/order. Verify the original listing, actual instruction words, initialized memory and registers against the independent prediction before starting. Use one manual clock step per instruction in the admitted single-cycle model; confirm actual completion. Stop at the `stop` label **before executing** `addi x0, x0, 0`. The marker is not a halt. At most eight relevant steps are permitted for this acyclic listing; if the boundary is not reached, stop and investigate. Never auto-run past the marker.
4. For each executed instruction record pre-PC, word, operands, effective address if applicable, register/memory update or hold, branch outcome and post-PC. Keep D and O separate. Show x0 unchanged, x5=B, x12 unchanged, input memory unchanged, only intended output word written, and non-target state unchanged. Distinguish an executed zero write from an instruction skipped by a branch. Record N/A for RV32I integer flags.
5. Capture at least initial, branch, store and final state evidence (screenshots or equivalent actual state capture). Include the PC, relevant register and memory values in the evidence set; crop/redact personal details without altering numerical evidence, and note redaction. Keep the original listing, prediction, run manifest, static word comparison, trace and correction log. Verify all three final words and their little-endian bytes, the dynamic count and the sentinel-before-execution boundary.
6. Explain the modular sum and immediate decrement, the BNE decision without flags, load/store effective addresses and the relation between x10, stored data and readback. Calculate ideal CPI/IPC from the manually counted path and report actual raw counter deltas if available, with the measurement interval. If counters differ, do not overwrite them; explain or mark unresolved. No physical clock frequency or host-performance inference is permitted.
7. If the actual result differs, identify the first divergent state, preserve the original observation and determine whether the prediction, initialization, model, assembly or observation is wrong. Apply a documented correction, reset, verify initialization and retest. If access is unavailable, mark O as U with reason, leave practical gate pending and complete the theoretical prediction only. A fresh reviewer-selected data-only case (or the supplied remediation case) must be predicted independently before opening its key.

### 4.3 Blank evidence worksheets

Copy these templates into your workspace. Do not edit the curriculum or fabricate rows to represent a run that did not happen. These are proposed evidence names, not additions to the curriculum tree.

| Run manifest field | Actual value / evidence |
|---|---|
| Run ID, attempt ID, date and version | ___ |
| Release source and host OS/ISA | ___ |
| Processor model, extensions and reset behavior | ___ |
| Listing identity and input words | ___ |
| P, B, initial PC, x0, x5, x6–x12 | ___ |
| Initial three data words/bytes, alignment | ___ |
| Static count, stop offset and execution bound | ___ |
| Prediction saved before run? | ___ |
| Evidence index and discrepancies | ___ |

| Decode item | Raw word | Format | Fields / reconstructed immediate | Mnemonic and operands | Bytes | Evidence |
|---|---|---|---|---|---|---|
| BNE | ___ | ___ | ___ | ___ | ___ | ___ |
| Other | ___ | ___ | ___ | ___ | ___ | ___ |

| Step | PC before D/O | Word D/O | Operands / EA | Register/memory D | Register/memory O | Branch and next PC D/O | Match and evidence |
|---|---|---|---|---|---|---|---|
| 1 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 2 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 3 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 4 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 5 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 6 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 7 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |
| 8 | ___ | ___ | ___ | ___ | ___ | ___ | ___ |


Use only the rows corresponding to actual executed instructions; explicitly record any skipped static offset separately. Never turn an unused row into an invented step.

| Final invariant | Predicted (D) | Observed (O or U) | Match / evidence |
|---|---|---|---|
| PC at unexecuted marker | ___ | ___ | ___ |
| x0, x5, x6–x12 | ___ | ___ | ___ |
| Other registers unchanged | ___ | ___ | ___ |
| All three words and byte order | ___ | ___ | ___ |
| Only intended output word changed | ___ | ___ | ___ |
| Branch, skipped writes, dynamic PC path | ___ | ___ | ___ |
| Dynamic count, cycle/retired counter interval | ___ | ___ | ___ |

| Evidence ID | Run/step | What it shows | File or capture ref | Class | Limitation |
|---|---|---|---|---|---|
| Initial | ___ | Initial PC/registers/data | ___ | ___ | ___ |
| Branch | ___ | Comparison and next PC | ___ | ___ | ___ |
| Store | ___ | Before/after memory | ___ | ___ | ___ |
| Final | ___ | Complete final state and boundary | ___ | ___ | ___ |

| First divergence | Prediction | Actual | Hypothesis and test | Correction | Fresh retest / result |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

Record a counter delta only for the same start/end interval, with the simulator's counter definitions. Ideal single-cycle CPI=IPC=1 if exactly one instruction retires per counted cycle. A zero-cycle denominator or an unavailable counter is not a reason to invent a ratio.

### 4.4 Practical pass conditions

| Required competency | Independent evidence required for 2 | Status |
|---|---|---|
| Correct independent prediction | Saved prediction, all expected PC/state rows and direct final calculation | Pending |
| Instruction decoding | Two manual decodes including BNE; verified fields, signed displacement and bytes | Pending |
| Initial state and static layout | Observed P/B, initialized data/registers, raw words and offsets | Pending |
| Actual trace and branch | Every expected/observed step verified; correct branch operands and path | Pending |
| Memory and invariants | Correct store/readback, little-endian bytes, x0/base/input/other-state invariants | Pending |
| Explanation and count | Correct wraparound, branch semantics, dynamic count and bounded timing interpretation | Pending |
| Evidence and discrepancy handling | Actual evidence set, run manifest, original attempts and corrected retest if needed | Pending |

Every condition must be independently correct, no unresolved required discrepancy and both vetoes clear. This expanded checklist is diagnostic; it does not replace the original practical gate with a new averaging scheme. A paper-only solution does not pass the practical gate. A successful prior G/I or project run does not substitute for F. See section 8 for the exit decision.

## 5. Stop here until your independent attempts are saved

Sections 6 and 7 contain reference answers. They are not part of the allowed closed-note materials. If you have accidentally seen them before an independent attempt, record that fact and ask the reviewer to use a fresh equivalent set or data-only case. Preserve assessment independence; do not claim recognition as mastery.

## 6. Knowledge key (after attempting)

The original concise key follows. An answer must cover all requested parts; the review notes below expand the reasoning without creating extra scoring points.

| # | Answer and review focus |
|---|---|
| 1 | PC, fetch/decode, operands, controlled computation/memory and next-state updates; new stored sequence changes behavior without rewiring. |
| 2 | Shared vs separate memories/paths; contention vs complexity; split-cache unified address space possible. |
| 3 | ISA opcode semantics/architectural registers; implementation pipeline/physical registers; ABI calling convention; IR may be internal only. |
| 4 | `lw x6,0(x5)`, rd=6, rs1=5, imm=0, opcode=0x03, funct3=010; bytes `03 A3 02 00`. |
| 5 | `sw x6,12(x5)`, rs2=6, rs1=5, imm=12, funct3=010, EA=0x300C. |
| 6 | `beq x8,x0,+8`; target 0x48, fall-through 0x44; x8=0 taken, x8=1 not taken. |
| 7 | 0x7FFFFFFF=2,147,483,647 signed; mathematical signed underflow from −2,147,483,648−1, modular result; no base RV32I integer overflow trap/general condition flags. |
| 8 | Fetch instruction, decode base/offset/dest, calculate 0x3004, read, x7=0x11223344, bytes `44 33 22 11`; PC+4, memory unchanged. |
| 9 | x0 remains zero; result discarded regardless of computation. |
| 10 | x86 condition codes in RFLAGS; A64 NZCV with flag-setting instructions; RV32I branches compare registers directly; transient internal signal not architectural state. |
| 11 | Only ADDI executes; directive/label/comment not instructions; branches/loops and assembler expansion change dynamic count. |
| 12 | CPI=1.5, IPC=2/3, period≈0.333 ns, t=0.18 s; throughput=2×10^9 instructions/s for stated interval. |
| 13 | 5+8−1+2=14 cycles, CPI=14/8=1.75; overlap can raise throughput without shortening each instruction's latency. |
| 14 | single shared port conflict; load-use RAW; unresolved branch; forwarding transports available data only. |
| 15 | 40/50=80%, 10 misses, 30 cycles; invalidate wrong-path work and redirect, no wrong architectural commit. |
| 16 | Independent XOR may execute while load pending; dependent add waits, typical precise OoO cores retire in order. |
| 17 | 5 cores, 8 contexts; shared resources/OS/workload affect speed. |
| 18 | x86 variable up to 15 bytes, A64 fixed 32, RV64I base fixed 32; extensions may add encodings, including C; philosophy does not establish speed. |
| 19 | 2^20 bytes=1 MiB theoretical; pointer size ABI-dependent, actual mapped/physical capacity implementation/OS-dependent. |
| 20 | Not native; supported translation/emulation or rebuild/get arm64 artifact with appropriate ABI, extensions and dependencies; width alone is insufficient. |

### 6.1 Review and reasoning for critical and quantitative items

- **1–3:** A stored instruction determines what the datapath does through fetch and decode; the control unit chooses operand, operation, memory and next-PC actions. Shared memory paths can contend; separate paths may improve concurrency but add organization and hardware complexity. Split instruction/data caches can serve a unified address space. An ISA specifies software-visible behavior; the pipeline, physical registers and IR are implementation choices; ABI governs binary-level conventions such as calling conventions. An internal latch is not necessarily software-addressable.
- **4:** For `0x0002A303`, opcode bits `[6:0]` give 0x03, destination bits `[11:7]` give 6, funct3=010, base bits `[19:15]` give 5, immediate `[31:20]` is zero. The little-endian byte sequence is `03 A3 02 00`. The instruction reads a word, then writes x6; the data word is not the instruction word.
- **5:** For `0x0062A623`, the S immediate consists of high bits zero and low bits 12. rs2=6, rs1=5, funct3=010, opcode=0x23. The effective address is 0x3000+0x000C=0x300C. A store has no rd field and does not write x6. No assumptions about an actual memory map are made in the paper problem.
- **6:** `0x00040463` has opcode 0x63, funct3=000, rs1=8, rs2=0, branch displacement +8 bytes. At PC=0x40, target=0x48 and fall-through=0x44. x8 equal to x0 selects the target; unequal selects fall-through. Never add the offset to PC+4.
- **7:** Low 32 bits of 0x80000000−1 are 0x7FFFFFFF. Signed mathematical result −2,147,483,649 is outside the signed 32-bit range; the resulting signed interpretation is +2,147,483,647. This is a modular arithmetic result, not a base integer overflow trap or an architectural flags update.
- **8–10:** Load uses x5+4 as effective address, reads the word without modifying memory and writes x7. Data bytes at increasing addresses are `44 33 22 11`. PC advances by 4. An attempted x0 destination discards the result even if internal write-enable is asserted. x86 RFLAGS and A64 NZCV are architectural state with instruction-specific update behavior; RV32I branch comparisons directly use operands. An ALU zero wire may aid control but is not a saved flag.
- **11:** Directives, labels and comments do not execute as instructions. Assembler expansion can change static words relative to source lines; branches and loops change retired counts relative to assembled static words. Do not count the stop marker just because it appears in a listing.
- **12:** N=360×10^6, C=540×10^6, f=3×10^9 cycles/s. CPI=540/360=1.5 cycles/instruction; IPC=360/540=2/3 instruction/cycle. T=1/f=1/3 ns; t=C/f=0.18 s. Throughput=N/t=2×10^9 instructions/s. These ratios refer to the same interval and constant clock; they are not measured host performance.
- **13:** Ideal k+n−1=5+8−1=12 cycles; two stipulated non-overlapping stalls bring total to 14. CPI=14/8=1.75; IPC=8/14=4/7. Pipeline overlap permits more completed instructions per interval without requiring a single instruction's latency to decrease. No additional penalty may be inferred without a model.
- **14–16:** Structural hazard: fetch and a load competing for one port. RAW: a consumer needs a load result before it exists. Control: the next PC is unresolved. Forwarding transports an already available value; it cannot create data. 40/50=0.8=80%, misses=10, additional cycles=30 under the stipulated penalty model. Wrong-path architectural writes must not commit; internal effects may remain. Independent XOR may execute while the load waits if resources allow; the dependent ADD must wait. Precise OoO designs commonly retire in order, distinct from execution completion.
- **17–18:** 3×2+2×1=8 contexts across 5 cores. Hardware contexts may share resources; workloads and scheduling constrain throughput. x86 variable-length encodings extend to 15 bytes, A64 encodings are 32 bits, RV64I base encodings are 32 bits, with optional compressed encodings where supported. Historical RISC/CISC style alone cannot establish performance or energy efficiency.
- **19–20:** 2^20 distinct byte addresses =1,048,576 bytes=1 MiB in a hypothetical full flat byte-address space. ABI determines pointer width; actual mapped and physical capacity depend on implementation and OS. A Linux x86-64 binary is not native on Arm64. Use an authorized supported translator/emulator or obtain/rebuild the proper Arm64 artifact, checking ABI, extensions, dependencies and runtime. A container alone is not a translator; a width label does not imply matching ISA.

## 7. Practical reference key F (after prediction)

The following static table is a reference for assembly verification. The expected trace is derived from the specified model and initial state; none of these values represents a live observation. P/B must be obtained from the actual learner run. The source listing is unchanged.

| PC offset | Supplied instruction | Expected word | Little-endian bytes |
|---:|---|---|---|
| 0 | `lw x6, 0(x5)` | `0x0002A303` | `03 A3 02 00` |
| 4 | `lw x7, 4(x5)` | `0x0042A383` | `83 A3 42 00` |
| 8 | `add x8, x6, x7` | `0x00730433` | `33 04 73 00` |
| 12 | `bne x8, x0, nonzero` | `0x00041463` | `63 14 04 00` |
| 16 | `addi x9, x0, 6` | `0x00600493` | `93 04 60 00` |
| 20 | `addi x10, x8, -1`; nonzero | `0xFFF40513` | `13 05 F4 FF` |
| 24 | `sw x10, 8(x5)` | `0x00A2A423` | `23 A4 A2 00` |
| 28 | `lw x11, 8(x5)` | `0x0082A583` | `83 A5 82 00` |
| 32 | `addi x0, x0, 0`; stop | `0x00000013` | `13 00 00 00` |

| Step | PC before (P+) | Instruction | Inputs / EA | Register write or hold | Data memory | Branch | PC after (P+) |
|---:|---:|---|---|---|---|---|---:|
| 1 | 0 | `lw x6, 0(x5)` | EA=B+0 | x6: 0x00000000 → 0xFFFFFFFF | read B+0: 0xFFFFFFFF | — | 4 |
| 2 | 4 | `lw x7, 4(x5)` | EA=B+4 | x7: 0x00000000 → 0x00000001 | read B+4: 0x00000001 | — | 8 |
| 3 | 8 | `add x8, x6, x7` | 0xFFFFFFFF, 0x00000001 | x8: 0x00000000 → 0x00000000 | — | — | 12 |
| 4 | 12 | `bne x8, x0, nonzero` | 0x00000000, 0x00000000 | — | — | N, target P+20 | 16 |
| 5 | 16 | `addi x9, x0, 6` | 0x00000000, 6 | x9: 0x00000000 → 0x00000006 | — | — | 20 |
| 6 | 20 | `addi x10, x8, -1` | 0x00000000, -1 | x10: 0x00000000 → 0xFFFFFFFF | — | — | 24 |
| 7 | 24 | `sw x10, 8(x5)` | EA=B+8, 0xFFFFFFFF | — | write B+8: 0x0000007B → 0xFFFFFFFF | — | 28 |
| 8 | 28 | `lw x11, 8(x5)` | EA=B+8 | x11: 0x00000000 → 0xFFFFFFFF | read B+8: 0xFFFFFFFF | — | 32 |

Expected final state: x0=0x00000000, x6=0xFFFFFFFF, x7=0x00000001, x8=0x00000000, x9=0x00000006, x10=0xFFFFFFFF, x11=0xFFFFFFFF, x12=0x00000000. x5=B; other registers unchanged. M32[B+0]=0xFFFFFFFF, M32[B+4]=0x00000001, M32[B+8]=0xFFFFFFFF. PC=P+32; 8 instructions executed before stop. Flags N/A.

### 7.1 Manual decode and numerical cross-checks

| Item | Derived reference |
|---|---|
| BNE word | `0x00041463` = `00000000000001000001010001100011` |
| BNE fields | opcode=0x63, funct3=001, rs1=8, rs2=0, imm[12]=0, imm[10:5]=0, imm[4:1]=4, imm[11]=0 |
| BNE displacement | 4×2=8 bytes; at P+12 target P+20, fall-through P+16 |
| Other example, ADD | `0x00730433`, opcode=0x33, funct3=000, funct7=0, rd=8, rs1=6, rs2=7 |
| Signed and unsigned x6 | -1 / 4,294,967,295; same `0xFFFFFFFF` bits |
| x8 modular sum | (4,294,967,295+1) mod 2^32=0 |
| x10 decrement | (0−1) mod 2^32=4,294,967,295 = signed -1 |
| Output overwrite | 123 (`0x0000007B`) → `0xFFFFFFFF`; readback equals x10 |
| Path | P+0,4,8,12,16,20,24,28; stop at P+32 without executing marker |
| Static and dynamic counts | 9 static words (36 text bytes), 8 executed instructions |
| Ideal counts | N=C=8 under stipulated single-cycle counting boundary, CPI=IPC=1 |

| Data word address | Initial bytes in increasing address order | Expected final bytes |
|---|---|---|
| B+0 | FF FF FF FF | FF FF FF FF |
| B+4 | 01 00 00 00 | 01 00 00 00 |
| B+8 | 7B 00 00 00 | FF FF FF FF |

An executed write can leave the same register bit pattern: the ADD writes zero to an initially zero x8. The BNE reads x8 and x0, which are equal, so the branch is not taken. The ADDI at P+16 therefore executes. The next ADDI produces all ones by fixed-width modular arithmetic, then SW writes that word at B+8. LW retrieves it into x11. x0 does not change; no base RV32I general integer flags exist.

### 7.2 Fresh remediation case (reviewer key)

Only after the first independent attempt and remediation, use a fresh reviewer-selected data pair. The roadmap supplies `[-1,2,123]` as a retest option. Change only the second data word; keep all instruction bytes and initial register rules unchanged. If you have already read these answers, the reviewer must select a different data pair. Retest predictions and observations must be recorded independently. Do not treat the following values as observed evidence.

| Step | PC before (P+) | Predicted state delta / branch | PC after (P+) |
|---:|---:|---|---:|
| 1 | 0 | x6=0xFFFFFFFF; read B+0 | 4 |
| 2 | 4 | x7=0x00000002; read B+4 | 8 |
| 3 | 8 | x8=0x00000001 | 12 |
| 4 | 12 | BNE taken; x8 differs from x0 | 20 |
| 5 | 20 | x10=0x00000000 | 24 |
| 6 | 24 | M32[B+8]: 0x0000007B → 0x00000000 | 28 |
| 7 | 28 | x11=0x00000000; read B+8 | 32 |

The skipped offset is P+16; x9 stays zero without executing its write. Final x0=0, x5=B, x6=0xFFFFFFFF, x7=2, x8=1, x9=0, x10=0, x11=0, x12=0. Data words are `[0xFFFFFFFF,0x00000002,0x00000000]`; bytes at B+8 are `00 00 00 00`. Stop before sentinel at P+32. Seven dynamic instructions; nine static words. Under the same ideal one-instruction-per-cycle count boundary CPI=IPC=1. All other invariants and evidence requirements remain in force.

## 8. Mastery tracker and module exit decision

Use the original competency tracker below. Score 0 for unable/incorrect, 1 for partial/guided, 2 for independently correct with reasoning and appropriate evidence. Pending means no adequate assessment evidence. The project has its own 12-criterion scoring contract; the project row cannot reach 2 unless all twelve are at 2. Safety and evidence integrity are independent vetoes, not scores.

| Competency | Required evidence for 2 | Score (not yet assessed) |
|---|---|---|
| Stored-program and memory organization | 01 diagrams and fresh explanation | ___ |
| CPU datapath and control | 02 path and control table; project diagram | ___ |
| Registers/PC/IR/flags | 03 state trace and cross-ISA distinction | ___ |
| ISA vs implementation/ABI | 04 classifications and compatibility reasoning | ___ |
| Instruction fields and machine code | 05 four-format decoding and correct bytes | ___ |
| Instruction categories | 06 fresh register/memory/branch trace | ___ |
| Addressing | 07 signed offsets, EA, alignment and endianness | ___ |
| Functional execution | 08 fetch/decode/execute/memory/writeback narrative | ___ |
| Assembly reading | 09 fresh listing interpreted without writing code | ___ |
| Performance math | 10 independent units, CPI/IPC/time calculations | ___ |
| Pipelines and hazards | 11 schedules and hazard diagnosis | ___ |
| Prediction and speculation | 12 fresh penalty example and recovery explanation | ___ |
| Multiple issue and OoO | 13 dependency graph and completion/retirement | ___ |
| Cores and SMT | 14 context calculation and shared-resource reasoning | ___ |
| ISA families | 15 comparison and correct caveats | ___ |
| Width and compatibility | 16 capacity and platform decisions | ___ |
| Guided and independent simulation | G, G variant and I actual trace/evidence with repeat | ___ |
| Assessed project | All 12 criteria at 2, actual traces and reproducibility | ___ |
| Knowledge assessment | 18/20 threshold, critical items correct and all remediated | ___ |
| Fresh practical assessment | F actual simulation and independent verification | ___ |
| Safety and evidence integrity | Both independent vetoes cleared | Pass/Fail/Pending ___ |

### 8.1 Evidence and retest register

For every competency above, use a row in your own record. Record the original date and score separately from the corrected attempt; retain links to both. A retest must be a different example, not reproduction of the key. A score 2 requires an explanation of the assumptions and reasoning, not merely the right value.

| Competency / question | Date / initial evidence | Score or pending | Specific gap | Lesson revisited / correction | Fresh retest date and evidence | Final score |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

### 8.2 Decision procedure (noncompensatory)

```text
Admission and formative remediation complete?
  no/pending -> address prerequisite; exit pending
  yes -> knowledge threshold + all critical correct + all remediated?
           no/pending -> fresh independent assessment after correction
           yes -> actual lab evidence + accepted project + actual F pass?
                    no/pending -> correct or obtain approved simulator access
                    yes -> every core mastery row independently at 2?
                             no/pending -> targeted remediation and retest
                             yes -> safety AND evidence-integrity vetoes clear?
                                      no/pending -> resolve veto, reassess
                                      yes -> module exit accepted
```

A knowledge result of 19/20 with a missed critical item is not enough. An 18/20 result with all critical items correct still needs remediation for the remaining two missed competencies. A 20/20 knowledge score cannot compensate for missing actual F evidence. A perfect project score does not compensate for an unresolved veto. The 20 core competency rows have a maximum numerical total of 40, but the sum is informational only; each row must be 2. This document does not record a passed assessment for anyone.

| Gate | Required | Learner status / evidence |
|---|---|---|
| Entry and formative | All prerequisites and remediation completed | Pending ___ |
| Knowledge | ≥18/20, all 14 critical questions correct, all missed competencies independently remediated | Pending ___ |
| Guided and independent lab | G, G variant, I actual evidence and required repeat | Pending ___ |
| Assessed project | 12/12 criteria at 2, 24/24, both project vetoes cleared | Pending ___ |
| Fresh practical | F actual complete trace, decodes, invariants and independent explanation | Pending ___ |
| All core mastery rows | 20/20 at score 2 | Pending ___ |
| Safety veto | Pass independently | Pending ___ |
| Evidence-integrity veto | Pass independently | Pending ___ |
| Overall decision | Accept only if all gates satisfied | Pending ___ |

If unsafe activity occurred, stop and document it. Do not use unsafe evidence to award a pass. Correct the condition and re-establish a safe, authorized environment before a new assessment. If evidence is fabricated, missing, mislabeled or altered, preserve the discrepancy, discard the invalid claim and obtain valid independent evidence. A blocker is not proof of failure in the underlying theory, but leaves the necessary gate pending. Do not compensate either veto with a score.

## 9. Handoff and module completion

Only after the module exit gate is accepted, assemble a handoff package: accepted project report, static decoding worksheet, actual run manifests, final mastery tracker, performance calculation worksheet, actual F evidence and correction/retest log. Include actual versus derived distinctions, measurement assumptions, unresolved limitations (if any) and dates. No personal or sensitive host data should be included. Keep the files in the user-owned workspace.

The next module is `05-Memory-Architecture-and-Hierarchy/`. Reuse the CPU load/store trace, register-versus-memory distinction, effective addresses, datapath and pipeline-stall reasoning. The next module owns SRAM/DRAM, locality, cache lines, associativity, write policy, coherence, memory controllers and NUMA/ECC; do not study those as required material here. Later modules deepen CPU/OS scheduling (08), virtual memory (09), executable formats and runtimes (12), containers/cloud (15), accelerator architecture (16), measured performance (17) and the integrated capstone (19). Do not equate simulator timing with measured deployment capacity.

For AI engineering, these competencies support CPU-side data preparation, tokenization, runtime compatibility, reasoning about memory access and worker capacity, and disciplined measurement. They do not establish production ML engineering, accelerator design or Stage 0 capstone completion. The Stage 0 capstone remains `19-Integrated-Capstone-and-Programming-Readiness/`.

Final learner record: assessment date ___; reviewer/self-assessment evidence ___; mastery decision Pending ___; handoff evidence ___; next study authorized ___ . Proceed only after mastery and explicit instruction. No other module is started by this file.
