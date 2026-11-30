# 04 — CPU Organization and Instruction Execution

**Start here:** module navigation, learning plan, readiness and completion requirements.  
**Discipline:** `01-Computer Fundamentals/`  
**Stage:** `01-Computer & Digital Foundation/`  
**Category:** `C02-Computer Hardware and Processor Architecture/`  
**Module:** `04-CPU-Organization-and-Instruction-Execution/`

## 1. Welcome and purpose

A central processing unit (CPU) is a processor that executes instructions. An instruction is an encoded operation that tells the processor what to do, such as adding values, reading a memory location, storing a result or choosing which instruction to execute next.

In the preceding digital logic module, you learned how logic gates, multiplexers, arithmetic logic units (ALUs), registers and clocked control can cooperate. Now you will connect those building blocks to a stored sequence of instructions. Instead of manually selecting each operation, a processor can fetch encoded instructions, interpret them and update its state according to their meanings.

The goal is not to build a physical CPU or become an assembly-language programmer. The goal is to develop a dependable mental model of processor execution, follow small instruction sequences, reason about performance and compatibility, and verify your reasoning using a safe educational simulation.

This README is the module's entry point. The individual lessons teach the mechanisms in detail. The laboratory and project READMEs govern their own activities. Opening a file or reading its explanation does not establish mastery.

## 2. Learning objectives

By the end of this module, you should be able to independently:

1. Draw a stored-program computer, distinguish unified and separated instruction/data organizations, and explain the roles of the processor's main components.
2. Distinguish the instruction-set architecture (ISA), which defines the software-visible instruction contract, from microarchitecture, which implements it. Recognize the separate role of the application binary interface (ABI), or software-level binary conventions.
3. Identify the datapath, control unit, ALU, register file, program counter (PC), memory interfaces and next-PC selection. Distinguish architectural state from implementation-specific internal state.
4. Read supplied RV32I assembly instructions, interpret opcodes and operands, decode elementary R-, I-, S- and B-format fields, and explain load, store, arithmetic, logic and branch instructions.
5. Predict register values, byte addresses, aligned memory-word changes and next-PC values, accounting for signed interpretation, fixed-width arithmetic and architecture-specific flags.
6. Calculate instruction count, clock cycles, frequency, clock period, cycles per instruction (CPI), instructions per cycle (IPC) and execution time; distinguish latency from throughput.
7. Interpret simple pipeline schedules and identify data, structural and control hazards. Explain prediction, speculation, superscalar issue, out-of-order execution, retirement, cores and simultaneous multithreading at the prescribed introductory depth.
8. Explain why x86-64, Arm64/AArch64 and RISC-V are different instruction targets and why matching bit width alone does not establish binary or software compatibility.
9. Produce reproducible, independently verified instruction-tracing evidence, diagnose discrepancies and complete the assessed project and module exit gates without misrepresenting results.

## 3. Prerequisites and readiness

Complete or revisit the following upstream modules before starting the corresponding work. Their existing learning plans, notes and mastery records remain the reference for prerequisite evidence.

| Upstream module | What you need to bring forward |
|---|---|
| `00-Stage-0-Overview/` | Safe learning environment, evidence integrity, source verification, learning method and mastery scale. |
| `01-Computer-Systems-and-Digital-Literacy/` | CPU, RAM, persistent storage, hardware, software and operating-system vocabulary. |
| `02-Number-Systems-and-Digital-Data-Representation/` | Binary and hexadecimal conversion, byte order, fixed-width arithmetic, signed/unsigned values, carry and overflow. |
| `03-Digital-Logic-and-Computer-Building-Blocks/` | Gates, multiplexers, ALUs, registers, clock edges, write enables, state machines and datapaths. |

No prior assembly programming, coding proficiency, calculus, hardware design tools, physical processor experiments, GPU, privileged access or paid cloud resources are required.

### 3.1 Admission diagnostic

Attempt these questions independently on paper. Record your first answers before consulting the key.

