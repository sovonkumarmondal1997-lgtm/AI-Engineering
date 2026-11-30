# Practice questions — CPU Organization and Instruction Execution

**Instructional reference version:** 1.0  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`  
**Assessment type:** Formative learning bank — not the final examination

## 1. Purpose and entry requirements

This bank consolidates all sixteen theoretical lessons. Its purpose is to expose errors in your mental model before the independent practical work and final mastery check. You must be able to explain why an answer follows from the processor model, not merely reproduce a number or a definition. Use questions alongside each lesson and again after completing the project. The bank is not a substitute for the laboratory, assessed project or fresh module assessment.

Before beginning, use the prerequisites and study sequence in the [module README](README.md). Retrieve binary and hexadecimal representation, two's complement, bit positions, unit conversions and basic division from earlier modules. Use [learning notes](learning-notes.md) as the record of your reasoning and corrections, not as a place to paste the answer key. No assembly programming or new software installation is necessary for this assessment.

### 1.1 Outcomes

By the end, you should independently distinguish an ISA from its implementation and ABI; describe a datapath and architectural state; decode supplied RV32I instructions; calculate addresses and predict state transitions; compute processor performance from matching counts; reason about pipelines, hazards, speculation and parallel execution; and make conditional architecture-compatibility decisions. Identify precisely which assumption supports each answer.

### 1.2 Architecture and notation contract

- Main examples use RV32I v2.1, XLEN = 32, fixed four-byte base instructions, no optional extensions, little-endian synthetic data and naturally aligned word accesses. Comparisons with A64 and x86-64 are explicitly labeled.
- `PC` is the address of the current instruction; `P` is a symbolic program-entry byte address and `B` a symbolic data base. For an ordinary RV32I instruction the next PC is `PC+4`; a taken conditional branch uses the current PC plus its signed displacement.
- `x0` reads zero and discards writes. Do not assume every other register starts at zero unless stated. `R[xn]` denotes a register value; `M32[a]` is the word at address `a`. `EA` means effective byte address. Arithmetic results are reduced modulo 2^32. A hexadecimal bit pattern is not itself a signed or unsigned interpretation.
- Bit 0 is the least significant bit. `[hi:lo]` includes both endpoints. One byte is eight bits. All offsets are in bytes unless explicitly stated. Status flags in the small teaching-adder exercise are not RV32I integer architectural flags.
- `N` denotes dynamic retired instructions; `C` denotes cycles over the same measurement boundary; `f` is clock frequency. Do not confuse `N` as a count with `N` as not-taken in a branch trace. CPI = C/N only when N > 0; IPC = N/C only when C > 0. With constant frequency, time = C/f. A hypothetical timing result is not a real hardware measurement.
- Pipeline schedules refer to the five-stage in-order teaching model from lesson 11: IF, ID, EX, MEM, WB; equal-length stages, one issue per cycle, separate instruction/data paths, no extra stalls unless specified. Forwarding and load-use timing are model assumptions, not a guarantee for all CPUs.
- Evidence: S = supplied, D = derived, O = observed with actual run evidence, U = unknown/unavailable with reason. In this paper bank, given data are S and calculated results are D. No supplied answer is O. If an optional tool observation is used, obey [Labs/README.md](Labs/README.md); no host-native execution, physical memory access, firmware changes or unapproved software.

## 2. Study and assessment procedure

1. Select one topic, close its key and retrieve its definitions without notes. Attempt the three original questions independently; write your reasoning before checking answers.
2. For a calculation, record input assumptions, formula, intermediate operations, units and final result. For an instruction, identify operand roles, fields, effective address, old/new PC and relevant state writes. For a conceptual answer, state a definition, a causal explanation and at least one limitation when appropriate.
3. Open the concise key only after the attempt is saved. Use the extended feedback if the key does not explain your error. Compare actual reasoning, not just final answers. Mark a correct guess without explanation as incomplete.
4. Assign 0 (incorrect or unable), 1 (partial/guided or correct only after key), or 2 (independently correct with reasoning). Pending means not yet assessed, not a numerical zero. Retain the original attempt, correction and evidence reference.
5. Revisit the associated lesson for every mistake; record the precise misconception, then solve a fresh variation with keys closed. A score of 1 becomes 2 only after independent success on a fresh case. Repeated copying or recognition does not count.
6. Require independent mastery of all 48 original questions through the initial attempt or a documented fresh retest. A total of 96 is the maximum numerical score, not a compensatory threshold. A high total cannot replace an unresolved competency, the project rubric or the final practical gate.

### 2.1 Topic index and remediation map

| Topic | Original IDs | Lesson to revisit | Competency focus |
|---|---|---|---|
| 01 | Q01–Q03 | [stored program concept and von neumann harvard architectures](01-stored-program-concept-and-von-neumann-harvard-architectures.md) | Stored program and memory organization |
| 02 | Q04–Q06 | [cpu datapath control unit and alu](02-cpu-datapath-control-unit-and-alu.md) | Datapath and control signals |
| 03 | Q07–Q09 | [registers program counter instruction register and status flags](03-registers-program-counter-instruction-register-and-status-flags.md) | Architectural state and fixed-width arithmetic |
| 04 | Q10–Q12 | [instruction set architecture versus microarchitecture](04-instruction-set-architecture-versus-microarchitecture.md) | ISA, implementation and ABI |
| 05 | Q13–Q15 | [opcodes operands and machine code](05-opcodes-operands-and-machine-code.md) | Machine-code fields |
| 06 | Q16–Q18 | [load store arithmetic logic and branch instructions](06-load-store-arithmetic-logic-and-branch-instructions.md) | Instruction semantics |
| 07 | Q19–Q21 | [memory addressing and addressing modes](07-memory-addressing-and-addressing-modes.md) | Effective address and byte order |
| 08 | Q22–Q24 | [fetch decode execute and writeback](08-fetch-decode-execute-and-writeback.md) | Functional execution stages |
| 09 | Q25–Q27 | [assembly language reading without writing programs](09-assembly-language-reading-without-writing-programs.md) | Assembly reading |
| 10 | Q28–Q30 | [clock cycles frequency cpi and ipc](10-clock-cycles-frequency-cpi-and-ipc.md) | Performance equation and measurement scope |
| 11 | Q31–Q33 | [instruction pipelining and hazards](11-instruction-pipelining-and-hazards.md) | Pipeline schedules and hazards |
| 12 | Q34–Q36 | [branch prediction and speculative execution intuition](12-branch-prediction-and-speculative-execution-intuition.md) | Prediction and recovery |
| 13 | Q37–Q39 | [superscalar and out of order execution intuition](13-superscalar-and-out-of-order-execution-intuition.md) | ILP and scheduling |
| 14 | Q40–Q42 | [cores hardware threads and simultaneous multithreading](14-cores-hardware-threads-and-simultaneous-multithreading.md) | Core and thread topology |
| 15 | Q43–Q45 | [x86 64 arm64 and risc v risc cisc intuition](15-x86-64-arm64-and-risc-v-risc-cisc-intuition.md) | ISA families and instruction encoding |
| 16 | Q46–Q48 | [32 bit 64 bit and instruction set compatibility](16-32-bit-64-bit-and-instruction-set-compatibility.md) | Address space and compatibility |

## 3. Original question bank — attempt before reading solutions

The following 48 questions are the required formative bank. References to the §4.5 chart mean the instruction-format material in [lesson 05](05-opcodes-operands-and-machine-code.md). Do not open sections 5–6 until your independent attempt has been recorded.

| ID | Topic | Question |
|---|---|---|
| Q01 | 01 | Explain the stored-program concept using two instructions and their PC values. |
| Q02 | 01 | Draw classic unified and separate memory organizations; where can IF/data access contend? |
| Q03 | 01 | A CPU has split L1 caches and unified main address space. Does that prove a pure Harvard ISA? Explain. |
| Q04 | 02 | Identify PC, decoder, ALU, register file, memory, writeback and next-PC mux in a CPU diagram. |
| Q05 | 02 | x5=0x2000, x7=12: for `sw x7,4(x5)` give EA, store data, RegWrite and MemWrite. |
| Q06 | 02 | For `lw x8,4(x5)`, explain which writeback source is selected and why store data is not written. |
| Q07 | 03 | Distinguish PC, IR, and general register; which is not required as a separately visible RV32I register? |
| Q08 | 03 | Four-bit `1000+1000`: give low four bits, unsigned carry, signed overflow, zero and sign indicators. Are these RV32I flags? |
| Q09 | 03 | x6=5; `addi x0,x6,2`. What are x0 and x6 afterward? |
| Q10 | 04 | Classify opcode, cache size, register width, predictor and calling convention as ISA/implementation/ABI. |
| Q11 | 04 | Why can two RV32I processors implement identical instruction semantics but have different CPI? |
| Q12 | 04 | Same ISA but different OS or libraries: why might an executable fail to run? |
| Q13 | 05 | Decode `0x00730433` into fields and assembly using §4.5 chart. |
| Q14 | 05 | Decode `0xFFF40513`; give signed immediate and byte order. |
| Q15 | 05 | Decode `0x0082A423`; identify effective address if x5=0x2000, and source register. |
| Q16 | 06 | x6=9, x7=5; compute ADD, SUB, AND, OR and XOR results as unsigned words. |
| Q17 | 06 | At PC=P+12, `beq x6,x7,label` targets P+24; x6=x7=8. Give next PC, register writes and data memory action. |
| Q18 | 06 | x6=0; execute `addi x8,x6,-1` then `bne x8,x0,target`; what is x8 and branch decision? |
| Q19 | 07 | x5=0x1008, offset −4; compute EA and alignment; list the four byte addresses. |
| Q20 | 07 | Byte sequence `78 56 34 12` at increasing addresses, little-endian: interpret word and decimal low byte. |
| Q21 | 07 | A branch at P+32 has displacement −8; target? Why is PC+4 not the base? |
| Q22 | 08 | For `lw x7,4(x5)`, x5=0x1000 and memory word 42 at 0x1004, narrate fetch/decode/execute/memory/writeback and next PC. |
| Q23 | 08 | Which stages have architectural write effects for a store and a conditional branch? Explain rather than name a universal pipeline. |
| Q24 | 08 | Why do the five conceptual steps not necessarily consume five clock cycles? |
| Q25 | 09 | In `.data`, `values: .word 7,3`, `.text`, `lw x6,0(x5)`, which are directives/label/instruction? |
| Q26 | 09 | Explain destination/source roles in `add x8,x6,x7` versus `sw x8,8(x5)`. |
| Q27 | 09 | A listing has 7 instructions, one branch skips 2, no loops; all other instructions execute. How many retire? |
| Q28 | 10 | N=200 million, C=300 million, f=2 GHz. Compute CPI, IPC, period and time. |
| Q29 | 10 | Two phases: 80 instructions in 80 cycles, 20 in 80 cycles. Combined CPI/IPC? |
| Q30 | 10 | What are CPI and IPC if C=10 and N=0? Why not infer speed from clock frequency alone? |
| Q31 | 11 | Draw ideal five-stage schedule of 5 instructions; how many cycles, CPI and IPC including fill/drain? |
| Q32 | 11 | `lw x6,0(x5)` then `add x7,x6,x8`: identify dependency; in our specified forwarding model how many extra cycles? |
| Q33 | 11 | Identify resource conflict and branch uncertainty hazard types; give one mitigation each. |
| Q34 | 12 | Actual T,N,N,T,T,N; always predict T: accuracy and misses? If penalty 4 cycles each, added cycles? |
| Q35 | 12 | Explain prediction versus speculation; what happens to a wrong-path architectural write? |
| Q36 | 12 | 500 retired instructions, 100 branches, 95 correct predictions, 6-cycle penalty: added cycles and CPI if base 1 and no other penalties? |
| Q37 | 13 | A loads x6, B uses x6, C uses unrelated registers. Draw dependencies and explain possible OoO execution. |
| Q38 | 13 | Distinguish superscalar issue, pipelining and in-order retirement. Can an in-order processor issue multiple instructions? |
| Q39 | 13 | N=180, C=120; IPC/CPI? Why not treat theoretical issue width as measured IPC? |
| Q40 | 14 | Six identical cores, two enabled hardware contexts each: logical CPU count under no restriction? |
| Q41 | 14 | 4 cores with SMT2 and 4 with SMT1: number of cores and contexts? Does that equal 12 full cores? |
| Q42 | 14 | A workload gains from 80 to 100 tasks/s with SMT enabled in a hypothetical measurement. Throughput ratio and increase? Does latency necessarily improve? |
| Q43 | 15 | Compare base instruction widths for x86-64, A64 and RV32I; what does optional C extension change? |
| Q44 | 15 | Why is `add x8,x6,x7` text on A64 not binary equivalent to RV32I text? |
| Q45 | 15 | Explain why RISC vs CISC cannot determine performance without measurements. |
| Q46 | 16 | Calculate hypothetical byte-addressable capacity for 24 bits; distinguish installed RAM. |
| Q47 | 16 | Compare 64-bit integer register width, 64-bit pointer ABI and FP64. Are they the same property? |
| Q48 | 16 | Can a Linux/amd64 container run natively on an arm64 CPU? What checks/alternatives are needed? |

## 4. Attempt record and fresh retest bank

Copy the following blank record into your own learning notebook. Do not fill it using the answers. Store an attempt before consulting section 5. Use the fresh cases only after the original topic has been attempted and corrected. These sixteen supplementary cases exercise the topic, but a single topic-level retest does not automatically clear every missed original question; create an additional targeted case for each remaining gap.

| Question ID | Attempt date/order | Reasoning/evidence path | Score 0/1/2 or pending | Exact misconception | Lesson revisit | Fresh retest / result |
|---|---|---|---|---|---|---|
| ___ | ___ | ___ | Pending | ___ | ___ | ___ |

### 4.1 Fresh retest questions (answer key in section 6)

| ID | Retest question |
|---|---|
| V01 | Two sequential RV32I instructions begin at P=0x80. List their PCs and the next PC after both; explain why unified main memory with split caches is possible. |
| V02 | x5=0x3000, x7=21; `sw x7,12(x5)`. Determine address, word, control enables, and unchanged register state. |
| V03 | For a teaching four-bit adder, 0111+0001: result, carry, signed overflow, Z and N. Explain the difference from RV32I. |
| V04 | Classify 32 architectural integer registers, a 64 KiB cache and argument-register convention; name one condition for binary compatibility. |
| V05 | Decode 0x40730433; give all R-type fields and assembly. |
| V06 | x6=6 and x7=3; calculate SUB, AND, OR, XOR. Is BEQ x6,x7 taken? |
| V07 | x5=0x3010, offset −8; give aligned word addresses. At P+40 a branch displacement is −12; target? |
| V08 | For lw x9,8(x5), x5=0x4000, M32[0x4008]=77, describe stages and architectural effects. |
| V09 | A nine-instruction acyclic listing skips three instructions. Explain the dynamic count and distinguish .word from an instruction. |
| V10 | N=150 million, C=225 million, f=1.5 GHz. Compute CPI, IPC, period and time. |
| V11 | Draw the ideal five-stage schedule for seven independent instructions; calculate CPI/IPC. Add one stipulated isolated stall. |
| V12 | Outcomes N,T,N,N,T,T,T,N; always predict N, penalty 3 cycles. Determine accuracy and added cycles. |
| V13 | I1 writes x6; I2 reads x6 and writes x7; I3 writes x8 independently; I4 reads x7 and x8. Give RAW graph and ordering constraint. |
| V14 | Five two-context cores and three one-context cores; count cores and contexts. Throughput rises from 60 to 72 tasks/s; ratio and gain? |
| V15 | Five A64 instructions and five base RV32I instructions: size of each sequence? What if two RV32I instructions have legal 16-bit compressed equivalents in a C-enabled target? |
| V16 | Calculate the capacity of a flat 28-bit byte-address space. Classify a Linux/arm64 binary on a Linux/amd64 system. |

---

## 5. Original answer key and extended reasoning — open after attempt

These are expected reference answers (D for derived results), not learner observations. The original concise key is preserved below. The extended notes provide reasoning, diagram examples and error diagnosis. Equivalent answers with correct assumptions and reasoning are acceptable.

| ID | Expected answer / reasoning |
|---|---|
| Q01 | Instructions encoded in memory, CPU fetches/decodes/executes and selects next PC; e.g. P and P+4 for two ordinary RV32I instructions. |
| Q02 | Unified shared memory/path may contend; classic Harvard separate instruction and data memories/paths. Draw one CPU in each. |
| Q03 | No; separate cache paths may coexist with unified address space (modified Harvard organization). |
| Q04 | PC selects instruction; decoder drives control; reg file supplies/stores operands; ALU computes; memory read/write; writeback mux selects register input; next-PC mux chooses instruction address. |
| Q05 | EA=0x2004; store word 12; RegWrite=0, MemWrite=1. |
| Q06 | Load data from memory selected for x8; memory write disabled; ALU computes address, not final loaded data. |
| Q07 | PC instruction address; IR internal latched instruction in some designs, not separately required architecturally; general register holds operands/results. |
| Q08 | `0000`, carry=1, overflow=1 (−8+−8 outside range), Z=1,N=0; mathematical/teaching flags only, RV32I no integer NZCV. |
| Q09 | x0=0, x6=5; computed destination result discarded. |
| Q10 | ISA, implementation, ISA, implementation, ABI. |
| Q11 | Same semantic contract but different pipeline, memory latency, speculation, execution resources. |
| Q12 | ISA alone does not guarantee ABI, executable format, OS API, library, extension compatibility. |
| Q13 | opcode 0x33; rd=8, funct3=0, rs1=6, rs2=7, funct7=0; `add x8,x6,x7`. |
| Q14 | opcode 0x13, rd=10, rs1=8, funct3=0, imm=0xFFF→−1; `addi x10,x8,-1`; bytes `13 05 F4 FF`. |
| Q15 | opcode 0x23, rs1=5, rs2=8, funct3=2, offset=8; `sw x8,8(x5)` EA 0x2008. |
| Q16 | ADD=14, SUB=4, AND=1, OR=13, XOR=12; bitwise 1001 and 0101. |
| Q17 | taken; PC=P+24, no general register or data-memory write/read by branch. |
| Q18 | 0xFFFFFFFF; nonzero ≠ x0, taken. |
| Q19 | 0x1004, aligned; 0x1004–0x1007. |
| Q20 | 0x12345678; low byte 0x78=120. |
| Q21 | P+24; RISC-V branch displacement relative to current instruction PC. |
| Q22 | Fetch word at PC; decode lw, base x5, rd x7 and offset 4; EA=0x1004; read 42; x7=42, PC+4; memory unchanged. |
| Q23 | Store updates addressed memory if executed, no rd; branch selects next PC, no data-memory access or rd in this subset. Timing is implementation-specific. |
| Q24 | Steps are functional; single-cycle combines them, multi-cycle/pipeline/OoO can implement them differently. |
| Q25 | `.data`, `.word`, `.text` are directives; `values` label; `lw` is instruction. |
| Q26 | ADD x8 destination, x6/x7 sources; SW x8 data source, x5 base, offset 8, no rd. |
| Q27 | 7−2=5 retired (including branch). |
| Q28 | CPI=1.5; IPC=2/3; T=0.5 ns; t=0.15 s. |
| Q29 | N=100,C=160; CPI=1.6, IPC=0.625. |
| Q30 | CPI undefined; IPC=0; runtime depends on dynamic count, cycles per instruction and frequency plus measurement scope. |
| Q31 | 5+5−1=9 cycles; CPI=9/5=1.8; IPC=5/9≈0.556. Draw five staggered rows. |
| Q32 | RAW on x6; one stall in stated five-stage forwarding model, not universal. |
| Q33 | Structural conflict → stall/separate resource; control → wait or predict then flush wrong path. |
| Q34 | 3 T/6=50%; 3 misses; 12 added cycles. |
| Q35 | Predict selects probable path; speculation executes provisional work; wrong-path architectural effect must not commit, but microarchitectural effects may remain. |
| Q36 | 5 misses×6=30; (500+30)/500=1.06. |
| Q37 | A→B, C independent; may execute C while load pending if resources available; B waits for x6; architectural retirement preserves semantics. |
| Q38 | Pipeline overlaps stages; superscalar multiple issue; retirement commits architectural effects; yes in-order multiple issue possible. |
| Q39 | IPC=1.5; CPI=2/3; dependencies, misses, workload and accounting reduce or change realized rate. |
| Q40 | 12 logical contexts exposed, assuming all enabled/visible. |
| Q41 | 8 cores, 12 contexts, not 12 full cores; shared resources within SMT cores. |
| Q42 | 100/80=1.25×; +25%; no latency guarantee. |
| Q43 | x86 variable up to 15 bytes, A64 32 bits, RV32I 32 bits; C adds 16-bit compressed encodings. |
| Q44 | Different ISAs/encodings/register widths and semantics; identical mnemonic text is not identical binary. |
| Q45 | Implementations, workload, compiler, dynamic count, CPI, memory, clock and power differ. |
| Q46 | 2^24 bytes = 16 MiB in hypothetical flat full byte address space; does not prove installed RAM. |
| Q47 | Distinct integer width, ABI-defined pointer representation and floating-point format. |
| Q48 | Not natively as amd64 machine code; compatible arm64 image/rebuild or supported emulation; check OS/ABI/dependencies/extensions. |

### 5.1 Detailed feedback by question

#### Topic 01 — Stored program and memory organization

**Q01 — Reasoning.** Use two ordinary instructions at P and P+4, for example `addi x6,x0,7` and `addi x7,x6,1`. The CPU fetches the first encoded word, decodes it, writes x6=7 and updates PC. The next instruction reads x6 and writes x7=8, then PC=P+8. Both code words are stored in memory. The values 7 and 8 are derived, not measurements.

**Common error / correction:** Do not confuse a stored instruction word with an already executed instruction.

**Q02 — Reasoning.** In the classic unified-memory teaching model, the same storage/path may be needed for instruction fetch and a data read/write. Separate instruction and data memories/paths remove that particular shared-path conflict. A unified address space alone does not require one port. Draw both models as below.

**Common error / correction:** Identify the actual shared resource; do not claim all unified-memory systems stall.

```text
Classic unified memory (one shared path shown)
CPU <---- shared instruction/data path ----> unified memory

