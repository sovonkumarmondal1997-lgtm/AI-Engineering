# 04 — CPU Organization and Instruction Execution: Learning Notes

**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**File:** `learning-notes.md`  
**Instructional template:** Version 1.0 — initialize before lesson 01; maintain throughout the module.

## 1. Purpose and how to use this notebook

This is your cumulative engineering notebook, not a second textbook, answer key, or claim that you have completed the module. Its purpose is to make your reasoning visible, identify misconceptions and preserve evidence of independent work. Keep an untouched copy of the instructional template and maintain a learner-owned working copy; do not change frozen curriculum materials. All learner fields start blank or pending. The prompts and illustrative calculations below are not your own answers or observations.

Start with the [module README](README.md), complete its admission diagnostic without looking at the key, and retrieve prerequisite knowledge. For each lesson, read the lesson, close it, explain the concept, draw the mechanism, solve a fresh problem and only then check your work. Correct the original reasoning without deleting it. Revisit the notes after each lab and project and before the final review. Do not start a later file before the required prerequisites and your next instruction.

### Study loop

```text
Recall prerequisites -> Study lesson -> Close reference -> Explain and draw
        -> Predict / calculate -> Independently attempt -> Check evidence
        -> Record mismatch -> Correct -> Fresh retest -> Update mastery
```

Use the phase order in the README: A (01–04), B (05–09), C (10–14), D (15–16), E (labs), F (project), G (practice remediation and fresh assessments). Notes and formative practice are ongoing, not a separate extra phase. For each session begin with retrieval practice and finish with a brief explanation without notes. No programming, paid compute, physical CPU experiments or assembly-program authoring is required here.

## 2. Evidence integrity and notation

| Code | Meaning | How to record |
|---|---|---|
| S | Supplied fixture or specification | Identify the given value, source ID, version/section or fixture. |
| D | Derived prediction or calculation | Preserve your own arithmetic, reasoning and assumptions before checking. |
| O | Observation from an actual run | Record run ID, environment, step, state and retrievable evidence path. |
| U | Unknown or unavailable | Write `unknown` and explain why, what is blocked and how to resolve it. |

An answer key is supplied material (S), not independent achievement. A manually derived prediction (D) is not an observation (O), even if correct. A screenshot from a tutorial is not your run. If an observation is missing, write U and the reason. For a theory task with no run required, mark observation N/A and explain that no observation was requested. Distinguish source-supported statements from teaching-model assumptions and from engineering recommendations. `D` as an evidence code is not the same as `D` (defer) in the module depth contract.

### 2.1 Common model and recording conventions

Use RV32I base integer ISA version 2.1, with the Ripes RV32 single-cycle teaching model and optional extensions disabled, for the required practical fixtures. This is a functional learning baseline, not a real CPU performance benchmark.

| Term | Recording rule |
|---|---|
| `XLEN=32` | Register bit patterns use eight hexadecimal digits where possible. |
| `x0`, `x1`–`x31` | x0 always reads zero; discard writes to x0. Track only relevant registers but explicitly verify unchanged state. |
| `PC`, `P`, `B` | Current instruction byte address, actual entry address and actual data base. Record actual P and B, never assume illustrative addresses. |
| `R[xn]`, `M32[a]` | Register bit pattern and 32-bit word at byte address a. |
| `rd`, `rs1`, `rs2`, `imm`, `sext` | Destination, sources, immediate, sign extension. Label field widths and bit ranges. |
| `EA` | Effective byte address. Required word accesses are aligned; check divisibility by 4. |
| `PC+4` | Sequential next PC for the selected base instructions. A branch may choose the target computed from the current PC. |
| `0x`, `0b`, `←` | Hexadecimal, binary, state update. Use decimal for counts and explicit units for time/frequency. |
| Signed interpretation | Record the original bit pattern and whether signed or unsigned; register arithmetic retains low 32 bits. |
| Flags | N/A for general RV32I integer condition flags; do not invent NZCV or x86 RFLAGS. |
| Memory bytes | Record little-endian bytes in increasing address order for selected fixtures. |

Use `M` (master now), `I` (introductory) and `D` (defer) according to the README. Introduce other ISA or implementation behavior only with its assumptions, and keep pipeline examples separate from functional single-cycle observations.

## 3. Prerequisite retrieval and admission record

Complete the diagnostic in the README before looking at its answer key. This table helps you retrieve earlier learning and locate your actual upstream evidence; it does not replace the diagnostic. Link your prior notes or mark U with the reason.

| Upstream module | Retrieve independently | Prior evidence / date | Gap and retest |
|---|---|---|---|
| 00-Stage-0-Overview | Safety, evidence integrity, 0/1/2 scale, units | Pending | ___ |
| 01-Computer-Systems-and-Digital-Literacy | CPU/RAM/storage/OS distinction | Pending | ___ |
| 02-Number-Systems-and-Digital-Data-Representation | Binary/hex, signed/unsigned, carry/overflow, byte order | Pending | ___ |
| 03-Digital-Logic-and-Computer-Building-Blocks | Gates, mux, ALU, clocked registers, write enable, FSM and datapath | Pending | ___ |