| # | Question |
|---|---|
| 1 | Distinguish RAM, persistent storage and CPU. |
| 2 | Convert hexadecimal `0x2D` to decimal and eight-bit binary. |
| 3 | Interpret `11111101` as unsigned and signed eight-bit two's complement. |
| 4 | Add `0111 + 0001` in four bits. Identify signed overflow and unsigned carry. |
| 5 | Write the four little-endian bytes of `0x12345678`. |
| 6 | Calculate `1010 AND 0110` and `1010 XOR 0110`. |
| 7 | A multiplexer selects B when select = 1. A = 5, B = 9, select = 0. What is the output? |
| 8 | What happens at a rising clock edge when a register's write enable is off and reset is inactive? |
| 9 | How does an ALU output differ from a stored register value? |
| 10 | Convert 2 GHz to cycles per second and calculate the clock period. |
| 11 | Why must a predicted simulator result not be labelled observed? |
| 12 | What constitutes an authorized safe lab? |

<details>
<summary>Answer key and remediation — open after attempting</summary>

| # | Expected answer | Revisit if needed |
|---|---|---|
| 1 | Ordinary RAM holds working volatile data; persistent storage retains data; the CPU executes instructions. | Module 01 |
| 2 | `2 × 16 + 13 = 45`; `00101101`. | Module 02 lessons 01–02 |
| 3 | Unsigned 253; signed `253 − 256 = −3`. | Module 02 lessons 05–06 |
| 4 | `1000`; signed overflow occurs because 7 + 1 exceeds the signed four-bit maximum of 7; unsigned carry out is 0. | Module 02 lesson 07 |
| 5 | `78 56 34 12`, in increasing byte-address order. | Module 02 lesson 11 |
| 6 | AND `0010`; XOR `1100`. | Module 03 lessons 03–04 |
| 7 | 5, because select = 0 selects A. | Module 03 lesson 06 |
| 8 | The register retains its previous value. | Module 03 lessons 09–10 |
| 9 | An ALU output is a computed combinational value; a register retains state captured at a clock edge when enabled. | Module 03 lessons 08 and 12 |
| 10 | `2 × 10^9` cycles/s; period `1/(2 × 10^9) s = 0.5 ns`. | Module 00 arithmetic; current lesson 10 |
| 11 | A prediction is derived from a model; an observation requires an actual run and recorded evidence. | Modules 00 and 03 |
| 12 | A personally owned or explicitly approved sandbox, synthetic data, no privilege bypass and no uncontrolled execution. | Module 00 |

</details>

Readiness target: at least 11/12 correct independently. Items 1–9 and 11–12 must all be independently correct before the relevant work; item 10 may be refreshed before lesson 10. Retry missed critical skills with new examples, not memorized answers. Safety and evidence integrity are mandatory independent gates.

## 4. Scope and depth contract

| Classification | Coverage in this module |
|---|---|
| **M — Master now** | Stored-program organization, functional CPU components, RV32I state and elementary encoding, aligned byte addressing, branch targets, sequential traces, performance arithmetic, pipeline hazard identification, ISA/ABI compatibility reasoning and safe simulation evidence. |
| **I — Introductory understanding now** | Cache paths, condition flags in other ISAs, instruction scheduling, branch prediction and retirement, processor topology, SIMD awareness and translation/emulation. Explain these conceptually, not by designing a real implementation. |
| **D — Defer** | Detailed caches/coherence/controllers/NUMA (05), persistence (06), buses and boot (07), OS scheduling/interrupts (08), paging (09), executable formats and compiler internals (10/12), GPU mechanisms (16), quantitative benchmarking/profiling (17), and Linux operations in the next stage. |

Do not study HDL implementation, formal processor verification, speculative-security experiments, privileged instructions, performance-counter tuning or full CPU construction as module requirements.

## 5. Common architecture and notation

The module uses **RV32I base integer ISA, version 2.1**, a 32-bit RISC-V integer instruction set. The baseline simulator is the Ripes RV32 single-cycle processor with optional ISA extensions disabled. It is an educational implementation, not a model of the exact internal organization or timing of your computer's CPU.