Classic separate organization
CPU <---- instruction path ----> instruction memory
CPU <---- data path -----------> data memory
```

**Q03 — Reasoning.** A split instruction/data L1 cache is a microarchitectural choice. The visible address-space contract may still be unified; a modified Harvard organization is common terminology. A cache layout is not sufficient evidence of a pure Harvard architecture.

**Common error / correction:** Separate internal paths from the programmer-visible memory model.

#### Topic 02 — Datapath and control signals

**Q04 — Reasoning.** Follow the path PC → instruction memory → decoder/register selectors → register file → ALU → data memory or ALU result → writeback selector → register file. The next-PC selector chooses a sequential or branch target address. Control logic sets enables and selector inputs.

**Common error / correction:** Annotate data paths and control roles; not all blocks act on every instruction.

```text
PC --> instruction memory --> decoder --> control selectors/enables
                                |
                                v
                        register selectors / immediate
                                |
register file --> operand selection --> ALU --> data memory (address)
      |                                 |                 |
      |                                 |                 v
      |                                 +---------> writeback mux
      |                                                   |
      +<---------------- register write if enabled ------+

register file --> store data --> data memory (write data)
PC --> PC+4 / branch target --> next-PC mux --> PC (next edge)
```

This is a functional sketch: control lines and operand/target-generation details are omitted. The next-PC logic uses decoded control and the relevant comparison. ALU and data-memory result paths feed the writeback selector; only enabled writes update architectural state.

**Q05 — Reasoning.** The S-type instruction reads x5 as base and x7 as store data. EA = 0x2000 + 4 = 0x2004, which is aligned. Store word 12 = 0x0000000C, bytes `0C 00 00 00` at increasing addresses. RegWrite=0; MemWrite=1 in the teaching datapath.

**Common error / correction:** The base register is not modified; x7 is a source, not a destination.

**Q06 — Reasoning.** The ALU computes EA=x5+4. The memory read returns M32[EA]. Writeback selects that data for x8, not the effective address. No data-memory write is enabled; the load leaves memory unchanged.

**Common error / correction:** The ALU address and the data loaded from that address are different quantities.

#### Topic 03 — Architectural state and fixed-width arithmetic

**Q07 — Reasoning.** PC identifies the current instruction address, a general register holds operands/results, and an IR may latch instruction bits internally. The ISA does not require an independently visible IR.

**Common error / correction:** Avoid inferring a physical register from a functional teaching diagram.

**Q08 — Reasoning.** Unsigned 8+8=16=0b10000, giving carry 1 and low bits 0000. Signed four-bit operands are −8 and −8; −16 is outside [−8,7], hence overflow 1. Zero indicator 1; sign indicator 0 from the truncated result. These are teaching-adder indicators, not RV32I integer flags.

**Common error / correction:** Carry and signed overflow answer different questions.

**Q09 — Reasoning.** The ALU can compute 5+2=7, but the destination is x0, whose architectural value stays zero. x6 is a read-only operand in this instruction and remains 5.

**Common error / correction:** Do not equate a computed result with an architectural write.

#### Topic 04 — ISA, implementation and ABI

**Q10 — Reasoning.** Opcode and architectural register width belong to the ISA. Cache size and predictor implementation belong to microarchitecture. Calling convention belongs to the ABI. ISA-required register width is not the same as internal physical register organization.

**Common error / correction:** Ask whether software may depend on the property as part of its architectural contract.

**Q11 — Reasoning.** The same instruction must produce the same specified architectural effect under matching conditions. Internal pipeline organization, cache misses, stalls, branch prediction and resource widths can change elapsed cycles. Thus identical ISA does not imply identical CPI.

**Common error / correction:** Instruction semantics and timing are distinct.

**Q12 — Reasoning.** A matching ISA is necessary for native machine-code execution but not sufficient for a complete program. The operating-system interfaces, executable loader, ABI, libraries and optional instruction extensions must also match. If missing, the correct decision is conditional or unknown.

**Common error / correction:** Do not infer application compatibility from the processor name alone.

#### Topic 05 — Machine-code fields

**Q13 — Reasoning.** For word 0x00730433, extract bits [6:0]=0x33, [11:7]=8, [14:12]=0, [19:15]=6, [24:20]=7 and [31:25]=0. Opcode/funct3/funct7 identify ADD; the operands give `add x8,x6,x7`. Bytes are `33 04 73 00`.

**Common error / correction:** Do not reverse the field order because bytes are little-endian.

**Q14 — Reasoning.** I-type bits [31:20]=0xFFF=4095 unsigned. Sign-extend a 12-bit immediate: 4095−4096=−1. The remaining fields are rs1=8, funct3=0, rd=10, opcode=0x13. Thus `addi x10,x8,-1`; low-to-high bytes `13 05 F4 FF`.

**Common error / correction:** The immediate is signed even though the complete instruction word is displayed in hex.

**Q15 — Reasoning.** S-type splits immediate across [31:25] and [11:7]. Recombine as (0<<5) | 8 = 8; sign extension does not change it. rs2=8 is the data source, rs1=5 is base, funct3=2 identifies word store, opcode=0x23. EA=0x2008; no rd exists.

**Common error / correction:** Do not interpret the low immediate field as a destination register.

#### Topic 06 — Instruction semantics

**Q16 — Reasoning.** 9=1001 and 5=0101 in low four bits. ADD=14 (0xE), SUB=4 (0x4), AND=0001, OR=1101, XOR=1100. Zero-extend these positive results to 32-bit words: 0x0000000E, 0x00000004, 0x00000001, 0x0000000D, 0x0000000C.

**Common error / correction:** XOR is true where bits differ, unlike OR.

**Q17 — Reasoning.** Equality is true because both register values are 8. Target is P+24 (displacement 12 from P+12); PC is updated to target rather than P+16. The BEQ performs no general-register write and no architectural data-memory access.

**Common error / correction:** Do not add the displacement to PC+4 or assume a condition-code register.

**Q18 — Reasoning.** 0+(−1) modulo 2^32 gives 2^32−1 = 0xFFFFFFFF. BNE compares this nonzero bit pattern with x0=0 and is taken. The same bits mean −1 when interpreted signed.

**Common error / correction:** Do not confuse negative with zero or unsigned maximum with signed value.

#### Topic 07 — Effective address and byte order

**Q19 — Reasoning.** EA=0x1008−4=0x1004. Because 0x1004 mod 4=0, a four-byte word is naturally aligned. It occupies 0x1004, 0x1005, 0x1006, 0x1007.

**Common error / correction:** Alignment uses the address, not the value stored there.

**Q20 — Reasoning.** At increasing addresses the least significant byte is first. Word=0x78 + 0x56×256 + 0x34×65536 + 0x12×16777216 = 0x12345678. Low byte 0x78=7×16+8=120.

**Common error / correction:** Byte order does not reverse bits within each byte.

**Q21 — Reasoning.** Target = (P+32)−8=P+24. RV32I B-type branch displacement is relative to the current branch PC. P+28 would incorrectly use PC+4 as the base.

**Common error / correction:** Do not borrow PC-relative rules from a different ISA.

#### Topic 08 — Functional execution stages

**Q22 — Reasoning.** Fetch instruction at current PC, decode opcode/rd/rs1/offset, read x5, calculate EA=0x1004, read word 42, write x7=42, advance PC by 4. Data memory remains unchanged. Instruction fetch and data read are distinct accesses.

**Common error / correction:** A functional stage description does not establish an actual clock schedule.

**Q23 — Reasoning.** In the five-stage teaching pipeline, a store uses EX for EA and MEM for its data write; there is no general-register WB. A branch compares/chooses PC in the specified EX-resolving model, without a data-memory or rd write. Other designs can resolve branches or commit stores at different points.

**Common error / correction:** Architectural effect is different from internal stage occupancy.

**Q24 — Reasoning.** The stages describe useful functions, not a universal time unit. A single-cycle design can perform all needed combinational work between edges; a multicycle design splits it; a pipeline overlaps different instructions. OoO scheduling adds more complexity.

**Common error / correction:** Never multiply instruction count by five without a stated model.

#### Topic 09 — Assembly reading

**Q25 — Reasoning.** `.data` and `.text` select sections; `.word` emits initialized data words. `values` labels an address, while `lw x6,0(x5)` encodes an instruction. Directives and labels are not themselves retired instructions.

**Common error / correction:** A source line does not necessarily correspond to a machine instruction.

**Q26 — Reasoning.** ADD reads x6 and x7, writes x8. SW reads x8 as data and x5 as address base, adds byte offset 8, writes memory. The SW has no destination register.

**Common error / correction:** The first displayed operand is not always a destination.

**Q27 — Reasoning.** With no loop or other skipped words and all other instructions executing, the dynamic count is 7−2=5. The branch itself counts. Static listing size remains seven.

**Common error / correction:** Count actual path, including the branch; do not count skipped instructions.

#### Topic 10 — Performance equation and measurement scope

**Q28 — Reasoning.** CPI=300/200=1.5 cycles/instruction; IPC=200/300=2/3 instructions/cycle. Period=1/(2×10^9) s=0.5 ns. Time=300×10^6/(2×10^9)=0.15 s. Cross-check 200×10^6×1.5/(2×10^9)=0.15 s.

**Common error / correction:** Convert GHz to cycles per second before dividing.

**Q29 — Reasoning.** Sum counts first: 80+20=100 instructions, 80+80=160 cycles. CPI=160/100=1.6; IPC=100/160=0.625. The phase CPIs 1 and 4 are weighted by instruction count, not averaged as (1+4)/2.

**Common error / correction:** Aggregate ratios require matching total counts.

**Q30 — Reasoning.** For C=10 and N=0, C/N divides by zero so CPI is undefined; IPC=0/10=0. A clock rate measures cycles per second, not work per second. Runtime for fixed-frequency CPU work also depends on N and CPI; service latency may include waiting and I/O.

**Common error / correction:** Undefined is not zero, and a faster clock is not automatically a faster application.

#### Topic 11 — Pipeline schedules and hazards

**Q31 — Reasoning.** For k=5 stages and n=5 instructions, ideal cycles=k+n−1=9. CPI=9/5=1.8; IPC=5/9≈0.556. Include the initial fill and final drain, as shown below.

**Common error / correction:** Steady-state IPC near 1 does not mean a finite five-instruction run has IPC=1.

```text
Cycle  1   2   3   4   5   6   7   8   9
I1     IF  ID  EX  MEM WB
I2         IF  ID  EX  MEM WB
I3             IF  ID  EX  MEM WB
I4                 IF  ID  EX  MEM WB
I5                     IF  ID  EX  MEM WB
```

**Q32 — Reasoning.** The ADD reads x6 produced by LW, a true RAW dependence. Under the specified five-stage forwarding model the load value is ready after MEM, too late for the immediately following EX. Hold the consumer for one cycle and forward to its next EX. The pair completes in seven rather than six cycles.

**Common error / correction:** Forwarding cannot supply a value that has not yet been produced.

```text
Cycle  1   2   3   4   5   6   7
LW     IF  ID  EX  MEM WB
ADD        IF  ID  ID* EX  MEM WB
```

`ID*` holds the consumer; EX has a bubble in cycle 4. The load result is forwarded into EX in cycle 5 under the lesson's assumptions.

**Q33 — Reasoning.** A resource conflict is structural, e.g. a shared single-port memory needed by IF and MEM; stall or provide separate access paths. A branch creates a control hazard; wait until resolved or predict then invalidate wrong-path work and redirect on mismatch.

**Common error / correction:** Classify the cause before proposing the mitigation.

#### Topic 12 — Prediction and recovery

**Q34 — Reasoning.** Always T is correct at outcomes 1, 4 and 5. There are 3 correct, 3 incorrect, accuracy 3/6=50%. Assuming independent stipulated penalties, 3×4=12 extra cycles.

**Common error / correction:** Use number of actual branch predictions as the denominator.

**Q35 — Reasoning.** Prediction chooses a probable direction/target; speculation starts provisional work before the outcome is known. On a mismatch, invalidate younger wrong-path operations and redirect. Their wrong-path architectural writes must not commit, although internal cache or predictor effects may remain.

**Common error / correction:** Do not equate architectural recovery with erasing every internal effect.

**Q36 — Reasoning.** 100−95=5 misses. Penalty=5×6=30 cycles. Base cycles=500×1=500; total=530; CPI=530/500=1.06. Base CPI excludes other penalties and fill/drain by assumption.

**Common error / correction:** Do not apply a 5% miss rate to all 500 instructions.

#### Topic 13 — ILP and scheduling

**Q37 — Reasoning.** A→B is RAW on x6. C is independent and can be scheduled if its operands, resources and ordering requirements allow it. B must wait for A; C may complete earlier without retiring before A/B in a design with in-order retirement.

**Common error / correction:** OoO completion does not remove true dependencies.

```text
A: load x6 ---- RAW on x6 ----> B: uses x6
C: independent operation (ready if resources permit)
```

**Q38 — Reasoning.** Pipelining overlaps functional stages; superscalar design may issue multiple instructions or internal operations in one cycle; in-order retirement commits architectural effects in program order. A multiple-issue processor may issue in order.

**Common error / correction:** Do not equate issue width, execution order and retirement order.

**Q39 — Reasoning.** IPC=180/120=1.5; CPI=120/180=2/3. Issue width is capacity in a specified type of operation; actual retirement rate depends on dependencies, available work, misses, resource limits and counting interval.

**Common error / correction:** Micro-op issue width is not necessarily architectural instruction IPC.

#### Topic 14 — Core and thread topology

**Q40 — Reasoning.** 6×2=12 enabled hardware contexts. They are 12 exposed logical CPUs only under the no-restriction assumption. Six physical cores remain six.

**Common error / correction:** Do not infer observed OS topology from multiplication alone.

**Q41 — Reasoning.** Physical cores=4+4=8; enabled contexts=4×2+4×1=12. SMT siblings share some execution resources; 12 contexts do not imply 12 full cores.

**Common error / correction:** Use a sum of per-core context counts for mixed topologies.

**Q42 — Reasoning.** Ratio=100/80=1.25; relative increase=(100−80)/80×100%=25%. Individual request latency may worsen, improve or stay unchanged. Measure latency separately.

**Common error / correction:** A 25% throughput gain is not a guaranteed 25% latency reduction.

#### Topic 15 — ISA families and instruction encoding

**Q43 — Reasoning.** x86 instructions can have variable lengths up to 15 bytes; A64 instructions have four bytes; RV32I base instructions have four bytes. Optional RISC-V C allows 16-bit compressed encodings alongside base encodings.

**Common error / correction:** Fixed encoding length is not the same as fixed instruction latency.

**Q44 — Reasoning.** RV32I uses 32-bit registers; A64 X registers are 64 bits. The ISA encoding fields and architectural semantics differ. For the selected ADD example RV32I word=0x00730433, A64 word=0x8B0700C8. Matching text is not binary compatibility.

**Common error / correction:** Compare the encoding and semantics, not register spelling.

**Q45 — Reasoning.** RISC/CISC describe historical ISA design approaches. Different implementations can translate instructions to internal operations, overlap execution and have different memory systems and power limits. Workload, compiler, dynamic count, CPI and frequency jointly affect performance.

**Common error / correction:** Do not rank ISA families by a label alone.

#### Topic 16 — Address space and compatibility

**Q46 — Reasoning.** 2^24 distinct byte addresses = 16×2^20 bytes = 16 MiB = 16,777,216 bytes. The largest address in a zero-based full space is 2^24−1. This is a theoretical capacity, not installed RAM or usable mapped memory.

**Common error / correction:** Distinguish address count from maximum address.

**Q47 — Reasoning.** Integer register width determines supported integer operations and bit patterns; pointer size follows ABI representation; FP64 describes a floating-point format with its own precision and exponent rules. None automatically determines the others.

**Common error / correction:** Do not use the word 64-bit without naming what is 64 bits wide.

**Q48 — Reasoning.** Linux/amd64 machine instructions cannot execute natively on an arm64 ISA. A matching arm64 build/image or supported translation/emulation may work. Check target platform, image manifest, OS/ABI, dependencies and required extensions. Container isolation alone does not translate instructions.

**Common error / correction:** A container is not inherently a cross-ISA emulator.

## 6. Fresh retest answer key

Do not use these answers during the retest. Record the result in the notebook, including a new variation if any individual competency remains unresolved.

| ID | Expected reasoning/result |
|---|---|
| V01 | 0x80, 0x84, then 0x88. The internal instruction/data cache paths can be separate while the architectural address space is unified. |
| V02 | EA=0x300C; word=0x00000015; RegWrite=0, MemWrite=1; x5 and x7 unchanged; bytes 15 00 00 00. |
| V03 | 1000; carry=0, overflow=1 (7+1 outside signed range), Z=0, N=1. RV32I has no general integer condition flags. |
| V04 | ISA, microarchitecture, ABI; matching execution mode/extensions plus OS/ABI/dependencies must be checked. |
| V05 | opcode=0x33, rd=8, funct3=0, rs1=6, rs2=7, funct7=0x20; sub x8,x6,x7; bytes 33 04 73 40. |
| V06 | SUB=3, AND=2, OR=7, XOR=5; BEQ not taken. |
| V07 | EA=0x3008, addresses 0x3008–0x300B; branch target P+28. |
| V08 | Fetch/decode/read base; EA=0x4008; read 77; write x9=77; PC+4; no data-memory write. Stages need not each take one cycle. |
| V09 | 6 retired including the branch, assuming all other instructions execute. .word emits data or raw bytes, not inherently an executed instruction. |
| V10 | 1.5, 2/3, 2/3 ns (approximately 0.667 ns), 0.15 s. |
| V11 | 11 ideal cycles, CPI=11/7, IPC=7/11; with one additional cycle, 12 cycles, CPI=12/7, IPC=7/12. Stagger starts by one cycle. |
| V12 | 4/8=50%, four misses, 12 added cycles. |
| V13 | Edges 1→2, 2→4, 3→4. I3 can execute early if ready; I4 needs both producer values. Retirement policy still applies. |
| V14 | 8 cores, 13 contexts under full exposure; 72/60=1.2×, +20%; no latency guarantee. |
| V15 | 20 bytes each for base. C-enabled example: 3×4+2×2=16 bytes. This is illustrative encoding size, not speed or guaranteed compression. |
| V16 | 2^28 bytes=256 MiB. Not native across these ISAs; consider supported emulation/translation or amd64 rebuild and verify OS/ABI/extensions/dependencies. |

## 7. Mastery review and transition

Use this status checklist after correcting the original questions and completing any necessary fresh retests. A numerical maximum of 96 describes the 48-question scale only. Do not assign yourself a score of 2 based on recognition after reading the answer key. If you cannot explain the reasoning independently, keep the competency at 0 or 1 (or pending if unassessed). The additional V questions are formative, not part of the original 48-question maximum.

| Checkpoint | Evidence required | Status |
|---|---|---|
| All original questions attempted | Original dated/order-preserved answers Q01–Q48 | Pending |
| Every original competency independently correct | Reasoning and independent fresh retests for all earlier errors | Pending |
| Misconceptions remediated | Specific lesson reference and corrected explanation | Pending |
| Practical skills | Actual guided and independent lab evidence | Pending |
| Assessed project | Twelve criteria at score 2 and both vetoes clear | Pending |
| Safety and evidence integrity | No invented observations or unauthorized activity | Pending |
| Fresh module assessment | Separate knowledge and practical gate | Pending |

If an issue remains, revisit only the relevant lesson and retry a fresh case. When a problem combines multiple competencies, isolate the first incorrect assumption: representation, operand role, arithmetic, address, PC, timing boundary or compatibility layer. A correct final result can still conceal an earlier incorrect assumption. Preserve that discrepancy, correct it and rerun the reasoning. A blocked simulator can allow paper practice but never proves practical proficiency.

Continue to [guided lab](Labs/01-trace-a-tiny-instruction-sequence-in-a-simulator-guided-lab.md), [independent lab](Labs/02-independent-practice-and-evidence.md) or [assessed project](Projects/01-trace-a-tiny-instruction-sequence-in-a-simulator.md) as appropriate. Review the [project acceptance criteria](Projects/project-acceptance-criteria.md) before the assessed project. The final scheduled file is [module-review-and-mastery-check.md](module-review-and-mastery-check.md). Completing this bank is not the final module exit gate; the fresh summative and practical assessments remain separate.