Before opening earlier notes, solve these retrieval prompts: convert `0x36` to eight-bit binary and decimal; interpret `11111010` as signed and unsigned; draw a two-input mux and select one value; describe how an ALU result differs from a stored register value; draw a register retaining its state when write enable is disabled. Record the attempt and then the checked result. Use the actual prior notes rather than guessing if you cannot explain a component.

| Diagnostic item (README §3.1) | First answer / reasoning | Checked result | Independent retest / evidence |
|---|---|---|---|
| 1 | ___ | Pending | ___ |
| 2 | ___ | Pending | ___ |
| 3 | ___ | Pending | ___ |
| 4 | ___ | Pending | ___ |
| 5 | ___ | Pending | ___ |
| 6 | ___ | Pending | ___ |
| 7 | ___ | Pending | ___ |
| 8 | ___ | Pending | ___ |
| 9 | ___ | Pending | ___ |
| 10 | ___ | Pending | ___ |
| 11 | ___ | Pending | ___ |
| 12 | ___ | Pending | ___ |

Admission record: date ___; score ___/12; required items 1–9 and 11–12 independently correct? Pending; item 10 refresh before lesson 10 if needed; safety and integrity pending. Target at least 11/12 and all required critical items correct. Do not average away failed critical skills. Retest missed items with different examples.

## 4. Reusable topic-note template

Copy this block into your working notes for each study attempt. Every topic requires at least one independently written entry. In a topic without numerical arithmetic, record a concrete classification, state transition or compatibility decision as the worked reasoning example, with explicit assumptions. A diagram can be hand-drawn and linked or drawn as labelled text. Do not copy the supplied illustrations as proof of independent skill.

```text
Date / session / topic filename:
Prerequisites retrieved and evidence:
Definition in my own words:
Why this matters:
ISA/model and assumptions (or N/A):
Diagram and labelled state/inputs/controls (or evidence path):
Worked calculation / reasoning: inputs, widths, units, bit positions, steps:
Manual prediction (D), before checking:
Independent exercise and first answer before checking:
What the source supports (S; reference ID, version/section):
What is a teaching simplification or assumption:
Counterexample or limitation:
Observed data (O) and evidence reference (or U + reason / N/A):
Expected vs observed differences, first divergence (if applicable):
Correction, new test, retest result:
Engineering application / recommendation and its assumptions:
Downstream link and deferred depth:
Mastery 0/1/2 or pending, evidence path, next revisit:
```

The following lesson-specific prompts are starting points for the template, not substitutes for the future lesson or assessed exercises. Complete the fields in your own words. If the topic has already been studied, select a different example so the attempt remains independent. The R-identifiers refer to the module roadmap source register (§11); record the actual version and section you consulted, not an assumed one.

## 5. Theory notes — all 16 lessons

### 5.1 [01-stored-program-concept-and-von-neumann-harvard-architectures.md](01-stored-program-concept-and-von-neumann-harvard-architectures.md)

- **Recall and explain:** Explain how stored instructions replace manual operation selection.
- **Diagram:** Draw a unified-memory and separated-memory model; label the fetch and data paths.
- **Worked reasoning / independent starting prompt:** At P=0x40, two sequential four-byte instructions begin at P and P+4. Find the next PC after both.
- **Counterexample or limitation:** Why do separate L1 instruction/data caches not prove separate architectural address spaces?
- **Downstream connection to investigate:** 05 memory hierarchy; shared-path contention.
- **Source-register pointers to consult if applicable:** R1, R3, R15.

| Learner record | Entry |
|---|---|
| Date, prerequisite evidence, own definition and why it matters | ___ |
| ISA/model and assumptions; diagram or path | ___ |
| Worked calculation/reasoning and first independent answer | ___ |
| Source fact (S), version/section; model assumption | ___ |
| Counterexample, downstream link and deferred depth | ___ |
| Observation O / U + reason / N/A; mismatch if applicable | Pending |
| Correction, fresh retest and evidence path | ___ |
| Mastery, next revisit | Pending |

### 5.2 [02-cpu-datapath-control-unit-and-alu.md](02-cpu-datapath-control-unit-and-alu.md)

- **Recall and explain:** Distinguish datapath, control and ALU; explain write enable.
- **Diagram:** Draw the register file, operand mux, ALU, memory interface, writeback and next-PC selections.
- **Worked reasoning / independent starting prompt:** For x5=0x2000, x6=9, trace the address and enabled state changes for sw x6, 12(x5).
- **Counterexample or limitation:** An ALU result can exist without a register write. Explain how.
- **Downstream connection to investigate:** 05 memory access; 17 performance.
- **Source-register pointers to consult if applicable:** R1, R3–R5.

| Learner record | Entry |
|---|---|
| Date, prerequisite evidence, own definition and why it matters | ___ |
| ISA/model and assumptions; diagram or path | ___ |
| Worked calculation/reasoning and first independent answer | ___ |
| Source fact (S), version/section; model assumption | ___ |
| Counterexample, downstream link and deferred depth | ___ |
| Observation O / U + reason / N/A; mismatch if applicable | Pending |
| Correction, fresh retest and evidence path | ___ |
| Mastery, next revisit | Pending |

### 5.3 [03-registers-program-counter-instruction-register-and-status-flags.md](03-registers-program-counter-instruction-register-and-status-flags.md)