| Convention | Meaning in the required examples |
|---|---|
| `XLEN = 32` | Integer registers are 32 bits wide. |
| `x0` | Reads as zero; writes are discarded. |
| `x1`–`x31` | General-purpose integer registers; software conventions may assign roles. |
| `PC` | Byte address of the current instruction in the functional trace. |
| `PC + 4` | Normal sequential next instruction for the selected base ISA without compressed instructions; a branch may choose a different address. |
| `P`, `B` | Actual program entry and synthetic data-base addresses respectively; inspect these in your simulator. |
| `R[xn]`, `M32[a]` | Register bit pattern and 32-bit memory word beginning at byte address `a`. |
| `0x`, `0b`, `←` | Hexadecimal, binary and state update respectively. |
| `rd`, `rs1`, `rs2`, `imm` | Destination, source registers and immediate constant. |
| `sext` | Sign extension: replicate the sign bit to fill a wider field. |
| `N/A` for integer condition flags | RV32I has no general integer NZCV/RFLAGS condition-code register. |

For required fixtures, instructions occupy four bytes, data words are naturally aligned at multiples of four bytes, data is little-endian, and register arithmetic retains the low 32 bits. Do not assume the simulator's actual addresses are zero or `0x10000000`. Inspect and record them. Status flags, instruction widths, address spaces and pipeline stages differ across ISAs and implementations; the example conventions are not universal.

A simplified functional view (not a physical circuit or cycle timing diagram):

```text
          +--------------------------+
          | Instruction memory/path  |
          +------------+-------------+
                       | encoded instruction
                       v
 [PC] ---> [Fetch] -> [Decode / control] ---> control signals
   ^                       |                        |
   |                       v                        v
   |                  [Register file] ----------> [ALU]
   |                       ^                        |
   |                       |                        v
   |                       +--- result selection <-+--> data-memory access
   |                                                |
   +---- next-PC selection (sequential or branch) <-+
```

Here fetch uses the PC to address instruction storage; decode selects the operation and control signals. The ALU produces arithmetic or address results; data-memory access is used only when required. Result selection may return an ALU result or loaded data to the register file when a write is enabled. Branch selection uses the appropriate comparison and target logic. The drawn paths are conceptual: instruction and data access need not imply physically separate address spaces; not every instruction uses every component. See lessons 01–08 for precise paths and state-update rules.

## 6. Study sequence

Follow this dependency-aware sequence rather than treating alphabetical file order as a learning order.

| Phase | Required work | Suggested focused hours | Checkpoint |
|---|---|---:|---|
| A | Root README, readiness and lessons 01–04 | 5–7 | Draw the CPU and explain state and ISA boundaries. |
| B | Lessons 05–09 | 10–14 | Decode and trace instruction, register, PC and memory behavior. |
| C | Lessons 10–14 | 7–10 | Calculate performance and explain hazards and parallelism. |
| D | Lessons 15–16 | 3–4 | Compare architectures and reason about compatibility. |
| E | Lab README, guided lab and independent lab | 5–8 | Actual simulator evidence and independent prediction/comparison. |
| F | Project README, assessed project and acceptance criteria | 5–8 | Reproducible experiment, both paths, controlled variant and diagnosis. |
| G | Practice remediation, fresh knowledge and practical assessment | 4–6 | All core competencies at 2 and all vetoes clear. |
| **Total** | Excluding remediation | **39–57** | Module exit gate. |

These are flexible planning estimates, not deadlines. Initialize the learning-notes document at entry and use it throughout; use practice questions as the corresponding concepts are learned. Do not open keys before attempting independent work. Review project acceptance requirements before starting the project, and apply them at submission.

```text
00 safety / learning method ---+
01 hardware vocabulary --------+--> 04: lessons 01–04
02 bits, signed values, bytes -+           |
03 gates, ALU, registers ------+           v
                                     lessons 05–09
                                           |
                                           v
                                     lessons 10–14
                                           |
                                           v
                                     lessons 15–16
                                           |
                                           v
                               guided lab -> independent lab
                                           |
                                           v
                                    assessed project
                                           |
                                           v
                                 fresh assessment + gate
                                           |
                                           v
                                       05 memory
```

The first four numbers on the left and the final 05 are module numbers; the lesson ranges in the middle refer to this module. For each 45–75 minute study session, start with retrieval practice, learn the mechanism, work through an example, attempt a fresh task without help, record results and remediate errors. Take breaks. Do not advance just because a scheduled time has elapsed.

## 7. Complete navigation index

All links below use the original relative paths. This index describes intended files in the curriculum; if a linked file has not yet been authored or placed in your copy of the tree, treat it as pending, not missing learning evidence. The root, lab and project READMEs have distinct responsibilities.

| File | Purpose and checkpoint |
|---|---|
| [README.md](README.md) | Entry point, readiness, scope, order and exit requirements. |
| [learning-notes.md](learning-notes.md) | Record reasoning, corrections, assumptions and evidence throughout. |
| [01-stored-program-concept-and-von-neumann-harvard-architectures.md](01-stored-program-concept-and-von-neumann-harvard-architectures.md) | Phase A: Stored programs and unified/separated memory organizations; draw and explain both. |
| [02-cpu-datapath-control-unit-and-alu.md](02-cpu-datapath-control-unit-and-alu.md) | Phase A: Datapath, control and ALU; trace data and enables. |
| [03-registers-program-counter-instruction-register-and-status-flags.md](03-registers-program-counter-instruction-register-and-status-flags.md) | Phase A: Registers, PC, instruction register and flags; trace state. |
| [04-instruction-set-architecture-versus-microarchitecture.md](04-instruction-set-architecture-versus-microarchitecture.md) | Phase A: ISA, implementation and ABI boundaries; classify examples. |
| [05-opcodes-operands-and-machine-code.md](05-opcodes-operands-and-machine-code.md) | Phase B: Opcode/operand fields and machine code; decode R/I/S/B formats. |
| [06-load-store-arithmetic-logic-and-branch-instructions.md](06-load-store-arithmetic-logic-and-branch-instructions.md) | Phase B: Loads, stores, ALU operations and branches; predict changes. |
| [07-memory-addressing-and-addressing-modes.md](07-memory-addressing-and-addressing-modes.md) | Phase B: Effective byte addresses, signed offsets, alignment and byte order. |
| [08-fetch-decode-execute-and-writeback.md](08-fetch-decode-execute-and-writeback.md) | Phase B: Fetch, decode, execute, memory and writeback; functional sequence. |
| [09-assembly-language-reading-without-writing-programs.md](09-assembly-language-reading-without-writing-programs.md) | Phase B: Read supplied assembly without authoring programs. |
| [10-clock-cycles-frequency-cpi-and-ipc.md](10-clock-cycles-frequency-cpi-and-ipc.md) | Phase C: Cycles, clock period, CPI, IPC and time; calculate and interpret. |
| [11-instruction-pipelining-and-hazards.md](11-instruction-pipelining-and-hazards.md) | Phase C: Pipeline timing and data, structural and control hazards. |
| [12-branch-prediction-and-speculative-execution-intuition.md](12-branch-prediction-and-speculative-execution-intuition.md) | Phase C: Branch prediction, speculation and recovery intuition. |
| [13-superscalar-and-out-of-order-execution-intuition.md](13-superscalar-and-out-of-order-execution-intuition.md) | Phase C: Multiple issue, dependencies, out-of-order execution and retirement. |
| [14-cores-hardware-threads-and-simultaneous-multithreading.md](14-cores-hardware-threads-and-simultaneous-multithreading.md) | Phase C: Cores, hardware threads, SMT and shared resources. |
| [15-x86-64-arm64-and-risc-v-risc-cisc-intuition.md](15-x86-64-arm64-and-risc-v-risc-cisc-intuition.md) | Phase D: Compare x86-64, Arm64 and RISC-V; RISC/CISC caveats. |
| [16-32-bit-64-bit-and-instruction-set-compatibility.md](16-32-bit-64-bit-and-instruction-set-compatibility.md) | Phase D: Register/address width and ISA/platform compatibility. |
| [Labs/README.md](Labs/README.md) | Phase E: approved simulator, configuration, safety, evidence and lab gate. |
| [Labs/01-trace-a-tiny-instruction-sequence-in-a-simulator-guided-lab.md](Labs/01-trace-a-tiny-instruction-sequence-in-a-simulator-guided-lab.md) | Phase E: guided fixture G and controlled data variation. |
| [Labs/02-independent-practice-and-evidence.md](Labs/02-independent-practice-and-evidence.md) | Phase E: independent fixture I, prediction and comparison. |
| [Projects/README.md](Projects/README.md) | Phase F: project scope, evidence and deliverables. |
| [Projects/01-trace-a-tiny-instruction-sequence-in-a-simulator.md](Projects/01-trace-a-tiny-instruction-sequence-in-a-simulator.md) | Phase F: assessed P1/P2 paths, repeat and controlled variant. |
| [Projects/project-acceptance-criteria.md](Projects/project-acceptance-criteria.md) | Phase F: all twelve criteria; review before starting and at acceptance. |
| [practice-questions.md](practice-questions.md) | Throughout and phase G: formative questions, feedback and remediation. |
| [module-review-and-mastery-check.md](module-review-and-mastery-check.md) | Phase G: fresh questions, fixture F, mastery and exit decision. |