- **Recall and explain:** Distinguish PC, register file, teaching-model IR and flags.
- **Diagram:** Draw before/after PC and register state at a clock edge.
- **Worked reasoning / independent starting prompt:** For x6=0x7FFFFFFF, predict addi x7,x6,1 and then addi x0,x7,1. Explain signed interpretation.
- **Counterexample or limitation:** Why are internal zero signals not architectural NZCV flags in RV32I?
- **Downstream connection to investigate:** 08 process state; 12 software conventions.
- **Source-register pointers to consult if applicable:** R1, R3, R9–R11, R16.

| Learner record | Entry |
|---|---|
| Date, prerequisite evidence, own definition and why it matters | ___ |
| ISA/model and assumptions; diagram or path | ___ |
| Worked calculation/reasoning and first independent answer | ___ |
| Source fact (S), version/section; model assumption | ___ |
| Counterexample, downstream link and deferred depth | ___ |
| Observation O / U + reason / N/A; mismatch if applicable | Pending |
| Correction, fresh retest and evidence path | ___ |
| Mastery, next revisit | Pending |

### 5.4 [04-instruction-set-architecture-versus-microarchitecture.md](04-instruction-set-architecture-versus-microarchitecture.md)

- **Recall and explain:** Distinguish ISA, microarchitecture and ABI.
- **Diagram:** Draw one compatible machine-code target leading to two different implementations.
- **Worked reasoning / independent starting prompt:** Classify a 32-bit register, 4-stage pipeline, calling convention, opcode and cache capacity; justify each.
- **Counterexample or limitation:** Why does same ISA not establish equal speed or full binary compatibility?
- **Downstream connection to investigate:** 12 runtimes; 15 virtualization.
- **Source-register pointers to consult if applicable:** R1–R5, R9–R11, R16.

| Learner record | Entry |
|---|---|
| Date, prerequisite evidence, own definition and why it matters | ___ |
| ISA/model and assumptions; diagram or path | ___ |
| Worked calculation/reasoning and first independent answer | ___ |
| Source fact (S), version/section; model assumption | ___ |
| Counterexample, downstream link and deferred depth | ___ |
| Observation O / U + reason / N/A; mismatch if applicable | Pending |
| Correction, fresh retest and evidence path | ___ |
| Mastery, next revisit | Pending |

### 5.5 [05-opcodes-operands-and-machine-code.md](05-opcodes-operands-and-machine-code.md)

- **Recall and explain:** Explain opcode, function fields, register fields and immediate.
- **Diagram:** Draw R/I/S/B bit-field layouts, including rearranged B displacement.
- **Worked reasoning / independent starting prompt:** Encode add x9,x6,x7, then decode addi x10,x8,-1, sw x8,8(x5), and beq x9,x0 with offset +8 from the lesson chart. Preserve your field arithmetic before checking.
- **Counterexample or limitation:** Why is a word’s hexadecimal display different from its little-endian byte sequence?
- **Downstream connection to investigate:** 12 program formats; 16 accelerator software compatibility.
- **Source-register pointers to consult if applicable:** R1, R2.

| Learner record | Entry |
|---|---|
| Date, prerequisite evidence, own definition and why it matters | ___ |
| ISA/model and assumptions; diagram or path | ___ |
| Worked calculation/reasoning and first independent answer | ___ |
| Source fact (S), version/section; model assumption | ___ |
| Counterexample, downstream link and deferred depth | ___ |
| Observation O / U + reason / N/A; mismatch if applicable | Pending |
| Correction, fresh retest and evidence path | ___ |
| Mastery, next revisit | Pending |

### 5.6 [06-load-store-arithmetic-logic-and-branch-instructions.md](06-load-store-arithmetic-logic-and-branch-instructions.md)

- **Recall and explain:** Explain how loads, stores, arithmetic, logic and branches change state.
- **Diagram:** Draw the register/memory effects and distinguish branch target from fall-through.
- **Worked reasoning / independent starting prompt:** Given x5=0x2000, x6=6, x7=3, M32[0x2004]=0, trace add x8,x6,x7; sw x8,4(x5); lw x9,4(x5); xor x10,x8,x9.
- **Counterexample or limitation:** Why does a store have no rd and a branch not need a saved flags register?
- **Downstream connection to investigate:** 05 memory; 08 execution state.
- **Source-register pointers to consult if applicable:** R1.

| Learner record | Entry |
|---|---|
| Date, prerequisite evidence, own definition and why it matters | ___ |
| ISA/model and assumptions; diagram or path | ___ |
| Worked calculation/reasoning and first independent answer | ___ |
| Source fact (S), version/section; model assumption | ___ |
| Counterexample, downstream link and deferred depth | ___ |
| Observation O / U + reason / N/A; mismatch if applicable | Pending |
| Correction, fresh retest and evidence path | ___ |
| Mastery, next revisit | Pending |

### 5.7 [07-memory-addressing-and-addressing-modes.md](07-memory-addressing-and-addressing-modes.md)

- **Recall and explain:** Explain byte addressing, effective address and sign extension.
- **Diagram:** Draw four bytes at increasing addresses for one aligned word.
- **Worked reasoning / independent starting prompt:** For x5=0x2008 and lw x6,-4(x5), calculate EA and check alignment; interpret bytes 34 12 00 00 at EA.
- **Counterexample or limitation:** Why is an address not the value held at that address?
- **Downstream connection to investigate:** 05 memory; 09 virtual addressing.
- **Source-register pointers to consult if applicable:** R1, R2.

| Learner record | Entry |
|---|---|
| Date, prerequisite evidence, own definition and why it matters | ___ |
| ISA/model and assumptions; diagram or path | ___ |
| Worked calculation/reasoning and first independent answer | ___ |
| Source fact (S), version/section; model assumption | ___ |
| Counterexample, downstream link and deferred depth | ___ |
| Observation O / U + reason / N/A; mismatch if applicable | Pending |
| Correction, fresh retest and evidence path | ___ |
| Mastery, next revisit | Pending |

### 5.8 [08-fetch-decode-execute-and-writeback.md](08-fetch-decode-execute-and-writeback.md)

- **Recall and explain:** Explain fetch/decode/execute/memory/writeback as functional responsibilities.
- **Diagram:** Draw the steps for one load and label the clocked updates; separate current and next PC.
- **Worked reasoning / independent starting prompt:** At P=0x80, x5=0x2000 and M32[0x2000]=11, trace lw x6,0(x5) and the next PC.
- **Counterexample or limitation:** Why does the stage diagram not guarantee five clock cycles on a real CPU?
- **Downstream connection to investigate:** 08 process execution; 17 timing.
- **Source-register pointers to consult if applicable:** R1, R3.

| Learner record | Entry |
|---|---|
| Date, prerequisite evidence, own definition and why it matters | ___ |
| ISA/model and assumptions; diagram or path | ___ |
| Worked calculation/reasoning and first independent answer | ___ |
| Source fact (S), version/section; model assumption | ___ |
| Counterexample, downstream link and deferred depth | ___ |
| Observation O / U + reason / N/A; mismatch if applicable | Pending |
| Correction, fresh retest and evidence path | ___ |
| Mastery, next revisit | Pending |

### 5.9 [09-assembly-language-reading-without-writing-programs.md](09-assembly-language-reading-without-writing-programs.md)

- **Recall and explain:** Explain how to read supplied assembly without writing a program.
- **Diagram:** Mark labels, register operands, memory operands and branch arrows in a supplied listing.
- **Worked reasoning / independent starting prompt:** Read a small listing supplied by lesson 09; change one initial operand in a paper-only variant and derive the dynamic path.
- **Counterexample or limitation:** Why are labels and assembler directives not automatically retired instructions?
- **Downstream connection to investigate:** 12 compilers/runtimes.
- **Source-register pointers to consult if applicable:** R1, R16.

| Learner record | Entry |
|---|---|
| Date, prerequisite evidence, own definition and why it matters | ___ |
| ISA/model and assumptions; diagram or path | ___ |
| Worked calculation/reasoning and first independent answer | ___ |
| Source fact (S), version/section; model assumption | ___ |
| Counterexample, downstream link and deferred depth | ___ |
| Observation O / U + reason / N/A; mismatch if applicable | Pending |
| Correction, fresh retest and evidence path | ___ |
| Mastery, next revisit | Pending |

### 5.10 [10-clock-cycles-frequency-cpi-and-ipc.md](10-clock-cycles-frequency-cpi-and-ipc.md)

- **Recall and explain:** Distinguish count, frequency, cycle period, CPI, IPC, time, latency and throughput.
- **Diagram:** Sketch cycle intervals and count completed instructions over a defined window.
- **Worked reasoning / independent starting prompt:** For 120 million retired instructions, CPI=1.25 and 2.5 GHz, derive cycles, time and IPC with units.
- **Counterexample or limitation:** Why does clock frequency alone not predict execution time?
- **Downstream connection to investigate:** 17 measurement; AI infrastructure performance.
- **Source-register pointers to consult if applicable:** R12, R3.

| Learner record | Entry |
|---|---|
| Date, prerequisite evidence, own definition and why it matters | ___ |
| ISA/model and assumptions; diagram or path | ___ |
| Worked calculation/reasoning and first independent answer | ___ |
| Source fact (S), version/section; model assumption | ___ |
| Counterexample, downstream link and deferred depth | ___ |
| Observation O / U + reason / N/A; mismatch if applicable | Pending |
| Correction, fresh retest and evidence path | ___ |
| Mastery, next revisit | Pending |

### 5.11 [11-instruction-pipelining-and-hazards.md](11-instruction-pipelining-and-hazards.md)

- **Recall and explain:** Explain stage overlap and data, structural and control hazards.
- **Diagram:** Draw a five-stage timeline with IF/ID/EX/MEM/WB; label any bubbles and assumptions.
- **Worked reasoning / independent starting prompt:** For four independent instructions in an ideal five-stage single-issue pipeline with no stalls, derive total cycles and finite-window CPI. Then reason about one load-use dependency under the lesson model.
- **Counterexample or limitation:** Why can pipelining improve throughput without decreasing the latency of one instruction?
- **Downstream connection to investigate:** 17 performance; 05 memory.
- **Source-register pointers to consult if applicable:** R4.