## 8. Safe learning environment and practical admission

Use paper or a plain text editor for initial work. Before the laboratory, consult [Labs/README.md](Labs/README.md) for the full tool admission and setup procedure.

- Primary tool: an approved Ripes release v2.3.0 or later supporting GNU-style `offset(base)` syntax, RV32 single-cycle execution, register initialization, instruction listing, stepping and memory inspection. Select the 32-bit single-cycle model and disable optional extensions (including M and C if offered).
- Desktop releases for supported Windows, Linux and macOS configurations are the primary route; verify the actual release's host architecture, OS compatibility and installation requirements. The official experimental browser route is secondary only if permitted and fully functional for the evidence requirements. No specific minimum RAM, universal compatibility or successful launch is assumed.
- Use only supplied tiny nonprivileged listings and synthetic data in the simulator. No real device or host-memory access, host-native RISC-V execution, firmware modifications, personal data, administrative bypass or paid compute.
- Verify the assembled listing, actual P/B, starting registers and initial data before execution. Manually step; stop at the designated sentinel address **before executing the sentinel**. The sentinel is a marker, not a halt instruction. If unexpected traps, invalid addresses or unsupported instructions occur, stop and investigate.
- If you cannot access an approved compatible simulator, complete paper exercises and record the reason. Mark live simulator competence **pending**; a paper trace does not replace observed simulation evidence.

No installation or live execution is required to complete this navigation README. The lab instructions govern later runs. Do not infer actual processor GHz, runtime or production performance from an educational simulation.

## 9. Learning notes, evidence and engineering habits

Use [learning-notes.md](learning-notes.md) from the beginning. For every theory topic, record a definition in your own words, an annotated diagram, a worked calculation or reasoning example, one limitation, a downstream application and a fresh independent attempt with corrections. Record at least one note for each lab and project as well.

| Evidence code | Meaning | Example |
|---|---|---|
| S | Supplied fixture or specification | The given initial register values. |
| D | Derived prediction or calculation | Your manually calculated next PC. |
| O | Observation from a real run, with context | A recorded simulator state with run ID and evidence reference. |
| U | Unknown/unavailable, with reason | Simulator could not launch on approved host. |

For a practical run, record simulator version, selected processor and extensions, host environment, fixture and variant, actual P/B, initial state, static instruction listing, expected trace, observed trace, differences and retest evidence. Keep signed interpretations explicit, use hex for addresses and register bit patterns, and label counts/units. Preserve original evidence and record corrections separately. Never substitute a prediction, answer key or screenshot from someone else for your observation.

When expected and observed values differ, identify the first divergent instruction and compare its pre-state, encoding, operands, control behavior and resulting state. Correct the cause and re-run; do not overwrite the evidence merely to make the table agree.

## 10. Assessments and mastery gates

Use the established scale:

| Score | Meaning |
|---|---|
| 0 | Cannot explain or perform the competency. |
| 1 | Performs with guidance or an answer key. |
| 2 | Independently performs and explains the reasoning with appropriate evidence. |

For a score of 0 or 1, revisit the relevant lesson and attempt a different example independently. Safety and evidence integrity are separate pass/fail/pending vetoes, not numerical scores.

| Gate | Required evidence |
|---|---|
| Readiness | Admission diagnostic and critical prerequisite skills as specified in section 3. |
| Theory | All 16 lesson competencies independently demonstrated at score 2 through each lesson's checkpoint. |
| Guided and independent labs | Fixture G, its variation and independent I with actual evidence, comparison and repeat as specified. |
| Assessed project | P1 and P2 paths, controlled variation, reproducibility, invariants, report and all 12 acceptance criteria at score 2. |
| Formative remediation | Attempt applicable questions in `practice-questions.md` and correct errors using fresh problems. |
| Fresh knowledge assessment | At least 18/20, all designated critical items correct and all missed items remediated, as defined in the final assessment. |
| Fresh practical assessment | Independently complete fixture F with actual simulator evidence and verification. |
| Module exit | All core rows at 2, project accepted, fresh practical gate passed, safety and evidence-integrity vetoes cleared. |