| Learner record | Entry |
|---|---|
| Date, prerequisite evidence, own definition and why it matters | ___ |
| ISA/model and assumptions; diagram or path | ___ |
| Worked calculation/reasoning and first independent answer | ___ |
| Source fact (S), version/section; model assumption | ___ |
| Counterexample, downstream link and deferred depth | ___ |
| Observation O / U + reason / N/A; mismatch if applicable | Pending |
| Correction, fresh retest and evidence path | ___ |
| Mastery, next revisit | Pending |

### 5.12 [12-branch-prediction-and-speculative-execution-intuition.md](12-branch-prediction-and-speculative-execution-intuition.md)

- **Recall and explain:** Distinguish prediction, speculation and recovery.
- **Diagram:** Draw correct and incorrect branch paths and mark which work may retire.
- **Worked reasoning / independent starting prompt:** Assume 100 retired instructions, 20 branches, 5 mispredictions and 3 extra cycles per misprediction with no overlap. Calculate added cycles and CPI contribution.
- **Counterexample or limitation:** Why must wrong-path architectural effects not commit, and why does that not imply all internal effects disappear?
- **Downstream connection to investigate:** 17 performance; security depth deferred.
- **Source-register pointers to consult if applicable:** R4, R5.

| Learner record | Entry |
|---|---|
| Date, prerequisite evidence, own definition and why it matters | ___ |
| ISA/model and assumptions; diagram or path | ___ |
| Worked calculation/reasoning and first independent answer | ___ |
| Source fact (S), version/section; model assumption | ___ |
| Counterexample, downstream link and deferred depth | ___ |
| Observation O / U + reason / N/A; mismatch if applicable | Pending |
| Correction, fresh retest and evidence path | ___ |
| Mastery, next revisit | Pending |

### 5.13 [13-superscalar-and-out-of-order-execution-intuition.md](13-superscalar-and-out-of-order-execution-intuition.md)

- **Recall and explain:** Explain multiple issue, readiness, dependency and retirement.
- **Diagram:** Draw a dependency graph for two independent operations and one dependent operation.
- **Worked reasoning / independent starting prompt:** Under a hypothetical two-issue model, find a lower bound on issue cycles for six independent operations; state why this is not execution time.
- **Counterexample or limitation:** Why is out-of-order execution not permission to violate architectural dependencies?
- **Downstream connection to investigate:** 17 performance; later concurrency.
- **Source-register pointers to consult if applicable:** R5.

| Learner record | Entry |
|---|---|
| Date, prerequisite evidence, own definition and why it matters | ___ |
| ISA/model and assumptions; diagram or path | ___ |
| Worked calculation/reasoning and first independent answer | ___ |
| Source fact (S), version/section; model assumption | ___ |
| Counterexample, downstream link and deferred depth | ___ |
| Observation O / U + reason / N/A; mismatch if applicable | Pending |
| Correction, fresh retest and evidence path | ___ |
| Mastery, next revisit | Pending |

### 5.14 [14-cores-hardware-threads-and-simultaneous-multithreading.md](14-cores-hardware-threads-and-simultaneous-multithreading.md)

- **Recall and explain:** Distinguish physical cores, hardware threads and SMT.
- **Diagram:** Draw two cores with two hardware contexts per core and label shared resources.
- **Worked reasoning / independent starting prompt:** For six cores with two supported hardware contexts each, calculate logical contexts; state why throughput cannot be inferred.
- **Counterexample or limitation:** Why are two SMT contexts not two independent full cores?
- **Downstream connection to investigate:** 08 scheduling; 17 capacity.
- **Source-register pointers to consult if applicable:** R5, R13.

| Learner record | Entry |
|---|---|
| Date, prerequisite evidence, own definition and why it matters | ___ |
| ISA/model and assumptions; diagram or path | ___ |
| Worked calculation/reasoning and first independent answer | ___ |
| Source fact (S), version/section; model assumption | ___ |
| Counterexample, downstream link and deferred depth | ___ |
| Observation O / U + reason / N/A; mismatch if applicable | Pending |
| Correction, fresh retest and evidence path | ___ |
| Mastery, next revisit | Pending |

### 5.15 [15-x86-64-arm64-and-risc-v-risc-cisc-intuition.md](15-x86-64-arm64-and-risc-v-risc-cisc-intuition.md)

- **Recall and explain:** Compare x86-64, Arm64/AArch64 and RISC-V; qualify RISC/CISC intuition.
- **Diagram:** Draw software targeting three ISA families, separate from specific implementations.
- **Worked reasoning / independent starting prompt:** Given base RV32I with compressed instructions disabled, compute the bytes occupied by five consecutive instructions; explain why this does not establish the same size on x86-64.
- **Counterexample or limitation:** Why is RISC vs CISC not a universal speed ranking?
- **Downstream connection to investigate:** 15 portability; 16 accelerator hosts.
- **Source-register pointers to consult if applicable:** R1, R2, R9–R11.

| Learner record | Entry |
|---|---|
| Date, prerequisite evidence, own definition and why it matters | ___ |
| ISA/model and assumptions; diagram or path | ___ |
| Worked calculation/reasoning and first independent answer | ___ |
| Source fact (S), version/section; model assumption | ___ |
| Counterexample, downstream link and deferred depth | ___ |
| Observation O / U + reason / N/A; mismatch if applicable | Pending |
| Correction, fresh retest and evidence path | ___ |
| Mastery, next revisit | Pending |

### 5.16 [16-32-bit-64-bit-and-instruction-set-compatibility.md](16-32-bit-64-bit-and-instruction-set-compatibility.md)

- **Recall and explain:** Distinguish register, pointer, address and instruction width.
- **Diagram:** Draw ISA, execution mode, OS/ABI, format and library compatibility checks.
- **Worked reasoning / independent starting prompt:** Compute 2^20 byte addresses in MiB and explain why the theoretical capacity does not equal installed RAM.
- **Counterexample or limitation:** Why do equal-width Linux binaries on x86-64 and arm64 not imply native compatibility?
- **Downstream connection to investigate:** 09 memory; 12 runtimes; 15 containers.
- **Source-register pointers to consult if applicable:** R1, R2, R9–R11, R14, R16.

| Learner record | Entry |
|---|---|
| Date, prerequisite evidence, own definition and why it matters | ___ |
| ISA/model and assumptions; diagram or path | ___ |
| Worked calculation/reasoning and first independent answer | ___ |
| Source fact (S), version/section; model assumption | ___ |
| Counterexample, downstream link and deferred depth | ___ |
| Observation O / U + reason / N/A; mismatch if applicable | Pending |
| Correction, fresh retest and evidence path | ___ |
| Mastery, next revisit | Pending |

## 6. Worked note example — not a completed learner record

This illustrative example shows the distinction between evidence classes. It is not a simulator run, a learner assessment, or a replacement for a required fixture. Do not copy it into your independent answers.

**Context:** selected RV32I base model, P=0x00000040, x6=0x00000004, x0=0; supplied instruction `beq x6,x0,skip`, with `skip` at P+8 (S). All addresses are illustrative. Compare the two register bit patterns. They differ; the branch is not taken. The target would be P+8 = 0x00000048, but the sequential next PC is P+4 = 0x00000044 (D). Neither a data-memory write nor a general-purpose register write occurs. Integer condition flags are N/A.

```text
x6 = 4 ----            [equal? no] --> choose fall-through --> PC = P + 4
x0 = 0 ----/                     |
                                 +-- target P + 8 not selected
```

| Record field | Example entry |
|---|---|
| S | Initial PC and operands, branch target, RV32I branch rule (R1). |
| D | Not taken; next PC 0x00000044; relevant registers and data memory unchanged. |
| O | U — no simulator execution performed for this illustrative example. |
| Limitation | This is a functional branch decision, not a branch-prediction or timing model. |
| Fresh test | Use a new initial state independently, then compare with the applicable lesson. |
| Mastery | Pending; author illustration is not learner evidence. |

## 7. Reusable calculation and diagram worksheets

### 7.1 Encoding and decoding

For an instruction, record its address, format, mnemonic and operands. Use the field chart from lesson 05, extract every field, interpret immediates with the correct sign and implicit bits, then reassemble the word. Independently compare the expected word with the supplied key or actual assembled program. Keep any observed assembled words separate from the manual work. No complete program writing is required.

| Field | Bit range | Raw bits | Value / signed meaning | Role |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ |

Instruction / address ___; format ___; recombined word ___; little-endian bytes ___; independent comparison ___; evidence ID ___; correction ___; retest ___.

### 7.2 Effective addresses and architectural state

| Instruction and PC | Base bit pattern | Immediate bits / signed offset | EA and alignment | Before state | Expected change (D) |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

Record whether memory was read, written or unchanged; next PC; unchanged registers; x0 invariant; applicable flags (N/A for baseline). Do not assume all other registers were initially zero.

### 7.3 Performance reasoning

Use lesson 10 for the definitions and formula derivations. For a consistent measurement interval with nonzero retired count N and cycle count C: CPI = C/N; IPC = N/C. For constant clock frequency f in cycles per second, period T = 1/f seconds/cycle and execution time = C/f = N × CPI/f. These relationships describe the stated interval; ideal teaching counts and simulator statistics are not measurements of physical host CPU performance.

| Interval/model | N (retired instructions) | C (cycles) | f (Hz) | CPI | IPC | Time (s) | S/D/O/U |
|---|---:|---:|---:|---:|---:|---:|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ | ___ |

If a denominator is zero, do not compute the ratio; label it undefined for that interval. State frequency assumptions, count boundary, latency vs throughput, and any idealization. Do not count a fetched or skipped instruction as retired.

### 7.4 Pipeline and diagram record

Diagram title ___; model ___; stage names ___; cycle-number convention ___; forwarding/hazard handling ___; initial state ___; dependencies ___; stalls/bubbles ___; flushed operations ___; final retirement boundary ___; reason for simplification ___; evidence ID ___; counterexample ___. A functional single-cycle execution trace is not a five-stage schedule. If no pipeline experiment was performed, label the diagram D (analytic) or S (supplied), not O.

## 8. Labs — working records