An average score cannot compensate for a failed critical competency or veto. A successful guided exercise alone cannot establish independent mastery. A project does not replace the independent lab or fresh practical assessment. Learner status begins **unassessed**; this document is not proof of completion.

## 11. Source and curriculum navigation

Use the authoritative learning resources and source-verification register in the supplied module roadmap (section 11), together with the Stage 0 reference register. The module roadmap defines scope; architecture specifications define architecture-specific instruction semantics; university teaching resources support conceptual mechanisms; official Ripes documentation governs supported tool features. Check the specific source/version relevant to a claim before relying on it. Do not use a different teaching ISA's encoding as an RV32I encoding or assume a vendor's particular microarchitecture applies to every processor.

Reading route: consult the roadmap's R15/R3 for lessons 01–04; R1/R2 for 05–08; R6–R8 for 09 and labs; R12/R4/R5 for 10–13; R13 for 14; R1/R2/R9–R11/R16/R14 for 15–16. R17 concerns optional author-side verification, not a prerequisite. Record source identifiers, relevant section and version in your notes when needed. The full source register is maintained in the roadmap rather than duplicated here.

## 12. Downstream engineering relevance and handoff

| Later learning area | What this module prepares you to understand |
|---|---|
| Memory hierarchy (05) | Register vs memory, addresses, loads/stores and access-path latency. |
| Storage and system boot (06–07) | Active instruction/data memory vs persistent storage; CPU and device interfaces. |
| OS and memory management (08–09) | Architectural state, hardware contexts and addressing vocabulary. |
| Files and runtimes (10, 12) | Bytes, executable formats, ISA/ABI and program execution. |
| Virtualization and accelerators (15–16) | CPU resources, instruction compatibility, latency and throughput; later GPU-specific mechanisms. |
| Performance engineering (17) | CPI/IPC and time, hazards, and the need to measure rather than infer. |
| Developer readiness and integrated capstone (18–19) | Platform selection, safe tooling and reproducible architecture/trace evidence. |

In software, data and backend engineering, these foundations help explain why a program's work depends on instruction execution and memory behavior. In DevOps, distributed systems and AI infrastructure, they support later reasoning about machine architecture, logical CPU resources, portability and workload measurements. In ML and MLOps, they prepare you to distinguish CPU computation from accelerator execution and interpret infrastructure performance claims carefully. This is foundational preparation, not production-level proficiency in those disciplines.

Retain the accepted project report, decoding worksheet, actual run manifest, mastery tracker and performance worksheet for the next modules. The next module after successful exit is `05-Memory-Architecture-and-Hierarchy/`. The integrated Stage 0 capstone remains module 19. Proceed only on explicit instruction and after the required gate.

## 13. README navigation exercise and completion gate

Before beginning the theory lessons:

- [ ] Locate all 26 entries in section 7 of this index and identify which are planned versus available in your local tree.
- [ ] Explain why the root README, lab README and project README are not interchangeable.
- [ ] Complete the readiness diagnostic, record gaps and select remediation if needed.
- [ ] Identify the module's RV32I baseline, safe tool route, simulation evidence boundary and deferred topics.
- [ ] Explain the route from a failed instruction-encoding question to lesson 05, a fresh retest and an updated learning note.
- [ ] Explain the route from the assessed project and its acceptance criteria to the fresh final assessment and exit gate.
- [ ] Name the next module and explain why an average score cannot override unmet skills or vetoes.

Score 2 when you can navigate the entire index, explain the three README responsibilities, demonstrate both remediation and assessment routes independently, and correctly identify the next module and noncompensatory mastery rule. Any missing prerequisite or safety issue must be addressed before the relevant activity.

**Next learning action:** initialize `learning-notes.md` as a working record, then begin lesson `01-stored-program-concept-and-von-neumann-harvard-architectures.md` once readiness is established. Do not treat this README as a substitute for either file.