Follow [Labs/README.md](Labs/README.md) for actual setup and safety. Do not execute the supplied RV32I fixtures natively on host hardware, bypass privileges, use private data, access I/O, or continue through unexpected faults. Use only approved simulator-owned synthetic data, supplied instruction listings and a known stop boundary. If the simulator cannot be used safely, record U, complete paper practice and leave the live gate pending.

### 8.1 Guided lab — fixture G and guided variant

File: [Labs/01-trace-a-tiny-instruction-sequence-in-a-simulator-guided-lab.md](Labs/01-trace-a-tiny-instruction-sequence-in-a-simulator-guided-lab.md).

For each G run and its required variant: date/run ID ___; objective ___; prerequisites ___; prediction reference (D) ___; tool/manifest reference ___; actual trace (O or U) ___; branch path and memory effects ___; discrepancy ___; repeat/reset evidence ___; independent explanation and correction ___; next retest ___; mastery pending. Complete a topic-note template for the lab, including annotated datapath and calculation; the guided run alone cannot establish independent mastery.

### 8.2 Independent lab — fixture I

File: [Labs/02-independent-practice-and-evidence.md](Labs/02-independent-practice-and-evidence.md).

Record an independent prediction before reading the key or running the simulator. Date/run ID ___; initial states ___; predicted dynamic path ___; assembled-word verification ___; expected final state ___; observed trace reference ___; first divergence ___; corrected prediction/retest ___; repeated run evidence ___; independent explanation ___; mastery pending. Complete the topic-note template for this lab; do not substitute a copied guided trace for the independent attempt.

### 8.3 Run manifest — copy for each run or repeat

| Item | Learner entry |
|---|---|
| Run ID, date, fixture and variant | ___ |
| Simulator version/build, approved distribution/release reference | ___ |
| Host OS and architecture (no personal identifiers) | ___ |
| Selected processor, layout, ISA extensions | ___ |
| Static listing/version and assembled words reference | ___ |
| Actual program entry P and data base B; alignment/mapping check | ___ |
| Initial PC, x0, x5=B, x6–x12 and required synthetic data words | ___ |
| Reset/reload and state verification evidence | ___ |
| Stop/sentinel boundary and counter start/end | ___ |
| Prediction ID and timestamp before observation | ___ |
| Trace and initial/final state evidence paths | ___ |
| Repeat run ID, discrepancies, outcome or U + reason | ___ |

### 8.4 Predicted and observed instruction trace

Record one row per relevant completed instruction for the baseline. Capture before/after architectural state, actual PC, instruction word and operands; record unchanged state explicitly. Keep predictions and actual observations in separate columns; if a run never occurred, mark observation U with the reason. Keep expected and actual records even when they disagree. For optional pipeline comparisons follow the separate retirement-boundary rule in the project specification; do not use fetch PC alone as evidence of completion.

| Step | PC before D / O | Word D / O | Operands / EA D / O | Reg/mem effect D | Reg/mem effect O | Next PC D / O | Match? / evidence |
|---|---|---|---|---|---|---|---|
| ___ | ___ / ___ | ___ / ___ | ___ / ___ | ___ | ___ | ___ / ___ | Pending |

Flags for baseline: N/A. Data bytes before/after ___; branch taken/not taken ___; skipped instructions ___; sentinel not executed ___; actual retired count interval ___; evidence IDs ___.

## 9. Assessed project — working record

Read [Projects/README.md](Projects/README.md), then [Projects/01-trace-a-tiny-instruction-sequence-in-a-simulator.md](Projects/01-trace-a-tiny-instruction-sequence-in-a-simulator.md), and use [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md). This notebook is an evidence index, not the project report or acceptance rubric. Complete one independently written project note and preserve actual deliverables in a learner-owned workspace. The assessed project is not a replacement for independent lab evidence.

| Required item | Evidence or status |
|---|---|
| P1 (unequal inputs) independent prediction and actual trace | Pending |
| P2 (equal inputs) independent prediction and actual trace | Pending |
| P1 repeat from verified initial state | Pending |
| Static encoding/byte worksheet, dynamic path and final snapshots | Pending |
| x0 invariant; x5 stays B; input words unchanged | Pending |
| No unintended stores or retired skipped instructions; stop boundary | Pending |
| Readback values and byte-order verification | Pending |
| Analytical performance, ideal pipeline/hazard and architecture diagram | Pending |
| Compatibility reasoning, limitations and discrepancy record | Pending |
| All 12 project acceptance criteria at 2 (see rubric) | Pending |

Use the run manifest and trace tables for both P1/P2 and repeat P1. Project-note fields: date ___; why it matters ___; assumptions ___; architecture diagram ___; independent prediction and calculation ___; counterexample ___; observed evidence or U ___; first divergence ___; correction/retest ___; downstream link ___; acceptance rubric reference ___; mastery pending. Optional pipeline exploration is not required for project acceptance and must not be presented as physical timing evidence.

## 10. Corrections, evidence and source registers

### 10.1 Misconception and discrepancy log

Retain the original prediction and original actual trace. Locate the first divergence, not just the final incorrect result. Check initialization, instruction decoding, operand interpretation, branch direction, address arithmetic, memory byte order, tool configuration and observation boundary. Record the correction with a fresh independent test and new evidence; never silently replace prior values. If no discrepancy exists, only write that conclusion after comparing actual evidence.

| ID / date | Topic/run / first divergence | Original reasoning or D | O or checked result | Cause / correction | New test and result | Evidence / revisit |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ | ___ |

### 10.2 Artifact index

Evidence references must resolve to actual files in your workspace, not invented paths. Names such as `P1-prediction.md` or `P1-observed.csv` are illustrative until the files exist; they are not additional curriculum entries. Keep original worksheets, run manifests, static code/encoding notes, initial/final snapshots, observed traces, corrected versions and assessment evidence. Redact personal identifiers without altering numeric evidence. If a file is missing, record U and the reason.

| Evidence ID | Class S/D/O/U | Topic / run | Actual relative path | Date/version | Description / reproducibility / redaction |
|---|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ | ___ |

### 10.3 Source fact and assumption register

Use the source IDs R1–R17 in the attached module roadmap's §11 when applicable. Record only sources you actually consult, including version/section; do not invent IDs or present an implementation detail as an architectural guarantee. Source URLs are maintained in the roadmap rather than duplicated here.

| Source ID / actual version / section | Fact supported (S) | Teaching model assumption | Engineering inference/recommendation and limits | Topic / evidence |
|---|---|---|---|---|
| ___ | ___ | ___ | ___ | ___ |

## 11. Mastery, retrieval and module handoff

Scoring: 0 = cannot independently explain or perform; 1 = guided performance; 2 = independently correct performance with reasoning and evidence. Pending means unassessed, not 0 and not a pass. Record score, gap, remediation and fresh retest for every competency. Use the formal [module-review-and-mastery-check.md](module-review-and-mastery-check.md) and [practice-questions.md](practice-questions.md); do not pre-complete their answers here.

| Competency | Evidence/date | Score | Gap, fresh retest and next revisit |
|---|---|---|---|
| 01 — stored program concept and von neumann harvard architectures | ___ | Pending | ___ |
| 02 — cpu datapath control unit and alu | ___ | Pending | ___ |
| 03 — registers program counter instruction register and status flags | ___ | Pending | ___ |
| 04 — instruction set architecture versus microarchitecture | ___ | Pending | ___ |
| 05 — opcodes operands and machine code | ___ | Pending | ___ |
| 06 — load store arithmetic logic and branch instructions | ___ | Pending | ___ |
| 07 — memory addressing and addressing modes | ___ | Pending | ___ |
| 08 — fetch decode execute and writeback | ___ | Pending | ___ |
| 09 — assembly language reading without writing programs | ___ | Pending | ___ |
| 10 — clock cycles frequency cpi and ipc | ___ | Pending | ___ |
| 11 — instruction pipelining and hazards | ___ | Pending | ___ |
| 12 — branch prediction and speculative execution intuition | ___ | Pending | ___ |
| 13 — superscalar and out of order execution intuition | ___ | Pending | ___ |
| 14 — cores hardware threads and simultaneous multithreading | ___ | Pending | ___ |
| 15 — x86 64 arm64 and risc v risc cisc intuition | ___ | Pending | ___ |
| 16 — 32 bit 64 bit and instruction set compatibility | ___ | Pending | ___ |
| Guided and independent simulation (G, variant, I, repeat) | ___ | Pending | ___ |
| Assessed project (all 12 criteria at 2) | ___ | Pending | ___ |
| Fresh knowledge assessment (18/20 and critical items correct, all remediated) | ___ | Pending | ___ |
| Fresh practical assessment F (actual evidence) | ___ | Pending | ___ |

Safety veto: Pending. Evidence-integrity veto: Pending. No average score can compensate for failed mandatory skills, safety or integrity requirements. Paper-only work is not live simulator competence. Module exit requires all core competencies at 2, accepted project, knowledge and fresh practical assessment requirements fulfilled, and both vetoes cleared.

### Notebook completion gate

- [ ] Retrieved prior binary, ALU, mux and register notes and recorded readiness/remediation.
- [ ] At least one independently written note for each of the 16 theory topics.
- [ ] Every topic has a definition, annotated diagram, calculation or concrete reasoning example, limitation/counterexample, downstream connection and independent first attempt with checked/corrected solution.
- [ ] At least one independent note for each guided lab, independent lab and project; required variants and repeats indexed separately.
- [ ] All practical evidence references resolve; S/D/O/U distinctions are correct and unknowns have reasons.
- [ ] Source facts, model assumptions and recommendations remain distinct; relevant source IDs and sections are accurate.
- [ ] Original errors are preserved, corrected and retested; no pasted answer key is counted as personal evidence.
- [ ] Can reproduce one selected example without notes and explain the reasoning independently.
- [ ] Formal mastery record and veto status match the actual evidence; no unsupported completion claim.

When the notebook gate is met, record date ___, independently reproduced example ___, evidence ___, unresolved gaps ___, status pending until verified. Keep the notebook available for the memory hierarchy module and subsequent computer systems work. The next module after successful module exit is `05-Memory-Architecture-and-Hierarchy/`; the Stage 0 integrated capstone remains module 19.

**Next learning action after initializing this notebook:** [01-stored-program-concept-and-von-neumann-harvard-architectures.md](01-stored-program-concept-and-von-neumann-harvard-architectures.md), once readiness is established. Continue only on explicit instruction.
